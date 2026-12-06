# Deploy Stage

The deploy stage is responsible for releasing a validated application artifact into a target environment.

It takes the package produced by previous pipeline stages and makes it available for execution in development, testing, staging, or production environments.

Deployment is one of the most important CI/CD activities because it connects software delivery with the infrastructure where applications actually run.

A reliable deployment process should be repeatable, secure, observable, and recoverable.

# 🗁 Understanding the Deploy Stage

### 🖆 What Is Deployment?

Deployment is the process of installing, distributing, or activating an application version in a target environment.

Depending on the application architecture, deployment may involve:

* Copying application files to a server.
* Publishing a container image.
* Updating Kubernetes workloads.
* Deploying static frontend assets.
* Updating application configuration.
* Applying database migrations.
* Restarting application services.
* Updating load balancer configurations.

### 🖆 Deployment Objectives

A deployment process should:

* Release validated application versions.
* Use consistent deployment procedures.
* Minimize service disruption.
* Protect application configuration and secrets.
* Verify application health.
* Support rollback when necessary.
* Maintain deployment history.
* Provide clear deployment status.

### 🖆 Deploy Stage Workflow

```mermaid
flowchart TD
    A["Validated Package"] --> B["Select Target Environment"]
    B --> C["Load Deployment Configuration"]
    C --> D["Authenticate"]
    D --> E["Prepare Infrastructure"]
    E --> F["Deploy Application"]
    F --> G["Run Health Checks"]
    G --> H{"Deployment Successful?"}
    H -->|Yes| I["Record Release"]
    H -->|No| J["Trigger Failure Handling"]
```

# 🗁 Deployment Environments

Applications typically move through multiple environments before reaching production.

### 🖆 Development Environment

The development environment is used for active development and early validation.

Characteristics:

* Frequent deployments.
* Rapid feedback.
* Developer-oriented configuration.
* Non-production data.
* Experimental features.

### 🖆 Testing Environment

The testing environment validates application behavior before release.

It may be used for:

* Automated integration tests.
* API testing.
* Regression testing.
* Security testing.
* Compatibility testing.

### 🖆 Staging Environment

Staging is a production-like environment used for final release validation.

It should resemble production in important areas such as:

* Runtime versions.
* Infrastructure architecture.
* Application configuration.
* Networking.
* Database technology.
* Deployment procedures.

### 🖆 Production Environment

Production is the environment used by actual application users.

Production deployments require stronger controls, monitoring, access restrictions, and recovery procedures.

### 🖆 Environment Promotion

```mermaid
flowchart LR
    A["Development"] --> B["Testing"]
    B --> C["Staging"]
    C --> D["Production"]
```

The same validated artifact should be promoted across environments whenever possible.

Environment-specific configuration should be supplied independently rather than rebuilding the application for every environment.

# 🗁 Deployment Targets

The deployment target depends on the application's architecture and infrastructure.

### 🖆 Virtual Machines

Applications can be deployed directly to virtual machines.

Common operations include:

* Copying application packages.
* Installing runtime dependencies.
* Updating configuration.
* Restarting services.
* Configuring reverse proxies.

Example:

```bash
scp application.tar.gz deploy@server:/tmp/
```

Extract the package:

```bash
ssh deploy@server \
  "mkdir -p /opt/my-app && tar -xzf /tmp/application.tar.gz -C /opt/my-app"
```

Restart a systemd service:

```bash
ssh deploy@server \
  "sudo systemctl restart my-app"
```

### 🖆 Containers

Container deployment distributes an application as a container image.

Example:

```bash
docker pull registry.example.com/team/my-app:1.0.0
```

Run:

```bash
docker run -d \
  --name my-app \
  -p 3000:3000 \
  registry.example.com/team/my-app:1.0.0
```

In production, container orchestration or a managed container platform is commonly used to manage availability, scaling, and updates.

### 🖆 Kubernetes

Kubernetes deploys applications through declarative resources such as Deployments and StatefulSets.

Example:

```bash
kubectl set image deployment/my-app \
  my-app=registry.example.com/team/my-app:1.0.0
```

Inspect rollout status:

```bash
kubectl rollout status deployment/my-app
```

Inspect deployed workloads:

```bash
kubectl get deployments
kubectl get pods
```

### 🖆 Static Hosting

Frontend applications can be deployed by uploading generated assets to static hosting platforms or object storage.

Typical output:

```text
dist/
├── index.html
└── assets/
    ├── app.js
    └── app.css
```

Deployment may involve:

* Uploading files.
* Updating CDN origin content.
* Invalidating cached resources.
* Configuring routing and fallback behavior.
* Verifying public access.

# 🗁 Deployment Configuration

Deployment configuration controls how an application runs in a target environment.

### 🖆 Configuration Categories

