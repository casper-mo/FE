# Pure CSS Tooltip

## Challenge

Build a **tooltip** using only CSS — no JavaScript. Support multiple positions (top, bottom, left, right), include an arrow, animate on hover, and ensure keyboard accessibility.

---

## Core Technique

> [!tip] Key Pattern
> Use a `data-tooltip` attribute for the tooltip text and the `::after` pseudo-element to render it. The `::before` pseudo-element creates the arrow.

---

## Complete Solution

### HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CSS Tooltips</title>
    <link rel="stylesheet" href="tooltip.css" />
  </head>
  <body>
    <main class="demo">
      <h1>Pure CSS Tooltips</h1>

      <section class="demo__section">
        <h2>Position Variants</h2>
        <div class="demo__row">
          <button
            class="tooltip tooltip--top"
            data-tooltip="I appear on top!"
            aria-describedby="tooltip-top"
          >
            Top
          </button>

          <button
            class="tooltip tooltip--bottom"
            data-tooltip="I appear on the bottom!"
            aria-describedby="tooltip-bottom"
          >
            Bottom
          </button>

          <button
            class="tooltip tooltip--left"
            data-tooltip="I appear on the left!"
            aria-describedby="tooltip-left"
          >
            Left
          </button>

          <button
            class="tooltip tooltip--right"
            data-tooltip="I appear on the right!"
            aria-describedby="tooltip-right"
          >
            Right
          </button>
        </div>
      </section>

      <section class="demo__section">
        <h2>Inline Usage</h2>
        <p>
          Hover over
          <span
            class="tooltip tooltip--top"
            data-tooltip="Inline tooltip example"
            tabindex="0"
            role="note"
            >this text</span
          >
          to see a tooltip.
        </p>
      </section>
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

body {
  font-family:
    system-ui,
    -apple-system,
    sans-serif;
  line-height: 1.6;
  background: #f8f8ff;
  padding: 3rem;
}

.demo {
  max-width: 600px;
  margin: 0 auto;
}

.demo h1 {
  margin-bottom: 2rem;
}
.demo h2 {
  margin-bottom: 1rem;
}

.demo__section {
  margin-bottom: 3rem;
}

.demo__row {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
  justify-content: center;
  padding: 3rem 1rem;
}

button.tooltip {
  padding: 0.6rem 1.4rem;
  font-size: 1rem;
  background: #6c63ff;
  color: #fff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

/* ========== Tooltip Base ========== */
.tooltip {
  position: relative;
  display: inline-block;
}

/* Tooltip Text (::after) */
.tooltip::after {
  content: attr(data-tooltip);
  position: absolute;
  z-index: 100;
  white-space: nowrap;

  /* Styling */
  background: #333;
  color: #fff;
  font-size: 0.82rem;
  font-weight: 500;
  padding: 0.4rem 0.75rem;
  border-radius: 6px;
  line-height: 1.4;

  /* Hidden by default */
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
  transition:
    opacity 0.2s ease,
    transform 0.2s ease,
    visibility 0.2s;
}

/* Arrow (::before) */
.tooltip::before {
  content: "";
  position: absolute;
  z-index: 100;
  border: 6px solid transparent;

  /* Hidden by default */
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
  transition:
    opacity 0.2s ease,
    transform 0.2s ease,
    visibility 0.2s;
}

/* ========== Show on Hover & Focus ========== */
.tooltip:hover::after,
.tooltip:hover::before,
.tooltip:focus-visible::after,
.tooltip:focus-visible::before {
  opacity: 1;
  visibility: visible;
}

/* ========== Position: TOP (Default) ========== */
.tooltip--top::after {
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%) translateY(4px);
}

.tooltip--top:hover::after,
.tooltip--top:focus-visible::after {
  transform: translateX(-50%) translateY(0);
}

.tooltip--top::before {
  bottom: calc(100% + 2px);
  left: 50%;
  transform: translateX(-50%);
  border-top-color: #333;
}

/* ========== Position: BOTTOM ========== */
.tooltip--bottom::after {
  top: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%) translateY(-4px);
}

.tooltip--bottom:hover::after,
.tooltip--bottom:focus-visible::after {
  transform: translateX(-50%) translateY(0);
}

