# Memory Debugging

Memory debugging is the process of identifying, analyzing, and resolving problems related to how an application allocates, retains, accesses, and releases memory.

Memory issues can cause:

* Increasing memory consumption over time.
* Slow application response.
* Browser tab crashes.
* Node.js process crashes.
* Garbage collection pauses.
* Container memory limit violations.
* Out-of-memory errors.

Memory debugging is especially important for long-running applications, backend services, browser applications, and systems that process large datasets.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand application memory and garbage collection.
* Distinguish memory leaks from legitimate memory usage.
* Identify common memory-related problems.
* Analyze heap snapshots and memory profiles.
* Debug memory problems in browsers and Node.js.
* Apply practical techniques to reduce unnecessary memory retention.

# 🗁 Understanding Application Memory

Applications use several memory regions and resources while executing.

### 🖆 Stack Memory

The stack stores execution-related information, including:

* Function call frames.
* Local primitive values in applicable runtime representations.
* References to objects.
* Return addresses and execution context information.

Stack memory is generally managed automatically as functions enter and leave the call stack.

Example:

```javascript
function calculateTotal(price, quantity) {
  const total = price * quantity;
  return total;
}

calculateTotal(100, 5);
```

Each function invocation uses execution stack space.

Deep or infinite recursion can cause stack overflow errors.

```javascript
function recursiveFunction() {
  recursiveFunction();
}

recursiveFunction();
```

### 🖆 Heap Memory

The heap stores dynamically allocated objects and data structures.

Examples include:

* Objects.
* Arrays.
* Functions and closures.
* Maps and Sets.
* Large application data structures.
* Many other runtime-managed values.

```javascript
const user = {
  id: 1,
  name: "Alice",
  preferences: {
    theme: "dark"
  }
};

const users = [user];
```

The JavaScript runtime manages heap allocation and garbage collection.

### 🖆 Native and External Memory

Not all application memory is represented by ordinary JavaScript heap objects.

External memory may include:

* Node.js Buffer allocations.
* ArrayBuffer backing stores.
* Native library allocations.
* Image and media resources.
* Browser-managed resources.
* WebAssembly memory.

An application can have a relatively stable JavaScript heap while its total process memory continues to grow.

### 🖆 Process Memory Overview

```mermaid
flowchart TD
    A[Application Process] --> B[Stack]
    A --> C[JavaScript Heap]
    A --> D[Native and External Memory]
    A --> E[Runtime and Code Memory]
    C --> F[Objects and Arrays]
    C --> G[Functions and Closures]
    D --> H[Buffers and ArrayBuffers]
    D --> I[Native Resources]
```

# 🗁 JavaScript Memory Management

JavaScript runtimes generally manage memory automatically.

The developer allocates objects and maintains references to them. The garbage collector identifies objects that are no longer reachable and reclaims eligible memory.

### 🖆 Memory Allocation

Objects and arrays are commonly allocated dynamically.

```javascript
const user = {
  name: "Alice",
  role: "Developer"
};

const products = [
  { id: 1, name: "Laptop" },
  { id: 2, name: "Keyboard" }
];
```

As an application executes, it may allocate additional objects.

```javascript
function createUsers() {
  return Array.from({ length: 1000 }, (_, index) => ({
    id: index,
    name: `User ${index}`
  }));
}

const users = createUsers();
```

Allocation itself is not a problem. The important question is whether allocated objects remain necessary.

### 🖆 Garbage Collection

Garbage collection (GC) identifies objects that can no longer be reached through live references.

A simplified garbage collection process:

```mermaid
flowchart TD
    A[Garbage Collection Starts] --> B[Identify GC Roots]
    B --> C[Traverse References]
    C --> D[Mark Reachable Objects]
    D --> E[Identify Unreachable Objects]
    E --> F[Reclaim Eligible Memory]
    F --> G[Application Continues]
```

Modern JavaScript engines use sophisticated garbage collection strategies, including generational collection and incremental or concurrent techniques.

Actual behavior depends on the runtime and memory pressure.

### 🖆 Reachability

An object is generally eligible for garbage collection when it is no longer reachable from active references or garbage collection roots.

Consider:

```javascript
let user = {
  name: "Alice"
};

user = null;
```

After the reference is removed, the object may become eligible for garbage collection if no other references exist.

However, removing one variable does not guarantee that an object can be collected.

