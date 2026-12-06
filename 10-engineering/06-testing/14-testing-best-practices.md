# Testing Best Practices

Software testing best practices are principles and techniques that help teams build reliable, maintainable, efficient, and trustworthy automated test suites.

Writing tests is not simply about increasing test coverage or making every test pass. Effective testing verifies meaningful behavior, detects defects early, protects existing functionality, and provides fast feedback during development.

A well-designed test suite should be:

* Reliable and deterministic.
* Easy to understand.
* Fast enough to run frequently.
* Independent and repeatable.
* Focused on observable behavior.
* Maintainable as the application evolves.
* Integrated into the development workflow.

# 🗁 Testing Principles

### 🖆 Test Behavior, Not Implementation

Tests should verify what a component does rather than how its internal code is structured.

Consider a payment service.

Prefer testing the observable result:

```typescript
expect(await paymentService.pay(order)).toBe("successful");
```

Avoid coupling the test to unnecessary implementation details:

```typescript
expect(paymentService.internalValidationMethod)
  .toHaveBeenCalled();
```

Testing implementation details makes tests fragile when internal code changes without changing the public behavior.

### 🖆 Follow the Arrange-Act-Assert Pattern

Arrange-Act-Assert (AAA) organizes tests into three logical sections.

* Arrange: Prepare the test data and dependencies.
* Act: Execute the behavior being tested.
* Assert: Verify the expected result.

Example:

```typescript
import { expect, it } from "vitest";

it("calculates the total price", () => {
  // Arrange
  const price = 100;
  const quantity = 3;

  // Act
  const total = price * quantity;

  // Assert
  expect(total).toBe(300);
});
```

This structure improves readability and makes failures easier to diagnose.

### 🖆 Keep Tests Independent

A test should not depend on another test executing first.

Each test should establish its own required state and clean up resources when necessary.

Avoid shared mutable state that can cause order-dependent failures.

### 🖆 Make Tests Deterministic

A deterministic test produces the same result when executed repeatedly under the same controlled conditions.

Avoid uncontrolled dependencies on:

* Current system time.
* Random values.
* External network services.
* Shared databases.
* Execution order.
* Uncontrolled environment variables.
* Concurrent modifications.

Use fixed inputs, controlled clocks, deterministic fixtures, and isolated test environments.

### 🖆 Test One Behavior at a Time

A test should have one primary reason to fail.

A test can contain multiple assertions when they verify related outcomes of the same behavior.

However, combining unrelated scenarios makes failures harder to understand.

# 🗁 Choosing the Right Test Level

Different testing levels provide different types of confidence.

### 🖆 Unit Tests

Unit tests verify small units of application logic in isolation or with controlled dependencies.

Examples:

* Discount calculations.
* Input validation.
* String transformations.
* Domain rules.
* Utility functions.

Characteristics:

* Fast execution.
* Focused assertions.
* Minimal infrastructure.
* Easy failure diagnosis.

### 🖆 Integration Tests

Integration tests verify that multiple components work together correctly.

Examples:

* Application service with a database.
* API endpoint with authentication middleware.
* Repository with an actual database engine.
* Message producer and consumer integration.

Integration tests detect defects that isolated unit tests cannot reveal.

### 🖆 System Tests

System tests verify the behavior of a complete application or major subsystem against its requirements.

They commonly examine workflows, system boundaries, and interactions between multiple components.

### 🖆 End-to-End Tests

End-to-end tests verify complete user journeys through the system.

Examples:

* Registering an account.
* Logging in.
* Creating an order.
* Completing payment.
* Receiving an order confirmation.

They provide valuable confidence but are generally slower and more expensive to maintain than unit tests.

### 🖆 Select Tests According to Risk

Not every feature requires the same test distribution.

A critical payment workflow may need unit, integration, and end-to-end tests.

A simple formatting utility may require only focused unit tests.

Choose test levels according to:

* Business impact.
* Failure probability.
* Complexity.
* Dependency boundaries.
* Security requirements.
* Cost of detecting a defect after release.

# 🗁 Test Naming and Organization

### 🖆 Use Descriptive Test Names

A test name should communicate the scenario and expected behavior.

Prefer:

```typescript
it("rejects a negative order total", () => {
  // Test implementation
});
```

Avoid:

```typescript
it("test 1", () => {
  // Test implementation
});
```

