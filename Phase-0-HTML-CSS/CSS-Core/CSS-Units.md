# CSS Units# CSS Units




































































































































































































































































































































> - **Root font-size**: Never set in `px` — use `%` or leave default for accessibility> - **Fluid anything**: `clamp(min, preferred, max)` with mixed units> - **Readable width**: `ch` (content-based)> - **Full-screen height**: `dvh` or `svh` (mobile-safe)> - **Borders/shadows**: `px` (fine detail)> - **Spacing**: `rem` for global consistency, `em` for component-relative> - **Font-size**: Always `rem` (accessible, no compounding)> [!note] Unit Cheat Sheet## Key Takeaways---> **A:** The CSS spec defines it this way to avoid circular dependencies (parent height depends on child content, child margin depends on parent height — infinite loop). Basing it on width avoids this. It's also useful for creating aspect-ratio boxes: `padding-bottom: 56.25%` = 16:9 ratio.### Q5: Why are vertical padding/margin percentages based on parent width?> **A:** `ch` equals the width of the "0" (zero) character in the current font. It's ideal for constraining text width: `max-width: 65ch` creates an optimal reading width of ~65 characters per line.### Q4: What is the `ch` unit?> **A:** Use `rem` for font-sizes, padding, and margins — this respects user preferences and scales consistently. Use `px` for borders, box-shadows, and fine visual details that should not scale. Example: `font-size: 1.5rem; border: 1px solid #ccc;`.### Q3: When would you use `px` vs `rem`?> **A:** `100vh` equals 100% of the viewport height. On **mobile browsers**, the address bar changes the viewport size, but `100vh` always uses the largest viewport. This means content can be hidden behind the toolbar. Solutions: use `100dvh` (dynamic viewport height), `100svh` (small viewport), or `min-height: -webkit-fill-available`.### Q2: What is `100vh` and what problems does it have?> **A:** `em` is relative to the **parent element's** font-size (for the `font-size` property) or the **element's own** computed font-size (for other properties). `rem` is always relative to the **root** (`<html>`) font-size. `rem` is preferred for font-sizes because it doesn't compound in nested elements.### Q1: What is the difference between `em` and `rem`?## Interview Q&A---> Users who set larger default font sizes (for visual impairment) are overridden when you use `px` for `html` font-size. Always use `%` or nothing for the root.> [!warning] Accessibility```html { font-size: 16px; }   /* User can't change it *//* ❌ BAD — overrides user preference */h1   { font-size: 2.5rem; }body { font-size: 1rem; }html { font-size: 100%; }   /* Keeps default (usually 16px) *//* ✅ GOOD — respects user's browser font-size setting */```css### Accessible Font Sizing```}  font-size: clamp(1rem, 0.5vw + 0.875rem, 1.25rem);.fluid {/* Fluid font with clamp — best of all worlds */.viewport    { font-size: 2vw; }       /* Scales with viewport width */.percent     { font-size: 100%; }      /* Same as 1em */.rem-based   { font-size: 1rem; }      /* Relative to root (16px default) */.em-based    { font-size: 1em; }       /* Relative to parent */.absolute    { font-size: 16px; }      /* Fixed forever *//* All achieve ~16px on default settings, but scale differently */```css## Comparison Examples---| Container-relative sizing    | `cqw`                     | Component-aware sizing             || Fluid typography             | `clamp()` with `vw`+`rem` | Smooth scaling                     || Responsive widths            | `%`, `fr`, `vw`           | Fluid by nature                    || Full-screen sections         | `dvh` / `svh`             | Mobile-friendly viewport height     || Line width for readability   | `ch`                      | Content-based constraint            || Borders, shadows             | `px`                      | Should not scale with font          || Component internal spacing   | `em`                      | Scales with the component's font size || Spacing (padding/margin)     | `rem` or `em`             | Scales with font; `rem` for global, `em` for component-relative || Font sizes                   | `rem`                     | Consistent, accessible, no compounding || ---------------------------- | ------------------------- | ---------------------------------- || Use Case                     | Recommended Unit          | Why                                |## When to Use Each Unit---| `cqmax` | Larger of cqi/cqb        || `cqmin` | Smaller of cqi/cqb       || `cqb`   | 1% of block size         || `cqi`   | 1% of inline size        || `cqh`   | 1% of container height   || `cqw`   | 1% of container width    || ------- | ------------------------ || Unit    | Relative To              |```}  font-size: clamp(1rem, 5cqw, 2rem); /* 5% of container width */.title {}  container-type: inline-size;.wrapper {```css## Container Query Units---> Vertical `padding` and `margin` percentages are based on the parent's **width**, not height. This is intentional (and useful for aspect ratio hacks), but often unexpected.> [!warning] Padding/Margin Percentage| `transform: translateY` | Element's own height              || `transform: translateX` | Element's own width               || `left`/`right`     | Containing block's width               || `top`/`bottom`     | Containing block's height              || `font-size`        | Parent's font-size                     || `margin`           | Parent's **width** (all sides!)        || `padding`          | Parent's **width** (all sides!)        || `height`           | Parent's height (must be defined!)     || `width`            | Parent's width                         || ------------------ | -------------------------------------- || Property           | `%` Is Relative To                    |```}  font-size: 120%;    /* 24px (120% of parent font-size) */  padding: 10%;       /* 80px (10% of parent WIDTH, even for vertical) */  width: 50%;         /* 400px (50% of parent width) */.child {}  font-size: 20px;  width: 800px;.parent {```cssPercentage is relative to the **parent** element (varies by property).## Percentage `%`---> ```> }>   min-height: 100dvh;   /* Adapts dynamically */>   /* or */>   min-height: 100svh;   /* Never taller than visible area */> .hero {> ```css> Use `dvh` for dynamic behavior, or `svh` to be safe (content never hidden behind toolbar):> [!tip] Best Practice for Full-Screen Sections| `dvh`  | Either             | Dynamic       || `lvh`  | Hidden             | Largest       || `svh`  | Visible            | Smallest      || ------ | ------------------ | ------------- || Unit   | When Toolbar Is... | Viewport Size |```}  height: 100lvh;  /* Large: viewport WITHOUT toolbar (largest) */  height: 100svh;  /* Small: viewport WITH toolbar visible (smallest) */  height: 100dvh;  /* Dynamic: adjusts as toolbar shows/hides */.hero {```cssMobile browsers have address bars that appear/disappear. This changes the "viewport height."### Dynamic Viewport Units (New)| `vmax`  | 1% of larger dimension (w or h)    || `vmin`  | 1% of smaller dimension (w or h)   || `vw`    | 1% of viewport width               || `vh`    | 1% of viewport height              || ------- | ---------------------------------- || Unit    | Relative To                        |```}  width: 50vw;      /* Half the viewport width */.half-screen {}  width: 100vw;     /* 100% of viewport width */  height: 100vh;    /* 100% of viewport height */.hero {```css### Standard Viewport Units## Viewport Units---```}  vertical-align: middle;  height: 1ex;.icon {/* Rarely used; useful for vertical alignment relative to text */```css### `ex` — Height of Lowercase "x"```}  width: 6ch; /* Fits 5 digits + padding */.zip-code {/* Fixed-width input for specific character count */}  max-width: 65ch; /* ~65 characters per line */.prose {/* Ideal readable line length */```css### `ch` — Width of "0" Character> Note: this can break third-party components expecting 16px root.> ```> h1   { font-size: 3.2rem; }     /* 32px */> body { font-size: 1.6rem; }     /* 16px — restore readable size */> html { font-size: 62.5%; }      /* 16px × 0.625 = 10px */> ```css> Some developers set `html { font-size: 62.5%; }` so that `1rem = 10px`, making math easier:> [!tip] The 62.5% Trick```}  font-size: 1.5rem;   /* Always 24px — no compounding! */.nested .deeply .child {}  margin-bottom: 1rem; /* Always 16px */  font-size: 2rem;     /* Always 32px (16 × 2) */.heading {}  font-size: 16px; /* Root font-size (browser default) */html {```css### `rem` — Relative to Root Font Size**For everything else** (`padding`, `margin`, `width`): `em` is relative to the **element's own** computed font-size.**For `font-size`**: `em` is relative to the **parent's** font-size.> Use `rem` for font sizes to avoid this.> ```> /* Gets bigger at every level! */> .level-3 { font-size: 1.2em; } /* 23.04 × 1.2 = 27.65px */> .level-2 { font-size: 1.2em; } /* 19.2 × 1.2 = 23.04px */> .level-1 { font-size: 1.2em; } /* 16 × 1.2 = 19.2px */> ```css> `em` for `font-size` is relative to the **parent's** font-size. Nested elements compound:> [!warning] `em` Compounding Problem```}  margin-bottom: 0.5em;   /* 12px */  padding: 1em;           /* 24px (relative to THIS element's font-size) */  font-size: 1.5em;      /* 16 × 1.5 = 24px */.child {}  font-size: 16px;.parent {```css### `em` — Relative to Parent's Font Size## Font-Relative Units---> Only `px` is commonly used on screen. `pt` is traditional for print stylesheets. The rest (`cm`, `mm`, `in`, `pc`) are rarely used in web CSS.> [!note] Absolute Units in Practice| `pc` | Picas (12 points)   | 16px         || `pt` | Points (1/72 inch)  | 1.33px       || `in` | Inches              | 96px         || `mm` | Millimeters         | 3.78px       || `cm` | Centimeters         | 37.8px       || ---- | ------------------- | ------------ || Unit | Description         | Equal To     |### Other Absolute Units- Most predictable and widely used absolute unit- On high-DPI screens (Retina), 1 CSS px may map to 2+ physical pixels- 1 CSS `px` = 1/96th of an inch (on standard displays)```}  border: 1px solid #ccc;  font-size: 16px;  width: 300px;.element {```css### `px` (Pixels)## Absolute Units---| Container       | `cqw`, `cqh`, `cqi`, `cqb`           | Container element          || Percentage      | `%`                                    | Parent element             || Viewport        | `vh`, `vw`, `vmin`, `vmax`, `dvh`, `svh`, `lvh` | Viewport dimensions || Font-relative   | `em`, `rem`, `ch`, `ex`               | Font size                  || Absolute        | `px`, `cm`, `mm`, `in`, `pt`, `pc`    | Fixed physical/screen size || --------------- | -------------------------------------- | -------------------------- || Category        | Units                                  | Relative To                |## Unit Classification---CSS units define the size of properties like `width`, `font-size`, `padding`, `margin`, etc. Choosing the right unit improves responsiveness, accessibility, and maintainability.## Overview
## Overview

