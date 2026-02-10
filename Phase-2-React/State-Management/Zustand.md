# Zustand

> A small, fast, scalable state management library. No providers, no boilerplate, surgical re-renders via selectors.

---

## Why Zustand?

- **Minimal API** — one function: `create()`
- **No Provider wrapper** needed
- **Selector-based** — components only re-render when their selected state changes
- **~1KB** gzipped
- **Works outside React** — vanilla JS, middleware, subscriptions
- **TypeScript-first**

---

## Creating a Store

```tsx
import { create } from 'zustand';

type CounterStore = {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
  incrementBy: (amount: number) => void;
};

const useCounterStore = create<CounterStore>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
  incrementBy: (amount) => set((state) => ({ count: state.count + amount })),
}));
```

---

## Using the Store in Components

### ❌ Without Selectors (re-renders on ANY state change)

```tsx
function Counter() {
  // ❌ Subscribes to the entire store — re-renders when anything changes
  const store = useCounterStore();
  return <p>{store.count}</p>;
}
```

### ✅ With Selectors (surgical re-renders)

```tsx
function Counter() {
  // ✅ Only re-renders when `count` changes
  const count = useCounterStore((state) => state.count);
  return <p>{count}</p>;
}

function Controls() {
  // ✅ Actions are stable — this component never re-renders
  const increment = useCounterStore((state) => state.increment);
  const decrement = useCounterStore((state) => state.decrement);

  return (
    <div>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  );
}
```

> [!important] Selector Rule
> Always select the minimal state you need. Zustand uses **referential equality** (`===`) by default to decide if a re-render is needed.

### Selecting Multiple Values

```tsx
// Option 1: Multiple selectors
const count = useCounterStore((s) => s.count);
const increment = useCounterStore((s) => s.increment);

// Option 2: Object selector with shallow comparison
import { useShallow } from 'zustand/react/shallow';

const { count, increment } = useCounterStore(
  useShallow((state) => ({ count: state.count, increment: state.increment }))
);
```

---

## Real-World Store Example

```tsx
import { create } from 'zustand';

type Todo = { id: string; text: string; completed: boolean };

type TodoStore = {
  todos: Todo[];
  filter: 'all' | 'active' | 'completed';
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
  deleteTodo: (id: string) => void;
  setFilter: (filter: TodoStore['filter']) => void;
  filteredTodos: () => Todo[];
};

const useTodoStore = create<TodoStore>((set, get) => ({
  todos: [],
  filter: 'all',

  addTodo: (text) =>
    set((state) => ({
      todos: [
        ...state.todos,
        { id: crypto.randomUUID(), text, completed: false },
      ],
    })),

  toggleTodo: (id) =>
    set((state) => ({
      todos: state.todos.map((t) =>
        t.id === id ? { ...t, completed: !t.completed } : t
      ),
    })),

  deleteTodo: (id) =>
    set((state) => ({
      todos: state.todos.filter((t) => t.id !== id),
    })),

  setFilter: (filter) => set({ filter }),

  // `get()` accesses current state outside of `set()`
  filteredTodos: () => {
    const { todos, filter } = get();
    switch (filter) {
      case 'active':
        return todos.filter((t) => !t.completed);
      case 'completed':
        return todos.filter((t) => t.completed);
      default:
        return todos;
    }
  },
}));
```

---

## Async Actions

```tsx
type AuthStore = {
  user: User | null;
  loading: boolean;
  error: string | null;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
};

const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  loading: false,
  error: null,

  login: async (email, password) => {
    set({ loading: true, error: null });
    try {
      const response = await fetch('/api/login', {
        method: 'POST',
        body: JSON.stringify({ email, password }),
      });
      const user = await response.json();
      set({ user, loading: false });
    } catch (error) {
      set({ error: (error as Error).message, loading: false });
    }
  },

  logout: () => set({ user: null }),
}));
```

---

## Middleware

### Devtools

```tsx
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

const useStore = create<StoreType>()(
  devtools(
    (set) => ({
      count: 0,
      increment: () =>
        set(
          (state) => ({ count: state.count + 1 }),
          false,
          'increment' // Action name visible in Redux DevTools
        ),
    }),
    { name: 'CounterStore' }
  )
);
```

### Persist (localStorage / sessionStorage)

