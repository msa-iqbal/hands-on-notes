# Software Performance

Software performance describes how efficiently a software system uses computational resources to perform its required operations while meeting expected response-time, throughput, and scalability requirements.

A high-performance application delivers results quickly, processes workloads efficiently, and maintains acceptable behavior as demand changes.

Performance is not simply about making code execute faster. It involves optimizing the entire system, including application logic, databases, networks, storage, infrastructure, and external dependencies.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand software performance and its key characteristics.
* Measure latency, throughput, resource utilization, and saturation.
* Identify performance bottlenecks.
* Apply profiling and benchmarking techniques.
* Optimize application code and database queries.
* Understand caching, concurrency, and asynchronous processing.
* Improve API and frontend performance.
* Evaluate performance under realistic workloads.
* Establish performance budgets and monitoring practices.

# 🗁 Understanding Software Performance

### 🖆 What Is Software Performance?

Software performance measures how effectively a system performs work under specific operating conditions.

Important characteristics include:

* Response time: How long an operation takes.
* Throughput: How much work the system completes per unit of time.
* Resource utilization: How much CPU, memory, storage, and network capacity is consumed.
* Scalability: How performance changes as workload or resources increase.
* Efficiency: How much computational work or resource consumption is required to complete an operation.
* Concurrency: How effectively the system handles multiple operations simultaneously.

For example, consider an API that receives 1,000 requests per second.

Its performance cannot be evaluated only by request throughput. You should also consider:

* Average response time.
* p95 and p99 latency.
* Error rate.
* CPU utilization.
* Memory consumption.
* Database query latency.
* Connection pool saturation.

A service that processes many requests but regularly exceeds its response-time objective is not necessarily performing well.

### 🖆 Performance Versus Scalability

Performance and scalability are related but different.

| Concept | Meaning |
|---|---|
| Performance | How efficiently a system performs under a given workload |
| Scalability | How effectively a system handles increased workload through additional resources or architectural changes |

An application may perform well for 100 concurrent users but degrade significantly at 10,000 users.

Performance optimization improves the efficiency of existing workloads. Scalability engineering improves the system's ability to accommodate growing workloads.

### 🖆 Performance Optimization Principles

Effective performance engineering follows several principles:

* Measure before optimizing.
* Identify the actual bottleneck.
* Optimize the most expensive operations first.
* Evaluate the complete request lifecycle.
* Avoid unnecessary complexity.
* Use representative workloads.
* Measure performance after each meaningful change.
* Monitor resource consumption and user experience.
* Preserve correctness while improving speed.

Premature optimization often introduces complexity without measurable benefits.

# 🗁 Performance Metrics

### 🖆 Latency

Latency measures the time required for an operation to complete.

For an HTTP API, latency may include:

* DNS resolution.
* TCP connection establishment.
* TLS negotiation.
* Request transmission.
* Server-side processing.
* Database operations.
* External API calls.
* Response transmission.

A simplified request lifecycle:

```mermaid
flowchart TD
    A[Client Request] --> B[Network Transmission]
    B --> C[API Gateway]
    C --> D[Application Processing]
    D --> E[Database Query]
    E --> F[Response Generation]
    F --> G[Network Response]
    G --> H[Client Receives Response]
```

Reducing unnecessary work in any stage can improve total latency.

### 🖆 Average Latency

Average latency is calculated by dividing the sum of operation durations by the number of operations.

\[
Average\ Latency =
\frac{\text{Total Request Duration}}{\text{Number of Requests}}
\]

Example:

Five requests take:

* 100 ms.
* 120 ms.
* 110 ms.
* 130 ms.
* 140 ms.

\[
Average = \frac{100+120+110+130+140}{5}
\]

\[
Average = 120\ ms
\]

Average latency is useful, but it can hide slow requests and does not describe the complete latency distribution.

### 🖆 Percentile Latency

Percentiles show how request durations are distributed.

| Percentile | Meaning |
|---|---|
| p50 | 50% of requests complete within this duration |
| p90 | 90% of requests complete within this duration |
| p95 | 95% of requests complete within this duration |
| p99 | 99% of requests complete within this duration |
| p99.9 | 99.9% of requests complete within this duration |

Example:

```text
p50  = 80 ms
p95  = 250 ms
p99  = 900 ms
```

This means 99% of measured requests completed within approximately 900 ms.

High-percentile latency is particularly important for systems where a small number of extremely slow requests can affect user experience.

### 🖆 Throughput

Throughput measures the amount of work completed per unit of time.

