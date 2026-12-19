# Health Checks

Health checks are mechanisms used to determine whether an application, service, or infrastructure component is functioning correctly.

In backend development, health checks help monitoring systems, load balancers, container platforms, and orchestration systems understand the current operational state of an application.

For example, a backend application might expose:

```http
GET /health
```

And return:

```json
{
  "status": "ok",
  "timestamp": "2026-11-22T10:30:15.000Z"
}
```

This indicates that the application can respond to a health-check request.

However, an application responding to HTTP requests does not necessarily mean all its dependencies are working correctly.

A service might be running while its database connection is unavailable or its message broker is failing.

Health checks help identify these situations.

# 🗁 Why Health Checks Matter

Health checks are important for maintaining reliable backend systems.

They help with:

* **Application monitoring:** Determine whether an application is operational.
* **Load balancing:** Avoid sending traffic to unhealthy instances.
* **Container orchestration:** Allow platforms to manage application lifecycle.
* **Automatic recovery:** Restart applications that become unhealthy.
* **Dependency monitoring:** Detect failures in databases, caches, and external services.
* **Deployment safety:** Verify that a new application instance is ready to receive traffic.
* **Incident detection:** Identify service failures before they affect more users.

For example, a Kubernetes deployment may run several application replicas.

If one replica becomes unhealthy, Kubernetes can stop routing traffic to it or restart it, depending on the configured probe.

# 🗁 Types of Health Checks

Health checks generally fall into three important categories:

* Liveness checks.
* Readiness checks.
* Startup checks.

These checks answer different operational questions and should not be treated as interchangeable.

# 🗁 Liveness Check

A liveness check determines whether an application process is still functioning and should continue running.

It answers:

**Is the application alive, or should it be restarted?**

Example:

```http
GET /health/live
```

Response:

```json
{
  "status": "alive"
}
```

A successful liveness check indicates that the application is running and responding.

A failed liveness check may indicate:

* Application deadlock.
* Unresponsive event loop.
* Internal process failure.
* Severe application malfunction.

In container orchestration systems, a failed liveness probe can trigger an application restart.

A liveness check should generally avoid depending on external services such as databases or third-party APIs.

Otherwise, a temporary database outage could cause every application instance to restart repeatedly, making recovery more difficult.

# 🗁 Readiness Check

A readiness check determines whether an application is prepared to receive traffic.

It answers:

**Can this application instance safely handle incoming requests?**

Example:

```http
GET /health/ready
```

Response:

```json
{
  "status": "ready"
}
```

An application may be alive but not ready.

For example:

* The application is still initializing.
* Database connections are not established.
* Required configuration has not loaded.
* Critical dependencies are unavailable.
* Required background initialization is incomplete.

When a readiness check fails, an orchestrator or load balancer can stop routing new traffic to that instance without necessarily restarting it.

# 🗁 Startup Check

A startup check determines whether an application has completed its initialization process.

It answers:

**Has the application finished starting successfully?**

Example:

```http
GET /health/startup
```

Response:

```json
{
  "status": "started"
}
```

Startup checks are particularly useful for applications that require significant initialization time.

Examples include:

* Loading machine-learning models.
* Initializing large caches.
* Running startup migrations.
* Establishing required connections.
* Loading configuration and application metadata.

In Kubernetes, a startup probe can delay liveness and readiness probe evaluation until startup succeeds.

This prevents slow-starting applications from being restarted prematurely.

# 🗁 Liveness vs Readiness vs Startup

| Feature | Liveness | Readiness | Startup |
| --- | --- | --- | --- |
| Purpose | Detect process failure | Determine traffic readiness | Confirm initialization |
| Main question | Should it keep running? | Can it receive traffic? | Has startup completed? |
| Failure action | May trigger restart | Stops traffic routing | Delays other probes |
| External dependency checks | Generally avoid | May include critical dependencies | May check initialization requirements |
| Typical endpoint | `/health/live` | `/health/ready` | `/health/startup` |