Descriptive names make test reports useful even when the implementation is not immediately visible.

### 🖆 Organize Tests Around Features

A practical project structure:

```text
src/
  modules/
    users/
      user.service.ts
      user.repository.ts
      user.service.test.ts

    orders/
      order.service.ts
      order.repository.ts
      order.service.test.ts

tests/
  integration/
    users/
    orders/

  e2e/
    authentication/
    checkout/
```

Keep unit tests close to their implementation when that convention suits the project. Place broader integration and end-to-end tests in dedicated directories.

Consistency matters more than one universally correct folder structure.

### 🖆 Group Related Tests

Use descriptive test suites to organize related behavior.

```typescript
import { describe, expect, it } from "vitest";

describe("OrderService", () => {
  describe("createOrder", () => {
    it("creates an order with valid items", () => {
      // Test implementation
    });

    it("rejects an empty order", () => {
      // Test implementation
    });
  });

  describe("cancelOrder", () => {
    it("cancels an eligible order", () => {
      // Test implementation
    });
  });
});
```

# 🗁 Test Data Management

Test data should be predictable, meaningful, and isolated.

### 🖆 Use Representative Test Data

Use data that reflects realistic application behavior.

For example:

```typescript
const user = {
  id: "user-1001",
  name: "Test User",
  email: "test@example.com",
  active: true,
};
```

Avoid meaningless values such as unexplained numbers or arbitrary strings.

### 🖆 Use Factories for Repeated Data

A factory creates test objects with sensible defaults.

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  active: boolean;
}

function createUser(overrides: Partial<User> = {}): User {
  return {
    id: "user-1001",
    name: "Test User",
    email: "test@example.com",
    active: true,
    ...overrides,
  };
}

const activeUser = createUser();

const inactiveUser = createUser({
  id: "user-1002",
  active: false,
});
```

Factories reduce duplication and make individual test requirements explicit.

### 🖆 Avoid Shared Mutable Test Data

A test should not accidentally modify data used by another test.

Create fresh objects for each test or use controlled setup and cleanup.

### 🖆 Use Safe Test Environments

Tests should use dedicated test databases, isolated services, or disposable environments.

Never allow automated tests to modify production data.

# 🗁 Assertions and Test Quality

### 🖆 Use Specific Assertions

Prefer assertions that clearly express the expected outcome.

```typescript
expect(order.status).toBe("paid");
expect(order.total).toBe(250);
```

Avoid assertions that provide little confidence:

```typescript
expect(order).toBeTruthy();
```

The broader assertion might pass even when important fields are incorrect.

### 🖆 Test Boundary Conditions

Many defects occur at boundaries.

For a function that accepts values between 1 and 100, test:

| Input | Expected Behavior |
|---:|---|
| 0 | Reject |
| 1 | Accept |
| 50 | Accept |
| 100 | Accept |
| 101 | Reject |

Also consider:

* Empty strings.
* Null and undefined.
* Zero values.
* Negative values.
* Very large values.
* Decimal values.
* Invalid formats.
* Missing properties.

### 🖆 Test Error Behavior

Test how the application responds to invalid input and unexpected conditions.

```typescript
import { expect, it } from "vitest";

function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Division by zero");
  }

  return a / b;
}

it("throws when the divisor is zero", () => {
  expect(() => divide(10, 0))
    .toThrow("Division by zero");
});
```

Error behavior is part of the application's contract.

### 🖆 Avoid Redundant Assertions

Every assertion should contribute meaningful confidence.

Repeatedly asserting the same property without testing additional behavior increases maintenance without improving coverage meaningfully.

# 🗁 Managing Dependencies in Tests

### 🖆 Prefer Dependency Injection

Dependency injection allows tests to provide controlled dependencies.

```typescript
interface EmailService {
  send(to: string, subject: string): Promise<void>;
}

class NotificationService {
  constructor(private readonly emailService: EmailService) {}

