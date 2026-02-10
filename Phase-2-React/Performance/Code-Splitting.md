# Code Splitting in React

## Overview

Code splitting is the practice of breaking your JavaScript bundle into smaller chunks that are loaded **on demand** rather than all at once. This reduces the initial load time by only sending the code the user actually needs.

---

## Dynamic Imports

JavaScript supports dynamic `import()` which returns a promise. Bundlers (Webpack, Vite, etc.) automatically create a **separate chunk** for the dynamically imported module.

```tsx
// Static import — included in main bundle
import { heavyFunction } from "./heavy";

// Dynamic import — creates a separate chunk, loaded on demand
const module = await import("./heavy");
module.heavyFunction();
```

---

## React.lazy — Component-Level Splitting

`React.lazy` lets you **lazily load a component** using dynamic import. The component is only fetched when it's first rendered.

### Basic Usage

```tsx
import { lazy, Suspense } from "react";

// This creates a separate chunk for Dashboard
const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Dashboard />
    </Suspense>
  );
}
```

> [!tip] How It Works
> 1. `React.lazy(() => import("./Dashboard"))` — tells React to lazy-load this component
> 2. When `<Dashboard />` is first rendered, React calls the import function
> 3. While the chunk is loading, `<Suspense>` shows the fallback
> 4. Once loaded, React renders the component normally
> 5. Subsequent renders use the cached module

---

## Suspense Fallbacks

`Suspense` catches the loading state of lazy components and shows a fallback UI:

```tsx
function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <LazyComponent />
    </Suspense>
  );
}
```

### Multiple Suspense Boundaries

You can nest `Suspense` boundaries for granular loading states:

```tsx
function App() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Header />
      <main>
        <Suspense fallback={<SidebarSkeleton />}>
          <LazySidebar />
        </Suspense>
        <Suspense fallback={<ContentSkeleton />}>
          <LazyContent />
        </Suspense>
      </main>
    </Suspense>
  );
}
```

> [!warning] Suspense Boundary Placement
> If a lazy component doesn't have a `Suspense` ancestor, React will throw an error. Always wrap lazy components inside a `Suspense` boundary.

---

## Route-Based Splitting

The most common and impactful code splitting strategy — split by **routes**:

### With React Router

```tsx
import { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

const Home = lazy(() => import("./pages/Home"));
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings = lazy(() => import("./pages/Settings"));
const Profile = lazy(() => import("./pages/Profile"));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/settings" element={<Settings />} />
          <Route path="/profile" element={<Profile />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

> [!tip] Why Route-Based Splitting is the Best Starting Point
> - Users navigate one page at a time
> - Each page typically has unique dependencies
> - Natural chunking boundary — each route is independent
> - Biggest impact on initial load time

---

## Named Exports with React.lazy

`React.lazy` expects a **default export**. For named exports, use a wrapper:

```tsx
// utils/math.ts
export const Calculator = () => <div>Calculator</div>;

// Wrap named export in a default export
const LazyCalculator = lazy(() =>
  import("./utils/math").then((module) => ({
    default: module.Calculator,
  }))
);
```

---

## Preloading Components

Don't wait until the user clicks — **preload** chunks ahead of time:

### Preload on Hover

```tsx
const Dashboard = lazy(() => import("./pages/Dashboard"));

// Separate preload function
const preloadDashboard = () => import("./pages/Dashboard");

function Nav() {
  return (
    <Link
      to="/dashboard"
      onMouseEnter={preloadDashboard}
      onFocus={preloadDashboard}
    >
      Dashboard
    </Link>
  );
}
```

### Preload After Initial Load

```tsx
// Preload non-critical routes after main content loads
useEffect(() => {
  const timer = setTimeout(() => {
    import("./pages/Settings");
    import("./pages/Profile");
  }, 3000); // Preload after 3 seconds

  return () => clearTimeout(timer);
}, []);
```

### Preload on Route Proximity

```tsx
function SidebarLink({ to, preload, children }) {
  return (
    <Link
      to={to}
      onMouseEnter={() => preload()}
    >
      {children}
    </Link>
  );
}

// Usage
<SidebarLink to="/analytics" preload={() => import("./pages/Analytics")}>
  Analytics
</SidebarLink>
```

---

## Component-Level Splitting (Beyond Routes)

Split heavy components within a page:

```tsx
const HeavyChart = lazy(() => import("./components/HeavyChart"));
const MarkdownEditor = lazy(() => import("./components/MarkdownEditor"));

function Dashboard() {
  const [showChart, setShowChart] = useState(false);
  const [showEditor, setShowEditor] = useState(false);

  return (
    <div>
      <h1>Dashboard</h1>

      <button onClick={() => setShowChart(true)}>Show Chart</button>
      {showChart && (
        <Suspense fallback={<ChartSkeleton />}>
          <HeavyChart />
        </Suspense>
      )}

      <button onClick={() => setShowEditor(true)}>Open Editor</button>
      {showEditor && (
        <Suspense fallback={<EditorSkeleton />}>
          <MarkdownEditor />
        </Suspense>
      )}
    </div>
  );
}
```

---

## Webpack Magic Comments

Control chunk names and loading behavior with Webpack:

```tsx
const Dashboard = lazy(
  () => import(/* webpackChunkName: "dashboard" */ "./pages/Dashboard")
);

// Prefetch — load in idle time (low priority)
const Settings = lazy(
  () => import(/* webpackPrefetch: true */ "./pages/Settings")
);

// Preload — load immediately (high priority)
const Profile = lazy(
  () => import(/* webpackPreload: true */ "./pages/Profile")
);
```

> [!tip] Prefetch vs Preload
> - **Prefetch**: "We might need this later" → loads during browser idle time
> - **Preload**: "We need this soon" → loads immediately alongside the current chunk

---

## Error Handling with Error Boundaries

Handle chunk load failures gracefully:

```tsx
import { Component, lazy, Suspense } from "react";

class ChunkErrorBoundary extends Component<
  { children: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  handleRetry = () => {
    this.setState({ hasError: false });
  };

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <p>Failed to load. Check your connection.</p>
          <button onClick={this.handleRetry}>Retry</button>
        </div>
      );
    }
    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <ChunkErrorBoundary>
      <Suspense fallback={<Loading />}>
        <LazyPage />
      </Suspense>
    </ChunkErrorBoundary>
  );
}
```

---

## Key Takeaways

1. **Route-based splitting** is the best starting point — biggest impact, natural boundaries
2. Use `React.lazy` + `Suspense` for declarative lazy loading
3. **Preload** chunks on hover/focus for instant navigation feel
4. Nest `Suspense` boundaries for granular loading states
5. Use **error boundaries** to handle chunk load failures
6. For named exports, wrap with `.then(m => ({ default: m.Name }))`
7. Webpack magic comments (`webpackPrefetch`, `webpackChunkName`) give fine-grained control
8. Don't over-split — each chunk has HTTP overhead. Find the right granularity
