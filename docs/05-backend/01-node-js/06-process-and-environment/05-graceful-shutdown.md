# Node.js Graceful Shutdown

Graceful shutdown is the process of safely terminating an application while allowing ongoing operations to finish and application resources to be released properly.

In backend development, applications often maintain connections to databases, HTTP servers, message brokers, caches, and other external services.

Terminating a process without proper cleanup can interrupt active requests, lose unfinished work, leave resources open, or create inconsistent application state.

Graceful shutdown provides a controlled way to stop an application.

It is especially important for:

* HTTP servers.
* REST APIs.
* WebSocket applications.
* Database-connected services.
* Background workers.
* Message consumers.
* Docker containers.
* Kubernetes workloads.
* Production deployments.

# 🗁 What Is Graceful Shutdown?

Graceful shutdown means allowing an application to complete its shutdown lifecycle before the process terminates.

Instead of immediately killing the process, the application:

* Receives a termination request.
* Stops accepting new work.
* Allows ongoing operations to finish.
* Closes active connections.
* Releases resources.
* Flushes logs and telemetry.
* Exits with an appropriate status code.

Example lifecycle:

```text
Termination Signal
       |
       v
Initiate Shutdown
       |
       v
Stop Accepting New Requests
       |
       v
Wait for Active Requests
       |
       v
Close Database Connections
       |
       v
Close External Services
       |
       v
Flush Logs and Metrics
       |
       v
Exit Process
```

The objective is to avoid unnecessary interruption and leave the application in a consistent state.

# 🗁 Why Graceful Shutdown Matters

Consider a backend API processing a payment request.

A user submits a payment, and the server begins communicating with a payment provider and database.

If the application is terminated immediately, several problems may occur:

* The HTTP connection may close unexpectedly.
* The client may receive an incomplete response.
* The database operation may be interrupted.
* A background operation may remain unfinished.
* Logs may not be flushed.
* External connections may not be released properly.

Graceful shutdown gives the application an opportunity to finish or safely cancel ongoing operations.

It does not guarantee that every operation will complete. A bounded shutdown deadline is still necessary.

# 🗁 Understanding Graceful Shutdown Signals

Node.js applications commonly initiate graceful shutdown after receiving termination signals.

Important signals include:

| Signal | Typical Purpose |
| --- | --- |
| `SIGINT` | Interrupts an application, commonly through `Ctrl + C` |
| `SIGTERM` | Requests process termination |
| `SIGHUP` | May be used for application-specific lifecycle behavior |

A production server should generally handle `SIGTERM`.

Example:

```javascript
process.on("SIGTERM", () => {
  console.log("Termination requested");

  // Start application shutdown.
});
```

The signal handler should initiate a centralized shutdown procedure rather than independently closing resources in multiple callbacks.

# 🗁 Understanding the Shutdown Lifecycle

A well-designed shutdown lifecycle has several stages.

**Stop accepting new requests**

The application should stop receiving new work.

For an HTTP server, this generally means closing the listening server.

**Stop background work**

Workers and message consumers should stop accepting new jobs.

**Finish ongoing operations**

Allow active requests and jobs to finish within a defined deadline.

**Close external connections**

Release database, cache, message broker, and other external connections.

**Flush observability data**

Allow buffered logs, metrics, and traces to be exported where possible.

**Exit the process**

Set an appropriate exit code and allow Node.js to terminate naturally.

# 🗁 Understanding HTTP Server Shutdown

Node.js provides the `server.close()` method to stop an HTTP server from accepting new connections.

Example:

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
  response.end("Hello from Node.js");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});

server.close(() => {
  console.log("Server closed");
});
```

When `server.close()` is called:

* The server stops accepting new connections.
* Existing connections are allowed to finish.
* The callback runs when the server has closed.

Calling `server.close()` does not automatically close database connections or other external resources.

Those must be managed separately.

# 🗁 Handling HTTP Keep-Alive Connections

HTTP clients can reuse connections through the Keep-Alive mechanism.

These connections can affect server shutdown because they may remain open after a request finishes.

Modern Node.js HTTP servers handle idle connections during `server.close()` by closing idle connections.

However, active or long-lived connections may still delay shutdown.

Depending on the application, you may also need to handle:

* Long-running HTTP requests.
* WebSocket connections.
* Server-Sent Events.
* Streaming responses.
* HTTP/2 sessions.
* Requests that never finish.

For ordinary HTTP connections, `server.closeAllConnections()` can be used to forcefully close remaining HTTP connections.

Example:

```javascript
server.close(() => {
  console.log("Server closed");
});

