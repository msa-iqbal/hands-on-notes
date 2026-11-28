# Node.js Performance Basics

Node.js performance refers to how efficiently a Node.js application uses system resources while processing requests, executing tasks, and communicating with external services.

A performant backend application should:

* Respond to requests quickly.
* Handle multiple concurrent operations efficiently.
* Use memory responsibly.
* Avoid unnecessary CPU consumption.
* Scale under increasing workloads.
* Maintain predictable response times.
* Recover gracefully from resource pressure.

Performance is not simply about making code execute faster. It involves understanding the entire application lifecycle, identifying bottlenecks, measuring resource usage, and optimizing the parts that have the greatest impact.

# 🗁 Understanding Node.js Performance

Node.js is designed around an event-driven, non-blocking I/O model.

This architecture makes it particularly effective for applications that perform many concurrent I/O operations, such as:

* REST APIs.
* Real-time applications.
* WebSocket servers.
* Database-backed applications.
* Microservices.
* Streaming applications.
* Network services.

However, Node.js applications can still experience performance problems.

Examples include:

* CPU-intensive JavaScript blocking the event loop.
* Inefficient database queries.
* Excessive memory allocation.
* Large synchronous file operations.
* Unnecessary network requests.
* Poor caching strategies.
* Inefficient serialization and deserialization.
* Too many simultaneous connections.

Understanding these factors is the foundation of backend performance engineering.

# 🗁 Important Performance Metrics

Several metrics help evaluate application performance.

| Metric | Meaning |
| --- | --- |
| Latency | Time required to complete an operation |
| Throughput | Number of operations completed per unit of time |
| CPU utilization | Amount of processor capacity being used |
| Memory usage | Amount of memory consumed |
| Event loop delay | Time the event loop spends waiting before executing scheduled work |
| Request rate | Number of incoming requests per second |
| Error rate | Percentage of operations that fail |
| Concurrency | Number of operations being handled simultaneously |

These metrics should be considered together.

An application may have high throughput but unacceptable latency. Another application may have low CPU utilization but still respond slowly because it is waiting for a database.

# 🗁 Understanding Latency

Latency measures the time required to complete an operation.

For an HTTP API, it commonly refers to the time between receiving a request and completing its response.

Example:

```text
Request Received
      |
      v
Authentication: 5 ms
      |
      v
Database Query: 40 ms
      |
      v
Business Logic: 10 ms
      |
      v
Response Serialization: 5 ms
      |
      v
Response Completed
```

Total application processing time:

```text
5 + 40 + 10 + 5 = 60 ms
```

This is a simplified example. Actual end-to-end latency may also include network transmission, load balancers, queues, and other infrastructure.

Lower latency generally improves application responsiveness.

However, optimizing latency should not come at the expense of correctness, reliability, or maintainability.

# 🗁 Understanding Throughput

Throughput measures how many operations an application completes within a specific period.

For example:

```text
Application A:

500 requests per second

Application B:

1,000 requests per second
```

Application B has higher throughput under the measured conditions.

Throughput depends on several factors:

* Available CPU resources.
* Memory capacity.
* Database performance.
* Network bandwidth.
* Application architecture.
* Concurrency.
* Request complexity.

Throughput should always be measured under a defined workload.

# 🗁 Understanding Concurrency

Concurrency means handling multiple operations during overlapping periods.

Node.js can handle many I/O operations concurrently without creating one JavaScript thread per request.

Example:

```javascript
async function fetchData() {
  const [users, products, orders] = await Promise.all([
    fetchUsers(),
    fetchProducts(),
    fetchOrders(),
  ]);

  return {
    users,
    products,
    orders,
  };
}
```

The operations can progress concurrently while waiting for their respective I/O operations.

This can reduce total waiting time compared with executing independent operations sequentially.

Sequential execution:

```javascript
async function fetchData() {
  const users = await fetchUsers();

  const products = await fetchProducts();

  const orders = await fetchOrders();

  return {
    users,
    products,
    orders,
  };
}
```

If the operations are independent, concurrent execution is often faster.

However, unlimited concurrency is not always beneficial. Excessive concurrent database queries or external API calls can overload downstream services.

