# Shadow DOM & Web Components

## What Are Web Components?

Web Components are a set of **browser-native** APIs for creating reusable, encapsulated custom HTML elements. They consist of three main technologies:

1. **Custom Elements** — Define new HTML elements
2. **Shadow DOM** — Encapsulated DOM and styling
3. **HTML Templates** — Reusable markup templates (`<template>`, `<slot>`)

> [!note] No Framework Needed
> Web Components are built into the browser. They work with any framework (React, Vue, Angular) or no framework at all.

---

## Custom Elements

### Defining a Custom Element

```javascript
class MyCounter extends HTMLElement {
  constructor() {
    super();
    this.count = 0;
  }

  // Called when element is added to the DOM
  connectedCallback() {
    this.render();
    this.querySelector("button").addEventListener("click", () => {
      this.count++;
      this.render();
    });
  }

  // Called when element is removed from the DOM
  disconnectedCallback() {
    console.log("Counter removed from DOM");
    // Clean up event listeners, observers, intervals, etc.
  }

  // Called when an observed attribute changes
  static get observedAttributes() {
    return ["initial-count", "theme"];
  }

  attributeChangedCallback(name, oldValue, newValue) {
    if (name === "initial-count") {
      this.count = parseInt(newValue) || 0;
      this.render();
    }
  }

  // Called when element is moved to a new document
  adoptedCallback() {
    console.log("Moved to new document (e.g., iframe)");
  }

  render() {
    this.innerHTML = `
      <div class="counter">
        <span>Count: ${this.count}</span>
        <button>Increment</button>
      </div>
    `;
  }
}

// Register the element — name MUST contain a hyphen
customElements.define("my-counter", MyCounter);
```

```html
<!-- Usage -->
<my-counter initial-count="5"></my-counter>
```

### Lifecycle Callbacks

| Callback                                   | When It Fires                    |
| ------------------------------------------ | -------------------------------- |
| `constructor()`                            | Element created (not yet in DOM) |
| `connectedCallback()`                      | Added to the DOM                 |
| `disconnectedCallback()`                   | Removed from the DOM             |
| `attributeChangedCallback(name, old, new)` | Observed attribute changed       |
| `adoptedCallback()`                        | Moved to a new document          |

> [!warning] Naming Rule
> Custom element names **must contain a hyphen** (`-`). This prevents conflicts with current/future standard HTML elements. Examples: `my-button`, `app-header`, `user-card`.

### Extending Built-in Elements

```javascript
class FancyButton extends HTMLButtonElement {
  connectedCallback() {
    this.style.background = "linear-gradient(45deg, #667eea, #764ba2)";
    this.style.color = "white";
    this.style.border = "none";
    this.style.padding = "10px 20px";
    this.style.borderRadius = "5px";
    this.style.cursor = "pointer";
  }
}

customElements.define("fancy-button", FancyButton, { extends: "button" });
```

```html
<!-- Usage: is="" attribute on native element -->
<button is="fancy-button">Click Me</button>
```

> [!warning] Safari Limitation
> Safari does not support `customElements.define` with `{ extends }` (customized built-in elements). Only autonomous custom elements are universally supported.

---

## Shadow DOM

Shadow DOM provides **encapsulation** — styles and DOM structure inside a shadow root are isolated from the outer document.

### Creating a Shadow Root

```javascript
class UserCard extends HTMLElement {
  constructor() {
    super();
    // 'open': shadowRoot accessible via element.shadowRoot
    // 'closed': shadowRoot returns null (true encapsulation)
    const shadow = this.attachShadow({ mode: "open" });

    shadow.innerHTML = `
      <style>
        /* These styles ONLY apply inside the shadow DOM */
        :host {
          display: block;
          border: 1px solid #ddd;
          border-radius: 8px;
          padding: 16px;
          font-family: sans-serif;
        }
        :host(.dark) {
          background: #333;
          color: white;
        }
        :host-context(.theme-dark) {
          background: #222;
          color: #eee;
        }
        h2 {
          color: #3498db;
          margin: 0 0 8px;
        }
        p {
          margin: 0;
          color: #666;
        }
        .avatar {
          width: 64px;
          height: 64px;
          border-radius: 50%;
        }
      </style>
      
      <img class="avatar" />
      <h2></h2>
      <p></p>
    `;
  }

  connectedCallback() {
    const shadow = this.shadowRoot;
    shadow.querySelector("h2").textContent =
      this.getAttribute("name") || "Unknown";
    shadow.querySelector("p").textContent = this.getAttribute("email") || "";
    shadow.querySelector(".avatar").src = this.getAttribute("avatar") || "";
  }
}

customElements.define("user-card", UserCard);
```

