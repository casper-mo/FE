# Jotai / Recoil — Atomic State Management

> Atomic model: state is broken into independent atoms. Components subscribe to individual atoms — no single monolithic store.

---

## What Is Atomic State?

Traditional stores (Redux, Zustand) hold all state in one object. Atomic state management takes a different approach:

- **Each piece of state is an "atom"** — independent and self-contained
- Components **subscribe to specific atoms** only
- **Derived state** is computed from atoms (like computed properties)
- **No provider required** (Jotai) or minimal setup (Recoil)

```
Traditional Store:           Atomic Model:
┌──────────────────┐        atom(count)  ──→ Counter
│  count: 0        │        atom(theme)  ──→ Header
│  theme: 'dark'   │        atom(user)   ──→ Profile
│  user: {...}     │        derived(filteredTodos) ──→ TodoList
│  todos: [...]    │
└──────────────────┘
```

---

## Jotai

### Basic Atom

```tsx
import { atom, useAtom } from 'jotai';

// Create an atom (outside of components)
const countAtom = atom(0);
const nameAtom = atom('Ali');

function Counter() {
  const [count, setCount] = useAtom(countAtom);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount((prev) => prev + 1)}>+</button>
    </div>
  );
}

function NameDisplay() {
  // useAtomValue for read-only, useSetAtom for write-only
  const name = useAtomValue(nameAtom);
  return <p>Hello, {name}</p>;
}
```

### Read-Only and Write-Only Hooks

```tsx
import { useAtomValue, useSetAtom } from 'jotai';

// Only reads — component re-renders when atom changes
const count = useAtomValue(countAtom);

// Only writes — component NEVER re-renders from this atom
const setCount = useSetAtom(countAtom);
```

> [!tip] Use `useSetAtom` in components that only trigger updates
> This is the Jotai equivalent of splitting state/dispatch contexts.

### Derived Atoms (Read-Only)

Computed state that auto-updates when dependencies change:

```tsx
const todosAtom = atom<Todo[]>([]);
const filterAtom = atom<'all' | 'active' | 'completed'>('all');

// Derived atom — recomputes when todosAtom or filterAtom changes
const filteredTodosAtom = atom((get) => {
  const todos = get(todosAtom);
  const filter = get(filterAtom);

  switch (filter) {
    case 'active':
      return todos.filter((t) => !t.completed);
    case 'completed':
      return todos.filter((t) => t.completed);
    default:
      return todos;
  }
});

// Stats derived atom
const todoStatsAtom = atom((get) => {
  const todos = get(todosAtom);
  return {
    total: todos.length,
    completed: todos.filter((t) => t.completed).length,
    active: todos.filter((t) => !t.completed).length,
  };
});
```

### Read-Write Derived Atoms

```tsx
const todosAtom = atom<Todo[]>([]);

// Writable derived atom — custom read and write logic
const addTodoAtom = atom(
  null, // no read value (write-only)
  (get, set, text: string) => {
    const newTodo: Todo = {
      id: crypto.randomUUID(),
      text,
      completed: false,
    };
    set(todosAtom, [...get(todosAtom), newTodo]);
  }
);

// Usage
function AddTodo() {
  const addTodo = useSetAtom(addTodoAtom);
  return <button onClick={() => addTodo('Learn Jotai')}>Add</button>;
}
```

### Async Atoms

```tsx
const userIdAtom = atom(1);

// Async derived atom — fetches data when userIdAtom changes
const userAtom = atom(async (get) => {
  const id = get(userIdAtom);
  const response = await fetch(`/api/users/${id}`);
  return response.json() as Promise<User>;
});

// Usage — Jotai integrates with Suspense
function UserProfile() {
  const user = useAtomValue(userAtom); // Suspends until resolved

  return <p>{user.name}</p>;
}

// Wrap in Suspense
function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <UserProfile />
    </Suspense>
  );
}
```

### Jotai Utilities

```tsx
import { atomWithStorage } from 'jotai/utils';
import { atomWithImmer } from 'jotai-immer';

// Persisted atom (localStorage)
const themeAtom = atomWithStorage('theme', 'light');

// Immer atom (mutable syntax)
const todosAtom = atomWithImmer<Todo[]>([]);

function TodoApp() {
  const [todos, setTodos] = useAtom(todosAtom);

  const addTodo = (text: string) => {
    setTodos((draft) => {
      draft.push({ id: crypto.randomUUID(), text, completed: false });
    });
  };
}
```

---

## Recoil

### Basic Atom

```tsx
import { atom, useRecoilState, RecoilRoot } from 'recoil';

// Define atoms
const countState = atom({
  key: 'countState', // Unique key (required)
  default: 0,
});

const nameState = atom({
  key: 'nameState',
  default: 'Ali',
});

// Root wrapper is required
function App() {
  return (
    <RecoilRoot>
      <Counter />
    </RecoilRoot>
  );
}

function Counter() {
  const [count, setCount] = useRecoilState(countState);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount((prev) => prev + 1)}>+</button>
    </div>
  );
}
```

