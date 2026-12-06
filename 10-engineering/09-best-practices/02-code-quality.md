# Code Quality

Code quality describes how well source code satisfies functional requirements while remaining understandable, reliable, secure, efficient, testable, and maintainable.

High-quality code does more than produce the correct output. It should also be easy for developers to understand, modify, verify, and extend without introducing unnecessary defects.

Code quality is influenced by several factors:

* Readability.
* Correctness.
* Maintainability.
* Reliability.
* Testability.
* Performance.
* Security.
* Consistency.
* Simplicity.
* Reusability.

Code quality is not determined by a single metric or tool. It requires a combination of engineering practices, automated checks, code reviews, testing, and continuous improvement.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the dimensions of code quality.
* Identify characteristics of high-quality code.
* Apply consistent coding standards.
* Measure code quality using meaningful metrics.
* Use static analysis and automated quality checks.
* Recognize code quality problems.
* Improve code through refactoring and testing.
* Establish practical quality gates in development workflows.

# 🗁 Characteristics of High-Quality Code

### 🖆 Readability

Readable code communicates its intent clearly.

Developers should be able to understand what a component does without spending unnecessary time investigating its implementation.

Example:

```typescript
// Difficult to understand
function calc(a: number, b: number) {
  return a * b * 0.15;
}

// Clearer implementation
function calculateTax(
  price: number,
  taxRate: number
): number {
  return price * taxRate;
}
```

Readable code generally uses:

* Meaningful names.
* Consistent formatting.
* Small, focused functions.
* Clear control flow.
* Appropriate comments.
* Predictable conventions.

### 🖆 Correctness

Correct code behaves according to its requirements and contracts.

Correctness includes:

* Producing expected results.
* Handling valid inputs.
* Rejecting invalid inputs appropriately.
* Preserving business rules.
* Handling boundary conditions.
* Maintaining data integrity.

Example:

```typescript
function calculateDiscount(
  price: number,
  percentage: number
): number {
  if (price < 0) {
    throw new Error("Price cannot be negative");
  }

  if (percentage < 0 || percentage > 100) {
    throw new Error("Invalid discount percentage");
  }

  return price * (1 - percentage / 100);
}
```

### 🖆 Maintainability

Maintainable code can be modified without requiring excessive effort or introducing widespread regressions.

Characteristics include:

* Clear module boundaries.
* Low unnecessary coupling.
* High cohesion.
* Consistent conventions.
* Automated tests.
* Understandable dependencies.
* Appropriate documentation.

### 🖆 Reliability

Reliable code behaves consistently under expected operating conditions and handles failures appropriately.

It should account for:

* Network failures.
* Database errors.
* Invalid input.
* Resource exhaustion.
* Concurrent operations.
* Unexpected external responses.

### 🖆 Testability

Testable code makes it practical to verify behavior independently.

Good testability is supported by:

* Small responsibilities.
* Explicit dependencies.
* Deterministic behavior.
* Clear interfaces.
* Controlled side effects.
* Isolated business logic.

### 🖆 Performance

Efficient code uses computational and system resources appropriately.

Consider:

* Time complexity.
* Space complexity.
* Database query efficiency.
* Network communication.
* Memory allocation.
* I/O operations.
* Concurrency and parallelism.

Performance improvements should be guided by measurements rather than assumptions.

### 🖆 Security

Secure code protects data, users, services, and infrastructure against misuse and attacks.

Important practices include:

* Input validation.
* Output encoding.
* Authentication.
* Authorization.
* Secure dependency management.
* Safe secret handling.
* Parameterized database queries.
* Appropriate error responses.

# 🗁 Code Quality Attributes

### 🖆 Quality Attribute Overview

| Attribute | Description |
|---|---|
| Correctness | Meets functional requirements |
| Readability | Easy to understand |
| Maintainability | Easy to modify |
| Reliability | Behaves consistently |
| Testability | Easy to verify |
| Performance | Uses resources efficiently |
| Security | Resists unauthorized or unsafe behavior |
| Portability | Works across intended environments |
| Reusability | Can be used in multiple appropriate contexts |
| Consistency | Follows established conventions |

### 🖆 Quality Attributes Can Conflict

Some quality attributes require trade-offs.

