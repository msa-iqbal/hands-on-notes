# Graceful Shutdown

**Graceful Shutdown** is the process of safely stopping an application while allowing active operations to finish or reach a controlled state before the process exits.

A backend application usually manages several long-running resources:

* HTTP servers.ss
* Database connections.
* Redis connections.
* Message broker connections.
* Background workers.
* Scheduled jobs.
* File streams.
* WebSocket connections.

When an application is terminated, these resources should be closed properly.

Without graceful shutdown, the application may:

* Interrupt active HTTP requests.
* Lose messages being processed.
* Leave database transactions incomplete.
* Abandon background jobs.
* Keep connections open.
* Fail to release resources.
* Produce inconsistent application state.

Graceful shutdown provides a controlled lifecycle for stopping an application.

# 🗁 Why Graceful Shutdown Matters

Production applications are frequently restarted because of:

* New deployments.
* Application updates.
* Configuration changes.
* Server maintenance.
* Container replacement.
* Scaling operations.
* Process crashes or administrative termination.

A process should not simply disappear while it is handling important work.

Graceful shutdown helps maintain application reliability during these operations.

**Key benefits:**

* Reduces interrupted requests.
* Prevents unnecessary data loss.
* Allows workers to finish active jobs.
* Closes database and network connections.
* Improves deployment reliability.
* Supports rolling deployments.
* Reduces the risk of inconsistent state.

# 🗁 Graceful Shutdown Lifecycle

A typical graceful shutdown follows a controlled sequence.

```text
Shutdown Signal Received
          │
          ▼
Stop Accepting New Requests
          │
          ▼
Mark Application Not Ready
          │
          ▼
Drain Active Requests
          │
          ▼
Stop Background Workers
          │
          ▼
Finish or Safely Release Active Jobs
          │
          ▼
Close External Connections
          │
          ▼
Close Database Connections
          │
          ▼
Exit Process
```

The exact sequence depends on the application architecture.

For example, an HTTP API with background workers may need to stop accepting new requests before shutting down its message-processing infrastructure.

# 🗁 Operating System Signals

Operating systems communicate process events through signals.

Node.js applications commonly handle these signals:

| Signal | Meaning | Typical Use |
| --- | --- | --- |
| `SIGINT` | Interrupt signal | User presses Ctrl+C |
| `SIGTERM` | Termination request | Process manager or container requests shutdown |
| `SIGQUIT` | Quit signal | Process termination with core-dump semantics on supported systems |
| `SIGHUP` | Hangup signal | Terminal disconnect or configuration reload convention |

For most production Node.js services, `SIGTERM` and `SIGINT` are the primary graceful-shutdown signals.

Example:

```typescript
process.on("SIGTERM", () => {
  console.log("SIGTERM received");
});

process.on("SIGINT", () => {
  console.log("SIGINT received");
});
```

Registering a signal handler allows the application to perform cleanup instead of immediately terminating through the default signal behavior.

Signal behavior can vary across operating systems and process managers. In particular, `SIGKILL` cannot be caught or handled.

# 🗁 SIGTERM vs SIGKILL

These signals have very different behavior.

**SIGTERM**

Requests that a process terminate.

The process can handle this signal and perform cleanup.

**SIGKILL**

Immediately terminates the process.

The process cannot intercept the signal or execute cleanup handlers.

```text
SIGTERM
   │
   ▼
Application Receives Signal
   │
   ▼
Graceful Cleanup
   │
   ▼
Process Exits
```

```text
SIGKILL
   │
   ▼
Immediate Process Termination
```

A production application should use graceful shutdown when possible, but it must also tolerate unexpected termination.

# 🗁 Basic Graceful Shutdown in Node.js

Consider a simple HTTP server.

```typescript
import http from "node:http";

const server = http.createServer((req, res) => {
  res.end("Hello from Node.js");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});

function shutdown(signal: string): void {
  console.log(`${signal} received`);

  server.close((error) => {
    if (error) {
      console.error("Error closing server:", error);
      process.exitCode = 1;
      return;
    }

    console.log("HTTP server closed");
  });
}

process.once("SIGTERM", () => shutdown("SIGTERM"));
process.once("SIGINT", () => shutdown("SIGINT"));
```

