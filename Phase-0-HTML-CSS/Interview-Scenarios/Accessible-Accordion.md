# Accessible Accordion

## Challenge

Build an **accordion** component that is fully accessible. Demonstrate both the native `<details>/<summary>` approach and a custom ARIA-based solution. Support keyboard navigation, smooth animations, and single-open / multi-open modes.

---

## Approach 1 — Native `<details>` / `<summary>`

> [!tip] Simplest Accessible Accordion
> The `<details>` element provides toggle behavior, keyboard support (Enter/Space), and proper semantics out of the box. Use this when you don't need complex animations or single-open behavior.

### HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Native Accordion</title>
    <link rel="stylesheet" href="accordion.css" />
  </head>
  <body>
    <main class="container">
      <h1>Frequently Asked Questions</h1>

      <div class="accordion" role="region" aria-label="FAQ">
        <details class="accordion__item" name="faq">
          <summary class="accordion__trigger">
            What is an accordion component?
          </summary>
          <div class="accordion__content">
            <p>
              An accordion is a vertically stacked set of interactive headings
              that each reveal a section of content. Users can expand or
              collapse each section independently.
            </p>
          </div>
        </details>

        <details class="accordion__item" name="faq">
          <summary class="accordion__trigger">
            Why should I use semantic HTML?
          </summary>
          <div class="accordion__content">
            <p>
              Semantic HTML provides meaning to your markup, improving
              accessibility for screen readers, SEO for search engines, and
              maintainability for developers. Elements like
              <code>&lt;details&gt;</code> give you built-in behavior.
            </p>
          </div>
        </details>

        <details class="accordion__item" name="faq">
          <summary class="accordion__trigger">
            How do I animate details/summary?
          </summary>
          <div class="accordion__content">
            <p>
              You can animate <code>&lt;details&gt;</code> using the
              <code>interpolate-size: allow-keywords</code> property or the CSS
              Grid <code>grid-template-rows</code> trick for smooth height
              transitions.
            </p>
          </div>
        </details>
      </div>
    </main>
  </body>
</html>
```

> [!note] The `name` Attribute
> Adding the same `name` attribute to multiple `<details>` elements creates **exclusive accordion** behavior (only one open at a time). This is a newer HTML feature with growing browser support.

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
  padding: 2rem;
}

.container {
  max-width: 640px;
  margin: 0 auto;
}

h1 {
  margin-bottom: 1.5rem;
  color: #222;
}

/* ========== Accordion ========== */
.accordion__item {
  border: 1px solid #ddd;
  border-radius: 8px;
  margin-bottom: 0.5rem;
  overflow: hidden;
  background: #fff;
  transition: box-shadow 0.2s;
}

.accordion__item:hover {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.accordion__item[open] {
  border-color: #6c63ff;
}

/* ========== Trigger (Summary) ========== */
.accordion__trigger {
  padding: 1rem 1.25rem;
  font-size: 1rem;
  font-weight: 600;
  color: #333;
  cursor: pointer;
  list-style: none; /* remove default marker */
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background 0.2s;
}

.accordion__trigger::-webkit-details-marker {
  display: none; /* Chrome/Safari marker */
}

.accordion__trigger::marker {
  content: ""; /* Firefox marker */
}

/* Custom chevron */
.accordion__trigger::after {
  content: "";
  width: 10px;
  height: 10px;
  border-right: 2px solid #666;
  border-bottom: 2px solid #666;
  transform: rotate(45deg);
  transition: transform 0.3s ease;
  flex-shrink: 0;
  margin-left: 1rem;
}

[open] > .accordion__trigger::after {
  transform: rotate(-135deg);
}

.accordion__trigger:hover {
  background: #f5f3ff;
}

.accordion__trigger:focus-visible {
  outline: 2px solid #6c63ff;
  outline-offset: -2px;
}

/* ========== Content ========== */
.accordion__content {
  padding: 0 1.25rem 1rem;
  color: #555;
}

.accordion__content p {
  margin-bottom: 0.75rem;
}

/* ========== Smooth Height Animation (Grid Trick) ========== */
.accordion__item {
  /* Enable interpolation for intrinsic sizes */
  interpolate-size: allow-keywords;
}

.accordion__content {
  overflow: hidden;
  height: 0;
  transition:
    height 0.3s ease,
    padding 0.3s ease;
  padding-top: 0;
  padding-bottom: 0;
}

[open] > .accordion__content {
  height: auto;
  padding-top: 0;
  padding-bottom: 1rem;
}
```

