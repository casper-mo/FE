# WCAG 2.1 AA Guidelines

## What Is WCAG?

The **Web Content Accessibility Guidelines (WCAG)** are the international standard for making web content accessible to people with disabilities. Version 2.1 is the current stable standard, organized around four principles: **POUR**.

> [!tip] WCAG 2.1 AA
> Level AA is the **legal standard** in most jurisdictions (ADA, EAA, Section 508). It's the target for virtually all web projects. Level A is the minimum; AAA is aspirational.

---

## POUR Principles

### 1. Perceivable

Users must be able to **perceive** the information presented.

| Criterion | Level | Requirement |
|---|---|---|
| 1.1.1 Non-text Content | A | All images, icons, and media have text alternatives |
| 1.2.1 Audio/Video Alternatives | A | Captions for video, transcripts for audio |
| 1.2.5 Audio Description | AA | Video has audio descriptions for visual-only content |
| 1.3.1 Info and Relationships | A | Structure conveyed through markup (headings, lists, tables) |
| 1.3.4 Orientation | AA | Content doesn't restrict to a single display orientation |
| 1.4.1 Use of Color | A | Color isn't the only visual means of conveying info |
| 1.4.3 Contrast (Minimum) | AA | **4.5:1** for normal text, **3:1** for large text |
| 1.4.4 Resize Text | AA | Text can be resized to 200% without loss of content |
| 1.4.5 Images of Text | AA | Use real text, not images of text |
| 1.4.10 Reflow | AA | Content reflows at **320px** width without horizontal scroll |
| 1.4.11 Non-text Contrast | AA | **3:1** contrast for UI components and graphics |
| 1.4.12 Text Spacing | AA | No loss of content when adjusting line-height, letter/word spacing |
| 1.4.13 Content on Hover/Focus | AA | Dismissible, hoverable, persistent (tooltips, popovers) |

### 2. Operable

Users must be able to **operate** the interface.

| Criterion | Level | Requirement |
|---|---|---|
| 2.1.1 Keyboard | A | **All functionality** available via keyboard |
| 2.1.2 No Keyboard Trap | A | Users can navigate away from any component |
| 2.1.4 Character Key Shortcuts | A | Single-key shortcuts can be turned off or remapped |
| 2.4.1 Bypass Blocks | A | Mechanism to skip repetitive content (skip links) |
| 2.4.2 Page Titled | A | Pages have descriptive `<title>` elements |
| 2.4.3 Focus Order | A | Focus order is logical and meaningful |
| 2.4.4 Link Purpose | A | Link purpose clear from text (or context) |
| 2.4.6 Headings and Labels | AA | Headings and labels describe topic or purpose |
| 2.4.7 Focus Visible | AA | **Keyboard focus indicator is visible** |
| 2.5.1 Pointer Gestures | A | Multi-point gestures have single-pointer alternatives |
| 2.5.4 Motion Actuation | A | Motion-triggered actions have UI alternatives |

### 3. Understandable

Users must be able to **understand** the content and interface.

| Criterion | Level | Requirement |
|---|---|---|
| 3.1.1 Language of Page | A | `lang` attribute on `<html>` |
| 3.1.2 Language of Parts | AA | `lang` attribute on content in different languages |
| 3.2.1 On Focus | A | No unexpected context changes on focus |
| 3.2.2 On Input | A | No unexpected context changes when entering data |
| 3.3.1 Error Identification | A | Errors are identified and described in text |
| 3.3.2 Labels or Instructions | A | Labels or instructions provided for input |
| 3.3.3 Error Suggestion | AA | Suggestions for fixing errors when detected |
| 3.3.4 Error Prevention | AA | Reversible/confirmed/reviewed for legal/financial data |

### 4. Robust

Content must be **robust** enough to work with assistive technologies.

| Criterion | Level | Requirement |
|---|---|---|
| 4.1.2 Name, Role, Value | A | All UI components have accessible name, role, and state |
| 4.1.3 Status Messages | AA | Status messages communicated to AT without focus change |

---

## Key Criteria Checklist

