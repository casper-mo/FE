# `satisfies` Operator and `const` Assertions

Two powerful TypeScript features that give you **maximum type safety** without sacrificing type inference: `satisfies` validates without widening, and `as const` preserves literal types.

---

## The `satisfies` Operator

Introduced in **TypeScript 4.9**, `satisfies` lets you validate that an expression matches a type **without changing the inferred type**.

### The problem it solves

```ts
type Color = "red" | "green" | "blue";
type Theme = Record<string, Color>;

// Option 1: Type annotation — loses specific key info
const theme: Theme = {
  primary: "blue",
  secondary: "green",
  accent: "red",
};

theme.primary;    // type: Color (not "blue")
// theme.unknown; // ✅ No error — any string key is valid (bad!)

// Option 2: No annotation — no validation
const theme2 = {
  primary: "blue",
  secondary: "green",
  accent: "redd", // ❌ Typo — but NO error because no validation!
};
```

### The solution: `satisfies`

```ts
const theme = {
  primary: "blue",
  secondary: "green",
  accent: "red",
} satisfies Record<string, Color>;

theme.primary;    // type: "blue" (preserves literal!) ✅
theme.secondary;  // type: "green" ✅
// theme.accent = "redd"; // ❌ Error: "redd" is not assignable to Color ✅
// theme.unknown; // ❌ Error: Property 'unknown' does not exist ✅
```

> [!note]
> `satisfies` validates against the type but **doesn't widen** the inferred type. You get the best of both worlds: validation AND precise inference.

---

## When to Use `satisfies` vs Type Annotation

### Use type annotation (`: Type`) when:
- You want the **wider type** (e.g., `Color` instead of `"blue"`)
- The variable will be reassigned with different values of that type
- You're declaring function parameters or return types

### Use `satisfies` when:
- You want to **validate** that a value matches a type
- You want to **preserve** the literal/narrow type
- You're defining configuration objects, constants, or lookup tables

```ts
// Type annotation: wider type
const status: "active" | "inactive" = "active";
// status is "active" | "inactive"

// satisfies: narrow type with validation
const status2 = "active" satisfies "active" | "inactive";
// status2 is "active" (literal type preserved)
```

---

## `satisfies` with Complex Types

### Configuration objects

```ts
interface RouteConfig {
  path: string;
  component: string;
  exact?: boolean;
  auth?: boolean;
}

const routes = {
  home: { path: "/", component: "HomePage", exact: true },
  about: { path: "/about", component: "AboutPage" },
  dashboard: { path: "/dashboard", component: "Dashboard", auth: true },
  // typo: { path: "/typo", compnent: "Typo" }, // ❌ Would catch this typo!
} satisfies Record<string, RouteConfig>;

// Keys are preserved as literal types
type RouteNames = keyof typeof routes; // "home" | "about" | "dashboard"

// Specific values are preserved
routes.home.path; // type: "/" (not just string)
```

### Enum-like objects

```ts
type StatusCode = 200 | 201 | 400 | 401 | 403 | 404 | 500;

const HTTP_STATUS = {
  OK: 200,
  CREATED: 201,
  BAD_REQUEST: 400,
  UNAUTHORIZED: 401,
  FORBIDDEN: 403,
  NOT_FOUND: 404,
  SERVER_ERROR: 500,
} satisfies Record<string, StatusCode>;

HTTP_STATUS.OK; // type: 200 (not just number or StatusCode)
```

---

## `as const` — Const Assertions

`as const` tells TypeScript to infer the **narrowest possible type** — literal types, readonly arrays, and readonly objects.

### Without `as const`

```ts
const config = {
  apiUrl: "https://api.example.com",   // type: string
  timeout: 5000,                        // type: number
  retries: 3,                           // type: number
  methods: ["GET", "POST"],             // type: string[]
};

// config.apiUrl is string — could be anything
// config.methods is string[] — could contain anything
```

### With `as const`

```ts
const config = {
  apiUrl: "https://api.example.com",   // type: "https://api.example.com"
  timeout: 5000,                        // type: 5000
  retries: 3,                           // type: 3
  methods: ["GET", "POST"],             // type: readonly ["GET", "POST"]
} as const;

// Everything is readonly and literal
// config.apiUrl = "other"; // ❌ Cannot assign to readonly property
// config.methods.push("PUT"); // ❌ Property 'push' does not exist on readonly
```

> [!note]
> `as const` makes the **entire object** deeply `readonly` and infers **literal types** for all values. This is a deep transformation.

---

## `as const` with Arrays (Readonly Tuples)

```ts
// Without as const: string[]
const colors = ["red", "green", "blue"];

// With as const: readonly ["red", "green", "blue"]
const colors = ["red", "green", "blue"] as const;

type Color = (typeof colors)[number]; // "red" | "green" | "blue"
```

### Creating union types from arrays

This is one of the most common uses of `as const`:

```ts
const ROLES = ["admin", "editor", "viewer"] as const;
type Role = (typeof ROLES)[number]; // "admin" | "editor" | "viewer"

// Now you can use ROLES for runtime checks AND Role for type checks
function isValidRole(role: string): role is Role {
  return (ROLES as readonly string[]).includes(role);
}
```

### Enum replacement

