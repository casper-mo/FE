# React Strict Mode & Double-Rendering

`<StrictMode>` is a development tool that helps you find common bugs early. It does **nothing** in production — it only adds extra checks and warnings during development.

---

## What Is Strict Mode?

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

You can also wrap specific parts of your app:

```jsx
function App() {
  return (
    <div>
      <Header /> {/* Not in strict mode */}
      <StrictMode>
        <MainContent /> {/* In strict mode */}
        <Sidebar />     {/* In strict mode */}
      </StrictMode>
      <Footer /> {/* Not in strict mode */}
    </div>
  );
}
```

---

## What Strict Mode Does

Strict Mode enables **three** categories of development-only checks:

### 1. Double-Invocation of Render Functions

React calls your component function **twice** on every render to detect impure renders.

```jsx
function Counter() {
  console.log('Render'); // You'll see this TWICE in dev mode

  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

// Console output (dev mode):
// Render
// Render  ← second call to detect impurities
```

### 2. Double-Invocation of Effects

React runs setup + cleanup + setup for effects to verify they are properly cleaned up.

```jsx
function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();
    console.log(`Connected to ${roomId}`);

    return () => {
      connection.disconnect();
      console.log(`Disconnected from ${roomId}`);
    };
  }, [roomId]);

  return <h1>Room: {roomId}</h1>;
}

// Console output on mount (dev mode with StrictMode):
// Connected to general       ← first setup
// Disconnected from general  ← cleanup
// Connected to general       ← second setup
```

### 3. Double-Invocation of State Initializers and Reducers

```jsx
function App() {
  const [items, setItems] = useState(() => {
    console.log('Initializing state'); // Logged TWICE in dev
    return [];
  });

  const [state, dispatch] = useReducer((state, action) => {
    console.log('Reducer called'); // Logged TWICE in dev
    return { ...state, ...action };
  }, {});

  return <div>{/* ... */}</div>;
}
```

---

## Why Double-Rendering Exists

The purpose is to **detect impure components** — components that produce different results when called with the same inputs.

### Catching Impure Renders

```jsx
// ❌ Impure — mutates external variable during render
let globalCounter = 0;

function BadComponent() {
  globalCounter++; // Side effect during render!
  return <p>Rendered {globalCounter} times</p>;
}

// Without StrictMode: displays "1" → looks correct
// With StrictMode: displays "2" → reveals the bug!
// The double render exposes that globalCounter is being mutated during render.
```

```jsx
// ✅ Pure — same input always produces same output
function GoodComponent() {
  const renderCount = useRef(0);
  renderCount.current++; // Ref mutation is fine — doesn't affect render output

  return <p>Component rendered</p>;
}
```

### Catching Missing Cleanup in Effects

```jsx
// ❌ Bug: missing cleanup — StrictMode reveals the leak
function BadTimer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setCount((c) => c + 1);
    }, 1000);
    // Missing: return () => clearInterval(id);
  }, []);

  return <p>{count}</p>;
}

// With StrictMode:
// 1. Effect runs → interval starts
// 2. Effect cleaned up → (nothing happens because no cleanup!)
// 3. Effect runs again → SECOND interval starts
// Now count increments at 2x speed — bug revealed!
```

```jsx
// ✅ Correct: proper cleanup
function GoodTimer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setCount((c) => c + 1);
    }, 1000);
    return () => clearInterval(id); // ← cleanup
  }, []);

  return <p>{count}</p>;
}

// With StrictMode:
// 1. Effect runs → interval starts
// 2. Cleanup runs → interval cleared ✅
// 3. Effect runs again → new interval starts
// Count increments at normal speed — correct!
```

---

## What Gets Double-Invoked (Summary)

| What                          | Double-invoked in dev? | Why                              |
| ----------------------------- | ---------------------- | -------------------------------- |
| Component function (render)   | ✅ Yes                 | Detect impure renders            |
| `useState` initializer        | ✅ Yes                 | Detect side effects in init      |
| `useReducer` reducer          | ✅ Yes                 | Detect impure reducers           |
| `useMemo` / `useCallback`     | ✅ Yes                 | Detect impure computations       |
| `useEffect` setup + cleanup   | ✅ Yes                 | Detect missing/broken cleanup    |
| `useLayoutEffect`             | ✅ Yes                 | Same as useEffect                |
| Event handlers                | ❌ No                  | Not called during render         |
| `useRef` initial value        | ❌ No                  | Just stores a value              |

---

## How to Handle Double-Rendering

The golden rule: **make your components and effects idempotent** — running them twice should produce the same result as running them once.

### Effects Should Be Idempotent

