# Unit Testing

Unit testing is a software testing technique in which individual units of code are tested independently to verify that they behave as expected.

A unit is a small, logically isolated piece of software. Depending on the architecture and testing approach, it may be:

* A function or method.
* A class.
* A module.
* A component.
* A small unit of business behavior.

Unit tests help developers detect defects early, verify business rules, support safe refactoring, and document expected behavior through executable examples.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain unit testing and its purpose.
* Identify appropriate units and boundaries for testing.
* Structure tests using Arrange-Act-Assert.
* Write unit tests with Node.js built-in testing tools.
* Test synchronous and asynchronous behavior.
* Test edge cases, exceptions, and state transitions.
* Isolate tests from shared state and external dependencies.
* Recognize common unit testing mistakes.

# 🗁 What Is a Unit Test?

A unit test verifies a small unit of behavior under controlled conditions.

Consider a function that calculates the total price of an order:

```javascript
export function calculateTotal(price, quantity) {
  return price * quantity;
}
```

A unit test verifies that the function produces the expected result:

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";
import { calculateTotal } from "./calculate-total.js";

test("calculates the total price", () => {
  const result = calculateTotal(100, 3);

  assert.equal(result, 300);
});
```

The test provides known input, executes the unit, and verifies the output.

# 🗁 Characteristics of Good Unit Tests

**Isolation**

A test should focus on the behavior of the unit under examination. Unrelated services, databases, networks, and filesystems should not determine its result.

**Determinism**

The same test conditions should produce the same result. Avoid depending on unpredictable external state.

**Repeatability**

A test should produce consistent results whenever it is executed under the same conditions.

**Fast execution**

Unit tests should generally execute quickly so developers can run them frequently.

**Focused scope**

Each test should verify a clearly identifiable behavior rather than testing an entire application workflow.

**Maintainability**

Tests should be readable, understandable, and straightforward to update when requirements legitimately change.

# 🗁 Unit of Behavior vs. Unit of Code

A unit test does not necessarily need to correspond to one function or one class.

For example, a class may contain several methods that collaborate to implement a single business rule. Testing the rule through the public interface can provide more meaningful verification than testing every private method independently.

Consider:

```javascript
class ShoppingCart {
  #items = [];

  addItem(product, quantity) {
    if (quantity <= 0) {
      throw new Error("Quantity must be positive");
    }

    this.#items.push({ product, quantity });
  }

  getItemCount() {
    return this.#items.reduce(
      (total, item) => total + item.quantity,
      0
    );
  }
}
```

A meaningful unit test can verify the behavior exposed by the class:

```javascript
test("counts quantities of added items", () => {
  const cart = new ShoppingCart();

  cart.addItem("Keyboard", 2);
  cart.addItem("Mouse", 3);

  assert.equal(cart.getItemCount(), 5);
});
```

This test verifies a behavior rather than depending on the internal representation of the cart.

# 🗁 State-Based and Interaction-Based Testing

There are two common approaches to verifying unit behavior.

**State-based testing**

Checks the observable result or state after an operation.

```javascript
test("adds an item to the cart", () => {
  const cart = new ShoppingCart();

  cart.addItem("Keyboard", 2);

  assert.equal(cart.getItemCount(), 2);
});
```

**Interaction-based testing**

Checks whether a unit communicates with a dependency in the expected way.

For example, an order service might be expected to call a payment gateway with a particular amount.

Interaction-based testing often uses test doubles. The next documents cover test doubles and mocking in more detail.

# 🗁 Unit Testing Schools of Thought

Two commonly discussed approaches are classical and London-style unit testing.

**Classical approach**

* Focuses on testing observable behavior.
* Often tests a group of collaborating objects as one unit.
* Uses real collaborators when practical.
* Replaces external or expensive dependencies when necessary.

**London-style approach**

* Focuses on individual objects or units.
* Frequently uses mocks to isolate collaborators.
* Verifies interactions between the unit and its dependencies.

Neither approach is universally superior. Choose the approach that produces understandable, reliable tests for the architecture and behavior being tested.

# 🗁 Anatomy of a Unit Test

A widely used structure is Arrange-Act-Assert (AAA).

**Arrange**

Prepare the input, dependencies, and initial state.

**Act**

Execute the behavior being tested.

**Assert**

Verify the expected result.

```javascript
test("applies a discount to an order", () => {
  // Arrange
  const price = 1000;
  const discountRate = 0.10;

  // Act
  const discountedPrice = price * (1 - discountRate);

  // Assert
  assert.equal(discountedPrice, 900);
});
```

A test should ideally have one clear Act phase and assertions that explain the expected outcome.

Another naming and structuring convention is Given-When-Then:

* Given: the initial conditions.
* When: the action occurs.
* Then: the expected outcome.

Both conventions help make test intent explicit.

# 🗁 Naming Unit Tests

Test names should describe the behavior and expected outcome.

A useful naming pattern is:

```text
should [expected behavior] when [condition]
```

Examples:

```text
should calculate the total when quantity is positive
should reject an order when quantity is zero
should return an empty list when no products exist
should preserve the balance when a withdrawal fails
```

Avoid vague names:

```text
test1
works correctly
check calculation
```

A descriptive test name makes failures easier to understand without requiring developers to inspect the entire test implementation.

# 🗁 Testing Frameworks and Runners

A testing framework or runner discovers tests, executes them, reports results, and often provides additional testing utilities.

Common JavaScript and TypeScript testing tools include:

| Tool | Description |
|---|---|
| Node.js Test Runner | Built-in testing support through `node:test` |
| Jest | Testing framework with assertions, mocks, and snapshots |
| Vitest | Fast testing framework designed for modern JavaScript projects |
| Mocha | Flexible JavaScript test framework |
| Jasmine | Behavior-driven testing framework |
| Testing Library | Utilities for testing user-facing UI behavior |

Other ecosystems include:

| Language | Common tools |
|---|---|
| Python | pytest, unittest |
| Java | JUnit, TestNG |
| C# | xUnit, NUnit, MSTest |
| PHP | PHPUnit |
| Go | testing package |
| Ruby | RSpec, Minitest |

The examples in this document use the built-in Node.js test runner to avoid requiring additional dependencies.

# 🗁 Node.js Built-in Test Runner

Node.js provides a native testing module named `node:test`.

Assertions are available through `node:assert/strict`.

Example project structure:

```text
project/
├── src/
│   └── calculator.js
├── test/
│   └── calculator.test.js
└── package.json
```

Implementation:

```javascript
// src/calculator.js

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

