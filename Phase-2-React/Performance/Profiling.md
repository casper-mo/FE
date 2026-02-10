# Profiler API and React DevTools Performance Tab

## Overview

React provides built-in tools to **measure rendering performance**: the `<Profiler>` component API and the React DevTools Profiler tab. These let you identify slow renders, excessive re-renders, and optimization opportunities.

---

## The `<Profiler>` Component

The `<Profiler>` component measures rendering performance of its subtree **programmatically**.

### Basic Usage

```tsx
import { Profiler } from "react";

function onRenderCallback(
  id: string,                // Profiler tree "id"
  phase: "mount" | "update", // "mount" or "update"
  actualDuration: number,    // Time spent rendering the committed update (ms)
  baseDuration: number,      // Estimated time to render the entire subtree without memoization
  startTime: number,         // When React began rendering this update
  commitTime: number         // When React committed this update
) {
  console.table({ id, phase, actualDuration, baseDuration, startTime, commitTime });
}

function App() {
  return (
    <Profiler id="App" onRender={onRenderCallback}>
      <Header />
      <Main />
      <Footer />
    </Profiler>
  );
}
```

### Key Properties Explained

| Property | Description |
|---|---|
| `id` | Identifies which `<Profiler>` tree fired |
| `phase` | `"mount"` = first render, `"update"` = re-render |
| `actualDuration` | Time (ms) React spent rendering. **Lower is better.** |
| `baseDuration` | Time (ms) to render without any memoization. Compare with `actualDuration` to see memoization benefit. |
| `startTime` | Timestamp when the render began |
| `commitTime` | Timestamp when the render committed to the DOM |

> [!tip] actualDuration vs baseDuration
> If `actualDuration` is much less than `baseDuration`, your memoization is working well. If they're similar, memoization isn't helping or hasn't been applied.

### Nested Profilers

Profile specific sections independently:

```tsx
function App() {
  return (
    <Profiler id="App" onRender={onRender}>
      <Profiler id="Sidebar" onRender={onRender}>
        <Sidebar />
      </Profiler>
      <Profiler id="MainContent" onRender={onRender}>
        <MainContent />
      </Profiler>
    </Profiler>
  );
}
```

### Logging to Analytics

```tsx
function onRender(
  id: string,
  phase: string,
  actualDuration: number
) {
  // Send slow renders to analytics
  if (actualDuration > 16) {
    // Slower than 1 frame (60fps)
    analytics.track("slow_render", {
      component: id,
      phase,
      duration: actualDuration,
    });
  }
}
```

> [!warning] Production Profiling
> By default, `<Profiler>` is stripped in production builds. To enable it in production, use the profiling build:
> ```bash
> # React profiling build
> npm install --save react@experimental react-dom@experimental
> # Or use the profiling bundle
> # react-dom/profiling
> ```

---

## React DevTools Profiler Tab

The React DevTools browser extension includes a **Profiler** tab that provides a visual analysis of renders.

### Setting Up

1. Install [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools) extension
2. Open your app in development mode
3. Open DevTools → **Profiler** tab

### Recording a Profile

1. Click the **record** button (blue circle)
2. Interact with your app (click buttons, type, navigate)
3. Click **stop** recording
4. Analyze the results

---

## Flamegraph View

The **Flamegraph** shows a hierarchical view of what rendered and how long each component took:

```
App (2.1ms)
├── Header (0.1ms)        ← Fast, gray = didn't re-render
├── SearchBar (0.3ms)     ← Yellow = moderate
├── ProductList (15.2ms)  ← Red/orange = slow!
│   ├── ProductCard (0.5ms) × 50
│   └── ...
└── Footer (0.1ms)        ← Gray = didn't re-render
```

### Reading the Flamegraph

- **Bar width** = render duration (wider = slower)
- **Color coding**:
  - **Gray** = didn't render in this commit
  - **Blue/Green** = fast render
  - **Yellow** = moderate render
  - **Orange/Red** = slow render
- Click any bar to see detailed timing info

---

## Ranked Chart View

Shows components **sorted by render time** (slowest first). This is the fastest way to find bottlenecks:

```
1. ProductList      — 15.2ms
2. SearchResults    — 8.1ms
3. DataTable        — 5.3ms
4. ProductCard ×50  — 0.5ms each (25ms total)
5. SearchBar        — 0.3ms
```

