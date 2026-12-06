# GitHub Actions

GitHub Actions is an automation and CI/CD platform integrated into GitHub. It allows developers to automate software development workflows directly inside their repositories.

With GitHub Actions, teams can automatically build, test, package, scan, and deploy applications whenever specific repository events occur.

It supports continuous integration, continuous delivery, continuous deployment, scheduled automation, repository maintenance, and custom development workflows.

# 🗁 What Is GitHub Actions?

### 🖆 Definition

GitHub Actions is a workflow automation service that executes predefined jobs in response to events.

A workflow is defined using YAML files stored inside the repository.

The default workflow directory is:

```text
.github/
└── workflows/
    ├── ci.yml
    ├── deploy.yml
    └── security.yml
```

GitHub automatically detects workflow files stored in `.github/workflows/`.

### 🖆 Why Use GitHub Actions?

GitHub Actions provides several advantages:

* Automated application builds.
* Automated testing.
* Continuous integration.
* Continuous deployment.
* Dependency management.
* Security scanning.
* Release automation.
* Scheduled maintenance.
* Repository automation.
* Integration with external services.

### 🖆 GitHub Actions Use Cases

| Use Case | Example |
|---|---|
| CI | Run tests on every pull request |
| CD | Deploy after merging into `main` |
| Security | Scan dependencies for vulnerabilities |
| Release | Publish a package when a tag is created |
| Automation | Close stale issues |
| Maintenance | Update dependencies automatically |
| Documentation | Build and publish documentation |

# 🗁 GitHub Actions Architecture

### 🖆 Core Components

GitHub Actions consists of several important components.

| Component | Description |
|---|---|
| Workflow | Complete automation definition |
| Event | Activity that triggers a workflow |
| Job | Group of steps executed together |
| Step | Individual task inside a job |
| Action | Reusable automation component |
| Runner | Machine that executes jobs |
| Artifact | File produced or shared by workflows |
| Secret | Encrypted sensitive value |
| Environment | Deployment target with protection rules |

### 🖆 Execution Architecture

```mermaid
flowchart TD
    A["GitHub Repository Event"] --> B["Workflow Trigger"]
    B --> C["Workflow YAML"]
    C --> D["Job Scheduling"]
    D --> E["Runner"]
    E --> F["Execute Steps"]
    F --> G["Run Actions and Commands"]
    G --> H["Generate Results"]
    H --> I["Workflow Status"]
```

### 🖆 Example Workflow Execution

Consider a Node.js application.

When a developer pushes code:

1. GitHub detects the push event.
2. The matching workflow is triggered.
3. GitHub schedules the workflow job.
4. A runner is assigned.
5. The repository is checked out.
6. Node.js is configured.
7. Dependencies are installed.
8. Tests are executed.
9. GitHub reports the workflow result.

# 🗁 GitHub Actions Workflow Files

### 🖆 Workflow Directory

GitHub Actions workflows must be stored in:

```text
.github/workflows/
```

Example repository structure:

```text
my-application/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deployment.yml
│       └── security.yml
├── src/
├── tests/
├── package.json
└── README.md
```

### 🖆 Workflow File Format

GitHub Actions uses YAML for workflow definitions.

Example:

```yaml
name: My First Workflow

on:
  push:
    branches:
      - main

jobs:
  hello:
    runs-on: ubuntu-latest

    steps:
      - name: Print Message
        run: echo "Hello from GitHub Actions!"
```

This workflow runs whenever code is pushed to the `main` branch.

### 🖆 Workflow Naming

The `name` property defines the workflow's display name.

```yaml
name: Application CI
```

If omitted, GitHub uses the workflow filename as its display name.

### 🖆 Multiple Workflows

A repository can contain multiple independent workflows.

Example:

```text
.github/workflows/
├── frontend-ci.yml
├── backend-ci.yml
├── docker-build.yml
├── security-scan.yml
└── production-deploy.yml
```

Each workflow can have different events, permissions, jobs, and execution environments.

# 🗁 GitHub Actions and CI/CD

### 🖆 Continuous Integration

Continuous Integration automatically validates changes whenever developers contribute code.

Typical activities include:

* Checking out source code.
* Installing dependencies.
* Running linters.
* Running unit tests.
* Running integration tests.
* Building the application.

### 🖆 Continuous Delivery

Continuous Delivery ensures that validated software is ready for deployment.

A pipeline may automatically build and package the application while requiring approval before production deployment.

### 🖆 Continuous Deployment

Continuous Deployment automatically releases validated changes to production when all required pipeline conditions are satisfied.

### 🖆 Complete CI/CD Workflow

```mermaid
flowchart TD
    A["Developer Push"] --> B["GitHub Actions"]
    B --> C["Install Dependencies"]
    C --> D["Lint and Test"]
    D --> E["Build Application"]
    E --> F["Security Scan"]
    F --> G["Package Artifact"]
    G --> H["Deploy to Staging"]
    H --> I["Validation"]
    I --> J["Production Deployment"]
```

# 🗁 Getting Started

### 🖆 Requirements

Before using GitHub Actions, prepare:

* A GitHub account.
* A GitHub repository.
* Git installed locally.
* Basic Git knowledge.
* A supported development project.
* Basic YAML knowledge.

### 🖆 Create a Repository

Create a new repository on GitHub or use an existing project.

Example:

```bash
mkdir github-actions-demo

cd github-actions-demo

git init
```

Create a simple application file:

```bash
echo "Hello GitHub Actions" > app.txt
```

Commit the project:

```bash
git add .

git commit -m "Initial commit"
```

Connect the remote repository:

```bash
git remote add origin https://github.com/USERNAME/github-actions-demo.git
```