For an API, throughput is often measured in requests per second.

\[
Throughput =
\frac{\text{Completed Requests}}{\text{Time}}
\]

Example:

If an API completes 12,000 requests in 60 seconds:

\[
Throughput = \frac{12000}{60} = 200\ requests/second
\]

Throughput can also measure:

* Transactions per second.
* Messages processed per second.
* Database queries per second.
* Files processed per minute.
* Events consumed per second.

Always distinguish offered load from completed throughput. A system receiving 1,000 requests per second but successfully completing only 600 is not processing 1,000 requests per second.

### 🖆 Resource Utilization

Resource utilization describes how much of a system resource is being used.

Common measurements include:

| Resource | Metrics |
|---|---|
| CPU | Utilization, load, CPU time |
| Memory | Resident memory, heap usage, allocation rate |
| Disk | IOPS, throughput, latency |
| Network | Bandwidth, packet loss, retransmissions |
| Database | Connections, query duration, lock waits |
| Application | Event-loop delay, worker utilization |

High utilization is not always a problem. Sustained saturation, growing queues, and increasing latency are stronger indicators of resource pressure.

### 🖆 Saturation

Saturation describes how close a resource is to its effective capacity.

Examples:

* A database connection pool is fully occupied.
* A message queue accumulates an increasing backlog.
* A worker pool has no available workers.
* A CPU-bound service cannot process incoming requests quickly enough.

Saturation often causes latency to increase before complete service failure occurs.

### 🖆 Performance Baselines

A performance baseline represents measured system behavior under a known workload and environment.

A useful baseline records:

* Hardware and infrastructure configuration.
* Application version.
* Dataset size.
* Workload characteristics.
* Concurrent users.
* Request distribution.
* Latency percentiles.
* Throughput.
* Resource utilization.
* Error rate.

Baselines help determine whether an optimization actually improves performance.

# 🗁 Performance Bottlenecks

### 🖆 What Is a Bottleneck?

A bottleneck is a component or operation that limits the performance of the overall system.

Common examples include:

* Expensive database queries.
* Inefficient algorithms.
* Excessive network communication.
* Memory allocation pressure.
* CPU-intensive computation.
* Lock contention.
* Slow external services.
* Insufficient connection pools.
* Blocking operations.
* Excessive serialization and deserialization.

Optimizing a component that is not limiting system performance may produce little or no meaningful improvement.

### 🖆 CPU Bottlenecks

CPU bottlenecks occur when processors spend too much time executing application instructions.

Possible causes:

* Inefficient algorithms.
* Repeated calculations.
* Excessive JSON processing.
* Complex regular expressions.
* Large synchronous computations.
* Unnecessary object transformations.
* Expensive encryption or compression operations.

Potential solutions:

* Improve algorithmic complexity.
* Reduce repeated work.
* Use efficient data structures.
* Cache expensive calculations.
* Move suitable CPU-heavy work to worker threads or separate services.
* Avoid unnecessary serialization.

### 🖆 Memory Bottlenecks

Memory bottlenecks occur when an application consumes excessive memory or experiences inefficient memory allocation.

Common causes:

* Memory leaks.
* Large in-memory collections.
* Retained object references.
* Excessive caching.
* Unbounded queues.
* Large file buffering.
* Frequent object allocation.

Potential solutions:

* Release unused references.
* Introduce cache limits.
* Process large datasets incrementally.
* Use streaming.
* Apply pagination.
* Investigate garbage collection.
* Monitor heap growth over time.

### 🖆 I/O Bottlenecks

I/O bottlenecks occur when an application spends significant time waiting for input/output operations.

Examples:

* Database queries.
* Disk access.
* Network requests.
* File processing.
* Remote API calls.

Potential solutions:

* Reduce unnecessary I/O operations.
* Batch related operations.
* Use connection pooling.
* Introduce caching.
* Use asynchronous processing.
* Improve query execution plans.
* Reduce payload sizes.

### 🖆 Network Bottlenecks

Network bottlenecks may result from:

* High round-trip latency.
* Limited bandwidth.
* Packet loss.
* Excessive request count.
* Large payloads.
* Repeated connection establishment.
* Poor geographic placement of services.

Potential solutions include connection reuse, payload compression, pagination, batching, caching, and appropriate service placement.

# 🗁 Performance Profiling

### 🖆 What Is Profiling?

Profiling is the process of collecting information about program execution to identify expensive operations and resource consumption.

Profilers can measure:

* CPU time.
* Function execution duration.
* Memory allocation.
* Heap retention.
* Garbage collection.
* Call frequency.
* Blocking operations.
* Asynchronous execution behavior.

Profiling helps locate the code responsible for performance problems.

### 🖆 CPU Profiling

CPU profiling identifies functions or code paths consuming significant processing time.

A typical CPU profile may show:

* Total function execution time.
* Self time.
* Call count.
* Call hierarchy.
* Hot functions.

**Self time** represents time spent directly inside a function, excluding its child function calls.

**Total time** includes the function's own execution and the execution of functions it calls.

### 🖆 Memory Profiling

Memory profiling helps identify:

* Growing heap usage.
* Memory leaks.
* Large retained objects.
* Excessive allocation.
* Unexpected object references.

In Node.js, heap snapshots can help investigate memory retention.

Example:

```typescript
const largeCache = new Map<string, object>();

function addToCache(
  key: string,
  value: object,
): void {
  largeCache.set(key, value);
}
```

If this cache grows indefinitely, it may cause memory exhaustion.

A bounded cache should have an eviction strategy.

### 🖆 Node.js Performance Profiling

Node.js provides built-in tools for inspecting application performance.

Useful commands:

```bash
node --cpu-prof app.js
```

```bash
node --heap-prof app.js
```

```bash
node --inspect app.js
```

The Node.js inspector can be connected to Chrome DevTools for debugging and profiling.

Additional tools include:

* Node.js Performance Hooks.
* Chrome DevTools.
* Clinic.js.
* 0x.
* V8 CPU profiler.
* Linux `perf`.

### 🖆 Browser Performance Profiling

Browser developer tools help analyze frontend performance.

Important areas include:

* JavaScript execution.
* Rendering and painting.
* Layout recalculation.
* Network requests.
* Resource loading.
* Memory consumption.
* Long tasks.
* Core Web Vitals.

The browser Performance panel is useful for locating expensive scripting, rendering, and layout operations.

# 🗁 Algorithm and Data Structure Optimization

### 🖆 Time Complexity

Time complexity describes how an algorithm's execution work grows as input size increases.

Common complexity classes:

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | Array access by index |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Array traversal |
| O(n log n) | Linearithmic | Efficient comparison sorting |
| O(n²) | Quadratic | Nested comparisons |
| O(2ⁿ) | Exponential | Some brute-force recursive algorithms |

Selecting an appropriate algorithm can produce much larger improvements than micro-optimizing individual statements.

### 🖆 Example: Improving Search Performance

Inefficient repeated array search:

```typescript
type User = {
  id: number;
  name: string;
};

function findUsers(
  users: User[],
  requestedIds: number[],
): User[] {
  return requestedIds
    .map((id) => users.find((user) => user.id === id))
    .filter((user): user is User => user !== undefined);
}
```

This approach may perform O(n × m) comparisons, where `n` is the number of users and `m` is the number of requested IDs.

Using a Map:

```typescript
function findUsersOptimized(
  users: User[],
  requestedIds: number[],
): User[] {
  const userMap = new Map(
    users.map((user) => [user.id, user]),
  );

  return requestedIds
    .map((id) => userMap.get(id))
    .filter((user): user is User => user !== undefined);
}
```

Building the Map requires O(n) expected time, and lookups require O(1) expected time each.

The overall expected time complexity becomes O(n + m).

### 🖆 Choosing Appropriate Data Structures

Different data structures offer different performance characteristics.

| Data Structure | Useful Operations |
|---|---|
| Array | Indexed access and sequential iteration |
| Set | Efficient membership checking |
| Map | Key-based lookup |
| Queue | First-in, first-out processing |
| Stack | Last-in, first-out processing |
| Heap | Efficient minimum or maximum retrieval |
| Hash Table | Expected constant-time key lookup |

Choose structures according to the dominant operations and memory constraints.

### 🖆 Avoiding Repeated Computation

Repeated calculations can waste CPU resources.

Instead of calculating the same result repeatedly:

```typescript
function calculateTotal(
  items: { price: number; quantity: number }[],
): number {
  return items.reduce(
    (total, item) => total + item.price * item.quantity,
    0,
  );
}
```

If the underlying items remain unchanged, the calculated total can be cached.

However, cached results must be invalidated whenever their source data changes.

# 🗁 Database Performance Optimization

### 🖆 Query Optimization

Database queries are often major contributors to application latency.

Common optimization techniques include:

* Selecting only required columns.
* Adding appropriate indexes.
* Avoiding unnecessary joins.
* Filtering data efficiently.
* Using pagination.
* Avoiding repeated database calls.
* Inspecting execution plans.
* Maintaining database statistics.
* Reducing lock contention.

### 🖆 Avoiding SELECT *

Selecting every column can increase data transfer and unnecessary processing.

Less efficient:

```sql
SELECT *
FROM users
WHERE status = 'active';
```

More focused:

```sql
SELECT id, name, email
FROM users
WHERE status = 'active';
```

Retrieving only required columns can reduce network traffic, memory usage, and query-processing overhead.

### 🖆 Database Indexes

Indexes help databases locate rows without scanning the entire table in many query patterns.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

An index can improve lookup performance, but it also introduces:

* Storage overhead.
* Additional write costs.
* Maintenance overhead.
* Potentially unnecessary index structures.

Indexes should be selected according to actual query patterns and execution plans.

### 🖆 Query Execution Plans

Execution plans show how a database intends to execute a query.

PostgreSQL example:

```sql
EXPLAIN ANALYZE
SELECT id, name
FROM users
WHERE email = 'user@example.com';
```

Inspect:

* Sequential scans.
* Index scans.
* Join strategies.
* Estimated versus actual rows.
* Execution time.
* Buffer usage when requested.
* Sorting operations.

An index is not automatically beneficial for every query. Evaluate actual workload and execution plans.

### 🖆 Connection Pooling

Opening a new database connection for every request introduces overhead.

Connection pooling reuses existing connections.

Benefits include:

* Reduced connection-establishment overhead.
* Controlled connection concurrency.
* Better database resource utilization.
* More predictable connection management.

Pool size should be selected according to database capacity, application instance count, and workload characteristics.

# 🗁 Caching Strategies

### 🖆 What Is Caching?

Caching stores frequently accessed or expensive-to-compute data so that future requests can retrieve it more quickly.

Common cache locations include:

* Browser cache.
* CDN cache.
* Reverse proxy cache.
* Application memory.
* Distributed cache.
* Database cache.
* Operating system page cache.

Caching can reduce:

* Database load.
* Network requests.
* Repeated computations.
* External service calls.
* Overall response latency.

### 🖆 Cache-Aside Pattern

In the cache-aside pattern, the application checks the cache before loading data from the primary data source.

```mermaid
flowchart TD
    A[Application Request] --> B{Cache Hit?}
    B -->|Yes| C[Return Cached Data]
    B -->|No| D[Read Database]
    D --> E[Store in Cache]
    E --> F[Return Data]
```

Example:

```typescript
interface Cache {
  get<T>(key: string): Promise<T | null>;
  set<T>(
    key: string,
    value: T,
    ttlSeconds: number,
  ): Promise<void>;
}

async function getUser(
  userId: string,
  cache: Cache,
): Promise<User> {
  const cacheKey = `user:${userId}`;

  const cached = await cache.get<User>(cacheKey);

  if (cached) {
    return cached;
  }

  const user = await database.users.findById(userId);

  if (!user) {
    throw new Error("User not found");
  }

  await cache.set(cacheKey, user, 300);

  return user;
}
```

This example assumes a cache and database abstraction are already available.

### 🖆 Cache Invalidation

Cache invalidation determines when cached data must be refreshed or removed.

Common strategies:

* Time-to-live expiration.
* Explicit invalidation after updates.
* Write-through caching.
* Write-behind caching.
* Versioned cache keys.
* Event-driven invalidation.

Cache invalidation is difficult because cached data may become inconsistent with its source.

### 🖆 Cache Stampede

A cache stampede occurs when many requests attempt to regenerate the same expired cache entry simultaneously.

Possible solutions:

* Request coalescing.
* Distributed locks.
* Staggered expiration.
* Background refresh.
* Probabilistic early expiration.

### 🖆 Cache Hit Ratio

Cache hit ratio measures how often requested data is found in the cache.

\[
Cache\ Hit\ Ratio =
\frac{\text{Cache Hits}}{\text{Cache Hits}+\text{Cache Misses}}
\times 100
\]

A high hit ratio is useful, but it does not automatically mean the cache is improving the overall application.

Also measure cache latency, memory usage, eviction rate, and backend load.

# 🗁 Concurrency and Parallelism

### 🖆 Concurrency

Concurrency means multiple operations can make progress during overlapping periods.

A concurrent application may handle multiple network requests while waiting for database or external service responses.

Concurrency improves resource utilization when operations spend time waiting for I/O.

### 🖆 Parallelism

