# Input Validation and Output Encoding

## Overview

Input validation and output encoding are complementary defenses:

- **Input validation** — reject bad data before processing
- **Output encoding** — transform data so it's safe for its context (HTML, URL, SQL)

> [!note]
> Client-side validation is for **user experience** (immediate feedback). Server-side validation is for **security**. Always do both.

---

## Client-Side Validation

### HTML5 Built-in Validation

```html
<form>
  <input type="email" required placeholder="Email" />
  <input type="url" required placeholder="Website URL" />
  <input type="number" min="0" max="100" step="1" />
  <input type="text" pattern="[A-Za-z]{3,}" title="At least 3 letters" />
  <input type="text" minlength="3" maxlength="50" required />
  <button type="submit">Submit</button>
</form>
```

### React Form Validation

```tsx
import { useState } from "react";

interface FormErrors {
  email?: string;
  password?: string;
  name?: string;
}

function RegistrationForm() {
  const [errors, setErrors] = useState<FormErrors>({});

  function validate(field: string, value: string): string | undefined {
    switch (field) {
      case "email":
        if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) return "Invalid email";
        break;
      case "password":
        if (value.length < 8) return "At least 8 characters";
        if (!/[A-Z]/.test(value)) return "Needs an uppercase letter";
        if (!/[0-9]/.test(value)) return "Needs a number";
        break;
      case "name":
        if (value.length < 2) return "At least 2 characters";
        if (!/^[a-zA-Z\s'-]+$/.test(value)) return "Invalid characters";
        break;
    }
    return undefined;
  }

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    const { name, value } = e.target;
    const error = validate(name, value);
    setErrors((prev) => ({ ...prev, [name]: error }));
  }

  return (
    <form>
      <input name="name" onChange={handleChange} />
      {errors.name && <span className="error">{errors.name}</span>}

      <input name="email" type="email" onChange={handleChange} />
      {errors.email && <span className="error">{errors.email}</span>}

      <input name="password" type="password" onChange={handleChange} />
      {errors.password && <span className="error">{errors.password}</span>}
    </form>
  );
}
```

---

## Server-Side Validation with Zod

```bash
npm install zod
```

### Basic Schema Validation

```typescript
import { z } from "zod";

// Define schema
const UserSchema = z.object({
  name: z
    .string()
    .min(2, "Name must be at least 2 characters")
    .max(100, "Name too long")
    .regex(/^[a-zA-Z\s'-]+$/, "Name contains invalid characters"),

  email: z.string().email("Invalid email address").max(255),

  password: z
    .string()
    .min(8, "Password must be at least 8 characters")
    .regex(/[A-Z]/, "Must contain uppercase letter")
    .regex(/[0-9]/, "Must contain a number")
    .regex(/[^a-zA-Z0-9]/, "Must contain a special character"),

  age: z.number().int().min(13, "Must be at least 13").max(120, "Invalid age"),

  website: z.string().url("Invalid URL").optional(),

  role: z.enum(["user", "admin", "editor"]),
});

type User = z.infer<typeof UserSchema>;

// Validate
const result = UserSchema.safeParse(requestBody);

if (!result.success) {
  console.log(result.error.flatten());
  // { fieldErrors: { email: ['Invalid email'], password: ['Must contain...'] } }
} else {
  const user: User = result.data; // Fully typed and validated
}
```

### Next.js Server Action Validation

```tsx
"use server";

import { z } from "zod";

const ContactSchema = z.object({
  name: z.string().min(2).max(100).trim(),
  email: z.string().email().toLowerCase(),
  message: z.string().min(10).max(5000).trim(),
});

export async function submitContact(formData: FormData) {
  const raw = {
    name: formData.get("name"),
    email: formData.get("email"),
    message: formData.get("message"),
  };

  const result = ContactSchema.safeParse(raw);

  if (!result.success) {
    return {
      errors: result.error.flatten().fieldErrors,
      success: false,
    };
  }

  // result.data is validated and typed
  await saveToDatabase(result.data);
  return { success: true };
}
```

### Zod Transform and Refinement

```typescript
const SearchSchema = z.object({
  query: z
    .string()
    .trim()
    .min(1, "Search cannot be empty")
    .transform((val) => val.replace(/[<>"'&]/g, "")), // Strip dangerous chars

  page: z.coerce.number().int().positive().default(1),

  sort: z.enum(["date", "relevance", "price"]).default("relevance"),
});

// Complex validation with refine
const DateRangeSchema = z
  .object({
    startDate: z.coerce.date(),
    endDate: z.coerce.date(),
  })
  .refine((data) => data.endDate > data.startDate, {
    message: "End date must be after start date",
    path: ["endDate"],
  });
```

