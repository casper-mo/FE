# CSS Variables (Custom Properties)

## What Are CSS Variables?

CSS Custom Properties (CSS Variables) let you define reusable values in CSS. They follow inheritance rules, can be scoped, and can be manipulated with JavaScript.

```css
/* Declare */
:root {
  --primary-color: #3b82f6;
  --spacing-md: 16px;
  --font-body: 'Inter', sans-serif;
}

/* Use */
.button {
  background-color: var(--primary-color);
  padding: var(--spacing-md);
  font-family: var(--font-body);
}
```

---

## Declaring Variables

### Naming Convention

```css
/* Always start with -- */
:root {
  --color-primary: #3b82f6;
  --color-primary-light: #60a5fa;
  --color-primary-dark: #1d4ed8;

  --font-size-sm: 0.875rem;
  --font-size-md: 1rem;
  --font-size-lg: 1.25rem;

  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;

  --border-radius: 8px;
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.1);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.15);

  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
}
```

> [!note] Variables Are Case-Sensitive
> `--color-primary` and `--Color-Primary` are **different** variables. Convention: use lowercase with hyphens.

---

## Using `var()` with Fallbacks

```css
.element {
  /* Basic usage */
  color: var(--text-color);

  /* Fallback value — used if variable is undefined */
  color: var(--text-color, #333);

  /* Nested fallback — fallback to another variable */
  color: var(--brand-color, var(--primary-color, blue));

  /* Fallback for complex values */
  box-shadow: var(--card-shadow, 0 2px 8px rgba(0, 0, 0, 0.1));

  /* In calc() */
  padding: calc(var(--spacing-md) * 2);

  /* In shorthand */
  margin: var(--spacing-sm) var(--spacing-md);
  border: 1px solid var(--border-color, #e2e8f0);
}
```

> [!tip] Fallback Gotcha
> The fallback is only used when the variable is **not defined**. If the variable is defined but has an **invalid** value for the property, the fallback is **not** used — the property becomes `unset` instead.
> ```css
> :root { --color: 42px; } /* Invalid color value */
> .text { color: var(--color, red); } /* NOT red — becomes inherited/initial */
> ```

---

## Scope: Global vs Local

### Global Scope (`:root`)

```css
:root {
  --primary: #3b82f6;
  --font-size: 1rem;
}

/* Available everywhere */
.any-element {
  color: var(--primary);
}
```

### Local Scope (Component-Level)

```css
/* Scoped to .card and its children */
.card {
  --card-padding: 24px;
  --card-bg: white;
  --card-radius: 12px;

  padding: var(--card-padding);
  background: var(--card-bg);
  border-radius: var(--card-radius);
}

/* Variant overrides local vars */
.card--compact {
  --card-padding: 12px;
  --card-radius: 8px;
}

.card--dark {
  --card-bg: #1a1a2e;
}
```

### Inheritance Through the DOM

CSS variables inherit just like `color` or `font-family`.

```css
.parent {
  --text-color: red;
}

/* .child inherits --text-color from .parent */
.child {
  color: var(--text-color); /* red */
}

/* .grandchild also inherits */
.grandchild {
  color: var(--text-color); /* red */
}

/* Override at any level */
.child {
  --text-color: blue; /* Override for .child and its descendants */
}
```

---

## Dynamic Theming

### Dark Mode with CSS Variables

```css
/* Light theme (default) */
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --text-primary: #1a202c;
  --text-secondary: #718096;
  --border-color: #e2e8f0;
  --shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

/* Dark theme */
[data-theme="dark"] {
  --bg-primary: #1a1a2e;
  --bg-secondary: #16213e;
  --text-primary: #e2e8f0;
  --text-secondary: #a0aec0;
  --border-color: #2d3748;
  --shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
}

/* Auto dark mode based on system preference */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg-primary: #1a1a2e;
    --bg-secondary: #16213e;
    --text-primary: #e2e8f0;
    --text-secondary: #a0aec0;
    --border-color: #2d3748;
    --shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
  }
}

/* Components use variables — no theme-specific classes needed */
body {
  background: var(--bg-primary);
  color: var(--text-primary);
}

.card {
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow);
}
```

### Theme Toggle with JS

```html
<button onclick="toggleTheme()">Toggle Theme</button>
```

```javascript
function toggleTheme() {
  const html = document.documentElement;
  const current = html.getAttribute('data-theme');
  html.setAttribute('data-theme', current === 'dark' ? 'light' : 'dark');
}
```

---

## Manipulating Variables with JavaScript

```javascript
// Set a variable on :root
document.documentElement.style.setProperty('--primary-color', '#e74c3c');

// Set on a specific element
const card = document.querySelector('.card');
card.style.setProperty('--card-bg', 'lightblue');

// Get a variable's value
const value = getComputedStyle(document.documentElement)
  .getPropertyValue('--primary-color')
  .trim();

// Remove a variable
document.documentElement.style.removeProperty('--primary-color');

// Dynamic values from user input
const slider = document.querySelector('#hue-slider');
slider.addEventListener('input', (e) => {
  document.documentElement.style.setProperty('--hue', e.target.value);
});
```

