# Node.js Concurrency

Concurrency is an important concept in Node.js because backend applications frequently handle multiple operations at the same time.

A server may receive hundreds or thousands of requests while performing database queries, reading files, communicating with external APIs, and processing background tasks.

Node.js provides mechanisms that allow asynchronous operations to make progress without requiring JavaScript to block while waiting for I/O.

Understanding concurrency helps developers build applications that are responsive, scalable, and efficient.

# 🗁 What Is Concurrency?

Concurrency is the ability of a system to manage multiple tasks during overlapping periods.

Tasks do not necessarily execute simultaneously. Instead, the system coordinates their progress so that one task can make progress while another is waiting.

Example:

Imagine a backend application performing these operations:

* Retrieve user information from a database.
* Retrieve orders from another database query.
* Fetch product information from an external API.
* Read configuration from a file.

These operations may spend significant time waiting for I/O.

Rather than waiting for each operation to finish before starting another, Node.js can coordinate multiple asynchronous operations.

# 🗁 What Is Parallelism?

Parallelism means executing multiple operations simultaneously.

For example, a computer with multiple CPU cores can execute JavaScript workloads on separate worker threads or processes at the same time.

Parallelism is particularly useful for CPU-intensive workloads.

Examples include:

* Image processing.
* Video encoding.
* Large mathematical calculations.
* Data compression.
* Cryptographic computations.
* Processing large datasets.

Concurrency and parallelism are related but different concepts.

# 🗁 Concurrency vs Parallelism

| Concurrency | Parallelism |
| --- | --- |
| Multiple tasks make progress during overlapping periods | Multiple tasks execute simultaneously |
| Does not require multiple CPU cores | Typically uses multiple execution resources |
| Useful for coordinating asynchronous I/O | Useful for CPU-intensive workloads |
| Can operate on a single JavaScript event loop | Often uses multiple threads or processes |
| Focuses on task coordination | Focuses on simultaneous execution |

A Node.js application can be concurrent without executing JavaScript code in parallel.

It can also use worker threads or child processes to achieve parallel execution.

# 🗁 Understanding Node.js Concurrency

Node.js uses an event-driven, non-blocking I/O model.

Its main JavaScript execution environment typically runs application JavaScript on a single main thread.

When an asynchronous I/O operation is initiated, Node.js can delegate or register the operation with the appropriate runtime facilities.

While the operation is waiting, the event loop can continue processing other work.

When the operation completes, its associated callback or Promise continuation becomes eligible for execution.

Example:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer completed");
}, 1000);

console.log("End");
```

Output:

```text
Start
End
Timer completed
```

The timer does not block the main JavaScript thread.

# 🗁 The Event Loop and Concurrency

The event loop coordinates asynchronous work in Node.js.

Its responsibilities include:

* Processing scheduled callbacks.
* Handling completed I/O operations.
* Executing timer callbacks when eligible.
* Processing asynchronous continuation tasks.
* Coordinating event-driven application execution.

Example:

```javascript
function taskA() {
  console.log("Task A");
}

function taskB() {
  console.log("Task B");
}

console.log("Start");

setTimeout(taskA, 1000);

taskB();

console.log("End");
```

Output:

```text
Start
Task B
End
Task A
```

The synchronous code executes first.

The timer callback runs later when it becomes eligible.

# 🗁 Non-Blocking I/O

Non-blocking I/O allows the application to initiate an operation and continue executing other work while waiting for the result.

Example using Node.js filesystem APIs:

```javascript
import {
  readFile,
} from "node:fs";

console.log("Start");

readFile("message.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error.message);
    return;
  }

  console.log(data);
});

console.log("End");
```

Output:

```text
Start
End
File contents...
```

The application does not synchronously wait for the file-reading operation.

This model is useful for servers that need to handle many concurrent I/O operations.

# 🗁 Blocking vs Non-Blocking Operations

A blocking operation prevents the current JavaScript execution thread from continuing until the operation completes.

Example:

```javascript
import {
  readFileSync,
} from "node:fs";

console.log("Start");

const data = readFileSync(
  "message.txt",
  "utf8"
);

