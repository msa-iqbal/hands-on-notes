# Rollback Deployment

Rollback deployment is the process of reverting an application or infrastructure release to a previously known working state when a new deployment causes problems.

A rollback restores service stability by replacing or disabling a faulty release, reverting traffic to a healthy application version, or applying a corrective change.

Rollback is an essential part of production deployment because even thoroughly tested releases can fail due to:

* Application defects.
* Configuration errors.
* Dependency incompatibilities.
* Database migration problems.
* Infrastructure changes.
* Performance regressions.
* Unexpected production traffic patterns.
* External service failures.

A reliable rollback strategy should be designed and tested before a production release.

### 🖆 Rollback Workflow

```mermaid
flowchart TD
    A["Deploy New Release"] --> B["Run Health Checks"]
    B --> C["Monitor Production"]
    C --> D{"Release Healthy?"}
    D -->|Yes| E["Keep New Release"]
    D -->|No| F["Trigger Rollback"]
    F --> G["Restore Previous Application"]
    G --> H["Restore Previous Configuration if Needed"]
    H --> I["Verify Service Health"]
    I --> J{"Service Healthy?"}
    J -->|Yes| K["Record Incident and Recovery"]
    J -->|No| L["Escalate Incident"]
```

# 🗁 Understand Rollback Strategies

Different deployment architectures require different rollback techniques.

### 🖆 Application Release Rollback

Application release rollback switches the running application to a previous version.

For example:

```text
Current release: releases/20261205-140000
Previous release: releases/20261205-120000
```

If the current release fails, the deployment system activates the previous release.

This strategy works particularly well with immutable release directories and symbolic links.

### 🖆 Blue-Green Rollback

In blue-green deployment, the previous environment remains available after traffic is switched to the new environment.

If the new environment fails, traffic can be redirected to the previous environment.

```mermaid
flowchart TD
    A["Users"] --> B["Load Balancer"]
    B --> C["Green: New Release"]
    B -.-> D["Blue: Previous Release"]
    C --> E{"New Release Healthy?"}
    E -->|Yes| F["Continue Serving Green"]
    E -->|No| G["Switch Traffic to Blue"]
    G --> H["Verify Previous Release"]
```

This approach provides a fast application rollback, provided the previous environment and its dependencies remain operational.

### 🖆 Container Image Rollback

Container rollback runs a previously deployed image instead of the faulty image.

Example:

```text
Current image: myapp:20261205-140000
Previous image: myapp:20261205-120000
```

The deployment system replaces the faulty container with one created from the previous image.

Use immutable image tags or image digests rather than relying on a mutable `latest` tag.

### 🖆 Infrastructure Rollback

Infrastructure rollback restores a previous infrastructure configuration.

Examples include:

* Reverting a load balancer configuration.
* Restoring an earlier firewall rule set.
* Reverting a Terraform configuration change.
* Restoring a previous Kubernetes manifest.
* Reverting DNS or routing changes.

Infrastructure rollback should account for changes that may not be safely reversible, such as resource deletion or data loss.

# 🗁 Prepare for Rollback Before Deployment

A rollback is most effective when the previous release is preserved and all required information is available.

### 🖆 Preserve Previous Releases

Keep multiple application releases:

```text
/var/www/myapp/
├── current -> releases/20261205-140000
├── releases/
│   ├── 20261205-100000/
│   ├── 20261205-120000/
│   └── 20261205-140000/
└── shared/
    ├── .env
    └── logs/
```

The `current` symbolic link identifies the active release.

Do not delete the previous release immediately after deployment. Retain enough releases to support recovery and operational investigation.

### 🖆 Record Release Metadata

Every deployment should have an identifiable release version.

Useful metadata includes:

* Release ID.
* Git commit SHA.
* Container image tag or digest.
* Build timestamp.
* Deployment timestamp.
* Deployed environment.
* Configuration version.
* Database migration version.
* Deployment operator or pipeline identifier.

Example release metadata:

```json
{
  "release": "20261205-140000",
  "commit": "a1b2c3d4",
  "environment": "production",
  "deployed_at": "2026-12-05T14:00:00Z",
  "image": "myapp:20261205-140000"
}
```

Store release metadata with deployment records so the previous known-good version can be identified reliably.

