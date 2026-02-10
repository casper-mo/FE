# Visual Regression Testing (Chromatic, Percy)

## What Is Visual Regression Testing?

Visual regression testing captures screenshots of your UI and compares them against baseline images. Any pixel-level difference is flagged for human review. This catches CSS regressions, layout shifts, and unintended visual changes that functional tests miss entirely.

> [!note] Functional tests miss visual bugs
> A test verifying `getByText("Submit")` passes even if the button is invisible, overlapped, or rendered off-screen. Visual regression testing catches these issues.

---

## 1. How It Works

```
1. Developer pushes code
2. CI builds the app / Storybook
3. Visual testing tool captures screenshots
4. Screenshots compared against baselines
5. Differences highlighted for review
6. Developer accepts (new baseline) or rejects (fix needed)
```

---

## 2. Chromatic (Storybook Integration)

Chromatic is built by the Storybook team. It captures a screenshot of every story and diffs them against the previous build.

### Setup

```bash
npm install -D chromatic
```

```json
// package.json
{
  "scripts": {
    "chromatic": "chromatic --project-token=YOUR_TOKEN"
  }
}
```

### How It Works with Storybook

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from "@storybook/react";
import { Button } from "./Button";

const meta: Meta<typeof Button> = {
  title: "Components/Button",
  component: Button,
  argTypes: {
    variant: {
      control: "select",
      options: ["primary", "secondary", "danger"],
    },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = {
  args: { variant: "primary", children: "Click me" },
};

export const Secondary: Story = {
  args: { variant: "secondary", children: "Cancel" },
};

export const Danger: Story = {
  args: { variant: "danger", children: "Delete" },
};

export const Disabled: Story = {
  args: { variant: "primary", children: "Submit", disabled: true },
};

export const WithIcon: Story = {
  args: {
    variant: "primary",
    children: (
      <>
        <Icon name="save" /> Save
      </>
    ),
  },
};
```

> [!tip] Every story = one visual test
> You don't write separate visual tests. Chromatic automatically captures a screenshot of every story in your Storybook. More stories = more visual coverage.

### CI Integration (GitHub Actions)

```yaml
# .github/workflows/chromatic.yml
name: Chromatic
on: push

jobs:
  chromatic:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Required for Chromatic to detect changes
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"
      - run: npm ci
      - uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
          autoAcceptChanges: "main" # Auto-accept on main branch
```

### Chromatic Features

| Feature               | Description                                             |
| --------------------- | ------------------------------------------------------- |
| **Visual Diffing**    | Pixel-level comparison with highlighting                |
| **Interaction Tests** | Capture screenshots after interactions (play functions) |
| **Responsive**        | Test at multiple viewport sizes                         |
| **TurboSnap**         | Only captures stories affected by code changes          |
| **UI Review**         | Assign reviewers, approve/deny changes                  |
| **Baselines**         | Automatic baseline management per branch                |

---

## 3. Percy (BrowserStack)

Percy is a standalone visual testing platform that works with any framework, not just Storybook.

### Setup with Playwright

```bash
npm install -D @percy/cli @percy/playwright
```

```ts
// e2e/visual.spec.ts
import { test } from "@playwright/test";
import percySnapshot from "@percy/playwright";

test.describe("Visual Tests", () => {
  test("home page", async ({ page }) => {
    await page.goto("/");
    await percySnapshot(page, "Home Page");
  });

  test("login page", async ({ page }) => {
    await page.goto("/login");
    await percySnapshot(page, "Login Page");
  });

  test("dashboard - light mode", async ({ page }) => {
    // Login first
    await page.goto("/login");
    await page.getByLabel("Email").fill("alice@test.com");
    await page.getByLabel("Password").fill("password123");
    await page.getByRole("button", { name: "Sign In" }).click();
    await page.waitForURL("/dashboard");

    await percySnapshot(page, "Dashboard - Light Mode");
  });

  test("dashboard - dark mode", async ({ page }) => {
    await page.goto("/dashboard");
    await page.getByRole("button", { name: "Toggle dark mode" }).click();

    await percySnapshot(page, "Dashboard - Dark Mode");
  });

  test("responsive - mobile", async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 812 });
    await page.goto("/");
    await percySnapshot(page, "Home - Mobile");
  });
});
```

### Running Percy

```bash
# Set token and run
export PERCY_TOKEN=YOUR_TOKEN
npx percy exec -- npx playwright test e2e/visual.spec.ts
```

### Percy CI Integration

```yaml
# .github/workflows/percy.yml
name: Percy
on: [push, pull_request]

