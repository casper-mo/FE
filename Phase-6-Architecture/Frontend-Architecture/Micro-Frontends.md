# Micro-Frontends: Module Federation & Architecture Patterns

## What Are Micro-Frontends?

Micro-frontends extend microservices principles to the frontend: independently developed, deployed, and maintained pieces of a web application, each owned by a different team.

> [!info] Definition
> A micro-frontend is a portion of the UI that represents a **business subdomain**, built and deployed independently, and composed into a single cohesive user experience.

---

## When Micro-Frontends Make Sense

| ✅ Good Fit | ❌ Bad Fit |
|---|---|
| Large organization (5+ frontend teams) | Small team (1–3 devs) |
| Independent deployment per team needed | Single deployable is fine |
| Different tech stacks per team | Same stack everywhere |
| Legacy migration (strangler fig) | Greenfield small app |
| Autonomous teams with clear domain ownership | Tight coupling between features |

> [!warning] Don't Over-Architect
> Micro-frontends add significant complexity. If you have a small team or a single product, a well-structured monolith or monorepo is almost always better.

---

## Integration Approaches

### 1. Build-Time Integration

Packages are installed as npm dependencies and bundled together at build time.

```json
// package.json of the shell app
{
  "dependencies": {
    "@team-a/header": "^2.1.0",
    "@team-b/product-list": "^1.4.0",
    "@team-c/checkout": "^3.0.0"
  }
}
```

> [!warning] Downsides
> - Requires redeployment of the shell when any micro-frontend updates
> - Versioning coordination needed
> - Not truly independent deployment

### 2. Runtime Integration (Module Federation)

Micro-frontends are loaded at **runtime** from separate deployed bundles. No redeployment of the shell needed.

### 3. iframe-Based

Each micro-frontend runs in an `<iframe>`. Full isolation but poor UX (no shared layout, double scrollbars, accessibility issues).

### 4. Server-Side Composition

Fragments are assembled on the server (e.g., using Edge Side Includes or a custom Node.js compositor).

---

## Module Federation (Webpack 5 / Rspack)

Module Federation allows a JavaScript application to dynamically load code from another application at runtime.

### Architecture

```
┌─────────────────────────────────────────┐
│              Shell (Host)                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐│
│  │  Header   │ │  Product │ │ Checkout ││
│  │ (Remote)  │ │ (Remote) │ │ (Remote) ││
│  └──────────┘ └──────────┘ └──────────┘│
└─────────────────────────────────────────┘
     ↑               ↑             ↑
  team-a.com     team-b.com   team-c.com
  (deployed      (deployed    (deployed
  separately)    separately)  separately)
```

### Host (Shell) Configuration

```javascript
// apps/shell/webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        header: 'header@https://team-a.example.com/remoteEntry.js',
        productList: 'productList@https://team-b.example.com/remoteEntry.js',
        checkout: 'checkout@https://team-c.example.com/remoteEntry.js',
      },
      shared: {
        react: { singleton: true, requiredVersion: '^19.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^19.0.0' },
      },
    }),
  ],
};
```

### Remote (Micro-Frontend) Configuration

```javascript
// apps/header/webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'header',
      filename: 'remoteEntry.js',
      exposes: {
        './Header': './src/Header',
        './UserMenu': './src/UserMenu',
      },
      shared: {
        react: { singleton: true, requiredVersion: '^19.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^19.0.0' },
      },
    }),
  ],
};
```

### Loading Remote Components in the Shell

```typescript
// apps/shell/src/App.tsx
import React, { Suspense, lazy } from 'react';

// Dynamic imports of remote modules
const Header = lazy(() => import('header/Header'));
const ProductList = lazy(() => import('productList/ProductList'));
const Checkout = lazy(() => import('checkout/CheckoutForm'));

function App() {
  return (
    <div>
      <Suspense fallback={<div>Loading header...</div>}>
        <Header />
      </Suspense>

      <main>
        <Suspense fallback={<div>Loading products...</div>}>
          <ProductList />
        </Suspense>
      </main>

      <Suspense fallback={<div>Loading checkout...</div>}>
        <Checkout />
      </Suspense>
    </div>
  );
}

export default App;
```

