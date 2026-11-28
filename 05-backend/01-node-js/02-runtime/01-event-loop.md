# Node.js Event Loop

The Event Loop is one of the most important concepts in Node.js. It enables Node.js to perform non-blocking I/O operations while executing JavaScript on a single main thread.

Understanding the Event Loop helps developers understand asynchronous programming, callbacks, Promises, `async/await`, timers, I/O operations, and application performance.

# 🗁 What Is the Event Loop?

The Event Loop is a mechanism that coordinates the execution of JavaScript callbacks and asynchronous operations.

Node.js uses the Event Loop to manage operations such as:

* File system operations.
* Network requests.
* Database communication.
* Timers.
* Promise callbacks.
* Event handling.

Instead of blocking the JavaScript thread while waiting for an asynchronous operation to complete, Node.js allows other JavaScript code to execute.

When an asynchronous operation completes, its callback can be scheduled for execution.

# 🗁 Why Does Node.js Need an Event Loop?

JavaScript normally executes application code on a single main thread.

Consider a synchronous operation:

```javascript
console.log("Start");

function calculate() {
  let result = 0;

  for (let i = 0; i < 1000000; i++) {
    result += i;
  }

  return result;
}

console.log(calculate());
console.log("End");
```

The JavaScript thread cannot execute the next statement until `calculate()` finishes.

This is called blocking execution.

Now consider an asynchronous operation:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer completed");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Timer completed
```

The timer does not block the execution of the remaining JavaScript code.

The Event Loop coordinates when the timer callback becomes eligible to execute.

# 🗁 Node.js Architecture

Node.js combines several components to support asynchronous execution.

Important components include:

* V8 JavaScript engine.
* Node.js runtime APIs.
* Event Loop.
* Node.js C++ bindings.
* libuv.
* Operating system asynchronous I/O facilities.
* libuv worker thread pool.

A simplified architecture:

```text
              Node.js Application
                       |
                       v
                JavaScript Code
                       |
                       v
                      V8
                       |
                       v
                Node.js APIs
                       |
                       v
                     libuv
                       |
              +--------+--------+
              |                 |
              v                 v
          Event Loop        Thread Pool
              |                 |
              v                 v
       I/O Coordination    Background Work
              |                 |
              +--------+--------+
                       |
                       v
              Callback Execution
```

This is a conceptual representation rather than a strict execution pipeline. Different asynchronous operations use different operating system and libuv mechanisms.

# 🗁 V8 JavaScript Engine

V8 is the JavaScript engine used by Node.js.

Its responsibilities include:

* Parsing JavaScript.
* Compiling JavaScript.
* Executing JavaScript.
* Managing memory.
* Performing garbage collection.
* Optimizing frequently executed code.

V8 executes JavaScript on the main JavaScript thread in a typical Node.js application.

V8 does not independently provide Node.js APIs such as file system access or networking. Node.js exposes those capabilities through its runtime APIs and underlying native components.

# 🗁 libuv

libuv is a cross-platform C library used by Node.js for asynchronous I/O operations and Event Loop functionality.

It provides:

* Event Loop implementation.
* Timer management.
* Asynchronous file system operations.
* Networking support.
* Thread pool management.
* Operating system event notification integration.

Different operations use different mechanisms.

For example:

* Network I/O commonly uses operating system facilities such as `epoll` on Linux or IOCP on Windows.
* Many file system operations use libuv's worker thread pool.
* Certain DNS operations also use the worker thread pool.
* Timers are managed through Event Loop functionality.

libuv allows Node.js to coordinate asynchronous operations across supported operating systems.

# 🗁 Single-Threaded JavaScript Execution

Node.js is commonly described as single-threaded because JavaScript normally executes on one main thread per Node.js isolate.

Example:

```javascript
console.log("First");

console.log("Second");

console.log("Third");
```

Output:

```text
First
Second
Third
```

JavaScript statements execute sequentially on the main thread.

However, this does not mean every operation performed by Node.js runs on that thread.

Node.js can use:

* Operating system asynchronous I/O.
* libuv worker threads.
* Worker Threads.
* Separate processes.

Therefore, a more accurate description is:

**Node.js normally executes JavaScript callbacks on a single main thread while delegating certain operations to the operating system or background threads.**

# 🗁 Blocking vs Non-Blocking Operations

Understanding blocking and non-blocking execution is essential for understanding the Event Loop.

**Blocking Operation**

A blocking operation prevents the JavaScript thread from continuing until the operation finishes.

Example:

```javascript
import fs from "node:fs";

console.log("Start");

const data = fs.readFileSync("data.txt", "utf8");

console.log(data);

