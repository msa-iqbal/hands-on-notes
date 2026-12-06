# GitHub Actions Reusable Workflows

Reusable workflows allow GitHub Actions workflows to call other workflows and share common automation logic.

They help organizations avoid duplicated workflow definitions and maintain consistent CI/CD processes across multiple repositories.

Instead of implementing the same build, test, security scanning, or deployment pipeline repeatedly, teams can create centralized reusable workflows and call them from other workflows.

# 🗁 Reusable Workflow Fundamentals

### 🖆 What Is a Reusable Workflow?

A reusable workflow is a GitHub Actions workflow designed to be called by another workflow.

It is declared using the `workflow_call` event.

Example:

```yaml
name: Reusable Build Workflow

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build Application
        run: echo "Building application"
```

Another workflow can invoke it using the `uses` property.

### 🖆 Why Use Reusable Workflows?

Reusable workflows provide:

* Workflow standardization.
* Reduced YAML duplication.
* Centralized CI/CD logic.
* Consistent security policies.
* Easier maintenance.
* Shared deployment procedures.
* Improved scalability across repositories.

### 🖆 Reusable Workflow Architecture

```mermaid
flowchart TD
    A["Application Repository A"] --> D["Reusable Workflow"]
    B["Application Repository B"] --> D
    C["Application Repository C"] --> D
    D --> E["Build"]
    D --> F["Test"]
    D --> G["Security Scan"]
    D --> H["Deployment"]
```

Multiple repositories can use the same centralized workflow.

# 🗁 Creating a Reusable Workflow

### 🖆 Workflow Location

A reusable workflow must be stored inside:

```text
.github/workflows/
```

Example:

```text
repository/
│
└── .github/
    └── workflows/
        ├── ci.yml
        ├── deploy.yml
        └── reusable-build.yml
```

The reusable workflow is referenced by its repository path.

### 🖆 Using workflow_call

The `workflow_call` event makes a workflow callable by other workflows.

```yaml
name: Reusable Build

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build
        run: echo "Reusable build process"
```

A workflow without `workflow_call` cannot be invoked as a reusable workflow through this mechanism.

### 🖆 Calling a Reusable Workflow

```yaml
name: Application CI

on:
  push:
    branches:
      - main

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
```

The calling workflow invokes the reusable workflow as a job.

Important characteristics:

* The reusable workflow is called at the job level.
* The caller does not define `runs-on` for the calling job.
* The called workflow defines its own jobs and runners.
* The reusable workflow must exist in the referenced repository and path.

# 🗁 Workflow Inputs

### 🖆 What Are Workflow Inputs?

Inputs allow the calling workflow to pass configuration values to a reusable workflow.

Declare inputs under `on.workflow_call.inputs`.

Example:

```yaml
name: Reusable Build

on:
  workflow_call:
    inputs:
      node-version:
        description: Node.js version
        required: false
        type: string
        default: "22"

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}

      - name: Display Version
        run: node --version
```

The reusable workflow accesses inputs through the `inputs` context.

### 🖆 Supported Input Types

GitHub Actions supports these input types for reusable workflows:

| Type | Description | Example |
|---|---|---|
| `string` | Text value | `"22"` |
| `number` | Numeric value | `22` |
| `boolean` | True or false | `true` |

### 🖆 Passing Inputs

The calling workflow passes values through `with`.

```yaml
name: Application CI

on:
  push:
    branches:
      - main

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml

    with:
      node-version: "24"
```

The called workflow receives `24` through:

```yaml
${{ inputs.node-version }}
```

### 🖆 Required Inputs

An input can be mandatory.

```yaml
on:
  workflow_call:
    inputs:
      environment:
        description: Deployment environment
        required: true
        type: string
```

The caller must supply the required value.

### 🖆 Boolean Inputs

Boolean inputs are useful for optional workflow behavior.

```yaml
on:
  workflow_call:
    inputs:
      run-tests:
        description: Execute automated tests
        required: false
        type: boolean
        default: true

jobs:
  test:
    if: inputs.run-tests
    runs-on: ubuntu-latest

    steps:
      - name: Run Tests
        run: npm test
```

Caller:

```yaml
jobs:
  test:
    uses: ./.github/workflows/reusable-build.yml

    with:
      run-tests: true
```

# 🗁 Workflow Secrets

### 🖆 What Are Workflow Secrets?

Reusable workflows can receive secrets from their calling workflows.

Secrets are declared under `on.workflow_call.secrets`.

Example:

```yaml
name: Reusable Deployment

on:
  workflow_call:
    secrets:
      DEPLOY_TOKEN:
        description: Deployment access token
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy Application
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: ./scripts/deploy.sh
```

### 🖆 Passing Secrets Explicitly

The caller can pass individual secrets.

