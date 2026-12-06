# GitHub Actions Troubleshooting

GitHub Actions troubleshooting is the process of identifying, diagnosing, and resolving problems that prevent workflows, jobs, or steps from executing successfully.

A reliable troubleshooting approach examines workflow configuration, execution logs, permissions, dependencies, runner environments, and external services.

Understanding common failures helps developers maintain stable CI/CD pipelines and reduce deployment interruptions.

# 🗁 Troubleshooting Fundamentals

### 🖆 How GitHub Actions Executes Workflows

A GitHub Actions workflow consists of several execution layers:

```text
GitHub Event
    │
    ▼
Workflow Trigger
    │
    ▼
Workflow Evaluation
    │
    ▼
Job Scheduling
    │
    ▼
Runner Allocation
    │
    ▼
Step Execution
    │
    ▼
Workflow Result
```

A failure can occur at any stage.

### 🖆 Common Failure Categories

| Category | Typical Problem |
|---|---|
| Workflow configuration | Invalid YAML syntax |
| Trigger configuration | Workflow does not start |
| Job execution | Job is skipped or fails |
| Runner | Runner unavailable |
| Dependencies | Package installation fails |
| Authentication | Permission denied |
| Secrets | Secret is unavailable |
| Artifacts | Upload or download fails |
| Deployment | Application deployment fails |
| External services | API or registry unavailable |

### 🖆 Troubleshooting Strategy

Use a systematic process:

1. Identify the failed workflow run.
2. Determine whether the workflow started.
3. Identify the failed job.
4. Locate the failed step.
5. Read the complete error message.
6. Inspect relevant configuration.
7. Reproduce the failure when possible.
8. Apply a focused correction.
9. Run the workflow again.
10. Verify the final result.

# 🗁 Workflow Trigger Problems

### 🖆 Workflow Does Not Start

A workflow may not start even when code is pushed or a pull request is created.

Possible causes:

* Incorrect event name.
* Incorrect branch filter.
* Incorrect path filter.
* Workflow file stored in the wrong directory.
* Workflow syntax errors.
* Event-specific restrictions.
* Workflow disabled in repository settings.

Check the workflow location:

```text
.github/
└── workflows/
    └── ci.yml
```

A workflow must be stored in `.github/workflows/`.

### 🖆 Incorrect Branch Filters

Example:

```yaml
on:
  push:
    branches:
      - main
```

This workflow runs for pushes to `main`, not arbitrary branches.

To include multiple branches:

```yaml
on:
  push:
    branches:
      - main
      - develop
      - "release/**"
```

### 🖆 Path Filter Problems

A workflow can be restricted to specific file changes.

```yaml
on:
  push:
    paths:
      - "src/**"
      - "package.json"
```

Changes outside these paths may not trigger the workflow.

Negative patterns can also exclude files:

```yaml
on:
  push:
    paths:
      - "**"
      - "!docs/**"
```

Review include and exclude patterns carefully.

### 🖆 Pull Request Workflow Not Running

Check:

* Pull request event configuration.
* Target branch filters.
* Repository Actions settings.
* Fork contribution restrictions.
* Required workflow permissions.
* Whether the workflow file exists on the appropriate branch.

Forked pull requests may have restricted access to secrets and write permissions.

# 🗁 YAML Syntax Problems

### 🖆 Invalid YAML

GitHub Actions workflow files use YAML.

Incorrect indentation or malformed syntax can prevent workflow execution.

Incorrect:

```yaml
jobs:
build:
runs-on: ubuntu-latest
```

Correct:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

### 🖆 Incorrect Property Names

GitHub Actions uses specific property names.

Incorrect:

```yaml
jobs:
  build:
    runner: ubuntu-latest
```

Correct:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

Other frequently confused properties include:

* `uses`
* `run`
* `with`
* `needs`
* `if`
* `env`
* `permissions`
* `outputs`

### 🖆 Incorrect Expression Syntax

GitHub Actions expressions use:

```yaml
${{ expression }}
```

Example:

```yaml
- name: Display Branch
  run: echo "${{ github.ref_name }}"
```

A missing brace or incorrect context name can cause evaluation problems.

### 🖆 The `on` YAML Key

Some generic YAML parsers use YAML 1.1 behavior that interprets `on` as a boolean value.

This can make a valid GitHub Actions workflow appear invalid to an external YAML parser.

Use a YAML parser configured for YAML 1.2 or a GitHub Actions-aware validator.

# 🗁 Job Execution Problems