console.log("End");
```

Execution order:

```text
Start
File contents
End
```

The next statement cannot execute until `readFileSync()` returns.

**Non-Blocking Operation**

A non-blocking operation allows JavaScript to continue while the operation is being completed.

Example:

```javascript
import fs from "node:fs";

console.log("Start");

fs.readFile("data.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});

console.log("End");
```

Possible output:

```text
Start
End
File contents
```

The file operation does not synchronously block the JavaScript thread.

# 🗁 Event Loop Phases

The libuv Event Loop processes callbacks through several phases.

The major phases are:

* Timers.
* Pending callbacks.
* Idle and prepare.
* Poll.
* Check.
* Close callbacks.

A simplified representation:

```text
          +----------------------+
          |        Timers        |
          +----------------------+
                     |
                     v
          +----------------------+
          |   Pending Callbacks  |
          +----------------------+
                     |
                     v
          +----------------------+
          |    Idle / Prepare    |
          +----------------------+
                     |
                     v
          +----------------------+
          |         Poll         |
          +----------------------+
                     |
                     v
          +----------------------+
          |         Check        |
          +----------------------+
                     |
                     v
          +----------------------+
          |    Close Callbacks   |
          +----------------------+
                     |
                     v
                Next Iteration
```

This diagram illustrates the major phases, not every internal scheduling detail.

Node.js also processes microtasks at defined points between JavaScript execution and Event Loop callbacks.

# 🗁 Timers Phase

The Timers phase executes callbacks scheduled by:

* `setTimeout()`
* `setInterval()`

Example:

```javascript
setTimeout(() => {
  console.log("Timeout callback");
}, 1000);

setInterval(() => {
  console.log("Interval callback");
}, 2000);
```

A timer specifies a minimum delay before its callback becomes eligible to execute.

It does not guarantee execution at an exact time.

For example:

```javascript
setTimeout(() => {
  console.log("Executed");
}, 100);
```

The callback cannot execute before its delay has elapsed, but it may execute later if the Event Loop is busy.

A zero-millisecond delay does not mean immediate execution.

```javascript
setTimeout(() => {
  console.log("Timer");
}, 0);

console.log("Synchronous code");
```

Output:

```text
Synchronous code
Timer
```

The timer callback executes after the current synchronous JavaScript execution completes.

# 🗁 Pending Callbacks Phase

This phase executes certain system-level callbacks deferred from previous operations.

These callbacks can include specific TCP error handling operations.

It is not a general queue for all asynchronous callbacks.

For example, certain TCP socket errors may be deferred to this phase.

# 🗁 Idle and Prepare Phase

These phases are primarily used internally by libuv.

They are not normally used directly by application developers.

* Idle supports internal Event Loop bookkeeping.
* Prepare runs before the Poll phase.

Understanding their existence is useful when studying libuv internals, but application developers rarely interact with them directly.

# 🗁 Poll Phase

The Poll phase is responsible for retrieving and processing I/O-related events.

Examples include:

* Completed network operations.
* Incoming data.
* Socket activity.
* Certain file-related callbacks.

The Poll phase can execute callbacks associated with completed I/O operations.

When the Poll queue is empty, the Event Loop may:

* Wait for new I/O events.
* Move toward the Check phase if immediate callbacks are pending.
* Continue processing according to pending timers and other scheduled work.

The Poll phase is particularly important for understanding Node.js networking behavior.

# 🗁 Check Phase

The Check phase executes callbacks scheduled by `setImmediate()`.

Example:

```javascript
setImmediate(() => {
  console.log("Immediate callback");
});
```

`setImmediate()` schedules its callback to execute during the Check phase.

It is particularly useful when code needs to run after the current Poll phase.

# 🗁 Close Callbacks Phase

The Close callbacks phase handles certain resource-closing events.

Example:

```javascript
import net from "node:net";

const server = net.createServer();

server.on("close", () => {
  console.log("Server closed");
});

server.listen(3000, () => {
  server.close();
});
```

The `close` event is emitted when the server has closed.

Close callbacks allow applications to respond to resource lifecycle events.

# 🗁 setTimeout() vs setImmediate()

Both functions schedule asynchronous callbacks, but they have different scheduling behavior.

**setTimeout()**

Schedules a callback after a minimum delay.

```javascript
setTimeout(() => {
  console.log("Timeout");
}, 0);
```

**setImmediate()**

Schedules a callback for the Check phase.

```javascript
setImmediate(() => {
  console.log("Immediate");
});
```

When called from the main module, the relative execution order of these callbacks is not guaranteed in all situations.

Example:

```javascript
setTimeout(() => {
  console.log("Timeout");
}, 0);

setImmediate(() => {
  console.log("Immediate");
});
```

Either callback may execute first.

However, when both are scheduled inside an I/O callback, `setImmediate()` runs before a zero-delay timer scheduled in that same callback.

Example:

```javascript
import fs from "node:fs";

fs.readFile("data.txt", () => {
  setTimeout(() => {
    console.log("Timeout");
  }, 0);

  setImmediate(() => {
    console.log("Immediate");
  });
});
```

Expected output:

```text
Immediate
Timeout
```

The reason is that the I/O callback executes during I/O processing, and the Check phase follows the Poll phase.

# 🗁 Event Loop and Microtasks

Microtasks are scheduled callbacks that execute after the current JavaScript operation completes and before the Event Loop proceeds to another phase callback.

Important microtask mechanisms include:

* `process.nextTick()`.
* Promise callbacks.
* `queueMicrotask()`.

Node.js maintains a separate `process.nextTick()` queue alongside the standard V8 microtask queue.

Example:

```javascript
console.log("Start");

process.nextTick(() => {
  console.log("Next tick");
});

Promise.resolve().then(() => {
  console.log("Promise");
});

queueMicrotask(() => {
  console.log("Microtask");
});

console.log("End");
```

Typical output:

```text
Start
End
Next tick
Promise
Microtask
```

The `process.nextTick()` queue is processed before the Promise and `queueMicrotask()` callbacks in this example.

Promise callbacks and `queueMicrotask()` callbacks share the V8 microtask queue and execute in scheduling order.

Microtask processing details are covered in the dedicated microtask queue documentation.

# 🗁 Event Loop and Asynchronous I/O

Consider an HTTP server created with Node.js.

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.end("Hello from Node.js");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});
```

A simplified request lifecycle:

```text
Client
  |
  | HTTP Request
  v
Operating System
  |
  | Network Event
  v
Node.js / libuv
  |
  | I/O Event Processing
  v
Event Loop
  |
  | Callback Execution
  v
HTTP Request Handler
  |
  | Generate Response
  v
Client
```

The Event Loop allows the server to handle multiple connections without creating a separate JavaScript thread for every request.

However, a CPU-intensive request handler can still block the main JavaScript thread and delay other requests.

# 🗁 Event Loop and Worker Thread Pool

Node.js uses the libuv worker thread pool for certain operations that should not block the main JavaScript thread.

Common examples include:

* Many asynchronous file system operations.
* Certain DNS lookup operations.
* Some cryptographic operations.
* Compression operations.

Example:

```javascript
import fs from "node:fs";

console.log("Start");

fs.readFile("data.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});

console.log("End");
```

The asynchronous file operation can use libuv's worker thread pool.

Once the operation completes, its callback is scheduled for execution on the JavaScript thread.

**Important distinction:**

The worker thread performs the background operation, but the JavaScript callback normally executes on the main JavaScript thread.

The default libuv thread pool size is four. It can be configured through the `UV_THREADPOOL_SIZE` environment variable, subject to libuv's supported limits.

# 🗁 Event Loop and CPU-Intensive Operations

The Event Loop works well for I/O-heavy applications, but long-running synchronous JavaScript can prevent it from processing other callbacks.

Example:

```javascript
function calculate() {
  let result = 0;

  for (let i = 0; i < 1_000_000_000; i++) {
    result += i;
  }

  return result;
}

console.log("Start");

calculate();

console.log("End");
```

While `calculate()` executes, the main JavaScript thread cannot process other callbacks.

This can cause:

* Delayed HTTP responses.
* Slow application behavior.
* Increased request latency.
* Unresponsive services.
* Delayed timer execution.

**Possible solutions:**

* Optimize the algorithm.
* Break large tasks into smaller units.
* Use Worker Threads for CPU-intensive JavaScript work.
* Use separate processes when process isolation is beneficial.
* Avoid unnecessary synchronous operations.

# 🗁 Event Loop Blocking Example

Consider an HTTP server with a CPU-intensive request handler.

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  const start = Date.now();

  while (Date.now() - start < 5000) {
    // Simulate CPU-intensive work.
  }

  response.end("Task completed");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});
