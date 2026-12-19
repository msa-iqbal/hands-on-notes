# Unit Testing

Unit testing is a software testing technique that verifies the correctness of small, isolated pieces of code called *units*.

A unit is typically a function, method, class, or other independently testable piece of functionality.

In frontend development, unit testing is commonly used to verify:

* Utility functions.
* Data transformation functions.
* Validation logic.
* Business rules.
* Custom hooks.
* State reducers.
* Formatting functions.
* Calculation logic.

The primary objective is to verify that a unit produces the expected result for a given input.

Unit tests help detect defects early, document expected behavior, and make code changes safer.

# 🗁 Understanding a Unit Test

Consider a function that adds two numbers.

```ts
export function add(a: number, b: number): number {
  return a + b;
}
```

A unit test verifies its behavior:

```ts
import { describe, expect, it } from "vitest";
import { add } from "./add";

describe("add", () => {
  it("adds two numbers", () => {
    expect(add(2, 3)).toBe(5);
  });
});
```

This test follows a simple process:

* Execute the function with known inputs.
* Receive the function's output.
* Compare the output with the expected result.
* Pass the test if the assertion succeeds.

A unit test should be focused enough that a failure provides a useful indication of what went wrong.

# 🗁 Characteristics of Good Unit Tests

A good unit test should have several important characteristics.

**Isolation**

The unit should be tested independently of unrelated application components and external services.

**Determinism**

The same test should produce the same result under the same conditions.

**Repeatability**

Tests should run repeatedly without depending on previous test executions.

**Fast execution**

Unit tests should generally execute quickly.

**Clear assertions**

Assertions should describe the expected behavior precisely.

**Maintainability**

Tests should be easy to understand and update when requirements change.

**Meaningful coverage**

Tests should focus on important behavior, edge cases, and failure conditions.

# 🗁 Unit Testing vs Other Testing Levels

| Testing Type | Main Focus | Example |
| --- | --- | --- |
| Unit | Isolated functionality | Calculate a discount |
| Component | Individual UI behavior | Test a button |
| Integration | Connected modules | Form and API integration |
| E2E | Complete user workflow | Complete checkout |

Unit testing verifies individual pieces of logic rather than the entire application.

For example, a discount calculation can be tested independently without rendering a React component or contacting a backend.

# 🗁 Unit Testing Tools

Several tools are commonly used in JavaScript and TypeScript projects.

| Tool | Purpose |
| --- | --- |
| Vitest | Test runner and assertion library |
| Jest | JavaScript testing framework |
| Testing Library | Testing user-facing UI behavior |
| Sinon | Spies, stubs, and mocks |
| Chai | Assertion library |
| c8 | Code coverage |
| V8 coverage | JavaScript execution coverage |

For modern Vite-based projects, Vitest is a natural choice.

Jest is also widely used, particularly in existing projects and ecosystems that already depend on it.

# 🗁 Understanding Test Runners

A test runner discovers and executes test files.

It typically provides:

* Test file discovery.
* Test execution.
* Test grouping.
* Assertions.
* Lifecycle hooks.
* Mocking utilities.
* Reporting.
* Coverage integration.

Vitest provides these capabilities.

Example:

```bash
npm install -D vitest
```

Add a test script:

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

Run tests:

```bash
npm run test
```

Run tests once without watch mode:

```bash
npm run test:run
```

# 🗁 Configuring Vitest

A basic Vitest configuration can be placed in `vite.config.ts`.

```ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],

  test: {
    environment: "node",
    globals: false,
    include: ["src/**/*.{test,spec}.{ts,tsx}"],
    coverage: {
      provider: "v8",
      reporter: ["text", "html"],
    },
  },
});
```

Install the coverage provider:

```bash
npm install -D @vitest/coverage-v8
```

The `node` environment is appropriate for many pure TypeScript unit tests.

For DOM-dependent tests, configure an environment such as `jsdom` or `happy-dom`.

Install jsdom:

