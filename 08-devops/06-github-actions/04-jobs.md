# GitHub Actions Jobs

Jobs are fundamental execution units in GitHub Actions workflows. A job contains one or more steps that execute on a runner.

Jobs allow developers to divide automation into independent tasks, establish execution dependencies, run operations concurrently, share outputs, and control workflow execution.

Understanding jobs is essential for designing scalable CI/CD pipelines.

# 🗁 Job Fundamentals

### 🖆 What Is a Job?

A job is a collection of steps executed together on a runner.

Each job is defined under the workflow's `jobs` property.

Example:

```yaml
name: Application CI

on:
  push:

jobs:
  build:
    name: Build Application
    runs-on: ubuntu-latest

    steps:
      - name: Display Message
        run: echo "Building application"

  test:
    name: Test Application
    runs-on: ubuntu-latest

    steps:
      - name: Display Message
        run: echo "Testing application"
```

In this example:

* `build` is the first job identifier.
* `test` is the second job identifier.
* Both jobs execute independently.
* Each job receives its own runner environment.

### 🖆 Job Structure

A job can contain several configuration properties.

```yaml
jobs:
  build:
    name: Build Application
    runs-on: ubuntu-latest

    permissions:
      contents: read

    timeout-minutes: 20

    env:
      NODE_ENV: production

    steps:
      - name: Build
        run: npm run build
```

Important job properties:

| Property | Purpose |
|---|---|
| `name` | Human-readable job name |
| `runs-on` | Selects the runner |
| `needs` | Defines job dependencies |
| `if` | Controls conditional execution |
| `permissions` | Configures token permissions |
| `env` | Defines environment variables |
| `defaults` | Defines default execution settings |
| `steps` | Defines job operations |
| `timeout-minutes` | Sets the job timeout |
| `continue-on-error` | Allows execution to continue after failure |
| `strategy` | Configures matrix and parallel execution |
| `container` | Runs the job inside a container |
| `services` | Defines service containers |
| `outputs` | Exposes values to dependent jobs |
| `concurrency` | Controls concurrent execution |
| `environment` | Associates a deployment environment |

# 🗁 Job Identifiers and Names

### 🖆 Job Identifier

A job identifier uniquely identifies a job inside a workflow.

```yaml
jobs:
  frontend_build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Building frontend"
```

Here, `frontend_build` is the job identifier.

Identifiers are used by other jobs through properties such as `needs` and `outputs`.

Use descriptive identifiers:

```yaml
jobs:
  install_dependencies:
  run_tests:
  build_application:
  deploy_production:
```

### 🖆 Job Name

The `name` property defines the display name shown in the GitHub Actions interface.

```yaml
jobs:
  build:
    name: Build Node.js Application
    runs-on: ubuntu-latest

    steps:
      - run: npm run build
```

The job identifier and display name serve different purposes:

| Identifier | Display name |
|---|---|
| `build` | Build Node.js Application |
| `test` | Execute Automated Tests |
| `deploy` | Deploy Production |

The identifier is used in workflow expressions, while the display name improves readability.

# 🗁 Runner Configuration

### 🖆 runs-on Property

The `runs-on` property determines where a job executes.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Running on Ubuntu"
```

Common GitHub-hosted runner labels include:

```yaml
runs-on: ubuntu-latest
```

```yaml
runs-on: windows-latest
```

```yaml
runs-on: macos-latest
```

Runner availability and image specifications depend on GitHub's supported runner offerings and the repository's plan.

### 🖆 Specific Runner Versions

You can select a specific supported runner image when reproducibility is important.

```yaml
jobs:
  build:
    runs-on: ubuntu-24.04

    steps:
      - run: uname -a
```

Specific image labels can reduce unexpected changes caused by moving labels such as `ubuntu-latest`.

### 🖆 Self-Hosted Runners

A self-hosted runner is a machine managed by the repository owner or organization.

```yaml
jobs:
  build:
    runs-on: self-hosted

    steps:
      - name: Display Runner
        run: hostname
```

Self-hosted runners can use custom labels.

```yaml
jobs:
  deploy:
    runs-on:
      - self-hosted
      - linux
      - production

    steps:
      - name: Deploy
        run: echo "Running on production runner"
```

The runner must have all specified labels to be eligible.

Self-hosted runners are useful when workflows require:

* Private network access.
* Specialized hardware.
* Custom software.
* Internal infrastructure.
* Persistent machine configuration.

### 🖆 Runner Selection with Expressions

Runner selection can use expressions and supported configuration values.

```yaml
jobs:
  build:
    runs-on: ${{ vars.BUILD_RUNNER }}

    steps:
      - run: echo "Running on configured runner"
