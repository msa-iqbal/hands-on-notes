# Graceful Shutdown

Graceful shutdown is the process of stopping an application or service in a controlled manner while allowing ongoing operations to complete safely.

Instead of immediately terminating a running process, the application receives a shutdown signal, stops accepting new work, finishes or safely terminates existing operations, releases resources, and then exits.

Graceful shutdown is essential for zero-downtime deployments because application instances are frequently restarted, replaced, or scaled down while production traffic is still active.

# 🗁 Why Graceful Shutdown Matters

An application may be processing requests, maintaining database connections, or executing background jobs when it receives a termination signal.

Immediate termination can cause:

* Interrupted HTTP requests.
* Incomplete database transactions.
* Lost background jobs.
* Partially written files.
* Unreleased resources.
* Broken WebSocket connections.
* Inconsistent application state.
* Failed deployment operations.

Graceful shutdown reduces these problems by coordinating application termination.

### 🖆 Main Benefits

**Request completion**

Allows active requests to finish before the application exits.

**Data consistency**

Reduces the risk of interrupted writes and incomplete operations.

**Resource cleanup**

Closes database connections, Redis clients, message consumers, and other resources.

**Reliable deployments**

Allows old application instances to stop safely while new instances become available.

**Reduced errors**

Prevents unnecessary connection failures during application restarts.

**Operational stability**

Makes scaling, maintenance, and infrastructure replacement more predictable.

# 🗁 Shutdown Lifecycle

A graceful shutdown follows a controlled sequence.

### 🖆 Typical Shutdown Sequence

1. The application receives a termination signal.
2. The application changes its state to shutting down.
3. Readiness checks begin returning an unavailable status.
4. The load balancer or orchestrator stops sending new traffic.
5. The application stops accepting new connections or jobs.
6. Existing requests and jobs are allowed to finish.
7. Persistent connections are closed appropriately.
8. Database and other external connections are released.
9. The application exits successfully.

### 🖆 Shutdown Flow

```mermaid
flowchart TD
    A[Application Running] --> B[Receive SIGTERM]
    B --> C[Enter Shutdown Mode]
    C --> D[Mark Instance Not Ready]
    D --> E[Stop Accepting New Work]
    E --> F[Drain Active Requests]
    F --> G[Close Background Consumers]
    G --> H[Release Database and Other Resources]
    H --> I[Exit Process]
    F --> J{Shutdown Deadline Reached?}
    J -->|Yes| K[Force Remaining Work to Terminate]
    J -->|No| G
```

The actual order of cleanup operations depends on the application architecture.

# 🗁 Operating System Signals

Unix-like operating systems use signals to notify processes about events.

Graceful shutdown commonly relies on `SIGTERM` and `SIGINT`.

### 🖆 SIGTERM

`SIGTERM` requests that a process terminate.

It is commonly sent by:

* Docker.
* Kubernetes.
* systemd.
* Process supervisors.
* Deployment platforms.

Applications can handle `SIGTERM` and perform cleanup before exiting.

### 🖆 SIGINT

`SIGINT` indicates an interrupt request.

It is commonly generated when a user presses `Ctrl+C` in a terminal.

Applications can handle it using the same graceful shutdown procedure.

### 🖆 SIGKILL

`SIGKILL` immediately terminates a process.

```bash
kill -9 1234
```

A process cannot catch, block, or handle `SIGKILL`.

Therefore, cleanup logic does not execute when a process is terminated this way.

### 🖆 Common Process Signals

| Signal | Purpose | Can Be Handled? |
|---|---|---|
| SIGTERM | Request process termination | Yes |
| SIGINT | Interrupt process | Yes |
| SIGKILL | Force immediate termination | No |
| SIGHUP | Hangup or commonly request configuration reload | Yes |
| SIGQUIT | Request termination with core dump behavior | Yes |

# 🗁 Graceful Shutdown in Node.js

