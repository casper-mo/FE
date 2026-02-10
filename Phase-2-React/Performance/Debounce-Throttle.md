# Debouncing and Throttling in React

## Overview

Debouncing and throttling are techniques to **limit how often a function executes** in response to rapid, repeated events (typing, scrolling, resizing, etc.). They're essential for performance in React apps.

---

## Debounce vs Throttle — The Difference

### Debounce

**Delays execution** until the user **stops** triggering the event for a specified period.

```
User types: a...b...c...d...e (each 100ms apart)
Debounce 300ms: -------- fires once after user stops (with "abcde")
```

Use cases: **Search input**, form validation, API calls, window resize handler

### Throttle

**Limits execution** to at most **once per interval**, regardless of how many times the event fires.

```
User scrolls continuously for 2 seconds
Throttle 300ms: fires at 0ms, 300ms, 600ms, 900ms, 1200ms, 1500ms, 1800ms
```

Use cases: **Scroll handlers**, mouse move, drag events, rate-limiting API calls

> [!tip] Quick Rule
> - **Debounce**: "Wait until they're done" → search input, form validation
> - **Throttle**: "Do it at most every X ms" → scroll, resize, mousemove

---

## Implementing Debounce with useRef

### Custom `useDebounce` Hook

```tsx
import { useRef, useCallback, useEffect } from "react";

function useDebounce<T extends (...args: any[]) => any>(
  callback: T,
  delay: number
): T {
  const timeoutRef = useRef<ReturnType<typeof setTimeout> | null>(null);
  const callbackRef = useRef(callback);

  // Update the callback ref when it changes
  useEffect(() => {
    callbackRef.current = callback;
  }, [callback]);

  // Cleanup on unmount
  useEffect(() => {
    return () => {
      if (timeoutRef.current) {
        clearTimeout(timeoutRef.current);
      }
    };
  }, []);

  const debouncedFn = useCallback(
    (...args: Parameters<T>) => {
      if (timeoutRef.current) {
        clearTimeout(timeoutRef.current);
      }

      timeoutRef.current = setTimeout(() => {
        callbackRef.current(...args);
      }, delay);
    },
    [delay]
  ) as T;

  return debouncedFn;
}
```

### Usage: Search Input

```tsx
function SearchBar() {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState<SearchResult[]>([]);

  const searchAPI = useDebounce(async (searchTerm: string) => {
    if (!searchTerm.trim()) {
      setResults([]);
      return;
    }
    const res = await fetch(`/api/search?q=${encodeURIComponent(searchTerm)}`);
    const data = await res.json();
    setResults(data);
  }, 300);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;
    setQuery(value);
    searchAPI(value);
  };

  return (
    <div>
      <input
        type="text"
        value={query}
        onChange={handleChange}
        placeholder="Search..."
      />
      <ul>
        {results.map((r) => (
          <li key={r.id}>{r.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Debounced Value Hook

Sometimes you want to debounce a **value** rather than a **function**:

```tsx
import { useState, useEffect } from "react";

function useDebouncedValue<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

### Usage

```tsx
function SearchPage() {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebouncedValue(query, 300);

  // Fetch only when debouncedQuery changes
  const { data } = useQuery({
    queryKey: ["search", debouncedQuery],
    queryFn: () => searchAPI(debouncedQuery),
    enabled: debouncedQuery.length > 0,
  });

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />
      <ResultsList results={data} />
    </div>
  );
}
```

> [!tip] useDebouncedValue vs useDebounce
> - `useDebouncedValue` — debounces a **state value**, integrates well with TanStack Query
> - `useDebounce` — debounces a **function call**, more flexible for imperative actions

---

## Implementing Throttle with useRef

### Custom `useThrottle` Hook

```tsx
import { useRef, useCallback, useEffect } from "react";

function useThrottle<T extends (...args: any[]) => any>(
  callback: T,
  delay: number
): T {
  const lastCallRef = useRef<number>(0);
  const timeoutRef = useRef<ReturnType<typeof setTimeout> | null>(null);
  const callbackRef = useRef(callback);

  useEffect(() => {
    callbackRef.current = callback;
  }, [callback]);

  useEffect(() => {
    return () => {
      if (timeoutRef.current) {
        clearTimeout(timeoutRef.current);
      }
    };
  }, []);

  const throttledFn = useCallback(
    (...args: Parameters<T>) => {
      const now = Date.now();
      const timeSinceLastCall = now - lastCallRef.current;

      if (timeSinceLastCall >= delay) {
        lastCallRef.current = now;
        callbackRef.current(...args);
      } else {
        // Schedule trailing call
        if (timeoutRef.current) {
          clearTimeout(timeoutRef.current);
        }
        timeoutRef.current = setTimeout(() => {
          lastCallRef.current = Date.now();
          callbackRef.current(...args);
        }, delay - timeSinceLastCall);
      }
    },
    [delay]
  ) as T;

  return throttledFn;
}
```

