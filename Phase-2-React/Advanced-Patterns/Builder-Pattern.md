# Builder Pattern for Complex Forms

## Overview

The **builder pattern** for forms uses configuration objects to **dynamically generate** form fields, validation, and layout. Instead of hardcoding every field, you define the form's structure as data and let a builder component render it.

---

## Why a Form Builder?

### The Problem: Repetitive Form Code

```tsx
// ❌ Every form is hand-written — repetitive, error-prone
function ContactForm() {
  return (
    <form>
      <div>
        <label htmlFor="name">Name *</label>
        <input id="name" required />
        {errors.name && <span>{errors.name}</span>}
      </div>
      <div>
        <label htmlFor="email">Email *</label>
        <input id="email" type="email" required />
        {errors.email && <span>{errors.email}</span>}
      </div>
      <div>
        <label htmlFor="message">Message</label>
        <textarea id="message" />
      </div>
      {/* ...repeat for every field */}
    </form>
  );
}
```

### The Solution: Configuration-Driven Forms

```tsx
// ✅ Define the form structure as data
const contactFormConfig: FieldConfig[] = [
  { name: "name", label: "Name", type: "text", required: true },
  { name: "email", label: "Email", type: "email", required: true },
  { name: "message", label: "Message", type: "textarea" },
];

// Render from config
<DynamicForm fields={contactFormConfig} onSubmit={handleSubmit} />
```

---

## Field Configuration Types

```tsx
type FieldType =
  | "text"
  | "email"
  | "password"
  | "number"
  | "textarea"
  | "select"
  | "checkbox"
  | "radio"
  | "date"
  | "file";

interface ValidationRule {
  type: "required" | "minLength" | "maxLength" | "pattern" | "min" | "max" | "custom";
  value?: any;
  message: string;
}

interface SelectOption {
  label: string;
  value: string;
}

interface FieldConfig {
  name: string;
  label: string;
  type: FieldType;
  placeholder?: string;
  defaultValue?: any;
  required?: boolean;
  disabled?: boolean;
  validation?: ValidationRule[];
  options?: SelectOption[]; // For select, radio
  rows?: number;            // For textarea
  className?: string;
  helperText?: string;
  dependsOn?: {             // Conditional rendering
    field: string;
    value: any;
  };
}

interface FormConfig {
  fields: FieldConfig[];
  submitText?: string;
  layout?: "vertical" | "horizontal" | "grid";
  columns?: number;
}
```

---

## Dynamic Form Builder Component