---

## HTML Encoding

Encode special characters to prevent them from being interpreted as HTML.

```typescript
// HTML encoding function
function encodeHTML(str: string): string {
  const map: Record<string, string> = {
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#x27;",
    "/": "&#x2F;",
  };
  return str.replace(/[&<>"'/]/g, (char) => map[char]);
}

// Usage
const userInput = '<script>alert("XSS")</script>';
const safe = encodeHTML(userInput);
// Output: &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;
```

> [!tip]
> React handles HTML encoding automatically in JSX. You only need manual encoding when writing raw HTML (server-side templates, email templates).

---

## URL Encoding

```typescript
// Encode query parameters
const searchQuery = "hello world & more <script>";
const safeURL = `/search?q=${encodeURIComponent(searchQuery)}`;
// /search?q=hello%20world%20%26%20more%20%3Cscript%3E

// Decode
const decoded = decodeURIComponent("hello%20world");
// 'hello world'

// Validate URL before using
function createSafeURL(userInput: string, base: string): URL | null {
  try {
    const url = new URL(userInput, base);
    // Only allow http/https
    if (!["http:", "https:"].includes(url.protocol)) return null;
    return url;
  } catch {
    return null;
  }
}
```

---

## SQL Injection Prevention

### Parameterized Queries

```typescript
// ❌ VULNERABLE — string concatenation
const query = `SELECT * FROM users WHERE email = '${email}'`;
// email could be: ' OR '1'='1' --

// ✅ SAFE — parameterized query (Prisma)
const user = await prisma.user.findUnique({
  where: { email }, // Prisma handles parameterization
});

// ✅ SAFE — parameterized query (raw SQL)
const user = await prisma.$queryRaw`
  SELECT * FROM users WHERE email = ${email}
`;
// The template literal is handled as a parameterized query

// ✅ SAFE — pg (node-postgres)
const result = await pool.query(
  "SELECT * FROM users WHERE email = $1 AND active = $2",
  [email, true],
);
```

> [!warning]
> **Never** concatenate user input into SQL strings. Always use parameterized queries or an ORM like Prisma.

### NoSQL Injection Prevention

```typescript
// ❌ VULNERABLE — MongoDB operator injection
const user = await db.collection("users").findOne({
  email: req.body.email, // Could be { $gt: "" } → matches all users
});

// ✅ SAFE — Validate type with Zod
const LoginSchema = z.object({
  email: z.string().email(), // Must be a string, not an object
  password: z.string(),
});

const { email, password } = LoginSchema.parse(req.body);
const user = await db.collection("users").findOne({ email });
```

---

## Sanitization Utilities

```typescript
// Sanitize input for different contexts
const sanitize = {
  // Plain text — strip all HTML
  text(input: string): string {
    return input.replace(/<[^>]*>/g, "").trim();
  },

  // Filename — remove path traversal
  filename(input: string): string {
    return input.replace(/[^a-zA-Z0-9._-]/g, "_").substring(0, 255);
  },

  // Integer — strict parsing
  integer(input: string): number | null {
    const parsed = parseInt(input, 10);
    return Number.isFinite(parsed) ? parsed : null;
  },

  // Slug — URL-safe string
  slug(input: string): string {
    return input
      .toLowerCase()
      .trim()
      .replace(/[^a-z0-9]+/g, "-")
      .replace(/^-+|-+$/g, "");
  },
};
```

---

## Validation Checklist

| Input Type | Client Validation         | Server Validation                 |
| ---------- | ------------------------- | --------------------------------- |
| Email      | `type="email"` + regex    | Zod `.email()` + verification     |
| Numbers    | `type="number"` + min/max | Zod `.number().int().min().max()` |
| Strings    | `maxlength` + pattern     | Zod `.string().max().regex()`     |
| URLs       | `type="url"`              | Zod `.url()` + protocol check     |
| Files      | `accept` attribute        | MIME type check + size limit      |
| SQL params | —                         | Parameterized queries / ORM       |

---

## Key Takeaways

- **Client-side** validation = user experience; **server-side** = security
- Use **Zod** for declarative, type-safe server validation
- Always use **parameterized queries** — never concatenate user input into SQL
- **HTML encode** output when rendering in HTML context
- **URL encode** user input in query parameters
- Validate **type, length, format, and range** for every input
- In React, JSX auto-escapes — but watch for `dangerouslySetInnerHTML` and `href`
