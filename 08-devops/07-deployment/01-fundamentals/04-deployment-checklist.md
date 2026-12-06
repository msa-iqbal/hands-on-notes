# Deployment Checklist

A deployment checklist is a structured set of verification steps used to ensure that an application release is ready to be deployed, deployed correctly, and operating as expected.

It helps development and operations teams reduce human errors, identify potential risks, maintain deployment consistency, and recover from failures.

A well-designed checklist covers the entire deployment lifecycle, including preparation, testing, security, infrastructure, execution, verification, and post-deployment monitoring.

# 🗁 Why Deployment Checklists Matter

### 🖆 Benefits of Deployment Checklists

Deployment checklists help teams:

* Reduce deployment mistakes.
* Standardize release procedures.
* Verify application readiness.
* Confirm infrastructure availability.
* Protect production credentials.
* Validate database changes.
* Reduce service interruptions.
* Improve deployment traceability.
* Prepare for rollback.
* Ensure post-deployment verification.

### 🖆 Deployment Checklist Lifecycle

```mermaid
flowchart TD
    A[Deployment Preparation] --> B[Code and Build Validation]
    B --> C[Testing]
    C --> D[Security Review]
    D --> E[Infrastructure Readiness]
    E --> F[Deployment Approval]
    F --> G[Execute Deployment]
    G --> H[Health Verification]
    H --> I{Healthy?}
    I -->|Yes| J[Post-Deployment Monitoring]
    I -->|No| K[Rollback or Remediation]
    K --> L[Incident Investigation]
    J --> M[Deployment Complete]
```

# 🗁 Pre-Deployment Checklist

Pre-deployment verification ensures that the release is ready before deployment begins.

### 🖆 Source Code Verification

* [ ] Confirm the correct repository.
* [ ] Confirm the target branch or release tag.
* [ ] Verify the intended Git commit.
* [ ] Review merged pull requests.
* [ ] Check for uncommitted or unintended changes.
* [ ] Confirm that required code reviews are complete.
* [ ] Verify that the release contains only intended changes.

Useful Git commands:

```bash
git status

git branch --show-current

git log -1 --oneline

git rev-parse HEAD
```

### 🖆 Build Verification

* [ ] Confirm that the build completes successfully.
* [ ] Verify the application version.
* [ ] Check build output.
* [ ] Confirm dependencies are installed.
* [ ] Verify that the artifact is generated.
* [ ] Confirm that the artifact is stored in the expected location.
* [ ] Ensure that the artifact is traceable to its source commit.

Example:

```bash
npm ci

npm run build

ls -lah dist/
```

### 🖆 Testing Verification

* [ ] Unit tests pass.
* [ ] Integration tests pass.
* [ ] API tests pass.
* [ ] Functional tests pass.
* [ ] Regression tests pass.
* [ ] Critical user workflows are validated.
* [ ] Test coverage meets project requirements.
* [ ] No unresolved critical defects remain.

Example:

```bash
npm test

npm run test:integration

npm run test:e2e
```

### 🖆 Dependency Verification

* [ ] Check dependency versions.
* [ ] Review dependency updates.
* [ ] Scan for known vulnerabilities.
* [ ] Confirm lockfiles are committed.
* [ ] Verify compatibility with the target runtime.
* [ ] Confirm private package access.
* [ ] Remove unnecessary dependencies where appropriate.

### 🖆 Artifact Verification

* [ ] Confirm the correct artifact name.
* [ ] Verify artifact version.
* [ ] Verify artifact integrity.
* [ ] Confirm artifact registry access.
* [ ] Ensure that the artifact is available to the deployment pipeline.
* [ ] Record the artifact digest when applicable.

For Docker images:

```bash
docker image inspect my-app:1.0.0
```

Inspect image layers and metadata:

```bash
docker history my-app:1.0.0
```

# 🗁 Configuration Checklist

Configuration errors can cause an otherwise successful deployment to fail at runtime.

### 🖆 Environment Configuration

* [ ] Confirm the target environment.
* [ ] Verify environment variables.
* [ ] Validate application configuration files.
* [ ] Confirm the correct API endpoints.
* [ ] Verify database connection settings.
* [ ] Check cache configuration.
* [ ] Confirm logging configuration.
* [ ] Verify feature flag settings.
* [ ] Ensure required configuration values are available.

### 🖆 Secrets Verification

* [ ] Confirm required secrets exist.
* [ ] Verify secret names and references.
* [ ] Confirm that the deployment identity can access required secrets.
* [ ] Verify secret expiration dates where applicable.
* [ ] Ensure production credentials are not reused in lower environments.
* [ ] Confirm that secret values are not exposed in logs.
* [ ] Verify that credentials are not included in artifacts.

