# Navigation API and View Transitions

## Overview

The **Navigation API** provides a modern way to handle client-side routing, replacing `history.pushState` / `popstate` hacks. The **View Transitions API** enables smooth animated transitions between DOM states (page navigations or UI changes).

---

## Navigation API

> [!note]
> The Navigation API is available in Chrome 102+ and provides a better developer experience than the History API for SPAs.

### Basic Navigation

```typescript
// Navigate programmatically
navigation.navigate("/about");

// Navigate with state
navigation.navigate("/product/123", {
  state: { fromList: true },
  info: { scrollPosition: window.scrollY },
});

// Replace current entry (no new history entry)
navigation.navigate("/login", { history: "replace" });
```

### Intercepting Navigation

```typescript
// Intercept all navigations
navigation.addEventListener("navigate", (event: NavigateEvent) => {
  // Only handle same-origin navigations
  if (!event.canIntercept) return;

  const url = new URL(event.destination.url);

  // Route matching
  if (url.pathname.startsWith("/products/")) {
    event.intercept({
      async handler() {
        const productId = url.pathname.split("/")[2];
        const data = await fetch(`/api/products/${productId}`).then((r) =>
          r.json(),
        );
        renderProductPage(data);
      },
      focusReset: "manual",
      scroll: "manual",
    });
  }
});
```

### Navigation Info and State

```typescript
// Access current entry
console.log(navigation.currentEntry?.url);
console.log(navigation.currentEntry?.getState());

// Listen for current entry changes
navigation.addEventListener("currententrychange", (event) => {
  console.log("Navigated to:", navigation.currentEntry?.url);
  console.log("Traversal:", event.navigationType); // 'push', 'replace', 'traverse', 'reload'
});

// History traversal
navigation.back();
navigation.forward();
navigation.traverseTo(entry.key); // Navigate to specific history entry
```

### Navigation Entries

```typescript
// Get all history entries
const entries = navigation.entries();
entries.forEach((entry) => {
  console.log(entry.url, entry.key, entry.index);
});

// Check if we can go back/forward
console.log(navigation.canGoBack);
console.log(navigation.canGoForward);
```

### SPA Router with Navigation API

```typescript
class AppRouter {
  private routes: Map<
    string,
    (params: Record<string, string>) => Promise<void>
  > = new Map();

  constructor() {
    navigation.addEventListener("navigate", (event: NavigateEvent) => {
      if (!event.canIntercept) return;

      const url = new URL(event.destination.url);
      const { handler, params } = this.matchRoute(url.pathname);

      if (handler) {
        event.intercept({
          async handler() {
            await handler(params);
            // Scroll to top on new navigation
            if (event.navigationType !== "traverse") {
              window.scrollTo(0, 0);
            }
          },
        });
      }
    });
  }

  addRoute(
    pattern: string,
    handler: (params: Record<string, string>) => Promise<void>,
  ) {
    this.routes.set(pattern, handler);
  }

  private matchRoute(pathname: string) {
    for (const [pattern, handler] of this.routes) {
      const regex = new RegExp(
        "^" + pattern.replace(/:(\w+)/g, "(?<$1>[^/]+)") + "$",
      );
      const match = pathname.match(regex);
      if (match) {
        return { handler, params: match.groups || {} };
      }
    }
    return { handler: null, params: {} };
  }
}

// Usage
const router = new AppRouter();
router.addRoute("/", async () => renderHomePage());
router.addRoute("/products/:id", async ({ id }) => {
  const product = await fetchProduct(id);
  renderProductPage(product);
});
```

---

## View Transitions API

The View Transitions API enables smooth transitions between two DOM states.

### Basic Same-Document Transition

```typescript
// Simple transition — browser handles the animation
async function updatePage(newContent: string) {
  if (!document.startViewTransition) {
    // Fallback for unsupported browsers
    document.getElementById("content")!.innerHTML = newContent;
    return;
  }

  const transition = document.startViewTransition(() => {
    document.getElementById("content")!.innerHTML = newContent;
  });

  // Wait for transition to finish
  await transition.finished;
}
```

### Default Animation

By default, the View Transitions API applies a **cross-fade** between old and new states.

```css
/* Default view transition pseudo-elements */
::view-transition {
  /* The root transition group */
}

::view-transition-old(root) {
  /* The snapshot of the old page — fades out */
  animation: fade-out 0.25s ease;
}

::view-transition-new(root) {
  /* The snapshot of the new page — fades in */
  animation: fade-in 0.25s ease;
}
```

### Custom CSS Transitions

```css
/* Slide transition */
@keyframes slide-from-right {
  from {
    transform: translateX(100%);
  }
}

@keyframes slide-to-left {
  to {
    transform: translateX(-100%);
  }
}

::view-transition-old(root) {
  animation: slide-to-left 0.3s ease forwards;
}

::view-transition-new(root) {
  animation: slide-from-right 0.3s ease forwards;
}

/* Reduce motion for accessibility */
@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(root),
  ::view-transition-new(root) {
    animation: none;
  }
}
```

### Named View Transitions

Named transitions let you animate **specific elements** independently.

```html
<!-- Mark elements for individual transitions -->
<header style="view-transition-name: header;">My App</header>
<main style="view-transition-name: main-content;">
  <img style="view-transition-name: hero-image;" src="/photo.jpg" />
</main>
```

