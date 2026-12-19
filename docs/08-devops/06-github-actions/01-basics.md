# GitHub Actions Basics

GitHub Actions Basics covers the fundamental concepts, syntax, configuration, and execution model required to automate software development workflows.

A GitHub Actions workflow is a YAML configuration file that tells GitHub what to execute, when to execute it, and where to execute it.

Understanding these fundamentals makes it easier to build reliable CI/CD pipelines, automate repository operations, and manage application deployments.

# 🗁 Workflow Fundamentals

### 🖆 What Is a Workflow?

A workflow is an automated process defined inside a GitHub repository.

It consists of one or more jobs that execute when specified events occur.

Examples include:

* Running tests when code is pushed.
* Building applications when pull requests are created.
* Publishing packages when releases are created.
* Deploying applications after merging into a production branch.
* Running scheduled maintenance tasks.

Workflow files use YAML and are stored in:

```text
.github/workflows/
```

Example:

```yaml
name: Basic Workflow

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run Test
        run: echo "Testing application"
```

### 🖆 Workflow Components

A workflow generally contains the following components:

| Component | Purpose |
|---|---|
| `name` | Defines the workflow name |
| `on` | Defines triggering events |
| `permissions` | Controls the workflow token permissions |
| `env` | Defines environment variables |
| `jobs` | Defines executable jobs |
| `runs-on` | Selects the runner environment |
| `steps` | Defines individual job operations |
| `uses` | Invokes an action |
| `run` | Executes shell commands |
| `needs` | Defines job dependencies |
| `if` | Defines execution conditions |

# 🗁 Creating a Workflow

### 🖆 Workflow Directory

GitHub only discovers workflow files in the repository's `.github/workflows/` directory.

Example:

```text
my-project/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deploy.yml
│       └── security.yml
├── src/
├── tests/
├── package.json
└── README.md
```

### 🖆 Create a Workflow File

Create the required directory:

```bash
mkdir -p .github/workflows
```

Create a workflow:

```bash
touch .github/workflows/ci.yml
```

Add:

```yaml
name: Application CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Display Message
        run: echo "GitHub Actions is working"
```

Commit and push the workflow:

```bash
git add .github/workflows/ci.yml

git commit -m "Add CI workflow"

git push origin main
```

GitHub automatically detects and executes the workflow when the matching event occurs.

### 🖆 Workflow Naming

Use the `name` property to define a meaningful workflow name.

```yaml
name: Backend Continuous Integration
```

Good workflow names describe their purpose.

Examples:

```yaml
name: Frontend CI
name: Backend Tests
name: Docker Image Build
name: Production Deployment
name: Dependency Security Scan
```

If the name is omitted, GitHub uses the workflow filename as its display name.

# 🗁 YAML Syntax for GitHub Actions

### 🖆 YAML Basics

YAML is a human-readable data serialization format.

GitHub Actions uses YAML to define workflow configuration.

Example:

```yaml
name: Example Workflow

jobs:
  build:
    runs-on: ubuntu-latest
```

Important YAML characteristics:

* Indentation defines structure.
* Spaces should be used instead of tabs.
* Key-value pairs use colons.
* Lists use hyphens.
* Strings can be quoted or unquoted when valid.
* Comments begin with `#`.

### 🖆 YAML Key-Value Pairs

```yaml
name: Build Application
```

Here:

* `name` is the key.
* `Build Application` is the value.

### 🖆 YAML Lists

```yaml
branches:
  - main
  - development
  - staging
```

Each item is a separate list element.

### 🖆 YAML Nested Objects

```yaml
on:
  push:
    branches:
      - main
```

This defines a nested event configuration.

### 🖆 YAML Comments

```yaml
# Workflow name
name: Application CI

jobs:
  # Build and test job
  build:
    runs-on: ubuntu-latest
```

Comments are ignored during workflow execution.

### 🖆 YAML Quoting and Special Keys

The workflow key `on` has special meaning in GitHub Actions.

