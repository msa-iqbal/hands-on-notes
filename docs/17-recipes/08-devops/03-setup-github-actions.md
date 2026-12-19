# Set Up GitHub Actions

GitHub Actions is an automation platform integrated into GitHub. It allows developers to automate software development workflows directly within a repository.

It is commonly used for:

* Continuous Integration (CI).
* Continuous Delivery and Continuous Deployment (CD).
* Automated testing.
* Application builds.
* Code quality checks.
* Security scanning.
* Release management.
* Infrastructure automation.
* Scheduled maintenance tasks.

GitHub Actions workflows are defined using YAML files and stored inside the repository's `.github/workflows/` directory.

A workflow consists of one or more jobs. Each job contains steps that execute commands or reusable actions.

This recipe explains how to configure GitHub Actions, create workflows, automate a Node.js project, manage secrets, implement CI/CD, and apply security best practices.

# 🗁 Learning Objectives

After completing this recipe, you should be able to:

* Understand GitHub Actions architecture.
* Create and configure workflow files.
* Understand events, jobs, steps, and runners.
* Use GitHub-hosted runners.
* Execute shell commands inside workflows.
* Configure workflow triggers.
* Use environment variables and secrets.
* Configure job dependencies and conditions.
* Cache dependencies.
* Upload and download build artifacts.
* Create CI pipelines for Node.js projects.
* Automate deployments.
* Secure GitHub Actions workflows.

# 🗁 Prerequisites

* A GitHub account.
* A GitHub repository.
* Basic Git and GitHub knowledge.
* Basic YAML knowledge.
* Familiarity with command-line tools.
* A project that can be built and tested automatically.

The examples use Node.js and npm. The same workflow concepts apply to Python, PHP, Java, Go, .NET, and other technologies.

# 🗁 Understand GitHub Actions

GitHub Actions executes automated workflows in response to repository events or scheduled triggers.

For example, a developer pushes code to GitHub. GitHub Actions detects the push event, starts a workflow, installs dependencies, executes tests, and reports the result.

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["GitHub Repository"]
    B --> C["Workflow Trigger"]
    C --> D["GitHub Actions"]
    D --> E["Runner"]
    E --> F["Execute Workflow Jobs"]
    F --> G["Run Build and Tests"]
    G --> H["Report Results"]
```

A workflow can also be started manually, scheduled, or triggered by events from other GitHub repositories and services.

# 🗁 Understand GitHub Actions Architecture

GitHub Actions has several important components.

**Workflow**

A workflow is an automated process defined in a YAML file.

Example:

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display message
        run: echo "GitHub Actions is running"
```

**Event**

An event is an activity that triggers a workflow.

Common events include:

| Event | Purpose |
|---|---|
| `push` | Runs when commits are pushed |
| `pull_request` | Runs when pull requests are opened or updated |
| `workflow_dispatch` | Allows manual workflow execution |
| `schedule` | Runs workflows on a schedule |
| `release` | Runs when release events occur |
| `issues` | Runs when issue events occur |
| `workflow_call` | Allows another workflow to call a reusable workflow |
| `repository_dispatch` | Receives an external repository dispatch event |

**Job**

A job is a group of steps executed on a runner.

Jobs run in parallel by default unless dependencies are configured using `needs`.

**Step**

A step is an individual task inside a job.

A step can execute shell commands or use a reusable GitHub Action.

**Action**

An action is a reusable unit of automation.

Examples include:

* Checking out repository code.
* Setting up Node.js.
* Installing dependencies.
* Uploading artifacts.
* Deploying applications.

**Runner**

A runner is the machine that executes workflow jobs.

GitHub provides hosted runners, and developers can also configure self-hosted runners.

# 🗁 Understand Workflow Execution

The following diagram illustrates the relationship between a workflow, jobs, and steps.

```mermaid
flowchart TD
    A["Workflow"] --> B["Build Job"]
    A --> C["Test Job"]
    A --> D["Deploy Job"]

    B --> B1["Checkout"]
    B1 --> B2["Install Dependencies"]
    B2 --> B3["Build Application"]

    C --> C1["Checkout"]
    C1 --> C2["Install Dependencies"]
    C2 --> C3["Run Tests"]

    B --> D
    C --> D

    D --> D1["Deploy Application"]
    D1 --> D2["Verify Deployment"]
```

