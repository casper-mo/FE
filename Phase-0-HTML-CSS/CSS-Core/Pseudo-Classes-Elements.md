# Pseudo-Classes and Pseudo-Elements

## What's the Difference?

| Feature           | Pseudo-Class            | Pseudo-Element         |
| ----------------- | ----------------------- | ---------------------- |
| Syntax            | Single colon `:`        | Double colon `::`      |
| Targets           | **State** of an element | **Part** of an element |
| Example           | `:hover`, `:focus`      | `::before`, `::after`  |
| Creates new node? | No                      | Yes (virtual)          |
| Multiple per elem | Yes                     | One of each type       |

> [!tip] Easy Memory
> **Pseudo-class** = "what state is the element in?" (hovering, focused, first child)
> **Pseudo-element** = "target a specific part of the element" (first line, generated content)

---

## Pseudo-Classes

### User-Action Pseudo-Classes

```css
/* Mouse hover */
a:hover {
  color: blue;
  text-decoration: underline;
}

/* During click/tap (active state) */
button:active {
  transform: scale(0.98);
}

/* Element has keyboard or mouse focus */
input:focus {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}

/* Keyboard focus only (not mouse click) — better for accessibility */
button:focus-visible {
  outline: 3px solid #3b82f6;
  outline-offset: 2px;
}

/* Parent or any child has focus */
.form-group:focus-within {
  border-color: blue;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.3);
}

/* Visited links */
a:visited {
  color: purple;
  /* Security restriction: only color, background-color, border-color allowed */
}
```

> [!note] `:focus` vs `:focus-visible`
>
> - `:focus` fires on ANY focus method (keyboard, mouse click, programmatic)
> - `:focus-visible` fires only when the browser determines focus should be **visible** (usually keyboard navigation)
> - Best practice: use `:focus-visible` for outlines, `:focus` for input field styles

### Structural Pseudo-Classes

```css
/* First and last */
li:first-child {
  font-weight: bold;
}
li:last-child {
  border-bottom: none;
}

/* Nth patterns */
tr:nth-child(odd) {
  background: #f9f9f9;
}
tr:nth-child(even) {
  background: white;
}
tr:nth-child(3) {
  /* Exactly the 3rd */
}
tr:nth-child(3n) {
  /* Every 3rd: 3, 6, 9... */
}
tr:nth-child(3n + 1) {
  /* 1, 4, 7, 10... */
}
tr:nth-child(-n + 3) {
  /* First 3 items only */
}

/* nth-of-type — counts only elements of the same type */
p:nth-of-type(2) {
  /* 2nd <p>, ignoring other elements */
}
p:first-of-type {
  font-size: 1.2em;
}
p:last-of-type {
  margin-bottom: 0;
}

/* Only child — element has no siblings */
.icon:only-child {
  margin: 0 auto;
}
```

**`nth-child` vs `nth-of-type`:**

```html
<div>
  <h2>Title</h2>
  <p>First paragraph</p>
  <!-- p:nth-child(2) AND p:nth-of-type(1) -->
  <p>Second paragraph</p>
  <!-- p:nth-child(3) AND p:nth-of-type(2) -->
</div>
```

| Selector          | Counts                                 |
| ----------------- | -------------------------------------- |
| `:nth-child(n)`   | All siblings regardless of type        |
| `:nth-of-type(n)` | Only siblings of the same element type |

### Form State Pseudo-Classes

```css
/* Enabled/disabled */
input:enabled {
  background: white;
}
input:disabled {
  background: #eee;
  opacity: 0.6;
  cursor: not-allowed;
}

/* Checked state (checkboxes, radios) */
input:checked {
  accent-color: blue;
}
input:checked + label {
  font-weight: bold;
}

/* Required/optional */
input:required {
  border-left: 3px solid red;
}
input:optional {
  border-left: 3px solid #ccc;
}

/* Validation states */
input:valid {
  border-color: green;
}
input:invalid {
  border-color: red;
}
input:invalid:focus {
  box-shadow: 0 0 0 3px rgba(255, 0, 0, 0.2);
}

/* Placeholder shown (input is empty) */
input:placeholder-shown {
  border-style: dashed;
}
input:not(:placeholder-shown) {
  /* Input has a value typed in */
  border-color: green;
}

/* Read-only */
input:read-only {
  background: #f5f5f5;
}
```

