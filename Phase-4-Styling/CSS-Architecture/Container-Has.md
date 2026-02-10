# CSS Container Queries & `:has()` Selector

## Container Queries

Container queries allow components to respond to the **size of their parent container** rather than the viewport. This enables truly **responsive components** that adapt to wherever they're placed.

### Why Container Queries?

With media queries, a card component in a sidebar and the same card in the main content area get the same styles at the same viewport width. Container queries fix this.

```
┌─ Viewport (1200px) ──────────────────────────┐
│ ┌─ Sidebar (300px) ─┐ ┌─ Main (900px) ──────┐│
│ │ Card → compact    │ │ Card → full layout   ││
│ │ layout            │ │ with image + text    ││
│ └───────────────────┘ └──────────────────────┘│
└───────────────────────────────────────────────┘
```

---

### Basic Syntax

#### Step 1: Define a Container

```css
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}

/* Shorthand */
.card-wrapper {
  container: card / inline-size;
}
```

| Property | Description |
|----------|-------------|
| `container-type: inline-size` | Track the container's **width** (inline axis) |
| `container-type: size` | Track both **width and height** |
| `container-type: normal` | Default — no containment |
| `container-name` | Name the container for targeted queries |

#### Step 2: Query the Container

```css
/* Default: compact layout */
.card {
  display: flex;
  flex-direction: column;
  padding: 16px;
}

.card__image {
  width: 100%;
  aspect-ratio: 16 / 9;
}

/* When container is 500px or wider */
@container card (min-width: 500px) {
  .card {
    flex-direction: row;
    gap: 24px;
  }

  .card__image {
    width: 200px;
    aspect-ratio: 1;
  }
}

/* When container is 800px or wider */
@container card (min-width: 800px) {
  .card {
    padding: 32px;
  }

  .card__image {
    width: 300px;
  }
}
```

> [!tip] Unnamed Containers
> If you omit `container-name`, `@container` queries match the **nearest ancestor** with containment:
> ```css
> @container (min-width: 400px) {
>   /* Matches nearest container ancestor */
> }
> ```

---

### Container Query Units

| Unit | Relative To |
|------|-------------|
| `cqw` | 1% of container width |
| `cqh` | 1% of container height |
| `cqi` | 1% of container inline size |
| `cqb` | 1% of container block size |
| `cqmin` | Smaller of `cqi` or `cqb` |
| `cqmax` | Larger of `cqi` or `cqb` |

```css
@container (min-width: 400px) {
  .card__title {
    font-size: clamp(1rem, 4cqi, 2rem);
  }
}
```

---

### React Example

```tsx
function ProductCard({ product }) {
  return (
    <div className="card-wrapper">
      <article className="card">
        <img className="card__image" src={product.image} alt={product.name} />
        <div className="card__content">
          <h3 className="card__title">{product.name}</h3>
          <p className="card__price">${product.price}</p>
          <p className="card__description">{product.description}</p>
        </div>
      </article>
    </div>
  );
}
```

The same `<ProductCard />` component now renders differently in a sidebar vs. a full-width grid — **without any JavaScript**.

---

## The `:has()` Selector

`:has()` is the long-awaited **parent selector**. It selects an element based on its **descendants** or **siblings**.

### Basic Syntax

```css
/* Select a card that contains an image */
.card:has(img) {
  grid-template-columns: 200px 1fr;
}

/* Select a card WITHOUT an image */
.card:not(:has(img)) {
  grid-template-columns: 1fr;
}

/* Select a label whose sibling input is required */
label:has(+ input:required)::after {
  content: ' *';
  color: red;
}
```

### Practical Examples

#### Style a Form Group When Input Has Focus

```css
.form-group:has(input:focus) {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.form-group:has(input:invalid:not(:placeholder-shown)) {
  border-color: #ef4444;
}
```

#### Style a Page Based on Content

```css
/* If the page has a hero section, remove top padding from main */
main:has(.hero:first-child) {
  padding-top: 0;
}

/* If the page has a sidebar, adjust layout */
.page:has(.sidebar) {
  grid-template-columns: 250px 1fr;
}

.page:not(:has(.sidebar)) {
  grid-template-columns: 1fr;
}
```

#### Interactive Quantity Selector

```css
/* Highlight the whole row when checkbox is checked */
tr:has(input[type="checkbox"]:checked) {
  background-color: #eff6ff;
}
```

#### Navigation Indicator

```css
/* Style nav item that contains the current page link */
nav li:has(a[aria-current="page"]) {
  border-bottom: 2px solid #3b82f6;
}
```

> [!warning] `:has()` Performance
> `:has()` is evaluated by browsers efficiently, but very complex selectors can impact performance:
> ```css
> /* Avoid deeply nested or overly complex :has() */
> .page:has(.container .wrapper .list .item:nth-child(3):hover) { }
> ```
> Keep `:has()` selectors **simple and shallow**.

---

## Combining Container Queries and `:has()`

The real power comes from combining both:

```css
.card-wrapper {
  container: card / inline-size;
}

/* In a wide container, if the card has an image, use side-by-side layout */
@container card (min-width: 600px) {
  .card:has(.card__image) {
    display: grid;
    grid-template-columns: 300px 1fr;
    gap: 24px;
  }
}

/* In a narrow container, stack everything */
@container card (max-width: 599px) {
  .card:has(.card__image) {
    display: flex;
    flex-direction: column;
  }
}

/* Cards without images always use single-column regardless of container */
.card:not(:has(.card__image)) {
  display: flex;
  flex-direction: column;
  text-align: center;
}
```

### Dashboard Layout Example

```css
.widget-container {
  container: widget / inline-size;
}

/* Compact widget */
@container widget (max-width: 300px) {
  .widget {
    padding: 12px;
  }
  .widget__chart {
    display: none;
  }
  .widget__value {
    font-size: 1.5rem;
  }
}

/* Full widget */
@container widget (min-width: 301px) {
  .widget {
    padding: 24px;
  }
  .widget__chart {
    display: block;
    height: 200px;
  }
  .widget__value {
    font-size: 2.5rem;
  }
}

/* If widget has an alert indicator, add a warning border */
.widget:has(.alert-badge) {
  border-left: 4px solid #f59e0b;
}
```

---

## Browser Support

| Feature | Chrome | Firefox | Safari | Edge |
|---------|--------|---------|--------|------|
| Container Queries | 105+ | 110+ | 16+ | 105+ |
| `:has()` | 105+ | 121+ | 15.4+ | 105+ |
| Container Query Units | 105+ | 110+ | 16+ | 105+ |

> [!tip] Both features have excellent support across all modern browsers (2024+). Safe to use in production.

---

## Key Takeaways

> [!tip] Summary
> - **Container queries** make components responsive to their container, not the viewport.
> - Set `container-type: inline-size` on the parent, then use `@container` on children.
> - **`:has()`** is a parent selector — style parents based on their children's state.
> - Combine both for **powerful, context-aware** component layouts.
> - Container query units (`cqi`, `cqw`, etc.) allow fluid sizing relative to the container.
> - Both features are well-supported in modern browsers.
