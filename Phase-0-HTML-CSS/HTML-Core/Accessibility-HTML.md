# Accessibility in HTML

## Overview

Web accessibility (a11y) ensures that websites are usable by **everyone**, including people with visual, auditory, motor, or cognitive disabilities. It starts with semantic HTML and is enhanced with ARIA when needed.

> [!note] The First Rule of ARIA
> **Don't use ARIA if you can use a native HTML element.** Native elements have built-in keyboard support, focus management, and screen reader announcements.

---

## Native Accessibility of Semantic HTML

Semantic elements provide accessibility **for free**:

| Element                   | Built-in Behavior                                              |
| ------------------------- | -------------------------------------------------------------- |
| `<button>`                | Focusable, activatable with Enter/Space, announced as "button" |
| `<a href>`                | Focusable, activatable with Enter, announced as "link"         |
| `<input>`                 | Focusable, appropriate keyboard behavior per type              |
| `<select>`                | Keyboard navigable, announced options                          |
| `<nav>`                   | Creates navigation landmark                                    |
| `<main>`                  | Creates main landmark                                          |
| `<header>`                | Creates banner landmark                                        |
| `<footer>`                | Creates contentinfo landmark                                   |
| `<h1>`–`<h6>`             | Creates heading hierarchy for navigation                       |
| `<label>`                 | Associates text with form control                              |
| `<fieldset>` / `<legend>` | Groups related controls with a label                           |

### Bad vs Good

```html
<!-- ❌ Bad: div as button -->
<div class="btn" onclick="submit()">Submit</div>
<!-- Not focusable, no keyboard support, not announced as button -->

<!-- ✅ Good: native button -->
<button type="submit">Submit</button>
<!-- Focusable, Enter/Space activates, announced as "Submit, button" -->

<!-- ❌ Bad: no label association -->
<span>Email:</span>
<input type="email" />

<!-- ✅ Good: explicit label -->
<label for="email">Email:</label>
<input type="email" id="email" />

<!-- ✅ Also good: implicit label -->
<label>
  Email:
  <input type="email" />
</label>
```

---

## ARIA Roles

ARIA roles define **what an element is** for assistive technology.

### Landmark Roles

| Role                   | Equivalent Element       | Purpose              |
| ---------------------- | ------------------------ | -------------------- |
| `role="banner"`        | `<header>` (top-level)   | Site-wide header     |
| `role="navigation"`    | `<nav>`                  | Navigation links     |
| `role="main"`          | `<main>`                 | Primary content      |
| `role="complementary"` | `<aside>`                | Supporting content   |
| `role="contentinfo"`   | `<footer>` (top-level)   | Footer information   |
| `role="search"`        | `<search>`               | Search functionality |
| `role="form"`          | `<form>` (with name)     | Form region          |
| `role="region"`        | `<section>` (with label) | Generic landmark     |

### Widget Roles

```html
<!-- Custom button (only if <button> can't be used) -->
<div
  role="button"
  tabindex="0"
  aria-pressed="false"
  onclick="toggle()"
  onkeydown="handleKey(event)"
>
  Toggle Dark Mode
</div>

<!-- Dialog / Modal -->
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Confirm Delete</h2>
  <p>Are you sure you want to delete this item?</p>
  <button>Cancel</button>
  <button>Delete</button>
</div>

<!-- Alert (announced immediately) -->
<div role="alert">Error: Invalid email address.</div>

<!-- Tabs -->
<div role="tablist" aria-label="Settings tabs">
  <button role="tab" aria-selected="true" aria-controls="panel-1">
    General
  </button>
  <button role="tab" aria-selected="false" aria-controls="panel-2">
    Security
  </button>
</div>
<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">
  General settings content...
</div>
```

> [!warning] Don't Overuse Roles
> Adding `role="button"` to a `<div>` doesn't give it keyboard support or focus. You must **also** add `tabindex="0"`, keyboard event handlers, and appropriate ARIA states manually. Just use `<button>`.

---

## ARIA States

States describe the **current condition** of an element (they change dynamically):

| State           | Purpose                               | Example                                    |
| --------------- | ------------------------------------- | ------------------------------------------ |
| `aria-expanded` | Whether a collapsible section is open | Dropdown menus, accordions                 |
| `aria-selected` | Whether an item is selected           | Tabs, list items                           |
| `aria-checked`  | Whether a checkbox/radio is checked   | Custom checkboxes                          |
| `aria-hidden`   | Whether element is hidden from AT     | Decorative icons, hidden modals            |
| `aria-disabled` | Whether element is disabled           | Disabled buttons (still focusable)         |
| `aria-pressed`  | Whether a toggle button is pressed    | Toggle switches                            |
| `aria-current`  | Current item in a set                 | `aria-current="page"` for current nav link |
| `aria-busy`     | Whether a region is being updated     | Loading states                             |
| `aria-invalid`  | Whether field has an error            | Form validation                            |

