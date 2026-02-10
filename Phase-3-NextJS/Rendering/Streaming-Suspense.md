# Streaming and Suspense Boundaries

## Overview

Streaming allows you to **progressively send HTML** from the server to the client. Instead of waiting for all data to load before sending any HTML, the server streams parts of the page as they become ready.

> [!info] Why Streaming Matters
> Traditional SSR sends the **entire page** only after all data is fetched. Streaming sends the **shell immediately** and fills in data-dependent sections as they resolve. This dramatically improves **TTFB** and **FCP**.

---

## How Streaming Works

```
Traditional SSR:
[Fetch All Data] ──────────────────> [Render HTML] ──> [Send to Client]
                        ⏳ waiting...

Streaming:
[Send Shell HTML] ──> [Client sees layout instantly]
  └─ [Fetch Data A] ──> [Stream into page]
  └─ [Fetch Data B] ─────> [Stream into page]
  └─ [Fetch Data C] ────────> [Stream into page]
```

The server sends an initial HTML document with **placeholder fallbacks**, then streams the actual content as each async component resolves.

---

## `<Suspense>` for Component-Level Streaming

Wrap any async Server Component in `<Suspense>` to stream it independently:

```tsx
// app/dashboard/page.tsx
import { Suspense } from "react";
import RevenueChart from "./RevenueChart";
import LatestInvoices from "./LatestInvoices";
import CardsSkeleton from "./CardsSkeleton";
import ChartSkeleton from "./ChartSkeleton";
import InvoicesSkeleton from "./InvoicesSkeleton";

export default function DashboardPage() {
  return (
    <div className="grid gap-6">
      <h1>Dashboard</h1>

      {/* Each Suspense boundary streams independently */}
      <Suspense fallback={<CardsSkeleton />}>
        <DashboardCards />
      </Suspense>

      <div className="grid grid-cols-2 gap-6">
        <Suspense fallback={<ChartSkeleton />}>
          <RevenueChart />
        </Suspense>

        <Suspense fallback={<InvoicesSkeleton />}>
          <LatestInvoices />
        </Suspense>
      </div>
    </div>
  );
}
```

```tsx
// app/dashboard/RevenueChart.tsx (Server Component)
async function getRevenue() {
  // Simulate slow data fetch
  await new Promise((resolve) => setTimeout(resolve, 3000));
  const res = await fetch("https://api.example.com/revenue");
  return res.json();
}

export default async function RevenueChart() {
  const revenue = await getRevenue();

  return (
    <div className="rounded-lg bg-white p-6 shadow">
      <h2>Revenue</h2>
      {/* Render chart with revenue data */}
      <div className="h-64">
        {revenue.map((item: { month: string; amount: number }) => (
          <div key={item.month}>
            {item.month}: ${item.amount}
          </div>
        ))}
      </div>
    </div>
  );
}
```

> [!tip] How it works
> 1. Next.js sends the page HTML with skeleton fallbacks immediately
> 2. `RevenueChart` data finishes loading → HTML is streamed and replaces the skeleton
> 3. `LatestInvoices` data finishes → its HTML is streamed too
> 4. Each section appears independently as its data becomes available

---

## `loading.tsx` for Route-Level Streaming

The `loading.tsx` file provides an **automatic Suspense boundary** for an entire route segment.

```
app/
├── dashboard/
│   ├── loading.tsx    ← Shown while page.tsx loads
│   ├── page.tsx
│   └── layout.tsx
```

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return (
    <div className="animate-pulse space-y-4">
      <div className="h-8 w-48 rounded bg-gray-200" />
      <div className="grid grid-cols-3 gap-4">
        <div className="h-32 rounded bg-gray-200" />
        <div className="h-32 rounded bg-gray-200" />
        <div className="h-32 rounded bg-gray-200" />
      </div>
      <div className="h-64 rounded bg-gray-200" />
    </div>
  );
}
```

> [!note] How `loading.tsx` Works Internally
> Next.js wraps `page.tsx` in a `<Suspense>` boundary using `loading.tsx` as the fallback:
> ```tsx
> // This is what Next.js does internally:
> <Layout>
>   <Suspense fallback={<Loading />}>
>     <Page />
>   </Suspense>
> </Layout>
> ```
> The layout is shown immediately while the page content loads.

---

## Nested Suspense Boundaries

You can nest Suspense boundaries for granular loading states:

```tsx
// app/shop/page.tsx
import { Suspense } from "react";

export default function ShopPage() {
  return (
    <div>
      <h1>Shop</h1>

      {/* Outer boundary for the entire product section */}
      <Suspense fallback={<p>Loading products...</p>}>
        <ProductSection />
      </Suspense>
    </div>
  );
}