The build and test jobs can execute simultaneously. The deployment job waits until both complete successfully.

# 🗁 Create a GitHub Actions Workflow

Inside the repository, create the workflow directory:

```bash
mkdir -p .github/workflows
```

Create a workflow file:

```bash
touch .github/workflows/hello.yml
```

The directory structure should look like this:

```text
my-project/
├── .github/
│   └── workflows/
│       └── hello.yml
├── src/
├── tests/
├── package.json
└── README.md
```

Add the following configuration to `hello.yml`:

```yaml
name: Hello GitHub Actions

on:
  push:
    branches:
      - main

jobs:
  hello:
    name: Display Greeting
    runs-on: ubuntu-latest

    steps:
      - name: Display message
        run: echo "Hello from GitHub Actions!"
```

Push the workflow to GitHub:

```bash
git add .github/workflows/hello.yml
git commit -m "Add GitHub Actions workflow"
git push origin main
```

Open the repository on GitHub and navigate to the Actions tab.

The workflow should appear and execute automatically after the push event.

# 🗁 Understand Workflow YAML Structure

A workflow generally contains the following properties:

| Property | Description |
|---|---|
| `name` | Workflow display name |
| `on` | Events that trigger the workflow |
| `permissions` | Workflow token permissions |
| `env` | Environment variables |
| `defaults` | Default shell and working directory settings |
| `concurrency` | Controls concurrent workflow execution |
| `jobs` | Defines workflow jobs |

A job commonly contains:

| Property | Description |
|---|---|
| `name` | Job display name |
| `runs-on` | Runner environment |
| `needs` | Job dependencies |
| `if` | Conditional execution |
| `steps` | Tasks executed by the job |
| `env` | Job-specific environment variables |
| `timeout-minutes` | Maximum job execution time |
| `strategy` | Job execution strategy |
| `environment` | Deployment environment configuration |

A step commonly contains:

| Property | Description |
|---|---|
| `name` | Step display name |
| `uses` | GitHub Action to execute |
| `run` | Shell commands to execute |
| `with` | Input parameters for an action |
| `env` | Step-specific environment variables |
| `if` | Conditional execution |
| `working-directory` | Directory for command execution |
| `continue-on-error` | Allows execution to continue after a failure |

# 🗁 Configure Workflow Triggers

Workflow triggers determine when a workflow executes.

**Push trigger**

Run a workflow whenever code is pushed to a specified branch.

```yaml
on:
  push:
    branches:
      - main
      - develop
```

To trigger on all branches:

```yaml
on:
  push:
```

To trigger only when specific paths change:

```yaml
on:
  push:
    paths:
      - "src/**"
      - "package.json"
      - "package-lock.json"
```

**Pull request trigger**

Run checks when a pull request is opened or updated.

```yaml
on:
  pull_request:
    branches:
      - main
```

Specify particular pull request activities:

```yaml
on:
  pull_request:
    types:
      - opened
      - synchronize
      - reopened
```

**Manual trigger**

Allow users to execute a workflow manually.

```yaml
on:
  workflow_dispatch:
```

Manual workflows can accept inputs:

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Deployment environment"
        required: true
        type: choice
        options:
          - staging
          - production
```

The selected input can be accessed through:

```yaml
${{ inputs.environment }}
```

**Scheduled trigger**

Execute a workflow using a cron expression.

```yaml
on:
  schedule:
    - cron: "0 2 * * *"
```

The example runs daily at 02:00 UTC.

GitHub Actions scheduled workflows use UTC and can be delayed during periods of high load. Scheduled workflows should normally be configured on the default branch.

**Release trigger**

Run a workflow when a release is published.

```yaml
on:
  release:
    types:
      - published