### 🖆 Preserve Configuration

Application code and configuration should be managed separately.

For example:

```text
Application release:
  /var/www/myapp/releases/20261205-140000

Shared configuration:
  /var/www/myapp/shared/.env
```

A rollback may require restoring a previous configuration version as well as the application code.

Protect secrets and avoid placing credentials in source control or deployment logs.

### 🖆 Define Rollback Criteria

Do not rely only on subjective observations to determine whether a release should be rolled back.

Define measurable criteria before deployment.

Examples:

| Metric | Possible rollback condition |
|---|---|
| HTTP 5xx rate | Sustained increase above the agreed threshold |
| Request latency | Significant regression against the baseline |
| Health checks | Repeated readiness failures |
| Application errors | Critical errors after deployment |
| Database connectivity | Persistent connection failures |
| Business transactions | Failed or inconsistent critical operations |
| Resource consumption | Unexpected CPU or memory exhaustion |

Thresholds should be based on the application's normal operating behavior and service-level objectives.

# 🗁 Rollback a Linux Application Using Symbolic Links

This example uses release directories and a `current` symbolic link.

### 🖆 Inspect the Active Release

Check the currently active application release:

```bash
readlink -f /var/www/myapp/current
```

List available releases:

```bash
ls -lah /var/www/myapp/releases/
```

Example:

```text
20261205-100000
20261205-120000
20261205-140000
```

Assume the latest release is faulty and the previous release is known to be healthy.

### 🖆 Switch to the Previous Release

Set the previous release:

```bash
PREVIOUS_RELEASE="20261205-120000"
```

Verify that it exists:

```bash
test -d "/var/www/myapp/releases/$PREVIOUS_RELEASE"
```

Switch the symbolic link:

```bash
ln -sfn \
  "/var/www/myapp/releases/$PREVIOUS_RELEASE" \
  /var/www/myapp/current
```

Inspect the result:

```bash
readlink -f /var/www/myapp/current
```

The `current` link now points to the previous release.

### 🖆 Restart or Reload the Application

If the application process loads code from the `current` directory, it may need to be restarted to load the previous version.

For systemd:

```bash
sudo systemctl restart myapp
```

Check the service:

```bash
sudo systemctl status myapp
```

Inspect recent logs:

```bash
sudo journalctl -u myapp -n 100 --no-pager
```

### 🖆 Verify the Rollback

Test the application locally:

```bash
curl -f http://127.0.0.1:3000/health
```

Test the public endpoint:

```bash
curl -f https://example.com/health
```

Verify the application version:

```bash
curl -s https://example.com/version
```

Confirm that the previous version is serving requests and that critical application functionality is working.

# 🗁 Rollback an Nginx Upstream

When multiple application instances are running behind Nginx, rollback can be performed by switching traffic to the previous instance.

Example:

```text
Previous application: 127.0.0.1:3001
New application:      127.0.0.1:3002
```

### 🖆 Update the Upstream Configuration

Edit the Nginx upstream configuration:

```bash
sudo nano /etc/nginx/conf.d/myapp-upstream.conf
```

Configure the previous application:

```nginx
upstream myapp_backend {
    server 127.0.0.1:3001;
    keepalive 32;
}
```

Validate the configuration:

```bash
sudo nginx -t
```

If validation succeeds, reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Verify Traffic Routing

Test the public endpoint:

```bash
curl -i https://example.com/health
```

Check the application version:

```bash
curl -s https://example.com/version
```

Keep the faulty instance isolated until its logs and failure conditions have been investigated.

Do not terminate the previous instance before confirming that traffic has successfully returned to it.

# 🗁 Rollback a Docker Deployment

Docker rollback can be performed by recreating a container using a previously deployed image.

### 🖆 Identify Available Images

List local images:

```bash
docker images
```

Example:

```text
REPOSITORY   TAG              IMAGE ID
myapp        20261205-140000  abc123
myapp        20261205-120000  def456
```

Identify the previous known-good image.

### 🖆 Stop the Faulty Container

Inspect running containers:

```bash
docker ps
```

Stop the faulty container:

```bash
docker stop myapp
```

### 🖆 Start the Previous Image

Remove the stopped container:

```bash
docker rm myapp
```

Run the previous image:

```bash
docker run -d \
  --name myapp \
  --restart unless-stopped \
  -p 3000:3000 \
  myapp:20261205-120000
```

This example assumes the previous image contains the required application configuration and that persistent data is stored outside the container.

### 🖆 Verify the Container

Check container status:

```bash
docker ps
```

Inspect logs:

```bash
docker logs --tail 100 myapp
```

Test the application:

```bash
curl -f http://127.0.0.1:3000/health
```

For production environments, use a reverse proxy or orchestrator to switch traffic between containers without exposing a service interruption.

### 🖆 Roll Back with Docker Compose

If image versions are defined through environment variables, update the image version to the previous release.

Example `compose.yaml`:

```yaml
services:
  app:
    image: myapp:${APP_VERSION}
    restart: unless-stopped
    ports:
      - "3000:3000"
```

Set the previous version in the environment file:

```env
APP_VERSION=20261205-120000
```

Recreate the service:

```bash
docker compose up -d
```

Verify:

```bash
docker compose ps
docker compose logs --tail 100 app
```

This is a simple version-pinning example. A production Compose deployment should also account for health checks, traffic switching, persistent volumes, and compatibility with shared services.

# 🗁 Rollback a Kubernetes Deployment

Kubernetes Deployments maintain rollout history and support rolling back to a previous revision.

### 🖆 Inspect Deployment History

List deployments:

```bash
kubectl get deployments
```

Inspect rollout history:

```bash
kubectl rollout history deployment/myapp
```

View a specific revision:

```bash
kubectl rollout history deployment/myapp --revision=2
```

### 🖆 Roll Back to the Previous Revision

Run:

```bash
kubectl rollout undo deployment/myapp
```

Kubernetes updates the Deployment to use the previous revision.

Check rollout status:

```bash
kubectl rollout status deployment/myapp
```

Verify pods:

```bash
kubectl get pods
```

Inspect the Deployment:

```bash
kubectl describe deployment myapp
```

### 🖆 Roll Back to a Specific Revision

If the required revision is known:

```bash
kubectl rollout undo deployment/myapp --to-revision=2
```

Check rollout history again:

```bash
kubectl rollout history deployment/myapp
```

A rollback of a Kubernetes Deployment does not automatically revert database migrations, external configuration changes, persistent data, or unrelated Kubernetes resources.

# 🗁 Rollback a Database Migration

Database rollback requires more care than application rollback because database changes can modify or destroy persistent data.

Application rollback and database rollback are separate operations.

### 🖆 Understand Reversible and Irreversible Migrations

Some schema changes can be reversed safely.

Example:

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

If no application data depends on the column, it may be possible to remove it:

```sql
ALTER TABLE users
DROP COLUMN display_name;
```

However, dropping a column destroys its data. A migration that appears structurally reversible may not be reversible without data loss.

Examples of potentially destructive operations include:

* Dropping columns or tables.
* Removing records.
* Changing data types with lossy conversions.
* Replacing identifiers.
* Merging or splitting data.
* Overwriting existing values.

### 🖆 Use Expand-and-Contract Migrations

A safer approach is to make database changes compatible with both the old and new application versions.

```mermaid
flowchart TD
    A["Existing Database Schema"] --> B["Add Compatible Schema"]
    B --> C["Deploy New Application"]
    C --> D["Migrate Data"]
    D --> E["Verify New Application"]
    E --> F["Retire Old Application"]
    F --> G["Remove Obsolete Schema Later"]
```

This approach reduces the need for immediate database rollback when an application release fails.

### 🖆 Restore from a Backup

If a database is corrupted or data has been lost, restoring from a verified backup may be necessary.

For PostgreSQL, a custom-format backup can be restored using:

```bash
pg_restore \
  --clean \
  --if-exists \
  --no-owner \
  --dbname=myapp \
  backup.dump
```

For MySQL, a SQL backup can be restored using:

```bash
mysql -u root -p myapp < backup.sql
```

These commands are examples, not universal rollback procedures. A database restore can overwrite newer production data and interrupt service.

Before restoring:

* Identify the recovery point.
* Confirm backup integrity.
* Determine whether point-in-time recovery is available.
* Preserve the current database state for investigation.
* Estimate the potential data loss.
* Confirm application and schema compatibility.
* Coordinate the restore with the incident response process.

