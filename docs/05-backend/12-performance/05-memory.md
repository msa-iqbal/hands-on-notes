# Memory

Memory management is a critical part of backend performance engineering.

Every backend application uses memory to store temporary data, objects, request information, cached values, database results, and application state.

Efficient memory management helps applications remain responsive, stable, and scalable.

Poor memory management can cause:

* Excessive memory consumption.
* Garbage collection overhead.
* Slow request processing.
* Memory leaks.
* Application crashes.
* Container restarts.
* Out-of-memory errors.

Understanding how memory works in Node.js and backend systems helps developers identify memory bottlenecks and build reliable applications.

# 🗁 What Is Memory?

Memory is the storage space used by a running application to hold data that it needs during execution.

When a backend application starts, the operating system allocates memory to its process.

The application uses this memory for:

* JavaScript objects.
* Variables.
* Function execution.
* Request and response data.
* Buffers.
* Database results.
* Cached values.
* Runtime metadata.
* Native modules.
* Thread and runtime resources.

Example:

```typescript
const user = {
  id: 101,
  name: "John",
  email: "john@example.com",
};

const orders = [
  { id: 1, total: 100 },
  { id: 2, total: 200 },
];
```

The JavaScript runtime allocates memory to represent these objects and their associated data.

When objects are no longer needed and become unreachable, the garbage collector may reclaim their memory.

# 🗁 Memory Units

Memory is commonly measured using these units:

| Unit | Approximate Size |
| --- | ---: |
| Byte (B) | 8 bits |
| Kilobyte (KB) | 1,000 bytes |
| Megabyte (MB) | 1,000 KB |
| Gigabyte (GB) | 1,000 MB |
| Kibibyte (KiB) | 1,024 bytes |
| Mebibyte (MiB) | 1,024 KiB |
| Gibibyte (GiB) | 1,024 MiB |

Be aware that operating systems, monitoring tools, and cloud platforms may use decimal or binary units.

For example, 1 GB and 1 GiB are not exactly the same size.

# 🗁 Memory in a Backend Application

A backend application uses several categories of memory.

```text
Backend Process
      |
      +-- JavaScript Heap
      |      |
      |      +-- Objects
      |      +-- Arrays
      |      +-- Strings
      |      +-- Closures
      |
      +-- External Memory
      |      |
      |      +-- Buffers
      |      +-- Native Objects
      |
      +-- Code and Runtime Memory
      |
      +-- Native Allocations
```

The exact memory layout depends on the runtime, operating system, libraries, and native modules.

In Node.js, the JavaScript heap is only one part of the process's total memory consumption.

# 🗁 Stack Memory

The call stack manages function execution contexts.

It tracks active function calls and associated execution information.

Example:

```typescript
function first() {
  second();
}

function second() {
  third();
}

function third() {
  console.log("Executing third");
}

first();
```

Execution flow:

```text
Call Stack

+----------------+
| third()        |
+----------------+
| second()       |
+----------------+
| first()        |
+----------------+
```

When `third()` finishes, its execution context is removed from the stack.

Then `second()` finishes, followed by `first()`.

Stack memory is typically associated with:

* Function call frames.
* Local execution state.
* Return addresses.
* References needed during execution.

The exact placement of JavaScript values is managed by the engine and should not be assumed to follow a simplistic rule that every local variable lives directly on the machine stack.

# 🗁 Heap Memory

Heap memory is used for dynamically allocated objects and other data structures managed by the runtime.

Example:

```typescript
const user = {
  id: 1,
  name: "Alice",
};

const products = [
  { id: 101, price: 100 },
  { id: 102, price: 200 },
];
```

Objects and arrays are managed as heap allocations by the JavaScript engine.

Heap memory is important because backend applications frequently create and manipulate objects.

Large numbers of objects or long-lived references can increase heap consumption.

# 🗁 Stack vs Heap

| Characteristic | Stack | Heap |
| --- | --- | --- |
| Main purpose | Function execution | Dynamic data allocation |
| Typical contents | Call frames and execution state | Objects and dynamically allocated data |
| Management | Runtime and execution mechanism | Memory allocator and garbage collector |
| Lifetime | Associated with execution frames | Depends on allocation and reachability |
| Common issue | Stack overflow | Heap exhaustion or memory leak |

The distinction is useful for understanding runtime behavior, although modern JavaScript engines use sophisticated optimizations and memory representations.

# 🗁 Memory Allocation

Memory allocation is the process of reserving memory for data.

