# Choosing the Right State Management Solution

> There is no single "best" state management tool. The right choice depends on what **kind of state** you're managing and the **scale** of your project.

---

## The 5 Categories of State

| Category | What It Is | Examples | Tools |
|---|---|---|---|
| **Local State** | Belongs to a single component | Toggle, form input, accordion open | `useState`, `useReducer` |
| **Shared State** | Client state used by multiple components | Theme, auth, sidebar, cart | Context, Zustand, Redux, Jotai |
| **Server State** | Data from an API that needs caching | User profile, posts, products | TanStack Query, SWR, RTK Query |
| **URL State** | State reflected in the URL | Filters, pagination, sort, search | `useSearchParams`, `nuqs` |
| **Form State** | Form values, validation, submission | Login form, multi-step wizard | React Hook Form, Formik |

> [!important] Key Insight
> Most "state management problems" are actually **server state** problems. If you find yourself putting API data into Redux/Zustand, you probably want TanStack Query instead.

---

## Decision Flowchart

```
Is the state from an API / server?
├── YES → TanStack Query / SWR / RTK Query
│
└── NO → Does it affect the URL? (filters, pagination, search)
    ├── YES → useSearchParams / nuqs
    │
    └── NO → Is it form data?
        ├── YES → React Hook Form
        │
        └── NO → Is it used by only one component?
            ├── YES → useState / useReducer
            │
            └── NO → How many components share it?
                ├── 2-3 nearby → Lift state up / Composition
                ├── Many, low frequency → Context + useReducer
                └── Many, high frequency → Zustand / Jotai / Redux
```

---

## Detailed Decision Guide

### Local State: useState vs useReducer

```
Is the state a single value (boolean, string, number)?
├── YES → useState
│
└── NO → Are there multiple related values or complex transitions?
    ├── YES → useReducer
    └── NO → useState (with objects/arrays + spread)
```

| Scenario | Choice |
|---|---|
| Toggle boolean | `useState` |
| Counter | `useState` |
| Form with 2-3 fields | `useState` |
| Form with 5+ fields and validation | `useReducer` |
| State machine (loading → success → error) | `useReducer` |

### Shared Client State

| Factor | Context | Zustand | Redux Toolkit | Jotai |
|---|---|---|---|---|
| **When to use** | Low-frequency, small scope | Small-to-medium app | Large app, big team | Fine-grained subscriptions |
| **Bundle size** | 0 (built-in) | ~1KB | ~11KB | ~3.5KB |
| **Re-render control** | ❌ All consumers | ✅ Selector-based | ✅ Selector-based | ✅ Atom-based |
| **DevTools** | ❌ None | ✅ Via middleware | ✅ Built-in | ✅ Via package |
| **Provider needed** | ✅ Yes | ❌ No | ✅ Yes | ❌ Optional |
| **Middleware** | ❌ None | ✅ Composable | ✅ Rich ecosystem | ✅ Via utils |
| **Learning curve** | Low | Low | Medium | Low |
| **Boilerplate** | Low | Minimal | Moderate | Minimal |
| **Persistence** | Manual | `persist` middleware | Manual / RTK | `atomWithStorage` |
| **TypeScript** | Good | Excellent | Excellent | Excellent |

### Server State

| Factor | TanStack Query | SWR | RTK Query |
|---|---|---|---|
| **Bundle size** | ~13KB | ~4KB | Part of RTK (~11KB) |
| **Caching** | ✅ Automatic | ✅ Automatic | ✅ Automatic |
| **Invalidation** | ✅ Query keys | ✅ `mutate()` | ✅ Cache tags |
| **Optimistic updates** | ✅ Full support | ✅ `optimisticData` | ✅ `onQueryStarted` |
| **DevTools** | ✅ Excellent | ❌ Limited | ✅ Redux DevTools |
| **Infinite scroll** | ✅ `useInfiniteQuery` | ✅ `useSWRInfinite` | ❌ Manual |
| **SSR support** | ✅ Hydration | ✅ `fallback` | ✅ RTKQ SSR |
| **Auto-generated hooks** | ❌ Manual | ❌ Manual | ✅ From API definition |
| **Best paired with** | Any client state lib | Any client state lib | Redux Toolkit |

