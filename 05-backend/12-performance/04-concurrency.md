# Concurrency

Concurrency is the ability of a system to manage multiple tasks that make progress during overlapping periods of time.

In backend development, concurrency allows an application to handle multiple requests, database operations, network calls, and background tasks without requiring every operation to finish before another begins.

For example, an API server may receive requests from hundreds of users simultaneously. Instead of processing each request strictly one after another, it manages multiple operations concurrently.

Concurrency is fundamental to building responsive, scalable, and efficient backend systems.

# 🗁 What Is Concurrency?

Concurrency means multiple tasks are in progress during overlapping periods.

Consider an application handling three requests:

```text
Request A:  Start -------- Finish
Request B:       Start -------- Finish
Request C:            Start -------- Finish
```

Their execution periods overlap.

The system makes progress on multiple tasks without necessarily executing all of them at the exact same instant.

Concurrency is particularly useful for operations involving:

* Network communication.
* Database queries.
* File operations.
* HTTP requests.
* Message processing.
* Background jobs.
* External API calls.

# 🗁 Concurrency vs Parallelism

Concurrency and parallelism are related but different concepts.

**Concurrency**

Multiple tasks make progress during overlapping periods.

**Parallelism**

Multiple tasks execute at the exact same time, typically using multiple CPU cores or execution resources.

Example of concurrency:

```text
Single Execution Thread

Task A: [Start] ---- [Wait] ---- [Finish]
Task B:       [Start] ---- [Wait] ---- [Finish]
Task C:             [Start] ---- [Wait] ---- [Finish]
```

The execution environment switches between tasks or resumes them when their operations become ready.

Example of parallelism:

```text
CPU Core 1: Task A [Execute]
CPU Core 2: Task B [Execute]
CPU Core 3: Task C [Execute]
```

Multiple tasks execute simultaneously.

| Characteristic | Concurrency | Parallelism |
| --- | --- | --- |
| Meaning | Overlapping task progress | Simultaneous execution |
| Main objective | Manage multiple tasks | Execute multiple tasks at once |
| Requires multiple CPU cores | No | Usually |
| Common use | I/O-bound workloads | CPU-bound workloads |
| Example | Multiple HTTP requests | Parallel image processing |

A system can support concurrency without parallelism.

A system can also use both concurrency and parallelism.

# 🗁 Sequential Execution

Sequential execution processes operations one after another.

Example:

```typescript
async function getDashboard(userId: string) {
  const user = await getUser(userId);

  const orders = await getOrders(userId);

  const notifications =
    await getNotifications(userId);

  return {
    user,
    orders,
    notifications,
  };
}
```

Each operation waits for the previous operation to finish.

If the operations take:

```text
getUser:          100ms
getOrders:        200ms
getNotifications: 150ms

Total:            450ms
```

The total execution time is approximately the sum of the individual durations, excluding additional overhead.

Sequential execution is appropriate when later operations depend on earlier results.

# 🗁 Concurrent Execution

Independent operations can run concurrently.

Example:

```typescript
async function getDashboard(userId: string) {
  const [
    user,
    orders,
    notifications,
  ] = await Promise.all([
    getUser(userId),
    getOrders(userId),
    getNotifications(userId),
  ]);

  return {
    user,
    orders,
    notifications,
  };
}
```

The operations begin without waiting for one another.

If they take:

```text
getUser:          100ms
getOrders:        200ms
getNotifications: 150ms

Approximate Total: 200ms
```

The total duration is approximately the duration of the slowest operation when all operations are independent and have similar starting times.

This technique is useful for improving backend response time.

However, concurrency should be controlled when operations share limited resources.

# 🗁 I/O-Bound vs CPU-Bound Tasks

Understanding workload types is essential when choosing a concurrency strategy.

**I/O-Bound Tasks**

I/O-bound operations spend significant time waiting for external resources.

Examples:

* Database queries.
* HTTP requests.
* File reading.
* File writing.
* Network communication.
* Redis operations.