```javascript
let user = {
  name: "Alice"
};

const cachedUser = user;

user = null;

console.log(cachedUser.name);
```

The object remains reachable through `cachedUser`.

### 🖆 Garbage Collection Roots

Common garbage collection roots include:

* Active execution contexts.
* Global variables and global objects.
* Active closures.
* Runtime-managed references.
* References maintained by native integrations.

Objects reachable from these roots remain live.

### 🖆 Garbage Collection Limitations

Garbage collection does not automatically solve every memory problem.

For example:

```javascript
const cache = [];

function addRecord(record) {
  cache.push(record);
}
```

The objects stored in `cache` remain reachable. The garbage collector cannot reclaim them while the application continues retaining those references.

This is a common source of memory leaks.

# 🗁 Memory Problems and Their Differences

Different memory problems can produce similar symptoms. Understanding the distinction helps identify the correct solution.

### 🖆 Memory Leak

A memory leak occurs when an application retains memory that it no longer needs.

```javascript
const requests = [];

function handleRequest(request) {
  requests.push(request);
}
```

If every request is stored permanently, memory consumption can grow indefinitely.

### 🖆 High Memory Usage

High memory usage is not necessarily a leak.

An application may legitimately need significant memory to:

* Process large files.
* Generate reports.
* Cache frequently accessed data.
* Handle concurrent requests.
* Work with large datasets.

The key question is whether memory usage is expected and bounded.

### 🖆 Memory Pressure

Memory pressure occurs when the application or operating system has insufficient available memory for current demands.

Possible consequences include:

* More frequent garbage collection.
* Reduced application performance.
* Operating system memory reclamation.
* Process termination.
* Container eviction or out-of-memory termination.

### 🖆 Out-of-Memory Error

An out-of-memory (OOM) condition occurs when the runtime or operating system cannot provide the required memory.

Node.js may report an error similar to:

```text
FATAL ERROR: Reached heap limit
Allocation failed - JavaScript heap out of memory
```

Increasing a memory limit may provide temporary capacity, but it does not resolve an underlying memory leak.

### 🖆 Comparison

| Problem | Meaning | Typical symptom |
|---|---|---|
| Memory leak | Unnecessary memory remains retained | Memory grows over time |
| High memory usage | Large but potentially legitimate allocation | Consistently high memory |
| Memory pressure | Available memory becomes insufficient | GC activity and slowdowns |
| Out of memory | Required allocation cannot be satisfied | Process failure or crash |

# 🗁 Common Causes of Memory Leaks

### 🖆 Global References

Global references can keep objects alive for the lifetime of an application.

Problem:

```javascript
window.cachedUsers = [];

function loadUsers(users) {
  window.cachedUsers.push(...users);
}
```

If the application continually appends data without removing old records, memory consumption increases.

Improved approach:

```javascript
const userCache = new Map();

function cacheUsers(users) {
  userCache.clear();

  for (const user of users) {
    userCache.set(user.id, user);
  }
}
```

The cache now has an explicit replacement policy. A bounded cache may be more appropriate when old entries are still needed.

### 🖆 Unremoved Event Listeners

Event listeners can retain references to objects and closures.

Problem:

```javascript
function initialize() {
  const user = {
    name: "Alice"
  };

  window.addEventListener("resize", () => {
    console.log(user.name);
  });
}

initialize();
```

The listener remains registered even after `initialize()` returns.

Improved approach:

```javascript
function initialize() {
  const user = {
    name: "Alice"
  };

  function handleResize() {
    console.log(user.name);
  }

  window.addEventListener("resize", handleResize);

  return function cleanup() {
    window.removeEventListener("resize", handleResize);
  };
}

const cleanup = initialize();

// Call when the listener is no longer needed.
cleanup();
```

### 🖆 Unreleased Timers

Timers can retain callback functions and referenced objects.

Problem:

```javascript
function startPolling() {
  const data = {
    status: "active"
  };

  setInterval(() => {
    console.log(data.status);
  }, 1000);
}

startPolling();
```

The interval continues indefinitely.

Improved approach:

```javascript
function startPolling() {
  const data = {
    status: "active"
  };

  const intervalId = setInterval(() => {
    console.log(data.status);
  }, 1000);

  return () => {
    clearInterval(intervalId);
  };
}

const stopPolling = startPolling();

// Stop when no longer required.
stopPolling();
```

