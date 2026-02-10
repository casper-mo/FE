# Rendering Pipeline & Performance

## How the Browser Renders a Page

When you load a webpage, the browser goes through a precise pipeline to convert HTML/CSS/JS into pixels on screen.

```
HTML          CSS           JavaScript
  │             │               │
  ▼             ▼               │
 Parse         Parse            │
  │             │               │
  ▼             ▼               │
 DOM    +    CSSOM              │
  │      ╲    ╱                 │
  │       ▼  ▼                  ▼
  │    Render Tree ◄─── JS can modify DOM/CSSOM
  │         │
  │         ▼
  │      Layout (Reflow)
  │         │
  │         ▼
  │       Paint
  │         │
  │         ▼
  │     Composite
  │         │
  ▼         ▼
     Pixels on Screen
```

### Pipeline Steps

| Step              | What Happens                                                      |
| ----------------- | ----------------------------------------------------------------- |
| **Parse HTML**    | Builds the DOM (Document Object Model) tree                       |
| **Parse CSS**     | Builds the CSSOM (CSS Object Model) tree                         |
| **Render Tree**   | Combines DOM + CSSOM. Excludes invisible elements (`display: none`) |
| **Layout**        | Calculates position and size of every element (geometry)          |
| **Paint**         | Fills in pixels — colors, text, images, borders, shadows          |
| **Composite**     | Layers are composed together, GPU handles final rendering         |

> [!note] The Critical Rendering Path
> The browser **blocks rendering** until both DOM and CSSOM are built. This is why:
> - CSS is render-blocking (put `<link rel="stylesheet">` in `<head>`)
> - JS can be parser-blocking (use `defer` or `async` on scripts)

---

## What Triggers Each Phase?

### Layout (Reflow) — Most Expensive

Changing **geometry** forces the browser to recalculate positions.

| Triggers Layout                        | Property Examples                        |
| -------------------------------------- | ---------------------------------------- |
| Element size changes                   | `width`, `height`, `padding`, `margin`, `border` |
| Position changes                       | `top`, `left`, `right`, `bottom`         |
| Display/visibility changes             | `display`, `position`, `float`           |
| Font changes                           | `font-size`, `font-weight`, `font-family`|
| Content changes                        | `text-content`, adding/removing elements |
| Reading layout properties (!)          | `offsetHeight`, `getBoundingClientRect()`|

```css
/* ❌ These trigger layout on every frame */
.bad-animation {
  transition: width 0.3s;     /* Layout recalc */
  transition: height 0.3s;    /* Layout recalc */
  transition: margin 0.3s;    /* Layout recalc */
  transition: padding 0.3s;   /* Layout recalc */
  transition: top 0.3s;       /* Layout recalc */
  transition: left 0.3s;      /* Layout recalc */
}
```

### Paint — Moderate Cost

Changing **visual appearance** without affecting geometry.

| Triggers Paint                         | Property Examples                        |
| -------------------------------------- | ---------------------------------------- |
| Color changes                          | `color`, `background-color`              |
| Visual effects                         | `box-shadow`, `text-shadow`              |
| Background                             | `background-image`, `background-position`|
| Border visuals                         | `border-color`, `border-style`           |
| Outline                                | `outline`, `outline-color`               |
| Visibility                             | `visibility` (not `display`)             |

```css
/* ⚠️ These trigger paint (but not layout) */
.moderate-cost {
  transition: background-color 0.3s; /* Paint only */
  transition: box-shadow 0.3s;       /* Paint only */
  transition: color 0.3s;            /* Paint only */
}
```

### Composite Only — Cheapest!

These properties are handled entirely by the **GPU compositor**, bypassing layout and paint.

| Composite Only                         | Property                                 |
| -------------------------------------- | ---------------------------------------- |
| Transform                              | `transform: translate/rotate/scale`      |
| Opacity                                | `opacity`                                |
| Filter (some)                          | `filter: blur()` (promoted layer)        |

```css
/* ✅ These are GPU-accelerated — smooth 60fps */
.performant-animation {
  transition: transform 0.3s;   /* Composite only */
  transition: opacity 0.3s;     /* Composite only */
}
```

### Cost Comparison Visual

```
                    Layout     Paint     Composite
                   (Reflow)
width/height        ██████     ████       ██
margin/padding      ██████     ████       ██
top/left            ██████     ████       ██
color               ─────      ████       ██
background-color    ─────      ████       ██
box-shadow          ─────      ████       ██
transform           ─────      ─────      ██    ← CHEAPEST
opacity             ─────      ─────      ██    ← CHEAPEST
```

---

## `will-change` Optimization

Hints the browser to prepare for changes by promoting the element to its own compositor layer.

