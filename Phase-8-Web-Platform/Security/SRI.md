# Subresource Integrity (SRI)

## Overview

Subresource Integrity (SRI) is a security feature that allows browsers to verify that files fetched from CDNs or third-party servers **haven't been tampered with**. It uses cryptographic hashes to validate resource content.

> [!note]
> SRI protects against compromised CDNs, man-in-the-middle attacks, and supply chain attacks on external resources.

---

## How SRI Works

```
1. You compute a hash of the expected file content
2. You add the hash as an `integrity` attribute on the <script> or <link> tag
3. Browser downloads the file
4. Browser computes its own hash of the downloaded content
5. If hashes match → resource loads normally
   If hashes don't match → browser BLOCKS the resource
```

---

## The `integrity` Attribute

```html
<!-- Script with SRI -->
<script
  src="https://cdn.example.com/react.production.min.js"
  integrity="sha384-oqVuPkPvCzjM0bNGPHFTnFjm0gQ8Rd72mBnyzbwQr5MCfl8hXDnR7bKi/ygN3+"
  crossorigin="anonymous"
></script>

<!-- Stylesheet with SRI -->
<link
  rel="stylesheet"
  href="https://cdn.example.com/styles.css"
  integrity="sha384-abc123def456..."
  crossorigin="anonymous"
/>
```

### Hash Format

```
integrity="sha{bits}-{base64-encoded-hash}"

Supported algorithms (in order of strength):
  sha256 — minimum recommended
  sha384 — recommended
  sha512 — strongest
```

### Multiple Hashes (Fallback)

```html
<!-- Browser uses the strongest matching hash -->
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha256-abc123... sha384-def456... sha512-ghi789..."
  crossorigin="anonymous"
></script>
```

---

## Generating SRI Hashes

### Using `openssl`

```bash
# Generate SHA-384 hash for a file
cat react.production.min.js | openssl dgst -sha384 -binary | openssl base64 -A
# Output: oqVuPkPvCzjM0bNGPHFTnFjm0gQ8Rd72mBnyzbwQr5MCfl8hXDnR7bKi/ygN3+

# Full integrity value
echo "sha384-$(cat react.production.min.js | openssl dgst -sha384 -binary | openssl base64 -A)"
```

### Using `shasum`

```bash
# SHA-384
shasum -b -a 384 react.production.min.js | awk '{ print $1 }' | xxd -r -p | base64
```

### Using Node.js

```typescript
import crypto from "crypto";
import fs from "fs";

function generateSRI(filePath: string, algorithm = "sha384"): string {
  const fileContent = fs.readFileSync(filePath);
  const hash = crypto
    .createHash(algorithm)
    .update(fileContent)
    .digest("base64");
  return `${algorithm}-${hash}`;
}

// Generate for a local file
console.log(generateSRI("./node_modules/react/umd/react.production.min.js"));
// Output: sha384-oqVuPkPvCzjM0b...

// Generate for a remote file
async function generateRemoteSRI(
  url: string,
  algorithm = "sha384",
): Promise<string> {
  const response = await fetch(url);
  const buffer = Buffer.from(await response.arrayBuffer());
  const hash = crypto.createHash(algorithm).update(buffer).digest("base64");
  return `${algorithm}-${hash}`;
}

const integrity = await generateRemoteSRI("https://cdn.example.com/lib.js");
console.log(integrity);
```

### Using `srihash.org`

Visit [https://www.srihash.org](https://www.srihash.org) — paste the URL and get the integrity hash.

---

## The `crossorigin` Requirement

> [!warning]
> SRI **requires** the `crossorigin` attribute on cross-origin resources. Without it, the browser cannot verify the hash because it doesn't have access to the response body.

```html
<!-- ✅ Correct: crossorigin attribute present -->
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha384-..."
  crossorigin="anonymous"
></script>

<!-- ❌ Will fail: missing crossorigin -->
<script src="https://cdn.example.com/lib.js" integrity="sha384-..."></script>
```

### crossorigin Values

| Value             | Sends credentials? | Use case                        |
| ----------------- | ------------------ | ------------------------------- |
| `anonymous`       | No                 | Most CDN resources              |
| `use-credentials` | Yes                | Resources behind authentication |

---

## When to Use SRI

### Use SRI For:

- CDN-hosted libraries (React, jQuery, Bootstrap, etc.)
- Third-party scripts (analytics, chat widgets)
- External stylesheets
- Any resource loaded from a different origin

### Don't Need SRI For:

- First-party resources from your own server
- Resources loaded from the same origin
- Dynamically changing content

```html
<!-- Common libraries with SRI -->
<script
  src="https://unpkg.com/react@18/umd/react.production.min.js"
  integrity="sha384-..."
  crossorigin="anonymous"
></script>

<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/normalize/8.0.1/normalize.min.css"
  integrity="sha384-..."
  crossorigin="anonymous"
/>
```

---

## Automating SRI in Build Tools

### Webpack Plugin

```javascript
// webpack.config.js
const SriPlugin = require("webpack-subresource-integrity");

module.exports = {
  output: {
    crossOriginLoading: "anonymous",
  },
  plugins: [
    new SriPlugin({
      hashFuncNames: ["sha384"],
      enabled: process.env.NODE_ENV === "production",
    }),
  ],
};
```

### Next.js with SRI

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
module.exports = {
  experimental: {
    sri: {
      algorithm: "sha384",
    },
  },
};
```

### Custom Script Component with SRI

```tsx
interface SecureScriptProps {
  src: string;
  integrity: string;
}

function SecureScript({ src, integrity }: SecureScriptProps) {
  return (
    <script
      src={src}
      integrity={integrity}
      crossOrigin="anonymous"
      referrerPolicy="no-referrer"
    />
  );
}

// Usage
<SecureScript
  src="https://cdn.example.com/analytics.js"
  integrity="sha384-oqVuPkPvCzjM0bNGPH..."
/>;
```

---

## SRI with CSP

You can enforce SRI via Content Security Policy:

```
Content-Security-Policy: require-sri-for script style
```

> [!note]
> The `require-sri-for` directive was removed from the CSP spec and is no longer supported in modern browsers. Use SRI attributes directly.

---

## Handling SRI Failures

```typescript
// Detect SRI failures and load fallback
function loadWithFallback(src: string, integrity: string, fallbackSrc: string) {
  const script = document.createElement("script");
  script.src = src;
  script.integrity = integrity;
  script.crossOrigin = "anonymous";

  script.onerror = () => {
    console.warn(`SRI check failed for ${src}, loading fallback`);
    const fallback = document.createElement("script");
    fallback.src = fallbackSrc; // Load from own server
    document.head.appendChild(fallback);
  };

  document.head.appendChild(script);
}

// Usage
loadWithFallback(
  "https://cdn.example.com/react.min.js",
  "sha384-abc123...",
  "/fallback/react.min.js", // Self-hosted fallback
);
```

---

## Key Takeaways

- SRI verifies external resources haven't been tampered with using **cryptographic hashes**
- Always include `crossorigin="anonymous"` with SRI for cross-origin resources
- Use **sha384** as the minimum hash algorithm
- Generate hashes with `openssl`, Node.js scripts, or online tools
- Implement **fallback loading** for critical resources
- SRI protects against compromised CDNs and supply chain attacks
- Modern bundlers (Webpack, Next.js) can automate SRI hash generation
