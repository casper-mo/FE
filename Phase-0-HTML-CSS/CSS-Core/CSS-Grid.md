# CSS Grid

## What is CSS Grid?

CSS Grid is a **two-dimensional** layout system that lets you control both rows and columns simultaneously. Unlike Flexbox (one-dimensional), Grid works from the **layout in** — you define the grid structure, and items fill it.

---

## Grid Container Properties

### Defining a Grid

```css
.container {
  display: grid; /* Block-level grid */
  display: inline-grid; /* Inline-level grid */
}
```

### `grid-template-columns` / `grid-template-rows`

```css
.grid {
  display: grid;

  /* Fixed sizes */
  grid-template-columns: 200px 1fr 200px;

  /* Fractional units — divides available space */
  grid-template-columns: 1fr 2fr 1fr; /* 25% 50% 25% */

  /* Repeat notation */
  grid-template-columns: repeat(3, 1fr); /* 3 equal columns */
  grid-template-columns: repeat(4, 200px); /* 4 × 200px */

  /* Mixed */
  grid-template-columns: 250px 1fr 250px; /* Sidebar-content-sidebar */

  /* minmax */
  grid-template-columns: repeat(3, minmax(200px, 1fr));

  /* Rows */
  grid-template-rows: auto 1fr auto; /* Header-content-footer */
}
```

### The `fr` Unit

`fr` = fraction of the **available** space (after fixed sizes are allocated).

```css
.grid {
  grid-template-columns: 200px 1fr 2fr;
  /* 200px is fixed. Remaining space split 1:2 */
  /* If container is 800px: 200px, 200px, 400px */
}
```

### `repeat()`

```css
grid-template-columns: repeat(12, 1fr); /* 12-column grid */
grid-template-columns: repeat(
  3,
  100px 1fr
); /* Pattern: 100px 1fr 100px 1fr 100px 1fr */
grid-template-columns: repeat(auto-fill, 200px); /* Responsive */
grid-template-columns: repeat(
  auto-fit,
  minmax(250px, 1fr)
); /* Responsive + stretch */
```

### `minmax()`

```css
/* Column is at least 200px but can grow to fill space */
grid-template-columns: repeat(3, minmax(200px, 1fr));

/* Row is at least 100px but grows with content */
grid-template-rows: minmax(100px, auto);
```

---

## `auto-fill` vs `auto-fit`

Both create as many tracks as fit in the container, but they differ when there's **extra space**.

```css
/* auto-fill: creates empty tracks for remaining space */
grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));

/* auto-fit: collapses empty tracks, items stretch to fill */
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
```

| Feature      | `auto-fill`                           | `auto-fit`                     |
| ------------ | ------------------------------------- | ------------------------------ |
| Empty tracks | Keeps them (invisible columns remain) | Collapses them to 0            |
| Items        | Don't stretch beyond `minmax` max     | Stretch to fill container      |
| Use case     | Consistent column widths              | Items fill all available space |

```
auto-fill with 2 items in wide container:
[Item 1][Item 2][      ][      ]   ← empty tracks maintained

auto-fit with 2 items in wide container:
[   Item 1   ][   Item 2   ]       ← items stretch to fill
```

> [!tip] Rule of Thumb
> Use `auto-fit` for responsive card layouts (cards stretch). Use `auto-fill` when you want consistent column widths even with few items.

---

## `grid-template-areas`

Define layout using **named areas** — very readable.

```css
.layout {
  display: grid;
  grid-template-columns: 250px 1fr 250px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header  header"
    "sidebar content aside"
    "footer  footer  footer";
  min-height: 100vh;
  gap: 16px;
}

.header {
  grid-area: header;
}
.sidebar {
  grid-area: sidebar;
}
.content {
  grid-area: content;
}
.aside {
  grid-area: aside;
}
.footer {
  grid-area: footer;
}
```

> [!note] Area Rules
>
> - Each row must have the same number of cells
> - Use `.` for empty cells: `"header header ."`
> - Area names must form rectangles (no L-shapes or T-shapes)

---

## Grid Item Placement

### Line-Based Placement

```css
.item {
  grid-column: 1 / 3; /* Start at line 1, end at line 3 (spans 2 cols) */
  grid-row: 1 / 2; /* Start at line 1, end at line 2 */
}

/* Shorthand with span */
.item {
  grid-column: 1 / span 2; /* Start at 1, span 2 columns */
  grid-row: span 3; /* Span 3 rows from auto-placement */
}

/* Full row / full column */
.full-width {
  grid-column: 1 / -1; /* -1 = last line */
}
```

### Named Grid Lines

```css
.grid {
  grid-template-columns:
    [sidebar-start] 250px
    [sidebar-end content-start] 1fr
    [content-end aside-start] 250px
    [aside-end];
}

.sidebar {
  grid-column: sidebar-start / sidebar-end;
}

.content {
  grid-column: content-start / content-end;
}
```

---

## Subgrid

Allows a child grid to **inherit** its parent grid's track sizing.

```css
.parent-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.child-grid {
  grid-column: span 4;
  display: grid;
  grid-template-columns: subgrid; /* Inherits parent columns */
}
```

