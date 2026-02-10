# HTML Forms

## Overview

Forms are the primary way users interact with web applications. Understanding form elements, validation, and the FormData API is essential for every frontend developer.

---

## Input Types

HTML5 introduced many specialized input types that provide **built-in validation** and **mobile-optimized keyboards**.

| Type | Purpose | Mobile Keyboard |
|---|---|---|
| `text` | Generic text input | Standard |
| `email` | Email address (validates format) | Email layout (@ visible) |
| `password` | Masked input | Standard |
| `number` | Numeric input (spinners) | Numeric keypad |
| `tel` | Phone number (no validation) | Phone keypad |
| `url` | URL (validates format) | URL layout (/ visible) |
| `search` | Search field (clear button) | Standard + Search |
| `date` | Date picker | Native date picker |
| `time` | Time picker | Native time picker |
| `datetime-local` | Date + time | Native datetime picker |
| `month` | Month + year | Native month picker |
| `week` | Week + year | Native week picker |
| `range` | Slider | N/A |
| `color` | Color picker | Native color picker |
| `file` | File upload | File browser |
| `checkbox` | Boolean toggle | N/A |
| `radio` | Single choice from a group | N/A |
| `hidden` | Hidden data (sent with form) | N/A |

```html
<input type="email" placeholder="user@example.com">
<input type="number" min="0" max="100" step="5">
<input type="date" min="2026-01-01" max="2026-12-31">
<input type="range" min="0" max="100" value="50">
<input type="color" value="#3498db">
<input type="file" accept=".pdf,.doc" multiple>
```

> [!tip] Use Specific Types
> Always use the most specific input type. It gives you free validation, better mobile UX, and accessibility hints.

---

## Validation Attributes

HTML provides **built-in validation** without JavaScript:

| Attribute | Description | Example |
|---|---|---|
| `required` | Field must be filled | `<input required>` |
| `pattern` | Regex pattern to match | `<input pattern="[A-Za-z]{3,}">` |
| `min` / `max` | Min/max for number/date | `<input type="number" min="1" max="100">` |
| `minlength` / `maxlength` | Character length limits | `<input minlength="3" maxlength="50">` |
| `step` | Increment for number/range | `<input type="number" step="0.01">` |
| `type` (email, url) | Format validation | `<input type="email">` |
| `multiple` | Allow multiple values | `<input type="email" multiple>` |

### Validation Example

```html
<form id="signupForm">
  <label for="username">Username (3-20 chars, letters only):</label>
  <input 
    type="text" 
    id="username"
    name="username"
    required 
    minlength="3" 
    maxlength="20"
    pattern="[A-Za-z]+"
    title="Only letters allowed, 3-20 characters"
  >

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="age">Age (18-120):</label>
  <input type="number" id="age" name="age" min="18" max="120" required>

  <label for="website">Website:</label>
  <input type="url" id="website" name="website" placeholder="https://example.com">

  <button type="submit">Sign Up</button>
</form>
```

> [!note] CSS Pseudo-Classes for Validation
> ```css
> input:valid { border-color: green; }
> input:invalid { border-color: red; }
> input:required { border-left: 3px solid blue; }
> input:optional { border-left: 3px solid gray; }
> input:in-range { background: #e8f5e9; }
> input:out-of-range { background: #ffebee; }
> ```

---

## Constraint Validation API

JavaScript API for programmatic validation:

```javascript
const form = document.getElementById('signupForm');
const username = document.getElementById('username');

// Check if a single field is valid
console.log(username.validity.valid);         // true/false
console.log(username.validity.valueMissing);  // true if required and empty
console.log(username.validity.tooShort);      // true if below minlength
console.log(username.validity.tooLong);       // true if above maxlength
console.log(username.validity.patternMismatch); // true if doesn't match pattern
console.log(username.validity.typeMismatch);  // true for invalid email/url
console.log(username.validity.rangeOverflow); // true if above max
console.log(username.validity.rangeUnderflow);// true if below min
console.log(username.validity.stepMismatch);  // true if doesn't match step

// Programmatic validation
username.checkValidity();    // Returns boolean, fires 'invalid' event if false
username.reportValidity();   // Returns boolean AND shows browser validation UI

// Custom validation message
username.setCustomValidity('Username is already taken');
username.reportValidity();

// Clear custom message (IMPORTANT — must clear or field stays invalid)
username.setCustomValidity('');

// Validate entire form
form.checkValidity();   // Returns false if ANY field is invalid
form.reportValidity();  // Shows validation UI for first invalid field
```

> [!warning] setCustomValidity Gotcha
> After calling `setCustomValidity('error')`, you **must** later call `setCustomValidity('')` to clear it. Otherwise the field will stay invalid even if the user corrects the input.

---

## FormData API

`FormData` provides a way to construct key-value pairs representing form fields and their values.

