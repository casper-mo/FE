# JSX & The Virtual DOM

## What is JSX?

JSX is **syntactic sugar** for creating React elements. It looks like HTML but compiles down to JavaScript function calls. Under the hood, every JSX expression becomes a call to `React.createElement()` (classic runtime) or the automatic `jsx()` runtime.

> [!info] JSX is NOT HTML
> JSX may look like HTML, but it's a JavaScript extension. Attributes like `className`, `htmlFor`, and camelCase event handlers (`onClick`) reflect this.

---

## JSX Compilation

### Classic Runtime (React 16 and earlier default)

```jsx
// What you write:
const element = <h1 className="title">Hello, World!</h1>;

// What it compiles to:
const element = React.createElement(
  'h1',
  { className: 'title' },
  'Hello, World!'
);
```

### Automatic Runtime (React 17+)

With the new JSX transform, you don't need to import React just for JSX:

```jsx
// What you write (no React import needed for JSX):
function App() {
  return <h1 className="title">Hello, World!</h1>;
}

// What it compiles to:
import { jsx as _jsx } from 'react/jsx-runtime';

function App() {
  return _jsx('h1', { className: 'title', children: 'Hello, World!' });
}
```

### Nested Elements

```jsx
// JSX:
const card = (
  <div className="card">
    <h2>Title</h2>
    <p>Description</p>
  </div>
);

// Compiles to:
const card = _jsx('div', {
  className: 'card',
  children: [
    _jsx('h2', { children: 'Title' }),
    _jsx('p', { children: 'Description' }),
  ],
});
```

### Components Compile Differently Than HTML Elements

```jsx
// HTML element — tag name is a string:
_jsx('div', {});

// Component — tag name is a reference to the function/class:
_jsx(MyComponent, { name: 'Ahmed' });
```

> [!tip] This is why component names must start with an uppercase letter — React uses the casing to distinguish between DOM elements and components.

---

## The Virtual DOM

The Virtual DOM (VDOM) is a **lightweight JavaScript object representation** of the real DOM. Instead of directly manipulating the browser DOM (which is slow), React:

1. Builds a virtual tree of elements (plain JS objects).
2. On state/prop change, builds a **new** virtual tree.
3. **Diffs** the old tree against the new tree.
4. Computes the **minimal set of changes** needed.
5. **Batches** those changes and applies them to the real DOM.

### What a VDOM Node Looks Like

```js
// A virtual DOM node is just an object:
{
  type: 'div',
  props: {
    className: 'card',
    children: [
      { type: 'h2', props: { children: 'Title' } },
      { type: 'p', props: { children: 'Description' } },
    ],
  },
}
```

---

## Reconciliation Algorithm (Diffing)

Reconciliation is the process React uses to determine what changed between the previous VDOM tree and the next one. A naive tree diff is $O(n^3)$, but React uses **heuristics** to achieve $O(n)$:

### Heuristic 1: Different Types → Full Unmount/Mount

If the root element type changes, React **tears down** the entire old tree and builds a new one from scratch.

```jsx
// Old tree:
<div>
  <Counter />
</div>

// New tree — article replaces div:
<article>
  <Counter />
</article>

// Result: <div> and <Counter> are UNMOUNTED, then <article> and a NEW <Counter> are MOUNTED.
// All state inside <Counter> is lost.
```

### Heuristic 2: Same Type → Update Props

If the element type is the same, React keeps the DOM node and only updates the changed attributes/props.

```jsx
// Old:
<div className="old" title="tooltip" />

// New:
<div className="new" title="tooltip" />

// Result: React only updates className on the existing DOM node.
```

### Heuristic 3: Keys for Lists

When diffing children lists, React uses the `key` prop to match old and new elements efficiently.

```jsx
// Without keys — React re-renders every item on change
<ul>
  <li>Apple</li>
  <li>Banana</li>
</ul>

// With keys — React can match, reorder, add, remove precisely
<ul>
  <li key="a">Apple</li>
  <li key="b">Banana</li>
</ul>
```

---

## Fiber Architecture

React 16 introduced **Fiber**, a complete rewrite of the reconciliation engine. The key idea: **make rendering interruptible**.

### Before Fiber (Stack Reconciler)

- Reconciliation was **synchronous** and recursive.
- Once React started rendering, it couldn't pause — long renders blocked the main thread.

### With Fiber

- Each unit of work is a **fiber node** (a JS object representing a component).
- React can **pause**, **resume**, and **prioritize** work.
- Enables features like **Suspense**, **Transitions**, and **Concurrent Mode**.

```
Fiber Tree Structure:

FiberRoot
  └── App (fiber)
        ├── Header (fiber) → sibling → Main (fiber)
        │                                  └── child → Content (fiber)
        └── Footer (fiber)

Each fiber has:
  - type, key, props
  - stateNode (DOM node or class instance)
  - child, sibling, return (parent) pointers
  - alternate (pointer to the "work-in-progress" version)
```

### Two-Phase Rendering

| Phase        | Description                                 | Can be interrupted? |
| ------------ | ------------------------------------------- | ------------------- |
| **Render**   | Build the new fiber tree, compute diffs     | ✅ Yes              |
| **Commit**   | Apply changes to the real DOM, run effects  | ❌ No               |

> [!warning] The render phase must be **pure** — no side effects! This is why React can safely re-invoke render functions.

---

## Why React Batches Updates

React groups multiple state updates into a **single re-render** to avoid unnecessary DOM manipulation.

### Automatic Batching (React 18+)

```jsx
function handleClick() {
  setCount((c) => c + 1);  // Does NOT trigger a re-render yet
  setFlag((f) => !f);       // Does NOT trigger a re-render yet
  // React batches both → ONE re-render
}

// Even inside async code (new in React 18):
async function handleSubmit() {
  const data = await fetch('/api');
  setLoading(false);   // batched
  setData(data);       // batched → ONE re-render
}
```

### Opting Out of Batching

```jsx
import { flushSync } from 'react-dom';

function handleClick() {
  flushSync(() => {
    setCount((c) => c + 1); // Re-renders immediately
  });
  flushSync(() => {
    setFlag((f) => !f);     // Re-renders immediately
  });
}
```

---

## Complete Example: Seeing the VDOM in Action

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  // First render: React creates VDOM → { type: 'div', props: { children: [...] } }
  // On click: React creates NEW VDOM → diffs → only updates the <span> text node
  return (
    <div>
      <h2>Counter</h2>
      <span>{count}</span>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

What happens when the button is clicked:
1. `setCount` schedules a state update.
2. React re-invokes `Counter()` with the new state.
3. A new VDOM tree is created.
4. React diffs old vs new tree:
   - `<div>` — same type → keep
   - `<h2>` — same type, same children → skip
   - `<span>` — same type, children changed (`0` → `1`) → update text node
   - `<button>` — same type, same props → skip
5. React commits: updates **only** the text content of `<span>`.

---

## Key Takeaways

- JSX compiles to `React.createElement()` or `jsx()` — it's just function calls producing objects.
- The Virtual DOM is a plain JS object tree, not a real DOM.
- Reconciliation uses heuristics to diff in $O(n)$ time.
- **Same type → update**, **different type → unmount/mount**.
- **Keys** help React efficiently diff lists.
- **Fiber** makes rendering interruptible and enables concurrency.
- React **batches** state updates to minimize DOM operations.
- The render phase must be **pure** — the commit phase handles side effects.