```

**Multiple triggers**

A workflow can respond to multiple events.

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

# 🗁 Understand YAML Expressions

GitHub Actions supports expressions for dynamic workflow configuration.

Expressions use the following syntax:

```yaml
${{ expression }}
```

Common contexts include:

| Context | Purpose |
|---|---|
| `github` | Repository and event information |
| `env` | Workflow environment variables |
| `vars` | Repository and environment variables |
| `secrets` | Stored secrets |
| `inputs` | Workflow input values |
| `needs` | Results and outputs from dependent jobs |
| `steps` | Step outputs and execution information |
| `runner` | Runner information |
| `matrix` | Matrix configuration |
| `strategy` | Job strategy information |

Example:

```yaml
name: Repository Information

on:
  push:
    branches:
      - main

jobs:
  information:
    runs-on: ubuntu-latest

    steps:
      - name: Display repository
        run: echo "Repository: ${{ github.repository }}"

      - name: Display branch
        run: echo "Branch: ${{ github.ref_name }}"

      - name: Display commit
        run: echo "Commit: ${{ github.sha }}"
```

Avoid inserting untrusted event data directly into shell commands. Use environment variables and quote values appropriately to reduce command injection risks.

# 🗁 Execute Shell Commands

Use `run` to execute shell commands.

Example:

```yaml
jobs:
  commands:
    runs-on: ubuntu-latest

    steps:
      - name: Display current directory
        run: pwd

      - name: Display files
        run: ls -la

      - name: Display system information
        run: uname -a
```

Multiple commands can be executed in one step:

```yaml
- name: Run multiple commands
  run: |
    echo "Starting workflow"
    pwd
    ls -la
    echo "Workflow completed"
```

Specify the shell explicitly when needed:

```yaml
- name: Execute Bash script
  shell: bash
  run: |
    set -euo pipefail
    echo "Executing Bash commands"
```

The `set -euo pipefail` options improve shell script failure handling.

# 🗁 Use GitHub Actions

Actions provide reusable automation components.

A common example is checking out repository source code.

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v4
```

Another example is configuring Node.js:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
```

The `uses` property references an action, while `with` provides its input parameters.

Common official actions include:

| Action | Purpose |
|---|---|
| `actions/checkout` | Checks out repository code |
| `actions/setup-node` | Configures Node.js |
| `actions/setup-python` | Configures Python |
| `actions/setup-java` | Configures Java |
| `actions/cache` | Caches dependencies and files |
| `actions/upload-artifact` | Uploads workflow artifacts |
| `actions/download-artifact` | Downloads workflow artifacts |

Use supported action versions and review their release notes before upgrading.

# 🗁 Configure Runner Environments

A runner provides the execution environment for a workflow job.

GitHub-hosted runners are maintained by GitHub.

Common runner labels include:

| Runner | Operating System |
|---|---|
| `ubuntu-latest` | Latest supported Ubuntu runner image |
| `ubuntu-24.04` | Ubuntu 24.04 |
| `ubuntu-22.04` | Ubuntu 22.04 |
| `windows-latest` | Latest supported Windows runner image |
| `windows-2025` | Windows Server 2025 |
| `macos-latest` | Latest supported macOS runner image |

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display operating system
        run: uname -a
```

For reproducible builds, consider pinning a specific supported runner image instead of using a moving `latest` label.

# 🗁 Understand GitHub-Hosted Runners

GitHub-hosted runners provide temporary virtual machines for executing jobs.

Characteristics include:

* Managed runner infrastructure.
* Preinstalled development tools.
* Clean environments for individual jobs.
* Automatic provisioning and cleanup.
* Integration with GitHub Actions.

A separate job normally receives a separate runner environment.

Files created by one job are not automatically available to another job. Use artifacts or another explicit transfer mechanism when jobs need to share files.

# 🗁 Understand Self-Hosted Runners

A self-hosted runner is a machine managed by the repository owner or organization.

Self-hosted runners are useful when workflows require:

* Private network access.
* Custom software.
* Specialized hardware.
* Internal infrastructure access.
* Greater control over execution environments.

Example:

```yaml
jobs:
  internal-build:
    runs-on: self-hosted

    steps:
      - name: Display runner information
        run: hostname
```

A runner can also use labels:

```yaml
jobs:
  deployment:
    runs-on:
      - self-hosted
      - linux
      - production
```

Self-hosted runners require careful isolation and maintenance.

Do not expose privileged self-hosted runners to untrusted pull request code. A compromised workflow could access the runner's local resources, credentials, or internal network.

