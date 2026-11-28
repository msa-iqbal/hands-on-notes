# Testing Patterns

Testing patterns are reusable approaches for structuring, organizing, and maintaining tests. They help developers write tests that are readable, predictable, independent, and easy to debug.

A good testing pattern makes the purpose of a test obvious:

* What situation is being tested?
* What action is being performed?
* What outcome is expected?
* What behavior should remain unchanged?

Testing patterns are not rigid rules. They are practical conventions that improve consistency across a codebase.

# 🗁 Why Testing Patterns Matter

Without consistent testing patterns, test suites can become difficult to understand and maintain.

Common problems include:

* Tests that combine too many unrelated assertions.
* Tests that depend on execution order.
* Repeated setup logic.
* Unclear test names.
* Excessive mocking.
* Brittle tests that break after harmless implementation changes.
* Tests that pass individually but fail when executed together.

Applying appropriate patterns helps create a reliable test suite that supports continuous development.

# 🗁 Arrange-Act-Assert Pattern

Arrange-Act-Assert (AAA) is one of the most widely used testing patterns.

It divides a test into three logical sections.

* **Arrange:** Prepare the test data, dependencies, and initial conditions.
* **Act:** Execute the behavior being tested.
* **Assert:** Verify the expected result.

Example:

```typescript
import { describe, expect, it } from "vitest";

function calculateTotal(price: number, quantity: number) {
  return price * quantity;
}

describe("calculateTotal", () => {
  it("calculates the total price", () => {
    // Arrange
    const price = 25;
    const quantity = 3;

    // Act
    const result = calculateTotal(price, quantity);

    // Assert
    expect(result).toBe(75);
  });
});
```

AAA makes the test's intent easy to understand.

For more complex tests, separate sections with blank lines or comments.

Avoid putting unrelated operations into a single test simply to follow the pattern.

# 🗁 Given-When-Then Pattern

Given-When-Then is a behavior-driven testing pattern.

It describes a scenario using three parts:

* **Given:** Establish the initial context.
* **When:** Describe the action.
* **Then:** Describe the expected outcome.

Example:

```typescript
import { describe, expect, it } from "vitest";

function applyDiscount(price: number, discount: number) {
  return price - price * discount;
}

describe("discount calculation", () => {
  it("applies a 20% discount to the original price", () => {
    // Given
    const originalPrice = 100;
    const discount = 0.2;

    // When
    const finalPrice = applyDiscount(originalPrice, discount);

    // Then
    expect(finalPrice).toBe(80);
  });
});
```

AAA and Given-When-Then are closely related.

| AAA | Given-When-Then |
| --- | --- |
| Arrange | Given |
| Act | When |
| Assert | Then |
| Common in unit tests | Common in behavior-oriented tests |

Use whichever terminology makes the test clearer to your team.

# 🗁 Test Naming Conventions

A test name should communicate the behavior being verified.

Avoid vague names:

```typescript
it("works", () => {
  // Test implementation
});

it("test user", () => {
  // Test implementation
});

it("should be correct", () => {
  // Test implementation
});
```

Prefer descriptive names:

```typescript
it("returns the user when the ID exists", () => {
  // Test implementation
});

it("throws an error when the email is invalid", () => {
  // Test implementation
});

it("disables the submit button while the form is submitting", () => {
  // Test implementation
});
```

Useful naming structures include:

```text
should <expected behavior> when <condition>
returns <expected result> for <input condition>
does not <behavior> when <condition>
```

Examples:

```typescript
describe("validateEmail", () => {
  it("returns true for a valid email address", () => {});
  it("returns false for an invalid email address", () => {});
  it("returns false when the email is empty", () => {});
});
```

A test name should describe observable behavior rather than internal implementation details.

# 🗁 Test Isolation and Independence

Every test should execute independently of other tests.

A test should not depend on:

* Another test running first.
* Data created by another test.
* A previous test's modified state.
* A specific execution order.
* Shared mutable objects that are modified between tests.

Consider this problematic example:

```typescript
let balance = 100;

it("deposits money", () => {
  balance += 50;

  expect(balance).toBe(150);
});

it("withdraws money", () => {
  balance -= 30;

  expect(balance).toBe(120);
});
```

The second test depends on the first test having executed.

A better approach initializes independent state for each test:

```typescript
describe("account balance", () => {
  let balance: number;

  beforeEach(() => {
    balance = 100;
  });

  it("deposits money", () => {
    balance += 50;

    expect(balance).toBe(150);
  });

  it("withdraws money", () => {
    balance -= 30;

    expect(balance).toBe(70);
  });
});
```

Each test now starts with the same predictable initial balance.

# 🗁 Setup and Teardown Hooks

Vitest provides lifecycle hooks for preparing and cleaning up test environments.

| Hook | Purpose |
| --- | --- |
| `beforeEach` | Runs before every test |
| `afterEach` | Runs after every test |
| `beforeAll` | Runs once before tests in the scope |
| `afterAll` | Runs once after tests in the scope |

Example:

```typescript
import {
  afterAll,
  afterEach,
  beforeAll,
  beforeEach,
  describe,
  it,
} from "vitest";

describe("database operations", () => {
  beforeAll(async () => {
    // Initialize shared test infrastructure
  });

  beforeEach(async () => {
    // Prepare independent test data
  });

  afterEach(async () => {
    // Clean up data created by the current test
  });

  afterAll(async () => {
    // Close shared resources
  });

  it("creates a user", async () => {
    // Test implementation
  });

  it("updates a user", async () => {
    // Test implementation
  });
});
```

Use setup and teardown hooks to reduce repetition, not to hide important test behavior.

Prefer `beforeEach` when every test needs fresh mutable state.

Use `beforeAll` for expensive shared infrastructure that can safely be reused.

# 🗁 Test Fixtures

A test fixture is a predefined collection of data or resources used by tests.

Fixtures make test setup consistent and reduce unnecessary repetition.

Example:

```typescript
type User = {
  id: number;
  name: string;
  email: string;
  role: "admin" | "user";
};

const userFixture: User = {
  id: 1,
  name: "John Doe",
  email: "john@example.com",
  role: "user",
};
```

Usage:

```typescript
import { expect, it } from "vitest";

it("returns the user's name", () => {
  expect(userFixture.name).toBe("John Doe");
});
```

Fixtures are especially useful when multiple tests require the same realistic data.

However, avoid modifying shared fixture objects directly.

For independent mutable data, create a fresh object:

```typescript
function createUserFixture(): User {
  return {
    id: 1,
    name: "John Doe",
    email: "john@example.com",
    role: "user",
  };
}

it("updates the user name", () => {
  const user = createUserFixture();

  user.name = "Jane Doe";

  expect(user.name).toBe("Jane Doe");
});
```

# 🗁 Test Data Factories

A test data factory creates test objects with sensible defaults and allows individual properties to be overridden.

Factories are useful when tests need similar objects with different values.

Example:

```typescript
type User = {
  id: number;
  name: string;
  email: string;
  active: boolean;
};

function createUser(overrides: Partial<User> = {}): User {
  return {
    id: 1,
    name: "John Doe",
    email: "john@example.com",
    active: true,
    ...overrides,
  };
}
```

Usage:

```typescript
import { expect, it } from "vitest";

it("identifies inactive users", () => {
  const user = createUser({
    active: false,
  });

  expect(user.active).toBe(false);
});

it("uses default user properties", () => {
  const user = createUser();

  expect(user.name).toBe("John Doe");
});
```

Factories provide several benefits:

* Reduce duplicated test data.
* Keep test setup consistent.
* Make individual test conditions explicit.
* Allow different scenarios without repeating entire objects.

Do not build complicated factory systems for simple test cases. The abstraction should make tests easier to understand.

# 🗁 Test Data Builder Pattern

The Test Data Builder pattern creates test objects through a chain of configuration methods.

It is useful when test objects have many properties or complex relationships.

