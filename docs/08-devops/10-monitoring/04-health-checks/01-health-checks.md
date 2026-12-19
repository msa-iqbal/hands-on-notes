# Health Checks

Health checks are mechanisms used to determine whether an application, service, container, or infrastructure component is operating correctly.

They help monitoring systems, load balancers, container platforms, and orchestration tools identify unhealthy components and take appropriate actions.

A service can be running without being healthy. For example, a web server process may still be active while its database connection is unavailable or its application dependencies are failing.

Health checks provide a way to detect these conditions automatically.

They are essential for reliable application deployments, automated recovery, load balancing, and production monitoring.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What health checks are.
* Why health checks are important.
* Different types of health checks.
* How HTTP health endpoints work.
* The difference between process health and application health.
* How health checks integrate with Docker and Kubernetes.
* How load balancers use health checks.
* How to design reliable health-check endpoints.
* Common health-check failures.
* Production health-check best practices.

# 🗁 Understanding Health Checks

### 🖆 What Is a Health Check?

A health check is a test that determines whether a component is functioning as expected.

It can inspect:

* Application process status.
* HTTP endpoint availability.
* Database connectivity.
* Cache availability.
* Message broker connectivity.
* Disk and memory availability.
* External service dependencies.
* Application initialization status.

Health checks commonly return a status indicating whether the component is healthy, unhealthy, or still initializing.

### 🖆 Why Health Checks Matter

Without health checks, infrastructure systems may continue sending traffic to applications that cannot successfully process requests.

Health checks help systems:

* Detect application failures.
* Identify unavailable dependencies.
* Remove unhealthy instances from traffic.
* Restart failed containers.
* Coordinate application startup.
* Verify deployment readiness.
* Reduce service downtime.
* Support automated recovery.

### 🖆 Example Scenario

Consider an application architecture:

```text
                 Load Balancer
                       |
          +------------+------------+
          |            |            |
       App-01        App-02        App-03
          |            |            |
          +------------+------------+
                       |
                   Database
```

Suppose App-02 experiences a database connection failure.

Its process remains active, but it cannot serve normal application requests.

A suitable health check detects the failure and informs the load balancer that App-02 should not receive traffic.

The other healthy instances continue serving requests.

# 🗁 Types of Health Checks

### 🖆 Process Health Check

A process health check verifies whether the application process is running.

Examples:

```bash
pgrep -f node
```

Or:

```bash
systemctl is-active nginx
```

Process health checks are simple and inexpensive.

However, a running process does not necessarily mean the application is functioning correctly.

### 🖆 HTTP Health Check

An HTTP health check sends an HTTP request to a dedicated application endpoint.

Example:

```http
GET /health HTTP/1.1
Host: example.com
```

Possible response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "status": "healthy"
}
```

HTTP health checks are commonly used by load balancers, monitoring systems, and orchestration platforms.

### 🖆 TCP Health Check

A TCP health check verifies whether a connection can be established to a specified port.

Example:

```bash
nc -zv localhost 5432
```

This checks whether a TCP connection can be established to PostgreSQL on port 5432.

A successful TCP connection does not guarantee that the application protocol or database operations are working correctly.

### 🖆 Dependency Health Check

A dependency health check verifies whether an application can communicate with important external components.

Examples:

* Database connection.
* Redis connection.
* Message queue availability.
* Object storage connectivity.
* Required external API availability.

A dependency check should verify only dependencies that are important to the application's ability to operate.

### 🖆 Synthetic Health Check

Synthetic health checks simulate user interactions or application operations.

Examples:

* Opening a login page.
* Authenticating with a test account.
* Performing a search.
* Creating a test transaction.
* Retrieving application data.

Synthetic monitoring can detect problems that simple process and HTTP checks cannot identify.

# 🗁 Health Check Endpoints

### 🖆 What Is a Health Endpoint?

A health endpoint is an application route specifically designed to report application health.

Common endpoint names include:

```text
/health
/healthz
/health/live
/health/ready
/status
```

The endpoint should provide a predictable response and avoid exposing sensitive internal information.

### 🖆 Basic Health Endpoint

Example using Express:

```javascript
import express from "express";

const app = express();

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy",
    timestamp: new Date().toISOString()
  });
});