These operations can benefit from asynchronous I/O.

**CPU-Bound Tasks**

CPU-bound operations spend most of their time performing computations.

Examples:

* Image processing.
* Video encoding.
* Cryptographic calculations.
* Large data transformations.
* Mathematical computations.
* Complex compression.

These operations can benefit from parallel execution using multiple CPU cores.

| Characteristic | I/O-Bound | CPU-Bound |
| --- | --- | --- |
| Main limitation | Waiting for I/O | CPU processing |
| Typical operation | Database query | Image processing |
| Common technique | Async I/O | Worker threads |
| Node.js approach | Promises and async/await | Worker threads or processes |

Choosing the wrong execution strategy can reduce performance instead of improving it.

# 🗁 JavaScript's Execution Model

JavaScript traditionally executes application code on a single main thread within a given execution context.

Node.js uses an event-driven architecture to manage asynchronous operations.

Important components include:

* Call Stack.
* Event Loop.
* Task Queues.
* Microtask Queue.
* Operating System Asynchronous I/O.
* libuv Thread Pool.

A simplified architecture:

```text
          JavaScript Code
                 |
                 v
             Call Stack
                 |
                 v
             Event Loop
                 |
          +------+------+
          |             |
          v             v
      Microtasks    Task Queues
          |             |
          +------+------+
                 |
                 v
          Execute Callbacks

       Asynchronous Operations
                 |
          +------+------+
          |             |
          v             v
      OS I/O       libuv Thread Pool
```

Node.js can handle many concurrent I/O operations without creating a separate JavaScript thread for every request.

The event loop coordinates the execution of callbacks and other scheduled work.

# 🗁 The Event Loop

The event loop allows Node.js to perform non-blocking I/O operations while executing JavaScript callbacks.

Consider:

```typescript
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

Expected output:

```text
Start
End
Promise
Timer
```

Explanation:

* Synchronous JavaScript executes first.
* Promise callbacks are scheduled as microtasks.
* Timer callbacks execute through the event loop's timer processing.

A zero-millisecond timer does not mean that its callback executes immediately.

It becomes eligible after its timer threshold and executes when the event loop can process it.

# 🗁 Asynchronous Programming

Asynchronous programming allows an application to initiate an operation and continue executing other work while waiting for its completion.

JavaScript provides several common asynchronous programming mechanisms.

**Callbacks**

```typescript
readFile("data.txt", (error, data) => {
  if (error) {
    throw error;
  }

  console.log(data);
});
```

**Promises**

```typescript
fetchUser()
  .then((user) => {
    console.log(user);
  })
  .catch((error) => {
    console.error(error);
  });
```

**Async/Await**

```typescript
async function loadUser() {
  try {
    const user = await fetchUser();

    console.log(user);
  } catch (error) {
    console.error(error);
  }
}
```

Async/await provides a readable syntax for working with Promises.

An `await` expression suspends the execution of its surrounding async function until the awaited Promise settles. It does not block the entire Node.js event loop.

# 🗁 Promise.all()

`Promise.all()` runs multiple Promise operations concurrently and resolves when every Promise fulfills.

Example:

```typescript
const results = await Promise.all([
  getUser(1),
  getUser(2),
  getUser(3),
]);
```

Important characteristics:

* All input operations are initiated before waiting for the combined result.
* Results preserve the order of the input Promises.
* The combined Promise fulfills when all input Promises fulfill.
* It rejects when an input Promise rejects.
* Rejecting the combined Promise does not automatically cancel the other operations.

Use it when all operations are independent and every result is required.

# 🗁 Promise.allSettled()

`Promise.allSettled()` waits for every Promise to settle, regardless of whether it fulfills or rejects.

Example:

```typescript
const results = await Promise.allSettled([
  getUser(1),
  getUser(2),
  getUser(3),
]);

