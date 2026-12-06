# Kubernetes Deployments

A Deployment is a Kubernetes workload resource that manages stateless application Pods through ReplicaSets.

It provides declarative application management, allowing users to specify the desired number of replicas and the configuration of application Pods.

Kubernetes continuously works to reconcile the actual cluster state with the desired state defined in the Deployment.

Deployments are commonly used to manage web applications, APIs, microservices, and other stateless workloads.

# 🗁 What Is a Deployment?

A Deployment is a higher-level Kubernetes controller that manages ReplicaSets, which in turn manage Pods.

Instead of manually creating and maintaining individual Pods, you define the desired application state in a Deployment manifest.

Kubernetes handles:

* Creating application Pods.
* Maintaining the desired replica count.
* Replacing failed or deleted Pods.
* Performing rolling updates.
* Managing application revisions.
* Rolling back unsuccessful deployments.
* Scaling applications.

A Deployment provides declarative lifecycle management for stateless applications.

# 🗁 Deployment Architecture

A Deployment manages ReplicaSets, and each ReplicaSet manages a group of Pods.

```mermaid
flowchart TB
    D["Deployment"]
    RS1["ReplicaSet"]
    P1["Pod 1"]
    P2["Pod 2"]
    P3["Pod 3"]

    D --> RS1
    RS1 --> P1
    RS1 --> P2
    RS1 --> P3
```

During an application update, a Deployment may create a new ReplicaSet while gradually scaling down the previous ReplicaSet.

```mermaid
flowchart TB
    D["Deployment"]

    OLD["Old ReplicaSet"]
    NEW["New ReplicaSet"]

    P1["Old Pod"]
    P2["Old Pod"]
    P3["New Pod"]
    P4["New Pod"]

    D --> OLD
    D --> NEW

    OLD --> P1
    OLD --> P2

    NEW --> P3
    NEW --> P4
```

The Deployment controller manages the transition between ReplicaSets according to the configured rollout strategy.

# 🗁 Creating a Deployment

A Deployment is defined using a Kubernetes YAML manifest.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Save the file as `deployment.yaml`.

Apply the manifest:

```bash
kubectl apply -f deployment.yaml
```

Check the Deployment:

```bash
kubectl get deployments
```

Check its ReplicaSets:

```bash
kubectl get replicasets
```

Check the Pods:

```bash
kubectl get pods
```

Kubernetes creates the required ReplicaSet and Pods to satisfy the desired replica count.

# 🗁 Deployment YAML Structure

A Deployment manifest contains several important fields.

| Field | Purpose |
|---|---|
| apiVersion | Defines the API version |
| kind | Specifies the resource type |
| metadata | Defines Deployment identity and metadata |
| spec.replicas | Specifies the desired number of Pods |
| spec.selector | Identifies Pods managed by the Deployment |
| spec.template | Defines the Pod template |
| spec.strategy | Configures the update strategy |
| spec.revisionHistoryLimit | Controls retained old ReplicaSets |
| spec.minReadySeconds | Defines how long a Pod must remain ready before being considered available |
| spec.progressDeadlineSeconds | Defines the maximum time allowed for rollout progress |

The selector must match the labels specified in the Pod template.

For `apps/v1` Deployments, the selector is required and is immutable after creation.

# 🗁 Replica Count

The `replicas` field determines how many Pod instances the Deployment should maintain.

Example:

```yaml
spec:
  replicas: 5
```

This configuration requests five Pod replicas.

Check the replica count:

```bash
kubectl get deployment nginx-deployment
```

Example output:

```text
NAME               READY   UP-TO-DATE   AVAILABLE
nginx-deployment   5/5     5            5
```

The replica count can be changed by updating the manifest or using the scaling command.

# 🗁 Scaling Deployments

Scaling changes the desired number of application Pods.

Scale a Deployment to five replicas:

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

Scale it down to two replicas:

```bash
kubectl scale deployment nginx-deployment --replicas=2
```

Verify the result:

```bash
kubectl get deployment nginx-deployment
```

Scaling can also be performed by updating the manifest:

```yaml
spec:
  replicas: 5
```

Then apply the changes:

```bash
kubectl apply -f deployment.yaml
```

The Deployment controller creates or removes Pods until the actual replica count matches the desired count.

# 🗁 Deployment Labels and Selectors

Labels identify Kubernetes resources, while selectors determine which resources a controller manages.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend
      tier: application

  template:
    metadata:
      labels:
        app: backend
        tier: application

    spec:
      containers:
        - name: backend
          image: nginx:stable
