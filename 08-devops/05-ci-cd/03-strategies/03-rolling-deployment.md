# Rolling Deployment

Rolling deployment is a release strategy that gradually replaces existing application instances with new instances running an updated version.

Instead of stopping the entire application and deploying a new release at once, the deployment process updates instances in controlled batches.

During the rollout, old and new application versions may run simultaneously. This allows the application to continue serving requests while the deployment progresses.

Rolling deployment is widely used in container orchestration platforms such as Kubernetes because it supports gradual releases, controlled resource replacement, and reduced deployment downtime.

# 🗁 Understanding Rolling Deployment

### 🖆 What Is Rolling Deployment?

A rolling deployment updates application instances incrementally.

Suppose an application has four running instances:

```text
Initial State:

Instance 1 → Version 1.0.0
Instance 2 → Version 1.0.0
Instance 3 → Version 1.0.0
Instance 4 → Version 1.0.0
```

A rolling deployment replaces instances gradually:

```text
Stage 1:

Instance 1 → Version 1.1.0
Instance 2 → Version 1.0.0
Instance 3 → Version 1.0.0
Instance 4 → Version 1.0.0

Stage 2:

Instance 1 → Version 1.1.0
Instance 2 → Version 1.1.0
Instance 3 → Version 1.0.0
Instance 4 → Version 1.0.0

Stage 3:

Instance 1 → Version 1.1.0
Instance 2 → Version 1.1.0
Instance 3 → Version 1.1.0
Instance 4 → Version 1.0.0

Final State:

All Instances → Version 1.1.0
```

The deployment controller determines how many instances can be unavailable or newly created at each stage.

### 🖆 Why Use Rolling Deployment?

Rolling deployment is useful when an application needs to be updated without taking all instances offline simultaneously.

Benefits include:

* Reduced deployment downtime.
* Gradual replacement of application instances.
* Controlled resource utilization.
* Integration with load balancers and health checks.
* Native support in Kubernetes Deployments.
* Easier monitoring during rollout.
* No requirement to maintain two complete production environments.

### 🖆 Rolling Deployment Architecture

```mermaid
flowchart TD
    U["Users"] --> LB["Load Balancer"]
    LB --> A["Application Instances"]
    A --> B["Old Version Instances"]
    A --> C["New Version Instances"]
    B --> DB[("Shared Database")]
    C --> DB
    B --> M["Monitoring"]
    C --> M
```

The load balancer distributes requests among available instances while the deployment controller replaces old instances.

# 🗁 Rolling Deployment Lifecycle

### 🖆 Initial Application State

All instances run the current stable version.

```text
Instance 1 → Version 1.0.0
Instance 2 → Version 1.0.0
Instance 3 → Version 1.0.0
Instance 4 → Version 1.0.0
```

### 🖆 Start Deployment

The deployment controller creates a new instance or updates an existing instance according to the rollout configuration.

### 🖆 Validate New Instances

New instances must pass readiness and health checks before receiving production traffic.

If validation fails, the deployment may pause or fail.

### 🖆 Replace Old Instances

After new instances become ready, old instances are gradually removed.

The process continues until the desired number of instances runs the new version.

### 🖆 Complete Deployment

Once all instances are updated and healthy, the rollout is considered complete.

# 🗁 Rolling Deployment Workflow

```mermaid
flowchart TD
    A["Start Deployment"] --> B["Create New Instance"]
    B --> C["Run Health Checks"]
    C --> D{"Instance Healthy?"}
    D -->|No| E["Pause or Fail Rollout"]
    D -->|Yes| F["Add Instance to Traffic"]
    F --> G["Remove Old Instance"]
    G --> H{"More Instances?"}
    H -->|Yes| B
    H -->|No| I["Complete Deployment"]
```

The exact replacement order depends on the deployment platform and rollout configuration.

# 🗁 Rolling Deployment Configuration

Rolling deployment behavior is controlled through parameters that determine how many instances can be added or removed during each update.

### 🖆 Maximum Unavailable

`maxUnavailable` defines the maximum number or percentage of desired instances that can be unavailable during a rollout.

Example:

```yaml
maxUnavailable: 1
```

With four desired replicas, Kubernetes can allow one unavailable replica during the rollout.

### 🖆 Maximum Surge

`maxSurge` defines the maximum number or percentage of additional instances that can temporarily exist above the desired replica count.

Example:

```yaml
maxSurge: 1
```

With four desired replicas, the rollout may temporarily create one additional replica.

### 🖆 Rollout Strategy Example

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

This configuration allows controlled replacement while keeping additional capacity available during the rollout.

### 🖆 Percentage-Based Configuration

The parameters can also use percentages:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 25%
    maxSurge: 25%
