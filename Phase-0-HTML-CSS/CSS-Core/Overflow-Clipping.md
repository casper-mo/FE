# Overflow and Clipping

## What is Overflow?

Overflow occurs when an element's content is **larger than its container**. The `overflow` property controls what happens to that extra content.

---

## The `overflow` Property

```css
.container {
  overflow: visible; /* Default — content spills out */
  overflow: hidden; /* Content is clipped, no scrollbar */
  overflow: scroll; /* Always shows scrollbars */
  overflow: auto; /* Scrollbar only when needed */
  overflow: clip; /* Like hidden, but no programmatic scrolling */
}
```

| Value     | Clips Content? | Scrollbar?         | JS Scroll? | Creates BFC? |
| --------- | -------------- | ------------------ | ---------- | ------------ |
| `visible` | No             | No                 | No         | No           |
| `hidden`  | Yes            | No                 | Yes ⚠️     | Yes          |
| `scroll`  | Yes            | Always (both axes) | Yes        | Yes          |
| `auto`    | Yes            | Only when needed   | Yes        | Yes          |
| `clip`    | Yes            | No                 | No ✅      | No           |

> [!note] `overflow: hidden` vs `overflow: clip`
> `hidden` still allows programmatic scrolling (`element.scrollTo()`). `clip` truly prevents ALL scrolling. `clip` also doesn't create a new Block Formatting Context (BFC), unlike `hidden`.

### Per-Axis Control

```css
.container {
  overflow-x: auto; /* Horizontal scrollbar when needed */
  overflow-y: hidden; /* Clip vertical overflow */
}

/* Common pattern: horizontal scroll, no vertical scroll */
.horizontal-scroll {
  overflow-x: auto;
  overflow-y: hidden;
  white-space: nowrap;
}
```

> [!warning] Axis Interaction
> If one axis is `visible` and the other is `hidden`/`auto`/`scroll`, the `visible` axis is treated as `auto`. You cannot have one axis `visible` and the other non-`visible`.

---

## Text Truncation

### Single-Line Ellipsis

```css
.truncate {
  white-space: nowrap; /* Prevent text wrapping */
  overflow: hidden; /* Hide overflow */
  text-overflow: ellipsis; /* Show "..." at the end */
}

/* Example */
.card__title {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 250px; /* Must have a width constraint */
}
```

> [!tip] All Three Required
> For `text-overflow: ellipsis` to work, you need all three properties:
>
> 1. `white-space: nowrap` — prevents line breaks
> 2. `overflow: hidden` — hides the overflow
> 3. `text-overflow: ellipsis` — shows the dots
>    And the element must have a defined width or max-width.

### Multi-Line Text Truncation

```css
.line-clamp {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3; /* Limit to 3 lines */
  overflow: hidden;
  /* Modern alternative (limited support): */
  line-clamp: 3;
}

/* Example: card description */
.card__description {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
  line-height: 1.5;
}
```

### Truncation Comparison

```css
/* Single line */
.truncate-one {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Multiple lines */
.truncate-multi {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}

/* Fade instead of ellipsis */
.truncate-fade {
  position: relative;
  max-height: 4.5em; /* line-height × number of lines */
  overflow: hidden;
}

.truncate-fade::after {
  content: "";
  position: absolute;
  bottom: 0;
  right: 0;
  width: 40%;
  height: 1.5em;
  background: linear-gradient(to right, transparent, white);
}
```

---

## `clip-path`

`clip-path` defines a **clipping region** — only the area inside the shape is visible.

### Basic Shapes

```css
/* Circle */
.avatar {
  clip-path: circle(50%); /* Perfect circle */
  clip-path: circle(40% at 50% 50%); /* Smaller, centered */
}

/* Ellipse */
.oval {
  clip-path: ellipse(50% 30% at 50% 50%);
}

/* Inset (like border-radius but clips) */
.rounded {
  clip-path: inset(10px 20px 10px 20px round 12px);
  /* top right bottom left round border-radius */
}

/* Polygon — custom shapes */
.triangle {
  clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
}

.diamond {
  clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
}

.hexagon {
  clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
}

/* Arrow/chevron */
.arrow {
  clip-path: polygon(
    0% 20%,
    60% 20%,
    60% 0%,
    100% 50%,
    60% 100%,
    60% 80%,
    0% 80%
  );
}

/* Slanted section */
.slanted {
  clip-path: polygon(0 0, 100% 0, 100% calc(100% - 60px), 0 100%);
}
```

### Animated clip-path

```css
.reveal {
  clip-path: circle(0% at 50% 50%);
  transition: clip-path 0.5s ease;
}

.reveal:hover {
  clip-path: circle(100% at 50% 50%);
}

/* Slide in from left */
.slide-in {
  clip-path: inset(0 100% 0 0);
  transition: clip-path 0.4s ease;
}

.slide-in.active {
  clip-path: inset(0 0 0 0);
}
```

> [!tip] `clip-path` is GPU-Accelerated
> Animating `clip-path` is generally smooth because modern browsers can composite it on the GPU. It's a good alternative to masking large areas.

---

## `mask` and `mask-image`

CSS masking uses an image (or gradient) to control element visibility. Black = visible, transparent = hidden.

