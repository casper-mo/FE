# Branded/Opaque Types for Domain Modeling

Branded types (also called opaque types or nominal types) add a **phantom tag** to primitive types to prevent accidental mixing of semantically different values that share the same underlying type.

---

## The Problem: Primitive Type Confusion

Consider this code — everything is a `string`, but they represent completely different things:

```ts
function getUser(userId: string): User { ... }
function getProduct(productId: string): Product { ... }
function sendEmail(to: string, subject: string, body: string): void { ... }

const userId = "usr_123";
const productId = "prod_456";
const email = "ahmed@example.com";

// ❌ These compile fine but are WRONG
getProduct(userId);         // Passing userId where productId expected
sendEmail(subject, email, body); // Arguments in wrong order
getUser(email);             // Passing email where userId expected
```

TypeScript sees all of these as `string` — it can't distinguish between them.

---

## The Branded Type Pattern

We create a type that's `string` (or `number`) **plus** a unique phantom tag:

```ts
// The brand symbol — unique marker
declare const __brand: unique symbol;

// Branded type utility
type Brand<T, B extends string> = T & { readonly [__brand]: B };

// Create specific branded types
type UserId = Brand<string, "UserId">;
type ProductId = Brand<string, "ProductId">;
type Email = Brand<string, "Email">;
type OrderId = Brand<string, "OrderId">;
```

Now these types are **incompatible** with each other:

```ts
function getUser(id: UserId): User { ... }
function getProduct(id: ProductId): Product { ... }

const userId = "usr_123" as UserId;
const productId = "prod_456" as ProductId;

getUser(userId);       // ✅
getProduct(productId); // ✅

// getUser(productId); // ❌ Type 'ProductId' is not assignable to 'UserId'
// getProduct(userId); // ❌ Type 'UserId' is not assignable to 'ProductId'
// getUser("random");  // ❌ Type 'string' is not assignable to 'UserId'
```

> [!note]
> The brand only exists at the **type level** — at runtime, these are still just regular strings. There's zero runtime overhead.

---

## Alternative Pattern: `declare const`

A simpler approach using unique symbols directly:

```ts
type UserId = string & { readonly __brand: "UserId" };
type ProductId = string & { readonly __brand: "ProductId" };
type Email = string & { readonly __brand: "Email" };
```

Or a more concise utility:

```ts
type Branded<T, Brand extends string> = T & { readonly __brand: Brand };

type USD = Branded<number, "USD">;
type EUR = Branded<number, "EUR">;
type Meters = Branded<number, "Meters">;
type Kilometers = Branded<number, "Kilometers">;
```

---

## Validation at Boundaries

The key practice: **validate and brand at the boundary**, then carry the branded type through your system.

### Constructor functions (recommended)

```ts
// Validation + branding functions
function createUserId(value: string): UserId {
  if (!value.startsWith("usr_")) {
    throw new Error(`Invalid user ID: ${value}`);
  }
  return value as UserId;
}

function createEmail(value: string): Email {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(value)) {
    throw new Error(`Invalid email: ${value}`);
  }
  return value as Email;
}

function createUSD(value: number): USD {
  if (value < 0) {
    throw new Error("Amount cannot be negative");
  }
  // Round to 2 decimal places
  return (Math.round(value * 100) / 100) as USD;
}
```

### Result-based validation (no throwing)

```ts
type Result<T, E = string> =
  | { success: true; value: T }
  | { success: false; error: E };

function parseEmail(input: string): Result<Email> {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(input)) {
    return { success: false, error: `Invalid email: ${input}` };
  }
  return { success: true, value: input as Email };
}

function parseUserId(input: string): Result<UserId> {
  if (!input.startsWith("usr_") || input.length < 5) {
    return { success: false, error: `Invalid user ID: ${input}` };
  }
  return { success: true, value: input as UserId };
}

// Usage
const result = parseEmail(rawInput);
if (result.success) {
  sendEmail(result.value); // ✅ result.value is Email
} else {
  console.error(result.error);
}
```

> [!tip]
> The `as Brand` cast should **only** happen inside your validation/constructor functions. Everywhere else, the types flow naturally — no casting needed.

---

## Real-World Examples

### Currency amounts

Prevent mixing currencies:

```ts
type USD = Branded<number, "USD">;
type EUR = Branded<number, "EUR">;
type GBP = Branded<number, "GBP">;

function addUSD(a: USD, b: USD): USD {
  return ((a as number) + (b as number)) as USD;
}

function usdToEur(amount: USD, rate: number): EUR {
  return ((amount as number) * rate) as EUR;
}

const price = createUSD(29.99);
const tax = createUSD(2.40);
const total = addUSD(price, tax); // ✅

const euroPrice = 25.0 as EUR;
// addUSD(price, euroPrice); // ❌ Can't add EUR to USD
```

### UUID type

