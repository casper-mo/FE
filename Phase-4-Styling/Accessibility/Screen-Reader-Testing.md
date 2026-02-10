# Screen Reader Testing

## Why Test with Screen Readers?

Automated tools (axe, Lighthouse) catch ~30-40% of accessibility issues. The rest require **manual testing with actual assistive technology**. Screen readers are how blind and low-vision users experience your app.

> [!tip] The Minimum
> Test with at least one screen reader. The most common combinations: **NVDA + Chrome** (Windows) and **VoiceOver + Safari** (macOS/iOS).

---

## Screen Reader Basics

### NVDA (Windows — Free)

Download from [nvaccess.org](https://www.nvaccess.org/download/)

| Action                   | Shortcut                                 |
| ------------------------ | ---------------------------------------- |
| Start/Stop NVDA          | `Ctrl + Alt + N`                         |
| Stop speaking            | `Ctrl`                                   |
| Read next item           | `↓` or `Tab`                             |
| Read previous item       | `↑` or `Shift + Tab`                     |
| Activate/click           | `Enter` or `Space`                       |
| Read headings list       | `NVDA + F7` → Headings tab               |
| Navigate by heading      | `H` (next), `Shift + H` (prev)           |
| Navigate by landmark     | `D` (next), `Shift + D` (prev)           |
| Navigate by link         | `K` (next visited), `U` (next unvisited) |
| Navigate by form field   | `F` (next), `Shift + F` (prev)           |
| Read current line        | `NVDA + L`                               |
| Read all from cursor     | `NVDA + ↓`                               |
| Toggle browse/focus mode | `NVDA + Space`                           |

### VoiceOver (macOS — Built-in)

| Action                        | Shortcut                        |
| ----------------------------- | ------------------------------- |
| Toggle VoiceOver              | `Cmd + F5`                      |
| Read next item                | `VO + →` (VO = `Ctrl + Option`) |
| Read previous item            | `VO + ←`                        |
| Activate/click                | `VO + Space`                    |
| Open Rotor (navigate by type) | `VO + U`                        |
| Navigate by heading           | Rotor → Headings → `↑/↓`        |
| Read current element          | `VO + F3`                       |
| Read all from cursor          | `VO + A`                        |
| Toggle cursor tracking        | `VO + Shift + F3`               |

---

## Testing Checklist

### Page Load

```markdown
- [ ] Page title announced correctly
- [ ] Language is announced (set via `lang="en"`)
- [ ] Skip link works and moves focus to main content
- [ ] Landmarks are properly identified (header, nav, main, footer)
```

### Navigation

```markdown
- [ ] All links announce their destination
- [ ] Navigation is labeled ("Main navigation", "Footer navigation")
- [ ] Headings create a logical outline (test with heading navigation)
- [ ] Current page is indicated in navigation (aria-current="page")
```

### Interactive Elements

```markdown
- [ ] Buttons announce their label and role
- [ ] Form inputs announce their label
- [ ] Required fields are announced
- [ ] Error messages are announced when they appear
- [ ] Dropdown menus announce open/closed state
- [ ] Modals trap focus and announce title
- [ ] Tab panels announce selected state and switch correctly
- [ ] Toggle buttons announce pressed/not pressed state
```

### Dynamic Content

```markdown
- [ ] Loading states are announced ("Loading...", "Content loaded")
- [ ] Toast notifications are announced
- [ ] Form submission results are announced
- [ ] Search results count is announced
- [ ] Infinite scroll new content is accessible
```

---

## Common Issues and Fixes

### 1. Missing Accessible Names

```tsx
// ❌ Screen reader says: "button"
<button><SearchIcon /></button>

// ✅ Screen reader says: "Search, button"
<button aria-label="Search">
  <SearchIcon aria-hidden="true" />
</button>
```

### 2. Images Without Alt Text

```tsx
// ❌ Screen reader says: "hero-banner-2024.jpg, image"
<img src="/hero-banner-2024.jpg" />

// ✅ Screen reader says: "Team collaborating in modern office, image"
<img src="/hero-banner-2024.jpg" alt="Team collaborating in modern office" />

// ✅ Decorative image — screen reader skips it
<img src="/decorative-dots.svg" alt="" />
```

### 3. Dynamic Content Not Announced

```tsx
// ❌ Screen reader doesn't know results changed
function Search() {
  return (
    <div>
      <input type="search" />
      <div>{results.length} results</div>
    </div>
  );
}

// ✅ Live region announces changes
function Search() {
  return (
    <div>
      <input type="search" aria-describedby="search-status" />
      <div id="search-status" aria-live="polite" aria-atomic="true">
        {results.length} results found
      </div>
    </div>
  );
}
```

### 4. Modals Don't Trap Focus

```tsx
// ❌ Focus escapes behind the modal
<div className="modal-overlay">
  <div className="modal">
    <h2>Confirm Delete</h2>
    <button>Cancel</button>
    <button>Delete</button>
  </div>
</div>

// ✅ Use native <dialog> or Radix Dialog
<dialog ref={dialogRef}>
  <h2>Confirm Delete</h2>
  <button>Cancel</button>
  <button>Delete</button>
</dialog>
```

### 5. Custom Select Not Accessible

```tsx
// ❌ Custom dropdown invisible to screen readers
<div className="dropdown" onClick={toggle}>
  <span>{selected}</span>
  {isOpen && (
    <ul className="dropdown-list">
      {options.map((opt) => (
        <li onClick={() => select(opt)}>{opt}</li>
      ))}
    </ul>
  )}
</div>;

// ✅ Use Radix Select or native <select> with proper ARIA
import * as Select from "@radix-ui/react-select";

<Select.Root>
  <Select.Trigger aria-label="Choose a fruit">
    <Select.Value placeholder="Select a fruit" />
  </Select.Trigger>
  <Select.Content>
    {options.map((opt) => (
      <Select.Item key={opt} value={opt}>
        <Select.ItemText>{opt}</Select.ItemText>
      </Select.Item>
    ))}
  </Select.Content>
</Select.Root>;
```

---

## Live Regions

Live regions announce dynamic content changes without moving focus:

```tsx
// Types of live regions
<div aria-live="polite">
  {/* Waits for current speech to finish before announcing */}
  {statusMessage}
</div>

<div aria-live="assertive">
  {/* Interrupts current speech — use for urgent errors only */}
  {criticalError}
</div>

// role shortcuts
<div role="status">  {/* = aria-live="polite" + aria-atomic="true" */}
  Saving...
</div>

<div role="alert">   {/* = aria-live="assertive" + aria-atomic="true" */}
  Error: connection lost
</div>

// aria-atomic — announce the entire region, not just changed parts
<div aria-live="polite" aria-atomic="true">
  Showing {count} of {total} items
</div>
```

> [!warning] Live Region Timing
> Live regions must be in the DOM **before** content changes. If you render the live region and its content at the same time, screen readers may miss the announcement.

```tsx
// ❌ BAD: Region created with content — may not announce
{
  error && <div role="alert">{error}</div>;
}

// ✅ GOOD: Region always present, content changes
<div role="alert">
  {error || ""} {/* Empty when no error */}
</div>;
```

---

## Testing Workflow

```
1. Turn on screen reader (NVDA: Ctrl+Alt+N, VoiceOver: Cmd+F5)
2. Navigate with Tab through the page — is everything reachable?
3. Navigate by headings (H key) — is the outline logical?
4. Navigate by landmarks (D key) — are regions labeled?
5. Test all interactive components with keyboard
6. Submit a form with errors — are errors announced?
7. Open/close modals — is focus trapped and returned?
8. Check dynamic content — are updates announced?
9. Turn off screen reader and verify nothing broke visually
```

---

## Key Takeaways

> [!tip] Summary
>
> - Automated tools catch ~30-40% of issues. **Manual screen reader testing is essential**.
> - Test with **NVDA + Chrome** (Windows) or **VoiceOver + Safari** (macOS).
> - Use the checklist: page load → navigation → interactive elements → dynamic content.
> - Fix the top issues: missing labels, no alt text, unannounced dynamic content, focus traps.
> - Live regions (`aria-live`) must exist in DOM **before** content changes.
> - `role="alert"` = assertive (interrupts). `role="status"` = polite (waits).
> - Navigate by headings, landmarks, and form fields — not just Tab.
