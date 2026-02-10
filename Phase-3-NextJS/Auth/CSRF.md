# CSRF Protection

Cross-Site Request Forgery (CSRF) is an attack where a malicious site tricks a user's browser into making an unwanted request to a trusted site where the user is authenticated.

---

## How CSRF Works

```
1. User logs into bank.com → receives session cookie
2. User visits evil.com (in another tab)
3. evil.com has: <form action="https://bank.com/transfer" method="POST">
4. Form auto-submits via JavaScript
5. Browser includes bank.com cookies automatically
6. Bank processes the request as if the user initiated it
```

```html
<!-- On evil.com -->
<form action="https://bank.com/transfer" method="POST" id="csrf-form">
  <input type="hidden" name="to" value="attacker-account" />
  <input type="hidden" name="amount" value="10000" />
</form>
<script>document.getElementById('csrf-form').submit();</script>
```

> [!warning] CSRF exploits the browser's automatic cookie inclusion. The attacker doesn't need to steal the cookie — they just trick the browser into sending it.

---

## Protection Strategies

### 1. SameSite Cookies

The most effective modern defense. Controls when cookies are sent with cross-site requests.

```ts
// Setting SameSite cookie
import { cookies } from "next/headers";

export async function POST() {
  const cookieStore = await cookies();

  cookieStore.set("session", "token-value", {
    httpOnly: true,
    secure: true,
    sameSite: "lax",  // or "strict"
    path: "/",
    maxAge: 60 * 60 * 24 * 7, // 1 week
  });
}
```

| Value    | Behavior                                                        |
| -------- | --------------------------------------------------------------- |
| `strict` | Cookie never sent on cross-site requests                        |
| `lax`    | Cookie sent on top-level navigations (GET) but not POST/forms   |
| `none`   | Cookie always sent (requires `secure: true`)                    |

> [!tip] `SameSite=Lax` is the default in modern browsers and blocks CSRF on POST requests. Use `Strict` for maximum security, but it breaks "Login with Google"-style flows.

---

### 2. CSRF Tokens

A server-generated random token that must be included with every state-changing request.

```ts
// lib/csrf.ts
import { randomBytes } from "crypto";
import { cookies } from "next/headers";

export async function generateCsrfToken(): Promise<string> {
  const token = randomBytes(32).toString("hex");
  const cookieStore = await cookies();

  cookieStore.set("csrf-token", token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "strict",
    path: "/",
  });

  return token;
}

export async function validateCsrfToken(formToken: string): Promise<boolean> {
  const cookieStore = await cookies();
  const cookieToken = cookieStore.get("csrf-token")?.value;

  if (!cookieToken || !formToken) return false;

  return cookieToken === formToken;
}
```

### Using CSRF Token in a Form

```tsx
// app/transfer/page.tsx
import { generateCsrfToken } from "@/lib/csrf";

export default async function TransferPage() {
  const csrfToken = await generateCsrfToken();

  return (
    <form action="/api/transfer" method="POST">
      <input type="hidden" name="csrf_token" value={csrfToken} />
      <input type="text" name="to" placeholder="Recipient" />
      <input type="number" name="amount" placeholder="Amount" />
      <button type="submit">Transfer</button>
    </form>
  );
}
```

### Validating in an API Route

```ts
// app/api/transfer/route.ts
import { validateCsrfToken } from "@/lib/csrf";
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const formData = await request.formData();
  const csrfToken = formData.get("csrf_token") as string;

  const isValid = await validateCsrfToken(csrfToken);
  if (!isValid) {
    return NextResponse.json(
      { error: "Invalid CSRF token" },
      { status: 403 }
    );
  }

  // Process the transfer...
  return NextResponse.json({ success: true });
}
```

---

### 3. Double Submit Cookie Pattern

Instead of storing the token server-side, the token is both:
- Set as a cookie (httpOnly)
- Sent in the request body/header

The server verifies they match. An attacker can't read the cookie to include it in the form.

