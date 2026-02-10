# Strict Mode Flags and Their Implications

TypeScript's strict mode enables a set of compiler flags that catch more bugs at compile time. Understanding each flag helps you write safer code and migrate untyped codebases incrementally.

---

## `strict: true` — The Master Switch

Setting `"strict": true` in `tsconfig.json` enables **all** strict flags at once:

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

This is equivalent to enabling:

- `strictNullChecks`
- `strictFunctionTypes`
- `strictBindCallApply`
- `strictPropertyInitialization`
- `noImplicitAny`
- `noImplicitThis`
- `useUnknownInCatchVariables`
- `alwaysStrict`

> [!tip]
> **Always start new projects with `strict: true`**. It's much harder to enable it later on a large codebase than to start with it from day one.

---

## `strictNullChecks`

**What it does**: Makes `null` and `undefined` distinct types. Without this, they're assignable to everything.

### Without `strictNullChecks` (dangerous)

```ts
// strictNullChecks: false
let name: string = null;      // ✅ No error — but this is a bug!
let age: number = undefined;  // ✅ No error
const user = getUser();       // Could be null
console.log(user.name);       // 💥 Runtime error if null
```

### With `strictNullChecks` (safe)

```ts
// strictNullChecks: true
let name: string = null;      // ❌ Type 'null' is not assignable to type 'string'

function getUser(id: number): User | null {
  // Must explicitly return null in the type
  return null;
}

const user = getUser(1);
// user.name;  // ❌ 'user' is possibly 'null'

if (user) {
  user.name;  // ✅ Narrowed to User
}

// Or use optional chaining
user?.name;                        // string | undefined
user?.name ?? "Anonymous";         // string
```

> [!note]
> This is the **single most impactful** strict flag. It catches a huge class of "cannot read property of null/undefined" runtime errors.

---

## `strictFunctionTypes`

**What it does**: Enforces **contravariant** checking of function parameter types.

### Without (bivariant — unsafe)

```ts
type Handler = (event: MouseEvent) => void;

const handleEvent: Handler = (event: Event) => {
  // ✅ Without strictFunctionTypes — but this is unsound!
  // MouseEvent properties won't exist on a plain Event
};
```

### With (contravariant — safe)

```ts
type Handler = (event: MouseEvent) => void;

// ❌ Type '(event: Event) => void' is not assignable to '(event: MouseEvent) => void'
const handleEvent: Handler = (event: Event) => {};

// ✅ This works — MouseEvent is more specific
type BaseHandler = (event: Event) => void;
const handler: BaseHandler = (event: MouseEvent) => {
  console.log(event.clientX); // Safe — MouseEvent extends Event
};
```

> [!note]
> Method syntax `f(x: T): void` in interfaces is still **bivariant** even with this flag. Only function property syntax `f: (x: T) => void` is strictly checked.

---

## `strictBindCallApply`

**What it does**: Types `bind()`, `call()`, and `apply()` correctly based on the function's signature.

```ts
function greet(name: string, age: number): string {
  return `Hello ${name}, you are ${age}`;
}

// With strictBindCallApply
greet.call(null, "Ahmed", 28);     // ✅
// greet.call(null, "Ahmed");       // ❌ Expected 2 arguments
// greet.call(null, "Ahmed", "28"); // ❌ Argument of type 'string' not assignable to 'number'

const bound = greet.bind(null, "Ahmed");
bound(28);   // ✅ Returns string
// bound("28"); // ❌ Argument of type 'string' not assignable to 'number'
```

---

## `strictPropertyInitialization`

**What it does**: Requires class properties to be initialized in the constructor.

```ts
class User {
  name: string;     // ❌ Property 'name' has no initializer
  email: string;    // ❌ Same error

  // Fix 1: Initialize in constructor
  constructor(name: string, email: string) {
    this.name = name;
    this.email = email;
  }
}

class Config {
  // Fix 2: Use definite assignment assertion if you know
  // it's initialized elsewhere (e.g., in a framework)
  host!: string;

  // Fix 3: Default value
  port: number = 3000;

  // Fix 4: Optional property
  debug?: boolean;
}
```

