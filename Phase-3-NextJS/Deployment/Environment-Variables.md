# Environment Variables in Next.js

Environment variables let you configure your app differently across environments (development, staging, production) without changing code. Next.js has a specific convention for handling them, with an important distinction between server-only and client-exposed variables.

---

## The `NEXT_PUBLIC_` Prefix

This is the **most critical concept** to understand:

| Prefix | Available Where | Bundled in Client JS | Safe for Secrets |
|--------|----------------|---------------------|-----------------|
| `NEXT_PUBLIC_*` | Server + Client | ✅ Yes | ❌ NO |
| No prefix | Server only | ❌ No | ✅ Yes |

```bash
# .env.local
DATABASE_URL=postgresql://user:pass@localhost/mydb      # Server only
API_SECRET_KEY=sk_live_abc123                           # Server only
NEXT_PUBLIC_API_URL=https://api.example.com             # Exposed to client
NEXT_PUBLIC_APP_NAME=My App                             # Exposed to client
```

> [!warning]
> Variables with `NEXT_PUBLIC_` are **inlined into the client-side JavaScript bundle** during `next build`. Anyone can see them in the browser. **Never** put API keys, database URLs, or secrets in `NEXT_PUBLIC_` variables.

---

## Using Environment Variables

### Server Components (Safe for Secrets)

```tsx
// app/page.tsx (Server Component)
export default async function Page() {
  // ✅ Safe — this code only runs on the server
  const dbUrl = process.env.DATABASE_URL;
  const apiKey = process.env.API_SECRET_KEY;

  const data = await fetch("https://api.example.com/data", {
    headers: { Authorization: `Bearer ${apiKey}` },
  });

  return <div>{/* render data */}</div>;
}
```

### Client Components

```tsx
"use client";

export function ApiStatus() {
  // ✅ Works — NEXT_PUBLIC_ vars are available on the client
  const apiUrl = process.env.NEXT_PUBLIC_API_URL;

  // ❌ undefined — server-only vars are NOT available
  const dbUrl = process.env.DATABASE_URL; // Always undefined here

  return <p>API: {apiUrl}</p>;
}
```

### Route Handlers

```tsx
// app/api/users/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  // ✅ Safe — Route Handlers run on the server
  const data = await fetch(process.env.EXTERNAL_API_URL!, {
    headers: {
      "X-API-Key": process.env.API_SECRET_KEY!,
    },
  });

  return NextResponse.json(await data.json());
}
```

### Server Actions

```tsx
"use server";

export async function submitForm(formData: FormData) {
  // ✅ Safe — Server Actions run on the server
  const webhookUrl = process.env.SLACK_WEBHOOK_URL;

  await fetch(webhookUrl!, {
    method: "POST",
    body: JSON.stringify({
      text: `New submission: ${formData.get("email")}`,
    }),
  });
}
```

---

## `.env` Files and Load Order

Next.js loads env files in a specific order (later files override earlier ones):

| File | Loaded When | Git |
|------|------------|-----|
| `.env` | Always | ✅ Commit |
| `.env.local` | Always (except test) | ❌ .gitignore |
| `.env.development` | `next dev` | ✅ Commit |
| `.env.development.local` | `next dev` | ❌ .gitignore |
| `.env.production` | `next build` / `next start` | ✅ Commit |
| `.env.production.local` | `next build` / `next start` | ❌ .gitignore |
| `.env.test` | `jest` / test runner | ✅ Commit |
| `.env.test.local` | `jest` / test runner | ❌ .gitignore |

```
Priority (highest to lowest):
  .env.{environment}.local → .env.local → .env.{environment} → .env
```

> [!tip]
> Put **non-sensitive defaults** in `.env` (committed). Put **secrets and local overrides** in `.env.local` (gitignored). This way, new team members only need to create `.env.local` with their secrets.

---

## Recommended `.gitignore`

```gitignore
# Environment files with secrets
.env*.local
```

### Example File Structure

