# Startup Checks

Startup checks determine whether an application has completed its initialization process and is ready for normal health monitoring.

Some applications require significant time to start because they need to load configuration, initialize databases, establish connections, compile resources, load machine-learning models, or perform other preparation tasks.

During this period, an application may be running but not yet capable of serving requests.

Startup checks help infrastructure platforms distinguish between an application that is still initializing and one that has failed to start.

They are particularly important in Kubernetes, containerized applications, microservices, and production environments with automated recovery.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What startup checks are.
* Why startup checks matter.
* The difference between startup, readiness, and liveness checks.
* How startup endpoints work.
* How to implement startup checks in Node.js.
* How Kubernetes startup probes operate.
* How startup probe timing is calculated.
* How startup checks protect slow-starting applications.
* How to troubleshoot startup failures.
* Production startup-check best practices.

# 🗁 Understanding Startup Checks

### 🖆 What Is a Startup Check?

A startup check determines whether an application has completed its initial startup process.

It protects applications that need additional time to become operational.

Typical startup activities include:

* Loading application configuration.
* Initializing application modules.
* Establishing database connections.
* Loading cache data.
* Connecting to message brokers.
* Loading machine-learning models.
* Performing initial migrations or validation.
* Starting background workers.

A startup check allows these operations to finish before normal liveness and readiness monitoring begins.

### 🖆 Why Startup Checks Matter

Without startup checks, infrastructure platforms may incorrectly identify a slow-starting application as unhealthy.

This can cause repeated container restarts.

Startup checks help:

* Protect slow-starting applications.
* Prevent premature container restarts.
* Separate initialization failures from runtime failures.
* Improve deployment stability.
* Support applications with variable startup times.
* Coordinate startup with liveness and readiness probes.
* Reduce unnecessary recovery operations.

### 🖆 Example Startup Scenario

Consider an application that requires 90 seconds to initialize.

```text
Container Starts
       |
       v
Load Configuration
       |
       v
Initialize Database Pool
       |
       v
Load Cache
       |
       v
Initialize Application Modules
       |
       v
Startup Complete
       |
       v
Normal Health Monitoring
```

If liveness checks begin too early, Kubernetes might restart the container before initialization finishes.

A startup probe provides an initialization period during which liveness and readiness probes are not executed.

# 🗁 Startup vs Readiness vs Liveness

### 🖆 Understanding the Differences

These three probe types solve different operational problems.

| Feature | Startup | Readiness | Liveness |
|---|---|---|---|
| Main question | Has initialization completed? | Can the application receive traffic? | Is the application still functioning? |
| Primary purpose | Protect application startup | Control traffic eligibility | Detect failures requiring restart |
| Failure behavior | Can trigger container restart after threshold | Marks container not ready | Can trigger container restart |
| Main lifecycle stage | Initialization | Startup and runtime | Runtime |
| Typical use | Slow initialization | Dependency availability | Unrecoverable application failure |

### 🖆 Startup Probe

A startup probe determines whether initialization has completed.

```text
Application: Initializing
Startup: Failed
Liveness: Not Running
Readiness: Not Running
```

The application is allowed to continue initializing until the startup probe succeeds or reaches its failure threshold.

### 🖆 Readiness Probe

A readiness probe determines whether the application can receive traffic.

```text
Application: Running
Startup: Successful
Readiness: Failed
Liveness: Successful
```

The application continues running but is excluded from normal Service traffic.

### 🖆 Liveness Probe

A liveness probe determines whether the application needs to be restarted.

```text
Application: Running
Startup: Successful
Readiness: Failed
Liveness: Failed
```

If liveness fails repeatedly, Kubernetes can restart the container.

### 🖆 Combined Probe Lifecycle

```mermaid
flowchart TD
    A[Container Starts] --> B[Startup Probe]
    B --> C{Startup Completed?}
    C -->|No| D[Continue Initialization]
    D --> E{Failure Threshold Reached?}
    E -->|No| B
    E -->|Yes| F[Restart Container]
    C -->|Yes| G[Enable Readiness Probe]
    C -->|Yes| H[Enable Liveness Probe]
    G --> I[Normal Runtime Monitoring]
    H --> I
    I --> J{Application Ready?}
    J -->|Yes| K[Receive Traffic]
    J -->|No| L[Remove from Traffic]
    I --> M{Application Alive?}
    M -->|No| F
```

# 🗁 Startup Endpoints

### 🖆 What Is a Startup Endpoint?

A startup endpoint is an application route that reports whether initialization has completed.