### Usage: Scroll Position Tracking

```tsx
function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);

  const handleScroll = useThrottle(() => {
    setScrollY(window.scrollY);
  }, 100);

  useEffect(() => {
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, [handleScroll]);

  return (
    <div className="scroll-indicator">
      Scroll position: {scrollY}px
    </div>
  );
}
```

---

## Using Lodash Debounce/Throttle

For production apps, lodash's implementations are battle-tested:

```bash
npm install lodash
npm install -D @types/lodash
# Or just the specific functions:
npm install lodash.debounce lodash.throttle
```

### With useRef (Correct Approach)

```tsx
import debounce from "lodash.debounce";
import { useMemo, useEffect } from "react";

function SearchBar() {
  const [query, setQuery] = useState("");

  // Create debounced function once with useMemo
  const debouncedSearch = useMemo(
    () =>
      debounce((term: string) => {
        // API call
        fetch(`/api/search?q=${term}`);
      }, 300),
    []
  );

  // Cleanup on unmount
  useEffect(() => {
    return () => {
      debouncedSearch.cancel();
    };
  }, [debouncedSearch]);

  return (
    <input
      value={query}
      onChange={(e) => {
        setQuery(e.target.value);
        debouncedSearch(e.target.value);
      }}
    />
  );
}
```

> [!warning] Common Mistake
> Don't create the debounced function inside the render body without `useMemo` or `useRef`. A new debounced function is created every render, defeating the purpose entirely.

```tsx
// ❌ WRONG — new debounced function every render
function Bad() {
  const debouncedFn = debounce(() => {/* ... */}, 300);
  return <input onChange={debouncedFn} />;
}

// ✅ CORRECT — stable reference
function Good() {
  const debouncedFn = useMemo(
    () => debounce(() => {/* ... */}, 300),
    []
  );
  return <input onChange={debouncedFn} />;
}
```

---

## Full Example: Autocomplete Search

```tsx
import { useState, useMemo, useEffect } from "react";
import debounce from "lodash.debounce";

interface Suggestion {
  id: string;
  label: string;
}

function Autocomplete() {
  const [query, setQuery] = useState("");
  const [suggestions, setSuggestions] = useState<Suggestion[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [isOpen, setIsOpen] = useState(false);

  const fetchSuggestions = useMemo(
    () =>
      debounce(async (searchTerm: string) => {
        if (searchTerm.length < 2) {
          setSuggestions([]);
          setIsOpen(false);
          return;
        }

        setIsLoading(true);
        try {
          const res = await fetch(`/api/suggest?q=${searchTerm}`);
          const data = await res.json();
          setSuggestions(data);
          setIsOpen(true);
        } catch (error) {
          console.error("Search failed:", error);
        } finally {
          setIsLoading(false);
        }
      }, 300),
    []
  );

  useEffect(() => {
    return () => fetchSuggestions.cancel();
  }, [fetchSuggestions]);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;
    setQuery(value);
    fetchSuggestions(value);
  };

  const handleSelect = (suggestion: Suggestion) => {
    setQuery(suggestion.label);
    setIsOpen(false);
    fetchSuggestions.cancel();
  };

  return (
    <div className="autocomplete">
      <input
        value={query}
        onChange={handleChange}
        placeholder="Search..."
      />
      {isLoading && <span className="spinner" />}
      {isOpen && suggestions.length > 0 && (
        <ul className="suggestions">
          {suggestions.map((s) => (
            <li key={s.id} onClick={() => handleSelect(s)}>
              {s.label}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

---

## Key Takeaways

| Technique | When to Use | Delay |
|---|---|---|
| **Debounce** | User stops interacting (search, validation) | 200-500ms |
| **Throttle** | Continuous events (scroll, resize, drag) | 50-200ms |

1. Always use `useRef` or `useMemo` to keep a **stable reference** to the debounced/throttled function
2. **Cancel** on unmount to prevent state updates on unmounted components
3. `useDebouncedValue` integrates cleanly with TanStack Query and other hooks
4. For production, lodash `debounce` and `throttle` are reliable and well-tested
5. Consider `useDeferredValue` (React 18+) as a React-native alternative to debouncing for render performance
