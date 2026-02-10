# Module Federation

## What is Module Federation?

Module Federation is a **Webpack 5 feature** that allows multiple independently built applications to share code at runtime. It's one of the primary architectural patterns for building **micro-frontends**.

---

## Core Concepts

```
┌─────────────────┐     ┌─────────────────┐
│   Host App       │ ←── │   Remote App     │
│  (Shell/Container)│     │  (Micro-frontend)│
│                  │     │                  │
│  Consumes remote │     │  Exposes modules │
│  modules         │     │  at runtime      │
└─────────────────┘     └─────────────────┘
         │                       │
         └────── Shared deps ────┘
              (React, etc.)
```

### Key Terms

- **Host** — The application that consumes remote modules
- **Remote** — The application that exposes modules
- **Shared** — Dependencies shared between host and remote to avoid duplication
- **Exposed** — Modules a remote makes available to hosts
- **Container** — The runtime wrapper that manages module loading

> [!tip] Bidirectional
> Any application can be **both** a host and a remote simultaneously. App A can consume modules from App B while also exposing modules to App C.

---

## Basic Setup

### Remote Application (exposes modules)

```js
// remote-app/webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  output: {
    publicPath: 'http://localhost:3001/',
    uniqueName: 'remoteApp',
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'remoteApp',
      filename: 'remoteEntry.js',
      
      // Modules to expose
      exposes: {
        './Button': './src/components/Button',
        './Header': './src/components/Header',
        './useAuth': './src/hooks/useAuth',
      },
      
      // Shared dependencies
      shared: {
        react: { singleton: true, requiredVersion: '^18.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^18.0.0' },
      },
    }),
  ],
};
```

### Host Application (consumes modules)

```js
// host-app/webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  output: {
    publicPath: 'http://localhost:3000/',
  },
  plugins: [
    new ModuleFederationPlugin({
      name: 'hostApp',
      
      // Remote applications to consume
      remotes: {
        remoteApp: 'remoteApp@http://localhost:3001/remoteEntry.js',
      },
      
      // Shared dependencies
      shared: {
        react: { singleton: true, requiredVersion: '^18.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^18.0.0' },
      },
    }),
  ],
};
```

### Using Remote Modules

```tsx
// host-app/src/App.tsx
import React, { Suspense } from 'react';

// Lazy load remote module
const RemoteButton = React.lazy(() => import('remoteApp/Button'));
const RemoteHeader = React.lazy(() => import('remoteApp/Header'));

function App() {
  return (
    <div>
      <Suspense fallback={<div>Loading header...</div>}>
        <RemoteHeader />
      </Suspense>

      <main>
        <h1>Host Application</h1>
        <Suspense fallback={<div>Loading button...</div>}>
          <RemoteButton onClick={() => alert('Clicked!')}>
            Remote Button
          </RemoteButton>
        </Suspense>
      </main>
    </div>
  );
}
```

### TypeScript Declarations

```ts
// host-app/src/remotes.d.ts
declare module 'remoteApp/Button' {
  const Button: React.FC<{
    onClick?: () => void;
    children: React.ReactNode;
  }>;
  export default Button;
}

declare module 'remoteApp/Header' {
  const Header: React.FC;
  export default Header;
}
```

---

## Shared Dependencies

Shared dependencies prevent duplicate loading of large packages.

```js
shared: {
  react: {
    singleton: true,         // Only one instance globally
    requiredVersion: '^18.0.0',
    eager: false,            // Lazy load (default)
    strictVersion: false,    // Don't throw on version mismatch
  },
  'react-dom': {
    singleton: true,
    requiredVersion: '^18.0.0',
  },
  'react-router-dom': {
    singleton: true,
    requiredVersion: '^6.0.0',
  },
  // Auto-share all package.json dependencies
  ...require('./package.json').dependencies,
}
```

> [!warning] Singleton Mode
> Use `singleton: true` for packages that must have **one global instance** (React, React Router, state libraries). Multiple React instances cause the "hooks" error.

---

## Dynamic Remotes

Load remote applications dynamically at runtime (not hardcoded in config).