```

The repository or organization variable `BUILD_RUNNER` must contain a valid runner label or supported runner selection value.

# 🗁 Job Execution and Dependencies

### 🖆 Default Job Execution

Independent jobs execute in parallel by default.

```yaml
jobs:
  frontend:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Frontend build"

  backend:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Backend build"

  documentation:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Documentation build"
```

Execution structure:

```mermaid
flowchart TD
    A["Workflow Triggered"] --> B["Frontend Job"]
    A --> C["Backend Job"]
    A --> D["Documentation Job"]
```

Parallel jobs can reduce overall workflow duration.

### 🖆 needs Property

The `needs` property establishes dependencies between jobs.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Build completed"

  test:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - run: echo "Tests completed"
```

The `test` job starts only after `build` completes successfully.

### 🖆 Sequential Jobs

A workflow can define a sequence of dependent jobs.

```yaml
jobs:
  install:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Installing dependencies"

  test:
    needs: install
    runs-on: ubuntu-latest

    steps:
      - run: echo "Running tests"

  build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - run: echo "Building application"

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying application"
```

Execution structure:

```mermaid
flowchart TD
    A["Install"] --> B["Test"]
    B --> C["Build"]
    C --> D["Deploy"]
```

### 🖆 Multiple Dependencies

A job can depend on multiple jobs.

```yaml
jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Frontend complete"

  backend:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Backend complete"

  integration:
    needs:
      - frontend
      - backend

    runs-on: ubuntu-latest

    steps:
      - run: echo "Running integration tests"
```

The integration job waits for both dependencies to succeed.

### 🖆 Complex Dependency Graph

A workflow can contain several parallel and sequential execution paths.

```yaml
jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Frontend build"

  backend:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Backend build"

  frontend_test:
    needs: frontend
    runs-on: ubuntu-latest
    steps:
      - run: echo "Frontend tests"

  backend_test:
    needs: backend
    runs-on: ubuntu-latest
    steps:
      - run: echo "Backend tests"

  integration:
    needs:
      - frontend_test
      - backend_test

    runs-on: ubuntu-latest

    steps:
      - run: echo "Integration tests"

  deploy:
    needs: integration
    runs-on: ubuntu-latest

    steps:
      - run: echo "Deployment"
```

Execution structure:

```mermaid
flowchart TD
    A["Workflow Triggered"] --> B["Frontend Build"]
    A --> C["Backend Build"]
    B --> D["Frontend Tests"]
    C --> E["Backend Tests"]
    D --> F["Integration Tests"]
    E --> F
    F --> G["Deploy"]
```

This structure is useful for applications with independent components.

# 🗁 Job Conditions

### 🖆 if Property

The `if` property determines whether a job should execute.

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    steps:
      - name: Deploy
        run: echo "Deploying production"
```

The job executes only when the workflow reference is `main`.

### 🖆 Event-Based Conditions

```yaml
jobs:
  pull_request_tests:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest

    steps:
      - run: npm test

  push_build:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest

    steps:
      - run: npm run build
```

Different jobs can respond to different workflow events.

### 🖆 Combined Conditions

```yaml
jobs:
  deploy:
    if: |
      github.event_name == 'push' &&
      github.ref == 'refs/heads/main'

    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying main branch"
```

Multiple expressions can be combined using logical operators.

### 🖆 Status Check Functions

GitHub Actions provides status-check functions for job conditions.

| Function | Purpose |
|---|---|
| `success()` | Previous required steps or dependencies succeeded |
| `failure()` | A previous step or dependency failed |
| `cancelled()` | Workflow or job was cancelled |
| `always()` | Evaluates to true regardless of previous status |

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: npm run build

  report:
    needs: build
    if: ${{ always() }}

    runs-on: ubuntu-latest

    steps:
      - name: Report Build Status
        run: echo "Build job completed"
```

A condition that does not include a status-check function receives an implicit success check. Use explicit status-check functions when you need to override the normal dependency-failure behavior.

# 🗁 Job Outputs

### 🖆 What Are Job Outputs?

Job outputs allow one job to expose values to dependent jobs.

They are useful for transferring:

* Application versions.
* Build identifiers.
* Deployment URLs.
* Release metadata.
* Environment information.

### 🖆 Defining Job Outputs

A job output is mapped to a step output.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.metadata.outputs.version }}

    steps:
      - name: Generate Version
        id: metadata
        run: echo "version=1.5.0" >> "$GITHUB_OUTPUT"
