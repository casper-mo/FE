# Keyboard Navigation and Focus Management

## Why Keyboard Accessibility Matters

Keyboard users include people with motor disabilities, power users, screen reader users, and anyone with a broken mouse. **If it can't be used with a keyboard, it's not accessible.**

> [!tip] The Rule
> Every interactive element must be **reachable** (via Tab), **operable** (via Enter/Space/Arrows), and have a **visible focus indicator**.

---

## Tab Order

The **tab order** follows the DOM order by default. Interactive HTML elements (`<a>`, `<button>`, `<input>`, `<select>`, `<textarea>`) are naturally focusable.

```html
<!-- Tab order: 1 → 2 → 3 → 4 (follows DOM) -->
<button>First</button>      <!-- 1 -->
<a href="/about">About</a>  <!-- 2 -->
<input type="text" />        <!-- 3 -->
<button>Last</button>        <!-- 4 -->
```

### The `tabIndex` Attribute

| Value | Behavior |
|---|---|
| `tabIndex={0}` | Adds to natural tab order (where it appears in DOM) |
| `tabIndex={-1}` | Focusable programmatically, **not** in tab order |
| `tabIndex={1+}` | ⚠️ Forces order — almost always an anti-pattern |

```tsx
// tabIndex={0} — Make non-interactive element focusable
<div
  role="button"
  tabIndex={0}
  onClick={handleClick}
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      handleClick();
    }
  }}
>
  Custom Button
</div>

// 💡 But seriously, just use <button>
<button onClick={handleClick}>Better Button</button>
```

> [!warning] Never Use tabIndex > 0
> Positive `tabIndex` values create a custom tab order that's nearly impossible to maintain and confuses users. Let the DOM order determine tab sequence.

```tsx
// tabIndex={-1} — Programmatic focus only
function ErrorMessage({ id, message }: { id: string; message: string }) {
  const errorRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (message) {
      errorRef.current?.focus(); // Move focus to error
    }
  }, [message]);

  return (
    <div
      ref={errorRef}
      id={id}
      tabIndex={-1}  // Not in tab order, but focusable via JS
      role="alert"
      className="text-red-600 text-sm"
    >
      {message}
    </div>
  );
}
```

---

## Focus Indicators

```css
/* ❌ BAD: Removing focus outlines */
*:focus {
  outline: none;
}

/* ✅ GOOD: Custom focus indicator */
:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

/* Remove outline for mouse clicks, keep for keyboard */
:focus:not(:focus-visible) {
  outline: none;
}

/* High-contrast focus indicator */
.btn:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.3);
}
```

> [!tip] `:focus-visible`
> `:focus-visible` only activates on keyboard focus (Tab), not mouse clicks. This is the modern replacement for `:focus` — users get indicators when they need them.

---

## Custom Keyboard Interactions

### WAI-ARIA Keyboard Patterns

Different widgets have standardized keyboard interactions:

| Widget | Keys |
|---|---|
| Button | `Enter`, `Space` → activate |
| Link | `Enter` → follow |
| Checkbox | `Space` → toggle |
| Radio group | `Arrow keys` → move selection |
| Tab list | `Arrow keys` → switch tabs |
| Menu | `Arrow keys` → navigate, `Enter` → select, `Escape` → close |
| Dialog | `Escape` → close, `Tab` → cycle within |
| Listbox | `Arrow keys` → navigate, `Enter` → select |

### Tab Panel Implementation

