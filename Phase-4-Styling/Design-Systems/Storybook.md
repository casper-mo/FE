# Storybook: Component Documentation and Visual Testing

## What Is Storybook?

Storybook is an **isolated development environment** for UI components. You build, document, and test components outside your app in a dedicated sandbox.

> [!tip] Why Storybook?
> Develop components in isolation, document them with live examples, catch visual regressions automatically, and share an interactive component catalog with your team.

---

## Setup

```bash
# Initialize Storybook in existing project
npx storybook@latest init

# This auto-detects your framework (React, Next.js, Vue, etc.)
# and sets up configuration + example stories
```

Directory structure created:

```
.storybook/
├── main.ts          # Storybook configuration
├── preview.ts       # Global decorators/parameters
src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.stories.tsx   # ← Story file
│   │   └── Button.test.tsx
```

```ts
// .storybook/main.ts
import type { StorybookConfig } from "@storybook/nextjs";

const config: StorybookConfig = {
  stories: ["../src/**/*.stories.@(js|jsx|ts|tsx|mdx)"],
  addons: [
    "@storybook/addon-essentials", // Controls, Actions, Docs, Viewport
    "@storybook/addon-a11y", // Accessibility checks
    "@storybook/addon-interactions", // Play function testing
  ],
  framework: {
    name: "@storybook/nextjs",
    options: {},
  },
};

export default config;
```

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/react';
import '@/app/globals.css'; // Import your global styles

const preview: Preview = {
  parameters: {
    controls: {
      matchers: {
        color: /(background|color)$/i,
        date: /Date$/i,
      },
    },
    layout: 'centered',
  },
  // Global decorators
  decorators: [
    (Story) => (
      <div className="font-sans">
        <Story />
      </div>
    ),
  ],
};

export default preview;
```

---

## CSF3 Stories (Component Story Format 3)

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from "@storybook/react";
import { Button } from "./Button";

// Meta — describes the component
const meta: Meta<typeof Button> = {
  title: "UI/Button",
  component: Button,
  tags: ["autodocs"], // Auto-generates documentation
  argTypes: {
    variant: {
      control: "select",
      options: ["primary", "secondary", "ghost", "destructive"],
      description: "Visual style variant",
    },
    size: {
      control: "radio",
      options: ["sm", "md", "lg"],
    },
    loading: {
      control: "boolean",
    },
    disabled: {
      control: "boolean",
    },
    onClick: { action: "clicked" },
  },
  args: {
    children: "Button",
    variant: "primary",
    size: "md",
  },
};

export default meta;
type Story = StoryObj<typeof meta>;

// Stories — specific states of the component
export const Primary: Story = {
  args: {
    variant: "primary",
    children: "Primary Button",
  },
};

export const Secondary: Story = {
  args: {
    variant: "secondary",
    children: "Secondary Button",
  },
};

export const Ghost: Story = {
  args: {
    variant: "ghost",
    children: "Ghost Button",
  },
};

export const Destructive: Story = {
  args: {
    variant: "destructive",
    children: "Delete",
  },
};

export const Loading: Story = {
  args: {
    loading: true,
    children: "Saving...",
  },
};

export const Disabled: Story = {
  args: {
    disabled: true,
    children: "Disabled",
  },
};

// Composition story — multiple variants together
export const AllVariants: Story = {
  render: () => (
    <div className="flex flex-wrap gap-4">
      <Button variant="primary">Primary</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="destructive">Destructive</Button>
    </div>
  ),
};

// Sizes story
export const AllSizes: Story = {
  render: () => (
    <div className="flex items-center gap-4">
      <Button size="sm">Small</Button>
      <Button size="md">Medium</Button>
      <Button size="lg">Large</Button>
    </div>
  ),
};
```

---

## Args and Controls

Controls auto-generate UI for tweaking props in real-time:

```tsx
// Card.stories.tsx
import type { Meta, StoryObj } from "@storybook/react";
import { Card } from "./Card";

const meta: Meta<typeof Card> = {
  title: "UI/Card",
  component: Card,
  tags: ["autodocs"],
  argTypes: {
    title: { control: "text" },
    description: { control: "text" },
    image: { control: "text" },
    variant: {
      control: "select",
      options: ["default", "outlined", "elevated"],
    },
    padding: {
      control: { type: "range", min: 0, max: 48, step: 4 },
    },
  },
};

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {
  args: {
    title: "Card Title",
    description: "Card description goes here with some example text.",
    image: "https://picsum.photos/400/200",
    variant: "default",
    padding: 24,
  },
};
```

---

## Play Functions (Interaction Testing)

Test user interactions directly in Storybook:

```tsx
// LoginForm.stories.tsx
import type { Meta, StoryObj } from "@storybook/react";
import { within, userEvent, expect } from "@storybook/test";
import { LoginForm } from "./LoginForm";

const meta: Meta<typeof LoginForm> = {
  title: "Forms/LoginForm",
  component: LoginForm,
};

export default meta;
type Story = StoryObj<typeof meta>;

export const FilledForm: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    // Type into email field
    const emailInput = canvas.getByLabelText("Email");
    await userEvent.type(emailInput, "user@example.com");

    // Type into password field
    const passwordInput = canvas.getByLabelText("Password");
    await userEvent.type(passwordInput, "secure123");

    // Click submit
    const submitButton = canvas.getByRole("button", { name: "Sign In" });
    await userEvent.click(submitButton);

    // Assert something happened
    await expect(canvas.getByText("Welcome!")).toBeInTheDocument();
  },
};

export const ValidationError: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    // Submit empty form
    const submitButton = canvas.getByRole("button", { name: "Sign In" });
    await userEvent.click(submitButton);

    // Expect error messages
    await expect(canvas.getByText("Email is required")).toBeInTheDocument();
    await expect(canvas.getByText("Password is required")).toBeInTheDocument();
  },
};
```

---

## Addons

```bash
# Essential addons (included by default)
@storybook/addon-essentials  # Controls, Actions, Docs, Viewport, Backgrounds

# Accessibility
npm install -D @storybook/addon-a11y

# Interactions (play functions)
npm install -D @storybook/addon-interactions

# Visual testing with Chromatic
npm install -D chromatic
```

The **a11y addon** runs axe-core on every story:

```tsx
// Accessibility checking is automatic with @storybook/addon-a11y
// It shows violations directly in the Storybook UI panel

// You can also configure rules per-story:
export const AccessibleButton: Story = {
  parameters: {
    a11y: {
      config: {
        rules: [{ id: "color-contrast", enabled: true }],
      },
    },
  },
};
```

---

## CI Integration with Chromatic

```yaml
# .github/workflows/chromatic.yml
name: Chromatic

on: push

jobs:
  chromatic:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
```

> [!tip] Visual Regression Testing
> Chromatic takes screenshots of every story on every PR. It detects pixel-level changes and requires approval — catching visual regressions before merge.

---

## Key Takeaways

> [!tip] Summary
>
> - Storybook isolates components from your app for focused development.
> - **CSF3**: `Meta` + `StoryObj` type-safe format. Use `tags: ['autodocs']` for auto docs.
> - **Args/Controls**: Interactive props panel — tweak text, selects, booleans, ranges.
> - **Play functions**: Write interaction tests that run in the browser, in the story.
> - **a11y addon**: Automatic accessibility audits on every story.
> - **Chromatic CI**: Visual regression testing — approve/reject pixel changes in PRs.
> - Each component gets stories for all states: default, loading, error, disabled, variants.
