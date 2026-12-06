# Health Checks

Health checks are mechanisms used to determine whether servers, applications, network services, and infrastructure components are healthy and capable of handling requests.

In cloud computing and load balancing, health checks continuously monitor backend resources and help determine whether they should receive new traffic.

When a backend becomes unhealthy, a load balancer can stop forwarding new requests to it and continue distributing traffic across healthy backends.

Health checks are essential for:

* High availability.
* Load balancing.
* Auto scaling.
* Container orchestration.
* Application deployment.
* Fault detection.
* Service recovery.
* Distributed systems reliability.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain health checks and their purpose.
* Understand active and passive health checks.
* Differentiate infrastructure, network, and application health checks.
* Understand liveness and readiness probes.
* Configure health check parameters.
* Understand healthy and unhealthy thresholds.
* Configure health checks in cloud load balancers.
* Understand health checks in Kubernetes.
* Troubleshoot unhealthy backend servers.
* Design reliable health check endpoints.

# 🗁 What Are Health Checks?

A health check is a periodic or event-driven test that evaluates whether a resource is functioning correctly.

For example, a load balancer may periodically connect to a backend server on port `8080`.

```text
Backend Server:
    IP: 10.0.1.10
    Port: 8080

Health Check:
    Protocol: HTTP
    Path: /health
    Expected Status: 200

Result:
    HTTP 200 = Healthy
    Connection failure = Unhealthy
```

The load balancer uses the health check result to decide whether the backend should receive traffic.

# 🗁 Why Health Checks Are Important

Without health checks, a load balancer might continue sending traffic to a failed backend.

Consider an application with three backend servers:

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Load Balancer"]
    B --> C["Backend 1"]
    B --> D["Backend 2"]
    B --> E["Backend 3"]
    C --> F["Healthy"]
    D --> G["Unhealthy"]
    E --> H["Healthy"]
```

If Backend 2 fails, the load balancer should stop sending new requests to it.

The desired behavior is:

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Load Balancer"]
    B --> C["Backend 1 - Healthy"]
    B --> D["Backend 3 - Healthy"]
    E["Backend 2 - Unhealthy"] -.->|"Excluded from new traffic"| B
```

Health checks help prevent failed resources from unnecessarily affecting application availability.

# 🗁 Types of Health Checks

Health checks can be classified according to what they test and how they operate.

**Infrastructure Health Checks**

Evaluate the availability of infrastructure resources.

Examples:

* Virtual machine state.
* Instance availability.
* Storage availability.
* Network interface status.
* Hardware status.

**Network Health Checks**

Evaluate network-level connectivity.

Examples:

* ICMP ping.
* TCP connection.
* Port availability.
* DNS resolution.
* Network reachability.

**Application Health Checks**

Evaluate whether an application is functioning correctly.

Examples:

* HTTP health endpoints.
* API response validation.
* Database connectivity.
* Dependency availability.
* Application readiness.

**Service Health Checks**

Evaluate whether a specific service is available.

Examples:

* Database service.
* Message broker.
* Cache server.
* Authentication service.
* Background worker.

# 🗁 Active Health Checks

Active health checks are performed by a monitoring component that periodically sends requests to a target.

For example, a load balancer sends an HTTP request to a backend health endpoint every 10 seconds.

```mermaid
sequenceDiagram
    participant L as Load Balancer
    participant B as Backend Server

    loop Every Health Check Interval
        L->>B: GET /health
        B-->>L: HTTP 200 OK
        L->>L: Mark Backend Healthy
    end
```

Characteristics:

* The monitoring system initiates the check.
* Checks occur at configured intervals.
* Failures can be detected even when no user requests arrive.
* Health results influence traffic distribution.
* Probe frequency and timeout settings affect detection speed.

Active checks are widely used by cloud load balancers and orchestration platforms.

# 🗁 Passive Health Checks

Passive health checks evaluate backend health by observing actual traffic.

Instead of sending separate probe requests, the system monitors real requests and responses.

Possible failure indicators include:

* Connection failures.
* Connection resets.
* Repeated timeouts.
* Unexpected server errors.
* Failed upstream requests.

```mermaid
flowchart TD
    A["Client Request"] --> B["Load Balancer"]
    B --> C["Backend Server"]
    C --> D["Observe Response"]
    D --> E{"Request Successful?"}
    E -->|Yes| F["Continue Monitoring"]
    E -->|No| G["Update Failure State"]
    G --> H["Apply Failure Policy"]
```