These checks should reflect the actual operational requirements of the application.

# 🗁 Basic Health Check Endpoint in Express.js

A simple Express.js application can expose a health endpoint.

Example:

```typescript
import express from "express";

const app = express();

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString(),
  });
});

app.listen(3000);
```

Test it:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{
  "status": "ok",
  "timestamp": "2026-11-22T10:30:15.000Z"
}
```

This is a basic process-level check. It does not verify database connectivity or other dependencies.

# 🗁 Implementing Separate Health Endpoints

A backend application can expose separate endpoints for different health-check purposes.

Example:

```typescript
import express from "express";

const app = express();

let startupCompleted = false;

app.get("/health/live", (req, res) => {
  res.status(200).json({
    status: "alive",
  });
});

app.get("/health/ready", async (req, res) => {
  if (!startupCompleted) {
    return res.status(503).json({
      status: "not_ready",
    });
  }

  return res.status(200).json({
    status: "ready",
  });
});

app.get("/health/startup", (req, res) => {
  if (!startupCompleted) {
    return res.status(503).json({
      status: "starting",
    });
  }

  return res.status(200).json({
    status: "started",
  });
});

async function bootstrap() {
  // Initialize required application resources.

  startupCompleted = true;

  app.listen(3000);
}

bootstrap();
```

In a real application, initialization should be coordinated with the server startup lifecycle so that the server can expose startup and readiness status at the appropriate time.

# 🗁 Dependency Health Checks

Modern backend applications depend on external systems.

Common dependencies include:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.
* RabbitMQ.
* Kafka.
* External APIs.
* Object storage.

A dependency health check verifies whether a required dependency is accessible and functioning sufficiently for the application.

For example, a database check might execute a lightweight query:

```sql
SELECT 1;
```

If the query succeeds, the application has evidence that the database connection is working.

A Redis check might use:

```text
PING
```

Expected response:

```text
PONG
```

Dependency checks should use short timeouts and avoid expensive operations.

# 🗁 Database Health Check

Consider a backend application using PostgreSQL.

A simple database health-check function might look like this:

```typescript
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

export async function checkDatabase() {
  try {
    await pool.query("SELECT 1");

    return {
      status: "up",
    };
  } catch {
    return {
      status: "down",
    };
  }
}
```

This verifies that the application can execute a simple query through its configured connection pool.

The check should use a timeout or an appropriate pool configuration so that a database outage does not cause health-check requests to hang indefinitely.

# 🗁 Redis Health Check

For Redis, a health check can execute the `PING` command.

Example using `ioredis`:

```typescript
import Redis from "ioredis";

const redis = new Redis(
  process.env.REDIS_URL!
);

export async function checkRedis() {
  try {
    const response = await redis.ping();

    return {
      status: response === "PONG" ? "up" : "down",
    };
  } catch {
    return {
      status: "down",
    };
  }
}
```

This verifies that Redis responds to a basic command.

# 🗁 Application Readiness with Multiple Dependencies

A service may depend on several systems before it can safely handle requests.

For example:

```text
Backend API
   |
   +-- PostgreSQL
   |
   +-- Redis
   |
   +-- RabbitMQ
```

A readiness check can inspect the dependencies required for normal operation.

Example:

```typescript
import express from "express";

import { checkDatabase } from "./database";
import { checkRedis } from "./redis";

const app = express();

