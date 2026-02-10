# `<form>` Actions and Progressive Enhancement

## Overview

React 19 allows you to pass **functions** directly to the `<form action>` and `<button formAction>` props. This integrates forms with React's transition system and enables **progressive enhancement** — forms work even before JavaScript loads.

```tsx
<form action={myAction}>
  <input name="email" />
  <button type="submit">Submit</button>
</form>
```

---

## How It Works

When you pass a function to `action`:

1. React intercepts the form submission (prevents default HTTP behavior)
2. The function receives the `FormData` object
3. The submission is wrapped in a **transition** (keeps UI responsive)
4. If using Server Actions, the form works as a plain HTML form before JS hydrates

```tsx
"use client";

export function NewsletterForm() {
  async function subscribe(formData: FormData) {
    const email = formData.get("email") as string;
    await fetch("/api/subscribe", {
      method: "POST",
      body: JSON.stringify({ email }),
    });
  }

  return (
    <form action={subscribe}>
      <input name="email" type="email" placeholder="your@email.com" />
      <button type="submit">Subscribe</button>
    </form>
  );
}
```

> [!note]
> The `action` function receives a `FormData` object — the same API you'd get from `new FormData(formElement)`. You access fields with `formData.get("fieldName")`.

---

## Progressive Enhancement

Progressive enhancement means the form **works before JavaScript loads**. This is crucial for:

- Slow networks
- Users with JS disabled
- SEO crawlers
- First-load performance

### With Server Actions:

```tsx
// actions.ts
"use server";

export async function createPost(formData: FormData) {
  const title = formData.get("title") as string;
  const body = formData.get("body") as string;

  await db.post.create({ data: { title, body } });
  redirect("/posts");
}
```

```tsx
// CreatePostForm.tsx — works without JS!
import { createPost } from "./actions";

export function CreatePostForm() {
  return (
    <form action={createPost}>
      <input name="title" required />
      <textarea name="body" required />
      <button type="submit">Publish</button>
    </form>
  );
}
```

> [!tip]
> Before JavaScript hydrates, the form submits as a standard HTTP POST request. After JavaScript loads, React handles it client-side with transitions, pending states, and optimistic updates. **Same code, two behaviors.**

---

## `formAction` on Buttons — Multiple Actions Per Form

You can have **multiple submit buttons** with different actions using the `formAction` prop:

```tsx
"use client";

import { publishPost, saveDraft } from "./actions";

export function PostEditor() {
  return (
    <form>
      <input name="title" placeholder="Post title" />
      <textarea name="content" placeholder="Write your post..." />

      <div className="flex gap-2">
        {/* Each button triggers a different action */}
        <button formAction={saveDraft} className="btn-secondary">
          Save Draft
        </button>
        <button formAction={publishPost} className="btn-primary">
          Publish
        </button>
      </div>
    </form>
  );
}
```

```tsx
// actions.ts
"use server";

export async function saveDraft(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;
  await db.post.create({ data: { title, content, status: "draft" } });
  redirect("/drafts");
}

export async function publishPost(formData: FormData) {
  const title = formData.get("title") as string;
  const content = formData.get("content") as string;
  await db.post.create({ data: { title, content, status: "published" } });
  redirect("/posts");
}
```

> [!note]
> The `formAction` on a `<button>` overrides the form's `action`. This is standard HTML behavior that React 19 now supports with functions.

---

## Passing Extra Data with Hidden Inputs

Sometimes you need to pass data that isn't from a visible input:

```tsx
export function DeleteButton({ itemId }: { itemId: string }) {
  return (
    <form action={deleteItem}>
      <input type="hidden" name="id" value={itemId} />
      <button type="submit">Delete</button>
    </form>
  );
}
```

Or use `.bind()` to prepend arguments:

```tsx
"use server";

export async function deleteItem(id: string, formData: FormData) {
  await db.item.delete({ where: { id } });
  revalidatePath("/items");
}
```

