# Responsive Card Grid

## Challenge

Build a **responsive card grid** using CSS Grid. Cards should auto-fill available space, maintain equal height, preserve image aspect ratios, and include hover effects. No media queries needed for the grid itself.

---

## Requirements

- CSS Grid with `auto-fill` or `auto-fit` + `minmax()`
- Equal-height cards (Grid handles this automatically)
- Image aspect ratio with the `aspect-ratio` property
- Hover effects (lift + shadow)
- Responsive without explicit breakpoints (intrinsic design)

---

## Complete Solution

### HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Responsive Card Grid</title>
    <link rel="stylesheet" href="cards.css" />
  </head>
  <body>
    <main class="container">
      <h1 class="page-title">Our Projects</h1>

      <ul class="card-grid" role="list">
        <li class="card">
          <div class="card__image-wrapper">
            <img
              src="https://picsum.photos/seed/a/600/400"
              alt="Mountain landscape at sunset"
              class="card__image"
              loading="lazy"
              decoding="async"
            />
          </div>
          <div class="card__body">
            <span class="card__tag">Design</span>
            <h2 class="card__title">Project Alpha</h2>
            <p class="card__desc">
              A comprehensive redesign of the user dashboard with improved
              navigation and data visualisation.
            </p>
          </div>
          <footer class="card__footer">
            <span class="card__date">Jan 2025</span>
            <a href="#" class="card__link">View →</a>
          </footer>
        </li>

        <li class="card">
          <div class="card__image-wrapper">
            <img
              src="https://picsum.photos/seed/b/600/400"
              alt="Modern office workspace"
              class="card__image"
              loading="lazy"
              decoding="async"
            />
          </div>
          <div class="card__body">
            <span class="card__tag">Development</span>
            <h2 class="card__title">Project Beta</h2>
            <p class="card__desc">
              Full-stack application built with Next.js and PostgreSQL for
              real-time analytics.
            </p>
          </div>
          <footer class="card__footer">
            <span class="card__date">Mar 2025</span>
            <a href="#" class="card__link">View →</a>
          </footer>
        </li>

        <li class="card">
          <div class="card__image-wrapper">
            <img
              src="https://picsum.photos/seed/c/600/400"
              alt="Abstract geometric pattern"
              class="card__image"
              loading="lazy"
              decoding="async"
            />
          </div>
          <div class="card__body">
            <span class="card__tag">Branding</span>
            <h2 class="card__title">Project Gamma</h2>
            <p class="card__desc">
              Complete brand identity package including logo, typography, color
              system, and design tokens.
            </p>
          </div>
          <footer class="card__footer">
            <span class="card__date">May 2025</span>
            <a href="#" class="card__link">View →</a>
          </footer>
        </li>

        <li class="card">
          <div class="card__image-wrapper">
            <img
              src="https://picsum.photos/seed/d/600/400"
              alt="City skyline at night"
              class="card__image"
              loading="lazy"
              decoding="async"
            />
          </div>
          <div class="card__body">
            <span class="card__tag">UX Research</span>
            <h2 class="card__title">Project Delta</h2>
            <p class="card__desc">
              User research and usability testing for an e-commerce platform
              serving 2M+ monthly users.
            </p>
          </div>
          <footer class="card__footer">
            <span class="card__date">Jul 2025</span>
            <a href="#" class="card__link">View →</a>
          </footer>
        </li>

        <li class="card">
          <div class="card__image-wrapper">
            <img
              src="https://picsum.photos/seed/e/600/400"
              alt="Tropical beach with palm trees"
              class="card__image"
              loading="lazy"
              decoding="async"
            />
          </div>
          <div class="card__body">
            <span class="card__tag">Mobile</span>
            <h2 class="card__title">Project Epsilon</h2>
            <p class="card__desc">
              Cross-platform mobile app with offline support and push
              notifications using React Native.
            </p>
          </div>
          <footer class="card__footer">
            <span class="card__date">Sep 2025</span>
            <a href="#" class="card__link">View →</a>
          </footer>
        </li>

        <li class="card">
          <div class="card__image-wrapper">
            <img
              src="https://picsum.photos/seed/f/600/400"
              alt="Forest path with autumn leaves"
              class="card__image"
              loading="lazy"
              decoding="async"
            />
          </div>
          <div class="card__body">
            <span class="card__tag">DevOps</span>
            <h2 class="card__title">Project Zeta</h2>
            <p class="card__desc">
              CI/CD pipeline setup with Docker, GitHub Actions, and AWS
              deployment automation.
            </p>
          </div>
          <footer class="card__footer">
            <span class="card__date">Nov 2025</span>
            <a href="#" class="card__link">View →</a>
          </footer>
        </li>
      </ul>
    </main>
  </body>
