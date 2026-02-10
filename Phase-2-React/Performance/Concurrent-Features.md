# Concurrent Features: useTransition and useDeferredValue

## Overview

React's **concurrent rendering** allows React to work on multiple state updates simultaneously, **interrupting** less urgent work to keep the UI responsive. The two primary hooks are `useTransition` and `useDeferredValue`.

---

## What is Concurrent Rendering?

In traditional (synchronous) rendering, once React starts rendering, it can't stop until it's done. If rendering takes 200ms, the UI freezes for 200ms.

With concurrent rendering, React can:
- **Pause** rendering to handle urgent updates (like typing)
- **Resume** rendering where it left off
- **Abandon** renders that are no longer needed

```
Synchronous:   [====== render 200ms ======] → UI frozen
Concurrent:    [=== render ===|pause|=== resume ===] → UI stays responsive
```

> [!tip] Key Concept: Urgent vs Non-Urgent Updates
> - **Urgent**: User typing, clicking buttons, selecting → must respond immediately
> - **Non-urgent (transition)**: Filtering a list, loading search results, switching tabs → can be deferred

---

## useTransition

`useTransition` marks a state update as **non-urgent**, allowing React to keep the UI responsive while processing it in the background.

### Syntax

```tsx
const [isPending, startTransition] = useTransition();
```

- `startTransition(fn)` — wraps a state update, marking it as a transition
- `isPending` — `true` while the transition is rendering

### Example: Tab Switching

```tsx
import { useState, useTransition } from "react";

function TabContainer() {
  const [tab, setTab] = useState("home");
  const [isPending, startTransition] = useTransition();

  function handleTabChange(nextTab: string) {
    startTransition(() => {
      setTab(nextTab); // This update is marked as non-urgent
    });
  }

  return (
    <div>
      <nav>
        <button onClick={() => handleTabChange("home")}>Home</button>
        <button onClick={() => handleTabChange("posts")}>Posts</button>
        <button onClick={() => handleTabChange("settings")}>Settings</button>
      </nav>

      <div style={{ opacity: isPending ? 0.7 : 1 }}>
        {isPending && <Spinner />}
        <TabContent tab={tab} />
      </div>
    </div>
  );
}

function TabContent({ tab }: { tab: string }) {
  switch (tab) {
    case "home":
      return <Home />;
    case "posts":
      return <Posts />; // Expensive — renders 1000+ posts
    case "settings":
      return <Settings />;
  }
}
```

### Example: Search with Filtered Results

```tsx
function SearchableList({ items }: { items: Item[] }) {
  const [query, setQuery] = useState("");
  const [filteredItems, setFilteredItems] = useState(items);
  const [isPending, startTransition] = useTransition();

  function handleSearch(e: React.ChangeEvent<HTMLInputElement>) {
    const value = e.target.value;

    // Urgent: update the input immediately
    setQuery(value);

    // Non-urgent: filter the huge list in a transition
    startTransition(() => {
      const filtered = items.filter((item) =>
        item.name.toLowerCase().includes(value.toLowerCase())
      );
      setFilteredItems(filtered);
    });
  }

  return (
    <div>
      <input value={query} onChange={handleSearch} placeholder="Search..." />

      {isPending ? (
        <div className="loading">Filtering...</div>
      ) : (
        <ul>
          {filteredItems.map((item) => (
            <li key={item.id}>{item.name}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

> [!tip] Why Not Just Debounce?
> Debouncing **delays** the update. Transitions let React **start** the update immediately but **interrupt** it if something more urgent comes in. The result: the input stays responsive AND filtering begins without delay.

---

## useDeferredValue

`useDeferredValue` creates a **deferred copy** of a value. React will first render with the old value, then re-render in the background with the new value.

### Syntax

```tsx
const deferredValue = useDeferredValue(value);
```

### How It Works

```
1. State changes: query = "re"
2. React renders immediately with old deferredQuery = "r"
3. In background, React re-renders with deferredQuery = "re"
4. If another update comes before background finishes, React abandons step 3
```

### Example: Deferred Search Results

```tsx
import { useState, useDeferredValue, useMemo } from "react";