Example:

```typescript
class UserBuilder {
  private user = {
    id: 1,
    name: "John Doe",
    email: "john@example.com",
    active: true,
  };

  withName(name: string) {
    this.user.name = name;
    return this;
  }

  withEmail(email: string) {
    this.user.email = email;
    return this;
  }

  inactive() {
    this.user.active = false;
    return this;
  }

  build() {
    return { ...this.user };
  }
}
```

Usage:

```typescript
const user = new UserBuilder()
  .withName("Jane Doe")
  .withEmail("jane@example.com")
  .inactive()
  .build();
```

A builder is more flexible than a simple factory, but it introduces additional code.

Use it when complex test data is genuinely difficult to construct. For ordinary objects, a factory function is usually sufficient.

# 🗁 Parameterized Tests

Parameterized tests execute the same test logic with multiple input values.

They are useful when testing functions with several input and output combinations.

Vitest provides `it.each()` and `test.each()`.

Example:

```typescript
import { describe, expect, it } from "vitest";

function add(a: number, b: number) {
  return a + b;
}

describe("add", () => {
  it.each([
    [2, 3, 5],
    [5, 5, 10],
    [-2, 2, 0],
    [0, 0, 0],
  ])("returns %i when adding %i and %i", (a, b, expected) => {
    expect(add(a, b)).toBe(expected);
  });
});
```

For more readable test cases, use object-based data:

```typescript
describe("calculateDiscount", () => {
  it.each([
    { price: 100, discount: 0.1, expected: 90 },
    { price: 200, discount: 0.2, expected: 160 },
    { price: 50, discount: 0, expected: 50 },
  ])(
    "returns $expected for a price of $price",
    ({ price, discount, expected }) => {
      expect(price - price * discount).toBe(expected);
    },
  );
});
```

Parameterized tests help ensure consistent coverage across multiple scenarios.

Avoid combining unrelated scenarios simply because they share a function signature.

# 🗁 Boundary Testing

Boundary testing verifies behavior at the limits of an accepted input range.

Many defects occur at boundaries because developers accidentally use incorrect comparison operators or overlook edge conditions.

Suppose a function accepts ages from 18 through 65:

```typescript
function isEligible(age: number) {
  return age >= 18 && age <= 65;
}
```

Important test cases include:

```typescript
import { describe, expect, it } from "vitest";

describe("isEligible", () => {
  it.each([
    { age: 17, expected: false },
    { age: 18, expected: true },
    { age: 19, expected: true },
    { age: 64, expected: true },
    { age: 65, expected: true },
    { age: 66, expected: false },
  ])("returns $expected for age $age", ({ age, expected }) => {
    expect(isEligible(age)).toBe(expected);
  });
});
```

For a range, consider:

* Minimum value.
* Just below minimum.
* Just above minimum.
* Maximum value.
* Just below maximum.
* Just above maximum.

Also consider invalid types, empty values, null values, and unexpected input where applicable.

# 🗁 Equivalence Partitioning

Equivalence partitioning divides input values into groups expected to produce similar behavior.

Instead of testing every possible value, select representative values from each group.

For an age validation function:

| Input group | Example | Expected result |
| --- | ---: | --- |
| Below minimum | 15 | Invalid |
| Valid age | 30 | Valid |
| Above maximum | 80 | Invalid |
| Invalid numeric value | -5 | Invalid |
| Non-numeric input | `"abc"` | Depends on input contract |

This technique reduces redundant test cases while preserving meaningful scenario coverage.

Boundary testing and equivalence partitioning complement each other:

* Equivalence partitioning identifies meaningful input categories.
* Boundary testing focuses on the edges between those categories.

# 🗁 Decision Table Testing

Decision table testing is useful when behavior depends on multiple conditions.

Consider a login system that allows access only when:

* The account is active.
* The password is valid.

| Account active | Password valid | Expected result |
| --- | --- | --- |
| Yes | Yes | Allow login |
| Yes | No | Reject login |
| No | Yes | Reject login |
| No | No | Reject login |

