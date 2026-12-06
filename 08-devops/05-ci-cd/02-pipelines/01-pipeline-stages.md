# CI/CD Pipeline Stages

CI/CD pipeline stages are logical phases that organize the software delivery process into manageable units.

Each stage performs a specific responsibility, such as retrieving source code, building the application, executing tests, packaging artifacts, or deploying software.

A well-structured pipeline ensures that changes pass through the required validation steps before reaching production.

# 🗁 Understanding Pipeline Stages

### 🖆 What Is a Pipeline Stage?

A pipeline stage represents a major phase in an automated software delivery workflow.

For example:

* Source: Retrieve application code.
* Build: Compile or package the application.
* Test: Validate application behavior.
* Package: Generate deployable artifacts.
* Deploy: Release the application to an environment.
* Verify: Confirm deployment health.

Stages provide a logical structure for organizing jobs and controlling execution order.

### 🖆 Basic Pipeline Flow

```mermaid id="8a5v2k"
flowchart TD
    A["Source"] --> B["Build"]
    B --> C["Test"]
    C --> D["Package"]
    D --> E["Deploy"]
    E --> F["Verify"]
```

### 🖆 Pipeline Stage vs Job vs Step

| Concept | Description | Example |
|---|---|---|
| Pipeline | Complete automated process | Application delivery |
| Stage | Logical phase | Testing |
| Job | Unit of execution | Integration test job |
| Step | Individual operation | Execute `npm test` |
| Runner | Execution environment | Ubuntu runner |

Not every CI/CD platform explicitly implements stages. Some platforms organize execution primarily through jobs and dependency relationships.

# 🗁 Source Stage

The source stage retrieves application code and identifies the revision being processed.

### 🖆 Source Stage Responsibilities

* Checkout repository contents.
* Identify the commit SHA.
* Retrieve required source files.
* Determine the triggering branch or tag.
* Access required submodules.
* Prepare source code for later stages.

### 🖆 Git Checkout

Example:

```bash
git clone https://github.com/example/my-app.git

cd my-app

git checkout main
```

In an automated pipeline, the source checkout operation should use the exact revision associated with the triggering event rather than blindly retrieving the latest branch state.

### 🖆 GitHub Actions Checkout

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v4
```

### 🖆 Source Metadata

Useful source metadata includes:

| Metadata | Purpose |
|---|---|
| Commit SHA | Identifies exact source revision |
| Branch | Identifies development branch |
| Tag | Identifies release version |
| Author | Identifies commit author |
| Repository | Identifies source location |
| Event | Identifies pipeline trigger |

This information improves traceability throughout the delivery process.

# 🗁 Dependency Installation Stage

The dependency installation stage retrieves the libraries and tools required to build and test the application.

### 🖆 Dependency Installation Responsibilities

* Install application dependencies.
* Use lockfiles.
* Configure package registries.
* Authenticate to private registries where required.
* Prepare build tools.
* Cache reusable dependencies.

### 🖆 Node.js Dependencies

```bash
npm ci
```

`npm ci` installs dependencies according to the lockfile and is generally preferred for automated CI environments.

### 🖆 Python Dependencies

```bash
python -m pip install -r requirements.txt
```

### 🖆 Java Dependencies

```bash
mvn dependency:resolve
```

### 🖆 Dependency Caching

Caching reduces repeated downloads.

Example:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

### 🖆 Dependency Security

Dependencies should be validated for:

* Known vulnerabilities.
* Untrusted package sources.
* Unexpected version changes.
* License requirements.
* Dependency confusion risks.

# 🗁 Code Quality Stage

The code quality stage checks whether source code follows established standards and engineering rules.

### 🖆 Formatting Checks

Formatting tools enforce consistent source-code formatting.

Example:

```bash
npx prettier --check .
```

### 🖆 Linting

Linting identifies potential programming errors and style violations.

Example:

```bash
npm run lint
```

### 🖆 Type Checking

Type checking identifies incompatible or invalid type usage.

Example:

```bash
npx tsc --noEmit
```

### 🖆 Static Code Analysis

Static analysis examines source code without executing the application.

It can identify:

* Potential defects.
* Code complexity.
* Unsafe programming patterns.
* Maintainability issues.
* Security weaknesses.

### 🖆 Code Quality Pipeline

```mermaid id="5v4kn3"
flowchart TD
    A["Source Code"] --> B["Formatting"]
    B --> C["Linting"]
    C --> D["Type Checking"]
    D --> E["Static Analysis"]
    E --> F{"Quality Passed?"}
    F -->|Yes| G["Continue Pipeline"]
    F -->|No| H["Report Failure"]