```ts
// middleware.ts — Set CSRF cookie on every response
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  if (!request.cookies.get("csrf-double")) {
    const token = crypto.randomUUID();
    response.cookies.set("csrf-double", token, {
      httpOnly: false, // Must be readable by JavaScript
      secure: true,
      sameSite: "strict",
      path: "/",
    });
  }

  return response;
}
```

Client-side code reads the cookie and includes it in requests:

```tsx
"use client";

function getCsrfToken(): string {
  const match = document.cookie.match(/csrf-double=([^;]+)/);
  return match ? match[1] : "";
}

export function TransferForm() {
  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();

    await fetch("/api/transfer", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "X-CSRF-Token": getCsrfToken(),
      },
      body: JSON.stringify({ to: "recipient", amount: 100 }),
    });
  }

  return (
    <form onSubmit={handleSubmit}>
      <button type="submit">Transfer</button>
    </form>
  );
}
```

Server validation:

```ts
// app/api/transfer/route.ts
import { cookies } from "next/headers";
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const headerToken = request.headers.get("X-CSRF-Token");
  const cookieStore = await cookies();
  const cookieToken = cookieStore.get("csrf-double")?.value;

  if (!headerToken || !cookieToken || headerToken !== cookieToken) {
    return NextResponse.json({ error: "CSRF validation failed" }, { status: 403 });
  }

  // Process request...
  return NextResponse.json({ success: true });
}
```

---

## How Next.js Server Actions Handle CSRF

Next.js Server Actions have **built-in CSRF protection**. Here's how:

### Automatic Protections

1. **Origin checking** — Next.js verifies the `Origin` header matches the app's host
2. **POST only** — Server Actions only accept POST requests
3. **Encrypted action IDs** — The action ID is bound to the server; attackers can't guess it
4. **Non-guessable endpoints** — Unlike `/api/transfer`, the action endpoint is opaque

```tsx
// This Server Action is CSRF-protected by default
export default function DeleteButton({ postId }: { postId: string }) {
  async function deletePost() {
    "use server";
    await prisma.post.delete({ where: { id: postId } });
    revalidatePath("/posts");
  }

  return (
    <form action={deletePost}>
      <button type="submit">Delete</button>
    </form>
  );
}
```

> [!tip] If you're using Server Actions for mutations, you get CSRF protection for free. No need to implement custom CSRF tokens.

### Configuring Allowed Origins

```ts
// next.config.js
module.exports = {
  experimental: {
    serverActions: {
      allowedOrigins: ["my-app.com", "staging.my-app.com"],
    },
  },
};
```

---

## CSRF Protection Checklist

```
✅ Use SameSite=Lax or Strict on all session cookies
✅ Prefer Server Actions over raw API routes for mutations
✅ Implement CSRF tokens for traditional form submissions
✅ Validate Origin/Referer headers on API routes
✅ Use httpOnly and Secure flags on sensitive cookies
✅ Never use GET for state-changing operations
✅ Configure allowedOrigins for Server Actions if using custom domains
```

---

## When CSRF Protection Is NOT Needed

- **Stateless APIs using Bearer tokens** — CSRF exploits cookies; Bearer tokens in `Authorization` headers are not sent automatically
- **Read-only GET requests** — CSRF targets state changes
- **APIs behind API keys** — not cookie-based auth

> [!warning] CSRF protection is only needed when authentication relies on **cookies** that are automatically included by the browser. Token-based auth (Authorization header) is inherently immune.

---

## Key Takeaways

- CSRF exploits the browser's automatic cookie inclusion on cross-site requests
- `SameSite=Lax` is the baseline defense — blocks cross-site POST requests
- CSRF tokens provide defense-in-depth for traditional form submissions
- Double submit cookie works without server-side storage
- **Next.js Server Actions have built-in CSRF protection** — prefer them for mutations
- API routes that use cookie-based auth still need manual CSRF protection
- Never perform state changes via GET requests
