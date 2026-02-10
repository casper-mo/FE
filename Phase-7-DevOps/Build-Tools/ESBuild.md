# ESBuild

## What is ESBuild?

ESBuild is an **extremely fast JavaScript/TypeScript bundler and minifier** written in Go. It is 10-100x faster than traditional JavaScript-based tools.

---

## Why ESBuild is Fast

1. **Written in Go** — Compiled, no runtime overhead
2. **Parallelism** — Uses all CPU cores
3. **Minimal AST passes** — Parsing, linking, and code generation in fewer passes
4. **No garbage collection pauses** — Go's GC is lighter than JS engine GC
5. **Memory efficient** — Optimized data structures

```
Benchmark: Three.js (minification)

  Terser:     40.8s
  SWC:        1.4s
  esbuild:    0.4s  ← 100x faster than Terser
```

> [!tip] Used Under the Hood
> Even if you don't use ESBuild directly, you likely use it — **Vite uses ESBuild** for dependency pre-bundling and TypeScript/JSX transformation during development.

---

## CLI Usage

### Installation

```bash
npm install -D esbuild
```

### Basic Bundling

```bash
# Bundle a single entry point
npx esbuild src/index.ts --bundle --outfile=dist/bundle.js

# With minification
npx esbuild src/index.ts --bundle --minify --outfile=dist/bundle.min.js

# With source maps
npx esbuild src/index.ts --bundle --sourcemap --outfile=dist/bundle.js

# Target specific environments
npx esbuild src/index.ts --bundle --target=es2020 --outfile=dist/bundle.js

# Multiple output formats
npx esbuild src/index.ts --bundle --format=esm --outfile=dist/bundle.mjs
npx esbuild src/index.ts --bundle --format=cjs --outfile=dist/bundle.cjs
```

### Watch Mode

```bash
# Rebuild on file changes
npx esbuild src/index.ts --bundle --outfile=dist/bundle.js --watch
```

### Serve Mode

```bash
# Built-in dev server
npx esbuild src/index.ts --bundle --outdir=dist --servedir=public --serve=3000
```

---

## JavaScript API

### Build API

```js
const esbuild = require('esbuild');

// Async build
await esbuild.build({
  entryPoints: ['src/index.ts'],
  bundle: true,
  outfile: 'dist/bundle.js',
  minify: true,
  sourcemap: true,
  target: ['es2020'],
  platform: 'browser',       // 'browser' | 'node' | 'neutral'
  format: 'esm',             // 'esm' | 'cjs' | 'iife'
  define: {
    'process.env.NODE_ENV': '"production"',
  },
  loader: {
    '.png': 'file',
    '.svg': 'text',
  },
  external: ['react', 'react-dom'], // Don't bundle these
});
```

### Transform API

Transform code without bundling.

```js
const result = await esbuild.transform(code, {
  loader: 'tsx',
  target: 'es2020',
  minify: true,
  sourcemap: 'inline',
  jsx: 'automatic',
});

console.log(result.code);
console.log(result.map);
```

### Build Context (Watch + Serve)

```js
const ctx = await esbuild.context({
  entryPoints: ['src/index.ts'],
  bundle: true,
  outdir: 'dist',
});

// Watch for changes
await ctx.watch();

// Start dev server
const { host, port } = await ctx.serve({
  servedir: 'public',
  port: 3000,
});

console.log(`Serving at http://${host}:${port}`);

// Cleanup
await ctx.dispose();
```

---

## TypeScript and JSX Support

ESBuild natively supports TypeScript and JSX — no plugins needed.

```bash
# TypeScript
npx esbuild src/app.ts --bundle --outfile=dist/app.js

# TSX with automatic JSX runtime
npx esbuild src/app.tsx --bundle --jsx=automatic --outfile=dist/app.js
```

```js
// API configuration
await esbuild.build({
  entryPoints: ['src/app.tsx'],
  bundle: true,
  outfile: 'dist/app.js',
  loader: {
    '.ts': 'ts',
    '.tsx': 'tsx',
  },
  jsx: 'automatic',
  jsxImportSource: 'react', // or '@emotion/react'
  tsconfig: './tsconfig.json',
});
```

> [!warning] No Type Checking
> ESBuild **strips TypeScript types without validating them**. Always run `tsc --noEmit` separately for type safety.

---

## Plugins

ESBuild has a plugin API for custom transformations.

```js
const sassPlugin = {
  name: 'sass',
  setup(build) {
    const sass = require('sass');
    const fs = require('fs');

    // Intercept .scss imports
    build.onResolve({ filter: /\.scss$/ }, (args) => ({
      path: require.resolve(args.path, { paths: [args.resolveDir] }),
      namespace: 'sass',
    }));

    // Transform .scss files
    build.onLoad({ filter: /.*/, namespace: 'sass' }, async (args) => {
      const result = sass.compile(args.path);
      return {
        contents: result.css,
        loader: 'css',
      };
    });
  },
};

