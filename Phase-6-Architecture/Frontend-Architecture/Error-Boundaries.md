# Error Boundary Strategies and Error Recovery

## What Are Error Boundaries?

Error boundaries are React components (or Next.js conventions) that **catch JavaScript errors** in their child component tree, log them, and display a fallback UI instead of crashing the entire app.

> [!info] Key Limitation
> Error boundaries catch errors during **rendering**, **lifecycle methods**, and **constructors**. They do NOT catch errors in event handlers, async code, or server-side rendering (use try/catch for those).

---

## Next.js App Router: `error.tsx`

In the App Router, create an `error.tsx` file in any route segment to handle errors for that segment and its children.

```typescript
// app/dashboard/error.tsx
'use client'; // Error boundaries MUST be client components

import { useEffect } from 'react';

export default function DashboardError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Log to monitoring service
    console.error('Dashboard error:', error);
  }, [error]);

  return (
    <div className="flex flex-col items-center justify-center min-h-[400px] gap-4">
      <div className="text-center">
        <h2 className="text-2xl font-bold text-red-600">Something went wrong</h2>
        <p className="text-gray-600 mt-2">{error.message || 'An unexpected error occurred'}</p>
        {error.digest && (
          <p className="text-xs text-gray-400 mt-1">Error ID: {error.digest}</p>
        )}
      </div>
      <button
        onClick={reset}
        className="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition"
      >
        Try Again
      </button>
    </div>
  );
}
```

> [!tip] `reset()` Function
> Calling `reset()` re-renders the error boundary's children, giving React a chance to render successfully. Works great for transient errors (network issues, race conditions).

### `global-error.tsx` — Root-Level Error Boundary

```typescript
// app/global-error.tsx
'use client';

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <html>
      <body>
        <div className="flex flex-col items-center justify-center min-h-screen">
          <h1 className="text-3xl font-bold">Something went wrong!</h1>
          <p className="text-gray-500 mt-2">{error.message}</p>
          <button
            onClick={reset}
            className="mt-4 px-6 py-2 bg-blue-600 text-white rounded-lg"
          >
            Try Again
          </button>
        </div>
      </body>
    </html>
  );
}
```

> [!warning] `global-error.tsx` Replaces the Root Layout
> It must define its own `<html>` and `<body>` tags because it replaces `layout.tsx` when an error occurs at the root level.

---

## Custom ErrorBoundary Component (Class-Based)

For fine-grained control outside of Next.js route boundaries:

```typescript
// components/ErrorBoundary.tsx
import React, { Component, type ErrorInfo, type ReactNode } from 'react';

interface ErrorBoundaryProps {
  children: ReactNode;
  fallback?: ReactNode | ((error: Error, reset: () => void) => ReactNode);
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo): void {
    this.props.onError?.(error, errorInfo);
  }

  reset = () => {
    this.setState({ hasError: false, error: null });
  };

  render() {
    if (this.state.hasError && this.state.error) {
      if (typeof this.props.fallback === 'function') {
        return this.props.fallback(this.state.error, this.reset);
      }
      return this.props.fallback ?? <DefaultFallback error={this.state.error} reset={this.reset} />;
    }
    return this.props.children;
  }
}

function DefaultFallback({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div className="p-6 bg-red-50 border border-red-200 rounded-lg">
      <h3 className="text-lg font-semibold text-red-800">Something went wrong</h3>
      <p className="text-red-600 mt-1">{error.message}</p>
      <button
        onClick={reset}
        className="mt-3 px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
      >
        Retry
      </button>
    </div>
  );
}
```

### Usage

```typescript
// Wrap a specific widget
<ErrorBoundary
  fallback={(error, reset) => (
    <div>
      <p>Chart failed to load: {error.message}</p>
      <button onClick={reset}>Retry</button>
    </div>
  )}
  onError={(error, info) => {
    Sentry.captureException(error, { extra: { componentStack: info.componentStack } });
  }}
>
  <AnalyticsChart />
</ErrorBoundary>
```

---

## Using `react-error-boundary` Library

A widely-used library that simplifies error boundaries:

```bash
npm install react-error-boundary
```

```typescript
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error, resetErrorBoundary }: { error: Error; resetErrorBoundary: () => void }) {
  return (
    <div role="alert" className="p-4 bg-red-50 rounded-md">
      <p className="font-medium text-red-800">Error:</p>
      <pre className="text-sm text-red-600 mt-1">{error.message}</pre>
      <button onClick={resetErrorBoundary} className="mt-2 text-blue-600 underline">
        Try again
      </button>
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary
      FallbackComponent={ErrorFallback}
      onError={(error, info) => {
        console.error('Caught by error boundary:', error, info);
      }}
      onReset={() => {
        // Reset app state here if needed
      }}
    >
      <Dashboard />
    </ErrorBoundary>
  );
}
```