Node.js applications can listen for process signals and execute asynchronous cleanup operations.

### 🖆 Basic Express Application

```javascript
import express from "express";

const app = express();

const server = app.listen(3000, () => {
    console.log("Server running on port 3000");
});

async function shutdown(signal) {
    console.log(`${signal} received. Starting shutdown...`);

    server.close(async (error) => {
        if (error) {
            console.error("HTTP server shutdown failed:", error);
            process.exitCode = 1;
            return;
        }

        console.log("HTTP server closed");

        process.exitCode = 0;
    });
}

process.on("SIGTERM", () => {
    shutdown("SIGTERM");
});

process.on("SIGINT", () => {
    shutdown("SIGINT");
});
```

`server.close()` stops accepting new connections and allows existing HTTP connections to finish before its callback executes.

### 🖆 Improved Shutdown with Resource Cleanup

Production applications usually manage additional resources.

Example using PostgreSQL:

```javascript
import express from "express";
import pg from "pg";

const { Pool } = pg;

const app = express();

const pool = new Pool({
    connectionString: process.env.DATABASE_URL
});

const server = app.listen(3000, () => {
    console.log("Application listening on port 3000");
});

let isShuttingDown = false;

app.get("/health/ready", (req, res) => {
    if (isShuttingDown) {
        return res.status(503).json({
            status: "shutting_down"
        });
    }

    res.status(200).json({
        status: "ready"
    });
});

async function shutdown(signal) {
    if (isShuttingDown) {
        return;
    }

    isShuttingDown = true;

    console.log(`${signal} received`);

    const forceExitTimer = setTimeout(() => {
        console.error("Shutdown timeout exceeded");
        process.exit(1);
    }, 25000);

    forceExitTimer.unref();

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

        await pool.end();

        console.log("Database connections closed");

        process.exitCode = 0;
    } catch (error) {
        console.error("Shutdown error:", error);

        process.exitCode = 1;
    } finally {
        clearTimeout(forceExitTimer);
    }
}

process.once("SIGTERM", () => shutdown("SIGTERM"));
process.once("SIGINT", () => shutdown("SIGINT"));
```

This example:

* Prevents repeated shutdown execution.
* Marks the application as unavailable.
* Stops accepting new HTTP connections.
* Waits for active HTTP connections to finish.
* Closes the PostgreSQL connection pool.
* Enforces a maximum shutdown duration.

The application should also stop background workers, message consumers, scheduled tasks, and other managed resources before exiting.

### 🖆 Handling Long-Running Requests

Some requests may take longer than the allowed shutdown period.

Applications should define an appropriate policy for these requests.

Possible approaches include:

* Allowing active requests to finish.
* Applying request-level timeouts.
* Cancelling operations that support cancellation.
* Persisting important work for later processing.
* Returning appropriate errors when work cannot complete.

Do not terminate active operations arbitrarily when they may have already changed persistent data.

# 🗁 Handling HTTP Connections

An HTTP server maintains connections between clients and the application.

Graceful shutdown must prevent new work from entering while existing work is being completed.

### 🖆 Stop Accepting New Connections

In Node.js:

```javascript
server.close((error) => {
    if (error) {
        console.error(error);
        return;
    }

    console.log("Server stopped accepting new connections");
});
```

### 🖆 Keep-Alive Connections

HTTP keep-alive allows clients to reuse existing TCP connections for multiple requests.

During shutdown, existing keep-alive connections may delay server termination.

Node.js provides methods for managing these connections.

```javascript
server.close();
```

On supported Node.js versions, `server.close()` also closes idle HTTP connections.

The following method can explicitly close idle connections:

```javascript
server.closeIdleConnections();
```

To forcefully close all HTTP connections:

```javascript
server.closeAllConnections();
```

Use `closeAllConnections()` carefully because active requests can be interrupted.

For upgraded connections such as WebSockets, maintain separate connection tracking and shutdown logic.

# 🗁 Graceful Shutdown in Docker

