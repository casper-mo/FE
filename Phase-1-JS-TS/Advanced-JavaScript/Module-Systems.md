# Module Systems (ESM vs CJS) and Tree-Shaking

## Overview

Modules are fundamental to organizing JavaScript code. Two main module systems exist: **CommonJS (CJS)** — the Node.js original — and **ES Modules (ESM)** — the language standard. Understanding their differences, how they load, and how bundlers optimize them via **tree-shaking** is essential for modern frontend development.

---

## CommonJS (CJS)

Created for Node.js. Uses `require()` and `module.exports`.

### Basic Syntax

```js
// math.js — Exporting
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = { add, subtract };
// or: exports.add = add; exports.subtract = subtract;
```

```js
// app.js — Importing
const { add, subtract } = require("./math");
// or: const math = require("./math");

console.log(add(1, 2)); // 3
```

### Characteristics

- **Synchronous loading** — `require()` blocks until the module is loaded.
- **Dynamic** — You can `require()` conditionally or inside functions.
- **Values are copied** — Exported values are snapshots (except objects — reference is copied).
- **`this`** in the top-level scope equals `module.exports`.
- **Singleton** — Module is cached after first `require()`. Subsequent `require()` calls return the cached version.

```js
// Dynamic require — valid in CJS
if (process.env.NODE_ENV === "production") {
  const logger = require("./productionLogger");
} else {
  const logger = require("./devLogger");
}

// Require inside a function — valid in CJS
function loadPlugin(name) {
  return require(`./plugins/${name}`);
}
```

### Module Caching

```js
// counter.js
let count = 0;
module.exports = {
  increment() { count++; },
  getCount() { return count; },
};
```

```js
// a.js
const counter = require("./counter");
counter.increment();
console.log(counter.getCount()); // 1
```

```js
// b.js
const counter = require("./counter"); // Same cached module!
console.log(counter.getCount()); // 1 (same state as a.js)
```

### CJS Export Patterns

```js
// Pattern 1: Named exports via module.exports object
module.exports = { fn1, fn2, fn3 };

// Pattern 2: Named exports via exports shorthand
exports.fn1 = fn1;
exports.fn2 = fn2;

// Pattern 3: Default export (single value)
module.exports = function myFunction() {};

// Pattern 4: Class export
module.exports = class MyClass {};

// ⚠️ Common mistake: Don't reassign `exports` directly!
exports = { fn1 }; // ❌ This doesn't work! It breaks the reference to module.exports
module.exports = { fn1 }; // ✅ This works
```

---

## ES Modules (ESM)

The official JavaScript module standard. Uses `import`/`export`.

### Basic Syntax

```js
// math.js — Named exports
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

// or export at the end:
// export { add, subtract };
```

```js
// app.js — Named imports
import { add, subtract } from "./math.js";

console.log(add(1, 2)); // 3
```

### Default Exports

```js
// logger.js
export default class Logger {
  log(msg) {
    console.log(`[LOG] ${msg}`);
  }
}
```

```js
// app.js
import Logger from "./logger.js"; // No braces for default
import { add } from "./math.js"; // Braces for named

const logger = new Logger();
logger.log("Hello");
```

### Mixed Exports

```js
// utils.js
export default function main() {}
export function helper1() {}
export function helper2() {}
export const VERSION = "1.0.0";
```

```js
// Import all
import main, { helper1, helper2, VERSION } from "./utils.js";

// Namespace import
import * as utils from "./utils.js";
utils.default(); // Call default export
utils.helper1();
utils.VERSION;
```

### Re-exports (Barrel Files)

```js
// components/index.js
export { Button } from "./Button.js";
export { Input } from "./Input.js";
export { Modal } from "./Modal.js";
export { default as Form } from "./Form.js";

// Re-export everything
export * from "./helpers.js";
```

```js
// Consumer
import { Button, Input, Modal } from "./components";
```

> **Warning:** Barrel files can hurt tree-shaking if not configured properly. See the tree-shaking section below.

### Characteristics

- **Static structure** — `import`/`export` must be at the top level (not inside `if`/functions).
- **Asynchronous loading** — In browsers, modules are fetched asynchronously.
- **Live bindings** — Imports are live references to the exported value (not copies).
- **`this`** at the top level is `undefined` (not `module.exports` or `window`).
- **Strict mode** by default — no opt-in needed.
- **Singleton** — Like CJS, modules are evaluated once and cached.

### Live Bindings (Key Difference!)

```js
// counter.js (ESM)
export let count = 0;
export function increment() {
  count++;
}
```