Some YAML parsers based on YAML 1.1 interpret an unquoted `on` as a boolean value.

For GitHub Actions workflow files, use the normal syntax:

```yaml
on:
  push:
```

If a generic YAML 1.1 parser is used to inspect a workflow file, quoting the key can avoid parser-specific ambiguity:

```yaml
"on":
  push:
```

# 🗁 Workflow Triggers

### 🖆 What Is a Trigger?

A trigger determines when a workflow should execute.

GitHub Actions supports events such as:

* `push`
* `pull_request`
* `workflow_dispatch`
* `schedule`
* `release`
* `issues`
* `workflow_call`

Example:

```yaml
name: Push Workflow

on:
  push:
```

This workflow runs when a push event occurs in the repository.

### 🖆 Push Trigger

```yaml
on:
  push:
    branches:
      - main
```

This workflow runs when code is pushed to the `main` branch.

### 🖆 Pull Request Trigger

```yaml
on:
  pull_request:
    branches:
      - main
```

This workflow runs for pull request activity targeting `main`.

### 🖆 Manual Trigger

```yaml
on:
  workflow_dispatch:
```

This allows an authorized user to run the workflow manually through GitHub.

### 🖆 Scheduled Trigger

```yaml
on:
  schedule:
    - cron: "0 2 * * *"
```

This schedules the workflow to run daily at 02:00 UTC.

GitHub scheduled workflows use UTC and may be delayed during periods of high load.

# 🗁 Jobs and Runners

### 🖆 What Is a Job?

A job is a group of steps executed together on a runner.

Each job has an identifier.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build
        run: echo "Building application"

  test:
    runs-on: ubuntu-latest

    steps:
      - name: Test
        run: echo "Testing application"
```

By default, independent jobs can run in parallel.

### 🖆 Job Identifier

The job identifier is used to reference a job elsewhere in the workflow.

Example:

```yaml
jobs:
  application_build:
    runs-on: ubuntu-latest
```

Here, `application_build` is the job identifier.

### 🖆 Runner Selection

The `runs-on` property specifies the environment where a job executes.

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

Runner availability depends on the GitHub plan, repository settings, and supported runner images.

### 🖆 Job Execution Model

```mermaid
flowchart TD
    A["Workflow Triggered"] --> B["Schedule Jobs"]
    B --> C["Allocate Runner"]
    C --> D["Execute Job Steps"]
    D --> E["Collect Job Result"]
    E --> F["Release Runner"]
```

# 🗁 Workflow Steps

### 🖆 What Is a Step?

A step is an individual operation inside a job.

Steps execute sequentially within the same job.

A step can execute:

* Shell commands.
* Scripts.
* Reusable actions.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: First Step
        run: echo "Step one"

      - name: Second Step
        run: echo "Step two"

      - name: Third Step
        run: echo "Step three"
```

### 🖆 Run Commands

Use `run` to execute shell commands.

```yaml
steps:
  - name: Show Current Directory
    run: pwd

  - name: List Files
    run: ls -la
```

### 🖆 Multiple Commands

Multiple commands can be written using a YAML block scalar.

```yaml
steps:
  - name: Build Application
    run: |
      npm install
      npm run lint
      npm run build
```

Commands execute in the selected shell.

### 🖆 Using Actions

Use `uses` to execute a reusable action.

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4
```

The checkout action makes repository content available to subsequent steps.

For production workflows, pin third-party actions to verified full commit SHAs when stronger supply-chain control is required.

# 🗁 Environment Variables

### 🖆 What Are Environment Variables?

Environment variables provide configuration values to workflow processes.

They are useful for:

* Application configuration.
* Build settings.
* Environment selection.
* API endpoints.
* Non-sensitive parameters.

Example:

```yaml
env:
  NODE_ENV: production

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display Environment
        run: echo "$NODE_ENV"
```

### 🖆 Workflow-Level Variables

Variables defined at the workflow level are available to all jobs and steps unless overridden.

```yaml
name: Application CI

