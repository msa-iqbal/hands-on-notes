# Node.js Worker Threads

Worker threads allow Node.js applications to execute JavaScript in multiple threads within a single process.

They are particularly useful for CPU-intensive operations that would otherwise block the main JavaScript thread.

Node.js uses an event-driven, non-blocking architecture that works especially well for I/O-bound applications. However, CPU-intensive JavaScript can still block the event loop and delay other requests.

Worker threads provide a way to move expensive computations away from the main thread while keeping the application responsive.

Common use cases include:

* Image processing.
* Data transformation.
* Large mathematical calculations.
* Compression and decompression.
* CPU-intensive parsing.
* Cryptographic computations.
* Scientific calculations.
* Processing large datasets.

# 🗁 What Are Worker Threads?

A worker thread is an independent JavaScript execution thread created through the `node:worker_threads` module.

Each worker has its own JavaScript execution context and V8 isolate.

A worker can execute JavaScript independently of the main thread.

Example architecture:

```text
              Node.js Process
                    |
          +---------+---------+
          |                   |
          v                   v
      Main Thread         Worker Thread
          |                   |
          v                   v
      Event Loop          JavaScript
          |               Execution
          |                   |
          +--------+----------+
                   |
                   v
            Shared or Transferred
                 Data
```

The main thread can continue handling application operations while a worker performs a CPU-intensive task.

# 🗁 Why Worker Threads Are Needed

Consider a Node.js HTTP server that performs an expensive calculation for every request.

```javascript
import { createServer } from "node:http";

function calculate() {
  let total = 0;

  for (let i = 0; i < 1_000_000_000; i++) {
    total += i;
  }

  return total;
}

const server = createServer((request, response) => {
  const result = calculate();

  response.end(String(result));
});

server.listen(3000);
```

The `calculate()` function runs synchronously on the main JavaScript thread.

While the calculation executes, the event loop cannot process other JavaScript callbacks.

This can cause:

* Slow HTTP responses.
* Delayed requests.
* Increased event loop delay.
* Poor throughput.
* Unresponsive application behavior.

Worker threads can move this computation to another thread.

# 🗁 Understanding Worker Threads vs Main Thread

A typical Node.js application starts with a main JavaScript thread.

The main thread handles:

* Application startup.
* JavaScript execution.
* Event loop callbacks.
* HTTP request handling.
* Application coordination.

Worker threads execute JavaScript independently.

They can perform expensive computations without blocking the main thread.

| Main Thread | Worker Thread |
| --- | --- |
| Coordinates the application | Executes delegated tasks |
| Runs the main event loop | Has its own JavaScript execution context |
| Handles incoming application events | Processes assigned work |
| Communicates with workers | Communicates with the parent thread |
| Should remain responsive | Can perform CPU-intensive computation |

Workers do not automatically make an application faster. Their creation, communication, scheduling, and memory usage introduce overhead.

# 🗁 Understanding the worker_threads Module

Node.js provides the `node:worker_threads` built-in module.

Important exports include:

| Export | Purpose |
| --- | --- |
| `Worker` | Creates a worker thread |
| `isMainThread` | Identifies whether the current execution is the main thread |
| `parentPort` | Communication channel between a worker and its parent |
| `workerData` | Data passed to a worker during creation |
| `threadId` | Identifies the current worker thread |
| `MessageChannel` | Creates a communication channel with two ports |
| `MessagePort` | Represents one endpoint of a communication channel |
| `receiveMessageOnPort()` | Synchronously retrieves a pending message from a port |
| `setEnvironmentData()` | Sets environment data inherited by subsequently created workers |
| `getEnvironmentData()` | Retrieves environment data available to the current thread |

Import the module:

```javascript
import {
  Worker,
  isMainThread,
  parentPort,
  workerData,
} from "node:worker_threads";
```

# 🗁 Creating Your First Worker

A worker can be created using the `Worker` class.

Project structure:

```text
worker-example/
│
├── main.js
└── worker.js
```

Main thread:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker("./worker.js");

worker.on("message", (result) => {
  console.log("Worker result:", result);
});

worker.on("error", (error) => {
  console.error("Worker error:", error);
});

worker.on("exit", (code) => {
  console.log("Worker exited:", code);
});
```

Worker file:

```javascript
import { parentPort } from "node:worker_threads";

const result = 10 + 20;

