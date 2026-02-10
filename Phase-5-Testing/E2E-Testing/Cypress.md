# Cypress: Component Testing, Network Stubbing

## Overview

Cypress is a JavaScript-based end-to-end and component testing framework that runs directly in the browser. It provides real-time reloading, automatic waiting, time-travel debugging, and a powerful interactive test runner.

> [!note] Cypress Architecture
> Unlike Playwright (which controls browsers remotely), Cypress runs **inside** the browser alongside your app. This gives it direct access to the DOM but limits it to Chromium, Firefox, and WebKit (Electron by default).

---

## 1. Setup & Configuration

```bash
npm install -D cypress
npx cypress open   # Interactive setup wizard
```

```ts
// cypress.config.ts
import { defineConfig } from "cypress";

export default defineConfig({
  e2e: {
    baseUrl: "http://localhost:3000",
    specPattern: "cypress/e2e/**/*.cy.{ts,tsx}",
    viewportWidth: 1280,
    viewportHeight: 720,
    video: false,
    screenshotOnRunFailure: true,
    retries: {
      runMode: 2,
      openMode: 0,
    },
    setupNodeEvents(on, config) {
      // register plugins here
    },
  },
  component: {
    devServer: {
      framework: "react",
      bundler: "vite",
    },
    specPattern: "src/**/*.cy.{ts,tsx}",
  },
});
```

### TypeScript Support

```json
// cypress/tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM"],
    "types": ["cypress"]
  },
  "include": ["**/*.ts", "**/*.tsx"]
}
```

---

## 2. E2E Testing with `cy.visit()`

```ts
// cypress/e2e/auth.cy.ts
describe("Authentication", () => {
  beforeEach(() => {
    cy.visit("/login");
  });

  it("should display login form", () => {
    cy.get("h1").should("contain.text", "Sign In");
    cy.get('input[name="email"]').should("be.visible");
    cy.get('input[name="password"]').should("be.visible");
    cy.get('button[type="submit"]').should("contain.text", "Log In");
  });

  it("should login successfully", () => {
    cy.get('input[name="email"]').type("user@example.com");
    cy.get('input[name="password"]').type("password123");
    cy.get('button[type="submit"]').click();

    // Cypress auto-waits for URL change
    cy.url().should("include", "/dashboard");
    cy.get("h1").should("contain.text", "Dashboard");
  });

  it("should show error for wrong credentials", () => {
    cy.get('input[name="email"]').type("user@example.com");
    cy.get('input[name="password"]').type("wrongpassword");
    cy.get('button[type="submit"]').click();

    cy.get('[role="alert"]').should("contain.text", "Invalid credentials");
    cy.url().should("include", "/login");
  });
});
```

---

## 3. Component Testing with `cy.mount()`

> [!tip] Component testing runs your component in isolation
> It uses the same Cypress runner but renders just the component — much faster than full E2E tests.

```tsx
// src/components/TodoItem.tsx
interface TodoItemProps {
  text: string;
  completed: boolean;
  onToggle: () => void;
  onDelete: () => void;
}

export function TodoItem({
  text,
  completed,
  onToggle,
  onDelete,
}: TodoItemProps) {
  return (
    <li className={`todo-item ${completed ? "completed" : ""}`}>
      <input
        type="checkbox"
        checked={completed}
        onChange={onToggle}
        aria-label={`Toggle ${text}`}
      />
      <span className={completed ? "line-through" : ""}>{text}</span>
      <button onClick={onDelete} aria-label={`Delete ${text}`}>
        ×
      </button>
    </li>
  );
}
```