// Forcefully close remaining HTTP connections.
server.closeAllConnections();
```

Use forceful connection closure only when appropriate. It can interrupt active requests.

If both methods are used, call `server.close()` first to avoid races with newly established connections.

# 🗁 Tracking Active Requests

Some applications need to know when active requests have completed.

A simple counter can track incoming requests.

Example:

```javascript
import { createServer } from "node:http";

let activeRequests = 0;

const server = createServer((request, response) => {
  activeRequests++;

  response.on("finish", () => {
    activeRequests--;
  });

  response.on("close", () => {
    if (!response.writableFinished) {
      activeRequests--;
    }
  });

  setTimeout(() => {
    response.end("Request completed");
  }, 1000);
});

server.listen(3000);
```

In production, request tracking should avoid decrementing the same request more than once.

A `finally`-style request lifecycle or a carefully designed tracking utility can make this easier.

Tracking active requests is useful when implementing shutdown deadlines and diagnostics.

# 🗁 Understanding Database Connection Cleanup

Backend applications commonly maintain database connection pools.

When shutting down, the application should close the pool after ongoing database operations have completed.

Example using a generic database client:

```javascript
async function closeDatabase() {
  console.log("Closing database connection");

  await database.end();

  console.log("Database connection closed");
}
```

The exact cleanup method depends on the database library.

Examples include:

* `pool.end()` in the PostgreSQL `pg` library.
* `$disconnect()` in Prisma.
* `close()` in MongoDB client usage.
* `end()` in several SQL connection-pool libraries.

Database connections should not be abandoned during normal shutdown.

# 🗁 Understanding External Resource Cleanup

A backend application may connect to several external systems.

Examples:

| Resource | Typical Cleanup |
| --- | --- |
| HTTP server | `server.close()` |
| PostgreSQL pool | `pool.end()` |
| Redis client | Client-specific `quit()` or `close()` |
| MongoDB client | `client.close()` |
| Message consumer | Stop consuming and close |
| Message producer | Flush pending messages and disconnect |
| WebSocket server | Close server and active clients |
| File stream | Finish or destroy appropriately |
| Telemetry exporter | Flush and shut down |

Each resource should have a clearly defined shutdown operation.

# 🗁 Building a Basic Graceful Shutdown Handler

A simple shutdown handler can centralize application cleanup.

Example:

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
  response.end("Hello from Node.js");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});

let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) {
    return;
  }

  shuttingDown = true;

  console.log(`Received ${signal}`);

  try {
    await new Promise((resolve, reject) => {
      server.close((error) => {
        if (error) {
          reject(error);
        } else {
          resolve();
        }
      });
    });

    console.log("HTTP server closed");

    await closeDatabase();

    console.log("Database closed");

    process.exitCode = 0;
  } catch (error) {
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
```

In this example, `closeDatabase()` represents an application-specific cleanup function.

The shutdown handler:

* Prevents duplicate shutdown execution.
* Stops accepting HTTP connections.
* Waits for the HTTP server to close.
* Closes the database.
* Sets the process exit code.

# 🗁 Understanding Shutdown Timeouts

A shutdown process should not wait indefinitely.

Consider a request that never completes or a database connection that becomes unresponsive.

Without a timeout, the application may remain alive indefinitely.

A shutdown deadline provides a maximum period for cleanup.

Example:

```javascript
const shutdownTimeout = setTimeout(() => {
  console.error("Shutdown deadline exceeded");

  process.exitCode = 1;

  process.exit();
}, 10000);

shutdownTimeout.unref();
```

This creates a ten-second deadline.

If the application has not terminated naturally by then, the process is forced to exit.

