# CSS Logical Properties for Internationalization

## Why Logical Properties?

Traditional CSS properties like `margin-left` and `padding-right` are tied to **physical directions** (left, right, top, bottom). This breaks when your app supports **RTL (right-to-left)** languages like Arabic or Hebrew.

**Logical properties** use **`inline`** (horizontal in LTR, but flips in RTL) and **`block`** (vertical) axes instead, automatically adapting to the writing direction.

```
LTR (English):
  inline-start = left       inline-end = right
  block-start  = top        block-end   = bottom

RTL (Arabic):
  inline-start = right      inline-end = left
  block-start  = top        block-end   = bottom
```

---

## Core Concept: Inline vs Block

| Axis | LTR Direction | RTL Direction | Description |
|------|---------------|---------------|-------------|
| **Inline** | Left → Right | Right → Left | The direction text flows |
| **Block** | Top → Bottom | Top → Bottom | The direction blocks stack |

> [!tip] Rule of Thumb
> - **Inline** = horizontal (in most languages)
> - **Block** = vertical
> - **Start** = where the axis begins
> - **End** = where the axis ends

---

## Full Mapping Table: Physical → Logical

### Margin

| Physical | Logical |
|----------|---------|
| `margin-top` | `margin-block-start` |
| `margin-bottom` | `margin-block-end` |
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `margin: 10px 20px` | `margin-block: 10px; margin-inline: 20px;` |

### Padding

| Physical | Logical |
|----------|---------|
| `padding-top` | `padding-block-start` |
| `padding-bottom` | `padding-block-end` |
| `padding-left` | `padding-inline-start` |
| `padding-right` | `padding-inline-end` |
| `padding: 10px 20px` | `padding-block: 10px; padding-inline: 20px;` |

### Border

| Physical | Logical |
|----------|---------|
| `border-top` | `border-block-start` |
| `border-bottom` | `border-block-end` |
| `border-left` | `border-inline-start` |
| `border-right` | `border-inline-end` |
| `border-top-left-radius` | `border-start-start-radius` |
| `border-top-right-radius` | `border-start-end-radius` |
| `border-bottom-left-radius` | `border-end-start-radius` |
| `border-bottom-right-radius` | `border-end-end-radius` |

### Sizing

| Physical | Logical |
|----------|---------|
| `width` | `inline-size` |
| `height` | `block-size` |
| `min-width` | `min-inline-size` |
| `max-width` | `max-inline-size` |
| `min-height` | `min-block-size` |
| `max-height` | `max-block-size` |

### Position (Inset)

| Physical | Logical |
|----------|---------|
| `top` | `inset-block-start` |
| `bottom` | `inset-block-end` |
| `left` | `inset-inline-start` |
| `right` | `inset-inline-end` |
| `top: 0; right: 0; bottom: 0; left: 0;` | `inset: 0;` |

### Text & Overflow

| Physical | Logical |
|----------|---------|
| `text-align: left` | `text-align: start` |
| `text-align: right` | `text-align: end` |
| `float: left` | `float: inline-start` |
| `float: right` | `float: inline-end` |
| `overflow-x` | `overflow-inline` |
| `overflow-y` | `overflow-block` |

---

## Code Examples

### Before (Physical) — Breaks in RTL

```css
.sidebar {
  width: 250px;
  padding-left: 16px;
  padding-right: 24px;
  margin-right: 32px;
  border-left: 3px solid #3b82f6;
  text-align: left;
}
```

### After (Logical) — Works in Both LTR and RTL

```css
.sidebar {
  inline-size: 250px;
  padding-inline-start: 16px;
  padding-inline-end: 24px;
  margin-inline-end: 32px;
  border-inline-start: 3px solid #3b82f6;
  text-align: start;
}
```

---

### Shorthand Properties

```css
/* Block shorthand: top and bottom */
.section {
  margin-block: 24px;         /* margin-top + margin-bottom */
  padding-block: 16px 32px;   /* top: 16px, bottom: 32px */
}

/* Inline shorthand: start and end */
.container {
  margin-inline: auto;       /* center horizontally */
  padding-inline: 24px;     /* left + right (LTR) */
}

/* Inset shorthand */
.overlay {
  position: absolute;
  inset: 0;                  /* top: 0, right: 0, bottom: 0, left: 0 */
}

.tooltip {
  position: absolute;
  inset-block-start: 100%;   /* below the parent */
  inset-inline-start: 0;     /* aligned with the start edge */
}
```

---

### Card Component Example

```css
.card {
  padding-block: 24px;
  padding-inline: 20px;
  border-radius: 8px;
  margin-block-end: 16px;
}

.card__icon {
  margin-inline-end: 12px;         /* space between icon and text */
  float: inline-start;             /* float to the start side */
}

.card__badge {
  position: absolute;
  inset-block-start: -8px;         /* top in LTR, top in RTL */
  inset-inline-end: -8px;          /* right in LTR, left in RTL */
}

.card__actions {
  margin-block-start: 16px;
  text-align: end;                 /* right in LTR, left in RTL */
  border-block-start: 1px solid #e5e7eb;
  padding-block-start: 16px;
}
```

---

### Navigation Example

```css
.nav {
  display: flex;
  gap: 24px;
  padding-inline: 16px;
}

.nav__item {
  padding-block: 8px;
  padding-inline: 12px;
  border-inline-start: 3px solid transparent;
}

.nav__item--active {
  border-inline-start-color: #3b82f6;
  background: #eff6ff;
}

.nav__icon {
  margin-inline-end: 8px;
}
```

With this CSS:
- **LTR**: Active border appears on the **left**, icon has margin on the **right**
- **RTL**: Active border appears on the **right**, icon has margin on the **left**
- **No extra CSS needed!**

---

## Setting Document Direction

```html
<!-- Entire page -->
<html lang="ar" dir="rtl">

<!-- Specific section -->
<blockquote dir="rtl" lang="ar">
  مرحبا بالعالم
</blockquote>
```

```css
/* Or via CSS */
:root[dir="rtl"] {
  direction: rtl;
}
```

> [!warning] Always Set `dir` in HTML
> Prefer the `dir` attribute on the HTML element rather than using CSS `direction`. This ensures assistive technologies and browser features (like text selection) work correctly.

---

## Browser Support

All logical properties have **excellent browser support** across Chrome, Firefox, Safari, and Edge (all modern versions). Safe to use in production today.

> [!tip] Stylelint Plugin
> Use `stylelint-use-logical` to lint your code and automatically suggest logical property replacements for physical ones.

---

## Key Takeaways

> [!tip] Summary
> - Use **logical properties** instead of physical ones for internationalization support.
> - `inline` = text flow direction (horizontal in most scripts), `block` = stacking direction (vertical).
> - `margin-inline-start` replaces `margin-left`, `padding-block` replaces `padding-top/bottom`.
> - Logical properties automatically **flip for RTL** — no separate RTL stylesheet needed.
> - Use shorthands like `margin-inline`, `padding-block`, and `inset` for cleaner code.
> - All modern browsers fully support logical properties — safe for production.
