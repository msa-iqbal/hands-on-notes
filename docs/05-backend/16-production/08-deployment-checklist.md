# Deployment Checklist

**Deployment** is the process of making an application available in a target environment so users or other systems can access it.

For a backend application, deployment typically involves:

* Preparing the application for production.
* Configuring environment variables.
* Installing production dependencies.
* Building application artifacts.
* Preparing databases and infrastructure.
* Running database migrations.
* Starting application processes.
* Configuring networking and security.
* Verifying application health.
* Monitoring the deployed application.

A successful deployment is not simply uploading code to a server. It requires ensuring that the application can run reliably, securely, and consistently in its target environment.

# 🗁 Deployment Lifecycle

A typical backend deployment follows this workflow:

```text
Developer Changes
       │
       ▼
  Version Control
       │
       ▼
  CI Pipeline
       │
       ├── Install Dependencies
       ├── Run Linting
       ├── Run Tests
       └── Build Application
       │
       ▼
 Deployment Artifact
       │
       ▼
 Deployment Environment
       │
       ├── Configure Environment
       ├── Prepare Database
       ├── Run Migrations
       ├── Start Application
       └── Verify Health
       │
       ▼
 Production Traffic
       │
       ▼
 Monitoring and Maintenance
```

Each stage should have clear success criteria.

# 🗁 Deployment Environments

Backend applications commonly use multiple environments.

**Development**

Used during active development.

Characteristics:

* Frequent code changes.
* Debugging enabled.
* Local databases or development services.
* Test credentials.
* Detailed development logs.

**Testing**

Used for automated and manual testing.

Characteristics:

* Controlled test data.
* Integration testing.
* API testing.
* Automated test execution.
* Isolated dependencies.

**Staging**

Used to validate a production-like deployment before release.

Characteristics:

* Production-like configuration.
* Similar infrastructure.
* Deployment verification.
* Migration testing.
* Release acceptance testing.

**Production**

The live environment used by actual customers or systems.

Characteristics:

* Secure configuration.
* Restricted access.
* Production database.
* Monitoring and alerting.
* Backup and recovery procedures.
* Controlled deployments.

Example:

```text
Development
    │
    ▼
Testing
    │
    ▼
Staging
    │
    ▼
Production
```

Not every organization uses exactly these environments, but separating development and production is essential.

# 🗁 Pre-Deployment Checklist

Before deploying an application, verify that the code and its dependencies are ready.

**Code Quality**

* [ ] Code review is completed.
* [ ] Unnecessary debugging statements are removed.
* [ ] Temporary development code is removed.
* [ ] Linting passes.
* [ ] Formatting checks pass.
* [ ] Type checking passes.
* [ ] No unintended changes are included.

**Testing**

* [ ] Unit tests pass.
* [ ] Integration tests pass.
* [ ] API tests pass.
* [ ] Critical workflows are tested.
* [ ] Authentication and authorization are verified.
* [ ] Error handling is tested.
* [ ] Performance-sensitive operations are checked.

**Dependencies**

* [ ] Production dependencies are declared correctly.
* [ ] Dependency lockfile is committed.
* [ ] Dependency vulnerabilities are reviewed.
* [ ] Unused packages are removed.
* [ ] Runtime and package-manager versions are compatible.

**Configuration**

* [ ] Production environment variables are defined.
* [ ] Secrets are stored securely.
* [ ] Database connection settings are correct.
* [ ] External service credentials are configured.
* [ ] Application port and host settings are correct.
* [ ] CORS configuration is appropriate.

# 🗁 Production Configuration

Production configuration should be separated from application source code.

Typical environment variables:

```env
NODE_ENV=production
PORT=3000

DATABASE_URL=postgresql://user:password@db:5432/app

REDIS_URL=redis://redis:6379

LOG_LEVEL=info
```

The values above are illustrative. Actual credentials should come from a secure secrets-management system.

A Node.js application can read environment variables through `process.env`.

Example:

```typescript
const port = Number(process.env.PORT ?? 3000);

const environment = process.env.NODE_ENV ?? "development";

if (!Number.isInteger(port) || port <= 0 || port > 65535) {
  throw new Error("Invalid PORT configuration");
}

console.log({
  environment,
  port,
});
```

Configuration checklist:

* [ ] Production mode is enabled.
* [ ] Required variables are present.
* [ ] Configuration values are validated at startup.
* [ ] Secrets are not committed to Git.
* [ ] Development credentials are not reused.
* [ ] Sensitive values are not printed in logs.
* [ ] Configuration changes are controlled and documented.

# 🗁 Dependency Installation

Production deployments should install dependencies consistently.

For an npm-based application:

```bash
npm ci --omit=dev
```

This installs dependencies from the lockfile without modifying it and omits development dependencies.

If the deployment process needs development dependencies to build the application, install dependencies and build first, then prepare the production runtime according to the deployment strategy.

Example:

```bash
npm ci
npm run build
npm prune --omit=dev
```

The exact commands depend on the project's build system and deployment packaging.

Checklist:

* [ ] Correct Node.js version is installed.
* [ ] Correct package-manager version is available.
* [ ] Lockfile is used.
* [ ] Production dependencies are installed.
* [ ] Native dependencies are compatible with the deployment platform.
* [ ] Build artifacts are generated successfully.

# 🗁 Application Build

Many backend applications require compilation or bundling before deployment.

For a TypeScript application:

```bash
npm run build
```

Example `package.json` scripts:

```json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "vitest run",
    "lint": "eslint ."
  }
}
```

The production application should execute the compiled output rather than relying on a development watcher.

Checklist:

* [ ] Build command completes successfully.
* [ ] Compiled output exists.
* [ ] Required static assets are included.
* [ ] Runtime dependencies are available.
* [ ] Source maps are handled according to the team's debugging policy.
* [ ] Development-only tools are not required at runtime.

# 🗁 Database Preparation

Database preparation is one of the most important deployment activities.

Before deployment:

* [ ] Database server is available.
* [ ] Database credentials are configured.
* [ ] Network access is restricted appropriately.
* [ ] Database backups are available.
* [ ] Connection pool settings are configured.
* [ ] Required extensions and permissions exist.
* [ ] Database capacity is sufficient.
* [ ] Migration compatibility is reviewed.

Never assume that a database schema is automatically updated when application code changes.

# 🗁 Database Migrations

Database migrations modify the database schema or data to support application changes.

Example:

```bash
npm run migration:run
```

Migration checklist:

* [ ] Migration files are included in the release.
* [ ] Migrations have been tested.
* [ ] Backup and recovery procedures are understood.
* [ ] Migration execution permissions are correct.
* [ ] Destructive changes are reviewed.
* [ ] Long-running migrations are evaluated.
* [ ] Application compatibility is considered.
* [ ] Migration execution is coordinated across deployment instances.

**Backward-Compatible Migrations**

A safer migration strategy is to use an expand-and-contract approach.

For example, renaming a database column directly can break older application instances during a rolling deployment.

A safer sequence:

```text
Expand
  │
  ▼
Add New Column
  │
  ▼
Support Old and New Columns
  │
  ▼
Migrate Existing Data
  │
  ▼
Switch Application to New Column
  │
  ▼
Remove Old Column Later
```

This reduces the risk of deploying application versions that expect different database schemas.

# 🗁 Server and Infrastructure Preparation

Verify that the target infrastructure is ready.

**Server**

* [ ] Operating system is supported.
* [ ] Required runtime is installed.
* [ ] Server resources are sufficient.
* [ ] System updates are applied according to policy.
* [ ] Time synchronization is configured.

**Networking**

* [ ] Required ports are available.
* [ ] Firewall rules are configured.
* [ ] DNS records are correct.
* [ ] Reverse proxy is configured.
* [ ] Load balancer health checks are configured.
* [ ] Internal services can communicate.

**Storage**

