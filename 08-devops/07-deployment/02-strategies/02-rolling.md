# Rolling Deployment Strategy

Rolling deployment is a deployment strategy that gradually replaces existing application instances with new instances while keeping the application available to serve requests.

Instead of stopping all existing instances at once, the deployment process updates a limited number of instances at a time.

This allows old and new application versions to coexist temporarily during the deployment process.

Rolling deployment is widely used in production environments because it can reduce downtime without requiring a completely separate production environment.

# 🗁 How Rolling Deployment Works

### 🖆 Deployment Lifecycle

A typical rolling deployment follows these steps:

1. Start with the existing application version.
2. Select a limited number of instances for replacement.
3. Stop or remove the selected old instances.
4. Start new instances with the updated version.
5. Wait for the new instances to become healthy.
6. Continue replacing the remaining instances.
7. Complete the deployment when all instances run the new version.

### 🖆 Deployment Diagram

```mermaid
flowchart TD
    A[Existing Version Running] --> B[Select Instances]
    B --> C[Replace Selected Instances]
    C --> D[Start New Version]
    D --> E[Wait for Readiness]
    E --> F{Healthy?}
    F -->|No| G[Pause or Roll Back]
    F -->|Yes| H{More Instances?}
    H -->|Yes| B
    H -->|No| I[Deployment Complete]
```

### 🖆 Instance Replacement Example

Assume an application has four instances running version `1.0.0`.

**Before deployment:**

```text
Load Balancer
      |
      +-- Instance 1: v1.0.0
      +-- Instance 2: v1.0.0
      +-- Instance 3: v1.0.0
      +-- Instance 4: v1.0.0
```

**During deployment:**

The first two instances are replaced.

```text
Load Balancer
      |
      +-- Instance 1: v2.0.0
      +-- Instance 2: v2.0.0
      +-- Instance 3: v1.0.0
      +-- Instance 4: v1.0.0
```

Next, the remaining instances are replaced.

```text
Load Balancer
      |
      +-- Instance 1: v2.0.0
      +-- Instance 2: v2.0.0
      +-- Instance 3: v2.0.0
      +-- Instance 4: v2.0.0
```

The application remains available throughout the process when sufficient healthy capacity is maintained.

# 🗁 Rolling Deployment Configuration

### 🖆 Rolling Deployment Parameters

Important parameters control how many instances are updated and how application availability is maintained.

| Parameter | Description |
|---|---|
| Batch size | Number of instances updated in one batch |
| Maximum unavailable | Maximum instances allowed to be unavailable |
| Maximum surge | Additional instances allowed during deployment |
| Readiness check | Determines whether a new instance can receive traffic |
| Deployment timeout | Maximum time allowed for deployment progress |
| Progress deadline | Time limit for deployment progress before failure is reported |

### 🖆 Batch Size

Batch size determines how many instances are replaced during each deployment step.

For example, with eight instances:

* Batch size 1: Replace one instance at a time.
* Batch size 2: Replace two instances at a time.
* Batch size 4: Replace four instances at a time.
* Batch size 8: Replace all instances in one batch.

Smaller batches generally reduce the impact of a failed update but increase deployment duration.

### 🖆 Maximum Unavailable

Maximum unavailable defines how many instances can be unavailable during the deployment.

For example:

```text
Total instances: 5
Maximum unavailable: 1
```

At least four instances should remain available under the deployment controller's availability rules.

### 🖆 Maximum Surge

Maximum surge defines how many additional instances can be created temporarily above the desired replica count.

For example:

```text
Desired replicas: 5
Maximum surge: 2
```

The deployment may temporarily run up to seven instances.

Surge capacity can help preserve availability while replacing old instances, but it requires additional infrastructure resources.

# 🗁 Kubernetes Rolling Deployment

Kubernetes Deployments use the rolling update strategy by default.

### 🖆 Deployment Manifest

Example `deployment.yaml`:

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
      maxSurge: 1
      maxUnavailable: 1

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

          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
```

### 🖆 Understanding the Configuration

**replicas**

```yaml
replicas: 4
```

The desired number of application Pods is four.

**maxSurge**

```yaml
maxSurge: 1
```

Kubernetes can temporarily create one additional Pod above the desired replica count.

**maxUnavailable**

```yaml
maxUnavailable: 1
```

Kubernetes can allow one Pod below the desired available replica count during the rollout.

**readinessProbe**

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 3000
```

The readiness probe determines whether a container is ready to receive traffic.

A container that is not ready is excluded from normal Service traffic.

### 🖆 Deploy the Updated Application

Apply the manifest:

```bash
kubectl apply -f deployment.yaml
```

Watch the rollout:

```bash
kubectl rollout status deployment/my-app
```