await esbuild.build({
  entryPoints: ['src/index.ts'],
  bundle: true,
  outdir: 'dist',
  plugins: [sassPlugin],
});
```

### Popular Community Plugins

| Plugin                     | Purpose                    |
| -------------------------- | -------------------------- |
| `esbuild-plugin-css-modules` | CSS Modules support       |
| `esbuild-sass-plugin`      | Sass/SCSS compilation      |
| `esbuild-plugin-svgr`      | SVG as React components    |
| `esbuild-plugin-copy`      | Copy static files          |
| `esbuild-plugin-alias`     | Path alias resolution      |

---

## ESBuild in Vite

Vite uses ESBuild in two places:

### 1. Dependency Pre-Bundling (Dev)

```
node_modules/react (CommonJS)
       │
       ▼
    esbuild   → ESM-compatible bundle
       │
       ▼
node_modules/.vite/react.js
```

### 2. TypeScript/JSX Transform (Dev)

Instead of Babel, Vite uses ESBuild for transforming `.ts`, `.tsx`, `.jsx` files during development.

```ts
// vite.config.ts
export default defineConfig({
  esbuild: {
    jsxFactory: 'h',           // Custom JSX factory
    jsxFragment: 'Fragment',
    jsxInject: `import React from 'react'`,
    target: 'es2020',
    drop: ['console', 'debugger'],  // Remove in production
  },
});
```

---

## Loaders

ESBuild has built-in loaders for common file types.

```js
await esbuild.build({
  loader: {
    '.js': 'jsx',      // Treat .js as JSX
    '.png': 'file',    // Copy and return URL
    '.svg': 'text',    // Import as string
    '.json': 'json',   // Parse JSON
    '.css': 'css',     // CSS bundling
    '.woff2': 'file',  // Copy fonts
    '.data': 'binary', // Import as Uint8Array
    '.html': 'copy',   // Copy to output
  },
});
```

| Loader   | Description                          |
| -------- | ------------------------------------ |
| `js`     | JavaScript                           |
| `jsx`    | JavaScript + JSX                     |
| `ts`     | TypeScript                           |
| `tsx`    | TypeScript + JSX                     |
| `css`    | CSS                                  |
| `json`   | JSON (parsed at build time)          |
| `text`   | Import as string                     |
| `binary` | Import as Uint8Array                 |
| `file`   | Copy to outdir, return URL           |
| `copy`   | Copy to outdir                       |

---

## Limitations

| Limitation                      | Workaround                              |
| ------------------------------- | --------------------------------------- |
| No type checking                | Use `tsc --noEmit`                      |
| No HMR built-in                 | Use Vite (which uses ESBuild internally)|
| Limited CSS Modules support     | Use a plugin                            |
| No `compilerOptions.paths` auto | Use `tsconfig-paths` or `esbuild-plugin-alias` |
| No decorator support (legacy)   | Use SWC or Babel for decorators         |
| No `const enum` inlining        | Use regular `enum` or union types       |

> [!warning] Not a Full Bundler Replacement
> ESBuild is excellent for **building libraries and tooling**, but for full application bundling with HMR, code splitting, and more, use **Vite** (which wraps ESBuild) or Webpack.

---

## Practical Example: Build Script

```js
// scripts/build.js
const esbuild = require('esbuild');
const { nodeExternalsPlugin } = require('esbuild-node-externals');

const isProduction = process.env.NODE_ENV === 'production';

async function build() {
  await esbuild.build({
    entryPoints: ['src/index.ts'],
    bundle: true,
    outfile: 'dist/index.js',
    platform: 'node',
    target: 'node18',
    format: 'esm',
    minify: isProduction,
    sourcemap: !isProduction,
    plugins: [nodeExternalsPlugin()],
    define: {
      'process.env.NODE_ENV': `"${process.env.NODE_ENV}"`,
    },
    banner: {
      js: '#!/usr/bin/env node',
    },
  });

  console.log('Build complete!');
}

build().catch(() => process.exit(1));
```

---

## Key Takeaways

- ESBuild is **10-100x faster** than JavaScript-based bundlers
- Written in **Go** with native parallelism
- Natively supports TypeScript and JSX — no config needed
- **Does not type-check** — use `tsc --noEmit` separately
- Vite uses ESBuild for dev-time pre-bundling and transforms
- Plugin API available for custom loaders and resolvers
- Best suited for library builds, tooling, and as a component in larger build systems
- For full app bundling with HMR, prefer Vite (which wraps ESBuild)