Push the initial commit:

```bash
git branch -M main

git push -u origin main
```

Replace `USERNAME` with your GitHub username.

### 🖆 Create Your First Workflow

Create the workflow directory:

```bash
mkdir -p .github/workflows
```

Create:

```text
.github/workflows/hello.yml
```

Add the following configuration:

```yaml
name: Hello GitHub Actions

on:
  push:
    branches:
      - main

jobs:
  hello:
    runs-on: ubuntu-latest

    steps:
      - name: Display Message
        run: echo "Hello GitHub Actions!"

      - name: Display Current Directory
        run: pwd

      - name: Display Files
        run: ls -la
```

Commit and push:

```bash
git add .

git commit -m "Add GitHub Actions workflow"

git push
```

### 🖆 View Workflow Execution

1. Open your GitHub repository.
2. Select the **Actions** tab.
3. Find the workflow named `Hello GitHub Actions`.
4. Open the latest workflow run.
5. Select the `hello` job.
6. Inspect each step's output.

A successful workflow displays a completed status.

# 🗁 GitHub Actions Advantages

### 🖆 Native GitHub Integration

GitHub Actions works directly with:

* GitHub repositories.
* Pull requests.
* Issues.
* Releases.
* Packages.
* Environments.
* Repository permissions.

This reduces the need for a separate CI/CD integration for many projects.

### 🖆 Reusable Automation

Actions allow developers to reuse automation logic instead of writing the same commands repeatedly.

### 🖆 Multiple Operating Systems

Workflows can execute on supported environments such as:

* Ubuntu.
* Windows.
* macOS.

This makes cross-platform testing possible.

### 🖆 Marketplace Integration

GitHub Marketplace provides reusable actions for:

* Docker builds.
* Cloud deployments.
* Testing.
* Code quality.
* Security scanning.
* Notifications.
* Package publishing.

### 🖆 Custom Automation

Developers can create their own actions using JavaScript, Docker containers, or composite action definitions.

# 🗁 GitHub Actions Best Practices

### 🖆 Organize Workflows

Use separate workflow files for logically different automation tasks.

For example:

```text
.github/workflows/
├── ci.yml
├── security.yml
├── docker.yml
└── deploy.yml
```

### 🖆 Use Meaningful Names

Give workflows, jobs, and steps descriptive names.

### 🖆 Keep Permissions Restricted

Grant only the permissions required by each workflow.

### 🖆 Store Sensitive Values Securely

Use GitHub Secrets or an appropriate external secrets manager.

Never hardcode credentials inside workflow files.

### 🖆 Pin Third-Party Actions

Prefer verified full commit SHAs for third-party actions to prevent unexpected changes in the executed action code.

### 🖆 Use Dependency Caching

Cache package dependencies when appropriate to reduce installation time.

### 🖆 Separate Environments

Maintain distinct development, staging, and production deployment environments.

### 🖆 Monitor Workflow Results

Review failed jobs, execution logs, and security alerts regularly.

# 🗁 Learning Roadmap

The following sections cover GitHub Actions progressively:

```text
06-github-actions/
│
├── README.md
├── 01-basics.md
├── 02-workflows.md
├── 03-events.md
├── 04-jobs.md
├── 05-steps.md
├── 06-actions.md
├── 07-runners.md
├── 08-secrets.md
├── 09-environments.md
├── 10-artifacts.md
├── 11-matrices.md
├── 12-reusable-workflows.md
├── 13-deployment.md
└── 14-troubleshooting.md
```

### 🖆 Recommended Learning Order

1. Learn GitHub Actions fundamentals.
2. Understand workflow syntax and structure.
3. Explore workflow events and triggers.
4. Understand jobs and dependencies.
5. Learn steps and execution commands.
6. Use existing and custom actions.
7. Understand runners and execution environments.
8. Manage secrets securely.
9. Configure deployment environments.
10. Store and transfer workflow artifacts.
11. Implement matrix builds.
12. Create reusable workflows.
13. Automate application deployments.
14. Troubleshoot workflow failures.

# 🗁 Practical Exercises

### 🖆 Exercise: First Workflow

1. Create a GitHub repository.
2. Create `.github/workflows/hello.yml`.
3. Configure a push event.
4. Add a job using `ubuntu-latest`.
5. Execute three shell commands.
6. Push the workflow.
7. Inspect the execution logs.

### 🖆 Exercise: Node.js CI Workflow

1. Create a simple Node.js application.
2. Add a `package.json` file.
3. Add a test script.
4. Create a GitHub Actions workflow.
5. Configure the Node.js runtime.
6. Install dependencies.
7. Run automated tests.
8. Verify the workflow result.

### 🖆 Exercise: Multiple Workflows

1. Create a `ci.yml` workflow.
2. Create a separate `security.yml` workflow.
3. Configure different triggers.
4. Run both workflows.
5. Inspect their independent execution histories.

### 🖆 Exercise: Cross-Platform Testing

1. Create a workflow with Ubuntu, Windows, and macOS runners.
2. Run a simple command on each operating system.
3. Compare execution results.
4. Identify operating-system-specific differences.

# 🗁 Key Takeaways

* GitHub Actions is GitHub's integrated workflow automation and CI/CD platform.
* Workflows are defined using YAML files.
* Workflow files are stored in `.github/workflows/`.
* Events trigger workflow execution.
* Jobs contain steps and execute on runners.
* Steps execute shell commands or reusable actions.
* GitHub Actions supports CI, continuous delivery, and continuous deployment.
* Secrets and permissions must be managed carefully.
* Multiple workflows can automate different parts of a project.
* Understanding workflow structure is the foundation for advanced GitHub Actions automation.
