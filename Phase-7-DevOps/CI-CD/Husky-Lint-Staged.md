# Husky + lint-staged

## What Are They?

- **Husky** — Git hooks made easy. Runs scripts on Git events (commit, push, etc.)
- **lint-staged** — Runs linters/formatters **only on staged files** (not the whole project)

Together they enforce code quality **before code is committed**.

---

## Husky Setup (v9+)

### Installation

```bash
# Install
npm install -D husky

# Initialize (creates .husky/ directory)
npx husky init
```

This creates:
```
.husky/
  pre-commit    ← runs before each commit
```

And adds `"prepare": "husky"` to `package.json`.

### Pre-Commit Hook

```bash
# .husky/pre-commit
npx lint-staged
```

### Pre-Push Hook

```bash
# Create pre-push hook
echo "npm run type-check && npm test" > .husky/pre-push
```

### Commit-Msg Hook

```bash
# .husky/commit-msg
npx --no -- commitlint --edit $1
```

> [!tip] How It Works
> Husky v9 uses Git's core.hooksPath feature to set `.husky/` as the hooks directory. No more modifying `.git/hooks/`.

---

## lint-staged Setup

### Installation

```bash
npm install -D lint-staged
```

### Configuration

#### In `package.json`

```json
{
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{css,scss}": [
      "prettier --write"
    ],
    "*.{json,md}": [
      "prettier --write"
    ]
  }
}
```

#### Or in `.lintstagedrc.js`

```js
export default {
  // TypeScript/JavaScript files
  '*.{ts,tsx,js,jsx}': (filenames) => [
    `eslint --fix ${filenames.join(' ')}`,
    `prettier --write ${filenames.join(' ')}`,
  ],

  // CSS files
  '*.{css,scss}': ['prettier --write'],

  // Type check the entire project (not per-file)
  '*.{ts,tsx}': () => 'tsc --noEmit',

  // JSON and Markdown
  '*.{json,md,yml,yaml}': ['prettier --write'],
};
```

> [!warning] Type Checking with lint-staged
> For `tsc`, use a **function** (not an array) so it runs once for the whole project, not per file. TypeScript type checking needs the full project context.

---

## Complete Setup Example

### Step-by-Step

```bash
# 1. Install dependencies
npm install -D husky lint-staged eslint prettier

# 2. Initialize Husky
npx husky init

# 3. Set up pre-commit hook
echo "npx lint-staged" > .husky/pre-commit

# 4. Set up pre-push hook
echo "npm run type-check" > .husky/pre-push
```

### `package.json`

```json
{
  "scripts": {
    "prepare": "husky",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "type-check": "tsc --noEmit"
  },
  "lint-staged": {
    "*.{ts,tsx,js,jsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{css,scss,json,md}": [
      "prettier --write"
    ]
  }
}
```

---

## Advanced Configurations

### Running Tests on Changed Files

```json
{
  "lint-staged": {
    "*.{ts,tsx}": [
      "eslint --fix",
      "prettier --write",
      "vitest related --run"
    ]
  }
}
```

### With Biome (instead of ESLint + Prettier)

```json
{
  "lint-staged": {
    "*.{ts,tsx,js,jsx,json,css}": [
      "biome check --write --no-errors-on-unmatched"
    ]
  }
}
```

### Monorepo Setup

```js
// .lintstagedrc.js
export default {
  '*.{ts,tsx}': (filenames) => {
    // Group files by package
    const commands = [];

    const appFiles = filenames.filter((f) => f.includes('apps/'));
    const pkgFiles = filenames.filter((f) => f.includes('packages/'));

    if (appFiles.length) {
      commands.push(`eslint --fix ${appFiles.join(' ')}`);
    }
    if (pkgFiles.length) {
      commands.push(`eslint --fix ${pkgFiles.join(' ')}`);
    }

    return commands;
  },
};
```

---

## Commit Message Validation

### With commitlint

```bash
npm install -D @commitlint/cli @commitlint/config-conventional
```

```js
// commitlint.config.js
export default {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      ['feat', 'fix', 'docs', 'style', 'refactor', 'perf', 'test', 'chore', 'ci', 'revert'],
    ],
    'subject-max-length': [2, 'always', 72],
    'body-max-line-length': [2, 'always', 100],
  },
};
```

```bash
# .husky/commit-msg
npx --no -- commitlint --edit $1
```

```bash
# Valid commits
git commit -m "feat: add user authentication"
git commit -m "fix(api): handle null response"
git commit -m "docs: update README with setup instructions"

# Invalid — will be rejected
git commit -m "updated stuff"
git commit -m "WIP"
```

> [!tip] Enforce Conventional Commits
> Using commitlint with Husky ensures every commit follows the conventional format, enabling automatic changelog generation and semantic versioning.

---

## Skipping Hooks

```bash
# Skip pre-commit hook (use sparingly!)
git commit --no-verify -m "wip: quick save"
# or
HUSKY=0 git commit -m "wip: quick save"

# Skip in CI (hooks are automatically skipped in most CI)
# Husky checks for CI=true environment variable
```

> [!warning] Don't Skip in Production Workflows
> `--no-verify` should only be used for WIP commits. CI should always run the full checks regardless.

---

## Troubleshooting

### Hook Not Running

```bash
# Verify hooks directory
git config core.hooksPath
# Should output: .husky

# Reinstall hooks
npx husky
```

### Permission Issues (macOS/Linux)

```bash
chmod +x .husky/pre-commit
chmod +x .husky/commit-msg
```

### lint-staged Hanging

```bash
# Debug lint-staged
npx lint-staged --debug

# Check which files would be processed
npx lint-staged --diff
```

---

## Workflow Summary

```
Developer writes code
        │
        ▼
  git add <files>
        │
        ▼
  git commit -m "feat: ..."
        │
        ▼
┌─── .husky/commit-msg ────────────┐
│  commitlint validates message     │
└──────────────────────────────────┘
        │
        ▼
┌─── .husky/pre-commit ───────────┐
│  lint-staged runs on staged files│
│  ├── eslint --fix               │
│  ├── prettier --write           │
│  └── files re-staged            │
└──────────────────────────────────┘
        │
        ▼
  git push
        │
        ▼
┌─── .husky/pre-push ─────────────┐
│  tsc --noEmit                    │
│  npm test                        │
└──────────────────────────────────┘
```

---

## Key Takeaways

- **Husky** v9 is simpler than ever — `npx husky init` sets everything up
- **lint-staged** only processes staged files — fast even in large projects
- Use pre-commit for lint + format, pre-push for tests + type-check
- Add **commitlint** for conventional commit enforcement
- Use function syntax for project-wide commands like `tsc --noEmit`
- `--no-verify` skips hooks but should be used sparingly
- CI should run the same checks as hooks for double safety