Docker normally sends `SIGTERM` to the container's main process when stopping a container.

If the process does not exit within the configured timeout, Docker sends `SIGKILL`.

### 🖆 Docker Stop Command

```bash
docker stop my-app
```

By default, Docker waits for a period before forcing termination.

Configure a longer timeout:

```bash
docker stop --time 30 my-app
```

### 🖆 Dockerfile Stop Signal

A Dockerfile can specify the signal used to stop the container's main process.

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

STOPSIGNAL SIGTERM

CMD ["node", "server.js"]
```

The application must handle the selected signal correctly.

### 🖆 Use Exec Form for CMD

Preferred:

```dockerfile
CMD ["node", "server.js"]
```

Avoid:

```dockerfile
CMD node server.js
```

The shell form may introduce an intermediate shell process.

This can complicate signal delivery and process management.

Exec form runs the application as the container's main process, making signal handling more predictable.

### 🖆 Use an Init Process When Necessary

Containers may run applications that create child processes.

An init process can help forward signals and reap terminated child processes.

Docker supports this through:

```bash
docker run --init my-app
```

This is particularly useful for applications that spawn subprocesses.

# 🗁 Graceful Shutdown in Docker Compose

Docker Compose supports a configurable shutdown timeout.

### 🖆 Configure Stop Grace Period

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"

    stop_signal: SIGTERM
    stop_grace_period: 30s
```

The `stop_grace_period` specifies how long Compose waits before forcing container termination.

### 🖆 Stop a Compose Service

```bash
docker compose stop app
```

Remove containers while stopping the project:

```bash
docker compose down
```

The application should finish its cleanup within the configured grace period.

# 🗁 Graceful Shutdown in Kubernetes

Kubernetes uses graceful termination when Pods are deleted, scaled down, or replaced during deployments.

The normal termination process includes:

1. Pod termination begins.
2. The Pod enters a terminating state.
3. Its endpoint availability is updated.
4. The `preStop` lifecycle hook executes when configured.
5. Kubernetes sends the termination signal to the container.
6. The application performs its cleanup.
7. Kubernetes sends `SIGKILL` after the termination grace period expires.

### 🖆 Termination Grace Period

Kubernetes uses `terminationGracePeriodSeconds` to define the maximum time allowed for Pod termination.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: graceful-app

spec:
  terminationGracePeriodSeconds: 30

  containers:
    - name: app
      image: my-app:2.5.0

      ports:
        - containerPort: 3000
```

The default termination grace period is 30 seconds unless configured otherwise.

### 🖆 PreStop Lifecycle Hook

A `preStop` hook executes before the container receives its termination signal.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: graceful-app

spec:
  terminationGracePeriodSeconds: 45

  containers:
    - name: app
      image: my-app:2.5.0

      lifecycle:
        preStop:
          exec:
            command:
              - sh
              - -c
              - sleep 5
```

The example introduces a five-second delay before Kubernetes sends the termination signal.

A real application can use a `preStop` hook to coordinate shutdown with traffic routing or application-specific operations.

The hook consumes time from the same termination grace period. It should not be used as a substitute for application-level signal handling.

### 🖆 Kubernetes Shutdown Sequence

```mermaid
flowchart TD
    A[Pod Deletion Requested] --> B[Pod Enters Terminating State]
    B --> C[Endpoint Availability Updated]
    C --> D[Execute PreStop Hook]
    D --> E[Send SIGTERM]
    E --> F[Application Stops Accepting Work]
    F --> G[Drain Active Requests]
    G --> H[Close Application Resources]
    H --> I[Process Exits]
    I --> J[Container Stops]
    G --> K{Grace Period Expired?}
    K -->|Yes| L[Send SIGKILL]
```

Endpoint updates and termination hooks can overlap in time. Applications should tolerate traffic arriving briefly during the termination transition.

### 🖆 Readiness During Shutdown

