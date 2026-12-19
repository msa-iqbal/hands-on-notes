# Canary Deployment Strategy

Canary deployment is a release strategy in which a new application version is gradually introduced to a small subset of production traffic before being made available to all users.

The new version runs alongside the existing stable version. A small percentage of users or requests are routed to the new version while the remaining traffic continues using the stable version.

The new release is monitored using metrics, logs, health checks, and user experience indicators.

If the new version performs well, its traffic allocation is gradually increased. If problems occur, traffic can be redirected to the stable version.

The name comes from the historical practice of using canaries in coal mines to detect dangerous gases before they affected miners.

# 🗁 How Canary Deployment Works

### 🖆 Deployment Lifecycle

A typical canary deployment follows these steps:

1. Deploy the current stable application version.
2. Deploy the new application version alongside it.
3. Route a small percentage of production traffic to the new version.
4. Monitor application health and performance.
5. Compare canary metrics with the stable version.
6. Increase traffic gradually if the results are acceptable.
7. Continue monitoring at each stage.
8. Promote the new version to receive all production traffic.
9. Retire the previous version after successful verification.

### 🖆 Canary Deployment Diagram

```mermaid
flowchart TD
    A[Production Traffic] --> B[Traffic Router]
    B -->|95%| C[Stable Version]
    B -->|5%| D[Canary Version]
    C --> E[Monitoring]
    D --> E
    E --> F{Metrics Acceptable?}
    F -->|Yes| G[Increase Canary Traffic]
    F -->|No| H[Rollback Canary]
    G --> I{100% Canary?}
    I -->|No| E
    I -->|Yes| J[Promote New Version]
```

### 🖆 Initial Deployment

Assume an application currently runs version `1.0.0`.

The new release is version `2.0.0`.

Initially, only 5% of production traffic is sent to the canary.

```text
                  Users
                    |
               Traffic Router
                    |
          +---------+---------+
          |                   |
       95% Traffic         5% Traffic
          |                   |
      Stable v1.0         Canary v2.0
```

### 🖆 Gradual Traffic Increase

If monitoring results are acceptable, increase the canary traffic.

An example progression:

| Stage | Stable Version | Canary Version |
|---|---:|---:|
| Initial | 100% | 0% |
| Stage 1 | 95% | 5% |
| Stage 2 | 90% | 10% |
| Stage 3 | 75% | 25% |
| Stage 4 | 50% | 50% |
| Stage 5 | 25% | 75% |
| Final | 0% | 100% |

These percentages are illustrative. Actual stages should reflect application traffic, risk, capacity, and monitoring confidence.

# 🗁 Canary Deployment Architecture

### 🖆 Main Components

A canary deployment generally requires the following components:

**Stable application**

The currently trusted production version.

**Canary application**

The new version receiving a limited portion of production traffic.

**Traffic router**

Controls traffic distribution between stable and canary versions.

**Monitoring system**

Collects application and infrastructure metrics.

**Deployment controller**

Automates traffic progression, verification, and promotion.

**Rollback mechanism**

Returns traffic to the stable version when deployment conditions are not satisfied.

### 🖆 Architecture Overview

```text
                         Users
                           |
                           v
                    Traffic Router
                           |
                 +---------+---------+
                 |                   |
                 v                   v
           Stable Service      Canary Service
                 |                   |
          +------+------+      +-----+------+
          |             |      |            |
        v1.0          v1.0    v2.0         v2.0
                 |                   |
                 +---------+---------+
                           |
                     Shared Services
                           |
                  Database / Cache / APIs
                           |
                       Monitoring
```

Both application versions may interact with shared services. Database and API compatibility must therefore be considered.

# 🗁 Traffic Splitting

Traffic splitting determines how requests are distributed between stable and canary versions.

### 🖆 Percentage-Based Routing

The most common canary approach distributes requests using percentages.

Example:

```text
Stable: 90%
Canary: 10%
```

If the application receives 10,000 requests, approximately 1,000 requests may be routed to the canary.

The actual number depends on routing behavior and traffic volume.

### 🖆 Header-Based Routing

Traffic can be directed to the canary based on HTTP headers.

Example:

```http
X-Canary: true
```

A routing layer can send requests containing this header to the canary version.

This is useful for internal testing and controlled user groups.

### 🖆 User-Based Routing

A routing system can assign selected users to the canary version.

Examples include:

* Internal employees.
* Beta testers.
* Specific customer accounts.
* A controlled group of users.

User-based routing can provide consistent experiences when the assignment is maintained across requests.

