# Resource Hints: preload, prefetch, preconnect, dns-prefetch

## Overview

Resource hints tell the browser about resources it will need **soon**, allowing it to start fetching or connecting earlier. This can significantly improve loading performance.

| Hint           | Purpose                              | Priority | When to use                         |
| -------------- | ------------------------------------ | -------- | ----------------------------------- |
| `preload`      | Fetch critical current-page resource | High     | Resources needed within seconds     |
| `prefetch`     | Fetch resource for next navigation   | Low      | Resources for likely next page      |
| `preconnect`   | Establish early connection           | —        | Third-party origins                 |
| `dns-prefetch` | Resolve DNS early                    | —        | Third-party origins (wider support) |

---

## `<link rel="preload">` — Critical Resources

Preload tells the browser to fetch a resource **immediately** with high priority because it's needed for the current page.

```html
<!-- Preload hero image (LCP candidate) -->
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high" />

<!-- Preload critical font -->
<link
  rel="preload"
  as="font"
  href="/fonts/inter.woff2"
  type="font/woff2"
  crossorigin="anonymous"
/>

<!-- Preload critical CSS -->
<link rel="preload" as="style" href="/critical.css" />

<!-- Preload above-the-fold script -->
<link rel="preload" as="script" href="/app.js" />

<!-- Preload responsive image -->
<link
  rel="preload"
  as="image"
  href="/hero-desktop.webp"
  media="(min-width: 768px)"
/>
<link
  rel="preload"
  as="image"
  href="/hero-mobile.webp"
  media="(max-width: 767px)"
/>
```

> [!warning]
> Preloaded resources that are **not used within 3 seconds** trigger a console warning. Only preload resources you actually need immediately.

### `as` Attribute Values

| Value      | Resource Type            |
| ---------- | ------------------------ |
| `script`   | JavaScript files         |
| `style`    | CSS stylesheets          |
| `image`    | Images                   |
| `font`     | Web fonts                |
| `fetch`    | Fetch/XHR requests       |
| `document` | HTML documents (iframes) |
| `audio`    | Audio files              |
| `video`    | Video files              |

> [!note]
> The `as` attribute is required for `preload`. Without it, the browser won't apply the correct priority or Content Security Policy.

---

## `<link rel="prefetch">` — Future Navigation

Prefetch downloads resources at **low priority** that will likely be needed on the **next page** the user navigates to.

```html
<!-- Prefetch the next page's JS bundle -->
<link rel="prefetch" href="/about-page-bundle.js" as="script" />

<!-- Prefetch data for next page -->
<link rel="prefetch" href="/api/products" as="fetch" crossorigin="anonymous" />

<!-- Prefetch next page document -->
<link rel="prefetch" href="/about" as="document" />
```

```tsx
// Dynamic prefetch on hover (common pattern)
function NavLink({
  href,
  children,
}: {
  href: string;
  children: React.ReactNode;
}) {
  const prefetched = useRef(false);

  function handleMouseEnter() {
    if (prefetched.current) return;
    prefetched.current = true;

    const link = document.createElement("link");
    link.rel = "prefetch";
    link.href = href;
    document.head.appendChild(link);
  }

  return (
    <a href={href} onMouseEnter={handleMouseEnter}>
      {children}
    </a>
  );
}
```

> [!tip]
> Next.js automatically prefetches `<Link>` components that are in the viewport. You get this behavior for free!

---

## `<link rel="preconnect">` — Early Connections

Preconnect establishes an early connection to a third-party origin, including **DNS lookup + TCP handshake + TLS negotiation**.

```html
<!-- Preconnect to CDN -->
<link rel="preconnect" href="https://cdn.example.com" />

<!-- Preconnect to API server -->
<link rel="preconnect" href="https://api.example.com" crossorigin />

<!-- Preconnect to Google Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />

<!-- Preconnect to analytics -->
<link rel="preconnect" href="https://www.google-analytics.com" />
```

