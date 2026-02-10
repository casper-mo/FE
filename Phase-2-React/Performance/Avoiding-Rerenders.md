# Avoiding Unnecessary Re-renders

## Overview

One of the biggest React performance issues is **unnecessary re-renders** — components re-rendering when their output hasn't actually changed. Instead of reaching for `React.memo` and `useMemo` first, there are powerful **composition patterns** that prevent re-renders by design.

---

## Why Components Re-render

A component re-renders when:
1. Its **state** changes
2. Its **parent** re-renders (props may or may not have changed)
3. A **context** it consumes changes

> [!tip] The Key Insight
> When a parent re-renders, **all its children** re-render by default — even if their props haven't changed. Composition patterns restructure your component tree to avoid this.

---

## Pattern 1: Moving State Down

If only a small part of the UI needs a piece of state, **move that state into a smaller component** so the expensive parts don't re-render.

### ❌ Before: State in Parent

```tsx
function App() {
  const [color, setColor] = useState("red");

  return (
    <div>
      {/* This input causes the ENTIRE App to re-render */}
      <input value={color} onChange={(e) => setColor(e.target.value)} />
      <p style={{ color }}>Hello World</p>

      {/* These re-render on every keystroke! */}
      <ExpensiveTree />
      <AnotherExpensiveComponent />
    </div>
  );
}
```

### ✅ After: State Moved Down

```tsx
function App() {
  return (
    <div>
      {/* Color state is isolated in its own component */}
      <ColorPicker />

      {/* These NEVER re-render due to color changes */}
      <ExpensiveTree />
      <AnotherExpensiveComponent />
    </div>
  );
}

function ColorPicker() {
  const [color, setColor] = useState("red");

  return (
    <>
      <input value={color} onChange={(e) => setColor(e.target.value)} />
      <p style={{ color }}>Hello World</p>
    </>
  );
}
```

> [!tip] Rule of Thumb
> Keep state as close to where it's used as possible. If state only affects a subtree, it belongs in that subtree.

---

## Pattern 2: Lifting Content Up (Children as Props)

When a parent owns state that causes re-renders, pass expensive children **as props** so they're created by the grandparent (which doesn't re-render).

### ❌ Before: Children Re-render with Parent

```tsx
function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);

  useEffect(() => {
    const handleScroll = () => setScrollY(window.scrollY);
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, []);

  return (
    <div>
      <ScrollIndicator position={scrollY} />
      {/* ExpensiveContent re-renders on EVERY scroll event */}
      <ExpensiveContent />
    </div>
  );
}
```

### ✅ After: Children Passed as Props

```tsx
function App() {
  return (
    <ScrollTracker>
      {/* ExpensiveContent is created by App, which doesn't re-render */}
      <ExpensiveContent />
    </ScrollTracker>
  );
}

function ScrollTracker({ children }: { children: React.ReactNode }) {
  const [scrollY, setScrollY] = useState(0);

  useEffect(() => {
    const handleScroll = () => setScrollY(window.scrollY);
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  }, []);

  return (
    <div>
      <ScrollIndicator position={scrollY} />
      {/* children is a prop — same reference, no re-render */}
      {children}
    </div>
  );
}
```

### Why This Works

```
When ScrollTracker re-renders:
- scrollY state changes → ScrollTracker re-renders
- children prop is a React element created by App
- App didn't re-render → children is the same reference
- React sees same reference → skips re-rendering ExpensiveContent
```

> [!warning] This Only Works When Children Come from a Non-Re-rendering Parent
> If `App` also re-renders, the `children` prop gets a new reference and `ExpensiveContent` will re-render too.

---

## Pattern 3: Composition Over Context

Context causes **all consumers** to re-render when the value changes. Use composition to limit the blast radius.

### ❌ Before: Broad Context

```tsx
const AppContext = createContext<{
  theme: string;
  user: User;
  notifications: Notification[];
} | null>(null);

function App() {
  const [theme, setTheme] = useState("light");
  const [user, setUser] = useState<User>(defaultUser);
  const [notifications, setNotifications] = useState<Notification[]>([]);

  // Every consumer re-renders when ANY value changes
  const value = { theme, user, notifications };

  return (
    <AppContext.Provider value={value}>
      <Layout />
    </AppContext.Provider>
  );
}
```

### ✅ After: Split Contexts

```tsx
const ThemeContext = createContext<string>("light");
const UserContext = createContext<User>(defaultUser);
const NotificationContext = createContext<Notification[]>([]);

function App() {
  const [theme, setTheme] = useState("light");
  const [user, setUser] = useState<User>(defaultUser);
  const [notifications, setNotifications] = useState<Notification[]>([]);

  return (
    <ThemeContext.Provider value={theme}>
      <UserContext.Provider value={user}>
        <NotificationContext.Provider value={notifications}>
          <Layout />
        </NotificationContext.Provider>
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}

// Only re-renders when theme changes, not when user or notifications change
function ThemeToggle() {
  const theme = useContext(ThemeContext);
  return <div className={theme}>...</div>;
}
```

