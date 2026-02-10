# CSS Positioning

## Overview

The `position` property determines **how an element is placed** in the document. It controls whether an element follows the normal document flow or is removed from it.

| Value      | In Flow? | Positioned Relative To           | Creates Stacking Context? |
| ---------- | -------- | -------------------------------- | ------------------------- |
| `static`   | ✅ Yes   | Normal flow (default)            | No                        |
| `relative` | ✅ Yes   | Its normal position              | Yes (if z-index set)      |
| `absolute` | ❌ No    | Nearest positioned ancestor      | Yes (if z-index set)      |
| `fixed`    | ❌ No    | Viewport                         | Yes (always)              |
| `sticky`   | ✅ Yes   | Normal flow → viewport threshold | Yes (always)              |

---

## `position: static` (Default)

```css
.element {
  position: static;
  /* top, right, bottom, left, z-index have NO effect */
}
```

- Default for all elements
- Element follows normal document flow
- `top`, `right`, `bottom`, `left`, `z-index` are **ignored**
- Not considered a "positioned" element

---

## `position: relative`

```css
.element {
  position: relative;
  top: 20px; /* Moves 20px DOWN from its natural position */
  left: 30px; /* Moves 30px RIGHT from its natural position */
}
```

- Element stays **in the normal flow** — its original space is preserved
- Offset from its **own normal position** using `top`, `left`, `bottom`, `right`
- Creates a **containing block** for absolutely positioned children
- Creates a stacking context when `z-index` is set

> [!tip] Common Use
> `position: relative` is most often used **without any offset** — just to establish a containing block for absolutely positioned children.

```css
/* Parent wrapper for absolute children */
.card {
  position: relative; /* No offset — just a containing block */
}
.card .badge {
  position: absolute;
  top: -8px;
  right: -8px;
}
```

---

## `position: absolute`

```css
.parent {
  position: relative; /* Containing block */
}
.child {
  position: absolute;
  top: 0;
  right: 0;
  /* Positioned relative to .parent */
}
```

- **Removed from normal flow** — other elements ignore it (no space reserved)
- Positioned relative to the **nearest positioned ancestor** (any ancestor with `position` other than `static`)
- If no positioned ancestor exists, positions relative to the **initial containing block** (usually `<html>`)
- Shrinks to fit content unless width/height specified

### Centering with Absolute

```css
/* Centering technique */
.centered {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

/* Alternative: inset + margin auto */
.centered-alt {
  position: absolute;
  inset: 0; /* top:0 right:0 bottom:0 left:0 */
  margin: auto;
  width: 200px;
  height: 100px;
}
```

### Stretching with Absolute

```css
/* Full-size overlay */
.overlay {
  position: absolute;
  inset: 0; /* Stretches to fill positioned parent */
  background: rgba(0, 0, 0, 0.5);
}
```

---

## `position: fixed`

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: white;
}
```

- **Removed from normal flow**
- Positioned relative to the **viewport** (browser window)
- Stays in place during scrolling
- Always creates a stacking context

> [!warning] Fixed Gotcha
> If any ancestor has `transform`, `filter`, `perspective`, or `will-change` set, `position: fixed` becomes relative to **that ancestor** instead of the viewport. This is a common source of bugs!

```css
/* This breaks fixed positioning of children! */
.parent {
  transform: translateZ(0); /* or any transform */
}
.parent .fixed-child {
  position: fixed; /* Now relative to .parent, NOT viewport! */
}
```

---

## `position: sticky`

```css
.section-header {
  position: sticky;
  top: 0; /* Sticks when scrolled to top of viewport */
  background: white;
  z-index: 10;
}
```

- **Stays in normal flow** until it reaches the specified threshold
- Then behaves like `fixed` within its **scrolling container**
- Requires at least one threshold: `top`, `bottom`, `left`, or `right`
- Stops sticking when it reaches the end of its parent

### Sticky Requirements

1. Must have a threshold value (`top`, `bottom`, `left`, `right`)
2. Parent must have a scrollable area (sticky element can't be taller than viewport)
3. Parent must **not** have `overflow: hidden` or `overflow: auto` (this creates a new scroll container)

```css
/* Sticky sidebar */
.sidebar {
  position: sticky;
  top: 80px; /* Sticks 80px from top (below navbar) */
  height: fit-content;
  align-self: start; /* Important in flex/grid layouts */
}

