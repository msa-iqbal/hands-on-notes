# GitHub Actions Runners

GitHub Actions runners are the execution environments responsible for running workflow jobs.

When a workflow is triggered, GitHub schedules its jobs on available runners. A runner receives a job, prepares the execution environment, executes its steps, and reports the results.

Runners are a fundamental part of CI/CD infrastructure because they determine where and how automation tasks execute.

# 🗁 Runner Fundamentals

### 🖆 What Is a Runner?

A runner is a machine or execution environment that runs GitHub Actions jobs.

A runner can provide:

* Operating system environments.
* Programming language runtimes.
* Development tools.
* Shell interpreters.
* Network connectivity.
* Container execution capabilities.
* CPU and memory resources.

Example:

```yaml
name: Runner Example

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display Operating System
        run: uname -a

      - name: Display Working Directory
        run: pwd
```

The `runs-on` property specifies the runner environment.

### 🖆 Runner Responsibilities

A runner performs several operations:

1. Receives an assigned job.
2. Prepares the execution environment.
3. Executes workflow steps.
4. Collects logs and execution results.
5. Uploads requested artifacts.
6. Reports job completion.

### 🖆 Runner Architecture

```mermaid
flowchart TD
    A["GitHub Workflow"] --> B["Job Scheduler"]
    B --> C["Runner Selection"]
    C --> D["Runner Environment"]
    D --> E["Execute Step 1"]
    E --> F["Execute Step 2"]
    F --> G["Execute Step 3"]
    G --> H["Upload Results"]
    H --> I["Report Job Status"]
```

The runner executes the job assigned by GitHub.

# 🗁 Types of Runners

GitHub Actions supports two major runner management models.

### 🖆 GitHub-Hosted Runners

GitHub-hosted runners are managed by GitHub.

GitHub provisions a fresh runner environment for each job and handles its lifecycle.

Example:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build Application
        run: echo "Running on GitHub-hosted runner"
```

Common GitHub-hosted runner labels include:

| Label | Environment |
|---|---|
| `ubuntu-latest` | Latest supported Ubuntu image |
| `ubuntu-24.04` | Ubuntu 24.04 |
| `ubuntu-22.04` | Ubuntu 22.04 |
| `windows-latest` | Latest supported Windows image |
| `windows-2025` | Windows Server 2025 image |
| `windows-2022` | Windows Server 2022 image |
| `macos-latest` | Latest supported macOS image |
| `macos-15` | macOS 15 image |

Available labels and image versions can change. Check GitHub's runner image documentation when selecting a specific environment.

### 🖆 GitHub-Hosted Runner Characteristics

* Managed infrastructure.
* Automatic provisioning.
* Fresh environment for each job.
* Preinstalled development tools.
* Integrated workflow logging.
* No machine maintenance by repository owners.

GitHub-hosted runners are convenient for most standard CI/CD workflows.

### 🖆 Self-Hosted Runners

Self-hosted runners are machines managed by the organization or repository owner.

They can run on:

* Physical servers.
* Virtual machines.
* Cloud instances.
* On-premises infrastructure.
* Private data centers.
* Container-based infrastructure.

Example:

```yaml
jobs:
  build:
    runs-on: self-hosted

    steps:
      - name: Display Runner Information
        run: |
          hostname
          uname -a
```

The organization is responsible for provisioning, configuring, updating, and maintaining the runner infrastructure.

### 🖆 Self-Hosted Runner Characteristics

* Infrastructure ownership.
* Custom operating systems.
* Custom installed software.
* Access to private networks.
* Configurable hardware resources.
* Control over the execution environment.
* Responsibility for security and maintenance.

### 🖆 Hosted vs Self-Hosted Runners

| Feature | GitHub-Hosted | Self-Hosted |
|---|---|---|
| Infrastructure | GitHub-managed | User-managed |
| Provisioning | Automatic | Manual or automated |
| Maintenance | GitHub | Organization |
| Customization | Image-dependent | Extensive |
| Private network access | Limited by configuration | Directly configurable |
| Hardware control | Available machine choices | User-controlled |
| Isolation | Fresh environment per job | Depends on configuration |
| Maintenance overhead | Low | Higher |

# 🗁 Selecting Runners

### 🖆 runs-on Property

The `runs-on` property identifies the runner or runner group assigned to a job.

Example:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run Tests
        run: npm test
```

