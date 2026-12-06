# Liveness Checks

Liveness checks determine whether an application is still functioning and capable of making progress.

An application process can remain running while becoming unresponsive because of deadlocks, blocked event loops, internal resource exhaustion, or unrecoverable application failures.

A liveness check helps an orchestration platform detect these conditions and restart the affected container when appropriate.

Liveness checks are particularly important in containerized applications, Kubernetes environments, microservices, and automated deployment systems.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What liveness checks are.
* Why liveness checks matter.
* The difference between liveness and readiness.
* How liveness endpoints work.
* How to implement liveness checks in Node.js.
* How Kubernetes liveness probes operate.
* HTTP, TCP, exec, and gRPC probe mechanisms.
* How liveness failures trigger container restarts.
* How to monitor liveness failures.
* Common liveness problems and troubleshooting techniques.
* Production liveness-check best practices.

# 🗁 Understanding Liveness

### 🖆 What Is a Liveness Check?

A liveness check is a test that determines whether an application is functioning well enough to continue running.

It helps identify situations where an application process is running but has become unable to make progress.

Examples include:

* Application deadlocks.
* Permanently blocked event loops.
* Internal application failures.
* Unrecoverable initialization states.
* Stuck worker processes.
* Certain internal resource exhaustion conditions.

When a liveness check repeatedly fails, Kubernetes can restart the affected container.

### 🖆 Why Liveness Checks Matter

Without liveness checks, an application can remain stuck indefinitely while its process continues running.

Liveness checks help:

* Detect unresponsive applications.
* Recover from certain application failures.
* Restart stuck containers automatically.
* Improve service reliability.
* Reduce manual intervention.
* Support self-healing infrastructure.
* Maintain application availability.

### 🖆 Example Scenario

Consider a Node.js application:

```text
Application Process
       |
       v
Event Loop
       |
       v
HTTP Server
       |
       v
Request Processing
```

Suppose a synchronous operation blocks the event loop.

The process remains active, but it cannot respond to incoming HTTP requests.

A liveness probe detects that the application is no longer responding and Kubernetes can restart the container.

# 🗁 Liveness vs Readiness

### 🖆 Key Differences

Liveness and readiness answer different operational questions.

| Feature | Liveness | Readiness |
|---|---|---|
| Main question | Is the application still functioning? | Can the application receive traffic? |
| Primary purpose | Detect unrecoverable application failures | Control traffic eligibility |
| Failure action | Can trigger a container restart | Marks the container not ready |
| Dependency failure | Usually should not fail solely because an external dependency is unavailable | Can fail when an essential dependency prevents serving requests |
| Main concern | Application recovery | Application availability |

### 🖆 Example: Database Unavailable

Suppose an application loses its database connection.

```text
Application Process: Running
Database: Unavailable
Liveness: Successful
Readiness: Failed
```

The application is still functioning, but it cannot serve requests that require the database.

Restarting the application repeatedly may not solve the database outage.

Therefore, readiness should fail while liveness can remain successful.

### 🖆 Example: Application Deadlock

Suppose the application's event loop becomes permanently blocked.

```text
Application Process: Running
Event Loop: Blocked
Liveness: Failed
Readiness: Failed
```

The application cannot process requests or make progress.

A container restart may be an appropriate recovery action.

### 🖆 Combined Health Architecture

```mermaid id="m4z8vp"
flowchart TD
    A[Application Running] --> B[Liveness Probe]
    A --> C[Readiness Probe]

    B --> D{Application Making Progress?}
    D -->|Yes| E[Continue Running]
    D -->|No| F[Restart Container]

    C --> G{Can Serve Requests?}
    G -->|Yes| H[Receive Traffic]
    G -->|No| I[Remove from Service Traffic]
```

# 🗁 Liveness Endpoints

### 🖆 What Is a Liveness Endpoint?

A liveness endpoint is an application route that reports whether the application is functioning.

Common endpoint names include:

```text
/health/live
/liveness
/livez
```

A successful liveness check usually returns HTTP 200.