Applications can expose a readiness endpoint that returns `503` after shutdown begins.

Example:

```javascript
let shuttingDown = false;

app.get("/health/ready", (req, res) => {
    if (shuttingDown) {
        return res.status(503).json({
            status: "not_ready"
        });
    }

    res.status(200).json({
        status: "ready"
    });
});
```

When shutdown starts:

```javascript
shuttingDown = true;
```

Kubernetes can then mark the container as not ready and remove it from normal Service traffic routing.

# 🗁 Graceful Shutdown for Background Workers

Applications frequently execute work outside HTTP request handlers.

Examples include:

* Queue consumers.
* Scheduled jobs.
* Email workers.
* Image-processing workers.
* Payment-processing workers.
* Event consumers.
* Data synchronization processes.

These workers also need graceful shutdown behavior.

### 🖆 Stop Fetching New Jobs

When shutdown begins:

1. Stop polling for new jobs.
2. Stop accepting new messages.
3. Allow the active job to finish.
4. Acknowledge successfully completed work.
5. Close the queue connection.
6. Exit the worker process.

### 🖆 Background Worker Example

```javascript
let shuttingDown = false;

async function worker() {
    while (!shuttingDown) {
        const job = await getNextJob();

        if (!job) {
            continue;
        }

        try {
            await processJob(job);
            await acknowledgeJob(job);
        } catch (error) {
            await handleJobFailure(job, error);
        }
    }
}

async function shutdown(signal) {
    console.log(`${signal} received`);

    shuttingDown = true;

    await waitForActiveJobs();

    await closeQueueConnection();

    console.log("Worker shutdown completed");
}

process.once("SIGTERM", () => shutdown("SIGTERM"));
process.once("SIGINT", () => shutdown("SIGINT"));
```

The example assumes that the queue and job-management functions implement the required coordination.

Production workers should also handle visibility timeouts, message redelivery, duplicate execution, and job idempotency.

# 🗁 Graceful Shutdown for WebSockets

WebSocket connections remain open after the initial HTTP upgrade.

Therefore, closing an HTTP listener does not automatically provide a complete WebSocket shutdown strategy.

### 🖆 WebSocket Shutdown Strategy

1. Stop accepting new WebSocket upgrades.
2. Notify connected clients that the server is shutting down.
3. Allow clients to reconnect to another instance.
4. Close existing WebSocket connections.
5. Release WebSocket server resources.

### 🖆 Example Using the ws Library

```javascript
import { WebSocketServer } from "ws";
import http from "node:http";

const server = http.createServer();

const wss = new WebSocketServer({
    server
});

server.listen(3000);

async function shutdown() {
    console.log("Starting WebSocket shutdown");

    for (const client of wss.clients) {
        if (client.readyState === client.OPEN) {
            client.send(JSON.stringify({
                type: "server_shutdown",
                message: "Please reconnect shortly"
            }));

            client.close(1001, "Server shutting down");
        }
    }

    await new Promise((resolve) => {
        wss.close(resolve);
    });

    await new Promise((resolve) => {
        server.close(resolve);
    });

    console.log("WebSocket server closed");
}

process.once("SIGTERM", shutdown);
```

For production systems, implement a deadline and handle clients that do not close their connections promptly.

Clients should support reconnection, and applications should avoid relying on one specific server instance for persistent state.

# 🗁 Graceful Shutdown and Database Connections

Database connections should be closed after the application has stopped accepting new operations and active database work has been handled.

### 🖆 Recommended Sequence

1. Stop accepting new requests.
2. Wait for active requests to finish.
3. Stop background jobs.
4. Complete or safely cancel active database operations.
5. Close database connection pools.
6. Exit the process.

### 🖆 PostgreSQL Pool Cleanup

Using the `pg` package:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
    connectionString: process.env.DATABASE_URL
});