These scenarios can be translated into tests:

```typescript
function canLogin(accountActive: boolean, passwordValid: boolean) {
  return accountActive && passwordValid;
}
```

```typescript
import { expect, it } from "vitest";

it.each([
  [true, true, true],
  [true, false, false],
  [false, true, false],
  [false, false, false],
])(
  "returns %s for accountActive=%s and passwordValid=%s",
  (accountActive, passwordValid, expected) => {
    expect(canLogin(accountActive, passwordValid)).toBe(expected);
  },
);
```

Decision tables are particularly useful for:

* Authorization rules.
* Pricing calculations.
* Discounts.
* Subscription eligibility.
* Business workflows.
* Form validation.

# 🗁 Testing Asynchronous Code

Asynchronous code requires tests to wait for the operation to complete before asserting its result.

Use `async` and `await` to handle promises.

Example:

```typescript
async function getUser() {
  return {
    id: 1,
    name: "John Doe",
  };
}
```

Test:

```typescript
import { expect, it } from "vitest";

it("returns the user", async () => {
  const user = await getUser();

  expect(user.name).toBe("John Doe");
});
```

For rejected promises, use `.rejects`:

```typescript
async function getUser() {
  throw new Error("User not found");
}
```

```typescript
import { expect, it } from "vitest";

it("rejects when the user does not exist", async () => {
  await expect(getUser()).rejects.toThrow("User not found");
});
```

Do not forget to return or await asynchronous operations.

Incorrect:

```typescript
it("loads user data", () => {
  getUser().then((user) => {
    expect(user.name).toBe("John Doe");
  });
});
```

The test may finish before the promise resolves.

Correct:

```typescript
it("loads user data", async () => {
  const user = await getUser();

  expect(user.name).toBe("John Doe");
});
```

# 🗁 Testing Time-Dependent Behavior

Time-dependent functionality includes:

* Debouncing.
* Throttling.
* Countdown timers.
* Delayed notifications.
* Expiring sessions.
* Scheduled operations.

Real waiting makes tests slow and potentially unreliable.

Vitest provides fake timers through `vi.useFakeTimers()`.

Example:

```typescript
import { afterEach, expect, it, vi } from "vitest";

function notifyAfterDelay(callback: () => void) {
  setTimeout(callback, 1000);
}

afterEach(() => {
  vi.useRealTimers();
});

it("calls the callback after one second", () => {
  vi.useFakeTimers();

  const callback = vi.fn();

  notifyAfterDelay(callback);

  expect(callback).not.toHaveBeenCalled();

  vi.advanceTimersByTime(1000);

  expect(callback).toHaveBeenCalledOnce();
});
```

Fake timers allow tests to control the passage of time without actually waiting.

Use them carefully when code combines timers, promises, and other asynchronous operations. Restore real timers after each test to prevent interference with other tests.

# 🗁 Testing React Components

React component tests should focus on observable behavior rather than internal implementation details.

React Testing Library encourages testing components in ways that resemble actual user interactions.

Important principles:

* Render components as users would encounter them.
* Query elements through accessible roles and labels.
* Interact using realistic user actions.
* Assert visible outcomes.
* Avoid relying on component internals.

Example component:

```tsx
type CounterProps = {
  initialCount?: number;
};

export function Counter({ initialCount = 0 }: CounterProps) {
  const [count, setCount] = useState(initialCount);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount((current) => current + 1)}>
        Increment
      </button>
    </div>
  );
}
```

Test:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";