### 🖆 Configuration Consistency

* [ ] Confirm runtime versions.
* [ ] Verify operating system compatibility.
* [ ] Check application port configuration.
* [ ] Confirm filesystem paths.
* [ ] Verify timezone settings where relevant.
* [ ] Check resource limits.
* [ ] Review infrastructure configuration changes.

# 🗁 Infrastructure Readiness Checklist

The target infrastructure must be prepared before deploying the application.

### 🖆 Server Readiness

* [ ] Confirm target servers are reachable.
* [ ] Verify CPU and memory availability.
* [ ] Check available disk space.
* [ ] Verify operating system compatibility.
* [ ] Confirm required runtime installation.
* [ ] Check application service permissions.
* [ ] Verify deployment user access.
* [ ] Confirm required system packages.

Useful Linux commands:

```bash
uptime

free -h

df -h

uname -a

systemctl status nginx
```

### 🖆 Network Readiness

* [ ] Verify DNS resolution.
* [ ] Confirm firewall rules.
* [ ] Check required ports.
* [ ] Verify outbound connectivity.
* [ ] Confirm load balancer configuration.
* [ ] Check reverse proxy configuration.
* [ ] Verify access to required external services.
* [ ] Confirm TLS certificate validity.

Useful commands:

```bash
getent hosts example.com

curl -I https://example.com

ss -tulpn
```

### 🖆 Database Readiness

* [ ] Confirm database availability.
* [ ] Verify database credentials.
* [ ] Check available storage.
* [ ] Review connection limits.
* [ ] Confirm backup availability.
* [ ] Validate pending migrations.
* [ ] Check database compatibility.
* [ ] Verify application database permissions.
* [ ] Confirm the recovery procedure.

### 🖆 Container and Kubernetes Readiness

For Docker:

* [ ] Confirm Docker daemon availability.
* [ ] Verify image registry connectivity.
* [ ] Confirm required image versions.
* [ ] Check container resource requirements.
* [ ] Verify volume mounts.
* [ ] Check container networking.

For Kubernetes:

* [ ] Confirm cluster availability.
* [ ] Verify node health.
* [ ] Check namespace configuration.
* [ ] Confirm RBAC permissions.
* [ ] Validate ConfigMaps and Secrets.
* [ ] Check resource quotas.
* [ ] Verify storage availability.
* [ ] Confirm deployment manifests.

Useful commands:

```bash
kubectl get nodes

kubectl get namespaces

kubectl get pods -A

kubectl get storageclass
```

# 🗁 Security Checklist

Security verification ensures that the deployment does not introduce unnecessary risks.

### 🖆 Application Security

* [ ] Review critical security findings.
* [ ] Scan application dependencies.
* [ ] Validate authentication and authorization.
* [ ] Check input validation.
* [ ] Confirm secure cookie settings.
* [ ] Verify TLS usage.
* [ ] Check security-related configuration.
* [ ] Review exposed application endpoints.

### 🖆 Infrastructure Security

* [ ] Verify firewall policies.
* [ ] Restrict administrative access.
* [ ] Confirm least-privilege permissions.
* [ ] Check SSH configuration.
* [ ] Verify server patch status.
* [ ] Confirm database network restrictions.
* [ ] Review container security settings.
* [ ] Validate production access controls.

### 🖆 CI/CD Security

* [ ] Review workflow permissions.
* [ ] Verify deployment secrets.
* [ ] Check third-party action references.
* [ ] Confirm protected production environments.
* [ ] Review deployment approval requirements.
* [ ] Validate artifact provenance.
* [ ] Check pipeline execution logs for sensitive data.

# 🗁 Database Migration Checklist

Database changes require special attention because application rollback does not automatically reverse database modifications.

### 🖆 Before Migration

* [ ] Review migration scripts.
* [ ] Verify schema compatibility.
* [ ] Confirm database backups.
* [ ] Estimate migration duration.
* [ ] Check table sizes and indexes.
* [ ] Identify locking risks.
* [ ] Validate rollback or recovery options.
* [ ] Test migrations in staging.

### 🖆 During Migration

* [ ] Monitor migration execution.
* [ ] Check database errors.
* [ ] Monitor locks and long-running queries.
* [ ] Verify migration completion.
* [ ] Confirm application compatibility.

### 🖆 After Migration

* [ ] Verify schema changes.
* [ ] Validate critical queries.
* [ ] Check data consistency.
* [ ] Confirm application connectivity.
* [ ] Monitor database performance.
* [ ] Record migration results.

# 🗁 Deployment Execution Checklist

Once preparation is complete, the deployment can begin.

