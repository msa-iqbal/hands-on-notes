# Component Testing

Component testing is a software testing technique that verifies the behavior of individual UI components in isolation or within a controlled environment.

In frontend development, components are the building blocks of an application's user interface. They receive props, manage state, respond to user interactions, and render UI elements.

Component testing verifies that these components behave correctly from the perspective of their users and consuming application code.

Common testing targets include:

* Buttons and links.
* Input fields.
* Forms.
* Navigation menus.
* Dialogs and modals.
* Dropdowns.
* Tables.
* Cards.
* Custom React components.
* Components that depend on context or providers.

The primary objective is to verify that a component renders correctly, accepts the expected inputs, responds to interactions, and displays the appropriate output.

# 🗁 Understanding Component Testing

Consider a reusable button component.

```tsx
interface ButtonProps {
  children: React.ReactNode;
  variant?: "primary" | "secondary";
  disabled?: boolean;
  onClick?: () => void;
}

export function Button({
  children,
  variant = "primary",
  disabled = false,
  onClick,
}: ButtonProps) {
  return (
    <button
      className={`button button--${variant}`}
      disabled={disabled}
      onClick={onClick}
    >
      {children}
    </button>
  );
}
```

A component test can verify:

* The button renders.
* Its text is displayed.
* The default variant is applied.
* A different variant can be selected.
* Clicking the button invokes the callback.
* A disabled button cannot be activated.

These tests verify the component's public behavior without requiring the entire application.

# 🗁 Component Testing vs Unit Testing

Unit testing and component testing are closely related, but they emphasize different things.

| Aspect | Unit Testing | Component Testing |
| --- | --- | --- |
| Main target | Isolated logic | UI component |
| Environment | Often Node.js | Usually DOM environment |
| Interaction | Function calls | User interactions |
| Assertions | Return values and state | Rendered UI and behavior |
| Dependencies | Usually isolated | May use providers and context |
| Example | Calculate a discount | Test a discount form |

A component can contain unit-testable logic, but component testing focuses on how the UI behaves.

# 🗁 Component Testing Tools

Several tools are commonly used for React component testing.

| Tool | Purpose |
| --- | --- |
| Vitest | Test runner and assertions |
| Jest | Test runner and assertions |
| React Testing Library | Render and interact with React components |
| `@testing-library/user-event` | Simulate realistic user interactions |
| `@testing-library/jest-dom` | Additional DOM assertions |
| jsdom | Browser-like DOM environment |
| happy-dom | Lightweight browser-like environment |
| MSW | Mock API requests |
| Storybook | Develop and inspect components independently |
| Playwright | Browser-based component and E2E testing |

A common React testing setup combines Vitest, React Testing Library, user-event, and jsdom.

# 🗁 Installing Component Testing Dependencies

For a React project using Vite and Vitest:

```bash
npm install -D \
  vitest \
  jsdom \
  @testing-library/react \
  @testing-library/dom \
  @testing-library/user-event \
  @testing-library/jest-dom \
  @vitejs/plugin-react
```

Configure Vitest in `vite.config.ts`:

```ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],

  test: {
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    globals: false,
    css: true,
  },
});
```

Create the setup file:

```ts
// src/test/setup.ts

import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

afterEach(() => {
  cleanup();
});
```

The setup file imports additional DOM matchers and cleans up rendered components after each test.

React Testing Library normally performs automatic cleanup when the test environment provides the expected lifecycle hooks. Explicit cleanup is useful when automatic cleanup is not configured or when a project wants to make the setup behavior explicit.

Add test scripts:

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

# 🗁 Understanding render()

React Testing Library provides `render()` to render a React component into a DOM environment.

Example component:

```tsx
export function Greeting() {
  return <h1>Hello, React!</h1>;
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { Greeting } from "./greeting";

it("renders the greeting", () => {
  render(<Greeting />);

  expect(
    screen.getByRole("heading", {
      name: "Hello, React!",
    }),
  ).toBeInTheDocument();
});
```

`render()` returns useful utilities, including:

* `container`: The DOM container used for rendering.
* `baseElement`: The root element used for queries.
* `rerender()`: Renders the component again with new props.
* `unmount()`: Removes the rendered component.

Most tests should prefer queries from `screen` because they make the test intent clear and encourage querying the rendered interface.

# 🗁 Understanding screen

`screen` provides queries for finding elements in the rendered DOM.

Example:

```tsx
import { render, screen } from "@testing-library/react";

render(
  <button>Save changes</button>,
);

const button = screen.getByRole("button", {
  name: "Save changes",
});
```

Common query methods include:

| Query | Behavior |
| --- | --- |
| `getBy...` | Returns an element or throws if not found |
| `queryBy...` | Returns an element or `null` |
| `findBy...` | Returns a promise that resolves when an element appears |

These queries also have `AllBy` variations for finding multiple elements.

For example:

```tsx
screen.getByRole("button");
screen.getAllByRole("button");

screen.queryByText("Loading...");
screen.findByText("Dashboard");
```

Choose a query according to the expected behavior.

# 🗁 Understanding Query Priorities

React Testing Library encourages queries that resemble how users and assistive technologies interact with an application.

A useful priority order is:

* Accessible queries such as role and accessible name.
* Semantic queries such as label and placeholder.
* Visible text queries.
* Test IDs when semantic queries are not practical.
* DOM selectors only when necessary.

**Role and accessible name**

```tsx
screen.getByRole("button", {
  name: "Submit",
});
```

**Label text**

```tsx
screen.getByLabelText("Email address");
```

**Placeholder**

```tsx
screen.getByPlaceholderText("Enter your email");
```

**Visible text**

```tsx
screen.getByText("Welcome back");
```

**Test ID**

```tsx
screen.getByTestId("user-profile");
```

Prefer semantic queries because they encourage accessible component design and make tests less dependent on implementation details.

# 🗁 Understanding getBy, queryBy, and findBy

These query families serve different testing scenarios.

**getBy**

Use when the element should already exist.

```tsx
expect(
  screen.getByText("Welcome"),
).toBeInTheDocument();
```

If the element does not exist, the query throws an error.

**queryBy**

Use when an element may not exist, particularly for asserting absence.

```tsx
expect(
  screen.queryByText("Loading..."),
).not.toBeInTheDocument();
```

**findBy**

Use when an element is expected to appear asynchronously.

```tsx
expect(
  await screen.findByText("Profile loaded"),
).toBeInTheDocument();
```

`findBy` combines an asynchronous query with waiting behavior.

It is especially useful when components update after promises, timers, or asynchronous events.

# 🗁 Testing Component Rendering

Consider a product card:

```tsx
interface Product {
  id: number;
  name: string;
  price: number;
}

interface ProductCardProps {
  product: Product;
}

export function ProductCard({
  product,
}: ProductCardProps) {
  return (
    <article>
      <h2>{product.name}</h2>

      <p>
        ${product.price.toFixed(2)}
      </p>
    </article>
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { ProductCard } from "./product-card";

it("renders product information", () => {
  render(
    <ProductCard
      product={{
        id: 1,
        name: "Mechanical Keyboard",
        price: 79.99,
      }}
    />,
  );

  expect(
    screen.getByRole("heading", {
      name: "Mechanical Keyboard",
    }),
  ).toBeInTheDocument();

  expect(
    screen.getByText("$79.99"),
  ).toBeInTheDocument();
});
```

This verifies the component's visible output for the supplied props.

# 🗁 Testing Props

Props determine how a component behaves and what it renders.

A component test should verify important prop variations.

Example:

```tsx
interface StatusProps {
  status: "success" | "error" | "pending";
}

export function Status({
  status,
}: StatusProps) {
  const messages = {
    success: "Operation completed",
    error: "Something went wrong",
    pending: "Processing...",
  };

  return <p>{messages[status]}</p>;
}
```

Parameterized tests:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { Status } from "./status";