console.log(data);

console.log("End");
```

The next statement cannot execute until `readFileSync()` finishes.

A non-blocking alternative:

```javascript
import {
  readFile,
} from "node:fs/promises";

console.log("Start");

const data = await readFile(
  "message.txt",
  "utf8"
);

console.log(data);

console.log("End");
```

The second example suspends the current async function while the filesystem operation progresses.

Other JavaScript work can continue on the event loop.

| Blocking I/O | Non-Blocking I/O |
| --- | --- |
| Prevents the current thread from continuing | Allows other JavaScript work to proceed |
| Can reduce server responsiveness | Supports concurrent request handling |
| Uses synchronous APIs | Uses asynchronous APIs |
| Useful for some startup scripts and simple tools | Preferred for most server request processing |

# 🗁 Understanding libuv

libuv is a cross-platform C library used by Node.js to provide asynchronous I/O and event-loop functionality.

It helps Node.js coordinate operations involving:

* Event loops.
* Filesystem operations.
* Network I/O.
* Timers.
* Thread-pool tasks.
* Operating-system asynchronous facilities.

Some operations use operating-system mechanisms directly, while others use libuv's thread pool.

Understanding libuv helps explain why Node.js can handle many asynchronous operations despite application JavaScript commonly running on one main thread.

# 🗁 Understanding the libuv Thread Pool

libuv provides a worker thread pool for certain operations.

It is commonly used for:

* Filesystem operations.
* DNS lookup operations using `getaddrinfo`.
* Some cryptographic operations.
* Some compression operations.

The default thread-pool size is four threads.

The size can be configured using the `UV_THREADPOOL_SIZE` environment variable, subject to libuv's supported limits.

Example:

```bash
UV_THREADPOOL_SIZE=8 node server.js
```

This configures the thread pool to use eight worker threads.

The setting must be applied before the thread pool is initialized.

Important distinction:

Not every asynchronous Node.js operation uses the libuv thread pool.

For example, network sockets generally rely on operating-system readiness or completion mechanisms rather than consuming one thread-pool worker per connection.

# 🗁 Understanding Concurrency in Network Operations

Network operations are a major reason Node.js works well for I/O-intensive applications.

Example:

```javascript
async function getUsers() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  return response.json();
}

async function getPosts() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts"
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  return response.json();
}

const [users, posts] = await Promise.all([
  getUsers(),
  getPosts(),
]);

console.log(users.length);
console.log(posts.length);
```

Both requests are initiated before the application waits for the combined result.

While the network operations are pending, the event loop can continue processing other work.

# 🗁 Managing Concurrency with Promise.all()

`Promise.all()` is one of the simplest ways to coordinate independent asynchronous operations.

Example:

```javascript
async function loadDashboard(userId) {
  const [
    user,
    orders,
    notifications,
    settings,
  ] = await Promise.all([
    getUser(userId),
    getOrders(userId),
    getNotifications(userId),
    getSettings(userId),
  ]);

  return {
    user,
    orders,
    notifications,
    settings,
  };
}
```

All four operations are started without waiting for one another.

The returned Promise fulfills when all input Promises fulfill.

If one input rejects, the aggregate Promise rejects.

This does not automatically cancel the remaining operations.

# 🗁 Managing Partial Results with Promise.allSettled()

Sometimes an application should collect every result even when some operations fail.

Example:

```javascript
async function loadDashboard(userId) {
  const results = await Promise.allSettled([
    getUser(userId),
    getOrders(userId),
    getNotifications(userId),
    getSettings(userId),
  ]);

  return results;
}
```

Each result contains either:

* `status: "fulfilled"` and a `value`.
* `status: "rejected"` and a `reason`.

This is useful for optional data sources and reporting workflows.

# 🗁 Sequential vs Concurrent Execution

Consider three independent tasks.

Sequential execution:

```javascript
async function processTasks() {
  const user = await getUser();

  const orders = await getOrders();

  const products = await getProducts();

  return {
    user,
    orders,
    products,
  };
}
```

Each task starts after the previous task finishes.

Concurrent execution:

```javascript
async function processTasks() {
  const [
    user,
    orders,
    products,
  ] = await Promise.all([
    getUser(),
    getOrders(),
    getProducts(),
  ]);

  return {
    user,
    orders,
    products,
  };
}
```

The independent operations start together.

Concurrent execution can significantly reduce total waiting time.

However, if one operation depends on another, sequential execution is necessary.

# 🗁 Understanding CPU-Bound Operations

A CPU-bound operation spends most of its time performing calculations rather than waiting for I/O.

Example:

```javascript
function calculateSum() {
  let total = 0;

  for (let i = 0; i < 1_000_000_000; i++) {
    total += i;
  }

  return total;
}
```

This function performs synchronous JavaScript work.

Calling it on the main thread blocks the event loop until the calculation finishes.

During that period, the application cannot process other JavaScript callbacks on that thread.

This can make a web server unresponsive.

# 🗁 I/O-Bound vs CPU-Bound Operations

| I/O-Bound | CPU-Bound |
| --- | --- |
| Spends substantial time waiting for external operations | Spends substantial time executing computations |
| Examples: database queries and HTTP requests | Examples: image processing and large calculations |
| Benefits from asynchronous I/O | Benefits from parallel computation when appropriate |
| Often managed through Promises and the event loop | Often delegated to worker threads or processes |

The distinction helps determine which concurrency mechanism to use.

# 🗁 Understanding Worker Threads

Node.js provides the `worker_threads` module for executing JavaScript in separate threads.

Worker threads have their own JavaScript execution environments.

They are useful for CPU-intensive work that would otherwise block the main event loop.

Example worker file:

```javascript
// worker.js

