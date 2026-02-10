# CSS-Only Toggle Switch

## Challenge

Build a **toggle switch** using only CSS (no JavaScript for visual behavior). Use a hidden checkbox with a styled label. Include smooth transitions, focus-visible ring, different sizes, and full accessibility.

---

## Core Technique

> [!tip] Hidden Checkbox + Label Pattern
> A visually hidden `<input type="checkbox">` paired with a `<label>` gives you:
>
> - Toggle state management (`:checked`)
> - Built-in keyboard support (Space to toggle)
> - Proper form semantics
> - Screen reader compatibility

---

## Complete Solution

### HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CSS Toggle Switch</title>
    <link rel="stylesheet" href="toggle.css" />
  </head>
  <body>
    <main class="demo">
      <h1>Toggle Switches</h1>

      <!-- Default Size -->
      <div class="setting">
        <span class="setting__label" id="dark-mode-label">Dark Mode</span>
        <label class="toggle" for="darkMode">
          <input
            type="checkbox"
            id="darkMode"
            class="toggle__input"
            aria-labelledby="dark-mode-label"
          />
          <span class="toggle__track" aria-hidden="true">
            <span class="toggle__thumb"></span>
          </span>
        </label>
      </div>

      <!-- Small Size -->
      <div class="setting">
        <span class="setting__label" id="notif-label">Notifications</span>
        <label class="toggle toggle--sm" for="notifications">
          <input
            type="checkbox"
            id="notifications"
            class="toggle__input"
            aria-labelledby="notif-label"
            checked
          />
          <span class="toggle__track" aria-hidden="true">
            <span class="toggle__thumb"></span>
          </span>
        </label>
      </div>

      <!-- Large Size -->
      <div class="setting">
        <span class="setting__label" id="wifi-label">Wi-Fi</span>
        <label class="toggle toggle--lg" for="wifi">
          <input
            type="checkbox"
            id="wifi"
            class="toggle__input"
            aria-labelledby="wifi-label"
          />
          <span class="toggle__track" aria-hidden="true">
            <span class="toggle__thumb"></span>
          </span>
        </label>
      </div>

      <!-- With Icon Indicators -->
      <div class="setting">
        <span class="setting__label" id="sound-label">Sound</span>
        <label class="toggle toggle--icon" for="sound">
          <input
            type="checkbox"
            id="sound"
            class="toggle__input"
            aria-labelledby="sound-label"
          />
          <span class="toggle__track" aria-hidden="true">
            <span class="toggle__thumb"></span>
            <span class="toggle__icon toggle__icon--off">✕</span>
            <span class="toggle__icon toggle__icon--on">✓</span>
          </span>
        </label>
      </div>

      <!-- Disabled -->
      <div class="setting">
        <span class="setting__label" id="locked-label">Locked Feature</span>
        <label class="toggle" for="locked">
          <input
            type="checkbox"
            id="locked"
            class="toggle__input"
            aria-labelledby="locked-label"
            disabled
          />
          <span class="toggle__track" aria-hidden="true">
            <span class="toggle__thumb"></span>
          </span>
        </label>
      </div>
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
  /* Toggle sizing */
  --toggle-w: 52px;
  --toggle-h: 28px;
  --toggle-pad: 3px;
  --thumb-size: calc(var(--toggle-h) - var(--toggle-pad) * 2);

  /* Colors */
  --track-off: #ccc;
  --track-on: #6c63ff;
  --thumb-color: #fff;
  --focus-ring: rgba(108, 99, 255, 0.4);

  --transition: 0.25s ease;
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
  max-width: 400px;
  margin: 0 auto;
}

.demo h1 {
  margin-bottom: 2rem;
}

/* ========== Setting Row ========== */
.setting {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  border-bottom: 1px solid #eee;
}

.setting__label {
  font-size: 1rem;
  color: #333;
}

/* ========== Toggle Component ========== */
.toggle {
  position: relative;
  display: inline-flex;
  align-items: center;
  cursor: pointer;
}

