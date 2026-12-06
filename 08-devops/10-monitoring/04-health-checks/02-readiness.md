# Readiness Checks

Readiness checks determine whether an application is prepared to receive traffic or perform its intended work.

An application can be running without being ready. For example, a web server may have started successfully while its database connection pool is still initializing, required configuration is loading, or essential dependencies are unavailable.

Readiness checks help infrastructure platforms and load balancers distinguish between applications that are running and applications that can safely serve requests.

They are particularly important in Kubernetes deployments, rolling updates, autoscaling environments, and distributed applications.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What readiness checks are.
* Why application readiness matters.
* The difference between readiness and liveness.
* How readiness endpoints work.
* How to implement readiness checks in Node.js.
* How Kubernetes readiness probes operate.
* How readiness checks integrate with load balancers.
* How to monitor readiness with Prometheus.
* How readiness affects deployment strategies.
* Common readiness failures and best practices.

# 🗁 Understanding Readiness

### 🖆 What Is Readiness?

Readiness describes whether an application is currently capable of accepting and processing requests.

A readiness check evaluates the conditions required for an application to serve traffic correctly.

Typical readiness requirements include:

* Application initialization completed.
* Configuration successfully loaded.
* Database connection established.
* Required cache available.
* Essential dependencies reachable.
* Application routing initialized.
* Required background components operational.

A readiness check should reflect the application's actual ability to perform its intended role.

### 🖆 Why Readiness Checks Matter

Without readiness checks, infrastructure systems may send requests to instances that have started but are not yet operational.

Readiness checks help:

* Prevent traffic from reaching initializing applications.
* Remove temporarily unavailable instances from service.
* Support rolling deployments.
* Coordinate service startup.
* Improve load balancing.
* Reduce failed requests during deployments.
* Manage temporary dependency failures.
* Support reliable application scaling.

### 🖆 Example Scenario

Consider a web application that requires a PostgreSQL database.

```text
Application Startup
       |
       v
Load Configuration
       |
       v
Initialize Database Pool
       |
       v
Run Application Initialization
       |
       v
Readiness Check
       |
       v
Ready to Receive Traffic
```

The application process may start before the database connection pool is available.

A readiness check prevents the application from receiving normal traffic until its required initialization is complete.

# 🗁 Readiness and Liveness

### 🖆 Readiness vs Liveness

Readiness and liveness are different health-management mechanisms.

| Feature | Readiness | Liveness |
|---|---|---|
| Main purpose | Determines whether traffic should be accepted | Determines whether the application needs restarting |
| Failure behavior | Removes the instance from ready endpoints | Can trigger a container restart |
| Startup behavior | Waits until the application can serve requests | Detects an application that cannot continue operating |
| Temporary dependency failure | May become not ready | Usually should not fail solely because of an external dependency |
| Primary concern | Traffic eligibility | Process recovery |

### 🖆 Readiness Failure

When readiness fails, the application is considered temporarily unavailable for traffic.

The process can continue running.

For example:

```text
Application: Running
Database: Unavailable
Readiness: Failed
Liveness: Successful
```

The application is alive but cannot safely serve requests requiring the database.

### 🖆 Liveness Failure

When liveness fails, the application may be stuck or unable to recover through normal operation.

For example:

```text
Application: Running
Event Loop: Permanently Blocked
Readiness: Failed
Liveness: Failed
```

An orchestrator can restart the container to recover the service.

### 🖆 Combined Behavior

```mermaid id="b4n6w1"
flowchart TD
    A[Application Starts] --> B[Initialization]
    B --> C{Application Ready?}
    C -->|No| D[Not Ready]
    D --> E[Exclude from Traffic]
    D --> F{Application Alive?}
    F -->|Yes| C
    F -->|No| G[Restart Application]
    C -->|Yes| H[Receive Traffic]
    H --> I{Application Alive?}
    I -->|Yes| H
    I -->|No| G
```

Readiness controls traffic eligibility, while liveness controls recovery from certain application failures.

# 🗁 Readiness Endpoints

### 🖆 What Is a Readiness Endpoint?

