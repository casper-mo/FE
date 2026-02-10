# Performance Observer API

## Overview

The `PerformanceObserver` API provides a way to **observe performance measurement events** and be notified of new entries as they are recorded. It replaces the older `performance.getEntries()` polling approach.

> [!note]
> `PerformanceObserver` is the recommended way to access performance data. It avoids polling and can capture entries even after they've been dispatched using the `buffered` option.

---

## Basic Usage

```typescript
const observer = new PerformanceObserver((list, observer) => {
  const entries = list.getEntries();
  entries.forEach((entry) => {
    console.log(`${entry.entryType}: ${entry.name} — ${entry.startTime}ms`);
  });
});

// Start observing
observer.observe({ entryTypes: ["resource", "paint"] });

// Stop observing
observer.disconnect();
```

---

## Entry Types

### `paint` — First Paint & First Contentful Paint

```typescript
const paintObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.name === "first-paint") {
      console.log("FP:", entry.startTime);
    }
    if (entry.name === "first-contentful-paint") {
      console.log("FCP:", entry.startTime);
    }
  }
});

paintObserver.observe({ type: "paint", buffered: true });
```

### `largest-contentful-paint` — LCP

```typescript
const lcpObserver = new PerformanceObserver((list) => {
  const entries = list.getEntries();
  // The last entry is the most accurate LCP
  const lcp = entries[entries.length - 1];
  console.log("LCP:", lcp.startTime, "ms");
  console.log("LCP element:", (lcp as any).element);
  console.log("LCP URL:", (lcp as any).url);
  console.log("LCP size:", (lcp as any).size);
});

lcpObserver.observe({ type: "largest-contentful-paint", buffered: true });
```

### `layout-shift` — CLS

```typescript
let clsValue = 0;
let clsEntries: PerformanceEntry[] = [];

const clsObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as any[]) {
    // Only count shifts without recent user input
    if (!entry.hadRecentInput) {
      clsValue += entry.value;
      clsEntries.push(entry);
    }
  }
  console.log("Current CLS:", clsValue);
  console.log(
    "Shifting elements:",
    clsEntries.map((e: any) => e.sources),
  );
});

clsObserver.observe({ type: "layout-shift", buffered: true });
```

### `longtask` — Long Tasks (>50ms)

```typescript
const longTaskObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("Long task detected:", {
      duration: entry.duration,
      startTime: entry.startTime,
      name: entry.name,
      // Attribution tells you what caused the long task
      attribution: (entry as any).attribution,
    });
  }
});

longTaskObserver.observe({ type: "longtask", buffered: true });
```

> [!warning]
> Long tasks block the main thread and directly impact INP. Any task over 50ms is considered "long" by the browser.

### `resource` — Resource Loading

```typescript
const resourceObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as PerformanceResourceTiming[]) {
    console.log("Resource loaded:", {
      name: entry.name,
      type: entry.initiatorType, // 'script', 'img', 'css', 'fetch', etc.
      duration: entry.duration,
      size: entry.transferSize,
      protocol: entry.nextHopProtocol,
      // Breakdown
      dns: entry.domainLookupEnd - entry.domainLookupStart,
      tcp: entry.connectEnd - entry.connectStart,
      ttfb: entry.responseStart - entry.requestStart,
      download: entry.responseEnd - entry.responseStart,
    });
  }
});

resourceObserver.observe({ type: "resource", buffered: true });
```

### `navigation` — Page Navigation Timing

```typescript
const navObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as PerformanceNavigationTiming[]) {
    console.log("Navigation timing:", {
      type: entry.type, // 'navigate', 'reload', 'back_forward', 'prerender'
      redirectTime: entry.redirectEnd - entry.redirectStart,
      dnsTime: entry.domainLookupEnd - entry.domainLookupStart,
      tcpTime: entry.connectEnd - entry.connectStart,
      ttfb: entry.responseStart - entry.requestStart,
      responseTime: entry.responseEnd - entry.responseStart,
      domParsing: entry.domInteractive - entry.responseEnd,
      domContentLoaded:
        entry.domContentLoadedEventEnd - entry.domContentLoadedEventStart,
      loadEvent: entry.loadEventEnd - entry.loadEventStart,
      totalTime: entry.loadEventEnd - entry.startTime,
    });
  }
});

navObserver.observe({ type: "navigation", buffered: true });
```

### `event` — Event Timing (for INP)

