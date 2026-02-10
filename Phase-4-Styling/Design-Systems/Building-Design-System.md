# Building a Design System from Scratch

## What Is a Design System?

A design system is a **collection of reusable components, design tokens, patterns, and guidelines** that ensure consistency across products. It's not a component library — it's the foundation + library + documentation + process.

> [!tip] Design System ≠ Component Library
> A component library is part of a design system. The system also includes tokens, documentation, contribution guidelines, versioning strategy, and governance.

---

## Architecture Overview

```
design-system/
├── packages/
│   ├── tokens/              # Design tokens (colors, spacing, etc.)
│   │   ├── src/
│   │   │   ├── colors.ts
│   │   │   ├── spacing.ts
│   │   │   ├── typography.ts
│   │   │   └── index.ts
│   │   └── package.json
│   ├── core/                # Core UI components
│   │   ├── src/
│   │   │   ├── Button/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Button.test.tsx
│   │   │   │   ├── Button.stories.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Input/
│   │   │   └── index.ts
│   │   └── package.json
│   ├── icons/               # Icon library
│   └── utils/               # Shared utilities
├── apps/
│   ├── docs/                # Storybook / documentation site
│   └── playground/          # Live sandbox
├── turbo.json               # Monorepo orchestration
├── package.json
└── tsconfig.base.json
```

---

## Design Tokens Foundation

Tokens are the **atomic values** of your design system:

```ts
// packages/tokens/src/colors.ts
export const colors = {
  // Primitives — raw palette
  blue: {
    50: "#eff6ff",
    100: "#dbeafe",
    200: "#bfdbfe",
    300: "#93c5fd",
    400: "#60a5fa",
    500: "#3b82f6",
    600: "#2563eb",
    700: "#1d4ed8",
    800: "#1e40af",
    900: "#1e3a8a",
  },
  gray: {
    50: "#f9fafb",
    100: "#f3f4f6",
    200: "#e5e7eb",
    300: "#d1d5db",
    400: "#9ca3af",
    500: "#6b7280",
    600: "#4b5563",
    700: "#374151",
    800: "#1f2937",
    900: "#111827",
  },
  // Semantic — purpose-driven
  semantic: {
    primary: "{blue.600}",
    "primary-hover": "{blue.700}",
    background: "{gray.50}",
    "background-dark": "{gray.900}",
    text: "{gray.900}",
    "text-dark": "{gray.50}",
    "text-muted": "{gray.500}",
    error: "#dc2626",
    success: "#16a34a",
    warning: "#d97706",
  },
} as const;
```

```ts
// packages/tokens/src/spacing.ts
export const spacing = {
  px: "1px",
  0: "0",
  0.5: "0.125rem",
  1: "0.25rem",
  1.5: "0.375rem",
  2: "0.5rem",
  2.5: "0.625rem",
  3: "0.75rem",
  4: "1rem",
  5: "1.25rem",
  6: "1.5rem",
  8: "2rem",
  10: "2.5rem",
  12: "3rem",
  16: "4rem",
  20: "5rem",
  24: "6rem",
} as const;
```

```ts
// packages/tokens/src/typography.ts
export const typography = {
  fontFamily: {
    sans: "'Inter', system-ui, -apple-system, sans-serif",
    mono: "'JetBrains Mono', 'Fira Code', monospace",
  },
  fontSize: {
    xs: ["0.75rem", { lineHeight: "1rem" }],
    sm: ["0.875rem", { lineHeight: "1.25rem" }],
    base: ["1rem", { lineHeight: "1.5rem" }],
    lg: ["1.125rem", { lineHeight: "1.75rem" }],
    xl: ["1.25rem", { lineHeight: "1.75rem" }],
    "2xl": ["1.5rem", { lineHeight: "2rem" }],
    "3xl": ["1.875rem", { lineHeight: "2.25rem" }],
    "4xl": ["2.25rem", { lineHeight: "2.5rem" }],
  },
  fontWeight: {
    normal: "400",
    medium: "500",
    semibold: "600",
    bold: "700",
  },
} as const;
```

---

## Component API Design

### Principles

1. **Props over children** for simple data, **children for composition**.
2. **Polymorphic `as` prop** for HTML element flexibility.
3. **Variant props** for visual variations.
4. **Forward refs** always.
5. **Spread remaining props** to the root element.

```tsx
// packages/core/src/Button/Button.tsx
import { forwardRef, type ComponentPropsWithoutRef } from "react";
import { cva, type VariantProps } from "class-variance-authority";
import { cn } from "@acme/utils";

const buttonVariants = cva(
  // Base styles
  "inline-flex items-center justify-center rounded-lg font-semibold transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none",
  {
    variants: {
      variant: {
        primary: "bg-primary text-white hover:bg-primary-hover",
        secondary:
          "bg-transparent border border-gray-300 text-gray-700 hover:bg-gray-50",
        ghost: "text-gray-700 hover:bg-gray-100",
        destructive: "bg-red-600 text-white hover:bg-red-700",
      },
      size: {
        sm: "h-8 px-3 text-sm gap-1.5",
        md: "h-10 px-4 text-sm gap-2",
        lg: "h-12 px-6 text-base gap-2.5",
      },
    },
    defaultVariants: {
      variant: "primary",
      size: "md",
    },
  },
);

export interface ButtonProps
  extends
    ComponentPropsWithoutRef<"button">,
    VariantProps<typeof buttonVariants> {
  loading?: boolean;
}

export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  (
    { className, variant, size, loading, disabled, children, ...props },
    ref,
  ) => {
    return (
      <button
        ref={ref}
        className={cn(buttonVariants({ variant, size }), className)}
        disabled={disabled || loading}
        {...props}
      >
        {loading && <Spinner className="animate-spin" />}
        {children}
      </button>
    );
  },
);

Button.displayName = "Button";
```

> [!warning] API Surface Area
> Keep component APIs small. Every prop you add is a prop you must maintain, document, and test. Prefer composition over configuration.

---

## Documentation Strategy

Each component should have:

1. **Description** — what it is and when to use it
2. **API reference** — all props with types and defaults
3. **Examples** — common usage patterns
4. **Do/Don't** — visual guidelines
5. **Accessibility** — keyboard and screen reader behavior

---

## Versioning and Release

```jsonc
// package.json (root)
{
  "name": "acme-design-system",
  "private": true,
  "workspaces": ["packages/*", "apps/*"],
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "changeset": "changeset",
    "release": "turbo run build && changeset publish",
  },
}
```

Use **Changesets** for versioning:

```bash
npx changeset          # Create a changeset
npx changeset version  # Bump versions
npx changeset publish  # Publish to npm
```

> [!tip] Semantic Versioning
>
> - **Patch**: Bug fixes, non-visual tweaks
> - **Minor**: New components, new variants, new props (backward-compatible)
> - **Major**: Breaking changes to APIs, removed props/components, token renames

---

## Monorepo Setup with Turborepo

```jsonc
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"],
    },
    "dev": {
      "cache": false,
      "persistent": true,
    },
    "lint": {},
    "test": {
      "dependsOn": ["build"],
    },
  },
}
```

---

## Key Takeaways

> [!tip] Summary
>
> - Start with **design tokens** — they're the foundation everything else builds on.
> - Use a **monorepo** (Turborepo) to manage tokens, components, icons, and docs.
> - Design component APIs with **composition** over configuration.
> - Use `cva` (class-variance-authority) for variant-driven component styling.
> - Document everything: props, examples, do's/don'ts, accessibility.
> - Version with **Changesets** + semantic versioning.
> - Forward refs, spread props, use TypeScript generics for polymorphism.