### 🖆 Geographic Routing

A canary may initially be exposed to users in a selected region.

For example:

* Region A: Stable version.
* Region B: Canary version.
* Other regions: Stable version.

This approach can help evaluate regional behavior, network performance, and infrastructure compatibility.

# 🗁 Canary Deployment with Nginx

Nginx can distribute traffic between stable and canary upstream servers.

### 🖆 Upstream Configuration

Assume:

* Stable application runs on port `3001`.
* Canary application runs on port `3002`.

Example:

```nginx
upstream stable_app {
    server 127.0.0.1:3001;
}

upstream canary_app {
    server 127.0.0.1:3002;
}
```

### 🖆 Weighted Traffic Distribution

Nginx upstream weights can distribute traffic according to relative server weights.

```nginx
upstream application {
    server 127.0.0.1:3001 weight=95;
    server 127.0.0.1:3002 weight=5;
}

server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://application;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

The weight values represent relative selection weights. With these two servers, the intended distribution is approximately 95% to stable and 5% to canary under suitable traffic conditions.

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Increase Canary Traffic

To increase the canary share to 20%:

```nginx
upstream application {
    server 127.0.0.1:3001 weight=80;
    server 127.0.0.1:3002 weight=20;
}
```

After validation, reload Nginx.

### 🖆 Roll Back Canary Traffic

If the canary version causes problems, route traffic back to stable.

```nginx
upstream application {
    server 127.0.0.1:3001;
}
```

Validate and reload:

```bash
sudo nginx -t

sudo systemctl reload nginx
```

This is a basic weighted-routing example. Production configurations should also account for session persistence, connection handling, upstream health, and the behavior of the selected load-balancing algorithm.

# 🗁 Canary Deployment with Kubernetes

Kubernetes Deployments manage application replicas, while traffic splitting can be implemented through additional routing infrastructure.

A standard Kubernetes Service does not provide percentage-based traffic splitting between two Deployments simply by selecting Pods.

Common approaches include:

* Service mesh traffic routing.
* Gateway API implementations.
* Ingress controllers with canary capabilities.
* External load balancers.
* Progressive delivery controllers.

### 🖆 Stable Deployment

Example `stable-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: app-stable

spec:
  replicas: 5

  selector:
    matchLabels:
      app: my-app
      version: stable

  template:
    metadata:
      labels:
        app: my-app
        version: stable

    spec:
      containers:
        - name: app
          image: my-app:1.0.0
          ports:
            - containerPort: 3000
```

### 🖆 Canary Deployment

Example `canary-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: app-canary

spec:
  replicas: 1

  selector:
    matchLabels:
      app: my-app
      version: canary

  template:
    metadata:
      labels:
        app: my-app
        version: canary

    spec:
      containers:
        - name: app
          image: my-app:2.0.0
          ports:
            - containerPort: 3000
```

### 🖆 Deploy Both Versions

Apply the stable deployment:

```bash
kubectl apply -f stable-deployment.yaml
```

Apply the canary deployment:

```bash
kubectl apply -f canary-deployment.yaml
```

Check the Deployments:

```bash
kubectl get deployments

kubectl get pods --show-labels
```

At this stage, both versions exist, but traffic splitting still needs to be configured.

### 🖆 Kubernetes Traffic Splitting with a Service Mesh

A service mesh can route a percentage of traffic to each version.

For example, Istio supports weighted routing through VirtualService configuration.

Illustrative configuration:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService

metadata:
  name: my-app

spec:
  hosts:
    - my-app.example.com

  http:
    - route:
        - destination:
            host: my-app
            subset: stable
          weight: 95

        - destination:
            host: my-app
            subset: canary
          weight: 5
```

The corresponding DestinationRule must define the stable and canary subsets using the appropriate Pod labels.

Example:

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule

metadata:
  name: my-app

spec:
  host: my-app

  subsets:
    - name: stable
      labels:
        version: stable

    - name: canary
      labels:
        version: canary
```

These resources require an appropriately configured Istio installation, service discovery, and gateway or sidecar routing setup.

### 🖆 Increase Canary Traffic

Update the VirtualService weights:

```yaml
http:
  - route:
      - destination:
          host: my-app
          subset: stable
        weight: 80

      - destination:
          host: my-app
          subset: canary
        weight: 20
```

Apply the configuration:

```bash
kubectl apply -f virtual-service.yaml
```

### 🖆 Roll Back Canary Traffic

Set stable to 100% and canary to 0%:

```yaml
http:
  - route:
      - destination:
          host: my-app
          subset: stable
        weight: 100

      - destination:
          host: my-app
          subset: canary
        weight: 0
