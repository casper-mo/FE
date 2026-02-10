# Testing Server Components and Server Actions

## Overview

React Server Components (RSC) and Server Actions introduce new testing challenges. They execute on the server, have no browser APIs, can access databases directly, and use the `"use server"` directive. Traditional client-side testing tools (RTL, Enzyme) cannot render them.

> [!warning] RSC testing is still evolving
> The React team is actively working on official testing utilities for RSC. The strategies here represent current best practices, but expect improvements as the ecosystem matures.

---

## 1. Challenges of Testing RSC

| Challenge                     | Why it's hard                                                                                 |
| ----------------------------- | --------------------------------------------------------------------------------------------- |
| **Server-only execution**     | Can't render in jsdom — no `document`, `window`                                               |
| **Async components**          | Server components can be `async` — most test runners don't support rendering async components |
| **Database/API access**       | Components may query databases directly                                                       |
| **No hooks/state**            | Server components can't use `useState`/`useEffect`                                            |
| **Mixed server/client trees** | A server component can render client components                                               |
| **Server Actions**            | Form actions run on the server, called from client forms                                      |

---

## 2. Testing Strategy Overview

```
┌─────────────────────────────────────────────────────────┐
│                  Testing Pyramid for RSC                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│     E2E Tests (Playwright)                              │
│     └─ Full integration: browser → server → DB          │
│                                                         │
│     Integration Tests (next/jest + fetch mocking)       │
│     └─ Test API routes, server actions                  │
│                                                         │
│     Unit Tests (Vitest)                                 │
│     └─ Business logic, data transformations             │
│     └─ Client components with RTL                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

> [!tip] Strategy
>
> - Extract **business logic** from server components into pure functions → unit test those.
> - Test **server components** via integration/E2E tests that hit the actual Next.js server.
> - Test **client components** normally with RTL.
> - Test **Server Actions** via form submission in E2E or by calling the action function directly.

---

## 3. Unit Testing: Extract Logic from Server Components

```ts
// lib/users.ts — Pure business logic (testable)
export interface User {
  id: string;
  name: string;
  email: string;
  role: "admin" | "user";
  createdAt: string;
}

export function formatUserDisplay(user: User): string {
  return `${user.name} (${user.role})`;
}

export function filterActiveUsers(users: User[], since: Date): User[] {
  return users.filter((u) => new Date(u.createdAt) >= since);
}

export function sortUsersByName(users: User[]): User[] {
  return [...users].sort((a, b) => a.name.localeCompare(b.name));
}
```

```ts
// lib/users.test.ts
import { describe, it, expect } from "vitest";
import {
  formatUserDisplay,
  filterActiveUsers,
  sortUsersByName,
  type User,
} from "./users";

const mockUsers: User[] = [
  {
    id: "1",
    name: "Charlie",
    email: "c@test.com",
    role: "user",
    createdAt: "2025-01-15",
  },
  {
    id: "2",
    name: "Alice",
    email: "a@test.com",
    role: "admin",
    createdAt: "2025-06-01",
  },
  {
    id: "3",
    name: "Bob",
    email: "b@test.com",
    role: "user",
    createdAt: "2024-03-01",
  },
];

describe("formatUserDisplay", () => {
  it("should format user with role", () => {
    expect(formatUserDisplay(mockUsers[1])).toBe("Alice (admin)");
  });
});

describe("filterActiveUsers", () => {
  it("should filter users created after date", () => {
    const since = new Date("2025-01-01");
    const result = filterActiveUsers(mockUsers, since);
    expect(result).toHaveLength(2);
    expect(result.map((u) => u.name)).toEqual(["Charlie", "Alice"]);
  });
});

describe("sortUsersByName", () => {
  it("should sort alphabetically", () => {
    const sorted = sortUsersByName(mockUsers);
    expect(sorted.map((u) => u.name)).toEqual(["Alice", "Bob", "Charlie"]);
  });
});
```

---

## 4. Testing Server Components via `next/jest`

```tsx
// app/users/page.tsx — Server Component
import { db } from "@/lib/db";
import { UserCard } from "@/components/UserCard";

export default async function UsersPage() {
  const users = await db.user.findMany({
    orderBy: { name: "asc" },
  });

  if (users.length === 0) {
    return <p>No users found.</p>;
  }

  return (
    <main>
      <h1>Users</h1>
      <div className="grid gap-4">
        {users.map((user) => (
          <UserCard key={user.id} user={user} />
        ))}
      </div>
    </main>
  );
}
```

```ts
// __mocks__/lib/db.ts
export const db = {
  user: {
    findMany: vi.fn(),
    create: vi.fn(),
    update: vi.fn(),
    delete: vi.fn(),
  },
};
```

```tsx
// Testing the server component indirectly via E2E
// e2e/users.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Users Page", () => {
  test("should display list of users", async ({ page }) => {
    await page.goto("/users");

    await expect(page.getByRole("heading", { name: "Users" })).toBeVisible();
    await expect(page.locator('[data-testid="user-card"]')).toHaveCount(3);
  });

  test("should show empty state", async ({ page }) => {
    // Use API route to clear users in test DB
    await page.request.post("/api/test/reset-users");

    await page.goto("/users");
    await expect(page.getByText("No users found")).toBeVisible();
  });
});
```

---

## 5. Testing Server Actions

```tsx
// app/actions/createUser.ts
"use server";

