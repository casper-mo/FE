# CSS Specificity, Cascade & Inheritance

## What is Specificity?

Specificity is the algorithm browsers use to determine **which CSS rule wins** when multiple rules target the same element. It's a weight system — higher specificity overrides lower.

---

## Specificity Hierarchy

From **highest** to **lowest** priority:

| Level | Selector Type                       | Example                      | Weight      |
| ----- | ----------------------------------- | ---------------------------- | ----------- |
| 0     | Inline styles                       | `style="color: red"`         | `1,0,0,0`  |
| 1     | ID selectors                        | `#header`                    | `0,1,0,0`  |
| 2     | Classes, attributes, pseudo-classes | `.nav`, `[type]`, `:hover`   | `0,0,1,0`  |
| 3     | Elements, pseudo-elements           | `div`, `::before`            | `0,0,0,1`  |
| —     | Universal `*`, combinators, `:where()` | `*`, `>`, `+`, `~`       | `0,0,0,0`  |

> [!tip] Memory Aid
> Think of specificity as a 4-digit number: `(inline, IDs, classes, elements)`. Higher number wins. These digits **never** carry over — 11 classes still lose to 1 ID.

---

## Specificity Calculation (0,0,0,0 Notation)

```
Selector                              | Specificity
--------------------------------------|-------------
*                                     | 0,0,0,0
li                                    | 0,0,0,1
ul li                                 | 0,0,0,2
ul > li                               | 0,0,0,2
h1 + p                                | 0,0,0,2
.active                               | 0,0,1,0
li.active                             | 0,0,1,1
ul li.active                          | 0,0,1,2
#main                                 | 0,1,0,0
#main .content                        | 0,1,1,0
#main .content p                      | 0,1,1,1
div#main .content[data-x] p:hover     | 0,1,2,2
style="..."                           | 1,0,0,0
```

### Calculation Examples

```css
/* Specificity: 0,0,1,1 (1 class + 1 element) */
p.intro { color: blue; }

/* Specificity: 0,1,0,1 (1 ID + 1 element) */
#content p { color: red; }

/* Specificity: 0,1,1,1 (1 ID + 1 class + 1 element) */
#content p.intro { color: green; }

/* Winner for <p class="intro"> inside #content: GREEN (highest specificity) */
```

---

## The Cascade

When multiple rules target the same element, the cascade resolves conflicts in this order:

### Cascade Order (highest to lowest)

1. **Origin & Importance**
   - User agent `!important`
   - User `!important`
   - Author `!important`
   - CSS animations (`@keyframes`)
   - Author normal
   - User normal
   - User agent (browser defaults)

2. **Specificity** — higher specificity wins

3. **Source Order** — last rule wins (when specificity is equal)

```css
/* Both have specificity 0,0,1,0 — source order decides */
.title { color: blue; }
.title { color: red; }  /* ✅ Winner — comes last */
```

---

## `!important`

```css
.title {
  color: red !important; /* Overrides almost everything */
}

#header .title {
  color: blue; /* Loses to !important despite higher specificity */
}
```

> [!warning] Avoid `!important`
> - Creates unmaintainable CSS — the only way to override `!important` is another `!important` with higher specificity
> - Acceptable uses: utility classes (e.g., `.hidden { display: none !important; }`), overriding third-party library styles
> - Never use it as a "fix" for specificity problems — fix the selector instead

### `!important` Override Hierarchy

```css
/* In order of increasing power: */
.text { color: blue; }                    /* Normal rule */
#id .text { color: green; }               /* Higher specificity */
.text { color: red !important; }          /* !important beats higher specificity */
#id .text { color: purple !important; }   /* !important + higher specificity wins */
/* inline style !important > all author !important */
```

---

## Inheritance

Some CSS properties are **inherited** by child elements from their parents. Others are not.

### Inherited Properties (Common)

| Inherited ✅                  | NOT Inherited ❌               |
| ----------------------------- | ------------------------------ |
| `color`                       | `margin`                       |
| `font-family`, `font-size`    | `padding`                      |
| `font-weight`, `font-style`   | `border`                       |
| `line-height`                 | `width`, `height`              |
| `letter-spacing`              | `background`                   |
| `text-align`                  | `display`                      |
| `visibility`                  | `position`                     |
| `cursor`                      | `overflow`                     |
| `list-style`                  | `box-sizing`                   |

### Inheritance Keywords

```css
.child {
  color: inherit;   /* Force inherit from parent */
  color: initial;   /* Reset to CSS specification default (often black) */
  color: unset;     /* inherit if inheritable, initial if not */
  color: revert;    /* Reset to browser default stylesheet value */
}
```

