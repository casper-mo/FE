# Responsive Navbar (Hamburger Menu)

## Challenge

Build a **responsive navigation bar** with a logo, navigation links, and a hamburger menu icon that appears on mobile. The menu should slide in smoothly on mobile devices.

---

## Requirements

- Logo on the left, nav links on the right
- Hamburger icon appears below `768px`
- Smooth slide-in animation for mobile menu
- Semantic HTML (`<nav>`, `<ul>`, `<li>`)
- Mobile-first CSS approach
- Minimal JavaScript for toggle
- Full keyboard and screen reader support

---

## Solution

### HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsive Navbar</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <header class="header">
    <nav class="navbar" aria-label="Main navigation">
      <a href="/" class="navbar__logo" aria-label="Home">
        <span>MyBrand</span>
      </a>

      <button
        class="navbar__toggle"
        id="navToggle"
        aria-expanded="false"
        aria-controls="navMenu"
        aria-label="Toggle navigation menu"
      >
        <span class="navbar__toggle-bar"></span>
        <span class="navbar__toggle-bar"></span>
        <span class="navbar__toggle-bar"></span>
      </button>

      <ul class="navbar__menu" id="navMenu" role="list">
        <li class="navbar__item">
          <a href="#home" class="navbar__link">Home</a>
        </li>
        <li class="navbar__item">
          <a href="#about" class="navbar__link">About</a>
        </li>
        <li class="navbar__item">
          <a href="#services" class="navbar__link">Services</a>
        </li>
        <li class="navbar__item">
          <a href="#portfolio" class="navbar__link">Portfolio</a>
        </li>
        <li class="navbar__item">
          <a href="#contact" class="navbar__link navbar__link--cta">
            Contact
          </a>
        </li>
      </ul>
    </nav>
  </header>

  <main>
    <section id="home" style="height:100vh; padding-top:80px;">
      <h1>Welcome</h1>
    </section>
  </main>

  <script src="script.js"></script>
</body>
</html>
```

### CSS (Mobile-First)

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
  --nav-bg: #1a1a2e;
  --nav-text: #e0e0e0;
  --nav-accent: #e94560;
  --nav-hover: #0f3460;
  --nav-height: 64px;
  --transition-speed: 0.3s;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
}

/* ========== Header ========== */
.header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  background: var(--nav-bg);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
}

/* ========== Navbar ========== */
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: var(--nav-height);
  padding: 0 1rem;
  max-width: 1200px;
  margin: 0 auto;
}

/* ========== Logo ========== */
.navbar__logo {
  color: var(--nav-accent);
  font-size: 1.5rem;
  font-weight: 700;
  text-decoration: none;
  z-index: 10;
}

/* ========== Hamburger Toggle ========== */
.navbar__toggle {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 36px;
  height: 36px;
  padding: 4px;
  background: transparent;
  border: 2px solid transparent;
  border-radius: 4px;
  cursor: pointer;
  z-index: 10;
}

.navbar__toggle:focus-visible {
  outline: 2px solid var(--nav-accent);
  outline-offset: 2px;
}

.navbar__toggle-bar {
  display: block;
  width: 100%;
  height: 3px;
  background: var(--nav-text);
  border-radius: 2px;
  transition: transform var(--transition-speed), opacity var(--transition-speed);
}

/* Animate hamburger to X */
.navbar__toggle[aria-expanded="true"] .navbar__toggle-bar:nth-child(1) {
  transform: translateY(8px) rotate(45deg);
}

.navbar__toggle[aria-expanded="true"] .navbar__toggle-bar:nth-child(2) {
  opacity: 0;
}

.navbar__toggle[aria-expanded="true"] .navbar__toggle-bar:nth-child(3) {
  transform: translateY(-8px) rotate(-45deg);
}

/* ========== Menu (Mobile Default) ========== */
.navbar__menu {
  position: fixed;
  top: 0;
  right: 0;
  width: min(75vw, 300px);
  height: 100vh;
  padding-top: calc(var(--nav-height) + 1rem);
  background: var(--nav-bg);
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0;
  transform: translateX(100%);
  transition: transform var(--transition-speed) ease-in-out;
  box-shadow: -4px 0 15px rgba(0, 0, 0, 0.2);
}

.navbar__menu.is-open {
  transform: translateX(0);
}

/* ========== Nav Links ========== */
.navbar__link {
  display: block;
  padding: 0.85rem 1.5rem;
  color: var(--nav-text);
  text-decoration: none;
  font-size: 1rem;
  border-left: 3px solid transparent;
  transition: background var(--transition-speed),
              border-color var(--transition-speed);
}

.navbar__link:hover,
.navbar__link:focus-visible {
  background: var(--nav-hover);
  border-left-color: var(--nav-accent);
}

.navbar__link:focus-visible {
  outline: 2px solid var(--nav-accent);
  outline-offset: -2px;
}

.navbar__link--cta {
  margin: 1rem 1.5rem;
  padding: 0.6rem 1.2rem;
  background: var(--nav-accent);
  color: #fff;
  border-radius: 6px;
  text-align: center;
  border-left: none;
}

.navbar__link--cta:hover,
.navbar__link--cta:focus-visible {
  background: #c73650;
  border-left: none;
}

/* ========== Overlay ========== */
.navbar__overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  opacity: 0;
  visibility: hidden;
  transition: opacity var(--transition-speed), visibility var(--transition-speed);
  z-index: 5;
}

.navbar__overlay.is-visible {
  opacity: 1;
  visibility: visible;
}

/* ========== Desktop (768px+) ========== */
@media (min-width: 768px) {
  .navbar__toggle {
    display: none;
  }

  .navbar__menu {
    position: static;
    width: auto;
    height: auto;
    padding-top: 0;
    flex-direction: row;
    align-items: center;
    gap: 0.25rem;
    transform: translateX(0);
    background: transparent;
    box-shadow: none;
  }

  .navbar__link {
    padding: 0.5rem 0.85rem;
    border-left: none;
    border-radius: 4px;
  }

  .navbar__link:hover,
  .navbar__link:focus-visible {
    border-left: none;
  }

  .navbar__link--cta {
    margin: 0;
    margin-left: 0.5rem;
  }

  .navbar__overlay {
    display: none;
  }
}
```

