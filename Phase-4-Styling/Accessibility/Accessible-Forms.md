# Accessible Forms: Labels, Errors, Live Regions

## Why Form Accessibility Matters

Forms are the **primary interaction point** for users — sign ups, logins, checkouts, searches. Inaccessible forms lock out screen reader users, keyboard users, and users with cognitive disabilities.

> [!tip] The Foundation
> Every input needs a **label**, every error needs to be **programmatically associated** with its field, and status changes need to be **announced** to assistive technology.

---

## Labels

### Visible Labels (Preferred)

```tsx
// ✅ Explicit label with htmlFor
<div className="field">
  <label htmlFor="email" className="text-sm font-medium text-gray-700">
    Email address
  </label>
  <input
    id="email"
    type="email"
    className="mt-1 block w-full rounded-md border px-3 py-2"
  />
</div>

// ✅ Implicit label (wrapping)
<label className="block">
  <span className="text-sm font-medium text-gray-700">Email address</span>
  <input
    type="email"
    className="mt-1 block w-full rounded-md border px-3 py-2"
  />
</label>
```

> [!warning] Placeholder Is NOT a Label
> Placeholders disappear when typing, have poor contrast, and aren't reliably announced by screen readers. **Always use a visible `<label>`**.

```tsx
// ❌ BAD: Placeholder as only label
<input type="email" placeholder="Email address" />

// ✅ GOOD: Label + placeholder
<label htmlFor="email">Email address</label>
<input id="email" type="email" placeholder="you@example.com" />
```

### Hidden Labels (When Visually Unnecessary)

```tsx
// Search input with visible icon — label still needed for AT
<div className="relative">
  <label htmlFor="search" className="sr-only">
    Search
  </label>
  <SearchIcon
    className="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400"
    aria-hidden="true"
  />
  <input
    id="search"
    type="search"
    placeholder="Search..."
    className="pl-10 pr-4 py-2 rounded-lg border"
  />
</div>
```

```css
/* sr-only utility — visually hidden but accessible */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

---

## Required Fields

```tsx
// ✅ Indicate required visually AND programmatically
<label htmlFor="name">
  Full name <span className="text-red-500" aria-hidden="true">*</span>
</label>
<input
  id="name"
  required
  aria-required="true"
  className="mt-1 block w-full rounded-md border px-3 py-2"
/>

// Form-level hint
<p className="text-sm text-gray-500 mb-4">
  Fields marked with <span className="text-red-500">*</span> are required.
</p>
```

---

## Error Handling

### `aria-invalid` and `aria-describedby`

```tsx
interface FieldProps {
  id: string;
  label: string;
  error?: string;
  required?: boolean;
}

function Field({
  id,
  label,
  error,
  required,
  ...props
}: FieldProps & React.InputHTMLAttributes<HTMLInputElement>) {
  const errorId = `${id}-error`;
  const hintId = `${id}-hint`;

  return (
    <div className="space-y-1">
      <label htmlFor={id} className="block text-sm font-medium text-gray-700">
        {label}
        {required && (
          <span className="text-red-500 ml-0.5" aria-hidden="true">
            *
          </span>
        )}
      </label>
      <input
        id={id}
        required={required}
        aria-required={required}
        aria-invalid={error ? true : undefined}
        aria-describedby={
          [error && errorId, props["aria-describedby"]]
            .filter(Boolean)
            .join(" ") || undefined
        }
        className={`block w-full rounded-lg border px-3 py-2 text-sm ${
          error
            ? "border-red-500 text-red-900 focus:border-red-500 focus:ring-red-500"
            : "border-gray-300 focus:border-blue-500 focus:ring-blue-500"
        }`}
        {...props}
      />
      {error && (
        <p
          id={errorId}
          className="flex items-center gap-1 text-sm text-red-600"
          role="alert"
        >
          <AlertCircleIcon size={14} aria-hidden="true" />
          {error}
        </p>
      )}
    </div>
  );
}
```

### Screen Reader Experience

```
Without proper association:
  SR: "Edit text" → user doesn't know what field this is

With label + error:
  SR: "Full name, required, edit text, invalid entry, Name must be at least 2 characters"

  Breakdown:
  - "Full name" → from <label>
  - "required" → from aria-required
  - "edit text" → input role
  - "invalid entry" → from aria-invalid
  - "Name must be at least 2 characters" → from aria-describedby → error message
```

---

## `aria-errormessage` (Modern Alternative)

```tsx
// aria-errormessage points to the error element (only read when aria-invalid is true)
<input
  id="email"
  aria-invalid={!!error}
  aria-errormessage={error ? "email-error" : undefined}
