# Test-Driven Development

Test-Driven Development (TDD) is a software development approach in which automated tests are written before the production code that satisfies them.

Instead of implementing an entire feature and testing it afterward, developers work in small, controlled cycles:

* Define the expected behavior through a test.
* Run the test and confirm that it fails.
* Write the minimum production code required to pass.
* Refactor the implementation while keeping all tests green.
* Repeat for the next behavior.

TDD makes tests an active part of the design and implementation process rather than merely a verification activity performed after development.

### 🖆 Why TDD Matters

TDD helps developers:

* Understand requirements before implementation.
* Discover unclear requirements and edge cases early.
* Build software incrementally.
* Detect regressions immediately.
* Design smaller and more focused functions.
* Improve confidence when refactoring.
* Maintain an executable description of expected behavior.

TDD is particularly useful for business rules, domain logic, validation, calculations, and other behavior that can be expressed through deterministic tests.

# 🗁 The Red-Green-Refactor Cycle

The central TDD workflow is called Red-Green-Refactor.

### 🖆 Cycle Overview

```mermaid
flowchart TD
    A["Write a failing test"] --> B["RED: Test fails"]
    B --> C["Implement minimum code"]
    C --> D["GREEN: Test passes"]
    D --> E["Refactor implementation"]
    E --> F["Run tests again"]
    F --> G{"All tests pass?"}
    G -->|Yes| H["Continue with next behavior"]
    G -->|No| E
    H --> A
```

### 🖆 Red: Write a Failing Test

Start by writing a test that describes one expected behavior.

The test should fail because the required functionality does not exist yet or does not behave correctly.

Example requirement:

> A discount calculator should reduce an item's price by a given percentage.

Write the test first:

```typescript
import { describe, expect, it } from "vitest";
import { calculateDiscount } from "./discount";

describe("calculateDiscount", () => {
  it("applies a percentage discount", () => {
    expect(calculateDiscount(100, 20)).toBe(80);
  });
});
```

At this point, `calculateDiscount` has not been implemented.

Run the test:

```bash
npx vitest run
```

The test should fail because the module or function does not exist.

A meaningful RED result confirms that the test is actually detecting the missing behavior.

### 🖆 Green: Write the Minimum Implementation

Implement only enough production code to satisfy the current test.

Create `discount.ts`:

```typescript
export function calculateDiscount(
  price: number,
  percentage: number
): number {
  return price - (price * percentage) / 100;
}
```

Run the test again:

```bash
npx vitest run
```

Expected result:

```text
Test Files  1 passed
Tests       1 passed
```

The implementation satisfies the current requirement.

The goal of GREEN is not to create the perfect implementation. It is to produce the simplest correct implementation that passes the test.

### 🖆 Refactor: Improve the Implementation

After the test passes, improve the code without changing its externally observable behavior.

Possible refactoring activities include:

* Improving variable and function names.
* Removing duplication.
* Extracting complex expressions.
* Simplifying conditional logic.
* Improving type definitions.
* Separating responsibilities.

For example:

```typescript
export function calculateDiscount(
  price: number,
  percentage: number
): number {
  const discountAmount = (price * percentage) / 100;

  return price - discountAmount;
}
```

Run the tests again after refactoring.

```bash
npx vitest run
```

All previously passing tests should remain green.

### 🖆 Repeat the Cycle

Add another test for the next behavior.

For example, a 0% discount should preserve the original price:

```typescript
it("returns the original price when discount is zero", () => {
  expect(calculateDiscount(100, 0)).toBe(100);
});
```

Then add an upper-bound discount test:

```typescript
it("returns zero when discount is 100 percent", () => {
  expect(calculateDiscount(100, 100)).toBe(0);
});
```

Continue until the required behavior is covered.

# 🗁 A Complete TDD Example

A practical implementation should consider normal behavior, boundary conditions, and invalid input.

### 🖆 Define the Requirements

Suppose the discount calculator must:

* Accept a non-negative price.
* Accept a discount percentage between 0 and 100.
* Calculate the discounted price.
* Return the original price for a 0% discount.
* Return zero for a 100% discount.
* Reject invalid prices and percentages.

### 🖆 Write Tests First

Create `discount.test.ts`:

```typescript
import { describe, expect, it } from "vitest";
import { calculateDiscount } from "./discount";

describe("calculateDiscount", () => {
  it("calculates a percentage discount", () => {
    expect(calculateDiscount(100, 20)).toBe(80);
  });

  it("returns the original price for zero percent", () => {
    expect(calculateDiscount(100, 0)).toBe(100);
  });

  it("returns zero for a 100 percent discount", () => {
    expect(calculateDiscount(100, 100)).toBe(0);
  });

  it("rejects negative prices", () => {
    expect(() => calculateDiscount(-100, 20))
      .toThrow("Price must be non-negative");
  });

  it("rejects negative discount percentages", () => {
    expect(() => calculateDiscount(100, -10))
      .toThrow("Discount must be between 0 and 100");
  });

  it("rejects percentages greater than 100", () => {
    expect(() => calculateDiscount(100, 120))
      .toThrow("Discount must be between 0 and 100");
  });
});
```

Initially, these tests fail because the implementation does not exist.

### 🖆 Implement the Minimum Required Behavior

Create `discount.ts`:

```typescript
export function calculateDiscount(
  price: number,
  percentage: number
): number {
  if (price < 0) {
    throw new Error("Price must be non-negative");
  }

  if (percentage < 0 || percentage > 100) {
    throw new Error("Discount must be between 0 and 100");
  }

  const discountAmount = (price * percentage) / 100;

  return price - discountAmount;
}
```

### 🖆 Verify the Implementation

Run:

```bash
npx vitest run
```

All six tests should pass.

### 🖆 Improve the Implementation

Review the implementation for additional requirements:

* Should non-finite numbers be rejected?
* Should the function accept decimal prices?
* Should currency calculations use integer minor units?
* Should results be rounded?
* Should invalid input produce a domain-specific error?

Do not introduce behavior that has not been agreed upon. Clarify the requirements and add tests before changing the implementation.

# 🗁 TDD Workflow in Practice

A repeatable TDD workflow helps maintain discipline during development.

```mermaid
flowchart TD
    A["Understand the requirement"] --> B["Identify one behavior"]
    B --> C["Write a focused test"]
    C --> D["Run the test"]
    D --> E{"Does it fail for the expected reason?"}
    E -->|No| C
    E -->|Yes| F["Implement minimum code"]
    F --> G["Run focused tests"]
    G --> H{"Tests pass?"}
    H -->|No| F
    H -->|Yes| I["Refactor"]
    I --> J["Run the complete test suite"]
    J --> K{"Everything passes?"}
    K -->|No| I
    K -->|Yes| L["Commit or continue"]
    L --> B
```

### 🖆 Step-by-Step Workflow

1. Understand the feature and its acceptance criteria.
2. Select one small behavior to implement.
3. Write a test that expresses the expected result.
4. Run the test and confirm the expected failure.
5. Implement the minimum code necessary.
6. Run the focused test again.
7. Refactor the implementation and test code.
8. Run the complete relevant test suite.
9. Repeat for the next behavior.
10. Commit the completed, verified change.

### 🖆 Why Confirm the Expected Failure?

A test passing immediately does not necessarily indicate a problem, but it may mean the test is not exercising the intended behavior.

A test might:

* Execute the wrong function.
* Assert an unrelated value.
* Use an input that does not expose the defect.
* Accidentally depend on existing behavior.

Confirming RED verifies that the test can detect the missing functionality or regression it was designed to catch.

# 🗁 TDD Design Approaches

Two commonly discussed approaches are inside-out and outside-in TDD.

### 🖆 Inside-Out TDD

Inside-out TDD begins with lower-level components and gradually builds higher-level behavior.

For example:

1. Implement a price calculation function.
2. Test a discount policy.
3. Build a pricing service.
4. Integrate the service into an order workflow.

This approach is useful when the domain logic is well understood and can be developed independently.

### 🖆 Outside-In TDD

Outside-in TDD begins with the externally visible behavior and works toward the internal implementation.

For example:

1. Test an order creation API.
2. Define the expected application-service behavior.
3. Identify required repository and payment interfaces.
4. Implement the internal components.
5. Verify the complete interaction.

Dependencies may initially be represented by test doubles until the real implementations are available.

### 🖆 Classicist and London School TDD

These are two styles of interaction-focused testing.

| Aspect | Classicist TDD | London School TDD |
|---|---|---|
| Primary focus | Observable behavior and state | Collaborations between objects |
| Test doubles | Used selectively | Used more extensively |
| Dependencies | Often real in-process dependencies | Often mocked |
| Design emphasis | State and behavior | Interfaces and interactions |
| Main concern | Correct outcomes | Correct collaboration |

Neither approach is universally superior.

Use real dependencies when they are fast, deterministic, and easy to control. Use mocks or other test doubles when an external dependency is expensive, nondeterministic, or difficult to reproduce.

# 🗁 TDD and Test Doubles

Test doubles help isolate a unit from its dependencies.

Common types include:

* Dummy: An object passed to satisfy a parameter but not used.
* Stub: Returns predefined responses.
* Fake: Provides a simplified working implementation.
* Mock: Records or verifies expected interactions.
* Spy: Records calls while preserving or wrapping behavior.

Example:

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<boolean>;
}

class CheckoutService {
  constructor(
    private readonly paymentGateway: PaymentGateway
  ) {}

  async checkout(amount: number): Promise<string> {
    const successful = await this.paymentGateway.charge(amount);

    return successful ? "paid" : "failed";
  }
}
```

A stub can control the payment gateway response:

```typescript
import { expect, it, vi } from "vitest";

it("returns paid when payment succeeds", async () => {
  const paymentGateway = {
    charge: vi.fn().mockResolvedValue(true),
  };

  const checkout = new CheckoutService(paymentGateway);

  await expect(checkout.checkout(100)).resolves.toBe("paid");

  expect(paymentGateway.charge).toHaveBeenCalledWith(100);
});
```

This example verifies the observable result and an interaction with the dependency.

Avoid mocking every internal method. Excessive mocking can make tests tightly coupled to implementation details and reduce their value during refactoring.

# 🗁 Applying TDD to Bug Fixes

TDD is especially useful for fixing defects.

A regression test should reproduce the bug before the implementation is changed.

### 🖆 Bug-Fix Workflow

```mermaid
flowchart TD
    A["Identify a production bug"] --> B["Create a reproducible test"]
    B --> C["Run test and confirm failure"]
    C --> D["Fix the defect"]
    D --> E["Run regression test"]
    E --> F{"Passes?"}
    F -->|No| D
    F -->|Yes| G["Run related test suite"]
    G --> H["Refactor if necessary"]
    H --> I["Commit fix and regression test"]
```

### 🖆 Example

Suppose a function incorrectly accepts users younger than 18.

First, write a regression test:

```typescript
import { expect, it } from "vitest";
import { isAdult } from "./user";