### 🖆 Job Is Skipped

A job may be skipped because:

* A dependency failed.
* A dependency was skipped.
* An `if` condition evaluated to false.
* A branch or event condition was not satisfied.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

If `build` fails, `deploy` normally does not run.

### 🖆 Understanding Job Dependencies

Use `needs` to define execution dependencies.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  deploy:
    needs:
      - build
      - test
    runs-on: ubuntu-latest
    steps:
      - run: ./deploy.sh
```

The deployment job requires both build and test jobs to succeed.

### 🖆 Running a Job After Failure

The `always()` status function allows a step or job to run regardless of the preceding result, subject to workflow cancellation and other execution constraints.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

      - name: Upload Test Reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-reports
          path: reports/
          if-no-files-found: ignore
```

This is useful for collecting diagnostic information after failures.

### 🖆 Continue After Step Failure

The `continue-on-error` property allows a workflow to continue when a particular step fails.

```yaml
- name: Optional Quality Check
  continue-on-error: true
  run: npm run optional-check
```

Use this only when the failure is genuinely non-blocking.

# 🗁 Runner Problems

### 🖆 Runner Unavailable

A job may remain queued because no suitable runner is available.

Possible causes:

* GitHub-hosted runner capacity.
* Organization concurrency limits.
* Self-hosted runner offline.
* Incorrect runner labels.
* Runner group access restrictions.

Check runner configuration:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

For a self-hosted runner:

```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, x64]
```

The runner must have all specified labels.

### 🖆 Self-Hosted Runner Offline

Verify the runner machine:

* Is powered on.
* Has network connectivity.
* Has the runner service running.
* Has sufficient disk space.
* Has sufficient memory.
* Can communicate with GitHub.

On Linux, inspect the runner service using its configured service manager.

For example:

```bash
sudo systemctl status actions.runner
```

The actual service name depends on the runner installation.

### 🖆 Disk Space Problems

Builds involving Docker images, dependencies, or large artifacts can consume substantial disk space.

Check available space:

```bash
df -h
```

Check directory usage:

```bash
du -sh *
```

Inspect Docker storage:

```bash
docker system df
```

Remove only unnecessary data.

```bash
docker image prune -f
```

Avoid aggressive cleanup commands that could remove resources required by other running jobs.

### 🖆 Runner Environment Differences

A workflow that succeeds locally may fail on a runner because of:

* Different operating system.
* Different runtime version.
* Missing system packages.
* Different environment variables.
* File permission differences.
* Case-sensitive filesystem behavior.

Specify required tool versions and dependencies explicitly.

# 🗁 Dependency Installation Problems

### 🖆 Node.js Installation Failure

A common issue is using an unsupported or unexpected Node.js version.

Example:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
```

Check the installed version:

```yaml
- name: Verify Node.js
  run: |
    node --version
    npm --version
```

### 🖆 npm Install Failure

For projects using npm and a committed lockfile, prefer:

```yaml
- name: Install Dependencies
  run: npm ci
```

Common causes of failure:

* Missing lockfile.
* Lockfile out of sync with `package.json`.
* Invalid package registry configuration.
* Private package authentication failure.
* Network interruption.
* Unsupported runtime version.

### 🖆 Python Dependency Problems

Use a controlled Python version:

```yaml
- name: Setup Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.12"

- name: Install Dependencies
  run: |
    python -m pip install --upgrade pip
    pip install -r requirements.txt
```

### 🖆 Dependency Cache Problems

A stale or incompatible cache may cause installation issues.

For npm:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

The action uses the package manager's lockfile to help determine the cache key.

When debugging a suspected cache issue, temporarily disable caching and compare the result.

# 🗁 Authentication and Permission Problems

### 🖆 Permission Denied

Common causes include:

* Insufficient `GITHUB_TOKEN` permissions.
* Missing repository access.
* Incorrect SSH key.
* Invalid cloud identity.
* Missing registry credentials.
* Organization policy restrictions.

Inspect the workflow permissions:

```yaml
permissions:
  contents: read
  packages: write
```

Grant only the permissions required by the workflow.

### 🖆 GITHUB_TOKEN Permission Problems

A workflow may need additional permissions to publish packages, create releases, or modify repository resources.

Example:

```yaml
permissions:
  contents: write
  packages: write
