# CSS Box Model

## What is the Box Model?

Every HTML element is represented as a rectangular box. The **CSS Box Model** describes the space an element takes up, consisting of four layers from inside out:

```
┌───────────────────────────────────────────────┐
│                   MARGIN                      │
│  ┌─────────────────────────────────────────┐  │
│  │               BORDER                    │  │
│  │  ┌───────────────────────────────────┐  │  │
│  │  │            PADDING                │  │  │
│  │  │  ┌─────────────────────────────┐  │  │  │
│  │  │  │                             │  │  │  │
│  │  │  │          CONTENT            │  │  │  │
│  │  │  │    (width × height)         │  │  │  │
│  │  │  │                             │  │  │  │
│  │  │  └─────────────────────────────┘  │  │  │
│  │  │                                   │  │  │
│  │  └───────────────────────────────────┘  │  │
│  │                                         │  │
│  └─────────────────────────────────────────┘  │
│                                               │
└───────────────────────────────────────────────┘
```

| Layer     | Description                                         |
| --------- | --------------------------------------------------- |
| Content   | The actual content area (text, images, children)    |
| Padding   | Space between content and border (inside the box)   |
| Border    | Surrounds the padding (visible or invisible)        |
| Margin    | Space outside the border (pushes other elements away) |

---

## `content-box` vs `border-box`

The `box-sizing` property changes **how width and height are calculated**.

### `content-box` (default)

`width` and `height` only apply to the **content area**. Padding and border are **added on top**.

```css
/* Total rendered width = 200 + 20 + 20 + 2 + 2 = 244px */
.box-content {
  box-sizing: content-box; /* default */
  width: 200px;
  padding: 20px;
  border: 2px solid black;
}
```

### `border-box`

`width` and `height` include **content + padding + border**. The content area shrinks.

```css
/* Total rendered width = 200px (content shrinks to 156px) */
.box-border {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 2px solid black;
  /* content area = 200 - 20 - 20 - 2 - 2 = 156px */
}
```

> [!tip] Global Reset with `border-box`
> Almost every modern project uses this reset. It makes sizing predictable:
> ```css
> *, *::before, *::after {
>   box-sizing: border-box;
> }
> ```

| Property        | `content-box` (default)           | `border-box`                         |
| --------------- | --------------------------------- | ------------------------------------ |
| `width` sets    | Content width only                | Content + padding + border           |
| Total width     | width + padding + border          | Exactly `width`                      |
| Predictability  | Hard to predict                   | Intuitive                            |
| Common usage    | Legacy                            | Modern standard                      |

---

## Margin Collapsing

When **vertical margins** of adjacent block-level elements touch, they **collapse** into a single margin equal to the **larger** of the two.

### When Margin Collapsing Happens

1. **Adjacent siblings** — top margin of one meets bottom margin of another
2. **Parent and first/last child** — parent has no border/padding separating it from child's margin
3. **Empty blocks** — top and bottom margins of an empty block collapse into one

```css
/* Adjacent siblings: gap = 30px (not 50px) */
.box-a {
  margin-bottom: 20px;
}
.box-b {
  margin-top: 30px;
}
/* The rendered gap between them = max(20, 30) = 30px */
```

```css
/* Parent-child collapse */
.parent {
  margin-top: 0;
  /* No padding or border at top */
}
.child {
  margin-top: 40px;
  /* This margin "leaks" out of the parent! */
}
```

### How to Prevent Margin Collapsing

| Method                       | Example                                      |
| ---------------------------- | -------------------------------------------- |
| Add `padding` or `border`   | `padding-top: 1px` on parent                |
| Use `overflow: auto/hidden`  | `overflow: hidden` on parent                 |
| Use flexbox or grid          | `display: flex` on parent                    |
| Use `display: flow-root`     | Creates new Block Formatting Context (BFC)   |

```css
/* Fix parent-child collapse with BFC */
.parent {
  display: flow-root; /* creates new BFC */
}
.child {
  margin-top: 40px; /* no longer leaks */
}
```

> [!warning] Margin Collapsing Rules
> - Only **vertical** (block-direction) margins collapse, never horizontal
> - Only happens with **block-level** elements in normal flow
> - Does **not** happen with floated, absolutely positioned, inline-block, flex, or grid items

---

## `outline` vs `border`

```css
.element {
  border: 2px solid blue;    /* Takes up space in box model */
  outline: 2px solid red;    /* Does NOT take up space */
}
```

