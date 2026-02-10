# useReducer

> For complex state logic where `useState` becomes unwieldy. Inspired by the Redux pattern: `(state, action) => newState`.

---

## When to Prefer useReducer Over useState

| Use `useState` when... | Use `useReducer` when... |
|---|---|
| State is a single primitive | State is an object or array |
| Few, simple updates | Many update actions with different logic |
| Updates are independent | Next state depends on previous state |
| No action "types" needed | You want named, dispatchable actions |

---

## Basic Pattern

```tsx
import { useReducer } from 'react';

type State = { count: number };
type Action = { type: 'increment' } | { type: 'decrement' } | { type: 'reset' };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return { count: 0 };
    default:
      throw new Error(`Unknown action type`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

---

## Action Types and Payloads

Actions carry a `type` (what happened) and an optional `payload` (the data).

```tsx
type Action =
  | { type: 'SET_NAME'; payload: string }
  | { type: 'SET_AGE'; payload: number }
  | { type: 'TOGGLE_ACTIVE' }
  | { type: 'RESET' };

type State = {
  name: string;
  age: number;
  active: boolean;
};

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'SET_NAME':
      return { ...state, name: action.payload };
    case 'SET_AGE':
      return { ...state, age: action.payload };
    case 'TOGGLE_ACTIVE':
      return { ...state, active: !state.active };
    case 'RESET':
      return initialState;
    default:
      return state;
  }
}
```

> [!tip] Naming convention
> Action types are commonly `UPPER_SNAKE_CASE` or `camelCase`. Pick one and stay consistent.

---

## Initial State and Lazy Initialization

### Standard Initialization

```tsx
const initialState: State = { count: 0 };
const [state, dispatch] = useReducer(reducer, initialState);
```

### Lazy Initialization

The third argument to `useReducer` is an `init` function — useful when computing initial state is expensive.

```tsx
function init(initialCount: number): State {
  // Expensive computation or localStorage read
  const saved = localStorage.getItem('count');
  return { count: saved ? parseInt(saved) : initialCount };
}

function Counter({ initialCount }: { initialCount: number }) {
  const [state, dispatch] = useReducer(reducer, initialCount, init);
  //                                              ↑ arg       ↑ init fn
  // init(initialCount) is called only on first render
  return <p>{state.count}</p>;
}
```

---

## Example: Todo List

```tsx
type Todo = {
  id: string;
  text: string;
  completed: boolean;
};

type State = { todos: Todo[] };

type Action =
  | { type: 'ADD'; payload: string }
  | { type: 'TOGGLE'; payload: string }
  | { type: 'DELETE'; payload: string }
  | { type: 'CLEAR_COMPLETED' };

function todoReducer(state: State, action: Action): State {
  switch (action.type) {
    case 'ADD':
      return {
        todos: [
          ...state.todos,
          { id: crypto.randomUUID(), text: action.payload, completed: false },
        ],
      };

    case 'TOGGLE':
      return {
        todos: state.todos.map(todo =>
          todo.id === action.payload
            ? { ...todo, completed: !todo.completed }
            : todo
        ),
      };

    case 'DELETE':
      return {
        todos: state.todos.filter(todo => todo.id !== action.payload),
      };

    case 'CLEAR_COMPLETED':
      return {
        todos: state.todos.filter(todo => !todo.completed),
      };

    default:
      return state;
  }
}

function TodoApp() {
  const [state, dispatch] = useReducer(todoReducer, { todos: [] });
  const [input, setInput] = useState('');

  const handleAdd = () => {
    if (input.trim()) {
      dispatch({ type: 'ADD', payload: input.trim() });
      setInput('');
    }
  };

  return (
    <div>
      <input value={input} onChange={e => setInput(e.target.value)} />
      <button onClick={handleAdd}>Add</button>

      {state.todos.map(todo => (
        <div key={todo.id}>
          <span
            style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}
            onClick={() => dispatch({ type: 'TOGGLE', payload: todo.id })}
          >
            {todo.text}
          </span>
          <button onClick={() => dispatch({ type: 'DELETE', payload: todo.id })}>
            ×
          </button>
        </div>
      ))}

      <button onClick={() => dispatch({ type: 'CLEAR_COMPLETED' })}>
        Clear Completed
      </button>
    </div>
  );
}
```

---

## Example: Form State

Perfect for forms with many fields and validation.

```tsx
type FormState = {
  values: { email: string; password: string; name: string };
  errors: { email?: string; password?: string; name?: string };
  isSubmitting: boolean;
  isValid: boolean;
};