app.listen(3000, () => {
  console.log("Server listening on port 3000");
});
```

Test the endpoint:

```bash
curl -i http://localhost:3000/health
```

Expected response:

```json
{
  "status": "healthy",
  "timestamp": "2026-11-29T10:00:00.000Z"
}
```

The timestamp is illustrative.

### 🖆 Health Endpoint Design

A good health endpoint should:

* Respond quickly.
* Return appropriate HTTP status codes.
* Avoid expensive operations.
* Avoid exposing credentials or secrets.
* Use consistent response formats.
* Distinguish application availability from dependency readiness.
* Handle dependency failures gracefully.

### 🖆 HTTP Status Codes

Common health-check responses:

| HTTP Status | Meaning |
|---|---|
| 200 OK | Health check successful |
| 204 No Content | Successful check without a response body |
| 429 Too Many Requests | Request rate limited |
| 500 Internal Server Error | Internal application failure |
| 502 Bad Gateway | Upstream service failure |
| 503 Service Unavailable | Service temporarily unavailable |
| 504 Gateway Timeout | Upstream operation timed out |

For conventional health endpoints, HTTP 200 generally indicates success, while a non-2xx response indicates failure.

The exact interpretation depends on the health-check consumer.

# 🗁 Health Check Architecture

### 🖆 Application Health Flow

```mermaid
flowchart TD
    A[Monitoring System] --> B[Health Endpoint]
    B --> C{Application Operational?}
    C -->|Yes| D[Return HTTP 200]
    C -->|No| E[Return HTTP 503]
    D --> F[Mark Instance Healthy]
    E --> G[Mark Instance Unhealthy]
    G --> H[Remove from Traffic or Trigger Recovery]
```

### 🖆 Infrastructure Health Monitoring

Health checks can operate at different infrastructure layers.

| Layer | Example |
|---|---|
| Process | Node.js process running |
| Network | TCP port reachable |
| Application | HTTP endpoint responding |
| Dependency | Database connection successful |
| Business operation | Transaction processing successful |
| User experience | Login workflow completes |

Using multiple layers provides a more complete understanding of service health.

# 🗁 Health Checks in Docker

### 🖆 Docker HEALTHCHECK

Docker supports a `HEALTHCHECK` instruction in Dockerfiles.

It allows Docker to execute a command periodically to determine whether a container is healthy.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

HEALTHCHECK --interval=30s \
  --timeout=5s \
  --start-period=20s \
  --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]
```

### 🖆 HEALTHCHECK Options

| Option | Purpose |
|---|---|
| `--interval` | Time between checks |
| `--timeout` | Maximum time allowed for a check |
| `--start-period` | Startup grace period |
| `--start-interval` | Interval during startup, where supported |
| `--retries` | Consecutive failures before unhealthy status |

### 🖆 Docker Health Status

Docker health status can include:

* Starting.
* Healthy.
* Unhealthy.

Inspect a container:

```bash
docker inspect \
  --format='{{json .State.Health}}' \
  my-container
```

View container status:

```bash
docker ps
```

Inspect health-check history:

```bash
docker inspect my-container
```

### 🖆 Docker Compose Health Check

Example:

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"

    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
```

Docker Compose can use health-check results to determine container health and coordinate service dependencies when configured with the appropriate dependency conditions.

### 🖆 Important Docker Behavior

A Docker health check does not automatically restart an unhealthy container.

The health status is reported by Docker, but restart policies primarily respond to container process termination.

Automated remediation requires an orchestrator or an additional monitoring and recovery mechanism.

# 🗁 Health Checks in Kubernetes

### 🖆 Kubernetes Probe Types

Kubernetes provides three main probe types:

* Liveness probe.
* Readiness probe.
* Startup probe.

Each probe serves a different operational purpose.

### 🖆 HTTP Probe Example

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: web-application

spec:
  containers:
    - name: app
      image: nginx:latest

      ports:
        - containerPort: 80

      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10

      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
```

This example configures HTTP-based liveness and readiness probes.

### 🖆 Probe Configuration Options

| Option | Purpose |
|---|---|
| `initialDelaySeconds` | Delay before probing begins |
| `periodSeconds` | Time between probes |
| `timeoutSeconds` | Maximum probe duration |
| `successThreshold` | Consecutive successes required |
| `failureThreshold` | Consecutive failures allowed |