### 🖆 Closures Retaining Large Objects

Closures can retain variables from their surrounding lexical environment.

Problem:

```javascript
function createHandler() {
  const largeData = new Array(1_000_000).fill("data");

  return function handleEvent() {
    console.log(largeData.length);
  };
}

const handler = createHandler();
```

The returned function references `largeData`, so the array remains reachable.

Improved approach:

```javascript
function createHandler() {
  const largeData = new Array(1_000_000).fill("data");
  const length = largeData.length;

  return function handleEvent() {
    console.log(length);
  };
}
```

This example allows the large array to become eligible for collection after the function returns, assuming no other references exist.

### 🖆 Unbounded Caches

Caches improve performance but can create memory problems when they grow without limits.

Problem:

```javascript
const cache = new Map();

function getCachedValue(key, value) {
  cache.set(key, value);
  return cache.get(key);
}
```

Improved approach using a bounded cache:

```javascript
class BoundedCache {
  constructor(maxSize = 100) {
    this.maxSize = maxSize;
    this.cache = new Map();
  }

  set(key, value) {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    }

    this.cache.set(key, value);

    if (this.cache.size > this.maxSize) {
      const oldestKey = this.cache.keys().next().value;
      this.cache.delete(oldestKey);
    }
  }

  get(key) {
    if (!this.cache.has(key)) {
      return undefined;
    }

    const value = this.cache.get(key);

    // Refresh insertion order for an LRU-style policy.
    this.cache.delete(key);
    this.cache.set(key, value);

    return value;
  }
}

const cache = new BoundedCache(100);

cache.set("user:1", { name: "Alice" });
```

This cache uses a simple least-recently-used eviction strategy. Production caches may also require TTL expiration, size limits, and concurrency controls.

### 🖆 Detached DOM Elements

A detached DOM element is removed from the document but remains referenced by JavaScript.

Problem:

```javascript
const element = document.createElement("div");

document.body.appendChild(element);

const reference = element;

element.remove();

// The element can remain in memory through reference.
console.log(reference);
```

Improved approach:

```javascript
let element = document.createElement("div");

document.body.appendChild(element);

element.remove();
element = null;
```

Removing the element from the DOM is not sufficient if other references still retain it.

### 🖆 Subscriptions and Observers

Unreleased subscriptions can retain callbacks and associated application state.

Examples include:

* WebSocket event handlers.
* EventEmitter listeners.
* MutationObserver instances.
* ResizeObserver instances.
* RxJS subscriptions.
* Framework-specific subscriptions.

Example:

```javascript
const observer = new ResizeObserver((entries) => {
  console.log(entries.length);
});

observer.observe(document.querySelector("#container"));
```

Cleanup:

```javascript
observer.disconnect();
```

For subscriptions:

```javascript
const subscription = source.subscribe((value) => {
  console.log(value);
});

// When the consumer is destroyed:
subscription.unsubscribe();
```

# 🗁 Weak References and Weak Collections

Weak references allow references to objects without necessarily keeping those objects alive.

### 🖆 WeakMap

A WeakMap stores key-value associations where keys must be objects and are weakly referenced.

```javascript
const metadata = new WeakMap();

let user = {
  name: "Alice"
};

metadata.set(user, {
  lastLogin: new Date()
});

console.log(metadata.get(user));

user = null;
```

When the key object becomes otherwise unreachable, its WeakMap entry can become eligible for collection.

WeakMaps are useful for associating metadata with object lifecycles.

### 🖆 WeakSet

A WeakSet stores weakly referenced object values.

```javascript
const processedObjects = new WeakSet();

const request = {
  id: 101
};

processedObjects.add(request);

console.log(processedObjects.has(request));
```

WeakSets are useful for tracking object identity without creating a strong reference through the collection.

### 🖆 WeakRef

A WeakRef provides access to an object without keeping it strongly reachable through that reference.

```javascript
let user = {
  name: "Alice"
};

const weakUser = new WeakRef(user);

console.log(weakUser.deref()?.name);
```

The object may disappear between operations if it becomes unreachable elsewhere.

### 🖆 FinalizationRegistry

FinalizationRegistry allows registering a callback that may execute after an object is garbage-collected.

```javascript
const registry = new FinalizationRegistry((value) => {
  console.log(`Object collected: ${value}`);
});

let resource = {
  id: 1
};

registry.register(resource, "resource-1");

resource = null;
```