Example:

```typescript
const users = [];

for (let i = 0; i < 100_000; i++) {
  users.push({
    id: i,
    name: `User ${i}`,
  });
}
```

This creates many objects and stores references to them in an array.

As the array grows, the application requires additional memory.

Memory allocation can occur through:

* Object creation.
* Array creation.
* String creation.
* Buffer allocation.
* Library operations.
* Native module operations.
* Data parsing and transformation.

Not every allocation remains in memory permanently.

When data becomes unreachable, the garbage collector may eventually reclaim the corresponding memory.

# 🗁 Memory Deallocation

Memory deallocation is the process of releasing memory that is no longer needed.

In JavaScript, developers generally do not manually free ordinary objects.

Instead, the garbage collector identifies objects that are no longer reachable and reclaims their memory.

Example:

```typescript
let user = {
  id: 1,
  name: "Alice",
};

user = null;
```

If no other references to the original object exist, it becomes eligible for garbage collection.

Eligible does not mean immediately collected.

The garbage collector decides when to perform collection according to runtime conditions.

# 🗁 Garbage Collection

Garbage collection (GC) is an automatic memory-management mechanism that identifies memory that is no longer needed and makes it available for reuse.

JavaScript engines such as V8 use garbage collection to manage JavaScript heap memory.

A simplified garbage collection process:

```text
Object Allocation
       |
       v
Object Becomes Unreachable
       |
       v
Garbage Collector Identifies
Unreachable Memory
       |
       v
Memory Is Reclaimed
       |
       v
Memory Can Be Reused
```

Garbage collection reduces the need for manual memory management.

However, garbage collection still consumes CPU resources and can affect application performance.

# 🗁 Reachability

An object is reachable when it can be accessed through references originating from runtime roots.

Typical roots include:

* Global variables.
* Active function execution contexts.
* References held by runtime internals.
* Active closures.
* Other reachable objects.

Example:

```typescript
const user = {
  name: "Alice",
  profile: {
    city: "Dhaka",
  },
};
```

The `user` object references the `profile` object.

Both remain reachable while the reference chain is reachable.

If the application removes its last reference to `user`, neither object needs to remain alive unless another reference exists.

# 🗁 Mark-and-Sweep Garbage Collection

Mark-and-sweep is a common garbage collection technique.

It identifies reachable objects and reclaims objects that cannot be reached.

**Mark Phase**

The garbage collector starts from root references and marks reachable objects.

**Sweep Phase**

Unmarked objects are considered unreachable and their memory can be reclaimed.

Example:

```text
Before Collection

Root
 |
 v
Object A ----> Object B

Object C ----> Object D

Object A and B are reachable.
Object C and D are unreachable.
```

After marking and sweeping:

```text
Root
 |
 v
Object A ----> Object B

Object C and D memory reclaimed.
```

Modern JavaScript engines use more advanced garbage collection strategies, including generational and incremental techniques.

# 🗁 Generational Garbage Collection

Generational garbage collection is based on the observation that many objects become unreachable shortly after allocation.

A simplified model divides objects into generations.

**Young Generation**

Contains recently allocated objects.

Short-lived objects are often reclaimed here.

**Old Generation**

Contains objects that survive multiple garbage collection cycles.

These objects are treated as longer-lived allocations.

```text
New Object
    |
    v
Young Generation
    |
    +---- Becomes Unreachable
    |          |
    |          v
    |       Reclaimed
    |
    +---- Survives Collection
               |
               v
        May Be Promoted
               |
               v
         Old Generation
```

This approach can improve garbage collection efficiency by focusing more frequent collection work on short-lived objects.

The exact promotion and collection policies depend on the JavaScript engine.

# 🗁 Garbage Collection and Performance

Garbage collection can affect backend performance.

Potential effects include:

* CPU consumption.
* Allocation overhead.
* Increased latency.
* Temporary execution pauses.
* Memory pressure.

Example:

```typescript
app.get("/report", (req, res) => {
  const records = [];

  for (let i = 0; i < 1_000_000; i++) {
    records.push({
      id: i,
      value: Math.random(),
    });
  }

  res.json(records);
});
```

This endpoint allocates a large number of objects.

It may cause:

* High heap usage.
* Expensive serialization.
* Increased garbage collection activity.
* Large response payloads.
* High memory consumption across concurrent requests.

Possible improvements include pagination, streaming, database-side aggregation, and avoiding unnecessary object creation.

# 🗁 Memory Leak

