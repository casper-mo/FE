# `unstable_cache` / `"use cache"` Directive

## Overview

While `fetch()` has built-in caching in Next.js, **non-fetch operations** (database queries, computations, third-party SDK calls) need explicit caching. Next.js provides `unstable_cache` and the newer `"use cache"` directive for this purpose.

> [!info] Two Approaches
> - **`unstable_cache`** — Available since Next.js 14. Function-based API for caching arbitrary async operations.
> - **`"use cache"`** — Introduced in Next.js 15. Directive-based API (similar to `"use server"`). More ergonomic.

---

## `unstable_cache`

### Basic Usage

```tsx
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

const getCachedPosts = unstable_cache(
  // The async function to cache
  async () => {
    return db.post.findMany({
      orderBy: { createdAt: "desc" },
      take: 10,
    });
  },
  // Cache key parts (unique identifier)
  ["posts-list"],
  // Options
  {
    revalidate: 60, // Revalidate every 60 seconds
    tags: ["posts"], // Tags for on-demand revalidation
  }
);

export default async function PostsPage() {
  const posts = await getCachedPosts();

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

### With Arguments

```tsx
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

const getCachedUser = unstable_cache(
  async (userId: string) => {
    return db.user.findUnique({
      where: { id: userId },
      include: { posts: true },
    });
  },
  ["user-by-id"], // Base cache key
  {
    revalidate: 300,
    tags: ["users"],
  }
);

export default async function UserPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const user = await getCachedUser(id);

  if (!user) return <p>User not found</p>;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.posts.length} posts</p>
    </div>
  );
}
```

### API Signature

```tsx
unstable_cache(
  fetchFunction: (...args: any[]) => Promise<any>,
  keyParts?: string[],
  options?: {
    revalidate?: number | false; // Seconds or disable
    tags?: string[];             // For revalidateTag()
  }
);
```

> [!warning] Key Parts
> The `keyParts` array combined with the function arguments form the **complete cache key**. Use unique key parts to avoid cache collisions between different functions.

---

## `"use cache"` Directive (Next.js 15+)

The `"use cache"` directive is a more ergonomic alternative to `unstable_cache`. Like `"use server"`, it's placed at the top of a file or inside a function.

### Enabling `"use cache"`

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    dynamicIO: true, // Required for "use cache"
  },
};

export default nextConfig;
```

### File-Level Usage

All exported functions in the file become cached:

```tsx
// lib/cached-data.ts
"use cache";

import { db } from "@/lib/db";

export async function getPosts() {
  return db.post.findMany({
    orderBy: { createdAt: "desc" },
    take: 20,
  });
}

export async function getCategories() {
  return db.category.findMany({
    include: { _count: { select: { posts: true } } },
  });
}
```

### Function-Level Usage

```tsx
// app/posts/page.tsx
import { db } from "@/lib/db";

async function getPosts() {
  "use cache";
  return db.post.findMany({
    orderBy: { createdAt: "desc" },
  });
}

export default async function PostsPage() {
  const posts = await getPosts();

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

### With `cacheTag` and `cacheLife`

```tsx
import { cacheTag, cacheLife } from "next/cache";
import { db } from "@/lib/db";

async function getProducts(category: string) {
  "use cache";

  cacheTag("products", `category-${category}`);
  cacheLife("hours"); // Built-in profile: caches for hours

  return db.product.findMany({
    where: { category },
    orderBy: { name: "asc" },
  });
}
```

### Cache Life Profiles

```tsx
import { cacheLife } from "next/cache";

async function getData() {
  "use cache";

  // Built-in profiles:
  cacheLife("seconds"); // Short-lived cache
  cacheLife("minutes"); // Minutes
  cacheLife("hours");   // Hours
  cacheLife("days");    // Days
  cacheLife("weeks");   // Weeks
  cacheLife("max");     // Maximum cache duration
}
```

You can also define custom profiles in `next.config.ts`:

```ts
// next.config.ts
const nextConfig: NextConfig = {
  experimental: {
    dynamicIO: true,
    cacheLife: {
      "blog-posts": {
        stale: 300,      // 5 minutes — serve stale
        revalidate: 600, // 10 minutes — revalidate in background
        expire: 3600,    // 1 hour — expire completely
      },
      "user-profile": {
        stale: 60,
        revalidate: 120,
        expire: 300,
      },
    },
  },
};
```

```tsx
async function getBlogPosts() {
  "use cache";
  cacheLife("blog-posts"); // Uses custom profile
  return db.post.findMany();
}
```

---

## Cache Tags and Revalidation

Both `unstable_cache` and `"use cache"` support tagged revalidation:

```tsx
// lib/data.ts
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

