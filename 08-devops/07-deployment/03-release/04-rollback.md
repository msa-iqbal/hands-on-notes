# Deployment Rollback

Deployment rollback is the process of restoring an application or system to a previously known-good state after a new deployment causes failures, regressions, or unexpected behavior.

Rollback is an important part of release management because even thoroughly tested releases can introduce production problems.

A well-designed rollback strategy reduces downtime, limits user impact, and helps maintain service reliability.

# 🗁 Why Deployment Rollback Is Important

Software deployments can fail for several reasons:

* Application bugs.
* Incorrect configuration.
* Database migration problems.
* Dependency incompatibilities.
* Infrastructure failures.
* Performance regressions.
* Security issues.
* External service incompatibilities.
* Resource exhaustion.

When a deployment causes unacceptable problems, rollback provides a recovery path.

### 🖆 Example: Failed Deployment

Suppose an application currently runs version `2.4.0`.

A new version, `2.5.0`, introduces a serious authentication defect.

```text
Before Deployment:

Production
    |
    v
Application v2.4.0
    |
    v
Healthy


New Deployment:

Production
    |
    v
Application v2.5.0
    |
    v
Authentication Failure
    |
    v
Rollback Required


After Rollback:

Production
    |
    v
Application v2.4.0
    |
    v
Service Restored
```

The previous version is restored while the engineering team investigates the defect.

# 🗁 Deployment Rollback Lifecycle

A rollback process should be planned before a production deployment begins.

### 🖆 Detect the Failure

Identify whether the new release is causing unacceptable problems.

Detection methods include:

* Health-check failures.
* Increased HTTP error rates.
* High response latency.
* Failed background jobs.
* Database errors.
* Monitoring alerts.
* User reports.
* Failed smoke tests.

### 🖆 Evaluate the Impact

Determine the severity and scope of the problem.

Consider:

* Number of affected users.
* Critical application functionality.
* Data integrity.
* Security implications.
* Service availability.
* Business impact.

### 🖆 Initiate Rollback

Select the appropriate recovery procedure.

Depending on the architecture, this may involve:

* Restoring the previous application image.
* Switching traffic to the previous environment.
* Reverting a Kubernetes Deployment.
* Restoring previous configuration.
* Disabling a feature flag.
* Reverting an infrastructure change.

### 🖆 Verify Recovery

Confirm that the restored version is healthy.

Verify:

* Application availability.
* Critical API endpoints.
* Database connectivity.
* Authentication.
* Background processing.
* Error rates.
* Response latency.

### 🖆 Investigate the Failure

After service recovery, identify the root cause.

Document the incident and prepare corrective actions before attempting another release.

### 🖆 Rollback Lifecycle Diagram

```mermaid id="x9m4kf"
flowchart TD
    A[Deploy New Version] --> B[Monitor Application]
    B --> C{Release Healthy?}
    C -->|Yes| D[Continue Monitoring]
    C -->|No| E[Assess Impact]
    E --> F{Rollback Required?}
    F -->|No| G[Apply Mitigation]
    F -->|Yes| H[Initiate Rollback]
    H --> I[Restore Previous State]
    I --> J[Verify Recovery]
    J --> K{Service Healthy?}
    K -->|No| L[Escalate Recovery]
    K -->|Yes| M[Investigate Root Cause]
    M --> N[Document Incident]
```

# 🗁 Types of Rollback

Different rollback strategies are appropriate for different deployment architectures.

### 🖆 Application Rollback

Restores the previous application version.

Example:

```text
Current Version: 2.5.0
Previous Version: 2.4.0

Rollback:

2.5.0 → 2.4.0
```

This is one of the most common rollback approaches.

### 🖆 Configuration Rollback

Restores previous application or infrastructure configuration.

Examples include:

* Environment variables.
* Feature settings.
* Nginx configuration.
* Kubernetes ConfigMaps.
* Load balancer settings.
* Service connection settings.

Configuration rollback is particularly useful when application code is correct but deployment configuration is faulty.

### 🖆 Infrastructure Rollback

Restores infrastructure to a previous configuration.

Examples include:

* Reverting Terraform changes.
* Restoring previous load balancer settings.
* Reverting firewall rules.
* Restoring previous network configuration.
* Reverting infrastructure resource definitions.

Infrastructure rollback may require additional care because infrastructure changes can affect persistent resources and external systems.

### 🖆 Database Rollback

Attempts to reverse database schema or data changes.

Examples include:

* Reversing schema migrations.
* Restoring a database backup.
* Replaying transaction logs.
* Executing a compensating data migration.

Database rollback is more complex than application rollback because data changes may be irreversible or incompatible with older application versions.

### 🖆 Traffic Rollback

Redirects production traffic away from a faulty release.

For example, in a blue-green deployment:

```text
Before:

Users
  |
  v
Load Balancer
  |
  v
Green Environment (v2.5.0)


After Rollback:

Users
  |
  v
Load Balancer
  |
  v
Blue Environment (v2.4.0)
```

The previous environment remains available and can receive traffic again.

# 🗁 Rollback vs Rollforward

Rollback and rollforward are two different recovery approaches.

### 🖆 Rollback

Rollback restores a previous known-good version.

Example:

```text
v2.4.0 → v2.5.0 → Failure

Rollback:

v2.5.0 → v2.4.0
```

### 🖆 Rollforward

Rollforward fixes the problem by deploying a new version.

Example:

```text
v2.4.0 → v2.5.0 → Failure

Rollforward:

v2.5.0 → v2.5.1
```

### 🖆 Comparison

| Characteristic | Rollback | Rollforward |
|---|---|---|
| Approach | Restore previous version | Deploy a corrected version |
| Recovery target | Known-good release | New fixed release |
| Speed | Often faster when prepared | Depends on fix and testing |
| Code changes | Usually restores old code | Introduces corrected code |
| Database compatibility | Must be considered | Must be considered |
| Best use | Immediate recovery | Permanent correction |

A rollback is not always safer. If the database has already undergone an incompatible migration, restoring the old application may make the situation worse.

# 🗁 Rollback Strategies by Deployment Type

### 🖆 Recreate Deployment

A recreate deployment replaces the current application version with a new version.

Rollback requires deploying the previous version again.

```text
Current:
v2.5.0

Rollback:
Deploy v2.4.0
```

There may be downtime while the previous version starts and becomes healthy.

### 🖆 Rolling Deployment

A rolling deployment gradually replaces old application instances.

If the new version fails, the rollout can be stopped and the previous version restored.

Example:

```bash
kubectl rollout undo deployment/my-app
```

Kubernetes restores the previous Deployment revision when available.

### 🖆 Blue-Green Deployment

Blue-green deployment maintains two environments.

Rollback usually involves switching traffic back to the previous environment.

```text
Active: Green v2.5.0
Previous: Blue v2.4.0

Rollback:
Switch traffic to Blue
```

This can provide rapid traffic recovery when the previous environment remains healthy and compatible.

### 🖆 Canary Deployment

Canary deployment sends a small percentage of traffic to a new version.

If monitoring detects a problem, traffic can be returned to the stable version.

```text
Before:

Stable: 90%
Canary: 10%

After Rollback:

Stable: 100%
Canary: 0%
```

### 🖆 Shadow Deployment

Shadow deployment does not expose shadow responses to users.

If the new version behaves incorrectly, the shadow environment can be stopped without changing the production response path.

This is usually a test-environment shutdown rather than a traditional production rollback.

# 🗁 Docker Deployment Rollback

Docker deployments can restore an earlier application image.

### 🖆 Versioned Docker Images

Use explicit image tags:

```bash
docker pull registry.example.com/my-app:2.4.0

docker pull registry.example.com/my-app:2.5.0
```

Deploy the new version:

```bash
docker stop my-app

docker rm my-app

docker run -d \
  --name my-app \
  -p 3000:3000 \
  registry.example.com/my-app:2.5.0
```

### 🖆 Rollback to Previous Image

If version `2.5.0` fails:

```bash
docker stop my-app

docker rm my-app

docker run -d \
  --name my-app \
  -p 3000:3000 \
  registry.example.com/my-app:2.4.0
```

### 🖆 Verify the Running Container

```bash
docker ps
```