Advantages:

* Uses actual application traffic.
* Avoids generating additional probe traffic.
* Can reveal failures that synthetic checks do not detect.

Limitations:

* A backend may remain undetected as unhealthy when it receives no traffic.
* Failure detection depends on actual request behavior.
* Some failures may affect only specific request types.

Some load balancing implementations support passive health monitoring alongside active probes.

# 🗁 Active vs Passive Health Checks

| Feature | Active | Passive |
|---|---|---|
| Check Initiation | Monitoring component | Observed traffic |
| Separate Probe Traffic | Yes | No |
| Periodic Evaluation | Usually | No |
| Detects Failure Without User Traffic | Yes | Generally no |
| Application Behavior | Depends on probe | Based on real requests |
| Typical Use | Load balancers and orchestration | Reverse proxies and traffic systems |

Combining active and passive checks can provide better failure detection when supported.

# 🗁 TCP Health Checks

A TCP health check attempts to establish a TCP connection to a backend.

Example:

```text
Backend IP: 10.0.1.10
Port: 8080
Protocol: TCP

Check:
1. Attempt TCP connection.
2. Wait for connection result.
3. Mark healthy if connection succeeds.
4. Mark unhealthy if connection fails or times out.
```

TCP checks are useful for services that expose a listening port.

Common examples:

* Web servers.
* Database servers.
* SSH services.
* Message brokers.
* Custom TCP applications.

However, a successful TCP connection only proves that the port accepts connections. It does not guarantee that the application can process requests correctly.

# 🗁 HTTP Health Checks

HTTP health checks send an HTTP request to a configured endpoint.

Example:

```http
GET /health HTTP/1.1
Host: api.example.com
```

Expected response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"healthy"}
```

The health checker evaluates the response according to its configured success criteria.

Typical configuration:

```text
Protocol: HTTP
Port: 8080
Path: /health
Expected Status: 200
Timeout: 5 seconds
Interval: 10 seconds
```

HTTP checks are useful because they can evaluate application-level behavior rather than only port availability.

# 🗁 HTTPS Health Checks

HTTPS health checks use TLS to communicate with an application health endpoint.

Example:

```text
Protocol: HTTPS
Port: 443
Path: /health
Expected Status: 200
```

HTTPS health checks can validate:

* TLS connectivity.
* Certificate validity, depending on implementation.
* HTTP response status.
* Application endpoint availability.

Important considerations include:

* Certificate trust.
* Hostname verification.
* Server Name Indication (SNI).
* TLS protocol compatibility.
* Certificate expiration.

Some health check implementations have different certificate-validation behavior from ordinary client connections. Verify the specific platform's documentation.

# 🗁 ICMP Health Checks

ICMP health checks commonly use echo requests and replies.

Example:

```bash
ping -c 4 10.0.1.10
```

A successful response indicates that the target can respond to ICMP echo requests.

However, ICMP availability does not guarantee application availability.

A server may respond to ping while its HTTP service is unavailable.

Similarly, firewalls may block ICMP while allowing application traffic.

ICMP checks should therefore not be the only health signal for application backends.

# 🗁 DNS Health Checks

DNS health checks evaluate whether a DNS service can resolve a requested name.

Example:

```bash
dig example.com
```

Check a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

DNS checks can help detect:

* DNS server failures.
* Resolution failures.
* Incorrect DNS responses.
* Unavailable DNS infrastructure.

DNS health checks are particularly useful for applications that depend on external or internal name resolution.

# 🗁 Application Health Endpoints

A health endpoint is an application route designed to expose health information.

Common endpoint names include:

```text
/health
/healthz
/status
/ready
/readyz
/live
/livez
```

A simple Node.js Express endpoint:

```javascript
const express = require("express");

const app = express();

app.get("/health", (req, res) => {
    res.status(200).json({
        status: "healthy",
        timestamp: new Date().toISOString()
    });
});

app.listen(3000, () => {
    console.log("Application listening on port 3000");
});
```

Test the endpoint:

```bash
curl -i http://localhost:3000/health
```

Expected result:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Health endpoints should be lightweight, predictable, and inexpensive to execute.

# 🗁 Liveness Checks

A liveness check determines whether an application process is alive and functioning sufficiently to continue running.

If the liveness check repeatedly fails, an orchestrator may restart the application container.

Example:

```text
GET /health/live

