# Intersection Observer for Lazy Loading

## Overview

The `IntersectionObserver` API lets you efficiently detect when an element **enters or exits** the viewport (or a parent container). It replaces expensive `scroll` event listeners with an async, performant callback.

> [!note]
> `IntersectionObserver` is asynchronous and runs on a separate thread. It doesn't block the main thread, unlike scroll event handlers.

---

## Basic API

```typescript
const observer = new IntersectionObserver(
  (entries: IntersectionObserverEntry[], observer: IntersectionObserver) => {
    entries.forEach((entry) => {
      console.log({
        target: entry.target, // The observed element
        isIntersecting: entry.isIntersecting, // Is currently visible
        intersectionRatio: entry.intersectionRatio, // 0 to 1
        boundingClientRect: entry.boundingClientRect, // Element bounds
        rootBounds: entry.rootBounds, // Root element bounds
        time: entry.time, // Timestamp
      });
    });
  },
  {
    root: null, // null = viewport, or a scrollable parent
    rootMargin: "0px", // Margin around root (e.g., '100px' to trigger early)
    threshold: 0, // 0 = any pixel visible, 1 = fully visible
  },
);

// Start observing
observer.observe(document.querySelector(".target")!);

// Stop observing a specific element
observer.unobserve(document.querySelector(".target")!);

// Stop all observations
observer.disconnect();
```

---

## Options Explained

### `root`

```typescript
// Observe within the viewport (default)
new IntersectionObserver(callback, { root: null });

// Observe within a scrollable container
const scrollContainer = document.querySelector(".scroll-area");
new IntersectionObserver(callback, { root: scrollContainer });
```

### `rootMargin`

```typescript
// Trigger 200px BEFORE element enters viewport (for preloading)
new IntersectionObserver(callback, { rootMargin: "200px 0px" });

// Trigger 50% of viewport height before visible
new IntersectionObserver(callback, { rootMargin: "50% 0px" });

// Negative margin: trigger when 100px inside the viewport
new IntersectionObserver(callback, { rootMargin: "-100px 0px" });
```

### `threshold`

```typescript
// Trigger once when ANY pixel is visible (default)
new IntersectionObserver(callback, { threshold: 0 });

// Trigger when fully visible
new IntersectionObserver(callback, { threshold: 1.0 });

// Trigger at multiple visibility percentages
new IntersectionObserver(callback, {
  threshold: [0, 0.25, 0.5, 0.75, 1.0],
});
```

---

## Lazy Loading Images

### Vanilla JavaScript

```typescript
function lazyLoadImages() {
  const images = document.querySelectorAll<HTMLImageElement>("img[data-src]");

  const imageObserver = new IntersectionObserver(
    (entries, observer) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          const img = entry.target as HTMLImageElement;

          // Swap data-src to src
          img.src = img.dataset.src!;
          if (img.dataset.srcset) {
            img.srcset = img.dataset.srcset;
          }

          img.classList.add("loaded");
          observer.unobserve(img); // Stop watching once loaded
        }
      });
    },
    {
      rootMargin: "200px 0px", // Start loading 200px before visible
    },
  );

  images.forEach((img) => imageObserver.observe(img));
}
```

```html
<!-- HTML with lazy loading -->
<img
  data-src="/photos/large-photo.jpg"
  data-srcset="/photos/large-photo-400.jpg 400w, /photos/large-photo-800.jpg 800w"
  alt="Lazy loaded photo"
  width="800"
  height="600"
  class="lazy"
/>
```

> [!tip]
> Modern browsers support `loading="lazy"` natively on `<img>` and `<iframe>`. Use IntersectionObserver for custom lazy loading behaviors or when you need more control.

```html
<!-- Native lazy loading — no JS needed -->
<img src="/photo.jpg" loading="lazy" alt="Photo" width="800" height="600" />
```

---

## Infinite Scroll

```tsx
import { useEffect, useRef, useCallback } from "react";
import { useInfiniteQuery } from "@tanstack/react-query";

function InfiniteList() {
  const sentinelRef = useRef<HTMLDivElement>(null);

  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } =
    useInfiniteQuery({
      queryKey: ["posts"],
      queryFn: ({ pageParam = 1 }) => fetchPosts(pageParam),
      getNextPageParam: (lastPage) => lastPage.nextCursor,
    });

  useEffect(() => {
    const sentinel = sentinelRef.current;
    if (!sentinel) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting && hasNextPage && !isFetchingNextPage) {
          fetchNextPage();
        }
      },
      { rootMargin: "400px" }, // Load next page 400px before bottom
    );

    observer.observe(sentinel);
    return () => observer.disconnect();
  }, [hasNextPage, isFetchingNextPage, fetchNextPage]);

  return (
    <div>
      {data?.pages.map((page) =>
        page.items.map((item: any) => <PostCard key={item.id} post={item} />),
      )}

      {/* Invisible sentinel element at the bottom */}
      <div ref={sentinelRef} style={{ height: 1 }} />

      {isFetchingNextPage && <Spinner />}
      {!hasNextPage && <p>No more posts.</p>}
    </div>
  );
}
```