async function closeDatabase() {
    await pool.end();

    console.log("PostgreSQL pool closed");
}
```

The `pool.end()` method closes the pool and its connections.

Applications should avoid closing the pool while active operations still depend on it.

# 🗁 Shutdown Timeouts

A graceful shutdown must have a maximum duration.

Without a deadline, a process can remain alive indefinitely because of:

* Long-running HTTP requests.
* Stuck database operations.
* Unresponsive external services.
* Background jobs that never finish.
* Persistent network connections.
* Resource cleanup operations that hang.

### 🖆 Timeout Design

Consider an application with:

```text
Kubernetes termination grace period: 45 seconds

PreStop hook: 5 seconds

Application cleanup budget: 30 seconds

Remaining operational margin: 10 seconds
```

The application cleanup budget should leave enough time for the process to exit before Kubernetes forces termination.

### 🖆 Node.js Shutdown Deadline

```javascript
const shutdownTimeout = setTimeout(() => {
    console.error("Graceful shutdown timed out");

    process.exit(1);
}, 30000);

shutdownTimeout.unref();
```

Clear the timeout when cleanup completes:

```javascript
clearTimeout(shutdownTimeout);
```

Use forced termination only after the application has exceeded its shutdown deadline.

# 🗁 Graceful Shutdown and Zero-Downtime Deployment

Graceful shutdown and readiness checks work together during application replacement.

### 🖆 Complete Deployment Lifecycle

```mermaid
flowchart TD
    A[Deploy New Version] --> B[Start New Instance]
    B --> C[Startup Probe]
    C --> D[Readiness Probe]
    D --> E{New Instance Ready?}
    E -->|No| F[Keep Existing Instances Serving]
    F --> D
    E -->|Yes| G[Add New Instance to Traffic]
    G --> H[Select Old Instance for Removal]
    H --> I[Mark Old Instance Not Ready]
    I --> J[Stop New Work]
    J --> K[Drain Active Requests]
    K --> L[Release Resources]
    L --> M[Terminate Old Instance]
    M --> N[Repeat Until Deployment Completes]
