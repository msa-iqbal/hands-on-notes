# Test Coverage

Test coverage is a software testing metric that measures how much of an application's code is executed by automated tests.

It helps developers understand which parts of the codebase are exercised during testing and identify areas that may need additional test cases.

In backend development, test coverage is useful for evaluating the effectiveness of unit tests, integration tests, and other automated testing strategies.

However, high test coverage does not automatically mean that an application is correctly tested. Coverage measures execution, not the quality or correctness of assertions.

# 🗁 What Is Test Coverage?

Test coverage measures the proportion of code executed when a test suite runs.

For example, suppose an application contains 100 executable statements and automated tests execute 80 of them.

The statement coverage is:

\[
\text{Coverage} = \frac{80}{100} \times 100 = 80\%
\]

This indicates that 80% of the measured statements were executed during testing.

The remaining 20% represents code that was not executed by the test suite.

Coverage tools help identify these untested areas.

# 🗁 Why Test Coverage Matters

Test coverage provides visibility into the areas of an application exercised by automated tests.

Important benefits include:

* **Identifying untested code:** Find functions, branches, and statements that tests do not execute.
* **Improving test completeness:** Discover missing test scenarios.
* **Reducing regression risk:** Identify important application logic that lacks automated tests.
* **Supporting code reviews:** Evaluate whether changes include appropriate tests.
* **Tracking testing progress:** Monitor coverage trends over time.
* **Improving maintainability:** Encourage developers to consider testability when designing software.
* **Supporting quality policies:** Enforce minimum coverage requirements in CI pipelines.

Coverage should be used as a diagnostic metric rather than the primary measure of software quality.

# 🗁 Types of Test Coverage

Different coverage metrics measure different aspects of code execution.

The most common types are:

* Statement coverage.
* Line coverage.
* Function coverage.
* Branch coverage.
* Condition coverage.
* Path coverage.

# 🗁 Statement Coverage

Statement coverage measures the percentage of executable statements executed by tests.

Consider:

```typescript
function calculateDiscount(price: number) {
  let discount = 0;

  if (price >= 100) {
    discount = 10;
  }

  return price - discount;
}
```

Test:

```typescript
it("should calculate the final price", () => {
  expect(calculateDiscount(150)).toBe(140);
});
```

This test executes most statements, but it does not execute the assignment `discount = 0` as a result of the condition being false? The declaration initializes `discount` to zero, so that statement executes, while the alternative branch is not taken.

Statement coverage may therefore be 100% even though the false outcome of the condition has not been tested.

This demonstrates an important limitation of statement coverage: executing every statement does not necessarily mean testing every possible decision outcome.

# 🗁 Line Coverage

Line coverage measures the percentage of executable source lines executed during testing.

Example:

```typescript
function isAdult(age: number) {
  if (age >= 18) {
    return true;
  }

  return false;
}
```

A test using `age = 20` executes the condition and the first return statement.

The final return statement remains unexecuted.

A second test using `age = 15` executes that remaining line.

Line coverage and statement coverage are related, but they are not always identical. A single line can contain multiple executable statements, and coverage tools may report these metrics differently.

# 🗁 Function Coverage

Function coverage measures how many declared functions or methods are called during testing.

Example:

```typescript
function createUser() {
  return "User created";
}

function deleteUser() {
  return "User deleted";
}

function updateUser() {
  return "User updated";
}
```

Suppose tests call only:

```typescript
createUser();
updateUser();
```

Then two out of three functions have been executed.

\[
\text{Function Coverage} = \frac{2}{3} \times 100
\]

<text color="success" weight="semibold" tabularNums>66.67%</text>

Function coverage does not prove that all branches or statements inside those functions have been tested.

# 🗁 Branch Coverage

Branch coverage measures whether each possible outcome of a decision has been executed.

Consider:

```typescript
function calculateDiscount(price: number) {
  if (price >= 100) {
    return price * 0.9;
  }

  return price;
}
```

There are two branch outcomes:

* `price >= 100` evaluates to `true`.
* `price >= 100` evaluates to `false`.

Tests:

```typescript
describe("calculateDiscount", () => {
  it("should apply a discount for prices of 100 or more", () => {
    expect(calculateDiscount(150)).toBe(135);
  });

  it("should not apply a discount for prices below 100", () => {
    expect(calculateDiscount(50)).toBe(50);
  });
});
```

