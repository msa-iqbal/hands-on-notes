# GitHub Actions Workflows

GitHub Actions workflows are automated processes defined using YAML files. They coordinate jobs, steps, dependencies, conditions, permissions, and execution environments to automate software development and deployment activities.

A well-designed workflow should be understandable, maintainable, secure, and predictable.

# 🗁 Workflow Structure

### 🖆 Basic Workflow Syntax

A workflow consists of several top-level configuration properties.

```yaml
name: Application CI

on:
  push:
    branches:
      - main

permissions:
  contents: read

env:
  NODE_ENV: production

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Build Application
        run: npm run build
```

Main workflow properties:

| Property | Description |
|---|---|
| `name` | Workflow display name |
| `run-name` | Name of an individual workflow run |
| `on` | Events that trigger execution |
| `permissions` | Access permissions for `GITHUB_TOKEN` |
| `env` | Environment variables |
| `defaults` | Default settings for jobs and steps |
| `concurrency` | Controls concurrent workflow runs |
| `jobs` | Defines workflow jobs |

### 🖆 Workflow File Organization

GitHub Actions supports multiple workflow files in the same repository.

```text
my-project/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── cd.yml
│       ├── security.yml
│       ├── release.yml
│       └── scheduled-tasks.yml
├── src/
├── tests/
├── package.json
└── README.md
```

Each workflow can have independent triggers, jobs, permissions, and execution conditions.

A common organizational strategy is:

* `ci.yml`: linting, testing, and building.
* `cd.yml`: deployment automation.
* `security.yml`: dependency and security checks.
* `release.yml`: release creation and publishing.
* `scheduled-tasks.yml`: periodic maintenance.

# 🗁 Workflow Names

### 🖆 Name Property

The `name` property identifies the workflow in the GitHub Actions interface.

```yaml
name: Backend Continuous Integration
```

Use descriptive names that communicate the workflow's responsibility.

### 🖆 Run Name

The `run-name` property defines the display name for an individual workflow run.

It supports expressions.

```yaml
name: Application CI

run-name: Build triggered by ${{ github.actor }}

on:
  push:
```

You can include event information:

```yaml
run-name: ${{ github.event_name }} - ${{ github.ref_name }}
```

This makes individual workflow executions easier to identify.

# 🗁 Workflow Triggers and Configuration

### 🖆 Multiple Trigger Events

A workflow can listen for multiple event types.

```yaml
name: Application CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

This workflow can run when:

* Changes are pushed to `main`.
* A pull request targets `main`.
* An authorized user manually starts the workflow.

### 🖆 Branch Filters

Branch filters restrict workflow execution to selected branches.

```yaml
on:
  push:
    branches:
      - main
      - development
      - staging
```

Exclude specific branches using `branches-ignore`:

```yaml
on:
  push:
    branches-ignore:
      - experimental
      - legacy
```

Do not define `branches` and `branches-ignore` together for the same event.

### 🖆 Tag Filters

Tag filters control execution based on Git tags.

```yaml
on:
  push:
    tags:
      - 'v*'
```

This can trigger workflows for version tags such as:

```text
v1.0.0
v2.1.0
v3.0.0
```

Exclude tags using `tags-ignore`.

### 🖆 Path Filters

Path filters restrict workflow execution based on changed files.

```yaml
on:
  push:
    paths:
      - 'src/**'
      - 'package.json'
      - 'package-lock.json'
```

Exclude paths:

```yaml
on:
  push:
    paths-ignore:
      - 'docs/**'
      - '*.md'
```

This is useful for monorepositories where different parts of the repository have independent build processes.

### 🖆 Branch and Path Filters Together

```yaml
on:
  push:
    branches:
      - main
    paths:
      - 'backend/**'
      - 'shared/**'
```

Both the branch and path conditions must match for the event to trigger the workflow.

### 🖆 Pull Request Activity Types

A pull request event can have multiple activity types.

```yaml
on:
  pull_request:
    types:
      - opened
      - synchronize
      - reopened
      - ready_for_review