```tsx
import { useState, type FormEvent } from "react";

interface DynamicFormProps {
  config: FormConfig;
  onSubmit: (values: Record<string, any>) => void;
  initialValues?: Record<string, any>;
}

function DynamicForm({ config, onSubmit, initialValues = {} }: DynamicFormProps) {
  const [values, setValues] = useState<Record<string, any>>(() => {
    const defaults: Record<string, any> = {};
    config.fields.forEach((field) => {
      defaults[field.name] = initialValues[field.name] ?? field.defaultValue ?? "";
    });
    return defaults;
  });

  const [errors, setErrors] = useState<Record<string, string>>({});
  const [touched, setTouched] = useState<Record<string, boolean>>({});

  const handleChange = (name: string, value: any) => {
    setValues((prev) => ({ ...prev, [name]: value }));
    // Clear error on change
    if (errors[name]) {
      setErrors((prev) => {
        const next = { ...prev };
        delete next[name];
        return next;
      });
    }
  };

  const handleBlur = (name: string) => {
    setTouched((prev) => ({ ...prev, [name]: true }));
    validateField(name);
  };

  const validateField = (name: string): boolean => {
    const field = config.fields.find((f) => f.name === name);
    if (!field) return true;

    for (const rule of field.validation ?? []) {
      const value = values[name];

      switch (rule.type) {
        case "required":
          if (!value || (typeof value === "string" && !value.trim())) {
            setErrors((prev) => ({ ...prev, [name]: rule.message }));
            return false;
          }
          break;
        case "minLength":
          if (typeof value === "string" && value.length < rule.value) {
            setErrors((prev) => ({ ...prev, [name]: rule.message }));
            return false;
          }
          break;
        case "maxLength":
          if (typeof value === "string" && value.length > rule.value) {
            setErrors((prev) => ({ ...prev, [name]: rule.message }));
            return false;
          }
          break;
        case "pattern":
          if (typeof value === "string" && !new RegExp(rule.value).test(value)) {
            setErrors((prev) => ({ ...prev, [name]: rule.message }));
            return false;
          }
          break;
        case "custom":
          if (typeof rule.value === "function" && !rule.value(value, values)) {
            setErrors((prev) => ({ ...prev, [name]: rule.message }));
            return false;
          }
          break;
      }
    }

    // Handle required shorthand
    if (field.required && !values[name]) {
      setErrors((prev) => ({ ...prev, [name]: `${field.label} is required` }));
      return false;
    }

    return true;
  };

  const validateAll = (): boolean => {
    let valid = true;
    config.fields.forEach((field) => {
      if (!isFieldVisible(field)) return;
      if (!validateField(field.name)) {
        valid = false;
      }
    });
    return valid;
  };

  const isFieldVisible = (field: FieldConfig): boolean => {
    if (!field.dependsOn) return true;
    return values[field.dependsOn.field] === field.dependsOn.value;
  };

  const handleSubmit = (e: FormEvent) => {
    e.preventDefault();
    // Touch all fields
    const allTouched: Record<string, boolean> = {};
    config.fields.forEach((f) => (allTouched[f.name] = true));
    setTouched(allTouched);

    if (validateAll()) {
      onSubmit(values);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <div
        className={
          config.layout === "grid"
            ? `grid grid-cols-${config.columns ?? 2} gap-4`
            : "flex flex-col gap-4"
        }
      >
        {config.fields.map((field) => {
          if (!isFieldVisible(field)) return null;

          return (
            <FieldRenderer
              key={field.name}
              field={field}
              value={values[field.name]}
              error={touched[field.name] ? errors[field.name] : undefined}
              onChange={(value) => handleChange(field.name, value)}
              onBlur={() => handleBlur(field.name)}
            />
          );
        })}
      </div>

      <button type="submit" className="mt-4 btn-primary">
        {config.submitText ?? "Submit"}
      </button>
    </form>
  );
}
```

---

## Field Renderer Component

```tsx
interface FieldRendererProps {
  field: FieldConfig;
  value: any;
  error?: string;
  onChange: (value: any) => void;
  onBlur: () => void;
}

function FieldRenderer({ field, value, error, onChange, onBlur }: FieldRendererProps) {
  const id = `field-${field.name}`;

  return (
    <div className={`form-field ${field.className ?? ""}`}>
      <label htmlFor={id} className="form-label">
        {field.label}
        {field.required && <span className="text-red-500 ml-1">*</span>}
      </label>

      {renderInput(field, id, value, onChange, onBlur)}

      {field.helperText && !error && (
        <p className="text-sm text-gray-500 mt-1">{field.helperText}</p>
      )}

      {error && (
        <p className="text-sm text-red-500 mt-1" role="alert">
          {error}
        </p>
      )}
    </div>
  );
}

function renderInput(
  field: FieldConfig,
  id: string,
  value: any,
  onChange: (value: any) => void,
  onBlur: () => void
) {
  const commonProps = {
    id,
    name: field.name,
    disabled: field.disabled,
    placeholder: field.placeholder,
    onBlur,
  };

  switch (field.type) {
    case "textarea":
      return (
        <textarea
          {...commonProps}
          value={value}
          rows={field.rows ?? 4}
          onChange={(e) => onChange(e.target.value)}
          className="form-textarea"
        />
      );

    case "select":
      return (
        <select
          {...commonProps}
          value={value}
          onChange={(e) => onChange(e.target.value)}
          className="form-select"
        >
          <option value="">Select...</option>
          {field.options?.map((opt) => (
            <option key={opt.value} value={opt.value}>
              {opt.label}
            </option>
          ))}
        </select>
      );

    case "checkbox":
      return (
        <input
          {...commonProps}
          type="checkbox"
          checked={!!value}
          onChange={(e) => onChange(e.target.checked)}
          className="form-checkbox"
        />
      );

    case "radio":
      return (
        <div className="flex gap-4">
          {field.options?.map((opt) => (
            <label key={opt.value} className="flex items-center gap-2">
              <input
                type="radio"
                name={field.name}
                value={opt.value}
                checked={value === opt.value}
                onChange={() => onChange(opt.value)}
                onBlur={onBlur}
              />
              {opt.label}
            </label>
          ))}
        </div>
      );

    default:
      return (
        <input
          {...commonProps}
          type={field.type}
          value={value}
          onChange={(e) => onChange(e.target.value)}
          className="form-input"
        />
      );
  }
}
```