Both outcomes are executed, achieving 100% branch coverage for this decision.

Branch coverage is particularly useful for testing conditional logic, authorization rules, validation, and business rules.

# 🗁 Condition Coverage

Condition coverage measures whether each individual Boolean condition evaluates to both `true` and `false`.

Consider:

```typescript
function canAccessResource(
  isAuthenticated: boolean,
  isAdmin: boolean,
) {
  return isAuthenticated && isAdmin;
}
```

There are two conditions:

* `isAuthenticated`
* `isAdmin`

A suitable set of test cases:

```typescript
describe("canAccessResource", () => {
  it("should allow an authenticated administrator", () => {
    expect(canAccessResource(true, true)).toBe(true);
  });

  it("should reject an unauthenticated administrator", () => {
    expect(canAccessResource(false, true)).toBe(false);
  });

  it("should reject an authenticated regular user", () => {
    expect(canAccessResource(true, false)).toBe(false);
  });
});
```

These tests exercise both Boolean values for each condition.

Condition coverage is different from branch coverage. Depending on the logical expression, branch coverage alone may not demonstrate that every individual condition has been independently exercised.

# 🗁 Path Coverage

Path coverage measures the execution of different possible paths through a function.

Consider:

```typescript
function processOrder(
  isAuthenticated: boolean,
  hasStock: boolean,
) {
  if (!isAuthenticated) {
    return "Unauthorized";
  }

  if (!hasStock) {
    return "Out of stock";
  }

  return "Order processed";
}
```

Possible execution paths include:

* Unauthenticated user.
* Authenticated user without stock.
* Authenticated user with available stock.

Tests:

```typescript
describe("processOrder", () => {
  it("should reject unauthenticated users", () => {
    expect(processOrder(false, true)).toBe("Unauthorized");
  });

  it("should reject orders without stock", () => {
    expect(processOrder(true, false)).toBe("Out of stock");
  });

  it("should process valid orders", () => {
    expect(processOrder(true, true)).toBe("Order processed");
  });
});
```

These tests exercise all three feasible paths.

Complete path coverage can become impractical because the number of possible execution paths can grow rapidly, especially when loops and multiple conditions are involved.

# 🗁 Comparing Coverage Metrics

| Coverage type | What it measures |
| --- | --- |
| Statement | Executed executable statements |
| Line | Executed executable lines |
| Function | Functions or methods called |
| Branch | Decision outcomes executed |
| Condition | Boolean condition outcomes |
| Path | Different execution paths |

Different tools may define and report these metrics with implementation-specific details.

For most backend applications, statement, function, and branch coverage provide useful everyday measurements.

# 🗁 Test Coverage vs Test Quality

High coverage does not guarantee that the application is correctly tested.

Consider:

```typescript
function add(a: number, b: number) {
  return a + b;
}
```

A weak test:

```typescript
it("should execute add", () => {
  add(2, 3);
});
```

The function executes, so coverage increases.

However, the test does not verify the returned value.

A better test:

```typescript
it("should add two numbers correctly", () => {
  expect(add(2, 3)).toBe(5);
});
```

The second test verifies the expected behavior.

This distinction is important:

* Coverage measures which code executes.
* Assertions verify whether behavior is correct.
* Test quality depends on whether meaningful defects can be detected.

A test suite can achieve 100% coverage and still contain weak assertions, incorrect expectations, or missing edge cases.

# 🗁 Code Coverage with Jest

Jest includes built-in support for code coverage.

Run tests with coverage enabled:

```bash
npx jest --coverage
```

For npm scripts:

```json
{
  "scripts": {
    "test": "jest",
    "test:coverage": "jest --coverage"
  }
}
```

Run:

```bash
npm run test:coverage
```

Jest generates a coverage report.

Example terminal output:

```text
-------------------|---------|----------|---------|---------
File               | % Stmts | % Branch | % Funcs | % Lines
-------------------|---------|----------|---------|---------
All files          |   85.71 |    75.00 |   90.00 |   85.71
user.service.ts    |   90.00 |    80.00 |  100.00 |   90.00
order.service.ts   |   80.00 |    66.67 |   80.00 |   80.00
-------------------|---------|----------|---------|---------
```

The report provides separate measurements for different coverage categories.

# 🗁 Understanding Jest Coverage Reports

Jest coverage reports commonly include:

| Column | Meaning |
| --- | --- |
| File | Source file being measured |
| `% Stmts` | Statement coverage |
| `% Branch` | Branch coverage |
| `% Funcs` | Function coverage |
| `% Lines` | Line coverage |
| Uncovered Line #s | Source lines not executed |

These metrics help developers locate areas where tests are missing.

# 🗁 Configuring Coverage in Jest

Coverage settings can be configured in `jest.config.ts`.

```typescript
import type { Config } from "jest";

const config: Config = {
  collectCoverage: true,

  collectCoverageFrom: [
    "src/**/*.ts",
    "!src/main.ts",
    "!src/**/*.module.ts",
    "!src/**/*.dto.ts",
  ],

  coverageDirectory: "coverage",

  coverageReporters: [
    "text",
    "html",
    "lcov",
  ],

  coverageThreshold: {
    global: {
      statements: 80,
      branches: 75,
      functions: 80,
      lines: 80,
    },
  },
};

export default config;
```

**Important configuration options:**

* `collectCoverage`: Enables coverage collection.
* `collectCoverageFrom`: Specifies which source files should be measured.
* `coverageDirectory`: Specifies the output directory.
* `coverageReporters`: Defines report formats.
* `coverageThreshold`: Defines minimum coverage requirements.

Coverage exclusions should be deliberate. Excluding files merely to improve the reported percentage produces misleading results.

# 🗁 Coverage Report Formats

Jest supports several report formats.

| Reporter | Purpose |
| --- | --- |
| `text` | Displays coverage in the terminal |
| `html` | Generates a browser-readable report |
| `lcov` | Generates LCOV data for coverage integrations |
| `json` | Generates machine-readable coverage data |
| `text-summary` | Displays a compact summary |

Generate an HTML report:

```bash
npx jest --coverage --coverageReporters=html
```

Open:

```text
coverage/lcov-report/index.html
```

The HTML report provides a detailed view of covered and uncovered source lines.

# 🗁 Code Coverage with Vitest

Vitest also supports coverage reporting.

Install a coverage provider:

```bash
npm install -D @vitest/coverage-v8
```

Configure coverage in `vitest.config.ts`:

```typescript
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    coverage: {
      enabled: true,
      provider: "v8",
      reporter: [
        "text",
        "html",
        "lcov",
      ],
      include: [
        "src/**/*.ts",
      ],
      exclude: [
        "src/**/*.test.ts",
      ],
    },
  },
});
```

Run:

```bash
npx vitest run --coverage
```

Vitest supports both V8-based and Istanbul-based coverage providers, depending on the installed package and configuration.

# 🗁 Code Coverage with Istanbul and c8

JavaScript and TypeScript projects commonly use two coverage technologies.

**Istanbul**

Istanbul instruments JavaScript code to collect coverage information.

It is commonly used through tools such as `nyc` and Jest's Istanbul-based coverage provider.

**c8**

c8 collects coverage using the V8 JavaScript engine's built-in coverage capabilities.

It is commonly used with Node.js test runners and other JavaScript testing environments.

Example using c8:

```bash
npm install --save-dev c8
```

Run tests:

```bash
npx c8 node --test
```

Generate an HTML report:

```bash
npx c8 --reporter=html node --test
```

Both approaches help measure code execution, but their instrumentation and reporting mechanisms differ.

# 🗁 Setting Coverage Thresholds

A coverage threshold defines the minimum percentage of coverage required for a test suite to pass.

Example:

```typescript
coverageThreshold: {
  global: {
    statements: 80,
    branches: 75,
    functions: 80,
    lines: 80,
  },
}
```

If coverage falls below a configured threshold, the test command fails.

Coverage thresholds can also be configured for specific files or directories.

Example:

```typescript
coverageThreshold: {
  global: {
    statements: 75,
  },

  "./src/services/payment.service.ts": {
    statements: 95,
    branches: 90,
  },
}
```

This applies stricter requirements to critical payment logic.

Thresholds should reflect application risk and testing priorities rather than arbitrary targets.

# 🗁 What Is 100% Test Coverage?

100% coverage means that all code elements measured by a particular coverage metric have been executed.

For example:

* 100% statement coverage means all measured executable statements ran.
* 100% branch coverage means all measured decision outcomes ran.
* 100% function coverage means all measured functions were called.
* 100% line coverage means all measured executable lines ran.