A memory leak occurs when an application retains references to data that it no longer needs.

Because those objects remain reachable, the garbage collector cannot reclaim them.

Example:

```typescript
const requests: unknown[] = [];

app.use((req, res, next) => {
  requests.push({
    method: req.method,
    url: req.url,
    timestamp: Date.now(),
  });

  next();
});
```

The array grows indefinitely.

Every stored object remains reachable through the `requests` array.

Over time, memory consumption can increase continuously.

# 🗁 Common Causes of Memory Leaks

**Global References**

Unnecessary data stored in global variables may remain reachable for the lifetime of the process.

**Unbounded Caches**

Caches that continuously grow without eviction can consume increasing amounts of memory.

**Event Listener Leaks**

Listeners that are never removed may retain references to objects and closures.

**Unmanaged Timers**

Long-lived intervals or timeouts can retain references to objects.

**Closures**

Closures may retain references to variables from their surrounding lexical environments.

**Unreleased Resources**

Streams, sockets, and other resources that are not closed correctly can retain memory.

**Large In-Memory Collections**

Storing entire datasets in memory when only a portion is needed can create unnecessary memory pressure.

**Pending Promises**

Long-running operations may retain associated request data and references.

# 🗁 Preventing Memory Leaks

Useful practices include:

* Remove unnecessary event listeners.
* Clear timers when they are no longer required.
* Bound in-memory caches.
* Use cache eviction policies.
* Avoid unnecessary global state.
* Release resources properly.
* Stream large datasets.
* Avoid retaining large request objects.
* Monitor heap usage.
* Investigate continuously growing memory trends.

Example of managing an interval:

```typescript
const interval = setInterval(() => {
  console.log("Background task");
}, 1000);

function stopBackgroundTask() {
  clearInterval(interval);
}
```

Stopping the interval prevents it from continuing to execute unnecessarily.

# 🗁 Memory Management in Node.js

Node.js uses the V8 JavaScript engine to execute JavaScript.

Its memory consumption includes more than the JavaScript heap.

Important memory categories include:

**Heap Used**

The portion of the V8 heap currently occupied by JavaScript objects.

**Heap Total**

The total heap memory currently allocated by V8.

**External Memory**

Memory associated with native objects and resources accessible from JavaScript.

**Array Buffers**

Memory associated with `ArrayBuffer` and related binary data structures.

**Resident Set Size (RSS)**

The amount of physical memory currently resident for the process.

RSS includes the JavaScript heap, native allocations, code, and other process memory.

# 🗁 Monitoring Node.js Memory

Node.js provides the `process.memoryUsage()` API.

Example:

```typescript
import process from "node:process";

const memory = process.memoryUsage();

console.log({
  rss: memory.rss,
  heapTotal: memory.heapTotal,
  heapUsed: memory.heapUsed,
  external: memory.external,
  arrayBuffers: memory.arrayBuffers,
});
```

The returned values are measured in bytes.

Convert them to megabytes:

```typescript
function toMB(bytes: number) {
  return Number(
    (bytes / 1024 / 1024).toFixed(2)
  );
}

const memory = process.memoryUsage();

console.log({
  rssMB: toMB(memory.rss),
  heapTotalMB: toMB(memory.heapTotal),
  heapUsedMB: toMB(memory.heapUsed),
  externalMB: toMB(memory.external),
  arrayBuffersMB: toMB(memory.arrayBuffers),
});
```

This helps identify memory consumption trends during application execution.

# 🗁 V8 Heap Statistics

Node.js provides the `node:v8` module for accessing V8-specific information.

Example:

```typescript
import {
  getHeapStatistics,
} from "node:v8";

const statistics = getHeapStatistics();

console.log({
  totalHeapSize:
    statistics.total_heap_size,

  usedHeapSize:
    statistics.used_heap_size,

  heapSizeLimit:
    statistics.heap_size_limit,

  totalAvailableSize:
    statistics.total_available_size,
});
```

These statistics help developers understand JavaScript heap behavior.

The heap size limit is not the same as the process's total memory limit.

Native allocations and other process memory also consume resources.

# 🗁 Monitoring Memory With Prometheus

Memory metrics can be exported to Prometheus using `prom-client`.

Example:

```typescript
import {
  Gauge,
  Registry,
} from "prom-client";

import process from "node:process";

const register = new Registry();

const processMemory = new Gauge({
  name: "nodejs_process_memory_bytes",
  help: "Node.js process memory usage",
  labelNames: ["type"],
});

register.registerMetric(processMemory);

setInterval(() => {
  const memory = process.memoryUsage();

  processMemory.set(
    { type: "rss" },
    memory.rss
  );

  processMemory.set(
    { type: "heap_used" },
    memory.heapUsed
  );

  processMemory.set(
    { type: "heap_total" },
    memory.heapTotal
  );

  processMemory.set(
    { type: "external" },
    memory.external
  );
}, 5000);
```

Expose the registry through a metrics endpoint:

```typescript
app.get("/metrics", async (req, res) => {
  res.setHeader(
    "Content-Type",
    register.contentType
  );

  res.end(await register.metrics());
});
```

This allows Prometheus to collect memory measurements periodically.

Monitor trends rather than treating one memory reading as proof of a memory leak.

# 🗁 Heap Snapshots

A heap snapshot captures information about JavaScript heap objects and their references at a particular moment.

It helps identify:

* Unexpectedly large objects.
* Retained objects.
* Memory leaks.
* Reference chains.
* Large collections.
* Objects that should have been released.

Node.js supports heap snapshots through the V8 inspector and diagnostic tooling.

For example, using the inspector:

```bash
node --inspect app.js
```

Then:

* Open Chrome DevTools.
* Navigate to the Memory panel.
* Capture a heap snapshot.
* Inspect retained objects.
* Compare snapshots over time.

Heap snapshots can consume significant memory and processing resources.

Capture them carefully, especially in production environments.

# 🗁 Garbage Collection Monitoring

Node.js provides performance entry types for observing garbage collection activity.

Example:

```typescript
import {
  PerformanceObserver,
} from "node:perf_hooks";

const observer = new PerformanceObserver(
  (list) => {
    for (const entry of list.getEntries()) {
      console.log({
        type: entry.entryType,
        durationMs: entry.duration,
        kind: entry.detail,
      });
    }
  }
);

observer.observe({
  entryTypes: ["gc"],
});
```

This can help identify garbage collection activity and its duration.

Use the runtime documentation for the exact performance entry details supported by your Node.js version.

# 🗁 Buffer Memory

Buffers are used to represent binary data in Node.js.

They are especially important for:

* File processing.
* Network communication.
* Image processing.
* Streaming.
* Cryptographic operations.

Example:

```typescript
import { Buffer } from "node:buffer";

const buffer = Buffer.from(
  "Hello Backend"
);

console.log(buffer);
console.log(buffer.length);
```

Buffers can consume memory outside the ordinary V8 JavaScript heap.

For example:

```typescript
const buffer = Buffer.alloc(10 * 1024 * 1024);
```

This allocates a 10 MiB buffer.

Large numbers of buffers can increase external memory and RSS.

# 🗁 Buffer Memory Management

Avoid unnecessarily loading large files entirely into memory.

Problematic approach:

```typescript
import {
  readFile,
} from "node:fs/promises";

const file = await readFile(
  "large-file.zip"
);

await uploadFile(file);
```

The entire file is loaded into memory before uploading.

For large files, use streams:

```typescript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream(
  "large-file.zip"
);

stream.pipe(uploadDestination);
```

Streaming allows data to be processed in chunks rather than requiring the entire file to be held in memory.

Production implementations should also handle stream errors, cancellation, and destination backpressure.

# 🗁 Memory and Streams

Streams process data incrementally.

They are useful when handling large datasets, files, and network responses.

Example:

```typescript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream(
  "large-data.csv",
  {
    highWaterMark: 64 * 1024,
  }
);

stream.on("data", (chunk) => {
  console.log(
    "Received bytes:",
    chunk.length
  );
});

stream.on("end", () => {
  console.log("Processing completed");
});

stream.on("error", (error) => {
  console.error(error);
});
```

The `highWaterMark` controls the stream's buffering threshold or chunk size behavior, depending on stream type.

It does not represent a strict total memory limit.

# 🗁 Memory and Backpressure

Backpressure prevents a fast producer from overwhelming a slower consumer.

Consider:

```text
Fast Producer
      |
      v
  Data Stream
      |
      v
Slow Consumer
```

Without backpressure, buffered data may accumulate and consume increasing amounts of memory.

Node.js streams provide mechanisms to coordinate producers and consumers.

For example:

```typescript
import {
  pipeline,
} from "node:stream/promises";

import {
  createReadStream,
  createWriteStream,
} from "node:fs";

await pipeline(
  createReadStream("input.dat"),
  createWriteStream("output.dat")
);
```

