# Responsive Images: `<picture>`, `srcset`, and `<source>`

## Overview

Responsive images ensure users get the **right image size and format** for their device, saving bandwidth and improving load times. HTML provides powerful declarative tools for this — no JavaScript needed.

---

## `<img srcset>` — Resolution/Size Switching

### Width Descriptors

Tell the browser what width each image file is, and let it choose the best one:

```html
<img 
  src="photo-400.jpg"
  srcset="
    photo-400.jpg   400w,
    photo-800.jpg   800w,
    photo-1200.jpg 1200w,
    photo-1600.jpg 1600w
  "
  sizes="
    (max-width: 600px) 100vw,
    (max-width: 1000px) 50vw,
    33vw
  "
  alt="Scenic landscape"
>
```

**How it works:**

1. `srcset` tells the browser: "Here are images at these widths"
2. `sizes` tells the browser: "At this viewport size, the image will be this wide"
3. The browser **combines** this information with the device pixel ratio (DPR) to pick the optimal image

| Viewport | `sizes` Match | Displayed Width | DPR 1x Pick | DPR 2x Pick |
|---|---|---|---|---|
| 500px | `100vw` → 500px | 500px | photo-800.jpg | photo-1200.jpg |
| 800px | `50vw` → 400px | 400px | photo-400.jpg | photo-800.jpg |
| 1200px | `33vw` → 396px | 396px | photo-400.jpg | photo-800.jpg |

> [!note] `sizes` Is a Hint
> The browser uses `sizes` to estimate the image's display size **before** layout. It doesn't guarantee exact sizing — it's a performance optimization to help the browser choose the right source.

### Pixel Density Descriptors

For fixed-size images that need higher resolution on Retina/HiDPI displays:

```html
<img 
  src="logo-1x.png"
  srcset="
    logo-1x.png 1x,
    logo-2x.png 2x,
    logo-3x.png 3x
  "
  alt="Company Logo"
  width="200"
  height="60"
>
```

- `1x`: standard displays
- `2x`: Retina/HiDPI displays (most modern phones and laptops)
- `3x`: ultra-high DPR devices (some phones)

---

## `<picture>` Element — Art Direction

When you need **different images** (not just different sizes) for different conditions:

```html
<picture>
  <!-- Wide screens: landscape crop -->
  <source 
    media="(min-width: 1024px)" 
    srcset="hero-landscape.jpg"
  >
  
  <!-- Medium screens: square crop -->
  <source 
    media="(min-width: 600px)" 
    srcset="hero-square.jpg"
  >
  
  <!-- Default / small screens: portrait crop -->
  <img src="hero-portrait.jpg" alt="Hero image">
</picture>
```

> [!tip] Art Direction vs Resolution Switching
> - **Resolution switching** (just `srcset` + `sizes`): Same image, different resolutions
> - **Art direction** (`<picture>` + `<source>`): Different images/crops for different conditions

### Format Switching with `<picture>`

Serve modern formats with fallbacks:

```html
<picture>
  <!-- AVIF: smallest, newest (Chrome 85+, Firefox 93+) -->
  <source type="image/avif" srcset="photo.avif">
  
  <!-- WebP: smaller than JPEG (Chrome, Firefox, Safari 14+, Edge) -->
  <source type="image/webp" srcset="photo.webp">
  
  <!-- JPEG: universal fallback -->
  <img src="photo.jpg" alt="Photo description">
</picture>
```

### Combined: Format + Resolution + Art Direction

```html
<picture>
  <!-- Desktop: landscape, modern formats at multiple resolutions -->
  <source 
    media="(min-width: 1024px)"
    type="image/avif"
    srcset="hero-wide-800.avif 800w, hero-wide-1600.avif 1600w"
    sizes="100vw"
  >
  <source 
    media="(min-width: 1024px)"
    type="image/webp"
    srcset="hero-wide-800.webp 800w, hero-wide-1600.webp 1600w"
    sizes="100vw"
  >
  <source 
    media="(min-width: 1024px)"
    srcset="hero-wide-800.jpg 800w, hero-wide-1600.jpg 1600w"
    sizes="100vw"
  >
  
  <!-- Mobile: portrait crop, modern formats -->
  <source 
    type="image/avif"
    srcset="hero-tall-400.avif 400w, hero-tall-800.avif 800w"
    sizes="100vw"
  >
  <source 
    type="image/webp"
    srcset="hero-tall-400.webp 400w, hero-tall-800.webp 800w"
    sizes="100vw"
  >
  
  <!-- Ultimate fallback -->
  <img 
    src="hero-tall-400.jpg" 
    srcset="hero-tall-400.jpg 400w, hero-tall-800.jpg 800w"
    sizes="100vw"
    alt="Hero banner"
  >
</picture>
```

---

## Image Formats Comparison

| Format | Compression | Transparency | Animation | Browser Support |
|---|---|---|---|---|
| **JPEG** | Lossy | ❌ | ❌ | Universal |
| **PNG** | Lossless | ✅ | ❌ | Universal |
| **GIF** | Lossless (256 colors) | ✅ | ✅ | Universal |
| **WebP** | Lossy & Lossless | ✅ | ✅ | ~97% (all modern) |
| **AVIF** | Lossy & Lossless | ✅ | ✅ | ~93% (Chrome, Firefox, Safari 16.4+) |
| **SVG** | Vector | ✅ | ✅ | Universal |

