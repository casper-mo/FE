# Playwright: Setup, Page Objects, Fixtures

## Overview

Playwright is a modern end-to-end testing framework by Microsoft. It supports Chromium, Firefox, and WebKit with a single API. It's fast, reliable, has auto-waiting, and supports parallel execution out of the box.

> [!tip] Why Playwright?
>
> - Cross-browser (Chromium, Firefox, WebKit) from one codebase
> - Auto-waiting for elements — no manual waits
> - Built-in support for network interception, screenshots, video
> - Parallel test execution by default
> - First-class TypeScript support

---

## 1. Installation & Setup

```bash
# Install Playwright
npm init playwright@latest

# Or add to existing project
npm install -D @playwright/test
npx playwright install
```

### Configuration

```ts
// playwright.config.ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [
    ["html"],
    ["json", { outputFile: "test-results/results.json" }],
    ...(process.env.CI ? [["github" as const]] : []),
  ],
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
    video: "retain-on-failure",
  },
  projects: [
    {
      name: "chromium",
      use: { ...devices["Desktop Chrome"] },
    },
    {
      name: "firefox",
      use: { ...devices["Desktop Firefox"] },
    },
    {
      name: "webkit",
      use: { ...devices["Desktop Safari"] },
    },
    {
      name: "mobile-chrome",
      use: { ...devices["Pixel 5"] },
    },
    {
      name: "mobile-safari",
      use: { ...devices["iPhone 13"] },
    },
  ],
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI,
    timeout: 120_000,
  },
});
```

---

## 2. Core `test()` and `expect()` API

```ts
// e2e/home.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Home Page", () => {
  test("should display the hero section", async ({ page }) => {
    await page.goto("/");

    // Auto-waits for the heading to appear
    await expect(page.getByRole("heading", { name: /welcome/i })).toBeVisible();
  });

  test("should navigate to about page", async ({ page }) => {
    await page.goto("/");

    await page.getByRole("link", { name: /about/i }).click();

    await expect(page).toHaveURL(/.*about/);
    await expect(
      page.getByRole("heading", { name: /about us/i }),
    ).toBeVisible();
  });

  test("should have correct title", async ({ page }) => {
    await page.goto("/");
    await expect(page).toHaveTitle(/my app/i);
  });
});
```

---

## 3. Selectors

### Recommended: Role-based (accessible) Selectors

```ts
test("accessible selectors", async ({ page }) => {
  await page.goto("/login");

  // ✅ Preferred: Role-based
  const emailInput = page.getByRole("textbox", { name: /email/i });
  const passwordInput = page.getByLabel("Password");
  const submitButton = page.getByRole("button", { name: /sign in/i });

  // ✅ Text-based
  const heading = page.getByText("Welcome back");
  const link = page.getByRole("link", { name: /forgot password/i });

  // ✅ Placeholder-based
  const searchInput = page.getByPlaceholder("Search...");

  // ⚠️ Test ID (last resort)
  const sidebar = page.getByTestId("sidebar");

  // ❌ Avoid: CSS selectors
  // page.locator('.btn-primary');
  // page.locator('#submit-btn');
});
```

### Locator Chaining and Filtering

```ts
test("locator chaining", async ({ page }) => {
  await page.goto("/products");

  // Find a specific product card
  const productCard = page
    .getByTestId("product-card")
    .filter({ hasText: "React Testing Guide" });

  await expect(productCard).toBeVisible();

  // Click button within the filtered card
  await productCard.getByRole("button", { name: /add to cart/i }).click();

  // Assert cart count
  await expect(page.getByTestId("cart-count")).toHaveText("1");
});
```

---

## 4. Page Object Model (POM) Pattern

> [!note] Why Page Objects?
> They encapsulate page interactions in reusable classes, making tests readable and maintainable. When the UI changes, you update the POM — not every test.

```ts
// e2e/pages/LoginPage.ts
import { type Locator, type Page, expect } from "@playwright/test";

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;
  readonly successMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByRole("textbox", { name: /email/i });
    this.passwordInput = page.getByLabel("Password");
    this.submitButton = page.getByRole("button", { name: /sign in/i });
    this.errorMessage = page.getByRole("alert");
    this.successMessage = page.getByText(/welcome back/i);
  }

  async goto() {
    await this.page.goto("/login");
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async expectError(message: string | RegExp) {
    await expect(this.errorMessage).toContainText(message);
  }

  async expectSuccess() {
    await expect(this.successMessage).toBeVisible();
  }

  async expectRedirectToDashboard() {
    await expect(this.page).toHaveURL(/.*dashboard/);
  }
}
```

```ts
// e2e/pages/DashboardPage.ts
import { type Locator, type Page, expect } from "@playwright/test";

export class DashboardPage {
  readonly page: Page;
  readonly heading: Locator;
  readonly userMenu: Locator;
  readonly logoutButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.heading = page.getByRole("heading", { name: /dashboard/i });
    this.userMenu = page.getByRole("button", { name: /user menu/i });
    this.logoutButton = page.getByRole("menuitem", { name: /logout/i });
  }

  async goto() {
    await this.page.goto("/dashboard");
  }

  async expectLoaded() {
    await expect(this.heading).toBeVisible();
  }

  async logout() {
    await this.userMenu.click();
    await this.logoutButton.click();
  }
}
```

### Using Page Objects in Tests

