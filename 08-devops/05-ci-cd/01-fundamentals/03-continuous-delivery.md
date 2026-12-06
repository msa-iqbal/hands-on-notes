# Continuous Delivery

Continuous Delivery (CD) is a software engineering practice in which every validated change is kept in a deployable state so that it can be released to production or another target environment whenever needed.

It extends Continuous Integration by automating the steps that follow code integration, including packaging, artifact management, deployment preparation, and environment validation.

The central objective is to make software releases reliable, repeatable, and low-risk.

# 🗁 Understanding Continuous Delivery

### 🖆 What Is Continuous Delivery?

Continuous Delivery ensures that application changes can move through an automated delivery process and remain ready for release.

A typical process includes:

1. Developers commit code.
2. CI validates the changes.
3. The application is built.
4. Automated tests execute.
5. A deployable artifact is created.
6. The artifact is stored in an artifact repository.
7. The artifact is deployed to a staging environment.
8. Deployment validation is performed.
9. The release is made available for production deployment.

Production deployment usually requires an explicit approval or release decision.

### 🖆 Continuous Integration vs Continuous Delivery

| Aspect | Continuous Integration | Continuous Delivery |
|---|---|---|
| Primary focus | Integrating and validating code | Keeping software ready for release |
| Scope | Build and automated validation | Build, validation, packaging, and delivery |
| Artifact creation | May be included | Normally included |
| Staging deployment | Not required | Commonly automated |
| Production release | Not its primary concern | Usually requires approval |
| Main outcome | Validated changes | Deployable software |

### 🖆 Continuous Delivery Workflow

```mermaid
flowchart TD
    A["Developer Commit"] --> B["Source Repository"]
    B --> C["Continuous Integration"]
    C --> D["Build Application"]
    D --> E["Automated Tests"]
    E --> F["Create Release Artifact"]
    F --> G["Artifact Repository"]
    G --> H["Deploy to Staging"]
    H --> I["Acceptance and Validation"]
    I --> J{"Release Approved?"}
    J -->|No| K["Wait for Approval"]
    K --> J
    J -->|Yes| L["Deploy to Production"]
```

# 🗁 Continuous Delivery Principles

### 🖆 Automate the Delivery Process

Manual steps introduce inconsistency and increase the possibility of human error.

Automate repeatable activities such as:

* Application compilation.
* Automated testing.
* Artifact packaging.
* Artifact publishing.
* Environment deployment.
* Configuration validation.
* Deployment verification.

Automation makes the delivery process predictable and reproducible.

### 🖆 Maintain a Deployable Main Branch

The main development branch should remain in a state that can be released.

This requires:

* Successful CI checks.
* Passing automated tests.
* Reviewed changes.
* Valid build artifacts.
* Compatible application configuration.
* Controlled database migrations.

A deployable main branch reduces the need for emergency stabilization work before a release.

### 🖆 Build Once, Deploy Many Times

A critical Continuous Delivery principle is to build an artifact once and promote that same artifact through multiple environments.

For example:

```text
Source Code
    |
    v
Build Artifact
    |
    v
Artifact Repository
    |
    +------> Development
    |
    +------> Staging
    |
    +------> Production
```

The artifact should not be rebuilt separately for staging and production.

Rebuilding can introduce differences caused by dependency changes, build environment differences, or inconsistent build configuration.

Instead, promote the exact validated artifact.

### 🖆 Keep Environments Consistent

Development, testing, staging, and production environments should use compatible infrastructure and runtime configurations.

Differences between environments can cause deployment failures.

Important areas include:

* Runtime versions.
* Operating system dependencies.
* Network configuration.
* Database versions.
* Environment variables.
* External service configuration.
* Resource limits.

Environment-specific settings should be managed separately from the application artifact.

### 🖆 Make Releases Low-Risk

Frequent, small releases are generally easier to validate and troubleshoot than large releases containing many unrelated changes.

Reduce release risk through:

* Automated tests.
* Incremental deployments.
* Health checks.
* Monitoring.
* Rollback procedures.
* Feature flags.
* Database migration strategies.

# 🗁 Continuous Delivery Architecture

### 🖆 Main Components

| Component | Responsibility |
|---|---|
| Source repository | Stores application source code |
| CI system | Validates code changes |
| Build system | Produces deployable artifacts |
| Artifact repository | Stores versioned artifacts |
| Deployment pipeline | Promotes artifacts between environments |
| Configuration management | Provides environment-specific configuration |
| Approval system | Controls release authorization |
| Monitoring system | Observes deployment health |

