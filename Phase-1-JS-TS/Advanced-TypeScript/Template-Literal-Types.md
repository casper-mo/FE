# Template Literal Types

> [!info] Core Concept
> Template literal types use the same syntax as JavaScript template literals but at the **type level**. They let you construct string types by combining literals and unions.

---

## Basic Syntax

```ts
type Greeting = `hello ${string}`;

const a: Greeting = "hello world";   // ✅
const b: Greeting = "hello Ahmed";   // ✅
// const c: Greeting = "hi world";   // ❌ must start with "hello "
```

### With Literal Types

```ts
type Color = "red" | "blue" | "green";
type Size = "sm" | "md" | "lg";

// Produces: "red-sm" | "red-md" | "red-lg" | "blue-sm" | ...
type ColorSize = `${Color}-${Size}`;
```

> [!note] Cartesian Product
> When combining **union types** in template literals, TypeScript produces all possible **permutations** automatically.

---

## Combining with Union Types for Permutations

```ts
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type ApiVersion = "v1" | "v2";
type Endpoint = "users" | "products" | "orders";

// Produces all combinations: "GET /v1/users" | "GET /v1/products" | ...
type ApiRoute = `${HttpMethod} /${ApiVersion}/${Endpoint}`;

// CSS class permutations
type Breakpoint = "sm" | "md" | "lg" | "xl";
type Spacing = "0" | "1" | "2" | "4" | "8";
type Direction = "t" | "b" | "l" | "r" | "x" | "y";

type PaddingClass = `p${Direction}-${Spacing}` | `${Breakpoint}:p${Direction}-${Spacing}`;
// "pt-0" | "pt-1" | ... | "sm:pt-0" | "sm:pt-1" | ...
```

---

## Intrinsic String Manipulation Utility Types

TypeScript provides built-in types to transform string literal types:

```ts
type Upper = Uppercase<"hello">;       // "HELLO"
type Lower = Lowercase<"HELLO">;       // "hello"
type Cap = Capitalize<"hello">;        // "Hello"
type Uncap = Uncapitalize<"Hello">;    // "hello"
```

### Combining with Mapped Types

```ts
type EventMap = {
  click: MouseEvent;
  focus: FocusEvent;
  keydown: KeyboardEvent;
};

// Generate handler names: "onClick" | "onFocus" | "onKeydown"
type HandlerName<T extends string> = `on${Capitalize<T>}`;

type EventHandlers = {
  [K in keyof EventMap as HandlerName<string & K>]: (event: EventMap[K]) => void;
};
// {
//   onClick: (event: MouseEvent) => void;
//   onFocus: (event: FocusEvent) => void;
//   onKeydown: (event: KeyboardEvent) => void;
// }
```

---

## Building Event Handler Types

```ts
type DOMEventName =
  | "click"
  | "dblclick"
  | "mouseenter"
  | "mouseleave"
  | "keydown"
  | "keyup"
  | "focus"
  | "blur"
  | "submit"
  | "change";

// React-style event handler props
type EventHandlerProps = {
  [K in DOMEventName as `on${Capitalize<K>}`]?: (event: Event) => void;
};

// Usage in a component interface
interface ButtonProps extends EventHandlerProps {
  label: string;
  variant: "primary" | "secondary";
}
```

### Typed Event Emitter

```ts
type EventName = "user:login" | "user:logout" | "cart:add" | "cart:remove";

// Extract the namespace from event name
type EventNamespace<T extends string> = T extends `${infer NS}:${string}` ? NS : never;
type Namespace = EventNamespace<EventName>; // "user" | "cart"

// Extract the action from event name
type EventAction<T extends string> = T extends `${string}:${infer Action}` ? Action : never;
type Action = EventAction<EventName>; // "login" | "logout" | "add" | "remove"
```

---

## Building CSS Unit Types

