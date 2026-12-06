# Performance Debugging

Performance debugging is the systematic process of identifying, analyzing, and resolving performance problems in software applications.

The objective is to understand why an application is slower, less responsive, or consumes more resources than expected.

Performance problems can affect:

* Application response time.
* API latency.
* Database query execution.
* CPU and memory consumption.
* Network throughput.
* Browser rendering.
* Concurrent request processing.
* User experience and system reliability.

Performance debugging focuses on measurable evidence rather than assumptions or premature optimization.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand common performance metrics.
* Identify CPU, memory, network, and I/O bottlenecks.
* Profile JavaScript applications.
* Analyze browser performance using DevTools.
* Investigate Node.js performance problems.
* Understand latency, throughput, and resource utilization.
* Apply profiling and benchmarking techniques.
* Validate performance improvements.

# 🗁 Performance Fundamentals

Performance is multidimensional. An application can perform well in one area while experiencing problems in another.

### 🖆 Response Time

Response time is the duration between a request being initiated and the corresponding response becoming available.

Example:

```javascript
const start = performance.now();

const result = performOperation();

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

Response time is commonly measured in milliseconds.

### 🖆 Latency

Latency measures the delay between an action and its corresponding result.

Examples:

* Time required for an API response.
* Network round-trip time.
* Database query execution delay.
* Time required to render an interface.

Low latency is particularly important for interactive applications.

### 🖆 Throughput

Throughput measures how much work a system completes within a specified period.

Examples:

* Requests per second.
* Transactions per second.
* Messages processed per second.
* Files processed per minute.

An application can have low latency for individual requests but poor throughput under heavy concurrency.

### 🖆 Resource Utilization

Resource utilization describes how much of a system resource is being consumed.

Important resources include:

* CPU.
* Memory.
* Disk I/O.
* Network bandwidth.
* Database connections.
* Thread pools.
* Event loop capacity.

### 🖆 Performance Metrics Overview

| Metric | Meaning | Example |
|---|---|---|
| Latency | Delay before a result | 120 ms |
| Throughput | Work completed per unit of time | 500 requests/sec |
| CPU utilization | CPU capacity being consumed | 75% |
| Memory utilization | Memory currently consumed | 2 GB |
| Error rate | Failed operations relative to total operations | 1.5% |
| Apdex | User satisfaction relative to response-time thresholds | 0.92 |

### 🖆 Percentile Latency

Average latency does not reveal the complete performance experience.

Percentiles describe the distribution of response times.

* P50: Median response time.
* P90: 90% of requests complete within this time.
* P95: 95% of requests complete within this time.
* P99: 99% of requests complete within this time.

Example:

| Metric | Response time |
|---|---:|
| P50 | 80 ms |
| P90 | 180 ms |
| P95 | 250 ms |
| P99 | 900 ms |

A high P99 value indicates that a small proportion of requests experience significantly higher latency.

# 🗁 Common Performance Problems

### 🖆 CPU Bottlenecks

A CPU bottleneck occurs when processing demand exceeds available CPU capacity.

Common causes:

* Expensive calculations.
* Inefficient algorithms.
* Excessive serialization and deserialization.
* Repeated data transformations.
* Large synchronous operations.
* Unnecessary loops.
* Excessive regular expression processing.

Example:

```javascript
function findDuplicates(items) {
  const duplicates = [];

  for (let i = 0; i < items.length; i++) {
    for (let j = i + 1; j < items.length; j++) {
      if (items[i] === items[j]) {
        duplicates.push(items[i]);
      }
    }
  }

  return duplicates;
}
```

The nested loops produce O(n²) time complexity.

A more efficient implementation:

```javascript
function findDuplicates(items) {
  const seen = new Set();
  const duplicates = new Set();

  for (const item of items) {
    if (seen.has(item)) {
      duplicates.add(item);
    } else {
      seen.add(item);
    }
  }

  return [...duplicates];
}
```

This implementation has approximately O(n) expected time complexity.

### 🖆 Memory Bottlenecks

Memory-related performance problems include:

* Excessive object allocation.
* Memory leaks.
* Unbounded caches.
* Large in-memory datasets.
* Frequent garbage collection.
* Large Buffer allocations.

These problems can increase garbage collection activity and reduce application responsiveness.

### 🖆 I/O Bottlenecks

I/O bottlenecks occur when an application spends significant time waiting for input or output operations.

Examples:

* Slow database queries.
* Large file operations.
* Remote API calls.
* Disk access.
* Synchronous file operations.
* Slow external services.

### 🖆 Network Bottlenecks

Network bottlenecks can result from:

* Large response payloads.
* High network latency.
* Repeated API requests.
* Missing compression.
* Inefficient caching.
* Excessive connection establishment.
* Slow DNS resolution.

### 🖆 Database Bottlenecks

Database performance problems commonly originate from:

* Missing indexes.
* Inefficient joins.
* Full table scans.
* N+1 queries.
* Lock contention.
* Excessive database round trips.
* Poor query plans.
* Connection pool exhaustion.

### 🖆 Rendering Bottlenecks

Browser rendering problems can originate from:

* Excessive DOM elements.
* Expensive JavaScript execution.
* Layout thrashing.
* Large images.
* Repeated component rendering.
* Expensive CSS selectors or visual effects.
* Main-thread blocking.

# 🗁 Performance Debugging Workflow

A structured workflow helps identify the actual bottleneck.

### 🖆 Investigation Process

```mermaid
flowchart TD
    A[Performance Problem Reported] --> B[Reproduce the Problem]
    B --> C[Measure Baseline]
    C --> D[Collect Performance Metrics]
    D --> E[Identify Bottleneck]
    E --> F[Profile Relevant Operation]
    F --> G[Analyze Root Cause]
    G --> H[Implement Optimization]
    H --> I[Run Benchmark Again]
    I --> J{Performance Improved?}
    J -->|Yes| K[Validate Correctness]
    J -->|No| E
    K --> L[Monitor in Production]