Common endpoint names include:

```text
/health/startup
/health/started
/startup
/startupz
```

A successful startup check generally returns HTTP 200.

An unsuccessful startup check returns a non-successful HTTP response or fails to respond within the configured timeout.

### 🖆 Successful Startup Response

Request:

```http
GET /health/startup HTTP/1.1
Host: localhost:3000
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "status": "started"
}
```

### 🖆 Startup in Progress

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json
```

```json
{
  "status": "starting"
}
```

The startup endpoint should return success only after the application has completed the initialization required for normal operation.

# 🗁 Implementing Startup Checks in Node.js

### 🖆 Basic Startup State

Example using Express:

```javascript
import express from "express";

const app = express();

let startupComplete = false;

app.get("/health/startup", (req, res) => {
  if (!startupComplete) {
    return res.status(503).json({
      status: "starting"
    });
  }

  return res.status(200).json({
    status: "started"
  });
});

async function initializeApplication() {
  // Load configuration.
  // Initialize application modules.
  // Establish required connections.

  startupComplete = true;
}

app.listen(3000, async () => {
  try {
    await initializeApplication();

    console.log("Application startup completed");
  } catch (error) {
    console.error("Application startup failed", error);

    process.exit(1);
  }
});
```

The application starts its HTTP server and reports startup completion only after initialization succeeds.

### 🖆 Startup with Database Initialization

Consider an application that requires PostgreSQL.

```javascript
import express from "express";
import pg from "pg";

const app = express();

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  connectionTimeoutMillis: 5000
});

let startupComplete = false;

app.get("/health/startup", (req, res) => {
  if (!startupComplete) {
    return res.status(503).json({
      status: "starting"
    });
  }

  res.status(200).json({
    status: "started"
  });
});

async function initializeApplication() {
  await pool.query("SELECT 1");

  // Initialize additional required components.

  startupComplete = true;
}

app.listen(3000, async () => {
  try {
    await initializeApplication();

    console.log("Application is ready for normal monitoring");
  } catch (error) {
    console.error("Startup failed", error);

    process.exit(1);
  }
});
```

This example verifies database connectivity during startup.

Production implementations should also consider connection retry policies, bounded initialization time, cleanup, and reconnection behavior.

### 🖆 Startup State Management

A more expressive application can track multiple initialization states.

```javascript
const StartupState = {
  INITIALIZING: "initializing",
  COMPLETED: "completed",
  FAILED: "failed"
};

let startupState = StartupState.INITIALIZING;
```

An initialization function can update the state:

```javascript
async function initializeApplication() {
  try {
    await loadConfiguration();
    await connectDatabase();
    await initializeCache();

    startupState = StartupState.COMPLETED;
  } catch (error) {
    startupState = StartupState.FAILED;

    throw error;
  }
}
```

The startup endpoint can expose the state:

```javascript
app.get("/health/startup", (req, res) => {
  if (startupState === StartupState.COMPLETED) {
    return res.status(200).json({
      status: startupState
    });
  }

  return res.status(503).json({
    status: startupState
  });
});
```

This approach makes application initialization easier to observe and troubleshoot.

# 🗁 Kubernetes Startup Probes

### 🖆 What Is a Kubernetes Startup Probe?

A Kubernetes startup probe determines whether a container has successfully started.

When a startup probe is configured, Kubernetes delays execution of the container's liveness and readiness probes until the startup probe succeeds.

If the startup probe repeatedly fails beyond its configured failure threshold, Kubernetes terminates the container and applies the pod's restart policy.

### 🖆 HTTP Startup Probe

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: slow-starting-app

spec:
  containers:
    - name: app
      image: my-web-app:1.0.0

      ports:
        - containerPort: 3000

      startupProbe:
        httpGet:
          path: /health/startup
          port: 3000
          scheme: HTTP

        initialDelaySeconds: 5
        periodSeconds: 10
        timeoutSeconds: 3
        failureThreshold: 30
```

This configuration allows the application a substantial startup window before Kubernetes treats repeated startup failures as a failed container startup.

### 🖆 Startup Probe Configuration

| Field | Purpose |
|---|---|
| `httpGet` | Configures an HTTP startup probe |
| `path` | Startup endpoint |
| `port` | Application port |
| `scheme` | HTTP or HTTPS |
| `initialDelaySeconds` | Delay before the first probe |
| `periodSeconds` | Interval between probes |
| `timeoutSeconds` | Maximum time allowed for a probe |
| `failureThreshold` | Consecutive failures required before action |
| `successThreshold` | Consecutive successes required to recover |

