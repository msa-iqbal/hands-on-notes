# Test Coverage

**Test coverage** is a software testing metric that measures how much of an application's code, functionality, requirements, or execution paths are exercised by a test suite.

It helps developers identify areas that have not been adequately tested.

For example, if an application contains 100 executable statements and tests execute 80 of them, the statement coverage is 80%.

However, high coverage does not automatically mean high-quality testing. A test suite can execute every line of code without verifying that the application produces correct results.

# 🗁 Why Test Coverage Matters

Test coverage provides visibility into the extent of automated testing.

**Identify untested code**

Coverage reports reveal code that tests never execute.

**Find testing gaps**

Developers can identify missing tests for important conditions and execution paths.

**Support refactoring**

Coverage helps identify whether existing tests exercise code affected by structural changes.

**Improve test planning**

Coverage metrics help teams prioritize areas requiring additional testing.

**Monitor quality trends**

Teams can track coverage changes over time and detect significant decreases.

# 🗁 Types of Test Coverage

Several coverage metrics measure different aspects of program execution.

| Coverage type | What it measures |
|---|---|
| Line coverage | Executable source lines executed |
| Statement coverage | Executable statements executed |
| Function coverage | Functions or methods invoked |
| Branch coverage | Decision outcomes exercised |
| Condition coverage | Individual Boolean conditions evaluated |
| Path coverage | Execution paths exercised |
| Requirement coverage | Requirements verified by tests |

Each metric provides a different perspective on test completeness.

# 🗁 Line Coverage

**Line coverage** measures the percentage of executable source lines executed during testing.

Formula:

$$
\text{Line Coverage} =
\frac{\text{Executed Lines}}{\text{Total Executable Lines}}
\times 100
$$

Example:

```typescript
function calculateDiscount(price: number): number {
  if (price > 1000) {
    return price * 0.1;
  }

  return 0;
}
```

A test calling:

```typescript
calculateDiscount(1500);
```

executes the condition, discount calculation, and return statement for the qualifying branch.

However, the other return statement is not executed.

If the function contains four executable lines and three are executed, the illustrative line coverage is:

$$
\frac{3}{4} \times 100 = 75\%
$$

Actual coverage tools determine executable lines according to their instrumentation and reporting rules.

# 🗁 Statement Coverage

Statement coverage measures the percentage of executable statements executed by tests.

Formula:

$$
\text{Statement Coverage} =
\frac{\text{Executed Statements}}{\text{Total Executable Statements}}
\times 100
$$

Example:

```typescript
function processPayment(amount: number): string {
  const fee = amount * 0.02;

  if (amount > 1000) {
    return "High-value payment";
  }

  return "Standard payment";
}
```

A test using `amount = 500` executes:

* The fee calculation.
* The condition evaluation.
* The standard-payment return.

It does not execute the high-value return.

Statement coverage is useful for identifying unexecuted statements, but it does not necessarily reveal whether every decision outcome has been tested.

# 🗁 Function Coverage

Function coverage measures how many functions or methods have been invoked by the test suite.

Formula:

$$
\text{Function Coverage} =
\frac{\text{Functions Executed}}{\text{Total Functions}}
\times 100
$$

Example:

```typescript
function add(a: number, b: number): number {
  return a + b;
}

function subtract(a: number, b: number): number {
  return a - b;
}

function multiply(a: number, b: number): number {
  return a * b;
}
```

If tests invoke `add()` and `subtract()` but never invoke `multiply()`, the function coverage is:

$$
\frac{2}{3} \times 100 \approx 66.67\%
$$

Function coverage helps reveal completely untested functions, but calling a function does not prove that all its behavior is correct.

# 🗁 Branch Coverage

Branch coverage measures whether each possible outcome of a decision has been executed.

Formula:

$$
\text{Branch Coverage} =
\frac{\text{Executed Branches}}{\text{Total Branches}}
\times 100
$$

Example:

```typescript
function getAccess(age: number): string {
  if (age >= 18) {
    return "Allowed";
  }

  return "Denied";
}
```

There are two decision outcomes:

* Condition is true.
* Condition is false.

Testing only `age = 25` exercises one branch.

Testing both `age = 25` and `age = 15` exercises both branches.

Branch coverage is generally more informative than line coverage when code contains conditional logic.

# 🗁 Condition Coverage

Condition coverage measures whether each individual Boolean condition evaluates to both true and false.

Consider:

```typescript
function canAccess(
  isAuthenticated: boolean,
  isAdmin: boolean
): boolean {
  return isAuthenticated && isAdmin;
}
```