```

The effective permissions are also constrained by repository and organization policies.

### 🖆 SSH Authentication Failure

Common SSH errors:

```text
Permission denied (publickey).
```

Check:

* Correct private key.
* Correct SSH username.
* Correct server hostname.
* Correct server-side public key.
* SSH key file permissions.
* Server-side authorized keys configuration.

Inspect SSH connectivity:

```bash
ssh -v user@example.com
```

Use verbose output carefully and do not expose private key material in logs.

### 🖆 GitHub Container Registry Authentication

Example:

```yaml
permissions:
  contents: read
  packages: write

steps:
  - name: Login to GHCR
    uses: docker/login-action@v3
    with:
      registry: ghcr.io
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
```

Verify package access policies and the workflow token's effective permissions.

# 🗁 Secrets Problems

### 🖆 Secret Is Empty

A secret may be unavailable because:

* It has not been configured.
* Its name is incorrect.
* It belongs to another repository or environment.
* The job does not reference the intended environment.
* The triggering event restricts secret access.
* The secret was not passed to a reusable workflow.

Example:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: ./deploy.sh
```

### 🖆 Environment Secret Not Available

Environment secrets are available to jobs that reference the corresponding GitHub Environment.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
```

Verify that the environment name matches the configured environment.

### 🖆 Fork Pull Request Secret Restrictions

Workflows triggered by pull requests from forks generally do not receive repository secrets, except for the restricted `GITHUB_TOKEN` access permitted by GitHub.

Do not work around these restrictions by exposing privileged credentials to untrusted pull request code.

### 🖆 Debugging Secret Availability

Check whether a secret exists without printing its value.

```yaml
- name: Check Deployment Secret
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
  run: |
    if [ -z "$DEPLOY_TOKEN" ]; then
      echo "Deployment secret is unavailable"
      exit 1
    fi

    echo "Deployment secret is configured"
```

Never print secret values in workflow logs.

# 🗁 Artifact Problems

### 🖆 Artifact Not Found

A download step may fail because:

* Artifact upload failed.
* Artifact name is incorrect.
* The producing job did not execute.
* The download occurs in a different workflow run.
* The artifact has expired or been deleted.
* The required workflow run is not accessible.

Example upload:

```yaml
- name: Upload Build
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: dist/
```

Example download:

```yaml
- name: Download Build
  uses: actions/download-artifact@v4
  with:
    name: application-build
    path: dist/
```

The names must match.

### 🖆 Artifact Directory Is Empty

Verify that the build command generated the expected output.

```yaml
- name: Build Application
  run: npm run build

- name: Inspect Build Output
  run: |
    pwd
    ls -la
    ls -la dist/
```

If the output directory is missing, investigate the build configuration.

### 🖆 Artifact Path Problems

Use explicit artifact paths:

```yaml
- name: Upload Build
  uses: actions/upload-artifact@v4
  with:
    name: frontend-build
    path: |
      dist/
      !dist/**/*.map
```

Confirm that the paths are relative to the runner's current workspace when appropriate.

# 🗁 Matrix Build Problems

### 🖆 Matrix Job Failure

A matrix strategy executes multiple job configurations.

```yaml
strategy:
  matrix:
    node-version: [20, 22, 24]
```

A failure in one configuration can affect the overall workflow result.

Inspect the failed matrix combination to identify version-specific problems.

### 🖆 fail-fast Behavior

By default, a matrix strategy can cancel queued or running matrix jobs after a failure.

Disable this behavior when you want all combinations to finish:

```yaml
strategy:
  fail-fast: false
  matrix:
    node-version: [20, 22, 24]
```

This is useful when gathering compatibility information across multiple runtime versions.

### 🖆 Matrix Include and Exclude Problems

Example:

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]
    node: [22, 24]
    exclude:
      - os: windows-latest
        node: 24
```

Check whether `include` and `exclude` rules produce the expected combinations.

# 🗁 Reusable Workflow Problems

### 🖆 Reusable Workflow Not Found

Verify the referenced path:

```yaml
jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
```

For another repository:

```yaml
jobs:
  build:
    uses: organization/workflows/.github/workflows/build.yml@v1
```

Check:

* Repository name.
* Workflow filename.
* Branch, tag, or commit reference.
* Repository access.
* `workflow_call` declaration.

### 🖆 Required Input Missing

A reusable workflow may require an input that the caller does not provide.

Caller:

```yaml
jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
```

Reusable workflow:

```yaml
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
```

Input names and types must match.

### 🖆 Secret Forwarding Problems

Secrets must be passed or inherited according to the reusable workflow's interface.