# 🗁 Understanding Parallelism

Parallelism means executing multiple operations at the same time using multiple processing resources.

Node.js uses several mechanisms to support parallel work:

* Worker threads.
* Child processes.
* Native asynchronous operations.
* The libuv thread pool for supported operations.

The main JavaScript execution thread typically executes one JavaScript operation at a time.

Worker threads and separate processes can execute JavaScript in parallel.

Example using a worker thread:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker("./worker.js");
```

Worker threads are particularly useful for CPU-intensive JavaScript operations.

# 🗁 Concurrency vs Parallelism

These concepts are related but different.

| Concurrency | Parallelism |
| --- | --- |
| Multiple operations make progress during overlapping periods | Multiple operations execute at the same time |
| Does not require multiple CPU cores | Commonly uses multiple CPU cores |
| Useful for I/O-bound workloads | Useful for CPU-bound workloads |
| Can be implemented on one JavaScript thread | Requires multiple execution resources |

Example:

A Node.js server handling multiple database requests asynchronously demonstrates concurrency.

A Node.js application processing separate image transformations across worker threads demonstrates parallelism.

# 🗁 Understanding I/O-Bound Workloads

An I/O-bound workload spends much of its time waiting for external operations.

Examples:

* Database queries.
* HTTP requests.
* File system operations.
* Network communication.
* Message broker operations.

Node.js is well suited to I/O-bound workloads because non-blocking operations allow the event loop to continue processing other work while an operation is waiting.

Example:

```javascript
import { readFile } from "node:fs/promises";

async function readUserFile() {
  const data = await readFile("./users.json", "utf8");

  return JSON.parse(data);
}
```

The asynchronous file read does not require the JavaScript thread to remain blocked while waiting for the file system operation.

The actual file operation and its completion handling involve Node.js and the underlying operating system.

# 🗁 Understanding CPU-Bound Workloads

A CPU-bound workload spends most of its time performing computations.

Examples:

* Image processing.
* Video encoding.
* Large mathematical calculations.
* Complex data transformations.
* Compression.
* Cryptographic calculations.
* Large JSON transformations.

Consider:

```javascript
function calculate() {
  let total = 0;

  for (let i = 0; i < 10_000_000_000; i++) {
    total += i;
  }

  return total;
}
```

This function performs a large amount of synchronous computation.

While it executes on the main JavaScript thread, the event loop cannot process other JavaScript callbacks.

Consequences may include:

* Slow API responses.
* Delayed timers.
* Delayed network callbacks.
* Increased event loop delay.
* Poor application responsiveness.

For CPU-intensive tasks, consider worker threads or separate processes.

# 🗁 Understanding the Event Loop's Role in Performance

The Node.js event loop coordinates asynchronous callbacks and JavaScript execution.

A blocked event loop can affect the entire application.

Consider:

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
  const start = Date.now();

  while (Date.now() - start < 5000) {
    // Simulate CPU-intensive synchronous work.
  }

  response.end("Completed");
});

server.listen(3000);
```

Each request blocks the JavaScript thread for approximately five seconds.

During that time, other requests cannot have their JavaScript callbacks processed by the same event loop.

A better approach is to move expensive computations to a worker thread or separate service.

# 🗁 Measuring Event Loop Delay

Node.js provides the `monitorEventLoopDelay()` function through the `node:perf_hooks` module.

It helps measure delays in event loop scheduling.

Example:

```javascript
import {
  monitorEventLoopDelay,
} from "node:perf_hooks";

const histogram = monitorEventLoopDelay({
  resolution: 20,
});

histogram.enable();

setInterval(() => {
  console.log({
    mean: histogram.mean / 1e6,
    max: histogram.max / 1e6,
    p99: histogram.percentile(99) / 1e6,
  });

  histogram.reset();
}, 5000);
```

The values are converted from nanoseconds to milliseconds.

Important measurements include:

* Mean delay.
* Maximum delay.
* Percentile delay.

High event loop delay may indicate blocking JavaScript, excessive callback work, or other scheduling pressure.

# 🗁 Understanding CPU Utilization

