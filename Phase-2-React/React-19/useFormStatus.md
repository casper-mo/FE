# `useFormStatus` — Pending State Inside Forms

## Overview

`useFormStatus` is a React 19 hook from `react-dom` that gives you status information about the **parent `<form>`** submission. It's designed for building reusable form UI components like submit buttons, loading indicators, and disabled input groups.

```tsx
import { useFormStatus } from "react-dom";

const { pending, data, method, action } = useFormStatus();
```

---

## Return Value

| Property | Type | Description |
|---|---|---|
| `pending` | `boolean` | `true` while the form action is executing |
| `data` | `FormData \| null` | The `FormData` being submitted, or `null` if not pending |
| `method` | `string` | The HTTP method (`"get"` or `"post"`) |
| `action` | `function \| string \| null` | Reference to the action function passed to the form |

---

## Critical Rule: Must Be a Child of `<form>`

> [!warning]
> `useFormStatus` reads the status of the **nearest parent `<form>`**. It must be called from a component that is **rendered inside** a `<form>`. Calling it in the same component that renders the `<form>` will **not work**.

### ❌ Wrong — Same component as the form:

```tsx
"use client";

import { useFormStatus } from "react-dom";

export function MyForm() {
  // ❌ This will NEVER reflect pending state
  // because it's not INSIDE the <form>, it IS the form
  const { pending } = useFormStatus();

  return (
    <form action={someAction}>
      <input name="email" />
      <button disabled={pending}>Submit</button>
    </form>
  );
}
```

### ✅ Correct — Separate child component:

```tsx
"use client";

import { useFormStatus } from "react-dom";

function SubmitButton() {
  // ✅ This component is rendered INSIDE a <form>
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? "Submitting..." : "Submit"}
    </button>
  );
}

export function MyForm() {
  return (
    <form action={someAction}>
      <input name="email" />
      <SubmitButton /> {/* ← child of <form> */}
    </form>
  );
}
```

---

## Building a Reusable SubmitButton

```tsx
"use client";

import { useFormStatus } from "react-dom";
import { type ComponentProps } from "react";

interface SubmitButtonProps extends ComponentProps<"button"> {
  pendingText?: string;
}

export function SubmitButton({
  children,
  pendingText = "Submitting...",
  ...props
}: SubmitButtonProps) {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending} aria-busy={pending} {...props}>
      {pending ? (
        <span className="flex items-center gap-2">
          <Spinner />
          {pendingText}
        </span>
      ) : (
        children
      )}
    </button>
  );
}

function Spinner() {
  return (
    <svg className="animate-spin h-4 w-4" viewBox="0 0 24 24">
      <circle cx="12" cy="12" r="10" stroke="currentColor" strokeWidth="4"
        fill="none" opacity="0.25" />
      <path fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z" />
    </svg>
  );
}
```

Usage:

```tsx
<form action={createUser}>
  <input name="name" />
  <input name="email" type="email" />
  <SubmitButton pendingText="Creating account...">
    Create Account
  </SubmitButton>
</form>
```

---

## Disabling Inputs During Submission

You can disable the entire form's inputs while submitting:

```tsx
"use client";

import { useFormStatus } from "react-dom";

function FormFields() {
  const { pending } = useFormStatus();

  return (
    <fieldset disabled={pending} className={pending ? "opacity-50" : ""}>
      <div>
        <label htmlFor="name">Name</label>
        <input id="name" name="name" required />
      </div>
      <div>
        <label htmlFor="email">Email</label>
        <input id="email" name="email" type="email" required />
      </div>
      <div>
        <label htmlFor="message">Message</label>
        <textarea id="message" name="message" rows={4} />
      </div>
    </fieldset>
  );
}

export function ContactForm({ action }: { action: (fd: FormData) => Promise<void> }) {
  return (
    <form action={action}>
      <FormFields />
      <SubmitButton>Send Message</SubmitButton>
    </form>
  );
}
```

> [!tip]
> Using `<fieldset disabled={pending}>` is the cleanest way to disable all inputs at once. Native HTML disables all child inputs when `fieldset` is disabled.

---

## Reading Submitted Data

The `data` property gives you access to the `FormData` being submitted:

```tsx
"use client";

import { useFormStatus } from "react-dom";

function SubmissionPreview() {
  const { pending, data } = useFormStatus();

  if (!pending || !data) return null;

  return (
    <div className="text-sm text-gray-500">
      Submitting as: {data.get("email")}
    </div>
  );
}
```

---

## Full Example: Login Form

```tsx
"use client";

import { useFormStatus } from "react-dom";
import { useActionState } from "react";

// Server action or client action
async function loginAction(
  prevState: { error?: string },
  formData: FormData
): Promise<{ error?: string }> {
  const email = formData.get("email") as string;
  const password = formData.get("password") as string;

  await new Promise((r) => setTimeout(r, 1500)); // Simulate delay

  if (password !== "secret") {
    return { error: "Invalid credentials" };
  }

  return {};
}

function LoginFields() {
  const { pending } = useFormStatus();

  return (
    <fieldset disabled={pending}>
      <div>
        <label htmlFor="email">Email</label>
        <input id="email" name="email" type="email" required />
      </div>
      <div>
        <label htmlFor="password">Password</label>
        <input id="password" name="password" type="password" required />
      </div>
    </fieldset>
  );
}

function LoginButton() {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? "Signing in..." : "Sign In"}
    </button>
  );
}

export function LoginForm() {
  const [state, formAction] = useActionState(loginAction, {});

  return (
    <form action={formAction}>
      <LoginFields />
      <LoginButton />
      {state.error && (
        <p className="text-red-500" role="alert">{state.error}</p>
      )}
    </form>
  );
}
```

---

## Multiple Forms on a Page

`useFormStatus` only reads the status of the **nearest parent** `<form>`. Multiple forms work independently:

```tsx
function Page() {
  return (
    <div>
      {/* Each form has its own independent status */}
      <form action={subscribeAction}>
        <input name="email" />
        <SubmitButton>Subscribe</SubmitButton>
      </form>

      <form action={feedbackAction}>
        <textarea name="feedback" />
        <SubmitButton>Send Feedback</SubmitButton>
      </form>
    </div>
  );
}
```

> [!note]
> Submitting one form will only set `pending = true` for the `SubmitButton` inside **that** form. The other form's button remains unaffected.

---

## `useFormStatus` vs `isPending` from `useActionState`

| Aspect | `useFormStatus` | `useActionState` `isPending` |
|---|---|---|
| Where to use | Child component of `<form>` | Same component that creates the action |
| Scope | Reads nearest parent `<form>` | Tied to a specific action |
| Access to FormData | Yes (`data` property) | No |
| HTTP method info | Yes (`method` property) | No |
| Works with non-action forms | No | N/A |

> [!tip]
> Use `useFormStatus` when building **reusable** form components (submit buttons, loading overlays). Use `useActionState`'s `isPending` when you need loading state in the **same component** that defines the form.

---

## Key Takeaways

- `useFormStatus` gives `{ pending, data, method, action }` for the nearest parent `<form>`
- **Must** be called from a **child component** rendered inside a `<form>` — not the form component itself
- Perfect for building reusable `SubmitButton`, `FormFields`, `LoadingOverlay` components
- Use `<fieldset disabled={pending}>` to disable all inputs during submission
- Each form on the page tracks its own status independently
- Combine with `useActionState` for full form state + pending state management
