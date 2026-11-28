# Node.js Runtime Patterns

Node.js runtime patterns describe common techniques for structuring and executing application code within the Node.js runtime.

Understanding these patterns helps developers build applications that are responsive, scalable, maintainable, and efficient.

Node.js uses an Event Loop, asynchronous I/O, Promises, streams, and other runtime mechanisms to handle concurrent operations without requiring a separate JavaScript thread for every request.

This document covers important runtime patterns and explains when to use them.

# 🗁 What Are Runtime Patterns?

Runtime patterns are reusable approaches for managing application execution, asynchronous operations, resource usage, and communication.

They help developers solve recurring runtime problems.

Common Node.js runtime patterns include:

* Event-driven programming.
* Non-blocking I/O.
* Callback-based execution.
* Promise-based execution.
* Async/await.
* Concurrency management.
* Task scheduling.
* Event-based communication.
* Stream-based processing.
* Graceful shutdown.
* Worker-based execution.

# 🗁 Event-Driven Architecture

Node.js applications frequently use an event-driven programming model.

In this model, components communicate by emitting and listening for events.

Instead of continuously checking whether something has happened, a component registers a listener and reacts when an event occurs.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("userCreated", (user) => {
  console.log(`Welcome, ${user.name}`);
});

emitter.emit("userCreated", {
  id: 1,
  name: "John",
});
```

Output:

```text
Welcome, John
```

The emitter produces an event, and registered listeners respond to it.

**Common Use Cases**

* Application notifications.
* Logging systems.
* Background task coordination.
* Real-time communication.
* Internal application events.
* Lifecycle notifications.

**Advantages**

* Reduces direct dependencies between components.
* Supports flexible communication.
* Makes event-based workflows easier to organize.
* Allows multiple listeners to react to the same event.

**Limitations**

* Event flow can become difficult to trace.
* Listener management requires care.
* Unhandled EventEmitter `error` events can terminate the process.
* Excessive event coupling can make applications difficult to maintain.

# 🗁 Non-Blocking I/O

Non-blocking I/O allows Node.js to initiate an I/O operation without waiting synchronously for its completion.

The application can continue executing other JavaScript code while the operation is pending.

Example:

```javascript
import { readFile } from "node:fs";

console.log("Start");

readFile("./data.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});

console.log("Continue execution");
```

Possible output:

```text
Start
Continue execution
File contents
```

The file-reading operation does not block the main JavaScript execution while waiting for the result.

**Why Non-Blocking I/O Matters**

Consider a web server handling multiple requests.

A request might need to:

* Read a file.
* Query a database.
* Call an external API.
* Access a cache.
* Write application data.

If every operation blocked the JavaScript thread, the server would become less responsive.

Non-blocking I/O allows Node.js to manage many pending operations efficiently.

# 🗁 Callback-Based Pattern

A callback is a function passed to another function to be executed later.

Node.js APIs traditionally use callbacks to report asynchronous operation results.

A common convention is the error-first callback pattern.

Example:

```javascript
import { readFile } from "node:fs";

readFile("./data.txt", "utf8", (error, data) => {
  if (error) {
    console.error("File reading failed:", error.message);
    return;
  }

  console.log(data);
});
```

The first callback argument represents an error, if one occurred.

The second argument contains the successful result.

**Advantages**

* Simple for individual asynchronous operations.
* Supported by many Node.js APIs.
* Does not require Promise creation.

**Limitations**

* Nested callbacks can become difficult to read.
* Error propagation requires careful handling.
* Coordinating multiple asynchronous operations can become complicated.

For new application code, Promises and async/await are often easier to maintain.

# 🗁 Promise-Based Pattern

Promises represent the eventual completion or failure of an asynchronous operation.

They provide a structured way to compose asynchronous operations.

Example:

```javascript
import { readFile } from "node:fs/promises";

readFile("./data.txt", "utf8")
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.error(error);
  });
