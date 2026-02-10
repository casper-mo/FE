# Radix UI Primitives

## What Is Radix UI?

Radix UI provides **unstyled, accessible UI primitives** for building high-quality component libraries. It handles the hard parts — keyboard navigation, focus management, ARIA attributes, screen reader support — so you focus on styling.

> [!tip] Key Philosophy
> Radix gives you **behavior and accessibility**, not opinions about style. You bring your own CSS (Tailwind, CSS Modules, whatever).

---

## Core Concepts

### Compound Component Pattern

Radix uses the **Trigger/Content** composition pattern:

```tsx
import * as Dialog from "@radix-ui/react-dialog";

function ConfirmDialog() {
  return (
    <Dialog.Root>
      {/* Trigger opens the dialog */}
      <Dialog.Trigger asChild>
        <button className="rounded-lg bg-red-600 px-4 py-2 text-white">
          Delete Account
        </button>
      </Dialog.Trigger>

      {/* Portal renders outside the DOM tree */}
      <Dialog.Portal>
        {/* Overlay = backdrop */}
        <Dialog.Overlay className="fixed inset-0 bg-black/50 data-[state=open]:animate-fade-in" />

        {/* Content = the dialog itself */}
        <Dialog.Content className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 rounded-xl bg-white p-6 shadow-xl data-[state=open]:animate-slide-up">
          <Dialog.Title className="text-lg font-semibold">
            Are you sure?
          </Dialog.Title>
          <Dialog.Description className="mt-2 text-sm text-gray-500">
            This action cannot be undone. Your account and all data will be
            permanently deleted.
          </Dialog.Description>

          <div className="mt-6 flex justify-end gap-3">
            <Dialog.Close asChild>
              <button className="rounded-lg border px-4 py-2 text-sm">
                Cancel
              </button>
            </Dialog.Close>
            <button className="rounded-lg bg-red-600 px-4 py-2 text-sm text-white">
              Delete
            </button>
          </div>

          {/* Close button (X) */}
          <Dialog.Close asChild>
            <button className="absolute right-4 top-4" aria-label="Close">
              ✕
            </button>
          </Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

### The `asChild` Pattern

`asChild` merges Radix's behavior onto **your** element instead of rendering its own:

```tsx
import * as Tooltip from '@radix-ui/react-tooltip';

// WITHOUT asChild — Radix renders a <button>
<Tooltip.Trigger>Hover me</Tooltip.Trigger>
// → <button>Hover me</button>

// WITH asChild — Radix merges onto YOUR element
<Tooltip.Trigger asChild>
  <a href="/docs">Documentation</a>
</Tooltip.Trigger>
// → <a href="/docs">Documentation</a>  (with tooltip behavior attached)
```

> [!warning] asChild Rules
> The child of `asChild` must be a **single React element** that forwards refs and spreads props. Fragments, strings, or multiple children won't work.

---

## Dropdown Menu

```tsx
import * as DropdownMenu from "@radix-ui/react-dropdown-menu";
import {
  Settings,
  LogOut,
  User,
  CreditCard,
  ChevronRight,
  Check,
} from "lucide-react";