CSS units define the size of elements, fonts, spacing, and more. Choosing the right unit is critical for responsive, accessible design.

---

## Unit Categories

### Absolute Units

Fixed sizes that don't change regardless of context.

| Unit  | Description              | Usage                   |
| ----- | ------------------------ | ----------------------- |
| `px`  | Pixels (1/96 of 1in)    | Most common absolute unit |
| `cm`  | Centimeters              | Print stylesheets       |
| `mm`  | Millimeters              | Print stylesheets       |
| `in`  | Inches                   | Print stylesheets       |
| `pt`  | Points (1/72 of 1in)    | Print, legacy            |
| `pc`  | Picas (1pc = 12pt)       | Print, rare              |

> [!note] About `px`
> A CSS pixel is not always a physical pixel. On a 2× Retina display, 1 CSS px = 2 device pixels. CSS pixels are a **reference unit** based on viewing distance.

---

### Relative Units

Sizes relative to some other value — parent, root, or viewport.

#### `em` — Relative to Parent's Font Size

```css
.parent {
  font-size: 16px;
}

.child {
  font-size: 1.5em;     /* 16 × 1.5 = 24px */
  padding: 1em;          /* 24 × 1 = 24px (uses element's OWN computed font-size) */
  margin-bottom: 0.5em;  /* 24 × 0.5 = 12px */
}
```