A readiness endpoint is an HTTP route that reports whether an application is ready to receive traffic.

Common endpoint names include:

```text
/ready
/health/ready
/readyz
```

A successful readiness check commonly returns HTTP 200.

An unsuccessful readiness check commonly returns HTTP 503.

### 🖆 Example Successful Response

Request:

```http
GET /health/ready HTTP/1.1
Host: localhost:3000
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "status": "ready"
}
```

### 🖆 Example Failed Response

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json
```

```json
{
  "status": "not_ready",
  "reason": "database_unavailable"
}
```

The response should provide enough information for the monitoring system to determine readiness without exposing sensitive implementation details.

# 🗁 Implementing Readiness in Node.js

### 🖆 Basic Readiness Implementation

Example using Express:

```javascript
import express from "express";

const app = express();

let applicationReady = false;

app.get("/health/ready", (req, res) => {
  if (!applicationReady) {
    return res.status(503).json({
      status: "not_ready"
    });
  }

  return res.status(200).json({
    status: "ready"
  });
});

async function initializeApplication() {
  // Load configuration.
  // Initialize dependencies.
  // Connect to required services.

  applicationReady = true;
}

app.listen(3000, async () => {
  try {
    await initializeApplication();
    console.log("Application is ready");
  } catch (error) {
    console.error("Application initialization failed", error);
    process.exit(1);
  }
});
```

This example uses a readiness flag that changes after initialization.

In a production implementation, readiness should be derived from actual application and dependency state.

### 🖆 Database Readiness

Suppose an application requires PostgreSQL.

Example using `pg`:

```javascript
import express from "express";
import pg from "pg";

const app = express();

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  connectionTimeoutMillis: 2000
});

app.get("/health/ready", async (req, res) => {
  try {
    await pool.query("SELECT 1");

    return res.status(200).json({
      status: "ready"
    });
  } catch {
    return res.status(503).json({
      status: "not_ready",
      reason: "database_unavailable"
    });
  }
});

app.listen(3000, () => {
  console.log("Application listening on port 3000");
});
```

This implementation performs a lightweight database query.

A production implementation should also consider:

* Connection pool exhaustion.
* Query timeouts.
* Dependency connection limits.
* Whether database availability is essential for every request.
* The additional load created by frequent readiness checks.

### 🖆 Readiness with Multiple Dependencies

Some applications depend on several services.

Example:

```javascript
async function checkReadiness() {
  const checks = await Promise.allSettled([
    database.query("SELECT 1"),
    redis.ping(),
    messageBroker.checkConnection()
  ]);

  return checks.every(
    result => result.status === "fulfilled"
  );
}
```

The readiness endpoint can use the result:

```javascript
app.get("/health/ready", async (req, res) => {
  const ready = await checkReadiness();

  if (!ready) {
    return res.status(503).json({
      status: "not_ready"
    });
  }

  return res.status(200).json({
    status: "ready"
  });
});
```

This is a simplified example. Each dependency check should have a bounded timeout and appropriate error handling.

Not every dependency must necessarily be required for readiness. Optional services should not automatically make the entire application unavailable.

# 🗁 Kubernetes Readiness Probes

### 🖆 What Is a Kubernetes Readiness Probe?

A Kubernetes readiness probe determines whether a container is ready to receive traffic.

Kubernetes periodically executes the configured probe.

When the probe succeeds, the container can be considered ready.

When the probe fails beyond its configured failure threshold, Kubernetes marks the container as not ready.

The container is not restarted solely because its readiness probe fails.

### 🖆 HTTP Readiness Probe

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

      readinessProbe:
        httpGet:
          path: /health/ready
          port: 3000
          scheme: HTTP

        initialDelaySeconds: 5
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 3
        successThreshold: 1
```

### 🖆 Readiness Probe Configuration

| Field | Purpose |
|---|---|
| `httpGet` | Configures an HTTP probe |
| `path` | Readiness endpoint |
| `port` | Application port |
| `scheme` | HTTP or HTTPS |
| `initialDelaySeconds` | Initial delay before probing |
| `periodSeconds` | Interval between probes |
| `timeoutSeconds` | Maximum time allowed for a probe |
| `failureThreshold` | Consecutive failures before marking not ready |
| `successThreshold` | Consecutive successes required to recover |

