# Rollback Stage

Rollback is the process of restoring an application or system to a previously working state after a deployment introduces failures, regressions, or unexpected behavior.

In a CI/CD pipeline, rollback provides a recovery mechanism when a newly released version cannot operate reliably in its target environment.

A well-designed rollback strategy reduces downtime, limits the impact of failed releases, and helps maintain service availability.

# 🗁 Understanding Rollback

### 🖆 What Is Rollback?

Rollback reverses or compensates for a deployment by restoring a previous application version or another known-good system state.

Rollback may involve:

* Restoring a previous application version.
* Switching traffic to an earlier deployment.
* Reverting a container image.
* Restoring a previous Kubernetes workload revision.
* Reverting configuration changes.
* Recovering infrastructure configuration.
* Applying a database recovery procedure when necessary.

### 🖆 Why Rollback Matters

A deployment can fail even after successful build and testing stages.

Possible causes include:

* Application crashes.
* Unexpected production behavior.
* Increased error rates.
* Database compatibility problems.
* Performance degradation.
* Configuration mistakes.
* Failed integrations.
* Security vulnerabilities.
* Infrastructure failures.

Rollback provides a controlled recovery path when continuing with the new release is unsafe.

### 🖆 Rollback Workflow

```mermaid id="g9b2vq"
flowchart TD
    A["Deploy New Version"] --> B["Monitor Application"]
    B --> C{"Healthy?"}
    C -->|Yes| D["Continue Operating"]
    C -->|No| E["Stop Deployment"]
    E --> F["Identify Previous Version"]
    F --> G["Restore Previous Version"]
    G --> H["Verify Application Health"]
    H --> I{"Recovery Successful?"}
    I -->|Yes| J["Record Rollback"]
    I -->|No| K["Escalate Recovery"]
```

# 🗁 Rollback vs Rollforward

Rollback and rollforward are two approaches to recovering from deployment failures.

### 🖆 Rollback

Rollback restores a previous working application version or state.

Example:

```text
Version 1.0.0 → Version 1.1.0 → Failure
                              |
                              v
                         Version 1.0.0
```

Rollback is appropriate when the new release causes unacceptable behavior and an earlier version remains compatible with the current environment.

### 🖆 Rollforward

Rollforward fixes the problem by deploying a new corrective version.

Example:

```text
Version 1.0.0 → Version 1.1.0 → Failure
                              |
                              v
                         Version 1.1.1
```

Rollforward is useful when reverting is impractical or the corrective change can be deployed safely.

### 🖆 Comparison

| Rollback | Rollforward |
|---|---|
| Restores a previous version | Deploys a corrected version |
| Uses an existing known-good release | Requires a new fix or release |
| Can provide rapid recovery | May require additional build and validation |
| May reintroduce previous defects | Can preserve new functionality |
| Requires backward-compatible state | Requires safe forward changes |

The choice depends on the nature of the failure, data compatibility, recovery time, and operational risk.

# 🗁 Rollback Strategies

### 🖆 Re-deploy Previous Version

The previous application package is deployed again.

Example:

```bash
./deploy.sh 1.0.0
```

This approach is common when application releases are stored as versioned artifacts.

Advantages:

* Straightforward implementation.
* Works with many deployment platforms.
* Uses an existing release.

Considerations:

* Previous artifacts must remain available.
* Configuration compatibility must be checked.
* Deployment time affects recovery time.

### 🖆 Blue-Green Rollback

Blue-green deployment maintains two environments.

If the new environment fails, traffic can be redirected to the previous environment.

```mermaid id="c1b1f9"
flowchart TD
    A["Production Traffic"] --> B["Traffic Router"]
    B --> C["Green: New Version"]
    B --> D["Blue: Previous Version"]
    C --> E["Health Check"]
    E --> F{"Healthy?"}
    F -->|Yes| G["Keep Green Active"]
    F -->|No| H["Switch Traffic to Blue"]
```

Advantages:

* Fast traffic switching.
* Previous environment remains available.
* Useful for minimizing downtime.

Considerations:

* Requires additional infrastructure.
* Both environments must remain compatible with shared dependencies.
* Database changes need special planning.

### 🖆 Rolling Deployment Rollback

A rolling deployment updates application instances gradually.

If failures occur, the deployment process can stop and previously updated instances can be restored.

```mermaid id="y6j8vx"
flowchart TD
    A["Rolling Deployment"] --> B["Update Instance 1"]
    B --> C["Update Instance 2"]
    C --> D["Health Check"]
    D --> E{"Healthy?"}
    E -->|Yes| F["Continue Rollout"]
    E -->|No| G["Restore Previous Version"]
```

Advantages:

* Can limit the impact of failed releases.
* Integrates with orchestration platforms.
* Supports gradual recovery.

Considerations:

* Multiple versions may temporarily coexist.
* Rollback must account for instance state.
* Shared database changes may prevent a complete reversal.

### 🖆 Canary Rollback

A canary deployment exposes a small percentage of traffic to a new release.

If monitoring detects problems, traffic can be returned to the stable version.

Example:

```text
Initial:
Stable Version = 90%
Canary Version = 10%

After Failure:
Stable Version = 100%
Canary Version = 0%
```

Canary rollback can reduce the number of users affected by a defective release.

# 🗁 Rollback in Kubernetes

Kubernetes Deployments maintain rollout history and support rollback to previous revisions.

### 🖆 Inspect Deployment History

```bash
kubectl rollout history deployment/my-app
```

Inspect a specific revision:

```bash
kubectl rollout history deployment/my-app --revision=2
```

### 🖆 Check Rollout Status

```bash
kubectl rollout status deployment/my-app
```

### 🖆 Rollback to Previous Revision

```bash
kubectl rollout undo deployment/my-app
```

This restores the previous available Deployment revision.

### 🖆 Rollback to a Specific Revision

```bash
kubectl rollout undo deployment/my-app --to-revision=2
```

### 🖆 Verify Rollback

```bash
kubectl get deployment my-app
kubectl get pods
kubectl rollout status deployment/my-app
```

### 🖆 Inspect Updated Image

```bash
kubectl get deployment my-app \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
```

### 🖆 Important Considerations

Kubernetes Deployment rollback restores a previous Pod template revision.

It does not automatically reverse:

* Database migrations.
* Changes to persistent data.
* External service modifications.
* Manually changed resources outside the Deployment revision.
* Every associated configuration or infrastructure change.

These operations need separate recovery procedures.

# 🗁 Rollback with Docker

Docker deployments can restore a previous image by using a known version tag or digest.

### 🖆 Identify Current Container

```bash
docker ps
```

Inspect its image:

```bash
docker inspect my-app \
  --format='{{.Config.Image}}'
```

### 🖆 Stop the Current Version

```bash
docker stop my-app
docker rm my-app
```

### 🖆 Run the Previous Version

```bash
docker run -d \
  --name my-app \
  -p 3000:3000 \
  registry.example.com/team/my-app:1.0.0
```

### 🖆 Verify Application Health

```bash
curl --fail http://localhost:3000/health
```

### 🖆 Use Immutable Image References

Image digests provide stronger release identification than mutable tags.

Example:

```bash
docker run -d \
  --name my-app \
  -p 3000:3000 \
  registry.example.com/team/my-app@sha256:abcdef123456
```

The digest must correspond to a previously published image.

# 🗁 Rollback with Docker Compose

Docker Compose can restore an earlier application version by changing the image reference and recreating the service.

### 🖆 Current Configuration

```yaml
services:
  app:
    image: registry.example.com/team/my-app:1.1.0
    ports:
      - "3000:3000"
```

### 🖆 Previous Configuration

```yaml
services:
  app:
    image: registry.example.com/team/my-app:1.0.0
    ports:
      - "3000:3000"
```

### 🖆 Apply Previous Version

```bash
docker compose pull app
docker compose up -d app
```

### 🖆 Verify Service

```bash
docker compose ps
docker compose logs app
```

The previous image must remain available in the registry.

# 🗁 Rollback in GitHub Actions

GitHub Actions can automate rollback by deploying a previously published artifact or container image.