For example:

* Caching can improve performance but introduce invalidation complexity.
* Strong abstraction can improve testability but increase indirection.
* Extensive logging can improve observability but increase storage and processing costs.
* Strict validation can improve safety but requires careful handling of legitimate edge cases.

Good engineering balances these attributes according to system requirements.

# 🗁 Coding Standards

### 🖆 What Are Coding Standards?

Coding standards are agreed-upon rules and conventions that guide how source code should be written.

They help developers maintain consistency across a codebase.

Common standards include:

* Naming conventions.
* Formatting rules.
* File organization.
* Import ordering.
* Type definitions.
* Error handling.
* Comment conventions.
* Function design.
* Testing conventions.

### 🖆 Naming Conventions

Use descriptive names that communicate purpose.

```typescript
// Poor naming
const x = 500;
const d = 0.15;

// Better naming
const productPrice = 500;
const discountRate = 0.15;
```

### 🖆 Consistent Formatting

Formatting should be predictable throughout the project.

```typescript
function createProduct(
  name: string,
  price: number
): Product {
  return {
    name,
    price
  };
}
```

Automated formatters can enforce these conventions.

### 🖆 Consistent Error Handling

Use predictable error types and handling patterns.

```typescript
class NotFoundError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "NotFoundError";
  }
}
```

### 🖆 Establishing Team Standards

A team should document:

* Language-specific conventions.
* Formatting requirements.
* Linting rules.
* Testing expectations.
* Pull request requirements.
* Commit conventions.
* Security practices.

Standards should be practical and consistently enforced.

# 🗁 Static Code Analysis

### 🖆 What Is Static Analysis?

Static code analysis examines source code without executing the application.

It can detect potential problems before runtime.

Common findings include:

* Unused variables.
* Undefined identifiers.
* Type errors.
* Suspicious expressions.
* Unreachable code.
* Security vulnerabilities.
* Complexity issues.
* Inconsistent coding patterns.

### 🖆 Example

```typescript
function calculateTotal(price: number) {
  const taxRate = 0.15;
  const unusedValue = 100;

  return price * (1 + taxRate);
}
```

A static analysis tool may identify `unusedValue` as an unused variable.

### 🖆 Common Static Analysis Tools

| Tool | Purpose |
|---|---|
| ESLint | JavaScript and TypeScript linting |
| TypeScript Compiler | Static type checking |
| SonarQube | Code quality and security analysis |
| Semgrep | Pattern-based static analysis |
| Ruff | Python linting and formatting |
| Pylint | Python static analysis |
| Checkstyle | Java code style analysis |
| PMD | Source code analysis |
| SpotBugs | Java bug detection |

### 🖆 Static Analysis Workflow

```mermaid
flowchart TD
    A["Source Code"] --> B["Static Analysis"]
    B --> C["Collect Findings"]
    C --> D{"Issues Found?"}
    D -->|"Yes"| E["Fix or Review Findings"]
    E --> B
    D -->|"No"| F["Continue Validation"]
```

### 🖆 Static Analysis Limitations

Static analysis cannot guarantee that an application is correct.

It may produce:

* False positives.
* False negatives.
* Context-insensitive findings.
* Findings that require human judgment.

Use it as one part of a broader quality strategy.

# 🗁 Linting and Formatting

### 🖆 What Is Linting?

Linting checks source code against configured rules to identify suspicious patterns, potential bugs, and style violations.

Example:

```typescript
const userName = "Alex";

console.log(userName);
```

A linter may detect issues such as:

* Unused variables.
* Unexpected `any` usage.
* Missing return types.
* Unnecessary conditions.
* Unsafe operations.

### 🖆 What Is Formatting?

Formatting automatically standardizes source code layout.

It handles:

* Indentation.
* Spacing.
* Line wrapping.
* Quotes.
* Semicolons.
* Trailing commas.
* Bracket placement.

### 🖆 ESLint Example

Install ESLint:

```bash
npm install --save-dev eslint
```

Run ESLint:

```bash
npx eslint src/
```

### 🖆 Prettier Example

Install Prettier:

```bash
npm install --save-dev prettier
```

Format the project:

```bash
npx prettier --write .
```

### 🖆 Linting vs. Formatting

