# Script Loading: async vs defer

## Overview

How you load JavaScript affects **page performance** and **user experience**. Understanding the differences between regular scripts, `async`, `defer`, and module scripts is critical.

---

## Regular `<script>`

```html
<script src="app.js"></script>
```

**Behavior:** Blocks HTML parsing. The browser stops parsing, downloads the script, executes it, then resumes parsing.

```
HTML Parsing:  ████████░░░░░░░░░░████████
                        ↓ stop    ↓ resume
Download:               ██████
Execute:                      ████
```

> [!warning] Parser Blocking
> Regular scripts block rendering. If placed in `<head>`, the user sees a blank page until the script downloads and executes. This is why scripts were traditionally placed before `</body>`.

---

## `async`

```html
<script src="analytics.js" async></script>
```

**Behavior:** Downloads in parallel with HTML parsing. Executes **immediately** when download completes (pauses parsing during execution). **No guaranteed order** between multiple async scripts.

```
HTML Parsing:  ████████████░░░░████████████
Download:          ██████████
Execute:                      ████
                              ↑ executes as soon as ready
```

### When to Use `async`

- Independent scripts with **no dependencies** on other scripts or DOM
- Analytics (Google Analytics, Mixpanel)
- Ad scripts
- Third-party widgets

> [!warning] No Execution Order
> If you have `async` script A and `async` script B, whichever finishes downloading first executes first — regardless of order in HTML. Don't use `async` for scripts that depend on each other.

---

## `defer`

```html
<script src="app.js" defer></script>
```

**Behavior:** Downloads in parallel with HTML parsing. Executes **after** DOM parsing is complete, **before** `DOMContentLoaded`. Multiple deferred scripts execute **in order**.

```
HTML Parsing:  ████████████████████████████
Download:          ██████████
Execute:                                    ████
                                            ↑ after parsing, before DOMContentLoaded
```

### When to Use `defer`

- Scripts that need the **full DOM** to be ready
- Scripts that must execute **in order**
- Most application JavaScript
- Any script in `<head>` that needs DOM access

---

## Comparison Table

| Feature                       | Regular       | `async`          | `defer`       | `type="module"` |
| ----------------------------- | ------------- | ---------------- | ------------- | --------------- |
| Downloads in parallel         | ❌            | ✅               | ✅            | ✅              |
| Blocks HTML parsing           | ✅            | During execution | ❌            | ❌              |
| Execution order guaranteed    | ✅ (in order) | ❌ (race)        | ✅ (in order) | ✅ (in order)   |
| Waits for DOM parsing         | ❌            | ❌               | ✅            | ✅              |
| Fires before DOMContentLoaded | Maybe         | Maybe            | ✅ Always     | ✅ Always       |
| Strict mode                   | ❌            | ❌               | ❌            | ✅ Automatic    |
| Top-level `await`             | ❌            | ❌               | ❌            | ✅              |
| CORS required                 | ❌            | ❌               | ❌            | ✅              |

---

## `type="module"`

```html
<script type="module" src="app.mjs"></script>
```

**Behavior:**

- **Deferred by default** (like `defer`)
- Runs in **strict mode** automatically
- Has its own scope (no global pollution)
- Supports `import` / `export`
- Requires **CORS** (even for same-origin)
- Only executed **once** even if included multiple times
- Supports top-level `await`

```html
<!-- Module with async (overrides default defer behavior) -->
<script type="module" src="analytics.mjs" async></script>

<!-- Inline module -->
<script type="module">
  import { greet } from "./utils.mjs";
  greet("World");
</script>

<!-- nomodule fallback for older browsers -->
<script nomodule src="legacy-bundle.js"></script>
```

> [!tip] Module + nomodule Pattern
> Use `type="module"` for modern browsers and `nomodule` as a fallback for older browsers. Modern browsers ignore `nomodule`; old browsers ignore `type="module"`.

---

## Script Placement: `<head>` vs `</body>`

### Traditional Approach (before `defer`)

```html
<!-- Scripts at end of body — doesn't block rendering -->
<body>
  <div id="app">...</div>
  <script src="vendor.js"></script>
  <script src="app.js"></script>
</body>
```

### Modern Approach

```html
<head>
  <!-- defer: downloads in parallel, executes after DOM ready, in order -->
  <script src="vendor.js" defer></script>
  <script src="app.js" defer></script>

  <!-- async: independent scripts -->
  <script src="analytics.js" async></script>
</head>
```

> [!tip] Modern Best Practice
> Place scripts in `<head>` with `defer`. This starts downloading **immediately** while the browser continues parsing HTML. By the time the DOM is ready, scripts are already downloaded and execute instantly.

---

## `DOMContentLoaded` vs `load`

