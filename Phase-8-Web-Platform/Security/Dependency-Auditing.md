# Dependency Auditing: npm audit, Snyk

## Overview

Your app's dependencies are part of your **attack surface**. A vulnerability in any dependency (direct or transitive) can be exploited. Regular auditing is essential.

> [!warning]
> The average JavaScript project has **hundreds of transitive dependencies**. Supply chain attacks (compromising a package) are an increasingly common attack vector.

---

## `npm audit` / `pnpm audit`

### Running an Audit

```bash
# npm
npm audit

# pnpm
pnpm audit

# yarn
yarn audit

# Output severity levels: info, low, moderate, high, critical
```

### Understanding the Output

```
┌───────────────┬──────────────────────────────────────────┐
│ High          │ Prototype Pollution in lodash             │
├───────────────┼──────────────────────────────────────────┤
│ Package       │ lodash                                    │
│ Patched in    │ >=4.17.21                                 │
│ Dependency of │ my-app > some-lib > lodash                │
│ Path          │ my-app > some-lib > lodash                │
│ More info     │ https://github.com/advisories/GHSA-xxx    │
└───────────────┴──────────────────────────────────────────┘
```

| Severity   | Meaning                            | Action          |
| ---------- | ---------------------------------- | --------------- |
| `critical` | Actively exploited, immediate risk | Fix NOW         |
| `high`     | Exploitable vulnerability          | Fix this week   |
| `moderate` | Exploitable in certain conditions  | Fix this sprint |
| `low`      | Minor risk                         | Fix when able   |

### Auto-Fix

```bash
# Auto-fix vulnerabilities (semver-compatible updates only)
npm audit fix

# Force fix (may include breaking changes)
npm audit fix --force

# Dry run — see what would change
npm audit fix --dry-run

# Only fix production dependencies
npm audit --omit=dev
```

> [!tip]
> `npm audit fix` only updates to semver-compatible versions. If the fix requires a major version bump, you'll need to update manually.

### Manual Resolution

```bash
# See which packages need the vulnerable dependency
npm ls lodash

# Update a specific package
npm install lodash@latest

# Update a nested dependency via overrides (npm)
```

```json
// package.json — force a specific version of a transitive dependency
{
  "overrides": {
    "lodash": ">=4.17.21"
  }
}
```

```json
// pnpm — use pnpm.overrides
{
  "pnpm": {
    "overrides": {
      "lodash": ">=4.17.21"
    }
  }
}
```

---

## Snyk: CI Integration and Monitoring