The timer is unreferenced so it does not keep an otherwise-finished process alive.

A production implementation should also cancel the timeout after successful cleanup.

# 🗁 Implementing a Reusable Shutdown Function

A reusable shutdown function can coordinate multiple application resources.

Example:

```javascript
const resources = [];

function registerShutdownTask(name, cleanup) {
  resources.push({
    name,
    cleanup,
  });
}

registerShutdownTask("database", closeDatabase);

registerShutdownTask("redis", closeRedis);

registerShutdownTask("message broker", closeMessageBroker);

async function closeResources() {
  for (const resource of resources) {
    console.log(`Closing ${resource.name}`);

    await resource.cleanup();

    console.log(`${resource.name} closed`);
  }
}
```

The shutdown process can call:

```javascript
await closeResources();
```

This approach centralizes resource management.

Sequential cleanup is useful when resources depend on one another.

Independent resources may be closed concurrently using `Promise.allSettled()`.

Example:

```javascript
async function closeIndependentResources() {
  const results = await Promise.allSettled([
    closeDatabase(),
    closeRedis(),
    closeMessageBroker(),
  ]);

  for (const result of results) {
    if (result.status === "rejected") {
      console.error("Cleanup failed:", result.reason);
    }
  }
}
```

Use concurrent cleanup only when those operations are safe to execute independently.

# 🗁 Building a More Complete Shutdown Manager

The following example combines signal handling, HTTP server shutdown, resource cleanup, duplicate-shutdown protection, and a deadline.

```javascript
import {
  createServer,
} from "node:http";

const server = createServer((request, response) => {
  response.end("Hello from Node.js");
});

let shuttingDown = false;

const shutdownTasks = [];

function registerShutdownTask(name, cleanup) {
  shutdownTasks.push({
    name,
    cleanup,
  });
}

registerShutdownTask("database", closeDatabase);

registerShutdownTask("redis", closeRedis);

async function shutdown(signal) {
  if (shuttingDown) {
    console.log("Shutdown already in progress");

    return;
  }

  shuttingDown = true;

  console.log(`Received ${signal}`);

  const timeout = setTimeout(() => {
    console.error("Shutdown deadline exceeded");

    process.exit(1);
  }, 15000);

  try {
    await new Promise((resolve, reject) => {
      server.close((error) => {
        if (error) {
          reject(error);
        } else {
          resolve();
        }
      });
    });

    for (const task of shutdownTasks) {
      console.log(`Closing ${task.name}`);

      await task.cleanup();
    }

    console.log("Shutdown completed");

    process.exitCode = 0;
  } catch (error) {
    console.error("Shutdown failed:", error);

    process.exitCode = 1;
  } finally {
    clearTimeout(timeout);
  }
}

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});

process.once("SIGTERM", () => {
  void shutdown("SIGTERM");
});

process.once("SIGINT", () => {
  void shutdown("SIGINT");
});
```

The functions `closeDatabase()` and `closeRedis()` represent application-specific cleanup implementations.

This example provides a basic foundation. Production systems may require more sophisticated handling for active requests, background jobs, WebSockets, dependency failures, and forced termination.

# 🗁 Handling Shutdown Failures

Cleanup operations can fail.

For example:

* A database connection may fail to close.
* A Redis server may become unavailable.
* A message broker may stop responding.
* A telemetry exporter may fail to flush.

A robust shutdown process should record cleanup failures and continue attempting to close independent resources.

Example:

```javascript
async function shutdownResources(tasks) {
  const results = await Promise.allSettled(
    tasks.map(async ({ name, cleanup }) => {
      console.log(`Closing ${name}`);

      await cleanup();

      console.log(`Closed ${name}`);
    })
  );

  const failures = results.filter(
    (result) => result.status === "rejected"
  );

  if (failures.length > 0) {
    console.error(
      `${failures.length} cleanup operation(s) failed`
    );

    for (const failure of failures) {
      console.error(failure.reason);
    }

    process.exitCode = 1;
  }
}
```

This ensures that one failed cleanup operation does not prevent other independent resources from being closed.

# 🗁 Graceful Shutdown for Background Workers

