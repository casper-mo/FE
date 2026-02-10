# CSS Transitions & Animations

## Overview

| Feature       | `transition`                         | `animation`                          |
| ------------- | ------------------------------------ | ------------------------------------ |
| Trigger       | Requires state change (hover, class) | Can run automatically / on load      |
| Keyframes     | Only start → end (two states)        | Multiple keyframes (0%→25%→50%→100%) |
| Looping       | No built-in loop                     | `animation-iteration-count: infinite`|
| Direction     | Always forward                       | `alternate`, `reverse`, etc.         |
| Complexity    | Simple property changes              | Complex multi-step animations        |

---

## Transitions

### Syntax

```css
.element {
  /* Individual properties */
  transition-property: background-color, transform;
  transition-duration: 0.3s;
  transition-timing-function: ease;
  transition-delay: 0s;

  /* Shorthand: property duration timing-function delay */
  transition: background-color 0.3s ease 0s;

  /* Multiple transitions */
  transition: 
    background-color 0.3s ease,
    transform 0.2s ease-in-out,
    box-shadow 0.3s ease;

  /* ALL properties (use cautiously) */
  transition: all 0.3s ease;
}
```

### Common Patterns

```css
/* Button hover */
.button {
  background-color: #3b82f6;
  color: white;
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.15s ease;
}

.button:hover {
  background-color: #2563eb;
  transform: translateY(-2px);
}

.button:active {
  transform: translateY(0);
}

/* Card lift effect */
.card {
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.card:hover {
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
  transform: translateY(-4px);
}

/* Input focus */
.input {
  border: 2px solid #e2e8f0;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.3);
  outline: none;
}

/* Smooth color theme transition */
body {
  background: var(--bg);
  color: var(--text);
  transition: background-color 0.3s ease, color 0.3s ease;
}
```

> [!warning] Avoid `transition: all`
> - Transitions properties you don't intend (layout, size)
> - Can cause performance issues (transitioning `width`/`height` triggers layout)
> - Always be explicit: `transition: transform 0.3s, opacity 0.3s`

---

## Timing Functions

```css
.element {
  /* Built-in keywords */
  transition-timing-function: linear;      /* Constant speed */
  transition-timing-function: ease;        /* Slow→fast→slow (default) */
  transition-timing-function: ease-in;     /* Start slow → speed up */
  transition-timing-function: ease-out;    /* Start fast → slow down */
  transition-timing-function: ease-in-out; /* Slow → fast → slow */

  /* Custom cubic bezier */
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); /* Material Design */
  transition-timing-function: cubic-bezier(0.68, -0.55, 0.27, 1.55); /* Bounce */

  /* Steps — for sprite animations */
  transition-timing-function: steps(4, end);
}
```

| Timing Function | Feel                     | Best For                   |
| --------------- | ------------------------ | -------------------------- |
| `ease`          | Natural, smooth          | General use (default)      |
| `ease-out`      | Decelerating             | Enter animations           |
| `ease-in`       | Accelerating             | Exit animations            |
| `ease-in-out`   | Smooth both ends         | Morphing, position changes |
| `linear`        | Constant speed           | Progress bars, loading     |

> [!tip] Recommended Curves
> ```css
> /* Material Design recommended */
> --ease-standard: cubic-bezier(0.4, 0, 0.2, 1);
> --ease-decelerate: cubic-bezier(0, 0, 0.2, 1);     /* enter */
> --ease-accelerate: cubic-bezier(0.4, 0, 1, 1);      /* exit */
> ```

---

## CSS Animations with `@keyframes`

### Syntax

```css
/* Define the animation */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Multi-step animation */
@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

/* Apply the animation */
.element {
  /* Individual properties */
  animation-name: fadeInUp;
  animation-duration: 0.5s;
  animation-timing-function: ease-out;
  animation-delay: 0s;
  animation-iteration-count: 1;         /* or infinite */
  animation-direction: normal;          /* normal, reverse, alternate */
  animation-fill-mode: forwards;        /* none, forwards, backwards, both */
  animation-play-state: running;        /* running, paused */

  /* Shorthand: name duration timing delay iterations direction fill play */
  animation: fadeInUp 0.5s ease-out forwards;
}
```