```

The `metadata` step creates an output called `version`.

The job exposes it through its `outputs` property.

### 🖆 Accessing Job Outputs

Use the `needs` context to access outputs from dependent jobs.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.metadata.outputs.version }}

    steps:
      - name: Generate Version
        id: metadata
        run: echo "version=1.5.0" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Display Version
        run: echo "Deploying ${{ needs.build.outputs.version }}"
```

The `deploy` job receives the version generated by `build`.

### 🖆 Multiple Job Outputs

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.metadata.outputs.version }}
      environment: ${{ steps.metadata.outputs.environment }}

    steps:
      - name: Generate Metadata
        id: metadata
        run: |
          echo "version=2.0.0" >> "$GITHUB_OUTPUT"
          echo "environment=staging" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Display Metadata
        run: |
          echo "Version: ${{ needs.build.outputs.version }}"
          echo "Environment: ${{ needs.build.outputs.environment }}"
```

Job outputs are intended for non-sensitive data. Do not use them to transport secrets.

# 🗁 Job Environment Variables

### 🖆 Job-Level Environment

The `env` property defines variables available to the job's steps.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: production
      APP_NAME: my-application

    steps:
      - name: Display Configuration
        run: |
          echo "$NODE_ENV"
          echo "$APP_NAME"
```

### 🖆 Job Environment Overrides

Job-level variables can override workflow-level variables.

```yaml
env:
  NODE_ENV: development

jobs:
  production:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: production

    steps:
      - run: echo "$NODE_ENV"
```

The job uses the value `production`.

### 🖆 Dynamic Environment Variables

Variables can be written to `$GITHUB_ENV` during a job.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Set Configuration
        run: |
          echo "APP_VERSION=3.0.0" >> "$GITHUB_ENV"

      - name: Use Configuration
        run: echo "$APP_VERSION"
```

The new variable is available to subsequent steps in the same job.

# 🗁 Job Permissions

### 🖆 Configuring Job Permissions

Jobs can define their own `GITHUB_TOKEN` permissions.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - uses: actions/checkout@v4
```

### 🖆 Different Permissions for Different Jobs

```yaml
permissions: {}

jobs:
  test:
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - run: echo "Testing application"

  release:
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - run: echo "Creating release"
```

Each job receives only the explicitly configured permissions it requires.

### 🖆 Permission Inheritance

When job-level permissions are specified, they determine the effective token permissions for that job.

Permissions omitted from a job-level permission map are set to `none`.

Always review the permissions required by each action and job.

# 🗁 Job Timeouts and Failure Handling

### 🖆 timeout-minutes

The `timeout-minutes` property limits how long a job can execute.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Run Tests
        run: npm test
```

The job is cancelled if it exceeds its configured timeout.

### 🖆 continue-on-error

The `continue-on-error` property allows a job to fail without causing the workflow to be considered unsuccessful solely because of that job.

```yaml
jobs:
  experimental:
    runs-on: ubuntu-latest
    continue-on-error: true

    steps:
      - name: Experimental Tests
        run: npm run test:experimental
```

This is useful for non-critical or experimental jobs.

Use it carefully because it can conceal important failures.

### 🖆 Job-Level Failure Reporting

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build
        run: npm run build

  report:
    needs: build
    if: ${{ failure() }}

    runs-on: ubuntu-latest

    steps:
      - name: Failure Notification
        run: echo "The build failed"
```

The reporting job runs when the dependency fails.

### 🖆 Cleanup After Job Failure

A job can use `always()` for cleanup or reporting.

```yaml
jobs:
  cleanup:
    needs: build
    if: ${{ always() }}

    runs-on: ubuntu-latest

    steps:
      - name: Cleanup
        run: echo "Cleaning temporary resources"
```

Keep cleanup operations safe when earlier jobs have failed or been cancelled.

# 🗁 Job Containers

### 🖆 What Is a Job Container?

A job container allows the job's steps to execute inside a Docker container.

This provides a consistent runtime environment.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    container:
      image: node:22

    steps:
      - name: Display Node Version
        run: node --version

      - name: Display NPM Version
        run: npm --version
```

The job executes inside the specified Node.js container.

### 🖆 Container Configuration

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    container:
      image: node:22
      options: --cpus 2

    steps:
      - name: Build Application
        run: npm run build
```

Container configuration can include:

* `image`
* `credentials`
* `env`
* `ports`
* `volumes`
* `options`

Some configuration capabilities depend on the runner type and container runtime.

### 🖆 Container Credentials

