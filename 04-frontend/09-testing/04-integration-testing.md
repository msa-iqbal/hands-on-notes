# Integration Testing

Integration testing is a software testing technique that verifies whether multiple software components, modules, or services work correctly when connected.

While unit testing focuses on isolated functionality, integration testing focuses on interactions and data flow between connected parts of an application.

In frontend development, integration testing is especially important because individual components may work correctly in isolation but fail when combined.

For example, a login form may render correctly, its validation function may work, and its API service may successfully process requests. However, the complete login workflow could still fail because the form does not correctly communicate with the API service or update authentication state.

Integration testing helps identify these problems.

# 🗁 Understanding Integration Testing

Consider a user registration feature.

It contains several connected parts:

* Registration form.
* Input validation.
* Form state management.
* Authentication service.
* API client.
* Notification system.
* Navigation logic.

Each part can be tested independently, but integration testing verifies that they work together.

```text
User Interaction
       |
       v
Registration Form
       |
       v
Input Validation
       |
       v
Registration Service
       |
       v
API Client
       |
       v
Backend API
       |
       v
Response Processing
       |
       v
Application State
       |
       v
Success Notification
```

An integration test can verify the entire interaction across these modules without necessarily requiring a real production backend.

# 🗁 Integration Testing vs Unit Testing

| Aspect | Unit Testing | Integration Testing |
| --- | --- | --- |
| Primary focus | Isolated functionality | Connected functionality |
| Scope | Small | Multiple modules |
| Dependencies | Usually isolated | Some real dependencies |
| Mocking | Common | Limited and boundary-focused |
| Execution speed | Generally faster | Generally slower |
| Example | Test email validation | Test registration submission |
| Main objective | Verify individual logic | Verify interactions |

Unit tests help determine whether individual parts work correctly.

Integration tests help determine whether those parts work correctly together.

Both are necessary for a reliable frontend testing strategy.

# 🗁 Integration Testing vs Component Testing

Component testing verifies an individual UI component's behavior.

Integration testing verifies interactions across multiple connected parts.

For example:

**Component testing**

Verify that a search input accepts text and displays its value.

**Integration testing**

Verify that entering a search query triggers the search workflow, retrieves matching products, updates the application state, and renders the results.

The distinction is primarily about the scope of behavior being verified.

A component test can also be an integration test when it intentionally verifies several connected parts together.

# 🗁 What Should Be Integration Tested?

Frontend applications contain many integration boundaries.

Important testing targets include:

**Component integration**

* Parent and child components.
* Form fields and validation.
* Dialogs and their triggering components.
* Reusable components and their consumers.

**State integration**

* Components connected to Context.
* Components connected to Redux or Zustand.
* Reducers and dispatched actions.
* Query cache and mutation updates.

**API integration**

* API clients and services.
* Services and application state.
* Loading and error handling.
* Authentication headers and requests.

**Routing integration**

* Navigation links and routes.
* Route parameters and page components.
* Protected routes and authentication state.

**Feature integration**

* Search and filtering.
* Shopping cart and product catalog.
* Registration and authentication.
* Checkout and order creation.

# 🗁 Choosing the Right Testing Boundaries

An integration test should cover meaningful boundaries without unnecessarily involving the entire application.

Consider a product search feature.

```text
Search Input
     |
     v
Search Handler
     |
     v
Product Service
     |
     v
API Request
     |
     v
Search Results
     |
     v
Product List
```

Possible testing boundaries:

* Search input to search handler.
* Search handler to product service.
* Product service to API response.
* API response to product list.

A test may verify the complete feature interaction while mocking the external network boundary.

This provides confidence in the application's internal integration without depending on a live backend.

# 🗁 Integration Testing Tools

Common tools include:

| Tool | Purpose |
| --- | --- |
| Vitest | Test execution and assertions |
| Jest | Test execution and assertions |
| React Testing Library | React component integration |
| user-event | User interaction simulation |
| MSW | API request interception |
| jsdom | Browser-like DOM environment |
| happy-dom | Lightweight DOM environment |
| Playwright | Real-browser integration and E2E testing |
| Cypress | Browser-based application testing |

