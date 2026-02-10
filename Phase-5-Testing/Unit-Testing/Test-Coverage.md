# Test Coverage: Meaningful Metrics

## Overview

Test coverage measures how much of your code is exercised by your test suite. It's a useful metric for finding untested areas — but dangerously misleading when treated as a quality goal.

> [!warning] 100% coverage ≠ bug-free code
> Coverage tells you what code **was executed**, not whether the results were **correct**. A test that runs a function but makes no assertions achieves coverage with zero confidence.

---

## 1. Coverage Metrics Explained

| Metric         | What it measures                        | Example                                             |
| -------------- | --------------------------------------- | --------------------------------------------------- |
| **Statements** | % of statements executed                | `const x = 1; return x;` — 2 statements             |
| **Branches**   | % of if/else/switch/ternary paths taken | `if (a) { ... } else { ... }` — 2 branches          |
| **Functions**  | % of functions called at least once     | 4 functions, 3 called = 75%                         |
| **Lines**      | % of executable lines run               | Similar to statements, excludes comments/whitespace |

### Example

```ts
// calculator.ts
export function calculate(op: string, a: number, b: number): number {
  if (op === "add") {
    // Branch 1
    return a + b; // Statement 1
  } else if (op === "sub") {
    // Branch 2
    return a - b; // Statement 2
  } else if (op === "mul") {
    // Branch 3
    return a * b; // Statement 3
  } else if (op === "div") {
    // Branch 4
    if (b === 0) {
      // Branch 5
      throw new Error("Division by zero");
    }
    return a / b; // Statement 4
  }
  throw new Error("Unknown operation"); // Branch 6
}
```

```ts
// calculator.test.ts — only covers 2 branches
describe("calculate", () => {
  it("adds", () => expect(calculate("add", 2, 3)).toBe(5));
  it("subs", () => expect(calculate("sub", 5, 3)).toBe(2));
  // Missing: mul, div, div by zero, unknown op
});
```

Coverage report: **Statements: 50% | Branches: 33% | Functions: 100% | Lines: 50%**

---

## 2. Running Coverage

### Vitest

```bash
# Run with coverage
npx vitest --coverage

# With specific reporter
npx vitest --coverage --reporter=verbose
```

```ts
// vite.config.ts / vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    coverage: {
      provider: "v8", // or 'istanbul'
      reporter: ["text", "json", "html", "lcov"],
      reportsDirectory: "./coverage",
      include: ["src/**/*.{ts,tsx}"],
      exclude: [
        "src/**/*.test.{ts,tsx}",
        "src/**/*.d.ts",
        "src/**/index.ts",
        "src/test/**",
        "src/mocks/**",
        "src/**/*.stories.tsx",
      ],
    },
  },
});
```

### Jest

```bash
npx jest --coverage
```

```js
// jest.config.js
module.exports = {
  collectCoverage: true,
  coverageDirectory: "coverage",
  coverageReporters: ["text", "lcov", "json-summary"],
  collectCoverageFrom: [
    "src/**/*.{ts,tsx}",
    "!src/**/*.test.{ts,tsx}",
    "!src/**/*.d.ts",
    "!src/**/index.ts",
  ],
};
```

---

## 3. Coverage Providers

| Provider     | Speed  | Accuracy  | Notes                                          |
| ------------ | ------ | --------- | ---------------------------------------------- |
| **v8**       | Fast   | Good      | Uses V8's built-in coverage. Default in Vitest |
| **istanbul** | Slower | Excellent | Instruments code via Babel transform           |
| **c8**       | Fast   | Good      | Standalone V8 coverage reporter (CLI tool)     |

```bash
# Install istanbul provider for Vitest
npm install -D @vitest/coverage-istanbul

# Or use v8 (built-in, no extra install)
```

---

## 4. Reading Coverage Reports

### Terminal Output

```
--------------------|---------|----------|---------|---------|
File                | % Stmts | % Branch | % Funcs | % Lines |
--------------------|---------|----------|---------|---------|
All files           |   85.71 |    66.67 |     100 |   85.71 |
 calculator.ts      |   85.71 |    66.67 |     100 |   85.71 |
--------------------|---------|----------|---------|---------|
```

### HTML Report

```bash
# Open the HTML report
open coverage/index.html   # macOS
start coverage/index.html  # Windows
```

> [!tip] HTML report is the most useful
> It shows line-by-line highlighting — green for covered, red for uncovered, yellow for partially covered branches.

