# Test Pyramid

The Test Pyramid is a software testing strategy that describes how to distribute automated tests across different testing levels.

It encourages developers to maintain a large foundation of fast, isolated tests, a smaller collection of integration tests, and a relatively small number of end-to-end tests.

The goal is to achieve reliable test coverage while balancing execution speed, maintenance cost, complexity, and confidence.

The concept is commonly associated with Mike Cohn's *Succeeding with Agile*.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain the Test Pyramid and its purpose.
* Understand the different testing layers.
* Distinguish unit, integration, and end-to-end tests.
* Understand test execution speed and maintenance costs.
* Identify common Test Pyramid anti-patterns.
* Design a balanced testing strategy.
* Apply the Test Pyramid to backend and frontend applications.
* Understand alternative testing models.

# 🗁 Understanding the Test Pyramid

The traditional Test Pyramid contains three major layers:

* Unit tests at the bottom.
* Integration tests in the middle.
* End-to-end tests at the top.

The bottom layer is generally the largest because unit tests are fast, inexpensive, and easy to execute frequently.

The top layer is generally smaller because end-to-end tests involve more components and are usually slower and more expensive to maintain.

### 🖆 Traditional Test Pyramid

```mermaid
flowchart TB
    E2E["End-to-End Tests<br/>Few, Slow, High-Level"]
    INT["Integration Tests<br/>Moderate Number"]
    UNIT["Unit Tests<br/>Many, Fast, Isolated"]

    E2E --> INT
    INT --> UNIT

    style E2E fill:#f3c6c6,stroke:#b45353,color:#222
    style INT fill:#f8dfad,stroke:#b7791f,color:#222
    style UNIT fill:#c7e8ce,stroke:#39834c,color:#222
```

### 🖆 Why the Pyramid Shape?

The pyramid represents a recommended distribution rather than a mandatory numerical ratio.

A typical strategy emphasizes:

* Many unit tests for individual functions and components.
* A moderate number of integration tests for important interactions.
* A smaller number of end-to-end tests for critical user journeys.

This distribution provides broad feedback without making the test suite unnecessarily slow or fragile.

# 🗁 Unit Testing Layer

Unit tests form the foundation of the Test Pyramid.

They verify small units of application logic independently.

A unit may be:

* A function.
* A class.
* A method.
* A validation rule.
* A calculation.
* A small component.

### 🖆 Characteristics of Unit Tests

* Fast execution.
* Narrow scope.
* Isolated behavior.
* Deterministic results.
* Simple test data.
* Easy failure diagnosis.
* Minimal external dependencies.

### 🖆 Unit Testing Example

Consider a price calculation function.

```javascript
export function calculateTotal(price, quantity) {
  if (price < 0 || quantity < 0) {
    throw new Error("Invalid input");
  }

  return price * quantity;
}
```

Test:

```javascript
import test from "node:test";
import assert from "node:assert/strict";
import { calculateTotal } from "./calculate-total.js";

test("calculates the total price", () => {
  assert.equal(calculateTotal(100, 3), 300);
});

test("returns zero for zero quantity", () => {
  assert.equal(calculateTotal(100, 0), 0);
});

test("rejects negative price", () => {
  assert.throws(
    () => calculateTotal(-100, 2),
    /Invalid input/
  );
});
```

### 🖆 What Should Be Unit Tested?

Prioritize:

* Business rules.
* Calculations.
* Data transformations.
* Validation functions.
* Conditional logic.
* Utility functions.
* Domain model behavior.
* Error handling.

### 🖆 Benefits of Unit Tests

**Fast feedback**

Developers can run unit tests frequently during implementation.

**Precise failure diagnosis**

A failing test usually points to a small area of code.

**Safer refactoring**

Unit tests help detect unexpected changes in isolated behavior.

**Documentation**

Well-written tests demonstrate how individual units are expected to behave.

# 🗁 Integration Testing Layer

Integration tests verify that multiple components work correctly together.

They focus on boundaries and interactions that isolated unit tests cannot fully verify.

### 🖆 Common Integration Points

* Application service and database.
* API controller and service.
* Service and message broker.
* Authentication module and identity provider.
* Backend application and external API.
* Repository and database driver.
* Cache and application service.

### 🖆 Integration Testing Example

