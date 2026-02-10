# CSS Layers (`@layer`) for Cascade Management

## What Are CSS Layers?

`@layer` lets you **explicitly control the order of the CSS cascade**. Instead of fighting specificity wars, you declare layers in a specific order and the browser respects that order regardless of selector specificity.

```css
/* Declare layer order (first declared = lowest priority) */
@layer reset, base, components, utilities;
```

---

## How Layer Priority Works

> [!warning] Key Rule
> The **last declared layer has the highest priority**. Styles in later layers override earlier layers, **even if the earlier layer has a more specific selector**.

```css
@layer reset, base, components, utilities;

@layer reset {
  /* Lowest priority */
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }
}

@layer base {
  h1 {
    font-size: 2rem;
    font-weight: 700;
    color: #1f2937;
  }

  a {
    color: #3b82f6;
    text-decoration: underline;
  }
}

@layer components {
  .card {
    padding: 24px;
    border-radius: 8px;
    background: white;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }

  .card h1 {
    font-size: 1.5rem;  /* Overrides base h1 even though base h1 exists */
  }

  .button {
    padding: 8px 16px;
    border: none;
    border-radius: 6px;
    font-weight: 600;
    cursor: pointer;
  }
}

@layer utilities {
  /* Highest priority */
  .text-center { text-align: center; }
  .mt-4 { margin-top: 1rem; }
  .hidden { display: none; }
  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
  }
}
```

### Priority Diagram

```
Lowest priority                    Highest priority
│                                               │
▼                                               ▼
@layer reset → @layer base → @layer components → @layer utilities
                                                          │
                                               Un-layered styles (highest!)
```

> [!warning] Un-layered Styles
> Styles **not** wrapped in any `@layer` have higher priority than ALL layers. This is both powerful and dangerous — always put styles in a layer to maintain control.

---

## Organizing Layers

### Recommended Layer Structure

```css
/* 1. Declare order upfront */
@layer reset, base, tokens, components, overrides, utilities;

/* 2. Reset — normalize browser defaults */
@layer reset {
  *,
  *::before,
  *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  html {
    -webkit-text-size-adjust: 100%;
    -moz-tab-size: 4;
    tab-size: 4;
  }

  img, video, svg {
    display: block;
    max-width: 100%;
  }
}

/* 3. Base — default element styles */
@layer base {
  body {
    font-family: var(--font-sans);
    color: var(--color-text);
    background: var(--color-bg);
    line-height: 1.6;
  }

  h1, h2, h3, h4, h5, h6 {
    line-height: 1.2;
    font-weight: 700;
  }
}

/* 4. Tokens — design tokens as custom properties */
@layer tokens {
  :root {
    --color-primary: #3b82f6;
    --color-text: #1f2937;
    --color-bg: #ffffff;
    --font-sans: 'Inter', system-ui, sans-serif;
    --spacing-sm: 0.5rem;
    --spacing-md: 1rem;
    --spacing-lg: 1.5rem;
    --radius-md: 0.5rem;
  }
}

/* 5. Components — UI component styles */
@layer components {
  .card {
    padding: var(--spacing-lg);
    border-radius: var(--radius-md);
    background: var(--color-bg);
  }

  .button {
    padding: var(--spacing-sm) var(--spacing-md);
    border-radius: var(--radius-md);
    font-weight: 600;
  }
}

/* 6. Overrides — third-party library overrides */
@layer overrides {
  .react-datepicker {
    font-family: var(--font-sans);
  }
}

/* 7. Utilities — single-purpose helpers */
@layer utilities {
  .visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
  }
}
```

---

## Importing Stylesheets into Layers

You can assign entire imported stylesheets to a layer:

```css
/* Import a CSS reset into the reset layer */
@import url('reset.css') layer(reset);

/* Import a third-party library into the vendor layer */
@import url('react-datepicker.css') layer(vendor);

/* Your layers come after */
@layer vendor, base, components, utilities;
```

