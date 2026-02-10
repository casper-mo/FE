# Focus Trapping in Modals and Dialogs

## Why Focus Trapping?

When a modal opens, keyboard users should only be able to Tab through elements **inside the modal** — not behind it. Without focus trapping, users Tab into invisible content behind the overlay, creating a confusing experience.

> [!tip] Three Requirements
>
> 1. **Trap focus** inside the modal when open.
> 2. **Return focus** to the trigger element when the modal closes.
> 3. **Close on Escape** key press.

---

## The Native `<dialog>` Element

The `<dialog>` element provides **built-in focus trapping** and accessibility:

```tsx
import { useRef, useEffect } from "react";

interface DialogProps {
  open: boolean;
  onClose: () => void;
  title: string;
  children: React.ReactNode;
}

function Dialog({ open, onClose, title, children }: DialogProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dialog = dialogRef.current;
    if (!dialog) return;

    if (open) {
      dialog.showModal(); // Opens as modal — automatically traps focus!
    } else {
      dialog.close();
    }
  }, [open]);

  return (
    <dialog
      ref={dialogRef}
      onClose={onClose} // Fired on Escape or .close()
      className="rounded-xl p-0 shadow-xl backdrop:bg-black/50 backdrop:backdrop-blur-sm max-w-md w-full"
    >
      <div className="p-6">
        <h2 className="text-lg font-semibold">{title}</h2>
        <div className="mt-4">{children}</div>
        <div className="mt-6 flex justify-end gap-3">
          <button
            onClick={onClose}
            className="rounded-lg border px-4 py-2 text-sm hover:bg-gray-50"
          >
            Cancel
          </button>
          <button
            onClick={onClose}
            className="rounded-lg bg-blue-600 px-4 py-2 text-sm text-white hover:bg-blue-700"
          >
            Confirm
          </button>
        </div>
      </div>
    </dialog>
  );
}
```

What `<dialog>.showModal()` gives you **for free**:

```markdown
✅ Focus trapped inside dialog
✅ Escape key closes it
✅ `::backdrop` pseudo-element for overlay  
✅ `aria-modal="true"` automatically
✅ `role="dialog"` automatically
✅ Inert background (content behind is not interactive)
✅ Top layer rendering (above all other content)
```

> [!tip] Prefer `<dialog>` When You Can
> The native `<dialog>` element handles focus trapping, Escape key, backdrop, and inert background natively. It works in all modern browsers. Use it as your first choice.

---

## Returning Focus

When the dialog closes, focus must return to the element that opened it:

```tsx
function useDialog() {
  const [isOpen, setIsOpen] = useState(false);
  const triggerRef = useRef<HTMLButtonElement>(null);

  const openDialog = () => {
    setIsOpen(true);
  };

  const closeDialog = () => {
    setIsOpen(false);
    // Return focus to the trigger element
    requestAnimationFrame(() => {
      triggerRef.current?.focus();
    });
  };

  return { isOpen, openDialog, closeDialog, triggerRef };
}

function App() {
  const { isOpen, openDialog, closeDialog, triggerRef } = useDialog();

  return (
    <>
      <button ref={triggerRef} onClick={openDialog}>
        Open Settings
      </button>
      <Dialog open={isOpen} onClose={closeDialog} title="Settings">
        <p>Settings content here...</p>
      </Dialog>
    </>
  );
}
```

> [!warning] Focus Return Is Critical
> If focus isn't returned, keyboard users lose their position on the page after closing a modal. They'd have to Tab from the beginning to get back to where they were.

---

## Custom Focus Trap (When `<dialog>` Isn't Enough)

```tsx
import { useRef, useEffect, useCallback } from "react";

function useFocusTrap(isActive: boolean) {
  const containerRef = useRef<HTMLDivElement>(null);

  const getFocusableElements = useCallback(() => {
    if (!containerRef.current) return [];
    const elements = containerRef.current.querySelectorAll<HTMLElement>(
      'a[href], button:not([disabled]), input:not([disabled]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])',
    );
    return Array.from(elements);
  }, []);

  useEffect(() => {
    if (!isActive) return;

    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key !== "Tab") return;

      const focusable = getFocusableElements();
      if (focusable.length === 0) return;

      const first = focusable[0];
      const last = focusable[focusable.length - 1];

      if (e.shiftKey) {
        // Shift+Tab: if on first element, wrap to last
        if (document.activeElement === first) {
          e.preventDefault();
          last.focus();
        }
      } else {
        // Tab: if on last element, wrap to first
        if (document.activeElement === last) {
          e.preventDefault();
          first.focus();
        }
      }
    };

    // Focus first focusable element
    const focusable = getFocusableElements();
    if (focusable.length > 0) {
      focusable[0].focus();
    }

    document.addEventListener("keydown", handleKeyDown);
    return () => document.removeEventListener("keydown", handleKeyDown);
  }, [isActive, getFocusableElements]);

  return containerRef;
}
```

