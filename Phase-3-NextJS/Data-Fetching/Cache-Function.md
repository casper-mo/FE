# `cache()` Function for Request Deduplication

## Overview

React's `cache()` function lets you **memoize** the result of a function call so that if it's called multiple times during a single server render, the function only executes **once**. This is essential for sharing data across components without prop drilling.

> [!info] React `cache()` vs Next.js `fetch()` Deduplication
> - Next.js `fetch()` — automatically deduplicates identical `fetch()` calls
> - React `cache()` — deduplicates **any** function call (DB queries, computations, etc.)

---

## Basic Usage

```tsx
// lib/data.ts
import { cache } from "react";

export const getUser = cache(async (id: string) => {
  const res = await fetch(`https://api.example.com/users/${id}`);
  if (!res.ok) throw new Error("Failed to fetch user");
  return res.json();
});
```

Now `getUser` can be called in multiple components during the same render, and the actual function body runs only **once** per unique argument:

```tsx
// app/layout.tsx
import { getUser } from "@/lib/data";

export default async function Layout({ children }: { children: React.ReactNode }) {
  const user = await getUser("user-123"); // First call — executes

  return (
    <html>
      <body>
        <nav>Welcome, {user.name}</nav>
        {children}
      </body>
    </html>
  );
}
```

```tsx
// app/page.tsx
import { getUser } from "@/lib/data";

export default async function Page() {
  const user = await getUser("user-123"); // Second call — returns cached result!

  return (
    <div>
      <h1>{user.name}'s Dashboard</h1>
      <p>Email: {user.email}</p>
    </div>
  );
}
```

> [!tip] Single Render Scope
> `cache()` memoization lasts for the **duration of a single server render**. Each new request gets a fresh cache — there's no data leaking between users.

---

## Use Case: Shared Data Across Layouts and Pages

The most common use case is avoiding redundant data fetching when both the layout and page need the same data.

### Without `cache()` — Redundant fetches

```tsx
// ❌ Without cache — fetches twice (for non-fetch functions)
// layout.tsx
const user = await getUserFromDB("123"); // DB query #1

// page.tsx
const user = await getUserFromDB("123"); // DB query #2 (redundant!)
```

### With `cache()` — Single execution

```tsx
// lib/data.ts
import { cache } from "react";
import { db } from "./db";

export const getUserFromDB = cache(async (userId: string) => {
  console.log("Fetching user from DB..."); // Logs only ONCE per render
  return db.user.findUnique({ where: { id: userId } });
});
```

```tsx
// app/[userId]/layout.tsx
import { getUserFromDB } from "@/lib/data";

export default async function UserLayout({
  params,
  children,
}: {
  params: Promise<{ userId: string }>;
  children: React.ReactNode;
}) {
  const { userId } = await params;
  const user = await getUserFromDB(userId); // Executes DB query

  return (
    <div>
      <header>
        <h1>{user.name}</h1>
        <p>{user.role}</p>
      </header>
      {children}
    </div>
  );
}
```

```tsx
// app/[userId]/page.tsx
import { getUserFromDB } from "@/lib/data";

export default async function UserPage({
  params,
}: {
  params: Promise<{ userId: string }>;
}) {
  const { userId } = await params;
  const user = await getUserFromDB(userId); // Returns cached result!

  return (
    <div>
      <h2>Profile Details</h2>
      <p>Email: {user.email}</p>
      <p>Joined: {user.createdAt.toLocaleDateString()}</p>
    </div>
  );
}
```

---

## `cache()` with Database Queries

```tsx
// lib/data.ts
import { cache } from "react";
import { db } from "./db";

// Cache database queries for the duration of a request
export const getPost = cache(async (slug: string) => {
  return db.post.findUnique({
    where: { slug },
    include: {
      author: true,
      tags: true,
      _count: { select: { comments: true } },
    },
  });
});

export const getPostComments = cache(async (postId: string) => {
  return db.comment.findMany({
    where: { postId },
    include: { author: true },
    orderBy: { createdAt: "desc" },
  });
});

export const getCurrentUser = cache(async () => {
  const { cookies } = await import("next/headers");
  const cookieStore = await cookies();
  const sessionId = cookieStore.get("session")?.value;

  if (!sessionId) return null;

  return db.user.findFirst({
    where: { sessions: { some: { id: sessionId } } },
  });
});
```

---

## How `cache()` Works — Arguments as Key

The cached function uses its **arguments** as the cache key. Same arguments = cached result. Different arguments = new execution.

```tsx
import { cache } from "react";

const getProduct = cache(async (id: string) => {
  console.log(`Fetching product ${id}`);
  return fetch(`/api/products/${id}`).then((r) => r.json());
});

// During a single render:
await getProduct("abc"); // Logs: "Fetching product abc"
await getProduct("abc"); // No log — returns cached result
await getProduct("xyz"); // Logs: "Fetching product xyz" — different argument
await getProduct("xyz"); // No log — cached
```

> [!warning] Reference Equality for Objects
> `cache()` uses **reference equality** for arguments. Passing a new object literal each time will NOT deduplicate:
> ```tsx
> // ❌ Won't deduplicate — new object each time
> const getData = cache(async (filters: { page: number }) => { ... });
> await getData({ page: 1 }); // Executes
> await getData({ page: 1 }); // Executes AGAIN — different object reference!
> ```
> Use **primitive arguments** (strings, numbers) as keys.

---

## Preloading Pattern

Use `cache()` with a preload function to start loading data early:

```tsx
// lib/data.ts
import { cache } from "react";

export const getArticle = cache(async (slug: string) => {
  const res = await fetch(`https://api.example.com/articles/${slug}`);
  return res.json();
});

// Preload function — starts the fetch without awaiting
export function preloadArticle(slug: string) {
  void getArticle(slug);
}
```

```tsx
// app/blog/[slug]/page.tsx
import { getArticle, preloadArticle } from "@/lib/data";
import Article from "./Article";

export default async function BlogPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;

  // Start fetching immediately (doesn't block rendering)
  preloadArticle(slug);

  // ... other logic

  // By the time we await, the data might already be ready
  const article = await getArticle(slug);

  return <Article data={article} />;
}
```

---

## `cache()` vs Other Caching Mechanisms

| Mechanism              | Scope                | Works With          | Duration              |
| ---------------------- | -------------------- | ------------------- | --------------------- |
| React `cache()`        | Single render        | Any async function  | One server render      |
| `fetch()` deduplication| Single render        | `fetch()` only      | One server render      |
| `unstable_cache()`     | Across requests      | Any async function  | Time-based / on-demand |
| `"use cache"` directive| Across requests      | Any async function  | Time-based / on-demand |

---

## Key Takeaways

> [!summary]
> - `cache()` from React **memoizes** function results within a single server render
> - Use it to **share data** between layouts and pages without prop drilling
> - Essential for **database queries** that multiple components need
> - Arguments are used as cache keys — use **primitives**, not objects
> - Scope is **per-request** — no data leaks between users
> - Use the **preload pattern** to start fetching data before it's needed
> - `cache()` complements `fetch()` deduplication — use it for non-fetch operations
