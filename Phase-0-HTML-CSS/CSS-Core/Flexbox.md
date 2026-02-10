# CSS Flexbox

## What is Flexbox?

Flexbox (Flexible Box Layout) is a **one-dimensional** layout model for distributing space and aligning items along a single axis (row or column).

```
Main Axis (flex-direction: row) →
┌─────────────────────────────────────────────────┐
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐       │ ↕ Cross Axis
│  │ Item │  │ Item │  │ Item │  │ Item │       │
│  └──────┘  └──────┘  └──────┘  └──────┘       │
└─────────────────────────────────────────────────┘
```

---

## Flex Container Properties

### `display: flex`

```css
.container {
  display: flex;        /* Block-level flex container */
  /* or */
  display: inline-flex; /* Inline-level flex container */
}
```

### `flex-direction`

```css
.container {
  flex-direction: row;            /* → (default) Left to right */
  flex-direction: row-reverse;    /* ← Right to left */
  flex-direction: column;         /* ↓ Top to bottom */
  flex-direction: column-reverse; /* ↑ Bottom to top */
}
```

### `flex-wrap`

```css
.container {
  flex-wrap: nowrap;       /* Default — items squeeze on one line */
  flex-wrap: wrap;         /* Items wrap to next line */
  flex-wrap: wrap-reverse; /* Items wrap upward */
}
```

### `justify-content` (Main Axis Alignment)

```css
.container {
  justify-content: flex-start;    /* |||_____  (default) */
  justify-content: flex-end;      /* _____|||  */
  justify-content: center;        /* __|||__   */
  justify-content: space-between; /* |__|__|   */
  justify-content: space-around;  /* _|__|__|_ */
  justify-content: space-evenly;  /* _|_|_|_|_ */
}
```

### `align-items` (Cross Axis Alignment)

```css
.container {
  align-items: stretch;    /* Default — items stretch to fill */
  align-items: flex-start; /* Items at start of cross axis */
  align-items: flex-end;   /* Items at end of cross axis */
  align-items: center;     /* Items centered on cross axis */
  align-items: baseline;   /* Items aligned by text baseline */
}
```

### `align-content` (Multi-line Cross Axis)

Only applies when there are **multiple lines** (`flex-wrap: wrap`).

```css
.container {
  flex-wrap: wrap;
  align-content: flex-start;
  align-content: flex-end;
  align-content: center;
  align-content: space-between;
  align-content: space-around;
  align-content: stretch; /* default */
}
```

### `gap`

```css
.container {
  gap: 16px;           /* Row and column gap */
  gap: 16px 24px;      /* Row gap, Column gap */
  row-gap: 16px;
  column-gap: 24px;
}
```

---

## Flex Item Properties

### `flex-grow`

Controls how much an item **grows** relative to siblings when there's extra space.

```css
.item { flex-grow: 0; } /* Default — don't grow */
.item { flex-grow: 1; } /* Grow to fill available space */

/* Proportional growth */
.item-a { flex-grow: 1; } /* Gets 1/3 of extra space */
.item-b { flex-grow: 2; } /* Gets 2/3 of extra space */
```

### `flex-shrink`

Controls how much an item **shrinks** when there's not enough space.

```css
.item { flex-shrink: 1; } /* Default — shrinks proportionally */
.item { flex-shrink: 0; } /* Never shrink (keep original size) */
.item { flex-shrink: 3; } /* Shrinks 3× faster than siblings */
```

### `flex-basis`

Sets the **initial size** of an item before growing/shrinking.

```css
.item { flex-basis: auto; }  /* Default — uses width/height */
.item { flex-basis: 200px; } /* Start at 200px, then grow/shrink */
.item { flex-basis: 0; }     /* Ignore content size, distribute evenly */
.item { flex-basis: 30%; }   /* 30% of container */
```

### `flex` Shorthand

```css
.item { flex: 0 1 auto; }   /* Default: don't grow, can shrink, auto basis */
.item { flex: 1; }           /* = flex: 1 1 0%  — grow equally, ignore content */
.item { flex: auto; }        /* = flex: 1 1 auto — grow equally, based on content */
.item { flex: none; }        /* = flex: 0 0 auto — rigid, no grow/shrink */
.item { flex: 2; }           /* = flex: 2 1 0%  — grow 2× */
```

> [!tip] Understanding `flex: 1`
> `flex: 1` expands to `flex-grow: 1`, `flex-shrink: 1`, `flex-basis: 0%`. Because basis is 0%, items **ignore their content size** and each gets an equal share of space. Use `flex: auto` (`flex-basis: auto`) to distribute space proportionally **after** accounting for content.

### `order`

```css
.item-a { order: 2; } /* Visually moves after items with lower order */
.item-b { order: 1; } /* Default order is 0 */
.item-c { order: -1; } /* Moves to the front */
```

### `align-self`

Overrides `align-items` for a single item.

```css
.container { align-items: flex-start; }
.special-item { align-self: flex-end; } /* This one goes to the end */
```

---

## Main Axis vs Cross Axis

| `flex-direction` | Main Axis | Cross Axis |
| ---------------- | --------- | ---------- |
| `row`            | → Horizontal | ↕ Vertical |
| `row-reverse`    | ← Horizontal | ↕ Vertical |
| `column`         | ↓ Vertical | ↔ Horizontal |
| `column-reverse` | ↑ Vertical | ↔ Horizontal |