```ts
const Direction = {
  Up: "UP",
  Down: "DOWN",
  Left: "LEFT",
  Right: "RIGHT",
} as const;

type Direction = (typeof Direction)[keyof typeof Direction];
// "UP" | "DOWN" | "LEFT" | "RIGHT"

function move(direction: Direction): void {
  // ...
}

move(Direction.Up);  // ✅
move("UP");          // ✅
// move("DIAGONAL"); // ❌
```

> [!tip]
> This `as const` object pattern is often preferred over `enum` because it produces plain JavaScript objects with no runtime overhead and better tree-shaking.

---

## Combining `satisfies` and `as const`

This is the **ultimate combination** for maximum type safety:

```ts
interface Route {
  path: string;
  method: "GET" | "POST" | "PUT" | "DELETE";
}

const API_ROUTES = {
  getUsers: { path: "/api/users", method: "GET" },
  createUser: { path: "/api/users", method: "POST" },
  getUser: { path: "/api/users/:id", method: "GET" },
  updateUser: { path: "/api/users/:id", method: "PUT" },
  deleteUser: { path: "/api/users/:id", method: "DELETE" },
} as const satisfies Record<string, Route>;
//  ^^^^^^^^ literal types      ^^^^^^^^ validates structure

// You get:
// 1. Validation — each value must match Route ✅
// 2. Literal types — paths and methods are narrow ✅
// 3. Readonly — can't modify at runtime ✅
// 4. Preserves keys — "getUsers" | "createUser" | ... ✅

API_ROUTES.getUsers.method; // type: "GET" (not "GET" | "POST" | ...)
API_ROUTES.getUsers.path;   // type: "/api/users" (not string)
```

### Config objects

```ts
type EnvConfig = {
  apiUrl: string;
  debug: boolean;
  maxRetries: number;
  allowedOrigins: readonly string[];
};

const config = {
  apiUrl: "https://api.example.com",
  debug: false,
  maxRetries: 3,
  allowedOrigins: ["https://app.example.com", "https://admin.example.com"],
} as const satisfies EnvConfig;

config.apiUrl;         // "https://api.example.com" (literal)
config.maxRetries;     // 3 (literal)
config.debug;          // false (literal)
config.allowedOrigins; // readonly ["https://app.example.com", "https://admin.example.com"]
```

### Theme configuration

```ts
type ThemeColor = `#${string}` | `rgb(${string})` | `hsl(${string})`;

interface ThemeConfig {
  colors: Record<string, ThemeColor>;
  spacing: Record<string, string>;
  borderRadius: Record<string, string>;
}

const theme = {
  colors: {
    primary: "#0070f3",
    secondary: "#7928ca",
    success: "#0ea5e9",
    error: "#ef4444",
  },
  spacing: {
    sm: "0.5rem",
    md: "1rem",
    lg: "2rem",
    xl: "4rem",
  },
  borderRadius: {
    sm: "0.25rem",
    md: "0.5rem",
    lg: "1rem",
    full: "9999px",
  },
} as const satisfies ThemeConfig;

// Keys are preserved: "primary" | "secondary" | "success" | "error"
type ThemeColorKey = keyof typeof theme.colors;

// Values are literal: "#0070f3" not just string
theme.colors.primary; // "#0070f3"
```

---

## `satisfies` with Function Parameters

```ts
type EventHandler = (event: Event) => void;

// Validate parameter structure without losing specific types
const handlers = {
  onClick: (e: MouseEvent) => console.log(e.clientX),
  onKeyDown: (e: KeyboardEvent) => console.log(e.key),
  onScroll: (e: Event) => console.log(e.type),
} satisfies Record<string, EventHandler>;

// Each handler retains its specific event type
handlers.onClick;   // (e: MouseEvent) => void
handlers.onKeyDown; // (e: KeyboardEvent) => void
```

---

## Common Patterns

### Exhaustive record check

```ts
type Status = "pending" | "active" | "suspended" | "deleted";

const STATUS_LABELS = {
  pending: "Pending Review",
  active: "Active",
  suspended: "Temporarily Suspended",
  deleted: "Permanently Deleted",
} as const satisfies Record<Status, string>;
// If you add a new Status, this will error until you add a label for it ✅
```

### Type-safe i18n translations

```ts
type TranslationKeys = "greeting" | "farewell" | "error" | "success";

const en = {
  greeting: "Hello",
  farewell: "Goodbye",
  error: "Something went wrong",
  success: "Operation successful",
} as const satisfies Record<TranslationKeys, string>;

const ar = {
  greeting: "مرحبا",
  farewell: "مع السلامة",
  error: "حدث خطأ",
  success: "تمت العملية بنجاح",
} as const satisfies Record<TranslationKeys, string>;
```

---

## Key Takeaways

- **`satisfies`** validates a value matches a type **without widening** — you keep the narrow/literal type.
- **`as const`** makes values **deeply readonly** and infers **literal types** for everything.
- **`as const satisfies Type`** is the gold standard — validates structure AND preserves literals.
- Use `satisfies` for config objects, route definitions, theme tokens, lookup tables.
- Use `as const` to derive union types from arrays and create enum-like objects.
- Prefer `as const` objects over TypeScript `enum` for better JavaScript output and tree-shaking.

---

## Related Notes

- [[Generics]] — `satisfies` works with generic constraint validation
- [[Branded-Types]] — `as const` with branded types for maximum safety
- [[Utility-Types]] — Using utility types with `satisfies` for validation
- [[Template-Literal-Types]] — Template literals with `as const` for precise string types