```yaml
jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml

    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

This provides explicit control over which secrets the reusable workflow receives.

### 🖆 Passing All Secrets

The caller can use `secrets: inherit`.

```yaml
jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml

    secrets: inherit
```

This allows the called workflow to access secrets available to the caller within the applicable organization, repository, or enterprise access rules.

Use explicit secret passing when possible because it makes the workflow's security requirements easier to understand and audit.

### 🖆 Secret Availability

Secrets are not automatically available to every reusable workflow.

They must be explicitly passed or inherited.

When reusable workflows call other reusable workflows, secret forwarding must be handled at each call boundary. Secrets are not automatically forwarded through an entire workflow chain.

# 🗁 Workflow Outputs

### 🖆 What Are Reusable Workflow Outputs?

Reusable workflows can return values to their callers.

This is useful when a workflow generates:

* Build identifiers.
* Deployment URLs.
* Package versions.
* Release identifiers.
* Deployment status information.

### 🖆 Defining Workflow Outputs

Workflow outputs are mapped from job outputs.

```yaml
name: Reusable Build

on:
  workflow_call:
    outputs:
      build-version:
        description: Generated build version
        value: ${{ jobs.build.outputs.version }}

jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.version.outputs.value }}

    steps:
      - name: Generate Version
        id: version
        run: |
          echo "value=1.0.0" >> "$GITHUB_OUTPUT"
```

The output flow is:

```text
Step Output
    ↓
Job Output
    ↓
Workflow Output
    ↓
Calling Workflow
```

### 🖆 Accessing Workflow Outputs

The calling workflow accesses reusable workflow outputs through `needs`.

```yaml
jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml

  release:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Display Build Version
        run: echo "Version: ${{ needs.build.outputs.build-version }}"
```

The reusable workflow's job output becomes available to dependent jobs in the calling workflow.

# 🗁 Reusable Workflow Parameters

### 🖆 Inputs, Secrets, and Outputs

A reusable workflow can combine all three interfaces.

```yaml
name: Reusable Deployment

on:
  workflow_call:
    inputs:
      environment:
        description: Deployment environment
        required: true
        type: string

    secrets:
      DEPLOY_TOKEN:
        required: true

    outputs:
      deployment-result:
        description: Deployment result
        value: ${{ jobs.deploy.outputs.result }}

jobs:
  deploy:
    runs-on: ubuntu-latest

    outputs:
      result: ${{ steps.deployment.outputs.status }}

    steps:
      - name: Deploy
        id: deployment
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
          ENVIRONMENT: ${{ inputs.environment }}
        run: |
          echo "Deploying to $ENVIRONMENT"
          echo "status=success" >> "$GITHUB_OUTPUT"
```

The caller supplies the environment and secret and receives the deployment result.

# 🗁 Complete Reusable Build Workflow

### 🖆 Reusable Workflow File

Create:

```text
.github/workflows/reusable-build.yml
```

```yaml
name: Reusable Node.js Build

on:
  workflow_call:
    inputs:
      node-version:
        description: Node.js version
        required: false
        type: string
        default: "22"

      run-tests:
        description: Execute automated tests
        required: false
        type: boolean
        default: true

    outputs:
      artifact-name:
        description: Uploaded build artifact name
        value: ${{ jobs.build.outputs.artifact-name }}

jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      artifact-name: ${{ steps.upload.outputs.artifact-name }}

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        if: inputs.run-tests
        run: npm test

      - name: Build Application
        run: npm run build

      - name: Upload Build
        id: upload
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Export Artifact Name
        run: echo "artifact-name=application-build" >> "$GITHUB_OUTPUT"
```

For this workflow, the job output should be mapped from a step output. The following is the corrected upload section and output mapping:

```yaml
      - name: Export Artifact Name
        id: artifact
        run: echo "name=application-build" >> "$GITHUB_OUTPUT"
```

Then use:

```yaml
    outputs:
      artifact-name: ${{ steps.artifact.outputs.name }}
```

### 🖆 Calling the Reusable Build

Create:

```text
.github/workflows/ci.yml
```

```yaml
name: Application CI

on:
  push:
    branches:
      - main

  pull_request:

permissions:
  contents: read

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml

    with:
      node-version: "22"
      run-tests: true
```

The caller does not need to repeat the build steps.

# 🗁 Reusable Deployment Workflows

### 🖆 Creating a Deployment Workflow

Create:

```text
.github/workflows/reusable-deploy.yml
```

```yaml
name: Reusable Deployment

on:
  workflow_call:
    inputs:
      environment:
        description: Target environment
        required: true
        type: string

    secrets:
      DEPLOY_TOKEN:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: ${{ inputs.environment }}

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Application
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
          TARGET_ENVIRONMENT: ${{ inputs.environment }}
        run: |
          ./scripts/deploy.sh "$TARGET_ENVIRONMENT"
