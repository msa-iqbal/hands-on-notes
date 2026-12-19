# Health Checks

**Health Checks** are mechanisms used to determine whether an application or one of its components is operating correctly.

They allow infrastructure, orchestration platforms, load balancers, and monitoring systems to evaluate application health.

A backend application may be running as a process but still be unable to serve requests properly.

For example:

* The HTTP server is running, but the database is unavailable.
* The application cannot connect to Redis.
* A message broker connection has failed.
* A worker is stuck processing a job.
* The application has exhausted its available resources.
* The application is shutting down and should no longer receive traffic.

Health checks help detect these conditions and communicate the application's operational state.

# 🗁 Why Health Checks Matter

Health checks are essential for production reliability.

They help infrastructure systems:

* Detect application failures.
* Restart unhealthy containers.
* Remove unhealthy instances from load balancers.
* Verify application startup.
* Determine whether an instance can accept traffic.
* Monitor dependency availability.
* Support rolling deployments.
* Detect failures during shutdown.

Without health checks, infrastructure may continue sending traffic to an application that cannot successfully handle requests.

# 🗁 Types of Health Checks

Three commonly used health-check categories are:

* Liveness checks.
* Readiness checks.
* Startup checks.

Each serves a different purpose.

# 🗁 Liveness Checks

A **Liveness Check** determines whether an application is alive and should continue running.

If the application fails its liveness check repeatedly, an orchestrator such as Kubernetes may restart the container.

Example endpoint:

```http
GET /health/live
```

Response:

```json
{
  "status": "alive"
}
```

A simple Express implementation:

```typescript
import express from "express";

const app = express();

app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive",
  });
});
```

A liveness check should generally be lightweight.

It should not fail merely because an external dependency is temporarily unavailable.

For example, if PostgreSQL is temporarily unavailable but the application process itself is healthy, restarting the application repeatedly may make the situation worse.

# 🗁 Readiness Checks

A **Readiness Check** determines whether an application is ready to accept traffic.

An application may be alive but not ready.

For example:

* Database connections are not initialized.
* Required configuration has not been loaded.
* Application startup is incomplete.
* The application is shutting down.
* A required dependency is unavailable.

Example endpoint:

```http
GET /health/ready
```

Response:

```json
{
  "status": "ready"
}
```

Express implementation:

```typescript
let ready = false;
let shuttingDown = false;

app.get("/health/ready", (req, res) => {
  if (!ready || shuttingDown) {
    res.status(503).json({
      status: "not_ready",
    });

    return;
  }

  res.status(200).json({
    status: "ready",
  });
});
```

Set readiness after initialization:

```typescript
async function bootstrap(): Promise<void> {
  await initializeDatabase();
  await initializeRedis();

  ready = true;

  app.listen(3000);
}
```

When shutdown begins:

```typescript
shuttingDown = true;
ready = false;
```

Infrastructure can use readiness results to stop routing new traffic to an instance.

# 🗁 Startup Checks

A **Startup Check** determines whether an application has completed its initial startup process.

This is useful for applications that require significant initialization time.

Examples:

* Loading a large configuration.
* Connecting to multiple services.
* Loading machine-learning models.
* Performing startup initialization.
* Warming up application resources.

Example endpoint:

```http
GET /health/startup
```

Implementation:

```typescript
let startupComplete = false;

app.get("/health/startup", (req, res) => {
  if (!startupComplete) {
    res.status(503).json({
      status: "starting",
    });

    return;
  }

  res.status(200).json({
    status: "started",
  });
});
```

After startup:

```typescript
async function bootstrap(): Promise<void> {
  await initializeApplication();

  startupComplete = true;

  app.listen(3000);
}
```

A startup probe prevents an orchestrator from treating a slow-starting application as unhealthy before initialization has had sufficient time to complete.

# 🗁 Liveness vs Readiness vs Startup

| Characteristic | Liveness | Readiness | Startup |
| --- | --- | --- | --- |
| Purpose | Detect whether the process should keep running | Determine whether traffic can be accepted | Determine whether startup has completed |
| Main question | Is the application alive? | Can the application serve requests? | Has initialization finished? |
| Failure action | May trigger restart | Stops routing traffic to the instance | Delays other probes until startup succeeds |
| Dependency checks | Usually avoid external dependencies | May check critical dependencies | Checks initialization state |
| Typical use | Runtime health | Traffic management | Slow startup |

