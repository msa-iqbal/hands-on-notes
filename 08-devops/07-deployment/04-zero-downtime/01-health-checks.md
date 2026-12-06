# Health Checks

Health checks are automated mechanisms used to determine whether an application, service, container, or infrastructure component is functioning correctly.

They help deployment systems, orchestrators, load balancers, and monitoring platforms identify unhealthy instances and respond appropriately.

Health checks are particularly important for zero-downtime deployments because they prevent traffic from being sent to application instances that are not ready to serve requests.

# 🗁 Why Health Checks Matter

An application process running does not necessarily mean the application is healthy.

For example:

* The application may be unable to connect to its database.
* Required configuration may be missing.
* A dependency may be unavailable.
* The application may still be initializing.
* The process may be running but unable to respond.
* Background workers may have stopped processing jobs.

Health checks help detect these conditions.

### 🖆 Main Benefits

**Service availability**

Identify unhealthy application instances before they affect users.

**Deployment reliability**

Ensure new application versions are ready before receiving production traffic.

**Automatic recovery**

Allow orchestration platforms to restart failed containers or replace unhealthy instances.

**Load balancing**

Prevent traffic from reaching instances that cannot serve requests.

**Incident detection**

Expose application failures through monitoring and alerting systems.

**Zero-downtime deployment**

Ensure that replacement instances are ready before existing instances are removed.

# 🗁 Types of Health Checks

Different health checks evaluate different aspects of application behavior.

### 🖆 Process Health Check

Determines whether an application process is running.

Example:

```bash
pgrep -f "node server.js"
```

A process check can detect whether the process exists, but it does not guarantee that the application can handle requests.

### 🖆 HTTP Health Check

Sends an HTTP request to an application endpoint and checks the response.

Example:

```bash
curl -f http://localhost:3000/health
```

A successful response usually indicates that the endpoint considers the application healthy.

### 🖆 TCP Health Check

Checks whether a network connection can be established to a service port.

Example:

```bash
nc -z localhost 3000
```

A successful TCP connection indicates that something is accepting connections on the port.

It does not prove that application-level operations are functioning correctly.

### 🖆 Dependency Health Check

Checks whether required external dependencies are available.

Examples include:

* PostgreSQL.
* Redis.
* Message brokers.
* External APIs.
* Object storage.

### 🖆 Synthetic Health Check

Simulates a real user operation to verify that an important application workflow works correctly.

Examples:

* Authenticate a test account.
* Retrieve a product.
* Create a test order.
* Verify a payment sandbox transaction.

Synthetic checks can detect problems that simple process or HTTP checks cannot identify.

# 🗁 Health Check Endpoints

An application can expose dedicated endpoints for health monitoring.

Common endpoint names include:

```text
/health
/health/live
/health/ready
/health/startup
```

These endpoints should provide consistent status information and avoid exposing sensitive application details.

### 🖆 Basic Health Endpoint

Example using Express.js:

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
    console.log("Server running on port 3000");
});
```

Test the endpoint:

```bash
curl http://localhost:3000/health
```

Example response:

```json
{
  "status": "healthy",
  "timestamp": "2026-11-29T10:00:00.000Z"
}
```

A basic endpoint only confirms that the application can respond. It does not necessarily validate its dependencies or ability to serve production traffic.

# 🗁 Health Check Response Codes

HTTP status codes communicate health-check results.

### 🖆 HTTP 200 OK

Indicates that the checked condition is successful.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "healthy"
}
```

### 🖆 HTTP 503 Service Unavailable

Indicates that the application or checked service is temporarily unable to handle requests.

Example:

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json

{
  "status": "unavailable"
}
```

### 🖆 Choosing Status Codes

| Status Code | Meaning | Typical Health-Check Usage |
|---|---|---|
| 200 | OK | Health condition satisfied |
| 204 | No Content | Successful check without a response body |
| 500 | Internal Server Error | Unexpected health-check failure |
| 503 | Service Unavailable | Service cannot currently handle requests |

The exact interpretation depends on the health-check implementation and the monitoring system.

# 🗁 Health Checks in Node.js

A Node.js application can implement health endpoints for different operational requirements.

### 🖆 Basic Application Health

```javascript
import express from "express";