import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";
import { z } from "zod";

const CreateUserSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Invalid email address"),
});

export type CreateUserState = {
  errors?: { name?: string[]; email?: string[] };
  message?: string;
  success?: boolean;
};

export async function createUser(
  prevState: CreateUserState,
  formData: FormData,
): Promise<CreateUserState> {
  const parsed = CreateUserSchema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
  });

  if (!parsed.success) {
    return {
      errors: parsed.error.flatten().fieldErrors,
      message: "Validation failed",
    };
  }

  try {
    await db.user.create({ data: parsed.data });
    revalidatePath("/users");
    return { success: true, message: "User created!" };
  } catch (error) {
    return { message: "Failed to create user" };
  }
}
```

### Unit Testing the Validation Logic (extracted)

```ts
// app/actions/createUser.test.ts
import { describe, it, expect } from "vitest";
import { z } from "zod";

const CreateUserSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Invalid email address"),
});

describe("CreateUser validation", () => {
  it("should accept valid data", () => {
    const result = CreateUserSchema.safeParse({
      name: "Alice",
      email: "alice@test.com",
    });
    expect(result.success).toBe(true);
  });

  it("should reject short name", () => {
    const result = CreateUserSchema.safeParse({
      name: "A",
      email: "alice@test.com",
    });
    expect(result.success).toBe(false);
    if (!result.success) {
      expect(result.error.flatten().fieldErrors.name).toContain(
        "Name must be at least 2 characters",
      );
    }
  });

  it("should reject invalid email", () => {
    const result = CreateUserSchema.safeParse({
      name: "Alice",
      email: "not-an-email",
    });
    expect(result.success).toBe(false);
  });
});
```

### E2E Testing the Server Action via Form Submission

```ts
// e2e/create-user.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Create User", () => {
  test("should create user via form", async ({ page }) => {
    await page.goto("/users/new");

    await page.getByLabel("Name").fill("Charlie");
    await page.getByLabel("Email").fill("charlie@test.com");
    await page.getByRole("button", { name: /create/i }).click();

    // Server Action processes the form and revalidates
    await expect(page.getByText(/user created/i)).toBeVisible();
  });

  test("should show validation errors", async ({ page }) => {
    await page.goto("/users/new");

    await page.getByLabel("Name").fill("A");
    await page.getByLabel("Email").fill("invalid");
    await page.getByRole("button", { name: /create/i }).click();

    await expect(
      page.getByText(/name must be at least 2 characters/i),
    ).toBeVisible();
    await expect(page.getByText(/invalid email/i)).toBeVisible();
  });
});
```

---

## 6. Testing with a Test Database

```ts
// lib/test-utils/db.ts
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient({
  datasourceUrl: process.env.TEST_DATABASE_URL,
});

export async function resetDatabase() {
  await prisma.user.deleteMany();
}

export async function seedDatabase() {
  await prisma.user.createMany({
    data: [
      { name: "Alice", email: "alice@test.com" },
      { name: "Bob", email: "bob@test.com" },
    ],
  });
}

export { prisma };
```

```ts
// playwright.config.ts — Global setup/teardown
import { defineConfig } from "@playwright/test";

export default defineConfig({
  globalSetup: "./e2e/global-setup.ts",
  globalTeardown: "./e2e/global-teardown.ts",
  // ...
});
```

```ts
// e2e/global-setup.ts
import { seedDatabase, resetDatabase } from "../lib/test-utils/db";

export default async function globalSetup() {
  await resetDatabase();
  await seedDatabase();
}
```

---

## 7. Mocking External Services in Server Component Tests

```ts
// lib/api.ts
export async function fetchWeatherData(city: string) {
  const res = await fetch(
    `https://api.weather.example.com/v1/current?city=${city}`,
    { next: { revalidate: 3600 } },
  );
  if (!res.ok) throw new Error("Weather API failed");
  return res.json();
}
```

```ts
// Using Playwright route interception for external APIs
test("should display weather data", async ({ page }) => {
  // Intercept external API at the network level
  await page.route("**/api.weather.example.com/**", (route) => {
    route.fulfill({
      status: 200,
      body: JSON.stringify({
        city: "London",
        temp: 18,
        condition: "Partly Cloudy",
      }),
    });
  });

  await page.goto("/weather/london");
  await expect(page.getByText("18°")).toBeVisible();
  await expect(page.getByText("Partly Cloudy")).toBeVisible();
});
```

---

## Key Takeaways

> [!tip] Summary
>
> - **Extract business logic** into pure functions — unit test those easily.
> - **Server Components** are best tested via E2E/integration tests.
> - **Server Actions** can be tested by submitting forms in E2E tests.
> - **Validation logic** should be extracted and unit tested separately.
> - Use a **test database** with global setup/teardown for integration tests.
> - **Playwright route interception** mocks external APIs for server-rendered pages.
> - RSC testing tools are evolving — keep an eye on React and Next.js updates.
