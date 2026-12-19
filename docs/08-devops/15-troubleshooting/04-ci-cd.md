# CI/CD Troubleshooting

CI/CD troubleshooting is the process of identifying, diagnosing, and resolving failures in continuous integration and continuous delivery or deployment pipelines.

A CI/CD pipeline automates software delivery through stages such as source checkout, dependency installation, compilation, testing, artifact creation, security scanning, and deployment.

A failure in any stage can prevent a release or introduce defects into an environment.

Common causes include:

* Incorrect pipeline configuration.
* Invalid environment variables.
* Missing secrets or credentials.
* Dependency installation failures.
* Compilation errors.
* Failing automated tests.
* Insufficient runner resources.
* Artifact publishing failures.
* Network connectivity problems.
* Deployment permission errors.
* Infrastructure or application failures.

Effective troubleshooting requires identifying the failing stage, examining its logs, reproducing the problem when possible, and correcting the underlying cause.

# 🗁 Understanding Pipeline Failures

A typical CI/CD pipeline follows this sequence:

```mermaid
flowchart TD
    A["Source Code Push"] --> B["Checkout"]
    B --> C["Install Dependencies"]
    C --> D["Build"]
    D --> E["Automated Tests"]
    E --> F["Security Scanning"]
    F --> G["Package Artifact"]
    G --> H["Publish Artifact"]
    H --> I["Deploy"]
    I --> J["Post-Deployment Verification"]
```

A failure can occur at any stage.

| Pipeline stage | Common failure |
|---|---|
| Checkout | Authentication or repository access |
| Dependency installation | Registry unavailable or incompatible versions |
| Build | Compilation or configuration error |
| Testing | Failed assertions or environment mismatch |
| Security scanning | Vulnerable dependencies or policy violations |
| Packaging | Incorrect artifact configuration |
| Publishing | Registry authentication or permission errors |
| Deployment | Infrastructure, credentials, or configuration errors |
| Verification | Health checks or application startup failures |

# 🗁 Initial Diagnostic Process

Begin by identifying the failed pipeline execution and collecting its basic information.

Determine:

* Pipeline name and execution ID.
* Source branch and commit SHA.
* Triggering event.
* Failed job and step.
* Runner type and operating environment.
* Error message and exit code.
* Whether the same commit succeeded previously.
* Whether the failure is reproducible.

Use the platform's pipeline interface or CLI to inspect the execution.

For GitHub Actions:

```bash
gh run list
```

Inspect a particular execution:

```bash
gh run view RUN_ID
```

View logs:

```bash
gh run view RUN_ID --log
```

Inspect failed jobs:

```bash
gh run view RUN_ID --json jobs
```

For GitLab CI/CD, inspect pipeline and job logs through the GitLab interface or API.

For Jenkins, inspect the build console output:

```text
Jenkins → Job → Build Number → Console Output
```

# 🗁 Troubleshooting Source Checkout Failures

Checkout failures usually occur when the pipeline cannot retrieve source code from the repository.

Common causes:

* Invalid repository URL.
* Missing authentication token.
* Expired access token.
* Insufficient repository permissions.
* Incorrect branch or commit reference.
* Network connectivity problems.
* SSH host verification failure.
* Submodule access restrictions.

Typical error:

```text
fatal: Authentication failed
```

Check the repository URL:

```bash
git remote -v
```

Verify repository access:

```bash
git ls-remote https://github.com/organization/repository.git
```

For SSH-based access:

```bash
ssh -T git@github.com
```

Inspect the configured SSH identity:

```bash
ssh-add -l
```

For GitHub Actions, use the checkout action:

```yaml
steps:
  - name: Checkout source
    uses: actions/checkout@v4
    with:
      fetch-depth: 0
```

If a workflow needs additional repository permissions, configure the minimum required permissions:

```yaml
permissions:
  contents: read
```

For private submodules or cross-repository access, provide an appropriately scoped credential.

Never print access tokens or private keys in pipeline logs.

# 🗁 Troubleshooting Dependency Installation

Dependency installation failures occur when the pipeline cannot resolve, download, or install required packages.

Common causes:

* Package registry unavailable.
* Incorrect package versions.
* Missing lockfile.
* Dependency conflicts.
* Authentication failure.
* Network timeout.
* Unsupported runtime version.
* Corrupted package cache.

For Node.js projects:

```bash
node --version
npm --version
npm ci
```

For Python projects:

```bash
python --version
python -m pip --version
python -m pip install -r requirements.txt
```

For PHP projects:

```bash
php --version
composer install
```

For Java projects using Maven:

```bash
mvn -version
mvn clean install
```

Inspect package registry configuration:

```bash
npm config get registry
```

For Python:

```bash
python -m pip config list
```

Recommended practices:

* Commit dependency lockfiles.
* Use reproducible installation commands.
* Pin runtime and tool versions where appropriate.
* Avoid relying on globally installed dependencies.
* Use package caches carefully.
* Keep private registry credentials in secret storage.

For npm, prefer:

```bash
npm ci
```

over:

```bash
npm install
```

`npm ci` installs from the lockfile and is designed for reproducible CI environments.

# 🗁 Troubleshooting Build Failures

Build failures generally indicate problems in source code, compiler configuration, build dependencies, or environment settings.

Common causes:

* Syntax errors.
* Type errors.
* Missing dependencies.
* Incorrect build scripts.
* Unsupported runtime versions.
* Missing environment variables.
* Memory exhaustion.
* Incorrect working directory.

For a Node.js project:

```bash
npm run build
```

For a TypeScript project:

```bash
npx tsc --noEmit
```

For a Java project:

```bash
mvn clean package
```

For a Go project:

```bash
go build ./...
```

Inspect the pipeline's working directory:

```bash
pwd
ls -la
```

Verify required environment variables without printing sensitive values:

```bash
test -n "$NODE_ENV" && echo "NODE_ENV is configured"
```

If the build fails only in CI, compare:

* Runtime versions.
* Operating system.
* Environment variables.
* Installed system packages.
* Filesystem paths.
* Case sensitivity.
* Build commands.
* Available CPU and memory.

A local build succeeding does not guarantee that the CI environment is equivalent.

# 🗁 Troubleshooting Automated Test Failures

Test failures may be caused by genuine application defects or differences between local and pipeline environments.

Common causes:

* Incorrect application behavior.
* Flaky tests.
* Missing test data.
* Database connectivity problems.
* Timezone differences.
* Unavailable external services.
* Race conditions.
* Incorrect test configuration.
* Insufficient execution time.

Run the failing test locally:

```bash
npm test
```

For Jest:

```bash
npx jest --runInBand
```

For Python:

```bash
pytest -v
```

For Java with Maven:

```bash
mvn test
```

Inspect test reports and distinguish between:

* Assertion failures.
* Test setup failures.
* Infrastructure failures.
* Test timeouts.
* Environment-dependent failures.

**Handling flaky tests**

A flaky test passes and fails inconsistently without relevant source changes.

Investigate:

* Shared mutable test data.
* Asynchronous operations.
* Uncontrolled external dependencies.
* Race conditions.
* Randomized test ordering.
* Time-dependent assertions.

Retries can help identify intermittent failures, but they should not hide genuine defects.

# 🗁 Troubleshooting Environment Variables

Pipeline failures often occur because required environment variables are missing, incorrectly named, or configured with invalid values.

Example:

```yaml
env:
  NODE_ENV: production
  API_BASE_URL: https://api.example.com
```

Check whether a required variable exists:

```bash
if [ -z "${API_BASE_URL:-}" ]; then
    echo "API_BASE_URL is missing"
    exit 1
fi
```

Common problems include:

* Different variable names across environments.
* Incorrect capitalization.
* Missing values.
* Invalid URLs.
* Incorrect quoting.
* Multiline values handled incorrectly.
* Secrets unavailable to pull request workflows.

For sensitive variables, verify presence without displaying the value.

```bash
if [ -n "${DATABASE_PASSWORD:-}" ]; then
    echo "Database password is configured"
else
    echo "Database password is missing"
    exit 1
fi
```

Do not use commands such as `env` or `printenv` in production pipelines when they could expose credentials in logs.

# 🗁 Troubleshooting Secrets and Credentials

Secrets failures commonly affect repository access, cloud authentication, artifact publishing, container registries, and deployment operations.

Typical error:

```text
401 Unauthorized
```

or:

```text
403 Forbidden
```

Investigate:

* Whether the secret exists.
* Whether the secret name matches the workflow reference.
* Whether the credential has expired.
* Whether its permissions are sufficient.
* Whether the correct environment is selected.
* Whether the workflow is allowed to access the secret.
* Whether the target service accepts the authentication method.

For GitHub Actions:

```yaml
steps:
  - name: Authenticate
    env:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
    run: |
      if [ -z "$DEPLOY_TOKEN" ]; then
        echo "Deployment token is missing"
        exit 1
      fi
```

Use environment-specific secrets for production deployments where appropriate.

Prefer short-lived credentials and workload identity federation over long-lived static cloud credentials when supported.

# 🗁 Troubleshooting Runner Failures

A runner is the execution environment that processes pipeline jobs.

Runner failures can occur because of:

* Insufficient memory.
* CPU exhaustion.
* Disk space exhaustion.
* Missing system dependencies.
* Incorrect permissions.
* Network restrictions.
* Runner disconnection.
* Unsupported operating system.
* Container runtime failures.

Inspect system resources on a Linux runner:

```bash
free -h
df -h
nproc
```

Inspect running processes:

```bash
ps aux --sort=-%mem | head
```

Check available disk space:

```bash
df -h .
```

Check temporary storage:

```bash
df -h /tmp
```

For self-hosted runners, verify:

* Runner service status.
* Runner version.
* Registration and connectivity.
* Workspace permissions.
* Installed toolchain.
* Available storage.
* Concurrent job capacity.

For GitHub Actions self-hosted runners, inspect the runner service using the operating system's service manager.

# 🗁 Troubleshooting Docker Build Failures

Container-based pipelines introduce additional failure points involving Dockerfiles, build contexts, registries, and the Docker daemon.

Typical errors include:

```text
Cannot connect to the Docker daemon
```

```text
no space left on device
```

```text
pull access denied
```

Check Docker availability:

```bash
docker version
docker info
```

Check running containers:

```bash
docker ps -a
```

Inspect available storage:

```bash
docker system df
```

Build the image:

```bash
docker build -t myapp:latest .
```

Common resolutions:

* Start or correctly configure the Docker daemon.
* Verify Docker socket permissions.
* Correct the Docker build context.
* Verify the base image exists.
* Authenticate with the container registry.
* Remove obsolete build artifacts when safe.
* Allocate sufficient disk space.

Avoid indiscriminate cleanup commands on shared runners because they may remove resources required by other jobs.

# 🗁 Troubleshooting Artifact Publishing

Artifact publishing failures occur when a pipeline cannot upload build outputs to an artifact repository or container registry.

Common causes:

* Invalid registry URL.
* Authentication failure.
* Insufficient write permissions.
* Missing artifact files.
* Incorrect artifact path.
* Repository quota exceeded.
* Network timeout.
* Invalid image tag.

For Docker Hub or another compatible registry:

```bash
docker login
docker tag myapp:latest organization/myapp:1.0.0
docker push organization/myapp:1.0.0
```

In automated environments, authenticate using a secret supplied through standard input:

```bash
echo "$REGISTRY_PASSWORD" | docker login \
    --username "$REGISTRY_USERNAME" \
    --password-stdin
```

Verify the image exists locally:

```bash
docker images
```

Check the image tag:

```bash
docker image inspect organization/myapp:1.0.0
```

Use immutable version tags for release artifacts. Avoid depending exclusively on mutable tags such as `latest`.

# 🗁 Troubleshooting Deployment Failures

Deployment failures may occur even when all CI stages succeed.

Common causes:

* Incorrect deployment credentials.
* Missing deployment permissions.
* Unreachable target server.
* Incorrect SSH configuration.
* Missing environment configuration.
* Failed database migrations.
* Insufficient disk space.
* Application startup failure.
* Incorrect deployment directory.
* Unhealthy infrastructure.

For SSH-based deployment:

```bash
ssh -v user@example-server
```

Check the deployment target:

```bash
ssh user@example-server 'hostname && uptime'
```

Check application service status:

```bash
sudo systemctl status myapp
```

Inspect application logs:

```bash
sudo journalctl -u myapp -n 100 --no-pager
```

Check application port availability:

```bash
sudo ss -tulpn
```

Verify the deployed application:

```bash
curl -f https://example.com/health
```

Use deployment strategies that support recovery, and avoid replacing a healthy production release before the new version has been validated.

# 🗁 Troubleshooting Database Migration Failures

Database migration failures can block deployment or leave an application in an inconsistent state.

Common causes:

* Invalid migration scripts.
* Database connection failures.
* Insufficient database privileges.
* Schema conflicts.
* Long-running locks.
* Incompatible application and schema versions.
* Partial migration execution.

Investigate:

* Migration tool output.
* Database connectivity.
* Current schema version.
* Database permissions.
* Active transactions and locks.
* Migration execution history.

For PostgreSQL:

```bash
psql "$DATABASE_URL" -c "SELECT version();"
```

Inspect active sessions:

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE datname = current_database();
```

Recommended practices:

* Back up critical data before risky migrations.
* Test migrations against realistic data.
* Use backward-compatible schema changes.
* Separate schema expansion from destructive cleanup.
* Make migration execution observable.
* Plan recovery procedures.

Do not automatically rerun a failed migration without determining whether it partially changed the database.

# 🗁 Troubleshooting Pipeline Caching

Caching improves pipeline performance but can introduce stale or inconsistent build results.

Common problems:

* Incorrect cache keys.
* Missing dependencies.
* Stale generated files.
* Incompatible runtime versions.
* Cache corruption.
* Cross-branch cache conflicts.

A cache key should account for important dependency inputs.

Example GitHub Actions configuration:

```yaml
- name: Cache npm dependencies
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

If a pipeline succeeds without cache but fails with cache:

1. Inspect the cache key.
2. Verify the dependency lockfile.
3. Check restored cache contents.
4. Invalidate the affected cache.
5. Rebuild from a clean environment.

Do not cache secrets, credentials, or sensitive build outputs.

# 🗁 Troubleshooting Pipeline Permissions

CI/CD platforms enforce permissions at repository, workflow, job, environment, and cloud-provider levels.

A pipeline may fail even when its credentials are valid because the required operation is not authorized.

Typical errors:

```text
Resource not accessible by integration
```

```text
Permission denied
```

Investigate:

* Repository permissions.
* Workflow token permissions.
* Job-level permission restrictions.
* Protected branch rules.
* Deployment environment approvals.
* Cloud IAM policies.
* Registry access policies.

Example GitHub Actions permissions:

```yaml
permissions:
  contents: read
  packages: write
```

Grant only the permissions required by the workflow.

# 🗁 Troubleshooting Network Connectivity

Network failures can prevent runners from reaching source repositories, package registries, cloud APIs, deployment servers, and artifact repositories.

Test DNS resolution:

```bash
nslookup github.com
```

Test HTTPS connectivity:

```bash
curl -I https://github.com
```

Inspect network routes:

```bash
ip route
```

Check a TCP connection:

```bash
nc -vz example.com 443
```

Potential causes:

* DNS resolution failure.
* Firewall restrictions.
* Proxy misconfiguration.
* TLS interception.
* Routing problems.
* Temporary service outages.
* Incorrect endpoint configuration.

For self-hosted runners, verify outbound network access to all required services.

# 🗁 Troubleshooting Timeouts

Pipeline timeouts can occur at job, step, network, application, or deployment levels.

Investigate:

* Whether the process is still making progress.
* Whether an external dependency is responding.
* Whether a command is waiting for interactive input.
* Whether the runner has sufficient resources.
* Whether the timeout is configured appropriately.

Example GitHub Actions job timeout:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - name: Build application
        run: npm run build
```

Set timeouts according to expected execution time and operational requirements.

Increasing a timeout without identifying the underlying delay can conceal a stalled or unhealthy process.

# 🗁 Debugging Techniques

**Enable command tracing**

For shell scripts:

```bash
set -x
```

This prints executed commands, so avoid enabling it around commands that may expose secrets.

**Fail immediately on command errors**

```bash
set -e
```

For more predictable shell behavior, combine error handling with unset-variable and pipeline failure checks where compatible:

```bash
set -euo pipefail
```

**Add diagnostic output**

```bash
echo "Current directory: $(pwd)"
echo "Runtime version:"
node --version
echo "Available disk space:"
df -h .
```

Do not print secret values or sensitive configuration.

**Reproduce the failing command locally**

Run the same command with equivalent runtime versions, environment variables, dependencies, and working directory.

**Compare successful and failed executions**

Identify changes in:

* Source commit.
* Dependencies.
* Runner image.
* Environment variables.
* Pipeline configuration.
* External services.
* Credentials and permissions.

# 🗁 CI/CD Failure Diagnosis Workflow

```mermaid
flowchart TD
    A["Pipeline fails"] --> B["Identify failed execution"]
    B --> C["Inspect failed job and step"]
    C --> D["Read complete error logs"]
    D --> E{"Failure category?"}
    E -->|Checkout| F["Check repository access"]
    E -->|Dependencies| G["Check package registry and lockfile"]
    E -->|Build or Test| H["Reproduce command and inspect output"]
    E -->|Runner| I["Check resources and environment"]
    E -->|Artifact| J["Check paths and registry permissions"]
    E -->|Deployment| K["Check target, credentials, and application"]
    F --> L["Identify root cause"]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L
    L --> M["Apply targeted correction"]
    M --> N["Rerun pipeline"]
    N --> O{"Pipeline successful?"}
    O -->|No| C
    O -->|Yes| P["Verify deployed result"]
    P --> Q["Document and monitor"]
