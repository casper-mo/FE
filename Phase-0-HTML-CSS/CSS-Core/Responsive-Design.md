# Responsive Design

## What is Responsive Design?

Responsive design makes web pages render well on **all screen sizes** — from mobile phones to desktop monitors. It uses fluid grids, flexible images, and media queries to adapt layout.

---

## The Viewport Meta Tag

```html
<!-- Required in <head> for responsive to work on mobile -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

> [!warning] Without This Tag
> Mobile browsers render pages at ~980px width then zoom out, making everything tiny. The viewport meta tag tells the browser to match the device width.

| Attribute         | Meaning                                    |
| ----------------- | ------------------------------------------ |
| `width=device-width` | Match viewport to the device's screen width |
| `initial-scale=1.0`  | Start at 100% zoom                        |
| `user-scalable=no`   | Disable pinch zoom (avoid — bad for a11y) |

---

## Media Queries

### Syntax

```css
/* Min-width: applies when viewport >= 768px */
@media (min-width: 768px) {
  .container { max-width: 720px; }
}

/* Max-width: applies when viewport <= 767px */
@media (max-width: 767px) {
  .sidebar { display: none; }
}

/* Range syntax (modern) */
@media (768px <= width < 1024px) {
  .container { padding: 0 24px; }
}

/* Combining conditions */
@media (min-width: 768px) and (max-width: 1023px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* OR — comma separated */
@media (max-width: 600px), (orientation: portrait) {
  .hero { height: 50vh; }
}
```

---

## Mobile-First vs Desktop-First

### Mobile-First (Recommended) — `min-width`

Start with mobile styles, then **add complexity** for larger screens.

```css
/* Base: mobile (no media query needed) */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* Tablet and up */
@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop and up */
@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Large desktop */
@media (min-width: 1280px) {
  .grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

### Desktop-First — `max-width`

Start with desktop styles, then **reduce** for smaller screens.

```css
/* Base: desktop */
.grid {
  grid-template-columns: repeat(4, 1fr);
}

@media (max-width: 1279px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}

@media (max-width: 1023px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 767px) {
  .grid { grid-template-columns: 1fr; }
}
```

> [!tip] Why Mobile-First?
> - Progressive enhancement: start simple, add features
> - Better for performance: mobile devices load less CSS
> - Easier to reason about: "what do I add?" vs "what do I take away?"
> - Industry standard approach

---

## Common Breakpoints

| Name       | `min-width` | Target Devices                 |
| ---------- | ----------- | ------------------------------ |
| `sm`       | 640px       | Large phones                   |
| `md`       | 768px       | Tablets                        |
| `lg`       | 1024px      | Laptops, small desktops        |
| `xl`       | 1280px      | Desktops                       |
| `2xl`      | 1536px      | Large desktops                 |

> [!note] Don't Rely on Exact Device Sizes
> Breakpoints should be based on when your **design breaks**, not on specific device dimensions. There are too many device sizes to target individually.

---

## Media Features

### `prefers-color-scheme` (Dark Mode)

```css
/* Default: light theme */
body {
  background: white;
  color: #333;
}

/* User prefers dark mode */
@media (prefers-color-scheme: dark) {
  body {
    background: #1a1a2e;
    color: #e0e0e0;
  }
}
```

### `prefers-reduced-motion` (Accessibility)

```css
/* Full animations by default */
.card {
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
}

/* Respect user preference */
@media (prefers-reduced-motion: reduce) {
  .card {
    transition: none;
  }

  .card:hover {
    transform: none;
  }

  /* Or: reduce but don't remove */
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

### `orientation`

```css
@media (orientation: portrait) {
  .gallery { grid-template-columns: 1fr; }
}

@media (orientation: landscape) {
  .gallery { grid-template-columns: repeat(3, 1fr); }
}
```

### Other Useful Features

```css
/* Hover capability — touchscreens don't have hover */
@media (hover: hover) {
  .card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.15); }
}

/* High-resolution screens */
@media (min-resolution: 2dppx) {
  .logo { background-image: url('logo@2x.png'); }
}

/* Print styles */
@media print {
  .no-print { display: none; }
  body { font-size: 12pt; color: black; }
}
```

---

## Container Queries

Container queries let children adapt based on their **parent container's size**, not the viewport.

```css
/* Define the container */
.card-wrapper {
  container-type: inline-size;  /* Enable container queries on inline axis */
  container-name: card;         /* Optional: name the container */
}

