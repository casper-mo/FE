# Monorepo Setup (Turborepo, Nx)

## What is a Monorepo?

A **monorepo** is a single repository containing multiple projects/packages that may or may not be related. It enables shared code, consistent tooling, and atomic changes across packages.

> [!info] Monorepo vs Polyrepo
> **Monorepo:** One repo, many packages — `apps/web`, `apps/admin`, `packages/ui`, `packages/utils`
> **Polyrepo:** Separate repos per project — changes across repos require coordinated PRs

---

## When to Use a Monorepo

| Use a Monorepo When | Avoid When |
|---|---|
| Multiple apps share code (UI, types, utils) | Single small app |
| You want atomic cross-project changes | Teams have very different tech stacks |
| Consistent tooling/linting across projects | Organization is not ready for the complexity |
| Multiple deployable apps (web, admin, mobile) | Simple project with no shared code |
| Design system + consuming apps | |

---

## Workspace Structure

```
my-monorepo/
├── apps/
│   ├── web/                    ← Next.js main app
│   │   ├── src/
│   │   ├── package.json
│   │   └── next.config.js
│   ├── admin/                  ← Next.js admin panel
│   │   ├── src/
│   │   ├── package.json
│   │   └── next.config.js
│   └── docs/                   ← Documentation site
│       ├── src/
│       └── package.json
│
├── packages/
│   ├── ui/                     ← Shared component library
│   │   ├── src/
│   │   │   ├── Button.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── utils/                  ← Shared utilities
│   │   ├── src/
│   │   │   ├── formatDate.ts
│   │   │   ├── cn.ts
│   │   │   └── index.ts
│   │   └── package.json
│   ├── types/                  ← Shared TypeScript types
│   │   ├── src/
│   │   │   └── index.ts
│   │   └── package.json
│   ├── eslint-config/          ← Shared ESLint config
│   │   └── index.js
│   └── tsconfig/               ← Shared TS configs
│       ├── base.json
│       ├── nextjs.json
│       └── react-library.json
│
├── turbo.json
├── package.json                ← root
└── pnpm-workspace.yaml
```

---

## Turborepo

### Root `package.json`

```json
{
  "name": "my-monorepo",
  "private": true,
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "clean": "turbo run clean"
  },
  "devDependencies": {
    "turbo": "^2.0.0"
  },
  "packageManager": "pnpm@9.0.0"
}
```

### `pnpm-workspace.yaml`

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

### `turbo.json` — Pipeline Configuration

```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {
      "dependsOn": ["^build"]
    },
    "test": {
      "dependsOn": ["build"]
    },
    "clean": {
      "cache": false
    }
  }
}
```

> [!tip] Pipeline Keys
> - `dependsOn: ["^build"]` — Run `build` in **dependencies** first (topological order)
> - `outputs` — Files to cache for faster rebuilds
> - `cache: false` — Don't cache `dev` tasks
> - `persistent: true` — Long-running tasks (dev servers)

### Caching

Turborepo caches task outputs based on inputs (source files, env vars). If inputs haven't changed, it replays the cached output.

```bash
# First run — full build
$ turbo run build
# ... builds everything

# Second run (no changes) — cache hit
$ turbo run build
# >>> FULL TURBO — all cached, completes instantly
```

### Remote Caching

```bash
# Login to Vercel for remote caching
npx turbo login

# Link the repo
npx turbo link

# Now cache is shared across CI and team members
```

> [!success] Remote Caching Benefits
> - CI builds are dramatically faster
> - Team members share cache — if someone already built it, you get it instantly
> - Works with Vercel Remote Cache or self-hosted (Ducktape, custom S3)

---

## Nx

### Setup

```bash
npx create-nx-workspace@latest my-monorepo --preset=next
```

### Project Graph

Nx analyzes imports to build a **dependency graph** of all projects. This enables:
- Affected commands (only build/test what changed)
- Task orchestration with caching
- Visualization

