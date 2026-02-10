# Color Contrast and Visual Accessibility

## Why Color Contrast Matters

Approximately **300 million people** have color vision deficiency. Low contrast text is difficult to read for everyone — especially in bright environments, on low-quality displays, or for aging users. WCAG defines minimum contrast ratios.

> [!tip] The Numbers
>
> - **4.5:1** — normal text (< 18pt or < 14pt bold) → WCAG AA
> - **3:1** — large text (≥ 18pt or ≥ 14pt bold) → WCAG AA
> - **3:1** — UI components and graphics → WCAG AA
> - **7:1** — enhanced contrast → WCAG AAA

---

## Understanding Contrast Ratios

The contrast ratio ranges from **1:1** (white on white) to **21:1** (black on white).

```css
/* ❌ FAILS AA (contrast ~2.5:1) */
.low-contrast {
  color: #aaaaaa;
  background: #ffffff;
}

/* ✅ PASSES AA for large text (contrast ~3.5:1) */
.medium-contrast {
  color: #767676;
  background: #ffffff;
}

/* ✅ PASSES AA for all text (contrast ~7:1) */
.high-contrast {
  color: #595959;
  background: #ffffff;
}

/* ✅ PASSES AAA (contrast ~12.6:1) */
.maximum-contrast {
  color: #333333;
  background: #ffffff;
}
```

---

## Common Contrast Failures

### Gray Text Syndrome

```css
/* ❌ Popular but inaccessible */
.placeholder-text {
  color: #c0c0c0; /* 1.6:1 on white — FAILS */
}

.muted-text {
  color: #999999; /* 2.8:1 on white — FAILS */
}

/* ✅ Minimum accessible grays on white */
.muted-text {
  color: #767676; /* 4.5:1 on white — PASSES AA */
}

.secondary-text {
  color: #595959; /* 7:1 on white — PASSES AAA */
}
```

### Colored Backgrounds

```css
/* ❌ White text on light blue — FAILS */
.badge-bad {
  color: white;
  background: #60a5fa; /* 2.4:1 — FAILS */
}

/* ✅ Dark text on light background */
.badge-good {
  color: #1e40af;
  background: #dbeafe; /* 6.3:1 — PASSES */
}

/* ✅ Or white text on dark enough background */
.badge-dark {
  color: white;
  background: #1d4ed8; /* 6.9:1 — PASSES */
}
```

---

## Accessible Color Palette

Design a palette where **every foreground/background combo meets 4.5:1**:

```css
:root {
  /* Safe text colors on white background */
  --text-primary: #111827; /* 16.8:1 on white */
  --text-secondary: #4b5563; /* 7.5:1 on white */
  --text-muted: #6b7280; /* 5.0:1 on white ✅ just above 4.5 */

  /* Safe text colors on dark background (#0f172a) */
  --text-primary-dark: #f8fafc; /* 16.5:1 */
  --text-secondary-dark: #cbd5e1; /* 8.7:1 */
  --text-muted-dark: #94a3b8; /* 4.6:1 ✅ */

  /* Status colors — paired backgrounds */
  --error-text: #991b1b; /* 9.4:1 on #fef2f2 */
  --error-bg: #fef2f2;
  --success-text: #166534; /* 7.2:1 on #f0fdf4 */
  --success-bg: #f0fdf4;
  --warning-text: #854d0e; /* 5.8:1 on #fefce8 */
  --warning-bg: #fefce8;
}
```

---

## Don't Rely on Color Alone

WCAG 1.4.1: Color must **not** be the only visual means of conveying information.

