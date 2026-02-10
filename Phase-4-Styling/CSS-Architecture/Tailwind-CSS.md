# Tailwind CSS: Design System, Custom Config & Plugins

## Utility-First Approach

Tailwind CSS is a **utility-first** CSS framework. Instead of writing custom CSS, you compose styles directly in your markup using small, single-purpose classes.

```html
<!-- Traditional CSS approach -->
<button class="btn btn-primary">Click me</button>

<!-- Tailwind utility-first approach -->
<button class="bg-blue-500 text-white px-4 py-2 rounded-md font-semibold
               hover:bg-blue-600 transition-colors">
  Click me
</button>
```

> [!tip] Why Utility-First?
> - **No naming fatigue** — skip the "what do I call this class?" problem.
> - **No dead CSS** — unused utilities are purged automatically.
> - **Consistency** — uses a constrained design system (spacing scale, color palette).
> - **Fast iteration** — change styles without switching files.

---

## `tailwind.config.js` Customization

### Basic Configuration

```js
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './src/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        brand: {
          50:  '#eff6ff',
          100: '#dbeafe',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          900: '#1e3a5f',
        },
        accent: '#f59e0b',
      },
      spacing: {
        '18': '4.5rem',
        '88': '22rem',
        '128': '32rem',
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      fontSize: {
        '2xs': ['0.625rem', { lineHeight: '0.75rem' }],
      },
      borderRadius: {
        '4xl': '2rem',
      },
      boxShadow: {
        'soft': '0 2px 15px -3px rgba(0, 0, 0, 0.07)',
      },
    },
  },
  plugins: [],
};
```

> [!warning] `extend` vs Overriding
> Put customizations inside `theme.extend` to **add** to defaults. Putting them directly under `theme` will **replace** the entire category.

### Custom Screens (Breakpoints)

```js
theme: {
  screens: {
    'xs': '475px',
    'sm': '640px',
    'md': '768px',
    'lg': '1024px',
    'xl': '1280px',
    '2xl': '1536px',
  },
}
```

---

## Custom Plugins

```js
// tailwind.config.js
const plugin = require('tailwindcss/plugin');

module.exports = {
  plugins: [
    // Official plugins
    require('@tailwindcss/typography'),
    require('@tailwindcss/forms'),
    require('@tailwindcss/container-queries'),

    // Custom plugin
    plugin(function ({ addUtilities, addComponents, theme }) {
      // Add custom utilities
      addUtilities({
        '.text-balance': {
          'text-wrap': 'balance',
        },
        '.scrollbar-hide': {
          '-ms-overflow-style': 'none',
          'scrollbar-width': 'none',
          '&::-webkit-scrollbar': {
            display: 'none',
          },
        },
      });

      // Add custom components
      addComponents({
        '.card': {
          backgroundColor: theme('colors.white'),
          borderRadius: theme('borderRadius.lg'),
          padding: theme('spacing.6'),
          boxShadow: theme('boxShadow.md'),
        },
      });
    }),
  ],
};
```

---

## The `@apply` Directive

`@apply` extracts repeated utility patterns into custom CSS classes:

```css
/* globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn {
    @apply px-4 py-2 rounded-md font-semibold transition-colors;
  }

  .btn-primary {
    @apply btn bg-blue-500 text-white hover:bg-blue-600;
  }

  .btn-secondary {
    @apply btn bg-gray-200 text-gray-800 hover:bg-gray-300;
  }
}
```

> [!warning] When to Avoid `@apply`
> Tailwind's creator Adam Wathan says: **"Don't use `@apply` just to make the HTML cleaner."** It defeats the purpose of utility-first. Only use it when:
> - You're creating reusable component classes for a design system
> - You need to style elements you don't control (markdown content, CMS output)
> - You're working with third-party libraries
>
> In React, just create a component instead of using `@apply`.

---

## Dark Mode Configuration

### Class-Based (Recommended)

```js
// tailwind.config.js
module.exports = {
  darkMode: 'class', // or 'media' for OS preference
};
```

```html
<!-- Toggle with class on html/body -->
<html class="dark">
  <body class="bg-white dark:bg-gray-900">
    <h1 class="text-gray-900 dark:text-white">Hello</h1>
    <p class="text-gray-600 dark:text-gray-300">Welcome to dark mode</p>
  </body>
</html>
```

### Using `selector` Strategy (Tailwind v3.4+)

```js
darkMode: ['selector', '[data-theme="dark"]'],
```

```html
<html data-theme="dark">
  <!-- dark: variants now active -->
</html>
```

---

## Tailwind with Next.js Setup

```bash
npx create-next-app@latest my-app
# Select "Yes" for Tailwind CSS when prompted
```

Manual setup:

```bash
npm install -D tailwindcss @tailwindcss/postcss postcss
```

```js
// postcss.config.js
module.exports = {
  plugins: {
    '@tailwindcss/postcss': {},
  },
};
```

```css
/* app/globals.css */
@import "tailwindcss";
```

> [!tip] Tailwind v4 (Latest)
> Tailwind v4 uses a CSS-first configuration approach. Instead of `tailwind.config.js`, you configure everything in CSS:
> ```css
> @import "tailwindcss";
> @theme {
>   --color-brand: #3b82f6;
>   --font-sans: 'Inter', sans-serif;
> }
> ```

---

## Responsive Design Utilities

Tailwind uses a **mobile-first** breakpoint system:

| Prefix | Min Width | CSS |
|--------|-----------|-----|
| (none) | 0px | Default (mobile) |
| `sm:` | 640px | `@media (min-width: 640px)` |
| `md:` | 768px | `@media (min-width: 768px)` |
| `lg:` | 1024px | `@media (min-width: 1024px)` |
| `xl:` | 1280px | `@media (min-width: 1280px)` |
| `2xl:` | 1536px | `@media (min-width: 1536px)` |

```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
  <div class="p-4 sm:p-6">
    <h2 class="text-lg md:text-xl lg:text-2xl font-bold">
      Responsive Card
    </h2>
    <p class="text-sm md:text-base text-gray-600">
      This layout adapts to screen size.
    </p>
  </div>
</div>
```

### Container Queries (Plugin)

```html
<div class="@container">
  <div class="flex flex-col @md:flex-row @lg:gap-8">
    <div class="@md:w-1/3">Sidebar</div>
    <div class="@md:w-2/3">Main Content</div>
  </div>
</div>
```

---

## Useful Patterns

### Arbitrary Values

```html
<div class="top-[117px] bg-[#1da1f2] grid-cols-[1fr_2fr_1fr]">
  Custom values on the fly
</div>
```

### Group and Peer Modifiers

```html
<!-- Group: parent state affects children -->
<div class="group rounded-lg p-4 hover:bg-blue-50">
  <h3 class="group-hover:text-blue-600">Card Title</h3>
  <p class="group-hover:text-blue-400">Description</p>
</div>

<!-- Peer: sibling state affects another sibling -->
<input class="peer" type="email" placeholder="Email" />
<p class="hidden peer-invalid:block text-red-500">Invalid email</p>
```

---

## Key Takeaways

> [!tip] Summary
> - **Utility-first** eliminates the need for custom CSS in most cases.
> - Customize everything in `tailwind.config.js` — colors, spacing, fonts, screens.
> - Write **custom plugins** for reusable patterns and project-specific utilities.
> - Use `@apply` sparingly — prefer React components for abstraction.
> - Use `dark:` variant with `darkMode: 'class'` for theme switching.
> - Tailwind is **mobile-first** — design for small screens, then add `sm:`, `md:`, etc.
> - Next.js has first-class Tailwind support — it works out of the box.
