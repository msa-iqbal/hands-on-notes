# JavaScript Performance

JavaScript performance refers to how efficiently JavaScript code executes and how its execution affects the responsiveness, loading speed, and overall behavior of a web application.

JavaScript can perform many operations, including:

* Handling user interactions.
* Updating the DOM.
* Processing application data.
* Making network requests.
* Managing application state.
* Running animations.
* Executing business logic.
* Communicating with Web Workers.

Poorly optimized JavaScript can consume CPU resources, block the browser's main thread, delay rendering, and make an application feel slow.

JavaScript performance optimization focuses on reducing unnecessary work, improving execution efficiency, and keeping the browser responsive.

# 🗁 How JavaScript Affects Browser Performance

JavaScript execution is closely connected to the browser's rendering process.

A simplified browser rendering workflow looks like this:

```text
HTML Parsing
     |
     v
DOM Construction
     |
     v
CSS Parsing
     |
     v
CSSOM Construction
     |
     v
Render Tree
     |
     v
Layout
     |
     v
Paint
     |
     v
Compositing
```

JavaScript can interrupt or trigger parts of this process.

For example:

* JavaScript can block HTML parsing when loaded as a parser-blocking classic script.
* DOM modifications can require style recalculation and layout.
* Expensive computations can block the main thread.
* Event handlers can delay user interactions.
* JavaScript-generated content can delay the rendering of important page elements.

JavaScript performance is therefore not only about execution speed. It also involves how JavaScript interacts with the browser's rendering and scheduling systems.

# 🗁 Understanding the Main Thread

The **main thread** is responsible for many important browser activities associated with a page.

These include:

* Running most page JavaScript.
* Processing user input events.
* Calculating styles.
* Performing layout.
* Running parts of the rendering process.
* Updating the DOM.

When JavaScript occupies the main thread for a long time, the browser has fewer opportunities to process other work.

For example:

```javascript
function calculate() {
  let total = 0;

  for (let i = 0; i < 100000000; i++) {
    total += i;
  }

  console.log(total);
}

calculate();
```

During this calculation, the main thread cannot process other JavaScript tasks.

Possible consequences:

* Delayed button responses.
* Frozen animations.
* Delayed keyboard input.
* Poor Interaction to Next Paint (INP).
* A page that appears temporarily unresponsive.

Keeping the main thread available for important work is a major JavaScript optimization goal.

# 🗁 Understanding Tasks and the Event Loop

JavaScript execution is coordinated through the event loop.

A task is a unit of work scheduled for execution.

Common sources of tasks include:

* Script execution.
* Event callbacks.
* `setTimeout()` callbacks.
* Network-related callbacks.
* User interaction events.

The browser also processes microtasks, such as Promise callbacks.

Example:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

Typical output:

```text
Start
End
Promise
Timeout
```

The synchronous code executes first, followed by the microtask checkpoint, then the scheduled timer task.

A long-running task can prevent the browser from processing input and rendering opportunities.

# 🗁 Understanding Long Tasks

A **long task** is a task that occupies the main thread for more than 50 milliseconds.

Long tasks can negatively affect responsiveness because they delay other work.

Example:

```javascript
function processLargeDataset(data) {
  return data.map((item) => {
    return item.price * item.quantity;
  });
}
```

Processing a small dataset may be inexpensive, but processing millions of records in one synchronous operation can block the main thread.

Optimization strategies:

* Reduce the amount of work in individual tasks.
* Break large operations into smaller chunks.
* Avoid unnecessary calculations.
* Use efficient algorithms.
* Move suitable work to Web Workers.
* Defer non-critical operations.

# 🗁 Break Up Long Tasks

Large operations can be divided into smaller tasks so the browser gets opportunities to process other work.

Example using `setTimeout()`:

```javascript
function processItems(items) {
  let index = 0;

  function processChunk() {
    const chunkSize = 100;
    const end = Math.min(index + chunkSize, items.length);

    while (index < end) {
      processItem(items[index]);
      index++;
    }

    if (index < items.length) {
      setTimeout(processChunk, 0);
    }
  }

  processChunk();
}
```