| Linting | Formatting |
|---|---|
| Identifies potential code problems | Standardizes code layout |
| Enforces coding rules | Enforces visual consistency |
| Can detect suspicious patterns | Usually does not evaluate program correctness |
| May require developer judgment | Usually applies automatic transformations |

Both tools complement each other.

# 🗁 Code Complexity

### 🖆 What Is Code Complexity?

Code complexity describes how difficult a piece of software is to understand, analyze, test, and maintain.

Complexity can come from:

* Nested conditionals.
* Large functions.
* Excessive dependencies.
* Complex control flow.
* Deep inheritance.
* Unclear state management.
* Multiple responsibilities.
* Hidden side effects.

### 🖆 Cyclomatic Complexity

Cyclomatic complexity measures the number of linearly independent execution paths through a function or program.

A simplified formula is:

\[
M = E - N + 2P
\]

Where:

* \(M\) = Cyclomatic complexity.
* \(E\) = Number of control-flow graph edges.
* \(N\) = Number of control-flow graph nodes.
* \(P\) = Number of connected components, usually 1 for a single function.

For a single connected function:

\[
M = E - N + 2
\]

A function with more independent paths generally requires more test cases to exercise those paths.

### 🖆 Example

```typescript
function getShippingCost(
  total: number,
  isExpress: boolean,
  isInternational: boolean
): number {
  if (isInternational) {
    if (isExpress) {
      return 50;
    }

    return 25;
  }

  if (isExpress) {
    return 15;
  }

  if (total >= 100) {
    return 0;
  }

  return 10;
}
```

This function contains multiple decision paths.

### 🖆 Reducing Complexity

Possible improvements include:

* Extracting smaller functions.
* Simplifying conditional expressions.
* Using guard clauses.
* Separating independent responsibilities.
* Replacing complex branching with suitable strategies.
* Removing unnecessary state.

Example:

```typescript
function calculateShippingCost(
  total: number,
  isExpress: boolean,
  isInternational: boolean
): number {
  if (isInternational) {
    return isExpress ? 50 : 25;
  }

  if (isExpress) {
    return 15;
  }

  return total >= 100 ? 0 : 10;
}
```

The simplified version reduces unnecessary nesting.

### 🖆 Complexity Is Contextual

A low complexity score does not guarantee good design.

A short function can still be difficult to understand if it uses unclear names, hidden side effects, or overly dense expressions.

# 🗁 Code Duplication

### 🖆 What Is Code Duplication?

Code duplication occurs when the same implementation or business knowledge is repeated in multiple locations.

Example:

```typescript
function calculateOrderTax(amount: number) {
  return amount * 0.15;
}

function calculateInvoiceTax(amount: number) {
  return amount * 0.15;
}
```

If both functions implement the same tax rule, a shared implementation may be appropriate.

```typescript
function calculateTax(
  amount: number,
  rate: number
): number {
  return amount * rate;
}
```

### 🖆 Duplication Risks

* Inconsistent behavior.
* Repeated bug fixes.
* Increased maintenance cost.
* Difficult rule changes.
* Divergent implementations.

### 🖆 Detecting Duplication

Possible approaches include:

* Code review.
* Static analysis.
* Duplicate-code detection tools.
* Repository searches.
* Refactoring analysis.

### 🖆 Important Consideration

Avoid merging code solely because two implementations look similar.

Confirm that they represent the same underlying business rule.

# 🗁 Code Coverage

### 🖆 What Is Code Coverage?

Code coverage measures how much of the source code is executed during automated tests.

Common coverage metrics include:

| Metric | Meaning |
|---|---|
| Line coverage | Percentage of executable lines executed |
| Statement coverage | Percentage of statements executed |
| Function coverage | Percentage of functions called |
| Branch coverage | Percentage of decision branches executed |
| Condition coverage | Percentage of individual Boolean conditions evaluated |

### 🖆 Example

```typescript
function isEligible(age: number): boolean {
  if (age >= 18) {
    return true;
  }

  return false;
}
```

A test with `age = 20` executes the true branch.

A test with `age = 15` executes the false branch.

Both tests are required for full branch coverage of this example.

### 🖆 Example Test

