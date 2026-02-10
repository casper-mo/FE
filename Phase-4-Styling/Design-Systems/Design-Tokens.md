# Design Tokens

## What Are Design Tokens?

Design tokens are the **smallest, indivisible design decisions** — colors, spacing, typography, shadows, borders — stored as **platform-agnostic data**. They're the source of truth that bridges design tools (Figma) and code (CSS/JS).

> [!tip] Why Tokens?
> Change `--color-primary` in one place → updates across web, iOS, Android. Tokens create a single source of truth for all platforms.

---

## Token Categories

### Tier 1: Primitive Tokens (Raw Values)

```css
/* Raw palette — not used directly in components */
:root {
  --blue-50: #eff6ff;
  --blue-100: #dbeafe;
  --blue-200: #bfdbfe;
  --blue-300: #93c5fd;
  --blue-400: #60a5fa;
  --blue-500: #3b82f6;
  --blue-600: #2563eb;
  --blue-700: #1d4ed8;
  --blue-800: #1e40af;
  --blue-900: #1e3a8a;

  --gray-50: #f9fafb;
  --gray-100: #f3f4f6;
  --gray-200: #e5e7eb;
  --gray-300: #d1d5db;
  --gray-400: #9ca3af;
  --gray-500: #6b7280;
  --gray-600: #4b5563;
  --gray-700: #374151;
  --gray-800: #1f2937;
  --gray-900: #111827;

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-10: 2.5rem;
  --space-12: 3rem;
  --space-16: 4rem;
}
```

### Tier 2: Semantic Tokens (Purpose-Driven)

```css
/* Semantic — references primitives, describes purpose */
:root {
  /* Colors */
  --color-primary: var(--blue-600);
  --color-primary-hover: var(--blue-700);
  --color-primary-active: var(--blue-800);
  --color-secondary: var(--gray-100);
  --color-secondary-hover: var(--gray-200);

  --color-text-primary: var(--gray-900);
  --color-text-secondary: var(--gray-500);
  --color-text-muted: var(--gray-400);
  --color-text-inverse: white;

  --color-bg-primary: white;
  --color-bg-secondary: var(--gray-50);
  --color-bg-tertiary: var(--gray-100);

  --color-border: var(--gray-200);
  --color-border-strong: var(--gray-300);

  --color-success: #16a34a;
  --color-warning: #d97706;
  --color-error: #dc2626;
  --color-info: var(--blue-500);

  /* Spacing */
  --spacing-xs: var(--space-1);
  --spacing-sm: var(--space-2);
  --spacing-md: var(--space-4);
  --spacing-lg: var(--space-6);
  --spacing-xl: var(--space-8);
  --spacing-2xl: var(--space-12);
  --spacing-3xl: var(--space-16);

  /* Typography */
  --font-family-sans: "Inter", system-ui, sans-serif;
  --font-family-mono: "JetBrains Mono", monospace;

  --font-size-xs: 0.75rem;
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
  --font-size-xl: 1.25rem;
  --font-size-2xl: 1.5rem;
  --font-size-3xl: 1.875rem;
  --font-size-4xl: 2.25rem;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
  --shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1);

  /* Borders */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;
}
```

### Tier 3: Component Tokens

```css
/* Component-specific — references semantic tokens */
:root {
  --button-bg: var(--color-primary);
  --button-bg-hover: var(--color-primary-hover);
  --button-text: var(--color-text-inverse);
  --button-radius: var(--radius-md);
  --button-padding-x: var(--spacing-md);
  --button-padding-y: var(--spacing-sm);

  --input-bg: var(--color-bg-primary);
  --input-border: var(--color-border);
  --input-border-focus: var(--color-primary);
  --input-radius: var(--radius-md);
  --input-padding: var(--spacing-sm) var(--spacing-md);

  --card-bg: var(--color-bg-primary);
  --card-border: var(--color-border);
  --card-radius: var(--radius-lg);
  --card-padding: var(--spacing-lg);
  --card-shadow: var(--shadow-sm);
}
```

> [!tip] Token Tiers
> `Primitive → Semantic → Component` is the standard three-tier model. Components reference semantic tokens, semantic tokens reference primitives. **Never skip tiers**.