Inspect container details:

```bash
docker inspect my-app
```

Check application logs:

```bash
docker logs my-app
```

Verify the application endpoint:

```bash
curl -f http://localhost:3000/health
```

For production environments, use an orchestrator or deployment controller to coordinate instance replacement, health checks, and traffic management.

# 🗁 Docker Compose Rollback

Docker Compose can deploy a previous image version by updating the image reference.

### 🖆 Compose Configuration

```yaml
services:
  app:
    image: registry.example.com/my-app:2.5.0
    ports:
      - "3000:3000"
    restart: unless-stopped
```

### 🖆 Rollback Procedure

Change the image version:

```yaml
services:
  app:
    image: registry.example.com/my-app:2.4.0
    ports:
      - "3000:3000"
    restart: unless-stopped
```

Pull the previous image:

```bash
docker compose pull app
```

Recreate the service:

```bash
docker compose up -d --no-deps app
```

Verify the service:

```bash
docker compose ps
```

Inspect logs:

```bash
docker compose logs app
```

Keep previous Compose files and environment configurations under version control so that a rollback restores a compatible deployment configuration.

# 🗁 Kubernetes Rollback

Kubernetes provides built-in rollout history and rollback functionality for Deployments.

### 🖆 Inspect Deployment Status

```bash
kubectl get deployments
```

Inspect rollout status:

```bash
kubectl rollout status deployment/my-app
```

### 🖆 View Rollout History

```bash
kubectl rollout history deployment/my-app
```

Inspect a specific revision:

```bash
kubectl rollout history deployment/my-app --revision=2
```

### 🖆 Rollback to Previous Revision

```bash
kubectl rollout undo deployment/my-app
```

### 🖆 Rollback to a Specific Revision

```bash
kubectl rollout undo deployment/my-app --to-revision=2
```

### 🖆 Verify Rollback

```bash
kubectl rollout status deployment/my-app
```

Check running Pods:

```bash
kubectl get pods
```

Inspect Deployment details:

```bash
kubectl describe deployment my-app
```

### 🖆 Kubernetes Rollback Example

```mermaid id="a1k7wp"
flowchart TD
    A[Deployment v2.4.0] --> B[Deploy v2.5.0]
    B --> C[Monitor New Release]
    C --> D{Healthy?}
    D -->|Yes| E[Keep v2.5.0]
    D -->|No| F[kubectl rollout undo]
    F --> G[Restore Previous Revision]
    G --> H[Verify Pods and Services]
    H --> I{Healthy?}
    I -->|Yes| J[Recovery Complete]
    I -->|No| K[Investigate Further]
```

Kubernetes Deployment history is useful for application rollback, but it does not automatically restore database state, external infrastructure, or application data.

# 🗁 Nginx Traffic Rollback

Nginx can direct requests to different application versions through upstream configuration.

### 🖆 Initial Configuration

```nginx
upstream backend {
    server 127.0.0.1:3002;
}

server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://backend;
    }
}
```

Assume port `3002` hosts the new application.

### 🖆 Rollback Configuration

Change the upstream to the previous application:

```nginx
upstream backend {
    server 127.0.0.1:3001;
}

server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://backend;
    }
}
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Verify the application:

```bash
curl -I http://example.com
```

A configuration rollback should preserve the previous working configuration and verify that the target application is healthy before switching traffic.

# 🗁 Database Rollback

Database rollback requires special planning because application versions and database schemas are often tightly coupled.

### 🖆 Schema Migration Rollback

Suppose a migration adds a column:

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(100);
```

A corresponding reverse migration might be:

```sql
ALTER TABLE users
DROP COLUMN display_name;
```

However, dropping a column permanently removes its data.

A reverse migration should not be executed automatically without evaluating its data-loss implications.

### 🖆 Migration Rollback with Transactions

For database operations that support transactional execution:

```sql
BEGIN;

ALTER TABLE users
ADD COLUMN display_name VARCHAR(100);

-- Perform validation.

COMMIT;
```

If validation fails before committing:

```sql
ROLLBACK;
```

Transactional rollback reverses uncommitted changes. It does not reverse changes that have already been committed.

### 🖆 Expand-and-Contract Migration