```

Apply the updated routing configuration.

The canary Deployment can remain available for investigation while production traffic is directed to stable.

# 🗁 Canary Deployment with Argo Rollouts

Argo Rollouts is a Kubernetes progressive delivery controller that provides advanced deployment strategies.

It supports:

* Canary deployments.
* Blue-green deployments.
* Automated promotion.
* Analysis templates.
* Traffic management integrations.
* Rollback controls.

### 🖆 Install Argo Rollouts

Install the controller using its documented installation procedure.

The command-line tool can also be installed separately.

Verify the controller:

```bash
kubectl get pods -n argo-rollouts
```

### 🖆 Define a Canary Rollout

Example `rollout.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout

metadata:
  name: my-app

spec:
  replicas: 5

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

  strategy:
    canary:
      steps:
        - setWeight: 20
        - pause:
            duration: 2m

        - setWeight: 50
        - pause:
            duration: 5m

        - setWeight: 100
```

This example describes a progressive rollout with pauses between traffic stages.

Actual percentage-based traffic splitting requires an appropriate traffic-routing integration, such as an ingress controller or service mesh. Without one, Argo Rollouts can use replica-based traffic approximation instead.

### 🖆 Apply the Rollout

```bash
kubectl apply -f rollout.yaml
```

Inspect the rollout:

```bash
kubectl get rollouts

