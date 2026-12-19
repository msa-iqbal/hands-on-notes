# Workers

Workers are independent processes or execution units responsible for retrieving and processing background jobs.

They perform tasks submitted by producers through job queues, allowing backend applications to execute time-consuming operations outside the normal HTTP request-response lifecycle.

Workers are essential to building scalable and reliable background processing systems.

Examples of worker responsibilities include:

* Sending emails and notifications.
* Generating invoices and PDF documents.
* Processing uploaded images.
* Transcoding videos.
* Importing and exporting data.
* Synchronizing external services.
* Processing payments.
* Generating analytics reports.
* Cleaning expired records.

# 🗁 What Is a Worker?

A worker is a process or execution component that consumes jobs from a queue and executes the associated business logic.

A worker typically performs the following operations:

* Connects to a job queue.
* Retrieves an available job.
* Validates the job payload.
* Executes the job handler.
* Reports success or failure.
* Acknowledges successful processing according to the queue's delivery mechanism.

Basic architecture:

```text
              Backend API
                   |
                   v
                Producer
                   |
                   v
                Job Queue
                   |
                   v
                 Worker
                   |
                   v
              Job Handler
                   |
                   v
            External Service
```

Example:

An application receives an order and submits an invoice-generation job.

The worker retrieves the job, loads the order data, generates the invoice, stores the document, and updates the order's processing status.

# 🗁 Why Workers Are Important

Workers allow applications to process tasks independently of incoming HTTP requests.

**Improve API Responsiveness**

The API can return a response without waiting for nonessential operations to finish.

**Independent Scaling**

Workers can scale independently from API servers.

For example, an application may run two API instances and ten background workers if background processing requires more resources.

**Resource Isolation**

CPU-intensive operations can run in separate processes instead of competing directly with HTTP request handlers.

**Controlled Processing**

Workers can limit concurrency and regulate how quickly jobs are processed.

**Failure Isolation**

A worker failure does not necessarily bring down the API application or other workers.

**Continuous Processing**

Workers can remain active and consume jobs as they become available.

# 🗁 Worker Architecture

A production system can use multiple worker instances.

```text
                  Backend API
                       |
                       v
                    Producer
                       |
                       v
                   Job Queue
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Worker 1     Worker 2     Worker 3
          |            |            |
          v            v            v
       Handler      Handler      Handler
          |            |            |
          +------------+------------+
                       |
                       v
                External Services
```

Each worker can process jobs independently.

Depending on the queue implementation, jobs may be distributed among available workers using queue-specific reservation, delivery, or locking mechanisms.

# 🗁 Worker vs Producer

Producers and workers have different responsibilities.

| Producer | Worker |
| --- | --- |
| Creates jobs | Consumes jobs |
| Submits jobs to queues | Retrieves jobs from queues |
| Usually runs inside an API or application process | Usually runs as a separate process |
| Does not need to execute the job | Executes the job handler |
| Focuses on task submission | Focuses on task processing |

Example:

```typescript
// Producer

await emailQueue.add("welcome-email", {
  userId: "user-123",
});
```

```typescript
// Worker

const worker = new Worker("email", async (job) => {
  await sendWelcomeEmail(job.data.userId);
});
```

The producer submits the task, while the worker performs it.

# 🗁 Types of Workers

Workers can be organized according to their execution model and workload.

**Dedicated Worker**

A dedicated worker handles a particular category of jobs.

Example:

```text
Email Queue
    |
    v
Email Worker
    |
    v
Send Emails
```

Dedicated workers simplify resource allocation and operational monitoring.

**General-Purpose Worker**

A general-purpose worker processes multiple job types from one or more queues.

Example:

```text
              Job Queue
                  |
                  v
             General Worker
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Email   Reports  Notifications
```

This can reduce infrastructure complexity, but unrelated workloads may compete for resources.

**CPU-Intensive Worker**

Handles computationally expensive tasks.

Examples:

* Image transformations.
* Video encoding.
* Large data transformations.
* Complex calculations.

**I/O-Intensive Worker**

Handles operations involving external resources.

Examples:

* HTTP requests.
* Database queries.
* File uploads.
* Email delivery.

**Scheduled Worker**

Processes jobs generated by a scheduler.

Example:

```text
Cron Scheduler
      |
      v
Job Queue
      |
      v
Scheduled Worker
      |
      v
Execute Task
```

**Distributed Worker**

Runs on a different machine or container from the producer.

Multiple distributed workers can consume jobs from a shared queue.

# 🗁 Worker Process vs Thread

A worker process and a worker thread are different execution mechanisms.

**Worker Process**

