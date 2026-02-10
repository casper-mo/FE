# Responsive Design: Fluid Typography, `clamp()`, Container Queries

## Modern Responsive Design

Modern responsive design goes beyond media queries. It uses **fluid mathematics**, **intrinsic sizing**, and **container queries** to create layouts that adapt smoothly at every size.

---

## `clamp()` for Fluid Sizing

`clamp(min, preferred, max)` lets you define a value that **scales fluidly** between a minimum and maximum.

```css
.title {
  /* Minimum 1.5rem, scales with viewport, maximum 3rem */
  font-size: clamp(1.5rem, 4vw, 3rem);
}

.container {
  /* Fluid padding: at least 1rem, at most 4rem */
  padding-inline: clamp(1rem, 5vw, 4rem);
}

.card {
  /* Fluid width */
  inline-size: clamp(300px, 50vw, 600px);
}
```

### How `clamp()` Works

```
clamp(MIN, PREFERRED, MAX)

If PREFERRED < MIN  →  returns MIN
If PREFERRED > MAX  →  returns MAX
Otherwise           →  returns PREFERRED
```

> [!tip] Think of It As
> `clamp()` is shorthand for:
> ```css
> max(MIN, min(PREFERRED, MAX))
> ```

---

## `min()` and `max()` Functions

### `min()` — Returns the Smallest Value

```css
.container {
  /* Never wider than 1200px, but shrinks on small screens */
  width: min(1200px, 100% - 2rem);
}

.sidebar {
  /* Whichever is smaller: 400px or 30% of viewport */
  width: min(400px, 30vw);
}
```

### `max()` — Returns the Largest Value

```css
.input {
  /* At least 200px wide, even if percentage would be smaller */
  width: max(200px, 50%);
}

.text {
  /* Never smaller than 1rem, even at narrow viewports */
  font-size: max(1rem, 2vw);
}
```

### Combining Both

```css
.element {
  /* Same as clamp(1rem, 4vw, 3rem) */
  font-size: max(1rem, min(4vw, 3rem));
}
```

---

## Fluid Typography Formula

The classic formula for fluid typography scales **linearly** between two viewport widths:

```
font-size = min-size + (max-size - min-size) × ((viewport-width - min-viewport) / (max-viewport - min-viewport))
```

### Using `clamp()` (Simplified)

```css
/* Typography Scale */
:root {
  /* Body: 16px → 20px between 320px and 1200px viewports */
  --text-body: clamp(1rem, 0.909rem + 0.45vw, 1.25rem);

  /* H1: 28px → 56px */
  --text-h1: clamp(1.75rem, 1.114rem + 3.18vw, 3.5rem);

  /* H2: 24px → 40px */
  --text-h2: clamp(1.5rem, 1.045rem + 2.27vw, 2.5rem);

  /* H3: 20px → 28px */
  --text-h3: clamp(1.25rem, 1.023rem + 1.14vw, 1.75rem);

  /* Small: 14px → 16px */
  --text-sm: clamp(0.875rem, 0.818rem + 0.28vw, 1rem);
}

body {
  font-size: var(--text-body);
}

h1 { font-size: var(--text-h1); }
h2 { font-size: var(--text-h2); }
h3 { font-size: var(--text-h3); }
small { font-size: var(--text-sm); }
```

