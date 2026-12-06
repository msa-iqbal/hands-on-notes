# GitHub Actions

GitHub Actions are reusable automation components that perform specific tasks inside GitHub Actions workflows.

Instead of writing every automation operation manually, developers can use existing actions to handle common tasks such as:

* Checking out repositories.
* Installing programming language runtimes.
* Managing dependencies.
* Caching build files.
* Uploading and downloading artifacts.
* Publishing container images.
* Deploying applications.
* Running security scans.

Actions are one of the core building blocks of GitHub Actions and make workflow automation more modular, reusable, and maintainable.

# 🗁 Action Fundamentals

### 🖆 What Is an Action?

An action is a reusable unit of automation that can be executed as a workflow step.

Example:

```yaml
name: Application CI

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4
```

In this example:

* `actions/checkout` identifies the action.
* `@v4` specifies the action reference.
* `uses` tells GitHub Actions to execute the action.

The checkout action downloads the repository source code into the runner workspace.

### 🖆 Actions vs Steps vs Jobs

These concepts have different responsibilities.

| Component | Responsibility |
|---|---|
| Workflow | Defines an automation process |
| Job | Groups related execution tasks |
| Step | Represents an individual operation |
| Action | Reusable implementation invoked by a step |

An action executes as part of a step. A job contains steps, and a workflow contains jobs.

### 🖆 Why Use Actions?

Actions provide several benefits:

* Code reuse across workflows.
* Reduced YAML complexity.
* Standardized automation.
* Easier maintenance.
* Integration with external services.
* Faster workflow development.
* Community-developed automation.

# 🗁 Types of GitHub Actions

GitHub Actions supports three primary implementation types.

### 🖆 JavaScript Actions

JavaScript actions execute using a supported Node.js runtime.

They are suitable for operations that need to run directly within the runner environment.

Example:

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4
```

Many commonly used GitHub-maintained actions use this implementation model.

Advantages:

* Fast startup compared with container initialization.
* Direct access to runner capabilities.
* Convenient integration with GitHub APIs.
* No Docker image required.

### 🖆 Docker Container Actions

Docker container actions execute inside a Docker container.

They are useful when an action requires a specific operating-system environment or a collection of system dependencies.

Example:

```yaml
steps:
  - name: Run Containerized Tool
    uses: example/security-scanner@v1
```

The action repository defines its Docker execution environment.

Advantages:

* Consistent execution environment.
* Dependency isolation.
* Support for custom operating-system packages.
* Reproducible tool environments.

Docker container actions require compatible runner support. They are not supported on every runner environment, including GitHub-hosted Windows and macOS runners.

### 🖆 Composite Actions

Composite actions combine multiple workflow steps into a single reusable action.

They can contain:

* Shell commands.
* Other actions.
* Environment variables.
* Conditional steps.
* Inputs and outputs.

Example:

```yaml
steps:
  - name: Setup Project
    uses: ./.github/actions/setup-project
```

The referenced action can internally execute several steps.

Advantages:

* Reuse multiple operations.
* Reduce duplicated workflow configuration.
* Encapsulate common setup procedures.
* Improve workflow readability.

### 🖆 Action Type Comparison

| Feature | JavaScript | Docker | Composite |
|---|---|---|---|
| Execution model | Node.js runtime | Container | Multiple steps |
| Shell commands | Through implementation | Inside container | Supported |
| External dependencies | Runtime and packages | Container image | Runner and referenced actions |
| Step reuse | Action implementation | Container implementation | Yes |
| Custom environment | Limited by runner | Container-defined | Runner environment |
| Best use | API and automation logic | Isolated tool environments | Reusable step sequences |

# 🗁 Finding GitHub Actions

### 🖆 GitHub Marketplace

The GitHub Marketplace provides actions published by GitHub and third-party developers.

Website:

<https://github.com/marketplace?type=actions>

You can search for actions related to:

* Node.js.
* Python.
* Docker.
* Kubernetes.
* Terraform.
* Code quality.
* Security scanning.
* Deployment.
* Cloud platforms.

### 🖆 Action Repository

Every action is associated with a repository containing its implementation and documentation.

A typical action repository contains:

```text
action-repository/
├── action.yml
├── src/
├── dist/
├── package.json
└── README.md
```

The exact structure depends on the action type.

### 🖆 Action Metadata

Action metadata defines how GitHub Actions should execute the action.

For JavaScript, Docker, and composite actions, the metadata file is commonly named:

```text
action.yml
```

or:

```text
action.yaml
```

This file describes:

* Action name.
* Description.
* Inputs.
* Outputs.
* Execution configuration.
* Runtime requirements.

# 🗁 Using Existing Actions

### 🖆 Repository Checkout

The checkout action downloads repository contents into the runner workspace.

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4
```