app.get("/health/ready", async (req, res) => {
  const [database, redis] = await Promise.all([
    checkDatabase(),
    checkRedis(),
  ]);

  const dependencies = {
    database: database.status,
    redis: redis.status,
  };

  const ready = Object.values(dependencies)
    .every((status) => status === "up");

  return res.status(ready ? 200 : 503).json({
    status: ready ? "ready" : "not_ready",
    dependencies,
  });
});
```

Example successful response:

```json
{
  "status": "ready",
  "dependencies": {
    "database": "up",
    "redis": "up"
  }
}
```

Example unsuccessful response:

```json
{
  "status": "not_ready",
  "dependencies": {
    "database": "up",
    "redis": "down"
  }
}
```

Only dependencies essential for serving traffic should normally determine readiness.

An optional analytics service or noncritical third-party integration should not necessarily make the entire application unavailable.

# 🗁 Health Check Timeouts

Health checks must complete within a predictable period.

An application should not allow dependency checks to wait indefinitely.

Example:

```typescript
async function withTimeout<T>(
  operation: Promise<T>,
  timeoutMs: number
): Promise<T> {
  return Promise.race([
    operation,

    new Promise<T>((_, reject) => {
      setTimeout(() => {
        reject(new Error("Health check timed out"));
      }, timeoutMs);
    }),
  ]);
}
```

Usage:

```typescript
const result = await withTimeout(
  checkDatabase(),
  2000
);
```

This example limits how long the caller waits, but it does not cancel the underlying operation.

For production systems, use actual cancellation support where available, such as an `AbortSignal`, and ensure timers are cleaned up appropriately.

# 🗁 Health Checks in NestJS

NestJS provides a dedicated health-check integration through Terminus.

Terminus supports health checks for common dependencies and allows developers to create custom indicators.

Install the package:

```bash
npm install @nestjs/terminus
```

A basic health controller:

```typescript
import {
  Controller,
  Get,
} from "@nestjs/common";

import {
  HealthCheck,
  HealthCheckService,
  MemoryHealthIndicator,
} from "@nestjs/terminus";

@Controller("health")
export class HealthController {
  constructor(
    private readonly health: HealthCheckService,
    private readonly memory: MemoryHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([
      () => this.memory.checkHeap(
        "memory_heap",
        200 * 1024 * 1024
      ),
    ]);
  }
}
```

This example checks whether heap usage remains below the configured threshold.

Register the controller and required Terminus providers through the appropriate module configuration.

Terminus also supports indicators for dependencies such as:

* Database connections.
* Redis.
* Memory.
* Disk storage.
* HTTP services.
* Custom application components.

# 🗁 Custom Health Indicators in NestJS

You can create custom health indicators for application-specific dependencies.

Example:

```typescript
import {
  Injectable,
} from "@nestjs/common";

import {
  HealthIndicator,
  HealthIndicatorResult,
} from "@nestjs/terminus";

@Injectable()
export class CustomHealthIndicator
  extends HealthIndicator {

  async isHealthy(
    key: string
  ): Promise<HealthIndicatorResult> {
    const isHealthy = true;

    const result = this.getStatus(
      key,
      isHealthy,
      {
        message: "Custom dependency is available",
      }
    );

    if (!isHealthy) {
      throw new Error("Dependency unavailable");
    }

    return result;
  }
}
```

This example demonstrates the structure of a custom indicator. Replace the placeholder condition with an actual dependency check and use the appropriate NestJS health-indicator exception when reporting failure.

# 🗁 Health Checks in Docker

Docker supports health checks through the `HEALTHCHECK` instruction.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 3000

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --start-period=20s \
  --retries=3 \
  CMD node -e "require('http').get('http://127.0.0.1:3000/health/live', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"

CMD ["npm", "run", "start:prod"]
```

Important configuration options:

| Option | Description |
| --- | --- |
| `--interval` | Time between checks |
| `--timeout` | Maximum allowed check duration |
| `--start-period` | Startup grace period |
| `--retries` | Consecutive failures before marking unhealthy |

Inspect the container health status:

```bash
docker inspect \
  --format='{{.State.Health.Status}}' \
  my-container
```

Docker health checks report container health status. They do not automatically restart an unhealthy container in every deployment configuration; restart behavior depends on the orchestration or management platform.

# 🗁 Health Checks in Kubernetes

