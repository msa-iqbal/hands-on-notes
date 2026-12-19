# Node.js Performance Debugging

Performance debugging is the process of identifying, analyzing, and resolving performance problems in a Node.js application.

As applications grow, performance issues can appear in different parts of the system:

* Slow JavaScript execution.
* High CPU utilization.
* Excessive memory consumption.
* Memory leaks.
* Event loop blocking.
* Slow database queries.
* Inefficient network operations.
* Excessive garbage collection.
* High request latency.
* Poor throughput under concurrent workloads.

Effective performance debugging requires measuring application behavior, identifying bottlenecks, understanding their root causes, and validating improvements.

The goal is not simply to make code execute faster. It is to improve the application's overall responsiveness, resource efficiency, scalability, and reliability.

# 🗁 Understanding Performance Problems

A performance problem occurs when an application consumes excessive resources or takes longer than expected to complete an operation.

Different symptoms can indicate different underlying problems.

| Symptom | Possible Cause |
| --- | --- |
| High CPU usage | Expensive calculations or inefficient loops |
| High memory usage | Large objects, memory leaks, excessive caching |
| Increasing memory over time | Retained references or unbounded collections |
| Slow API responses | Database queries, external services, blocking code |
| High event loop delay | Long-running synchronous JavaScript |
| Low throughput | Resource contention or inefficient request handling |
| Frequent garbage collection | Excessive short-lived object allocation |
| Slow startup | Expensive initialization or dependency loading |

A symptom does not necessarily identify the root cause.

For example, high API latency may be caused by a slow database query rather than inefficient JavaScript.

Performance debugging should begin with measurements instead of assumptions.

# 🗁 Understanding the Performance Debugging Workflow

A systematic debugging process makes performance investigations more reliable.

```text
Identify Performance Problem
           |
           v
Collect Measurements
           |
           v
Establish Baseline
           |
           v
Locate Bottleneck
           |
           v
Investigate Root Cause
           |
           v
Implement Improvement
           |
           v
Benchmark Again
           |
           v
Validate Results
```

A practical workflow includes:

* Identify the affected operation or endpoint.
* Collect CPU, memory, latency, and throughput measurements.
* Reproduce the problem under controlled conditions.
* Determine which subsystem is responsible.
* Inspect relevant code and runtime behavior.
* Make a targeted improvement.
* Repeat the same measurements.
* Verify that the improvement does not introduce regressions.

# 🗁 Understanding Performance Metrics

Performance debugging depends on selecting meaningful metrics.

Important metrics include:

| Metric | Meaning |
| --- | --- |
| CPU utilization | Percentage of available CPU capacity being used |
| Memory usage | Memory consumed by the application |
| Heap usage | Memory used by the V8 JavaScript heap |
| RSS | Total resident memory occupied by the process |
| Latency | Time required to complete an operation |
| Throughput | Number of operations completed per unit of time |
| Event loop delay | Delay in processing event loop operations |
| Event loop utilization | Proportion of monitored time the event loop is active |
| Garbage collection time | Time spent reclaiming memory |
| Error rate | Proportion of operations that fail |

These metrics describe different aspects of application performance.

For example, CPU utilization measures processor activity, while event loop utilization describes activity within the event loop. They are related but not interchangeable.

# 🗁 Understanding CPU Bottlenecks

A CPU bottleneck occurs when computation consumes more processing capacity than is available.

Common causes include:

* Large synchronous loops.
* Expensive mathematical calculations.
* Repeated data transformations.
* Inefficient algorithms.
* Complex regular expressions.
* Large JSON serialization operations.
* Excessive object processing.
* CPU-intensive encryption or compression.

Example of an inefficient operation:

```javascript
function findDuplicates(numbers) {
  const duplicates = [];

  for (let i = 0; i < numbers.length; i++) {
    for (let j = i + 1; j < numbers.length; j++) {
      if (numbers[i] === numbers[j]) {
        duplicates.push(numbers[i]);
      }
    }
  }

  return duplicates;
}
```

This algorithm uses nested loops and can require quadratic time.

A more efficient approach uses a `Set`:

```javascript
function findDuplicates(numbers) {
  const seen = new Set();
  const duplicates = new Set();

  for (const number of numbers) {
    if (seen.has(number)) {
      duplicates.add(number);
    } else {
      seen.add(number);
    }
  }

  return [...duplicates];
}
```

The improved implementation has approximately linear time complexity for typical `Set` operations.