A useful distinction:

* Liveness controls whether the application should be restarted.
* Readiness controls whether the application should receive traffic.
* Startup controls when normal health monitoring should begin.

# 🗁 Dependency Health Checks

Backend applications often depend on external services.

Common dependencies include:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.
* RabbitMQ.
* Kafka.
* External APIs.

A dependency health check verifies whether a required service is reachable and usable.

Example database check:

```typescript
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function checkDatabase(): Promise<boolean> {
  try {
    await pool.query("SELECT 1");

    return true;
  } catch {
    return false;
  }
}
```

Example Redis check:

```typescript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL,
});

async function checkRedis(): Promise<boolean> {
  try {
    return redis.isReady;
  } catch {
    return false;
  }
}
```

A health-check implementation should distinguish between:

* Process health.
* Application readiness.
* Dependency availability.

Not every dependency failure should cause the entire application to restart.

# 🗁 Basic Health Endpoint

A simple health endpoint can provide general application information.

```typescript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
  });
});
```

Example response:

```json
{
  "status": "ok",
  "timestamp": "2026-11-22T08:00:00.000Z",
  "uptime": 3600
}
```

This endpoint can be useful for basic monitoring.

However, a single generic health endpoint should not replace separate liveness and readiness checks when infrastructure requires different behavior.

# 🗁 Detailed Health Endpoint

A more advanced endpoint can report the state of application dependencies.

```typescript
interface DependencyHealth {
  status: "healthy" | "unhealthy";
}

interface HealthReport {
  status: "healthy" | "unhealthy";
  timestamp: string;
  uptime: number;
  dependencies: {
    database: DependencyHealth;
    redis: DependencyHealth;
  };
}
```

Example implementation:

```typescript
async function getHealthReport(): Promise<HealthReport> {
  const databaseHealthy = await checkDatabase();
  const redisHealthy = await checkRedis();

  const healthy =
    databaseHealthy && redisHealthy;

  return {
    status: healthy ? "healthy" : "unhealthy",

    timestamp: new Date().toISOString(),

    uptime: process.uptime(),

    dependencies: {
      database: {
        status: databaseHealthy
          ? "healthy"
          : "unhealthy",
      },

      redis: {
        status: redisHealthy
          ? "healthy"
          : "unhealthy",
      },
    },
  };
}
```

Expose it through an endpoint:

```typescript
app.get("/health/details", async (req, res) => {
  const report = await getHealthReport();

  const statusCode =
    report.status === "healthy" ? 200 : 503;

  res.status(statusCode).json(report);
});
```

In production, dependency checks should have strict timeouts and should avoid overwhelming databases or external services.

# 🗁 Health Checks in Express

A practical Express application can expose separate endpoints for liveness, readiness, and startup.

```typescript
import express from "express";

const app = express();

let started = false;
let ready = false;
let shuttingDown = false;

app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive",
  });
});

app.get("/health/startup", (req, res) => {
  if (!started) {
    res.status(503).json({
      status: "starting",
    });

    return;
  }

  res.status(200).json({
    status: "started",
  });
});

app.get("/health/ready", (req, res) => {
  if (!ready || shuttingDown) {
    res.status(503).json({
      status: "not_ready",
    });

    return;
  }

  res.status(200).json({
    status: "ready",
  });
});

async function bootstrap(): Promise<void> {
  await initializeDatabase();
  await initializeCache();

  started = true;
  ready = true;

  app.listen(3000, () => {
    console.log("Application started");
  });
}

void bootstrap();
```

During shutdown:

```typescript
function beginShutdown(): void {
  shuttingDown = true;
  ready = false;
}
```

The HTTP server should also be closed through the graceful-shutdown lifecycle.

# 🗁 Health Checks in Fastify

Fastify supports registering health endpoints through its normal routing system.

```typescript
import Fastify from "fastify";

const app = Fastify({
  logger: true,
});

let ready = false;
let shuttingDown = false;

app.get("/health/live", async () => {
  return {
    status: "alive",
  };
});

app.get("/health/ready", async (request, reply) => {
  if (!ready || shuttingDown) {
    return reply.code(503).send({
      status: "not_ready",
    });
  }

  return {
    status: "ready",
  };
});

async function bootstrap(): Promise<void> {
  await initializeDatabase();

  ready = true;

  await app.listen({
    port: 3000,
    host: "0.0.0.0",
  });
}

void bootstrap();
```

