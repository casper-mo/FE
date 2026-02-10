# CSS Selectors

## Overview

CSS selectors define **which elements** a rule applies to. Mastering selectors means writing precise, maintainable CSS.

---

## Simple Selectors

```css
/* Type selector — matches element name */
p {
  color: #333;
}
h1 {
  font-size: 2rem;
}

/* Class selector — matches class attribute */
.card {
  background: white;
}
.active {
  color: blue;
}

/* ID selector — matches id attribute (avoid for styling) */
#main {
  max-width: 1200px;
}

/* Universal selector — matches everything */
* {
  box-sizing: border-box;
}

/* Attribute presence */
[disabled] {
  opacity: 0.5;
}
```

| Selector | Targets                  | Specificity |
| -------- | ------------------------ | ----------- |
| `div`    | All `<div>` elements     | 0,0,0,1     |
| `.card`  | Elements with class=card | 0,0,1,0     |
| `#main`  | Element with id=main     | 0,1,0,0     |
| `*`      | All elements             | 0,0,0,0     |

---

## Combinators

### Descendant ` ` (space)

Matches elements that are **anywhere inside** the ancestor.

```css
/* Any <a> inside .nav, at any depth */
.nav a {
  color: white;
  text-decoration: none;
}
```

### Child `>`

Matches only **direct children**.

```css
/* Only direct <li> children of .menu */
.menu > li {
  list-style: none;
  display: inline-block;
}

/* Does NOT match <li> nested deeper (e.g., sub-menus) */
```

### Adjacent Sibling `+`

Matches the **immediately next** sibling.

```css
/* Paragraph right after an h2 */
h2 + p {
  font-size: 1.1rem;
  color: #555;
}

/* Label right after a checked checkbox */
input:checked + label {
  font-weight: bold;
}
```

### General Sibling `~`

Matches **all following** siblings.

```css
/* All paragraphs after an h2 (same parent level) */
h2 ~ p {
  margin-left: 16px;
}

/* Reveal content when checkbox is checked */
#toggle:checked ~ .content {
  display: block;
}
```

### Combinator Comparison

| Combinator | Symbol | Matches                  | Example      |
| ---------- | ------ | ------------------------ | ------------ |
| Descendant | ` `    | Any nested element       | `.nav a`     |
| Child      | `>`    | Direct child only        | `.menu > li` |
| Adjacent   | `+`    | Immediately next sibling | `h2 + p`     |
| General    | `~`    | All following siblings   | `h2 ~ p`     |

---

## Attribute Selectors

```css
/* Has the attribute */
[href] {
  color: blue;
}

/* Exact match */
[type="email"] {
  border-color: blue;
}

/* Starts with (prefix) */
[href^="https"] {
  color: green;
} /* https://... */
[class^="btn-"] {
  cursor: pointer;
} /* btn-primary, btn-large */

/* Ends with (suffix) */
[href$=".pdf"] {
  color: red;
} /* Links to PDFs */
[src$=".svg"] {
  width: 24px;
}

/* Contains */
[class*="card"] {
  border-radius: 8px;
} /* card, card-title, my-card */

/* Space-separated word */
[class~="active"] {
  font-weight: bold;
}

/* Exact or prefix with hyphen (language codes) */
[lang|="en"] {
  quotes: '"' '"';
} /* en, en-US, en-GB */

/* Case-insensitive flag */
[href$=".PDF" i] {
  color: red;
} /* .pdf, .PDF, .Pdf */
```

### Practical Attribute Selectors

```css
/* External links */
a[href^="http"]:not([href*="mysite.com"])::after {
  content: " ↗";
  font-size: 0.8em;
}

/* File type icons */
a[href$=".pdf"]::before {
  content: "📄 ";
}
a[href$=".zip"]::before {
  content: "📦 ";
}
a[href$=".mp4"]::before {
  content: "🎬 ";
}

/* Required fields */
input[required] {
  border-left: 3px solid red;
}

/* Specific input types */
input[type="number"] {
  text-align: right;
}
```