```js
// app.js
import { count, increment } from "./counter.js";

console.log(count); // 0
increment();
console.log(count); // 1 ← Live binding! Sees the updated value

// In CJS, this would still be 0 (copy, not live reference)
```

> **Key insight:** ESM exports are **live bindings** (like pointers). CJS exports are **value copies** (for primitives) or **reference copies** (for objects).

---

## Key Differences: ESM vs CJS

| Feature | CommonJS (CJS) | ES Modules (ESM) |
|---------|----------------|-------------------|
| Syntax | `require()` / `module.exports` | `import` / `export` |
| Loading | **Synchronous** | **Asynchronous** |
| Structure | **Dynamic** (runtime) | **Static** (parse time) |
| Bindings | **Copied** values | **Live** bindings |
| `this` at top level | `module.exports` | `undefined` |
| Strict mode | Optional | **Always strict** |
| Conditional import | ✅ Yes | ❌ No (use dynamic `import()`) |
| Tree-shakeable | ❌ Difficult | ✅ Yes |
| File extension | `.js` or `.cjs` | `.js` or `.mjs` |
| Browser support | ❌ (needs bundler) | ✅ Native with `<script type="module">` |

### Using CJS in ESM (and vice versa)

```js
// ESM can import CJS (in most bundlers and Node.js)
import cjsModule from "./module.cjs"; // Default import only

// CJS cannot use `import` syntax, but can use dynamic import:
async function loadESM() {
  const { add } = await import("./math.mjs");
  console.log(add(1, 2));
}
```

---

## Dynamic Imports (`import()`)

`import()` returns a Promise and can be used anywhere — enabling code splitting and lazy loading.

```js
// Conditional loading
async function loadModule(type) {
  if (type === "chart") {
    const { Chart } = await import("./chart.js");
    return new Chart();
  } else {
    const { Table } = await import("./table.js");
    return new Table();
  }
}
```

### Code Splitting with Dynamic Imports

```js
// React lazy loading
const LazyComponent = React.lazy(() => import("./HeavyComponent"));

// Vue async components
const AsyncComp = defineAsyncComponent(() => import("./HeavyComponent.vue"));

// Route-based code splitting (React Router)
const routes = [
  {
    path: "/dashboard",
    component: React.lazy(() => import("./pages/Dashboard")),
  },
];
```

### Dynamic Import with Computed Paths

```js
async function loadLocale(lang) {
  // Bundlers can analyze this pattern and create chunks
  const messages = await import(`./locales/${lang}.js`);
  return messages.default;
}
```

> **Note:** Dynamic `import()` always returns a Promise, even in CJS contexts.

---

## Tree-Shaking

Tree-shaking is the process by which bundlers (Webpack, Rollup, esbuild, Vite) **eliminate unused code** from the final bundle.

### How It Works

1. Bundler analyzes the **static** `import`/`export` structure.
2. Identifies which exports are actually imported somewhere.
3. Removes ("shakes off") unused exports from the output.

```js
// math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}

export function divide(a, b) {
  return a / b;
}
```

```js
// app.js — only uses add
import { add } from "./math.js";

console.log(add(1, 2));
// subtract, multiply, divide will be tree-shaken out! 🌳
```

### Why CJS Can't Be Tree-Shaken

```js
// CJS is dynamic — the bundler can't statically know what's used
const math = require("./math");
// Does the code use math.add? math.subtract? All of them?
// The bundler can't be sure → includes everything

// Even worse:
const fn = "add";
math[fn](1, 2); // Completely dynamic — impossible to analyze
```

### ESM is Statically Analyzable

```js
// The bundler KNOWS exactly what's imported at build time
import { add } from "./math.js";
// Only `add` is used → everything else is dead code
```

---

## Side Effects and `"sideEffects"` in package.json

A **side effect** is code that runs when a module is imported, modifying something outside its own scope:

```js
// sideEffect.js — has a side effect
console.log("Module loaded!"); // Runs on import
window.myGlobal = "hello"; // Modifies global state
import "./polyfill.js"; // Importing for side effects only

export function useful() {
  return 42;
}
```

### The Problem

Even if you never use `useful()`, the bundler can't remove `sideEffect.js` because it has side effects (console.log, global mutation).

### `"sideEffects"` in package.json

This field tells the bundler which files are safe to tree-shake:

```json
{
  "name": "my-library",
  "sideEffects": false
}
```

`"sideEffects": false` means: "None of my files have side effects — you can safely remove any file whose exports aren't used."

