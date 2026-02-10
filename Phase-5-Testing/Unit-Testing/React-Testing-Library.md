# React Testing Library: Queries, User Events, Async Utilities

## Overview

React Testing Library (RTL) is the standard for testing React components. Its core philosophy: **test your components the way users interact with them**, not implementation details.

> [!tip] Guiding Principle
> "The more your tests resemble the way your software is used, the more confidence they can give you." — Kent C. Dodds

---

## 1. Setup

```bash
npm install -D @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

```ts
// src/test/setup.ts
import "@testing-library/jest-dom/vitest"; // or /jest
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

afterEach(() => {
  cleanup();
});
```

---

## 2. Query Types

RTL provides three categories of queries:

| Prefix      | Returns          | Throws on miss? | Async? | Use case                  |
| ----------- | ---------------- | --------------- | ------ | ------------------------- |
| `getBy*`    | Element          | Yes             | No     | Element **must** exist    |
| `queryBy*`  | Element \| null  | No              | No     | Element **may not** exist |
| `findBy*`   | Promise<Element> | Yes             | Yes    | Element appears **async** |
| `getAllBy*` | Element[]        | Yes             | No     | Multiple elements         |

### Query Priority (most to least preferred)

> [!note] Always follow this priority
>
> 1. **`getByRole`** — Accessible role (button, heading, textbox)
> 2. **`getByLabelText`** — Form inputs with labels
> 3. **`getByPlaceholderText`** — Inputs with placeholder
> 4. **`getByText`** — Non-interactive text content
> 5. **`getByDisplayValue`** — Current input value
> 6. **`getByAltText`** — Images
> 7. **`getByTitle`** — Title attribute
> 8. **`getByTestId`** — Last resort (`data-testid`)

---

## 3. Basic Rendering and Queries

```tsx
// Greeting.tsx
interface GreetingProps {
  name: string;
}

export function Greeting({ name }: GreetingProps) {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Welcome to the app.</p>
    </div>
  );
}
```

```tsx
// Greeting.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { Greeting } from "./Greeting";

describe("Greeting", () => {
  it("should render the name in heading", () => {
    render(<Greeting name="Alice" />);

    // getByRole is the preferred query
    const heading = screen.getByRole("heading", { name: /hello, alice/i });
    expect(heading).toBeInTheDocument();
  });

  it("should render welcome text", () => {
    render(<Greeting name="Bob" />);

    expect(screen.getByText(/welcome to the app/i)).toBeInTheDocument();
  });

  it("should not render an error message", () => {
    render(<Greeting name="Charlie" />);

    // queryBy returns null if not found (no throw)
    expect(screen.queryByText(/error/i)).not.toBeInTheDocument();
  });
});
```

---

## 4. `userEvent` vs `fireEvent`

> [!warning] Always prefer `userEvent` over `fireEvent`
> `userEvent` simulates **real user behavior** (focus, keystrokes, blur). `fireEvent` dispatches raw DOM events without the full interaction chain.

```tsx
// Counter.tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

```tsx
// Counter.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect } from "vitest";
import { Counter } from "./Counter";

describe("Counter", () => {
  it("should start at 0", () => {
    render(<Counter />);
    expect(screen.getByText(/count: 0/i)).toBeInTheDocument();
  });

  it("should increment on click", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    const incrementBtn = screen.getByRole("button", { name: /increment/i });
    await user.click(incrementBtn);

    expect(screen.getByText(/count: 1/i)).toBeInTheDocument();
  });

  it("should reset to 0", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(screen.getByRole("button", { name: /increment/i }));
    await user.click(screen.getByRole("button", { name: /increment/i }));
    await user.click(screen.getByRole("button", { name: /reset/i }));

    expect(screen.getByText(/count: 0/i)).toBeInTheDocument();
  });
});
```

---

## 5. Async Utilities: `waitFor`, `findBy*`

```tsx
// UserProfile.tsx
import { useState, useEffect } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

export function UserProfile({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then((res) => {
        if (!res.ok) throw new Error("Failed to fetch");
        return res.json();
      })
      .then((data) => setUser(data))
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, [userId]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">Error: {error}</p>;
  if (!user) return null;

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

```tsx
// UserProfile.test.tsx
import { render, screen, waitFor } from "@testing-library/react";
import { describe, it, expect, vi, beforeEach } from "vitest";
import { UserProfile } from "./UserProfile";