* [ ] Disk capacity is sufficient.
* [ ] Required directories exist.
* [ ] File permissions are correct.
* [ ] Persistent data is stored outside ephemeral application storage.
* [ ] Backup storage is available.

**Security**

* [ ] SSH access is restricted.
* [ ] Administrative access is limited.
* [ ] Secrets are protected.
* [ ] TLS certificates are valid.
* [ ] Unnecessary network ports are closed.

# 🗁 Process Management

Production applications should run under a process manager or an orchestrator.

Common approaches include:

* systemd.
* PM2.
* Docker.
* Kubernetes.
* Managed application platforms.

A process manager can provide:

* Automatic restarts.
* Process supervision.
* Log management.
* Startup configuration.
* Resource controls.

Example using PM2:

```bash
npm install -g pm2
```

Start the application:

```bash
pm2 start dist/index.js --name backend-api
```

Inspect processes:

```bash
pm2 status
```

View logs:

```bash
pm2 logs backend-api
```

Configure startup integration:

```bash
pm2 startup
```

Save the current process list:

```bash
pm2 save
```

Follow the startup command printed by PM2 for the target operating system.

Checklist:

* [ ] Application starts correctly.
* [ ] Process supervision is configured.
* [ ] Automatic restart behavior is tested.
* [ ] Logs are accessible.
* [ ] Startup after server reboot is configured.
* [ ] Process limits are appropriate.

# 🗁 Docker Deployment

Docker packages an application and its runtime dependencies into a container image.

Example Dockerfile for a compiled Node.js application:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

RUN npm prune --omit=dev

FROM node:22-alpine AS production

ENV NODE_ENV=production

WORKDIR /app

COPY --from=build --chown=node:node /app/package*.json ./

COPY --from=build --chown=node:node /app/node_modules ./node_modules

COPY --from=build --chown=node:node /app/dist ./dist

USER node

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

The runtime image contains the compiled application and production dependencies rather than the complete development environment.

Build the image:

```bash
docker build -t backend-api:latest .
```

Run the container:

```bash
docker run -d \
  --name backend-api \
  -p 3000:3000 \
  --env-file .env \
  backend-api:latest
```

For production, use immutable image tags or digests instead of relying on the mutable `latest` tag.

Docker deployment checklist:

* [ ] Dockerfile is reviewed.
* [ ] Image builds successfully.
* [ ] Production dependencies are included.
* [ ] Application runs as a non-root user.
* [ ] Secrets are injected securely.
* [ ] Persistent data uses appropriate volumes or external storage.
* [ ] Health checks are configured.
* [ ] Image size is reasonable.
* [ ] Image vulnerabilities are reviewed.
* [ ] Resource limits are configured by the deployment platform.

# 🗁 Reverse Proxy and Load Balancer

A reverse proxy receives client requests and forwards them to backend application instances.

Example:

```text
Client
  │
  ▼
Nginx
  │
  ├────────► Backend Instance 1
  │
  ├────────► Backend Instance 2
  │
  └────────► Backend Instance 3
```

Deployment checks:

* [ ] Reverse proxy points to the correct backend.
* [ ] TLS termination is configured.
* [ ] Forwarded headers are handled correctly.
* [ ] Request body limits are appropriate.
* [ ] Proxy timeouts are configured.
* [ ] WebSocket support is configured if required.
* [ ] Load balancing works correctly.
* [ ] Unhealthy instances are removed from traffic.

When the application runs behind a proxy, configure framework proxy trust settings carefully. Incorrect settings can cause problems with client IP detection, secure cookies, and rate limiting.

# 🗁 TLS and HTTPS

Production applications should protect data in transit.

Checklist:

* [ ] Valid TLS certificates are installed.
* [ ] HTTPS is enabled.
* [ ] Certificate renewal is configured.
* [ ] HTTP redirects to HTTPS where appropriate.
* [ ] Secure cookie settings are enabled.
* [ ] Internal service communication is protected where required.
* [ ] Certificate expiration is monitored.

