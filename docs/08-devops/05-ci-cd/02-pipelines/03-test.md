# Test Stage

The test stage is a critical part of a CI/CD pipeline. It verifies that application code behaves as expected, meets defined quality requirements, and is suitable for packaging and deployment.

Automated tests help identify defects early, prevent regressions, and provide confidence that changes can be integrated safely.

A well-designed test stage executes appropriate test suites, reports failures, collects test results, and prevents invalid code from progressing through the pipeline.

# 🗁 Understanding the Test Stage

### 🖆 What Is a Test Stage?

A test stage executes automated checks against application code or build outputs.

It can include:

* Unit tests.
* Integration tests.
* API tests.
* Component tests.
* End-to-end tests.
* Regression tests.
* Security tests.
* Performance tests.
* Code quality checks.

### 🖆 Test Stage Objectives

The primary objectives are:

* Detect defects before deployment.
* Validate expected application behavior.
* Verify interactions between components.
* Prevent existing functionality from breaking.
* Validate application requirements.
* Identify security and performance problems.
* Provide measurable quality feedback.

### 🖆 Test Stage Workflow

```mermaid
flowchart TD
    A["Build Stage"] --> B["Prepare Test Environment"]
    B --> C["Install Test Dependencies"]
    C --> D["Execute Unit Tests"]
    D --> E["Execute Integration Tests"]
    E --> F["Execute End-to-End Tests"]
    F --> G["Collect Test Results"]
    G --> H{"Tests Passed?"}
    H -->|Yes| I["Continue Pipeline"]
    H -->|No| J["Fail Pipeline"]
```

The exact test sequence depends on application architecture, testing strategy, execution cost, and release requirements.

# 🗁 Testing Levels

Different testing levels validate different parts of an application.

### 🖆 Unit Testing

Unit testing verifies individual functions, methods, or small components independently.

Example:

```javascript
function add(a, b) {
  return a + b;
}

module.exports = add;
```

Test:

```javascript
const add = require("./add");

test("adds two numbers", () => {
  expect(add(2, 3)).toBe(5);
});
```

Run:

```bash
npm test
```

Unit tests should be fast, isolated, and focused on specific behavior.

### 🖆 Integration Testing

Integration testing verifies that multiple components work correctly together.

Examples:

* Application and database communication.
* API service and authentication integration.
* Message producer and consumer interaction.
* Application and external service integration.

Example:

```javascript
test("creates and retrieves a user", async () => {
  const user = await userService.create({
    name: "John",
    email: "john@example.com"
  });

  const result = await userService.findById(user.id);

  expect(result.email).toBe("john@example.com");
});
```

Integration tests often require databases, containers, test services, or controlled external dependencies.

### 🖆 End-to-End Testing

End-to-end testing validates complete application workflows from the user's perspective.

Example workflow:

1. Open the application.
2. Navigate to the login page.
3. Enter valid credentials.
4. Submit the login form.
5. Verify successful authentication.
6. Confirm that the dashboard appears.

Example using Playwright:

```javascript
import { test, expect } from "@playwright/test";

test("user can log in", async ({ page }) => {
  await page.goto("http://localhost:3000/login");

  await page.getByLabel("Email").fill("user@example.com");
  await page.getByLabel("Password").fill("password123");

  await page.getByRole("button", { name: "Login" }).click();

  await expect(page).toHaveURL(/dashboard/);
});
```

End-to-end tests provide broad workflow coverage but generally require more execution time and maintenance than unit tests.

### 🖆 Component Testing

Component testing validates individual application components and their interactions.

In frontend development, it may verify:

* Component rendering.
* User interactions.
* Input validation.
* State changes.
* Event handling.
* Component accessibility.

### 🖆 Regression Testing

Regression testing checks that existing functionality continues to work after code changes.

It is particularly important when modifying:

* Shared application modules.
* Database queries.
* Authentication systems.
* Business logic.
* API contracts.
* Critical workflows.

Regression tests are often automated and executed repeatedly during CI.

# 🗁 Testing Pyramid

The testing pyramid describes a strategy for balancing different test types.

### 🖆 Testing Pyramid Structure

```mermaid
flowchart TB
    A["End-to-End Tests"]
    B["Integration Tests"]
    C["Unit Tests"]

    A --> B
    B --> C

    style A fill:#f5c6cb,stroke:#333,color:#111
    style B fill:#ffe5a0,stroke:#333,color:#111
    style C fill:#b7e4c7,stroke:#333,color:#111
```

### 🖆 Unit Tests at the Base

Unit tests should generally represent the largest portion of the test suite because they are:

* Fast to execute.
* Easy to isolate.
* Relatively inexpensive to maintain.
* Useful for locating defects precisely.

### 🖆 Integration Tests in the Middle

Integration tests verify important interactions between application components.

They provide confidence that independently tested components work correctly together.

### 🖆 End-to-End Tests at the Top

End-to-end tests validate critical user workflows.

They should focus on high-value scenarios because they can be slower, more expensive, and more sensitive to environmental changes.

### 🖆 Balancing the Pyramid

The exact distribution is not universal. Applications with complex integrations, distributed systems, or user interfaces may require different testing proportions.

The goal is fast feedback, meaningful coverage, and reliable detection of defects.

# 🗁 Test Automation

Automated testing allows a CI/CD pipeline to execute test suites consistently without requiring manual intervention.

### 🖆 Test Automation Benefits

* Faster feedback.
* Repeatable validation.
* Reduced manual effort.
* Earlier defect detection.
* Consistent release quality.
* Improved regression protection.
* Better development productivity.

### 🖆 Common Testing Tools

| Technology | Common Tools |
|---|---|
| JavaScript | Jest, Vitest, Mocha |
| Frontend | React Testing Library |
| Browser automation | Playwright, Cypress |
| Python | pytest, unittest |
| Java | JUnit, TestNG |
| .NET | xUnit, NUnit |
| API testing | Postman, REST Assured |
| Performance | k6, JMeter |
| Security | OWASP ZAP, Semgrep |

Choose tools according to the application's technology stack and testing requirements.

# 🗁 Running Tests in CI/CD

Tests are commonly executed after the build stage and before packaging or deployment.

### 🖆 Basic Test Pipeline

```mermaid
flowchart LR
    A["Checkout"] --> B["Install Dependencies"]
    B --> C["Build"]
    C --> D["Unit Tests"]
    D --> E["Integration Tests"]
    E --> F["Test Results"]
    F --> G["Next Stage"]
```

### 🖆 Node.js Test Commands

A typical `package.json` configuration:

```json
{
  "scripts": {
    "test": "vitest run",
    "test:unit": "vitest run tests/unit",
    "test:integration": "vitest run tests/integration",
    "test:coverage": "vitest run --coverage"
  }
}
```

Execute:

```bash
npm test
```

Run specific suites:

```bash
npm run test:unit
npm run test:integration
npm run test:coverage
```

### 🖆 Python Test Commands

```bash
python -m pytest
```

Run a specific directory:

```bash
python -m pytest tests/unit/
```

Generate a coverage report:

```bash
python -m pytest --cov=app --cov-report=term-missing
```

### 🖆 Java Test Commands

Using Maven:

```bash
mvn test
```

Using Gradle:

```bash
./gradlew test
```

# 🗁 GitHub Actions Test Pipeline

GitHub Actions can execute automated tests whenever code is pushed or a pull request is opened.

### 🖆 Basic Workflow

```yaml
name: Application Tests

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

If the test command exits with a nonzero status, the job fails and dependent jobs are not executed unless their conditions explicitly allow them to run.

### 🖆 Separate Build and Test Jobs

A pipeline can organize build and test operations into separate jobs.

```yaml
name: Build and Test

on:
  push:
    branches:
      - main

  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci
      - run: npm run build

  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci
      - run: npm test
```

These jobs run independently by default. If testing must consume the exact output produced by the build job, transfer the build artifact and define the appropriate job dependency.

### 🖆 Build Before Test

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build

  test:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci
      - run: npm test
```

The `needs` property ensures that the test job starts only after the build job succeeds.

# 🗁 Test Reports

Test reports provide information about executed tests and their results.

### 🖆 Common Test Results

| Result | Meaning |
|---|---|
| Passed | Test completed successfully |
| Failed | Test execution completed but an assertion failed |
| Skipped | Test was intentionally not executed |
| Pending | Test has not been implemented or executed |
| Error | Test could not complete because of an execution problem |

### 🖆 Test Summary

A typical report may contain:

```text
Test Suites: 12 passed, 12 total
Tests:       85 passed, 85 total
Snapshots:   4 passed, 4 total
Time:        8.42 seconds
```

### 🖆 JUnit XML Reports

JUnit XML is a widely supported test-reporting format.

Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="application-tests" tests="2" failures="1">
  <testcase name="user-login" classname="AuthenticationTest"/>
  <testcase name="user-registration" classname="AuthenticationTest">
    <failure message="Expected status 201 but received 400"/>
  </testcase>
