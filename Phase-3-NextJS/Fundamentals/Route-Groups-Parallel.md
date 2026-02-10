# Route Groups & Parallel Routes

## Overview

Route groups and parallel routes are powerful organizational and rendering patterns in the App Router. Route groups let you organize files without affecting the URL. Parallel routes let you render multiple pages simultaneously in the same layout.

---

## Route Groups `(group)`

Wrap a folder name in parentheses to create a route group. The folder name is **excluded from the URL path**.

### Basic Organization

```
app/
├── (marketing)/
│   ├── about/
│   │   └── page.tsx      → /about
│   ├── blog/
│   │   └── page.tsx      → /blog
│   └── layout.tsx         ← marketing-specific layout
├── (shop)/
│   ├── products/
│   │   └── page.tsx      → /products
│   ├── cart/
│   │   └── page.tsx      → /cart
│   └── layout.tsx         ← shop-specific layout
└── layout.tsx             ← root layout
```

> [!note] Key Point
> The `(marketing)` and `(shop)` folders do **not** appear in the URL. `/about` is the route, not `/(marketing)/about`.

### Use Cases for Route Groups

1. **Organize by feature/team** without changing URL structure
2. **Apply different layouts** to different sections
3. **Separate authentication flows** from public pages

```tsx
// app/(marketing)/layout.tsx
export default function MarketingLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <header className="bg-white shadow">
        <nav>Marketing Nav — Home | Blog | About</nav>
      </header>
      <main>{children}</main>
      <footer>Marketing Footer</footer>
    </div>
  );
}
```

```tsx
// app/(shop)/layout.tsx
export default function ShopLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <header className="bg-black text-white">
        <nav>Shop Nav — Products | Cart | Account</nav>
      </header>
      <main>{children}</main>
    </div>
  );
}
```

### Multiple Root Layouts

You can create **multiple root layouts** using route groups. Each root layout needs its own `<html>` and `<body>` tags.

```
app/
├── (marketing)/
│   ├── layout.tsx        ← Root layout A (<html><body>...)
│   └── page.tsx          → /
├── (app)/
│   ├── layout.tsx        ← Root layout B (<html><body>...)
│   └── dashboard/
│       └── page.tsx      → /dashboard
```

```tsx
// app/(marketing)/layout.tsx — separate root layout
export default function MarketingRootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className="marketing-theme">{children}</body>
    </html>
  );
}
```

```tsx
// app/(app)/layout.tsx — separate root layout
export default function AppRootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className="app-theme">{children}</body>
    </html>
  );
}
```

> [!warning] Multiple Root Layouts
> - Remove the top-level `app/layout.tsx` when using multiple root layouts
> - Navigating between different root layouts causes a **full page reload**
> - Each root layout must include `<html>` and `<body>` tags
> - The home page `/` should belong to one of the groups

---

## Parallel Routes `@slot`

Parallel routes let you **simultaneously render** multiple pages in the same layout. Defined using the `@folder` convention (named "slots").

### Basic Example

```
app/
├── layout.tsx
├── page.tsx
├── @analytics/
│   └── page.tsx
├── @team/
│   └── page.tsx
└── @revenue/
    └── page.tsx
```

```tsx
// app/layout.tsx — receives each slot as a prop
export default function DashboardLayout({
  children,
  analytics,
  team,
  revenue,
}: {
  children: React.ReactNode;
  analytics: React.ReactNode;
  team: React.ReactNode;
  revenue: React.ReactNode;
}) {
  return (
    <div>
      <h1>Dashboard</h1>
      <div>{children}</div>
      <div className="grid grid-cols-3 gap-4">
        <div>{analytics}</div>
        <div>{team}</div>
        <div>{revenue}</div>
      </div>
    </div>
  );
}
```

> [!note] Slots Are Not Route Segments
> `@analytics` does **not** affect the URL. The URL is still `/` — the slots render in parallel within the layout.

### How `children` Works

The `children` prop is an **implicit slot** equivalent to `@children/page.tsx`. These are the same:

```
app/page.tsx               ← implicit @children
app/@children/page.tsx     ← explicit (optional, rarely used)
```

