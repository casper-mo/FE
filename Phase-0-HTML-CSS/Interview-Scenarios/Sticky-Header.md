# Sticky Header with Scroll Behavior

## Challenge

Implement a **sticky header** that stays at the top on scroll, hides on scroll down, shows on scroll up, transitions its background on scroll, and supports smooth anchor scrolling — with the best performance approach using `IntersectionObserver`.

---

## Requirements

- `position: sticky` for the header
- Show on scroll up, hide on scroll down
- Background changes from transparent to solid after scrolling
- Use `IntersectionObserver` instead of scroll listeners for performance
- Smooth scrolling for anchor links

---

## Complete Solution

### HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Sticky Header</title>
    <link rel="stylesheet" href="sticky-header.css" />
  </head>
  <body>
    <!-- Sentinel element for IntersectionObserver -->
    <div class="scroll-sentinel" aria-hidden="true"></div>

    <header class="header" id="header">
      <nav class="header__nav" aria-label="Main navigation">
        <a href="#" class="header__logo">Brand</a>
        <ul class="header__links" role="list">
          <li><a href="#home">Home</a></li>
          <li><a href="#features">Features</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#pricing">Pricing</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section id="home" class="section section--hero">
        <h1>Welcome to Our Site</h1>
        <p>Scroll down to see the sticky header behavior.</p>
      </section>

      <section id="features" class="section">
        <h2>Features</h2>
        <p>
          Our amazing features listed here. The header transitions to a solid
          background as you scroll past the hero section.
        </p>
      </section>

      <section id="about" class="section section--alt">
        <h2>About Us</h2>
        <p>
          Information about our company. The header hides when you scroll down
          and reappears when you scroll up.
        </p>
      </section>

      <section id="pricing" class="section">
        <h2>Pricing</h2>
        <p>
          Pricing plans and options. Notice the smooth scrolling when clicking
          nav links above.
        </p>
      </section>

      <section id="contact" class="section section--alt">
        <h2>Contact</h2>
        <p>
          Get in touch with us. The header uses IntersectionObserver for maximum
          performance — no scroll event listeners.
        </p>
      </section>
    </main>

    <script src="sticky-header.js"></script>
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
  --header-h: 64px;
  --header-bg: rgba(26, 26, 46, 0);
  --header-bg-solid: rgba(26, 26, 46, 0.97);
  --accent: #e94560;
  --text-light: #eee;
  --transition: 0.3s ease;
}

html {
  scroll-behavior: smooth;
  /* Offset for sticky header on anchor scroll */
  scroll-padding-top: var(--header-h);
}

body {
  font-family:
    system-ui,
    -apple-system,
    sans-serif;
  line-height: 1.6;
  color: #333;
}

/* ========== Scroll Sentinel ========== */
.scroll-sentinel {
  position: absolute;
  top: 0;
  left: 0;
  width: 1px;
  height: 1px;
  pointer-events: none;
}

/* ========== Header ========== */
.header {
  position: sticky;
  top: 0;
  z-index: 1000;
  height: var(--header-h);
  background: var(--header-bg);
  transition:
    background var(--transition),
    transform var(--transition),
    box-shadow var(--transition);
}

/* Scrolled state: solid background + shadow */
.header.is-scrolled {
  background: var(--header-bg-solid);
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.2);
}

/* Hidden state: slide up */
.header.is-hidden {
  transform: translateY(-100%);
}

/* ========== Nav ========== */
.header__nav {
  max-width: 1200px;
  margin: 0 auto;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 1.5rem;
}

.header__logo {
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--accent);
  text-decoration: none;
}

.header__links {
  display: flex;
  gap: 1.5rem;
  list-style: none;
}

.header__links a {
  color: var(--text-light);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.95rem;
  transition: color 0.2s;
}

.header__links a:hover {
  color: var(--accent);
}

.header__links a:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
  border-radius: 2px;
}