```

# 🗁 Build Stage

The build stage transforms source code into an executable or deployable application output.

### 🖆 Build Responsibilities

* Compile source code.
* Bundle application modules.
* Generate production assets.
* Resolve build-time dependencies.
* Apply build configuration.
* Produce build outputs.

### 🖆 Node.js Build

```bash
npm run build
```

### 🖆 Java Build

```bash
mvn clean package
```

### 🖆 Frontend Build

```bash
npm run build
```

A frontend build may generate:

```text
dist/
├── index.html
├── assets/
│   ├── app.js
│   └── app.css
└── favicon.ico
```

### 🖆 Docker Build

```bash
docker build -t my-app:1.0.0 .
```

### 🖆 Build Reproducibility

A reproducible build should use:

* Explicit runtime versions.
* Dependency lockfiles.
* Consistent build environments.
* Controlled build configuration.
* Versioned build tools.

The build stage should fail if compilation or packaging fails.

# 🗁 Test Stage

The test stage validates application correctness before the artifact progresses through the pipeline.

### 🖆 Unit Testing

Unit tests validate individual functions or components.

Example:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

function add(a, b) {
  return a + b;
}

test("adds two numbers", () => {
  assert.equal(add(2, 3), 5);
});
```

Execute:

```bash
npm test
```

### 🖆 Integration Testing

Integration tests validate interactions between application components.

Examples:

* Application and database communication.
* API and authentication integration.
* Service-to-service communication.
* Message broker integration.

### 🖆 API Testing

API tests validate endpoint behavior.

Example:

```bash
curl --fail http://localhost:3000/health
```

### 🖆 End-to-End Testing

End-to-end tests validate complete user workflows.

Examples:

* Registration.
* Authentication.
* Checkout.
* Payment processing.

### 🖆 Test Coverage

Coverage reports help identify which parts of the application are exercised by tests.

Common measurements include:

* Line coverage.
* Statement coverage.
* Branch coverage.
* Function coverage.

High coverage does not automatically guarantee test quality. Tests must verify meaningful behavior and important failure conditions.

# 🗁 Security Scanning Stage

The security stage identifies vulnerabilities and insecure configurations before software reaches production.

### 🖆 Dependency Scanning

Dependency scanning identifies vulnerable third-party packages.

Example:

```bash
npm audit
```

The pipeline should define how vulnerabilities are classified and which severity levels block releases.

### 🖆 Secret Scanning

Secret scanning searches for exposed credentials such as:

* API keys.
* Access tokens.
* Passwords.
* Private keys.
* Database credentials.

### 🖆 Static Application Security Testing

SAST examines application source code for potential security weaknesses.

Examples include:

* SQL injection risks.
* Cross-site scripting vulnerabilities.
* Insecure deserialization.
* Unsafe file handling.
* Weak cryptographic usage.

### 🖆 Container Image Scanning

Container image scanning examines operating system packages and application dependencies.

Example using Trivy:

```bash
trivy image my-app:1.0.0
```

### 🖆 Security Gate

A security gate defines whether identified issues prevent pipeline progression.

