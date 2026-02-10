# Server Components vs Client Components

## Overview

Next.js App Router uses **React Server Components (RSC)** by default. Understanding the boundary between Server and Client Components is fundamental to building performant Next.js applications.

> [!info] Key Principle
> Every component in the App Router is a **Server Component by default**. You must explicitly opt into Client Components with `"use client"`.

---

## Decision Guide: When to Use Each

| Feature / Need                        | Server Component | Client Component |
| ------------------------------------- | :--------------: | :--------------: |
| Fetch data (DB, API, filesystem)      |       ✅          |       ❌          |
| Access backend resources directly     |       ✅          |       ❌          |
| Keep sensitive info on server         |       ✅          |       ❌          |
| Reduce client-side JS bundle          |       ✅          |       ❌          |
| Use hooks (`useState`, `useEffect`)   |       ❌          |       ✅          |
| Event listeners (`onClick`, `onChange`)|       ❌          |       ✅          |
| Browser APIs (`window`, `localStorage`)|      ❌          |       ✅          |
| Use Context providers                 |       ❌          |       ✅          |
| Class components / lifecycle methods  |       ❌          |       ✅          |

> [!tip] Rule of Thumb
> Start with Server Components. Only add `"use client"` when you need **interactivity** or **browser APIs**.

---

## What You Can Do in Each

### Server Components CAN:
- `async/await` at the component level
- Query databases directly (Prisma, Drizzle, raw SQL)
- Read files from the filesystem
- Access environment variables (server-only secrets)
- Import server-only modules

### Server Components CANNOT:
- Use React hooks (`useState`, `useEffect`, `useReducer`, etc.)
- Attach event handlers (`onClick`, `onSubmit`, etc.)
- Access browser APIs (`window`, `document`, `localStorage`)
- Use React Context (as a consumer with `useContext`)

### Client Components CAN:
- Use all React hooks
- Handle user interactions
- Access browser APIs
- Use third-party libraries that depend on `window`

### Client Components CANNOT:
- Use `async/await` directly in the component body
- Import server-only modules
- Access the filesystem or DB directly

---

## Composition Patterns

### Pattern 1: Server Wrapping Client

This is the **most common and recommended** pattern. Server Components fetch data and pass it down as props.

```tsx
// app/dashboard/page.tsx (Server Component)
import { getUser } from "@/lib/db";
import UserProfile from "./UserProfile";

export default async function DashboardPage() {
  const user = await getUser();

  // Pass serializable data to Client Component
  return (
    <div>
      <h1>Dashboard</h1>
      <UserProfile user={user} />
    </div>
  );
}
```

```tsx
// app/dashboard/UserProfile.tsx (Client Component)
"use client";

import { useState } from "react";

interface User {
  name: string;
  email: string;
}

export default function UserProfile({ user }: { user: User }) {
  const [editing, setEditing] = useState(false);

  return (
    <div>
      <p>{user.name}</p>
      <button onClick={() => setEditing(!editing)}>
        {editing ? "Cancel" : "Edit"}
      </button>
    </div>
  );
}
```

### Pattern 2: Client Wrapping Server (Children Pattern)

You can pass Server Components as `children` to Client Components. The Server Component renders on the server first, then the result is slotted into the Client Component.

```tsx
// app/layout.tsx (Server Component)
import Sidebar from "./Sidebar"; // Client Component
import NavLinks from "./NavLinks"; // Server Component

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <div>
      <Sidebar>
        {/* NavLinks is a Server Component passed as children */}
        <NavLinks />
      </Sidebar>
      <main>{children}</main>
    </div>
  );
}
```

```tsx
// app/Sidebar.tsx (Client Component)
"use client";

import { useState } from "react";

export default function Sidebar({ children }: { children: React.ReactNode }) {
  const [isOpen, setIsOpen] = useState(true);

  return (
    <aside className={isOpen ? "w-64" : "w-0"}>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
      {isOpen && children}
    </aside>
  );
}
```

> [!warning] Important
> You **cannot** import a Server Component directly inside a Client Component. You must pass it as `children` or another React prop.

---

## Serialization Boundary

When data crosses from Server to Client Components, it must be **serializable**. This means:

### ✅ Allowed across the boundary:
- Strings, numbers, booleans, `null`, `undefined`
- Arrays and plain objects (with serializable values)
- `Date` (serialized as string)
- `Map`, `Set` (with serializable entries)
- Server Actions (functions marked with `"use server"`)

### ❌ NOT allowed:
- Functions (regular JS functions)
- Class instances
- Symbols
- Circular references
- Streams, Promises (except with `use()` hook)

```tsx
// ❌ This will error — passing a function to a Client Component
async function Page() {
  const formatDate = (d: Date) => d.toLocaleDateString();
  return <ClientComp formatter={formatDate} />; // Error!
}

// ✅ Pass data, not functions
async function Page() {
  const date = new Date().toLocaleDateString();
  return <ClientComp formattedDate={date} />;
}
```

---

## Performance Implications

| Aspect              | Server Components                         | Client Components                       |
| ------------------- | ----------------------------------------- | --------------------------------------- |
| **JS Bundle**       | Zero JS sent to client                    | Adds to client bundle                   |
| **Rendering**       | Rendered on server, HTML streamed         | Hydrated on client                      |
| **Data fetching**   | Direct DB/API access, no waterfalls       | Requires API calls from client          |
| **TTFB**            | Faster (less JS to parse)                 | Slower (more JS to download & hydrate)  |
| **Interactivity**   | None (static HTML)                        | Full interactivity after hydration      |
| **SEO**             | Excellent (content in initial HTML)       | Content available after hydration       |

> [!tip] Performance Best Practice
> Keep your **component tree as Server Components** as much as possible. Push `"use client"` boundaries **down** to the leaf components that truly need interactivity.

---

## Common Mistakes

### 1. Making entire pages Client Components

```tsx
// ❌ Don't do this — makes everything client-side
"use client";

export default async function Page() { ... }
```

### 2. Importing server-only code in Client Components

```tsx
// ❌ This will fail at build time
"use client";
import { db } from "@/lib/prisma"; // Server-only!
```

### 3. Not leveraging the children pattern

```tsx
// ❌ Importing Server Component in Client Component
"use client";
import ServerComp from "./ServerComp"; // Won't work as expected

// ✅ Use children prop instead
"use client";
export default function Wrapper({ children }) {
  return <div>{children}</div>;
}
```

---

## Key Takeaways

> [!summary]
> - Components are **Server Components by default** in the App Router
> - Add `"use client"` only when you need hooks, events, or browser APIs
> - Push the client boundary **as far down** the component tree as possible
> - Use the **children pattern** to compose Server + Client Components
> - Data crossing the boundary must be **serializable**
> - Server Components produce **zero client-side JavaScript**
