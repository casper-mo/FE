# Meta Tags

## Overview

Meta tags provide **metadata** about an HTML document. They don't render visible content but are critical for SEO, social sharing, responsive design, and browser behavior.

---

## Essential Meta Tags

### Charset

```html
<meta charset="UTF-8">
```

- Must be the **first** tag in `<head>` (within first 1024 bytes)
- `UTF-8` supports virtually all characters and symbols worldwide
- Without it, browsers may guess the encoding, causing garbled text

### Viewport

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

| Property | Value | Purpose |
|---|---|---|
| `width` | `device-width` | Match viewport to device width |
| `initial-scale` | `1` | Initial zoom level (1 = no zoom) |
| `maximum-scale` | `1` | Prevent user zoom (⚠️ bad for accessibility) |
| `user-scalable` | `no` | Disable pinch zoom (⚠️ avoid this) |

> [!warning] Never Disable Zoom
> Setting `maximum-scale=1` or `user-scalable=no` is an **accessibility violation**. Users with low vision need to zoom. Some mobile browsers ignore these restrictions anyway.

### Description

```html
<meta name="description" content="Learn HTML meta tags for SEO, social sharing, and viewport configuration. Complete guide with examples.">
```

- Shown as the **snippet** in search results
- Ideal length: **150–160 characters**
- Should be unique per page
- Include target keywords naturally

### Robots

```html
<!-- Default: index this page and follow all links -->
<meta name="robots" content="index, follow">

<!-- Don't index, don't follow links -->
<meta name="robots" content="noindex, nofollow">

<!-- Index but don't follow links -->
<meta name="robots" content="index, nofollow">

<!-- Don't show cached version -->
<meta name="robots" content="noarchive">

<!-- Don't show snippet in search results -->
<meta name="robots" content="nosnippet">
```

| Directive | Effect |
|---|---|
| `index` | Allow indexing (default) |
| `noindex` | Prevent page from appearing in search results |
| `follow` | Follow links on this page (default) |
| `nofollow` | Don't follow or pass link equity |
| `noarchive` | Don't show cached version |
| `nosnippet` | Don't show text snippet |
| `max-snippet:50` | Limit snippet to 50 characters |
| `max-image-preview:large` | Allow large image previews |

---

## Open Graph Tags (Facebook, LinkedIn, Discord, etc.)

Open Graph protocol controls how your page appears when shared on social media.

```html
<meta property="og:title" content="Complete Guide to HTML Meta Tags">
<meta property="og:description" content="Learn everything about meta tags for SEO and social sharing.">
<meta property="og:image" content="https://example.com/images/meta-tags-guide.png">
<meta property="og:url" content="https://example.com/meta-tags">
<meta property="og:type" content="article">
<meta property="og:site_name" content="WebDev Notes">
<meta property="og:locale" content="en_US">
```

| Tag | Purpose | Recommended |
|---|---|---|
| `og:title` | Title shown in social card | Required |
| `og:description` | Description in social card | Required |
| `og:image` | Preview image (1200x630px ideal) | Required |
| `og:url` | Canonical URL of the page | Required |
| `og:type` | Content type: `website`, `article`, `profile` | Recommended |
| `og:site_name` | Name of the website | Optional |
| `og:locale` | Language/region | Optional |

> [!tip] Image Size
> For best display across platforms, use images at **1200×630 pixels**. Minimum 600×315. Always use absolute URLs.

---

## Twitter Card Tags

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:site" content="@yourhandle">
<meta name="twitter:creator" content="@authorhandle">
<meta name="twitter:title" content="Complete Guide to HTML Meta Tags">
<meta name="twitter:description" content="Learn everything about meta tags.">
<meta name="twitter:image" content="https://example.com/images/card.png">
```

| Card Type | Description |
|---|---|
| `summary` | Small square image + title + description |
| `summary_large_image` | Large banner image + title + description |
| `player` | Embedded video/audio player |
| `app` | App download card |

> [!note] Fallback
> Twitter will use Open Graph tags as fallback if Twitter-specific tags are missing.

---

## Canonical URL

Tells search engines the **preferred** URL when duplicate content exists:

```html
<link rel="canonical" href="https://example.com/meta-tags">
```

Use cases:
- `http` vs `https` versions
- `www` vs non-`www`
- URL parameters (`?ref=twitter`)
- Syndicated or cross-posted content
- Paginated content pointing to page 1

---

## Favicon

```html
<!-- Standard favicon -->
<link rel="icon" href="/favicon.ico" sizes="48x48">