it.each([
  ["success", "Operation completed"],
  ["error", "Something went wrong"],
  ["pending", "Processing..."],
] as const)(
  "displays the correct message for %s",
  (status, expectedMessage) => {
    render(<Status status={status} />);

    expect(
      screen.getByText(expectedMessage),
    ).toBeInTheDocument();
  },
);
```

Test important combinations of props, especially those that affect rendering, accessibility, and user interactions.

# 🗁 Testing Conditional Rendering

Components often render different UI depending on their props or state.

Example:

```tsx
interface UserStatusProps {
  isLoggedIn: boolean;
}

export function UserStatus({
  isLoggedIn,
}: UserStatusProps) {
  if (isLoggedIn) {
    return <p>Welcome back!</p>;
  }

  return <p>Please log in.</p>;
}
```

Tests:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { UserStatus } from "./user-status";

it("shows a welcome message for authenticated users", () => {
  render(<UserStatus isLoggedIn={true} />);

  expect(
    screen.getByText("Welcome back!"),
  ).toBeInTheDocument();
});

it("shows a login message for guests", () => {
  render(<UserStatus isLoggedIn={false} />);

  expect(
    screen.getByText("Please log in."),
  ).toBeInTheDocument();
});
```

Test each meaningful rendering branch.

# 🗁 Testing User Interactions

Components frequently respond to user actions.

Examples include:

* Clicking buttons.
* Typing into inputs.
* Selecting options.
* Submitting forms.
* Opening dialogs.
* Expanding menus.
* Navigating tabs.

The `user-event` library simulates interactions in a way that more closely resembles actual user behavior than directly dispatching low-level events.

Example component:

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <section>
      <p>Count: {count}</p>

      <button
        onClick={() => setCount((value) => value + 1)}
      >
        Increment
      </button>
    </section>
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";
import { Counter } from "./counter";

it("increments the counter when clicked", async () => {
  const user = userEvent.setup();

  render(<Counter />);

  await user.click(
    screen.getByRole("button", {
      name: "Increment",
    }),
  );

  expect(
    screen.getByText("Count: 1"),
  ).toBeInTheDocument();
});
```

Notice that the test verifies the displayed result rather than inspecting the component's internal state.

# 🗁 Testing Button Components

Buttons are common reusable components.

Important test scenarios include:

* Correct accessible name.
* Click behavior.
* Disabled state.
* Loading state.
* Keyboard activation.
* Different variants.

Example:

```tsx
interface ButtonProps {
  children: React.ReactNode;
  disabled?: boolean;
  loading?: boolean;
  onClick?: () => void;
}

export function Button({
  children,
  disabled = false,
  loading = false,
  onClick,
}: ButtonProps) {
  return (
    <button
      disabled={disabled || loading}
      onClick={onClick}
    >
      {loading ? "Loading..." : children}
    </button>
  );
}
```

Tests:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { Button } from "./button";

it("calls the click handler", async () => {
  const user = userEvent.setup();
  const onClick = vi.fn();

  render(
    <Button onClick={onClick}>
      Save
    </Button>,
  );

  await user.click(
    screen.getByRole("button", {
      name: "Save",
    }),
  );

  expect(onClick).toHaveBeenCalledOnce();
});

it("does not activate when disabled", async () => {
  const user = userEvent.setup();
  const onClick = vi.fn();

  render(
    <Button
      disabled
      onClick={onClick}
    >
      Save
    </Button>,
  );

  await user.click(
    screen.getByRole("button", {
      name: "Save",
    }),
  );

  expect(onClick).not.toHaveBeenCalled();
});

it("displays the loading state", () => {
  render(
    <Button loading>
      Save
    </Button>,
  );

  expect(
    screen.getByRole("button", {
      name: "Loading...",
    }),
  ).toBeDisabled();
});
```

# 🗁 Testing Form Components

Forms combine several behaviors:

* User input.
* Validation.
* State updates.
* Submission.
* Error handling.
* Accessibility.

Example:

```tsx
import { useState } from "react";

interface LoginFormProps {
  onSubmit: (email: string) => void;
}

export function LoginForm({
  onSubmit,
}: LoginFormProps) {
  const [email, setEmail] = useState("");

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>,
  ) {
    event.preventDefault();

    if (!email.trim()) {
      return;
    }

    onSubmit(email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">
        Email
      </label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
      />

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { LoginForm } from "./login-form";

it("submits the entered email", async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();

  render(
    <LoginForm onSubmit={onSubmit} />,
  );

  await user.type(
    screen.getByRole("textbox", {
      name: "Email",
    }),
    "user@example.com",
  );

  await user.click(
    screen.getByRole("button", {
      name: "Login",
    }),
  );

  expect(onSubmit).toHaveBeenCalledWith(
    "user@example.com",
  );
});
```

Additional scenarios should verify empty values, invalid input, validation messages, and submission errors.

# 🗁 Testing Controlled Inputs

A controlled input receives its value from React state and updates through an event handler.

Example:

```tsx
import { useState } from "react";

export function SearchInput() {
  const [query, setQuery] = useState("");

  return (
    <input
      aria-label="Search"
      value={query}
      onChange={(event) => setQuery(event.target.value)}
    />
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";
import { SearchInput } from "./search-input";

it("updates the input value", async () => {
  const user = userEvent.setup();

  render(<SearchInput />);

  const input = screen.getByRole("textbox", {
    name: "Search",
  });

  await user.type(input, "React testing");

  expect(input).toHaveValue("React testing");
});
```

This verifies that user input is reflected in the rendered control.

# 🗁 Testing Asynchronous Components

Some components display information after an asynchronous operation.

Examples include:

* API-driven lists.
* Search results.
* User profiles.
* Product details.
* Dashboard statistics.

Consider:

```tsx
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
}

interface UserProfileProps {
  loadUser: () => Promise<User>;
}

export function UserProfile({
  loadUser,
}: UserProfileProps) {
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState(false);

  useEffect(() => {
    let active = true;

    loadUser()
      .then((result) => {
        if (active) {
          setUser(result);
        }
      })
      .catch(() => {
        if (active) {
          setError(true);
        }
      });

    return () => {
      active = false;
    };
  }, [loadUser]);

  if (error) {
    return <p>Unable to load user.</p>;
  }

  if (!user) {
    return <p>Loading user...</p>;
  }

  return <h2>{user.name}</h2>;
}
```

Tests:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it, vi } from "vitest";
import { UserProfile } from "./user-profile";

it("displays the loading state", () => {
  const loadUser = vi.fn(
    () => new Promise<never>(() => {}),
  );

  render(<UserProfile loadUser={loadUser} />);

  expect(
    screen.getByText("Loading user..."),
  ).toBeInTheDocument();
});

it("displays the loaded user", async () => {
  const loadUser = vi.fn().mockResolvedValue({
    id: 1,
    name: "Alice",
  });

  render(<UserProfile loadUser={loadUser} />);

  expect(
    await screen.findByRole("heading", {
      name: "Alice",
    }),
  ).toBeInTheDocument();
});

it("displays an error when loading fails", async () => {
  const loadUser = vi.fn().mockRejectedValue(
    new Error("Network failure"),
  );

  render(<UserProfile loadUser={loadUser} />);

  expect(
    await screen.findByText("Unable to load user."),
  ).toBeInTheDocument();
});
```

The component receives its loading dependency through props, making it straightforward to control different scenarios.

# 🗁 Testing Components with Context

Some components depend on React Context.

For example, a theme-aware component may consume a theme provider.

```tsx
import { createContext, useContext } from "react";

type Theme = "light" | "dark";

export const ThemeContext = createContext<Theme>("light");

