# Web Workers

Web Workers are browser APIs that allow JavaScript to execute in background threads independently of the main browser thread.

Normally, JavaScript running in a web page executes on the main thread, which is also responsible for important browser activities such as:

* Processing user interactions.
* Updating the DOM.
* Handling events.
* Calculating styles and layouts.
* Rendering and painting the page.

When JavaScript performs expensive computations on the main thread, it can block these activities and make the interface unresponsive.

Web Workers help solve this problem by moving computational tasks into separate threads.

Common use cases include:

* Processing large datasets.
* Performing complex calculations.
* Parsing large files.
* Image and data processing.
* Running background algorithms.
* Handling computationally intensive operations.

# 🗁 Main Thread vs Worker Thread

The main thread and worker thread execute JavaScript independently.

<text id="wkr-1"> </text>

```text
Browser
│
├── Main Thread
│   ├── DOM manipulation
│   ├── User interactions
│   ├── Event handling
│   └── UI rendering
│
└── Worker Thread
    ├── Background calculations
    ├── Data processing
    ├── File processing
    └── Message handling
```

The main thread communicates with a worker through message passing.

A worker cannot directly manipulate the page's DOM because it does not have access to the `window` or `document` objects.

# 🗁 Types of Web Workers

Browsers support several worker-related APIs.

| Worker type | Description |
| --- | --- |
| Dedicated Worker | Used by a single owning document or worker. |
| Shared Worker | Can be shared by multiple browsing contexts within the same origin and compatible storage partition. |
| Service Worker | Acts as an event-driven network and background intermediary for web applications. |

This document focuses on Dedicated Web Workers.

Shared Workers and Service Workers are covered separately.

# 🗁 Creating a Web Worker

A worker can be created using the `Worker` constructor.

```javascript
const worker = new Worker("./worker.js");
```

The JavaScript file runs in a separate worker context.

A worker script typically communicates with the main thread using `postMessage()` and message events.

**Main thread**

```javascript
const worker = new Worker("./worker.js");

worker.postMessage("Hello Worker!");

worker.addEventListener("message", (event) => {
  console.log("Message from worker:", event.data);
});
```

**worker.js**

```javascript
self.addEventListener("message", (event) => {
  console.log("Message from main thread:", event.data);

  self.postMessage("Hello Main Thread!");
});
```

The communication flow is:

```text
Main Thread
    │
    │ postMessage()
    ▼
Worker Thread
    │
    │ message event
    ▼
Process Data
    │
    │ postMessage()
    ▼
Main Thread
    │
    │ message event
    ▼
Receive Result
```

# 🗁 Worker Global Scope

A worker runs in its own global execution context.

Inside a worker, the global object is available through `self`.

```javascript
console.log(self);
```

In a Dedicated Worker, `self` refers to the worker's global scope.

Unlike the main browser thread, a worker does not have access to:

```javascript
window
document
```

However, workers can use several browser APIs, including:

* `fetch()`
* `XMLHttpRequest` in supported worker contexts.
* `setTimeout()` and `setInterval()`.
* `WebSocket`.
* `IndexedDB`.
* `Web Crypto`.
* `URL`.
* `TextEncoder` and `TextDecoder`.

API availability depends on the browser and execution context.

# 🗁 Sending Messages

Use `postMessage()` to send data between the main thread and worker.

**Main thread**

```javascript
const worker = new Worker("./worker.js");

worker.postMessage({
  type: "greeting",
  message: "Hello Worker!",
});
```

**worker.js**

```javascript
self.addEventListener("message", (event) => {
  const data = event.data;

  console.log(data.type);
  console.log(data.message);
});
```

The worker receives messages through the `message` event.

The received data is available through:

```javascript
event.data
```

You can send strings, numbers, arrays, objects, and other structured-cloneable values.

# 🗁 Returning Data from a Worker

Workers can send results back to the main thread using `self.postMessage()`.

**worker.js**

```javascript
self.addEventListener("message", (event) => {
  const number = event.data;

  const result = number * number;

  self.postMessage(result);
});
```

**Main thread**

```javascript
const worker = new Worker("./worker.js");

worker.addEventListener("message", (event) => {
  console.log("Result:", event.data);
});

worker.postMessage(10);
```

Output:

```text
Result: 100
```

This pattern is useful for moving computationally expensive operations away from the main thread.

# 🗁 Structured Clone Algorithm

Messages sent through `postMessage()` are generally copied using the structured clone algorithm.

This allows workers to exchange many JavaScript data types.

Examples include:

* Strings.
* Numbers.
* Booleans.
* Arrays.
* Plain objects.
* Dates.
* Maps and Sets.
* ArrayBuffers.
* Typed arrays.
* Blobs.

Functions and DOM nodes cannot be transferred through ordinary structured cloning.