TLS configuration should be tested before directing production traffic to the application.

# 🗁 CI/CD Pipeline

**Continuous Integration and Continuous Delivery/Deployment (CI/CD)** automates software validation and release processes.

A typical pipeline:

```text
Code Push
    │
    ▼
Install Dependencies
    │
    ▼
Lint and Type Check
    │
    ▼
Run Tests
    │
    ▼
Build Application
    │
    ▼
Build Container Image
    │
    ▼
Security Checks
    │
    ▼
Deploy to Staging
    │
    ▼
Deployment Verification
    │
    ▼
Production Approval
    │
    ▼
Production Deployment
```

Example GitHub Actions workflow:

```yaml
name: Backend CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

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

      - name: Run lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

This is a CI example. A complete deployment workflow would additionally authenticate with the deployment platform, publish a versioned artifact, and deploy it using securely configured credentials.

CI/CD checklist:

* [ ] Pipeline triggers are configured.
* [ ] Dependencies are installed reproducibly.
* [ ] Linting and type checking run.
* [ ] Automated tests run.
* [ ] Build artifacts are generated.
* [ ] Security checks are performed.
* [ ] Deployment credentials are protected.
* [ ] Deployment approvals are configured where necessary.
* [ ] Deployment results are recorded.

# 🗁 Deployment Strategies

Different deployment strategies control how new application versions replace existing versions.

**Recreate Deployment**

The existing application is stopped before the new version starts.

```text
Old Version: Running
       │
       ▼
Old Version: Stopped
       │
       ▼
New Version: Started
```

Advantages:

* Simple to implement.
* Requires fewer resources.

Disadvantages:

* Can cause downtime.
* Failure may interrupt service availability.

**Rolling Deployment**

Instances are updated gradually.

```text
Instance 1: New Version
Instance 2: Old Version
Instance 3: Old Version
       │
       ▼
Instance 1: New Version
Instance 2: New Version
Instance 3: Old Version
       │
       ▼
All Instances: New Version
```

Advantages:

* Gradual replacement.
* Reduced deployment disruption.
* Supports health-based rollout controls.

Disadvantages:

* Requires compatibility between versions.
* Deployment takes longer.
* Rollback can be more complicated.

**Blue-Green Deployment**

Two production environments are maintained.

```text
             Load Balancer
                   │
             ┌─────┴─────┐
             ▼           ▼
          Blue         Green
       Old Version   New Version
             │           │
          Current      Testing
          Traffic
```

After the new environment is validated, traffic switches to it.

Advantages:

* Fast traffic switching.
* Easier application rollback.
* Production-like validation.

Disadvantages:

* Requires additional infrastructure.
* Database compatibility still needs careful handling.

**Canary Deployment**

A new version receives a small portion of production traffic before wider release.

```text
Production Traffic
        │
        ▼
   Traffic Router
        │
        ├── 95% ──► Stable Version
        │
        └── 5% ───► Canary Version