### 🖆 TCP Readiness Probe

A TCP probe verifies that a connection can be established to the specified port.

```yaml
readinessProbe:
  tcpSocket:
    port: 3000
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

TCP readiness checks are useful when an application exposes a service without a suitable HTTP health endpoint.

However, a successful TCP connection does not prove that the application can process requests correctly.

### 🖆 Exec Readiness Probe

Kubernetes can execute a command inside the container.

```yaml
readinessProbe:
  exec:
    command:
      - sh
      - -c
      - "test -f /tmp/application-ready"
  periodSeconds: 5
  failureThreshold: 3
```

The command must exit with status code zero for the probe to succeed.

This approach is useful when application readiness can be represented by a local state file or command.

### 🖆 gRPC Readiness Probe

Kubernetes supports gRPC probes for compatible applications.

```yaml
readinessProbe:
  grpc:
    port: 50051
    service: application
  periodSeconds: 10
  timeoutSeconds: 2
```

The application must implement the standard gRPC health-checking protocol.

### 🖆 Inspecting Pod Readiness

List pods:

```bash
kubectl get pods
```

Example:

```text
NAME              READY   STATUS    RESTARTS
web-application   1/1     Running   0
```

A pod can be running but not ready.

Example:

```text
NAME              READY   STATUS    RESTARTS
web-application   0/1     Running   0
```

Inspect the pod:

```bash
kubectl describe pod web-application
```

Check readiness-related events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

# 🗁 Readiness and Kubernetes Services

### 🖆 How Services Use Readiness

Kubernetes Services use ready endpoints when directing traffic to pods.

A pod that is not ready is normally excluded from the Service's ready backend endpoints.

Example architecture:

```text
                 Kubernetes Service
                         |
             +-----------+-----------+
             |           |           |
           Pod-01      Pod-02      Pod-03
            Ready     Not Ready     Ready
             |                       |
             +-----------+-----------+
                         |
                    Application
```

Pod-02 remains running but does not receive normal Service traffic while it is not ready.

### 🖆 Endpoint Slices

Kubernetes represents Service backends through EndpointSlice resources.

Inspect them:

```bash
kubectl get endpointslices
```

Inspect a particular Service:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-service \
  -o yaml
```

The endpoint readiness information helps determine which backends are eligible for normal traffic.

### 🖆 Service Configuration Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: web-service

spec:
  selector:
    app: web-application

  ports:
    - port: 80
      targetPort: 3000

  type: ClusterIP
```

The Service selects matching pods, while readiness determines which endpoints are normally eligible to receive traffic.

# 🗁 Readiness During Deployments

### 🖆 Rolling Deployment

During a rolling deployment, Kubernetes gradually replaces old application pods with new ones.

Readiness probes prevent newly created pods from receiving traffic before they are ready.

Example:

```text
Deployment Starts
       |
       v
Create New Pod
       |
       v
Wait for Readiness
       |
       v
New Pod Becomes Ready
       |
       v
Route Traffic to New Pod
       |
       v
Continue Replacing Old Pods
```

### 🖆 Deployment Configuration

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-application

spec:
  replicas: 3

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: web-application

  template:
    metadata:
      labels:
        app: web-application

    spec:
      containers:
        - name: app
          image: my-web-app:2.0.0

          ports:
            - containerPort: 3000

          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000

            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
```

`maxUnavailable: 0` prevents the Deployment controller from intentionally reducing the number of available replicas during the rollout below the desired availability, subject to the Deployment's other constraints.

### 🖆 Readiness and Deployment Stability

A readiness probe helps Kubernetes avoid sending traffic to an application that has not completed startup.

However, readiness alone does not guarantee zero downtime.

Reliable deployments also require:

* Sufficient replica capacity.
* Correct rolling-update settings.
* Graceful shutdown.
* Appropriate termination grace periods.
* Backward-compatible database migrations.
* Correct application startup behavior.
* Proper load-balancer integration.