For production systems, test restoration procedures regularly.

# 🗁 Rollback Infrastructure Changes with Terraform

Terraform manages infrastructure through configuration and state. Reverting an infrastructure change usually involves restoring the desired configuration and applying a new plan.

### 🖆 Inspect the Current State

Review the current configuration:

```bash
terraform plan
```

Inspect managed resources:

```bash
terraform state list
```

Review recent version-control history:

```bash
git log --oneline
```

### 🖆 Revert the Configuration

If a previous Terraform configuration is known to be healthy, restore it through version control.

For example:

```bash
git revert <commit-sha>
```

Inspect the resulting changes:

```bash
git diff
```

Generate a new execution plan:

```bash
terraform plan -out=rollback.tfplan
```

Review the plan carefully before applying it.

### 🖆 Apply the Reverted Configuration

After confirming that the plan is safe:

```bash
terraform apply rollback.tfplan
```

Verify the resulting infrastructure:

```bash
terraform plan
```

The goal is for the actual infrastructure to match the restored desired configuration.

Do not manually edit Terraform state as a routine rollback technique. State manipulation requires careful recovery procedures and can create inconsistencies.

Some infrastructure changes cannot be safely reversed, especially when resources have been deleted or external data has been modified.

# 🗁 Automate Rollback in a Deployment Pipeline

A deployment pipeline should stop the rollout when critical validation fails and activate a recovery procedure.

### 🖆 Example Rollback Script

The following script illustrates switching an application to a previous release.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_DIR="/var/www/myapp"
RELEASES_DIR="$APP_DIR/releases"
CURRENT_LINK="$APP_DIR/current"

PREVIOUS_RELEASE="${1:-}"

if [[ -z "$PREVIOUS_RELEASE" ]]; then
    echo "Usage: $0 <previous-release-id>"
    exit 1
fi

TARGET_RELEASE="$RELEASES_DIR/$PREVIOUS_RELEASE"

if [[ ! -d "$TARGET_RELEASE" ]]; then
    echo "Release not found: $TARGET_RELEASE"
    exit 1
fi

echo "Starting rollback to $PREVIOUS_RELEASE"

OLD_TARGET=$(readlink -f "$CURRENT_LINK" || true)

if [[ -z "$OLD_TARGET" ]]; then
    echo "Could not determine the current release."
    exit 1
fi

TEMP_LINK="$APP_DIR/current.rollback"

cleanup() {
    rm -f "$TEMP_LINK"
}

trap cleanup EXIT

ln -s "$TARGET_RELEASE" "$TEMP_LINK"
mv -Tf "$TEMP_LINK" "$CURRENT_LINK"

echo "Release link updated."

if ! sudo systemctl restart myapp; then
    echo "Application restart failed. Restoring previous link."

    ln -s "$OLD_TARGET" "$TEMP_LINK"
    mv -Tf "$TEMP_LINK" "$CURRENT_LINK"

    sudo systemctl restart myapp || true

    exit 1
fi

echo "Checking application health."

if ! curl --fail --silent \
    http://127.0.0.1:3000/health >/dev/null; then

    echo "Health check failed. Restoring previous release."

    ln -s "$OLD_TARGET" "$TEMP_LINK"
    mv -Tf "$TEMP_LINK" "$CURRENT_LINK"

    sudo systemctl restart myapp || true

    exit 1
fi

