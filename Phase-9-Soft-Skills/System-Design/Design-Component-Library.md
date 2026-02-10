# Design a Component Library# Design a Component Library
































































































































































































































































































































































































































































- [[Design-Dashboard]] — Components in data-heavy UIs- [[Design-Form-Wizard]] — Using components in complex forms## Further Reading---> 7. **Ship types** — TypeScript types are part of your API> 6. **Wrap in abstractions** — polymorphic `as` prop for flexibility> 5. **Test accessibility** — every component, every variant> 4. **Document everything** — Storybook is your best friend> 3. **Strict semver** — never break consumers unexpectedly> 2. **Consistent API** — same prop names across all components> 1. **Composition over configuration** — sub-components beat prop explosion> [!tip] Component library principles## Key Takeaways---```});  });    expect(results).toHaveNoViolations();    const results = await axe(container);    const { container } = render(<Button>Accessible</Button>);  it('has no accessibility violations', async () => {  });    expect(screen.getByRole('button')).toBeDisabled();    render(<Button isLoading>Submit</Button>);  it('is disabled when isLoading', () => {  });    expect(onClick).toHaveBeenCalledOnce();    fireEvent.click(screen.getByRole('button'));    render(<Button onClick={onClick}>Click</Button>);    const onClick = vi.fn();  it('calls onClick when clicked', () => {  });    expect(screen.getByRole('button')).toHaveTextContent('Click me');    render(<Button>Click me</Button>);  it('renders children', () => {describe('Button', () => {import { Button } from './Button';import { axe } from 'jest-axe';import { render, screen, fireEvent } from '@testing-library/react';// Button.test.tsx```tsx| **Type** | API contracts | TypeScript strict mode || **Integration** | Component composition | Testing Library || **Accessibility** | WCAG compliance | axe-core, jest-axe || **Visual** | Appearance, regressions | Chromatic / Percy || **Unit** | Component logic, prop variations | Vitest + Testing Library ||---|---|---|| Test Type | What to Test | Tools |## Testing Strategy---> This prevents bundling React twice when consumers install your library.> [!tip] Use `peerDependencies` for React```}  "files": ["dist", "README.md"]  },    "react-dom": ">=18"    "react": ">=18",  "peerDependencies": {  "sideEffects": ["*.css"],  },    "./styles.css": "./dist/styles.css"    },      "types": "./dist/index.d.ts"      "require": "./dist/index.cjs",      "import": "./dist/index.mjs",    ".": {  "exports": {  "types": "./dist/index.d.ts",  "module": "./dist/index.mjs",  "main": "./dist/index.cjs",  "version": "1.3.0",  "name": "@myorg/ui",{```json### Package.json```└── README.md├── rollup.config.js   # or tsup.config.ts├── tsconfig.json├── package.json├── dist/              # Built output│   └── index.ts│   │   └── index.ts│   │   ├── spacing.ts│   │   ├── colors.ts│   ├── tokens/│   │   └── index.ts│   │   │   └── index.ts│   │   │   ├── Button.stories.tsx│   │   │   ├── Button.test.tsx│   │   │   ├── Button.tsx│   │   ├── Button/│   ├── components/├── src/my-ui/```### Package Structure## Publishing to npm---```};  ),    </div>      <Button variant="link">Link</Button>      <Button variant="ghost">Ghost</Button>      <Button variant="outline">Outline</Button>      <Button variant="solid">Solid</Button>    <div className="flex gap-4">  render: () => (export const AllVariants: Story = {};  },    size: 'md',    variant: 'solid',    children: 'Click me',  args: {export const Default: Story = {type Story = StoryObj<typeof Button>;export default meta;};  },    },      options: ['primary', 'secondary', 'danger', 'success'],      control: 'select',    colorScheme: {    },      options: ['xs', 'sm', 'md', 'lg'],      control: 'select',    size: {    },      options: ['solid', 'outline', 'ghost', 'link'],      control: 'select',    variant: {  argTypes: {  component: Button,  title: 'Components/Button',const meta: Meta<typeof Button> = {import { Button } from './Button';import type { Meta, StoryObj } from '@storybook/react';// Button.stories.tsx```tsx### Story Example```    D --> E[Auto-generated Docs]    C --> D[Interactive Playground]    B --> C[Storybook Server]    A[Component Code] --> B[Story File]flowchart LR```mermaid### Storybook Setup## Documentation and Playground---> If you must break the API, deprecate first in a minor version, then remove in the next major.> [!warning] Never introduce breaking changes in minor or patch versions```- `Dialog` component — use `Modal` instead (will be removed in v2.0)### Deprecated- `Input` placeholder color in dark mode- `Select` dropdown positioning in scrollable containers### Fixed- `Modal` now traps focus by default (accessibility improvement)### Changed- `size="xs"` variant for `Button`- New `Combobox` component with multi-select support### Added## [1.3.0] - 2026-02-09```markdown### Changelog Convention```  - Updated types  - Fixed accessibility bug  - Fixed styling issuePATCH (1.0.0 → 1.0.1): Bug fixes  - New variant or size  - Added new prop to existing component  - Added new componentMINOR (1.0.0 → 1.1.0): New features (backwards compatible)  - Renamed exports  - Changed component API  - Removed a propMAJOR (1.0.0 → 2.0.0): Breaking changesMAJOR.MINOR.PATCH```markdownFollow **Semantic Versioning** strictly:## Versioning Strategy (Semver)---```};  );    </button>      {rightIcon && <span className="ml-2">{rightIcon}</span>}      {children}      {leftIcon && <span className="mr-2">{leftIcon}</span>}      {isLoading && <Spinner size="sm" className="mr-2" />}    >      {...props}      disabled={disabled || isLoading}      )}        },          'border border-red-600 text-red-600 hover:bg-red-50': colorScheme === 'danger',          'border border-blue-600 text-blue-600 hover:bg-blue-50': colorScheme === 'primary',        variant === 'outline' && {        },          'bg-red-600 text-white hover:bg-red-700': colorScheme === 'danger',          'bg-blue-600 text-white hover:bg-blue-700': colorScheme === 'primary',        variant === 'solid' && {        // Color + variant combinations        },          'h-12 px-6 text-base': size === 'lg',          'h-10 px-4 text-sm': size === 'md',          'h-8 px-3 text-sm': size === 'sm',          'h-7 px-2 text-xs': size === 'xs',        {        // Size variants        'transition-colors focus-visible:outline-none focus-visible:ring-2',        'inline-flex items-center justify-center font-medium rounded-lg',        // Base styles      className={cn(    <button  return (}: ButtonProps) => {  ...props   children,  rightIcon,  leftIcon,  disabled = false,  isLoading = false,  colorScheme = 'primary',  size = 'md',   variant = 'solid', const Button = ({ ```tsx### Button Example## Props Design: Variants, Sizes, Colors---```<Box as={Link} to="/dashboard">Dashboard</Box><Box as="a" href="/about">About</Box><Box as="section" className="hero">...</Box>// Usage}  return <Component {...props}>{children}</Component>;  const Component = as || 'div';}: PolymorphicProps<C>) {  ...props  children,  as,function Box<C extends React.ElementType = 'div'>({  Omit<React.ComponentPropsWithoutRef<C>, keyof BoxProps<C>>;type PolymorphicProps<C extends React.ElementType> = BoxProps<C> &}  children?: React.ReactNode;  as?: C;interface BoxProps<C extends React.ElementType> {```tsxAllow consumers to change the rendered element:### 3. Polymorphic Components (the `as` prop)```}  rightIcon?: React.ReactNode;  leftIcon?: React.ReactNode;  disabled?: boolean;  onClick?: () => void;  children: React.ReactNode;interface ButtonProps extends SizeProps, VariantProps, ColorProps, LoadingProps {// Button uses all of them}  loadingText?: string;  isLoading?: boolean;interface LoadingProps {}  colorScheme?: 'primary' | 'secondary' | 'success' | 'warning' | 'danger';interface ColorProps {}  variant?: 'solid' | 'outline' | 'ghost' | 'link';interface VariantProps {}  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl';interface SizeProps {// Shared prop interfaces```typescriptDefine standard prop names used across all components:### 2. Consistent Prop Patterns> When requirements change, you add new sub-components instead of piling on more props.> [!tip] The composition pattern scales better```</DataTable>  <DataTable.EmptyState>No users found</DataTable.EmptyState>  <DataTable.Pagination pageSize={10} />  </DataTable.Body>    <DataTable.Column field="role" />    <DataTable.Column field="email" sortable />    <DataTable.Column field="name" sortable />  <DataTable.Body>  </DataTable.Header>    <DataTable.ColumnToggle />    <DataTable.Search onSearch={handleSearch} />  <DataTable.Header><DataTable data={users}>// ✅ Composition approach (flexible, predictable)/>  // 20+ more props...  onSelect={handleSelect}  selectable  loading={isLoading}  emptyState="No users found"  onPageChange={handlePage}  onFilter={handleFilter}  onSort={handleSort}  pageSize={10}  paginated  filterable  sortable  columns={columns}  data={users}<DataTable// ❌ Configuration approach (prop explosion)```tsx### 1. Composition over Configuration## Component API Design Principles---| **Page Patterns** | PageHeader, Sidebar, AppShell | Layout-level compositions || **Composite Components** | Form, Modal, DataTable, Combobox | Composed from base components || **Base Components** | Button, Input, Select, Badge | Standalone interactive elements || **Primitives** | Box, Text, Stack, Grid | Layout building blocks || **Design Tokens** | Colors, spacing, typography, shadows | Single source of truth for design values ||---|---|---|| Layer | Examples | Responsibility |### Layer Breakdown```    D --> K        end        J[npm Registry] --> K[Consumer Apps]        I --> C        I[Testing] --> B        H --> C        H[Storybook] --> B    subgraph Tooling        end        G[Icon System] --> B        F[Theme Provider] --> A        E[Design Tokens] --> A    subgraph Infrastructure        end        C --> D[Page-Level Patterns]        B --> C[Composite Components]        A[Primitives] --> B[Base Components]    subgraph Component Librarygraph TD```mermaid## Architecture Overview---> Treat it with the same rigor as a user-facing product: documentation, versioning, testing, and support.> [!note] A component library is a product```- Does it need to be accessible (WCAG 2.1 AA)?- What's the browser support matrix?- Do we need a design system or just reusable components?- What level of customization is needed?- What frameworks? (React only, or framework-agnostic?)- Who are the consumers? (Internal team, multiple teams, public?)```markdown### Key QuestionsBefore writing any code, define what your component library needs to accomplish.## Requirements Gathering
## Requirements Gathering