### Type Declarations for Remotes

```typescript
// apps/shell/src/types/remotes.d.ts
declare module 'header/Header' {
  const Header: React.ComponentType;
  export default Header;
}

declare module 'productList/ProductList' {
  const ProductList: React.ComponentType;
  export default ProductList;
}

declare module 'checkout/CheckoutForm' {
  const CheckoutForm: React.ComponentType;
  export default CheckoutForm;
}
```

---

## Shared Dependencies

> [!tip] Singleton Shared Libraries
> Libraries like React must be loaded **once** (singleton). Module Federation handles this — it negotiates which version to use at runtime.

```javascript
shared: {
  react: {
    singleton: true,        // Only one copy loaded
    requiredVersion: '^19.0.0',
    eager: false,           // Lazy-load (default)
  },
  'react-dom': {
    singleton: true,
    requiredVersion: '^19.0.0',
  },
  // Shared state libraries
  '@tanstack/react-query': {
    singleton: true,
    requiredVersion: '^5.0.0',
  },
}
```

---

## Communication Between Micro-Frontends

### 1. Custom Events

```typescript
// Product micro-frontend — dispatch event
function addToCart(product: Product) {
  const event = new CustomEvent('cart:add', {
    detail: { product },
  });
  window.dispatchEvent(event);
}

// Checkout micro-frontend — listen for event
useEffect(() => {
  const handler = (e: CustomEvent) => {
    setCartItems((prev) => [...prev, e.detail.product]);
  };
  window.addEventListener('cart:add', handler as EventListener);
  return () => window.removeEventListener('cart:add', handler as EventListener);
}, []);
```

### 2. Shared State (Global Store)

```typescript
// packages/shared-store/src/eventBus.ts
type Callback = (data: unknown) => void;

class EventBus {
  private listeners: Map<string, Set<Callback>> = new Map();

  on(event: string, callback: Callback) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(callback);
    return () => this.listeners.get(event)?.delete(callback);
  }

  emit(event: string, data: unknown) {
    this.listeners.get(event)?.forEach((cb) => cb(data));
  }
}

// Singleton on window for cross-micro-frontend access
(window as any).__EVENT_BUS__ = (window as any).__EVENT_BUS__ || new EventBus();
export const eventBus: EventBus = (window as any).__EVENT_BUS__;
```

### 3. URL/Route-Based Communication

```typescript
// Navigate between micro-frontends using URLs
// Each micro-frontend owns its routes
// Shell handles top-level routing

// /products/* → Product micro-frontend
// /checkout/* → Checkout micro-frontend
// /account/*  → Account micro-frontend
```

---

## Module Federation with Next.js

Using `@module-federation/nextjs-mf`:

```javascript
// next.config.js (Shell)
const NextFederationPlugin = require('@module-federation/nextjs-mf');

module.exports = {
  webpack(config, options) {
    config.plugins.push(
      new NextFederationPlugin({
        name: 'shell',
        remotes: {
          checkout: `checkout@${process.env.CHECKOUT_URL}/_next/static/${options.isServer ? 'ssr' : 'chunks'}/remoteEntry.js`,
        },
        shared: {},
      })
    );
    return config;
  },
};
```

---

## Trade-Offs

> [!success] Pros
> - Independent deployment per team
> - Technology diversity (different frameworks possible)
> - Team autonomy and scalability
> - Isolated failures

> [!danger] Cons
> - Increased complexity (webpack config, shared deps, communication)
> - Larger bundle sizes (duplicate code possible)
> - UX consistency harder to maintain
> - Debugging across boundaries is painful
> - Performance overhead from runtime loading
> - Testing integration points is complex

---

## Key Takeaways

> [!abstract] Summary
> - Micro-frontends = independently deployed frontend pieces
> - **Module Federation** enables runtime integration without redeployment
> - Mark `react` and `react-dom` as **singleton** shared dependencies
> - Communication via custom events, shared store, or URL routing
> - Only use micro-frontends for **large organizations** with autonomous teams
> - For most teams: a monorepo with well-defined boundaries is sufficient
> - Build-time integration is simpler; runtime is more flexible