```ts
type UUID = Branded<string, "UUID">;

function createUUID(): UUID {
  return crypto.randomUUID() as UUID;
}

function parseUUID(value: string): UUID {
  const uuidRegex =
    /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
  if (!uuidRegex.test(value)) {
    throw new Error(`Invalid UUID: ${value}`);
  }
  return value as UUID;
}
```

### Safe HTML (preventing XSS)

```ts
type SafeHTML = Branded<string, "SafeHTML">;

function sanitizeHTML(dirty: string): SafeHTML {
  // Use DOMPurify or similar
  const clean = dirty
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;");
  return clean as SafeHTML;
}

function renderHTML(html: SafeHTML): void {
  document.getElementById("content")!.innerHTML = html;
}

// renderHTML("<script>alert('xss')</script>"); // ❌ string is not SafeHTML
renderHTML(sanitizeHTML(userInput)); // ✅ sanitized first
```

### Positive numbers

```ts
type PositiveNumber = Branded<number, "Positive">;
type NonNegativeNumber = Branded<number, "NonNegative">;

function positiveNumber(n: number): PositiveNumber {
  if (n <= 0) throw new Error(`Expected positive number, got ${n}`);
  return n as PositiveNumber;
}

function nonNegative(n: number): NonNegativeNumber {
  if (n < 0) throw new Error(`Expected non-negative number, got ${n}`);
  return n as NonNegativeNumber;
}

function divide(a: number, b: PositiveNumber): number {
  return a / b; // ✅ b is guaranteed positive — no division by zero
}
```

### URL and file path types

```ts
type AbsoluteURL = Branded<string, "AbsoluteURL">;
type RelativePath = Branded<string, "RelativePath">;
type Slug = Branded<string, "Slug">;

function createAbsoluteURL(value: string): AbsoluteURL {
  try {
    new URL(value); // Throws if invalid
    return value as AbsoluteURL;
  } catch {
    throw new Error(`Invalid absolute URL: ${value}`);
  }
}

function createSlug(value: string): Slug {
  const slugRegex = /^[a-z0-9]+(?:-[a-z0-9]+)*$/;
  if (!slugRegex.test(value)) {
    throw new Error(`Invalid slug: ${value}`);
  }
  return value as Slug;
}
```

---

## Full Domain Model Example

```ts
// Domain types
type UserId = Branded<string, "UserId">;
type ProductId = Branded<string, "ProductId">;
type OrderId = Branded<string, "OrderId">;
type Email = Branded<string, "Email">;
type USD = Branded<number, "USD">;

interface User {
  id: UserId;
  email: Email;
  name: string;
}

interface Product {
  id: ProductId;
  name: string;
  price: USD;
}

interface Order {
  id: OrderId;
  userId: UserId;        // Can't accidentally use ProductId
  items: {
    productId: ProductId; // Can't accidentally use UserId
    quantity: number;
    price: USD;
  }[];
  total: USD;
}

// API layer — types are enforced
async function fetchUser(id: UserId): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  return res.json();
}

async function createOrder(userId: UserId, items: Order["items"]): Promise<Order> {
  // ...
}

// ❌ These are all compile errors:
// fetchUser(productId);           // Wrong ID type
// createOrder(productId, items);  // Wrong ID type
```

---

## Branded Types with Zod

If you're using Zod for validation, you can create branded types with the `.brand()` method:

```ts
import { z } from "zod";

const UserIdSchema = z.string().startsWith("usr_").brand<"UserId">();
const EmailSchema = z.string().email().brand<"Email">();
const USDSchema = z.number().nonnegative().brand<"USD">();

type UserId = z.infer<typeof UserIdSchema>; // string & { __brand: "UserId" }
type Email = z.infer<typeof EmailSchema>;
type USD = z.infer<typeof USDSchema>;

// Parse + validate + brand in one step
const userId = UserIdSchema.parse("usr_123"); // UserId ✅
const email = EmailSchema.parse("a@b.com");   // Email ✅
```

> [!tip]
> Zod's `.brand()` is the most ergonomic way to use branded types if you're already using Zod for validation.

---

## Key Takeaways

- **Branded types** add a phantom tag to prevent mixing semantically different values of the same primitive type.
- They have **zero runtime overhead** — the brand only exists at the type level.
- **Validate at boundaries**: create branded values through validation functions, then let types flow.
- Use them for **IDs**, **currencies**, **emails**, **URLs**, **sanitized HTML**, and any domain-specific primitives.
- The `as Brand` cast should only happen inside your constructor/validation functions.
- Zod's `.brand()` provides first-class support for this pattern.
- This pattern is sometimes called **nominal typing** in a structurally-typed system.

---

## Related Notes

- [[Discriminated-Unions]] — Another pattern for type-safe domain modeling
- [[Generics]] — The `Brand` utility type uses generics
- [[Strict-Mode]] — Strict mode makes branded types more effective
