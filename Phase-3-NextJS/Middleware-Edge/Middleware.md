# Middleware in Next.js — `middleware.ts`

Middleware allows you to run code **before** a request is completed. It intercepts requests and can rewrite, redirect, modify headers/cookies, or return responses directly.

---

## File Location

```
project-root/
├── middleware.ts   ← Must be at the root (same level as `app/` or `pages/`)
├── app/
├── next.config.js
```

> [!warning] There can only be **one** `middleware.ts` file per project. It must be at the project root, not inside `app/` or `pages/`.

---

## Basic Structure

```ts
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  // Your logic here
  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*", "/api/:path*"],
};
```

---

## `NextRequest` API

`NextRequest` extends the Web `Request` API with convenience methods:

```ts
export function middleware(request: NextRequest) {
  // URL info
  const { pathname, searchParams } = request.nextUrl;
  console.log(pathname);             // "/dashboard/settings"
  console.log(searchParams.get("q")); // "search term"

  // Cookies
  const token = request.cookies.get("session-token")?.value;
  const allCookies = request.cookies.getAll();

  // Headers
  const userAgent = request.headers.get("user-agent");
  const acceptLanguage = request.headers.get("accept-language");

  // Geo (Vercel only)
  const country = request.geo?.country; // "US"
  const city = request.geo?.city;       // "San Francisco"

  // IP
  const ip = request.ip; // "203.0.113.1"

  return NextResponse.next();
}
```

---

## `NextResponse` API

### Redirect

```ts
export function middleware(request: NextRequest) {
  if (request.nextUrl.pathname === "/old-page") {
    return NextResponse.redirect(new URL("/new-page", request.url));
  }
  return NextResponse.next();
}
```

### Rewrite (URL stays the same, content changes)

```ts
export function middleware(request: NextRequest) {
  // Show /app/maintenance/page.tsx but URL stays as /dashboard
  if (isMaintenanceMode) {
    return NextResponse.rewrite(new URL("/maintenance", request.url));
  }
  return NextResponse.next();
}
```

### Setting Headers

```ts
export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  // Add custom headers
  response.headers.set("x-custom-header", "my-value");
  response.headers.set("x-request-id", crypto.randomUUID());

  // Security headers
  response.headers.set("X-Frame-Options", "DENY");
  response.headers.set("X-Content-Type-Options", "nosniff");
  response.headers.set("Referrer-Policy", "strict-origin-when-cross-origin");

  return response;
}
```

### Setting Cookies

```ts
export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  response.cookies.set("visited", "true", {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    maxAge: 60 * 60 * 24, // 1 day
  });

  // Delete a cookie
  response.cookies.delete("old-cookie");

  return response;
}
```

### Returning a Response Directly

```ts
export function middleware(request: NextRequest) {
  if (request.nextUrl.pathname.startsWith("/api/blocked")) {
    return NextResponse.json(
      { error: "This endpoint is blocked" },
      { status: 403 }
    );
  }
  return NextResponse.next();
}
```

---

## Route Matching with `config.matcher`

### Specific paths

```ts
export const config = {
  matcher: ["/dashboard/:path*", "/settings/:path*"],
};
```

### Exclude static files (common pattern)

```ts
export const config = {
  matcher: [
    // Match all paths except static files and images
    "/((?!_next/static|_next/image|favicon.ico|public/).*)",
  ],
};
```

### Regex patterns

```ts
export const config = {
  matcher: [
    // Only match /api routes ending with a number
    "/api/:path(\\d+)",
  ],
};
```

### Conditional matching in code

Instead of `config.matcher`, you can check paths inside the function:

```ts
export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  if (pathname.startsWith("/api")) {
    // API-specific logic
  }

  if (pathname.startsWith("/dashboard")) {
    // Dashboard-specific logic
  }

  return NextResponse.next();
}

// Broad matcher, specific logic inside
export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
};
```

---

## Chaining Middleware Logic

Since there's only one middleware file, chain logic using functions:

```ts
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

function withAuth(request: NextRequest): NextResponse | null {
  const token = request.cookies.get("session")?.value;
  if (!token && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return null;
}

function withHeaders(response: NextResponse): NextResponse {
  response.headers.set("x-request-id", crypto.randomUUID());
  response.headers.set("x-request-time", new Date().toISOString());
  return response;
}

function withLogging(request: NextRequest): void {
  console.log(`[${new Date().toISOString()}] ${request.method} ${request.nextUrl.pathname}`);
}

export function middleware(request: NextRequest) {
  // 1. Log the request
  withLogging(request);

  // 2. Auth check
  const authResponse = withAuth(request);
  if (authResponse) return authResponse;

  // 3. Add headers to the response
  const response = NextResponse.next();
  return withHeaders(response);
}

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
};
```

---

## Passing Data from Middleware to Server Components

Use request headers to pass data downstream:

```ts
// middleware.ts
export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  // Add data to headers for Server Components to read
  response.headers.set("x-pathname", request.nextUrl.pathname);
  response.headers.set("x-country", request.geo?.country || "unknown");

  return response;
}
```

```tsx
// app/layout.tsx
import { headers } from "next/headers";

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  const headersList = await headers();
  const pathname = headersList.get("x-pathname");
  const country = headersList.get("x-country");

  return (
    <html>
      <body>
        <p>Current path: {pathname}</p>
        <p>Country: {country}</p>
        {children}
      </body>
    </html>
  );
}
```

> [!tip] This is a powerful pattern for making request-level information available to Server Components without using client-side state.

---

## Error Handling

```ts
export function middleware(request: NextRequest) {
  try {
    // Your middleware logic
    return NextResponse.next();
  } catch (error) {
    console.error("Middleware error:", error);

    // Return a fallback response instead of crashing
    return NextResponse.next();
  }
}
```

> [!warning] If middleware throws an unhandled error, the entire request fails with a 500. Always wrap risky logic in try/catch.

---

## Key Takeaways

- Middleware runs before every matched request — ideal for auth, redirects, headers
- Only **one** `middleware.ts` per project at the root level
- Use `config.matcher` to scope which routes trigger middleware
- `NextRequest` gives access to cookies, headers, geo, and URL data
- `NextResponse` can redirect, rewrite, set headers/cookies, or return JSON
- Chain multiple concerns (auth, logging, headers) with helper functions
- Pass data to Server Components via custom headers
- Middleware runs on the Edge Runtime — keep it lightweight