```

For percentage values:

* `maxUnavailable` is rounded down.
* `maxSurge` is rounded up.

The resulting values depend on the desired replica count.

# 🗁 Rolling Deployment with Kubernetes

Kubernetes Deployments support rolling updates through the `RollingUpdate` strategy.

### 🖆 Deployment Configuration

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-app

spec:
  replicas: 4

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1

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
          image: my-app:1.0.0

          ports:
            - containerPort: 3000

          readinessProbe:
            httpGet:
              path: /health
              port: 3000

            initialDelaySeconds: 5
            periodSeconds: 5
```

This Deployment creates four application replicas and uses rolling updates when the Pod template changes.

### 🖆 Deploy the Initial Version

```bash
kubectl apply -f deployment.yaml
```

Check the Deployment:

```bash
kubectl get deployments
kubectl get pods
```

### 🖆 Update the Application Image

```bash
kubectl set image deployment/my-app \
  app=my-app:1.1.0
```

Kubernetes detects the Pod template change and starts a rolling update.

### 🖆 Monitor Rollout Status

```bash
kubectl rollout status deployment/my-app
```

Inspect rollout history:

```bash
kubectl rollout history deployment/my-app
```

### 🖆 Inspect Replica Sets

```bash
kubectl get replicasets
```

A Deployment manages ReplicaSets that represent different Pod templates.

During a rollout, the new ReplicaSet scales up while the old ReplicaSet scales down.

### 🖆 Inspect Pods

```bash
kubectl get pods -o wide
```

Check the application image:

```bash
kubectl get deployment my-app \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
```

### 🖆 Rollback a Deployment

If the new release fails, restore the previous revision:

```bash
kubectl rollout undo deployment/my-app
```

Verify recovery:

```bash
kubectl rollout status deployment/my-app
kubectl get pods
```

### 🖆 Rollback to a Specific Revision

```bash
kubectl rollout history deployment/my-app
```

```bash
kubectl rollout undo deployment/my-app \
  --to-revision=2
```

A rollback restores a previous Deployment Pod template. It does not automatically reverse database migrations or other external changes.

# 🗁 Readiness and Liveness During Rolling Deployment

Health checks are essential because a newly created instance should not receive production traffic until it is ready.

### 🖆 Readiness Probe

A readiness probe determines whether a container is ready to accept requests.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000

  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

If readiness fails, Kubernetes removes the Pod from the ready endpoints of matching Services.

### 🖆 Liveness Probe

A liveness probe determines whether a container should be restarted because it is unhealthy.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 3000

  initialDelaySeconds: 15
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

### 🖆 Startup Probe

A startup probe allows slow-starting applications sufficient time to initialize before liveness and readiness checks take effect.

Example:

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 3000

  periodSeconds: 5
  failureThreshold: 30
```

### 🖆 Why Health Checks Matter

Without appropriate readiness checks, a rolling deployment may send requests to instances that have started but are not ready to serve traffic.

Good health checks help prevent:

* Requests reaching uninitialized instances.
* Premature removal of old instances.
* Traffic being routed to unhealthy containers.
* Deployment progression despite application failures.

# 🗁 Rolling Deployment with Docker

Docker itself does not provide a complete rolling deployment controller for standalone containers.

Rolling updates can be implemented through orchestration systems, deployment automation, or load-balancer-controlled replacement.

### 🖆 Example Architecture

```text
                    Nginx
                      |
          +-----------+-----------+
          |                       |
      App Instance 1         App Instance 2
      Version 1.0.0          Version 1.0.0
```

During deployment:

```text
                    Nginx
                      |
          +-----------+-----------+
          |                       |
      App Instance 1         App Instance 2
      Version 1.1.0          Version 1.0.0
```

After completion:

```text
                    Nginx
                      |
          +-----------+-----------+
          |                       |
      App Instance 1         App Instance 2
      Version 1.1.0          Version 1.1.0
```

### 🖆 Docker Compose Considerations

Docker Compose can recreate services with updated images:

```bash
docker compose pull
docker compose up -d
```

However, this command alone does not guarantee a zero-downtime rolling deployment.

For controlled production replacement, use an orchestration platform or a deployment system that manages multiple instances, health checks, and traffic draining.

# 🗁 Rolling Deployment with Docker Swarm

Docker Swarm supports rolling updates through service update configuration.

### 🖆 Create a Service

```bash
docker service create \
  --name my-app \
  --replicas 4 \
  --publish published=3000,target=3000 \
  my-app:1.0.0
```

### 🖆 Update the Service

```bash
docker service update \
  --image my-app:1.1.0 \
  my-app
```

### 🖆 Configure Update Parallelism

```bash
docker service update \
  --image my-app:1.1.0 \
  --update-parallelism 1 \
  --update-delay 10s \
  my-app
```

This updates one task at a time and waits between updates.

### 🖆 Configure Failure Behavior

```bash
docker service update \
  --update-failure-action rollback \
  --update-monitor 30s \
  my-app