```tsx
// ❌ BAD: Only color indicates status
function StatusBadge({ status }: { status: "active" | "inactive" }) {
  return (
    <span className={status === "active" ? "text-green-600" : "text-red-600"}>
      ●
    </span>
  );
}

// ✅ GOOD: Color + text + icon
function StatusBadge({ status }: { status: "active" | "inactive" }) {
  return (
    <span
      className={`inline-flex items-center gap-1.5 rounded-full px-2.5 py-0.5 text-xs font-medium ${
        status === "active"
          ? "bg-green-50 text-green-700"
          : "bg-red-50 text-red-700"
      }`}
    >
      {status === "active" ? "✓" : "✕"}
      {status === "active" ? "Active" : "Inactive"}
    </span>
  );
}
```

```tsx
// ❌ BAD: Error shown only with red border
<input className={hasError ? 'border-red-500' : 'border-gray-300'} />

// ✅ GOOD: Error shown with color + icon + text
<div>
  <input
    className={hasError ? 'border-red-500' : 'border-gray-300'}
    aria-invalid={hasError}
    aria-describedby={hasError ? 'email-error' : undefined}
  />
  {hasError && (
    <p id="email-error" className="mt-1 flex items-center gap-1 text-sm text-red-600">
      <AlertCircle size={14} />
      Please enter a valid email address
    </p>
  )}
</div>
```

---

## Color Blindness Considerations

| Type                     | Prevalence | Confusion   |
| ------------------------ | ---------- | ----------- |
| Protanopia (no red)      | ~1% of men | Red/green   |
| Deuteranopia (no green)  | ~5% of men | Red/green   |
| Tritanopia (no blue)     | ~0.003%    | Blue/yellow |
| Achromatopsia (no color) | ~0.003%    | All colors  |

### Safe Color Combinations

```css
/* Instead of relying on red/green distinction */

/* ❌ Red vs Green (indistinguishable for ~6% of men) */
.error {
  color: #dc2626;
}
.success {
  color: #16a34a;
}

/* ✅ Use different hues + patterns + labels */
.error {
  color: #dc2626;
  /* Also add icon, underline, or different shape */
}
.success {
  color: #1d4ed8; /* Blue instead of green */
  /* Or keep green but add checkmark icon as secondary indicator */
}
```

---

## Tools for Testing Contrast

| Tool                         | Platform     | Purpose                         |
| ---------------------------- | ------------ | ------------------------------- |
| **WebAIM Contrast Checker**  | Web          | Quick ratio calculation         |
| **Colour Contrast Analyser** | Desktop      | Eyedropper-based checking       |
| **Chrome DevTools**          | Browser      | Built-in contrast ratio display |
| **Stark**                    | Figma plugin | Design-time contrast checking   |
| **axe DevTools**             | Browser      | Automated contrast audit        |
| **Sim Daltonism**            | macOS        | Color blindness simulation      |

### Chrome DevTools Method

```
1. Inspect an element with text
2. Click the color swatch in Styles panel
3. See the contrast ratio displayed
4. Green checkmarks = passes AA/AAA
```

---

## Focus Indicator Contrast

Focus indicators also need sufficient contrast (**3:1** against adjacent colors):

```css
/* ❌ Low contrast focus ring */
button:focus-visible {
  outline: 2px solid #93c5fd; /* Light blue on white — low contrast */
}

/* ✅ High contrast focus ring */
button:focus-visible {
  outline: 2px solid #1d4ed8; /* Dark blue — 7.1:1 on white */
  outline-offset: 2px;
}

/* ✅ Double ring technique for any background */
button:focus-visible {
  outline: 2px solid #1d4ed8;
  outline-offset: 2px;
  box-shadow:
    0 0 0 4px white,
    0 0 0 6px #1d4ed8;
}
```

---

## Key Takeaways

> [!tip] Summary
>
> - **4.5:1** contrast for normal text, **3:1** for large text and UI components.
> - Use tools to check every text color / background combination.
> - **Never rely on color alone** — always pair with text, icons, or patterns.
> - Design for color blindness: avoid red/green as the only distinction.
> - Focus indicators need **3:1** contrast against adjacent colors.
> - The minimum accessible gray on white is approximately `#767676`.
> - Test with Chrome DevTools (color picker shows ratio) and axe/WAVE.
