# Optimistic Updates Pattern

## Overview

**Optimistic updates** immediately reflect a user's action in the UI **before** the server confirms it. If the server rejects the change, the UI **rolls back** to the previous state. This makes the app feel instant.

---

## What Are Optimistic Updates?

```
Traditional flow:
  1. User clicks "Like" → show spinner
  2. Wait for server response (200-1000ms)
  3. Update UI → like count increases

Optimistic flow:
  1. User clicks "Like" → immediately show like count + 1
  2. Send request to server in background
  3. If server confirms → done (already showing correct state)
  4. If server fails → roll back to previous count, show error
```

> [!tip] Why Optimistic?
> Most server requests **succeed**. Waiting 200-1000ms to show a change the user just made feels sluggish. Optimistic updates make apps feel **instant** while maintaining data integrity through rollback.

---

## Implementation with useState

### Basic Like Button

```tsx
function LikeButton({ postId, initialCount, initialLiked }: Props) {
  const [liked, setLiked] = useState(initialLiked);
  const [count, setCount] = useState(initialCount);

  const handleLike = async () => {
    // Optimistic update — change UI immediately
    const previousLiked = liked;
    const previousCount = count;

    setLiked(!liked);
    setCount(liked ? count - 1 : count + 1);

    try {
      // Send to server
      await fetch(`/api/posts/${postId}/like`, {
        method: liked ? "DELETE" : "POST",
      });
    } catch (error) {
      // Rollback on error
      setLiked(previousLiked);
      setCount(previousCount);
      toast.error("Failed to update. Please try again.");
    }
  };

  return (
    <button onClick={handleLike} className={liked ? "text-red-500" : ""}>
      {liked ? "❤️" : "🤍"} {count}
    </button>
  );
}
```

---

## Implementation with useReducer

For more complex state, a reducer makes rollback cleaner:

```tsx
interface TodoState {
  todos: Todo[];
  pendingChanges: Map<string, Todo>; // Store originals for rollback
}

type TodoAction =
  | { type: "OPTIMISTIC_ADD"; todo: Todo }
  | { type: "CONFIRM_ADD"; tempId: string; realId: string }
  | { type: "ROLLBACK_ADD"; tempId: string }
  | { type: "OPTIMISTIC_DELETE"; id: string }
  | { type: "ROLLBACK_DELETE"; todo: Todo }
  | { type: "OPTIMISTIC_UPDATE"; todo: Todo }
  | { type: "ROLLBACK_UPDATE"; todo: Todo };

function todoReducer(state: TodoState, action: TodoAction): TodoState {
  switch (action.type) {
    case "OPTIMISTIC_ADD":
      return {
        ...state,
        todos: [...state.todos, { ...action.todo, isPending: true }],
      };

    case "CONFIRM_ADD":
      return {
        ...state,
        todos: state.todos.map((t) =>
          t.id === action.tempId
            ? { ...t, id: action.realId, isPending: false }
            : t
        ),
      };

    case "ROLLBACK_ADD":
      return {
        ...state,
        todos: state.todos.filter((t) => t.id !== action.tempId),
      };

    case "OPTIMISTIC_DELETE":
      return {
        ...state,
        todos: state.todos.filter((t) => t.id !== action.id),
      };

    case "ROLLBACK_DELETE":
      return {
        ...state,
        todos: [...state.todos, action.todo],
      };

    case "OPTIMISTIC_UPDATE":
      return {
        ...state,
        todos: state.todos.map((t) =>
          t.id === action.todo.id ? { ...action.todo, isPending: true } : t
        ),
      };

    case "ROLLBACK_UPDATE":
      return {
        ...state,
        todos: state.todos.map((t) =>
          t.id === action.todo.id ? action.todo : t
        ),
      };

    default:
      return state;
  }
}
```

### Usage