### Functional Pseudo-Classes

#### `:is()` — Matches Any in List

```css
/* Without :is() — repetitive */
header a:hover,
nav a:hover,
footer a:hover {
  color: blue;
}

/* With :is() — concise */
:is(header, nav, footer) a:hover {
  color: blue;
}
```

> [!warning] `:is()` Specificity
> Takes the **highest** specificity from its argument list. `:is(#id, .class)` has ID-level specificity.

#### `:where()` — Same as :is() but 0 Specificity

```css
/* Zero specificity — easily overridable */
:where(header, nav, footer) a {
  color: gray;
}

/* This overrides the above despite lower specificity selector */
a {
  color: blue;
}
```

#### `:not()` — Negation

```css
/* All inputs except disabled ones */
input:not(:disabled) {
  cursor: pointer;
}

/* All list items except the last */
li:not(:last-child) {
  border-bottom: 1px solid #eee;
}

/* Multiple negations */
button:not(.primary):not(.secondary) {
  background: gray;
}
```

#### `:has()` — Parent/Relational Selector (Game-Changer)

```css
/* Style a card that contains an image */
.card:has(img) {
  padding-top: 0;
}

/* Style a label when its input is focused */
label:has(+ input:focus) {
  color: blue;
}

/* Style form when any input is invalid */
form:has(:invalid) {
  border: 2px solid red;
}

/* Sidebar layout only when sidebar exists */
.page:has(.sidebar) .main {
  max-width: 70%;
}

/* Style parent of empty state */
.list:has(:not(*)) {
  display: none;
}

/* Dark mode without JS */
html:has(#dark-mode:checked) {
  --bg: #1a1a2e;
  --text: #e0e0e0;
}
```

> [!tip] `:has()` Is Revolutionary
> Before `:has()`, CSS could never style a **parent** based on its children. Now you can:
>
> - Style a form based on validation state of its inputs
> - Change layouts based on presence/absence of elements
> - Create interactive styles without JavaScript

---

## Pseudo-Elements

### `::before` and `::after`

```css
/* REQUIRES content property — even if empty */
.quote::before {
  content: "\201C"; /* Opening curly quote " */
  font-size: 2em;
  color: #ccc;
}

.quote::after {
  content: "\201D"; /* Closing curly quote " */
}

/* Decorative element */
.section-title::after {
  content: "";
  display: block;
  width: 60px;
  height: 3px;
  background: #3b82f6;
  margin-top: 8px;
}

/* External link indicator */
a[href^="http"]::after {
  content: " ↗";
  font-size: 0.8em;
}

/* Required field asterisk */
.required::after {
  content: " *";
  color: red;
}

/* Counter */
.step::before {
  counter-increment: steps;
  content: counter(steps) ".";
  margin-right: 8px;
  font-weight: bold;
}
```