```bash
npm install -D jsdom
```

Then configure:

```ts
test: {
  environment: "jsdom",
}
```

Use a DOM environment only when tests actually require browser-like APIs.

# 🗁 Test File Organization

Test files should have a predictable location and naming convention.

A common structure is:

```text
src/
├── utils/
│   ├── add.ts
│   ├── add.test.ts
│   ├── format-price.ts
│   └── format-price.test.ts
│
├── services/
│   ├── user-service.ts
│   └── user-service.test.ts
│
├── features/
│   └── products/
│       ├── calculate-discount.ts
│       └── calculate-discount.test.ts
│
└── test/
    └── setup.ts
```

Common naming conventions include:

```text
add.test.ts
add.spec.ts
format-price.test.ts
format-price.spec.ts
```

Choose one convention and apply it consistently.

Keeping tests near the source code makes related files easier to locate.

# 🗁 Understanding describe, it, and test

Vitest provides functions for organizing test cases.

**describe()**

Groups related tests.

**it()**

Defines an individual test case.

**test()**

An alternative to `it()`.

Example:

```ts
import { describe, expect, it } from "vitest";

describe("User utilities", () => {
  describe("getFullName", () => {
    it("combines first and last names", () => {
      // Test implementation
    });

    it("handles a missing last name", () => {
      // Test implementation
    });
  });
});
```

The structure creates a readable hierarchy.

A test name should describe the expected behavior rather than the implementation details.

# 🗁 Understanding Assertions

An assertion compares actual behavior with an expected result.

Vitest uses `expect()` to define assertions.

**Equality**

```ts
expect(2 + 3).toBe(5);
```

**Deep equality**

```ts
expect({
  name: "Alice",
}).toEqual({
  name: "Alice",
});
```

**Truthiness**

```ts
expect(true).toBeTruthy();
expect(false).toBeFalsy();
```

**Null and undefined**

```ts
expect(null).toBeNull();
expect(undefined).toBeUndefined();
```

**Array inclusion**

```ts
expect(["React", "Vue"]).toContain("React");
```

**Object properties**

```ts
expect({
  id: 1,
  name: "Alice",
}).toHaveProperty("name", "Alice");
```

**Numeric comparisons**

```ts
expect(10).toBeGreaterThan(5);
expect(5).toBeLessThan(10);
```

**Approximate floating-point comparison**

```ts
expect(0.1 + 0.2).toBeCloseTo(0.3);
```

**Exceptions**

```ts
expect(() => {
  throw new Error("Something went wrong");
}).toThrow("Something went wrong");
```

Use assertions that express the actual requirement clearly.

# 🗁 Understanding toBe and toEqual

Both `toBe()` and `toEqual()` compare values, but they have different semantics.

**toBe()**

Uses JavaScript's `Object.is()` comparison semantics.

It is appropriate for primitives and reference identity.

```ts
expect(10).toBe(10);
expect("React").toBe("React");
```

**toEqual()**

Performs a recursive comparison of object and array values.

```ts
expect({
  name: "Alice",
}).toEqual({
  name: "Alice",
});
```

For object identity:

```ts
const first = { id: 1 };
const second = { id: 1 };

expect(first).not.toBe(second);
expect(first).toEqual(second);
```

The objects have equivalent values but different references.

# 🗁 The Arrange, Act, Assert Pattern

The Arrange, Act, Assert pattern provides a consistent structure for test cases.

**Arrange**

Prepare the required data and dependencies.

**Act**

Execute the function or behavior being tested.

**Assert**

Verify the expected result.

Example:

```ts
import { expect, it } from "vitest";
import { calculateTotal } from "./calculate-total";

it("calculates the total price", () => {
  // Arrange
  const price = 100;
  const quantity = 3;

  // Act
  const result = calculateTotal(price, quantity);

  // Assert
  expect(result).toBe(300);
});
```

This structure makes test cases easier to understand and maintain.

# 🗁 Testing Pure Functions

