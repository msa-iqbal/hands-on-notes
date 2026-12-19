# Node.js Memory Management

Memory management is the process of allocating, using, tracking, and releasing memory while an application executes.

In Node.js, memory management is primarily handled by the V8 JavaScript engine and the Node.js runtime.

JavaScript developers do not normally allocate and free memory manually. Instead, V8 automatically manages JavaScript objects through garbage collection.

However, automatic memory management does not eliminate memory-related problems.

A Node.js application can still experience:

* Memory leaks.
* Excessive memory allocation.
* High garbage collection overhead.
* Heap exhaustion.
* External memory growth.
* Large object retention.
* Out-of-memory crashes.

Understanding how Node.js manages memory is essential for building stable, scalable backend applications.

# 🗁 Understanding Node.js Memory Architecture

Node.js memory is not limited to the JavaScript heap.

A running Node.js process uses several memory regions and resources.

Important components include:

* V8 heap.
* V8-managed objects.
* JavaScript execution stacks.
* Native memory.
* External memory.
* Buffer and ArrayBuffer allocations.
* Runtime and library allocations.
* Memory used by loaded modules and executable code.

A simplified representation:

```text
Node.js Process
      |
      +-------------------------+
      |                         |
      v                         v
 JavaScript Runtime       Native Runtime
      |                         |
      v                         v
   V8 Engine                 libuv
      |                         |
      v                         v
 JavaScript Heap        Native Allocations
      |
      +-------------------------+
      |
      v
 Garbage Collection
```

The exact memory layout is more complex, but this model helps distinguish JavaScript-managed memory from native allocations.

# 🗁 Understanding the V8 Heap

V8 is the JavaScript engine used by Node.js.

It manages JavaScript objects, arrays, functions, strings, and other runtime values.

Example:

```javascript
const user = {
  id: 101,
  name: "John",
  active: true,
};

const users = [
  user,
  {
    id: 102,
    name: "Alice",
    active: true,
  },
];
```

The objects and arrays in this example are managed by V8.

V8 allocates memory when objects are created and reclaims memory when objects become unreachable.

Developers generally interact with memory through JavaScript references rather than managing physical memory addresses.

# 🗁 Understanding Stack and Heap Memory

JavaScript execution involves both stack-based execution structures and heap-managed objects.

**Stack**

The execution stack tracks function calls and their execution contexts.

Example:

```javascript
function first() {
  second();
}

function second() {
  third();
}

function third() {
  console.log("Executing");
}

first();
```

The call stack tracks the active function execution sequence.

**Heap**

The heap stores dynamically allocated objects and other data managed by the JavaScript engine.

Example:

```javascript
const user = {
  name: "John",
  address: {
    city: "Dhaka",
  },
};
```

The object and nested object are managed as heap data.

A simplified comparison:

| Stack | Heap |
| --- | --- |
| Tracks function execution | Stores dynamically allocated objects |
| Follows call and return operations | Managed through allocation and garbage collection |
| Contains execution-related data | Contains objects and other runtime data |
| Deep recursion can exhaust stack capacity | Excessive allocation can exhaust heap capacity |

JavaScript engines have implementation-specific memory layouts. The distinction is a conceptual model rather than a complete description of every internal allocation.

# 🗁 Understanding Memory Allocation

Memory allocation occurs when an application creates data that requires storage.

Example:

```javascript
const name = "John";

const users = [];

users.push({
  id: 1,
  name,
});
```

The application creates a string reference, an array, and an object.

V8 manages the necessary allocations.

Repeated allocation can increase memory usage.

Example:

```javascript
function generateUsers() {
  const users = [];

  for (let i = 0; i < 100_000; i++) {
    users.push({
      id: i,
      name: `User ${i}`,
    });
  }

  return users;
}

const result = generateUsers();
```

The returned array remains reachable through `result`, so its objects cannot be reclaimed while that reference remains.

Large allocations are not automatically memory leaks. They become problematic when memory usage exceeds available capacity or when objects remain retained longer than necessary.

# 🗁 Understanding Garbage Collection

Garbage collection is the automatic process of identifying and reclaiming memory occupied by objects that are no longer reachable.

V8 uses generational garbage collection strategies.

A simplified lifecycle:

```text
Object Created
      |
      v
Young Generation
      |
      v
Object Survives Collection
      |
      v
Object Promoted
      |
      v
Old Generation
      |
      v
Eventually Reclaimed
      |
      v
Memory Reused
```

