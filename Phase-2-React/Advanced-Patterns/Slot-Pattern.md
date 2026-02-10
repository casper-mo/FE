# Slot Pattern and Inversion of Control

## Overview

The **slot pattern** gives consumers control over **what** renders in specific areas of a component, while the component controls the **layout and behavior**. It's a form of **inversion of control** — the parent decides what goes where.

---

## Named Slots via Props

Components expose "slots" as named props where consumers can inject their own content:

```tsx
interface CardProps {
  header?: ReactNode;
  footer?: ReactNode;
  children: ReactNode;
  actions?: ReactNode;
}

function Card({ header, footer, children, actions }: CardProps) {
  return (
    <div className="card">
      {header && <div className="card-header">{header}</div>}
      <div className="card-body">{children}</div>
      {actions && <div className="card-actions">{actions}</div>}
      {footer && <div className="card-footer">{footer}</div>}
    </div>
  );
}
```

### Usage

```tsx
<Card
  header={<h2>User Profile</h2>}
  actions={
    <div className="flex gap-2">
      <button>Edit</button>
      <button>Delete</button>
    </div>
  }
  footer={<p className="text-sm text-gray-500">Last updated: 2 hours ago</p>}
>
  <p>Name: Ali</p>
  <p>Email: ali@example.com</p>
</Card>
```

---

## Composition vs Inheritance

> [!tip] React's Philosophy
> React favors **composition over inheritance**. Instead of extending a base component, you compose components together and pass content through props/slots.

### ❌ Inheritance (Don't Do This)

```tsx
// Don't extend React components via inheritance
class SpecialButton extends Button {
  render() {
    return <div className="special">{super.render()}</div>;
  }
}
```

### ✅ Composition (Do This)

```tsx
// Compose components via slots and children
function SpecialButton({ icon, children, ...props }: SpecialButtonProps) {
  return (
    <Button {...props}>
      {icon && <span className="icon">{icon}</span>}
      {children}
    </Button>
  );
}

// The consumer decides what renders
<SpecialButton icon={<StarIcon />} variant="primary">
  Favorite
</SpecialButton>
```

---

## Advanced Slot Pattern: Page Layout

```tsx
interface PageLayoutProps {
  sidebar?: ReactNode;
  breadcrumbs?: ReactNode;
  title: ReactNode;
  actions?: ReactNode;
  children: ReactNode;
}

function PageLayout({
  sidebar,
  breadcrumbs,
  title,
  actions,
  children,
}: PageLayoutProps) {
  return (
    <div className="page-layout">
      {sidebar && <aside className="sidebar">{sidebar}</aside>}
      <main className="main-content">
        {breadcrumbs && <nav className="breadcrumbs">{breadcrumbs}</nav>}
        <div className="page-header">
          <div className="page-title">{title}</div>
          {actions && <div className="page-actions">{actions}</div>}
        </div>
        <div className="page-body">{children}</div>
      </main>
    </div>
  );
}
```

### Usage

```tsx
function DashboardPage() {
  return (
    <PageLayout
      sidebar={<DashboardSidebar />}
      breadcrumbs={
        <Breadcrumb items={[
          { label: "Home", href: "/" },
          { label: "Dashboard" },
        ]} />
      }
      title={<h1>Analytics Dashboard</h1>}
      actions={
        <div className="flex gap-2">
          <button>Export CSV</button>
          <button>Date Range</button>
        </div>
      }
    >
      <AnalyticsGrid />
    </PageLayout>
  );
}
```

---

## How Radix Implements Slots: The `asChild` Pattern

Radix UI uses a **slot mechanism** via `asChild` prop to let consumers use their own elements instead of Radix's default elements:

```tsx
import * as Dialog from "@radix-ui/react-dialog";

// Without asChild — Radix renders a <button>
<Dialog.Trigger>Open Dialog</Dialog.Trigger>

// With asChild — Radix passes behavior to YOUR element
<Dialog.Trigger asChild>
  <a href="#" className="custom-link">Open Dialog</a>
</Dialog.Trigger>
```

### How `asChild` Works (Simplified)

```tsx
import { Slot } from "@radix-ui/react-slot";

interface ButtonProps {
  asChild?: boolean;
  children: ReactNode;
  onClick?: () => void;
}

function Button({ asChild, children, onClick, ...props }: ButtonProps) {
  // If asChild, merge props onto the child element
  // If not, render a <button>
  const Comp = asChild ? Slot : "button";

  return (
    <Comp onClick={onClick} {...props}>
      {children}
    </Comp>
  );
}
```

### Usage

