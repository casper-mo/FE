# Mocking API Calls with MSW (Mock Service Worker)

## Overview

MSW intercepts network requests **at the service worker / network level**, not by patching `fetch` or `XMLHttpRequest`. This means your application code runs exactly as in production — only the network layer is mocked.

> [!tip] Why MSW over `vi.mock('fetch')`?
>
> - Works with **any** HTTP client (fetch, axios, ky, etc.)
> - No implementation details leak into tests
> - Same handlers work in **tests AND browser** (Storybook, dev mode)
> - Doesn't break when you refactor your fetch logic

---

## 1. Installation

```bash
npm install -D msw
```

---

## 2. Defining Handlers

```ts
// src/mocks/handlers.ts
import { http, HttpResponse } from "msw";

interface User {
  id: number;
  name: string;
  email: string;
}

const users: User[] = [
  { id: 1, name: "Alice", email: "alice@example.com" },
  { id: 2, name: "Bob", email: "bob@example.com" },
];

export const handlers = [
  // GET /api/users
  http.get("/api/users", () => {
    return HttpResponse.json(users);
  }),

  // GET /api/users/:id
  http.get("/api/users/:id", ({ params }) => {
    const { id } = params;
    const user = users.find((u) => u.id === Number(id));

    if (!user) {
      return HttpResponse.json({ message: "User not found" }, { status: 404 });
    }

    return HttpResponse.json(user);
  }),

  // POST /api/users
  http.post("/api/users", async ({ request }) => {
    const body = (await request.json()) as Omit<User, "id">;

    const newUser: User = {
      id: users.length + 1,
      ...body,
    };

    return HttpResponse.json(newUser, { status: 201 });
  }),

  // DELETE /api/users/:id
  http.delete("/api/users/:id", ({ params }) => {
    const { id } = params;
    return HttpResponse.json({ message: `User ${id} deleted` });
  }),

  // PATCH /api/users/:id
  http.patch("/api/users/:id", async ({ params, request }) => {
    const { id } = params;
    const updates = await request.json();
    const user = users.find((u) => u.id === Number(id));

    if (!user) {
      return HttpResponse.json({ message: "User not found" }, { status: 404 });
    }

    return HttpResponse.json({ ...user, ...updates });
  }),
];
```

---

## 3. Server Setup for Tests (Node)

```ts
// src/mocks/server.ts
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

### Global Setup

```ts
// src/test/setup.ts
import { beforeAll, afterAll, afterEach } from "vitest";
import { server } from "../mocks/server";

// Start server before all tests
beforeAll(() => server.listen({ onUnhandledRequest: "error" }));

// Reset handlers after each test (prevents test leakage)
afterEach(() => server.resetHandlers());

// Close server after all tests
afterAll(() => server.close());
```

> [!warning] `onUnhandledRequest: 'error'`
> This makes MSW throw when a request is made that has no handler. This prevents silent unhandled requests that cause flaky tests.

---

## 4. Browser Setup (Storybook / Dev)

```ts
// src/mocks/browser.ts
import { setupWorker } from "msw/browser";
import { handlers } from "./handlers";

export const worker = setupWorker(...handlers);
```

```ts
// src/main.tsx (conditional start)
async function enableMocking() {
  if (process.env.NODE_ENV !== "development") return;

  const { worker } = await import("./mocks/browser");
  return worker.start({
    onUnhandledRequest: "bypass",
  });
}

enableMocking().then(() => {
  ReactDOM.createRoot(document.getElementById("root")!).render(<App />);
});
```

---

## 5. Writing Tests with MSW

```tsx
// UserList.tsx
import { useState, useEffect } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

export function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetch("/api/users")
      .then((res) => res.json())
      .then(setUsers)
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p role="alert">{error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} — {user.email}
        </li>
      ))}
    </ul>
  );
}
```

```tsx
// UserList.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { http, HttpResponse } from "msw";
import { server } from "../mocks/server";
import { UserList } from "./UserList";

