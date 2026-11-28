# Test Coverage

Test coverage is a software testing metric that measures how much of an application's source code is executed by automated tests.

It helps developers understand which parts of the codebase are exercised by tests and which parts may need additional testing.

For example, consider an application containing 100 executable statements.

If automated tests execute 80 of those statements, the statement coverage is 80%.

However, high test coverage does not automatically mean that an application is well tested. Coverage measures code execution, not whether tests verify the correct behavior.

# 🗁 Why Test Coverage Matters

Test coverage helps development teams:

* Identify untested code.
* Find potentially overlooked application logic.
* Evaluate testing completeness.
* Detect missing test scenarios.
* Improve regression testing.
* Monitor testing progress.
* Identify risky areas of the codebase.

Consider a function:

```ts
function calculateDiscount(
  price: number,
  discount: number,
) {
  if (discount > 0) {
    return price - (price * discount) / 100;
  }

  return price;
}
```

A test that only checks a positive discount executes the first branch.

```ts
import {
  describe,
  it,
  expect,
} from "vitest";

describe("calculateDiscount", () => {
  it("calculates discounted price", () => {
    expect(
      calculateDiscount(100, 20),
    ).toBe(80);
  });
});
```

The function's behavior when the discount is zero or negative remains untested.

Coverage analysis helps reveal this gap.

# 🗁 Understanding Code Coverage

Code coverage is usually expressed as a percentage.

\[
\text{Coverage} =
\frac{\text{Executed Code Units}}
{\text{Total Code Units}}
\times 100
\]

The meaning of a code unit depends on the coverage metric.

Common coverage metrics include:

* Statement coverage.
* Line coverage.
* Function coverage.
* Branch coverage.
* Condition coverage.
* Path coverage.

Each metric measures a different aspect of test execution.

# 🗁 Statement Coverage

Statement coverage measures how many executable statements are executed during testing.

Example:

```ts
function getStatus(age: number) {
  const isAdult = age >= 18;

  if (isAdult) {
    return "Adult";
  }

  return "Minor";
}
```

A test with an adult age executes:

* The variable declaration.
* The condition.
* The adult return statement.

It does not execute the minor return statement.

The function therefore does not have complete statement coverage.

Add another test:

```ts
expect(getStatus(25)).toBe("Adult");

expect(getStatus(15)).toBe("Minor");
```

Both return statements are now executed.

# 🗁 Line Coverage

Line coverage measures how many executable source-code lines are executed.

Example:

```ts
function greet(name: string) {
  const message = `Hello, ${name}`;

  console.log(message);

  return message;
}
```

A test calling `greet("John")` executes all executable lines.

Line coverage is easy to understand, but it does not necessarily indicate whether all logical conditions have been tested.

Multiple statements can exist on the same line, and one executed line does not guarantee that every statement or branch has been exercised.

# 🗁 Function Coverage

Function coverage measures how many functions are called during testing.

Example:

```ts
function add(a: number, b: number) {
  return a + b;
}

function subtract(a: number, b: number) {
  return a - b;
}

function multiply(a: number, b: number) {
  return a * b;
}
```

Suppose tests call only `add()` and `subtract()`.

Then:

* Total functions: 3.
* Executed functions: 2.
* Function coverage: approximately 66.67%.

Function coverage helps identify functions that have not been exercised.

However, calling a function does not mean all its possible behaviors have been tested.

# 🗁 Branch Coverage

Branch coverage measures whether each possible decision outcome has been executed.

Consider:

```ts
function getAccessLevel(isAdmin: boolean) {
  if (isAdmin) {
    return "Admin";
  }

  return "User";
}
```

The conditional has two possible outcomes:

* `true`: Admin.
* `false`: User.

Testing only the administrator scenario covers one branch.

```ts
expect(getAccessLevel(true)).toBe("Admin");
```

Add the second scenario:

```ts
expect(getAccessLevel(false)).toBe("User");
```

Now both branches are covered.

Branch coverage is particularly useful for conditional logic.

# 🗁 Condition Coverage

Condition coverage measures whether individual Boolean conditions evaluate to both `true` and `false`.

Consider:

```ts
function canAccess(
  isLoggedIn: boolean,
  isAdmin: boolean,
) {
  return isLoggedIn && isAdmin;
}
```

There are two individual conditions:

* `isLoggedIn`.
* `isAdmin`.

A useful test set includes:

```ts
expect(canAccess(true, true)).toBe(true);

expect(canAccess(true, false)).toBe(false);

expect(canAccess(false, true)).toBe(false);
```

Both conditions evaluate to `true` and `false` across the tests.

Condition coverage is different from branch coverage because it focuses on individual Boolean expressions rather than only the overall decision outcome.

# 🗁 Path Coverage

Path coverage measures whether possible execution paths through a function have been tested.

Consider:

```ts
function calculateShipping(
  isMember: boolean,
  orderTotal: number,
) {
  if (isMember) {
    return 0;
  }

  if (orderTotal >= 100) {
    return 0;
  }

  return 10;
}
```

Possible execution paths include:

* Member: free shipping.
* Non-member with an order of at least 100: free shipping.
* Non-member with an order below 100: shipping fee.

Example tests:

```ts
expect(
  calculateShipping(true, 50),
).toBe(0);

expect(
  calculateShipping(false, 150),
).toBe(0);

expect(
  calculateShipping(false, 50),
).toBe(10);
```

All three paths are exercised.

Path coverage can become expensive because the number of execution paths may grow rapidly with nested conditions and loops.

For complex systems, achieving complete path coverage may be impractical.

# 🗁 Comparing Coverage Metrics

| Metric | What It Measures | Main Question |
| --- | --- | --- |
| Statement | Executed statements | Did this statement run? |
| Line | Executed lines | Did this line run? |
| Function | Called functions | Was this function called? |
| Branch | Decision outcomes | Were both decision outcomes tested? |
| Condition | Boolean conditions | Did each condition evaluate both ways? |
| Path | Execution paths | Were possible execution paths tested? |

A project should choose coverage metrics that provide useful insight into its application.

Branch coverage is particularly valuable for applications with substantial conditional logic.

# 🗁 Understanding Coverage Reports

A coverage report summarizes the results of test execution.

A typical report might look like this:

```text
File                  % Stmts   % Branch   % Funcs   % Lines
----------------------------------------------------------------
src/services/user.ts    100       80        100       100
src/utils/format.ts      90       75         80        90
src/components/Modal.ts  85       60         90        85
----------------------------------------------------------------
All files                92       72         90        92
```

Coverage reports commonly include:

* Statements.
* Branches.
* Functions.
* Lines.
* Uncovered source locations.

An uncovered line or branch can indicate a missing test scenario.

However, developers should inspect the actual source code and tests before deciding what needs improvement.

# 🗁 Measuring Coverage with Vitest

Vitest supports code coverage through coverage providers.

Two commonly available providers are:

* V8.
* Istanbul.

V8 uses JavaScript engine coverage information.

Istanbul uses instrumentation-based coverage collection.

Install the V8 coverage provider:

```bash
npm install -D @vitest/coverage-v8
```

The provider version should match the installed Vitest version.

# 🗁 Configuring Vitest Coverage

Update `vitest.config.ts`:

```ts
import {
  defineConfig,
} from "vitest/config";

import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],

  test: {
    environment: "jsdom",

    coverage: {
      provider: "v8",

      reporter: [
        "text",
        "html",
        "lcov",
      ],

      include: [
        "src/**/*.{ts,tsx}",
      ],

      exclude: [
        "src/**/*.test.{ts,tsx}",
        "src/**/*.spec.{ts,tsx}",
        "src/test/**",
      ],
    },
  },
});
```

Important configuration options:

| Option | Purpose |
| --- | --- |
| `provider` | Coverage collection engine |
| `reporter` | Report output formats |
| `include` | Files considered for coverage |
| `exclude` | Files excluded from coverage |
| `thresholds` | Minimum coverage requirements |
| `all` | Include eligible untested files in coverage analysis |

Coverage configuration should reflect the actual structure of the project.

Without appropriate file inclusion, coverage may look better than it really is because untested source files might not be included.

# 🗁 Running Coverage Tests

Run tests with coverage:

```bash
npx vitest run --coverage
```

Run coverage in watch mode:

```bash
npx vitest --coverage
```

Generate a report using the configured reporters.

A typical output includes:

```text
Coverage report from v8

File                  % Stmts   % Branch   % Funcs   % Lines
----------------------------------------------------------------
src/utils/math.ts       100       100       100       100
src/services/user.ts     80        75        80        80
----------------------------------------------------------------
All files                90        87        90        90
```

The exact output depends on the executed tests and coverage configuration.

# 🗁 Understanding Coverage Report Formats

Vitest supports multiple coverage reporters.