it("rejects users younger than 18", () => {
  expect(isAdult(17)).toBe(false);
});
```

Then add a test for the boundary:

```typescript
it("accepts users who are exactly 18", () => {
  expect(isAdult(18)).toBe(true);
});
```

Implement the correct behavior:

```typescript
export function isAdult(age: number): boolean {
  return age >= 18;
}
```

The regression test ensures that the same defect is less likely to return unnoticed.

# 🗁 Where TDD Is Useful

TDD works particularly well when behavior can be described precisely.

| Area | Example |
|---|---|
| Business logic | Pricing, taxation, discounts |
| Validation | Email format, required fields |
| Domain models | State transitions and business rules |
| Data transformation | Serialization and mapping |
| APIs | Request validation and response behavior |
| Algorithms | Sorting, filtering, searching |
| Bug fixes | Regression tests |
| Utility functions | Date, string, and number operations |

### 🖆 When TDD May Be Less Effective

Some situations require additional exploration before precise tests can be written:

* Early prototypes where requirements are changing rapidly.
* Visual design exploration.
* Unfamiliar integrations with poorly documented external systems.
* Generated code that is not maintained manually.
* Experimental research where expected outcomes are not yet understood.

In these situations, exploratory development can help clarify the problem. Once behavior becomes understood, automated tests should protect the important requirements.

TDD is a development technique, not a rule that every line of code must be written through the same process.

# 🗁 Benefits of TDD

### 🖆 Improved Design

Writing tests first encourages explicit interfaces, smaller units, and clear responsibilities.

### 🖆 Early Defect Detection

Developers detect incorrect behavior close to the point where it is introduced.

### 🖆 Safer Refactoring

A reliable test suite provides feedback when implementation changes accidentally alter expected behavior.

### 🖆 Better Requirement Understanding

Writing assertions forces developers to make assumptions and edge cases explicit.

### 🖆 Incremental Development

Small implementation steps reduce the amount of code that must be debugged at once.

### 🖆 Executable Documentation

Tests demonstrate how components are expected to behave through concrete examples.

# 🗁 Limitations and Misconceptions

### 🖆 TDD Does Not Guarantee Defect-Free Software

Tests can contain incorrect assumptions, incomplete scenarios, or faulty assertions.

A passing test suite proves only that the tested scenarios satisfy the defined expectations.

### 🖆 TDD Does Not Replace Other Testing Levels

TDD often emphasizes small, fast tests, but a complete quality strategy also requires appropriate integration, system, end-to-end, security, and performance testing.

### 🖆 More Tests Do Not Automatically Mean Better Quality

A large number of weak or redundant tests can increase maintenance costs without improving confidence.

Focus on meaningful behavior and risk.

### 🖆 TDD Does Not Mean Testing Private Implementation Details

Tests should generally verify public contracts and observable behavior rather than internal variable names or private method calls.

### 🖆 TDD Does Not Require Perfect Code on the First Attempt

The process intentionally allows a minimal implementation followed by refactoring.

### 🖆 Code Coverage Is Not Proof of Correctness

High coverage can coexist with weak assertions and missing edge cases.

Coverage is a diagnostic metric, not a substitute for test quality.

# 🗁 Best Practices

* Write one focused test at a time.
* Use descriptive test names.
* Keep tests deterministic and independent.
* Confirm that RED represents the expected failure.
* Implement only what the current test requires.
* Refactor regularly after reaching GREEN.
* Test boundary conditions and invalid inputs.
* Prefer public behavior over private implementation details.
* Keep unit tests fast.
* Use integration tests for important dependency boundaries.
* Avoid unnecessary mocks.
* Review test code with the same care as production code.
* Maintain tests as requirements evolve.
* Run the relevant regression suite before committing.
* Use continuous integration to execute tests consistently.

# 🗁 Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Writing implementation first | Loses the test-first feedback loop | Start with a behavior test |
| Skipping the RED phase | Test may not detect missing behavior | Confirm expected failure |
| Writing too many tests at once | Makes feedback slower and less focused | Work in small increments |
| Over-mocking | Couples tests to implementation details | Mock only necessary boundaries |
| Testing private methods | Makes refactoring difficult | Test public behavior |
| Ignoring edge cases | Leaves important behavior unverified | Identify boundaries explicitly |
| Skipping refactoring | Accumulates unnecessary complexity | Refactor after GREEN |
| Treating coverage as correctness | Coverage does not measure assertion quality | Review test scenarios |
| Making tests dependent on execution order | Causes fragile test suites | Isolate test state |

# 🗁 Practical Exercise

Build a simple shipping-cost calculator using TDD.

### 🖆 Requirements

Create a function named `calculateShipping`.

The function should:

* Accept an order subtotal.
* Return zero shipping for orders worth at least 100.
* Charge 10 for orders below 100.
* Reject negative subtotals.
* Reject non-finite values.

### 🖆 Suggested Test Cases

| Input | Expected Result |
|---|---|
| `150` | `0` |
| `100` | `0` |
| `99` | `10` |
| `0` | `10` |
| `-1` | Throws an error |
| `NaN` | Throws an error |
| `Infinity` | Throws an error |

### 🖆 Exercise Workflow

1. Create `shipping.test.ts`.
2. Write the first test without implementing the function.
3. Run it and confirm RED.
4. Implement the minimum behavior.
5. Run the test and confirm GREEN.
6. Add the remaining test cases one by one.
7. Refactor the implementation.
8. Run the complete test suite.

### 🖆 Additional Challenge

Extend the calculator to support:

* Different shipping rates based on delivery method.
* Free shipping for premium customers.
* A configurable free-shipping threshold.
* Currency-safe calculations.

Write tests before implementing each new behavior.

# 🗁 Knowledge Check

### 🖆 Questions

1. What does Test-Driven Development mean?
2. What are the three stages of the Red-Green-Refactor cycle?
3. Why should a test fail before its implementation is written?
4. What is the purpose of the GREEN phase?
5. When should refactoring happen?
6. What is the difference between inside-out and outside-in TDD?
7. Why should developers avoid excessive mocking?
8. How can TDD help prevent regression bugs?
9. Does high code coverage guarantee correct software?
10. Does TDD replace integration and end-to-end testing?

### 🖆 Answers

1. TDD is a development approach where tests are written before the production code.
2. Red means failing test, Green means passing test, and Refactor means improving code without changing behavior.
3. It confirms that the test detects the missing behavior.
4. To implement the minimum code necessary to satisfy the test.
5. After the relevant tests pass.
6. Inside-out starts with lower-level components; outside-in starts with externally visible behavior.
7. Excessive mocks couple tests to implementation details and make refactoring harder.
8. A regression test reproduces the defect and verifies that the fix works.
9. No. Coverage does not prove that assertions are meaningful or requirements are complete.
10. No. Other testing levels remain necessary.

# 🗁 Key Takeaways

* TDD makes automated tests part of the development process.
* Red-Green-Refactor is the central TDD cycle.
* Start with a focused failing test.
* Implement the smallest change that makes the test pass.
* Refactor only while preserving expected behavior.
* Use tests to clarify requirements and protect against regressions.
* Prefer tests that verify observable behavior.
* Use mocks selectively at dependency boundaries.
* TDD complements, rather than replaces, a broader testing strategy.
* Consistent small cycles produce maintainable and verifiable software.