type FormAction =
  | { type: 'SET_FIELD'; field: string; value: string }
  | { type: 'SET_ERROR'; field: string; error: string }
  | { type: 'CLEAR_ERRORS' }
  | { type: 'SUBMIT_START' }
  | { type: 'SUBMIT_SUCCESS' }
  | { type: 'SUBMIT_FAILURE'; errors: Record<string, string> };

const initialFormState: FormState = {
  values: { email: '', password: '', name: '' },
  errors: {},
  isSubmitting: false,
  isValid: false,
};

function formReducer(state: FormState, action: FormAction): FormState {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        values: { ...state.values, [action.field]: action.value },
        errors: { ...state.errors, [action.field]: undefined },
      };
    case 'SET_ERROR':
      return {
        ...state,
        errors: { ...state.errors, [action.field]: action.error },
      };
    case 'CLEAR_ERRORS':
      return { ...state, errors: {} };
    case 'SUBMIT_START':
      return { ...state, isSubmitting: true, errors: {} };
    case 'SUBMIT_SUCCESS':
      return { ...initialFormState };
    case 'SUBMIT_FAILURE':
      return { ...state, isSubmitting: false, errors: action.errors };
    default:
      return state;
  }
}
```

---

## Combining useReducer + useContext

This pattern is a lightweight alternative to Redux.

```tsx
// store.tsx
import { createContext, useContext, useReducer, type ReactNode } from 'react';

type State = { count: number; theme: 'light' | 'dark' };
type Action =
  | { type: 'INCREMENT' }
  | { type: 'TOGGLE_THEME' };

const initialState: State = { count: 0, theme: 'light' };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'INCREMENT':
      return { ...state, count: state.count + 1 };
    case 'TOGGLE_THEME':
      return { ...state, theme: state.theme === 'light' ? 'dark' : 'light' };
    default:
      return state;
  }
}

const StateContext = createContext<State>(initialState);
const DispatchContext = createContext<React.Dispatch<Action>>(() => {});

export function StoreProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

export const useAppState = () => useContext(StateContext);
export const useAppDispatch = () => useContext(DispatchContext);
```

```tsx
// Component usage
function Header() {
  const { theme } = useAppState();
  const dispatch = useAppDispatch();

  return (
    <header className={theme}>
      <button onClick={() => dispatch({ type: 'TOGGLE_THEME' })}>
        Toggle Theme
      </button>
    </header>
  );
}
```

> [!important] Why split State and Dispatch contexts?
> Components that only dispatch actions (don't read state) won't re-render when state changes. This is a key performance optimization.

---

## TypeScript: Discriminated Union Pattern

The most type-safe way to define actions:

```tsx
// Actions are a discriminated union on `type`
type Action =
  | { type: 'SET_USER'; payload: User }
  | { type: 'LOGOUT' }
  | { type: 'SET_ERROR'; payload: string };

// TypeScript narrows the payload type inside each case
function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'SET_USER':
      // action.payload is typed as `User` here ✅
      return { ...state, user: action.payload, error: null };
    case 'LOGOUT':
      // No payload available here ✅
      return { ...state, user: null };
    case 'SET_ERROR':
      // action.payload is typed as `string` here ✅
      return { ...state, error: action.payload };
  }
}
```

---

## Key Takeaways

| Concept | Details |
|---|---|
| Reducer pattern | Pure function: `(state, action) => newState` |
| Dispatch | Triggers state transitions via action objects |
| Lazy init | 3rd arg to `useReducer` — function to compute initial state |
| + Context | Split state/dispatch into separate contexts for performance |
| TypeScript | Use discriminated unions for exhaustive, type-safe action handling |
| Testability | Reducers are pure functions — trivial to unit test |

---

## Related Notes

- [[useState]] — simpler state management
- [[Context-API]] — sharing state across the tree
- [[Redux-Toolkit]] — when useReducer + Context isn't enough