Parallelism means multiple operations execute simultaneously, typically using multiple CPU cores or execution resources.

CPU-intensive work can benefit from parallel processing when tasks can be divided effectively.

### 🖆 Concurrency Versus Parallelism

| Concept | Description |
|---|---|
| Concurrency | Managing multiple overlapping tasks |
| Parallelism | Executing multiple tasks simultaneously |

A single-threaded Node.js application can handle many concurrent I/O operations without executing JavaScript instructions in parallel on multiple CPU cores.

### 🖆 Node.js Event Loop

Node.js uses an event loop to coordinate JavaScript execution and asynchronous operations.

Long-running synchronous operations block the event loop and delay unrelated requests.

Example of blocking code:

```typescript
function expensiveCalculation(): number {
  let result = 0;

  for (let i = 0; i < 1_000_000_000; i++) {
    result += i;
  }

  return result;
}
```

If this executes inside a request handler, other JavaScript callbacks on the same event loop cannot run until the computation finishes.

Possible solutions include:

* Improving algorithmic efficiency.
* Dividing work into smaller tasks.
* Using worker threads.
* Moving computation to a separate service.
* Using suitable native libraries.

### 🖆 Worker Threads

Node.js worker threads allow CPU-intensive JavaScript tasks to execute in separate threads.

Example:

```typescript
import {
  Worker,
  isMainThread,
  parentPort,
} from "node:worker_threads";

if (isMainThread) {
  const worker = new Worker(__filename);

  worker.on("message", (result) => {
    console.log("Result:", result);
  });

  worker.on("error", console.error);
} else {
  let result = 0;

  for (let i = 0; i < 100_000_000; i++) {
    result += i;
  }

  parentPort?.postMessage(result);
}
```

In production, use a worker pool for repeated tasks instead of creating an unlimited number of workers.

### 🖆 Asynchronous I/O

Asynchronous I/O allows an application to initiate an operation and continue processing other work while waiting for its result.

Example:

```typescript
async function getDashboardData() {
  const [users, orders, reports] = await Promise.all([
    fetchUsers(),
    fetchOrders(),
    fetchReports(),
  ]);

  return {
    users,
    orders,
    reports,
  };
}
```

This can reduce total waiting time when the operations are independent.

Do not use `Promise.all` blindly. Unbounded concurrency can overload databases and external services.

# 🗁 API Performance Optimization

### 🖆 Reduce Request Count

Too many network requests increase latency and infrastructure overhead.

Possible improvements:

* Combine related requests.
* Use batch endpoints.
* Reuse HTTP connections.
* Avoid unnecessary polling.
* Use efficient client-side data fetching.

Batching is useful when operations can safely be combined without producing oversized responses or excessive processing.

### 🖆 Pagination

Pagination limits the number of records returned by an API.

Offset pagination:

```http
GET /products?page=2&limit=20
```

SQL example:

```sql
SELECT id, name, price
FROM products
ORDER BY id
LIMIT 20 OFFSET 20;
```

For large datasets, keyset pagination can provide more predictable query performance.

```sql
SELECT id, name, price
FROM products
WHERE id > 1000
ORDER BY id
LIMIT 20;
```

The cursor must use a stable ordering and should account for the application's consistency requirements.

### 🖆 Compression

Compression reduces the amount of data transferred over a network.

Common algorithms include:

* gzip.
* Brotli.
* Zstandard.

Compression can improve transfer time, especially for text-based responses, but it consumes CPU resources.

Evaluate the trade-off between compression ratio, processing cost, payload size, and network conditions.

### 🖆 HTTP Caching

HTTP caching allows clients and intermediary caches to reuse responses.

Example:

```http
Cache-Control: public, max-age=3600
ETag: "product-catalog-v12"
```

The client may later send:

```http
If-None-Match: "product-catalog-v12"
```

If the resource has not changed, the server can return:

```http
HTTP/1.1 304 Not Modified
```

Sensitive or user-specific responses require appropriate cache directives.

### 🖆 Connection Reuse

Repeatedly establishing connections introduces latency and resource overhead.

HTTP keep-alive and connection pooling allow connections to be reused where supported.

For outbound service calls, configure:

* Connection limits.
* Idle connection timeouts.
* Request timeouts.
* DNS behavior.
* TLS configuration.

# 🗁 Frontend Performance Optimization

### 🖆 Core Web Vitals

Core Web Vitals are Google's user-experience metrics for loading, interactivity, and visual stability.

