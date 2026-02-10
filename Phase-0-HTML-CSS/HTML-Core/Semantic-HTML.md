# Semantic HTML

## What is Semantic HTML?

Semantic HTML means using HTML elements that **describe the meaning** of the content they contain, rather than just how it looks. It gives structure and meaning to your web pages for both browsers and developers.

> [!tip] Rule of Thumb
> If you can replace an element with a `<div>` and lose meaning, it was semantic. If replacing a `<div>` with a semantic element adds meaning, you should do it.

### Div Soup vs Semantic HTML

**Div Soup** — using `<div>` and `<span>` for everything:

```html
<div class="header">
  <div class="nav">
    <div class="nav-item"><a href="/">Home</a></div>
  </div>
</div>
<div class="main">
  <div class="article">
    <div class="title">My Post</div>
    <div class="content">Lorem ipsum...</div>
  </div>
  <div class="sidebar">Ads here</div>
</div>
<div class="footer">© 2026</div>
```

**Semantic HTML** — meaningful elements:

```html
<header>
  <nav>
    <ul>
      <li><a href="/">Home</a></li>
    </ul>
  </nav>
</header>
<main>
  <article>
    <h1>My Post</h1>
    <p>Lorem ipsum...</p>
  </article>
  <aside>Ads here</aside>
</main>
<footer>© 2026</footer>
```

---

## All Semantic Elements

### Structural / Sectioning Elements

| Element | Purpose | Landmark Role |
|---|---|---|
| `<header>` | Introductory content, logo, nav | `banner` (when top-level) |
| `<nav>` | Navigation links | `navigation` |
| `<main>` | Primary content (only ONE per page) | `main` |
| `<article>` | Self-contained, independently distributable content | `article` |
| `<section>` | Thematic grouping of content (should have a heading) | `region` (if labelled) |
| `<aside>` | Tangential content (sidebars, pull quotes) | `complementary` |
| `<footer>` | Footer info, copyright, links | `contentinfo` (when top-level) |

### Content Elements

| Element | Purpose | Example |
|---|---|---|
| `<figure>` | Self-contained content with optional caption | Images, diagrams, code listings |
| `<figcaption>` | Caption for `<figure>` | Describes the figure |
| `<details>` | Collapsible disclosure widget | FAQ, expandable sections |
| `<summary>` | Heading/label for `<details>` | Click to expand |
| `<mark>` | Highlighted/marked text | Search result highlighting |
| `<time>` | Machine-readable date/time | `<time datetime="2026-02-09">` |
| `<address>` | Contact information for nearest `<article>` or `<body>` | Author email, physical address |

---

## When to Use Each Element — Decision Guide

```
Is it the main navigation?          → <nav>
Is it the primary page content?     → <main>
Could it stand alone (blog post)?   → <article>
Is it a thematic group with heading?→ <section>
Is it supplementary/sidebar?        → <aside>
Is it top-level intro/branding?     → <header>
Is it bottom-level info/copyright?  → <footer>
Is it just for styling/layout?      → <div>
```

> [!note] `<section>` vs `<div>`
> Use `<section>` when the content forms a **thematic group** and you'd add a heading to it. Use `<div>` when you just need a wrapper for styling. A `<section>` without a heading is almost always wrong.

> [!note] `<article>` vs `<section>`
> - `<article>`: **self-contained** — would make sense in an RSS feed, could be syndicated
> - `<section>`: **thematic grouping** — divides content into logical parts within a page
> - Articles can contain sections; sections can contain articles

---

## SEO Benefits

1. **Search engines understand structure** — they know what's the main content (`<main>`), navigation (`<nav>`), and supplementary info (`<aside>`)
2. **Better indexing** — `<article>` signals independent content units
3. **Rich snippets** — `<time datetime="...">` helps search engines parse dates
4. **Heading hierarchy** — proper `<h1>`–`<h6>` within sections improves topic understanding
5. **Reduced crawl confusion** — clear structure means less guessing

---

## Accessibility Benefits

### Screen Readers & Landmarks

Screen readers use semantic elements to create a **landmark map** of the page:

| Semantic Element | ARIA Landmark |
|---|---|
| `<header>` (top-level) | `banner` |
| `<nav>` | `navigation` |
| `<main>` | `main` |
| `<aside>` | `complementary` |
| `<footer>` (top-level) | `contentinfo` |
| `<form>` (with name) | `form` |
| `<section>` (with label) | `region` |