### `default.tsx` for Unmatched Slots

When navigating to a sub-route, some parallel slots may not have a matching page. Use `default.tsx` to provide a fallback.

```
app/
├── layout.tsx
├── page.tsx
├── @analytics/
│   ├── page.tsx           ← renders at /
│   └── default.tsx        ← fallback for other routes
├── @team/
│   ├── page.tsx
│   └── detailed/
│       └── page.tsx       ← renders at /detailed
```

```tsx
// app/@analytics/default.tsx
export default function AnalyticsDefault() {
  return <div>No analytics view for this route.</div>;
}
```

> [!warning] Missing `default.tsx`
> If a parallel route doesn't have a `default.tsx` and doesn't match the current URL:
> - **Soft navigation** (client-side): Next.js keeps showing the last matched state
> - **Hard navigation** (full reload): Next.js returns **404**
>
> Always add `default.tsx` to avoid unexpected 404s.

### Conditional Rendering with Parallel Routes

A powerful pattern — render different content based on authentication state:

```
app/
├── layout.tsx
├── page.tsx
├── @auth/
│   ├── login/
│   │   └── page.tsx
│   └── default.tsx
├── @dashboard/
│   ├── page.tsx
│   └── default.tsx
```

```tsx
// app/layout.tsx
import { getUser } from '@/lib/auth';

export default async function Layout({
  children,
  auth,
  dashboard,
}: {
  children: React.ReactNode;
  auth: React.ReactNode;
  dashboard: React.ReactNode;
}) {
  const user = await getUser();

  return (
    <div>
      {user ? dashboard : auth}
      {children}
    </div>
  );
}
```

### Independent Loading & Error States

Each parallel slot can have its own `loading.tsx` and `error.tsx`:

```
app/
├── layout.tsx
├── @analytics/
│   ├── page.tsx
│   ├── loading.tsx       ← independent loading
│   └── error.tsx         ← independent error
├── @revenue/
│   ├── page.tsx
│   ├── loading.tsx
│   └── error.tsx
```

> [!tip] Each Slot Streams Independently
> Since each parallel route is wrapped in its own Suspense boundary, slow sections don't block fast ones. A fast analytics panel renders immediately while a slow revenue panel shows its loading state.

---

## Modal Pattern: Parallel Routes + Intercepting Routes

The most common real-world use of parallel routes is the **modal pattern** — showing a modal on client navigation and a full page on direct URL access.

```
app/
├── layout.tsx
├── page.tsx
├── @modal/
│   ├── (.)photo/[id]/
│   │   └── page.tsx      ← intercepted: shows modal
│   └── default.tsx        ← renders nothing by default
└── photo/[id]/
    └── page.tsx           ← full page for direct URL access
```

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
  modal,
}: {
  children: React.ReactNode;
  modal: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
        {modal}
      </body>
    </html>
  );
}
```

```tsx
// app/@modal/default.tsx — renders nothing when no modal is active
export default function Default() {
  return null;
}
```

```tsx
// app/@modal/(.)photo/[id]/page.tsx — the modal view
import { Modal } from '@/components/Modal';

export default async function PhotoModal({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const photo = await getPhoto(id);

  return (
    <Modal>
      <img src={photo.url} alt={photo.title} />
      <h2>{photo.title}</h2>
    </Modal>
  );
}
```

> [!tip] Modal Pattern Behavior
> - **Click a link** → modal opens (client-side navigation, route is intercepted)
> - **Direct URL / Refresh** → full page renders (no interception on hard navigation)
> - **Back button** → modal closes, returns to previous page

---

## Key Takeaways

> [!tip] Summary
> - **Route groups `(folder)`** organize files without affecting URLs — great for per-section layouts
> - Multiple route groups can have **separate root layouts** (causes full reload between them)
> - **Parallel routes `@slot`** render multiple pages simultaneously in one layout
> - Always provide **`default.tsx`** for parallel slots to avoid 404s on hard navigation
> - Use parallel routes for **dashboards**, **conditional rendering**, and **modals**
> - Each slot gets **independent** loading and error states
> - The **modal pattern** combines `@modal` slot + intercepting routes for contextual overlays