  async notifyUser(email: string): Promise<void> {
    await this.emailService.send(
      email,
      "Account notification"
    );
  }
}
```

A test can supply a fake or mock email service without connecting to a real email provider.

### 🖆 Mock External Boundaries

Mocks are useful for dependencies such as:

* Payment providers.
* Email services.
* External APIs.
* Message brokers.
* Cloud storage.
* Third-party authentication services.

However, do not mock every internal function.

Use real implementations for simple, fast, deterministic dependencies when doing so makes the test clearer.

### 🖆 Verify Important Integration Contracts

Mocked tests cannot prove that an actual external service or database behaves as expected.

Use integration tests or contract tests to verify important boundaries.

For example, a repository mock cannot establish that a database query is valid for the actual database engine.

# 🗁 Asynchronous Testing

Modern applications frequently use promises, asynchronous APIs, and background operations.

Tests must correctly wait for asynchronous behavior to complete.

### 🖆 Await Promises

```typescript
import { expect, it } from "vitest";

async function fetchUserName(): Promise<string> {
  return "Test User";
}

it("returns the user name", async () => {
  const name = await fetchUserName();

  expect(name).toBe("Test User");
});
```

Without `await` or an equivalent returned promise, a test runner may finish the test before the assertion executes.

### 🖆 Test Rejections

```typescript
it("rejects when a user cannot be found", async () => {
  await expect(Promise.reject(new Error("User not found")))
    .rejects.toThrow("User not found");
});
```

### 🖆 Control Timers

Use fake timers when testing scheduled operations, retries, expiration, or delayed execution.

```typescript
import { afterEach, expect, it, vi } from "vitest";

afterEach(() => {
  vi.useRealTimers();
});

it("executes a delayed callback", () => {
  vi.useFakeTimers();

  const callback = vi.fn();

  setTimeout(callback, 1000);

  expect(callback).not.toHaveBeenCalled();

  vi.advanceTimersByTime(1000);

  expect(callback).toHaveBeenCalledOnce();
});
```

Always restore fake timers after the test to prevent interference with other tests.

# 🗁 Database Testing Best Practices

Database tests should verify real persistence behavior where necessary.

### 🖆 Use a Dedicated Test Database

Configure a separate database for automated testing.

Possible approaches include:

* A temporary database.
* A disposable database container.
* An isolated database schema.
* A transactional test environment.

### 🖆 Reset Test State

Tests should not depend on records left behind by earlier executions.

Common strategies include:

* Transaction rollback.
* Database truncation.
* Fresh database creation.
* Test-specific records.
* Controlled cleanup procedures.

Choose a strategy compatible with the application's transaction and connection architecture.

### 🖆 Test Constraints and Relationships

Verify important database behavior:

* Primary-key uniqueness.
* Foreign-key relationships.
* Required fields.
* Unique constraints.
* Transaction rollback.
* Query filtering.
* Pagination.
* Index-dependent performance where relevant.

### 🖆 Test Migrations

Verify that database migrations can be applied successfully and, where required, rolled back safely.

A successful unit test suite does not guarantee that database migrations will work in a production-like environment.

# 🗁 API Testing Best Practices

API tests should verify the externally visible contract.

### 🖆 Test HTTP Status Codes

Examples:

* `200 OK`: Successful request.
* `201 Created`: Resource created.
* `204 No Content`: Successful operation without a response body.
* `400 Bad Request`: Invalid request.
* `401 Unauthorized`: Authentication required or invalid.
* `403 Forbidden`: Access denied.
* `404 Not Found`: Resource not found.
* `409 Conflict`: Request conflicts with current resource state.
* `422 Unprocessable Content`: Request content fails semantic validation.
* `500 Internal Server Error`: Unexpected server failure.

The exact status code should follow the API contract.

### 🖆 Test Response Bodies

Verify:

* Required fields.
* Data types.
* Expected values.
* Error structures.
* Pagination metadata.
* Resource identifiers.

### 🖆 Test Authentication and Authorization

Verify that:

* Unauthenticated users cannot access protected resources.
* Authenticated users can access permitted resources.
* Users cannot access another user's private data.
* Administrative operations require appropriate permissions.
* Expired or invalid credentials are rejected.

### 🖆 Test Validation and Edge Cases

Include:

* Missing required fields.
* Invalid data types.
* Malformed JSON.
* Invalid query parameters.
* Oversized payloads.
* Unsupported methods.
* Invalid resource identifiers.

# 🗁 Frontend Testing Best Practices

Frontend tests should focus on user-visible behavior.

### 🖆 Test User Interactions

Examples:

* Clicking buttons.
* Submitting forms.
* Selecting options.
* Navigating between views.
* Displaying validation messages.
* Handling loading and error states.

### 🖆 Prefer Accessible Queries

When testing user interfaces, prefer queries based on accessible roles and labels.

For example, with Testing Library:

```typescript
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";
import LoginForm from "./LoginForm";