on:
  push:

env:
  APP_NAME: my-application

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display App Name
        run: echo "$APP_NAME"
```

### 🖆 Job-Level Variables

Job-level variables are available to the steps of that job.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: production

    steps:
      - name: Display Environment
        run: echo "$NODE_ENV"
```

### 🖆 Step-Level Variables

Step-level variables apply only to a particular step.

```yaml
steps:
  - name: Run Build
    env:
      BUILD_MODE: production
    run: npm run build
```

### 🖆 Variable Scope

| Scope | Availability |
|---|---|
| Workflow | All jobs and steps |
| Job | Steps inside that job |
| Step | Only that step |

More specific environment variable definitions override broader definitions with the same name.

# 🗁 Expressions and Contexts

### 🖆 What Are Expressions?

Expressions allow dynamic values and conditions inside workflow configurations.

GitHub Actions expressions use:

```text
${{ expression }}
```

Example:

```yaml
name: Dynamic Workflow

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display Repository
        run: echo "${{ github.repository }}"
```

### 🖆 GitHub Context

The `github` context provides information about the current workflow run.

Examples:

```yaml
${{ github.repository }}
${{ github.actor }}
${{ github.ref }}
${{ github.sha }}
${{ github.event_name }}
```

These values provide information such as:

* Repository name.
* User who triggered the event.
* Git reference.
* Commit SHA.
* Event type.

### 🖆 Runner Context

The `runner` context provides information about the runner.

Examples:

```yaml
${{ runner.os }}
${{ runner.arch }}
${{ runner.name }}
```

### 🖆 Job Context

The `job` context provides information about the current job.

Example:

```yaml
${{ job.status }}
```

Possible job status values include:

* `success`
* `failure`
* `cancelled`

### 🖆 Steps Context

The `steps` context exposes outputs and execution information from previously executed steps.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Version
        id: version
        run: echo "value=1.0.0" >> "$GITHUB_OUTPUT"

      - name: Display Version
        run: echo "${{ steps.version.outputs.value }}"
```

The first step creates an output named `value`.

The second step reads that output.

### 🖆 Secrets Context

The `secrets` context provides access to authorized repository, organization, or environment secrets.

Example:

```yaml
steps:
  - name: Deploy
    env:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
    run: ./deploy.sh
```

Never print secret values to workflow logs.

# 🗁 Workflow Conditions

### 🖆 What Is a Condition?

Conditions determine whether a job or step should execute.

GitHub Actions uses the `if` property.

Example:

```yaml
jobs:
  deploy:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    steps:
      - name: Deploy
        run: echo "Deploying production"
```

### 🖆 Step Conditions

```yaml
steps:
  - name: Build
    run: npm run build

  - name: Deploy
    if: github.ref == 'refs/heads/main'
    run: ./deploy.sh
```

The deployment step executes only when the workflow runs against `main`.

### 🖆 Status Check Functions

GitHub Actions provides functions for controlling execution based on previous results.

Common functions include:

| Function | Purpose |
|---|---|
| `success()` | Previous required steps succeeded |
| `failure()` | A previous step or dependency failed |
| `cancelled()` | Workflow or job was cancelled |
| `always()` | Evaluates to true regardless of previous status |

Example:

```yaml
steps:
  - name: Build
    run: npm run build

  - name: Report Failure
    if: failure()
    run: echo "Build failed"

  - name: Cleanup
    if: always()
    run: echo "Cleanup completed"
```

`always()` is useful for cleanup and reporting, but avoid using it indiscriminately for operations that should not run after cancellation or failure.

# 🗁 Workflow Outputs

### 🖆 What Are Outputs?

Outputs allow one step or job to expose values for later workflow operations.

Step outputs use the `$GITHUB_OUTPUT` environment file.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Version
        id: version
        run: |
          echo "value=2.1.0" >> "$GITHUB_OUTPUT"

      - name: Display Version
        run: |
          echo "Version: ${{ steps.version.outputs.value }}"
```

