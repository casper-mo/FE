# Revalidation — `revalidatePath` and `revalidateTag`

Revalidation is the process of **purging cached data** and re-fetching the latest content. Next.js provides two primary functions for on-demand revalidation: `revalidatePath()` and `revalidateTag()`. These allow you to surgically invalidate specific cached data without redeploying your app.

---

## `revalidatePath`

Purges the cached data for a **specific URL path**. This invalidates both the **Data Cache** and the **Full Route Cache** for that path.

```tsx
import { revalidatePath } from "next/cache";

// Revalidate a specific page
revalidatePath("/blog");

// Revalidate a dynamic route
revalidatePath("/blog/my-post");

// Revalidate all paths under a layout
revalidatePath("/blog", "layout");

// Revalidate everything
revalidatePath("/", "layout");
```

### Syntax

```tsx
revalidatePath(path: string, type?: "page" | "layout"): void;
```

| Parameter | Description |
|-----------|-------------|
| `path` | The URL path to revalidate |
| `type` | `"page"` (default) — only the specific page. `"layout"` — the page and all child segments below that layout |

> [!warning]
> `revalidatePath` invalidates **all dynamic segments** under the given path when type is `"layout"`. For example, `revalidatePath("/blog", "layout")` will invalidate `/blog`, `/blog/post-1`, `/blog/post-2`, etc.

---

## `revalidateTag`

Purges cached data associated with a specific **cache tag**. This is more precise than path-based revalidation because you can tag individual fetch requests.

```tsx
import { revalidateTag } from "next/cache";

// Invalidate all fetches tagged with "posts"
revalidateTag("posts");

// Invalidate a specific entity
revalidateTag("post-123");
```

### Tagging Fetch Requests

```tsx
// Tag a fetch request
const res = await fetch("https://api.example.com/posts", {
  next: { tags: ["posts"] },
});

// Tag with multiple tags
const res2 = await fetch("https://api.example.com/posts/123", {
  next: { tags: ["posts", "post-123"] },
});
```

> [!tip]
> Tags let you create logical groupings. Tag all product fetches with `"products"`, and when any product changes, call `revalidateTag("products")` to invalidate them all at once.

---

## Using in Server Actions

The most common place to call revalidation functions is inside **Server Actions** — after a mutation:

### Example: Blog Post CRUD

```tsx
// app/actions/posts.ts
"use server";

import { revalidatePath, revalidateTag } from "next/cache";
import { redirect } from "next/navigation";
import { db } from "@/lib/db";

export async function createPost(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  await db.posts.create({ data: { title, content } });

  // Option 1: Revalidate by path
  revalidatePath("/blog");

  // Option 2: Revalidate by tag (more granular)
  revalidateTag("posts");

  redirect("/blog");
}

export async function updatePost(id: string, formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  await db.posts.update({
    where: { id },
    data: { title, content },
  });

  // Revalidate the list page and the specific post
  revalidateTag("posts");
  revalidateTag(`post-${id}`);

  redirect(`/blog/${id}`);
}

export async function deletePost(id: string) {
  await db.posts.delete({ where: { id } });

  revalidateTag("posts");
  revalidatePath("/blog");

  redirect("/blog");
}
```

### The Form Component

```tsx
// app/blog/new/page.tsx
import { createPost } from "@/app/actions/posts";

export default function NewPostPage() {
  return (
    <form action={createPost}>
      <input name="title" placeholder="Post title" required />
      <textarea name="content" placeholder="Write your post..." required />
      <button type="submit">Publish</button>
    </form>
  );
}
```

---

## Using in Route Handlers

You can also call revalidation from Route Handlers (API routes):

```tsx
// app/api/revalidate/route.ts
import { NextRequest, NextResponse } from "next/server";
import { revalidatePath, revalidateTag } from "next/cache";

export async function POST(request: NextRequest) {
  const body = await request.json();
  const { type, path, tag } = body;

  if (type === "path" && path) {
    revalidatePath(path);
    return NextResponse.json({ revalidated: true, path });
  }

  if (type === "tag" && tag) {
    revalidateTag(tag);
    return NextResponse.json({ revalidated: true, tag });
  }

  return NextResponse.json({ error: "Invalid request" }, { status: 400 });
}
```

---

## `revalidatePath` vs `revalidateTag`

| Feature | `revalidatePath` | `revalidateTag` |
|---------|-----------------|----------------|
| Granularity | Page / layout level | Per-fetch level |
| Scope | All data for a URL path | Only tagged fetches |
| Use case | "Refresh this page" | "Refresh this specific data" |
| Precision | Broad | Surgical |
| Setup | No extra config needed | Requires `tags` on fetch |

> [!tip]
> **Prefer `revalidateTag`** when possible — it's more precise and doesn't blow away unrelated cached data. Use `revalidatePath` when you want to ensure an entire page is refreshed regardless of which data changed.

---

## Combining Both

You can use both together for maximum control:

```tsx
"use server";

import { revalidatePath, revalidateTag } from "next/cache";

export async function updateProduct(id: string, data: FormData) {
  await db.products.update(id, data);

  // Invalidate the specific product's data
  revalidateTag(`product-${id}`);

  // Also invalidate the products listing page
  revalidatePath("/products");

  // And the specific product page
  revalidatePath(`/products/${id}`);
}
```

---

## Tagging Strategy

A well-designed tagging strategy makes cache invalidation clean and predictable:

```tsx
// lib/fetchers.ts

// Collection-level tags
export async function getProducts() {
  return fetch("https://api.example.com/products", {
    next: { tags: ["products"] },
  }).then((r) => r.json());
}

// Entity-level tags
export async function getProduct(id: string) {
  return fetch(`https://api.example.com/products/${id}`, {
    next: { tags: ["products", `product-${id}`] },
  }).then((r) => r.json());
}

// Cross-entity tags
export async function getProductsByCategory(category: string) {
  return fetch(`https://api.example.com/products?cat=${category}`, {
    next: { tags: ["products", `category-${category}`] },
  }).then((r) => r.json());
}
```

Then invalidation becomes intuitive:

```tsx
// Single product updated → invalidate its specific tag
revalidateTag(`product-${id}`);

// New product added → invalidate the collection
revalidateTag("products");

// Category reorganized → invalidate the category
revalidateTag(`category-${category}`);
```

> [!note]
> Tags are strings — you can use any naming convention. A common pattern is `entity-type` for collections and `entity-type-id` for specific entities.

---

## Important Caveats

> [!warning]
> - `revalidatePath` and `revalidateTag` can only be called in **Server Actions** or **Route Handlers**
> - They throw an error if called in Client Components or during rendering
> - Revalidation is **not instantaneous** — it marks data as stale, and the next request triggers a re-fetch
> - On Vercel, revalidation propagates across all regions (may take a few seconds)

---

## Key Takeaways

- `revalidatePath(path)` invalidates all cached data for a URL path
- `revalidateTag(tag)` invalidates only fetch requests with that specific tag
- Both purge the **Data Cache**, **Full Route Cache**, and trigger **Router Cache** updates
- Use them inside Server Actions after mutations or in API Route Handlers
- Prefer `revalidateTag` for precision; use `revalidatePath` for broad page-level invalidation
- Design a consistent tagging strategy: collection tags + entity-specific tags
- Revalidation marks data as stale — the next request generates fresh content