```

### 🖆 Define the Performance Problem

Start by describing the problem precisely.

Weak problem statement:

> The application is slow.

Better problem statement:

> The product listing API has a P95 response time of 1.8 seconds when handling 200 concurrent requests.

A measurable problem statement helps determine whether the optimization is successful.

### 🖆 Reproduce the Problem

Identify the conditions under which the problem occurs.

Consider:

* Request volume.
* Dataset size.
* Concurrent users.
* Browser and device capabilities.
* Network conditions.
* Application state.
* Database state.
* External service dependencies.

### 🖆 Establish a Baseline

Measure performance before changing the implementation.

Record:

* Execution duration.
* P50, P95, and P99 latency.
* Throughput.
* CPU usage.
* Memory consumption.
* Error rate.
* Database query duration.
* Network transfer size.

### 🖆 Identify the Bottleneck

Determine which resource or operation limits performance.

Use profiling tools to identify expensive functions, slow queries, blocking operations, and excessive allocations.

### 🖆 Optimize the Actual Bottleneck

Apply targeted changes rather than optimizing unrelated code.

Possible improvements include:

* Better algorithms.
* Database indexes.
* Query optimization.
* Caching.
* Pagination.
* Streaming.
* Background processing.
* Reduced network requests.
* Smaller payloads.

### 🖆 Validate the Improvement

Run the same workload after optimization.

Compare measurements using consistent test conditions.

A performance improvement should not introduce correctness problems, memory leaks, or increased failure rates.

# 🗁 JavaScript Performance Debugging

JavaScript performance problems often originate from inefficient algorithms, excessive allocations, synchronous processing, and unnecessary rendering work.

### 🖆 Measuring Execution Time

The Performance API provides high-resolution timing.

```javascript
const start = performance.now();

const result = expensiveOperation();

const end = performance.now();

console.log({
  duration: `${(end - start).toFixed(2)} ms`,
  result
});
```

For reusable measurements:

```javascript
function measureExecution(name, callback) {
  const start = performance.now();

  const result = callback();

  const duration = performance.now() - start;

  console.log(`${name}: ${duration.toFixed(2)} ms`);

  return result;
}