jobs:
  visual:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - name: Run Percy
        run: npx percy exec -- npx playwright test e2e/visual.spec.ts
        env:
          PERCY_TOKEN: ${{ secrets.PERCY_TOKEN }}
```

---

## 4. Playwright Built-in Visual Comparisons

Playwright has native screenshot comparison — no third-party service needed:

```ts
// e2e/visual.spec.ts
import { test, expect } from "@playwright/test";

test("home page visual", async ({ page }) => {
  await page.goto("/");

  // Full page screenshot comparison
  await expect(page).toHaveScreenshot("home.png", {
    fullPage: true,
    maxDiffPixelRatio: 0.01, // Allow 1% pixel diff
  });
});

test("button states", async ({ page }) => {
  await page.goto("/components");

  // Element-level screenshot
  const button = page.getByRole("button", { name: "Submit" });
  await expect(button).toHaveScreenshot("button-default.png");

  await button.hover();
  await expect(button).toHaveScreenshot("button-hover.png");
});
```

```bash
# Update baseline screenshots
npx playwright test --update-snapshots
```

> [!warning] Playwright screenshots are OS-dependent
> Screenshots may differ between macOS, Windows, and Linux due to font rendering. Use Docker or CI-only baselines for consistency.

---

## 5. Chromatic vs Percy vs Playwright

| Feature            | Chromatic         | Percy             | Playwright Built-in |
| ------------------ | ----------------- | ----------------- | ------------------- |
| **Integration**    | Storybook-native  | Any framework     | Playwright only     |
| **Pricing**        | Free tier + paid  | Paid              | Free                |
| **Review UI**      | Excellent         | Good              | Manual diff review  |
| **Multi-browser**  | Chrome only       | Chrome/Firefox    | All 3 browsers      |
| **CI Integration** | GitHub Action     | GitHub Action     | Built-in            |
| **Setup Effort**   | Minimal           | Moderate          | Minimal             |
| **Team Workflow**  | Built-in approval | Built-in approval | Git-based (commits) |

---

## 6. Accepting / Rejecting Changes

### Workflow

```
1. PR introduces a visual change
2. Chromatic/Percy detects diff
3. PR gets a "pending review" status check
4. Developer opens the review UI:
   - Side-by-side comparison
   - Highlighted pixel differences
   - Focus overlay / strobe mode
5. Developer clicks "Accept" or "Deny"
6. Accepted changes become the new baseline
7. CI status check updates to pass/fail
```

### When to Accept

- Intentional design changes (new button style)
- Content updates (changed copy)
- New features (added UI elements)

### When to Reject

- Unintended layout shifts
- Broken CSS / regression
- Accessibility regressions (contrast, sizing)

---

## 7. When Visual Regression Testing Is Valuable

> [!tip] Best use cases
>
> - **Design systems / component libraries** — catch regressions across dozens of variants
> - **Marketing / landing pages** — pixel-perfect matters
> - **Responsive layouts** — verify at multiple breakpoints
> - **Theme changes** — light/dark mode, brand refreshes
> - **CSS refactors** — ensure nothing broke when restructuring stylesheets
> - **Cross-browser consistency** — verify rendering across browsers

> [!warning] Less useful for
>
> - **Highly dynamic content** — data-driven UIs change constantly, causing false positives
> - **Early-stage products** — UI changes too frequently to maintain baselines
> - **API/logic-heavy apps** — functional tests provide more value

---

## Key Takeaways

> [!tip] Summary
>
> 1. **Visual regression tests catch what functional tests can't** — layout, styling, spacing
> 2. **Chromatic** is the easiest if you use Storybook — zero additional test code
> 3. **Percy** is the most flexible — works with any test framework
> 4. **Playwright built-in** is free but requires manual baseline management
> 5. **Always review diffs** — don't blindly accept changes
> 6. **Best for**: design systems, marketing sites, responsive layouts, CSS refactors
> 7. **Use TurboSnap** (Chromatic) to only test changed stories — saves time and money