```

### 🖆 Calling Deployment Workflow

```yaml
name: Application Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml

    with:
      environment: staging

    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

The deployment workflow receives its environment and token from the caller.

Environment-specific secrets and protection rules are evaluated through the environment referenced by the called job.

# 🗁 Cross-Repository Reusable Workflows

### 🖆 Calling Workflows from Another Repository

Reusable workflows can be shared across repositories.

Example:

```yaml
jobs:
  build:
    uses: organization/central-workflows/.github/workflows/node-build.yml@v1
```

The reference contains:

```text
OWNER/REPOSITORY/.github/workflows/FILE@REF
```

Where:

* `OWNER` is the repository owner.
* `REPOSITORY` is the reusable workflow repository.
* `.github/workflows/FILE` is the workflow path.
* `REF` is the branch, tag, or commit SHA.

### 🖆 Using a Version Tag

```yaml
jobs:
  build:
    uses: organization/central-workflows/.github/workflows/node-build.yml@v1
```

Version tags make reusable workflow references easier to manage.

### 🖆 Pinning to a Commit SHA

```yaml
jobs:
  build:
    uses: organization/central-workflows/.github/workflows/node-build.yml@a1b2c3d4e5f6789012345678901234567890abcd
```

Pinning to a full commit SHA provides a stronger guarantee that the workflow implementation will not change unexpectedly.

For production pipelines, immutable references are generally preferable.

### 🖆 Repository Access Requirements

For private or internal reusable workflow repositories:

* The caller must have permission to access the repository.
* Repository and organization policies must permit the workflow reference.
* The reusable workflow must exist at the specified reference.
* Required secrets must be passed appropriately.

# 🗁 Nested Reusable Workflows

### 🖆 What Are Nested Workflows?

A reusable workflow can call another reusable workflow.

This enables layered automation architecture.

Example:

```text
Main Workflow
│
├── Reusable CI Workflow
│   ├── Reusable Build Workflow
│   └── Reusable Test Workflow
│
└── Reusable Deployment Workflow
```

### 🖆 Calling Another Reusable Workflow

Inside a reusable workflow:

```yaml
name: Reusable CI

on:
  workflow_call:

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml

  test:
    needs: build
    uses: ./.github/workflows/reusable-test.yml
```

Nested reusable workflows have a maximum supported call depth of ten levels, counting the initial caller.

A workflow cannot directly or indirectly call itself.

### 🖆 Passing Secrets Through Nested Workflows

Secrets must be forwarded explicitly or inherited at each workflow boundary.

Example:

```yaml
jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml

    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

The called workflow must declare the secret in its `workflow_call` interface.

# 🗁 Permissions and Security

### 🖆 GITHUB_TOKEN Permissions

Reusable workflows can use `GITHUB_TOKEN`.

However, token permissions are controlled by the calling workflow and applicable repository or organization policies.

A called workflow cannot elevate the permissions granted by its caller.

Example:

```yaml
permissions:
  contents: read
```

A deployment workflow that requires additional permissions should request only those it needs, and the caller must permit them.

### 🖆 Least-Privilege Permissions

Example:

```yaml
name: Reusable Release

on:
  workflow_call:

permissions:
  contents: read

jobs:
  release:
    runs-on: ubuntu-latest

    permissions:
      contents: write

    steps:
      - name: Create Release
        run: echo "Release process"
```

The caller must allow the required permissions for the reusable workflow to operate.

### 🖆 Secure Reusable Workflow References

Follow these practices:

* Pin external reusable workflows to full commit SHAs.
* Review changes before updating workflow references.
* Limit secrets passed to reusable workflows.
* Avoid `secrets: inherit` when explicit passing is sufficient.
* Use minimal `GITHUB_TOKEN` permissions.
* Protect production environments.
* Restrict access to centralized workflow repositories.
* Audit changes to shared automation.

### 🖆 Untrusted Input Handling

Treat inputs from pull requests and other external sources as untrusted.

Avoid directly interpolating untrusted values into shell scripts.

Prefer passing expressions through environment variables and validating them before use.

# 🗁 Reusable Workflows vs Composite Actions

### 🖆 Key Differences

Reusable workflows and composite actions both support workflow reuse, but they operate at different levels.

| Feature | Reusable Workflows | Composite Actions |
|---|---|---|
| Reuse level | Entire workflow or job structure | Collection of steps |
| Location | `.github/workflows/` | Action repository or directory |
| Invocation | Job-level `uses` | Step-level `uses` |
| Can define jobs | Yes | No |
| Can define runners | Through jobs | No |
| Workflow triggers | `workflow_call` | Not applicable |
| Inputs and outputs | Yes | Yes |
| Secrets | Workflow-call interface | Passed through inputs or available contexts as permitted |

### 🖆 Reusable Workflow Example

```yaml
jobs:
  build:
    uses: organization/workflows/.github/workflows/build.yml@v1
