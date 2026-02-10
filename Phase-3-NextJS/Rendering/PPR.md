# Partial Pre-Rendering (PPR)

## Overview

Partial Pre-Rendering (PPR) is an advanced rendering strategy that combines **static** and **dynamic** rendering in a **single route**. It pre-renders a static HTML shell at build time and leaves "holes" for dynamic content that streams in at request time.

> [!info] The Best of Both Worlds
> PPR gives you the **instant load** of static pages with the **personalization** of dynamic rendering — in the same page, at the same time.

---

## How PPR Works

```
Build Time:
┌──────────────────────────────────────┐
│  Static Shell (pre-rendered HTML)     │
│  ┌─────────────┐  ┌───────────────┐  │
│  │  Navigation  │  │  Footer       │  │
│  └─────────────┘  └───────────────┘  │
│  ┌─────────────┐  ┌───────────────┐  │
│  │  Hero Banner │  │  [HOLE]       │  │  ← Dynamic: User Cart
│  └─────────────┘  └───────────────┘  │
│  ┌──────────────────────────────────┐ │
│  │  Product Grid (static)           │ │
│  └──────────────────────────────────┘ │
│  ┌──────────────────────────────────┐ │
│  │  [HOLE]                          │ │  ← Dynamic: Recommendations
│  └──────────────────────────────────┘ │
└──────────────────────────────────────┘

Request Time:
1. Serve static shell INSTANTLY from CDN
2. Stream dynamic holes as they resolve
```

---

## Enabling PPR

> [!warning] Experimental Feature
> PPR is currently experimental. The API may change in future Next.js versions.

### Next.js Config

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    ppr: true,
    // Or enable per-route:
    // ppr: "incremental",
  },
};

export default nextConfig;
```

### Incremental Adoption (per-route)

```tsx
// app/dashboard/page.tsx
export const experimental_ppr = true; // Enable PPR for this route only

export default function Dashboard() {
  // ...
}
```

---

## Suspense Boundaries Define Dynamic Parts

The key to PPR: **`<Suspense>` boundaries** tell Next.js which parts are dynamic (the "holes") and which are static (the shell).

```tsx
// app/page.tsx
import { Suspense } from "react";
import Header from "@/components/Header";
import Hero from "@/components/Hero";
import ProductGrid from "@/components/ProductGrid";
import UserGreeting from "@/components/UserGreeting";
import Recommendations from "@/components/Recommendations";
import Footer from "@/components/Footer";

export default function HomePage() {
  return (
    <main>
      {/* Static — pre-rendered at build time */}
      <Header />
      <Hero />

      {/* Dynamic hole — user-specific greeting */}
      <Suspense fallback={<div className="h-8 animate-pulse bg-gray-100" />}>
        <UserGreeting />
      </Suspense>

      {/* Static — product data fetched at build time */}
      <ProductGrid />

      {/* Dynamic hole — personalized recommendations */}
      <Suspense fallback={<RecommendationsSkeleton />}>
        <Recommendations />
      </Suspense>

      {/* Static */}
      <Footer />
    </main>
  );
}
```

```tsx
// components/UserGreeting.tsx (Dynamic — uses cookies)
import { cookies } from "next/headers";

export default async function UserGreeting() {
  const cookieStore = await cookies();
  const name = cookieStore.get("user_name")?.value;

  if (!name) return null;

  return (
    <div className="bg-blue-50 p-4 rounded">
      Welcome back, <strong>{name}</strong>!
    </div>
  );
}
```

```tsx
// components/Recommendations.tsx (Dynamic — personalized)
import { cookies } from "next/headers";

export default async function Recommendations() {
  const cookieStore = await cookies();
  const userId = cookieStore.get("user_id")?.value;

  const recs = await fetch(
    `https://api.example.com/recommendations?userId=${userId}`,
    { cache: "no-store" }
  );
  const products = await recs.json();

  return (
    <section>
      <h2>Recommended for You</h2>
      <div className="grid grid-cols-4 gap-4">
        {products.map((p: { id: string; name: string; image: string }) => (
          <div key={p.id} className="rounded border p-2">
            <img src={p.image} alt={p.name} />
            <p>{p.name}</p>
          </div>
        ))}
      </div>
    </section>
  );
}
```

> [!tip] What makes a component "dynamic"?
> Any component that uses dynamic functions (`cookies()`, `headers()`, `searchParams`) or uncached fetches will be treated as a dynamic hole. Everything else is part of the static shell.

---

## PPR vs Other Strategies

| Strategy | Static Parts | Dynamic Parts | Initial Load        |
| -------- | ------------ | ------------- | ------------------- |
| **SSG**  | Entire page  | None          | Instant (CDN)       |
| **SSR**  | None         | Entire page   | Waits for server    |
| **ISR**  | Entire page  | None (revalidated) | Instant (CDN)  |
| **Streaming** | Shell   | All content   | Shell fast, rest streams |
| **PPR**  | Shell + static sections | Only dynamic holes | Instant shell + stream holes |

---

## E-Commerce Example

```tsx
// app/products/[slug]/page.tsx
import { Suspense } from "react";
import ProductDetails from "./ProductDetails";
import AddToCart from "./AddToCart";
import Reviews from "./Reviews";
import RelatedProducts from "./RelatedProducts";
import UserRecentlyViewed from "./UserRecentlyViewed";

export const experimental_ppr = true;

export async function generateStaticParams() {
  const products = await fetch("https://api.example.com/products").then((r) =>
    r.json()
  );
  return products.map((p: { slug: string }) => ({ slug: p.slug }));
}

export default async function ProductPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const product = await fetch(`https://api.example.com/products/${slug}`, {
    next: { tags: [`product-${slug}`] },
  }).then((r) => r.json());

  return (
    <div>
      {/* STATIC — pre-rendered product info */}
      <ProductDetails product={product} />

      {/* DYNAMIC — needs user session for cart state */}
      <Suspense fallback={<div className="h-12 animate-pulse" />}>
        <AddToCart productId={product.id} />
      </Suspense>

      {/* STATIC — reviews fetched at build time */}
      <Reviews productId={product.id} />

      {/* STATIC — related products from same category */}
      <RelatedProducts category={product.category} />

      {/* DYNAMIC — personalized based on cookies */}
      <Suspense fallback={<div className="h-48 animate-pulse" />}>
        <UserRecentlyViewed />
      </Suspense>
    </div>
  );
}
```

---

## Benefits of PPR

| Benefit                    | Description                                           |
| -------------------------- | ----------------------------------------------------- |
| **Instant TTFB**           | Static shell served from CDN immediately               |
| **SEO-friendly**           | Static content available for crawlers                  |
| **Personalization**        | Dynamic holes for user-specific content                |
| **No layout shift**        | Fallbacks reserve space for dynamic content             |
| **Single request**         | One HTTP request — shell + streams, no client fetching  |
| **Reduced JS**             | Dynamic parts render on server, minimal client JS       |

---

## Key Takeaways

> [!summary]
> - PPR combines **SSG** (static shell) and **SSR** (dynamic holes) in one route
> - Enable with `experimental: { ppr: true }` in `next.config.ts`
> - `<Suspense>` boundaries define where the **dynamic holes** are
> - Static parts are served instantly from the **CDN**
> - Dynamic parts **stream in** as they resolve on the server
> - Components using `cookies()`, `headers()`, or `cache: 'no-store'` become dynamic
> - Ideal for pages with **mostly static content** but some **personalized sections**
> - Currently **experimental** — use `ppr: "incremental"` for gradual adoption
