# `useOptimistic` — Optimistic UI Updates

## Overview

`useOptimistic` is a React 19 hook that lets you show a **temporary, optimistic state** while an async action (like a server mutation) is in progress. When the action completes or fails, React automatically reverts to the real state.

```tsx
import { useOptimistic } from "react";

const [optimisticState, addOptimistic] = useOptimistic(state, updateFn);
```

---

## API Signature

```tsx
function useOptimistic<State, Action>(
  state: State,
  updateFn: (currentState: State, optimisticValue: Action) => State
): [State, (action: Action) => void];
```

| Parameter | Description |
|---|---|
| `state` | The actual (source of truth) state value |
| `updateFn` | A pure function that takes the current state and an optimistic value, returns the new optimistic state |

| Return | Description |
|---|---|
| `optimisticState` | The state to render — either optimistic (during action) or real (after action settles) |
| `addOptimistic` | A dispatch function to trigger an optimistic update |

> [!note]
> The optimistic state is **temporary**. Once the parent action (transition) completes, React replaces it with the real `state` value. If the action fails, the optimistic state reverts automatically.

---

## How It Works

1. User triggers an action
2. You call `addOptimistic(value)` — the UI instantly updates with the optimistic state
3. The async action (Server Action, API call) runs in the background
4. **On success**: the real `state` prop updates, optimistic state is replaced
5. **On failure**: the real `state` prop stays the same, optimistic state reverts

```
User clicks "Like"
     │
     ▼
addOptimistic({ liked: true })  ← UI shows "Liked" instantly
     │
     ▼
Server Action runs...
     │
     ├── Success → state updates with real data → optimistic replaced
     │
     └── Failure → state unchanged → optimistic reverts to original
```

---

## Example: Like Button

```tsx
"use client";

import { useOptimistic } from "react";
import { toggleLike } from "./actions";

type LikeState = {
  liked: boolean;
  count: number;
};

export function LikeButton({ liked, count }: LikeState) {
  const [optimistic, setOptimistic] = useOptimistic(
    { liked, count },
    (current, _action: void) => ({
      liked: !current.liked,
      count: current.liked ? current.count - 1 : current.count + 1,
    })
  );

  async function handleClick() {
    setOptimistic(); // Instantly toggle
    await toggleLike(); // Server Action — takes time
  }

  return (
    <button onClick={handleClick}>
      {optimistic.liked ? "❤️" : "🤍"} {optimistic.count}
    </button>
  );
}
```

> [!tip]
> The like count and icon update **immediately** on click. If the server call fails, React reverts to the original `liked` and `count` values.

---

## Example: Add to List with Optimistic Rendering

```tsx
"use client";

import { useOptimistic, useRef } from "react";
import { addTodo } from "./actions";

type Todo = {
  id: string;
  title: string;
  sending?: boolean; // flag for optimistic items
};

export function TodoList({ todos }: { todos: Todo[] }) {
  const formRef = useRef<HTMLFormElement>(null);

  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (currentTodos, newTitle: string) => [
      ...currentTodos,
      {
        id: `temp-${Date.now()}`,
        title: newTitle,
        sending: true, // Mark as optimistic
      },
    ]
  );

  async function handleSubmit(formData: FormData) {
    const title = formData.get("title") as string;
    formRef.current?.reset();
    addOptimisticTodo(title); // Instantly show the new todo
    await addTodo(title); // Server action
  }

  return (
    <div>
      <form ref={formRef} action={handleSubmit}>
        <input name="title" placeholder="New todo..." />
        <button type="submit">Add</button>
      </form>

      <ul>
        {optimisticTodos.map((todo) => (
          <li key={todo.id} style={{ opacity: todo.sending ? 0.5 : 1 }}>
            {todo.title}
            {todo.sending && <span> (saving...)</span>}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

> [!note]
> The `sending` flag lets you visually distinguish optimistic items (e.g., reduced opacity, "saving..." indicator). Once the server responds and `todos` prop updates, the optimistic item is replaced with the real one.

---

## Example: Toggle with Server Action

```tsx
// actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { db } from "@/lib/db";