---

## 5. What 100% Coverage Does NOT Mean

```ts
// This test achieves 100% statement coverage but tests NOTHING useful
function calculateDiscount(price: number, isPremium: boolean): number {
  if (isPremium) {
    return price * 0.8;
  }
  return price * 0.95;
}

// ❌ Bad: Coverage without meaningful assertions
it("executes all branches", () => {
  calculateDiscount(100, true); // covered
  calculateDiscount(100, false); // covered
  // No expect() — we don't know if results are correct!
});

// ✅ Good: Coverage WITH meaningful assertions
it("gives 20% discount for premium users", () => {
  expect(calculateDiscount(100, true)).toBe(80);
});

it("gives 5% discount for regular users", () => {
  expect(calculateDiscount(100, false)).toBe(95);
});
```

> [!warning] Coverage pitfalls
>
> - **Covered ≠ Tested** — Code can execute without being validated.
> - **Edge cases** — Coverage doesn't prove you tested boundary conditions.
> - **Integration gaps** — Individual functions may pass but fail together.
> - **Mocked-out code** — Heavily mocked tests inflate coverage artificially.

---

## 6. Meaningful Coverage Strategy

### Focus on Critical Paths

```ts
// ✅ Prioritize testing these:
// 1. Business logic (pricing, permissions, validation)
// 2. Error handling (what happens when things fail)
// 3. Edge cases (empty arrays, null, boundaries)
// 4. User-facing behavior (forms, navigation)

// ❌ Don't waste effort testing:
// 1. Third-party library wrappers
// 2. Simple pass-through components
// 3. Type definitions / interfaces
// 4. Configuration files
```

### Coverage Tiers

```ts
// Reasonable coverage targets by area:
const coverageTargets = {
  "Business logic (utils, services)": "90%+",
  "Custom hooks": "85%+",
  "Components with logic": "80%+",
  "API route handlers": "80%+",
  "Pure UI components": "60-70%",
  "Configuration / setup": "Not worth testing",
};
```

---

## 7. Setting Coverage Thresholds

### Vitest

```ts
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: "v8",
      thresholds: {
        // Global thresholds
        statements: 80,
        branches: 75,
        functions: 80,
        lines: 80,

        // Per-file thresholds (fail if ANY file is below)
        perFile: true,

        // Or per-directory
        "src/utils/**": {
          statements: 90,
          branches: 85,
        },
        "src/components/**": {
          statements: 70,
          branches: 65,
        },
      },
    },
  },
});
```

### Jest

```js
// jest.config.js
module.exports = {
  coverageThreshold: {
    global: {
      statements: 80,
      branches: 75,
      functions: 80,
      lines: 80,
    },
    "./src/utils/": {
      statements: 90,
      branches: 85,
    },
  },
};
```

---

## 8. CI Integration

```yaml
# .github/workflows/test.yml
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"

      - run: npm ci
      - run: npx vitest --coverage --reporter=json

      # Upload coverage to Codecov
      - uses: codecov/codecov-action@v4
        with:
          file: ./coverage/coverage-final.json
          fail_ci_if_error: true

      # Or upload to Coveralls
      # - uses: coverallsapp/github-action@v2
```

---

## 9. Coverage as a Ratchet

> [!tip] Use coverage as a ratchet, not a target
> Set the threshold to your current coverage, then only allow it to go **up**. This prevents regressions without forcing artificial 100% goals.

```bash
# Get current coverage
npx vitest --coverage --reporter=json-summary

# Set that as your threshold (round down slightly)
# If current is 82%, set threshold to 80%
```

```ts
// package.json script
{
  "scripts": {
    "test": "vitest",
    "test:coverage": "vitest --coverage",
    "test:ci": "vitest --coverage --reporter=json --reporter=verbose"
  }
}
```

---

## Key Takeaways

> [!tip] Summary
>
> - **Statements, branches, functions, lines** — the four coverage dimensions.
> - **v8** provider is fastest (default in Vitest); **istanbul** is most precise.
> - **100% coverage proves nothing** if assertions are weak or absent.
> - Focus coverage on **business logic, error handling, edge cases**.
> - Set **realistic thresholds** (80% global, 90% for critical utils).
> - Use coverage as a **ratchet** — never decrease, gradually increase.
> - **HTML reports** are the best way to visually identify uncovered code.
> - Don't chase coverage numbers — chase **confidence in your code**.
