# Context API

> React's built-in mechanism for sharing state across the component tree without prop-drilling. Powerful, but comes with performance foot-guns.

---

## Core API

### createContext + Provider + useContext

```tsx
import { createContext, useContext, useState, type ReactNode } from 'react';

// 1. Create context with a default value
type ThemeContextType = {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextType | null>(null);

// 2. Create a Provider component
function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  const toggleTheme = () => setTheme(prev => (prev === 'light' ? 'dark' : 'light'));

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3. Custom hook for consuming (with null check)
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
}

// 4. Usage in components
function Header() {
  const { theme, toggleTheme } = useTheme();
  return (
    <header className={theme}>
      <button onClick={toggleTheme}>Toggle</button>
    </header>
  );
}
```

> [!tip] Always create a custom hook
> Wrapping `useContext` in a custom hook like `useTheme()`:
> - Adds the null check automatically
> - Provides a better error message
> - Keeps import paths cleaner

---

## The Performance Pitfall

### Problem: ALL consumers re-render when the value changes

```tsx
const AppContext = createContext<{
  user: User;
  theme: string;
  notifications: Notification[];
  setUser: (u: User) => void;
  setTheme: (t: string) => void;
} | null>(null);

function AppProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User>(defaultUser);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState<Notification[]>([]);

  // ❌ PROBLEM: A new object is created on EVERY render
  // Every consumer re-renders even if only `theme` changed
  return (
    <AppContext.Provider value={{ user, theme, notifications, setUser, setTheme }}>
      {children}
    </AppContext.Provider>
  );
}
```

When `theme` changes:
- Components using only `user` → **re-render unnecessarily** ❌
- Components using only `notifications` → **re-render unnecessarily** ❌
- **ALL consumers** of `AppContext` re-render

---

## Solution 1: Split Contexts

The most effective solution — separate concerns into distinct contexts.

```tsx
// ✅ Separate contexts for separate concerns
const UserContext = createContext<UserContextType | null>(null);
const ThemeContext = createContext<ThemeContextType | null>(null);
const NotificationContext = createContext<NotificationContextType | null>(null);

function AppProviders({ children }: { children: ReactNode }) {
  return (
    <UserProvider>
      <ThemeProvider>
        <NotificationProvider>
          {children}
        </NotificationProvider>
      </ThemeProvider>
    </UserProvider>
  );
}
```

Now when `theme` changes:
- Only components using `useTheme()` re-render ✅
- Components using `useUser()` are unaffected ✅

---

## Solution 2: Memoize the Context Value

Prevent the value object from being recreated on every render:

```tsx
function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState('light');
  const toggleTheme = useCallback(
    () => setTheme(prev => (prev === 'light' ? 'dark' : 'light')),
    []
  );

  // ✅ Memoize the value — only changes when `theme` actually changes
  const value = useMemo(() => ({ theme, toggleTheme }), [theme, toggleTheme]);

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

> [!warning] This is necessary but NOT sufficient
> `useMemo` prevents unnecessary re-renders caused by **parent re-renders**, but ALL consumers still re-render when the context value itself changes. **Splitting contexts** is the real fix.

---

## Solution 3: Separate State and Dispatch Contexts

Components that only **trigger actions** don't need to re-render when **state changes**.

```tsx
const StateContext = createContext<AppState>(initialState);
const DispatchContext = createContext<React.Dispatch<Action>>(() => {});

function AppProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(appReducer, initialState);

  return (
    <DispatchContext.Provider value={dispatch}>
      <StateContext.Provider value={state}>
        {children}
      </StateContext.Provider>
    </DispatchContext.Provider>
  );
}

// A button that only dispatches — never re-renders on state change
function LogoutButton() {
  const dispatch = useContext(DispatchContext); // ✅ dispatch is stable
  return <button onClick={() => dispatch({ type: 'LOGOUT' })}>Logout</button>;
}
```

---

## Solution 4: Use a Selector Pattern (with `use-context-selector`)

```tsx
import { createContext, useContextSelector } from 'use-context-selector';

const AppContext = createContext<AppState>(initialState);