The actual V8 garbage collector uses multiple spaces and collection strategies, including generational and concurrent techniques.

Developers do not normally need to trigger garbage collection manually.

# 🗁 Understanding Object Reachability

An object can be collected when it is no longer reachable from the application's live references.

Consider:

```javascript
let user = {
  name: "John",
};

user = null;
```

Initially, `user` references an object.

After assigning `null`, that particular reference no longer points to the object.

If no other references exist, the object becomes eligible for garbage collection.

However, becoming eligible does not mean it is collected immediately.

Garbage collection runs according to the engine's internal memory-management decisions.

# 🗁 Understanding Garbage Collection Roots

Garbage collection starts by identifying objects reachable from specific root references.

Common roots include:

* Global objects.
* Active execution contexts.
* Local variables currently in use.
* References held by native runtime components.
* Other engine-managed root references.

A simplified example:

```text
GC Roots
   |
   +------> Global Variables
   |
   +------> Active Function Contexts
   |
   +------> Runtime References
                |
                v
             Objects
                |
                v
          Referenced Data
```

Objects reachable through these references remain available.

Objects that cannot be reached from any root can become eligible for collection.

# 🗁 Understanding Mark-and-Sweep

Mark-and-sweep is a fundamental garbage collection concept.

It involves two main stages.

**Mark**

The garbage collector identifies objects reachable from root references.

**Sweep**

Objects that are not marked as reachable can be reclaimed.

Conceptual example:

```text
Before Collection:

Root
 |
 v
 A ---> B

 C ---> D


After Marking:

Root
 |
 v
 A ---> B

 C ---> D
 ^      ^
Unreachable Objects

After Sweeping:

Root
 |
 v
 A ---> B

C and D are reclaimed
```

Modern V8 garbage collection is more sophisticated than a simple stop-the-world mark-and-sweep algorithm. It uses multiple collection techniques to improve efficiency and reduce application pauses.

# 🗁 Understanding Generational Garbage Collection

Most JavaScript objects have relatively short lifetimes.

For example:

* Temporary request objects.
* Intermediate arrays.
* Short-lived function results.
* Temporary strings.

Generational garbage collection takes advantage of this observation.

V8 divides heap memory into generations.

**Young Generation**

Stores newly allocated objects.

Objects that do not survive young-generation collections can be reclaimed relatively quickly.

**Old Generation**

Stores objects that survive long enough to be promoted.

Long-lived objects are managed in this generation.

Conceptual structure:

```text
V8 Heap
   |
   +----------------------+
   |                      |
   v                      v
Young Generation     Old Generation
   |                      |
   v                      v
Short-lived Objects   Long-lived Objects
```

The young generation can be collected more frequently because many objects become unreachable quickly.

The old generation requires different collection strategies because its objects tend to remain alive longer.

# 🗁 Understanding Garbage Collection Pauses

Garbage collection requires CPU resources.

Some collection operations may temporarily pause JavaScript execution.

These pauses can affect application latency.

For example:

```text
Request Received
      |
      v
Application Processing
      |
      v
Garbage Collection Pause
      |
      v
Application Resumes
      |
      v
Response Sent
```

Large heaps and excessive object allocation can increase garbage collection pressure.

V8 uses concurrent and incremental techniques to reduce pauses where possible, but garbage collection can still affect performance.

# 🗁 Understanding Heap Memory Metrics

Node.js provides `process.memoryUsage()` to inspect memory consumption.

Example:

```javascript
const memory = process.memoryUsage();

console.log(memory);
```

Typical output structure:

```javascript
{
  rss: 125829120,
  heapTotal: 52428800,
  heapUsed: 31457280,
  external: 4194304,
  arrayBuffers: 2097152
}
```

The values are measured in bytes.

Important properties:

| Property | Description |
| --- | --- |
| `rss` | Resident Set Size: physical memory occupied by the process |
| `heapTotal` | Total memory allocated for the V8 heap |
| `heapUsed` | Memory currently used by the V8 heap |
| `external` | Memory associated with native objects bound to JavaScript objects |
| `arrayBuffers` | Memory allocated for ArrayBuffer and SharedArrayBuffer, including Buffer allocations |

Example converting bytes into megabytes:

```javascript
function getMemoryUsage() {
  const memory = process.memoryUsage();

  const toMB = (bytes) => {
    return Number((bytes / 1024 / 1024).toFixed(2));
  };

  return {
    rss: toMB(memory.rss),
    heapTotal: toMB(memory.heapTotal),
    heapUsed: toMB(memory.heapUsed),
    external: toMB(memory.external),
    arrayBuffers: toMB(memory.arrayBuffers),
  };
}

console.log(getMemoryUsage());
```

# 🗁 Understanding RSS

RSS stands for Resident Set Size.

It represents the amount of physical memory currently occupied by a process.

RSS includes more than the JavaScript heap.

It may include:

* V8 heap pages.
* Native allocations.
* Executable code.
* Loaded libraries.
* Buffer-related memory.
* Other resident process memory.

Example:

```javascript
setInterval(() => {
  const { rss } = process.memoryUsage();

  console.log({
    rssMB: (rss / 1024 / 1024).toFixed(2),
  });
}, 5000);
```

RSS is especially important when monitoring Node.js applications in containers because container memory limits apply to total process memory, not only JavaScript heap usage.

# 🗁 Understanding External Memory

External memory refers to memory associated with native objects that are bound to JavaScript objects.

A common example is Node.js Buffer allocation.

Example:

```javascript
const buffer = Buffer.alloc(50 * 1024 * 1024);

console.log(process.memoryUsage());
```

This creates a Buffer of approximately 50 MB.

The allocation contributes to external memory and ArrayBuffer-related memory statistics.

The JavaScript object representing the Buffer is relatively small compared with its underlying memory allocation.

This distinction explains why heap usage can remain relatively low while RSS increases significantly.

# 🗁 Understanding Buffer Memory

Buffers represent binary data.

They are frequently used for:

* File processing.
* Network communication.
* Image processing.
* Encryption.
* Compression.
* Streaming.

Example:

```javascript
const buffer = Buffer.from("Hello Node.js");

console.log(buffer.length);

console.log(buffer.toString());
```

Large Buffer allocations can consume substantial memory.

For example:

```javascript
const buffers = [];

for (let i = 0; i < 100; i++) {
  buffers.push(Buffer.alloc(10 * 1024 * 1024));
}
```

This creates approximately 1,000 MB of Buffer payload.

Keeping all these Buffers referenced prevents their underlying memory from being released.

For large files and binary data, streams are often preferable to loading entire files into memory.

# 🗁 Understanding Memory Leaks

A memory leak occurs when an application retains references to objects that are no longer needed.

Because those objects remain reachable, garbage collection cannot reclaim them.

Example:

```javascript
const users = [];

function addUser(user) {
  users.push(user);
}
```

If this function stores every user indefinitely, memory usage continues increasing.

The problem is not garbage collection. The objects remain reachable through the global `users` array.

Common causes include:

* Unbounded arrays and maps.
* Global variables retaining unnecessary data.
* Event listeners that are never removed.
* Timers that are never cleared.
* Closures retaining large objects.
* Caches without eviction.
* Unreleased subscriptions.
* Long-lived references to request data.
* Improperly managed streams and connections.

# 🗁 Memory Leak Caused by Event Listeners

Event listeners can retain references to objects.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

function createHandler(user) {
  return () => {
    console.log(user.name);
  };
}

function registerUser(user) {
  emitter.on("update", createHandler(user));
}
```

Every registered listener retains access to its associated user through a closure.

If listeners are never removed, the application may retain users unnecessarily.

A cleanup approach:

```javascript
function registerUser(user) {
  const handler = () => {
    console.log(user.name);
  };

  emitter.on("update", handler);

  return () => {
    emitter.off("update", handler);
  };
}
```

The returned function allows the caller to remove the listener when it is no longer required.

# 🗁 Memory Leak Caused by Timers

Timers can retain references to data.

Example:

```javascript
const users = new Map();

function registerUser(id, user) {
  users.set(id, user);

  setInterval(() => {
    console.log(users.get(id));
  }, 1000);
}
```

If users are removed from the map but their intervals remain active, the timer callbacks can continue retaining associated state.

A safer implementation stores and clears the timer:

```javascript
const userTimers = new Map();

function registerUser(id, user) {
  const timer = setInterval(() => {
    console.log(user.name);
  }, 1000);

  userTimers.set(id, timer);
}

