# Utility Types Deep Dive

TypeScript ships with a rich set of **built-in utility types** that transform existing types. Understanding how they work internally makes you a much stronger TypeScript developer.

---

## `Partial<T>`

Makes all properties of `T` optional.

```ts
interface User {
  name: string;
  email: string;
  age: number;
}

type PartialUser = Partial<User>;
// { name?: string; email?: string; age?: number }
```

### Internal implementation

```ts
type Partial<T> = {
  [K in keyof T]?: T[K];
};
```

### Practical use: update functions

```ts
function updateUser(id: number, updates: Partial<User>): User {
  const existing = getUserById(id);
  return { ...existing, ...updates };
}

updateUser(1, { name: "Ahmed" }); // ✅ Only need to pass changed fields
```

---

## `Required<T>`

Makes all properties of `T` required (removes `?`).

```ts
interface Config {
  host?: string;
  port?: number;
  debug?: boolean;
}

type FullConfig = Required<Config>;
// { host: string; port: number; debug: boolean }
```

### Internal implementation

```ts
type Required<T> = {
  [K in keyof T]-?: T[K]; // -? removes the optional modifier
};
```

### Practical use: config with defaults

```ts
const defaultConfig: Required<Config> = {
  host: "localhost",
  port: 3000,
  debug: false,
};

function createServer(config?: Config): void {
  const full: Required<Config> = { ...defaultConfig, ...config };
  // full.host is definitely string, not string | undefined ✅
}
```

---

## `Readonly<T>`

Makes all properties of `T` readonly.

```ts
interface Point {
  x: number;
  y: number;
}

type ReadonlyPoint = Readonly<Point>;

const p: ReadonlyPoint = { x: 1, y: 2 };
// p.x = 3; // ❌ Cannot assign to 'x' because it is a read-only property
```

### Internal implementation

```ts
type Readonly<T> = {
  readonly [K in keyof T]: T[K];
};
```