```

A Promise can be in one of three states:

* Pending.
* Fulfilled.
* Rejected.

**Promise Chaining**

Promises allow multiple asynchronous operations to be connected.

```javascript
fetchUser()
  .then((user) => {
    return fetchOrders(user.id);
  })
  .then((orders) => {
    console.log(orders);
  })
  .catch((error) => {
    console.error(error);
  });
```

Each `.then()` can return a value or another Promise.

The next handler receives the resolved result.

**Advantages**

* Better composition than deeply nested callbacks.
* Centralized error propagation through rejection handlers.
* Supports concurrent operations using Promise utilities.
* Works naturally with async/await.

# 🗁 Async/Await Pattern

Async/await provides a more readable syntax for working with Promises.

An `async` function always returns a Promise.

The `await` expression pauses that function's execution until the awaited Promise settles. It does not block the entire Node.js process.

Example:

```javascript
import { readFile } from "node:fs/promises";

async function readData() {
  try {
    const data = await readFile("./data.txt", "utf8");

    console.log(data);
  } catch (error) {
    console.error("Reading failed:", error.message);
  }
}

readData();
```

**Sequential Execution**

When operations depend on each other's results, use sequential awaits.

```javascript
async function getUserDetails(userId) {
  const user = await fetchUser(userId);

  const orders = await fetchOrders(user.id);

  return {
    user,
    orders,
  };
}
```

The second operation starts after the first one completes.

**Concurrent Execution**

When operations are independent, use `Promise.all()`.

```javascript
async function getDashboardData() {
  const [users, products, orders] = await Promise.all([
    fetchUsers(),
    fetchProducts(),
    fetchOrders(),
  ]);

  return {
    users,
    products,
    orders,
  };
}
```

The operations are initiated without waiting for one another.

`Promise.all()` rejects when one of its input Promises rejects, but it does not automatically cancel the other operations.

# 🗁 Concurrency Pattern

Concurrency means managing multiple operations during overlapping periods.

It does not necessarily mean executing multiple JavaScript instructions simultaneously.

Node.js can handle many asynchronous operations while the main JavaScript thread continues processing available work.

Example:

```javascript
async function processRequest() {
  const userPromise = fetchUser();
  const productPromise = fetchProducts();
  const orderPromise = fetchOrders();

  const [user, products, orders] = await Promise.all([
    userPromise,
    productPromise,
    orderPromise,
  ]);

  return {
    user,
    products,
    orders,
  };
}
```

The three operations can make progress concurrently.

**Concurrency vs Parallelism**

| Feature | Concurrency | Parallelism |
| --- | --- | --- |
| Meaning | Managing overlapping operations | Executing operations simultaneously |
| Execution | May be interleaved | Multiple execution units work at once |
| Node.js example | Concurrent asynchronous I/O | Worker Threads |
| Main benefit | Efficient coordination | CPU execution across multiple cores |

Node.js supports both concurrency and parallelism through different runtime mechanisms.

# 🗁 Sequential vs Concurrent Execution

Consider three independent asynchronous operations.

**Sequential Execution**

```javascript
async function loadData() {
  const users = await fetchUsers();
  const products = await fetchProducts();
  const orders = await fetchOrders();

  return {
    users,
    products,
    orders,
  };
}
```

Each operation waits for the previous one.

If each operation takes approximately one second, the total duration may be around three seconds.

**Concurrent Execution**

```javascript
async function loadData() {
  const [users, products, orders] = await Promise.all([
    fetchUsers(),
    fetchProducts(),
    fetchOrders(),
  ]);

  return {
    users,
    products,
    orders,
  };
}
```

The operations run concurrently.

If each operation takes approximately one second, the total duration may be close to one second, depending on network conditions and other factors.

Choose the execution pattern based on dependencies between operations.

# 🗁 Task Scheduling Pattern

Node.js provides different mechanisms for scheduling work.

Common scheduling APIs include:

* `process.nextTick()`
* `queueMicrotask()`
* `setTimeout()`
* `setInterval()`
* `setImmediate()`

Example:

```javascript
console.log("Start");