Before writing code, answer these questions:

| Question | Example Answer |
|---|---|
| Who are the consumers? | Internal teams, 3 React apps |
| What design system exists? | Figma with tokens |
| How many components? | Start with 15-20 core components |
| What frameworks? | React 18+, TypeScript |
| Styling approach? | CSS-in-JS / Tailwind / CSS Modules |
| Accessibility standard? | WCAG 2.1 AA |
| Browser support? | Last 2 versions of Chrome, Firefox, Safari, Edge |

> [!note] Start small
> Don't try to build 100 components at once. Start with the 10 most-used components and iterate.

---

## Architecture Overview

```mermaid
graph TD
    subgraph "Component Library"
        A[Design Tokens] --> B[Primitive Components]
        B --> C[Composite Components]
        C --> D[Page-Level Patterns]
    end
    
    subgraph "Tooling"
        E[Storybook] --> F[Visual Regression Tests]
        G[Jest + Testing Library] --> H[Unit Tests]
        I[Chromatic] --> J[Review & Approval]
    end
    
    subgraph "Distribution"
        K[npm Package] --> L[App A]
        K --> M[App B]
        K --> N[App C]
    end
    
    D --> K
```

---

## Component API Design Principles

### 1. Composition over Configuration

Prefer composable APIs over deeply nested prop objects.