```

Each request blocks the main JavaScript thread for approximately five seconds.

During this period, other JavaScript callbacks cannot execute.

This can cause requests from different clients to experience significant delays.

A better approach is to move CPU-intensive work into a Worker Thread or another suitable execution environment.

# 🗁 Event Loop and Worker Threads

Worker Threads allow Node.js applications to execute JavaScript in separate threads.

They are useful for CPU-intensive JavaScript operations.

Example main file:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url)
);

worker.on("message", (result) => {
  console.log("Worker result:", result);
});

worker.on("error", (error) => {
  console.error("Worker error:", error);
});

worker.on("exit", (code) => {
  if (code !== 0) {
    console.error(`Worker stopped with exit code ${code}`);
  }
});
```

Worker file:

```javascript
import { parentPort } from "node:worker_threads";

let result = 0;

for (let i = 0; i < 100_000_000; i++) {
  result += i;
}

parentPort.postMessage(result);
```

The Worker executes its JavaScript independently of the main thread.

This allows the main thread to continue processing other work.

Workers have their own JavaScript execution contexts and Event Loops.

# 🗁 Event Loop Changes Across Node.js Versions

The exact Event Loop behavior can depend on the Node.js and libuv versions.

An important change occurred with libuv 1.45.0, included in Node.js 20.