---

## `noImplicitAny`

**What it does**: Raises an error when TypeScript can't infer a type and would fall back to `any`.

### Without (implicit `any`)

```ts
function add(a, b) {
  // a and b are implicitly `any` — no type checking at all
  return a + b;
}

add("hello", [1, 2]); // No error — but probably wrong
```

### With (must be explicit)

```ts
// ❌ Parameter 'a' implicitly has an 'any' type
function add(a, b) { return a + b; }

// ✅ Must annotate parameters
function add(a: number, b: number): number {
  return a + b;
}
```

> [!tip]
> If you're intentionally using `any`, be explicit: `function process(data: any)`. The flag only catches **implicit** any.

---

## `noImplicitThis`

**What it does**: Raises an error when `this` has an implicit `any` type.

```ts
// ❌ 'this' implicitly has type 'any'
function logName() {
  console.log(this.name);
}

// ✅ Annotate the `this` parameter
function logName(this: { name: string }) {
  console.log(this.name);
}

const obj = { name: "Ahmed", logName };
obj.logName(); // ✅
```

This is especially important for:
- Class methods used as callbacks
- Functions used with `bind`/`call`/`apply`
- Vue options API

---

## `noImplicitReturns`

**What it does**: Ensures all code paths in a function return a value (when the function has a non-void return type).

```ts
// ❌ Not all code paths return a value
function getDiscount(tier: string): number {
  if (tier === "gold") return 20;
  if (tier === "silver") return 10;
  // What about other tiers? Falls through with implicit undefined
}

// ✅ All paths return
function getDiscount(tier: string): number {
  if (tier === "gold") return 20;
  if (tier === "silver") return 10;
  return 0; // Default case
}
```

---

## `exactOptionalPropertyTypes`

**What it does**: Differentiates between a property being **missing** and being explicitly set to `undefined`.

> [!note]
> This is NOT part of `strict: true` — you must enable it separately.

```json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true
  }
}
```

```ts
interface User {
  name: string;
  nickname?: string; // Optional — can be missing
}

const user1: User = { name: "Ahmed" };                    // ✅ nickname is missing
// const user2: User = { name: "Ahmed", nickname: undefined }; // ❌ with exactOptionalPropertyTypes

// To allow explicit undefined, declare it in the type:
interface UserV2 {
  name: string;
  nickname?: string | undefined; // Now explicitly undefined is allowed
}
```

This matters for APIs where "missing field" and "field set to null/undefined" have **different semantics** (e.g., PATCH requests).

---

## `noUncheckedIndexedAccess`

**What it does**: Adds `undefined` to the type when accessing elements by index.

> [!note]
> This is also NOT part of `strict: true` — enable it separately.

```json
{
  "compilerOptions": {
    "noUncheckedIndexedAccess": true
  }
}
```

```ts
const arr = [1, 2, 3]; // number[]

// Without noUncheckedIndexedAccess
const first = arr[0]; // number ✅ (but could be undefined at runtime!)

// With noUncheckedIndexedAccess
const first = arr[0]; // number | undefined ✅ (honest!)

// Must narrow before using
if (first !== undefined) {
  console.log(first.toFixed(2)); // ✅
}

// Same for Record/object indexing
const map: Record<string, number> = { a: 1 };
const val = map["b"]; // number | undefined ✅ (might not exist)
```

### The tradeoff

```ts
// Can be verbose in for loops
const nums = [1, 2, 3];
for (let i = 0; i < nums.length; i++) {
  const n = nums[i]; // number | undefined — even though we know it's safe
  // Need to assert or check
  const n2 = nums[i]!; // Non-null assertion if you're sure
}

// for...of is cleaner
for (const n of nums) {
  console.log(n); // number ✅ (no undefined)
}
```

---

## `useUnknownInCatchVariables`