Consider an application service that stores users in a database.

```javascript
export class UserService {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }

  async register(input) {
    if (!input.email) {
      throw new Error("Email is required");
    }

    return this.userRepository.create(input);
  }
}
```

A unit test could replace the repository with a test double.

An integration test should verify that the service and repository interact correctly with a real test database.

Conceptual example:

```javascript
import test from "node:test";
import assert from "node:assert/strict";
import { UserService } from "./user-service.js";

test("registers a user in the test database", async () => {
  const userRepository = createTestUserRepository();
  const service = new UserService(userRepository);

  const user = await service.register({
    email: "alice@example.com"
  });

  assert.equal(user.email, "alice@example.com");

  const savedUser = await userRepository.findById(user.id);

  assert.equal(savedUser.email, "alice@example.com");
});
```

`createTestUserRepository()` represents project-specific test setup that connects to an isolated test database.

### 🖆 What Should Be Integration Tested?

Prioritize:

* Database queries and persistence.
* Transaction handling.
* API request and response boundaries.
* Authentication integration.
* Serialization and deserialization.
* Message publishing and consumption.
* Cache interactions.
* Important external service contracts.

### 🖆 Benefits of Integration Tests

* Detect incorrect component interactions.
* Verify persistence behavior.
* Identify configuration problems.
* Validate data transformations across boundaries.
* Detect integration contract mismatches.

### 🖆 Limitations

Integration tests generally require more setup than unit tests.

They may involve:

* Database initialization.
* Container startup.
* Network configuration.
* Test data management.
* External dependency simulation.

Their execution time and maintenance cost are therefore usually higher.

# 🗁 End-to-End Testing Layer

End-to-end (E2E) tests verify complete application workflows from the perspective of an external user or system.

They validate whether the major application components work together correctly.

### 🖆 Characteristics of E2E Tests

* Broad application coverage.
* Realistic user interactions.
* Multiple integrated components.
* More complex setup.
* Slower execution.
* Higher maintenance cost.
* Greater exposure to environment-related failures.

### 🖆 E2E Testing Example

Consider an e-commerce checkout workflow.

```mermaid
flowchart TD
    A[Open Application] --> B[Login]
    B --> C[Browse Products]
    C --> D[Add Product to Cart]
    D --> E[Enter Shipping Details]
    E --> F[Submit Payment]
    F --> G[Order Confirmation]
```

An E2E test verifies that the complete workflow produces the expected outcome.

Example using Playwright:

```javascript
import { test, expect } from "@playwright/test";

test("customer completes checkout", async ({ page }) => {
  await page.goto("http://localhost:3000");

  await page.getByLabel("Email").fill("alice@example.com");
  await page.getByLabel("Password").fill("TestPassword123");

  await page.getByRole("button", { name: "Login" }).click();

  await expect(page.getByText("Dashboard")).toBeVisible();

  await page.getByRole("link", { name: "Products" }).click();

  await page.getByRole("button", {
    name: "Add to cart"
  }).first().click();

  await page.getByRole("link", { name: "Cart" }).click();

  await page.getByRole("button", {
    name: "Checkout"
  }).click();

  await expect(
    page.getByText("Order confirmed")
  ).toBeVisible();
});
```

The example assumes the application provides the corresponding accessible labels and elements.

### 🖆 What Should Be E2E Tested?

Prioritize critical workflows:

* User registration.
* Login and logout.
* Password recovery.
* Product purchasing.
* Payment confirmation.
* Order management.
* Important administrative workflows.

Do not duplicate every possible unit-level condition in E2E tests.

# 🗁 Comparing the Testing Layers

| Characteristic | Unit | Integration | End-to-End |
|---|---|---|---|
| Scope | Small unit | Multiple components | Complete workflow |
| Execution speed | Very fast | Moderate | Usually slow |
| Isolation | High | Moderate | Low |
| Dependencies | Usually minimal | Real or controlled dependencies | Multiple integrated services |
| Failure diagnosis | Usually easy | Moderate | Often harder |
| Maintenance cost | Low | Moderate | High |
| Main purpose | Verify logic | Verify interactions | Verify user workflows |

### 🖆 Testing Pyramid Distribution

There is no universal percentage that applies to every project.

A team might use the following illustrative distribution:

