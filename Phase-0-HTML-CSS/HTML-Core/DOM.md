# The DOM (Document Object Model)

## What is the DOM?

The DOM is a **tree-structured** representation of an HTML document that browsers create in memory. It provides a programming interface (API) for JavaScript to read, manipulate, and respond to changes in the document.

```
document
└── html
    ├── head
    │   ├── title
    │   └── meta
    └── body
        ├── header
        │   └── h1 (text: "Hello")
        ├── main
        │   ├── p (text: "Content")
        │   └── ul
        │       ├── li
        │       └── li
        └── footer
```

> [!note] DOM ≠ HTML
> The DOM can differ from the source HTML:
>
> - Browser fixes invalid HTML (e.g., adds `<tbody>`)
> - JavaScript can modify the DOM dynamically
> - CSS `display: none` hides elements visually but they remain in the DOM

### Node Types

| Type             | Example                             | `nodeType` |
| ---------------- | ----------------------------------- | ---------- |
| Element          | `<div>`, `<p>`, `<span>`            | `1`        |
| Text             | `"Hello World"`                     | `3`        |
| Comment          | `<!-- comment -->`                  | `8`        |
| Document         | `document`                          | `9`        |
| DocumentFragment | `document.createDocumentFragment()` | `11`       |

---

## Selection (Querying the DOM)

```javascript
// By ID — returns single element or null
const el = document.getElementById("app");

// By CSS selector — returns FIRST match or null
const el = document.querySelector(".card:first-child");
const el = document.querySelector('[data-id="123"]');

// By CSS selector — returns ALL matches (static NodeList)
const els = document.querySelectorAll(".card");
els.forEach((card) => card.classList.add("active"));

// By class name — returns live HTMLCollection
const els = document.getElementsByClassName("card");

// By tag name — returns live HTMLCollection
const els = document.getElementsByTagName("p");

// Closest ancestor matching selector (goes UP the tree)
const form = input.closest("form");
const section = el.closest("[data-section]");

// Check if element matches selector
el.matches(".active"); // true/false
```

> [!tip] `querySelector` vs `getElementById`
> `querySelector` is more versatile (any CSS selector) but slightly slower. `getElementById` is the fastest DOM query. For most cases, `querySelector`/`querySelectorAll` are preferred for their flexibility.

### Live vs Static Collections

| Method                     | Returns             | Live?              |
| -------------------------- | ------------------- | ------------------ |
| `querySelectorAll()`       | `NodeList`          | ❌ Static snapshot |
| `getElementsByClassName()` | `HTMLCollection`    | ✅ Live            |
| `getElementsByTagName()`   | `HTMLCollection`    | ✅ Live            |
| `querySelector()`          | `Element` \| `null` | N/A                |

```javascript
// Live collection updates automatically when DOM changes
const items = document.getElementsByClassName("item");
console.log(items.length); // 3

document.body.innerHTML += '<div class="item">New</div>';
console.log(items.length); // 4 — updated automatically!

// Static NodeList does NOT update
const staticItems = document.querySelectorAll(".item");
// staticItems.length remains as it was at query time
```

---

## Traversal

Navigate between DOM nodes:

```javascript
const el = document.querySelector(".target");

// Parent
el.parentNode; // Parent node (any node type)
el.parentElement; // Parent element (null if parent is not element)

// Children
el.children; // HTMLCollection of child ELEMENTS only
el.childNodes; // NodeList of ALL child nodes (including text, comments)
el.firstElementChild; // First child element
el.lastElementChild; // Last child element
el.firstChild; // First child node (might be text/whitespace)

// Siblings
el.nextElementSibling; // Next sibling element
el.previousElementSibling; // Previous sibling element
el.nextSibling; // Next sibling node (might be text)
el.previousSibling; // Previous sibling node

// Ancestor search
el.closest(".container"); // Nearest ancestor matching selector (or self)
```

> [!warning] `childNodes` vs `children`
> `childNodes` includes **text nodes** (whitespace between elements!). `children` returns only **element nodes**. Almost always use `children` or `querySelector` within the element.

---

## Manipulation

### Creating and Inserting Elements