---

## Functional Pseudo-Classes

### `:is()` — Matches Any in List

Reduces repetition by grouping selectors. Takes the **highest specificity** from its arguments.

```css
/* Without :is() — verbose */
header a:hover,
nav a:hover,
aside a:hover,
footer a:hover {
  color: blue;
}

/* With :is() — concise */
:is(header, nav, aside, footer) a:hover {
  color: blue;
}

/* Works with complex selectors too */
:is(.card, .panel, .widget) :is(h1, h2, h3) {
  margin-top: 0;
}
```

### `:where()` — Same as :is() but 0 Specificity

```css
/* Zero specificity — great for defaults/resets */
:where(ul, ol) {
  padding-left: 1.5em;
}

:where(.card, .panel) :where(h1, h2, h3) {
  font-weight: 600;
}

/* Easy to override without specificity wars */
.sidebar ul {
  padding-left: 0; /* Wins over :where() easily */
}
```

| Feature       | `:is()`                  | `:where()`              |
| ------------- | ------------------------ | ----------------------- |
| Functionality | Matches any in list      | Matches any in list     |
| Specificity   | Highest of its arguments | Always 0                |
| Use case      | Grouping selectors       | Default/baseline styles |

### `:not()` — Negation

```css
/* Everything except .special */
p:not(.special) {
  color: #333;
}

/* Inputs that aren't disabled */
input:not(:disabled) {
  cursor: pointer;
}

/* Multiple negations */
li:not(:first-child):not(:last-child) {
  border-bottom: 1px solid #eee;
}

/* Negation with complex selectors */
.item:not(.hidden, .archived) {
  display: block;
}

/* All direct children except images */
.container > :not(img) {
  padding: 16px;
}
```

### `:has()` — Parent/Relational Selector

The **most powerful** selector in modern CSS. Selects an element **based on its descendants or siblings**.

```css
/* Card that contains an image */
.card:has(img) {
  padding-top: 0;
  overflow: hidden;
}

/* Card that does NOT contain an image */
.card:not(:has(img)) {
  padding: 24px;
}

/* Form that has invalid inputs */
form:has(:invalid) {
  border: 2px solid red;
}

/* Label whose next sibling input is focused */
label:has(+ input:focus) {
  color: blue;
  font-weight: bold;
}

/* Figure with figcaption gets different styling */
figure:has(figcaption) {
  padding: 16px;
  background: #f8f9fa;
}

/* Adjust grid based on child count */
.grid:has(> :nth-child(4)) {
  grid-template-columns: repeat(2, 1fr); /* 4+ items: 2 columns */
}

.grid:has(> :nth-child(7)) {
  grid-template-columns: repeat(3, 1fr); /* 7+ items: 3 columns */
}

/* Dark mode toggle without JavaScript */
html:has(#dark-toggle:checked) {
  --bg: #1a1a2e;
  --text: #eee;
}

/* Style empty containers */
.container:has(> :first-child:last-child) {
  /* Only one child */
}

/* Nav item with dropdown */
.nav-item:has(.dropdown) {
  position: relative;
}

.nav-item:has(.dropdown):hover .dropdown {
  display: block;
}
```

> [!tip] `:has()` is a Game-Changer
> Before `:has()`, CSS could only select downward (parent → child). Now:
>
> - Select parents based on children
> - Select siblings based on other siblings
> - Create responsive layouts based on content
> - Build interactive components without JS

---

## Compound and Complex Selectors

```css
/* Compound: multiple conditions on same element */
input.required[type="text"]:focus {
  /* <input> with class "required", type="text", and focused */
}

/* Complex: combinators between compound selectors */
.sidebar > .nav-list li.active > a:hover {
  /* Specific path through the DOM */
}

/* Prefer simpler selectors */
.nav-link.active:hover {
  /* Clean, low specificity */
}
```

---

## Selector Performance