```css
/* Practical example: reset all properties */
.reset {
  all: unset; /* Resets ALL properties to inherited or initial */
}

/* Reset only to browser defaults */
.revert-all {
  all: revert;
}
```

> [!note] `unset` vs `revert`
> - `unset` → acts like `inherit` for inherited properties, `initial` for non-inherited
> - `revert` → rolls back to the **browser default** stylesheet (more useful in practice)
> - Example: `display: unset` on a `<div>` gives `inline` (initial), but `display: revert` gives `block` (browser default for div)

---

## `:is()` and `:where()` Specificity

### `:is()` — Takes Highest Specificity of Its Arguments

```css
/* Specificity = that of the most specific argument */
:is(#header, .nav, ul) a {
  /* Specificity of this = 0,1,0,1 (ID #header is highest in the list) */
  color: blue;
}

/* Equivalent specificity to: */
#header a { color: blue; }
```

### `:where()` — Always 0 Specificity

```css
/* Specificity = 0,0,0,0 for the :where() part */
:where(#header, .nav, ul) a {
  /* Specificity = 0,0,0,1 (only the 'a' counts) */
  color: blue;
}
```

> [!tip] When to Use Each
> - `:is()` — grouping selectors for convenience while keeping specificity
> - `:where()` — creating **easily overridable** base styles (great for CSS resets/libraries)

```css
/* Library styles using :where() — easy to override */
:where(.btn) {
  padding: 8px 16px;
  border-radius: 4px;
}

/* User can override with just a class — no specificity fight */
.btn {
  padding: 12px 24px; /* Wins! :where() has 0 specificity */
}
```

---

## Interview Q&A

### Q1: How is CSS specificity calculated?

> **A:** Specificity is calculated as a 4-part value `(inline, IDs, classes, elements)`. Inline styles score `1,0,0,0`. Each ID adds to the second digit, each class/attribute/pseudo-class to the third, each element/pseudo-element to the fourth. Digits don't overflow — 100 classes never beat 1 ID. When specificity ties, source order (last rule) wins.

### Q2: What specificity does `div#main .content p:hover` have?

> **A:** Break it down:
> - `div` → element: +1
> - `#main` → ID: +1
> - `.content` → class: +1
> - `p` → element: +1
> - `:hover` → pseudo-class: +1
> - **Result: `0, 1, 2, 2`**

### Q3: Given these rules, what color is the paragraph?

```css
#content p { color: red; }          /* 0,1,0,1 */
.main .intro { color: blue; }       /* 0,0,2,0 */
p.intro { color: green; }           /* 0,0,1,1 */
```

> **A:** For `<p class="intro">` inside `<div id="content" class="main">`, the answer is **red**, because `0,1,0,1` > `0,0,2,0` > `0,0,1,1`. IDs always beat classes, no matter how many.

### Q4: What is the cascade and how does it resolve conflicts?

> **A:** The cascade is the algorithm that resolves conflicting CSS rules. It checks: (1) **Origin and importance** — `!important` rules beat normal rules; (2) **Specificity** — more specific selectors win; (3) **Source order** — when everything else is equal, the last declared rule wins.

### Q5: Which properties are inherited by default?

> **A:** Mostly text-related properties: `color`, `font-*`, `line-height`, `text-align`, `letter-spacing`, `visibility`, `cursor`, `list-style`. Layout properties like `margin`, `padding`, `border`, `display`, `width`, `height` are **not** inherited.

### Q6: What is the difference between `unset` and `revert`?

> **A:** `unset` behaves like `inherit` for inherited properties and `initial` for non-inherited. `revert` rolls back to the **browser's default stylesheet** value. For a `<div>`, `display: unset` gives `inline` (the initial value of display), while `display: revert` gives `block` (the browser default for divs).

### Q7: What is the specificity of `:where()` and why is it useful?

> **A:** `:where()` always contributes **0 specificity** regardless of its contents. It's useful for CSS libraries and resets because the styles are easily overridable by consumers without specificity wars. `:is()` works the same way functionally but takes the **highest** specificity from its arguments.

---

## Key Takeaways

> [!note] Specificity Cheat Sheet
> - **Don't use `!important`** — fix the selector instead
> - **Don't use IDs for styling** — classes are sufficient and composable
> - Use `:where()` for base/library styles to keep specificity low
> - Use `:is()` to group selectors conveniently
> - When in doubt, inspect with DevTools → "Computed" shows which rule won and why
> - Keep selectors **flat** and **low specificity** for maintainability