# 🗁 Configure Environment Variables

Environment variables store configuration values used by workflow commands.

Workflow-level variable:

```yaml
name: Environment Example

on:
  workflow_dispatch:

env:
  APP_NAME: my-application
  NODE_ENV: production

jobs:
  example:
    runs-on: ubuntu-latest

    steps:
      - name: Display configuration
        run: |
          echo "Application: $APP_NAME"
          echo "Environment: $NODE_ENV"
```

Job-level variable:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test

    steps:
      - name: Display environment
        run: echo "$NODE_ENV"
```

Step-level variable:

```yaml
steps:
  - name: Execute command
    env:
      API_BASE_URL: https://api.example.com
    run: echo "API: $API_BASE_URL"
```

Use `GITHUB_ENV` to make an environment variable available to subsequent steps in the same job:

```yaml
- name: Set application version
  run: echo "APP_VERSION=1.0.0" >> "$GITHUB_ENV"

- name: Display application version
  run: echo "$APP_VERSION"
```

Do not use environment variables as a substitute for secure secret storage.

# 🗁 Configure GitHub Secrets

Secrets store sensitive values such as:

* API tokens.
* SSH private keys.
* Database credentials.
* Cloud provider credentials.
* Deployment passwords.

Create repository secrets:

1. Open the GitHub repository.
2. Navigate to Settings.
3. Select Secrets and variables.
4. Open Actions.
5. Select New repository secret.
6. Enter the secret name and value.

Example secret:

```text
API_TOKEN
```

Access the secret in a workflow:

```yaml
jobs:
  example:
    runs-on: ubuntu-latest

    steps:
      - name: Use API token
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          curl --fail \
            -H "Authorization: Bearer $API_TOKEN" \
            https://api.example.com/status
```

Avoid printing secret values in workflow logs.

For production deployments, prefer environment-specific secrets and short-lived credentials where supported.

# 🗁 Configure Job Dependencies

Jobs run in parallel by default.

Use `needs` to define dependencies.

Example:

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
    needs:
      - build
      - test

    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying application"
```

The build and test jobs execute independently. The deployment job waits for both jobs to complete successfully.

Dependency structure:

```mermaid
flowchart TD
    A["Build Job"] --> C["Deploy Job"]
    B["Test Job"] --> C
    C --> D["Release"]
```

# 🗁 Configure Conditional Execution

The `if` property controls whether a job or step executes.

Example:

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    steps:
      - name: Deploy application
        run: echo "Deploying main branch"
```

Common status functions include:

| Function | Description |
|---|---|
| `success()` | Previous dependencies or steps succeeded |
| `failure()` | A previous step or dependency failed |
| `always()` | Executes regardless of success or failure |
| `cancelled()` | Workflow or job was cancelled |
| `!cancelled()` | Workflow or job was not cancelled |

Example failure notification step:

```yaml
- name: Display failure
  if: failure()
  run: echo "Workflow failed"
```

Example cleanup step:

```yaml
- name: Cleanup
  if: always()
  run: echo "Cleanup completed"
```

Use `always()` carefully because it can execute even after cancellation. For operations that should run after normal success or failure but not after cancellation, consider `!cancelled()`.

# 🗁 Configure Job Outputs

Job outputs allow one job to pass values to another job.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.version.outputs.value }}

    steps:
      - name: Generate version
        id: version
        run: echo "value=1.0.0" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Display version
        env:
          APP_VERSION: ${{ needs.build.outputs.version }}
        run: echo "Deploying version $APP_VERSION"
```

The `GITHUB_OUTPUT` environment file is used to define step outputs.

The dependent job reads the output through the `needs` context.

# 🗁 Configure Step Outputs

Steps within the same job can also share output values.

Example:

```yaml
steps:
  - name: Generate build identifier
    id: build_info
    run: echo "build_id=release-001" >> "$GITHUB_OUTPUT"

  - name: Display build identifier
    env:
      BUILD_ID: ${{ steps.build_info.outputs.build_id }}
    run: echo "Build: $BUILD_ID"
```

Use step outputs when a later step requires a value generated by an earlier step.

# 🗁 Configure Workflow Artifacts