A failed liveness check returns a non-successful HTTP status or fails to respond within the configured timeout.

### 🖆 Successful Response

Request:

```http
GET /health/live HTTP/1.1
Host: localhost:3000
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "status": "alive"
}
```

### 🖆 Failed Response

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

```json
{
  "status": "unhealthy"
}
```

The response should not reveal internal stack traces, credentials, or sensitive infrastructure details.

### 🖆 Liveness Endpoint Design

A good liveness endpoint should:

* Execute quickly.
* Avoid expensive operations.
* Avoid depending on external services unnecessarily.
* Detect application conditions that prevent progress.
* Return consistent HTTP status codes.
* Have predictable behavior.
* Avoid exposing sensitive information.

A liveness endpoint should not simply perform a complete dependency check.

If a database becomes temporarily unavailable, restarting every application instance could make the outage worse.

# 🗁 Implementing Liveness in Node.js

### 🖆 Basic Liveness Endpoint

Example using Express:

```javascript
import express from "express";

const app = express();

app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive"
  });
});

app.listen(3000, () => {
  console.log("Application listening on port 3000");
});
```

Test the endpoint:

```bash
curl -i http://localhost:3000/health/live
```

Expected response:

```json
{
  "status": "alive"
}
```

This basic implementation verifies that the HTTP server can respond.

However, it does not necessarily detect every internal application failure.

### 🖆 Application State-Based Liveness

An application can track internal states that indicate whether it can continue operating.

Example:

```javascript
import express from "express";

const app = express();

let applicationHealthy = true;

app.get("/health/live", (req, res) => {
  if (!applicationHealthy) {
    return res.status(500).json({
      status: "unhealthy"
    });
  }

  return res.status(200).json({
    status: "alive"
  });
});

app.listen(3000);
```

The application can update its internal state when it detects an unrecoverable failure.

Use this approach carefully. A liveness condition should represent a failure that a restart can reasonably fix.

### 🖆 Event Loop Monitoring

Node.js applications can monitor event-loop delay.

Example:

```javascript
import {
  monitorEventLoopDelay
} from "node:perf_hooks";

const histogram = monitorEventLoopDelay({
  resolution: 20
});

histogram.enable();

function isEventLoopResponsive() {
  const delayMs =
    histogram.mean / 1e6;

  return delayMs < 1000;
}
```

This example checks the average event-loop delay against a threshold.

A production implementation should account for measurement windows, startup behavior, transient load, and the application's actual latency requirements.

Event-loop delay is often better exposed as a metric or diagnostic signal rather than used as the only liveness condition.

# 🗁 Kubernetes Liveness Probes

### 🖆 What Is a Kubernetes Liveness Probe?

A Kubernetes liveness probe periodically checks whether a container is functioning.

If the probe repeatedly fails according to its configured failure threshold, Kubernetes restarts the container.

Liveness probes are configured inside the container specification.

### 🖆 HTTP Liveness Probe

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: web-application

spec:
  containers:
    - name: app
      image: my-web-app:1.0.0

      ports:
        - containerPort: 3000

      livenessProbe:
        httpGet:
          path: /health/live
          port: 3000
          scheme: HTTP

        initialDelaySeconds: 10
        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3
```

Kubernetes sends an HTTP request to the configured endpoint.

If the probe fails repeatedly, Kubernetes restarts the container.

### 🖆 Liveness Probe Configuration

| Field | Purpose |
|---|---|
| `httpGet` | Configures an HTTP probe |
| `path` | Liveness endpoint |
| `port` | Application port |
| `scheme` | HTTP or HTTPS |
| `initialDelaySeconds` | Delay before probing begins |
| `periodSeconds` | Interval between probes |
| `timeoutSeconds` | Maximum time allowed for a probe |
| `failureThreshold` | Consecutive failures required before action |
| `successThreshold` | Consecutive successes required to recover |

### 🖆 TCP Liveness Probe

A TCP probe checks whether a connection can be established to a specified port.

Example:

```yaml
livenessProbe:
  tcpSocket:
    port: 3000

  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

