# useState

> React's fundamental state primitive. Understanding its nuances is critical for writing performant, bug-free components.

---

## Basic Usage

```tsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

- `useState` returns a **tuple**: `[currentValue, setterFunction]`
- The initial value is only used on the **first render**
- Calling the setter triggers a **re-render**

---

## Lazy Initialization

When the initial state requires an expensive computation, pass a **function** instead of a value:

```tsx
// ❌ Bad — expensiveComputation runs on EVERY render
const [data, setData] = useState(expensiveComputation());

// ✅ Good — expensiveComputation runs only on FIRST render
const [data, setData] = useState(() => expensiveComputation());
```

### Real-World Example

```tsx
function TodoApp() {
  // Read from localStorage only once
  const [todos, setTodos] = useState(() => {
    const saved = localStorage.getItem('todos');
    return saved ? JSON.parse(saved) : [];
  });

  return <TodoList todos={todos} />;
}
```

> [!tip] Lazy initialization is useful when:
> - Reading from `localStorage` or `sessionStorage`
> - Parsing large JSON
> - Computing derived initial values from props
> - Any computation you wouldn't want to repeat on every render

---

## Functional Updates

### The Problem with Direct Updates

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleTripleIncrement = () => {
    // ❌ All three calls use the SAME stale `count` value
    setCount(count + 1); // 0 + 1 = 1
    setCount(count + 1); // 0 + 1 = 1
    setCount(count + 1); // 0 + 1 = 1
    // Result: count = 1, NOT 3
  };

  return <button onClick={handleTripleIncrement}>{count}</button>;
}
```

### The Fix: Functional Updates

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleTripleIncrement = () => {
    // ✅ Each call receives the LATEST pending state
    setCount(prev => prev + 1); // 0 + 1 = 1
    setCount(prev => prev + 1); // 1 + 1 = 2
    setCount(prev => prev + 1); // 2 + 1 = 3
    // Result: count = 3 ✅
  };

  return <button onClick={handleTripleIncrement}>{count}</button>;
}
```

> [!important] Rule of Thumb
> Use **functional updates** (`setX(prev => ...)`) whenever the new state depends on the previous state. Use **direct updates** (`setX(newValue)`) when the new state is independent of the old.

---

## Automatic Batching (React 18+)

React 18 introduced **automatic batching** — multiple state updates in the same event are grouped into a single re-render.

```tsx
function UserProfile() {
  const [name, setName] = useState('');
  const [age, setAge] = useState(0);
  const [loading, setLoading] = useState(false);

  const fetchUser = async () => {
    setLoading(true);

    const user = await fetch('/api/user').then(r => r.json());

    // React 18+: These are batched into ONE re-render
    setName(user.name);
    setAge(user.age);
    setLoading(false);
    // Only 1 re-render happens here ✅
  };

  return <div>{loading ? 'Loading...' : `${name}, ${age}`}</div>;
}
```

### Before React 18

```tsx
// In React 17, updates inside promises/timeouts were NOT batched
setTimeout(() => {
  setCount(1);  // Re-render 1
  setFlag(true); // Re-render 2
}, 1000);
```

### React 18+

```tsx
// React 18: ALL updates are batched regardless of context
setTimeout(() => {
  setCount(1);
  setFlag(true);
  // Only 1 re-render ✅
}, 1000);
```

> [!note] Opting out of batching
> Use `flushSync` from `react-dom` if you need synchronous updates (rare):
> ```tsx
> import { flushSync } from 'react-dom';
> 
> flushSync(() => setCount(1)); // Re-renders immediately
> flushSync(() => setFlag(true)); // Re-renders immediately
> ```

---

## State Is a Snapshot (Stale Closures)

State values are **captured at render time** — they don't change within a single render cycle.

### The Classic Timer Bug

```tsx
function Timer() {
  const [count, setCount] = useState(0);

  const startTimer = () => {
    // ❌ `count` is captured as 0 and never changes inside this closure
    setInterval(() => {
      console.log(count); // Always logs 0
      setCount(count + 1); // Always sets to 1
    }, 1000);
  };

  return (
    <div>
      <p>{count}</p>
      <button onClick={startTimer}>Start</button>
    </div>
  );
}
```

### Fix with Functional Update

```tsx
function Timer() {
  const [count, setCount] = useState(0);

  const startTimer = () => {
    setInterval(() => {
      // ✅ Functional update always uses the latest value
      setCount(prev => prev + 1);
    }, 1000);
  };

  return (
    <div>
      <p>{count}</p>
      <button onClick={startTimer}>Start</button>
    </div>
  );
}
```

### Fix with useRef (when you need to READ the latest value)

```tsx
function Timer() {
  const [count, setCount] = useState(0);
  const countRef = useRef(count);
  countRef.current = count;

  const startTimer = () => {
    setInterval(() => {
      console.log(countRef.current); // ✅ Always the latest value
      setCount(prev => prev + 1);
    }, 1000);
  };

  return <p>{count}</p>;
}
```

---

## Object State Updates

React uses **Object.is** comparison — you must return a **new reference** for re-renders to trigger.

### ❌ Mutating State Directly

```tsx
function UserForm() {
  const [user, setUser] = useState({ name: 'Ali', age: 25 });

  const updateName = () => {
    // ❌ This mutates the existing object — React won't re-render
    user.name = 'Ahmed';
    setUser(user); // Same reference, React skips re-render
  };
}
```

### ✅ Spreading to Create New Reference

```tsx
function UserForm() {
  const [user, setUser] = useState({ name: 'Ali', age: 25 });

  const updateName = () => {
    // ✅ Creates a new object — React detects the change
    setUser({ ...user, name: 'Ahmed' });
  };

  // Or with functional update
  const incrementAge = () => {
    setUser(prev => ({ ...prev, age: prev.age + 1 }));
  };
}
```

### Nested Object Updates

```tsx
const [form, setForm] = useState({
  personal: { name: '', email: '' },
  address: { city: '', zip: '' },
});

// Updating nested property
const updateCity = (city: string) => {
  setForm(prev => ({
    ...prev,
    address: { ...prev.address, city },
  }));
};
```

> [!warning] Deep nesting pain
> If you find yourself spreading 3+ levels deep, consider:
> - **useReducer** for complex state logic
> - **Immer** library (`produce()`) for immutable updates with mutable syntax
> - Flattening your state structure

---

## Array State Updates

```tsx
const [items, setItems] = useState<string[]>([]);

// Add
setItems(prev => [...prev, 'new item']);

// Remove by index
setItems(prev => prev.filter((_, i) => i !== indexToRemove));

// Update by index
setItems(prev => prev.map((item, i) => (i === index ? 'updated' : item)));

// Insert at position
setItems(prev => [
  ...prev.slice(0, index),
  'inserted',
  ...prev.slice(index),
]);
```

---

## Key Takeaways

| Concept | Summary |
|---|---|
| Lazy init | Pass a function `() => value` to avoid recomputing on every render |
| Functional updates | Use `prev => newValue` when new state depends on old state |
| Batching | React 18+ batches all updates automatically |
| Stale closures | State is a snapshot — closures capture the render-time value |
| Object updates | Always create a new reference (spread), never mutate |
| Multiple pieces | Consider `useReducer` when you have 3+ related state values |

---

## Related Notes

- [[useReducer]] — for complex state logic
- [[Context-API]] — for sharing state across components
- [[Choosing-State-Solution]] — when to use what