<text color="secondary" size="xs" weight="medium">ILLUSTRATIVE TEST DISTRIBUTION</text>

<box border radius="lg" padding={3} gap={3}>
  <box gap={1}>
    <row align="center" justify="between">
      **Unit tests**
      <title size="xl" color="success" tabularNums>70%</title>
    </row>
    <box background="surface-tertiary" height="12px" radius="full" clip>
      <box background="#26965D" width="70%" height="12px" radius="full"/>
    </box>
    <text color="secondary" size="xs">Fast, isolated logic verification</text>
  </box>
  <box gap={1}>
    <row align="center" justify="between">
      **Integration tests**
      <title size="xl" color="warning" tabularNums>20%</title>
    </row>
    <box background="surface-tertiary" height="12px" radius="full" clip>
      <box background="#D69A32" width="20%" height="12px" radius="full"/>
    </box>
    <text color="secondary" size="xs">Component and service interactions</text>
  </box>
  <box gap={1}>
    <row align="center" justify="between">
      **End-to-end tests**
      <title size="xl" color="info" tabularNums>10%</title>
    </row>
    <box background="surface-tertiary" height="12px" radius="full" clip>
      <box background="#3986C8" width="10%" height="12px" radius="full"/>
    </box>
    <text color="secondary" size="xs">Critical complete workflows</text>
  </box>
</box>

These percentages are a planning example, not a testing standard. Actual distribution should reflect system architecture, risk, and testing costs.

# 🗁 The Testing Ice Cream Cone

The Testing Ice Cream Cone is an anti-pattern in which a project relies heavily on end-to-end tests while having relatively few unit and integration tests.

### 🖆 Ice Cream Cone Structure

```mermaid
flowchart TD
    E2E["Many End-to-End Tests"]
    INT["Few Integration Tests"]
    UNIT["Very Few Unit Tests"]

    UNIT --> INT
    INT --> E2E

    style E2E fill:#f3c6c6,stroke:#b45353,color:#222
    style INT fill:#f8dfad,stroke:#b7791f,color:#222
    style UNIT fill:#c7e8ce,stroke:#39834c,color:#222
```

### 🖆 Why It Becomes a Problem

A test suite dominated by E2E tests may experience:

* Slow feedback cycles.
* Expensive execution infrastructure.
* Difficult failure diagnosis.
* Fragile tests.
* High maintenance effort.
* Frequent environment-related failures.

For example, a small calculation defect may cause a complete checkout workflow to fail.

A unit test would usually identify the calculation problem much faster.

### 🖆 How to Improve It

* Identify business logic currently tested only through E2E tests.
* Add focused unit tests.
* Add integration tests for important boundaries.
* Keep E2E tests for critical user journeys.
* Remove redundant tests only after preserving equivalent meaningful coverage.

# 🗁 The Testing Trophy

The Testing Trophy is an alternative testing model popularized by Kent C. Dodds.

It emphasizes integration testing for applications where component interactions and user-facing behavior are especially important.

Its commonly described layers are:

* Static analysis.
* Unit tests.
* Integration tests.
* End-to-end tests.

### 🖆 Testing Trophy Structure

```mermaid
flowchart TD
    E2E["End-to-End"]
    INT["Integration"]
    UNIT["Unit"]
    STATIC["Static Analysis"]

    E2E --> INT
    INT --> UNIT
    UNIT --> STATIC
```

The trophy encourages developers to test application behavior through meaningful integration boundaries rather than relying exclusively on isolated implementation details.

### 🖆 Static Analysis Layer

Static analysis checks code without executing the application's normal runtime behavior.

Examples:

* TypeScript type checking.
* ESLint.
* Formatting checks.
* Static security analysis.
* Dependency analysis.

These checks can detect problems before runtime tests execute.

### 🖆 When the Testing Trophy Is Useful

It is particularly relevant to frontend applications where many important defects occur through interactions among:

* UI components.
* State management.
* Routing.
* API clients.
* Browser behavior.

The trophy is not a universal replacement for the Test Pyramid. Both models provide useful guidance, and teams should adapt their strategy to their systems.

# 🗁 Testing Pyramid for Backend Applications

Backend applications commonly contain domain logic, application services, repositories, databases, queues, and external APIs.

A balanced testing strategy verifies each important boundary.

