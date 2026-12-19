# Set Up a CI Pipeline

Continuous Integration (CI) is a software development practice in which developers frequently integrate code changes into a shared repository. Each integration triggers automated processes that validate the changes through dependency installation, code quality checks, automated tests, and application builds.

A CI pipeline helps teams identify defects early, maintain code quality, and reduce integration problems before changes reach production.

A typical CI pipeline performs the following tasks:

* Retrieves source code from a version control repository.
* Installs project dependencies.
* Runs formatting and linting checks.
* Performs static analysis.
* Executes automated tests.
* Builds the application.
* Generates reports and artifacts.
* Reports the pipeline result.

This recipe demonstrates how to create a practical CI pipeline using GitHub Actions.

# 🗁 Learning Objectives

After completing this recipe, you should be able to:

* Understand continuous integration concepts.
* Identify the stages of a CI pipeline.
* Configure automated workflows using GitHub Actions.
* Run automated tests on code changes.
* Configure dependency caching.
* Manage workflow environment variables and secrets.
* Generate and retain build artifacts.
* Troubleshoot failed CI jobs.
* Apply CI security and performance best practices.

# 🗁 Prerequisites

* Basic Git and GitHub knowledge.
* A GitHub repository containing an application.
* Node.js and npm installed locally for the example project.
* Basic understanding of JavaScript and JSON.
* Familiarity with YAML syntax.
* Basic knowledge of automated testing.

# 🗁 Understand Continuous Integration

Continuous Integration is the practice of frequently merging small code changes into a shared branch while automatically validating each change.

Without CI, developers may integrate code only after substantial independent development. This increases the risk of conflicting changes, incompatible dependencies, and difficult-to-diagnose defects.

With CI, every relevant push or pull request can trigger an automated validation workflow.

```mermaid
flowchart TD
    A["Developer Changes Code"] --> B["Commit Changes"]
    B --> C["Push to Repository"]
    C --> D["CI Pipeline Triggered"]
    D --> E["Install Dependencies"]
    E --> F["Code Quality Checks"]
    F --> G["Automated Tests"]
    G --> H["Build Application"]
    H --> I{"All Checks Passed?"}
    I -->|Yes| J["Validation Successful"]
    I -->|No| K["Report Failure"]
    K --> L["Developer Fixes Issues"]
    L --> B
```

# 🗁 Understand CI Pipeline Components

A CI pipeline consists of multiple stages that validate the application.

| Component | Responsibility |
|---|---|
| Source checkout | Retrieves the repository code |
| Runtime setup | Installs or configures the required runtime |
| Dependency installation | Installs project dependencies |
| Linting | Identifies code quality and style problems |
| Formatting checks | Verifies consistent source formatting |
| Static analysis | Detects potential defects without executing the application |
| Unit testing | Tests individual functions and components |
| Integration testing | Verifies interactions between application components |
| Build | Produces deployable application output |
| Artifact storage | Retains generated files for later use |
| Notifications | Reports workflow success or failure |

# 🗁 Understand GitHub Actions

GitHub Actions is an automation platform integrated into GitHub repositories.

It allows developers to define workflows that execute automatically when repository events occur.

A workflow is defined in a YAML file inside:

```text
.github/workflows/
```

Example repository structure:

```text
my-project/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
├── tests/
├── package.json
├── package-lock.json
└── README.md
```

Important GitHub Actions concepts:

| Concept | Description |
|---|---|
| Workflow | An automated process defined in YAML |
| Event | An activity that triggers a workflow |
| Job | A collection of steps executed on a runner |
| Step | An individual task inside a job |
| Action | A reusable automation component |
| Runner | The machine that executes workflow jobs |
| Artifact | A file or collection of files retained from a workflow |
| Secret | Encrypted configuration value used by workflows |
| Variable | Non-sensitive configuration value |

# 🗁 Create a Sample Node.js Project

Create a project directory:

```bash
mkdir ci-node-project
cd ci-node-project
```

Initialize the project:

```bash
npm init -y
```

Install Jest as a development dependency:

```bash
npm install --save-dev jest
```

Create the following directory structure:

```text
ci-node-project/
├── src/
│   └── calculator.js
├── tests/
│   └── calculator.test.js
├── package.json
└── package-lock.json
```

Create `src/calculator.js`:

```javascript
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

function multiply(a, b) {
  return a * b;
}

function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero is not allowed");
  }

  return a / b;
}

module.exports = {
  add,
  subtract,
  multiply,
  divide,
};
```

Create `tests/calculator.test.js`:

```javascript
const {
  add,
  subtract,
  multiply,
  divide,
} = require("../src/calculator");

describe("Calculator", () => {
  test("adds two numbers", () => {
    expect(add(5, 3)).toBe(8);
  });

  test("subtracts two numbers", () => {
    expect(subtract(5, 3)).toBe(2);
  });

  test("multiplies two numbers", () => {
    expect(multiply(5, 3)).toBe(15);
  });

  test("divides two numbers", () => {
    expect(divide(10, 2)).toBe(5);
  });

  test("rejects division by zero", () => {
    expect(() => divide(10, 0)).toThrow(
      "Division by zero is not allowed"
    );
  });
});
```

# 🗁 Configure npm Scripts

Open `package.json` and configure the test script.

```json
{
  "name": "ci-node-project",
  "version": "1.0.0",
  "description": "Node.js project for CI pipeline demonstration",
  "main": "src/calculator.js",
  "scripts": {
    "test": "jest",
    "test:ci": "jest --ci --coverage"
  },
  "devDependencies": {
    "jest": "^30.0.0"
  }
}
```

The dependency version in your actual project should be managed by npm and recorded in `package-lock.json`. Do not manually replace installed versions simply to match this example.

Run the tests locally:

```bash
npm test
```

Run the CI-oriented test command:

```bash
npm run test:ci
```

The `--ci` option configures Jest for continuous integration environments. The `--coverage` option collects code coverage information.

# 🗁 Create the GitHub Repository

Initialize Git:

```bash
git init
```

Create a `.gitignore` file:

```gitignore
node_modules/
coverage/
.env
.env.*
!.env.example
dist/
build/
```

Add the project files:

```bash
git add .
```

Commit the changes:

```bash
git commit -m "Initial Node.js project"
```

Create an empty GitHub repository, then connect it:

```bash
git branch -M main

git remote add origin https://github.com/USERNAME/ci-node-project.git

git push -u origin main
```

Replace `USERNAME` with your GitHub username and use the correct repository URL.

# 🗁 Create the First CI Workflow

Create the workflow directory:

```bash
mkdir -p .github/workflows
```

Create the workflow file:

```bash
touch .github/workflows/ci.yml
```

Add the following configuration:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  build:
    name: Test and Build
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
        run: npm run test:ci
```

This workflow executes when code is pushed to `main` or when a pull request targets `main`.

The workflow performs these operations:

* Checks out the repository.
* Configures Node.js.
* Enables npm dependency caching.
* Installs dependencies using the lockfile.
* Runs automated tests and collects coverage.

`npm ci` is preferred for CI environments because it performs a clean installation based on the committed lockfile.

# 🗁 Understand Workflow Triggers

GitHub Actions workflows can execute in response to different repository events.

Common triggers include:

| Trigger | Purpose |
|---|---|
| `push` | Executes when commits are pushed |
| `pull_request` | Executes for pull request activity |
| `workflow_dispatch` | Allows manual execution |
| `schedule` | Executes on a cron schedule |
| `release` | Executes when a release event occurs |
| `workflow_call` | Allows another workflow to call the workflow |

Example workflow with multiple triggers:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

The `workflow_dispatch` event allows authorized users to start the workflow manually through the GitHub interface or supported API.

# 🗁 Understand Jobs and Steps

A workflow contains one or more jobs. Each job runs on a runner and contains individual steps.

By default, jobs execute independently and may run in parallel.

Example:

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run tests
        run: echo "Running tests"

  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build application
        run: echo "Building application"
```

To make one job wait for another, use `needs`.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run tests
        run: echo "Tests completed"

  build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Build application
        run: echo "Build completed"
```

The `build` job starts only after `test` succeeds.

```mermaid
flowchart TD
    A["Workflow Triggered"] --> B["Test Job"]
    A --> C["Independent Job"]
    B --> D{"Test Successful?"}
    D -->|Yes| E["Build Job"]
    D -->|No| F["Build Job Skipped"]
    E --> G["Workflow Result"]
    F --> G
    C --> G