This can detect whether an application is accepting TCP connections.

However, a successful TCP connection does not necessarily mean the application is processing requests correctly.

### 🖆 Exec Liveness Probe

Kubernetes can execute a command inside the container to evaluate its health.

Example:

```yaml
livenessProbe:
  exec:
    command:
      - sh
      - -c
      - "test -f /tmp/application-alive"

  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

The command must exit with status code zero for the probe to succeed.

This approach is useful when an application exposes its internal health through a local command or state file.

### 🖆 gRPC Liveness Probe

Kubernetes supports gRPC liveness probes for applications implementing the standard gRPC health-checking protocol.

Example:

```yaml
livenessProbe:
  grpc:
    port: 50051
    service: application

  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

The application must implement the required gRPC health-checking service.

# 🗁 Startup Probes and Liveness

### 🖆 Why Startup Probes Matter

Some applications require substantial time to initialize.

If liveness checks begin too early, Kubernetes may restart an application before it has a chance to finish starting.

Startup probes protect slow-starting applications.

When a startup probe is configured, Kubernetes does not begin executing liveness and readiness probes until the startup probe succeeds.

### 🖆 Startup and Liveness Example

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: slow-starting-app

spec:
  containers:
    - name: app
      image: my-web-app:1.0.0

      startupProbe:
        httpGet:
          path: /health/live
          port: 3000

        periodSeconds: 10
        failureThreshold: 30

      livenessProbe:
        httpGet:
          path: /health/live
          port: 3000

        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3

      readinessProbe:
        httpGet:
          path: /health/ready
          port: 3000

        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 3
```

The startup probe allows the application approximately five minutes of probe-failure budget before Kubernetes considers startup unsuccessful.

Actual timing depends on probe scheduling and execution.

### 🖆 Probe Execution Sequence

```mermaid id="n3e4vw"
flowchart TD
    A[Container Starts] --> B[Startup Probe]
    B --> C{Startup Successful?}
    C -->|No| D[Continue Startup Checks]
    D --> E{Failure Threshold Reached?}
    E -->|No| B
    E -->|Yes| F[Restart Container]
    C -->|Yes| G[Enable Liveness Probe]
    G --> H[Enable Readiness Probe]
    H --> I[Normal Probe Operation]
```

# 🗁 Liveness Failure and Container Restart

### 🖆 What Happens When Liveness Fails?

When a liveness probe fails repeatedly:

1. Kubernetes records the probe failure.
2. The configured failure threshold is evaluated.
3. Kubernetes identifies the container as unhealthy.
4. The container is terminated.
5. The container is restarted according to its restart policy.

The restart policy controls whether Kubernetes restarts terminated containers.

For workloads such as Deployments, the pod normally uses the `Always` restart policy.

### 🖆 Restart Behavior

A simplified example:

```text
Container Starts
      |
      v
Liveness Checks
      |
      v
Probe Fails
      |
      v
Failure Threshold Reached
      |
      v
Container Restarted
      |
      v
Application Initializes Again
      |
      v
Liveness Checks Resume
```

### 🖆 Inspect Container Restarts

List pods:

```bash
kubectl get pods
```

Example:

```text
NAME              READY   STATUS    RESTARTS
web-application   1/1     Running   3
```

Inspect a pod:

```bash
kubectl describe pod web-application
```

Inspect previous container logs:

```bash
kubectl logs web-application --previous
```

The `--previous` option is particularly useful when a container has restarted and the previous instance's logs are still available.

### 🖆 Inspect Events

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

Events may contain information about failed liveness probes and container restarts.

# 🗁 Monitoring Liveness with Prometheus

### 🖆 Application Liveness Metrics

Applications can expose an internal liveness metric.

Example:

```text
application_liveness 1
```

Where:

```text
1 = Application responsive
0 = Application unresponsive
```

This metric can provide additional monitoring information, although Kubernetes probe results should remain the primary mechanism for container restart decisions.

### 🖆 Prometheus Alert Example

```yaml
groups:
  - name: application-liveness
    rules:
      - alert: ApplicationLivenessFailure
        expr: application_liveness == 0
        for: 1m

        labels:
          severity: critical

        annotations:
          summary: Application liveness failure
          description: "Application {{ $labels.instance }} is reporting a liveness failure."
