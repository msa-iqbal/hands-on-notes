# Introduction to Node.js

Node.js is an open-source, cross-platform JavaScript runtime environment that allows developers to execute JavaScript outside web browsers.

It enables JavaScript developers to build backend applications, HTTP servers, REST APIs, command-line tools, automation scripts, and real-time applications.

Node.js is built on Google's V8 JavaScript engine and uses an event-driven, non-blocking I/O model that makes it particularly effective for I/O-intensive applications.

# 🗁 What Is Node.js?

JavaScript was originally designed to run inside web browsers. Browser environments provide APIs for interacting with web pages, handling user events, making network requests, and manipulating the DOM.

Node.js extends JavaScript beyond the browser by providing a runtime environment with APIs for interacting with the operating system and network resources.

For example, Node.js allows JavaScript applications to:

* Read and write files.
* Create HTTP servers.
* Communicate with databases.
* Handle network connections.
* Execute operating system processes.
* Work with environment variables.
* Perform cryptographic operations.
* Process large amounts of data using streams.
* Build command-line applications.

Node.js does not introduce a completely new programming language. It provides a runtime environment and additional APIs for executing JavaScript.

# 🗁 History of Node.js

Node.js was initially created by Ryan Dahl and released in 2009.

Its development was motivated by the need for a more efficient approach to handling large numbers of concurrent connections using non-blocking I/O.

Important historical milestones:

* **2009:** Ryan Dahl introduced Node.js.
* **2010:** npm was introduced as the package manager for Node.js.
* **2011:** Node.js gained broader adoption and support across operating systems.
* **2015:** The Node.js Foundation was established.
* **2019:** The Node.js Foundation and JS Foundation combined under the OpenJS Foundation.
* **Today:** Node.js continues to evolve with improvements to its runtime, APIs, security, performance, and developer tooling.

Node.js is maintained as an open-source project by contributors and organizations within the JavaScript ecosystem.

# 🗁 Node.js Is a Runtime, Not a Framework

A common misconception is that Node.js is a backend framework.

Node.js is a runtime environment, whereas Express.js and NestJS are frameworks built to simplify application development.

| Technology | Category | Purpose |
| --- | --- | --- |
| JavaScript | Programming language | Defines application logic |
| TypeScript | Programming language | Adds static typing to JavaScript |
| Node.js | Runtime environment | Executes JavaScript outside browsers |
| V8 | JavaScript engine | Compiles and executes JavaScript |
| Express.js | Web framework | Simplifies HTTP server and API development |
| NestJS | Backend framework | Provides structured application architecture |
| npm | Package manager | Installs and manages dependencies |

For example, Node.js provides the built-in `node:http` module for creating HTTP servers.

Express.js provides a higher-level interface for routing, middleware, and request handling.

# 🗁 How Node.js Executes JavaScript

Node.js uses the V8 JavaScript engine to execute JavaScript code.

A simplified execution flow:

```text
JavaScript Source Code
          |
          v
     Node.js Runtime
          |
          v
      V8 Engine
          |
          v
  JavaScript Execution
          |
          v
     Program Output
```

The runtime also provides APIs that allow JavaScript code to interact with system resources.

For example:

```javascript
console.log("Hello from Node.js");
```

When this program runs:

* Node.js loads the JavaScript file.
* V8 parses and executes the JavaScript.
* The `console` API writes the output.
* The process exits when no additional work keeps it alive.

Execution is more complex for asynchronous applications because Node.js coordinates JavaScript execution with the event loop and operating system.

These runtime internals are covered in the upcoming topics.

# 🗁 Node.js Architecture Components

Understanding the major components helps explain how Node.js handles application execution.

**V8 JavaScript Engine**

V8 is the JavaScript engine used by Node.js.

Its responsibilities include:

* Parsing JavaScript source code.
* Compiling JavaScript into executable machine code.
* Executing JavaScript.
* Managing JavaScript memory.
* Performing garbage collection.