This technique is called task yielding or task chunking.

For more advanced scheduling, `scheduler.yield()` can be used where supported.

```javascript
async function processItems(items) {
  for (let i = 0; i < items.length; i++) {
    processItem(items[i]);

    if (i % 100 === 0) {
      if ("scheduler" in window && "yield" in scheduler) {
        await scheduler.yield();
      } else {
        await new Promise((resolve) => setTimeout(resolve, 0));
      }
    }
  }
}
```

Breaking up work improves responsiveness, but it does not necessarily reduce the total computation time.

# 🗁 Optimize Algorithms and Data Structures

Algorithmic complexity has a significant impact on JavaScript performance.

For example, searching through an array using `find()` generally requires linear time in the worst case.

```javascript
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Sara" },
  { id: 3, name: "John" }
];

const user = users.find((item) => item.id === 2);
```

For repeated lookups, a `Map` can be more suitable.

```javascript
const userMap = new Map(
  users.map((user) => [user.id, user])
);

const user = userMap.get(2);
```

Typical complexity:

| Operation | Array | Map |
| --- | --- | --- |
| Search by key | O(n) | Average O(1) |
| Access by index | O(1) | Not supported |
| Insert by key | Depends on operation | Average O(1) |
| Delete by key | Depends on operation | Average O(1) |

Use data structures that match the application's access patterns.

Other optimization techniques:

* Avoid unnecessary nested loops.
* Avoid repeatedly sorting unchanged data.
* Cache expensive calculations when appropriate.
* Reduce redundant transformations.
* Choose algorithms with appropriate time and space complexity.

# 🗁 Avoid Unnecessary DOM Manipulation

DOM operations can trigger additional browser work.

For example, repeatedly creating and inserting elements can increase processing overhead.

Less efficient:

```javascript
const list = document.querySelector("#list");

for (let i = 0; i < 1000; i++) {
  const item = document.createElement("li");

  item.textContent = `Item ${i}`;

  list.appendChild(item);
}
```

For large batches, build the elements in a detached fragment:

```javascript
const list = document.querySelector("#list");
const fragment = document.createDocumentFragment();

for (let i = 0; i < 1000; i++) {
  const item = document.createElement("li");

  item.textContent = `Item ${i}`;

  fragment.appendChild(item);
}

list.appendChild(fragment);
```

Additional techniques:

* Update only changed elements.
* Avoid unnecessary DOM reconstruction.
* Use event delegation for repeated elements.
* Avoid repeatedly querying the same elements inside expensive loops.
* Reduce unnecessary component rendering.
* Keep DOM trees reasonably small.

# 🗁 Avoid Layout Thrashing

Layout thrashing occurs when JavaScript repeatedly alternates between reading layout information and modifying layout-related properties.

This can force the browser to perform synchronous layout calculations.

Less efficient:

```javascript
const boxes = document.querySelectorAll(".box");

boxes.forEach((box) => {
  const height = box.offsetHeight;

  box.style.height = `${height + 10}px`;
});
```

Better approach:

```javascript
const boxes = document.querySelectorAll(".box");

const heights = Array.from(boxes, (box) => {
  return box.offsetHeight;
});

boxes.forEach((box, index) => {
  box.style.height = `${heights[index] + 10}px`;
});
```

The improved approach groups layout reads before writes.

Useful layout measurements include:

* `offsetWidth`
* `offsetHeight`
* `clientWidth`
* `clientHeight`
* `scrollWidth`
* `scrollHeight`
* `getBoundingClientRect()`

When these values are read after invalidating layout, the browser may need to calculate layout synchronously.

# 🗁 Debouncing and Throttling

Frequent events can trigger excessive JavaScript execution.

Debouncing and throttling control how often callbacks execute.

**Debouncing**

Debouncing executes a callback after events stop occurring for a specified period.

Useful for:

* Search input.
* Autocomplete.
* Form validation.
* Resize handling.