export async function toggleBookmark(postId: string) {
  const current = await db.bookmark.findUnique({ where: { postId } });

  if (current) {
    await db.bookmark.delete({ where: { postId } });
  } else {
    await db.bookmark.create({ data: { postId } });
  }

  revalidatePath("/posts");
}
```

```tsx
// BookmarkButton.tsx
"use client";

import { useOptimistic } from "react";
import { toggleBookmark } from "./actions";

export function BookmarkButton({
  postId,
  isBookmarked,
}: {
  postId: string;
  isBookmarked: boolean;
}) {
  const [optimisticBookmarked, setOptimisticBookmarked] = useOptimistic(
    isBookmarked,
    (_current, newValue: boolean) => newValue
  );

  async function handleToggle() {
    setOptimisticBookmarked(!optimisticBookmarked);
    await toggleBookmark(postId);
  }

  return (
    <button onClick={handleToggle}>
      {optimisticBookmarked ? "🔖 Bookmarked" : "📑 Bookmark"}
    </button>
  );
}
```

---

## Example: Optimistic Delete

```tsx
"use client";

import { useOptimistic } from "react";
import { deleteItem } from "./actions";

type Item = { id: string; name: string };

export function ItemList({ items }: { items: Item[] }) {
  const [optimisticItems, removeOptimistic] = useOptimistic(
    items,
    (currentItems, deletedId: string) =>
      currentItems.filter((item) => item.id !== deletedId)
  );

  async function handleDelete(id: string) {
    removeOptimistic(id); // Remove from UI instantly
    await deleteItem(id); // Server call
  }

  return (
    <ul>
      {optimisticItems.map((item) => (
        <li key={item.id}>
          {item.name}
          <button onClick={() => handleDelete(item.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

---

## Integration with `useActionState`

You can combine both hooks for full form + optimistic flow:

```tsx
"use client";

import { useActionState, useOptimistic } from "react";
import { createMessage } from "./actions";

type Message = { id: string; text: string; sending?: boolean };

export function Chat({ messages }: { messages: Message[] }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (current, newText: string) => [
      ...current,
      { id: `temp-${Date.now()}`, text: newText, sending: true },
    ]
  );

  async function sendAction(
    _prev: { error?: string },
    formData: FormData
  ) {
    const text = formData.get("text") as string;
    addOptimisticMessage(text);
    try {
      await createMessage(text);
      return {};
    } catch {
      return { error: "Failed to send" };
    }
  }

  const [state, formAction, isPending] = useActionState(sendAction, {});

  return (
    <div>
      <ul>
        {optimisticMessages.map((msg) => (
          <li key={msg.id} className={msg.sending ? "opacity-50" : ""}>
            {msg.text}
          </li>
        ))}
      </ul>

      <form action={formAction}>
        <input name="text" />
        <button disabled={isPending}>Send</button>
      </form>
      {state.error && <p className="text-red-500">{state.error}</p>}
    </div>
  );
}
```

---

## When to Use `useOptimistic`

| Scenario | Use? |
|---|---|
| Like/unlike buttons | ✅ Great fit |
| Adding items to a list | ✅ Great fit |
| Deleting items from a list | ✅ Great fit |
| Toggle states (bookmark, follow) | ✅ Great fit |
| Complex multi-step wizards | ❌ Probably not |
| Form validation display | ❌ Use `useActionState` instead |

> [!warning]
> Only use `useOptimistic` for mutations where you're confident about the outcome. If the server might reject the change for business logic reasons (not just network errors), optimistic updates can feel jarring when they revert.

---

## Key Takeaways

- `useOptimistic(state, updateFn)` returns `[optimisticState, addOptimistic]`
- The optimistic state is **temporary** — it reverts automatically when the action settles
- Use the `sending` flag pattern to visually mark optimistic items
- Combine with Server Actions for full-stack optimistic UI
- Perfect for likes, toggles, add/remove from lists — instant feedback while waiting for the server
- If the action fails, React reverts to the last real state — no manual rollback needed