Each job specifies its own runner requirements.

### 🖆 Operating System Selection

A workflow can use different operating systems for different jobs.

```yaml
name: Cross Platform Testing

on:
  push:

jobs:
  linux:
    runs-on: ubuntu-latest

    steps:
      - name: Linux Information
        run: uname -a

  windows:
    runs-on: windows-latest

    steps:
      - name: Windows Information
        run: systeminfo

  macos:
    runs-on: macos-latest

    steps:
      - name: macOS Information
        run: sw_vers
```

These jobs can execute independently.

### 🖆 Specific Runner Versions

Using a specific image version provides more predictable environments.

```yaml
jobs:
  test:
    runs-on: ubuntu-24.04

    steps:
      - name: Display OS Version
        run: cat /etc/os-release
```

The `-latest` label follows GitHub's latest supported image for that operating system family and can change over time.

For reproducible builds, use an explicitly versioned image when practical.

### 🖆 Multiple Operating Systems

Use a matrix when the same job must execute across multiple environments.

```yaml
jobs:
  test:
    strategy:
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest

    runs-on: ${{ matrix.os }}

    steps:
      - name: Display Platform
        run: echo "Testing on ${{ matrix.os }}"
```

This creates a separate job execution for each matrix value.

# 🗁 Runner Labels

### 🖆 What Are Runner Labels?

Labels identify the capabilities and characteristics of a runner.

GitHub-hosted runners use labels such as:

```yaml
runs-on: ubuntu-latest
```

Self-hosted runners can have custom labels.

Example:

```yaml
runs-on:
  - self-hosted
  - linux
  - x64
  - docker
```

The runner must match all specified labels.

### 🖆 Custom Labels

Suppose an organization has a runner with these labels:

```text
self-hosted
linux
x64
docker
production-tools
```

A workflow can target that runner:

```yaml
jobs:
  deploy:
    runs-on:
      - self-hosted
      - linux
      - x64
      - production-tools

    steps:
      - name: Deploy Application
        run: ./deploy.sh
```

The scheduler selects an available runner matching all requested labels.

### 🖆 Runner Groups

Runner groups allow organizations to organize and control access to self-hosted runners.

They are useful for:

* Separating production and development infrastructure.
* Restricting access to sensitive runners.
* Sharing runners across selected repositories.
* Managing enterprise execution environments.

Example:

```yaml
jobs:
  deploy:
    runs-on:
      group: production-runners
      labels: linux
```

The runner group must be available to the repository or organization using the workflow.

# 🗁 Managing Self-Hosted Runners

### 🖆 Runner Installation

A self-hosted runner must be registered with a repository, organization, or enterprise.

General installation process:

1. Open repository or organization settings.
2. Navigate to Actions.
3. Open the Runners section.
4. Select Add runner.
5. Choose the operating system and architecture.
6. Download the runner package.
7. Configure the runner.
8. Start the runner service.

GitHub provides platform-specific installation instructions and registration commands.

### 🖆 Linux Runner Installation

A simplified Linux setup example:

```bash
mkdir actions-runner
cd actions-runner
```

Download the runner package using the URL provided by GitHub.

Extract it:

```bash
tar xzf actions-runner-linux-x64-*.tar.gz
```

Configure the runner using the registration command provided by the GitHub interface:

```bash
./config.sh
```

Start it interactively:

```bash
./run.sh
```

The actual configuration process requires a valid registration token and the appropriate repository, organization, or enterprise URL.

### 🖆 Runner Configuration

The configuration process typically requests:

* GitHub repository or organization URL.
* Registration token.
* Runner name.
* Runner group.
* Runner labels.
* Work directory.
* Optional service configuration.

A runner name should be meaningful and easy to identify.

Example:

```text
linux-build-runner-01
```

### 🖆 Running as a Service

On Linux, the runner can be configured as a system service.

```bash
sudo ./svc.sh install
sudo ./svc.sh start
```

Check service status:

```bash
sudo ./svc.sh status
```

Stop the service:

```bash
sudo ./svc.sh stop
```

Service management behavior depends on the operating system and runner installation.

### 🖆 Runner Directory Structure

A typical self-hosted runner installation contains:

```text
actions-runner/
├── bin/
├── config.sh
├── run.sh
├── svc.sh
├── externals/
├── _diag/
└── _work/
```