Previously, timer processing occurred both before and after the Poll phase in the relevant Event Loop iteration behavior.

With this change, timers are processed after the Poll phase.

This affects some timing interactions between timers and `setImmediate()`.

Therefore, when studying or debugging Event Loop ordering, consider the Node.js version being used.

# 🗁 Inspecting Event Loop Performance

Node.js provides tools for observing Event Loop behavior and identifying performance problems.

**Monitor Event Loop Delay**

The `perf_hooks` module provides `monitorEventLoopDelay()`.

```javascript
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay({
  resolution: 20
});

histogram.enable();

setInterval(() => {
  console.log({
    min: histogram.min / 1e6,
    max: histogram.max / 1e6,
    mean: histogram.mean / 1e6,
    p99: histogram.percentile(99) / 1e6
  });

  histogram.reset();
}, 5000);
```

The measurements are reported in milliseconds after converting from nanoseconds.

This helps identify periods when the Event Loop experiences delays.

**Monitor Event Loop Utilization**

Node.js also provides `eventLoopUtilization()` through `node:perf_hooks`.

```javascript
import { performance } from "node:perf_hooks";

let previous = performance.eventLoopUtilization();

setInterval(() => {
  const current = performance.eventLoopUtilization(
    previous
  );

  console.log({
    utilization: current.utilization,
    active: current.active,
    idle: current.idle
  });

  previous = performance.eventLoopUtilization();
}, 5000);
```

Event Loop utilization measures the proportion of observed time the Event Loop spends active rather than idle.

It is useful for investigating whether an application is spending excessive time executing callbacks.

# 🗁 Best Practices

* Avoid long-running synchronous JavaScript operations.
* Prefer asynchronous APIs for I/O-intensive operations.
* Understand the difference between the Event Loop and the worker thread pool.
* Use Worker Threads for CPU-intensive JavaScript tasks.
* Avoid uncontrolled recursion and infinite loops.
* Understand how timers are scheduled.
* Do not assume `setTimeout()` executes at an exact time.
* Understand the relationship between `setImmediate()` and I/O callbacks.
* Learn how microtasks interact with Event Loop phases.
* Monitor Event Loop delay in performance-sensitive applications.
* Test Event Loop behavior against the Node.js version used in production.

# 🗁 Practical Exercises

* Create a timer using `setTimeout()`.
* Create a repeating timer using `setInterval()`.
* Compare `setTimeout()` and `setImmediate()`.
* Schedule both functions from the main module and observe their execution order.
* Schedule both functions inside an I/O callback.
* Compare synchronous and asynchronous file reading.
* Execute multiple asynchronous file operations.
* Experiment with Promise callbacks and `process.nextTick()`.
* Create a CPU-intensive function and observe how it delays timers.
* Build a small HTTP server and test its behavior under concurrent requests.
* Move a CPU-intensive operation into a Worker Thread.
* Monitor Event Loop delay using `monitorEventLoopDelay()`.
* Measure Event Loop utilization using `eventLoopUtilization()`.

# 🗁 Key Takeaways

* The Event Loop coordinates asynchronous execution in Node.js.
* V8 executes JavaScript, while libuv provides Event Loop and asynchronous I/O functionality.
* Node.js normally executes JavaScript callbacks on a single main thread per isolate.
* Some operations use operating system facilities or libuv's worker thread pool.
* The Event Loop contains several phases, including Timers, Poll, Check, and Close callbacks.
* `setTimeout()` schedules callbacks after a minimum delay.
* `setImmediate()` schedules callbacks for the Check phase.
* Microtasks are processed between JavaScript execution and subsequent Event Loop work.
* Long-running synchronous JavaScript blocks the main thread.
* Worker Threads can move CPU-intensive JavaScript execution away from the main thread.
* Event Loop monitoring helps identify performance bottlenecks.