```

The selector matches Pods containing both labels:

```text
app=backend
tier=application
```

List matching Pods:

```bash
kubectl get pods -l app=backend
```

List Deployments:

```bash
kubectl get deployments -l app=backend
```

Selectors should be designed carefully to prevent overlapping ownership between controllers.

# 🗁 Deployment Update Strategy

A Deployment supports two primary update strategies:

* RollingUpdate
* Recreate

The strategy determines how Kubernetes replaces existing Pods when the Pod template changes.

# 🗁 Rolling Update

RollingUpdate gradually replaces old Pods with new Pods.

It is the default Deployment strategy.

Example:

```yaml
spec:
  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

**maxSurge**

Defines the maximum number of additional Pods that can be created above the desired replica count during an update.

**maxUnavailable**

Defines the maximum number of Pods that can be unavailable during an update.

For example, with five desired replicas:

* `maxSurge: 1` allows up to six total Pods during the rollout.
* `maxUnavailable: 1` allows at least four Pods to remain available, subject to readiness and rollout progress.

Rolling update process:

```mermaid
flowchart TD
    A["Existing Pods Running"] --> B["Create New Pod"]
    B --> C["Wait for New Pod Readiness"]
    C --> D["Remove an Old Pod"]
    D --> E{"Old Pods Remaining?"}
    E -->|Yes| B
    E -->|No| F["Rollout Complete"]
```

Rolling updates reduce downtime when the application, readiness checks, and available cluster capacity are configured appropriately.

# 🗁 Recreate Strategy

The Recreate strategy terminates existing Pods before creating new Pods.

Example:

```yaml
spec:
  strategy:
    type: Recreate
```

The process is:

```mermaid
flowchart TD
    A["Old Pods Running"] --> B["Terminate Old Pods"]
    B --> C["Create New Pods"]
    C --> D["New Pods Become Ready"]
```

During the transition, the application may experience downtime because old Pods are terminated before new Pods are created.

Recreate can be useful when application versions cannot safely run simultaneously.

# 🗁 Updating Container Images

A Deployment can be updated by changing the container image.

Update an image using kubectl:

```bash
kubectl set image deployment/nginx-deployment \
  nginx=nginx:1.27
```

Check the rollout:

```bash
kubectl rollout status deployment/nginx-deployment
```

Inspect the Deployment:

```bash
kubectl describe deployment nginx-deployment
```

The Deployment controller detects the Pod template change and creates a new ReplicaSet.

The previous ReplicaSet is retained according to the revision history configuration.

# 🗁 Deployment Rollout

A rollout represents a Deployment's progression through a new revision.

Check rollout status:

```bash
kubectl rollout status deployment/nginx-deployment
```

View rollout history:

```bash
kubectl rollout history deployment/nginx-deployment
```

Inspect a particular revision:

```bash
kubectl rollout history deployment/nginx-deployment --revision=2
```

A rollout can be considered complete when the Deployment has updated and available replicas matching its desired state and no old replicas remain.

# 🗁 Deployment Rollback

Rollback restores a previous Deployment revision.

This is useful when a new application version introduces problems.

View revision history:

```bash
kubectl rollout history deployment/nginx-deployment
```

Undo the latest rollout:

```bash
kubectl rollout undo deployment/nginx-deployment
```

Rollback to a specific revision:

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

Verify the rollback:

```bash
kubectl rollout status deployment/nginx-deployment
```

A rollback works by restoring a previous Pod template through the Deployment's revision history.

It does not automatically reverse database schema changes, external configuration changes, or other side effects caused by the application.

# 🗁 Pausing and Resuming Deployments

A Deployment rollout can be paused while multiple changes are applied.

Pause a Deployment:

```bash
kubectl rollout pause deployment/nginx-deployment
```

Apply additional changes:

```bash
kubectl set image deployment/nginx-deployment \
  nginx=nginx:1.28

kubectl set resources deployment/nginx-deployment \
  -c=nginx \
  --limits=cpu=500m,memory=512Mi
```

Resume the Deployment:

```bash
kubectl rollout resume deployment/nginx-deployment
```

Check its status:

```bash
kubectl rollout status deployment/nginx-deployment
```

Pausing allows multiple Pod template changes to be grouped before the rollout proceeds.

# 🗁 Deployment Revision History

Kubernetes maintains Deployment revision history through ReplicaSets.

The `revisionHistoryLimit` field controls how many old ReplicaSets are retained for rollback.

Example:

```yaml
spec:
  revisionHistoryLimit: 5
```

This configuration retains up to five old Deployment revisions when eligible for cleanup.

A value of `0` removes old ReplicaSets after they are no longer required, preventing rollback to those revisions.

Inspect ReplicaSets:

```bash
kubectl get replicasets
```

Inspect a Deployment's revision history:

```bash
kubectl rollout history deployment/nginx-deployment
```

Retaining revision history is useful for operational recovery, but it should be balanced against cluster resource usage and application release policies.

# 🗁 Deployment Availability

Deployment availability describes whether enough Pods are ready to serve application traffic.

Important fields include:

**minReadySeconds**

Specifies how long a newly ready Pod must remain ready before it is considered available.

**progressDeadlineSeconds**

Specifies how long Kubernetes waits for a Deployment to make progress before reporting a stalled rollout.

Example:

```yaml
spec:
  minReadySeconds: 10
  progressDeadlineSeconds: 600
```

A Deployment that fails to progress within its deadline reports a `ProgressDeadlineExceeded` condition.

Kubernetes reports this condition but does not automatically roll back the Deployment.

# 🗁 Deployment Resource Configuration

Resource requests and limits should be defined for application containers.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: resource-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: resource-app

  template:
    metadata:
      labels:
        app: resource-app

    spec:
      containers:
        - name: app
          image: nginx:stable

          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"

            limits:
              cpu: "500m"
              memory: "512Mi"
```

Requests help the scheduler select suitable nodes, while limits constrain resource consumption.

Appropriate resource configuration improves workload stability and cluster resource utilization.

# 🗁 Deployment Environment Configuration

Deployments can provide environment variables to application containers.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: environment-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: environment-app

  template:
    metadata:
      labels:
        app: environment-app

    spec:
      containers:
        - name: app
          image: nginx:stable

          env:
            - name: APP_ENV
              value: production

            - name: LOG_LEVEL
              value: info
```

For larger configurations, use ConfigMaps and Secrets instead of embedding every configuration value directly into the Deployment manifest.

Changes to environment variables in the Pod template trigger a new rollout.

# 🗁 Deployment Health Checks

Readiness and liveness probes help Kubernetes manage application health.

A readiness probe determines whether a container should receive traffic.

A liveness probe determines whether a container should be restarted.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: health-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: health-app

  template:
    metadata:
      labels:
        app: health-app

    spec:
      containers:
        - name: app
          image: nginx:stable

          ports:
            - containerPort: 80

          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5

          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10
```

A Deployment uses Pod readiness when determining how many replicas are available during rollout.

# 🗁 Deployment Scaling and Autoscaling

Manual scaling changes the desired replica count.

For applications with variable workloads, Kubernetes can use a HorizontalPodAutoscaler (HPA) to adjust replica counts automatically.

Example:

```bash
kubectl autoscale deployment nginx-deployment \
  --min=2 \
  --max=10 \
  --cpu-percent=70