```

Common pull request activity types:

| Activity | Description |
|---|---|
| `opened` | Pull request created |
| `synchronize` | New commits pushed |
| `reopened` | Closed pull request reopened |
| `edited` | Pull request metadata changed |
| `closed` | Pull request closed |
| `ready_for_review` | Draft marked ready for review |

### 🖆 Workflow Dispatch Inputs

Manual workflows can accept user-provided inputs.

```yaml
name: Manual Deployment

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Deployment environment
        required: true
        type: choice
        options:
          - staging
          - production

      version:
        description: Application version
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Display Deployment Details
        run: |
          echo "Environment: ${{ inputs.environment }}"
          echo "Version: ${{ inputs.version }}"
```

Supported input types include:

* `string`
* `choice`
* `boolean`
* `number`
* `environment`

Manual input values should be validated before being used in shell commands or deployment operations.

# 🗁 Jobs and Dependencies

### 🖆 Multiple Jobs

A workflow can contain multiple jobs.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Building application"

  test:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Testing application"

  deploy:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying application"
```

By default, independent jobs execute in parallel.

### 🖆 Job Dependencies

Use `needs` to define dependencies between jobs.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Building application"

  test:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - run: echo "Testing application"

  deploy:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying application"
```

Execution order:

```mermaid
flowchart TD
    A["Build"] --> B["Test"]
    B --> C["Deploy"]
```

A dependent job normally runs only when its required jobs succeed.

### 🖆 Parallel Jobs

Jobs without dependencies can execute concurrently.

```yaml
jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building frontend"

  backend:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building backend"

  documentation:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building documentation"
```

Execution structure:

```mermaid
flowchart TD
    A["Workflow Triggered"] --> B["Frontend"]
    A --> C["Backend"]
    A --> D["Documentation"]
```

Parallel execution can reduce total workflow duration.

### 🖆 Multiple Job Dependencies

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
      - run: echo "Integration tests"
```

The `integration` job waits for both dependencies to complete successfully.

### 🖆 Continue After Dependency Failure

A job can use status-check functions to execute despite failed dependencies.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: exit 1

  report:
    needs: build
    if: ${{ always() }}
    runs-on: ubuntu-latest

    steps:
      - run: echo "Collecting workflow results"
```

Use this approach for reporting, diagnostics, or cleanup rather than normal deployment operations.

# 🗁 Workflow Defaults

### 🖆 Defaults Property

The `defaults` property defines default behavior for jobs and steps.

A common use is configuring the shell and working directory.

```yaml
defaults:
  run:
    shell: bash
    working-directory: ./backend

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run Tests
        run: npm test
```

The command runs from the `backend` directory.

### 🖆 Job-Level Defaults

Defaults can also be configured for an individual job.

```yaml
jobs:
  backend:
    runs-on: ubuntu-latest

    defaults:
      run:
        shell: bash
        working-directory: ./backend

    steps:
      - name: Test Backend
        run: npm test
```

Job-level defaults take precedence over workflow-level defaults.

### 🖆 Shell Configuration

GitHub Actions supports different shells depending on the runner operating system.

Examples:

```yaml
steps:
  - name: Bash
    shell: bash
    run: echo "Running Bash"

  - name: Python
    shell: python
    run: print("Running Python")
```

For predictable shell behavior, explicitly configure the shell when it matters.

# 🗁 Workflow Environment Variables

### 🖆 Global Environment Variables

Workflow-level environment variables are accessible to all jobs and steps unless overridden.

```yaml
env:
  APP_NAME: my-application
  NODE_ENV: production

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "$APP_NAME"
```

### 🖆 Job Environment Variables

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    env:
      BUILD_ENV: production

    steps:
      - run: echo "$BUILD_ENV"
```

### 🖆 Step Environment Variables

```yaml
steps:
  - name: Build
    env:
      BUILD_MODE: optimized
    run: echo "$BUILD_MODE"
```

### 🖆 Environment Variable Precedence

When variables with the same name exist at multiple levels, the most specific scope takes precedence.

