# Compound Components Pattern

## Overview

The **compound components** pattern creates a set of components that work together to form a complete UI element, sharing implicit state. Think of it like HTML's `<select>` and `<option>` — they're meaningless alone but powerful together.

---

## What Are Compound Components?

```tsx
{/* HTML compound components — select and option work together */}
<select>
  <option value="a">Option A</option>
  <option value="b">Option B</option>
</select>

{/* React compound components — same idea */}
<Accordion>
  <Accordion.Item>
    <Accordion.Trigger>Section 1</Accordion.Trigger>
    <Accordion.Content>Content for section 1</Accordion.Content>
  </Accordion.Item>
</Accordion>
```

### Why Use This Pattern?

- **Flexible API** — consumers control layout and composition
- **Implicit state sharing** — parent manages state, children access it
- **Clean JSX** — no prop drilling through intermediate components
- **Customizable** — consumers can add classes, wrapper elements, reorder children

> [!tip] Compound Components vs Monolithic Props
> ```tsx
> {/* ❌ Monolithic — rigid, hard to customize */}
> <Tabs items={[{ label: "Tab 1", content: <Content1 /> }]} />
>
> {/* ✅ Compound — flexible, composable */}
> <Tabs>
>   <Tabs.List>
>     <Tabs.Tab>Tab 1</Tabs.Tab>
>   </Tabs.List>
>   <Tabs.Panel>
>     <Content1 />
>   </Tabs.Panel>
> </Tabs>
> ```

---

## Implementation with Context

The modern and recommended approach — use React Context to share state between compound components.

### Example: Accordion

```tsx
import {
  createContext,
  useContext,
  useState,
  useCallback,
  type ReactNode,
} from "react";

// --- Context ---
interface AccordionContextType {
  openItems: Set<string>;
  toggle: (id: string) => void;
}

const AccordionContext = createContext<AccordionContextType | null>(null);

function useAccordionContext() {
  const context = useContext(AccordionContext);
  if (!context) {
    throw new Error("Accordion components must be used within <Accordion>");
  }
  return context;
}

// --- Root Component ---
interface AccordionProps {
  children: ReactNode;
  defaultOpen?: string[];
  allowMultiple?: boolean;
}

function Accordion({ children, defaultOpen = [], allowMultiple = false }: AccordionProps) {
  const [openItems, setOpenItems] = useState<Set<string>>(
    new Set(defaultOpen)
  );

  const toggle = useCallback(
    (id: string) => {
      setOpenItems((prev) => {
        const next = new Set(prev);
        if (next.has(id)) {
          next.delete(id);
        } else {
          if (!allowMultiple) {
            next.clear();
          }
          next.add(id);
        }
        return next;
      });
    },
    [allowMultiple]
  );

  return (
    <AccordionContext.Provider value={{ openItems, toggle }}>
      <div className="accordion" role="region">
        {children}
      </div>
    </AccordionContext.Provider>
  );
}

// --- Item Component ---
interface ItemProps {
  id: string;
  children: ReactNode;
}

const ItemContext = createContext<string>("");

function Item({ id, children }: ItemProps) {
  return (
    <ItemContext.Provider value={id}>
      <div className="accordion-item">{children}</div>
    </ItemContext.Provider>
  );
}

// --- Trigger Component ---
function Trigger({ children }: { children: ReactNode }) {
  const { openItems, toggle } = useAccordionContext();
  const id = useContext(ItemContext);
  const isOpen = openItems.has(id);

  return (
    <button
      className="accordion-trigger"
      onClick={() => toggle(id)}
      aria-expanded={isOpen}
    >
      {children}
      <span>{isOpen ? "▲" : "▼"}</span>
    </button>
  );
}

// --- Content Component ---
function Content({ children }: { children: ReactNode }) {
  const { openItems } = useAccordionContext();
  const id = useContext(ItemContext);
  const isOpen = openItems.has(id);

  if (!isOpen) return null;

  return (
    <div className="accordion-content" role="region">
      {children}
    </div>
  );
}

// --- Attach sub-components ---
Accordion.Item = Item;
Accordion.Trigger = Trigger;
Accordion.Content = Content;

export { Accordion };
```

### Usage