Other supported probe mechanisms include TCP sockets and execution commands. Kubernetes also supports gRPC probes for compatible applications.

### 🖆 Probe Failure Behavior

| Probe | Failure Behavior |
|---|---|
| Liveness | Container may be restarted |
| Readiness | Pod is marked not ready |
| Startup | Liveness and readiness checks are held back until startup succeeds |

Kubernetes uses these probe results to manage application availability and recovery.

# 🗁 Health Check Monitoring

### 🖆 Prometheus Blackbox Exporter

The Prometheus Blackbox Exporter can monitor external endpoints using probes such as:

* HTTP.
* HTTPS.
* TCP.
* DNS.
* ICMP.
* gRPC.

Example Prometheus configuration:

```yaml
scrape_configs:
  - job_name: blackbox-http
    metrics_path: /probe

    params:
      module: [http_2xx]

    static_configs:
      - targets:
          - https://example.com
          - https://api.example.com/health

    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target

      - source_labels: [__param_target]
        target_label: instance

      - target_label: __address__
        replacement: blackbox-exporter:9115
```

The Blackbox Exporter performs the probe and exposes its results as Prometheus metrics.

### 🖆 Important Blackbox Metrics

Common metrics include:

| Metric | Purpose |
|---|---|
| `probe_success` | Indicates whether a probe succeeded |
| `probe_duration_seconds` | Measures probe duration |
| `probe_http_status_code` | Reports HTTP response status |
| `probe_dns_lookup_time_seconds` | Measures DNS lookup duration |
| `probe_ssl_earliest_cert_expiry` | Reports the earliest certificate expiry time |

### 🖆 Prometheus Health Alert

Example alert rule:

```yaml
groups:
  - name: application-health
    rules:
      - alert: ApplicationEndpointDown
        expr: probe_success == 0
        for: 2m

        labels:
          severity: critical

        annotations:
          summary: Application endpoint is unavailable
          description: "The endpoint {{ $labels.instance }} is failing health checks."
```

This alert fires when a monitored endpoint continues failing for the configured period.

# 🗁 Health Checks and Load Balancers

### 🖆 Load Balancer Health Checks

Load balancers use health checks to determine whether backend servers can receive traffic.

For example:

```text
                  Load Balancer
                       |
             Health Check Requests
                       |
          +------------+------------+
          |            |            |
        App-01       App-02       App-03
        Healthy     Unhealthy     Healthy
          |                         |
          +-----------+-------------+
                      |
                 User Traffic
```

The load balancer excludes App-02 from normal traffic while it is unhealthy.

### 🖆 Health Check Configuration

Typical settings include:

* Health-check protocol.
* Health-check path.
* Backend port.
* Check interval.
* Timeout.
* Healthy threshold.
* Unhealthy threshold.
* Expected response codes.

### 🖆 Health Check Thresholds

Suppose a load balancer uses:

```text
Interval: 10 seconds
Timeout: 3 seconds
Unhealthy threshold: 3
Healthy threshold: 2
```

An instance becomes unhealthy after three consecutive failed checks.

It becomes healthy again after two consecutive successful checks.

Exact timing depends on the load balancer's scheduling and implementation.

# 🗁 Health Check Failure Scenarios

### 🖆 Application Process Running but Unresponsive

The process exists, but the application event loop is blocked or its request handlers are not responding.

A process-only check may report success.

An HTTP health check with a timeout can identify the problem.

### 🖆 Database Unavailable

The application server is running, but it cannot access its database.

A dependency-aware readiness check can identify this condition.

### 🖆 Network Failure

The application is functioning, but a network route, firewall, DNS resolver, or upstream connection is failing.

TCP, DNS, and HTTP checks can help isolate the failure.

### 🖆 Slow Startup

An application takes longer than expected to initialize.

If health checks begin too early, the platform may incorrectly mark it unhealthy.

Configure suitable startup grace periods or startup probes.

### 🖆 Dependency Overload

A database or external API becomes overloaded.

If every application instance checks the dependency aggressively, health checks can add more load to an already failing system.

Use bounded timeouts, sensible intervals, and carefully selected dependencies.

# 🗁 Health Check Best Practices