export function ThemeLabel() {
  const theme = useContext(ThemeContext);

  return <p>Current theme: {theme}</p>;
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { ThemeContext, ThemeLabel } from "./theme-label";

it("renders the provided theme", () => {
  render(
    <ThemeContext.Provider value="dark">
      <ThemeLabel />
    </ThemeContext.Provider>,
  );

  expect(
    screen.getByText("Current theme: dark"),
  ).toBeInTheDocument();
});
```

When testing components that depend on providers, render them inside the appropriate provider.

# 🗁 Creating Custom Render Utilities

Applications frequently use several providers:

* Theme provider.
* Authentication provider.
* Router provider.
* Query client provider.
* Global state provider.

Repeatedly configuring these providers in every test creates unnecessary duplication.

A custom render utility can centralize the setup.

Example:

```tsx
// src/test/render.tsx

import type { ReactElement, ReactNode } from "react";
import { render } from "@testing-library/react";
import { ThemeContext } from "../context/theme-context";

interface WrapperProps {
  children: ReactNode;
}

function TestProviders({
  children,
}: WrapperProps) {
  return (
    <ThemeContext.Provider value="light">
      {children}
    </ThemeContext.Provider>
  );
}

export function renderWithProviders(
  ui: ReactElement,
) {
  return render(ui, {
    wrapper: TestProviders,
  });
}

export * from "@testing-library/react";
```

Use it in tests:

```tsx
import { renderWithProviders, screen } from "../../test/render";
import { expect, it } from "vitest";
import { ThemeLabel } from "./theme-label";

it("renders with the default test theme", () => {
  renderWithProviders(<ThemeLabel />);

  expect(
    screen.getByText("Current theme: light"),
  ).toBeInTheDocument();
});
```

For complex providers, allow the custom render utility to accept configuration options.

For example, tests may need different authenticated users or query-client instances.

Create fresh provider instances when isolation is required.

# 🗁 Testing Components with Routing

Some components depend on routing functionality.

Examples include:

* Navigation links.
* Protected routes.
* Active navigation items.
* Route parameters.
* Redirect behavior.

A component using React Router can be tested with `MemoryRouter`.

```tsx
import { Link } from "react-router";

export function Navigation() {
  return (
    <nav>
      <Link to="/dashboard">
        Dashboard
      </Link>

      <Link to="/settings">
        Settings
      </Link>
    </nav>
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import { MemoryRouter } from "react-router";
import { expect, it } from "vitest";
import { Navigation } from "./navigation";

it("renders navigation links", () => {
  render(
    <MemoryRouter>
      <Navigation />
    </MemoryRouter>,
  );

  expect(
    screen.getByRole("link", {
      name: "Dashboard",
    }),
  ).toHaveAttribute("href", "/dashboard");

  expect(
    screen.getByRole("link", {
      name: "Settings",
    }),
  ).toHaveAttribute("href", "/settings");
});
```

The exact router import depends on the installed React Router version and project configuration.

# 🗁 Testing Components with API Requests

Components that communicate with APIs should be tested for successful responses and failure conditions.

A common approach is to use Mock Service Worker.

MSW intercepts network requests and provides controlled responses without requiring the production backend.

Example handler:

```ts
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/products", () => {
    return HttpResponse.json([
      {
        id: 1,
        name: "Keyboard",
        price: 79,
      },
    ]);
  }),
];
```

Test scenarios should include:

* Successful response.
* Empty response.
* Server error.
* Network failure.
* Invalid response data.
* Loading state.

Prefer mocking at the network boundary when the goal is to verify how the component interacts with an API.

This preserves more of the actual application behavior than mocking every internal function.

# 🗁 Testing Lists and Collections

Lists should be tested for correct rendering and behavior.

Example:

```tsx
interface Task {
  id: number;
  title: string;
}

interface TaskListProps {
  tasks: Task[];
}

export function TaskList({
  tasks,
}: TaskListProps) {
  if (tasks.length === 0) {
    return <p>No tasks available.</p>;
  }

  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>
          {task.title}
        </li>
      ))}
    </ul>
  );
}
```

Tests:

```tsx
import { render, screen, within } from "@testing-library/react";
import { expect, it } from "vitest";
import { TaskList } from "./task-list";

