# SWC (Speedy Web Compiler)

## What is SWC?

SWC is a **Rust-based JavaScript/TypeScript compiler** that can be used for compilation, minification, and bundling. It is 20-70x faster than Babel.

---

## Why SWC?

### Speed Comparison

```
Transpilation benchmark (1,000 files):

  Babel:   ~8.2s
  SWC:     ~0.3s  (27x faster)

Minification benchmark:
  Terser:  ~4.1s
  SWC:     ~0.2s  (20x faster)
```

### Architecture

```
JavaScript Source
      │
      ▼
┌─────────────┐
│   Parsing    │  ← Rust parser (faster than acorn)
├─────────────┤
│ Transforms   │  ← Rust-based plugin system
├─────────────┤
│ Code Gen     │  ← Emit JS + source maps
└─────────────┘
```

> [!tip] Drop-in Replacement
> SWC is designed as a **drop-in replacement for Babel**. Most Babel configurations can be migrated to SWC with minimal changes.

---

## SWC in Next.js

Next.js uses SWC as its **default compiler** since Next.js 12. No configuration needed.

### What SWC Handles in Next.js

- TypeScript compilation
- JSX transformation
- Minification (replaces Terser)
- Styled Components transform
- Remove `console.log` in production
- React Server Components
- Emotion CSS-in-JS
- Modular imports (like `lodash`)

```js
// next.config.js — SWC compiler options
module.exports = {
  compiler: {
    // Remove console.log in production
    removeConsole: {
      exclude: ['error', 'warn'],
    },

    // Styled Components support
    styledComponents: true,

    // Emotion CSS-in-JS support
    emotion: true,

    // Modular imports (tree shaking for libraries)
    modularizeImports: {
      '@mui/material': {
        transform: '@mui/material/{{member}}',
      },
      '@mui/icons-material': {
        transform: '@mui/icons-material/{{member}}',
      },
      lodash: {
        transform: 'lodash/{{member}}',
      },
    },
  },
};
```

> [!warning] Babel Fallback
> If you have a `.babelrc` file in your Next.js project, Next.js will **fall back to Babel** instead of SWC. Remove it to use SWC.

---

## `.swcrc` Configuration

For standalone SWC usage (outside Next.js):

```json
{
  "$schema": "https://json.schemastore.org/swcrc",
  "jsc": {
    "parser": {
      "syntax": "typescript",
      "tsx": true,
      "decorators": true
    },
    "transform": {
      "react": {
        "runtime": "automatic",
        "importSource": "@emotion/react"
      },
      "decoratorVersion": "2022-03"
    },
    "target": "es2020",
    "loose": false,
    "minify": {
      "compress": {
        "dead_code": true,
        "drop_console": true,
        "unused": true
      },
      "mangle": true
    }
  },
  "module": {
    "type": "es6"
  },
  "minify": true,
  "sourceMaps": true
}
```

---

## JSX Transformation

### Classic Runtime

```json
{
  "jsc": {
    "transform": {
      "react": {
        "runtime": "classic",
        "pragma": "React.createElement",
        "pragmaFrag": "React.Fragment"
      }
    }
  }
}
```

### Automatic Runtime (React 17+)

```json
{
  "jsc": {
    "transform": {
      "react": {
        "runtime": "automatic"
      }
    }
  }
}
```

```tsx
// Input (no React import needed with automatic runtime)
function App() {
  return <h1>Hello</h1>;
}

// Output
import { jsx as _jsx } from 'react/jsx-runtime';
function App() {
  return _jsx('h1', { children: 'Hello' });
}
```

---

## TypeScript Compilation

SWC strips TypeScript types without type-checking (like `tsc --noEmit` is separate).

```json
{
  "jsc": {
    "parser": {
      "syntax": "typescript",
      "tsx": true,
      "decorators": true,
      "dynamicImport": true
    },
    "target": "es2020"
  }
}
```

> [!warning] No Type Checking
> SWC **does not perform type checking**. Use `tsc --noEmit` separately for type validation. SWC only strips types for fast compilation.

---

## CLI Usage

```bash
# Install
npm install -D @swc/cli @swc/core

# Compile a file
npx swc src/index.ts -o dist/index.js

# Compile a directory
npx swc src -d dist

# Watch mode
npx swc src -d dist --watch

# With source maps
npx swc src -d dist --source-maps
```

---

## Using SWC as a Library

```ts
const swc = require('@swc/core');

// Synchronous transform
const output = swc.transformSync(`
  const App = () => <div>Hello</div>;
  export default App;
`, {
  jsc: {
    parser: { syntax: 'typescript', tsx: true },
    transform: { react: { runtime: 'automatic' } },
    target: 'es2020',
  },
});

console.log(output.code);

// Async transform
const result = await swc.transform(sourceCode, {
  filename: 'input.tsx',
  jsc: {
    parser: { syntax: 'typescript', tsx: true },
  },
});
```

---

## SWC Plugins (Wasm)

SWC supports plugins written in Rust and compiled to Wasm.

```json
{
  "jsc": {
    "experimental": {
      "plugins": [
        ["@swc/plugin-styled-components", {}],
        ["@swc/plugin-emotion", { "sourceMap": true }]
      ]
    }
  }
}
```

### Popular SWC Plugins

| Plugin                        | Purpose                     |
| ----------------------------- | --------------------------- |
| `@swc/plugin-styled-components` | Styled Components transform |
| `@swc/plugin-emotion`         | Emotion CSS-in-JS           |
| `@swc/plugin-relay`           | Relay GraphQL               |
| `swc-plugin-coverage-instrument` | Code coverage              |

---

## SWC vs Babel Feature Comparison

| Feature              | SWC                  | Babel                |
| -------------------- | -------------------- | -------------------- |
| Speed                | 20-70x faster        | Baseline             |
| Language             | Rust + Wasm plugins  | JavaScript plugins   |
| TypeScript           | ✅ Strip types       | ✅ Strip types       |
| JSX                  | ✅ Both runtimes     | ✅ Both runtimes     |
| Decorators           | ✅ Multiple versions | ✅                   |
| Plugin ecosystem     | Growing (Wasm)       | Massive              |
| Type checking        | ❌                   | ❌                   |
| Polyfills            | Partial              | @babel/preset-env    |
| Custom transforms    | Rust/Wasm required   | JS (easy to write)   |
| CSS-in-JS transforms | Via plugins          | Via plugins          |

---

## Integration with Tools

### Jest

```bash
npm install -D @swc/jest
```

```js
// jest.config.js
module.exports = {
  transform: {
    '^.+\\.(t|j)sx?$': ['@swc/jest'],
  },
};
```

### Webpack (swc-loader)

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.(js|ts|tsx)$/,
        exclude: /node_modules/,
        use: {
          loader: 'swc-loader',
          options: {
            jsc: {
              parser: { syntax: 'typescript', tsx: true },
              transform: { react: { runtime: 'automatic' } },
            },
          },
        },
      },
    ],
  },
};
```

---

## Key Takeaways

- SWC is a **Rust-based compiler** that replaces Babel, 20-70x faster
- Next.js 12+ uses SWC by default — no setup required
- SWC **does not type-check** — use `tsc --noEmit` alongside it
- Configure via `.swcrc` or inline options
- Plugins are written in Rust and compiled to Wasm
- Use `@swc/jest` for dramatically faster test runs
- If you have a `.babelrc` in Next.js, it falls back to Babel — remove it