</html>
```

### CSS

```css
/* ========== Reset & Base ========== */
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --card-radius: 12px;
  --card-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  --card-shadow-hover: 0 12px 32px rgba(0, 0, 0, 0.12);
  --card-bg: #fff;
  --accent: #6c63ff;
  --text: #333;
  --text-muted: #777;
  --min-card-width: 280px;
  --grid-gap: 1.5rem;
}

body {
  font-family:
    system-ui,
    -apple-system,
    sans-serif;
  line-height: 1.6;
  background: #f4f4f8;
  color: var(--text);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}

.page-title {
  font-size: 2rem;
  margin-bottom: 2rem;
}

/* ========== Card Grid ========== */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(var(--min-card-width), 1fr));
  gap: var(--grid-gap);
  list-style: none;
}

/* ========== Card ========== */
.card {
  display: flex;
  flex-direction: column;
  background: var(--card-bg);
  border-radius: var(--card-radius);
  box-shadow: var(--card-shadow);
  overflow: hidden;
  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--card-shadow-hover);
}

/* ========== Card Image ========== */
.card__image-wrapper {
  overflow: hidden;
}

.card__image {
  width: 100%;
  aspect-ratio: 3 / 2;
  object-fit: cover;
  display: block;
  transition: transform 0.3s ease;
}

.card:hover .card__image {
  transform: scale(1.05);
}

/* ========== Card Body ========== */
.card__body {
  padding: 1.25rem;
  flex: 1; /* pushes footer to bottom */
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.card__tag {
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--accent);
}

.card__title {
  font-size: 1.15rem;
  line-height: 1.3;
}

.card__desc {
  font-size: 0.9rem;
  color: var(--text-muted);
  flex: 1;
}

/* ========== Card Footer ========== */
.card__footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.85rem 1.25rem;
  border-top: 1px solid #eee;
}

.card__date {
  font-size: 0.82rem;
  color: var(--text-muted);
}

.card__link {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--accent);
  text-decoration: none;
  transition: color 0.2s;
}

.card__link:hover {
  color: #5a52d5;
}

.card__link:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
  border-radius: 2px;
}
```

---

## Key Concepts Explained

### `auto-fill` vs `auto-fit`

```css
/* auto-fill: creates as many tracks as fit, even if empty */
grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));

/* auto-fit: same, but collapses empty tracks to 0 */
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
```

| Scenario                 |             `auto-fill`              |           `auto-fit`           |
| ------------------------ | :----------------------------------: | :----------------------------: |
| Fewer items than columns | Empty tracks preserved (gap visible) | Tracks collapse, items stretch |
| Grid is full             |          Identical behavior          |       Identical behavior       |
| **Best for**             |       Consistent column width        |    Items stretching to fill    |

> [!tip] Choosing Between Them
> Use `auto-fill` when you want consistent card widths. Use `auto-fit` when you want items to stretch and fill the remaining space.

### `aspect-ratio`

```css
.card__image {
  aspect-ratio: 3 / 2; /* width:height ratio */
  object-fit: cover; /* crop to fill, don't distort */
}
```

This replaces the old padding-top hack:

```css
/* Old approach — avoid in new code */
.image-wrapper {
  padding-top: 66.67%; /* 2/3 ratio */
  position: relative;
}
.image-wrapper img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

### Equal-Height Cards

Grid rows automatically stretch to the tallest item. Inside each card:

```css
.card {
  display: flex;
  flex-direction: column;
}
.card__body {
  flex: 1; /* absorbs remaining space, pushes footer down */
}
```

---

## Performance Tips

> [!tip] Image Optimization
>
> - Use `loading="lazy"` for below-the-fold images
> - Use `decoding="async"` to avoid blocking rendering
> - Serve responsive images with `srcset` and `sizes`
> - Use modern formats (WebP/AVIF) with `<picture>` fallback

```html
<picture>
  <source srcset="image.avif" type="image/avif" />
  <source srcset="image.webp" type="image/webp" />
  <img src="image.jpg" alt="Description" loading="lazy" />
</picture>
```

---

## Interview Talking Points

| Topic                | Key Point                                                    |
| -------------------- | ------------------------------------------------------------ |
| **Intrinsic design** | No media queries needed — `auto-fill` + `minmax()` adapts    |
| **Equal heights**    | Grid rows auto-stretch; `flex: 1` on body pushes footer down |
| **aspect-ratio**     | Modern approach replacing padding-top hack                   |
| **Performance**      | `loading="lazy"`, `decoding="async"`, modern image formats   |
| **Accessibility**    | `alt` text on images, `role="list"` for styled `<ul>`        |
| **Hover effects**    | `transform` + `box-shadow` are GPU-accelerated               |