import {
  parentPort,
  workerData,
} from "node:worker_threads";

function calculateSum(limit) {
  let total = 0;

  for (let i = 0; i < limit; i++) {
    total += i;
  }

  return total;
}

const result = calculateSum(workerData);

parentPort.postMessage(result);
```

Main application file:

```javascript
// main.js

import {
  Worker,
} from "node:worker_threads";

function runWorker(limit) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(
      new URL("./worker.js", import.meta.url),
      {
        workerData: limit,
      }
    );

    worker.once("message", resolve);

    worker.once("error", reject);

    worker.once("exit", (code) => {
      if (code !== 0) {
        reject(
          new Error(`Worker stopped with exit code ${code}`)
        );
      }
    });
  });
}

const result = await runWorker(1_000_000);

console.log(result);
```

The main thread starts a worker and receives its result through message passing.

This keeps the CPU-intensive calculation off the main JavaScript thread.

In production code, also consider worker termination, cancellation, message handling, and avoiding multiple rejection attempts in lifecycle handlers.

# 🗁 Worker Threads vs Main Thread

| Main Thread | Worker Thread |
| --- | --- |
| Runs the main application JavaScript | Runs JavaScript in a separate worker |
| Coordinates application execution | Executes delegated work |
| Handles the main event loop | Has its own event loop |
| Can become blocked by CPU-heavy work | Can perform CPU-heavy work independently |
| Communicates with workers through messages or shared memory | Communicates with the main thread through messages or shared memory |

Worker threads introduce additional memory and coordination overhead.

They are not automatically faster for small tasks.

# 🗁 Sharing Data Between Worker Threads

Worker threads can exchange data using message passing.

Example:

```javascript
// worker.js

import {
  parentPort,
} from "node:worker_threads";

parentPort.on("message", (message) => {
  const result = message.value * 2;

  parentPort.postMessage(result);
});
```

Main application:

```javascript
// main.js

import {
  Worker,
} from "node:worker_threads";

const worker = new Worker(
  new URL("./worker.js", import.meta.url)
);

worker.on("message", (result) => {
  console.log(result);

  worker.terminate();
});

worker.postMessage({
  value: 21,
});
```

Output:

```text
42
```

Worker messages normally use structured cloning.

For specialized workloads, Node.js also supports shared memory through `SharedArrayBuffer` and synchronization primitives such as `Atomics`.

Shared memory requires careful synchronization to avoid race conditions.

# 🗁 Understanding Child Processes

Node.js provides the `node:child_process` module for creating separate operating-system processes.

Child processes are useful for:

* Running shell commands.
* Executing external programs.
* Running separate application services.
* Isolating CPU-intensive tasks.
* Executing independent workloads.

Example:

```javascript
import {
  spawn,
} from "node:child_process";

