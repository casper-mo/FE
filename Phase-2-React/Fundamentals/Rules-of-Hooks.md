# Rules of Hooks — Why Order Matters

Hooks are the foundation of modern React. But they come with strict rules that, if broken, cause subtle and hard-to-debug issues. Understanding **why** these rules exist requires understanding how React tracks hooks internally.

---

## The Two Rules

### Rule 1: Only Call Hooks at the Top Level

> Don't call hooks inside loops, conditions, or nested functions.

```jsx
// ✅ Correct — hooks at the top level
function MyComponent({ showName }) {
  const [name, setName] = useState('');
  const [age, setAge] = useState(0);

  // Condition AFTER the hook, not around it
  const displayName = showName ? name : 'Anonymous';

  return <p>{displayName}, {age}</p>;
}
```

```jsx
// ❌ Wrong — hook inside a condition
function MyComponent({ showName }) {
  const [age, setAge] = useState(0);

  if (showName) {
    const [name, setName] = useState(''); // 🔴 BREAKS THE RULES
  }

  return <p>{age}</p>;
}
```

### Rule 2: Only Call Hooks from React Functions

> Call hooks from React function components or custom hooks — not from regular JavaScript functions.

```jsx
// ✅ Correct — calling from a custom hook
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  useEffect(() => {
    const handler = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handler);
    return () => window.removeEventListener('resize', handler);
  }, []);
  return width;
}
```

```jsx
// ❌ Wrong — calling from a regular function
function getWidth() {
  const [width, setWidth] = useState(window.innerWidth); // 🔴 NOT a React function
  return width;
}
```

---

## Why Order Matters: The Linked List

React doesn't use hook names to track state. Instead, it uses the **call order** — hooks are stored in a **linked list** (array-like structure) attached to each fiber node.

### How React Stores Hooks Internally

```
Component Fiber:
  memoizedState → Hook 0 (useState: '') 
                    → next → Hook 1 (useState: 0) 
                              → next → Hook 2 (useEffect: fn) 
                                        → next → null
```

On every render, React walks this list **in order**:

```jsx
function MyComponent() {
  // Render 1          Render 2
  // Hook 0: useState  Hook 0: useState  ✅ match
  // Hook 1: useState  Hook 1: useState  ✅ match
  // Hook 2: useEffect Hook 2: useEffect ✅ match

  const [name, setName] = useState('');    // Hook 0
  const [age, setAge] = useState(0);       // Hook 1
  useEffect(() => { /* ... */ }, []);       // Hook 2
}
```

### What Happens When You Break the Rules

```jsx
function BadComponent({ condition }) {
  const [name, setName] = useState('');     // Hook 0

  // ⚠️ Conditionally calling a hook
  if (condition) {
    const [middle, setMiddle] = useState(''); // Hook 1 (sometimes)
  }

  const [age, setAge] = useState(0);        // Hook 1 or Hook 2?

  // Render 1 (condition=true):
  // Hook 0: useState('') → name ✅
  // Hook 1: useState('') → middle ✅
  // Hook 2: useState(0)  → age ✅

  // Render 2 (condition=false):
  // Hook 0: useState('') → name ✅
  // Hook 1: useState(0)  → expects middle, gets age's INITIAL value 🔴
  // Hook 2: ??? → crash or wrong state 🔴
}
```

> [!danger] When the hook order shifts, React pairs the wrong state with the wrong hook. This leads to corrupted state, wrong values, or runtime crashes.

### Visualizing the Mismatch

```
Render 1 (condition = true):
  Slot 0 → useState → name  = ""
  Slot 1 → useState → middle = ""
  Slot 2 → useState → age = 0

Render 2 (condition = false):
  Slot 0 → useState → name  = "" ✅ (correct)
  Slot 1 → useState → ???      🔴 (React thinks this is "middle", but it's now "age")
  Slot 2 → useState → ???      🔴 (out of bounds or wrong hook type)
```