A common React integration testing setup uses:

* Vitest for test execution.
* React Testing Library for rendering.
* user-event for interactions.
* MSW for API mocking.
* jsdom for DOM functionality.

# 🗁 Integration Testing Setup

For a Vite-based React project:

```bash
npm install -D \
  vitest \
  jsdom \
  @testing-library/react \
  @testing-library/dom \
  @testing-library/user-event \
  @testing-library/jest-dom \
  msw
```

Configure Vitest:

```ts
// vite.config.ts

import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],

  test: {
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    globals: false,
  },
});
```

Create a setup file:

```ts
// src/test/setup.ts

import "@testing-library/jest-dom/vitest";

import { afterAll, afterEach, beforeAll } from "vitest";

import { cleanup } from "@testing-library/react";

import { server } from "./server";

beforeAll(() => {
  server.listen({
    onUnhandledRequest: "error",
  });
});

afterEach(() => {
  server.resetHandlers();
  cleanup();
});

afterAll(() => {
  server.close();
});
```

This configuration starts the mock API server before tests, resets request handlers after each test, and closes the server when testing finishes.

# 🗁 Understanding Mock Service Worker

Mock Service Worker (MSW) intercepts network requests and provides controlled responses.

Unlike directly mocking an API service function, MSW operates at the network boundary.

This allows the actual frontend API client and service logic to execute.

For example, suppose an application requests:

```http
GET /api/products
```

MSW intercepts the request and returns a controlled response.

```text
Frontend Application
        |
        v
API Client
        |
        v
HTTP Request
        |
        v
MSW Interceptor
        |
        v
Mock Response
        |
        v
Frontend Application
```

The application does not need to know whether the response came from a real backend or a mock server.

This makes MSW especially useful for integration testing.

# 🗁 Configuring MSW Handlers

Create a handlers file:

```ts
// src/test/handlers.ts

import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/products", () => {
    return HttpResponse.json([
      {
        id: 1,
        name: "Mechanical Keyboard",
        price: 79.99,
      },
      {
        id: 2,
        name: "Wireless Mouse",
        price: 29.99,
      },
    ]);
  }),
];
```

Create the server:

```ts
// src/test/server.ts

import { setupServer } from "msw/node";

import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

The server is imported by the Vitest setup file.

For browser-based development, MSW also provides `setupWorker()`.

# 🗁 Testing API Service Integration

Consider a product service.

```ts
// src/services/product-service.ts

export interface Product {
  id: number;
  name: string;
  price: number;
}

export async function getProducts(): Promise<Product[]> {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
}
```

An integration test can verify the actual HTTP interaction using MSW.

```ts
// src/services/product-service.test.ts

import { describe, expect, it } from "vitest";

import { getProducts } from "./product-service";

describe("getProducts integration", () => {
  it("retrieves products from the API", async () => {
    const products = await getProducts();

    expect(products).toEqual([
      {
        id: 1,
        name: "Mechanical Keyboard",
        price: 79.99,
      },
      {
        id: 2,
        name: "Wireless Mouse",
        price: 29.99,
      },
    ]);
  });
});
```

The test exercises the service and its HTTP interaction rather than replacing the service itself with a mock.

# 🗁 Testing API Error Responses

Applications must handle unsuccessful HTTP responses correctly.

MSW allows individual tests to override the default handler.

```ts
import { http, HttpResponse } from "msw";

import { expect, it } from "vitest";

import { server } from "../test/server";

import { getProducts } from "./product-service";

it("throws an error when the API returns a server error", async () => {
  server.use(
    http.get("/api/products", () => {
      return HttpResponse.json(
        {
          message: "Internal server error",
        },
        {
          status: 500,
        },
      );
    }),
  );

  await expect(getProducts()).rejects.toThrow(
    "Unable to fetch products",
  );
});
```

Important API scenarios include:

* Successful response.
* Empty response.
* Unauthorized response.
* Forbidden response.
* Not-found response.
* Server error.
* Network failure.
* Invalid response structure.

# 🗁 Testing a Complete Feature Integration

Consider a product list feature.

It includes:

* Product API service.
* React component.
* Loading state.
* Error state.
* Product rendering.

Create the component:

```tsx
// src/features/products/product-list.tsx