```mermaid id="a9h2mc"
flowchart TD
    A["Security Scan"] --> B["Analyze Findings"]
    B --> C{"Acceptable Risk?"}
    C -->|Yes| D["Continue Pipeline"]
    C -->|No| E["Block Pipeline"]
    E --> F["Remediate Vulnerabilities"]
    F --> A
```

# 🗁 Package Stage

The package stage creates a versioned output that can be distributed and deployed.

### 🖆 Common Package Types

| Artifact | Example |
|---|---|
| Docker image | `my-app:1.0.0` |
| Java package | `my-app.jar` |
| Frontend bundle | `dist/` |
| Python package | `.whl` |
| Deployment archive | `.tar.gz` |
| Helm chart | `.tgz` |

### 🖆 Artifact Versioning

Artifacts should have unique and traceable identities.

Examples:

```text
my-app:1.0.0
my-app:1.0.1
my-app:1.1.0
```

A commit-based identifier can also be used:

```text
my-app:8f3a9c2d
```

For container images, prefer immutable digests when referencing exact production artifacts.

### 🖆 Artifact Metadata

Useful artifact metadata includes:

* Application name.
* Artifact version.
* Source commit SHA.
* Build timestamp.
* Build environment.
* Dependency information.
* Checksums or digest.
* Build provenance.

### 🖆 Build Once, Deploy Many

A validated artifact should be promoted through environments without rebuilding it.

```mermaid id="h0y7dv"
flowchart TD
    A["Build Application"] --> B["Versioned Artifact"]
    B --> C["Artifact Registry"]
    C --> D["Development"]
    C --> E["Staging"]
    C --> F["Production"]
```

# 🗁 Artifact Publishing Stage

The publishing stage uploads generated artifacts to a registry or artifact repository.

### 🖆 Container Registry

Example:

```bash
docker tag my-app:1.0.0 \
  ghcr.io/example/my-app:1.0.0

docker push ghcr.io/example/my-app:1.0.0
```

### 🖆 npm Registry

Publish a Node.js package:

```bash
npm publish
```

### 🖆 Maven Repository

Publish a Java package:

```bash
mvn deploy
```

### 🖆 Artifact Repository Responsibilities

* Store versioned artifacts.
* Control access.
* Preserve artifact integrity.
* Support artifact retrieval.
* Maintain retention policies.
* Provide audit information.

# 🗁 Deployment Stage

The deployment stage releases the validated artifact into a target environment.

### 🖆 Deployment Environments

| Environment | Purpose |
|---|---|
| Development | Early integration |
| Testing | Functional and integration validation |
| Staging | Production-like release validation |
| Production | Serves real users |

### 🖆 Deployment Strategies

Common strategies include:

* Recreate deployment.
* Rolling deployment.
* Blue-green deployment.
* Canary deployment.
* Shadow deployment.

The appropriate strategy depends on availability requirements, infrastructure, and application compatibility.

### 🖆 Deploying to a Linux Server

An application deployment script may execute:

```bash
#!/usr/bin/env bash

set -euo pipefail

APP_DIR="/opt/my-app"

cd "$APP_DIR"

git pull --ff-only origin main

npm ci --omit=dev

npm run build

sudo systemctl restart my-app

sudo systemctl status my-app --no-pager
```

This is a basic deployment example. Production pipelines should deploy a versioned artifact rather than relying on an uncontrolled source checkout.

### 🖆 Deploying to Kubernetes

```bash
kubectl set image deployment/my-app \
  my-app=ghcr.io/example/my-app:1.0.0

kubectl rollout status deployment/my-app
```

The deployment should reference the exact artifact that passed validation.

# 🗁 Verification Stage

The verification stage confirms that the deployed application is functioning correctly.

### 🖆 Health Checks

A health endpoint provides a basic application availability check.

Example:

```javascript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok"
  });
});
```

### 🖆 Smoke Testing

Smoke tests verify critical application functionality after deployment.

Examples:

```bash
curl --fail https://example.com/health
```

