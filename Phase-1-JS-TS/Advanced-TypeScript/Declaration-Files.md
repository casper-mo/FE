# Typing Third-Party Libraries (Declaration Files)

Declaration files (`.d.ts`) describe the **shape** of JavaScript code to TypeScript. They contain only type information — no runtime code. They're essential for using untyped JavaScript libraries, augmenting third-party types, and sharing type definitions.

---

## `.d.ts` Files and Their Purpose

A declaration file contains **type declarations** without implementations:

```ts
// math-utils.d.ts
declare function add(a: number, b: number): number;
declare function subtract(a: number, b: number): number;

declare const PI: number;

declare interface MathResult {
  value: number;
  operation: string;
}
```

Key points:
- `.d.ts` files are **type-only** — they emit no JavaScript.
- They use the `declare` keyword to tell TypeScript "this exists at runtime, here's its type."
- TypeScript automatically reads `.d.ts` files in your project.

> [!note]
> Declaration files are the bridge between JavaScript and TypeScript. When you `npm install` a package with types, you're getting `.d.ts` files.

---

## `@types/*` Packages from DefinitelyTyped

[DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) is a massive repository of community-maintained type declarations for popular JavaScript packages.

### Installing types

```bash
# For packages that don't ship their own types
npm install --save-dev @types/express
npm install --save-dev @types/lodash
npm install --save-dev @types/react
npm install --save-dev @types/node
```

### How it works

1. You install `@types/express`.
2. TypeScript looks in `node_modules/@types/express/index.d.ts`.
3. When you `import express from "express"`, TypeScript uses those types.

### Checking if types exist

```bash
# Search for types on npm
npm search @types/library-name

# Or use the TypeScript website
# https://www.typescriptlang.org/dt/search
```

### When packages ship their own types

Many modern packages include `.d.ts` files directly:

```json
// package.json of a typed library
{
  "name": "zod",
  "types": "./index.d.ts",  // Points to bundled types
  // or
  "typings": "./dist/index.d.ts"
}
```

No `@types/*` package needed for these.

> [!tip]
> Check the package's `package.json` for `"types"` or `"typings"` fields. If they exist, types are bundled. If not, look for `@types/*`.

---

## Writing Custom Declaration Files

### For a simple JS module

Say you have a JavaScript utility library with no types:

```js
// string-utils.js (no types)
export function capitalize(str) {
  return str.charAt(0).toUpperCase() + str.slice(1);
}

export function slugify(str) {
  return str.toLowerCase().replace(/\s+/g, "-");
}

export const MAX_LENGTH = 255;
```

Create a declaration file:

```ts
// string-utils.d.ts
export declare function capitalize(str: string): string;
export declare function slugify(str: string): string;
export declare const MAX_LENGTH: 255;
```

### For a class-based module

```ts
// analytics.d.ts
export declare class Analytics {
  constructor(trackingId: string, options?: AnalyticsOptions);

  track(event: string, properties?: Record<string, unknown>): void;
  identify(userId: string, traits?: Record<string, unknown>): void;
  page(name?: string, properties?: Record<string, unknown>): void;
  reset(): void;

  readonly isInitialized: boolean;
}

export interface AnalyticsOptions {
  debug?: boolean;
  autoTrack?: boolean;
  plugins?: AnalyticsPlugin[];
}

export interface AnalyticsPlugin {
  name: string;
  initialize(): void;
  track?(event: string, properties: Record<string, unknown>): void;
}
```

### For a module with default export

```ts
// image-loader.d.ts
interface ImageLoaderOptions {
  quality?: number;
  width?: number;
  height?: number;
  format?: "png" | "jpeg" | "webp";
}

interface LoadedImage {
  src: string;
  width: number;
  height: number;
  type: string;
}

declare function loadImage(
  url: string,
  options?: ImageLoaderOptions
): Promise<LoadedImage>;

export default loadImage;
```

---

## `declare module` for Untyped Packages

When a package has no types and no `@types/*` package, use `declare module` to create a quick type shim:

### Quick fix: allow any

```ts
// types/untyped-lib.d.ts
declare module "untyped-lib";
```