It does not necessarily mean:

* Every possible input was tested.
* Every business rule is correct.
* Every edge case was covered.
* Every integration works.
* Every security vulnerability was detected.
* Every production failure scenario was tested.

100% coverage can be valuable for small, critical components, but pursuing it everywhere can create unnecessary maintenance costs.

# 🗁 Practical Coverage Strategy

A useful coverage strategy prioritizes code based on risk and business importance.

**High-priority components**

Aim for thorough behavioral and branch coverage in:

* Authentication and authorization.
* Payment processing.
* Financial calculations.
* Data validation.
* Access-control policies.
* Inventory management.
* Transaction handling.
* Security-sensitive operations.

**Medium-priority components**

Maintain good coverage for:

* Business services.
* Repository coordination.
* API request processing.
* Background job logic.
* Event handlers.
* Data transformation.

**Lower-priority components**

Focus on meaningful behavior rather than arbitrary coverage targets for:

* Simple configuration files.
* Generated code.
* Framework boilerplate.
* Trivial getters and setters.
* Thin wrappers with no meaningful logic.

These components should not automatically be excluded. The decision should depend on whether testing them provides meaningful value.

# 🗁 Identifying Untested Code

Coverage reports help identify code that tests do not execute.

Suppose a service contains:

```typescript
function calculateShipping(
  orderTotal: number,
  isExpress: boolean,
) {
  if (orderTotal >= 100) {
    return 0;
  }

  if (isExpress) {
    return 20;
  }

  return 10;
}
```

A test that only executes the first condition leaves other behavior untested.

A more complete test suite:

```typescript
describe("calculateShipping", () => {
  it("should provide free shipping for orders of 100 or more", () => {
    expect(calculateShipping(150, false)).toBe(0);
  });

  it("should charge express shipping for smaller orders", () => {
    expect(calculateShipping(50, true)).toBe(20);
  });

  it("should charge standard shipping for smaller orders", () => {
    expect(calculateShipping(50, false)).toBe(10);
  });
});
```

These tests exercise all three outcomes.

Coverage reports can help reveal missing execution paths, but developers must still determine whether the assertions validate the correct behavior.

# 🗁 Coverage in CI/CD Pipelines

Coverage collection can be integrated into continuous integration pipelines.

A typical workflow:

```text
Developer Pushes Code
         |
         v
     Install Dependencies
         |
         v
       Run Tests
         |
         v
   Collect Coverage
         |
         v
  Evaluate Thresholds
         |
      +--+--+
      |     |
      v     v
    Pass   Fail
      |     |
      v     v
   Continue Stop Pipeline
   Pipeline
```

Example GitHub Actions workflow:

```yaml
name: Backend Tests

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests with coverage
        run: npm run test:coverage
```

When Jest coverage thresholds are configured, a failed threshold causes the command to return a non-zero exit code, allowing CI to reject the pipeline.

Coverage reports can also be uploaded to external reporting services for historical tracking and pull request analysis.

# 🗁 Coverage Trends and Quality Gates

A single coverage percentage provides only a snapshot of the current test suite.

Tracking coverage over time provides more useful information.

For example:

| Release | Statement coverage |
| --- | ---: |
| Version 1.0 | 62% |
| Version 1.1 | 70% |
| Version 1.2 | 76% |
| Version 1.3 | 84% |

A quality gate can prevent new code from reducing coverage below an agreed threshold.

A practical approach is to:

* Establish a baseline for existing code.
* Set reasonable minimum thresholds.
* Require tests for newly introduced business logic.
* Increase thresholds gradually.
* Enforce stricter coverage for critical modules.
* Review coverage changes during pull requests.

This approach is often more sustainable than requiring an existing large codebase to immediately reach an arbitrary percentage.

# 🗁 Mutation Testing

Mutation testing evaluates the effectiveness of a test suite by intentionally introducing small changes into the source code.

These changes are called mutations.

For example:

Original implementation:

```typescript
function isAdult(age: number) {
  return age >= 18;
}
```

Mutated implementation:

```typescript
function isAdult(age: number) {
  return age > 18;
}
```

A test suite that checks only age 20 may pass against both implementations.

A test for age 18 should detect the mutation.

If the test fails after the mutation, the mutation is considered killed.

If the test still passes, the mutation survived.

This indicates that the tests may not adequately distinguish correct behavior from the modified behavior.