describe("UserProfile", () => {
  beforeEach(() => {
    vi.restoreAllMocks();
  });

  it("should show loading initially", () => {
    vi.spyOn(global, "fetch").mockImplementation(
      () => new Promise(() => {}), // never resolves
    );

    render(<UserProfile userId={1} />);
    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });

  it("should display user data after fetch", async () => {
    vi.spyOn(global, "fetch").mockResolvedValue({
      ok: true,
      json: async () => ({ id: 1, name: "Alice", email: "alice@test.com" }),
    } as Response);

    render(<UserProfile userId={1} />);

    // findBy* waits for the element to appear (async)
    const heading = await screen.findByRole("heading", { name: /alice/i });
    expect(heading).toBeInTheDocument();
    expect(screen.getByText(/alice@test.com/i)).toBeInTheDocument();
  });

  it("should display error on failure", async () => {
    vi.spyOn(global, "fetch").mockResolvedValue({
      ok: false,
    } as Response);

    render(<UserProfile userId={1} />);

    // waitFor retries until the assertion passes
    await waitFor(() => {
      expect(screen.getByRole("alert")).toHaveTextContent(/failed to fetch/i);
    });
  });
});
```

---

## 6. Testing a Form Component

```tsx
// LoginForm.tsx
import { useState } from "react";

interface LoginFormProps {
  onSubmit: (data: { email: string; password: string }) => void;
}

export function LoginForm({ onSubmit }: LoginFormProps) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (!email.includes("@")) {
      setError("Please enter a valid email");
      return;
    }
    if (password.length < 6) {
      setError("Password must be at least 6 characters");
      return;
    }
    setError("");
    onSubmit({ email, password });
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
        />
      </div>
      <div>
        <label htmlFor="password">Password</label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />
      </div>
      {error && <p role="alert">{error}</p>}
      <button type="submit">Log In</button>
    </form>
  );
}
```

```tsx
// LoginForm.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import { LoginForm } from "./LoginForm";

describe("LoginForm", () => {
  const setup = () => {
    const onSubmit = vi.fn();
    const user = userEvent.setup();
    render(<LoginForm onSubmit={onSubmit} />);
    return {
      user,
      onSubmit,
      emailInput: screen.getByLabelText(/email/i),
      passwordInput: screen.getByLabelText(/password/i),
      submitButton: screen.getByRole("button", { name: /log in/i }),
    };
  };

  it("should render all form fields", () => {
    setup();
    expect(screen.getByLabelText(/email/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/password/i)).toBeInTheDocument();
    expect(screen.getByRole("button", { name: /log in/i })).toBeInTheDocument();
  });

  it("should show error for invalid email", async () => {
    const { user, emailInput, passwordInput, submitButton } = setup();

    await user.type(emailInput, "invalidemail");
    await user.type(passwordInput, "password123");
    await user.click(submitButton);

    expect(screen.getByRole("alert")).toHaveTextContent(/valid email/i);
  });

  it("should show error for short password", async () => {
    const { user, emailInput, passwordInput, submitButton } = setup();

    await user.type(emailInput, "test@example.com");
    await user.type(passwordInput, "123");
    await user.click(submitButton);

    expect(screen.getByRole("alert")).toHaveTextContent(/at least 6/i);
  });

  it("should call onSubmit with valid data", async () => {
    const { user, emailInput, passwordInput, submitButton, onSubmit } = setup();

    await user.type(emailInput, "test@example.com");
    await user.type(passwordInput, "password123");
    await user.click(submitButton);

    expect(onSubmit).toHaveBeenCalledWith({
      email: "test@example.com",
      password: "password123",
    });
    expect(screen.queryByRole("alert")).not.toBeInTheDocument();
  });

  it("should not call onSubmit with invalid data", async () => {
    const { user, submitButton, onSubmit } = setup();

    await user.click(submitButton);

    expect(onSubmit).not.toHaveBeenCalled();
  });
});
```

---

## 7. Rendering with Providers

```tsx
// test-utils.tsx
import { render, RenderOptions } from "@testing-library/react";
import { ReactElement } from "react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ThemeProvider } from "./ThemeContext";

function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false },
      mutations: { retry: false },
    },
  });
}

function AllProviders({ children }: { children: React.ReactNode }) {
  const queryClient = createTestQueryClient();
  return (
    <QueryClientProvider client={queryClient}>
      <ThemeProvider>{children}</ThemeProvider>
    </QueryClientProvider>
  );
}

export function renderWithProviders(
  ui: ReactElement,
  options?: Omit<RenderOptions, "wrapper">,
) {
  return render(ui, { wrapper: AllProviders, ...options });
}

// Re-export everything from RTL
export * from "@testing-library/react";
export { renderWithProviders as render };
```

```tsx
// Usage in tests
import { render, screen } from "../test-utils";
import { Dashboard } from "./Dashboard";

it("should render dashboard with providers", () => {
  render(<Dashboard />);
  expect(screen.getByRole("heading")).toBeInTheDocument();
});
```

---

## Key Takeaways

> [!tip] Summary
>
> - **Query by role first** — `getByRole` maps to accessibility, which maps to user experience.
> - **Use `userEvent.setup()`** — Always prefer `userEvent` over `fireEvent`.
> - **`findBy*`** for async elements, **`queryBy*`** to assert absence.
> - **`waitFor`** retries assertions until they pass or timeout.
> - Create a **custom render** wrapper for provider-heavy apps.
> - Never test implementation details (state values, component internals).