A pure function:

* Produces the same output for the same input.
* Does not modify external state.
* Does not produce observable side effects.

Pure functions are excellent candidates for unit testing.

Example:

```ts
export function calculateDiscount(
  price: number,
  discountPercentage: number,
): number {
  return price - (price * discountPercentage) / 100;
}
```

Tests:

```ts
import { describe, expect, it } from "vitest";
import { calculateDiscount } from "./calculate-discount";

describe("calculateDiscount", () => {
  it("calculates a percentage discount", () => {
    expect(calculateDiscount(100, 20)).toBe(80);
  });

  it("returns the original price for zero discount", () => {
    expect(calculateDiscount(100, 0)).toBe(100);
  });

  it("returns zero for a full discount", () => {
    expect(calculateDiscount(100, 100)).toBe(0);
  });
});
```

Pure functions usually require fewer mocks and are easier to test than functions with external dependencies.

# 🗁 Testing Edge Cases

Edge cases are inputs or conditions near the boundaries of expected behavior.

For a quantity calculation, examples include:

* Zero quantity.
* Negative quantity.
* Decimal quantity.
* Very large quantity.
* Invalid input.

Consider:

```ts
export function calculateTotal(
  price: number,
  quantity: number,
): number {
  if (price < 0 || quantity < 0) {
    throw new Error("Values cannot be negative");
  }

  return price * quantity;
}
```

Tests:

```ts
import { describe, expect, it } from "vitest";
import { calculateTotal } from "./calculate-total";

describe("calculateTotal", () => {
  it("calculates the total", () => {
    expect(calculateTotal(50, 4)).toBe(200);
  });

  it("accepts zero quantity", () => {
    expect(calculateTotal(50, 0)).toBe(0);
  });

  it("rejects negative prices", () => {
    expect(() => calculateTotal(-50, 2))
      .toThrow("Values cannot be negative");
  });

  it("rejects negative quantities", () => {
    expect(() => calculateTotal(50, -2))
      .toThrow("Values cannot be negative");
  });
});
```

The correct edge cases depend on business requirements.

For example, a negative balance may be valid in one application but invalid in another.

# 🗁 Testing Input Validation

Validation logic should be tested independently from the UI whenever possible.

Example:

```ts
export function isValidEmail(email: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

Tests:

```ts
import { describe, expect, it } from "vitest";
import { isValidEmail } from "./is-valid-email";

describe("isValidEmail", () => {
  it("accepts a valid email", () => {
    expect(isValidEmail("user@example.com")).toBe(true);
  });

  it("rejects an email without an at sign", () => {
    expect(isValidEmail("userexample.com")).toBe(false);
  });

  it("rejects an empty value", () => {
    expect(isValidEmail("")).toBe(false);
  });

  it("rejects whitespace", () => {
    expect(isValidEmail("user @example.com")).toBe(false);
  });
});
```

This regular expression is a basic format check, not a complete implementation of the email specification.

Validation requirements should reflect the actual product rules.

# 🗁 Testing Data Transformation

Frontend applications frequently transform API responses before displaying them.

Example:

```ts
interface ApiUser {
  id: number;
  first_name: string;
  last_name: string;
}

interface User {
  id: number;
  fullName: string;
}

export function mapUser(apiUser: ApiUser): User {
  return {
    id: apiUser.id,
    fullName: `${apiUser.first_name} ${apiUser.last_name}`,
  };
}
```

Test:

```ts
import { expect, it } from "vitest";
import { mapUser } from "./map-user";

it("converts API user data into application user data", () => {
  const result = mapUser({
    id: 1,
    first_name: "Alice",
    last_name: "Smith",
  });

  expect(result).toEqual({
    id: 1,
    fullName: "Alice Smith",
  });
});
```

Test transformations carefully because API contracts and frontend data models may evolve independently.

# 🗁 Testing Date and Time Logic

Date and time logic often introduces difficult edge cases.

Common problems include:

* Time zone differences.
* Daylight saving transitions.
* Month boundaries.
* Leap years.
* Invalid dates.
* Midnight boundaries.

Example:

```ts
export function isWeekend(date: Date): boolean {
  const day = date.getDay();

  return day === 0 || day === 6;
}
```

Tests:

```ts
import { expect, it } from "vitest";
import { isWeekend } from "./is-weekend";

