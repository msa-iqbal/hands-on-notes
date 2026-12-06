# Continuous Integration

Continuous Integration (CI) is a software development practice in which developers frequently integrate code changes into a shared repository and automatically validate those changes through a repeatable pipeline.

The primary objective is to detect integration problems early, maintain code quality, and ensure that changes do not break existing application functionality.

CI makes integration a continuous activity rather than a large, risky task performed near the end of development.

# 🗁 Understanding Continuous Integration

### 🖆 Traditional Integration vs Continuous Integration

In traditional development workflows, developers may work independently for extended periods before combining their changes.

This can create:

* Large merge conflicts.
* Incompatible code changes.
* Dependency conflicts.
* Unexpected integration failures.
* Difficult debugging sessions.
* Delayed feedback.

Continuous Integration addresses these problems by encouraging frequent integration and automated validation.

### 🖆 Traditional Integration Workflow

```mermaid
flowchart TD
    A["Developer A"] --> D["Independent Development"]
    B["Developer B"] --> D
    C["Developer C"] --> D
    D --> E["Large Integration"]
    E --> F["Merge Conflicts"]
    F --> G["Manual Testing"]
    G --> H["Integration Problems"]
```

### 🖆 Continuous Integration Workflow

```mermaid
flowchart TD
    A["Developer Changes"] --> B["Commit Code"]
    B --> C["Push to Repository"]
    C --> D["CI Pipeline"]
    D --> E["Build"]
    E --> F["Automated Tests"]
    F --> G{"Checks Passed?"}
    G -->|Yes| H["Ready for Integration"]
    G -->|No| I["Report Failure"]
    I --> J["Fix Code"]
    J --> B
```

# 🗁 Continuous Integration Principles

### 🖆 Maintain a Single Source Repository

All application source code and required build configuration should be maintained in a shared version-control repository.

Git is commonly used for this purpose.

Example:

```bash
git init
git add .
git commit -m "Initial application setup"
git remote add origin https://github.com/example/my-app.git
git push -u origin main
```

A repository provides:

* Version history.
* Collaboration.
* Branch management.
* Change tracking.
* Integration with CI platforms.

### 🖆 Commit Changes Frequently

Developers should integrate small, meaningful changes frequently.

Good commit example:

```bash
git commit -m "Add user authentication validation"
```

Avoid accumulating large amounts of unrelated work in long-lived branches.

Frequent commits make problems easier to isolate and resolve.

### 🖆 Automate the Build

The application should be buildable through a repeatable command or script.

For Node.js:

```bash
npm ci
npm run build
```

For Java with Maven:

```bash
mvn clean package
```

For a Docker application:

```bash
docker build -t my-app:1.0 .
```

Build automation helps ensure that the same build procedure is used consistently.

### 🖆 Automate Testing

Automated tests should execute whenever relevant changes are integrated.

Common test categories include:

| Test Type | Purpose |
|---|---|
| Unit tests | Validate individual functions or components |
| Integration tests | Validate interactions between components |
| API tests | Validate application endpoints |
| End-to-end tests | Validate complete user workflows |
| Regression tests | Detect previously fixed problems |

Example:

```bash
npm test
```

### 🖆 Keep the Build Fast

A slow CI pipeline delays feedback and reduces development productivity.

Ways to improve execution time:

* Cache dependencies.
* Run independent jobs in parallel.
* Avoid unnecessary build steps.
* Use efficient test suites.
* Reuse build artifacts.
* Separate quick checks from expensive tests.

### 🖆 Fix Broken Builds Immediately

A failed CI pipeline indicates that one or more required checks did not pass.

The team should investigate and resolve failures promptly.

A consistently broken main branch makes it difficult to determine whether new changes are safe to integrate.

# 🗁 CI Pipeline Architecture

### 🖆 Main Components

A Continuous Integration system commonly includes:

| Component | Responsibility |
|---|---|
| Source repository | Stores application code |
| CI platform | Coordinates pipeline execution |
| Runner or agent | Executes pipeline jobs |
| Build environment | Builds the application |
| Test framework | Executes automated tests |
| Dependency cache | Reuses downloaded dependencies |
| Artifact storage | Stores generated outputs |
| Notification system | Reports pipeline results |

### 🖆 CI Architecture Diagram

```mermaid
flowchart TD
    A["Developer"] --> B["Git Repository"]
    B --> C["CI Platform"]
    C --> D["Runner"]
    D --> E["Build Environment"]
    E --> F["Automated Tests"]
    F --> G{"Successful?"}
    G -->|Yes| H["Build Artifact"]
    G -->|No| I["Failure Notification"]
    H --> J["Artifact Storage"]
    I --> K["Developer Fixes Code"]
    K --> B
```

### 🖆 CI Execution Lifecycle

A typical CI execution follows these steps:

1. A developer commits code.
2. Changes are pushed to a repository.
3. A repository event triggers the pipeline.
4. A runner checks out the source code.
5. Dependencies are installed.
6. Static checks and builds execute.
7. Automated tests run.
8. Results are collected.
9. The pipeline reports success or failure.
10. Successful outputs may be stored as artifacts.

