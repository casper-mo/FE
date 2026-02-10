# Skip Links and Landmark Regions

## The Problem

Sighted users can visually scan a page and jump to the content they want. **Keyboard and screen reader users must Tab through every element** — navigation, headers, sidebars — before reaching the main content. On content-heavy pages, this can mean 50+ Tab presses.

> [!tip] The Solution
> **Skip links** let users jump directly to main content. **Landmark regions** provide a navigation map of the page structure.

---

## Skip Links

### Basic Skip Link

```html
<!-- First focusable element in the DOM -->
<a href="#main-content" class="skip-link"> Skip to main content </a>

<header>
  <nav>
    <!-- 20+ navigation links -->
  </nav>
</header>

<main id="main-content" tabindex="-1">
  <!-- Main content starts here -->
</main>
```

```css
/* Visually hidden until focused */
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  z-index: 9999;
  padding: 0.75rem 1.5rem;
  background: #1e40af;
  color: white;
  font-weight: 600;
  font-size: 0.875rem;
  text-decoration: none;
  border-radius: 0 0 8px 0;
  transition: top 0.2s ease;
}

.skip-link:focus {
  top: 0;
  outline: 2px solid #93c5fd;
  outline-offset: 2px;
}
```

> [!tip] Try It!
> Go to GitHub.com or Google.com and press **Tab** once — you'll see their skip link appear.

### React/Next.js Implementation

```tsx
// components/SkipLink.tsx
export function SkipLink() {
  return (
    <a
      href="#main-content"
      className="
        fixed -top-full left-4 z-[9999]
        rounded-b-lg bg-blue-800 px-4 py-3 text-sm font-semibold text-white
        transition-all duration-200
        focus:top-0 focus:outline-none focus:ring-2 focus:ring-blue-400
      "
    >
      Skip to main content
    </a>
  );
}
```

```tsx
// app/layout.tsx
import { SkipLink } from "@/components/SkipLink";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <SkipLink />
        <header>
          <Navigation />
        </header>
        <main id="main-content" tabIndex={-1} className="outline-none">
          {children}
        </main>
        <footer>
          <FooterContent />
        </footer>
      </body>
    </html>
  );
}
```

### Multiple Skip Links

For complex layouts, offer multiple skip targets:

```tsx
export function SkipLinks() {
  return (
    <nav aria-label="Skip links" className="skip-links-container">
      <a href="#main-content" className="skip-link">
        Skip to main content
      </a>
      <a href="#search" className="skip-link">
        Skip to search
      </a>
      <a href="#footer-nav" className="skip-link">
        Skip to footer navigation
      </a>
    </nav>
  );
}
```

```css
.skip-links-container {
  position: absolute;
  top: -100%;
  left: 0;
  z-index: 9999;
  display: flex;
  gap: 0.5rem;
  padding: 0.5rem;
}

.skip-links-container:focus-within {
  top: 0;
}

.skip-link {
  padding: 0.5rem 1rem;
  background: #1e40af;
  color: white;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 600;
  border-radius: 6px;
  white-space: nowrap;
}

.skip-link:focus {
  outline: 2px solid #93c5fd;
  outline-offset: 2px;
}
```

---

## ARIA Landmark Regions

Landmarks divide the page into meaningful regions. Screen reader users can **jump between landmarks** (NVDA: `D` key, VoiceOver: Rotor → Landmarks).

### Landmark Elements and Roles

| HTML Element             | ARIA Role       | Purpose                       |
| ------------------------ | --------------- | ----------------------------- |
| `<header>` (top-level)   | `banner`        | Site header/branding          |
| `<nav>`                  | `navigation`    | Navigation links              |
| `<main>`                 | `main`          | Primary content               |
| `<aside>`                | `complementary` | Related/supplementary content |
| `<footer>` (top-level)   | `contentinfo`   | Site footer                   |
| `<section>` (with label) | `region`        | Distinct section of content   |
| `<form>` (with label)    | `form`          | Form area                     |
| `<div role="search">`    | `search`        | Search area                   |

### Proper Page Structure