process.nextTick(() => {
  console.log("Next tick");
});

queueMicrotask(() => {
  console.log("Microtask");
});

setTimeout(() => {
  console.log("Timer");
}, 0);

setImmediate(() => {
  console.log("Immediate");
});

console.log("End");
```

The synchronous statements execute first.

The next-tick queue and microtask queue are processed at Node.js scheduling checkpoints. Timers and `setImmediate()` callbacks are handled through Event Loop phases.

Do not rely on a universal ordering between a zero-delay timer and `setImmediate()` when both are scheduled from top-level code. Their relative execution can vary with the execution context and runtime conditions.

Use the scheduling mechanism that matches the intended behavior.

# 🗁 Stream-Based Processing Pattern

Streams process data incrementally rather than requiring the entire dataset to be loaded into memory.

This makes streams useful for large files, network communication, and data transformation.

Example:

```javascript
import { createReadStream } from "node:fs";

const stream = createReadStream("./large-file.txt", {
  encoding: "utf8",
});

stream.on("data", (chunk) => {
  console.log("Received chunk:", chunk.length);
});

stream.on("end", () => {
  console.log("Reading completed");
});

stream.on("error", (error) => {
  console.error(error);
});
```

Instead of reading the entire file into memory, Node.js delivers data in chunks.

**Advantages**

* Lower memory consumption for large datasets.
* Supports incremental processing.
* Works naturally with network streams.
* Supports backpressure mechanisms.

Streams are particularly useful for file uploads, downloads, and data pipelines.

# 🗁 Backpressure Pattern

Backpressure is a mechanism for preventing a fast data producer from overwhelming a slower consumer.

For example, a readable stream might produce data faster than a writable stream can process it.

Node.js streams provide backpressure mechanisms to coordinate the producer and consumer.

A writable stream's `.write()` method returns:

* `true` when the producer can continue writing without waiting for the writable buffer to drain.
* `false` when the producer should wait for the `drain` event before continuing.

Example:

```javascript
import { createReadStream, createWriteStream } from "node:fs";

const source = createReadStream("./input.txt");

const destination = createWriteStream("./output.txt");

source.pipe(destination);

destination.on("finish", () => {
  console.log("File copied successfully");
});

destination.on("error", (error) => {
  console.error(error);
});
```

The `.pipe()` method coordinates flow and backpressure between compatible streams.

For more complex pipelines, prefer the `pipeline()` utility, which also provides centralized error handling.

# 🗁 Worker-Based Execution Pattern

Node.js executes JavaScript on its main thread by default.

CPU-intensive JavaScript operations can prevent the Event Loop from processing other work.

Worker Threads provide additional JavaScript execution threads within the same process.

Example:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker(
  `
    const { parentPort } = require("node:worker_threads");

    let result = 0;

    for (let i = 0; i < 1_000_000; i++) {
      result += i;
    }

    parentPort.postMessage(result);
  `,
  { eval: true }
);

worker.on("message", (result) => {
  console.log("Worker result:", result);
});

worker.on("error", (error) => {
  console.error(error);
});
```

The worker performs the calculation independently of the main JavaScript thread.

**Common Use Cases**

* CPU-intensive calculations.
* Image processing.
* Data transformation.
* Computational workloads.
* Parallel processing tasks.

Creating a new worker for every small task can introduce unnecessary overhead. Production applications commonly use worker pools.

# 🗁 Child Process Pattern

The `node:child_process` module allows an application to start additional operating system processes.

This is useful when a task needs process-level isolation or requires running an external program.

Example:

```javascript
import { execFile } from "node:child_process";

execFile("node", ["--version"], (error, stdout, stderr) => {
  if (error) {
    console.error(error);
    return;
  }

  if (stderr) {
    console.error(stderr);
  }

  console.log(stdout);
});
```