Usage:

```tsx
function CustomModal({ isOpen, onClose, children }: ModalProps) {
  const trapRef = useFocusTrap(isOpen);

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 z-50">
      {/* Backdrop */}
      <div
        className="absolute inset-0 bg-black/50"
        onClick={onClose}
        aria-hidden="true"
      />
      {/* Modal content */}
      <div
        ref={trapRef}
        role="dialog"
        aria-modal="true"
        aria-labelledby="modal-title"
        className="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 rounded-xl bg-white p-6 shadow-xl"
        onKeyDown={(e) => {
          if (e.key === "Escape") onClose();
        }}
      >
        {children}
      </div>
    </div>
  );
}
```

---

## Radix Dialog (Recommended Library)

Radix handles all focus management automatically:

```tsx
import * as Dialog from "@radix-ui/react-dialog";

function DeleteConfirmation({ onDelete }: { onDelete: () => void }) {
  return (
    <Dialog.Root>
      <Dialog.Trigger asChild>
        <button className="rounded-lg bg-red-600 px-4 py-2 text-white">
          Delete
        </button>
      </Dialog.Trigger>

      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50 data-[state=open]:animate-fadeIn" />
        <Dialog.Content
          className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 rounded-xl bg-white p-6 shadow-xl max-w-md w-full data-[state=open]:animate-slideUp"
          onOpenAutoFocus={(e) => {
            // Optionally focus a specific element on open
            // e.preventDefault();
            // cancelBtnRef.current?.focus();
          }}
        >
          <Dialog.Title className="text-lg font-semibold">
            Delete this item?
          </Dialog.Title>
          <Dialog.Description className="mt-2 text-sm text-gray-500">
            This action cannot be undone.
          </Dialog.Description>

          <div className="mt-6 flex justify-end gap-3">
            <Dialog.Close asChild>
              <button className="rounded-lg border px-4 py-2 text-sm">
                Cancel
              </button>
            </Dialog.Close>
            <button
              onClick={onDelete}
              className="rounded-lg bg-red-600 px-4 py-2 text-sm text-white"
            >
              Delete
            </button>
          </div>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

Radix Dialog provides:

```markdown
✅ Focus trapped inside when open
✅ Focus returned to trigger on close
✅ Escape closes the dialog
✅ Click outside closes the dialog
✅ Body scroll locked
✅ aria-modal="true" applied
✅ Inert sibling content
✅ onOpenAutoFocus / onCloseAutoFocus hooks
```

---

## The `inert` Attribute

Make background content **non-interactive** when a modal is open:

```tsx
useEffect(() => {
  if (isOpen) {
    // Make main content inert
    document.getElementById("main-content")?.setAttribute("inert", "");
  } else {
    document.getElementById("main-content")?.removeAttribute("inert");
  }
}, [isOpen]);
```

```html
<!-- Everything inside is not focusable, not clickable, not visible to AT -->
<div id="main-content" inert>
  <header>...</header>
  <main>...</main>
</div>

<!-- Modal is outside the inert area -->
<div role="dialog" aria-modal="true">...</div>
```

> [!tip] `inert` vs Focus Trap
> `inert` is a browser-native way to make content non-interactive. Combined with focus trapping in the dialog, it provides the complete modal behavior. Native `<dialog>.showModal()` applies `inert` to siblings automatically.

---

## Key Takeaways

> [!tip] Summary
>
> - Focus must be **trapped** inside modals — users can't Tab to content behind.
> - Focus must **return to the trigger** when the modal closes.
> - **Escape** must close the modal.
> - Use **`<dialog>.showModal()`** for free focus trapping, Escape handling, and backdrop.
> - Use **Radix Dialog** for the best React integration with full accessibility.
> - For custom solutions, use the focus trap hook pattern (track first/last focusable).
> - The `inert` attribute makes background content fully non-interactive.
> - Always include `aria-modal="true"` and `aria-labelledby` on dialog containers.