This is commonly the first step in a CI workflow.

Without checkout, repository files are generally unavailable in the runner workspace.

### 🖆 Node.js Setup

The setup-node action installs and configures Node.js.

```yaml
steps:
  - name: Setup Node.js
    uses: actions/setup-node@v4
    with:
      node-version: 22
      cache: npm
```

The `node-version` input selects the Node.js version.

The `cache` input enables dependency caching for npm.

### 🖆 Python Setup

The setup-python action configures Python.

```yaml
steps:
  - name: Setup Python
    uses: actions/setup-python@v5
    with:
      python-version: '3.12'
```

The workflow can then execute Python commands.

```yaml
steps:
  - name: Install Dependencies
    run: pip install -r requirements.txt

  - name: Run Tests
    run: pytest
```

### 🖆 Upload Artifacts

The upload-artifact action stores files produced by a workflow.

```yaml
steps:
  - name: Upload Build
    uses: actions/upload-artifact@v4
    with:
      name: application-build
      path: dist/
```

The uploaded artifact can be downloaded later or consumed by another job.

### 🖆 Download Artifacts

The download-artifact action retrieves previously uploaded artifacts.

```yaml
steps:
  - name: Download Build
    uses: actions/download-artifact@v4
    with:
      name: application-build
      path: ./dist
```

This is especially useful when build and deployment happen in separate jobs.

### 🖆 Docker Build and Push

The Docker build-push-action builds and optionally publishes container images.

```yaml
steps:
  - name: Build and Push Docker Image
    uses: docker/build-push-action@v6
    with:
      context: .
      push: false
      tags: example/application:latest
```

This example builds an image without publishing it.

Publishing requires registry authentication and an appropriate `push: true` configuration.

# 🗁 Action References and Versions

### 🖆 Action Reference Syntax

Actions are referenced using the following format:

```text
OWNER/REPOSITORY@REF
```

Example:

```yaml
uses: actions/checkout@v4
```

Components:

| Component | Value |
|---|---|
| Owner | `actions` |
| Repository | `checkout` |
| Reference | `v4` |

The reference can identify a version tag, branch, or commit.

### 🖆 Version Tags

Example:

```yaml
uses: actions/checkout@v4
```

Version tags are readable and convenient.

However, tags can be updated by their maintainers. A tag does not necessarily guarantee that the underlying code will remain unchanged.

### 🖆 Branch References

Example:

```yaml
uses: example/action@main
```

This references the action's `main` branch.

Branch references can change whenever new commits are pushed.

They are generally unsuitable for sensitive production workflows because the executed code can change without updating the workflow file.

### 🖆 Commit SHA References

Example:

```yaml
uses: actions/checkout@<verified-full-commit-sha>
```

A full commit SHA identifies a specific revision.

This provides stronger version immutability than a mutable branch or tag.

For production and security-sensitive workflows, prefer verified full commit SHAs.

### 🖆 Version Management Strategy

A practical approach:

1. Select an action from a trusted publisher.
2. Inspect its repository and source code.
3. Review the release history.
4. Verify the selected version.
5. Pin the action to a full commit SHA when appropriate.
6. Update pinned versions through a controlled maintenance process.

# 🗁 Action Inputs and Outputs

### 🖆 Inputs

Inputs allow workflows to configure an action.

Example:

```yaml
steps:
  - name: Setup Node.js
    uses: actions/setup-node@v4
    with:
      node-version: 22
      cache: npm
```

Here, the action receives two inputs:

* `node-version`
* `cache`

Inputs must match the action's metadata definition.

### 🖆 Input Metadata

An action can define inputs in its metadata file.

```yaml
name: Example Action

description: Example reusable action

inputs:
  message:
    description: Message to display
    required: true

  environment:
    description: Execution environment
    required: false
    default: development
```