for (const result of results) {
  if (result.status === "fulfilled") {
    console.log("Success:", result.value);
  } else {
    console.error("Failure:", result.reason);
  }
}
```

Unlike `Promise.all()`, one rejected operation does not cause the combined Promise to reject.

Use it when independent operations should be evaluated individually.

# 🗁 Promise.race()

`Promise.race()` settles according to the first input Promise that settles.

Example:

```typescript
const result = await Promise.race([
  fetchPrimaryService(),
  fetchSecondaryService(),
]);
```

This can be useful for implementing competing operations or selecting the fastest available response.

However, the remaining operations continue unless they support and receive cancellation.

# 🗁 Promise.any()

`Promise.any()` fulfills with the first successfully fulfilled Promise.

Rejected Promises are ignored until all inputs reject.

Example:

```typescript
const result = await Promise.any([
  fetchFromRegionA(),
  fetchFromRegionB(),
  fetchFromRegionC(),
]);
```

This is useful when multiple independent services can provide equivalent results.

If every operation rejects, the resulting Promise rejects with an `AggregateError`.

# 🗁 Concurrency Limiting

Starting too many operations simultaneously can overload system resources.

Consider:

```typescript
const users = await Promise.all(
  userIds.map((id) => getUser(id))
);
```

If the list contains 10,000 user IDs, this can initiate 10,000 database operations.

Potential problems include:

* Database connection exhaustion.
* High memory consumption.
* Increased network traffic.
* Database contention.
* Request timeouts.
* Increased tail latency.

A concurrency limit controls the number of simultaneously executing operations.

Using `p-limit`:

```typescript
import pLimit from "p-limit";

const limit = pLimit(10);

const users = await Promise.all(
  userIds.map((id) =>
    limit(() => getUser(id))
  )
);
```

At most ten `getUser()` operations execute simultaneously through this limiter.

This helps protect downstream resources.

The appropriate limit should be determined through measurement and load testing.

# 🗁 Processing Tasks in Batches

Another strategy is to divide a large workload into smaller batches.

Example:

```typescript
async function processInBatches<T>(
  items: T[],
  batchSize: number,
  processor: (item: T) => Promise<void>,
) {
  for (
    let i = 0;
    i < items.length;
    i += batchSize
  ) {
    const batch = items.slice(
      i,
      i + batchSize
    );

    await Promise.all(
      batch.map(processor)
    );
  }
}
```

Usage:

```typescript
await processInBatches(
  userIds,
  10,
  async (userId) => {
    await updateUser(userId);
  }
);
```

This processes up to ten items concurrently before moving to the next batch.

Batch processing is useful for:

* Bulk database updates.
* Importing records.
* Sending notifications.
* Data migration.
* Background processing.

The example processes batches sequentially. A production implementation may also need cancellation, error handling, retry policies, and partial-failure reporting.

# 🗁 Race Conditions

A race condition occurs when the result of an operation depends on the timing or interleaving of concurrent operations.

Example:

Two requests attempt to withdraw money from the same account.

Initial balance:

```text
Balance = 100
```

Two concurrent withdrawals:

```text
Request A: Withdraw 80
Request B: Withdraw 80
```

A problematic execution:

```text
Request A reads balance = 100
Request B reads balance = 100

Request A checks sufficient funds
Request B checks sufficient funds

Request A writes balance = 20
Request B writes balance = 20
```

Both requests may incorrectly report success even though the account should not allow both withdrawals.

The final balance is 20 instead of rejecting one transaction.

This is a race condition.

# 🗁 Preventing Race Conditions

Race conditions can be prevented through appropriate coordination and data consistency mechanisms.

Common techniques include:

* Database transactions.
* Row-level locking.
* Optimistic concurrency control.
* Atomic operations.
* Unique constraints.
* Distributed locks.
* Idempotency keys.
* Carefully designed state transitions.

For example, a conditional SQL update can prevent a balance from becoming negative:

```sql
UPDATE accounts
SET balance = balance - 80
WHERE id = 1
  AND balance >= 80;