/* Query the container */
@container card (min-width: 400px) {
  .card {
    display: flex;
    flex-direction: row;
  }
}

@container card (max-width: 399px) {
  .card {
    display: flex;
    flex-direction: column;
  }
}
```

> [!tip] Container Queries vs Media Queries
> - **Media queries**: respond to **viewport** size — good for page layout
> - **Container queries**: respond to **parent** size — good for reusable components
> - A card component might be in a sidebar (narrow) or main content (wide) — container queries adapt to context!

### Container Query Units

```css
.card-wrapper {
  container-type: inline-size;
}

.card-title {
  font-size: clamp(1rem, 3cqw, 2rem); /* Relative to container width */
}
```

| Unit   | Relative To               |
| ------ | ------------------------- |
| `cqw`  | Container width (1%)      |
| `cqh`  | Container height (1%)     |
| `cqi`  | Container inline size     |
| `cqb`  | Container block size      |
| `cqmin`| Smaller of cqi/cqb        |
| `cqmax`| Larger of cqi/cqb         |

---

## Responsive Patterns

### Fluid Typography with `clamp()`

```css
/* Font grows smoothly from 1rem to 2.5rem between 320px and 1200px */
h1 {
  font-size: clamp(1.5rem, 4vw + 0.5rem, 3rem);
}

body {
  font-size: clamp(1rem, 0.5vw + 0.875rem, 1.125rem);
}
```

### Responsive Images

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

```html
<!-- Resolution switching -->
<img
  srcset="image-400.jpg 400w, image-800.jpg 800w, image-1200.jpg 1200w"
  sizes="(max-width: 600px) 100vw, (max-width: 1024px) 50vw, 33vw"
  src="image-800.jpg"
  alt="Responsive image"
>

<!-- Art direction -->
<picture>
  <source media="(min-width: 1024px)" srcset="hero-wide.jpg">
  <source media="(min-width: 640px)" srcset="hero-medium.jpg">
  <img src="hero-mobile.jpg" alt="Hero">
</picture>
```

### Responsive Spacing

```css
:root {
  --spacing: clamp(1rem, 2vw, 2rem);
}

.section {
  padding: var(--spacing);
}
```

---

## Interview Q&A

### Q1: What is mobile-first design and why is it preferred?

> **A:** Mobile-first means writing base styles for mobile, then using `min-width` media queries to progressively enhance for larger screens. It's preferred because: (1) Progressive enhancement — start simple, add features. (2) Performance — mobile loads less CSS. (3) Forces content prioritization. (4) Industry standard.

### Q2: What is the difference between media queries and container queries?

> **A:** Media queries respond to **viewport** dimensions — the browser window size. Container queries respond to a **parent element's** dimensions. Container queries are better for reusable components that may appear in different contexts (sidebar vs main content). Use `container-type: inline-size` to enable.

### Q3: How does `clamp()` work for responsive typography?

> **A:** `clamp(min, preferred, max)` creates a value that's at least `min`, at most `max`, and ideally `preferred`. For fonts: `font-size: clamp(1rem, 4vw, 3rem)` means the font is 1rem minimum, scales with viewport at 4vw, and caps at 3rem. No media queries needed.

### Q4: What does `prefers-reduced-motion` do?

> **A:** It's a media query that detects if the user has enabled "Reduce motion" in their OS settings (for vestibular disorders, motion sickness). You should disable or reduce animations: `@media (prefers-reduced-motion: reduce) { * { animation: none; transition: none; } }`.

### Q5: What breakpoints should you use?

> **A:** There are no "correct" breakpoints — break where your **design breaks**, not at device sizes. Common starting points: 640px (phones), 768px (tablets), 1024px (laptops), 1280px (desktops). Always test by resizing the browser rather than targeting specific devices.

---

## Key Takeaways

> [!note] Responsive Checklist
> - Always include `<meta name="viewport">` tag
> - Use mobile-first with `min-width` media queries
> - Use `clamp()` for fluid typography and spacing
> - Use container queries for reusable component responsiveness
> - Respect `prefers-reduced-motion` and `prefers-color-scheme`
> - Set breakpoints where the design breaks, not at device sizes
> - Use `max-width: 100%` on images
> - Test in real browsers at various sizes
