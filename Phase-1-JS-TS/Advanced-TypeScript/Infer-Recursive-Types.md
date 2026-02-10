# `infer` Keyword and Recursive Types

> [!info] Core Concept
> `infer` lets you **extract** (capture) a type from within a conditional type. Recursive types let you model **infinitely nested** structures.

---

## How `infer` Works

`infer` can only be used inside a **conditional type** on the right side of `extends`. It introduces a type variable that TypeScript infers from the matched structure.

```ts
// Syntax: T extends SomePattern<infer U> ? /* use U */ : /* fallback */

// Extract the return type of a function
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type A = MyReturnType<() => string>;          // string
type B = MyReturnType<(x: number) => boolean>; // boolean
type C = MyReturnType<string>;                 // never (not a function)
```

> [!tip] Think of `infer` as a "capture group" in regex — it grabs whatever type fits that position.

---

## Extracting Types from Functions

### Parameters

```ts
type MyParameters<T> = T extends (...args: infer P) => any ? P : never;

type Params = MyParameters<(name: string, age: number) => void>;
// [name: string, age: number]

// First parameter only
type FirstParam<T> = T extends (first: infer F, ...rest: any[]) => any ? F : never;

type First = FirstParam<(name: string, age: number) => void>; // string
```

### Instance Type

```ts
type MyInstanceType<T> = T extends new (...args: any[]) => infer I ? I : never;

class User {
  constructor(public name: string) {}
}

type UserInstance = MyInstanceType<typeof User>; // User
```

---

## Extracting Types from Promises

```ts
// Unwrap one level of Promise
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type A = UnwrapPromise<Promise<string>>;           // string
type B = UnwrapPromise<Promise<Promise<number>>>;  // Promise<number>
type C = UnwrapPromise<string>;                     // string (not a Promise)

// Deeply unwrap nested Promises (recursive)
type DeepUnwrapPromise<T> = T extends Promise<infer U> ? DeepUnwrapPromise<U> : T;

type D = DeepUnwrapPromise<Promise<Promise<Promise<boolean>>>>; // boolean
```

> [!note] TypeScript's built-in `Awaited<T>` does exactly this — deep-unwraps Promises.

---

## Extracting Types from Arrays

```ts
// Get the element type of an array
type ElementOf<T> = T extends (infer E)[] ? E : never;

type Nums = ElementOf<number[]>;       // number
type Mixed = ElementOf<(string | number)[]>; // string | number

// Get first and rest of a tuple
type Head<T extends any[]> = T extends [infer H, ...any[]] ? H : never;
type Tail<T extends any[]> = T extends [any, ...infer R] ? R : never;

type H = Head<[1, 2, 3]>;  // 1
type T2 = Tail<[1, 2, 3]>; // [2, 3]

// Last element of a tuple
type Last<T extends any[]> = T extends [...any[], infer L] ? L : never;

type L = Last<[1, 2, 3]>; // 3
```

---

## Extracting from Strings (Pattern Matching)

```ts
// Split a dot-separated path
type Split<S extends string, D extends string> =
  S extends `${infer Head}${D}${infer Tail}`
    ? [Head, ...Split<Tail, D>]
    : [S];

type Parts = Split<"a.b.c.d", ".">;
// ["a", "b", "c", "d"]

// Replace in string type
type Replace<
  S extends string,
  From extends string,
  To extends string
> = S extends `${infer Before}${From}${infer After}`
  ? `${Before}${To}${After}`
  : S;

type Replaced = Replace<"hello world", "world", "TypeScript">;
// "hello TypeScript"
```

---

## Recursive Types for Deeply Nested Structures

### DeepPartial

Makes every property (and nested properties) optional.

```ts
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

interface Config {
  database: {
    host: string;
    port: number;
    credentials: {
      user: string;
      password: string;
    };
  };
  cache: {
    ttl: number;
    enabled: boolean;
  };
}

// All properties at every level are optional
type PartialConfig = DeepPartial<Config>;

const update: PartialConfig = {
  database: {
    credentials: {
      password: "new-secret", // only update this nested field
    },
  },
};
```