```

### 🖆 Composite Action Example

```yaml
steps:
  - name: Build Application
    uses: organization/actions/build@v1
```

### 🖆 When to Use Each

Use reusable workflows when you need to share:

* Complete CI pipelines.
* Multiple jobs.
* Deployment processes.
* Security scanning workflows.
* Environment protection requirements.

Use composite actions when you need to share:

* Repeated shell commands.
* Setup procedures.
* Common build steps.
* Reusable sequences of workflow steps.

# 🗁 Troubleshooting Reusable Workflows

### 🖆 Workflow Cannot Be Called

Possible causes:

* Missing `workflow_call`.
* Incorrect workflow path.
* Invalid repository reference.
* Incorrect branch, tag, or commit SHA.
* Repository access restrictions.

Verify the workflow declaration and reference.

### 🖆 Input Not Available

Possible causes:

* Input is not declared.
* Incorrect input name.
* Incorrect type.
* Caller did not provide a required value.

Check the `workflow_call.inputs` declaration and caller's `with` block.

### 🖆 Secret Not Available

Possible causes:

* Secret is not declared.
* Caller did not pass the secret.
* Secret inheritance is not configured.
* Repository access restrictions.
* Secret is unavailable for the triggering event.

Verify secret declarations and forwarding.

### 🖆 Workflow Output Is Empty

Possible causes:

* Step output was not written to `$GITHUB_OUTPUT`.
* Step ID is incorrect.
* Job output references the wrong step.
* Workflow output references the wrong job.
* Caller does not wait for the reusable workflow job.

Check the output chain:

```text
Step Output
    ↓
Job Output
    ↓
Workflow Output
    ↓
needs.<job>.outputs.<name>
```

### 🖆 Permission Denied

Possible causes:

* Insufficient `GITHUB_TOKEN` permissions.
* Repository access restrictions.
* Organization workflow policies.
* Called workflow requests permissions not granted by the caller.

Review the effective token permissions and repository policies.

### 🖆 Environment Approval Does Not Appear

Possible causes:

* The called job does not reference the intended environment.
* The environment name is incorrect.
* Protection rules are not configured.
* The environment is not protected for the current deployment context.

Verify the environment configuration and job declaration.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Reusable Build Workflow

1. Create `reusable-build.yml`.
2. Add the `workflow_call` trigger.
3. Declare a Node.js version input.
4. Configure dependencies.
5. Build the application.
6. Upload the build artifact.
7. Call the reusable workflow from `ci.yml`.

### 🖆 Exercise: Workflow Inputs

1. Declare a string input.
2. Declare a boolean input.
3. Pass values from the caller.
4. Use them in the called workflow.
5. Test default and custom values.

### 🖆 Exercise: Workflow Secrets

1. Declare a deployment secret.
2. Pass it explicitly from the caller.
3. Access it in the reusable workflow.
4. Verify that it is not printed in logs.
5. Compare explicit passing with `secrets: inherit`.

### 🖆 Exercise: Workflow Outputs

1. Generate a build version.
2. Expose it as a step output.
3. Map it to a job output.
4. Map the job output to a workflow output.
5. Access it from the calling workflow.

### 🖆 Exercise: Centralized CI/CD

1. Create a dedicated workflow repository.
2. Create reusable build and test workflows.
3. Reference them from multiple application repositories.
4. Pin workflow references to a commit SHA.
5. Update the shared workflow.
6. Test the updated version across repositories.

### 🖆 Exercise: Reusable Deployment

1. Create a reusable deployment workflow.
2. Accept an environment input.
3. Declare a deployment secret.
4. Configure environment protection rules.
5. Call the workflow for staging.
6. Extend it to production with approval requirements.

# 🗁 Key Takeaways

* Reusable workflows allow one workflow to call another.
* `workflow_call` declares a reusable workflow.
* Reusable workflows are stored inside `.github/workflows/`.
* The `uses` property invokes reusable workflows at the job level.
* Inputs are declared under `on.workflow_call.inputs`.
* Secrets must be passed explicitly or inherited.
* Outputs allow reusable workflows to return values.
* Cross-repository workflows support centralized automation.
* Nested workflows support layered CI/CD architecture.
* `GITHUB_TOKEN` permissions cannot be elevated by a called workflow.
* Full commit SHA references improve supply-chain security.
* Reusable workflows operate at the workflow level, while composite actions operate at the step level.
* Centralized reusable workflows improve consistency and maintainability across repositories.