---

## Nested Layers

Layers can be nested for finer control:

```css
@layer components {
  @layer card {
    .card { padding: 24px; }
  }

  @layer button {
    .button { padding: 8px 16px; }
  }
}

/* Or use dot notation */
@layer components.card {
  .card { border-radius: 8px; }
}
```

---

## Integrating with Tailwind CSS

### Tailwind v3

```css
/* Tailwind v3 already uses layers */
@tailwind base;       /* → @layer base */
@tailwind components; /* → @layer components */
@tailwind utilities;  /* → @layer utilities */

/* Wrap custom styles in matching layers */
@layer components {
  .btn {
    @apply px-4 py-2 rounded-md font-semibold;
  }
}
```

### Tailwind v4

```css
@import "tailwindcss";

@layer base {
  body {
    font-family: 'Inter', sans-serif;
  }
}
```

### Custom Layer Order with Tailwind

```css
@layer reset, tailwind-base, tokens, tailwind-components, components, tailwind-utilities, utilities;

@import "tailwindcss/base" layer(tailwind-base);
@import "tailwindcss/components" layer(tailwind-components);
@import "tailwindcss/utilities" layer(tailwind-utilities);

@layer tokens {
  :root {
    --brand-primary: #3b82f6;
  }
}

@layer components {
  .custom-card {
    /* This sits between Tailwind components and utilities */
    background: var(--brand-primary);
  }
}
```

---

## Solving Specificity Wars

### The Problem (Without Layers)

```css
/* Component library */
.button.primary {
  background: blue;     /* Specificity: 0,2,0 */
}

/* Your override — DOESN'T WORK because lower specificity */
.button {
  background: green;    /* Specificity: 0,1,0 — loses! */
}
```

### The Solution (With Layers)

```css
@layer vendor, app;

@layer vendor {
  .button.primary {
    background: blue;   /* High specificity, but LOW priority (vendor layer) */
  }
}

@layer app {
  .button {
    background: green;  /* LOW specificity, but HIGH priority (app layer) — WINS! */
  }
}
```

> [!tip] The Key Insight
> Within layers, **layer order trumps specificity**. A simple selector in a later layer beats a complex selector in an earlier layer.

---

## Practical Example: Full Project Setup

```css
/* styles/layers.css */
@layer reset, tokens, base, vendor, components, pages, utilities;

/* styles/reset.css */
@layer reset {
  *, *::before, *::after { box-sizing: border-box; margin: 0; }
  html { line-height: 1.5; -webkit-text-size-adjust: 100%; }
  body { min-height: 100dvh; }
  img, picture, video, canvas, svg { display: block; max-width: 100%; }
  input, button, textarea, select { font: inherit; }
}

/* styles/tokens.css */
@layer tokens {
  :root {
    --color-primary: oklch(0.6 0.2 260);
    --color-surface: oklch(0.98 0 0);
    --radius: 0.5rem;
    --shadow-sm: 0 1px 2px oklch(0 0 0 / 0.05);
  }

  [data-theme="dark"] {
    --color-primary: oklch(0.7 0.2 260);
    --color-surface: oklch(0.15 0 0);
  }
}

/* styles/components/card.css */
@layer components {
  .card {
    background: var(--color-surface);
    border-radius: var(--radius);
    padding: 1.5rem;
    box-shadow: var(--shadow-sm);
  }
}
```

---

## Key Takeaways

> [!tip] Summary
> - `@layer` gives you **explicit control** over the CSS cascade.
> - Declare layer order upfront: `@layer reset, base, components, utilities;`
> - **Last declared = highest priority** within layers.
> - **Un-layered styles beat all layers** — always wrap styles in a layer.
> - Use `@import url(...) layer(name)` to assign third-party CSS to a layer.
> - Layers solve **specificity wars** — layer order > selector specificity.
> - Integrates well with Tailwind, component libraries, and CSS resets.