```markdown
## Quick Audit Checklist

### Images & Media
- [ ] All `<img>` have meaningful `alt` text (or `alt=""` for decorative)
- [ ] Videos have captions
- [ ] Audio has transcripts
- [ ] Icons have accessible labels

### Color & Contrast
- [ ] Text contrast ≥ 4.5:1 (normal) / ≥ 3:1 (large)
- [ ] UI component contrast ≥ 3:1
- [ ] Color is not the sole indicator of meaning

### Keyboard
- [ ] All interactive elements reachable by Tab
- [ ] No keyboard traps
- [ ] Focus indicators visible
- [ ] Logical tab order
- [ ] Modal focus is trapped

### Structure
- [ ] Heading hierarchy (h1 → h2 → h3, no skipping)
- [ ] Lists use <ul>/<ol>/<dl>
- [ ] Tables have headers (<th>, scope)
- [ ] Page has <main>, <nav>, <header>, landmarks
- [ ] Skip link present

### Forms
- [ ] All inputs have visible labels
- [ ] Errors described in text
- [ ] Required fields indicated
- [ ] Error suggestions provided

### Navigation
- [ ] Page has descriptive <title>
- [ ] Links describe their destination
- [ ] lang attribute on <html>
- [ ] Content reflows at 320px
```

---

## Testing Tools

| Tool | Type | Use Case |
|---|---|---|
| **axe DevTools** | Browser extension | Automated issue detection |
| **Lighthouse** | Built into Chrome | Accessibility score + audit |
| **WAVE** | Browser extension | Visual accessibility evaluation |
| **NVDA** | Screen reader (Windows) | Real AT testing |
| **VoiceOver** | Screen reader (macOS/iOS) | Real AT testing |
| **Colour Contrast Analyser** | Desktop app | Color contrast checking |
| **eslint-plugin-jsx-a11y** | ESLint plugin | Catches issues in JSX at build time |
| **@storybook/addon-a11y** | Storybook addon | Per-component accessibility checks |

```bash
# ESLint plugin for React accessibility
npm install -D eslint-plugin-jsx-a11y
```

```js
// .eslintrc.js
module.exports = {
  plugins: ['jsx-a11y'],
  extends: ['plugin:jsx-a11y/recommended'],
};
```

---

## Legal Requirements

| Region | Law | Standard |
|---|---|---|
| USA | ADA, Section 508 | WCAG 2.1 AA |
| EU | European Accessibility Act (EAA) | WCAG 2.1 AA (June 2025+) |
| UK | Equality Act 2010 | WCAG 2.1 AA |
| Canada | AODA, ACA | WCAG 2.1 AA |

> [!warning] Legal Risk
> ADA lawsuits for web accessibility have increased dramatically. Courts have ruled websites are "places of public accommodation." WCAG 2.1 AA is the de facto standard.

---

## Common Violations

```tsx
// ❌ BAD: Image without alt
<img src="/hero.jpg" />

// ✅ GOOD: Meaningful alt text
<img src="/hero.jpg" alt="Team collaborating around a whiteboard" />

// ✅ GOOD: Decorative image
<img src="/decorative-wave.svg" alt="" role="presentation" />

// ❌ BAD: Link with no accessible text
<a href="/settings"><SettingsIcon /></a>

// ✅ GOOD: Icon link with label
<a href="/settings" aria-label="Settings"><SettingsIcon aria-hidden="true" /></a>

// ❌ BAD: Custom button without role
<div onClick={handleClick}>Submit</div>

// ✅ GOOD: Native button
<button onClick={handleClick}>Submit</button>
```

---

## Key Takeaways

> [!tip] Summary
> - WCAG is organized by **POUR**: Perceivable, Operable, Understandable, Robust.
> - **Level AA** is the standard target — required by law in most jurisdictions.
> - Key numbers: **4.5:1** text contrast, **3:1** for large text and UI components.
> - Test with real tools: axe, WAVE, NVDA/VoiceOver, Lighthouse.
> - Add `eslint-plugin-jsx-a11y` to catch issues at build time.
> - Every interactive element must be **keyboard accessible** with a **visible focus indicator**.
> - Accessibility is not optional — it's a legal requirement and a quality standard.
