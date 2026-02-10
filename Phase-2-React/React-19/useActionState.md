# `useActionState` — Actions and Form State

## What Are Actions in React 19?

**Actions** are async functions that handle data mutations. React 19 introduces first-class support for actions — functions that can be passed to `<form action={...}>`, integrated with transitions, and used with new hooks like `useActionState`.

Actions automatically:
- Manage **pending states** via transitions
- Handle **optimistic updates**
- Handle **error states**
- Support **progressive enhancement** (work without JS)

---

## `useActionState` Overview

`useActionState` (formerly `useFormState` in the canary builds) wraps an action function and returns the current state, a bound dispatch function, and a pending flag.

```tsx
import { useActionState } from "react";

const [state, formAction, isPending] = useActionState(actionFn, initialState);
```

### Signature

```tsx
function useActionState<State>(
  action: (previousState: State, formData: FormData) => State | Promise<State>,
  initialState: State,
  permalink?: string
): [state: State, dispatch: (formData: FormData) => void, isPending: boolean];
```

| Parameter | Description |
|---|---|
| `action` | The function to call when the form is submitted. Receives previous state and `FormData`. |
| `initialState` | The initial value of the state before any action is dispatched. |
| `permalink` | Optional URL for progressive enhancement with Server Actions. |

| Return | Description |
|---|---|
| `state` | The current state (updated after action completes). |
| `formAction` | A dispatch function to pass to `<form action>` or `<button formAction>`. |
| `isPending` | `true` while the action is executing. |

> [!note]
> `useActionState` was renamed from `useFormState` (exported from `react-dom`). The new name lives in the `react` package and adds the `isPending` return value.

---

## Basic Example: Contact Form

```tsx
"use client";

import { useActionState } from "react";

type FormState = {
  message: string;
  errors?: { name?: string; email?: string };
};

async function submitContact(
  prevState: FormState,
  formData: FormData
): Promise<FormState> {
  const name = formData.get("name") as string;
  const email = formData.get("email") as string;

  // Validation
  if (!name || name.length < 2) {
    return { message: "", errors: { name: "Name must be at least 2 characters" } };
  }
  if (!email || !email.includes("@")) {
    return { message: "", errors: { email: "Invalid email address" } };
  }

  // Simulate API call
  await new Promise((resolve) => setTimeout(resolve, 1000));

  return { message: `Thanks, ${name}! We'll reach out to ${email}.` };
}

export function ContactForm() {
  const [state, formAction, isPending] = useActionState(submitContact, {
    message: "",
  });

  return (
    <form action={formAction}>
      <div>
        <label htmlFor="name">Name</label>
        <input id="name" name="name" required />
        {state.errors?.name && <p className="error">{state.errors.name}</p>}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input id="email" name="email" type="email" required />
        {state.errors?.email && <p className="error">{state.errors.email}</p>}
      </div>

      <button type="submit" disabled={isPending}>
        {isPending ? "Sending..." : "Send Message"}
      </button>

      {state.message && <p className="success">{state.message}</p>}
    </form>
  );
}
```

---

## Progressive Enhancement

When you pass `formAction` to `<form action={...}>`, the form works **even before JavaScript loads**. This is progressive enhancement:

```tsx
<form action={formAction}>
  {/* This form submits even if JS hasn't loaded yet */}
  <input name="email" type="email" />
  <button type="submit">Subscribe</button>
</form>
```

> [!tip]
> With Server Actions, the form submits to the server as a standard HTML form. Once JS hydrates, React takes over and handles submissions client-side with transitions.

---

## Server Actions Integration

`useActionState` works seamlessly with **Server Actions** — functions marked with `"use server"`:

```tsx
// app/actions.ts
"use server";

import { db } from "@/lib/db";

export async function createTodo(
  prevState: { message: string },
  formData: FormData
) {
  const title = formData.get("title") as string;

  if (!title) {
    return { message: "Title is required" };
  }

  await db.todo.create({ data: { title } });

  return { message: "Todo created!" };
}
```

```tsx
// app/todos/TodoForm.tsx
"use client";