### 🖆 TCP Startup Probe

A TCP startup probe verifies that a connection can be established to the application's port.

```yaml
startupProbe:
  tcpSocket:
    port: 3000

  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 30
```

This can be useful when an application does not expose an HTTP startup endpoint.

However, a successful TCP connection does not necessarily prove that application initialization is complete.

### 🖆 Exec Startup Probe

Kubernetes can execute a command inside the container.

```yaml
startupProbe:
  exec:
    command:
      - sh
      - -c
      - "test -f /tmp/application-started"

  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 30
```

The command must exit with status code zero for the startup probe to succeed.

This method is useful when the application records initialization completion in a local file.

### 🖆 gRPC Startup Probe

Kubernetes supports gRPC startup probes for applications implementing the standard gRPC health-checking protocol.

```yaml
startupProbe:
  grpc:
    port: 50051
    service: application

  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 30
```

The application must expose the compatible gRPC health service.

# 🗁 Startup Probe Timing

### 🖆 Understanding the Startup Window

The startup probe provides a failure budget that determines how long Kubernetes tolerates unsuccessful startup checks.

A useful approximation is:

\[
T \approx \text{failureThreshold} \times \text{periodSeconds}
\]

For example:

```text
periodSeconds: 10
failureThreshold: 30
```

Approximate startup failure budget:

\[
T \approx 30 \times 10 = 300 \text{ seconds}
\]

This provides approximately five minutes of probe-failure budget.

The actual timing can vary because of initial delay, probe scheduling, execution duration, and Kubernetes implementation details.

### 🖆 Initial Delay

`initialDelaySeconds` determines how long Kubernetes waits before performing the first probe.

Example:

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 3000

  initialDelaySeconds: 20
  periodSeconds: 10
  failureThreshold: 30
```

Kubernetes waits before beginning the startup probe sequence.

### 🖆 Timeout

`timeoutSeconds` determines how long Kubernetes waits for an individual probe to complete.

Example:

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 3000

  timeoutSeconds: 5
```

A probe that does not complete within the configured timeout is considered unsuccessful.

### 🖆 Failure Threshold

`failureThreshold` determines how many consecutive unsuccessful probes are required before Kubernetes considers the startup probe failed.

Example:

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 3000

  periodSeconds: 10
  failureThreshold: 30
```

This allows repeated unsuccessful checks while initialization continues.

### 🖆 Choosing Startup Values

Consider an application with these characteristics:

| Startup Characteristic | Expected Duration |
|---|---:|
| Configuration loading | 5 seconds |
| Database initialization | 20 seconds |
| Cache initialization | 15 seconds |
| Application modules | 10 seconds |
| Additional initialization | 30 seconds |
| Total estimated startup | 80 seconds |

A startup budget of approximately three minutes may provide a reasonable margin.

The final configuration should be based on measured startup behavior under realistic production conditions.

# 🗁 Startup Checks and Deployment Strategies

### 🖆 Rolling Deployments

Startup probes help ensure that newly created application containers finish initialization before their liveness and readiness probes begin.

Readiness then determines when the new instance can receive traffic.

A simplified rolling deployment:

```text
Deployment Begins
       |
       v
Create New Container
       |
       v
Startup Probe
       |
       v
Initialization Completes
       |
       v
Readiness Probe Succeeds
       |
       v
New Instance Receives Traffic
       |
       v