> [!warning]
> Don't preconnect to more than **4-6 origins**. Each connection costs CPU and network resources. Only preconnect to origins you'll use within the first few seconds.

---

## `<link rel="dns-prefetch">` — DNS Resolution Only

DNS prefetch only resolves the domain name. It's lighter than `preconnect` and has wider browser support.

```html
<!-- DNS prefetch for third-party origins -->
<link rel="dns-prefetch" href="https://cdn.example.com" />
<link rel="dns-prefetch" href="https://analytics.example.com" />

<!-- Common pattern: preconnect + dns-prefetch fallback -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="dns-prefetch" href="https://fonts.googleapis.com" />
```

---

## `fetchpriority` Attribute

The `fetchpriority` attribute lets you **override** the browser's default priority for a resource.

```html
<!-- High priority: LCP image -->
<img src="/hero.webp" fetchpriority="high" alt="Hero" />

<!-- Low priority: below-fold image -->
<img src="/footer-logo.png" fetchpriority="low" alt="Logo" loading="lazy" />

<!-- High priority fetch -->
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high" />

<!-- Low priority script -->
<script src="/analytics.js" fetchpriority="low" async></script>
```

| Value  | Use case                           |
| ------ | ---------------------------------- |
| `high` | LCP image, critical above-fold     |
| `low`  | Below-fold images, non-critical JS |
| `auto` | Default browser heuristic          |

```tsx
// Next.js: priority prop sets fetchpriority="high"
import Image from "next/image";

<Image src="/hero.webp" alt="Hero" priority />;
// Renders: <img fetchpriority="high" ...>
```

---

## Practical Patterns

### Preload + Font Loading

```html
<head>
  <!-- Preload the font file -->
  <link
    rel="preload"
    as="font"
    href="/fonts/inter-var.woff2"
    type="font/woff2"
    crossorigin="anonymous"
  />

  <style>
    @font-face {
      font-family: "Inter";
      src: url("/fonts/inter-var.woff2") format("woff2");
      font-display: swap;
      font-weight: 100 900;
    }
  </style>
</head>
```

### Programmatic Resource Hints

```typescript
// Utility to add resource hints dynamically
function addResourceHint(
  rel: "preload" | "prefetch" | "preconnect" | "dns-prefetch",
  href: string,
  options?: { as?: string; type?: string; crossorigin?: boolean },
) {
  // Avoid duplicates
  const existing = document.querySelector(`link[rel="${rel}"][href="${href}"]`);
  if (existing) return;

  const link = document.createElement("link");
  link.rel = rel;
  link.href = href;
  if (options?.as) link.setAttribute("as", options.as);
  if (options?.type) link.type = options.type;
  if (options?.crossorigin) link.crossOrigin = "anonymous";
  document.head.appendChild(link);
}

// Prefetch on hover
document.querySelectorAll("a[data-prefetch]").forEach((anchor) => {
  anchor.addEventListener("mouseenter", () => {
    addResourceHint("prefetch", (anchor as HTMLAnchorElement).href, {
      as: "document",
    });
  });
});
```

### Next.js Configuration

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <head>
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link
          rel="preconnect"
          href="https://fonts.gstatic.com"
          crossOrigin="anonymous"
        />
        <link rel="dns-prefetch" href="https://api.example.com" />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

---

## Decision Guide

```
Need resource NOW for current page?
├── Yes → preload (+ fetchpriority="high" for LCP)
└── No → Will user likely navigate to it?
    ├── Yes → prefetch
    └── No → Is it a third-party origin?
        ├── Yes, used in first few seconds → preconnect
        └── Yes, used later → dns-prefetch
```

---

## Key Takeaways

- **`preload`** — Critical for LCP; always include `as` attribute
- **`prefetch`** — Low priority for likely next navigation
- **`preconnect`** — Save 100-500ms on third-party connections
- **`dns-prefetch`** — Lighter than preconnect, wider support
- **`fetchpriority`** — Override browser default priorities
- Don't over-hint: too many hints compete for bandwidth
- Use preconnect + dns-prefetch together for fallback