CPU utilization indicates how much processor capacity an application consumes.

Node.js provides process-level CPU usage information through `process.cpuUsage()`.

Example:

```javascript
const start = process.cpuUsage();

performWork();

const usage = process.cpuUsage(start);

console.log({
  userCPU: usage.user / 1000,
  systemCPU: usage.system / 1000,
});
```

The values are reported in microseconds and converted to milliseconds in this example.

* User CPU time measures time spent executing application code in user space.
* System CPU time measures time spent executing operating-system code on behalf of the process.

CPU usage should be interpreted alongside elapsed time and available CPU capacity.

# 🗁 Understanding Memory Usage

Memory consumption is another important performance metric.

A Node.js process uses several categories of memory.

Examples include:

* JavaScript heap.
* External memory.
* Array buffers.
* Native allocations.
* Code and runtime structures.
* Operating-system-managed memory.

Node.js provides `process.memoryUsage()` to inspect memory statistics.

Example:

```javascript
const memory = process.memoryUsage();

console.log({
  rss: memory.rss / 1024 / 1024,
  heapTotal: memory.heapTotal / 1024 / 1024,
  heapUsed: memory.heapUsed / 1024 / 1024,
  external: memory.external / 1024 / 1024,
  arrayBuffers: memory.arrayBuffers / 1024 / 1024,
});
```

All values are converted to megabytes.

Important properties:

| Property | Meaning |
| --- | --- |
| `rss` | Resident Set Size, the memory occupied by the process in physical memory |
| `heapTotal` | Total memory allocated for the V8 heap |
| `heapUsed` | Memory currently used in the V8 heap |
| `external` | Memory used by C++ objects bound to JavaScript objects |
| `arrayBuffers` | Memory allocated for ArrayBuffer and SharedArrayBuffer, including Node.js Buffer allocations |

RSS is not the same as JavaScript heap usage.

An application can have relatively low heap usage while consuming substantial external memory.

# 🗁 Understanding Garbage Collection

JavaScript uses automatic memory management.

The V8 engine periodically identifies objects that are no longer reachable and reclaims their memory.

This process is called garbage collection.

Example:

```javascript
function createTemporaryData() {
  let data = new Array(1_000_000).fill("temporary");

  console.log(data.length);

  data = null;
}

createTemporaryData();
```

After the function completes, the array may become eligible for garbage collection if no other references exist.

Garbage collection does not necessarily happen immediately.

Excessive object creation, retained references, and large memory allocations can increase garbage collection pressure.

Potential consequences include:

* Increased CPU usage.
* Memory pressure.
* Longer garbage collection pauses.
* Higher latency.
* Application instability.

# 🗁 Understanding Memory Leaks

A memory leak occurs when an application retains references to objects that are no longer needed.

Because those objects remain reachable, garbage collection cannot reclaim them.

Example:

```javascript
const cache = [];

function storeRequest(request) {
  cache.push(request);
}
```

If every request is stored indefinitely, the array grows continuously.

This can cause increasing memory consumption.

Common sources of memory leaks include:

* Unbounded caches.
* Global arrays and maps.
* Event listeners that are never removed.
* Unreleased timers.
* Closures retaining unnecessary objects.
* Long-lived references to request or response objects.
* Improperly managed connections.

A better cache design uses expiration, eviction, or explicit size limits.

# 🗁 Understanding Blocking and Non-Blocking Operations

Blocking operations prevent the current JavaScript execution thread from progressing until the operation completes.

Example:

```javascript
import { readFileSync } from "node:fs";

const data = readFileSync("./large-file.txt", "utf8");

console.log(data);
```

This synchronous file operation blocks the event loop while reading the file.

An asynchronous alternative:

```javascript
import { readFile } from "node:fs/promises";

const data = await readFile("./large-file.txt", "utf8");

console.log(data);
```

For server applications, asynchronous I/O is generally preferable when blocking the event loop would affect other requests.

However, asynchronous code is not automatically faster in every situation. The correct approach depends on the workload and execution environment.

# 🗁 Understanding the libuv Thread Pool

Node.js uses libuv to provide asynchronous I/O and event-loop functionality.