HTTP 200 = Process is alive
HTTP 500 = Process is unhealthy
```

Liveness checks should generally avoid testing dependencies whose temporary failure should not cause the application process to restart.

For example, a temporary database outage should not automatically cause every application instance to restart repeatedly.

# 🗁 Readiness Checks

A readiness check determines whether an application is ready to receive production traffic.

An application may be running but not yet ready.

Possible reasons include:

* Database connection initialization.
* Cache initialization.
* Application configuration loading.
* Dependency synchronization.
* Startup migrations.
* Background initialization tasks.

Example:

```text
GET /health/ready

HTTP 200 = Ready for traffic
HTTP 503 = Not ready
```

A load balancer or orchestrator can use readiness results to control traffic distribution.

# 🗁 Startup Checks

Startup checks determine whether an application has completed its initial startup process.

They are particularly useful for applications that require significant initialization time.

For example:

```text
Application startup:
    1. Start process.
    2. Load configuration.
    3. Initialize application modules.
    4. Connect to required services.
    5. Complete initialization.
    6. Become ready.
```

A startup probe can prevent liveness checks from restarting an application before it has had enough time to initialize.

# 🗁 Liveness vs Readiness vs Startup

| Probe | Main Purpose | Typical Failure Action |
|---|---|---|
| Liveness | Determine whether process should continue running | Restart container or process |
| Readiness | Determine whether application can receive traffic | Remove from ready endpoints or traffic |
| Startup | Determine whether initialization has completed | Continue startup evaluation; repeated failure may trigger restart |

These probes serve different purposes and should not be treated as interchangeable.

# 🗁 Health Check Parameters

Health checks use several configuration parameters to determine how frequently and how long a target is evaluated.

**Interval**

The time between consecutive health checks.

Example:

```text
Interval: 10 seconds
```

**Timeout**

The maximum time allowed for an individual health check to complete.

Example:

```text
Timeout: 5 seconds
```

**Healthy Threshold**

The number of consecutive successful checks required before an unhealthy backend is considered healthy again.

Example:

```text
Healthy Threshold: 3
```

**Unhealthy Threshold**

The number of consecutive failed checks required before a healthy backend is marked unhealthy.

Example:

```text
Unhealthy Threshold: 3
```

**Initial Delay**

The time an orchestrator waits before beginning startup-related checks.

**Path**

The HTTP endpoint used by an application-level health check.

**Port**

The network port on which the health check connects.

# 🗁 Health Check State Transitions

A backend generally moves between healthy and unhealthy states according to the health check results.

```mermaid
stateDiagram-v2
    [*] --> Initial
    Initial --> Healthy: Required successful checks
    Initial --> Unhealthy: Required failed checks
    Healthy --> Unhealthy: Failure threshold reached
    Unhealthy --> Healthy: Success threshold reached
    Healthy --> Healthy: Successful check
    Unhealthy --> Unhealthy: Failed check
```

Some platforms use additional states, such as:

* Initial.
* Unknown.
* Draining.
* Unused.
* Unavailable.
* Recovering.

The exact state names and transitions depend on the provider.

# 🗁 Failure Detection Time

Health check settings affect how quickly a failure is detected.

Suppose:

```text
Health Check Interval: 10 seconds
Timeout: 5 seconds
Unhealthy Threshold: 3
```

The backend must accumulate the configured number of failed checks before being marked unhealthy.

The precise detection time depends on when the failure occurs relative to the next probe, timeout behavior, scheduling, and provider implementation.

A simplified estimate for regularly scheduled checks is:

\[
T_{\text{detect}} \approx (N-1)I + T
\]

Where:

* \(N\) = unhealthy threshold.
* \(I\) = health check interval.
* \(T\) = time taken by the final failed check.

For the example:

\[
T_{\text{detect}} \approx (3-1)\times10+5=25\text{ seconds}
\]

This is an approximation, not a universal provider guarantee.

# 🗁 Health Checks in Auto Scaling

Auto scaling systems use health information to maintain the desired number of healthy instances.

Example:

```mermaid
flowchart TD
    A["Auto Scaling Group"] --> B["Instance Pool"]
    B --> C["Health Evaluation"]
    C --> D{"Instance Healthy?"}
    D -->|Yes| E["Keep Instance"]
    D -->|No| F["Replace or Recover Instance"]
    F --> G["Launch Replacement"]
    G --> H["Register New Instance"]
    H --> I["Wait for Health Checks"]
    I --> J["Add to Healthy Capacity"]