# 🗁 Readiness Monitoring with Prometheus

### 🖆 Application Readiness Metrics

Applications can expose readiness as a Prometheus metric.

Example:

```text
application_ready 1
```

Where:

```text
1 = Ready
0 = Not Ready
```

The application can expose this metric through its `/metrics` endpoint.

### 🖆 Prometheus Alert

Example:

```yaml
groups:
  - name: application-readiness
    rules:
      - alert: ApplicationNotReady
        expr: application_ready == 0
        for: 2m

        labels:
          severity: warning

        annotations:
          summary: Application is not ready
          description: "Application {{ $labels.instance }} has remained not ready."
```

### 🖆 Monitor Readiness Duration

A readiness metric can help track how long an application remains unavailable.

Example:

```promql
min_over_time(application_ready[5m])
```

If the result is zero, the application was not ready at least once during the selected window.

For continuous unavailability, use:

```promql
max_over_time(application_ready[5m]) == 0
```

This indicates that the metric remained zero throughout the observed samples in the five-minute window.

### 🖆 Kubernetes Pod Readiness Metrics

When kube-state-metrics is installed, Prometheus can collect pod readiness information.

Example:

```promql
kube_pod_status_ready{
  condition="false",
  namespace="production"
}
```

This helps identify pods that are currently not ready in the production namespace.

To identify not-ready pods:

```promql
kube_pod_status_ready{
  condition="false",
  namespace="production"
} == 1
```

The exact metric labels and availability depend on the kube-state-metrics version and configuration.

# 🗁 Readiness Troubleshooting

### 🖆 Pod Running but Not Ready

Possible causes:

* Readiness endpoint returns HTTP 503.
* Application initialization is incomplete.
* Database is unavailable.
* Incorrect probe path.
* Incorrect container port.
* Probe timeout is too short.
* Application is overloaded.

Investigation:

```bash
kubectl describe pod web-application
```

Inspect application logs:

```bash
kubectl logs web-application
```

Test the endpoint from inside the container:

```bash
kubectl exec web-application -- \
  wget -qO- http://127.0.0.1:3000/health/ready
```

The container image must include the selected HTTP client.

### 🖆 Readiness Probe Timeout

Possible causes:

* Slow application response.
* Database connection delay.
* Network latency.
* Dependency overload.
* Expensive readiness logic.

Possible improvements:

* Optimize the readiness endpoint.
* Use bounded dependency checks.
* Review timeout configuration.
* Reduce unnecessary dependencies.
* Investigate application resource constraints.

### 🖆 Readiness Flapping

Readiness flapping occurs when an application repeatedly transitions between ready and not ready.

Possible causes:

* Unstable dependencies.
* Intermittent network failures.
* Thresholds that are too sensitive.
* Resource exhaustion.
* Excessive readiness-check workload.

Possible improvements:

* Review probe intervals.
* Increase failure tolerance where appropriate.
* Stabilize dependency connections.
* Use suitable timeouts.
* Investigate the underlying failure rather than simply increasing thresholds.

### 🖆 Service Has No Ready Endpoints

Check the Service:

```bash
kubectl describe service web-service
```

