# Declaration Merging and Module Augmentation

> [!info] Core Concept
> Declaration merging allows multiple declarations with the **same name** to be combined into a single definition. Module augmentation lets you **extend** third-party types without modifying their source.

---

## How Interfaces Merge

When you declare two interfaces with the same name, TypeScript **merges** them into one:

```ts
interface User {
  id: string;
  name: string;
}

interface User {
  email: string;
  role: "admin" | "user";
}

// Merged result:
// interface User {
//   id: string;
//   name: string;
//   email: string;
//   role: "admin" | "user";
// }

const user: User = {
  id: "1",
  name: "Ahmed",
  email: "a@b.com",
  role: "admin",
};
```

### Merge Rules

```ts
// ✅ Non-conflicting properties merge normally
interface Config {
  host: string;
}

interface Config {
  port: number;
}

// ❌ Conflicting properties with DIFFERENT types cause an error
interface Config {
  host: string;
}

// interface Config {
//   host: number; // ❌ Error: subsequent property 'host' must have the same type
// }

// ✅ Identical duplicate properties are fine
interface Config {
  host: string; // same as original — OK
}
```

### Method Overloading via Merging

```ts
interface Logger {
  log(message: string): void;
}

interface Logger {
  log(message: string, level: "info" | "warn" | "error"): void;
}

// Later declarations appear FIRST in overload resolution
// So log(message, level) is checked before log(message)
```

> [!note] **Order matters:** Non-function properties merge with last-in taking precedence for documentation. For function overloads, **later declarations have higher priority**.

---

## Namespace Merging

Namespaces can merge with other namespaces, classes, functions, and enums.

### Namespace + Namespace

```ts
namespace Validation {
  export function isEmail(value: string): boolean {
    return value.includes("@");
  }
}

namespace Validation {
  export function isUrl(value: string): boolean {
    return value.startsWith("http");
  }
}

// Both functions available
Validation.isEmail("test@test.com");
Validation.isUrl("https://example.com");
```

### Namespace + Class (Static Members)

```ts
class ApiClient {
  get(url: string) {
    return fetch(url);
  }
}

namespace ApiClient {
  export const BASE_URL = "https://api.example.com";
  export type Method = "GET" | "POST" | "PUT" | "DELETE";
}

// Usage
ApiClient.BASE_URL; // "https://api.example.com"
const client = new ApiClient();
client.get("/users");
```

### Namespace + Function

```ts
function greet(name: string): string {
  return `Hello, ${name}!`;
}

namespace greet {
  export const defaultName = "World";
  export function formal(name: string): string {
    return `Good day, ${name}.`;
  }
}

greet("Ahmed");           // "Hello, Ahmed!"
greet.defaultName;        // "World"
greet.formal("Mr. Smith"); // "Good day, Mr. Smith."
```

### Namespace + Enum

```ts
enum Color {
  Red = "RED",
  Blue = "BLUE",
  Green = "GREEN",
}

namespace Color {
  export function fromHex(hex: string): Color {
    // implementation
    return Color.Red;
  }
}

Color.fromHex("#ff0000"); // Color.Red
```

---

## Module Augmentation (`declare module`)

Extend types from third-party libraries without modifying their source:

```ts
// In a file like types/express.d.ts or any .ts file

import "express"; // required to make this a module augmentation

declare module "express" {
  interface Request {
    user?: {
      id: string;
      email: string;
      role: "admin" | "user";
    };
    requestId: string;
  }
}
```

Now every `Request` in Express includes `user` and `requestId`:

```ts
import { Request, Response } from "express";

function handler(req: Request, res: Response) {
  req.user?.email;   // ✅ typed!
  req.requestId;     // ✅ typed!
}
```

---

## Extending Third-Party Types

### Express Request

```ts
// types/express/index.d.ts
import "express";

declare module "express" {
  interface Request {
    user?: {
      id: string;
      email: string;
      permissions: string[];
    };
    session: {
      token: string;
      expiresAt: Date;
    };
  }
}
```

### NextAuth Session