---

## Approach 2 — Custom ARIA Accordion

> [!tip] When to Use Custom
> Use a custom accordion when you need full animation control, single-open enforcement across all browsers, or complex interaction patterns.

### HTML

```html
<div class="accordion" role="region" aria-label="FAQ Section">
  <div class="accordion__item">
    <h3>
      <button
        class="accordion__trigger"
        id="accordion-btn-1"
        aria-expanded="false"
        aria-controls="accordion-panel-1"
      >
        <span>What is ARIA?</span>
        <span class="accordion__icon" aria-hidden="true"></span>
      </button>
    </h3>
    <div
      class="accordion__panel"
      id="accordion-panel-1"
      role="region"
      aria-labelledby="accordion-btn-1"
      hidden
    >
      <div class="accordion__panel-inner">
        <p>
          ARIA (Accessible Rich Internet Applications) is a set of attributes
          that make web content more accessible to people using assistive
          technologies.
        </p>
      </div>
    </div>
  </div>

  <div class="accordion__item">
    <h3>
      <button
        class="accordion__trigger"
        id="accordion-btn-2"
        aria-expanded="false"
        aria-controls="accordion-panel-2"
      >
        <span>What is aria-expanded?</span>
        <span class="accordion__icon" aria-hidden="true"></span>
      </button>
    </h3>
    <div
      class="accordion__panel"
      id="accordion-panel-2"
      role="region"
      aria-labelledby="accordion-btn-2"
      hidden
    >
      <div class="accordion__panel-inner">
        <p>
          <code>aria-expanded</code> tells screen readers whether a collapsible
          section is currently open or closed. Toggle between
          <code>true</code> and <code>false</code>.
        </p>
      </div>
    </div>
  </div>

  <div class="accordion__item">
    <h3>
      <button
        class="accordion__trigger"
        id="accordion-btn-3"
        aria-expanded="false"
        aria-controls="accordion-panel-3"
      >
        <span>How does focus management work?</span>
        <span class="accordion__icon" aria-hidden="true"></span>
      </button>
    </h3>
    <div
      class="accordion__panel"
      id="accordion-panel-3"
      role="region"
      aria-labelledby="accordion-btn-3"
      hidden
    >
      <div class="accordion__panel-inner">
        <p>
          Focus should remain on the trigger button after toggling. Arrow keys
          can optionally move between accordion headers.
        </p>
      </div>
    </div>
  </div>
</div>
```

### CSS (Custom Accordion)

```css
.accordion__trigger {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.25rem;
  font-size: 1rem;
  font-weight: 600;
  color: #333;
  background: #fff;
  border: none;
  cursor: pointer;
  text-align: left;
  transition: background 0.2s;
}

.accordion__trigger:hover {
  background: #f5f3ff;
}

.accordion__trigger:focus-visible {
  outline: 2px solid #6c63ff;
  outline-offset: -2px;
}

/* Icon rotation */
.accordion__icon {
  width: 10px;
  height: 10px;
  border-right: 2px solid #666;
  border-bottom: 2px solid #666;
  transform: rotate(45deg);
  transition: transform 0.3s ease;
  flex-shrink: 0;
}

.accordion__trigger[aria-expanded="true"] .accordion__icon {
  transform: rotate(-135deg);
}

/* ========== Panel Animation (max-height trick) ========== */
.accordion__panel {
  overflow: hidden;
  max-height: 0;
  transition: max-height 0.35s ease;
}

.accordion__panel:not([hidden]) {
  max-height: 500px; /* large enough for content */
}

.accordion__panel-inner {
  padding: 0 1.25rem 1rem;
  color: #555;
}
```

