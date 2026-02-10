# Vitest / Jest: Setup, Mocking, Spies

## Overview

Vitest and Jest are the two most popular JavaScript testing frameworks. Vitest is built on top of Vite and offers near-instant test execution with native ESM support. Jest is the battle-tested standard with a massive ecosystem.

> [!tip] When to use which?
>
> - **Vitest** — If your project uses Vite or Next.js (with SWC). Faster, ESM-native, compatible with Jest API.
> - **Jest** — If you're on an older project, CRA, or need maximum ecosystem compatibility.

---

## 1. Vitest Setup

### With Vite

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

```ts
// vite.config.ts
/// <reference types="vitest" />
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    css: true,
    coverage: {
      provider: "v8",
      reporter: ["text", "json", "html"],
    },
  },
});
```

### With Next.js

```bash
npm install -D vitest @vitejs/plugin-react @testing-library/react jsdom
```

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import path from "path";

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

### Setup File

```ts
// src/test/setup.ts
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

afterEach(() => {
  cleanup();
});
```

---

## 2. Jest Configuration

```bash
npm install -D jest @types/jest ts-jest @testing-library/react @testing-library/jest-dom
```

```js
// jest.config.js
module.exports = {
  testEnvironment: "jsdom",
  transform: {
    "^.+\\.tsx?$": "ts-jest",
  },
  moduleNameMapper: {
    "^@/(.*)$": "<rootDir>/src/$1",
    "\\.(css|less|scss)$": "identity-obj-proxy",
  },
  setupFilesAfterSetup: ["<rootDir>/src/test/setup.ts"],
  collectCoverageFrom: [
    "src/**/*.{ts,tsx}",
    "!src/**/*.d.ts",
    "!src/**/index.ts",
  ],
};
```

---

## 3. Core API: `describe`, `it`, `expect`

```ts
// math.ts
export function add(a: number, b: number): number {
  return a + b;
}

export function divide(a: number, b: number): number {
  if (b === 0) throw new Error("Cannot divide by zero");
  return a / b;
}
```

```ts
// math.test.ts
import { describe, it, expect } from "vitest"; // or from '@jest/globals'
import { add, divide } from "./math";

describe("add", () => {
  it("should add two positive numbers", () => {
    expect(add(2, 3)).toBe(5);
  });

  it("should handle negative numbers", () => {
    expect(add(-1, -2)).toBe(-3);
  });

  it("should handle zero", () => {
    expect(add(0, 5)).toBe(5);
  });
});

describe("divide", () => {
  it("should divide two numbers", () => {
    expect(divide(10, 2)).toBe(5);
  });

  it("should throw when dividing by zero", () => {
    expect(() => divide(10, 0)).toThrow("Cannot divide by zero");
  });
});
```

---

## 4. Mocking

### `vi.fn()` / `jest.fn()` — Creating Mock Functions

```ts
import { describe, it, expect, vi } from "vitest";

describe("Mock Functions", () => {
  it("should track calls and arguments", () => {
    const mockFn = vi.fn();

    mockFn("hello");
    mockFn("world");

    expect(mockFn).toHaveBeenCalledTimes(2);
    expect(mockFn).toHaveBeenCalledWith("hello");
    expect(mockFn).toHaveBeenLastCalledWith("world");
  });

  it("should return a mock value", () => {
    const mockFn = vi.fn().mockReturnValue(42);
    expect(mockFn()).toBe(42);
  });

  it("should resolve a mock promise", async () => {
    const mockFn = vi.fn().mockResolvedValue({ id: 1, name: "Alice" });
    const result = await mockFn();
    expect(result).toEqual({ id: 1, name: "Alice" });
  });

  it("should use implementation", () => {
    const mockFn = vi.fn((x: number) => x * 2);
    expect(mockFn(5)).toBe(10);
    expect(mockFn).toHaveBeenCalledWith(5);
  });
});
```

### `vi.mock()` / `jest.mock()` — Mocking Modules

```ts
// api.ts
export async function fetchUser(id: number) {
  const res = await fetch(`/api/users/${id}`);
  return res.json();
}

// userService.ts
import { fetchUser } from "./api";

export async function getUserName(id: number): Promise<string> {
  const user = await fetchUser(id);
  return user.name;
}
```

```ts
// userService.test.ts
import { describe, it, expect, vi } from "vitest";
import { getUserName } from "./userService";
import { fetchUser } from "./api";

// Mock the entire module
vi.mock("./api", () => ({
  fetchUser: vi.fn(),
}));

// Cast to access mock methods
const mockFetchUser = vi.mocked(fetchUser);

describe("getUserName", () => {
  it("should return the user name", async () => {
    mockFetchUser.mockResolvedValue({ id: 1, name: "Alice" });

    const name = await getUserName(1);

    expect(name).toBe("Alice");
    expect(mockFetchUser).toHaveBeenCalledWith(1);
  });

  it("should handle different users", async () => {
    mockFetchUser.mockResolvedValue({ id: 2, name: "Bob" });

    const name = await getUserName(2);

    expect(name).toBe("Bob");
  });
});
```

> [!warning] Always reset mocks between tests
> Use `vi.clearAllMocks()` in `afterEach` or set `clearMocks: true` in config to prevent test leakage.