A separate operating-system process with its own memory space and runtime instance.

Advantages:

* Stronger process-level isolation.
* Independent memory management.
* Separate application lifecycle.
* Suitable for scaling background services.

**Worker Thread**

A thread running within a Node.js process using the `worker_threads` module.

Advantages:

* Supports parallel JavaScript execution.
* Useful for CPU-intensive operations.
* Can share memory through `SharedArrayBuffer`.
* Avoids the overhead of creating an entirely separate process for every task.

| Worker Process | Worker Thread |
| --- | --- |
| Separate process | Separate thread |
| Independent process memory | Separate JavaScript execution environment |
| Stronger process isolation | Can share memory explicitly |
| Communicates through IPC or external systems | Communicates through messages or shared memory |
| Useful for independent services | Useful for CPU-intensive computation |

A BullMQ worker is not automatically a Node.js worker thread. It is a queue consumer that normally runs in a Node.js process.

# 🗁 Node.js Worker Architecture

Node.js applications commonly use a separate process for background workers.

Example project structure:

```text
src/
├── api/
│   └── server.ts
├── queues/
│   └── email.queue.ts
├── workers/
│   ├── email.worker.ts
│   └── report.worker.ts
├── services/
│   ├── email.service.ts
│   └── report.service.ts
└── config/
    └── redis.ts
```

The API and workers can be started independently.

```text
                 Application
                      |
             +--------+--------+
             |                 |
             v                 v
          API Process      Worker Process
             |                 |
             v                 v
          Producer          Consumer
             |                 |
             +--------+--------+
                      |
                      v
                  Redis Queue
```

This separation makes deployment and scaling easier.

# 🗁 Creating a BullMQ Worker

BullMQ is a Redis-backed queue library for Node.js.

Install the dependencies:

```bash
npm install bullmq ioredis
```

Create a Redis connection:

```typescript
// config/redis.ts

import IORedis from "ioredis";

export const redisConnection = new IORedis({
  host: "127.0.0.1",
  port: 6379,
  maxRetriesPerRequest: null,
});
```

Create a queue:

```typescript
// queues/email.queue.ts

import { Queue } from "bullmq";
import { redisConnection } from "../config/redis";

export const emailQueue = new Queue("email", {
  connection: redisConnection,
});
```

Submit a job:

```typescript
// api/email.controller.ts

import { emailQueue } from "../queues/email.queue";

export async function requestWelcomeEmail(userId: string) {
  const job = await emailQueue.add("welcome-email", {
    userId,
  });

  return {
    jobId: job.id,
    status: "queued",
  };
}
```

Create the worker:

```typescript
// workers/email.worker.ts

import { Worker } from "bullmq";
import { redisConnection } from "../config/redis";

async function sendWelcomeEmail(userId: string) {
  console.log(`Sending welcome email to ${userId}`);

  // Implement email delivery.
}

const worker = new Worker(
  "email",
  async (job) => {
    if (job.name === "welcome-email") {
      await sendWelcomeEmail(job.data.userId);
    }
  },
  {
    connection: redisConnection,
    concurrency: 5,
  }
);

worker.on("completed", (job) => {
  console.log(`Job ${job.id} completed`);
});

worker.on("failed", (job, error) => {
  console.error(`Job ${job?.id} failed:`, error.message);
});
```

Run the API and worker as separate processes.

For example:

```bash
npm run start:api
```

```bash
npm run start:worker
```

The API submits jobs, Redis stores queue data, and the worker consumes and processes jobs.

# 🗁 Worker Concurrency

Concurrency defines how many jobs a worker can process simultaneously.

Example:

```typescript
const worker = new Worker(
  "email",
  async (job) => {
    await sendEmail(job.data);
  },
  {
    connection: redisConnection,
    concurrency: 10,
  }
);
```

This worker can process up to ten jobs concurrently.

Concurrency is particularly useful for I/O-intensive tasks.

For example, several email-delivery operations can wait for external services simultaneously without blocking one another.

**Low Concurrency**

Advantages:

* Lower resource consumption.
* Easier downstream capacity management.
* Useful for resource-intensive operations.

Disadvantages:

* Lower processing capacity.
* Jobs may accumulate in the queue.

**High Concurrency**

Advantages:

* Higher potential throughput.
* Better utilization during I/O waits.
* Faster processing of independent jobs.

Disadvantages:

* Increased resource consumption.
* More database connections may be required.
* External APIs may be overloaded.
* Race conditions may become more likely.

Concurrency should be selected according to workload characteristics and downstream capacity.

# 🗁 Worker Scaling

Worker scaling increases or decreases the number of worker instances according to processing demand.