// ✅ Component only re-renders when `user.name` changes
function UserName() {
  const name = useContextSelector(AppContext, state => state.user.name);
  return <span>{name}</span>;
}
```

> [!note] `use-context-selector` is a third-party library
> React doesn't natively support selectors for context. This library implements it using `useRef` + subscription internally.

---

## Context + useReducer Pattern

A common lightweight state management approach:

```tsx
// types.ts
type State = {
  items: Item[];
  filter: 'all' | 'active' | 'completed';
  loading: boolean;
};

type Action =
  | { type: 'ADD_ITEM'; payload: Item }
  | { type: 'TOGGLE_ITEM'; payload: string }
  | { type: 'SET_FILTER'; payload: State['filter'] }
  | { type: 'SET_LOADING'; payload: boolean };

// reducer.ts
function appReducer(state: State, action: Action): State {
  switch (action.type) {
    case 'ADD_ITEM':
      return { ...state, items: [...state.items, action.payload] };
    case 'TOGGLE_ITEM':
      return {
        ...state,
        items: state.items.map(item =>
          item.id === action.payload
            ? { ...item, completed: !item.completed }
            : item
        ),
      };
    case 'SET_FILTER':
      return { ...state, filter: action.payload };
    case 'SET_LOADING':
      return { ...state, loading: action.payload };
    default:
      return state;
  }
}

// context.tsx
const AppStateContext = createContext<State | null>(null);
const AppDispatchContext = createContext<React.Dispatch<Action> | null>(null);

export function AppProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(appReducer, {
    items: [],
    filter: 'all',
    loading: false,
  });

  return (
    <AppStateContext.Provider value={state}>
      <AppDispatchContext.Provider value={dispatch}>
        {children}
      </AppDispatchContext.Provider>
    </AppStateContext.Provider>
  );
}

export function useAppState() {
  const ctx = useContext(AppStateContext);
  if (!ctx) throw new Error('useAppState must be used within AppProvider');
  return ctx;
}

export function useAppDispatch() {
  const ctx = useContext(AppDispatchContext);
  if (!ctx) throw new Error('useAppDispatch must be used within AppProvider');
  return ctx;
}
```

---

## When NOT to Use Context

| Scenario | Why Not | Alternative |
|---|---|---|
| High-frequency updates (mouse position, animations) | Every consumer re-renders on every change | `useRef`, Zustand, Jotai |
| Large global stores | Performance degrades with many consumers | Zustand, Redux Toolkit |
| Server state (API data) | Missing caching, dedup, revalidation | TanStack Query, SWR |
| Deeply nested component communication | Prop drilling is fine for 2-3 levels | Component composition |

> [!caution] Context is NOT a state management library
> It's a **dependency injection** mechanism. It solves prop drilling, not state management. For real state management, pair it with `useReducer` or use an external library.

---

## Common Mistakes

### 1. Putting Everything in One Context

```tsx
// ❌ Mega context — every consumer re-renders on any change
const AppContext = createContext({
  user, theme, cart, notifications, locale, settings,
});
```

### 2. Forgetting to Memoize

```tsx
// ❌ Creates new object every render
<MyContext.Provider value={{ data, update }}>

// ✅ Memoize
const value = useMemo(() => ({ data, update }), [data, update]);
<MyContext.Provider value={value}>
```

### 3. Using Context for Frequently Changing Values

```tsx
// ❌ Mouse position updates 60 times/second — death by re-render
<MouseContext.Provider value={{ x, y }}>
```

---

## Key Takeaways

| Concept | Details |
|---|---|
| Purpose | Avoid prop drilling, not full state management |
| Re-render behavior | ALL consumers re-render when value changes |
| Split contexts | Separate unrelated state into different contexts |
| Memoize value | `useMemo` the provider value to avoid reference changes |
| State + Dispatch | Split into two contexts for performance |
| Frequency limit | Not suitable for high-frequency updates |
| Custom hooks | Always wrap `useContext` with a null-check custom hook |

---

## Related Notes

- [[useReducer]] — pairs well with Context
- [[Zustand]] — when Context performance isn't enough
- [[Choosing-State-Solution]] — decision framework
