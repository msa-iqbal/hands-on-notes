# Node.js Runtime

The Node.js runtime is the execution environment responsible for running JavaScript applications outside web browsers.

It combines the V8 JavaScript engine, Node.js APIs, libuv, and operating system functionality to execute application code and manage asynchronous operations.

Understanding the runtime is essential for building efficient backend applications because it explains how JavaScript executes, how asynchronous operations work, and how Node.js interacts with system resources.

# 🗁 What Is a Runtime Environment?

A runtime environment provides the components and services required to execute a program.

For JavaScript, the runtime environment determines which APIs and capabilities are available to application code.

For example:

**Browser Runtime**

A browser provides APIs such as:

* `window`
* `document`
* `localStorage`
* `fetch`
* `setTimeout`
* DOM events

**Node.js Runtime**

Node.js provides APIs such as:

* `process`
* `Buffer`
* `node:fs`
* `node:path`
* `node:http`
* `node:crypto`
* `node:stream`
* `setTimeout`
* `setImmediate`

The JavaScript language is shared, but the available runtime APIs are different.

# 🗁 Main Components of the Node.js Runtime

Node.js consists of several components that work together.

```text
              Node.js Application
                       |
                       v
              JavaScript Source
                       |
                       v
                Node.js Runtime
                       |
          +------------+------------+
          |            |            |
          v            v            v
       V8 Engine   Node.js APIs   Runtime Bindings
          |            |            |
          v            +------+-----+
    JavaScript                |
    Execution                 v
                            libuv
                              |
                 +------------+------------+
                 |            |            |
                 v            v            v
             Event Loop   Thread Pool   OS APIs
                 |
                 v
          Callback Execution
```

The main components are:

* V8 JavaScript engine.
* Node.js core APIs.
* Node.js C/C++ bindings.
* libuv.
* Event loop.
* Thread pool.
* Operating system interfaces.

# 🗁 V8 JavaScript Engine

V8 is Google's open-source JavaScript engine.

It is responsible for executing JavaScript code.

Its major responsibilities include:

* Parsing JavaScript source code.
* Generating internal representations of code.
* Compiling JavaScript into machine code.
* Executing JavaScript.
* Managing JavaScript memory.
* Performing garbage collection.

V8 uses techniques such as just-in-time compilation to optimize JavaScript execution.

Example:

```javascript
const name = "Node.js";

function greet(value) {
  return `Hello, ${value}!`;
}

console.log(greet(name));
```

V8 executes the JavaScript logic and produces the result.

V8 does not independently provide Node.js filesystem or HTTP functionality. Node.js integrates V8 with additional APIs and runtime components.

# 🗁 Node.js Core APIs

Node.js provides built-in modules that allow JavaScript applications to interact with system resources.

Examples:

| Module | Responsibility |
| --- | --- |
| `node:fs` | Filesystem operations |
| `node:path` | File and directory path manipulation |
| `node:http` | HTTP servers and clients |
| `node:crypto` | Cryptographic functionality |
| `node:events` | Event-driven programming |
| `node:stream` | Streaming data processing |
| `node:buffer` | Binary data handling |
| `node:child_process` | Creating child processes |
| `node:os` | Operating system information |

Example:

```javascript
import fs from "node:fs";

fs.readFile("example.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});
```

The `node:fs` module provides filesystem functionality through Node.js APIs.

Some asynchronous APIs use libuv and operating system facilities internally.

# 🗁 Node.js Bindings

Node.js uses C and C++ components to connect JavaScript APIs with lower-level runtime functionality.

These bindings allow JavaScript applications to use capabilities implemented outside the JavaScript language.

For example, when application code calls a filesystem API, Node.js connects the JavaScript-facing API to its underlying native implementation.

This integration makes it possible to use operating system functionality without implementing everything directly in JavaScript.

# 🗁 What Is libuv?

libuv is a cross-platform C library used by Node.js.

It provides important runtime capabilities, including:

* Event loop implementation.
* Asynchronous I/O abstractions.
* Thread pool management.
* Timer handling.
* Operating system integration.
* Networking support.

