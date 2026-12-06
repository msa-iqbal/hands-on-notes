# CI/CD Environment

CI/CD (Continuous Integration and Continuous Delivery or Continuous Deployment) is a software engineering practice that automates the process of integrating code changes, running tests, building artifacts, and delivering or deploying applications.

A CI/CD environment provides the tools, infrastructure, configuration, credentials, and execution processes required to automate software development and release workflows.

CI/CD helps development teams improve software quality, reduce manual deployment work, detect problems earlier, and deliver changes more frequently.

# 🗁 CI/CD Fundamentals

CI/CD consists of several related practices.

| Practice | Description |
|---|---|
| Continuous Integration (CI) | Frequently integrates code changes into a shared repository and validates them automatically |
| Continuous Delivery (CD) | Keeps software in a deployable state and prepares releases for deployment |
| Continuous Deployment (CD) | Automatically deploys qualifying changes to production without a separate manual release approval |

The difference between Continuous Delivery and Continuous Deployment is the final production release step.

* Continuous Delivery usually requires an explicit approval or release decision before production deployment.
* Continuous Deployment automatically releases qualifying changes to production after all required checks pass.

# 🗁 CI/CD Pipeline Overview

A CI/CD pipeline is an automated sequence of stages that validates, builds, packages, and delivers software.

Typical stages include:

| Stage | Responsibility |
|---|---|
| Source | Detect code changes in a repository |
| Build | Compile or package the application |
| Test | Execute automated tests |
| Quality | Analyze code quality and enforce standards |
| Security | Scan dependencies, source code, and artifacts |
| Package | Generate deployable artifacts or container images |
| Publish | Upload artifacts to a registry or repository |
| Deploy | Release the application to an environment |
| Verify | Check application health and deployment results |
| Monitor | Observe application performance and failures |

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["Source Control"]
    B --> C["CI Pipeline"]
    C --> D["Build"]
    D --> E["Automated Tests"]
    E --> F["Code Quality and Security"]
    F --> G["Package Artifact"]
    G --> H["Publish Artifact"]
    H --> I["Deployment Approval or Policy"]
    I --> J["Deploy Application"]
    J --> K["Health Checks"]
    K --> L["Monitoring"]
```

A pipeline may stop immediately when a required stage fails.

# 🗁 CI/CD Architecture

A typical CI/CD architecture includes source control, pipeline orchestration, execution agents, artifact storage, deployment infrastructure, and monitoring systems.

```mermaid
flowchart TD
    A["Developer"] --> B["Git Repository"]
    B --> C["CI/CD Platform"]
    C --> D["Pipeline Runner"]
    D --> E["Build and Test"]
    E --> F["Security and Quality Checks"]
    F --> G["Artifact Registry"]
    G --> H["Deployment Pipeline"]
    H --> I["Development Environment"]
    H --> J["Staging Environment"]
    H --> K["Production Environment"]
    I --> L["Monitoring"]
    J --> L
    K --> L
```

| Component | Responsibility |
|---|---|
| Source Repository | Stores application source code and configuration |
| CI/CD Platform | Coordinates pipeline execution |
| Pipeline Runner | Executes pipeline jobs |
| Build Environment | Compiles and packages applications |
| Test Environment | Runs automated tests |
| Artifact Repository | Stores build outputs |
| Container Registry | Stores container images |
| Deployment System | Releases applications to target environments |
| Secret Manager | Provides sensitive configuration securely |
| Monitoring System | Observes application and infrastructure health |

# 🗁 Popular CI/CD Platforms

Several platforms provide CI/CD capabilities.

| Platform | Description |
|---|---|
| GitHub Actions | Automation integrated with GitHub repositories |
| GitLab CI/CD | Integrated CI/CD platform provided by GitLab |
| Jenkins | Extensible, self-hosted automation server |
| Azure Pipelines | CI/CD service in Azure DevOps |
| Bitbucket Pipelines | CI/CD integrated with Bitbucket |
| CircleCI | Cloud-based and self-hosted CI/CD platform |
| Buildkite | CI/CD platform using agent-based execution |
| TeamCity | CI/CD server developed by JetBrains |
| AWS CodePipeline | AWS service for release workflow orchestration |
| Google Cloud Build | Build and deployment automation on Google Cloud |

Official documentation:

* GitHub Actions: <https://docs.github.com/en/actions>
* GitLab CI/CD: <https://docs.gitlab.com/ci/>
* Jenkins: <https://www.jenkins.io/doc/>
* Azure Pipelines: <https://learn.microsoft.com/en-us/azure/devops/pipelines/>
* Bitbucket Pipelines: <https://support.atlassian.com/bitbucket-cloud/docs/get-started-with-bitbucket-pipelines/>
* CircleCI: <https://circleci.com/docs/>
* Buildkite: <https://buildkite.com/docs>
* TeamCity: <https://www.jetbrains.com/help/teamcity/>
* AWS CodePipeline: <https://docs.aws.amazon.com/codepipeline/>
* Google Cloud Build: <https://cloud.google.com/build/docs>

# 🗁 CI/CD Environment Components

A complete CI/CD environment usually contains the following components.

### 🖆 Source Control

Source control manages application code, configuration, and collaboration.

Common tools:

* Git
* GitHub
* GitLab
* Bitbucket
* Azure Repos

Typical operations:

```bash
git clone https://github.com/example/my-project.git