Finalization callbacks are nondeterministic and may not run before process termination.

Do not use them as the primary mechanism for releasing critical resources such as file handles, sockets, or database connections. Prefer explicit cleanup methods.

# 🗁 Browser Memory Debugging

Browser applications can accumulate memory through DOM nodes, event listeners, timers, closures, cached responses, and application state.

Chrome DevTools provides several tools for analyzing memory usage.

### 🖆 Chrome DevTools Memory Panel

The Memory panel provides different profiling techniques.

Common options include:

| Tool | Purpose |
|---|---|
| Heap snapshot | Inspect objects retained in the JavaScript heap |
| Allocation instrumentation on timeline | Track allocations over time and identify retained objects |
| Allocation sampling | Identify functions responsible for allocations |
| Detached elements | Investigate DOM elements detached from the document |

### 🖆 Taking a Heap Snapshot

A heap snapshot captures the current JavaScript heap state.

Workflow:

1. Open the application in Chrome.
2. Open Chrome DevTools.
3. Select the Memory panel.
4. Choose Heap snapshot.
5. Capture a baseline snapshot.
6. Perform the operation suspected of causing a leak.
7. Capture another snapshot.
8. Compare the snapshots.

Look for objects that continue accumulating after repeated operations.

### 🖆 Understanding Heap Snapshot Metrics

Important concepts:

**Shallow size**

The memory directly occupied by an object itself.

**Retained size**

The amount of memory that would become reclaimable if the object and objects exclusively retained through it were released.

**Retaining path**

The reference chain that keeps an object reachable.

**Dominator**

An object that dominates another object when every path from the garbage collection roots to that object passes through the dominator.

A retaining path can help identify the variable, closure, listener, or cache responsible for keeping an object alive.

### 🖆 Comparing Heap Snapshots

Suppose a page displays user records.

You capture a snapshot, navigate through several pages, return to the original page, and capture another snapshot.

If the number of retained component instances or detached DOM nodes continues increasing, inspect their retaining paths.

A useful investigation sequence:

```mermaid
flowchart TD
    A[Open Memory Panel] --> B[Capture Baseline Snapshot]
    B --> C[Perform Suspected Operation]
    C --> D[Repeat Operation]
    D --> E[Capture Second Snapshot]
    E --> F[Compare Snapshots]
    F --> G[Inspect Retained Objects]
    G --> H[Find Retaining Path]
    H --> I[Fix Reference Lifecycle]
    I --> J[Repeat Test]
```

### 🖆 Detecting Detached DOM Elements

Detached DOM elements can remain in memory when JavaScript retains references to them.

Investigate:

* Detached DOM trees.
* Component instances that are no longer rendered.
* Event listeners registered on removed elements.
* Closures referencing removed DOM nodes.
* Framework lifecycle cleanup.

Chrome DevTools heap snapshots can expose detached elements and their retaining paths.

# 🗁 Node.js Memory Debugging

Node.js applications use V8-managed JavaScript heap memory alongside native and external memory.

Monitoring only the JavaScript heap is insufficient for understanding total process memory.

### 🖆 process.memoryUsage()

Node.js provides `process.memoryUsage()` to inspect process memory statistics.

```javascript
const memory = process.memoryUsage();

console.log({
  rss: memory.rss,
  heapTotal: memory.heapTotal,
  heapUsed: memory.heapUsed,
  external: memory.external,
  arrayBuffers: memory.arrayBuffers
});
```

Important metrics:

| Metric | Meaning |
|---|---|
| `rss` | Resident Set Size: physical memory currently mapped into the process |
| `heapTotal` | Total JavaScript heap memory allocated by V8 |
| `heapUsed` | JavaScript heap memory currently used |
| `external` | Memory associated with C++ objects bound to JavaScript objects |
| `arrayBuffers` | Memory used by ArrayBuffer and SharedArrayBuffer allocations, including Node.js Buffer backing stores |

These values are reported in bytes.

Convert them into megabytes:

```javascript
function getMemoryUsage() {
  const memory = process.memoryUsage();

  return Object.fromEntries(
    Object.entries(memory).map(([key, value]) => [
      key,
      `${(value / 1024 / 1024).toFixed(2)} MB`
    ])
  );
}

console.table(getMemoryUsage());
```