const child = spawn("node", ["--version"]);

child.stdout.on("data", (data) => {
  console.log(data.toString());
});

child.stderr.on("data", (data) => {
  console.error(data.toString());
});

child.on("error", (error) => {
  console.error(error.message);
});

child.on("close", (code) => {
  console.log("Exit code:", code);
});
```

A child process has a separate process environment and memory space.

It communicates with the parent through mechanisms such as standard input, standard output, standard error, and IPC channels.

# 🗁 Worker Threads vs Child Processes

| Worker Threads | Child Processes |
| --- | --- |
| Run JavaScript in separate threads | Run separate operating-system processes |
| Share the same process | Have separate process memory spaces |
| Can use shared memory | Usually communicate through IPC or streams |
| Lower overhead for many CPU-bound JavaScript workloads | Greater process isolation |
| Useful for CPU-intensive JavaScript | Useful for external commands and process-level isolation |

Choose based on the workload and isolation requirements.

# 🗁 Understanding Race Conditions

A race condition occurs when the result of an operation depends on the timing or ordering of multiple operations.

Example:

```javascript
let balance = 100;

async function withdraw(amount) {
  const currentBalance = balance;

  await new Promise((resolve) => {
    setTimeout(resolve, 100);
  });

  if (currentBalance >= amount) {
    balance = currentBalance - amount;
  }
}

await Promise.all([
  withdraw(80),
  withdraw(80),
]);

console.log(balance);
```

Both operations may read the same initial balance before either updates it.

Both can then independently calculate a new balance.

This can produce an incorrect result.

This example illustrates a race condition caused by overlapping asynchronous operations.

# 🗁 Preventing Race Conditions

Several approaches can help prevent race conditions:

* Use database transactions.
* Use atomic database updates.
* Use locks or synchronization mechanisms.
* Avoid shared mutable state.
* Serialize operations when ordering matters.
* Use optimistic concurrency control.
* Apply unique constraints and appropriate isolation levels.

For financial operations, never rely only on application-level balance checks.

Use database transactions and atomic updates to preserve consistency.

# 🗁 Understanding Backpressure

Backpressure occurs when a producer generates data faster than a consumer can process it.

Example:

A service reads data from a large file and sends it to a slower network destination.

If data is produced too quickly, buffers can grow and consume excessive memory.

Node.js streams provide backpressure mechanisms to regulate data flow.

Example:

```javascript
import {
  createReadStream,
  createWriteStream,
} from "node:fs";

import {
  pipeline,
} from "node:stream/promises";

await pipeline(
  createReadStream("large-file.txt"),
  createWriteStream("copy.txt")
);
```

`pipeline()` coordinates the streams and propagates errors while respecting stream backpressure.

Backpressure is especially important for applications that process large files, network streams, and continuous data sources.

# 🗁 Understanding Concurrency Limits

Starting too many asynchronous operations simultaneously can overload external resources.

Example:

```javascript
const results = await Promise.all(
  users.map((user) => sendEmail(user))
);
```

If there are 100,000 users, this may start an enormous number of operations at once.

Possible consequences include:

* Database connection exhaustion.
* API rate-limit violations.
* Excessive memory usage.
* Network saturation.
* Service instability.

A concurrency limit restricts the number of operations that run simultaneously.

Example using a simple worker pool:

```javascript
async function mapWithConcurrency(
  items,
  limit,
  mapper
) {
  if (!Number.isInteger(limit) || limit < 1) {
    throw new RangeError(
      "Concurrency limit must be a positive integer"
    );
  }

  const results = new Array(items.length);
  let nextIndex = 0;

  async function worker() {
    while (true) {
      const index = nextIndex++;

      if (index >= items.length) {
        return;
      }

      results[index] = await mapper(items[index], index);
    }
  }

  const workerCount = Math.min(limit, items.length);

  await Promise.all(
    Array.from(
      { length: workerCount },
      () => worker()
    )
  );

  return results;
}
```

Usage:

```javascript
const results = await mapWithConcurrency(
  users,
  5,
  async (user) => {
    return sendEmail(user);
  }
);
```

At most five mapper operations are active at a time.

The returned array preserves the original input order.

If one operation rejects, the aggregate Promise rejects. Other active operations may continue, so cancellation or additional failure-management logic may be necessary for more advanced workloads.

# 🗁 Understanding Connection Pooling

Backend applications frequently use connection pools for databases and other external services.

A connection pool manages a reusable collection of connections.

Instead of creating a new connection for every operation, the application borrows an available connection and returns it when finished.

Benefits include:

* Reduced connection creation overhead.
* Controlled database concurrency.
* Better resource utilization.
* Predictable connection limits.
* Improved application stability.

Example concept:

```javascript
const pool = createDatabasePool({
  max: 10,
});