it("identifies Saturday as a weekend", () => {
  expect(isWeekend(new Date("2026-11-21T12:00:00"))).toBe(true);
});

it("identifies Sunday as a weekend", () => {
  expect(isWeekend(new Date("2026-11-22T12:00:00"))).toBe(true);
});

it("identifies Monday as a weekday", () => {
  expect(isWeekend(new Date("2026-11-23T12:00:00"))).toBe(false);
});
```

For more complex date logic, use a consistent date library or explicit time-zone handling.

Avoid tests that depend on the machine's current date or local time zone unless those conditions are intentionally controlled.

# 🗁 Testing Asynchronous Functions

Asynchronous functions return promises and require tests to wait for their completion.

Consider:

```ts
export async function getUserName(
  userId: number,
): Promise<string> {
  const response = await fetch(`/api/users/${userId}`);

  if (!response.ok) {
    throw new Error("Unable to fetch user");
  }

  const user = await response.json();

  return user.name;
}
```

An asynchronous test uses `async` and `await`.

```ts
import { expect, it } from "vitest";
import { getUserName } from "./get-user-name";

it("returns the user's name", async () => {
  // Test implementation
});
```

The test runner waits for the returned promise to settle.

If an assertion fails, the test is marked as failed.

# 🗁 Testing Promise Rejections

Use `.rejects` to test rejected promises.

Example:

```ts
import { expect, it } from "vitest";

async function getData() {
  throw new Error("Request failed");
}

it("handles rejected promises", async () => {
  await expect(getData())
    .rejects
    .toThrow("Request failed");
});
```

Do not forget to await asynchronous assertions.

Without `await` or returning the assertion promise, a test may finish before the rejection assertion is evaluated.

# 🗁 Understanding Mock Functions

A mock function replaces or observes another function during testing.

Mocks help isolate dependencies and verify interactions.

Vitest provides `vi.fn()`.

Example:

```ts
import { expect, it, vi } from "vitest";

it("calls the callback", () => {
  const callback = vi.fn();

  callback("Hello");

  expect(callback).toHaveBeenCalled();
  expect(callback).toHaveBeenCalledWith("Hello");
});
```

Mock functions can also return values.

```ts
const getUser = vi.fn(() => ({
  id: 1,
  name: "Alice",
}));

expect(getUser()).toEqual({
  id: 1,
  name: "Alice",
});
```

Mocks are useful when a unit depends on another function whose behavior is outside the scope of the current test.

# 🗁 Understanding Spies

A spy observes calls to an existing function.

Vitest provides `vi.spyOn()`.

Example:

```ts
import { expect, it, vi } from "vitest";

const logger = {
  log(message: string) {
    console.log(message);
  },
};

it("tracks logger calls", () => {
  const spy = vi.spyOn(logger, "log");

  logger.log("Application started");

  expect(spy).toHaveBeenCalledWith(
    "Application started",
  );

  spy.mockRestore();
});
```

A spy can observe an existing method and optionally replace its implementation.

Always restore spies when necessary to prevent state leaking into other tests.

# 🗁 Understanding Stubs

A stub replaces a dependency with a controlled implementation.

For example, a function may depend on the current date.

```ts
export function getGreeting(): string {
  const hour = new Date().getHours();

  if (hour < 12) {
    return "Good morning";
  }

  return "Good afternoon";
}
```

Testing different times is difficult if the test relies on the actual system clock.

Vitest provides fake timers and system-time controls.

```ts
import { afterEach, expect, it, vi } from "vitest";
import { getGreeting } from "./get-greeting";

