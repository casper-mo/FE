# Content Security Policy (CSP) Configuration

## Overview

Content Security Policy is a security header that tells the browser **which sources are allowed** to load resources (scripts, styles, images, etc.). It's one of the most effective defenses against XSS.

> [!note]
> CSP works as a **whitelist**. Anything not explicitly allowed is blocked. The browser reports violations, helping you find issues.

---

## How CSP Works

```
Server sends header:
  Content-Security-Policy: script-src 'self' https://cdn.example.com

Browser receives page and:
  ✅ Loads scripts from same origin
  ✅ Loads scripts from cdn.example.com
  ❌ Blocks inline <script> tags
  ❌ Blocks scripts from evil.com
  ❌ Blocks eval()
```

---

## CSP Directives

### Common Directives

| Directive         | Controls                    | Example                              |
| ----------------- | --------------------------- | ------------------------------------ |
| `default-src`     | Fallback for all types      | `default-src 'self'`                 |
| `script-src`      | JavaScript sources          | `script-src 'self' 'nonce-abc'`      |
| `style-src`       | CSS sources                 | `style-src 'self' 'unsafe-inline'`   |
| `img-src`         | Image sources               | `img-src 'self' data: https:`        |
| `connect-src`     | Fetch/XHR/WebSocket targets | `connect-src 'self' https://api.com` |
| `font-src`        | Font sources                | `font-src 'self' https://fonts.com`  |
| `frame-src`       | iframe sources              | `frame-src 'none'`                   |
| `frame-ancestors` | Who can embed this page     | `frame-ancestors 'none'`             |
| `base-uri`        | `<base>` tag restriction    | `base-uri 'self'`                    |
| `form-action`     | Form submission targets     | `form-action 'self'`                 |
| `object-src`      | Plugins (Flash, etc.)       | `object-src 'none'`                  |
| `media-src`       | Audio/video sources         | `media-src 'self'`                   |
| `worker-src`      | Web Worker sources          | `worker-src 'self' blob:`            |

### Source Values

| Value              | Meaning                                          |
| ------------------ | ------------------------------------------------ |
| `'self'`           | Same origin                                      |
| `'none'`           | Block everything                                 |
| `'unsafe-inline'`  | Allow inline scripts/styles (avoid!)             |
| `'unsafe-eval'`    | Allow `eval()` (avoid!)                          |
| `'nonce-{random}'` | Allow specific inline script with matching nonce |
| `'strict-dynamic'` | Trust scripts loaded by trusted scripts          |
| `https:`           | Any HTTPS source                                 |
| `data:`            | Data URIs                                        |
| `blob:`            | Blob URIs                                        |
| `*.example.com`    | Wildcard subdomain                               |

---

## Nonce for Inline Scripts

A nonce is a random value generated per request that allows specific inline scripts.

```typescript
// middleware.ts — Generate nonce per request
import { NextRequest, NextResponse } from "next/server";
import crypto from "crypto";

export function middleware(request: NextRequest) {
  const nonce = crypto.randomBytes(16).toString("base64");

  const csp = `
    default-src 'self';
    script-src 'self' 'nonce-${nonce}' 'strict-dynamic';
    style-src 'self' 'nonce-${nonce}';
    img-src 'self' blob: data:;
    font-src 'self';
    connect-src 'self' https://api.example.com;
    frame-ancestors 'none';
    base-uri 'self';
    form-action 'self';
    object-src 'none';
  `
    .replace(/\s{2,}/g, " ")
    .trim();

  const response = NextResponse.next();
  response.headers.set("Content-Security-Policy", csp);
  response.headers.set("X-Nonce", nonce);

  return response;
}
```

```tsx
// app/layout.tsx — Use nonce in scripts
import { headers } from "next/headers";
import Script from "next/script";

export default async function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const headersList = await headers();
  const nonce = headersList.get("x-nonce") ?? "";

  return (
    <html>
      <head>
        {/* Nonce allows this specific inline script */}
        <Script nonce={nonce} strategy="beforeInteractive">
          {`console.log('Hello from inline script');`}
        </Script>
      </head>
      <body>{children}</body>
    </html>
  );
}
```

> [!warning]
> The nonce must be **unique per request** and cryptographically random. Never reuse nonces across requests.

---

## `strict-dynamic`

`strict-dynamic` allows scripts loaded by **already trusted** scripts, creating a chain of trust.

```
Content-Security-Policy: script-src 'nonce-abc123' 'strict-dynamic'
```