Kubernetes provides three primary probe types:

* `livenessProbe`
* `readinessProbe`
* `startupProbe`

Example deployment:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend-api

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend-api

  template:
    metadata:
      labels:
        app: backend-api

    spec:
      containers:
        - name: backend-api
          image: backend-api:latest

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

**Startup Probe**

Kubernetes waits for the startup probe to succeed before running the liveness and readiness probes.

**Liveness Probe**

Kubernetes restarts the container after the configured number of consecutive probe failures.

**Readiness Probe**

Kubernetes marks the container as not ready and excludes it from normal Service traffic until it becomes ready again.

# 🗁 Kubernetes Probe Configuration

Important probe settings include:

| Setting | Purpose |
| --- | --- |
| `initialDelaySeconds` | Delay before the first probe |
| `periodSeconds` | Time between probes |
| `timeoutSeconds` | Maximum probe execution time |
| `failureThreshold` | Consecutive failures before failure is recognized |
| `successThreshold` | Consecutive successes needed to recover readiness or startup |

For example:

```yaml
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
  successThreshold: 1
```

Choose probe settings based on application startup time, dependency behavior, and recovery requirements.

# 🗁 Health Checks for Load Balancers

Load balancers use health checks to determine which backend instances can receive traffic.

Example:

```text
                Load Balancer
                      |
             +--------+--------+
             |        |        |
             v        v        v
           API-1    API-2    API-3
            UP       DOWN      UP
```

If API-2 fails its configured health check, the load balancer can stop routing traffic to that instance.

Common load balancer health-check methods include:

* HTTP health endpoints.
* TCP connection checks.
* HTTPS checks.
* Custom application checks.

A TCP connection check only verifies that a connection can be established. It does not necessarily prove that the application can successfully process requests.

An application-level HTTP health check generally provides stronger evidence of service readiness.

# 🗁 Graceful Shutdown and Health Checks

Health checks are closely related to graceful application shutdown.

When an application receives a shutdown signal, it should stop accepting new work and allow ongoing operations to finish within a controlled period.

A typical shutdown process looks like this:

```text
Shutdown Signal
      |
      v
Mark Application Not Ready
      |
      v
Stop Accepting New Traffic
      |
      v
Finish Ongoing Requests
      |
      v
Close Database and Other Connections
      |
      v
Exit Process
```

Marking an instance as not ready before closing its connections helps prevent new traffic from reaching an instance that is shutting down.

# 🗁 Health Check Security

Health endpoints can expose information about application infrastructure.

For example:

```json
{
  "status": "not_ready",
  "dependencies": {
    "database": "down",
    "redis": "up",
    "rabbitmq": "down"
  }
}
```

This information may help attackers understand the application's architecture.

Security practices include:

* Avoid exposing internal dependency details publicly.
* Keep public health responses minimal.
* Restrict detailed health information to authorized monitoring systems.
* Avoid returning credentials or connection strings.
* Use network policies or authentication for sensitive diagnostic endpoints.
* Rate-limit publicly accessible diagnostic endpoints when appropriate.
* Avoid expensive dependency checks on frequently polled endpoints.

A common design is to expose a minimal public health endpoint and a more detailed internal readiness or diagnostic endpoint.

# 🗁 Health Check Best Practices

* Separate liveness, readiness, and startup checks.
* Keep liveness checks lightweight.
* Check only critical dependencies for readiness.
* Use short dependency timeouts.
* Avoid expensive database operations.
* Return appropriate HTTP status codes.
* Keep health responses consistent.
* Do not expose sensitive infrastructure information.
* Configure probes according to startup and recovery requirements.
* Mark instances not ready before graceful shutdown.
* Monitor health-check failures.
* Avoid restart loops caused by external dependency failures.
* Test health checks during deployment and failure scenarios.
* Ensure health endpoints remain responsive under normal load.

# 🗁 Common Health Check Mistakes

