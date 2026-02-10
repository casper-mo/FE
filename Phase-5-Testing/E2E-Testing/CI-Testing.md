# CI Pipeline Integration for Tests

## Overview

Running tests in CI (Continuous Integration) ensures every commit and pull request is verified automatically. A well-configured CI pipeline catches regressions early, enforces quality standards, and prevents broken code from reaching production.

> [!tip] The CI testing mantra
> If tests don't run in CI, they don't exist. Developers skip local tests; CI never does.

---

## 1. Running Tests in GitHub Actions

### Basic Test Workflow

```yaml
# .github/workflows/test.yml
name: Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  unit-tests:
    name: Unit & Integration Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run type check
        run: npm run type-check

      - name: Run unit tests
        run: npx vitest run --coverage --reporter=json --reporter=verbose
        env:
          CI: true

      - name: Upload coverage report
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
```

---

## 2. Caching Dependencies & Test Results

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Cache node_modules based on lock file
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm" # Built-in npm caching

      # Alternative: manual caching for more control
      - name: Cache node_modules
        uses: actions/cache@v4
        id: npm-cache
        with:
          path: node_modules
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Install dependencies
        if: steps.npm-cache.outputs.cache-hit != 'true'
        run: npm ci

      # Cache Playwright browsers
      - name: Get Playwright version
        id: playwright-version
        run: echo "version=$(npx playwright --version)" >> $GITHUB_OUTPUT

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: playwright-${{ steps.playwright-version.outputs.version }}

      # Cache Vitest results (for faster subsequent runs)
      - name: Cache Vitest
        uses: actions/cache@v4
        with:
          path: node_modules/.vitest
          key: vitest-${{ hashFiles('src/**', 'tests/**') }}
```

---

## 3. Playwright in CI

> [!warning] Playwright requires browser binaries
> In CI, you need to install browser binaries. This can be slow without caching.

```yaml
# .github/workflows/e2e.yml
name: E2E Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  e2e:
    name: Playwright E2E
    runs-on: ubuntu-latest
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"

      - run: npm ci

      # Install Playwright browsers with dependencies
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Build the app (for production-like testing)
      - name: Build application
        run: npm run build

      # Run E2E tests
      - name: Run Playwright tests
        run: npx playwright test
        env:
          CI: true
          BASE_URL: http://localhost:3000

      # Upload test results on failure
      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: |
            playwright-report/
            test-results/
          retention-days: 7
```

### Using Playwright's Docker Container

```yaml
e2e:
  runs-on: ubuntu-latest
  container:
    image: mcr.microsoft.com/playwright:v1.48.0-jammy
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: 20
    - run: npm ci
    - run: npx playwright test
      env:
        HOME: /root # Required for Playwright in Docker
```

---

## 4. Parallelizing Tests

### Vitest Parallelization

```yaml
unit-tests:
  strategy:
    matrix:
      shard: [1, 2, 3, 4]
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: 20
        cache: "npm"
    - run: npm ci
    - name: Run tests (shard ${{ matrix.shard }}/4)
      run: npx vitest run --shard=${{ matrix.shard }}/4
```

### Playwright Parallelization

```yaml
e2e:
  strategy:
    fail-fast: false
    matrix:
      shard: [1/4, 2/4, 3/4, 4/4]
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: 20
        cache: "npm"
    - run: npm ci
    - run: npx playwright install --with-deps chromium
    - name: Run tests (shard ${{ matrix.shard }})
      run: npx playwright test --shard=${{ matrix.shard }}

# Merge reports from all shards
merge-reports:
  needs: e2e
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - run: npm ci
    - name: Download all shard results
      uses: actions/download-artifact@v4
      with:
        path: all-blob-reports
        pattern: blob-report-*
        merge-multiple: true
    - name: Merge reports
      run: npx playwright merge-reports --reporter html ./all-blob-reports
```

---

## 5. Test Reporting

### JUnit XML (for GitHub / CI systems)

```ts
// vitest.config.ts
export default defineConfig({
  test: {
    reporters: ["verbose", "junit"],
    outputFile: {
      junit: "./test-results/junit.xml",
    },
  },
});
```

```ts
// playwright.config.ts
export default defineConfig({
  reporter: [
    ["html"],
    ["junit", { outputFile: "test-results/e2e-results.xml" }],
    ["github"], // GitHub annotations (inline errors in PR)
  ],
});
```

### GitHub Annotations (inline PR comments)

```yaml
# Publish test results as GitHub annotations
- name: Publish Test Results
  uses: EnricoMi/publish-unit-test-result-action@v2
  if: always()
  with:
    files: |
      test-results/**/*.xml