There are two Boolean conditions:

* `isAuthenticated`
* `isAdmin`

A suitable test set should demonstrate both true and false outcomes for each condition.

Example:

```typescript
const cases = [
  {
    authenticated: true,
    admin: true,
    expected: true,
  },
  {
    authenticated: false,
    admin: true,
    expected: false,
  },
  {
    authenticated: true,
    admin: false,
    expected: false,
  },
];
```

Condition coverage is especially useful for complex Boolean expressions.

Note that short-circuit evaluation can prevent some conditions from being evaluated in a particular test.

# 🗁 Path Coverage

Path coverage measures the execution paths exercised by tests.

Consider:

```typescript
function evaluate(
  isAuthenticated: boolean,
  isAdmin: boolean
): string {
  if (isAuthenticated) {
    if (isAdmin) {
      return "Admin";
    }

    return "User";
  }

  return "Guest";
}
```

Possible execution paths:

1. Unauthenticated user.
2. Authenticated non-admin user.
3. Authenticated administrator.

A complete test set should exercise all three paths.

```mermaid
flowchart TD
    A[Start] --> B{Authenticated?}
    B -->|No| C[Return Guest]
    B -->|Yes| D{Administrator?}
    D -->|No| E[Return User]
    D -->|Yes| F[Return Admin]
```

Path coverage can become expensive because the number of possible execution paths may grow rapidly as decisions increase.

Loops can also create extremely large or theoretically unbounded path combinations.

# 🗁 Requirement Coverage

Requirement coverage measures how many specified requirements have corresponding tests.

Example:

| Requirement | Test case | Status |
|---|---|---|
| User can register | Registration test | Covered |
| Duplicate email is rejected | Duplicate-email test | Covered |
| Password must meet complexity rules | Password validation test | Covered |
| Account can be locked | Account-lock test | Not covered |
| User can reset password | Password-reset test | Covered |

Requirement coverage is particularly valuable in projects where business requirements, regulatory obligations, or acceptance criteria must be verified.

Code coverage alone cannot prove that all business requirements have been implemented and tested.

# 🗁 Coverage Metrics Comparison

| Metric | Focus | Main limitation |
|---|---|---|
| Line | Source lines | May miss decision outcomes |
| Statement | Executed statements | Does not prove correct results |
| Function | Invoked functions | May miss internal branches |
| Branch | Decision outcomes | Does not guarantee all condition combinations |
| Condition | Boolean conditions | Does not guarantee complete path coverage |
| Path | Execution paths | Can be computationally impractical |
| Requirement | Business requirements | Depends on accurate requirement mapping |

No single metric fully describes test quality.

# 🗁 Test Coverage Example

Consider a function that calculates shipping costs.

```typescript
function calculateShipping(
  orderTotal: number,
  isExpress: boolean
): number {
  if (orderTotal >= 1000) {
    return 0;
  }

  if (isExpress) {
    return 200;
  }

  return 100;
}
```

A weak test suite might contain only:

```typescript
console.log(calculateShipping(1500, false));
```

It exercises the free-shipping branch but leaves the other branches untested.

A stronger test suite:

```typescript
import test from "node:test";
import assert from "node:assert/strict";

test("provides free shipping for qualifying orders", () => {
  assert.equal(calculateShipping(1500, false), 0);
});

test("charges express shipping for smaller orders", () => {
  assert.equal(calculateShipping(500, true), 200);
});

test("charges standard shipping for smaller orders", () => {
  assert.equal(calculateShipping(500, false), 100);
});
```

These tests exercise all three return paths.

Additional boundary tests should verify the exact threshold:

```typescript
test("provides free shipping at the minimum threshold", () => {
  assert.equal(calculateShipping(1000, false), 0);
});

test("charges shipping below the threshold", () => {
  assert.equal(calculateShipping(999, false), 100);
});
```

This demonstrates why coverage should guide test design rather than replace meaningful assertions.

# 🗁 Measuring Coverage in JavaScript and TypeScript

Coverage tools instrument source code or use runtime execution information to report which portions of the program were exercised.

Common tools include:

* V8 coverage.
* Istanbul.
* `nyc`.
* Jest coverage.
* Vitest coverage.
* c8.

The correct tool depends on the test runner, build system, and project configuration.

# 🗁 Coverage with Node.js Test Runner

Node.js supports coverage collection through its test runner.

Example:

```bash
node --experimental-test-coverage --test
```