### 🖆 Delivery Pipeline Architecture

```mermaid
flowchart TD
    A["Git Repository"] --> B["CI Pipeline"]
    B --> C["Build and Test"]
    C --> D["Versioned Artifact"]
    D --> E["Artifact Repository"]
    E --> F["Development Deployment"]
    F --> G["Development Validation"]
    G --> H["Staging Deployment"]
    H --> I["Acceptance Tests"]
    I --> J["Production Approval"]
    J --> K["Production Deployment"]
    K --> L["Monitoring"]
```

### 🖆 Artifact Management

An artifact is a versioned output produced by the build process.

Examples include:

* Docker images.
* Java JAR files.
* Compiled frontend bundles.
* Python packages.
* Application archives.
* Helm charts.

Artifacts should be:

* Versioned.
* Immutable after publication.
* Traceable to source commits.
* Stored securely.
* Available to deployment pipelines.
* Retained according to release and recovery requirements.

Example artifact versions:

```text
my-app:1.0.0
my-app:1.0.1
my-app:1.1.0
```

For container images, a digest provides a content-addressed reference to an exact image.

```text
registry.example.com/my-app@sha256:abc123...
```

A production deployment should preferably reference an immutable artifact identity rather than a mutable tag such as `latest`.

# 🗁 Environment Promotion

### 🖆 Development Environment

The development environment is used for early integration and functional validation.

Typical activities:

* Deploy new application builds.
* Validate basic application behavior.
* Test service integrations.
* Verify configuration.
* Detect deployment issues early.

### 🖆 Testing Environment

A testing environment provides a controlled location for automated and manual validation.

Typical activities:

* Integration testing.
* API testing.
* Regression testing.
* Performance testing.
* Security testing.

### 🖆 Staging Environment

Staging should closely resemble production.

Typical activities:

* Acceptance testing.
* Release verification.
* Deployment rehearsal.
* Database migration validation.
* Operational readiness checks.

### 🖆 Production Environment

Production serves actual users and business workloads.

Production deployment should include:

* Release authorization.
* Controlled deployment execution.
* Health verification.
* Monitoring.
* Incident response readiness.
* Rollback or recovery procedures.

### 🖆 Environment Promotion Flow

```mermaid
flowchart LR
    A["Build Artifact"] --> B["Development"]
    B --> C["Testing"]
    C --> D["Staging"]
    D --> E["Production"]
```

The same artifact is promoted between environments. Configuration and deployment parameters may differ, but the application artifact should remain unchanged.

# 🗁 Implementing Continuous Delivery with GitHub Actions

### 🖆 Project Structure

Consider a Node.js application with a Dockerfile:

```text
my-app/
├── src/
│   └── index.js
├── tests/
│   └── index.test.js
├── Dockerfile
├── package.json
├── package-lock.json
└── .github/
    └── workflows/
        └── delivery.yml
```

### 🖆 Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY src ./src

EXPOSE 3000