| Category | Examples |
|---|---|
| Runtime | Node.js version, Java version |
| Network | Port, hostname, DNS |
| Database | Connection string |
| Storage | Upload directory, volume |
| Application | Feature settings |
| Security | TLS certificates, credentials |
| Infrastructure | CPU, memory, replicas |

### 🖆 Environment Variables

Example:

```bash
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://app:password@localhost:5432/app
```

For actual deployments, sensitive values should come from a secrets-management system rather than being committed to source control or embedded in deployment scripts.

### 🖆 Configuration Separation

Keep application configuration separate from application binaries.

A useful model is:

```text
Application Artifact
        |
        v
Target Environment
        |
        +--> Runtime Configuration
        |
        +--> Secrets
        |
        +--> Infrastructure Settings
        |
        v
Running Application
```

This allows the same artifact to run in different environments without modification.

# 🗁 Deployment Automation

Deployment automation executes release procedures through scripts, pipeline jobs, infrastructure tools, or orchestration platforms.

### 🖆 Benefits

* Repeatable releases.
* Reduced manual errors.
* Faster deployments.
* Consistent configuration.
* Better auditability.
* Easier rollback.
* Improved operational efficiency.

### 🖆 Deployment Scripts

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

APP_DIR="/opt/my-app"
PACKAGE="/tmp/application.tar.gz"

mkdir -p "$APP_DIR"

tar -xzf "$PACKAGE" -C "$APP_DIR"

sudo systemctl restart my-app

sudo systemctl is-active --quiet my-app

echo "Deployment completed successfully"
```

This script extracts a package, restarts the service, and verifies that the service is active.

For production use, deployment scripts should also handle release directories, permissions, configuration validation, and recovery from partial failures.

### 🖆 Infrastructure Automation

Tools such as Terraform and Ansible can automate infrastructure provisioning and server configuration.

A typical division of responsibility is:

* Terraform provisions infrastructure.
* Ansible configures servers.
* CI/CD deploys application artifacts.
* Monitoring systems verify application behavior.

# 🗁 GitHub Actions Deployment

GitHub Actions can automate application deployment after build, test, and package stages succeed.

### 🖆 Deployment Workflow

```yaml
name: Deploy Application

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build

      - name: Deploy application
        run: |
          echo "Deploying application..."
          # Execute deployment commands here
```

This is a basic deployment workflow. A production pipeline should deploy an already validated artifact rather than independently rebuilding it in the deployment job.

### 🖆 Deployment with Environments

GitHub Actions environments provide environment-specific configuration and deployment protection rules.

```yaml
name: Production Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment:
      name: production

    steps:
      - name: Deploy application
        run: |
          echo "Deploying to production"
```

The `production` environment can be configured with:

* Environment-specific secrets.
* Environment-specific variables.
* Required reviewers.
* Deployment branch restrictions.
* Protection rules.

### 🖆 Deployment with Artifact Download

A deployment job can consume an artifact created by an earlier job.

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci
      - run: npm run build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/
          if-no-files-found: error

  deploy:
    needs: build
    runs-on: ubuntu-latest

    environment:
      name: production

    steps:
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Inspect artifact
        run: find dist -type f

      - name: Deploy application
        run: |
          echo "Deploying validated artifact"
```

For this workflow, the deployment command should upload or publish the downloaded files to the actual deployment target.

# 🗁 Deployment Strategies

Deployment strategies define how new application versions replace or coexist with existing versions.

### 🖆 Recreate Deployment

The existing application is stopped before the new version starts.

```mermaid
flowchart TD
    A["Version 1 Running"] --> B["Stop Version 1"]
    B --> C["Deploy Version 2"]
    C --> D["Start Version 2"]
```

Advantages:

* Simple implementation.
* Minimal infrastructure requirements.
* Easy to understand.

Disadvantages:

* Application downtime.
* Limited availability during deployment.
* Rollback may require another deployment.

### 🖆 Rolling Deployment

Instances are updated gradually.

```mermaid
flowchart TD
    A["Version 1: All Instances"] --> B["Update Instance 1"]
    B --> C["Update Instance 2"]
    C --> D["Update Remaining Instances"]
    D --> E["Version 2: All Instances"]
```

Advantages:

* Reduced downtime.
* Gradual replacement.
* No requirement to run a complete duplicate environment.

Disadvantages:

* Multiple versions may coexist temporarily.
* Application compatibility is important.
* Rollback can be more complex.

### 🖆 Blue-Green Deployment

Two environments are maintained.

* Blue represents the current production version.
* Green represents the new version.

Traffic switches to the new environment after validation.

```mermaid
flowchart TD
    A["Traffic"] --> B["Load Balancer"]
    B --> C["Blue: Current Version"]
    D["Green: New Version"] --> E["Validation"]
    E --> F["Switch Traffic"]
    F --> G["Green Becomes Production"]
```

