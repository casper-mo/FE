# Turbopack

## What is Turbopack?

Turbopack is a **Rust-based incremental bundler** built by Vercel (created by Tobias Koppers, the creator of Webpack). It's designed as the successor to Webpack, optimized for the JavaScript and TypeScript ecosystem.

---

## Why Turbopack?

### Speed

Turbopack is built in **Rust** and uses an incremental computation model. It only recomputes what actually changed.

```
Cold start comparison (large app):
  Webpack:    ~12s
  Vite:       ~4s
  Turbopack:  ~1.5s

HMR update:
  Webpack:    ~500ms
  Vite:       ~100ms
  Turbopack:  ~10ms
```

> [!tip] Incremental by Design
> Turbopack uses **function-level caching**. If a function's inputs haven't changed, its output is reused from cache. This applies to file reading, parsing, transforming, and bundling.

### Architecture

```
┌─────────────────────────┐
│     Turbo Engine         │  ← Incremental computation engine
├─────────────────────────┤
│     Turbopack            │  ← Bundler built on Turbo Engine
├─────────────────────────┤
│     Next.js Integration  │  ← First-class Next.js support
└─────────────────────────┘
```

---

## Using with Next.js

### Enabling Turbopack

```bash
# Start dev server with Turbopack
next dev --turbo

# Or in package.json
{
  "scripts": {
    "dev": "next dev --turbo"
  }
}
```

### next.config.js Compatibility

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Turbopack-specific configuration (Next.js 14+)
  experimental: {
    turbo: {
      // Webpack loader aliases for Turbopack
      rules: {
        '*.svg': {
          loaders: ['@svgr/webpack'],
          as: '*.js',
        },
      },

      // Resolve aliases
      resolveAlias: {
        underscore: 'lodash',
        mocha: { browser: 'mocha/browser-entry.js' },
      },

      // Resolve extensions
      resolveExtensions: ['.mdx', '.tsx', '.ts', '.jsx', '.js', '.json'],
    },
  },
};

module.exports = nextConfig;
```

---

## Features Supported

### What Works Today

- ✅ JavaScript / TypeScript compilation
- ✅ JSX / TSX transformation
- ✅ CSS Modules
- ✅ Tailwind CSS
- ✅ `next/image`, `next/font`, `next/link`
- ✅ App Router and Pages Router
- ✅ Server Components and Client Components
- ✅ Route Handlers
- ✅ Middleware
- ✅ Hot Module Replacement (HMR)
- ✅ Fast Refresh
- ✅ `@next/mdx`
- ✅ PostCSS

### Current Limitations

- ⚠️ Production builds (`next build --turbo`) — available in Next.js 15+
- ⚠️ Some Webpack plugins have no Turbopack equivalent
- ⚠️ Custom Webpack configurations need migration
- ⚠️ Some community loaders may not be supported

> [!warning] Development Only (Initially)
> Turbopack initially shipped for `next dev` only. Production build support (`next build --turbo`) became available starting Next.js 15. Always check the latest release notes.

---

## Speed Comparison

### Local Development

```
Benchmark: 5,000 module app (cold start)

┌──────────┬───────────┬──────────────┐
│ Bundler  │ Cold Start│ HMR Update   │
├──────────┼───────────┼──────────────┤
│ Webpack  │ 12.4s     │ 530ms        │
│ Vite     │ 4.2s      │ 95ms         │
│ Turbopack│ 1.8s      │ 12ms         │
└──────────┴───────────┴──────────────┘
```

### Why So Fast

1. **Rust** — No garbage collection, native performance
2. **Incremental computation** — Only recompute what changed
3. **Lazy bundling** — Only bundle what the browser requests
4. **Parallel processing** — Multi-core utilization
5. **Persistent caching** — Results survive across restarts

```
Request: /dashboard

Webpack:    Bundle ALL pages → Serve /dashboard
Turbopack:  Only bundle /dashboard (and its deps)
```

> [!tip] Lazy Compilation
> Turbopack only compiles the pages you visit. If your app has 500 routes but you only visit `/dashboard`, it only compiles that route and its dependencies.

---

## Migration from Webpack

### Step 1: Try `--turbo`

```bash
# Simply add --turbo and test
next dev --turbo
```

### Step 2: Replace Webpack Loaders

```js
// Before (webpack config in next.config.js)
module.exports = {
  webpack: (config) => {
    config.module.rules.push({
      test: /\.svg$/,
      use: ['@svgr/webpack'],
    });
    return config;
  },
};

// After (Turbopack config)
module.exports = {
  experimental: {
    turbo: {
      rules: {
        '*.svg': {
          loaders: ['@svgr/webpack'],
          as: '*.js',
        },
      },
    },
  },
};
```

### Step 3: Check Unsupported Features

```bash
# Run dev and watch for warnings
next dev --turbo 2>&1 | grep -i "unsupported\|warning\|error"
```

### Common Migration Issues

| Webpack Feature       | Turbopack Status      | Alternative              |
| --------------------- | --------------------- | ------------------------ |
| Custom loaders        | Partial support       | Use `turbo.rules`        |
| `webpack()` callback  | Not supported         | Use `turbo` config       |
| DefinePlugin          | Built-in env support  | Use `.env` files         |
| Module Federation     | Not yet supported     | Use separate deploys     |
| Custom resolve plugins| Not supported         | Use `resolveAlias`       |

---

## Turbopack vs Vite

| Feature            | Turbopack               | Vite                    |
| ------------------ | ----------------------- | ----------------------- |
| Language           | Rust                    | JS + Go (esbuild)      |
| Dev approach       | Lazy bundling           | Native ESM              |
| Build              | Rust-based bundler      | Rollup                  |
| Framework          | Next.js first           | Framework agnostic      |
| HMR speed          | ~10ms                   | ~50ms                   |
| Ecosystem          | Next.js only (for now)  | Vue, React, Svelte, etc |
| Maturity           | Newer                   | Production-ready        |

---

## Debugging Turbopack

```bash
# Verbose logging
TURBOPACK_DEBUG=1 next dev --turbo

# Check which modules are compiled
NEXT_TURBOPACK_TRACING=1 next dev --turbo

# Trace output for performance analysis
TURBOPACK_TRACE=1 next dev --turbo
```

---

## Key Takeaways

- Turbopack is a Rust-based bundler designed to replace Webpack
- It uses **incremental computation** and **lazy bundling** for extreme speed
- Enable it with `next dev --turbo` in Next.js projects
- HMR updates in ~10ms vs Webpack's ~500ms
- Production builds are supported starting Next.js 15
- Migration involves converting `webpack()` config to `turbo` config
- Currently tightly coupled with Next.js — not a standalone bundler yet
- Check compatibility before migrating — some Webpack features aren't supported