```

# 🗁 Practical Troubleshooting Scenarios

**Scenario 1: CI pipeline fails after a dependency update**

Symptoms:

```text
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
```

Investigation:

```bash
node --version
npm --version
npm ls
npm ci
```

Resolution:

* Identify incompatible package versions.
* Review dependency changes.
* Update incompatible dependencies.
* Regenerate and commit the lockfile.
* Verify installation in a clean environment.

**Scenario 2: Docker image push fails**

Symptoms:

```text
denied: requested access to the resource is denied
```

Investigation:

```bash
docker image ls
docker login
docker image inspect organization/myapp:1.0.0
```

Resolution:

* Verify registry authentication.
* Confirm the target repository.
* Check write permissions.
* Correct the image name and tag.

**Scenario 3: Deployment succeeds but the application is unavailable**

Investigation:

```bash
sudo systemctl status myapp
sudo journalctl -u myapp -n 100 --no-pager
sudo ss -tulpn
curl -v http://127.0.0.1:3000/health
```

Resolution:

* Verify application startup.
* Check environment configuration.
* Confirm port binding.
* Inspect reverse proxy configuration.
* Verify health checks.

**Scenario 4: Pipeline works on one branch but fails on another**

Investigate:

```bash
git diff main...feature-branch
git log --oneline -10
```

Check:

* Branch-specific workflow conditions.
* Different secrets availability.
* Protected environment restrictions.
* Merge conflicts.
* Dependency changes.
* Branch-specific configuration.

**Scenario 5: Pipeline fails because of disk exhaustion**

Symptoms:

```text
No space left on device
```

Investigation:

```bash
df -h
df -i
docker system df
```

Resolution:

* Identify large build artifacts.
* Remove obsolete temporary files.
* Apply controlled cache cleanup.
* Increase runner storage if necessary.
* Configure artifact retention policies.

# 🗁 CI/CD Troubleshooting Checklist

* [ ] Identify the failed pipeline execution.
* [ ] Record the commit SHA and triggering event.
* [ ] Identify the failed job and step.
* [ ] Read the complete error logs.
* [ ] Check runtime and dependency versions.
* [ ] Verify environment variables.
* [ ] Confirm credentials and permissions.
* [ ] Inspect runner resources.
* [ ] Test network connectivity.
* [ ] Verify artifact creation and publishing.
* [ ] Check deployment target availability.
* [ ] Inspect application and database logs.
* [ ] Reproduce the failing command.
* [ ] Apply a targeted correction.
* [ ] Rerun the pipeline.
* [ ] Verify the final deployed application.
* [ ] Document the root cause and preventive action.

# 🗁 Best Practices

* Keep pipeline configurations version-controlled.
* Use reproducible dependency installation.
* Pin important tool and runtime versions.
* Separate build, test, package, and deployment stages.
* Use short-lived credentials where possible.
* Apply least-privilege permissions.
* Keep secrets out of logs and artifacts.
* Use immutable build artifacts.
* Make pipeline logs easy to inspect.
* Monitor runner resource consumption.
* Use caching with deterministic cache keys.
* Test database migrations independently.
* Add deployment health checks.
* Implement rollback procedures.
* Track pipeline duration and failure rates.
* Treat recurring pipeline failures as engineering problems rather than normal operational behavior.

# 🗁 Summary

CI/CD troubleshooting requires examining the entire software delivery process, from source checkout to production verification.

The most important diagnostic areas are:

* Source repository access.
* Dependency installation.
* Build and test execution.
* Environment configuration.
* Secrets and permissions.
* Runner health.
* Container builds.
* Artifact publishing.
* Network connectivity.
* Deployment and database migrations.

A reliable troubleshooting process identifies the failed stage, isolates the underlying cause, applies a controlled correction, and verifies the resulting deployment.