> [!tip] Format Strategy
> Serve **AVIF** first (30-50% smaller than JPEG), **WebP** as fallback (25-35% smaller than JPEG), and **JPEG/PNG** as the final fallback. Use SVG for icons and illustrations.

---

## Loading Performance Attributes

### Lazy Loading

```html
<!-- Defer loading until image is near the viewport -->
<img src="photo.jpg" alt="Photo" loading="lazy">

<!-- Load immediately (default behavior) — for above-the-fold images -->
<img src="hero.jpg" alt="Hero" loading="eager">
```

> [!warning] Don't Lazy Load Above-the-Fold
> Never use `loading="lazy"` on images visible in the initial viewport (hero images, headers). It delays their load and hurts LCP (Largest Contentful Paint).

### Decoding

```html
<!-- Let the browser decode the image off the main thread -->
<img src="photo.jpg" alt="Photo" decoding="async">

<!-- Decode synchronously (default) — blocks rendering -->
<img src="critical.jpg" alt="Critical" decoding="sync">

<!-- Let the browser decide -->
<img src="photo.jpg" alt="Photo" decoding="auto">
```

### Fetch Priority

```html
<!-- High priority: above-the-fold hero image (boosts LCP) -->
<img src="hero.jpg" alt="Hero" fetchpriority="high">

<!-- Low priority: below-the-fold or decorative images -->
<img src="decoration.jpg" alt="" fetchpriority="low">

<!-- Auto (default): browser decides -->
<img src="content.jpg" alt="Content" fetchpriority="auto">
```

> [!tip] LCP Optimization Combo
> For the hero/LCP image:
> ```html
> <img 
>   src="hero.jpg" 
>   alt="Hero" 
>   loading="eager" 
>   fetchpriority="high" 
>   decoding="async"
> >
> ```
> Also add `<link rel="preload">` in the `<head>`:
> ```html
> <link rel="preload" as="image" href="hero.jpg" fetchpriority="high">
> ```

---

## Aspect Ratio and Layout Shift

Always include `width` and `height` to prevent Cumulative Layout Shift (CLS):

```html
<!-- Browser calculates aspect ratio from width/height before loading -->
<img 
  src="photo.jpg" 
  alt="Photo" 
  width="800" 
  height="600"
  style="width: 100%; height: auto;"
>
```

Or use the CSS `aspect-ratio` property:

```css
img {
  width: 100%;
  height: auto;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
```

---

## Common Interview Questions & Answers

### Q: What's the difference between `srcset` and `<picture>`?

**A:** 
- **`srcset`** (on `<img>`): Provides the browser with multiple versions of the **same image** at different resolutions. The **browser decides** which one to load based on viewport size, DPR, and network conditions. Used for **resolution switching**.
- **`<picture>`**: Lets the **developer control** which image to show based on media queries or format support. Used for **art direction** (different crops) or **format switching** (AVIF → WebP → JPEG). The `<source>` elements are evaluated from top to bottom, and the first match wins.

### Q: How does the browser choose which image from `srcset` to load?

**A:** The browser combines three pieces of information:
1. The **`sizes` attribute** — tells the browser how wide the image will display
2. The **device pixel ratio** — 1x, 2x, 3x
3. The **available sources** in `srcset` with their width descriptors

It calculates: `needed pixels = display width × DPR` and picks the closest (usually next-larger) source. The browser may also factor in network conditions.

### Q: What is `loading="lazy"` and when should you use it?

**A:** `loading="lazy"` defers image loading until the image is close to the viewport. The browser uses an internal threshold (varies by browser) to start loading before the user scrolls to it. Use it for **below-the-fold** images only. Never use it for hero images or LCP elements — it hurts Core Web Vitals.

### Q: How do you prevent layout shift from images?

**A:** Include `width` and `height` attributes on the `<img>` tag. Modern browsers use these to calculate the aspect ratio and reserve the correct space before the image loads. Alternatively, use CSS `aspect-ratio`. Both prevent the page from jumping when the image loads.

### Q: What is `fetchpriority` and when should you use it?

**A:** `fetchpriority` hints to the browser how important a resource is: `high`, `low`, or `auto`. Use `fetchpriority="high"` on the LCP image to ensure it loads before other less important resources. Use `fetchpriority="low"` for decorative or below-the-fold images. It's a hint, not a guarantee.

---

## Quick Reference

```html
<!-- Resolution switching (browser chooses) -->
<img srcset="sm.jpg 400w, md.jpg 800w, lg.jpg 1200w"
     sizes="(max-width: 600px) 100vw, 50vw"
     src="md.jpg" alt="...">

<!-- Art direction (developer controls) -->
<picture>
  <source media="(min-width: 1024px)" srcset="desktop.jpg">
  <source media="(min-width: 600px)" srcset="tablet.jpg">
  <img src="mobile.jpg" alt="...">
</picture>

<!-- Format switching -->
<picture>
  <source type="image/avif" srcset="photo.avif">
  <source type="image/webp" srcset="photo.webp">
  <img src="photo.jpg" alt="...">
</picture>

<!-- Performance optimized hero -->
<img src="hero.jpg" alt="Hero"
     loading="eager" fetchpriority="high" decoding="async"
     width="1200" height="600">

<!-- Lazy loaded below-fold -->
<img src="photo.jpg" alt="Photo"
     loading="lazy" decoding="async"
     width="800" height="600">
```

---

## Related Notes

- [[Meta-Tags]]
- [[Accessibility-HTML]]
- [[Script-Loading]]