Some operations use libuv's thread pool rather than performing all work directly on the event loop.

Examples include:

* Certain file system operations.
* Some DNS operations.
* Selected cryptographic operations.
* Compression operations.

The thread pool has a configurable size through the `UV_THREADPOOL_SIZE` environment variable.

Example:

```bash
UV_THREADPOOL_SIZE=8 node app.js
```

This configures the libuv thread pool to use eight worker threads.

Increasing the thread pool size can help workloads that heavily depend on supported thread-pool operations.

However, it is not a universal performance optimization.

More threads can increase memory consumption and scheduling overhead. Benchmark changes under realistic workloads.

# 🗁 Understanding Request Processing Overhead

Every HTTP request involves multiple operations.

A typical backend request may include:

```text
Incoming Request
      |
      v
HTTP Parsing
      |
      v
Middleware
      |
      v
Authentication
      |
      v
Validation
      |
      v
Business Logic
      |
      v
Database Operations
      |
      v
Response Serialization
      |
      v
Outgoing Response
```

Each stage contributes to total latency.

A slow endpoint should be investigated stage by stage rather than optimized blindly.

For example, a database query may take 400 ms while the remaining application logic takes only 10 ms.

Optimizing JavaScript in that case would have little impact on total response time.

# 🗁 Understanding Serialization Costs

Backend applications frequently convert JavaScript objects into JSON.

Example:

```javascript
const user = {
  id: 101,
  name: "John",
  email: "john@example.com",
};

const json = JSON.stringify(user);
```

Serialization and deserialization consume CPU time and may allocate additional memory.

Large nested objects can increase this overhead.

Useful optimization practices include:

* Avoid returning unnecessary fields.
* Avoid unnecessarily deep object structures.
* Paginate large responses.
* Use streaming when appropriate.
* Avoid repeatedly serializing the same unchanged data.
* Measure before introducing specialized serialization libraries.

# 🗁 Understanding Database Performance

Database operations are often among the largest contributors to backend latency.

Common database performance problems include:

* Missing indexes.
* Inefficient queries.
* N+1 query problems.
* Excessive database round trips.
* Large result sets.
* Poor connection pool configuration.
* Unnecessary transactions.
* Lock contention.

Example of an inefficient query pattern:

```javascript
const users = await database.user.findMany();

for (const user of users) {
  user.orders = await database.order.findMany({
    where: {
      userId: user.id,
    },
  });
}
```

This can generate one query for users and one additional query for each user.

A more efficient approach may retrieve related data in a single query:

```javascript
const users = await database.user.findMany({
  include: {
    orders: true,
  },
});
```

The exact query capabilities depend on the database library and ORM.

Always inspect generated SQL and query execution plans before assuming that a particular ORM operation is efficient.

# 🗁 Understanding Connection Pooling

Creating a new database connection for every request introduces unnecessary overhead.

Connection pooling maintains reusable database connections.

Example:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,
});

const result = await pool.query(
  "SELECT * FROM users WHERE id = $1",
  [101]
);

console.log(result.rows);
```

The pool reuses available connections instead of creating a new connection for every query.

Pool configuration should account for:

* Expected request concurrency.
* Database connection limits.
* Number of application instances.
* Query duration.
* Database server capacity.

An excessively large pool can overload the database rather than improve performance.

# 🗁 Understanding Caching

Caching stores reusable data so that future requests can avoid expensive operations.

Example:

```javascript
const cache = new Map();

async function getUser(userId) {
  if (cache.has(userId)) {
    return cache.get(userId);
  }

  const user = await database.user.findUnique({
    where: {
      id: userId,
    },
  });

  cache.set(userId, user);

  return user;
}
```

This example demonstrates a basic in-memory cache.

A production cache should consider:

* Expiration.
* Maximum size.
* Cache invalidation.
* Data consistency.
* Concurrent requests.
* Distributed deployment.

For multiple Node.js instances, an external cache such as Redis may be more appropriate.

Caching is useful when the cost of retrieving data is high and the data can safely be reused.

# 🗁 Understanding Backpressure

Backpressure occurs when data is produced faster than it can be consumed.

For example, a server may read a large file faster than the network can transmit it.

Without backpressure, buffers can grow and consume excessive memory.

Node.js streams provide mechanisms for handling backpressure.

Example:

```javascript
import { createReadStream } from "node:fs";
import { createWriteStream } from "node:fs";