### 🖆 Example Backend Architecture

```mermaid
flowchart TD
    A[HTTP Controller] --> B[Application Service]
    B --> C[Domain Logic]
    B --> D[Repository]
    D --> E[(Database)]
    B --> F[External API]
```

### 🖆 Recommended Backend Test Distribution

**Unit tests**

Test:

* Domain rules.
* Calculations.
* Validation.
* Business decisions.
* Data transformations.

**Integration tests**

Test:

* Repository queries.
* Database transactions.
* HTTP middleware.
* Message queues.
* Application service integration.

**E2E tests**

Test:

* Complete API workflows.
* Authentication and authorization flows.
* Important business operations.
* Critical user-facing processes.

# 🗁 Testing Pyramid for Frontend Applications

Frontend testing should verify component behavior, user interactions, state changes, and complete workflows.

### 🖆 Frontend Testing Layers

**Unit tests**

Test:

* Utility functions.
* Formatting logic.
* Validation functions.
* Reducers.
* Independent business rules.

**Component and integration tests**

Test:

* Component rendering.
* User interactions.
* Form submission.
* Component state changes.
* API response handling.
* Navigation behavior.

**E2E tests**

Test:

* Login workflows.
* Registration workflows.
* Checkout.
* Important navigation paths.
* Complete user journeys.

### 🖆 Example Frontend Test Strategy

```mermaid
flowchart TD
    A[Frontend Application] --> B[Utility Unit Tests]
    A --> C[Component Tests]
    A --> D[Page and Feature Integration Tests]
    A --> E[Critical E2E Workflows]
```

# 🗁 Choosing the Right Testing Layer

Not every behavior needs to be tested at every level.

Choose the narrowest test level that can reliably verify the behavior.

### 🖆 Decision Guide

| Requirement | Recommended level |
|---|---|
| Price calculation | Unit |
| Email validation function | Unit |
| Repository query | Integration |
| Database transaction | Integration |
| API middleware integration | Integration |
| Complete registration workflow | E2E |
| Full checkout process | E2E |
| Type correctness | Static analysis |
| Important business state transitions | Unit and integration |

### 🖆 Example: User Registration

Consider a registration workflow involving:

* Input validation.
* Password hashing.
* User persistence.
* Email verification.
* Authentication.

A balanced strategy might include:

| Behavior | Testing level |
|---|---|
| Email validation | Unit |
| Password policy | Unit |
| Password hashing integration | Integration |
| User repository persistence | Integration |
| Email service contract | Integration |
| Complete registration journey | E2E |

This avoids testing every individual condition through the slowest testing layer.

# 🗁 Common Test Pyramid Mistakes

### 🖆 Too Many E2E Tests

Testing every small condition through the browser makes the suite slow and difficult to maintain.

Use E2E tests for important user journeys.

### 🖆 Too Many Mocked Dependencies

Mocking every dependency can make unit tests pass even when real integrations are broken.

Use integration tests to verify important interactions with real infrastructure or appropriately controlled environments.

### 🖆 Testing Implementation Details

Tests that depend heavily on private implementation details become fragile during refactoring.

Prefer verifying externally observable behavior.

### 🖆 Ignoring Critical Business Rules

A large number of trivial unit tests does not replace tests for important business behavior.

Prioritize tests according to business impact and risk.

### 🖆 Treating Percentages as Mandatory

The Test Pyramid does not prescribe a fixed distribution.

The architecture and operational requirements of each application should determine the actual test strategy.

### 🖆 Ignoring Test Execution Time

Slow test suites reduce developer feedback frequency.

Measure test execution time and identify opportunities to improve isolation, parallelization, and test scope.

# 🗁 Building a Practical Test Pyramid

Follow these steps when introducing a testing strategy into a project.

### 🖆 Step 1: Identify Critical Business Workflows

List the operations that must work reliably.

Example:

* Authentication.
* Account management.
* Order creation.
* Payment processing.
* Data persistence.

### 🖆 Step 2: Identify Isolated Business Logic

Find functions and domain rules that can be tested independently.

Write unit tests for them.

### 🖆 Step 3: Identify Integration Boundaries

List the places where application components communicate.

Examples:

* Database.
* External APIs.
* Message brokers.
* Caches.

Write integration tests for important interactions.