```tsx
function TodoList() {
  const [state, dispatch] = useReducer(todoReducer, {
    todos: initialTodos,
    pendingChanges: new Map(),
  });

  const addTodo = async (text: string) => {
    const tempId = `temp-${Date.now()}`;
    const optimisticTodo: Todo = {
      id: tempId,
      text,
      completed: false,
      isPending: true,
    };

    dispatch({ type: "OPTIMISTIC_ADD", todo: optimisticTodo });

    try {
      const response = await fetch("/api/todos", {
        method: "POST",
        body: JSON.stringify({ text }),
      });
      const created = await response.json();
      dispatch({ type: "CONFIRM_ADD", tempId, realId: created.id });
    } catch {
      dispatch({ type: "ROLLBACK_ADD", tempId });
      toast.error("Failed to add todo");
    }
  };

  const deleteTodo = async (todo: Todo) => {
    dispatch({ type: "OPTIMISTIC_DELETE", id: todo.id });

    try {
      await fetch(`/api/todos/${todo.id}`, { method: "DELETE" });
    } catch {
      dispatch({ type: "ROLLBACK_DELETE", todo });
      toast.error("Failed to delete todo");
    }
  };

  return (
    <ul>
      {state.todos.map((todo) => (
        <li key={todo.id} style={{ opacity: todo.isPending ? 0.5 : 1 }}>
          {todo.text}
          <button onClick={() => deleteTodo(todo)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

---

## With TanStack Query Mutations

TanStack Query has **built-in** optimistic update support:

```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";

function useLikeMutation(postId: string) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (liked: boolean) =>
      fetch(`/api/posts/${postId}/like`, {
        method: liked ? "DELETE" : "POST",
      }),

    // Optimistically update before mutation fires
    onMutate: async (liked: boolean) => {
      // Cancel outgoing refetches to avoid overwriting optimistic update
      await queryClient.cancelQueries({ queryKey: ["post", postId] });

      // Snapshot the previous value
      const previousPost = queryClient.getQueryData<Post>(["post", postId]);

      // Optimistically update the cache
      queryClient.setQueryData<Post>(["post", postId], (old) => {
        if (!old) return old;
        return {
          ...old,
          liked: !liked,
          likeCount: liked ? old.likeCount - 1 : old.likeCount + 1,
        };
      });

      // Return snapshot for rollback
      return { previousPost };
    },

    // On error, roll back to the previous value
    onError: (_err, _liked, context) => {
      if (context?.previousPost) {
        queryClient.setQueryData(["post", postId], context.previousPost);
      }
      toast.error("Failed to update. Please try again.");
    },

    // Always refetch after error or success to sync with server
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ["post", postId] });
    },
  });
}
```

### Usage

```tsx
function LikeButton({ postId }: { postId: string }) {
  const { data: post } = useQuery({
    queryKey: ["post", postId],
    queryFn: () => fetchPost(postId),
  });

  const likeMutation = useLikeMutation(postId);

  if (!post) return null;

  return (
    <button
      onClick={() => likeMutation.mutate(post.liked)}
      disabled={likeMutation.isPending}
      className={post.liked ? "text-red-500" : ""}
    >
      {post.liked ? "❤️" : "🤍"} {post.likeCount}
    </button>
  );
}
```

---

## With `useOptimistic` (React 19)

React 19 introduces `useOptimistic` — a first-class hook for optimistic UI:

```tsx
import { useOptimistic } from "react";