> [!warning] `em` Compounding Problem
> `em` for `font-size` is relative to the **parent's** font size. Nested elements compound:
> ```css
> /* Each nested .item is 1.2× bigger */
> .item { font-size: 1.2em; }
> /* Level 1: 16 × 1.2 = 19.2px */
> /* Level 2: 19.2 × 1.2 = 23.04px */
> /* Level 3: 23.04 × 1.2 = 27.65px — getting out of hand! */
> ```

#### `rem` — Relative to Root (`<html>`) Font Size

```css
html {
  font-size: 16px; /* Default in most browsers */
}

.heading {
  font-size: 2rem;     /* 16 × 2 = 32px — always */
  margin-bottom: 1rem; /* 16 × 1 = 16px — always */
}

/* No compounding — always relative to root */
.nested .deep .heading {
  font-size: 2rem; /* Still 32px */
}
```

> [!tip] When to Use `em` vs `rem`
> - **`rem`** for most things: font-size, spacing, layout dimensions → consistent and predictable
> - **`em`** when you want sizing to scale with the element's own font-size (e.g., padding within components, icon sizing next to text)

---

### Viewport Units

Relative to the browser viewport dimensions.

| Unit    | Description                              |
| ------- | ---------------------------------------- |
| `vw`    | 1% of viewport width                    |
| `vh`    | 1% of viewport height                   |
| `vmin`  | 1% of the smaller dimension (w or h)    |
| `vmax`  | 1% of the larger dimension (w or h)     |
| `dvh`   | Dynamic viewport height (accounts for mobile URL bar) |
| `svh`   | Small viewport height (URL bar visible)  |
| `lvh`   | Large viewport height (URL bar hidden)   |