```javascript
const form = document.getElementById('signupForm');

// Create from form element
const formData = new FormData(form);

// Create manually
const fd = new FormData();
fd.append('username', 'alice');
fd.append('avatar', fileInput.files[0]); // File upload
fd.append('tags', 'javascript');
fd.append('tags', 'html');  // Duplicate keys OK — creates array-like

// Read values
formData.get('username');      // 'alice'
formData.getAll('tags');       // ['javascript', 'html']
formData.has('email');         // true/false

// Modify
formData.set('username', 'bob'); // Replaces all values for 'username'
formData.delete('tags');

// Iterate
for (const [key, value] of formData) {
  console.log(`${key}: ${value}`);
}

// Convert to object
const obj = Object.fromEntries(formData);

// Send with fetch
fetch('/api/signup', {
  method: 'POST',
  body: formData  // Content-Type is set automatically (multipart/form-data)
});

// Send as JSON instead
fetch('/api/signup', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(Object.fromEntries(formData))
});
```

> [!tip] FormData + fetch
> When sending `FormData` with `fetch`, do **not** set `Content-Type` manually. The browser sets it to `multipart/form-data` with the correct boundary.

---

## Form Events

| Event | Fires When | Target |
|---|---|---|
| `submit` | Form is submitted | `<form>` |
| `input` | Value changes (every keystroke) | Input element |
| `change` | Value changes AND element loses focus | Input element |
| `invalid` | Field fails validation | Input element |
| `reset` | Form is reset | `<form>` |
| `focus` / `blur` | Element gains / loses focus | Input element |

```javascript
const form = document.querySelector('form');
const input = document.querySelector('#username');

form.addEventListener('submit', (e) => {
  e.preventDefault(); // Prevent page reload
  const data = new FormData(form);
  console.log('Submitting:', Object.fromEntries(data));
});

input.addEventListener('input', (e) => {
  console.log('Current value:', e.target.value); // Every keystroke
});

input.addEventListener('change', (e) => {
  console.log('Final value:', e.target.value); // On blur after change
});

input.addEventListener('invalid', (e) => {
  e.preventDefault(); // Prevent default browser tooltip
  // Show custom error UI
});
```

---

## Fieldset and Legend

Group related form controls for accessibility and visual organization:

```html
<form>
  <fieldset>
    <legend>Personal Information</legend>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>
    
    <label for="dob">Date of Birth:</label>
    <input type="date" id="dob" name="dob">
  </fieldset>

  <fieldset>
    <legend>Subscription Plan</legend>
    <label>
      <input type="radio" name="plan" value="free"> Free
    </label>
    <label>
      <input type="radio" name="plan" value="pro"> Pro ($9/mo)
    </label>
    <label>
      <input type="radio" name="plan" value="enterprise"> Enterprise ($29/mo)
    </label>
  </fieldset>

  <fieldset disabled>
    <legend>Payment (disabled until plan selected)</legend>
    <label for="card">Card Number:</label>
    <input type="text" id="card" name="card" pattern="\d{16}">
  </fieldset>

  <button type="submit">Subscribe</button>
</form>
```

> [!note] Disabled Fieldset
> Setting `disabled` on a `<fieldset>` disables **all** contained form controls at once. Disabled fields are **not submitted** with the form.

---

## Common Interview Questions

### Q: How do you validate forms without JavaScript?

**A:** Use HTML5 validation attributes: `required`, `pattern`, `min`, `max`, `minlength`, `maxlength`, `type="email"`, `type="url"`. The browser will prevent submission and show error messages automatically. Combine with CSS pseudo-classes (`:valid`, `:invalid`) for visual feedback.

### Q: What's the difference between `input` and `change` events?

**A:** The `input` event fires **immediately** on every change (each keystroke, paste, etc.). The `change` event fires only when the element **loses focus** after its value has changed. For `<select>`, checkboxes, and radio buttons, `change` fires immediately on selection. Use `input` for live validation/search, `change` for final-value processing.

### Q: How do you handle file uploads with FormData?

**A:** Create a `FormData` object, append the file from `input.files[0]`, and send it with `fetch` without setting the `Content-Type` header (the browser sets it automatically with the correct multipart boundary).

```javascript
const formData = new FormData();
formData.append('file', document.querySelector('#fileInput').files[0]);
fetch('/upload', { method: 'POST', body: formData });
```

### Q: What prevents double form submission?

**A:** Disable the submit button after first click, use a boolean flag, or use `AbortController` to cancel duplicate requests. Server-side: use idempotency tokens.

```javascript
form.addEventListener('submit', (e) => {
  const btn = form.querySelector('button[type="submit"]');
  btn.disabled = true;
  btn.textContent = 'Submitting...';
});
```

### Q: What does `novalidate` do?

**A:** Adding `novalidate` to a `<form>` disables all built-in HTML validation, allowing submission regardless of constraint violations. Useful when you handle validation entirely in JavaScript.

---

## Summary

> [!tip] Interview Takeaway
> Know the full spectrum of input types, how to validate without JS, the FormData API for programmatic form handling, and the difference between `input` and `change` events.