function TodoList({ todos }: { todos: Todo[] }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    // Merge function: how to combine current state with optimistic value
    (currentTodos: Todo[], newTodo: Todo) => [
      ...currentTodos,
      { ...newTodo, isPending: true },
    ]
  );

  async function addTodo(formData: FormData) {
    const text = formData.get("text") as string;
    const optimisticTodo: Todo = {
      id: `temp-${Date.now()}`,
      text,
      completed: false,
      isPending: true,
    };

    // Show optimistic state immediately
    addOptimisticTodo(optimisticTodo);

    // Perform server action
    await createTodoAction(text);
    // After server responds, React updates with real data
  }

  return (
    <div>
      <form action={addTodo}>
        <input name="text" placeholder="Add todo..." />
        <button type="submit">Add</button>
      </form>

      <ul>
        {optimisticTodos.map((todo) => (
          <li
            key={todo.id}
            style={{ opacity: todo.isPending ? 0.5 : 1 }}
          >
            {todo.text}
            {todo.isPending && <span className="ml-2 text-gray-400">Saving...</span>}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### How `useOptimistic` Works

```
1. Initial state = todos from server (props)
2. User submits → addOptimisticTodo(newTodo)
3. optimisticTodos = [...todos, newTodo] (optimistic state)
4. Server action runs in background
5. Parent re-renders with new todos from server
6. useOptimistic resets to server state (optimistic state cleared)
```

> [!tip] useOptimistic + Server Actions
> `useOptimistic` is designed to work with **React Server Actions** and **Server Components**. It bridges the gap during async server mutations.

---

## Optimistic Delete Example

```tsx
function MessageList({ messages }: { messages: Message[] }) {
  const [optimisticMessages, removeOptimistic] = useOptimistic(
    messages,
    (currentMessages: Message[], removedId: string) =>
      currentMessages.filter((m) => m.id !== removedId)
  );

  async function deleteMessage(id: string) {
    removeOptimistic(id); // Immediately remove from UI
    await deleteMessageAction(id); // Server action
  }

  return (
    <ul>
      {optimisticMessages.map((msg) => (
        <li key={msg.id}>
          {msg.text}
          <button onClick={() => deleteMessage(msg.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

---

## Rollback Strategies

| Strategy | Description | When to Use |
|---|---|---|
| **Silent rollback** | Revert UI, no notification | Minor actions (hover states) |
| **Toast notification** | Revert + show error toast | Most actions (like, save) |
| **Inline error** | Show error next to the failed element | Forms, inline edits |
| **Retry dialog** | Show retry option | Critical actions (payment, delete) |
| **Refetch** | Invalidate cache, fetch fresh data | Complex state (multi-user apps) |

```tsx
// Toast + rollback
catch (error) {
  setLiked(previousLiked);
  toast.error("Couldn't update. Try again.");
}

// Retry dialog
catch (error) {
  setLiked(previousLiked);
  const retry = await confirm("Failed to save. Retry?");
  if (retry) handleLike();
}

// Invalidate + refetch (TanStack Query)
onError: () => {
  queryClient.invalidateQueries({ queryKey: ["post", postId] });
}
```

---

## Visual Feedback for Pending State

Show users that an action is in-flight:

```tsx
function TodoItem({ todo, onToggle }: Props) {
  return (
    <li
      className={`
        flex items-center gap-2
        ${todo.isPending ? "opacity-50" : "opacity-100"}
        transition-opacity
      `}
    >
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => onToggle(todo.id)}
        disabled={todo.isPending}
      />
      <span className={todo.completed ? "line-through" : ""}>
        {todo.text}
      </span>
      {todo.isPending && (
        <span className="text-xs text-gray-400 animate-pulse">Saving...</span>
      )}
    </li>
  );
}
```

---

## Key Takeaways

1. Optimistic updates show changes **immediately** before server confirmation
2. Always **save previous state** for rollback on error
3. **TanStack Query** provides the best DX: `onMutate` → `onError` → `onSettled`
4. **React 19's `useOptimistic`** is a first-class hook for this pattern, designed for Server Actions
5. Show **visual feedback** for pending state (opacity, spinner, "Saving...")
6. Always **refetch** after mutations settle to ensure consistency
7. Use **toast notifications** for failed rollbacks so users know what happened
8. Not every action needs optimistic updates — use for actions where latency is noticeable and success is likely

> [!warning] When NOT to Use Optimistic Updates
> - **Payment/financial transactions** — too risky to show success before confirmation
> - **Irreversible actions** — better to confirm first
> - **Multi-user real-time apps** — could cause conflicts (use conflict resolution instead)
> - **Complex state dependencies** — rollback might be too complex
