# Package Management

## npm

npm (Node Package Manager) is the **default package manager** for Node.js.

### Common Commands

```bash
# Install all dependencies
npm install              # or npm i

# Install with exact lockfile
npm ci                   # Clean install (CI recommended)

# Add dependencies
npm install react        # production dependency
npm install -D vitest    # dev dependency
npm install -g typescript # global

# Remove
npm uninstall lodash

# Update
npm update               # Update within semver ranges
npm outdated             # Check for outdated packages

# Scripts
npm run build
npm run dev
npm test                 # shorthand: no "run" needed
npm start                # shorthand

# Info
npm list --depth=0       # Installed packages
npm audit                # Security vulnerabilities
npm audit fix            # Auto-fix vulnerabilities
```

### `package-lock.json`

- Locks exact dependency versions for reproducible builds
- **Always commit** `package-lock.json` to git
- Use `npm ci` in CI (faster, uses lockfile exactly)

> [!tip] npm ci vs npm install
>
> - `npm install` may update the lockfile
> - `npm ci` strictly uses the lockfile — if it doesn't match `package.json`, it fails. Always use `npm ci` in CI pipelines.

---

## pnpm

pnpm is a **fast, disk-efficient** package manager that uses a content-addressable store.

### Why pnpm?

```
npm/yarn:
  project-a/node_modules/react → full copy (45MB)
  project-b/node_modules/react → full copy (45MB)
  Total: 90MB

pnpm:
  ~/.pnpm-store/react → single copy (45MB)
  project-a/node_modules/react → hard link
  project-b/node_modules/react → hard link
  Total: 45MB (shared)
```

### Common Commands

```bash
# Install
pnpm install             # or pnpm i
pnpm install --frozen-lockfile  # CI mode

# Add
pnpm add react
pnpm add -D vitest
pnpm add -g typescript

# Remove
pnpm remove lodash

# Update
pnpm update
pnpm outdated

# Scripts
pnpm run build
pnpm dev                 # "run" is optional

# Store management
pnpm store status
pnpm store prune         # Remove unreferenced packages
```

### Strict Mode

pnpm uses a **strict `node_modules` structure** by default. You can only import packages listed in your `package.json`.

```
# pnpm creates a flat node_modules with symlinks:
node_modules/
  .pnpm/
    react@18.2.0/node_modules/react/
    react-dom@18.2.0/node_modules/react-dom/
  react → .pnpm/react@18.2.0/node_modules/react
  react-dom → .pnpm/react-dom@18.2.0/node_modules/react-dom
```

> [!warning] Phantom Dependencies
> npm/yarn let you import packages that are transitive dependencies (not in your `package.json`). pnpm blocks this. If your code breaks on pnpm, you have phantom dependency issues.

---

## Yarn

Yarn was created by Facebook as a faster alternative to npm. Yarn Berry (v2+) introduced PnP (Plug'n'Play).

### Yarn Classic (v1)

```bash
yarn install
yarn add react
yarn add -D vitest
yarn remove lodash
yarn run build
```

### Yarn Berry (v4+) with PnP

```bash
# Enable PnP (no node_modules!)
yarn set version berry
yarn install

# Packages stored in .yarn/cache as zip files
# No node_modules directory
```

```yaml
# .yarnrc.yml
nodeLinker: pnp # or 'node-modules' for compatibility
enableGlobalCache: true
```

> [!tip] Yarn PnP Trade-offs
> **Pros**: Faster installs, zero `node_modules`, strict dependency resolution
> **Cons**: Some packages don't support PnP, requires VS Code SDK setup

---

## Workspaces (Monorepos)

All three package managers support workspaces for managing multiple packages.

### npm Workspaces

```json
// root package.json
{
  "workspaces": ["apps/*", "packages/*"]
}
```

```bash
# Run command in a workspace
npm run build -w apps/web
npm run build --workspaces  # All workspaces
npm install lodash -w packages/utils
```