afterEach(() => {
  vi.useRealTimers();
});

it("returns a morning greeting", () => {
  vi.useFakeTimers();

  vi.setSystemTime(
    new Date("2026-11-21T09:00:00"),
  );

  expect(getGreeting()).toBe("Good morning");
});
```

Stubs are useful for controlling behavior that would otherwise depend on unpredictable external conditions.

# 🗁 Mocking Modules

Sometimes a unit depends on an imported module.

Vitest provides `vi.mock()` to replace module behavior.

Suppose a service depends on an API module:

```ts
// user-api.ts

export async function fetchUser(id: number) {
  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    throw new Error("Unable to fetch user");
  }

  return response.json();
}
```

A separate module uses that service:

```ts
// user-service.ts

import { fetchUser } from "./user-api";

export async function getDisplayName(id: number) {
  const user = await fetchUser(id);

  return user.name.toUpperCase();
}
```

Test the service using a mocked dependency:

```ts
import { beforeEach, expect, it, vi } from "vitest";
import { fetchUser } from "./user-api";
import { getDisplayName } from "./user-service";

vi.mock("./user-api", () => ({
  fetchUser: vi.fn(),
}));

const mockedFetchUser = vi.mocked(fetchUser);

beforeEach(() => {
  vi.clearAllMocks();
});

it("returns the user's uppercase name", async () => {
  mockedFetchUser.mockResolvedValue({
    name: "Alice",
  });

  await expect(getDisplayName(1))
    .resolves
    .toBe("ALICE");
});
```

Mock only dependencies that need isolation.

Excessive module mocking can make tests less representative of real application behavior.

# 🗁 Understanding Mock Cleanup

Mock state can leak between tests if it is not managed properly.

Vitest provides several cleanup methods.

| Method | Behavior |
| --- | --- |
| `vi.clearAllMocks()` | Clears call history |
| `vi.resetAllMocks()` | Resets mock state and implementations |
| `vi.restoreAllMocks()` | Restores original implementations for spies |

These methods are not interchangeable.

For example, `vi.clearAllMocks()` does not remove a mock's configured implementation.

A common setup is:

```ts
import { afterEach, vi } from "vitest";

afterEach(() => {
  vi.restoreAllMocks();
});
```

Choose cleanup behavior based on how mocks are configured and shared.

# 🗁 Testing Error Conditions

A strong unit test suite verifies expected failures as well as successful results.

Consider:

```ts
export function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Division by zero");
  }

  return a / b;
}
```

Tests:

```ts
import { describe, expect, it } from "vitest";
import { divide } from "./divide";

describe("divide", () => {
  it("divides two numbers", () => {
    expect(divide(10, 2)).toBe(5);
  });

  it("throws when the divisor is zero", () => {
    expect(() => divide(10, 0))
      .toThrow("Division by zero");
  });
});
```

Important failure scenarios include:

* Invalid arguments.
* Missing values.
* Unexpected dependencies.
* Rejected promises.
* Malformed data.
* Unsupported operations.

# 🗁 Testing State Reducers

Reducers are excellent unit-testing candidates because they transform the current state and an action into a new state.

Example:

```ts
interface CounterState {
  count: number;
}

type CounterAction =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "reset" };

export function counterReducer(
  state: CounterState,
  action: CounterAction,
): CounterState {
  switch (action.type) {
    case "increment":
      return {
        count: state.count + 1,
      };

    case "decrement":
      return {
        count: state.count - 1,
      };

    case "reset":
      return {
        count: 0,
      };

    default:
      return state;
  }
}
```

Tests:

```ts
import { describe, expect, it } from "vitest";
import { counterReducer } from "./counter-reducer";