The test runner reports coverage information for executed files.

For detailed reports and project-specific configuration, consult the documentation for the Node.js version used by the project.

# 🗁 Coverage with Jest

Jest supports coverage collection through its CLI.

Run:

```bash
npx jest --coverage
```

Example configuration:

```typescript
export default {
  collectCoverage: true,

  coverageDirectory: "coverage",

  coverageReporters: [
    "text",
    "html",
    "lcov",
  ],

  collectCoverageFrom: [
    "src/**/*.ts",
    "!src/**/*.d.ts",
  ],
};
```

A generated HTML report can help identify uncovered source lines and branches.

# 🗁 Coverage with Vitest

Vitest supports coverage through compatible coverage providers.

Install a provider:

```bash
npm install -D @vitest/coverage-v8
```

Example configuration:

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    coverage: {
      provider: "v8",
      reporter: [
        "text",
        "html",
        "lcov",
      ],
    },
  },
});
```

Run:

```bash
npx vitest run --coverage
```

Coverage provider packages and configuration should match the installed Vitest version.

# 🗁 Understanding Coverage Reports

Coverage reports commonly contain these columns:

| Column | Meaning |
|---|---|
| File | Source file being measured |
| Statements | Statement execution percentage |
| Branches | Branch execution percentage |
| Functions | Function execution percentage |
| Lines | Line execution percentage |

An illustrative report:

```text
File                  Stmts   Branch   Funcs   Lines
src/user.service.ts   90%     75%      100%    90%
src/order.service.ts  80%     60%      85%     80%
src/payment.ts        100%    100%     100%    100%
```

A report helps identify where additional testing may be necessary.

For example, `order.service.ts` has lower branch coverage than statement coverage, suggesting that some decision outcomes may not have been tested.

# 🗁 Coverage Thresholds

A coverage threshold is a minimum coverage requirement enforced by a project or CI pipeline.

Example Jest configuration:

```typescript
export default {
  collectCoverage: true,

  coverageThreshold: {
    global: {
      branches: 80,
      functions: 85,
      lines: 85,
      statements: 85,
    },
  },
};
```

A project may also define thresholds for particular files or directories.

Thresholds can prevent coverage from declining unexpectedly, but they should be introduced with consideration for the project's architecture and testing maturity.

A meaningful threshold is more useful than an arbitrary target.

# 🗁 Coverage in Continuous Integration

Coverage can be integrated into a CI pipeline so that reports are generated during automated test execution.

```mermaid
flowchart TD
    A[Developer Pushes Changes] --> B[CI Pipeline Starts]
    B --> C[Install Dependencies]
    C --> D[Run Tests]
    D --> E[Collect Coverage]
    E --> F{Thresholds Met?}
    F -->|Yes| G[Continue Pipeline]
    F -->|No| H[Fail Quality Gate]
    G --> I[Build and Deploy]
    H --> J[Review Missing Coverage]
