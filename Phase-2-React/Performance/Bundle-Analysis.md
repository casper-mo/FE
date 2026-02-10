# Bundle Analysis

## Overview

Bundle analysis helps you understand **what's in your JavaScript bundle** and how large each dependency is. It's essential for identifying bloat, optimizing load times, and making informed decisions about which libraries to include.

---

## Why Bundle Size Matters

- Every KB of JavaScript must be **downloaded**, **parsed**, and **executed**
- On a 3G connection, 100KB of JS takes ~1.5 seconds to download
- JavaScript is the **most expensive resource** byte-for-byte (compared to images, CSS)
- Large bundles increase **Time to Interactive (TTI)** and hurt Core Web Vitals

> [!tip] Performance Budgets
> Set a budget for your JavaScript bundle:
> - **Initial load**: < 200KB (compressed)
> - **Route chunk**: < 50KB (compressed)
> - **Total**: < 500KB (compressed)

---

## webpack-bundle-analyzer

The most popular bundle visualization tool. Creates an interactive treemap of your bundle.

### Installation

```bash
npm install -D webpack-bundle-analyzer
```

### With Webpack

```js
// webpack.config.js
const { BundleAnalyzerPlugin } = require("webpack-bundle-analyzer");

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: "static",      // Generate HTML file
      openAnalyzer: false,         // Don't auto-open browser
      reportFilename: "bundle-report.html",
    }),
  ],
};
```

### With Create React App

```bash
# Install
npm install -D webpack-bundle-analyzer

# Add to package.json scripts
# "analyze": "npm run build && npx webpack-bundle-analyzer build/static/js/*.js"
```

### With Vite

Vite doesn't use Webpack, but you can use `rollup-plugin-visualizer`:

```bash
npm install -D rollup-plugin-visualizer
```

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      open: true,
      filename: "bundle-report.html",
      gzipSize: true,
      brotliSize: true,
    }),
  ],
});
```

---

## source-map-explorer

Analyzes bundle using **source maps** to show exactly which files contribute how many bytes. More accurate than webpack-bundle-analyzer for some setups.

### Installation and Usage

```bash
npm install -D source-map-explorer
```

```json
// package.json
{
  "scripts": {
    "analyze": "source-map-explorer 'build/static/js/*.js'"
  }
}
```

### Usage

```bash
# Build with source maps
npm run build

# Analyze
npx source-map-explorer build/static/js/main.*.js
npx source-map-explorer build/static/js/*.js --html report.html
```

### Output

```
build/static/js/main.abc123.js
├── src/                     45.2 KB (18%)
│   ├── components/          22.1 KB
│   ├── pages/               15.3 KB
│   └── utils/                7.8 KB
├── node_modules/           198.6 KB (79%)
│   ├── react-dom/           42.0 KB
│   ├── @mui/material/       55.3 KB
│   ├── lodash/              24.5 KB  ← Imported entire library!
│   ├── moment/              52.3 KB  ← Very heavy!
│   └── axios/               24.5 KB
└── [unmapped]                7.4 KB  (3%)
```

---

## Reading Bundle Analysis Output

### What to Look For

**1. Disproportionately large dependencies:**
```
moment.js: 52KB → Replace with dayjs (2KB) or date-fns (tree-shakable)
lodash: 24KB → Use lodash-es or individual imports
```

**2. Duplicate dependencies:**
```
react-dom appears in 2 chunks → check for version mismatches
Two versions of tslib → update dependencies
```

**3. Unused code included:**
```
@mui/material: 55KB → Are you using all components?
@mui/icons-material: 32KB → Importing all icons instead of specific ones
```

**4. Large polyfills:**
```
core-js: 30KB → Check your browserslist, maybe you don't need all polyfills
```

---

## Common Bundle Bloat Causes and Fixes

### 1. Importing Entire Libraries

```tsx
// ❌ Imports ALL of lodash (24KB)
import _ from "lodash";
const result = _.debounce(fn, 300);

// ✅ Import only what you need (< 1KB)
import debounce from "lodash/debounce";
const result = debounce(fn, 300);

// ✅ Or use lodash-es for tree-shaking
import { debounce } from "lodash-es";
```

### 2. Heavy Date Libraries

```tsx
// ❌ moment.js = 52KB+ (not tree-shakable)
import moment from "moment";

// ✅ dayjs = 2KB (same API)
import dayjs from "dayjs";

// ✅ date-fns = tree-shakable
import { format, parseISO } from "date-fns";
```

### 3. Icon Libraries

```tsx
// ❌ Imports ALL MUI icons
import { Home, Settings, User } from "@mui/icons-material";

// ✅ Import individually
import Home from "@mui/icons-material/Home";
import Settings from "@mui/icons-material/Settings";
```

### 4. Not Tree-Shaking

Ensure your bundler is configured for tree-shaking:

```json
// package.json — library authors
{
  "sideEffects": false,
  "module": "dist/esm/index.js"
}
```

```js
// webpack.config.js
module.exports = {
  mode: "production", // Enables tree-shaking
  optimization: {
    usedExports: true,
  },
};
```

### 5. Large Polyfills

```json
// .browserslistrc — target modern browsers
last 2 Chrome versions
last 2 Firefox versions
last 2 Safari versions
> 0.5%, not dead
```

---

## Next.js `@next/bundle-analyzer`

Next.js has an official bundle analyzer plugin:

### Setup

```bash
npm install @next/bundle-analyzer
```

```js
// next.config.js
const withBundleAnalyzer = require("@next/bundle-analyzer")({
  enabled: process.env.ANALYZE === "true",
});

/** @type {import('next').NextConfig} */
const nextConfig = {};