[Snyk](https://snyk.io) provides continuous vulnerability monitoring and automated fixes.

### CLI Usage

```bash
# Install
npm install -g snyk

# Authenticate
snyk auth

# Test for vulnerabilities
snyk test

# Monitor ongoing (adds to Snyk dashboard)
snyk monitor

# Test a specific file
snyk test --file=package-lock.json
```

### CI/CD Integration

```yaml
# .github/workflows/security.yml
name: Security Audit
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: "0 0 * * 1" # Weekly Monday check

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install dependencies
        run: npm ci

      - name: Run npm audit
        run: npm audit --audit-level=high
        # Fails if high or critical vulnerabilities found

      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
```

```yaml
# Block PRs with vulnerabilities
- name: Snyk test
  run: snyk test --severity-threshold=high
  # Exit code 1 if vulnerabilities found → PR blocked
```

---

## Dependabot (GitHub)

Dependabot automatically creates PRs to update vulnerable dependencies.

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
    open-pull-requests-limit: 10
    reviewers:
      - "team-security"
    labels:
      - "dependencies"
      - "security"
    # Group minor and patch updates
    groups:
      production-deps:
        patterns:
          - "*"
        update-types:
          - "minor"
          - "patch"
    # Ignore specific packages
    ignore:
      - dependency-name: "typescript"
        update-types: ["version-update:semver-major"]
```

---

## Renovate (Alternative to Dependabot)

```json
// renovate.json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:recommended",
    ":automergeMinor",
    ":automergePatch",
    "security:openssf-scorecard"
  ],
  "packageRules": [
    {
      "matchUpdateTypes": ["minor", "patch"],
      "automerge": true,
      "automergeType": "branch"
    },
    {
      "matchDepTypes": ["devDependencies"],
      "automerge": true
    },
    {
      "matchUpdateTypes": ["major"],
      "labels": ["major-update"],
      "automerge": false
    }
  ],
  "vulnerabilityAlerts": {
    "labels": ["security"],
    "automerge": true
  },
  "schedule": ["before 7am on Monday"]
}
```

> [!tip]
> Renovate offers more customization than Dependabot. It supports grouping updates, auto-merging, and custom schedules.

---

## Lock File Importance

```bash
# Lock files pin EXACT versions of all dependencies (including transitive)
package-lock.json  # npm
pnpm-lock.yaml     # pnpm
yarn.lock          # yarn
```

```bash
# ALWAYS use `ci` (not `install`) in CI/CD
npm ci      # Installs exactly what's in lock file
pnpm install --frozen-lockfile  # Same for pnpm
```

> [!warning]
> **Never** delete your lock file to "fix" issues. The lock file ensures reproducible builds. Without it, you may install different (potentially vulnerable) versions.

### Commit Lock Files

```gitignore
# .gitignore — DO NOT ignore lock files
# ❌ package-lock.json
# ❌ pnpm-lock.yaml
```

---

## Supply Chain Attacks

### What They Are

An attacker compromises a package (or publishes a typosquatted one) to inject malicious code.

| Attack Type           | Example                              |
| --------------------- | ------------------------------------ |
| Account takeover      | Attacker gains access to npm account |
| Typosquatting         | `lodash` → `lodahs` (similar name)   |
| Dependency confusion  | Public package name matches private  |
| Install script attack | Malicious `postinstall` script       |

### Prevention

```bash
# 1. Ignore install scripts (check manually)
npm install --ignore-scripts

# 2. Use npm provenance (verify package origin)
npm audit signatures

# 3. Pin exact versions (no ranges)
npm install lodash --save-exact
```

```json
// .npmrc — enforce strict settings
save-exact=true
ignore-scripts=true
audit=true
fund=false
```

```typescript
// 4. Verify package before installing
// Check: download count, maintainers, last publish date, dependencies
// Tools: socket.dev, npm-check, npx npm-name-check <name>
```

### Socket.dev Integration

```yaml
# .github/workflows/socket.yml
name: Socket Security
on: [pull_request]
jobs:
  socket:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: SocketDev/socket-security-action@v1
        with:
          SOCKET_SECURITY_API_KEY: ${{ secrets.SOCKET_KEY }}
```

---

## Audit Automation Script

```typescript
// scripts/audit.ts
import { execSync } from "child_process";

function runAudit() {
  try {
    const output = execSync("npm audit --json", { encoding: "utf-8" });
    const audit = JSON.parse(output);

    const { vulnerabilities } = audit.metadata;
    const total = vulnerabilities.total;
    const critical = vulnerabilities.critical;
    const high = vulnerabilities.high;

    console.log(`Total vulnerabilities: ${total}`);
    console.log(`Critical: ${critical}, High: ${high}`);

    if (critical > 0 || high > 0) {
      console.error("❌ Critical/High vulnerabilities found!");
      process.exit(1);
    }

    console.log("✅ No critical vulnerabilities");
  } catch (error) {
    console.error("Audit failed:", error);
    process.exit(1);
  }
}

runAudit();
```

---

## Key Takeaways

- Run `npm audit` regularly and in **CI/CD pipelines**
- Fix `critical` and `high` vulnerabilities immediately
- Use **Dependabot** or **Renovate** for automatic dependency updates
- **Lock files** are critical — commit them and use `npm ci` in CI
- Watch for **supply chain attacks** — verify packages before installing
- Use `overrides` (npm) or `pnpm.overrides` to force-fix transitive vulnerabilities
- Set `save-exact=true` in `.npmrc` to avoid unexpected version changes
- Integrate **Snyk** or **Socket.dev** for continuous monitoring