### 🖆 Deployment Approval

* [ ] Confirm deployment authorization.
* [ ] Verify the target environment.
* [ ] Confirm release version.
* [ ] Review deployment schedule.
* [ ] Notify relevant stakeholders.
* [ ] Confirm operational support availability.
* [ ] Verify rollback readiness.

### 🖆 Deployment Procedure

* [ ] Start the approved deployment pipeline.
* [ ] Confirm artifact retrieval.
* [ ] Verify environment configuration.
* [ ] Apply database migrations when required.
* [ ] Deploy the application.
* [ ] Update service configuration if needed.
* [ ] Restart or replace application instances as required.
* [ ] Confirm the deployment command completed successfully.
* [ ] Record deployment details.

### 🖆 Deployment Record

Record important release information.

| Field | Example |
|---|---|
| Application | Customer Portal |
| Version | 2.4.0 |
| Environment | Production |
| Git commit | `a1b2c3d` |
| Artifact | `customer-portal:2.4.0` |
| Deployment method | Kubernetes |
| Started at | Recorded timestamp |
| Completed at | Recorded timestamp |
| Status | Successful |
| Responsible system | GitHub Actions |

Avoid storing credentials or other sensitive values in deployment records.

# 🗁 Post-Deployment Checklist

A deployment is not complete simply because the deployment command succeeds.

The application must be verified after deployment.

### 🖆 Application Health

* [ ] Verify application process status.
* [ ] Confirm HTTP health endpoint response.
* [ ] Check application startup logs.
* [ ] Verify database connectivity.
* [ ] Test critical API endpoints.
* [ ] Validate authentication.
* [ ] Confirm frontend availability.
* [ ] Check background workers.
* [ ] Verify scheduled jobs where applicable.

Example:

```bash
curl -f http://localhost:3000/health
```

A successful health response should indicate that the application is ready to serve requests according to the endpoint's intended semantics.

### 🖆 Functional Verification

* [ ] Test login and logout.
* [ ] Verify critical business operations.
* [ ] Test important application workflows.
* [ ] Confirm data persistence.
* [ ] Verify integrations.
* [ ] Check file uploads and downloads.
* [ ] Validate expected user permissions.

### 🖆 Performance Verification

* [ ] Check response times.
* [ ] Monitor CPU utilization.
* [ ] Monitor memory usage.
* [ ] Inspect database performance.
* [ ] Check request error rates.
* [ ] Verify connection pool behavior.
* [ ] Monitor traffic distribution.

### 🖆 Monitoring and Logging

* [ ] Confirm application logs are being collected.
* [ ] Verify metrics are available.
* [ ] Check dashboards.
* [ ] Confirm alerts are active.
* [ ] Review error logs.
* [ ] Monitor infrastructure health.
* [ ] Watch for unexpected traffic patterns.

# 🗁 Rollback Readiness Checklist

Every production deployment should have a recovery strategy.

### 🖆 Before Deployment

* [ ] Identify the previous stable version.
* [ ] Confirm the previous artifact is available.
* [ ] Verify rollback permissions.
* [ ] Review database compatibility.
* [ ] Identify configuration rollback requirements.
* [ ] Document rollback commands.
* [ ] Confirm incident communication procedures.

### 🖆 During Rollback

* [ ] Stop or isolate the unhealthy release if necessary.
* [ ] Restore the previous application version.
* [ ] Restore compatible configuration.
* [ ] Check database compatibility.
* [ ] Verify application health.
* [ ] Confirm traffic is routed correctly.

### 🖆 After Rollback

* [ ] Verify critical application workflows.
* [ ] Inspect logs and errors.
* [ ] Confirm service availability.
* [ ] Notify stakeholders.
* [ ] Record the rollback.
* [ ] Investigate the original deployment failure.

# 🗁 Deployment Checklist Templates

### 🖆 Basic Deployment Checklist

Use this checklist for a small application deployment.

* [ ] Code reviewed.
* [ ] Build successful.
* [ ] Tests passed.
* [ ] Artifact verified.
* [ ] Environment configuration checked.
* [ ] Secrets verified.
* [ ] Server available.
* [ ] Database available.
* [ ] Backup confirmed.
* [ ] Deployment approved.
* [ ] Application deployed.
* [ ] Health checks passed.
* [ ] Logs reviewed.
* [ ] Monitoring verified.
* [ ] Deployment recorded.

### 🖆 Production Deployment Checklist

Use this checklist for a controlled production release.

**Release preparation**

* [ ] Release scope approved.
* [ ] Source commit verified.
* [ ] Artifact version recorded.
* [ ] Test results reviewed.
* [ ] Security findings reviewed.
* [ ] Staging validation completed.