| Reporter | Description |
| --- | --- |
| `text` | Displays coverage in the terminal |
| `html` | Generates an interactive HTML report |
| `lcov` | Generates LCOV data for external tools |
| `json` | Generates JSON coverage information |
| `json-summary` | Generates a summary JSON report |

For example:

```ts
coverage: {
  reporter: [
    "text",
    "html",
    "lcov",
  ],
},
```

The HTML report is particularly useful when investigating uncovered lines and branches.

After generating coverage, open the generated report:

```text
coverage/index.html
```

The report directory and file depend on the configured output directory.

# 🗁 Setting Coverage Thresholds

Coverage thresholds enforce minimum coverage requirements.

Example:

```ts
coverage: {
  provider: "v8",

  thresholds: {
    statements: 80,
    branches: 75,
    functions: 80,
    lines: 80,
  },
},
```

With this configuration, coverage below the configured minimum causes the coverage run to fail.

Thresholds can also be configured for specific files or directories.

Example:

```ts
coverage: {
  thresholds: {
    global: {
      statements: 80,
      branches: 75,
      functions: 80,
      lines: 80,
    },

    "src/services/": {
      statements: 90,
      branches: 85,
      functions: 90,
      lines: 90,
    },
  },
},
```

This makes it possible to require stricter coverage for important application areas.

Coverage thresholds should be introduced gradually when working with an existing codebase.

# 🗁 Understanding Untested Code

Consider a utility function:

```ts
export function calculateTax(
  amount: number,
  taxRate: number,
) {
  if (amount <= 0) {
    return 0;
  }

  if (taxRate < 0) {
    throw new Error("Invalid tax rate");
  }

  return amount * (taxRate / 100);
}
```

A basic test might cover only the normal scenario:

```ts
import {
  describe,
  it,
  expect,
} from "vitest";

import { calculateTax } from "./tax";

describe("calculateTax", () => {
  it("calculates tax", () => {
    expect(
      calculateTax(100, 10),
    ).toBe(10);
  });
});
```

Several important scenarios remain untested:

* Zero amount.
* Negative amount.
* Negative tax rate.
* Zero tax rate.
* Invalid combinations of inputs.

A more complete test suite:

```ts
describe("calculateTax", () => {
  it("calculates tax correctly", () => {
    expect(
      calculateTax(100, 10),
    ).toBe(10);
  });

  it("returns zero for a zero amount", () => {
    expect(
      calculateTax(0, 10),
    ).toBe(0);
  });

  it("returns zero for a negative amount", () => {
    expect(
      calculateTax(-100, 10),
    ).toBe(0);
  });

  it("throws for a negative tax rate", () => {
    expect(() => {
      calculateTax(100, -10);
    }).toThrow("Invalid tax rate");
  });

  it("returns zero for a zero tax rate", () => {
    expect(
      calculateTax(100, 0),
    ).toBe(0);
  });
});
```

This improves both code coverage and behavioral verification.

# 🗁 Coverage and Test Quality

High coverage does not guarantee high-quality tests.

Consider:

```ts
function add(a: number, b: number) {
  return a + b;
}
```

A test might execute the function without verifying the result:

```ts
it("calls add", () => {
  add(10, 20);
});
```

The function receives 100% function and statement coverage.

However, the test does not verify whether the calculation is correct.

A meaningful test asserts the expected result:

```ts
it("adds two numbers", () => {
  expect(add(10, 20)).toBe(30);
});
```

The distinction is important:

* Coverage measures execution.
* Assertions verify behavior.
* Test quality determines whether meaningful failures are detected.

Coverage should be used as an indicator, not as the sole measure of testing quality.

# 🗁 Code Coverage vs Test Coverage

These terms are related but not identical.

**Code coverage**

Measures how much application code is executed by tests.

**Test coverage**

Can refer more broadly to how thoroughly requirements, features, scenarios, and behaviors are tested.

For example, an application might have excellent code coverage while missing important business scenarios.

Consider an authentication system:

* Login success is tested.
* Login failure is tested.
* Password validation is tested.
* Account lockout is not tested.
* Session expiration is not tested.
* Role-based access is not tested.

The source code might have high coverage, but important functional requirements remain insufficiently tested.

# 🗁 Requirements Coverage

Requirements coverage measures how many specified requirements have corresponding tests.

Suppose an application has these requirements:

| Requirement | Test Exists |
| --- | --- |
| User can register | Yes |
| User can log in | Yes |
| User can reset password | Yes |
| Admin can manage users | No |
| User can update profile | Yes |