**What it does**: Types caught errors as `unknown` instead of `any`.

```ts
try {
  JSON.parse(userInput);
} catch (error) {
  // With useUnknownInCatchVariables: true
  // error is `unknown` — must narrow before using

  if (error instanceof Error) {
    console.error(error.message); // ✅
  } else {
    console.error("Unknown error:", error);
  }

  // ❌ Can't do this directly:
  // console.error(error.message);
}
```

---

## Summary of All Strict Flags

| Flag | Part of `strict`? | What It Catches |
|---|---|---|
| `strictNullChecks` | ✅ | Null/undefined safety |
| `strictFunctionTypes` | ✅ | Unsafe function assignments |
| `strictBindCallApply` | ✅ | Untyped bind/call/apply |
| `strictPropertyInitialization` | ✅ | Uninitialized class properties |
| `noImplicitAny` | ✅ | Accidental `any` types |
| `noImplicitThis` | ✅ | Untyped `this` context |
| `useUnknownInCatchVariables` | ✅ | `any` in catch blocks |
| `alwaysStrict` | ✅ | Emits `"use strict"` |
| `noImplicitReturns` | ❌ | Missing return statements |
| `exactOptionalPropertyTypes` | ❌ | `undefined` vs missing |
| `noUncheckedIndexedAccess` | ❌ | Unsafe array/object access |

---

## Migration Strategies for Untyped Codebases

### Strategy 1: Gradual flag-by-flag

Enable flags one at a time, fixing errors after each:

```json
// Week 1
{ "noImplicitAny": true }

// Week 2
{ "noImplicitAny": true, "strictNullChecks": true }

// Week 3
{ "strictNullChecks": true, "strictFunctionTypes": true }

// Eventually
{ "strict": true }
```

### Strategy 2: Per-file with `// @ts-strict`

TypeScript 5.x doesn't have built-in per-file strict mode, but you can:

1. Keep `strict: false` globally.
2. Use `// @ts-expect-error` on specific lines.
3. Move files to a strictly-typed subfolder with its own `tsconfig.json`.

### Strategy 3: `@ts-nocheck` for legacy files

```ts
// @ts-nocheck — Skip type checking for this entire file
// Use this temporarily for files you haven't migrated yet
```

### Strategy 4: Project references

Split your app into multiple `tsconfig.json` files:

```
tsconfig.json            ← strict: false (legacy code)
tsconfig.strict.json     ← strict: true (new code)
  ↳ references: ["./tsconfig.json"]
```

### Practical migration order

1. **`noImplicitAny`** — Start here. Forces explicit types.
2. **`strictNullChecks`** — Biggest impact. Fix null errors.
3. **`strictFunctionTypes`** — Usually few errors.
4. **`strictBindCallApply`** — Usually few errors.
5. **`strictPropertyInitialization`** — Fix class properties.
6. **`strict: true`** — Enable the rest.
7. **`noUncheckedIndexedAccess`** — Optional but valuable.
8. **`exactOptionalPropertyTypes`** — Optional, for precision.

> [!tip]
> Use `typescript-strict-plugin` or `ts-strictify` npm packages to enable strict mode incrementally per-file.

---

## Recommended tsconfig for New Projects

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitReturns": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

---

## Key Takeaways

- **`strict: true`** is a master switch that enables ~8 strict flags at once.
- **`strictNullChecks`** is the most impactful flag — catches null/undefined bugs.
- **`noUncheckedIndexedAccess`** and **`exactOptionalPropertyTypes`** are not part of `strict` but are highly recommended.
- For legacy codebases, migrate **incrementally** — one flag at a time.
- Always start new projects with `strict: true` + extra flags.
- Each flag has clear tradeoffs between safety and verbosity.

---

## Related Notes

- [[Branded-Types]] — More effective with strict null checks
- [[Discriminated-Unions]] — Exhaustive checks work better with strict mode
- [[Declaration-Files]] — tsconfig settings affect declaration file generation
