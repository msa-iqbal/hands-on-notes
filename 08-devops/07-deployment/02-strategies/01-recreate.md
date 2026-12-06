# Recreate Deployment Strategy

The recreate deployment strategy is a deployment approach in which the existing application instances are stopped before new instances are started.

Instead of running old and new versions simultaneously, the deployment process replaces the old version with the new version in a single transition.

This strategy is also known as a **stop-and-replace deployment**.

It is one of the simplest deployment strategies to implement and is commonly used for applications where temporary downtime is acceptable.

# 🗁 How Recreate Deployment Works

### 🖆 Deployment Lifecycle

A typical recreate deployment follows these steps:

1. Stop the existing application instances.
2. Remove or replace the old application version.
3. Deploy the new application version.
4. Start the new application instances.
5. Verify application health.
6. Restore normal traffic.

### 🖆 Deployment Diagram

```mermaid
flowchart TD
    A[Existing Version Running] --> B[Stop Existing Instances]
    B --> C[Old Version Removed]
    C --> D[Deploy New Version]
    D --> E[Start New Instances]
    E --> F{Health Check Passed?}
    F -->|Yes| G[Application Available]
    F -->|No| H[Recovery or Rollback]
```

### 🖆 Version Transition

Consider an application running version `1.0.0`.

Before deployment:

```text
Application
    |
    +-- Instance 1: v1.0.0
    +-- Instance 2: v1.0.0
    +-- Instance 3: v1.0.0
```

During deployment:

```text
Application
    |
    +-- Instance 1: Stopped
    +-- Instance 2: Stopped
    +-- Instance 3: Stopped
```

After deployment:

```text
Application
    |
    +-- Instance 1: v2.0.0
    +-- Instance 2: v2.0.0
    +-- Instance 3: v2.0.0
```

The old instances are completely replaced by new instances.

# 🗁 Recreate Deployment Example

### 🖆 Basic Linux Server Deployment

Assume an application is deployed in:

```text
/var/www/my-app
```

A simple deployment script could look like this:

```bash
#!/usr/bin/env bash

set -euo pipefail

APP_DIR="/var/www/my-app"
SERVICE_NAME="my-app"
NEW_RELEASE="/tmp/my-app-release"

echo "Stopping application..."

sudo systemctl stop "$SERVICE_NAME"

echo "Replacing application files..."

sudo rm -rf "${APP_DIR}.old"

if [ -d "$APP_DIR" ]; then
    sudo mv "$APP_DIR" "${APP_DIR}.old"
fi

sudo mkdir -p "$APP_DIR"
sudo cp -a "$NEW_RELEASE"/. "$APP_DIR"/

echo "Starting application..."

sudo systemctl start "$SERVICE_NAME"

echo "Checking application status..."

sudo systemctl status "$SERVICE_NAME" --no-pager
```

This is a simplified example. A production deployment should also validate the release artifact, preserve permissions, handle failed deployments, and restore the previous release when necessary.

### 🖆 Docker Compose Example

Docker Compose can recreate application containers when the service configuration or image changes.

Example `compose.yaml`:

```yaml
services:
  app:
    image: my-app:2.0.0
    container_name: my-app
    ports:
      - "3000:3000"
    restart: unless-stopped
```

Deploy the updated application:

```bash
docker compose down

docker compose pull

docker compose up -d
```

Inspect the new container:

```bash
docker compose ps

docker compose logs -f app
```

`docker compose down` stops and removes the Compose-managed containers and networks. Named volumes are preserved unless explicitly removed.

For a more direct recreation of a service:

```bash
docker compose up -d --force-recreate app
```

This recreates the service container even if Compose does not detect a configuration change.

### 🖆 Kubernetes Recreate Strategy

Kubernetes Deployments support a recreate strategy through `strategy.type: Recreate`.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-app

spec:
  replicas: 3

  strategy:
    type: Recreate

  selector:
    matchLabels:
      app: my-app

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: app
          image: my-app:2.0.0
          ports:
            - containerPort: 3000
```

Apply the deployment:

```bash
kubectl apply -f deployment.yaml
```

Inspect deployment status:

```bash
kubectl get deployments

kubectl get pods

kubectl rollout status deployment/my-app
```

With the recreate strategy, Kubernetes terminates existing Pods before creating the new ReplicaSet's Pods.

The exact timing depends on termination and scheduling behavior. During the transition, the application may have no available Pods.

# 🗁 Recreate Deployment Characteristics

### 🖆 Advantages

**Simple implementation**

The deployment process is straightforward because old instances are stopped before new ones are started.

**No mixed application versions**

The strategy avoids intentionally running old and new application versions simultaneously during the replacement process.

**Lower temporary resource requirements**

Old and new application instances generally do not need to run concurrently, which can reduce deployment-time resource requirements.

**Useful for incompatible changes**

It can be suitable when different application versions cannot safely coexist.

**Predictable replacement**

All existing instances are replaced as part of the deployment process.

### 🖆 Disadvantages

**Application downtime**

The application may become unavailable between stopping the old instances and starting the new ones.

**Higher deployment risk**

If the new version fails to start, the application can remain unavailable until recovery is completed.

**Limited traffic continuity**

There is no inherent mechanism for gradually transferring traffic between application versions.

**Rollback may require another deployment**

Returning to an earlier version usually requires redeploying the previous artifact.

**Database compatibility challenges**

An incompatible database migration can prevent the previous application version from working after rollback.

# 🗁 Recreate Deployment Timeline

Consider a deployment with three application instances.

<text weight="medium" color="secondary" size="xs">Illustrative timeline</text>

```text
Time       T1       T2       T3       T4       T5
--------------------------------------------------
Old v1     RUN      STOP     STOP     STOP     -
New v2     -        -        -        START    RUN
Traffic    ACTIVE   NONE     NONE     NONE     ACTIVE
```

The application has a temporary availability gap between the shutdown of the old instances and readiness of the new instances.

The actual downtime depends on:

* Application shutdown time.
* Artifact download time.
* Container or process startup time.
* Database migration duration.
* Dependency availability.
* Health-check duration.
* Traffic routing configuration.

# 🗁 Recreate Deployment and Database Migrations

Database compatibility is an important consideration when using recreate deployments.

### 🖆 Example of an Incompatible Migration

Suppose version `1.0.0` uses this database column:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);
```