describe("counterReducer", () => {
  it("increments the counter", () => {
    expect(
      counterReducer(
        { count: 1 },
        { type: "increment" },
      ),
    ).toEqual({ count: 2 });
  });

  it("decrements the counter", () => {
    expect(
      counterReducer(
        { count: 1 },
        { type: "decrement" },
      ),
    ).toEqual({ count: 0 });
  });

  it("resets the counter", () => {
    expect(
      counterReducer(
        { count: 10 },
        { type: "reset" },
      ),
    ).toEqual({ count: 0 });
  });
});
```

Reducer tests can cover state transitions without rendering React components.

# 🗁 Testing Custom Hooks

Custom hooks encapsulate reusable React logic.

Examples include:

* `useCounter`.
* `useDebounce`.
* `useLocalStorage`.
* `usePagination`.
* `useAuth`.

A custom hook can be tested using React Testing Library's `renderHook()` utility.

Install the required packages:

```bash
npm install -D @testing-library/react @testing-library/dom jsdom
```

Example hook:

```tsx
import { useState } from "react";

export function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount((current) => current + 1);
  }

  function decrement() {
    setCount((current) => current - 1);
  }

  return {
    count,
    increment,
    decrement,
  };
}
```

Test:

```tsx
import { act, renderHook } from "@testing-library/react";
import { expect, it } from "vitest";
import { useCounter } from "./use-counter";

it("increments the counter", () => {
  const { result } = renderHook(() => useCounter());

  act(() => {
    result.current.increment();
  });

  expect(result.current.count).toBe(1);
});
```

The `act()` utility ensures React updates associated with the interaction are processed before assertions.

Prefer testing hooks through their observable behavior rather than depending on implementation details.

# 🗁 Testing Parameterized Inputs

Parameterized tests allow the same test logic to run against multiple input values.

Vitest provides `it.each()`.

Example:

```ts
import { expect, it } from "vitest";
import { isEven } from "./is-even";

it.each([
  [2, true],
  [4, true],
  [7, false],
  [9, false],
])("checks whether %i is even", (value, expected) => {
  expect(isEven(value)).toBe(expected);
});
```

Parameterized tests are useful when:

* Several inputs share the same expected behavior.
* Multiple boundary values need verification.
* Validation rules have many examples.
* Repetitive test code can be reduced.

Keep each test case understandable. Do not use parameterization to hide complicated setup or unrelated scenarios.

# 🗁 Test Lifecycle Hooks

Vitest provides lifecycle hooks for preparing and cleaning up test environments.

**beforeEach()**

Runs before every test in its scope.

**afterEach()**

Runs after every test in its scope.

**beforeAll()**

Runs once before the tests in its scope.

**afterAll()**

Runs once after the tests in its scope.

Example:

```ts
import {
  afterAll,
  afterEach,
  beforeAll,
  beforeEach,
  describe,
  it,
} from "vitest";

describe("Test lifecycle", () => {
  beforeAll(() => {
    // Shared setup
  });

  beforeEach(() => {
    // Per-test setup
  });

  afterEach(() => {
    // Per-test cleanup
  });

  afterAll(() => {
    // Final cleanup
  });

  it("runs a test", () => {
    // Test implementation
  });
});
```

Lifecycle hooks should be used to reduce duplication without introducing hidden dependencies between test cases.

# 🗁 Testing Immutability

Frontend applications frequently rely on immutable state updates.

A unit test can verify that a function does not mutate its input.

Example:

```ts
export function addItem(
  items: string[],
  newItem: string,
): string[] {
  return [...items, newItem];
}
```

Test:

```ts
import { expect, it } from "vitest";
import { addItem } from "./add-item";