```

An unhealthy instance may be replaced automatically when the configured health evaluation and replacement policies permit it.

Health check integration should distinguish between an application failure and an infrastructure-level failure.

# 🗁 Health Checks in AWS

AWS Elastic Load Balancing supports health checks for target groups.

For an Application Load Balancer, health checks commonly use HTTP or HTTPS.

Example target group inspection:

```bash
aws elbv2 describe-target-groups \
  --target-group-arns TARGET_GROUP_ARN
```

Inspect target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn TARGET_GROUP_ARN
```

Create an HTTP health check configuration as part of a target group:

```bash
aws elbv2 modify-target-group \
  --target-group-arn TARGET_GROUP_ARN \
  --health-check-protocol HTTP \
  --health-check-path /health \
  --health-check-port traffic-port \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 3 \
  --unhealthy-threshold-count 3
```

The actual permitted values and supported settings depend on the target group type.

AWS target health information can include reason codes that help identify why a target is unhealthy.

# 🗁 Health Checks in Azure

Azure Load Balancer uses health probes to evaluate backend availability.

Supported probe types and behavior depend on the load balancer configuration.

Azure Application Gateway supports backend health monitoring using configured probes.

Inspect an Application Gateway's backend health:

```bash
az network application-gateway show-backend-health \
  --resource-group my-resource-group \
  --name my-application-gateway
```

List Load Balancer probes:

```bash
az network lb probe list \
  --resource-group my-resource-group \
  --lb-name my-load-balancer
```

Important configuration elements include:

* Probe protocol.
* Probe port.
* Probe path for HTTP or HTTPS.
* Probe interval.
* Probe threshold.
* Backend response behavior.

# 🗁 Health Checks in Google Cloud

Google Cloud uses health checks to determine backend availability for supported load balancing products.

Health check types include:

* HTTP.
* HTTPS.
* HTTP/2.
* TCP.
* SSL.
* UDP-related health checking through supported configurations and mechanisms.

Example:

```bash
gcloud compute health-checks list
```

Inspect an individual health check:

```bash
gcloud compute health-checks describe HEALTH_CHECK_NAME
```

Inspect backend service health:

```bash
gcloud compute backend-services get-health BACKEND_SERVICE_NAME \
  --global
```

For a regional backend service, use the appropriate regional flag instead of `--global`.

Health check compatibility, firewall requirements, and probe behavior vary by load balancer type.

# 🗁 Health Checks in Kubernetes

Kubernetes provides probes to monitor container health.

The three primary probe types are:

* Liveness probe.
* Readiness probe.
* Startup probe.

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: my-api:1.0
          ports:
            - containerPort: 3000
          startupProbe:
            httpGet:
              path: /health/startup
              port: 3000
            periodSeconds: 5
            failureThreshold: 30
          livenessProbe:
            httpGet:
              path: /health/live
              port: 3000
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000
            periodSeconds: 5
            failureThreshold: 3
```

Inspect the Deployment:

```bash
kubectl get deployments
```

Inspect pods:

```bash
kubectl get pods
```

Inspect probe-related events:

```bash
kubectl describe pod POD_NAME
```

Kubernetes uses readiness information when determining which Pods should receive traffic through Services.

A failed liveness probe can cause a container restart according to its restart policy.

# 🗁 Kubernetes Probe Mechanisms

Kubernetes supports several probe mechanisms.

**HTTP GET**

Sends an HTTP request to an application endpoint.

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000
```

**TCP Socket**

Attempts to establish a TCP connection.

```yaml
livenessProbe:
  tcpSocket:
    port: 3000
```

**Exec**

Executes a command inside the container.

```yaml
readinessProbe:
  exec:
    command:
      - sh
      - -c
      - "test -f /tmp/ready"
```

**gRPC**

Uses the gRPC health checking protocol where supported by the Kubernetes version and configuration.

```yaml
livenessProbe:
  grpc:
    port: 50051
```

The probe mechanism should match the application's actual health behavior.

# 🗁 Health Checks for Microservices

Microservices often depend on other services.

For example:

```mermaid
flowchart TD
    A["Order Service"] --> B["Database"]
    A --> C["Payment Service"]
    A --> D["Inventory Service"]
    A --> E["Message Broker"]
```