| Metric | Measures | Good Threshold |
|---|---|---|
| LCP | Largest Contentful Paint | 2.5 seconds or less |
| INP | Interaction to Next Paint | 200 ms or less |
| CLS | Cumulative Layout Shift | 0.1 or less |

These thresholds are generally evaluated at the 75th percentile of page visits, segmented by device type.

### 🖆 Largest Contentful Paint

LCP measures when the largest visible content element is rendered.

Improvements include:

* Optimizing hero images.
* Reducing server response time.
* Preloading critical resources.
* Reducing render-blocking resources.
* Using efficient image formats.
* Improving critical CSS delivery.

### 🖆 Interaction to Next Paint

INP measures responsiveness across user interactions.

Improvements include:

* Reducing long JavaScript tasks.
* Splitting expensive operations.
* Avoiding unnecessary rendering.
* Deferring non-critical work.
* Optimizing event handlers.
* Using web workers for suitable CPU-heavy tasks.

### 🖆 Cumulative Layout Shift

CLS measures unexpected visual movement during page loading and interaction.

Improvements include:

* Defining image dimensions.
* Reserving space for advertisements.
* Avoiding unexpected content insertion.
* Using stable font-loading strategies.
* Preventing layout changes caused by asynchronous content.

### 🖆 JavaScript Bundle Optimization

Large JavaScript bundles increase download, parsing, compilation, and execution costs.

Useful techniques include:

* Tree shaking.
* Code splitting.
* Lazy loading.
* Dynamic imports.
* Dependency reduction.
* Removing unused code.
* Minification.
* Compression.

Example:

```typescript
async function loadChartModule() {
  const chart = await import("./chart");

  return chart.createChart();
}
```

Dynamic imports allow suitable modules to be loaded only when needed.

# 🗁 Performance Testing

### 🖆 Benchmarking

Benchmarking measures the performance of a specific operation or component under controlled conditions.

A benchmark should specify:

* Hardware and environment.
* Software version.
* Input data.
* Warm-up period.
* Number of iterations.
* Concurrency.
* Measurement method.
* Variability.

Microbenchmarks are useful for comparing isolated operations but may not predict complete application performance.

### 🖆 Load Testing

Load testing evaluates system behavior under expected workload conditions.

It helps determine:

* Expected throughput.
* Response-time distribution.
* Resource consumption.
* Error rate.
* Capacity limitations.

### 🖆 Stress Testing

Stress testing evaluates system behavior beyond normal operating capacity.

Its objectives include identifying:

* Maximum sustainable load.
* Failure thresholds.
* Resource exhaustion.
* Recovery behavior.
* Failure modes under overload.

### 🖆 Spike Testing

Spike testing evaluates the system's response to sudden workload increases or decreases.

Example:

A service normally receives 100 requests per second but suddenly receives 5,000 requests per second.

Observe how the system handles the spike and whether it recovers after demand decreases.

### 🖆 Soak Testing

Soak testing evaluates system behavior under sustained load over an extended period.

It helps identify:

* Memory leaks.
* Connection leaks.
* Resource accumulation.
* Gradual performance degradation.
* Long-term queue growth.

### 🖆 Testing Comparison

| Testing Type | Main Purpose |
|---|---|
| Benchmark | Measure isolated operation performance |
| Load test | Evaluate expected workload |
| Stress test | Discover system limits |
| Spike test | Evaluate sudden workload changes |
| Soak test | Identify long-term degradation |

### 🖆 Example: Load Testing with k6

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  stages: [
    { duration: "30s", target: 20 },
    { duration: "1m", target: 50 },
    { duration: "30s", target: 0 },
  ],
  thresholds: {
    http_req_failed: ["rate<0.01"],
    http_req_duration: ["p(95)<500"],
  },
};

export default function () {
  const response = http.get(
    "https://example.com/api/products",
  );

  check(response, {
    "status is 200": (res) => res.status === 200,
  });

  sleep(1);
}
```

Run:

```bash
k6 run load-test.js
```

This example ramps virtual users gradually, checks HTTP success, and defines performance thresholds.

Use a representative test environment and workload. A test that sends only one request type may not reflect real production traffic.

# 🗁 Performance Optimization Workflow

### 🖆 Step-by-Step Process

A systematic optimization process reduces guesswork.

```mermaid
flowchart TD
    A[Identify Performance Problem] --> B[Establish Baseline]
    B --> C[Collect Metrics and Profiles]
    C --> D[Identify Bottleneck]
    D --> E[Select Optimization]
    E --> F[Implement Change]
    F --> G[Run Performance Tests]
    G --> H{Improvement Confirmed?}
    H -->|Yes| I[Deploy and Monitor]
    H -->|No| J[Reassess Hypothesis]
    J --> D
    I --> K[Update Performance Baseline]
