# BEM Methodology

## What is BEM?

BEM stands for **Block, Element, Modifier** — a naming convention for CSS classes that makes code readable, maintainable, and free from specificity wars.

```
block__element--modifier
  │       │        │
  │       │        └── Variation or state
  │       └── Child part that depends on the block
  └── Standalone, meaningful component
```

---

## The Three Parts

### Block

A standalone, reusable component. It's meaningful on its own.

```css
/* Blocks */
.card {
}
.navbar {
}
.button {
}
.search-form {
}
.modal {
}
```

### Element

A child part that is semantically tied to its block. Uses `__` (double underscore).

```css
/* Elements belong to a block */
.card__title {
}
.card__body {
}
.card__image {
}
.card__footer {
}

.navbar__logo {
}
.navbar__links {
}
.navbar__item {
}
```

### Modifier

A variation or state of a block or element. Uses `--` (double hyphen).

```css
/* Block modifiers */
.card--featured {
}
.card--compact {
}
.button--primary {
}
.button--disabled {
}

/* Element modifiers */
.card__title--large {
}
.navbar__item--active {
}
```

---

## Complete Example

```html
<article class="card card--featured">
  <div class="card__image">
    <img src="photo.jpg" alt="Featured Article" />
  </div>
  <div class="card__body">
    <h3 class="card__title card__title--large">Article Title</h3>
    <p class="card__text">Article description text...</p>
    <div class="card__meta">
      <span class="card__author">John Doe</span>
      <span class="card__date">Feb 9, 2026</span>
    </div>
  </div>
  <div class="card__footer">
    <button class="button button--primary">Read More</button>
    <button class="button button--outline">Save</button>
  </div>
</article>
```

```css
/* Block */
.card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
}

/* Block modifier */
.card--featured {
  border: 2px solid #3b82f6;
  box-shadow: 0 4px 16px rgba(59, 130, 246, 0.2);
}

.card--compact {
  flex-direction: row;
}

.card--compact .card__image {
  width: 120px;
  flex-shrink: 0;
}

/* Elements */
.card__image {
  width: 100%;
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.card__image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card__body {
  padding: 20px;
  flex: 1;
}

.card__title {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0 0 8px;
  color: #1a202c;
}

/* Element modifier */
.card__title--large {
  font-size: 1.5rem;
}

.card__text {
  color: #718096;
  line-height: 1.6;
  margin: 0 0 16px;
}

.card__meta {
  display: flex;
  gap: 16px;
  font-size: 0.875rem;
  color: #a0aec0;
}

.card__footer {
  padding: 16px 20px;
  border-top: 1px solid #e2e8f0;
  display: flex;
  gap: 8px;
}

/* Button block */
.button {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s;
}

.button--primary {
  background: #3b82f6;
  color: white;
}

.button--primary:hover {
  background: #2563eb;
}

.button--outline {
  background: transparent;
  border: 1px solid #e2e8f0;
  color: #4a5568;
}

.button--outline:hover {
  background: #f7fafc;
}
```

---

## BEM Rules

| Rule                              | Example                             | Why                            |
| --------------------------------- | ----------------------------------- | ------------------------------ |
| No nesting elements in elements   | ❌ `.card__body__title`             | Keep it flat                   |
| No standalone elements            | ❌ `.card__title` without `.card`   | Elements depend on their block |
| Modifiers need the base class too | ✅ `class="button button--primary"` | Base styles + modification     |
| Avoid tag selectors with BEM      | ❌ `div.card`                       | Keep specificity flat          |
| Use single class selectors        | ✅ `.card__title { }`               | Specificity stays at 0,0,1,0   |

> [!warning] Common Mistakes
>
> ```html
> <!-- ❌ WRONG: Element nesting (card__body__title) -->
> <h3 class="card__body__title">Title</h3>
>
> <!-- ✅ RIGHT: Flatten — element belongs to the block -->
> <h3 class="card__title">Title</h3>
>
> <!-- ❌ WRONG: Modifier without base class -->
> <button class="button--primary">Click</button>
>
> <!-- ✅ RIGHT: Include base class -->
> <button class="button button--primary">Click</button>
> ```

---

## Benefits of BEM

| Benefit                 | Explanation                                        |
| ----------------------- | -------------------------------------------------- |
| **Readability**         | `.search-form__input--focused` is self-documenting |
| **No specificity wars** | All selectors are single class (0,0,1,0)           |
| **Modularity**          | Blocks are independent, reusable components        |
| **Predictability**      | Easy to see what CSS applies to what HTML          |
| **Maintainability**     | Changing a block doesn't break other blocks        |
| **Grep-friendly**       | Search for `.card__title` finds all related code   |

---

## BEM vs CSS Modules vs Tailwind