V8 is also used by Chromium-based browsers.

**Node.js APIs**

Node.js provides built-in modules and APIs that allow JavaScript applications to interact with system resources.

Examples:

```javascript
import fs from "node:fs";
import path from "node:path";
import http from "node:http";
import crypto from "node:crypto";
```

These modules provide functionality for filesystem operations, path manipulation, HTTP communication, and cryptographic operations.

**libuv**

libuv is a multi-platform C library used by Node.js to provide important runtime functionality.

Its responsibilities include:

* Event loop implementation.
* Asynchronous I/O abstraction.
* Thread pool management.
* Operating system integration.
* Certain asynchronous networking and filesystem operations.

**Event Loop**

The event loop coordinates asynchronous operations and executes callbacks when their associated work is ready.

It allows Node.js to handle many I/O operations without requiring a separate JavaScript thread for every connection.

**Thread Pool**

libuv maintains a worker thread pool for certain operations that cannot be efficiently handled through the operating system's asynchronous interfaces.

Examples include:

* Some filesystem operations.
* Certain cryptographic operations.
* Some DNS operations.

The thread pool is separate from the main JavaScript execution thread.

# 🗁 What Makes Node.js Different?

Node.js is particularly known for its event-driven architecture and non-blocking I/O model.

Consider a traditional blocking approach:

```javascript
const result = performDatabaseOperation();

console.log(result);
```

If `performDatabaseOperation()` blocks the execution thread while waiting for a database response, subsequent JavaScript execution cannot proceed on that thread.

With an asynchronous approach:

```javascript
async function main() {
  const result = await performDatabaseOperation();

  console.log(result);
}

main();
```

The asynchronous operation can wait for the database response without blocking the main JavaScript thread in the same way as a synchronous blocking operation.

The `await` expression pauses the execution of the current async function until the Promise settles, but it does not block the entire JavaScript thread.

This distinction is fundamental to understanding Node.js.

# 🗁 Node.js and Non-Blocking I/O

I/O stands for Input/Output.

Examples include:

* Reading a file.
* Writing a file.
* Querying a database.
* Sending an HTTP request.
* Receiving network data.
* Communicating with external services.

In a non-blocking I/O model, an application can initiate an operation and continue executing other work while the operation is being completed.

Example using asynchronous filesystem operations:

```javascript
import fs from "node:fs";

console.log("Start");

fs.readFile("example.txt", "utf8", (error, data) => {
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
File contents...
```

The file-reading operation is initiated without synchronously blocking the JavaScript thread.

When the operation completes, its callback is scheduled for execution.

This is one of the foundations of Node.js asynchronous programming.

# 🗁 Node.js Is Single-Threaded

Node.js is often described as single-threaded because application JavaScript normally executes on a main JavaScript thread.

However, this description requires some clarification.

A Node.js process can involve multiple threads:

* Main JavaScript thread.
* libuv worker threads.
* V8 internal threads.
* Worker threads created by the application.

The main JavaScript execution thread runs JavaScript callbacks and application code.

Other threads can perform certain operations independently.

Therefore, Node.js is not entirely single-threaded. Its primary JavaScript execution model is single-threaded, while the runtime uses additional threads for specific tasks.

# 🗁 Node.js vs Traditional Thread-Per-Request Servers

A traditional server architecture may assign a dedicated thread to each incoming request.

Node.js generally uses an event-driven approach in which the main JavaScript thread coordinates many concurrent connections.

| Comparison | Thread-Per-Request Model | Node.js Event-Driven Model |
| --- | --- | --- |
| Request handling | Often uses a dedicated thread | Uses event-driven callbacks |
| I/O operations | May block a request thread | Commonly uses non-blocking I/O |
| Concurrency | Often managed through threads | Managed through the event loop and asynchronous operations |
| Memory overhead | Can increase with thread count | Often lower for large numbers of I/O connections |
| CPU-intensive work | Can use multiple threads | CPU-heavy JavaScript can block the main thread unless offloaded |
| Best suited for | Depends on implementation | I/O-intensive workloads |