```css
/* Full-screen hero */
.hero {
  height: 100vh;
  /* Better for mobile: */
  height: 100dvh;
}

/* Viewport-based font scaling */
h1 {
  font-size: 5vw; /* Scales with viewport width */
}
```

> [!warning] Mobile `vh` Problem
> On mobile, `100vh` includes the area behind the URL bar, causing scroll. Use `100dvh` (dynamic) to account for the URL bar collapsing/expanding.

```
┌──────────────────┐
│   URL Bar (60px)  │ ← svh starts below here
├──────────────────┤
│                  │
│   Visible Area   │ ← dvh = this changes as URL bar hides
│                  │
│                  │
└──────────────────┘
│                  │ ← lvh includes this hidden area
└──────────────────┘
```

---

### Percentage `%`

Relative to the **parent element's** corresponding property.

```css
.parent {
  width: 800px;
  font-size: 20px;
}

.child {
  width: 50%;        /* 400px (50% of parent width) */
  font-size: 80%;    /* 16px (80% of parent font-size) */
  padding: 10%;      /* 80px (10% of parent WIDTH — yes, even for padding-top/bottom!) */
}
```

> [!warning] Percentage Quirk
> `padding` and `margin` percentages are **always relative to the parent's width**, even for `padding-top` and `margin-bottom`. This is actually useful for aspect ratios (legacy technique).

---

### `ch` Unit

Equal to the width of the `0` character in the element's font.

```css
/* Optimal reading width */
.article {
  max-width: 65ch; /* ~65 characters per line — ideal readability */
}

/* Input field that fits N characters */
input {
  width: 20ch; /* Roughly fits 20 characters */
}
```

---

### Container Query Units

Relative to the nearest query container.

```css
.card-wrapper {
  container-type: inline-size;
}

.card-title {
  font-size: 5cqw; /* 5% of container width */
}
```

| Unit    | Relative To                |
| ------- | -------------------------- |
| `cqw`   | 1% of container width      |
| `cqh`   | 1% of container height     |
| `cqi`   | 1% of container inline size|
| `cqb`   | 1% of container block size |
| `cqmin` | Smaller of cqi/cqb         |
| `cqmax` | Larger of cqi/cqb          |

---

## Comparison Table

| Unit   | Relative To           | Compounds? | Best For                            |
| ------ | --------------------- | ---------- | ----------------------------------- |
| `px`   | Fixed                 | No         | Borders, shadows, fine details      |
| `em`   | Parent font-size      | Yes ⚠️     | Component-internal spacing          |
| `rem`  | Root font-size        | No ✅      | Font sizes, spacing, layout         |
| `%`    | Parent dimension      | Yes        | Fluid widths, responsive layout     |
| `vw`   | Viewport width        | No         | Full-width elements, fluid fonts    |
| `vh`   | Viewport height       | No         | Full-height sections                |
| `dvh`  | Dynamic viewport height| No        | Mobile full-screen (modern)         |
| `ch`   | Width of "0"          | No         | Readable text widths, input sizing  |
| `fr`   | Available grid space  | No         | Grid column/row sizing              |