| Selector Type      | Performance | Notes                                              |
| ------------------ | ----------- | -------------------------------------------------- |
| ID `#id`           | Fastest     | Unique lookup                                      |
| Class `.class`     | Very fast   | Standard for styling                               |
| Type `div`         | Fast        | Less specific                                      |
| Universal `*`      | Fast        | Rarely a bottleneck                                |
| Attribute `[attr]` | Moderate    | String matching                                    |
| Descendant ` `     | Moderate    | Must traverse ancestors                            |
| `:has()`           | Slower      | Evaluates descendants (but still fast in practice) |

> [!note] Selector Performance
> Modern browsers optimize selectors very well. Performance differences are negligible for most sites. Focus on **maintainability** over micro-optimization. The main rule: avoid extremely deep descendant selectors like `body div div ul li a span`.

---

## Practical Selector Patterns

### Lobotomized Owl `* + *`

```css
/* Spacing between adjacent siblings — "everything after the first" */
.stack > * + * {
  margin-top: 1rem;
}
/* First child: no top margin. All others: 1rem top margin. */
```

### Quantity Queries with `:nth-child`

```css
/* Style when there are 3+ items */
li:first-child:nth-last-child(n + 3),
li:first-child:nth-last-child(n + 3) ~ li {
  font-size: 0.875rem;
}
```

### Striped Table Rows

```css
tbody tr:nth-child(odd) {
  background: #f8fafc;
}

tbody tr:hover {
  background: #e2e8f0;
}
```

### Last Child Without Border

```css
.list-item:not(:last-child) {
  border-bottom: 1px solid #e2e8f0;
}
/* Or equivalently */
.list-item + .list-item {
  border-top: 1px solid #e2e8f0;
}
```

---

## Interview Q&A

### Q1: What is the `:has()` selector?

> **A:** `:has()` is a relational pseudo-class that selects an element based on its **descendants or following siblings**. It's often called the "parent selector" because it lets CSS style a parent based on its children — something previously impossible. Example: `.card:has(img)` selects cards containing images.

### Q2: What is the difference between `:is()` and `:where()`?

> **A:** Both match any selector in their argument list and serve the same functional purpose. The difference is **specificity**: `:is()` takes the highest specificity from its arguments, `:where()` always has **0 specificity**. Use `:where()` for easily overridable base styles, `:is()` for general grouping.

### Q3: What is the difference between `>` and ` ` (space) combinators?

> **A:** The space (descendant combinator) matches elements at **any nesting depth**. The `>` (child combinator) matches only **direct children**. `.nav a` matches any `<a>` anywhere inside `.nav`. `.nav > a` only matches `<a>` elements that are immediate children of `.nav`.

### Q4: How do attribute selectors work?

> **A:** Attribute selectors match elements based on their attributes. `[href]` matches elements with an `href` attribute. `[href^="https"]` matches if the value **starts with** "https". `[href$=".pdf"]` matches if it **ends with** ".pdf". `[href*="search"]` matches if it **contains** "search". Add `i` for case-insensitive: `[type="email" i]`.

### Q5: What is the "lobotomized owl" selector?

> **A:** `* + *` selects every element that has a preceding sibling. Used as `.stack > * + *` with `margin-top`, it adds spacing between all children except the first — a clean way to create consistent vertical rhythm without `:first-child` or `:last-child` exceptions.

### Q6: Which selectors have zero specificity?

> **A:** The universal selector `*`, combinators (`>`, `+`, `~`, ` `), and `:where()`. These add **no specificity** to a rule. `:where(#id, .class)` is still 0 specificity, which makes it ideal for overridable defaults.

---

## Key Takeaways

> [!note] Selector Cheat Sheet
>
> - Prefer classes over IDs for styling
> - Use combinators wisely: `>` is safer than descendant (space)
> - `:has()` = CSS parent selector — eliminates need for JS in many cases
> - `:where()` for zero-specificity defaults, `:is()` for grouping with specificity
> - `:not()` accepts complex selectors: `.item:not(.hidden, .archived)`
> - Attribute selectors are powerful for external links, file types, input types
> - Keep selectors **short and flat** — avoid deep nesting
