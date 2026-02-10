# Full Route Cache

The **Full Route Cache** is a server-side cache that stores the **complete HTML** and **React Server Component (RSC) Payload** for routes at **build time**. This is what makes static pages in Next.js blazing fast — the server doesn't need to re-render the page on every request.

---

## How It Works

When you build your Next.js app (`next build`), every route that can be statically determined is rendered and the output is stored:

1. **HTML** — The fully rendered page markup
2. **RSC Payload** — A compact binary representation of the React Server Components tree

On subsequent requests, Next.js serves these cached artifacts directly — no rendering, no data fetching.

```
Build Time:
  Route /about → Render → Cache HTML + RSC Payload

Request Time:
  GET /about → Serve cached HTML + RSC Payload (instant)
```

> [!note]
> The Full Route Cache only applies to **statically renderable routes**. If your route uses `cookies()`, `headers()`, `searchParams`, or uncached `fetch()`, it becomes dynamic and is **not** cached.

---

## Static vs Dynamic Routes

Next.js automatically determines whether a route is **static** or **dynamic** at build time.

### Static Route (Cached)

```tsx
// app/about/page.tsx
export default function AboutPage() {
  return (
    <div>
      <h1>About Us</h1>
      <p>We build great software.</p>
    </div>
  );
}
```

This page has no dynamic dependencies — it's rendered once at build time and cached.

### Dynamic Route (Not Cached)

```tsx
// app/dashboard/page.tsx
import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();
  const session = cookieStore.get("session");

  return (
    <div>
      <h1>Dashboard</h1>
      <p>Welcome, user {session?.value}</p>
    </div>
  );
}
```

> [!warning]
> Using `cookies()`, `headers()`, or `searchParams` opts a route **out** of the Full Route Cache entirely. The page will be rendered fresh on every request.

---

## Fetching Data in Static Routes

If your page fetches data but the fetch is cached (default behavior), the route remains static:

```tsx
// app/posts/page.tsx
async function getPosts() {
  const res = await fetch("https://api.example.com/posts", {
    next: { revalidate: 3600 }, // revalidate every hour
  });
  return res.json();
}

export default async function PostsPage() {
  const posts = await getPosts();

  return (
    <div>
      <h1>Blog Posts</h1>
      <ul>
        {posts.map((post: { id: string; title: string }) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

> [!tip]
> Adding `next: { revalidate: N }` keeps the route in the Full Route Cache but tells Next.js to regenerate it in the background after `N` seconds (ISR).

---

## Opting Out of the Full Route Cache

You can force a route to be dynamic in several ways:

### 1. Export `dynamic = 'force-dynamic'`

```tsx
// app/live-data/page.tsx
export const dynamic = "force-dynamic";

export default async function LiveDataPage() {
  const res = await fetch("https://api.example.com/realtime");
  const data = await res.json();

  return <div>{JSON.stringify(data)}</div>;
}
```

### 2. Use `no-store` on Fetch

```tsx
const res = await fetch("https://api.example.com/data", {
  cache: "no-store",
});
```

### 3. Use Dynamic Functions

```tsx
import { headers } from "next/headers";

export default async function Page() {
  const headersList = await headers();
  const userAgent = headersList.get("user-agent");
  return <p>Your UA: {userAgent}</p>;
}
```

---

## Invalidation

The Full Route Cache is invalidated in these scenarios:

| Method | Description |
|--------|-------------|
| `revalidatePath()` | Purges the cache for a specific path |
| `revalidateTag()` | Purges all entries associated with a cache tag |
| Redeployment | A new `next build` regenerates all static routes |
| Time-based (ISR) | After `revalidate` seconds, the next request triggers background regeneration |

```tsx
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";

export async function publishPost() {
  // ... save to database
  revalidatePath("/posts"); // Invalidate Full Route Cache for /posts
}
```

---

## Interaction with Other Caches

The Full Route Cache sits in a chain of caches:

```
Client Request
  → Router Cache (client-side)
    → Full Route Cache (server-side, build-time)
      → Data Cache (per-fetch, persistent)
        → Origin (API / Database)
```

> [!note]
> Invalidating the Full Route Cache with `revalidatePath` also clears the **Router Cache** on the next navigation, ensuring the client gets fresh data.

---

## `generateStaticParams`

For dynamic route segments, use `generateStaticParams` to pre-render pages at build time:

```tsx
// app/posts/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch("https://api.example.com/posts").then((r) =>
    r.json()
  );

  return posts.map((post: { slug: string }) => ({
    slug: post.slug,
  }));
}

export default async function PostPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await fetch(`https://api.example.com/posts/${slug}`).then((r) =>
    r.json()
  );

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

> [!tip]
> Pages generated with `generateStaticParams` are fully cached at build time. If a slug is requested that wasn't pre-generated, Next.js can render it on-demand and cache it for subsequent requests (`dynamicParams = true` by default).

---

## Key Takeaways

- The Full Route Cache stores **HTML + RSC Payload** at build time for static routes
- Routes using `cookies()`, `headers()`, `searchParams`, or uncached fetch are **dynamic** and skip this cache
- Use `revalidatePath()` / `revalidateTag()` to invalidate cached routes on demand
- ISR (`next: { revalidate: N }`) keeps routes cached but refreshes them periodically
- `generateStaticParams` pre-renders dynamic segments at build time
- This cache is the reason Next.js static pages load almost instantly — no server work at request time