Artifacts allow workflow jobs to preserve and share generated files.

Typical artifacts include:

* Compiled application files.
* Test reports.
* Coverage reports.
* Release packages.
* Build logs.
* Generated documentation.

Create an artifact:

```yaml
- name: Upload build artifact
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: dist/
    if-no-files-found: error
    retention-days: 7
```

Download an artifact in another job:

```yaml
- name: Download build artifact
  uses: actions/download-artifact@v4
  with:
    name: application-build
    path: dist/
```

Artifacts are particularly useful when the build and deployment processes execute in separate jobs.

# 🗁 Configure Dependency Caching

Dependency installation can increase workflow execution time.

Caching avoids repeatedly downloading unchanged dependencies.

For Node.js, `actions/setup-node` supports npm caching:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

The action uses the dependency lock file to identify the cache.

For Python:

```yaml
- name: Setup Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
```

For manual caching, use `actions/cache`:

```yaml
- name: Cache npm dependencies
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      npm-${{ runner.os }}-
```

Use lock files to keep dependency installation reproducible.

# 🗁 Configure Matrix Builds

Matrix strategies allow the same job to execute with multiple configurations.

For example, test a Node.js application against multiple Node.js versions:

```yaml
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

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

A matrix can also combine operating systems and runtime versions:

```yaml
strategy:
  matrix:
    os:
      - ubuntu-latest
      - windows-latest

    node-version:
      - 20
      - 22
```

This configuration creates a separate job for every combination.

Use matrix builds when application compatibility must be verified across multiple environments.

# 🗁 Configure Concurrency

Concurrency controls how many workflow runs or jobs execute simultaneously within a concurrency group.

Example:

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

This configuration cancels an earlier in-progress run when a newer run starts in the same group.

For deployment workflows, cancelling an active deployment may be undesirable.

Example:

```yaml
concurrency:
  group: production-deployment
  cancel-in-progress: false
```

Use concurrency controls to prevent conflicting deployments and unnecessary resource usage.

# 🗁 Configure Timeouts

A timeout prevents a job from running indefinitely.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Run tests
        run: npm test
```

Timeouts are useful for preventing stuck processes from consuming runner resources.

# 🗁 Create a Node.js CI Workflow

A CI workflow commonly performs:

* Repository checkout.
* Node.js setup.
* Dependency installation.
* Linting.
* Automated testing.
* Application build.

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
      - develop

  workflow_dispatch:

permissions:
  contents: read

jobs:
  build-and-test:
    name: Build and Test
    runs-on: ubuntu-latest
    timeout-minutes: 15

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
        run: npm run lint --if-present

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build --if-present
```

This workflow executes when code is pushed or when a pull request targets the specified branches.

The `--if-present` option allows the example to work when a project does not define a particular npm script. For stricter pipelines, require the lint and build scripts explicitly.

# 🗁 Create a Multi-Job CI Workflow

Separate build, test, and package operations into independent jobs when they need different execution environments or dependencies.

Example:

```yaml
name: Application CI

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
  test:
    name: Run Tests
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

  build:
    name: Build Application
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

      - name: Build application
        run: npm run build

      - name: Upload build output
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/
          if-no-files-found: error

  package:
    name: Package Application
    needs:
      - test
      - build

    runs-on: ubuntu-latest

    steps:
      - name: Download build output
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Display package contents
        run: ls -la dist/
```

The test and build jobs execute in parallel. The package job starts only after both succeed.

# 🗁 Create a GitHub Actions CD Workflow

GitHub Actions can automate application deployment after CI validation.

A deployment workflow can use:

* GitHub Environments.
* Repository or environment secrets.
* Deployment protection rules.
* Build artifacts.
* SSH authentication.
* Cloud deployment credentials.

Example workflow structure:

```yaml
name: Application Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy-staging:
    name: Deploy Staging
    runs-on: ubuntu-latest
    environment: staging

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Deploy application
        env:
          DEPLOY_HOST: ${{ secrets.STAGING_HOST }}
          DEPLOY_USER: ${{ secrets.STAGING_USER }}
          SSH_PRIVATE_KEY: ${{ secrets.STAGING_SSH_KEY }}
        run: |
          echo "Configure secure SSH deployment here"

  deploy-production:
    name: Deploy Production
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Deploy application
        run: echo "Production deployment starts after approval"