### 🖆 Step 4: Select Critical End-to-End Workflows

Choose the smallest set of complete workflows that provides meaningful confidence in the application.

### 🖆 Step 5: Integrate Tests into CI

Automate repeatable tests so every important code change receives consistent verification.

### 🖆 Step 6: Measure and Improve

Review:

* Test execution duration.
* Failure frequency.
* Flaky test frequency.
* Defect escape rate.
* Coverage of critical business behavior.
* Maintenance cost.

Use the results to improve the strategy over time.

# 🗁 Practical Exercises

### 🖆 Exercise: Classify Test Cases

Consider an e-commerce application.

Classify each test as unit, integration, or E2E:

1. Calculate product discount.
2. Save an order in PostgreSQL.
3. Verify the complete checkout workflow.
4. Validate an email address.
5. Verify that an order service updates inventory.
6. Login and purchase a product through the browser.
7. Verify a repository query.
8. Calculate shipping charges.

### 🖆 Exercise: Design a Test Pyramid

Create a test strategy for a task management application.

Requirements:

* User registration.
* User login.
* Create tasks.
* Update tasks.
* Delete tasks.
* Assign tasks.
* Search tasks.

Tasks:

1. Identify unit test candidates.
2. Identify integration test candidates.
3. Identify critical E2E workflows.
4. Select suitable testing tools.
5. Design a CI execution strategy.

### 🖆 Exercise: Improve an Ice Cream Cone

Assume a project has:

* 100 E2E tests.
* 5 integration tests.
* 3 unit tests.

Tasks:

1. Identify business logic tested only through E2E tests.
2. Convert appropriate checks into unit tests.
3. Add integration tests for database and API boundaries.
4. Retain essential E2E workflows.
5. Compare execution time before and after the changes.

### 🖆 Exercise: Backend Testing Strategy

Design a testing strategy for a payment service.

Include:

* Payment validation.
* Amount calculations.
* Payment persistence.
* Provider integration.
* Retry behavior.
* Idempotency.
* Complete payment workflow.

Identify which behaviors belong at each testing layer.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the Test Pyramid?
2. Why are unit tests placed at the bottom?
3. What is the main purpose of integration testing?
4. What does an E2E test verify?
5. Why should E2E tests generally be fewer than unit tests?
6. What is the Testing Ice Cream Cone?
7. What is the Testing Trophy?
8. What is the purpose of static analysis?
9. Should every feature be tested at all three testing levels?
10. Why can excessive mocking be problematic?
11. Which testing layer is appropriate for database transaction behavior?
12. Which testing layer is appropriate for a pure calculation?
13. What makes a good E2E test?
14. Why should test execution time be monitored?
15. Is the 70/20/10 distribution mandatory?

### 🖆 Answers

1. A testing strategy that organizes automated tests into unit, integration, and end-to-end layers.
2. Unit tests are generally fast, inexpensive, isolated, and easy to diagnose.
3. It verifies that multiple components interact correctly.
4. It verifies a complete application workflow.
5. They are usually slower, more complex, and more expensive to maintain.
6. An anti-pattern where most tests are E2E tests and very few are unit or integration tests.
7. An alternative testing model emphasizing static analysis and substantial integration testing.
8. It detects potential problems without executing normal application workflows.
9. No. Choose the narrowest appropriate test level for each behavior.
10. Mocking can hide defects in real component interactions.
11. Integration testing.
12. Unit testing.
13. It verifies a critical, realistic workflow from an external user's perspective.
14. Slow tests reduce feedback frequency and increase development costs.
15. No. It is an illustrative distribution, not a mandatory standard.

# 🗁 Key Takeaways

* The Test Pyramid organizes testing into unit, integration, and end-to-end layers.
* Unit tests provide a fast foundation for verifying isolated behavior.
* Integration tests verify communication and interaction between components.
* E2E tests verify complete application workflows.
* A balanced strategy improves feedback speed and confidence.
* The Testing Ice Cream Cone represents an overreliance on E2E testing.
* The Testing Trophy emphasizes integration testing and static analysis.
* Backend and frontend applications may require different test distributions.
* Choose the narrowest test level that reliably verifies a behavior.
* Test distribution should be guided by architecture, risk, and maintenance cost rather than fixed percentages.