The `server.close()` method stops accepting new connections and waits for existing connections to finish before invoking its callback.

This is a basic implementation. A production service should also have a shutdown deadline and close its other resources.

# 🗁 Stopping New HTTP Requests

During shutdown, the application should stop accepting new traffic.

For an HTTP server:

```typescript
server.close();
```

This prevents new connections from being accepted while existing connections are allowed to finish.

However, long-lived connections require special attention.

Examples include:

* WebSockets.
* Server-Sent Events.
* Long polling.
* Streaming HTTP responses.

These connections may remain open indefinitely unless the application explicitly handles them.

A production shutdown process should track active connections and define how they are drained or terminated.

# 🗁 Tracking Active Requests

An application can track active HTTP requests to determine when request processing has completed.

Example using Express and Node.js HTTP:

```typescript
import express from "express";
import http from "node:http";

const app = express();

let shuttingDown = false;
let activeRequests = 0;

app.use((req, res, next) => {
  if (shuttingDown) {
    res.setHeader("Connection", "close");

    res.status(503).json({
      message: "Server is shutting down",
    });

    return;
  }

  activeRequests++;

  let completed = false;

  const finish = () => {
    if (completed) {
      return;
    }

    completed = true;
    activeRequests--;
  };

  res.once("finish", finish);
  res.once("close", finish);

  next();
});

app.get("/", (req, res) => {
  res.json({ message: "Application is running" });
});

const server = http.createServer(app);

server.listen(3000);

function shutdown(): void {
  shuttingDown = true;

  server.close(() => {
    console.log("HTTP server closed");
  });
}
```

The middleware prevents new requests from entering application logic after shutdown begins.

The request counter helps observe whether existing requests are still active.

In this example, `server.close()` remains responsible for waiting for HTTP connections. The counter is useful for coordination and monitoring.

# 🗁 Shutdown Timeout

A shutdown process should not wait forever.

An active request, WebSocket, or background job might never complete.

A **Shutdown Timeout** defines the maximum amount of time the application should spend attempting graceful cleanup.

Example:

```typescript
const SHUTDOWN_TIMEOUT = 30_000;

function shutdown(): void {
  console.log("Starting shutdown");

  const timeout = setTimeout(() => {
    console.error("Shutdown timeout exceeded");

    process.exitCode = 1;
    process.exit();
  }, SHUTDOWN_TIMEOUT);

  timeout.unref();

  server.close((error) => {
    clearTimeout(timeout);

    if (error) {
      console.error("Shutdown failed:", error);
      process.exitCode = 1;
      return;
    }

    console.log("Shutdown completed");
  });
}
```

The timeout is a final fallback, not a substitute for proper cleanup.

For a production implementation, the timeout should cover the entire shutdown lifecycle rather than only the HTTP server.

# 🗁 Closing Database Connections

Database clients usually maintain connection pools.

When the application stops, the pool should be closed to release connections.

Example using a PostgreSQL pool:

```typescript
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function closeDatabase(): Promise<void> {
  await pool.end();

  console.log("Database connections closed");
}
```

The `pool.end()` method waits for checked-out clients to be returned before completing.

Avoid closing the database pool while active application requests or workers still depend on it.

A sensible shutdown order is:

* Stop accepting new requests.
* Drain active requests.
* Stop workers that depend on the database.
* Close the database pool.

# 🗁 Closing Redis Connections

Redis clients also need proper shutdown.

Example using a Redis client:

```typescript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL,
});

await redis.connect();

async function closeRedis(): Promise<void> {
  await redis.quit();

  console.log("Redis connection closed");
}
```

`quit()` requests a normal Redis connection shutdown.

The exact cleanup method depends on the Redis library and version being used.

For example, some clients expose `disconnect()` or other lifecycle methods.

Choose the method that matches the client's documented behavior.

# 🗁 Closing Message Broker Connections

Message brokers introduce additional shutdown responsibilities.

A worker may be:

* Waiting for messages.
* Processing a message.
* Publishing a message.
* Acknowledging a completed message.