> [!warning] `::before`/`::after` Rules
>
> - **Must** have `content` property (even `content: ""` for decorative)
> - They are **inline** by default — set `display: block/inline-block` if needed
> - They become children of the element (inside the element's box)
> - They don't work on **replaced elements** (`<img>`, `<input>`, `<br>`)
> - Not in the DOM — screen readers may or may not announce them

### `::first-line` and `::first-letter`

```css
/* Drop cap effect */
.article p::first-letter {
  font-size: 3em;
  float: left;
  margin: 0 8px 0 0;
  line-height: 0.8;
  font-weight: bold;
  color: #333;
}

/* Style just the first line */
.article p::first-line {
  font-weight: bold;
  text-transform: uppercase;
}
```

### `::placeholder`

```css
input::placeholder {
  color: #999;
  font-style: italic;
  opacity: 1; /* Firefox sets lower opacity by default */
}
```

### `::selection`

```css
/* Custom text selection highlight */
::selection {
  background: #3b82f6;
  color: white;
}

/* Per-element */
.accent::selection {
  background: #f59e0b;
}
```

### `::marker`

```css
/* Style list bullets/numbers */
li::marker {
  color: #3b82f6;
  font-weight: bold;
  font-size: 1.2em;
}

/* Custom counter for ordered lists */
ol li::marker {
  content: counters(list-item, ".") " → ";
}
```

---

## Practical Patterns

### Custom Checkbox with Pseudo-Elements

```css
.checkbox {
  display: none;
}

.checkbox + label {
  position: relative;
  padding-left: 28px;
  cursor: pointer;
}

.checkbox + label::before {
  content: "";
  position: absolute;
  left: 0;
  top: 2px;
  width: 18px;
  height: 18px;
  border: 2px solid #ccc;
  border-radius: 3px;
  background: white;
}

.checkbox:checked + label::before {
  background: #3b82f6;
  border-color: #3b82f6;
}

.checkbox:checked + label::after {
  content: "✓";
  position: absolute;
  left: 4px;
  top: 0;
  color: white;
  font-size: 14px;
}
```

### Tooltip with Pseudo-Element

```css
[data-tooltip] {
  position: relative;
}

[data-tooltip]::after {
  content: attr(data-tooltip);
  position: absolute;
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%);
  background: #333;
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.2s;
}

[data-tooltip]:hover::after {
  opacity: 1;
}
```

---

## Interview Q&A

### Q1: What is the difference between a pseudo-class and a pseudo-element?

> **A:** A **pseudo-class** (`:hover`, `:focus`, `:nth-child`) selects elements based on their **state** or **position** — it doesn't create new content. A **pseudo-element** (`::before`, `::after`, `::first-line`) targets a **specific part** of an element or creates a virtual element. Syntax: single colon for classes, double colon for elements.

### Q2: Why does `::before` need the `content` property?

> **A:** `::before` and `::after` generate virtual elements that are **not in the DOM**. The `content` property is what makes them render. Without it, the pseudo-element doesn't exist. Even for purely decorative uses, you need `content: ""`.

### Q3: What is `:has()` and why is it important?

> **A:** `:has()` is a relational pseudo-class that lets you select an element based on its **descendants** or **siblings**. It's the "parent selector" CSS never had. Example: `.card:has(img)` selects cards containing images. It enables parent-based styling without JavaScript.

### Q4: What is `:focus-visible` and when should you use it?

> **A:** `:focus-visible` matches when the browser determines the focus ring should be **visible** — typically during keyboard navigation, not mouse clicks. Use it for outline styles so that keyboard users see focus indicators, but mouse users don't see distracting outlines on buttons.

### Q5: How does `nth-child` differ from `nth-of-type`?

> **A:** `:nth-child(n)` counts **all siblings** regardless of element type. `:nth-of-type(n)` counts only siblings of the **same element type**. In a container with `<h2>` then `<p>`, `p:nth-child(2)` matches (it's the 2nd child), but `p:nth-of-type(1)` also matches (it's the 1st `<p>`).

---

## Key Takeaways

> [!note] Quick Reference
>
> - Use `:focus-visible` over `:focus` for button/link outlines
> - `:has()` = parent selector, game-changer for CSS
> - `:where()` = `:is()` with 0 specificity — great for library/base styles
> - `::before`/`::after` always need `content` and don't work on `<img>`/`<input>`
> - `::marker` styles list bullets/numbers directly
> - `:nth-child(an+b)` formula: `a` = cycle size, `b` = offset