```

### 🖆 Important Deployment Considerations

**Capacity planning**

Maintain enough healthy instances to handle production traffic while old instances are terminating.

**Readiness coordination**

Do not remove an old instance before the replacement is ready to serve traffic.

**Connection draining**

Allow existing requests and persistent connections to complete within the shutdown deadline.

**Application compatibility**

Ensure that old and new application versions can operate simultaneously during rolling deployment.

**Resource cleanup**

Close all managed resources without interrupting operations that must complete.

**Timeout coordination**

Align load-balancer deregistration delays, application shutdown deadlines, and Kubernetes termination grace periods.

# 🗁 Common Graceful Shutdown Problems

### 🖆 Application Ignores SIGTERM

**Problem:**

The application does not register a signal handler.

**Solution:**

Implement `SIGTERM` handling and test container termination behavior.

### 🖆 Container Stops Too Quickly

**Problem:**

The configured termination grace period is too short.

**Solution:**

Increase the available shutdown time and optimize cleanup operations.

### 🖆 Requests Are Interrupted

**Problem:**

The application terminates before active requests finish.

**Solution:**

Stop accepting new requests and drain existing connections.

### 🖆 Database Connections Remain Open

**Problem:**

The application exits without closing its database pool.

**Solution:**

Close database connections after active operations complete.

### 🖆 Background Jobs Are Lost

**Problem:**

A worker terminates while processing a message.

**Solution:**

Use acknowledgments, retries, durable queues, and idempotent job processing.

### 🖆 WebSocket Clients Disconnect Unexpectedly

**Problem:**

Persistent connections are terminated without notification or reconnection coordination.

**Solution:**

Notify clients, close connections deliberately, and implement reconnection behavior.

### 🖆 Shutdown Handler Runs Multiple Times

**Problem:**

Multiple signals trigger overlapping cleanup operations.

**Solution:**

Use a shared shutdown state and ensure cleanup executes only once.

# 🗁 Graceful Shutdown Best Practices

### 🖆 Handle SIGTERM and SIGINT

Support the signals commonly used by containers and process supervisors.

### 🖆 Stop Accepting New Work First

Prevent new operations from entering while the application is shutting down.

### 🖆 Drain Active Requests

Give existing requests enough time to finish safely.

### 🖆 Stop Background Consumers

Prevent new jobs from being acquired during shutdown.

### 🖆 Close Resources in a Controlled Order

Release HTTP servers, database pools, message brokers, and other resources after dependent operations complete.

### 🖆 Configure Shutdown Deadlines

Ensure cleanup finishes before Docker or Kubernetes forces process termination.

### 🖆 Make Cleanup Idempotent

Prevent repeated shutdown signals from causing duplicate or conflicting cleanup operations.

### 🖆 Use Exec Form in Dockerfiles

Make the application the container's main process so it receives termination signals directly.

### 🖆 Coordinate with Readiness Checks

Mark instances unavailable before terminating them.

### 🖆 Test Real Deployment Behavior

Validate shutdown during active HTTP requests, database transactions, background jobs, and persistent connections.

# 🗁 Practical Exercises

### 🖆 Exercise: Node.js Graceful Shutdown

1. Create an Express application.
2. Add a readiness endpoint.
3. Register `SIGTERM` and `SIGINT` handlers.
4. Implement shutdown-state tracking.
5. Stop accepting new HTTP requests.
6. Wait for active requests.
7. Close a PostgreSQL connection pool.
8. Add a shutdown timeout.
9. Test using `Ctrl+C`.

### 🖆 Exercise: Docker Shutdown

1. Build a Docker image for the application.
2. Use exec-form `CMD`.
3. Run the container.
4. Send a termination request using `docker stop`.
5. Inspect application logs.
6. Configure a longer stop timeout.
7. Test the application with active requests.
8. Compare graceful termination with forced termination.

### 🖆 Exercise: Kubernetes Termination

1. Deploy the application to Kubernetes.
2. Configure readiness probes.
3. Set `terminationGracePeriodSeconds`.
4. Add a `preStop` hook.
5. Generate continuous HTTP traffic.
6. Delete one Pod.
7. Observe its terminating state.
8. Verify that remaining instances continue serving requests.
9. Inspect application shutdown logs.

### 🖆 Exercise: Background Worker Shutdown

1. Create a queue-based worker.
2. Add a job-processing loop.
3. Register a `SIGTERM` handler.
4. Stop polling for new jobs.
5. Wait for active jobs to finish.
6. Acknowledge completed jobs.
7. Close the queue connection.
8. Test termination while a job is processing.

### 🖆 Exercise: Zero-Downtime Deployment

1. Deploy multiple application replicas.
2. Configure a load balancer.
3. Implement readiness checks.
4. Implement graceful shutdown.
5. Generate continuous production-like traffic.
6. Deploy a new application version.
7. Observe traffic distribution.
8. Verify that old instances drain existing requests.
9. Confirm that new instances become ready before old instances terminate.
10. Record failed requests and deployment duration.

# 🗁 Key Takeaways

* Graceful shutdown stops applications in a controlled manner.
* `SIGTERM` is commonly used by Docker and Kubernetes to request termination.
* `SIGKILL` immediately terminates a process without allowing cleanup.
* Applications should stop accepting new work before draining existing operations.
* Node.js applications can implement graceful shutdown using process signal handlers.
* Docker provides a termination grace period before forcing container termination.
* Kubernetes supports termination grace periods and `preStop` lifecycle hooks.
* Background workers must stop acquiring new jobs and safely complete active work.
* WebSocket connections require explicit shutdown and reconnection handling.
* Database pools and external resources should be closed in a controlled order.
* Shutdown deadlines prevent applications from hanging indefinitely.
* Graceful shutdown, readiness checks, connection draining, and load balancing work together to enable reliable zero-downtime deployments.