```css
/* CSS that responds to JS-controlled variables */
.dynamic {
  background: hsl(var(--hue, 200), 70%, 50%);
  transform: rotate(calc(var(--scroll-progress, 0) * 360deg));
}
```

---

## Advanced Patterns

### Design Token System

```css
/* Primitive tokens (raw values) */
:root {
  --blue-50: #eff6ff;
  --blue-500: #3b82f6;
  --blue-700: #1d4ed8;
  --gray-100: #f1f5f9;
  --gray-700: #334155;
  --gray-900: #0f172a;
}

/* Semantic tokens (purpose-based) */
:root {
  --color-bg: var(--gray-100);
  --color-text: var(--gray-900);
  --color-primary: var(--blue-500);
  --color-primary-hover: var(--blue-700);
}

/* Theme swap changes semantic tokens */
[data-theme="dark"] {
  --color-bg: var(--gray-900);
  --color-text: var(--gray-100);
  --color-primary: var(--blue-500);
  --color-primary-hover: var(--blue-50);
}
```

### Component API with Variables

```css
/* Button component with customizable variables */
.btn {
  --btn-bg: var(--color-primary);
  --btn-color: white;
  --btn-padding-x: 16px;
  --btn-padding-y: 8px;
  --btn-radius: 6px;
  --btn-font-size: 1rem;

  background: var(--btn-bg);
  color: var(--btn-color);
  padding: var(--btn-padding-y) var(--btn-padding-x);
  border-radius: var(--btn-radius);
  font-size: var(--btn-font-size);
  border: none;
  cursor: pointer;
  transition: background 0.2s;
}

.btn:hover {
  filter: brightness(0.9);
}

/* Variants just override variables */
.btn--large {
  --btn-padding-x: 24px;
  --btn-padding-y: 12px;
  --btn-font-size: 1.125rem;
}

.btn--danger {
  --btn-bg: #ef4444;
}

.btn--outline {
  --btn-bg: transparent;
  --btn-color: var(--color-primary);
  border: 2px solid var(--color-primary);
}
```

### CSS Variables with `calc()`

```css
:root {
  --base-size: 4px;
}

.spacing-system {
  padding: calc(var(--base-size) * 4);       /* 16px */
  margin-bottom: calc(var(--base-size) * 6); /* 24px */
  gap: calc(var(--base-size) * 3);           /* 12px */
}

/* Responsive with multiply */
:root {
  --scale: 1;
}

@media (min-width: 768px) {
  :root { --scale: 1.2; }
}

.heading {
  font-size: calc(2rem * var(--scale));
}
```

---

## Interview Q&A

### Q1: How do CSS variables differ from Sass/LESS variables?

> **A:** CSS variables are **native**, **runtime**, and live in the DOM. They can be changed dynamically with JavaScript, respond to media queries, inherit through the DOM tree, and be scoped to elements. Sass/LESS variables are **compile-time** — they're resolved during build and produce static CSS. CSS variables enable dynamic theming; preprocessor variables cannot.

### Q2: How does inheritance work with CSS variables?

> **A:** CSS variables inherit down the DOM tree like `color` or `font-family`. A variable defined on `.parent` is available to all descendants. Any descendant can override the variable value for its own subtree. `:root` variables are global because `:root` is the top of the tree.

### Q3: What happens when a CSS variable is not defined?

> **A:** The `var()` function uses the **fallback** value: `var(--undefined, fallback)`. If no fallback is provided and the variable doesn't exist, the property using it becomes invalid and is treated as `unset` (inherited or initial).

### Q4: How would you implement a dark mode toggle with CSS variables?

> **A:** Define all colors as CSS variables on `:root`. Override them in a `[data-theme="dark"]` selector. Toggle the `data-theme` attribute on `<html>` with JavaScript: `document.documentElement.setAttribute('data-theme', 'dark')`. Components use variables and automatically update.

### Q5: Can you manipulate CSS variables with JavaScript?

> **A:** Yes. Set: `element.style.setProperty('--color', 'red')`. Get: `getComputedStyle(element).getPropertyValue('--color')`. Remove: `element.style.removeProperty('--color')`. This enables dynamic theming, scroll-driven effects, and user-controlled customization.

### Q6: What is the `var()` fallback gotcha?

> **A:** The fallback only applies when the variable is **not declared**. If the variable is declared but its value is invalid for the property (e.g., `--color: 42px` used in `color: var(--color, red)`), the fallback is **not** used — the property becomes `unset`.

---

## Key Takeaways

> [!note] CSS Variables Best Practices
> - Use `:root` for global design tokens
> - Use component-level scoping for component-specific vars
> - Always provide fallback values: `var(--x, fallback)`
> - Name with purpose: `--color-primary` not `--blue`
> - Use semantic tokens that map to primitive tokens for theming
> - Combine with `calc()` for dynamic calculations
> - Manipulate with JS for runtime theming
> - Variables are case-sensitive (`--Color` ≠ `--color`)