Test file:

```javascript
// test/calculator.test.js

import { test } from "node:test";
import assert from "node:assert/strict";

import { add, subtract } from "../src/calculator.js";

test("adds two numbers", () => {
  assert.equal(add(10, 5), 15);
});

test("subtracts two numbers", () => {
  assert.equal(subtract(10, 5), 5);
});
```

Run the tests:

```bash
node --test
```

To run a particular test file:

```bash
node --test test/calculator.test.js
```

For projects using ECMAScript modules, configure the package accordingly:

```json
{
  "type": "module",
  "scripts": {
    "test": "node --test"
  }
}
```

Then run:

```bash
npm test
```

# 🗁 Assertions

Assertions compare actual behavior with expected behavior.

Common strict assertion methods include:

| Assertion | Purpose |
|---|---|
| `assert.equal()` | Checks strict equality |
| `assert.deepEqual()` | Checks deep equality |
| `assert.ok()` | Checks whether a value is truthy |
| `assert.throws()` | Verifies synchronous exceptions |
| `assert.rejects()` | Verifies rejected promises |
| `assert.match()` | Checks a string against a regular expression |
| `assert.doesNotThrow()` | Verifies that an operation does not throw |

Example:

```javascript
test("validates an object", () => {
  const user = {
    id: 1,
    name: "Alice"
  };

  assert.deepEqual(user, {
    id: 1,
    name: "Alice"
  });
});
```

Prefer assertions that clearly express the intended behavior.

# 🗁 Testing Pure Functions

A pure function:

* Produces the same output for the same input.
* Does not modify external state.
* Does not cause observable side effects.

Pure functions are particularly easy to unit test.

```javascript
export function calculateTax(amount, rate) {
  return amount * rate;
}
```

Tests:

```javascript
test("calculates tax", () => {
  assert.equal(calculateTax(1000, 0.15), 150);
});

test("returns zero tax for a zero amount", () => {
  assert.equal(calculateTax(0, 0.15), 0);
});
```

Pure functions are useful building blocks because their behavior can be verified without setting up complex dependencies.

# 🗁 Testing Edge Cases and Boundaries

A function may work for typical input while failing at boundary conditions.

For a quantity validator, consider:

* Positive values.
* Zero.
* Negative values.
* Decimal values.
* Very large values.
* Missing values.
* Values with an unexpected type.

Example implementation:

```javascript
export function calculateSubtotal(price, quantity) {
  if (!Number.isFinite(price) || price < 0) {
    throw new Error("Invalid price");
  }

  if (!Number.isInteger(quantity) || quantity < 0) {
    throw new Error("Invalid quantity");
  }

  return price * quantity;
}
```

Tests:

```javascript
test("calculates a valid subtotal", () => {
  assert.equal(calculateSubtotal(100, 3), 300);
});

test("allows a zero quantity", () => {
  assert.equal(calculateSubtotal(100, 0), 0);
});

test("rejects a negative price", () => {
  assert.throws(
    () => calculateSubtotal(-100, 2),
    { message: "Invalid price" }
  );
});

test("rejects a negative quantity", () => {
  assert.throws(
    () => calculateSubtotal(100, -2),
    { message: "Invalid quantity" }
  );
});

test("rejects a decimal quantity", () => {
  assert.throws(
    () => calculateSubtotal(100, 1.5),
    { message: "Invalid quantity" }
  );
});
```

Boundary-value analysis helps identify cases where behavior changes at a particular threshold.

Equivalence partitioning divides possible inputs into groups expected to behave similarly. Instead of testing every possible value, select representative values from valid and invalid groups.

# 🗁 Testing Exceptions and Error Handling

Errors are part of a unit's observable behavior.

A robust unit test should verify:

* Whether an error is thrown or a promise is rejected.
* The expected error type when relevant.
* The error message when it is part of the contract.
* Whether the unit preserves important state after failure.

Synchronous example:

```javascript
export function withdraw(balance, amount) {
  if (amount <= 0) {
    throw new Error("Amount must be positive");
  }

  if (amount > balance) {
    throw new Error("Insufficient funds");
  }

  return balance - amount;
}
```

Tests:

```javascript
test("rejects an invalid withdrawal", () => {
  assert.throws(
    () => withdraw(500, -100),
    { message: "Amount must be positive" }
  );
});

test("rejects a withdrawal exceeding the balance", () => {
  assert.throws(
    () => withdraw(500, 700),
    { message: "Insufficient funds" }
  );
});
```

Avoid asserting implementation-specific error details unless they form part of the expected contract.

# 🗁 Testing Asynchronous Functions

JavaScript applications frequently use asynchronous operations involving promises, network clients, timers, and database interfaces.

The test runner must wait for asynchronous work to finish.

Implementation:

```javascript
export async function getUserName(userRepository, userId) {
  const user = await userRepository.findById(userId);

  if (!user) {
    throw new Error("User not found");
  }

  return user.name;
}
```

A simple test using a controlled dependency:

```javascript
test("returns the user's name", async () => {
  const repository = {
    async findById(id) {
      return {
        id,
        name: "Alice"
      };
    }
  };

  const result = await getUserName(repository, 1);

  assert.equal(result, "Alice");
});
```

Testing a rejected promise:

```javascript
test("rejects when the user does not exist", async () => {
  const repository = {
    async findById() {
      return null;
    }
  };

  await assert.rejects(
    getUserName(repository, 1),
    { message: "User not found" }
  );
});
```

Important practices:

* Always await asynchronous operations.
* Return promises when the testing framework expects them.
* Verify both successful and unsuccessful outcomes.
* Avoid arbitrary delays such as `setTimeout()` to guess when an operation has finished.
* Control timers explicitly when testing time-dependent behavior.

# 🗁 Testing Stateful Objects

Some units maintain state between operations.

A test should verify both individual operations and the resulting state transitions.

```javascript
export class BankAccount {
  #balance = 0;

  deposit(amount) {
    if (amount <= 0) {
      throw new Error("Deposit must be positive");
    }

    this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}
```

Tests:

```javascript
test("updates the balance after a deposit", () => {
  const account = new BankAccount();

  account.deposit(500);
  account.deposit(250);

  assert.equal(account.getBalance(), 750);
});

test("does not change the balance after an invalid deposit", () => {
  const account = new BankAccount();

  account.deposit(500);

  assert.throws(
    () => account.deposit(-100),
    { message: "Deposit must be positive" }
  );

  assert.equal(account.getBalance(), 500);
});
```

This verifies an important invariant: an invalid deposit must not change the account balance.

# 🗁 Parameterized and Data-Driven Tests

Parameterized testing executes the same test logic against multiple input combinations.

It reduces duplicated test code while making test coverage of input scenarios easier to understand.

Example using Node.js:

```javascript
const cases = [
  { a: 2, b: 3, expected: 5 },
  { a: 0, b: 0, expected: 0 },
  { a: -2, b: 2, expected: 0 },
  { a: 10, b: -5, expected: 5 }
];

for (const { a, b, expected } of cases) {
  test(`adds ${a} and ${b}`, () => {
    assert.equal(add(a, b), expected);
  });
}
```

Use descriptive test names so each failure identifies the input scenario.

# 🗁 Property-Based Testing

Traditional unit tests verify selected examples.