it("increments the count when the button is clicked", async () => {
  const user = userEvent.setup();

  render(<Counter initialCount={0} />);

  await user.click(
    screen.getByRole("button", { name: "Increment" }),
  );

  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

This test verifies what the user can observe.

It does not inspect React state or depend on the component's internal implementation.

# 🗁 Accessible Queries

React Testing Library provides several query methods.

| Query | Purpose |
| --- | --- |
| `getByRole` | Finds an element by its accessible role |
| `getByLabelText` | Finds a form element by its associated label |
| `getByPlaceholderText` | Finds an input by placeholder text |
| `getByText` | Finds an element by its visible text |
| `getByTestId` | Finds an element by a test ID |
| `queryByRole` | Returns `null` when no matching element exists |
| `findByRole` | Waits for an element to appear asynchronously |

Prefer accessible queries:

```typescript
screen.getByRole("button", {
  name: "Submit",
});
```

Instead of relying immediately on implementation-specific selectors:

```typescript
screen.getByTestId("submit-button");
```

Use `data-testid` when an element cannot be identified reliably through accessible queries or meaningful text.

# 🗁 Testing User Interactions

The `user-event` library simulates user interactions more realistically than directly invoking event handlers.

Example:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";

it("allows a user to enter an email address", async () => {
  const user = userEvent.setup();

  render(
    <label>
      Email
      <input type="email" />
    </label>,
  );

  const emailInput = screen.getByRole("textbox", {
    name: "Email",
  });

  await user.type(emailInput, "john@example.com");

  expect(emailInput).toHaveValue("john@example.com");
});
```

Use `userEvent.setup()` to create a user interaction instance.

Useful interactions include:

```typescript
await user.click(button);
await user.type(input, "Hello");
await user.clear(input);
await user.selectOptions(select, "option-1");
await user.tab();
await user.keyboard("{Enter}");
```

The appropriate interaction depends on the behavior being tested.

# 🗁 Testing Asynchronous UI

React applications frequently display content after asynchronous operations.

Use `findBy` queries when waiting for an element to appear.

Example:

```tsx
it("displays the loaded user", async () => {
  render(<UserProfile />);

  expect(
    await screen.findByText("John Doe"),
  ).toBeInTheDocument();
});
```

Use `waitFor` when waiting for an assertion or state transition that is not directly represented by a single element query.

```tsx
import { waitFor } from "@testing-library/react";

await waitFor(() => {
  expect(screen.getByText("Saved")).toBeInTheDocument();
});
```

Important distinctions:

* `getBy` checks immediately.
* `queryBy` checks immediately and returns `null` when there is no match.
* `findBy` retries until the element appears or the timeout expires.
* `waitFor` retries its callback until the assertions stop throwing or the timeout expires.

Avoid putting side effects such as clicks or typing inside `waitFor`. Its callback can execute multiple times.

# 🗁 Testing Negative Behavior

Negative tests verify that something does not happen.

Examples include:

* A button does not submit an invalid form.
* An unauthorized user does not see restricted content.
* A callback is not executed before a condition is met.
* An error message is not displayed after a successful operation.

Example:

```typescript
import { expect, it, vi } from "vitest";

it("does not execute the callback when validation fails", () => {
  const callback = vi.fn();

  const isValid = false;

  if (isValid) {
    callback();
  }

  expect(callback).not.toHaveBeenCalled();
});
```

For React Testing Library, `queryBy` is useful for asserting that an element is absent:

```tsx
expect(
  screen.queryByRole("alert"),
).not.toBeInTheDocument();
```

Negative assertions should verify meaningful behavior rather than arbitrary implementation details.

# 🗁 Component Integration Testing

A component may depend on several application-level providers:

* React Context.
* Routing.
* Authentication.
* Theme configuration.
* Data-fetching clients.
* Global state.

Testing such a component often requires rendering it inside the same provider environment used by the application.

A custom render helper can centralize this setup.

Example:

```tsx
import type { ReactElement, ReactNode } from "react";
import { render } from "@testing-library/react";

function TestProviders({ children }: { children: ReactNode }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        {children}
      </ThemeProvider>
    </AuthProvider>
  );
}

function renderWithProviders(ui: ReactElement) {
  return render(ui, {
    wrapper: TestProviders,
  });
}
```

Usage:

```tsx
it("renders the authenticated dashboard", () => {
  renderWithProviders(<Dashboard />);

  expect(
    screen.getByRole("heading", {
      name: "Dashboard",
    }),
  ).toBeInTheDocument();
});
```

This pattern avoids repeating provider setup across multiple tests.

Keep the helper flexible when different tests require different provider configurations.

# 🗁 Testing API Interactions with MSW

Mock Service Worker (MSW) intercepts network requests at the network boundary.

Instead of mocking individual `fetch` calls inside application modules, MSW allows tests to define realistic HTTP responses.

Example:

```typescript
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/users", () => {
    return HttpResponse.json([
      {
        id: 1,
        name: "John Doe",
      },
    ]);
  }),
];
```

Test setup:

```typescript
import { afterAll, afterEach, beforeAll } from "vitest";
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);

