# LCP, INP, CLS — Core Web Vitals

## Overview

Core Web Vitals are Google's key metrics for measuring real-world user experience. They focus on **loading**, **interactivity**, and **visual stability**.

| Metric | Measures         | Good    | Needs Improvement | Poor    |
| ------ | ---------------- | ------- | ----------------- | ------- |
| LCP    | Loading speed    | ≤ 2.5s  | 2.5s – 4s         | > 4s    |
| INP    | Responsiveness   | ≤ 200ms | 200ms – 500ms     | > 500ms |
| CLS    | Visual stability | ≤ 0.1   | 0.1 – 0.25        | > 0.25  |

---

## LCP — Largest Contentful Paint

LCP measures the time from when the page starts loading to when the **largest content element** is rendered in the viewport.

### What Counts as LCP?

- `<img>` elements
- `<image>` inside SVG
- `<video>` poster images
- Elements with `background-image` via CSS
- Block-level text elements (`<p>`, `<h1>`, etc.)

> [!note]
> LCP does **not** include elements that extend beyond the viewport or elements with zero opacity.

### Common LCP Issues

1. **Slow server response** — high TTFB
2. **Render-blocking CSS/JS** — delays parsing
3. **Slow resource load** — large images, fonts
4. **Client-side rendering** — content only after JS executes

### Optimization Techniques

```html
<!-- 1. Preload the LCP image -->
<link rel="preload" as="image" href="/hero-image.webp" fetchpriority="high" />

<!-- 2. Use modern image formats -->
<picture>
  <source srcset="/hero.avif" type="image/avif" />
  <source srcset="/hero.webp" type="image/webp" />
  <img
    src="/hero.jpg"
    alt="Hero"
    width="1200"
    height="600"
    fetchpriority="high"
  />
</picture>

<!-- 3. Inline critical CSS -->
<style>
  .hero {
    display: flex;
    align-items: center;
    min-height: 60vh;
  }
  .hero img {
    width: 100%;
    height: auto;
  }
</style>

<!-- 4. Defer non-critical JS -->
<script src="/analytics.js" defer></script>
```

```typescript
// Server: Reduce TTFB with caching headers
// next.config.js
module.exports = {
  async headers() {
    return [
      {
        source: "/:path*",
        headers: [
          {
            key: "Cache-Control",
            value: "public, max-age=31536000, immutable",
          },
        ],
      },
    ];
  },
};
```

```tsx
// Next.js Image component handles LCP optimization
import Image from "next/image";

export function HeroSection() {
  return (
    <section className="hero">
      {/* priority prop adds preload + fetchpriority="high" */}
      <Image
        src="/hero.webp"
        alt="Hero banner"
        width={1200}
        height={600}
        priority
        sizes="100vw"
      />
    </section>
  );
}
```

> [!tip]
> Always add `priority` to your above-the-fold `next/image` components. This tells Next.js to preload the image and set `fetchpriority="high"`.

---

## INP — Interaction to Next Paint

INP replaced FID (First Input Delay) as a Core Web Vital in March 2024. It measures the **latency of all interactions** throughout the page lifecycle, not just the first one.

### How INP Works

1. User interacts (click, tap, keypress)
2. Browser processes event handlers
3. Browser renders the next frame
4. INP = time from interaction to next paint

> [!warning]
> INP measures the **worst** interaction (approximately the 98th percentile). A single slow handler can tank your INP score.

### Optimization Techniques

```typescript
// BAD: Long-running synchronous handler blocks the main thread
button.addEventListener("click", () => {
  // 500ms of synchronous work
  const data = heavyComputation(largeDataset);
  updateUI(data);
});

// GOOD: Yield to the main thread using scheduler.yield()
button.addEventListener("click", async () => {
  // Show immediate visual feedback
  button.classList.add("loading");

  // Yield to let the browser paint
  await scheduler.yield();

  // Now do the heavy work
  const data = heavyComputation(largeDataset);
  updateUI(data);
});
```

```typescript
// Yield to main thread (polyfill for scheduler.yield)
function yieldToMain(): Promise<void> {
  return new Promise((resolve) => {
    setTimeout(resolve, 0);
  });
}

// Break up long tasks
async function processLargeArray(items: string[]) {
  const CHUNK_SIZE = 50;
  const results: string[] = [];

  for (let i = 0; i < items.length; i += CHUNK_SIZE) {
    const chunk = items.slice(i, i + CHUNK_SIZE);
    results.push(...chunk.map(processItem));

    // Yield every chunk to keep INP low
    if (i + CHUNK_SIZE < items.length) {
      await yieldToMain();
    }
  }

  return results;
}
```

```tsx
// React: Use useTransition for non-urgent updates
import { useState, useTransition } from "react";

function SearchResults() {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState<Item[]>([]);
  const [isPending, startTransition] = useTransition();

  function handleSearch(e: React.ChangeEvent<HTMLInputElement>) {
    const value = e.target.value;
    setQuery(value); // Urgent: update input immediately

    startTransition(() => {
      // Non-urgent: filter results without blocking input
      setResults(filterItems(value));
    });
  }

  return (
    <div>
      <input value={query} onChange={handleSearch} />
      {isPending ? <Spinner /> : <ResultList items={results} />}
    </div>
  );
}
```

```tsx
// React: Use useDeferredValue for expensive renders
import { useDeferredValue, useMemo } from "react";

function FilteredList({ items, filter }: Props) {
  const deferredFilter = useDeferredValue(filter);
  const isStale = filter !== deferredFilter;

  const filteredItems = useMemo(
    () => items.filter((item) => item.name.includes(deferredFilter)),
    [items, deferredFilter],
  );

  return (
    <div style={{ opacity: isStale ? 0.7 : 1 }}>
      {filteredItems.map((item) => (
        <Card key={item.id} item={item} />
      ))}
    </div>
  );
}
```