An order service might be running but unable to complete operations because the database is unavailable.

A useful health design distinguishes:

* Process health.
* Application readiness.
* Dependency health.
* Business-operation availability.

Not every dependency failure should make a service fail its liveness check.

For example, restarting every service during a shared database outage can create a restart storm and make recovery harder.

# 🗁 Dependency Health Checks

Dependency checks evaluate the availability of systems required by an application.

Examples:

* Database connection.
* Redis connection.
* Message broker connection.
* External API availability.
* DNS resolution.
* Object storage access.

A dependency check may be included in a readiness endpoint when that dependency is essential for serving requests.

Example response:

```json
{
  "status": "degraded",
  "dependencies": {
    "database": "healthy",
    "cache": "healthy",
    "payment-service": "unavailable"
  }
}
```

Applications should avoid exposing sensitive internal details through public health endpoints.

# 🗁 Health Checks and Graceful Shutdown

During deployment or scaling operations, an application may need time to stop accepting new requests while completing existing work.

A typical shutdown process is:

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant A as Application
    participant L as Load Balancer
    participant C as Existing Clients

    O->>A: Begin termination
    A->>A: Mark readiness false
    A-->>L: No longer ready
    L->>L: Stop sending new traffic
    C->>A: Complete existing requests
    A->>A: Close connections
    A-->>O: Shutdown complete
```

Important considerations:

* Mark the application unready before termination.
* Allow time for routing changes to propagate.
* Finish in-flight requests where possible.
* Close connections gracefully.
* Configure appropriate termination grace periods.
* Account for long-lived connections and background tasks.

Readiness changes are not necessarily propagated instantly through every load balancing layer.

# 🗁 Health Check Security

Health endpoints should expose only information needed by the monitoring system.

Good practices include:

* Avoid exposing passwords or access tokens.
* Avoid exposing database credentials.
* Avoid returning complete internal configuration.
* Restrict detailed diagnostic endpoints.
* Use private networking where appropriate.
* Apply authentication where supported and necessary.
* Protect health endpoints from excessive request volume.
* Validate health check source addresses when supported.
* Keep probe responses lightweight.

A simple public health endpoint might return:

```json
{
  "status": "healthy"
}
```

Detailed dependency diagnostics can be restricted to authorized monitoring systems.

# 🗁 Common Health Check Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Backend marked unhealthy | Health endpoint returns an unexpected status | Test the endpoint directly |
| Connection timeout | Firewall or routing issue | Verify network connectivity |
| TCP check succeeds but application fails | Application accepts connections but cannot serve requests | Use an application-level check |
| Intermittent unhealthy status | Resource pressure or unstable dependencies | Inspect CPU, memory, and application logs |
| Health check returns 404 | Incorrect endpoint path | Verify the configured path |
| Health check returns 403 | Authentication or access restrictions | Configure suitable probe access |
| TLS health check fails | Certificate or protocol mismatch | Verify TLS configuration |
| Backend never becomes healthy | Incorrect port, threshold, or probe configuration | Inspect health check settings |
| Frequent container restarts | Incorrect liveness check | Review liveness endpoint and thresholds |
| Pod receives no traffic | Readiness probe failing | Inspect Pod events and readiness endpoint |
| Slow application startup | Startup check not configured appropriately | Configure a startup probe |
| Dependency outage causes restart loops | Dependencies included in liveness checks | Separate liveness and readiness logic |
| Health checks overload application | Probe interval too short or expensive endpoint | Simplify endpoint and adjust frequency |
| Backend receives traffic during shutdown | Readiness propagation delay | Coordinate draining and graceful shutdown |

# 🗁 Health Check Best Practices

* Use application-level checks when port availability is insufficient.
* Keep health endpoints lightweight.
* Separate liveness from readiness.
* Use startup probes for applications with slow initialization.
* Avoid restarting applications because of temporary external dependency failures.
* Configure realistic intervals and timeouts.
* Use healthy and unhealthy thresholds appropriate to the workload.
* Test health endpoints under resource pressure.
* Ensure monitoring probes can reach the backend.
* Verify firewall and network policies.
* Configure graceful shutdown and connection draining.
* Monitor health state transitions.
* Avoid exposing sensitive diagnostic information.
* Test backend recovery, not only failure detection.
* Document probe behavior and expected responses.

# 🗁 Practical Lab: Implement Application Health Checks

This lab creates an Express application with separate liveness and readiness endpoints.

**Step 1: Create a Project**

```bash
mkdir health-check-lab
cd health-check-lab
npm init -y
```

Install Express:

```bash
npm install express
```

**Step 2: Create the Application**

Create `server.js`:

```javascript
const express = require("express");