```css
/* ✅ Good: applied before animation starts */
.card:hover {
  will-change: transform;
}

.card:active {
  transform: scale(1.05);
}

/* ✅ Good: on elements that will definitely animate */
.animated-element {
  will-change: transform, opacity;
}

/* ❌ Bad: applied to everything */
* { will-change: transform; } /* Wastes GPU memory */

/* ❌ Bad: too many properties */
.element { will-change: top, left, width, height, margin, padding; }
```

> [!warning] `will-change` Rules
> - Don't apply to too many elements (each creates a GPU layer → memory cost)
> - Apply **before** the animation, not during
> - Remove after animation completes (in JS: `element.style.willChange = 'auto'`)
> - Don't use it preemptively — only for measured performance issues
> - `will-change: transform` is equivalent to the old `transform: translateZ(0)` hack

---

## Forced Reflow / Layout Thrashing

Reading layout properties forces the browser to **synchronously calculate** layout, even if changes are pending. Doing this repeatedly causes "layout thrashing."

### The Problem

```javascript
// ❌ BAD: Layout thrashing — read/write/read/write pattern
const elements = document.querySelectorAll('.item');

elements.forEach(el => {
  const height = el.offsetHeight;     // FORCED LAYOUT (read)
  el.style.height = height + 10 + 'px';  // Invalidates layout (write)
  // Next read forces layout again!
});
```

### The Fix: Batch Reads and Writes

```javascript
// ✅ GOOD: Read all first, then write all
const elements = document.querySelectorAll('.item');

// Read phase
const heights = Array.from(elements).map(el => el.offsetHeight);

// Write phase
elements.forEach((el, i) => {
  el.style.height = heights[i] + 10 + 'px';
});
```

### Properties That Force Layout

```javascript
// These properties FORCE synchronous layout when read:
element.offsetTop / offsetLeft / offsetWidth / offsetHeight
element.scrollTop / scrollLeft / scrollWidth / scrollHeight
element.clientTop / clientLeft / clientWidth / clientHeight
element.getBoundingClientRect()
window.getComputedStyle(element)
element.focus()   // may force layout
```

> [!warning] Layout Thrashing Is Expensive
> Each forced layout can take 10-20ms. In a loop with 100 elements, that's 1-2 seconds of janky rendering. Always batch reads separately from writes.

---

## `requestAnimationFrame`

Synchronizes JavaScript updates with the browser's paint cycle (every ~16ms at 60fps).

```javascript
// ❌ BAD: Direct style manipulation
function animate() {
  element.style.transform = `translateX(${x}px)`;
  x += 2;
  setTimeout(animate, 16); // Not synced with display refresh
}

// ✅ GOOD: Using requestAnimationFrame
function animate() {
  element.style.transform = `translateX(${x}px)`;
  x += 2;
  requestAnimationFrame(animate); // Synced with display refresh
}
requestAnimationFrame(animate);

// ✅ BEST: With timestamp for frame-rate independent animation
function animate(timestamp) {
  const elapsed = timestamp - lastTime;
  const progress = elapsed / duration;
  
  element.style.transform = `translateX(${progress * distance}px)`;
  
  if (progress < 1) {
    requestAnimationFrame(animate);
  }
}
requestAnimationFrame(animate);
```

> [!tip] Why `requestAnimationFrame`?
> - Runs right **before** next paint — changes are visible immediately
> - Automatically pauses when tab is inactive (saves battery)
> - Synced with monitor refresh rate (60Hz, 120Hz, etc.)
> - Multiple rAF callbacks are batched together

---

## CSS Containment

`contain` limits the scope of browser rendering work — the browser doesn't need to recalculate the entire page when something inside the contained element changes.

```css
/* Layout containment: element's layout is independent */
.widget {
  contain: layout;
  /* Changes inside don't affect outside layout */
}

/* Paint containment: element's painting is independent */
.card {
  contain: paint;
  /* Content outside bounds is never painted */
  /* Also creates a new stacking context and containing block */
}

/* Size containment: element's size is independent of children */
.fixed-size {
  contain: size;
  /* Warning: element collapses to 0×0 if no explicit size */
  width: 300px;
  height: 200px;
}

/* Combined shorthand */
.isolated-widget {
  contain: layout paint;  /* Most common combo */
}

/* content-visibility: automatic containment for off-screen content */
.long-list-item {
  content-visibility: auto;
  contain-intrinsic-size: 0 80px; /* Estimated size for scroll */
}
```

### `content-visibility: auto`

