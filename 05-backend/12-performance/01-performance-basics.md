# Performance Basics

Performance basics cover the fundamental concepts, measurements, and techniques used to understand and improve application performance.

In backend development, performance is not simply about making code execute faster. It involves ensuring that an application processes requests efficiently, uses resources responsibly, and maintains acceptable response times under different workloads.

A well-performing backend should be able to:

* Respond to requests quickly.
* Handle multiple concurrent operations.
* Process increasing workloads.
* Use CPU and memory efficiently.
* Communicate with databases and external services effectively.
* Maintain predictable behavior under load.
* Recover gracefully from temporary performance problems.

Understanding these fundamentals is essential before attempting advanced performance optimization.

# 🗁 What Is Performance Engineering?

Performance engineering is the systematic practice of designing, measuring, analyzing, and optimizing software to meet defined performance requirements.

It considers performance throughout the software development lifecycle rather than treating optimization as a final development task.

Its main activities include:

* Defining performance requirements.
* Establishing performance budgets.
* Measuring application behavior.
* Identifying bottlenecks.
* Profiling application execution.
* Optimizing inefficient operations.
* Testing under realistic workloads.
* Monitoring production performance.

For example, a backend API might have these requirements:

```text
API P95 Latency:       < 300ms
API P99 Latency:       < 800ms
Expected Throughput:  2,000 requests/second
Error Rate:            < 1%
Memory Limit:          512MB
```

These requirements provide measurable targets for development and testing.

# 🗁 Performance Characteristics

Backend performance is evaluated through several characteristics.

**Responsiveness**

How quickly the application responds to a request.

**Throughput**

How much work the application completes within a period.

**Concurrency**

How effectively the application handles overlapping operations.

**Scalability**

How well the application maintains performance as workload increases.

**Resource Efficiency**

How effectively the application uses available CPU, memory, disk, and network resources.

**Stability**

How consistently the application performs over time without unexpected degradation.

These characteristics are related, but improving one does not automatically improve all the others.

# 🗁 Latency

Latency measures the time required to complete an operation.

For a backend API, request latency is generally measured from the time the server receives a request until it completes the response.

Example:

```text
Client Request
      |
      v
Request Received
      |
      v
Authentication       10ms
      |
      v
Business Logic       20ms
      |
      v
Database Query       80ms
      |
      v
Response Processing 10ms
      |
      v
Response Completed

Total Server Duration = 120ms
```

Lower latency generally means faster application responses.

However, latency depends on several factors:

* Application execution time.
* Database query duration.
* Network communication.
* External API calls.
* Queue processing.
* Serialization and deserialization.
* Resource contention.
* Operating system scheduling.

# 🗁 Latency vs Response Time

These terms are sometimes used interchangeably, but their precise meaning depends on the measurement context.

**Latency** generally refers to the time taken for an operation or request to complete, or to a particular delay within a system.

**Response Time** generally refers to the elapsed time between submitting a request and receiving its response.

For an HTTP client, response time may include:

* DNS lookup.
* TCP connection establishment.
* TLS negotiation.
* Network transmission.
* Server processing.
* Response transmission.

Server-side request duration may measure only the time spent inside the backend application.

Therefore, client-observed response time and server-side processing duration are not necessarily equal.

# 🗁 Throughput

Throughput measures the amount of work completed per unit of time.

For HTTP applications, it is commonly expressed as:

* Requests per second (RPS).
* Requests per minute.
* Transactions per second (TPS).

Example:

```text
Total Requests: 120,000
Test Duration: 60 seconds

Throughput = Total Requests / Duration

Throughput = 120,000 / 60

Throughput = 2,000 requests/second
```

Throughput helps evaluate application capacity.

However, throughput must be considered alongside latency and error rate.

An application that processes 10,000 requests per second but takes 15 seconds to respond may not satisfy its performance requirements.

# 🗁 Concurrency

Concurrency refers to multiple operations making progress during overlapping periods.

A backend application commonly handles many requests concurrently.

Example:

```text
Time
 |
 +------------------------------------>

Request A:  [==========]
Request B:     [==========]
Request C:        [==========]
Request D:             [==========]
```

The operations overlap instead of waiting for one request to finish before starting another.

Concurrency is important for:

* HTTP request processing.
* Database queries.
* External API calls.
* Message processing.
* File operations.
* Background jobs.

In Node.js, asynchronous I/O allows many operations to remain in progress while the event loop processes other callbacks.

# 🗁 Parallelism

Parallelism means multiple operations execute at the same time, generally using multiple CPU cores or execution units.

Example:

```text
CPU Core 1: [Task A] [Task C]

CPU Core 2: [Task B] [Task D]
```

Concurrency and parallelism are related but different.

| Concurrency | Parallelism |
| --- | --- |
| Multiple operations make progress over overlapping periods | Multiple operations execute simultaneously |
| Can occur on a single CPU core | Usually requires multiple execution resources |
| Focuses on managing multiple operations | Focuses on simultaneous execution |
| Common in asynchronous I/O | Common in CPU-intensive workloads |

For example, a Node.js application can handle multiple concurrent network requests without executing all JavaScript code in parallel.

For CPU-intensive tasks, Node.js worker threads can provide parallel execution.

# 🗁 Capacity

Capacity describes the workload a system can handle while satisfying its performance and reliability requirements.

For example:

```text
Maximum Sustainable Throughput: 3,000 RPS

P95 Latency Target: 300ms

Error Rate Target: < 1%
```

A system should not be considered capable of handling 3,000 requests per second merely because it can briefly reach that throughput.

The workload must remain sustainable while meeting the defined latency and error-rate requirements.

Capacity depends on:

* CPU resources.
* Memory availability.
* Database capacity.
* Network bandwidth.
* Application architecture.
* Connection pool configuration.
* Request complexity.
* External dependencies.

# 🗁 Resource Utilization

Resource utilization describes how much available infrastructure capacity an application consumes.

Important resource categories include:

**CPU Utilization**

Measures processor usage.

High CPU utilization may indicate:

* Expensive computations.
* Inefficient algorithms.
* Excessive serialization.
* Heavy encryption operations.
* Blocking JavaScript execution.

**Memory Utilization**

Measures memory consumption.

High memory utilization may indicate:

* Memory leaks.
* Large in-memory datasets.
* Unbounded caches.
* Excessive object allocation.
* Large request or response buffers.

**Disk I/O**

Measures storage operations.

High disk activity may result from:

* Database reads and writes.
* File processing.
* Logging.
* Temporary file generation.
* Storage bottlenecks.

**Network I/O**

Measures data transferred across network interfaces.

High network utilization may result from:

* Large API payloads.
* Frequent service-to-service communication.
* Excessive external API calls.
* Large file transfers.

# 🗁 The Four Golden Signals

The Four Golden Signals are a practical framework for monitoring service behavior.

They include:

**Latency**

How long requests take to complete.

**Traffic**

How much demand the system receives.

**Errors**

How frequently requests fail.

**Saturation**

How close the system is to exhausting its available resources.

Example:

| Signal | Example Metric |
| --- | --- |
| Latency | HTTP P95 duration |
| Traffic | Requests per second |
| Errors | HTTP 5xx percentage |
| Saturation | CPU and memory utilization |

These signals provide a useful starting point for backend performance monitoring.

# 🗁 Average vs Percentile Measurements

Average latency provides an overall measurement but can hide slow requests.

Consider these request durations:

```text
10ms
20ms
30ms
40ms
50ms
60ms
70ms
80ms
90ms
1000ms
```

Average latency:

```text
(10 + 20 + 30 + 40 + 50 +
 60 + 70 + 80 + 90 + 1000) / 10

= 145ms
```

Although most requests are fast, one request takes one second.

The average alone does not communicate this behavior effectively.

Percentiles provide additional insight.

| Percentile | Meaning |
| --- | --- |
| P50 | 50% of requests complete within this duration |
| P75 | 75% complete within this duration |
| P90 | 90% complete within this duration |
| P95 | 95% complete within this duration |
| P99 | 99% complete within this duration |
| P99.9 | 99.9% complete within this duration |

For example:

```text
P50:  80ms
P90: 150ms
P95: 220ms
P99: 500ms
```

Percentiles help identify slow requests and tail-latency problems.

# 🗁 Tail Latency

Tail latency describes the slowest portion of request-duration distributions.

P95, P99, and P99.9 are commonly used to evaluate tail latency.

Tail latency becomes especially important in distributed systems.

Consider an API request that depends on several downstream services:

```text
API Gateway
    |
    +---- User Service       30ms
    |
    +---- Product Service    40ms
    |
    +---- Inventory Service  900ms
    |
    +---- Pricing Service    35ms
```

The slow inventory service can dominate the overall request duration.

Tail latency can be caused by:

* Database contention.
* Network delays.
* Garbage collection.
* Resource saturation.
* Uneven workload distribution.
* Slow external dependencies.
* Queue backlogs.

Monitoring only average latency can hide these problems.

# 🗁 Little's Law

Little's Law is a fundamental relationship between concurrency, throughput, and time spent in a system.

The formula is:

\[
L = \lambda W
\]

Where:

* \(L\) = Average number of items in the system.
* \(\lambda\) = Average throughput or arrival rate.
* \(W\) = Average time spent in the system.

Example:

```text
Throughput = 100 requests/second

Average Response Time = 0.2 seconds

Average Concurrent Requests:

L = 100 × 0.2

L = 20 requests
```

This means approximately 20 requests are in the system on average under the stated steady-state conditions.

Little's Law is useful for:

* Capacity planning.
* Estimating concurrency.
* Understanding queue behavior.
* Evaluating request-processing systems.
* Reasoning about workload and latency.

# 🗁 Performance Bottlenecks

A bottleneck is a component that limits the performance of the overall system.

Common backend bottlenecks include:

**CPU Bottlenecks**

* Complex calculations.
* Inefficient algorithms.
* Excessive JSON serialization.
* Synchronous blocking operations.

**Memory Bottlenecks**

* Memory leaks.
* Unbounded caches.
* Large data structures.
* Excessive object allocation.

**Database Bottlenecks**

* Missing indexes.
* Slow queries.
* Connection pool exhaustion.
* Lock contention.
* N+1 queries.

**Network Bottlenecks**

* Large payloads.
* High network latency.
* Excessive service calls.
* Insufficient bandwidth.

**Application Bottlenecks**

* Sequential processing.
* Poor concurrency management.
* Unnecessary computation.
* Inefficient request handling.

The goal of performance analysis is to identify the actual limiting component rather than optimize unrelated code.

# 🗁 Performance Measurement

Performance should be measured using repeatable and representative tests.

Important measurements include:

* Request latency.
* Throughput.
* Error rate.
* Active connections.
* CPU utilization.
* Memory utilization.
* Database query duration.
* Queue processing time.
* Network throughput.

A useful measurement process includes:

* Define the workload.
* Establish a baseline.
* Execute the test.
* Collect measurements.
* Analyze results.
* Identify bottlenecks.
* Apply an optimization.
* Repeat the test.

Without a baseline, it is difficult to determine whether an optimization actually improved performance.

# 🗁 Benchmarking

Benchmarking measures the performance of an application or operation under controlled conditions.

It is useful for comparing:

* Different algorithms.
* Database query implementations.
* Serialization methods.
* Caching strategies.
* Framework configurations.
* Runtime versions.
* Application releases.

Example using Node.js:

```typescript
import {
  performance,
} from "node:perf_hooks";

function calculateTotal(
  values: number[]
): number {
  return values.reduce(
    (total, value) => total + value,
    0
  );
}

const values = Array.from(
  { length: 100000 },
  (_, index) => index
);

const start = performance.now();

calculateTotal(values);

const end = performance.now();

console.log({
  executionTimeMs: end - start,
});
```

This measures one execution of a function.

For reliable benchmarking, repeat operations, warm up the runtime where appropriate, avoid unrelated system activity, and compare results across multiple runs.

Microbenchmarks should not be treated as proof of real-world application performance.

# 🗁 Profiling

Profiling examines application execution to identify where resources and time are being consumed.

Common profiling approaches include:

**CPU Profiling**

Identifies functions that consume significant processor time.

**Memory Profiling**

Identifies memory allocation patterns, retained objects, and potential memory leaks.

**Heap Profiling**

Examines the JavaScript heap and object retention.

**I/O Profiling**

Helps investigate database, filesystem, and network activity.

Node.js provides built-in profiling capabilities through its inspector and diagnostic tooling.

# 🗁 Performance in Node.js

Node.js is designed around an event-driven, non-blocking I/O architecture.

Its performance characteristics are influenced by:

* The JavaScript event loop.
* The V8 engine.
* Asynchronous I/O.
* Garbage collection.
* Worker threads.
* The libuv thread pool.
* Native modules.
* Operating system resources.

Node.js is particularly effective for applications involving substantial network and I/O operations.

However, CPU-intensive JavaScript operations can block the event loop.

# 🗁 Event Loop Performance

The event loop coordinates JavaScript execution and asynchronous callbacks.

A blocking operation prevents the event loop from processing other callbacks until the operation finishes.

Example:

```typescript
import express from "express";

const app = express();

app.get("/blocking", (req, res) => {
  const start = Date.now();

  while (Date.now() - start < 3000) {
    // Blocks JavaScript execution.
  }

  res.json({
    message: "Completed",
  });
});

app.get("/fast", (req, res) => {
  res.json({
    message: "Fast response",
  });
});

app.listen(3000);
```

While `/blocking` executes, the event loop cannot process the `/fast` handler in the same JavaScript execution thread.