```ts
// types/next-auth.d.ts
import "next-auth";

declare module "next-auth" {
  interface Session {
    user: {
      id: string;
      name: string;
      email: string;
      role: "admin" | "editor" | "viewer";
      teamId: string;
    };
    accessToken: string;
  }

  interface User {
    role: "admin" | "editor" | "viewer";
    teamId: string;
  }
}

declare module "next-auth/jwt" {
  interface JWT {
    role: "admin" | "editor" | "viewer";
    teamId: string;
    accessToken: string;
  }
}
```

### React — Adding Custom HTML Attributes

```ts
// types/react.d.ts
import "react";

declare module "react" {
  interface HTMLAttributes<T> {
    "data-testid"?: string;
    "data-cy"?: string;
  }

  interface CSSProperties {
    "--primary-color"?: string;
    "--spacing"?: string;
    [key: `--${string}`]: string | number | undefined;
  }
}
```

### Axios

```ts
// types/axios.d.ts
import "axios";

declare module "axios" {
  interface AxiosRequestConfig {
    retry?: boolean;
    retryCount?: number;
    cache?: boolean;
    cacheTTL?: number;
  }
}
```

---

## Global Type Augmentation

For augmenting global types (Window, Process, etc.):

```ts
// types/global.d.ts

// Method 1: declare global (inside a module file)
export {}; // makes this a module

declare global {
  interface Window {
    analytics: {
      track: (event: string, data?: Record<string, unknown>) => void;
      identify: (userId: string) => void;
    };
    __APP_CONFIG__: {
      apiUrl: string;
      env: "dev" | "staging" | "prod";
    };
  }

  // Extend NodeJS process.env
  namespace NodeJS {
    interface ProcessEnv {
      NODE_ENV: "development" | "production" | "test";
      DATABASE_URL: string;
      JWT_SECRET: string;
      PORT?: string;
    }
  }
}
```

```ts
// Method 2: In a .d.ts file without import/export (script mode — automatically global)
interface Window {
  gtag: (...args: any[]) => void;
}
```

> [!warning] A file with `import` or `export` is a **module**. Without them, it's a **script** (global scope). Use `export {}` to force module mode, then use `declare global` to augment globals.

---

## Practical Examples

### Typed Environment Variables

```ts
// env.d.ts
declare global {
  namespace NodeJS {
    interface ProcessEnv {
      // Required
      DATABASE_URL: string;
      JWT_SECRET: string;
      REDIS_URL: string;

      // Optional
      PORT?: string;
      LOG_LEVEL?: "debug" | "info" | "warn" | "error";

      // Next.js public
      NEXT_PUBLIC_API_URL: string;
      NEXT_PUBLIC_GA_ID?: string;
    }
  }
}

export {};
```

### Augmenting a UI Library

```ts
// Extend MUI theme
import "@mui/material/styles";

declare module "@mui/material/styles" {
  interface Theme {
    status: {
      success: string;
      warning: string;
      danger: string;
    };
  }

  interface ThemeOptions {
    status?: {
      success?: string;
      warning?: string;
      danger?: string;
    };
  }

  interface Palette {
    neutral: Palette["primary"];
  }

  interface PaletteOptions {
    neutral?: PaletteOptions["primary"];
  }
}
```

---

## Key Takeaways

- **Interface merging** is automatic — same-name interfaces combine their properties
- **Namespaces** can merge with classes, functions, enums, and other namespaces
- **`declare module "x"`** extends third-party module types without touching their code
- **`declare global`** extends global types like `Window`, `ProcessEnv`, etc.
- Files with `import`/`export` are modules; otherwise they're scripts (global scope)
- Use `.d.ts` files for declarations — place them in a `types/` directory
- Always add your types folder to `typeRoots` or `include` in `tsconfig.json`

> [!tip] tsconfig.json Setup
> ```json
> {
>   "compilerOptions": {
>     "typeRoots": ["./node_modules/@types", "./types"]
>   },
>   "include": ["src", "types"]
> }
> ```