```html
<body>
  <a href="#main" class="skip-link">Skip to main content</a>

  <!-- Banner landmark -->
  <header>
    <div class="logo">Acme Inc</div>

    <!-- Navigation landmark (labeled!) -->
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/products">Products</a></li>
        <li><a href="/about">About</a></li>
      </ul>
    </nav>

    <!-- Search landmark -->
    <div role="search">
      <label for="search" class="sr-only">Search</label>
      <input id="search" type="search" placeholder="Search..." />
    </div>
  </header>

  <!-- Main landmark -->
  <main id="main" tabindex="-1">
    <h1>Page Title</h1>

    <!-- Named region -->
    <section aria-labelledby="featured-heading">
      <h2 id="featured-heading">Featured Products</h2>
      <!-- content -->
    </section>

    <section aria-labelledby="recent-heading">
      <h2 id="recent-heading">Recent Articles</h2>
      <!-- content -->
    </section>
  </main>

  <!-- Complementary landmark -->
  <aside aria-label="Related resources">
    <h2>Resources</h2>
    <!-- sidebar content -->
  </aside>

  <!-- Contentinfo landmark -->
  <footer>
    <!-- Footer navigation (labeled differently from main nav) -->
    <nav aria-label="Footer navigation" id="footer-nav">
      <ul>
        <li><a href="/privacy">Privacy</a></li>
        <li><a href="/terms">Terms</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </footer>
</body>
```

---

## Labeling Multiple Landmarks of the Same Type

> [!warning] Multiple Navigations
> If a page has multiple `<nav>` elements, **each must have a unique label** so screen readers can distinguish them.

```tsx
// ✅ Labeled navs — screen reader announces "Main navigation" vs "Footer navigation"
<nav aria-label="Main navigation">
  <ul>...</ul>
</nav>

<nav aria-label="Footer navigation">
  <ul>...</ul>
</nav>

// ✅ Using aria-labelledby with a visible heading
<nav aria-labelledby="sidebar-nav-heading">
  <h2 id="sidebar-nav-heading">Categories</h2>
  <ul>...</ul>
</nav>
```

Same applies for multiple `<aside>`, `<section>`, or `<form>` elements:

```tsx
<aside aria-label="Table of contents">...</aside>
<aside aria-label="Related articles">...</aside>

<form aria-label="Search">...</form>
<form aria-label="Newsletter signup">...</form>
```

---

## Screen Reader Navigation Experience

```
NVDA Landmarks (press D to cycle):

  1. Banner        → <header>
  2. Navigation    → "Main navigation"
  3. Search        → role="search"
  4. Main          → <main>
  5. Complementary → <aside> "Related resources"
  6. Navigation    → "Footer navigation"
  7. Content info  → <footer>
```

Without landmarks:

```
NVDA: "No more landmarks" — user must Tab through everything linearly
```

---

## Common Mistakes

```tsx
// ❌ BAD: Landmark without label (when multiple exist)
<nav>Menu 1</nav>
<nav>Menu 2</nav>
// SR: "navigation" ... "navigation" — which is which?

// ✅ GOOD: Each nav labeled
<nav aria-label="Main menu">Menu 1</nav>
<nav aria-label="Account menu">Menu 2</nav>

// ❌ BAD: Using role on an element that already has it
<nav role="navigation">  {/* Redundant! */}
<main role="main">       {/* Redundant! */}

// ✅ GOOD: Native elements already have implicit roles
<nav>    {/* role="navigation" is implicit */}
<main>   {/* role="main" is implicit */}

// ❌ BAD: <section> without accessible name — not a landmark
<section>
  <h2>Products</h2>
</section>

// ✅ GOOD: <section> with label — becomes a region landmark
<section aria-labelledby="products-heading">
  <h2 id="products-heading">Products</h2>
</section>
```

---

## Landmark Coverage

```
✅ Every part of the page should be inside a landmark:

<body>
  <header>   ← banner
    <nav>    ← navigation
  </header>
  <main>     ← main
    <section>← region (if labeled)
  </main>
  <aside>    ← complementary
  <footer>   ← contentinfo
    <nav>    ← navigation
  </footer>
</body>

❌ Content outside landmarks is "orphaned" — harder for AT users to find.
```

> [!tip] Rule of Thumb
> Every visible piece of content should be inside a landmark element. There should be **exactly one `<main>`** per page.

---

## Key Takeaways

> [!tip] Summary
>
> - **Skip links** must be the first focusable element — visible on focus, hidden otherwise.
> - Target `<main id="main-content" tabIndex={-1}>` for the skip link destination.
> - Use **semantic landmark elements**: `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`.
> - **Label multiple landmarks** of the same type with `aria-label` or `aria-labelledby`.
> - Every part of the page should be inside a landmark — no orphaned content.
> - One `<main>` per page. Don't add redundant `role` to semantic elements.
> - `<section>` only becomes a landmark region when it has an accessible name.
> - Screen reader users navigate by landmarks (`D` in NVDA) — make them meaningful.