parentPort.postMessage(result);
```

Run the application:

```bash
node main.js
```

Expected output:

```text
Worker result: 30
Worker exited: 0
```

The worker executes its own JavaScript code and sends the result to the main thread.

For reliable path resolution in ESM projects, use a URL relative to the current module:

```javascript
new Worker(new URL("./worker.js", import.meta.url));
```

# 🗁 Understanding isMainThread

The `isMainThread` property identifies whether the current JavaScript execution is running in the main thread.

Example:

```javascript
import {
  isMainThread,
  threadId,
} from "node:worker_threads";

console.log({
  isMainThread,
  threadId,
});
```

The main thread normally has thread ID `0`.

Worker threads have their own thread IDs.

This property is useful when a single JavaScript file is used for both parent and worker execution.

Example:

```javascript
import {
  Worker,
  isMainThread,
} from "node:worker_threads";

if (isMainThread) {
  const worker = new Worker(
    new URL(import.meta.url)
  );

  worker.on("message", console.log);
} else {
  console.log("Running inside a worker");
}
```

# 🗁 Understanding parentPort

`parentPort` provides a communication channel between a worker and its parent thread.

The worker can use it to receive and send messages.

Worker example:

```javascript
import { parentPort } from "node:worker_threads";

parentPort.on("message", (message) => {
  console.log("Received:", message);

  parentPort.postMessage({
    result: message.value * 2,
  });
});
```

Main thread:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url)
);

worker.on("message", (result) => {
  console.log(result);
});

worker.postMessage({
  value: 25,
});
```

Expected output:

```text
Received: { value: 25 }
{ result: 50 }
```

Messages are transferred using structured cloning by default, unless transferable objects or shared memory are used.

# 🗁 Understanding workerData

`workerData` allows the parent thread to provide initial data when creating a worker.

Main thread:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url),
  {
    workerData: {
      number: 100,
    },
  }
);

worker.on("message", console.log);
```

Worker file:

```javascript
import {
  parentPort,
  workerData,
} from "node:worker_threads";

const result = workerData.number * 2;

parentPort.postMessage(result);
```

Expected output:

```text
200
```

`workerData` is useful for initialization parameters, configuration, and initial task information.

# 🗁 Understanding Worker Communication

Worker threads communicate through message passing.

The main thread can send messages using:

```javascript
worker.postMessage({
  type: "calculate",
  value: 100,
});
```

The worker receives messages through:

```javascript
parentPort.on("message", (message) => {
  console.log(message);
});
```

The worker can send results using:

```javascript
parentPort.postMessage({
  result: 200,
});
```

The parent receives them through:

```javascript
worker.on("message", (result) => {
  console.log(result);
});
```

Message passing is useful because each worker has its own JavaScript execution context.

However, structured cloning can introduce serialization and memory overhead when transferring large objects.

# 🗁 Understanding Structured Cloning

Structured cloning is the mechanism used to copy supported values when sending messages between threads.

Example:

```javascript
worker.postMessage({
  user: {
    id: 101,
    name: "John",
  },
});
```

The worker receives a cloned representation of the object.

Changing the worker's copy does not modify the original object in the parent thread.

Example:

```javascript
// Parent thread
const user = {
  name: "John",
};

worker.postMessage(user);
```

```javascript
// Worker thread
parentPort.on("message", (user) => {
  user.name = "Alice";

  parentPort.postMessage(user);
});
```

The original parent-side object remains unchanged.

Some JavaScript values, such as functions, are not supported by structured cloning.

Use supported data structures and avoid sending unnecessarily large objects.

# 🗁 Understanding Transferable Objects

Transferring an ArrayBuffer allows its underlying memory to move from one execution context to another instead of copying its contents.

Example:

```javascript
const buffer = new ArrayBuffer(1024);

worker.postMessage(buffer, [buffer]);
```

The second argument identifies transferable objects.

After a successful transfer, the original ArrayBuffer is detached from the sending context.

This can reduce the overhead associated with copying large binary data.

The receiving worker obtains ownership of the transferred buffer.

Example worker:

```javascript
parentPort.on("message", (buffer) => {
  console.log(buffer.byteLength);
});
```

Transferable objects are especially useful for:

* Large binary datasets.
* Image processing.
* Audio processing.
* Video processing.
* High-volume data transformation.

# 🗁 Understanding SharedArrayBuffer

`SharedArrayBuffer` allows multiple threads to access the same underlying memory.

Unlike ordinary structured-cloned objects, shared memory is visible to multiple execution contexts.

Example:

```javascript
const sharedBuffer = new SharedArrayBuffer(4);