Version `2.0.0` changes the column:

```sql
ALTER TABLE users
RENAME COLUMN username TO display_name;
```

The new application expects `display_name`, while the old application expects `username`.

If version `2.0.0` fails and the old application is redeployed, it may fail because the database schema has already changed.

### 🖆 Safer Migration Approach

Use an expand-and-contract migration when possible.

**Expand phase:**

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(100);
```

**Migration phase:**

* Update the application to support the new column.
* Populate the new column from existing data.
* Validate that both representations are consistent.

**Contract phase:**

* Remove the old column only after all application versions and dependent processes no longer require it.

This approach improves rollback compatibility even when using a recreate deployment strategy.

# 🗁 When to Use Recreate Deployment

Recreate deployment is appropriate when:

* Temporary downtime is acceptable.
* The application has a planned maintenance window.
* The system is small or has limited traffic.
* Old and new versions cannot safely coexist.
* Deployment simplicity is more important than continuous availability.
* The application is used internally.
* The environment is a development or testing system.

It may be unsuitable for services that require uninterrupted availability, such as critical payment systems or high-traffic public APIs.

# 🗁 Recreate Deployment Best Practices

### 🖆 Prepare Before Stopping the Existing Version

* Validate the new artifact.
* Run automated tests.
* Confirm configuration.
* Verify infrastructure readiness.
* Check database compatibility.
* Confirm the previous release is available.

### 🖆 Minimize Downtime

* Pre-download deployment artifacts.
* Optimize application startup.
* Avoid unnecessary installation steps during deployment.
* Prepare dependencies before stopping the existing service where possible.
* Use an appropriate maintenance window.

### 🖆 Implement Health Checks

Do not consider a deployment successful merely because the process started.

Verify:

* Process availability.
* Application readiness.
* Database connectivity.
* Critical API endpoints.
* Required external dependencies.

### 🖆 Keep a Rollback Procedure

Preserve the previous application artifact and document how to redeploy it.

For example, with Docker:

```bash
docker pull my-app:1.0.0

docker compose down

# Update the Compose image reference to my-app:1.0.0
docker compose up -d
```

The rollback procedure must also account for database schema compatibility and configuration changes.

### 🖆 Monitor After Deployment

Monitor:

* Application error rates.
* Startup failures.
* HTTP response codes.
* CPU and memory usage.
* Database connectivity.
* Application logs.

# 🗁 Recreate vs Other Deployment Strategies

| Characteristic | Recreate | Rolling | Blue-Green |
|---|---|---|---|
| Replacement method | Stop, then start | Gradual replacement | Switch environments |
| Old and new versions coexist | Not intentionally | Usually | Yes |
| Deployment downtime | Possible | Usually minimal | Usually minimal |
| Resource requirements | Lower during replacement | Temporary overlap | Higher |
| Rollback speed | Depends on redeployment | Depends on rollout | Often fast |
| Complexity | Low | Medium | High |

The best strategy depends on application availability requirements, infrastructure capacity, compatibility constraints, and operational complexity.

# 🗁 Practical Exercises

### 🖆 Exercise: Recreate Deployment with Docker

1. Create a simple web application.
2. Build Docker image `my-app:1.0.0`.
3. Run the container.
4. Confirm that the application responds.
5. Build `my-app:2.0.0` with a visible version change.
6. Stop and remove the old container.
7. Start the new container.
8. Verify the new version.
9. Measure the downtime.

### 🖆 Exercise: Kubernetes Recreate Strategy

1. Create a Kubernetes Deployment with three replicas.
2. Configure `strategy.type: Recreate`.
3. Deploy version `1.0.0`.
4. Verify all Pods are running.
5. Update the image to version `2.0.0`.
6. Apply the updated manifest.
7. Observe the old Pods terminating.
8. Observe the new Pods starting.
9. Verify the deployment rollout.

### 🖆 Exercise: Implement Rollback

1. Deploy version `1.0.0`.
2. Save its deployment artifact.
3. Deploy version `2.0.0`.
4. Introduce a startup failure in version `2.0.0`.
5. Detect the failure using health checks.
6. Redeploy version `1.0.0`.
7. Verify application recovery.
8. Document the recovery time.

# 🗁 Key Takeaways

* Recreate is a stop-and-replace deployment strategy.
* Existing application instances are stopped before new instances are started.
* The strategy is simple and easy to understand.
* Temporary application downtime is its primary disadvantage.
* It avoids intentionally running multiple application versions simultaneously.
* Kubernetes supports recreate deployments through `strategy.type: Recreate`.
* Docker Compose can recreate containers when deploying updated services.
* Database compatibility must be considered before deployment and rollback.
* Health checks and rollback procedures are essential.
* Recreate is most appropriate when temporary downtime is acceptable.
