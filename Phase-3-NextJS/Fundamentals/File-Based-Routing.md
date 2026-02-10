# File-Based Routing

## Overview

In the App Router, the file system defines your routes. Special files inside the `app/` directory control routing behavior, layouts, loading states, error handling, and more.

---

## `page.tsx` — Route Segment

A `page.tsx` file makes a route **publicly accessible**. Without it, the folder is just for organization.

```
app/
├── page.tsx              → /
├── about/
│   └── page.tsx          → /about
├── blog/
│   ├── page.tsx          → /blog
│   └── [slug]/
│       └── page.tsx      → /blog/:slug
```

```tsx
// app/about/page.tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Welcome to our company page.</p>
    </main>
  );
}
```

> [!note] Route Segments
> Each folder in the `app/` directory represents a **route segment** that maps to a **URL segment**. Only folders with a `page.tsx` are routable.

---

## `layout.tsx` — Shared UI & Nested Layouts

Layouts wrap page content and **persist across navigations** without re-rendering. They're ideal for shared UI like navbars, sidebars, and footers.

### Root Layout (Required)

```tsx
// app/layout.tsx — REQUIRED, replaces _app.tsx and _document.tsx
import { Inter } from 'next/font/google';
import './globals.css';

const inter = Inter({ subsets: ['latin'] });

export const metadata = {
  title: 'My App',
  description: 'Built with Next.js',
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <header>
          <nav>Global Navigation</nav>
        </header>
        <main>{children}</main>
        <footer>© 2026</footer>
      </body>
    </html>
  );
}
```

> [!warning] Root Layout Requirements
> - Must define `<html>` and `<body>` tags
> - Must exist at `app/layout.tsx`
> - Must accept and render `children`

### Nested Layout

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="flex">
      <aside className="w-64 bg-gray-100 p-4">
        <nav>
          <ul>
            <li><a href="/dashboard">Overview</a></li>
            <li><a href="/dashboard/analytics">Analytics</a></li>
            <li><a href="/dashboard/settings">Settings</a></li>
          </ul>
        </nav>
      </aside>
      <section className="flex-1 p-6">{children}</section>
    </div>
  );
}
```

```
app/
├── layout.tsx            ← Root layout (global nav, footer)
├── page.tsx
└── dashboard/
    ├── layout.tsx        ← Dashboard layout (sidebar) — nested inside root
    ├── page.tsx          → /dashboard
    ├── analytics/
    │   └── page.tsx      → /dashboard/analytics
    └── settings/
        └── page.tsx      → /dashboard/settings
```

Layouts compose automatically: `RootLayout > DashboardLayout > Page`.

---

## `loading.tsx` — Suspense Wrapper

`loading.tsx` creates an automatic `<Suspense>` boundary. It shows while the page or layout is loading (e.g., during data fetching in a Server Component).

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return (
    <div className="animate-pulse space-y-4 p-6">
      <div className="h-8 w-48 bg-gray-200 rounded" />
      <div className="h-4 w-full bg-gray-200 rounded" />
      <div className="h-4 w-3/4 bg-gray-200 rounded" />
      <div className="h-64 w-full bg-gray-200 rounded" />
    </div>
  );
}
```

> [!tip] How It Works Under the Hood
> Next.js wraps your `page.tsx` in a `<Suspense>` boundary automatically:
> ```tsx
> <Suspense fallback={<Loading />}>
>   <Page />
> </Suspense>
> ```
> This enables **streaming** — the layout renders immediately while the page loads.

### Instant Loading States

The loading UI shows **immediately** on navigation, giving users instant feedback. The page content streams in when ready.

---

## `error.tsx` — Error Boundary

`error.tsx` creates a React Error Boundary that catches errors in its child segment.

```tsx
// app/dashboard/error.tsx
'use client'; // Error components MUST be Client Components

import { useEffect } from 'react';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Log error to monitoring service
    console.error('Dashboard error:', error);
  }, [error]);

  return (
    <div className="p-6 text-center">
      <h2 className="text-2xl font-bold text-red-600">Something went wrong!</h2>
      <p className="mt-2 text-gray-600">{error.message}</p>
      <button
        onClick={() => reset()}
        className="mt-4 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
      >
        Try again
      </button>
    </div>
  );
}
```