it("renders all tasks", () => {
  render(
    <TaskList
      tasks={[
        { id: 1, title: "Learn React" },
        { id: 2, title: "Write tests" },
      ]}
    />,
  );

  const list = screen.getByRole("list");

  expect(
    within(list).getByText("Learn React"),
  ).toBeInTheDocument();

  expect(
    within(list).getByText("Write tests"),
  ).toBeInTheDocument();
});

it("renders an empty state", () => {
  render(<TaskList tasks={[]} />);

  expect(
    screen.getByText("No tasks available."),
  ).toBeInTheDocument();
});
```

Test empty states because they are important parts of real application behavior.

# 🗁 Testing Accessibility

Component tests should verify important accessibility characteristics.

Useful assertions include:

* Accessible names.
* Semantic roles.
* Labels.
* Disabled states.
* Required attributes.
* Error messages.
* Keyboard interactions.

Example:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";

it("renders an accessible search input", () => {
  render(
    <label htmlFor="search">
      Search products
    </label>,
    <input
      id="search"
      type="search"
    />,
  );

  expect(
    screen.getByRole("searchbox", {
      name: "Search products",
    }),
  ).toBeInTheDocument();
});
```

Automated accessibility checks can also be integrated using `jest-axe` or `axe-core`.

Install `jest-axe`:

```bash
npm install -D jest-axe
```

Example:

```tsx
import { render } from "@testing-library/react";
import { axe, toHaveNoViolations } from "jest-axe";
import { expect, it } from "vitest";
import { Button } from "./button";

expect.extend(toHaveNoViolations);

it("has no detectable accessibility violations", async () => {
  const { container } = render(
    <Button>Save</Button>,
  );

  const results = await axe(container);

  expect(results).toHaveNoViolations();
});
```

Automated checks detect common issues but do not replace manual accessibility evaluation.

# 🗁 Testing Keyboard Interaction

Users should be able to operate interactive components with a keyboard.

For a native button, keyboard activation is already provided by the browser.

Example:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { Button } from "./button";

it("supports keyboard activation", async () => {
  const user = userEvent.setup();
  const onClick = vi.fn();

  render(
    <Button onClick={onClick}>
      Submit
    </Button>,
  );

  await user.tab();

  expect(
    screen.getByRole("button", {
      name: "Submit",
    }),
  ).toHaveFocus();

  await user.keyboard("{Enter}");

  expect(onClick).toHaveBeenCalledOnce();
});
```

Test the keyboard behavior required by the component's interaction pattern.

For custom widgets, this may include arrow keys, Escape, Space, and focus management.

# 🗁 Testing Component State Updates

Components frequently update their UI in response to user interactions.

A useful test should verify the visible state transition.

Example:

```tsx
import { useState } from "react";