```html
<user-card name="Alice" email="alice@example.com" avatar="alice.jpg">
</user-card>

<!-- External styles do NOT bleed into user-card's shadow DOM -->
<style>
  h2 {
    color: red;
  } /* This WON'T affect the h2 inside user-card */
  p {
    font-size: 32px;
  } /* This WON'T affect the p inside user-card */
</style>
```

### Open vs Closed Shadow DOM

| Mode     | `element.shadowRoot`    | Use Case                                            |
| -------- | ----------------------- | --------------------------------------------------- |
| `open`   | Returns the shadow root | Most cases — allows external access                 |
| `closed` | Returns `null`          | Maximum encapsulation (native `<video>`, `<input>`) |

---

## Templates and Slots

### `<template>` Element

Content inside `<template>` is **parsed but not rendered** until cloned:

```html
<template id="card-template">
  <style>
    .card {
      border: 1px solid #ccc;
      padding: 16px;
      border-radius: 8px;
    }
    .card-title {
      font-weight: bold;
      margin-bottom: 8px;
    }
  </style>
  <div class="card">
    <div class="card-title"><slot name="title">Default Title</slot></div>
    <div class="card-body"><slot>Default content goes here</slot></div>
    <div class="card-footer"><slot name="footer"></slot></div>
  </div>
</template>
```

### `<slot>` Element

Slots define **injection points** where users can project their own content:

```javascript
class InfoCard extends HTMLElement {
  constructor() {
    super();
    const shadow = this.attachShadow({ mode: "open" });
    const template = document.getElementById("card-template");
    shadow.appendChild(template.content.cloneNode(true));
  }
}

customElements.define("info-card", InfoCard);
```

```html
<!-- Usage with slots -->
<info-card>
  <span slot="title">Custom Title</span>
  <p>This goes into the default slot (card body)</p>
  <small slot="footer">Footer content</small>
</info-card>

<!-- Without slots (uses defaults) -->
<info-card></info-card>
```

### Slot Events

```javascript
// Listen for slot content changes
const slot = shadow.querySelector('slot[name="title"]');
slot.addEventListener("slotchange", (e) => {
  const assigned = slot.assignedNodes();
  console.log("Slot content changed:", assigned);
});
```

---

## CSS in Shadow DOM

### CSS Pseudo-Classes and Pseudo-Elements

```css
/* :host — styles the custom element itself */
:host {
  display: block;
  margin: 10px;
}

/* :host() — conditional styling based on host attributes/classes */
:host(.large) {
  font-size: 1.5rem;
}
:host([disabled]) {
  opacity: 0.5;
  pointer-events: none;
}

/* :host-context() — style based on ancestor context */
:host-context(.dark-theme) {
  background: #333;
  color: white;
}

/* ::slotted() — style slotted (projected) content */
::slotted(h2) {
  color: navy;
}
::slotted(.highlight) {
  background: yellow;
}

/* Note: ::slotted only works for direct children, not nested */
```

### `::part()` — External Styling of Shadow DOM

```javascript
class StyledCard extends HTMLElement {
  constructor() {
    super();
    const shadow = this.attachShadow({ mode: "open" });
    shadow.innerHTML = `
      <div part="container">
        <h2 part="title">Title</h2>
        <p part="body">Body text</p>
      </div>
    `;
  }
}
customElements.define("styled-card", StyledCard);
```

```css
/* External CSS can style exposed parts */
styled-card::part(title) {
  color: purple;
  font-size: 2rem;
}
styled-card::part(body) {
  color: gray;
}
styled-card::part(container) {
  padding: 20px;
  border: 2px solid purple;
}
```

### CSS Custom Properties (Theming)

CSS custom properties **do** penetrate the shadow boundary:

```css
/* External: set theme variables */
:root {
  --card-bg: white;
  --card-color: #333;
  --card-border: #ddd;
}

/* Inside shadow DOM: use them */
:host {
  background: var(--card-bg, white);
  color: var(--card-color, #333);
  border: 1px solid var(--card-border, #ddd);
}
```

> [!tip] Theming Strategy
> Use CSS custom properties for theming Web Components. They're the only CSS values that cross the shadow boundary naturally.

---

## Pros and Cons vs React Components

| Aspect                | Web Components                    | React Components                 |
| --------------------- | --------------------------------- | -------------------------------- |
| **Browser support**   | Native (no build step)            | Requires build tools             |
| **Encapsulation**     | True style isolation (Shadow DOM) | CSS Modules / CSS-in-JS (opt-in) |
| **Interoperability**  | Works with any framework          | React ecosystem only             |
| **Developer tooling** | Limited                           | Excellent (DevTools, HMR)        |
| **State management**  | Manual (attributes, properties)   | Hooks, context, state libraries  |
| **Reactivity**        | Manual DOM updates                | Virtual DOM diffing              |
| **Server rendering**  | Limited (Declarative Shadow DOM)  | Full SSR/SSG support             |
| **Community**         | Smaller ecosystem                 | Massive ecosystem                |
| **Bundle size**       | Zero runtime                      | React runtime (~40KB gzipped)    |