### 🖆 Keep Health Checks Lightweight

Health checks should execute quickly and consume minimal resources.

Avoid running expensive database queries or large business workflows on every health-check request.

### 🖆 Separate Liveness and Readiness

Use liveness to determine whether an application needs restarting.

Use readiness to determine whether an application should receive traffic.

Do not make every temporary dependency failure trigger a liveness failure.

### 🖆 Use Timeouts

Always configure reasonable timeouts for external dependency checks.

A health check that waits indefinitely can become a source of resource exhaustion.

### 🖆 Avoid Dependency Cascades

A health endpoint that checks every downstream service can create cascading failures.

For example, if a non-critical analytics service fails, a critical payment application should not necessarily become unavailable.

Check only dependencies that are essential to the specific health decision.

### 🖆 Protect Health Endpoints

Health endpoints should not expose:

* Database passwords.
* API tokens.
* Internal credentials.
* Sensitive configuration.
* Detailed stack traces.
* Private infrastructure information.

Use restricted access where detailed diagnostic endpoints are required.

### 🖆 Avoid Synchronized Probes

When many instances perform health checks at exactly the same time, they can create periodic load spikes.

Use appropriate scheduling and jitter where supported.

### 🖆 Monitor Health Check Reliability

Track:

* Probe success rate.
* Probe latency.
* Failure frequency.
* Recovery time.
* False-positive rate.

Review health-check behavior during deployments and incidents.

# 🗁 Practical Health Check Project

### 🖆 Project Objective

Create a Node.js application with a basic health endpoint and deploy it using Docker.

Configure a Docker health check and monitor the endpoint with Prometheus Blackbox Exporter.

### 🖆 Create the Application

Create `server.js`:

```javascript
import express from "express";

const app = express();

let ready = false;

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy"
  });
});

app.get("/health/ready", (req, res) => {
  if (!ready) {
    return res.status(503).json({
      status: "not_ready"
    });
  }

  res.status(200).json({
    status: "ready"
  });
});

app.listen(3000, () => {
  ready = true;
  console.log("Application listening on port 3000");
});
```

The example uses a simplified readiness flag. In a real application, readiness should reflect the actual initialization and dependency requirements.

### 🖆 Create Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY server.js ./

EXPOSE 3000

HEALTHCHECK --interval=30s \
  --timeout=5s \
  --start-period=10s \
  --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]
```

### 🖆 Build and Run

```bash
docker build -t health-check-app .
```

```bash
docker run -d \
  --name health-check-app \
  -p 3000:3000 \
  health-check-app
```

### 🖆 Test the Health Endpoint

```bash
curl -i http://localhost:3000/health
```

Test readiness:

```bash
curl -i http://localhost:3000/health/ready
```

Inspect Docker health:

```bash
docker inspect \
  --format='{{.State.Health.Status}}' \
  health-check-app
```

### 🖆 Expected Result

The application should:

* Start successfully.
* Return HTTP 200 from `/health`.
* Return HTTP 200 from `/health/ready` after initialization.
* Become healthy according to Docker's configured checks.
* Expose health information that can be monitored externally.

# 🗁 Key Takeaways

* Health checks determine whether applications and infrastructure components are functioning correctly.
* A running process is not necessarily a healthy application.
* HTTP, TCP, process, dependency, and synthetic checks serve different purposes.
* Health endpoints provide machine-readable application status.
* Docker supports health checks through the `HEALTHCHECK` instruction.
* Kubernetes provides liveness, readiness, and startup probes.
* Load balancers use health checks to avoid sending traffic to unhealthy instances.
* Prometheus Blackbox Exporter monitors external endpoints and network services.
* Health checks should be lightweight, predictable, and reliable.
* Liveness and readiness checks should represent different operational decisions.

# 🗁 Further Learning

* [Kubernetes Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
* [Dockerfile HEALTHCHECK](https://docs.docker.com/reference/dockerfile/#healthcheck)
* [Docker Compose Health Checks](https://docs.docker.com/reference/compose-file/services/#healthcheck)
* [Prometheus Blackbox Exporter](https://github.com/prometheus/blackbox_exporter)
* [Grafana Synthetic Monitoring](https://grafana.com/docs/grafana-cloud/testing/synthetic-monitoring/)