> [!note]
> `Readonly<T>` is **shallow** — it only makes the top-level properties readonly. For deep readonly, see [[Infer-Recursive-Types#DeepReadonly]].

---

## `Pick<T, K>`

Creates a type with only the specified properties from `T`.

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

type PublicUser = Pick<User, "id" | "name" | "email">;
// { id: number; name: string; email: string }
```

### Internal implementation

```ts
type Pick<T, K extends keyof T> = {
  [P in K]: T[P];
};
```

### Practical use: API responses

```ts
// Don't expose password in API responses
type UserResponse = Pick<User, "id" | "name" | "email" | "createdAt">;

function toUserResponse(user: User): UserResponse {
  const { id, name, email, createdAt } = user;
  return { id, name, email, createdAt };
}
```

---

## `Omit<T, K>`

Creates a type with all properties from `T` **except** the specified ones.

```ts
type CreateUserInput = Omit<User, "id" | "createdAt">;
// { name: string; email: string; password: string }
```

### Internal implementation

```ts
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;
```

> [!tip]
> `Omit` accepts `keyof any` (which is `string | number | symbol`) rather than `keyof T`. This means you can omit keys that don't exist in `T` without error — which can be a footgun. Use carefully.

### Practical use: form input types

```ts
type UpdateUserInput = Omit<User, "id" | "createdAt" | "password">;
// { name: string; email: string }

type CreatePostInput = Omit<Post, "id" | "authorId" | "createdAt" | "updatedAt">;
```

---

## `Record<K, V>`

Creates an object type with keys of type `K` and values of type `V`.

```ts
type Roles = "admin" | "editor" | "viewer";

type RolePermissions = Record<Roles, string[]>;

const permissions: RolePermissions = {
  admin: ["read", "write", "delete"],
  editor: ["read", "write"],
  viewer: ["read"],
};
```

### Internal implementation

```ts
type Record<K extends keyof any, T> = {
  [P in K]: T;
};
```

### Practical uses

```ts
// Status to color mapping
type StatusColors = Record<"success" | "warning" | "error", string>;

const colors: StatusColors = {
  success: "#22c55e",
  warning: "#f59e0b",
  error: "#ef4444",
};

// Dynamic lookup tables
type Cache = Record<string, unknown>;
const cache: Cache = {};
```

---

## `Extract<T, U>`

Extracts from `T` those types that are assignable to `U`.

```ts
type AllTypes = string | number | boolean | null | undefined;

type OnlyStrings = Extract<AllTypes, string>;          // string
type Primitives = Extract<AllTypes, string | number>;  // string | number
type Nullable = Extract<AllTypes, null | undefined>;   // null | undefined
```

### Internal implementation

```ts
type Extract<T, U> = T extends U ? T : never;
```

### Practical use: filtering union types

```ts
type Events =
  | { type: "click"; x: number; y: number }
  | { type: "keydown"; key: string }
  | { type: "scroll"; offset: number }
  | { type: "resize"; width: number; height: number };

// Extract only mouse-related events
type MouseEvents = Extract<Events, { type: "click" }>;
// { type: "click"; x: number; y: number }
```

---

## `Exclude<T, U>`

Removes from `T` those types that are assignable to `U`.

```ts
type T = string | number | boolean;
type WithoutBoolean = Exclude<T, boolean>; // string | number
```

### Internal implementation

```ts
type Exclude<T, U> = T extends U ? never : T;
```

### Practical use

```ts
// Remove null and undefined
type NonNull = Exclude<string | number | null | undefined, null | undefined>;
// string | number

// Filter out specific event types
type NonMouseEvents = Exclude<Events, { type: "click" }>;
```

---

## `ReturnType<T>`

Gets the return type of a function type.

```ts
function createUser(name: string, age: number) {
  return { id: Math.random(), name, age, createdAt: new Date() };
}

type NewUser = ReturnType<typeof createUser>;
// { id: number; name: string; age: number; createdAt: Date }
```

### Internal implementation

```ts
type ReturnType<T extends (...args: any) => any> =
  T extends (...args: any) => infer R ? R : any;
```

### Practical use: infer types from functions

```ts
// When the function IS the source of truth
const fetchUsers = async () => {
  const res = await fetch("/api/users");
  return res.json() as Promise<User[]>;
};

type FetchUsersResult = Awaited<ReturnType<typeof fetchUsers>>; // User[]
```

---

## `Parameters<T>`

Gets the parameter types of a function as a tuple.

```ts
function greet(name: string, age: number, greeting?: string): string {
  return `${greeting ?? "Hello"}, ${name}! You are ${age}.`;
}

type GreetParams = Parameters<typeof greet>;
// [name: string, age: number, greeting?: string]

// Access individual parameters
type FirstParam = Parameters<typeof greet>[0]; // string
type SecondParam = Parameters<typeof greet>[1]; // number
```

### Internal implementation

```ts
type Parameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never;
```

### Practical use: wrapper functions

```ts
function withLogging<T extends (...args: any) => any>(
  fn: T
): (...args: Parameters<T>) => ReturnType<T> {
  return (...args) => {
    console.log(`Calling with:`, args);
    const result = fn(...args);
    console.log(`Result:`, result);
    return result;
  };
}

const loggedGreet = withLogging(greet);
loggedGreet("Ahmed", 28); // ✅ Fully typed params and return
```

---

## `ConstructorParameters<T>`

Gets the parameter types of a class constructor.

```ts
class HttpClient {
  constructor(
    private baseUrl: string,
    private timeout: number,
    private headers?: Record<string, string>
  ) {}
}

type HttpClientParams = ConstructorParameters<typeof HttpClient>;
// [baseUrl: string, timeout: number, headers?: Record<string, string>]
```

### Internal implementation

```ts
type ConstructorParameters<T extends abstract new (...args: any) => any> =
  T extends abstract new (...args: infer P) => any ? P : never;
```

---

## `Awaited<T>`

Recursively unwraps `Promise` types (and thenables).

```ts
type A = Awaited<Promise<string>>;         // string
type B = Awaited<Promise<Promise<number>>>; // number
type C = Awaited<string>;                   // string (non-promise stays as-is)
type D = Awaited<boolean | Promise<number>>; // boolean | number
```

### Internal implementation (simplified)

```ts
type Awaited<T> =
  T extends null | undefined ? T :
  T extends object & { then(onfulfilled: infer F, ...args: infer _): any } ?
    F extends ((value: infer V, ...args: infer _) => any) ?
      Awaited<V> :
      never :
  T;
```

### Practical use

```ts
async function getData() {
  const [users, posts] = await Promise.all([
    fetchUsers(),
    fetchPosts(),
  ]);
  return { users, posts };
}

type Data = Awaited<ReturnType<typeof getData>>;
// { users: User[]; posts: Post[] }
```

---

## `NonNullable<T>`

Removes `null` and `undefined` from `T`.

```ts
type MaybeString = string | null | undefined;
type DefiniteString = NonNullable<MaybeString>; // string
```

### Internal implementation

```ts
type NonNullable<T> = T & {};
// Equivalent to: T extends null | undefined ? never : T
```

### Practical use

```ts
interface FormValues {
  name: string | null;
  email: string | null;
  age: number | null;
}

type ValidatedForm = {
  [K in keyof FormValues]: NonNullable<FormValues[K]>;
};
// { name: string; email: string; age: number }
```

---

## Combining Utility Types

The real power comes from composition:

```ts
// Require some properties, make rest optional
type RequireFields<T, K extends keyof T> = Required<Pick<T, K>> &
  Partial<Omit<T, K>>;

type CreateUserInput = RequireFields<User, "name" | "email">;
// name and email are required, everything else is optional

// Make some properties readonly
type ReadonlyFields<T, K extends keyof T> = Readonly<Pick<T, K>> &
  Omit<T, K>;

type UserWithReadonlyId = ReadonlyFields<User, "id" | "createdAt">;
// id and createdAt are readonly, rest is mutable

// Pick only string properties
type StringProperties<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

type UserStrings = StringProperties<User>;
// { name: string; email: string }
```

---

## Summary Table

| Utility Type | Purpose | Key Modifier |
|---|---|---|
| `Partial<T>` | All properties optional | `?` |
| `Required<T>` | All properties required | `-?` |
| `Readonly<T>` | All properties readonly | `readonly` |
| `Pick<T,K>` | Select specific properties | Subset |
| `Omit<T,K>` | Remove specific properties | Complement |
| `Record<K,V>` | Create object type from keys | Mapping |
| `Extract<T,U>` | Keep matching members | Filter in |
| `Exclude<T,U>` | Remove matching members | Filter out |
| `ReturnType<T>` | Function return type | `infer R` |
| `Parameters<T>` | Function parameter tuple | `infer P` |
| `ConstructorParameters<T>` | Constructor params | `infer P` |
| `Awaited<T>` | Unwrap Promise | Recursive |
| `NonNullable<T>` | Remove null/undefined | Exclude |

---

## Key Takeaways

- Utility types are just **mapped types** and **conditional types** under the hood.
- Understanding their implementation helps you build your own custom utilities.
- **Compose** them for powerful transformations: `Required<Pick<T, K>>`.
- Use `Partial` for update inputs, `Pick`/`Omit` for API boundaries, `Record` for lookup maps.
- `ReturnType` and `Parameters` help you derive types from existing functions — no duplication.
- `Awaited` is essential when working with async code.

---

## Related Notes

- [[Generics]] — Utility types are built on generics and mapped types
- [[Infer-Recursive-Types]] — `ReturnType`, `Parameters`, `Awaited` use `infer`
- [[Template-Literal-Types]] — Mapped types with template literal key remapping