```typescript
import { describe, it, expect } from "vitest";

describe("isEligible", () => {
  it("returns true for adults", () => {
    expect(isEligible(20)).toBe(true);
  });

  it("returns false for minors", () => {
    expect(isEligible(15)).toBe(false);
  });
});
```

### 🖆 Coverage Is Not Quality

High coverage does not guarantee:

* Correct assertions.
* Meaningful test cases.
* Complete requirement coverage.
* Correct business behavior.
* Detection of every defect.

Coverage is useful for identifying untested areas, but test quality matters more than achieving an arbitrary percentage.

# 🗁 Technical Debt

### 🖆 What Is Technical Debt?

Technical debt represents the future cost created by implementation decisions that make later development or maintenance more difficult.

Technical debt can be introduced intentionally or unintentionally.

### 🖆 Common Causes

* Rushed implementation.
* Missing tests.
* Duplicated logic.
* Poor abstractions.
* Outdated dependencies.
* Inconsistent architecture.
* Incomplete documentation.
* Temporary workarounds that become permanent.

### 🖆 Types of Technical Debt

| Type | Description |
|---|---|
| Code debt | Poor implementation or duplicated logic |
| Design debt | Weak abstractions or component boundaries |
| Architecture debt | Structural decisions that limit evolution |
| Test debt | Missing or unreliable automated tests |
| Documentation debt | Missing or outdated technical documentation |
| Dependency debt | Outdated or unsupported dependencies |
| Infrastructure debt | Outdated deployment and operational practices |

### 🖆 Technical Debt Lifecycle

```mermaid
flowchart TD
    A["Implementation Decision"] --> B["Technical Debt Introduced"]
    B --> C["Maintenance Cost Increases"]
    C --> D["Changes Become Slower or Riskier"]
    D --> E["Refactoring and Improvement"]
    E --> F["Debt Reduced"]
    F --> G["Improved Maintainability"]
```

### 🖆 Managing Technical Debt

* Identify debt explicitly.
* Document its impact.
* Prioritize by risk and business value.
* Allocate time for refactoring.
* Add tests before risky changes.
* Avoid repeatedly postponing important maintenance.

### 🖆 Not All Technical Debt Is Bad

A deliberate short-term compromise may be reasonable when its cost and consequences are understood.

The problem is unmanaged debt that accumulates without a plan.

# 🗁 Code Review and Quality

### 🖆 Why Code Review Matters

Code review allows developers to examine changes before they become part of the shared codebase.

It provides an opportunity to detect:

* Logical errors.
* Security problems.
* Missing tests.
* Unnecessary complexity.
* Poor naming.
* Architectural violations.
* Duplicated logic.
* Inconsistent conventions.

### 🖆 Code Review Quality Checklist

* [ ] Does the implementation satisfy the requirements?
* [ ] Is the logic correct?
* [ ] Are edge cases handled?
* [ ] Are names meaningful?
* [ ] Are responsibilities clear?
* [ ] Are dependencies appropriate?
* [ ] Are tests sufficient?
* [ ] Are errors handled consistently?
* [ ] Are security implications considered?
* [ ] Is the change maintainable?

### 🖆 Human Judgment

Automated tools can detect many mechanical problems, but code review is still necessary for evaluating intent, domain correctness, and architectural fit.

# 🗁 Automated Quality Gates

### 🖆 What Is a Quality Gate?

A quality gate is a set of conditions that code must satisfy before it can proceed through a development or deployment workflow.

Quality gates help prevent known problems from entering protected branches or production environments.

### 🖆 Typical Quality Gate Checks

* Compilation.
* Type checking.
* Linting.
* Formatting verification.
* Unit tests.
* Integration tests.
* Security scanning.
* Dependency auditing.
* Code coverage thresholds.
* Build verification.

### 🖆 Example CI Pipeline

```mermaid
flowchart TD
    A["Developer Pushes Changes"] --> B["Install Dependencies"]
    B --> C["Format Check"]
    C --> D["Lint"]
    D --> E["Type Check"]
    E --> F["Run Tests"]
    F --> G["Security Scan"]
    G --> H["Build Application"]
    H --> I{"All Quality Gates Pass?"}
    I -->|"No"| J["Report Failure"]
    I -->|"Yes"| K["Allow Merge or Deployment"]
```