# 🗁 Git Branching and Continuous Integration

### 🖆 Feature Branch Workflow

Developers often create separate branches for individual features or fixes.

Example:

```bash
git switch -c feature/user-authentication
```

After completing the change:

```bash
git add .
git commit -m "Implement user authentication"
git push -u origin feature/user-authentication
```

A pull request can then be opened against the main branch.

The CI pipeline validates the proposed changes before integration.

### 🖆 Pull Request Validation

A typical pull-request workflow:

```mermaid
flowchart TD
    A["Create Feature Branch"] --> B["Develop Feature"]
    B --> C["Push Changes"]
    C --> D["Open Pull Request"]
    D --> E["Run CI Checks"]
    E --> F{"Checks Passed?"}
    F -->|No| G["Fix Issues"]
    G --> C
    F -->|Yes| H["Code Review"]
    H --> I{"Approved?"}
    I -->|No| G
    I -->|Yes| J["Merge into Main"]
```

### 🖆 Branch Protection

Branch protection rules can enforce quality requirements before changes are merged.

Common controls include:

* Require pull requests.
* Require successful CI checks.
* Require code reviews.
* Restrict force pushes.
* Require conversation resolution.
* Require signed commits where appropriate.

These controls help protect important branches from unvalidated changes.

# 🗁 CI Pipeline Stages

### 🖆 Source Checkout

The runner retrieves the repository contents.

Example:

```yaml
- name: Checkout source
  uses: actions/checkout@v4
```

### 🖆 Dependency Installation

Dependencies are installed using the project's package manager.

Node.js:

```bash
npm ci
```

Python:

```bash
pip install -r requirements.txt
```

Java:

```bash
mvn dependency:resolve
```

Use lockfiles or dependency constraints to improve reproducibility.

### 🖆 Code Quality Checks

Static analysis identifies potential problems without requiring the application to execute.

Examples:

```bash
npm run lint
```

```bash
npx tsc --noEmit
```

### 🖆 Build

The application is compiled or packaged.

```bash
npm run build
```

### 🖆 Automated Tests

Execute the required test suite:

```bash
npm test
```

### 🖆 Security Checks

Security-related checks may include:

* Dependency vulnerability scanning.
* Secret detection.
* Static application security testing.
* Container image scanning.

### 🖆 Publish Build Artifacts

Successful builds may produce artifacts that can be used in later pipeline stages.

Examples include:

* Compiled application bundles.
* JAR packages.
* Docker images.
* Deployment archives.

# 🗁 Implementing Continuous Integration with GitHub Actions

### 🖆 Project Structure

Consider a Node.js application:

```text
my-app/
├── src/
│   └── index.js
├── tests/
│   └── index.test.js
├── package.json
├── package-lock.json
└── .github/
    └── workflows/
        └── ci.yml
```

### 🖆 Example Package Configuration

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "test": "node --test",
    "build": "node scripts/build.js"
  }
}
```

### 🖆 Example Application

```javascript
export function add(a, b) {
  return a + b;
}
```

### 🖆 Example Test

```javascript
import test from "node:test";
import assert from "node:assert/strict";
import { add } from "../src/index.js";

test("adds two numbers", () => {
  assert.equal(add(2, 3), 5);
});
```

### 🖆 Create the CI Workflow

Create:

```text
.github/workflows/ci.yml
```

Example:

```yaml
name: Continuous Integration

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

jobs:
  validate:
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

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

This workflow runs when changes are pushed to `main` or `develop`, or when pull requests target those branches.

The pipeline fails if a required command returns a nonzero exit status.

# 🗁 CI Testing Strategies

### 🖆 Test Pyramid

The test pyramid describes a useful balance between different levels of automated testing.

```mermaid
flowchart TD
    A["End-to-End Tests"] --> B["Integration Tests"]
    B --> C["Unit Tests"]
```

A typical strategy emphasizes:

* Many fast unit tests.
* A smaller number of integration tests.
* A focused set of end-to-end tests.

The exact distribution depends on the application architecture and risk profile.

### 🖆 Unit Testing

Unit tests validate small units of code independently.

Example:

```javascript
import assert from "node:assert/strict";
import test from "node:test";

function multiply(a, b) {
  return a * b;
}

test("multiplies two numbers", () => {
  assert.equal(multiply(4, 5), 20);
});
```

### 🖆 Integration Testing

Integration tests validate communication between components.

Examples:

* API and database communication.
* Authentication and authorization integration.
* Application and message broker integration.
* Service-to-service communication.

### 🖆 End-to-End Testing

End-to-end tests validate complete application workflows.

Examples:

* User registration.
* User login.
* Product checkout.
* Payment processing.

End-to-end tests generally require more infrastructure and execution time than unit tests.

# 🗁 CI Failure Handling

### 🖆 Build Failure

Possible causes:

* Compilation errors.
* Missing dependencies.
* Incorrect build scripts.
* Incompatible runtime versions.

Resolution:

1. Inspect build logs.
2. Identify the failing command.
3. Reproduce the problem locally.
4. Correct the underlying issue.
5. Commit the fix.
6. Verify that CI passes.