measureExecution("Data processing", () => {
  return processLargeDataset();
});
```

This example measures synchronous execution. For asynchronous operations, measure the complete promise lifecycle.

### 🖆 Measuring Asynchronous Operations

```javascript
async function measureAsync(name, callback) {
  const start = performance.now();

  try {
    return await callback();
  } finally {
    const duration = performance.now() - start;

    console.log(`${name}: ${duration.toFixed(2)} ms`);
  }
}

await measureAsync("API request", async () => {
  const response = await fetch("/api/users");

  return response.json();
});
```

### 🖆 Performance Marks and Measures

The Performance API supports named measurements.

```javascript
performance.mark("operation-start");

processLargeDataset();

performance.mark("operation-end");

performance.measure(
  "dataset-processing",
  "operation-start",
  "operation-end"
);

const measurements = performance.getEntriesByName(
  "dataset-processing"
);

console.log(measurements);
```

Named measurements are useful for tracking application operations.

### 🖆 Identifying Expensive Loops

Inefficient approach:

```javascript
const users = getUsers();

const results = [];

for (const user of users) {
  const orders = getOrders();

  results.push({
    user,
    orders: orders.filter(
      (order) => order.userId === user.id
    )
  });
}
```

If `getOrders()` performs expensive work, repeatedly invoking it inside the loop creates unnecessary overhead.

Improved approach:

```javascript
const users = getUsers();
const orders = getOrders();

const results = users.map((user) => ({
  user,
  orders: orders.filter(
    (order) => order.userId === user.id
  )
}));
```

For large datasets, build an index to avoid repeatedly scanning all orders.

```javascript
const ordersByUser = new Map();

for (const order of getOrders()) {
  const userOrders = ordersByUser.get(order.userId) ?? [];

  userOrders.push(order);

  ordersByUser.set(order.userId, userOrders);
}

const results = getUsers().map((user) => ({
  user,
  orders: ordersByUser.get(user.id) ?? []
}));
```

This reduces repeated searching and can improve performance substantially.

# 🗁 Browser Performance Debugging

Browser performance depends on JavaScript execution, rendering, layout, painting, compositing, network activity, and resource loading.

### 🖆 Chrome DevTools Performance Panel

Chrome DevTools provides a Performance panel for recording and analyzing browser activity.

Typical workflow:

1. Open the application.
2. Open Chrome DevTools.
3. Select Performance.
4. Start recording.
5. Perform the slow interaction.
6. Stop recording.
7. Inspect the recorded timeline.
8. Identify expensive operations.

### 🖆 Understanding the Performance Timeline

The Performance timeline can show:

* JavaScript execution.
* Function calls.
* Style recalculation.
* Layout.
* Paint.
* Composite operations.
* Network activity.
* Frame rendering.
* Long tasks.

A long-running JavaScript task can block the browser's main thread and delay user interactions.

### 🖆 Main Thread Blocking

The browser main thread handles important work such as JavaScript execution, style calculation, layout, and painting.

Consider:

```javascript
function processLargeDataset(items) {
  let total = 0;

  for (const item of items) {
    total += expensiveCalculation(item);
  }

  return total;
}
```

If the operation takes too long, the browser may become unresponsive.

Possible solutions:

* Reduce unnecessary calculations.
* Process data in smaller batches.
* Use Web Workers for CPU-intensive work.
* Avoid unnecessary synchronous operations.

### 🖆 Long Tasks

A long task is a task that occupies the main thread for an extended period. The commonly used browser performance threshold is 50 milliseconds.

Long tasks can delay:

* Input processing.
* Rendering.
* Animation frames.
* User interactions.

Use the Performance panel to locate long tasks and inspect their call stacks.

### 🖆 Layout Thrashing

Layout thrashing occurs when JavaScript repeatedly alternates between layout-affecting writes and layout-dependent reads.

Problem:

```javascript
const elements = document.querySelectorAll(".item");

elements.forEach((element) => {
  element.style.width = "200px";

  console.log(element.offsetHeight);
});
```

Reading layout information after each write can force repeated synchronous layout calculations.

Improved approach:

```javascript
const elements = document.querySelectorAll(".item");

const heights = [...elements].map(
  (element) => element.offsetHeight
);

