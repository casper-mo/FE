# CORS: Understanding and Configuring

## Overview

CORS (Cross-Origin Resource Sharing) is a browser security mechanism that controls how resources on one origin can be requested from a different origin. It extends the **Same-Origin Policy** (SOP).

---

## Same-Origin Policy

Two URLs have the same origin if they share the same **protocol**, **host**, and **port**.

```
https://example.com/page    ← origin
  │       │            │
  protocol host        port (443 implicit)

Same origin:
  https://example.com/page1  ✅
  https://example.com/page2  ✅

Different origin:
  http://example.com         ❌ (different protocol)
  https://api.example.com    ❌ (different host)
  https://example.com:8080   ❌ (different port)
```

> [!note]
> SOP blocks **reading** cross-origin responses in JavaScript. It does NOT block sending requests — the request is still made; the browser just hides the response.

---

## Simple vs Preflight Requests

### Simple Requests (No Preflight)

A request is "simple" if it meets **all** of these conditions:

- Method: `GET`, `HEAD`, or `POST`
- Headers: only safe headers (`Accept`, `Content-Type`, `Content-Language`, etc.)
- Content-Type: only `text/plain`, `multipart/form-data`, or `application/x-www-form-urlencoded`

```typescript
// Simple request — no preflight
fetch("https://api.example.com/data");

fetch("https://api.example.com/form", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded" },
  body: "name=John",
});
```

### Preflight Requests

Any request that doesn't meet "simple" criteria triggers an **OPTIONS preflight**:

```typescript
// This triggers a preflight because of Content-Type: application/json
fetch("https://api.example.com/data", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "John" }),
});
```

```
Preflight flow:
1. Browser sends OPTIONS request:
   OPTIONS /data HTTP/1.1
   Origin: https://mysite.com
   Access-Control-Request-Method: POST
   Access-Control-Request-Headers: Content-Type

2. Server responds with allowed methods/headers:
   HTTP/1.1 204 No Content
   Access-Control-Allow-Origin: https://mysite.com
   Access-Control-Allow-Methods: POST, GET
   Access-Control-Allow-Headers: Content-Type
   Access-Control-Max-Age: 86400

3. Browser sends actual request (if preflight passed)
```

---

## CORS Headers

### Response Headers (Server → Browser)

| Header                             | Purpose                            | Example                       |
| ---------------------------------- | ---------------------------------- | ----------------------------- |
| `Access-Control-Allow-Origin`      | Allowed origin(s)                  | `https://mysite.com` or `*`   |
| `Access-Control-Allow-Methods`     | Allowed HTTP methods               | `GET, POST, PUT, DELETE`      |
| `Access-Control-Allow-Headers`     | Allowed request headers            | `Content-Type, Authorization` |
| `Access-Control-Expose-Headers`    | Headers the client can read        | `X-Total-Count, X-Request-Id` |
| `Access-Control-Allow-Credentials` | Allow cookies/auth                 | `true`                        |
| `Access-Control-Max-Age`           | Preflight cache duration (seconds) | `86400`                       |

### Request Headers (Browser → Server, automatic)

| Header                           | Purpose                    |
| -------------------------------- | -------------------------- |
| `Origin`                         | The requesting origin      |
| `Access-Control-Request-Method`  | Method for actual request  |
| `Access-Control-Request-Headers` | Headers for actual request |

---

## Credentials with CORS

```typescript
// Client: include credentials (cookies, auth headers)
fetch("https://api.example.com/user", {
  credentials: "include", // Send cookies cross-origin
});
```

```typescript
// Server: Must explicitly allow credentials
// ❌ Cannot use wildcard * with credentials
res.setHeader("Access-Control-Allow-Origin", "https://mysite.com"); // Must be specific
res.setHeader("Access-Control-Allow-Credentials", "true");
```

> [!warning]
> When `Access-Control-Allow-Credentials: true`, the `Access-Control-Allow-Origin` header **cannot** be `*`. It must be the specific origin.

---

## Configuring CORS in Next.js

### API Routes (App Router)

```typescript
// app/api/data/route.ts
import { NextRequest, NextResponse } from "next/server";

const ALLOWED_ORIGINS = ["https://mysite.com", "https://staging.mysite.com"];

function getCorsHeaders(origin: string | null) {
  const headers: Record<string, string> = {
    "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type, Authorization",
    "Access-Control-Max-Age": "86400",
  };

  if (origin && ALLOWED_ORIGINS.includes(origin)) {
    headers["Access-Control-Allow-Origin"] = origin;
    headers["Access-Control-Allow-Credentials"] = "true";
  }

  return headers;
}

// Handle preflight
export async function OPTIONS(request: NextRequest) {
  const origin = request.headers.get("origin");
  return new NextResponse(null, {
    status: 204,
    headers: getCorsHeaders(origin),
  });
}

// Handle actual request
export async function GET(request: NextRequest) {
  const origin = request.headers.get("origin");
  const data = { message: "Hello from API" };

  return NextResponse.json(data, {
    headers: getCorsHeaders(origin),
  });
}
```