### useRecoilValue and useSetRecoilState

```tsx
import { useRecoilValue, useSetRecoilState } from 'recoil';

// Read-only
const count = useRecoilValue(countState);

// Write-only — component won't re-render from this atom
const setCount = useSetRecoilState(countState);
```

### Selectors (Derived State)

```tsx
import { selector, useRecoilValue } from 'recoil';

const todosState = atom<Todo[]>({
  key: 'todosState',
  default: [],
});

const filterState = atom<'all' | 'active' | 'completed'>({
  key: 'filterState',
  default: 'all',
});

// Selector — recoil's version of derived state
const filteredTodosState = selector({
  key: 'filteredTodosState',
  get: ({ get }) => {
    const todos = get(todosState);
    const filter = get(filterState);

    switch (filter) {
      case 'active':
        return todos.filter((t) => !t.completed);
      case 'completed':
        return todos.filter((t) => t.completed);
      default:
        return todos;
    }
  },
});

// Stats selector
const todoStatsState = selector({
  key: 'todoStatsState',
  get: ({ get }) => {
    const todos = get(todosState);
    return {
      total: todos.length,
      completed: todos.filter((t) => t.completed).length,
      active: todos.filter((t) => !t.completed).length,
    };
  },
});

function TodoStats() {
  const stats = useRecoilValue(todoStatsState);
  return (
    <p>
      Total: {stats.total} | Active: {stats.active} | Done: {stats.completed}
    </p>
  );
}
```

### Async Selectors

```tsx
const currentUserQuery = selector({
  key: 'currentUserQuery',
  get: async ({ get }) => {
    const userId = get(currentUserIdState);
    const response = await fetch(`/api/users/${userId}`);
    return response.json();
  },
});

// Works with Suspense
function UserProfile() {
  const user = useRecoilValue(currentUserQuery);
  return <p>{user.name}</p>;
}
```

### Atom Families (Dynamic Atoms)

```tsx
import { atomFamily, selectorFamily } from 'recoil';

// Creates a separate atom instance for each parameter
const todoItemState = atomFamily<Todo, string>({
  key: 'todoItemState',
  default: (id) => ({
    id,
    text: '',
    completed: false,
  }),
});

// Parameterized selector
const userQuery = selectorFamily<User, number>({
  key: 'userQuery',
  get: (userId) => async () => {
    const response = await fetch(`/api/users/${userId}`);
    return response.json();
  },
});

function UserCard({ userId }: { userId: number }) {
  const user = useRecoilValue(userQuery(userId));
  return <p>{user.name}</p>;
}
```

---

## Jotai vs Recoil Comparison

| Feature | Jotai | Recoil |
|---|---|---|
| Provider | Optional | Required (`RecoilRoot`) |
| Atom keys | Not needed | Required (string keys) |
| Bundle size | ~3.5KB | ~22KB |
| API style | Minimalist | More structured |
| Derived state | `atom((get) => ...)` | `selector({ get })` |
| Async | Native (Suspense) | Native (Suspense) |
| Atom families | `atomFamily` util | `atomFamily` built-in |
| Persistence | `atomWithStorage` | Custom effects |
| Maintenance | Actively maintained | Slower updates (Meta project) |
| TypeScript | Excellent | Good |
| Devtools | `jotai-devtools` | `RecoilDevTools` |

> [!tip] Which to choose?
> - **Jotai** — simpler API, smaller bundle, no provider, more active community
> - **Recoil** — if already using it, or need atom families/effects heavily
> - In 2024+, **Jotai is generally preferred** over Recoil

---

## When Atomic State Is Better Than Global Stores

| Scenario | Why Atomic |
|---|---|
| Many independent UI states | Each atom = isolated subscription |
| Fine-grained re-renders matter | Components only subscribe to what they use |
| Bottom-up state design | Start with small atoms, compose upward |
| Concurrent mode / Suspense | First-class async atom support |
| Rapid prototyping | Zero boilerplate to add new state |

| Scenario | Why Global Store Instead |
|---|---|
| Complex state transitions | Reducers are more predictable |
| Middleware needs (logging, analytics) | Redux/Zustand middleware |
| Team conventions / consistency | Redux enforces patterns |
| DevTools are critical | Redux DevTools are more mature |

---

## Key Takeaways

| Concept | Details |
|---|---|
| Atom | Independent unit of state; components subscribe individually |
| Derived/Selector | Computed from other atoms; auto-updates |
| Async atoms | First-class async support with Suspense |
| No monolithic store | State is distributed, not centralized |
| Jotai preferred | Simpler, smaller, no keys, no provider |
| `useAtomValue` / `useSetAtom` | Read-only/write-only for performance |

---

## Related Notes

- [[Zustand]] — when you want a centralized store
- [[Context-API]] — React's built-in sharing mechanism
- [[Choosing-State-Solution]] — decision framework