---

## Scroll-Based Animations

### Fade-in on Scroll

```tsx
function useFadeIn() {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          element.classList.add("visible");
          observer.unobserve(element);
        }
      },
      { threshold: 0.2 }, // Trigger when 20% visible
    );

    observer.observe(element);
    return () => observer.disconnect();
  }, []);

  return ref;
}

// Usage
function Section({ children }: { children: React.ReactNode }) {
  const ref = useFadeIn();
  return (
    <div ref={ref} className="fade-in-section">
      {children}
    </div>
  );
}
```

```css
.fade-in-section {
  opacity: 0;
  transform: translateY(30px);
  transition:
    opacity 0.6s ease,
    transform 0.6s ease;
}

.fade-in-section.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### Progress-Based Animations

```typescript
function createScrollProgress(
  element: HTMLElement,
  onProgress: (ratio: number) => void,
) {
  const observer = new IntersectionObserver(
    ([entry]) => {
      // Calculate how much of the element has scrolled through viewport
      const ratio = entry.intersectionRatio;
      onProgress(ratio);
    },
    {
      threshold: Array.from({ length: 101 }, (_, i) => i / 100), // 0, 0.01, ..., 1.0
    },
  );

  observer.observe(element);
  return () => observer.disconnect();
}

// Usage
const cleanup = createScrollProgress(
  document.querySelector(".parallax-section")!,
  (ratio) => {
    document.documentElement.style.setProperty(
      "--scroll-progress",
      String(ratio),
    );
  },
);
```

---

## `useIntersectionObserver` Custom Hook

```tsx
import { useEffect, useRef, useState, type RefObject } from "react";

interface UseIntersectionObserverOptions {
  root?: Element | null;
  rootMargin?: string;
  threshold?: number | number[];
  triggerOnce?: boolean;
}

function useIntersectionObserver<T extends Element = HTMLDivElement>(
  options: UseIntersectionObserverOptions = {},
): {
  ref: RefObject<T | null>;
  isIntersecting: boolean;
  entry: IntersectionObserverEntry | null;
} {
  const {
    root = null,
    rootMargin = "0px",
    threshold = 0,
    triggerOnce = false,
  } = options;
  const ref = useRef<T | null>(null);
  const [entry, setEntry] = useState<IntersectionObserverEntry | null>(null);
  const [isIntersecting, setIsIntersecting] = useState(false);

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        setEntry(entry);
        setIsIntersecting(entry.isIntersecting);

        if (triggerOnce && entry.isIntersecting) {
          observer.unobserve(element);
        }
      },
      { root, rootMargin, threshold },
    );

    observer.observe(element);
    return () => observer.disconnect();
  }, [root, rootMargin, threshold, triggerOnce]);

  return { ref, isIntersecting, entry };
}

// Usage: Lazy component
function LazySection({ children }: { children: React.ReactNode }) {
  const { ref, isIntersecting } = useIntersectionObserver({
    rootMargin: "100px",
    triggerOnce: true,
  });

  return (
    <div ref={ref}>{isIntersecting ? children : <Skeleton height={400} />}</div>
  );
}

// Usage: Sticky header detection
function Header() {
  const { ref, isIntersecting } = useIntersectionObserver({
    threshold: 1,
    rootMargin: "-1px 0px 0px 0px",
  });

  return (
    <>
      <div ref={ref} style={{ height: 0 }} />
      <header className={isIntersecting ? "" : "sticky"}>
        <nav>...</nav>
      </header>
    </>
  );
}
```

> [!tip]
> Set `triggerOnce: true` for lazy loading to avoid re-observing elements that have already loaded.

---

## Key Takeaways

- `IntersectionObserver` replaces `scroll` listeners for visibility detection
- `rootMargin` lets you trigger **before** elements enter the viewport (pre-loading)
- `threshold` controls at which visibility percentage the callback fires
- Use for **lazy loading**, **infinite scroll**, **scroll animations**, and **analytics tracking**
- Always `unobserve` or `disconnect` when observation is no longer needed
- Use native `loading="lazy"` for simple image lazy loading
