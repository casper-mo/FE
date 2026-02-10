# Redux Toolkit (RTK)

> The official, opinionated Redux setup. Eliminates boilerplate while keeping Redux's predictability, middleware, and DevTools.

---

## Why Redux Toolkit?

- **Official** — recommended way to write Redux
- **Immer built-in** — write "mutating" logic in reducers
- **`createSlice`** — auto-generates action creators and types
- **`createAsyncThunk`** — standardized async patterns
- **RTK Query** — built-in data fetching and caching layer
- **DevTools** — time-travel debugging out of the box

---

## configureStore

```tsx
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './features/counter/counterSlice';
import todosReducer from './features/todos/todosSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
    todos: todosReducer,
  },
  // Middleware, devTools, etc. are configured automatically
});

// Infer types from the store
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### Typed Hooks

```tsx
import { useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

// Use throughout your app instead of plain useDispatch/useSelector
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

---

## createSlice

A slice = reducer + actions + action types in one.

```tsx
import { createSlice, type PayloadAction } from '@reduxjs/toolkit';

type CounterState = {
  value: number;
  status: 'idle' | 'loading' | 'failed';
};

const initialState: CounterState = {
  value: 0,
  status: 'idle',
};

const counterSlice = createSlice({
  name: 'counter',
  initialState,
  reducers: {
    increment(state) {
      // ✅ Immer lets you "mutate" — it produces an immutable update
      state.value += 1;
    },
    decrement(state) {
      state.value -= 1;
    },
    incrementByAmount(state, action: PayloadAction<number>) {
      state.value += action.payload;
    },
    reset() {
      return initialState; // Return new state to replace entirely
    },
  },
});

// Auto-generated action creators
export const { increment, decrement, incrementByAmount, reset } = counterSlice.actions;

// Reducer to plug into the store
export default counterSlice.reducer;
```

### Usage in Components

```tsx
function Counter() {
  const count = useAppSelector((state) => state.counter.value);
  const dispatch = useAppDispatch();

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
    </div>
  );
}
```

---

## Immer-Powered Immutable Updates

Inside `createSlice` reducers, you can write "mutating" code:

```tsx
reducers: {
  // ✅ Looks like mutation, but Immer produces an immutable update
  addTodo(state, action: PayloadAction<string>) {
    state.todos.push({
      id: crypto.randomUUID(),
      text: action.payload,
      completed: false,
    });
  },

  toggleTodo(state, action: PayloadAction<string>) {
    const todo = state.todos.find(t => t.id === action.payload);
    if (todo) {
      todo.completed = !todo.completed; // ✅ Direct mutation is fine
    }
  },

  updateNested(state, action: PayloadAction<{ id: string; city: string }>) {
    const user = state.users[action.payload.id];
    if (user) {
      user.address.city = action.payload.city; // ✅ Deep mutation works
    }
  },
}
```

> [!important] Immer rules
> - Either **mutate** `state` OR **return** a new value — never both
> - Only works inside `createSlice`/`createReducer` — not in regular functions

---

## createAsyncThunk

Standardized pattern for async operations (API calls).

```tsx
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';

// Define the thunk
export const fetchUsers = createAsyncThunk(
  'users/fetchAll', // action type prefix
  async (_, { rejectWithValue }) => {
    try {
      const response = await fetch('/api/users');
      if (!response.ok) throw new Error('Failed to fetch');
      return (await response.json()) as User[];
    } catch (error) {
      return rejectWithValue((error as Error).message);
    }
  }
);

// Handle in the slice with extraReducers
const usersSlice = createSlice({
  name: 'users',
  initialState: {
    entities: [] as User[],
    loading: false,
    error: null as string | null,
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.entities = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.payload as string;
      });
  },
});
```

### Dispatching

```tsx
function UsersList() {
  const { entities, loading, error } = useAppSelector((state) => state.users);
  const dispatch = useAppDispatch();

  useEffect(() => {
    dispatch(fetchUsers());
  }, [dispatch]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {entities.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

---

## RTK Query

Built-in data fetching and caching — eliminates the need for `createAsyncThunk` + manual loading/error states for API calls.

### Define an API

```tsx
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

type Post = { id: number; title: string; body: string };

export const postsApi = createApi({
  reducerPath: 'postsApi',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  tagTypes: ['Post'],
  endpoints: (builder) => ({
    // GET /api/posts
    getPosts: builder.query<Post[], void>({
      query: () => '/posts',
      providesTags: ['Post'],
    }),

    // GET /api/posts/:id
    getPost: builder.query<Post, number>({
      query: (id) => `/posts/${id}`,
      providesTags: (result, error, id) => [{ type: 'Post', id }],
    }),

    // POST /api/posts
    addPost: builder.mutation<Post, Omit<Post, 'id'>>({
      query: (newPost) => ({
        url: '/posts',
        method: 'POST',
        body: newPost,
      }),
      invalidatesTags: ['Post'], // Auto-refetch posts list
    }),

    // PUT /api/posts/:id
    updatePost: builder.mutation<Post, Post>({
      query: (post) => ({
        url: `/posts/${post.id}`,
        method: 'PUT',
        body: post,
      }),
      invalidatesTags: (result, error, { id }) => [{ type: 'Post', id }],
    }),

    // DELETE /api/posts/:id
    deletePost: builder.mutation<void, number>({
      query: (id) => ({
        url: `/posts/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: ['Post'],
    }),
  }),
});

// Auto-generated hooks
export const {
  useGetPostsQuery,
  useGetPostQuery,
  useAddPostMutation,
  useUpdatePostMutation,
  useDeletePostMutation,
} = postsApi;
```

### Register API in Store

```tsx
import { configureStore } from '@reduxjs/toolkit';
import { postsApi } from './services/postsApi';

export const store = configureStore({
  reducer: {
    [postsApi.reducerPath]: postsApi.reducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(postsApi.middleware),
});
```

### Usage in Components

```tsx
function PostsList() {
  const { data: posts, isLoading, error } = useGetPostsQuery();
  const [addPost] = useAddPostMutation();
  const [deletePost] = useDeletePostMutation();

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error loading posts</p>;

  return (
    <div>
      <button onClick={() => addPost({ title: 'New', body: 'Content' })}>
        Add Post
      </button>
      {posts?.map((post) => (
        <div key={post.id}>
          <h3>{post.title}</h3>
          <p>{post.body}</p>
          <button onClick={() => deletePost(post.id)}>Delete</button>
        </div>
      ))}
    </div>
  );
}
```

> [!tip] RTK Query features
> - **Auto-caching** — duplicate requests are deduped
> - **Auto-refetch** — invalidation via tags triggers refetch
> - **Polling** — `pollingInterval` option
> - **Optimistic updates** — via `onQueryStarted`
> - **Prefetching** — `usePrefetch` hook

---

## createEntityAdapter

Normalized state management for collections (like a database table).

```tsx
import { createEntityAdapter, createSlice, type PayloadAction } from '@reduxjs/toolkit';

type User = { id: string; name: string; email: string };

const usersAdapter = createEntityAdapter<User>();

const usersSlice = createSlice({
  name: 'users',
  initialState: usersAdapter.getInitialState({
    loading: false,
  }),
  reducers: {
    addUser: usersAdapter.addOne,
    addUsers: usersAdapter.addMany,
    updateUser: usersAdapter.updateOne,
    removeUser: usersAdapter.removeOne,
    setAllUsers: usersAdapter.setAll,
  },
});

// Generates memoized selectors
export const {
  selectAll: selectAllUsers,
  selectById: selectUserById,
  selectIds: selectUserIds,
  selectTotal: selectTotalUsers,
} = usersAdapter.getSelectors((state: RootState) => state.users);
```

The adapter stores data as:
```json
{
  "ids": ["1", "2", "3"],
  "entities": {
    "1": { "id": "1", "name": "Ali", "email": "ali@example.com" },
    "2": { "id": "2", "name": "Sara", "email": "sara@example.com" }
  },
  "loading": false
}
```

---

## When Redux Is Still the Right Choice

| Scenario | Why Redux |
|---|---|
| Large team / enterprise app | Enforced patterns, code consistency |
| Complex client-side state | Predictable state transitions |
| Need for middleware (logging, analytics) | Robust middleware ecosystem |
| Time-travel debugging important | Redux DevTools |
| Full-stack data layer needed | RTK Query |
| Offline-first / optimistic UI | RTK Query + EntityAdapter |

---

## Key Takeaways

| Feature | Purpose |
|---|---|
| `configureStore` | Setup store with sensible defaults |
| `createSlice` | Reducer + actions in one — Immer built-in |
| `createAsyncThunk` | Standard async pattern with pending/fulfilled/rejected |
| RTK Query | Data fetching + caching (replaces manual async logic) |
| `createEntityAdapter` | Normalized state with CRUD operations and selectors |
| DevTools | Time-travel debugging, action inspection |
| Immer | Write "mutating" updates that produce immutable state |

---

## Related Notes

- [[Zustand]] — lighter alternative
- [[TanStack-Query]] — if you only need server state
- [[Choosing-State-Solution]] — decision framework
