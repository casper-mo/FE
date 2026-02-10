# Error Handling in Data Fetching

## Overview

Next.js provides a layered error handling system using **error boundaries**, **utility functions**, and **structured patterns**. Proper error handling ensures your app degrades gracefully instead of showing blank screens.

> [!info] Error Handling Layers
> Next.js handles errors at multiple levels:
> 1. **Component level**: `try/catch` in Server Components
> 2. **Route level**: `error.tsx` boundary
> 3. **Not Found**: `notFound()` + `not-found.tsx`
> 4. **Global**: `global-error.tsx` (catches root layout errors)

---

## `error.tsx` Boundary

The `error.tsx` file creates an error boundary for a route segment. It catches errors thrown by `page.tsx`, child layouts, and their children.

```
app/
├── posts/
│   ├── error.tsx      ← Catches errors from page.tsx and children
│   ├── page.tsx
│   └── [slug]/
│       ├── error.tsx  ← Catches errors from this specific page
│       └── page.tsx
```

```tsx
// app/posts/error.tsx
"use client"; // Error boundaries MUST be Client Components

import { useEffect } from "react";

export default function ErrorBoundary({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Log to error reporting service
    console.error("Posts error:", error);
  }, [error]);

  return (
    <div className="rounded-lg border border-red-200 bg-red-50 p-6">
      <h2 className="text-lg font-semibold text-red-800">
        Something went wrong!
      </h2>
      <p className="mt-2 text-red-600">
        {error.message || "Failed to load posts"}
      </p>
      <button
        onClick={() => reset()}
        className="mt-4 rounded bg-red-600 px-4 py-2 text-white hover:bg-red-700"
      >
        Try again
      </button>
    </div>
  );
}
```

> [!warning] `error.tsx` Must Be a Client Component
> Error boundaries use React's `ErrorBoundary` API, which requires client-side functionality (hooks, event handlers). Always add `"use client"` at the top.

### How `error.tsx` Works Internally

```tsx
// Next.js wraps your route like this:
<Layout>
  <ErrorBoundary fallback={<Error />}>
    <Page />
  </ErrorBoundary>
</Layout>
```

> [!note] Layout Errors
> `error.tsx` does NOT catch errors in the **same-level** `layout.tsx`. To catch layout errors, place `error.tsx` in the **parent** segment.

---

## `try/catch` in Server Components

For finer-grained control, handle errors directly in your async Server Components:

```tsx
// app/posts/page.tsx
import { notFound } from "next/navigation";

interface Post {
  id: string;
  title: string;
  content: string;
}

async function getPosts(): Promise<Post[]> {
  const res = await fetch("https://api.example.com/posts", {
    next: { revalidate: 60 },
  });

  if (!res.ok) {
    throw new Error(`Failed to fetch posts: ${res.status}`);
  }

  return res.json();
}

export default async function PostsPage() {
  let posts: Post[];

  try {
    posts = await getPosts();
  } catch (error) {
    // Option 1: Show inline error UI
    return (
      <div className="rounded border border-red-200 bg-red-50 p-4">
        <h1>Posts</h1>
        <p className="text-red-600">
          Unable to load posts. Please try again later.
        </p>
      </div>
    );
    // Option 2: Let error.tsx handle it
    // throw error;
  }

  if (posts.length === 0) {
    return (
      <div>
        <h1>Posts</h1>
        <p>No posts found.</p>
      </div>
    );
  }

  return (
    <div>
      <h1>Posts</h1>
      <ul>
        {posts.map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Handling Errors in Parallel Fetches

```tsx
export default async function DashboardPage() {
  const results = await Promise.allSettled([
    getUser(),
    getStats(),
    getNotifications(),
  ]);

  const user =
    results[0].status === "fulfilled" ? results[0].value : null;
  const stats =
    results[1].status === "fulfilled" ? results[1].value : null;
  const notifications =
    results[2].status === "fulfilled" ? results[2].value : [];

  return (
    <div>
      {user ? (
        <h1>Welcome, {user.name}</h1>
      ) : (
        <div className="text-red-500">Failed to load user info</div>
      )}

      {stats ? (
        <StatsCard data={stats} />
      ) : (
        <div className="text-red-500">Stats unavailable</div>
      )}

      <NotificationList items={notifications} />
    </div>
  );
}
```

---

## `notFound()` Function

Trigger a 404 response programmatically:

```tsx
// app/posts/[slug]/page.tsx
import { notFound } from "next/navigation";
import { db } from "@/lib/db";