Expand-and-contract is a database migration strategy designed to maintain compatibility between old and new application versions.

It has three main stages.

**Expand**

Add new database structures without immediately removing old structures.

**Migrate**

Update application code and migrate data while supporting both old and new structures as needed.

**Contract**

Remove obsolete structures after all application instances and consumers no longer depend on them.

Example:

```text
Stage 1: Expand
Add new_column

Stage 2: Migrate
Application supports old_column and new_column

Stage 3: Contract
Remove old_column after migration is complete
```

This strategy makes rolling deployments and application rollback safer because older application versions can continue working during the transition.

# 🗁 Automated Rollback

Automated rollback uses deployment pipelines and monitoring systems to initiate recovery when predefined conditions are met.

### 🖆 Rollback Triggers

Possible triggers include:

* Deployment health-check failures.
* Error rates exceeding a threshold.
* Critical API failures.
* Excessive response latency.
* Failed smoke tests.
* Application crash loops.
* Failed readiness checks.

### 🖆 Example: GitHub Actions Rollback Workflow

The following workflow demonstrates a manual rollback trigger for a Docker-based deployment using SSH.

```yaml
name: Rollback Production

on:
  workflow_dispatch:
    inputs:
      version:
        description: Previous application version
        required: true
        type: string

jobs:
  rollback:
    runs-on: ubuntu-latest

    steps:
      - name: Restore previous version
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.PRODUCTION_HOST }}
          username: ${{ secrets.PRODUCTION_USER }}
          key: ${{ secrets.PRODUCTION_SSH_KEY }}
          script: |
            docker pull registry.example.com/my-app:${{ inputs.version }}

            docker stop my-app || true
            docker rm my-app || true

            docker run -d \
              --name my-app \
              --restart unless-stopped \
              -p 3000:3000 \
              registry.example.com/my-app:${{ inputs.version }}

            sleep 5

            curl --fail http://localhost:3000/health
```

This example demonstrates the rollback mechanism. A production implementation should validate the requested version against an approved release list, use protected deployment environments, and manage traffic switching and recovery failures.

### 🖆 Automated Rollback Decision

```mermaid id="k6v2az"
flowchart TD
    A[Deploy Release] --> B[Run Health Checks]
    B --> C[Collect Metrics]
    C --> D{Thresholds Passed?}
    D -->|Yes| E[Continue Deployment]
    D -->|No| F[Stop Rollout]
    F --> G[Restore Previous Version]
    G --> H[Verify Recovery]
    H --> I{Recovery Successful?}
    I -->|Yes| J[Notify Team]
    I -->|No| K[Escalate Incident]
```

Automated rollback should have clearly defined thresholds and safeguards. A noisy metric or temporary network issue should not automatically trigger an unnecessary production rollback.

# 🗁 Rollback vs Database Recovery

Rollback and database recovery are related but different operations.

### 🖆 Deployment Rollback

Restores application code or deployment configuration to a previous version.

### 🖆 Database Recovery

Restores or reconstructs database state using backups, transaction logs, replication, or other recovery techniques.

### 🖆 Comparison

| Characteristic | Deployment Rollback | Database Recovery |
|---|---|---|
| Main target | Application version | Database state |
| Typical method | Previous artifact | Backup or transaction logs |
| Recovery objective | Restore application behavior | Restore data consistency |
| Data loss risk | Depends on compatibility | Depends on recovery point |
| Complexity | Often lower | Often higher |

A deployment rollback does not guarantee database recovery.

If a new application version has modified production data, restoring old application code may not restore the previous data state.

# 🗁 Rollback Planning Checklist

A rollback plan should be documented and reviewed before production deployment.

### 🖆 Application Recovery

* [ ] Previous application artifact is available.
* [ ] Previous version identifier is recorded.
* [ ] Deployment configuration is version-controlled.
* [ ] Required dependencies remain available.
* [ ] Recovery procedure is documented.

### 🖆 Database Recovery

* [ ] Database migration compatibility is reviewed.
* [ ] Backup strategy is verified.
* [ ] Data-loss risks are documented.
* [ ] Recovery procedures are tested.
* [ ] Required database credentials are available.