const sharedArray = new Int32Array(sharedBuffer);

sharedArray[0] = 100;

worker.postMessage(sharedBuffer);
```

Worker:

```javascript
parentPort.on("message", (buffer) => {
  const sharedArray = new Int32Array(buffer);

  console.log(sharedArray[0]);
});
```

Both threads access the same memory region.

This can reduce data-copying overhead, but it introduces synchronization requirements.

# 🗁 Understanding Atomics

When multiple threads access shared memory, race conditions can occur.

For example, two workers may attempt to update the same shared counter.

JavaScript provides the `Atomics` API for coordinating operations on shared typed arrays.

Example:

```javascript
const sharedBuffer = new SharedArrayBuffer(4);

const counter = new Int32Array(sharedBuffer);

Atomics.add(counter, 0, 1);

console.log(Atomics.load(counter, 0));
```

Important methods include:

| Method | Purpose |
| --- | --- |
| `Atomics.load()` | Reads a value atomically |
| `Atomics.store()` | Stores a value atomically |
| `Atomics.add()` | Atomically adds a value |
| `Atomics.sub()` | Atomically subtracts a value |
| `Atomics.compareExchange()` | Updates a value only when it matches an expected value |
| `Atomics.wait()` | Waits on a shared memory location in supported contexts |
| `Atomics.notify()` | Notifies waiting agents |

Atomic operations help prevent certain race conditions.

However, they do not automatically make an entire algorithm thread-safe.

# 🗁 Understanding Race Conditions

A race condition occurs when the correctness of a program depends on the timing or ordering of concurrent operations.

Example:

```javascript
const sharedBuffer = new SharedArrayBuffer(4);

const counter = new Int32Array(sharedBuffer);
```

Imagine two workers performing this operation:

```javascript
counter[0] = counter[0] + 1;
```

The operation involves reading, calculating, and writing.

Two workers can interleave these steps and overwrite each other's updates.

Use an atomic operation:

```javascript
Atomics.add(counter, 0, 1);
```

This performs the increment atomically.

Race conditions are especially important when working with shared memory and concurrent workers.

# 🗁 Understanding Worker Errors

Workers can encounter errors during execution.

The parent thread can listen for the `error` event.

Example:

```javascript
worker.on("error", (error) => {
  console.error("Worker failed:", error);
});
```

The parent should also handle unexpected worker termination.

```javascript
worker.on("exit", (code) => {
  if (code !== 0) {
    console.error(
      `Worker stopped with exit code ${code}`
    );
  }
});
```

A worker may exit normally or terminate because of an error.

A robust application should decide whether to:

* Retry the task.
* Restart the worker.
* Mark the task as failed.
* Return an error to the caller.
* Shut down the application.

# 🗁 Understanding Worker Termination

A worker can be terminated using its `terminate()` method.

Example:

```javascript
const exitCode = await worker.terminate();

console.log("Worker terminated:", exitCode);
```

Termination is asynchronous.

It requests that the worker stop executing and returns a Promise that resolves with its exit code.

Use termination for:

* Application shutdown.
* Cancellation.
* Worker replacement.
* Recovery from stuck operations.

Avoid terminating workers unnecessarily because active work may be interrupted.

For graceful worker shutdown, consider sending a message requesting the worker to finish its current task before exiting.

# 🗁 Handling Worker Lifecycle

A worker has a lifecycle that should be managed carefully.

```text
Create Worker
      |
      v
Worker Starts
      |
      v
Receive Task
      |
      v
Execute Task
      |
      v
Send Result
      |
      v
Wait for Another Task
      |
      v
Terminate Worker
```

Applications should avoid creating and destroying workers for every small task.

Worker creation has overhead, including runtime initialization and communication setup.

For repeated workloads, worker pools are generally more efficient.

# 🗁 Building a CPU-Intensive Worker

Consider a calculation that sums numbers within a range.

Project structure:

```text
worker-example/
│
├── main.js
└── calculate-worker.js
```

Worker file:

```javascript
import {
  parentPort,
  workerData,
} from "node:worker_threads";

function calculateSum(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  return total;
}

const result = calculateSum(workerData.limit);

