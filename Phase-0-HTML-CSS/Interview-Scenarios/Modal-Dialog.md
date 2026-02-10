# Modal / Dialog with Overlay

## Challenge

Build a **modal dialog** with a backdrop overlay. Support closing on overlay click, Escape key, focus trapping, and open/close animation. Demonstrate both `<dialog>` native and custom approaches.

---

## Approach 1 — Native `<dialog>` Element (Recommended)

> [!tip] Modern Best Practice
> The `<dialog>` element gives you modality, focus trapping, Escape-to-close, and backdrop for free. Always prefer this in modern projects.

### HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Native Dialog Modal</title>
  <link rel="stylesheet" href="dialog.css" />
</head>
<body>

  <button id="openBtn" class="btn btn--primary">Open Modal</button>

  <dialog
    id="myDialog"
    class="modal"
    aria-labelledby="dialogTitle"
    aria-describedby="dialogDesc"
  >
    <div class="modal__content">
      <header class="modal__header">
        <h2 id="dialogTitle" class="modal__title">Confirm Action</h2>
        <button
          class="modal__close"
          id="closeBtn"
          aria-label="Close dialog"
        >
          &times;
        </button>
      </header>

      <div class="modal__body" id="dialogDesc">
        <p>Are you sure you want to proceed with this action?
        This cannot be undone.</p>
      </div>

      <footer class="modal__footer">
        <button class="btn btn--secondary" id="cancelBtn">Cancel</button>
        <button class="btn btn--primary" id="confirmBtn">Confirm</button>
      </footer>
    </div>
  </dialog>

  <script src="dialog.js"></script>
</body>
</html>
```

### CSS

```css
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --modal-bg: #fff;
  --modal-radius: 12px;
  --modal-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  --modal-max-w: 480px;
  --overlay-bg: rgba(0, 0, 0, 0.5);
  --accent: #6c63ff;
  --transition: 0.25s ease;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  min-height: 100vh;
  display: grid;
  place-items: center;
  background: #f5f5f5;
}

/* ========== Button ========== */
.btn {
  padding: 0.6rem 1.4rem;
  font-size: 0.95rem;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background var(--transition), transform var(--transition);
}

.btn:active { transform: scale(0.97); }

.btn--primary {
  background: var(--accent);
  color: #fff;
}