### 🖆 Monitoring Memory Over Time

```javascript
setInterval(() => {
  const {
    rss,
    heapUsed,
    external,
    arrayBuffers
  } = process.memoryUsage();

  console.log({
    rssMB: (rss / 1024 / 1024).toFixed(2),
    heapUsedMB: (heapUsed / 1024 / 1024).toFixed(2),
    externalMB: (external / 1024 / 1024).toFixed(2),
    arrayBuffersMB: (arrayBuffers / 1024 / 1024).toFixed(2)
  });
}, 5000);
```

This is useful during controlled investigations. In production, use structured metrics and avoid excessive logging.

### 🖆 V8 Heap Statistics

The `v8` module exposes additional runtime statistics.

```javascript
const v8 = require("node:v8");

console.log(v8.getHeapStatistics());
```

This provides information such as:

* Total heap size.
* Used heap size.
* Heap size limit.
* Available heap size.
* Heap utilization information.

Example:

```javascript
const v8 = require("node:v8");

const stats = v8.getHeapStatistics();

console.log({
  usedHeapMB: (
    stats.used_heap_size / 1024 / 1024
  ).toFixed(2),

  heapLimitMB: (
    stats.heap_size_limit / 1024 / 1024
  ).toFixed(2)
});
```

### 🖆 Inspecting Node.js with Chrome DevTools

Start Node.js with the inspector enabled:

```bash
node --inspect app.js
```

For debugging from a local development environment, you can also use:

```bash
node --inspect-brk app.js
```

The `--inspect-brk` option pauses execution until a debugger attaches.

Open Chrome and navigate to:

```text
chrome://inspect
```

You can then inspect the Node.js process using DevTools.

Do not expose the Node.js inspector endpoint to untrusted networks. It provides powerful debugging access to the process.

### 🖆 Generating Heap Snapshots

Heap snapshots help identify retained JavaScript objects.

You can generate them through the DevTools Memory panel or programmatically:

```javascript
const v8 = require("node:v8");

const snapshotPath = v8.writeHeapSnapshot();

console.log("Heap snapshot:", snapshotPath);
```

You can also use the Node.js heap snapshot signal option where supported:

```bash
node --heapsnapshot-signal=SIGUSR2 app.js
```

Sending the configured signal requests a heap snapshot.

Heap snapshots can be large, consume substantial resources, and temporarily affect application responsiveness. Capture them in controlled conditions whenever possible.

# 🗁 Debugging Buffer and External Memory

Node.js applications frequently process files, network packets, images, and binary data.

These operations may allocate memory outside the ordinary V8 JavaScript heap.

### 🖆 Buffer Allocation

```javascript
const buffer = Buffer.alloc(10 * 1024 * 1024);

console.log(buffer.length);
console.log(process.memoryUsage());
```

The Buffer's backing memory contributes to external memory and array buffer statistics.

### 🖆 Unnecessary Buffer Retention

Problem:

```javascript
const uploads = [];

function storeUpload(data) {
  uploads.push(Buffer.from(data));
}
```

If uploads are never removed, memory consumption can grow.

Improved approach:

```javascript
class UploadStore {
  constructor(maxItems = 10) {
    this.maxItems = maxItems;
    this.uploads = [];
  }

  store(data) {
    this.uploads.push(Buffer.from(data));

    if (this.uploads.length > this.maxItems) {
      this.uploads.shift();
    }
  }
}

const uploads = new UploadStore(10);
```

For large files, consider streaming data rather than retaining entire files in memory.

### 🖆 Streaming Instead of Buffering

Problematic approach:

```javascript
const fs = require("node:fs");

const content = fs.readFileSync("large-file.txt");

processData(content);
```

The entire file is loaded into memory.

Streaming approach:

```javascript
const fs = require("node:fs");

const stream = fs.createReadStream("large-file.txt");

stream.on("data", (chunk) => {
  processData(chunk);
});

stream.on("error", (error) => {
  console.error("File processing failed:", error);
});
```

For production pipelines, also consider stream backpressure, error propagation, and proper stream lifecycle management.

# 🗁 Memory Profiling Workflow

A repeatable process makes memory debugging more reliable.

### 🖆 Reproduce the Problem

Identify the operation associated with increasing memory usage.

Examples:

* Loading a dashboard repeatedly.
* Navigating between application routes.
* Processing uploaded files.
* Running scheduled background jobs.
* Handling repeated API requests.

Create a consistent reproduction scenario.

### 🖆 Establish a Baseline

Measure memory before the suspected operation.

Record:

* RSS.
* Heap usage.
* External memory.
* Allocation volume.
* Number of active listeners.
* Number of active timers.
* Number of retained application objects.

### 🖆 Repeat the Suspected Operation

Run the same operation several times.

Observe whether memory usage:

* Returns to approximately the previous baseline.
* Increases temporarily and then stabilizes.
* Continues increasing with each repetition.

Do not assume that memory must immediately return to the original RSS value. Runtimes may retain allocated memory for reuse.

### 🖆 Compare Snapshots

Capture memory snapshots before and after repeated operations.

Investigate:

* Increasing object counts.
* Unexpected retained objects.
* Detached DOM elements.
* Large arrays and Maps.
* Closures and event listeners.
* Unexpected cache growth.

### 🖆 Inspect Retaining Paths

Find the reference chain that keeps the object alive.

For example:

```text
GC Root
  └── Global Object
       └── Application Cache
            └── User Records
                 └── Large Object
```

This suggests that the application cache retains the large object.

### 🖆 Fix and Validate

Apply the appropriate lifecycle or allocation fix.

Then repeat the same workload and compare results.

A successful fix should demonstrate:

* Stable memory behavior.
* Expected object counts.
* Correct resource cleanup.
* No regression in application behavior.

# 🗁 Memory Debugging in Single-Page Applications

Single-page applications often reuse the same browser process for long periods.

Components may be mounted and unmounted repeatedly while global application state remains active.

### 🖆 Common SPA Memory Problems

* Event listeners not removed during component destruction.
* Timers continuing after route navigation.
* Subscriptions remaining active.
* Large component state retained by global stores.
* Cached API responses without eviction.
* Detached DOM nodes referenced by closures.
* Unreleased observers and media resources.

### 🖆 Component Lifecycle Cleanup

Example using React:

```jsx
import { useEffect } from "react";

function WindowWidthTracker() {
  useEffect(() => {
    function handleResize() {
      console.log(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return <div>Resize tracker</div>;
}
```

The cleanup function runs when the component is removed.

Example using an AbortController:

```javascript
async function loadUsers() {
  const controller = new AbortController();

  const response = await fetch("/api/users", {
    signal: controller.signal
  });

  const users = await response.json();

  return {
    users,
    cancel: () => controller.abort()
  };
}
```

The consumer must call `cancel()` when the request should no longer continue. Production code should also handle abort errors and define the appropriate request lifecycle.

# 🗁 Memory Optimization Techniques

### 🖆 Release Unnecessary References

Remove references to objects when their lifecycle ends.

```javascript
let largeData = loadLargeData();

processData(largeData);

largeData = null;
```

This only helps when no other references retain the data.

### 🖆 Bound Collections

Set explicit limits for:

* In-memory caches.
* Queues.
* Request history.
* Log buffers.
* Temporary collections.
* Session data.

A collection should have a documented retention policy.

### 🖆 Prefer Streaming

Use streams for large files and datasets rather than loading everything into memory.

### 🖆 Avoid Unnecessary Object Creation

Reduce repeated temporary allocations in performance-sensitive paths when profiling demonstrates that allocation pressure is a problem.

### 🖆 Clean Up External Resources

Explicitly release resources such as:

* Event listeners.
* Timers.
* Observers.
* Subscriptions.
* File handles.
* Database connections.
* WebSocket connections.

### 🖆 Apply Backpressure

When consuming streams or asynchronous queues, prevent producers from creating unlimited pending work.

### 🖆 Configure Memory Limits Carefully

Node.js supports the `--max-old-space-size` option:

```bash
node --max-old-space-size=4096 app.js
```

This configures the V8 old-generation heap limit in megabytes.

Increasing the limit can help an application with legitimate memory requirements, but it should not be used as a substitute for identifying leaks.

Also account for RSS, native memory, container limits, and operating system constraints.

# 🗁 Production Memory Debugging

Production memory problems require careful monitoring because profiling itself can affect application performance.

### 🖆 Useful Production Metrics

Monitor:

* RSS over time.
* Heap used and heap total.
* Heap utilization.
* External memory.
* ArrayBuffer memory.
* Garbage collection frequency and duration.
* Request volume and concurrency.
* Container memory utilization.
* Restart and OOM events.

