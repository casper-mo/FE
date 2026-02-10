# Secure Headers

## Overview

Security headers instruct the browser to enable specific security features, protecting against common attacks like clickjacking, MIME sniffing, and protocol downgrade.

---

## `Strict-Transport-Security` (HSTS)

Forces browsers to use HTTPS for all future requests to the domain.

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

| Directive           | Purpose                               |
| ------------------- | ------------------------------------- |
| `max-age`           | How long (seconds) to enforce HTTPS   |
| `includeSubDomains` | Apply to all subdomains               |
| `preload`           | Opt into browser's built-in HSTS list |

```typescript
// Express
app.use((req, res, next) => {
  res.setHeader(
    "Strict-Transport-Security",
    "max-age=31536000; includeSubDomains; preload",
  );
  next();
});
```

> [!warning]
> After enabling HSTS with `preload`, it's very difficult to go back to HTTP. **Start with a short `max-age`** (e.g., 300) and increase gradually.

---

## `X-Frame-Options` and `frame-ancestors`

Prevents clickjacking by controlling whether your page can be embedded in iframes.

```
X-Frame-Options: DENY
```

| Value        | Meaning                           |
| ------------ | --------------------------------- |
| `DENY`       | Cannot be framed at all           |
| `SAMEORIGIN` | Can only be framed by same origin |

CSP's `frame-ancestors` is the modern replacement:

```
Content-Security-Policy: frame-ancestors 'none'      /* Same as DENY */
Content-Security-Policy: frame-ancestors 'self'       /* Same as SAMEORIGIN */
Content-Security-Policy: frame-ancestors https://trusted.com
```

> [!note]
> Use both `X-Frame-Options` and CSP `frame-ancestors` for maximum compatibility. `X-Frame-Options` is supported by older browsers.

---

## `X-Content-Type-Options: nosniff`

Prevents MIME-type sniffing. The browser won't try to guess the content type.

```
X-Content-Type-Options: nosniff
```

Without this header, a browser might interpret a `.txt` file as JavaScript if it contains JS-like content — leading to XSS.

---

## `Referrer-Policy`

Controls how much referrer information is sent with requests.

```
Referrer-Policy: strict-origin-when-cross-origin
```

| Value                             | Referrer sent cross-origin         |
| --------------------------------- | ---------------------------------- |
| `no-referrer`                     | Never sent                         |
| `origin`                          | Origin only (no path)              |
| `same-origin`                     | Only for same-origin               |
| `strict-origin`                   | Origin only, HTTPS→HTTPS only      |
| `strict-origin-when-cross-origin` | Full URL same-origin, origin cross |
| `no-referrer-when-downgrade`      | Full URL, not on HTTPS→HTTP        |

> [!tip]
> `strict-origin-when-cross-origin` is the **recommended default**. It sends full URLs to same-origin, but only the origin to cross-origin requests, and nothing on protocol downgrade.

---

## `Permissions-Policy`

Controls which browser features (camera, microphone, geolocation) your page can use.

```
Permissions-Policy: camera=(), microphone=(), geolocation=(self), fullscreen=(self "https://youtube.com")
```

| Feature       | Empty `()` | `(self)`         | `(*)`       |
| ------------- | ---------- | ---------------- | ----------- |
| `camera`      | Disabled   | Same origin only | All origins |
| `microphone`  | Disabled   | Same origin only | All origins |
| `geolocation` | Disabled   | Same origin only | All origins |
| `fullscreen`  | Disabled   | Same origin only | All origins |
| `payment`     | Disabled   | Same origin only | All origins |
| `autoplay`    | Disabled   | Same origin only | All origins |

```typescript
const permissionsPolicy = [
  "camera=()",
  "microphone=()",
  "geolocation=(self)",
  "payment=(self)",
  "usb=()",
  "interest-cohort=()", // Opt out of FLoC/Topics
].join(", ");
```

---

## Setting All Headers in Next.js

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
module.exports = {
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          // HSTS
          {
            key: "Strict-Transport-Security",
            value: "max-age=31536000; includeSubDomains; preload",
          },
          // Prevent clickjacking
          {
            key: "X-Frame-Options",
            value: "DENY",
          },
          // Prevent MIME sniffing
          {
            key: "X-Content-Type-Options",
            value: "nosniff",
          },
          // Control referrer
          {
            key: "Referrer-Policy",
            value: "strict-origin-when-cross-origin",
          },
          // Permissions
          {
            key: "Permissions-Policy",
            value:
              "camera=(), microphone=(), geolocation=(self), payment=(self)",
          },
          // CSP
          {
            key: "Content-Security-Policy",
            value: [
              "default-src 'self'",
              "script-src 'self'",
              "style-src 'self' 'unsafe-inline'",
              "img-src 'self' data: blob:",
              "font-src 'self'",
              "frame-ancestors 'none'",
              "base-uri 'self'",
              "form-action 'self'",
              "object-src 'none'",
              "upgrade-insecure-requests",
            ].join("; "),
          },
          // Prevent XSS in older browsers
          {
            key: "X-XSS-Protection",
            value: "0", // Disabled — CSP is more effective
          },
        ],
      },
    ];
  },
};
```

### Express Middleware

```typescript
import helmet from "helmet";

// helmet sets most security headers automatically
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        styleSrc: ["'self'", "'unsafe-inline'"],
        imgSrc: ["'self'", "data:", "blob:"],
        frameAncestors: ["'none'"],
      },
    },
    strictTransportSecurity: {
      maxAge: 31536000,
      includeSubDomains: true,
      preload: true,
    },
    referrerPolicy: { policy: "strict-origin-when-cross-origin" },
  }),
);
```

> [!tip]
> Use the [helmet](https://helmetjs.github.io/) library for Express apps. It sets secure defaults for all headers with minimal configuration.

---

## Verifying Your Headers

```bash
# Check headers with curl
curl -I https://example.com

# Or use securityheaders.com for a full report
```

```typescript
// Automated header check in tests
describe("Security Headers", () => {
  it("should set all security headers", async () => {
    const res = await fetch("https://example.com");

    expect(res.headers.get("strict-transport-security")).toContain("max-age");
    expect(res.headers.get("x-frame-options")).toBe("DENY");
    expect(res.headers.get("x-content-type-options")).toBe("nosniff");
    expect(res.headers.get("referrer-policy")).toBe(
      "strict-origin-when-cross-origin",
    );
    expect(res.headers.get("content-security-policy")).toBeTruthy();
    expect(res.headers.get("permissions-policy")).toBeTruthy();
  });
});
```

---

## Quick Reference

| Header                      | Protects Against    | Recommended Value                     |
| --------------------------- | ------------------- | ------------------------------------- |
| `Strict-Transport-Security` | Protocol downgrade  | `max-age=31536000; includeSubDomains` |
| `X-Frame-Options`           | Clickjacking        | `DENY`                                |
| `X-Content-Type-Options`    | MIME sniffing       | `nosniff`                             |
| `Referrer-Policy`           | Information leakage | `strict-origin-when-cross-origin`     |
| `Permissions-Policy`        | Feature abuse       | Disable unused features               |
| `Content-Security-Policy`   | XSS, injection      | See [[CSP]] note                      |

---

## Key Takeaways

- Set **all six headers** on every response for defense-in-depth
- Start HSTS with a short `max-age` before increasing to a year
- `X-Frame-Options: DENY` + `frame-ancestors 'none'` blocks clickjacking
- `nosniff` prevents browsers from guessing content types
- Use `Permissions-Policy` to disable browser features you don't need
- Test headers with `curl -I` or securityheaders.com
- In Express, use `helmet` for sensible defaults