```

The application should inspect the number of affected rows.

If zero rows were updated, the withdrawal was not accepted.

This approach performs the balance condition and update as one atomic database statement.

For more complex operations, use transactions and appropriate isolation or locking strategies.

# 🗁 Database Concurrency

Databases support concurrent transactions while maintaining data integrity.

Important concepts include:

**Transactions**

A transaction groups operations into a logical unit.

**Isolation Levels**

Isolation levels define how concurrent transactions interact and which anomalies are possible.

**Row-Level Locks**

Locks restrict conflicting modifications to specific rows.

**Optimistic Concurrency Control**

Operations verify that the data has not changed before committing an update.

**Deadlocks**

Deadlocks occur when transactions wait on resources held by one another, creating a cycle of dependencies.

Example of a transaction:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

A production transfer operation must also validate account balances, handle failures, and apply suitable locking or isolation rules.

# 🗁 Optimistic Concurrency Control

Optimistic concurrency control assumes that conflicts are relatively uncommon.

A common implementation uses a version column.

Example table:

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(255),
    stock INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1
);
```

Update the stock only when the version matches:

```sql
UPDATE products
SET
    stock = stock - 1,
    version = version + 1
WHERE id = 10
  AND version = 5
  AND stock > 0;
```

If another transaction already changed the record, the version condition will fail.

The application can then reload the latest state and decide whether to retry.

This technique is useful when conflicting updates are relatively infrequent.

# 🗁 Worker Threads in Node.js

Worker threads allow JavaScript code to execute in parallel using separate threads.

They are useful for CPU-intensive operations.

Example:

```typescript
import {
  Worker,
} from "node:worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url),
  {
    workerData: {
      input: 100000000,
    },
  }
);

worker.on("message", (result) => {
  console.log("Result:", result);
});

worker.on("error", (error) => {
  console.error(error);
});

worker.on("exit", (code) => {
  if (code !== 0) {
    console.error(
      `Worker stopped with exit code ${code}`
    );
  }
});
```

Worker implementation:

```typescript
import {
  parentPort,
  workerData,
} from "node:worker_threads";

let result = 0;

for (let i = 0; i < workerData.input; i++) {
  result += i;
}

parentPort?.postMessage(result);
```

Worker threads are appropriate for:

* Image processing.
* Data compression.
* CPU-intensive calculations.
* Large transformations.
* Computational tasks.

They are generally unnecessary for ordinary asynchronous I/O operations.

# 🗁 Child Processes

Node.js can create separate operating-system processes using the `node:child_process` module.

Example:

```typescript
import {
  execFile,
} from "node:child_process";

execFile(
  "node",
  ["script.js"],
  (error, stdout, stderr) => {
    if (error) {
      console.error(error);
      return;
    }

    console.log(stdout);
  }
);
```

Child processes provide process-level isolation and can run independent programs.

They are useful for:

* Running external commands.
* Executing separate applications.
* Process isolation.
* CPU-intensive workloads.
* Running tools that are not implemented in JavaScript.

Unlike worker threads, child processes have separate process memory spaces and generally involve greater communication and resource overhead.

# 🗁 Concurrency in Backend APIs

A backend API may handle many requests concurrently.

Example:

```text
                 Incoming Requests
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Request A   Request B   Request C
             |           |           |
             v           v           v
          Database    Redis       External API
             |           |           |
             +-----------+-----------+
                         |
                         v
                   HTTP Responses
```

The server coordinates independent operations while managing shared resources.

Important design considerations include:

* Connection pool limits.
* Request timeouts.
* Bounded concurrency.
* Error handling.
* Cancellation.
* Rate limiting.
* Resource isolation.
* Database transaction boundaries.

# 🗁 Concurrency in Background Workers

Background job systems use concurrency to process multiple jobs simultaneously.

Example:

```text
                 Job Queue
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Worker 1   Worker 2   Worker 3
          |          |          |
          v          v          v
       Job A      Job B      Job C
```

A worker system can increase throughput by running multiple workers.

However, the number of workers must account for:

* CPU and memory capacity.
* Database connection limits.
* External API rate limits.
* Job execution time.
* Queue processing guarantees.
* Duplicate job execution.

