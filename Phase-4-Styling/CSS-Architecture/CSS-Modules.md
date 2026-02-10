# CSS Modules: Scoping & Composition

## What Are CSS Modules?

CSS Modules are CSS files where **all class names are locally scoped by default**. The build tool (Webpack, Vite, etc.) transforms class names into unique hashes, preventing style collisions across components.

```
/* Button.module.css */
.button {
  padding: 8px 16px;
  border-radius: 4px;
  font-weight: 600;
}

.primary {
  background: #3b82f6;
  color: white;
}

.secondary {
  background: #e5e7eb;
  color: #1f2937;
}
```

> [!tip] How It Works
> When you import a CSS Module, you get a JavaScript object mapping original class names to unique generated names:
> `.button` → `.Button_button__x7f2a`

---

## Usage in React

```tsx
import styles from './Button.module.css';

function Button({ variant = 'primary', children }) {
  return (
    <button className={`${styles.button} ${styles[variant]}`}>
      {children}
    </button>
  );
}
```

### Combining Multiple Classes

Use template literals or a utility like `clsx`:

```tsx
import clsx from 'clsx';
import styles from './Card.module.css';

function Card({ highlighted, className }) {
  return (
    <div className={clsx(styles.card, highlighted && styles.highlighted, className)}>
      {/* content */}
    </div>
  );
}
```

---

## The `composes` Keyword

CSS Modules support **composition** — reusing styles from other classes or files.

### Composing from the Same File

```css
/* Typography.module.css */
.base {
  font-family: 'Inter', sans-serif;
  line-height: 1.5;
}

.heading {
  composes: base;
  font-size: 2rem;
  font-weight: 700;
}

.body {
  composes: base;
  font-size: 1rem;
  font-weight: 400;
}
```

### Composing from Another File

```css
/* Button.module.css */
.button {
  composes: resetButton from './reset.module.css';
  padding: 8px 16px;
  border-radius: 4px;
}
```

> [!warning] `composes` Limitations
> - `composes` must appear **before** any other declarations in the rule.
> - It only works at build time — the styles are merged, not inherited at runtime.

---

## Global Styles with `:global`

Sometimes you need to target a global class (e.g., from a third-party library):

```css
/* Layout.module.css */
.container {
  max-width: 1200px;
  margin: 0 auto;
}

/* Escape local scoping for a specific selector */
:global(.react-datepicker) {
  font-family: inherit;
}

/* Mix local and global */
.container :global(.highlight) {
  background: yellow;
}
```

You can also make an entire block global:

```css
:global {
  .some-library-class {
    color: red;
  }
}
```

---

## CSS Modules in Next.js

Next.js supports CSS Modules **out of the box** — no configuration needed.

```
components/
  Header/
    Header.tsx
    Header.module.css
```

```css
/* Header.module.css */
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  border-bottom: 1px solid #e5e7eb;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
}

.nav {
  display: flex;
  gap: 24px;
}

.navLink {
  color: #4b5563;
  text-decoration: none;
  transition: color 0.2s;
}

.navLink:hover {
  color: #111827;
}
```

```tsx
// Header.tsx
import styles from './Header.module.css';
import Link from 'next/link';

export function Header() {
  return (
    <header className={styles.header}>
      <div className={styles.logo}>MyApp</div>
      <nav className={styles.nav}>
        <Link href="/" className={styles.navLink}>Home</Link>
        <Link href="/about" className={styles.navLink}>About</Link>
        <Link href="/blog" className={styles.navLink}>Blog</Link>
      </nav>
    </header>
  );
}
```

> [!tip] Next.js Convention
> The file **must** end in `.module.css`. Regular `.css` files in Next.js are treated as global styles and can only be imported in `_app.tsx` or `layout.tsx`.

---

## CSS Modules + TypeScript (Typed CSS Modules)

By default, `import styles from './Foo.module.css'` has type `any`. You can generate type definitions:

### Option 1: `typed-css-modules`

```bash
npm install -D typed-css-modules
npx tcm src/
```

This generates `.d.ts` files:

```ts
// Button.module.css.d.ts
declare const styles: {
  readonly button: string;
  readonly primary: string;
  readonly secondary: string;
};
export default styles;
```

### Option 2: `typescript-plugin-css-modules`

```bash
npm install -D typescript-plugin-css-modules
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "plugins": [
      { "name": "typescript-plugin-css-modules" }
    ]
  }
}
```

> [!tip] VS Code Integration
> Add `"typescript.tsserver.pluginPaths": ["typescript-plugin-css-modules"]` to your VS Code settings for autocomplete in CSS Module imports.

### Option 3: Global Declaration (Quick & Dirty)

```ts
// src/types/css.d.ts
declare module '*.module.css' {
  const classes: { readonly [key: string]: string };
  export default classes;
}
```

---

## Best Practices

| Practice | Details |
|---|---|
| Use camelCase class names | `navLink` instead of `nav-link` — easier in JS |
| One module per component | Co-locate `Component.module.css` with `Component.tsx` |
| Avoid deep nesting | Keep selectors flat — CSS Modules already scope for you |
| Use `composes` for shared styles | Instead of duplicating or creating utility classes |
| Combine with CSS variables | Define tokens as custom properties, consume in modules |

---

## Key Takeaways

> [!tip] Summary
> - CSS Modules give you **locally scoped** styles with zero runtime cost.
> - Use `composes` for DRY composition across classes and files.
> - Use `:global()` sparingly for third-party overrides.
> - Next.js supports CSS Modules out of the box — just name files `*.module.css`.
> - Add TypeScript support with `typed-css-modules` or `typescript-plugin-css-modules`.
> - CSS Modules are ideal when you want scoped styles without a runtime library.