### JavaScript (Toggle Logic)

```js
(() => {
  const toggle = document.getElementById('navToggle');
  const menu = document.getElementById('navMenu');

  // Create overlay element
  const overlay = document.createElement('div');
  overlay.classList.add('navbar__overlay');
  overlay.setAttribute('aria-hidden', 'true');
  document.body.appendChild(overlay);

  function openMenu() {
    toggle.setAttribute('aria-expanded', 'true');
    menu.classList.add('is-open');
    overlay.classList.add('is-visible');
    document.body.style.overflow = 'hidden';

    // Move focus to first link
    const firstLink = menu.querySelector('.navbar__link');
    if (firstLink) firstLink.focus();
  }

  function closeMenu() {
    toggle.setAttribute('aria-expanded', 'false');
    menu.classList.remove('is-open');
    overlay.classList.remove('is-visible');
    document.body.style.overflow = '';
    toggle.focus();
  }

  function toggleMenu() {
    const isOpen = toggle.getAttribute('aria-expanded') === 'true';
    isOpen ? closeMenu() : openMenu();
  }

  toggle.addEventListener('click', toggleMenu);
  overlay.addEventListener('click', closeMenu);

  // Close on Escape
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && toggle.getAttribute('aria-expanded') === 'true') {
      closeMenu();
    }
  });

  // Close on link click (mobile)
  menu.querySelectorAll('.navbar__link').forEach((link) => {
    link.addEventListener('click', () => {
      if (window.innerWidth < 768) closeMenu();
    });
  });

  // Trap focus inside mobile menu
  menu.addEventListener('keydown', (e) => {
    if (e.key !== 'Tab') return;
    const focusable = menu.querySelectorAll('a, button');
    const first = focusable[0];
    const last = focusable[focusable.length - 1];

    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault();
      last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault();
      first.focus();
    }
  });
})();
```

---

## Accessibility Checklist

> [!tip] Key ARIA Attributes
> - `aria-expanded` on the toggle button reflects open/close state
> - `aria-controls="navMenu"` links the button to the menu it controls
> - `aria-label` on the `<nav>` and toggle button for screen readers
> - `role="list"` on `<ul>` restores list semantics when `list-style: none` is used in some screen readers (Safari VoiceOver)

> [!warning] Common Mistakes
> - Forgetting to update `aria-expanded` when toggling
> - Not trapping focus inside the mobile menu when open
> - Missing keyboard support (Escape to close)
> - Using `<div>` instead of `<nav>` and `<button>`
> - Not preventing body scroll when menu overlays content

---

## Interview Talking Points

| Topic | Key Point |
|---|---|
| **Semantic HTML** | `<nav>`, `<ul>`, `<li>`, `<a>` — not div soup |
| **Mobile-first** | Start with mobile styles, add desktop via `@media (min-width)` |
| **CSS-only hamburger** | Transform bars into X using `rotate` + `translateY` |
| **Performance** | `transform` and `opacity` animations are GPU-accelerated |
| **Focus management** | Move focus into menu on open, restore on close |
| **Progressive enhancement** | Menu is accessible even without JS (links visible in DOM) |

---

## Alternative Approaches

### CSS-Only (`:focus-within`)

```css
/* No JS approach — limited but functional */
.navbar__menu:not(:focus-within) {
  transform: translateX(100%);
}

/* Toggle uses a visually-hidden checkbox */
#nav-check:checked ~ .navbar__menu {
  transform: translateX(0);
}
```

> [!note] Trade-off
> CSS-only solutions lack proper `aria-expanded` toggling and focus trapping, making them less accessible. Use JS for production navbars.

### Using `<details>` / `<summary>` (Progressive Enhancement)

```html
<details class="mobile-nav">
  <summary aria-label="Menu">☰</summary>
  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
  </ul>
</details>
```

> [!tip] `<details>` gives you built-in open/close behavior and keyboard support for free. Style it with CSS for a quick prototype.