Concurrency should be configured according to the workload rather than increased without measurement.

# 🗁 Distributed Concurrency

Distributed systems process operations across multiple application instances or machines.

Example:

```text
                 Load Balancer
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Server A     Server B     Server C
          |            |            |
          +------------+------------+
                       |
                       v
                    Database
```

Each server can process requests concurrently.

However, distributed concurrency introduces additional challenges:

* Shared-state coordination.
* Race conditions.
* Distributed locking.
* Duplicate execution.
* Message delivery guarantees.
* Network failures.
* Data consistency.
* Idempotency.

An in-memory lock inside one server does not coordinate operations across multiple application instances.

For shared resources, use database-level coordination or an appropriate distributed coordination mechanism.

# 🗁 Distributed Locks

A distributed lock coordinates access to a shared resource across multiple processes or machines.

For example, two application instances should not process the same exclusive scheduled task simultaneously.

A distributed lock can be implemented using:

* Redis.
* Database locking.
* Dedicated coordination services.

A distributed lock should account for:

* Lock expiration.
* Ownership.
* Failure recovery.
* Network partitions.
* Lease renewal.
* Safe release.
* Fencing tokens when stale lock holders could still modify shared state.

A lock with a fixed expiration alone does not guarantee that an old owner cannot continue operating after its lease expires.

Distributed locks should be used only when their coordination guarantees are appropriate for the operation.

# 🗁 Deadlocks

A deadlock occurs when multiple operations wait indefinitely for resources held by one another.

Example:

```text
Transaction A:
Locks Resource 1
Waits for Resource 2

Transaction B:
Locks Resource 2
Waits for Resource 1
```

Neither transaction can proceed.

Common prevention strategies include:

* Acquiring resources in a consistent order.
* Keeping transactions short.
* Avoiding unnecessary locks.
* Using appropriate isolation levels.
* Detecting and retrying deadlocked transactions safely.

Deadlocks should be handled as expected database concurrency events rather than assumed to be impossible.

# 🗁 Backpressure

Backpressure is a mechanism that prevents a system from accepting or producing work faster than downstream components can process it.

Example:

```text
Incoming Work: 10,000 tasks/second
Processing:     2,000 tasks/second

Backlog:        Growing
```

Without control, the backlog can consume memory and increase latency.

Backpressure techniques include:

* Bounded queues.
* Rate limiting.
* Concurrency limits.
* Request rejection.
* Producer throttling.
* Streaming flow control.
* Load shedding.

Backpressure is essential for systems that process streams, messages, and large volumes of concurrent requests.

# 🗁 Measuring Concurrency

Concurrency can be measured by tracking active operations.

For an HTTP server, an in-flight request gauge can represent the number of requests currently being processed.

Example using `prom-client`:

```typescript
import {
  Gauge,
} from "prom-client";

const activeRequests = new Gauge({
  name: "http_active_requests",
  help: "Number of HTTP requests currently in progress",
});

app.use((req, res, next) => {
  activeRequests.inc();

  res.on("finish", () => {
    activeRequests.dec();
  });

  res.on("close", () => {
    // Handle connections that close before
    // normal response completion.
  });

  next();
});
```

A production implementation should ensure that each request decrements the gauge exactly once, including aborted connections and exceptional paths.

Monitor concurrency alongside:

* Request throughput.
* Request latency.
* Error rate.
* Event loop utilization.
* CPU utilization.
* Memory usage.
* Database connection usage.
* Queue depth.

# 🗁 Common Concurrency Mistakes

**Confusing Concurrency With Parallelism**

Concurrency does not automatically mean multiple CPU cores execute tasks simultaneously.

**Using Promise.all() for Unbounded Workloads**

Launching thousands of operations can exhaust resources.

**Ignoring Race Conditions**

Concurrent modifications can produce incorrect application state.

**Blocking the Event Loop**

CPU-intensive synchronous operations can delay unrelated requests.