cd my-project

git checkout -b feature/new-feature

git add .

git commit -m "Add new feature"

git push -u origin feature/new-feature
```

Source control events can trigger pipeline executions.

### 🖆 Pipeline Configuration

Pipeline configuration defines automated jobs, stages, conditions, dependencies, and execution rules.

Common configuration files:

| Platform | Configuration File |
|---|---|
| GitHub Actions | `.github/workflows/*.yml` |
| GitLab CI/CD | `.gitlab-ci.yml` |
| Jenkins | `Jenkinsfile` |
| Azure Pipelines | `azure-pipelines.yml` |
| Bitbucket Pipelines | `bitbucket-pipelines.yml` |
| CircleCI | `.circleci/config.yml` |
| Buildkite | `.buildkite/pipeline.yml` |

These files define how the CI/CD platform executes the workflow.

### 🖆 Pipeline Runner

A runner or agent executes pipeline jobs.

Examples:

* GitHub-hosted runners
* GitHub self-hosted runners
* GitLab runners
* Jenkins agents
* Azure Pipelines agents
* CircleCI runners

A runner may execute jobs using:

* Virtual machines
* Containers
* Kubernetes pods
* Dedicated physical machines
* Managed cloud execution environments

### 🖆 Artifact Repository

Artifact repositories store generated software packages and build outputs.

Examples:

* GitHub Packages
* GitLab Package Registry
* JFrog Artifactory
* Sonatype Nexus Repository
* AWS CodeArtifact
* Azure Artifacts

### 🖆 Container Registry

Container registries store and distribute container images.

Examples:

* Docker Hub
* GitHub Container Registry
* GitLab Container Registry
* Amazon Elastic Container Registry
* Google Artifact Registry
* Azure Container Registry

### 🖆 Deployment Infrastructure

Deployment infrastructure runs the application after a successful pipeline.

Examples:

* Linux servers
* Virtual machines
* Docker hosts
* Kubernetes clusters
* Cloud application platforms
* Serverless environments

# 🗁 CI/CD Environment Variables

Environment variables provide configuration to pipeline jobs and application processes.

Common variables:

| Variable | Description |
|---|---|
| `CI` | Indicates execution in a CI environment when supported |
| `CI_COMMIT_SHA` | Commit identifier in supported CI systems |
| `CI_COMMIT_BRANCH` | Branch name in supported CI systems |
| `CI_PIPELINE_ID` | Pipeline identifier |
| `CI_JOB_ID` | Job identifier |
| `GITHUB_SHA` | Commit SHA in GitHub Actions |
| `GITHUB_REF` | Git reference that triggered a GitHub Actions workflow |
| `GITHUB_REPOSITORY` | Repository identifier in GitHub Actions |
| `GITHUB_RUN_ID` | Workflow run identifier |
| `BUILD_BUILDID` | Build identifier in Azure Pipelines |
| `BUILD_SOURCEBRANCH` | Source branch reference in Azure Pipelines |
| `BUILD_SOURCESDIRECTORY` | Source checkout directory in Azure Pipelines |
| `WORKSPACE` | Common Jenkins workspace variable |
| `JENKINS_URL` | Jenkins server URL when provided |

Variable names and availability depend on the CI/CD platform.

Display CI-related variables on Linux:

```bash
env | grep -E '^(CI|GITHUB|GITLAB|BUILD|JENKINS)'
```

Display CI-related variables in PowerShell:

```powershell
Get-ChildItem Env: |
    Where-Object {
        $_.Name -match '^(CI|GITHUB|GITLAB|BUILD|JENKINS)'
    }
```

Define an environment variable in Bash:

```bash
export APP_ENV=staging
```

Define an environment variable in PowerShell:

```powershell
$env:APP_ENV = "staging"
```

Use environment variables for non-sensitive configuration. Store passwords, API tokens, signing keys, and deployment credentials in the CI/CD platform's secret-management facility.

# 🗁 GitHub Actions Environment

GitHub Actions automates workflows directly from GitHub repositories.

Workflow files are stored in:

```text
.github/
└── workflows/
    ├── ci.yml
    ├── test.yml
    └── deploy.yml
```

Example workflow:

```yaml
name: CI Pipeline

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
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

Important GitHub Actions concepts:

| Concept | Description |
|---|---|
| Workflow | Automated process defined in a YAML file |
| Event | Activity that triggers a workflow |
| Job | Group of steps executed on a runner |
| Step | Individual action or command |
| Runner | Environment that executes jobs |
| Action | Reusable unit of workflow automation |
| Artifact | File or package retained from a workflow |
| Secret | Sensitive value stored securely |
| Variable | Configuration value available to workflows |
| Environment | Deployment target with environment-specific protection and configuration |

Useful GitHub Actions commands and contexts:

```yaml
steps:
  - name: Display commit information
    run: |
      echo "Repository: $GITHUB_REPOSITORY"
      echo "Commit: $GITHUB_SHA"
      echo "Reference: $GITHUB_REF"
```

Use the platform's built-in environment variables and contexts instead of hardcoding repository metadata.

# 🗁 GitLab CI/CD Environment

GitLab CI/CD uses `.gitlab-ci.yml` to define pipelines.

Example:

```yaml
stages:
  - install
  - test
  - build

variables:
  NODE_ENV: test

install:
  stage: install
  image: node:22
  script:
    - npm ci

test:
  stage: test
  image: node:22
  script:
    - npm test

build:
  stage: build
  image: node:22
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 7 days
```

Important GitLab CI/CD concepts:

| Concept | Description |
|---|---|
| Pipeline | Collection of jobs executed for a commit or event |
| Stage | Logical grouping of pipeline jobs |
| Job | Unit of work executed by a runner |
| Runner | Agent that executes jobs |
| Artifact | Output retained and passed between jobs |
| Cache | Reusable data intended to accelerate subsequent jobs |
| Variable | Configuration available to jobs |
| Environment | Deployment target such as staging or production |
| Rules | Conditions controlling job execution |
| Include | Reuses external or shared CI configuration |

Inspect GitLab Runner:

```bash
gitlab-runner --version
```

Check runner status on supported Linux installations:

```bash
sudo gitlab-runner status
```

Validate pipeline YAML using GitLab's CI Lint interface or API.

# 🗁 Jenkins Environment

Jenkins is an automation server that supports CI/CD through pipelines and plugins.

A common project structure:

```text
my-project/
├── src/
├── tests/
├── Dockerfile
├── Jenkinsfile
└── README.md
```

Example `Jenkinsfile`:

```groovy
pipeline {
    agent any

    environment {
        APP_ENV = 'test'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }
    }
}
```

Important Jenkins concepts:

| Concept | Description |
|---|---|
| Controller | Coordinates Jenkins operations |
| Agent | Executes pipeline tasks |
| Node | Machine or execution environment |
| Executor | Slot that runs a build |
| Pipeline | Automated delivery workflow |
| Jenkinsfile | Pipeline definition |
| Plugin | Extends Jenkins functionality |
| Credential | Securely stored authentication information |
| Workspace | Directory used by a job |

Common Jenkins commands:

```bash
java -version
```

Check Jenkins service status on Linux:

```bash
sudo systemctl status jenkins
```

Restart Jenkins:

```bash
sudo systemctl restart jenkins
```

View Jenkins logs:

```bash
sudo journalctl -u jenkins -f
```

Jenkins installation and service management depend on the operating system and deployment method.

# 🗁 Azure Pipelines Environment

Azure Pipelines provides CI/CD capabilities through Azure DevOps.

Pipeline configuration commonly uses:

```text
azure-pipelines.yml
```

Example:

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: "22.x"
    displayName: "Install Node.js"

  - script: npm ci
    displayName: "Install dependencies"

  - script: npm test
    displayName: "Run tests"

  - script: npm run build
    displayName: "Build application"
```

Important Azure Pipelines concepts:

| Concept | Description |
|---|---|
| Pipeline | Automated workflow |
| Stage | Major pipeline phase |
| Job | Execution unit within a stage |
| Step | Task or script |
| Agent | Machine that executes jobs |
| Task | Reusable pipeline operation |
| Artifact | Published pipeline output |
| Variable Group | Shared pipeline configuration |
| Service Connection | Authenticated connection to an external service |
| Environment | Deployment target with optional approvals and checks |

# 🗁 Build and Test Automation

CI pipelines should validate application changes before deployment.

Common build and test commands:

### 🖆 Node.js

```bash
npm ci
npm run lint
npm test
npm run build
```

### 🖆 Python

```bash
python -m pip install -r requirements.txt
python -m pytest
python -m compileall .
```

### 🖆 Java with Maven

```bash
./mvnw clean verify
```

On Windows:

```powershell
.\mvnw.cmd clean verify
```

### 🖆 Java with Gradle

```bash
./gradlew clean build
```

On Windows:

```powershell
.\gradlew.bat clean build
```

### 🖆 PHP

```bash
composer install --no-interaction
vendor/bin/phpunit
```

### 🖆 Go

```bash
go mod download
go test ./...
go build ./...
```

The exact commands depend on the project's package manager, testing framework, and build configuration.

# 🗁 Docker-Based CI/CD

Docker provides a consistent environment for building and testing applications.

Example workflow:

```mermaid
flowchart TD
    A["Source Code"] --> B["CI Runner"]
    B --> C["Build Docker Image"]
    C --> D["Run Automated Tests"]
    D --> E{"Tests Passed?"}
    E -->|No| F["Fail Pipeline"]
    E -->|Yes| G["Tag Image"]
    G --> H["Push to Container Registry"]
    H --> I["Deployment Pipeline"]
    I --> J["Run Container"]
```

Build an image:

```bash
docker build -t my-app:1.0.0 .
```

Run tests inside a container:

```bash
docker run --rm my-app:1.0.0 npm test
```

Tag an image for a registry:

```bash
docker tag my-app:1.0.0 \
    registry.example.com/team/my-app:1.0.0
```

Push the image:

```bash
docker push registry.example.com/team/my-app:1.0.0
```

Pull the image on the deployment host:

```bash
docker pull registry.example.com/team/my-app:1.0.0
```

Run the application:

```bash
docker run -d \
    --name my-app \
    --restart unless-stopped \
    -p 8080:8080 \
    registry.example.com/team/my-app:1.0.0
```

Use immutable image tags, such as release versions or commit identifiers, to identify exactly which image is deployed.

# 🗁 CI/CD Secrets Management

CI/CD pipelines frequently require credentials to access external systems.

Examples:

* Cloud provider credentials
* Container registry authentication
* Deployment SSH keys
* Database credentials
* API tokens
* Signing keys
* Package registry tokens

Common secret-management options:

| Platform | Secret Management |
|---|---|
| GitHub Actions | Repository, environment, and organization secrets |
| GitLab CI/CD | CI/CD variables with protected and masked settings |
| Jenkins | Credentials store |
| Azure Pipelines | Secret variables and variable groups |
| CircleCI | Project and context environment variables |
| AWS | Secrets Manager and Systems Manager Parameter Store |
| Google Cloud | Secret Manager |
| HashiCorp Vault | Centralized secret management |

Example GitHub Actions secret usage:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: |
          ./deploy.sh
```

Important practices:

* Never commit secrets to source control.
* Never print secret values in pipeline logs.
* Use short-lived credentials where possible.
* Restrict secrets to trusted branches and environments.
* Limit permissions to the minimum required.
* Rotate credentials periodically.
* Prefer workload identity federation or OIDC where supported.
* Avoid exposing secrets to untrusted pull-request workflows.
* Review third-party actions and plugins before granting access to secrets.

# 🗁 CI/CD Deployment Environments

Applications commonly move through multiple environments.

| Environment | Purpose |
|---|---|
| Development | Active development and integration |
| Testing | Automated and manual testing |
| Staging | Production-like validation |
| Pre-production | Final release verification where used |
| Production | Live application environment |

A typical promotion process:

```mermaid
flowchart LR
    A["Development"] --> B["Testing"]
    B --> C["Staging"]
    C --> D["Production"]
```

Environment-specific configuration may include:

* API endpoints
* Database connection details
* Feature flags
* Logging configuration
* Resource limits
* Authentication settings
* External service configuration

Use the same validated build artifact when promoting an application across environments whenever practical. Rebuilding separately for each environment can introduce differences between the tested and deployed artifacts.

# 🗁 Deployment Strategies

Different deployment strategies help control release risk and application availability.

### 🖆 Rolling Deployment

Gradually replaces application instances with a new version.

```mermaid
flowchart TD
    A["Old Version Running"] --> B["Replace First Instance"]
    B --> C["Replace Next Instances"]
    C --> D["Replace Remaining Instances"]
    D --> E["New Version Fully Deployed"]
```

Useful when the infrastructure supports multiple application instances.

### 🖆 Blue-Green Deployment

Maintains two production-like environments and switches traffic between them.

```mermaid
flowchart TD
    A["Load Balancer"] --> B["Blue Environment"]
    A -. "After Switch" .-> C["Green Environment"]
    B --> D["Current Version"]
    C --> E["New Version"]
```

Useful when a quick traffic switch and rollback capability are required.

### 🖆 Canary Deployment

Releases a new version to a limited percentage of users before wider deployment.

```mermaid
flowchart TD
    A["New Release"] --> B["Small User Group"]
    B --> C["Monitor Metrics"]
    C --> D{"Healthy?"}
    D -->|Yes| E["Increase Traffic"]
    D -->|No| F["Rollback"]
    E --> G["Full Deployment"]
```

Useful for observing real-world behavior while limiting initial exposure.

### 🖆 Recreate Deployment

Stops the existing version and starts the new version.

```mermaid
flowchart TD
    A["Stop Old Version"] --> B["Start New Version"]
    B --> C["Verify Application"]
```

This approach is simple but may cause downtime.

# 🗁 CI/CD Quality and Security Checks

CI/CD pipelines should include quality and security controls.

Common checks:

| Check | Purpose |
|---|---|
| Unit Tests | Validate individual components |
| Integration Tests | Validate interactions between components |
| End-to-End Tests | Validate complete user workflows |
| Linting | Identify code quality issues |
| Formatting | Enforce consistent code style |
| Static Application Security Testing (SAST) | Analyze source code for security weaknesses |
| Software Composition Analysis (SCA) | Identify vulnerable dependencies |
| Secret Scanning | Detect exposed credentials |
| Container Image Scanning | Identify image vulnerabilities |
| Infrastructure as Code Scanning | Detect insecure infrastructure configuration |
| License Checks | Identify dependency license compliance issues |

Common tools:

| Category | Tools |
|---|---|
| Code Quality | SonarQube, ESLint, Ruff |
| Unit Testing | Jest, Vitest, pytest, JUnit |
| SAST | Semgrep, CodeQL, SonarQube |
| Dependency Scanning | Dependabot, Renovate, Trivy |
| Container Scanning | Trivy, Grype |
| Secret Detection | Gitleaks, TruffleHog |
| Infrastructure Scanning | Checkov, tfsec |
| Dynamic Security Testing | OWASP ZAP |

Security tools should be configured according to the project's language, infrastructure, and threat model.

# 🗁 CI/CD Caching

Caching can reduce pipeline execution time by reusing dependencies and build data.

Common cache targets:

* npm and pnpm package caches
* pip download cache
* Maven dependency cache
* Gradle dependency cache
* Docker build cache
* Compiler caches
* Test tool caches

Example GitHub Actions cache configuration for npm:

```yaml
steps:
  - uses: actions/checkout@v4

  - uses: actions/setup-node@v4
    with:
      node-version: "22"
      cache: npm

  - run: npm ci
```

Example Docker BuildKit cache:

```bash
docker buildx build \
    --cache-from=type=gha \
    --cache-to=type=gha,mode=max \
    -t my-app:latest \
    .
```

Cache keys should account for relevant dependency lockfiles and build configuration. Avoid reusing caches across incompatible environments.

# 🗁 CI/CD Artifacts

Artifacts are generated files retained by a pipeline.

Examples:

* Compiled application binaries
* Frontend build directories
* Test reports
* Coverage reports
* Container image metadata
* Deployment packages
* Software bills of materials (SBOMs)

Example GitHub Actions artifact upload:

```yaml
steps:
  - name: Build application
    run: npm run build

  - name: Upload build artifact
    uses: actions/upload-artifact@v4
    with:
      name: frontend-build
      path: dist/
      retention-days: 7
```

Example GitHub Actions artifact download:

```yaml
steps:
  - name: Download build artifact
    uses: actions/download-artifact@v4
    with:
      name: frontend-build
      path: dist/
```

Artifact retention policies should reflect release requirements, storage costs, and compliance needs.

# 🗁 CI/CD Notifications

Notifications communicate pipeline results to development and operations teams.

Common notification channels:

* Email
* Slack
* Microsoft Teams
* Discord
* Webhooks
* Issue trackers
* Deployment dashboards

Useful notification events:

| Event | Notification |
|---|---|
| Build Failed | Inform developers about build errors |
| Tests Failed | Report failing tests |
| Deployment Started | Announce release activity |
| Deployment Completed | Confirm deployment completion |
| Deployment Failed | Alert responsible teams |
| Security Finding | Notify security or development teams |

Notifications should provide useful context, such as repository, branch, commit, pipeline link, environment, and failure summary. They should not expose secrets or sensitive logs.

# 🗁 CI/CD Monitoring and Observability

Monitoring helps teams understand pipeline performance and deployment health.

Useful pipeline metrics:

| Metric | Description |
|---|---|
| Pipeline Duration | Total time required for pipeline execution |
| Build Duration | Time required to build the application |
| Test Duration | Time spent running automated tests |
| Success Rate | Percentage of successful pipeline executions |
| Failure Rate | Percentage of failed pipeline executions |
| Deployment Frequency | How often deployments occur |
| Change Lead Time | Time from code change to production |
| Change Failure Rate | Percentage of deployments causing failures |
| Mean Time to Restore (MTTR) | Average time required to restore service after failure |

These measurements can support the DORA metrics framework.

Common monitoring tools:

* Prometheus
* Grafana
* Datadog
* New Relic
* OpenTelemetry
* ELK Stack
* Cloud provider monitoring services

Monitor both the CI/CD platform and the deployed application. A successful pipeline does not guarantee that the application is healthy in production.

# 🗁 CI/CD Best Practices

* Keep pipeline configuration version-controlled.
* Use small, independent pipeline jobs.
* Automate build and test processes.
* Run tests before deployment.
* Use dependency lockfiles.
* Prefer reproducible builds.
* Pin third-party pipeline actions and plugins to reviewed versions or immutable references.
* Apply least-privilege permissions to pipeline jobs.
* Store credentials in secure secret-management systems.
* Protect production deployment environments.
* Require approvals where business or operational policies demand them.
* Use immutable artifacts across deployment stages.
* Scan source code, dependencies, and container images.
* Maintain clear pipeline logs.
* Use caching carefully.
* Set artifact retention policies.
* Monitor deployment health.
* Maintain rollback procedures.
* Test recovery and rollback processes.
* Avoid deploying unverified code directly to production.
* Document environment-specific configuration.
* Regularly review pipeline dependencies and permissions.

# 🗁 CI/CD Troubleshooting

### 🖆 Pipeline Does Not Start

**Possible causes:**

* Incorrect event configuration.
* Branch does not match the configured filter.
* Workflow file is stored in the wrong directory.
* Repository or project permissions are insufficient.
* Pipeline is disabled or restricted by platform settings.

Check:

* Workflow configuration.
* Trigger rules.
* Repository settings.
* Branch protection rules.
* Platform event and audit logs.

### 🖆 Pipeline Fails During Dependency Installation

**Possible causes:**

* Incorrect runtime version.
* Missing lockfile.
* Package registry authentication failure.
* Network connectivity problems.
* Dependency conflicts.

For Node.js:

```bash
node --version
npm --version
npm ci
```

For Python:

```bash
python --version
python -m pip install -r requirements.txt
```

For Java:

```bash
java -version
./mvnw --version
```

Use the same dependency installation method and runtime versions in local development and CI whenever practical.

### 🖆 Tests Pass Locally but Fail in CI

**Possible causes:**

* Different runtime versions.
* Missing environment variables.
* Different operating systems.
* Timezone differences.
* Unavailable external services.
* Test-order dependencies.
* Filesystem case-sensitivity differences.
* Insufficient resources.

Useful checks:

```bash
node --version
python --version
java -version
```

Compare the local and CI environments, then reproduce the failing job as closely as possible.

### 🖆 Docker Build Fails in CI

**Possible causes:**

* Missing build context files.
* Incorrect Dockerfile paths.
* Invalid build arguments.
* Registry authentication problems.
* Architecture mismatch.
* Insufficient disk space.
* Network restrictions.

Useful commands:

```bash
docker version
docker info
docker build --progress=plain -t my-app .
```

For Buildx:

```bash
docker buildx ls
docker buildx inspect
```

### 🖆 Deployment Fails

**Possible causes:**

* Incorrect deployment credentials.
* Invalid environment configuration.
* Network or firewall restrictions.
* Insufficient permissions.
* Missing application artifacts.
* Infrastructure capacity problems.

Check:

* Deployment logs.
* Target environment health.
* Secret availability.
* Network connectivity.
* Service status.
* Application startup logs.

### 🖆 Pipeline Runs Out of Time

**Possible causes:**

* Slow dependency installation.
* Inefficient builds.
* Long-running tests.
* Unavailable external services.
* Runner resource limitations.
* Excessive sequential execution.

Possible improvements:

* Enable dependency caching.
* Parallelize independent jobs.
* Reduce unnecessary build steps.
* Optimize Docker layers.
* Use appropriate runner resources.
* Review test execution time.
* Avoid unnecessary repeated downloads.

### 🖆 Secret Is Missing or Unavailable

**Possible causes:**

* Incorrect secret name.
* Secret is unavailable to the selected branch or environment.
* Environment protection rules prevent access.
* Forked pull-request restrictions.
* Incorrect variable scope.

Verify secret configuration and permissions without printing the secret value.

# 🗁 CI/CD Environment Checklist

Use this checklist when configuring a new CI/CD environment.

* [ ] Source repository is configured.
* [ ] Pipeline platform is selected.
* [ ] Runner or agent is available.
* [ ] Required runtime versions are defined.
* [ ] Dependency installation is automated.
* [ ] Build process is automated.
* [ ] Unit tests are configured.
* [ ] Integration tests are configured where applicable.
* [ ] Code quality checks are enabled.
* [ ] Security scanning is configured.
* [ ] Secrets are stored securely.
* [ ] Build artifacts are retained.
* [ ] Container registry access is configured where required.
* [ ] Development and staging deployments are configured.
* [ ] Production deployment permissions are restricted.
* [ ] Deployment health checks are available.
* [ ] Rollback procedures are documented.
* [ ] Pipeline notifications are configured.
* [ ] Logs and metrics are monitored.
* [ ] Documentation is maintained.

# 🗁 References

* GitHub Actions Documentation: <https://docs.github.com/en/actions>
* GitLab CI/CD Documentation: <https://docs.gitlab.com/ci/>
* Jenkins Documentation: <https://www.jenkins.io/doc/>
* Azure Pipelines Documentation: <https://learn.microsoft.com/en-us/azure/devops/pipelines/>
* Bitbucket Pipelines Documentation: <https://support.atlassian.com/bitbucket-cloud/docs/get-started-with-bitbucket-pipelines/>
* CircleCI Documentation: <https://circleci.com/docs/>
* Docker Documentation: <https://docs.docker.com/>
* Docker Build Documentation: <https://docs.docker.com/build/>
* Kubernetes Documentation: <https://kubernetes.io/docs/>
* SonarQube Documentation: <https://docs.sonarsource.com/>
* Trivy Documentation: <https://trivy.dev/>
* OpenTelemetry Documentation: <https://opentelemetry.io/docs/>
* DORA: <https://dora.dev/>
* OWASP: <https://owasp.org/>