beforeAll(() => {
  server.listen({
    onUnhandledRequest: "error",
  });
});

afterEach(() => {
  server.resetHandlers();
});

afterAll(() => {
  server.close();
});
```

A test can override a handler for a specific scenario:

```typescript
import { http, HttpResponse } from "msw";

it("handles a failed user request", async () => {
  server.use(
    http.get("/api/users", () => {
      return HttpResponse.json(
        { message: "Internal server error" },
        { status: 500 },
      );
    }),
  );

  render(<UserList />);

  expect(
    await screen.findByText("Unable to load users"),
  ).toBeInTheDocument();
});
```

`server.resetHandlers()` restores the original handler configuration after each test.

MSW is particularly useful for testing:

* Loading states.
* Successful responses.
* HTTP errors.
* Empty responses.
* Authentication failures.
* Network-dependent UI behavior.

# 🗁 Snapshot Testing

Snapshot testing records the output of a component or value and compares future output against the stored snapshot.

Example:

```tsx
import { render } from "@testing-library/react";
import { expect, it } from "vitest";

it("matches the component snapshot", () => {
  const { container } = render(<Button>Save</Button>);

  expect(container).toMatchSnapshot();
});
```

When the output changes, the test reports a snapshot mismatch.

Snapshots can help detect unexpected structural changes, but they have limitations:

* Large snapshots are difficult to review.
* Developers may update snapshots without understanding the change.
* Snapshots do not prove that behavior is correct.
* Harmless markup changes can produce unnecessary failures.

Use snapshots selectively for stable, meaningful output.

For most component behavior, explicit assertions are easier to understand:

```tsx
expect(
  screen.getByRole("button", { name: "Save" }),
).toBeInTheDocument();
```

Do not replace meaningful behavioral tests with snapshots.

# 🗁 Contract Testing

Contract testing verifies that two systems agree on how they communicate.

For example, a frontend application may expect an API response with this structure:

```typescript
type UserResponse = {
  id: number;
  name: string;
  email: string;
};
```

The backend must provide a response compatible with that contract.

If the backend changes `email` to `emailAddress` without coordinating with the frontend, the integration may break.

Contract tests help detect these incompatibilities.

Common approaches include:

* Validating API responses against schemas.
* Verifying request and response structures.
* Testing shared API specifications.
* Using consumer-driven contract testing tools such as Pact.

A lightweight schema validation example using Zod:

```typescript
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.email(),
});

const response = {
  id: 1,
  name: "John Doe",
  email: "john@example.com",
};

const result = UserSchema.safeParse(response);

expect(result.success).toBe(true);
```

Schema validation can verify structural expectations, while dedicated contract-testing tools can additionally verify interactions between independently deployed services.

# 🗁 Property-Based Testing

Traditional tests use manually selected input values.

Property-based testing generates many inputs and checks whether a general property remains true.

For example, an addition function should satisfy the commutative property:

\[
a + b = b + a
\]

A library such as `fast-check` can generate test inputs automatically.

Example:

```typescript
import fc from "fast-check";
import { expect, it } from "vitest";

function add(a: number, b: number) {
  return a + b;
}

