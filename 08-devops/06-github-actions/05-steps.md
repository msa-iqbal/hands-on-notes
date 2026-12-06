# GitHub Actions Steps

Steps are individual execution units inside a GitHub Actions job. They perform operations such as checking out source code, installing dependencies, executing commands, running tests, building applications, and deploying software.

A job contains one or more steps, and those steps execute sequentially on the same runner.

Understanding steps is essential for building maintainable, reusable, and reliable automation workflows.

# 🗁 Step Fundamentals

### 🖆 What Is a Step?

A step is an individual task inside a job.

A step can:

* Execute shell commands.
* Run scripts.
* Invoke reusable GitHub Actions.
* Configure software environments.
* Transfer artifacts.
* Perform deployment operations.

Example:

```yaml
name: Application CI

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display Message
        run: echo "Hello from GitHub Actions"

      - name: Display Directory
        run: pwd

      - name: List Files
        run: ls -la
```

The steps execute sequentially in the order they appear.

### 🖆 Step Structure

A step supports several configuration properties.

```yaml
steps:
  - name: Build Application
    id: build
    if: success()
    shell: bash
    working-directory: ./backend

    env:
      NODE_ENV: production

    run: npm run build

    continue-on-error: false
    timeout-minutes: 10
```

Important step properties:

| Property | Purpose |
|---|---|
| `name` | Human-readable step name |
| `id` | Unique step identifier within the job |
| `if` | Controls conditional execution |
| `run` | Executes shell commands |
| `uses` | Invokes an action |
| `with` | Supplies action inputs |
| `env` | Defines environment variables |
| `shell` | Selects the command interpreter |
| `working-directory` | Sets the command's working directory |
| `continue-on-error` | Allows the job to continue after failure |
| `timeout-minutes` | Sets the step timeout |

A step normally uses either `run` or `uses`, not both.

# 🗁 Step Names and Identifiers

### 🖆 name Property

The `name` property defines the display name of a step.

```yaml
steps:
  - name: Install Dependencies
    run: npm ci

  - name: Run Tests
    run: npm test

  - name: Build Application
    run: npm run build
```

Meaningful names make workflow logs easier to understand.

### 🖆 id Property

The `id` property assigns an identifier to a step.

It allows later steps to reference that step's outputs and status.

```yaml
steps:
  - name: Generate Version
    id: version
    run: echo "value=1.0.0" >> "$GITHUB_OUTPUT"

  - name: Display Version
    run: echo "${{ steps.version.outputs.value }}"
```

The identifier `version` is used to access the output.

Step identifiers must be unique within their job.

### 🖆 Step Display Names with Expressions

Step names can include dynamic expressions.

```yaml
steps:
  - name: Build ${{ github.ref_name }}
    run: npm run build
```

This can make logs more informative by displaying the relevant branch or version.

# 🗁 Executing Shell Commands

### 🖆 run Property

The `run` property executes commands in the selected shell.

```yaml
steps:
  - name: Display Node Version
    run: node --version

  - name: Display NPM Version
    run: npm --version
```

The command executes on the job's runner.

### 🖆 Single Command

```yaml
steps:
  - name: Display Message
    run: echo "Application build started"
```

### 🖆 Multiple Commands

Use the YAML block scalar `|` to execute multiple commands.

```yaml
steps:
  - name: Build Application
    run: |
      npm install
      npm run lint
      npm test
      npm run build
```

Commands execute sequentially in the same shell session.

By default, a failed command causes the step to fail under GitHub's configured shell behavior.

### 🖆 Command Chaining

Shell operators can control how commands execute.

```yaml
steps:
  - name: Prepare Application
    run: |
      npm ci &&
      npm run lint &&
      npm test
```

The next command executes only if the previous command succeeds.

Another example:

```yaml
steps:
  - name: Create Directory
    run: |
      mkdir -p dist
      cd dist
      touch index.html
```

### 🖆 Shell Variables

Shell variables can be used inside command steps.

```yaml
steps:
  - name: Generate Build
    run: |
      VERSION="2.0.0"
      echo "Building version $VERSION"
```

These variables are local to the shell process and are not automatically available to later steps.