const result = await pool.query(
  "SELECT * FROM users"
);
```

The exact API depends on the database driver.

A pool limit also helps control how many database operations can execute concurrently.

# 🗁 Understanding Event Loop Blocking

Long-running synchronous JavaScript prevents the event loop from processing other callbacks.

Example:

```javascript
function blockEventLoop() {
  const start = Date.now();

  while (Date.now() - start < 5000) {
    // Intentionally block the event loop.
  }
}

console.log("Start");

blockEventLoop();

console.log("Finished");
```

During the five-second loop, the main JavaScript thread cannot process other scheduled callbacks.

For a backend server, this can delay incoming request handling, timers, and other JavaScript work.

Avoid long-running synchronous operations on the main event loop.

Use worker threads or separate processes for suitable CPU-intensive workloads.

# 🗁 Practical Concurrency Patterns

Common concurrency patterns include:

| Pattern | Purpose |
| --- | --- |
| Promise.all | Execute independent operations and require all to succeed |
| Promise.allSettled | Collect every operation's outcome |
| Promise.race | Use the first settled operation |
| Promise.any | Use the first fulfilled operation |
| Worker pool | Limit simultaneous task execution |
| Producer-consumer | Coordinate data production and processing |
| Connection pool | Reuse and limit external connections |
| Worker threads | Execute CPU-intensive JavaScript in parallel |
| Child processes | Run isolated operating-system processes |

Selecting the correct pattern depends on the workload, resource limits, and failure requirements.

# 🗁 Practical Exercises

* Execute multiple HTTP requests concurrently.
* Compare sequential awaits with `Promise.all()`.
* Collect partial results using `Promise.allSettled()`.
* Implement a concurrency limiter.
* Process a large array using a worker pool.
* Create a CPU-intensive task that blocks the event loop.
* Move that task into a worker thread.
* Send messages between the main thread and a worker.
* Execute an external command using `child_process.spawn()`.
* Create a database connection pool.
* Demonstrate a race condition using shared state.
* Prevent duplicate updates with database transactions.
* Build a producer-consumer workflow.
* Process a large file using streams and backpressure.
* Measure the effect of blocking the event loop.
* Build an API endpoint that retrieves multiple resources concurrently.

# 🗁 Key Takeaways

* Concurrency means coordinating multiple tasks whose execution periods overlap.
* Parallelism means executing multiple operations simultaneously.
* Node.js supports concurrency through its event-driven, non-blocking I/O architecture.
* The event loop coordinates JavaScript execution and asynchronous callbacks.
* libuv provides important runtime facilities for asynchronous I/O.
* Some operations use libuv's thread pool, while network I/O generally uses operating-system mechanisms.
* CPU-intensive synchronous JavaScript can block the main event loop.
* Worker threads enable parallel JavaScript execution.
* Child processes provide separate process-level isolation.
* Race conditions can occur when asynchronous operations access shared mutable state.
* Database transactions and atomic operations help preserve consistency.
* Backpressure prevents producers from overwhelming consumers.
* Concurrency limits protect external services and application resources.
* Connection pooling helps manage database concurrency.
* Choosing the right concurrency strategy improves backend performance and reliability.