```ts
// e2e/auth.spec.ts
import { test, expect } from "@playwright/test";
import { LoginPage } from "./pages/LoginPage";
import { DashboardPage } from "./pages/DashboardPage";

test.describe("Authentication", () => {
  let loginPage: LoginPage;
  let dashboardPage: DashboardPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    dashboardPage = new DashboardPage(page);
  });

  test("should login successfully", async () => {
    await loginPage.goto();
    await loginPage.login("user@example.com", "password123");
    await loginPage.expectRedirectToDashboard();
    await dashboardPage.expectLoaded();
  });

  test("should show error for invalid credentials", async () => {
    await loginPage.goto();
    await loginPage.login("user@example.com", "wrong");
    await loginPage.expectError(/invalid credentials/i);
  });

  test("should logout from dashboard", async () => {
    await loginPage.goto();
    await loginPage.login("user@example.com", "password123");
    await dashboardPage.expectLoaded();
    await dashboardPage.logout();
    await expect(loginPage.page).toHaveURL(/.*login/);
  });
});
```

---

## 5. Custom Fixtures

Fixtures provide reusable setup for tests — like custom `page`, `authenticatedPage`, or shared test data.

```ts
// e2e/fixtures.ts
import { test as base, expect } from "@playwright/test";
import { LoginPage } from "./pages/LoginPage";
import { DashboardPage } from "./pages/DashboardPage";

// Declare fixture types
type MyFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  authenticatedPage: DashboardPage;
};

export const test = base.extend<MyFixtures>({
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await use(loginPage);
  },

  dashboardPage: async ({ page }, use) => {
    const dashboardPage = new DashboardPage(page);
    await use(dashboardPage);
  },

  // This fixture logs in before the test
  authenticatedPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login("user@example.com", "password123");

    const dashboardPage = new DashboardPage(page);
    await dashboardPage.expectLoaded();

    await use(dashboardPage);
  },
});

export { expect };
```

```ts
// e2e/dashboard.spec.ts
import { test, expect } from "./fixtures";

test.describe("Dashboard", () => {
  test("should show user stats", async ({ authenticatedPage }) => {
    // Already logged in via fixture!
    await expect(authenticatedPage.page.getByText(/your stats/i)).toBeVisible();
  });

  test("should navigate to settings", async ({ authenticatedPage }) => {
    await authenticatedPage.page
      .getByRole("link", { name: /settings/i })
      .click();
    await expect(authenticatedPage.page).toHaveURL(/.*settings/);
  });
});
```

---

## 6. Network Interception

```ts
test("should handle API responses", async ({ page }) => {
  // Mock API response
  await page.route("**/api/users", (route) => {
    route.fulfill({
      status: 200,
      contentType: "application/json",
      body: JSON.stringify([
        { id: 1, name: "Alice" },
        { id: 2, name: "Bob" },
      ]),
    });
  });

  await page.goto("/users");
  await expect(page.getByText("Alice")).toBeVisible();
  await expect(page.getByText("Bob")).toBeVisible();
});

test("should handle API errors gracefully", async ({ page }) => {
  await page.route("**/api/users", (route) => {
    route.fulfill({ status: 500, body: "Internal Server Error" });
  });

  await page.goto("/users");
  await expect(page.getByText(/something went wrong/i)).toBeVisible();
});

test("should wait for API call", async ({ page }) => {
  await page.goto("/users");

  // Wait for specific network request
  const responsePromise = page.waitForResponse("**/api/users");
  await page.getByRole("button", { name: /refresh/i }).click();
  const response = await responsePromise;

  expect(response.status()).toBe(200);
});
```

---

## 7. Screenshots, Video, and Trace

```ts
test("visual verification", async ({ page }) => {
  await page.goto("/");

  // Take screenshot
  await page.screenshot({ path: "screenshots/home.png" });

  // Screenshot specific element
  await page
    .getByTestId("hero-section")
    .screenshot({ path: "screenshots/hero.png" });

  // Full page screenshot
  await page.screenshot({
    path: "screenshots/full-page.png",
    fullPage: true,
  });
});
```

> [!tip] Trace viewer is your best debugging tool
> When a test fails, the trace contains screenshots, DOM snapshots, network logs, and console output for every step.

```bash
# View trace from a failed test
npx playwright show-trace test-results/my-test/trace.zip
```

---

## 8. Parallel Execution

```ts
// Runs tests in parallel by default (fullyParallel: true in config)

// To run tests in a describe block serially:
test.describe.serial("Checkout Flow", () => {
  test("add item to cart", async ({ page }) => {
    // ...
  });

  test("proceed to checkout", async ({ page }) => {
    // ...
  });

  test("complete payment", async ({ page }) => {
    // ...
  });
});

// To configure workers
// playwright.config.ts → workers: 4
```

---

## Running Tests

```bash
# Run all tests
npx playwright test

# Run specific file
npx playwright test e2e/auth.spec.ts

# Run in headed mode (see the browser)
npx playwright test --headed

# Run in UI mode (interactive)
npx playwright test --ui

# Run specific project/browser
npx playwright test --project=chromium

# Debug mode
npx playwright test --debug

# Generate test from browser actions
npx playwright codegen http://localhost:3000
```

---

## Key Takeaways

> [!tip] Summary
>
> - Playwright auto-waits for elements — no `sleep()` or manual waits needed.
> - Use **role-based selectors** (`getByRole`, `getByLabel`) for resilient tests.
> - **Page Object Model** keeps tests readable and UI changes localized.
> - **Custom fixtures** provide reusable setup (auth, test data, page objects).
> - **Traces** are the best debugging tool for failed tests.
> - Run in **parallel** by default; use `describe.serial` only when order matters.
> - **`codegen`** can generate tests by recording browser interactions.