kubectl describe rollout my-app
```

Follow its status:

```bash
kubectl argo rollouts get rollout my-app --watch
```

### 🖆 Promote the Rollout

When a rollout is paused for manual approval:

```bash
kubectl argo rollouts promote my-app
```

### 🖆 Abort the Rollout

If the canary version is unhealthy:

```bash
kubectl argo rollouts abort my-app
```

Inspect the result:

```bash
kubectl get rollouts
```

An aborted rollout returns traffic and rollout state according to the configured strategy and traffic-routing integration. Validate that the stable version is serving requests.

# 🗁 Monitoring Canary Deployments

Monitoring is essential because a canary deployment makes a production release available to real users before full promotion.

The new version should be compared with the stable version throughout the rollout.

### 🖆 Important Metrics

| Metric | Purpose |
|---|---|
| Request success rate | Measures successful requests |
| HTTP 5xx rate | Detects server-side failures |
| Response latency | Measures application responsiveness |
| CPU usage | Detects processing pressure |
| Memory usage | Detects memory consumption |
| Database errors | Detects database-related failures |
| Request volume | Measures traffic distribution |
| Restart count | Detects application instability |

### 🖆 Error Rate Comparison

Suppose the stable version has a 0.2% error rate while the canary version has a 4% error rate.

This difference may indicate a release regression.

Monitoring should compare equivalent traffic, workloads, and time windows where possible.

### 🖆 Latency Comparison

Example:

| Version | Average Response Time |
|---|---:|
| Stable | 120 ms |
| Canary | 350 ms |

A substantial increase in latency may indicate performance degradation.

Average latency alone can hide outliers, so production monitoring should also examine percentiles such as p95 and p99.

### 🖆 Automated Promotion Conditions

A canary can be promoted only when defined conditions are satisfied.

Example conditions:

* Error rate remains below the accepted threshold.
* Latency remains within service objectives.
* No critical health-check failures occur.
* Resource utilization remains acceptable.
* Critical business workflows succeed.

Promotion thresholds should be based on service-level objectives and baseline behavior rather than arbitrary values.

# 🗁 Canary Deployment Challenges

### 🖆 Low Traffic Volume

A small canary percentage may receive too few requests to provide statistically useful evidence.

For example, 1% of 100 requests represents only one request.

A canary period should be long enough and receive enough representative traffic to evaluate meaningful behavior.

### 🖆 User Experience Inconsistency

Users may receive requests from different application versions during a deployment.

This can cause problems when:

* Session formats differ.
* API responses change.
* Frontend and backend versions are incompatible.
* Cached data uses different formats.

Consistent user assignment or backward-compatible APIs can reduce these problems.

### 🖆 Session Persistence

Some applications require users to remain associated with a particular application version.

Session affinity can help, but it must be balanced against load distribution and availability.

Externalized session storage is often a better long-term approach.

### 🖆 Database Compatibility

Both versions may access the same database.

Use backward-compatible migrations and avoid destructive schema changes until the old version is no longer needed.

### 🖆 Monitoring Complexity

A canary requires version-aware observability.

Metrics should distinguish stable and canary traffic so that failures in the new version are not hidden by healthy results from the old version.

### 🖆 Traffic Distribution Accuracy

Weighted routing does not always produce exact request percentages over short periods.

Actual distribution can vary due to:

* Low traffic volume.
* Long-lived connections.
* Session affinity.
* Routing algorithms.
* Uneven request rates.

Validate observed traffic distribution instead of assuming configured weights guarantee exact percentages.

# 🗁 Canary Deployment Best Practices

### 🖆 Start with a Small Traffic Percentage

Expose the new version to a limited portion of traffic initially.

Increase exposure only after the current stage passes verification.

### 🖆 Use Representative Traffic

The canary should receive realistic production workloads.

A small but unrepresentative test group may not expose important production problems.

### 🖆 Define Promotion and Rollback Criteria

Document measurable conditions before beginning the rollout.

For example:

* Error rate exceeds the defined threshold.
* p95 latency increases beyond the accepted limit.
* Critical requests fail.
* Application health checks fail.

### 🖆 Automate Traffic Progression

Use progressive delivery tools to control rollout stages and evaluate metrics consistently.

### 🖆 Monitor Stable and Canary Separately

Use version labels, deployment identifiers, or other telemetry attributes to distinguish both versions.

### 🖆 Preserve Backward Compatibility

Ensure application versions can coexist safely during the rollout.

### 🖆 Test Rollback Procedures

Practice returning traffic to stable before relying on the process in production.

### 🖆 Use Gradual Promotion

Avoid moving from a very small canary directly to full production traffic without sufficient evidence.

### 🖆 Maintain an Observation Period

Allow enough time at each stage to observe relevant traffic patterns, background jobs, scheduled tasks, and delayed failures.

# 🗁 Canary vs Blue-Green vs Rolling Deployment

| Characteristic | Canary | Blue-Green | Rolling |
|---|---|---|---|
| Main approach | Gradual traffic exposure | Switch between environments | Replace instances in batches |
| Traffic control | Percentage or user-based | Environment-level switch | Instance availability |
| Old and new versions coexist | Yes | Yes | Yes |
| Production testing | Small real-user exposure | Test inactive environment first | New instances receive traffic as they become ready |
| Rollback | Redirect traffic to stable | Switch environment | Roll back deployment |
| Resource requirements | Depends on canary capacity | Usually higher | Depends on surge capacity |
| Monitoring complexity | High | Moderate to high | Moderate |
| Main advantage | Early production feedback | Fast environment switch | Gradual replacement |

Canary deployment is especially useful when teams want to validate a release under real production traffic before exposing it to everyone.

# 🗁 Practical Exercises

### 🖆 Exercise: Canary Deployment with Nginx

1. Create stable application version `1.0.0`.
2. Create canary application version `2.0.0`.
3. Run both versions on separate ports.
4. Configure Nginx with 95% stable and 5% canary weights.
5. Send requests to the application.
6. Verify which version receives each request.
7. Increase canary traffic to 20%.
8. Monitor response times and errors.
9. Configure rollback to stable.

### 🖆 Exercise: Kubernetes Canary Deployment

1. Create a Kubernetes cluster.
2. Deploy stable application version `1.0.0`.
3. Deploy canary application version `2.0.0`.
4. Configure traffic routing using a supported ingress or service mesh.
5. Start with 5% canary traffic.
6. Inspect application metrics.
7. Increase canary traffic to 25%.
8. Promote the canary to 100%.
9. Practice rollback.

### 🖆 Exercise: Automated Canary Analysis

1. Install a progressive delivery controller.
2. Create a canary rollout.
3. Define traffic progression stages.
4. Configure metrics collection.
5. Define an acceptable error-rate threshold.
6. Simulate an unhealthy canary release.
7. Verify that promotion is blocked or the rollout is aborted.
8. Restore a healthy release.
9. Document the results.

# 🗁 Key Takeaways

* Canary deployment gradually introduces a new version to production traffic.
* A small percentage of users or requests receives the new version initially.
* The stable version continues serving the remaining traffic.
* Traffic increases as monitoring results demonstrate acceptable behavior.
* Nginx, service meshes, and progressive delivery controllers can implement canary routing.
* Kubernetes requires additional traffic-routing infrastructure for percentage-based canary deployments.
* Argo Rollouts provides progressive delivery capabilities for Kubernetes.
* Version-aware monitoring is essential.
* Database, session, and API compatibility must be maintained.
* Automated promotion and rollback reduce operational risk.
* Canary deployment is valuable when production feedback is needed before a full release.