Closing the broker connection too early may interrupt processing.

A safer sequence is:

```text
Shutdown Signal
      │
      ▼
Stop Receiving New Messages
      │
      ▼
Wait for Active Messages
      │
      ▼
Complete or Safely Release Messages
      │
      ▼
Close Consumer
      │
      ▼
Close Broker Connection
```

The exact behavior depends on the broker and client library.

For example, with RabbitMQ, a consumer can stop receiving new deliveries by cancelling its consumer subscription, then wait for active deliveries to complete before closing the channel and connection.

Messages should only be acknowledged after their processing has succeeded.

# 🗁 Background Worker Shutdown

Background workers must stop accepting new jobs during shutdown.

They should also handle active jobs safely.

A worker lifecycle might look like this:

```text
Worker Running
      │
      ▼
Shutdown Requested
      │
      ▼
Stop Fetching New Jobs
      │
      ▼
Wait for Active Jobs
      │
      ├── Completed
      │
      └── Deadline Reached
             │
             ▼
       Release or Requeue Safely
      │
      ▼
Close Worker Resources
```

A job-processing system should support:

* Job completion tracking.
* Cancellation where appropriate.
* Retry behavior.
* Idempotent processing.
* Graceful worker termination.
* Safe handling of interrupted jobs.

Do not assume that every active job can always finish before the shutdown deadline.

Long-running jobs may need checkpointing or safe reprocessing.

# 🗁 Graceful Shutdown in Express

A more complete Express application can centralize its shutdown procedure.

```typescript
import express from "express";
import http from "node:http";
import { Pool } from "pg";
import { createClient } from "redis";

const app = express();

const server = http.createServer(app);

const database = new Pool({
  connectionString: process.env.DATABASE_URL,
});

const redis = createClient({
  url: process.env.REDIS_URL,
});

let shuttingDown = false;

app.use((req, res, next) => {
  if (shuttingDown) {
    res.status(503).json({
      message: "Server is shutting down",
    });

    return;
  }

  next();
});

app.get("/health", (req, res) => {
  res.json({ status: "ok" });
});

async function shutdown(signal: string): Promise<void> {
  if (shuttingDown) {
    return;
  }

  shuttingDown = true;

  console.log(`Received ${signal}. Shutting down...`);

  const timeout = setTimeout(() => {
    console.error("Graceful shutdown timed out");
    process.exit(1);
  }, 30_000);

  timeout.unref();

  try {
    await new Promise<void>((resolve, reject) => {
      server.close((error) => {
        if (error) {
          reject(error);
        } else {
          resolve();
        }
      });
    });

    await database.end();

    if (redis.isOpen) {
      await redis.quit();
    }

    clearTimeout(timeout);

    console.log("Application shutdown completed");
    process.exitCode = 0;
  } catch (error) {
    clearTimeout(timeout);

    console.error("Shutdown failed:", error);
    process.exitCode = 1;
  }
}

process.once("SIGTERM", () => {
  void shutdown("SIGTERM");
});

process.once("SIGINT", () => {
  void shutdown("SIGINT");
});

async function start(): Promise<void> {
  await redis.connect();

  server.listen(3000, () => {
    console.log("Server listening on port 3000");
  });
}

void start();
```

This example demonstrates the general lifecycle but omits production-specific worker shutdown, readiness handling, connection draining, startup failure handling, and coordinated resource cleanup.

In a larger application, register cleanup operations centrally and execute them in a controlled order.

# 🗁 Graceful Shutdown with Fastify

Fastify provides built-in lifecycle support.

When using Fastify, prefer its `close()` method rather than independently closing its underlying HTTP server.

```typescript
import Fastify from "fastify";

const app = Fastify({
  logger: true,
});

app.get("/", async () => {
  return {
    message: "Hello from Fastify",
  };
});

async function shutdown(signal: string): Promise<void> {
  app.log.info(`${signal} received`);

  try {
    await app.close();

    app.log.info("Fastify server closed");
    process.exitCode = 0;
  } catch (error) {
    app.log.error(error);
    process.exitCode = 1;
  }
}

process.once("SIGTERM", () => {
  void shutdown("SIGTERM");
});

process.once("SIGINT", () => {
  void shutdown("SIGINT");
});

await app.listen({
  port: 3000,
});
```