**Using one endpoint for every purpose**

Liveness, readiness, and startup checks have different responsibilities.

**Checking every dependency in the liveness endpoint**

A temporary database outage may cause unnecessary application restarts.

**Using expensive health checks**

Heavy queries can create additional load during an incident.

**Ignoring timeouts**

A dependency that hangs can make health endpoints unresponsive.

**Returning HTTP 200 for unhealthy states**

Monitoring systems may incorrectly consider the application healthy.

**Exposing internal infrastructure details**

Detailed dependency information should not be publicly accessible without authorization.

**Restarting healthy applications because a dependency is unavailable**

A liveness check should generally evaluate application process health rather than every external dependency.

**Not accounting for startup time**

Applications with slow initialization may be repeatedly restarted if startup probes are not configured correctly.

# 🗁 Practical Exercise

Build a health-check system for a production-style backend application.

Your application should include:

* Express.js or NestJS.
* PostgreSQL or MySQL.
* Redis.
* RabbitMQ.
* Docker.
* Kubernetes.

Complete the following tasks:

* Create `/health/live`.
* Create `/health/ready`.
* Create `/health/startup`.
* Implement a database health check.
* Implement a Redis health check.
* Implement a message broker health check.
* Configure dependency timeouts.
* Return HTTP 200 when the application is healthy.
* Return HTTP 503 when readiness requirements are not satisfied.
* Avoid exposing internal dependency information publicly.
* Add Docker health-check configuration.
* Configure Kubernetes startup probes.
* Configure Kubernetes liveness probes.
* Configure Kubernetes readiness probes.
* Test application behavior during database failure.
* Test application behavior during Redis failure.
* Test graceful shutdown.
* Verify that unhealthy instances stop receiving traffic.

Example expected readiness response:

```json
{
  "status": "ready",
  "checks": {
    "database": "up",
    "redis": "up",
    "messageBroker": "up"
  }
}
```

The objective is to build a health-check system that accurately reports application availability and integrates with container orchestration and deployment infrastructure.

# 🗁 Knowledge Check

* What are health checks?
* Why are health checks important in backend applications?
* What is a liveness check?
* What is a readiness check?
* What is a startup check?
* What is the difference between liveness and readiness?
* Why should liveness checks avoid external dependencies?
* What is a dependency health check?
* How can an application check PostgreSQL connectivity?
* How can an application check Redis availability?
* Why are health-check timeouts important?
* What is NestJS Terminus?
* What is Docker `HEALTHCHECK`?
* What are Kubernetes probes?
* What happens when a Kubernetes liveness probe fails?
* What happens when a readiness probe fails?
* Why are startup probes useful?
* How do load balancers use health checks?
* How are health checks related to graceful shutdown?
* What information should public health endpoints expose?

# 🗁 Key Takeaways

* Health checks determine whether an application or service is functioning correctly.
* Liveness checks determine whether a process should continue running.
* Readiness checks determine whether an instance can receive traffic.
* Startup checks verify that initialization has completed.
* Dependency checks help identify problems with databases, caches, and message brokers.
* NestJS Terminus provides health-check integration for NestJS applications.
* Docker and Kubernetes support health-check mechanisms.
* Kubernetes uses startup, liveness, and readiness probes for different lifecycle purposes.
* Health checks should use appropriate timeouts and avoid expensive operations.
* Proper health checks improve deployment safety, service availability, and automatic recovery.

# 🗁 Further Reading

* [NestJS Terminus Documentation](https://docs.nestjs.com/recipes/terminus)
* [Kubernetes Liveness, Readiness, and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
* [Docker HEALTHCHECK Documentation](https://docs.docker.com/reference/dockerfile/#healthcheck)
* [Express.js Documentation](https://expressjs.com/)
* [AWS Elastic Load Balancing Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
* [Google Cloud Health Checks](https://cloud.google.com/load-balancing/docs/health-checks)