The `required` property determines whether the input must be supplied.

The `default` property defines the fallback value.

### 🖆 Outputs

Actions can expose outputs to subsequent workflow steps.

Example:

```yaml
steps:
  - name: Generate Version
    id: version
    uses: example/version-action@v1

  - name: Display Version
    run: echo "${{ steps.version.outputs.version }}"
```

The action must define the corresponding output.

### 🖆 Output Metadata

```yaml
outputs:
  version:
    description: Generated application version
    value: ${{ steps.generate.outputs.version }}
```

For composite actions, outputs commonly map to outputs produced by an internal step.

For JavaScript and Docker actions, the implementation must publish the output using the supported GitHub Actions output mechanism.

# 🗁 Creating Custom Actions

### 🖆 Why Create Custom Actions?

Custom actions allow teams to encapsulate organization-specific automation.

Examples include:

* Standard application setup.
* Internal deployment procedures.
* Code quality checks.
* Custom notification systems.
* Infrastructure provisioning.
* Organization-specific security checks.

Custom actions reduce duplicated logic across repositories.

### 🖆 Custom Action Directory Structure

A repository can store custom actions inside:

```text
.github/
└── actions/
    └── hello-world/
        └── action.yml
```

The `action.yml` file defines the action metadata.

### 🖆 Creating a Composite Action

Create:

```text
.github/actions/hello-world/action.yml
```

Example:

```yaml
name: Hello World

description: A simple reusable composite action

inputs:
  name:
    description: Name of the person
    required: true

runs:
  using: composite

  steps:
    - name: Display Greeting
      shell: bash
      env:
        PERSON_NAME: ${{ inputs.name }}
      run: |
        echo "Hello, $PERSON_NAME!"
```

This action accepts a `name` input and executes a Bash command.

Notice that the input is passed through an environment variable instead of being inserted directly into shell source code.

### 🖆 Using a Composite Action

In a workflow:

```yaml
name: Custom Action Example

on:
  push:

jobs:
  example:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Run Hello World
        uses: ./.github/actions/hello-world
        with:
          name: Developer
```

The workflow invokes the local action using its repository-relative path.

### 🖆 Composite Action with Multiple Steps

```yaml
name: Project Validation

description: Run common project validation tasks

inputs:
  node-version:
    description: Node.js version
    required: false
    default: '22'

runs:
  using: composite

  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}

    - name: Install Dependencies
      shell: bash
      run: npm ci

    - name: Run Lint
      shell: bash
      run: npm run lint

    - name: Run Tests
      shell: bash
      run: npm test
```

This composite action combines runtime setup, dependency installation, linting, and testing.

A composite action does not automatically check out the repository. The calling workflow must make the required source files available.

# 🗁 Creating JavaScript Actions

### 🖆 JavaScript Action Structure

A JavaScript action commonly contains:

```text
hello-action/
├── action.yml
├── package.json
├── index.js
└── node_modules/
```

Production JavaScript actions commonly bundle dependencies into a distributable file.

### 🖆 Action Metadata

Create `action.yml`:

```yaml
name: Hello JavaScript

description: A simple JavaScript action

inputs:
  name:
    description: Name of the person
    required: true

outputs:
  greeting:
    description: Generated greeting

runs:
  using: node24
  main: dist/index.js
```

The runtime must be supported by GitHub Actions. The `dist/index.js` file is the bundled entry point.

### 🖆 Package Configuration

Create `package.json`:

```json
{
  "name": "hello-action",
  "version": "1.0.0",
  "private": true,
  "main": "index.js",
  "dependencies": {
    "@actions/core": "^2.0.0"
  }
}
```

Use a compatible version of the GitHub Actions toolkit and commit the dependency lockfile when applicable.

### 🖆 JavaScript Implementation

Create `index.js`:

```javascript
const core = require("@actions/core");

try {
  const name = core.getInput("name", {
    required: true
  });

  const greeting = `Hello, ${name}!`;

  console.log(greeting);

  core.setOutput("greeting", greeting);
} catch (error) {
  core.setFailed(error.message);
}
```

The implementation:

* Reads the `name` input.
* Generates a greeting.
* Prints the greeting.
* Exposes a `greeting` output.
* Marks the action as failed when an error occurs.