**Vertical Scaling**

Increase the resources available to an existing worker machine.

Examples:

* More CPU cores.
* More memory.
* Faster storage.

**Horizontal Scaling**

Add more worker instances.

```text
                  Job Queue
                      |
         +------------+------------+
         |            |            |
         v            v            v
      Worker 1     Worker 2     Worker 3
```

Horizontal scaling is commonly used for distributed background processing.

However, adding workers does not always increase throughput.

Performance can still be limited by:

* Database capacity.
* External API rate limits.
* Redis throughput.
* Network bandwidth.
* CPU or memory constraints.
* Job dependencies.

# 🗁 Worker Isolation

Different workloads should not always share the same workers.

Consider an application with two task types:

* Sending emails.
* Generating large PDF reports.

PDF generation may consume significant CPU and memory.

If both tasks share the same worker pool, expensive report generation can delay email processing.

A better architecture separates them:

```text
              Backend Application
                      |
               +------+------+
               |             |
               v             v
           Email Queue    Report Queue
               |             |
               v             v
           Email Workers  Report Workers
               |             |
               v             v
          Email Service   PDF Service
```

Benefits include:

* Independent scaling.
* Better resource allocation.
* Workload isolation.
* More predictable processing times.
* Easier troubleshooting.

# 🗁 Worker Error Handling

Workers must handle failures carefully.

Common failure causes include:

* Network timeouts.
* Database connection errors.
* Invalid job payloads.
* External API failures.
* Insufficient permissions.
* Unexpected application exceptions.

Example:

```typescript
const worker = new Worker(
  "reports",
  async (job) => {
    try {
      await generateReport(job.data);
    } catch (error) {
      console.error("Report processing failed:", error);

      throw error;
    }
  },
  {
    connection: redisConnection,
    concurrency: 3,
  }
);
```

Rethrowing the error allows BullMQ to recognize that processing failed and apply the configured retry policy.

Do not silently catch errors and return success when the job has not actually completed.

# 🗁 Worker Retry Configuration

Retries can recover from temporary failures.

Configure retry behavior when submitting jobs:

```typescript
await reportQueue.add(
  "generate-report",
  {
    reportId: "report-123",
  },
  {
    attempts: 5,
    backoff: {
      type: "exponential",
      delay: 1000,
    },
  }
);
```

This allows up to five processing attempts with exponential backoff.

Retry policies should distinguish temporary failures from permanent failures.

For example:

| Failure | Retry Strategy |
| --- | --- |
| Temporary network timeout | Retry |
| External service unavailable | Retry |
| Rate limit response | Retry according to provider guidance |
| Invalid payload | Usually do not retry |
| Missing required record | Investigate or mark permanently failed |
| Programming error | Fix the code before replaying |

# 🗁 Worker Idempotency

A worker may execute the same logical operation more than once.

This can happen when:

* A worker crashes before completing a job.
* A job is delivered again.
* A timeout occurs after a downstream service performed the operation.
* An administrator manually replays a failed job.

Idempotency protects business operations from duplicate side effects.

Example:

```typescript
async function processPayment(
  orderId: string,
  idempotencyKey: string
) {
  const existingPayment = await findPaymentByKey(
    idempotencyKey
  );

  if (existingPayment) {
    return existingPayment;
  }

  return createPayment({
    orderId,
    idempotencyKey,
  });
}
```

For financial operations, the database should enforce uniqueness where appropriate, and payment providers should use their own idempotency mechanisms.

A simple check followed by an insert is not sufficient under concurrent execution unless the operation is protected by transactional or database-level constraints.

# 🗁 Worker Heartbeats and Health

Workers should expose information about their operational state.

Important health indicators include:

* Process availability.
* Queue connection status.
* Current active jobs.
* Last successful job.
* Processing duration.
* Memory consumption.
* CPU utilization.
* Failure rate.
* Queue backlog.

A heartbeat is a periodic signal indicating that a worker is alive.

Example:

```text
Worker: email-worker-01

Status:       Healthy
Queue:        email
Active Jobs:  5
Completed:    1200
Failed:       3
Heartbeat:    Recent
```

A healthy process does not necessarily mean a healthy worker.

For example, a worker may remain alive while being unable to reach Redis or while jobs are stuck indefinitely.

Health checks should verify the dependencies and capabilities that matter to the worker's responsibilities.

# 🗁 Worker Graceful Shutdown

Workers should shut down safely when a deployment or infrastructure event occurs.

A graceful shutdown generally involves:

* Stop accepting new work.
* Allow active jobs to finish within a defined period.
* Close queue connections.
* Close database connections.
* Exit the process.

