# Image Optimization and Lazy Loading

## Overview

Images are typically the **largest assets** on a web page, often accounting for 50%+ of total page weight. Optimizing images is one of the highest-impact performance improvements you can make.

---

## Native `loading="lazy"` Attribute

The simplest image lazy loading — built into the browser, no JavaScript needed.

```tsx
// Images below the fold are loaded only when they approach the viewport
<img
  src="/images/product.jpg"
  alt="Product"
  width={600}
  height={400}
  loading="lazy"
/>
```

### How It Works

- Browser **defers loading** images that are outside the viewport
- When the user scrolls near the image, the browser starts loading it
- The `width` and `height` attributes prevent **layout shift** (CLS)

### When to Use and When Not To

```tsx
// ✅ Below-the-fold images
<img src="gallery-5.jpg" loading="lazy" width={300} height={200} alt="..." />

// ❌ Do NOT lazy-load above-the-fold / hero images
<img src="hero.jpg" loading="eager" width={1200} height={600} alt="Hero" />

// ❌ Do NOT lazy-load LCP (Largest Contentful Paint) image
<img src="main-banner.jpg" width={1200} height={600} alt="Banner" />
```

> [!warning] Never Lazy-Load the LCP Image
> The Largest Contentful Paint image should load **as fast as possible**. Lazy loading it delays LCP and hurts your Core Web Vitals score. Use `loading="eager"` (default) or `fetchpriority="high"` instead.

---

## `fetchpriority` Attribute

Tell the browser which images are high or low priority:

```tsx
{/* High priority — LCP hero image */}
<img
  src="hero.jpg"
  alt="Hero"
  width={1200}
  height={600}
  fetchPriority="high"
/>

{/* Low priority — decorative image below fold */}
<img
  src="decoration.jpg"
  alt=""
  width={200}
  height={200}
  loading="lazy"
  fetchPriority="low"
/>
```

---

## Next.js `<Image>` Component

Next.js provides an optimized `<Image>` component that handles most optimization automatically.

### Basic Usage

```tsx
import Image from "next/image";

function Hero() {
  return (
    <Image
      src="/hero.jpg"
      alt="Hero banner"
      width={1200}
      height={600}
      priority // Preloads this image (for LCP/above-the-fold)
    />
  );
}

function ProductCard({ product }: { product: Product }) {
  return (
    <Image
      src={product.imageUrl}
      alt={product.name}
      width={400}
      height={300}
      // Lazy loaded by default (no `priority`)
    />
  );
}
```

### Fill Mode (Responsive Container)

```tsx
function Banner() {
  return (
    <div style={{ position: "relative", width: "100%", height: "400px" }}>
      <Image
        src="/banner.jpg"
        alt="Banner"
        fill
        style={{ objectFit: "cover" }}
        sizes="100vw"
      />
    </div>
  );
}
```

### What `<Image>` Does Automatically

| Feature | Description |
|---|---|
| **Format conversion** | Serves WebP/AVIF when browser supports it |
| **Resizing** | Generates multiple sizes, serves the right one |
| **Lazy loading** | Default `loading="lazy"` for non-priority images |
| **Layout shift prevention** | Requires `width`/`height` or `fill` |
| **Blur placeholder** | Optional blur-up placeholder while loading |
| **CDN optimization** | Works with Vercel Image Optimization or custom loaders |

### Blur Placeholder

```tsx
// Static import — automatically generates blurDataURL
import heroImage from "../public/hero.jpg";

function Hero() {
  return (
    <Image
      src={heroImage}
      alt="Hero"
      placeholder="blur" // Shows blurred version while loading
    />
  );
}

// Remote images — provide blurDataURL manually
<Image
  src="https://example.com/photo.jpg"
  alt="Photo"
  width={800}
  height={600}
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,/9j/4AAQ..." // tiny base64 image
/>
```

### Custom Loader (External CDN)

```tsx
// For Cloudinary, Imgix, etc.
const cloudinaryLoader = ({ src, width, quality }: {
  src: string;
  width: number;
  quality?: number;
}) => {
  return `https://res.cloudinary.com/demo/image/upload/w_${width},q_${quality || 75}/${src}`;
};

<Image
  loader={cloudinaryLoader}
  src="my-image.jpg"
  alt="Photo"
  width={800}
  height={600}
/>
```

---

## Modern Image Formats

### Format Comparison

| Format | Compression | Browser Support | Best For |
|---|---|---|---|
| **JPEG** | Lossy | Universal | Photos |
| **PNG** | Lossless | Universal | Graphics with transparency |
| **WebP** | Lossy + Lossless | ~97% | Everything (30% smaller than JPEG) |
| **AVIF** | Lossy + Lossless | ~92% | Everything (50% smaller than JPEG) |

### Using `<picture>` for Format Fallbacks

```tsx
function OptimizedImage() {
  return (
    <picture>
      {/* Browser picks the first format it supports */}
      <source srcSet="/photo.avif" type="image/avif" />
      <source srcSet="/photo.webp" type="image/webp" />
      <img src="/photo.jpg" alt="Photo" width={800} height={600} />
    </picture>
  );
}
```

> [!tip] Let the Server Handle It
> Most CDNs (Cloudinary, Imgix, Vercel) automatically serve the best format based on the `Accept` header. You don't need `<picture>` if your CDN does content negotiation.

---

## Responsive Images with `srcSet` and `sizes`

Serve **different image sizes** based on the viewport:

### Resolution Switching

```tsx
<img
  src="/photo-800.jpg"
  srcSet="
    /photo-400.jpg 400w,
    /photo-800.jpg 800w,
    /photo-1200.jpg 1200w,
    /photo-1600.jpg 1600w
  "
  sizes="
    (max-width: 640px) 100vw,
    (max-width: 1024px) 50vw,
    33vw
  "
  alt="Responsive photo"
  width={800}
  height={600}
  loading="lazy"