elements.forEach((element) => {
  element.style.width = "200px";
});
```

This separates layout reads from writes.

### 🖆 Rendering Performance

Browser rendering involves several stages.

```mermaid
flowchart TD
    A[DOM and CSSOM] --> B[Style Calculation]
    B --> C[Layout]
    C --> D[Paint]
    D --> E[Compositing]
    E --> F[Displayed Frame]
```

Unnecessary work in these stages can reduce rendering performance.

### 🖆 Measuring Web Vitals

Core Web Vitals help evaluate user experience.

| Metric | What it measures | Good target |
|---|---|---|
| LCP | Largest Contentful Paint | 2.5 seconds or less |
| INP | Interaction to Next Paint | 200 ms or less |
| CLS | Cumulative Layout Shift | 0.1 or less |

These thresholds are generally evaluated at the 75th percentile of page visits.

Use Chrome DevTools, Lighthouse, and real-user monitoring to investigate these metrics.

# 🗁 Node.js Performance Debugging

Node.js applications commonly experience performance problems related to event loop blocking, CPU-intensive operations, slow database queries, and inefficient asynchronous workflows.

### 🖆 Measuring Node.js Execution Time

```javascript
const { performance } = require("node:perf_hooks");

const start = performance.now();

performExpensiveOperation();

const duration = performance.now() - start;

console.log(`Execution time: ${duration.toFixed(2)} ms`);
```

### 🖆 Monitoring Event Loop Delay

Node.js provides `monitorEventLoopDelay()` through the `perf_hooks` module.

```javascript
const {
  monitorEventLoopDelay
} = require("node:perf_hooks");

const histogram = monitorEventLoopDelay({
  resolution: 20
});

histogram.enable();

setInterval(() => {
  console.log({
    min: histogram.min / 1e6,
    max: histogram.max / 1e6,
    mean: histogram.mean / 1e6,
    p95: histogram.percentile(95) / 1e6
  });

  histogram.reset();
}, 5000);
```

The values are converted from nanoseconds to milliseconds.

This helps identify event loop delays caused by blocking work or other runtime activity.

### 🖆 Event Loop Blocking

Problem:

```javascript
function calculate() {
  let total = 0;

  for (let i = 0; i < 1_000_000_000; i++) {
    total += i;
  }

  return total;
}

calculate();
```

The synchronous loop blocks the event loop while it executes.

Consequences include:

* Delayed HTTP responses.
* Delayed timers.
* Slow request processing.
* Reduced concurrency.
* Increased latency.

Possible solutions:

* Optimize the algorithm.
* Split work into smaller units.
* Use worker threads.
* Move heavy processing to another service.
* Use asynchronous I/O where appropriate.

### 🖆 Worker Threads

Worker threads allow CPU-intensive JavaScript operations to run outside the main event loop.

Example:

```javascript
const {
  Worker,
  isMainThread,
  parentPort
} = require("node:worker_threads");

if (isMainThread) {
  const worker = new Worker(__filename);

  worker.on("message", (result) => {
    console.log("Result:", result);
  });

  worker.on("error", console.error);
  worker.on("exit", (code) => {
    console.log("Worker exited:", code);
  });
} else {
  let total = 0;

  for (let i = 0; i < 100_000_000; i++) {
    total += i;
  }

  parentPort.postMessage(total);
}
```

Worker threads are useful for CPU-intensive JavaScript tasks. They are not automatically beneficial for ordinary I/O operations.

### 🖆 CPU Profiling

Node.js can generate a CPU profile using:

```bash
node --cpu-prof app.js
```

The runtime produces a CPU profile that can be opened in supported profiling tools.

You can also use the Node.js inspector with Chrome DevTools to record CPU profiles.

Investigate:

* Functions consuming significant CPU time.
* Frequently executed functions.
* Expensive loops.
* Repeated serialization.
* Unnecessary object transformations.
* Synchronous blocking operations.

# 🗁 Database Performance Debugging

Database performance directly affects application response time and throughput.

### 🖆 Slow Query Identification

Start by identifying queries with high execution time or high execution frequency.

Important measurements include:

* Query execution time.
* Rows examined.
* Rows returned.
* Index usage.
* Lock wait duration.
* Query frequency.
* Connection wait time.

### 🖆 Query Execution Plans

Execution plans reveal how a database executes a query.

For PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Inspect:

* Sequential scans.
* Index scans.
* Join algorithms.
* Estimated versus actual rows.
* Execution time.
* Buffer activity when requested.

`EXPLAIN ANALYZE` executes the query, so consider its effects when investigating queries that modify data.

### 🖆 N+1 Query Problem

An N+1 problem occurs when an application executes one query to retrieve a collection and then executes an additional query for each record.

Example:

```javascript
const users = await db.user.findMany();