---

## Full Example: User Registration Form

```tsx
const registrationConfig: FormConfig = {
  submitText: "Create Account",
  layout: "grid",
  columns: 2,
  fields: [
    {
      name: "firstName",
      label: "First Name",
      type: "text",
      required: true,
      validation: [
        { type: "minLength", value: 2, message: "At least 2 characters" },
      ],
    },
    {
      name: "lastName",
      label: "Last Name",
      type: "text",
      required: true,
    },
    {
      name: "email",
      label: "Email",
      type: "email",
      required: true,
      validation: [
        {
          type: "pattern",
          value: "^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$",
          message: "Invalid email address",
        },
      ],
    },
    {
      name: "password",
      label: "Password",
      type: "password",
      required: true,
      validation: [
        { type: "minLength", value: 8, message: "At least 8 characters" },
        {
          type: "pattern",
          value: "(?=.*[A-Z])(?=.*[0-9])",
          message: "Must contain uppercase letter and number",
        },
      ],
    },
    {
      name: "role",
      label: "Role",
      type: "select",
      required: true,
      options: [
        { label: "Developer", value: "developer" },
        { label: "Designer", value: "designer" },
        { label: "Manager", value: "manager" },
      ],
    },
    {
      name: "experience",
      label: "Years of Experience",
      type: "number",
      dependsOn: { field: "role", value: "developer" },
      helperText: "How many years of development experience?",
    },
    {
      name: "newsletter",
      label: "Subscribe to newsletter",
      type: "checkbox",
      defaultValue: true,
    },
  ],
};

function RegistrationPage() {
  const handleSubmit = async (values: Record<string, any>) => {
    console.log("Form submitted:", values);
    await api.createUser(values);
  };

  return (
    <div className="max-w-2xl mx-auto p-6">
      <h1 className="text-2xl font-bold mb-6">Create Account</h1>
      <DynamicForm config={registrationConfig} onSubmit={handleSubmit} />
    </div>
  );
}
```

> [!tip] Conditional Fields with `dependsOn`
> Notice how `experience` only shows when `role` is `"developer"`. The `dependsOn` property makes fields conditional without writing visibility logic.

---

## Extending: Custom Field Types

Register custom field renderers for specialized inputs:

```tsx
const fieldRegistry: Record<string, React.ComponentType<FieldRendererProps>> = {};

function registerField(type: string, component: React.ComponentType<FieldRendererProps>) {
  fieldRegistry[type] = component;
}

// Register a custom rich text editor field
registerField("richtext", ({ field, value, onChange }) => (
  <RichTextEditor
    value={value}
    onChange={onChange}
    placeholder={field.placeholder}
  />
));

// Now usable in config
const config: FormConfig = {
  fields: [
    { name: "bio", label: "Bio", type: "richtext" as any },
  ],
};
```

---

## Key Takeaways

1. The builder pattern generates forms from **configuration objects**
2. Reduces code duplication across similar forms
3. **Validation rules** are declarative — part of the config
4. **Conditional fields** via `dependsOn` cleanly handle complex visibility logic
5. Extend with **custom field types** via a registry pattern
6. Pairs well with **React Hook Form** or **Formik** for more robust form state management
7. Great for: admin panels, CMS forms, settings pages, surveys, multi-step wizards
8. Use typed configs (`FormConfig`, `FieldConfig`) for type safety and autocompletion

> [!warning] When NOT to Use
> For simple 3-5 field forms, a builder pattern adds unnecessary abstraction. Use it when you have many forms with similar patterns or need to generate forms dynamically (e.g., from API schemas).