echo "Rollback completed successfully."
echo "Active release: $PREVIOUS_RELEASE"
```

Save the script:

```bash
sudo nano /usr/local/bin/rollback-myapp.sh
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/rollback-myapp.sh
```

Run it with a known previous release:

```bash
sudo /usr/local/bin/rollback-myapp.sh 20261205-120000
```

This example assumes the service loads its application from the `current` symbolic link and listens on port `3000`.

In a production environment, the script should also verify the application version, check database compatibility, record rollback metadata, handle deployment locks, and validate the public endpoint.

The health-check failure path should be treated as an incident requiring further recovery rather than assuming that restoring the old symbolic link guarantees service recovery.

# 🗁 Verify the System After Rollback

A successful command execution does not necessarily mean the service has recovered.

Verify the application at several levels.

### 🖆 Application Health

```bash
curl -i https://example.com/health
```

Verify the application version:

```bash
curl -s https://example.com/version
```

### 🖆 Service Status

For systemd:

```bash
sudo systemctl status myapp
```

For Docker:

```bash
docker ps
```

For Kubernetes:

```bash
kubectl rollout status deployment/myapp
```

### 🖆 Logs

Systemd:

```bash
sudo journalctl -u myapp -n 100 --no-pager
```

Docker:

```bash
docker logs --tail 100 myapp
```

Kubernetes:

```bash
kubectl logs deployment/myapp --tail=100
```

### 🖆 Business Functionality

Test important application workflows:

* User authentication.
* Database reads and writes.
* API requests.
* File uploads and downloads.
* Payment or transaction processing.
* Background job processing.
* External integrations.

Confirm that the restored application is not merely running but is also functioning correctly.

# 🗁 Common Rollback Problems

### 🖆 Previous Release Is Missing

Possible causes:

* Old release directories were deleted.
* Container images were removed.
* Build artifacts were not retained.
* Deployment metadata is incomplete.

Prevent this by retaining known-good artifacts and maintaining a release inventory.

### 🖆 Application Fails After Rollback

Possible causes:

* Database schema is incompatible.
* Configuration changed.
* Dependencies are unavailable.
* Environment variables are missing.
* Persistent data was modified by the new version.

Inspect logs, verify configuration, and confirm compatibility between the previous application and current database state.

### 🖆 Rollback Does Not Restore Database Data

Application rollback does not automatically reverse database writes.

If the new release has modified production records, restoring the old application will not undo those changes.

Use transaction logs, point-in-time recovery, application-level compensation, or a carefully planned database recovery procedure when data restoration is required.

### 🖆 Container Rollback Uses the Wrong Image

Possible causes:

* Mutable image tags were reused.
* The previous image was overwritten.
* The deployment pipeline selected the wrong artifact.

Use unique release tags or immutable image digests and retain the previous deployed artifact.

### 🖆 Kubernetes Rollback Does Not Fix the Application

Possible causes:

* The issue is in the database.
* A ConfigMap or Secret changed independently.
* A persistent volume contains incompatible data.
* An external service is unavailable.
* The previous ReplicaSet is no longer available.

Inspect the complete application environment rather than relying exclusively on Deployment rollout history.

### 🖆 Infrastructure Cannot Be Reverted Safely

Some changes are destructive or irreversible.

Examples include deleted storage, overwritten records, and externally consumed resources.

Use backups, snapshots, infrastructure plans, and staged changes to reduce recovery risk.

# 🗁 Rollback Best Practices

* Define rollback criteria before every production release.
* Preserve previous application artifacts.
* Use immutable release identifiers.
* Keep deployment and configuration versions recorded.
* Separate application rollback from database recovery.
* Use backward-compatible database migrations.
* Keep previous environments available during validation.
* Automate health checks and release verification.
* Monitor application errors and performance after rollback.
* Protect production secrets and backup files.
* Maintain database backups and test restoration procedures.
* Prevent concurrent deployment and rollback operations.
* Record rollback events and their causes.
* Test rollback procedures in staging.
* Document recovery responsibilities and escalation paths.
* Avoid destructive cleanup until the release is stable.

# 🗁 Rollback Checklist

* [ ] Identify the faulty release.
* [ ] Confirm the last known-good release.
* [ ] Review application and infrastructure health.
* [ ] Check database migration compatibility.
* [ ] Preserve logs and incident evidence.
* [ ] Verify that the previous artifact is available.
* [ ] Restore the previous application or environment.
* [ ] Restore configuration if required.
* [ ] Switch traffic to the healthy release.
* [ ] Restart or reload affected services when necessary.
* [ ] Verify health endpoints.
* [ ] Verify application version.
* [ ] Test critical business functionality.
* [ ] Monitor errors, latency, and resource usage.
* [ ] Confirm background workers are healthy.
* [ ] Record rollback details.
* [ ] Investigate the root cause before redeployment.

# 🗁 Official Documentation

* [Nginx Documentation](https://nginx.org/en/docs/)
* [Docker Documentation](https://docs.docker.com/)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
* [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* [Kubernetes Rollbacks and Rollouts](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment)
* [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
* [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
* [MySQL Backup and Recovery](https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html)
* [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