`pipeline()` coordinates stream processing and handles important error and cleanup behavior.

This is generally preferable to manually connecting streams when building robust file-processing pipelines.

# 🗁 Memory and Caching

Caching improves performance by keeping frequently accessed data available for reuse.

However, an unbounded cache can become a memory problem.

Example:

```typescript
const cache = new Map<string, unknown>();

function setCache(
  key: string,
  value: unknown
) {
  cache.set(key, value);
}
```

This cache has no size limit or eviction policy.

If new keys are continuously added, memory usage can grow indefinitely.

Common eviction strategies include:

**LRU (Least Recently Used)**

Evicts entries that have not been accessed recently.

**LFU (Least Frequently Used)**

Evicts entries with the lowest access frequency.

**TTL (Time to Live)**

Expires entries after a configured duration.

**Maximum Size**

Limits the total number of entries or estimated memory consumption.

For larger applications, consider a bounded cache library or an external cache such as Redis.

# 🗁 Memory and Database Queries

Database queries can consume significant application memory.

Example:

```typescript
const users = await prisma.user.findMany();
```

Loading every user record may consume excessive memory when the table contains millions of records.

Better approaches include pagination:

```typescript
const users = await prisma.user.findMany({
  skip: 0,
  take: 100,
});
```

For large datasets, cursor-based pagination or database streaming mechanisms may be more appropriate.

Other useful techniques include:

* Selecting only required columns.
* Limiting result sizes.
* Processing records in batches.
* Avoiding unnecessary object transformations.
* Using database-side aggregation.
* Releasing references after processing.

# 🗁 Memory and Request Handling

HTTP requests can introduce memory pressure.

Large request bodies, uploaded files, and retained request objects can increase memory consumption.

Example:

```typescript
app.use(express.json({
  limit: "1mb",
}));
```

This configures a JSON request-body size limit.

Request limits help protect applications from unnecessarily large payloads.

For large file uploads, streaming or multipart processing is usually preferable to loading entire files into memory.

Also avoid storing entire request and response objects in long-lived global collections or caches.

# 🗁 Memory Limits in Node.js

Node.js uses V8-managed heap limits, which are distinct from operating-system or container memory limits.

The V8 heap limit can be adjusted using:

```bash
node --max-old-space-size=4096 app.js
```

This configures the old-space memory limit to approximately 4,096 MiB.

Increasing the heap limit does not automatically improve memory efficiency.

It can also increase the risk of the process exceeding its container or machine memory allocation.

Set memory limits based on:

* Available system memory.
* Container limits.
* Number of application instances.
* Native memory usage.
* Expected workload.
* Garbage collection behavior.

# 🗁 Memory in Docker Containers

Containers have memory limits that restrict how much memory a process can consume.

Example:

```yaml
services:
  api:
    image: backend-api
    deploy:
      resources:
        limits:
          memory: 512M
```

Container resource configuration depends on the Docker deployment mode and environment.

When running containers, monitor:

* Container memory usage.
* Process RSS.
* Heap usage.
* External memory.
* Container memory limit.
* Out-of-memory events.
* Restart counts.

A Node.js process can be terminated by the container runtime if total memory consumption exceeds its allowed limit.

This can happen even when JavaScript heap usage appears reasonable because RSS includes more than the JavaScript heap.

# 🗁 Common Memory Problems

**Memory Leak**

Memory consumption grows because unnecessary references remain alive.

**Heap Exhaustion**

The JavaScript heap approaches its available limit.

**High External Memory**

Buffers and native allocations consume substantial memory.

**Excessive Allocation**

The application creates large numbers of temporary objects.

**Large Payload Processing**

Files or API responses are loaded entirely into memory.

**Unbounded Cache Growth**

Cached values accumulate without eviction.

**Excessive Concurrent Requests**

Many simultaneous requests retain large amounts of data.

**Container Out-of-Memory Termination**

The process exceeds the available container memory limit.

# 🗁 Memory Optimization Best Practices

* Monitor RSS, heap usage, and external memory.
* Investigate continuously growing memory consumption.
* Avoid unnecessary object allocation.
* Use streams for large data transfers.
* Implement bounded caches.
* Paginate large database results.
* Limit request-body sizes.
* Avoid retaining unnecessary references.
* Remove event listeners when they are no longer needed.
* Clear unnecessary timers.
* Apply backpressure to streaming pipelines.
* Limit concurrency for memory-intensive operations.
* Use heap snapshots when investigating leaks.
* Test memory usage under realistic workloads.
* Configure container memory limits carefully.