async function ProductSection() {
  const categories = await getCategories();

  return (
    <div>
      {categories.map((cat: { id: string; name: string }) => (
        <div key={cat.id}>
          <h2>{cat.name}</h2>
          {/* Inner boundary for each category's products */}
          <Suspense fallback={<p>Loading {cat.name}...</p>}>
            <ProductList categoryId={cat.id} />
          </Suspense>
        </div>
      ))}
    </div>
  );
}

async function ProductList({ categoryId }: { categoryId: string }) {
  const products = await getProductsByCategory(categoryId);

  return (
    <ul>
      {products.map((p: { id: string; name: string }) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

---

## Skeleton Components

Create reusable skeleton components for consistent loading states:

```tsx
// components/skeletons.tsx
export function CardSkeleton() {
  return (
    <div className="animate-pulse rounded-lg border p-4">
      <div className="mb-2 h-4 w-3/4 rounded bg-gray-200" />
      <div className="h-3 w-1/2 rounded bg-gray-200" />
    </div>
  );
}

export function TableSkeleton({ rows = 5 }: { rows?: number }) {
  return (
    <div className="space-y-2">
      {Array.from({ length: rows }).map((_, i) => (
        <div key={i} className="flex animate-pulse gap-4">
          <div className="h-4 w-1/4 rounded bg-gray-200" />
          <div className="h-4 w-1/3 rounded bg-gray-200" />
          <div className="h-4 w-1/4 rounded bg-gray-200" />
        </div>
      ))}
    </div>
  );
}

export function ProfileSkeleton() {
  return (
    <div className="flex animate-pulse items-center gap-4">
      <div className="h-12 w-12 rounded-full bg-gray-200" />
      <div className="space-y-2">
        <div className="h-4 w-32 rounded bg-gray-200" />
        <div className="h-3 w-24 rounded bg-gray-200" />
      </div>
    </div>
  );
}
```

---

## Improving TTFB and FCP

| Metric | Without Streaming     | With Streaming              |
| ------ | --------------------- | --------------------------- |
| **TTFB** | Waits for all data    | Sends shell immediately      |
| **FCP**  | After all data loads  | After shell + CSS loads      |
| **LCP**  | After all data loads  | After main content streams   |
| **TTI**  | After full hydration  | Progressive hydration         |

### Real-world example:

```tsx
// app/page.tsx — Homepage with streaming
import { Suspense } from "react";
import Hero from "./Hero";                   // Static — no await
import FeaturedProducts from "./Featured";   // Slow fetch — 2s
import Testimonials from "./Testimonials";   // Slow fetch — 3s
import Newsletter from "./Newsletter";       // Client Component

export default function HomePage() {
  return (
    <main>
      {/* Sent immediately — no data dependency */}
      <Hero />

      {/* Streams in after ~2 seconds */}
      <Suspense fallback={<div className="h-96 animate-pulse bg-gray-100" />}>
        <FeaturedProducts />
      </Suspense>

      {/* Streams in after ~3 seconds */}
      <Suspense fallback={<div className="h-64 animate-pulse bg-gray-100" />}>
        <Testimonials />
      </Suspense>

      {/* Sent immediately — client component with no server data */}
      <Newsletter />
    </main>
  );
}
```

> [!tip] Streaming Strategy
> 1. **Static content** (Hero, navigation) → sent immediately
> 2. **Fast data** (featured products) → streams in quickly
> 3. **Slow data** (testimonials, analytics) → streams in last
> 4. **Client components** → sent as HTML shell, hydrated on client

---

## Streaming with Edge Runtime

For even faster streaming, combine with the Edge Runtime:

```tsx
// app/feed/page.tsx
export const runtime = "edge"; // Runs closer to the user

import { Suspense } from "react";

export default function FeedPage() {
  return (
    <div>
      <Suspense fallback={<p>Loading feed...</p>}>
        <Feed />
      </Suspense>
    </div>
  );
}
```

---

## Key Takeaways

> [!summary]
> - **Streaming** sends HTML progressively — users see content faster
> - `<Suspense>` wraps async components to define **streaming boundaries**
> - `loading.tsx` provides **route-level** Suspense (wraps the entire page)
> - Nest `<Suspense>` boundaries for **granular loading states**
> - Streaming dramatically improves **TTFB** and **FCP** metrics
> - Create reusable **skeleton components** for consistent loading UX
> - The layout renders instantly while page content streams in
> - Combine with **Edge Runtime** for fastest possible delivery