```css
/* Gradient mask — fade out at bottom */
.fade-bottom {
  mask-image: linear-gradient(to bottom, black 60%, transparent 100%);
  -webkit-mask-image: linear-gradient(to bottom, black 60%, transparent 100%);
}

/* SVG mask */
.masked {
  mask-image: url("mask.svg");
  mask-size: cover;
  mask-repeat: no-repeat;
  -webkit-mask-image: url("mask.svg");
}

/* Image as mask */
.custom-shape {
  mask-image: url("shape.png");
  mask-size: contain;
  mask-position: center;
  -webkit-mask-image: url("shape.png");
}

/* Text reveal effect */
.text-reveal {
  mask-image: linear-gradient(to right, black 50%, transparent 50%);
  mask-size: 200% 100%;
  mask-position: right;
  transition: mask-position 0.6s ease;
  -webkit-mask-image: linear-gradient(to right, black 50%, transparent 50%);
  -webkit-mask-size: 200% 100%;
}

.text-reveal:hover {
  mask-position: left;
  -webkit-mask-position: left;
}
```

### `clip-path` vs `mask`

| Feature      | `clip-path`                 | `mask`                         |
| ------------ | --------------------------- | ------------------------------ |
| Shape type   | Geometric (circle, polygon) | Any image/gradient             |
| Soft edges   | No (hard edges only)        | Yes (gradients = soft edges)   |
| Transparency | Binary (visible/hidden)     | Gradient opacity               |
| Animation    | Smooth, GPU-friendly        | Less smooth, depends on image  |
| Use case     | Geometric clipping          | Complex shapes, fading effects |

---

## Practical Examples

### Scrollable Container

```css
/* Scrollable with custom scrollbar */
.scroll-container {
  max-height: 400px;
  overflow-y: auto;
  overscroll-behavior: contain; /* Don't scroll parent when reaching edge */
}

/* Custom scrollbar (Webkit) */
.scroll-container::-webkit-scrollbar {
  width: 8px;
}

.scroll-container::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 4px;
}

.scroll-container::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 4px;
}

.scroll-container::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}

/* Standard scrollbar styling */
.scroll-container {
  scrollbar-width: thin;
  scrollbar-color: #c1c1c1 #f1f1f1;
}
```

### Horizontal Scroll Cards

```css
.scroll-row {
  display: flex;
  gap: 16px;
  overflow-x: auto;
  overflow-y: hidden;
  padding-bottom: 16px; /* Space for scrollbar */
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch; /* Smooth on iOS */
}

.scroll-row > .card {
  flex: 0 0 280px;
  scroll-snap-align: start;
}

/* Hide scrollbar but keep functionality */
.scroll-row {
  scrollbar-width: none;
}
.scroll-row::-webkit-scrollbar {
  display: none;
}
```

### Image with Diagonal Clip

```css
.hero-image {
  clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%);
  width: 100%;
  height: 500px;
  object-fit: cover;
}
```

### Overflow Hidden for Animations

```css
/* Slide-in text animation */
.text-container {
  overflow: hidden;
}

.text-container .text {
  transform: translateY(100%);
  transition: transform 0.5s ease;
}

.text-container.visible .text {
  transform: translateY(0);
}
```

---

## Interview Q&A

### Q1: What is the difference between `overflow: hidden` and `overflow: clip`?

> **A:** Both clip overflowing content. `hidden` allows programmatic scrolling via JavaScript (`element.scrollTo()`) and creates a new Block Formatting Context. `clip` prevents ALL scrolling (no programmatic scroll) and does NOT create a BFC. Use `clip` when you truly want no scrollability.

### Q2: How do you create a single-line text ellipsis?

> **A:** Three required properties: `white-space: nowrap` (prevent wrapping), `overflow: hidden` (hide overflow), `text-overflow: ellipsis` (show "..."). The element also needs a width constraint (`max-width` or fixed `width`).

### Q3: How do you truncate text to multiple lines?

> **A:** Use `-webkit-line-clamp`:
>
> ```css
> display: -webkit-box;
> -webkit-box-orient: vertical;
> -webkit-line-clamp: 3;
> overflow: hidden;
> ```
>
> Despite the `-webkit` prefix, it works in all modern browsers.

### Q4: What is `clip-path` and how is it different from `overflow: hidden`?

> **A:** `clip-path` clips content to a **specific shape** (circle, polygon, inset). `overflow: hidden` clips to the element's **rectangular box**. `clip-path` can create complex non-rectangular clipping regions and can be animated smoothly.

### Q5: What is `overscroll-behavior`?

> **A:** It controls what happens when you reach the edge of a scrollable area. `overscroll-behavior: contain` prevents "scroll chaining" — the parent won't scroll when a child's scroll reaches its boundary. `auto` is default (scroll chains to parent).

---

## Key Takeaways

> [!note] Overflow Quick Reference
>
> - `overflow: auto` = best default for scrollable containers
> - `overflow: clip` = true clip, no JS scroll, no BFC (newer)
> - Ellipsis needs: `nowrap` + `hidden` + `ellipsis` + width constraint
> - Multi-line clamp: `-webkit-line-clamp` (cross-browser despite prefix)
> - `clip-path` for geometric shapes, `mask` for gradient/image-based masking
> - Use `overscroll-behavior: contain` to prevent scroll chaining
> - Custom scrollbars: `scrollbar-width: thin; scrollbar-color: X Y;`