```

If the new version performs well, gradually increase its traffic.

Advantages:

* Limits the impact of failures.
* Uses real production traffic.
* Supports gradual release decisions.

Disadvantages:

* Requires traffic management.
* Needs reliable monitoring.
* Requires careful handling of shared state.

# 🗁 Post-Deployment Verification

A deployment is not complete simply because the deployment command succeeded.

Verify that the new application version is operating correctly.

**Application**

* [ ] Application process is running.
* [ ] Application starts without errors.
* [ ] Correct version is deployed.
* [ ] Required routes are available.
* [ ] Authentication works.
* [ ] Authorization works.
* [ ] Critical workflows succeed.

**Infrastructure**

* [ ] Containers or processes are healthy.
* [ ] CPU and memory are within expected limits.
* [ ] Network connectivity works.
* [ ] Reverse proxy routes traffic correctly.
* [ ] Load balancer health checks pass.

**Database**

* [ ] Database connection succeeds.
* [ ] Migrations completed.
* [ ] Critical queries work.
* [ ] Connection pool is healthy.

**Monitoring**

* [ ] Metrics are being collected.
* [ ] Logs are available.
* [ ] Distributed traces are available where configured.
* [ ] Alerts are functioning.
* [ ] Error rates are normal.
* [ ] Response latency is acceptable.

# 🗁 Smoke Testing

**Smoke Testing** is a quick set of checks that verifies whether the most important application functionality works after deployment.

Example:

```bash
curl -i https://api.example.com/health/live
```

Check readiness:

```bash
curl -i https://api.example.com/health/ready
```

Test an API endpoint:

```bash
curl -i https://api.example.com/api/users
```

A deployment smoke-test script can automate these checks.

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

BASE_URL="https://api.example.com"

check_endpoint() {
  local endpoint="$1"

  local status

  status=$(curl -sS \
    -o /dev/null \
    -w "%{http_code}" \
    "$BASE_URL$endpoint")

  if [[ "$status" != "200" ]]; then
    echo "Failed: $endpoint returned $status"
    exit 1
  fi

  echo "Passed: $endpoint"
}

check_endpoint "/health/live"
check_endpoint "/health/ready"

echo "Deployment smoke tests passed."
```

For authenticated or non-public endpoints, provide appropriate test credentials through a secure mechanism rather than embedding secrets in the script.

# 🗁 Rollback Planning

A deployment should always have a defined recovery strategy.

**Rollback** means returning to a previously working application version or configuration.

Possible rollback triggers:

* Application startup failures.
* Increased error rates.
* Significant latency increases.
* Critical business workflow failures.
* Database compatibility problems.
* Unexpected resource consumption.

A simple image-based rollback:

```bash
docker stop backend-api

docker rm backend-api

docker run -d \
  --name backend-api \
  -p 3000:3000 \
  --env-file .env \
  backend-api:previous
```

This example assumes the previous image is available and the application uses compatible configuration and database schemas.

Rollback checklist:

* [ ] Previous application artifact is available.
* [ ] Previous configuration can be restored.
* [ ] Rollback procedure is documented.
* [ ] Database compatibility is understood.
* [ ] Data recovery requirements are defined.
* [ ] Rollback permissions are available.
* [ ] Rollback has been tested.

An application rollback does not automatically reverse database changes. Database recovery needs a separate strategy.

# 🗁 Zero-Downtime Deployment Considerations

Zero-downtime deployment aims to release new versions without interrupting service availability.

Important considerations:

* Multiple application instances.
* Load balancer health checks.
* Graceful shutdown.
* Connection draining.
* Backward-compatible APIs.
* Backward-compatible database migrations.
* Shared session or cache strategy.
* Safe background job processing.
* Rolling or blue-green deployments.

A common deployment sequence:

```text
Start New Instances
       │
       ▼
Wait for Readiness
       │
       ▼
Send Traffic to New Instances
       │
       ▼
Drain Old Instances
       │
       ▼
Gracefully Stop Old Instances
       │
       ▼
Verify Deployment
```

Graceful shutdown and readiness checks are particularly important for avoiding interrupted requests.

# 🗁 Deployment Documentation

Every production deployment should be traceable.

Record information such as:

* Application name.
* Version or release identifier.
* Deployment timestamp.
* Target environment.
* Source commit.
* Database migration version.
* Deployment strategy.
* Responsible team or operator.
* Verification results.
* Rollback reference.

Example:

```text
Application: Backend API
Environment: Production
Version: v2.4.0
Commit: 8f4a2c1
Deployment: Rolling
Status: Successful
```

Deployment records help with incident investigation, auditing, and release management.

# 🗁 Common Deployment Mistakes

**Deploying Without Testing**

Untested code may introduce regressions.

Run automated tests and verify critical workflows before production release.

**Using Development Configuration**

Development settings may expose debugging information or weaken security.

Use environment-specific production configuration.

**Committing Secrets**

Credentials committed to Git can be exposed through repository history.

Use secure secrets management and rotate exposed credentials.

