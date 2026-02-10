# Testing Custom Hooks (`renderHook`)

## Overview

Custom hooks encapsulate reusable logic, but they can't be called outside a React component. `renderHook` from `@testing-library/react` solves this by rendering a test component that calls your hook.

> [!note] Why not just test the component?
> Sometimes a hook is shared across many components. Testing the hook directly ensures it works correctly regardless of which component uses it.

---

## 1. Setup

```bash
npm install -D @testing-library/react vitest
```

> [!tip] No extra package needed
> `renderHook` is included in `@testing-library/react` since v13.1.0. You do NOT need the separate `@testing-library/react-hooks` package.

---

## 2. Basic `renderHook` Usage

```tsx
// useCounter.ts
import { useState, useCallback } from "react";

export function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = useCallback(() => setCount((c) => c + 1), []);
  const decrement = useCallback(() => setCount((c) => c - 1), []);
  const reset = useCallback(() => setCount(initialValue), [initialValue]);

  return { count, increment, decrement, reset };
}
```

```tsx
// useCounter.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { useCounter } from "./useCounter";

describe("useCounter", () => {
  it("should initialize with default value", () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });

  it("should initialize with custom value", () => {
    const { result } = renderHook(() => useCounter(10));
    expect(result.current.count).toBe(10);
  });

  it("should increment", () => {
    const { result } = renderHook(() => useCounter());

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });

  it("should decrement", () => {
    const { result } = renderHook(() => useCounter(5));

    act(() => {
      result.current.decrement();
    });

    expect(result.current.count).toBe(4);
  });

  it("should reset to initial value", () => {
    const { result } = renderHook(() => useCounter(10));

    act(() => {
      result.current.increment();
      result.current.increment();
      result.current.reset();
    });

    expect(result.current.count).toBe(10);
  });
});
```

> [!warning] Always wrap state updates in `act()`
> Any call that triggers a state update must be wrapped in `act()`. Otherwise React will warn and your tests may give stale results.

---

## 3. Testing `act()` in Depth

```tsx
// useToggle.ts
import { useState, useCallback } from "react";

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);
  return { value, toggle, setTrue, setFalse };
}
```

```tsx
// useToggle.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { useToggle } from "./useToggle";

describe("useToggle", () => {
  it("should default to false", () => {
    const { result } = renderHook(() => useToggle());
    expect(result.current.value).toBe(false);
  });

  it("should toggle value", () => {
    const { result } = renderHook(() => useToggle());

    act(() => result.current.toggle());
    expect(result.current.value).toBe(true);

    act(() => result.current.toggle());
    expect(result.current.value).toBe(false);
  });

  it("should set to true explicitly", () => {
    const { result } = renderHook(() => useToggle(false));

    act(() => result.current.setTrue());
    expect(result.current.value).toBe(true);

    // Calling setTrue again should remain true
    act(() => result.current.setTrue());
    expect(result.current.value).toBe(true);
  });
});
```

---

## 4. Testing Hooks with Dependencies (Re-rendering)

```tsx
// useDocumentTitle.ts
import { useEffect } from "react";

export function useDocumentTitle(title: string) {
  useEffect(() => {
    document.title = title;
  }, [title]);
}
```

```tsx
// useDocumentTitle.test.ts
import { renderHook } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { useDocumentTitle } from "./useDocumentTitle";

describe("useDocumentTitle", () => {
  it("should set the document title", () => {
    renderHook(() => useDocumentTitle("My App"));
    expect(document.title).toBe("My App");
  });

  it("should update title on re-render with new props", () => {
    const { rerender } = renderHook(({ title }) => useDocumentTitle(title), {
      initialProps: { title: "Page 1" },
    });

    expect(document.title).toBe("Page 1");

    rerender({ title: "Page 2" });
    expect(document.title).toBe("Page 2");
  });
});
```

---

## 5. Testing Hooks with Context

```tsx
// AuthContext.tsx
import { createContext, useContext, useState, ReactNode } from "react";

interface AuthContextType {
  user: string | null;
  login: (name: string) => void;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<string | null>(null);
  return (
    <AuthContext.Provider
      value={{
        user,
        login: (name) => setUser(name),
        logout: () => setUser(null),
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) throw new Error("useAuth must be used within AuthProvider");
  return context;
}
```

```tsx
// useAuth.test.tsx
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { useAuth, AuthProvider } from "./AuthContext";

describe("useAuth", () => {
  // Provide the wrapper for context
  const wrapper = ({ children }: { children: React.ReactNode }) => (
    <AuthProvider>{children}</AuthProvider>
  );

  it("should start with no user", () => {
    const { result } = renderHook(() => useAuth(), { wrapper });
    expect(result.current.user).toBeNull();
  });

  it("should login a user", () => {
    const { result } = renderHook(() => useAuth(), { wrapper });

    act(() => {
      result.current.login("Alice");
    });

    expect(result.current.user).toBe("Alice");
  });

  it("should logout a user", () => {
    const { result } = renderHook(() => useAuth(), { wrapper });

    act(() => result.current.login("Alice"));
    act(() => result.current.logout());

    expect(result.current.user).toBeNull();
  });

  it("should throw without provider", () => {
    expect(() => {
      renderHook(() => useAuth());
    }).toThrow("useAuth must be used within AuthProvider");
  });
});
```