---

## When to Use Each Unit

```css
/* Font sizes — use rem */
body { font-size: 1rem; }
h1 { font-size: 2.5rem; }
small { font-size: 0.875rem; }

/* Spacing — use rem for consistency */
.section { padding: 4rem 2rem; }
.card { margin-bottom: 1.5rem; }

/* Component-internal spacing — em scales with component */
.button {
  font-size: 1rem;
  padding: 0.5em 1em;   /* Padding scales with button font size */
}
.button--large {
  font-size: 1.25rem;   /* Padding auto-scales! */
}

/* Borders, shadows — use px (don't need to scale) */
.card { border: 1px solid #ddd; }
.shadow { box-shadow: 0 2px 8px rgba(0,0,0,0.1); }

/* Widths — use %, max-width, or fr */
.container { max-width: 1200px; width: 90%; margin: 0 auto; }
.sidebar { width: 280px; } /* Fixed sidebar */
.main { flex: 1; }         /* Fluid main */

/* Full-screen — use dvh */
.hero { min-height: 100dvh; }

/* Readable lines — use ch */
.prose { max-width: 70ch; }

/* Fluid typography — use clamp with rem/vw */
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

---

## Practical: Accessible Font Sizing

```css
/* ❌ Don't: px font-size prevents user scaling */
html { font-size: 16px; }

/* ✅ Do: Use % or nothing — respects browser settings */
html { font-size: 100%; } /* = browser default, usually 16px */

/* Then use rem everywhere */
h1 { font-size: 2rem; }      /* 32px at default, scales with user prefs */
p  { font-size: 1rem; }      /* 16px at default */

/* 62.5% trick (controversial but common) */
html { font-size: 62.5%; }   /* 1rem = 10px */
h1 { font-size: 3.2rem; }    /* 32px */
p  { font-size: 1.6rem; }    /* 16px */
/* ⚠️ Downside: breaks if user changes default font-size in unusual ways */
```

---

## Interview Q&A

### Q1: What's the difference between `em` and `rem`?

> **A:** `em` is relative to the **parent element's** font-size (for `font-size` property) or the **element's own** computed font-size (for other properties like `padding`). `rem` is always relative to the **root** (`<html>`) font-size. `rem` is more predictable because it doesn't compound through nested elements.

### Q2: Why use `rem` instead of `px`?

> **A:** `rem` respects the user's browser font-size settings, making the site more accessible. If someone sets their default to 20px, all `rem`-based sizes scale proportionally. `px` is fixed and ignores this preference. Use `rem` for fonts and spacing, `px` for borders and shadows.

### Q3: What is `100vh` problem on mobile?

> **A:** On mobile browsers, `100vh` includes the space behind the collapsible URL bar, making elements taller than the visible screen and causing scroll. Solutions: use `100dvh` (dynamic viewport height), or `100svh` (small viewport height), or the JavaScript fallback `window.innerHeight`.

### Q4: When would you use `em` over `rem`?

> **A:** Use `em` when you want a property to scale with the element's own font-size. Common use: button padding — `padding: 0.5em 1em` means padding scales automatically when you change the button's `font-size`. This creates proportionally-sized components.

### Q5: What is the `ch` unit and when is it useful?

> **A:** `ch` equals the width of the `0` character in the current font. It's useful for setting readable line lengths (`max-width: 65ch` for optimal reading) and sizing input fields to fit a specific number of characters.

### Q6: What does `%` resolve against for padding and margin?

> **A:** Percentage `padding` and `margin` are always relative to the **parent's width** — even for `padding-top` and `margin-bottom`. This quirk was historically used for aspect ratio boxes (e.g., `padding-top: 56.25%` for 16:9).

---

## Key Takeaways

> [!note] Unit Decision Guide
> - **Font sizes**: `rem` (accessible, no compounding)
> - **Spacing/layout**: `rem` or `%`
> - **Borders/shadows**: `px` (fine detail, no scaling needed)
> - **Component padding**: `em` (scales with component font-size)
> - **Full viewport heights**: `dvh` (accounts for mobile bars)
> - **Reading width**: `ch`
> - **Fluid values**: `clamp(min-rem, vw, max-rem)`
> - **Grid**: `fr`