> [!tip] Fluid Type Calculator
> Use [utopia.fyi](https://utopia.fyi) to generate fluid type scales. It calculates the `clamp()` values for you based on min/max viewport and font sizes.

---

## CSS Custom Properties + `clamp()`

Define a fluid spacing scale with custom properties:

```css
:root {
  --space-xs:  clamp(0.25rem, 0.2rem + 0.25vw, 0.5rem);
  --space-sm:  clamp(0.5rem, 0.4rem + 0.5vw, 0.75rem);
  --space-md:  clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --space-lg:  clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
  --space-xl:  clamp(2rem, 1.5rem + 2.5vw, 4rem);
  --space-2xl: clamp(3rem, 2rem + 5vw, 6rem);
}

.section {
  padding-block: var(--space-xl);
  padding-inline: var(--space-lg);
}

.card {
  padding: var(--space-md);
  gap: var(--space-sm);
  border-radius: var(--space-xs);
}

.stack > * + * {
  margin-block-start: var(--space-md);
}
```

### Fluid Container

```css
.container {
  inline-size: min(var(--container-max, 1200px), 100% - var(--space-lg) * 2);
  margin-inline: auto;
}

/* Variant */
.container--narrow {
  --container-max: 768px;
}

.container--wide {
  --container-max: 1440px;
}
```

---

## Container Queries for Component-Level Responsive Design

Media queries respond to the **viewport**. Container queries respond to the **component's container**.

### Setup

```css
.card-grid {
  container-type: inline-size;
  container-name: cards;
  display: grid;
  gap: var(--space-md);
}

/* 1 column by default */
.card-grid {
  grid-template-columns: 1fr;
}

/* 2 columns when container is wide enough */
@container cards (min-width: 500px) {
  .card-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* 3 columns in wider containers */
@container cards (min-width: 800px) {
  .card-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

### Responsive Card Component

```css
.card-wrapper {
  container: card / inline-size;
}

.card {
  display: grid;
  gap: var(--space-sm);
  padding: var(--space-md);
}

/* Compact card */
@container card (max-width: 300px) {
  .card {
    grid-template-columns: 1fr;
    text-align: center;
  }

  .card__image {
    aspect-ratio: 16 / 9;
  }

  .card__title {
    font-size: var(--text-sm);
  }
}

/* Medium card */
@container card (min-width: 301px) and (max-width: 599px) {
  .card {
    grid-template-columns: 120px 1fr;
    align-items: center;
  }

  .card__image {
    aspect-ratio: 1;
    border-radius: 8px;
  }
}

/* Large card */
@container card (min-width: 600px) {
  .card {
    grid-template-columns: 250px 1fr;
    gap: var(--space-lg);
  }

  .card__description {
    display: block; /* Hidden in smaller sizes */
  }
}
```

---

## Modern Breakpoint Strategies

### Traditional Breakpoints (Still Valid)

```css
/* Mobile-first */
.layout {
  display: grid;
  grid-template-columns: 1fr;
}

@media (min-width: 768px) {
  .layout {
    grid-template-columns: 250px 1fr;
  }
}

@media (min-width: 1024px) {
  .layout {
    grid-template-columns: 300px 1fr 250px;
  }
}
```

### Content-Driven Breakpoints

Instead of device breakpoints, use breakpoints where **content breaks**:

```css
.article {
  inline-size: min(65ch, 100%);  /* Never wider than 65 characters */
  margin-inline: auto;
}

/* Only add sidebar when there's enough room */
@media (min-width: 60rem) {
  .article-layout {
    display: grid;
    grid-template-columns: 1fr min(65ch, 70%) 1fr;
  }
}
```

### Intrinsic Sizing (No Breakpoints Needed)

```css
/* Auto-fit grid — columns wrap automatically */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(250px, 100%), 1fr));
  gap: var(--space-md);
}

/* Flexbox wrap */
.flex-wrap {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-md);
}

.flex-wrap > * {
  flex: 1 1 300px; /* Grow, shrink, min 300px before wrapping */
}
```

> [!tip] The Ideal Approach
> Combine all three:
> 1. **Intrinsic layouts** (auto-fit, flex-wrap) for most grids
> 2. **Container queries** for component-level responsiveness
> 3. **Media queries** only for major layout shifts (sidebar, navigation, etc.)

---

## Complete Example: Responsive Page

```css
:root {
  --text-body: clamp(1rem, 0.909rem + 0.45vw, 1.25rem);
  --text-h1: clamp(1.75rem, 1.114rem + 3.18vw, 3.5rem);
  --space-md: clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --space-lg: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
}

body {
  font-size: var(--text-body);
  line-height: 1.6;
}

.page {
  inline-size: min(1400px, 100% - var(--space-md) * 2);
  margin-inline: auto;
  padding-block: var(--space-lg);
}

.hero h1 {
  font-size: var(--text-h1);
  text-wrap: balance;
}

.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr));
  gap: var(--space-lg);
  container-type: inline-size;
}

@container (min-width: 500px) {
  .feature-card {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: var(--space-md);
  }
}
```

---

## Key Takeaways

> [!tip] Summary
> - `clamp()` creates **fluid values** that scale between a min and max — use for typography, spacing, and sizing.
> - `min()` and `max()` are building blocks for responsive calculations.
> - Define a **fluid spacing and type scale** with CSS custom properties.
> - Use **container queries** for component-level responsive design — components adapt to their container, not the viewport.
> - Prefer **intrinsic layouts** (auto-fit, flex-wrap) that don't need breakpoints.
> - Use media queries for **major layout shifts** only, not for every responsive adjustment.
> - Tools like [utopia.fyi](https://utopia.fyi) can generate fluid scales for you.