Inspect its EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-service
```

Check pod labels:

```bash
kubectl get pods --show-labels
```

Confirm that:

* Service selectors match pod labels.
* Pods are running.
* Readiness probes are succeeding.
* Pods belong to the expected namespace.

# 🗁 Readiness Best Practices

### 🖆 Reflect Real Application Readiness

A readiness endpoint should represent whether the application can safely serve its intended requests.

Do not return success simply because the HTTP server has started.

### 🖆 Keep Checks Lightweight

Avoid expensive operations in frequently executed readiness checks.

Prefer:

* Lightweight database queries.
* Cached dependency state where appropriate.
* Short connection timeouts.
* Efficient internal state checks.

### 🖆 Check Only Critical Dependencies

A temporary failure in an optional analytics service should not necessarily make a payment application unavailable.

Classify dependencies according to their operational importance.

### 🖆 Avoid Dependency Cascades

If every application marks itself unready whenever a shared downstream service experiences a brief problem, the entire application environment may become unavailable.

Use dependency-aware readiness policies and avoid unnecessary coupling.

### 🖆 Use Appropriate Recovery Behavior

Readiness failures should generally remove an instance from traffic rather than restart it.

Reserve liveness failures for conditions where restarting the application is an appropriate recovery action.

### 🖆 Validate During Deployment

Test readiness behavior during:

* Application startup.
* Rolling updates.
* Database maintenance.
* Dependency outages.
* Resource exhaustion.
* Application shutdown.

A readiness implementation should be tested under failure conditions, not only during normal operation.

# 🗁 Practical Readiness Project

### 🖆 Project Objective

Deploy a Node.js application to Kubernetes and configure readiness checks that depend on successful database initialization.

The project demonstrates:

* Application initialization.
* Readiness endpoint implementation.
* Kubernetes readiness probes.
* Service traffic management.
* Readiness troubleshooting.

### 🖆 Application Implementation

Create `server.js`:

```javascript
import express from "express";
import pg from "pg";

const app = express();

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  connectionTimeoutMillis: 2000
});

let ready = false;

async function initializeApplication() {
  await pool.query("SELECT 1");
  ready = true;
}

app.get("/health/ready", (req, res) => {
  if (!ready) {
    return res.status(503).json({
      status: "not_ready"
    });
  }

  return res.status(200).json({
    status: "ready"
  });
});

app.get("/", (req, res) => {
  if (!ready) {
    return res.status(503).send("Application is not ready");
  }

  res.send("Application is ready");
});

app.listen(3000, async () => {
  try {
    await initializeApplication();
    console.log("Application initialization completed");
  } catch (error) {
    console.error("Initialization failed", error);
    process.exit(1);
  }
});
```

This simplified implementation performs a database check during initialization. A production application should also manage database reconnection and readiness changes when a dependency becomes unavailable after startup.

### 🖆 Kubernetes Deployment

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: readiness-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: readiness-app

  template:
    metadata:
      labels:
        app: readiness-app

    spec:
      containers:
        - name: app
          image: readiness-app:1.0.0

          ports:
            - containerPort: 3000

          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000

            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
            successThreshold: 1
```

### 🖆 Kubernetes Service

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: readiness-service

spec:
  selector:
    app: readiness-app

  ports:
    - port: 80
      targetPort: 3000

  type: ClusterIP
```

### 🖆 Deploy the Application

Apply the configuration:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Inspect the pods:

```bash
kubectl get pods
```

Inspect the Service:

```bash
kubectl get service readiness-service
```

Inspect its endpoints:

```bash
kubectl get endpoints readiness-service
```

### 🖆 Test Readiness Failure

Temporarily configure an invalid database connection in a test environment.

Observe whether the application fails initialization and whether Kubernetes keeps its pods out of the Service's ready endpoints.

Inspect events:

```bash
kubectl describe pod <pod-name>
```

Restore the correct database configuration and verify that the application becomes ready.

### 🖆 Expected Result

The completed project should demonstrate:

* Applications remain unavailable to normal Service traffic until ready.
* Readiness failures do not automatically restart containers.
* Successful initialization allows pods to become ready.
* Kubernetes Services use ready endpoints.
* Dependency failures can prevent traffic from reaching an application.

# 🗁 Key Takeaways

* Readiness determines whether an application can safely receive traffic.
* A running process is not necessarily ready.
* Readiness and liveness serve different operational purposes.
* Readiness failures generally remove pods from normal Service traffic without restarting containers.
* Kubernetes supports HTTP, TCP, exec, and gRPC readiness probes.
* Kubernetes Services use ready endpoints when routing traffic.
* Readiness checks improve rolling deployment reliability.
* Prometheus can monitor application and Kubernetes readiness metrics.
* Readiness checks should be lightweight and dependency-aware.
* Optional dependency failures should not automatically make critical services unavailable.

# 🗁 Further Learning

* [Kubernetes Readiness Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
* [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
* [Kubernetes EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
* [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
* [Express Documentation](https://expressjs.com/)