Use `execFile()` when you want to execute a program with a specific argument list without invoking a shell by default.

For untrusted input, avoid constructing shell command strings. Prefer argument-based APIs and validate all inputs.

# 🗁 Resource Management Pattern

Node.js applications use resources such as:

* File descriptors.
* Database connections.
* Network sockets.
* Timers.
* Worker Threads.
* Child processes.
* Streams.

Resources should be released when they are no longer needed.

Example:

```javascript
import { open } from "node:fs/promises";

async function readFileContent() {
  const file = await open("./data.txt", "r");

  try {
    return await file.readFile("utf8");
  } finally {
    await file.close();
  }
}

readFileContent()
  .then(console.log)
  .catch(console.error);
```

The `finally` block ensures that the file handle is closed after the operation completes or fails.

**Important Practices**

* Close files after use.
* Release database connections.
* Remove unnecessary event listeners.
* Clear timers when they are no longer needed.
* Terminate workers when appropriate.
* Close network connections.
* Avoid retaining large objects unnecessarily.

# 🗁 Graceful Shutdown Pattern

Graceful shutdown allows a Node.js application to stop accepting new work and finish or safely terminate existing operations before exiting.

This is particularly important for HTTP servers, database connections, and background workers.

A shutdown may be triggered by signals such as `SIGINT` or `SIGTERM`.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.end("Hello from Node.js");
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});

let shuttingDown = false;

function shutdown(signal) {
  if (shuttingDown) {
    return;
  }

  shuttingDown = true;

  console.log(`Received ${signal}. Shutting down...`);

  server.close((error) => {
    if (error) {
      console.error("Server shutdown failed:", error);
      process.exitCode = 1;
    }

    console.log("Server closed");
  });
}

process.on("SIGINT", () => shutdown("SIGINT"));
process.on("SIGTERM", () => shutdown("SIGTERM"));
```

`server.close()` stops accepting new connections and waits for existing connections to finish.

Production applications should also coordinate shutdown of database pools, message consumers, background workers, and other resources.

A shutdown timeout is often useful to prevent a process from remaining alive indefinitely.

# 🗁 Avoid Blocking the Event Loop

Node.js relies on the Event Loop to process JavaScript callbacks and coordinate asynchronous work.

Long-running synchronous operations can prevent other callbacks from executing.

Example of blocking code:

```javascript
console.log("Start");

const start = Date.now();

while (Date.now() - start < 5000) {
  // Blocks the JavaScript thread for approximately five seconds.
}

console.log("Finished");
```

During the blocking loop, the main JavaScript thread cannot process timers, incoming application callbacks, or other scheduled JavaScript work.

**Better Approach**

For CPU-intensive tasks:

* Use Worker Threads.
* Split work into smaller batches.
* Yield to the Event Loop when appropriate.
* Consider moving expensive computation to a separate service.

For I/O operations:

* Prefer asynchronous APIs.
* Avoid synchronous filesystem operations in request handlers.
* Use streams for large datasets.

# 🗁 Runtime Patterns in Web Servers

A typical Node.js web server combines several runtime patterns.

For example:

```javascript
import http from "node:http";
import { readFile } from "node:fs/promises";

const server = http.createServer(async (request, response) => {
  try {
    if (request.url === "/") {
      response.writeHead(200, {
        "Content-Type": "text/plain",
      });

      response.end("Welcome to Node.js");
      return;
    }

    if (request.url === "/data") {
      const data = await readFile("./data.json", "utf8");

      response.writeHead(200, {
        "Content-Type": "application/json",
      });

      response.end(data);
      return;
    }

    response.writeHead(404, {
      "Content-Type": "text/plain",
    });

    response.end("Not Found");
  } catch (error) {
    console.error(error);

    if (!response.headersSent) {
      response.writeHead(500, {
        "Content-Type": "text/plain",
      });
    }

    if (!response.destroyed) {
      response.end("Internal Server Error");
    }
  }
});

