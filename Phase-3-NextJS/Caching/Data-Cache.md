# Data Cache

The **Data Cache** is a persistent, server-side cache that stores the results of individual `fetch()` requests across deployments. Unlike the Full Route Cache (which caches entire pages), the Data Cache operates at the **per-request level**, giving you fine-grained control over what data is cached and for how long.

---

## How It Works

When you call `fetch()` in a Server Component or Route Handler, Next.js automatically caches the response in the Data Cache:

```
fetch("https://api.example.com/posts")
  → Check Data Cache
    → HIT: Return cached data
    → MISS: Fetch from origin → Store in Data Cache → Return
```

> [!note]
> The Data Cache is **persistent** — it survives across requests and even across deployments on platforms like Vercel. This is different from Request Memoization, which only lasts for a single render pass.

---

## Default Caching Behavior

By default, all `fetch()` calls in Server Components are cached:

```tsx
// app/products/page.tsx
export default async function ProductsPage() {
  // This response is cached indefinitely by default
  const res = await fetch("https://api.example.com/products");
  const products = await res.json();

  return (
    <ul>
      {products.map((p: { id: string; name: string }) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

> [!warning]
> In Next.js 15+, the default caching behavior for `fetch()` changed. `fetch` requests are **no longer cached by default**. You must explicitly opt in with `cache: 'force-cache'` or `next: { revalidate: N }`.

---

## Time-Based Revalidation

Set a time interval after which cached data is considered stale:

```tsx
// Revalidate every 60 seconds
const res = await fetch("https://api.example.com/products", {
  next: { revalidate: 60 },
});
```

How it works:
1. **Before 60s** — Serve from cache (HIT)
2. **After 60s** — Serve stale data, trigger background revalidation
3. **Next request** — Serve the freshly cached data

```
T=0s   → Cache MISS → Fetch → Store
T=30s  → Cache HIT (fresh)
T=61s  → Cache HIT (stale) + background refetch
T=62s  → Cache HIT (fresh, new data)
```

> [!tip]
> This is the **stale-while-revalidate** pattern. Users always get a fast response — the background refetch ensures data stays relatively fresh.

---

## Tag-Based Invalidation

Tag your fetch requests and invalidate them by tag name:

```tsx
// Fetch with a tag
const res = await fetch("https://api.example.com/products", {
  next: { tags: ["products"] },
});

// Fetch with multiple tags
const res2 = await fetch("https://api.example.com/products/123", {
  next: { tags: ["products", "product-123"] },
});
```

Then invalidate from a Server Action or Route Handler:

```tsx
"use server";

import { revalidateTag } from "next/cache";

export async function updateProduct(id: string, data: FormData) {
  await db.products.update(id, data);

  // Invalidate all fetches tagged with "products"
  revalidateTag("products");

  // Or invalidate a specific product
  revalidateTag(`product-${id}`);
}
```

> [!tip]
> Tags give you surgical control over cache invalidation. Instead of blowing away entire pages, you can invalidate just the data that changed.

---

## Opting Out with `no-store`

To skip the Data Cache entirely and always fetch fresh data:

```tsx
// Never cache this request
const res = await fetch("https://api.example.com/realtime-prices", {
  cache: "no-store",
});
```

### Other Ways to Opt Out

```tsx
// Route segment config — makes ALL fetches in this route uncached
export const dynamic = "force-dynamic";

// Or at the fetch level
export const fetchCache = "default-no-store";
```

> [!warning]
> Using `cache: 'no-store'` on **any** fetch in a route will make the entire route dynamic, opting it out of the Full Route Cache as well.

---

## Caching Non-Fetch Data

For database queries or other non-fetch data sources, use the `unstable_cache` (or `cache` in newer versions):

```tsx
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

const getCachedProducts = unstable_cache(
  async () => {
    return db.products.findMany();
  },
  ["products"], // cache key
  {
    tags: ["products"],
    revalidate: 3600, // 1 hour
  }
);

export default async function ProductsPage() {
  const products = await getCachedProducts();

  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

> [!note]
> `unstable_cache` wraps any async function and gives it the same caching/tagging/revalidation capabilities as `fetch()`.

---

## Per-Route Revalidation Config

You can set a default revalidation time for all fetches in a route segment:

```tsx
// app/products/layout.tsx
export const revalidate = 3600; // Revalidate all data in this layout every hour

export default function ProductsLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return <section>{children}</section>;
}
```

The most specific (shortest) `revalidate` value wins when multiple segments set it.

---

## Data Cache vs Request Memoization

| Feature | Data Cache | Request Memoization |
|---------|-----------|-------------------|
| Scope | Across requests & deployments | Single render pass |
| Duration | Persistent until revalidated | Until rendering completes |
| Mechanism | Next.js cache layer | React's built-in dedup |
| Invalidation | `revalidateTag`, `revalidatePath`, time | Automatic (end of render) |
| Works with | `fetch()`, `unstable_cache` | `fetch()` only |

---

## Inspecting the Data Cache

During development, you can see cache behavior in the terminal output:

```
GET /products 200 in 56ms
  ├ fetch https://api.example.com/products (cache: HIT)
  └ fetch https://api.example.com/categories (cache: MISS)
```

> [!tip]
> Use `next build` and check the output — routes marked with `○` are static (cached), routes with `λ` are dynamic (not cached). The `ƒ` symbol indicates ISR routes.

---

## Key Takeaways

- The Data Cache stores individual `fetch()` results persistently on the server
- In Next.js 15+, fetch is **not cached by default** — opt in with `force-cache` or `revalidate`
- Use `next: { tags: [...] }` to tag fetches and `revalidateTag()` to invalidate
- Use `cache: 'no-store'` to always get fresh data (makes the route dynamic)
- `unstable_cache` extends caching to non-fetch data sources (DB queries, etc.)
- The Data Cache works alongside the Full Route Cache and Request Memoization
- Time-based revalidation uses the stale-while-revalidate pattern for best UX