```tsx
// Renders as <button>
<Button onClick={handleClick}>Click me</Button>

// Renders as <a> with button behavior
<Button asChild onClick={handleClick}>
  <a href="/somewhere">Click me</a>
</Button>

// Renders as your custom <Link> component
<Button asChild>
  <Link to="/dashboard">Go to Dashboard</Link>
</Button>
```

---

## Polymorphic Components (as Prop)

The `as` prop pattern lets consumers choose which HTML element or component is rendered:

```tsx
type PolymorphicProps<C extends React.ElementType> = {
  as?: C;
  children: ReactNode;
} & Omit<React.ComponentPropsWithoutRef<C>, "as" | "children">;

function Box<C extends React.ElementType = "div">({
  as,
  children,
  ...props
}: PolymorphicProps<C>) {
  const Component = as || "div";
  return <Component {...props}>{children}</Component>;
}
```

### Usage

```tsx
// Renders as <div>
<Box className="p-4">Content</Box>

// Renders as <section>
<Box as="section" className="p-4">Content</Box>

// Renders as <article>
<Box as="article" id="post-1">Content</Box>

// Renders as a custom component
<Box as={Link} to="/about">Go to About</Box>
```

### Typed Polymorphic Component

```tsx
import { type ElementType, type ComponentPropsWithoutRef } from "react";

type TextProps<T extends ElementType> = {
  as?: T;
  size?: "sm" | "md" | "lg";
  weight?: "normal" | "bold";
  children: ReactNode;
} & Omit<ComponentPropsWithoutRef<T>, "as" | "size" | "weight">;

function Text<T extends ElementType = "span">({
  as,
  size = "md",
  weight = "normal",
  children,
  className,
  ...props
}: TextProps<T>) {
  const Component = as || "span";

  const sizeClasses = { sm: "text-sm", md: "text-base", lg: "text-lg" };
  const weightClasses = { normal: "font-normal", bold: "font-bold" };

  return (
    <Component
      className={`${sizeClasses[size]} ${weightClasses[weight]} ${className ?? ""}`}
      {...props}
    >
      {children}
    </Component>
  );
}
```

### Usage

```tsx
<Text size="lg" weight="bold">Title</Text>
<Text as="p" size="sm">Paragraph text</Text>
<Text as="h1" size="lg" weight="bold">Heading</Text>
<Text as="label" htmlFor="email">Email</Text>
```

---

## Render Slot with Function Props

Slots can also accept **functions** to provide data back to the consumer:

```tsx
interface DataTableProps<T> {
  data: T[];
  columns: Column<T>[];
  renderRow?: (item: T, index: number) => ReactNode;
  renderEmpty?: () => ReactNode;
  renderHeader?: (column: Column<T>) => ReactNode;
}

function DataTable<T>({
  data,
  columns,
  renderRow,
  renderEmpty,
  renderHeader,
}: DataTableProps<T>) {
  if (data.length === 0) {
    return renderEmpty?.() ?? <p>No data available</p>;
  }

  return (
    <table>
      <thead>
        <tr>
          {columns.map((col) => (
            <th key={col.key}>
              {renderHeader ? renderHeader(col) : col.label}
            </th>
          ))}
        </tr>
      </thead>
      <tbody>
        {data.map((item, index) =>
          renderRow ? (
            renderRow(item, index)
          ) : (
            <tr key={index}>
              {columns.map((col) => (
                <td key={col.key}>{String(item[col.key as keyof T])}</td>
              ))}
            </tr>
          )
        )}
      </tbody>
    </table>
  );
}
```

---

## Inversion of Control Summary

| Level | Control | Example |
|---|---|---|
| **No IoC** | Component controls everything | `<Table data={data} />` |
| **Slot props** | Consumer controls what renders in specific areas | `<Table header={<MyHeader />} />` |
| **Render props** | Consumer controls how each item renders | `<Table renderRow={(item) => ...} />` |
| **`asChild`/`as`** | Consumer controls the underlying element | `<Button asChild><Link /></Button>` |
| **Headless** | Consumer controls all rendering | `useTable({ data })` → return own markup |

> [!tip] Progressive Disclosure of Control
> Design components that work with sensible defaults but allow consumers to **progressively take more control** through slots, render props, and headless patterns.

---

## Key Takeaways

1. **Slots** are named props (`header`, `footer`, `actions`) where consumers inject content
2. React uses **composition over inheritance** — pass content as props, not via `extends`
3. The **`asChild` pattern** (Radix) lets children inherit component behavior while using their own element
4. **Polymorphic components** (`as` prop) let consumers choose the rendered element
5. Slots provide **inversion of control** — the component handles layout/behavior, the consumer handles content
6. Progressive control: defaults → slots → render props → headless
7. Always provide **sensible defaults** so the component works without slots