Continue Deployment
```

### 🖆 Blue-Green Deployments

In blue-green deployment, a new environment is prepared alongside the existing environment.

Startup checks verify that new instances have completed initialization.

Readiness checks verify that they can serve requests before traffic is switched.

### 🖆 Canary Deployments

In canary deployment, a small percentage of traffic is sent to a new application version.

Startup checks prevent premature evaluation of the new container.

Readiness ensures that the canary instance is ready to receive traffic.

Additional application-level metrics are required to determine whether the canary performs correctly under real traffic.

# 🗁 Startup Troubleshooting

### 🖆 Container Repeatedly Restarts During Startup

Possible causes:

* Startup endpoint returns HTTP 503 indefinitely.
* Initialization takes longer than the configured failure budget.
* Database connection cannot be established.
* Required configuration is missing.
* Startup endpoint uses an incorrect port.
* Probe timeout is too short.
* Application crashes during initialization.

Investigation:

```bash
kubectl describe pod <pod-name>
```

Inspect current logs:

```bash
kubectl logs <pod-name>
```

Inspect previous container logs:

```bash
kubectl logs <pod-name> --previous
```

Inspect probe configuration:

```bash
kubectl get pod <pod-name> -o yaml
```

### 🖆 Startup Probe Never Succeeds

Possible causes:

* Startup state is never updated.
* Initialization function is not completed.
* An asynchronous operation never resolves.
* Required environment variables are missing.
* Dependency connection attempts are blocked.
* Startup endpoint incorrectly reports failure.

Possible improvements:

* Review initialization logic.
* Inspect application logs.
* Verify dependency connectivity.
* Confirm startup-state transitions.
* Test the endpoint independently.

### 🖆 Startup Takes Longer Than Expected

Possible causes:

* Slow database initialization.
* Large cache loading.
* Resource constraints.
* Slow external services.
* Expensive application initialization.
* Container image or filesystem performance.

Possible improvements:

* Measure individual initialization stages.
* Optimize expensive operations.
* Increase resources when justified.
* Review dependency connection behavior.
* Adjust the startup failure budget using measured data.

### 🖆 Startup Probe Succeeds Too Early

A startup probe can report success even though the application cannot yet serve its intended workload.

Possible causes:

* The endpoint only checks whether the HTTP server is running.
* Important modules initialize after the startup state is updated.
* Required dependencies are not included in the startup decision.

The startup endpoint should represent completion of the application's essential initialization process.

# 🗁 Startup Monitoring with Prometheus

### 🖆 Startup Completion Metric

An application can expose a metric indicating whether startup has completed.

Example:

```text
application_startup_complete 1
```

Where:

```text
1 = Startup completed
0 = Startup incomplete
```

This metric can be collected by Prometheus.

### 🖆 Alert on Incomplete Startup

Example Prometheus alert:

```yaml
groups:
  - name: application-startup
    rules:
      - alert: ApplicationStartupIncomplete
        expr: application_startup_complete == 0
        for: 3m

        labels:
          severity: warning

        annotations:
          summary: Application startup incomplete
          description: "Application {{ $labels.instance }} has not completed startup."
```

This example assumes the application exposes a metric continuously during startup.

If the application is not yet exporting metrics, Prometheus cannot observe this metric until the endpoint becomes available.

### 🖆 Monitor Container Restarts

Using kube-state-metrics:

```promql
increase(
  kube_pod_container_status_restarts_total{
    namespace="production"
  }[15m]
)
```

This identifies container restarts during the previous 15 minutes.

Repeated restarts shortly after deployment can indicate startup failures or incorrect probe configuration.

### 🖆 Monitor Pod Startup Duration

A simplified approach is to compare pod creation time with the time it becomes ready.

With kube-state-metrics, useful metrics include:

* `kube_pod_created`
* `kube_pod_status_ready`
* `kube_pod_start_time`

Metric availability and labels depend on the kube-state-metrics version.

For accurate startup-duration analysis, instrument the application with timestamps for initialization start and completion.

# 🗁 Startup Checks Best Practices

### 🖆 Measure Real Startup Duration

Do not configure startup thresholds based only on assumptions.

Measure startup behavior under:

* Normal resource availability.
* High system load.
* Cold application startup.
* Dependency delays.
* Large initialization workloads.

Use realistic measurements to determine a suitable startup budget.

### 🖆 Keep Startup Endpoints Lightweight

A startup endpoint should report application initialization state.

Avoid repeating expensive initialization operations every time the probe executes.

### 🖆 Separate Startup from Readiness

Startup determines whether initialization has completed.

Readiness determines whether the application can serve requests.

An application may finish startup but remain temporarily unavailable because a required dependency becomes unavailable afterward.

### 🖆 Use Startup Probes for Slow Applications

Startup probes are particularly useful for:

* Large Java applications.
* Applications loading machine-learning models.
* Legacy enterprise applications.
* Services performing substantial initialization.
* Applications with variable startup times.

### 🖆 Avoid Infinite Initialization

A startup probe should not be used to hide a permanent startup failure.

If an application cannot initialize because of invalid configuration or a missing required dependency, the problem should be investigated rather than granting an unlimited startup window.

### 🖆 Handle Initialization Failures Clearly

Applications should:

* Log initialization failures.
* Identify the failing initialization stage.
* Use bounded connection timeouts.
* Handle partially initialized resources.
* Exit cleanly when startup cannot continue.
* Avoid reporting startup success prematurely.

### 🖆 Coordinate All Three Probes

Use startup, readiness, and liveness probes together when the application lifecycle requires them.

Each probe should have a clearly defined responsibility.

# 🗁 Practical Startup Checks Project

### 🖆 Project Objective

Deploy a slow-starting Node.js application to Kubernetes.

Configure:

* A startup endpoint.
* A readiness endpoint.
* A liveness endpoint.
* A Kubernetes startup probe.
* A Kubernetes readiness probe.
* A Kubernetes liveness probe.

The project demonstrates how Kubernetes protects applications during initialization and manages their runtime health.

### 🖆 Create the Application

Create `server.js`:

```javascript
import express from "express";