const app = express();

app.get("/health", (req, res) => {
    res.status(200).json({
        status: "healthy"
    });
});

app.listen(3000);
```

### 🖆 Database Connectivity Check

Example using PostgreSQL:

```javascript
import express from "express";
import pg from "pg";

const { Pool } = pg;

const app = express();

const pool = new Pool({
    connectionString: process.env.DATABASE_URL
});

app.get("/health/database", async (req, res) => {
    try {
        await pool.query("SELECT 1");

        res.status(200).json({
            status: "healthy",
            database: "connected"
        });
    } catch (error) {
        res.status(503).json({
            status: "unavailable",
            database: "disconnected"
        });
    }
});

app.listen(3000);
```

This endpoint checks whether the application can execute a simple database query.

Avoid returning connection strings, credentials, SQL details, or internal exception messages to public clients.

### 🖆 Redis Connectivity Check

Example using a Redis client:

```javascript
import express from "express";
import { createClient } from "redis";

const app = express();

const redis = createClient({
    url: process.env.REDIS_URL
});

await redis.connect();

app.get("/health/redis", async (req, res) => {
    try {
        await redis.ping();

        res.status(200).json({
            status: "healthy",
            redis: "connected"
        });
    } catch {
        res.status(503).json({
            status: "unavailable",
            redis: "disconnected"
        });
    }
});

app.listen(3000);
```

For production applications, initialize dependencies and manage connection lifecycle explicitly rather than assuming they are always available.

# 🗁 Health Checks in Docker

Docker provides health-check functionality through the `HEALTHCHECK` instruction.

It allows Docker to periodically execute a command to evaluate container health.

### 🖆 Dockerfile Health Check

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

EXPOSE 3000

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --start-period=20s \
  --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]
```

### 🖆 HEALTHCHECK Parameters

**interval**

Specifies how frequently Docker executes the health-check command.

```dockerfile
--interval=30s
```

**timeout**

Specifies the maximum duration allowed for a check.

```dockerfile
--timeout=5s
```

**start-period**

Provides an initial startup period during which failures do not count toward the retry threshold.

```dockerfile
--start-period=20s
```

**retries**

Specifies how many consecutive failures are required before the container is considered unhealthy.

```dockerfile
--retries=3
```

### 🖆 Inspect Container Health

```bash
docker ps
```

The status may display:

```text
Up 2 minutes (healthy)
```

Inspect detailed health information:

```bash
docker inspect \
  --format='{{json .State.Health}}' \
  my-app
```

### 🖆 Docker Health States

| State | Meaning |
|---|---|
| Starting | Initial health-check period |
| Healthy | Latest check succeeded |
| Unhealthy | Required consecutive checks failed |

Docker records health status, but an unhealthy status does not automatically restart the container.

A restart policy responds to container termination, not merely to an unhealthy health-check result.

# 🗁 Health Checks in Docker Compose

Docker Compose supports health checks through the `healthcheck` configuration.

### 🖆 Compose Configuration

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

  database:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: example
      POSTGRES_DB: appdb

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U postgres -d appdb
      interval: 10s
      timeout: 5s
      retries: 5
```

### 🖆 Wait for Healthy Dependencies

Compose can use `depends_on` with the `service_healthy` condition.

```yaml
services:
  app:
    build: .
    depends_on:
      database:
        condition: service_healthy

  database:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: example
      POSTGRES_DB: appdb

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U postgres -d appdb
      interval: 10s
      timeout: 5s
      retries: 5