function removeUser(id) {
  const timer = userTimers.get(id);

  if (timer) {
    clearInterval(timer);
    userTimers.delete(id);
  }
}
```

Resource cleanup should be part of the application's lifecycle management.

# 🗁 Understanding Closures and Memory Retention

Closures allow functions to access variables from their surrounding lexical environment.

However, closures can also retain references to objects.

Example:

```javascript
function createHandler() {
  const largeData = new Array(1_000_000).fill("data");

  return function handler() {
    console.log(largeData.length);
  };
}

const handler = createHandler();
```

The returned function references `largeData`.

Therefore, the array remains reachable while the handler retains that reference.

A closure is not automatically a memory leak.

It becomes a problem when a long-lived closure retains data that should no longer be needed.

# 🗁 Understanding WeakMap

`WeakMap` stores key-value associations using weak references to its object keys.

If an object used as a key becomes otherwise unreachable, its entry can become eligible for removal.

Example:

```javascript
const metadata = new WeakMap();

let user = {
  id: 101,
};

metadata.set(user, {
  lastAccessed: Date.now(),
});

console.log(metadata.get(user));

user = null;
```

When the user object becomes unreachable, its associated entry can be garbage-collected.

Important characteristics:

* Keys must be objects or non-registered symbols where supported.
* WeakMap is not iterable.
* It does not expose a `size` property.
* It is useful for associating metadata with object lifetimes.

WeakMap does not automatically solve every memory leak. Values and other references must still be considered.

# 🗁 Understanding WeakSet

`WeakSet` stores objects using weak references.

Example:

```javascript
const processedObjects = new WeakSet();

const user = {
  id: 101,
};

processedObjects.add(user);

console.log(processedObjects.has(user));
```

WeakSet is useful when tracking whether an object has been processed without extending its lifetime solely because of the tracking collection.

Like WeakMap, it is not iterable and does not expose a size property.

# 🗁 Understanding Cache Memory Management

Caching can improve performance, but an unbounded cache can cause memory problems.

Example of a problematic cache:

```javascript
const cache = new Map();

function setCache(key, value) {
  cache.set(key, value);
}
```

If entries are never removed, the cache may grow indefinitely.

A basic size-limited cache:

```javascript
class LimitedCache {
  constructor(maxSize) {
    this.maxSize = maxSize;
    this.cache = new Map();
  }

  set(key, value) {
    if (
      !this.cache.has(key) &&
      this.cache.size >= this.maxSize
    ) {
      const oldestKey = this.cache.keys().next().value;

      this.cache.delete(oldestKey);
    }

    this.cache.set(key, value);
  }

  get(key) {
    return this.cache.get(key);
  }

  delete(key) {
    return this.cache.delete(key);
  }

  get size() {
    return this.cache.size;
  }
}

const cache = new LimitedCache(1000);
```

This example removes the oldest inserted key when the cache reaches its limit.

It demonstrates a basic FIFO-style eviction strategy, not a complete LRU implementation.

Production caches should also consider expiration, entry size, invalidation, and concurrency.

# 🗁 Understanding Heap Snapshots

A heap snapshot captures information about objects currently present in the V8 heap.

It helps investigate:

* Memory leaks.
* Unexpected object retention.
* Large object allocations.
* Retained object references.
* Unexpected heap growth.

Node.js provides the `node:v8` module for writing heap snapshots.

Example:

```javascript
import v8 from "node:v8";

const filename = v8.writeHeapSnapshot();

console.log(`Heap snapshot written: ${filename}`);
```

The snapshot can be opened in Chrome DevTools.

Typical investigation workflow:

```text
Start Application
      |
      v
Capture Heap Snapshot
      |
      v
Generate Workload
      |
      v
Capture Another Snapshot
      |
      v
Compare Snapshots
      |
      v
Find Growing Objects
      |
      v
