# Component Lifecycle (Functional Components)

Even though functional components don't have explicit lifecycle methods like classes, they still go through the same phases: **Mount**, **Update**, and **Unmount**. The `useEffect` hook is the primary tool for hooking into these phases.

---

## The Three Phases

```
┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│   MOUNT     │ ──▶ │   UPDATE    │ ──▶ │   UNMOUNT    │
│ (initial    │     │ (re-render  │     │ (removed     │
│  render)    │     │  on change) │     │  from DOM)   │
└─────────────┘     └─────────────┘     └──────────────┘
```

---

## 1. Mounting Phase

The component is rendered for the first time and inserted into the DOM.

### What Happens During Mount

1. Component function executes.
2. React creates the VDOM and commits it to the real DOM.
3. `useLayoutEffect` fires (synchronously, before paint).
4. Browser paints.
5. `useEffect` fires (asynchronously, after paint).

### useEffect with Empty Dependency Array = componentDidMount

```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  // Runs ONCE after the component mounts
  useEffect(() => {
    console.log('Component mounted!');

    async function fetchUser() {
      const res = await fetch(`/api/users/${userId}`);
      const data = await res.json();
      setUser(data);
      setLoading(false);
    }

    fetchUser();
  }, []); // ← empty deps = mount only

  if (loading) return <p>Loading...</p>;
  return <h1>{user.name}</h1>;
}
```

> [!warning] If `userId` can change, the empty dependency array is a bug — see the Update phase.

### Lazy Initialization of State

State initializers run only on mount:

```jsx
// ❌ Runs expensive computation on EVERY render
const [data, setData] = useState(parseExpensiveData(raw));

// ✅ Runs expensive computation only on MOUNT
const [data, setData] = useState(() => parseExpensiveData(raw));
```

---

## 2. Updating Phase

A component re-renders when:

- Its **state** changes (`setState`).
- Its **parent re-renders** (new props).
- A **context** it consumes changes.

### useEffect with Dependencies = componentDidUpdate (conditionally)

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  // Runs on mount AND whenever userId changes
  useEffect(() => {
    let cancelled = false;

    async function fetchUser() {
      const res = await fetch(`/api/users/${userId}`);
      const data = await res.json();
      if (!cancelled) {
        setUser(data);
      }
    }

    fetchUser();

    // Cleanup: runs before the NEXT effect execution and on unmount
    return () => {
      cancelled = true;
    };
  }, [userId]); // ← effect re-runs when userId changes

  return user ? <h1>{user.name}</h1> : <p>Loading...</p>;
}
```

### useEffect without Dependencies = runs after EVERY render

```jsx
useEffect(() => {
  console.log('Runs after every render');
  document.title = `Count: ${count}`;
});
// ← no dependency array = run on every render
```

> [!caution] Avoid effects without a dependency array unless you truly need to run something after every render. It's a common source of performance issues.

---

## 3. Unmounting Phase

The component is removed from the DOM. Cleanup functions inside `useEffect` run during this phase.

### Cleanup Function = componentWillUnmount

```jsx
function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();

    // This cleanup function runs:
    // 1. Before the effect re-runs (if roomId changes)
    // 2. When the component unmounts
    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return <h1>Chat Room: {roomId}</h1>;
}
```

### Common Cleanup Patterns

```jsx
// Event listeners
useEffect(() => {
  const handler = (e) => console.log(e.key);
  window.addEventListener('keydown', handler);
  return () => window.removeEventListener('keydown', handler);
}, []);

// Timers
useEffect(() => {
  const id = setInterval(() => {
    setSeconds((s) => s + 1);
  }, 1000);
  return () => clearInterval(id);
}, []);

// Subscriptions
useEffect(() => {
  const unsubscribe = store.subscribe(() => {
    setSnapshot(store.getState());
  });
  return () => unsubscribe();
}, []);