### `animation-fill-mode`

```css
@keyframes slideIn {
  from { transform: translateX(-100%); }
  to { transform: translateX(0); }
}

.element {
  /* none — returns to original state after animation */
  animation: slideIn 0.5s ease none;

  /* forwards — stays at the LAST keyframe */
  animation: slideIn 0.5s ease forwards;

  /* backwards — applies FIRST keyframe during delay */
  animation: slideIn 0.5s ease 1s backwards;

  /* both — applies forwards AND backwards */
  animation: slideIn 0.5s ease 1s both;
}
```

| Fill Mode   | During Delay      | After Animation  |
| ----------- | ----------------- | ---------------- |
| `none`      | Original styles   | Original styles  |
| `forwards`  | Original styles   | Last keyframe    |
| `backwards` | First keyframe    | Original styles  |
| `both`      | First keyframe    | Last keyframe    |

### Common Animations

```css
/* Spinner */
@keyframes spin {
  to { transform: rotate(360deg); }
}
.spinner {
  animation: spin 1s linear infinite;
  width: 24px;
  height: 24px;
  border: 3px solid #e2e8f0;
  border-top-color: #3b82f6;
  border-radius: 50%;
}

/* Fade in with stagger */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
.list-item {
  opacity: 0;
  animation: fadeIn 0.4s ease forwards;
}
.list-item:nth-child(1) { animation-delay: 0.1s; }
.list-item:nth-child(2) { animation-delay: 0.2s; }
.list-item:nth-child(3) { animation-delay: 0.3s; }

/* Skeleton loading shimmer */
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}
.skeleton {
  background: linear-gradient(
    90deg,
    #f0f0f0 25%,
    #e0e0e0 50%,
    #f0f0f0 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}

/* Bounce */
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}
.bouncing { animation: bounce 0.6s ease infinite; }

/* Shake (error state) */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%, 60% { transform: translateX(-8px); }
  40%, 80% { transform: translateX(8px); }
}
.error { animation: shake 0.4s ease-in-out; }
```

---

## Performance: What's Cheap to Animate?

### The Three Rendering Phases

1. **Layout** (reflow) — recalculates position and size
2. **Paint** — fills pixels (colors, images, text)
3. **Composite** — layers are composed together (GPU)

### Cost of Animating Different Properties

| Triggers                   | Properties                                | Cost     |
| -------------------------- | ----------------------------------------- | -------- |
| Layout + Paint + Composite | `width`, `height`, `margin`, `padding`, `top`, `left` | 🔴 High |
| Paint + Composite          | `color`, `background`, `box-shadow`, `border` | 🟡 Medium |
| Composite ONLY             | `transform`, `opacity`                    | 🟢 Cheap |

```css
/* ❌ BAD — triggers layout recalc every frame */
.bad {
  transition: width 0.3s, left 0.3s, margin 0.3s;
}

/* ✅ GOOD — composite only, GPU-accelerated */
.good {
  transition: transform 0.3s, opacity 0.3s;
}

/* Instead of animating 'left', use translateX */
/* ❌ */ .move { left: 100px; }
/* ✅ */ .move { transform: translateX(100px); }

/* Instead of animating 'width', use scaleX */
/* ❌ */ .grow { width: 200px; }
/* ✅ */ .grow { transform: scaleX(2); }
```

> [!tip] Rule: Only Animate `transform` and `opacity`
> These are the only properties that can be animated on the **compositor thread** (GPU), avoiding the main thread. Everything else requires layout or paint — which is expensive at 60fps.

---

## `will-change`

Hints the browser to prepare for an animation, promoting the element to its own compositor layer.

```css
/* Applied BEFORE the animation starts */
.card {
  will-change: transform;
}

/* Or apply dynamically */
.card:hover {
  will-change: transform;
}
.card:active {
  transform: scale(1.1);
}
```