Inspect Retaining References
```

Heap snapshots can consume substantial memory and CPU resources.

Capture them carefully, especially in production environments.

# 🗁 Understanding Heap Snapshots with the Inspector

Node.js can expose its debugging inspector.

Example:

```bash
node --inspect app.js
```

The inspector can be accessed through Chrome DevTools.

For local debugging, you can also use:

```bash
node --inspect-brk app.js
```

This starts the application with execution paused until a debugger attaches.

Within DevTools, the Memory panel provides tools such as:

* Heap snapshots.
* Allocation instrumentation.
* Allocation sampling.
* Comparison of snapshots.
* Object-retention inspection.

The inspector should be protected from unauthorized access because it provides powerful debugging capabilities.

# 🗁 Understanding Allocation Profiling

Allocation profiling helps identify where memory is being allocated.

It can reveal functions that create large amounts of temporary or long-lived data.

For example:

```javascript
function createRecords(count) {
  return Array.from(
    { length: count },
    (_, index) => ({
      id: index,
      value: `Record ${index}`,
    })
  );
}
```

Profiling this function can help determine whether object creation contributes significantly to memory pressure.

Allocation profiling is especially useful when:

* Heap usage grows unexpectedly.
* Garbage collection runs frequently.
* Large temporary objects are created.
* A specific request causes a memory spike.

# 🗁 Understanding Heap Limits

V8 limits the amount of memory available to the JavaScript heap.

The effective limit depends on the Node.js version, platform, runtime configuration, and available system resources.

You can inspect V8 heap statistics:

```javascript
import v8 from "node:v8";

console.log(v8.getHeapStatistics());
```

The returned statistics include values such as:

* `total_heap_size`
* `used_heap_size`
* `heap_size_limit`
* `total_available_size`

Convert the heap size limit to megabytes:

```javascript
import v8 from "node:v8";

const stats = v8.getHeapStatistics();

const heapLimitMB =
  stats.heap_size_limit / 1024 / 1024;

console.log({
  heapLimitMB: heapLimitMB.toFixed(2),
});
```

# 🗁 Increasing the V8 Heap Limit

Node.js allows configuration of the V8 maximum old-space size through a command-line option.

Example:

```bash
node --max-old-space-size=4096 app.js
```

This configures the maximum old-space size to approximately 4 GB.

It can be useful when an application legitimately requires a larger JavaScript heap.

However, increasing the heap limit does not fix memory leaks.

A larger heap can delay memory exhaustion while allowing the underlying problem to continue.

The configured heap limit should also fit within the available system or container memory, leaving room for native allocations and other process memory.

# 🗁 Understanding Out-of-Memory Errors

A Node.js process can terminate when it cannot allocate the required memory.

A typical failure may include an error similar to:

```text
FATAL ERROR: Reached heap limit
Allocation failed - JavaScript heap out of memory
```

Common causes include:

* Memory leaks.
* Extremely large data structures.
* Excessive concurrent requests.
* Unbounded caching.
* Large file processing without streaming.
* Excessive object allocation.
* Insufficient heap capacity.

An out-of-memory failure should be investigated using memory metrics, heap snapshots, allocation profiling, and workload analysis.

# 🗁 Processing Large Data Without Excessive Memory Usage

Loading an entire large file into memory can create unnecessary memory pressure.

Example:

```javascript
import { readFile } from "node:fs/promises";

const data = await readFile("./large-file.txt", "utf8");

console.log(data.length);
```

For sufficiently large files, this approach may consume substantial memory.

A streaming alternative:

```javascript
import { createReadStream } from "node:fs";

const stream = createReadStream("./large-file.txt", {
  encoding: "utf8",
});

for await (const chunk of stream) {
  console.log(chunk.length);
}
```

This processes data incrementally rather than loading the entire file into memory at once.

Streams are useful for:

* Large file uploads.
* Large file downloads.
* CSV processing.
* Log processing.
* Data transformation.
* Network communication.

# 🗁 Understanding Memory Monitoring

Memory monitoring helps identify abnormal memory growth.

Example:

```javascript
function monitorMemory() {
  const memory = process.memoryUsage();

  console.log({
    rssMB: Math.round(memory.rss / 1024 / 1024),
    heapUsedMB: Math.round(
      memory.heapUsed / 1024 / 1024
    ),
    heapTotalMB: Math.round(
      memory.heapTotal / 1024 / 1024
    ),
    externalMB: Math.round(
      memory.external / 1024 / 1024
    ),
  });
}