it("submits the login form", async () => {
  const user = userEvent.setup();

  render(<LoginForm />);

  await user.type(
    screen.getByRole("textbox", { name: /email/i }),
    "test@example.com"
  );

  await user.type(
    screen.getByLabelText(/password/i),
    "password123"
  );

  await user.click(
    screen.getByRole("button", { name: /sign in/i })
  );

  expect(
    await screen.findByText(/welcome/i)
  ).toBeInTheDocument();
});
```

This example assumes the application renders a corresponding accessible form and that the test environment includes the required Testing Library packages and DOM matchers.

### 🖆 Test Loading, Empty, and Error States

Do not test only the successful rendering state.

Also verify:

* Loading indicators.
* Empty lists.
* Failed requests.
* Disabled controls.
* Validation errors.
* Retry behavior.

### 🖆 Avoid Excessive Snapshot Testing

Snapshots can help detect broad structural changes, but large snapshots are often difficult to review and may be updated without understanding the actual change.

Prefer focused assertions for important behavior.

# 🗁 Test Coverage and Quality Metrics

Coverage metrics help identify parts of the application that may lack tests.

### 🖆 Line Coverage

Measures how many executable lines were executed by tests.

### 🖆 Branch Coverage

Measures whether different decision branches were executed.

### 🖆 Function Coverage

Measures how many functions were invoked.

### 🖆 Statement Coverage

Measures how many executable statements were executed.

### 🖆 Coverage Is Not Test Quality

Consider this function:

```typescript
function isAdult(age: number): boolean {
  return age >= 18;
}
```

A test that executes the function with `20` may provide full line coverage, but it does not verify the important boundary at `18` or rejection at `17`.

A stronger suite tests:

```typescript
expect(isAdult(17)).toBe(false);
expect(isAdult(18)).toBe(true);
expect(isAdult(19)).toBe(true);
```

Use coverage reports to guide investigation, not as the only measure of quality.

# 🗁 Continuous Integration and Testing

Automated tests should run consistently in the development workflow.

### 🖆 CI Testing Workflow

```mermaid id="8pt3kd"
flowchart TD
    A["Developer creates commit"] --> B["Push changes"]
    B --> C["CI pipeline starts"]
    C --> D["Install dependencies"]
    D --> E["Run static analysis"]
    E --> F["Run unit tests"]
    F --> G["Run integration tests"]
    G --> H["Build application"]
    H --> I["Run selected acceptance tests"]
    I --> J{"All required checks pass?"}
    J -->|Yes| K["Allow merge"]
    J -->|No| L["Report failure"]
    L --> M["Fix defects"]
    M --> A