| Feature            | BEM                      | CSS Modules                | Tailwind CSS           |
| ------------------ | ------------------------ | -------------------------- | ---------------------- |
| Naming             | Manual convention        | Auto-generated hash        | Utility classes        |
| Scoping            | By convention            | By build tool              | Global utilities       |
| Specificity        | Flat (0,0,1,0)           | Flat (0,0,1,0)             | Flat (0,0,1,0)         |
| Readability        | Self-documenting classes | Meaningless class names    | Verbose in HTML        |
| Build tool needed? | No                       | Yes (webpack/vite)         | Yes (PostCSS)          |
| File organization  | One CSS file per block   | Co-located with components | No separate CSS        |
| Team adoption      | Convention-based         | Enforced by tooling        | Different mental model |

### BEM

```html
<button class="button button--primary button--large">Submit</button>
```

### CSS Modules

```jsx
import styles from "./Button.module.css";
<button className={`${styles.button} ${styles.primary} ${styles.large}`}>
  Submit
</button>;
```

### Tailwind

```html
<button
  class="bg-blue-500 text-white px-6 py-3 rounded-lg text-lg hover:bg-blue-600"
>
  Submit
</button>
```

---

## BEM with Sass/SCSS

```scss
.card {
  background: white;
  border-radius: 12px;

  &__title {
    font-size: 1.25rem;
    font-weight: 600;

    &--large {
      font-size: 1.5rem;
    }
  }

  &__body {
    padding: 20px;
  }

  &--featured {
    border: 2px solid blue;
  }
}

// Compiles to:
// .card { }
// .card__title { }
// .card__title--large { }
// .card__body { }
// .card--featured { }
```

> [!tip] Sass `&` Makes BEM Easy
> The `&` parent selector generates BEM class names automatically. This keeps your source organized while producing flat CSS selectors.

---

## More Component Examples

### Navigation

```css
.nav {
  display: flex;
  align-items: center;
  padding: 0 24px;
  height: 64px;
  background: white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.nav__logo {
  flex-shrink: 0;
}

.nav__list {
  display: flex;
  gap: 8px;
  list-style: none;
  margin: 0 0 0 32px;
  padding: 0;
}

.nav__item {
}

.nav__link {
  padding: 8px 16px;
  text-decoration: none;
  color: #4a5568;
  border-radius: 6px;
  transition: background 0.2s;
}

.nav__link:hover {
  background: #f7fafc;
}

.nav__link--active {
  color: #3b82f6;
  font-weight: 600;
}

.nav__actions {
  margin-left: auto;
}
```

### Form

```css
.form {
}

.form__group {
  margin-bottom: 20px;
}

.form__label {
  display: block;
  margin-bottom: 4px;
  font-weight: 500;
  font-size: 0.875rem;
  color: #374151;
}

.form__input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

.form__input:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
}

.form__input--error {
  border-color: #ef4444;
}

.form__error {
  color: #ef4444;
  font-size: 0.75rem;
  margin-top: 4px;
}

.form__submit {
  margin-top: 24px;
}
```

---

## Interview Q&A

### Q1: What is BEM and why use it?

> **A:** BEM (Block, Element, Modifier) is a CSS naming convention. Block = standalone component (`.card`), Element = child dependent on block (`.card__title`), Modifier = variation (`.card--featured`). It prevents specificity conflicts (all selectors are single class), makes HTML self-documenting, and keeps CSS modular and maintainable.

### Q2: Why use `card__title` instead of `.card .title`?

> **A:** `.card .title` creates a descendant combinator with higher specificity (0,0,2,0 vs 0,0,1,0). It also risks unintended matches — any `.title` inside `.card` gets styled. `.card__title` is explicit, flat, and won't conflict with other components' `.title` classes.

### Q3: Can you nest BEM elements like `card__body__title`?

> **A:** No. BEM elements should be flat, always belonging directly to the block. `card__body__title` should just be `card__title`. The HTML can be nested, but the BEM class names stay flat. This keeps selectors simple and avoids brittle nesting dependencies.

### Q4: How does BEM compare to utility-first CSS (Tailwind)?

> **A:** BEM is semantic (`.button--primary`), Tailwind is functional (`bg-blue-500 text-white px-4`). BEM keeps HTML clean but requires naming decisions and separate CSS files. Tailwind puts styles in markup but avoids naming entirely. BEM is better for large teams needing readable code; Tailwind is faster for prototyping and consistent design tokens.

### Q5: Does a modifier need the base class?

> **A:** Yes. Always include the base class: `class="button button--primary"`. The base class provides default styles, the modifier overrides specifics. Without the base class, the modifier lacks the foundation styles.

---

## Key Takeaways

> [!note] BEM Quick Rules
>
> - Block: `.block` — standalone component
> - Element: `.block__element` — dependent child (double underscore)
> - Modifier: `.block--modifier` — variation (double hyphen)
> - Never nest elements: ❌ `.block__el1__el2` → ✅ `.block__el2`
> - Always include base class with modifier: `class="btn btn--primary"`
> - All selectors stay at specificity 0,0,1,0 — no conflicts
> - Pairs well with Sass `&` for organization
