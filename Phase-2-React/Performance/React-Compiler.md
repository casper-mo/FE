# React Compiler (React 19+)

## Overview

The **React Compiler** (previously called React Forget) is a build-time compiler that **automatically** adds memoization to your React components. It eliminates the need to manually write `React.memo`, `useMemo`, and `useCallback` in most cases.

---

## What Problem Does It Solve?

Manually writing memoization is:
- **Error-prone** — forgetting a dependency or memoizing the wrong thing
- **Verbose** — wrapping every callback and value
- **Hard to maintain** — adding/removing deps as logic changes
- **Easy to get wrong** — memoizing too little or too much

> [!tip] The React Compiler's Promise
> Write plain, idiomatic React code. The compiler figures out what to memoize for you at build time.

---

## How It Works Under the Hood

The React Compiler works as a **Babel plugin** that:

1. **Analyzes your component** at build time using static analysis
2. **Identifies values** that could benefit from memoization
3. **Automatically inserts** the equivalent of `useMemo` and `useCallback` where needed
4. **Preserves referential equality** for objects, arrays, and functions across renders

### Before Compilation (Your Code)

```tsx
function TodoList({ todos, filter }) {
  const filteredTodos = todos.filter((t) =>
    t.title.includes(filter)
  );

  const handleClick = (id) => {
    console.log("Clicked", id);
  };

  return (
    <ul>
      {filteredTodos.map((todo) => (
        <TodoItem key={todo.id} todo={todo} onClick={handleClick} />
      ))}
    </ul>
  );
}
```

### After Compilation (What the Compiler Outputs)

```tsx
// Conceptually equivalent — the compiler inserts caching instructions
function TodoList({ todos, filter }) {
  const filteredTodos = useMemo(
    () => todos.filter((t) => t.title.includes(filter)),
    [todos, filter]
  );

  const handleClick = useCallback(
    (id) => {
      console.log("Clicked", id);
    },
    []
  );

  return useMemo(
    () => (
      <ul>
        {filteredTodos.map((todo) => (
          <TodoItem key={todo.id} todo={todo} onClick={handleClick} />
        ))}
      </ul>
    ),
    [filteredTodos, handleClick]
  );
}
```

> [!warning] Simplified Illustration
> The actual compiler output uses an internal caching mechanism, not literally `useMemo`/`useCallback`. The above is conceptual.

---

## What Patterns It Can Optimize

The compiler can handle:

- ✅ JSX element creation
- ✅ Object/array literals in render
- ✅ Inline functions passed as props
- ✅ Computed/derived values
- ✅ Early returns and conditional rendering
- ✅ Hook calls that follow the Rules of React

---

## What Patterns It Cannot Optimize

The compiler relies on the **Rules of React**. If your code violates them, the compiler will **skip** optimization for that component:

```tsx
// ❌ Mutating state directly
function Bad({ items }) {
  items.sort(); // Mutates the prop! Compiler can't optimize
  return <List data={items} />;
}

// ❌ Calling hooks conditionally
function Bad({ show }) {
  if (show) {
    const [val, setVal] = useState(0); // Conditional hook call
  }
}

// ❌ Side effects during render
function Bad() {
  document.title = "Hello"; // Side effect in render
  return <div />;
}
```

> [!warning] Rules the Compiler Enforces
> - Components and hooks must be **pure** (same inputs → same output)
> - Don't **mutate** props, state, or values returned by hooks
> - Values are **immutable** after being passed to JSX
> - Follow the **Rules of Hooks** (no conditional hooks, loops, etc.)

---

## Opting Out: `"use no memo"`

If the compiler incorrectly optimizes a component or you need to debug, you can opt out:

```tsx
function MyComponent() {
  "use no memo"; // Directive — compiler skips this component
  // ...
}
```

You can also annotate individual hooks:

```tsx
function MyComponent() {
  // eslint-disable-next-line react-compiler/react-compiler
  const value = useSomeHook();
}
```

---

## Setting Up the React Compiler

### Prerequisites

- React 19+ (the compiler targets React 19's runtime)
- Babel-based build pipeline or compatible bundler

### Installation

```bash
npm install -D babel-plugin-react-compiler
npm install react@19 react-dom@19
```

### Babel Configuration

```js
// babel.config.js
module.exports = {
  plugins: [
    ["babel-plugin-react-compiler", {
      // Optional: target specific components
      // sources: (filename) => filename.includes("src/components"),
    }],
  ],
};
```

### Next.js Configuration

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    reactCompiler: true,
  },
};

module.exports = nextConfig;
```

### Vite Configuration

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [["babel-plugin-react-compiler"]],
      },
    }),
  ],
});
```

---

## ESLint Plugin

The React Compiler team provides an ESLint plugin that reports **at edit-time** if the compiler would skip a component due to rule violations:

```bash
npm install -D eslint-plugin-react-compiler
```

```js
// eslint.config.js
import reactCompiler from "eslint-plugin-react-compiler";

export default [
  {
    plugins: {
      "react-compiler": reactCompiler,
    },
    rules: {
      "react-compiler/react-compiler": "error",
    },
  },
];
```

> [!tip] Use the ESLint Plugin First
> Even before enabling the compiler, install the ESLint plugin. It will identify code that violates the Rules of React — fixing those issues improves your code regardless.

---

## Gradual Adoption Strategy

You don't have to enable the compiler for your entire app at once:

### 1. Start with ESLint Plugin Only

Find and fix violations without changing any build output.

### 2. Enable for Specific Directories

```js
// babel.config.js
module.exports = {
  plugins: [
    ["babel-plugin-react-compiler", {
      sources: (filename) => {
        return filename.includes("src/components/new");
      },
    }],
  ],
};
```

### 3. Expand Gradually

Once confidence grows, enable for the entire project.

---

## The Future of Manual Memoization

| Before Compiler | After Compiler |
|---|---|
| `React.memo(Component)` | Just write `Component` |
| `useMemo(() => value, [deps])` | Just write `const value = compute()` |
| `useCallback((args) => fn(args), [deps])` | Just write `const handler = (args) => fn(args)` |

> [!tip] Should You Remove Existing Memoization?
> **Not yet.** The compiler safely handles code that already uses `useMemo`/`useCallback` — it won't double-memoize. Remove manual memoization gradually once the compiler is stable in your project.

---

## Key Takeaways

1. The React Compiler automatically memoizes components, values, and callbacks at **build time**
2. It works by enforcing the **Rules of React** — pure components, no mutation, no conditional hooks
3. Code that violates rules gets **silently skipped** (not broken), but misses optimization
4. Use the **ESLint plugin** to find violations before enabling the compiler
5. Adopt **gradually** — start with directories, expand over time
6. Existing `useMemo`/`useCallback` calls are safely handled
7. The `"use no memo"` directive opts out individual components