// AbortController for fetch
useEffect(() => {
  const controller = new AbortController();

  fetch('/api/data', { signal: controller.signal })
    .then((res) => res.json())
    .then(setData)
    .catch((err) => {
      if (err.name !== 'AbortError') throw err;
    });

  return () => controller.abort();
}, []);
```

---

## Comparison: Class Lifecycle vs Hooks

| Class Lifecycle Method       | Hooks Equivalent                          |
| ---------------------------- | ----------------------------------------- |
| `constructor`                | `useState` initializer / function body    |
| `componentDidMount`          | `useEffect(() => {}, [])`                 |
| `componentDidUpdate`         | `useEffect(() => {}, [deps])`             |
| `componentWillUnmount`       | `useEffect(() => { return cleanup }, [])` |
| `shouldComponentUpdate`      | `React.memo` / `useMemo`                  |
| `getDerivedStateFromProps`   | Update state during render (rare)         |
| `getSnapshotBeforeUpdate`    | `useLayoutEffect` (approximate)           |
| `componentDidCatch`          | No hook equivalent — use Error Boundaries (class) |

---

## useLayoutEffect vs useEffect

```
Render → DOM mutation → useLayoutEffect → Browser Paint → useEffect
```

| Feature            | `useEffect`              | `useLayoutEffect`                |
| ------------------ | ------------------------ | -------------------------------- |
| When it fires      | After paint (async)      | Before paint (sync)              |
| Blocks painting?   | No                       | Yes                              |
| Use case           | Data fetching, analytics | DOM measurements, scroll restore |

```jsx
function Tooltip({ targetRef }) {
  const [position, setPosition] = useState({ top: 0, left: 0 });

  // useLayoutEffect to measure DOM BEFORE the browser paints
  // Prevents a visual "flash" of the tooltip at the wrong position
  useLayoutEffect(() => {
    const rect = targetRef.current.getBoundingClientRect();
    setPosition({ top: rect.bottom, left: rect.left });
  }, [targetRef]);

  return (
    <div style={{ position: 'absolute', ...position }}>
      Tooltip content
    </div>
  );
}
```

---

## Effect Execution Timeline

```jsx
function Example() {
  console.log('1. Render'); // Runs first (during render)

  useEffect(() => {
    console.log('3. useEffect'); // Runs after paint
    return () => {
      console.log('4. useEffect cleanup'); // Runs before next effect or unmount
    };
  });

  useLayoutEffect(() => {
    console.log('2. useLayoutEffect'); // Runs before paint
  });

  return <div>Hello</div>;
}

// Mount output:
// 1. Render
// 2. useLayoutEffect
// 3. useEffect

// Update output:
// 1. Render
// useLayoutEffect cleanup (if any)
// 2. useLayoutEffect
// 4. useEffect cleanup
// 3. useEffect
```

---

## Common Patterns

### Fetch Data on Mount with Loading & Error States

```jsx
function DataFetcher({ url }) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    setError(null);

    fetch(url, { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((json) => {
        setData(json);
        setLoading(false);
      })
      .catch((err) => {
        if (err.name !== 'AbortError') {
          setError(err.message);
          setLoading(false);
        }
      });

    return () => controller.abort();
  }, [url]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  return <pre>{JSON.stringify(data, null, 2)}</pre>;
}
```

### Sync External State

```jsx
function WindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };

    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return (
    <p>
      {size.width} x {size.height}
    </p>
  );
}
```

---

## Key Takeaways

- Functional components have **mount**, **update**, and **unmount** phases — expressed through `useEffect`.
- `useEffect(() => {}, [])` → mount only.
- `useEffect(() => {}, [dep])` → mount + re-run when `dep` changes.
- `useEffect(() => {})` → runs after every render.
- **Always return cleanup functions** for subscriptions, timers, and event listeners.
- Use `useLayoutEffect` only when you need to measure/mutate the DOM before the browser paints.
- Effects run **after** render and paint — they don't block the UI.
- Cleanup runs **before** the next effect execution and on unmount.