Fastify's close lifecycle runs registered close hooks and closes the server.

Additional application resources should be integrated into the same lifecycle.

# 🗁 Graceful Shutdown in NestJS

NestJS supports application shutdown hooks.

Enable them with `enableShutdownHooks()`.

```typescript
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";

async function bootstrap(): Promise<void> {
  const app = await NestFactory.create(AppModule);

  app.enableShutdownHooks();

  await app.listen(3000);
}

void bootstrap();
```

A provider can implement `OnApplicationShutdown`:

```typescript
import {
  Injectable,
  OnApplicationShutdown,
} from "@nestjs/common";

@Injectable()
export class DatabaseService
  implements OnApplicationShutdown
{
  async onApplicationShutdown(
    signal?: string
  ): Promise<void> {
    console.log(`Shutdown signal: ${signal}`);

    // Close database resources here.
  }
}
```

NestJS also provides lifecycle interfaces such as:

* `OnModuleDestroy`.
* `BeforeApplicationShutdown`.
* `OnApplicationShutdown`.

Use the appropriate hook for the cleanup responsibility.

# 🗁 Kubernetes Graceful Termination

Kubernetes sends termination signals when a Pod is being terminated.

The general lifecycle is:

```text
Pod Termination Requested
          │
          ▼
PreStop Hook (If Configured)
          │
          ▼
SIGTERM Sent to Container Process
          │
          ▼
Application Graceful Shutdown
          │
          ▼
Termination Grace Period
          │
          ├── Process Exits
          │
          └── Timeout Expires
                    │
                    ▼
                 SIGKILL
```

Kubernetes provides a termination grace period.

A simplified Pod configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: backend
      image: example/backend:latest
      ports:
        - containerPort: 3000
```

The application should complete its shutdown within the configured grace period.

Remember that a `preStop` hook consumes time within the termination grace period.

The application must also run as the container's main process or receive signals correctly through its process supervisor.

Using an appropriate container entrypoint and process-management strategy is essential.

# 🗁 Docker Graceful Shutdown

Docker sends `SIGTERM` to the container's main process when a container is stopped.

After the configured timeout, Docker sends `SIGKILL` if the process is still running.

Example:

```bash
docker stop --time 30 backend
```

This gives the container up to 30 seconds to stop gracefully.

Use exec-form commands in Dockerfiles:

```dockerfile
CMD ["node", "dist/main.js"]
```

Exec form starts the Node.js process directly as the container's main process.

Shell-form commands can introduce an intermediate shell process that may not forward signals as expected.

# 🗁 Connection Draining

**Connection Draining** is the process of allowing existing connections to complete before an application instance is removed from service.

It is particularly important when using load balancers.

Example:

```text
Load Balancer
      │
      ├── Instance A
      │      │
      │      ▼
      │   Shutdown
      │
      └── Instance B
             │
             ▼
          Serving Traffic
```

When Instance A begins shutdown:

* It should become unavailable for new traffic.
* Existing requests should be allowed to finish.
* The load balancer should route new traffic to healthy instances.
* The instance should close its resources after draining.

Connection draining is especially important for long-running HTTP requests, WebSockets, and streaming connections.

# 🗁 Readiness and Shutdown Coordination

A production application often uses readiness checks to indicate whether it can accept traffic.

During shutdown, readiness should become false.

Example:

```typescript
let ready = false;
let shuttingDown = false;