```javascript
// Create
const div = document.createElement("div");
div.className = "card";
div.id = "new-card";
div.textContent = "Hello World";
div.innerHTML = "<strong>Hello</strong> World";

// Append (adds as last child)
parent.appendChild(div);
parent.append(div, "text", anotherElement); // Multiple items, text OK

// Prepend (adds as first child)
parent.prepend(div);

// Insert before a reference element
parent.insertBefore(newEl, referenceEl);

// Insert relative to an element
el.before(newEl); // Before el (as sibling)
el.after(newEl); // After el (as sibling)

// Insert adjacent HTML/text/element
el.insertAdjacentHTML("beforebegin", "<p>Before</p>");
el.insertAdjacentHTML("afterbegin", "<p>First child</p>");
el.insertAdjacentHTML("beforeend", "<p>Last child</p>");
el.insertAdjacentHTML("afterend", "<p>After</p>");

// Replace
parent.replaceChild(newEl, oldEl);
oldEl.replaceWith(newEl);

// Remove
el.remove(); // Modern: removes itself
parent.removeChild(el); // Classic: parent removes child

// Clone
const clone = el.cloneNode(true); // true = deep clone (children too)
const shallow = el.cloneNode(false); // false = only the element itself
```

### Modifying Elements

```javascript
// Text content (safe — no HTML parsing)
el.textContent = "Plain text";

// HTML content (parses HTML — ⚠️ XSS risk with user input)
el.innerHTML = "<strong>Bold</strong>";

// Classes
el.classList.add("active", "visible");
el.classList.remove("hidden");
el.classList.toggle("dark-mode");
el.classList.contains("active"); // true/false
el.classList.replace("old", "new");

// Styles
el.style.color = "red";
el.style.backgroundColor = "#333"; // camelCase
el.style.cssText = "color: red; font-size: 16px;";

// Get computed style (read-only)
const styles = getComputedStyle(el);
console.log(styles.fontSize); // "16px"
```

---

## Attributes & Dataset

```javascript
// Standard attributes
el.getAttribute("href");
el.setAttribute("href", "/new-page");
el.removeAttribute("disabled");
el.hasAttribute("disabled");

// Data attributes (data-*)
// <div data-user-id="42" data-role="admin">
el.dataset.userId; // "42" (camelCase)
el.dataset.role; // "admin"
el.dataset.userId = "99"; // Updates data-user-id attribute

// Boolean attributes
el.disabled = true;
el.hidden = false;
el.checked = true;
```

---

## Event Handling

### addEventListener

```javascript
// Add event listener
el.addEventListener("click", handleClick);
el.addEventListener("click", handleClick, { once: true }); // Auto-removes after first call
el.addEventListener("scroll", handleScroll, { passive: true }); // Better scroll perf

// Remove event listener (must pass same function reference)
el.removeEventListener("click", handleClick);

// Options
el.addEventListener("click", handler, {
  capture: false, // Listen during capture phase
  once: true, // Auto-remove after first invocation
  passive: true, // Won't call preventDefault (perf optimization)
  signal: controller.signal, // AbortController for removal
});

// Abort-based removal
const controller = new AbortController();
el.addEventListener("click", handler, { signal: controller.signal });
controller.abort(); // Removes the listener
```

### Event Bubbling and Capturing

Events flow in three phases:

```
1. CAPTURE PHASE:  document → html → body → ... → target's parent
2. TARGET PHASE:   target element
3. BUBBLE PHASE:   target's parent → ... → body → html → document
```

```javascript
// Default: listens during bubble phase
parent.addEventListener("click", (e) => {
  console.log("Parent bubble");
});

// Capture phase: add { capture: true } or use third arg true
parent.addEventListener(
  "click",
  (e) => {
    console.log("Parent capture");
  },
  true,
);

// Order of output when clicking child:
// 1. "Parent capture" (capture phase, top-down)
// 2. "Parent bubble" (bubble phase, bottom-up)
```

### Event Delegation

Instead of attaching listeners to every child, attach one to the parent:

```javascript
// ❌ Bad: one listener per item (memory waste, doesn't work for dynamic items)
document.querySelectorAll(".item").forEach((item) => {
  item.addEventListener("click", handleClick);
});

// ✅ Good: one listener on parent (event delegation)
document.querySelector(".item-list").addEventListener("click", (e) => {
  const item = e.target.closest(".item");
  if (!item) return; // Click wasn't on an item

  console.log("Clicked item:", item.dataset.id);
});
```

> [!tip] Why Event Delegation
>
> 1. **Memory efficient**: one listener vs hundreds
> 2. **Dynamic elements**: works for items added later
> 3. **Cleaner code**: single point of handling
> 4. Used heavily in React's synthetic event system

### Event Object