BullMQ supports closing workers gracefully.

Example:

```typescript
async function shutdown() {
  console.log("Shutting down worker");

  await worker.close();

  await redisConnection.quit();

  process.exit(0);
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

Production implementations should also include a shutdown timeout and forced termination policy for jobs that do not finish within the available grace period.

Avoid calling `process.exit()` before cleanup operations have completed.

# 🗁 CPU-Intensive Workers in Node.js

Node.js uses an event loop for JavaScript execution in each main thread.

Long-running CPU-intensive JavaScript can block that event loop.

Examples:

* Large image transformations.
* Video processing.
* Complex data compression.
* Cryptographic calculations.
* Large computational simulations.

For CPU-intensive tasks, consider:

* Separate worker processes.
* Node.js worker threads.
* Native libraries.
* Dedicated processing services.

Example using worker threads:

```typescript
// cpu.worker.ts

import { parentPort } from "node:worker_threads";

function calculateTotal(limit: number) {
  let total = 0;

  for (let i = 0; i < limit; i++) {
    total += i;
  }

  return total;
}

parentPort?.on("message", (limit: number) => {
  const result = calculateTotal(limit);

  parentPort?.postMessage(result);
});
```

Main process:

```typescript
// main.ts

import { Worker } from "node:worker_threads";

const worker = new Worker(
  new URL("./cpu.worker.ts", import.meta.url)
);

worker.postMessage(100_000_000);

worker.on("message", (result) => {
  console.log("Calculation result:", result);

  worker.terminate();
});
```

This example illustrates CPU work running in a separate thread.

For production systems, worker-thread lifecycle management, error handling, and bounded thread pools are important.

A queue worker can delegate expensive computation to worker threads while continuing to manage job processing.

# 🗁 Worker Security

Workers often have access to databases, storage systems, and external services.

Important security practices:

* Use least-privilege service accounts.
* Validate every job payload.
* Protect queue connections.
* Avoid exposing sensitive data in logs.
* Keep credentials in secure configuration.
* Restrict network access.
* Validate files before processing.
* Prevent arbitrary job execution.
* Monitor unusual job activity.
* Keep worker dependencies updated.

Different worker types should receive only the permissions they need.

For example, an email worker should not automatically have permission to modify financial records.

# 🗁 Worker Monitoring and Observability

Worker observability helps identify processing problems before they affect business operations.

Important metrics include:

| Metric | Description |
| --- | --- |
| Active Workers | Number of currently running workers |
| Active Jobs | Jobs being processed |
| Completed Jobs | Successfully processed jobs |
| Failed Jobs | Unsuccessful processing attempts |
| Processing Duration | Time spent executing jobs |
| Queue Wait Time | Time jobs spend waiting |
| Retry Count | Number of retry attempts |
| Worker Utilization | How much worker capacity is occupied |
| Memory Usage | Worker memory consumption |
| CPU Usage | Worker CPU consumption |

Use structured logs to correlate job activity.

Example:

```typescript
console.log({
  event: "job.completed",
  jobId: job.id,
  jobName: job.name,
  durationMs: 450,
});
```

For distributed systems, include trace identifiers or correlation identifiers where available.

This makes it easier to follow a task from the original API request through queue submission and worker execution.

# 🗁 Worker Deployment

Workers can be deployed in several ways.

**Separate Node.js Process**

Run workers independently from the API.

```bash
npm run start:worker
```

**Docker Containers**

Package workers into independent containers.

```yaml
services:
  api:
    build: .
    command: npm run start:api

  worker:
    build: .
    command: npm run start:worker