---

## 6. Testing Async Hooks: `useFetch`

```tsx
// useFetch.ts
import { useState, useEffect } from "react";

interface UseFetchResult<T> {
  data: T | null;
  loading: boolean;
  error: string | null;
}

export function useFetch<T>(url: string): UseFetchResult<T> {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;

    setLoading(true);
    setError(null);

    fetch(url)
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((json) => {
        if (!cancelled) setData(json);
      })
      .catch((err) => {
        if (!cancelled) setError(err.message);
      })
      .finally(() => {
        if (!cancelled) setLoading(false);
      });

    return () => {
      cancelled = true;
    };
  }, [url]);

  return { data, loading, error };
}
```

```tsx
// useFetch.test.ts
import { renderHook, waitFor } from "@testing-library/react";
import { describe, it, expect, vi, beforeEach } from "vitest";
import { useFetch } from "./useFetch";

describe("useFetch", () => {
  beforeEach(() => {
    vi.restoreAllMocks();
  });

  it("should start in loading state", () => {
    vi.spyOn(global, "fetch").mockImplementation(() => new Promise(() => {}));

    const { result } = renderHook(() => useFetch("/api/data"));

    expect(result.current.loading).toBe(true);
    expect(result.current.data).toBeNull();
    expect(result.current.error).toBeNull();
  });

  it("should return data on success", async () => {
    const mockData = { id: 1, name: "Test" };
    vi.spyOn(global, "fetch").mockResolvedValue({
      ok: true,
      json: async () => mockData,
    } as Response);

    const { result } = renderHook(() => useFetch("/api/data"));

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    expect(result.current.data).toEqual(mockData);
    expect(result.current.error).toBeNull();
  });

  it("should return error on failure", async () => {
    vi.spyOn(global, "fetch").mockResolvedValue({
      ok: false,
      status: 404,
    } as Response);

    const { result } = renderHook(() => useFetch("/api/data"));

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
    });

    expect(result.current.error).toBe("HTTP 404");
    expect(result.current.data).toBeNull();
  });

  it("should refetch when URL changes", async () => {
    const fetchSpy = vi.spyOn(global, "fetch").mockResolvedValue({
      ok: true,
      json: async () => ({ id: 1 }),
    } as Response);

    const { result, rerender } = renderHook(({ url }) => useFetch(url), {
      initialProps: { url: "/api/users/1" },
    });

    await waitFor(() => expect(result.current.loading).toBe(false));

    rerender({ url: "/api/users/2" });

    await waitFor(() => expect(result.current.loading).toBe(false));
    expect(fetchSpy).toHaveBeenCalledTimes(2);
  });
});
```

---

## 7. Testing `useLocalStorage`

```tsx
// useLocalStorage.ts
import { useState, useEffect } from "react";

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}
```

```tsx
// useLocalStorage.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect, beforeEach } from "vitest";
import { useLocalStorage } from "./useLocalStorage";

describe("useLocalStorage", () => {
  beforeEach(() => {
    localStorage.clear();
  });

  it("should use initial value when nothing in storage", () => {
    const { result } = renderHook(() => useLocalStorage("theme", "light"));
    expect(result.current[0]).toBe("light");
  });

  it("should read existing value from storage", () => {
    localStorage.setItem("theme", JSON.stringify("dark"));

    const { result } = renderHook(() => useLocalStorage("theme", "light"));
    expect(result.current[0]).toBe("dark");
  });

  it("should update value and persist to storage", () => {
    const { result } = renderHook(() => useLocalStorage("count", 0));

    act(() => {
      result.current[1](42);
    });

    expect(result.current[0]).toBe(42);
    expect(localStorage.getItem("count")).toBe("42");
  });

  it("should handle objects", () => {
    const { result } = renderHook(() =>
      useLocalStorage("user", { name: "Alice" }),
    );

    act(() => {
      result.current[1]({ name: "Bob" });
    });

    expect(result.current[0]).toEqual({ name: "Bob" });
    expect(JSON.parse(localStorage.getItem("user")!)).toEqual({
      name: "Bob",
    });
  });
});
```

---

## Key Takeaways

> [!tip] Summary
>
> - **`renderHook`** renders a test component that calls your hook — no manual wrapper component needed.
> - **Always wrap state updates in `act()`** to avoid React warnings and stale values.
> - Use **`rerender`** to test hooks that respond to changing props.
> - Pass a **`wrapper`** option to provide Context providers to the hook.
> - Use **`waitFor`** for async hooks that fetch data or have side effects.
> - Test hooks **independently** when they're shared across many components.