import { useEffect, useState } from "react";

import {
  getProducts,
  type Product,
} from "../../services/product-service";

export function ProductList() {
  const [products, setProducts] = useState<Product[]>([]);

  const [loading, setLoading] = useState(true);

  const [error, setError] = useState(false);

  useEffect(() => {
    let active = true;

    getProducts()
      .then((result) => {
        if (active) {
          setProducts(result);
        }
      })
      .catch(() => {
        if (active) {
          setError(true);
        }
      })
      .finally(() => {
        if (active) {
          setLoading(false);
        }
      });

    return () => {
      active = false;
    };
  }, []);

  if (loading) {
    return <p role="status">Loading products...</p>;
  }

  if (error) {
    return <p role="alert">Unable to load products.</p>;
  }

  if (products.length === 0) {
    return <p>No products available.</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name} - ${product.price.toFixed(2)}
        </li>
      ))}
    </ul>
  );
}
```

The integration test:

```tsx
// src/features/products/product-list.test.tsx

import { render, screen } from "@testing-library/react";

import { expect, it } from "vitest";

import { ProductList } from "./product-list";

it("loads and displays products", async () => {
  render(<ProductList />);

  expect(
    screen.getByRole("status"),
  ).toHaveTextContent("Loading products...");

  expect(
    await screen.findByText(
      "Mechanical Keyboard - $79.99",
    ),
  ).toBeInTheDocument();

  expect(
    screen.getByText("Wireless Mouse - $29.99"),
  ).toBeInTheDocument();
});
```

This test verifies the interaction between the component, service, and API boundary.

# 🗁 Testing Loading, Success, Empty, and Error States

A feature should be tested across its important application states.

| State | Expected Behavior |
| --- | --- |
| Loading | Loading indicator appears |
| Success | Data is displayed |
| Empty | Empty-state message appears |
| Error | Error message appears |

An empty-response test:

```tsx
import { http, HttpResponse } from "msw";

import { render, screen } from "@testing-library/react";

import { expect, it } from "vitest";

import { server } from "../../test/server";

import { ProductList } from "./product-list";

it("displays an empty state", async () => {
  server.use(
    http.get("/api/products", () => {
      return HttpResponse.json([]);
    }),
  );

  render(<ProductList />);

  expect(
    await screen.findByText("No products available."),
  ).toBeInTheDocument();
});
```

An error-state test:

```tsx
import { http, HttpResponse } from "msw";

import { render, screen } from "@testing-library/react";

import { expect, it } from "vitest";

import { server } from "../../test/server";

import { ProductList } from "./product-list";

it("displays an error when the API fails", async () => {
  server.use(
    http.get("/api/products", () => {
      return HttpResponse.json(
        {
          message: "Server error",
        },
        {
          status: 500,
        },
      );
    }),
  );

  render(<ProductList />);

  expect(
    await screen.findByRole("alert"),
  ).toHaveTextContent("Unable to load products.");
});
```

Testing different states helps ensure that the application behaves correctly under realistic conditions.

# 🗁 Testing Form and Validation Integration

A form often depends on several connected modules.

For example:

```text
Registration Form
       |
       v
Input Components
       |
       v
Validation Logic
       |
       v
Submission Handler
       |
       v
Registration Service
       |
       v
API Response
       |
       v
Success or Error UI
```

An integration test should verify the actual interaction between these parts.

Consider a registration form:

```tsx
// src/features/auth/register-form.tsx

import { useState } from "react";

interface RegisterFormProps {
  onRegister: (
    email: string,
  ) => Promise<void>;
}

