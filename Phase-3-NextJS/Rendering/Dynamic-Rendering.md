# Dynamic Rendering (SSR)

## Overview

Dynamic rendering means the page HTML is generated **on every request** at the server. Next.js automatically switches to dynamic rendering when it detects the use of dynamic functions or uncached data.

> [!info] Automatic Detection
> You don't explicitly "opt in" to SSR in most cases. Next.js detects dynamic behavior and switches from static to dynamic rendering automatically.

---

## Dynamic Functions

These functions cause Next.js to render the route dynamically at request time:

### `cookies()`

```tsx
import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();
  const theme = cookieStore.get("theme")?.value || "light";

  return (
    <div data-theme={theme}>
      <h1>Dashboard</h1>
      <p>Current theme: {theme}</p>
    </div>
  );
}
```

### `headers()`

```tsx
import { headers } from "next/headers";

export default async function Page() {
  const headersList = await headers();
  const userAgent = headersList.get("user-agent") || "Unknown";
  const acceptLanguage = headersList.get("accept-language") || "en";

  return (
    <div>
      <p>User Agent: {userAgent}</p>
      <p>Language: {acceptLanguage}</p>
    </div>
  );
}
```

### `searchParams`

Accessing `searchParams` in a page component triggers dynamic rendering:

```tsx
export default async function SearchPage({
  searchParams,
}: {
  searchParams: Promise<{ q?: string; page?: string }>;
}) {
  const { q, page } = await searchParams;
  const query = q || "";
  const currentPage = Number(page) || 1;

  const results = await fetch(
    `https://api.example.com/search?q=${query}&page=${currentPage}`,
    { cache: "no-store" }
  );
  const data = await results.json();

  return (
    <div>
      <h1>Search Results for "{query}"</h1>
      <p>Page: {currentPage}</p>
      <ul>
        {data.items.map((item: { id: string; title: string }) => (
          <li key={item.id}>{item.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

> [!warning] searchParams Makes the Entire Route Dynamic
> Even reading `searchParams` in a single component will make the entire route dynamically rendered at request time.

---

## Uncached Data Fetching

Using `cache: 'no-store'` on any `fetch()` call in a route forces dynamic rendering:

```tsx
async function getLatestPosts() {
  const res = await fetch("https://api.example.com/posts", {
    cache: "no-store", // Always fetch fresh data
  });
  return res.json();
}

export default async function PostsPage() {
  const posts = await getLatestPosts();

  return (
    <div>
      <h1>Latest Posts</h1>
      {posts.map((post: { id: string; title: string }) => (
        <p key={post.id}>{post.title}</p>
      ))}
    </div>
  );
}
```

---

## Segment Config Options

You can explicitly control rendering behavior using segment-level config exports.

### `export const dynamic`

```tsx
// Force dynamic rendering regardless of other factors
export const dynamic = "force-dynamic";

// Force static rendering — errors if dynamic functions are used
// export const dynamic = "force-static";

// Default — auto-detect
// export const dynamic = "auto";

// Error if accidentally dynamic
// export const dynamic = "error";

export default function Page() {
  return <div>This page is always dynamically rendered</div>;
}
```

| Value             | Behavior                                           |
| ----------------- | -------------------------------------------------- |
| `"auto"` (default)| Next.js decides based on usage                     |
| `"force-dynamic"` | Always render at request time (like `getServerSideProps`) |
| `"force-static"`  | Force static rendering; errors on dynamic functions |
| `"error"`         | Force static; throw error if dynamic detected       |

### `export const revalidate`

```tsx
// Revalidate every 60 seconds (ISR behavior)
export const revalidate = 60;

// Never cache — always dynamic
// export const revalidate = 0;

// Cache indefinitely (default for static)
// export const revalidate = false;

export default async function Page() {
  const data = await fetch("https://api.example.com/data");
  return <div>{JSON.stringify(data)}</div>;
}
```

### `export const fetchCache`

```tsx
// Force no caching for all fetch calls in this segment
export const fetchCache = "force-no-store";

// Other options:
// export const fetchCache = "auto";
// export const fetchCache = "default-cache";
// export const fetchCache = "only-cache";
// export const fetchCache = "force-cache";
// export const fetchCache = "default-no-store";
// export const fetchCache = "only-no-store";
```

### `export const runtime`

```tsx
// Use Edge Runtime (lighter, faster cold starts)
export const runtime = "edge";

// Default Node.js runtime
// export const runtime = "nodejs";

export default function Page() {
  return <div>Running on the Edge</div>;
}
```

---

## When Next.js Switches to Dynamic Rendering

```mermaid
graph TD
    A[Route Render] --> B{Uses dynamic functions?}
    B -->|cookies/headers/searchParams| D[Dynamic Rendering]
    B -->|No| C{All fetch cached?}
    C -->|No - uses no-store| D
    C -->|Yes| E{Segment config?}
    E -->|force-dynamic| D
    E -->|auto/force-static| F[Static Rendering]
```

> [!note] Priority Order
> 1. `export const dynamic = 'force-dynamic'` → Always dynamic
> 2. Dynamic function usage → Dynamic
> 3. Uncached `fetch()` → Dynamic
> 4. Everything cached → Static

---

## Practical Example: User-Specific Page

```tsx
// app/profile/page.tsx
import { cookies } from "next/headers";
import { redirect } from "next/navigation";

interface User {
  id: string;
  name: string;
  email: string;
  role: string;
}

async function getUser(token: string): Promise<User> {
  const res = await fetch("https://api.example.com/me", {
    headers: { Authorization: `Bearer ${token}` },
    cache: "no-store",
  });

  if (!res.ok) throw new Error("Failed to fetch user");
  return res.json();
}

export default async function ProfilePage() {
  const cookieStore = await cookies();
  const token = cookieStore.get("session")?.value;

  if (!token) {
    redirect("/login");
  }

  const user = await getUser(token);

  return (
    <div>
      <h1>{user.name}'s Profile</h1>
      <p>Email: {user.email}</p>
      <p>Role: {user.role}</p>
    </div>
  );
}
```

---

## Dynamic Rendering vs Static: When to Choose

| Use Case                        | Rendering       |
| ------------------------------- | --------------- |
| Marketing pages                 | Static          |
| Blog posts                      | Static + ISR    |
| User dashboard                  | Dynamic         |
| Search results page             | Dynamic         |
| Shopping cart                    | Dynamic         |
| Profile page                    | Dynamic         |
| Product listing (public)        | Static + ISR    |
| Real-time data (stocks, chats)  | Dynamic + CSR   |

---

## Key Takeaways

> [!summary]
> - Dynamic rendering generates HTML at **every request**
> - Triggered by `cookies()`, `headers()`, `searchParams`, or `cache: 'no-store'`
> - Use `export const dynamic = 'force-dynamic'` to explicitly force SSR
> - Next.js **automatically detects** when to switch to dynamic rendering
> - Segment config options (`dynamic`, `revalidate`, `fetchCache`, `runtime`) give you fine-grained control
> - Dynamic rendering is necessary for **personalized** or **real-time** content
> - Prefer static rendering when possible and fall back to dynamic only when needed
