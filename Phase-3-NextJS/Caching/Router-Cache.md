# Router Cache

The **Router Cache** (also called the **Client-side Cache** or **Prefetch Cache**) is an in-memory cache that lives in the user's browser. It stores the **RSC Payload** of previously visited (and prefetched) route segments, enabling instant client-side navigation without a server round-trip.

---

## How It Works

When a user navigates between pages using `<Link>` or `router.push()`, Next.js:

1. Checks the Router Cache for the target route
2. If **HIT** — renders the cached RSC payload instantly (no network request)
3. If **MISS** — fetches the RSC payload from the server, renders it, and stores it in the cache

```
User clicks <Link href="/about">
  → Router Cache HIT? → Render instantly
  → Router Cache MISS? → Fetch RSC payload → Render → Store in cache
```

> [!note]
> The Router Cache is entirely **client-side** and lives in the browser's memory. It's separate from the server-side Full Route Cache and Data Cache. It resets on a full page reload (hard refresh).

---

## Prefetching

Next.js **prefetches** routes in the background when `<Link>` components enter the viewport:

```tsx
import Link from "next/link";

export default function Navigation() {
  return (
    <nav>
      {/* These routes are prefetched when the link enters the viewport */}
      <Link href="/about">About</Link>
      <Link href="/products">Products</Link>
      <Link href="/contact">Contact</Link>
    </nav>
  );
}
```

### Prefetch Behavior

| Link Type | What's Prefetched | Cache Duration |
|-----------|-------------------|---------------|
| Static route | Full RSC payload | 5 minutes |
| Dynamic route | Partial (up to first `loading.tsx`) | 30 seconds |
| `prefetch={false}` | Nothing prefetched | — |

```tsx
{/* Disable prefetching for costly routes */}
<Link href="/heavy-dashboard" prefetch={false}>
  Dashboard
</Link>

{/* Force full prefetch even for dynamic routes */}
<Link href="/products/123" prefetch={true}>
  Product Details
</Link>
```

> [!tip]
> For dynamic routes, Next.js only prefetches up to the nearest `loading.tsx` boundary. This means the loading skeleton is cached, enabling an instant transition with a loading state while the dynamic content loads.

---

## Cache Duration

The Router Cache has different lifetimes depending on how routes were cached:

### Default Durations

| Type | Duration | Description |
|------|----------|-------------|
| Prefetched (static) | 5 minutes | Full page prefetch |
| Prefetched (dynamic) | 30 seconds | Partial prefetch up to `loading.tsx` |
| Visited route | Session duration | Until hard refresh or tab close |

> [!warning]
> In Next.js 15, the default Router Cache duration for page segments was changed to **0 seconds**. This means pages are no longer cached across navigations by default. Layouts and loading states are still cached. You can opt back in with `staleTimes` in `next.config.js`.

### Configuring `staleTimes` (Next.js 15+)

```tsx
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    staleTimes: {
      dynamic: 30,  // Cache dynamic pages for 30 seconds
      static: 300,  // Cache static pages for 5 minutes
    },
  },
};

export default nextConfig;
```

---

## Invalidating the Router Cache

### 1. `router.refresh()`

Force the current route to re-fetch from the server, bypassing the Router Cache:

```tsx
"use client";

import { useRouter } from "next/navigation";

export function RefreshButton() {
  const router = useRouter();

  return (
    <button
      onClick={() => {
        router.refresh(); // Re-fetches RSC payload from the server
      }}
    >
      Refresh Data
    </button>
  );
}
```

> [!note]
> `router.refresh()` does **not** cause a full page reload. It re-fetches the RSC payload for the current route while preserving React state (like form inputs, scroll position).

### 2. Server Actions with `revalidatePath` / `revalidateTag`

When a Server Action calls `revalidatePath()` or `revalidateTag()`, the Router Cache is also invalidated:

```tsx
"use server";

import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  await db.posts.create({
    title: formData.get("title") as string,
    content: formData.get("content") as string,
  });

  // This invalidates BOTH the server caches AND the Router Cache
  revalidatePath("/posts");
}
```

### 3. `cookies.set()` / `cookies.delete()`

Setting or deleting cookies in a Server Action automatically invalidates the entire Router Cache:

```tsx
"use server";

import { cookies } from "next/headers";

export async function setTheme(theme: string) {
  const cookieStore = await cookies();
  cookieStore.set("theme", theme);
  // Entire Router Cache is invalidated
}
```

### 4. Hard Refresh

A browser hard refresh (`Ctrl + Shift + R`) clears the Router Cache entirely.

---

## How It Relates to Other Caches

```
Browser Navigation
  → Router Cache (client-side, in-memory)
    → Full Route Cache (server-side, build-time)
      → Data Cache (server-side, per-fetch)
```

The Router Cache is the **first layer** checked. If it has the route's RSC payload, no request goes to the server at all.

---

## Common Patterns

### After a Mutation — Refresh the Page

```tsx
"use client";

import { useRouter } from "next/navigation";
import { addToCart } from "@/app/actions";

export function AddToCartButton({ productId }: { productId: string }) {
  const router = useRouter();

  async function handleClick() {
    await addToCart(productId);
    router.refresh(); // Ensure the updated cart is shown
  }

  return <button onClick={handleClick}>Add to Cart</button>;
}
```

### Combining with `startTransition`

```tsx
"use client";

import { useRouter } from "next/navigation";
import { useTransition } from "react";

export function OptimisticUpdate() {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();

  function handleUpdate() {
    startTransition(() => {
      router.refresh();
    });
  }

  return (
    <div>
      <button onClick={handleUpdate} disabled={isPending}>
        {isPending ? "Updating..." : "Update"}
      </button>
    </div>
  );
}
```

---

## Debugging the Router Cache

There's no built-in DevTools panel for the Router Cache, but you can observe it by:

- Watching the **Network tab** — if no RSC request is made on navigation, it's a cache hit
- Looking for `RSC: 1` headers in network requests (indicates RSC payload fetch)
- Using `router.refresh()` to force a miss and compare behavior

> [!tip]
> In development mode, the Router Cache behaves differently — it's invalidated on every navigation to ensure you always see fresh content. Test caching behavior in **production builds** (`next build && next start`).

---

## Key Takeaways

- The Router Cache is a **client-side, in-memory** cache for RSC payloads
- It enables **instant navigation** between previously visited or prefetched routes
- `<Link>` components automatically prefetch routes when they enter the viewport
- In Next.js 15+, page segments have 0s default cache duration (configurable via `staleTimes`)
- Use `router.refresh()` to re-fetch the current route without a full reload
- Server Actions calling `revalidatePath()` / `revalidateTag()` also clear the Router Cache
- The cache resets on hard refresh or tab close
- Always test cache behavior with production builds, not dev mode