.btn--primary:hover { background: #5a52d5; }

.btn--secondary {
  background: #e0e0e0;
  color: #333;
}

.btn--secondary:hover { background: #d0d0d0; }

/* ========== Dialog / Modal ========== */
.modal {
  border: none;
  border-radius: var(--modal-radius);
  padding: 0;
  max-width: var(--modal-max-w);
  width: 90vw;
  box-shadow: var(--modal-shadow);
  background: var(--modal-bg);

  /* Animation */
  opacity: 0;
  transform: translateY(-20px) scale(0.95);
  transition: opacity var(--transition),
              transform var(--transition),
              display var(--transition) allow-discrete,
              overlay var(--transition) allow-discrete;
}

/* Open state */
.modal[open] {
  opacity: 1;
  transform: translateY(0) scale(1);
}

/* Starting style for entry animation (CSS discrete transitions) */
@starting-style {
  .modal[open] {
    opacity: 0;
    transform: translateY(-20px) scale(0.95);
  }
}

/* Backdrop */
.modal::backdrop {
  background: var(--overlay-bg);
  opacity: 0;
  transition: opacity var(--transition),
              display var(--transition) allow-discrete,
              overlay var(--transition) allow-discrete;
}

.modal[open]::backdrop {
  opacity: 1;
}

@starting-style {
  .modal[open]::backdrop {
    opacity: 0;
  }
}

/* ========== Modal Inner Structure ========== */
.modal__content {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1.5rem;
}

.modal__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.modal__title {
  font-size: 1.25rem;
  color: #222;
}

.modal__close {
  width: 36px;
  height: 36px;
  display: grid;
  place-items: center;
  background: transparent;
  border: none;
  font-size: 1.5rem;
  color: #666;
  cursor: pointer;
  border-radius: 50%;
  transition: background var(--transition);
}

.modal__close:hover { background: #f0f0f0; }
.modal__close:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.modal__body {
  color: #555;
  line-height: 1.6;
}

.modal__footer {
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
  padding-top: 0.5rem;
}

/* ========== Prevent body scroll ========== */
body:has(dialog[open]) {
  overflow: hidden;
}
```

### JavaScript

```js
const dialog = document.getElementById('myDialog');
const openBtn = document.getElementById('openBtn');
const closeBtn = document.getElementById('closeBtn');
const cancelBtn = document.getElementById('cancelBtn');
const confirmBtn = document.getElementById('confirmBtn');

// Open as modal (gives backdrop + focus trap + Escape)
openBtn.addEventListener('click', () => {
  dialog.showModal();
});

// Close handlers
closeBtn.addEventListener('click', () => dialog.close());
cancelBtn.addEventListener('click', () => dialog.close('cancel'));
confirmBtn.addEventListener('click', () => dialog.close('confirm'));

// Close on backdrop click
dialog.addEventListener('click', (e) => {
  // The dialog element itself is the backdrop
  if (e.target === dialog) {
    dialog.close();
  }
});

// Handle close result
dialog.addEventListener('close', () => {
  console.log('Dialog closed with:', dialog.returnValue);
});
```

---

## Approach 2 — Custom Modal (No `<dialog>`)

> [!note] When You Need This
> Use a custom modal when you need full control over animations, or when targeting older browsers. You must manually handle focus trapping, Escape key, and body scroll prevention.

```html
<div
  class="custom-overlay"
  id="customOverlay"
  aria-hidden="true"
>
  <div
    class="custom-modal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="customTitle"
    aria-describedby="customDesc"
    tabindex="-1"
  >
    <header class="custom-modal__header">
      <h2 id="customTitle">Custom Modal</h2>
      <button class="modal__close" id="customClose" aria-label="Close">&times;</button>
    </header>
    <div id="customDesc" class="custom-modal__body">
      <p>This is a fully custom modal with manual accessibility handling.</p>
    </div>
    <footer class="custom-modal__footer">
      <button class="btn btn--secondary" data-close>Cancel</button>
      <button class="btn btn--primary" data-close>OK</button>
    </footer>
  </div>
</div>
```

```css
/* ========== Custom Overlay ========== */
.custom-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: grid;
  place-items: center;
  z-index: 9999;

  opacity: 0;
  visibility: hidden;
  transition: opacity 0.25s ease, visibility 0.25s ease;
}

.custom-overlay.is-open {
  opacity: 1;
  visibility: visible;
}

/* ========== Custom Modal ========== */
.custom-modal {
  background: #fff;
  border-radius: 12px;
  width: 90vw;
  max-width: 480px;
  padding: 1.5rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  transform: translateY(-20px) scale(0.95);
  transition: transform 0.25s ease;
}

.custom-overlay.is-open .custom-modal {
  transform: translateY(0) scale(1);
}
```

```js
class Modal {
  constructor(overlayEl) {
    this.overlay = overlayEl;
    this.modal = overlayEl.querySelector('[role="dialog"]');
    this.previousFocus = null;

    // Bind events
    this.overlay.addEventListener('click', (e) => {
      if (e.target === this.overlay) this.close();
    });

    this.overlay.querySelectorAll('[data-close]').forEach((btn) => {
      btn.addEventListener('click', () => this.close());
    });

    overlayEl.querySelector('#customClose')
      ?.addEventListener('click', () => this.close());

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.isOpen()) this.close();
    });

    // Focus trap
    this.modal.addEventListener('keydown', (e) => this._trapFocus(e));
  }

  open() {
    this.previousFocus = document.activeElement;
    this.overlay.classList.add('is-open');
    this.overlay.setAttribute('aria-hidden', 'false');
    document.body.style.overflow = 'hidden';
    this.modal.focus();
  }

  close() {
    this.overlay.classList.remove('is-open');
    this.overlay.setAttribute('aria-hidden', 'true');
    document.body.style.overflow = '';
    if (this.previousFocus) this.previousFocus.focus();
  }

  isOpen() {
    return this.overlay.classList.contains('is-open');
  }

  _trapFocus(e) {
    if (e.key !== 'Tab') return;
    const focusable = this.modal.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    const first = focusable[0];
    const last = focusable[focusable.length - 1];

    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault();
      last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault();
      first.focus();
    }
  }
}

// Usage
const modal = new Modal(document.getElementById('customOverlay'));
document.getElementById('openCustom').addEventListener('click', () => modal.open());
```

---

## Accessibility Checklist

> [!tip] Required ARIA for Custom Modals
> - `role="dialog"` on the modal container
> - `aria-modal="true"` tells assistive tech this is a modal
> - `aria-labelledby` pointing to the heading `id`
> - `aria-describedby` pointing to the body content `id`
> - `aria-hidden="true"` on the overlay when closed

> [!warning] Focus Management Rules
> 1. **On open:** Move focus to the modal (or its first focusable element)
> 2. **While open:** Trap Tab/Shift+Tab within the modal
> 3. **On close:** Return focus to the trigger element
> 4. **Escape key:** Must close the modal

---

## Native `<dialog>` vs Custom Modal

| Feature | `<dialog>` | Custom |
|---------|:---:|:---:|
| Focus trapping | ✅ Built-in | ❌ Manual |
| Escape to close | ✅ Built-in | ❌ Manual |
| Backdrop | ✅ `::backdrop` | ❌ Manual |
| `aria-modal` semantics | ✅ Automatic | ❌ Manual |
| Body scroll lock | ❌ Manual | ❌ Manual |
| Animation control | ⚠️ Limited | ✅ Full control |
| Browser support | ✅ 96%+ | ✅ 100% |

> [!tip] Interview Answer
> *"I prefer the native `<dialog>` element because it handles focus trapping, Escape key, and backdrop automatically. I only build a custom modal when I need full animation control or must support very old browsers."*