```

This allows Compose to wait for the database health check before starting the dependent application service.

The application should still implement connection retries because dependencies can become unavailable after startup.

# 🗁 Health Checks in Kubernetes

Kubernetes provides three primary probe types:

* Liveness probes.
* Readiness probes.
* Startup probes.

Each probe has a different responsibility.

### 🖆 Liveness Probe

Determines whether a container should be restarted because its application is no longer functioning correctly.

### 🖆 Readiness Probe

Determines whether a container is ready to receive traffic.

### 🖆 Startup Probe

Determines whether an application has completed its initial startup process.

### 🖆 Kubernetes Probe Configuration

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: my-app

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: my-app
          image: my-app:2.5.0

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
            initialDelaySeconds: 10
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
```

### 🖆 Probe Execution Order

When a startup probe is configured, Kubernetes waits for it to succeed before running the liveness and readiness probes.

```mermaid
flowchart TD
    A[Container Starts] --> B[Startup Probe]
    B --> C{Startup Successful?}
    C -->|No| D[Retry Startup Probe]
    D --> E{Failure Threshold Reached?}
    E -->|No| B
    E -->|Yes| F[Restart Container]
    C -->|Yes| G[Enable Liveness and Readiness Probes]
    G --> H[Liveness Probe]
    G --> I[Readiness Probe]
    H --> J{Liveness Successful?}
    J -->|No| F
    J -->|Yes| H
    I --> K{Readiness Successful?}
    K -->|No| L[Remove Pod from Ready Endpoints]
    K -->|Yes| M[Pod Can Receive Traffic]
    L --> I
    M --> I
```

# 🗁 Health Check Configuration Methods

Kubernetes supports several probe mechanisms.

### 🖆 HTTP GET Probe

Sends an HTTP GET request to a specified endpoint.

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000
  periodSeconds: 5
```

A successful HTTP response indicates that the readiness condition is satisfied.

### 🖆 TCP Socket Probe

Checks whether a TCP connection can be established.

```yaml
livenessProbe:
  tcpSocket:
    port: 3000
  initialDelaySeconds: 10
  periodSeconds: 10
```

This confirms that the port accepts connections, but not that application operations are working correctly.

### 🖆 Exec Probe

Executes a command inside the container.

```yaml
livenessProbe:
  exec:
    command:
      - sh
      - -c
      - test -f /tmp/app-healthy
  periodSeconds: 10
```

The command must exit with status code `0` for the probe to succeed.

### 🖆 gRPC Probe

Kubernetes can check applications that implement the standard gRPC health-checking protocol.

```yaml
livenessProbe:
  grpc:
    port: 50051
  initialDelaySeconds: 10
  periodSeconds: 10
```

This is useful for gRPC-based services that expose health status through the supported health-checking protocol.

# 🗁 Health Checks with Nginx

Nginx can participate in health-checking workflows by forwarding traffic to application endpoints and managing upstream availability.

### 🖆 Passive Health Checking

Open-source Nginx can use passive health checks through parameters such as `max_fails` and `fail_timeout`.

Example:

```nginx
upstream backend {
    server 127.0.0.1:3001 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=10s;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
    }
}
```

These parameters influence how Nginx handles unsuccessful attempts to communicate with upstream servers.

They do not provide a dedicated application readiness probe.

### 🖆 Active Health Checking

Active health checking periodically sends health-check requests to upstream servers.

Nginx Plus supports active health checks.

An illustrative configuration is:

```nginx
upstream backend {
    zone backend 64k;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;

    health_check uri=/health;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
    }
}
```

Active health-check capabilities and configuration depend on the Nginx edition and version.

# 🗁 Health Checks in Load Balancers

Load balancers use health checks to determine which application instances should receive traffic.

### 🖆 Load Balancer Workflow

```mermaid
flowchart TD
    A[Incoming Requests] --> B[Load Balancer]
    B --> C[Check Backend Health]
    C --> D{Backend Healthy?}
    D -->|Yes| E[Forward Request]
    D -->|No| F[Exclude Backend]
    E --> G[Application Instance]
    F --> H[Try Another Healthy Backend]
