# Vite

## What is Vite?

Vite is a **next-generation frontend build tool** created by Evan You (creator of Vue). It provides an extremely fast development experience using native ES modules and esbuild for pre-bundling.

---

## Why Vite is Fast

### Dev Server: Native ESM

Instead of bundling the entire app before serving (like Webpack), Vite serves source files over native ES modules. The browser handles the module graph.

```
Traditional Bundler:        Vite:
  Bundle everything    →    Serve files on demand
  Wait for full build  →    Instant server start
  Rebundle on change   →    HMR via native ESM
```

### esbuild Pre-Bundling

Vite uses **esbuild** (written in Go) to pre-bundle dependencies. This is 10-100x faster than JavaScript-based bundlers.

```
node_modules (CommonJS/UMD)  →  esbuild  →  ESM-compatible bundles
```

> [!tip] First Run
> On the first `vite dev`, Vite pre-bundles dependencies and caches them in `node_modules/.vite`. Subsequent starts are near-instant.

---

## Configuration: `vite.config.ts`

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],

  // Dev server options
  server: {
    port: 3000,
    open: true,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },

  // Build options
  build: {
    outDir: 'dist',
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router-dom'],
        },
      },
    },
  },

  // Path aliases
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
    },
  },

  // CSS options
  css: {
    modules: {
      localsConvention: 'camelCaseOnly',
    },
    preprocessorOptions: {
      scss: {
        additionalData: `@import "@/styles/variables.scss";`,
      },
    },
  },
});
```

---

## Plugin System

Vite's plugin system is **Rollup-compatible** with additional Vite-specific hooks.

### Using Plugins

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import svgr from 'vite-plugin-svgr';
import checker from 'vite-plugin-checker';

export default defineConfig({
  plugins: [
    react(),
    svgr(),                         // Import SVGs as React components
    checker({ typescript: true }),   // Type checking in dev
  ],
});
```

### Writing a Custom Plugin

```ts
function myPlugin(): Plugin {
  return {
    name: 'my-plugin',

    // Rollup hooks
    resolveId(source) {
      if (source === 'virtual:my-module') {
        return source;
      }
    },
    load(id) {
      if (id === 'virtual:my-module') {
        return `export const msg = "Hello from virtual module"`;
      }
    },

    // Vite-specific hooks
    configureServer(server) {
      server.middlewares.use((req, res, next) => {
        // Custom middleware
        next();
      });
    },
    transformIndexHtml(html) {
      return html.replace(
        '</head>',
        '<script>console.log("injected")</script></head>'
      );
    },
  };
}
```

> [!tip] Plugin Ordering
> Use `enforce: 'pre'` or `enforce: 'post'` to control when your plugin runs relative to Vite's internal plugins.

---

## HMR (Hot Module Replacement)

Vite provides lightning-fast HMR that preserves application state.

```ts
// Vite HMR API
if (import.meta.hot) {
  import.meta.hot.accept('./module.js', (newModule) => {
    // Handle the updated module
    newModule.render();
  });

  import.meta.hot.dispose(() => {
    // Cleanup before module is replaced
  });
}
```

React Fast Refresh is built into `@vitejs/plugin-react`:

```ts
// Works automatically — no setup needed
// Component state is preserved on edits
export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

---

## Environment Variables

Vite exposes env variables on `import.meta.env`.

```bash
# .env
VITE_API_URL=https://api.example.com
VITE_APP_TITLE=My App
# Non-VITE_ prefixed vars are NOT exposed to client code
DB_PASSWORD=secret
```

```ts
// Access in code
console.log(import.meta.env.VITE_API_URL);
console.log(import.meta.env.MODE);       // 'development' or 'production'
console.log(import.meta.env.DEV);        // true in dev
console.log(import.meta.env.PROD);       // true in production
console.log(import.meta.env.SSR);        // true during SSR
```

```bash
# .env.development — loaded in dev
# .env.production  — loaded in production
# .env.local       — local overrides (gitignored)
# .env.staging     — custom mode: vite build --mode staging
```

> [!warning] Security
> Only variables prefixed with `VITE_` are exposed to client code. Never put secrets in `VITE_` variables — they end up in the bundle.

---

## Build Optimizations

Vite uses **Rollup** under the hood for production builds.

```ts
export default defineConfig({
  build: {
    // Chunk size warning limit (kB)
    chunkSizeWarningLimit: 500,

    // Minification (default: esbuild, can use terser)
    minify: 'esbuild',

    // Target browsers
    target: 'es2020',

    // CSS code splitting
    cssCodeSplit: true,

    // Manual chunk splitting
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('node_modules')) {
            if (id.includes('react')) return 'react-vendor';
            if (id.includes('lodash')) return 'lodash';
            return 'vendor';
          }
        },
      },
    },
  },
});
```

### Library Mode

```ts
// Build a library instead of an app
export default defineConfig({
  build: {
    lib: {
      entry: path.resolve(__dirname, 'src/index.ts'),
      name: 'MyLib',
      formats: ['es', 'umd'],
      fileName: (format) => `my-lib.${format}.js`,
    },
    rollupOptions: {
      external: ['react', 'react-dom'],
      output: {
        globals: {
          react: 'React',
          'react-dom': 'ReactDOM',
        },
      },
    },
  },
});
```

---

## Comparison with Webpack

| Feature          | Vite                  | Webpack                 |
| ---------------- | --------------------- | ----------------------- |
| Dev server       | Native ESM (instant)  | Bundle first (slow)     |
| HMR speed        | ~50ms                 | ~500ms+                 |
| Config           | Minimal               | Verbose                 |
| Production build | Rollup                | Webpack                 |
| Pre-bundling     | esbuild               | N/A                     |
| Plugin ecosystem | Growing (Rollup compat)| Massive                |
| SSR support      | Built-in              | Requires setup          |

---

## Key Takeaways

- Vite provides near-instant dev server startup via native ESM
- esbuild pre-bundles dependencies at Go-level speed
- The plugin system is Rollup-compatible with Vite-specific hooks
- Only `VITE_` prefixed env vars are exposed to client code
- Production builds use Rollup for optimized output
- Use `manualChunks` for fine-grained code splitting control
- Vite is the default for new React, Vue, Svelte, and SolidJS projects