Use `$GITHUB_ENV` when a value must be passed to subsequent steps.

# 🗁 Using GitHub Actions

### 🖆 uses Property

The `uses` property invokes a GitHub Action.

Actions provide reusable functionality without requiring developers to implement every operation manually.

Example:

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4
```

This action checks out the repository so later steps can access its files.

### 🖆 Using Action Versions

Actions can be referenced using:

* A version tag.
* A branch reference.
* A Git commit SHA.

Example using a version tag:

```yaml
uses: actions/checkout@v4
```

Example using a commit SHA:

```yaml
uses: actions/checkout@<verified-full-commit-sha>
```

For production workflows, pin third-party actions to verified full commit SHAs when stronger supply-chain integrity is required.

Version tags are easier to read and maintain, but they can move to different commits.

### 🖆 Local Actions

A repository can contain its own custom actions.

Example:

```yaml
steps:
  - name: Run Local Action
    uses: ./.github/actions/build
```

The referenced directory must contain a valid action definition, such as `action.yml` or `action.yaml`.

### 🖆 Docker-Based Actions

Actions can also execute inside Docker containers.

```yaml
steps:
  - name: Run Security Scanner
    uses: example/security-scanner@v1
```

The action implementation determines whether it uses a JavaScript runtime or a Docker container.

# 🗁 Action Inputs

### 🖆 with Property

The `with` property supplies input parameters to an action.

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4
    with:
      fetch-depth: 0
```

The `fetch-depth: 0` setting fetches complete Git history.

### 🖆 Multiple Inputs

```yaml
steps:
  - name: Setup Node.js
    uses: actions/setup-node@v4
    with:
      node-version: 22
      cache: npm
      cache-dependency-path: package-lock.json
```

Each input must follow the action's documented interface.

### 🖆 Dynamic Inputs

Inputs can use expressions.

```yaml
steps:
  - name: Display Repository Information
    uses: example/action@v1
    with:
      repository: ${{ github.repository }}
      branch: ${{ github.ref_name }}
```

The action must define compatible inputs.

### 🖆 Required and Optional Inputs

Each action defines its own inputs.

Some inputs are required, while others are optional and have defaults.

Always inspect the action documentation before configuring inputs.

# 🗁 Step Environment Variables

### 🖆 env Property

The `env` property defines environment variables for a step.

```yaml
steps:
  - name: Build Application
    env:
      NODE_ENV: production
      BUILD_MODE: optimized

    run: |
      echo "$NODE_ENV"
      echo "$BUILD_MODE"
      npm run build
```

These variables are available to commands executed by that step.

### 🖆 Environment Variable Scope

Environment variables can be configured at three levels:

```yaml
env:
  APP_NAME: application

jobs:
  build:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: production

    steps:
      - name: Build
        env:
          BUILD_MODE: optimized

        run: |
          echo "$APP_NAME"
          echo "$NODE_ENV"
          echo "$BUILD_MODE"
```

| Scope | Availability |
|---|---|
| Workflow | All jobs and steps |
| Job | All steps in that job |
| Step | Only the configured step |

A narrower scope overrides a broader scope when the same variable name is defined.

### 🖆 Dynamic Environment Variables

Use `$GITHUB_ENV` to define variables for subsequent steps.

```yaml
steps:
  - name: Set Version
    run: |
      echo "APP_VERSION=2.5.0" >> "$GITHUB_ENV"

  - name: Display Version
    run: |
      echo "$APP_VERSION"
```

The new value becomes available to subsequent steps in the same job.

### 🖆 Multiline Environment Variables

For multiline values, use the documented delimiter format.

```yaml
steps:
  - name: Set Configuration
    run: |
      {
        echo 'APP_CONFIG<<EOF'
        echo 'environment=production'
        echo 'debug=false'
        echo 'EOF'
      } >> "$GITHUB_ENV"

  - name: Display Configuration
    run: |
      printf '%s\n' "$APP_CONFIG"
```

For arbitrary untrusted content, use a file-based approach rather than assuming a delimiter cannot appear inside the value.

# 🗁 Step Outputs

### 🖆 What Are Step Outputs?

Step outputs allow a step to expose values that later steps can consume.

They are useful for:

* Generated versions.
* Build metadata.
* Deployment identifiers.
* Calculated values.
* Command results.

### 🖆 Creating Step Outputs

Write output values to `$GITHUB_OUTPUT`.

```yaml
steps:
  - name: Generate Version
    id: version
    run: |
      echo "value=1.2.0" >> "$GITHUB_OUTPUT"
```

The `id` property allows subsequent steps to reference the output.

### 🖆 Reading Step Outputs

```yaml
steps:
  - name: Generate Version
    id: version
    run: echo "value=1.2.0" >> "$GITHUB_OUTPUT"

  - name: Display Version
    run: |
      echo "Version: ${{ steps.version.outputs.value }}"
```

The output is available through the `steps` context.

### 🖆 Multiple Outputs

```yaml
steps:
  - name: Generate Metadata
    id: metadata
    run: |
      echo "version=2.0.0" >> "$GITHUB_OUTPUT"
      echo "environment=staging" >> "$GITHUB_OUTPUT"
      echo "status=ready" >> "$GITHUB_OUTPUT"

  - name: Display Metadata
    run: |
      echo "Version: ${{ steps.metadata.outputs.version }}"
      echo "Environment: ${{ steps.metadata.outputs.environment }}"
      echo "Status: ${{ steps.metadata.outputs.status }}"
```

### 🖆 Multiline Outputs

Multiline outputs can be written using a delimiter.

```yaml
steps:
  - name: Generate Report
    id: report
    run: |
      {
        echo 'content<<EOF'
        echo 'Build completed'
        echo 'Tests passed'
        echo 'EOF'
      } >> "$GITHUB_OUTPUT"

  - name: Display Report
    run: |
      printf '%s\n' "${{ steps.report.outputs.content }}"
```

For untrusted or arbitrary multiline content, use a file instead of a predictable delimiter.

# 🗁 Working Directories

### 🖆 working-directory Property

The `working-directory` property selects the directory where a shell command executes.

```yaml
steps:
  - name: Install Backend Dependencies
    working-directory: ./backend
    run: npm ci

  - name: Run Backend Tests
    working-directory: ./backend
    run: npm test
```

This is useful in monorepositories and projects with multiple applications.

### 🖆 Workflow-Level Defaults

A workflow can define default shell and working directory settings.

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

### 🖆 Job-Level Defaults

```yaml
jobs:
  backend:
    runs-on: ubuntu-latest

    defaults:
      run:
        shell: bash
        working-directory: ./backend

    steps:
      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test
```

Job-level defaults override workflow-level defaults.

# 🗁 Shell Configuration

### 🖆 shell Property

The `shell` property determines which shell executes a command.

Example:

```yaml
steps:
  - name: Bash Command
    shell: bash
    run: echo "Running Bash"

  - name: Python Command
    shell: python
    run: print("Running Python")
```

Common shell options include:

| Shell | Purpose |
|---|---|
| `bash` | Bash shell |
| `sh` | POSIX shell |
| `pwsh` | PowerShell Core |
| `powershell` | Windows PowerShell |
| `cmd` | Windows command prompt |
| `python` | Python interpreter |

Shell availability depends on the runner operating system.

### 🖆 Bash Shell

```yaml
steps:
  - name: Execute Bash Script
    shell: bash
    run: |
      echo "Starting deployment"
      mkdir -p dist
      echo "Deployment preparation complete"
```

Explicitly selecting Bash is useful when predictable shell behavior is required.

### 🖆 PowerShell

```yaml
steps:
  - name: Execute PowerShell
    shell: pwsh
    run: |
      Write-Output "Running PowerShell"
      Get-Location
```

### 🖆 Python

```yaml
steps:
  - name: Execute Python
    shell: python
    run: |
      print("Running Python")
      print("Automated task completed")
```

# 🗁 Conditional Steps

### 🖆 if Property

The `if` property determines whether a step executes.

```yaml
steps:
  - name: Build Application
    run: npm run build

  - name: Deploy Application
    if: github.ref == 'refs/heads/main'
    run: echo "Deploying production"
```

The deployment step executes only for the `main` branch.

### 🖆 Event-Based Conditions