```yaml
env:
  APP_ENV: global

jobs:
  build:
    runs-on: ubuntu-latest

    env:
      APP_ENV: job

    steps:
      - name: Display Global Override
        env:
          APP_ENV: step
        run: echo "$APP_ENV"
```

The output is:

```text
step
```

### 🖆 Writing Environment Variables Dynamically

Use `$GITHUB_ENV` to make an environment variable available to subsequent steps in the same job.

```yaml
steps:
  - name: Set Environment Variable
    run: echo "APP_VERSION=2.0.0" >> "$GITHUB_ENV"

  - name: Read Environment Variable
    run: echo "$APP_VERSION"
```

The step that writes the variable does not receive the newly defined value automatically. Subsequent steps can access it.

# 🗁 Workflow Permissions

### 🖆 GITHUB_TOKEN

GitHub automatically creates a `GITHUB_TOKEN` for each workflow job.

It allows workflow operations to interact with the repository and supported GitHub APIs.

Examples include:

* Reading repository contents.
* Creating issues.
* Publishing packages.
* Creating releases.
* Updating pull requests.

The token's permissions should be restricted to the minimum required.

### 🖆 Permissions Property

Use `permissions` to configure the access granted to `GITHUB_TOKEN`.

```yaml
permissions:
  contents: read
```

Common permission scopes:

| Permission | Purpose |
|---|---|
| `actions` | Manage GitHub Actions resources |
| `checks` | Manage check runs |
| `contents` | Access repository contents |
| `deployments` | Manage deployments |
| `issues` | Manage issues |
| `packages` | Access packages |
| `pull-requests` | Manage pull requests |
| `security-events` | Manage security events |
| `statuses` | Manage commit statuses |

### 🖆 Job-Level Permissions

Different jobs can require different permissions.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    permissions:
      contents: read

    steps:
      - uses: actions/checkout@v4

  release:
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - run: echo "Preparing release"
```

Job-level permissions override workflow-level permissions for that job.

### 🖆 Least Privilege

A secure workflow should grant only the permissions it needs.

Prefer:

```yaml
permissions:
  contents: read
```

Instead of granting unnecessary write permissions across the repository.

For workflows that do not need repository access, use:

```yaml
permissions: {}
```

# 🗁 Workflow Concurrency

### 🖆 What Is Concurrency?

Concurrency controls how workflow runs or jobs overlap.

It is useful when:

* Multiple commits are pushed rapidly.
* Only the latest deployment should proceed.
* Multiple deployments could conflict.
* Expensive workflows should not run simultaneously.

### 🖆 Concurrency Groups

```yaml
concurrency:
  group: application-ci-${{ github.ref }}
  cancel-in-progress: true
```

The group identifies related workflow runs.

When a newer run enters the same group, an existing in-progress run can be cancelled.

### 🖆 Workflow-Level Concurrency

```yaml
name: Application CI

on:
  push:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: npm run build
```

This prevents unnecessary concurrent runs for the same Git reference.

### 🖆 Job-Level Concurrency

Concurrency can also be configured for a specific job.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    concurrency:
      group: production-deployment
      cancel-in-progress: false

    steps:
      - run: echo "Deploying production"
```

This is useful when deployments must not interrupt one another.

Concurrency groups limit simultaneous execution, but they are not a durable deployment queue. Design deployment processes to handle ordering and cancellation explicitly.

# 🗁 Workflow Reuse and Composition

### 🖆 Reusable Workflow Concept

Reusable workflows allow a workflow to call another workflow.

They help eliminate duplicated CI/CD configuration across repositories or within a repository.

A reusable workflow defines:

```yaml
name: Reusable Build

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build
        run: echo "Reusable build workflow"
```

Another workflow can call it:

```yaml
name: Application CI

on:
  push:

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
```

Reusable workflows are called at the job level, not as ordinary steps.

### 🖆 Workflow Composition

A workflow can combine local jobs and reusable workflows.

```yaml
name: Main Pipeline

on:
  push:

jobs:
  build:
    uses: ./.github/workflows/build.yml

  security:
    uses: ./.github/workflows/security.yml
```