Important directories:

| Directory | Purpose |
|---|---|
| `bin/` | Runner executable components |
| `externals/` | External runner dependencies |
| `_diag/` | Diagnostic and runner logs |
| `_work/` | Workflow job workspaces |

The exact contents can vary between runner versions.

# 🗁 Runner Execution Environment

### 🖆 Workspace Directory

The runner provides a workspace for executing workflow jobs.

Within a workflow, GitHub exposes:

```yaml
steps:
  - name: Display Workspace
    run: |
      echo "$GITHUB_WORKSPACE"
      pwd
```

After checkout, repository files are normally available in the workspace.

### 🖆 Temporary Directory

The runner provides a temporary directory through:

```yaml
steps:
  - name: Display Temporary Directory
    run: echo "$RUNNER_TEMP"
```

Temporary files can be stored there during job execution.

### 🖆 Runner Information

The `runner` context exposes information about the current runner.

```yaml
steps:
  - name: Runner Details
    run: |
      echo "OS: ${{ runner.os }}"
      echo "Architecture: ${{ runner.arch }}"
      echo "Name: ${{ runner.name }}"
      echo "Temporary: ${{ runner.temp }}"
      echo "Workspace: ${{ runner.workspace }}"
```

Common properties include:

| Property | Description |
|---|---|
| `runner.os` | Runner operating system |
| `runner.arch` | Runner architecture |
| `runner.name` | Runner name |
| `runner.temp` | Temporary directory |
| `runner.workspace` | Workspace directory |

### 🖆 Environment Isolation

GitHub-hosted runners generally provide a fresh runner environment for each job.

This means:

* Installed packages should not be assumed to persist between jobs.
* Environment variables do not automatically transfer between jobs.
* Files generated in one job are not automatically available in another.
* Artifacts or other storage mechanisms are required to transfer files.

Self-hosted runners may retain software, files, and machine state between jobs. This introduces additional cleanup and isolation responsibilities.

# 🗁 Runner Resources

### 🖆 CPU and Memory

Runner resources influence build and test performance.

Common resource-intensive workloads include:

* Large frontend builds.
* Container image compilation.
* Integration testing.
* Parallel test execution.
* Database testing.
* Infrastructure provisioning.

Choose a runner size that matches workload requirements.

### 🖆 Disk Space

Build processes can consume substantial disk space through:

* Dependency caches.
* Container images.
* Build outputs.
* Temporary files.
* Test reports.

Check available disk space:

```yaml
steps:
  - name: Check Disk Usage
    run: df -h
```

For container-based workloads:

```yaml
steps:
  - name: Docker Disk Usage
    run: docker system df
```

### 🖆 Network Connectivity

Runners may require access to:

* GitHub services.
* Package registries.
* Container registries.
* Cloud providers.
* Private deployment servers.
* External APIs.

Self-hosted runners must be configured with appropriate DNS, routing, firewall, and proxy settings.

### 🖆 Larger Runners

GitHub offers larger runner configurations for supported plans and organizational environments.

These can provide:

* More CPU resources.
* More memory.
* Additional storage.
* Specialized hardware options.
* Larger build capacity.

Availability and pricing depend on the account and runner configuration.

# 🗁 Runner Security

### 🖆 Self-Hosted Runner Risks

Self-hosted runners require careful security management.

Potential risks include:

* Malicious workflow execution.
* Untrusted pull request code.
* Persistent filesystem contamination.
* Compromised runner credentials.
* Unauthorized private network access.
* Exposure of deployment secrets.

A self-hosted runner should not automatically be treated as a trusted environment simply because it belongs to an organization.

### 🖆 Pull Request Isolation

Workflows triggered by pull requests from forks can execute contributor-controlled code.

Avoid exposing privileged self-hosted runners to untrusted pull request workflows.

Use GitHub-hosted runners for untrusted validation workloads where appropriate.

Separate privileged deployment runners from general-purpose CI runners.

### 🖆 Runner Permissions

Use restricted repository and organization access.

Recommended practices:

* Register runners only where necessary.
* Restrict runner group access.
* Avoid unnecessary administrative privileges.
* Use dedicated service accounts.
* Limit network access.
* Rotate credentials.
* Monitor runner activity.

### 🖆 Ephemeral Runners