Advantages:

* Fast traffic switching.
* Easier rollback to the previous environment.
* New version can be validated before receiving production traffic.

Disadvantages:

* Additional infrastructure cost.
* Database compatibility must be managed.
* Environment synchronization is important.

### 🖆 Canary Deployment

A small portion of traffic is directed to the new version before a wider release.

```mermaid
flowchart TD
    A["Incoming Traffic"] --> B["Traffic Router"]
    B --> C["Stable Version: 90%"]
    B --> D["Canary Version: 10%"]
    C --> E["Monitor Metrics"]
    D --> E
    E --> F{"Healthy?"}
    F -->|Yes| G["Increase Traffic"]
    F -->|No| H["Return Traffic to Stable"]
```

Advantages:

* Limited exposure to new changes.
* Early production feedback.
* Controlled rollout.

Disadvantages:

* Requires traffic management.
* Requires strong monitoring.
* More complex release orchestration.

# 🗁 Deployment Health Checks

A deployment should verify that the application is operational after release.

### 🖆 Health Check Types

**Liveness check**

Determines whether the application process is alive and should continue running.

**Readiness check**

Determines whether the application is ready to receive traffic.

**Startup check**

Determines whether the application has completed its initialization process.

### 🖆 HTTP Health Endpoint

Example:

```javascript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok"
  });
});
```

### 🖆 Verify Deployment

```bash
curl --fail --silent --show-error \
  http://localhost:3000/health
```

The `--fail` option causes curl to return a failure status for HTTP error responses.

### 🖆 Health Check Considerations

* Verify the correct application instance.
* Use meaningful health endpoints.
* Configure reasonable timeouts.
* Avoid exposing sensitive information.
* Distinguish process health from dependency health.
* Account for application startup time.
* Stop traffic to unhealthy instances.

A health check should reflect the operational condition it is intended to measure.

# 🗁 Database Migrations During Deployment

Application deployments sometimes require database schema or data changes.

### 🖆 Migration Examples

* Creating a table.
* Adding a column.
* Adding an index.
* Modifying a constraint.
* Transforming existing data.
* Removing obsolete fields.

### 🖆 Migration Workflow

```mermaid
flowchart TD
    A["Prepare Release"] --> B["Check Migration Compatibility"]
    B --> C["Apply Migration"]
    C --> D["Deploy Application"]
    D --> E["Verify Application"]
```

The correct order depends on the migration and application compatibility requirements.

### 🖆 Expand-and-Contract Pattern

For changes that must support old and new application versions during a rolling deployment:

1. Expand the schema by adding compatible structures.
2. Deploy code that can work with both old and new structures.
3. Migrate or backfill data.
4. Switch application usage to the new structure.
5. Remove obsolete structures in a later release.

This avoids breaking existing application instances during gradual deployment.

### 🖆 Migration Best Practices

* Back up important data.
* Test migrations in staging.
* Make migrations safe to retry where possible.
* Avoid destructive changes during the same release that introduces replacements.
* Monitor migration duration.
* Plan recovery procedures.
* Coordinate application and schema compatibility.

# 🗁 Deployment Security

Deployment systems have access to production infrastructure, making deployment security essential.

### 🖆 Authentication

Use secure authentication methods such as:

* SSH keys.
* Short-lived cloud credentials.
* Workload identity federation.
* Managed service identities.
* Scoped access tokens.

### 🖆 Authorization

Apply least-privilege permissions.

A deployment identity should have only the permissions required to release the application.

### 🖆 Secret Management

Store deployment credentials in a secure secrets manager or CI/CD secret store.

Never:

* Commit private keys to repositories.
* Print credentials in pipeline logs.
* Embed production passwords in container images.
* Share production credentials across unrelated workflows.

### 🖆 Deployment Approval

Production environments may require approval before deployment.

Approval controls help ensure that:

* Changes are reviewed.
* Release timing is authorized.
* Deployment targets are correct.
* Required operational checks are completed.

### 🖆 Audit Logging

Record:

* Who initiated deployment.
* Which source revision was released.
* Which artifact was deployed.
* Which environment received the release.
* When deployment occurred.
* Whether deployment succeeded.
* Whether rollback was required.

# 🗁 Deployment Observability

Observability provides information about application behavior during and after deployment.

### 🖆 Deployment Metrics

Monitor:

* Deployment duration.
* Deployment success rate.
* Deployment failure rate.
* Application error rate.
* Request latency.
* CPU utilization.
* Memory utilization.
* Restart frequency.
* Traffic distribution.

### 🖆 Log Monitoring

Inspect application and infrastructure logs for:

* Startup failures.
* Configuration errors.
* Database connection failures.
* Dependency errors.
* Unexpected exceptions.
* Permission problems.