### DeepReadonly

Makes every property (and nested properties) readonly.

```ts
type DeepReadonly<T> = T extends object
  ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;

const config: DeepReadonly<Config> = {
  database: {
    host: "localhost",
    port: 5432,
    credentials: { user: "admin", password: "secret" },
  },
  cache: { ttl: 3600, enabled: true },
};

// config.database.port = 3000; // ❌ Cannot assign to 'port' — readonly
```

### DeepRequired

```ts
type DeepRequired<T> = T extends object
  ? { [K in keyof T]-?: DeepRequired<T[K]> }
  : T;
```

---

## Building a JSON Type

Model any valid JSON value using a recursive type:

```ts
type JSONPrimitive = string | number | boolean | null;

type JSONValue =
  | JSONPrimitive
  | JSONValue[]
  | { [key: string]: JSONValue };

// Usage — accepts any valid JSON structure
const data: JSONValue = {
  name: "Ahmed",
  age: 28,
  hobbies: ["coding", "reading"],
  address: {
    city: "Cairo",
    zip: null,
    coords: [30.04, 31.24],
  },
  active: true,
};

// Type-safe JSON parser
function parseJSON(input: string): JSONValue {
  return JSON.parse(input);
}
```

---

## More Practical Examples

### Type-Safe Deep Get

```ts
type Get<T, Path extends string> =
  Path extends `${infer Key}.${infer Rest}`
    ? Key extends keyof T
      ? Get<T[Key], Rest>
      : never
    : Path extends keyof T
      ? T[Path]
      : never;

interface AppState {
  user: {
    profile: {
      name: string;
      avatar: string;
    };
    settings: {
      theme: "light" | "dark";
    };
  };
}

type Name = Get<AppState, "user.profile.name">;    // string
type Theme = Get<AppState, "user.settings.theme">;  // "light" | "dark"
// type Bad = Get<AppState, "user.foo">;             // never

// Runtime implementation
function deepGet<T, P extends string>(obj: T, path: P): Get<T, P> {
  return path.split(".").reduce((acc: any, key) => acc?.[key], obj) as any;
}

const state: AppState = {
  user: {
    profile: { name: "Ahmed", avatar: "url" },
    settings: { theme: "dark" },
  },
};

const name = deepGet(state, "user.profile.name"); // type: string, value: "Ahmed"
```

### Flatten Nested Tuple

```ts
type FlattenTuple<T extends any[]> = T extends [infer Head, ...infer Tail]
  ? Head extends any[]
    ? [...FlattenTuple<Head>, ...FlattenTuple<Tail>]
    : [Head, ...FlattenTuple<Tail>]
  : [];

type Flat = FlattenTuple<[1, [2, 3], [4, [5, 6]]]>;
// [1, 2, 3, 4, [5, 6]] — flattens one level
```

### TupleToUnion

```ts
type TupleToUnion<T extends any[]> = T[number];

type Union = TupleToUnion<["a", "b", "c"]>; // "a" | "b" | "c"
```

### UnionToIntersection

```ts
type UnionToIntersection<U> =
  (U extends any ? (x: U) => void : never) extends (x: infer I) => void
    ? I
    : never;

type Merged = UnionToIntersection<{ a: 1 } | { b: 2 } | { c: 3 }>;
// { a: 1 } & { b: 2 } & { c: 3 }
```

---

## Key Takeaways

- `infer` is used **only** inside conditional types to extract/capture a sub-type
- You can extract: return types, parameters, instance types, array elements, string parts, and more
- Recursive types reference themselves — perfect for deeply nested structures
- `DeepPartial`, `DeepReadonly`, `JSONValue` are the most common recursive types
- Combine `infer` with template literals for powerful **string pattern matching** at the type level
- Be mindful of TypeScript's recursion depth limit (default ~50 levels depending on version)

> [!warning] Recursion Limits
> TypeScript limits recursive type instantiation depth. If you hit `Type instantiation is excessively deep and possibly infinite`, try limiting the depth with a counter or simplifying the type.