Background workers consume jobs from queues or other task sources.

During shutdown, workers should stop accepting new jobs.

However, an active job may need to finish before the worker exits.

A typical lifecycle:

```text
Receive SIGTERM
      |
      v
Stop Fetching New Jobs
      |
      v
Finish Current Job
      |
      v
Acknowledge Completed Job
      |
      v
Close Queue Connection
      |
      v
Exit Process
```

Example:

```javascript
let shuttingDown = false;

async function handleShutdown() {
  if (shuttingDown) {
    return;
  }

  shuttingDown = true;

  await worker.stopAcceptingJobs();

  await worker.waitForActiveJobs();

  await worker.close();

  process.exitCode = 0;
}

process.once("SIGTERM", () => {
  void handleShutdown();
});
```

The methods shown represent a generic worker interface. Actual queue libraries provide their own shutdown APIs.

# 🗁 Graceful Shutdown for WebSocket Servers

WebSocket connections can remain open for a long time.

An HTTP server closing its listening socket does not automatically guarantee that every WebSocket client has completed its application-level shutdown.

A WebSocket server should generally:

* Stop accepting new connections.
* Notify connected clients that shutdown is starting.
* Allow clients to finish pending operations.
* Close connections with an appropriate status.
* Release server resources.

Example using a generic WebSocket server interface:

```javascript
async function closeWebSockets(webSocketServer) {
  for (const client of webSocketServer.clients) {
    client.close(1001, "Server shutting down");
  }

  await new Promise((resolve, reject) => {
    webSocketServer.close((error) => {
      if (error) {
        reject(error);
      } else {
        resolve();
      }
    });
  });
}
```

The close code `1001` indicates that an endpoint is going away.

The exact shutdown implementation depends on the WebSocket library and its connection-management behavior.

# 🗁 Graceful Shutdown in Docker

Docker sends a termination signal to the container's main process when a container is stopped.

Example:

```bash
docker stop my-backend
```

The normal sequence is:

```text
docker stop
     |
     v
SIGTERM
     |
     v
Node.js starts graceful shutdown
     |
     v
Resources are closed
     |
     v
Process exits
```

Docker waits for its configured stop timeout.

If the process does not exit within that period, Docker sends `SIGKILL`.

You can configure the timeout:

```bash
docker stop --timeout=30 my-backend
```

This gives the application up to thirty seconds to shut down before forced termination.

The application's internal shutdown deadline should be shorter than the container's termination deadline so that it has time to finish cleanup.

# 🗁 Graceful Shutdown in Kubernetes

Kubernetes uses graceful termination when stopping or replacing Pods.

A typical termination lifecycle includes:

* Marking the Pod as terminating.
* Removing it from normal service endpoint selection.
* Running the container termination process.
* Sending the configured termination signal.
* Waiting for the termination grace period.
* Forcing termination if the deadline expires.

The default Pod termination grace period is commonly 30 seconds unless configured otherwise.

A Pod can define its termination grace period:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-backend
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: backend
      image: node-backend:latest
```

The application should stop accepting new traffic and complete its shutdown within the available termination window.

A readiness check can help prevent new traffic from being routed to an application that is shutting down.

The exact behavior also depends on the application's deployment configuration, endpoint propagation, lifecycle hooks, and networking setup.

# 🗁 Understanding Readiness During Shutdown

Readiness indicates whether an application should receive new traffic.

During shutdown, an application can mark itself as not ready before closing its HTTP server.

Example:

```javascript
let shuttingDown = false;

function readinessHandler(request, response) {
  if (shuttingDown) {
    response.writeHead(503);

    response.end("Service unavailable");

    return;
  }

  response.writeHead(200);

  response.end("Ready");
}
```

When shutdown begins:

```javascript
shuttingDown = true;
```

New readiness checks return an unsuccessful status.

This is useful in orchestrated environments where traffic routing depends on readiness probes.

For distributed systems, readiness changes and load-balancer updates may not become effective immediately, so the shutdown process should still handle requests that arrive during the transition.

# 🗁 Shutdown Ordering and Dependencies

Resource cleanup order matters.

Consider an application with:

* An HTTP server.
* A background worker.
* A database connection pool.
* A Redis connection.
* A message broker.

A reasonable shutdown order might be:

```text
Stop HTTP Server
       |
       v
