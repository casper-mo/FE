# Higher-Order Components (HOC)

## Overview

A **Higher-Order Component** is a function that takes a component and returns a **new component** with additional behavior or data. HOCs are a pattern for **reusing component logic**, derived from functional programming's higher-order functions.

---

## What is an HOC?

```tsx
// A higher-order function
const double = (fn) => (x) => fn(x) * 2;

// A higher-order component
const withTheme = (Component) => (props) => {
  const theme = useTheme();
  return <Component {...props} theme={theme} />;
};
```

### The Shape

```tsx
function withSomething<P>(WrappedComponent: React.ComponentType<P>) {
  return function WithSomething(props: Omit<P, "injectedProp">) {
    const injectedValue = useSomeLogic();
    return <WrappedComponent {...(props as P)} injectedProp={injectedValue} />;
  };
}
```

---

## Example: `withAuth`

Protect routes by checking authentication:

```tsx
import { useNavigate } from "react-router-dom";

interface WithAuthProps {
  user: User;
}

function withAuth<P extends WithAuthProps>(
  WrappedComponent: React.ComponentType<P>
) {
  return function WithAuth(props: Omit<P, keyof WithAuthProps>) {
    const { user, isLoading } = useAuth();
    const navigate = useNavigate();

    useEffect(() => {
      if (!isLoading && !user) {
        navigate("/login");
      }
    }, [user, isLoading, navigate]);

    if (isLoading) return <LoadingSpinner />;
    if (!user) return null;

    return <WrappedComponent {...(props as P)} user={user} />;
  };
}

// Usage
function DashboardPage({ user }: WithAuthProps) {
  return <h1>Welcome, {user.name}</h1>;
}

const ProtectedDashboard = withAuth(DashboardPage);

// In routes:
<Route path="/dashboard" element={<ProtectedDashboard />} />
```

---

## Example: `withTheme`

```tsx
interface WithThemeProps {
  theme: Theme;
}

function withTheme<P extends WithThemeProps>(
  WrappedComponent: React.ComponentType<P>
) {
  return function WithTheme(props: Omit<P, keyof WithThemeProps>) {
    const theme = useContext(ThemeContext);
    return <WrappedComponent {...(props as P)} theme={theme} />;
  };
}

// Usage
function Card({ theme, title }: WithThemeProps & { title: string }) {
  return (
    <div style={{ background: theme.cardBg, color: theme.textColor }}>
      <h2>{title}</h2>
    </div>
  );
}

const ThemedCard = withTheme(Card);

// Consumer just passes title — theme is injected
<ThemedCard title="Hello World" />
```

---

## Example: `withLoading`

```tsx
interface WithLoadingProps {
  isLoading: boolean;
}

function withLoading<P extends object>(
  WrappedComponent: React.ComponentType<P>,
  LoadingComponent: React.ComponentType = DefaultSpinner
) {
  return function WithLoading(props: P & WithLoadingProps) {
    const { isLoading, ...rest } = props;

    if (isLoading) return <LoadingComponent />;
    return <WrappedComponent {...(rest as P)} />;
  };
}

// Usage
const UserListWithLoading = withLoading(UserList);

<UserListWithLoading
  users={users}
  isLoading={isLoading}
/>
```

---

## Example: `withErrorBoundary`

```tsx
function withErrorBoundary<P extends object>(
  WrappedComponent: React.ComponentType<P>,
  FallbackComponent: React.ComponentType<{ error: Error }>
) {
  return function WithErrorBoundary(props: P) {
    return (
      <ErrorBoundary fallback={(error) => <FallbackComponent error={error} />}>
        <WrappedComponent {...props} />
      </ErrorBoundary>
    );
  };
}

// Usage
const SafeDashboard = withErrorBoundary(Dashboard, DashboardError);
```

---

## Composing Multiple HOCs

```tsx
// Composing HOCs
const EnhancedDashboard = withAuth(
  withTheme(
    withLoading(Dashboard)
  )
);

// Or with a compose utility
import { compose } from "lodash/fp";

const enhance = compose(
  withAuth,
  withTheme,
  withLoading
);

const EnhancedDashboard = enhance(Dashboard);
```

> [!warning] Wrapper Hell
> Each HOC adds a wrapper component to the tree. With 5+ HOCs, debugging becomes difficult — the component tree is deeply nested with `WithAuth(WithTheme(WithLoading(Dashboard)))`.

---

## Common Pitfalls

### 1. Prop Collision