```yaml
steps:
  - name: Pull Request Validation
    if: github.event_name == 'pull_request'
    run: npm run validate

  - name: Push Build
    if: github.event_name == 'push'
    run: npm run build
```

### 🖆 Multiple Conditions

```yaml
steps:
  - name: Production Deployment
    if: |
      github.event_name == 'push' &&
      github.ref == 'refs/heads/main'

    run: echo "Deploying production"
```

### 🖆 Status Check Functions

GitHub Actions provides status-check functions for controlling step execution.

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
    run: echo "Cleanup operation"
```

Use `always()` carefully, particularly for operations that should not continue after cancellation.

### 🖆 Skipping Steps

A step can be skipped when its condition evaluates to false.

```yaml
steps:
  - name: Run Development Tests
    if: github.ref == 'refs/heads/development'
    run: npm run test:dev
```

When the workflow runs on another branch, the step is skipped.

# 🗁 Step Failure Handling

### 🖆 continue-on-error

The `continue-on-error` property allows a step to fail without immediately failing the job.

```yaml
steps:
  - name: Experimental Test
    continue-on-error: true
    run: npm run test:experimental

  - name: Main Tests
    run: npm test
```

The second step still executes if the experimental test fails.

### 🖆 Conditional Failure Handling

```yaml
steps:
  - name: Run Tests
    id: tests
    continue-on-error: true
    run: npm test

  - name: Report Test Failure
    if: steps.tests.outcome == 'failure'
    run: echo "Tests failed"
```

The `outcome` property represents the step's result before applying `continue-on-error`.

The `conclusion` property represents the final result after applying that setting.

### 🖆 Step Outcome and Conclusion

| Property | Meaning |
|---|---|
| `steps.<id>.outcome` | Original execution result |
| `steps.<id>.conclusion` | Final result after error handling |

Example:

```yaml
steps:
  - name: Optional Validation
    id: validation
    continue-on-error: true
    run: exit 1

  - name: Inspect Result
    run: |
      echo "Outcome: ${{ steps.validation.outcome }}"
      echo "Conclusion: ${{ steps.validation.conclusion }}"
```

Expected values:

```text
Outcome: failure
Conclusion: success
```

This distinction is useful when a workflow needs to tolerate a failure but still report it.

### 🖆 timeout-minutes

The `timeout-minutes` property limits how long a step can execute.

```yaml
steps:
  - name: Run Integration Tests
    timeout-minutes: 10
    run: npm run test:integration
```

This helps prevent indefinitely running commands.

# 🗁 Step Execution Context

### 🖆 Steps Context

The `steps` context provides information about previously executed steps.

Common properties include:

```yaml
${{ steps.<step_id>.outputs.<output_name> }}
${{ steps.<step_id>.outcome }}
${{ steps.<step_id>.conclusion }}
```

Example:

```yaml
steps:
  - name: Generate Build Number
    id: build
    run: echo "number=1001" >> "$GITHUB_OUTPUT"

  - name: Display Build Number
    run: echo "${{ steps.build.outputs.number }}"
```

### 🖆 GitHub Context

Steps can access repository and event information through the `github` context.

Examples:

```yaml
${{ github.repository }}
${{ github.actor }}
${{ github.ref }}
${{ github.ref_name }}
${{ github.sha }}
${{ github.event_name }}
```

Example:

```yaml
steps:
  - name: Display Workflow Information
    run: |
      echo "Repository: ${{ github.repository }}"
      echo "Branch: ${{ github.ref_name }}"
      echo "Actor: ${{ github.actor }}"
```

### 🖆 Runner Context

The `runner` context provides information about the current runner.

```yaml
steps:
  - name: Display Runner Details
    run: |
      echo "OS: ${{ runner.os }}"
      echo "Architecture: ${{ runner.arch }}"
      echo "Name: ${{ runner.name }}"
```

# 🗁 Built-In Environment Files

### 🖆 GITHUB_ENV

`GITHUB_ENV` allows a step to define environment variables for subsequent steps in the same job.

```yaml
steps:
  - name: Set Application Version
    run: echo "APP_VERSION=1.0.0" >> "$GITHUB_ENV"

  - name: Display Application Version
    run: echo "$APP_VERSION"