### JavaScript

```js
class Accordion {
  constructor(el, options = {}) {
    this.el = el;
    this.singleOpen = options.singleOpen ?? false;
    this.triggers = el.querySelectorAll(".accordion__trigger");

    this.triggers.forEach((trigger) => {
      trigger.addEventListener("click", () => this.toggle(trigger));
    });

    // Optional: Arrow key navigation between triggers
    this.triggers.forEach((trigger, index) => {
      trigger.addEventListener("keydown", (e) => {
        let targetIndex;
        if (e.key === "ArrowDown") {
          e.preventDefault();
          targetIndex = (index + 1) % this.triggers.length;
        } else if (e.key === "ArrowUp") {
          e.preventDefault();
          targetIndex =
            (index - 1 + this.triggers.length) % this.triggers.length;
        } else if (e.key === "Home") {
          e.preventDefault();
          targetIndex = 0;
        } else if (e.key === "End") {
          e.preventDefault();
          targetIndex = this.triggers.length - 1;
        }
        if (targetIndex !== undefined) {
          this.triggers[targetIndex].focus();
        }
      });
    });
  }

  toggle(trigger) {
    const isExpanded = trigger.getAttribute("aria-expanded") === "true";
    const panelId = trigger.getAttribute("aria-controls");
    const panel = document.getElementById(panelId);

    if (this.singleOpen && !isExpanded) {
      this.closeAll();
    }

    trigger.setAttribute("aria-expanded", String(!isExpanded));

    if (isExpanded) {
      panel.setAttribute("hidden", "");
    } else {
      panel.removeAttribute("hidden");
    }
  }

  closeAll() {
    this.triggers.forEach((t) => {
      t.setAttribute("aria-expanded", "false");
      const panel = document.getElementById(t.getAttribute("aria-controls"));
      panel.setAttribute("hidden", "");
    });
  }
}

// Initialize
const accordionEl = document.querySelector(".accordion");
new Accordion(accordionEl, { singleOpen: true });
```

---

## Animation Techniques Compared

### 1. `max-height` Trick

```css
.panel {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.35s ease;
}
.panel.open {
  max-height: 500px; /* must be larger than content */
}
```

> [!warning] Downside
> You must guess a max-height larger than the content. The timing feels off because the transition covers 0→500px even if content is only 100px.

### 2. CSS Grid Trick (Better)

```css
.panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.35s ease;
  overflow: hidden;
}
.panel.open {
  grid-template-rows: 1fr;
}
.panel > .inner {
  min-height: 0;
  overflow: hidden;
}
```

> [!tip] Best CSS-Only Animation
> The grid trick transitions from `0fr` to `1fr`, which smoothly animates the actual content height. No guessing max-height.

### 3. `interpolate-size: allow-keywords` (Newest)

```css
.panel {
  interpolate-size: allow-keywords;
  height: 0;
  overflow: hidden;
  transition: height 0.3s ease;
}
.panel.open {
  height: auto;
}
```

---

## Accessibility Requirements

| Requirement                | Implementation                          |
| -------------------------- | --------------------------------------- |
| Toggle with Enter/Space    | `<button>` provides this free           |
| `aria-expanded` on trigger | `"true"` / `"false"` on click           |
| `aria-controls` on trigger | Points to panel `id`                    |
| `role="region"` on panel   | Groups content semantically             |
| `aria-labelledby` on panel | Points back to trigger `id`             |
| Arrow key navigation       | Optional but recommended (WAI-ARIA APG) |
| Focus stays on trigger     | Don't move focus into panel on toggle   |

> [!tip] WAI-ARIA Authoring Practices
> Follow the [ARIA APG Accordion Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) for the authoritative specification on keyboard interactions and ARIA attributes.
