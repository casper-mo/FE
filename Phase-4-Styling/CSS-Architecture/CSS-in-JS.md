# CSS-in-JS: Trade-offs & Comparison

## Overview

CSS-in-JS libraries let you write CSS directly in JavaScript, providing **colocation**, **dynamic styling**, and **scoping**. But they come with trade-offs around performance, SSR, and bundle size.

---

## styled-components

Uses **tagged template literals** to create styled React components.

### Basic Usage

```tsx
import styled from 'styled-components';

const Button = styled.button`
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;

  background-color: ${(props) => (props.$primary ? '#3b82f6' : '#e5e7eb')};
  color: ${(props) => (props.$primary ? '#fff' : '#1f2937')};

  &:hover {
    background-color: ${(props) => (props.$primary ? '#2563eb' : '#d1d5db')};
  }
`;

function App() {
  return (
    <>
      <Button $primary>Save</Button>
      <Button>Cancel</Button>
    </>
  );
}
```

> [!tip] Transient Props
> Prefix props with `$` (e.g., `$primary`) to prevent them from being passed to the DOM element.

### Theming

```tsx
import { ThemeProvider } from 'styled-components';

const theme = {
  colors: {
    primary: '#3b82f6',
    text: '#1f2937',
    background: '#ffffff',
  },
  spacing: {
    sm: '8px',
    md: '16px',
    lg: '24px',
  },
};

const Card = styled.div`
  background: ${({ theme }) => theme.colors.background};
  padding: ${({ theme }) => theme.spacing.lg};
  color: ${({ theme }) => theme.colors.text};
`;

function App() {
  return (
    <ThemeProvider theme={theme}>
      <Card>Themed content</Card>
    </ThemeProvider>
  );
}
```

### Extending Styles

```tsx
const BaseButton = styled.button`
  padding: 8px 16px;
  border-radius: 6px;
  font-weight: 600;
`;

const PrimaryButton = styled(BaseButton)`
  background: #3b82f6;
  color: white;
`;

const DangerButton = styled(BaseButton)`
  background: #ef4444;
  color: white;
`;
```

---

## Emotion

Emotion offers two approaches: the **`css` prop** and the **`styled` API**.

### `css` Prop

```tsx
/** @jsxImportSource @emotion/react */
import { css } from '@emotion/react';

const cardStyle = css`
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
`;

const headingStyle = css`
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 8px;
`;

function Card({ title, children }) {
  return (
    <div css={cardStyle}>
      <h2 css={headingStyle}>{title}</h2>
      {children}
    </div>
  );
}
```

### `styled` API (Similar to styled-components)

```tsx
import styled from '@emotion/styled';

const Container = styled.div`
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 ${({ compact }) => (compact ? '16px' : '24px')};
`;
```

### Object Styles

```tsx
import { css } from '@emotion/react';

const buttonStyles = css({
  padding: '8px 16px',
  borderRadius: '6px',
  fontWeight: 600,
  border: 'none',
  cursor: 'pointer',
});
```

> [!tip] Emotion vs styled-components
> - Emotion has a smaller bundle size (~7KB vs ~12KB).
> - The `css` prop is more flexible — no need to create a new component for every styled element.
> - Emotion supports both string and object syntax.

---

## Panda CSS: Zero-Runtime CSS-in-JS

Panda CSS extracts styles at **build time** — no runtime JavaScript for styling.

### Setup

```bash
npm install -D @pandacss/dev
npx panda init
```

### Usage

```tsx
import { css } from '../styled-system/css';

function Button({ children }) {
  return (
    <button
      className={css({
        padding: '8px 16px',
        borderRadius: '6px',
        fontWeight: 'semibold',
        bg: 'blue.500',
        color: 'white',
        cursor: 'pointer',
        _hover: {
          bg: 'blue.600',
        },
      })}
    >
      {children}
    </button>
  );
}
```

### Recipes (Variants)

```ts
// panda.config.ts
import { defineConfig } from '@pandacss/dev';

export default defineConfig({
  theme: {
    extend: {
      recipes: {
        button: {
          base: {
            padding: '8px 16px',
            borderRadius: '6px',
            fontWeight: 'semibold',
            cursor: 'pointer',
          },
          variants: {
            variant: {
              primary: { bg: 'blue.500', color: 'white' },
              secondary: { bg: 'gray.200', color: 'gray.800' },
            },
            size: {
              sm: { fontSize: 'sm', padding: '4px 8px' },
              md: { fontSize: 'md', padding: '8px 16px' },
              lg: { fontSize: 'lg', padding: '12px 24px' },
            },
          },
          defaultVariants: {
            variant: 'primary',
            size: 'md',
          },
        },
      },
    },
  },
});
```

```tsx
import { button } from '../styled-system/recipes';

<button className={button({ variant: 'primary', size: 'lg' })}>
  Click me
</button>
```

> [!tip] Zero-Runtime Advantage
> Panda CSS generates actual CSS files at build time. No runtime style injection means **better performance**, easier SSR, and smaller JavaScript bundles.

---

## Pros & Cons of CSS-in-JS

### Pros

| Benefit | Details |
|---------|---------|
| **Colocation** | Styles live with the component — easy to find, move, delete |
| **Dynamic styles** | Use props, state, and theme values directly in styles |
| **Scoping** | Styles are automatically scoped to the component |
| **Theming** | Built-in theme providers and design token access |
| **TypeScript support** | Full type safety for props and theme values |

### Cons

| Drawback | Details |
|----------|---------|
| **Runtime cost** | styled-components/Emotion inject styles at runtime (except Panda) |
| **SSR complexity** | Requires extra setup to extract styles on the server |
| **Bundle size** | Library code adds to your JS bundle |
| **Debugging** | Generated class names are hard to read in DevTools |
| **React Server Components** | Runtime CSS-in-JS doesn't work in RSC (Next.js App Router) |

> [!warning] CSS-in-JS and React Server Components
> Runtime CSS-in-JS libraries (styled-components, Emotion) require client-side JavaScript. They **cannot be used in Server Components** in Next.js App Router. Options:
> - Mark components with `'use client'`
> - Switch to zero-runtime solutions (Panda CSS, Tailwind, CSS Modules)

---

## When to Use What?

| Approach | Best For |
|----------|----------|
| **CSS Modules** | Simple scoping, no runtime cost, works everywhere |
| **Tailwind CSS** | Rapid prototyping, utility-first, design constraint system |
| **styled-components / Emotion** | Complex theming, dynamic styles, existing projects |
| **Panda CSS** | CSS-in-JS DX with zero runtime, RSC-compatible |
| **Vanilla CSS** | Simple projects, global styles, maximum performance |

### Decision Flow

```
Need dynamic styles based on props?
├── Yes → Many dynamic values? 
│   ├── Yes → styled-components / Emotion (with 'use client')
│   └── No → Tailwind + conditional classes or CSS variables
└── No → Need scoping?
    ├── Yes → CSS Modules or Tailwind
    └── No → Global CSS
```

---

## Key Takeaways

> [!tip] Summary
> - **styled-components** and **Emotion** offer great DX but add runtime cost.
> - **Panda CSS** gives CSS-in-JS ergonomics with zero runtime — best of both worlds.
> - Runtime CSS-in-JS **breaks** in React Server Components — use `'use client'` or switch tools.
> - For new projects with Next.js App Router, prefer **Tailwind**, **CSS Modules**, or **Panda CSS**.
> - The industry is moving toward **zero-runtime** solutions.