```css
/* Header stays in place */
::view-transition-old(header),
::view-transition-new(header) {
  animation: none;
}

/* Hero image morphs between positions */
::view-transition-old(hero-image) {
  animation: fade-out 0.3s ease;
}

::view-transition-new(hero-image) {
  animation: fade-in 0.3s ease;
}

/* Main content slides */
::view-transition-old(main-content) {
  animation: slide-to-left 0.3s ease;
}

::view-transition-new(main-content) {
  animation: slide-from-right 0.3s ease;
}
```

> [!warning]
> Each `view-transition-name` must be **unique** on the page at any given time. Duplicate names will break the transition.

---

## SPA Transitions (Navigation + View Transitions)

```typescript
// Combine Navigation API + View Transitions
navigation.addEventListener("navigate", (event: NavigateEvent) => {
  if (!event.canIntercept) return;

  const url = new URL(event.destination.url);

  event.intercept({
    async handler() {
      const response = await fetch(url.pathname);
      const html = await response.text();

      // Animate the transition
      if (document.startViewTransition) {
        const transition = document.startViewTransition(() => {
          document.getElementById("app")!.innerHTML = html;
        });
        await transition.finished;
      } else {
        document.getElementById("app")!.innerHTML = html;
      }
    },
  });
});
```

### Directional Transitions

```typescript
// Set direction based on navigation type
navigation.addEventListener("navigate", (event: NavigateEvent) => {
  const fromIndex = navigation.currentEntry?.index ?? 0;
  const toEntry = event.destination;

  // Determine direction for back/forward navigations
  if (event.navigationType === "traverse") {
    const entries = navigation.entries();
    const toIndex = entries.findIndex((e) => e.key === toEntry.key);
    const direction = toIndex > fromIndex ? "forward" : "backward";
    document.documentElement.dataset.navDirection = direction;
  } else {
    document.documentElement.dataset.navDirection = "forward";
  }
});
```

```css
/* Direction-aware transitions */
[data-nav-direction="forward"] ::view-transition-old(root) {
  animation: slide-to-left 0.3s ease;
}
[data-nav-direction="forward"] ::view-transition-new(root) {
  animation: slide-from-right 0.3s ease;
}

[data-nav-direction="backward"] ::view-transition-old(root) {
  animation: slide-to-right 0.3s ease;
}
[data-nav-direction="backward"] ::view-transition-new(root) {
  animation: slide-from-left 0.3s ease;
}

@keyframes slide-to-right {
  to {
    transform: translateX(100%);
  }
}
@keyframes slide-from-left {
  from {
    transform: translateX(-100%);
  }
}
```

---

## Next.js Integration

### View Transitions in Next.js (App Router)

```tsx
"use client";
import { useRouter } from "next/navigation";
import { useCallback } from "react";

function useViewTransitionRouter() {
  const router = useRouter();

  const push = useCallback(
    (href: string) => {
      if (!document.startViewTransition) {
        router.push(href);
        return;
      }

      document.startViewTransition(() => {
        router.push(href);
      });
    },
    [router],
  );

  return { push };
}

// Usage
function ProductCard({ product }: { product: Product }) {
  const { push } = useViewTransitionRouter();

  return (
    <div
      onClick={() => push(`/products/${product.id}`)}
      style={{ viewTransitionName: `product-${product.id}` }}
    >
      <img src={product.image} alt={product.name} />
      <h3>{product.name}</h3>
    </div>
  );
}
```

> [!tip]
> Next.js is actively working on built-in View Transition support. Check the Next.js docs for the latest API. The experimental `viewTransition` flag may be available in your version.

### CSS for Cross-Page Morphing

```css
/* Product image morphs from list to detail view */
.product-card img {
  view-transition-name: product-image;
}

.product-detail img {
  view-transition-name: product-image;
}

::view-transition-group(product-image) {
  animation-duration: 0.4s;
  animation-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## Cross-Document View Transitions (MPA)

> [!note]
> Cross-document (MPA) view transitions are available in Chrome 126+ and require opting in via CSS.

```css
/* Enable cross-document transitions */
@view-transition {
  navigation: auto;
}

/* Same CSS pseudo-elements work */
::view-transition-old(root) {
  animation: fade-out 0.3s ease;
}
::view-transition-new(root) {
  animation: fade-in 0.3s ease;
}
```

---

## Browser Support

| Feature              | Chrome | Firefox | Safari |
| -------------------- | ------ | ------- | ------ |
| Navigation API       | 102+   | ❌      | ❌     |
| View Transitions SPA | 111+   | ❌      | 18+    |
| View Transitions MPA | 126+   | ❌      | ❌     |

> [!warning]
> Always implement **progressive enhancement** — check for API support before using these features.

```typescript
// Feature detection
const supportsNavigation = "navigation" in window;
const supportsViewTransitions = "startViewTransition" in document;
```

---

## Key Takeaways

- **Navigation API** replaces `history.pushState/popstate` with a cleaner model
- **View Transitions API** enables animated transitions between DOM states
- Use `view-transition-name` for element-level morph animations
- Always provide graceful fallbacks — these APIs have limited browser support
- Respect `prefers-reduced-motion` for accessibility
- Next.js has experimental support for view transitions