```

Inspect the autoscaler:

```bash
kubectl get hpa
```

The HPA adjusts the Deployment's desired replica count based on observed metrics and its configured scaling targets.

CPU-based autoscaling requires resource requests and a functioning metrics pipeline, commonly provided by Metrics Server.

# 🗁 Deployment Management Commands

Common kubectl commands for Deployment management:

| Command | Purpose |
|---|---|
| `kubectl get deployments` | List Deployments |
| `kubectl describe deployment NAME` | Display Deployment details |
| `kubectl create deployment NAME --image=IMAGE` | Create a Deployment |
| `kubectl apply -f FILE.yaml` | Apply a manifest |
| `kubectl edit deployment NAME` | Edit a Deployment |
| `kubectl scale deployment NAME --replicas=N` | Change replica count |
| `kubectl set image deployment/NAME CONTAINER=IMAGE` | Update an image |
| `kubectl rollout status deployment/NAME` | Check rollout progress |
| `kubectl rollout history deployment/NAME` | View revision history |
| `kubectl rollout undo deployment/NAME` | Roll back a rollout |
| `kubectl rollout pause deployment/NAME` | Pause a rollout |
| `kubectl rollout resume deployment/NAME` | Resume a rollout |
| `kubectl delete deployment NAME` | Delete a Deployment |

# 🗁 Deployment Troubleshooting

Deployment problems can result from invalid manifests, image failures, insufficient resources, scheduling constraints, or unhealthy application containers.

Common symptoms:

| Problem | Possible Cause |
|---|---|
| Deployment has unavailable replicas | Pods are not ready |
| Deployment stuck progressing | New Pods cannot become available |
| ImagePullBackOff | Image retrieval failure |
| CrashLoopBackOff | Application repeatedly exits |
| FailedScheduling | No suitable node is available |
| ProgressDeadlineExceeded | Deployment failed to progress within its deadline |
| Old ReplicaSets remain | Previous revisions are retained or rollout is incomplete |

**Check Deployments**

```bash
kubectl get deployments
```

**Inspect Deployment details**

```bash
kubectl describe deployment nginx-deployment
```

**Check ReplicaSets**

```bash
kubectl get replicasets
```

**Check Pods**

```bash
kubectl get pods -l app=nginx
```

**Inspect Pod events**

```bash
kubectl describe pod <pod-name>
```

**Check application logs**

```bash
kubectl logs <pod-name>
```

**Inspect namespace events**

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Check rollout status**

```bash
kubectl rollout status deployment/nginx-deployment
```

Use these commands together to identify whether a problem originates from the Deployment controller, ReplicaSet, Pod scheduling, container startup, or application health.

# 🗁 Deployment Best Practices

* Use Deployments for stateless applications.
* Define the desired replica count explicitly.
* Use meaningful labels and selectors.
* Keep Pod template labels consistent with Deployment selectors.
* Prefer RollingUpdate for applications that support gradual replacement.
* Configure readiness, liveness, and startup probes appropriately.
* Define CPU and memory requests.
* Set resource limits according to application requirements.
* Use immutable or controlled image tags instead of relying on `latest`.
* Store application configuration in ConfigMaps and Secrets.
* Retain enough revision history for practical rollback.
* Monitor rollout status during releases.
* Test rollback procedures before production incidents.
* Use HPA when workloads require automatic scaling.
* Design applications to tolerate Pod replacement and temporary unavailability.
* Coordinate application rollouts with database migration strategies.

# 🗁 Practical Deployment Exercise

Create, scale, update, and roll back a Kubernetes Deployment.

**Step 1: Create a namespace**

```bash
kubectl create namespace deployment-lab
```

**Step 2: Create a Deployment manifest**

Save the following configuration as `nginx-deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment
  namespace: deployment-lab

  labels:
    app: nginx

spec:
  replicas: 3

  revisionHistoryLimit: 5

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:1.27

          ports:
            - containerPort: 80

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"

            limits:
              cpu: "250m"
              memory: "256Mi"

          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5

          livenessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 10
```

**Step 3: Create the Deployment**

```bash
kubectl apply -f nginx-deployment.yaml
```

**Step 4: Verify the Deployment**

```bash
kubectl get deployments -n deployment-lab
```

**Step 5: Inspect ReplicaSets and Pods**

```bash
kubectl get replicasets -n deployment-lab

kubectl get pods -n deployment-lab -o wide
```

**Step 6: Scale the Deployment**

```bash
kubectl scale deployment nginx-deployment \
  --replicas=5 \
  -n deployment-lab
```

Verify:

```bash
kubectl get deployment nginx-deployment -n deployment-lab
```

**Step 7: Update the container image**

```bash
kubectl set image deployment/nginx-deployment \
  nginx=nginx:1.28 \
  -n deployment-lab
```

**Step 8: Monitor the rollout**

```bash
kubectl rollout status deployment/nginx-deployment \
  -n deployment-lab
```

**Step 9: Inspect rollout history**

```bash
kubectl rollout history deployment/nginx-deployment \
  -n deployment-lab
```

**Step 10: Roll back the update**

```bash
kubectl rollout undo deployment/nginx-deployment \
  -n deployment-lab
```

Verify:

```bash
kubectl rollout status deployment/nginx-deployment \
  -n deployment-lab
```

**Step 11: Inspect the final state**

```bash
kubectl get all -n deployment-lab
```

**Step 12: Clean up**

```bash
kubectl delete namespace deployment-lab
```

# 🗁 Summary

A Deployment is a Kubernetes controller used to manage stateless application workloads.

It manages ReplicaSets, which maintain the required number of Pods.

Important Deployment concepts include:

* Deployment architecture.
* Replica management.
* Labels and selectors.
* RollingUpdate and Recreate strategies.
* Image updates and rollouts.
* Revision history and rollback.
* Pausing and resuming rollouts.
* Resource configuration.
* Health probes.
* Horizontal autoscaling.
* Troubleshooting and operational best practices.

Deployments simplify application lifecycle management by maintaining the desired state and providing controlled application updates.
