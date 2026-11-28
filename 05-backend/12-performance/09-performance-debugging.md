# Performance Debugging

Performance debugging is the process of identifying, analyzing, and resolving problems that make an application slower, less responsive, or less efficient.

It involves investigating application behavior, measuring resource consumption, analyzing execution paths, and locating performance bottlenecks.

In backend development, performance problems can originate from:

* Inefficient algorithms.
* Slow database queries.
* Excessive network communication.
* Event loop blocking.
* Memory leaks.
* Unbounded concurrency.
* Poor caching strategies.
* Resource contention.
* External service dependencies.
* Infrastructure limitations.

Effective performance debugging focuses on finding the actual cause of a problem rather than applying random optimizations.

# 🗁 What Is Performance Debugging?

Performance debugging investigates why an application does not meet its performance expectations.

Example:

```text
API Endpoint: GET /api/products

Expected P95 Latency: 200ms
Actual P95 Latency:   1,500ms

Investigation:
  Application CPU:    35%
  Database CPU:       90%
  Database Latency:   1,200ms
  Cache Hit Ratio:    40%

Likely Bottleneck:
  Database Query Performance
```

The objective is to identify the component responsible for the delay and apply a measurable improvement.

# 🗁 Performance Debugging vs Functional Debugging

Functional debugging investigates incorrect application behavior.

Performance debugging investigates inefficient application behavior.

| Functional Debugging | Performance Debugging |
| --- | --- |
| Incorrect output | Slow response |
| Unexpected exceptions | High latency |
| Invalid data | Excessive memory usage |
| Broken business logic | Low throughput |
| Incorrect state transitions | High CPU utilization |
| Failed operations | Resource exhaustion |

An application can be functionally correct but perform poorly under production workloads.

Both types of debugging are important for backend reliability.

# 🗁 Common Performance Problems

**High CPU Utilization**

The application consumes excessive processor resources.

Possible causes:

* Expensive calculations.
* Inefficient algorithms.
* Excessive JSON processing.
* Synchronous operations.
* Infinite loops.
* Heavy regular expressions.

**High Memory Utilization**

The application consumes more memory than expected.

Possible causes:

* Memory leaks.
* Unbounded caches.
* Large in-memory collections.
* Retained object references.
* Excessive request buffering.
* Large database result sets.

**High Database Latency**

Database operations take longer than expected.

Possible causes:

* Missing indexes.
* Expensive joins.
* N+1 queries.
* Lock contention.
* Connection pool exhaustion.
* Large transactions.

**High Network Latency**

Communication between services takes too long.

Possible causes:

* Slow external APIs.
* DNS resolution delays.
* Network congestion.
* Large payloads.
* Excessive service-to-service requests.
* Connection establishment overhead.

**Low Throughput**

The application processes fewer requests than expected.

Possible causes:

* CPU saturation.
* Database bottlenecks.
* Limited connection pools.
* Excessive synchronization.
* Unbounded queues.
* Resource contention.

# 🗁 A Systematic Debugging Workflow

A structured debugging workflow makes performance investigations more reliable.

```text
Performance Problem
        |
        v
Define Expected Behavior
        |
        v
Reproduce the Problem
        |
        v
Collect Measurements
        |
        v
Identify the Bottleneck
        |
        v
Analyze Root Cause
        |
        v
Implement Optimization
        |
        v
Repeat Performance Test
        |
        v
Compare Results
        |
        v
Monitor in Production
```

Each stage should produce measurable evidence.

Avoid changing multiple unrelated components before understanding the problem.

# 🗁 Step 1: Define the Performance Problem

Start by describing the problem precisely.

Avoid vague statements such as:

```text
The API is slow.
```

Prefer measurable observations:

```text
Endpoint: GET /api/orders

Expected P95 Latency: 300ms
Actual P95 Latency:   1,800ms

Traffic: 500 requests/second

Observed Behavior:
- Latency increases during peak traffic.
- Database connections approach the configured limit.
- Error rate increases above 400 requests/second.
```

Useful questions:

* Which endpoint is slow?
* When does the problem occur?
* Does it affect every request?
* Does it occur only under high traffic?
* Did it start after a deployment?
* Is the database involved?
* Does memory usage increase over time?
* Are external services responding slowly?

A precise problem statement helps narrow the investigation.

# 🗁 Step 2: Reproduce the Problem

A performance problem should be reproducible whenever possible.

Useful reproduction techniques include:

* Load testing.
* Benchmarking.
* Profiling.
* Replaying representative requests.
* Using realistic datasets.
* Simulating concurrent users.
* Reproducing production-like infrastructure.

Example:

```bash
npx autocannon \
  -c 100 \
  -d 30 \
  http://localhost:3000/api/products
```

This benchmarks the endpoint using 100 concurrent connections for 30 seconds.

Record the test environment and configuration so results can be compared reliably.

# 🗁 Step 3: Measure Before Optimizing

Performance optimization should begin with measurement.

Important measurements include:

| Measurement | What It Reveals |
| --- | --- |
| Response Time | Request completion duration |
| P95 / P99 Latency | Slow-request behavior |
| Throughput | Processing capacity |
| Error Rate | Failed operations |
| CPU Usage | Processor consumption |
| Memory Usage | Memory consumption |
| Event Loop Lag | Event loop responsiveness |
| Database Latency | Query performance |
| Network Latency | Communication delays |
| Connection Usage | Resource contention |

Use monitoring tools to establish a baseline.

A baseline makes it possible to determine whether an optimization actually improves performance.

# 🗁 Step 4: Identify the Bottleneck

A bottleneck is a component that limits the performance of the overall system.

Consider this backend architecture:

```text
Client
  |
  v
Load Balancer
  |
  v
Node.js API
  |
  +----> Redis
  |
  +----> PostgreSQL
  |
  +----> External API
```

Possible bottlenecks include:

* Load balancer capacity.
* API server CPU.
* Event loop blocking.
* Redis latency.
* PostgreSQL query execution.
* External API response time.
* Network communication.

Use distributed tracing, profiling, and infrastructure metrics to identify which component contributes most to the delay.

# 🗁 CPU Profiling

CPU profiling identifies which functions consume processor time.

It helps locate:

* Expensive algorithms.
* Repeated computations.
* CPU-intensive transformations.
* Excessive serialization.
* Inefficient loops.
* Hot functions.

A CPU profile records function execution activity over time.

Example:

```text
Function                    CPU Time

calculateReport()           45%
transformRecords()           25%
JSON.stringify()             15%
validatePayload()            10%
Other                         5%
```

In this example, `calculateReport()` is the largest CPU consumer.

Optimizing it may provide the greatest improvement.

# 🗁 Node.js CPU Profiling

Node.js supports CPU profiling through the V8 profiler.

Start an application with:

```bash
node --cpu-prof server.js
```

The process generates a CPU profile file when it exits.

You can also start and stop CPU profiling programmatically using the Node.js Inspector APIs.

For production analysis, tools such as Chrome DevTools, Clinic.js, and supported application performance monitoring platforms can help inspect CPU profiles.

# 🗁 Chrome DevTools Performance Profiles

Chrome DevTools can inspect Node.js processes when connected through the Node.js inspector.

Start the application:

```bash
node --inspect server.js
```

For local development, open:

```text
chrome://inspect
```

Select the Node.js process and use the available profiling tools.

A CPU profile can reveal:

* Function call hierarchy.
* Self time.
* Total execution time.
* Repeated function calls.
* Expensive operations.

Use inspector access carefully and restrict it to trusted debugging environments.

# 🗁 Flame Graphs

A flame graph visualizes where CPU execution time is spent.

Example:

```text
                  requestHandler
                 /              \
          validateRequest      processData
                                   |
                              calculateReport
                              /            \
                         aggregate       transform
```

In a flame graph:

* The horizontal width represents the amount of sampled activity attributed to a function and its call stack.
* The vertical position represents stack depth.
* Wider areas generally indicate more sampled CPU time.

Flame graphs help identify expensive call paths without manually inspecting every function.

# 🗁 Node.js Event Loop Debugging

Node.js uses an event loop to coordinate asynchronous operations.

Long-running synchronous JavaScript can block the event loop and delay other requests.

Example:

```typescript
app.get("/report", (req, res) => {
  const result = calculateLargeReport();

  res.json(result);
});
```

If `calculateLargeReport()` takes several seconds, the event loop cannot process other JavaScript callbacks on that thread during the synchronous calculation.

Possible solutions:

* Optimize the calculation.
* Process data in smaller batches.
* Use worker threads.
* Move work to background jobs.
* Use asynchronous I/O where appropriate.

# 🗁 Measuring Event Loop Delay

Node.js provides `monitorEventLoopDelay()` through the `perf_hooks` module.

Example:

```typescript
import {
  monitorEventLoopDelay,
} from "node:perf_hooks";

const histogram = monitorEventLoopDelay({
  resolution: 20,
});

histogram.enable();

setInterval(() => {
  console.log({
    min: histogram.min / 1e6,
    max: histogram.max / 1e6,
    mean: histogram.mean / 1e6,
    p95: histogram.percentile(95) / 1e6,
    p99: histogram.percentile(99) / 1e6,
  });

  histogram.reset();
}, 5000);
```

The values are converted from nanoseconds to milliseconds.

Event loop delay can reveal periods when JavaScript execution prevents timely event loop progress.

# 🗁 Measuring Event Loop Utilization

Node.js also provides `eventLoopUtilization()`.

Example:

```typescript
import {
  performance,
} from "node:perf_hooks";

let previous = performance.eventLoopUtilization();

setInterval(() => {
  const current =
    performance.eventLoopUtilization();

  const result =
    performance.eventLoopUtilization(
      current,
      previous
    );

  previous = current;

  console.log({
    utilization: result.utilization,
    active: result.active,
    idle: result.idle,
  });
}, 5000);
```

Event loop utilization indicates how much time the event loop spends active relative to its idle time over the measured interval.

It is not the same as total machine CPU utilization.

Interpret it alongside CPU usage, event loop delay, and request latency.

# 🗁 Memory Profiling

Memory profiling identifies how an application allocates and retains memory.

It helps investigate:

* Memory leaks.
* Unexpected heap growth.
* Large object retention.
* Excessive garbage collection.
* Buffer accumulation.
* Unbounded caches.

Node.js exposes memory information through:

```typescript
console.log(process.memoryUsage());
```

Example output:

```javascript
{
  rss: 120000000,
  heapTotal: 60000000,
  heapUsed: 45000000,
  external: 8000000,
  arrayBuffers: 4000000
}
```

Important memory categories:

* `rss`: Total resident memory used by the process.
* `heapTotal`: Total allocated V8 heap.
* `heapUsed`: V8 heap currently occupied.
* `external`: Memory associated with native objects and external allocations.
* `arrayBuffers`: Memory used by ArrayBuffer and related objects.

Memory values should be evaluated over time rather than from a single measurement.

# 🗁 Detecting Memory Leaks

A memory leak occurs when memory remains retained even though the application no longer needs it.

Example:

```typescript
const requests: unknown[] = [];

app.post("/events", (req, res) => {
  requests.push(req.body);

  res.sendStatus(201);
});
```

The array grows continuously and retains every request body.

This can eventually exhaust available memory.

Possible solutions:

* Remove unnecessary references.
* Use bounded collections.
* Apply cache expiration.
* Process data in streams.
* Avoid retaining complete request objects.
* Release resources when no longer needed.

# 🗁 Heap Snapshots

A heap snapshot captures the JavaScript heap at a particular moment.

It helps identify which objects consume memory and why they remain reachable.

Start Node.js with inspector access:

```bash
node --inspect server.js
```

Connect using Chrome DevTools:

```text
chrome://inspect
```

Open the Memory panel and capture a heap snapshot.

A useful debugging process:

* Capture an initial snapshot.
* Generate representative application traffic.
* Capture another snapshot.
* Compare retained objects.
* Inspect unexpectedly growing collections.
* Follow retaining paths to locate references.

Heap snapshots can contain application data and sensitive values. Handle them as sensitive debugging artifacts.

# 🗁 Garbage Collection Debugging

Garbage collection automatically reclaims memory occupied by unreachable JavaScript objects.

However, frequent or expensive garbage collection can affect application latency.

Start Node.js with:

```bash
node --trace-gc server.js
```

This prints garbage collection information to the process output.

Investigate:

* Frequent garbage collection.
* Large heap growth.
* Long garbage collection pauses.
* High allocation rates.
* Repeated allocation of temporary objects.

Do not attempt to eliminate all garbage collection.

The objective is to understand memory behavior and prevent excessive allocation or unnecessary object retention.

# 🗁 Database Query Debugging

Slow database queries are common backend performance problems.

Start by identifying expensive queries.

