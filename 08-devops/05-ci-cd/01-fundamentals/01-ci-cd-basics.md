# CI/CD Basics

CI/CD is a software engineering approach that automates the integration, validation, delivery, and deployment of application changes.

It enables development teams to move code from a developer's workstation to production through repeatable, automated workflows.

CI/CD consists of three closely related practices:

* Continuous Integration (CI)
* Continuous Delivery (CD)
* Continuous Deployment (CD)

Understanding their differences is essential when designing reliable software delivery pipelines.

# 🗁 Continuous Integration (CI)

### 🖆 What Is Continuous Integration?

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically validating those changes.

Developers typically work on small changes, commit them to version control, and submit them through pull requests or direct integration.

An automated CI pipeline then performs checks such as:

* Dependency installation.
* Code formatting.
* Static analysis.
* Compilation or building.
* Unit testing.
* Integration testing.
* Security scanning.

The goal is to detect integration problems as early as possible.

### 🖆 CI Workflow

```mermaid
flowchart TD
    A["Developer Writes Code"] --> B["Commit Changes"]
    B --> C["Push to Repository"]
    C --> D["CI Pipeline Starts"]
    D --> E["Install Dependencies"]
    E --> F["Build Application"]
    F --> G["Run Automated Tests"]
    G --> H{"All Checks Passed?"}
    H -->|Yes| I["Changes Ready for Integration"]
    H -->|No| J["Report Failure"]
    J --> K["Developer Fixes Issues"]
    K --> B
```

### 🖆 Example CI Scenario

Suppose three developers are working on a web application:

* Developer A implements authentication.
* Developer B implements user profiles.
* Developer C implements payment processing.

Without continuous integration, these features might be combined only near the end of development. Integration conflicts and incompatible changes could remain undetected.

With CI:

1. Each developer commits changes frequently.
2. Changes are pushed to a shared repository.
3. Automated checks run.
4. Pull requests receive test results.
5. Developers fix detected problems.
6. Validated changes are integrated into the main branch.

This reduces the complexity of integrating large batches of changes.

### 🖆 Benefits of Continuous Integration

| Benefit | Description |
|---|---|
| Early detection | Identifies defects shortly after changes are introduced |
| Smaller integrations | Reduces the complexity of combining changes |
| Faster feedback | Developers receive automated test results |
| Better collaboration | Encourages frequent integration |
| Consistent validation | Applies the same checks to every change |
| Improved code quality | Enforces automated quality requirements |

# 🗁 Continuous Delivery

### 🖆 What Is Continuous Delivery?

Continuous Delivery is the practice of automatically building, testing, and preparing software so that it can be released to production whenever the organization chooses.

The application remains in a deployable state after passing the required pipeline stages.

A production release may still require an explicit approval or manual decision.

The key idea is:

**Every validated change should be ready for release.**

### 🖆 Continuous Delivery Workflow

```mermaid
flowchart TD
    A["Code Changes"] --> B["CI Pipeline"]
    B --> C["Build Application"]
    C --> D["Run Tests"]
    D --> E["Security Checks"]
    E --> F["Package Artifact"]
    F --> G["Deploy to Staging"]
    G --> H["Acceptance Tests"]
    H --> I{"Release Approved?"}
    I -->|Yes| J["Deploy to Production"]
    I -->|No| K["Keep Ready for Release"]
```

### 🖆 Example Continuous Delivery Scenario

Consider an e-commerce application.

A developer adds a new product-search feature.

The pipeline:

1. Checks out the source code.
2. Installs dependencies.
3. Builds the application.
4. Runs automated tests.
5. Performs security checks.
6. Creates a deployment artifact.
7. Deploys the artifact to staging.
8. Runs acceptance tests.
9. Waits for production approval.

Once the release is approved, the same validated artifact is deployed to production.

### 🖆 Benefits of Continuous Delivery

* Releases become more predictable.
* Production deployments require less manual preparation.
* Testing happens continuously.
* Deployment artifacts are prepared in advance.
* Release decisions become independent of build preparation.
* Teams can release features more frequently.

# 🗁 Continuous Deployment

### 🖆 What Is Continuous Deployment?

Continuous Deployment extends Continuous Delivery by automatically deploying every change that passes all required pipeline checks into production.

There is no routine manual production approval gate for each qualifying change.

The objective is to make validated changes available to users as quickly as possible.

### 🖆 Continuous Deployment Workflow

