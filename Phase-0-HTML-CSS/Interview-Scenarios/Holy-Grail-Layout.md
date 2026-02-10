# Holy Grail Layout

## Challenge

Create the **Holy Grail Layout** — a classic web layout with a header, footer, main content area, and two sidebars. It must be responsive, collapsing to a single column on mobile, and the footer must stick to the bottom.

---

## What Is the Holy Grail Layout?

```
┌──────────────────────────────────┐
│            HEADER                │
├────────┬──────────────┬──────────┤
│        │              │          │
│  LEFT  │    MAIN      │  RIGHT   │
│  SIDE  │   CONTENT    │  SIDE    │
│        │              │          │
├────────┴──────────────┴──────────┤
│            FOOTER                │
└──────────────────────────────────┘
```

**Key requirements:**
- Main content appears **first** in source order (SEO + accessibility)
- Equal-height columns
- Fluid center, fixed or flexible sidebars
- Sticky footer (sticks to bottom even with little content)
- Responsive: stacks on mobile

---

## Approach 1 — CSS Grid (Recommended)

> [!tip] Best Modern Approach
> CSS Grid handles this layout in ~15 lines of CSS. Use `grid-template-areas` for maximum readability.

### HTML (Shared by both approaches)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Holy Grail Layout — Grid</title>
  <link rel="stylesheet" href="holy-grail.css" />
</head>
<body class="page">

  <header class="header">
    <h1>Header</h1>
  </header>

  <nav class="sidebar sidebar--left" aria-label="Primary navigation">
    <h2>Navigation</h2>
    <ul>
      <li><a href="#">Home</a></li>
      <li><a href="#">About</a></li>
      <li><a href="#">Services</a></li>
      <li><a href="#">Contact</a></li>
    </ul>
  </nav>

  <main class="content">
    <h2>Main Content</h2>
    <p>This is the primary content area. It should be fluid and take up
    all remaining horizontal space. In source order, ideally this comes
    before the sidebars for SEO and accessibility.</p>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do
    eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim
    ad minim veniam, quis nostrud exercitation ullamco laboris.</p>
  </main>

  <aside class="sidebar sidebar--right" aria-label="Related info">
    <h2>Sidebar</h2>
    <p>Ads, widgets, or related links go here.</p>
  </aside>

  <footer class="footer">
    <p>&copy; 2025 Holy Grail Layout Demo</p>
  </footer>

</body>
</html>
```

### CSS (Grid)

```css
/* ========== Reset ========== */
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --header-h: 64px;
  --footer-h: 60px;
  --sidebar-w: 220px;
  --gap: 0;
  --header-bg: #1a1a2e;
  --footer-bg: #1a1a2e;
  --sidebar-bg: #16213e;
  --content-bg: #f5f5f5;
  --text-light: #e0e0e0;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  line-height: 1.6;
}

/* ========== Grid Layout ========== */
.page {
  display: grid;
  grid-template-areas:
    "header  header  header"
    "left    main    right"
    "footer  footer  footer";
  grid-template-columns: var(--sidebar-w) 1fr var(--sidebar-w);
  grid-template-rows: var(--header-h) 1fr var(--footer-h);
  min-height: 100vh;        /* Sticky footer! */
  gap: var(--gap);
}

/* ========== Grid Area Assignments ========== */
.header         { grid-area: header; }
.sidebar--left  { grid-area: left; }
.content        { grid-area: main; }
.sidebar--right { grid-area: right; }
.footer         { grid-area: footer; }

/* ========== Component Styles ========== */
.header {
  background: var(--header-bg);
  color: var(--text-light);
  display: flex;
  align-items: center;
  padding: 0 1.5rem;
  position: sticky;
  top: 0;
  z-index: 100;
}

.footer {
  background: var(--footer-bg);
  color: var(--text-light);
  display: flex;
  align-items: center;
  justify-content: center;
}

.sidebar {
  background: var(--sidebar-bg);
  color: var(--text-light);
  padding: 1.5rem;
}