```jsx
// ✅ Idempotent — connecting twice and disconnecting once leaves one connection
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);

// ✅ Idempotent — adding and removing the same listener is safe
useEffect(() => {
  const handler = () => console.log('scrolled');
  window.addEventListener('scroll', handler);
  return () => window.removeEventListener('scroll', handler);
}, []);
```

### Avoid Side Effects During Render

```jsx
// ❌ Side effect during render
function Bad() {
  document.title = 'Bad Component'; // Runs during render!
  return <div />;
}

// ✅ Side effect in an effect
function Good() {
  useEffect(() => {
    document.title = 'Good Component';
  });
  return <div />;
}
```

### One-Time Initialization

```jsx
// ❌ Problem: runs twice in StrictMode
useEffect(() => {
  analytics.pageView('/home'); // Sends TWO analytics events in dev
}, []);

// ✅ Solution 1: Use a ref to track if it already ran
function Page() {
  const initialized = useRef(false);

  useEffect(() => {
    if (initialized.current) return;
    initialized.current = true;
    analytics.pageView('/home'); // Runs only once even in StrictMode
  }, []);
}

// ✅ Solution 2: Accept the double-fire in development
// Analytics events in dev don't matter — production only fires once.
// This is often the simplest approach.
```

---

## Strict Mode in React 18 vs 19

### React 18

- Double-invokes render functions, effects, state initializers.
- Console logs from double renders are **dimmed** (grayed out) in React DevTools.

### React 19

- Same double-invocation behavior.
- Additionally helps detect issues with the new `use()` hook and server components.
- Better console log handling — second render's logs are even more clearly marked.

---

## Debugging with Strict Mode

### "My useEffect runs twice!"

This is the #1 question from developers encountering StrictMode. The answer:

1. **It's intentional** — only happens in development.
2. **Your effect has a bug** if running twice causes issues.
3. **Fix the cleanup function** — make setup + cleanup + setup work correctly.
4. **Production runs effects once** — no performance concern.

### Silencing Console Logs (Not Recommended)

```jsx
// Some developers try to silence the "double logs" — DON'T.
// The double logging is telling you something important.
// Instead, fix the root cause: make your code idempotent.
```

### Verifying Production Behavior

```bash
# Build and serve production to confirm single execution
npm run build
npx serve -s build
# Effects will run once, render functions called once
```

---

## Common Pitfalls Strict Mode Catches

### 1. Stale Closures

```jsx
// Bug revealed by double-rendering
function SearchResults() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  useEffect(() => {
    // ❌ Without cleanup, two fetches race
    fetch(`/api/search?q=${query}`)
      .then((r) => r.json())
      .then(setResults);
  }, [query]);

  // ✅ With cleanup, the first fetch is properly cancelled
  useEffect(() => {
    const controller = new AbortController();
    fetch(`/api/search?q=${query}`, { signal: controller.signal })
      .then((r) => r.json())
      .then(setResults)
      .catch((e) => {
        if (e.name !== 'AbortError') throw e;
      });
    return () => controller.abort();
  }, [query]);
}
```

### 2. External Store Subscriptions

```jsx
// ❌ Leaks subscriptions without cleanup
useEffect(() => {
  store.subscribe(handleChange);
}, []);

// ✅ StrictMode reveals the leak — fix with cleanup
useEffect(() => {
  const unsubscribe = store.subscribe(handleChange);
  return () => unsubscribe();
}, []);
```

### 3. DOM Mutations

```jsx
// ❌ Appends a child twice
useEffect(() => {
  const node = document.createElement('div');
  document.body.appendChild(node);
}, []);

// ✅ Cleanup removes it
useEffect(() => {
  const node = document.createElement('div');
  document.body.appendChild(node);
  return () => document.body.removeChild(node);
}, []);
```

---

## Should You Use Strict Mode?

**Yes, always.** There's no downside:

- Zero impact on production bundle and performance.
- Catches real bugs before they reach users.
- Prepares your code for concurrent features.
- The React team recommends it for all applications.

> [!tip] If adding StrictMode to an existing app breaks things, those things were already broken — StrictMode just made the bugs visible.

---

## Key Takeaways

- `<StrictMode>` is a **development-only** tool — zero production impact.
- It double-invokes renders, effects, and state initializers to **detect impurities**.
- If double-rendering breaks your app, your app has a bug (missing cleanup, side effects in render, etc.).
- Make effects **idempotent**: setup → cleanup → setup should equal a single setup.
- Don't fight StrictMode by adding guards — fix the root cause.
- Always use it. It catches bugs early and prepares code for concurrent React.