### 🖆 Test Failure

Possible causes:

* Application defects.
* Incorrect test assumptions.
* Missing test configuration.
* External service failures.
* Environment differences.

Do not disable failing tests simply to make a pipeline green. Determine whether the failure reveals a real defect or an unreliable test.

### 🖆 Dependency Failure

Possible causes:

* Registry connectivity problems.
* Invalid lockfiles.
* Package version conflicts.
* Unavailable package versions.

Use reproducible dependency installation and inspect package-manager logs.

### 🖆 Flaky Tests

A flaky test produces inconsistent results without a relevant code change.

Common causes:

* Timing dependencies.
* Shared test state.
* Uncontrolled external services.
* Race conditions.
* Test-order dependencies.

Flaky tests reduce confidence in CI results and should be investigated systematically.

# 🗁 CI Optimization

### 🖆 Dependency Caching

Caching avoids downloading unchanged dependencies during every pipeline execution.

Example GitHub Actions configuration:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

The action configures caching based on the dependency lockfile.

### 🖆 Parallel Jobs

Independent jobs can run simultaneously.

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run lint
        run: npm ci && npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run tests
        run: npm ci && npm test
```

Parallel execution can reduce total pipeline duration, although it may consume more runner resources.

### 🖆 Fail Fast

Run inexpensive checks early when they can prevent unnecessary work.

For example:

1. Formatting checks.
2. Linting.
3. Type checking.
4. Unit tests.
5. Integration tests.
6. Build and packaging.

Pipeline ordering should reflect dependencies between stages.

### 🖆 Avoid Unnecessary Pipeline Runs

Use appropriate triggers and path filters where supported.

Example:

```yaml
on:
  push:
    branches:
      - main
    paths:
      - "src/**"
      - "tests/**"
      - "package.json"
      - "package-lock.json"
```

Be careful with path filters: excluding relevant files can accidentally prevent required validation.

# 🗁 Continuous Integration Best Practices

### 🖆 Development Practices

* Integrate changes frequently.
* Keep branches short-lived.
* Make small and focused commits.
* Review changes through pull requests.
* Fix broken builds quickly.
* Avoid large, long-running integration branches.

### 🖆 Pipeline Practices

* Keep pipeline definitions version-controlled.
* Use reproducible dependency installation.
* Automate quality checks.
* Cache dependencies appropriately.
* Parallelize independent tasks.
* Preserve useful test and build reports.
* Use consistent runtime versions.

### 🖆 Security Practices

* Use least-privilege repository permissions.
* Protect CI secrets.
* Avoid exposing credentials in logs.
* Pin third-party pipeline actions to trusted versions.
* Scan dependencies.
* Review changes to pipeline definitions.
* Restrict access to sensitive runners.

### 🖆 Reliability Practices

* Keep the main branch buildable.
* Monitor pipeline success rates.
* Investigate flaky tests.
* Use deterministic test data.
* Isolate external dependencies.
* Make failures easy to reproduce.

# 🗁 Practical Exercises

### 🖆 Exercise: Build Your First CI Pipeline

1. Create a Git repository.
2. Add a simple Node.js application.
3. Add a test script.
4. Create a GitHub Actions workflow.
5. Push the repository to GitHub.
6. Inspect the workflow execution.
7. Verify that the build and tests succeed.

### 🖆 Exercise: Introduce a Test Failure

1. Modify a function so that it returns an incorrect result.
2. Push the change.
3. Inspect the CI execution.
4. Identify the failing test.
5. Fix the application code.
6. Push the correction.
7. Confirm that the pipeline succeeds.

### 🖆 Exercise: Validate Pull Requests

1. Create a feature branch.
2. Make a small code change.
3. Push the branch.
4. Open a pull request.
5. Observe the automated CI checks.
6. Introduce a failing test.
7. Confirm that the pull request check fails.
8. Fix the issue and verify successful validation.

### 🖆 Exercise: Optimize Pipeline Execution

1. Record the initial pipeline execution time.
2. Enable dependency caching.
3. Separate independent jobs.
4. Compare execution duration.
5. Review runner resource consumption.
6. Document the optimization results.

### 🖆 Exercise: Add Code Quality Checks

1. Configure ESLint.
2. Add a lint script.
3. Add TypeScript type checking if applicable.
4. Integrate both into the CI workflow.
5. Introduce a controlled code-quality failure.
6. Verify that CI blocks the invalid change.

# 🗁 Key Takeaways

* Continuous Integration encourages frequent code integration.
* Automated pipelines validate changes after repository events.
* A CI pipeline commonly includes checkout, dependency installation, quality checks, builds, and tests.
* Pull-request validation helps prevent broken changes from entering important branches.
* Automated tests provide fast feedback.
* Small commits and short-lived branches reduce integration complexity.
* Dependency caching and parallel jobs can improve pipeline performance.
* Flaky tests and broken builds should be investigated promptly.
* CI security requires protected credentials and controlled execution permissions.
* A reliable CI process keeps the main development branch consistently validated.