```

The update monitor period allows Swarm to observe updated tasks for failures.

### 🖆 Inspect Update Status

```bash
docker service ps my-app
docker service inspect my-app
```

### 🖆 Manually Roll Back

```bash
docker service rollback my-app
```

Verify the service:

```bash
docker service ps my-app
```

# 🗁 Rolling Deployment with Nginx

Nginx can distribute traffic across application instances while deployment automation replaces them.

### 🖆 Upstream Configuration

```nginx
upstream application {
    least_conn;

    server app-1:3000;
    server app-2:3000;
    server app-3:3000;
    server app-4:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://application;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

The `least_conn` directive sends new requests to the available server with the fewest active connections.

### 🖆 Drain an Instance

Before replacing an instance, it should be removed from new traffic.

For example, an upstream can temporarily mark an instance as unavailable:

```nginx
upstream application {
    server app-1:3000;
    server app-2:3000;
    server app-3:3000 down;
    server app-4:3000;
}
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

After existing connections have drained, replace the instance and restore it to the upstream.

The exact draining behavior depends on the application protocol, Nginx configuration, and connection handling.

# 🗁 Graceful Shutdown

Graceful shutdown allows an application instance to finish existing work before termination.

### 🖆 Why Graceful Shutdown Matters

An instance may be processing:

* Active HTTP requests.
* WebSocket connections.
* Database transactions.
* Background jobs.
* Message queue operations.
* File uploads.

Terminating it immediately can interrupt these operations.

### 🖆 Application Shutdown Example

Node.js example:

```javascript
import http from "node:http";

const server = http.createServer((req, res) => {
  res.end("Application running");
});

server.listen(3000);

process.on("SIGTERM", () => {
  console.log("Received SIGTERM");

  server.close(() => {
    console.log("HTTP server closed");
    process.exit(0);
  });

  setTimeout(() => {
    console.error("Graceful shutdown timed out");
    process.exit(1);
  }, 10000).unref();
});
```

The HTTP server stops accepting new connections and waits for existing connections to close.

Production applications should also stop background workers, finish or safely requeue jobs, and close database connections.

### 🖆 Kubernetes Termination Grace Period

Kubernetes allows a configurable period for graceful Pod termination.

```yaml
spec:
  terminationGracePeriodSeconds: 30
```

The application should complete shutdown within this period.

If it does not terminate in time, Kubernetes may force termination.

# 🗁 Rolling Deployment and Database Compatibility

During a rolling deployment, old and new application versions may run simultaneously.

Both versions can access the same database.

This makes backward-compatible schema changes essential.

### 🖆 Compatibility Problems

Suppose version `1.0.0` uses:

```text
users.full_name
```

Version `1.1.0` expects:

```text
users.display_name
```

If the old column is removed before the old instances are replaced, version `1.0.0` may fail.

### 🖆 Expand-and-Contract Approach

**Expand**

Add the new column while preserving the old one.

**Migrate**

Backfill existing records and support both representations.

**Deploy**

Release the new application version.

**Contract**

Remove the old column in a later release after confirming no running application depends on it.

### 🖆 Database Compatibility Checklist

* Old and new application versions can access the schema.
* New columns have safe defaults where necessary.
* Data migrations are tested.
* Destructive changes are deferred.
* Database rollback procedures are documented.
* Background workers support the transition.
* Rollback does not depend on lost data.

# 🗁 Rolling Deployment in CI/CD

CI/CD pipelines can automate rolling deployment through orchestration commands and deployment scripts.

### 🖆 Typical Pipeline Stages

```mermaid
flowchart TD
    A["Source Checkout"] --> B["Build Application"]
    B --> C["Run Tests"]
    C --> D["Publish Artifact"]
    D --> E["Start Rolling Deployment"]
    E --> F["Update Instance Batch"]
    F --> G["Check Health"]
    G --> H{"Healthy?"}
    H -->|No| I["Pause or Roll Back"]
    H -->|Yes| J{"More Instances?"}
    J -->|Yes| F
    J -->|No| K["Complete Deployment"]
```

### 🖆 Example GitHub Actions Workflow

```yaml
name: Rolling Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Build image
        run: |
          docker build \
            -t my-app:${{ github.sha }} .

      - name: Publish image
        run: |
          ./publish-image.sh "${{ github.sha }}"

      - name: Start rolling update
        run: |
          ./deploy-rolling.sh "${{ github.sha }}"

      - name: Verify deployment
        run: |
          ./verify-deployment.sh
```

The deployment and verification scripts must implement the target platform's rollout process. Registry authentication and deployment credentials should be configured securely.

### 🖆 Deployment Approval

A production environment can require approval before the deployment job starts.

This is useful when production releases need operational review or authorization.

### 🖆 Automated Rollback

A pipeline can monitor deployment status and initiate rollback when the rollout fails.

For Kubernetes:

```bash
kubectl rollout status deployment/my-app \
  --timeout=5m
```

If the command fails, the pipeline can execute:

```bash
kubectl rollout undo deployment/my-app
```

The pipeline should also verify that recovery succeeded and report the original deployment failure.

# 🗁 Rolling Deployment Challenges

### 🖆 Mixed Application Versions

Old and new versions run simultaneously during the rollout.

They must remain compatible with shared APIs, database schemas, caches, and message formats.

### 🖆 Capacity Reduction

If too many old instances are removed before replacements become ready, the application may experience reduced capacity.

Configure `maxUnavailable` and `maxSurge` according to resource availability and workload requirements.

### 🖆 Slow Startup

Applications that require substantial initialization time may delay deployment.

Readiness probes should reflect actual application readiness rather than simply checking whether the process has started.

### 🖆 Long-Running Requests

Requests that remain active during instance termination may be interrupted.

Use connection draining and graceful shutdown.

### 🖆 Deployment Deadlocks

A rollout can stop progressing because new instances cannot become ready.

Possible causes include:

* Invalid application configuration.
* Missing environment variables.
* Image pull failures.
* Insufficient resources.
* Database connectivity problems.
* Failed readiness probes.

### 🖆 Shared Background Processing

Multiple application versions may process the same jobs or messages.

Use idempotency, distributed coordination, and compatible job formats.

# 🗁 Rolling Deployment Best Practices

### 🖆 Use Small Deployment Batches

Small batches limit the number of instances affected by a failed release.

### 🖆 Configure Health Checks

Use readiness, liveness, and startup probes appropriately.

### 🖆 Maintain Minimum Capacity

Ensure enough healthy instances remain available throughout the deployment.

### 🖆 Use Graceful Shutdown

Allow existing requests and background operations to finish safely.

### 🖆 Preserve Backward Compatibility

Keep application interfaces and database schemas compatible during the transition.

### 🖆 Monitor Every Deployment Stage

Observe errors, latency, resource utilization, and business transactions.

### 🖆 Keep Rollback Available

Preserve previous artifacts and deployment revisions.

### 🖆 Test Failure Scenarios

Test failed readiness checks, unavailable resources, image pull failures, and rollback procedures.

### 🖆 Automate Deployment Verification

Use pipeline checks to prevent a deployment from being marked successful before all instances are healthy.

# 🗁 Practical Exercises

### 🖆 Exercise: Kubernetes Rolling Update

1. Create a Deployment with four replicas.
2. Deploy version `1.0.0`.
3. Configure readiness and liveness probes.
4. Set `maxUnavailable` to `1`.
5. Set `maxSurge` to `1`.
6. Update the image to `1.1.0`.
7. Monitor the rollout.
8. Inspect ReplicaSets and Pods.
9. Verify the final application version.

### 🖆 Exercise: Kubernetes Rollback

1. Deploy a working application.
2. Update it to a version with a failing readiness probe.
3. Monitor rollout status.
4. Inspect the Deployment events.
5. Restore the previous revision.
6. Verify application health.

### 🖆 Exercise: Docker Swarm Rolling Update

1. Initialize a Docker Swarm.
2. Create a service with four replicas.
3. Deploy version `1.0.0`.
4. Configure update parallelism.
5. Configure update delay.
6. Update to version `1.1.0`.
7. Inspect service tasks.
8. Trigger a rollback.
9. Verify the restored version.

### 🖆 Exercise: Graceful Shutdown

1. Create an HTTP application.
2. Add a SIGTERM handler.
3. Start a long-running request.
4. Send a termination signal.
5. Observe whether the request completes.
6. Configure a shutdown timeout.
7. Repeat the test under container termination.

### 🖆 Exercise: CI/CD Rolling Deployment

1. Create a GitHub Actions workflow.
2. Build and publish an immutable image.
3. Deploy the image to Kubernetes.
4. Configure rollout monitoring.
5. Add a production approval gate.
6. Implement automatic rollback on rollout failure.
7. Verify deployment status.
8. Record deployment duration.

# 🗁 Key Takeaways

* Rolling deployment replaces application instances gradually.
* Old and new application versions may coexist during deployment.
* Kubernetes Deployments support rolling updates through `RollingUpdate`.
* `maxUnavailable` controls how many desired instances may be unavailable.
* `maxSurge` controls how many additional instances may temporarily run.
* Readiness probes prevent unready instances from receiving Service traffic.
* Graceful shutdown protects active requests and background operations.
* Docker Swarm supports controlled rolling updates.
* Database and API compatibility are essential when multiple versions run simultaneously.
* CI/CD pipelines can automate deployment, validation, monitoring, and rollback.
* Rolling deployments reduce release disruption but do not guarantee zero downtime.