Stop Background Workers
       |
       v
Wait for Active Operations
       |
       v
Close Message Broker
       |
       v
Close Redis
       |
       v
Close Database Pool
       |
       v
Flush Telemetry
       |
       v
Exit
```

The exact order depends on resource dependencies.

For example, a background worker may need the database connection to finish its current job.

Closing the database before stopping the worker could interrupt that job.

Design the shutdown order around the actual dependency graph of the application.

# 🗁 Common Graceful Shutdown Mistakes

**Calling process.exit() immediately**

This prevents normal asynchronous cleanup from completing.

Prefer a controlled shutdown process and `process.exitCode`.

**Closing the database before stopping workers**

Active jobs may still require database access.

Stop work first and close dependencies afterward.

**Ignoring active HTTP connections**

Long-running requests and persistent connections may delay shutdown.

Handle them according to the application's requirements.

**Allowing shutdown to run multiple times**

Multiple signals can trigger overlapping cleanup operations.

Use a shared shutdown state.

**Waiting indefinitely**

A cleanup operation can become stuck.

Use a shutdown deadline.

**Using only SIGINT**

Production process managers and container runtimes commonly use `SIGTERM`.

Handle both where appropriate.

**Not handling cleanup errors**

One failed cleanup operation should not prevent all other independent resources from closing.

**Ignoring container termination timeouts**

The application's shutdown deadline must fit within the runtime's available termination period.

**Failing to stop background work**

Workers may continue accepting jobs while the application is shutting down.

Stop new work before closing dependencies.

# 🗁 Best Practices

* Centralize shutdown logic in one function.
* Handle `SIGTERM` and `SIGINT` where appropriate.
* Prevent duplicate shutdown execution.
* Stop accepting new HTTP requests.
* Stop background workers from accepting new jobs.
* Allow active operations to complete within a deadline.
* Close external resources in dependency-aware order.
* Flush logs and telemetry where possible.
* Use `process.exitCode` for normal shutdown status.
* Use forced termination only after the shutdown deadline.
* Make cleanup operations safe to retry where practical.
* Record shutdown failures.
* Ensure container termination timeouts are compatible with application shutdown deadlines.
* Use readiness checks in orchestrated environments.
* Test shutdown behavior under active traffic.
* Do not assume that every cleanup operation will succeed.

# 🗁 Practical Exercises

* Build a Node.js HTTP server.
* Register `SIGINT` and `SIGTERM` handlers.
* Close the HTTP server when a termination signal arrives.
* Track active HTTP requests.
* Implement a shutdown state that prevents duplicate cleanup.
* Add a timeout to the shutdown process.
* Simulate a database connection and implement its cleanup function.
* Register multiple shutdown tasks.
* Close independent resources using `Promise.allSettled()`.
* Create a background worker that stops accepting jobs during shutdown.
* Implement WebSocket connection closure.
* Add a readiness endpoint that returns an unsuccessful status during shutdown.
* Run the application inside Docker.
* Test the Docker termination grace period.
* Deploy a test application to Kubernetes and observe Pod termination.
* Simulate a cleanup failure and verify that other resources still close.
* Test shutdown while requests are actively being processed.

# 🗁 Key Takeaways

* Graceful shutdown safely terminates an application.
* `SIGTERM` and `SIGINT` are common shutdown triggers.
* The application should stop accepting new work before closing dependencies.
* Active requests and background jobs may need time to finish.
* HTTP servers can use `server.close()` to stop accepting new connections.
* Database, cache, and message broker connections require explicit cleanup.
* Shutdown handlers should prevent duplicate execution.
* A shutdown deadline prevents applications from remaining alive indefinitely.
* Docker and Kubernetes provide termination grace periods.
* Readiness checks help control traffic during shutdown.
* Resource cleanup order should respect application dependencies.
* `process.exitCode` is generally preferable to immediate process termination.
* Reliable graceful shutdown is an essential production-backend capability.