export function Toggle() {
  const [enabled, setEnabled] = useState(false);

  return (
    <button
      type="button"
      aria-pressed={enabled}
      onClick={() => setEnabled((value) => !value)}
    >
      Notifications
    </button>
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";
import { Toggle } from "./toggle";

it("toggles its pressed state", async () => {
  const user = userEvent.setup();

  render(<Toggle />);

  const button = screen.getByRole("button", {
    name: "Notifications",
  });

  expect(button).toHaveAttribute("aria-pressed", "false");

  await user.click(button);

  expect(button).toHaveAttribute("aria-pressed", "true");

  await user.click(button);

  expect(button).toHaveAttribute("aria-pressed", "false");
});
```

The test verifies the public state exposed through the component's accessible interface.

# 🗁 Testing Rerendering with Different Props

The `rerender()` utility allows a test to render the same component with different props.

Example:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";

function Greeting({
  name,
}: {
  name: string;
}) {
  return <h1>Hello, {name}</h1>;
}

it("updates when props change", () => {
  const { rerender } = render(
    <Greeting name="Alice" />,
  );

  expect(
    screen.getByRole("heading", {
      name: "Hello, Alice",
    }),
  ).toBeInTheDocument();

  rerender(
    <Greeting name="Bob" />,
  );

  expect(
    screen.getByRole("heading", {
      name: "Hello, Bob",
    }),
  ).toBeInTheDocument();
});
```

Use `rerender()` when testing how a component responds to updated props.

Do not use it as a substitute for testing normal user interactions.

# 🗁 Testing Portals and Dialogs

Some components render content outside their normal DOM hierarchy using React portals.

Examples include:

* Modals.
* Tooltips.
* Notifications.
* Dropdown overlays.

React Testing Library's default `screen` queries search the document body, making them suitable for many portal-based components.

Example:

```tsx
import { createPortal } from "react-dom";

export function Dialog() {
  return createPortal(
    <div
      role="dialog"
      aria-label="Confirmation"
    >
      Are you sure?
    </div>,
    document.body,
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { Dialog } from "./dialog";

it("renders the dialog through a portal", () => {
  render(<Dialog />);

  expect(
    screen.getByRole("dialog", {
      name: "Confirmation",
    }),
  ).toBeInTheDocument();
});
```

For dialogs, also test:

* Opening and closing behavior.
* Focus placement.
* Focus restoration.
* Escape handling.
* Accessible naming.
* Background interaction restrictions.

# 🗁 Testing Components with Timers

Some components depend on timers.

Examples include:

* Debounced search inputs.
* Toast notifications.
* Auto-dismiss alerts.
* Delayed tooltips.
* Countdown displays.

Vitest provides fake timers.

Example component:

```tsx
import { useEffect, useState } from "react";

export function Toast() {
  const [visible, setVisible] = useState(true);

  useEffect(() => {
    const timer = setTimeout(() => {
      setVisible(false);
    }, 3000);

    return () => clearTimeout(timer);
  }, []);

  if (!visible) {
    return null;
  }

  return <p role="status">Saved successfully.</p>;
}
```

Test:

```tsx
import { act, render, screen } from "@testing-library/react";
import { afterEach, expect, it, vi } from "vitest";
import { Toast } from "./toast";

afterEach(() => {
  vi.useRealTimers();
});

it("disappears after three seconds", () => {
  vi.useFakeTimers();

  render(<Toast />);

  expect(
    screen.getByRole("status"),
  ).toBeInTheDocument();

  act(() => {
    vi.advanceTimersByTime(3000);
  });

  expect(
    screen.queryByRole("status"),
  ).not.toBeInTheDocument();
});
```

When combining fake timers with `user-event`, configure the library's `advanceTimers` option so that its internal delays can progress.

# 🗁 Component Testing with Storybook

Storybook is a development environment for building and documenting UI components independently from the main application.

It allows developers to define component states through stories.

For example:

```tsx
import type { Meta, StoryObj } from "@storybook/react";
import { Button } from "./button";

const meta = {
  component: Button,
  title: "Components/Button",
} satisfies Meta<typeof Button>;

export default meta;

type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: {
    children: "Save",
  },
};

export const Disabled: Story = {
  args: {
    children: "Save",
    disabled: true,
  },
};
```

Storybook supports workflows such as:

* Visual inspection.
* Interaction testing.
* Accessibility testing.
* Visual regression testing.
* Component documentation.

Storybook stories complement automated component tests. A story is not automatically proof that the component behaves correctly.

# 🗁 Avoiding Implementation Detail Testing

A component test should focus on behavior that matters to users.

Consider a component that uses internal state:

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button
      onClick={() => setCount(count + 1)}
    >
      Count: {count}
    </button>
  );
}
```

A poor testing approach would attempt to inspect the internal `count` variable directly.

A better test verifies the rendered result:

```tsx
await user.click(
  screen.getByRole("button"),
);

expect(
  screen.getByRole("button"),
).toHaveTextContent("Count: 1");
```

This approach allows the implementation to change while preserving the test as long as the user-visible behavior remains correct.

# 🗁 Snapshot Testing

Snapshot testing captures a serialized representation of rendered output and compares future executions against the saved snapshot.

Example:

```tsx
import { render } from "@testing-library/react";
import { expect, it } from "vitest";
import { Greeting } from "./greeting";

