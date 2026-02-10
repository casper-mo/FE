# Headless Component Pattern

## Overview

**Headless components** provide behavior, state management, and accessibility — but **zero styling or markup**. You bring your own UI. This separates **what a component does** from **how it looks**.

---

## What Does "Headless" Mean?

```tsx
// Traditional component — logic + styles bundled together
<DatePicker theme="blue" variant="rounded" />

// Headless component — only logic, you provide the UI
<DatePicker>
  {({ selectedDate, selectDate, nextMonth, prevMonth, days }) => (
    <div className="my-custom-calendar">
      {/* Complete control over markup and styling */}
      <button onClick={prevMonth}>←</button>
      <span>{selectedDate.toLocaleDateString()}</span>
      <button onClick={nextMonth}>→</button>
      <div className="grid">
        {days.map((day) => (
          <button key={day.date} onClick={() => selectDate(day.date)}>
            {day.label}
          </button>
        ))}
      </div>
    </div>
  )}
</DatePicker>
```

> [!tip] The Key Benefit
> You get **battle-tested logic and accessibility** without being locked into someone else's design system. Style it however you want — Tailwind, CSS Modules, styled-components, anything.

---

## Radix UI

[Radix](https://www.radix-ui.com/) provides **unstyled, accessible** UI primitives. It handles keyboard navigation, focus management, screen reader support, and state — you handle the look.

### Installation

```bash
npm install @radix-ui/react-dialog
npm install @radix-ui/react-dropdown-menu
npm install @radix-ui/react-tabs
npm install @radix-ui/react-accordion
```

### Example: Dialog (Modal)

```tsx
import * as Dialog from "@radix-ui/react-dialog";

function ConfirmDialog() {
  return (
    <Dialog.Root>
      <Dialog.Trigger asChild>
        <button className="btn-primary">Delete Account</button>
      </Dialog.Trigger>

      <Dialog.Portal>
        <Dialog.Overlay className="fixed inset-0 bg-black/50 animate-fade-in" />
        <Dialog.Content className="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-white rounded-lg p-6 shadow-xl w-[400px]">
          <Dialog.Title className="text-lg font-bold">
            Are you sure?
          </Dialog.Title>
          <Dialog.Description className="text-gray-600 mt-2">
            This action cannot be undone. Your account will be permanently deleted.
          </Dialog.Description>

          <div className="flex justify-end gap-3 mt-6">
            <Dialog.Close asChild>
              <button className="btn-secondary">Cancel</button>
            </Dialog.Close>
            <Dialog.Close asChild>
              <button className="btn-danger" onClick={handleDelete}>
                Delete
              </button>
            </Dialog.Close>
          </div>

          <Dialog.Close asChild>
            <button className="absolute top-3 right-3" aria-label="Close">
              ✕
            </button>
          </Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

### Example: Dropdown Menu

```tsx
import * as DropdownMenu from "@radix-ui/react-dropdown-menu";

function UserMenu() {
  return (
    <DropdownMenu.Root>
      <DropdownMenu.Trigger asChild>
        <button className="flex items-center gap-2 px-3 py-2 rounded-lg hover:bg-gray-100">
          <Avatar src={user.avatar} />
          <span>{user.name}</span>
        </button>
      </DropdownMenu.Trigger>

      <DropdownMenu.Portal>
        <DropdownMenu.Content
          className="bg-white rounded-lg shadow-lg p-1 min-w-[200px]"
          sideOffset={5}
        >
          <DropdownMenu.Item className="px-3 py-2 rounded hover:bg-blue-50 cursor-pointer outline-none">
            Profile
          </DropdownMenu.Item>
          <DropdownMenu.Item className="px-3 py-2 rounded hover:bg-blue-50 cursor-pointer outline-none">
            Settings
          </DropdownMenu.Item>

          <DropdownMenu.Separator className="h-px bg-gray-200 my-1" />

          <DropdownMenu.Item className="px-3 py-2 rounded hover:bg-red-50 text-red-600 cursor-pointer outline-none">
            Sign Out
          </DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu.Portal>
    </DropdownMenu.Root>
  );
}
```

### What Radix Handles for You

| Concern | Handled by Radix |
|---|---|
| **Keyboard navigation** | Arrow keys, Enter, Escape, Tab |
| **Focus management** | Focus trapping in modals, return focus on close |
| **Screen readers** | ARIA roles, labels, descriptions |
| **Portal rendering** | Renders overlays outside the DOM tree |
| **Animations** | Open/close states via `data-state` attribute |
| **Collision detection** | Repositions popovers to stay in viewport |

---

## Headless UI (Tailwind Labs)

[Headless UI](https://headlessui.com/) is built by the Tailwind team — headless components designed to pair with Tailwind CSS.

### Installation

```bash
npm install @headlessui/react
```

### Example: Listbox (Select)

```tsx
import { Listbox, ListboxButton, ListboxOption, ListboxOptions } from "@headlessui/react";
import { useState } from "react";

const people = [
  { id: 1, name: "Wade Cooper" },
  { id: 2, name: "Arlene Mccoy" },
  { id: 3, name: "Devon Webb" },
];

function PeopleSelect() {
  const [selected, setSelected] = useState(people[0]);

  return (
    <Listbox value={selected} onChange={setSelected}>
      <ListboxButton className="relative w-full rounded-lg bg-white py-2 pl-3 pr-10 text-left border">
        {selected.name}
      </ListboxButton>

      <ListboxOptions className="absolute mt-1 max-h-60 w-full overflow-auto rounded-md bg-white py-1 shadow-lg">
        {people.map((person) => (
          <ListboxOption
            key={person.id}
            value={person}
            className={({ active }) =>
              `cursor-pointer select-none px-4 py-2 ${active ? "bg-blue-100" : ""}`
            }
          >
            {({ selected }) => (
              <span className={selected ? "font-bold" : ""}>
                {person.name}
              </span>
            )}
          </ListboxOption>
        ))}
      </ListboxOptions>
    </Listbox>
  );
}
```

### Example: Disclosure (Accordion)

```tsx
import { Disclosure, DisclosureButton, DisclosurePanel } from "@headlessui/react";

function FAQ() {
  return (
    <div className="space-y-2">
      <Disclosure>
        <DisclosureButton className="flex w-full justify-between rounded-lg bg-gray-100 px-4 py-2 text-left font-medium hover:bg-gray-200">
          What is your refund policy?
        </DisclosureButton>
        <DisclosurePanel className="px-4 py-2 text-gray-600">
          We offer a full refund within 30 days of purchase.
        </DisclosurePanel>
      </Disclosure>

      <Disclosure>
        <DisclosureButton className="flex w-full justify-between rounded-lg bg-gray-100 px-4 py-2 text-left font-medium hover:bg-gray-200">
          Do you offer support?
        </DisclosureButton>
        <DisclosurePanel className="px-4 py-2 text-gray-600">
          Yes, we offer 24/7 email support and live chat during business hours.
        </DisclosurePanel>
      </Disclosure>
    </div>
  );
}
```

---

## Building Your Own Headless Component

### Example: Headless Toggle

```tsx
interface UseToggleReturn {
  isOn: boolean;
  toggle: () => void;
  setOn: () => void;
  setOff: () => void;
  getToggleProps: (props?: any) => object;
  getLabelProps: (props?: any) => object;
}

function useToggle(initialOn = false): UseToggleReturn {
  const [isOn, setIsOn] = useState(initialOn);
  const id = useId();

  const toggle = useCallback(() => setIsOn((v) => !v), []);
  const setOn = useCallback(() => setIsOn(true), []);
  const setOff = useCallback(() => setIsOn(false), []);

  const getToggleProps = useCallback(
    (props: any = {}) => ({
      ...props,
      role: "switch",
      "aria-checked": isOn,
      "aria-labelledby": `${id}-label`,
      id: `${id}-toggle`,
      onClick: (...args: any[]) => {
        props.onClick?.(...args);
        toggle();
      },
      onKeyDown: (e: React.KeyboardEvent) => {
        props.onKeyDown?.(e);
        if (e.key === " " || e.key === "Enter") {
          e.preventDefault();
          toggle();
        }
      },
      tabIndex: 0,
    }),
    [isOn, toggle, id]
  );

  const getLabelProps = useCallback(
    (props: any = {}) => ({
      ...props,
      id: `${id}-label`,
      htmlFor: `${id}-toggle`,
    }),
    [id]
  );

  return { isOn, toggle, setOn, setOff, getToggleProps, getLabelProps };
}
```

### Usage — Fully Custom UI

```tsx
// As a switch
function DarkModeToggle() {
  const { isOn, getToggleProps, getLabelProps } = useToggle(false);

  return (
    <div className="flex items-center gap-3">
      <label {...getLabelProps()}>Dark Mode</label>
      <div
        {...getToggleProps()}
        className={`w-12 h-6 rounded-full cursor-pointer transition-colors ${
          isOn ? "bg-blue-600" : "bg-gray-300"
        }`}
      >
        <div
          className={`w-5 h-5 bg-white rounded-full shadow transform transition-transform ${
            isOn ? "translate-x-6" : "translate-x-0.5"
          } mt-0.5`}
        />
      </div>
    </div>
  );
}

// As a checkbox-like UI
function NotificationToggle() {
  const { isOn, getToggleProps, getLabelProps } = useToggle(true);

  return (
    <button
      {...getToggleProps()}
      className={`px-4 py-2 rounded ${
        isOn ? "bg-green-500 text-white" : "bg-gray-200 text-gray-700"
      }`}
    >
      <span {...getLabelProps()}>
        Notifications {isOn ? "ON" : "OFF"}
      </span>
    </button>
  );
}
```

---

## Accessibility Benefits

> [!tip] Why Headless Components Are Accessibility Winners
> Building accessible UI is **hard**. Headless components encode hundreds of hours of accessibility engineering into reusable primitives:
> - Correct ARIA roles and attributes
> - Keyboard navigation (arrow keys, Escape, Tab, Enter)
> - Focus trapping (modals)
> - Screen reader announcements
> - Touch device support

Without headless components, you'd need to implement all of this yourself for every dropdown, dialog, and tab component.

---

## Radix vs Headless UI

| Feature | Radix UI | Headless UI |
|---|---|---|
| Components | 28+ primitives | 10 components |
| Styling approach | Any (data-attributes for states) | Any (render props for states) |
| Animation support | CSS & JS (data-state) | Transition component |
| Bundle size | Per-component packages | Single package |
| Maintainer | Radix team | Tailwind Labs |
| TypeScript | Full | Full |

---

## Key Takeaways

1. Headless components separate **behavior + accessibility** from **visual design**
2. **Radix UI** is the most comprehensive — 28+ primitives with excellent accessibility
3. **Headless UI** is simpler, pairs well with Tailwind, fewer components
4. To build your own: use hooks for logic, return **prop getters** (`getToggleProps`)
5. The **`asChild` pattern** (Radix) lets you use your own elements instead of wrapping in extra divs
6. Headless components give you **production-grade accessibility for free**
7. Best for: design systems, custom-branded UIs, bridging logic and custom styling