```bash
curl --fail https://example.com/api/status
```

### 🖆 Readiness Validation

Readiness checks determine whether an application instance is prepared to receive traffic.

### 🖆 Deployment Monitoring

Observe:

* HTTP error rates.
* Response latency.
* Request throughput.
* CPU usage.
* Memory usage.
* Application logs.
* Database connectivity.

### 🖆 Verification Workflow

```mermaid id="m58g4z"
flowchart TD
    A["Deployment Completed"] --> B["Health Check"]
    B --> C["Smoke Tests"]
    C --> D["Monitor Metrics"]
    D --> E{"Healthy?"}
    E -->|Yes| F["Release Successful"]
    E -->|No| G["Recovery or Rollback"]
```

# 🗁 Approval and Quality Gates

### 🖆 What Is a Quality Gate?

A quality gate is a set of conditions that must be satisfied before a pipeline can progress.

Examples:

* All required tests pass.
* No prohibited security vulnerabilities exist.
* Code quality requirements are satisfied.
* Build artifacts are generated successfully.
* Deployment health checks pass.

### 🖆 Automated Quality Gates

Automated quality gates use measurable conditions.

Example:

```yaml
jobs:
  deploy:
    needs:
      - build
      - test

    if: success()

    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deploying validated application"
```

### 🖆 Manual Approval Gates

Some organizations require human approval before sensitive deployment operations.

Common examples:

* Production releases.
* Infrastructure changes.
* Database migration releases.
* High-risk security changes.

Manual approval is generally a release control in Continuous Delivery. Continuous Deployment aims to automate the decision using predefined validation and risk controls.

# 🗁 Pipeline Stage Dependencies

### 🖆 Sequential Execution

Sequential execution is appropriate when a stage requires the output of a previous stage.

Example:

```mermaid id="b22v1m"
flowchart TD
    A["Source"] --> B["Build"]
    B --> C["Test"]
    C --> D["Package"]
    D --> E["Deploy"]
```

### 🖆 Parallel Execution

Independent validation stages can run simultaneously.

```mermaid id="5s42qe"
flowchart TD
    A["Source"] --> B["Lint"]
    A --> C["Unit Tests"]
    A --> D["Security Scan"]
    B --> E["Build"]
    C --> E
    D --> E
    E --> F["Deploy"]
```

### 🖆 Dependency Management

When designing dependencies:

* Ensure required outputs are available.
* Avoid unnecessary stage dependencies.
* Prevent deployment after validation failure.
* Use explicit job relationships.
* Preserve artifact identity across jobs.

# 🗁 Example Multi-Stage GitHub Actions Pipeline

### 🖆 Project Structure

```text
my-app/
├── src/
├── tests/
├── package.json
├── package-lock.json
├── Dockerfile
└── .github/
    └── workflows/
        └── ci.yml
```

### 🖆 Pipeline Configuration

Create:

```text
.github/workflows/ci.yml
```

Example:

```yaml
name: Multi-Stage CI Pipeline

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  source:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Display commit
        run: git rev-parse HEAD

  quality:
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

      - name: Run lint
        run: npm run lint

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

  build:
    needs:
      - quality
      - test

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

      - name: Build application
        run: npm run build

      - name: Upload build output
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/
```

This example demonstrates independent quality and testing jobs followed by a dependent build stage.

The build job assumes that the application generates a `dist/` directory.

A complete delivery pipeline can extend this configuration with image publishing, deployment, and verification stages.

# 🗁 Pipeline Stage Optimization

### 🖆 Order Stages by Execution Cost

Place inexpensive checks early when they can prevent expensive operations.

Example:

1. Formatting.
2. Linting.
3. Type checking.
4. Unit testing.
5. Build.
6. Integration testing.
7. Security scanning.
8. Packaging.
9. Deployment.

The exact order should account for dependencies and security requirements.

### 🖆 Use Parallel Jobs

Run independent operations concurrently.