```tsx
function FAQ() {
  return (
    <Accordion defaultOpen={["q1"]} allowMultiple>
      <Accordion.Item id="q1">
        <Accordion.Trigger>What is React?</Accordion.Trigger>
        <Accordion.Content>
          <p>React is a JavaScript library for building user interfaces.</p>
        </Accordion.Content>
      </Accordion.Item>

      <Accordion.Item id="q2">
        <Accordion.Trigger>What are hooks?</Accordion.Trigger>
        <Accordion.Content>
          <p>Hooks let you use state and other React features in function components.</p>
        </Accordion.Content>
      </Accordion.Item>

      <Accordion.Item id="q3">
        <Accordion.Trigger>What is JSX?</Accordion.Trigger>
        <Accordion.Content>
          <p>JSX is a syntax extension that lets you write HTML-like markup in JavaScript.</p>
        </Accordion.Content>
      </Accordion.Item>
    </Accordion>
  );
}
```

---

## Example: Tabs Component

```tsx
import { createContext, useContext, useState, type ReactNode } from "react";

// --- Context ---
interface TabsContextType {
  activeTab: string;
  setActiveTab: (id: string) => void;
}

const TabsContext = createContext<TabsContextType | null>(null);

function useTabsContext() {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error("Tabs components must be used within <Tabs>");
  return ctx;
}

// --- Root ---
function Tabs({
  children,
  defaultTab,
}: {
  children: ReactNode;
  defaultTab: string;
}) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

// --- Tab List ---
function TabList({ children }: { children: ReactNode }) {
  return (
    <div className="tab-list" role="tablist">
      {children}
    </div>
  );
}

// --- Tab (Trigger) ---
function Tab({ id, children }: { id: string; children: ReactNode }) {
  const { activeTab, setActiveTab } = useTabsContext();

  return (
    <button
      role="tab"
      aria-selected={activeTab === id}
      className={`tab ${activeTab === id ? "active" : ""}`}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  );
}

// --- Tab Panel ---
function TabPanel({ id, children }: { id: string; children: ReactNode }) {
  const { activeTab } = useTabsContext();

  if (activeTab !== id) return null;

  return (
    <div role="tabpanel" className="tab-panel">
      {children}
    </div>
  );
}

// --- Attach sub-components ---
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

export { Tabs };
```

### Usage

```tsx
function SettingsPage() {
  return (
    <Tabs defaultTab="general">
      <Tabs.List>
        <Tabs.Tab id="general">General</Tabs.Tab>
        <Tabs.Tab id="security">Security</Tabs.Tab>
        <Tabs.Tab id="notifications">Notifications</Tabs.Tab>
      </Tabs.List>

      <Tabs.Panel id="general">
        <GeneralSettings />
      </Tabs.Panel>
      <Tabs.Panel id="security">
        <SecuritySettings />
      </Tabs.Panel>
      <Tabs.Panel id="notifications">
        <NotificationSettings />
      </Tabs.Panel>
    </Tabs>
  );
}
```

---

## Flexible vs Rigid APIs

| Approach | Pros | Cons |
|---|---|---|
| **Compound (flexible)** | Composable, customizable layout, accessible | More boilerplate, learning curve |
| **Config-based (rigid)** | Simple API, less code for consumers | Hard to customize, limited layout control |

### When to Use Compound Components

- **UI libraries** — maximum flexibility for consumers
- **Complex interactions** — tabs, accordions, dropdowns, menus
- **Accessibility** — easier to add ARIA roles to individual parts
- **Varying layouts** — consumers need to wrap/reorder parts

### When Config-Based is Fine

- **Internal components** — your team controls usage
- **Simple cases** — no layout customization needed
- **Data-driven** — content comes from an API

---

## Legacy Approach: React.Children

Before Context, compound components used `React.Children.map` to clone children and inject props:

```tsx
// ❌ Legacy approach — fragile, breaks with wrappers
function Accordion({ children }) {
  const [openIndex, setOpenIndex] = useState(0);

  return (
    <div>
      {React.Children.map(children, (child, index) =>
        React.cloneElement(child, {
          isOpen: index === openIndex,
          onToggle: () => setOpenIndex(index),
        })
      )}
    </div>
  );
}
```

> [!warning] Avoid React.Children Approach
> This breaks if you wrap children in a `<div>`, use fragments, or conditionally render. The Context-based approach is more robust and the recommended pattern.

---

## Key Takeaways

1. Compound components share **implicit state** through Context
2. They provide a **flexible, composable API** — consumers control layout
3. Always throw an error if sub-components are used **outside the parent**
4. Attach sub-components to the root: `Accordion.Item = Item`
5. Use the **Context-based** approach, not `React.Children.map`
6. Add proper **ARIA attributes** for accessibility
7. Great for: tabs, accordions, dropdowns, menus, form groups, dialogs
