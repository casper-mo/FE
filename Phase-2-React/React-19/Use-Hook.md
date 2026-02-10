# `use()` Hook — Promises and Context

## Overview

`use()` is a new React 19 API that lets you **read a resource in render** — either a Promise or a Context. Unlike other hooks, `use()` can be called inside conditionals and loops.

```tsx
import { use } from "react";

const value = use(resource);
```

> [!note]
> `use()` is not technically a "hook" in the traditional sense — it doesn't follow the rules of hooks. You **can** call it conditionally. React calls it a "React function" rather than a hook.

---

## Reading Promises with `use()`

`use()` integrates with **Suspense** to unwrap a promise during render. If the promise hasn't resolved yet, React suspends the component and shows the nearest `<Suspense>` fallback.

```tsx
import { use, Suspense } from "react";

// The promise must be created OUTSIDE the component
// (e.g., in a Server Component, loader, or module scope)
function fetchUser(id: string): Promise<User> {
  return fetch(`/api/users/${id}`).then((r) => r.json());
}

function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  // use() suspends until the promise resolves
  const user = use(userPromise);

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}

// Parent wraps with Suspense
export default function Page() {
  const userPromise = fetchUser("123");

  return (
    <Suspense fallback={<p>Loading user...</p>}>
      <UserProfile userPromise={userPromise} />
    </Suspense>
  );
}
```

> [!warning]
> **Do not create promises inside the component body.** Each render would create a new promise, causing an infinite suspend loop. Create the promise in a parent component, loader, or Server Component and pass it down.

---

## How It Differs From `useEffect` + `useState` Pattern

### Before (React 18):
```tsx
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    setLoading(true);
    fetch(`/api/users/${userId}`)
      .then((r) => r.json())
      .then((data) => {
        setUser(data);
        setLoading(false);
      });
  }, [userId]);

  if (loading) return <p>Loading...</p>;
  if (!user) return <p>Not found</p>;

  return <h2>{user.name}</h2>;
}
```

### After (React 19 with `use()`):
```tsx
function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);
  return <h2>{user.name}</h2>;
}
```

> [!tip]
> `use()` eliminates the loading/error state boilerplate. Suspense handles loading, and Error Boundaries handle errors.

---

## Reading Context with `use()`

`use()` can also read React Context — and unlike `useContext()`, it can be called **conditionally**:

```tsx
import { use, createContext } from "react";

const ThemeContext = createContext<"light" | "dark">("light");

function ThemedButton({ showTheme }: { showTheme: boolean }) {
  // ✅ Conditional context reading — only possible with use()
  if (showTheme) {
    const theme = use(ThemeContext);
    return <button className={theme}>Themed Button</button>;
  }

  return <button>Default Button</button>;
}
```

### With `useContext()` (not possible conditionally):
```tsx
function ThemedButton({ showTheme }: { showTheme: boolean }) {
  // ❌ Cannot call useContext conditionally — breaks Rules of Hooks
  // const theme = useContext(ThemeContext);

  // Would have to read it unconditionally even if not needed
  const theme = useContext(ThemeContext);

  if (showTheme) {
    return <button className={theme}>Themed Button</button>;
  }
  return <button>Default Button</button>;
}
```

---

## `use()` vs `useContext()` Comparison

| Feature | `useContext()` | `use()` |
|---|---|---|
| Read context | ✅ | ✅ |
| Read promises | ❌ | ✅ |
| Called conditionally | ❌ | ✅ |
| Called in loops | ❌ | ✅ |
| Called in try/catch | ❌ | ✅ |
| Follows Rules of Hooks | Yes | No (more flexible) |

---

## Using `use()` in Loops

```tsx
function UserList({ userPromises }: { userPromises: Promise<User>[] }) {
  return (
    <ul>
      {userPromises.map((promise, i) => (
        <UserItem key={i} promise={promise} />
      ))}
    </ul>
  );
}

function UserItem({ promise }: { promise: Promise<User> }) {
  // ✅ use() can be called per-item
  const user = use(promise);
  return <li>{user.name}</li>;
}
```

---

## Error Handling with Error Boundaries

When a promise passed to `use()` rejects, the nearest **Error Boundary** catches it:

```tsx
import { use, Suspense } from "react";
import { ErrorBoundary } from "react-error-boundary";

function DataDisplay({ dataPromise }: { dataPromise: Promise<Data> }) {
  const data = use(dataPromise);
  return <pre>{JSON.stringify(data, null, 2)}</pre>;
}

export default function Page() {
  const dataPromise = fetchData();

  return (
    <ErrorBoundary fallback={<p>Something went wrong!</p>}>
      <Suspense fallback={<p>Loading data...</p>}>
        <DataDisplay dataPromise={dataPromise} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

> [!tip]
> Stack your boundaries: `ErrorBoundary` wraps `Suspense`. This gives you separate UI for loading and error states.

---

## Server Component → Client Component Pattern

A common pattern is to start the fetch in a Server Component and pass the promise to a Client Component:

```tsx
// app/posts/page.tsx — Server Component
import { PostList } from "./PostList";

export default function PostsPage() {
  // Start fetch on the server, but don't await it
  const postsPromise = fetch("https://api.example.com/posts").then((r) =>
    r.json()
  );

  return (
    <Suspense fallback={<p>Loading posts...</p>}>
      <PostList postsPromise={postsPromise} />
    </Suspense>
  );
}
```

```tsx
// app/posts/PostList.tsx
"use client";

import { use } from "react";

type Post = { id: string; title: string };

export function PostList({ postsPromise }: { postsPromise: Promise<Post[]> }) {
  const posts = use(postsPromise);

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

> [!note]
> This pattern **starts the network request on the server** (earlier) but **reads the result on the client** (for interactivity). The promise itself is serializable across the RSC boundary.

---

## Conditional Data Fetching

```tsx
function Dashboard({ userPromise, isAdmin }: {
  userPromise: Promise<User>;
  isAdmin: boolean;
}) {
  const user = use(userPromise);

  // ✅ Conditionally read another promise
  if (isAdmin) {
    const adminData = use(fetchAdminStats());
    return <AdminDashboard user={user} stats={adminData} />;
  }

  return <UserDashboard user={user} />;
}
```

---

## Key Takeaways

- `use()` reads **Promises** and **Context** during render
- It integrates with **Suspense** (loading) and **Error Boundaries** (errors)
- Unlike hooks, `use()` can be called **conditionally**, in **loops**, and in **try/catch**
- Create promises **outside** the component — never inside the render body
- It replaces the `useState` + `useEffect` fetch pattern with cleaner, declarative code
- Pass promises from Server Components to Client Components for early fetching with client interactivity