CMD ["node", "src/index.js"]
```

This example assumes the application has a production start command at `src/index.js`.

### 🖆 Create a Delivery Workflow

Create:

```text
.github/workflows/delivery.yml
```

Example:

```yaml
name: Continuous Delivery

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest

    outputs:
      image: ${{ steps.image.outputs.image }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build

      - name: Set image name
        id: image
        run: |
          echo "image=${REGISTRY}/${IMAGE_NAME,,}:${GITHUB_SHA}" \
            >> "$GITHUB_OUTPUT"

      - name: Login to GitHub Container Registry
        run: |
          echo "${{ secrets.GITHUB_TOKEN }}" | \
            docker login "$REGISTRY" \
            -u "${{ github.actor }}" \
            --password-stdin

      - name: Build Docker image
        run: |
          docker build \
            -t "${{ steps.image.outputs.image }}" .

      - name: Push Docker image
        run: |
          docker push "${{ steps.image.outputs.image }}"

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Deploy to staging
        env:
          IMAGE: ${{ needs.build.outputs.image }}
        run: |
          echo "Deploying ${IMAGE} to staging"
          # Replace with your deployment command.
```

This example demonstrates the delivery pipeline structure. The staging deployment command must be replaced with the actual deployment integration for the target infrastructure.

The image tag uses the commit SHA to provide a traceable version identifier.

### 🖆 Production Approval

GitHub Actions environments can enforce protection rules, including required reviewers where supported by the repository's plan and configuration.

A production job can depend on staging:

```yaml
  deploy-production:
    needs:
      - build
      - deploy-staging

    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy production
        env:
          IMAGE: ${{ needs.build.outputs.image }}
        run: |
          echo "Deploying ${IMAGE} to production"
          # Replace with your production deployment command.
```

Configure the `production` environment with appropriate protection rules.

The production job uses the same image reference produced by the build job.

# 🗁 Deployment Configuration

### 🖆 Separate Configuration from Artifacts

Application configuration should be externalized so the same artifact can run in different environments.

Example:

```javascript
const config = {
  port: process.env.PORT || 3000,
  environment: process.env.NODE_ENV || "development",
  databaseUrl: process.env.DATABASE_URL
};
```

Example environment values:

Development:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/app_dev
```

Staging:

```env
NODE_ENV=staging
PORT=3000
DATABASE_URL=postgresql://staging-db:5432/app
```

Production:

```env
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://production-db:5432/app
```

Production credentials should be supplied through an appropriate secrets-management mechanism rather than committed to source control.

### 🖆 Configuration Validation

Validate required configuration before starting the application.

```javascript
const requiredVariables = [
  "DATABASE_URL",
  "JWT_SECRET"
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing required environment variable: ${variable}`
    );
  }
}
```

Configuration validation prevents applications from starting with incomplete or invalid settings.

# 🗁 Database Changes in Continuous Delivery

### 🖆 Database Migration Management

Application releases frequently require database schema changes.

Examples:

* Creating a table.
* Adding a column.
* Adding an index.
* Changing a constraint.
* Migrating existing data.

Database changes must be coordinated with application deployment.

### 🖆 Backward-Compatible Migrations

Prefer migration strategies that allow old and new application versions to operate during a deployment transition.

A common approach is the expand-and-contract pattern.

```mermaid
flowchart TD
    A["Current Database Schema"] --> B["Expand Schema"]
    B --> C["Deploy Compatible Application"]
    C --> D["Migrate Existing Data"]
    D --> E["Switch Application Usage"]
    E --> F["Remove Obsolete Schema"]
```

For example:

1. Add a new nullable database column.
2. Deploy application code that supports both old and new columns.
3. Backfill existing records.
4. Switch application reads and writes to the new column.
5. Verify compatibility.
6. Remove the old column in a later release.

This approach reduces the risk of application downtime caused by incompatible schema changes.

### 🖆 Migration Safety

Database migration procedures should include:

* Migration version tracking.
* Backup and recovery planning.
* Schema compatibility checks.
* Data integrity validation.
* Execution monitoring.
* Recovery procedures.

A database rollback is not always equivalent to rolling back application code. Destructive schema changes may require a separate recovery or forward-fix strategy.

# 🗁 Release Readiness and Validation

### 🖆 Pre-Deployment Checks

Before production deployment, verify:

* CI pipeline succeeded.
* Required tests passed.
* Artifact version is identified.
* Artifact integrity is verified.
* Configuration is available.
* Secrets are accessible.
* Database migrations are compatible.
* Required approvals are complete.
* Monitoring and alerting are operational.

### 🖆 Post-Deployment Checks

After deployment, verify:

* Application starts successfully.
* Health endpoints return expected results.
* Critical API requests work.
* Database connections are healthy.
* Background workers are running.
* Error rates remain acceptable.
* Resource usage is normal.
* Logs contain no unexpected failures.

### 🖆 Deployment Verification

A health endpoint can provide a basic application availability check.

Example:

```javascript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString()
  });
});
```

A successful health response does not necessarily prove that every application dependency is functioning correctly. Use appropriate readiness checks for critical dependencies.

# 🗁 Continuous Delivery vs Continuous Deployment

### 🖆 Continuous Delivery

Continuous Delivery automates the process of keeping software ready for production release.

Production deployment may require manual approval.

### 🖆 Continuous Deployment

Continuous Deployment automatically deploys every change that passes the required validation stages into production.

| Aspect | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Automated integration | Yes | Yes |
| Automated testing | Yes | Yes |
| Automated artifact creation | Yes | Yes |
| Automated staging delivery | Commonly | Commonly |
| Production approval | Usually required | Not normally required |
| Production deployment | Release decision or approval | Automatically triggered |
| Human release decision | Usually present | Not required for each change |

### 🖆 Relationship Between CI and CD

```mermaid
flowchart TD
    A["Continuous Integration"] --> B["Validated Code"]
    B --> C["Continuous Delivery"]
    C --> D["Production-Ready Artifact"]
    D --> E["Manual Release Approval"]
    E --> F["Production"]
    D --> G["Continuous Deployment"]
    G --> F