PostgreSQL example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 100;
```

Inspect:

* Sequential scans.
* Index scans.
* Join algorithms.
* Sorting operations.
* Actual execution time.
* Estimated versus actual row counts.
* Rows removed by filters.

Possible improvements:

* Add appropriate indexes.
* Retrieve only required columns.
* Optimize joins.
* Reduce unnecessary queries.
* Eliminate N+1 patterns.
* Improve pagination.
* Reduce transaction duration.

An index should be added only when the workload and execution plan justify it.

# 🗁 Database Connection Debugging

Database connection problems can cause high request latency even when queries are relatively fast.

Monitor:

* Active connections.
* Idle connections.
* Waiting requests.
* Connection acquisition duration.
* Connection timeouts.
* Long-running transactions.

Example with PostgreSQL:

```sql
SELECT
    state,
    COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

This groups database sessions by their current state.

If application requests frequently wait for connections, investigate:

* Pool size.
* Query duration.
* Transaction duration.
* Application concurrency.
* Number of application instances.

Increasing the connection pool size without considering database capacity may make the problem worse.

# 🗁 Distributed Tracing

Distributed tracing helps identify where time is spent across multiple services.

Example:

```text
HTTP Request
     |
     v
API Gateway          10ms
     |
     v
User Service         20ms
     |
     v
Order Service        40ms
     |
     v
Payment Service     900ms
     |
     v
Response
```

The payment service is responsible for most of the observed request duration in this example.

Distributed traces help investigate:

* Slow service calls.
* Database operations.
* External API requests.
* Queue processing delays.
* Retry behavior.
* Network communication.
* Cross-service dependencies.

OpenTelemetry provides vendor-neutral instrumentation for traces, metrics, and logs.

# 🗁 Network Debugging

Network-related delays can originate from communication between application components.

Useful measurements include:

* DNS lookup duration.
* TCP connection establishment.
* TLS handshake duration.
* Time to first byte.
* Total response time.
* Request and response payload sizes.

Command-line tools can help inspect connectivity.

**DNS Lookup**

```bash
nslookup example.com
```

**Network Route**

```bash
traceroute example.com
```

On systems where `traceroute` is unavailable, use an equivalent platform-specific tool.

**HTTP Timing**

```bash
curl -o /dev/null -s -w \
"DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n" \
https://example.com
```

These measurements help distinguish DNS, connection, TLS, server-response, and total transfer delays.

# 🗁 External API Debugging

External services can introduce unpredictable latency.

Example:

```typescript
const response = await fetch(
  "https://api.example.com/data"
);
```

Possible problems:

* Slow response times.
* Network timeouts.
* Rate limits.
* Service outages.
* Large response payloads.
* Retry storms.

Useful strategies:

* Configure request timeouts.
* Reuse connections where supported.
* Limit concurrency.
* Apply bounded retries.
* Use exponential backoff.
* Cache suitable responses.
* Introduce circuit breakers.
* Move noncritical work to background jobs.

Retries should be bounded and use jitter where appropriate to avoid amplifying an outage.

# 🗁 Profiling Tools for Node.js

Several tools help investigate Node.js performance.

| Tool | Purpose |
| --- | --- |
| Node.js Inspector | Runtime debugging and profiling |
| `node:perf_hooks` | Performance measurements |
| `node --cpu-prof` | CPU profiling |
| `node --heap-prof` | Heap profiling |
| Chrome DevTools | CPU and memory analysis |
| Clinic.js | Node.js performance diagnostics |
| 0x | Flame graph generation |
| autocannon | HTTP benchmarking |
| k6 | Load testing |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |
| OpenTelemetry | Observability instrumentation |

Tool selection depends on the problem being investigated.

# 🗁 Clinic.js

Clinic.js is a suite of tools for diagnosing Node.js performance problems.

It provides different diagnostic tools:

* Clinic Doctor.
* Clinic Flame.
* Clinic Bubbleprof.

Install it:

```bash
npm install --global clinic
```

Run an application using Clinic Doctor:

```bash
clinic doctor \
  -- node server.js
```

Generate representative traffic against the application, then stop the process to produce a diagnostic report.

Clinic Flame can help identify CPU-intensive execution paths:

```bash
clinic flame \
  -- node server.js
```

Use a representative workload when profiling so that the generated reports reflect meaningful application behavior.

# 🗁 0x Flame Graph Tool

The `0x` tool can generate flame graphs for Node.js applications.

Install:

```bash
npm install --global 0x
```

Run:

```bash
0x server.js
```

Generate application traffic while profiling.

After the process exits, inspect the generated flame graph.

A flame graph helps identify functions that consume a large amount of sampled CPU time.

# 🗁 Logging for Performance Debugging

Logs provide contextual information about application behavior.