### 🖆 Manual Rollback Workflow

A manually triggered workflow can accept a known release version.

```yaml
name: Rollback Deployment

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Previous application version"
        required: true
        type: string

jobs:
  rollback:
    runs-on: ubuntu-latest

    environment:
      name: production

    steps:
      - name: Rollback application
        env:
          VERSION: ${{ inputs.version }}
        run: |
          echo "Restoring version ${VERSION}"
          ./deploy.sh "${VERSION}"
```

This example assumes that `deploy.sh` is available to the runner and can access the deployment target. A complete workflow must check out the required deployment scripts and configure secure deployment credentials.

### 🖆 Automatic Rollback Conditions

Rollback can be initiated when:

* Deployment health checks fail.
* Application error rates exceed defined limits.
* Critical endpoints become unavailable.
* A rollout fails to complete.
* Monitoring detects severe regressions.

Automatic rollback requires reliable health signals and safeguards against reacting to temporary or unrelated failures.

### 🖆 Deployment and Rollback Relationship

```mermaid id="q8b4re"
flowchart TD
    A["Release Pipeline"] --> B["Deploy New Version"]
    B --> C["Run Health Checks"]
    C --> D{"Healthy?"}
    D -->|Yes| E["Complete Release"]
    D -->|No| F["Trigger Rollback"]
    F --> G["Deploy Previous Artifact"]
    G --> H["Verify Recovery"]
```

# 🗁 Database Rollback

Database rollback is more complicated than application rollback because database changes can affect persistent data.

### 🖆 Why Database Rollback Is Difficult

Consider an application upgrade that adds a new database column.

The new application writes data into that column. If the application is reverted, the previous version may not understand or preserve the new data.

Other challenges include:

* Destructive schema changes.
* Data transformations.
* New constraints.
* Removed columns.
* Long-running migrations.
* Concurrent application versions.

### 🖆 Reversible Migrations

A reversible migration defines how to apply and reverse a database schema change.

Example conceptual migration:

```sql
-- Up migration
ALTER TABLE users
ADD COLUMN display_name VARCHAR(100);
```

```sql
-- Down migration
ALTER TABLE users
DROP COLUMN display_name;
```

A down migration may destroy data. Reversibility of schema operations does not necessarily mean data can be recovered safely.

### 🖆 Expand-and-Contract Strategy

Expand-and-contract allows old and new application versions to coexist during deployment.

**Expand phase**

Add new database structures without removing existing ones.

**Migration phase**

Populate or transform data into the new structure.

**Transition phase**

Deploy application code that uses the new structure.

**Contract phase**

Remove obsolete structures only after old application versions no longer depend on them.

### 🖆 Database Recovery Options

| Recovery Method | Purpose |
|---|---|
| Reversible migration | Reverse a supported schema change |
| Database backup | Restore a previous database state |
| Point-in-time recovery | Restore to a specific earlier time |
| Transaction rollback | Undo uncommitted database changes |
| Forward migration | Correct a problem through another migration |

Database recovery must account for data written after the recovery point. Restoring an earlier database state can discard legitimate transactions.

# 🗁 Rollback Automation

A reliable rollback mechanism should be designed before production deployment.

### 🖆 Required Components

* Versioned application artifacts.
* Known-good release references.
* Deployment history.
* Health-check endpoints.
* Monitoring and alerting.
* Secure deployment credentials.
* Recovery scripts.
* Database compatibility procedures.

### 🖆 Rollback Script

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

VERSION="${1:?Usage: rollback.sh VERSION}"

IMAGE="registry.example.com/team/my-app:${VERSION}"

echo "Rolling back to ${VERSION}"

docker pull "$IMAGE"

docker stop my-app || true
docker rm my-app || true

docker run -d \
  --name my-app \
  --restart unless-stopped \
  -p 3000:3000 \
  "$IMAGE"

for attempt in {1..10}; do
  if curl --fail --silent http://localhost:3000/health; then
    echo "Rollback completed successfully"
    exit 0
  fi

  sleep 3
done