module.exports = withBundleAnalyzer(nextConfig);
```

### Usage

```bash
ANALYZE=true npm run build
# Or on Windows:
# set ANALYZE=true && npm run build
# Or cross-platform:
# npx cross-env ANALYZE=true npm run build
```

This generates two reports:
- **Client bundles** — what the browser downloads
- **Server bundles** — what runs on the server (Node.js)

> [!tip] Next.js Built-in Output
> Next.js already shows bundle sizes after `npm run build`:
> ```
> Route (app)                    Size     First Load JS
> ┌ ○ /                          5.2 kB   89.2 kB
> ├ ○ /about                     3.1 kB   87.1 kB
> └ ● /blog/[slug]               8.4 kB   92.4 kB
> + First Load JS shared by all  84.0 kB
> ```

---

## Strategies to Reduce Bundle Size

### 1. Code Splitting

```tsx
// Split by route
const Dashboard = lazy(() => import("./pages/Dashboard"));

// Split heavy components
const Editor = lazy(() => import("./components/MarkdownEditor"));
```

### 2. Replace Heavy Libraries

| Heavy | Light Alternative |
|---|---|
| moment.js (52KB) | dayjs (2KB), date-fns |
| lodash (24KB) | lodash-es, individual imports |
| axios (24KB) | Native `fetch` + a tiny wrapper |
| uuid (4KB) | `crypto.randomUUID()` |
| classnames (1KB) | Template literals |

### 3. Dynamic Imports for Conditional Features

```tsx
// Only load PDF library when user clicks "Export"
async function exportToPDF(data: Data) {
  const { jsPDF } = await import("jspdf");
  const doc = new jsPDF();
  doc.text(data.content, 10, 10);
  doc.save("export.pdf");
}
```

### 4. Analyze and Remove Unused Dependencies

```bash
# Find unused dependencies
npx depcheck

# Output:
# Unused dependencies:
# * lodash
# * classnames
# * prop-types
```

### 5. Use `sideEffects` in package.json

```json
{
  "sideEffects": [
    "*.css",
    "*.scss"
  ]
}
```

---

## Monitoring Bundle Size in CI

### bundlesize

```bash
npm install -D bundlesize
```

```json
// package.json
{
  "bundlesize": [
    {
      "path": "./build/static/js/main.*.js",
      "maxSize": "150 kB"
    },
    {
      "path": "./build/static/js/*.chunk.js",
      "maxSize": "50 kB"
    }
  ]
}
```

### size-limit

```bash
npm install -D size-limit @size-limit/preset-app
```

```json
// package.json
{
  "size-limit": [
    {
      "path": "dist/index.js",
      "limit": "150 KB"
    }
  ],
  "scripts": {
    "size": "size-limit",
    "size:why": "size-limit --why"
  }
}
```

---

## Key Takeaways

1. **Analyze before optimizing** — know what's in your bundle before trying to shrink it
2. `webpack-bundle-analyzer` gives interactive treemap; `source-map-explorer` gives precise file-level breakdown
3. The biggest wins come from **replacing heavy libraries** and **code splitting**
4. Import only what you need: `import debounce from "lodash/debounce"` not `import _ from "lodash"`
5. Use **dynamic imports** for features that aren't needed on initial load
6. Set **performance budgets** and enforce them in CI
7. Next.js shows bundle sizes by default after build — use `@next/bundle-analyzer` for detailed analysis
8. Regularly run `depcheck` to remove unused dependencies