```

Both services can use the same application image while running different commands.

**Kubernetes**

Deploy workers using Kubernetes Deployments.

Workers can scale independently from API deployments.

For queue-driven scaling, tools such as Kubernetes Event-Driven Autoscaling (KEDA) can use external queue metrics to adjust replica counts.

**Process Managers**

Tools such as PM2 and systemd can manage worker processes, restart failures, and provide process supervision.

# 🗁 Common Worker Problems

**Worker Not Processing Jobs**

Possible causes:

* Redis is unavailable.
* Incorrect queue name.
* Invalid connection configuration.
* Worker process is not running.
* Job is delayed or paused.

**High Queue Backlog**

Possible causes:

* Too few workers.
* Slow job handlers.
* External API rate limits.
* Database bottlenecks.

**Worker Crashes**

Possible causes:

* Unhandled exceptions.
* Memory exhaustion.
* Invalid payloads.
* Native dependency failures.

**Duplicate Processing**

Possible causes:

* Worker failure before completion acknowledgment.
* Job redelivery.
* Manual replay.
* Concurrent execution of the same business operation.

**Memory Growth**

Possible causes:

* Memory leaks.
* Large payloads.
* Unbounded buffers.
* Excessive concurrency.
* Improper resource cleanup.

# 🗁 Best Practices

* Run workers independently from API servers when appropriate.
* Separate unrelated workloads into dedicated queues and worker pools.
* Set concurrency according to resource limits.
* Use persistent queues for important operations.
* Validate job payloads before processing.
* Design handlers to be idempotent.
* Implement bounded retries and exponential backoff.
* Monitor worker health and queue backlog.
* Handle worker shutdown gracefully.
* Isolate CPU-intensive processing.
* Use structured logs and correlation identifiers.
* Apply least-privilege permissions.
* Avoid unbounded memory and concurrency.
* Test crashes, duplicate execution, and dependency failures.
* Scale workers according to actual processing demand.

# 🗁 Practical Exercise

Build a distributed worker system for an e-commerce backend using Node.js, TypeScript, Redis, BullMQ, and Docker.

**Application Requirements**

Create API endpoints that submit:

* Email jobs.
* Invoice-generation jobs.
* Image-processing jobs.
* Report-generation jobs.

**Worker Requirements**

Implement separate worker processes for each workload.

Each worker should:

* Connect to Redis.
* Consume its assigned queue.
* Validate job payloads.
* Execute the correct handler.
* Record success and failure.
* Log processing duration.

**Concurrency Requirements**

Configure different concurrency limits for different worker types.

For example:

* Email worker: higher concurrency.
* Invoice worker: moderate concurrency.
* Image worker: limited concurrency.
* Report worker: low concurrency.

Choose limits based on measured resource consumption rather than treating these examples as universal values.

**Reliability Requirements**

Implement:

* Retry policies.
* Exponential backoff.
* Idempotency.
* Graceful shutdown.
* Worker health checks.
* Failed-job inspection.

**Scaling Requirements**

Run multiple worker instances using Docker Compose.

Observe how adding workers changes:

* Queue wait time.
* Processing throughput.
* CPU utilization.
* Memory consumption.
* Database connection usage.

**Failure Testing**

Simulate:

* Redis disconnection.
* Worker crashes.
* Invalid job payloads.
* Long-running jobs.
* Duplicate job execution.
* External service failures.
* Memory pressure.

The goal is to build an observable and independently scalable worker architecture.

# 🗁 Knowledge Check

* What is a worker?
* What responsibilities does a worker have?
* What is the difference between a producer and a worker?
* Why should workers run independently from API servers?
* What are dedicated and general-purpose workers?
* What is the difference between a worker process and a worker thread?
* What is BullMQ?
* How does a BullMQ worker retrieve jobs?
* What is worker concurrency?
* How can excessive concurrency affect downstream services?
* What is the difference between vertical and horizontal worker scaling?
* Why should unrelated workloads use separate worker pools?
* How should workers handle temporary failures?
* Why is idempotency important?
* What is a worker heartbeat?
* Why is a successful process heartbeat not enough to establish full worker health?
* What is graceful shutdown?
* Why should CPU-intensive tasks be isolated?
* What should be included in worker monitoring?
* How can worker processes be deployed using Docker?
* What is queue-driven autoscaling?
* What security controls should workers use?
* What causes duplicate job processing?
* How can a worker system recover from process failures?

# 🗁 Key Takeaways

* Workers consume and execute background jobs from queues.
* Producers submit jobs, while workers execute their business logic.
* Workers can run as separate processes or use worker threads for specific computational tasks.
* Independent worker deployment enables workload isolation and scaling.
* Concurrency controls how many jobs a worker can process simultaneously.
* CPU-intensive and I/O-intensive workloads require different execution strategies.
* Retry handling and idempotency protect against processing failures and duplicate delivery.
* Health checks and graceful shutdown improve operational reliability.
* Structured logs, metrics, and tracing make worker behavior observable.
* Worker capacity should be scaled according to queue demand and downstream resource limits.

# 🗁 Further Reading

* [BullMQ Documentation](https://docs.bullmq.io/)
* [BullMQ Workers](https://docs.bullmq.io/guide/workers)
* [BullMQ Concurrency](https://docs.bullmq.io/guide/workers/concurrency)
* [BullMQ Events](https://docs.bullmq.io/guide/events)
* [Node.js Worker Threads](https://nodejs.org/api/worker_threads.html)
* [Node.js Child Processes](https://nodejs.org/api/child_process.html)
* [Docker Documentation](https://docs.docker.com/)
* [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* [KEDA Documentation](https://keda.sh/docs/)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