### 🖆 Job Outputs

Job outputs allow values to be transferred between dependent jobs.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.version.outputs.value }}

    steps:
      - name: Generate Version
        id: version
        run: echo "value=2.1.0" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Display Version
        run: echo "Deploying version ${{ needs.build.outputs.version }}"
```

The `deploy` job receives the output from `build` through the `needs` context.

# 🗁 Complete Basic Workflow Example

### 🖆 Node.js CI Workflow

Create:

```text
.github/workflows/node-ci.yml
```

Workflow:

```yaml
name: Node.js CI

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

jobs:
  test:
    name: Test Application
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test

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

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build
```

This workflow:

1. Runs on pushes to `main` and `development`.
2. Runs on pull requests targeting `main`.
3. Uses an Ubuntu runner.
4. Checks out the repository.
5. Configures Node.js.
6. Installs dependencies.
7. Runs linting.
8. Executes tests.
9. Builds the application.

The workflow assumes that the project defines `lint`, `test`, and `build` scripts in its `package.json`.

# 🗁 Troubleshooting Basic Workflows

### 🖆 Workflow Not Detected

Possible causes:

* File is outside `.github/workflows/`.
* Workflow file has an invalid extension.
* YAML syntax is invalid.
* Workflow is disabled.
* Repository permissions or settings prevent execution.

Check:

```text
.github/workflows/ci.yml
```

### 🖆 Workflow Does Not Trigger

Check:

* Event configuration.
* Branch filters.
* Path filters.
* Pull request target branch.
* Workflow permissions.
* Whether the workflow file exists on the required branch.

### 🖆 YAML Syntax Errors

Common mistakes include:

* Incorrect indentation.
* Using tabs.
* Missing colons.
* Invalid list structure.
* Incorrect expression syntax.

Use a YAML-aware editor and inspect GitHub's workflow validation errors.

### 🖆 Command Execution Failure

Check:

* Whether the required runtime is installed.
* Whether dependencies were installed.
* Whether the command exists.
* Whether the working directory is correct.
* Whether environment variables are available.

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Workflow

1. Create a GitHub repository.
2. Add `.github/workflows/basic.yml`.
3. Configure a push trigger.
4. Add a job using Ubuntu.
5. Add three shell command steps.
6. Push the workflow.
7. Inspect the execution logs.

### 🖆 Exercise: Environment Variables

1. Define a workflow-level variable.
2. Define a job-level variable.
3. Define a step-level variable.
4. Print each variable.
5. Override a variable at a narrower scope.
6. Compare the results.

### 🖆 Exercise: Expressions and Contexts

1. Display the repository name.
2. Display the triggering actor.
3. Display the commit SHA.
4. Display the event name.
5. Generate a step output.
6. Read the output in a later step.

### 🖆 Exercise: Conditional Execution

1. Create a workflow triggered by pushes.
2. Add a build step.
3. Add a deployment step restricted to `main`.
4. Add a failure-reporting step.
5. Push changes to `development`.
6. Push changes to `main`.
7. Compare the execution behavior.

### 🖆 Exercise: Node.js CI

1. Create a Node.js project.
2. Add lint, test, and build scripts.
3. Create a GitHub Actions workflow.
4. Configure Node.js.
5. Install dependencies using `npm ci`.
6. Run linting.
7. Execute tests.
8. Build the application.

# 🗁 Key Takeaways

* GitHub Actions workflows are YAML files stored in `.github/workflows/`.
* The `name`, `on`, and `jobs` properties form the basic workflow structure.
* Events determine when workflows execute.
* Jobs contain steps and run on selected runners.
* Steps execute shell commands or reusable actions.
* Environment variables can be defined at workflow, job, and step levels.
* Expressions provide dynamic values through GitHub Actions contexts.
* Conditions control whether jobs and steps execute.
* Step and job outputs allow values to move through workflows.
* Explicit permissions and secure secret handling are essential for reliable workflows.