#### Marking Specific Files as Having Side Effects

```json
{
  "name": "my-library",
  "sideEffects": [
    "**/*.css",
    "./src/polyfills.js",
    "./src/global-setup.js"
  ]
}
```

This tells the bundler: "Only these files have side effects. Everything else is safe to tree-shake."

### Import Patterns That Break Tree-Shaking

```js
// ❌ Import entire library (everything included)
import _ from "lodash";
_.map([1, 2, 3], (n) => n * 2);

// ✅ Import specific function (tree-shakeable)
import map from "lodash-es/map";
map([1, 2, 3], (n) => n * 2);

// ✅ Or use lodash-es with named imports
import { map } from "lodash-es";

// ❌ Barrel files can import everything then re-export
import { Button } from "./components"; // May import ALL components internally

// ✅ Direct import
import { Button } from "./components/Button";
```

### Writing Tree-Shakeable Code

```js
// ✅ Named exports (individually shakeable)
export function fn1() {}
export function fn2() {}
export function fn3() {}

// ❌ Single default export object (all or nothing)
export default {
  fn1() {},
  fn2() {},
  fn3() {},
};

// ❌ Namespace object (can't be partially shaken)
const utils = { fn1, fn2, fn3 };
export default utils;
```

---

## Module Resolution

### Node.js Resolution Algorithm

```js
require("express"); // Third-party
// 1. Check node_modules/express
// 2. Look for package.json "main" field
// 3. Look for index.js

require("./utils"); // Relative
// 1. ./utils.js
// 2. ./utils/index.js
```

### ESM Resolution in Node.js

```json
// package.json
{
  "type": "module",         // Treat .js as ESM
  "main": "./dist/cjs/index.cjs",  // CJS entry
  "module": "./dist/esm/index.js",  // ESM entry (used by bundlers)
  "exports": {
    ".": {
      "import": "./dist/esm/index.js",
      "require": "./dist/cjs/index.cjs"
    },
    "./utils": {
      "import": "./dist/esm/utils.js",
      "require": "./dist/cjs/utils.cjs"
    }
  }
}
```

### Dual Package Pattern

For libraries supporting both CJS and ESM:

```
my-lib/
├── dist/
│   ├── esm/
│   │   ├── index.js        # ESM version
│   │   └── utils.js
│   └── cjs/
│       ├── index.cjs       # CJS version
│       └── utils.cjs
├── package.json
└── src/
    ├── index.ts
    └── utils.ts
```

---

## Practical Examples

### Module Pattern Evolution

```js
// 1. IIFE (Pre-modules)
var MyLib = (function () {
  var private = "secret";
  return {
    getPrivate: function () {
      return private;
    },
  };
})();

// 2. CommonJS (Node.js)
const private = "secret";
module.exports = {
  getPrivate() {
    return private;
  },
};

// 3. ESM (Modern)
const secret = "secret";
export function getPrivate() {
  return secret;
}
```

### Isomorphic Module (Works in CJS and ESM)

```js
// utils.mjs (ESM)
export function greet(name) {
  return `Hello, ${name}!`;
}
```

```js
// utils.cjs (CJS wrapper)
module.exports.greet = function (name) {
  return `Hello, ${name}!`;
};
```

### Detecting Module System at Runtime

```js
// Are we in ESM?
const isESM = typeof import.meta !== "undefined";

// Are we in CJS?
const isCJS = typeof module !== "undefined" && typeof module.exports !== "undefined";

// ESM-specific features
if (isESM) {
  console.log(import.meta.url); // File URL of current module
  // import.meta.resolve("./other.js") — resolve a module specifier
}
```

---

## Key Takeaways

- **CJS** (`require`/`module.exports`): Synchronous, dynamic, values are copied, cannot be tree-shaken well.
- **ESM** (`import`/`export`): Asynchronous, static, live bindings, tree-shakeable.
- **Dynamic `import()`**: Works in both systems, enables code splitting and lazy loading.
- **Tree-shaking** relies on ESM's static structure — use named exports, avoid default export objects.
- **`"sideEffects": false`** in package.json tells bundlers it's safe to remove unused modules.
- **Barrel files** can hurt tree-shaking — prefer direct imports for large libraries.
- The `"exports"` field in package.json replaces `"main"` for modern module resolution.
- ESM is the future — most tools and runtimes now support it natively.

---

## Related Notes

- [[Closures]] — Module pattern uses closures for encapsulation
- [[Memory-Management]] — Module caching and memory implications
- [[Structured-Clone]] — Module communication with Web Workers