> [!tip]
> Use `useTransition` when you control the state update. Use `useDeferredValue` when you receive a value from a parent that you can't control.

---

## CLS — Cumulative Layout Shift

CLS measures the sum of all **unexpected layout shifts** during the page's lifecycle. A layout shift occurs when a visible element changes position between two rendered frames.

### What Causes Layout Shifts?

1. Images without dimensions
2. Ads, embeds, iframes without reserved space
3. Dynamically injected content above existing content
4. Web fonts causing FOIT/FOUT
5. DOM updates before response

### Fixing CLS

```html
<!-- 1. Always set width and height on images -->
<img src="/photo.jpg" alt="Photo" width="800" height="600" />

<!-- 2. Use aspect-ratio for responsive -->
<style>
  .video-wrapper {
    aspect-ratio: 16 / 9;
    width: 100%;
    background: #f0f0f0; /* placeholder color */
  }
</style>
<div class="video-wrapper">
  <iframe src="..." loading="lazy"></iframe>
</div>

<!-- 3. Reserve space for ads -->
<style>
  .ad-slot {
    min-height: 250px;
    background: #f9f9f9;
  }
</style>
<div class="ad-slot" id="ad-banner"></div>
```

```css
/* 4. Fix font-loading CLS with font-display */
@font-face {
  font-family: "CustomFont";
  src: url("/fonts/custom.woff2") format("woff2");
  font-display: optional; /* No FOUT, no layout shift */
}

/* Or use size-adjust to match fallback metrics */
@font-face {
  font-family: "CustomFont";
  src: url("/fonts/custom.woff2") format("woff2");
  font-display: swap;
  size-adjust: 105%;
  ascent-override: 90%;
  descent-override: 20%;
}
```

```tsx
// 5. Prevent CLS from dynamic content with containment
function NotificationBanner() {
  const [message, setMessage] = useState<string | null>(null);

  return (
    // Reserve space even when empty
    <div
      style={{
        minHeight: "48px",
        contain: "layout", // CSS containment
      }}
    >
      {message && <p className="notification">{message}</p>}
    </div>
  );
}
```

```tsx
// 6. Skeleton loading to prevent layout shifts
function ProductCard({ id }: { id: string }) {
  const { data, isLoading } = useQuery({ queryKey: ["product", id] });

  if (isLoading) {
    return (
      <div className="product-card">
        <div
          className="skeleton"
          style={{ width: "100%", aspectRatio: "1/1" }}
        />
        <div className="skeleton" style={{ width: "60%", height: "24px" }} />
        <div className="skeleton" style={{ width: "40%", height: "20px" }} />
      </div>
    );
  }

  return (
    <div className="product-card">
      <img src={data.image} alt={data.name} width={300} height={300} />
      <h3>{data.name}</h3>
      <p>{data.price}</p>
    </div>
  );
}
```

---

## Measuring Core Web Vitals

### Using the `web-vitals` Library

```typescript
import { onLCP, onINP, onCLS } from "web-vitals";

// Report to analytics
function sendToAnalytics(metric: { name: string; value: number; id: string }) {
  const body = JSON.stringify({
    name: metric.name,
    value: metric.value,
    id: metric.id,
  });

  // Use sendBeacon for reliability (fires even on page unload)
  if (navigator.sendBeacon) {
    navigator.sendBeacon("/api/vitals", body);
  } else {
    fetch("/api/vitals", { body, method: "POST", keepalive: true });
  }
}

onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
```

```tsx
// Next.js: Built-in web vitals reporting
// app/layout.tsx
import { useReportWebVitals } from "next/web-vitals";

export function WebVitalsReporter() {
  useReportWebVitals((metric) => {
    console.log(metric.name, metric.value);
    // Send to your analytics service
  });
  return null;
}
```

### Using PerformanceObserver

```typescript
// Observe LCP
const lcpObserver = new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const lastEntry = entries[entries.length - 1] as PerformanceEntry;
  console.log("LCP:", lastEntry.startTime);
});
lcpObserver.observe({ type: "largest-contentful-paint", buffered: true });

// Observe CLS
let clsValue = 0;
const clsObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as any[]) {
    if (!entry.hadRecentInput) {
      clsValue += entry.value;
    }
  }
  console.log("CLS:", clsValue);
});
clsObserver.observe({ type: "layout-shift", buffered: true });
```

### Tools for Measurement

| Tool               | Type        | Description                       |
| ------------------ | ----------- | --------------------------------- |
| PageSpeed Insights | Lab + Field | Google's analysis tool            |
| Chrome DevTools    | Lab         | Lighthouse panel, Performance tab |
| CrUX Dashboard     | Field       | Real user data from Chrome users  |
| web-vitals library | Field       | JS library for RUM measurement    |
| Search Console     | Field       | Core Web Vitals report            |

> [!tip]
> **Lab data** (Lighthouse) is useful for debugging. **Field data** (CrUX) reflects real user experience and is what Google uses for ranking.

---

## Key Takeaways

- **LCP** — Preload critical images, inline critical CSS, reduce server time
- **INP** — Break up long tasks, use `useTransition`, yield to main thread
- **CLS** — Always set image dimensions, reserve space, use `font-display: optional`
- Measure with `web-vitals` library and report to analytics
- Field data (CrUX) matters more than lab data for SEO