parentPort.postMessage(result);
```

Main file:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker(
  new URL("./calculate-worker.js", import.meta.url),
  {
    workerData: {
      limit: 100_000_000,
    },
  }
);

worker.on("message", (result) => {
  console.log("Calculation result:", result);
});

worker.on("error", console.error);

worker.on("exit", (code) => {
  if (code !== 0) {
    console.error(`Worker exited with code ${code}`);
  }
});
```

The main thread remains available while the worker performs the calculation.

# 🗁 Building an HTTP Server with Worker Threads

Worker threads are especially useful when an HTTP endpoint must perform CPU-intensive work.

Project structure:

```text
backend/
│
├── server.js
└── calculate-worker.js
```

Worker file:

```javascript
import {
  parentPort,
  workerData,
} from "node:worker_threads";

function calculate(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  return total;
}

const result = calculate(workerData.limit);

parentPort.postMessage(result);
```

Server file:

```javascript
import { createServer } from "node:http";
import { Worker } from "node:worker_threads";

function calculateInWorker(limit) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(
      new URL("./calculate-worker.js", import.meta.url),
      {
        workerData: {
          limit,
        },
      }
    );

    worker.once("message", resolve);

    worker.once("error", reject);

    worker.once("exit", (code) => {
      if (code !== 0) {
        reject(
          new Error(`Worker exited with code ${code}`)
        );
      }
    });
  });
}

const server = createServer(async (request, response) => {
  try {
    const result = await calculateInWorker(100_000_000);

    response.writeHead(200, {
      "Content-Type": "application/json",
    });

    response.end(JSON.stringify({ result }));
  } catch (error) {
    response.writeHead(500);

    response.end("Calculation failed");
  }
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});
```

This demonstrates the separation between HTTP request handling and CPU-intensive computation.

For production workloads, repeatedly creating a new worker for every request is usually inefficient. A worker pool is a better design.

# 🗁 Understanding Worker Pools

A worker pool is a collection of reusable worker threads.

Instead of creating a new worker for every task, the application maintains a fixed or controlled number of workers.

Architecture:

```text
             Incoming Tasks
                    |
                    v
               Task Queue
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Worker 1  Worker 2  Worker 3
          |         |         |
          +---------+---------+
                    |
                    v
               Task Results
```

Benefits include:

* Reduced worker creation overhead.
* Controlled concurrency.
* Better resource utilization.
* Improved task scheduling.
* More predictable CPU usage.

A worker pool should manage:

* Worker creation.
* Task distribution.
* Pending tasks.
* Worker failures.
* Worker replacement.
* Task timeouts.
* Application shutdown.

# 🗁 Using a Worker Pool Library

For production applications, a dedicated worker pool library can simplify lifecycle management.

One option is `Piscina`.

Install it:

```bash
npm install piscina
```

Create a worker function:

```javascript
// calculate.js

export default function calculate(limit) {
  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  return total;
}
```

Create the pool:

```javascript
// main.js

import Piscina from "piscina";

const pool = new Piscina({
  filename: new URL("./calculate.js", import.meta.url).href,
  maxThreads: 4,
});

const result = await pool.run(100_000_000);

console.log(result);
```

The pool manages worker threads and distributes tasks.

Pool configuration should be based on workload characteristics and available CPU resources.

# 🗁 Understanding Worker Pool Sizing

The number of workers affects performance and resource usage.

A pool with too few workers may leave CPU capacity unused.

A pool with too many workers may cause:

* Excessive thread scheduling.
* Increased memory usage.
* CPU contention.
* Reduced overall performance.

Useful considerations include:

* Number of available CPU cores.
* Whether the application shares CPU resources with other services.
* Task duration.
* Task memory requirements.
* Expected workload concurrency.
* Container CPU limits.

Node.js provides `availableParallelism()` through the `node:os` module.

Example:

```javascript
import os from "node:os";

console.log(os.availableParallelism());
```

This provides an estimate of the amount of parallelism available to the process.

It is generally a better starting point than assuming that every machine has the same number of CPU cores.

# 🗁 Understanding Worker Threads vs Child Processes

Worker threads and child processes both support parallel execution, but they use different execution models.