**Mutation score:**

\[
\text{Mutation Score} =
\frac{\text{Killed Mutants}}{\text{Total Non-Equivalent Mutants}}
\times 100
\]

Mutation testing provides information about test effectiveness that ordinary code coverage cannot provide.

Popular JavaScript and TypeScript mutation-testing tools include:

* Stryker Mutator.
* Stryker Jest Runner.
* Stryker Vitest Runner.

Install Stryker:

```bash
npm install --save-dev @stryker-mutator/core @stryker-mutator/jest-runner
```

Initialize its configuration:

```bash
npx stryker init
```

Run mutation testing:

```bash
npx stryker run
```

Mutation testing can be computationally expensive, so it is often applied selectively to critical modules.

# 🗁 Common Mistakes

**Chasing 100% coverage**

Adding meaningless tests solely to increase coverage creates maintenance overhead without necessarily improving quality.

**Ignoring branch coverage**

A function may have 100% statement coverage while important decision outcomes remain untested.

**Writing tests without assertions**

Executing code without checking results increases coverage but provides little confidence.

**Excluding too much code**

Excluding important files makes coverage reports misleading.

**Testing implementation details**

Tests that are tightly coupled to internal implementation may break during harmless refactoring.

**Ignoring untested edge cases**

A high percentage does not guarantee that boundary conditions, invalid inputs, and failure scenarios have been tested.

**Treating coverage as a quality score**

Coverage is one useful metric among many, not a complete measurement of software quality.

# 🗁 Best Practices

* Measure statement, function, and branch coverage.
* Prioritize meaningful tests over percentage targets.
* Focus on business-critical and security-sensitive logic.
* Test both successful and unsuccessful execution paths.
* Include boundary conditions and edge cases.
* Use coverage reports to identify missing tests.
* Configure realistic coverage thresholds.
* Integrate coverage checks into CI/CD.
* Monitor coverage trends over time.
* Avoid unnecessary coverage exclusions.
* Use mutation testing to evaluate assertion effectiveness.
* Combine coverage metrics with code reviews, integration tests, and end-to-end testing.

# 🗁 Practical Exercise

Create a backend utility module containing:

* `calculateDiscount()`
* `calculateShipping()`
* `validateEmail()`
* `isAuthorized()`
* `calculateOrderTotal()`

Your tasks:

* Write unit tests for every function.
* Generate a Jest coverage report.
* Identify untested statements and branches.
* Add tests for boundary values.
* Add tests for invalid inputs.
* Configure global coverage thresholds.
* Configure stricter thresholds for financial calculations.
* Integrate coverage into a GitHub Actions workflow.
* Intentionally remove an important assertion and observe whether coverage changes.
* Introduce a mutation and determine whether your tests detect it.

# 🗁 Knowledge Check

* What is test coverage?
* What is the difference between statement and branch coverage?
* How does function coverage work?
* Why does 100% coverage not guarantee correct software?
* How can Jest generate coverage reports?
* What is a coverage threshold?
* Why should critical business logic have stricter testing requirements?
* What is mutation testing?
* What is a killed mutant?
* How can coverage checks be integrated into CI/CD?
* Why should coverage be treated as a diagnostic metric rather than a complete quality measurement?

# 🗁 Key Takeaways

* Test coverage measures how much code is executed by automated tests.
* Common metrics include statement, line, function, branch, condition, and path coverage.
* Branch coverage helps reveal untested decision outcomes.
* Jest and Vitest provide built-in coverage reporting.
* Coverage thresholds can enforce minimum testing requirements.
* High coverage does not guarantee meaningful assertions or defect detection.
* Mutation testing helps evaluate whether tests detect incorrect behavior.
* Critical business logic deserves stronger testing than arbitrary percentage targets.
* Coverage is most useful when combined with integration testing, code review, and other quality practices.

# 🗁 Further Reading

* [Jest — Code Coverage](https://jestjs.io/docs/configuration#collectcoverage-boolean)
* [Vitest — Coverage](https://vitest.dev/guide/coverage)
* [Istanbul — JavaScript Code Coverage](https://istanbul.js.org/)
* [c8 — Native V8 Code Coverage](https://github.com/bcoe/c8)
* [Stryker Mutator](https://stryker-mutator.io/)
* [Google Testing Blog](https://testing.googleblog.com/)