```

Configure required reviewers on the production environment to introduce a manual approval gate.

For a complete server-based CD implementation, use the deployment and release-management approach documented in `02-setup-cd-pipeline.md`.

# 🗁 Configure Reusable Workflows

Reusable workflows allow automation logic to be shared between multiple workflows.

Create a reusable workflow:

`.github/workflows/reusable-build.yml`

```yaml
name: Reusable Build

on:
  workflow_call:
    inputs:
      node-version:
        required: false
        type: string
        default: "22"

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```

Call the reusable workflow from another workflow:

```yaml
name: Main CI

on:
  push:
    branches:
      - main

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
    with:
      node-version: "22"
```

Reusable workflows help maintain consistency and reduce duplicated workflow definitions.

# 🗁 Understand Reusable Workflows and Composite Actions

Reusable workflows and composite actions solve related but different problems.

| Feature | Reusable Workflow | Composite Action |
|---|---|---|
| Purpose | Reuse complete workflow jobs | Reuse a sequence of steps |
| Location | `.github/workflows/` | Usually an action directory |
| Job definitions | Supported | Not supported |
| Multiple jobs | Supported | Not supported |
| Runner selection | Defined by the workflow | Inherited from the calling job |
| Invocation | Job-level `uses` | Step-level `uses` |

Use reusable workflows for standardized CI/CD processes.

Use composite actions for reusable groups of steps, such as configuring a toolchain or preparing a deployment environment.

# 🗁 Create a Composite Action

Create the directory:

```bash
mkdir -p .github/actions/setup-project
```

Create `.github/actions/setup-project/action.yml`:

```yaml
name: Setup Node Project

description: Install Node.js dependencies

inputs:
  node-version:
    description: Node.js version
    required: false
    default: "22"

runs:
  using: composite

  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: npm

    - name: Install dependencies
      shell: bash
      run: npm ci
```

Use the composite action:

```yaml
steps:
  - name: Checkout repository
    uses: actions/checkout@v4

  - name: Setup project
    uses: ./.github/actions/setup-project
    with:
      node-version: "22"
```

Composite actions help standardize repeated automation steps across repositories.

# 🗁 Configure Workflow Permissions

GitHub Actions uses the `GITHUB_TOKEN` to interact with repository resources.

The token is automatically generated for a workflow run and has permissions controlled by repository settings and workflow configuration.

Example:

```yaml
permissions:
  contents: read
```

For a workflow that must create a release:

```yaml
permissions:
  contents: write
```

Common permission scopes include:

| Permission | Purpose |
|---|---|
| `contents` | Access repository contents |
| `actions` | Manage workflow runs and artifacts |
| `checks` | Manage check runs |
| `deployments` | Manage deployments |
| `issues` | Manage issues |
| `pull-requests` | Access and manage pull requests |
| `packages` | Access packages |
| `security-events` | Manage security events |

Use the minimum permissions required by each workflow.

Prefer job-level permissions when different jobs require different access.

# 🗁 Understand Workflow Security

GitHub Actions workflows execute code and may access repository credentials.

An insecure workflow can expose secrets, modify repository contents, or compromise deployment infrastructure.

Important security considerations:

* Use least-privilege `GITHUB_TOKEN` permissions.
* Review third-party actions before using them.
* Pin third-party actions to verified full commit SHAs.
* Avoid exposing secrets to untrusted pull request code.
* Use protected environments for production deployments.
* Validate external inputs before using them in shell commands.
* Avoid executing untrusted scripts.
* Protect self-hosted runners.
* Keep dependencies and actions updated.
* Separate development and production credentials.
* Monitor workflow execution and deployment history.

# 🗁 Understand Pull Request Security

Pull request workflows require special attention when handling secrets and write permissions.

Forked repositories can submit pull requests containing untrusted code.

Avoid giving untrusted pull request workflows access to privileged credentials.

For ordinary CI validation, use `pull_request` with read-only permissions:

```yaml
name: Pull Request Checks

on:
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run validation
        run: echo "Run project validation"