### 🖆 Deployment Verification

A deployment should be considered successful only after the required verification steps pass.

Typical checks include:

1. Deployment command completed successfully.
2. Application instances started.
3. Readiness checks passed.
4. Critical endpoints responded correctly.
5. Error rates remained acceptable.
6. Required application functionality worked.

# 🗁 Deployment Failure Handling

### 🖆 Common Deployment Failures

| Failure | Possible Cause |
|---|---|
| SSH connection failure | Network or authentication issue |
| Image pull failure | Registry access or missing image |
| Container startup failure | Invalid configuration |
| Application crash | Runtime error |
| Health check failure | Application not ready |
| Database migration failure | Schema or data problem |
| Permission denied | Insufficient deployment permissions |
| High error rate | Application regression |

### 🖆 Failure Handling Process

1. Stop further rollout.
2. Identify the affected application version.
3. Inspect deployment and application logs.
4. Check infrastructure and dependency health.
5. Determine whether recovery or rollback is required.
6. Restore a healthy application state.
7. Verify service availability.
8. Record the failure and corrective actions.

### 🖆 Stop on Failure

Deployment scripts should stop when critical operations fail.

```bash
#!/usr/bin/env bash

set -euo pipefail

docker pull registry.example.com/team/my-app:1.0.0

docker compose up -d

curl --fail --retry 5 --retry-delay 2 \
  http://localhost:3000/health
```

This example fails if the image pull, container startup, or health check fails.

A complete deployment system should additionally handle partial updates and restore a known-good release when necessary.

# 🗁 Deployment Best Practices

### 🖆 Deploy Immutable Artifacts

Use artifacts that have already passed build and test stages.

Avoid modifying application binaries during deployment.

### 🖆 Automate Repeatable Operations

Use version-controlled scripts and pipeline configurations.

### 🖆 Separate Configuration

Keep environment-specific settings outside application artifacts.

### 🖆 Use Gradual Deployment

Use rolling, blue-green, or canary strategies when appropriate.

### 🖆 Verify Application Health

Use health checks and meaningful post-deployment validation.

### 🖆 Protect Production Access

Use approval controls, least-privilege credentials, and audit logs.

### 🖆 Prepare Recovery Procedures

Ensure that previous versions and necessary recovery information remain available.

### 🖆 Monitor Releases

Observe application behavior after deployment and respond quickly to regressions.

# 🗁 Practical Exercises

### 🖆 Exercise: Deploy to a Linux Server

1. Create a simple Node.js application.
2. Generate a production build.
3. Package the application.
4. Configure a Linux server.
5. Transfer the package using SSH.
6. Extract the application.
7. Configure a systemd service.
8. Start the application.
9. Verify its health endpoint.

### 🖆 Exercise: Deploy a Docker Application

1. Create a Dockerfile.
2. Build a versioned image.
3. Push the image to a container registry.
4. Pull the image on a deployment host.
5. Start the container.
6. Verify application availability.
7. Inspect container logs.

### 🖆 Exercise: Deploy with GitHub Actions

1. Create a CI/CD workflow.
2. Build the application.
3. Execute automated tests.
4. Upload the build artifact.
5. Configure a production environment.
6. Download the artifact in the deployment job.
7. Execute deployment commands.
8. Run post-deployment health checks.

### 🖆 Exercise: Implement a Rolling Deployment

1. Run multiple application instances.
2. Configure a load balancer.
3. Deploy a new application version.
4. Update instances gradually.
5. Monitor application health.
6. Verify that traffic continues during deployment.

### 🖆 Exercise: Implement Blue-Green Deployment

1. Create two deployment environments.
2. Deploy the current version to Blue.
3. Deploy a new version to Green.
4. Test Green independently.
5. Switch traffic to Green.
6. Verify application behavior.
7. Switch traffic back to Blue to simulate rollback.

### 🖆 Exercise: Implement Deployment Health Checks

1. Add an HTTP health endpoint.
2. Configure a deployment script.
3. Start the application.
4. Execute the health check.
5. Simulate an application failure.
6. Verify that deployment validation fails.

# 🗁 Key Takeaways

* The deploy stage releases validated artifacts into target environments.
* Development, testing, staging, and production serve different purposes.
* Applications can be deployed to virtual machines, containers, Kubernetes, or static hosting platforms.
* Environment-specific configuration should remain separate from immutable application artifacts.
* Deployment automation improves repeatability and reliability.
* GitHub Actions environments support deployment configuration and protection rules.
* Recreate, rolling, blue-green, and canary are common deployment strategies.
* Health checks validate application availability and readiness.
* Database migrations require careful compatibility planning.
* Deployment credentials and permissions must be protected.
* Observability helps detect deployment-related problems.
* A deployment should be verified after release.
* Recovery and rollback procedures should be planned before production deployment.