```javascript
function debounce(callback, delay) {
  let timeout;

  return (...args) => {
    clearTimeout(timeout);

    timeout = setTimeout(() => {
      callback(...args);
    }, delay);
  };
}

const searchInput = document.querySelector("#search");

searchInput.addEventListener(
  "input",
  debounce((event) => {
    console.log(event.target.value);
  }, 300)
);
```

**Throttling**

Throttling limits how frequently a callback can execute.

Useful for:

* Scroll handling.
* Pointer movement.
* Resize handling.
* Continuous position tracking.

```javascript
function throttle(callback, delay) {
  let lastExecution = 0;

  return (...args) => {
    const now = Date.now();

    if (now - lastExecution >= delay) {
      lastExecution = now;
      callback(...args);
    }
  };
}

window.addEventListener(
  "scroll",
  throttle(() => {
    console.log(window.scrollY);
  }, 100)
);
```

Use these techniques where frequent execution is unnecessary. Avoid delaying interactions that require immediate feedback.

# 🗁 Use requestAnimationFrame for Visual Updates

`requestAnimationFrame()` schedules a callback to run before the browser's next repaint.

It is useful for animations and visual updates.

Example:

```javascript
const box = document.querySelector(".box");

let position = 0;

function animate() {
  position += 2;

  box.style.transform = `translateX(${position}px)`;

  if (position < 300) {
    requestAnimationFrame(animate);
  }
}

requestAnimationFrame(animate);
```

Benefits:

* Synchronizes visual updates with browser rendering.
* Avoids unnecessary updates when the browser is not repainting.
* Provides smoother animation scheduling.

For animations, prefer `transform` and `opacity` where appropriate because they can often be handled efficiently by the rendering pipeline.

# 🗁 Use Web Workers

Web Workers execute JavaScript in a separate worker thread.

They are useful for computations that do not require direct DOM access.

Main JavaScript:

```javascript
const worker = new Worker("/workers/calculation.js");

worker.postMessage({
  numbers: [10, 20, 30, 40]
});

worker.addEventListener("message", (event) => {
  console.log("Result:", event.data);
});
```

Worker file:

```javascript
self.addEventListener("message", (event) => {
  const numbers = event.data.numbers;

  const result = numbers.reduce((total, number) => {
    return total + number;
  }, 0);

  self.postMessage(result);
});
```

Suitable use cases:

* Large calculations.
* Data parsing.
* Image processing.
* Scientific computation.
* Background data processing.

Workers cannot directly access the page DOM.

Communication between the main thread and workers generally uses message passing. For large datasets, consider transferable objects or shared memory where appropriate to reduce copying overhead.

# 🗁 Reduce JavaScript Bundle Size

Large JavaScript bundles increase download, parsing, compilation, and execution costs.

Optimization techniques:

* Remove unused dependencies.
* Use tree shaking.
* Enable minification.
* Split application code into smaller chunks.
* Use dynamic imports.
* Avoid unnecessarily large libraries.
* Replace expensive dependencies with smaller alternatives when suitable.
* Load non-critical features only when needed.

Example using dynamic imports:

```javascript
const button = document.querySelector("#load-chart");

button.addEventListener("click", async () => {
  const { renderChart } = await import("./chart.js");

  renderChart();
});
```

The chart module is loaded only when the user requests it.

This is called code splitting or lazy loading of JavaScript modules.

# 🗁 Use Tree Shaking

Tree shaking removes unused code from production bundles when the module structure and build configuration allow static analysis.

Example:

```javascript
// math.js

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}
```

Application:

```javascript
import { add } from "./math.js";

console.log(add(10, 20));
```

A compatible production build tool can eliminate unused exports such as `subtract()` and `multiply()`.

Tree shaking works best with statically analyzable ES modules and appropriate package metadata.

It does not guarantee removal of every unused statement, particularly when modules have side effects.

# 🗁 Optimize Third-Party JavaScript

Third-party scripts can introduce performance problems even when application code is well optimized.

Common examples:

* Analytics scripts.
* Advertising scripts.
* Chat widgets.
* Social media embeds.
* Tracking libraries.
* External UI widgets.

Potential problems:

* Additional network requests.
* Main-thread execution.
* Long tasks.
* Large dependencies.
* Unexpected DOM modifications.

Optimization strategies:

* Audit third-party scripts regularly.
* Remove unused integrations.
* Load non-critical scripts asynchronously.
* Delay optional widgets until needed.
* Use facades for expensive embeds.
* Monitor their impact on real-user performance.

Example:

```html
<script
  async
  src="https://example.com/analytics.js"
></script>
```

Use `async` only when the script is independent of document parsing and execution order.

For scripts that depend on the parsed DOM and must preserve execution order, `defer` is generally more appropriate.

# 🗁 Avoid Memory Leaks

A memory leak occurs when JavaScript retains references to objects that are no longer needed.

Over time, memory usage can increase unnecessarily.

Common causes:

* Event listeners that are never removed.
* Unmanaged timers.
* Unreleased object references.
* Detached DOM elements still referenced by JavaScript.
* Long-lived closures retaining unnecessary data.
* Unreleased resources.

Example of an unmanaged event listener:

```javascript
const button = document.querySelector("#button");

function handleClick() {
  console.log("Clicked");
}

button.addEventListener("click", handleClick);
```

When the component is removed, clean up the listener if the button or callback remains referenced.

```javascript
button.removeEventListener("click", handleClick);
```

An `AbortController` can simplify listener cleanup:

```javascript
const controller = new AbortController();

button.addEventListener(
  "click",
  () => {
    console.log("Clicked");
  },
  { signal: controller.signal }
);

// Remove listeners registered with this signal.
controller.abort();
```

Other cleanup operations include:

* `clearTimeout()`
* `clearInterval()`
* Removing unnecessary references.
* Closing workers when finished.
* Disconnecting observers.
* Revoking object URLs when no longer needed.

# 🗁 Optimize Asynchronous Operations

Asynchronous operations allow JavaScript to handle tasks without blocking execution while waiting for their results.

Common asynchronous APIs include:

* `fetch()`
* Promises.
* `async` and `await`.
* Timers.
* Web Workers.
* IndexedDB.

Example:

```javascript
async function loadUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const users = await response.json();

    return users;
  } catch (error) {
    console.error("Failed to load users:", error);
    throw error;
  }
}
```

Avoid unnecessarily serializing independent operations.

Less efficient:

```javascript
const users = await fetch("/api/users");
const products = await fetch("/api/products");
const orders = await fetch("/api/orders");
```

The requests are performed sequentially.

Better:

```javascript
const [usersResponse, productsResponse, ordersResponse] =
  await Promise.all([
    fetch("/api/users"),
    fetch("/api/products"),
    fetch("/api/orders")
  ]);
```

Independent operations can run concurrently.

Use `Promise.allSettled()` when every operation should be allowed to complete regardless of whether other operations fail.

Remember that asynchronous code does not automatically make CPU-intensive JavaScript non-blocking. A large synchronous computation inside an `async` function still blocks the main thread.

# 🗁 Optimize JavaScript Loading

JavaScript loading strategy affects how quickly the browser can render and interact with a page.

Common strategies:

**Defer Classic Scripts**

```html
<script src="/js/app.js" defer></script>
```

The script downloads in parallel with HTML parsing and executes after parsing completes.

**Async Independent Scripts**

```html
<script src="/js/analytics.js" async></script>
```

The script executes as soon as it is ready, without guaranteeing execution order.

**Module Scripts**

```html
<script type="module" src="/js/main.js"></script>
```

Module scripts are deferred by default.

**Dynamic Imports**

```javascript
const module = await import("./feature.js");

module.initialize();
```

Dynamic imports allow code to be loaded when required.

Choose the loading strategy according to script dependencies and application requirements.

# 🗁 Use Browser Caching

Caching reduces unnecessary downloads and repeated processing.

JavaScript files can be cached using HTTP caching headers.

For versioned production assets, long-lived immutable caching is commonly appropriate.