```

Be particularly careful with `pull_request_target`. It executes in the context of the base repository and can have access to privileged resources. Never check out and execute untrusted pull request code in a privileged `pull_request_target` workflow without a carefully designed security boundary.

# 🗁 Understand Workflow Permissions and Environments

Repository settings can impose restrictions on workflow permissions.

Review:

* Default `GITHUB_TOKEN` permissions.
* Permission settings for individual workflows.
* Allowed actions and reusable workflows.
* Environment protection rules.
* Required reviewers.
* Deployment branch restrictions.
* Organization-level security policies.

A production deployment should use a protected environment and credentials scoped to that environment.

# 🗁 Configure OpenID Connect for Cloud Authentication

OpenID Connect (OIDC) allows GitHub Actions to obtain short-lived credentials from supported cloud providers without storing long-lived cloud access keys in repository secrets.

The general authentication flow is:

```mermaid
sequenceDiagram
    participant G as GitHub Actions
    participant O as OIDC Provider
    participant C as Cloud Provider
    G->>O: Request OIDC identity token
    O-->>G: Return signed token
    G->>C: Exchange token for temporary credentials
    C->>C: Validate identity and trust policy
    C-->>G: Return temporary credentials
    G->>C: Access authorized cloud resources
```

The workflow needs the appropriate token permissions:

```yaml
permissions:
  contents: read
  id-token: write
```

A cloud-specific authentication action can then exchange the token for temporary credentials.

For example, AWS authentication commonly uses the official AWS credentials action:

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ vars.AWS_ROLE_ARN }}
    aws-region: ap-southeast-1
```

The AWS IAM role must trust the appropriate GitHub OIDC identity and restrict access to the intended repository, branch, or environment.

OIDC configuration is provider-specific. Configure the identity provider and trust policy in the cloud account before using this workflow.

# 🗁 Configure Workflow Status Badges

A workflow status badge displays the current workflow status in a repository README.

Example:

```markdown
![CI Status](https://github.com/OWNER/REPOSITORY/actions/workflows/ci.yml/badge.svg)
```

Replace `OWNER` and `REPOSITORY` with the actual GitHub account or organization and repository names.

The badge provides a quick indication of whether the workflow is passing or failing.

# 🗁 Debug GitHub Actions Workflows

Workflow debugging is important when jobs fail unexpectedly.

Start by opening the repository's Actions tab.

Inspect:

* Workflow run status.
* Job execution status.
* Individual step logs.
* Error messages.
* Runner environment.
* Environment variables.
* Artifact availability.
* Job dependencies.

Enable additional diagnostic logging when necessary.

Repository or organization secrets can be configured with:

```text
ACTIONS_STEP_DEBUG=true
```

For runner diagnostic logs:

```text
ACTIONS_RUNNER_DEBUG=true
```

These settings provide additional execution information. Review the logs carefully to ensure sensitive values are not exposed.

Common debugging commands:

```yaml
- name: Display working directory
  run: pwd

- name: Display files
  run: ls -la

- name: Display Node.js version
  run: node --version

- name: Display npm version
  run: npm --version
```

Avoid printing secrets or sensitive environment variables during debugging.

# 🗁 Troubleshoot Common GitHub Actions Problems

**Workflow does not start**

Possible causes:

* Workflow file is not inside `.github/workflows/`.
* YAML syntax is invalid.
* Trigger configuration does not match the event.
* Branch or path filters exclude the change.
* Workflow is disabled.
* Repository or organization policy restricts execution.

Check the workflow file and the Actions tab.

**YAML parsing error**

Possible causes:

* Incorrect indentation.
* Invalid mapping syntax.
* Missing colon.
* Incorrect quotation marks.
* Incorrect expression syntax.

Use a YAML-aware editor and validate the workflow configuration.

**Action cannot be found**

Possible causes:

* Incorrect action repository name.
* Invalid version reference.
* Incorrect action path.
* Private action access restrictions.

Verify the action reference and its documentation.

**Dependency installation fails**

Possible causes:

* Incorrect runtime version.
* Missing lock file.
* Registry connectivity problems.
* Dependency incompatibility.
* Invalid package configuration.

Check the package manager output and dependency lock file.