Private container registries can require authentication.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    container:
      image: ghcr.io/example/private-build-image:1.0
      credentials:
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    steps:
      - run: echo "Running inside private container"
```

The token must have the required package access.

# 🗁 Job Services

### 🖆 What Are Service Containers?

Service containers provide additional services required by a job.

Common examples include:

* PostgreSQL.
* MySQL.
* Redis.
* MongoDB.
* RabbitMQ.

Example:

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: test
          POSTGRES_DB: app_test

        ports:
          - 5432:5432

    steps:
      - name: Install PostgreSQL Client
        run: |
          sudo apt-get update
          sudo apt-get install -y postgresql-client

      - name: Check PostgreSQL
        env:
          PGPASSWORD: test
        run: |
          pg_isready -h localhost -p 5432 -U app
```

The PostgreSQL service starts before the job's steps execute.

### 🖆 Service Port Mapping

For jobs running directly on a GitHub-hosted runner, service ports are normally accessed through `localhost`.

```yaml
services:
  redis:
    image: redis:7
    ports:
      - 6379:6379
```

For jobs running inside a container, services can communicate using their service identifiers as hostnames.

### 🖆 Multiple Services

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432

      redis:
        image: redis:7
        ports:
          - 6379:6379

    steps:
      - name: Integration Tests
        run: echo "Testing with PostgreSQL and Redis"
```

This is useful for applications that depend on multiple infrastructure services.

# 🗁 Job Environments and Deployment Protection

### 🖆 Environment Property

A job can reference a GitHub repository environment.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy
        run: echo "Deploying production"
```

An environment can provide:

* Environment-specific secrets.
* Environment-specific variables.
* Required reviewers.
* Deployment branch restrictions.
* Deployment protection rules.

### 🖆 Dynamic Environment Selection

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment:
      name: ${{ inputs.environment }}

    steps:
      - name: Deploy
        run: echo "Deploying to ${{ inputs.environment }}"
```

The environment value can be selected through workflow inputs or another trusted configuration source.

Validate environment selection before executing sensitive deployment operations.

### 🖆 Environment URLs

An environment can include a deployment URL.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment:
      name: production
      url: https://example.com

    steps:
      - name: Deployment
        run: echo "Production deployed"
```

The URL appears in the deployment information associated with the environment.

# 🗁 Job Strategies

### 🖆 What Is a Job Strategy?

A job strategy controls how jobs are generated and executed.

The `strategy` property supports:

* Matrix builds.
* Parallel execution.
* Fail-fast behavior.
* Maximum parallel job limits.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version:
          - 20
          - 22

    steps:
      - run: echo "Testing Node.js ${{ matrix.node-version }}"
```

This creates separate job executions for each Node.js version.

Detailed matrix configuration is covered in the dedicated matrix topic.

# 🗁 Job Outputs and Artifact Sharing

### 🖆 Job Isolation

Each job normally executes in a separate runner environment.

Files created by one job are not automatically available to another job.

For example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Build output" > build.txt

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - run: cat build.txt
```

The `deploy` job cannot automatically access `build.txt` from the previous job.

### 🖆 Sharing Files with Artifacts

Use artifact actions to transfer files between jobs.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Create Build Output
        run: |
          mkdir -p dist
          echo "Application build" > dist/index.txt

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download Artifact
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Display Build Output
        run: cat dist/index.txt
```

Artifacts are useful for passing build files, test reports, and generated packages between jobs.

# 🗁 Complete Multi-Job CI/CD Pipeline

### 🖆 Node.js Application Pipeline

Create:

```text
.github/workflows/node-pipeline.yml
```

```yaml
name: Node.js Application Pipeline

on:
  push:
    branches:
      - main
      - development

  pull_request:
    branches:
      - main

permissions:
  contents: read

concurrency:
  group: node-pipeline-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    name: Code Quality
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Linter
        run: npm run lint

  test:
    name: Automated Tests
    runs-on: ubuntu-latest
    timeout-minutes: 15

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: test
          POSTGRES_DB: app_test
        ports:
          - 5432:5432

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        env:
          DATABASE_URL: postgres://app:test@localhost:5432/app_test
        run: npm test

  build:
    name: Build Application
    needs:
      - lint
      - test

    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Build Application
        run: npm run build

      - name: Upload Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/

  deploy:
    name: Production Deployment
    needs: build

    if: github.ref == 'refs/heads/main' && github.event_name == 'push'

    runs-on: ubuntu-latest

    environment: production

    permissions:
      contents: read

    steps:
      - name: Download Build Artifact
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Deploy Application
        run: echo "Deploying production build"