**Running Migrations Without a Plan**

Destructive migrations can cause downtime or data loss.

Review migration compatibility and recovery procedures.

**Deploying Without Monitoring**

Problems may go unnoticed after release.

Verify metrics, logs, traces, and alerting.

**Using Mutable Image Tags**

A mutable image tag can point to different image contents over time.

Use immutable version tags or image digests.

**Ignoring Graceful Shutdown**

Stopping instances immediately can interrupt active requests and background jobs.

Use controlled process termination and connection draining.

**Skipping Post-Deployment Verification**

A deployment can succeed technically while the application remains unusable.

Run smoke tests and verify critical workflows.

**Ignoring Rollback**

Without a rollback plan, recovery from a failed release becomes slower and riskier.

Prepare and test rollback procedures before deployment.

# 🗁 Deployment Best Practices

* Use separate development, testing, staging, and production environments.
* Keep production configuration outside source code.
* Validate required environment variables at startup.
* Use lockfiles and reproducible builds.
* Automate testing and deployment.
* Build immutable deployment artifacts.
* Use container images where appropriate.
* Run applications with minimal permissions.
* Apply backward-compatible database migrations.
* Secure deployment credentials.
* Use health checks and graceful shutdown.
* Prefer rolling, blue-green, or canary strategies when appropriate.
* Monitor application health immediately after deployment.
* Perform automated smoke tests.
* Maintain a tested rollback procedure.
* Document every production release.
* Restrict production access.
* Review deployment failures and improve the release process.

# 🗁 Practical Exercises

**Exercise: Prepare a Production Build**

Take a Node.js and TypeScript application.

Create a production build and verify that it runs without development tooling.

**Exercise: Configure Production Environment Variables**

Move configuration into environment variables.

Add startup validation for required values.

**Exercise: Prepare a Staging Environment**

Deploy the application to a separate staging environment.

Use a separate database and credentials.

**Exercise: Create a Docker Image**

Write a production Dockerfile.

Build the image and run the application in a container.

**Exercise: Configure a Reverse Proxy**

Deploy Nginx in front of your backend.

Configure HTTPS and request forwarding.

**Exercise: Automate CI**

Create a GitHub Actions workflow that:

* Installs dependencies.
* Runs linting.
* Runs tests.
* Builds the application.

**Exercise: Implement Database Migrations**

Create a migration and apply it during a controlled deployment.

Test application compatibility before and after the migration.

**Exercise: Implement Smoke Tests**

Write a script that checks application health and critical API endpoints.

Run it after deployment.

**Exercise: Practice Rolling Deployment**

Deploy two application instances.

Replace one instance at a time while maintaining service availability.

**Exercise: Practice Rollback**

Deploy a deliberately faulty application version in a test environment.

Detect the problem and restore the previous version.

**Exercise: Document a Release**

Create a deployment record containing the version, commit, environment, migration status, and verification results.

# 🗁 Key Takeaways

* Deployment makes an application available in a target environment.
* Production deployment involves application code, configuration, infrastructure, databases, and networking.
* Development, testing, staging, and production environments serve different purposes.
* Reproducible builds and lockfiles improve deployment consistency.
* Production secrets must be managed securely.
* Database migrations require compatibility and recovery planning.
* Process managers and container orchestrators help maintain application processes.
* Reverse proxies and load balancers manage incoming traffic.
* CI/CD automates validation and release workflows.
* Rolling, blue-green, and canary deployments reduce deployment risk in different ways.
* Post-deployment smoke tests verify critical functionality.
* Rollback procedures are essential for production recovery.
* Monitoring and health checks help confirm deployment success.
* Deployment documentation improves traceability and incident response.

# 🗁 Further Reading

* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
* [Docker Documentation](https://docs.docker.com/)
* [Docker Build Documentation](https://docs.docker.com/build/)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* [Kubernetes Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [PM2 Documentation](https://pm2.keymetrics.io/docs/usage/quick-start/)
* [Twelve-Factor App](https://12factor.net/)