| Property            | Acts On      |
| ------------------- | ------------ |
| `justify-content`   | Main axis    |
| `align-items`       | Cross axis   |
| `align-content`     | Cross axis (multi-line) |
| `align-self`        | Cross axis (single item) |

---

## Common Layouts

### 1. Perfect Centering

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

### 2. Navbar with Logo + Links + Action

```css
.navbar {
  display: flex;
  align-items: center;
  padding: 0 24px;
  height: 64px;
}

.navbar .logo {
  flex-shrink: 0; /* Don't shrink the logo */
}

.navbar .links {
  display: flex;
  gap: 24px;
  margin-left: 48px;
}

.navbar .actions {
  margin-left: auto; /* Push to the right */
}
```

### 3. Sidebar Layout

```css
.layout {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  flex: 0 0 280px; /* Fixed width, no grow/shrink */
}

.main-content {
  flex: 1; /* Takes remaining space */
  min-width: 0; /* Prevents overflow with long content */
}
```

### 4. Card Row (Equal Height Cards)

```css
.card-row {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}

.card {
  flex: 1 1 300px; /* Grow, shrink, minimum 300px */
  display: flex;
  flex-direction: column;
}

.card .body {
  flex: 1; /* Pushes footer down */
}

.card .footer {
  margin-top: auto; /* Always at bottom */
}
```

### 5. Footer Sticks to Bottom

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  margin: 0;
}

main {
  flex: 1; /* Grows to push footer down */
}

footer {
  /* Naturally at bottom */
}
```

### 6. Evenly Distributed Items with Wrapping

```css
.grid-like {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.grid-like > * {
  flex: 1 1 calc(33.333% - 16px); /* 3 columns */
  min-width: 250px; /* Wraps when too narrow */
}
```

### 7. Input Group

```css
.input-group {
  display: flex;
}

.input-group .prefix {
  flex-shrink: 0;
  padding: 8px 12px;
  background: #eee;
  border: 1px solid #ccc;
}

.input-group input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ccc;
  min-width: 0; /* Important for overflow prevention */
}

.input-group .button {
  flex-shrink: 0;
}
```

---

## Common Gotchas

> [!warning] `min-width: 0` Is Your Friend
> Flex items have `min-width: auto` by default, meaning they won't shrink below their content size. This causes overflow with long text/words. Fix:
> ```css
> .flex-item {
>   min-width: 0; /* Allow shrinking below content size */
>   overflow: hidden;
>   text-overflow: ellipsis;
> }
> ```

> [!warning] `flex-basis` vs `width`
> In flex context, `flex-basis` takes precedence over `width` (for row direction) or `height` (for column). Use `flex-basis` for flex sizing, `width` for non-flex contexts.

---

## Interview Q&A

### Q1: How does `flex-shrink` work?

> **A:** `flex-shrink` determines how much a flex item shrinks relative to other items when there isn't enough space. The default is `1` (all items shrink equally). If item A has `flex-shrink: 2` and item B has `flex-shrink: 1`, the negative space is distributed 2:1. The actual shrink amount is also weighted by the item's `flex-basis`. `flex-shrink: 0` prevents an item from shrinking.

### Q2: How do you center a div using flexbox?

> **A:** Apply `display: flex; justify-content: center; align-items: center;` on the parent container. `justify-content: center` centers along the main axis and `align-items: center` centers along the cross axis.

### Q3: What is the difference between `justify-content` and `align-items`?

> **A:** `justify-content` distributes space along the **main axis** (horizontal in row, vertical in column). `align-items` aligns items along the **cross axis** (perpendicular to main axis). Think: justify = main, align = cross.

### Q4: Explain `flex: 1`.

> **A:** `flex: 1` is shorthand for `flex-grow: 1; flex-shrink: 1; flex-basis: 0%`. The item can grow and shrink. Because `flex-basis: 0%`, items ignore their content size and distribute **all** container space equally. This is different from `flex: auto` (`flex-basis: auto`) where items first get their content size, then extra space is distributed.

### Q5: How do you prevent a flex item from shrinking?

> **A:** Use `flex-shrink: 0` or `flex: none` (which is `0 0 auto`). This keeps the item at its `flex-basis` or content size.

### Q6: What is `min-width: 0` and why is it needed?

> **A:** Flex items default to `min-width: auto`, meaning they won't shrink below content width. This causes overflow with long text. Setting `min-width: 0` allows the item to shrink below its content size, enabling `text-overflow: ellipsis` and proper wrapping.

### Q7: When would you use flexbox vs grid?

> **A:** **Flexbox** for one-dimensional layouts — a row of items, a navbar, centering. It works from the **content out** (items determine their size). **Grid** for two-dimensional layouts — page layouts, dashboards, anything with rows AND columns. Grid works from the **layout in** (you define the grid, items fill it).

---

## Key Takeaways

> [!note] Flexbox Cheat Sheet
> - Container: `display: flex`, `flex-direction`, `justify-content`, `align-items`, `gap`
> - Items: `flex: 1` (equal), `flex: none` (rigid), `flex: auto` (content-based)
> - Push item to end: `margin-left: auto` (or `margin-top: auto` for columns)
> - Prevent shrink: `flex-shrink: 0`
> - Fix overflow: `min-width: 0` on items
> - Footer at bottom: `flex-direction: column; min-height: 100vh;` + `flex: 1` on main