Inspect Pods:

```bash
kubectl get pods -l app=my-app -w
```

Inspect Deployment details:

```bash
kubectl describe deployment my-app
```

### 🖆 Pause and Resume a Rollout

Pause deployment progress:

```bash
kubectl rollout pause deployment/my-app
```

Resume deployment progress:

```bash
kubectl rollout resume deployment/my-app
```

Pausing a rollout is useful when an operator needs to inspect deployment behavior before allowing further changes.

### 🖆 Roll Back a Deployment

Inspect rollout history:

```bash
kubectl rollout history deployment/my-app
```

Undo the latest rollout:

```bash
kubectl rollout undo deployment/my-app
```

Undo to a specific revision:

```bash
kubectl rollout undo deployment/my-app --to-revision=2
```

Check rollout status:

```bash
kubectl rollout status deployment/my-app
```

A Kubernetes Deployment rollback restores a previous Pod template. It does not automatically reverse database migrations or external configuration changes.

# 🗁 Rolling Deployment with Docker

Docker does not provide a built-in multi-instance rolling deployment controller equivalent to Kubernetes Deployments.

Rolling updates can be implemented through an orchestrator or deployment automation.

### 🖆 Docker Swarm Rolling Updates

Docker Swarm supports rolling updates for replicated services.

Create a service:

```bash
docker service create \
  --name my-app \
  --replicas 4 \
  --publish published=3000,target=3000 \
  my-app:1.0.0
```

Update the service:

```bash
docker service update \
  --image my-app:2.0.0 \
  --update-parallelism 1 \
  --update-delay 10s \
  my-app
```

Important options:

| Option | Description |
|---|---|
| `--image` | New container image |
| `--update-parallelism` | Number of tasks updated simultaneously |
| `--update-delay` | Delay between update batches |
| `--update-failure-action` | Action when an update fails |
| `--update-monitor` | Monitoring period after task update |
| `--update-order` | Update order: stop-first or start-first |

Inspect the service:

```bash
docker service ps my-app
```

Inspect service configuration:

```bash
docker service inspect my-app
```

### 🖆 Docker Swarm Rollback

Rollback a service update:

```bash
docker service rollback my-app
```

Inspect the service tasks after rollback:

```bash
docker service ps my-app
```

Rollback behavior depends on the service update configuration and the availability of the previous image.

# 🗁 Rolling Deployment with Load Balancers

A load balancer distributes application traffic across healthy instances.

It plays an important role in rolling deployments because unhealthy or unavailable instances should not receive normal application traffic.

### 🖆 Traffic Distribution

Before deployment:

```text
             Load Balancer
                   |
       +-----------+-----------+
       |           |           |
    Server 1    Server 2    Server 3
      v1.0        v1.0        v1.0
```

During deployment:

```text
             Load Balancer
                   |
       +-----------+-----------+
       |           |           |
    Server 1    Server 2    Server 3
      v2.0        v1.0        v1.0
```

After deployment:

```text
             Load Balancer
                   |
       +-----------+-----------+
       |           |           |
    Server 1    Server 2    Server 3
      v2.0        v2.0        v2.0
```

### 🖆 Health-Based Traffic Routing

A load balancer should route traffic only to healthy application instances.

Typical verification includes:

* Application process is running.
* Readiness endpoint responds successfully.
* Required dependencies are available.
* Instance has completed initialization.
* Instance is not draining connections.

A readiness check is different from a process check: a process can be running while the application is not yet ready to handle requests.

# 🗁 Rolling Deployment Challenges

### 🖆 Mixed-Version Compatibility

During a rolling deployment, old and new application versions coexist.

For example:

```text
Instance 1: v2.0.0
Instance 2: v2.0.0
Instance 3: v1.0.0
Instance 4: v1.0.0
```

Both versions may receive traffic simultaneously.

The application must support compatibility between versions during this transition.

Potential issues include:

* API contract changes.
* Incompatible database schemas.
* Session format changes.
* Cache format changes.
* Message queue payload changes.
* Shared filesystem changes.

### 🖆 Database Compatibility

Database changes must support both old and new application versions during the rollout.

A safer approach is expand-and-contract migration.

**Expand:**

Add new schema elements without immediately removing old ones.

**Migrate:**

Deploy application code that supports both old and new representations where necessary.

**Contract:**

Remove obsolete schema elements only after all old application versions and dependent processes have been retired.

### 🖆 Resource Constraints

Rolling deployments may temporarily require additional resources.

For example:

```text
Desired replicas: 6
Maximum surge: 2

Maximum temporary replicas: 8
```

The cluster must have enough CPU, memory, and scheduling capacity to run the additional Pods.

