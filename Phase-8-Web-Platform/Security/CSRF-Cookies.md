# CSRF Tokens and SameSite Cookies

## Overview

Cross-Site Request Forgery (CSRF) is an attack that tricks a user's browser into making an **unintended request** to a site where they're authenticated. The attacker exploits that the browser automatically attaches cookies to requests.

---

## How CSRF Works

```
1. User logs into bank.com → browser stores session cookie
2. User visits evil.com (in another tab)
3. evil.com has: <form action="https://bank.com/transfer" method="POST">
                   <input name="to" value="attacker" />
                   <input name="amount" value="10000" />
                 </form>
                 <script>document.forms[0].submit()</script>
4. Browser sends POST to bank.com WITH the session cookie
5. bank.com processes the transfer — it looks legitimate!
```

> [!warning]
> CSRF doesn't require XSS. It works because browsers automatically include cookies in cross-origin requests (unless `SameSite` is set).

---

## SameSite Cookie Attribute

The `SameSite` attribute controls whether cookies are sent with cross-site requests.

### SameSite Values

| Value    | Cross-site GET | Cross-site POST | Safe for CSRF?  |
| -------- | -------------- | --------------- | --------------- |
| `Strict` | ❌ Not sent    | ❌ Not sent     | ✅ Most secure  |
| `Lax`    | ✅ Sent        | ❌ Not sent     | ✅ Good default |
| `None`   | ✅ Sent        | ✅ Sent         | ❌ Vulnerable   |

### Setting SameSite Cookies

```typescript
// Express.js / Node.js
import { Response } from "express";

function setSessionCookie(res: Response, sessionId: string) {
  res.cookie("session", sessionId, {
    httpOnly: true, // Not accessible via JavaScript
    secure: true, // Only sent over HTTPS
    sameSite: "lax", // Blocks cross-site POST requests
    maxAge: 24 * 60 * 60 * 1000, // 24 hours
    path: "/",
  });
}
```

```typescript
// Next.js API route
import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const response = NextResponse.json({ success: true });

  response.cookies.set("session", "abc123", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    maxAge: 60 * 60 * 24, // 24 hours
    path: "/",
  });

  return response;
}
```

> [!tip]
> Modern browsers default to `SameSite=Lax` if no `SameSite` attribute is set. This provides baseline CSRF protection.

### When to Use Each Value

```
SameSite=Strict
├── Best for: session cookies, auth tokens
├── Downside: Cookie not sent when clicking link TO your site
└── Example: Banking, admin panels

SameSite=Lax (recommended default)
├── Best for: most authentication cookies
├── Allows: top-level GET navigations (clicking links)
├── Blocks: POST from cross-origin, iframes, AJAX
└── Example: Most web apps

SameSite=None; Secure
├── Best for: third-party cookies (embeds, widgets)
├── MUST include Secure flag
└── Example: Payment widgets, embedded auth
```

---

## CSRF Token Pattern

CSRF tokens provide an additional layer of protection. The server generates a unique token, embeds it in the form, and validates it on submission.

### Server-Side Token Generation

```typescript
import crypto from "crypto";

// Generate a CSRF token
function generateCSRFToken(): string {
  return crypto.randomBytes(32).toString("hex");
}

// Store token in session
function setCSRFToken(session: any): string {
  const token = generateCSRFToken();
  session.csrfToken = token;
  return token;
}

// Validate token
function validateCSRFToken(session: any, token: string): boolean {
  return session.csrfToken === token && token.length > 0;
}
```

### Form Submission with CSRF Token

```tsx
// Server component: Embed token in form
async function TransferForm() {
  const token = await getCSRFToken();

  return (
    <form action="/api/transfer" method="POST">
      <input type="hidden" name="_csrf" value={token} />
      <input name="to" placeholder="Recipient" />
      <input name="amount" type="number" placeholder="Amount" />
      <button type="submit">Transfer</button>
    </form>
  );
}
```

### API Validation Middleware