> [!note] When to Choose Web Components
>
> - Building a **design system** shared across React, Vue, Angular, and vanilla projects
> - Creating **micro-frontends** that must be framework-agnostic
> - Publishing **embeddable widgets** (chat widgets, embedded forms)
> - When you need **true style encapsulation**

---

## Common Interview Questions

### Q: What are Web Components?

**A:** Web Components are a set of browser-native APIs for creating reusable, encapsulated custom HTML elements. They consist of three technologies: **Custom Elements** (define new HTML tags), **Shadow DOM** (encapsulated DOM and styles), and **HTML Templates** (`<template>` and `<slot>` for reusable markup). They work without any framework.

### Q: What is Shadow DOM and why is it useful?

**A:** Shadow DOM creates an isolated DOM tree attached to an element. Styles inside the shadow root don't leak out, and external styles don't leak in (except CSS custom properties). This provides true **style encapsulation** — unlike CSS Modules or BEM, it's enforced by the browser. It's useful for reusable components that shouldn't be affected by page styles.

### Q: What's the difference between open and closed shadow DOM?

**A:** With `mode: 'open'`, you can access the shadow root via `element.shadowRoot` from JavaScript. With `mode: 'closed'`, `element.shadowRoot` returns `null`, making the internals truly private. Most custom elements use `open` mode. Native elements like `<video>` and `<input type="range">` use closed shadow DOM.

### Q: How do slots work in Web Components?

**A:** Slots (`<slot>`) define placeholder positions in a component's shadow DOM where consumers can inject their own content. Named slots (`<slot name="header">`) accept content with matching `slot="header"` attribute. The default slot (unnamed) receives any content without a `slot` attribute. If no content is provided, the slot's default content is shown.

### Q: Can external CSS style shadow DOM content?

**A:** By default, no — that's the point of encapsulation. However, there are three ways to allow it: (1) **CSS custom properties** cross the shadow boundary, (2) **`::part()` pseudo-element** styles elements with a `part` attribute, (3) **`::slotted()` pseudo-element** styles projected content. Also, inherited properties like `font-family` and `color` can cascade into the shadow DOM.

---

## Complete Example

```javascript
class TodoItem extends HTMLElement {
  static get observedAttributes() {
    return ["text", "done"];
  }

  constructor() {
    super();
    const shadow = this.attachShadow({ mode: "open" });
    shadow.innerHTML = `
      <style>
        :host {
          display: flex;
          align-items: center;
          gap: 8px;
          padding: 8px 12px;
          border-bottom: 1px solid var(--border-color, #eee);
        }
        :host([done]) .text {
          text-decoration: line-through;
          opacity: 0.6;
        }
        .text { flex: 1; }
        button {
          background: none;
          border: 1px solid #e74c3c;
          color: #e74c3c;
          cursor: pointer;
          border-radius: 4px;
          padding: 4px 8px;
        }
      </style>
      <input type="checkbox" part="checkbox" />
      <span class="text" part="text"></span>
      <button part="delete">Delete</button>
    `;
  }

  connectedCallback() {
    const shadow = this.shadowRoot;
    const checkbox = shadow.querySelector("input");
    const deleteBtn = shadow.querySelector("button");

    checkbox.checked = this.hasAttribute("done");
    shadow.querySelector(".text").textContent = this.getAttribute("text");

    checkbox.addEventListener("change", () => {
      this.toggleAttribute("done", checkbox.checked);
      this.dispatchEvent(
        new CustomEvent("toggle", {
          detail: { done: checkbox.checked },
          bubbles: true,
        }),
      );
    });

    deleteBtn.addEventListener("click", () => {
      this.dispatchEvent(new CustomEvent("delete", { bubbles: true }));
      this.remove();
    });
  }

  attributeChangedCallback(name, oldVal, newVal) {
    if (!this.shadowRoot) return;
    if (name === "text") {
      this.shadowRoot.querySelector(".text").textContent = newVal;
    }
    if (name === "done") {
      this.shadowRoot.querySelector("input").checked =
        this.hasAttribute("done");
    }
  }
}

customElements.define("todo-item", TodoItem);
```

```html
<todo-item text="Learn Web Components"></todo-item>
<todo-item text="Build a project" done></todo-item>
```

> [!tip] Interview Takeaway
> Understand the three pillars (custom elements, shadow DOM, templates/slots), lifecycle callbacks, style encapsulation, and when Web Components are preferred over framework components. Know the `::part()` and CSS custom property strategies for theming.