| Feature         | `border`                          | `outline`                          |
| --------------- | --------------------------------- | ---------------------------------- |
| Box model       | Part of the box (adds to size)    | **Outside** the box (no size impact) |
| Individual sides| `border-top`, `border-left`, etc. | Cannot set individual sides        |
| Border radius   | Follows `border-radius`           | May or may not (browser-dependent) |
| Offset          | N/A                               | `outline-offset` available         |
| Use case        | Visual design                     | Focus indicators, debugging        |

```css
/* Common focus outline pattern */
button:focus-visible {
  outline: 3px solid #4A90D9;
  outline-offset: 2px;
  border-radius: 4px;
}

/* Debug layout helper */
* {
  outline: 1px solid rgba(255, 0, 0, 0.2);
}
```

---

## Practical Examples

### Full Box Model Demonstration

```css
/* Visualizing every layer */
.demo-box {
  /* Content */
  width: 300px;
  height: 200px;

  /* Padding — inside the border */
  padding-top: 20px;
  padding-right: 30px;
  padding-bottom: 20px;
  padding-left: 30px;
  /* shorthand: padding: 20px 30px; */

  /* Border — between padding and margin */
  border: 3px solid #333;
  border-radius: 8px;

  /* Margin — outside the border */
  margin: 20px auto; /* 20px top/bottom, centered horizontally */

  /* Make sizing predictable */
  box-sizing: border-box;

  background-color: #f0f4f8;
  color: #333;
}
```

### Common Patterns

```css
/* Card with consistent spacing */
.card {
  box-sizing: border-box;
  width: 100%;
  max-width: 400px;
  padding: 24px;
  margin: 16px;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  background: white;
}

/* Centered container */
.container {
  box-sizing: border-box;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 16px;
}

/* Full-bleed section ignoring parent padding */
.full-bleed {
  width: 100vw;
  margin-left: calc(-50vw + 50%);
}

/* Negative margin to "pull" elements */
.overlap {
  margin-top: -40px;
  position: relative;
  z-index: 1;
}
```

### Debugging Box Model

```css
/* Quick debug: see all boxes */
* {
  outline: 1px solid red !important;
}

/* Or with different colors per level */
* { outline: 1px solid rgba(255,0,0,.2); }
* * { outline: 1px solid rgba(0,255,0,.2); }
* * * { outline: 1px solid rgba(0,0,255,.2); }
```

---

## Interview Q&A

### Q1: Explain the CSS box model.

> **A:** Every element is a rectangular box consisting of four layers: **content** (innermost — text/images), **padding** (space between content and border), **border** (surrounds padding), and **margin** (outermost space separating adjacent elements). The `box-sizing` property controls whether `width`/`height` applies to just the content (`content-box`, default) or to content + padding + border (`border-box`).

### Q2: What is `box-sizing: border-box` and why use it?

> **A:** With `border-box`, the `width` and `height` you set include padding and border. This makes layouts more predictable — if you set `width: 300px`, the element is exactly 300px wide regardless of padding or border. The universal reset `*, *::before, *::after { box-sizing: border-box; }` is standard in modern CSS.

### Q3: What is margin collapsing? When does it happen?

> **A:** Margin collapsing occurs when vertical margins of block elements merge into a single margin equal to the **larger** value. It happens between: (1) adjacent siblings, (2) parent and first/last child (if no padding/border separates them), and (3) empty blocks. It does **not** occur with horizontal margins, flexbox/grid items, floated or absolutely positioned elements.

### Q4: How do you prevent margin collapsing?

> **A:** Create a new Block Formatting Context (BFC) using `display: flow-root`, `overflow: hidden/auto`, or `display: flex/grid`. Adding any padding or border on the parent between itself and the child also prevents collapse.

### Q5: What is the difference between `border` and `outline`?

> **A:** `border` is part of the box model (affects element size and layout). `outline` is drawn outside the border and does **not** affect layout or size. Outlines cannot be set per-side and don't follow `border-radius` in all browsers. Outlines are commonly used for focus indicators.

### Q6: If an element has `width: 200px`, `padding: 20px`, `border: 5px`, what is the total rendered width?

> **A:** With default `content-box`: total = 200 + 20×2 + 5×2 = **250px**. With `border-box`: total = **200px** (content shrinks to 150px).

---

## Key Takeaways

> [!note] Remember
> - Always use `box-sizing: border-box` globally
> - Margin collapsing only happens **vertically** in normal flow
> - Use `display: flow-root` to create new BFC and prevent margin leaking
> - `outline` doesn't affect layout; `border` does
> - Use DevTools "Computed" tab to inspect the box model visually