### Separate State and Dispatch Contexts

```tsx
const CountStateContext = createContext<number>(0);
const CountDispatchContext = createContext<React.Dispatch<Action>>(() => {});

function CountProvider({ children }: { children: React.ReactNode }) {
  const [count, dispatch] = useReducer(countReducer, 0);

  return (
    <CountStateContext.Provider value={count}>
      <CountDispatchContext.Provider value={dispatch}>
        {children}
      </CountDispatchContext.Provider>
    </CountStateContext.Provider>
  );
}

// Only re-renders when count changes
function CountDisplay() {
  const count = useContext(CountStateContext);
  return <span>{count}</span>;
}

// NEVER re-renders (dispatch is stable)
function CountButtons() {
  const dispatch = useContext(CountDispatchContext);
  return (
    <div>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "decrement" })}>-</button>
    </div>
  );
}
```

---

## Pattern 4: Component Splitting

Extract the parts that need frequent updates into their own components.

### ❌ Before: Monolithic Component

```tsx
function ProductPage({ product }: { product: Product }) {
  const [quantity, setQuantity] = useState(1);
  const [selectedColor, setSelectedColor] = useState(product.colors[0]);

  return (
    <div>
      {/* Static content — doesn't need to re-render */}
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <ProductGallery images={product.images} />
      <ProductReviews reviews={product.reviews} />

      {/* Dynamic content — causes entire page to re-render */}
      <select
        value={selectedColor}
        onChange={(e) => setSelectedColor(e.target.value)}
      >
        {product.colors.map((c) => (
          <option key={c}>{c}</option>
        ))}
      </select>
      <QuantitySelector value={quantity} onChange={setQuantity} />
      <p>Total: ${product.price * quantity}</p>
    </div>
  );
}
```

### ✅ After: Split Into Static and Dynamic

```tsx
function ProductPage({ product }: { product: Product }) {
  return (
    <div>
      {/* Static — never re-renders (no state here) */}
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <ProductGallery images={product.images} />
      <ProductReviews reviews={product.reviews} />

      {/* Dynamic — isolated state */}
      <ProductConfigurator product={product} />
    </div>
  );
}

function ProductConfigurator({ product }: { product: Product }) {
  const [quantity, setQuantity] = useState(1);
  const [selectedColor, setSelectedColor] = useState(product.colors[0]);

  return (
    <div>
      <select
        value={selectedColor}
        onChange={(e) => setSelectedColor(e.target.value)}
      >
        {product.colors.map((c) => (
          <option key={c}>{c}</option>
        ))}
      </select>
      <QuantitySelector value={quantity} onChange={setQuantity} />
      <p>Total: ${product.price * quantity}</p>
    </div>
  );
}
```

---

## Pattern 5: Slots Pattern

Pass components as named props to control which parts re-render:

```tsx
function Layout({
  sidebar,
  header,
  children,
}: {
  sidebar: React.ReactNode;
  header: React.ReactNode;
  children: React.ReactNode;
}) {
  const [isCollapsed, setIsCollapsed] = useState(false);

  return (
    <div className={isCollapsed ? "collapsed" : "expanded"}>
      <button onClick={() => setIsCollapsed((c) => !c)}>Toggle</button>
      <aside>{sidebar}</aside>
      <header>{header}</header>
      <main>{children}</main>
    </div>
  );
}

// sidebar, header, and children are stable references from the parent
function App() {
  return (
    <Layout
      sidebar={<ExpensiveSidebar />}
      header={<ExpensiveHeader />}
    >
      <ExpensiveContent />
    </Layout>
  );
}
```

---

## Summary: When to Use Each Pattern

| Pattern | When to Use |
|---|---|
| **Move state down** | State is only used by a small subtree |
| **Lift content up** | Parent has state but children are expensive and unrelated to it |
| **Split contexts** | Context updates trigger too many re-renders |
| **Component splitting** | Monolithic component mixes static and dynamic parts |
| **Slots pattern** | Layout component has internal state but shouldn't re-render children |

> [!tip] Composition First, `React.memo` Second
> These patterns **prevent** re-renders structurally. `React.memo` **skips** re-renders by checking props. Composition is cheaper and more maintainable — reach for it first.

---

## Decision Flowchart

```
Component re-renders unnecessarily?
│
├── State only used by a subtree? → Move state down
│
├── Parent has state, children are expensive?
│   └── Children don't use the state? → Lift content up (children as props)
│
├── Context consumers re-render too often?
│   ├── Context has mixed concerns? → Split contexts
│   └── Readers vs writers? → Separate state/dispatch contexts
│
├── Component mixes static and dynamic parts?
│   └── Split into static + dynamic components
│
└── None of the above work? → React.memo + useMemo/useCallback
```