```

Continuous Deployment builds on Continuous Delivery by removing the explicit release decision for each qualifying change.

# 🗁 Continuous Delivery Best Practices

### 🖆 Pipeline Design

* Use a version-controlled delivery pipeline.
* Separate build, validation, and deployment responsibilities.
* Reuse the same artifact across environments.
* Keep pipeline stages observable.
* Make deployment operations repeatable.
* Use explicit environment configuration.
* Minimize manual intervention where practical.

### 🖆 Artifact Management

* Generate immutable artifacts.
* Use unique version identifiers.
* Record source commit information.
* Store artifacts in trusted repositories.
* Verify artifact integrity.
* Define artifact retention policies.

### 🖆 Deployment Reliability

* Deploy incrementally when appropriate.
* Use automated health checks.
* Monitor application behavior.
* Prepare rollback and recovery procedures.
* Validate database compatibility.
* Keep release changes small.
* Test deployment procedures regularly.

### 🖆 Security

* Apply least-privilege permissions.
* Protect deployment credentials.
* Avoid exposing secrets in logs.
* Restrict production deployment access.
* Scan dependencies and artifacts.
* Audit production release activity.
* Use trusted and controlled deployment runners.

# 🗁 Common Continuous Delivery Challenges

### 🖆 Environment Differences

**Problem:** An application works in staging but fails in production.

**Possible causes:**

* Different runtime versions.
* Missing environment variables.
* Network restrictions.
* Different database configuration.
* Inconsistent infrastructure.

**Solution:** Standardize environments, externalize configuration, and validate production-like deployment conditions.

### 🖆 Artifact Inconsistency

**Problem:** The production artifact differs from the artifact tested in staging.

**Possible causes:**

* Rebuilding during promotion.
* Mutable image tags.
* Uncontrolled dependency versions.
* Different build environments.

**Solution:** Build once, use immutable artifact references, and promote the exact tested artifact.

### 🖆 Slow Delivery Pipeline

**Problem:** Releases take too long to complete.

**Possible causes:**

* Slow automated tests.
* Repeated dependency installation.
* Sequential independent tasks.
* Manual deployment steps.

**Solution:** Use caching, parallel execution, efficient testing, and automated deployment operations.

### 🖆 Database Compatibility Problems

**Problem:** A new application version cannot operate with the existing database schema.

**Solution:** Use backward-compatible migrations, staged schema changes, and explicit compatibility validation.

### 🖆 Deployment Failures

**Problem:** The application becomes unavailable or unhealthy after deployment.

**Solution:** Use health checks, controlled rollout strategies, monitoring, and tested recovery procedures.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Delivery Pipeline

1. Create a Node.js application.
2. Add automated tests.
3. Build a Docker image.
4. Publish the image to a container registry.
5. Deploy it to a development environment.
6. Verify the application health endpoint.
7. Record the deployed image version.

### 🖆 Exercise: Promote an Artifact

1. Build an application artifact.
2. Publish it with a unique version.
3. Deploy the artifact to development.
4. Promote the same artifact to staging.
5. Run acceptance tests.
6. Promote the same artifact to production.
7. Verify that all environments use the same artifact digest.

### 🖆 Exercise: Add Production Approval

1. Create a staging deployment job.
2. Create a production environment.
3. Configure required reviewers.
4. Add a production deployment job.
5. Verify that production deployment waits for approval.
6. Approve the deployment.
7. Inspect the workflow execution.

### 🖆 Exercise: Implement Database Migration Delivery

1. Create a database migration.
2. Add a backward-compatible schema change.
3. Integrate migration execution into the delivery process.
4. Deploy the application.
5. Verify application and database compatibility.
6. Document the recovery procedure.

### 🖆 Exercise: Validate Release Readiness

1. Prepare a release candidate.
2. Run the complete CI pipeline.
3. Publish an immutable artifact.
4. Deploy to staging.
5. Execute acceptance tests.
6. Verify health checks and logs.
7. Complete a release checklist.
8. Perform a controlled production deployment.

# 🗁 Key Takeaways

* Continuous Delivery keeps software in a deployable state.
* It extends CI with automated packaging, artifact management, and environment delivery.
* Production releases commonly require explicit approval.
* Build once and promote the same artifact across environments.
* Immutable artifacts improve release traceability and consistency.
* Environment-specific configuration should remain separate from application artifacts.
* Database migrations must account for compatibility between application versions.
* Health checks and monitoring help validate deployments.
* Rollback and recovery procedures are essential parts of release readiness.
* Continuous Deployment extends Continuous Delivery by automatically releasing validated changes to production.