```

A CI workflow may:

* Execute the test suite.
* Generate coverage reports.
* Compare results with configured thresholds.
* Publish coverage artifacts.
* Upload reports to a coverage service.
* Prevent merging when required quality gates fail.

Coverage thresholds should not replace code review or test-quality evaluation.

# 🗁 Coverage Gaps

Coverage reports identify areas that need further investigation.

Common coverage gaps include:

**Untested error handling**

Exception handlers and recovery paths may never execute.

**Missing boundary tests**

Tests may cover normal inputs but not minimum or maximum values.

**Untested branches**

Conditional statements may execute only one outcome.

**Unreachable code**

Some statements may be obsolete or impossible to execute.

**Untested integration behavior**

Unit tests may cover application logic without verifying real dependency interactions.

**Missing business scenarios**

All code may be executed while important business requirements remain unverified.

Investigate the reason for every important gap before deciding how to address it.

# 🗁 Limitations of Code Coverage

High code coverage does not guarantee correctness.

Consider:

```typescript
function add(a: number, b: number): number {
  return a - b;
}
```

A test can execute this entire function and achieve 100% statement and function coverage while still failing to detect the incorrect implementation if it has no meaningful assertion.

Coverage does not automatically verify:

* Correct business behavior.
* Accurate expected values.
* Security properties.
* Performance requirements.
* Data integrity.
* Compatibility with external systems.
* Complete requirement satisfaction.

A useful test must verify behavior, not merely execute code.

# 🗁 Mutation Testing and Coverage

Mutation testing evaluates test quality by intentionally introducing small defects into source code and checking whether tests detect them.

Examples of mutations:

* Changing `>` to `>=`.
* Replacing addition with subtraction.
* Changing a Boolean condition.
* Removing a validation check.
* Modifying a return value.

Consider:

```typescript
function isAdult(age: number): boolean {
  return age >= 18;
}
```

A mutation might change it to:

```typescript
function isAdult(age: number): boolean {
  return age > 18;
}
```

A good test suite should detect the difference, especially for the boundary value `18`.

Mutation testing provides evidence about whether assertions are sensitive to defects that ordinary coverage metrics may miss.

Tools such as Stryker can perform mutation testing for supported JavaScript and TypeScript projects.

# 🗁 Improving Test Coverage

A practical strategy for improving coverage:

1. Generate a coverage report.
2. Identify important uncovered code.
3. Inspect missing branches and functions.
4. Understand the expected behavior.
5. Add meaningful test cases.
6. Include boundary and error scenarios.
7. Run the complete test suite.
8. Review coverage changes.
9. Evaluate assertion quality.
10. Repeat as the code evolves.

Prioritize high-risk business logic rather than treating every uncovered line as equally important.

# 🗁 Coverage Best Practices

* Measure coverage regularly.
* Track line, branch, and function coverage.
* Add tests for meaningful uncovered behavior.
* Prioritize security-critical and business-critical code.
* Test error handling and boundary conditions.
* Use coverage reports to guide investigation.
* Set realistic thresholds.
* Integrate coverage checks into CI.
* Review assertions instead of focusing only on percentages.
* Consider mutation testing for critical logic.
* Avoid writing meaningless tests solely to increase coverage.
* Review exclusions carefully so important source files are not silently omitted.

# 🗁 Common Mistakes

**Treating 100% coverage as proof of quality**

Execution does not guarantee correct assertions or expected behavior.

**Writing tests only to satisfy thresholds**

Tests should verify meaningful requirements.

**Ignoring branch coverage**

A high line-coverage percentage may hide untested decision outcomes.

**Excluding difficult files without justification**

Excessive exclusions can create misleading reports.

**Ignoring uncovered error paths**

Exceptional behavior is often important for production reliability.

**Confusing coverage with requirements**

Code coverage does not prove that all business requirements are implemented.

**Chasing percentages instead of risk**

Critical business logic deserves more attention than trivial code simply because it is uncovered.

# 🗁 Practical Exercise

Create a discount and shipping calculation module.

Requirements:

* Calculate discounts based on order value.
* Apply different shipping charges.
* Support premium customers.
* Reject invalid negative amounts.
* Handle zero-value orders.

Write tests for:

* Normal orders.
* Minimum qualifying order values.
* Values immediately below and above thresholds.
* Premium and standard customers.
* Invalid inputs.
* All conditional branches.

Then:

1. Generate a coverage report.
2. Identify uncovered statements and branches.
3. Add meaningful test cases.
4. Review the assertions.
5. Introduce one intentional mutation.
6. Confirm that the test suite detects it.

Suggested structure:

```text
src/
├── discount.ts
└── shipping.ts

tests/
├── discount.test.ts
└── shipping.test.ts

coverage/
```

# 🗁 Knowledge Check

**What does test coverage measure?**

The extent to which code, execution paths, or requirements are exercised by tests.

**What is branch coverage?**

The percentage of decision outcomes exercised by a test suite.

**Does 100% line coverage guarantee correct software?**

No. Tests may execute every line without checking the correctness of results.

**What is condition coverage?**

A metric that checks whether individual Boolean conditions evaluate to both true and false.

**What is a coverage threshold?**

A configured minimum coverage requirement.

**Why is branch coverage useful?**

It helps reveal decision outcomes that line coverage may not expose.

**What is mutation testing?**

A technique that introduces intentional code changes to evaluate whether tests detect defects.

**Should every uncovered line automatically receive a test?**

No. Investigate its purpose, risk, reachability, and relevance first.

# 🗁 Key Takeaways

* Test coverage measures how much code or functionality is exercised.
* Line, statement, function, branch, condition, path, and requirement coverage measure different things.
* Branch coverage helps reveal missing decision outcomes.
* Coverage reports identify areas that may need additional tests.
* Jest, Vitest, Node.js, and other tools support coverage collection.
* CI pipelines can enforce meaningful coverage thresholds.
* High coverage does not guarantee correct behavior.
* Mutation testing helps evaluate the effectiveness of test assertions.
* Prioritize meaningful behavior and application risk over arbitrary percentages.
