# Semantic HTML and ARIA

## The Foundation: Semantic HTML

Semantic elements communicate **meaning and structure** to browsers, screen readers, and search engines. They're the first (and best) tool for accessibility.

> [!tip] First Rule of ARIA
> If you can use a native HTML element that already has the semantics and behavior you need, **use it instead of adding ARIA**. ARIA is a last resort, not a first choice.

---

## Semantic Elements

### Document Structure

```html
<!-- ❌ Div soup — no meaning -->
<div class="header">
  <div class="nav">...</div>
</div>
<div class="content">...</div>
<div class="footer">...</div>

<!-- ✅ Semantic — meaningful to assistive tech -->
<header>
  <nav aria-label="Main navigation">...</nav>
</header>
<main>
  <article>
    <h1>Article Title</h1>
    <section>
      <h2>Section Heading</h2>
      <p>Content...</p>
    </section>
  </article>
  <aside aria-label="Related content">...</aside>
</main>
<footer>...</footer>
```

### Semantic Element Reference

| Element        | Meaning                       | Implicit ARIA Role              |
| -------------- | ----------------------------- | ------------------------------- |
| `<header>`     | Introductory content / banner | `banner` (when top-level)       |
| `<nav>`        | Navigation links              | `navigation`                    |
| `<main>`       | Primary content               | `main`                          |
| `<article>`    | Self-contained content        | `article`                       |
| `<section>`    | Thematic grouping             | `region` (with accessible name) |
| `<aside>`      | Tangentially related content  | `complementary`                 |
| `<footer>`     | Footer content                | `contentinfo` (when top-level)  |
| `<figure>`     | Self-contained illustration   | `figure`                        |
| `<figcaption>` | Caption for `<figure>`        | —                               |
| `<details>`    | Expandable content            | `group`                         |
| `<dialog>`     | Modal/non-modal dialog        | `dialog`                        |
| `<mark>`       | Highlighted/relevant text     | —                               |
| `<time>`       | Date/time value               | —                               |

---

## Headings

```html
<!-- ❌ BAD: Skipping heading levels -->
<h1>Page Title</h1>
<h3>Section</h3>
<!-- Skipped h2! -->
<h5>Subsection</h5>
<!-- Skipped h4! -->

<!-- ✅ GOOD: Sequential hierarchy -->
<h1>Page Title</h1>
<h2>Section One</h2>
<h3>Subsection</h3>
<h2>Section Two</h2>
<h3>Another Subsection</h3>
```

> [!warning] One `<h1>` Per Page
> Each page should have exactly **one `<h1>`**. Screen reader users navigate by headings — they rely on a logical hierarchy to understand page structure.

---

## Interactive Elements

```tsx
// ❌ BAD: Div pretending to be a button
<div
  className="button"
  onClick={handleClick}
>
  Submit
</div>
// Missing: focus, keyboard (Enter/Space), role, disabled state

// ✅ GOOD: Native button
<button onClick={handleClick} disabled={isLoading}>
  Submit
</button>
// Gets for free: focusable, Enter/Space triggers, role="button", disabled state

// ❌ BAD: Span as a link
<span className="link" onClick={() => navigate('/about')}>
  About Us
</span>

// ✅ GOOD: Native anchor
<a href="/about">About Us</a>
// Gets for free: focusable, Enter triggers, right-click menu, screen reader announces "link"
```

---

## ARIA Overview

ARIA (Accessible Rich Internet Applications) **adds semantics** that HTML alone can't express. Three categories:

### 1. Roles

Define **what** an element is:

```html
<div role="alert">Form submitted successfully!</div>
<div role="tablist">
  <button role="tab" aria-selected="true">Tab 1</button>
  <button role="tab" aria-selected="false">Tab 2</button>
</div>
<div role="tabpanel">Tab content here</div>
```

### 2. Properties

Define **characteristics** of an element:

```html
<input aria-label="Search products" type="search" />
<input aria-describedby="password-hint" type="password" />
<p id="password-hint">Must be at least 8 characters</p>

<nav aria-label="Main navigation">...</nav>
<nav aria-label="Footer navigation">...</nav>
```

### 3. States

Define the **current condition** of an element:

```html
<button aria-expanded="false" aria-controls="menu">Menu</button>
<div id="menu" aria-hidden="true">
  <a href="/profile">Profile</a>
  <a href="/settings">Settings</a>
</div>

<button aria-pressed="true">Bold</button>
<div aria-busy="true">Loading results...</div>
<input aria-invalid="true" aria-errormessage="email-error" />
<p id="email-error">Please enter a valid email address</p>
```

---

## Common ARIA Patterns

### Accessible Name

Every interactive element needs an **accessible name**:

```tsx
// Method 1: Visible label
<label htmlFor="email">Email address</label>
<input id="email" type="email" />

// Method 2: aria-label (when no visible label)
<button aria-label="Close dialog">
  <XIcon aria-hidden="true" />
</button>

// Method 3: aria-labelledby (reference another element)
<h2 id="section-title">Recent Orders</h2>
<table aria-labelledby="section-title">...</table>

// Method 4: aria-describedby (extra description)
<input
  aria-label="Discount code"
  aria-describedby="discount-hint"
/>
<p id="discount-hint">Enter your 6-digit code from the email</p>
```

### `aria-hidden`

Remove elements from the accessibility tree:

```tsx
// Decorative icons — hide from screen readers
<button>
  <StarIcon aria-hidden="true" />
  <span>Favorite</span>
</button>

// Decorative backgrounds
<div aria-hidden="true" className="background-pattern" />
```

> [!warning] aria-hidden="true" Danger
> Never put `aria-hidden="true"` on a **focusable element** or a parent of focusable elements. Screen reader users will be unable to interact while sighted users can — creating a confusing mismatch.

### `aria-live` Regions

Announce dynamic content changes:

```tsx
// Polite — waits for current speech to finish
<div aria-live="polite" aria-atomic="true">
  {searchResults.length} results found
</div>

// Assertive — interrupts current speech (use sparingly)
<div role="alert">
  Error: Unable to save your changes
</div>
// role="alert" implies aria-live="assertive"
```

---

## Good vs Bad Examples

```tsx
// ❌ BAD: Icon-only button without label
<button onClick={onDelete}>
  <TrashIcon />
</button>

// ✅ GOOD: Icon button with accessible name
<button onClick={onDelete} aria-label="Delete item">
  <TrashIcon aria-hidden="true" />
</button>

// ❌ BAD: Custom toggle without state
<div className="toggle" onClick={toggleDarkMode}>
  Dark Mode
</div>

// ✅ GOOD: Switch with proper role and state
<button
  role="switch"
  aria-checked={isDarkMode}
  onClick={toggleDarkMode}
>
  Dark Mode
</button>

// ❌ BAD: Progress without accessible info
<div className="progress-bar" style={{ width: '60%' }} />

// ✅ GOOD: Accessible progress
<div
  role="progressbar"
  aria-valuenow={60}
  aria-valuemin={0}
  aria-valuemax={100}
  aria-label="Upload progress"
>
  60%
</div>

// ❌ BAD: Loading state invisible to AT
{isLoading && <Spinner />}

// ✅ GOOD: Loading announced
<div aria-live="polite">
  {isLoading ? 'Loading, please wait...' : 'Content loaded'}
</div>
```

---

## React-Specific Patterns

```tsx
// Always use htmlFor (not for) in React
<label htmlFor="username">Username</label>
<input id="username" />

// Fragments and roles
<>
  <h2>Navigation</h2>
  <ul role="list">  {/* Safari removes list semantics without explicit role */}
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
  </ul>
</>

// Next.js Image with alt
import Image from 'next/image';
<Image src="/photo.jpg" alt="Team photo at the office" width={800} height={400} />
```

---

## Key Takeaways

> [!tip] Summary
>
> - **Semantic HTML first** — use `<button>`, `<a>`, `<nav>`, `<main>` before ARIA.
> - ARIA adds what HTML can't: states (`aria-expanded`), names (`aria-label`), relationships (`aria-describedby`).
> - Every interactive element needs an **accessible name**.
> - Use `aria-hidden="true"` for decorative elements only — never on focusable elements.
> - `aria-live="polite"` announces dynamic changes. `role="alert"` is assertive.
> - Maintain **heading hierarchy** — don't skip levels.
> - Test with a screen reader to verify your ARIA actually works.
