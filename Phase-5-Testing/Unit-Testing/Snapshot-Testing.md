# Snapshot Testing: When It's Useful

## Overview

Snapshot testing captures the rendered output of a component (or any serializable value) and stores it in a file. On subsequent runs, the new output is compared against the stored snapshot. If they differ, the test fails.

> [!note] What is a snapshot?
> A snapshot is a serialized representation of your component's output — typically the rendered DOM tree stored as a `.snap` file alongside your tests.

---

## 1. Basic Snapshot Testing

```tsx
// Badge.tsx
interface BadgeProps {
  label: string;
  variant: "success" | "warning" | "error";
}

export function Badge({ label, variant }: BadgeProps) {
  const colors = {
    success: "bg-green-100 text-green-800",
    warning: "bg-yellow-100 text-yellow-800",
    error: "bg-red-100 text-red-800",
  };

  return (
    <span className={`px-2 py-1 rounded-full text-sm ${colors[variant]}`}>
      {label}
    </span>
  );
}
```

```tsx
// Badge.test.tsx
import { render } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { Badge } from "./Badge";

describe("Badge", () => {
  it("should match snapshot for success variant", () => {
    const { container } = render(<Badge label="Active" variant="success" />);
    expect(container.firstChild).toMatchSnapshot();
  });

  it("should match snapshot for error variant", () => {
    const { container } = render(<Badge label="Failed" variant="error" />);
    expect(container.firstChild).toMatchSnapshot();
  });
});
```

### Generated Snapshot File

```
// Badge.test.tsx.snap

exports[`Badge > should match snapshot for success variant 1`] = `
<span
  class="px-2 py-1 rounded-full text-sm bg-green-100 text-green-800"
>
  Active
</span>
`;

exports[`Badge > should match snapshot for error variant 1`] = `
<span
  class="px-2 py-1 rounded-full text-sm bg-red-100 text-red-800"
>
  Failed
</span>
`;
```

---

## 2. Inline Snapshots

Instead of external `.snap` files, inline snapshots are stored **directly in the test file**:

```tsx
import { render } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { Badge } from "./Badge";

describe("Badge", () => {
  it("should match inline snapshot", () => {
    const { container } = render(<Badge label="Active" variant="success" />);

    // First run: Vitest fills this in automatically
    expect(container.firstChild).toMatchInlineSnapshot(`
      <span
        class="px-2 py-1 rounded-full text-sm bg-green-100 text-green-800"
      >
        Active
      </span>
    `);
  });
});
```

> [!tip] Inline snapshots are often better
> They keep the expected output next to the assertion — easier to review in PRs and no separate `.snap` files to manage.

---

## 3. Snapshot Testing Non-Component Data

Snapshots work on **any serializable value**, not just DOM:

```ts
// formatUserReport.ts
export function formatUserReport(users: { name: string; score: number }[]) {
  return users
    .sort((a, b) => b.score - a.score)
    .map((u, i) => `${i + 1}. ${u.name}: ${u.score}`)
    .join("\n");
}
```

```ts
// formatUserReport.test.ts
import { describe, it, expect } from "vitest";
import { formatUserReport } from "./formatUserReport";

describe("formatUserReport", () => {
  it("should format the report correctly", () => {
    const users = [
      { name: "Alice", score: 95 },
      { name: "Bob", score: 87 },
      { name: "Charlie", score: 92 },
    ];

    expect(formatUserReport(users)).toMatchInlineSnapshot(`
      "1. Alice: 95
      2. Charlie: 92
      3. Bob: 87"
    `);
  });
});
```

### Error Messages

```ts
// errors.ts
export class ValidationError extends Error {
  constructor(
    public field: string,
    public code: string,
  ) {
    super(`Validation failed for "${field}": ${code}`);
    this.name = "ValidationError";
  }
}
```

