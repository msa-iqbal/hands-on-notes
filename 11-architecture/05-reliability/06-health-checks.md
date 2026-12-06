# Health Checks

Health checks are mechanisms used to determine whether an application, service, server, or infrastructure component is operating correctly.

They allow systems to identify unhealthy components and make informed operational decisions.

Health checks are commonly used in:

* Load balancers.
* Container orchestration platforms.
* Microservices.
* Distributed systems.
* Database clusters.
* Cloud infrastructure.
* Automatic failover systems.

For example, a load balancer can periodically check whether an application server is responding. If the server becomes unhealthy, the load balancer can stop forwarding new requests to it.

Health checks are fundamental to service availability, fault detection, and infrastructure reliability.

# 🗁 What Is a Health Check?

A health check is an automated evaluation that determines whether a component satisfies predefined operational conditions.

A health check may evaluate:

* Whether a process is running.
* Whether an application responds to requests.
* Whether a database connection is available.
* Whether required dependencies are accessible.
* Whether sufficient system resources are available.
* Whether the application can perform essential operations.

A health check usually produces a status such as:

| Status | Meaning |
|---|---|
| Healthy | Component is operating as expected |
| Unhealthy | Component cannot satisfy required conditions |
| Degraded | Component works but has reduced capability |
| Unknown | Health status cannot currently be determined |

The exact status model depends on the monitoring system or platform.

# 🗁 Why Health Checks Matter

A service can be running without being operationally healthy.

For example:

* A web server process is running, but its database connection is unavailable.
* An application responds, but its worker threads are blocked.
* A container is running, but the application inside it has failed.
* A server accepts connections, but it cannot process requests within an acceptable time.

Health checks help distinguish process availability from actual service functionality.

They are used to:

* Detect application failures.
* Remove unhealthy instances from traffic distribution.
* Support automatic failover.
* Improve service availability.
* Identify dependency failures.
* Monitor distributed applications.
* Support automated recovery.
* Provide operational visibility.

# 🗁 Health Check Architecture

A basic health-check architecture includes a monitored component and a monitoring mechanism.

```mermaid
flowchart TD
    A["Monitoring System"] --> B["Health Check Request"]
    B --> C["Application"]
    C --> D["Evaluate Internal State"]
    D --> E["Health Status"]
    E --> F["Monitoring System"]
    F --> G{"Healthy?"}
    G -->|Yes| H["Continue Normal Operations"]
    G -->|No| I["Alert or Recovery Action"]
```

The monitoring system periodically evaluates the application and receives a health status.

Depending on the architecture, the result may be used by a load balancer, orchestration platform, monitoring service, or failover controller.

# 🗁 Types of Health Checks

Health checks can be classified according to what they evaluate and how they interact with the monitored component.

Common types include:

* Liveness checks.
* Readiness checks.
* Startup checks.
* Application health checks.
* Dependency health checks.
* Infrastructure health checks.
* Synthetic health checks.
* Passive health checks.

# 🗁 Liveness Checks

A liveness check determines whether an application process is alive and capable of continuing to operate.

It answers:

**Is this application process still functioning?**

A failed liveness check may indicate:

* A deadlocked process.
* An application that is no longer making progress.
* A failed internal execution loop.
* A process that cannot recover from its current state.

In container orchestration, a failed liveness check may cause the platform to restart the affected container.

A liveness check should generally avoid depending on external services.

For example, if a database becomes temporarily unavailable, restarting every application instance because its liveness check cannot reach the database may make the incident worse.

# 🗁 Readiness Checks

A readiness check determines whether an application instance is prepared to receive production traffic.

It answers:

**Can this application instance safely handle requests now?**

An application might be alive but not ready because:

* It is still initializing.
* Required configuration has not been loaded.
* Database connections are not established.
* Application dependencies are unavailable.
* Background initialization is incomplete.
* The instance is shutting down.

When a readiness check fails, a traffic manager or orchestration platform can stop sending new requests to that instance without necessarily restarting it.

# 🗁 Liveness vs Readiness

Liveness and readiness checks serve different purposes.

| Aspect | Liveness | Readiness |
|---|---|---|
| Main question | Is the process functioning? | Can it receive traffic? |
| Primary purpose | Detect unrecoverable process problems | Control traffic eligibility |
| Failure response | May trigger restart | Usually removes instance from traffic |
| External dependencies | Generally avoided | May evaluate required dependencies |
| Example | Event loop is responsive | Database connection is available |

A common mistake is implementing both checks with identical logic.

This can cause unnecessary restarts when a dependency is temporarily unavailable.

# 🗁 Startup Checks

A startup check determines whether an application has completed its initialization process.

It is particularly useful for applications that require significant startup time.

Examples include:

* Loading large configuration files.
* Initializing machine learning models.
* Establishing database connections.
* Running database migrations.
* Loading application metadata.
* Performing initial cache preparation.

A startup check prevents the system from interpreting normal initialization time as an application failure.

In Kubernetes, a startup probe can delay the evaluation of liveness and readiness probes until startup succeeds.

# 🗁 Application Health Checks

Application health checks evaluate whether the application itself can perform its intended responsibilities.

For a web application, a health endpoint might verify:

* The HTTP server is responding.
* The application runtime is operational.
* Required configuration is available.
* Critical internal components are initialized.

Example endpoint:

```http
GET /health
```

Possible response:

```json
{
  "status": "healthy",
  "service": "api",
  "timestamp": "2026-12-02T09:00:00Z"
}
```

The response should expose only information appropriate for its intended audience.

Public health endpoints should not reveal credentials, internal network details, or sensitive infrastructure information.

# 🗁 Dependency Health Checks

Dependency health checks evaluate whether external services required by an application are available.

Common dependencies include:

* Databases.
* Message brokers.
* Cache servers.
* Authentication providers.
* External APIs.
* Object storage.
* Search services.

For example, an application may check whether it can establish a connection to its database.

A dependency check can return a status for each important dependency:

```json
{
  "status": "degraded",
  "dependencies": {
    "database": "healthy",
    "cache": "healthy",
    "message_broker": "unhealthy"
  }
}
```

Dependency checks should distinguish between critical and optional services.

An unavailable optional reporting service should not necessarily make the entire application unavailable.

# 🗁 Infrastructure Health Checks

Infrastructure health checks evaluate the operational condition of underlying resources.

Examples include:

* CPU utilization.
* Memory availability.
* Disk capacity.
* Disk I/O performance.
* Network connectivity.
* Filesystem availability.
* Hardware status.
* Operating system responsiveness.

Infrastructure health checks help identify resource-related problems that can affect application performance.

For example, a server may still respond to HTTP requests while disk exhaustion prevents it from processing new operations.

# 🗁 Synthetic Health Checks

Synthetic health checks simulate user interactions or application operations to verify that a service works from an external perspective.

Examples include:

* Opening a website.
* Logging in with a test account.
* Requesting an API endpoint.
* Searching for a product.
* Completing a test transaction.
* Verifying that a checkout workflow works.

A synthetic check can detect failures that a simple process-level health check cannot identify.

For example, the web server may return HTTP 200 while the checkout process is broken.

Synthetic monitoring should use controlled test data and avoid unintended production transactions.

# 🗁 Active Health Checks

Active health checks are initiated by a monitoring component.

The monitoring system periodically sends requests to a target and evaluates its responses.

```mermaid
sequenceDiagram
    participant M as Monitor
    participant A as Application

    loop Health Check Interval
        M->>A: Health Check Request
        A-->>M: Health Status
        M->>M: Evaluate Result
    end
```

Examples include:

* HTTP endpoint checks.
* TCP connection checks.
* Database connectivity checks.
* ICMP reachability checks.

Active checks are useful because they provide explicit and repeatable observations.

# 🗁 Passive Health Checks

Passive health checks evaluate the results of normal production traffic instead of sending dedicated health-check requests.

For example, a load balancer may observe:

* Connection failures.
* HTTP 5xx responses.
* Request timeouts.
* Repeated upstream errors.
* Abnormally high response times.

If a server repeatedly fails real requests, the load balancer may classify it as unhealthy.

Passive checks can reveal problems that occur during actual workloads.

However, they may not detect an idle service failure until traffic reaches the affected component.

# 🗁 HTTP Health Check Endpoints

HTTP endpoints are commonly used to expose application health information.

Example:

```http
GET /health/live
GET /health/ready
GET /health/startup
```

A simple Node.js implementation using Express:

```javascript
import express from "express";

const app = express();

app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive",
  });
});

app.get("/health/ready", async (req, res) => {
  const ready = await checkApplicationReadiness();

  if (!ready) {
    return res.status(503).json({
      status: "not_ready",
    });
  }

  res.status(200).json({
    status: "ready",
  });
});

async function checkApplicationReadiness() {
  // Replace with actual readiness validation.
  return true;
}

app.listen(3000);
```

The liveness endpoint verifies that the process can respond.

The readiness endpoint verifies that the application is prepared to receive traffic.

These endpoints should have bounded execution time and predictable behavior.

# 🗁 Health Check Intervals

A health-check interval defines how frequently a monitoring system evaluates a component.

For example:

* Every 5 seconds.
* Every 10 seconds.
* Every 30 seconds.
* Every 60 seconds.

The appropriate interval depends on:

* Service criticality.
* Failure detection requirements.
* Monitoring overhead.
* Infrastructure capacity.
* Network conditions.
* Expected recovery behavior.

Very frequent checks can create unnecessary load.

Very infrequent checks can delay failure detection.

# 🗁 Failure Thresholds

A failure threshold determines how many unsuccessful checks are required before a component is classified as unhealthy.

For example, a monitoring system might require three consecutive failures before marking an application unhealthy.

Thresholds help reduce reactions to temporary network delays or isolated errors.

A simplified decision process:

```mermaid
flowchart TD
    A["Health Check"] --> B{"Check Successful?"}
    B -->|Yes| C["Reset Failure Counter"]
    B -->|No| D["Increase Failure Counter"]
    D --> E{"Threshold Reached?"}
    E -->|No| A
    E -->|Yes| F["Mark Component Unhealthy"]
    F --> G["Trigger Configured Action"]
```

Thresholds should be selected according to service behavior and acceptable detection time.

# 🗁 Health Check Timeouts

A health-check timeout defines how long the monitoring system waits for a response.

If the component does not respond within that period, the check may be classified as unsuccessful.

For example:

* Health-check interval: 10 seconds.
* Response timeout: 3 seconds.
* Failure threshold: 3 consecutive failures.

The monitoring system can use these settings to determine when to classify a component as unhealthy.

Timeouts must account for normal service latency.

An excessively short timeout can produce false failures during temporary load spikes.

# 🗁 Health Check State Transitions

A monitored component can move between different health states.

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Healthy: Successful Check
    Unknown --> Unhealthy: Failed Checks
    Healthy --> Unhealthy: Failure Threshold Reached
    Unhealthy --> Healthy: Recovery Confirmed
    Healthy --> Degraded: Reduced Capability
    Degraded --> Healthy: Normal Operation
    Degraded --> Unhealthy: Critical Failure
    Unhealthy --> Degraded: Partial Recovery
```

Health-state transitions should be observable and recorded.

This makes it easier to investigate incidents and understand how the system reacted.

# 🗁 Health Checks in Load Balancers

Load balancers use health checks to determine which application instances are eligible to receive traffic.

For example, a load balancer may monitor three application servers.

```mermaid
flowchart TD
    A["Client Requests"] --> B["Load Balancer"]
    B --> C["Health Check"]
    C --> D["Server A: Healthy"]
    C --> E["Server B: Unhealthy"]
    C --> F["Server C: Healthy"]
    B --> G["Route Traffic"]
    G --> D
    G --> F
```

The load balancer stops sending new traffic to Server B while continuing to use healthy instances.

When Server B recovers and passes the configured checks, it may become eligible for traffic again.

# 🗁 Health Checks in Kubernetes

Kubernetes supports three primary probe types:

* Liveness probes.
* Readiness probes.
* Startup probes.

A simplified configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-server
spec:
  containers:
    - name: api
      image: example/api:latest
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

**Startup probe**

Determines whether the application has completed startup.

**Liveness probe**

Determines whether the container should be restarted.

**Readiness probe**

Determines whether the container should receive traffic.

Kubernetes supports additional probe mechanisms, including TCP socket and command-based checks.

# 🗁 Health Checks in Microservices

Microservices architectures contain multiple independently deployed services.

Each service may depend on several other services.

For example:

```mermaid
flowchart TD
    A["API Gateway"] --> B["User Service"]
    A --> C["Order Service"]
    C --> D["Payment Service"]
    C --> E["Inventory Service"]
    B --> F["User Database"]
    D --> G["Payment Provider"]
    E --> H["Inventory Database"]
```

Health checks help identify which services are operational and which dependencies are unavailable.

However, dependency failures should not automatically cause every dependent service to become unhealthy.

For example, if a payment provider is unavailable, the order service may still be capable of accepting orders while temporarily marking payment processing as degraded.

Health checks should represent actual service capabilities rather than simply reporting the status of every connected system.

# 🗁 Health Checks and Failover

Health checks provide information that failover mechanisms can use to determine whether a primary component should remain active.

A typical relationship is:

```mermaid
flowchart TD
    A["Primary Component"] --> B["Health Monitoring"]
    B --> C{"Primary Healthy?"}
    C -->|Yes| D["Continue Normal Operations"]
    C -->|No| E["Evaluate Failover Conditions"]
    E --> F["Select Alternative"]
    F --> G["Activate Alternative"]
    G --> H["Validate Service"]