```

# 🗁 Configure Code Quality Checks

Automated linting identifies common programming mistakes and enforces coding conventions.

Install ESLint:

```bash
npm install --save-dev eslint
```

Initialize ESLint using the configuration wizard:

```bash
npx eslint --init
```

Follow the prompts to generate a configuration compatible with your project.

Add a lint script to `package.json`:

```json
{
  "scripts": {
    "lint": "eslint .",
    "test": "jest",
    "test:ci": "jest --ci --coverage"
  }
}
```

Update the workflow:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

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

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm run test:ci
```

A failed lint or test command causes the job to fail, preventing later steps in that job from running unless failure handling is explicitly configured.

# 🗁 Add an Application Build Stage

A production build verifies that the application can be compiled into deployable output.

For this Node.js example, add a build script to `package.json`:

```json
{
  "scripts": {
    "lint": "eslint .",
    "test": "jest",
    "test:ci": "jest --ci --coverage",
    "build": "node -e \"console.log('Build completed')\""
  }
}
```

This is a demonstration build command, not a real bundling process. For an actual application, replace it with the project's build tool, such as TypeScript, Vite, Webpack, or another framework-specific command.

Add the build stage to the workflow:

```yaml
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

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm run test:ci

      - name: Build application
        run: npm run build
```

# 🗁 Configure Dependency Caching

Dependency installation can consume significant time in repeated CI executions.

GitHub Actions supports dependency caching through `actions/setup-node`.

Example:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
    cache-dependency-path: package-lock.json
```

The cache uses the dependency lockfile to identify the dependency state.

When dependencies have not changed, the workflow can reuse a compatible cached package download instead of downloading everything again.

For npm projects, caching the npm download cache does not replace dependency installation. Continue using:

```bash
npm ci
```

# 🗁 Configure Environment Variables

Applications often require environment-specific configuration during testing and building.

Define non-sensitive variables in the workflow:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test
      LOG_LEVEL: error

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
        run: npm run test:ci
```

Environment variables can be defined at different levels:

| Level | Scope |
|---|---|
| Workflow | All jobs and steps |
| Job | All steps within one job |
| Step | Only the specified step |

For sensitive values, use GitHub repository, organization, or environment secrets.

Example:

```yaml
- name: Run integration tests
  run: npm run test:integration
  env:
    DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
```

Never hardcode passwords, private keys, database credentials, or access tokens in workflow files.

# 🗁 Configure GitHub Secrets

GitHub Actions secrets provide protected storage for sensitive workflow configuration.

To create a repository secret:

1. Open the GitHub repository.
2. Navigate to Settings.
3. Open Secrets and variables.
4. Select Actions.
5. Create a new repository secret.
6. Enter the secret name and value.

Example secret:

```text
TEST_DATABASE_URL
```

Access it inside a workflow:

```yaml
env:
  DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
```

Use the least amount of secret access necessary. Avoid exposing secrets through command-line arguments, logs, generated artifacts, or debugging output.

# 🗁 Configure Build Artifacts

Build artifacts are files generated during workflow execution and retained for later inspection or use.

Examples include:

* Compiled application files.
* Test reports.
* Coverage reports.
* Distribution packages.
* Deployment bundles.

Use `actions/upload-artifact` to upload a build directory.

```yaml
- name: Upload build artifact
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: dist/
    if-no-files-found: error
    retention-days: 7
```

Use this configuration only when the project actually generates a `dist/` directory.

To download an artifact in a later workflow job:

```yaml
- name: Download build artifact
  uses: actions/download-artifact@v4
  with:
    name: application-build
    path: downloaded-build/
```

Artifacts allow validated build outputs to be reused without rebuilding the application unnecessarily.

# 🗁 Configure Test Coverage Reports

Code coverage measures how much of the source code is exercised by automated tests.

Jest can generate coverage reports:

```bash
npx jest --coverage
```

A typical output includes:

```text
-------------------|---------|----------|---------|---------
File               | % Stmts | % Branch | % Funcs | % Lines
-------------------|---------|----------|---------|---------
calculator.js      |     100 |      100 |     100 |     100
-------------------|---------|----------|---------|---------
All files          |     100 |      100 |     100 |     100
-------------------|---------|----------|---------|---------
```

Upload the generated coverage directory:

```yaml
- name: Upload coverage report
  uses: actions/upload-artifact@v4
  with:
    name: test-coverage
    path: coverage/
    if-no-files-found: warn
    retention-days: 7
```

Coverage percentages help identify untested code, but high coverage alone does not guarantee that tests are effective or that the application is correct.