/>
```

### How `sizes` Works

```
sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"

Viewport ≤ 640px  → Image displayed at 100% of viewport width
Viewport ≤ 1024px → Image displayed at 50% of viewport width
Viewport > 1024px → Image displayed at 33% of viewport width

Browser then picks the smallest image from srcSet that covers
the display size × device pixel ratio.
```

### Next.js `sizes` Prop

```tsx
<Image
  src="/photo.jpg"
  alt="Photo"
  width={1200}
  height={800}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>
```

---

## Placeholder Techniques

### 1. Blur-Up (LQIP — Low Quality Image Placeholder)

```tsx
function BlurUpImage({ src, alt }: { src: string; alt: string }) {
  const [isLoaded, setIsLoaded] = useState(false);

  return (
    <div style={{ position: "relative" }}>
      {/* Tiny blurred placeholder */}
      {!isLoaded && (
        <img
          src={`${src}?w=20&blur=10`}
          alt=""
          style={{
            filter: "blur(20px)",
            transform: "scale(1.1)",
            position: "absolute",
            inset: 0,
            width: "100%",
            height: "100%",
          }}
        />
      )}
      {/* Full image */}
      <img
        src={src}
        alt={alt}
        loading="lazy"
        onLoad={() => setIsLoaded(true)}
        style={{ opacity: isLoaded ? 1 : 0, transition: "opacity 0.3s" }}
      />
    </div>
  );
}
```

### 2. Shimmer/Skeleton Placeholder

```tsx
function ImageWithSkeleton({ src, alt, width, height }: ImageProps) {
  const [isLoaded, setIsLoaded] = useState(false);

  return (
    <div style={{ position: "relative", width, height }}>
      {!isLoaded && (
        <div
          className="shimmer"
          style={{
            width: "100%",
            height: "100%",
            background: "linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%)",
            backgroundSize: "200% 100%",
            animation: "shimmer 1.5s infinite",
          }}
        />
      )}
      <img
        src={src}
        alt={alt}
        loading="lazy"
        onLoad={() => setIsLoaded(true)}
        style={{
          opacity: isLoaded ? 1 : 0,
          transition: "opacity 0.3s",
          position: isLoaded ? "static" : "absolute",
        }}
      />
    </div>
  );
}
```

### 3. Dominant Color Placeholder

```tsx
<div style={{
  backgroundColor: "#3a7bc8", // Extracted dominant color
  width: 800,
  height: 600,
}}>
  <img
    src="photo.jpg"
    alt="Ocean"
    loading="lazy"
    style={{ width: "100%", height: "100%" }}
  />
</div>
```

---

## CDN-Based Image Optimization

### Popular Image CDNs

| CDN | Feature |
|---|---|
| **Cloudinary** | Transform, resize, format conversion, AI-based optimization |
| **Imgix** | Real-time processing, responsive images |
| **Vercel Image Optimization** | Built into Next.js, automatic WebP/AVIF |
| **Cloudflare Images** | Resize, optimize, serve from edge |

### Cloudinary URL Transformation

```tsx
// Original
const url = "https://res.cloudinary.com/demo/image/upload/sample.jpg";

// Optimized: 400px wide, auto quality, auto format (WebP/AVIF)
const optimized = "https://res.cloudinary.com/demo/image/upload/w_400,q_auto,f_auto/sample.jpg";
```

### React Component with CDN

```tsx
function CloudinaryImage({
  publicId,
  width,
  alt,
}: {
  publicId: string;
  width: number;
  alt: string;
}) {
  const baseUrl = "https://res.cloudinary.com/your-cloud/image/upload";

  return (
    <img
      src={`${baseUrl}/w_${width},q_auto,f_auto/${publicId}`}
      srcSet={`
        ${baseUrl}/w_${width},q_auto,f_auto/${publicId} 1x,
        ${baseUrl}/w_${width * 2},q_auto,f_auto/${publicId} 2x
      `}
      alt={alt}
      width={width}
      loading="lazy"
    />
  );
}
```

---

## Image Optimization Checklist

```
□ Use modern formats (WebP/AVIF) with JPEG fallback
□ Serve responsive sizes with srcSet + sizes
□ Lazy load below-the-fold images (loading="lazy")
□ Preload LCP image (priority / fetchpriority="high")
□ Always set width and height to prevent layout shift (CLS)
□ Use blur/shimmer placeholders for better perceived performance
□ Compress images (85% quality is usually indistinguishable)
□ Use a CDN for edge delivery and automatic optimization
□ Avoid oversized images — don't serve 4000px for a 400px container
```

---

## Key Takeaways

1. **Native `loading="lazy"`** is the easiest win — no JS required
2. **Never lazy-load the LCP image** — use `priority` or `fetchpriority="high"` instead
3. **WebP** saves ~30% vs JPEG; **AVIF** saves ~50% — use them with fallbacks
4. **`srcSet` + `sizes`** serve the right image size for each viewport
5. **Next.js `<Image>`** handles format conversion, resizing, lazy loading, and placeholders automatically
6. **Blur-up placeholders** improve perceived loading speed
7. **Image CDNs** (Cloudinary, Imgix) handle optimization at the URL level
8. Always set **explicit dimensions** to prevent Cumulative Layout Shift