**Infrastructure**

* [ ] Production capacity checked.
* [ ] Network connectivity verified.
* [ ] Database readiness confirmed.
* [ ] Backups verified.
* [ ] Monitoring and alerts active.

**Security**

* [ ] Secrets verified.
* [ ] Permissions reviewed.
* [ ] Deployment identity validated.
* [ ] Production approval completed.

**Execution**

* [ ] Deployment initiated.
* [ ] Database changes completed.
* [ ] Application updated.
* [ ] Service health verified.
* [ ] Traffic routing validated.

**Recovery**

* [ ] Rollback procedure available.
* [ ] Previous artifact accessible.
* [ ] Database recovery strategy confirmed.

**Post-deployment**

* [ ] Critical workflows tested.
* [ ] Error rates reviewed.
* [ ] Performance checked.
* [ ] Stakeholders notified.
* [ ] Release record updated.

# 🗁 Deployment Automation

### 🖆 Automating Checklist Verification

Many checklist items can be automated through CI/CD pipelines.

Example GitHub Actions workflow:

```yaml
name: Deployment Validation

on:
  workflow_dispatch:

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Verify Required Files
        run: |
          test -f package.json
          test -f package-lock.json

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build
```

This workflow automates basic source, dependency, test, and build verification.

### 🖆 Automated Health Checks

A deployment pipeline can validate application availability.

```yaml
- name: Verify Application Health
  run: |
    for attempt in $(seq 1 10); do
      if curl -fsS https://example.com/health; then
        exit 0
      fi

      sleep 5
    done

    echo "Application health check failed"
    exit 1
```

This example retries the health endpoint before reporting failure.

### 🖆 Automated Deployment Gates

A deployment gate prevents progression when required conditions are not satisfied.

Examples:

* Failed tests.
* Critical security vulnerabilities.
* Missing approval.
* Unavailable infrastructure.
* Unhealthy application.
* Failed database migration.

Automated gates make deployment decisions more consistent.

# 🗁 Deployment Checklist Best Practices

### 🖆 Keep Checklists Practical

Use actionable items that can be verified objectively.

Avoid vague statements such as "check everything."

Prefer specific checks such as "verify the production database connection using the application health endpoint."

### 🖆 Assign Responsibility

Define who is responsible for:

* Release approval.
* Deployment execution.
* Database migration.
* Infrastructure readiness.
* Post-deployment verification.
* Rollback decisions.

### 🖆 Automate Repeatable Checks

Automate tests, artifact validation, configuration checks, and health verification.

### 🖆 Adapt Checklists to Risk

A small internal application may need a lightweight checklist, while a critical financial or healthcare system requires more extensive controls.

### 🖆 Keep Checklists Updated

Review checklist items after:

* Production incidents.
* Failed deployments.
* Infrastructure changes.
* Security findings.
* New application requirements.

### 🖆 Preserve Deployment Evidence

Keep deployment logs, approvals, test results, artifact identifiers, and rollback records according to organizational retention requirements.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Deployment Checklist

1. Select a sample application.
2. Identify its deployment requirements.
3. Create pre-deployment checks.
4. Add infrastructure checks.
5. Add security checks.
6. Define post-deployment verification.
7. Document rollback requirements.

### 🖆 Exercise: Automate Pre-Deployment Validation

1. Create a GitHub Actions workflow.
2. Validate required project files.
3. Install dependencies.
4. Run automated tests.
5. Build the application.
6. Fail the workflow when any required step fails.

### 🖆 Exercise: Implement a Health Check

1. Add a `/health` endpoint.
2. Deploy the application to a test server.
3. Add a CI/CD health-check step.
4. Simulate an unavailable application.
5. Verify that the deployment pipeline detects the failure.
6. Restore application availability.

### 🖆 Exercise: Practice Rollback Readiness

1. Deploy version `1.0.0`.
2. Record the artifact identifier.
3. Deploy version `1.1.0`.
4. Introduce an application failure.
5. Redeploy version `1.0.0`.
6. Verify application functionality.
7. Document the recovery process.

# 🗁 Key Takeaways

* Deployment checklists standardize application release procedures.
* Pre-deployment checks verify code, builds, tests, dependencies, and artifacts.
* Configuration and secrets must be validated before deployment.
* Infrastructure, networking, and database readiness are essential.
* Security checks protect application and infrastructure resources.
* Database migrations require independent planning and recovery procedures.
* Deployment execution should be authorized and traceable.
* Post-deployment checks verify application health and business functionality.
* Rollback readiness should be established before production deployment.
* Automation reduces repetitive manual verification.
* Checklists should evolve with application architecture and operational experience.