# 🗁 Configure a Complete CI Workflow

The following workflow combines checkout, runtime setup, dependency installation, linting, testing, building, and artifact storage.

Create `.github/workflows/ci.yml`:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  validate:
    name: Validate Application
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

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm run test:ci

      - name: Build application
        run: npm run build

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-coverage
          path: coverage/
          if-no-files-found: warn
          retention-days: 7

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/
          if-no-files-found: error
          retention-days: 7
```

This example assumes the project has working `lint`, `test:ci`, and `build` scripts and generates both `coverage/` and `dist/` directories.

For the earlier calculator demonstration project, replace the example build command with the appropriate project build process and adjust artifact paths to match the actual output.

The `permissions` setting limits the workflow token to read-only repository content access.

The `concurrency` setting prevents unnecessary overlapping executions for the same workflow and Git reference.

# 🗁 Understand Workflow Execution Order

The complete CI pipeline follows a predictable execution sequence.

```mermaid
flowchart TD
    A["Push or Pull Request"] --> B["GitHub Actions Event"]
    B --> C["Start Runner"]
    C --> D["Checkout Repository"]
    D --> E["Setup Runtime"]
    E --> F["Install Dependencies"]
    F --> G["Lint Source Code"]
    G --> H["Execute Tests"]
    H --> I["Build Application"]
    I --> J["Upload Artifacts"]
    J --> K["Workflow Completed"]
```

A failure in a required step normally causes subsequent steps in that job to be skipped.

The workflow status becomes failed, making the problem visible in the GitHub Actions interface.

# 🗁 Configure Matrix Testing

Matrix builds allow a workflow to run the same job against multiple runtime versions or operating systems.

This is useful when an application supports multiple Node.js versions.

Example:

```yaml
name: Node.js Compatibility

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        node-version:
          - 20
          - 22
          - 24

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

Each matrix combination runs as a separate job.

`fail-fast: false` allows other matrix jobs to continue even if one combination fails.

Choose runtime versions according to the application's supported versions and the compatibility requirements of its dependencies.

# 🗁 Configure Conditional Steps

GitHub Actions supports expressions for controlling when jobs and steps execute.

Example:

```yaml
- name: Run deployment validation
  if: github.ref == 'refs/heads/main'
  run: echo "Running main branch validation"
```

Common status functions include:

| Function | Purpose |
|---|---|
| `success()` | Previous required steps succeeded |
| `failure()` | A previous step or job failed |
| `always()` | Executes regardless of previous step results |
| `cancelled()` | The workflow or job was cancelled |

Example failure notification step:

```yaml
- name: Report failure
  if: failure()
  run: echo "CI pipeline failed"
```

Conditional execution is useful for reports, notifications, cleanup, and branch-specific validation.

# 🗁 Configure Pull Request Validation

Pull request validation ensures proposed changes pass CI checks before being merged.

A common workflow trigger is:

```yaml
on:
  pull_request:
    branches:
      - main
```

Recommended pull request checks:

* Dependency installation.
* Code formatting.
* Linting.
* Unit tests.
* Integration tests.
* Application build.
* Security and dependency checks.

Configure branch protection or repository rulesets to require successful CI checks before merging.

This helps prevent unvalidated changes from entering important branches.

# 🗁 Commit and Push the CI Workflow

Add the workflow:

```bash
git add .github/workflows/ci.yml
```

Commit the changes:

```bash
git commit -m "Add GitHub Actions CI pipeline"
```

Push to GitHub:

```bash
git push origin main
```

GitHub automatically detects workflow files in `.github/workflows/` and executes matching workflows when their configured events occur.

# 🗁 Monitor CI Execution

Open the GitHub repository and navigate to the Actions tab.

You can inspect:

* Workflow execution history.
* Workflow status.
* Individual job results.
* Step execution logs.
* Failed commands.
* Execution duration.
* Uploaded artifacts.

Typical workflow statuses:

| Status | Meaning |
|---|---|
| Queued | Waiting for a runner |
| In progress | Workflow is executing |
| Success | All required jobs completed successfully |
| Failure | One or more required jobs failed |
| Cancelled | Execution was cancelled |
| Skipped | Job or step was not executed |

# 🗁 Troubleshoot Common CI Problems

**Dependency installation fails**

Possible causes:

* Incorrect `package.json`.
* Missing or outdated lockfile.
* Incompatible Node.js version.
* Dependency registry connectivity problems.

Solutions:

```bash
npm install
npm ci
```

Verify that `package-lock.json` is committed and consistent with `package.json`.

**Tests pass locally but fail in CI**

Possible causes:

* Different runtime versions.
* Environment-specific assumptions.
* Missing environment variables.
* Timezone or operating system differences.
* Tests depending on external services.

Solutions:

* Use a consistent Node.js version.
* Configure required test variables.
* Remove dependencies on local machine state.
* Use isolated test data.
* Reproduce the CI environment locally where practical.

**Workflow YAML is invalid**

Possible causes:

* Incorrect indentation.
* Invalid YAML syntax.
* Incorrect expression syntax.
* Misconfigured event triggers.

Solutions:

* Validate YAML syntax.
* Check GitHub Actions workflow documentation.
* Inspect the workflow error message.
* Verify indentation and quoting.

**Build artifact upload fails**

Possible causes:

* Incorrect artifact path.
* Build command did not generate output.
* Files were excluded.
* Artifact directory does not exist.

Solutions:

```bash
npm run build
ls -la dist/
```

Ensure that the workflow artifact path matches the actual build output.

**Workflow takes too long**

Possible causes:

* Repeated dependency downloads.
* Excessive test execution.
* Unnecessary workflow triggers.
* Large build processes.

Solutions:

* Configure dependency caching.
* Run independent jobs in parallel when appropriate.
* Avoid unnecessary workflow execution.
* Optimize tests and build scripts.
* Use appropriate runner resources.

**Workflow cannot access a resource**

Possible causes:

* Insufficient `GITHUB_TOKEN` permissions.
* Missing repository secrets.
* Incorrect environment protection rules.
* Restricted organization policies.

Solutions:

* Review workflow permissions.
* Configure the required secrets.
* Verify repository and organization policies.
* Grant only the permissions required by the job.

# 🗁 CI Security Best Practices

CI workflows execute code and can access repository resources, so workflow security is important.

Apply these practices:

* Use least-privilege `GITHUB_TOKEN` permissions.
* Store sensitive values in GitHub Secrets.
* Never commit credentials or private keys.
* Protect important branches.
* Require CI checks before merging.
* Review third-party actions before using them.
* Pin third-party actions to verified full commit SHAs when stronger supply-chain control is required.
* Keep workflow dependencies updated.
* Avoid executing untrusted pull request code with privileged secrets.
* Avoid exposing secrets in logs.
* Restrict deployment credentials to the environments that need them.
* Review permissions granted to reusable workflows.

# 🗁 CI Performance Best Practices

* Use `npm ci` for deterministic dependency installation.
* Enable dependency caching.
* Run independent jobs in parallel.
* Use matrix testing only when compatibility testing is required.
* Avoid redundant workflow triggers.
* Keep test suites focused and maintainable.
* Upload only necessary artifacts.
* Set reasonable artifact retention periods.
* Use concurrency controls to cancel outdated runs where appropriate.
* Monitor execution time and optimize slow stages.

# 🗁 Verification Checklist

* [ ] Node.js project is initialized.
* [ ] Application source code is committed.
* [ ] Automated tests execute locally.
* [ ] npm scripts are configured.
* [ ] GitHub repository is created.
* [ ] `.github/workflows/` directory exists.
* [ ] CI workflow YAML is valid.
* [ ] Workflow triggers are configured.
* [ ] GitHub Actions checks out the repository.
* [ ] Node.js runtime is configured.
* [ ] Dependencies install using `npm ci`.
* [ ] Linting executes successfully.
* [ ] Automated tests execute successfully.
* [ ] Application build completes successfully.
* [ ] Build artifacts are uploaded when required.
* [ ] Workflow permissions follow least privilege.
* [ ] Pull request validation is working.
* [ ] Workflow execution logs have been reviewed.

# 🗁 Useful References

* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
* [GitHub Actions Events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
* [GitHub Actions Security Hardening](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
* [GitHub Actions Artifacts](https://docs.github.com/en/actions/tutorials/store-and-share-data)
* [GitHub Actions Caching](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
* [npm Documentation](https://docs.npmjs.com/)
* [Jest Documentation](https://jestjs.io/docs/getting-started)
* [ESLint Documentation](https://eslint.org/docs/latest/)