Bind to the appropriate network interface for the deployment environment. In containers, `0.0.0.0` is commonly used so the service can be reached from outside the container.

# 🗁 Health Checks in NestJS

NestJS provides the `@nestjs/terminus` package for implementing health checks.

Install:

```bash
npm install @nestjs/terminus
```

A health controller can expose dependency health information.

Example:

```typescript
import { Controller, Get } from "@nestjs/common";
import {
  HealthCheck,
  HealthCheckService,
  TypeOrmHealthIndicator,
} from "@nestjs/terminus";

@Controller("health")
export class HealthController {
  constructor(
    private readonly health: HealthCheckService,
    private readonly database: TypeOrmHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([
      () => this.database.pingCheck("database"),
    ]);
  }
}
```

Register the appropriate Terminus module and database integration in the application module.

Terminus also supports health indicators for other dependencies, including memory and disk usage.

# 🗁 Health Checks in Kubernetes

Kubernetes supports three probe types:

* `livenessProbe`
* `readinessProbe`
* `startupProbe`

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: example/backend:latest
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

**How It Works**

* Kubernetes checks `/health/startup` until startup succeeds.
* Once startup succeeds, liveness and readiness probes begin.
* If liveness fails repeatedly, Kubernetes restarts the container.
* If readiness fails, Kubernetes marks the Pod as not ready and stops routing normal Service traffic to it.

The probe thresholds and intervals should be chosen according to application startup time and expected recovery behavior.

# 🗁 Kubernetes Probe Configuration

Important probe settings include:

| Property | Purpose |
| --- | --- |
| `initialDelaySeconds` | Delay before the first probe |
| `periodSeconds` | Time between probes |
| `timeoutSeconds` | Maximum time allowed for a probe |
| `failureThreshold` | Consecutive failures before the probe is considered failed |
| `successThreshold` | Consecutive successes required to recover |

For startup probes, `failureThreshold` and `periodSeconds` determine the approximate startup allowance.

For example:

```yaml
startupProbe:
  httpGet:
    path: /health/startup
    port: 3000
  periodSeconds: 5
  failureThreshold: 30
```

This allows approximately 150 seconds of startup probing before Kubernetes considers the startup probe failed, assuming the probe runs at the configured interval.

# 🗁 Health Checks and Load Balancers

Load balancers use health checks to decide which backend instances should receive traffic.

Example:

```text
                Load Balancer
                      │
           ┌──────────┼──────────┐
           ▼          ▼          ▼
       Backend A  Backend B  Backend C
        Healthy    Healthy   Unhealthy
           │          │          │
           ▼          ▼          X
        Receives   Receives   No Traffic
         Traffic    Traffic
```

If Backend C fails its health check, the load balancer can stop sending new requests to it.

Health-check configuration commonly includes:

* Health endpoint path.
* Expected HTTP status.
* Check interval.
* Timeout.
* Failure threshold.
* Recovery threshold.

Health-check behavior differs between load-balancer products, so configure the application's endpoint and the infrastructure's expected response consistently.

# 🗁 Health Checks and Monitoring

Health checks provide a useful operational signal, but they do not replace monitoring.

A health endpoint answers a relatively narrow question about current application or dependency status.

Monitoring provides broader information about application behavior over time.

For example:

| Health Checks | Monitoring |
| --- | --- |
| Is the application ready? | How many requests are failing? |
| Is the database reachable? | What is database query latency? |
| Has startup completed? | How long does startup take? |
| Is the process alive? | How much memory is being used? |

A production monitoring system may track:

* Health-check failures.
* Application availability.
* Request latency.
* Error rates.
* Database connection failures.
* Resource utilization.
* Restart frequency.

# 🗁 Health Checks and Security

Health endpoints can reveal information about application infrastructure.

A detailed health response might expose:

* Database names.
* Internal hostnames.
* Dependency versions.
* Network addresses.
* Infrastructure details.
* Configuration information.

Avoid exposing sensitive information through publicly accessible endpoints.