```tsx
// src/components/TodoItem.cy.tsx
import { TodoItem } from "./TodoItem";

describe("TodoItem", () => {
  it("should render uncompleted todo", () => {
    cy.mount(
      <TodoItem
        text="Buy milk"
        completed={false}
        onToggle={cy.stub().as("toggle")}
        onDelete={cy.stub().as("delete")}
      />,
    );

    cy.get("span").should("have.text", "Buy milk");
    cy.get("span").should("not.have.class", "line-through");
    cy.get('input[type="checkbox"]').should("not.be.checked");
  });

  it("should render completed todo", () => {
    cy.mount(
      <TodoItem
        text="Buy milk"
        completed={true}
        onToggle={cy.stub().as("toggle")}
        onDelete={cy.stub().as("delete")}
      />,
    );

    cy.get('input[type="checkbox"]').should("be.checked");
    cy.get("span").should("have.class", "line-through");
  });

  it("should call onToggle when checkbox clicked", () => {
    const onToggle = cy.stub().as("toggle");
    cy.mount(
      <TodoItem
        text="Buy milk"
        completed={false}
        onToggle={onToggle}
        onDelete={cy.stub()}
      />,
    );

    cy.get('input[type="checkbox"]').click();
    cy.get("@toggle").should("have.been.calledOnce");
  });

  it("should call onDelete when delete button clicked", () => {
    const onDelete = cy.stub().as("delete");
    cy.mount(
      <TodoItem
        text="Buy milk"
        completed={false}
        onToggle={cy.stub()}
        onDelete={onDelete}
      />,
    );

    cy.get('button[aria-label="Delete Buy milk"]').click();
    cy.get("@delete").should("have.been.calledOnce");
  });
});
```

---

## 4. Network Stubbing with `cy.intercept()`

```ts
// cypress/e2e/users.cy.ts
describe("Users Page", () => {
  it("should display users from API", () => {
    // Intercept and stub the API call
    cy.intercept("GET", "/api/users", {
      statusCode: 200,
      body: [
        { id: 1, name: "Alice", email: "alice@test.com" },
        { id: 2, name: "Bob", email: "bob@test.com" },
      ],
    }).as("getUsers");

    cy.visit("/users");

    // Wait for the intercepted request
    cy.wait("@getUsers");

    cy.get('[data-testid="user-card"]').should("have.length", 2);
    cy.contains("Alice").should("be.visible");
    cy.contains("Bob").should("be.visible");
  });

  it("should handle API errors", () => {
    cy.intercept("GET", "/api/users", {
      statusCode: 500,
      body: { message: "Internal Server Error" },
    }).as("getUsers");

    cy.visit("/users");
    cy.wait("@getUsers");

    cy.get('[role="alert"]').should("contain.text", "Something went wrong");
  });

  it("should send correct data on form submit", () => {
    cy.intercept("POST", "/api/users", (req) => {
      // Assert on the request body
      expect(req.body).to.deep.equal({
        name: "Charlie",
        email: "charlie@test.com",
      });

      req.reply({
        statusCode: 201,
        body: { id: 3, name: "Charlie", email: "charlie@test.com" },
      });
    }).as("createUser");

    cy.visit("/users/new");
    cy.get('input[name="name"]').type("Charlie");
    cy.get('input[name="email"]').type("charlie@test.com");
    cy.get('button[type="submit"]').click();

    cy.wait("@createUser");
    cy.contains("User created successfully").should("be.visible");
  });

  it("should handle network delay", () => {
    cy.intercept("GET", "/api/users", {
      statusCode: 200,
      body: [{ id: 1, name: "Alice" }],
      delay: 2000, // 2 second delay
    }).as("getUsers");

    cy.visit("/users");

    // Loading state should appear
    cy.contains("Loading").should("be.visible");

    cy.wait("@getUsers");

    // Loading should disappear, data should show
    cy.contains("Loading").should("not.exist");
    cy.contains("Alice").should("be.visible");
  });
});
```

### Dynamic Intercept Responses

```ts
it("should handle pagination", () => {
  let page = 1;

  cy.intercept("GET", "/api/users*", (req) => {
    const url = new URL(req.url);
    page = Number(url.searchParams.get("page") || 1);

    const users =
      page === 1
        ? [
            { id: 1, name: "Alice" },
            { id: 2, name: "Bob" },
          ]
        : [
            { id: 3, name: "Charlie" },
            { id: 4, name: "Diana" },
          ];

    req.reply({ statusCode: 200, body: users });
  }).as("getUsers");

  cy.visit("/users");
  cy.wait("@getUsers");
  cy.contains("Alice").should("be.visible");

  cy.get('[data-testid="next-page"]').click();
  cy.wait("@getUsers");
  cy.contains("Charlie").should("be.visible");
});
```

---

## 5. Assertions and Retries