# 🗁 Practical Exercise

Build a Node.js API and investigate its memory behavior.

**Application Requirements**

* Create an Express application.
* Add a PostgreSQL connection.
* Add Redis caching.
* Implement a file-upload endpoint.
* Implement a file-download endpoint.
* Add a large dataset processing endpoint.
* Export process memory metrics.

**Memory Monitoring Tasks**

* Record RSS.
* Record heap used.
* Record heap total.
* Record external memory.
* Record array buffer memory.
* Observe memory during normal traffic.
* Observe memory during high concurrency.

**Memory Leak Tasks**

* Create an unbounded global array.
* Generate repeated requests.
* Monitor memory growth.
* Capture heap snapshots.
* Identify retained objects.
* Remove unnecessary references.
* Repeat the test.

**Optimization Tasks**

* Replace large file reads with streams.
* Add pagination to database queries.
* Implement a bounded cache.
* Add request-body limits.
* Apply bounded concurrency.
* Use stream pipelines.
* Compare memory consumption before and after optimization.

**Container Tasks**

* Run the application inside Docker.
* Set a container memory limit.
* Generate a realistic workload.
* Observe container memory usage.
* Investigate out-of-memory behavior.
* Adjust memory configuration.

Record your results:

| Measurement | Before | After |
| --- | --- | --- |
| RSS | Measure | Measure |
| Heap Used | Measure | Measure |
| Heap Total | Measure | Measure |
| External Memory | Measure | Measure |
| Memory Growth | Measure | Measure |
| P95 Latency | Measure | Measure |
| Container Memory | Measure | Measure |

The objective is to understand how memory is allocated, retained, reclaimed, and monitored in a production-style backend application.

# 🗁 Knowledge Check

* What is memory in a backend application?
* What is the difference between stack and heap memory?
* What is memory allocation?
* What is memory deallocation?
* What is garbage collection?
* What does object reachability mean?
* How does mark-and-sweep garbage collection work?
* What is generational garbage collection?
* How can garbage collection affect performance?
* What is a memory leak?
* What are common causes of memory leaks?
* How can unnecessary event listeners cause memory leaks?
* How does Node.js manage JavaScript heap memory?
* What is the difference between heap used and heap total?
* What is RSS?
* What is external memory?
* How can `process.memoryUsage()` help monitor memory?
* What are heap snapshots?
* Why can Buffer allocations increase RSS?
* Why are streams useful for large files?
* What is backpressure?
* How can unbounded caches cause memory problems?
* Why should large database results be paginated?
* What does `--max-old-space-size` configure?
* Why can a container terminate a Node.js process even when heap usage is below its limit?

# 🗁 Key Takeaways

* Memory stores the data and execution state required by backend applications.
* Stack memory supports function execution, while heap memory manages dynamically allocated data.
* JavaScript engines use garbage collection to reclaim unreachable objects.
* Garbage collection consumes resources and can affect latency.
* Memory leaks occur when unnecessary references prevent objects from being reclaimed.
* Node.js memory usage includes the JavaScript heap, external memory, native allocations, and other process resources.
* RSS provides a broader view of process memory consumption than heap usage alone.
* Buffers can consume significant memory outside the ordinary JavaScript heap.
* Streams reduce the need to load entire datasets or files into memory.
* Backpressure protects memory when producers and consumers operate at different speeds.
* Bounded caches, pagination, request limits, and concurrency controls help prevent excessive memory consumption.
* Heap snapshots and memory metrics are valuable tools for diagnosing memory problems.
* Container memory limits must account for total process memory, not only the JavaScript heap.

# 🗁 Further Reading

* [Node.js Process API](https://nodejs.org/api/process.html)
* [Node.js V8 API](https://nodejs.org/api/v8.html)
* [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)
* [Node.js Buffer API](https://nodejs.org/api/buffer.html)
* [Node.js Streams](https://nodejs.org/api/stream.html)
* [Node.js Diagnostics](https://nodejs.org/en/learn/diagnostics)
* [V8 Garbage Collection](https://v8.dev/blog/trash-talk)
* [Chrome DevTools Memory Problems](https://developer.chrome.com/docs/devtools/memory-problems)
* [Prometheus Instrumentation](https://prometheus.io/docs/practices/instrumentation/)
* [Docker Resource Constraints](https://docs.docker.com/engine/containers/resource_constraints/)