> [!warning] `will-change` Caution
> - Don't apply to too many elements — each creates a GPU layer (memory cost)
> - Don't use `will-change: all` — too broad
> - Remove it when animation is done (JS: `element.style.willChange = 'auto'`)
> - Only use when you actually have a performance problem

---

## `prefers-reduced-motion`

Respects users who have motion sensitivity (vestibular disorders).

```css
/* Approach 1: Remove animations when user prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

/* Approach 2: Only add motion for users who are OK with it */
.card {
  /* No animation by default */
}

@media (prefers-reduced-motion: no-preference) {
  .card {
    transition: transform 0.3s ease;
  }
  .card:hover {
    transform: translateY(-4px);
  }
}
```

> [!tip] Motion-Safe Approach
> The second approach (progressive enhancement) is better:
> - Base styles have **no motion** — accessible by default
> - Add motion only for users who haven't opted out
> - This is the "reduced motion first" approach

---

## Practical Patterns

### Page Transition

```css
/* Fade in on page load */
@keyframes pageEnter {
  from { opacity: 0; }
  to { opacity: 1; }
}

body {
  animation: pageEnter 0.5s ease;
}
```

### Accordion Toggle

```css
.accordion-content {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.3s ease;
}

.accordion.open .accordion-content {
  grid-template-rows: 1fr;
}

.accordion-content > div {
  overflow: hidden;
}
```

### Progress Bar

```css
@keyframes progress {
  from { width: 0; }
  to { width: 100%; }
}

.progress-bar {
  height: 4px;
  background: #3b82f6;
  animation: progress 2s linear forwards;
}
```

---

## Interview Q&A

### Q1: What properties are cheap to animate and why?

> **A:** `transform` and `opacity` are the only properties that can be animated on the **compositor layer** (GPU) without triggering layout or paint on the main thread. This means they run at 60fps smoothly. Everything else — `width`, `height`, `margin`, `top`, `left`, `color`, `background` — triggers layout recalculation or repaint, which is expensive.

### Q2: What is the difference between `transition` and `animation`?

> **A:** **Transitions** require a trigger (hover, class change) and move between two states (start → end). **Animations** use `@keyframes` for multi-step sequences, can run automatically, loop infinitely, reverse, and don't need a trigger. Use transitions for simple state changes, animations for complex or autonomous motion.

### Q3: What is `animation-fill-mode: forwards`?

> **A:** By default, after an animation ends, the element snaps back to its original styles. `fill-mode: forwards` keeps the element at the **last keyframe's** styles. `backwards` applies the first keyframe during the delay period. `both` combines both behaviors.

### Q4: How do you handle users with motion sensitivity?

> **A:** Use the `prefers-reduced-motion` media query. Either remove motion for users who prefer reduced motion, or (better) only add motion for users who haven't opted out: `@media (prefers-reduced-motion: no-preference) { /* add animations */ }`. This is the "reduced motion first" approach.

### Q5: What is `will-change` and when to use it?

> **A:** `will-change` tells the browser to prepare for an upcoming change, often promoting the element to its own GPU layer. Use it on elements that will be animated with `transform` or `opacity` — but sparingly. Too many `will-change` elements waste GPU memory. Remove it after animation completes.

### Q6: Why should you avoid `transition: all`?

> **A:** It transitions **every** changed property, including potentially expensive ones like `width`, `height`, `padding` that trigger layout. It's also unpredictable — new properties added later will unexpectedly animate. Always be explicit about which properties to transition.

---

## Key Takeaways

> [!note] Animation Performance Rules
> 1. Only animate `transform` and `opacity` for smooth 60fps
> 2. Use `ease-out` for enter animations, `ease-in` for exit
> 3. Keep durations short: 200-500ms for UI, 150-300ms for micro-interactions
> 4. Always respect `prefers-reduced-motion`
> 5. Use `will-change` sparingly, only for known performance bottlenecks
> 6. Avoid `transition: all` — be explicit with properties
> 7. Use `animation-fill-mode: forwards` to persist end state