```

### 🖆 GITHUB_OUTPUT

`GITHUB_OUTPUT` allows a step to define outputs.

```yaml
steps:
  - name: Generate Metadata
    id: metadata
    run: echo "version=2.0.0" >> "$GITHUB_OUTPUT"
```

### 🖆 GITHUB_PATH

`GITHUB_PATH` adds directories to the `PATH` environment variable for subsequent steps.

```yaml
steps:
  - name: Add Custom Directory
    run: echo "$HOME/custom-bin" >> "$GITHUB_PATH"

  - name: Check PATH
    run: echo "$PATH"
```

### 🖆 GITHUB_STEP_SUMMARY

`GITHUB_STEP_SUMMARY` allows a step to write Markdown content to the workflow run summary.

```yaml
steps:
  - name: Generate Summary
    run: |
      echo "# Build Summary" >> "$GITHUB_STEP_SUMMARY"
      echo "" >> "$GITHUB_STEP_SUMMARY"
      echo "- Build: Successful" >> "$GITHUB_STEP_SUMMARY"
      echo "- Tests: Passed" >> "$GITHUB_STEP_SUMMARY"
```

The content appears in the workflow run's summary interface.

### 🖆 Environment File Comparison

| Environment file | Purpose |
|---|---|
| `GITHUB_ENV` | Set environment variables |
| `GITHUB_OUTPUT` | Set step outputs |
| `GITHUB_PATH` | Add executable directories to PATH |
| `GITHUB_STEP_SUMMARY` | Write Markdown workflow summaries |

# 🗁 Complete Multi-Step Workflow

### 🖆 Node.js Build Workflow

Create:

```text
.github/workflows/node-steps.yml
```

```yaml
name: Node.js Step Pipeline

on:
  push:
    branches:
      - main
      - development

permissions:
  contents: read

jobs:
  build:
    name: Build Node.js Application
    runs-on: ubuntu-latest
    timeout-minutes: 20

    env:
      NODE_ENV: production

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

      - name: Generate Version
        id: version
        run: |
          VERSION="1.0.${GITHUB_RUN_NUMBER}"
          echo "value=$VERSION" >> "$GITHUB_OUTPUT"

      - name: Build Application
        env:
          APP_VERSION: ${{ steps.version.outputs.value }}
        run: |
          echo "Building version $APP_VERSION"
          npm run build

      - name: Run Tests
        run: npm test

      - name: Generate Workflow Summary
        if: always()
        run: |
          echo "# Application Build" >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "- Version: ${{ steps.version.outputs.value }}" >> "$GITHUB_STEP_SUMMARY"
          echo "- Branch: ${{ github.ref_name }}" >> "$GITHUB_STEP_SUMMARY"
          echo "- Event: ${{ github.event_name }}" >> "$GITHUB_STEP_SUMMARY"
```

This workflow demonstrates:

1. Repository checkout.
2. Runtime configuration.
3. Dependency installation.
4. Step identifiers.
5. Dynamic step outputs.
6. Environment variable usage.
7. Application building.
8. Automated testing.
9. Workflow summaries.
10. Job timeout configuration.

The application must define the required `build` and `test` scripts.

# 🗁 Step Design Best Practices

### 🖆 Use Descriptive Step Names

Prefer:

```yaml
- name: Install Production Dependencies
  run: npm ci --omit=dev
```

Avoid vague names such as:

```yaml
- name: Execute
  run: npm ci --omit=dev