```tsx
import { useState, useRef, useCallback } from 'react';

interface Tab {
  id: string;
  label: string;
  content: React.ReactNode;
}

function Tabs({ tabs }: { tabs: Tab[] }) {
  const [activeIndex, setActiveIndex] = useState(0);
  const tabRefs = useRef<(HTMLButtonElement | null)[]>([]);

  const handleKeyDown = useCallback(
    (e: React.KeyboardEvent) => {
      let newIndex = activeIndex;

      switch (e.key) {
        case 'ArrowRight':
          newIndex = (activeIndex + 1) % tabs.length;
          break;
        case 'ArrowLeft':
          newIndex = (activeIndex - 1 + tabs.length) % tabs.length;
          break;
        case 'Home':
          newIndex = 0;
          break;
        case 'End':
          newIndex = tabs.length - 1;
          break;
        default:
          return;
      }

      e.preventDefault();
      setActiveIndex(newIndex);
      tabRefs.current[newIndex]?.focus();
    },
    [activeIndex, tabs.length]
  );

  return (
    <div>
      <div role="tablist" aria-label="Content tabs" onKeyDown={handleKeyDown}>
        {tabs.map((tab, index) => (
          <button
            key={tab.id}
            ref={(el) => { tabRefs.current[index] = el; }}
            role="tab"
            id={`tab-${tab.id}`}
            aria-selected={index === activeIndex}
            aria-controls={`panel-${tab.id}`}
            tabIndex={index === activeIndex ? 0 : -1}
            onClick={() => setActiveIndex(index)}
            className={`px-4 py-2 text-sm font-medium border-b-2 ${
              index === activeIndex
                ? 'border-blue-600 text-blue-600'
                : 'border-transparent text-gray-500 hover:text-gray-700'
            }`}
          >
            {tab.label}
          </button>
        ))}
      </div>
      {tabs.map((tab, index) => (
        <div
          key={tab.id}
          role="tabpanel"
          id={`panel-${tab.id}`}
          aria-labelledby={`tab-${tab.id}`}
          hidden={index !== activeIndex}
          tabIndex={0}
          className="p-4"
        >
          {tab.content}
        </div>
      ))}
    </div>
  );
}
```

---

## Roving TabIndex Pattern

In composite widgets (tab lists, toolbars, menus), only **one item is in the tab order** at a time. Arrow keys move focus within the group.

```tsx
function Toolbar({ items }: { items: ToolbarItem[] }) {
  const [focusIndex, setFocusIndex] = useState(0);
  const itemRefs = useRef<(HTMLButtonElement | null)[]>([]);

  const handleKeyDown = (e: React.KeyboardEvent, index: number) => {
    let newIndex = index;

    switch (e.key) {
      case 'ArrowRight':
        newIndex = (index + 1) % items.length;
        break;
      case 'ArrowLeft':
        newIndex = (index - 1 + items.length) % items.length;
        break;
      default:
        return;
    }

    e.preventDefault();
    setFocusIndex(newIndex);
    itemRefs.current[newIndex]?.focus();
  };

  return (
    <div role="toolbar" aria-label="Formatting options">
      {items.map((item, index) => (
        <button
          key={item.id}
          ref={(el) => { itemRefs.current[index] = el; }}
          tabIndex={index === focusIndex ? 0 : -1}
          onKeyDown={(e) => handleKeyDown(e, index)}
          onClick={item.action}
          aria-label={item.label}
          aria-pressed={item.active}
        >
          {item.icon}
        </button>
      ))}
    </div>
  );
}
```

```
Tab order:
  [Previous element] → [Active toolbar item] → [Next element]
                              ↑
                     Arrow keys move within toolbar
```

---

## Focus Management After Route Changes

```tsx
// Focus main content after navigation (Next.js)
'use client';

import { usePathname } from 'next/navigation';
import { useEffect, useRef } from 'react';

export function MainContent({ children }: { children: React.ReactNode }) {
  const ref = useRef<HTMLElement>(null);
  const pathname = usePathname();

  useEffect(() => {
    // Focus main content on route change
    ref.current?.focus();
  }, [pathname]);

  return (
    <main ref={ref} tabIndex={-1} className="outline-none">
      {children}
    </main>
  );
}
```

---

## Key Takeaways

> [!tip] Summary
> - Every interactive element must be **reachable by Tab** and **operable by keyboard**.
> - Use `:focus-visible` for focus indicators — shows on keyboard, not mouse.
> - `tabIndex={0}` adds to tab order, `tabIndex={-1}` is programmatic focus only, **never use positive values**.
> - **Roving tabIndex**: In groups (tabs, toolbars), one item in tab order, arrows move within.
> - Manage focus after route changes, error states, and modal open/close.
> - Follow WAI-ARIA keyboard patterns for standard widgets.