echo "Rollback health verification failed"
exit 1
```

This script demonstrates a basic rollback process. A production implementation should also preserve the previous running state, manage persistent storage and configuration, and define what happens if recovery itself fails.

# 🗁 Rollback Readiness

A rollback plan is useful only when the required artifacts, infrastructure, and recovery procedures are available.

### 🖆 Pre-deployment Checklist

* Previous application version is available.
* Deployment artifacts are immutable.
* Database backup requirements are satisfied.
* Database compatibility has been reviewed.
* Rollback commands have been tested.
* Configuration versions are recorded.
* Monitoring is operational.
* Recovery permissions are available.

### 🖆 Post-deployment Verification

* Application health checks pass.
* Critical API endpoints respond correctly.
* Error rates remain acceptable.
* Database connectivity works.
* Background workers operate normally.
* Logs show no critical errors.
* User-facing functionality is verified.

### 🖆 Rollback Time

Rollback duration is an important operational metric.

It can be measured as:

\[
\text{Rollback Duration}
=

\text{Recovery Completion Time}
-

\text{Rollback Start Time}
\]

Shorter rollback duration generally improves service recovery, but recovery correctness must remain the primary requirement.

# 🗁 Rollback Best Practices

### 🖆 Preserve Previous Releases

Keep known-good artifacts available for recovery.

### 🖆 Use Immutable Artifacts

Avoid overwriting released packages or container images.

### 🖆 Automate Recovery

Use tested scripts and repeatable procedures.

### 🖆 Monitor Deployments

Use health checks, logs, metrics, and alerts to detect failures.

### 🖆 Protect Database Compatibility

Plan schema and data changes so application versions can coexist when necessary.

### 🖆 Test Rollback Procedures

Run rollback exercises in staging or controlled environments.

### 🖆 Record Release Information

Track artifact versions, source revisions, deployment times, and recovery events.

### 🖆 Avoid Blind Rollbacks

Determine whether the failure is caused by the application, infrastructure, configuration, or an external dependency before choosing a recovery action.

# 🗁 Practical Exercises

### 🖆 Exercise: Rollback a Docker Application

1. Build application version `1.0.0`.
2. Deploy the container.
3. Build and deploy version `1.1.0`.
4. Introduce an application failure.
5. Restore version `1.0.0`.
6. Verify application health.
7. Record the rollback duration.

### 🖆 Exercise: Kubernetes Rollback

1. Create a Kubernetes Deployment.
2. Deploy version `1.0.0`.
3. Update the image to version `1.1.0`.
4. Inspect rollout history.
5. Trigger a rollback.
6. Verify the restored image.
7. Confirm that the application is healthy.

### 🖆 Exercise: Blue-Green Recovery

1. Deploy the current version to Blue.
2. Deploy a new version to Green.
3. Route traffic to Green.
4. Simulate an application failure.
5. Switch traffic back to Blue.
6. Verify application availability.

### 🖆 Exercise: Database Migration Recovery

1. Create a test database.
2. Apply a reversible schema migration.
3. Insert representative test data.
4. Execute the rollback migration.
5. Inspect the resulting schema.
6. Identify whether any data was lost.
7. Document the limitations of the rollback.

### 🖆 Exercise: Automate Rollback

1. Create a deployment script.
2. Create a rollback script.
3. Store versioned container images.
4. Configure a health endpoint.
5. Deploy a new version.
6. Simulate a failed health check.
7. Execute the rollback.
8. Verify the previous version.

# 🗁 Key Takeaways

* Rollback restores an application or system to a known-good state.
* Rollforward deploys a corrective version instead of restoring an earlier one.
* Re-deployment, blue-green, rolling, and canary strategies support different recovery approaches.
* Kubernetes supports Deployment revision rollback.
* Docker and Docker Compose can restore previous image versions.
* GitHub Actions can automate manual or condition-based rollback workflows.
* Database rollback requires special care because persistent data may not be reversible.
* Expand-and-contract migrations improve compatibility between application versions.
* Immutable artifacts and deployment history are essential for reliable recovery.
* Health checks and monitoring help determine when rollback is necessary.
* Rollback procedures should be tested before production incidents occur.
