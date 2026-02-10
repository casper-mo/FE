# Server Components (RSC)

## What Are React Server Components?

React Server Components (RSC) are components that **execute only on the server**. They never ship JavaScript to the browser, never re-render on the client, and have direct access to server-side resources like databases, file systems, and internal APIs.

> [!note]
> In React 19 with the App Router in Next.js, **every component is a Server Component by default** unless you explicitly opt into client rendering with `"use client"`.

---

## Mental Model

Think of RSC as a **rendering pipeline split in two**:

1. **Server layer** — fetches data, accesses secrets, renders to a serializable format.
2. **Client layer** — hydrates interactive parts, manages state, handles user events.

```
┌──────────────────────────────┐
│         Server               │
│  ┌────────────────────────┐  │
│  │  Server Component      │  │
│  │  - fetch data          │  │
│  │  - read DB             │  │
│  │  - zero JS to client   │  │
│  └────────┬───────────────┘  │
│           │ serialized       │
│           ▼ payload          │
│  ┌────────────────────────┐  │
│  │  Client Component      │  │
│  │  - useState, effects   │  │
│  │  - event handlers      │  │
│  │  - browser APIs        │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

---

## Server Component Rules

Server Components **cannot**:
- Use hooks (`useState`, `useEffect`, `useRef`, etc.)
- Access browser APIs (`window`, `document`, `localStorage`)
- Hold client-side state
- Use event handlers (`onClick`, `onChange`)

Server Components **can**:
- Directly query a database
- Read files from the filesystem
- Access environment variables and secrets
- Use `async/await` at the component level
- Import server-only modules

---

## Benefits of RSC

| Benefit | Description |
|---|---|
| **Zero JS shipped** | Server Components send HTML, not JavaScript bundles |
| **Direct data access** | No API layer needed — query DB directly in the component |
| **Smaller bundles** | Heavy libraries (markdown parsers, syntax highlighters) stay on the server |
| **Improved security** | Secrets and tokens never reach the client |
| **Streaming** | RSC payloads can be streamed for faster TTFB |

---

## Server vs Client Component Boundaries

```
           Server Component (default)
           ┌─────────────────────┐
           │  Layout.tsx         │
           │  Page.tsx           │
           │  ArticleContent.tsx │
           └───────┬─────────────┘
                   │ "use client" boundary
           ┌───────▼─────────────┐
           │  LikeButton.tsx     │
           │  CommentForm.tsx    │
           │  SearchBar.tsx      │
           └─────────────────────┘
           Client Components
```

> [!warning]
> Once you mark a component with `"use client"`, **all components it imports** also become client components. The boundary cascades downward, not upward.

---

## The `"use client"` Directive

Mark a file as a Client Component by placing `"use client"` at the very top:

```tsx
"use client";

import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

> [!tip]
> Push the `"use client"` boundary as **deep** as possible. Keep the majority of your tree as Server Components and only make leaves interactive.

---

## Serialization: What Can Cross the Boundary?

When a Server Component renders a Client Component, it passes **props**. Those props must be serializable:

**✅ Serializable (can pass)**:
- Primitives: `string`, `number`, `boolean`, `null`, `undefined`
- Plain objects and arrays (with serializable values)
- `Date` objects
- Server Actions (functions marked with `"use server"`)
- JSX elements (React elements / `ReactNode`)

**❌ Not Serializable (cannot pass)**:
- Functions (except Server Actions)
- Classes / class instances
- DOM nodes
- Symbols
- Streams

```tsx
// ✅ Server Component passing serializable props
import { LikeButton } from "./LikeButton"; // "use client"

export default async function Post({ id }: { id: string }) {
  const post = await db.post.findUnique({ where: { id } });

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      {/* Passing serializable data to a Client Component */}
      <LikeButton postId={post.id} initialLikes={post.likes} />
    </article>
  );
}
```

---

## Async Server Components

Server Components can be `async` — a feature unique to them:

```tsx
// app/users/page.tsx — Server Component (default)
export default async function UsersPage() {
  const users = await fetch("https://api.example.com/users").then((r) =>
    r.json()
  );

  return (
    <ul>
      {users.map((user: { id: string; name: string }) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

> [!note]
> You cannot make a Client Component `async`. If you need async data in a client component, lift the fetch to a Server Component and pass the data down as props, or use `use()` with Suspense.

---

## Direct Database Access

```tsx
// app/dashboard/page.tsx
import { prisma } from "@/lib/prisma";

export default async function Dashboard() {
  // Direct DB query — no API route needed
  const stats = await prisma.order.aggregate({
    _count: true,
    _sum: { total: true },
  });

  return (
    <div>
      <h1>Dashboard</h1>
      <p>Total orders: {stats._count}</p>
      <p>Revenue: ${stats._sum.total}</p>
    </div>
  );
}
```

---

## Composition Pattern: Server + Client

The most powerful pattern is **composing** Server and Client Components:

```tsx
// app/blog/[slug]/page.tsx — Server Component
import { CommentSection } from "./CommentSection"; // "use client"
import { getPost } from "@/lib/posts";

export default async function BlogPost({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug);

  return (
    <article>
      <h1>{post.title}</h1>
      {/* Heavy markdown rendering happens on the server */}
      <div dangerouslySetInnerHTML={{ __html: post.htmlContent }} />

      {/* Interactive section is a Client Component */}
      <CommentSection postId={post.id} />
    </article>
  );
}
```

```tsx
// app/blog/[slug]/CommentSection.tsx
"use client";

import { useState } from "react";

export function CommentSection({ postId }: { postId: string }) {
  const [comment, setComment] = useState("");

  return (
    <div>
      <textarea value={comment} onChange={(e) => setComment(e.target.value)} />
      <button onClick={() => submitComment(postId, comment)}>Post</button>
    </div>
  );
}
```

---

## Islands Architecture Comparison

| Aspect | Islands Architecture | React Server Components |
|---|---|---|
| **Granularity** | Per-widget hydration | Per-component boundary |
| **Framework** | Astro, Fresh | React 19 + Next.js |
| **Communication** | Isolated islands | Shared React tree |
| **Data passing** | Props / global store | Serialized props + context |
| **Streaming** | Limited | Built-in RSC streaming |
| **Composability** | Islands are isolated | Server & Client components compose freely |

> [!tip]
> RSC is like islands architecture **built into React's component model** — you get the benefits of partial hydration without leaving React's composition patterns.

---

## How RSC Fits Into Next.js App Router

In Next.js 13+ (App Router):

1. Files in `app/` are Server Components by default
2. `layout.tsx`, `page.tsx`, `loading.tsx`, `error.tsx` are all server by default
3. Add `"use client"` only when you need interactivity
4. Server Actions (`"use server"`) allow client-to-server function calls
5. Data fetching happens directly in components — no `getServerSideProps`

```
app/
├── layout.tsx          ← Server Component
├── page.tsx            ← Server Component
├── loading.tsx         ← Server Component
├── error.tsx           ← Must be "use client"
└── components/
    ├── Header.tsx      ← Server Component
    ├── SearchBar.tsx   ← "use client" (needs state)
    └── Footer.tsx      ← Server Component
```

---

## Key Takeaways

- RSC runs **only on the server** — zero JavaScript shipped for these components
- Use `"use client"` to opt into client rendering; push this boundary as deep as possible
- Server Components can be `async` and access databases, filesystems, and secrets directly
- Props crossing the server→client boundary must be **serializable**
- RSC is the **default** in Next.js App Router — you're already using it
- Think of your app as a server-rendered tree with small interactive client leaves