### pnpm Workspaces

```yaml
# pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
```

```bash
# Run in a workspace
pnpm --filter @myorg/web build
pnpm --filter "./apps/*" build     # Glob filter
pnpm -r build                       # All packages (recursive)
pnpm --filter @myorg/web add lodash # Add to specific package
```

### Workspace Structure

```
monorepo/
├── package.json
├── pnpm-workspace.yaml
├── apps/
│   ├── web/
│   │   └── package.json        # name: "@myorg/web"
│   └── api/
│       └── package.json        # name: "@myorg/api"
├── packages/
│   ├── ui/
│   │   └── package.json        # name: "@myorg/ui"
│   └── utils/
│       └── package.json        # name: "@myorg/utils"
└── turbo.json                   # Optional: Turborepo
```

### Internal Package References

```json
// apps/web/package.json
{
  "dependencies": {
    "@myorg/ui": "workspace:*",
    "@myorg/utils": "workspace:*"
  }
}
```

---

## Comparison Table

| Feature          | npm                 | pnpm              | Yarn Berry       |
| ---------------- | ------------------- | ----------------- | ---------------- |
| **Speed**        | Moderate            | Fastest           | Fast             |
| **Disk usage**   | High (copies)       | Low (hard links)  | Low (PnP zips)   |
| **Lock file**    | `package-lock.json` | `pnpm-lock.yaml`  | `yarn.lock`      |
| **Strict deps**  | No                  | Yes (default)     | Yes (PnP)        |
| **Workspaces**   | Built-in            | Built-in          | Built-in         |
| **node_modules** | Flat                | Symlinked `.pnpm` | Not needed (PnP) |
| **CLI command**  | `npm`               | `pnpm`            | `yarn`           |
| **Phantom deps** | Allowed             | Blocked           | Blocked (PnP)    |
| **Adoption**     | Universal           | Growing fast      | Moderate         |

> [!tip] Which to Choose?
>
> - **npm** — Default, widest compatibility, simplest
> - **pnpm** — Best for monorepos, fastest, saves disk space
> - **Yarn Berry** — If you want PnP zero-install or are already using Yarn

---

## `engines` Field

Enforce Node.js and package manager versions.

```json
// package.json
{
  "engines": {
    "node": ">=18.0.0",
    "pnpm": ">=9.0.0"
  },
  "packageManager": "pnpm@9.15.0"
}
```

### Enforce with `.npmrc`

```ini
# .npmrc
engine-strict=true
```

### Enforce with `corepack`

```bash
# Corepack ships with Node.js 16.10+
corepack enable

# Automatically uses the packageManager from package.json
# Wrong package manager → error
```

```json
{
  "packageManager": "pnpm@9.15.0+sha256.abc123..."
}
```

---

## Useful npm Scripts Patterns

```json
{
  "scripts": {
    "dev": "next dev --turbo",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "type-check": "tsc --noEmit",
    "test": "vitest",
    "test:ci": "vitest run --coverage",
    "test:e2e": "playwright test",
    "db:migrate": "prisma migrate dev",
    "db:push": "prisma db push",
    "db:studio": "prisma studio",
    "clean": "rm -rf .next node_modules .turbo",
    "prepare": "husky",
    "preinstall": "npx only-allow pnpm"
  }
}
```

> [!warning] Restrict Package Manager
> Use `"preinstall": "npx only-allow pnpm"` to prevent team members from accidentally using npm or yarn when pnpm is the project standard.

---

## Key Takeaways

- Use `npm ci` (not `npm install`) in CI pipelines
- **pnpm** saves disk space via content-addressable storage and is fastest
- pnpm's **strict mode** catches phantom dependency issues early
- Use **workspaces** for monorepo package management
- Set `engines` and `packageManager` to enforce versions across the team
- `corepack` automatically manages package manager versions
- Always commit lockfiles to git for reproducible builds
- Consider pnpm for new projects — it's the most efficient option
