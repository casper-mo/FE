# Server Actions: Form Handling & Mutations

## Overview

Server Actions are **async functions that execute on the server** but can be invoked from Client Components. They're the primary way to handle form submissions and data mutations in the App Router.

> [!info] Core Concept
> Server Actions replace the need for API routes for most mutations. They run on the server, can access databases directly, and integrate seamlessly with Next.js caching and revalidation.

---

## Defining Server Actions

### In a dedicated file (recommended)

```tsx
// app/actions.ts
"use server";

import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function createPost(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  await db.post.create({
    data: { title, content },
  });

  revalidatePath("/posts");
  redirect("/posts");
}
```

### Inline in a Server Component

```tsx
// app/posts/page.tsx (Server Component)
import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";

export default async function PostsPage() {
  const posts = await db.post.findMany();

  async function deletePost(formData: FormData) {
    "use server";
    const id = formData.get("id") as string;
    await db.post.delete({ where: { id } });
    revalidatePath("/posts");
  }

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>
          {post.title}
          <form action={deletePost}>
            <input type="hidden" name="id" value={post.id} />
            <button type="submit">Delete</button>
          </form>
        </li>
      ))}
    </ul>
  );
}
```

---

## Using in `<form action={...}>`

### Basic Form

```tsx
// app/contact/page.tsx
import { submitContact } from "./actions";

export default function ContactPage() {
  return (
    <form action={submitContact}>
      <label>
        Name
        <input type="text" name="name" required />
      </label>

      <label>
        Email
        <input type="email" name="email" required />
      </label>

      <label>
        Message
        <textarea name="message" required />
      </label>

      <button type="submit">Send</button>
    </form>
  );
}
```

```tsx
// app/contact/actions.ts
"use server";

import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";

export async function submitContact(formData: FormData) {
  const name = formData.get("name") as string;
  const email = formData.get("email") as string;
  const message = formData.get("message") as string;

  await db.contactMessage.create({
    data: { name, email, message },
  });

  revalidatePath("/contact");
}
```

### With `bind` for Additional Arguments

```tsx
// Pass extra data that isn't in the form
import { updatePost } from "./actions";

export default async function EditPost({ post }: { post: Post }) {
  const updatePostWithId = updatePost.bind(null, post.id);

  return (
    <form action={updatePostWithId}>
      <input type="text" name="title" defaultValue={post.title} />
      <textarea name="content" defaultValue={post.content} />
      <button type="submit">Update</button>
    </form>
  );
}
```

```tsx
// actions.ts
"use server";

export async function updatePost(id: string, formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;

  await db.post.update({
    where: { id },
    data: { title, content },
  });

  revalidatePath(`/posts/${id}`);
}
```

---

## Cache Invalidation

### `revalidatePath()`

```tsx
"use server";

import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  await db.post.create({ /* ... */ });

  // Revalidate specific path
  revalidatePath("/posts");

  // Revalidate with layout (re-renders layout + all child pages)
  revalidatePath("/posts", "layout");

  // Revalidate a dynamic route
  revalidatePath("/posts/[slug]", "page");
}
```

### `revalidateTag()`

```tsx
"use server";

import { revalidateTag } from "next/cache";

export async function updateProduct(formData: FormData) {
  const id = formData.get("id") as string;

  await db.product.update({
    where: { id },
    data: { name: formData.get("name") as string },
  });

  // Revalidate all caches tagged with these
  revalidateTag("products");
  revalidateTag(`product-${id}`);
}
```

---

## `redirect()` After Mutation

```tsx
"use server";

import { redirect } from "next/navigation";
import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  const post = await db.post.create({
    data: {
      title: formData.get("title") as string,
      content: formData.get("content") as string,
      slug: generateSlug(formData.get("title") as string),
    },
  });

  revalidatePath("/posts");
  redirect(`/posts/${post.slug}`); // Navigate to the new post
}
```

> [!warning] `redirect()` throws an error internally
> `redirect()` works by throwing a special `NEXT_REDIRECT` error. Do NOT put it inside a `try/catch` block or it will be caught and won't work.

```tsx
// ❌ Don't do this
try {
  await createEntity(data);
  redirect("/success"); // Will be caught by catch!
} catch (error) {
  // redirect's error gets caught here
}

// ✅ Do this instead
let result;
try {
  result = await createEntity(data);
} catch (error) {
  return { error: "Failed to create" };
}
redirect(`/entity/${result.id}`);
```