```

Health checks alone do not guarantee safe failover.

Stateful systems may also require quorum, fencing, replication validation, and protection against split-brain conditions.

# 🗁 False Positives and False Negatives

Health-check accuracy is important because incorrect classifications can cause unnecessary operational actions.

**False Positive**

A healthy component is incorrectly classified as unhealthy.

Possible causes:

* Temporary network congestion.
* Aggressive timeout settings.
* Monitoring service failure.
* Short-lived resource contention.
* Excessively strict response requirements.

Consequences:

* Unnecessary traffic removal.
* Unnecessary application restarts.
* Unnecessary failover.
* Reduced available capacity.

**False Negative**

An unhealthy component is incorrectly classified as healthy.

Possible causes:

* Health endpoint checks only the HTTP server.
* Critical dependencies are ignored.
* The application returns success despite internal failures.
* Health checks do not test meaningful operations.

Consequences:

* Requests reach broken components.
* Application errors continue.
* Failures remain undetected.
* Recovery is delayed.

A good health-check strategy minimizes both types of errors.

# 🗁 Health Check Security

Health-check endpoints can expose operational information about an application.

Important security practices include:

* Avoid exposing credentials or secrets.
* Avoid returning detailed internal infrastructure information publicly.
* Restrict administrative health operations.
* Use authentication where appropriate.
* Protect sensitive management endpoints.
* Prevent health-check endpoints from performing destructive operations.
* Rate-limit externally accessible endpoints when necessary.

Health endpoints should provide enough information for monitoring without exposing unnecessary implementation details.

# 🗁 Common Health Check Anti-Patterns

| Anti-Pattern | Problem |
|---|---|
| Checking only whether a process exists | Does not prove the application is functional |
| Using identical liveness and readiness logic | Can trigger unnecessary restarts |
| Checking every dependency in liveness | Temporary dependency failures can cause restart loops |
| Extremely short timeouts | Creates false unhealthy states |
| Excessively long intervals | Delays failure detection |
| No failure thresholds | Temporary failures trigger unnecessary actions |
| Returning HTTP 200 for every condition | Hides actual application failures |
| Exposing sensitive diagnostic details | Creates security risks |
| Health checks with expensive database queries | Adds unnecessary system load |
| No monitoring of health transitions | Makes incidents harder to investigate |

# 🗁 Health Check Best Practices

* Define separate liveness, readiness, and startup checks when appropriate.
* Ensure each check has a clear operational purpose.
* Keep health endpoints lightweight.
* Use bounded response times.
* Configure sensible intervals and failure thresholds.
* Distinguish critical dependencies from optional dependencies.
* Avoid unnecessary application restarts.
* Monitor health-state transitions.
* Test checks during realistic failure scenarios.
* Protect sensitive health information.
* Ensure health checks represent actual service capabilities.
* Document how monitoring systems respond to unhealthy states.

# 🗁 Health Check Metrics

Useful metrics include:

| Metric | Description |
|---|---|
| Health Check Success Rate | Percentage of successful checks |
| Health Check Failure Count | Number of unsuccessful checks |
| Response Time | Time required to complete a health check |
| Detection Time | Time required to identify an unhealthy component |
| Unhealthy Duration | Time a component remains unhealthy |
| Recovery Time | Time required to return to a healthy state |
| False Positive Rate | Frequency of healthy components being marked unhealthy |
| False Negative Rate | Frequency of unhealthy components being marked healthy |

These metrics help evaluate the effectiveness of health monitoring.

# 🗁 Health Check Implementation Checklist

**Design**

* [ ] Health-check requirements are documented.
* [ ] Liveness and readiness responsibilities are separated.
* [ ] Startup behavior is considered.
* [ ] Critical dependencies are identified.
* [ ] Health states are clearly defined.

**Configuration**

* [ ] Health endpoints are implemented.
* [ ] Check intervals are configured.
* [ ] Timeouts are configured.
* [ ] Failure thresholds are configured.
* [ ] Monitoring actions are documented.

**Reliability**

* [ ] False-positive scenarios are tested.
* [ ] Dependency failures are tested.
* [ ] Recovery behavior is verified.
* [ ] Load balancer integration is tested.
* [ ] Failover integration is validated.

**Security and Operations**

* [ ] Sensitive information is protected.
* [ ] Health transitions are logged.
* [ ] Alerts are configured.
* [ ] Health metrics are monitored.
* [ ] Operational procedures are documented.

# 🗁 Summary

Health checks determine whether applications, services, and infrastructure components are operating correctly.

They are essential for automated monitoring, traffic management, orchestration, and failover.

Important concepts include:

* Liveness checks.
* Readiness checks.
* Startup checks.
* Application and dependency checks.
* Infrastructure checks.
* Synthetic monitoring.
* Active and passive checks.
* Failure thresholds.
* Health-state transitions.
* False positives and false negatives.

A reliable health-check implementation must evaluate meaningful service conditions, use appropriate thresholds, avoid unnecessary recovery actions, and provide accurate information to the systems responsible for maintaining availability.