**Job cannot access a secret**

Possible causes:

* Secret name is incorrect.
* Secret is not configured.
* Workflow references the wrong environment.
* The event does not provide access to the secret.
* Environment protection rules are not satisfied.

Verify the secret configuration and workflow context.

**Artifact cannot be downloaded**

Possible causes:

* Artifact name mismatch.
* Upload job failed.
* Download job started without the required dependency.
* Artifact retention period expired.

Check the artifact upload and download steps.

**Deployment permission denied**

Possible causes:

* Insufficient `GITHUB_TOKEN` permissions.
* Missing environment secret.
* Invalid deployment credentials.
* Server-side permission restrictions.
* Cloud IAM policy restrictions.

Check the workflow permissions and deployment environment configuration.

**Self-hosted runner is unavailable**

Possible causes:

* Runner service is stopped.
* Runner is offline.
* Required labels do not match.
* Runner is not authorized for the repository.

Check runner status and labels in repository or organization settings.

# 🗁 GitHub Actions Best Practices

**Workflow organization**

* Use descriptive workflow names.
* Keep workflows inside `.github/workflows/`.
* Separate CI and CD responsibilities.
* Use reusable workflows for shared processes.
* Use composite actions for reusable step sequences.
* Keep YAML configuration readable.
* Avoid unnecessary duplicated jobs.

**Performance**

* Cache package dependencies.
* Use appropriate runner types.
* Avoid redundant checkout operations.
* Use matrix builds when compatibility testing is required.
* Set reasonable timeouts.
* Avoid running expensive jobs when unnecessary.
* Use workflow concurrency controls.

**Reliability**

* Use lock files.
* Test workflows on pull requests.
* Separate build, test, and deployment jobs when appropriate.
* Preserve artifacts between jobs.
* Configure health checks for deployments.
* Keep deployment credentials separate by environment.
* Monitor workflow failures.

**Security**

* Use minimum required token permissions.
* Protect production environments.
* Pin third-party actions to verified full commit SHAs.
* Use OIDC where supported.
* Avoid exposing secrets to untrusted code.
* Secure self-hosted runners.
* Validate external inputs.
* Review workflow changes before merging.

# 🗁 Recommended Project Structure

A practical Node.js project using GitHub Actions might look like this:

```text
my-project/
├── .github/
│   ├── actions/
│   │   └── setup-project/
│   │       └── action.yml
│   └── workflows/
│       ├── ci.yml
│       ├── cd.yml
│       ├── release.yml
│       └── reusable-build.yml
├── src/
├── tests/
├── dist/
├── package.json
├── package-lock.json
└── README.md
```

The exact structure depends on application complexity and team requirements.

# 🗁 Verification Checklist

* [ ] GitHub repository is available.
* [ ] `.github/workflows/` directory exists.
* [ ] Workflow YAML files are created.
* [ ] Workflow triggers are configured.
* [ ] Runner environment is selected.
* [ ] Repository checkout works.
* [ ] Required runtime is configured.
* [ ] Dependencies install successfully.
* [ ] Linting and tests execute successfully.
* [ ] Application build succeeds.
* [ ] Job dependencies are configured correctly.
* [ ] Workflow artifacts are uploaded when needed.
* [ ] Required secrets are configured.
* [ ] Environment variables are configured.
* [ ] Workflow permissions follow least privilege.
* [ ] Deployment environments are protected.
* [ ] Deployment workflow is tested.
* [ ] Workflow logs are reviewed.
* [ ] Security and access restrictions are verified.

# 🗁 Useful References

* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
* [GitHub Actions Events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)
* [GitHub Actions Contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts)
* [GitHub Actions Expressions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions)
* [GitHub Actions Variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables)
* [GitHub Actions Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
* [GitHub Actions Artifacts](https://docs.github.com/en/actions/tutorials/store-and-share-data)
* [GitHub Actions Reusable Workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
* [GitHub Actions Security](https://docs.github.com/en/actions/reference/security/secure-use)
* [GitHub Actions OIDC](https://docs.github.com/en/actions/concepts/security/openid-connect)
* [GitHub Actions Runner Documentation](https://docs.github.com/en/actions/concepts/runners)