```

### 🖆 Recommended CI Checks

A typical pipeline may include:

* Formatting verification.
* Linting.
* Type checking.
* Unit tests.
* Integration tests.
* Build verification.
* Security and dependency checks.
* Selected end-to-end tests.

The exact pipeline depends on project size, architecture, and release requirements.

### 🖆 Fail Fast

Run inexpensive checks before expensive ones.

For example:

1. Formatting and linting.
2. Type checking.
3. Unit tests.
4. Integration tests.
5. End-to-end tests.

This helps developers receive feedback sooner.

# 🗁 Test Performance and Reliability

### 🖆 Keep Fast Tests Fast

Fast tests encourage frequent execution.

Improve performance by:

* Avoiding unnecessary infrastructure.
* Limiting expensive setup.
* Reusing immutable fixtures.
* Parallelizing independent tests.
* Reducing unnecessary network calls.
* Using focused test commands during development.

### 🖆 Investigate Flaky Tests

A flaky test sometimes passes and sometimes fails without a relevant code change.

Common causes include:

* Timing assumptions.
* Race conditions.
* Shared mutable state.
* Network instability.
* Resource contention.
* Uncontrolled randomness.
* Incorrect asynchronous handling.

Do not treat retries as a permanent fix. Identify and remove the underlying nondeterminism.

### 🖆 Use Timeouts Carefully

Timeouts can detect tests that hang indefinitely.

However, excessively short timeouts create false failures, while excessively long timeouts delay feedback.

Choose timeouts according to the operation and execution environment.

# 🗁 Test Security and Privacy

Test environments should follow appropriate security practices.

* Use synthetic or anonymized data.
* Never place real credentials in test source code.
* Use secret management for test integrations.
* Restrict test environment access.
* Avoid logging sensitive values.
* Verify authorization boundaries.
* Test input validation and access-control behavior.
* Keep test artifacts free of unnecessary personal information.

Security testing should include more than unit tests. Depending on the application, use dedicated security analysis, dependency scanning, and penetration testing.

# 🗁 Code Review Checklist for Tests

Before approving a change, review the test suite.

### 🖆 Correctness

* [ ] Do tests verify meaningful behavior?
* [ ] Are expected results explicit?
* [ ] Are boundary conditions covered?
* [ ] Are error scenarios tested?
* [ ] Are assertions strong enough?

### 🖆 Maintainability

* [ ] Are test names descriptive?
* [ ] Is test setup understandable?
* [ ] Is duplication controlled?
* [ ] Are tests independent?
* [ ] Are implementation details avoided?

### 🖆 Reliability

* [ ] Are tests deterministic?
* [ ] Are asynchronous operations awaited?
* [ ] Are external dependencies controlled?
* [ ] Is test data isolated?
* [ ] Are resources cleaned up?

### 🖆 Integration

* [ ] Are important dependency boundaries tested?
* [ ] Are database interactions verified where necessary?
* [ ] Are API contracts covered?
* [ ] Does the CI pipeline execute the required tests?

# 🗁 Practical Exercise

Review an existing application module and improve its test quality.

### 🖆 Exercise Requirements

Choose a module such as:

* User registration.
* Authentication.
* Shopping cart.
* Order management.
* Payment calculation.
* Product inventory.

Perform the following tasks:

1. Identify its public behavior.
2. Review existing tests.
3. Find missing boundary conditions.
4. Add tests for invalid input.
5. Remove unnecessary implementation-detail assertions.
6. Replace uncontrolled dependencies with suitable test doubles.
7. Add integration tests for important boundaries.
8. Run the complete test suite.
9. Measure coverage and inspect uncovered branches.
10. Add the relevant CI checks.

### 🖆 Expected Deliverables

* A well-organized unit test suite.
* Relevant integration tests.
* Descriptive test names.
* Reliable test fixtures.
* Coverage report.
* CI test execution.
* A short summary of identified and corrected testing weaknesses.

# 🗁 Knowledge Check

### 🖆 Questions

1. What makes a test deterministic?
2. What is the Arrange-Act-Assert pattern?
3. Why should tests be independent?
4. What is the difference between unit and integration testing?
5. Why should tests focus on observable behavior?
6. What are boundary-value tests?
7. Why should asynchronous operations be awaited?
8. What is a flaky test?
9. Does full line coverage guarantee correct software?
10. Why should CI run automated tests?
11. When should mocks be used?
12. Why are real database integration tests sometimes necessary?

### 🖆 Answers

1. A deterministic test produces the same result under the same controlled conditions.
2. It organizes tests into setup, execution, and verification.
3. Independence prevents execution order and shared state from affecting results.
4. Unit tests focus on individual units; integration tests verify interactions between components.
5. Observable behavior keeps tests meaningful and less coupled to implementation changes.
6. Tests that verify values at and around important limits.
7. To ensure the test runner waits for the asynchronous operation and its assertions.
8. A test that inconsistently passes or fails without a relevant code change.
9. No. Coverage measures execution, not the correctness of assertions or completeness of requirements.
10. CI provides consistent automated feedback and helps prevent defective changes from being merged.
11. When dependencies need controlled behavior or represent expensive, unreliable, or external boundaries.
12. Mocks cannot verify actual database queries, constraints, transactions, or persistence behavior.

# 🗁 Key Takeaways

* Effective testing verifies meaningful application behavior.
* Tests should be deterministic, independent, readable, and maintainable.
* Arrange-Act-Assert improves test structure.
* Use the appropriate test level for each risk.
* Cover normal behavior, boundaries, and error conditions.
* Prefer specific assertions over vague checks.
* Use mocks selectively and verify important real integrations.
* Isolate test data and external dependencies.
* Test asynchronous behavior correctly.
* Treat coverage as a diagnostic metric rather than proof of quality.
* Run automated tests through continuous integration.
* Investigate flaky tests instead of relying on retries.
* Include security, privacy, and reliability considerations in test design.
