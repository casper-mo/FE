# View Transitions API

## What Are View Transitions?

The View Transitions API lets you create **animated transitions between DOM states** — whether it's updating a component, switching pages in an SPA, or navigating between pages in a multi-page app (MPA).

It works by taking **snapshots** of the old and new states, then animating between them.

---

## `document.startViewTransition()`

### Basic Usage

```js
document.startViewTransition(() => {
  // Update the DOM
  document.querySelector('.content').innerHTML = newContent;
});
```

### How It Works

1. Browser captures a **screenshot** of the current state (old snapshot)
2. Your callback runs and **updates the DOM**
3. Browser captures the **new state** (new snapshot)
4. Browser animates from old → new using CSS animations

### With Async Updates

```js
document.startViewTransition(async () => {
  const response = await fetch('/api/data');
  const data = await response.json();
  renderContent(data);
});
```

---

## Default Transition (Crossfade)

Without any CSS customization, view transitions do a **crossfade** of the entire page:

```css
/* These pseudo-elements are created automatically */
::view-transition-old(root) {
  animation: fade-out 0.25s ease;
}

::view-transition-new(root) {
  animation: fade-in 0.25s ease;
}
```

### Customizing the Default Transition

```css
::view-transition-old(root),
::view-transition-new(root) {
  animation-duration: 0.4s;
}
```

---

## `view-transition-name` CSS Property

To animate **specific elements** independently, assign them a `view-transition-name`:

```css
.hero-image {
  view-transition-name: hero;
}

.page-title {
  view-transition-name: title;
}
```

Now these elements get their **own** transition pair instead of being part of the root crossfade.

### Customizing Named Transitions

```css
/* Animate the hero image */
::view-transition-old(hero) {
  animation: scale-down 0.4s ease;
}

::view-transition-new(hero) {
  animation: scale-up 0.4s ease;
}

/* Slide the title */
::view-transition-old(title) {
  animation: slide-out-left 0.3s ease;
}

::view-transition-new(title) {
  animation: slide-in-right 0.3s ease;
}

@keyframes scale-down {
  from { transform: scale(1); }
  to { transform: scale(0.8); opacity: 0; }
}

@keyframes scale-up {
  from { transform: scale(0.8); opacity: 0; }
  to { transform: scale(1); }
}

@keyframes slide-out-left {
  to { transform: translateX(-100%); opacity: 0; }
}

@keyframes slide-in-right {
  from { transform: translateX(100%); opacity: 0; }
}
```

> [!warning] Unique Names Required
> Each `view-transition-name` must be **unique on the page** at any given time. Two elements with the same name will cause the transition to fail.

---

## SPA View Transitions in React

### Basic Implementation

```tsx
function navigate(url: string) {
  if (!document.startViewTransition) {
    // Fallback for unsupported browsers
    updateRoute(url);
    return;
  }

  document.startViewTransition(() => {
    updateRoute(url);
  });
}
```

### React Hook for View Transitions

```tsx
import { useCallback } from 'react';

function useViewTransition() {
  const startTransition = useCallback((callback: () => void) => {
    if (!document.startViewTransition) {
      callback();
      return;
    }

    document.startViewTransition(callback);
  }, []);

  return { startTransition };
}

// Usage
function ProductList() {
  const { startTransition } = useViewTransition();
  const [selectedProduct, setSelectedProduct] = useState(null);

  const handleSelect = (product) => {
    startTransition(() => {
      setSelectedProduct(product);
    });
  };

  return (/* ... */);
}
```

### Animating List to Detail View

```css
/* Product card image in the list */
.product-card img {
  view-transition-name: var(--product-transition-name);
}

/* Product detail image */
.product-detail img {
  view-transition-name: var(--product-transition-name);
}
```

```tsx
function ProductCard({ product }) {
  return (
    <Link
      href={`/product/${product.id}`}
      style={{ '--product-transition-name': `product-${product.id}` } as React.CSSProperties}
    >
      <img
        src={product.image}
        alt={product.name}
        style={{ viewTransitionName: `product-${product.id}` }}
      />
      <h3>{product.name}</h3>
    </Link>
  );
}
```

---

## Next.js View Transitions

### Using `next-view-transitions`

```bash
npm install next-view-transitions
```

```tsx
// app/layout.tsx
import { ViewTransitions } from 'next-view-transitions';

export default function Layout({ children }) {
  return (
    <ViewTransitions>
      <html lang="en">
        <body>{children}</body>
      </html>
    </ViewTransitions>
  );
}
```

```tsx
// Use the <Link> from next-view-transitions
import { Link } from 'next-view-transitions';

function Navigation() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/blog">Blog</Link>
    </nav>
  );
}
```

```css
/* Add transition names and animations */
.page-header {
  view-transition-name: header;
}

::view-transition-old(header) {
  animation: fade-slide-out 0.3s ease;
}

::view-transition-new(header) {
  animation: fade-slide-in 0.3s ease;
}
```

> [!tip] Next.js Built-in Support
> Next.js is actively working on native view transition support. Check the docs for the latest API — it may be built into `next/link` by the time you read this.

---

## Cross-Document Transitions (MPA)

For multi-page apps (traditional server-rendered pages), enable cross-document view transitions:

```css
/* Both the source and destination pages need this */
@view-transition {
  navigation: auto;
}
```

```html
<!-- page-a.html -->
<style>
  @view-transition { navigation: auto; }
  .hero { view-transition-name: hero; }
</style>
<img class="hero" src="photo.jpg" />
<a href="page-b.html">View details</a>

<!-- page-b.html -->
<style>
  @view-transition { navigation: auto; }
  .hero-large { view-transition-name: hero; }
</style>
<img class="hero-large" src="photo.jpg" />
```

> [!tip] MPA Transitions
> Cross-document view transitions work on **same-origin** navigations. The browser matches elements with the same `view-transition-name` across pages and smoothly morphs between them.

---

## Transition Types

You can classify transitions and apply different animations based on type:

```js
document.startViewTransition({
  update: () => updateDOM(),
  types: ['slide-forward'],
});
```

```css
::view-transition-old(root):active-view-transition-type(slide-forward) {
  animation: slide-out-left 0.3s ease;
}

::view-transition-new(root):active-view-transition-type(slide-forward) {
  animation: slide-in-right 0.3s ease;
}

::view-transition-old(root):active-view-transition-type(slide-back) {
  animation: slide-out-right 0.3s ease;
}

::view-transition-new(root):active-view-transition-type(slide-back) {
  animation: slide-in-left 0.3s ease;
}
```

---

## Respecting User Preferences

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(root),
  ::view-transition-new(root) {
    animation-duration: 0.01s;
  }
}
```

---

## Browser Support

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| SPA View Transitions | 111+ | 🔜 | 18+ | 111+ |
| MPA View Transitions | 126+ | 🔜 | 18+ | 126+ |

> [!warning] Progressive Enhancement
> Always check for support and provide a fallback:
> ```js
> if (document.startViewTransition) {
>   document.startViewTransition(() => update());
> } else {
>   update();
> }
> ```

---

## Key Takeaways

> [!tip] Summary
> - `document.startViewTransition()` creates smooth transitions between DOM states.
> - Assign `view-transition-name` to elements for **independent, targeted** animations.
> - Use custom `@keyframes` on `::view-transition-old()` / `::view-transition-new()` pseudo-elements.
> - Works in Next.js with `next-view-transitions` or upcoming native support.
> - MPA transitions use `@view-transition { navigation: auto; }` — no JavaScript needed.
> - Always respect `prefers-reduced-motion` and feature-detect with fallbacks.