export function RegisterForm({
  onRegister,
}: RegisterFormProps) {
  const [email, setEmail] = useState("");

  const [error, setError] = useState("");

  const [success, setSuccess] = useState(false);

  const [loading, setLoading] = useState(false);

  async function handleSubmit(
    event: React.FormEvent<HTMLFormElement>,
  ) {
    event.preventDefault();

    if (!email.includes("@")) {
      setError("Enter a valid email address");
      return;
    }

    setError("");
    setLoading(true);

    try {
      await onRegister(email);

      setSuccess(true);
    } catch {
      setError("Registration failed");
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="register-email">
        Email
      </label>

      <input
        id="register-email"
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
      />

      <button
        type="submit"
        disabled={loading}
      >
        {loading ? "Registering..." : "Register"}
      </button>

      {error && <p role="alert">{error}</p>}

      {success && (
        <p role="status">
          Registration successful
        </p>
      )}
    </form>
  );
}
```

Test successful registration:

```tsx
import { render, screen } from "@testing-library/react";

import userEvent from "@testing-library/user-event";

import { expect, it, vi } from "vitest";

import { RegisterForm } from "./register-form";

it("registers a user with a valid email", async () => {
  const user = userEvent.setup();

  const onRegister = vi.fn().mockResolvedValue(undefined);

  render(
    <RegisterForm onRegister={onRegister} />,
  );

  await user.type(
    screen.getByRole("textbox", {
      name: "Email",
    }),
    "user@example.com",
  );

  await user.click(
    screen.getByRole("button", {
      name: "Register",
    }),
  );

  expect(onRegister).toHaveBeenCalledWith(
    "user@example.com",
  );

  expect(
    await screen.findByRole("status"),
  ).toHaveTextContent("Registration successful");
});
```

This verifies the relationship between user input, validation, submission, and the resulting UI.

# 🗁 Testing State Management Integration

State-management libraries connect application state with UI components.

Integration tests should verify that components display the correct data and update the state through expected interactions.

For example, a shopping cart may contain:

* Product list.
* Cart provider.
* Add-to-cart action.
* Quantity controls.
* Cart total.

```text
Product Component
       |
       v
Add to Cart Action
       |
       v
Cart State
       |
       v
Cart Component
       |
       v
Updated Cart UI
```

A useful integration test should:

* Render components with the actual state provider.
* Perform an action through the UI.
* Verify that the provider updates.
* Verify that dependent components reflect the change.

For Redux, use a real store configured with the application's reducers rather than mocking `useSelector()` and `useDispatch()` for ordinary integration tests.

For Zustand, create an isolated store or reset its state between tests.

# 🗁 Testing Context Provider Integration

React Context allows components to share values without passing props through every level.

Consider a theme provider.

```tsx
// src/context/theme-context.tsx

import {
  createContext,
  useContext,
  useState,
} from "react";

import type { ReactNode } from "react";

type Theme = "light" | "dark";

interface ThemeContextValue {
  theme: Theme;
  toggleTheme: () => void;
}

const ThemeContext = createContext<
  ThemeContextValue | undefined
>(undefined);

export function ThemeProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [theme, setTheme] = useState<Theme>("light");

  function toggleTheme() {
    setTheme((current) =>
      current === "light" ? "dark" : "light",
    );
  }

  return (
    <ThemeContext.Provider
      value={{
        theme,
        toggleTheme,
      }}
    >
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error(
      "useTheme must be used inside ThemeProvider",
    );
  }

  return context;
}
```

A component consumes the context:

```tsx
// src/components/theme-toggle.tsx

import { useTheme } from "../context/theme-context";

export function ThemeToggle() {
  const { theme, toggleTheme } = useTheme();

  return (
    <button onClick={toggleTheme}>
      Current theme: {theme}
    </button>
  );
}
```

Integration test:

```tsx
import { render, screen } from "@testing-library/react";

import userEvent from "@testing-library/user-event";

import { expect, it } from "vitest";

import { ThemeProvider } from "../context/theme-context";

import { ThemeToggle } from "./theme-toggle";