it("satisfies the commutative property", () => {
  fc.assert(
    fc.property(
      fc.integer(),
      fc.integer(),
      (a, b) => {
        expect(add(a, b)).toBe(add(b, a));
      },
    ),
  );
});
```

Property-based testing is valuable for:

* Mathematical functions.
* Serialization and parsing.
* Data transformations.
* Validation logic.
* Algorithms.
* Complex input combinations.

It complements example-based tests rather than replacing them.

# 🗁 Mutation Testing

Mutation testing evaluates whether tests can detect deliberately introduced defects.

A mutation testing tool modifies application code in small ways, such as:

* Replacing `>` with `>=`.
* Changing `true` to `false`.
* Removing a function call.
* Replacing addition with subtraction.
* Changing a return value.

The test suite is then executed against the modified code.

A mutation is considered:

* **Killed:** At least one test detects the modification and fails.
* **Survived:** The tests pass despite the modification.
* **Equivalent:** The modification does not change observable behavior.

A tool such as Stryker can perform mutation testing in JavaScript and TypeScript projects.

Mutation testing helps answer an important question:

Are the tests actually capable of detecting defects?

Code coverage measures which code was executed. Mutation testing measures whether tests detect selected behavioral changes.

A high coverage percentage does not guarantee a strong test suite.

# 🗁 Test Pyramid

The test pyramid describes a testing strategy that emphasizes a large number of fast, focused tests and a smaller number of broad, slower tests.

<pre>
             /\
            /  \
           / E2E\
          /------\
         /  API   \
        /Integration\
       /------------\
      /   Unit Tests \
     /________________\
</pre>

Typical layers include:

| Layer | Scope | Characteristics |
| --- | --- | --- |
| Unit tests | Individual functions and modules | Fast and focused |
| Component tests | Individual UI components | Verify UI behavior |
| Integration tests | Multiple modules working together | Verify interactions |
| End-to-end tests | Complete user workflows | Broad and realistic |

A healthy test suite usually contains many focused unit and component tests, a meaningful integration layer, and a smaller number of critical end-to-end tests.

For frontend applications, the testing trophy is another useful model. It emphasizes integration tests because they often provide a strong balance between confidence and maintenance cost.

Neither model is a strict numerical requirement. The right balance depends on application complexity, architecture, and risk.

# 🗁 Preventing Flaky Tests

A flaky test produces inconsistent results even when the application code has not changed.

Common causes include:

* Uncontrolled asynchronous operations.
* Arbitrary timeouts.
* Shared mutable state.
* External network dependencies.
* Tests relying on execution order.
* Timezone differences.
* Random data without reproducible seeds.
* Unstable selectors.
* Incomplete cleanup.

Example of a fragile test:

```typescript
it("loads the dashboard", async () => {
  render(<Dashboard />);

  await new Promise((resolve) => {
    setTimeout(resolve, 2000);
  });

  expect(screen.getByText("Dashboard")).toBeInTheDocument();
});
```

This test waits an arbitrary amount of time.

A better approach waits for the expected condition:

```typescript
it("loads the dashboard", async () => {
  render(<Dashboard />);

  expect(
    await screen.findByRole("heading", {
      name: "Dashboard",
    }),
  ).toBeInTheDocument();
});
```

Practical techniques for reducing flaky tests:

* Wait for observable conditions instead of fixed delays.
* Control timers and system time when necessary.
* Mock external dependencies at appropriate boundaries.
* Reset mocks and handlers between tests.
* Avoid shared mutable state.
* Use deterministic test data.
* Ensure asynchronous work is awaited.
* Avoid depending on test execution order.

Do not automatically retry failing tests as a permanent solution. Identify and fix the underlying source of nondeterminism.

# 🗁 Test Organization

A well-organized test suite should make it easy to locate tests and understand their relationship to application code.

One common approach is colocated testing:

```text
src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   └── index.ts
│   └── Modal/
│       ├── Modal.tsx
│       ├── Modal.test.tsx
│       └── index.ts
├── services/
│   ├── user.service.ts
│   └── user.service.test.ts
└── utils/
    ├── format-date.ts
    └── format-date.test.ts