/* Visually hidden checkbox */
.toggle__input {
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

/* ========== Track ========== */
.toggle__track {
  position: relative;
  width: var(--toggle-w);
  height: var(--toggle-h);
  background: var(--track-off);
  border-radius: calc(var(--toggle-h) / 2);
  transition: background var(--transition);
}

/* ========== Thumb ========== */
.toggle__thumb {
  position: absolute;
  top: var(--toggle-pad);
  left: var(--toggle-pad);
  width: var(--thumb-size);
  height: var(--thumb-size);
  background: var(--thumb-color);
  border-radius: 50%;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
  transition: transform var(--transition);
}

/* ========== Checked State ========== */
.toggle__input:checked + .toggle__track {
  background: var(--track-on);
}

.toggle__input:checked + .toggle__track .toggle__thumb {
  transform: translateX(
    calc(var(--toggle-w) - var(--thumb-size) - var(--toggle-pad) * 2)
  );
}

/* ========== Focus Ring ========== */
.toggle__input:focus-visible + .toggle__track {
  outline: 3px solid var(--focus-ring);
  outline-offset: 2px;
}

/* ========== Disabled ========== */
.toggle__input:disabled + .toggle__track {
  opacity: 0.4;
  cursor: not-allowed;
}

.toggle:has(.toggle__input:disabled) {
  cursor: not-allowed;
}

/* ========== Size Variants ========== */

/* Small */
.toggle--sm {
  --toggle-w: 40px;
  --toggle-h: 22px;
  --toggle-pad: 2px;
}

/* Large */
.toggle--lg {
  --toggle-w: 64px;
  --toggle-h: 34px;
  --toggle-pad: 4px;
}

/* ========== Icon Variant ========== */
.toggle__icon {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  font-size: 0.7rem;
  font-weight: 700;
  line-height: 1;
  user-select: none;
  transition: opacity var(--transition);
}

.toggle__icon--off {
  right: 8px;
  color: #fff;
  opacity: 1;
}

.toggle__icon--on {
  left: 8px;
  color: #fff;
  opacity: 0;
}

.toggle__input:checked + .toggle__track .toggle__icon--off {
  opacity: 0;
}

.toggle__input:checked + .toggle__track .toggle__icon--on {
  opacity: 1;
}

/* ========== Reduced Motion ========== */
@media (prefers-reduced-motion: reduce) {
  .toggle__thumb,
  .toggle__track,
  .toggle__icon {
    transition: none;
  }
}
```

---

## How It Works

### The `:checked` Selector Chain

```
[checkbox]:checked  +  .toggle__track  .toggle__thumb
   ↑                      ↑                ↑
   state change       adjacent sibling   descendant
```

1. User clicks/taps the `<label>` → checkbox toggles
2. `:checked` pseudo-class activates
3. `+` (adjacent sibling combinator) targets the track
4. Track background changes, thumb translates right

> [!tip] Why Adjacent Sibling (+)?
> The checkbox and track must be **siblings** for the `+` combinator to work. That's why the checkbox is placed directly before the track span inside the label.

---

## Alternative: Using `::before` (Simpler HTML)

```html
<label class="toggle-alt">
  <input type="checkbox" class="toggle-alt__input" />
  <span class="toggle-alt__slider"></span>
  Dark Mode
</label>
```

```css
.toggle-alt {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  cursor: pointer;
}

.toggle-alt__input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.toggle-alt__slider {
  position: relative;
  width: 52px;
  height: 28px;
  background: #ccc;
  border-radius: 14px;
  transition: background 0.25s;
  flex-shrink: 0;
}

.toggle-alt__slider::before {
  content: "";
  position: absolute;
  top: 3px;
  left: 3px;
  width: 22px;
  height: 22px;
  background: #fff;
  border-radius: 50%;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
  transition: transform 0.25s;
}

.toggle-alt__input:checked + .toggle-alt__slider {
  background: #6c63ff;
}

.toggle-alt__input:checked + .toggle-alt__slider::before {
  transform: translateX(24px);
}

.toggle-alt__input:focus-visible + .toggle-alt__slider {
  outline: 3px solid rgba(108, 99, 255, 0.4);
  outline-offset: 2px;
}
```

---

## Accessibility Checklist

> [!tip] Key Accessibility Points
>
> - The `<input type="checkbox">` is **visually hidden but not removed** from the DOM
> - Screen readers announce it as a checkbox (and its checked state)
> - `aria-labelledby` links to the visible text label
> - `:focus-visible` shows a focus ring only for keyboard users
> - `<label>` click area covers the entire toggle
> - Disabled state uses `opacity` + `cursor: not-allowed`

> [!warning] Don't Use `display: none` or `visibility: hidden`
> These remove the element from the accessibility tree. Use the `.sr-only` pattern (clip + position absolute) instead.

---

## Interview Talking Points

| Topic                 | Key Point                                                  |
| --------------------- | ---------------------------------------------------------- |
| **Core pattern**      | Hidden checkbox + `:checked` + adjacent sibling combinator |
| **Keyboard**          | `<input>` gives you Space to toggle for free               |
| **Custom properties** | Size variants use CSS variables (single source of truth)   |
| **Performance**       | `transform` for thumb movement = GPU-accelerated           |
| **Reduced motion**    | `prefers-reduced-motion: reduce` disables transitions      |
| **`:has()` usage**    | `.toggle:has(:disabled)` styles the parent label           |