for (const user of users) {
  user.orders = await db.order.findMany({
    where: {
      userId: user.id
    }
  });
}
```

For 100 users, this may execute 101 database queries.

A better approach is to retrieve related records in batches:

```javascript
const users = await db.user.findMany();

const userIds = users.map((user) => user.id);

const orders = await db.order.findMany({
  where: {
    userId: {
      in: userIds
    }
  }
});
```

The application can then group orders by user ID.

### 🖆 Database Connection Pooling

Opening a new database connection for every request can introduce significant overhead.

Connection pools reuse established connections.

Monitor:

* Active connections.
* Idle connections.
* Connection wait time.
* Pool saturation.
* Connection acquisition time.
* Database connection limits.

# 🗁 Network Performance Debugging

Network performance affects API response time, page loading, and distributed application behavior.

### 🖆 Measuring Network Latency

Use timing information from browser network tools or server-side instrumentation.

For example:

```javascript
const start = performance.now();

const response = await fetch("/api/products");

const products = await response.json();

console.log({
  duration: performance.now() - start,
  status: response.status,
  count: products.length
});
```

This measures the overall request and response-body processing duration, not just network transfer time.

### 🖆 Reduce Payload Size

Large payloads increase:

* Transfer time.
* Memory consumption.
* Serialization cost.
* Parsing time.
* Rendering overhead.

Useful techniques include:

* Pagination.
* Field selection.
* Compression.
* Efficient serialization.
* Appropriate response formats.

### 🖆 HTTP Caching

HTTP caching can reduce repeated network requests.

Example:

```http
Cache-Control: public, max-age=3600
```

For user-specific or sensitive responses, select caching directives carefully.

### 🖆 Request Waterfall Analysis

Chrome DevTools Network panel helps identify:

* Slow DNS resolution.
* Connection delays.
* TLS negotiation time.
* Time to first byte.
* Content download time.
* Repeated requests.
* Large transferred resources.

Use request waterfalls to identify dependencies that delay page loading.

# 🗁 Benchmarking and Load Testing

Benchmarking measures application performance under controlled conditions.

### 🖆 Benchmarking Fundamentals

A useful benchmark should define:

* Workload.
* Dataset size.
* Environment.
* Concurrency.
* Warm-up behavior.
* Measurement duration.
* Performance metrics.
* Expected output.

Avoid comparing results from significantly different environments.

### 🖆 Basic JavaScript Benchmark

```javascript
function benchmark(name, callback, iterations = 1000) {
  for (let i = 0; i < 100; i++) {
    callback();
  }

  const start = performance.now();

  for (let i = 0; i < iterations; i++) {
    callback();
  }

  const duration = performance.now() - start;

  console.log({
    name,
    iterations,
    totalMs: duration,
    averageMs: duration / iterations
  });
}
```

Warm-up helps reduce some runtime initialization effects, but a simple benchmark is not a substitute for statistically sound performance testing.

### 🖆 Load Testing

Load testing evaluates system behavior under expected workloads.

Common tools include:

* k6.
* Apache JMeter.
* Artillery.
* autocannon.
* Locust.

Example using autocannon:

```bash
npx autocannon -c 50 -d 30 http://localhost:3000
```

This generates a 30-second workload with 50 concurrent connections.

Use controlled environments and workloads to avoid unintentionally affecting unrelated services.

### 🖆 Load Testing Concepts

| Concept | Description |
|---|---|
| Virtual users | Simulated users generating workload |
| Concurrency | Operations executing simultaneously |
| Ramp-up | Gradual increase in workload |
| Throughput | Completed operations per unit of time |
| Error rate | Percentage of failed operations |
| Response distribution | Latency across requests |
| Soak testing | Sustained workload over an extended period |
| Stress testing | Testing beyond normal expected capacity |

### 🖆 Performance Test Workflow

```mermaid
flowchart TD
    A[Define Workload] --> B[Prepare Environment]
    B --> C[Warm Up Application]
    C --> D[Generate Load]
    D --> E[Collect Metrics]
    E --> F[Analyze Bottlenecks]
    F --> G[Optimize]
    G --> H[Repeat Test]
    H --> I[Compare Results]