export const getProductsByCategory = unstable_cache(
  async (categoryId: string) => {
    return db.product.findMany({ where: { categoryId } });
  },
  ["products-by-category"],
  {
    tags: ["products"],
    revalidate: 600,
  }
);
```

```tsx
// app/actions.ts
"use server";

import { revalidateTag } from "next/cache";

export async function addProduct(formData: FormData) {
  await db.product.create({
    data: {
      name: formData.get("name") as string,
      categoryId: formData.get("categoryId") as string,
    },
  });

  // Revalidate all caches tagged with "products"
  revalidateTag("products");
}
```

---

## Caching Database Queries — Patterns

### Pattern 1: Cached Query Module

```tsx
// lib/queries/posts.ts
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

export const getPublishedPosts = unstable_cache(
  async (page: number = 1, limit: number = 10) => {
    const posts = await db.post.findMany({
      where: { published: true },
      orderBy: { createdAt: "desc" },
      skip: (page - 1) * limit,
      take: limit,
      include: { author: { select: { name: true, avatar: true } } },
    });

    const total = await db.post.count({ where: { published: true } });

    return { posts, total, pages: Math.ceil(total / limit) };
  },
  ["published-posts"],
  { revalidate: 60, tags: ["posts"] }
);

export const getPostBySlug = unstable_cache(
  async (slug: string) => {
    return db.post.findUnique({
      where: { slug },
      include: {
        author: true,
        tags: true,
        comments: {
          include: { author: true },
          orderBy: { createdAt: "desc" },
        },
      },
    });
  },
  ["post-by-slug"],
  { revalidate: 300, tags: ["posts"] }
);
```

### Pattern 2: Using `"use cache"` for Cleaner Code

```tsx
// lib/queries/products.ts
"use cache";

import { cacheTag, cacheLife } from "next/cache";
import { db } from "@/lib/db";

export async function getFeaturedProducts() {
  cacheTag("products", "featured");
  cacheLife("hours");

  return db.product.findMany({
    where: { featured: true },
    orderBy: { rating: "desc" },
    take: 8,
  });
}

export async function getProductDetail(slug: string) {
  cacheTag("products", `product-${slug}`);
  cacheLife("minutes");

  return db.product.findUnique({
    where: { slug },
    include: { reviews: true, category: true },
  });
}
```

---

## `unstable_cache` vs `"use cache"` Comparison

| Feature                | `unstable_cache`          | `"use cache"`              |
| ---------------------- | ------------------------- | -------------------------- |
| Availability           | Next.js 14+               | Next.js 15+                |
| API Style              | Function wrapper          | Directive                  |
| Key Management         | Manual (`keyParts`)       | Automatic                  |
| Cache Life             | `revalidate` option       | `cacheLife()` profiles     |
| Tags                   | `tags` option             | `cacheTag()` function      |
| Stability              | "Unstable" prefix         | Newer, also evolving       |
| Requires config        | No                        | `dynamicIO: true`          |

---

## Key Takeaways

> [!summary]
> - Use `unstable_cache` or `"use cache"` to cache **non-fetch** operations (DB queries, SDK calls)
> - `unstable_cache` takes a function, key parts, and options (revalidate + tags)
> - `"use cache"` is a directive placed at file or function level — more ergonomic
> - Both support **tagged revalidation** with `revalidateTag()`
> - `cacheLife()` provides named cache duration profiles (seconds, minutes, hours, etc.)
> - Always provide unique **cache keys/tags** to avoid collisions
> - These caches persist **across requests** (unlike React `cache()` which is per-render)
> - `"use cache"` requires `experimental.dynamicIO: true` in Next.js config