Property-based testing verifies general properties across many generated inputs.

For example, a sorting function should satisfy properties such as:

* The output contains the same elements as the input.
* The output is ordered.
* Sorting an already sorted array does not change its order.
* Sorting the same input repeatedly produces the same result.

A simple property-style test:

```javascript
test("sorting preserves the number of elements", () => {
  const input = [5, 2, 8, 1, 3];

  const result = [...input].sort((a, b) => a - b);

  assert.equal(result.length, input.length);
});
```

Dedicated property-based testing libraries can generate hundreds or thousands of input combinations automatically. In JavaScript and TypeScript, `fast-check` is a commonly used option.

Property-based testing complements example-based unit testing; it does not replace meaningful business scenarios.

# 🗁 Test Isolation and Shared State

Tests should not depend on the execution order of other tests.

A common source of unreliable tests is shared mutable state.

Problematic example:

```javascript
let balance = 100;

test("adds a deposit", () => {
  balance += 50;
  assert.equal(balance, 150);
});

test("checks the balance", () => {
  assert.equal(balance, 150);
});
```

The second test depends on the first test having executed.

Improved approach:

```javascript
test("adds a deposit", () => {
  let balance = 100;

  balance += 50;

  assert.equal(balance, 150);
});

test("starts with the expected balance", () => {
  const balance = 100;

  assert.equal(balance, 100);
});
```

Each test creates its own state.

When setup and cleanup are necessary, Node.js supports lifecycle hooks:

```javascript
import {
  test,
  beforeEach,
  afterEach
} from "node:test";

let values;

beforeEach(() => {
  values = [];
});

afterEach(() => {
  values = null;
});

test("adds a value", () => {
  values.push("example");

  assert.equal(values.length, 1);
});
```

Use lifecycle hooks carefully. Excessive shared setup can make tests harder to understand because important preconditions become hidden.

# 🗁 Testing Units with Dependencies

Many units depend on other objects or services.

For example, an order service may depend on:

* A product repository.
* A payment gateway.
* An email service.
* A logging service.

Unit testing should control dependencies so the behavior under examination remains predictable.

A simple dependency-injection example:

```javascript
export class OrderService {
  constructor(paymentGateway) {
    this.paymentGateway = paymentGateway;
  }

  async placeOrder(order) {
    if (order.total <= 0) {
      throw new Error("Invalid order total");
    }

    return this.paymentGateway.charge(order.total);
  }
}
```

Test:

```javascript
test("charges the order total", async () => {
  const paymentGateway = {
    async charge(amount) {
      return {
        transactionId: "TX-001",
        amount,
        status: "success"
      };
    }
  };

  const service = new OrderService(paymentGateway);

  const result = await service.placeOrder({
    total: 500
  });

  assert.equal(result.amount, 500);
  assert.equal(result.status, "success");
});
```

The controlled dependency is a simple test double. More advanced test doubles, including stubs, spies, and mocks, are covered in later documents.

# 🗁 Unit Testing Frontend Components

Frontend components can also be tested at the unit or component level.

A component test may verify:

* Initial rendering.
* Displayed content.
* User interaction.
* Conditional rendering.
* Form validation.
* State updates.
* Accessibility-related behavior.

For React applications, React Testing Library is commonly used to test components through their user-facing behavior.

Example:

```javascript
import { render, screen } from "@testing-library/react";
import { test } from "node:test";
import assert from "node:assert/strict";

function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}

test("renders the user's name", () => {
  render(<Greeting name="Alice" />);

  assert.equal(
    screen.getByRole("heading", { name: "Hello, Alice" }).textContent,
    "Hello, Alice"
  );
});
```

This illustrates the testing principle rather than a complete framework configuration. In a real React project, use a compatible test environment and runner such as Vitest or Jest with the appropriate DOM environment.

Prefer testing what users can observe instead of relying heavily on internal component state or implementation details.

# 🗁 Unit Testing and Code Coverage

Code coverage measures which parts of a codebase are executed during tests.

Common coverage metrics include:

* Line coverage.
* Statement coverage.
* Function coverage.
* Branch coverage.

High coverage does not guarantee correct behavior. A test can execute every line while making weak or meaningless assertions.

For example:

```javascript
test("runs the calculation", () => {
  calculateTotal(100, 2);
});
```

This test executes the function but does not verify the result.

A better test asserts the expected outcome:

```javascript
test("calculates the expected total", () => {
  assert.equal(calculateTotal(100, 2), 200);
});
```

Coverage analysis and interpretation are discussed in detail in `11-test-coverage.md`.

# 🗁 Common Unit Testing Anti-Patterns

**Testing implementation details**