Algorithmic improvements can provide much larger benefits than low-level code optimizations.

# 🗁 Measuring Execution Time

Node.js provides `performance` through the `node:perf_hooks` module.

Use `performance.now()` to measure elapsed time with high-resolution timing.

Example:

```javascript
import { performance } from "node:perf_hooks";

const start = performance.now();

function calculate() {
  let total = 0;

  for (let i = 0; i < 100_000_000; i++) {
    total += i;
  }

  return total;
}

const result = calculate();

const end = performance.now();

console.log("Result:", result);
console.log("Execution time:", end - start, "ms");
```

This helps measure how long a synchronous operation takes.

For meaningful benchmarks:

* Run the same workload multiple times.
* Avoid comparing runs under different system loads.
* Account for JIT compilation and warm-up.
* Use realistic input sizes.
* Avoid logging inside measured loops.
* Measure complete operations as well as individual functions.

A single timing measurement is not sufficient to establish reliable performance characteristics.

# 🗁 Using the Performance API

The Performance API provides additional tools for recording and measuring application operations.

Example:

```javascript
import { performance } from "node:perf_hooks";

performance.mark("operation-start");

function processData() {
  return Array.from(
    { length: 1_000_000 },
    (_, index) => index * 2
  );
}

const result = processData();

performance.mark("operation-end");

performance.measure(
  "data-processing",
  "operation-start",
  "operation-end"
);

const measurements = performance.getEntriesByType("measure");

for (const measurement of measurements) {
  console.log({
    name: measurement.name,
    duration: measurement.duration,
  });
}

performance.clearMarks();
performance.clearMeasures();
```

Important methods include:

| Method | Purpose |
| --- | --- |
| `performance.now()` | Returns a high-resolution timestamp |
| `performance.mark()` | Records a named timestamp |
| `performance.measure()` | Measures the duration between marks |
| `performance.getEntriesByType()` | Retrieves recorded performance entries |
| `performance.clearMarks()` | Removes recorded marks |
| `performance.clearMeasures()` | Removes recorded measurements |

This approach is useful for measuring specific application operations.

# 🗁 Understanding CPU Profiling

CPU profiling helps identify which functions consume the most processor time.

A CPU profile records execution samples and provides information about:

* Frequently executed functions.
* Expensive call paths.
* Self time.
* Total time.
* Function invocation patterns.

Node.js supports CPU profiling through V8 profiling options and diagnostic tools.

Start an application with CPU profiling enabled:

```bash
node --cpu-prof server.js
```

Node.js generates a CPU profile file when the process exits.

You can inspect the resulting profile using Chrome DevTools.

A typical CPU profile helps answer questions such as:

* Which function consumes the most CPU?
* Which functions call expensive operations?
* Are loops executing too many times?
* Is serialization consuming significant processing time?
* Is a particular dependency responsible for excessive computation?

CPU profiling is particularly useful when an application exhibits high CPU utilization.

# 🗁 Using the Node.js Inspector

Node.js includes an inspector interface that allows debugging and profiling through compatible development tools.

Start an application with the inspector:

```bash
node --inspect server.js
```

By default, Node.js exposes the inspector on port `9229`.

You can open Chrome DevTools and connect to the Node.js process.

Alternatively, use the inspector with an application that starts only when a debugger attaches:

```bash
node --inspect-brk server.js
```

The `--inspect-brk` option pauses execution at the beginning of the application until a debugger attaches.

The inspector provides access to:

* Breakpoints.
* Call stacks.
* CPU profiling.
* Heap snapshots.
* Runtime inspection.
* Memory allocation analysis.

Avoid exposing the inspector interface publicly in production environments.

# 🗁 Understanding Heap Snapshots

A heap snapshot captures information about objects currently allocated in the V8 heap.

Heap snapshots are useful for investigating:

* Memory leaks.
* Unexpectedly large objects.
* Retained references.
* Growing collections.
* Objects that remain reachable longer than expected.

You can capture a heap snapshot using Node.js command-line options:

```bash
node --heapsnapshot-signal=SIGUSR2 server.js
```

On supported operating systems, send the configured signal:

```bash
kill -USR2 <process-id>
```

Node.js writes a heap snapshot that can be inspected in Chrome DevTools.

Another option is the inspector interface.

Example using the inspector protocol through the built-in `node:inspector` module:

```javascript
import inspector from "node:inspector/promises";
import fs from "node:fs";

const session = new inspector.Session();

session.connect();

const snapshot = await new Promise((resolve, reject) => {
  let data = "";

  session.on("HeapProfiler.addHeapSnapshotChunk", (message) => {
    data += message.params.chunk;
  });

  session.post("HeapProfiler.takeHeapSnapshot", null, (error) => {
    if (error) {
      reject(error);
    } else {
      resolve(data);
    }
  });
});

fs.writeFileSync(
  "heap-snapshot.heapsnapshot",
  snapshot
);

session.disconnect();
```

For large applications, use a streaming approach for snapshot chunks instead of accumulating the entire snapshot in a single string.

Heap snapshot generation can pause execution and consume significant memory.

# 🗁 Understanding Memory Leaks

A memory leak occurs when an application retains references to objects that are no longer needed.

Because those objects remain reachable, the garbage collector cannot reclaim them.

Common causes include:

* Unbounded caches.
* Forgotten event listeners.
* Global references.
* Unreleased timers.
* Closures retaining large objects.
* Unbounded queues.
* Long-lived references to request data.
* Improper resource cleanup.

Example of a memory leak:

```javascript
const cache = [];

function storeData(data) {
  cache.push(data);
}

setInterval(() => {
  storeData({
    timestamp: Date.now(),
    data: new Array(100_000).fill("data"),
  });
}, 1000);
```

The cache grows continuously because old entries are never removed.

A bounded cache provides better memory control:

```javascript
const cache = [];

const MAX_ENTRIES = 100;

function storeData(data) {
  cache.push(data);

  if (cache.length > MAX_ENTRIES) {
    cache.shift();
  }
}
```

The cache now has a maximum number of entries.

A real cache may also require expiration, eviction policies, and concurrency considerations.

# 🗁 Monitoring Memory Usage

Node.js provides `process.memoryUsage()` for inspecting memory consumption.

Example:

```javascript
const memory = process.memoryUsage();

console.log({
  rss: memory.rss,
  heapTotal: memory.heapTotal,
  heapUsed: memory.heapUsed,
  external: memory.external,
  arrayBuffers: memory.arrayBuffers,
});
```

Important properties:

| Property | Meaning |
| --- | --- |
| `rss` | Resident Set Size: total resident memory used by the process |
| `heapTotal` | Total V8 heap memory allocated |
| `heapUsed` | V8 heap memory currently used |
| `external` | Memory associated with native objects bound to JavaScript objects |
| `arrayBuffers` | Memory allocated for ArrayBuffers and related buffers |

Memory values are reported in bytes.

Convert bytes into megabytes:

```javascript
const memory = process.memoryUsage();

const toMB = (bytes) => {
  return (bytes / 1024 / 1024).toFixed(2);
};

console.log({
  rss: `${toMB(memory.rss)} MB`,
  heapUsed: `${toMB(memory.heapUsed)} MB`,
  heapTotal: `${toMB(memory.heapTotal)} MB`,
});
```

Monitor memory over time rather than relying on a single measurement.

# 🗁 Understanding Garbage Collection

V8 uses garbage collection to reclaim memory occupied by objects that are no longer reachable.

Garbage collection is necessary for memory management, but excessive allocation or frequent collection can affect performance.

Common indicators of garbage collection pressure include:

* Frequent garbage collection cycles.
* Increasing application latency.
* High allocation rates.
* Large memory usage fluctuations.
* Significant time spent collecting garbage.

Node.js can expose garbage collection information through V8 tracing options.

Example:

```bash
node --trace-gc server.js
```

This prints garbage collection information to the terminal.

Use the output to investigate collection frequency and memory behavior.

Avoid manually forcing garbage collection as a normal application optimization strategy.

# 🗁 Understanding Event Loop Delay

The event loop is responsible for coordinating JavaScript callbacks and asynchronous operations.

Long-running synchronous operations can prevent the event loop from processing scheduled callbacks promptly.

This creates event loop delay.

Node.js provides `monitorEventLoopDelay()` through `node:perf_hooks`.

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
    min: histogram.min / 1e6,
    max: histogram.max / 1e6,
    mean: histogram.mean / 1e6,
    p99: histogram.percentile(99) / 1e6,
  });

  histogram.reset();
}, 5000);
```

The histogram records event loop delay measurements in nanoseconds.

Dividing by one million converts nanoseconds to milliseconds.

This is useful for detecting situations where synchronous JavaScript is blocking normal event loop progress.

# 🗁 Understanding Event Loop Utilization

Event loop utilization measures how much of the monitored time the event loop spends active.

Node.js exposes `eventLoopUtilization()` through `node:perf_hooks`.

Example:

```javascript
import { performance } from "node:perf_hooks";