setInterval(monitorMemory, 10000);
```

For production applications, memory metrics should be integrated into a monitoring system.

Important metrics include:

* RSS.
* Heap used.
* Heap total.
* Heap utilization.
* External memory.
* ArrayBuffer memory.
* Garbage collection activity.
* Container memory utilization.

A steadily increasing memory trend under a stable workload deserves investigation.

# 🗁 Understanding Memory Usage Patterns

Memory behavior should be observed over time rather than through a single measurement.

Common patterns include:

**Stable memory**

Memory usage fluctuates within a relatively consistent range.

**Temporary memory spike**

Memory increases during a large operation and later decreases.

**Progressive memory growth**

Memory steadily increases and does not return toward its previous baseline.

**High external memory**

Buffers or native allocations consume substantial memory.

**High garbage collection activity**

Frequent allocation and collection may indicate excessive temporary object creation.

A memory graph can help identify these patterns.

# 🗁 Understanding Node.js Memory Diagnostic Tools

Several tools can help investigate memory behavior.

| Tool | Purpose |
| --- | --- |
| `process.memoryUsage()` | Inspect process memory statistics |
| `v8.getHeapStatistics()` | Inspect V8 heap statistics |
| `v8.writeHeapSnapshot()` | Capture heap object information |
| Chrome DevTools | Inspect heap snapshots and allocations |
| Node.js Inspector | Debug application execution and memory |
| `--max-old-space-size` | Configure V8 old-space memory limit |
| `--expose-gc` | Expose garbage collection for controlled diagnostics |
| Clinic.js | Profile Node.js application behavior |
| `process.report` | Generate diagnostic reports |

Example diagnostic report:

```javascript
import process from "node:process";

const filename = process.report.writeReport();

console.log(`Diagnostic report: ${filename}`);
```

Diagnostic reports can include information about the process, runtime, JavaScript stack, and system environment.

Treat generated reports as sensitive diagnostic artifacts because they may contain application and environment details.

# 🗁 Understanding Manual Garbage Collection

Node.js normally manages garbage collection automatically.

For controlled local experiments, Node.js can expose a garbage collection function using:

```bash
node --expose-gc app.js
```

Example:

```javascript
if (globalThis.gc) {
  globalThis.gc();
}
```

Manual garbage collection is useful for certain experiments and diagnostic scenarios.

It is generally not recommended as a normal application memory-management strategy.

Calling garbage collection does not fix retained references or memory leaks.

# 🗁 Best Practices for Memory Management

* Avoid retaining unnecessary references.
* Keep caches bounded.
* Remove unused event listeners.
* Clear timers when they are no longer needed.
* Release subscriptions and connections appropriately.
* Use streams for large data processing.
* Avoid unnecessary large object allocations.
* Monitor RSS and heap usage separately.
* Investigate external memory growth.
* Use heap snapshots to identify retained objects.
* Use allocation profiling to locate expensive allocation paths.
* Configure heap limits according to available resources.
* Avoid treating a larger heap as a memory-leak solution.
* Test applications under realistic workloads.
* Monitor memory trends over time.
* Include memory behavior in production observability.

# 🗁 Practical Exercises

* Create a Node.js application that reports memory usage every five seconds.
* Compare `rss`, `heapUsed`, `external`, and `arrayBuffers`.
* Allocate a large JavaScript array and observe heap usage.
* Allocate a large Buffer and observe external memory.
* Create a deliberate memory leak using a global array.
* Fix the leak by removing unnecessary references.
* Create an event-listener leak and implement listener cleanup.
* Create a timer-related leak and implement timer cleanup.
* Implement a size-limited cache.
* Compare whole-file reading with stream-based processing.
* Generate a heap snapshot.
* Open the snapshot in Chrome DevTools.
* Compare two snapshots after generating application traffic.
* Identify objects retained by unexpected references.
* Inspect V8 heap statistics.
* Run an application with a custom heap limit.
* Observe how memory usage behaves under concurrent requests.
* Simulate memory pressure inside a Docker container.
* Build a memory monitoring endpoint for local development.

# 🗁 Key Takeaways

* Node.js memory management is primarily handled by V8 and the runtime.
* The JavaScript heap is only one part of process memory.
* RSS includes heap, native allocations, and other resident memory.
* Buffers and ArrayBuffers can consume significant external memory.
* Garbage collection reclaims objects that are no longer reachable.
* Generational garbage collection separates short-lived and long-lived objects.
* Memory leaks occur when unnecessary references keep objects reachable.
* Event listeners, timers, closures, and unbounded caches can retain memory.
* WeakMap and WeakSet provide weak-reference-based object associations.
* Heap snapshots help identify retained objects and memory leaks.
* Allocation profiling helps locate expensive allocation paths.
* Large data processing should often use streams.
* Increasing the V8 heap limit does not fix memory leaks.
* Production applications should monitor both heap usage and total process memory.