This can significantly increase latency for unrelated requests.

Avoid unnecessary synchronous operations inside request handlers.

# 🗁 Asynchronous I/O

Asynchronous I/O allows an application to initiate an operation and continue processing other work while waiting for the result.

Example:

```typescript
async function getUser(userId: string) {
  const user = await database.user.findUnique({
    where: {
      id: userId,
    },
  });

  return user;
}
```

The `await` expression pauses the current asynchronous function until the promise settles. It does not block the Node.js event loop while the database operation is pending.

Asynchronous I/O is useful for:

* Database queries.
* HTTP requests.
* File operations.
* Redis commands.
* Message queue operations.

# 🗁 Worker Threads

Worker threads allow Node.js applications to execute JavaScript in separate threads.

They are useful for CPU-intensive workloads that would otherwise block the main event loop.

Example:

```typescript
import {
  Worker,
} from "node:worker_threads";

const worker = new Worker(
  `
    const {
      parentPort,
    } = require("node:worker_threads");

    let total = 0;

    for (let index = 0; index < 100000000; index++) {
      total += index;
    }

    parentPort.postMessage(total);
  `,
  {
    eval: true,
  }
);

worker.on("message", (result) => {
  console.log("Result:", result);
});

worker.on("error", (error) => {
  console.error("Worker failed:", error);
});
```

This example executes CPU-intensive work in a separate worker thread.

For production applications, consider a reusable worker pool instead of creating a new worker for every operation.

# 🗁 Connection Pooling

Connection pooling reuses established connections rather than creating a new connection for every operation.

Backend applications commonly use connection pools for:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.
* External HTTP connections.

Example using PostgreSQL:

```typescript
import {
  Pool,
} from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,

  max: 20,

  idleTimeoutMillis: 30000,

  connectionTimeoutMillis: 2000,
});
```

The pool maintains a reusable collection of database connections.

Benefits include:

* Reduced connection-establishment overhead.
* Controlled database connections.
* Better resource management.
* Improved request-processing efficiency.

However, pool size must be configured according to database capacity and application concurrency.

# 🗁 Caching Fundamentals

Caching stores frequently accessed data so that repeated operations can avoid expensive work.

Example:

```text
API Request
     |
     v
Cache Lookup
     |
     +---- Hit ----> Return Cached Data
     |
     +---- Miss
            |
            v
       Database Query
            |
            v
       Store in Cache
            |
            v
       Return Result
```

Common caching layers include:

* Browser cache.
* CDN cache.
* Reverse proxy cache.
* Application memory cache.
* Distributed cache.
* Database cache.

Caching can improve latency and reduce database workload.

However, it introduces cache expiration, invalidation, consistency, and memory-management concerns.

# 🗁 Database Query Optimization

Database performance is a major factor in backend application performance.

Consider:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

If the table is large and the filtering column lacks an appropriate index, the database may need to examine many rows.

An index may improve lookup performance:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

Other database optimization techniques include:

* Avoid unnecessary columns.
* Use appropriate indexes.
* Analyze query execution plans.
* Avoid N+1 queries.
* Use pagination.
* Limit unnecessary joins.
* Optimize transactions.
* Configure connection pools.

# 🗁 API Performance Basics

Backend APIs should be designed to process requests efficiently.

Useful techniques include:

* Return only required fields.
* Implement pagination.
* Avoid unnecessary database queries.
* Use appropriate caching.
* Compress suitable responses.
* Avoid excessive external API calls.
* Configure request timeouts.
* Reuse connections.
* Apply rate limiting.
* Move long-running tasks to background workers.

Example paginated endpoint:

```http
GET /api/orders?page=1&limit=20
```

This avoids returning an unnecessarily large collection in a single response.

# 🗁 Performance Testing Basics

Performance testing evaluates application behavior under different workloads.

Common testing types include:

| Testing Type | Purpose |
| --- | --- |
| Load Testing | Evaluate expected workload |
| Stress Testing | Identify behavior beyond expected capacity |
| Spike Testing | Evaluate sudden traffic increases |
| Endurance Testing | Evaluate sustained workload |
| Capacity Testing | Determine sustainable system capacity |

Performance testing should include realistic request patterns, representative datasets, and appropriate concurrency levels.

# 🗁 Performance Optimization Principles

Follow these principles when optimizing backend systems:

* Measure before changing code.
* Identify the actual bottleneck.
* Optimize high-impact operations first.
* Use profiling to understand expensive code paths.
* Avoid unnecessary abstractions in critical execution paths.
* Reduce unnecessary database and network operations.
* Use caching where repeated access justifies it.
* Avoid blocking the event loop.
* Manage concurrency and resource limits.
* Benchmark important changes.
* Validate improvements under realistic workloads.
* Monitor production performance after deployment.