Recommended separation:

**Public or Infrastructure Health Endpoint**

Returns minimal information.

```json
{
  "status": "ok"
}
```

**Internal Diagnostic Endpoint**

Provides detailed dependency status to authorized monitoring systems.

Restrict access through network policies, authentication, or private infrastructure where appropriate.

Health endpoints should never return passwords, tokens, connection strings, or other secrets.

# 🗁 Common Health Check Mistakes

**Using One Endpoint for Everything**

Liveness, readiness, and startup have different responsibilities.

Combining them can cause incorrect restart behavior.

**Checking Every Dependency in Liveness**

A temporary database outage should not necessarily restart every application instance.

**Performing Expensive Checks**

Health checks run repeatedly. Expensive database queries or external API calls can create unnecessary load.

**No Timeouts**

A health check should not hang indefinitely when a dependency becomes unresponsive.

**Returning HTTP 200 for Unhealthy Applications**

Infrastructure may interpret the application as healthy even when it cannot serve traffic.

**Exposing Internal Infrastructure Details**

Detailed diagnostic responses can reveal sensitive operational information.

**Ignoring Startup Time**

Applications that need longer initialization may be restarted unnecessarily without startup probes.

**Using Health Checks as Complete Monitoring**

A successful health response does not prove that every application feature is functioning correctly.

# 🗁 Best Practices

* Implement separate liveness, readiness, and startup checks.
* Keep liveness checks lightweight.
* Use readiness checks to control traffic routing.
* Use startup checks for applications with slow initialization.
* Validate critical dependencies when determining readiness.
* Apply timeouts to dependency checks.
* Avoid expensive health-check operations.
* Return appropriate HTTP status codes.
* Integrate health endpoints with orchestration platforms.
* Use Kubernetes probe thresholds that match application behavior.
* Coordinate readiness with graceful shutdown.
* Restrict detailed diagnostic information.
* Monitor health-check failures and recovery.
* Test health checks during startup, dependency failures, and shutdown.

# 🗁 Practical Exercises

**Exercise: Create Liveness and Readiness Endpoints**

Build an Express backend with:

```text
/health/live
/health/ready
```

Return different responses based on application lifecycle state.

**Exercise: Implement Startup Checks**

Create a startup flag.

Keep the startup endpoint unhealthy until database initialization completes.

**Exercise: Add Database Health Checks**

Use PostgreSQL and implement a lightweight database connectivity check.

Handle connection failures and timeouts.

**Exercise: Add Redis Health Checks**

Connect to Redis and expose its connection status through an internal diagnostic endpoint.

**Exercise: Configure Kubernetes Probes**

Deploy your backend to Kubernetes.

Configure startup, liveness, and readiness probes.

Test how Kubernetes reacts when each endpoint fails.

**Exercise: Test Dependency Failure**

Stop PostgreSQL while the backend is running.

Verify that:

* The application process remains alive.
* Readiness reflects the application's ability to serve traffic.
* Liveness does not trigger unnecessary restarts.

**Exercise: Test Graceful Shutdown**

Send `SIGTERM` to the application.

Make readiness return HTTP 503 before the server stops accepting new traffic.

**Exercise: Secure Detailed Health Information**

Create a public health endpoint and a restricted diagnostic endpoint.

Ensure that sensitive infrastructure information is not exposed publicly.

# 🗁 Key Takeaways

* Health checks determine whether an application or dependency is operating correctly.
* Liveness checks determine whether the application should continue running.
* Readiness checks determine whether the application can accept traffic.
* Startup checks determine whether initialization has completed.
* Dependency checks verify connectivity to databases, caches, and other services.
* Kubernetes supports startup, liveness, and readiness probes.
* Load balancers use health checks to avoid unhealthy instances.
* Health checks should be lightweight, fast, and reliable.
* Detailed health information should be protected.
* Health checks complement monitoring but do not replace it.

# 🗁 Further Reading

* [Kubernetes: Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
* [Kubernetes: Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
* [NestJS: Terminus Health Checks](https://docs.nestjs.com/recipes/terminus)
* [Fastify Documentation](https://fastify.dev/docs/latest/)
* [Express Documentation](https://expressjs.com/)
* [Microsoft: Health Endpoint Monitoring Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/health-endpoint-monitoring)