```mermaid
flowchart TD
    A["Code Changes"] --> B["CI Pipeline"]
    B --> C["Build"]
    C --> D["Automated Tests"]
    D --> E["Security and Quality Checks"]
    E --> F{"All Checks Passed?"}
    F -->|No| G["Stop Pipeline"]
    G --> H["Fix the Problem"]
    H --> A
    F -->|Yes| I["Publish Artifact"]
    I --> J["Deploy to Production"]
    J --> K["Post-Deployment Verification"]
    K --> L["Monitor Application"]
```

### 🖆 Example Continuous Deployment Scenario

A SaaS company maintains a web application with automated testing and production monitoring.

Whenever a developer merges a change into the protected main branch:

1. The pipeline builds the application.
2. Automated tests execute.
3. Security checks run.
4. The application is packaged.
5. The artifact is deployed to production.
6. Health checks verify the deployment.
7. Monitoring detects abnormal behavior.

If a required stage fails, the deployment does not proceed.

### 🖆 Benefits of Continuous Deployment

* Faster delivery of improvements.
* Smaller and more frequent production changes.
* Reduced manual release operations.
* Faster feedback from real users.
* Consistent deployment procedures.
* Better alignment between development and operations.

# 🗁 CI vs Continuous Delivery vs Continuous Deployment

### 🖆 Key Differences

| Practice | Main Responsibility | Production Deployment |
|---|---|---|
| Continuous Integration | Integrate and validate code changes | Not required |
| Continuous Delivery | Prepare validated changes for release | Usually requires approval or an explicit release decision |
| Continuous Deployment | Automatically release validated changes | Automatic |

### 🖆 Comparison Diagram

```mermaid
flowchart TD
    A["Code Commit"] --> B["Continuous Integration"]
    B --> C["Build and Test"]
    C --> D["Validated Artifact"]
    D --> E["Continuous Delivery"]
    E --> F["Production-Ready Release"]
    F --> G["Manual or Approved Release"]
    D --> H["Continuous Deployment"]
    H --> I["Automatic Production Release"]
```

### 🖆 Important Relationship

Continuous Integration is a foundation for both Continuous Delivery and Continuous Deployment.

Continuous Deployment includes the automated delivery capabilities of Continuous Delivery but removes the routine manual production release decision.

A useful way to remember the distinction:

* CI: Integrate and validate.
* Continuous Delivery: Keep ready to release.
* Continuous Deployment: Release automatically.

# 🗁 CI/CD Pipeline Fundamentals

### 🖆 What Is a Pipeline?

A CI/CD pipeline is an automated sequence of operations that transforms source code into a tested and deployable software release.

A pipeline defines:

* Trigger conditions.
* Execution environments.
* Build commands.
* Test procedures.
* Security checks.
* Artifact handling.
* Deployment operations.
* Failure-handling behavior.

### 🖆 Common Pipeline Stages

| Stage | Responsibility |
|---|---|
| Checkout | Retrieve source code |
| Dependencies | Install required packages |
| Lint | Check code quality and formatting |
| Build | Compile or package application |
| Test | Validate application behavior |
| Scan | Identify security vulnerabilities |
| Package | Create deployable artifact |
| Publish | Store artifact in a repository |
| Deploy | Release to an environment |
| Verify | Confirm deployment health |

### 🖆 Pipeline Execution Model

```mermaid
flowchart LR
    A["Source"] --> B["Build"]
    B --> C["Test"]
    C --> D["Scan"]
    D --> E["Package"]
    E --> F["Publish"]
    F --> G["Deploy"]
    G --> H["Verify"]
```

# 🗁 CI/CD Terminology

### 🖆 Source Code

Source code is the human-readable code developers create and maintain.

Examples:

* JavaScript.
* TypeScript.
* Python.
* PHP.
* Java.
* Go.

Source code is typically stored in a Git repository.

### 🖆 Build

A build transforms source code and dependencies into an application package or executable output.

Examples:

```bash
npm run build
```

```bash
mvn package
```

```bash
docker build -t my-app:1.0 .
```

Not every application requires compilation. Some applications are packaged or assembled instead.

### 🖆 Automated Testing

Automated testing executes predefined tests to verify application behavior.

Common categories:

* Unit tests.
* Integration tests.
* End-to-end tests.
* API tests.
* Acceptance tests.
* Performance tests.

Example:

```bash
npm test
```

### 🖆 Artifact

An artifact is a generated output produced by a build or pipeline stage.

Examples:

* JAR files.
* WAR files.
* ZIP archives.
* Compiled frontend assets.
* Docker images.
* Application packages.

Artifacts are stored in artifact repositories or container registries.

### 🖆 Deployment

Deployment is the process of installing or releasing an application into a target environment.

Common environments include:

* Development.
* Testing.
* Staging.
* Production.

### 🖆 Release

A release is a version of software made available to users or a target environment.

