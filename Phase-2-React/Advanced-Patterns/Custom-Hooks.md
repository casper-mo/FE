# Custom Hooks — Abstraction and Reuse

## Overview

Custom hooks are functions that start with `use` and call other hooks. They let you **extract and reuse stateful logic** between components without changing the component hierarchy.

---

## Building Custom Hooks

### Rules and Conventions

1. **Name must start with `use`** — `useLocalStorage`, `useFetch`, `useDebounce`
2. **Can call other hooks** — `useState`, `useEffect`, `useContext`, other custom hooks
3. **Follow Rules of Hooks** — only call at the top level, not in conditions/loops
4. **Each call gets its own state** — two components using `useCounter()` have independent state

```tsx
// ✅ Valid custom hook
function useCounter(initial = 0) {
  const [count, setCount] = useState(initial);
  const increment = useCallback(() => setCount((c) => c + 1), []);
  const decrement = useCallback(() => setCount((c) => c - 1), []);
  const reset = useCallback(() => setCount(initial), [initial]);
  return { count, increment, decrement, reset };
}

// Usage — each component gets its own counter
function ComponentA() {
  const { count, increment } = useCounter(0);
  return <button onClick={increment}>A: {count}</button>;
}

function ComponentB() {
  const { count, increment } = useCounter(10);
  return <button onClick={increment}>B: {count}</button>;
}
```

---

## Example: `useLocalStorage`

Persist state to localStorage with automatic serialization:

```tsx
import { useState, useEffect, useCallback } from "react";

function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T | ((prev: T) => T)) => void, () => void] {
  // Initialize from localStorage or use initial value
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? (JSON.parse(item) as T) : initialValue;
    } catch (error) {
      console.warn(`Error reading localStorage key "${key}":`, error);
      return initialValue;
    }
  });

  // Update localStorage when value changes
  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(storedValue));
    } catch (error) {
      console.warn(`Error setting localStorage key "${key}":`, error);
    }
  }, [key, storedValue]);

  // Remove from localStorage
  const remove = useCallback(() => {
    setStoredValue(initialValue);
    window.localStorage.removeItem(key);
  }, [key, initialValue]);

  return [storedValue, setStoredValue, remove];
}
```

### Usage

```tsx
function SettingsPage() {
  const [theme, setTheme] = useLocalStorage("theme", "light");
  const [fontSize, setFontSize] = useLocalStorage("fontSize", 16);

  return (
    <div>
      <select value={theme} onChange={(e) => setTheme(e.target.value)}>
        <option value="light">Light</option>
        <option value="dark">Dark</option>
      </select>

      <input
        type="range"
        min={12}
        max={24}
        value={fontSize}
        onChange={(e) => setFontSize(Number(e.target.value))}
      />
    </div>
  );
}
```

---

## Example: `useFetch`

A generic data fetching hook:

```tsx
interface UseFetchResult<T> {
  data: T | null;
  error: Error | null;
  isLoading: boolean;
  refetch: () => void;
}

function useFetch<T>(url: string, options?: RequestInit): UseFetchResult<T> {
  const [data, setData] = useState<T | null>(null);
  const [error, setError] = useState<Error | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  const fetchData = useCallback(async () => {
    setIsLoading(true);
    setError(null);

    try {
      const response = await fetch(url, options);
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }
      const json = await response.json();
      setData(json);
    } catch (err) {
      setError(err instanceof Error ? err : new Error("Unknown error"));
    } finally {
      setIsLoading(false);
    }
  }, [url, options]);

  useEffect(() => {
    const controller = new AbortController();

    fetchData();

    return () => controller.abort();
  }, [fetchData]);

  return { data, error, isLoading, refetch: fetchData };
}
```

### Usage