---

## 5. Spies: `vi.spyOn()` / `jest.spyOn()`

Spies watch existing methods **without replacing them** (unless you mock the implementation).

```ts
// logger.ts
export const logger = {
  info(message: string) {
    console.log(`[INFO]: ${message}`);
  },
  error(message: string) {
    console.error(`[ERROR]: ${message}`);
  },
};
```

```ts
// logger.test.ts
import { describe, it, expect, vi, afterEach } from "vitest";
import { logger } from "./logger";

describe("logger", () => {
  afterEach(() => {
    vi.restoreAllMocks();
  });

  it("should call console.log for info", () => {
    const consoleSpy = vi.spyOn(console, "log").mockImplementation(() => {});

    logger.info("test message");

    expect(consoleSpy).toHaveBeenCalledWith("[INFO]: test message");
  });

  it("should spy on logger.error without replacing it", () => {
    const errorSpy = vi.spyOn(logger, "error").mockImplementation(() => {});

    logger.error("something broke");

    expect(errorSpy).toHaveBeenCalledWith("something broke");
  });

  it("should spy on Date.now", () => {
    const dateSpy = vi.spyOn(Date, "now").mockReturnValue(1000);

    expect(Date.now()).toBe(1000);
    expect(dateSpy).toHaveBeenCalled();
  });
});
```

---

## 6. Common Matchers

```ts
describe("Matchers Cheat Sheet", () => {
  // Equality
  it("toBe — strict equality (===)", () => {
    expect(1 + 1).toBe(2);
  });

  it("toEqual — deep equality", () => {
    expect({ a: 1 }).toEqual({ a: 1 });
  });

  it("toStrictEqual — deep + type equality", () => {
    expect([1, 2]).toStrictEqual([1, 2]);
  });

  // Truthiness
  it("toBeTruthy / toBeFalsy", () => {
    expect("hello").toBeTruthy();
    expect(0).toBeFalsy();
  });

  it("toBeNull / toBeUndefined / toBeDefined", () => {
    expect(null).toBeNull();
    expect(undefined).toBeUndefined();
    expect("value").toBeDefined();
  });

  // Numbers
  it("toBeGreaterThan / toBeLessThan", () => {
    expect(10).toBeGreaterThan(5);
    expect(3).toBeLessThanOrEqual(3);
  });

  it("toBeCloseTo — for floating point", () => {
    expect(0.1 + 0.2).toBeCloseTo(0.3);
  });

  // Strings
  it("toMatch — regex matching", () => {
    expect("hello world").toMatch(/world/);
  });

  // Arrays / Iterables
  it("toContain — array includes", () => {
    expect(["a", "b", "c"]).toContain("b");
  });

  it("toHaveLength", () => {
    expect([1, 2, 3]).toHaveLength(3);
  });

  // Objects
  it("toHaveProperty", () => {
    expect({ name: "Alice", age: 30 }).toHaveProperty("name", "Alice");
  });

  // Exceptions
  it("toThrow", () => {
    const fn = () => {
      throw new Error("oops");
    };
    expect(fn).toThrow("oops");
  });

  // Mock matchers
  it("toHaveBeenCalled / toHaveBeenCalledWith", () => {
    const fn = vi.fn();
    fn(1, 2);
    expect(fn).toHaveBeenCalled();
    expect(fn).toHaveBeenCalledWith(1, 2);
    expect(fn).toHaveReturnedTimes(1);
  });
});
```

---

## 7. Before / After Hooks

```ts
import {
  describe,
  it,
  expect,
  beforeAll,
  beforeEach,
  afterEach,
  afterAll,
} from "vitest";

describe("Hooks Lifecycle", () => {
  beforeAll(() => {
    // Runs ONCE before ALL tests in this describe block
    // Great for: DB connection, server setup
    console.log("beforeAll");
  });

  beforeEach(() => {
    // Runs before EACH test
    // Great for: resetting state, clearing mocks
    console.log("beforeEach");
  });

  afterEach(() => {
    // Runs after EACH test
    // Great for: cleanup, restoring mocks
    vi.restoreAllMocks();
    console.log("afterEach");
  });

  afterAll(() => {
    // Runs ONCE after ALL tests
    // Great for: closing DB, stopping server
    console.log("afterAll");
  });

  it("test 1", () => expect(true).toBe(true));
  it("test 2", () => expect(true).toBe(true));
});
```

> [!note] Execution Order
> `beforeAll → beforeEach → test 1 → afterEach → beforeEach → test 2 → afterEach → afterAll`

---

## Key Takeaways

> [!tip] Summary
>
> - **Vitest** is the modern choice — near-instant, ESM-native, Vite-powered.
> - **`vi.fn()`** creates mock functions to track calls and set return values.
> - **`vi.mock()`** replaces entire modules with mocks.
> - **`vi.spyOn()`** watches existing methods without replacing them.
> - Always **clean up mocks** in `afterEach` to prevent cross-test contamination.
> - Use **`toEqual` for objects**, **`toBe` for primitives**.
> - Prefer **Vitest** for new projects, **Jest** only when locked into existing config.