/>;
{
  error && (
    <p id="email-error" className="text-sm text-red-600">
      {error}
    </p>
  );
}
```

> [!tip] `aria-describedby` vs `aria-errormessage`
> `aria-describedby` is always announced. `aria-errormessage` is only announced when `aria-invalid="true"`. `aria-describedby` has better support currently — use it as the safer choice.

---

## Live Regions for Form Status

```tsx
// Announce form submission results
function ContactForm() {
  const [status, setStatus] = useState<
    "idle" | "submitting" | "success" | "error"
  >("idle");

  return (
    <form onSubmit={handleSubmit}>
      {/* ... form fields ... */}

      <button type="submit" disabled={status === "submitting"}>
        {status === "submitting" ? "Sending..." : "Send Message"}
      </button>

      {/* Live region — always in DOM, content changes trigger announcement */}
      <div aria-live="polite" aria-atomic="true" className="mt-4">
        {status === "submitting" && (
          <p className="text-blue-600">Sending your message...</p>
        )}
        {status === "success" && (
          <p className="text-green-600">Message sent successfully!</p>
        )}
        {status === "error" && (
          <p className="text-red-600" role="alert">
            Failed to send message. Please try again.
          </p>
        )}
      </div>
    </form>
  );
}
```

---

## Error Summary (Top of Form)

After submission, show a summary linking to each field with errors:

```tsx
function ErrorSummary({ errors }: { errors: Record<string, string> }) {
  const summaryRef = useRef<HTMLDivElement>(null);
  const errorEntries = Object.entries(errors);

  useEffect(() => {
    if (errorEntries.length > 0) {
      summaryRef.current?.focus();
    }
  }, [errorEntries.length]);

  if (errorEntries.length === 0) return null;

  return (
    <div
      ref={summaryRef}
      tabIndex={-1}
      role="alert"
      className="rounded-lg border border-red-300 bg-red-50 p-4 mb-6 outline-none focus:ring-2 focus:ring-red-500"
    >
      <h2 className="text-sm font-semibold text-red-800">
        There{" "}
        {errorEntries.length === 1
          ? "is 1 error"
          : `are ${errorEntries.length} errors`}
      </h2>
      <ul className="mt-2 list-disc pl-5 text-sm text-red-700">
        {errorEntries.map(([field, message]) => (
          <li key={field}>
            <a href={`#${field}`} className="underline hover:no-underline">
              {message}
            </a>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

> [!tip] Error Summary Pattern
> Focus the error summary on submission failure. Each error is a link that jumps to the corresponding field. This pattern is recommended by the **GOV.UK Design System**.

---

## Grouping Related Fields

```tsx
// ✅ Use <fieldset> and <legend> for related inputs
<fieldset>
  <legend className="text-sm font-semibold text-gray-900 mb-3">
    Shipping Address
  </legend>
  <div className="space-y-4">
    <Field id="street" label="Street address" required />
    <div className="grid grid-cols-2 gap-4">
      <Field id="city" label="City" required />
      <Field id="zip" label="ZIP code" required />
    </div>
  </div>
</fieldset>

// ✅ Radio groups
<fieldset>
  <legend className="text-sm font-semibold text-gray-900 mb-2">
    Payment method
  </legend>
  <div className="space-y-2">
    <label className="flex items-center gap-2">
      <input type="radio" name="payment" value="card" />
      Credit card
    </label>
    <label className="flex items-center gap-2">
      <input type="radio" name="payment" value="paypal" />
      PayPal
    </label>
  </div>
</fieldset>
```

---

## Autocomplete Attribute

```tsx
// Help browsers and password managers auto-fill correctly
<input id="name" autoComplete="name" />
<input id="email" type="email" autoComplete="email" />
<input id="phone" type="tel" autoComplete="tel" />
<input id="address" autoComplete="street-address" />
<input id="city" autoComplete="address-level2" />
<input id="zip" autoComplete="postal-code" />
<input id="cc-number" autoComplete="cc-number" />
<input id="password" type="password" autoComplete="new-password" />
```

---

## Key Takeaways

> [!tip] Summary
>
> - Every input needs a **`<label>`** — placeholder is not a substitute.
> - Use `aria-invalid` + `aria-describedby` to connect error messages to fields.
> - Show an **error summary** at the top of the form, focused on submission failure.
> - Use `aria-live="polite"` for form status updates (submitting, success, error).
> - Group related fields with `<fieldset>` + `<legend>`.
> - Use `autocomplete` attributes for better UX and accessibility.
> - Required: indicate visually (asterisk) AND programmatically (`required`, `aria-required`).
