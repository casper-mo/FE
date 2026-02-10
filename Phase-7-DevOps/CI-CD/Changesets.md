# Changesets

## What is Changesets?

Changesets is a **versioning and changelog management tool** designed for monorepos and multi-package repositories. It helps you declare which packages changed and how, then automates version bumps and publishing.

---

## Why Changesets?

- **Explicit intent** — Developers declare what changed and the semver impact
- **Monorepo native** — Handles inter-package dependencies automatically
- **CI-friendly** — GitHub bot automates versioning PRs
- **Decoupled** — Changelog is written at PR time, not release time

```
Developer makes changes
        │
        ▼
  npx changeset      ← Declare what changed
        │
        ▼
  PR merged to main
        │
        ▼
  npx changeset version  ← Bump versions + update changelogs
        │
        ▼
  npx changeset publish  ← Publish to npm
```

---

## Setup

```bash
# Install
npm install -D @changesets/cli

# Initialize
npx changeset init
```

This creates the `.changeset/` directory:

```
.changeset/
  config.json    ← Changeset configuration
  README.md      ← Info about changesets
```

### Configuration

```json
// .changeset/config.json
{
  "$schema": "https://unpkg.com/@changesets/config@3.0.0/schema.json",
  "changelog": "@changesets/cli/changelog",
  "commit": false,
  "fixed": [],
  "linked": [],
  "access": "public",
  "baseBranch": "main",
  "updateInternalDependencies": "patch",
  "ignore": ["@myorg/docs", "@myorg/playground"]
}
```

| Option                        | Description                                    |
| ----------------------------- | ---------------------------------------------- |
| `access`                      | `"public"` or `"restricted"` for npm            |
| `baseBranch`                  | Main branch name                               |
| `fixed`                       | Packages that always version together           |
| `linked`                      | Packages that share version ranges              |
| `updateInternalDependencies`  | Auto-bump dependent packages                   |
| `ignore`                      | Packages excluded from versioning              |

---

## Adding a Changeset

When you make a change, create a changeset describing it:

```bash
npx changeset
```

Interactive prompts:

```
🦋  Which packages would you like to include?
   ◉ @myorg/ui
   ◯ @myorg/utils
   ◯ @myorg/config

🦋  Which packages should have a major bump?
   ◯ @myorg/ui

🦋  Which packages should have a minor bump?
   ◉ @myorg/ui

🦋  Summary: Add dark mode support to Button component
```

This creates a markdown file in `.changeset/`:

```markdown
<!-- .changeset/happy-cats-dance.md -->
---
"@myorg/ui": minor
---

Add dark mode support to Button component
```

> [!tip] One Changeset Per PR
> Create one changeset per PR that describes all package changes. Multiple changesets can exist for complex PRs affecting different packages.

### Adding Changeset Manually

```markdown
<!-- .changeset/my-change.md -->
---
"@myorg/ui": minor
"@myorg/utils": patch
---

Added new `useTheme` hook to utils package.
Updated Button component to support dark mode via theme context.
```

---

## Versioning

When ready to release, version all pending changesets:

```bash
npx changeset version
```

This command:
1. Reads all changeset files in `.changeset/`
2. Determines the appropriate version bumps
3. Updates `package.json` versions
4. Updates `CHANGELOG.md` for each package
5. Deletes the consumed changeset files

```
Before:
  @myorg/ui: 1.2.3
  @myorg/utils: 2.0.1

Changesets:
  @myorg/ui: minor
  @myorg/utils: patch

After:
  @myorg/ui: 1.3.0
  @myorg/utils: 2.0.2
```

### Generated CHANGELOG

```markdown
# @myorg/ui

## 1.3.0

### Minor Changes

- Add dark mode support to Button component

## 1.2.3

### Patch Changes

- Fix focus ring on Button in Safari
```

---

## Publishing

```bash
npx changeset publish
```

This runs `npm publish` for every package with a new version.

```bash
# Pre-release publishing
npx changeset pre enter beta
npx changeset version   # Creates 1.3.0-beta.0
npx changeset publish
npx changeset pre exit   # Return to normal releases
```

---

## CI Automation with GitHub Bot

### Using Changesets Bot

Install the [Changesets bot](https://github.com/apps/changeset-bot) on your repo. It comments on PRs that are missing changesets.

### GitHub Actions Workflow

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]

concurrency: ${{ github.workflow }}-${{ github.ref }}

jobs:
  release:
    name: Release
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 9
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
          registry-url: 'https://registry.npmjs.org'

      - run: pnpm install --frozen-lockfile
      - run: pnpm build

      - name: Create Release PR or Publish
        id: changesets
        uses: changesets/action@v1
        with:
          publish: pnpm changeset publish
          version: pnpm changeset version
          title: 'chore: version packages'
          commit: 'chore: version packages'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

> [!tip] How the Bot Works
> 1. When changesets exist → Creates a "Version Packages" PR
> 2. PR shows all version bumps and changelog entries
> 3. When merged → Publishes packages to npm
> 4. Creates GitHub releases for each package

---

## Monorepo Package Publishing

### Linked Packages

Packages that should always have the same version:

```json
{
  "linked": [["@myorg/react", "@myorg/react-dom"]]
}
```

### Fixed Packages

Packages that version together (like Babel):

```json
{
  "fixed": [["@myorg/core", "@myorg/cli", "@myorg/utils"]]
}
```

### Internal Dependencies

When `@myorg/ui` depends on `@myorg/utils`:

```json
{
  "updateInternalDependencies": "patch"
}
```

If `@myorg/utils` gets a patch bump, `@myorg/ui` automatically gets bumped too.

---

## Snapshot Releases

For testing unreleased changes:

```bash
# Create a snapshot version
npx changeset version --snapshot preview

# Publishes as: 0.0.0-preview-20260209120000
npx changeset publish --tag preview
```

```bash
# Install snapshot version
npm install @myorg/ui@preview
```

---

## Workflow Summary

```
1. Developer creates PR
        │
        ▼
2. Run `npx changeset` → creates .changeset/xxx.md
        │
        ▼
3. Changeset bot checks PR has changeset
        │
        ▼
4. PR merged to main
        │
        ▼
5. CI runs → changesets/action creates "Version Packages" PR
        │
        ▼
6. Review version PR → merge
        │
        ▼
7. CI publishes to npm + creates GitHub releases
```

> [!warning] Don't Forget the Changeset
> If a PR modifies package behavior but has no changeset, the change won't be included in the next release. The changeset bot helps catch this.

---

## Key Takeaways

- Changesets give developers **explicit control** over version bumps
- Run `npx changeset` in each PR to declare changes
- `npx changeset version` bumps versions + generates changelogs
- `npx changeset publish` publishes to npm
- GitHub Actions + changesets bot automates the entire release flow
- `linked` and `fixed` options handle monorepo version coordination
- Snapshot releases enable testing pre-release versions