<!-- SVG favicon (modern browsers) -->
<link rel="icon" href="/favicon.svg" type="image/svg+xml">

<!-- Apple touch icon -->
<link rel="apple-touch-icon" href="/apple-touch-icon.png">

<!-- Web app manifest -->
<link rel="manifest" href="/site.webmanifest">

<!-- Theme color (browser UI) -->
<meta name="theme-color" content="#3498db">
```

---

## Structured Data (JSON-LD)

Machine-readable data that helps search engines understand content and generate **rich snippets**.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Complete Guide to HTML Meta Tags",
  "author": {
    "@type": "Person",
    "name": "John Doe"
  },
  "datePublished": "2026-02-09",
  "dateModified": "2026-02-09",
  "image": "https://example.com/images/meta-tags.png",
  "publisher": {
    "@type": "Organization",
    "name": "WebDev Notes",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "description": "Learn everything about meta tags.",
  "mainEntityOfPage": "https://example.com/meta-tags"
}
</script>
```

Common schema types: `Article`, `Product`, `BreadcrumbList`, `FAQ`, `HowTo`, `Event`, `Organization`, `Person`, `Recipe`.

> [!tip] Rich Results
> Structured data can generate rich search results: star ratings, FAQ dropdowns, recipe cards, event listings, breadcrumbs.

---

## Other Important Meta Tags

```html
<!-- Prevent IE compatibility mode -->
<meta http-equiv="X-UA-Compatible" content="IE=edge">

<!-- Refresh/redirect after 5 seconds -->
<meta http-equiv="refresh" content="5;url=https://example.com/new-page">

<!-- Content Security Policy -->
<meta http-equiv="Content-Security-Policy" content="default-src 'self'">

<!-- Author -->
<meta name="author" content="John Doe">

<!-- Keywords (mostly ignored by modern search engines) -->
<meta name="keywords" content="html, meta tags, seo">
```

---

## Complete Head Template

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Page Title — Site Name</title>
  <meta name="description" content="Page description in 150-160 chars.">
  <meta name="robots" content="index, follow">
  
  <!-- Open Graph -->
  <meta property="og:title" content="Page Title">
  <meta property="og:description" content="Page description.">
  <meta property="og:image" content="https://example.com/og-image.png">
  <meta property="og:url" content="https://example.com/page">
  <meta property="og:type" content="website">
  
  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Page Title">
  <meta name="twitter:description" content="Page description.">
  <meta name="twitter:image" content="https://example.com/twitter-image.png">
  
  <!-- Canonical -->
  <link rel="canonical" href="https://example.com/page">
  
  <!-- Favicon -->
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">
  <meta name="theme-color" content="#3498db">
  
  <!-- Structured Data -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebPage",
    "name": "Page Title"
  }
  </script>
</head>
```

---

## Common Interview Questions

### Q: Why is the viewport meta tag important for responsive design?

**A:** Without it, mobile browsers render the page at a desktop width (~980px) and then scale down. The viewport meta tag tells the browser to set the viewport width to the device's screen width, so CSS media queries and responsive layouts work correctly.

### Q: What's the difference between Open Graph and Twitter Card tags?

**A:** Open Graph (by Facebook) is the universal standard for social sharing previews — used by Facebook, LinkedIn, Discord, Slack, etc. Twitter Cards are Twitter-specific with additional card types. Twitter falls back to OG tags if Twitter-specific tags are missing.

### Q: What does `<link rel="canonical">` do?

**A:** It tells search engines which URL is the **preferred/canonical** version of a page when the same content is accessible at multiple URLs. This consolidates link equity and prevents duplicate content issues.

### Q: What is structured data and why is it important?

**A:** Structured data (usually JSON-LD using Schema.org vocabulary) provides machine-readable information about page content. Search engines use it to generate **rich snippets** — enhanced search results with ratings, images, FAQs, breadcrumbs, etc. It doesn't directly affect ranking but improves click-through rates.

### Q: Should you use the keywords meta tag?

**A:** No. Google has officially stated it **ignores** the keywords meta tag since 2009. Other major search engines do the same. Focus on `description`, structured data, and quality content instead.

---

## Summary

> [!tip] Interview Takeaway
> Know the essential meta tags (`charset`, `viewport`, `description`, `robots`), how OG / Twitter tags work for social sharing, what canonical URLs prevent, and how structured data powers rich search results.