/* Sticky table header */
.table th {
  position: sticky;
  top: 0;
  background: white;
  z-index: 1;
}
```

> [!warning] Common Sticky Pitfalls
>
> - Parent has `overflow: hidden/auto/scroll` → creates new scroll container, sticky won't work as expected
> - No `top`/`bottom` threshold set → nothing happens
> - Parent is exactly the height of the sticky element → nothing to stick to

---

## Containing Block Reference

| Position   | Containing Block                                                          |
| ---------- | ------------------------------------------------------------------------- |
| `static`   | Nearest block-level ancestor                                              |
| `relative` | Nearest block-level ancestor (same as static)                             |
| `absolute` | Nearest ancestor with `position` ≠ `static` (or initial containing block) |
| `fixed`    | Viewport (unless ancestor has transform/filter/perspective)               |
| `sticky`   | Nearest scrolling ancestor                                                |

---

## `inset` Shorthand

```css
/* Longhand */
.element {
  top: 10px;
  right: 20px;
  bottom: 10px;
  left: 20px;
}

/* Shorthand — same order as margin/padding */
.element {
  inset: 10px 20px; /* top/bottom: 10px, left/right: 20px */
}

/* All sides */
.element {
  inset: 0; /* top:0 right:0 bottom:0 left:0 */
}

/* Four values */
.element {
  inset: 10px 20px 30px 40px; /* top right bottom left */
}
```

---

## Practical Examples

### Notification Badge

```css
.avatar-wrapper {
  position: relative;
  display: inline-block;
}

.avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
}

.badge {
  position: absolute;
  top: -4px;
  right: -4px;
  width: 18px;
  height: 18px;
  background: red;
  color: white;
  border-radius: 50%;
  font-size: 11px;
  display: flex;
  align-items: center;
  justify-content: center;
}
```

### Fixed Header with Sticky Sub-nav

```css
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 60px;
  z-index: 100;
  background: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.sub-nav {
  position: sticky;
  top: 60px; /* Below the fixed header */
  z-index: 50;
  background: #f7f7f7;
}

body {
  padding-top: 60px; /* Offset for fixed header */
}
```

### Modal Overlay

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}

.modal-content {
  position: relative; /* For close button positioning */
  background: white;
  padding: 32px;
  border-radius: 12px;
  max-width: 500px;
  width: 90%;
}

.modal-close {
  position: absolute;
  top: 12px;
  right: 12px;
}
```

### Tooltip

```css
.tooltip-wrapper {
  position: relative;
  display: inline-block;
}

.tooltip {
  position: absolute;
  bottom: calc(100% + 8px); /* Above the element + gap */
  left: 50%;
  transform: translateX(-50%);
  background: #333;
  color: white;
  padding: 6px 12px;
  border-radius: 4px;
  white-space: nowrap;
  font-size: 14px;
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.2s;
}

.tooltip-wrapper:hover .tooltip {
  opacity: 1;
}
```

---

## Interview Q&A

### Q1: What's the difference between `absolute` and `fixed` positioning?

> **A:** Both are removed from normal flow. `absolute` is positioned relative to the **nearest positioned ancestor** (an ancestor with position ≠ static). `fixed` is positioned relative to the **viewport** and stays in place during scrolling. Exception: if a fixed element's ancestor has `transform`, `filter`, or `perspective`, fixed becomes relative to that ancestor.

### Q2: How does `position: sticky` work?

> **A:** It's a hybrid: the element stays in normal flow (like relative) until it reaches a specified threshold (e.g., `top: 0`), then it "sticks" like a fixed element within its scroll container. It unsticks when it reaches the boundary of its parent container. Requires a threshold value and a scrollable parent.

### Q3: What is a containing block?

> **A:** The containing block is the reference box used to calculate an element's position and size. For `static`/`relative`, it's the content area of the nearest block ancestor. For `absolute`, it's the padding edge of the nearest positioned ancestor. For `fixed`, it's the viewport (with caveats for transformed ancestors).

### Q4: What creates a new stacking context?

> **A:** The main triggers are: `position: relative/absolute` with `z-index` set, `position: fixed/sticky`, `opacity < 1`, `transform`, `filter`, `will-change`, `isolation: isolate`, `mix-blend-mode`, and several others.

### Q5: How would you center an element with absolute positioning?

> **A:** Two common techniques:
>
> 1. `top: 50%; left: 50%; transform: translate(-50%, -50%)`
> 2. `inset: 0; margin: auto; width: ...; height: ...;`

---

## Key Takeaways

> [!note] Quick Reference
>
> - `static` = default, no positioning
> - `relative` = offset from self, mostly used as containing block for absolute children
> - `absolute` = removed from flow, relative to positioned ancestor
> - `fixed` = removed from flow, relative to viewport (careful with transformed ancestors)
> - `sticky` = relative until threshold, then fixed within parent
> - Use `inset: 0` as shorthand for `top:0; right:0; bottom:0; left:0`
