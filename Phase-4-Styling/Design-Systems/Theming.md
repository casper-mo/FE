# Theming: Dark Mode, CSS Variables, System Preferences

## The Modern Theming Stack

Theming in modern apps involves CSS variables for values, a class or attribute toggle for themes, and JavaScript for persistence and system preference detection.

> [!tip] The Goal
> Users should see their preferred theme **instantly** — no flash of wrong theme (FOUC), respect system preferences, allow manual override, and persist the choice.

---

## CSS Variables Foundation

```css
/* globals.css */
:root {
  /* Light theme (default) */
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --bg-tertiary: #f1f5f9;

  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #94a3b8;

  --border-default: #e2e8f0;
  --border-strong: #cbd5e1;

  --accent: #2563eb;
  --accent-hover: #1d4ed8;
  --accent-light: #dbeafe;

  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);

  color-scheme: light;
}

.dark {
  --bg-primary: #0f172a;
  --bg-secondary: #1e293b;
  --bg-tertiary: #334155;

  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;

  --border-default: #334155;
  --border-strong: #475569;

  --accent: #3b82f6;
  --accent-hover: #60a5fa;
  --accent-light: #1e3a5f;

  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.4);

  color-scheme: dark;
}
```

Using the variables:

```css
.card {
  background: var(--bg-primary);
  color: var(--text-primary);
  border: 1px solid var(--border-default);
  box-shadow: var(--shadow-sm);
  border-radius: 12px;
  padding: 1.5rem;
}

.card:hover {
  box-shadow: var(--shadow-md);
  border-color: var(--border-strong);
}

.badge {
  background: var(--accent-light);
  color: var(--accent);
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 600;
}
```

---

## `prefers-color-scheme` Media Query

Detect the user's OS-level preference:

```css
/* CSS-only approach (no JS needed) */
@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #0f172a;
    --text-primary: #f8fafc;
    /* ... all dark values */
  }
}
```

```ts
// JavaScript detection
const prefersDark = window.matchMedia("(prefers-color-scheme: dark)");
console.log(prefersDark.matches); // true or false

// Listen for changes (user switches OS theme)
prefersDark.addEventListener("change", (e) => {
  console.log("Dark mode:", e.matches);
});
```

> [!warning] CSS-Only vs Class-Based
> The CSS-only `@media` approach can't handle manual theme overrides. For "system / light / dark" toggle support, use the **class-based** approach with JS.

---

## `next-themes` in Next.js

The standard solution for Next.js theming — handles SSR, FOUC prevention, and localStorage:

```bash
npm install next-themes
```

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider } from "next-themes";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <ThemeProvider
      attribute="class" // Adds .dark / .light to <html>
      defaultTheme="system" // Respect OS preference by default
      enableSystem // Enable system theme detection
      disableTransitionOnChange // Prevent flash during theme swap
    >
      {children}
    </ThemeProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

> [!warning] suppressHydrationWarning
> `next-themes` injects a script that modifies `<html>` before React hydrates. `suppressHydrationWarning` prevents the hydration mismatch warning. This is **expected and safe**.

### Theme Switcher Component

```tsx
"use client";

import { useTheme } from "next-themes";
import { useEffect, useState } from "react";
import { Sun, Moon, Monitor } from "lucide-react";

export function ThemeSwitcher() {
  const { theme, setTheme, resolvedTheme } = useTheme();
  const [mounted, setMounted] = useState(false);

  // Avoid hydration mismatch — render nothing until client
  useEffect(() => setMounted(true), []);
  if (!mounted) return <div className="h-10 w-10" />; // placeholder

  const options = [
    { value: "light", icon: Sun, label: "Light" },
    { value: "dark", icon: Moon, label: "Dark" },
    { value: "system", icon: Monitor, label: "System" },
  ] as const;

  return (
    <div className="flex gap-1 rounded-lg border border-[var(--border-default)] p-1">
      {options.map(({ value, icon: Icon, label }) => (
        <button
          key={value}
          onClick={() => setTheme(value)}
          className={`rounded-md p-2 transition-colors ${
            theme === value
              ? "bg-[var(--accent-light)] text-[var(--accent)]"
              : "text-[var(--text-muted)] hover:text-[var(--text-primary)]"
          }`}
          aria-label={`Switch to ${label} theme`}
        >
          <Icon size={16} />
        </button>
      ))}
    </div>
  );
}
```