```yaml
jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

For nested reusable workflows, verify forwarding at each workflow boundary.

### 🖆 Output Is Empty

Check the output mapping at every level.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.release.outputs.version }}

    steps:
      - name: Generate Version
        id: release
        run: echo "version=1.0.0" >> "$GITHUB_OUTPUT"
```

The caller can then access:

```yaml
${{ needs.build.outputs.version }}
```

For reusable workflows, the step output must be mapped to a job output and then to a workflow-call output.

# 🗁 Deployment Problems

### 🖆 Deployment Job Fails

Common causes:

* Incorrect deployment credentials.
* Network connectivity failure.
* Invalid deployment command.
* Missing target directory.
* Application build missing.
* Incorrect environment configuration.
* Insufficient infrastructure permissions.

Inspect the failed deployment command and the target environment.

### 🖆 Application Is Not Available

A deployment can succeed at the command level while the application remains unavailable.

Check:

```bash
systemctl status application
```

Inspect service logs:

```bash
journalctl -u application -n 100 --no-pager
```

Check listening ports:

```bash
ss -tulpn
```

Test the application:

```bash
curl -I http://localhost:3000
```

### 🖆 Kubernetes Deployment Failure

Inspect deployment status:

```bash
kubectl get deployments -n production
```

Inspect pods:

```bash
kubectl get pods -n production
```

Inspect pod details:

```bash
kubectl describe pod <pod-name> -n production
```

Inspect logs:

```bash
kubectl logs <pod-name> -n production
```

Inspect rollout status:

```bash
kubectl rollout status deployment/application -n production
```

Common Kubernetes causes include:

* Image pull failure.
* Invalid configuration.
* Insufficient resources.
* Failed readiness probes.
* Failed liveness probes.
* Incorrect service configuration.

### 🖆 Deployment Rollback Failure

A rollback can fail when:

* The previous revision is unavailable.
* The deployment resource has changed.
* Required permissions are missing.
* A database migration is incompatible.
* The target environment is unhealthy.

Always verify the application after rollback.

# 🗁 Workflow Debugging Techniques

### 🖆 Enable Step-Level Debug Logging

GitHub Actions supports additional diagnostic logging.

Repository or organization secrets can be configured:

```text
ACTIONS_STEP_DEBUG=true
ACTIONS_RUNNER_DEBUG=true
```

These settings enable additional runner and step diagnostic information.

Use them when normal workflow logs do not provide enough information.

### 🖆 Enable Shell Debugging

For shell scripts:

```yaml
- name: Debug Script
  shell: bash
  run: |
    set -x

    echo "Starting deployment"

    pwd
    whoami
    printenv | sort
```

Avoid printing environment variables indiscriminately because they may contain sensitive values.

Prefer inspecting only specific non-sensitive variables.

### 🖆 Add Diagnostic Commands

Useful commands include:

```bash
pwd
whoami
uname -a
df -h
free -h
git status
git rev-parse HEAD
```

For Node.js projects:

```bash
node --version
npm --version
npm config get registry
```

For Docker:

```bash
docker version
docker info
docker images
docker ps -a
```

For Kubernetes:

```bash
kubectl version
kubectl get nodes
kubectl get pods -A
```

### 🖆 Inspect Workflow Contexts

Useful GitHub Actions contexts include:

| Context | Purpose |
|---|---|
| `github` | Repository and event information |
| `env` | Environment variables |
| `vars` | Configuration variables |
| `secrets` | Secret values |
| `runner` | Runner information |
| `job` | Current job information |
| `steps` | Step outputs and results |
| `needs` | Dependency job outputs and results |
| `matrix` | Matrix configuration |
| `strategy` | Matrix strategy information |

Example:

```yaml
- name: Display Execution Information
  run: |
    echo "Repository: $GITHUB_REPOSITORY"
    echo "Branch: $GITHUB_REF_NAME"
    echo "Actor: $GITHUB_ACTOR"
    echo "Runner OS: $RUNNER_OS"
```

# 🗁 Workflow Validation Tools

### 🖆 GitHub Actions Workflow Validator

Use validation tools before committing workflow changes.

Useful tools include:

* GitHub Actions workflow editor.
* GitHub Actions documentation.
* YAML language servers.
* Actionlint.
* ShellCheck.
* Local workflow execution tools.

### 🖆 Actionlint

Actionlint is a static checker for GitHub Actions workflow files.

Install it on supported systems using the project's official installation instructions.

Run:

```bash
actionlint
```

Validate a particular workflow:

```bash
actionlint .github/workflows/ci.yml
```

It can detect issues involving:

* Workflow syntax.
* Invalid properties.
* Expression errors.
* Context usage.
* Common configuration mistakes.

### 🖆 ShellCheck

ShellCheck analyzes shell scripts for common mistakes.

Example:

```bash
shellcheck scripts/deploy.sh
```

It is especially useful for validating shell commands embedded in CI/CD pipelines.

### 🖆 Local Workflow Testing

Tools such as `act` can execute many GitHub Actions workflows locally using Docker.

Example:

```bash
act push
```

Local execution is useful for fast feedback, but it may not perfectly reproduce GitHub-hosted runners, event payloads, permissions, or all GitHub-specific services.

# 🗁 Common Error Reference

### 🖆 Error: Process Completed with Exit Code 1

Meaning:

A command returned a non-zero exit status.

Possible causes:

* Failed tests.
* Build errors.
* Invalid shell commands.
* Missing files.
* Application runtime errors.

Troubleshooting:

Inspect the command immediately before the failure and reproduce it locally when possible.

### 🖆 Error: Permission Denied

Meaning:

The process lacks the required access.

Possible causes:

* File permission problem.
* Missing repository permissions.
* Incorrect SSH credentials.
* Restricted deployment identity.

Troubleshooting:

Inspect file permissions and the effective identity permissions.

### 🖆 Error: Resource Not Accessible by Integration

Meaning:

The GitHub token or GitHub App installation lacks permission to access a resource.

Troubleshooting:

Review token permissions, repository access, and organization policies.

### 🖆 Error: No Space Left on Device

Meaning:

The runner filesystem is full.

Troubleshooting:

Inspect disk usage, remove unnecessary build outputs, and optimize caching and Docker image cleanup.

### 🖆 Error: Artifact Not Found

Meaning:

The requested artifact is unavailable to the download step.

Troubleshooting:

Check the upload result, artifact name, workflow run, and artifact retention.

### 🖆 Error: Resource Not Accessible by Personal Access Token

Meaning:

The supplied token lacks the required resource access or permissions.

Troubleshooting:

Review token scope, organization authorization, repository access, and token expiration.

# 🗁 Practical Exercises

### 🖆 Exercise: Diagnose a Failed Workflow

1. Create a workflow with a build job.
2. Introduce an invalid build command.
3. Run the workflow.
4. Locate the failed job.
5. Inspect the failed step.
6. Correct the command.
7. Run the workflow again.

### 🖆 Exercise: Debug Environment Variables

1. Create a workflow with environment variables.
2. Display selected non-sensitive values.
3. Add a repository variable.
4. Add an environment-specific variable.
5. Compare their availability.
6. Avoid printing secret values.

### 🖆 Exercise: Fix Permission Problems

1. Create a workflow that publishes a package.
2. Start with insufficient permissions.
3. Inspect the error.
4. Add the required token permission.
5. Run the workflow again.
6. Verify package publication.

### 🖆 Exercise: Troubleshoot Artifacts

1. Build a sample application.
2. Upload the build artifact.
3. Create a dependent deployment job.
4. Download the artifact.
5. Introduce an incorrect artifact name.
6. Diagnose and fix the failure.

### 🖆 Exercise: Troubleshoot Docker

1. Create a Docker build workflow.
2. Introduce an invalid Dockerfile instruction.
3. Run the workflow.
4. Inspect the build logs.
5. Correct the Dockerfile.
6. Build and publish the image.

### 🖆 Exercise: Troubleshoot Deployment

1. Create an SSH deployment workflow.
2. Configure a test server.
3. Introduce an incorrect deployment path.
4. Inspect the failed command.
5. Correct the path.
6. Verify the application.
7. Add an HTTP health check.

# 🗁 Key Takeaways

* Troubleshoot GitHub Actions systematically, starting with the workflow run and failed step.
* Validate YAML syntax, event triggers, and expression usage.
* Inspect job dependencies and conditional execution.
* Check runner availability, labels, disk space, and installed tools.
* Verify dependency versions and package manager configuration.
* Review `GITHUB_TOKEN` permissions and external authentication.
* Never print secret values during debugging.
* Verify artifact names, paths, and availability.
* Inspect reusable workflow inputs, secrets, and outputs.
* Diagnose deployment failures on both the runner and target infrastructure.
* Use Actionlint and ShellCheck to catch configuration and shell errors.
* Enable diagnostic logging when ordinary logs are insufficient.
* Reproduce failures with controlled tests.
* Validate the final workflow result after applying a correction.
