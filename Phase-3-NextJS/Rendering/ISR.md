# Incremental Static Regeneration (ISR)

## Overview

ISR allows you to create or update static pages **after** the site has been built, without needing a full rebuild. It combines the performance benefits of static generation with the freshness of dynamic rendering.

> [!info] Stale-While-Revalidate
> ISR follows the **stale-while-revalidate** strategy: serve the cached (stale) page immediately, then regenerate it in the background. The next visitor gets the updated page.

---

## How ISR Works

```
1. First request  → Serve static page (built at build time or on first visit)
2. Within revalidate window → Serve cached page (fast!)
3. After revalidate expires → Serve stale page, trigger background regeneration
4. Next request → Serve the newly regenerated page
```

```
Timeline (revalidate: 60):
──────────────────────────────────────────────────────>
t=0     t=30      t=60       t=61        t=62
Build   Request   Expired    Request     Serve NEW page
        (cached)  window     (stale +    (regenerated)
                             revalidate)
```

---

## Time-Based Revalidation

### Using `fetch()` options

```tsx
// app/posts/page.tsx
async function getPosts() {
  const res = await fetch("https://api.example.com/posts", {
    next: { revalidate: 60 }, // Revalidate every 60 seconds
  });
  return res.json();
}

export default async function PostsPage() {
  const posts = await getPosts();

  return (
    <div>
      <h1>Blog Posts</h1>
      <p className="text-sm text-gray-500">
        Refreshes every 60 seconds
      </p>
      <ul>
        {posts.map((post: { id: string; title: string; date: string }) => (
          <li key={post.id}>
            <h2>{post.title}</h2>
            <time>{post.date}</time>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Using segment config

```tsx
// app/products/page.tsx

// Revalidate this entire route every 3600 seconds (1 hour)
export const revalidate = 3600;

export default async function ProductsPage() {
  const res = await fetch("https://api.example.com/products");
  const products = await res.json();

  return (
    <div>
      <h1>Products</h1>
      {products.map((p: { id: string; name: string; price: number }) => (
        <div key={p.id}>
          <h3>{p.name}</h3>
          <p>${p.price}</p>
        </div>
      ))}
    </div>
  );
}
```

> [!note] Revalidation Scope
> - `fetch(..., { next: { revalidate: N } })` — per-fetch revalidation
> - `export const revalidate = N` — entire route segment revalidation
> - The **lowest** revalidate value wins for the route

---

## On-Demand Revalidation

Instead of waiting for the timer, you can trigger revalidation **manually** — perfect for CMS updates, webhooks, or after mutations.

### `revalidatePath()`

Revalidates all data for a specific path:

```tsx
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";

export async function publishPost(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  // Save to database
  await db.post.create({ data: { title, content } });

  // Revalidate the posts page
  revalidatePath("/posts");

  // Revalidate a specific post page
  revalidatePath("/posts/my-new-post");

  // Revalidate all pages under /posts (layout revalidation)
  revalidatePath("/posts", "layout");
}
```

### `revalidateTag()`

Revalidates all `fetch()` calls associated with a specific cache tag:

```tsx
// app/posts/page.tsx
async function getPosts() {
  const res = await fetch("https://api.example.com/posts", {
    next: {
      tags: ["posts"],       // Tag this fetch
      revalidate: 3600,      // Also has time-based revalidation
    },
  });
  return res.json();
}

async function getCategories() {
  const res = await fetch("https://api.example.com/categories", {
    next: { tags: ["categories"] },
  });
  return res.json();
}
```

```tsx
// app/actions.ts
"use server";

import { revalidateTag } from "next/cache";

export async function createPost(formData: FormData) {
  // ... save post to DB

  // Revalidate only fetch calls tagged with "posts"
  revalidateTag("posts");
  // "categories" cache remains untouched!
}

export async function updateCategory(formData: FormData) {
  // ... update category in DB

  revalidateTag("categories");
}
```

### Via API Route (Webhook Handler)

```tsx
// app/api/revalidate/route.ts
import { revalidateTag, revalidatePath } from "next/cache";
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const secret = request.headers.get("x-revalidate-secret");

  // Verify the webhook secret
  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const body = await request.json();

  try {
    if (body.tag) {
      revalidateTag(body.tag);
    }
    if (body.path) {
      revalidatePath(body.path);
    }

    return NextResponse.json({ revalidated: true, now: Date.now() });
  } catch (err) {
    return NextResponse.json({ error: "Revalidation failed" }, { status: 500 });
  }
}
```

---

## ISR with `generateStaticParams`

```tsx
// app/blog/[slug]/page.tsx

export const revalidate = 600; // Revalidate every 10 minutes

export async function generateStaticParams() {
  const posts = await fetch("https://api.example.com/posts").then((r) =>
    r.json()
  );
  return posts.map((post: { slug: string }) => ({ slug: post.slug }));
}

export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await fetch(`https://api.example.com/posts/${slug}`, {
    next: { revalidate: 600, tags: [`post-${slug}`] },
  }).then((r) => r.json());

  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.html }} />
    </article>
  );
}
```

> [!tip] ISR + `generateStaticParams`
> - Pages listed in `generateStaticParams` are built at **build time**
> - Unlisted pages (when `dynamicParams = true`) are built **on first request** and then cached
> - Both types are revalidated according to the `revalidate` value

---

## Comparison: Revalidation Strategies

| Strategy               | Trigger              | Use Case                              |
| ---------------------- | -------------------- | ------------------------------------- |
| Time-based (`revalidate: N`) | Automatic (timer)  | Blog posts, product pages              |
| `revalidatePath()`     | Manual (action/API)  | After content updates via CMS          |
| `revalidateTag()`      | Manual (action/API)  | Targeted cache invalidation            |

---

## Common Patterns

### CMS Integration

```tsx
// When CMS publishes content, call the webhook:
// POST /api/revalidate
// { "tag": "blog-posts" }

// In your pages, use the tag:
const posts = await fetch("https://cms.example.com/api/posts", {
  next: { tags: ["blog-posts"] },
});
```

### E-commerce Product Updates

```tsx
// app/actions/products.ts
"use server";

import { revalidateTag, revalidatePath } from "next/cache";

export async function updateProductPrice(id: string, newPrice: number) {
  await db.product.update({
    where: { id },
    data: { price: newPrice },
  });

  // Revalidate the specific product and the listing page
  revalidateTag(`product-${id}`);
  revalidatePath("/products");
}
```

---

## Key Takeaways

> [!summary]
> - ISR combines **static performance** with **dynamic freshness**
> - **Time-based**: `next: { revalidate: 60 }` or `export const revalidate = 60`
> - **On-demand**: `revalidatePath()` and `revalidateTag()` for instant updates
> - Uses **stale-while-revalidate** — users always get a fast response
> - Use cache **tags** for targeted invalidation without revalidating everything
> - ISR works with `generateStaticParams` for pre-built + on-demand pages
> - Expose a webhook API route for CMS/external service to trigger revalidation