```javascript
el.addEventListener("click", (e) => {
  // Target vs CurrentTarget
  e.target; // The ACTUAL element that was clicked (deepest)
  e.currentTarget; // The element the listener is ATTACHED to

  // Position
  e.clientX;
  e.clientY; // Relative to viewport
  e.pageX;
  e.pageY; // Relative to document
  e.offsetX;
  e.offsetY; // Relative to the target element

  // Control
  e.preventDefault(); // Prevent default behavior (e.g., form submit, link navigation)
  e.stopPropagation(); // Stop event from bubbling up
  e.stopImmediatePropagation(); // Stop bubbling AND other listeners on same element

  // Info
  e.type; // "click"
  e.key; // "Enter" (for keyboard events)
  e.code; // "KeyA" (physical key)
  e.which; // Deprecated, use e.button for mouse
  e.button; // 0=left, 1=middle, 2=right
  e.shiftKey; // Boolean
  e.ctrlKey; // Boolean
  e.altKey; // Boolean
  e.metaKey; // Boolean (Cmd on Mac)
});
```

---

## Performance Optimizations

### DocumentFragment

Batch DOM operations to minimize reflows:

```javascript
// ❌ Bad: causes reflow for each append
const list = document.getElementById("list");
for (let i = 0; i < 1000; i++) {
  const li = document.createElement("li");
  li.textContent = `Item ${i}`;
  list.appendChild(li); // Reflow each time!
}

// ✅ Good: one reflow at the end
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
  const li = document.createElement("li");
  li.textContent = `Item ${i}`;
  fragment.appendChild(li); // No reflow — fragment is off-DOM
}
list.appendChild(fragment); // Single reflow
```

### requestAnimationFrame

Synchronize DOM updates with the browser's paint cycle:

```javascript
// ❌ Bad: layout thrashing
elements.forEach((el) => {
  const height = el.offsetHeight; // Read → forces layout
  el.style.height = height * 2 + "px"; // Write → invalidates layout
  // Next read will force another layout!
});

// ✅ Good: batch reads, then batch writes
const heights = elements.map((el) => el.offsetHeight); // Batch reads
requestAnimationFrame(() => {
  elements.forEach((el, i) => {
    el.style.height = heights[i] * 2 + "px"; // Batch writes
  });
});
```

### Reflow vs Repaint

|              | Reflow (Layout)                                               | Repaint                                              |
| ------------ | ------------------------------------------------------------- | ---------------------------------------------------- |
| **Trigger**  | Changes to geometry (size, position, display)                 | Changes to appearance (color, visibility, shadow)    |
| **Cost**     | Expensive (recalculates layout of affected elements)          | Less expensive                                       |
| **Examples** | `width`, `height`, `padding`, `margin`, `display`, `position` | `color`, `background-color`, `box-shadow`, `opacity` |

> [!warning] Forced Synchronous Layout
> Reading layout properties (`offsetHeight`, `getBoundingClientRect()`, `scrollTop`) after writing style changes forces the browser to recalculate layout synchronously. Always batch reads and writes.

---

## Common Interview Questions

### Q: Explain event delegation.

**A:** Event delegation attaches a single event listener to a **parent element** instead of individual listeners on each child. It works because events **bubble up** the DOM from the target to ancestors. In the handler, you check `e.target` (or `e.target.closest()`) to determine which child was interacted with. Benefits: memory efficient, works for dynamically added elements, cleaner code.

### Q: What's the difference between `target` and `currentTarget`?

**A:** `e.target` is the **actual element** that triggered the event (the deepest element clicked). `e.currentTarget` is the element the **event listener is attached to**. With event delegation, `currentTarget` is always the parent, while `target` is the specific child that was clicked.

### Q: What's the difference between `stopPropagation` and `preventDefault`?

**A:** `stopPropagation()` prevents the event from **bubbling up** (or capturing down) to other elements. `preventDefault()` prevents the **browser's default action** for the event (e.g., form submission, link navigation, text selection). They solve different problems and can be used together.

### Q: How would you optimize a lots of DOM manipulation?

**A:**

1. Use `DocumentFragment` to batch insertions
2. Use `requestAnimationFrame` for visual updates
3. Batch reads and writes to avoid layout thrashing
4. Use `textContent` over `innerHTML` when possible (no parsing)
5. Use event delegation instead of per-element listeners
6. Use `display: none` before bulk modifications, then show again
7. Cache DOM references instead of re-querying

### Q: What's the difference between `innerHTML` and `textContent`?

**A:** `innerHTML` parses the string as HTML (creates elements) — vulnerable to XSS if user input is used. `textContent` treats everything as **plain text** (no HTML parsing) — safe from XSS. `textContent` is also faster because the browser doesn't need to invoke the HTML parser.

---

## Summary

> [!tip] Interview Takeaway
> Know the DOM tree structure, efficient querying, event phases (capture → target → bubble), event delegation pattern, `target` vs `currentTarget`, and performance optimization techniques (fragments, rAF, avoiding layout thrashing).