Skips rendering work for off-screen elements — massive performance gain for long pages/lists.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px; /* Estimated height to prevent scroll jump */
}
```

> [!tip] `content-visibility: auto` Impact
> Can reduce initial page render time by **50-90%** for pages with lots of below-the-fold content. The browser only renders sections as they approach the viewport.

---

## Performance Best Practices

### Animation Performance

```css
/* ✅ ALWAYS use transform instead of position */
.move { transform: translateX(100px); }  /* Not: left: 100px */
.grow { transform: scale(1.2); }          /* Not: width: 120% */
.fade { opacity: 0.5; }                   /* Composite only */

/* ✅ Promote animated elements to own layer */
.animated {
  will-change: transform;
  /* or: transform: translateZ(0); — legacy hack */
}

/* ✅ Use CSS animations > JS animations when possible */
.slide-in {
  animation: slideIn 0.3s ease forwards;
}
@keyframes slideIn {
  from { transform: translateX(-100%); }
  to { transform: translateX(0); }
}
```

### Layout Performance

```css
/* ✅ Use contain for independent widgets */
.widget { contain: layout paint; }

/* ✅ Use content-visibility for long pages */
section { content-visibility: auto; }

/* ✅ Avoid layout-triggering properties in animations */
/* ❌ */ @keyframes bad { to { width: 200px; margin: 20px; } }
/* ✅ */ @keyframes good { to { transform: scale(1.5); } }
```

### Debugging Performance

```
Chrome DevTools Performance Tab:
1. Record a performance trace
2. Look for long "Layout" or "Paint" bars
3. "Recalculate Style" + "Layout" = potential thrashing
4. "Composite Layers" should be fast
5. Enable "Paint flashing" to see what's repainting

DevTools → Rendering tab:
- Paint flashing: highlights areas being repainted (green)
- Layout shift regions: highlights layout shifts
- Layer borders: shows compositor layers (orange)
```

---

## Interview Q&A

### Q1: How does the browser render a page?

> **A:** The browser: (1) Parses **HTML** → builds the **DOM** tree. (2) Parses **CSS** → builds the **CSSOM** tree. (3) Combines them into a **Render Tree** (excludes `display: none` elements). (4) **Layout** — calculates geometry (positions, sizes) for every element. (5) **Paint** — fills pixels (colors, text, images). (6) **Composite** — layers are composed together by the GPU.

### Q2: What causes reflow (layout recalculation)?

> **A:** Anything that changes **geometry**: modifying `width`, `height`, `margin`, `padding`, `position`, `display`, adding/removing DOM elements, changing `font-size`, or **reading** layout properties like `offsetHeight` or `getBoundingClientRect()` (forced synchronous layout).

### Q3: Why are `transform` and `opacity` cheap to animate?

> **A:** They're handled entirely on the **compositor thread** (GPU), skipping layout and paint. The element is promoted to its own layer, and the GPU just moves, rotates, scales, or fades that layer without recalculating page layout. This gives smooth 60fps animations.

### Q4: What is layout thrashing and how do you prevent it?

> **A:** Layout thrashing occurs when you interleave reading and writing DOM layout properties, forcing the browser to recalculate layout synchronously multiple times. Prevention: **batch all reads** together, then **batch all writes**. Or use `requestAnimationFrame` to defer writes to the next frame.

### Q5: What does `will-change` do?

> **A:** `will-change` hints to the browser that a property will change, allowing it to optimize ahead of time — typically by promoting the element to its own GPU compositor layer. Use sparingly: each layer consumes GPU memory. Apply before animation, remove after.

### Q6: What is `content-visibility: auto`?

> **A:** It tells the browser to skip rendering work for elements that are **off-screen**. The browser doesn't paint, layout, or style off-screen content until it approaches the viewport. This can reduce initial render time by 50-90% for long pages. Use `contain-intrinsic-size` to prevent scroll jumps.

### Q7: What is CSS containment (`contain`)?

> **A:** `contain` limits the scope of rendering work. `contain: layout` means changes inside the element don't affect external layout. `contain: paint` means content outside bounds isn't painted. `contain: size` means size is independent of children. This helps the browser optimize by limiting what needs recalculation.

---

## Key Takeaways

> [!note] Performance Rules
> 1. **Animate only `transform` and `opacity`** — they're composite-only (GPU)
> 2. Use `transform: translateX()` instead of `left`/`margin-left`
> 3. Use `will-change` sparingly and only when measured
> 4. Batch DOM reads and writes — never interleave them
> 5. Use `requestAnimationFrame` for JS animations
> 6. Use `content-visibility: auto` for long pages
> 7. Use `contain: layout paint` for independent widgets
> 8. CSS is render-blocking — minimize critical CSS
> 9. Profile with DevTools Performance tab before optimizing