### CORS Middleware

```typescript
// middleware.ts — Apply CORS to all API routes
import { NextRequest, NextResponse } from "next/server";

const ALLOWED_ORIGINS = new Set([
  "https://mysite.com",
  "https://app.mysite.com",
]);

export function middleware(request: NextRequest) {
  const origin = request.headers.get("origin") ?? "";
  const isAllowed = ALLOWED_ORIGINS.has(origin);

  // Handle preflight
  if (request.method === "OPTIONS") {
    return new NextResponse(null, {
      status: 204,
      headers: {
        "Access-Control-Allow-Origin": isAllowed ? origin : "",
        "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
        "Access-Control-Allow-Headers": "Content-Type, Authorization",
        "Access-Control-Allow-Credentials": "true",
        "Access-Control-Max-Age": "86400",
      },
    });
  }

  const response = NextResponse.next();
  if (isAllowed) {
    response.headers.set("Access-Control-Allow-Origin", origin);
    response.headers.set("Access-Control-Allow-Credentials", "true");
  }
  return response;
}

export const config = {
  matcher: "/api/:path*",
};
```

### Using `next.config.js` Headers

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
module.exports = {
  async headers() {
    return [
      {
        source: "/api/:path*",
        headers: [
          { key: "Access-Control-Allow-Origin", value: "https://mysite.com" },
          {
            key: "Access-Control-Allow-Methods",
            value: "GET, POST, PUT, DELETE, OPTIONS",
          },
          {
            key: "Access-Control-Allow-Headers",
            value: "Content-Type, Authorization",
          },
          { key: "Access-Control-Max-Age", value: "86400" },
        ],
      },
    ];
  },
};
```

---

## Proxy Pattern for Development

Instead of configuring CORS, proxy API requests through your dev server.

```javascript
// next.config.js — Proxy API calls in development
/** @type {import('next').NextConfig} */
module.exports = {
  async rewrites() {
    return [
      {
        source: "/api/:path*",
        destination: "https://api.example.com/:path*", // Proxied to external API
      },
    ];
  },
};
```

```typescript
// Now fetch from same origin — no CORS needed
const data = await fetch("/api/products").then((r) => r.json());
// The request goes to your Next.js server, which proxies it to api.example.com
```

> [!tip]
> The proxy pattern is ideal for development. In production, use proper CORS headers or deploy the API and frontend on the same origin.

---

## Express.js CORS Setup

```typescript
import cors from "cors";
import express from "express";

const app = express();

// Simple: Allow all origins
app.use(cors());

// Configured: Strict CORS
app.use(
  cors({
    origin: ["https://mysite.com", "https://staging.mysite.com"],
    methods: ["GET", "POST", "PUT", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"],
    credentials: true,
    maxAge: 86400,
  }),
);

// Dynamic origin validation
app.use(
  cors({
    origin: (origin, callback) => {
      const allowedOrigins = ["https://mysite.com"];
      if (!origin || allowedOrigins.includes(origin)) {
        callback(null, true);
      } else {
        callback(new Error("Not allowed by CORS"));
      }
    },
  }),
);
```

---

## Common CORS Errors and Fixes

| Error                                      | Fix                                          |
| ------------------------------------------ | -------------------------------------------- |
| No 'Access-Control-Allow-Origin' header    | Add the header on the server response        |
| Wildcard `*` with credentials              | Set specific origin instead of `*`           |
| Preflight response doesn't have 200 status | Handle `OPTIONS` requests on the server      |
| Request header not allowed                 | Add header to `Access-Control-Allow-Headers` |
| Method not allowed                         | Add method to `Access-Control-Allow-Methods` |

---

## Key Takeaways

- CORS is enforced by the **browser**, not the server
- **Simple requests** skip preflight; custom headers or `application/json` trigger preflight
- Always handle `OPTIONS` requests for preflight
- Never use `*` with `credentials: 'include'`
- Use **proxy rewrites** in development to avoid CORS entirely
- Cache preflight with `Access-Control-Max-Age` to reduce OPTIONS requests
- `Access-Control-Expose-Headers` is needed for client to read custom response headers