.sidebar ul {
  list-style: none;
  margin-top: 1rem;
}

.sidebar a {
  color: var(--text-light);
  text-decoration: none;
  display: block;
  padding: 0.4rem 0;
}

.sidebar a:hover {
  text-decoration: underline;
}

.content {
  background: var(--content-bg);
  padding: 2rem;
}

.content h2 { margin-bottom: 1rem; }
.content p { margin-bottom: 1rem; color: #444; }

/* ========== Responsive ========== */
@media (max-width: 768px) {
  .page {
    grid-template-areas:
      "header"
      "main"
      "left"
      "right"
      "footer";
    grid-template-columns: 1fr;
    grid-template-rows: var(--header-h) 1fr auto auto var(--footer-h);
  }
}
```

---

## Approach 2 — Flexbox

> [!note] Flexbox Approach
> Requires a wrapper around the three-column area. Slightly more verbose than Grid but has the same browser support.

```css
/* ========== Flexbox Layout ========== */
.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.header {
  height: var(--header-h);
  flex-shrink: 0;
  background: var(--header-bg);
  color: var(--text-light);
  display: flex;
  align-items: center;
  padding: 0 1.5rem;
}

.footer {
  height: var(--footer-h);
  flex-shrink: 0;          /* Footer never shrinks */
  background: var(--footer-bg);
  color: var(--text-light);
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Wrap three columns */
.page__body {
  display: flex;
  flex: 1;                 /* Takes remaining space → sticky footer */
}

.sidebar--left {
  width: var(--sidebar-w);
  flex-shrink: 0;
  order: -1;               /* Move before main in visual order */
  background: var(--sidebar-bg);
  color: var(--text-light);
  padding: 1.5rem;
}

.content {
  flex: 1;                 /* Fluid center */
  background: var(--content-bg);
  padding: 2rem;
}

.sidebar--right {
  width: var(--sidebar-w);
  flex-shrink: 0;
  background: var(--sidebar-bg);
  color: var(--text-light);
  padding: 1.5rem;
}

/* ========== Responsive ========== */
@media (max-width: 768px) {
  .page__body {
    flex-direction: column;
  }

  .sidebar--left,
  .sidebar--right {
    width: 100%;
    order: 0;
  }
}
```

HTML modification for Flexbox (add a wrapper):

```html
<body class="page">
  <header class="header">...</header>

  <div class="page__body">
    <main class="content">...</main>
    <nav class="sidebar sidebar--left">...</nav>
    <aside class="sidebar sidebar--right">...</aside>
  </div>

  <footer class="footer">...</footer>
</body>
```

> [!warning] Source Order vs Visual Order
> In the Flexbox approach, we use `order: -1` on the left sidebar so that `<main>` can come first in HTML (better for SEO and screen readers), while visually the sidebar appears on the left.

---

## Sticky Footer Explained

| Technique | How It Works |
|-----------|-------------|
| **Grid** | `grid-template-rows: auto 1fr auto` — middle row expands |
| **Flexbox** | `flex: 1` on the body wrapper — it absorbs available space |
| Both | `min-height: 100vh` on the page container ensures it's at least full viewport |

---

## Grid vs Flexbox Comparison

| Feature | CSS Grid | Flexbox |
|---------|:---:|:---:|
| Lines of layout CSS | ~10 | ~20 |
| Extra wrapper needed | ❌ | ✅ (`page__body`) |
| Named areas | ✅ (`grid-template-areas`) | ❌ |
| Responsive reorder | ✅ Redefine areas | ⚠️ `flex-direction` + `order` |
| Source-order independence | ✅ Natural | ⚠️ Needs `order` |
| Readability | ✅ Excellent | ⚠️ Good |

> [!tip] Interview Answer
> *"I'd use CSS Grid with `grid-template-areas` for the Holy Grail layout. It's the most readable approach — you can literally see the layout in the CSS. The `min-height: 100vh` with `1fr` for the middle row gives you a sticky footer automatically. For responsive, I just redefine the areas in a media query."*