```ts
type CSSUnit = "px" | "em" | "rem" | "%" | "vh" | "vw" | "fr";

// e.g., "10px", "1.5em", "100%"
type CSSValue = `${number}${CSSUnit}`;

// CSS color types
type HexDigit = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" | "a" | "b" | "c" | "d" | "e" | "f";
type CSSNamedColor = "red" | "blue" | "green" | "white" | "black" | "transparent";
type CSSColor = CSSNamedColor | `#${string}` | `rgb(${string})` | `rgba(${string})`;

// Grid template
type GridTrack = CSSValue | "auto" | `minmax(${CSSValue}, ${CSSValue})`;

interface CSSGrid {
  display: "grid";
  gridTemplateColumns: `repeat(${number}, ${GridTrack})` | string;
  gap: CSSValue;
}
```

---

## Pattern Matching with Template Literals

```ts
// Route parameter extraction
type ExtractParams<T extends string> =
  T extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<Rest>
    : T extends `${string}:${infer Param}`
      ? Param
      : never;

type Params = ExtractParams<"/users/:userId/posts/:postId">;
// "userId" | "postId"

// Build a params object from a route
type RouteParams<T extends string> = {
  [K in ExtractParams<T>]: string;
};

type UserPostParams = RouteParams<"/users/:userId/posts/:postId">;
// { userId: string; postId: string }

// Type-safe route builder
function buildRoute<T extends string>(
  template: T,
  params: RouteParams<T>
): string {
  let result: string = template;
  for (const [key, value] of Object.entries(params)) {
    result = result.replace(`:${key}`, value as string);
  }
  return result;
}

buildRoute("/users/:userId/posts/:postId", {
  userId: "123",
  postId: "456",
}); // "/users/123/posts/456"
```

---

## Practical Real-World Usage

### Type-Safe i18n Keys

```ts
type Locale = "en" | "ar" | "fr";

type TranslationNamespace = "common" | "auth" | "dashboard";

type TranslationKey =
  | "common.ok"
  | "common.cancel"
  | "auth.login"
  | "auth.logout"
  | "dashboard.welcome";

function t(key: TranslationKey, locale?: Locale): string {
  // implementation
  return key;
}

t("auth.login");    // ✅
// t("auth.signup"); // ❌ not in TranslationKey
```

### Type-Safe Query Selectors

```ts
type TagName = "div" | "span" | "input" | "button" | "a" | "form";
type ClassName = `.${string}`;
type IdSelector = `#${string}`;
type Selector = TagName | ClassName | IdSelector | `${TagName}${ClassName}` | `${TagName}${IdSelector}`;

function querySelector<T extends Selector>(selector: T): Element | null {
  return document.querySelector(selector);
}

querySelector("div");           // ✅
querySelector(".my-class");     // ✅
querySelector("#my-id");        // ✅
querySelector("div.container"); // ✅
```

### Type-Safe Environment Variables

```ts
type EnvPrefix = "NEXT_PUBLIC_" | "VITE_";
type EnvVar = `${EnvPrefix}${string}`;

function getPublicEnv(key: EnvVar): string | undefined {
  return process.env[key];
}

getPublicEnv("NEXT_PUBLIC_API_URL"); // ✅
getPublicEnv("VITE_BASE_URL");      // ✅
// getPublicEnv("SECRET_KEY");       // ❌ doesn't start with allowed prefix
```

---

## Key Takeaways

- Template literal types use backtick syntax at the type level
- Union types in template literals produce **all permutations** (Cartesian product)
- Use `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize` for string manipulation
- Combine with `infer` for powerful pattern matching on strings
- Great for: event handler names, CSS classes, route params, i18n keys, environment variables
- Be careful with very large unions — excessive permutations can slow down the type checker

> [!warning] Performance
> If you combine multiple large unions in a template literal type, the number of generated types grows **exponentially**. TypeScript caps this at around 100,000 types. Keep unions small or use `string` for open-ended parts.
