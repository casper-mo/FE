# `"use client"` and `"use server"` Directives

## Overview

Next.js uses two special string directives to define boundaries between server and client code. These directives tell the bundler how to split your application.

> [!info] What Are Directives?
> Directives are **string literals** placed at the **top of a file** (before any imports). They signal to the Next.js compiler where the server/client boundary lies.

---

## `"use client"` Directive

The `"use client"` directive marks the **entry point** into client-side code. Every module imported by a `"use client"` file also becomes part of the client bundle.

### Usage

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

### What it does:
- Marks the file as a **Client Component boundary**
- All imports within this file are bundled for the client
- Enables React hooks, event handlers, browser APIs
- The component is **still server-rendered** (SSR) for the initial HTML, then **hydrated** on the client

> [!warning] Common Misconception
> `"use client"` does NOT mean the component only renders on the client. It still gets **server-side rendered** for the initial page load. It means the component will be **hydrated** and become interactive on the client.

### Rules for `"use client"`:
1. Must be at the **very top** of the file (before imports)
2. Only needs to be defined once at the **boundary** — child imports are automatically client
3. Cannot import server-only modules (like `fs`, `prisma`, etc.)

```tsx
// ✅ Correct placement
"use client";

import { useState } from "react";
import SomeLib from "some-lib";

// ❌ Wrong — directive must be before imports
import { useState } from "react";
"use client"; // Too late! This won't work as expected
```

---

## `"use server"` Directive

The `"use server"` directive marks **Server Actions** — async functions that execute on the server but can be called from the client.

### File-level usage

When placed at the top of a file, **all exports** from that file become Server Actions.

```tsx
// app/actions.ts
"use server";

import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  await db.post.create({
    data: { title, content },
  });

  revalidatePath("/posts");
}

export async function deletePost(id: string) {
  await db.post.delete({ where: { id } });
  revalidatePath("/posts");
}
```

### Inline usage

You can also use `"use server"` inside an `async` function within a Server Component:

```tsx
// app/posts/page.tsx (Server Component)
export default function PostsPage() {
  async function handleDelete(formData: FormData) {
    "use server";
    const id = formData.get("id") as string;
    await db.post.delete({ where: { id } });
    revalidatePath("/posts");
  }

  return (
    <form action={handleDelete}>
      <input type="hidden" name="id" value="123" />
      <button type="submit">Delete</button>
    </form>
  );
}
```

> [!tip] When to use file-level vs inline
> - **File-level**: When you have multiple actions to export and reuse across components
> - **Inline**: When the action is specific to one Server Component and is simple

---

## Where to Place Directives

### `"use client"` placement strategy

```
app/
├── layout.tsx          ← Server Component (no directive)
├── page.tsx            ← Server Component (no directive)
├── components/
│   ├── Header.tsx      ← Server Component
│   ├── SearchBar.tsx   ← "use client" (needs useState)
│   ├── NavLinks.tsx    ← Server Component (just renders links)
│   └── ThemeToggle.tsx ← "use client" (needs onClick + context)
```

> [!tip] Push the boundary down
> Place `"use client"` on the **smallest component** that needs it, not on parent components.

### `"use server"` placement strategy

```
app/
├── actions/
│   ├── auth.ts         ← "use server" (all auth actions)
│   ├── posts.ts        ← "use server" (all post actions)
│   └── users.ts        ← "use server" (all user actions)
├── posts/
│   └── page.tsx        ← Server Component (uses actions)
```

---

## Common Mistakes

### 1. Adding `"use client"` to every component

```tsx
// ❌ Don't do this just because you're unsure
"use client";

export default function StaticCard({ title }: { title: string }) {
  return <div>{title}</div>; // No hooks, no events — keep it server!
}
```

### 2. Using `"use server"` in Client Components (wrong)

```tsx
// ❌ You can't define Server Actions inside Client Components
"use client";

export default function Form() {
  async function handleSubmit() {
    "use server"; // ❌ Error! Can't use "use server" inside "use client"
  }
}
```

Instead, define the action in a separate file:

```tsx
// app/actions.ts
"use server";
export async function handleSubmit(formData: FormData) {
  // Server logic
}

// app/Form.tsx
"use client";
import { handleSubmit } from "./actions";

export default function Form() {
  return <form action={handleSubmit}>...</form>;
}
```

### 3. Forgetting that `"use client"` is a boundary

```tsx
// ClientParent.tsx
"use client";
import ServerChild from "./ServerChild"; 
// ⚠️ ServerChild is now treated as a Client Component!
// It loses its server-only capabilities
```

---

## Barrel File Issues

> [!danger] Barrel File Problem
> Barrel files (`index.ts` that re-export everything) can accidentally pull server-only code into the client bundle.

### The Problem

```tsx
// components/index.ts (barrel file)
export { Header } from "./Header";       // Server Component
export { SearchBar } from "./SearchBar"; // Client Component
export { UserMenu } from "./UserMenu";   // Client Component
```

```tsx
// SomePage.tsx — Client Component
"use client";
import { SearchBar } from "@/components"; // ← Also imports Header into client bundle!
```

Even though you only imported `SearchBar`, the bundler may pull `Header` (and its server dependencies) into the client bundle.

### The Fix

1. **Import directly** instead of through barrel files:

```tsx
"use client";
import { SearchBar } from "@/components/SearchBar"; // ✅ Direct import
```

2. **Separate barrel files** for server and client:

```tsx
// components/client.ts
export { SearchBar } from "./SearchBar";
export { UserMenu } from "./UserMenu";

// components/server.ts
export { Header } from "./Header";
```

3. **Use the `server-only` package** to prevent accidental client imports:

```bash
npm install server-only
```

```tsx
// lib/db.ts
import "server-only"; // Throws error if imported in Client Component

import { PrismaClient } from "@prisma/client";
export const db = new PrismaClient();
```

---

## Summary Table

| Directive       | Purpose                               | Where            | Scope                                 |
| --------------- | ------------------------------------- | ---------------- | ------------------------------------- |
| `"use client"`  | Mark client boundary                  | Top of file      | File + all its imports become client   |
| `"use server"`  | Mark server actions                   | Top of file OR inside async function | Exported functions become server actions |

---

## Key Takeaways

> [!summary]
> - `"use client"` marks the **boundary** where server transitions to client
> - `"use server"` creates **Server Actions** callable from client or forms
> - Place directives at the **top of the file**, before any imports
> - Push `"use client"` **down** the tree to minimize the client bundle
> - Organize Server Actions in dedicated files under `actions/`
> - Watch out for **barrel files** accidentally pulling server code to the client
> - Use the `server-only` package to enforce server-only modules
