# Cache Invalidation Strategies

Choosing the right caching strategy is one of the most impactful architectural decisions in a Next.js app. This guide covers the major strategies, when to use each, and best practices for keeping your app fast and your data fresh.

---

## The Two Fundamental Approaches

### 1. Time-Based Revalidation (ISR)

Cache data for a fixed duration. After it expires, serve stale content while regenerating in the background.

```tsx
// Revalidate every 60 seconds
const res = await fetch("https://api.example.com/products", {
  next: { revalidate: 60 },
});
```

**Pros:** Simple, predictable, no extra infrastructure
**Cons:** Data can be stale for up to N seconds after a change

### 2. On-Demand Revalidation

Explicitly purge the cache when data changes (via webhooks, Server Actions, etc.).

```tsx
"use server";
import { revalidateTag } from "next/cache";

export async function updateProduct(id: string) {
  await db.products.update(id);
  revalidateTag(`product-${id}`);
}
```

**Pros:** Instant freshness after mutations
**Cons:** Requires explicit invalidation logic for every change

> [!tip]
> The best approach is often **combining both** — on-demand revalidation for known mutations, plus a time-based fallback as a safety net.

---

## Stale-While-Revalidate (SWR)

This is the core pattern behind ISR and applies across all Next.js caches:

```
1. Request comes in
2. If cached data exists and is FRESH → serve it (fast)
3. If cached data exists but is STALE → serve it (fast) + refetch in background
4. If no cached data → fetch from origin (slower first load)
5. Next request gets the fresh data
```

```tsx
// app/products/page.tsx
export const revalidate = 120; // 2 minutes

export default async function ProductsPage() {
  const products = await fetch("https://api.example.com/products", {
    next: { revalidate: 120 },
  }).then((r) => r.json());

  return (
    <div>
      <h1>Products</h1>
      {/* Users always see a fast response — even if data is slightly stale */}
      {products.map((p: { id: string; name: string; price: number }) => (
        <div key={p.id}>
          <h2>{p.name}</h2>
          <p>${p.price}</p>
        </div>
      ))}
    </div>
  );
}
```

> [!note]
> The user **never waits** for data to be fetched. They either see cached (possibly stale) data immediately, or trigger a background refresh that the next visitor benefits from.

---

## Per-User vs Shared Cache

### Shared Cache (Default)

By default, all Next.js caches (Data Cache, Full Route Cache) are **shared across all users**. This is great for public content but dangerous for personalized data.

```tsx
// ✅ Safe for shared cache — same content for all users
const res = await fetch("https://api.example.com/public-products", {
  next: { tags: ["products"], revalidate: 300 },
});
```

### Per-User Data — Do NOT Cache Shared

```tsx
// ❌ DANGEROUS — this would cache user-specific data for ALL users
const res = await fetch("https://api.example.com/my-orders", {
  headers: { Authorization: `Bearer ${token}` },
  next: { revalidate: 60 }, // This caches the first user's orders for everyone!
});
```

> [!warning]
> **Never use the Data Cache for personalized/authenticated data** unless your cache key includes the user identity. The shared Data Cache does not differentiate between users.

### Correct Pattern for Per-User Data

```tsx
// Option 1: Skip the cache entirely
const res = await fetch("https://api.example.com/my-orders", {
  headers: { Authorization: `Bearer ${token}` },
  cache: "no-store", // Always fetch fresh, per-user data
});

// Option 2: Use unstable_cache with user-specific key
import { unstable_cache } from "next/cache";

const getUserOrders = (userId: string) =>
  unstable_cache(
    async () => {
      return db.orders.findMany({ where: { userId } });
    },
    [`orders-${userId}`], // User-specific cache key
    { tags: [`user-${userId}-orders`], revalidate: 60 }
  );
```

---

## Strategy Matrix

Use this table to pick the right strategy for your data type:

| Content Type | Strategy | Revalidation | Cache |
|-------------|----------|--------------|-------|
| Marketing pages | Static (build) | On deploy | Full Route Cache |
| Blog posts | ISR + On-demand | 5 min + webhook | Data + Full Route |
| Product catalog | ISR + On-demand | 1 min + webhook | Data + Full Route |
| User dashboard | Dynamic | none | No server cache |
| Live stock prices | Dynamic | none | No cache |
| Comments section | Short ISR | 30 sec | Data Cache |
| Search results | Dynamic | none | No cache |
| Settings page | Dynamic | none | Per-user only |

