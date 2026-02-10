# Performance Auditing

## Lighthouse

Lighthouse is an **automated auditing tool** by Google that evaluates web pages across five categories.

### Categories

| Category           | What It Measures                               |
| ------------------ | ---------------------------------------------- |
| **Performance**    | Loading speed, interactivity, visual stability |
| **Accessibility**  | ARIA, contrast, labels, keyboard nav           |
| **Best Practices** | HTTPS, no deprecated APIs, image aspect ratios |
| **SEO**            | Meta tags, crawlability, structured data       |
| **PWA**            | Service worker, manifest, offline support      |

### Key Performance Metrics

```
┌────────────────────────────────────────────────────┐
│  FCP    │  LCP    │  TBT    │  CLS     │  SI      │
│  1.2s   │  2.1s   │  150ms  │  0.05    │  1.8s    │
│  ✅      │  ✅      │  ✅      │  ✅       │  ✅       │
└────────────────────────────────────────────────────┘

FCP  = First Contentful Paint    (when first content appears)
LCP  = Largest Contentful Paint  (when main content is visible)
TBT  = Total Blocking Time       (sum of long tasks blocking main thread)
CLS  = Cumulative Layout Shift   (visual stability score)
SI   = Speed Index               (how quickly content is visually populated)
```

> [!tip] Score Targets
>
> - **Performance**: 90+ (green)
> - **Accessibility**: 100 (always achievable)
> - **Best Practices**: 100
> - **SEO**: 100

---

## Running Lighthouse

### Chrome DevTools

```
1. Open DevTools (F12)
2. Go to "Lighthouse" tab
3. Select categories and device
4. Click "Analyze page load"
```

### CLI

```bash
# Install
npm install -g lighthouse

# Run audit
lighthouse https://example.com --output html --output-path ./report.html

# Mobile audit
lighthouse https://example.com --preset perf --emulated-form-factor mobile

# JSON output for CI
lighthouse https://example.com --output json --output-path ./report.json

# Multiple runs for consistency
lighthouse https://example.com --output json -n 3 --only-categories=performance
```

### In CI (GitHub Actions)

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI

on:
  pull_request:
    branches: [main]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci && npm run build

      - name: Run Lighthouse CI
        uses: treosh/lighthouse-ci-action@v12
        with:
          configPath: "./lighthouserc.json"
          uploadArtifacts: true
          temporaryPublicStorage: true
```

### Lighthouse CI Configuration

```json
// lighthouserc.json
{
  "ci": {
    "collect": {
      "url": ["http://localhost:3000/", "http://localhost:3000/about"],
      "numberOfRuns": 3,
      "startServerCommand": "npm run start"
    },
    "assert": {
      "assertions": {
        "categories:performance": ["error", { "minScore": 0.9 }],
        "categories:accessibility": ["error", { "minScore": 0.95 }],
        "categories:best-practices": ["warn", { "minScore": 0.9 }],
        "categories:seo": ["error", { "minScore": 0.9 }],
        "first-contentful-paint": ["warn", { "maxNumericValue": 2000 }],
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
        "cumulative-layout-shift": ["error", { "maxNumericValue": 0.1 }],
        "total-blocking-time": ["warn", { "maxNumericValue": 300 }]
      }
    },
    "upload": {
      "target": "temporary-public-storage"
    }
  }
}
```

> [!warning] Lighthouse Variability
> Lighthouse scores can vary between runs. Always use **multiple runs** (`numberOfRuns: 3+`) and compare medians in CI.

---

## Core Web Vitals

The three metrics Google uses for **search ranking** and user experience.

### LCP — Largest Contentful Paint

```
Good:           ≤ 2.5s
Needs Improvement: 2.5s – 4.0s
Poor:           > 4.0s
```

**Optimization strategies:**

- Optimize/compress images (WebP/AVIF)
- Use `<link rel="preload">` for hero images
- Reduce server response time (TTFB)
- Remove render-blocking resources

### INP — Interaction to Next Paint

```
Good:           ≤ 200ms
Needs Improvement: 200ms – 500ms
Poor:           > 500ms
```

**Optimization strategies:**

- Break up long tasks with `setTimeout` or `scheduler.yield()`
- Use `React.startTransition` for non-urgent updates
- Reduce JavaScript execution time
- Optimize event handlers

### CLS — Cumulative Layout Shift

```
Good:           ≤ 0.1
Needs Improvement: 0.1 – 0.25
Poor:           > 0.25
```

**Optimization strategies:**

- Set explicit `width`/`height` on images and videos
- Use `aspect-ratio` CSS property
- Reserve space for dynamic content (ads, embeds)
- Avoid inserting content above existing content

---

## Web Vitals Library

```bash
npm install web-vitals
```

```ts
// lib/vitals.ts
import { onCLS, onINP, onLCP, onFCP, onTTFB } from "web-vitals";

type MetricHandler = (metric: {
  name: string;
  value: number;
  rating: "good" | "needs-improvement" | "poor";
  id: string;
}) => void;

const sendToAnalytics: MetricHandler = (metric) => {
  // Send to your analytics service
  fetch("/api/vitals", {
    method: "POST",
    body: JSON.stringify({
      name: metric.name,
      value: metric.value,
      rating: metric.rating,
      page: window.location.pathname,
    }),
  });

  // Or to Google Analytics
  gtag("event", metric.name, {
    value: Math.round(
      metric.name === "CLS" ? metric.value * 1000 : metric.value,
    ),
    event_label: metric.id,
    non_interaction: true,
  });
};