> [!tip] Start with Ranked View
> The Ranked chart immediately shows your biggest bottlenecks. Focus optimization efforts on the top items.

---

## Identifying Slow Renders

### Common Patterns to Look For

**1. Components that re-render when they shouldn't:**

Check the "Why did this render?" section in DevTools:
- Props changed
- State changed
- Parent re-rendered
- Context changed

**2. Large lists rendering entirely on small changes:**

```
ProductList (50 items) re-renders because:
→ Parent state changed
→ All 50 ProductCards re-render
```

Fix: `React.memo` on `ProductCard` + stable callbacks

**3. Expensive computations on every render:**

```
DataTable re-renders in 8ms because:
→ Sorting 10,000 rows every render
```

Fix: `useMemo` for the sort operation

### Profiler Settings

Enable useful settings in React DevTools:

- **"Highlight updates when components render"** — Shows colored borders around re-rendering components in real-time
- **"Record why each component rendered while profiling"** — Adds render reason to profiler data

---

## why-did-you-render Library

A library that **logs** when components re-render and **why**, including when re-renders seem unnecessary.

### Setup

```bash
npm install @welldone-software/why-did-you-render
```

```tsx
// wdyr.ts — MUST be imported before React
import React from "react";

if (process.env.NODE_ENV === "development") {
  const whyDidYouRender = require("@welldone-software/why-did-you-render");
  whyDidYouRender(React, {
    trackAllPureComponents: true, // Track all React.memo components
    trackHooks: true,             // Track hook changes
    logOnDifferentValues: true,   // Log even when values changed
  });
}
```

```tsx
// main.tsx
import "./wdyr"; // Import FIRST
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

ReactDOM.createRoot(document.getElementById("root")!).render(<App />);
```

### Tracking Specific Components

```tsx
const MyComponent = memo(function MyComponent(props: Props) {
  return <div>{props.name}</div>;
});

// Enable tracking for this component
MyComponent.whyDidYouRender = true;
```

### Console Output

```
MyComponent re-rendered because of props changes:
  prev props: { name: "Ali", style: { color: "red" } }
  next props: { name: "Ali", style: { color: "red" } }
  
  Note: style is a new object reference but has the same values.
  Consider memoizing this prop.
```

> [!warning] Development Only
> `why-did-you-render` should **never** be included in production builds. Guard it with `process.env.NODE_ENV === "development"`.

---

## Performance Profiling Workflow

```
1. Reproduce the performance issue
2. Record a Profiler session
3. Check Ranked view → find slowest components
4. Check Flamegraph → understand render tree
5. Check "Why did this render?" → find unnecessary renders
6. Apply fixes (memo, useMemo, useCallback, composition)
7. Re-record and compare
```

---

## Practical Example: Before and After

### Before Profiling

```tsx
function Dashboard({ data }) {
  const sorted = data.sort((a, b) => b.value - a.value); // Sorts on EVERY render
  const total = data.reduce((sum, d) => sum + d.value, 0); // Recalculates EVERY render

  return (
    <div>
      <Summary total={total} />
      <Chart data={sorted} />
      <Table data={sorted} onRowClick={(row) => console.log(row)} />
    </div>
  );
}
```

### After Profiling Reveals Issues

```tsx
const MemoizedTable = memo(Table);

function Dashboard({ data }) {
  const sorted = useMemo(
    () => [...data].sort((a, b) => b.value - a.value),
    [data]
  );

  const total = useMemo(
    () => data.reduce((sum, d) => sum + d.value, 0),
    [data]
  );

  const handleRowClick = useCallback((row: DataRow) => {
    console.log(row);
  }, []);

  return (
    <div>
      <Summary total={total} />
      <Chart data={sorted} />
      <MemoizedTable data={sorted} onRowClick={handleRowClick} />
    </div>
  );
}
```

---

## Key Takeaways

1. **Always profile before optimizing** — don't guess where bottlenecks are
2. `<Profiler>` provides programmatic access; DevTools Profiler provides visual analysis
3. **Ranked view** quickly shows the slowest components
4. **Flamegraph** shows the render tree structure and timing
5. Enable "Record why each component rendered" in DevTools settings
6. `why-did-you-render` identifies unnecessary re-renders caused by unstable references
7. Compare `actualDuration` vs `baseDuration` to measure memoization effectiveness
8. Target **16ms per frame** (60fps) — anything above is a potential performance issue