Tests should generally verify observable behavior rather than private fields, internal method calls, or incidental code structure.

**Oversized tests**

A test that checks many unrelated behaviors is difficult to diagnose when it fails.

**Excessive mocking**

Mocking every dependency can make tests tightly coupled to implementation details and fail to detect integration problems.

**Shared mutable state**

Tests that modify shared data may become order-dependent.

**Unreliable asynchronous tests**

Using arbitrary delays or failing to await promises can create intermittent failures.

**Weak assertions**

Calling a function without checking its result does not meaningfully verify behavior.

**Overly strict assertions**

Checking irrelevant implementation details makes tests brittle and expensive to maintain.

**Duplicated test setup**

Repeated complex setup can make test suites difficult to maintain. Extract shared helpers when they improve clarity without hiding important behavior.

**Testing everything at the same level**

Unit tests are not substitutes for integration, system, or end-to-end tests. Each testing level serves a different purpose.

# 🗁 Practical Unit Testing Workflow

Use the following workflow when creating unit tests:

```mermaid
flowchart TD
    A["Understand the requirement"] --> B["Identify the unit and public behavior"]
    B --> C["List valid, invalid, and boundary inputs"]
    C --> D["Prepare controlled test conditions"]
    D --> E["Write the test"]
    E --> F["Execute the test"]
    F --> G{"Does the test pass?"}
    G -->|No| H["Investigate the failure"]
    H --> I["Fix implementation or test"]
    I --> F
    G -->|Yes| J["Review assertions and readability"]
    J --> K["Run the complete test suite"]
    K --> L["Commit the changes"]
```

A practical checklist:

* Understand the expected behavior.
* Identify the unit's public interface.
* Select representative input scenarios.
* Include boundary and invalid inputs.
* Arrange dependencies and initial state.
* Write focused tests.
* Use meaningful test names.
* Assert observable outcomes.
* Verify error behavior.
* Ensure tests are independent.
* Run the complete test suite.
* Review failures before committing.

# 🗁 Practical Exercise

Build a unit-tested discount calculator.

Requirements:

* Accept a product price and discount percentage.
* Reject negative prices.
* Reject negative discount percentages.
* Reject discounts greater than 100%.
* Return the original price when the discount is zero.
* Return zero when the discount is 100%.
* Calculate the correct discounted price for valid inputs.

Suggested implementation:

```javascript
export function applyDiscount(price, percentage) {
  if (!Number.isFinite(price) || price < 0) {
    throw new Error("Invalid price");
  }

  if (
    !Number.isFinite(percentage) ||
    percentage < 0 ||
    percentage > 100
  ) {
    throw new Error("Invalid discount");
  }

  return price * (1 - percentage / 100);
}
```

Suggested test cases:

| Scenario | Price | Discount | Expected |
|---|---:|---:|---:|
| No discount | 100 | 0 | 100 |
| Ten percent discount | 100 | 10 | 90 |
| Fifty percent discount | 200 | 50 | 100 |
| Full discount | 100 | 100 | 0 |
| Negative price | -100 | 10 | Error |
| Negative discount | 100 | -10 | Error |
| Discount above 100% | 100 | 110 | Error |

Write the tests before or alongside the implementation. Run them with `node --test`.

# 🗁 Knowledge Check

**What is the primary purpose of unit testing?**

To verify the behavior of individual units under controlled conditions.

**What does Arrange-Act-Assert mean?**

Arrange prepares the test conditions, Act executes the behavior, and Assert verifies the outcome.

**Why should unit tests be deterministic?**

Deterministic tests produce predictable results, making failures easier to reproduce and diagnose.

**Why should tests avoid shared mutable state?**

Shared state can introduce execution-order dependencies and unpredictable failures.

**Should every dependency be mocked?**

No. Use controlled test doubles when isolation or predictable behavior requires them. Real collaborators may be appropriate when they are inexpensive and deterministic.

**Does 100% code coverage guarantee correct software?**

No. Coverage measures execution, not whether assertions adequately verify expected behavior.

# 🗁 Key Takeaways

* Unit testing verifies small, isolated units of software behavior.
* Good unit tests are focused, deterministic, repeatable, and maintainable.
* Arrange-Act-Assert provides a clear test structure.
* Test names should describe behavior and conditions.
* Boundary cases and invalid inputs are essential testing scenarios.
* Asynchronous tests must correctly await promises.
* Stateful units should be tested for valid state transitions and invariants.
* Parameterized tests reduce repetitive test code.
* Dependency injection makes units easier to test in isolation.
* Code coverage is useful, but meaningful assertions matter more than execution counts.
* Unit testing complements integration, system, and end-to-end testing.