**Using Worker Threads for Ordinary I/O**

Worker threads introduce overhead when asynchronous I/O would be more appropriate.

**Assuming In-Memory Locks Work Across Servers**

A process-local lock does not coordinate distributed instances.

**Ignoring Cancellation**

Unnecessary operations may continue consuming resources after the original request has failed or been abandoned.

**Ignoring Backpressure**

Accepting unlimited work can cause queues and memory usage to grow uncontrollably.

**Creating Excessive Workers**

Too many workers can increase scheduling overhead and resource contention.

# 🗁 Practical Exercise

Build a backend application that processes concurrent user requests and background jobs.

**Application Requirements**

* Create an Express API.
* Add a PostgreSQL database.
* Add a Redis connection.
* Create an endpoint that retrieves user information.
* Create an endpoint that updates account balances.
* Add a background job queue.
* Implement a CPU-intensive operation.

**Concurrency Tasks**

* Implement sequential database operations.
* Convert independent operations to `Promise.all()`.
* Compare execution times.
* Introduce a concurrency limiter.
* Process records in batches.
* Run CPU-intensive work using worker threads.

**Race Condition Tasks**

* Create two simultaneous withdrawal requests.
* Reproduce an unsafe balance update.
* Implement a database transaction.
* Add conditional updates or optimistic concurrency control.
* Verify that the balance remains correct.

**Distributed Tasks**

* Run multiple application instances.
* Process jobs concurrently.
* Introduce a distributed lock for an exclusive task.
* Test duplicate job execution.
* Implement idempotent processing.
* Add bounded queues and backpressure.

**Measurement Tasks**

* Record active HTTP requests.
* Measure throughput.
* Measure P50, P95, and P99 latency.
* Monitor database connections.
* Monitor event loop utilization.
* Compare results under different concurrency levels.

# 🗁 Knowledge Check

* What is concurrency?
* What is the difference between concurrency and parallelism?
* What is sequential execution?
* When should independent operations execute concurrently?
* What is the difference between I/O-bound and CPU-bound work?
* How does the Node.js event loop support concurrency?
* What is the role of the call stack?
* What is the difference between microtasks and timer callbacks?
* How do async/await and Promises work?
* What are the differences between `Promise.all()`, `Promise.allSettled()`, `Promise.race()`, and `Promise.any()`?
* Why should concurrency sometimes be limited?
* What is batch processing?
* What is a race condition?
* How can database transactions prevent inconsistent updates?
* What is optimistic concurrency control?
* What are worker threads?
* What is the difference between worker threads and child processes?
* How does concurrency work in background job systems?
* What is a distributed lock?
* What is a deadlock?
* What is backpressure?
* How can active concurrency be measured?
* Why should concurrency be evaluated alongside latency and throughput?

# 🗁 Key Takeaways

* Concurrency allows multiple tasks to make progress during overlapping periods.
* Parallelism means executing multiple tasks simultaneously.
* I/O-bound workloads benefit from asynchronous I/O.
* CPU-bound workloads may benefit from worker threads or separate processes.
* Node.js uses an event-driven architecture and event loop to manage asynchronous work.
* `Promise.all()` is useful for independent operations when every result is required.
* Concurrency limits protect shared resources from excessive workload.
* Race conditions can cause inconsistent application state.
* Transactions, atomic updates, and optimistic concurrency control help maintain data integrity.
* Distributed systems require coordination across multiple processes and machines.
* Distributed locks must account for ownership, expiration, and stale lock holders.
* Backpressure prevents producers from overwhelming consumers.
* Effective concurrency management balances throughput, latency, reliability, and resource consumption.

# 🗁 Further Reading

* [Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
* [Node.js Worker Threads](https://nodejs.org/api/worker_threads.html)
* [Node.js Child Processes](https://nodejs.org/api/child_process.html)
* [MDN JavaScript Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
* [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [Redis Distributed Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
* [Prometheus Instrumentation](https://prometheus.io/docs/practices/instrumentation/)
* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