libuv helps Node.js provide consistent asynchronous behavior across different operating systems.

For example, filesystem operations may use libuv's worker thread pool, while network operations commonly rely on operating system readiness notification mechanisms.

# 🗁 The Event Loop

The event loop is one of the most important components of Node.js.

It coordinates asynchronous operations and determines when their callbacks can execute.

The event loop allows Node.js to handle many concurrent operations without creating a separate JavaScript thread for every request.

Consider this example:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timer completed");
}, 1000);

console.log("End");
```

Expected output:

```text
Start
End
Timer completed
```

Explanation:

* Node.js executes `console.log("Start")`.
* The timer is registered.
* JavaScript continues executing.
* Node.js executes `console.log("End")`.
* After the timer becomes eligible, its callback executes through the event loop.

The timer does not block the JavaScript thread while waiting.

The detailed event loop phases are covered in the dedicated runtime topics.

# 🗁 Node.js Thread Pool

libuv provides a worker thread pool for operations that need to execute outside the main JavaScript thread.

Some operations can use this pool, including:

* Asynchronous filesystem operations.
* Certain cryptographic operations.
* Some DNS operations.
* Certain compression operations.

Example:

```javascript
import { pbkdf2 } from "node:crypto";

pbkdf2(
  "password",
  "salt",
  100000,
  64,
  "sha512",
  (error, derivedKey) => {
    if (error) {
      console.error(error);
      return;
    }

    console.log(derivedKey.toString("hex"));
  }
);

console.log("Other JavaScript work continues");
```

The asynchronous `pbkdf2` operation can use the libuv thread pool while the main JavaScript thread continues executing other code.

The default libuv thread pool size is four.

It can be configured using the `UV_THREADPOOL_SIZE` environment variable before the process starts.

Increasing the thread pool size does not automatically improve application performance. The workload, CPU resources, memory, and contention must be considered.

# 🗁 Main Thread vs Worker Threads

The main JavaScript thread executes the application's ordinary JavaScript code.

Node.js also supports worker threads for CPU-intensive JavaScript operations.

| Feature | Main JavaScript Thread | Worker Thread |
| --- | --- | --- |
| Purpose | Normal application execution | Parallel JavaScript execution |
| JavaScript execution | Yes | Yes |
| Event loop | Yes | Yes, independently |
| JavaScript memory | Main isolate | Separate isolate |
| Communication | Direct execution | Messages and shared memory |
| Typical use | HTTP requests and application logic | CPU-intensive calculations |

Example using worker threads:

```javascript
import { Worker } from "node:worker_threads";

const worker = new Worker(
  `
    const { parentPort } = require("node:worker_threads");

    let result = 0;

    for (let index = 0; index < 1_000_000_000; index++) {
      result += index;
    }

    parentPort.postMessage(result);
  `,
  { eval: true }
);

worker.on("message", (result) => {
  console.log("Worker result:", result);
});

worker.on("error", (error) => {
  console.error("Worker failed:", error);
});

worker.on("exit", (code) => {
  console.log("Worker exited:", code);
});
```

Worker threads are useful when CPU-intensive JavaScript calculations would otherwise block the main thread.

They are not automatically necessary for ordinary asynchronous I/O operations.

# 🗁 How Node.js Handles an Asynchronous Operation

Consider reading a file asynchronously:

```javascript
import fs from "node:fs";

console.log("A");

fs.readFile("example.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log("B", data);
});