### 🖆 Bundling Dependencies

Install dependencies:

```bash
npm install
```

Install a bundler such as `@vercel/ncc`:

```bash
npm install --save-dev @vercel/ncc
```

Add a build script:

```json
{
  "scripts": {
    "build": "ncc build index.js -o dist"
  }
}
```

Build the action:

```bash
npm run build
```

Commit the generated `dist/index.js` file so the action can execute without installing dependencies at runtime.

### 🖆 Using the JavaScript Action Locally

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4

  - name: Run Hello JavaScript
    id: greeting
    uses: ./.github/actions/hello-action
    with:
      name: Developer

  - name: Display Output
    run: echo "${{ steps.greeting.outputs.greeting }}"
```

# 🗁 Creating Docker Actions

### 🖆 Docker Action Structure

A Docker action commonly contains:

```text
docker-action/
├── action.yml
├── Dockerfile
└── entrypoint.sh
```

### 🖆 Docker Action Metadata

Create `action.yml`:

```yaml
name: Docker Greeting

description: A simple Docker-based action

inputs:
  name:
    description: Name of the person
    required: true

runs:
  using: docker
  image: Dockerfile
  args:
    - ${{ inputs.name }}
```

### 🖆 Dockerfile

Create `Dockerfile`:

```dockerfile
FROM alpine:3.21

COPY entrypoint.sh /entrypoint.sh

RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
```

For production, use a verified and maintained base image, preferably pinned to an immutable digest.

### 🖆 Entrypoint Script

Create `entrypoint.sh`:

```sh
#!/bin/sh

set -eu

NAME="${1:-Developer}"

echo "Hello, ${NAME}!"
```

### 🖆 Using the Docker Action

```yaml
steps:
  - name: Run Docker Greeting
    uses: ./.github/actions/docker-greeting
    with:
      name: Developer
```

The action runs inside its configured container environment.

# 🗁 Publishing Custom Actions

### 🖆 Repository-Based Actions

A custom action can be stored in a public or private repository.

A public action can be referenced by other repositories.

Example:

```yaml
steps:
  - name: Run Organization Action
    uses: example-org/deployment-action@v1
```

Private actions require appropriate repository access and permissions.

### 🖆 Releasing an Action

A typical release process:

1. Implement the action.
2. Test it in a workflow.
3. Document its inputs and outputs.
4. Commit the implementation.
5. Create a Git tag.
6. Publish a release.
7. Update consumers when needed.

Example Git commands:

```bash
git add .
git commit -m "Add deployment action"

git tag -a v1.0.0 -m "Release v1.0.0"

git push origin main
git push origin v1.0.0
```

### 🖆 Major Version Tags

Maintainers often maintain major-version tags such as:

```text
v1
v2
v3
```

A major-version tag can be updated to point to a newer compatible release.

This improves usability but does not provide the same immutability as a full commit SHA.

### 🖆 Action Documentation

A good action README should explain:

* What the action does.
* Supported inputs.
* Available outputs.
* Required permissions.
* Environment requirements.
* Usage examples.
* Versioning policy.
* Security considerations.
* Troubleshooting instructions.

# 🗁 Action Security

### 🖆 Third-Party Action Security

Actions can execute arbitrary code with the permissions available to their execution context.

Before using an action:

* Verify its publisher.
* Inspect its source repository.
* Review its release history.
* Check open security issues.
* Review its dependencies.
* Verify its permissions requirements.
* Prefer immutable references for sensitive workflows.

### 🖆 Pin Actions to Commit SHAs

For stronger integrity, reference a verified full commit SHA.

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@<verified-full-commit-sha>
```

A full SHA ensures the workflow references a specific revision.

The SHA should be obtained from a trusted release or repository source and verified before use.

### 🖆 Least-Privilege Permissions

Grant only the permissions required by the workflow and its actions.

```yaml
permissions:
  contents: read
```

If an action needs additional permissions, grant them deliberately.

For example:

```yaml
permissions:
  contents: read
  packages: write
```

The appropriate permissions depend on the operation being performed.

### 🖆 Protect Secrets

Avoid exposing secrets through:

* Command-line arguments.
* Logs.
* Workflow summaries.
* Debug output.
* Generated artifacts.
* Untrusted pull request workflows.

Use GitHub Secrets or a suitable secret-management system.