Deployment and release are related but not identical: software may be deployed without immediately being exposed to all users, for example through feature flags.

### 🖆 Pipeline Trigger

A trigger determines when a pipeline executes.

Common triggers include:

* Git push.
* Pull request.
* Merge request.
* Branch update.
* Tag creation.
* Scheduled execution.
* Manual execution.
* External event.

### 🖆 Runner or Agent

A runner or agent is the execution environment that runs pipeline jobs.

It may be:

* A hosted virtual machine.
* A self-hosted server.
* A container.
* A Kubernetes-based execution environment.

### 🖆 Environment

An environment represents a target deployment context.

Examples:

```text
development
staging
production
```

Each environment may have different configuration, credentials, infrastructure, and access policies.

# 🗁 CI/CD Implementation Example

### 🖆 Example Node.js CI Pipeline

Consider a Node.js application with this project structure:

```text
my-app/
├── src/
├── tests/
├── package.json
├── package-lock.json
└── .github/
    └── workflows/
        └── ci.yml
```

A simple GitHub Actions workflow:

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

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

This workflow:

1. Runs when code is pushed to `main`.
2. Runs when a pull request targets `main`.
3. Checks out the repository.
4. Sets up Node.js.
5. Installs locked dependencies.
6. Runs automated tests.
7. Builds the application.

It demonstrates Continuous Integration. It does not implement production deployment.

# 🗁 CI/CD Maturity

### 🖆 Manual Delivery

Characteristics:

* Manual builds.
* Manual testing.
* Manual deployment.
* Limited automation.
* Inconsistent release procedures.

### 🖆 Basic Automation

Characteristics:

* Automated builds.
* Automated unit tests.
* Version-controlled pipeline configuration.
* Basic deployment scripts.

### 🖆 Continuous Integration

Characteristics:

* Frequent code integration.
* Automated validation.
* Pull-request checks.
* Consistent build processes.

### 🖆 Continuous Delivery

Characteristics:

* Automated testing and packaging.
* Deployments to staging.
* Production-ready artifacts.
* Controlled production release decisions.

### 🖆 Continuous Deployment

Characteristics:

* Fully automated production releases for qualifying changes.
* Automated post-deployment verification.
* Strong monitoring and rollback capabilities.
* Continuous feedback.

# 🗁 CI/CD Best Practices

### 🖆 Keep Changes Small

Small changes are easier to test, review, integrate, and troubleshoot.

### 🖆 Automate Required Tests

Automate the tests that protect important application behavior.

### 🖆 Use Reproducible Builds

Use dependency lockfiles, controlled build environments, and consistent build tools.

### 🖆 Promote the Same Artifact

Build an artifact once and promote that exact artifact through staging and production.

Avoid rebuilding separately for every environment because the resulting artifacts may differ.

### 🖆 Secure Pipeline Credentials

Use protected secrets and short-lived credentials where supported.

Never commit passwords, private keys, or access tokens into source repositories.

### 🖆 Monitor Deployments

Use health checks, metrics, logs, and alerts to verify production behavior.

### 🖆 Prepare Recovery Procedures

Maintain rollback or forward-fix procedures appropriate to the application and its data model.

# 🗁 Practical Exercises

### 🖆 Exercise: Understand CI

1. Create a Git repository.
2. Create a simple Node.js application.
3. Add a test script.
4. Configure a CI workflow.
5. Push a code change.
6. Inspect the pipeline result.
7. Introduce a failing test.
8. Verify that the pipeline reports failure.

### 🖆 Exercise: Understand Continuous Delivery

1. Create a build pipeline.
2. Run automated tests.
3. Generate a build artifact.
4. Publish the artifact.
5. Deploy it to a staging environment.
6. Verify application behavior.
7. Add a manual production approval step.

### 🖆 Exercise: Understand Continuous Deployment

1. Create a test application.
2. Configure automated build and test stages.
3. Configure a production deployment job in a controlled environment.
4. Enable automatic deployment after successful validation.
5. Add a post-deployment health check.
6. Verify that failed tests prevent deployment.

# 🗁 Key Takeaways

* Continuous Integration automates code integration and validation.
* Continuous Delivery keeps validated software ready for release.
* Continuous Deployment automatically releases validated changes to production.
* CI/CD pipelines connect source control, builds, tests, artifacts, and deployments.
* Artifacts should be reproducible and traceable.
* The same validated artifact should be promoted across environments.
* Automated testing is essential for reliable software delivery.
* Pipeline security must be considered throughout the delivery process.
* Monitoring and recovery procedures help maintain production reliability.
* CI/CD improves software delivery through automation, consistency, and fast feedback.
