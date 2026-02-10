# Render Props Pattern

## Overview

The **render props** pattern shares behavior between components by passing a function as a prop (or as `children`) that returns React elements. The function receives state/data from the wrapping component and decides what to render.

---

## What is a Render Prop?

A render prop is a **function prop** that a component uses to know what to render:

```tsx
// The component provides behavior/data
// The consumer decides what to render
<DataFetcher
  url="/api/users"
  render={(data, loading) => (
    loading ? <Spinner /> : <UserList users={data} />
  )}
/>
```

---

## Function as Children

The most common variant passes the function as `children`:

```tsx
// Using children as a function
<DataFetcher url="/api/users">
  {(data, loading) => (
    loading ? <Spinner /> : <UserList users={data} />
  )}
</DataFetcher>
```

### Implementation

```tsx
interface DataFetcherProps<T> {
  url: string;
  children: (data: T | null, loading: boolean, error: Error | null) => ReactNode;
}

function DataFetcher<T>({ url, children }: DataFetcherProps<T>) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    setLoading(true);
    fetch(url)
      .then((res) => res.json())
      .then((data) => {
        setData(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err);
        setLoading(false);
      });
  }, [url]);

  return <>{children(data, loading, error)}</>;
}
```

### Usage

```tsx
function UsersPage() {
  return (
    <DataFetcher<User[]> url="/api/users">
      {(users, loading, error) => {
        if (loading) return <Skeleton count={5} />;
        if (error) return <ErrorMessage error={error} />;
        if (!users) return null;

        return (
          <ul>
            {users.map((user) => (
              <li key={user.id}>{user.name}</li>
            ))}
          </ul>
        );
      }}
    </DataFetcher>
  );
}
```

---

## Classic Example: Mouse Tracker

```tsx
interface MousePosition {
  x: number;
  y: number;
}

interface MouseTrackerProps {
  children: (position: MousePosition) => ReactNode;
}

function MouseTracker({ children }: MouseTrackerProps) {
  const [position, setPosition] = useState<MousePosition>({ x: 0, y: 0 });

  useEffect(() => {
    const handleMouseMove = (e: MouseEvent) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };

    window.addEventListener("mousemove", handleMouseMove);
    return () => window.removeEventListener("mousemove", handleMouseMove);
  }, []);

  return <>{children(position)}</>;
}
```

### Usage — Different Visualizations, Same Behavior

```tsx
// Visualization 1: Coordinates display
function App() {
  return (
    <MouseTracker>
      {({ x, y }) => (
        <p>Mouse position: ({x}, {y})</p>
      )}
    </MouseTracker>
  );
}

// Visualization 2: Following dot
function App() {
  return (
    <MouseTracker>
      {({ x, y }) => (
        <div
          style={{
            position: "fixed",
            left: x - 10,
            top: y - 10,
            width: 20,
            height: 20,
            borderRadius: "50%",
            background: "red",
            pointerEvents: "none",
          }}
        />
      )}
    </MouseTracker>
  );
}

// Visualization 3: Heat map
function App() {
  return (
    <MouseTracker>
      {({ x, y }) => <HeatMap center={{ x, y }} />}
    </MouseTracker>
  );
}
```

---

## Sharing Behavior Without HOCs

Render props solve the same problem as HOCs but without the wrapping/nesting issues:

### Toggle Behavior

```tsx
interface ToggleRenderProps {
  isOn: boolean;
  toggle: () => void;
  setOn: () => void;
  setOff: () => void;
}

function Toggle({
  children,
  initialOn = false,
}: {
  children: (props: ToggleRenderProps) => ReactNode;
  initialOn?: boolean;
}) {
  const [isOn, setIsOn] = useState(initialOn);

  const toggle = useCallback(() => setIsOn((prev) => !prev), []);
  const setOn = useCallback(() => setIsOn(true), []);
  const setOff = useCallback(() => setIsOn(false), []);

  return <>{children({ isOn, toggle, setOn, setOff })}</>;
}
```

### Usage