export default async function PostPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await db.post.findUnique({ where: { slug } });

  if (!post) {
    notFound(); // Renders the nearest not-found.tsx
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

### `not-found.tsx`

```tsx
// app/posts/not-found.tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div className="flex flex-col items-center justify-center py-20">
      <h2 className="text-2xl font-bold">Post Not Found</h2>
      <p className="mt-2 text-gray-600">
        The post you're looking for doesn't exist or has been removed.
      </p>
      <Link
        href="/posts"
        className="mt-4 rounded bg-blue-600 px-4 py-2 text-white"
      >
        Browse all posts
      </Link>
    </div>
  );
}
```

### Root-level `not-found.tsx`

```tsx
// app/not-found.tsx — Catches all unmatched routes
import Link from "next/link";

export default function GlobalNotFound() {
  return (
    <div className="flex min-h-screen flex-col items-center justify-center">
      <h1 className="text-6xl font-bold text-gray-300">404</h1>
      <h2 className="mt-4 text-xl">Page not found</h2>
      <Link href="/" className="mt-6 text-blue-600 underline">
        Go home
      </Link>
    </div>
  );
}
```

---

## Global Error Handling with `global-error.tsx`

`global-error.tsx` catches errors in the **root layout**. It replaces the entire page (including `<html>` and `<body>`) when triggered.

```tsx
// app/global-error.tsx
"use client";

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    // Must include <html> and <body> since root layout is replaced
    <html>
      <body>
        <div className="flex min-h-screen flex-col items-center justify-center">
          <h1 className="text-2xl font-bold text-red-600">
            Something went wrong!
          </h1>
          <p className="mt-2 text-gray-600">{error.message}</p>
          <button
            onClick={() => reset()}
            className="mt-4 rounded bg-blue-600 px-6 py-2 text-white"
          >
            Try again
          </button>
        </div>
      </body>
    </html>
  );
}
```

> [!note] `global-error.tsx` vs `error.tsx`
> - `error.tsx` catches errors within a layout (not the layout itself)
> - `global-error.tsx` catches errors in the **root layout** (`app/layout.tsx`)
> - `global-error.tsx` must render its own `<html>` and `<body>` tags

---

## Error Recovery with `reset()`

The `reset()` function passed to error boundaries attempts to **re-render** the failed segment. This works for transient errors (network issues, timeouts).

```tsx
"use client";

import { useEffect, useState } from "react";

export default function ErrorBoundary({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  const [retryCount, setRetryCount] = useState(0);

  useEffect(() => {
    // Report error to monitoring
    reportError(error, { retryCount });
  }, [error, retryCount]);

  function handleRetry() {
    setRetryCount((c) => c + 1);
    reset();
  }

  return (
    <div className="rounded-lg border border-red-200 bg-red-50 p-6 text-center">
      <h2 className="text-lg font-semibold text-red-800">Error</h2>
      <p className="mt-2 text-red-600">{error.message}</p>
      {retryCount < 3 ? (
        <button
          onClick={handleRetry}
          className="mt-4 rounded bg-red-600 px-4 py-2 text-white"
        >
          Retry ({3 - retryCount} attempts left)
        </button>
      ) : (
        <p className="mt-4 text-gray-500">
          Please refresh the page or contact support.
        </p>
      )}
    </div>
  );
}
```

---

## Error Handling in Server Actions

```tsx
// app/actions.ts
"use server";

interface ActionResult {
  success: boolean;
  error?: string;
}

export async function createPost(
  prevState: ActionResult,
  formData: FormData
): Promise<ActionResult> {
  const title = formData.get("title") as string;

  // Validation
  if (!title || title.length < 3) {
    return { success: false, error: "Title must be at least 3 characters" };
  }

  try {
    await db.post.create({
      data: { title, content: formData.get("content") as string },
    });
    revalidatePath("/posts");
    return { success: true };
  } catch (error) {
    return { success: false, error: "Database error. Please try again." };
  }
}
```

```tsx
// app/posts/new/CreatePostForm.tsx
"use client";

import { useActionState } from "react";
import { createPost } from "../actions";

export default function CreatePostForm() {
  const [state, action, isPending] = useActionState(createPost, {
    success: false,
    error: "",
  });

  return (
    <form action={action}>
      {state.error && (
        <div className="mb-4 rounded bg-red-100 p-3 text-red-700">
          {state.error}
        </div>
      )}

      <input type="text" name="title" placeholder="Title" required />
      <textarea name="content" placeholder="Content" required />

      <button type="submit" disabled={isPending}>
        {isPending ? "Saving..." : "Create Post"}
      </button>
    </form>
  );
}
```

---

## Error Handling Flow Summary

```
Error thrown in component
  │
  ├─ Caught by try/catch? → Handle inline
  │
  ├─ notFound() called? → Render not-found.tsx
  │
  ├─ Caught by nearest error.tsx? → Render error boundary
  │
  └─ Error in root layout? → Render global-error.tsx
```

---

## Key Takeaways

> [!summary]
> - `error.tsx` creates **route-level error boundaries** — must be `"use client"`
> - `try/catch` in Server Components for **inline error handling**
> - `notFound()` triggers `not-found.tsx` for 404 responses
> - `global-error.tsx` catches **root layout** errors (must include `<html>` and `<body>`)
> - `reset()` re-renders the errored segment — useful for transient/network errors
> - `error.tsx` does NOT catch errors in the **same-level layout** — use a parent error boundary
> - Server Actions should **return error objects**, not throw — use `useActionState` to consume them
> - Use `Promise.allSettled()` for graceful degradation in parallel fetches