This is a conceptual comparison. Actual server architectures vary, and modern thread-based servers can also use asynchronous I/O.

# 🗁 Advantages of Node.js

**JavaScript Across the Stack**

Developers can use JavaScript for frontend and backend development.

**Large Package Ecosystem**

npm provides access to a large ecosystem of reusable packages.

**Non-Blocking I/O**

Node.js can efficiently coordinate many concurrent I/O operations.

**Event-Driven Architecture**

Applications can respond to events without continuously blocking execution while waiting for I/O.

**Cross-Platform Compatibility**

Node.js applications can run on supported Windows, Linux, and macOS environments.

**Real-Time Capabilities**

Node.js is suitable for applications that need persistent connections and real-time communication.

**Rapid Development**

Its ecosystem and lightweight server capabilities make it practical for building APIs and backend services.

# 🗁 Limitations of Node.js

Node.js is not the ideal solution for every workload.

**CPU-Intensive JavaScript**

Long-running CPU-intensive operations can block the main JavaScript thread and delay other callbacks.

Examples include:

* Large computational algorithms.
* Complex image processing.
* Heavy data transformations.
* Computational simulations.

Solutions may include:

* Worker threads.
* Separate processes.
* Dedicated processing services.
* External compute systems.

**Asynchronous Complexity**

Applications that use callbacks, Promises, and concurrent operations require careful error handling and execution management.

**Dependency Management**

Large dependency trees can introduce security, maintenance, and compatibility challenges.

**Memory Management**

Poorly designed applications can consume excessive memory through memory leaks, unnecessary object retention, and inefficient data processing.

**Not Automatically Faster**

Node.js does not guarantee better performance than other runtimes. Performance depends on workload characteristics, implementation, infrastructure, and architecture.

# 🗁 When Should You Use Node.js?

Node.js is a strong choice for:

* REST APIs.
* GraphQL APIs.
* Real-time chat applications.
* Notification systems.
* Streaming services.
* Microservices.
* Backend-for-Frontend services.
* Command-line tools.
* Automation applications.
* Network-intensive applications.

Node.js may require additional architecture or a different execution environment for workloads dominated by intensive CPU calculations.

# 🗁 Your First Node.js Program

Create a file named `app.js`:

```javascript
console.log("Welcome to Node.js!");

const application = {
  name: "Hands-on-Notes",
  type: "Backend Learning",
  runtime: "Node.js",
};

console.log(application);
```

Run it:

```bash
node app.js
```

Expected output:

```text
Welcome to Node.js!
{
  name: 'Hands-on-Notes',
  type: 'Backend Learning',
  runtime: 'Node.js'
}
```

Try modifying the application object and printing different values.

# 🗁 Practical Exercises

Complete these exercises to reinforce the concepts:

* Explain the difference between JavaScript and Node.js.
* Explain why Node.js is called a runtime environment.
* Identify the responsibilities of V8 and libuv.
* Explain the purpose of the event loop.
* Describe the difference between blocking and non-blocking I/O.
* Explain why Node.js is described as single-threaded.
* Identify situations where Node.js is a suitable choice.
* Create and execute a basic Node.js application.
* Build a small application that reads a file asynchronously.
* Create a basic HTTP server using the built-in HTTP module.

# 🗁 Key Takeaways

* Node.js is a JavaScript runtime environment, not a programming language or web framework.
* It uses Google's V8 JavaScript engine.
* libuv provides the event loop, asynchronous I/O abstractions, and thread pool functionality.
* Node.js follows an event-driven, non-blocking I/O model.
* Application JavaScript normally executes on a main JavaScript thread.
* The runtime can use additional threads for specific operations.
* Node.js is particularly suitable for I/O-intensive and network-oriented applications.
* CPU-intensive operations require careful execution management to avoid blocking the main JavaScript thread.