```

### 🖆 Kubernetes Restart Monitoring

With kube-state-metrics, Prometheus can monitor container restart counts.

Example:

```promql
increase(
  kube_pod_container_status_restarts_total{
    namespace="production"
  }[15m]
)
```

This identifies containers that restarted during the previous 15 minutes.

Alert example:

```promql
increase(
  kube_pod_container_status_restarts_total{
    namespace="production"
  }[15m]
) > 3
```

This detects containers that have restarted more than three times during the selected window.

The expression can be combined with labels and ownership information to identify affected workloads.

# 🗁 Liveness Troubleshooting

### 🖆 Container Keeps Restarting

Possible causes:

* Liveness endpoint returns an unsuccessful status.
* Probe timeout is too short.
* Application startup is slow.
* Application is deadlocked.
* Container is experiencing resource exhaustion.
* Probe configuration points to the wrong port.
* Health endpoint is blocked by application middleware.

Investigation:

```bash
kubectl describe pod <pod-name>
```

Check current logs:

```bash
kubectl logs <pod-name>
```

Check previous logs:

```bash
kubectl logs <pod-name> --previous
```

Inspect the probe configuration:

```bash
kubectl get pod <pod-name> -o yaml
```

### 🖆 Liveness Probe Timeout

A timeout occurs when the probe does not complete within the configured duration.

Possible causes:

* Application overload.
* CPU throttling.
* Blocked event loop.
* Slow health endpoint.
* Excessive synchronous operations.
* Network or runtime problems.

Possible improvements:

* Optimize the liveness endpoint.
* Review the timeout.
* Investigate resource limits.
* Avoid expensive dependency checks.
* Analyze application responsiveness.

### 🖆 False Liveness Failures

False liveness failures occur when a functioning application is restarted because the probe incorrectly reports it as unhealthy.

Possible causes:

* Probe interval is too aggressive.
* Timeout is too short.
* Startup grace period is insufficient.
* Temporary resource contention.
* Unstable health-check logic.

Use appropriate thresholds and test probes under realistic resource pressure.

### 🖆 Application Restarts During Database Outage

A common design mistake is making liveness depend directly on database availability.

For example:

```text
Liveness Check
      |
      v
Database Query
      |
      v
Database Unavailable
      |
      v
Liveness Failure
      |
      v
Container Restart
```

If every application instance restarts because the database is temporarily unavailable, recovery can become more difficult.

A better design is:

```text
Liveness:
Application can continue running

Readiness:
Application can serve database-dependent requests
```

This separates application recovery from traffic eligibility.

# 🗁 Liveness Best Practices

### 🖆 Keep Liveness Checks Lightweight

Liveness checks should be fast and inexpensive.

Avoid:

* Complex database queries.
* External API requests.
* Large file operations.
* Expensive business transactions.
* Unbounded network calls.

A liveness endpoint should primarily evaluate the application's ability to make progress.

### 🖆 Do Not Depend on External Services Unnecessarily

A temporary database, Redis, or message broker outage does not automatically mean the application process is unrecoverable.

Use readiness checks for dependency availability when it affects the ability to serve requests.

### 🖆 Configure Appropriate Thresholds

Consider:

* Application response time.
* Expected resource utilization.
* Startup duration.
* Probe execution time.
* Failure recovery requirements.

Aggressive thresholds can cause unnecessary restarts.

### 🖆 Use Startup Probes for Slow Applications

A startup probe protects applications that require substantial initialization time.

It prevents liveness and readiness checks from interfering with the startup process before the application has initialized.

### 🖆 Monitor Restart Frequency

Repeated container restarts can indicate:

* Application defects.
* Resource constraints.
* Incorrect probe configuration.
* Dependency problems.
* Runtime failures.

Monitor restart frequency and investigate recurring patterns.

### 🖆 Test Failure Recovery

Test liveness behavior under:

* Application deadlocks.
* Blocked event loops.
* High CPU utilization.
* Memory pressure.
* Slow startup.
* Temporary dependency outages.

The goal is to confirm that liveness checks restart genuinely unrecoverable applications without introducing unnecessary instability.

# 🗁 Practical Liveness Project

### 🖆 Project Objective

Deploy a Node.js application to Kubernetes with:

* An HTTP liveness endpoint.
* A readiness endpoint.
* A startup probe.
* A liveness probe.
* Automatic container recovery.

### 🖆 Create the Application

Create `server.js`:

```javascript
import express from "express";