```

### 🖆 Establish a Baseline

Measure the current system before making changes.

Record:

* p50, p95, and p99 latency.
* Throughput.
* Error rate.
* CPU usage.
* Memory usage.
* Database latency.
* Network traffic.

### 🖆 Identify the Bottleneck

Use profiling, tracing, and monitoring to locate the expensive operation.

Avoid assuming that slow response times are always caused by database queries or CPU usage.

### 🖆 Form an Optimization Hypothesis

Example:

"The product endpoint is slow because it executes one additional database query for every returned product."

This creates a testable hypothesis.

### 🖆 Implement and Measure

Apply one meaningful change at a time when possible.

Compare results using the same environment and workload.

Confirm that the optimization does not introduce:

* Incorrect results.
* Data inconsistency.
* Increased error rates.
* Memory problems.
* Excessive infrastructure costs.

# 🗁 Performance Budgets and Monitoring

### 🖆 Performance Budgets

A performance budget defines acceptable limits for selected performance characteristics.

Examples:

* API p95 latency below 300 ms.
* API p99 latency below 800 ms.
* Frontend JavaScript bundle below 250 KB compressed.
* LCP below 2.5 seconds.
* Database query duration below a defined threshold.
* Error rate below 0.1%.

Budgets should reflect actual product requirements and workload conditions.

### 🖆 Continuous Performance Monitoring

Monitor performance continuously rather than relying only on occasional load tests.

Useful monitoring categories include:

**Application metrics**

* Request latency.
* Throughput.
* Error rate.
* Event-loop delay.
* Queue processing time.

**Infrastructure metrics**

* CPU utilization.
* Memory utilization.
* Disk latency.
* Network throughput.
* Container resource usage.

**Database metrics**

* Query duration.
* Connection utilization.
* Lock waits.
* Cache hit ratio.
* Replication lag.

**User experience metrics**

* LCP.
* INP.
* CLS.
* Page-load duration.
* Interaction latency.

### 🖆 Performance Regression

A performance regression occurs when a software change causes measurable performance degradation.

Examples:

* A new feature introduces additional database queries.
* A dependency increases bundle size.
* An algorithm becomes less efficient.
* A background job consumes excessive memory.

Prevent regressions through:

* Automated performance tests.
* Continuous profiling.
* Baseline comparisons.
* Bundle-size checks.
* Production monitoring.
* Code-review performance considerations.

# 🗁 Practical Performance Checklist

### 🖆 Application Performance

* [ ] Measure latency and throughput.
* [ ] Monitor p95 and p99 response times.
* [ ] Profile CPU-intensive operations.
* [ ] Investigate memory growth.
* [ ] Avoid unnecessary computation.
* [ ] Choose appropriate data structures.
* [ ] Avoid blocking operations.
* [ ] Bound concurrency.
* [ ] Reuse connections where appropriate.

### 🖆 Database Performance

* [ ] Inspect slow queries.
* [ ] Analyze execution plans.
* [ ] Add indexes based on query patterns.
* [ ] Avoid unnecessary columns.
* [ ] Implement pagination.
* [ ] Use connection pooling.
* [ ] Avoid N+1 queries.
* [ ] Monitor lock contention.
* [ ] Evaluate query and transaction behavior.

### 🖆 API Performance

* [ ] Reduce unnecessary network requests.
* [ ] Use HTTP connection reuse.
* [ ] Compress appropriate responses.
* [ ] Implement suitable caching.
* [ ] Reduce payload sizes.
* [ ] Set request deadlines.
* [ ] Monitor external dependencies.
* [ ] Apply appropriate rate limits.

### 🖆 Frontend Performance

* [ ] Measure Core Web Vitals.
* [ ] Optimize images.
* [ ] Reduce JavaScript bundle size.
* [ ] Use code splitting.
* [ ] Lazy-load non-critical resources.
* [ ] Reduce long-running JavaScript tasks.
* [ ] Avoid unnecessary re-rendering.
* [ ] Prevent unexpected layout shifts.

### 🖆 Performance Testing

* [ ] Establish performance baselines.
* [ ] Run representative load tests.
* [ ] Perform stress testing.
* [ ] Test sudden traffic spikes.
* [ ] Run soak tests.
* [ ] Monitor resource saturation.
* [ ] Automate performance regression checks.
* [ ] Validate results after deployment.

# 🗁 Practical Exercises

### 🖆 Exercise: Optimize an API Endpoint

Create a product API that retrieves products from a database.

Initial implementation should:

* Retrieve product information.
* Support filtering.
* Return paginated results.
* Include related category information.

Measure its baseline performance.

Then optimize it using:

* Database indexes.
* Query optimization.
* Appropriate pagination.
* Connection pooling.
* Caching.

Compare latency, throughput, and database resource utilization.

### 🖆 Exercise: Investigate Memory Usage

Create a Node.js application that stores objects in an unbounded Map.

Perform the following:

1. Insert objects continuously.
2. Monitor heap usage.
3. Capture a heap snapshot.
4. Identify retained objects.
5. Implement a bounded cache.
6. Repeat the test.
7. Compare memory consumption.

### 🖆 Exercise: Load-Test an API

Build an API endpoint and use k6 to test it.

Evaluate:

* 10 concurrent users.
* 50 concurrent users.
* 100 concurrent users.
* 500 concurrent users.

Record:

* Request throughput.
* p50 latency.
* p95 latency.
* p99 latency.
* Error rate.
* CPU and memory usage.

Identify the workload level at which performance begins to degrade.

### 🖆 Exercise: Improve Frontend Performance

Select a frontend application and evaluate its Core Web Vitals.

Implement improvements for:

* Image optimization.
* JavaScript bundle size.
* Rendering performance.
* Layout stability.
* Interaction responsiveness.

Measure the results before and after optimization.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is software performance?
2. How does performance differ from scalability?
3. What is latency?
4. What does p99 latency represent?
5. How is throughput calculated?
6. What is resource saturation?
7. Why should performance be measured before optimization?
8. What is the purpose of CPU profiling?
9. How does memory profiling help identify memory leaks?
10. Why can a Map outperform repeated array searches?
11. What is the difference between concurrency and parallelism?
12. Why can synchronous CPU-heavy operations affect Node.js performance?
13. What is connection pooling?
14. How does cache-aside work?
15. What is a cache stampede?
16. Why is keyset pagination useful for large datasets?
17. What do LCP, INP, and CLS measure?
18. How does stress testing differ from load testing?
19. What is a performance regression?
20. Why should optimization results be validated using representative workloads?

### 🖆 Answer Guide

1. The efficiency with which software performs work under specified operating conditions.
2. Performance describes efficiency under a workload; scalability describes the ability to handle increased workloads.
3. The time required for an operation to complete.
4. The latency value within which approximately 99% of measured requests complete.
5. Completed work divided by elapsed time.
6. A condition where a resource approaches or reaches its effective processing capacity.
7. To establish a baseline and identify whether a change produces measurable improvement.
8. To identify code paths consuming significant CPU time.
9. It reveals retained objects, allocation patterns, and unexpected memory growth.
10. Map lookups have expected constant-time complexity, while repeated array searches may require linear scans.
11. Concurrency manages overlapping tasks; parallelism executes tasks simultaneously.
12. They block the event loop and delay other JavaScript callbacks.
13. Reusing established connections instead of repeatedly creating new ones.
14. The application checks the cache, loads from the data source on a miss, and stores the result.
15. Many requests simultaneously attempt to regenerate an expired cache entry.
16. It avoids scanning and skipping large numbers of preceding records.
17. LCP measures loading, INP measures interaction responsiveness, and CLS measures visual instability.
18. Load testing evaluates expected workload; stress testing evaluates behavior beyond normal capacity.
19. A measurable performance degradation caused by a software or configuration change.
20. To ensure results reflect actual operating conditions and do not hide regressions.

# 🗁 Key Takeaways

* Performance engineering begins with measurement, not guesswork.
* Latency, throughput, utilization, and saturation describe different aspects of system behavior.
* Percentile latency reveals slow requests that averages can hide.
* Profiling identifies expensive code paths and resource consumption.
* Algorithm and data-structure choices can significantly affect performance.
* Database query optimization and connection pooling reduce unnecessary overhead.
* Caching improves repeated access patterns but requires deliberate invalidation strategies.
* Concurrency improves overlapping work, while parallelism enables simultaneous execution.
* API and frontend optimization should account for the complete user experience.
* Load, stress, spike, and soak testing reveal different performance characteristics.
* Performance budgets and continuous monitoring help prevent regressions.
* Every optimization should preserve correctness and demonstrate measurable improvement.