Users can **jump between landmarks** using keyboard shortcuts (e.g., NVDA: `D` key).

> [!warning] Accessibility Impact
> Without semantic elements, screen reader users must listen to the **entire page linearly**. Landmark regions let them skip directly to nav, main content, or footer.

---

## Common Interview Questions

### Q: What's the difference between `<section>` and `<div>`?

**A:** `<section>` represents a **thematic grouping** of content, typically with a heading. It conveys meaning to browsers and assistive technologies. `<div>` is a generic container with **no semantic meaning** — it's used purely for styling or scripting. Screen readers announce `<section>` as a region but ignore `<div>`.

### Q: When should you use `<article>` vs `<section>`?

**A:** Use `<article>` for **self-contained content** that makes sense on its own (blog post, comment, product card, news story). Use `<section>` for **thematic grouping** within a page (chapters, tabs, different parts of a form). A good test: if the content could be syndicated via RSS and still make sense, it's an `<article>`.

### Q: What are landmark regions?

**A:** Landmark regions are areas of a page that represent distinct sections, identified by semantic HTML or ARIA roles. They allow assistive technology users to navigate quickly to different parts of the page. The main landmarks are: banner (`<header>`), navigation (`<nav>`), main (`<main>`), complementary (`<aside>`), contentinfo (`<footer>`), form, search, and region.

### Q: Why should we avoid div soup?

**A:** Div soup loses all meaning — the browser, search engines, and assistive technologies cannot determine the purpose of the content. This hurts SEO (search engines can't prioritize content), accessibility (screen readers can't provide landmarks), and maintainability (developers must decode class names to understand structure).

### Q: Can you nest `<article>` inside `<article>`?

**A:** Yes. A common example is a blog post (`<article>`) containing user comments (each also an `<article>`). The inner articles should be related to the outer one.

---

## Code Examples

### Full Page Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Semantic Page</title>
</head>
<body>
  <header>
    <h1>My Blog</h1>
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h2>Understanding Semantic HTML</h2>
        <time datetime="2026-02-09">February 9, 2026</time>
      </header>
      
      <section>
        <h3>Introduction</h3>
        <p>Semantic HTML uses meaningful elements...</p>
      </section>

      <section>
        <h3>Benefits</h3>
        <p>It improves SEO and accessibility...</p>
      </section>

      <figure>
        <img src="diagram.png" alt="HTML element hierarchy">
        <figcaption>Figure 1: Semantic HTML element hierarchy</figcaption>
      </figure>

      <footer>
        <address>
          Written by <a href="mailto:author@example.com">Author</a>
        </address>
      </footer>
    </article>

    <article>
      <h2>Another Post</h2>
      <p>Content here...</p>
    </article>
  </main>

  <aside>
    <h2>Related Articles</h2>
    <ul>
      <li><a href="/post-1">Post 1</a></li>
    </ul>
  </aside>

  <footer>
    <p>&copy; 2026 My Blog. All rights reserved.</p>
    <nav aria-label="Footer navigation">
      <a href="/privacy">Privacy</a>
      <a href="/terms">Terms</a>
    </nav>
  </footer>
</body>
</html>
```

### Details / Summary (Collapsible)

```html
<details>
  <summary>Click to expand FAQ</summary>
  <p>This content is hidden until the user clicks the summary.</p>
</details>

<details open>
  <summary>This starts expanded</summary>
  <p>The <code>open</code> attribute makes it visible by default.</p>
</details>
```

### Time Element

```html
<p>Published on <time datetime="2026-02-09T14:30:00Z">Feb 9, 2026</time></p>
<p>The event lasts <time datetime="PT2H30M">2 hours and 30 minutes</time></p>
```

---

## Summary Cheat Sheet

| Wrong | Right | Why |
|---|---|---|
| `<div class="header">` | `<header>` | Conveys banner landmark |
| `<div class="nav">` | `<nav>` | Conveys navigation landmark |
| `<div onclick="...">` | `<button>` | Keyboard accessible, focusable |
| `<b>important</b>` | `<strong>important</strong>` | Semantic emphasis |
| `<i>term</i>` | `<em>term</em>` | Semantic stress emphasis |
| `<div class="article">` | `<article>` | Self-contained content |

> [!tip] Interview Takeaway
> Always show that you understand **why** semantic HTML matters — it's not just about "correct" elements, it's about **accessibility, SEO, and maintainability**.