### 🖆 Memory Trend Analysis

A single memory measurement is rarely sufficient.

Consider a service that processes requests continuously.

```mermaid
flowchart TD
    A[Production Monitoring] --> B[Collect Memory Metrics]
    B --> C[Correlate with Traffic]
    C --> D{Memory Stabilizes?}
    D -->|Yes| E[Continue Monitoring]
    D -->|No| F[Investigate Growth]
    F --> G[Capture Diagnostics]
    G --> H[Identify Retained Resources]
    H --> I[Deploy Fix]
    I --> J[Validate Memory Trend]
```

### 🖆 Container Memory

Container memory limits apply to the process's overall memory consumption, not only the JavaScript heap.

A Node.js process can exceed a container limit even when `heapUsed` appears reasonable.

Monitor both application-level metrics and container-level memory statistics.

### 🖆 Safe Diagnostic Practices

* Prefer staging reproduction when possible.
* Avoid collecting heap snapshots during peak traffic.
* Ensure sufficient disk space for snapshots.
* Protect snapshots because they may contain sensitive application data.
* Avoid exposing debugging endpoints publicly.
* Record memory metrics before and after deployments.
* Use controlled diagnostic workloads.

# 🗁 Practical Examples

### 🖆 Example: Identify an Unbounded Cache

Problem:

```javascript
const cache = new Map();

function getUser(id) {
  if (!cache.has(id)) {
    cache.set(id, loadUser(id));
  }

  return cache.get(id);
}
```

Investigation:

1. Monitor cache size.
2. Generate repeated requests with different IDs.
3. Observe memory growth.
4. Determine whether old records are still needed.
5. Introduce eviction or expiration.
6. Repeat the test.

Possible monitoring:

```javascript
console.log({
  cacheSize: cache.size,
  memory: process.memoryUsage()
});
```

### 🖆 Example: Detect Listener Accumulation

Problem:

```javascript
const EventEmitter = require("node:events");

const emitter = new EventEmitter();

function initialize() {
  emitter.on("update", () => {
    console.log("Updated");
  });
}

initialize();
initialize();
initialize();

console.log(emitter.listenerCount("update"));
```

Each initialization registers another listener.

Improved approach:

```javascript
function initialize() {
  function handleUpdate() {
    console.log("Updated");
  }

  emitter.on("update", handleUpdate);

  return () => {
    emitter.off("update", handleUpdate);
  };
}

const cleanup = initialize();

cleanup();
```

### 🖆 Example: Monitor Memory During Load Testing

```javascript
const interval = setInterval(() => {
  const memory = process.memoryUsage();

  console.log({
    rss: Math.round(memory.rss / 1024 / 1024),
    heapUsed: Math.round(memory.heapUsed / 1024 / 1024),
    external: Math.round(memory.external / 1024 / 1024)
  });
}, 2000);

// Stop monitoring when the test ends.
setTimeout(() => {
  clearInterval(interval);
}, 60_000);
```

Run a controlled load test and observe memory behavior after the workload stops.

### 🖆 Example: Build a Simple Memory Monitoring Utility

```javascript
const os = require("node:os");

function getMemoryReport() {
  const memory = process.memoryUsage();

  const toMB = (bytes) =>
    Number((bytes / 1024 / 1024).toFixed(2));

  return {
    process: {
      rss: toMB(memory.rss),
      heapTotal: toMB(memory.heapTotal),
      heapUsed: toMB(memory.heapUsed),
      external: toMB(memory.external),
      arrayBuffers: toMB(memory.arrayBuffers)
    },

    system: {
      totalMemory: toMB(os.totalmem()),
      freeMemory: toMB(os.freemem())
    }
  };
}

console.log(getMemoryReport());
```

This utility provides a basic overview of process and system memory.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Memory Leak

Create an application that stores objects in a global array.

Tasks:

* Add objects repeatedly.
* Monitor heap usage.
* Observe memory growth.
* Remove unnecessary references.
* Repeat the experiment.

### 🖆 Exercise: Fix an Event Listener Leak

Create a function that registers event listeners repeatedly.

Tasks:

* Register listeners.
* Inspect listener counts.
* Implement cleanup.
* Verify that listener counts return to the expected value.