> [!warning] Error Boundary Scope
> - `error.tsx` catches errors in the **same segment and below**
> - It does **NOT** catch errors in the layout at the same level
> - To catch root layout errors, use `app/global-error.tsx`

```tsx
// app/global-error.tsx — catches root layout errors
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
        <h2>Something went wrong!</h2>
        <button onClick={() => reset()}>Try again</button>
      </body>
    </html>
  );
}
```

---

## `not-found.tsx` — 404 Handling

`not-found.tsx` renders when `notFound()` is called or when no route matches.

```tsx
// app/not-found.tsx — global 404
import Link from 'next/link';

export default function NotFound() {
  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="text-center">
        <h1 className="text-6xl font-bold text-gray-300">404</h1>
        <h2 className="text-2xl font-semibold mt-4">Page Not Found</h2>
        <p className="mt-2 text-gray-600">
          The page you're looking for doesn't exist.
        </p>
        <Link
          href="/"
          className="mt-6 inline-block px-6 py-3 bg-blue-500 text-white rounded"
        >
          Go Home
        </Link>
      </div>
    </div>
  );
}
```

### Triggering `notFound()` in a Server Component

```tsx
// app/blog/[slug]/page.tsx
import { notFound } from 'next/navigation';

export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPost(slug);

  if (!post) {
    notFound(); // renders the closest not-found.tsx
  }

  return <article>{post.content}</article>;
}
```

> [!tip] Nested `not-found.tsx`
> You can place `not-found.tsx` at any level. Calling `notFound()` renders the **closest** ancestor `not-found.tsx`.

---

## `template.tsx` vs `layout.tsx`

Templates are similar to layouts but **create a new instance** on every navigation. They don't preserve state.

```tsx
// app/dashboard/template.tsx
export default function DashboardTemplate({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <div className="animate-fadeIn">{children}</div>
    </div>
  );
}
```

| Feature | `layout.tsx` | `template.tsx` |
|---|---|---|
| Re-renders on navigation | No (preserves state) | Yes (new instance) |
| Maintains DOM state | Yes | No |
| `useEffect` runs on nav | No | Yes (every navigation) |
| Use case | Persistent UI (nav, sidebar) | Animations, per-page analytics |

> [!note] When to Use `template.tsx`
> - Enter/exit animations for pages
> - Features that rely on `useEffect` running on each page visit (analytics, logging)
> - Resetting child component state on navigation
> - Default framework behavior (e.g., Suspense fallback shown on each nav)

---

## Complete File Hierarchy

```
app/
├── layout.tsx          ← Root layout (required)
├── template.tsx        ← Root template (optional)
├── loading.tsx         ← Root loading state
├── error.tsx           ← Root error boundary
├── not-found.tsx       ← Global 404
├── page.tsx            ← Home page (/)
├── global-error.tsx    ← Catches root layout errors
└── dashboard/
    ├── layout.tsx      ← Nested layout
    ├── template.tsx    ← Re-creates on navigation
    ├── loading.tsx     ← Dashboard loading state
    ├── error.tsx       ← Dashboard error boundary
    ├── not-found.tsx   ← Dashboard 404
    └── page.tsx        ← /dashboard
```

### Rendering Order (Component Hierarchy)

```tsx
<RootLayout>
  <RootTemplate>
    <RootErrorBoundary fallback={<Error />}>
      <Suspense fallback={<Loading />}>
        <DashboardLayout>
          <DashboardTemplate>
            <DashboardErrorBoundary fallback={<DashError />}>
              <Suspense fallback={<DashLoading />}>
                <Page />
              </Suspense>
            </DashboardErrorBoundary>
          </DashboardTemplate>
        </DashboardLayout>
      </Suspense>
    </RootErrorBoundary>
  </RootTemplate>
</RootLayout>
```

---

## Key Takeaways

> [!tip] Summary
> - **`page.tsx`** makes a route public — no page file = no route
> - **`layout.tsx`** persists across navigations, wraps children; root layout is required
> - **`loading.tsx`** provides instant loading UI via automatic Suspense
> - **`error.tsx`** catches errors per-segment; must be a Client Component
> - **`not-found.tsx`** handles 404s; triggered by `notFound()` or unmatched routes
> - **`template.tsx`** re-mounts on every navigation — use for animations and per-visit effects
> - Special files compose into a **component hierarchy** automatically