```tsx
import { deleteItem } from "./actions";

export function DeleteButton({ itemId }: { itemId: string }) {
  const deleteWithId = deleteItem.bind(null, itemId);

  return (
    <form action={deleteWithId}>
      <button type="submit">Delete</button>
    </form>
  );
}
```

> [!tip]
> `.bind()` is the recommended way to pass extra arguments to Server Actions. The bound arguments are serialized and prepended to the `FormData`.

---

## Integration with Pending States

Combine with `useFormStatus` for loading indicators:

```tsx
"use client";

import { useFormStatus } from "react-dom";

function SubmitButton({ children }: { children: React.ReactNode }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Processing..." : children}
    </button>
  );
}

export function PaymentForm() {
  return (
    <form action={processPayment}>
      <input name="amount" type="number" />
      <input name="currency" defaultValue="USD" />
      <SubmitButton>Pay Now</SubmitButton>
    </form>
  );
}
```

---

## Error Handling

### Pattern 1: With `useActionState`

```tsx
"use client";

import { useActionState } from "react";

async function submitForm(
  prevState: { error?: string; success?: boolean },
  formData: FormData
) {
  const email = formData.get("email") as string;

  if (!email.includes("@")) {
    return { error: "Please enter a valid email" };
  }

  try {
    await api.subscribe(email);
    return { success: true };
  } catch {
    return { error: "Something went wrong. Please try again." };
  }
}

export function SubscribeForm() {
  const [state, formAction, isPending] = useActionState(submitForm, {});

  return (
    <form action={formAction}>
      <input name="email" type="email" />
      <button disabled={isPending}>
        {isPending ? "Subscribing..." : "Subscribe"}
      </button>

      {state.error && <p className="text-red-500">{state.error}</p>}
      {state.success && <p className="text-green-500">Subscribed!</p>}
    </form>
  );
}
```

### Pattern 2: With Error Boundary (for uncaught errors)

```tsx
import { ErrorBoundary } from "react-error-boundary";

function FormErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <p>Form submission failed: {error.message}</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

export function Page() {
  return (
    <ErrorBoundary FallbackComponent={FormErrorFallback}>
      <MyForm />
    </ErrorBoundary>
  );
}
```

---

## Form Reset After Submission

React 19 automatically resets **uncontrolled** form fields when the action completes successfully. For manual control:

```tsx
"use client";

import { useRef } from "react";

export function MessageForm() {
  const formRef = useRef<HTMLFormElement>(null);

  async function sendMessage(formData: FormData) {
    await api.sendMessage(formData.get("text") as string);
    formRef.current?.reset(); // Manual reset
  }

  return (
    <form ref={formRef} action={sendMessage}>
      <input name="text" />
      <button type="submit">Send</button>
    </form>
  );
}
```

> [!warning]
> Automatic form reset only happens for **uncontrolled inputs** (no `value` prop). If you use controlled inputs with `useState`, you need to reset state manually.

---

## `action` vs `onSubmit`

| Feature | `action={fn}` | `onSubmit={fn}` |
|---|---|---|
| Receives | `FormData` | `Event` |
| Progressive enhancement | ✅ Works without JS | ❌ Requires JS |
| Transitions | ✅ Automatic | ❌ Manual |
| `useFormStatus` | ✅ Works | ❌ Doesn't trigger |
| Server Actions | ✅ Native | ❌ Manual fetch |
| `preventDefault` needed | No | Yes |

> [!tip]
> Prefer `action` over `onSubmit` in React 19. It's the new standard way to handle forms and gives you progressive enhancement, transitions, and pending states for free.

---

## Key Takeaways

- Pass functions to `<form action={fn}>` — React handles FormData extraction and transitions
- Use `<button formAction={fn}>` for multiple actions per form
- Server Actions enable **progressive enhancement** — forms work before JS loads
- Use `.bind()` to pass extra arguments to Server Actions
- Combine with `useFormStatus` for pending indicators and `useActionState` for state + errors
- Forms wrapped in actions auto-reset uncontrolled inputs on success
- `action` replaces `onSubmit` as the recommended pattern in React 19