```

### 🖆 Example Backend Configuration

A load balancer may define:

```text
Backend: app-1
Health Endpoint: /health
Expected Status: 200

Backend: app-2
Health Endpoint: /health
Expected Status: 200

Backend: app-3
Health Endpoint: /health
Expected Status: 200
```

If `app-2` becomes unhealthy, the load balancer can stop sending new traffic to it.

When the instance becomes healthy again, it may be returned to service according to the load balancer's recovery policy.

# 🗁 Designing Effective Health Endpoints

A good health-check design distinguishes process availability from the application's ability to serve traffic.

### 🖆 Separate Health Responsibilities

Avoid using one complicated endpoint for every health-check purpose.

A useful endpoint structure is:

```text
/health/live
/health/ready
/health/startup
```

Each endpoint should have a clearly defined responsibility.

### 🖆 Keep Liveness Checks Lightweight

A liveness check should generally determine whether the application process can continue functioning.

It should not depend on every external service.

For example, if PostgreSQL becomes temporarily unavailable, restarting every application instance may make the outage worse.

### 🖆 Check Critical Dependencies for Readiness

Readiness checks can verify whether required dependencies are available before allowing an instance to receive traffic.

For example:

* Database connection.
* Required cache service.
* Essential initialization tasks.
* Critical internal services.

Avoid checking every optional dependency if its failure does not prevent the application from serving requests.

### 🖆 Apply Timeouts

Health checks should complete within a predictable amount of time.

Unbounded health-check requests can consume resources and create additional failures during incidents.

### 🖆 Avoid Expensive Operations

Health checks should not execute heavy database queries or expensive business workflows repeatedly.

Use lightweight checks that accurately represent the intended health condition.

### 🖆 Protect Internal Health Endpoints

Restrict access when health endpoints expose operational information.

Public health endpoints should reveal only minimal information.

# 🗁 Health Checks and Zero-Downtime Deployment

Health checks are essential when replacing application instances without interrupting users.

### 🖆 Deployment Sequence

A rolling deployment may follow this sequence:

1. Start a new application instance.
2. Wait for its startup probe to succeed.
3. Wait for its readiness probe to succeed.
4. Add the instance to available traffic.
5. Remove an old instance from service.
6. Terminate the old instance gracefully.
7. Repeat until all instances are updated.

### 🖆 Kubernetes Rolling Deployment Configuration

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-app

spec:
  replicas: 3

  strategy:
    type: RollingUpdate

    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

  selector:
    matchLabels:
      app: my-app

  template:
    metadata:
      labels:
        app: my-app

    spec:
      containers:
        - name: my-app
          image: my-app:2.5.0

          ports:
            - containerPort: 3000

          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000
            periodSeconds: 5
            failureThreshold: 3
```

### 🖆 Deployment Strategy Parameters

**maxSurge**

Specifies the maximum number of Pods that can be created above the desired replica count during a rolling update.

```yaml
maxSurge: 1
```

**maxUnavailable**

Specifies the maximum number of Pods that can be unavailable during the update.

```yaml
maxUnavailable: 0
```

With three desired replicas, this configuration allows Kubernetes to create an additional Pod while keeping the desired existing capacity available.

Actual availability also depends on application startup, readiness behavior, cluster resources, and traffic routing.

# 🗁 Health Check Monitoring

Health-check results can be integrated with monitoring and alerting platforms.

### 🖆 Prometheus Metrics

An application can expose health-related metrics.

Example:

```text
app_health_status 1
database_health_status 1
redis_health_status 1
```

A value of `1` represents healthy, while `0` represents unhealthy.

The metrics should use stable labels and avoid high-cardinality identifiers.

### 🖆 Prometheus Alert Example

```yaml
groups:
  - name: application-health

    rules:
      - alert: ApplicationUnhealthy

        expr: app_health_status == 0

        for: 2m

        labels:
          severity: critical

        annotations:
          summary: Application health check failed
          description: Application health has remained unhealthy for two minutes.
```