```

# 🗁 Performance Optimization Techniques

### 🖆 Algorithm Optimization

Choose algorithms with suitable time and space complexity.

An O(n²) algorithm may become impractical when processing large datasets, while an O(n log n) or O(n) alternative may scale much better.

### 🖆 Caching

Caching reduces repeated computation and external resource access.

Common caching layers:

* Browser cache.
* CDN cache.
* Application memory cache.
* Distributed cache.
* Database cache.

Caching requires explicit expiration, invalidation, and consistency strategies.

### 🖆 Pagination

Avoid returning enormous datasets in a single API response.

Offset pagination:

```sql
SELECT id, name
FROM products
ORDER BY id
LIMIT 20 OFFSET 40;
```

Cursor-based pagination can be more efficient for large datasets:

```sql
SELECT id, name
FROM products
WHERE id > 100
ORDER BY id
LIMIT 20;
```

### 🖆 Lazy Loading

Load resources only when needed.

Examples:

* Images.
* JavaScript modules.
* Application routes.
* Large datasets.
* Expensive components.

### 🖆 Code Splitting

Divide frontend bundles into smaller modules so users download only the code required for the current page or interaction.

### 🖆 Concurrency Control

Limit the number of simultaneous expensive operations.

Unbounded concurrency can exhaust:

* Memory.
* Database connections.
* File descriptors.
* Network resources.
* CPU capacity.

### 🖆 Background Processing

Move non-interactive or time-consuming work to background jobs.

Examples:

* Email delivery.
* Report generation.
* Image processing.
* Data imports.
* Large file conversion.

### 🖆 Compression

Compress suitable HTTP responses to reduce network transfer size.

Evaluate compression CPU cost against bandwidth savings.

# 🗁 Performance Regression Prevention

Performance can deteriorate as applications evolve.

Continuous measurement helps detect regressions early.

### 🖆 Performance Budgets

A performance budget defines acceptable resource or timing limits.

Examples:

* Maximum JavaScript bundle size.
* Maximum API response time.
* Maximum image size.
* Maximum number of database queries.
* Maximum memory consumption.

Budgets should reflect actual product requirements and user experience.

### 🖆 Continuous Performance Testing

Performance tests can run during CI/CD pipelines.

A typical process:

```mermaid
flowchart TD
    A[Code Change] --> B[Build Application]
    B --> C[Run Functional Tests]
    C --> D[Run Performance Tests]
    D --> E[Compare Against Baseline]
    E --> F{Regression Detected?}
    F -->|No| G[Continue Deployment]
    F -->|Yes| H[Investigate Regression]
    H --> I[Fix or Review Change]
