# z-index and Stacking Context

## What is a Stacking Context?

A stacking context is a **three-dimensional conceptualization** of HTML elements along an imaginary z-axis. Elements within the same stacking context are stacked according to specific rules. Crucially, `z-index` only competes within the **same** stacking context.

```
       Screen
        ↑ z-axis (toward viewer)
        │
        │   ┌─────────┐ z-index: 3
        │   │ Element  │
        │ ┌─┼─────────┼─┐ z-index: 2
        │ │ │         │ │
        │ │ └─────────┘ │
        │ │   Element   │
      ┌─┼─┼─────────────┼─┐ z-index: 1
      │ │ │             │ │
      │ │ └─────────────┘ │
      │ │     Element     │
      │ └─────────────────┘
      │     Background
      └───────────────────── z-index: 0 (or auto)
```

---

## Stacking Order Within a Context

From **back to front** (painter's algorithm):

1. Background and borders of the stacking context element
2. Child stacking contexts with **negative** `z-index` (e.g., -1)
3. Non-positioned, non-floated block elements (normal flow)
4. Floated elements
5. Inline elements
6. Positioned elements with `z-index: auto` or `z-index: 0`
7. Child stacking contexts with **positive** `z-index` (e.g., 1, 2, 999)

```css
/* Stacking order without z-index */
/* Later in DOM = on top (when same stacking order) */
```

---

## What Creates a Stacking Context?

| Trigger                                  | Example                                    |
| ---------------------------------------- | ------------------------------------------ |
| Root element (`<html>`)                  | Always                                     |
| `position` + `z-index` (not auto)        | `position: relative; z-index: 1;`         |
| `position: fixed` or `sticky`           | Always creates one                         |
| `opacity` less than 1                    | `opacity: 0.99`                            |
| `transform` (any value except none)     | `transform: translateZ(0)`                 |
| `filter` (any value except none)        | `filter: blur(0)`                          |
| `perspective` (any value except none)   | `perspective: 1px`                         |
| `clip-path` (any value except none)     | `clip-path: circle(50%)`                   |
| `mask` / `mask-image`                   | `mask: url(#mask)`                         |
| `mix-blend-mode` (not normal)           | `mix-blend-mode: multiply`                 |
| `isolation: isolate`                    | Explicitly creates one                     |
| `will-change` (transform, opacity, etc.)| `will-change: transform`                   |
| `contain: layout` or `contain: paint`   | `contain: layout paint`                    |
| CSS `@container` with size containment  | `container-type: inline-size`              |

> [!warning] Surprise Stacking Contexts
> Adding `opacity: 0.99`, `transform: translateZ(0)`, or `filter: blur(0)` creates a **new stacking context**. This can unexpectedly trap child z-indexes inside.

---

## Why `z-index: 9999` Doesn't Work

The most common stacking bug: setting `z-index: 9999` but the element is still behind something.

### The Cause

`z-index` only competes within its **stacking context**. If the element's parent (or ancestor) creates a stacking context with a lower `z-index` than a sibling, no amount of `z-index` on the child will escape.

```html
<div class="parent-a" style="position: relative; z-index: 1;">
  <div class="child" style="position: relative; z-index: 9999;">
    I'm trapped! My z-index only works inside parent-a
  </div>
</div>

<div class="parent-b" style="position: relative; z-index: 2;">
  I appear ABOVE child z-index: 9999 because parent-b (z-index:2)
  beats parent-a (z-index:1)
</div>
```

```
Stacking context tree:
root (html)
├── parent-a (z-index: 1)    ← context boundary
│   └── child (z-index: 9999) ← trapped inside parent-a
└── parent-b (z-index: 2)    ← beats parent-a at root level
```

> [!tip] Debugging Rule
> When `z-index` doesn't work:
> 1. Check if the element has `position` set (z-index only works on positioned elements)
> 2. Walk **up** the DOM — find which ancestor creates a stacking context
> 3. Compare that ancestor's `z-index` with its siblings
> 4. The fix is often adjusting the **ancestor's** z-index, not the child's

---

## `isolation: isolate`

Creates a new stacking context **without any side effects**. This is the cleanest way to isolate z-index behavior.

```css
/* Problem: card's z-index leaks and conflicts with other components */
.card {
  position: relative;
}

.card__overlay {
  position: absolute;
  z-index: 1;
}

/* Solution: isolate the component */
.card {
  isolation: isolate; /* New stacking context, no visual side effects */
}

/* Now .card__overlay's z-index is contained within .card */
```

### When to Use `isolation: isolate`

```css
/* On component wrappers that use internal z-index */
.modal { isolation: isolate; }
.dropdown { isolation: isolate; }
.tooltip-container { isolation: isolate; }

/* On sections that should not interfere with siblings */
.header { isolation: isolate; }
.footer { isolation: isolate; }
```

> [!tip] `isolation: isolate` is the Safest Option
> Unlike `transform: translateZ(0)` or `opacity: 0.99`, `isolation: isolate` creates a stacking context with **zero visual side effects**. No transform artifacts, no opacity changes, no filter effects.

---

## z-index Strategy

### Layered System

```css
:root {
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-fixed: 300;
  --z-modal-backdrop: 400;
  --z-modal: 500;
  --z-popover: 600;
  --z-tooltip: 700;
  --z-toast: 800;
}

.dropdown { z-index: var(--z-dropdown); }
.sticky-header { z-index: var(--z-sticky); }
.fixed-sidebar { z-index: var(--z-fixed); }
.modal-backdrop { z-index: var(--z-modal-backdrop); }
.modal { z-index: var(--z-modal); }
.tooltip { z-index: var(--z-tooltip); }
.toast { z-index: var(--z-toast); }
```

> [!note] Leave Gaps Between Layers
> Use intervals of 100 (not 1, 2, 3) so you have room to insert layers later without renumbering everything.

---

## Debugging Stacking Issues

### Step-by-Step Debug Process

1. **Check `position`** — `z-index` only works on positioned elements
   ```css
   /* z-index is ignored here */
   .element { z-index: 10; } /* No position! */
   
   /* z-index works */
   .element { position: relative; z-index: 10; }
   ```

2. **Identify stacking contexts** — Chrome DevTools → Layers panel

3. **Walk up the tree** — find which ancestor creates the stacking context

4. **Compare siblings** — the real competition is between stacking context roots

### DevTools Tips

```css
/* Debug: highlight all stacking contexts */
[style*="z-index"],
[style*="transform"],
[style*="opacity"],
[style*="filter"] {
  outline: 2px dashed red !important;
}
```

---

## Practical Examples

### Modal with Backdrop

```css
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: var(--z-modal-backdrop);
}

.modal {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: var(--z-modal);
  background: white;
  border-radius: 12px;
  padding: 32px;
}
```

### Dropdown Below Sticky Header

```css
.header {
  position: sticky;
  top: 0;
  z-index: var(--z-sticky);
  isolation: isolate;
}

.dropdown {
  position: absolute;
  top: 100%;
  z-index: var(--z-dropdown);
}

/* Problem: dropdown appears behind content below header */
/* Fix: dropdown should be a child of header (same stacking context)
   or use a portal pattern */
```

### Overlapping Cards

```css
.card-stack {
  position: relative;
  isolation: isolate; /* Contain z-index to this component */
}

.card-stack .card:nth-child(1) { z-index: 3; transform: rotate(-3deg); }
.card-stack .card:nth-child(2) { z-index: 2; transform: rotate(0deg); }
.card-stack .card:nth-child(3) { z-index: 1; transform: rotate(3deg); }
```

### Negative z-index for Background

```css
.section {
  position: relative;
  isolation: isolate; /* REQUIRED — prevents ::before from going behind everything */
}

.section::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1; /* Behind content but in front of section background */
  background: linear-gradient(135deg, #667eea, #764ba2);
}
```

> [!warning] Negative z-index Without `isolation`
> If the parent doesn't create a stacking context, `z-index: -1` can go behind the parent's background (and even behind the page). Always use `isolation: isolate` on the parent when using negative z-index children.

---

## Interview Q&A

### Q1: Why doesn't my `z-index` work?

> **A:** Most likely causes: (1) The element doesn't have `position` set — `z-index` only works on positioned elements (`relative`, `absolute`, `fixed`, `sticky`). (2) A parent or ancestor creates a stacking context with a lower `z-index` than the competing element's context. `z-index` only competes within the same stacking context. Walk up the DOM to find the ancestor creating the context.

### Q2: What is a stacking context?

> **A:** A stacking context is a group of elements that are stacked together along the z-axis. `z-index` values only compete within the same context. A new stacking context is created by: positioned elements with z-index, `opacity < 1`, `transform`, `filter`, `isolation: isolate`, and several others. The root `<html>` element is always the first stacking context.

### Q3: What is `isolation: isolate` and when should you use it?

> **A:** `isolation: isolate` creates a new stacking context with **zero visual side effects**. Use it on component wrappers that have internal z-index management. This prevents a component's z-indexes from leaking out and conflicting with other components. It's the cleanest way to scope stacking behavior.

### Q4: How does the browser decide stacking order?

> **A:** Within a stacking context, back to front: (1) Background/borders of the context, (2) Negative z-index children, (3) Normal flow block elements, (4) Floats, (5) Inline elements, (6) z-index: auto/0 positioned elements, (7) Positive z-index children. Equal z-index elements are ordered by DOM source order (later = on top).

### Q5: How should teams manage z-index values?

> **A:** Define a z-index scale using CSS variables with named layers and gaps: `--z-dropdown: 100`, `--z-modal: 500`, `--z-tooltip: 700`. Use `isolation: isolate` on components to contain z-index internally. Never use arbitrary large values like 9999. Document the scale in a shared stylesheet.

---

## Key Takeaways

> [!note] Stacking Context Cheat Sheet
> - `z-index` only works on **positioned** elements
> - `z-index` only competes within the **same stacking context**
> - Use `isolation: isolate` to scope z-index (no side effects)
> - Use CSS variables for a z-index scale with gaps (100, 200, 300...)
> - Surprise stacking context creators: `opacity`, `transform`, `filter`
> - Debug by walking **up** the DOM, not looking at the element itself
> - When z-index fails, the fix is usually on an **ancestor**, not the element