Four of five requirements have corresponding tests.

\[
\text{Requirements Coverage}
=

\frac{4}{5}\times100
=

80\%
\]

Requirements coverage helps teams verify that important business requirements are represented in their test suites.

It is different from source-code coverage because it focuses on functional expectations rather than executed code.

# 🗁 Coverage for React Applications

React applications contain several types of testable code:

* Utility functions.
* Custom hooks.
* Components.
* Event handlers.
* Conditional rendering.
* Form validation.
* State transitions.
* API integration.
* Error handling.

Coverage should include meaningful application behavior.

Example component:

```tsx
type StatusProps = {
  status: "loading" | "success" | "error";
};

export function StatusMessage({
  status,
}: StatusProps) {
  if (status === "loading") {
    return <p>Loading...</p>;
  }

  if (status === "error") {
    return <p role="alert">Something went wrong</p>;
  }

  return <p>Data loaded successfully</p>;
}
```

A good test suite should cover all three states:

```tsx
import {
  describe,
  it,
  expect,
} from "vitest";

import {
  render,
  screen,
} from "@testing-library/react";

import { StatusMessage } from "./StatusMessage";

describe("StatusMessage", () => {
  it("displays loading state", () => {
    render(
      <StatusMessage status="loading" />,
    );

    expect(
      screen.getByText("Loading..."),
    ).toBeInTheDocument();
  });

  it("displays error state", () => {
    render(
      <StatusMessage status="error" />,
    );

    expect(
      screen.getByRole("alert"),
    ).toHaveTextContent("Something went wrong");
  });

  it("displays success state", () => {
    render(
      <StatusMessage status="success" />,
    );

    expect(
      screen.getByText("Data loaded successfully"),
    ).toBeInTheDocument();
  });
});
```

Testing all meaningful states improves confidence in conditional rendering.

# 🗁 Coverage for Custom Hooks

Custom hooks often contain reusable application logic.

For example:

```ts
import {
  useState,
} from "react";

export function useCounter() {
  const [count, setCount] = useState(0);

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

Tests should cover both exposed operations.

```ts
import {
  describe,
  it,
  expect,
} from "vitest";

import {
  renderHook,
  act,
} from "@testing-library/react";

import { useCounter } from "./useCounter";

describe("useCounter", () => {
  it("increments the counter", () => {
    const { result } = renderHook(
      () => useCounter(),
    );

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });

  it("decrements the counter", () => {
    const { result } = renderHook(
      () => useCounter(),
    );

    act(() => {
      result.current.decrement();
    });

    expect(result.current.count).toBe(-1);
  });
});
```

Coverage can help identify untested operations and conditional behavior within custom hooks.

# 🗁 Coverage Exclusions

Some files may not provide meaningful coverage information.

Examples include:

* Test setup files.
* Generated code.
* Type declaration files.
* Build configuration.
* Automatically generated clients.
* Framework entry points with no meaningful application logic.

Coverage exclusions should be deliberate.

Example:

```ts
coverage: {
  exclude: [
    "**/*.d.ts",
    "**/*.config.ts",
    "**/generated/**",
    "**/*.test.ts",
    "**/*.spec.ts",
  ],
},
```

Do not exclude difficult or poorly tested application code simply to improve the coverage percentage.

Excessive exclusions make coverage reports misleading.

# 🗁 Coverage in CI/CD

Coverage should be monitored as part of the continuous integration process.

A typical workflow:

```text
Developer Pushes Changes
          |
          v
      CI Pipeline
          |
          v
       Run Tests
          |
          v
    Collect Coverage
          |
          v
   Check Thresholds
          |
     +----+----+
     |         |
    Pass      Fail
     |         |
     v         v
 Continue    Report
 Pipeline    Failure