import { useActionState } from "react";
import { createTodo } from "../actions";

export function TodoForm() {
  const [state, formAction, isPending] = useActionState(createTodo, {
    message: "",
  });

  return (
    <form action={formAction}>
      <input name="title" placeholder="What needs to be done?" />
      <button disabled={isPending}>
        {isPending ? "Adding..." : "Add Todo"}
      </button>
      {state.message && <p>{state.message}</p>}
    </form>
  );
}
```

---

## Error Handling Pattern

A robust pattern uses a discriminated state type:

```tsx
type ActionState =
  | { status: "idle" }
  | { status: "success"; data: { id: string } }
  | { status: "error"; error: string };

async function createItem(
  _prevState: ActionState,
  formData: FormData
): Promise<ActionState> {
  try {
    const name = formData.get("name") as string;

    if (!name) {
      return { status: "error", error: "Name is required" };
    }

    const result = await api.createItem({ name });
    return { status: "success", data: { id: result.id } };
  } catch (e) {
    return {
      status: "error",
      error: e instanceof Error ? e.message : "Unknown error",
    };
  }
}

export function ItemForm() {
  const [state, formAction, isPending] = useActionState(createItem, {
    status: "idle",
  });

  return (
    <form action={formAction}>
      <input name="name" />
      <button disabled={isPending}>Create</button>

      {state.status === "error" && (
        <div className="alert-error">{state.error}</div>
      )}
      {state.status === "success" && (
        <div className="alert-success">Created item {state.data.id}!</div>
      )}
    </form>
  );
}
```

---

## Multi-Step Form Example

```tsx
"use client";

import { useActionState } from "react";

type Step = "email" | "verify" | "done";
type State = { step: Step; email?: string; error?: string };

async function handleStep(prev: State, formData: FormData): Promise<State> {
  if (prev.step === "email") {
    const email = formData.get("email") as string;
    if (!email.includes("@")) return { step: "email", error: "Invalid email" };

    await sendVerificationCode(email);
    return { step: "verify", email };
  }

  if (prev.step === "verify") {
    const code = formData.get("code") as string;
    const valid = await verifyCode(prev.email!, code);
    if (!valid) return { ...prev, error: "Invalid code" };

    return { step: "done", email: prev.email };
  }

  return prev;
}

export function SignupForm() {
  const [state, formAction, isPending] = useActionState(handleStep, {
    step: "email",
  });

  return (
    <form action={formAction}>
      {state.step === "email" && (
        <>
          <input name="email" type="email" placeholder="Enter email" />
          <button disabled={isPending}>Continue</button>
        </>
      )}

      {state.step === "verify" && (
        <>
          <p>Code sent to {state.email}</p>
          <input name="code" placeholder="Verification code" />
          <button disabled={isPending}>Verify</button>
        </>
      )}

      {state.step === "done" && <p>Welcome, {state.email}!</p>}

      {state.error && <p className="text-red-500">{state.error}</p>}
    </form>
  );
}
```

---

## `useActionState` vs `useState` + handler

| Aspect | `useState` + `onSubmit` | `useActionState` |
|---|---|---|
| Progressive enhancement | ❌ Needs JS | ✅ Works without JS |
| Pending state | Manual | Built-in `isPending` |
| Transitions | Manual `startTransition` | Automatic |
| Server Actions | Manual fetch | Native integration |
| Form reset | Manual | Handled by React |

> [!warning]
> `useActionState` requires the action function's **first parameter** to be the previous state. This is different from a plain Server Action which receives only `FormData`. When you wrap a Server Action with `useActionState`, its signature changes.

---

## Key Takeaways

- `useActionState` wraps an action and returns `[state, formAction, isPending]`
- The action receives `(previousState, formData)` and returns the new state
- Pass `formAction` to `<form action>` for automatic progressive enhancement
- `isPending` gives you a built-in loading indicator — no separate state needed
- Works with both client-side actions and Server Actions (`"use server"`)
- The state is updated **after** the action completes (inside a transition)
- Renamed from `useFormState` and moved from `react-dom` to `react`