```tsx
import { persist } from 'zustand/middleware';

const useSettingsStore = create<SettingsStore>()(
  persist(
    (set) => ({
      theme: 'light',
      language: 'en',
      setTheme: (theme: string) => set({ theme }),
      setLanguage: (language: string) => set({ language }),
    }),
    {
      name: 'settings-storage', // localStorage key
      // Optional: customize storage
      // storage: createJSONStorage(() => sessionStorage),
      // Optional: only persist certain fields
      partialize: (state) => ({ theme: state.theme, language: state.language }),
    }
  )
);
```

### Immer (mutable syntax for updates)

```tsx
import { immer } from 'zustand/middleware/immer';

const useTodoStore = create<TodoStore>()(
  immer((set) => ({
    todos: [],
    addTodo: (text) =>
      set((state) => {
        // ✅ Mutate directly — Immer handles immutability
        state.todos.push({
          id: crypto.randomUUID(),
          text,
          completed: false,
        });
      }),
    toggleTodo: (id) =>
      set((state) => {
        const todo = state.todos.find((t) => t.id === id);
        if (todo) todo.completed = !todo.completed;
      }),
  }))
);
```

### Combining Middleware

```tsx
const useStore = create<StoreType>()(
  devtools(
    persist(
      immer((set) => ({
        // ... store definition
      })),
      { name: 'my-storage' }
    ),
    { name: 'MyStore' }
  )
);
```

> [!note] Middleware order matters
> Apply from **inside out**: `immer` → `persist` → `devtools`

---

## Subscribing Outside React

Zustand stores work outside of React components — useful for logging, analytics, or side effects.

```tsx
// Subscribe to all state changes
const unsubscribe = useCounterStore.subscribe((state) => {
  console.log('State changed:', state);
});

// Subscribe to specific slice
const unsubscribe = useCounterStore.subscribe(
  (state) => state.count,
  (count, prevCount) => {
    console.log(`Count changed from ${prevCount} to ${count}`);
  }
);

// Read state outside React
const currentCount = useCounterStore.getState().count;

// Update state outside React
useCounterStore.setState({ count: 42 });
```

---

## Multiple Stores vs Single Store

### Multiple Stores (recommended)

```tsx
const useAuthStore = create<AuthStore>((set) => ({ /* ... */ }));
const useCartStore = create<CartStore>((set) => ({ /* ... */ }));
const useUIStore = create<UIStore>((set) => ({ /* ... */ }));
```

### When to Use Single Store

- When state slices are tightly coupled
- When you need transactional updates across slices

### Slices Pattern (for large single stores)

```tsx
type AuthSlice = { user: User | null; login: () => void };
type CartSlice = { items: Item[]; addItem: (item: Item) => void };

const createAuthSlice: StateCreator<AuthSlice & CartSlice, [], [], AuthSlice> = (set) => ({
  user: null,
  login: () => set({ user: { name: 'Ali' } }),
});

const createCartSlice: StateCreator<AuthSlice & CartSlice, [], [], CartSlice> = (set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
});

const useStore = create<AuthSlice & CartSlice>()((...a) => ({
  ...createAuthSlice(...a),
  ...createCartSlice(...a),
}));
```

---

## Zustand vs Redux Toolkit

| Feature | Zustand | Redux Toolkit |
|---|---|---|
| Bundle size | ~1KB | ~11KB |
| Boilerplate | Minimal | Moderate (slices, store config) |
| Provider needed | No | Yes |
| DevTools | Middleware | Built-in |
| Middleware | Composable | RTK middleware |
| Server state | Pair with TanStack Query | RTK Query built-in |
| Learning curve | Low | Medium |
| Best for | Small–medium apps | Large apps, teams |

---

## Key Takeaways

| Concept | Details |
|---|---|
| `create()` | Single function to define store with state + actions |
| Selectors | Use `(state) => state.x` for surgical re-renders |
| `useShallow` | For selecting multiple values as an object |
| `set()` | Update state (auto-merges top level) |
| `get()` | Read current state inside actions |
| Middleware | `devtools`, `persist`, `immer` — compose inside-out |
| No Provider | Works anywhere — components, utilities, tests |
| Outside React | `getState()`, `setState()`, `subscribe()` |

---

## Related Notes

- [[Context-API]] — built-in React alternative
- [[Redux-Toolkit]] — enterprise-scale alternative
- [[Choosing-State-Solution]] — when to use Zustand