function SearchPage({ items }: { items: Item[] }) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  // This expensive filter uses the DEFERRED value
  // It re-runs in the background, not blocking the input
  const filteredItems = useMemo(
    () =>
      items.filter((item) =>
        item.name.toLowerCase().includes(deferredQuery.toLowerCase())
      ),
    [items, deferredQuery]
  );

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />

      <div style={{ opacity: isStale ? 0.7 : 1, transition: "opacity 0.2s" }}>
        <ItemList items={filteredItems} />
      </div>
    </div>
  );
}
```

### Example: Deferring Expensive Child Rendering

```tsx
function Dashboard() {
  const [data, setData] = useState(initialData);
  const deferredData = useDeferredValue(data);

  return (
    <div>
      <DataControls onChange={setData} />
      {/* ExpensiveChart uses deferred data — won't block UI */}
      <ExpensiveChart data={deferredData} />
    </div>
  );
}

// Wrap in memo so it re-renders ONLY when deferredData changes
const ExpensiveChart = memo(function ExpensiveChart({ data }: { data: Data }) {
  // Heavy computation + rendering
  return <canvas>{/* chart rendering */}</canvas>;
});
```

> [!warning] useDeferredValue + memo
> `useDeferredValue` works best when the child component is wrapped in `React.memo`. Without memo, the child re-renders with the urgent render too, negating the benefit.

---

## useTransition vs useDeferredValue

| Feature | useTransition | useDeferredValue |
|---|---|---|
| What it does | Marks a **state update** as non-urgent | Creates a **deferred copy** of a value |
| You control | The state setter | The value consumption |
| `isPending` | Yes, built-in | Manual: `value !== deferredValue` |
| Best when | You own the state update | You receive the value as a prop |
| Requires memo on child? | No (the transition handles it) | Yes (for full benefit) |

### When to Use Which

```tsx
// Use useTransition when you control the state update
function ParentOwnsState() {
  const [items, setItems] = useState(allItems);
  const [isPending, startTransition] = useTransition();

  function handleFilter(query: string) {
    startTransition(() => {
      setItems(allItems.filter((i) => i.includes(query)));
    });
  }
}

// Use useDeferredValue when you receive the value as a prop
function ChildReceivesValue({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);
  // Use deferredQuery for expensive operations
}
```

---

## Real-World Example: Search with Priority Rendering

```tsx
import { useState, useDeferredValue, useTransition, memo, useMemo } from "react";

function App() {
  const [query, setQuery] = useState("");
  const [activeTab, setActiveTab] = useState("all");
  const [isPending, startTransition] = useTransition();

  const handleTabChange = (tab: string) => {
    // Tab switching is a transition — typing stays responsive
    startTransition(() => {
      setActiveTab(tab);
    });
  };

  return (
    <div>
      {/* Urgent: input responds immediately */}
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search products..."
      />

      {/* Transition: tab switching */}
      <nav>
        {["all", "electronics", "clothing", "books"].map((tab) => (
          <button
            key={tab}
            onClick={() => handleTabChange(tab)}
            className={activeTab === tab ? "active" : ""}
          >
            {tab}
          </button>
        ))}
      </nav>

      {isPending && <div className="tab-loading">Switching tab...</div>}

      {/* Deferred: results filter in background */}
      <SearchResults query={query} category={activeTab} />
    </div>
  );
}

function SearchResults({ query, category }: { query: string; category: string }) {
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  const results = useMemo(
    () => filterProducts(deferredQuery, category),
    [deferredQuery, category]
  );

  return (
    <div style={{ opacity: isStale ? 0.6 : 1 }}>
      {results.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}

const ProductCard = memo(function ProductCard({ product }: { product: Product }) {
  return (
    <div className="product-card">
      <h3>{product.name}</h3>
      <p>${product.price}</p>
    </div>
  );
});
```

---

## Priority-Based Rendering Mental Model

```
User types "react" into search:

Urgent updates (immediate):
├── Input value: "" → "r" → "re" → "rea" → "reac" → "react"
└── Each keystroke renders immediately

Transition updates (background):
├── Filter "r" → abandoned (new keystroke arrived)
├── Filter "re" → abandoned
├── Filter "rea" → abandoned
├── Filter "reac" → abandoned
└── Filter "react" → completes and renders
```

> [!tip] React Batches and Prioritizes Automatically
> You don't need to manage the scheduling yourself. Just mark which updates are transitions, and React handles the rest.

---

## Key Takeaways

1. **useTransition** — wrap state updates you own to mark them as non-urgent
2. **useDeferredValue** — defer a value you receive (props) for background rendering
3. Both keep the UI **responsive** during expensive renders
4. `isPending` from `useTransition` lets you show loading indicators
5. `useDeferredValue` works best with `React.memo` on the consuming component
6. Transitions can be **interrupted** — React abandons stale renders automatically
7. Not a replacement for debouncing — use debounce for **network requests**, transitions for **render performance**
8. Available in React 18+ — no configuration needed
