# `fetch()` in Server Components

## Overview

Next.js extends the native `fetch()` API in Server Components with **caching** and **revalidation** options. This is the primary way to fetch data in the App Router.

> [!info] Extended Fetch
> Next.js automatically extends the Web `fetch()` API to add caching, revalidation, and request deduplication. You don't need to install any data-fetching library for server-side data.

---

## Basic Usage

```tsx
// app/posts/page.tsx
export default async function PostsPage() {
  const res = await fetch("https://api.example.com/posts");

  if (!res.ok) {
    throw new Error("Failed to fetch posts");
  }

  const posts = await res.json();

  return (
    <ul>
      {posts.map((post: { id: string; title: string }) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

> [!tip] No `useEffect` needed
> In Server Components, you can `await` data directly in the component body — no `useEffect`, no `useState`, no loading states needed at this level.

---

## Caching Options

### `cache: 'force-cache'` (Default in Next.js 14)

Caches the response indefinitely (until revalidated). This is the **static** behavior.

```tsx
// Cached at build time — static rendering
const res = await fetch("https://api.example.com/posts", {
  cache: "force-cache", // Same as default
});
```

### `cache: 'no-store'`

Never caches the response. Every request fetches fresh data. This triggers **dynamic rendering**.

```tsx
// Always fetch fresh — dynamic rendering
const res = await fetch("https://api.example.com/posts", {
  cache: "no-store",
});
```

> [!warning] Default Changed in Next.js 15
> In Next.js 15, the default `fetch()` cache behavior changed to `no-store` (no caching by default). You must explicitly opt into caching with `force-cache` or `next.revalidate`.

---

## `next` Options

Next.js adds a `next` property to the fetch options for fine-grained control.

### Time-based Revalidation

```tsx
// Revalidate every 60 seconds (ISR behavior)
const res = await fetch("https://api.example.com/posts", {
  next: { revalidate: 60 },
});
```

### Cache Tags

Tags let you do **on-demand revalidation** of specific cached data:

```tsx
// Tag this fetch for targeted revalidation
const res = await fetch("https://api.example.com/posts", {
  next: {
    revalidate: 3600,
    tags: ["posts"],
  },
});

// Tag a specific resource
const res2 = await fetch(`https://api.example.com/posts/${id}`, {
  next: {
    tags: ["posts", `post-${id}`],
  },
});
```

Then revalidate by tag:

```tsx
"use server";
import { revalidateTag } from "next/cache";

export async function publishPost() {
  // ... save post
  revalidateTag("posts"); // Revalidates ALL fetches tagged with "posts"
}
```

---

## Full Caching Options Reference

| Option                       | Behavior                            | Rendering  |
| ---------------------------- | ----------------------------------- | ---------- |
| `cache: "force-cache"`       | Cache indefinitely                  | Static     |
| `cache: "no-store"`          | Never cache                         | Dynamic    |
| `next: { revalidate: 0 }`   | Same as `no-store`                  | Dynamic    |
| `next: { revalidate: 60 }`  | Cache, revalidate every 60s         | ISR        |
| `next: { tags: ["posts"] }`  | Cache with tag for on-demand revalidation | Static/ISR |

---

## Automatic Request Deduplication

Next.js automatically **deduplicates** identical `fetch()` calls within a single render pass. If multiple components fetch the same URL with the same options, only **one** network request is made.

```tsx
// app/layout.tsx
async function getUser() {
  // This fetch is deduped — only one actual request
  const res = await fetch("https://api.example.com/user", {
    next: { tags: ["user"] },
  });
  return res.json();
}

export default async function Layout({ children }: { children: React.ReactNode }) {
  const user = await getUser(); // Request #1
  return (
    <html>
      <body>
        <nav>{user.name}</nav>
        {children}
      </body>
    </html>
  );
}
```

```tsx
// app/page.tsx
async function getUser() {
  // Same URL + same options = DEDUPED (reuses result from layout)
  const res = await fetch("https://api.example.com/user", {
    next: { tags: ["user"] },
  });
  return res.json();
}

export default async function Page() {
  const user = await getUser(); // Request #2 — actually deduped!
  return <h1>Welcome, {user.name}</h1>;
}
```

> [!note] Deduplication Rules
> - Only works with `GET` requests (not POST, PUT, DELETE)
> - URL and options must match exactly
> - Only during a single server render pass
> - Works across components (layout + page + nested components)

---

## Fetching with Headers / Auth

```tsx
// app/dashboard/page.tsx
import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();
  const token = cookieStore.get("session")?.value;

  const res = await fetch("https://api.example.com/dashboard", {
    headers: {
      Authorization: `Bearer ${token}`,
      "Content-Type": "application/json",
    },
    cache: "no-store", // User-specific data should not be cached
  });

  if (!res.ok) throw new Error("Unauthorized");

  const data = await res.json();

  return (
    <div>
      <h1>Dashboard</h1>
      <pre>{JSON.stringify(data, null, 2)}</pre>
    </div>
  );
}
```

---

## Parallel Fetching

Fetch multiple resources simultaneously using `Promise.all`:

```tsx
// app/dashboard/page.tsx
async function getDashboardData() {
  const [usersRes, postsRes, statsRes] = await Promise.all([
    fetch("https://api.example.com/users", {
      next: { revalidate: 300, tags: ["users"] },
    }),
    fetch("https://api.example.com/posts", {
      next: { revalidate: 60, tags: ["posts"] },
    }),
    fetch("https://api.example.com/stats", {
      cache: "no-store",
    }),
  ]);

  return {
    users: await usersRes.json(),
    posts: await postsRes.json(),
    stats: await statsRes.json(),
  };
}

export default async function DashboardPage() {
  const { users, posts, stats } = await getDashboardData();

  return (
    <div>
      <h1>Dashboard</h1>
      <p>Users: {users.length}</p>
      <p>Posts: {posts.length}</p>
      <p>Revenue: ${stats.revenue}</p>
    </div>
  );
}
```

---

## Error Handling

```tsx
async function fetchWithErrorHandling<T>(
  url: string,
  options?: RequestInit & { next?: { revalidate?: number; tags?: string[] } }
): Promise<T> {
  const res = await fetch(url, options);

  if (!res.ok) {
    throw new Error(`Fetch failed: ${res.status} ${res.statusText}`);
  }

  return res.json();
}

// Usage
export default async function Page() {
  const posts = await fetchWithErrorHandling<Post[]>(
    "https://api.example.com/posts",
    { next: { revalidate: 60, tags: ["posts"] } }
  );

  return <PostList posts={posts} />;
}
```

---

## Key Takeaways

> [!summary]
> - Next.js extends `fetch()` with `cache` and `next` options
> - `cache: 'force-cache'` → static, `cache: 'no-store'` → dynamic
> - `next: { revalidate: N }` enables ISR (time-based revalidation)
> - `next: { tags: [...] }` enables on-demand revalidation with `revalidateTag()`
> - Identical `fetch()` calls are **automatically deduplicated** in a single render
> - Deduplication only works for `GET` requests with matching URL + options
> - Use `Promise.all()` for parallel data fetching
> - In Next.js 15+, fetch defaults to **no caching** (`no-store`)