const app = express();

let startupComplete = false;
let applicationReady = false;

app.get("/health/startup", (req, res) => {
  if (!startupComplete) {
    return res.status(503).json({
      status: "starting"
    });
  }

  res.status(200).json({
    status: "started"
  });
});

app.get("/health/ready", (req, res) => {
  if (!applicationReady) {
    return res.status(503).json({
      status: "not_ready"
    });
  }

  res.status(200).json({
    status: "ready"
  });
});

app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive"
  });
});

app.get("/", (req, res) => {
  if (!applicationReady) {
    return res.status(503).send("Application is initializing");
  }

  res.send("Application is running");
});

app.listen(3000, async () => {
  console.log("HTTP server started");

  try {
    console.log("Initializing application...");

    await new Promise(resolve => {
      setTimeout(resolve, 30000);
    });

    startupComplete = true;

    console.log("Startup completed");

    await new Promise(resolve => {
      setTimeout(resolve, 5000);
    });

    applicationReady = true;

    console.log("Application is ready");
  } catch (error) {
    console.error("Initialization failed", error);
    process.exit(1);
  }
});
```

This example simulates a 30-second startup period followed by an additional five-second readiness delay.

### 🖆 Create the Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY server.js ./

EXPOSE 3000

CMD ["node", "server.js"]
```

### 🖆 Build the Image

```bash
docker build -t startup-check-app:1.0.0 .
```

Make the image available to the Kubernetes cluster using the image-loading or registry-publishing method appropriate for your environment.

### 🖆 Create Kubernetes Deployment

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: startup-check-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: startup-check-app

  template:
    metadata:
      labels:
        app: startup-check-app

    spec:
      containers:
        - name: app
          image: startup-check-app:1.0.0
          imagePullPolicy: IfNotPresent

          ports:
            - containerPort: 3000

          startupProbe:
            httpGet:
              path: /health/startup
              port: 3000

            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 12

          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000

            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3

          livenessProbe:
            httpGet:
              path: /health/live
              port: 3000

            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
```

### 🖆 Create Kubernetes Service

Create `service.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: startup-check-service

spec:
  selector:
    app: startup-check-app

  ports:
    - port: 80
      targetPort: 3000

  type: ClusterIP
```

### 🖆 Deploy the Application

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Observe pod status:

```bash
kubectl get pods -w
```

Inspect deployment:

```bash
kubectl rollout status deployment/startup-check-app
```

Inspect probe events:

```bash
kubectl describe pod <pod-name>
```

### 🖆 Verify Startup Behavior

During initialization:

* The startup endpoint returns HTTP 503.
* The startup probe continues checking.
* Liveness and readiness probes remain inactive.
* The container is not restarted merely because initialization is still in progress.

After startup completes:

* The startup endpoint returns HTTP 200.
* Kubernetes begins liveness and readiness checks.
* Readiness remains unsuccessful until the application is ready.
* The pod becomes eligible for normal Service traffic after readiness succeeds.

### 🖆 Expected Result

The completed project should demonstrate:

* Slow initialization without premature restarts.
* Startup completion detection.
* Readiness-based traffic management.
* Liveness-based application recovery.
* Correct probe sequencing.
* Reliable Kubernetes deployment behavior.

# 🗁 Key Takeaways

* Startup checks determine whether application initialization has completed.
* They protect slow-starting applications from premature liveness failures.
* Kubernetes startup probes delay liveness and readiness checks until startup succeeds.
* A startup probe that repeatedly fails can trigger a container restart.
* Startup, readiness, and liveness probes serve different lifecycle responsibilities.
* Startup timing should be based on measured initialization behavior.
* Startup endpoints should represent actual completion of essential initialization.
* Permanent startup failures should be investigated rather than hidden by excessive timeouts.
* Prometheus can monitor startup metrics and container restart patterns.
* Proper probe coordination improves deployment reliability.

# 🗁 Further Learning

* [Kubernetes Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
* [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
* [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