Useful performance-related log fields include:

* Request ID.
* Trace ID.
* HTTP method.
* Request path.
* Response status.
* Request duration.
* Database query duration.
* External API duration.
* Cache hit or miss.
* Error details.

Example using structured logging:

```typescript
logger.info({
  requestId,
  method: req.method,
  path: req.path,
  statusCode: res.statusCode,
  durationMs,
}, "HTTP request completed");
```

Avoid logging entire request bodies, credentials, tokens, or other sensitive information.

Logs should complement metrics and traces rather than replace them.

# 🗁 Correlating Logs, Metrics, and Traces

Combining observability signals makes performance investigations more effective.

```text
          Performance Problem
                  |
          +-------+-------+
          |       |       |
          v       v       v
         Logs   Metrics  Traces
          |       |       |
          v       v       v
      What      When     Where
      Happened  Happened Time Was Spent
          |       |       |
          +-------+-------+
                  |
                  v
             Root Cause
```

Example:

* Metrics show that P95 API latency increased.
* Traces show that database queries became slower.
* Logs identify the affected endpoint and query context.

Together, these signals provide a clearer explanation than any single source.

# 🗁 Performance Regression

A performance regression occurs when a code change causes performance to become worse.

Example:

```text
Release A

P95 Latency: 180ms

Release B

P95 Latency: 650ms
```

Potential causes:

* New inefficient database queries.
* Additional synchronous processing.
* Larger response payloads.
* Excessive logging.
* Unnecessary object allocation.
* Poorly configured caching.
* Increased external API calls.

Ways to detect regressions:

* Benchmark important endpoints.
* Run performance tests in CI.
* Compare deployment metrics.
* Monitor latency percentiles.
* Profile critical code paths.
* Maintain performance baselines.

A performance regression should be investigated in relation to the code and infrastructure changes introduced by the release.

# 🗁 Optimization Techniques

After identifying the bottleneck, choose an optimization that addresses its actual cause.

**Algorithm Optimization**

Replace inefficient algorithms with more efficient approaches.

Example:

```typescript
// Less efficient for repeated lookups
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
];

function findUser(id: number) {
  return users.find((user) => user.id === id);
}
```

For repeated lookups, a map can provide faster average lookup performance:

```typescript
const usersById = new Map(
  users.map((user) => [user.id, user])
);

function findUser(id: number) {
  return usersById.get(id);
}
```

**Database Optimization**

* Add appropriate indexes.
* Optimize queries.
* Reduce unnecessary round trips.
* Use connection pooling.
* Apply suitable pagination.

**Caching**

* Cache frequently accessed data.
* Set appropriate TTL values.
* Implement reliable invalidation.
* Avoid unbounded cache growth.

**Concurrency Optimization**

* Limit concurrent operations.
* Use worker threads for CPU-intensive tasks.
* Apply backpressure.
* Use background queues.

**Network Optimization**

* Reduce payload sizes.
* Reuse connections.
* Avoid unnecessary service calls.
* Apply compression when appropriate.

**Infrastructure Optimization**

* Scale application instances.
* Increase resources when justified.
* Tune container limits.
* Distribute workloads.
* Monitor saturation.

# 🗁 The Danger of Premature Optimization

Premature optimization means changing code to improve performance before establishing that a meaningful performance problem exists.

It can introduce:

* Unnecessary complexity.
* Hard-to-maintain code.
* Incorrect caching behavior.
* Additional infrastructure.
* New consistency problems.
* Difficult debugging.

A better approach:

```text
Measure
   |
   v
Identify Bottleneck
   |
   v
Understand Root Cause
   |
   v
Optimize
   |
   v
Measure Again
```

Prioritize optimizations that provide measurable benefits and do not compromise correctness or maintainability.

# 🗁 Production Performance Debugging

Production performance debugging requires additional care because real users and workloads are involved.

Useful practices:

* Monitor service-level indicators.
* Compare current and historical metrics.
* Use distributed tracing.
* Inspect structured logs.
* Profile representative workloads.
* Investigate recent deployments.
* Monitor database and cache health.
* Use gradual rollouts.
* Verify changes with production metrics.

Avoid introducing heavy profiling overhead or exposing debugging interfaces publicly.

When possible, use staging environments and controlled production diagnostics.

# 🗁 Practical Exercise

Build a performance debugging laboratory using Node.js, PostgreSQL, Redis, and monitoring tools.

**Application Requirements**

Create an API with:

* User endpoints.
* Product endpoints.
* Order endpoints.
* Search functionality.
* Dashboard reports.

**Introduce Performance Problems**

Create controlled examples of:

* CPU-intensive synchronous calculations.
* Memory leaks.
* N+1 database queries.
* Missing database indexes.
* Slow external API calls.
* Unbounded concurrency.
* Large response payloads.
* Cache stampedes.

**Debugging Tasks**

* Reproduce each problem.
* Record baseline metrics.
* Profile CPU usage.
* Measure event loop delay.
* Inspect memory usage.
* Capture heap snapshots.
* Analyze database execution plans.
* Inspect active database connections.
* Trace distributed requests.
* Identify slow network operations.

**Optimization Tasks**

* Improve inefficient algorithms.
* Move CPU-intensive work to worker threads.
* Fix memory retention.
* Add appropriate indexes.
* Eliminate N+1 queries.
* Introduce Redis caching.
* Add request timeouts.
* Limit concurrency.
* Reduce response payload sizes.

**Monitoring Tasks**

Use Prometheus and Grafana to monitor:

* Request rate.
* P50, P95, and P99 latency.
* Error rate.
* CPU usage.
* Memory usage.
* Event loop delay.
* Event loop utilization.
* Database latency.
* Connection pool usage.
* Redis performance.

**Results Report**

Record your findings:

| Measurement | Before | After |
| --- | --- | --- |
| Average Latency | Measure | Measure |
| P95 Latency | Measure | Measure |
| P99 Latency | Measure | Measure |
| Throughput | Measure | Measure |
| CPU Usage | Measure | Measure |
| Memory Usage | Measure | Measure |
| Event Loop Delay | Measure | Measure |
| Database Query Time | Measure | Measure |
| Error Rate | Measure | Measure |

For each problem, document:

* Symptoms.
* Reproduction steps.
* Measurements.
* Root cause.
* Optimization applied.
* Before-and-after results.

The objective is to develop a repeatable process for identifying and resolving backend performance problems.

# 🗁 Knowledge Check

* What is performance debugging?
* How does performance debugging differ from functional debugging?
* What are common backend performance problems?
* Why should performance problems be described using measurable observations?
* Why is reproducing a performance issue important?
* What is a performance bottleneck?
* What is CPU profiling?
* What is a flame graph?
* How can Node.js event loop blocking affect API latency?
* What does `monitorEventLoopDelay()` measure?
* What is event loop utilization?
* What is the difference between heap memory and RSS?
* How can heap snapshots help identify memory leaks?
* What does garbage collection do?
* How can PostgreSQL execution plans reveal slow queries?
* What causes database connection pool exhaustion?
* How does distributed tracing help locate latency?
* Which network timings should be investigated?
* Why should external API calls have timeouts?
* What is a performance regression?
* How can performance tests detect regressions?
* Why is premature optimization dangerous?
* How can logs, metrics, and traces complement one another?
* What should be considered when debugging production systems?
* Why should performance improvements be measured after implementation?

# 🗁 Key Takeaways

* Performance debugging identifies the causes of inefficient application behavior.
* Start with a measurable problem statement and a reproducible workload.
* Establish performance baselines before changing code.
* CPU profiling reveals expensive execution paths.
* Event loop delay helps identify blocked or delayed Node.js execution.
* Heap snapshots help investigate retained objects and memory leaks.
* Database execution plans reveal query execution behavior.
* Distributed tracing identifies where time is spent across services.
* Logs and metrics provide essential context for performance investigations.
* Optimization should address verified bottlenecks rather than assumptions.
* Performance regressions should be detected through repeatable testing and monitoring.
* Production debugging requires controlled diagnostics and careful resource management.
* Measure again after every meaningful optimization to verify its impact.

# 🗁 Further Reading

* [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)
* [Node.js Inspector](https://nodejs.org/api/inspector.html)
* [Node.js CLI Profiling Options](https://nodejs.org/api/cli.html)
* [Node.js Process Memory Usage](https://nodejs.org/api/process.html#processmemoryusage)
* [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/)
* [Chrome DevTools Memory](https://developer.chrome.com/docs/devtools/memory/)
* [Clinic.js Documentation](https://clinicjs.org/)
* [0x Flame Graph Tool](https://github.com/davidmarkclements/0x)
* [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [Grafana k6 Documentation](https://grafana.com/docs/k6/latest/)
* [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
* [Grafana Documentation](https://grafana.com/docs/)