### 🖆 Infrastructure Recovery

* [ ] Previous infrastructure configuration is available.
* [ ] Network and load balancer changes are documented.
* [ ] Secrets and environment configuration are available.
* [ ] Persistent resources are protected.

### 🖆 Verification

* [ ] Health checks are configured.
* [ ] Critical user journeys are documented.
* [ ] Monitoring alerts are enabled.
* [ ] Rollback success criteria are defined.
* [ ] Incident communication procedures are ready.

# 🗁 Rollback Best Practices

### 🖆 Always Keep Previous Artifacts

Retain previously released application images and packages so that recovery does not depend on rebuilding old source code.

### 🖆 Use Immutable Artifacts

Deploy artifacts using explicit versions or digests to avoid accidentally restoring different content under the same tag.

### 🖆 Test Rollback Procedures

A rollback plan that has never been tested may fail during an incident.

Practice recovery in staging and controlled production exercises.

### 🖆 Separate Application and Database Recovery

Treat application rollback and database recovery as separate procedures with clearly defined compatibility requirements.

### 🖆 Use Backward-Compatible Database Changes

Prefer expand-and-contract migrations when old and new application versions may run simultaneously.

### 🖆 Monitor Recovery

Do not consider a rollback complete until health checks, logs, and critical business functions confirm service recovery.

### 🖆 Automate Safe Recovery Steps

Automate repeatable procedures while preserving human approval for high-risk operations when appropriate.

### 🖆 Preserve Audit Records

Record who initiated rollback, which version was restored, when recovery occurred, and why the release failed.

### 🖆 Define Rollback and Rollforward Criteria

Determine when restoring an older release is appropriate and when deploying a corrective version is the better recovery option.

# 🗁 Practical Exercises

### 🖆 Exercise: Docker Rollback

1. Build application versions `1.0.0` and `1.1.0`.
2. Deploy version `1.0.0`.
3. Deploy version `1.1.0`.
4. Introduce a simulated application failure.
5. Restore version `1.0.0`.
6. Verify application health.
7. Inspect container logs.
8. Document the recovery process.

### 🖆 Exercise: Kubernetes Rollback

1. Create a Kubernetes Deployment.
2. Deploy application version `1.0.0`.
3. Update the image to version `1.1.0`.
4. Inspect rollout history.
5. Simulate a failed release.
6. Execute `kubectl rollout undo`.
7. Verify the restored Pods.
8. Document the Deployment revision.

### 🖆 Exercise: Nginx Traffic Rollback

1. Run two application versions on separate ports.
2. Configure Nginx to route traffic to the first version.
3. Switch traffic to the second version.
4. Simulate a failure.
5. Restore the previous upstream configuration.
6. Validate and reload Nginx.
7. Verify the restored application response.

### 🖆 Exercise: Database Migration Recovery

1. Create a test PostgreSQL database.
2. Create an initial table.
3. Apply a schema migration.
4. Write a corresponding reverse migration.
5. Test both migrations.
6. Evaluate whether the reverse migration causes data loss.
7. Design an expand-and-contract migration.
8. Document the recovery limitations.

### 🖆 Exercise: Automated Rollback

1. Create a CI/CD deployment pipeline.
2. Add application health checks.
3. Define acceptable error-rate thresholds.
4. Add a rollback workflow.
5. Simulate a failed deployment.
6. Trigger rollback.
7. Verify service recovery.
8. Record the incident and recovery result.

# 🗁 Key Takeaways

* Deployment rollback restores a previously known-good application or system state.
* Rollback reduces the impact of failed production releases.
* Application, configuration, infrastructure, database, and traffic rollback address different recovery needs.
* Rolling, blue-green, and canary deployments provide different rollback mechanisms.
* Docker and Kubernetes support application version restoration.
* Nginx can switch traffic back to a previous application.
* Database rollback requires careful consideration of data integrity and compatibility.
* Expand-and-contract migrations improve compatibility during deployments.
* Rollforward is an alternative when deploying a corrective release is more appropriate.
* Automated rollback requires reliable health checks, monitoring, and carefully defined thresholds.
* Every production deployment should have a documented and tested recovery strategy.