# 🗁 Common Performance Mistakes

**Premature Optimization**

Optimizing code without evidence of a performance problem can introduce unnecessary complexity.

**Focusing Only on Average Latency**

Average latency can hide slow requests and tail-latency problems.

**Ignoring Resource Utilization**

A fast API may still be inefficient if it consumes excessive CPU or memory.

**Using Excessive Concurrency**

More concurrent operations do not always mean higher throughput. They can exhaust database connections and other resources.

**Overusing Caching**

Caching everything can introduce unnecessary complexity and stale data.

**Ignoring Database Performance**

Slow database operations can dominate API response time.

**Blocking the Event Loop**

Long-running synchronous operations can delay every other callback on the same event loop.

**Testing With Unrealistic Data**

Small development datasets may hide database and memory bottlenecks.

**Changing Multiple Variables at Once**

It becomes difficult to identify which change actually improved or degraded performance.

# 🗁 Practical Exercise

Build a small backend application and evaluate its performance.

Your application should include:

* Node.js.
* Express or Fastify.
* PostgreSQL.
* Redis.
* A REST API.
* Performance measurement using `perf_hooks`.
* Load testing using k6 or autocannon.

Complete the following tasks:

* Create a user API.
* Create an order API.
* Add database queries.
* Measure endpoint execution time.
* Record response latency.
* Calculate requests per second.
* Measure CPU and memory usage.
* Implement a paginated endpoint.
* Add Redis caching.
* Compare cached and uncached requests.
* Create a deliberately inefficient database query.
* Identify the bottleneck.
* Add an appropriate database index.
* Compare query execution time before and after optimization.
* Create a CPU-intensive operation.
* Observe its effect on the Node.js event loop.
* Move suitable CPU-intensive work into a worker thread.
* Run a load test with increasing concurrency.
* Document the results.

Record your baseline and optimized measurements:

| Metric | Baseline | Optimized |
| --- | --- | --- |
| P50 Latency | Measure | Measure |
| P95 Latency | Measure | Measure |
| P99 Latency | Measure | Measure |
| Throughput | Measure | Measure |
| CPU Usage | Measure | Measure |
| Memory Usage | Measure | Measure |
| Error Rate | Measure | Measure |

The objective is to understand the fundamental performance characteristics of backend applications and learn how to measure and improve them systematically.

# 🗁 Knowledge Check

* What is performance engineering?
* What are the main characteristics of backend performance?
* What is latency?
* What is the difference between latency and response time?
* What is throughput?
* What is concurrency?
* What is parallelism?
* What is the difference between concurrency and parallelism?
* What is system capacity?
* What is resource utilization?
* What are the Four Golden Signals?
* Why are percentiles useful for latency analysis?
* What is tail latency?
* What is Little's Law?
* What is a performance bottleneck?
* What is benchmarking?
* What is profiling?
* How does the Node.js event loop affect performance?
* What is asynchronous I/O?
* When should worker threads be used?
* What is connection pooling?
* How does caching improve performance?
* Why are database indexes important?
* What are the common types of performance testing?
* Why should optimization be measurement-driven?

# 🗁 Key Takeaways

* Performance engineering is a systematic approach to measuring and improving software efficiency.
* Latency, throughput, concurrency, and resource utilization are fundamental performance characteristics.
* Concurrency and parallelism describe different execution behaviors.
* Percentiles reveal latency distributions more effectively than averages alone.
* Little's Law connects throughput, concurrency, and time spent in a system.
* Performance bottlenecks can occur in application code, databases, networks, and infrastructure.
* Profiling and benchmarking help identify and evaluate optimization opportunities.
* Node.js asynchronous I/O supports high concurrency, while blocking JavaScript can degrade event-loop performance.
* Worker threads are useful for suitable CPU-intensive operations.
* Connection pooling and caching can reduce operational overhead.
* Performance testing validates application behavior under realistic workloads.
* Effective optimization starts with measurement and ends with verification.

# 🗁 Further Reading

* [Node.js Performance Documentation](https://nodejs.org/en/learn/diagnostics)
* [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)
* [Node.js Worker Threads](https://nodejs.org/api/worker_threads.html)
* [Node.js Event Loop Guide](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
* [Google Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/)
* [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
* [PostgreSQL Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html)
* [Prometheus Documentation](https://prometheus.io/docs/)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [Grafana k6 Documentation](https://grafana.com/docs/k6/latest/)