```tsx
// ❌ Configuration approach (rigid)
<Card
  title="Product Name"
  subtitle="$29.99"
  image="/product.jpg"
  badge="Sale"
  footer={<Button>Add to Cart</Button>}
/>

// ✅ Composition approach (flexible)
<Card>
  <Card.Image src="/product.jpg" alt="Product Name" />
  <Card.Badge>Sale</Card.Badge>
  <Card.Header>
    <Card.Title>Product Name</Card.Title>
    <Card.Subtitle>$29.99</Card.Subtitle>
  </Card.Header>
  <Card.Footer>
    <Button>Add to Cart</Button>
  </Card.Footer>
</Card>
```

> [!tip] Composition lets consumers arrange children however they want
> Configuration forces one layout. Composition adapts to any.

### 2. Props: Variants, Sizes, Colors

Use a consistent prop vocabulary across all components:

```tsx
interface ButtonProps {
  /** Visual variant */
  variant: 'primary' | 'secondary' | 'outline' | 'ghost' | 'destructive';
  /** Size */
  size: 'sm' | 'md' | 'lg';
  /** Full width */
  fullWidth?: boolean;
  /** Disabled state */
  disabled?: boolean;
  /** Loading state */
  loading?: boolean;
  /** Icon before text */
  leftIcon?: React.ReactNode;
  /** Icon after text */
  rightIcon?: React.ReactNode;
  /** Click handler */
  onClick?: (e: React.MouseEvent<HTMLButtonElement>) => void;
  /** Content */
  children: React.ReactNode;
}
```