```typescript
const eventObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as any[]) {
    // Events with processing time > 100ms
    if (entry.duration > 100) {
      console.log("Slow event:", {
        name: entry.name, // 'click', 'keydown', etc.
        duration: entry.duration,
        processingStart: entry.processingStart,
        processingEnd: entry.processingEnd,
        startTime: entry.startTime,
        // Input delay = time before handler runs
        inputDelay: entry.processingStart - entry.startTime,
        // Processing time = handler execution
        processingTime: entry.processingEnd - entry.processingStart,
        // Presentation delay = time after handler to paint
        presentationDelay:
          entry.startTime + entry.duration - entry.processingEnd,
        target: entry.target,
      });
    }
  }
});

eventObserver.observe({ type: "event", buffered: true, durationThreshold: 16 });
```

---

## Buffered Entries

The `buffered: true` option retrieves entries that were recorded **before** the observer was created.

```typescript
// Without buffered: misses early entries
observer.observe({ type: "paint" }); // ❌ may miss FCP

// With buffered: catches all entries
observer.observe({ type: "paint", buffered: true }); // ✅ catches FCP
```

> [!tip]
> Always use `buffered: true` for metrics like LCP, FCP, and CLS that fire early in the page lifecycle.

---

## Measuring Custom Performance

### `performance.mark()` and `performance.measure()`

```typescript
// Mark the start of an operation
performance.mark("data-fetch-start");

const data = await fetch("/api/products").then((r) => r.json());

// Mark the end
performance.mark("data-fetch-end");

// Create a measure between two marks
performance.measure("data-fetch", "data-fetch-start", "data-fetch-end");

// Observe custom measures
const measureObserver = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(`${entry.name}: ${entry.duration.toFixed(2)}ms`);
  }
});

measureObserver.observe({ type: "measure", buffered: true });
```

### React Component Render Timing

```tsx
import { useEffect, useRef } from "react";

function useRenderTiming(componentName: string) {
  const renderCount = useRef(0);

  useEffect(() => {
    renderCount.current++;
    const markName = `${componentName}-render-${renderCount.current}`;
    performance.mark(markName);

    return () => {
      performance.measure(`${componentName}-render-duration`, markName);
    };
  });
}

// Usage
function ProductList() {
  useRenderTiming("ProductList");
  return <div>...</div>;
}
```

---

## Reporting to Analytics

```typescript
type WebVitalMetric = {
  name: string;
  value: number;
  rating: "good" | "needs-improvement" | "poor";
  delta: number;
  id: string;
};

function getVitalRating(name: string, value: number): string {
  const thresholds: Record<string, [number, number]> = {
    LCP: [2500, 4000],
    INP: [200, 500],
    CLS: [0.1, 0.25],
    FCP: [1800, 3000],
    TTFB: [800, 1800],
  };
  const [good, poor] = thresholds[name] || [0, 0];
  if (value <= good) return "good";
  if (value <= poor) return "needs-improvement";
  return "poor";
}

function reportVitals() {
  const vitals: Record<string, number> = {};

  // Collect all vitals
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      vitals[entry.entryType] = entry.startTime;
    }
  });

  observer.observe({
    entryTypes: ["paint", "largest-contentful-paint", "layout-shift"],
  });

  // Send on page hide (covers tab close, navigation)
  document.addEventListener("visibilitychange", () => {
    if (document.visibilityState === "hidden") {
      const body = JSON.stringify(vitals);
      navigator.sendBeacon("/api/analytics/vitals", body);
    }
  });
}
```

> [!tip]
> Always report metrics on `visibilitychange` (when `hidden`) rather than `beforeunload`. The `visibilitychange` event is more reliable, especially on mobile.

---

## Supported Entry Types Reference

| Entry Type                 | Description                    |
| -------------------------- | ------------------------------ |
| `paint`                    | FP, FCP                        |
| `largest-contentful-paint` | LCP element rendering          |
| `layout-shift`             | Layout instability             |
| `longtask`                 | Tasks > 50ms                   |
| `resource`                 | Resource fetch timing          |
| `navigation`               | Page navigation timing         |
| `event`                    | Input event timing (INP)       |
| `mark`                     | Custom `performance.mark()`    |
| `measure`                  | Custom `performance.measure()` |
| `element`                  | Element render timing          |

---

## Key Takeaways

- Use `PerformanceObserver` instead of `performance.getEntries()` polling
- Always pass `buffered: true` at observation time to catch early entries
- Use `performance.mark()` / `performance.measure()` for custom timing
- Report metrics via `navigator.sendBeacon` on `visibilitychange`
- Use `entryType: 'event'` with `durationThreshold` to catch slow interactions
