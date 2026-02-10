# Middleware-Based Auth: Protecting Routes

Next.js middleware runs **before** every matched request, making it the ideal place to enforce authentication at the edge — before any page or API code executes.

---

## How Middleware Works for Auth

```
Request → Middleware → Authenticated? → Yes → Render Page
                                      → No  → Redirect to /login
```

Middleware runs on the **Edge Runtime**, so it's fast and executes close to the user. It has access to cookies and headers but **not** to the database directly.

---

## Basic Setup

### `middleware.ts`

```ts
// middleware.ts (root of project)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("next-auth.session-token")?.value
    || request.cookies.get("__Secure-next-auth.session-token")?.value;

  const isAuthPage = request.nextUrl.pathname.startsWith("/login")
    || request.nextUrl.pathname.startsWith("/register");

  // If no token and trying to access protected route
  if (!token && !isAuthPage) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("callbackUrl", request.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }

  // If authenticated and trying to access auth pages
  if (token && isAuthPage) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: [
    "/dashboard/:path*",
    "/settings/:path*",
    "/admin/:path*",
    "/login",
    "/register",
  ],
};
```

> [!tip] The `config.matcher` array defines which routes the middleware runs on. Use it to avoid running middleware on static assets, `_next`, or public pages.

---

## Using Auth.js v5 with Middleware

Auth.js v5 provides a built-in middleware helper:

```ts
// middleware.ts
import { auth } from "@/auth";

export default auth((req) => {
  const isLoggedIn = !!req.auth;
  const isOnDashboard = req.nextUrl.pathname.startsWith("/dashboard");
  const isOnAdmin = req.nextUrl.pathname.startsWith("/admin");
  const isOnLogin = req.nextUrl.pathname.startsWith("/login");

  if (isOnDashboard && !isLoggedIn) {
    return Response.redirect(new URL("/login", req.nextUrl));
  }

  if (isOnAdmin && req.auth?.user?.role !== "admin") {
    return Response.redirect(new URL("/unauthorized", req.nextUrl));
  }

  if (isOnLogin && isLoggedIn) {
    return Response.redirect(new URL("/dashboard", req.nextUrl));
  }
});

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],
};
```

> [!warning] The `auth()` middleware wrapper only decodes the JWT — it does **not** make a database call. If a session was revoked in the database, the JWT may still be valid until it expires.

---

## Route Matching Patterns

### Specific paths

```ts
export const config = {
  matcher: ["/dashboard/:path*", "/api/protected/:path*"],
};
```

### Regex-based exclusion (match everything except public routes)

```ts
export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico|public).*)"],
};
```

### Matching all routes

```ts
export const config = {
  matcher: ["/:path*"],
};
```

> [!tip] Use the negative lookahead pattern `(?!...)` to exclude static files and API routes you want to keep public.

---

## Reading Session Tokens in Middleware

### JWT Token Decoding (without Auth.js wrapper)

```ts
import { jwtVerify } from "jose";
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

const secret = new TextEncoder().encode(process.env.AUTH_SECRET);

async function getSession(request: NextRequest) {
  const token = request.cookies.get("next-auth.session-token")?.value;
  if (!token) return null;

  try {
    const { payload } = await jwtVerify(token, secret);
    return payload;
  } catch {
    return null;
  }
}

export async function middleware(request: NextRequest) {
  const session = await getSession(request);

  if (!session) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  // Add user info to headers for downstream use
  const response = NextResponse.next();
  response.headers.set("x-user-id", session.sub as string);
  response.headers.set("x-user-role", session.role as string);

  return response;
}
```

---

## Protected API Routes via Middleware

```ts
export function middleware(request: NextRequest) {
  const token = request.cookies.get("next-auth.session-token")?.value;

  if (request.nextUrl.pathname.startsWith("/api/protected") && !token) {
    return NextResponse.json(
      { error: "Authentication required" },
      { status: 401 }
    );
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/api/protected/:path*"],
};
```

---

## Pattern: Callback URL for Post-Login Redirect

```ts
export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;

  if (!token) {
    const url = new URL("/login", request.url);
    url.searchParams.set("callbackUrl", request.nextUrl.pathname + request.nextUrl.search);
    return NextResponse.redirect(url);
  }

  return NextResponse.next();
}
```

After login, redirect back:

```tsx
// app/login/page.tsx
import { signIn } from "@/auth";

export default function LoginPage({
  searchParams,
}: {
  searchParams: { callbackUrl?: string };
}) {
  const callbackUrl = searchParams.callbackUrl || "/dashboard";

  return (
    <form
      action={async () => {
        "use server";
        await signIn("google", { redirectTo: callbackUrl });
      }}
    >
      <button>Sign in with Google</button>
    </form>
  );
}
```

---

## Middleware Execution Order

```
1. next.config.js headers/redirects
2. middleware.ts
3. Route matching
4. Page/Layout rendering
```

Middleware runs **after** `next.config.js` redirects but **before** any rendering.

---

## Common Pitfalls

> [!warning] **Don't do heavy computation in middleware.** It runs on every matched request and uses the Edge Runtime. Keep it lightweight — validate tokens, check cookies, redirect.

- **Don't call databases directly** — Edge Runtime doesn't support most database drivers
- **Don't import Node.js modules** — `fs`, `path`, `crypto` (use `jose` instead of `jsonwebtoken`)
- **Always set matcher** — without it, middleware runs on every request including static assets

---

## Key Takeaways

- Middleware is the first line of defense for route protection
- Use `config.matcher` to scope middleware to specific routes
- Auth.js v5 `auth()` wrapper auto-decodes JWT sessions
- For manual JWT verification, use `jose` (Edge-compatible)
- Always handle callback URLs for post-login redirects
- Keep middleware lightweight — no database calls, no heavy computation
- Middleware redirects are **server-side** (302) — no flash of protected content