```javascript
// Fires when HTML is fully parsed and DOM tree is built
// (doesn't wait for images, stylesheets, iframes)
document.addEventListener("DOMContentLoaded", () => {
  console.log("DOM ready");
});

// Fires when EVERYTHING is loaded (images, styles, iframes)
window.addEventListener("load", () => {
  console.log("Everything loaded");
});

// Fires when user is about to leave
window.addEventListener("beforeunload", (e) => {
  e.preventDefault();
  // Most browsers require returnValue to be set
  e.returnValue = "";
});
```

### Event Timeline

```
HTML Parsing → DOM Tree Built → DOMContentLoaded
                                     ↓
                            CSS parsed, deferred scripts executed
                                     ↓
                            Images/fonts/iframes loaded → load event
```

| Event              | Waits For                                                  |
| ------------------ | ---------------------------------------------------------- |
| `DOMContentLoaded` | HTML parsed, deferred scripts executed                     |
| `load`             | Everything: images, CSS, iframes, scripts                  |
| `beforeunload`     | User navigating away or closing tab                        |
| `unload`           | Page is being unloaded (deprecated in favor of `pagehide`) |

---

## Preloading Scripts

```html
<!-- Preload: download early, don't execute yet -->
<link rel="preload" href="critical.js" as="script" />

<!-- Prefetch: download at low priority for future navigation -->
<link rel="prefetch" href="next-page.js" as="script" />

<!-- Modulepreload: preload ES module and its dependencies -->
<link rel="modulepreload" href="app.mjs" />

<!-- DNS prefetch: resolve DNS early -->
<link rel="dns-prefetch" href="//cdn.example.com" />

<!-- Preconnect: DNS + TCP + TLS handshake early -->
<link rel="preconnect" href="https://cdn.example.com" />
```

| Hint            | When                             | Priority        |
| --------------- | -------------------------------- | --------------- |
| `preload`       | Current page, critical resources | High            |
| `prefetch`      | Future pages, likely navigation  | Low (idle time) |
| `modulepreload` | Current page, ES modules         | High            |
| `preconnect`    | Known third-party origins        | Medium          |
| `dns-prefetch`  | Fallback for preconnect          | Low             |

> [!warning] Preload Warnings
> If you `preload` a resource but don't use it within ~3 seconds, the browser logs a console warning. Only preload what you actually need immediately.

---

## Dynamic Script Loading

```javascript
// Basic dynamic loading
function loadScript(src) {
  return new Promise((resolve, reject) => {
    const script = document.createElement("script");
    script.src = src;
    script.onload = resolve;
    script.onerror = reject;
    document.head.appendChild(script);
  });
}

// Usage
await loadScript("https://cdn.example.com/library.js");

// Dynamic import (ES modules)
const module = await import("./heavy-module.mjs");
module.doSomething();

// Conditional loading
if (needsChart) {
  const { Chart } = await import("./chart.mjs");
  new Chart(canvas);
}
```

---

## Common Interview Questions

### Q: What's the difference between async and defer?

**A:** Both download in parallel with HTML parsing. `async` executes immediately when downloaded, potentially interrupting parsing, with **no guaranteed order**. `defer` waits until HTML parsing is complete, then executes in **document order**. Use `async` for independent scripts (analytics); use `defer` for application code that needs the DOM.

### Q: Where should you place `<script>` tags and why?

**A:** Modern best practice: in `<head>` with `defer`. This starts downloading immediately (parallel with parsing) and executes after DOM is ready, in order. The old practice of placing scripts before `</body>` achieves a similar result but delays download start until the parser reaches the end of the body.

### Q: What's the difference between DOMContentLoaded and load?

**A:** `DOMContentLoaded` fires when the HTML is fully parsed and the DOM tree is constructed — it doesn't wait for images, stylesheets from `<link>`, or iframes. The `load` event fires when all resources (images, CSS, iframes) have finished loading. Use `DOMContentLoaded` for DOM manipulation; use `load` for operations that depend on fully-loaded resources.

### Q: How do module scripts differ from regular scripts?

**A:** Module scripts (`type="module"`) are deferred by default, run in strict mode, have their own scope (no global leaking), support `import`/`export`, require CORS, execute only once even if included multiple times, and support top-level `await`. They cannot access global variables created by other scripts unless explicitly imported.

### Q: What is preload and when should you use it?

**A:** `<link rel="preload">` tells the browser to start downloading a resource with high priority before it's discovered in the HTML. Use it for critical resources like fonts, key scripts, or above-the-fold images that the parser would discover late. Don't overuse it — preloading everything defeats the purpose.

---

## Decision Flowchart

```
Does the script depend on DOM?
├── No → Does it depend on other scripts?
│         ├── No → async
│         └── Yes → defer
└── Yes → defer (or type="module")

Is order of execution important?
├── Yes → defer
└── No → async

Is it a modern ES module?
├── Yes → type="module" (deferred by default)
└── No → defer or async based on above
```

> [!tip] Interview Takeaway
> Default recommendation: use `defer` in `<head>` for app scripts, `async` for truly independent third-party scripts, and `type="module"` for modern codebases. Know the timeline differences and when each executes relative to DOM parsing and `DOMContentLoaded`.