### 🖆 Example GitHub Actions Workflow

```yaml
name: Code Quality

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  quality:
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

      - name: Check formatting
        run: npx prettier --check .

      - name: Run linting
        run: npm run lint

      - name: Type check
        run: npx tsc --noEmit

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

The commands should match the scripts and configuration actually defined by the project.

### 🖆 Quality Gates Should Be Proportionate

A quality gate should prevent meaningful defects without creating unnecessary friction.

For example, a project may require all tests to pass while treating some non-critical complexity findings as review items rather than automatic blockers.

# 🗁 Measuring Code Quality

### 🖆 Useful Metrics

| Metric | What It Helps Evaluate |
|---|---|
| Cyclomatic complexity | Control-flow complexity |
| Code coverage | Test execution coverage |
| Duplication percentage | Repeated code |
| Defect density | Defects relative to software size |
| Change failure rate | Frequency of changes causing failures |
| Mean time to recovery | Recovery speed after incidents |
| Maintainability index | An approximate maintainability indicator |
| Code churn | Amount of code frequently modified |
| Review turnaround time | Efficiency of the review process |

### 🖆 Maintainability Index

The Maintainability Index is a composite metric used by some tools to estimate maintainability using factors such as complexity, code volume, and comments.

Different tools use different formulas and scales.

It should be treated as an indicator, not an objective measurement of the true cost of maintaining software.

### 🖆 Defect Density

Defect density can be expressed as:

\[
\text{Defect Density} =
\frac{\text{Number of Defects}}
{\text{Software Size}}
\]

The software size may be measured in thousands of lines of code or another consistent unit.

### 🖆 Code Churn

Code churn measures how frequently code is added, modified, or deleted over a period.

High churn in a particular area may indicate:

* Unstable requirements.
* Complex implementation.
* Frequent defects.
* Unclear responsibilities.
* Architectural problems.

However, high churn is not automatically a sign of poor quality.

### 🖆 Avoid Metric Gaming

Metrics should support engineering decisions, not become targets that developers manipulate.

For example:

* A high coverage percentage does not guarantee meaningful tests.
* A low line count does not guarantee simplicity.
* A low complexity score does not guarantee understandable design.
* A high comment count does not guarantee good documentation.

Use multiple indicators and human judgment.

# 🗁 Practical Example: Establishing a Quality Standard

### 🖆 Project Requirements

Assume a TypeScript backend project uses:

* Node.js.
* Express.
* TypeScript.
* PostgreSQL.
* Vitest.
* ESLint.
* Prettier.

The team wants a repeatable quality process.

### 🖆 Example Quality Standard

```text
Code Quality Standard