it("matches the snapshot", () => {
  const { container } = render(<Greeting />);

  expect(container.firstChild).toMatchSnapshot();
});
```

Snapshots can help detect unexpected structural changes.

However, large snapshots can become difficult to review and maintain.

Common problems include:

* Updating snapshots without reviewing changes.
* Testing large amounts of irrelevant markup.
* Producing unclear failure reports.
* Creating tests that are tightly coupled to rendered structure.

Prefer focused behavioral assertions for most component tests.

Use snapshots selectively when the serialized output itself provides meaningful value.

# 🗁 Common Component Testing Mistakes

**Testing internal state directly**

Prefer asserting visible behavior and accessible properties.

**Using CSS selectors unnecessarily**

Prefer semantic queries such as `getByRole()` and `getByLabelText()`.

**Using `fireEvent` for every interaction**

Prefer `user-event` for realistic user interactions. `fireEvent` remains useful for specific low-level event scenarios.

**Ignoring asynchronous behavior**

Use `findBy` and appropriate waiting utilities when UI changes asynchronously.

**Rendering components without required providers**

Use reusable test wrappers for context, routing, and application dependencies.

**Mocking too much**

Excessive mocking can hide integration defects.

**Writing oversized tests**

Keep test cases focused on meaningful behaviors.

**Ignoring accessibility**

Use semantic elements, accessible queries, and accessibility checks.

**Depending on snapshots alone**

Snapshots cannot replace behavior-focused assertions.

**Sharing test state**

Create independent component instances and clean up external resources.

# 🗁 Best Practices

* Test components from the user's perspective.
* Prefer React Testing Library for React component behavior.
* Use semantic queries and accessible roles.
* Use `user-event` for realistic interactions.
* Test important prop variations.
* Verify loading, success, empty, and error states.
* Test keyboard interactions and accessibility.
* Use `findBy` for asynchronous UI changes.
* Use reusable render utilities for common providers.
* Mock external dependencies at appropriate boundaries.
* Avoid testing private implementation details.
* Keep test cases focused and deterministic.
* Use snapshots selectively.
* Include meaningful tests for reusable components.
* Run component tests as part of CI.

# 🗁 Practical Exercises

**Exercise: Test a reusable button**

Create a button component supporting:

* Primary and secondary variants.
* Disabled state.
* Loading state.
* Click callbacks.

Write tests for every behavior.

**Exercise: Test a form component**

Build a registration form with:

* Name.
* Email.
* Password.
* Validation messages.
* Submit callback.

Test valid and invalid submissions.

**Exercise: Test a dropdown**

Create a dropdown component and verify:

* Opening and closing.
* Selecting an option.
* Keyboard navigation.
* Accessible naming.
* Outside-click behavior.

**Exercise: Test a modal**

Implement a dialog with open and close behavior.

Test focus management, Escape handling, and accessible dialog semantics.

**Exercise: Test API-driven components**

Create a product list component.

Use MSW to test loading, successful responses, empty results, and server errors.

**Exercise: Create a reusable render utility**

Build a custom test renderer that provides authentication, theme, and routing contexts.

**Exercise: Integrate accessibility checks**

Add automated accessibility assertions to reusable components and fix detected violations.

**Exercise: Build a component test suite**

Choose a feature from an existing React application and create focused component tests for its primary interactions.

# 🗁 Key Takeaways

* Component testing verifies the behavior of individual UI components.
* React Testing Library encourages testing components from the user's perspective.
* Vitest provides test execution, assertions, and mocking.
* `render()` mounts components into a DOM environment.
* `screen` provides accessible queries for rendered elements.
* `getBy`, `queryBy`, and `findBy` serve different query scenarios.
* `user-event` simulates realistic user interactions.
* Components should be tested with different props, states, and interaction scenarios.
* Context, routing, and API dependencies can be provided through test wrappers and controlled mocks.
* Accessibility, keyboard behavior, and asynchronous states are important testing concerns.
* Avoid implementation-detail testing and excessive snapshots.
* Good component tests verify observable behavior while remaining independent of internal implementation.
