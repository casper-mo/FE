# Request Memoization

**Request Memoization** is React's built-in mechanism that **deduplicates identical `fetch()` calls** during a single server render pass. If you call the same `fetch()` in multiple Server Components (e.g., layout and page), only **one actual network request** is made.

---

## How It Works

During a single render on the server, React tracks all `fetch()` calls by their URL and options. If the same fetch is called multiple times:

1. **First call** — Makes the actual network request and caches the result
2. **Subsequent calls** — Returns the memoized result (no network request)

```
Layout:  fetch("https://api.example.com/user")  → Network Request ✓
Page:    fetch("https://api.example.com/user")  → Memoized (no request)
Sidebar: fetch("https://api.example.com/user")  → Memoized (no request)
```

> [!note]
> Request Memoization is a **React feature**, not a Next.js feature. It's built into React's server rendering pipeline and applies automatically to all `fetch()` calls.

---

## The Problem It Solves

In the App Router, you can't pass data from a layout to its children via props. So the natural pattern is to fetch the same data wherever you need it:

```tsx
// app/layout.tsx
export default async function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const user = await fetchUser(); // Fetch #1

  return (
    <html>
      <body>
        <nav>Welcome, {user.name}</nav>
        {children}
      </body>
    </html>
  );
}

// app/page.tsx
export default async function HomePage() {
  const user = await fetchUser(); // Fetch #2 — same request, MEMOIZED

  return (
    <div>
      <h1>Dashboard for {user.name}</h1>
      <p>Email: {user.email}</p>
    </div>
  );
}

// Shared fetch function
async function fetchUser() {
  const res = await fetch("https://api.example.com/me");
  return res.json();
}
```

> [!tip]
> Without memoization, this pattern would result in 2 identical network requests. With memoization, only **1 request** is made. Feel free to fetch data wherever you need it — React handles the deduplication.

---

## Scope and Lifetime

| Property | Value |
|----------|-------|
| Scope | Single server render pass |
| Lifetime | From render start to render complete |
| Persistence | None — cleared after each request |
| Where | Server Components only |

```
Request 1: GET /dashboard
  → Render starts → Memoize fetches → Render ends → Cache cleared

Request 2: GET /dashboard
  → Render starts (fresh memoization) → ...
```

> [!warning]
> Request Memoization does **not** persist across requests. Each new incoming request starts with a fresh memo cache. This is fundamentally different from the Data Cache, which persists across requests.

---

## When It Applies

Memoization kicks in when **all of these match**:

- Same **URL**
- Same **HTTP method** (GET by default)
- Same **options** (headers, body, etc.)

```tsx
// ✅ These ARE memoized together (identical)
fetch("https://api.example.com/posts");
fetch("https://api.example.com/posts");

// ❌ These are NOT memoized together (different URLs)
fetch("https://api.example.com/posts");
fetch("https://api.example.com/posts?page=2");

// ❌ These are NOT memoized together (different options)
fetch("https://api.example.com/posts", { cache: "no-store" });
fetch("https://api.example.com/posts", { cache: "force-cache" });
```

---

## POST Requests

`POST`, `PUT`, `DELETE`, and other non-GET methods are **NOT memoized**:

```tsx
// ❌ POST requests are not memoized
fetch("https://api.example.com/posts", {
  method: "POST",
  body: JSON.stringify({ title: "New Post" }),
});
```

> [!note]
> Only `GET` requests are memoized. This makes sense because non-GET requests typically have side effects and should not be deduplicated.

---

## Using with Custom Functions

If you're not using `fetch()` (e.g., direct database queries), you can use React's `cache()` function to get the same memoization behavior:

```tsx
import { cache } from "react";
import { db } from "@/lib/db";

// Wrap your data-fetching function with React's cache()
export const getUser = cache(async (userId: string) => {
  const user = await db.users.findUnique({ where: { id: userId } });
  return user;
});
```

Now you can call `getUser` in multiple components, and it'll only query the DB once per render:

```tsx
// app/layout.tsx
import { getUser } from "@/lib/data";

export default async function Layout({
  children,
}: {
  children: React.ReactNode;
}) {
  const user = await getUser("user-1"); // DB query #1

  return (
    <div>
      <header>{user.name}</header>
      {children}
    </div>
  );
}

// app/page.tsx
import { getUser } from "@/lib/data";

export default async function Page() {
  const user = await getUser("user-1"); // Memoized — no extra DB query

  return <p>Email: {user.email}</p>;
}
```

> [!tip]
> The `cache()` function from React is the key to memoizing non-fetch data sources. It uses the function arguments as the cache key, so different arguments produce different cache entries.

---

## Comparison Table

| Feature | Request Memoization | Data Cache |
|---------|-------------------|-----------|
| Provider | React | Next.js |
| Scope | Single render | Across requests |
| Duration | Render lifetime | Until revalidated |
| Works with | `fetch()`, `cache()` | `fetch()`, `unstable_cache()` |
| Deduplication | Yes | No (different purpose) |
| Invalidation | Automatic (render ends) | `revalidateTag`, `revalidatePath` |

---

## How They Work Together

Both memoization and the Data Cache apply to `fetch()` calls, but at different layers:

```
fetch("https://api.example.com/posts")
  1. Request Memoization — Is this a duplicate within the current render?
     → YES: Return memoized result
     → NO: Continue to step 2
  2. Data Cache — Is there a cached response from a previous request?
     → HIT: Return cached + store in memo
     → MISS: Fetch from origin → Store in Data Cache + Memo → Return
```

```tsx
// Component A and Component B in the same render
// Component A
const posts = await fetch("https://api.example.com/posts");
// → Memo MISS → Data Cache MISS → Network request → Store in both caches

// Component B (same render)
const posts = await fetch("https://api.example.com/posts");
// → Memo HIT → Return immediately (Data Cache not even checked)
```

---

## Practical Pattern: Shared Data Module

Create a single file for shared data-fetching functions:

```tsx
// lib/queries.ts
import { cache } from "react";

export const getCurrentUser = cache(async () => {
  const res = await fetch("https://api.example.com/me", {
    headers: { Authorization: `Bearer ${getToken()}` },
  });
  return res.json();
});

export const getProducts = cache(async (category?: string) => {
  const url = category
    ? `https://api.example.com/products?category=${category}`
    : "https://api.example.com/products";

  const res = await fetch(url);
  return res.json();
});
```

> [!tip]
> Keep your data-fetching functions in a shared module (`lib/queries.ts`). Wrap them with `cache()` for non-fetch sources. Call them freely in any Server Component — React deduplicates automatically.

---

## Key Takeaways

- Request Memoization is a **React** feature that deduplicates identical `fetch()` calls during a single render
- It only applies to `GET` requests and only on the **server** during rendering
- It lasts for the **duration of one render** — not across requests
- Use React's `cache()` to get the same behavior for non-fetch operations (DB queries, etc.)
- This enables the pattern of fetching data where you need it instead of prop-drilling from layouts
- Memoization and the Data Cache work together — memoization is checked first, then the Data Cache
- Different URLs or different fetch options result in separate memoization entries