1. All source files must follow the agreed formatting rules.
2. All code must pass linting.
3. TypeScript compilation must succeed.
4. Business-critical functionality must have automated tests.
5. Pull requests must receive code review.
6. Database queries must use safe parameterization.
7. Errors must follow consistent handling conventions.
8. Secrets must never be committed to the repository.
9. Changes must pass the required CI quality gates.
10. Significant architectural changes must be documented.
```

### 🖆 Example Project Scripts

```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "quality": "npm run format:check && npm run lint && npm run typecheck && npm run test"
  }
}
```

### 🖆 Local Quality Verification

Run:

```bash
npm run quality
```

This creates a repeatable local validation process.

# 🗁 Common Code Quality Problems

### 🖆 Large Functions

**Problem:** A function performs many unrelated operations.

**Improvement:** Extract focused functions and separate responsibilities.

### 🖆 Unclear Naming

**Problem:** Names such as `x`, `data`, `process`, and `handle` provide little context.

**Improvement:** Use names that communicate intent and domain meaning.

### 🖆 Excessive Nesting

**Problem:** Deeply nested conditions make execution paths difficult to follow.

**Improvement:** Use guard clauses, early returns, and smaller functions.

### 🖆 Duplicated Business Logic

**Problem:** The same business rule exists in multiple places.

**Improvement:** Identify the authoritative rule and centralize it appropriately.

### 🖆 Hidden Dependencies

**Problem:** A component directly accesses global state or constructs infrastructure dependencies internally.

**Improvement:** Make important dependencies explicit.

### 🖆 Weak Error Handling

**Problem:** Errors are swallowed or replaced with misleading messages.

**Improvement:** Use consistent error types and preserve useful diagnostic context.

### 🖆 Missing Tests

**Problem:** Changes can introduce regressions without being detected.

**Improvement:** Add automated tests around important behavior and edge cases.

### 🖆 Overengineering

**Problem:** Excessive abstractions and speculative functionality make simple operations difficult to understand.

**Improvement:** Prefer proportionate designs that solve current requirements.

# 🗁 Best Practices Checklist

### 🖆 Source Code

* [ ] Use meaningful names.
* [ ] Keep functions focused.
* [ ] Maintain consistent formatting.
* [ ] Avoid unnecessary duplication.
* [ ] Reduce unnecessary complexity.
* [ ] Make dependencies explicit.
* [ ] Handle errors consistently.
* [ ] Protect important invariants.

### 🖆 Testing

* [ ] Write automated tests for important behavior.
* [ ] Cover meaningful edge cases.
* [ ] Test failure conditions.
* [ ] Review test assertions.
* [ ] Use coverage as a diagnostic indicator.
* [ ] Avoid tests that depend unnecessarily on external systems.

### 🖆 Tooling

* [ ] Configure a linter.
* [ ] Configure an automatic formatter.
* [ ] Enable static type checking where appropriate.
* [ ] Run automated tests in CI.
* [ ] Scan dependencies for known vulnerabilities.
* [ ] Apply appropriate quality gates.

### 🖆 Maintenance

* [ ] Review technical debt regularly.
* [ ] Refactor code when justified.
* [ ] Document important decisions.
* [ ] Review code before merging.
* [ ] Monitor production defects.
* [ ] Evaluate quality metrics in context.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is code quality?
2. What are the major characteristics of high-quality code?
3. Why is readability important?
4. What is the difference between static analysis and dynamic testing?
5. How do linting and formatting differ?
6. What does cyclomatic complexity measure?
7. What is code duplication?
8. What is the difference between line coverage and branch coverage?
9. Why does high code coverage not guarantee high-quality tests?
10. What is technical debt?
11. What are the common causes of technical debt?
12. What is a quality gate?
13. Which checks should typically run in a CI quality pipeline?
14. What does defect density measure?
15. What is code churn?
16. Why can quality metrics be misleading?
17. How does code review improve code quality?
18. Why should quality gates be proportionate?

### 🖆 Practical Exercises

**Exercise: Review Existing Code**

Choose a function from an existing project.

Evaluate its readability, correctness, complexity, naming, and error handling.

Record specific improvements.

**Exercise: Configure Static Analysis**

Configure ESLint and TypeScript type checking in a small Node.js project.

Introduce a few intentional issues and observe the findings.

**Exercise: Measure Test Coverage**

Configure Vitest coverage reporting.

Identify untested branches and write meaningful tests for them.

**Exercise: Analyze Complexity**

Find a function containing several nested conditionals.

Calculate or inspect its cyclomatic complexity and refactor it without changing its behavior.

**Exercise: Identify Technical Debt**

Inspect an existing project and identify examples of code debt, test debt, documentation debt, and dependency debt.

Prioritize them based on risk and maintenance impact.

**Exercise: Create a CI Quality Gate**

Build a GitHub Actions workflow that runs formatting checks, linting, type checking, tests, and application builds.

Verify that a failing check prevents successful completion of the workflow.

# 🗁 Key Takeaways

* Code quality measures how effectively software meets functional and non-functional requirements.
* Readability, correctness, maintainability, reliability, testability, performance, and security are important quality attributes.
* Coding standards create consistency across a codebase.
* Static analysis detects potential problems without executing the application.
* Linters and formatters improve consistency and detect common issues.
* Complexity measurements help identify difficult code but cannot fully evaluate design quality.
* Code coverage indicates which code was executed during tests, not whether the tests are sufficient.
* Technical debt represents future maintenance costs introduced by implementation decisions.
* Code reviews combine automated checks with human judgment.
* Automated quality gates make validation repeatable.
* Metrics should support engineering decisions rather than replace them.
* Continuous improvement is essential for maintaining code quality.