```typescript
// Express middleware for CSRF validation
import { Request, Response, NextFunction } from "express";

function csrfProtection(req: Request, res: Response, next: NextFunction) {
  // Skip for safe methods
  if (["GET", "HEAD", "OPTIONS"].includes(req.method)) {
    return next();
  }

  const token = req.body._csrf || req.headers["x-csrf-token"];

  if (!token || token !== req.session?.csrfToken) {
    return res.status(403).json({ error: "Invalid CSRF token" });
  }

  next();
}

app.use(csrfProtection);
```

---

## Double Submit Cookie Pattern

This stateless pattern doesn't require server-side session storage.

```typescript
// 1. Set a CSRF cookie (readable by JavaScript, NOT HttpOnly)
function setCSRFCookie(): string {
  const token = crypto.randomUUID();
  document.cookie = `csrf=${token}; Path=/; SameSite=Strict; Secure`;
  return token;
}

// 2. Include the token in request headers
async function secureFetch(url: string, options: RequestInit = {}) {
  const csrfToken = getCookie("csrf");

  return fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      "X-CSRF-Token": csrfToken ?? "",
    },
    credentials: "include",
  });
}

// 3. Server validates: cookie value === header value
function validateDoubleSubmit(req: Request): boolean {
  const cookieToken = req.cookies.csrf;
  const headerToken = req.headers["x-csrf-token"];
  return cookieToken === headerToken && !!cookieToken;
}
```

> [!note]
> The double submit pattern works because an attacker can't read the CSRF cookie value from another origin (same-origin policy), so they can't set the matching header.

---

## Framework-Specific CSRF Handling

### Next.js (Server Actions)

```tsx
// Next.js Server Actions have built-in CSRF protection.
// The action is tied to the page's origin and uses a hidden token.
"use server";

export async function createPost(formData: FormData) {
  // Next.js validates the origin automatically
  const title = formData.get("title") as string;
  const body = formData.get("body") as string;
  await db.posts.create({ title, body });
}
```

### Custom React Hook for CSRF

```tsx
import { useEffect, useState } from "react";

function useCSRF() {
  const [token, setToken] = useState<string>("");

  useEffect(() => {
    // Fetch CSRF token from server
    fetch("/api/csrf-token", { credentials: "include" })
      .then((res) => res.json())
      .then((data) => setToken(data.token));
  }, []);

  const csrfFetch = async (url: string, options: RequestInit = {}) => {
    return fetch(url, {
      ...options,
      headers: {
        ...(options.headers as Record<string, string>),
        "X-CSRF-Token": token,
        "Content-Type": "application/json",
      },
      credentials: "include",
    });
  };

  return { token, csrfFetch };
}

// Usage
function TransferForm() {
  const { token, csrfFetch } = useCSRF();

  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    await csrfFetch("/api/transfer", {
      method: "POST",
      body: JSON.stringify(Object.fromEntries(formData)),
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="hidden" name="_csrf" value={token} />
      <input name="amount" type="number" />
      <button type="submit">Transfer</button>
    </form>
  );
}
```

---

## CSRF Defense Summary

| Defense               | Stateful? | Complexity | Protection Level |
| --------------------- | --------- | ---------- | ---------------- |
| `SameSite=Lax`        | No        | Low        | Good             |
| `SameSite=Strict`     | No        | Low        | Best             |
| CSRF Token (sync)     | Yes       | Medium     | Best             |
| Double Submit Cookie  | No        | Medium     | Good             |
| Check `Origin` header | No        | Low        | Moderate         |

> [!tip]
> Best practice: Use `SameSite=Lax` cookies **plus** CSRF tokens for defense in depth. `SameSite` alone covers most cases, but tokens protect against subdomains and browser bugs.

---

## Key Takeaways

- CSRF exploits automatic cookie sending — the attacker doesn't need to steal cookies
- **`SameSite=Lax`** is the best default — blocks cross-origin POST while allowing navigation
- **CSRF tokens** add an extra layer — server generates, form includes, server validates
- **Double submit cookie** pattern works without server-side state
- Next.js Server Actions include built-in CSRF protection
- Always use `httpOnly`, `secure`, and `sameSite` on authentication cookies