.tooltip--bottom::before {
  top: calc(100% + 2px);
  left: 50%;
  transform: translateX(-50%);
  border-bottom-color: #333;
}

/* ========== Position: LEFT ========== */
.tooltip--left::after {
  right: calc(100% + 8px);
  top: 50%;
  transform: translateY(-50%) translateX(4px);
}

.tooltip--left:hover::after,
.tooltip--left:focus-visible::after {
  transform: translateY(-50%) translateX(0);
}

.tooltip--left::before {
  right: calc(100% + 2px);
  top: 50%;
  transform: translateY(-50%);
  border-left-color: #333;
}

/* ========== Position: RIGHT ========== */
.tooltip--right::after {
  left: calc(100% + 8px);
  top: 50%;
  transform: translateY(-50%) translateX(-4px);
}

.tooltip--right:hover::after,
.tooltip--right:focus-visible::after {
  transform: translateY(-50%) translateX(0);
}

.tooltip--right::before {
  left: calc(100% + 2px);
  top: 50%;
  transform: translateY(-50%);
  border-right-color: #333;
}

/* ========== Focus Ring ========== */
.tooltip:focus-visible {
  outline: 2px solid #6c63ff;
  outline-offset: 2px;
}

/* ========== Accessible Hidden Tooltip Text ========== */
/*
  For screen readers, the data-tooltip content is already in
  the pseudo-element. However, pseudo-element content may not
  be read by all screen readers. Add aria-describedby pointing
  to a visually hidden element for full support.
*/
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

---

## How the Arrow Works

The arrow is created using the **CSS border trick**:

```css
/* A downward-pointing arrow (for top tooltip) */
.arrow {
  border: 6px solid transparent;
  border-top-color: #333; /* only the top border is colored */
}
```

When all borders are transparent except one, CSS renders a triangle pointing in the opposite direction:

| Arrow Direction   | Colored Border        |
| ----------------- | --------------------- |
| ↓ (tooltip above) | `border-top-color`    |
| ↑ (tooltip below) | `border-bottom-color` |
| → (tooltip left)  | `border-left-color`   |
| ← (tooltip right) | `border-right-color`  |

---

## Accessibility Considerations

> [!tip] Making Tooltips Accessible
>
> 1. **`tabindex="0"`** on non-interactive elements so they receive focus
> 2. **`:focus-visible`** triggers the tooltip on keyboard focus
> 3. **`aria-describedby`** links the trigger to a hidden description
> 4. Tooltip must **not** contain interactive content (links, buttons)
> 5. Consider `role="tooltip"` on the tooltip content when using JS

> [!warning] Pseudo-Element Limitation
> `::after` content is read by most modern screen readers but **not all**. For critical information, always provide an `aria-describedby` reference to a visually-hidden `<span>`.

```html
<button
  class="tooltip tooltip--top"
  data-tooltip="Delete this item permanently"
  aria-describedby="delete-tooltip"
>
  Delete
</button>
<span id="delete-tooltip" class="sr-only"> Delete this item permanently </span>
```

---

## Alternative: CSS Anchor Positioning (Future)

> [!note] Emerging API
> CSS Anchor Positioning (`anchor-name`, `position-anchor`, `position-area`) will make tooltip positioning much simpler. Not widely supported yet, but worth watching.

```css
/* Future approach (limited support as of 2025) */
.trigger {
  anchor-name: --my-trigger;
}

.tooltip-popover {
  position: fixed;
  position-anchor: --my-trigger;
  position-area: top;
  margin-bottom: 8px;
}
```

---

## Interview Talking Points

| Topic             | Key Point                                                            |
| ----------------- | -------------------------------------------------------------------- |
| **Technique**     | `data-*` attribute + `::after` pseudo-element                        |
| **Arrow**         | CSS border trick with transparent borders                            |
| **Positioning**   | `calc(100% + offset)` for gap between trigger and tooltip            |
| **Animation**     | `opacity` + `transform` for GPU-accelerated transitions              |
| **Accessibility** | `:focus-visible` for keyboard, `aria-describedby` for screen readers |
| **Limitation**    | Can't contain interactive content (use popover/JS for that)          |