const app = express();

let ready = false;

app.get("/", (req, res) => {
    res.json({
        message: "Application is running"
    });
});

app.get("/health/live", (req, res) => {
    res.status(200).json({
        status: "alive"
    });
});

app.get("/health/ready", (req, res) => {
    if (!ready) {
        return res.status(503).json({
            status: "not-ready"
        });
    }

    res.status(200).json({
        status: "ready"
    });
});

app.listen(3000, () => {
    console.log("Application listening on port 3000");

    setTimeout(() => {
        ready = true;
        console.log("Application is ready");
    }, 5000);
});
```

**Step 3: Start the Application**

```bash
node server.js
```

The application starts immediately but becomes ready after five seconds.

**Step 4: Test Liveness**

```bash
curl -i http://localhost:3000/health/live
```

Expected status:

```text
HTTP 200
```

**Step 5: Test Readiness Immediately**

Run this request during the first five seconds:

```bash
curl -i http://localhost:3000/health/ready
```

Expected status:

```text
HTTP 503
```

**Step 6: Test Readiness After Initialization**

After five seconds:

```bash
curl -i http://localhost:3000/health/ready
```

Expected status:

```text
HTTP 200
```

**Step 7: Inspect the Application**

```bash
curl -i http://localhost:3000/
```

**Step 8: Extend the Lab**

Add a simulated dependency check:

```javascript
let databaseAvailable = true;

app.get("/health/dependencies", (req, res) => {
    if (!databaseAvailable) {
        return res.status(503).json({
            status: "degraded",
            database: "unavailable"
        });
    }

    res.status(200).json({
        status: "healthy",
        database: "available"
    });
});
```

For a production application, replace the simulated variable with a real dependency check using an appropriate connection or lightweight health operation.

**Step 9: Test Failure Behavior**

Temporarily set:

```javascript
databaseAvailable = false;
```

Request:

```bash
curl -i http://localhost:3000/health/dependencies
```

Observe the response.

**Step 10: Review the Design**

Verify that:

* Liveness reports process health.
* Readiness reports traffic eligibility.
* Dependency health reports a separate operational condition.
* Temporary dependency failure does not automatically require a process restart.

**Lab Outcome**

You have implemented separate liveness, readiness, and dependency health endpoints and tested healthy and unhealthy application states.

# 🗁 Knowledge Check

1. What is a health check?
2. Why are health checks important for load balancing?
3. What is the difference between active and passive health checks?
4. How does a TCP health check work?
5. What is the limitation of ICMP health checks?
6. What is an HTTP health endpoint?
7. What is an HTTPS health check?
8. What is a liveness check?
9. What is a readiness check?
10. What is a startup check?
11. Why should liveness and readiness checks be separated?
12. What is a healthy threshold?
13. What is an unhealthy threshold?
14. How does the health check interval affect failure detection?
15. Why can an application be running but not ready?
16. How do health checks integrate with auto scaling?
17. How does AWS Elastic Load Balancing use health checks?
18. What is an Azure health probe?
19. How does Google Cloud use health checks?
20. What are Kubernetes HTTP, TCP, and exec probes?
21. Why should temporary database failures not automatically trigger application restarts?
22. What is graceful shutdown?
23. Why should health endpoints avoid exposing sensitive information?
24. How can an incorrect health check path cause backend failures?
25. Why should health check behavior be tested during recovery as well as failure?

# 🗁 Official Documentation

* [AWS Target Group Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
* [AWS Network Load Balancer Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html)
* [Azure Load Balancer Health Probes](https://learn.microsoft.com/azure/load-balancer/load-balancer-custom-probe-overview)
* [Azure Application Gateway Health Monitoring](https://learn.microsoft.com/azure/application-gateway/application-gateway-backend-health)
* [Google Cloud Health Checks](https://cloud.google.com/load-balancing/docs/health-checks)
* [Kubernetes Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
* [Kubernetes Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
* [Express.js Documentation](https://expressjs.com/)
* [NGINX Health Checks](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