describe("UserList", () => {
  it("should display users from API", async () => {
    render(<UserList />);

    // Initially shows loading
    expect(screen.getByText(/loading/i)).toBeInTheDocument();

    // Wait for users to appear
    const alice = await screen.findByText(/alice/i);
    expect(alice).toBeInTheDocument();
    expect(screen.getByText(/bob/i)).toBeInTheDocument();
  });

  it("should handle API error", async () => {
    // Override handler for this test only
    server.use(
      http.get("/api/users", () => {
        return HttpResponse.json(null, { status: 500 });
      }),
    );

    render(<UserList />);

    // The component should handle the error gracefully
    // (depends on your error handling implementation)
  });

  it("should handle empty user list", async () => {
    server.use(
      http.get("/api/users", () => {
        return HttpResponse.json([]);
      }),
    );

    render(<UserList />);

    // Wait for loading to finish
    await screen.findByRole("list");
    expect(screen.queryByRole("listitem")).not.toBeInTheDocument();
  });
});
```

---

## 6. Dynamic / Conditional Responses

```ts
// handlers with dynamic behavior
let requestCount = 0;

export const advancedHandlers = [
  // Simulate network delay
  http.get("/api/slow", async () => {
    await new Promise((resolve) => setTimeout(resolve, 2000));
    return HttpResponse.json({ message: "finally!" });
  }),

  // Simulate rate limiting
  http.get("/api/rate-limited", () => {
    requestCount++;
    if (requestCount > 3) {
      return HttpResponse.json(
        { message: "Too many requests" },
        { status: 429 },
      );
    }
    return HttpResponse.json({ data: "ok" });
  }),

  // Return different data based on query params
  http.get("/api/search", ({ request }) => {
    const url = new URL(request.url);
    const query = url.searchParams.get("q") || "";

    const results = [
      { id: 1, title: "React Testing" },
      { id: 2, title: "React Performance" },
      { id: 3, title: "Vue Testing" },
    ].filter((item) => item.title.toLowerCase().includes(query.toLowerCase()));

    return HttpResponse.json({ results, total: results.length });
  }),

  // Simulate network error
  http.get("/api/network-error", () => {
    return HttpResponse.error();
  }),
];
```

---

## 7. Testing Form Submission with MSW

```tsx
// CreateUser.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import { http, HttpResponse } from "msw";
import { server } from "../mocks/server";
import { CreateUser } from "./CreateUser";

describe("CreateUser", () => {
  it("should submit new user and show success", async () => {
    const user = userEvent.setup();

    // Track what was sent to the API
    let capturedBody: unknown;

    server.use(
      http.post("/api/users", async ({ request }) => {
        capturedBody = await request.json();
        return HttpResponse.json({ id: 3, ...capturedBody }, { status: 201 });
      }),
    );

    render(<CreateUser />);

    await user.type(screen.getByLabelText(/name/i), "Charlie");
    await user.type(screen.getByLabelText(/email/i), "charlie@test.com");
    await user.click(screen.getByRole("button", { name: /create/i }));

    // Verify the success message appears
    await screen.findByText(/user created/i);

    // Verify what was sent to the API
    expect(capturedBody).toEqual({
      name: "Charlie",
      email: "charlie@test.com",
    });
  });

  it("should show error on server failure", async () => {
    server.use(
      http.post("/api/users", () => {
        return HttpResponse.json(
          { message: "Email already exists" },
          { status: 409 },
        );
      }),
    );

    const user = userEvent.setup();
    render(<CreateUser />);

    await user.type(screen.getByLabelText(/name/i), "Charlie");
    await user.type(screen.getByLabelText(/email/i), "existing@test.com");
    await user.click(screen.getByRole("button", { name: /create/i }));

    await screen.findByText(/email already exists/i);
  });
});
```

> [!note] MSW v2 uses `http` and `HttpResponse`
> MSW v2 (current) uses `http.get()`, `http.post()`, etc., and returns `HttpResponse.json()`. If you see `rest.get()` in older tutorials, that's MSW v1 syntax.

---

## Key Takeaways

> [!tip] Summary
>
> - MSW intercepts at the **network level** — no patching fetch/axios.
> - Use **`setupServer`** for Node tests, **`setupWorker`** for browser.
> - Define **handlers** once, share across tests and Storybook.
> - Use **`server.use()`** inside tests to override handlers temporarily.
> - **`server.resetHandlers()`** in `afterEach` prevents test leakage.
> - Set **`onUnhandledRequest: 'error'`** to catch missing handlers.
> - MSW v2 uses `http.*()` + `HttpResponse` (not `rest.*` from v1).