```tsx
// ❌ Both HOCs inject a `data` prop — collision!
const Enhanced = withUserData(withProductData(Component));
// Component receives { data: ??? } — which data?

// ✅ Use specific prop names
function withUserData(C) {
  return (props) => {
    const userData = useFetch("/api/user");
    return <C {...props} userData={userData} />;
  };
}
```

### 2. Ref Forwarding

HOCs break `ref` because `ref` isn't a real prop:

```tsx
// ❌ ref won't reach the inner component
const EnhancedInput = withTheme(Input);
<EnhancedInput ref={inputRef} /> // ref points to HOC wrapper, not Input

// ✅ Use forwardRef
function withTheme<P extends WithThemeProps>(
  WrappedComponent: React.ComponentType<P>
) {
  const WithTheme = forwardRef<any, Omit<P, keyof WithThemeProps>>(
    (props, ref) => {
      const theme = useContext(ThemeContext);
      return <WrappedComponent {...(props as P)} theme={theme} ref={ref} />;
    }
  );

  WithTheme.displayName = `WithTheme(${getDisplayName(WrappedComponent)})`;
  return WithTheme;
}
```

### 3. displayName

Without `displayName`, React DevTools shows `Anonymous` or `WithTheme`:

```tsx
function withTheme(WrappedComponent) {
  function WithTheme(props) {
    // ...
  }

  // Set displayName for DevTools
  WithTheme.displayName = `WithTheme(${
    WrappedComponent.displayName || WrappedComponent.name || "Component"
  })`;

  return WithTheme;
}
```

### 4. Static Methods Are Lost

```tsx
function MyComponent() { /* ... */ }
MyComponent.getServerSideProps = async () => { /* ... */ };

const Enhanced = withAuth(MyComponent);
Enhanced.getServerSideProps; // undefined!

// Fix: Copy static methods
import hoistNonReactStatics from "hoist-non-react-statics";

function withAuth(WrappedComponent) {
  function WithAuth(props) { /* ... */ }
  hoistNonReactStatics(WithAuth, WrappedComponent);
  return WithAuth;
}
```

---

## HOC vs Hooks Comparison

| Aspect | HOC | Hook |
|---|---|---|
| **Syntax** | Function wrapping component | Function called in component |
| **Composability** | Wrap → deeply nested | Call multiple hooks flat |
| **Prop collision** | Risk of overwriting | No collision — you name the variables |
| **Ref forwarding** | Requires forwardRef | Not an issue |
| **DevTools** | Wrapper components pollute tree | Clean tree |
| **Static methods** | Lost (need hoist-non-react-statics) | Not an issue |
| **Type safety** | Complex generics | Straightforward |
| **Conditional usage** | Cannot use conditionally | Cannot use conditionally (Rules of Hooks) |

### Migrating HOC to Hook

```tsx
// HOC
const withWindowSize = (Component) => (props) => {
  const size = useWindowSizeLogic();
  return <Component {...props} windowSize={size} />;
};

const EnhancedComponent = withWindowSize(MyComponent);

// Hook (preferred)
function useWindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 });
  useEffect(() => {
    const handler = () => setSize({ width: innerWidth, height: innerHeight });
    window.addEventListener("resize", handler);
    handler();
    return () => window.removeEventListener("resize", handler);
  }, []);
  return size;
}

function MyComponent() {
  const { width, height } = useWindowSize(); // Clean!
  return <div>Window: {width}x{height}</div>;
}
```

---

## When HOCs Are Still Useful

Despite hooks being preferred, HOCs still have use cases:

1. **Class components** — hooks don't work in class components
2. **Wrapping with providers/boundaries** — `withErrorBoundary`, `withProviders`
3. **Library patterns** — some libraries still use HOCs (e.g., Redux `connect`)
4. **Route-level concerns** — `withAuth` for protecting entire routes
5. **Cross-cutting concerns** applied to many components at once

> [!tip] Modern Recommendation
> Use **custom hooks** for sharing behavior. Use **HOCs** only when you need to wrap a component (error boundaries, providers) or when working with class components.

---

## Key Takeaways

1. HOCs are functions that take a component and return an **enhanced** component
2. They're useful for **cross-cutting concerns**: auth, theming, error handling, logging
3. Watch out for: **prop collision**, **ref forwarding**, **displayName**, **static methods**
4. **Custom hooks** solve most HOC use cases more cleanly
5. HOCs still make sense for **wrapping** (boundaries, providers) and **class components**
6. Use `forwardRef` and `displayName` when building HOCs
7. Avoid deep HOC composition — prefer hooks for composability