```ts
// errors.test.ts
import { describe, it, expect } from "vitest";
import { ValidationError } from "./errors";

describe("ValidationError", () => {
  it("should produce correct error message", () => {
    const error = new ValidationError("email", "INVALID_FORMAT");

    expect(error.message).toMatchInlineSnapshot(
      `"Validation failed for "email": INVALID_FORMAT"`,
    );
    expect(error.field).toBe("email");
    expect(error.code).toBe("INVALID_FORMAT");
  });
});
```

---

## 4. Updating Snapshots

When a snapshot change is intentional, update them:

```bash
# Vitest
vitest --update    # or press 'u' in watch mode

# Jest
jest --updateSnapshot
```

> [!warning] Review snapshot diffs carefully
> Always inspect what changed before updating. Blindly updating snapshots defeats their purpose.

---

## 5. Pros and Cons

### Pros

| Benefit                    | Description                                          |
| -------------------------- | ---------------------------------------------------- |
| **Quick regression catch** | Detects unintended changes to output                 |
| **Low effort to write**    | One line: `expect(x).toMatchSnapshot()`              |
| **Covers complex output**  | Captures full DOM trees or serialized structures     |
| **Easy to update**         | When change is intentional, one command updates them |

### Cons

| Drawback                 | Description                                            |
| ------------------------ | ------------------------------------------------------ |
| **Brittle**              | Any small change (class names, whitespace) breaks them |
| **Large diffs**          | Huge snapshot files are hard to review in PRs          |
| **False confidence**     | Passing snapshot ≠ correct behavior                    |
| **Mindless updates**     | Developers often press 'u' without reviewing           |
| **Not behavior-focused** | Tests structure, not what users experience             |

---

## 6. When to Use Snapshots

> [!tip] Good use cases
>
> - **Serialized data**: API responses, config objects, formatted strings
> - **Error messages**: Ensure error messages don't accidentally change
> - **Small, stable components**: Icons, badges, simple UI
> - **Generated code**: CLI output, code generators

> [!warning] Bad use cases
>
> - **Large components** with many children — diffs become unreadable
> - **Frequently changing UI** — constant snapshot updates add noise
> - **Components with dynamic data** — dates, random IDs break snapshots
> - **As the only test** — always pair with behavioral tests

---

## 7. Best Practices

```tsx
// ✅ GOOD: Small, focused snapshot
it("should render icon correctly", () => {
  const { container } = render(<CheckIcon size={24} />);
  expect(container.firstChild).toMatchInlineSnapshot(`
    <svg width="24" height="24" viewBox="0 0 24 24">
      <path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
    </svg>
  `);
});

// ❌ BAD: Huge component snapshot
it("should render dashboard", () => {
  const { container } = render(<Dashboard />);
  // This snapshot will be 500+ lines and break on every change
  expect(container).toMatchSnapshot();
});

// ✅ GOOD: Snapshot for serialized output
it("should serialize config correctly", () => {
  const config = generateConfig({ env: "production", region: "us-east-1" });
  expect(config).toMatchInlineSnapshot(`
    {
      "apiUrl": "https://api.prod.example.com",
      "region": "us-east-1",
      "debug": false,
      "timeout": 30000,
    }
  `);
});

// ✅ GOOD: Pair snapshot with behavioral tests
describe("Alert", () => {
  it("should match snapshot", () => {
    const { container } = render(<Alert type="error" message="Oops" />);
    expect(container.firstChild).toMatchSnapshot();
  });

  it("should display the error message", () => {
    render(<Alert type="error" message="Oops" />);
    expect(screen.getByRole("alert")).toHaveTextContent("Oops");
  });

  it("should have error styling", () => {
    render(<Alert type="error" message="Oops" />);
    expect(screen.getByRole("alert")).toHaveClass("alert-error");
  });
});
```

---

## Key Takeaways

> [!tip] Summary
>
> - Snapshot testing captures serialized output and compares it across runs.
> - **Inline snapshots** (`toMatchInlineSnapshot`) are preferred over `.snap` files.
> - Use for **small components, error messages, serialized data**.
> - **Don't rely on snapshots alone** — pair with behavioral assertions.
> - Always **review diffs** before updating snapshots.
> - Avoid snapshotting **large, dynamic, or frequently changing** components.