const source = createReadStream("./input.txt");

const destination = createWriteStream("./output.txt");

source.pipe(destination);
```

The stream system coordinates data flow so that the writable stream can signal when it is unable to accept more data immediately.

For more complex pipelines, prefer `node:stream/promises` and its `pipeline()` function to handle errors and cleanup.

# 🗁 Understanding Request Concurrency Limits

Allowing unlimited concurrent operations can overwhelm an application or its dependencies.

For example:

```javascript
const results = await Promise.all(
  thousandsOfRequests.map((request) => processRequest(request))
);
```

This can create thousands of concurrent operations.

Possible consequences include:

* High memory usage.
* Database connection exhaustion.
* External API rate limiting.
* Increased latency.
* Resource contention.

A concurrency limiter can control the number of simultaneous operations.

Example using a simple worker pattern:

```javascript
async function processWithLimit(items, limit, handler) {
  const results = new Array(items.length);

  let nextIndex = 0;

  async function worker() {
    while (true) {
      const index = nextIndex++;

      if (index >= items.length) {
        return;
      }

      results[index] = await handler(items[index]);
    }
  }

  const workers = Array.from(
    { length: Math.min(limit, items.length) },
    () => worker()
  );

  await Promise.all(workers);

  return results;
}
```

Usage:

```javascript
const results = await processWithLimit(
  userIds,
  5,
  async (userId) => fetchUser(userId)
);
```

This implementation processes at most five items concurrently while preserving the original result order.

For production applications, established concurrency-control libraries may provide additional features such as cancellation and error policies.

# 🗁 Understanding Horizontal and Vertical Scaling

Scaling increases an application's ability to handle workloads.

**Vertical scaling**

Vertical scaling means increasing the resources available to one machine.

Examples:

* More CPU cores.
* More memory.
* Faster storage.
* Higher network capacity.

**Horizontal scaling**

Horizontal scaling means running multiple application instances.

Example:

```text
             Load Balancer
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Node.js  Node.js  Node.js
       Instance Instance Instance
          |        |        |
          +--------+--------+
                   |
                   v
                Database
```

Horizontal scaling can increase capacity and improve availability.

However, it introduces additional architectural considerations:

* Shared session storage.
* Distributed caching.
* Load balancing.
* Database connection management.
* Message processing coordination.
* Distributed tracing.
* Application statelessness.

# 🗁 Measuring Performance with Node.js

Node.js provides the `node:perf_hooks` module for performance measurement.

Example:

```javascript
import {
  performance,
} from "node:perf_hooks";

const start = performance.now();

performTask();

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

`performance.now()` provides a high-resolution timestamp suitable for measuring elapsed time.

For asynchronous operations:

```javascript
import {
  performance,
} from "node:perf_hooks";

const start = performance.now();

await fetchData();

const end = performance.now();

console.log(`Operation took ${end - start} ms`);
```

For more advanced measurements, the Performance API provides marks and measures.

Example:

```javascript
import {
  performance,
} from "node:perf_hooks";

performance.mark("task-start");

await performTask();

performance.mark("task-end");

performance.measure(
  "task-duration",
  "task-start",
  "task-end"
);

const entries = performance.getEntriesByName("task-duration");

console.log(entries[0].duration);

performance.clearMarks();
performance.clearMeasures();
```

This is useful for instrumenting application operations.

# 🗁 Understanding Percentiles

Average latency alone does not describe the full performance experience.

Consider these request durations:

```text
10 ms
12 ms
15 ms
18 ms
20 ms
25 ms
30 ms
40 ms
80 ms
1000 ms
```

The average is affected heavily by the slowest request.

Percentiles provide a better understanding of latency distribution.

| Metric | Meaning |
| --- | --- |
| p50 | 50% of requests completed within this time |
| p90 | 90% of requests completed within this time |
| p95 | 95% of requests completed within this time |
| p99 | 99% of requests completed within this time |
| p99.9 | 99.9% of requests completed within this time |