```bash
# .env (committed — safe defaults)
NEXT_PUBLIC_APP_NAME=My App
NEXT_PUBLIC_API_URL=https://api.example.com
LOG_LEVEL=info

# .env.local (gitignored — secrets)
DATABASE_URL=postgresql://user:pass@localhost:5432/mydb
API_SECRET_KEY=sk_live_abc123
NEXTAUTH_SECRET=super-secret-value

# .env.development (committed — dev overrides)
NEXT_PUBLIC_API_URL=http://localhost:4000

# .env.production (committed — prod overrides)
NEXT_PUBLIC_API_URL=https://api.prod.example.com
LOG_LEVEL=error
```

---

## Build-Time vs Runtime Variables

### Build-Time (Inlined)

`NEXT_PUBLIC_` variables are **replaced at build time** via string substitution:

```tsx
// Source code
const url = process.env.NEXT_PUBLIC_API_URL;

// After build (in the JS bundle)
const url = "https://api.example.com";
```

> [!warning]
> This means `NEXT_PUBLIC_` values are **frozen at build time**. If you change the value and restart the server (without rebuilding), the client-side code still uses the old value.

### Runtime (Read at Request Time)

Server-only variables are read at runtime — you can change them without rebuilding:

```tsx
// This reads the current value at request time
export async function GET() {
  const apiKey = process.env.API_SECRET_KEY; // Read live
  // ...
}
```

### Runtime `NEXT_PUBLIC_` Workaround

If you need a client-side variable that changes at runtime (without rebuilding):

```tsx
// app/api/config/route.ts
export async function GET() {
  return Response.json({
    apiUrl: process.env.NEXT_PUBLIC_API_URL,
    appName: process.env.NEXT_PUBLIC_APP_NAME,
  });
}
```

```tsx
// Client component fetches config at runtime
"use client";
import { useEffect, useState } from "react";

export function useConfig() {
  const [config, setConfig] = useState<Record<string, string> | null>(null);

  useEffect(() => {
    fetch("/api/config")
      .then((r) => r.json())
      .then(setConfig);
  }, []);

  return config;
}
```

---

## Type Safety with `env.d.ts`

Add type definitions for your environment variables:

```tsx
// env.d.ts (or types/env.d.ts)
declare namespace NodeJS {
  interface ProcessEnv {
    // Server-only
    DATABASE_URL: string;
    API_SECRET_KEY: string;
    NEXTAUTH_SECRET: string;

    // Public (client + server)
    NEXT_PUBLIC_API_URL: string;
    NEXT_PUBLIC_APP_NAME: string;
  }
}
```

> [!tip]
> With this type definition, TypeScript will autocomplete env var names and catch typos. Mark required variables as `string` and optional ones as `string | undefined`.

---

## Validation with Zod

Validate env vars at startup to fail fast if something is missing:

```tsx
// lib/env.ts
import { z } from "zod";

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  API_SECRET_KEY: z.string().min(1),
  NEXTAUTH_SECRET: z.string().min(1),
  NEXT_PUBLIC_API_URL: z.string().url(),
  NEXT_PUBLIC_APP_NAME: z.string().min(1),
});

export const env = envSchema.parse(process.env);
```

```tsx
// Use validated env vars
import { env } from "@/lib/env";

const res = await fetch(env.NEXT_PUBLIC_API_URL + "/products");
```

> [!note]
> If validation fails at startup, you get a clear error message listing which variables are missing or invalid — much better than a runtime `undefined` crash.

---

## Security Checklist

- [ ] **Never** put secrets in `NEXT_PUBLIC_` variables
- [ ] Add `.env*.local` to `.gitignore`
- [ ] Use platform-level env management in production (Vercel, AWS, etc.)
- [ ] Validate env vars at startup with Zod or similar
- [ ] Use type definitions (`env.d.ts`) for autocomplete and safety
- [ ] Audit your bundle periodically — search for accidentally leaked secrets
- [ ] Rotate any secrets that were ever committed to Git

---

## Key Takeaways

- `NEXT_PUBLIC_` = visible to everyone (client + server, inlined at build time)
- No prefix = server-only (safe for secrets, read at runtime)
- `.env.local` is gitignored — use it for secrets during development
- `NEXT_PUBLIC_` values are **frozen at build time** — changing them requires a rebuild
- Use Zod validation to catch missing env vars before they cause runtime errors
- Add TypeScript declarations in `env.d.ts` for autocomplete and type safety
- On Vercel, set env vars in the dashboard — they're injected at build and runtime