```

Execution structure:

```mermaid
flowchart TD
    A["Push or Pull Request"] --> B["Lint"]
    A --> C["Test with PostgreSQL"]
    B --> D["Build"]
    C --> D
    D --> E["Upload Artifact"]
    E --> F{"Push to Main?"}
    F -->|Yes| G["Production Deployment"]
    F -->|No| H["Pipeline Complete"]
```

This pipeline demonstrates:

1. Independent linting and testing jobs.
2. PostgreSQL service integration.
3. Job dependencies.
4. Build artifact creation.
5. Artifact transfer.
6. Conditional deployment.
7. Environment-based deployment protection.
8. Job-level timeout configuration.

The application must define the `lint`, `test`, and `build` scripts and produce its build output in `dist/`.

# 🗁 Troubleshooting Jobs

### 🖆 Job Remains Queued

Possible causes:

* No available hosted runner capacity.
* No matching self-hosted runner.
* Runner labels do not match.
* Organization concurrency limits have been reached.
* Repository or organization policies restrict execution.

Check the runner selection and the job's queue status.

### 🖆 Job Is Skipped

Possible causes:

* An `if` condition evaluated to false.
* A required dependency failed.
* A dependency was skipped.
* Event or branch conditions did not match.

Inspect the job's conditions and dependency results.

### 🖆 Job Fails After Dependency Failure

By default, a job using `needs` is skipped when a required dependency fails.

Use an appropriate status-check function when reporting or cleanup must still execute.

### 🖆 Job Timeout

Possible causes:

* Long-running commands.
* Network delays.
* Hanging test processes.
* Unresponsive external services.
* Incorrect service configuration.

Review logs and adjust `timeout-minutes` only when the workload legitimately requires more execution time.

### 🖆 Container Job Failure

Check:

* Whether the container image exists.
* Whether registry authentication is valid.
* Whether the container supports the required architecture.
* Whether required commands are installed.
* Whether the container options are valid.

### 🖆 Service Container Connection Failure

Check:

* Service startup status.
* Port mappings.
* Database credentials.
* Connection hostnames.
* Database initialization.
* Application connection settings.

Use health checks or readiness polling when services need additional initialization time.

### 🖆 Job Output Is Empty

Check:

* Whether the producing step has an `id`.
* Whether the value was written to `$GITHUB_OUTPUT`.
* Whether the job output references the correct step.
* Whether the consuming job declares the correct `needs` dependency.
* Whether the output is being referenced through the correct job identifier.

# 🗁 Practical Exercises

### 🖆 Exercise: Create Multiple Jobs

1. Create a workflow with frontend and backend jobs.
2. Configure both jobs to use Ubuntu.
3. Add separate build commands.
4. Trigger the workflow.
5. Observe parallel execution.

### 🖆 Exercise: Configure Dependencies

1. Create build, test, and deploy jobs.
2. Use `needs` to establish execution order.
3. Introduce a test failure.
4. Observe the deployment job.
5. Restore successful execution.

### 🖆 Exercise: Job Outputs

1. Generate an application version.
2. Expose it as a job output.
3. Create a dependent deployment job.
4. Read the version using `needs`.
5. Display the result.

### 🖆 Exercise: Containerized Jobs

1. Create a job using `node:22`.
2. Display the Node.js version.
3. Install project dependencies.
4. Run a test command.
5. Compare it with a standard Ubuntu job.

### 🖆 Exercise: Database Service

1. Create a PostgreSQL service.
2. Configure database credentials.
3. Map the database port.
4. Wait for the database to become ready.
5. Execute database integration tests.

### 🖆 Exercise: Artifact Transfer

1. Build a Node.js application.
2. Upload the `dist/` directory.
3. Create a separate deployment job.
4. Download the artifact.
5. Verify the generated files.

### 🖆 Exercise: Production Deployment

1. Create a production environment.
2. Configure deployment protection rules.
3. Create a deployment job.
4. Restrict deployment to `main`.
5. Test the deployment workflow.

# 🗁 Key Takeaways

* Jobs are independent execution units inside workflows.
* Every job executes on a selected runner.
* Independent jobs can run in parallel.
* The `needs` property establishes dependencies.
* The `if` property controls conditional execution.
* Job outputs transfer non-sensitive values between jobs.
* Each job normally has an isolated execution environment.
* Artifacts transfer files between jobs.
* Containers provide consistent runtime environments.
* Service containers provide databases and other dependencies.
* Job-level permissions implement least-privilege access.
* Timeouts and failure-handling properties improve pipeline reliability.
* GitHub environments support deployment protection and environment-specific configuration.