### 🖆 Exercise: Analyze a Heap Snapshot

Create a browser page that retains DOM elements in a global collection.

Tasks:

* Capture a baseline heap snapshot.
* Create and remove several DOM elements.
* Capture another snapshot.
* Find detached elements.
* Inspect their retaining paths.
* Fix the reference lifecycle.

### 🖆 Exercise: Build a Bounded Cache

Implement a cache with:

* Maximum entry count.
* Least-recently-used eviction.
* Cache hit and miss statistics.
* Explicit clear operation.
* Memory monitoring.

### 🖆 Exercise: Investigate Node.js External Memory

Create several large Buffers.

Tasks:

* Monitor `heapUsed`.
* Monitor `external`.
* Monitor `arrayBuffers`.
* Release references.
* Compare memory behavior over time.

# 🗁 Memory Debugging Checklist

### 🖆 Investigation Checklist

* [ ] Reproduce the memory problem consistently.
* [ ] Record baseline memory usage.
* [ ] Identify the suspected operation.
* [ ] Monitor memory during repeated operations.
* [ ] Compare heap snapshots.
* [ ] Inspect retained objects.
* [ ] Follow retaining paths.
* [ ] Check event listeners and timers.
* [ ] Inspect caches and global references.
* [ ] Check detached DOM elements.
* [ ] Investigate native and external memory.
* [ ] Apply a targeted fix.
* [ ] Repeat the same workload.
* [ ] Verify that memory behavior stabilizes.

### 🖆 Prevention Checklist

* [ ] Bound in-memory collections.
* [ ] Define cache eviction policies.
* [ ] Remove unused event listeners.
* [ ] Clear unnecessary timers.
* [ ] Disconnect observers.
* [ ] Unsubscribe from event streams.
* [ ] Release large references.
* [ ] Use streaming for large datasets.
* [ ] Monitor process and container memory.
* [ ] Include memory monitoring in production observability.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between stack memory and heap memory?
2. How does garbage collection identify unreachable objects?
3. Why can an object remain in memory after a function returns?
4. What is the difference between a memory leak and high memory usage?
5. Why can global variables create memory leaks?
6. How can event listeners retain objects?
7. What is the purpose of a WeakMap?
8. What information does a heap snapshot provide?
9. What is the difference between shallow size and retained size?
10. What does `heapUsed` measure in Node.js?
11. Why should developers monitor `external` and `arrayBuffers`?
12. How can an unbounded cache affect memory usage?
13. Why is increasing `--max-old-space-size` not a complete solution to a memory leak?
14. What is a retaining path?
15. Why should production heap snapshots be captured carefully?

### 🖆 Answers

1. Stack memory supports execution contexts and call frames; heap memory stores dynamically allocated objects and related data.
2. The garbage collector starts from roots and identifies reachable objects.
3. References from closures, globals, listeners, or other objects may continue retaining it.
4. A leak is unnecessary retained memory; high memory usage can be legitimate and expected.
5. Global references can keep objects reachable for the lifetime of the application.
6. Listener callbacks can retain closures and objects through their captured references.
7. WeakMap associates object keys with values without strongly retaining those keys through the map.
8. A heap snapshot provides an object-level view of heap contents and references.
9. Shallow size measures an object's direct memory; retained size estimates memory that can be reclaimed when that object is released.
10. It measures memory currently used in the V8 JavaScript heap.
11. They help identify memory allocated outside the ordinary JavaScript heap.
12. It can retain an increasing number of objects and cause memory growth.
13. It increases available heap capacity but does not remove unnecessary references.
14. It is the chain of references keeping an object reachable.
15. Snapshots can consume significant memory, disk space, and processing time, and may contain sensitive data.

# 🗁 Key Takeaways

* Memory debugging is about understanding allocation, retention, and release.
* Garbage collection reclaims eligible unreachable objects, not objects that are still referenced.
* Memory leaks commonly originate from global references, closures, listeners, timers, subscriptions, detached DOM nodes, and unbounded caches.
* Heap snapshots and retaining paths are essential tools for investigating JavaScript object retention.
* Node.js memory analysis should include RSS, heap usage, external memory, and ArrayBuffer allocations.
* Streaming and bounded collections help control memory consumption.
* Explicit lifecycle cleanup prevents many common memory leaks.
* A reliable fix must be validated using the same workload that reproduced the original problem.