```tsx
// As a switch
<Toggle>
  {({ isOn, toggle }) => (
    <button onClick={toggle}>{isOn ? "ON" : "OFF"}</button>
  )}
</Toggle>

// As a modal controller
<Toggle>
  {({ isOn, setOn, setOff }) => (
    <>
      <button onClick={setOn}>Open Modal</button>
      {isOn && <Modal onClose={setOff}>Modal Content</Modal>}
    </>
  )}
</Toggle>

// As a dropdown
<Toggle>
  {({ isOn, toggle }) => (
    <div className="dropdown">
      <button onClick={toggle}>Menu ▼</button>
      {isOn && (
        <ul className="dropdown-menu">
          <li>Option 1</li>
          <li>Option 2</li>
        </ul>
      )}
    </div>
  )}
</Toggle>
```

---

## Window Size Render Prop

```tsx
interface WindowSize {
  width: number;
  height: number;
}

function WindowSize({ children }: { children: (size: WindowSize) => ReactNode }) {
  const [size, setSize] = useState<WindowSize>({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };

    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return <>{children(size)}</>;
}

// Usage
<WindowSize>
  {({ width }) => (
    width > 768 ? <DesktopNav /> : <MobileNav />
  )}
</WindowSize>
```

---

## When Hooks Replaced Render Props

React hooks (introduced in React 16.8) can express most render prop use cases more cleanly:

### Before: Render Props

```tsx
<MouseTracker>
  {({ x, y }) => <Cursor x={x} y={y} />}
</MouseTracker>
```

### After: Custom Hook

```tsx
function useMouse(): MousePosition {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handler = (e: MouseEvent) => {
      setPosition({ x: e.clientX, y: e.clientY });
    };
    window.addEventListener("mousemove", handler);
    return () => window.removeEventListener("mousemove", handler);
  }, []);

  return position;
}

// Usage — much cleaner
function App() {
  const { x, y } = useMouse();
  return <Cursor x={x} y={y} />;
}
```

> [!tip] Hooks are Usually Preferred
> For **behavior sharing** (data fetching, event listeners, state logic), custom hooks are cleaner and more composable. Convert render props to hooks when possible.

---

## When Render Props Still Win

Hooks can't do everything. Render props are still useful for:

### 1. Declarative Component APIs

```tsx
// Render props let you expose a component API that reads naturally
<Form onSubmit={handleSubmit}>
  {({ values, errors, handleChange }) => (
    <div>
      <input name="email" value={values.email} onChange={handleChange} />
      {errors.email && <span>{errors.email}</span>}
      <button type="submit">Submit</button>
    </div>
  )}
</Form>
```

### 2. Scoped Rendering Decisions

```tsx
// The parent controls WHAT renders based on data
<List items={users}>
  {(user) => <UserCard key={user.id} user={user} />}
</List>

// Another consumer renders differently
<List items={users}>
  {(user) => <UserRow key={user.id} user={user} />}
</List>
```

### 3. Library APIs That Need Both Behavior and Rendering Control

Libraries like **Downshift**, **React Table (legacy)**, and **Formik** use render props because they need to control both behavior AND let consumers control rendering.

---

## Render Prop vs Named Render Prop

```tsx
// Function as children (most common)
<Mouse>
  {(pos) => <Cursor {...pos} />}
</Mouse>

// Named render prop
<Mouse render={(pos) => <Cursor {...pos} />} />

// Multiple render props (for complex components)
<DataTable
  data={users}
  renderHeader={() => <th>Name</th>}
  renderRow={(user) => <td>{user.name}</td>}
  renderEmpty={() => <p>No users found</p>}
/>
```

> [!warning] Performance Caveat
> Inline functions create a new reference every render. If the render prop component is expensive, this can cause re-renders. Mitigate with `useCallback` or extract the render function.

---

## Key Takeaways

1. Render props share **behavior** between components while letting consumers control **rendering**
2. Function as `children` is the most common variant
3. **Custom hooks** replace most render prop use cases — prefer hooks for new code
4. Render props still excel for **library APIs**, **scoped rendering**, and **declarative component APIs**
5. Watch out for **inline function performance** — extract or memoize when needed
6. Render props compose well: you can nest them (though hooks compose more cleanly)