---

## Correct Patterns for Conditional Logic

### Move the Condition INSIDE the Hook

```jsx
// ✅ Always call the hook — condition controls the VALUE
function MyComponent({ condition }) {
  const [name, setName] = useState('');
  const [middle, setMiddle] = useState('');
  const [age, setAge] = useState(0);

  // Use condition to control behavior, not hook calls
  const displayMiddle = condition ? middle : '';
}
```

### Conditional Effects

```jsx
// ✅ The hook is always called — the effect body handles the condition
useEffect(() => {
  if (!shouldFetch) return; // early return inside the effect

  fetchData().then(setData);
}, [shouldFetch]);
```

### Extract to a Separate Component

```jsx
// ✅ If a hook is only needed conditionally, extract it into its own component
function Parent({ showTimer }) {
  return (
    <div>
      {showTimer && <Timer />}
    </div>
  );
}

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(id);
  }, []);

  return <p>{seconds}s</p>;
}
```

---

## Hooks in Loops

```jsx
// ❌ Wrong — dynamic number of hooks based on array length
function BadList({ items }) {
  return items.map((item) => {
    const [checked, setChecked] = useState(false); // 🔴 Hook in a loop
    return <Checkbox key={item.id} checked={checked} onChange={setChecked} />;
  });
}

// ✅ Correct — extract into a separate component
function GoodList({ items }) {
  return items.map((item) => (
    <CheckboxItem key={item.id} item={item} />
  ));
}

function CheckboxItem({ item }) {
  const [checked, setChecked] = useState(false); // ✅ Top level of a component
  return <Checkbox checked={checked} onChange={setChecked} label={item.name} />;
}
```

---

## The ESLint Plugin

The `eslint-plugin-react-hooks` package enforces these rules automatically.

### Installation

```bash
npm install --save-dev eslint-plugin-react-hooks
```

### Configuration (.eslintrc)

```json
{
  "plugins": ["react-hooks"],
  "rules": {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

### What It Catches

| Rule                           | What it does                                                    |
| ------------------------------ | --------------------------------------------------------------- |
| `rules-of-hooks`               | Ensures hooks are called at top level and from React functions  |
| `exhaustive-deps`              | Warns when effect dependencies are missing or unnecessary        |

```jsx
// The linter catches this:
function MyComponent({ id }) {
  useEffect(() => {
    fetchUser(id); // ← linter warns: 'id' is missing from deps
  }, []); // ← should include [id]
}
```

> [!tip] Never disable `rules-of-hooks`. The `exhaustive-deps` rule can occasionally produce false positives, but in 95% of cases, the linter is correct and your code has a bug.

---

## Custom Hooks and the Rules

Custom hooks must also follow the rules. The `use` prefix is how React and the linter identify a function as a hook.

```jsx
// ✅ Custom hook — follows all rules
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Usage:
function Settings() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');
  return <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>{theme}</button>;
}
```

---

## Quick Reference: Do's and Don'ts

| ✅ Do                                        | ❌ Don't                                        |
| -------------------------------------------- | ----------------------------------------------- |
| Call hooks at the top level of components     | Call hooks inside `if`, `for`, `while`           |
| Call hooks from function components           | Call hooks from regular JS functions             |
| Call hooks from custom hooks (`useXxx`)       | Call hooks from class components                 |
| Use the same order of hooks on every render   | Conditionally skip a hook call                   |
| Prefix custom hooks with `use`               | Forget the `use` prefix (linter won't check it) |

---

## Key Takeaways

- React tracks hooks by **call order**, not by name — using a linked list on each fiber.
- Hooks must be called in the **exact same order** on every render.
- Conditionally calling hooks shifts the order and corrupts state.
- Move conditions **inside** hooks or **extract** conditional hooks into child components.
- Use `eslint-plugin-react-hooks` — it's not optional, it's essential.
- Custom hooks must start with `use` and follow the same rules.