```javascript
worker.postMessage({
  name: "John",
  age: 30,
  skills: ["JavaScript", "TypeScript"],
});
```

The receiving context gets a structured clone of the data rather than a reference to the original object.

# 🗁 Transferable Objects

Some objects support transferring ownership instead of copying their underlying data.

This can improve performance when working with large binary data.

Common transferable objects include:

* `ArrayBuffer`.
* `MessagePort`.
* `ImageBitmap`.
* `OffscreenCanvas`.

Example:

```javascript
const buffer = new ArrayBuffer(1024);

worker.postMessage(
  buffer,
  [buffer]
);
```

The second argument specifies the transferable objects.

After transferring an `ArrayBuffer`, the original buffer in the sending context is detached and can no longer be used normally.

You can also use the `transfer` option:

```javascript
worker.postMessage(buffer, {
  transfer: [buffer],
});
```

Use transferables when ownership can safely move between execution contexts and copying would be expensive.

# 🗁 Handling Worker Errors

Workers can encounter errors during script execution or message processing.

Listen for the `error` event on the main thread:

```javascript
const worker = new Worker("./worker.js");

worker.addEventListener("error", (event) => {
  console.error("Worker error:", event.message);
});
```

Workers can also report custom errors using `postMessage()`.

```javascript
self.addEventListener("message", (event) => {
  try {
    const result = performCalculation(event.data);

    self.postMessage({
      success: true,
      result,
    });
  } catch (error) {
    self.postMessage({
      success: false,
      error: error.message,
    });
  }
});

function performCalculation(value) {
  if (typeof value !== "number") {
    throw new Error("Expected a number.");
  }

  return value * value;
}
```

**Main thread**

```javascript
worker.addEventListener("message", (event) => {
  const response = event.data;

  if (response.success) {
    console.log(response.result);
  } else {
    console.error(response.error);
  }
});
```

For more complete error handling, also consider the worker's `messageerror` event, which indicates that a message could not be deserialized.

```javascript
worker.addEventListener("messageerror", () => {
  console.error("Unable to deserialize worker message.");
});
```

# 🗁 Terminating a Worker

A worker can be stopped from the main thread using `terminate()`.

```javascript
const worker = new Worker("./worker.js");

worker.terminate();
```

`terminate()` stops the worker immediately without allowing it to finish its current operations.

Alternatively, a worker can terminate itself using `self.close()`.

```javascript
self.close();
```

Use `self.close()` when the worker decides that it has completed its work.

For example:

```javascript
self.addEventListener("message", (event) => {
  if (event.data === "stop") {
    self.close();
  }
});
```

# 🗁 Inline Web Workers

Workers normally load JavaScript from a separate file.

However, you can create a worker from a Blob URL.

```javascript
const workerCode = `
  self.addEventListener("message", (event) => {
    self.postMessage(event.data * 2);
  });
`;

const blob = new Blob(
  [workerCode],
  { type: "text/javascript" }
);

const workerURL = URL.createObjectURL(blob);

const worker = new Worker(workerURL);

worker.addEventListener("message", (event) => {
  console.log(event.data);
});

worker.postMessage(10);
```

Output:

```text
20
```

After the worker has loaded its script, the object URL can be revoked:

```javascript
URL.revokeObjectURL(workerURL);
```

Blob-based workers can be useful for small examples or dynamically generated worker code.

For larger applications, separate worker files are generally easier to maintain, test, and debug.

# 🗁 Module Workers

Workers support JavaScript modules through the `type` option.

```javascript
const worker = new Worker("./worker.js", {
  type: "module",
});
```

Module workers support `import` and `export`.

**worker.js**

```javascript
import { calculateSquare } from "./math.js";

self.addEventListener("message", (event) => {
  const result = calculateSquare(event.data);

  self.postMessage(result);
});
```

**math.js**

```javascript
export function calculateSquare(number) {
  return number * number;
}
```

Module workers are useful for organizing larger worker applications into reusable modules.

Module workers use module loading rules, including module URL resolution and appropriate fetching requirements.

# 🗁 Classic Workers

A worker created without specifying `type: "module"` uses the classic worker script format.

```javascript
const worker = new Worker("./worker.js");
```

Classic workers use traditional script loading.

They can load additional scripts using `importScripts()`.

```javascript
importScripts("./math.js");
```

The imported scripts execute in the worker's global scope.

Use module workers for modern modular JavaScript applications. Classic workers remain useful for existing codebases and scripts that depend on `importScripts()`.

# 🗁 Worker Communication with Async Operations

Workers can perform asynchronous operations without blocking the main thread.

For example, a worker can fetch data from an API.

**worker.js**

```javascript
self.addEventListener("message", async (event) => {
  try {
    const response = await fetch(event.data);

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const data = await response.json();

    self.postMessage({
      success: true,
      data,
    });
  } catch (error) {
    self.postMessage({
      success: false,
      error: error.message,
    });
  }
});
```

