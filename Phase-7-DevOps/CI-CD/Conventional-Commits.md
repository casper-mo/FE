# Conventional Commits & Semantic Versioning

## What Are Conventional Commits?

Conventional Commits is a **specification** for writing standardized commit messages. It provides a structured format that enables automated tooling like changelog generation and semantic versioning.

---

## Commit Format

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Examples

```bash
feat: add user registration endpoint
fix(auth): handle expired token refresh
docs: update API documentation
refactor(ui): extract Button into separate component
perf: optimize image lazy loading
test(api): add unit tests for payment service

# With body
feat(cart): add quantity selector

Allow users to select quantity before adding items to cart.
Supports quantities from 1 to 99.

# With breaking change
feat(api)!: change response format to JSON:API

BREAKING CHANGE: All API responses now follow JSON:API spec.
Previous response format is no longer supported.
```

---

## Commit Types

| Type       | Description                             | Version Bump |
| ---------- | --------------------------------------- | ------------ |
| `feat`     | New feature                             | Minor        |
| `fix`      | Bug fix                                 | Patch        |
| `docs`     | Documentation only                      | None         |
| `style`    | Formatting, semicolons (not CSS)        | None         |
| `refactor` | Code change that neither fixes nor adds | None         |
| `perf`     | Performance improvement                 | Patch        |
| `test`     | Adding or fixing tests                  | None         |
| `chore`    | Maintenance tasks, deps update          | None         |
| `ci`       | CI/CD configuration changes             | None         |
| `build`    | Build system or external dependencies   | None         |
| `revert`   | Reverts a previous commit               | Patch        |

> [!tip] Which Type to Use?
>
> - Adding something users see → `feat`
> - Fixing something broken → `fix`
> - Restructuring code (same behavior) → `refactor`
> - Making code faster → `perf`
> - Updating build/deploy → `ci` or `build`

---

## Breaking Changes

Breaking changes trigger a **major** version bump.

```bash
# Method 1: ! after type
feat(api)!: remove deprecated /v1 endpoints

# Method 2: BREAKING CHANGE footer
feat(auth): switch to OAuth 2.0

BREAKING CHANGE: Session-based auth is removed.
All clients must use OAuth 2.0 tokens.

# Method 3: Both
feat(api)!: migrate to GraphQL

BREAKING CHANGE: REST endpoints at /api/v2 are removed.
Use /graphql endpoint instead.
```

---

## Semantic Versioning (SemVer)

```
MAJOR.MINOR.PATCH
  │      │     │
  │      │     └── Bug fixes, patches (fix)
  │      └──────── New features, backward compatible (feat)
  └─────────────── Breaking changes (BREAKING CHANGE)
```

### Examples

```
1.0.0 → 1.0.1  (fix: correct calculation error)
1.0.1 → 1.1.0  (feat: add export to CSV)
1.1.0 → 2.0.0  (feat!: new API format — BREAKING CHANGE)
```

### How Commits Map to Versions

```
Commit History:
  fix(ui): button alignment       → patch
  feat: dark mode support         → minor
  docs: update readme             → (no bump)
  feat(api)!: new auth system     → MAJOR

Result: Current 1.2.3 → Next 2.0.0 (major takes priority)
```

> [!warning] Pre-1.0.0
> Before `1.0.0`, the API is considered unstable. Minor versions may contain breaking changes. Follow `0.x.y` conventions for early development.

---

## Commitlint: Enforcing the Convention

### Setup

```bash
npm install -D @commitlint/cli @commitlint/config-conventional
```

### Configuration

```js
// commitlint.config.js
export default {
  extends: ["@commitlint/config-conventional"],
  rules: {
    // Type must be one of these
    "type-enum": [
      2, // Error level: 0=disable, 1=warn, 2=error
      "always",
      [
        "feat",
        "fix",
        "docs",
        "style",
        "refactor",
        "perf",
        "test",
        "chore",
        "ci",
        "build",
        "revert",
      ],
    ],
    // Scope is optional but lowercase
    "scope-case": [2, "always", "lower-case"],
    // Subject requirements
    "subject-case": [2, "never", ["start-case", "pascal-case", "upper-case"]],
    "subject-max-length": [2, "always", 72],
    "subject-empty": [2, "never"],
    // Body
    "body-max-line-length": [2, "always", 100],
    // Header
    "header-max-length": [2, "always", 100],
  },
};
```

### Integration with Husky

```bash
# .husky/commit-msg
npx --no -- commitlint --edit $1
```

```bash
# Test it
echo "bad message" | npx commitlint
# ✖ subject may not be empty
# ✖ type may not be empty

echo "feat: add login page" | npx commitlint
# ✔ (passes)
```

---

## Auto-Changelog Generation

### Using `conventional-changelog`

```bash
npm install -D conventional-changelog-cli
```

```json
{
  "scripts": {
    "changelog": "conventional-changelog -p angular -i CHANGELOG.md -s"
  }
}
```

### Using `release-please` (Google)

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          release-type: node
          package-name: my-package
```

Release Please:

1. Analyzes commits since last release
2. Creates a release PR with version bump + changelog
3. When merged, creates GitHub release + git tag

### Generated CHANGELOG Example

```markdown
# Changelog

## [2.1.0](https://github.com/org/repo/compare/v2.0.0...v2.1.0) (2026-02-09)

### Features

- **auth:** add OAuth2 support ([#123](https://github.com/org/repo/issues/123))
- **ui:** dark mode toggle ([#125](https://github.com/org/repo/issues/125))

### Bug Fixes

- **api:** handle null user response ([#124](https://github.com/org/repo/issues/124))
- **form:** prevent double submission ([#126](https://github.com/org/repo/issues/126))
```

> [!tip] Automated Releases
> Combine conventional commits + release-please + GitHub Actions for fully automated versioning, changelog, and npm publishing.

---

## Interactive Commit Tools

### Commitizen

```bash
npm install -D commitizen cz-conventional-changelog
```

```json
{
  "config": {
    "commitizen": {
      "path": "cz-conventional-changelog"
    }
  },
  "scripts": {
    "commit": "cz"
  }
}
```

```bash
npm run commit
# ? Select the type of change: feat
# ? Scope: auth
# ? Short description: add password reset
# ? Longer description: ...
# ? Breaking changes? No
# → feat(auth): add password reset
```

---

## Key Takeaways

- Use `type(scope): description` format for all commits
- `feat` → minor version, `fix` → patch, `BREAKING CHANGE` → major
- **commitlint** enforces the convention via Husky hooks
- **release-please** automates version bumps + changelog from commits
- Keep subjects under 72 characters, use the body for details
- Breaking changes can use `!` after type or `BREAKING CHANGE:` footer
- Consistent commits enable fully automated release pipelines