This makes larger automation systems easier to maintain.

# 🗁 Complete Multi-Job Workflow

### 🖆 Application CI Pipeline

Create:

```text
.github/workflows/application-ci.yml
```

```yaml
name: Application CI

run-name: CI - ${{ github.ref_name }}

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
  group: application-ci-${{ github.ref }}
  cancel-in-progress: true

env:
  NODE_ENV: test

jobs:
  lint:
    name: Code Quality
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

      - name: Run Linter
        run: npm run lint

  test:
    name: Automated Tests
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

      - name: Run Tests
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

      - name: Build
        run: npm run build
```

Execution structure:

```mermaid
flowchart TD
    A["Push or Pull Request"] --> B["Lint"]
    A --> C["Test"]
    B --> D["Build"]
    C --> D
    D --> E["Pipeline Complete"]
```

The linting and testing jobs run independently. The build job starts only after both succeed.

# 🗁 Workflow Design Best Practices

### 🖆 Keep Workflows Focused

Create separate workflows for responsibilities that have different triggers, permissions, or execution requirements.

For example:

* CI workflow for validation.
* CD workflow for deployment.
* Security workflow for scanning.
* Release workflow for publishing.

### 🖆 Use Least-Privilege Permissions

Start with minimal permissions and add only what each job needs.

### 🖆 Avoid Unnecessary Execution

Use branch filters, path filters, and concurrency controls to avoid redundant runs.

### 🖆 Pin Third-Party Actions

Use verified full commit SHAs for third-party actions when reproducibility and supply-chain security are important.

### 🖆 Separate Build and Deployment

Keep validation and deployment responsibilities separate where practical.

A successful build should not automatically imply that production deployment is authorized.

### 🖆 Reuse Common Configuration

Use reusable workflows and composite actions to avoid repeated configuration.

### 🖆 Keep Secrets Out of Source Code

Store sensitive values in GitHub Secrets or an appropriate external secret manager.

### 🖆 Make Failures Observable

Use meaningful step names, clear logs, test reports, and failure notifications.

# 🗁 Practical Exercises

### 🖆 Exercise: Multiple Workflow Triggers

1. Create a workflow triggered by `push`.
2. Add a `pull_request` trigger.
3. Restrict execution to `main`.
4. Add a manual trigger.
5. Verify each event.

### 🖆 Exercise: Branch and Path Filters

1. Create a workflow that runs on `main`.
2. Restrict it to changes under `backend/`.
3. Add a second workflow for `frontend/`.
4. Push changes to each directory.
5. Compare the results.

### 🖆 Exercise: Job Dependencies

1. Create separate lint and test jobs.
2. Add a build job.
3. Configure the build job to depend on both.
4. Observe parallel execution.
5. Introduce a test failure.
6. Observe how the dependent job behaves.

### 🖆 Exercise: Workflow Permissions

1. Configure workflow-level read permissions.
2. Create a job that requires write access.
3. Configure the necessary job-level permission.
4. Inspect the effective permissions.
5. Remove unnecessary access.

### 🖆 Exercise: Concurrency

1. Configure a concurrency group.
2. Enable `cancel-in-progress`.
3. Trigger several runs quickly.
4. Observe which runs are cancelled.
5. Test a deployment job with cancellation disabled.

### 🖆 Exercise: Reusable Workflows

1. Create a reusable build workflow.
2. Add the `workflow_call` trigger.
3. Create a separate caller workflow.
4. Invoke the reusable workflow.
5. Test the result.

# 🗁 Key Takeaways

* Workflow files define automated repository processes.
* Workflow triggers determine when execution begins.
* Branch, tag, and path filters control event matching.
* Jobs can execute in parallel or depend on other jobs.
* Workflow defaults establish reusable execution settings.
* Environment variables provide scoped configuration.
* `GITHUB_TOKEN` permissions should follow least-privilege principles.
* Concurrency controls overlapping workflow executions.
* Reusable workflows reduce duplicated configuration.
* Focused, secure, and observable workflows are easier to maintain.