```bash
# Visualize the project graph
npx nx graph

# Only run tests for affected projects
npx nx affected -t test

# Build a specific project
npx nx build web
```

### `nx.json`

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "cache": true
    },
    "lint": {
      "cache": true
    },
    "test": {
      "cache": true
    }
  },
  "defaultBase": "main"
}
```

### Generators

Nx provides generators to scaffold code consistently:

```bash
# Generate a new React library
npx nx generate @nx/react:library ui --directory=packages/ui

# Generate a new Next.js app
npx nx generate @nx/next:application admin --directory=apps/admin

# Generate a component inside a library
npx nx generate @nx/react:component Button --project=ui
```

---

## Sharing Code Between Packages

### Shared UI Package

```typescript
// packages/ui/src/Button.tsx
import { cn } from '@repo/utils';

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
}

export function Button({ variant = 'primary', size = 'md', className, children, ...props }: ButtonProps) {
  return (
    <button
      className={cn(
        'rounded-md font-medium transition-colors',
        {
          'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
          'bg-gray-200 text-gray-800 hover:bg-gray-300': variant === 'secondary',
          'bg-red-600 text-white hover:bg-red-700': variant === 'danger',
        },
        {
          'px-3 py-1.5 text-sm': size === 'sm',
          'px-4 py-2 text-base': size === 'md',
          'px-6 py-3 text-lg': size === 'lg',
        },
        className
      )}
      {...props}
    >
      {children}
    </button>
  );
}
```

### Shared UI `package.json`

```json
{
  "name": "@repo/ui",
  "version": "0.0.0",
  "private": true,
  "exports": {
    ".": "./src/index.ts",
    "./button": "./src/Button.tsx",
    "./modal": "./src/Modal.tsx"
  },
  "peerDependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@repo/tsconfig": "workspace:*",
    "typescript": "^5.4.0"
  }
}
```

### Consuming in an App

```typescript
// apps/web/src/app/page.tsx
import { Button } from '@repo/ui';
import { formatDate } from '@repo/utils';

export default function HomePage() {
  return (
    <div>
      <h1>Welcome</h1>
      <p>Today is {formatDate(new Date())}</p>
      <Button variant="primary">Get Started</Button>
    </div>
  );
}
```

---

## Turborepo vs Nx Comparison

| Feature | Turborepo | Nx |
|---|---|---|
| Setup complexity | Simple | More features, steeper curve |
| Caching | ✅ Local + Remote | ✅ Local + Nx Cloud |
| Task orchestration | ✅ Pipeline-based | ✅ Graph-based |
| Code generation | ❌ (use other tools) | ✅ Built-in generators |
| Affected commands | ❌ | ✅ `nx affected` |
| Plugins ecosystem | Minimal | Rich (Next.js, React, Node, etc.) |
| IDE integration | Basic | VS Code extension |
| Best for | Simplicity, Vercel ecosystem | Large orgs, advanced features |

---

## Package Versioning

For **internal packages** (private, not published to npm), use `workspace:*`:

```json
{
  "dependencies": {
    "@repo/ui": "workspace:*",
    "@repo/utils": "workspace:*"
  }
}
```

For **publishable packages**, use [Changesets](https://github.com/changesets/changesets):

```bash
# Install changesets
pnpm add -Dw @changesets/cli

# Init
pnpm changeset init

# Create a changeset (describe what changed)
pnpm changeset

# Version packages
pnpm changeset version

# Publish to npm
pnpm changeset publish
```

---

## Key Takeaways

> [!abstract] Summary
> - Monorepos shine when multiple apps share code and tooling
> - **Turborepo** is simpler — great for Vercel/Next.js ecosystems
> - **Nx** is more feature-rich — generators, affected commands, plugins
> - Use `workspace:*` for internal packages
> - Remote caching makes CI dramatically faster
> - Barrel exports (`index.ts`) define the public API of each package
> - Start simple — you can always add more structure later