```html
<!-- This script is trusted (has the nonce) -->
<script nonce="abc123" src="/app.js"></script>

<!-- app.js can dynamically load other scripts — they're trusted too -->
<script>
  // This dynamically-added script is allowed because of strict-dynamic
  const script = document.createElement("script");
  script.src = "https://cdn.example.com/lib.js";
  document.head.appendChild(script);
</script>
```

> [!tip]
> `strict-dynamic` is recommended for modern CSP. It simplifies configuration by cascading trust from your nonce'd scripts.

---

## Report-Only Mode

Test your CSP without blocking anything. Violations are reported but not enforced.

```typescript
// Start with report-only to find issues
const headers = {
  "Content-Security-Policy-Report-Only": `
    default-src 'self';
    script-src 'self';
    report-uri /api/csp-report;
    report-to csp-endpoint;
  `,
};

// After testing, switch to enforcement
const enforcedHeaders = {
  "Content-Security-Policy": `
    default-src 'self';
    script-src 'self' 'nonce-${nonce}';
  `,
};
```

### CSP Violation Reporting Endpoint

```typescript
// app/api/csp-report/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const report = await request.json();

  console.log("CSP Violation:", {
    blockedUri: report["csp-report"]?.["blocked-uri"],
    violatedDirective: report["csp-report"]?.["violated-directive"],
    documentUri: report["csp-report"]?.["document-uri"],
    originalPolicy: report["csp-report"]?.["original-policy"],
  });

  // Log to monitoring service
  // await logToSentry(report);

  return NextResponse.json({ received: true });
}
```

---

## Next.js CSP Configuration

### Using `next.config.js`

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          {
            key: "Content-Security-Policy",
            value: [
              "default-src 'self'",
              "script-src 'self' 'unsafe-eval' 'unsafe-inline'", // Dev mode needs these
              "style-src 'self' 'unsafe-inline'",
              "img-src 'self' blob: data: https:",
              "font-src 'self' https://fonts.gstatic.com",
              "connect-src 'self' https://api.example.com",
              "frame-ancestors 'none'",
              "base-uri 'self'",
              "form-action 'self'",
            ].join("; "),
          },
        ],
      },
    ];
  },
};

module.exports = nextConfig;
```

### Production-Ready CSP with Nonce (Middleware)

```typescript
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");

  const isDev = process.env.NODE_ENV === "development";

  const cspDirectives = [
    `default-src 'self'`,
    isDev
      ? `script-src 'self' 'unsafe-eval' 'unsafe-inline'`
      : `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'`,
    isDev
      ? `style-src 'self' 'unsafe-inline'`
      : `style-src 'self' 'nonce-${nonce}'`,
    `img-src 'self' blob: data: https:`,
    `font-src 'self'`,
    `connect-src 'self' https://api.example.com ${isDev ? "ws:" : ""}`,
    `frame-ancestors 'none'`,
    `base-uri 'self'`,
    `form-action 'self'`,
    `object-src 'none'`,
  ];

  const response = NextResponse.next();

  response.headers.set("Content-Security-Policy", cspDirectives.join("; "));

  // Pass nonce to the page
  response.headers.set("X-Nonce", nonce);

  return response;
}

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"],
};
```

> [!warning]
> In development, Next.js requires `unsafe-eval` and `unsafe-inline` for hot module replacement. Use a relaxed CSP in dev and strict in production.

---

## Common CSP Recipes

### Strict CSP (Recommended)

```
Content-Security-Policy:
  default-src 'none';
  script-src 'nonce-{random}' 'strict-dynamic' https:;
  style-src 'nonce-{random}';
  img-src 'self' https:;
  font-src 'self';
  connect-src 'self' https://api.example.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
  object-src 'none';
```

### Google Analytics Compatible

```
Content-Security-Policy:
  script-src 'self' 'nonce-{random}' 'strict-dynamic' https://www.googletagmanager.com;
  connect-src 'self' https://www.google-analytics.com https://analytics.google.com;
  img-src 'self' https://www.google-analytics.com;
```

---

## Key Takeaways

- CSP is a **whitelist** — block everything, allow only what's needed
- Use **nonces** for inline scripts instead of `unsafe-inline`
- **`strict-dynamic`** cascades trust to dynamically loaded scripts
- Start with **report-only mode** to find violations without breaking your site
- Different CSP for **development** (relaxed) vs **production** (strict)
- `frame-ancestors: 'none'` prevents clickjacking
- `object-src: 'none'` blocks plugin-based attacks