| Worker Threads | Child Processes |
| --- | --- |
| Execute within the same process | Execute as separate operating-system processes |
| Have separate JavaScript execution contexts | Have separate process memory |
| Can share memory using SharedArrayBuffer | Communicate through IPC or other mechanisms |
| Lower isolation boundary | Stronger process isolation |
| Useful for CPU-intensive JavaScript | Useful for separate programs and process-level isolation |
| Share process-level resources | Have independent process-level resources |

Use worker threads when parallel JavaScript execution is required within one process.

Use child processes when executing separate programs, isolating workloads, or managing independent processes.

# 🗁 Understanding Worker Threads vs libuv Thread Pool

Node.js has more than one mechanism for performing work outside the main JavaScript thread.

Worker threads and the libuv thread pool serve different purposes.

| Worker Threads | libuv Thread Pool |
| --- | --- |
| Execute JavaScript code | Executes supported native operations |
| Created using `Worker` | Managed internally by libuv |
| Have separate JavaScript execution contexts | Primarily serves runtime and native library operations |
| Useful for custom CPU-intensive JavaScript | Useful for selected file system, DNS, crypto, and compression operations |
| Can communicate through messages and shared memory | Not directly managed as application-level workers |

A common mistake is assuming that increasing `UV_THREADPOOL_SIZE` creates more JavaScript worker threads.

It does not.

# 🗁 Understanding Worker Environment Data

Node.js provides `setEnvironmentData()` and `getEnvironmentData()` for sharing structured-cloned configuration data with subsequently created workers.

Example:

```javascript
import {
  Worker,
  setEnvironmentData,
} from "node:worker_threads";

setEnvironmentData("application-config", {
  environment: "production",
  region: "asia",
});

const worker = new Worker(
  new URL("./worker.js", import.meta.url)
);
```

Worker file:

```javascript
import {
  getEnvironmentData,
} from "node:worker_threads";

const config = getEnvironmentData("application-config");

console.log(config);
```

This is useful for configuration shared across workers.

It is not a replacement for a dedicated task communication system.

# 🗁 Understanding MessageChannel

`MessageChannel` creates two connected communication ports.

This is useful when building communication patterns between workers or other execution contexts.

Example:

```javascript
import {
  MessageChannel,
  Worker,
} from "node:worker_threads";

const { port1, port2 } = new MessageChannel();

const worker = new Worker(
  new URL("./worker.js", import.meta.url)
);

worker.postMessage(
  { type: "initialize" },
  [port2]
);

port1.on("message", (message) => {
  console.log("Received:", message);
});
```

Worker file:

```javascript
import { parentPort } from "node:worker_threads";

parentPort.once("message", ({ type }) => {
  if (type !== "initialize") {
    return;
  }

  const port = arguments;

});
```

For a complete implementation, receive the transferred port from the message event:

```javascript
import { parentPort } from "node:worker_threads";

parentPort.once("message", (message) => {
  const port = message.port;

  port.postMessage({
    status: "ready",
  });
});
```

The parent can use `port1` to communicate through the transferred `port2`.

Message channels are useful for creating dedicated communication paths rather than routing every message through the worker's default parent port.

# 🗁 Understanding Cancellation

Some tasks may need to be cancelled before completion.

For example:

* A user cancels an HTTP request.
* A task exceeds its deadline.
* The application begins shutting down.
* A newer task replaces an older task.

A worker can receive a cancellation message:

```javascript
parentPort.on("message", (message) => {
  if (message.type === "cancel") {
    // Update worker cancellation state.
  }
});
```

However, a worker executing a long synchronous loop cannot process a normal message until it returns to its event loop.

For cooperative cancellation during CPU-intensive loops, shared memory and `Atomics` can be useful.

Example worker:

```javascript
import {
  parentPort,
  workerData,
} from "node:worker_threads";

const cancellationFlag = new Int32Array(
  workerData.sharedBuffer
);

let total = 0;

for (let i = 0; i < 1_000_000_000; i++) {
  if (Atomics.load(cancellationFlag, 0) === 1) {
    parentPort.postMessage({
      cancelled: true,
    });

    break;
  }

  total += i;
}

if (Atomics.load(cancellationFlag, 0) === 0) {
  parentPort.postMessage({
    cancelled: false,
    result: total,
  });
}
```

Parent thread:

```javascript
const sharedBuffer = new SharedArrayBuffer(4);

const cancellationFlag = new Int32Array(sharedBuffer);

const worker = new Worker(
  new URL("./worker.js", import.meta.url),
  {
    workerData: {
      sharedBuffer,
    },
  }
);

// Request cancellation.
Atomics.store(cancellationFlag, 0, 1);
```