### 🖆 Avoid Untrusted Script Injection

Do not directly interpolate untrusted GitHub event values into shell scripts.

Unsafe pattern:

```yaml
- name: Display Pull Request Title
  run: echo "${{ github.event.pull_request.title }}"
```

A malicious title could alter the shell command.

Safer pattern:

```yaml
- name: Display Pull Request Title
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    printf '%s\n' "$PR_TITLE"
```

Treat the value as data and validate it before using it in commands or other interpreters.

### 🖆 Pull Request Security

Workflows triggered by pull requests from forks require special care.

Avoid granting untrusted code access to privileged secrets or write permissions.

Review the security implications of `pull_request_target` before using it, especially when checking out or executing contributor-controlled code.

# 🗁 Action Troubleshooting

### 🖆 Action Not Found

Possible causes:

* Incorrect owner or repository.
* Invalid action reference.
* Missing `action.yml` or `action.yaml`.
* Incorrect local action path.
* Repository access restrictions.

Verify the action repository and metadata file.

### 🖆 Invalid Action Metadata

Common causes:

* Incorrect YAML indentation.
* Unsupported execution type.
* Missing required metadata.
* Invalid input definitions.
* Incorrect entry point.

Validate the metadata against the supported action format.

### 🖆 Missing Input

An action may fail when a required input is not supplied.

Example:

```yaml
with:
  name: Developer
```

Check the action's documented input names and required values.

### 🖆 Action Runtime Error

Possible causes:

* Unsupported runtime.
* Missing bundled dependencies.
* Incorrect entry-point path.
* Runtime incompatibility.
* Invalid JavaScript implementation.

Inspect the action logs and verify its runtime configuration.

### 🖆 Local Action Not Found

Check the repository structure:

```text
.github/
└── actions/
    └── hello-world/
        └── action.yml
```

Ensure the repository has been checked out before invoking the local action.

### 🖆 Docker Action Failure

Possible causes:

* Invalid Dockerfile.
* Missing entrypoint script.
* Incorrect file permissions.
* Unsupported runner environment.
* Missing container dependencies.

Inspect container build and execution logs.

# 🗁 Practical Exercises

### 🖆 Exercise: Use Existing Actions

1. Create a GitHub Actions workflow.
2. Check out the repository.
3. Configure Node.js.
4. Install dependencies.
5. Run application tests.
6. Inspect action execution logs.

### 🖆 Exercise: Build a Composite Action

1. Create `.github/actions/hello-world/`.
2. Add `action.yml`.
3. Define a required input.
4. Add multiple internal steps.
5. Invoke the action from a workflow.
6. Verify its execution.

### 🖆 Exercise: Create a JavaScript Action

1. Create an action repository directory.
2. Define metadata.
3. Implement input handling.
4. Generate an output.
5. Bundle dependencies.
6. Invoke the action locally.

### 🖆 Exercise: Create a Docker Action

1. Create a Docker action directory.
2. Write the metadata file.
3. Create a Dockerfile.
4. Implement an entrypoint script.
5. Configure action inputs.
6. Test it on a compatible runner.

### 🖆 Exercise: Publish a Custom Action

1. Create a public action repository.
2. Document its inputs and outputs.
3. Test the action.
4. Create a version tag.
5. Publish a release.
6. Consume the action from another repository.

### 🖆 Exercise: Secure Third-Party Actions

1. Select an action from GitHub Marketplace.
2. Inspect its source repository.
3. Review its permissions requirements.
4. Identify its dependencies.
5. Pin it to a verified full commit SHA.
6. Configure least-privilege workflow permissions.

# 🗁 Key Takeaways

* Actions are reusable automation components.
* A step can execute a command or invoke an action.
* JavaScript actions use a Node.js runtime.
* Docker actions execute inside containers.
* Composite actions combine multiple steps.
* `action.yml` defines action metadata.
* Inputs configure action behavior.
* Outputs expose values to later steps.
* Local actions can be stored inside `.github/actions/`.
* GitHub Marketplace provides discoverable actions.
* Version tags, branches, and commit SHAs identify action references.
* Full commit SHA pinning provides stronger reference integrity.
* Custom actions improve reuse and maintainability.
* Least-privilege permissions and careful secret handling are essential for action security.