This reduces total pipeline duration when runner capacity is sufficient.

### 🖆 Cache Dependencies

Use dependency caches to avoid repeated downloads.

### 🖆 Reuse Build Outputs

Transfer build artifacts between jobs rather than rebuilding unnecessarily.

### 🖆 Avoid Duplicate Validation

Do not execute identical expensive checks in multiple stages unless there is a specific validation reason.

# 🗁 Common Pipeline Stage Problems

### 🖆 Dependency Installation Failure

**Possible causes:**

* Registry unavailable.
* Invalid lockfile.
* Incompatible runtime.
* Private registry authentication failure.

**Resolution:**

* Inspect package-manager logs.
* Validate lockfiles.
* Check runtime versions.
* Verify registry connectivity and credentials.

### 🖆 Build Failure

**Possible causes:**

* Compilation errors.
* Missing dependencies.
* Incorrect build configuration.
* Environment differences.

**Resolution:**

* Reproduce the build locally.
* Inspect compiler output.
* Verify configuration.
* Correct the source or build process.

### 🖆 Test Failure

**Possible causes:**

* Application defects.
* Incorrect test data.
* Unavailable external dependencies.
* Flaky tests.

**Resolution:**

* Identify the failing test.
* Reproduce the issue.
* Inspect test reports.
* Fix the underlying problem.

### 🖆 Artifact Publishing Failure

**Possible causes:**

* Registry authentication problems.
* Insufficient permissions.
* Duplicate immutable version.
* Network connectivity issues.

**Resolution:**

* Verify registry credentials.
* Check repository permissions.
* Use a unique version identifier.
* Inspect publishing logs.

### 🖆 Deployment Failure

**Possible causes:**

* Invalid configuration.
* Insufficient infrastructure resources.
* Missing secrets.
* Unavailable services.
* Incompatible database schema.

**Resolution:**

* Inspect deployment logs.
* Verify configuration.
* Check infrastructure health.
* Validate dependencies.
* Execute the defined recovery procedure.

# 🗁 Practical Exercises

### 🖆 Exercise: Create Pipeline Stages

1. Create a Node.js application.
2. Configure a source checkout stage.
3. Add dependency installation.
4. Add linting.
5. Add unit tests.
6. Add a build stage.
7. Upload the build artifact.
8. Verify stage dependencies.

### 🖆 Exercise: Add Security Scanning

1. Add dependency scanning.
2. Add secret scanning.
3. Scan a Docker image.
4. Define security failure conditions.
5. Verify that prohibited findings stop the pipeline.

### 🖆 Exercise: Implement Artifact Publishing

1. Build a Docker image.
2. Tag it using a commit identifier.
3. Authenticate with a container registry.
4. Push the image.
5. Record the image digest.
6. Verify that the artifact can be retrieved.

### 🖆 Exercise: Implement Deployment Verification

1. Deploy an application to staging.
2. Add a health endpoint.
3. Execute smoke tests.
4. Inspect application logs.
5. Verify response latency and error rates.
6. Configure a failure response.

### 🖆 Exercise: Optimize Stage Execution

1. Measure the initial pipeline duration.
2. Identify independent stages.
3. Configure parallel execution.
4. Enable dependency caching.
5. Reuse build artifacts.
6. Compare execution times.
7. Document the improvements.

# 🗁 Key Takeaways

* Pipeline stages organize software delivery into logical phases.
* Source, dependency installation, quality, build, test, security, package, publish, deploy, and verification are common stages.
* Jobs and steps implement individual stage operations.
* Sequential execution handles dependencies.
* Parallel execution improves efficiency when operations are independent.
* Quality gates prevent invalid changes from progressing.
* Immutable artifacts improve traceability and deployment consistency.
* Health checks and smoke tests verify deployment success.
* Pipeline optimization should reduce unnecessary work without weakening validation.
* Every stage should have a clear responsibility, observable outcome, and failure-handling strategy.
