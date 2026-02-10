# Discriminated Unions and Exhaustive Checks

> [!info] Core Concept
> Discriminated unions (tagged unions) use a shared **literal property** (the "discriminant") so TypeScript can narrow the type in each branch of a conditional.

---

## The Tagged/Discriminated Union Pattern

Each variant has a **common property** with a unique literal type value:

```ts
interface Circle {
  kind: "circle";    // ← discriminant
  radius: number;
}

interface Rectangle {
  kind: "rectangle"; // ← discriminant
  width: number;
  height: number;
}

interface Triangle {
  kind: "triangle";  // ← discriminant
  base: number;
  height: number;
}

type Shape = Circle | Rectangle | Triangle;
```

> [!tip] The discriminant property (`kind`, `type`, `status`, `tag`, etc.) must be a **literal type** — usually a string literal. The name doesn't matter, but convention uses `kind` or `type`.

---

## Narrowing with `switch`

```ts
function getArea(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      // TypeScript narrows shape to Circle here
      return Math.PI * shape.radius ** 2;

    case "rectangle":
      // TypeScript narrows shape to Rectangle here
      return shape.width * shape.height;

    case "triangle":
      // TypeScript narrows shape to Triangle here
      return 0.5 * shape.base * shape.height;
  }
}
```

## Narrowing with `if`

```ts
function describe(shape: Shape): string {
  if (shape.kind === "circle") {
    return `Circle with radius ${shape.radius}`;
  }

  if (shape.kind === "rectangle") {
    return `Rectangle ${shape.width}x${shape.height}`;
  }

  // TypeScript knows shape is Triangle here
  return `Triangle with base ${shape.base}`;
}
```

---

## Exhaustive Checking with `never`

If you add a new variant to the union and forget to handle it, TypeScript can catch the error at **compile time**.

```ts
function getArea(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return 0.5 * shape.base * shape.height;
    default:
      // If all cases are handled, shape is `never` here
      const _exhaustive: never = shape;
      return _exhaustive;
  }
}
```

If you later add a new shape (e.g., `Ellipse`) but forget to add a `case` for it, TypeScript will error because `Ellipse` is not assignable to `never`.

---

## `assertNever` Helper Function

A reusable helper for exhaustive checks:

```ts
function assertNever(value: never, message?: string): never {
  throw new Error(message ?? `Unexpected value: ${JSON.stringify(value)}`);
}

function getArea(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return 0.5 * shape.base * shape.height;
    default:
      return assertNever(shape, `Unknown shape: ${(shape as any).kind}`);
  }
}
```

> [!tip] `assertNever` is useful because it provides both compile-time safety and a runtime error if an unexpected value somehow appears.

---

## Redux Action Types as Discriminated Unions

One of the most common real-world uses:

```ts
// Action types
interface FetchUsersRequest {
  type: "FETCH_USERS_REQUEST";
}

interface FetchUsersSuccess {
  type: "FETCH_USERS_SUCCESS";
  payload: User[];
}

interface FetchUsersFailure {
  type: "FETCH_USERS_FAILURE";
  error: string;
}

interface SetFilter {
  type: "SET_FILTER";
  payload: { field: string; value: string };
}

type UserAction =
  | FetchUsersRequest
  | FetchUsersSuccess
  | FetchUsersFailure
  | SetFilter;

// State
interface UserState {
  users: User[];
  loading: boolean;
  error: string | null;
  filter: { field: string; value: string } | null;
}

// Reducer — fully type-safe
function userReducer(state: UserState, action: UserAction): UserState {
  switch (action.type) {
    case "FETCH_USERS_REQUEST":
      return { ...state, loading: true, error: null };

    case "FETCH_USERS_SUCCESS":
      // action.payload is User[] here
      return { ...state, loading: false, users: action.payload };

    case "FETCH_USERS_FAILURE":
      // action.error is string here
      return { ...state, loading: false, error: action.error };

    case "SET_FILTER":
      return { ...state, filter: action.payload };

    default:
      return assertNever(action as never);
  }
}
```

### Modern Redux Toolkit Style

```ts
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

// RTK handles discriminated unions internally
const userSlice = createSlice({
  name: "users",
  initialState: { users: [] as User[], loading: false, error: null as string | null },
  reducers: {
    setUsers(state, action: PayloadAction<User[]>) {
      state.users = action.payload;
    },
    setLoading(state, action: PayloadAction<boolean>) {
      state.loading = action.payload;
    },
    setError(state, action: PayloadAction<string | null>) {
      state.error = action.payload;
    },
  },
});
```

---

## API Response Modeling

```ts
// Loading state
interface LoadingState {
  status: "loading";
}

// Success state
interface SuccessState<T> {
  status: "success";
  data: T;
  fetchedAt: Date;
}

// Error state
interface ErrorState {
  status: "error";
  error: {
    code: number;
    message: string;
    retryable: boolean;
  };
}

// Idle state
interface IdleState {
  status: "idle";
}

type AsyncState<T> = IdleState | LoadingState | SuccessState<T> | ErrorState;

// Usage in a component
function renderUserList(state: AsyncState<User[]>): string {
  switch (state.status) {
    case "idle":
      return "Click to load users";

    case "loading":
      return "Loading...";

    case "success":
      return state.data.map((u) => u.name).join(", ");

    case "error":
      return state.error.retryable
        ? `Error: ${state.error.message} (click to retry)`
        : `Fatal error: ${state.error.message}`;

    default:
      return assertNever(state);
  }
}
```

### Form Validation States

```ts
type FieldState =
  | { status: "pristine" }
  | { status: "valid"; value: string }
  | { status: "invalid"; value: string; errors: string[] }
  | { status: "validating"; value: string };

function getFieldClass(field: FieldState): string {
  switch (field.status) {
    case "pristine":
      return "field";
    case "valid":
      return "field field--valid";
    case "invalid":
      return "field field--invalid";
    case "validating":
      return "field field--loading";
    default:
      return assertNever(field);
  }
}
```

---

## Advanced: Multiple Discriminants

```ts
type Result =
  | { success: true; data: string }
  | { success: false; retry: true; retryAfter: number }
  | { success: false; retry: false; error: string };

function handleResult(result: Result) {
  if (result.success) {
    console.log(result.data);
  } else if (result.retry) {
    console.log(`Retry after ${result.retryAfter}ms`);
  } else {
    console.log(`Error: ${result.error}`);
  }
}
```

---

## Discriminated Unions vs Enums

| Feature | Discriminated Unions | Enums |
|---------|---------------------|-------|
| Tree-shakeable | ✅ Yes | ❌ No (const enums are) |
| Exhaustive check | ✅ Yes | ✅ Yes |
| Carry data per variant | ✅ Yes | ❌ No |
| Runtime cost | None (erased) | Generates JS object |
| Pattern matching | ✅ Natural | Needs extra mapping |

> [!tip] Prefer discriminated unions over enums in most cases — they're more flexible, carry associated data, and produce cleaner JavaScript.

---

## Key Takeaways

- A discriminated union has a **shared literal property** (discriminant) across all variants
- TypeScript **narrows** the type automatically when you check the discriminant
- Use `switch` or `if` chains for narrowing
- Use `never` or `assertNever` for **exhaustive checking** — catches missing cases at compile time
- Perfect for: Redux actions, API states, form validation, state machines, result types
- Combine with generics for reusable patterns like `AsyncState<T>`

> [!warning] Common Mistake
> Don't forget to return in each `case` of a `switch`, or use `noImplicitReturns` in your tsconfig to catch this.
