# Memoization in React

## Overview

Memoization is a performance optimization technique that caches the results of expensive computations so they aren't recalculated on every render. React provides three primary memoization tools: `React.memo`, `useMemo`, and `useCallback`.

---

## Referential Equality — The Core Concept

In JavaScript, objects/arrays/functions are compared **by reference**, not by value:

```tsx
const a = { name: "Ali" };
const b = { name: "Ali" };
console.log(a === b); // false — different references

const c = a;
console.log(a === c); // true — same reference
```

> [!tip] Why This Matters
> React uses `Object.is()` (similar to `===`) to compare props and state. If a parent re-renders and passes a **new object/function reference** as a prop, the child will re-render even if the "value" hasn't changed.

---

## React.memo

`React.memo` is a **Higher-Order Component** that wraps a component and prevents re-renders if the props haven't changed (shallow comparison).

### Basic Usage

```tsx
import { memo } from "react";

interface UserCardProps {
  name: string;
  email: string;
}

const UserCard = memo(function UserCard({ name, email }: UserCardProps) {
  console.log("UserCard rendered");
  return (
    <div>
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
});

// Parent
function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>Count: {count}</button>
      {/* UserCard will NOT re-render when count changes */}
      <UserCard name="Ali" email="ali@example.com" />
    </div>
  );
}
```

### Custom Comparison Function

```tsx
const UserCard = memo(
  function UserCard({ user }: { user: User }) {
    return <div>{user.name}</div>;
  },
  (prevProps, nextProps) => {
    // Return true if props are "equal" (skip re-render)
    return prevProps.user.id === nextProps.user.id;
  }
);
```

> [!warning] React.memo Only Does Shallow Comparison
> If you pass objects or arrays as props, they will fail the shallow check on every render unless you memoize them in the parent.

---

## useMemo

`useMemo` **caches the result of a computation** between re-renders. It recalculates only when its dependencies change.

### Syntax

```tsx
const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```

### Example: Expensive Filtering

```tsx
function ProductList({ products, searchTerm }: Props) {
  // Without useMemo: filters on EVERY render
  // With useMemo: filters only when products or searchTerm change
  const filteredProducts = useMemo(() => {
    console.log("Filtering products...");
    return products.filter((p) =>
      p.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]);

  return (
    <ul>
      {filteredProducts.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

### Example: Preserving Referential Equality

```tsx
function Parent() {
  const [count, setCount] = useState(0);

  // Without useMemo: new object every render → child re-renders
  // With useMemo: same reference if name/age don't change
  const config = useMemo(() => ({ theme: "dark", locale: "en" }), []);

  return <ChildComponent config={config} />;
}
```

---

## useCallback

`useCallback` **caches a function definition** between re-renders. It's essentially `useMemo` for functions.

### Syntax

```tsx
const memoizedFn = useCallback(() => {
  doSomething(a, b);
}, [a, b]);

// Equivalent to:
const memoizedFn = useMemo(() => {
  return () => doSomething(a, b);
}, [a, b]);
```

### Example: Preventing Child Re-renders

```tsx
function TodoApp() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [filter, setFilter] = useState("");

  // Without useCallback: new function every render
  // TodoList (wrapped in memo) would still re-render
  const handleDelete = useCallback(
    (id: string) => {
      setTodos((prev) => prev.filter((t) => t.id !== id));
    },
    [] // No dependencies — setTodos uses updater function
  );

  const handleToggle = useCallback((id: string) => {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t))
    );
  }, []);

  return (
    <>
      <input value={filter} onChange={(e) => setFilter(e.target.value)} />
      <TodoList
        todos={todos}
        onDelete={handleDelete}
        onToggle={handleToggle}
      />
    </>
  );
}

const TodoList = memo(function TodoList({ todos, onDelete, onToggle }: Props) {
  console.log("TodoList rendered");
  return (
    <ul>
      {todos.map((t) => (
        <TodoItem key={t.id} todo={t} onDelete={onDelete} onToggle={onToggle} />
      ))}
    </ul>
  );
});
```

---

## When Memoization Helps

| Scenario | Tool |
|---|---|
| Prevent child re-render when parent state changes | `React.memo` + `useCallback` |
| Expensive computation (sorting, filtering large arrays) | `useMemo` |
| Stable reference for objects passed as props | `useMemo` |
| Stable reference for callbacks passed to memoized children | `useCallback` |
| Stable dependency for `useEffect` | `useMemo` / `useCallback` |

---

## When Memoization is Premature Optimization

> [!warning] Don't Memoize Everything
> Memoization itself has a cost: storing the cached value, comparing dependencies on every render. If the computation is cheap or the component is simple, memoization adds overhead with no benefit.

### Don't Memoize When:

1. **The component is cheap to render** — simple UI with no expensive calculations
2. **Props change on every render anyway** — memo check runs and fails every time
3. **The component has no children** — re-renders are fast
4. **Primitives only** — strings/numbers already pass shallow equality

### Anti-Patterns

```tsx
// ❌ BAD: Memoizing a primitive — useless
const name = useMemo(() => "Ali", []);

// ❌ BAD: Dependencies change every render — useless
const filtered = useMemo(() => items.filter(fn), [items, fn]);
// If `items` or `fn` are new references every render, this never caches

// ❌ BAD: Memoizing cheap operations
const doubled = useMemo(() => count * 2, [count]);

// ❌ BAD: useCallback without memo on the child
const handleClick = useCallback(() => {
  console.log("clicked");
}, []);
// If <Child> is NOT wrapped in memo, this does nothing useful
```

---

## The Memoization Checklist

```
Before adding React.memo / useMemo / useCallback, ask:

1. Is there an actual performance problem? (Profile first!)
2. Is the computation expensive OR is the child expensive to render?
3. Do the dependencies remain stable between renders?
4. Is the child wrapped in React.memo? (for useCallback to matter)
```

---

## Summary

| Tool | What It Caches | Use For |
|---|---|---|
| `React.memo` | Component render output | Skipping re-renders when props haven't changed |
| `useMemo` | Computed value | Expensive computations, stable object references |
| `useCallback` | Function reference | Stable callbacks for memoized children, effect deps |

> [!tip] Key Takeaway
> Memoization is a **targeted tool**, not a default. Profile first, identify bottlenecks, then apply memoization where it makes a measurable difference. The React Compiler (React 19+) will eventually automate much of this.
