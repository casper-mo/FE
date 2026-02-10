# Linting & Formatting

## Overview

Linting catches **code quality and correctness issues**, while formatting enforces **consistent code style**. They are separate concerns and often use separate tools.

---

## ESLint (Flat Config)

ESLint 9+ uses the **flat config** format (`eslint.config.js`) instead of `.eslintrc`.

### Basic Setup

```bash
npm install -D eslint @eslint/js typescript-eslint
```

### `eslint.config.js`

```js
import eslint from "@eslint/js";
import tseslint from "typescript-eslint";
import react from "eslint-plugin-react";
import reactHooks from "eslint-plugin-react-hooks";
import jsxA11y from "eslint-plugin-jsx-a11y";
import importPlugin from "eslint-plugin-import";

export default tseslint.config(
  // Global ignores
  { ignores: ["dist/", "node_modules/", ".next/"] },

  // Base JS recommended rules
  eslint.configs.recommended,

  // TypeScript recommended
  ...tseslint.configs.recommended,

  // React + Hooks + Accessibility
  {
    files: ["**/*.{ts,tsx}"],
    plugins: {
      react,
      "react-hooks": reactHooks,
      "jsx-a11y": jsxA11y,
      import: importPlugin,
    },
    languageOptions: {
      parserOptions: {
        ecmaFeatures: { jsx: true },
      },
    },
    rules: {
      // React
      "react/react-in-jsx-scope": "off",
      "react/prop-types": "off",
      "react/self-closing-comp": "error",
      "react/jsx-no-target-blank": "error",

      // Hooks
      "react-hooks/rules-of-hooks": "error",
      "react-hooks/exhaustive-deps": "warn",

      // TypeScript
      "@typescript-eslint/no-unused-vars": [
        "error",
        {
          argsIgnorePattern: "^_",
          varsIgnorePattern: "^_",
        },
      ],
      "@typescript-eslint/no-explicit-any": "warn",
      "@typescript-eslint/consistent-type-imports": "error",

      // Imports
      "import/order": [
        "error",
        {
          groups: [
            "builtin",
            "external",
            "internal",
            "parent",
            "sibling",
            "index",
          ],
          "newlines-between": "always",
          alphabetize: { order: "asc" },
        },
      ],
      "import/no-duplicates": "error",
    },
    settings: {
      react: { version: "detect" },
    },
  },

  // Test files — relaxed rules
  {
    files: ["**/*.test.{ts,tsx}", "**/*.spec.{ts,tsx}"],
    rules: {
      "@typescript-eslint/no-explicit-any": "off",
    },
  },
);
```

### Running ESLint

```bash
# Lint files
npx eslint .

# Auto-fix
npx eslint . --fix

# Lint specific files
npx eslint src/components/**/*.tsx
```

> [!tip] Flat Config Benefits
>
> - No more `.eslintrc.json` cascading confusion
> - TypeScript natively supported
> - Glob patterns per config object
> - Easier to compose and understand

---

## Prettier

Prettier is an **opinionated code formatter**. It handles formatting so you don't debate style in code reviews.

### Setup

```bash
npm install -D prettier
```

### `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 80,
  "tabWidth": 2,
  "arrowParens": "always",
  "endOfLine": "lf",
  "bracketSpacing": true,
  "jsxSingleQuote": false
}
```

### `.prettierignore`

```
node_modules
dist
.next
coverage
pnpm-lock.yaml
```

### Prettier Plugins

```bash
npm install -D prettier-plugin-tailwindcss @trivago/prettier-plugin-sort-imports
```

```json
{
  "plugins": [
    "@trivago/prettier-plugin-sort-imports",
    "prettier-plugin-tailwindcss"
  ],
  "importOrder": ["^@core/(.*)$", "^@server/(.*)$", "^@ui/(.*)$", "^[./]"],
  "importOrderSeparation": true,
  "tailwindFunctions": ["clsx", "cn", "cva"]
}
```

### Running Prettier

```bash
# Check formatting
npx prettier --check .

# Format files
npx prettier --write .

# Format specific files
npx prettier --write "src/**/*.{ts,tsx}"
```

---

## ESLint + Prettier Integration

Prevent ESLint and Prettier from conflicting.

```bash
npm install -D eslint-config-prettier
```

```js
// eslint.config.js
import prettier from "eslint-config-prettier";

export default [
  // ... your configs
  prettier, // Must be LAST — disables ESLint rules that conflict with Prettier
];
```

> [!warning] Separation of Concerns
>
> - **ESLint** = code quality (unused vars, hook rules, a11y)
> - **Prettier** = code formatting (semicolons, indentation, quotes)
> - Don't use ESLint for formatting — let Prettier handle it

---

## Biome

Biome is an **all-in-one** linter, formatter, and import sorter. It's written in Rust and is extremely fast.

### Setup

```bash
npm install -D --save-exact @biomejs/biome
npx @biomejs/biome init
```

### `biome.json`

```json
{
  "$schema": "https://biomejs.dev/schemas/1.9.0/schema.json",
  "organizeImports": {
    "enabled": true
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 80
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "complexity": {
        "noExtraBooleanCast": "error",
        "noMultipleSpacesInRegularExpressionLiterals": "error"
      },
      "correctness": {
        "useExhaustiveDependencies": "warn",
        "useHookAtTopLevel": "error"
      },
      "suspicious": {
        "noExplicitAny": "warn"
      },
      "style": {
        "noNonNullAssertion": "warn",
        "useConst": "error"
      }
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "trailingCommas": "all",
      "semicolons": "always"
    }
  },
  "files": {
    "ignore": ["node_modules", "dist", ".next"]
  }
}
```

### Running Biome

```bash
# Lint
npx @biomejs/biome lint .

# Format
npx @biomejs/biome format --write .

# Check everything (lint + format)
npx @biomejs/biome check --write .
```

> [!tip] Why Biome?
>
> - **35x faster** than Prettier + ESLint combined
> - Single tool replaces ESLint + Prettier
> - No plugin conflicts to manage
> - Growing rule set (200+ rules)

---

## Comparison

| Feature        | ESLint + Prettier | Biome                |
| -------------- | ----------------- | -------------------- |
| Speed          | Moderate          | 35x faster           |
| Config files   | 2+ files          | 1 file               |
| Formatting     | Prettier          | Built-in             |
| Linting        | 1000+ rules       | 200+ rules (growing) |
| Plugins        | Massive ecosystem | Limited              |
| React support  | Excellent         | Good                 |
| TypeScript     | Via parser        | Native               |
| Import sorting | Plugin needed     | Built-in             |

---

## Scripts Setup

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "type-check": "tsc --noEmit",
    "check": "biome check --write ."
  }
}
```

---

## Key Takeaways

- Use ESLint **flat config** (`eslint.config.js`) for new projects
- Prettier handles formatting — **don't use ESLint for style rules**
- Use `eslint-config-prettier` to prevent conflicts
- Biome is a fast all-in-one alternative to ESLint + Prettier
- Automate with `lint-staged` + Husky for pre-commit enforcement
- ESLint still has the largest plugin ecosystem (a11y, React hooks, imports)