```html
<!-- Accordion -->
<button aria-expanded="false" aria-controls="section1">
  FAQ: What is ARIA?
</button>
<div id="section1" hidden>
  ARIA (Accessible Rich Internet Applications) is a set of attributes...
</div>

<script>
  const btn = document.querySelector("button");
  const section = document.getElementById("section1");

  btn.addEventListener("click", () => {
    const isExpanded = btn.getAttribute("aria-expanded") === "true";
    btn.setAttribute("aria-expanded", !isExpanded);
    section.hidden = isExpanded;
  });
</script>
```

> [!tip] `aria-hidden="true"` vs `hidden` vs `display: none`
>
> - `hidden` / `display: none`: hidden from **everyone** (visual + AT)
> - `aria-hidden="true"`: hidden from **AT only** (still visible on screen — use for decorative elements)
> - `visibility: hidden`: hidden visually, still takes up space, hidden from AT

---

## ARIA Properties

Properties describe **relationships** and provide labels:

### Labelling

```html
<!-- aria-label: invisible label (for icons, no visible text) -->
<button aria-label="Close dialog">
  <svg><!-- X icon --></svg>
</button>

<!-- aria-labelledby: use existing visible text as label -->
<h2 id="cart-heading">Shopping Cart</h2>
<section aria-labelledby="cart-heading">
  <!-- Cart content -->
</section>

<!-- aria-describedby: additional description -->
<label for="password">Password</label>
<input
  type="password"
  id="password"
  aria-describedby="password-help password-error"
/>
<p id="password-help">Must be at least 8 characters.</p>
<p id="password-error" role="alert" hidden>Password is too weak.</p>
```

| Property           | Purpose                                                            |
| ------------------ | ------------------------------------------------------------------ |
| `aria-label`       | Provides an invisible text label                                   |
| `aria-labelledby`  | Points to element(s) that label this element (space-separated IDs) |
| `aria-describedby` | Points to element(s) providing additional description              |
| `aria-controls`    | Identifies the element(s) controlled by this element               |
| `aria-owns`        | Defines parent-child relationships not in DOM order                |
| `aria-live`        | Defines a live region for dynamic updates                          |
| `aria-atomic`      | Whether the entire region or just changes are announced            |
| `aria-relevant`    | What types of changes to announce                                  |

> [!note] Priority Order for Labels
> Screen readers use this priority: `aria-labelledby` > `aria-label` > `<label>` > `title` > placeholder

---

## Live Regions

Live regions announce **dynamic content changes** to screen readers without moving focus.

```html
<!-- Polite: announced when user is idle (most common) -->
<div aria-live="polite" aria-atomic="true">
  <!-- Content updates here will be announced -->
</div>

<!-- Assertive: interrupts current speech immediately -->
<div aria-live="assertive">
  <!-- Only for urgent messages: errors, time-sensitive alerts -->
</div>

<!-- Role shortcuts -->
<div role="status">...</div>
<!-- Equivalent to aria-live="polite" -->
<div role="alert">...</div>
<!-- Equivalent to aria-live="assertive" -->
<div role="log">...</div>
<!-- aria-live="polite" for sequential info -->
<div role="timer">...</div>
<!-- For countdown timers -->
```

### Practical Example: Form Submission Status

```html
<form id="contactForm">
  <input type="email" required />
  <button type="submit">Send</button>
</form>

<!-- Live region must exist in DOM BEFORE content is injected -->
<div id="status" role="status" aria-live="polite"></div>

<script>
  document
    .getElementById("contactForm")
    .addEventListener("submit", async (e) => {
      e.preventDefault();
      const status = document.getElementById("status");

      status.textContent = "Sending message...";

      try {
        await fetch("/api/contact", {
          method: "POST",
          body: new FormData(e.target),
        });
        status.textContent = "Message sent successfully!";
      } catch {
        status.textContent = "Failed to send. Please try again.";
      }
    });
</script>
```

> [!warning] Live Region Must Exist First
> The live region element must be **in the DOM before** you inject content. If you dynamically create the element and add content at the same time, screen readers may not announce it.

---

## Tab Order & Focus Management

### tabindex