```tsx
function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading, error, refetch } = useFetch<User>(
    `/api/users/${userId}`
  );

  if (isLoading) return <Skeleton />;
  if (error) return <ErrorDisplay error={error} onRetry={refetch} />;
  if (!user) return null;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

> [!tip] For Production, Use TanStack Query
> `useFetch` is great for learning, but for production apps, use **TanStack Query** (React Query). It handles caching, deduplication, background refetching, pagination, optimistic updates, and much more.

---

## Example: `useMediaQuery`

Respond to CSS media queries in JavaScript:

```tsx
function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(() => {
    if (typeof window !== "undefined") {
      return window.matchMedia(query).matches;
    }
    return false;
  });

  useEffect(() => {
    const media = window.matchMedia(query);
    const listener = (event: MediaQueryListEvent) => {
      setMatches(event.matches);
    };

    // Set initial value
    setMatches(media.matches);

    media.addEventListener("change", listener);
    return () => media.removeEventListener("change", listener);
  }, [query]);

  return matches;
}
```

### Usage

```tsx
function Navigation() {
  const isMobile = useMediaQuery("(max-width: 768px)");
  const prefersReducedMotion = useMediaQuery("(prefers-reduced-motion: reduce)");
  const isDarkMode = useMediaQuery("(prefers-color-scheme: dark)");

  return isMobile ? <MobileNav /> : <DesktopNav />;
}
```

---

## Example: `useClickOutside`

Detect clicks outside of an element (for dropdowns, modals):

```tsx
function useClickOutside<T extends HTMLElement>(
  handler: () => void
): React.RefObject<T | null> {
  const ref = useRef<T | null>(null);

  useEffect(() => {
    const listener = (event: MouseEvent | TouchEvent) => {
      const el = ref.current;
      if (!el || el.contains(event.target as Node)) {
        return;
      }
      handler();
    };

    document.addEventListener("mousedown", listener);
    document.addEventListener("touchstart", listener);

    return () => {
      document.removeEventListener("mousedown", listener);
      document.removeEventListener("touchstart", listener);
    };
  }, [handler]);

  return ref;
}
```

### Usage

```tsx
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  const dropdownRef = useClickOutside<HTMLDivElement>(() => setIsOpen(false));

  return (
    <div ref={dropdownRef}>
      <button onClick={() => setIsOpen((o) => !o)}>Menu ▼</button>
      {isOpen && (
        <ul className="dropdown-menu">
          <li>Option 1</li>
          <li>Option 2</li>
          <li>Option 3</li>
        </ul>
      )}
    </div>
  );
}
```

---

## Example: `useToggle`

Simple boolean state toggle:

```tsx
function useToggle(initialValue = false): [boolean, () => void] {
  const [value, setValue] = useState(initialValue);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle];
}

// Usage
function Component() {
  const [isVisible, toggleVisible] = useToggle(false);
  return (
    <>
      <button onClick={toggleVisible}>Toggle</button>
      {isVisible && <Panel />}
    </>
  );
}
```

---

## Example: `usePrevious`

Track the previous value of a variable:

```tsx
function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);

  useEffect(() => {
    ref.current = value;
  }, [value]);

  return ref.current;
}

// Usage
function Counter() {
  const [count, setCount] = useState(0);
  const previousCount = usePrevious(count);

  return (
    <div>
      <p>Current: {count}</p>
      <p>Previous: {previousCount}</p>
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
    </div>
  );
}
```

---

## Composing Hooks

Custom hooks can call other custom hooks, building layers of abstraction:

```tsx
function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

// Composes useFetch + useDebounce
function useSearch(query: string) {
  const debouncedQuery = useDebounce(query, 300);
  const { data, isLoading, error } = useFetch<SearchResult[]>(
    debouncedQuery ? `/api/search?q=${debouncedQuery}` : ""
  );

  return {
    results: data ?? [],
    isSearching: isLoading,
    error,
  };
}

// Usage — clean and simple
function SearchPage() {
  const [query, setQuery] = useState("");
  const { results, isSearching } = useSearch(query);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      {isSearching ? <Spinner /> : <ResultList results={results} />}
    </div>
  );
}
```

---

## Testing Custom Hooks

Use `@testing-library/react`'s `renderHook`:

```tsx
import { renderHook, act } from "@testing-library/react";
import { useCounter } from "./useCounter";

describe("useCounter", () => {
  it("starts with initial value", () => {
    const { result } = renderHook(() => useCounter(5));
    expect(result.current.count).toBe(5);
  });

  it("increments", () => {
    const { result } = renderHook(() => useCounter(0));

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });

  it("resets to initial value", () => {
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

### Testing Async Hooks

```tsx
import { renderHook, waitFor } from "@testing-library/react";
import { useFetch } from "./useFetch";

// Mock fetch
global.fetch = vi.fn();

describe("useFetch", () => {
  it("fetches data successfully", async () => {
    const mockData = { name: "Ali" };
    (fetch as vi.Mock).mockResolvedValueOnce({
      ok: true,
      json: () => Promise.resolve(mockData),
    });

    const { result } = renderHook(() => useFetch("/api/user"));

    // Initially loading
    expect(result.current.isLoading).toBe(true);

    await waitFor(() => {
      expect(result.current.isLoading).toBe(false);
    });

    expect(result.current.data).toEqual(mockData);
    expect(result.current.error).toBeNull();
  });
});
```

---

## Key Takeaways

1. Custom hooks **extract and reuse** stateful logic — name them `use*`
2. Each hook call gets **its own state** — no shared state between components
3. Build **small, focused** hooks and **compose** them for complex behavior
4. Common hooks: `useLocalStorage`, `useFetch`, `useMediaQuery`, `useClickOutside`, `useDebounce`
5. Test with `renderHook` from `@testing-library/react`
6. For data fetching in production, prefer **TanStack Query** over custom `useFetch`
7. Hooks compose **flatly** — no nesting like HOCs

> [!tip] Hook Libraries
> Before building your own, check if a library already provides it:
> - **usehooks-ts** — TypeScript-ready collection
> - **ahooks** — comprehensive hook library
> - **react-use** — large collection of community hooks