app.get("/ready", (req, res) => {
  if (!ready || shuttingDown) {
    res.status(503).json({
      status: "not ready",
    });

    return;
  }

  res.json({
    status: "ready",
  });
});
```

After dependencies initialize:

```typescript
ready = true;
```

When shutdown begins:

```typescript
shuttingDown = true;
ready = false;
```

This allows orchestration systems and load balancers to stop sending new traffic to the instance.

Readiness checks and connection draining should be coordinated with the infrastructure's routing and endpoint-removal behavior.

# 🗁 Common Graceful Shutdown Mistakes

**Using `process.exit()` Immediately**

Immediate process termination prevents asynchronous cleanup from completing.

Prefer setting `process.exitCode` and allowing the event loop to finish naturally.

**Ignoring SIGTERM**

Production orchestrators commonly use `SIGTERM` during container termination.

Ignoring it can cause the process to be forcefully killed after the termination deadline.

**Closing the Database Too Early**

Active requests and workers may still need database access.

Drain dependent operations before closing the database pool.

**Waiting Forever**

Without a deadline, a stuck connection or worker can prevent shutdown indefinitely.

**Ignoring Background Jobs**

Stopping the HTTP server does not automatically stop background workers.

**Not Handling WebSockets**

Long-lived connections can prevent a server from completing shutdown.

**Using Incorrect Docker Entrypoints**

An intermediate shell process may interfere with signal delivery.

**Assuming Every Job Can Finish**

Some jobs may exceed the shutdown deadline. Design them for safe interruption and reprocessing.

**Handling the Same Signal Multiple Times**

Repeated termination requests should not start multiple independent cleanup sequences.

Use a shutdown guard to ensure cleanup runs once.

# 🗁 Best Practices

* Handle `SIGTERM` and `SIGINT`.
* Make shutdown idempotent.
* Stop accepting new requests before closing dependencies.
* Mark the application as not ready.
* Drain active requests and connections.
* Stop background workers from accepting new jobs.
* Allow active jobs to finish or release them safely.
* Close message broker consumers and connections.
* Close Redis and database connections.
* Use a bounded shutdown timeout.
* Coordinate application timeouts with Docker and Kubernetes termination grace periods.
* Avoid immediate process termination during normal cleanup.
* Log shutdown progress and failures.
* Test shutdown under active traffic.
* Ensure containers forward termination signals correctly.
* Make interrupted operations safe to retry.

# 🗁 Practical Exercises

**Exercise: Handle Process Signals**

Create a Node.js HTTP server.

Handle `SIGTERM` and `SIGINT` and log when each signal is received.

**Exercise: Implement HTTP Shutdown**

Stop accepting new requests and wait for active requests to complete.

Test the behavior with a long-running endpoint.

**Exercise: Add a Shutdown Timeout**

Implement a configurable shutdown deadline.

Verify that a stuck operation cannot prevent termination indefinitely.

**Exercise: Close Database Connections**

Connect to PostgreSQL using a connection pool.

Close the pool during application shutdown.

**Exercise: Close Redis Connections**

Connect to Redis and ensure the connection closes cleanly after the HTTP server stops.

**Exercise: Implement Worker Shutdown**

Create a background worker.

Stop it from receiving new jobs and wait for active jobs to complete.

**Exercise: Test Docker Termination**

Run the application inside Docker.

Use `docker stop` and verify that the application receives `SIGTERM` and completes cleanup.

**Exercise: Test Kubernetes Termination**

Deploy the application to Kubernetes.

Configure a termination grace period and verify that active requests are drained before the Pod exits.

# 🗁 Key Takeaways

* Graceful shutdown safely stops an application and releases its resources.
* `SIGTERM` and `SIGINT` are common shutdown signals.
* `SIGKILL` cannot be handled by the application.
* Stop accepting new requests before closing dependencies.
* Drain active requests and long-lived connections.
* Background workers must stop accepting new jobs and handle active jobs safely.
* Database, Redis, and message broker connections should be closed properly.
* Shutdown timeouts prevent indefinite termination.
* Docker and Kubernetes provide termination grace periods.
* Readiness checks and connection draining help maintain availability during deployments.
* Production applications should be tested under real shutdown conditions.

# 🗁 Further Reading

* [Node.js Process Documentation](https://nodejs.org/api/process.html)
* [Node.js HTTP Server Documentation](https://nodejs.org/api/http.html)
* [Docker: `docker stop`](https://docs.docker.com/reference/cli/docker/container/stop/)
* [Kubernetes: Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
* [Kubernetes: Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)
* [NestJS: Lifecycle Events](https://docs.nestjs.com/fundamentals/lifecycle-events)
* [Fastify: Server](https://fastify.dev/docs/latest/Reference/Server/)