---

## Layered Caching Strategy

Combine multiple cache layers for maximum performance:

```tsx
// app/products/[id]/page.tsx

// Layer 1: Generate static pages at build time
export async function generateStaticParams() {
  const products = await fetch("https://api.example.com/products").then((r) =>
    r.json()
  );
  return products.map((p: { id: string }) => ({ id: p.id }));
}

// Layer 2: ISR as a safety net
export const revalidate = 3600; // 1 hour fallback

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  // Layer 3: Data Cache with tag for on-demand invalidation
  const product = await fetch(`https://api.example.com/products/${id}`, {
    next: {
      tags: [`product-${id}`, "products"],
      revalidate: 3600,
    },
  }).then((r) => r.json());

  return (
    <div>
      <h1>{product.name}</h1>
      <p>${product.price}</p>
    </div>
  );
}
```

```tsx
// Layer 4: On-demand invalidation via Server Action
"use server";
import { revalidateTag } from "next/cache";

export async function updateProductPrice(id: string, price: number) {
  await db.products.update({ where: { id }, data: { price } });
  revalidateTag(`product-${id}`);
}
```

---

## Common Anti-Patterns

### 1. Caching Everything

```tsx
// ❌ Don't cache user-specific or rapidly changing data
const res = await fetch("/api/notifications", {
  next: { revalidate: 3600 }, // Notifications stale for an hour?
});
```

### 2. Over-Invalidating

```tsx
// ❌ Don't nuke the entire cache for a small change
revalidatePath("/", "layout"); // This purges EVERYTHING

// ✅ Be specific
revalidateTag(`product-${id}`);
```

### 3. Forgetting About the Router Cache

```tsx
// ❌ Server cache is invalidated but client still shows stale data
revalidateTag("products");
// User navigating via <Link> may still see the Router Cache

// ✅ After mutation, the Router Cache is auto-invalidated 
// when using Server Actions. For manual cases:
"use client";
import { useRouter } from "next/navigation";
const router = useRouter();
router.refresh(); // Forces client-side refresh
```

> [!warning]
> When revalidating from a Route Handler (not a Server Action), the Router Cache is **not** automatically invalidated. The client may still show stale data until the Router Cache expires or the user hard-refreshes.

---

## Best Practices Checklist

- [ ] **Public, rarely-changing content** → Static generation + long revalidate intervals
- [ ] **CMS-driven content** → ISR + on-demand revalidation via webhooks
- [ ] **User-specific data** → `cache: 'no-store'` or dynamic rendering
- [ ] **After mutations** → `revalidateTag()` for surgical invalidation
- [ ] **Safety net** → Always set a `revalidate` time even with on-demand revalidation
- [ ] **Tag everything** → Use consistent tags (`entity`, `entity-id`) for easy invalidation
- [ ] **Monitor cache behavior** → Check build output (`○` static, `λ` dynamic, `ƒ` ISR)
- [ ] **Test in production mode** → Dev mode disables some caching behaviors

> [!tip]
> Think of caching in layers: **CDN → Router Cache → Full Route Cache → Data Cache → Origin**. Each layer can be tuned independently. Your goal is to serve as many requests as possible from the outermost (fastest) layer.

---

## Decision Flowchart

```
Is the data user-specific?
  → YES: Use dynamic rendering (no-store / force-dynamic)
  → NO: Is the data time-sensitive (seconds matter)?
    → YES: Short revalidate (10-30s) + on-demand
    → NO: Does the data change on known events?
      → YES: ISR + on-demand revalidation
      → NO: Static generation (build-time only)
```

---

## Key Takeaways

- **Time-based (ISR)** is simple and great for most content — set it and forget it
- **On-demand** gives instant freshness but needs explicit invalidation logic
- **Combine both** for the best of both worlds: on-demand for known changes, time-based as a safety net
- **Never cache personalized data** in shared caches without per-user cache keys
- **Stale-while-revalidate** ensures users always get fast responses
- **Tag your fetches** with a consistent strategy for easy surgical invalidation
- **Layer your caches** — CDN, Router Cache, Full Route Cache, Data Cache — tune each one
- **Test in production mode** to verify actual caching behavior