```

### 🖆 Keep Steps Focused

Each step should perform a clearly defined operation.

For example:

* Checkout source code.
* Configure runtime.
* Install dependencies.
* Run linting.
* Execute tests.
* Build application.

Focused steps improve debugging and log readability.

### 🖆 Use Actions for Repeated Operations

Prefer maintained actions for common operations such as:

* Repository checkout.
* Runtime setup.
* Artifact upload.
* Artifact download.
* Cache management.

### 🖆 Avoid Hardcoded Sensitive Values

Do not place passwords, access tokens, or private keys directly inside workflow commands.

Use GitHub Secrets or an appropriate external secret manager.

### 🖆 Use Explicit Working Directories

In monorepositories, specify the working directory to avoid executing commands from the wrong location.

### 🖆 Handle Failures Explicitly

Use appropriate conditions, error-handling settings, and workflow summaries.

Do not suppress critical failures merely to make a workflow appear successful.

### 🖆 Minimize Unnecessary Steps

Avoid repeated setup operations and unnecessary shell commands.

Use caching and reusable actions where appropriate.

### 🖆 Treat Expressions as Untrusted Input

Values derived from pull request titles, branch names, commit messages, comments, and other contributor-controlled fields should not be inserted directly into shell scripts.

Prefer passing values through environment variables and validating them before use.

# 🗁 Troubleshooting Steps

### 🖆 Step Is Skipped

Possible causes:

* The `if` condition evaluated to false.
* A previous step failed.
* The job was cancelled.
* A required status condition was not satisfied.

Inspect the step condition and preceding execution results.

### 🖆 Command Not Found

Possible causes:

* Required software is not installed.
* The runner uses a different operating system.
* The executable is missing from `PATH`.
* The command is being executed in the wrong environment.

Check software installation and runner configuration.

### 🖆 Wrong Working Directory

Check:

* The repository checkout location.
* The `working-directory` value.
* Whether the target directory exists.
* Whether previous commands changed directories within the same shell.

### 🖆 Step Output Is Empty

Check:

* Whether the step has an `id`.
* Whether the output was written to `$GITHUB_OUTPUT`.
* Whether the output name matches.
* Whether the consuming step executes after the producing step.

### 🖆 Environment Variable Is Missing

Check:

* Whether it was written to `$GITHUB_ENV`.
* Whether the consuming step is in the same job.
* Whether the variable name matches.
* Whether the variable was overridden at a narrower scope.

### 🖆 Action Input Error

Check:

* The action version.
* The action's supported inputs.
* Required input values.
* Input types.
* Whether expressions resolve to valid values.

# 🗁 Practical Exercises

### 🖆 Exercise: Shell Commands

1. Create a workflow.
2. Add a job using Ubuntu.
3. Execute five shell commands.
4. Display the runner operating system.
5. Inspect step execution logs.

### 🖆 Exercise: Step Outputs

1. Create a step with an `id`.
2. Generate an application version.
3. Write the version to `$GITHUB_OUTPUT`.
4. Read it in a later step.
5. Generate a workflow summary.

### 🖆 Exercise: Environment Variables

1. Define workflow-level variables.
2. Define job-level variables.
3. Define step-level variables.
4. Write a dynamic variable using `$GITHUB_ENV`.
5. Compare variable scopes.

### 🖆 Exercise: Conditional Execution

1. Create a build step.
2. Add a deployment step restricted to `main`.
3. Add a failure-reporting step.
4. Introduce a build failure.
5. Observe conditional execution.

### 🖆 Exercise: Shell Configuration

1. Create a Bash step.
2. Create a PowerShell step.
3. Create a Python step.
4. Compare their outputs.
5. Test on appropriate runner operating systems.

### 🖆 Exercise: Failure Handling

1. Create a step that intentionally fails.
2. Enable `continue-on-error`.
3. Inspect `outcome`.
4. Inspect `conclusion`.
5. Add a reporting step.

### 🖆 Exercise: Complete Node.js Workflow

1. Configure Node.js.
2. Install dependencies.
3. Generate a version output.
4. Build the application.
5. Run tests.
6. Generate a workflow summary.

# 🗁 Key Takeaways

* Steps are individual operations inside a job.
* Steps execute sequentially within the same job.
* `run` executes shell commands.
* `uses` invokes reusable actions.
* `with` supplies action inputs.
* `env` defines environment variables.
* `id` allows later steps to reference outputs and execution results.
* `working-directory` controls command execution location.
* `shell` selects the command interpreter.
* `if` controls conditional execution.
* `continue-on-error` allows controlled failure handling.
* `$GITHUB_ENV` shares environment variables between subsequent steps.
* `$GITHUB_OUTPUT` exposes step outputs.
* `$GITHUB_PATH` modifies PATH for subsequent steps.
* `$GITHUB_STEP_SUMMARY` creates workflow run summaries.
* Focused, secure, and well-named steps improve workflow maintainability.