```js
// webpack.config.js — no static remotes needed
new ModuleFederationPlugin({
  name: 'hostApp',
  remotes: {},  // Empty — we'll load dynamically
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
});
```

```ts
// src/utils/loadRemote.ts
type Factory = () => any;
type Container = {
  init: (shared: any) => Promise<void>;
  get: (module: string) => Promise<Factory>;
};

declare const __webpack_init_sharing__: (scope: string) => Promise<void>;
declare const __webpack_share_scopes__: any;

export async function loadRemoteModule(
  remoteUrl: string,
  scope: string,
  module: string
) {
  // Load the remote entry
  await new Promise<void>((resolve, reject) => {
    const script = document.createElement('script');
    script.src = remoteUrl;
    script.onload = () => resolve();
    script.onerror = reject;
    document.head.appendChild(script);
  });

  // Initialize shared scope
  await __webpack_init_sharing__('default');

  const container: Container = (window as any)[scope];
  await container.init(__webpack_share_scopes__.default);

  const factory = await container.get(module);
  return factory();
}

// Usage
const RemoteWidget = React.lazy(async () => {
  const module = await loadRemoteModule(
    'https://widgets.example.com/remoteEntry.js',
    'widgetApp',
    './Widget'
  );
  return module;
});
```

---

## Version Management

### Handling Version Mismatches

```js
shared: {
  react: {
    singleton: true,
    requiredVersion: '^18.0.0',
    // If versions are incompatible:
    strictVersion: true,    // Throw error
    // Or
    strictVersion: false,   // Use available version (warn in console)
  },
}
```

### Strategy: Compatible Ranges

```js
// Remote A: react 18.2.0
// Remote B: react 18.3.0
// Host: react 18.2.0

// All use `^18.0.0` — compatible ✅
// Webpack picks the highest compatible version
```

> [!tip] Version Alignment
> Use tools like **Renovate** or **Dependabot** to keep shared dependencies aligned across micro-frontends. Major version mismatches will cause runtime errors.

---

## Error Handling

```tsx
// Robust remote loading with error boundary
class RemoteErrorBoundary extends React.Component<
  { children: React.ReactNode; fallback: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error) {
    console.error('Remote module failed to load:', error);
    // Report to monitoring service
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}

// Usage
<RemoteErrorBoundary fallback={<LocalButton />}>
  <Suspense fallback={<Skeleton />}>
    <RemoteButton />
  </Suspense>
</RemoteErrorBoundary>
```

---

## Module Federation with Next.js

Using `@module-federation/nextjs-mf`:

```js
// next.config.js
const NextFederationPlugin = require('@module-federation/nextjs-mf');

module.exports = {
  webpack(config, options) {
    config.plugins.push(
      new NextFederationPlugin({
        name: 'host',
        filename: 'static/chunks/remoteEntry.js',
        remotes: {
          remote: `remote@http://localhost:3001/_next/static/${
            options.isServer ? 'ssr' : 'chunks'
          }/remoteEntry.js`,
        },
        shared: {},
        extraOptions: {
          exposePages: true,
        },
      })
    );
    return config;
  },
};
```

---

## Module Federation 2.0

The next evolution of Module Federation with improved DX.

```js
// Uses @module-federation/enhanced
const { ModuleFederationPlugin } = require('@module-federation/enhanced/webpack');

new ModuleFederationPlugin({
  name: 'host',
  remotes: {
    remote: 'remote@http://localhost:3001/mf-manifest.json',
  },
  shared: ['react', 'react-dom'],
});
```

Key improvements:
- **Manifest-based loading** — JSON manifest instead of global script
- **Type safety** — Automatic TypeScript type generation
- **Runtime plugins** — Extensible loading behavior
- **Better dev experience** — Chrome extension for debugging

---

## Key Takeaways

- Module Federation enables **runtime code sharing** between independent apps
- Use `singleton: true` for React and other global state libraries
- Dynamic remotes enable loading micro-frontends from a registry
- Always wrap remote modules in `Suspense` + Error Boundaries
- Keep shared dependencies aligned across micro-frontends
- Module Federation 2.0 improves DX with manifests and type safety
- Alternative to Module Federation: **Native Federation** for Vite/Rollup