function UserMenu() {
  const [bookmarks, setBookmarks] = React.useState(true);

  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <button className="flex h-10 w-10 items-center justify-center rounded-full bg-gray-100 hover:bg-gray-200">
          <User size={18} />
        </button>
      </DropdownMenu.Trigger>

      <DropdownMenu.Portal>
        <DropdownMenu.Content
          className="min-w-[200px] rounded-xl border bg-white p-1 shadow-lg"
          sideOffset={8}
          align="end"
        >
          <DropdownMenu.Label className="px-3 py-2 text-xs font-medium text-gray-500">
            My Account
          </DropdownMenu.Label>

          <DropdownMenu.Item className="flex cursor-pointer items-center gap-2 rounded-lg px-3 py-2 text-sm outline-none hover:bg-gray-100 focus:bg-gray-100">
            <User size={16} /> Profile
          </DropdownMenu.Item>

          <DropdownMenu.Item className="flex cursor-pointer items-center gap-2 rounded-lg px-3 py-2 text-sm outline-none hover:bg-gray-100 focus:bg-gray-100">
            <CreditCard size={16} /> Billing
          </DropdownMenu.Item>

          <DropdownMenu.Item className="flex cursor-pointer items-center gap-2 rounded-lg px-3 py-2 text-sm outline-none hover:bg-gray-100 focus:bg-gray-100">
            <Settings size={16} /> Settings
          </DropdownMenu.Item>

          <DropdownMenu.Separator className="my-1 h-px bg-gray-200" />

          {/* Checkbox item */}
          <DropdownMenu.CheckboxItem
            checked={bookmarks}
            onCheckedChange={setBookmarks}
            className="flex cursor-pointer items-center gap-2 rounded-lg px-3 py-2 text-sm outline-none hover:bg-gray-100 focus:bg-gray-100"
          >
            <DropdownMenu.ItemIndicator>
              <Check size={16} />
            </DropdownMenu.ItemIndicator>
            Show Bookmarks
          </DropdownMenu.CheckboxItem>

          <DropdownMenu.Separator className="my-1 h-px bg-gray-200" />

          {/* Sub-menu */}
          <DropdownMenu.Sub>
            <DropdownMenu.SubTrigger className="flex cursor-pointer items-center justify-between rounded-lg px-3 py-2 text-sm outline-none hover:bg-gray-100">
              More Options <ChevronRight size={14} />
            </DropdownMenu.SubTrigger>
            <DropdownMenu.Portal>
              <DropdownMenu.SubContent className="min-w-[160px] rounded-xl border bg-white p-1 shadow-lg">
                <DropdownMenu.Item className="rounded-lg px-3 py-2 text-sm outline-none hover:bg-gray-100">
                  Export Data
                </DropdownMenu.Item>
                <DropdownMenu.Item className="rounded-lg px-3 py-2 text-sm outline-none hover:bg-gray-100">
                  API Keys
                </DropdownMenu.Item>
              </DropdownMenu.SubContent>
            </DropdownMenu.Portal>
          </DropdownMenu.Sub>

          <DropdownMenu.Separator className="my-1 h-px bg-gray-200" />

          <DropdownMenu.Item className="flex cursor-pointer items-center gap-2 rounded-lg px-3 py-2 text-sm text-red-600 outline-none hover:bg-red-50 focus:bg-red-50">
            <LogOut size={16} /> Log out
          </DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

---

## Built-in Accessibility

Every Radix primitive ships with:

| Feature                 | Automatically Handled                                     |
| ----------------------- | --------------------------------------------------------- |
| **ARIA attributes**     | `role`, `aria-expanded`, `aria-haspopup`, `aria-controls` |
| **Keyboard navigation** | Arrow keys, Enter, Space, Escape, Tab                     |
| **Focus management**    | Focus trap in modals, return focus on close               |
| **Screen readers**      | Announcements, live regions                               |
| **Pointer events**      | Click outside to close, hover intent                      |

```tsx
// This dialog automatically:
// ✅ Traps focus inside when open
// ✅ Returns focus to trigger on close
// ✅ Closes on Escape
// ✅ Closes on overlay click
// ✅ Adds aria-modal="true"
// ✅ Locks body scroll
// ✅ Announces title/description to screen readers
<Dialog.Root>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Overlay />
    <Dialog.Content>
      <Dialog.Title>Title</Dialog.Title>
      <Dialog.Description>Description</Dialog.Description>
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>
```

> [!warning] Don't Skip Title/Description
> Omitting `Dialog.Title` or `Dialog.Description` causes accessibility warnings. If you don't want them visible, use `VisuallyHidden` from Radix.

```tsx
import { VisuallyHidden } from "@radix-ui/react-visually-hidden";

<Dialog.Content>
  <VisuallyHidden>
    <Dialog.Title>Settings dialog</Dialog.Title>
  </VisuallyHidden>
  {/* Visual content */}
</Dialog.Content>;
```

---

## Data Attributes for Styling

Radix exposes `data-state` attributes for CSS-based animations:

```css
/* Animate based on open/closed state */
[data-state="open"] {
  animation: fadeIn 0.2s ease-out;
}

[data-state="closed"] {
  animation: fadeOut 0.15s ease-in;
}

/* Dropdown menu positioning */
[data-side="top"] {
  animation: slideDown 0.2s ease;
}
[data-side="bottom"] {
  animation: slideUp 0.2s ease;
}
[data-side="left"] {
  animation: slideRight 0.2s ease;
}
[data-side="right"] {
  animation: slideLeft 0.2s ease;
}

/* Highlighted item */
[data-highlighted] {
  background-color: #f3f4f6;
  outline: none;
}
```

---

## Available Primitives

| Category       | Primitives                                                        |
| -------------- | ----------------------------------------------------------------- |
| **Overlay**    | Dialog, AlertDialog, Sheet, Popover, Tooltip, HoverCard           |
| **Navigation** | NavigationMenu, Menubar, DropdownMenu, ContextMenu                |
| **Form**       | Checkbox, RadioGroup, Select, Slider, Switch, Toggle, ToggleGroup |
| **Layout**     | Accordion, Collapsible, Tabs, ScrollArea, Separator               |
| **Utility**    | Avatar, AspectRatio, Label, Progress, VisuallyHidden              |

---

## Key Takeaways

> [!tip] Summary
>
> - Radix provides **unstyled, accessible primitives** — you bring the CSS.
> - Uses **compound components** (Root/Trigger/Content) for composition.
> - `asChild` merges behavior onto your elements — zero wrapper divs.
> - **All accessibility is built-in**: ARIA, keyboard nav, focus trapping, screen readers.
> - Style with `data-state`, `data-side`, `data-highlighted` CSS selectors.
> - shadcn/ui is built ON TOP of Radix — Radix is the behavior layer.
> - Always include `Title` and `Description` (use `VisuallyHidden` if no visual label).