const app = express();

let initialized = false;
let applicationAlive = true;

app.get("/health/live", (req, res) => {
  if (!applicationAlive) {
    return res.status(500).json({
      status: "unhealthy"
    });
  }

  res.status(200).json({
    status: "alive"
  });
});

app.get("/health/ready", (req, res) => {
  if (!initialized) {
    return res.status(503).json({
      status: "not_ready"
    });
  }

  res.status(200).json({
    status: "ready"
  });
});

app.get("/admin/simulate-failure", (req, res) => {
  applicationAlive = false;

  res.status(200).json({
    message: "Liveness failure simulated"
  });
});

app.listen(3000, () => {
  console.log("Application listening on port 3000");

  setTimeout(() => {
    initialized = true;
    console.log("Application initialized");
  }, 5000);
});
```

The failure simulation endpoint is for a controlled test environment only. A production application should not expose an unauthenticated endpoint that can deliberately disable application health.

### 🖆 Create Kubernetes Deployment

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: liveness-app

spec:
  replicas: 1

  selector:
    matchLabels:
      app: liveness-app

  template:
    metadata:
      labels:
        app: liveness-app

    spec:
      containers:
        - name: app
          image: liveness-app:1.0.0

          ports:
            - containerPort: 3000

          startupProbe:
            httpGet:
              path: /health/live
              port: 3000

            periodSeconds: 5
            failureThreshold: 12

          livenessProbe:
            httpGet:
              path: /health/live
              port: 3000

            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000

            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
```

### 🖆 Deploy the Application

```bash
kubectl apply -f deployment.yaml
```

Check the deployment:

```bash
kubectl get deployment liveness-app
```

Check the pod:

```bash
kubectl get pods
```

### 🖆 Simulate a Liveness Failure

Forward the application port:

```bash
kubectl port-forward \
  deployment/liveness-app \
  3000:3000
```

In another terminal, simulate failure:

```bash
curl http://localhost:3000/admin/simulate-failure
```

Observe the pod:

```bash
kubectl get pods -w
```

After the configured liveness failure threshold is reached, Kubernetes should restart the container.

Inspect the restart count:

```bash
kubectl get pods
```

Inspect previous logs:

```bash
kubectl logs <pod-name> --previous
```

### 🖆 Expected Result

The completed project should demonstrate:

* The application starts successfully.
* The startup probe allows initialization.
* Readiness determines traffic eligibility.
* Liveness detects the simulated failure.
* Kubernetes restarts the unhealthy container.
* The restarted application initializes again.

# 🗁 Key Takeaways

* Liveness checks determine whether an application can continue operating.
* A running process can still be unresponsive.
* Kubernetes liveness probe failures can trigger container restarts.
* Readiness controls traffic eligibility, not container recovery.
* Liveness should not fail merely because an external dependency is temporarily unavailable.
* Kubernetes supports HTTP, TCP, exec, and gRPC liveness probes.
* Startup probes protect applications with slow initialization.
* Probe timeouts and failure thresholds should reflect application behavior.
* Frequent restarts should be investigated rather than treated as normal.
* Liveness endpoints should be lightweight and predictable.

# 🗁 Further Learning

* [Kubernetes Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
* [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
* [Kubernetes Container Restart Policy](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#restart-policy)
* [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)
* [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