</testsuite>
```

CI platforms and reporting tools can parse test reports to display failures, durations, and test trends.

### 🖆 Uploading Test Reports

GitHub Actions can preserve test reports as artifacts.

```yaml
- name: Upload test report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: test-reports
    path: reports/
    if-no-files-found: ignore
```

The `always()` condition allows report upload to run even when an earlier step in the job fails.

# 🗁 Code Coverage

Code coverage measures how much application code is exercised by automated tests.

### 🖆 Coverage Metrics

| Metric | Description |
|---|---|
| Line coverage | Percentage of executable lines executed |
| Statement coverage | Percentage of statements executed |
| Function coverage | Percentage of functions invoked |
| Branch coverage | Percentage of conditional branches executed |

### 🖆 Coverage Example

```text
File            Statements   Branches   Functions   Lines
src/auth.js       90%          75%         100%       90%
src/users.js      85%          80%          90%       85%
src/orders.js     70%          60%          75%       70%
```

### 🖆 Generate Coverage

Using Vitest:

```bash
npm run test:coverage
```

Using Jest:

```bash
npx jest --coverage
```

### 🖆 Coverage Thresholds

Coverage thresholds can enforce minimum coverage requirements.

Example Jest configuration:

```javascript
module.exports = {
  collectCoverage: true,

  coverageThreshold: {
    global: {
      branches: 70,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};
```

If coverage falls below the configured thresholds, the test command can fail.

### 🖆 Coverage Limitations

High code coverage does not guarantee high software quality.

Coverage indicates which code was executed, not whether tests verified every important behavior.

A smaller set of meaningful assertions can be more valuable than a large number of tests that merely execute code.

# 🗁 Integration Test Environments

Integration tests often require supporting infrastructure.

### 🖆 Common Dependencies

* Databases.
* Redis.
* Message brokers.
* External APIs.
* Authentication providers.
* Object storage.
* Background workers.

### 🖆 Service Containers

GitHub Actions supports service containers for dependencies such as PostgreSQL and Redis.

Example:

```yaml
name: Integration Tests

on:
  push:

jobs:
  integration:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: app_test
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci

      - name: Run integration tests
        env:
          DATABASE_URL: postgres://test:test@localhost:5432/app_test
        run: npm run test:integration
```

The test environment should be isolated from production systems and use test-only credentials and data.

# 🗁 Parallel Testing

Parallel testing executes multiple independent tests simultaneously to reduce total execution time.

### 🖆 Parallelization Strategies

* Parallel test jobs.
* Test-suite splitting.
* Worker-based test execution.
* Matrix builds.
* Distributed test execution.

### 🖆 GitHub Actions Matrix Testing

```yaml
name: Multi-Version Tests

on:
  push:

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22, 24]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - run: npm ci
      - run: npm test
```

Each matrix entry executes the test job with a different Node.js version.

### 🖆 Parallel Testing Considerations

Parallel execution requires attention to:

* Shared database state.
* File-system conflicts.
* Test isolation.
* External service rate limits.
* Available CPU and memory.
* Deterministic test data.

Tests that depend on shared mutable state may become flaky when executed concurrently.

# 🗁 Flaky Tests

A flaky test sometimes passes and sometimes fails without a relevant code change.

### 🖆 Common Causes

* Race conditions.
* Timing-dependent assertions.
* Shared test state.
* Network instability.
* Unreliable external services.
* Incomplete cleanup.
* Randomized test data.
* Time-zone differences.

### 🖆 Reducing Flaky Tests

* Use deterministic test data.
* Mock unstable external dependencies when appropriate.
* Wait for explicit application conditions instead of fixed delays.
* Isolate tests from shared mutable state.
* Clean up resources after execution.
* Control clocks and time zones where relevant.
* Investigate repeated failures rather than hiding them with retries.

Retries may help distinguish transient infrastructure problems, but they should not replace fixing unreliable tests.

# 🗁 Test Quality Gates

A quality gate defines conditions that must be satisfied before a pipeline can continue.

### 🖆 Common Quality Gates

| Quality Gate | Example Requirement |
|---|---|
| Unit tests | All required unit tests pass |
| Integration tests | Critical integrations work |
| Code coverage | Minimum coverage threshold achieved |
| Static analysis | No prohibited code-quality findings |
| Security scanning | No disallowed vulnerabilities |
| Performance | Critical response-time target achieved |

### 🖆 Quality Gate Workflow

```mermaid
flowchart TD
    A["Execute Test Suites"] --> B["Collect Results"]
    B --> C["Evaluate Quality Rules"]
    C --> D{"Quality Gate Passed?"}
    D -->|Yes| E["Continue Pipeline"]
    D -->|No| F["Stop Pipeline"]
    F --> G["Investigate and Fix"]
    G --> A
```

### 🖆 Enforcing Quality Gates

A pipeline should fail when required quality conditions are not met.

Avoid treating optional or informational checks as mandatory gates unless the project explicitly requires them.

# 🗁 Security and Performance Testing

Testing can also validate application security and performance characteristics.

### 🖆 Security Testing

Security testing identifies vulnerabilities and insecure behavior.

Common approaches include:

* Static Application Security Testing (SAST).
* Dynamic Application Security Testing (DAST).
* Software Composition Analysis (SCA).
* Dependency vulnerability scanning.
* Secret detection.
* Container image scanning.

Examples of tools include Semgrep, OWASP ZAP, and Trivy.

### 🖆 Performance Testing

Performance testing evaluates how an application behaves under different workloads.

Common testing types:

| Type | Purpose |
|---|---|
| Load testing | Measures behavior under expected workload |
| Stress testing | Finds limits under excessive workload |
| Spike testing | Evaluates sudden workload increases |
| Endurance testing | Evaluates behavior over extended periods |
| Scalability testing | Measures response to increased resources or workload |

Example using k6:

```javascript
import http from "k6/http";
import { check } from "k6";

export const options = {
  vus: 10,
  duration: "30s"
};

export default function () {
  const response = http.get("https://example.com");

  check(response, {
    "status is 200": (res) => res.status === 200
  });
}
```

Run:

```bash
k6 run performance-test.js
```

Performance tests should use controlled environments and realistic workload profiles.

# 🗁 Test Stage Optimization

### 🖆 Run Fast Tests First

Execute fast unit tests before expensive end-to-end or performance tests when the pipeline design supports it.

### 🖆 Use Test Selection

Run relevant test suites based on changed components when reliable dependency analysis is available.

### 🖆 Cache Dependencies

Reuse package-manager caches to reduce dependency installation time.

### 🖆 Parallelize Independent Tests

Execute independent test suites concurrently while preserving test isolation.

### 🖆 Avoid Unnecessary External Dependencies

Use controlled test doubles or local service containers where appropriate.

### 🖆 Monitor Test Execution

Track:

* Test duration.
* Pass and failure rates.
* Flaky test frequency.
* Code coverage.
* Test maintenance costs.
* Infrastructure failures.

# 🗁 Practical Exercises

### 🖆 Exercise: Create Unit Tests

1. Create a simple Node.js application.
2. Implement utility functions.
3. Install a testing framework.
4. Write unit tests.
5. Execute the test suite.
6. Introduce an intentional defect.
7. Verify that the test detects the defect.

### 🖆 Exercise: Create Integration Tests

1. Configure a test database.
2. Implement a database-backed service.
3. Create integration tests.
4. Verify database operations.
5. Test error handling.
6. Clean up test data after execution.

### 🖆 Exercise: Configure GitHub Actions

1. Create a workflow file.
2. Configure the Node.js runtime.
3. Install dependencies.
4. Execute unit tests.
5. Generate coverage reports.
6. Upload test reports.
7. Verify that failed tests stop the pipeline.

### 🖆 Exercise: Implement Quality Gates

1. Configure test coverage.
2. Set minimum coverage thresholds.
3. Introduce a failing test.
4. Execute the pipeline.
5. Verify that the quality gate blocks progression.
6. Correct the defect.
7. Verify that the pipeline succeeds.

### 🖆 Exercise: Test a Dockerized Application

1. Build a Docker image.
2. Start the application container.
3. Configure a test environment.
4. Execute API integration tests.
5. Validate application responses.
6. Stop and remove test containers.

### 🖆 Exercise: Investigate Flaky Tests

1. Identify a timing-dependent test.
2. Execute it repeatedly.
3. Observe inconsistent results.
4. Replace fixed delays with condition-based waiting.
5. Isolate shared state.
6. Repeat the test and verify stability.

# 🗁 Key Takeaways

* The test stage validates application behavior before release.
* Unit tests verify individual units of functionality.
* Integration tests validate interactions between components.
* End-to-end tests validate complete user workflows.
* The testing pyramid balances test speed, scope, and maintenance cost.
* CI/CD pipelines automate test execution.
* Test reports provide visibility into failures and execution results.
* Code coverage measures execution, not overall test quality.
* Integration tests may require isolated supporting services.
* Parallel testing improves execution speed when tests are independent.
* Flaky tests reduce confidence in pipeline results.
* Quality gates prevent changes that fail required validation from progressing.
* Security and performance testing provide additional release confidence.
