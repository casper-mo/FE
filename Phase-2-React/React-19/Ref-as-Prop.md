# `ref` as a Prop — No More `forwardRef`

## Overview

In React 19, **`ref` is passed as a regular prop** to function components. This eliminates the need for `React.forwardRef()`, which was a common source of boilerplate and confusion.

```tsx
// React 19 — ref is just a prop
function MyInput({ ref, ...props }: { ref?: React.Ref<HTMLInputElement> }) {
  return <input ref={ref} {...props} />;
}
```

> [!note]
> `forwardRef` still works in React 19 (it's not removed), but it's no longer necessary. New code should use ref as a regular prop.

---

## Before and After

### Before (React 18 — with `forwardRef`):

```tsx
import { forwardRef, useRef } from "react";

// Wrapping with forwardRef to accept ref
const FancyInput = forwardRef<
  HTMLInputElement,
  { label: string }
>(function FancyInput({ label }, ref) {
  return (
    <div>
      <label>{label}</label>
      <input ref={ref} className="fancy-input" />
    </div>
  );
});

// Usage
function Form() {
  const inputRef = useRef<HTMLInputElement>(null);

  return (
    <div>
      <FancyInput ref={inputRef} label="Name" />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </div>
  );
}
```

### After (React 19 — ref as prop):

```tsx
import { useRef } from "react";

// No forwardRef wrapper needed!
function FancyInput({
  label,
  ref,
}: {
  label: string;
  ref?: React.Ref<HTMLInputElement>;
}) {
  return (
    <div>
      <label>{label}</label>
      <input ref={ref} className="fancy-input" />
    </div>
  );
}

// Usage (unchanged)
function Form() {
  const inputRef = useRef<HTMLInputElement>(null);

  return (
    <div>
      <FancyInput ref={inputRef} label="Name" />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </div>
  );
}
```

> [!tip]
> The parent usage stays exactly the same — `<MyComponent ref={myRef} />`. Only the component definition changes.

---

## Migration from `forwardRef`

### Step 1: Remove the `forwardRef` wrapper
### Step 2: Move `ref` from the second argument into the props object
### Step 3: Update types

```tsx
// BEFORE
const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  function Button({ children, variant }, ref) {
    return (
      <button ref={ref} className={variant}>
        {children}
      </button>
    );
  }
);

// AFTER
function Button({
  children,
  variant,
  ref,
}: ButtonProps & { ref?: React.Ref<HTMLButtonElement> }) {
  return (
    <button ref={ref} className={variant}>
      {children}
    </button>
  );
}
```

> [!warning]
> If you have many `forwardRef` components, you can migrate incrementally. `forwardRef` is **not deprecated** yet — it still works in React 19. But it will eventually be deprecated in a future version.

---

## Ref Cleanup Functions

React 19 also adds support for **cleanup functions** returned from ref callbacks — similar to how `useEffect` cleanup works:

```tsx
function MeasuredDiv() {
  return (
    <div
      ref={(node) => {
        if (node) {
          // Setup: element is mounted
          const observer = new ResizeObserver((entries) => {
            console.log("Size changed:", entries[0].contentRect);
          });
          observer.observe(node);

          // Cleanup: return a function (new in React 19!)
          return () => {
            observer.disconnect();
          };
        }
      }}
    >
      Resize me
    </div>
  );
}
```

### Before (React 18 — no cleanup):

```tsx
function MeasuredDiv() {
  const observerRef = useRef<ResizeObserver | null>(null);

  return (
    <div
      ref={(node) => {
        // Cleanup old observer
        if (observerRef.current) {
          observerRef.current.disconnect();
        }

        if (node) {
          // Setup new observer
          const observer = new ResizeObserver((entries) => {
            console.log("Size changed:", entries[0].contentRect);
          });
          observer.observe(node);
          observerRef.current = observer;
        }
      }}
    >
      Resize me
    </div>
  );
}
```

### After (React 19 — with cleanup):

```tsx
function MeasuredDiv() {
  return (
    <div
      ref={(node) => {
        const observer = new ResizeObserver((entries) => {
          console.log("Size changed:", entries[0].contentRect);
        });
        observer.observe(node);

        return () => observer.disconnect(); // ✅ Cleanup function
      }}
    >
      Resize me
    </div>
  );
}
```

> [!note]
> The ref callback now receives the DOM node on mount. The returned cleanup function runs when the component unmounts or when the ref changes. This mirrors the `useEffect` pattern.

---

## Practical Example: Focus Management

```tsx
function AutoFocusInput({
  ref,
  autoSelect = false,
  ...props
}: React.ComponentProps<"input"> & {
  ref?: React.Ref<HTMLInputElement>;
  autoSelect?: boolean;
}) {
  return (
    <input
      ref={(node) => {
        // Auto-focus and optionally select text
        if (node) {
          node.focus();
          if (autoSelect) node.select();
        }

        // Forward the ref if provided
        if (typeof ref === "function") {
          ref(node);
        } else if (ref) {
          (ref as React.MutableRefObject<HTMLInputElement | null>).current = node;
        }
      }}
      {...props}
    />
  );
}
```

---

## Practical Example: Imperative Handle (without `forwardRef`)

```tsx
import { useImperativeHandle, useRef } from "react";

interface ModalHandle {
  open: () => void;
  close: () => void;
}

function Modal({
  ref,
  children,
}: {
  ref?: React.Ref<ModalHandle>;
  children: React.ReactNode;
}) {
  const dialogRef = useRef<HTMLDialogElement>(null);

  useImperativeHandle(ref, () => ({
    open() {
      dialogRef.current?.showModal();
    },
    close() {
      dialogRef.current?.close();
    },
  }));

  return <dialog ref={dialogRef}>{children}</dialog>;
}

// Usage
function App() {
  const modalRef = useRef<ModalHandle>(null);

  return (
    <div>
      <button onClick={() => modalRef.current?.open()}>Open Modal</button>
      <Modal ref={modalRef}>
        <h2>Hello!</h2>
        <button onClick={() => modalRef.current?.close()}>Close</button>
      </Modal>
    </div>
  );
}
```

---

## Ref Cleanup with Event Listeners

A common real-world use case — attaching and cleaning up event listeners:

```tsx
function ScrollTracker({ onScroll }: { onScroll: (y: number) => void }) {
  return (
    <div
      ref={(node) => {
        const handler = () => {
          onScroll(node.scrollTop);
        };
        node.addEventListener("scroll", handler);

        return () => {
          node.removeEventListener("scroll", handler);
        };
      }}
      style={{ overflow: "auto", height: 400 }}
    >
      {/* Long content */}
    </div>
  );
}
```

---

## TypeScript Typing

```tsx
// Simple ref prop typing
function TextInput({
  ref,
  ...props
}: React.ComponentProps<"input"> & {
  ref?: React.Ref<HTMLInputElement>;
}) {
  return <input ref={ref} {...props} />;
}

// With custom handle
interface DrawerHandle {
  open: () => void;
  close: () => void;
  toggle: () => void;
}

function Drawer({
  ref,
  children,
}: {
  ref?: React.Ref<DrawerHandle>;
  children: React.ReactNode;
}) {
  // ...
}

// Usage with useRef
const drawerRef = useRef<DrawerHandle>(null);
<Drawer ref={drawerRef}>...</Drawer>;
```

---

## Migration Checklist

- [ ] Identify all `forwardRef` usages in the codebase
- [ ] Remove the `forwardRef` wrapper
- [ ] Move `ref` from the second parameter to the props object
- [ ] Update TypeScript types to include `ref?: React.Ref<T>`
- [ ] Convert ref callback `null` checks to cleanup functions where applicable
- [ ] Test that refs still work correctly in parent components

> [!tip]
> You can use a codemod to automate most of this migration:
> ```bash
> npx @next/codemod@latest react-19/replace-reactdom-render .
> ```
> Or search for `forwardRef` across your codebase and update manually.

---

## `forwardRef` vs Ref-as-Prop Comparison

| Aspect | `forwardRef` (React 18) | Ref as Prop (React 19) |
|---|---|---|
| Boilerplate | Wrapper function needed | None |
| TypeScript | Complex generic typing | Standard prop typing |
| Readability | Extra indentation | Flat, clear |
| `displayName` | Often lost, needs manual set | Naturally preserved |
| DevTools | Shows `ForwardRef(Name)` | Shows actual component name |
| Cleanup | Not supported in ref callbacks | ✅ Return cleanup function |
| Compatibility | React 16.3+ | React 19+ |

---

## Key Takeaways

- React 19 treats `ref` as a **regular prop** — no `forwardRef` wrapper needed
- `forwardRef` still works but is no longer necessary for new code
- Ref callbacks now support **cleanup functions** (return a function to clean up)
- Migration is straightforward: unwrap `forwardRef`, move `ref` to props, update types
- `useImperativeHandle` works the same way, just receives `ref` from props instead
- Ref cleanup functions mirror `useEffect` cleanup — great for observers, event listeners, timers