### 🖆 Health Check Dashboard

A monitoring dashboard can display:

* Application health.
* Pod readiness.
* Container restart count.
* Database connectivity.
* Redis availability.
* Failed health checks.
* Health-check response duration.

This makes it easier to identify deployment-related problems.

# 🗁 Health Check Best Practices

### 🖆 Use Separate Liveness and Readiness Checks

Keep process recovery separate from traffic eligibility.

### 🖆 Configure Startup Probes for Slow Applications

Prevent slow initialization from triggering premature liveness failures.

### 🖆 Keep Checks Lightweight

Avoid expensive operations that place additional load on the application.

### 🖆 Set Appropriate Timeouts

Use realistic timeouts and retry thresholds based on application behavior.

### 🖆 Check Critical Dependencies

Use readiness checks to determine whether the application can serve its intended requests.

### 🖆 Avoid Dependency Cascades

Do not make liveness depend on every external service.

### 🖆 Test Health Endpoints

Verify successful and failed health-check behavior during development and staging.

### 🖆 Monitor Health-Check Failures

Connect health-check results to logs, metrics, dashboards, and alerts.

### 🖆 Use Graceful Recovery

Allow unhealthy instances to be removed from traffic before restarting or terminating them.

### 🖆 Avoid Sensitive Information

Never expose passwords, tokens, connection strings, or detailed internal exceptions through health endpoints.

# 🗁 Practical Exercises

### 🖆 Exercise: Build an Express Health Endpoint

1. Create a Node.js application.
2. Add an HTTP `/health` endpoint.
3. Return an appropriate status code.
4. Add a database connectivity check.
5. Test successful and failed dependency conditions.
6. Verify the response using `curl`.

### 🖆 Exercise: Configure Docker Health Checks

1. Create a Dockerfile for the application.
2. Add a `HEALTHCHECK` instruction.
3. Build the Docker image.
4. Start a container.
5. Inspect its health status.
6. Stop the application process.
7. Observe the unhealthy state.
8. Document the results.

### 🖆 Exercise: Configure Kubernetes Probes

1. Create a Kubernetes Deployment.
2. Configure a startup probe.
3. Configure a liveness probe.
4. Configure a readiness probe.
5. Deploy the application.
6. Inspect Pod status.
7. Simulate a readiness failure.
8. Observe traffic eligibility.
9. Simulate a liveness failure.
10. Observe container restart behavior.

### 🖆 Exercise: Health Checks with Docker Compose

1. Create an application service.
2. Add a PostgreSQL service.
3. Configure PostgreSQL health checks.
4. Configure application dependency conditions.
5. Start the Compose project.
6. Inspect service health.
7. Simulate a database failure.
8. Verify application behavior.

### 🖆 Exercise: Zero-Downtime Deployment

1. Create a Kubernetes Deployment with three replicas.
2. Configure readiness probes.
3. Set `maxSurge: 1`.
4. Set `maxUnavailable: 0`.
5. Deploy a new application version.
6. Monitor Pod readiness.
7. Observe the rolling update.
8. Verify that healthy instances continue serving traffic.

# 🗁 Key Takeaways

* Health checks determine whether applications and services are functioning correctly.
* Process checks, HTTP checks, TCP checks, dependency checks, and synthetic checks serve different purposes.
* Health endpoints provide a consistent interface for monitoring systems.
* Docker supports health checks through the `HEALTHCHECK` instruction.
* Docker Compose supports health-check configuration and dependency conditions.
* Kubernetes provides startup, liveness, and readiness probes.
* Liveness determines whether a container should be restarted.
* Readiness determines whether a container should receive traffic.
* Startup probes protect applications with slow initialization.
* Load balancers use health checks to avoid unhealthy backends.
* Health checks are essential for reliable rolling deployments and zero-downtime delivery.
* Lightweight, well-designed health checks improve recovery and deployment reliability.
