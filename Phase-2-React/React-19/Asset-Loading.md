# Asset Loading — `preload`, `prefetchDNS`, `preconnect`, `preinit`

## Overview

React 19 introduces new APIs for **resource loading hints** that let you tell the browser to start loading assets (fonts, stylesheets, scripts) as early as possible. These APIs integrate with React's rendering lifecycle and SSR streaming.

```tsx
import {
  preload,
  prefetchDNS,
  preconnect,
  preinit,
  preloadModule,
  preinitModule,
} from "react-dom";
```

---

## Available APIs

| API | Purpose | HTML equivalent |
|---|---|---|
| `prefetchDNS(href)` | DNS lookup for a domain | `<link rel="dns-prefetch" href="..." />` |
| `preconnect(href, options?)` | Open connection to a domain | `<link rel="preconnect" href="..." />` |
| `preload(href, options)` | Start downloading a resource | `<link rel="preload" href="..." as="..." />` |
| `preinit(href, options)` | Fetch and execute a script/stylesheet | `<link rel="stylesheet" href="..." />` or `<script src="..." />` |
| `preloadModule(href, options?)` | Preload an ES module | `<link rel="modulepreload" href="..." />` |
| `preinitModule(href, options?)` | Fetch and execute an ES module | `<script type="module" src="..." />` |

---

## `prefetchDNS` — DNS Resolution

Resolves the DNS for a domain before you need it:

```tsx
import { prefetchDNS } from "react-dom";

function App() {
  // Resolve DNS early for external services
  prefetchDNS("https://api.example.com");
  prefetchDNS("https://cdn.example.com");
  prefetchDNS("https://fonts.googleapis.com");

  return <div>...</div>;
}
```

**Output in HTML:**
```html
<link rel="dns-prefetch" href="https://api.example.com" />
```

> [!note]
> `prefetchDNS` is the cheapest hint — it only performs DNS resolution (no TCP connection). Use it for domains you'll need soon but haven't connected to yet.

---

## `preconnect` — Full Connection Setup

Opens a TCP connection (and TLS negotiation) to a domain:

```tsx
import { preconnect } from "react-dom";

function App() {
  // Full connection setup (DNS + TCP + TLS)
  preconnect("https://api.example.com");

  // With crossOrigin option for CORS requests
  preconnect("https://cdn.example.com", { crossOrigin: "anonymous" });

  return <div>...</div>;
}
```

**Output in HTML:**
```html
<link rel="preconnect" href="https://api.example.com" />
<link rel="preconnect" href="https://cdn.example.com" crossorigin="anonymous" />
```

> [!tip]
> Use `preconnect` for domains you'll definitely make requests to. It's more aggressive than `prefetchDNS` (DNS + TCP + TLS), but saves time when the first real request happens.

---

## `preload` — Download a Resource

Start downloading a specific resource without executing it:

```tsx
import { preload } from "react-dom";

function App() {
  // Preload a font
  preload("/fonts/inter.woff2", {
    as: "font",
    type: "font/woff2",
    crossOrigin: "anonymous",
  });

  // Preload an image
  preload("/images/hero.webp", { as: "image" });

  // Preload a stylesheet
  preload("/styles/critical.css", { as: "style" });

  // Preload a script
  preload("/scripts/analytics.js", { as: "script" });

  return <div>...</div>;
}
```

**Output in HTML:**
```html
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin="anonymous" />
<link rel="preload" href="/images/hero.webp" as="image" />
```

### `as` Options

| Value | Resource Type |
|---|---|
| `"font"` | Web fonts (woff2, woff, ttf) |
| `"image"` | Images (png, jpg, webp, avif) |
| `"style"` | CSS stylesheets |
| `"script"` | JavaScript files |
| `"fetch"` | Fetch/XHR requests |
| `"audio"` | Audio files |
| `"video"` | Video files |

---

## `preinit` — Download and Execute

Downloads **and** inserts a stylesheet or script:

```tsx
import { preinit } from "react-dom";

function App() {
  // Download and apply a stylesheet immediately
  preinit("/styles/theme.css", { as: "style" });

  // Download and execute a script immediately
  preinit("/scripts/polyfill.js", { as: "script" });

  // With precedence for stylesheets
  preinit("/styles/utils.css", { as: "style", precedence: "low" });

  return <div>...</div>;
}
```

> [!warning]
> `preinit` is more aggressive than `preload`. For stylesheets, it inserts a `<link rel="stylesheet">`. For scripts, it inserts a `<script>` tag. Use it only when you're sure the resource should be loaded and executed immediately.

---

## `preloadModule` and `preinitModule` — ES Modules

For modern ES module scripts:

```tsx
import { preloadModule, preinitModule } from "react-dom";

function App() {
  // Preload an ES module (download only)
  preloadModule("/modules/chart-engine.mjs");

  // Preinit an ES module (download and execute)
  preinitModule("/modules/analytics.mjs", {
    as: "script",
  });

  return <div>...</div>;
}
```

**Output in HTML:**
```html
<link rel="modulepreload" href="/modules/chart-engine.mjs" />
<script type="module" src="/modules/analytics.mjs"></script>
```

---

## Practical Example: Font Loading

```tsx
import { preload, preconnect } from "react-dom";

function Layout({ children }: { children: React.ReactNode }) {
  // Connect to Google Fonts
  preconnect("https://fonts.googleapis.com");
  preconnect("https://fonts.gstatic.com", { crossOrigin: "anonymous" });

  // Preload the specific font files
  preload(
    "https://fonts.gstatic.com/s/inter/v13/UcCO3FwrK3iLTeHuS_fvQtMwCp50KnMw2boKoduKmMEVuLyfAZ9hiA.woff2",
    { as: "font", type: "font/woff2", crossOrigin: "anonymous" }
  );

  return (
    <html lang="en">
      <body style={{ fontFamily: "Inter, sans-serif" }}>{children}</body>
    </html>
  );
}
```

---

## Practical Example: Third-Party Script Loading

```tsx
import { prefetchDNS, preconnect, preload, preinit } from "react-dom";

function AnalyticsSetup() {
  // Step 1: DNS resolve for analytics domain
  prefetchDNS("https://www.google-analytics.com");

  // Step 2: Full connection setup
  preconnect("https://www.googletagmanager.com");

  // Step 3: Preload the tag manager script
  preload("https://www.googletagmanager.com/gtag/js?id=GA_ID", {
    as: "script",
  });

  return null; // No visual output
}

function App() {
  return (
    <>
      <AnalyticsSetup />
      <main>...</main>
    </>
  );
}
```

---

## Automatic Deduplication

React 19 **deduplicates** resource hints. Calling the same API with the same href multiple times only produces one `<link>` tag:

```tsx
function ComponentA() {
  preload("/styles/shared.css", { as: "style" });
  return <div>A</div>;
}

function ComponentB() {
  preload("/styles/shared.css", { as: "style" }); // Deduplicated!
  return <div>B</div>;
}

// Only one <link rel="preload" href="/styles/shared.css"> in <head>
```

> [!tip]
> Don't worry about multiple components requesting the same resource — React handles deduplication automatically. Call resource hints wherever you need them without coordination.

---

## Suspense Integration for Stylesheets

When you render a `<link rel="stylesheet" precedence="...">` inside a component, React can **suspend** rendering until the stylesheet loads. This prevents unstyled content flashes:

```tsx
function StyledWidget() {
  return (
    <>
      {/* This stylesheet must load before the component appears */}
      <link rel="stylesheet" href="/styles/widget.css" precedence="default" />
      <div className="widget">
        <p>This content won't appear until widget.css loads</p>
      </div>
    </>
  );
}

function Page() {
  return (
    <Suspense fallback={<p>Loading widget...</p>}>
      <StyledWidget />
    </Suspense>
  );
}
```

> [!note]
> The `precedence` prop on `<link rel="stylesheet">` is what triggers Suspense integration. Without it, the stylesheet loads normally without suspending.

---

## Calling During Render vs Event Handlers

You can call resource hint APIs both during render and in event handlers:

```tsx
function SearchPage() {
  // During render — emitted in HTML during SSR
  preconnect("https://search-api.example.com");

  function handleFocus() {
    // In event handler — inserted at runtime
    preload("/scripts/search-suggestions.js", { as: "script" });
  }

  return (
    <input
      type="search"
      onFocus={handleFocus}
      placeholder="Search..."
    />
  );
}
```

---

## Summary: When to Use Which API

| Scenario | API |
|---|---|
| Domain you'll connect to later | `prefetchDNS()` |
| Domain you'll request from soon | `preconnect()` |
| Specific file to download early | `preload()` |
| Stylesheet to apply immediately | `preinit()` with `as: "style"` |
| Script to execute immediately | `preinit()` with `as: "script"` |
| ES module to download early | `preloadModule()` |
| ES module to execute immediately | `preinitModule()` |

---

## Key Takeaways

- React 19 provides `prefetchDNS`, `preconnect`, `preload`, `preinit`, `preloadModule`, `preinitModule`
- These APIs emit resource hints in the HTML `<head>` during SSR for optimal performance
- React **deduplicates** identical hints automatically
- `<link rel="stylesheet" precedence="...">` integrates with Suspense to prevent FOUC
- Call resource hints during render for SSR, or in event handlers for runtime
- Use from cheapest to most aggressive: `prefetchDNS` → `preconnect` → `preload` → `preinit`
- These replace manual `<link>` tags in `<head>` with a composable, component-level API