# Or use the built-in GitHub reporter (Playwright)
# reporter: [["github"]] in playwright.config.ts
```

### Coverage Reports

```yaml
# Upload to Codecov
- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v4
  with:
    file: ./coverage/lcov.info
    fail_ci_if_error: true
    token: ${{ secrets.CODECOV_TOKEN }}
```

> [!tip] GitHub annotations
> The `github` reporter in Playwright creates inline annotations on your PR, showing exactly which lines failed. This makes reviewing test failures much faster.

---

## 6. Branch Protection Rules

Configure these in **GitHub → Settings → Branches → Branch protection rules**:

```yaml
# Required status checks before merging
Required checks:
  ✅ Unit & Integration Tests
  ✅ E2E Tests (Chromium)
  ✅ Type Check
  ✅ Lint

# Additional protections
☑ Require pull request reviews before merging
☑ Require status checks to pass before merging
☑ Require branches to be up to date before merging
☑ Require conversation resolution before merging
```

---

## 7. Complete CI Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Cancel in-progress runs for the same branch
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  NODE_VERSION: 20

jobs:
  # ──────── Lint & Type Check ────────
  quality:
    name: Code Quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check

  # ──────── Unit Tests ────────
  unit:
    name: Unit Tests
    runs-on: ubuntu-latest
    needs: quality
    strategy:
      matrix:
        shard: [1, 2]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"
      - run: npm ci
      - name: Run tests
        run: npx vitest run --coverage --shard=${{ matrix.shard }}/2 --reporter=verbose --reporter=junit --outputFile=test-results/junit.xml
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage-${{ matrix.shard }}
          path: coverage/

  # ──────── E2E Tests ────────
  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    needs: quality
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"
      - run: npm ci
      - name: Install Playwright
        run: npx playwright install --with-deps chromium
      - name: Build app
        run: npm run build
      - name: Run E2E tests
        run: npx playwright test --project=chromium
      - name: Upload report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 7

  # ──────── Coverage Report ────────
  coverage:
    name: Coverage Report
    runs-on: ubuntu-latest
    needs: unit
    steps:
      - uses: actions/checkout@v4
      - name: Download coverage artifacts
        uses: actions/download-artifact@v4
        with:
          pattern: coverage-*
          merge-multiple: true
          path: coverage/
      - name: Upload to Codecov
        uses: codecov/codecov-action@v4
        with:
          directory: coverage/
          token: ${{ secrets.CODECOV_TOKEN }}
```

> [!note] `concurrency` cancels stale runs
> When you push multiple commits, `cancel-in-progress: true` cancels the previous run. This saves CI minutes and reduces queue times.

---

## 8. Performance Tips

| Tip                                 | Impact                               |
| ----------------------------------- | ------------------------------------ |
| **Cache `node_modules`**            | Saves 30-60s per run                 |
| **Cache Playwright browsers**       | Saves 60-120s per run                |
| **Use `npm ci` not `npm install`**  | Faster, deterministic                |
| **Shard tests across machines**     | Linear speedup                       |
| **Only install needed browsers**    | `--with-deps chromium` vs all        |
| **Use Docker image for Playwright** | No browser install step needed       |
| **`cancel-in-progress`**            | Don't waste minutes on stale commits |
| **Run lint/check first**            | Fail fast before expensive tests     |
| **`needs: quality`**                | Don't run tests if lint fails        |

---

## Key Takeaways

> [!tip] CI Best Practices
>
> 1. **Run lint/typecheck first** — fail fast before expensive tests
> 2. **Cache everything** — node_modules, browsers, test results
> 3. **Shard long test suites** — run in parallel across machines
> 4. **Use GitHub annotations** — inline test failures in PRs
> 5. **Set branch protection** — require all checks to pass before merge
> 6. **Use `concurrency`** — cancel stale runs to save CI minutes
> 7. **Upload artifacts** — test reports, coverage, screenshots for debugging
> 8. **Separate unit and E2E jobs** — different requirements, different caching
> 9. **Use Playwright Docker** — consistent browsers, no install overhead
> 10. **Enforce coverage thresholds** — prevent coverage regression
