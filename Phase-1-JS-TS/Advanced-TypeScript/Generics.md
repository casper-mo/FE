# Generics: Constraints, Conditional Types, Mapped Types

> [!info] Core Concept
> Generics allow you to write **reusable, type-safe** code that works with multiple types while preserving type information at compile time.

---

## Generic Functions

Generics let you parameterize types, so the function adapts to whatever type you pass in.

```ts
// Basic generic function
function identity<T>(value: T): T {
  return value;
}

const num = identity(42);        // type: number
const str = identity("hello");   // type: string

// Multiple type parameters
function pair<A, B>(first: A, second: B): [A, B] {
  return [first, second];
}

const p = pair("age", 30); // type: [string, number]
```

### Generic Arrow Functions

```ts
// In .tsx files, use `extends` to disambiguate from JSX
const toArray = <T extends unknown>(value: T): T[] => [value];

// Multiple params
const merge = <A, B>(a: A, b: B): A & B => ({ ...a, ...b });
```

---

## Generic Interfaces

```ts
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
  timestamp: Date;
}

interface User {
  id: string;
  name: string;
  email: string;
}

// Usage
const response: ApiResponse<User> = {
  data: { id: "1", name: "Ahmed", email: "a@b.com" },
  status: 200,
  message: "OK",
  timestamp: new Date(),
};
```

---

## Generic Classes

```ts
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  get size(): number {
    return this.items.length;
  }
}

const numberStack = new Stack<number>();
numberStack.push(10);
numberStack.push(20);
numberStack.pop(); // type: number | undefined
```

---

## Constraints with `extends`

Constraints limit what types a generic can accept.

```ts
// T must have a `length` property
function logLength<T extends { length: number }>(value: T): T {
  console.log(value.length);
  return value;
}

logLength("hello");     // ✅ string has length
logLength([1, 2, 3]);   // ✅ array has length
logLength({ length: 5 }); // ✅ object with length
// logLength(42);        // ❌ number has no length

// Constraining to keys of an object
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "Ahmed", age: 28 };
getProperty(user, "name"); // type: string
getProperty(user, "age");  // type: number
// getProperty(user, "email"); // ❌ "email" not in keyof typeof user
```

### Multiple Constraints

```ts
interface HasId {
  id: string;
}

interface HasTimestamp {
  createdAt: Date;
}

// T must satisfy both interfaces
function logEntity<T extends HasId & HasTimestamp>(entity: T): void {
  console.log(`ID: ${entity.id}, Created: ${entity.createdAt}`);
}
```

---

## Conditional Types

Conditional types select one of two types based on a condition — like a ternary for types.

```ts
// Syntax: T extends U ? X : Y
type IsString<T> = T extends string ? "yes" : "no";

type A = IsString<string>;  // "yes"
type B = IsString<number>;  // "no"
```

### Distributive Conditional Types

When `T` is a **union**, the conditional distributes over each member.

```ts
type ToArray<T> = T extends unknown ? T[] : never;

type Result = ToArray<string | number>;
// string[] | number[]  (NOT (string | number)[])
```

### Practical Conditional Types

```ts
// Extract non-nullable types
type NonNullish<T> = T extends null | undefined ? never : T;
type Clean = NonNullish<string | null | undefined>; // string

// Flatten arrays
type Flatten<T> = T extends Array<infer U> ? U : T;
type Flat = Flatten<string[]>; // string
type Unchanged = Flatten<number>; // number

// Function return type extraction
type GetReturn<T> = T extends (...args: any[]) => infer R ? R : never;
type Ret = GetReturn<() => string>; // string
```

---

## Mapped Types

Mapped types create new types by transforming each property of an existing type.

```ts
// Syntax: { [K in keyof T]: NewType }

// Make all properties optional
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

// Make all properties readonly
type MyReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

// Make all properties nullable
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};
```

### Key Remapping (`as`)

```ts
// Rename keys
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
  name: string;
  age: number;
}

type PersonGetters = Getters<Person>;
// { getName: () => string; getAge: () => number }

// Filter keys
type OnlyStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

type StringProps = OnlyStrings<Person>;
// { name: string }
```

---

## `keyof` and Index Access Types

```ts
interface Product {
  id: number;
  name: string;
  price: number;
  tags: string[];
}

// keyof — gets union of all keys
type ProductKeys = keyof Product; // "id" | "name" | "price" | "tags"

// Index access — gets the type of a property
type ProductName = Product["name"];       // string
type ProductId = Product["id"];           // number
type ProductTags = Product["tags"];       // string[]
type ProductTagItem = Product["tags"][number]; // string

// Combining with generics
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map((item) => item[key]);
}

const products: Product[] = [
  { id: 1, name: "Laptop", price: 999, tags: ["tech"] },
  { id: 2, name: "Phone", price: 699, tags: ["tech"] },
];

const names = pluck(products, "name"); // string[]
const prices = pluck(products, "price"); // number[]
```

---

## Practical Examples

### Type-Safe API Response Wrapper

```ts
interface ApiSuccess<T> {
  success: true;
  data: T;
  meta?: {
    page: number;
    total: number;
    perPage: number;
  };
}

interface ApiError {
  success: false;
  error: {
    code: string;
    message: string;
    details?: Record<string, string[]>;
  };
}

type ApiResult<T> = ApiSuccess<T> | ApiError;

// Type-safe fetch wrapper
async function fetchApi<T>(url: string): Promise<ApiResult<T>> {
  try {
    const res = await fetch(url);
    const data = await res.json();
    return { success: true, data: data as T };
  } catch (err) {
    return {
      success: false,
      error: { code: "FETCH_ERROR", message: String(err) },
    };
  }
}

// Usage
interface User {
  id: string;
  name: string;
}

const result = await fetchApi<User[]>("/api/users");
if (result.success) {
  result.data; // User[] — fully typed!
} else {
  result.error.message; // string
}
```

### Type-Safe Form Field Types

```ts
type FieldType = "text" | "number" | "email" | "select" | "checkbox";

type FieldValueMap = {
  text: string;
  number: number;
  email: string;
  select: string;
  checkbox: boolean;
};

interface FormField<T extends FieldType> {
  name: string;
  type: T;
  value: FieldValueMap[T];
  label: string;
  required?: boolean;
  validate?: (value: FieldValueMap[T]) => string | null;
}

// Type-safe field creation
function createField<T extends FieldType>(field: FormField<T>): FormField<T> {
  return field;
}

const nameField = createField({
  name: "username",
  type: "text",
  value: "", // must be string
  label: "Username",
  validate: (val) => (val.length < 3 ? "Too short" : null),
});

const ageField = createField({
  name: "age",
  type: "number",
  value: 0, // must be number
  label: "Age",
});
```

---

## Key Takeaways

- **Generics** = reusable type-safe abstractions — use them for functions, classes, interfaces
- **Constraints** (`extends`) = limit what types are accepted
- **Conditional types** = type-level `if/else` — distribute over unions by default
- **Mapped types** = transform every property of a type — powerful for creating variations
- **`keyof`** = union of property names; index access types = type of a specific property
- Combine these primitives to build sophisticated type systems that catch bugs at compile time

> [!tip] When to Use Generics
> Use generics when a function/class operates on **multiple types** in the same way. If it only ever works with one type, just use that type directly.