```

Example GitHub Actions step:

```yaml
name: Test and Coverage

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests with coverage
        run: npx vitest run --coverage

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 14
```

The coverage provider must be installed and configured in the project.

A pipeline can also publish coverage to external reporting services.

# 🗁 Coverage Reporting Services

External tools can collect, visualize, and track coverage information across development workflows.

Examples include:

* <Entity value="Codecov" category="software" disambig="Code coverage reporting and analytics platform"/>.
* <Entity value="Coveralls" category="software" disambig="Automated code coverage reporting service"/>.
* <Entity value="SonarQube" category="software" disambig="Code quality and security analysis platform"/>.

These tools can help teams:

* Track coverage trends.
* Compare pull requests.
* Identify coverage decreases.
* Analyze uncovered files.
* Enforce quality policies.
* Publish reports.

Coverage services generally consume generated reports such as LCOV rather than executing tests themselves.

# 🗁 Understanding Coverage Targets

There is no universal coverage percentage that guarantees software quality.

Different applications have different testing requirements.

A project might establish targets such as:

| Metric | Example Target |
| --- | ---: |
| Statements | 80% |
| Branches | 75% |
| Functions | 80% |
| Lines | 80% |

These are illustrative targets, not industry-wide requirements.

A more useful strategy is to prioritize coverage based on risk.

**Critical business logic**

Examples:

* Payment calculations.
* Authentication decisions.
* Authorization rules.
* Financial operations.
* Data validation.

These areas deserve strong behavioral testing.

**Standard application logic**

Examples:

* Form state.
* Search behavior.
* Sorting.
* Filtering.
* UI state transitions.

These should have appropriate unit and component coverage.

**Low-risk presentation code**

Examples:

* Simple static layouts.
* Decorative elements.
* Noninteractive presentation components.

These may not need extensive testing.

The objective is meaningful confidence, not an arbitrary percentage.

# 🗁 Coverage Improvement Strategies

When coverage is low, improve it systematically.

**Identify uncovered areas**

Use the HTML report to locate uncovered files, statements, and branches.

**Understand the behavior**

Review the source code and identify what each uncovered section is supposed to do.

**Add meaningful test scenarios**

Write tests for expected behavior, edge cases, and failure conditions.

**Prioritize critical modules**

Start with authentication, business rules, data transformations, and important application workflows.

**Avoid artificial coverage**

Do not write tests that execute code without meaningful assertions.

**Review coverage changes**

Investigate sudden coverage decreases during code reviews.

**Keep reports accurate**

Include relevant source files and exclude only genuinely irrelevant files.

# 🗁 Common Test Coverage Mistakes

**Treating 100% coverage as proof of quality**

Complete execution coverage does not guarantee correct behavior.

**Writing tests only to increase percentages**

Tests without meaningful assertions provide little confidence.

**Ignoring branch coverage**

A function may be executed while important decision outcomes remain untested.

**Excluding difficult files**

Excluding complex application logic can make reports misleading.

**Ignoring business requirements**

Source-code coverage does not prove that all required features are tested.

**Testing implementation details**

Tests should verify behavior rather than internal implementation unnecessarily.

**Chasing coverage without risk analysis**

Critical business operations deserve more attention than trivial presentation code.

# 🗁 Practical Exercises

**Exercise: Statement coverage**

Create a utility function with multiple statements.

* Write tests for its normal behavior.
* Inspect statement coverage.
* Identify unexecuted statements.

**Exercise: Branch coverage**

Create a function with multiple conditional branches.

* Test each decision outcome.
* Compare branch coverage before and after adding tests.

**Exercise: Condition coverage**

Create a function with multiple Boolean conditions.

* Test each condition as both true and false.
* Observe how condition coverage differs from branch coverage.

**Exercise: React component coverage**

Create a component with loading, success, and error states.

* Write tests for each state.
* Generate a coverage report.
* Inspect uncovered branches.

**Exercise: Coverage thresholds**

Configure minimum statement, branch, function, and line coverage.

* Run the test suite.
* Intentionally lower coverage.
* Verify that the coverage command fails.

**Exercise: CI coverage reporting**

Configure GitHub Actions to:

* Run Vitest.
* Generate coverage.
* Upload the report.
* Enforce coverage thresholds.

**Exercise: Requirements coverage**

Create a feature requirements list.

* Map each requirement to one or more tests.
* Identify missing scenarios.
* Compare requirements coverage with code coverage.

# 🗁 Key Takeaways

* Test coverage measures how much source code is executed during testing.
* Statement, line, function, branch, condition, and path coverage measure different aspects of execution.
* Branch coverage helps reveal untested decision outcomes.
* Vitest supports coverage collection through V8 and Istanbul providers.
* HTML and LCOV reports help analyze and share coverage results.
* Coverage thresholds can enforce minimum testing requirements.
* High code coverage does not guarantee high-quality tests.
* Requirements coverage measures whether functional expectations have corresponding tests.
* Coverage should guide testing improvements rather than become the only measure of quality.
* Prioritize critical business logic and meaningful application behavior.