```

Another approach is a centralized test directory:

```text
tests/
├── unit/
├── integration/
├── e2e/
├── fixtures/
├── factories/
└── mocks/
```

Choose an organization strategy that fits the project.

Consistency is more important than following a particular directory convention.

# 🗁 Common Testing Anti-Patterns

Avoid these practices when designing test suites.

**Testing implementation details**

Tests should verify observable behavior rather than private state, internal function calls, or specific component structure.

**Writing excessively large tests**

A test that verifies many unrelated behaviors is difficult to diagnose and maintain.

**Overusing mocks**

Mocking every dependency can make tests pass even when real integrations are broken.

**Sharing mutable test state**

Shared state can introduce hidden dependencies between tests.

**Using arbitrary delays**

Fixed timeouts make tests slow and unreliable.

**Writing meaningless snapshots**

Large snapshots that nobody reviews provide little confidence.

**Testing everything through end-to-end tests**

End-to-end tests are valuable but generally slower and more expensive to maintain than focused tests.

**Asserting implementation rather than outcomes**

A test should generally verify what the system does, not the exact sequence of internal operations used to achieve it.

**Ignoring failure scenarios**

Testing only successful behavior leaves important error-handling paths unverified.

# 🗁 Practical Testing Workflow

A consistent workflow makes test development easier.

* Identify the behavior or requirement.
* Determine the relevant inputs and expected outcomes.
* Select representative normal, edge, and failure scenarios.
* Arrange the test data and dependencies.
* Execute the behavior.
* Assert observable outcomes.
* Check that tests are independent.
* Run the test suite.
* Review failures and coverage gaps.
* Refactor duplicated setup when a useful abstraction emerges.

For complex features, consider writing tests alongside implementation rather than postponing all testing until development is complete.

# 🗁 Practical Exercises

**Exercise: Utility Function Testing**

Create a `calculateShipping()` function.

Requirements:

* Free shipping for orders above a configured threshold.
* Standard shipping for eligible orders below the threshold.
* Reject negative order amounts.
* Test zero, minimum, and boundary values.

Apply AAA, parameterized tests, and boundary testing.

**Exercise: Form Testing**

Create a registration form with:

* Name field.
* Email field.
* Password field.
* Submit button.

Write tests for:

* Successful submission.
* Invalid email.
* Empty required fields.
* Password validation errors.
* Disabled submit button while submitting.
* Successful submission feedback.

Use React Testing Library and `user-event`.

**Exercise: API Integration Testing**

Create a user list component that retrieves data from an API.

Test:

* Loading state.
* Successful response.
* Empty response.
* Server error.
* Network failure.

Use MSW to intercept network requests.

**Exercise: Test Data Factory**

Create a reusable `createProduct()` factory.

Support overrides for:

* Product name.
* Price.
* Stock quantity.
* Availability.

Use the factory to test valid and invalid product scenarios.

**Exercise: Flaky Test Investigation**

Create a test involving asynchronous data loading.

First, implement it with an arbitrary timeout. Then replace the timeout with an observable-condition query.

Compare reliability, readability, and execution time.

# 🗁 Key Takeaways

* Testing patterns improve consistency, readability, and maintainability.
* Arrange-Act-Assert and Given-When-Then provide clear test structure.
* Descriptive test names communicate expected behavior.
* Independent tests prevent execution-order dependencies.
* Fixtures and factories simplify test data creation.
* Parameterized tests efficiently verify multiple scenarios.
* Boundary and equivalence testing help identify input-related defects.
* Asynchronous tests must correctly wait for their operations.
* React Testing Library encourages testing observable user behavior.
* MSW provides realistic API interaction testing.
* Snapshot, contract, property-based, and mutation testing solve different problems.
* A balanced testing strategy combines unit, component, integration, and end-to-end tests.
* Deterministic tests are essential for a reliable CI pipeline.

A strong test suite is not measured only by the number of tests or percentage of code coverage. Its real value comes from detecting meaningful defects while remaining understandable, deterministic, and maintainable.