---

## Granular Error Boundaries

> [!tip] Strategy: Isolate Failures
> Don't wrap the entire app in one boundary. Use multiple boundaries so a failure in one widget doesn't bring down the whole page.

### Page Level vs Component Level

```
app/
├── layout.tsx                  ← global-error.tsx catches root errors
├── dashboard/
│   ├── page.tsx
│   ├── error.tsx               ← catches errors in dashboard
│   └── settings/
│       ├── page.tsx
│       └── error.tsx           ← catches errors in settings only
```

```typescript
// app/dashboard/page.tsx
import { ErrorBoundary } from '@/components/ErrorBoundary';
import { AnalyticsChart } from '@/features/dashboard/components/AnalyticsChart';
import { RecentOrders } from '@/features/dashboard/components/RecentOrders';
import { UserStats } from '@/features/dashboard/components/UserStats';

export default function DashboardPage() {
  return (
    <div className="grid grid-cols-2 gap-6">
      {/* Each widget has its own error boundary */}
      <ErrorBoundary fallback={<WidgetError name="Analytics" />}>
        <AnalyticsChart />
      </ErrorBoundary>

      <ErrorBoundary fallback={<WidgetError name="Orders" />}>
        <RecentOrders />
      </ErrorBoundary>

      <ErrorBoundary fallback={<WidgetError name="Stats" />}>
        <UserStats />
      </ErrorBoundary>
    </div>
  );
}

function WidgetError({ name }: { name: string }) {
  return (
    <div className="p-4 bg-gray-50 rounded-lg border text-center">
      <p className="text-gray-500">{name} could not be loaded</p>
    </div>
  );
}
```

---

## Fallback UI Design Patterns

```typescript
// 1. Minimal — just a message
<div className="text-gray-500">Failed to load</div>

// 2. Retry button
<div>
  <p>Something went wrong</p>
  <button onClick={reset}>Try Again</button>
</div>

// 3. Skeleton placeholder — maintains layout
<div className="animate-pulse bg-gray-200 rounded-lg h-[300px]" />

// 4. Informative with error ID
<div>
  <p>We encountered an issue. Our team has been notified.</p>
  <p className="text-xs text-gray-400">Error ID: {error.digest}</p>
  <button onClick={reset}>Retry</button>
  <a href="/support">Contact Support</a>
</div>
```

---

## Logging Errors to Monitoring Services

```typescript
// lib/error-logger.ts
import * as Sentry from '@sentry/nextjs';

export function logError(error: Error, context?: Record<string, unknown>) {
  // Always log to console in development
  if (process.env.NODE_ENV === 'development') {
    console.error('[Error Logger]', error, context);
    return;
  }

  // Send to Sentry in production
  Sentry.captureException(error, {
    extra: context,
  });
}

export function logComponentError(error: Error, componentStack: string) {
  logError(error, {
    type: 'react_error_boundary',
    componentStack,
  });
}
```

```typescript
// Using in error boundary
<ErrorBoundary
  onError={(error, info) => {
    logComponentError(error, info.componentStack ?? '');
  }}
>
  <App />
</ErrorBoundary>
```

---

## Handling Async Errors (Event Handlers)

Error boundaries don't catch event handler errors. Use try/catch:

```typescript
function SubmitButton() {
  const [error, setError] = useState<string | null>(null);

  const handleClick = async () => {
    try {
      setError(null);
      await submitForm();
    } catch (err) {
      const message = err instanceof Error ? err.message : 'Unknown error';
      setError(message);
      logError(err instanceof Error ? err : new Error(message));
    }
  };

  return (
    <>
      <button onClick={handleClick}>Submit</button>
      {error && <p className="text-red-500">{error}</p>}
    </>
  );
}
```

---

## Key Takeaways

> [!abstract] Summary
> - Use **`error.tsx`** in Next.js App Router for route-level error handling
> - Use **custom `ErrorBoundary`** or `react-error-boundary` for component-level isolation
> - `reset()` re-renders children — great for transient errors
> - Apply **granular boundaries**: per widget, not just per page
> - Log errors to monitoring services (Sentry, DataDog) in `onError`
> - Error boundaries don't catch async/event handler errors — use try/catch
> - Design fallback UIs that maintain layout and offer recovery options