// Measure all vitals
export function reportWebVitals() {
  onCLS(sendToAnalytics);
  onINP(sendToAnalytics);
  onLCP(sendToAnalytics);
  onFCP(sendToAnalytics);
  onTTFB(sendToAnalytics);
}
```

### Next.js Web Vitals

```tsx
// app/layout.tsx
"use client";

import { useReportWebVitals } from "next/web-vitals";

export function WebVitals() {
  useReportWebVitals((metric) => {
    console.log(metric); // { name: 'LCP', value: 1234, rating: 'good' }

    // Send to analytics
    switch (metric.name) {
      case "LCP":
      case "INP":
      case "CLS":
        sendToAnalytics(metric);
        break;
    }
  });

  return null;
}
```

---

## CrUX (Chrome User Experience Report)

CrUX provides **real-user metrics** from Chrome users (field data vs lab data).

```bash
# CrUX API
curl "https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/",
    "metrics": ["largest_contentful_paint", "interaction_to_next_paint", "cumulative_layout_shift"]
  }'
```

### Lab vs Field Data

| Aspect  | Lab Data (Lighthouse)   | Field Data (CrUX)               |
| ------- | ----------------------- | ------------------------------- |
| Source  | Simulated environment   | Real Chrome users               |
| Device  | Emulated mobile/desktop | Actual user devices             |
| Network | Simulated throttling    | Real network conditions         |
| Data    | Single run              | 28-day rolling aggregation      |
| Use     | Debugging, development  | Real user experience monitoring |

> [!tip] Use Both
> Lab data (Lighthouse) helps **diagnose** issues. Field data (CrUX) tells you what **real users experience**. Both are needed for a complete picture.

---

## PageSpeed Insights

PageSpeed Insights combines **Lighthouse** (lab) and **CrUX** (field) data in one report.

```
https://pagespeed.web.dev/analysis?url=https://example.com
```

Key sections:

- **Core Web Vitals Assessment** — Pass/fail based on CrUX data
- **Performance Score** — Lighthouse audit score
- **Opportunities** — Suggestions to improve load time
- **Diagnostics** — Detailed technical insights

---

## Performance Budgets

Set limits on bundle size, request count, and load times.

### In `bundlewatch` (CI)

```json
// package.json
{
  "bundlewatch": {
    "files": [
      { "path": ".next/static/**/*.js", "maxSize": "250kB" },
      { "path": ".next/static/**/*.css", "maxSize": "50kB" }
    ],
    "defaultCompression": "gzip"
  }
}
```

```yaml
# GitHub Actions
- name: Check Bundle Size
  uses: siddharthkp/bundlewatch@v2
  env:
    BUNDLEWATCH_GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### In Webpack

```js
module.exports = {
  performance: {
    maxEntrypointSize: 250000, // 250kB
    maxAssetSize: 200000, // 200kB
    hints: "error", // 'warning' | 'error' | false
  },
};
```

### Custom Budget Check Script

```ts
// scripts/check-bundle.ts
import { readFileSync, readdirSync, statSync } from "fs";
import path from "path";

const BUDGET = {
  "total-js": 300 * 1024, // 300kB total JS
  "total-css": 50 * 1024, // 50kB total CSS
  "largest-chunk": 150 * 1024, // 150kB per chunk
};

function getFiles(dir: string, ext: string): string[] {
  const files: string[] = [];
  for (const entry of readdirSync(dir, { recursive: true })) {
    const filePath = path.join(dir, entry.toString());
    if (filePath.endsWith(ext) && statSync(filePath).isFile()) {
      files.push(filePath);
    }
  }
  return files;
}

const jsFiles = getFiles(".next/static", ".js");
const cssFiles = getFiles(".next/static", ".css");

const totalJS = jsFiles.reduce((sum, f) => sum + statSync(f).size, 0);
const totalCSS = cssFiles.reduce((sum, f) => sum + statSync(f).size, 0);
const largestChunk = Math.max(...jsFiles.map((f) => statSync(f).size));

console.log(
  `Total JS:  ${(totalJS / 1024).toFixed(1)}kB / ${BUDGET["total-js"] / 1024}kB`,
);
console.log(
  `Total CSS: ${(totalCSS / 1024).toFixed(1)}kB / ${BUDGET["total-css"] / 1024}kB`,
);
console.log(
  `Largest:   ${(largestChunk / 1024).toFixed(1)}kB / ${BUDGET["largest-chunk"] / 1024}kB`,
);

if (
  totalJS > BUDGET["total-js"] ||
  totalCSS > BUDGET["total-css"] ||
  largestChunk > BUDGET["largest-chunk"]
) {
  console.error("❌ Budget exceeded!");
  process.exit(1);
}

console.log("✅ All budgets pass!");
```

---

## Quick Audit Checklist

- [ ] Lighthouse Performance ≥ 90
- [ ] LCP ≤ 2.5s
- [ ] INP ≤ 200ms
- [ ] CLS ≤ 0.1
- [ ] No render-blocking resources
- [ ] Images in modern formats (WebP/AVIF)
- [ ] Proper image sizing (`width`/`height` attributes)
- [ ] JS bundle under 300kB (gzipped)
- [ ] Font loading optimized (`font-display: swap`)
- [ ] Third-party scripts deferred or lazy loaded

---

## Key Takeaways

- Use **Lighthouse** for lab-based audits and **CrUX** for real-user metrics
- Core Web Vitals (LCP, INP, CLS) affect search ranking
- Run Lighthouse in **CI** to catch performance regressions
- The `web-vitals` library captures real metrics from your users
- Set **performance budgets** to prevent bundle size creep
- Always use multiple Lighthouse runs — results vary between runs
- PageSpeed Insights combines both lab and field data