it("adds an item without mutating the original array", () => {
  const original = ["React", "Vue"];

  const result = addItem(original, "Angular");

  expect(result).toEqual([
    "React",
    "Vue",
    "Angular",
  ]);

  expect(original).toEqual([
    "React",
    "Vue",
  ]);

  expect(result).not.toBe(original);
});
```

Immutability tests are especially useful for reducers, data transformation functions, and state-management utilities.

# 🗁 Code Coverage

Code coverage measures how much of the source code is executed during tests.

Common coverage metrics include:

**Statement coverage**

Percentage of executable statements that were executed.

**Branch coverage**

Percentage of decision branches that were executed.

**Function coverage**

Percentage of functions that were called.

**Line coverage**

Percentage of executable lines that were executed.

Example:

```bash
npx vitest run --coverage
```

A coverage report might look like:

```text
File                  Statements   Branches   Functions   Lines
calculate-total.ts       100%        100%       100%       100%
validate-user.ts          90%         75%       100%        90%
format-date.ts            80%         50%       100%        80%
```

High coverage does not automatically mean high test quality.

A test can execute a function without checking whether its output is correct.

Use coverage reports to identify untested areas, then evaluate whether the missing behavior is important.

# 🗁 Common Unit Testing Mistakes

**Testing implementation details**

Tests that depend on private variables or internal call sequences can break when implementation changes without affecting actual behavior.

**Writing overly broad tests**

A test that checks many unrelated behaviors becomes difficult to diagnose.

**Ignoring edge cases**

Testing only normal inputs leaves important defects undiscovered.

**Overusing mocks**

Mocking every dependency can make tests unrealistic and tightly coupled to implementation.

**Sharing mutable state**

Shared objects can cause tests to affect one another.

**Using unclear test names**

Names such as `test 1` or `should work` provide little diagnostic value.

**Forgetting to await promises**

Asynchronous assertions may execute after the test has already completed.

**Testing trivial framework behavior**

There is little value in repeatedly testing functionality already guaranteed by a framework.

**Ignoring cleanup**

Unrestored mocks, fake timers, and global modifications can cause inconsistent results.

# 🗁 Best Practices

* Test one meaningful behavior per test case.
* Use descriptive test names.
* Follow Arrange, Act, Assert.
* Prefer pure functions for business logic.
* Test normal inputs, edge cases, and failure conditions.
* Keep tests independent and deterministic.
* Use mocks only at meaningful dependency boundaries.
* Restore spies and reset mutable test state.
* Await asynchronous assertions.
* Use parameterized tests for related input cases.
* Test observable behavior instead of private implementation details.
* Keep test fixtures small and predictable.
* Use coverage reports to identify testing gaps.
* Run unit tests frequently during development.
* Add tests when fixing bugs to prevent regressions.

# 🗁 Practical Exercises

**Exercise: Build a calculator utility**

Create functions for addition, subtraction, multiplication, and division.

Write tests for normal inputs, zero, negative numbers, and division by zero.

**Exercise: Test a validation module**

Create validation functions for email, password, username, and required fields.

Test valid inputs, invalid inputs, and boundary conditions.

**Exercise: Test a shopping cart**

Implement functions to:

* Add products.
* Remove products.
* Update quantities.
* Calculate subtotal.
* Calculate discounts.
* Calculate the final total.

Write independent unit tests for each behavior.

**Exercise: Test a reducer**

Create a reducer for a task manager with actions for adding, updating, completing, and deleting tasks.

Verify every state transition.

**Exercise: Test asynchronous services**

Create an API service and test successful responses, rejected requests, and error handling.

Use mocks to isolate the service from external network dependencies.

**Exercise: Test a custom hook**

Implement a `useCounter` or `useDebounce` hook and verify its behavior using `renderHook()`.

**Exercise: Measure coverage**

Run Vitest with coverage enabled.

Identify uncovered branches and add meaningful test cases.

# 🗁 Key Takeaways

* Unit testing verifies small, isolated pieces of application logic.
* Vitest and Jest are common JavaScript and TypeScript testing tools.
* Assertions compare actual results with expected behavior.
* Arrange, Act, Assert provides a consistent test structure.
* Pure functions are especially easy to test.
* Edge cases and error conditions are important testing targets.
* Mocks, spies, and stubs help control dependencies.
* Reducers, utilities, and custom hooks are excellent unit-testing candidates.
* Coverage helps identify untested code but does not guarantee correctness.
* Good unit tests are isolated, deterministic, readable, and maintainable.