Example:

```http
Cache-Control: public, max-age=31536000, immutable
```

This works best when filenames include content hashes:

```text
app.a82f31c.js
vendor.9b72d10.js
```

When file contents change, the generated filename changes, allowing the browser to retrieve the updated asset.

# 🗁 Measure JavaScript Execution Time

The Performance API provides tools for measuring execution time.

Example using `performance.now()`:

```javascript
const start = performance.now();

performCalculation();

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

`performance.now()` provides a high-resolution timestamp relative to the page's time origin.

For reusable measurements, the User Timing API provides named marks and measures.

```javascript
performance.mark("calculation-start");

performCalculation();

performance.mark("calculation-end");

performance.measure(
  "calculation-duration",
  "calculation-start",
  "calculation-end"
);

const measures = performance.getEntriesByName(
  "calculation-duration"
);

console.log(measures[0].duration);
```

These measurements help compare implementations and identify expensive operations.

# 🗁 Profile JavaScript with Chrome DevTools

Chrome DevTools provides performance profiling tools.

Useful workflow:

* Open Chrome DevTools.
* Navigate to the Performance panel.
* Start recording.
* Perform the action being investigated.
* Stop recording.
* Inspect the Main thread.
* Locate long tasks and expensive function calls.
* Examine the call tree and bottom-up views.
* Identify repeated calculations and unnecessary work.
* Optimize and record again.

Useful DevTools features include:

* Flame charts.
* Call tree.
* Bottom-up analysis.
* Event timing.
* JavaScript execution details.
* Memory profiling.
* CPU throttling.

Profiling should guide optimization rather than relying on assumptions.

# 🗁 JavaScript Performance and Core Web Vitals

JavaScript performance directly affects multiple Core Web Vitals.

| Metric | How JavaScript Can Affect It |
| --- | --- |
| LCP | JavaScript can delay rendering or discovery of the main content |
| INP | Long tasks and expensive event handlers delay interactions |
| CLS | Dynamic content and JavaScript-driven layout changes can move elements |

JavaScript optimization should therefore be part of the broader performance strategy.

# 🗁 Common JavaScript Performance Mistakes

* Running expensive calculations on the main thread.
* Executing unnecessary JavaScript during initial loading.
* Creating large DOM updates.
* Repeatedly triggering layout calculations.
* Loading large dependencies without need.
* Ignoring third-party scripts.
* Using inefficient algorithms.
* Creating unmanaged event listeners and timers.
* Performing independent asynchronous requests sequentially.
* Using debounce and throttle without considering interaction requirements.
* Optimizing code without measuring actual performance.
* Assuming asynchronous functions automatically prevent main-thread blocking.

# 🗁 JavaScript Performance Optimization Checklist

* [ ] Identify expensive JavaScript execution using profiling tools.
* [ ] Reduce long-running main-thread tasks.
* [ ] Break up large operations.
* [ ] Use efficient algorithms and data structures.
* [ ] Avoid unnecessary DOM manipulation.
* [ ] Prevent layout thrashing.
* [ ] Use `requestAnimationFrame()` for visual updates.
* [ ] Use Web Workers for suitable computations.
* [ ] Remove unused dependencies.
* [ ] Apply tree shaking and code splitting.
* [ ] Load non-critical JavaScript only when needed.
* [ ] Audit third-party scripts.
* [ ] Clean up listeners, timers, and observers.
* [ ] Cache versioned production assets.
* [ ] Measure real-user performance after deployment.

# 🗁 Summary

JavaScript performance optimization focuses on reducing unnecessary execution and keeping the browser's main thread responsive.

Important techniques include:

* Efficient algorithms and data structures.
* Breaking up long tasks.
* Optimizing DOM operations.
* Avoiding layout thrashing.
* Using Web Workers.
* Reducing bundle size.
* Applying code splitting and tree shaking.
* Cleaning up resources.
* Profiling with browser developer tools.

The most effective optimization process starts with measurement, identifies the actual bottleneck, applies targeted improvements, and verifies the results.