For example:

```text
p50 = 20 ms
p95 = 80 ms
p99 = 500 ms
```

This means most requests are fast, but a small percentage take significantly longer.

Percentile measurements are important when evaluating production APIs.

# 🗁 Common Node.js Performance Problems

| Problem | Possible Cause | Typical Investigation |
| --- | --- | --- |
| Slow API responses | Slow database queries | Query profiling |
| High CPU usage | Expensive JavaScript computation | CPU profiling |
| Increasing memory | Memory leaks | Heap snapshots |
| Delayed callbacks | Event loop blocking | Event loop monitoring |
| High request latency | External service delays | Distributed tracing |
| Slow file processing | Large synchronous operations | Stream and I/O analysis |
| Database connection exhaustion | Poor pool configuration | Connection monitoring |
| Excessive garbage collection | High allocation rate | Heap profiling |
| Unstable throughput | Resource contention | Load testing |

# 🗁 Performance Optimization Workflow

Performance optimization should follow a measurable process.

```text
Identify Performance Problem
          |
          v
Establish Baseline
          |
          v
Collect Metrics
          |
          v
Locate Bottleneck
          |
          v
Understand Root Cause
          |
          v
Implement Optimization
          |
          v
Run Benchmark Again
          |
          v
Compare Results
          |
          v
Monitor in Production
```

A reliable workflow includes:

* Define the performance objective.
* Measure current behavior.
* Reproduce the problem.
* Identify the bottleneck.
* Change one important factor at a time.
* Benchmark the result.
* Verify correctness.
* Monitor the production impact.

Avoid optimizing code based only on assumptions.

# 🗁 Best Practices

* Measure before optimizing.
* Focus on actual bottlenecks.
* Keep the event loop responsive.
* Use asynchronous I/O for appropriate operations.
* Move CPU-intensive work to worker threads or separate processes.
* Avoid unnecessary memory allocations.
* Prevent unbounded caches and collections.
* Use database indexes and efficient queries.
* Configure connection pools appropriately.
* Apply concurrency limits to expensive operations.
* Use streams for large data processing.
* Monitor event loop delay.
* Track memory and CPU utilization.
* Measure latency percentiles instead of relying only on averages.
* Use load testing to evaluate realistic workloads.
* Re-measure after every meaningful optimization.
* Preserve correctness and maintainability while optimizing.

# 🗁 Practical Exercises

* Build a simple Node.js HTTP server.
* Measure request processing time using `performance.now()`.
* Monitor process memory with `process.memoryUsage()`.
* Measure CPU usage with `process.cpuUsage()`.
* Monitor event loop delay using `monitorEventLoopDelay()`.
* Create a CPU-intensive operation and observe its effect on HTTP requests.
* Move the CPU-intensive operation into a worker thread.
* Compare synchronous and asynchronous file operations.
* Implement a simple in-memory cache.
* Add expiration to cached values.
* Simulate an N+1 database query pattern.
* Replace repeated queries with a more efficient query.
* Implement a concurrency limiter.
* Process a large file using streams.
* Benchmark different concurrency limits.
* Record p50, p95, and p99 request latency.
* Run a load test and observe CPU and memory usage.
* Identify and fix a deliberately introduced memory leak.

# 🗁 Key Takeaways

* Node.js performance involves latency, throughput, concurrency, CPU, and memory.
* Node.js is particularly effective for I/O-bound workloads.
* CPU-intensive JavaScript can block the event loop.
* Worker threads and child processes can support parallel computation.
* Memory usage includes heap, external memory, and other process allocations.
* Garbage collection manages unreachable JavaScript objects.
* Memory leaks occur when unnecessary references remain reachable.
* Database queries and network operations are common performance bottlenecks.
* Connection pooling reduces repeated connection overhead.
* Caching can reduce expensive repeated operations.
* Streams help process large data efficiently and manage backpressure.
* Concurrency limits protect applications and downstream services.
* Percentile latency provides more useful insight than averages alone.
* Performance optimization should be based on measurements, not assumptions.