**Main thread**

```javascript
const worker = new Worker("./worker.js");

worker.addEventListener("message", (event) => {
  console.log(event.data);
});

worker.postMessage("https://jsonplaceholder.typicode.com/users");
```

Workers can perform network requests using APIs such as `fetch()`, subject to normal network and CORS rules.

# 🗁 Shared Data with SharedArrayBuffer

Ordinary worker messaging usually exchanges structured clones or transfers ownership of transferable objects.

For specialized high-performance applications, JavaScript also supports shared memory through `SharedArrayBuffer`.

A `SharedArrayBuffer` allows multiple execution contexts to access the same underlying memory.

```javascript
const sharedBuffer = new SharedArrayBuffer(4);

const sharedArray = new Int32Array(sharedBuffer);

sharedArray[0] = 100;

worker.postMessage(sharedBuffer);
```

**worker.js**

```javascript
self.addEventListener("message", (event) => {
  const sharedArray = new Int32Array(event.data);

  console.log(sharedArray[0]);
});
```

Because multiple threads can access the same memory, synchronization is important.

Use `Atomics` to coordinate concurrent access.

```javascript
Atomics.add(sharedArray, 0, 1);
```

`SharedArrayBuffer` generally requires a secure, cross-origin-isolated environment. This commonly involves configuring the appropriate Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy response headers.

Shared memory is useful for advanced computation, but ordinary message passing is simpler and should be preferred unless shared memory provides a clear benefit.

# 🗁 Practical Example: Heavy Calculation

Consider an application that needs to calculate the sum of a large range of numbers.

Running the calculation on the main thread may make the interface unresponsive.

Move the calculation into a worker.

**worker.js**

```javascript
self.addEventListener("message", (event) => {
  const limit = event.data;

  let total = 0;

  for (let i = 1; i <= limit; i++) {
    total += i;
  }

  self.postMessage(total);
});
```

**index.js**

```javascript
const worker = new Worker("./worker.js");

const button = document.querySelector("#calculate");
const output = document.querySelector("#output");

button.addEventListener("click", () => {
  output.textContent = "Calculating...";

  worker.postMessage(100_000_000);
});

worker.addEventListener("message", (event) => {
  output.textContent = `Result: ${event.data}`;
});
```

**index.html**

```html
<button id="calculate">Calculate</button>

<p id="output">Ready</p>

<script src="./index.js"></script>
```

The calculation runs in the worker thread, allowing the main thread to continue handling user interactions.

# 🗁 Worker Script Loading and Security

Workers are subject to browser security restrictions.

Important considerations:

* Worker scripts must be loaded from permitted origins.
* Cross-origin worker script loading is restricted and subject to worker fetching rules.
* Content Security Policy can restrict worker creation through the `worker-src` directive.
* Workers created from Blob URLs may also be affected by Content Security Policy.
* Workers cannot directly access the DOM.
* Network requests made by workers remain subject to applicable security and CORS policies.
* Workers should validate incoming messages rather than blindly trusting their contents.

A worker generally inherits the origin of its script URL, and its access to origin-scoped resources follows browser security rules.

# 🗁 Web Worker Limitations

Web Workers are useful, but they are not replacements for the main thread.

Important limitations include:

* No direct DOM access.
* No direct access to `window`.
* Communication requires message passing or shared-memory mechanisms.
* Creating too many workers can consume significant system resources.
* Structured cloning can add overhead when transferring large datasets.
* Worker startup and script loading introduce overhead.
* Browser APIs available in workers differ from those available in window contexts.
* Workers do not automatically make every task faster.

A worker is most beneficial when it handles work that would otherwise block the main thread.

# 🗁 Best Practices

* Use workers for CPU-intensive operations.
* Keep DOM manipulation on the main thread.
* Prefer module workers for modern applications.
* Send only the data required by the worker.
* Use transferable objects for large binary buffers when appropriate.
* Handle worker errors and message deserialization failures.
* Terminate workers when they are no longer needed.
* Avoid creating excessive numbers of workers.
* Use clear message formats with explicit message types.
* Keep worker responsibilities focused.
* Consider worker pools for applications with many independent computational tasks.
* Profile performance before introducing workers.

# 🗁 Summary

Web Workers allow JavaScript to execute in background threads without blocking the browser's main thread.

Their main capabilities include:

* Running computationally intensive tasks independently.
* Communicating through `postMessage()`.
* Exchanging structured-cloneable data.
* Transferring ownership of supported objects.
* Supporting classic and module worker scripts.
* Performing asynchronous operations such as network requests.
* Using shared memory through `SharedArrayBuffer` in suitable environments.

Web Workers are an important tool for building responsive, high-performance browser applications.