let previous = performance.eventLoopUtilization();

setInterval(() => {
  const current = performance.eventLoopUtilization();

  const result = performance.eventLoopUtilization(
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

Event loop utilization is a ratio between `0` and `1`.

For example:

```text
0.00 = No measured active event loop time
0.50 = 50% measured utilization
1.00 = 100% measured utilization
```

High event loop utilization can indicate a busy JavaScript thread.

However, high utilization does not automatically mean poor performance. It should be interpreted alongside latency, throughput, and event loop delay.

# 🗁 Understanding API Latency

API latency measures how long an API request takes to complete.

A useful application should track more than average response time.

Important latency measurements include:

| Metric | Meaning |
| --- | --- |
| Average | Arithmetic mean of measured response times |
| Median (P50) | Half of requests complete within this duration |
| P90 | 90% of requests complete within this duration |
| P95 | 95% of requests complete within this duration |
| P99 | 99% of requests complete within this duration |
| Maximum | Slowest observed request |

Percentiles reveal slow requests that averages can hide.

For example:

```text
API Response Times

P50:  40 ms
P90:  90 ms
P95: 150 ms
P99: 800 ms
```

Most requests are relatively fast, but a small percentage experience much higher latency.

This may indicate:

* Slow database queries.
* External service delays.
* Resource contention.
* Garbage collection pauses.
* Event loop blocking.
* Uneven workload distribution.

# 🗁 Measuring HTTP Request Duration

You can measure request duration directly in an HTTP server.

Example using Express:

```javascript
import express from "express";
import { performance } from "node:perf_hooks";

const app = express();

app.use((request, response, next) => {
  const start = performance.now();

  response.once("finish", () => {
    const duration = performance.now() - start;

    console.log({
      method: request.method,
      path: request.path,
      statusCode: response.statusCode,
      duration: `${duration.toFixed(2)} ms`,
    });
  });

  next();
});

app.get("/", (request, response) => {
  response.json({
    message: "Hello from Node.js",
  });
});

app.listen(3000);
```

The `finish` event indicates that the response has been handed off for transmission.

It does not necessarily mean that the client has received every byte.

For deeper analysis, measure database operations and external service calls separately.

# 🗁 Understanding Database Bottlenecks

Database operations are a frequent source of backend performance problems.

Common causes include:

* Missing indexes.
* Inefficient queries.
* N+1 query problems.
* Excessive database round trips.
* Large result sets.
* Unnecessary joins.
* Poor connection pool configuration.
* Long-running transactions.
* Lock contention.

Example of an N+1 query problem:

```javascript
const users = await db.user.findMany();

for (const user of users) {
  user.posts = await db.post.findMany({
    where: {
      userId: user.id,
    },
  });
}
```

If there are 100 users, this may execute 101 database queries.

A more efficient approach retrieves related records in fewer operations.

For example, using a database query or ORM relation-loading feature:

```javascript
const users = await db.user.findMany({
  include: {
    posts: true,
  },
});
```

The exact implementation depends on the database and ORM.

Database profiling and query execution plans should be used to confirm whether a query is actually inefficient.

# 🗁 Understanding Network Bottlenecks

An application may be slow because it spends time waiting for external services.

Examples include:

* Third-party APIs.
* Remote databases.
* Internal microservices.
* Object storage.
* External authentication providers.

Useful measurements include:

* DNS lookup duration.
* Connection establishment time.
* TLS handshake duration.
* Time to first byte.
* Response transfer duration.
* Timeout frequency.
* Retry frequency.

Use request timeouts and connection reuse where appropriate.

Avoid unlimited retries because they can increase load on an already struggling dependency.

# 🗁 Understanding Profiling vs Benchmarking

Profiling and benchmarking are related but serve different purposes.

| Profiling | Benchmarking |
| --- | --- |
| Investigates where resources are consumed | Measures how fast a workload executes |
| Helps identify bottlenecks | Compares performance |
| Examines execution behavior | Produces performance measurements |
| Uses CPU profiles, heap snapshots, traces | Uses controlled workloads and timing |

Example:

* Profiling identifies that a function consumes 70% of CPU time.
* Benchmarking compares two implementations of that function.

Both are useful when improving application performance.

# 🗁 Using Benchmark Tests

A benchmark measures the performance of an operation under controlled conditions.

Example:

```javascript
import { performance } from "node:perf_hooks";

function benchmark(name, operation, iterations = 5) {
  const durations = [];

  for (let i = 0; i < iterations; i++) {
    const start = performance.now();

    operation();

    const end = performance.now();

    durations.push(end - start);
  }

  const average =
    durations.reduce((sum, duration) => sum + duration, 0) /
    durations.length;

  console.log({
    name,
    average: `${average.toFixed(2)} ms`,
  });
}

function implementationA() {
  return Array.from(
    { length: 100_000 },
    (_, index) => index
  );
}

function implementationB() {
  const result = [];

  for (let i = 0; i < 100_000; i++) {
    result.push(i);
  }

  return result;
}

benchmark("Array.from", implementationA);
benchmark("For loop", implementationB);
```

This is a basic illustration.

Reliable benchmarking should include warm-up iterations, repeated runs, controlled inputs, and statistical analysis.

For more advanced benchmarking, consider dedicated libraries such as Benchmark.js.

# 🗁 Understanding Load Testing

Load testing evaluates application performance under simulated traffic.

It helps identify how an application behaves as concurrent users and requests increase.

Important load testing measurements include:

* Requests per second.
* Average latency.
* P95 and P99 latency.
* Error rate.
* CPU utilization.
* Memory consumption.
* Database connection usage.
* Throughput under concurrency.

Common load testing tools include:

* k6.
* Artillery.
* Apache JMeter.
* autocannon.

Example using autocannon:

```bash
npm install --save-dev autocannon
```

Run a load test:

```bash
npx autocannon -c 100 -d 30 http://localhost:3000
```

This example creates 100 concurrent connections and runs the test for 30 seconds.

Load tests should use controlled environments and realistic request patterns.

# 🗁 Understanding Node.js Diagnostic Reports

Node.js diagnostic reports provide detailed information about the state of a process.

They can include:

* JavaScript stack traces.
* JavaScript heap information.
* Native stack information.
* Operating system details.
* Resource usage.
* Loaded shared libraries.
* Runtime configuration.

Generate a diagnostic report using:

```bash
node --report-on-fatalerror server.js
```

This instructs Node.js to generate a report when a fatal error occurs.

You can also generate a report programmatically:

```javascript
import process from "node:process";

const reportPath = process.report.writeReport();

console.log("Diagnostic report:", reportPath);
```

Diagnostic reports are useful when investigating production crashes and unusual runtime behavior.

# 🗁 Understanding Node.js Warning and Trace Options

Node.js provides command-line options that help investigate runtime behavior.

| Option | Purpose |
| --- | --- |
| `--inspect` | Enables the inspector |
| `--inspect-brk` | Enables the inspector and pauses at startup |
| `--cpu-prof` | Generates a CPU profile |
| `--trace-gc` | Prints garbage collection information |
| `--trace-warnings` | Prints stack traces for process warnings |
| `--heapsnapshot-signal` | Configures a signal for heap snapshot generation |
| `--report-on-fatalerror` | Generates a diagnostic report on fatal errors |
| `--trace-uncaught` | Prints stack traces for uncaught exceptions |

These options should be selected according to the problem being investigated.

Enabling every diagnostic option simultaneously can create additional overhead and produce excessive output.

# 🗁 Understanding Performance Monitoring in Production

Performance monitoring provides continuous visibility into application behavior.

Production monitoring should cover several dimensions.

**Application metrics**

* Request count.
* Request duration.
* Error rate.
* Throughput.
* Queue size.

**Runtime metrics**

* CPU utilization.
* Memory usage.
* Heap usage.
* Event loop delay.
* Event loop utilization.
* Garbage collection behavior.

**Infrastructure metrics**

* Container CPU usage.
* Container memory usage.
* Disk utilization.
* Network activity.
* Operating system resource limits.

**Dependency metrics**

* Database query duration.
* Connection pool usage.
* External API latency.
* Message queue processing time.
* Cache hit rate.

Monitoring helps identify performance degradation before it becomes a major incident.

# 🗁 Understanding Structured Logging for Performance

Structured logs make performance information easier to search, filter, and analyze.

Example:

```javascript
import { performance } from "node:perf_hooks";

async function processOrder(orderId) {
  const start = performance.now();

  try {
    // Process order.
  } finally {
    const duration = performance.now() - start;

    console.log(JSON.stringify({
      event: "order_processing",
      orderId,
      durationMs: Number(duration.toFixed(2)),
    }));
  }
}
```

In production, use a structured logging library and avoid logging sensitive information.

Useful fields include:

* Timestamp.
* Request ID.
* Operation name.
* Duration.
* Status.
* Error classification.
* Dependency name.

This makes it easier to correlate slow operations with specific requests or dependencies.

# 🗁 Understanding Performance Debugging Tools

Several tools are useful for investigating Node.js performance.

| Tool | Primary Use |
| --- | --- |
| Chrome DevTools | CPU profiling and heap inspection |
| Node.js Inspector | Runtime debugging and profiling |
| `node:perf_hooks` | Application timing and event loop measurements |
| `process.memoryUsage()` | Memory measurements |
| Clinic.js | Node.js performance diagnostics |
| 0x | Flamegraph-based CPU profiling |
| autocannon | HTTP load testing |
| k6 | Load and performance testing |
| Artillery | Load and API performance testing |
| OpenTelemetry | Distributed traces, metrics, and instrumentation |

Choose tools based on the bottleneck being investigated.

# 🗁 Understanding Flamegraphs

A flamegraph visualizes sampled stack traces to show where execution time is spent.

It helps identify expensive functions and call paths.

Typical characteristics:

* Wider blocks represent more sampled execution time.
* Blocks are arranged by call hierarchy.
* Parent functions appear beneath their child calls.
* Expensive paths become easier to identify visually.

Flamegraphs are especially useful when a CPU profile contains many functions and execution paths.

A wide function block may indicate a performance hotspot, but it should be investigated in context rather than optimized automatically.

# 🗁 Understanding Performance Regression

A performance regression occurs when a code change makes an application slower or less resource-efficient.

Common causes include:

* New database queries.
* Increased object allocation.
* More expensive algorithms.
* Additional synchronous processing.
* Inefficient serialization.
* Increased network requests.
* Changes in caching behavior.

Prevent regressions through:

* Repeatable benchmarks.
* Automated load tests.
* Performance monitoring.
* Code review.
* Baseline comparisons.
* Production metrics.

A performance optimization should be validated against the same workload and environment used for the original measurement.

# 🗁 Best Practices

* Measure before optimizing.
* Identify the actual bottleneck instead of guessing.
* Establish a baseline before making changes.
* Use CPU profiling for CPU-intensive problems.
* Use heap snapshots for memory investigations.
* Monitor memory usage over time.
* Track event loop delay and utilization.
* Measure API latency using percentiles.
* Investigate database queries independently.
* Use realistic load testing.
* Compare implementations under controlled conditions.
* Avoid excessive logging inside performance-critical code.
* Monitor production behavior continuously.
* Validate improvements after every optimization.
* Document important performance findings.
* Consider the trade-offs between speed, memory, complexity, and maintainability.

# 🗁 Practical Exercises

* Measure the execution time of a CPU-intensive function.
* Compare two algorithms using different input sizes.
* Create a CPU profile using `--cpu-prof`.
* Inspect a CPU profile in Chrome DevTools.
* Start Node.js with the inspector enabled.
* Capture and inspect a heap snapshot.
* Create a simple memory leak and identify it.
* Monitor memory using `process.memoryUsage()`.
* Record event loop delay using `monitorEventLoopDelay()`.
* Measure event loop utilization.
* Build middleware that records HTTP request duration.
* Identify an N+1 database query problem.
* Benchmark two implementations of the same operation.
* Load-test an HTTP endpoint using autocannon.
* Generate a Node.js diagnostic report.
* Compare API P50, P95, and P99 latency.
* Introduce a performance regression and detect it through benchmarking.
* Create a small performance monitoring dashboard.

# 🗁 Key Takeaways

* Performance debugging identifies and resolves application bottlenecks.
* Measurements should guide optimization decisions.
* CPU profiling helps identify expensive JavaScript execution paths.
* Heap snapshots help investigate memory leaks and retained objects.
* `process.memoryUsage()` provides important memory measurements.
* `monitorEventLoopDelay()` helps detect event loop blocking.
* `eventLoopUtilization()` measures event loop activity.
* API latency should be evaluated using percentiles, not only averages.
* Database and network bottlenecks require separate investigation.
* Benchmarking compares performance under controlled conditions.
* Load testing evaluates behavior under concurrent workloads.
* Diagnostic reports provide useful information about runtime failures.
* Production monitoring helps detect performance degradation.
* Every optimization should be measured and validated.
* Performance improvements should balance speed, resource consumption, reliability, and maintainability.