```

### 🖆 Production Observability

Use application monitoring to understand actual performance.

Useful signals include:

* Request latency.
* Throughput.
* Error rate.
* CPU usage.
* Memory usage.
* Database performance.
* Queue depth.
* Event loop delay.

Correlate performance metrics with deployments, traffic changes, and infrastructure events.

# 🗁 Practical Exercises

### 🖆 Exercise: Optimize an Algorithm

Create two implementations of duplicate detection:

* Nested-loop implementation.
* Set-based implementation.

Tasks:

* Generate datasets of different sizes.
* Benchmark both implementations.
* Compare execution times.
* Explain the complexity difference.

### 🖆 Exercise: Investigate Browser Rendering

Create a page containing hundreds of DOM elements.

Tasks:

* Record browser performance.
* Add expensive layout reads and writes.
* Observe rendering behavior.
* Separate layout reads from writes.
* Compare the results.

### 🖆 Exercise: Diagnose Event Loop Blocking

Create a Node.js server with a CPU-intensive synchronous endpoint.

Tasks:

* Send concurrent requests.
* Observe response latency.
* Monitor event loop delay.
* Move computation into a worker thread.
* Compare performance.

### 🖆 Exercise: Investigate Database Queries

Create an API that retrieves users and their orders.

Tasks:

* Implement the N+1 query approach.
* Measure query count and response time.
* Implement batch retrieval.
* Compare database activity.
* Document the improvement.

### 🖆 Exercise: Build a Load Test

Use k6, Artillery, or autocannon.

Tasks:

* Define a workload.
* Test increasing concurrency.
* Record throughput.
* Measure P50, P95, and P99 latency.
* Identify the saturation point.
* Recommend improvements.

# 🗁 Performance Debugging Checklist

### 🖆 Before Optimization

* [ ] Define the performance problem precisely.
* [ ] Reproduce the problem.
* [ ] Establish a measurable baseline.
* [ ] Record latency percentiles.
* [ ] Measure throughput.
* [ ] Monitor CPU and memory.
* [ ] Inspect database activity.
* [ ] Analyze network requests.
* [ ] Profile the relevant operation.
* [ ] Identify the actual bottleneck.

### 🖆 After Optimization

* [ ] Run the same workload again.
* [ ] Compare performance metrics.
* [ ] Verify functional correctness.
* [ ] Check memory consumption.
* [ ] Check error rates.
* [ ] Evaluate concurrency behavior.
* [ ] Review database and network impact.
* [ ] Check for new bottlenecks.
* [ ] Document the changes.
* [ ] Monitor the improvement in production.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between latency and throughput?
2. Why is average response time insufficient for performance analysis?
3. What does P99 latency represent?
4. What is a CPU bottleneck?
5. What causes layout thrashing?
6. What is a long task in browser performance?
7. How can synchronous JavaScript block the Node.js event loop?
8. When should worker threads be considered?
9. What is the N+1 query problem?
10. How does connection pooling improve performance?
11. What is the purpose of a CPU profile?
12. What is the difference between load testing and stress testing?
13. How can caching improve application performance?
14. Why is a performance baseline important?
15. What is a performance budget?

### 🖆 Answers

1. Latency measures delay; throughput measures completed work per unit of time.
2. Averages can hide slow requests and high-latency outliers.
3. 99% of measured requests complete within the P99 response-time value.
4. A CPU bottleneck occurs when processing demand exceeds available CPU capacity.
5. Repeated alternation between layout-affecting writes and layout-dependent reads can force repeated layout calculations.
6. A task that occupies the browser main thread for an extended period, commonly more than 50 milliseconds.
7. Synchronous CPU-intensive work prevents the event loop from processing other callbacks and requests.
8. Worker threads are useful for CPU-intensive JavaScript operations that should not block the main event loop.
9. It occurs when one query retrieves a collection and an additional query runs for each record.
10. Connection pooling reuses established connections and reduces connection setup overhead.
11. It identifies functions and execution paths consuming CPU time.
12. Load testing evaluates expected workloads; stress testing evaluates behavior beyond normal expected capacity.
13. Caching avoids repeated computation and resource retrieval.
14. It provides a reference for evaluating whether an optimization improves performance.
15. A performance budget defines acceptable resource usage or performance limits.

# 🗁 Key Takeaways

* Performance debugging begins with measurement, not assumptions.
* Latency, throughput, percentiles, and resource utilization provide different perspectives.
* CPU, memory, database, network, and rendering bottlenecks require different diagnostic techniques.
* Browser DevTools and Node.js profiling tools help identify expensive operations.
* Database execution plans and query analysis reveal database bottlenecks.
* Load testing helps evaluate behavior under concurrent workloads.
* Optimization should target measured bottlenecks.
* Every performance improvement should be validated against a consistent baseline.
* Continuous monitoring and performance budgets help prevent regressions.