> [!note] Cypress retries automatically
> Most Cypress assertions retry until they pass or timeout (default: 4s). You don't need explicit waits like `setTimeout`.

```ts
describe("Assertions", () => {
  it("common assertions", () => {
    cy.visit("/");

    // Visibility
    cy.get("h1").should("be.visible");
    cy.get(".modal").should("not.exist");

    // Text content
    cy.get("h1").should("have.text", "Welcome");
    cy.get("p").should("contain.text", "Hello");

    // Classes
    cy.get("button").should("have.class", "btn-primary");
    cy.get("input").should("not.have.class", "error");

    // Attributes
    cy.get("input").should("have.attr", "placeholder", "Search...");
    cy.get("button").should("be.disabled");

    // Length
    cy.get("li").should("have.length", 5);
    cy.get("li").should("have.length.greaterThan", 3);

    // Value
    cy.get("input").should("have.value", "");
    cy.get("select").should("have.value", "option1");

    // Chained assertions
    cy.get("h1")
      .should("be.visible")
      .and("have.text", "Welcome")
      .and("have.css", "color", "rgb(0, 0, 0)");
  });
});
```

---

## 6. Custom Commands

```ts
// cypress/support/commands.ts
declare global {
  namespace Cypress {
    interface Chainable {
      login(email: string, password: string): Chainable<void>;
      getByTestId(testId: string): Chainable<JQuery<HTMLElement>>;
    }
  }
}

Cypress.Commands.add("login", (email: string, password: string) => {
  cy.session([email, password], () => {
    cy.visit("/login");
    cy.get('input[name="email"]').type(email);
    cy.get('input[name="password"]').type(password);
    cy.get('button[type="submit"]').click();
    cy.url().should("include", "/dashboard");
  });
});

Cypress.Commands.add("getByTestId", (testId: string) => {
  return cy.get(`[data-testid="${testId}"]`);
});

export {};
```

```ts
// Usage in tests
it("should access dashboard", () => {
  cy.login("user@example.com", "password123");
  cy.visit("/dashboard");
  cy.getByTestId("welcome-message").should("be.visible");
});
```

---

## 7. Cypress vs Playwright Comparison

| Feature               | Cypress                   | Playwright                      |
| --------------------- | ------------------------- | ------------------------------- |
| **Architecture**      | Runs inside browser       | Controls browser externally     |
| **Browsers**          | Chromium, Firefox, WebKit | Chromium, Firefox, WebKit       |
| **Multi-tab support** | ❌ No                     | ✅ Yes                          |
| **Multi-origin**      | Limited (`cy.origin()`)   | ✅ Full support                 |
| **Parallel**          | Via Cypress Cloud (paid)  | ✅ Built-in, free               |
| **Component testing** | ✅ Built-in               | ✅ Experimental                 |
| **Auto-waiting**      | ✅ Yes                    | ✅ Yes                          |
| **Network stubbing**  | `cy.intercept()`          | `page.route()`                  |
| **Language**          | JavaScript/TypeScript     | JS/TS/Python/C#/Java            |
| **Debugging**         | Time-travel UI            | Trace viewer, VS Code extension |
| **Speed**             | Moderate                  | Fast (parallel by default)      |
| **Community**         | Large, mature             | Growing rapidly                 |

> [!tip] Which to choose?
>
> - **Playwright** — New projects, multi-browser, multi-tab, CI-focused
> - **Cypress** — Existing Cypress projects, prefer interactive runner, component testing

---

## Running Cypress

```bash
# Interactive mode
npx cypress open

# Headless mode (CI)
npx cypress run

# Specific spec file
npx cypress run --spec "cypress/e2e/auth.cy.ts"

# Specific browser
npx cypress run --browser chrome

# Component tests
npx cypress run --component
```

---

## Key Takeaways

> [!tip] Summary
>
> - Cypress runs **inside** the browser — great for debugging, limited for multi-tab.
> - Use **`cy.mount()`** for fast component testing in isolation.
> - **`cy.intercept()`** is powerful for network stubbing with assertions on requests.
> - Cypress **retries assertions** automatically — no manual waits needed.
> - Use **`cy.session()`** for efficient authentication caching across tests.
> - **Custom commands** keep tests DRY and readable.
> - Consider **Playwright** for new projects needing multi-browser parallel runs.