In a real application, the cancellation flag should be updated when cancellation is actually requested, not immediately after worker creation.

The worker must check the flag frequently enough to provide acceptable cancellation responsiveness.

# 🗁 Understanding Worker Resource Limits

Workers consume memory and other system resources.

Node.js allows V8 resource limits to be configured for individual workers.

Example:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url),
  {
    resourceLimits: {
      maxOldGenerationSizeMb: 256,
      maxYoungGenerationSizeMb: 64,
      stackSizeMb: 4,
    },
  }
);
```

These settings configure selected V8 memory limits for the worker.

They do not impose a complete limit on all process memory, native allocations, or operating-system resources.

Resource limits are useful when workers process untrusted or memory-intensive workloads, but they should be configured based on measured requirements.

# 🗁 Common Worker Thread Mistakes

**Using workers for simple I/O operations**

Node.js already provides efficient asynchronous I/O mechanisms.

Creating a worker for every ordinary database or HTTP operation usually adds unnecessary overhead.

**Creating a worker for every request**

Repeated worker creation can become expensive.

Use a worker pool for repeated CPU-intensive tasks.

**Passing unnecessarily large objects**

Structured cloning large objects can consume time and memory.

Use transferable objects or shared memory when appropriate.

**Ignoring worker errors**

Workers can fail independently.

Always handle their `error` and `exit` events.

**Ignoring worker termination**

Workers should be managed during application shutdown.

**Using shared memory without synchronization**

Concurrent access can introduce race conditions.

Use appropriate atomic operations and synchronization protocols.

**Creating too many workers**

Excessive workers can cause CPU contention and memory pressure.

**Assuming workers improve every workload**

Worker threads are most useful when parallel execution can offset their overhead.

# 🗁 Best Practices

* Use worker threads for CPU-intensive JavaScript tasks.
* Keep ordinary I/O operations asynchronous on the main thread.
* Use worker pools for repeated workloads.
* Keep worker tasks reasonably independent.
* Avoid unnecessary structured cloning.
* Use transferable objects for large binary data where appropriate.
* Use SharedArrayBuffer only when shared memory provides a measurable benefit.
* Synchronize shared memory using Atomics.
* Handle worker errors and unexpected exits.
* Implement task cancellation where required.
* Configure worker pool size based on available parallelism.
* Monitor worker memory and CPU consumption.
* Shut down workers during application termination.
* Benchmark worker-based implementations against simpler alternatives.
* Avoid treating worker threads as a replacement for application-level architecture.

# 🗁 Practical Exercises

* Create a worker using the `Worker` class.
* Check `isMainThread` in a shared JavaScript file.
* Send initial data using `workerData`.
* Exchange messages using `parentPort`.
* Build a CPU-intensive calculation worker.
* Compare HTTP response times with and without workers.
* Transfer an ArrayBuffer between the main thread and a worker.
* Share a SharedArrayBuffer between multiple workers.
* Implement a shared counter using `Atomics.add()`.
* Create a deliberate race condition and fix it.
* Handle worker errors and exit codes.
* Implement graceful worker termination.
* Build a worker pool with a fixed number of workers.
* Compare worker creation per task with worker pool reuse.
* Install Piscina and process tasks through its worker pool.
* Implement task cancellation using a shared cancellation flag.
* Configure worker resource limits.
* Monitor worker performance under concurrent workloads.

# 🗁 Key Takeaways

* Worker threads allow Node.js to execute JavaScript in parallel.
* Each worker has its own JavaScript execution context and V8 isolate.
* Worker threads are useful for CPU-intensive tasks.
* The main thread can remain responsive while workers execute expensive computations.
* `Worker` creates a worker thread.
* `parentPort` enables communication between a worker and its parent.
* `workerData` passes initial data to a worker.
* Structured cloning copies supported values between execution contexts.
* Transferable objects move ownership of supported resources.
* SharedArrayBuffer enables shared-memory communication.
* Atomics provides synchronization primitives for shared memory.
* Worker pools reduce repeated worker creation overhead.
* Worker threads differ from child processes and the libuv thread pool.
* Worker lifecycle, errors, cancellation, and resource limits require deliberate management.
* Always benchmark worker-based solutions before adopting them in production.