console.log("C");
```

Possible output:

```text
A
C
B File contents...
```

Execution flow:

* Node.js executes `console.log("A")`.
* The filesystem operation is initiated.
* JavaScript continues executing.
* Node.js executes `console.log("C")`.
* The filesystem operation completes.
* Its callback becomes eligible for execution.
* The callback executes and prints the file contents.

The asynchronous filesystem operation does not synchronously block the main JavaScript thread.

# 🗁 Node.js Runtime vs JavaScript Engine

These terms are related but should not be confused.

| Feature | V8 | Node.js Runtime |
| --- | --- | --- |
| Category | JavaScript engine | Runtime environment |
| Executes JavaScript | Yes | Provides the environment for execution |
| Compiles JavaScript | Yes | Relies on V8 |
| Filesystem APIs | No built-in Node.js filesystem API | Yes |
| HTTP server APIs | No Node.js HTTP module | Yes |
| Event loop | Not the Node.js event loop | Uses libuv |
| Operating system integration | Not its primary responsibility | Provided through runtime components |

V8 executes JavaScript, while Node.js integrates V8 with APIs and runtime infrastructure.

# 🗁 Inspecting the Node.js Runtime

Node.js exposes several global objects and properties that help developers inspect the runtime.

**process**

The `process` object provides information about and control over the current Node.js process.

```javascript
console.log(process.version);
console.log(process.platform);
console.log(process.arch);
console.log(process.pid);
console.log(process.cwd());
```

**process.versions**

Displays versions of Node.js and its runtime dependencies.

```javascript
console.log(process.versions);
```

It can provide information about components such as:

* Node.js.
* V8.
* libuv.
* OpenSSL.

**process.memoryUsage()**

Displays memory usage information.

```javascript
console.log(process.memoryUsage());
```

**process.uptime()**

Returns the number of seconds the current process has been running.

```javascript
console.log(process.uptime());
```

**process.execPath**

Returns the absolute path of the executable used to start the current Node.js process.

```javascript
console.log(process.execPath);
```

These properties are useful for debugging and understanding the runtime environment.

# 🗁 Node.js Runtime Execution Example

Create a file named `runtime.js`:

```javascript
console.log("Node.js Runtime Information");

console.log("Node Version:", process.version);
console.log("V8 Version:", process.versions.v8);
console.log("Platform:", process.platform);
console.log("Architecture:", process.arch);
console.log("Process ID:", process.pid);
console.log("Working Directory:", process.cwd());
console.log("Executable:", process.execPath);

console.log("Memory Usage:");
console.log(process.memoryUsage());
```

Execute it:

```bash
node runtime.js
```

The output will contain information about your installed Node.js runtime and current process.

# 🗁 Important Runtime Concepts

| Concept | Explanation |
| --- | --- |
| Runtime | Environment required to execute a program |
| V8 | JavaScript engine used by Node.js |
| libuv | Library providing event loop and asynchronous I/O functionality |
| Event Loop | Coordinates asynchronous callback execution |
| Thread Pool | Executes certain operations outside the main JavaScript thread |
| Main Thread | Executes the application's ordinary JavaScript code |
| Worker Thread | Provides an additional JavaScript execution thread |
| Non-Blocking I/O | Allows execution to continue while I/O operations are pending |
| Core Modules | Built-in Node.js functionality |
| Garbage Collection | Reclaims memory occupied by unreachable objects |

# 🗁 Practical Exercises

Complete these exercises to understand the Node.js runtime:

* Explain the responsibilities of V8.
* Explain why Node.js requires libuv.
* Describe how Node.js connects JavaScript APIs to native functionality.
* Explain the difference between the event loop and thread pool.
* Identify operations that can use the libuv thread pool.
* Explain the difference between worker threads and libuv worker threads.
* Inspect the Node.js version using `process.version`.
* Display the V8 and libuv versions.
* Inspect memory usage using `process.memoryUsage()`.
* Create a program that performs asynchronous filesystem operations.
* Observe how synchronous and asynchronous execution differ.

# 🗁 Key Takeaways

* The Node.js runtime provides the environment required to execute JavaScript outside browsers.
* V8 parses, compiles, and executes JavaScript.
* Node.js core APIs provide access to filesystem, networking, cryptography, and other system functionality.
* Native bindings connect JavaScript-facing APIs to lower-level implementations.
* libuv provides the event loop, asynchronous I/O abstractions, and worker thread pool.
* The main JavaScript thread normally executes application JavaScript.
* Worker threads allow additional JavaScript execution for CPU-intensive tasks.
* Asynchronous I/O allows Node.js to coordinate many concurrent operations efficiently.
* Understanding runtime components helps developers write more predictable and performant backend applications.