### 🖆 Long-Running Requests

Terminating an instance can interrupt active requests if connections are not drained properly.

Use graceful shutdown and appropriate termination settings to allow requests to finish.

### 🖆 Deployment Stalls

A rollout may stop progressing because:

* New Pods cannot start.
* Image downloads fail.
* Readiness checks fail.
* Resource quotas are exceeded.
* Nodes have insufficient capacity.
* Application startup takes too long.

Monitor deployment events and application logs to identify the cause.

# 🗁 Rolling Deployment Best Practices

### 🖆 Use Small Deployment Batches

Start with a conservative batch size for production workloads.

Small batches limit the number of instances affected by a defective release.

### 🖆 Configure Readiness Probes

Ensure new instances become ready before old instances are removed when using surge-based replacement.

### 🖆 Maintain Sufficient Capacity

Plan resource requirements for temporary additional instances.

### 🖆 Ensure Version Compatibility

Keep application APIs, database schemas, sessions, and message formats compatible during the transition.

### 🖆 Monitor Every Deployment Batch

Track:

* Request success rate.
* HTTP error rate.
* Response latency.
* CPU utilization.
* Memory utilization.
* Pod readiness.
* Application logs.

### 🖆 Define Rollback Conditions

Establish measurable conditions that should stop or reverse a rollout.

Examples:

* Readiness failures exceed an acceptable threshold.
* Error rate increases significantly.
* Critical application workflows fail.
* Application latency exceeds the service objective.

### 🖆 Use Immutable Artifacts

Deploy specific image tags or digests rather than relying on mutable tags such as `latest`.

Example:

```yaml
image: my-app:2.0.0
```

For stronger artifact identity, use an image digest:

```yaml
image: my-app@sha256:REPLACE_WITH_VERIFIED_DIGEST
```

### 🖆 Use Graceful Shutdown

Allow existing requests to complete before terminating an instance.

Configure application shutdown behavior, load balancer connection draining, and orchestration termination settings together.

# 🗁 Rolling Deployment vs Recreate Deployment

| Characteristic | Rolling | Recreate |
|---|---|---|
| Replacement | Gradual | Complete replacement |
| Existing instances | Replaced in batches | Stopped first |
| Downtime | Usually minimal | Usually noticeable |
| Version coexistence | Temporary | Not intentionally |
| Resource requirements | May need extra capacity | Usually lower |
| Complexity | Moderate | Low |
| Compatibility requirements | High during transition | Lower during transition |
| Rollback | Depends on rollout history and compatibility | Usually another deployment |

Rolling deployment is generally preferable when service availability matters and application versions can coexist safely.

Recreate deployment is simpler when downtime is acceptable or simultaneous operation of different versions is unsuitable.

# 🗁 Practical Exercises

### 🖆 Exercise: Kubernetes Rolling Update

1. Create a Kubernetes Deployment with four replicas.
2. Deploy application version `1.0.0`.
3. Configure `RollingUpdate`.
4. Set `maxSurge` to `1`.
5. Set `maxUnavailable` to `1`.
6. Deploy version `2.0.0`.
7. Observe the replacement process.
8. Inspect Pod readiness.
9. Confirm all Pods use the new image.

### 🖆 Exercise: Observe Deployment Failure

1. Deploy a working application version.
2. Change the image to an invalid image reference.
3. Apply the updated Deployment.
4. Inspect Pod status.
5. Review Deployment events.
6. Identify the failed image retrieval.
7. Restore the valid image.
8. Verify rollout completion.

### 🖆 Exercise: Test Rollback

1. Deploy version `1.0.0`.
2. Update to version `2.0.0`.
3. Inspect rollout history.
4. Roll back to the previous revision.
5. Verify application health.
6. Confirm that the previous version is running.

### 🖆 Exercise: Configure Rolling Updates with Docker Swarm

1. Initialize a Docker Swarm.
2. Create a replicated service.
3. Deploy image version `1.0.0`.
4. Configure update parallelism.
5. Set an update delay.
6. Update the service to version `2.0.0`.
7. Monitor service tasks.
8. Practice service rollback.

# 🗁 Key Takeaways

* Rolling deployment replaces application instances gradually.
* It can maintain application availability during deployment.
* Old and new versions coexist temporarily.
* Kubernetes Deployments support rolling updates by default.
* `maxSurge` controls additional temporary instances.
* `maxUnavailable` controls permitted unavailable replicas.
* Readiness probes help prevent traffic from reaching unready instances.
* Database and API compatibility are essential during mixed-version operation.
* Load balancers help distribute traffic across healthy instances.
* Resource capacity, graceful shutdown, and monitoring are important.
* Rollback procedures should be tested before production deployment.