---

## Token Formats

### JSON (Platform-Agnostic)

```json
{
  "color": {
    "primary": {
      "$value": "#2563eb",
      "$type": "color",
      "$description": "Primary brand color"
    },
    "text": {
      "primary": {
        "$value": "#111827",
        "$type": "color"
      },
      "secondary": {
        "$value": "#6b7280",
        "$type": "color"
      }
    }
  },
  "spacing": {
    "sm": {
      "$value": "0.5rem",
      "$type": "dimension"
    },
    "md": {
      "$value": "1rem",
      "$type": "dimension"
    }
  }
}
```

---

## Style Dictionary

Style Dictionary transforms token JSON into platform-specific outputs:

```js
// style-dictionary.config.js
module.exports = {
  source: ["tokens/**/*.json"],
  platforms: {
    css: {
      transformGroup: "css",
      buildPath: "build/css/",
      files: [
        {
          destination: "variables.css",
          format: "css/variables",
          options: {
            selector: ":root",
          },
        },
      ],
    },
    js: {
      transformGroup: "js",
      buildPath: "build/js/",
      files: [
        {
          destination: "tokens.js",
          format: "javascript/es6",
        },
      ],
    },
    typescript: {
      transformGroup: "js",
      buildPath: "build/ts/",
      files: [
        {
          destination: "tokens.ts",
          format: "javascript/es6",
        },
        {
          destination: "tokens.d.ts",
          format: "typescript/es6-declarations",
        },
      ],
    },
  },
};
```

```bash
# Build all platforms
npx style-dictionary build

# Output:
# build/css/variables.css   → CSS custom properties
# build/js/tokens.js        → JS constants
# build/ts/tokens.ts        → TypeScript constants
```

---

## Figma → Code Pipeline

```
┌──────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────┐
│  Figma   │───▶│ Tokens Studio│───▶│ Style        │───▶│ CSS/JS/  │
│ Variables│    │ (plugin)     │    │ Dictionary   │    │ iOS/And. │
└──────────┘    └──────────────┘    └──────────────┘    └──────────┘
```

1. **Figma Variables** — designers define tokens in Figma
2. **Tokens Studio** — plugin exports tokens as JSON (supports GitHub sync)
3. **Style Dictionary** — transforms JSON to CSS variables, JS, Swift, Kotlin
4. **CI/CD** — automate build on token changes

```yaml
# .github/workflows/tokens.yml
name: Build Tokens

on:
  push:
    paths:
      - "tokens/**"

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx style-dictionary build
      - run: npm publish
```

---

## Dark Mode with Semantic Tokens

```css
:root {
  --color-bg-primary: white;
  --color-bg-secondary: var(--gray-50);
  --color-text-primary: var(--gray-900);
  --color-text-secondary: var(--gray-500);
  --color-border: var(--gray-200);
}

.dark {
  --color-bg-primary: var(--gray-900);
  --color-bg-secondary: var(--gray-800);
  --color-text-primary: var(--gray-50);
  --color-text-secondary: var(--gray-400);
  --color-border: var(--gray-700);
}

/* Components reference semantic tokens — automatically adapt to dark mode */
.card {
  background: var(--color-bg-primary);
  color: var(--color-text-primary);
  border: 1px solid var(--color-border);
}
```

> [!warning] Don't Reference Primitives in Components
> Writing `background: var(--gray-900)` in a component bypasses the semantic layer and breaks theming. Always use semantic tokens: `var(--color-bg-primary)`.

---

## Key Takeaways

> [!tip] Summary
>
> - Design tokens are **atomic design decisions** stored as platform-agnostic data.
> - Three tiers: **Primitive → Semantic → Component**. Never skip tiers.
> - Use **CSS custom properties** for web delivery.
> - **Style Dictionary** transforms tokens JSON to CSS, JS, TypeScript, iOS, Android.
> - **Tokens Studio** (Figma plugin) bridges designer ↔ developer workflow.
> - Semantic tokens enable **dark mode** by swapping values at the semantic layer.
> - Automate the pipeline: Figma → Git → Style Dictionary → publish.