An ephemeral runner is designed to process one job and then be removed or replaced.

This reduces the persistence of potentially malicious files and execution state.

Ephemeral runners are particularly useful for sensitive self-hosted infrastructure.

They can be implemented using automated provisioning and runner-management solutions.

### 🖆 Runner Cleanup

Self-hosted environments should remove unnecessary state between jobs.

Cleanup may include:

```bash
docker system prune -af
```

However, cleanup commands should be designed carefully so they do not remove resources needed by other concurrent jobs.

The stronger approach is to provision disposable runner environments rather than relying exclusively on cleanup scripts.

# 🗁 Scaling Self-Hosted Runners

### 🖆 Why Runner Scaling Matters

As workflow activity increases, a small number of runners can become a bottleneck.

Scaling improves:

* Job throughput.
* Build concurrency.
* Deployment capacity.
* Queue response time.
* Resource utilization.

### 🖆 Static Runner Pools

A static runner pool contains a fixed number of machines.

Example:

```text
Runner Pool
├── runner-01
├── runner-02
├── runner-03
└── runner-04
```

Advantages:

* Simple architecture.
* Predictable capacity.
* Easy initial deployment.

Disadvantages:

* Idle infrastructure costs.
* Limited elasticity.
* Manual capacity planning.

### 🖆 Autoscaling Runners

Autoscaling dynamically provisions or removes runners based on workload demand.

Example architecture:

```mermaid
flowchart TD
    A["GitHub Job Queue"] --> B["Runner Controller"]
    B --> C{"Available Capacity?"}
    C -->|Yes| D["Assign Existing Runner"]
    C -->|No| E["Provision New Runner"]
    E --> F["Register Runner"]
    F --> G["Execute Job"]
    D --> G
    G --> H["Remove Ephemeral Runner"]
```

GitHub supports several approaches to self-hosted runner autoscaling.

For Kubernetes-based environments, Actions Runner Controller (ARC) can manage runner scale sets.

### 🖆 Actions Runner Controller

Actions Runner Controller is a Kubernetes-based solution for managing self-hosted GitHub Actions runners.

It provides:

* Runner scale sets.
* Dynamic runner provisioning.
* Kubernetes-based orchestration.
* Configurable runner capacity.
* Integration with GitHub Actions.

ARC is useful when an organization already operates Kubernetes infrastructure.

Official documentation:

<https://docs.github.com/en/actions/concepts/runners/actions-runner-controller>

# 🗁 Runner Monitoring and Troubleshooting

### 🖆 Monitoring Runner Status

GitHub provides runner status information through repository, organization, or enterprise settings.

Typical states include:

| Status | Meaning |
|---|---|
| Idle | Available to accept a job |
| Active | Executing a job |
| Offline | Not connected to GitHub |
| Busy | Currently processing a job |

The exact interface and status labels depend on the runner configuration.

### 🖆 Runner Diagnostic Logs

Self-hosted runners store diagnostic information in the `_diag` directory.

Inspect the directory:

```bash
ls -lah _diag/
```

These logs help investigate:

* Registration errors.
* Network failures.
* Runner service problems.
* Job assignment issues.
* Execution failures.

### 🖆 Runner Offline

Possible causes:

* Runner service stopped.
* Machine shutdown.
* Network connectivity failure.
* DNS resolution failure.
* Firewall restrictions.
* Expired or invalid configuration.

Check the runner service:

```bash
sudo ./svc.sh status
```

Inspect network connectivity and runner logs.

### 🖆 Job Stuck in Queue

Possible causes:

* No available matching runner.
* Incorrect runner labels.
* Runner group restrictions.
* All matching runners are busy.
* Runner registration problems.

Verify that an available runner matches every requested label and has permission to access the repository.

### 🖆 Job Execution Failure

Possible causes:

* Missing software dependencies.
* Incorrect shell configuration.
* Insufficient permissions.
* Disk exhaustion.
* Network restrictions.
* Operating system incompatibility.

Inspect the failing workflow step and compare the runner environment with the application's requirements.

### 🖆 Disk Space Exhaustion

Check:

```bash
df -h
```

For Docker:

```bash
docker system df
```

Remove unnecessary files or provision additional storage.

### 🖆 Service and Process Problems

Inspect running processes:

```bash
ps aux
```

Inspect service logs:

```bash
journalctl -u actions.runner* --no-pager
```

The exact service unit name depends on the runner installation.

# 🗁 Complete Runner Workflow Examples

### 🖆 Cross-Platform CI

```yaml
name: Cross Platform CI

on:
  push:
    branches:
      - main

  pull_request:

permissions:
  contents: read

jobs:
  test:
    name: Test on Multiple Platforms

    strategy:
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest

    runs-on: ${{ matrix.os }}

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test
```

This workflow executes the same tests across three operating systems.

### 🖆 Self-Hosted Deployment Runner

```yaml
name: Self Hosted Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    name: Deploy Application

    runs-on:
      - self-hosted
      - linux
      - x64
      - deployment

    environment: production

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Display Runner
        run: |
          hostname
          uname -a

      - name: Deploy Application
        run: |
          ./scripts/deploy.sh
```

The deployment runner must be registered with the specified labels and authorized to access the production environment.

The deployment script and its credentials must be configured securely.

# 🗁 Runner Best Practices

### 🖆 Choose the Appropriate Runner

Use GitHub-hosted runners for standard build and test workloads.

Use self-hosted runners when custom infrastructure, private network access, or specialized hardware is required.

### 🖆 Prefer Versioned Runner Images

Avoid depending unnecessarily on changing `-latest` environments for highly reproducible builds.

Use explicit image versions when appropriate and update them through a controlled process.

### 🖆 Separate CI and Deployment Runners

Build and test workloads should not automatically share privileged deployment infrastructure.

Use separate runner groups or isolated environments for sensitive operations.

### 🖆 Use Ephemeral Infrastructure

Disposable runner environments reduce persistent contamination and simplify cleanup.

### 🖆 Monitor Runner Capacity

Track:

* Runner availability.
* Job queue duration.
* Execution time.
* CPU usage.
* Memory consumption.
* Disk utilization.
* Network connectivity.

### 🖆 Maintain Runner Software

Regularly update:

* Runner software.
* Operating system packages.
* Security patches.
* Container runtimes.
* Development tools.

### 🖆 Restrict Runner Access

Use runner groups and repository access restrictions to prevent unauthorized workflows from using sensitive infrastructure.

# 🗁 Practical Exercises

### 🖆 Exercise: GitHub-Hosted Runner

1. Create a workflow using `ubuntu-latest`.
2. Display operating system information.
3. Display runner architecture.
4. Inspect workspace and temporary directories.
5. Run a simple application build.

### 🖆 Exercise: Cross-Platform Testing

1. Configure Ubuntu, Windows, and macOS jobs.
2. Use a matrix strategy.
3. Install the required runtime.
4. Execute automated tests.
5. Compare the results.

### 🖆 Exercise: Self-Hosted Runner

1. Provision a Linux virtual machine.
2. Register a self-hosted runner.
3. Configure custom labels.
4. Install required build tools.
5. Execute a workflow using that runner.
6. Inspect runner diagnostic logs.

### 🖆 Exercise: Runner Security

1. Create a dedicated runner group.
2. Restrict access to selected repositories.
3. Separate build and deployment runners.
4. Review workflow permissions.
5. Test runner access restrictions.

### 🖆 Exercise: Runner Monitoring

1. Inspect runner status.
2. Check CPU and memory utilization.
3. Monitor disk space.
4. Inspect service logs.
5. Investigate an intentionally stopped runner.

### 🖆 Exercise: Ephemeral Runners

1. Study disposable runner architecture.
2. Configure an isolated runner environment.
3. Execute a single job.
4. Remove the runner after execution.
5. Verify that execution state does not persist.

# 🗁 Key Takeaways

* Runners execute GitHub Actions jobs.
* GitHub-hosted runners are managed by GitHub.
* Self-hosted runners are managed by organizations or repository owners.
* `runs-on` selects the runner environment.
* Runner labels identify available capabilities.
* Runner groups control access to self-hosted infrastructure.
* Each job receives its own runner assignment.
* GitHub-hosted jobs generally use fresh environments.
* Self-hosted runners require additional security and maintenance.
* Ephemeral runners reduce persistent execution state.
* Actions Runner Controller manages Kubernetes-based runner scale sets.
* Monitoring runner capacity helps prevent job queue bottlenecks.
* Runner isolation and least-privilege access are essential for secure CI/CD infrastructure.