| Value           | Behavior                                                      |
| --------------- | ------------------------------------------------------------- |
| Not set         | Element follows natural tab order (only interactive elements) |
| `tabindex="0"`  | Element is focusable in **natural** DOM order                 |
| `tabindex="-1"` | Element is focusable **programmatically** only (not via Tab)  |
| `tabindex="1+"` | ⚠️ Element gets custom tab order position — **AVOID**         |

```html
<!-- Make a div focusable (custom widget) -->
<div tabindex="0" role="button">Custom Button</div>

<!-- Focusable only via JavaScript (for focus management) -->
<h2 tabindex="-1" id="section-title">New Section</h2>

<script>
  // After dynamic navigation, move focus to section title
  document.getElementById("section-title").focus();
</script>
```

> [!warning] Never Use Positive tabindex
> `tabindex="1"`, `tabindex="2"`, etc. override the natural tab order and create a confusing experience. It's nearly impossible to maintain across a complex page. Use DOM order instead.

### Focus Management in SPAs

When navigating between "pages" in a SPA (React, Vue, Angular), focus doesn't move automatically:

```javascript
// After route change, move focus to the main heading
function onRouteChange() {
  const heading = document.querySelector("main h1");
  if (heading) {
    heading.setAttribute("tabindex", "-1");
    heading.focus();
  }
}

// Focus trapping in modals
function trapFocus(modal) {
  const focusable = modal.querySelectorAll(
    'a[href], button, input, textarea, select, [tabindex]:not([tabindex="-1"])',
  );
  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  modal.addEventListener("keydown", (e) => {
    if (e.key === "Tab") {
      if (e.shiftKey && document.activeElement === first) {
        e.preventDefault();
        last.focus();
      } else if (!e.shiftKey && document.activeElement === last) {
        e.preventDefault();
        first.focus();
      }
    }
    if (e.key === "Escape") {
      closeModal();
    }
  });

  first.focus();
}
```

---

## Common Interview Questions

### Q: When should you use ARIA?

**A:** Use ARIA only when native HTML cannot provide the needed semantics. Examples: custom dropdown menus, tabs, modals, tree views, or live-updating content. The first rule of ARIA: **don't use ARIA if a native HTML element can do the job.** ARIA adds semantics but not behavior — you still need to implement keyboard interactions and focus management manually.

### Q: What is tabindex and how does it work?

**A:** `tabindex` controls whether and how an element participates in keyboard tab navigation.

- **Not set**: only natively interactive elements (links, buttons, inputs) are tabbable
- **`tabindex="0"`**: makes any element tabbable in natural DOM order
- **`tabindex="-1"`**: makes an element focusable via JavaScript only (not Tab key)
- **Positive values**: set a specific tab order (should be **avoided** — use DOM order instead)

### Q: How do you make a modal accessible?

**A:**

1. Use `role="dialog"` and `aria-modal="true"`
2. Label with `aria-labelledby` pointing to the modal title
3. Trap focus inside the modal (Tab should cycle within)
4. Move focus to the first interactive element (or close button)
5. Close on Escape key
6. Return focus to the triggering element when modal closes
7. Use `aria-hidden="true"` on background content

### Q: What's the difference between `aria-label` and `aria-labelledby`?

**A:** `aria-label` provides an invisible string label directly. `aria-labelledby` references the ID of another visible element whose text becomes the label. Use `aria-labelledby` when a visible label already exists; use `aria-label` when there's no visible text (like icon buttons). `aria-labelledby` takes priority over `aria-label`.

### Q: How do screen readers navigate headings?

**A:** Screen reader users can press `H` to jump between headings, or `1`–`6` to jump to a specific heading level. This makes proper heading hierarchy (`h1` → `h2` → `h3`) critical — don't skip levels, don't use headings just for styling.

---

## Quick Accessibility Checklist

- [ ] All images have meaningful `alt` text (or `alt=""` for decorative)
- [ ] All form inputs have associated `<label>` elements
- [ ] Color is not the only means of conveying information
- [ ] Sufficient color contrast (4.5:1 for normal text, 3:1 for large)
- [ ] All functionality is keyboard accessible
- [ ] Focus order is logical
- [ ] Skip navigation link is provided
- [ ] Page has proper heading hierarchy
- [ ] Dynamic content changes are announced (live regions)
- [ ] Modals trap focus and are dismissible with Escape

> [!tip] Interview Takeaway
> Lead with "use native semantic HTML first". Demonstrate understanding of ARIA roles, states, and properties. Know focus management, live regions, and the specific patterns for common widgets (modals, tabs, accordions).