---

## Avoiding FOUC (Flash of Unstyled Content)

The problem: Server renders light theme → client applies dark → user sees a flash.

### Solution 1: Blocking Script (next-themes does this)

```html
<!-- next-themes injects this before <body> renders -->
<script>
  (function () {
    const theme = localStorage.getItem("theme") || "system";
    const systemDark = window.matchMedia(
      "(prefers-color-scheme: dark)",
    ).matches;
    const resolved =
      theme === "system" ? (systemDark ? "dark" : "light") : theme;
    document.documentElement.classList.add(resolved);
  })();
</script>
```

### Solution 2: CSS `color-scheme` (complementary)

```css
:root {
  color-scheme: light;
}

.dark {
  color-scheme: dark;
}
```

`color-scheme` tells the browser to style native elements (scrollbars, form controls, etc.) with the matching theme.

---

## Tailwind Dark Mode

```tsx
// With Tailwind's class-based dark mode (works with next-themes)
export function Card({
  title,
  children,
}: {
  title: string;
  children: React.ReactNode;
}) {
  return (
    <div className="rounded-xl border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-700 dark:bg-gray-800 dark:shadow-gray-900/20">
      <h3 className="text-lg font-semibold text-gray-900 dark:text-white">
        {title}
      </h3>
      <div className="mt-3 text-gray-600 dark:text-gray-300">{children}</div>
    </div>
  );
}
```

---

## Multiple Themes (Beyond Dark/Light)

```css
/* Support branded themes */
[data-theme="ocean"] {
  --bg-primary: #0c1222;
  --accent: #06b6d4;
  --accent-hover: #22d3ee;
}

[data-theme="forest"] {
  --bg-primary: #0a1f0a;
  --accent: #22c55e;
  --accent-hover: #4ade80;
}

[data-theme="sunset"] {
  --bg-primary: #1a0a0a;
  --accent: #f97316;
  --accent-hover: #fb923c;
}
```

```tsx
// Configure next-themes for custom themes
<ThemeProvider
  attribute="data-theme"
  themes={["light", "dark", "ocean", "forest", "sunset"]}
  defaultTheme="system"
>
  {children}
</ThemeProvider>
```

---

## Theme-Aware Images

```tsx
"use client";

import { useTheme } from "next-themes";
import Image from "next/image";

export function Logo() {
  const { resolvedTheme } = useTheme();

  return (
    <Image
      src={resolvedTheme === "dark" ? "/logo-dark.svg" : "/logo-light.svg"}
      alt="Logo"
      width={120}
      height={40}
    />
  );
}

// CSS-only approach (no JS):
// <picture>
//   <source srcset="/logo-dark.svg" media="(prefers-color-scheme: dark)" />
//   <img src="/logo-light.svg" alt="Logo" />
// </picture>
```

---

## Key Takeaways

> [!tip] Summary
>
> - Use **CSS custom properties** for all theme values — swap variables, not rules.
> - `next-themes` handles SSR, FOUC prevention, `localStorage`, and system detection.
> - Add `suppressHydrationWarning` to `<html>` — expected with `next-themes`.
> - Guard theme-dependent UI with `mounted` check to avoid hydration mismatch.
> - Set `color-scheme: light/dark` for native element theming (scrollbars, inputs).
> - Tailwind `dark:` prefix works seamlessly with class-based theming.
> - Scale to **multiple themes** with `data-theme` attribute and custom CSS variables.