This tells TypeScript "this module exists" and everything from it is `any`. Not ideal, but removes the import error.

### Better: partial typing

```ts
// types/untyped-lib.d.ts
declare module "untyped-lib" {
  export function doSomething(input: string): string;
  export function doSomethingElse(config: {
    key: string;
    value: number;
  }): Promise<boolean>;

  export interface LibConfig {
    apiKey: string;
    environment: "development" | "production";
  }

  export default function init(config: LibConfig): void;
}
```

### Typing non-JS imports

TypeScript doesn't know how to handle CSS, images, or other asset imports. Use `declare module` with wildcards:

```ts
// types/assets.d.ts

// CSS Modules
declare module "*.module.css" {
  const classes: { readonly [key: string]: string };
  export default classes;
}

declare module "*.module.scss" {
  const classes: { readonly [key: string]: string };
  export default classes;
}

// Images
declare module "*.png" {
  const src: string;
  export default src;
}

declare module "*.jpg" {
  const src: string;
  export default src;
}

declare module "*.svg" {
  import { FC, SVGAttributes } from "react";
  const SVGComponent: FC<SVGAttributes<SVGElement>>;
  export default SVGComponent;
}

// Other assets
declare module "*.json" {
  const value: Record<string, unknown>;
  export default value;
}

declare module "*.graphql" {
  import { DocumentNode } from "graphql";
  const value: DocumentNode;
  export default value;
}
```

Now you can import without errors:

```ts
import styles from "./Button.module.css";   // ✅
import logo from "./logo.png";              // ✅
import Icon from "./icon.svg";              // ✅
```

---

## `declare global` for Global Augmentation

Add types to the global scope:

```ts
// types/global.d.ts
export {}; // MUST be a module

declare global {
  // Extend Window
  interface Window {
    gtag: (...args: unknown[]) => void;
    dataLayer: Record<string, unknown>[];
  }

  // Global variables
  var __DEV__: boolean;
  var __VERSION__: string;

  // Extend existing global types
  interface Array<T> {
    groupBy<K extends string>(fn: (item: T) => K): Record<K, T[]>;
  }

  interface String {
    toSlug(): string;
  }

  // Extend NodeJS namespace
  namespace NodeJS {
    interface ProcessEnv {
      NODE_ENV: "development" | "production" | "test";
      DATABASE_URL: string;
      API_SECRET: string;
    }
  }
}
```

> [!note]
> The `export {}` at the top is critical. Without it, the file is treated as a **script** (not a module), and `declare global` doesn't work as expected. Any `import` or `export` statement makes it a module.

---

## Triple-Slash Directives

Triple-slash directives are single-line comments at the top of a file that serve as compiler instructions:

### `/// <reference types="..." />`

Include type declarations from a package:

```ts
/// <reference types="vite/client" />
/// <reference types="@types/node" />
```

This is equivalent to having the package in your `types` array in `tsconfig.json`.

### `/// <reference path="..." />`

Reference another declaration file:

```ts
/// <reference path="./global.d.ts" />
/// <reference path="./utils.d.ts" />
```

### `/// <reference lib="..." />`

Include a built-in library:

```ts
/// <reference lib="dom" />
/// <reference lib="es2022" />
```

### When to use triple-slash directives

- In `.d.ts` files that need to reference other type files.
- In Vite/webpack projects to reference client types.
- When you need to augment global types from a non-module file.

> [!tip]
> For most modern projects, `tsconfig.json`'s `types` and `lib` arrays are preferred over triple-slash directives. Use directives mainly in `.d.ts` files.

---

## `typeRoots` and `types` in tsconfig

### `typeRoots`

Controls **where** TypeScript looks for type declaration packages:

```json
{
  "compilerOptions": {
    "typeRoots": [
      "./src/types",           // Your custom types
      "./node_modules/@types"  // DefinitelyTyped
    ]
  }
}
```

- Default: `["./node_modules/@types"]`
- If specified, **only** these directories are searched.
- Each subdirectory is treated as a package.

### `types`

Controls **which** type packages are included:

```json
{
  "compilerOptions": {
    "types": ["node", "jest", "react"]
  }
}
```

- Default: all `@types/*` packages are included.
- If specified, **only** the listed packages are included.
- Useful to prevent unwanted global types from libraries.

### Common setups

```json
// Next.js project
{
  "compilerOptions": {
    "typeRoots": ["./src/types", "./node_modules/@types"],
    "types": ["node", "react", "react-dom"]
  },
  "include": ["src/**/*.ts", "src/**/*.tsx", "src/types/**/*.d.ts"]
}
```

```json
// Node.js API project
{
  "compilerOptions": {
    "typeRoots": ["./types", "./node_modules/@types"],
    "types": ["node", "express", "jest"]
  },
  "include": ["src/**/*.ts", "types/**/*.d.ts"]
}
```

---

## Project Structure for Declaration Files

```
project/
├── src/
│   ├── index.ts
│   └── ...
├── types/                    # or src/types/
│   ├── global.d.ts           # Global augmentations
│   ├── env.d.ts              # Environment variables
│   ├── assets.d.ts           # CSS, images, etc.
│   ├── express.d.ts          # Express augmentation
│   └── untyped-lib.d.ts      # Shims for untyped packages
├── tsconfig.json
└── package.json
```

---

## Practical: Full Declaration File for an Untyped Library

```ts
// types/legacy-chart-lib.d.ts
declare module "legacy-chart-lib" {
  export interface ChartOptions {
    type: "line" | "bar" | "pie" | "scatter";
    width?: number;
    height?: number;
    title?: string;
    colors?: string[];
    legend?: boolean | LegendOptions;
    animation?: boolean | AnimationOptions;
  }

  export interface LegendOptions {
    position: "top" | "bottom" | "left" | "right";
    fontSize?: number;
  }

  export interface AnimationOptions {
    duration: number;
    easing: "linear" | "ease-in" | "ease-out" | "ease-in-out";
  }

  export interface DataPoint {
    label: string;
    value: number;
    color?: string;
  }

  export interface Dataset {
    name: string;
    data: DataPoint[];
  }

  export class Chart {
    constructor(element: HTMLElement | string, options?: ChartOptions);

    setData(datasets: Dataset[]): void;
    addDataset(dataset: Dataset): void;
    removeDataset(name: string): void;

    render(): void;
    update(): void;
    destroy(): void;

    on(event: "click" | "hover", callback: (point: DataPoint) => void): void;
    off(event: "click" | "hover", callback: (point: DataPoint) => void): void;

    toImage(format?: "png" | "jpeg"): string;

    readonly isRendered: boolean;
  }

  export function createChart(
    element: HTMLElement | string,
    options?: ChartOptions
  ): Chart;

  export default Chart;
}
```

---

## Generating Declaration Files

When you're building a library, generate `.d.ts` files automatically:

```json
// tsconfig.json
{
  "compilerOptions": {
    "declaration": true,        // Generate .d.ts files
    "declarationDir": "./dist", // Output directory
    "emitDeclarationOnly": true // Only emit .d.ts (use another tool for JS)
  }
}
```

```json
// package.json
{
  "name": "my-library",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts"  // Point to generated declarations
}
```

---

## Key Takeaways

- `.d.ts` files contain **only type information** — they're the bridge between JS and TS.
- Use `@types/*` from DefinitelyTyped for popular untyped packages.
- Use `declare module "X"` to create type shims for truly untyped packages.
- Use `declare global` to extend `Window`, `Array`, `ProcessEnv`, etc.
- Asset imports (CSS, images, SVG) need `declare module "*.ext"` shims.
- Configure `typeRoots` and `types` in `tsconfig.json` to control type resolution.
- Triple-slash directives (`/// <reference ... />`) are used mainly in `.d.ts` files.
- When building libraries, use `declaration: true` to auto-generate `.d.ts` files.

---

## Related Notes

- [[Declaration-Merging]] — Module augmentation builds on declaration files
- [[Strict-Mode]] — tsconfig settings that affect type checking
- [[Generics]] — Declaration files often use generics for flexibility