---

## Error Handling

### Returning Errors

```tsx
// actions.ts
"use server";

interface ActionResult {
  success?: boolean;
  error?: string;
}

export async function createUser(formData: FormData): Promise<ActionResult> {
  const email = formData.get("email") as string;
  const name = formData.get("name") as string;

  // Validate
  if (!email || !email.includes("@")) {
    return { error: "Invalid email address" };
  }

  if (!name || name.length < 2) {
    return { error: "Name must be at least 2 characters" };
  }

  try {
    await db.user.create({ data: { email, name } });
    revalidatePath("/users");
    return { success: true };
  } catch (error) {
    return { error: "Failed to create user. Email may already exist." };
  }
}
```

### Using `useActionState` (React 19)

```tsx
"use client";

import { useActionState } from "react";
import { createUser } from "./actions";

export default function SignUpForm() {
  const [state, formAction, isPending] = useActionState(createUser, {
    error: "",
    success: false,
  });

  return (
    <form action={formAction}>
      {state.error && (
        <div className="rounded bg-red-100 p-3 text-red-700">
          {state.error}
        </div>
      )}

      {state.success && (
        <div className="rounded bg-green-100 p-3 text-green-700">
          Account created successfully!
        </div>
      )}

      <input type="text" name="name" placeholder="Name" required />
      <input type="email" name="email" placeholder="Email" required />

      <button type="submit" disabled={isPending}>
        {isPending ? "Creating..." : "Sign Up"}
      </button>
    </form>
  );
}
```

> [!note] `useActionState` Signature
> When using `useActionState`, the action receives the **previous state** as its first argument:
> ```tsx
> export async function createUser(prevState: ActionResult, formData: FormData) { ... }
> ```

---

## Optimistic Updates

Use `useOptimistic` to show immediate UI feedback before the server responds:

```tsx
"use client";

import { useOptimistic } from "react";
import { addTodo } from "./actions";

interface Todo {
  id: string;
  text: string;
  pending?: boolean;
}

export default function TodoList({ todos }: { todos: Todo[] }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (state: Todo[], newTodo: string) => [
      ...state,
      { id: `temp-${Date.now()}`, text: newTodo, pending: true },
    ]
  );

  async function handleSubmit(formData: FormData) {
    const text = formData.get("text") as string;
    addOptimisticTodo(text); // Update UI immediately
    await addTodo(formData); // Then execute server action
  }

  return (
    <div>
      <form action={handleSubmit}>
        <input type="text" name="text" placeholder="Add todo..." required />
        <button type="submit">Add</button>
      </form>

      <ul>
        {optimisticTodos.map((todo) => (
          <li
            key={todo.id}
            className={todo.pending ? "opacity-50" : ""}
          >
            {todo.text}
            {todo.pending && " (saving...)"}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Calling Server Actions Programmatically

Server Actions aren't just for forms — you can call them from event handlers:

```tsx
"use client";

import { toggleFavorite } from "./actions";

export default function FavoriteButton({
  postId,
  isFavorited,
}: {
  postId: string;
  isFavorited: boolean;
}) {
  async function handleClick() {
    await toggleFavorite(postId);
  }

  return (
    <button onClick={handleClick}>
      {isFavorited ? "❤️ Favorited" : "🤍 Favorite"}
    </button>
  );
}
```

```tsx
// actions.ts
"use server";

import { revalidateTag } from "next/cache";

export async function toggleFavorite(postId: string) {
  const user = await getCurrentUser();
  if (!user) throw new Error("Unauthorized");

  const existing = await db.favorite.findUnique({
    where: { userId_postId: { userId: user.id, postId } },
  });

  if (existing) {
    await db.favorite.delete({ where: { id: existing.id } });
  } else {
    await db.favorite.create({ data: { userId: user.id, postId } });
  }

  revalidateTag(`post-${postId}`);
}
```

---

## Key Takeaways

> [!summary]
> - Define Server Actions with `"use server"` at file level or inline in async functions
> - Use `<form action={serverAction}>` for declarative form handling
> - Invalidate cache with `revalidatePath()` and `revalidateTag()` after mutations
> - Use `redirect()` to navigate after mutations — but **not inside try/catch**
> - Return error objects for validation feedback, use `useActionState` to consume them
> - Use `useOptimistic` for instant UI feedback before server response
> - Server Actions can be called from event handlers too, not just forms
> - They **replace most API routes** for mutations in the App Router