it("updates the theme through the provider", async () => {
  const user = userEvent.setup();

  render(
    <ThemeProvider>
      <ThemeToggle />
    </ThemeProvider>,
  );

  const button = screen.getByRole("button", {
    name: "Current theme: light",
  });

  await user.click(button);

  expect(
    screen.getByRole("button", {
      name: "Current theme: dark",
    }),
  ).toBeInTheDocument();
});
```

This verifies that the provider, hook, and consuming component work together.

# 🗁 Testing Routing Integration

Routing integration tests verify that application navigation behaves correctly.

Important scenarios include:

* Navigating between pages.
* Dynamic route parameters.
* Nested routes.
* Protected routes.
* Redirects.
* Not-found pages.
* Query parameters.

React Router provides `MemoryRouter` and `createMemoryRouter` for testing without depending on browser URL navigation.

Example:

```tsx
import {
  Link,
  MemoryRouter,
  Route,
  Routes,
} from "react-router";

function Home() {
  return (
    <Link to="/dashboard">
      Open Dashboard
    </Link>
  );
}

function Dashboard() {
  return <h1>Dashboard</h1>;
}

export function App() {
  return (
    <MemoryRouter>
      <Routes>
        <Route path="/" element={<Home />} />

        <Route
          path="/dashboard"
          element={<Dashboard />}
        />
      </Routes>
    </MemoryRouter>
  );
}
```

Integration test:

```tsx
import { render, screen } from "@testing-library/react";

import userEvent from "@testing-library/user-event";

import { expect, it } from "vitest";

import { App } from "./app";

it("navigates to the dashboard", async () => {
  const user = userEvent.setup();

  render(<App />);

  await user.click(
    screen.getByRole("link", {
      name: "Open Dashboard",
    }),
  );

  expect(
    screen.getByRole("heading", {
      name: "Dashboard",
    }),
  ).toBeInTheDocument();
});
```

This verifies that the link, router, and destination component work together.

# 🗁 Testing Authentication Integration

Authentication affects multiple application layers.

A typical authentication workflow includes:

* Login form.
* Validation.
* Authentication API.
* Session or token handling.
* Authentication state.
* Protected routes.
* Logout.

An integration test should verify that successful authentication updates the application and enables the expected navigation.

Important scenarios include:

| Scenario | Expected Behavior |
| --- | --- |
| Valid credentials | User becomes authenticated |
| Invalid credentials | Error appears |
| Expired session | User is redirected or prompted to sign in |
| Unauthenticated access | Protected page is unavailable |
| Authorized access | Protected page is accessible |
| Logout | Authentication state is cleared |

For security-sensitive behavior, complement frontend tests with backend authorization tests. A hidden frontend route is not a security boundary.

# 🗁 Testing TanStack Query Integration

TanStack Query manages server state and connects API requests with React components.

An integration test can verify:

* Query execution.
* Loading state.
* Successful data rendering.
* Error handling.
* Cache updates.
* Mutation behavior.
* Query invalidation.

Create a reusable test provider:

```tsx
// src/test/query-wrapper.tsx

import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

import type { ReactNode } from "react";

export function createQueryWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,
        gcTime: Infinity,
      },
      mutations: {
        retry: false,
      },
    },
  });

  function Wrapper({
    children,
  }: {
    children: ReactNode;
  }) {
    return (
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    );
  }

  return {
    Wrapper,
    queryClient,
  };
}
```

A fresh query client should generally be created for each independent test.

Disabling retries makes expected error scenarios faster and more predictable.

When testing queries, use MSW to control API responses and verify the resulting component behavior.

# 🗁 Testing Error Boundaries

Error boundaries catch errors thrown during rendering and lifecycle processing in their descendant component trees.

An integration test can verify that an application displays fallback UI when a child component throws.

Example:

```tsx
import { Component } from "react";

import type {
  ErrorInfo,
  ReactNode,
} from "react";

interface Props {
  children: ReactNode;
}

interface State {
  hasError: boolean;
}

export class ErrorBoundary extends Component<
  Props,
  State