> [!tip] Subgrid Use Case
> Perfect for cards that need their headers, bodies, and footers aligned across cards — each card inherits the parent's row tracks.

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 3; /* Header, body, footer */
}
```

---

## Implicit vs Explicit Grid

```css
.grid {
  display: grid;
  /* Explicit grid: you defined these */
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: 100px 100px;

  /* Implicit grid: auto-created for overflow items */
  grid-auto-rows: 200px; /* Size of auto-created rows */
  grid-auto-columns: 100px; /* Size of auto-created columns */
  grid-auto-flow: row; /* Direction: row (default), column, dense */
}
```

| Grid Type | Definition                                              |
| --------- | ------------------------------------------------------- |
| Explicit  | Tracks defined by `grid-template-*`                     |
| Implicit  | Tracks auto-created for items that don't fit            |
| Control   | `grid-auto-rows`, `grid-auto-columns`, `grid-auto-flow` |

---

## Alignment

```css
.grid {
  /* Align items within their cell */
  justify-items: start | end | center | stretch; /* Row axis */
  align-items: start | end | center | stretch; /* Column axis */
  place-items: center; /* Shorthand: align-items justify-items */

  /* Align the entire grid within the container */
  justify-content: start | end | center | space-between | space-around;
  align-content: start | end | center | space-between | space-around;
  place-content: center; /* Shorthand */
}

/* Individual item alignment */
.item {
  justify-self: center;
  align-self: end;
  place-self: center end; /* Shorthand */
}
```

---

## Common Grid Layouts

### Holy Grail Layout

```css
.holy-grail {
  display: grid;
  grid-template:
    "header header header" auto
    "nav    main   aside" 1fr
    "footer footer footer" auto
    / 200px 1fr 200px;
  min-height: 100vh;
  gap: 16px;
}

.header {
  grid-area: header;
}
.nav {
  grid-area: nav;
}
.main {
  grid-area: main;
}
.aside {
  grid-area: aside;
}
.footer {
  grid-area: footer;
}
```

### Dashboard Layout

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: minmax(150px, auto);
  gap: 16px;
  padding: 16px;
}

.widget-large {
  grid-column: span 2;
  grid-row: span 2;
}

.widget-wide {
  grid-column: span 2;
}

.widget-tall {
  grid-row: span 2;
}
```

### Magazine / Masonry-like Layout

```css
.magazine {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  grid-auto-rows: 200px;
  grid-auto-flow: dense; /* Fill gaps with smaller items */
  gap: 16px;
}

.feature {
  grid-column: span 2;
  grid-row: span 2;
}
```

### Responsive Card Grid (No Media Queries)

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 24px;
}
```

### 12-Column Grid System

```css
.grid-12 {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 16px;
}

.col-6 {
  grid-column: span 6;
}
.col-4 {
  grid-column: span 4;
}
.col-3 {
  grid-column: span 3;
}
.col-8 {
  grid-column: span 8;
}
.col-12 {
  grid-column: span 12;
}
```

---

## Interview Q&A

### Q1: What is the difference between `auto-fill` and `auto-fit`?

> **A:** Both create as many columns as fit in the container. The difference is in handling extra space: `auto-fill` **keeps** empty tracks (invisible columns), maintaining column widths. `auto-fit` **collapses** empty tracks to zero, allowing items to stretch and fill the full container width. Use `auto-fit` when you want items to expand, `auto-fill` when you want consistent column sizes.

### Q2: When should you use Grid vs Flexbox?

> **A:** **Grid** for two-dimensional layouts (rows AND columns simultaneously) — page layouts, dashboards, card grids with alignment across rows. Grid works "layout-in": you define the structure first. **Flexbox** for one-dimensional layouts — a single row of items, a navbar, centering. Flexbox works "content-out": items determine their sizes. They complement each other; use both in the same project.

### Q3: What is `fr` and how does it work?

> **A:** `fr` is a fractional unit representing a share of the **available space** (after fixed-size tracks are allocated). `1fr 2fr 1fr` gives the first and third columns 25% each and the middle column 50%. It's like `flex-grow` but for grid tracks.

### Q4: What is subgrid?

> **A:** Subgrid allows a nested grid to inherit its parent grid's track sizing. Instead of defining its own column/row sizes, a child grid with `grid-template-columns: subgrid` uses the parent's column tracks. This is essential for aligning content across sibling grid items (e.g., aligning card headers across a row of cards).

### Q5: How do you create a responsive grid without media queries?

> **A:** Use `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))`. This auto-creates as many columns as fit, each at least 300px wide, stretching equally to fill available space. Items wrap to new rows when they can't fit.

### Q6: What is `grid-auto-flow: dense`?

> **A:** Dense packing tells the grid to fill **gaps** in the grid caused by spanning items. Without it, items are placed in order, leaving potential holes. With `dense`, the grid backtracks to place smaller items in empty cells. Useful for masonry-like layouts, but it reorders items visually (accessibility concern).

---

## Key Takeaways

> [!note] Grid Cheat Sheet
>
> - `repeat(auto-fit, minmax(250px, 1fr))` → responsive grid without media queries
> - `grid-template-areas` → most readable layout definition
> - `fr` = fraction of remaining space
> - `subgrid` → inherit parent tracks for alignment
> - `grid-auto-flow: dense` → fill gaps
> - `place-items: center` → center everything in cells
> - `grid-column: 1 / -1` → span full width
> - Use Grid for 2D, Flexbox for 1D — often together