/* ========== Sections ========== */
.section {
  min-height: 100vh;
  padding: 6rem 2rem 4rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.section--hero {
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  color: #fff;
}

.section--alt {
  background: #f0f0f5;
}

.section h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
}
.section h2 {
  font-size: 2rem;
  margin-bottom: 1rem;
}
.section p {
  max-width: 600px;
  color: inherit;
  opacity: 0.85;
}
```

### JavaScript

```js
(() => {
  const header = document.getElementById("header");
  const sentinel = document.querySelector(".scroll-sentinel");

  // ==================================================
  // 1. Background transition using IntersectionObserver
  // ==================================================
  const bgObserver = new IntersectionObserver(
    ([entry]) => {
      // Sentinel is OUT of view → user has scrolled down
      header.classList.toggle("is-scrolled", !entry.isIntersecting);
    },
    {
      threshold: 0,
      rootMargin: "0px",
    },
  );

  bgObserver.observe(sentinel);

  // ==================================================
  // 2. Show/hide on scroll direction
  // ==================================================
  let lastScrollY = window.scrollY;
  let ticking = false;

  function updateHeader() {
    const currentY = window.scrollY;
    const isScrollingDown = currentY > lastScrollY;
    const isPastThreshold = currentY > 100; // don't hide at top

    if (isScrollingDown && isPastThreshold) {
      header.classList.add("is-hidden");
    } else {
      header.classList.remove("is-hidden");
    }

    lastScrollY = currentY;
    ticking = false;
  }

  window.addEventListener(
    "scroll",
    () => {
      if (!ticking) {
        requestAnimationFrame(updateHeader);
        ticking = true;
      }
    },
    { passive: true },
  );

  // ==================================================
  // 3. Active link highlighting with IntersectionObserver
  // ==================================================
  const sections = document.querySelectorAll(".section[id]");
  const navLinks = document.querySelectorAll(".header__links a");

  const sectionObserver = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          const id = entry.target.getAttribute("id");
          navLinks.forEach((link) => {
            link.style.color =
              link.getAttribute("href") === `#${id}` ? "#e94560" : "";
          });
        }
      });
    },
    {
      rootMargin: "-50% 0px -50% 0px",
    },
  );

  sections.forEach((section) => sectionObserver.observe(section));
})();
```

---

## Performance: `IntersectionObserver` vs Scroll Listener

| Aspect                        |       `scroll` Event       |    `IntersectionObserver`    |
| ----------------------------- | :------------------------: | :--------------------------: |
| Fires                         |  Every single scroll tick  | Only at crossing thresholds  |
| Main thread blocking          | ⚠️ Yes (if not throttled)  | ✅ No — runs off main thread |
| Needs `requestAnimationFrame` |            Yes             |              No              |
| Battery impact                |           Higher           |            Lower             |
| Best for                      | Scroll direction detection |      Visibility changes      |

> [!tip] Hybrid Approach
> Use `IntersectionObserver` for **visibility-based** changes (background transition, active links) and a throttled `scroll` listener with `requestAnimationFrame` for **direction-based** changes (show/hide). This gives you the best of both worlds.

---

## Alternative: Pure `IntersectionObserver` (No Scroll Listener)

```js
// Direction detection via multiple sentinels
const topSentinel = document.createElement("div");
topSentinel.style.cssText = "position:absolute;top:100px;height:1px;width:1px;";
document.body.prepend(topSentinel);

const directionObserver = new IntersectionObserver(
  ([entry]) => {
    // When top sentinel re-enters viewport → scrolling up
    if (entry.isIntersecting) {
      header.classList.remove("is-hidden");
    }
  },
  { threshold: 0 },
);

directionObserver.observe(topSentinel);
```

> [!warning] Limitation
> Pure `IntersectionObserver` is harder to use for scroll direction. The sentinel approach works for simple cases but isn't as precise as the scroll listener + `rAF` combo.

---

## `scroll-behavior: smooth`

```css
html {
  scroll-behavior: smooth;
  /* Compensate for sticky header height */
  scroll-padding-top: 64px;
}
```

> [!tip] `scroll-padding-top` Is Essential
> Without it, anchor links scroll the target behind the sticky header. Set it equal to your header height.

### Respecting User Preferences

```css
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
  .header {
    transition: none;
  }
}
```

---

## Interview Talking Points

| Topic                      | Key Point                                                                       |
| -------------------------- | ------------------------------------------------------------------------------- |
| **sticky vs fixed**        | `sticky` stays in flow, `fixed` is removed from flow                            |
| **Performance**            | `IntersectionObserver` for visibility, `rAF`-throttled scroll for direction     |
| **`passive: true`**        | Tells browser the listener won't call `preventDefault()`, improving scroll perf |
| **scroll-padding-top**     | Prevents anchors from hiding behind the sticky header                           |
| **prefers-reduced-motion** | Disable animations for users who request it                                     |
| **transform: translateY**  | GPU-accelerated hide/show, no layout reflow                                     |
