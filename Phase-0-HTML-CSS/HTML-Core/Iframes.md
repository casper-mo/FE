# Iframes: Security, Sandbox, and Communication

## What Are Iframes?

An `<iframe>` (inline frame) embeds another HTML document within the current page. It creates a completely separate browsing context with its own DOM, CSS, and JavaScript scope.

```html
<iframe 
  src="https://example.com/widget" 
  width="600" 
  height="400"
  title="Embedded widget"
></iframe>
```

> [!note] Always Include `title`
> The `title` attribute is required for accessibility — screen readers use it to describe the iframe's purpose.

---

## When to Use Iframes

| Use Case | Example |
|---|---|
| Embedding third-party content | YouTube videos, Google Maps, social media posts |
| Payment forms | Stripe, PayPal (isolated for PCI compliance) |
| Sandboxed user content | User-generated HTML, code editors, email previews |
| Ads | Ad networks (isolated from main page) |
| Micro-frontends | Embedding independent applications |
| OAuth flows | Login popups from third-party providers |

> [!warning] When NOT to Use Iframes
> - Loading your own pages (use AJAX, client-side routing instead)
> - Displaying static content (just include it directly)
> - When SEO matters (search engines don't index iframe content as part of the parent page)

---

## Security Risks

### 1. Clickjacking

An attacker iframes your site and overlays transparent elements to trick users into clicking hidden buttons on your page.

```html
<!-- Attacker's page -->
<style>
  iframe {
    position: absolute;
    opacity: 0; /* Invisible! */
    width: 500px;
    height: 500px;
    z-index: 10;
  }
</style>
<!-- User thinks they click the attacker's button, but actually clicks your page -->
<button>Win a Prize!</button>
<iframe src="https://your-bank.com/transfer?amount=10000"></iframe>
```

### 2. Cross-Site Scripting (XSS)

If an iframe loads untrusted content, malicious scripts could attempt to access the parent page.

### 3. Data Theft / Phishing

An embedded iframe could impersonate login forms to steal credentials.

### 4. Navigation Hijacking

An iframe could redirect the top-level page: `top.location = "https://evil.com"`.

---

## Defense: `sandbox` Attribute

The `sandbox` attribute restricts what the iframe can do.

```html
<!-- Maximum restrictions: almost everything is disabled -->
<iframe src="untrusted.html" sandbox></iframe>

<!-- Selectively allow specific capabilities -->
<iframe src="widget.html" sandbox="allow-scripts allow-forms"></iframe>
```

### Sandbox Flags

| Flag | What It Allows |
|---|---|
| (empty `sandbox`) | Almost nothing — most restrictive |
| `allow-scripts` | JavaScript execution |
| `allow-same-origin` | Treats content as same-origin (needed for cookies, storage) |
| `allow-forms` | Form submission |
| `allow-popups` | `window.open()`, `target="_blank"` links |
| `allow-popups-to-escape-sandbox` | Popups open without sandbox restrictions |
| `allow-top-navigation` | Can change `top.location` (redirect parent) |
| `allow-top-navigation-by-user-activation` | Can redirect parent only on user click |
| `allow-modals` | `alert()`, `confirm()`, `prompt()` |
| `allow-downloads` | File downloads |
| `allow-presentation` | Presentation API |
| `allow-orientation-lock` | Lock screen orientation |
| `allow-pointer-lock` | Pointer Lock API |

> [!warning] Dangerous Combination
> **Never** use `allow-scripts` and `allow-same-origin` together on untrusted content. The iframe can remove its own sandbox attribute and escape all restrictions:
> ```javascript
> // Inside the sandboxed iframe:
> const frame = window.frameElement;
> frame.removeAttribute('sandbox'); // Escapes sandbox!
> ```

### Common Sandbox Configurations

```html
<!-- Embedded video player: needs scripts, no form access -->
<iframe src="player.html" sandbox="allow-scripts allow-same-origin"></iframe>

<!-- User-generated HTML preview: no scripts, no forms -->
<iframe src="preview.html" sandbox></iframe>

<!-- Payment form: needs scripts, forms, and same-origin for cookies -->
<iframe src="https://pay.stripe.com" 
        sandbox="allow-scripts allow-forms allow-same-origin allow-popups">
</iframe>

<!-- Third-party ad: very restrictive -->
<iframe src="ad.html" 
        sandbox="allow-scripts allow-popups allow-popups-to-escape-sandbox">
</iframe>
```

---

## Defense: `X-Frame-Options` Header

HTTP response header that controls whether a page can be embedded in an iframe.

| Value | Effect |
|---|---|
| `DENY` | Cannot be embedded in any iframe |
| `SAMEORIGIN` | Can only be embedded by same-origin pages |
| `ALLOW-FROM uri` | Can be embedded by the specified origin (deprecated) |

```
X-Frame-Options: DENY
X-Frame-Options: SAMEORIGIN
```

### CSP `frame-ancestors` (Modern Replacement)

```
Content-Security-Policy: frame-ancestors 'none';              /* Same as DENY */
Content-Security-Policy: frame-ancestors 'self';               /* Same as SAMEORIGIN */
Content-Security-Policy: frame-ancestors https://trusted.com;  /* Specific origin */
Content-Security-Policy: frame-ancestors 'self' https://partner.com;
```

> [!tip] Prefer `frame-ancestors`
> `frame-ancestors` is the modern replacement for `X-Frame-Options`. It's more flexible (supports multiple origins) and is part of CSP. Use both for backward compatibility.

---

## Cross-Origin Communication: `postMessage()`

The only safe way to communicate between an iframe and its parent when they're on different origins.

### Parent → Iframe

```javascript
// parent.html
const iframe = document.querySelector('iframe');

// Wait for iframe to load
iframe.addEventListener('load', () => {
  iframe.contentWindow.postMessage(
    { type: 'INIT', data: { theme: 'dark', userId: 42 } },
    'https://widget.example.com' // Target origin (NEVER use '*' in production)
  );
});
```

### Iframe → Parent

```javascript
// widget.html (inside iframe)
window.parent.postMessage(
  { type: 'RESULT', data: { status: 'success' } },
  'https://parent.example.com' // Target origin
);
```

### Receiving Messages (Both Sides)

```javascript
window.addEventListener('message', (event) => {
  // CRITICAL: Always verify the origin!
  if (event.origin !== 'https://trusted-origin.com') {
    console.warn('Rejected message from:', event.origin);
    return;
  }

  // Validate the data structure
  const { type, data } = event.data;

  switch (type) {
    case 'INIT':
      console.log('Received init:', data);
      break;
    case 'RESULT':
      console.log('Received result:', data);
      break;
    default:
      console.warn('Unknown message type:', type);
  }
});
```

> [!warning] Security Best Practices for postMessage
> 1. **Always verify `event.origin`** — never trust messages without origin checking
> 2. **Never use `'*'` as target origin** in production — specify the exact origin
> 3. **Validate message structure** — don't blindly trust `event.data`
> 4. **Never use `eval()` on received data** — treat all messages as untrusted input
> 5. **Use structured message format** — always include a `type` field for routing

### Complete Example: Parent ↔ Widget Communication

```html
<!-- parent.html -->
<iframe id="widget" src="https://widget.example.com/embed" 
        sandbox="allow-scripts allow-same-origin"></iframe>

<script>
const widget = document.getElementById('widget');

// Send data to widget
function sendToWidget(type, data) {
  widget.contentWindow.postMessage(
    { type, data, timestamp: Date.now() },
    'https://widget.example.com'
  );
}

// Receive data from widget
window.addEventListener('message', (e) => {
  if (e.origin !== 'https://widget.example.com') return;
  
  if (e.data.type === 'WIDGET_READY') {
    sendToWidget('CONFIG', { theme: 'dark', lang: 'en' });
  }
  
  if (e.data.type === 'WIDGET_EVENT') {
    console.log('Widget event:', e.data.data);
  }
});
</script>
```

```javascript
// widget.html (inside iframe)
// Notify parent that widget is ready
window.parent.postMessage(
  { type: 'WIDGET_READY' },
  'https://parent.example.com'
);

// Listen for configuration
window.addEventListener('message', (e) => {
  if (e.origin !== 'https://parent.example.com') return;
  
  if (e.data.type === 'CONFIG') {
    applyConfig(e.data.data);
  }
});

// Send events back to parent
function notifyParent(eventType, eventData) {
  window.parent.postMessage(
    { type: 'WIDGET_EVENT', data: { event: eventType, ...eventData } },
    'https://parent.example.com'
  );
}
```

---

## `allow` Attribute — Permissions Policy

Controls which browser features the iframe can access:

```html
<iframe 
  src="https://video-call.example.com"
  allow="camera; microphone; fullscreen; display-capture"
></iframe>

<iframe 
  src="https://payment.example.com"
  allow="payment; publickey-credentials-get"
></iframe>

<iframe
  src="https://maps.example.com"
  allow="geolocation"
></iframe>
```

| Permission | Feature |
|---|---|
| `camera` | Camera access |
| `microphone` | Microphone access |
| `geolocation` | Location access |
| `fullscreen` | Fullscreen API |
| `payment` | Payment Request API |
| `autoplay` | Media autoplay |
| `encrypted-media` | Encrypted Media API (DRM) |
| `picture-in-picture` | Picture-in-picture |
| `display-capture` | Screen sharing |
| `accelerometer` | Accelerometer sensor |
| `gyroscope` | Gyroscope sensor |

---

## Lazy Loading Iframes

```html
<!-- Defer loading until the iframe is near the viewport -->
<iframe 
  src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
  loading="lazy"
  width="560" 
  height="315"
  title="YouTube video"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen
></iframe>
```

> [!tip] YouTube/Map Embeds
> Always use `loading="lazy"` on embedded YouTube videos, Google Maps, and other third-party content below the fold. These iframes load significant resources that can slow down the initial page load.

---

## Additional Iframe Attributes

| Attribute | Purpose |
|---|---|
| `src` | URL of the embedded document |
| `srcdoc` | Inline HTML content (takes precedence over `src`) |
| `name` | Name for targeting with links/forms `target` |
| `width` / `height` | Dimensions |
| `loading` | `"eager"` or `"lazy"` |
| `sandbox` | Security restrictions |
| `allow` | Permissions policy |
| `referrerpolicy` | Controls Referer header sent to iframe |

### `srcdoc` — Inline HTML

```html
<!-- Embed HTML directly without a separate file -->
<iframe 
  srcdoc="<h1>Hello from srcdoc!</h1><p>This is inline HTML.</p>"
  sandbox
  title="Inline HTML preview"
></iframe>
```

> [!note] `srcdoc` vs `src`
> `srcdoc` takes an HTML string directly. It takes precedence over `src`. Useful for rendering user-generated HTML safely in a sandboxed iframe without needing a server endpoint.

---

## Common Interview Questions & Answers

### Q: What are the security risks of iframes?

**A:** Main risks include:
1. **Clickjacking**: Attacker overlays your page in a transparent iframe to trick users into unintended clicks. Mitigate with `X-Frame-Options: DENY` or `CSP: frame-ancestors 'none'`
2. **XSS escalation**: Malicious iframe content could attempt to access the parent. Mitigate with `sandbox` and same-origin policy
3. **Navigation hijacking**: Iframe redirects the parent via `top.location`. Mitigate with `sandbox` (without `allow-top-navigation`)
4. **Data leakage**: Iframe could access cookies/storage if `allow-same-origin` is granted

### Q: How does the `sandbox` attribute work?

**A:** An empty `sandbox` attribute enables maximum restrictions: blocks scripts, form submission, popups, top navigation, plugins, and treats content as a unique origin (no storage/cookie access). You selectively re-enable capabilities with flags like `allow-scripts`, `allow-forms`, etc. Never combine `allow-scripts` with `allow-same-origin` on untrusted content.

### Q: How do you communicate between a parent page and an iframe?

**A:** Use `window.postMessage()` for cross-origin communication. The sender calls `iframe.contentWindow.postMessage(data, targetOrigin)` and the receiver listens with `window.addEventListener('message', handler)`. **Always verify `event.origin`** before processing messages. Never use `'*'` as the target origin in production.

### Q: What's the difference between `X-Frame-Options` and CSP `frame-ancestors`?

**A:** Both control whether a page can be embedded in an iframe. `X-Frame-Options` is older with limited options (`DENY`, `SAMEORIGIN`). `frame-ancestors` is the modern CSP directive with more flexibility — supports multiple origins and wildcard patterns. Use both together for backward compatibility, but prefer `frame-ancestors` for new implementations.

### Q: How do you prevent clickjacking?

**A:** Three complementary approaches:
1. **Server-side**: Set `X-Frame-Options: DENY` (or `SAMEORIGIN`) header
2. **CSP**: Set `Content-Security-Policy: frame-ancestors 'none'`
3. **JS fallback (frame busting)**: `if (self !== top) top.location = self.location;` (but can be defeated by `sandbox` — headers are more reliable)

### Q: What does `srcdoc` do?

**A:** `srcdoc` specifies the HTML content of the iframe directly as a string attribute, without needing a separate URL. It takes precedence over `src`. Useful for sandboxed previews of user-generated HTML without a server endpoint.

---

## Summary

| Concept | Key Point |
|---|---|
| `sandbox` | Restrict iframe privileges — empty = maximum restriction |
| `X-Frame-Options` | Prevent your page from being embedded |
| `frame-ancestors` | Modern CSP replacement for X-Frame-Options |
| `postMessage` | Safe cross-origin communication |
| `allow` | Permissions Policy — controls feature access |
| `loading="lazy"` | Defer off-screen iframe loading |
| `srcdoc` | Inline HTML without external URL |
| Always verify `origin` | Never trust postMessage without origin check |

> [!tip] Interview Takeaway
> Know the security risks (clickjacking, XSS), the defense mechanisms (`sandbox`, `X-Frame-Options`, `frame-ancestors`), and how `postMessage` enables safe cross-origin communication. Always verify `event.origin`.

---

## Related Notes

- [[Accessibility-HTML]]
- [[DOM]]
- [[Meta-Tags]]
- [[Shadow-DOM-Web-Components]]
