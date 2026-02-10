# XSS Prevention: CSP Headers and Sanitization

## Overview

Cross-Site Scripting (XSS) is when an attacker injects malicious scripts into web pages viewed by other users. It's one of the most common web vulnerabilities.

> [!warning]
> XSS can steal cookies, session tokens, credentials, and even perform actions as the victim user. It's ranked in the OWASP Top 10.

---

## Types of XSS

### 1. Stored (Persistent) XSS

The malicious script is **stored on the server** (e.g., in a database) and served to every user who views the affected page.

```
Attacker → submits comment with <script>steal(cookies)</script>
Server   → stores in database
Victim   → views page → script executes in their browser
```

### 2. Reflected XSS

The malicious script is part of the **URL or request** and reflected back in the response.

```
Attacker → sends link: https://site.com/search?q=<script>alert(1)</script>
Victim   → clicks link → server reflects script in page → executes
```

### 3. DOM-Based XSS

The vulnerability is entirely in **client-side JavaScript** — the server never sees the payload.

```typescript
// VULNERABLE: reads from URL and writes to DOM
const query = new URLSearchParams(location.search).get("q");
document.getElementById("results")!.innerHTML = `Results for: ${query}`;
// If q=<img src=x onerror=alert(1)> → XSS!
```

---

## React's Built-in Protection

React **automatically escapes** values embedded in JSX, preventing most XSS attacks.

```tsx
// SAFE: React escapes this automatically
function UserGreeting({ name }: { name: string }) {
  // Even if name = "<script>alert(1)</script>"
  // React renders it as text, not HTML
  return <h1>Hello, {name}</h1>;
  // Output: <h1>Hello, &lt;script&gt;alert(1)&lt;/script&gt;</h1>
}

// SAFE: Attributes are also escaped
function Link({ url }: { url: string }) {
  return <a href={url}>Click</a>;
  // React blocks javascript: URLs in href
}
```

> [!tip]
> React escapes all string values in JSX by default. This makes XSS via JSX interpolation very difficult.

---

## `dangerouslySetInnerHTML` Risks

The one place React **doesn't** protect you is `dangerouslySetInnerHTML`.

```tsx
// DANGEROUS: Renders raw HTML — XSS if content is untrusted
function BlogPost({ htmlContent }: { htmlContent: string }) {
  return <div dangerouslySetInnerHTML={{ __html: htmlContent }} />;
}

// ATTACK: If htmlContent = '<img src=x onerror="steal(document.cookie)">'
// The image fails to load, onerror fires, cookies stolen
```

### Safe Usage with DOMPurify

```bash
npm install dompurify
npm install -D @types/dompurify
```

```tsx
import DOMPurify from "dompurify";

function SafeHTML({ html }: { html: string }) {
  const sanitized = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: [
      "b",
      "i",
      "em",
      "strong",
      "a",
      "p",
      "br",
      "ul",
      "li",
      "h1",
      "h2",
      "h3",
    ],
    ALLOWED_ATTR: ["href", "target", "rel"],
    ALLOW_DATA_ATTR: false,
  });

  return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
}
```

```typescript
// DOMPurify configuration examples
import DOMPurify from "dompurify";

// Remove all HTML, return text only
const textOnly = DOMPurify.sanitize(dirty, { ALLOWED_TAGS: [] });

// Allow specific tags
const limited = DOMPurify.sanitize(dirty, {
  ALLOWED_TAGS: ["b", "i", "a"],
  ALLOWED_ATTR: ["href"],
});

// Force links to be safe
DOMPurify.addHook("afterSanitizeAttributes", (node) => {
  if (node.tagName === "A") {
    node.setAttribute("target", "_blank");
    node.setAttribute("rel", "noopener noreferrer");
  }
});

// Server-side sanitization with isomorphic-dompurify
import DOMPurify from "isomorphic-dompurify";
const clean = DOMPurify.sanitize(userInput);
```

---

## Content Security Policy (CSP) Headers

CSP is a browser security mechanism that restricts which resources can load.

```typescript
// next.config.js — CSP headers in Next.js
const cspHeader = `
  default-src 'self';
  script-src 'self' 'nonce-{NONCE}';
  style-src 'self' 'unsafe-inline';
  img-src 'self' blob: data: https://cdn.example.com;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api.example.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
`.replace(/\n/g, "");

module.exports = {
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [{ key: "Content-Security-Policy", value: cspHeader }],
      },
    ];
  },
};
```

> [!note]
> See the dedicated [[CSP]] note for full CSP configuration details.

---

## Vulnerable vs Secure Code Examples

### URL-Based XSS

```tsx
// ❌ VULNERABLE: User controls href
function UnsafeLink({ userUrl }: { userUrl: string }) {
  return <a href={userUrl}>Visit</a>;
  // If userUrl = "javascript:alert(document.cookie)" → XSS
}

// ✅ SECURE: Validate URL protocol
function SafeLink({ userUrl }: { userUrl: string }) {
  const isValidUrl = (url: string) => {
    try {
      const parsed = new URL(url);
      return ["http:", "https:", "mailto:"].includes(parsed.protocol);
    } catch {
      return false;
    }
  };

  if (!isValidUrl(userUrl)) return null;
  return (
    <a href={userUrl} rel="noopener noreferrer">
      Visit
    </a>
  );
}
```

### DOM Manipulation XSS

```typescript
// ❌ VULNERABLE: innerHTML with user input
const search = new URLSearchParams(location.search).get("q") ?? "";
document.querySelector("#results")!.innerHTML = `Results for: ${search}`;

// ✅ SECURE: Use textContent instead
document.querySelector("#results")!.textContent = `Results for: ${search}`;

// ✅ SECURE: Use DOM APIs
const el = document.createElement("span");
el.textContent = search;
document.querySelector("#results")!.appendChild(el);
```

### Cookie Theft Prevention

```typescript
// Set cookies as HttpOnly to prevent JS access
// (Set by server, not accessible via document.cookie)
// Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Strict

// Even if XSS occurs, HttpOnly cookies can't be read by:
document.cookie; // Won't include HttpOnly cookies
```

---

## Defense in Depth Checklist

| Layer            | Protection                                   |
| ---------------- | -------------------------------------------- |
| Framework        | React auto-escaping                          |
| Sanitization     | DOMPurify for any raw HTML                   |
| CSP Headers      | Restrict script sources                      |
| HttpOnly Cookies | Prevent cookie theft via XSS                 |
| Input Validation | Validate and sanitize server-side            |
| Output Encoding  | Encode data based on context (HTML, URL, JS) |
| URL Validation   | Check protocol for user-provided URLs        |

> [!tip]
> Never rely on a single defense. Layer multiple protections so that if one fails, others still protect you.

---

## Key Takeaways

- React auto-escapes JSX values — XSS via interpolation is rare
- `dangerouslySetInnerHTML` is the primary XSS vector in React — **always sanitize**
- Use **DOMPurify** for HTML sanitization with strict allowlists
- Deploy **CSP headers** to prevent inline scripts and restrict sources
- Set cookies as **HttpOnly** and **Secure** to prevent theft
- Validate URLs before using them in `href` attributes
- Use `textContent` instead of `innerHTML` when possible