server.listen(3000, () => {
  console.log("Server listening on port 3000");
});
```

This example demonstrates:

* Event-driven request handling.
* Non-blocking filesystem access.
* Async/await.
* Error handling.
* HTTP response management.

These patterns form the foundation of larger backend frameworks such as Express and NestJS.

# 🗁 Choosing the Right Runtime Pattern

Different runtime problems require different approaches.

| Requirement | Recommended Pattern |
| --- | --- |
| React to application events | EventEmitter |
| Perform asynchronous I/O | Non-blocking APIs |
| Handle asynchronous results | Promises |
| Write readable asynchronous code | Async/await |
| Run independent operations concurrently | Promise.all() |
| Process large files | Streams |
| Handle data flow efficiently | Backpressure |
| Execute CPU-intensive JavaScript | Worker Threads |
| Run external programs | Child Processes |
| Coordinate application termination | Graceful shutdown |
| Prevent long-running tasks from blocking requests | Task batching or Workers |
| Manage resources safely | Cleanup and lifecycle management |

# 🗁 Common Runtime Mistakes

**Blocking the Event Loop**

Running expensive synchronous operations inside request handlers can make the application unresponsive.

**Using Sequential Awaits for Independent Operations**

Waiting for independent operations one at a time can unnecessarily increase response time.

**Ignoring Promise Rejections**

Uncaught asynchronous failures can cause unexpected application behavior.

**Creating Too Many Workers**

Workers have startup and communication overhead. Use them when the workload justifies the cost.

**Ignoring Backpressure**

Writing data faster than a consumer can process it can cause excessive buffering and memory consumption.

**Failing to Release Resources**

Unclosed files, sockets, database connections, and listeners can cause resource exhaustion.

**Using process.exit() Unnecessarily**

Immediate termination can interrupt pending operations and lose buffered output.

**Overusing process.nextTick()**

Excessive next-tick scheduling can prevent the Event Loop from progressing.

# 🗁 Best Practices

* Prefer asynchronous APIs for I/O operations.
* Use async/await for readable Promise-based workflows.
* Run independent asynchronous operations concurrently when appropriate.
* Keep CPU-intensive work away from the main Event Loop thread.
* Use streams for large or continuous data.
* Respect backpressure.
* Handle errors at appropriate application boundaries.
* Release resources after use.
* Avoid unnecessary timers and event listeners.
* Implement graceful shutdown for long-running services.
* Measure performance before introducing optimization complexity.
* Choose runtime patterns based on actual workload requirements.

# 🗁 Practical Exercises

* Build an event-driven application using EventEmitter.
* Read a file using callback-based APIs.
* Read the same file using Promises.
* Rewrite the Promise example using async/await.
* Compare sequential and concurrent execution.
* Build a small HTTP server using the built-in `node:http` module.
* Process a large file using streams.
* Copy a file using `pipe()`.
* Implement a batch-processing function using `setImmediate()`.
* Execute a CPU-intensive task using Worker Threads.
* Run an external command using `child_process`.
* Create a resource cleanup example using `try/finally`.
* Implement graceful shutdown using `SIGINT` and `SIGTERM`.
* Investigate how synchronous CPU-intensive code affects HTTP response times.
* Compare memory usage when reading a large file normally versus using streams.

# 🗁 Key Takeaways

* Runtime patterns provide reusable approaches for managing Node.js execution.
* Node.js uses event-driven programming and non-blocking I/O extensively.
* Callbacks, Promises, and async/await are different ways to manage asynchronous operations.
* Concurrency allows multiple operations to make progress during overlapping periods.
* Parallelism involves simultaneous execution through multiple execution units.
* Streams process data incrementally and support backpressure.
* Worker Threads are useful for CPU-intensive JavaScript tasks.
* Child Processes provide process-level execution and isolation.
* Resource management prevents leaks and resource exhaustion.
* Graceful shutdown helps applications terminate safely.
* Avoid blocking the Event Loop to maintain application responsiveness.