> {
  state: State = {
    hasError: false,
  };

  static getDerivedStateFromError(): State {
    return {
      hasError: true,
    };
  }

  componentDidCatch(
    error: Error,
    info: ErrorInfo,
  ) {
    console.error(error, info);
  }

  render() {
    if (this.state.hasError) {
      return <p role="alert">Something went wrong.</p>;
    }

    return this.props.children;
  }
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";

import { expect, it, vi } from "vitest";

import { ErrorBoundary } from "./error-boundary";

function BrokenComponent(): never {
  throw new Error("Rendering failed");
}

it("renders fallback UI when a child throws", () => {
  vi.spyOn(console, "error").mockImplementation(() => {});

  render(
    <ErrorBoundary>
      <BrokenComponent />
    </ErrorBoundary>,
  );

  expect(
    screen.getByRole("alert"),
  ).toHaveTextContent("Something went wrong.");
});
```

The example suppresses expected error logging during the test. Restore the spy after the test or use a consistent mock-cleanup configuration.

Error boundaries do not automatically catch errors from event handlers or arbitrary asynchronous callbacks.

# 🗁 Testing Optimistic Updates

Optimistic updates modify the UI before the server confirms that a mutation has succeeded.

Integration tests should verify both successful updates and rollback behavior.

Example workflow:

```text
User Clicks Like
       |
       v
UI Immediately Shows Liked
       |
       v
API Request Executes
       |
       +-------------------+
       |                   |
       v                   v
Success                 Failure
       |                   |
       v                   v
Keep Updated UI       Restore Previous UI
```

Important scenarios include:

* Immediate UI update.
* Successful mutation.
* Failed mutation.
* Rollback after failure.
* Correct cache invalidation.
* Prevention of duplicate actions.

MSW can delay or reject requests to make these behaviors testable.

Use controlled responses instead of relying on actual network timing.

# 🗁 Testing with Real Dependencies vs Mocked Dependencies

Integration testing requires careful decisions about which dependencies should remain real.

Consider an application feature:

```text
React Component
      |
      v
Business Logic
      |
      v
API Service
      |
      v
HTTP Request
      |
      v
Backend
```

A practical strategy might be:

| Dependency | Recommended Approach |
| --- | --- |
| React component | Real |
| Business logic | Real |
| API service | Real |
| HTTP request | Intercepted |
| Production backend | Mocked |
| Authentication provider | Real test implementation |
| External payment gateway | Mocked or sandbox integration |

The objective is to test meaningful application integration while isolating systems that are outside the test's responsibility.

Avoid mocking every internal dependency because doing so can turn an integration test into a collection of isolated unit tests.

# 🗁 Test Isolation and Shared State

Integration tests often involve providers, caches, stores, and network handlers.

These resources can introduce state leakage between tests.

Common problems include:

* Shared query caches.
* Persistent authentication state.
* Unreset global stores.
* Unrestored mocks.
* Modified network handlers.
* Uncleaned timers.
* Shared mutable fixtures.

A reliable test environment should:

* Create fresh application state when appropriate.
* Reset network handlers after each test.
* Clean up rendered components.
* Restore mocks and spies.
* Clear browser storage when used.
* Avoid test-order dependencies.

Each test should be able to run independently.

# 🗁 Testing Integration Failure Scenarios

Successful integration is only one part of application reliability.

A robust test suite should also cover failures between connected modules.

Examples include:

**API failure**

The service returns an unsuccessful HTTP response.

**Network failure**

The request cannot reach the server.

**Invalid data**

The backend returns data that does not satisfy the expected contract.

**Authentication failure**

The API returns an unauthorized response.

**State synchronization failure**

A component displays stale or inconsistent data.

**Navigation failure**

A successful operation does not navigate to the expected destination.

**Mutation failure**

An optimistic update is not correctly rolled back.

Failure-oriented integration tests reveal defects that ordinary happy-path tests may miss.

# 🗁 Integration Testing vs Contract Testing

Integration testing verifies that connected application parts work together.

Contract testing verifies that independently developed systems agree on their communication contract.

For example, a frontend expects a product API to return:

```json
{
  "id": 1,
  "name": "Keyboard",
  "price": 79.99
}
```

A backend change might rename `price` to `unitPrice`.

The API may still return a successful HTTP response, but the frontend could break because the expected contract changed.

Contract testing helps detect these compatibility problems.

Important contract details include:

* Endpoint paths.
* HTTP methods.
* Request parameters.
* Request body structure.
* Response structure.
* Data types.
* Error formats.
* Authentication requirements.

Integration and contract testing complement one another.

# 🗁 Integration Testing in CI

Integration tests should run automatically as part of the development workflow.

A typical CI pipeline includes:

```text
Pull Request
     |
     v
Install Dependencies
     |
     v
Static Analysis
     |
     v
Unit Tests
     |
     v
Integration Tests
     |
     v
Production Build
     |
     v
End-to-End Tests
     |
     v
Merge Approval
```

For larger applications, integration tests may be divided into smaller suites.

For example:

* API integration.
* Authentication integration.
* State-management integration.
* Feature integration.

This makes failures easier to identify and can improve pipeline execution time.

# 🗁 Common Integration Testing Mistakes

**Testing too many unrelated features in one test**

Large tests become difficult to diagnose.

**Mocking every dependency**

Excessive mocking prevents meaningful integration from being verified.

**Depending on a live production API**

External service instability can make tests unreliable.

**Ignoring failure scenarios**

Testing only successful interactions leaves important behavior unverified.

**Sharing state between tests**

Shared caches and providers can create order-dependent failures.

**Testing implementation details**

Focus on observable behavior across connected modules.

**Using E2E tests for every integration scenario**

Many integration boundaries can be verified more quickly in a controlled test environment.

**Ignoring API contracts**

Frontend and backend assumptions can become inconsistent.

**Failing to reset MSW handlers**

One test's custom response may accidentally affect another test.

**Ignoring asynchronous updates**

Assertions must wait for expected asynchronous behavior.

# 🗁 Best Practices

* Identify important integration boundaries.
* Test connected components and services together.
* Keep internal application logic real whenever practical.
* Mock external systems at clear boundaries.
* Use MSW for realistic API request handling.
* Test success, loading, empty, and error states.
* Verify state updates and navigation behavior.
* Use real application providers where appropriate.
* Create isolated test stores and query clients.
* Reset mocks, handlers, and shared state.
* Verify important authentication and authorization workflows.
* Include integration tests in CI.
* Keep tests focused on meaningful application behavior.
* Add regression tests for previously discovered integration defects.

# 🗁 Practical Exercises

**Exercise: Product list integration**

Build a product list connected to an API service.

Test:

* Successful product retrieval.
* Loading indicator.
* Empty results.
* Server errors.
* Network failures.

**Exercise: Registration workflow**

Create a registration form connected to a registration service.

Test:

* Input validation.
* Successful registration.
* Duplicate email errors.
* Server errors.
* Success notifications.

**Exercise: Shopping cart integration**

Connect product cards, cart state, and cart summary components.

Test:

* Adding products.
* Removing products.
* Updating quantities.
* Calculating totals.
* Synchronizing cart information.

**Exercise: Authentication integration**

Connect a login form, authentication service, provider, and protected route.

Test successful login, invalid credentials, protected navigation, and logout.

**Exercise: TanStack Query integration**

Build a data-fetching component using `useQuery()`.

Use MSW to test loading, success, error, and cache behavior.

**Exercise: Optimistic update integration**

Build a like button using a mutation.

Test immediate updates, successful responses, and rollback after failures.

**Exercise: Build an integration testing environment**

Configure Vitest, React Testing Library, MSW, and reusable provider wrappers.

Run the complete suite locally and through CI.

# 🗁 Key Takeaways

* Integration testing verifies interactions between connected application parts.
* It complements unit and component testing.
* Frontend integration tests commonly cover components, services, APIs, state, and routing.
* MSW provides realistic API request interception.
* Integration tests should keep meaningful internal application behavior real.
* External dependencies should be mocked at appropriate boundaries.
* Loading, success, empty, and error states all deserve testing.
* Authentication, state management, and navigation are important integration targets.
* Test isolation prevents shared state from producing unreliable results.
* Contract testing helps maintain compatibility between frontend and backend systems.
* Integration tests should be included in CI to catch defects before deployment.