### 3. Polymorphic Components with `asChild`

Allow consumers to control the rendered element:

```tsx
// Render as a button (default)
<Button>Click Me</Button>

// Render as a link
<Button asChild>
  <a href="/about">About</a>
</Button>

// Render as a Next.js Link
<Button asChild>
  <Link href="/dashboard">Dashboard</Link>
</Button>
```

Implementation using `@radix-ui/react-slot`:

```tsx
import { Slot } from '@radix-ui/react-slot';

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  asChild?: boolean;
  variant?: 'primary' | 'secondary' | 'outline';
  size?: 'sm' | 'md' | 'lg';
}

const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ asChild, variant = 'primary', size = 'md', className, ...props }, ref) => {
    const Comp = asChild ? Slot : 'button';
    return (
      <Comp
        ref={ref}
        className={cn(buttonVariants({ variant, size }), className)}
        {...props}
      />
    );
  }
);
```

### 4. Forward Refs and Spread Props

Always forward refs and spread remaining props:

```tsx
// ✅ Good: forwards ref, spreads remaining props
const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, ...props }, ref) => (
    <div>
      {label && <label>{label}</label>}
      <input ref={ref} {...props} />
      {error && <span role="alert">{error}</span>}
    </div>
  )
);
```

> [!warning] Not forwarding refs breaks form libraries
> React Hook Form, Formik, and others rely on refs to manage focus and validation.

---

## Design Tokens

Define tokens as CSS custom properties or a JS/TS config:

```typescript
// tokens.ts
export const tokens = {
  colors: {
    primary: {
      50: '#eff6ff',
      100: '#dbeafe',
      500: '#3b82f6',
      600: '#2563eb',
      700: '#1d4ed8',
      900: '#1e3a5f',
    },
    destructive: {
      500: '#ef4444',
      600: '#dc2626',
    },
    neutral: {
      50: '#f9fafb',
      100: '#f3f4f6',
      500: '#6b7280',
      900: '#111827',
    },
  },
  spacing: {
    xs: '0.25rem',  // 4px
    sm: '0.5rem',   // 8px
    md: '1rem',     // 16px
    lg: '1.5rem',   // 24px
    xl: '2rem',     // 32px
  },
  radii: {
    sm: '0.25rem',
    md: '0.375rem',
    lg: '0.5rem',
    full: '9999px',
  },
  fontSizes: {
    xs: '0.75rem',
    sm: '0.875rem',
    md: '1rem',
    lg: '1.125rem',
    xl: '1.25rem',
  },
} as const;
```

---

## Versioning Strategy (Semver)

Follow **Semantic Versioning** strictly:

```markdown
MAJOR.MINOR.PATCH (e.g., 2.3.1)

MAJOR — Breaking changes (removed props, renamed components)
MINOR — New features (new components, new variants)
PATCH — Bug fixes (style fixes, a11y fixes)
```

```mermaid
flowchart LR
    A[Breaking Change?] -->|Yes| B[MAJOR bump]
    A -->|No| C[New Feature?]
    C -->|Yes| D[MINOR bump]
    C -->|No| E[Bug Fix?]
    E -->|Yes| F[PATCH bump]
```

### Changelog Example

```markdown
## [2.3.0] - 2026-02-09

### Added
- `Tooltip` component with configurable placement and delay
- `Badge` now supports `dot` variant
- `Button` now supports `loading` prop with spinner

### Fixed
- `Select` dropdown now properly closes on outside click
- `Input` error message now has correct `role="alert"`

### Deprecated
- `Card.Header` `subtitle` prop — use `Card.Subtitle` component instead
  (will be removed in v3.0)
```

> [!warning] Never make breaking changes in MINOR or PATCH versions
> This destroys consumer trust. Use deprecation warnings first, then remove in the next MAJOR.

---

## Documentation and Playground

### Storybook Setup

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'outline', 'ghost', 'destructive'],
    },
    size: {
      control: 'select',
      options: ['sm', 'md', 'lg'],
    },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = {
  args: { variant: 'primary', children: 'Primary Button' },
};

export const AllVariants: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: '8px' }}>
      <Button variant="primary">Primary</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="outline">Outline</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="destructive">Destructive</Button>
    </div>
  ),
};
```

---

## Publishing to npm

### Package Structure

```
my-ui/
├── src/
│   ├── components/
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.test.tsx
│   │   │   ├── Button.stories.tsx
│   │   │   └── index.ts
│   │   └── Input/
│   ├── tokens/
│   ├── utils/
│   └── index.ts         ← barrel export
├── package.json
├── tsconfig.json
└── tsup.config.ts       ← bundler config
```

### package.json Essentials

```json
{
  "name": "@company/ui",
  "version": "2.3.0",
  "main": "./dist/index.js",
  "module": "./dist/index.mjs",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.js",
      "types": "./dist/index.d.ts"
    },
    "./styles.css": "./dist/styles.css"
  },
  "peerDependencies": {
    "react": ">=18.0.0",
    "react-dom": ">=18.0.0"
  },
  "sideEffects": false
}
```

> [!tip] Use `peerDependencies` for React
> This prevents bundling React twice when consumers install your library.

---

## Testing Strategy

```mermaid
graph BT
    A[Visual Regression Tests<br/>Chromatic / Percy] --> D[Confidence]
    B[Integration Tests<br/>Testing Library] --> D
    C[Unit Tests<br/>Jest / Vitest] --> D
    E[Accessibility Tests<br/>axe-core] --> D
```

### Component Test Example

```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('renders children', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument();
  });

  it('handles click events', () => {
    const onClick = vi.fn();
    render(<Button onClick={onClick}>Click</Button>);
    fireEvent.click(screen.getByRole('button'));
    expect(onClick).toHaveBeenCalledOnce();
  });

  it('shows loading spinner when loading', () => {
    render(<Button loading>Submit</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
    expect(screen.getByTestId('spinner')).toBeInTheDocument();
  });

  it('is accessible', async () => {
    const { container } = render(<Button>Accessible</Button>);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });
});
```

---

## Key Takeaways

> [!tip] Component library principles
> 1. **Composition over configuration** — let consumers arrange children
> 2. **Consistent API vocabulary** — same prop names across components
> 3. **Forward refs, spread props** — don't break consumer patterns
> 4. **Strict semver** — trust is earned through predictable releases
> 5. **Design tokens first** — single source of truth for visual decisions
> 6. **Test accessibility** — automated axe checks on every component
> 7. **Document everything** — Storybook with interactive examples
> 8. **Start small** — 10 battle-tested components beat 100 half-baked ones

---

## Further Reading

- [[Design-Form-Wizard]] — Form components in practice
- [[Design-Search-Autocomplete]] — Complex interactive component design