---

## Recommendations by Project Size

### Small Project (Personal, Prototype, <10 Pages)

```
Client state: useState + useReducer
Shared state: Context (if needed at all)
Server state: TanStack Query or SWR
URL state:    useSearchParams
Forms:        Native or React Hook Form
```

### Medium Project (Startup, Team of 2-5)

```
Client state: useState + useReducer
Shared state: Zustand
Server state: TanStack Query
URL state:    nuqs
Forms:        React Hook Form
```

### Large Project (Enterprise, Team of 5+)

```
Client state: useState + useReducer
Shared state: Redux Toolkit OR Zustand
Server state: TanStack Query OR RTK Query
URL state:    nuqs
Forms:        React Hook Form + Zod
```

---

## Common Anti-Patterns

### 1. Putting Server State in a Global Store

```tsx
// ❌ Managing loading/error/data manually in Redux
const usersSlice = createSlice({
  name: 'users',
  initialState: { data: [], loading: false, error: null },
  reducers: {
    fetchStart: (state) => { state.loading = true; },
    fetchSuccess: (state, action) => { state.data = action.payload; state.loading = false; },
    fetchError: (state, action) => { state.error = action.payload; state.loading = false; },
  },
});

// ✅ Let TanStack Query handle it
const { data, isLoading, error } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
});
```

### 2. Using Context for High-Frequency Updates

```tsx
// ❌ Mouse position updates 60fps — re-renders everything
<MouseContext.Provider value={{ x, y }}>

// ✅ Use Zustand or a ref
const useMouseStore = create((set) => ({
  x: 0,
  y: 0,
  update: (x, y) => set({ x, y }),
}));
```

### 3. Over-Engineering Small Apps

```tsx
// ❌ Setting up Redux for a 3-page app with 2 API calls
configureStore({
  reducer: { users: usersReducer, posts: postsReducer, ui: uiReducer },
});

// ✅ useState + TanStack Query covers 90% of small apps
const [theme, setTheme] = useState('light');
const { data: users } = useQuery({ queryKey: ['users'], queryFn: fetchUsers });
```

### 4. Ignoring URL State

```tsx
// ❌ Filters only in React state — lost on refresh, not shareable
const [filters, setFilters] = useState({ sort: 'newest', category: 'all' });

// ✅ Filters in URL — shareable, bookmarkable, back-button works
const [sort, setSort] = useQueryState('sort', parseAsString.withDefault('newest'));
const [category, setCategory] = useQueryState('category', parseAsString.withDefault('all'));
```

---

## Quick Reference: State Category Decision

| Question | Category | Primary Tool |
|---|---|---|
| Does it come from an API? | Server state | TanStack Query |
| Should it survive page refresh via URL? | URL state | `nuqs` / `useSearchParams` |
| Is it form input and validation? | Form state | React Hook Form |
| Is it used in 1 component? | Local state | `useState` / `useReducer` |
| Is it shared across many components? | Shared state | Zustand / Context |

---

## Combination That Works for Most Apps

```
┌─────────────────────────────────────────────────┐
│                    Your App                      │
│                                                  │
│  Local State     →  useState / useReducer        │
│  Shared State    →  Zustand (or Context)         │
│  Server State    →  TanStack Query               │
│  URL State       →  nuqs                         │
│  Form State      →  React Hook Form + Zod        │
│                                                  │
│  Total overhead: ~18KB gzipped                   │
│  Covers: 99% of state management needs           │
└─────────────────────────────────────────────────┘
```

> [!tip] The Golden Rule
> **Categorize your state first, then pick the tool.** Don't pick a tool and force all state into it.

---

## Related Notes

- [[useState]] — local state fundamentals
- [[useReducer]] — complex local state
- [[Context-API]] — built-in sharing
- [[Zustand]] — lightweight global store
- [[Redux-Toolkit]] — enterprise state management
- [[Jotai-Recoil]] — atomic state
- [[TanStack-Query]] — server state
- [[URL-State]] — URL-driven state
