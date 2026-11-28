# Performance Panel

The Performance panel is a browser Developer Tools feature used to analyze website runtime performance.

It records and visualizes browser activity over time, helping developers identify performance bottlenecks that affect responsiveness, rendering, animations, and user interactions.

The Performance panel is particularly useful for investigating:

* Slow page loading.
* Long JavaScript execution.
* Main-thread blocking.
* Expensive rendering operations.
* Layout recalculations.
* Unnecessary style recalculations.
* Slow animations.
* Excessive event handlers.
* Memory-related performance issues.
* Poor interaction responsiveness.

# 🗁 Opening the Performance Panel

To open the Performance panel:

* Open browser Developer Tools.
* Select the **Performance** tab.
* Configure the recording options if needed.
* Start recording.
* Interact with the website.
* Stop recording to inspect the results.

The exact interface and available recording options vary between browsers.

# 🗁 Performance Recording

A performance recording captures browser activity during a selected period.

A typical recording workflow:

* Open the page you want to analyze.
* Open the Performance panel.
* Start recording.
* Perform the action that causes the performance problem.
* Stop recording.
* Inspect the timeline and relevant events.

For example, if clicking a button causes the interface to freeze, record the interaction and inspect the main-thread activity around that moment.

# 🗁 Performance Timeline

The Performance panel displays recorded browser activity on a timeline.

Common timeline tracks include:

| Track | Purpose |
| --- | --- |
| Network | Displays network activity |
| Frames | Shows frame rendering information |
| Main | Displays main-thread tasks |
| Timings | Shows recorded timing markers |
| Interactions | Highlights user interaction events |
| GPU | Displays supported GPU-related activity |
| Memory | Shows memory-related information when enabled |

Available tracks depend on browser implementation and recording configuration.

The timeline helps developers understand when work happens and how different browser activities relate to each other.

# 🗁 Main Thread

The main thread is responsible for many important browser tasks, including:

* Running most page JavaScript.
* Processing user events.
* Performing style calculations.
* Calculating layout.
* Initiating paint operations.
* Updating the rendered page.

When the main thread is busy executing JavaScript or performing rendering work, the browser may be unable to respond promptly to user interactions.

Example:

```javascript
function blockMainThread() {
  const start = performance.now();

  while (performance.now() - start < 3000) {
    // Deliberately block the main thread.
  }
}

document.querySelector("#button").addEventListener(
  "click",
  blockMainThread
);
```

Clicking the button blocks the main thread for approximately three seconds.

During this period, the interface may become unresponsive.

This is an example of a performance problem that can be identified through the Performance panel.

# 🗁 Long Tasks

A long task is a task that occupies the browser's main thread for more than 50 milliseconds.

Long tasks can delay:

* User input processing.
* Rendering updates.
* Animation frames.
* Other JavaScript callbacks.

Example:

```javascript
function processLargeDataset(items) {
  for (const item of items) {
    performExpensiveOperation(item);
  }
}
```

If this function processes a sufficiently large dataset synchronously, it may create a long task.

A better approach may involve breaking the work into smaller chunks:

```javascript
function processInChunks(items, chunkSize = 100) {
  let index = 0;

  function processChunk() {
    const end = Math.min(index + chunkSize, items.length);

    while (index < end) {
      performExpensiveOperation(items[index]);
      index++;
    }

    if (index < items.length) {
      setTimeout(processChunk, 0);
    }
  }

  processChunk();
}
```

Chunking allows the browser opportunities to process other tasks between batches.

For CPU-intensive workloads, Web Workers may be a better solution because they move computation away from the main thread.

# 🗁 Call Tree

The Call Tree view displays function execution and helps identify which functions consume the most processing time.

It provides information such as:

* Function names.
* Execution duration.
* Total time spent in a function and its descendants.
* Self time spent directly in a function.
* Function call relationships.

Call Tree analysis is useful when a specific interaction triggers expensive JavaScript execution.

For example, it can help identify whether a rendering delay originates from:

* A large data transformation.
* An expensive calculation.
* A recursive function.
* Repeated DOM manipulation.
* An inefficient event handler.

# 🗁 Bottom-Up Analysis

Bottom-Up analysis groups recorded execution time by function, helping identify expensive operations regardless of their call hierarchy.

It commonly displays:

| Metric | Meaning |
| --- | --- |
| Self Time | Time spent directly executing a function |
| Total Time | Time spent executing a function and its descendants |
| Activity | The recorded function or operation |

Use Bottom-Up analysis to find functions that contribute significantly to total execution time.

A function with high self time may contain expensive operations directly.

A function with high total time but low self time may spend most of its time calling other expensive functions.

# 🗁 Flame Chart

A flame chart visualizes function execution and call relationships over time.

Typical characteristics:

* Horizontal position represents time.
* Block width represents execution duration.
* Vertical nesting represents function call hierarchy.
* Wider blocks indicate longer execution periods.

Example conceptual call hierarchy:

```text
handleClick
    ├── validateForm
    ├── calculateTotals
    │     ├── calculateTax
    │     └── calculateDiscount
    └── updateInterface
```

The flame chart helps developers trace expensive execution paths and understand how functions contribute to an interaction.

# 🗁 Rendering Performance

Rendering performance describes how efficiently the browser updates the visual interface.

The browser performs several rendering-related operations:

* Style calculation.
* Layout calculation.
* Paint.
* Compositing.

Expensive operations can increase the time required to display updates.

For example:

```javascript
const elements = document.querySelectorAll(".item");

elements.forEach((element) => {
  element.style.width = `${element.offsetWidth + 10}px`;
});
```

This pattern can cause repeated layout calculations because reading layout information after style changes may force synchronous layout.

A better approach is to separate layout reads from writes:

```javascript
const elements = document.querySelectorAll(".item");

const widths = Array.from(elements, (element) => {
  return element.offsetWidth + 10;
});

elements.forEach((element, index) => {
  element.style.width = `${widths[index]}px`;
});
```

This reduces the likelihood of repeated forced synchronous layouts.

# 🗁 Layout and Reflow

Layout determines the size and position of elements in the document.

A layout recalculation may be triggered by changes such as:

* Adding or removing DOM elements.
* Changing element dimensions.
* Changing font properties.
* Modifying layout-related CSS properties.
* Changing the viewport size.

Repeated layout recalculations can cause performance problems.

The Performance panel helps identify layout activity and investigate its causes.

# 🗁 Paint and Compositing

Painting converts visual elements into drawing instructions and pixels.

Compositing combines rendered layers to produce the final displayed frame.

Some CSS changes can require expensive painting or layout work, while others can often be handled more efficiently through compositing.

For example:

```css
.card {
  transition: transform 200ms ease;
}

.card:hover {
  transform: translateY(-5px);
}
```

Transforms and opacity changes are often suitable for efficient animations, but actual performance depends on browser implementation, layer management, and surrounding rendering work.

The Performance panel helps identify expensive paint operations and frame delays.

# 🗁 Frame Rate and Dropped Frames

Frame rate describes how frequently a display updates its visual output.

A display refreshing at 60 Hz has approximately 16.67 milliseconds available per refresh interval.

A display refreshing at 120 Hz has approximately 8.33 milliseconds per refresh interval.

When the browser cannot produce frames in time, animations and interactions may appear choppy.

Dropped frames can result from:

* Expensive JavaScript execution.
* Forced synchronous layouts.
* Heavy painting.
* Excessive DOM updates.
* Large rendering workloads.
* Resource contention.

The Performance panel provides frame-related information to help investigate these problems.

# 🗁 User Interactions

Modern browser performance tools can record and display user interactions.

Examples include:

* Mouse clicks.
* Keyboard interactions.
* Pointer events.
* Form submissions.
* Other supported input events.

Interaction recordings help developers understand how much time passes between user input and the browser's visual response.

This information is particularly useful when investigating Interaction to Next Paint (INP).

# 🗁 Memory Profiling

The Performance panel can provide memory-related information during a recording.

Depending on browser support and configuration, developers may inspect:

* JavaScript heap usage.
* Memory allocation patterns.
* Garbage collection activity.
* Memory growth over time.

For example, continuously increasing memory usage may indicate that an application retains objects that are no longer needed.

Example of a potential memory leak:

```javascript
const retainedElements = [];

function storeElement(element) {
  retainedElements.push(element);
}
```

If references are continuously added and never released, the referenced objects may remain reachable and cannot be garbage-collected.

The Performance panel can help identify memory growth, while dedicated memory profiling tools provide more detailed heap analysis.

# 🗁 Network and CPU Throttling

Performance tools often provide simulation options to test how an application behaves under constrained conditions.

**CPU throttling** simulates a slower processor.

It helps evaluate:

* JavaScript execution time.
* Rendering performance.
* Interaction responsiveness.
* Startup performance.

**Network throttling** simulates slower network conditions.

It helps evaluate:

* Resource loading.
* API response delays.
* Page startup behavior.
* Application behavior under limited bandwidth.

Throttling is useful for testing performance beyond a high-end development machine and fast internet connection.

# 🗁 Performance API

JavaScript provides the Performance API for measuring execution time and application performance.

Example:

```javascript
const start = performance.now();

performExpensiveOperation();

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

The `performance.now()` method returns a high-resolution timestamp relative to the current document's time origin.

Developers can also create custom performance measurements.

```javascript
performance.mark("operation-start");

performExpensiveOperation();

performance.mark("operation-end");

performance.measure(
  "operation-duration",
  "operation-start",
  "operation-end"
);

const measure = performance.getEntriesByName(
  "operation-duration"
)[0];

console.log(measure.duration);
```

These measurements can help correlate application-specific operations with browser performance recordings.

# 🗁 Practical Debugging Example

Suppose a dashboard freezes whenever users open a page containing thousands of records.

A useful debugging workflow:

* Open the dashboard.
* Open Developer Tools.
* Select the Performance panel.
* Start recording.
* Navigate to the page containing the large dataset.
* Stop recording after the page becomes responsive.
* Inspect the Main thread.
* Look for long-running JavaScript tasks.
* Examine the Call Tree or Bottom-Up view.
* Identify expensive functions.
* Optimize the relevant processing logic.
* Record again to compare the results.

Possible improvements include:

* Paginating large datasets.
* Rendering only visible records.
* Using list virtualization.
* Moving CPU-intensive work to Web Workers.
* Avoiding unnecessary DOM updates.
* Splitting long-running tasks into smaller operations.

# 🗁 Best Practices

* Record the actual interaction that causes the performance problem.
* Analyze the Main thread before optimizing unrelated code.
* Identify long tasks and expensive JavaScript functions.
* Separate layout reads from DOM writes.
* Avoid unnecessary DOM manipulation.
* Use efficient animation properties where appropriate.
* Test with CPU and network throttling.
* Compare recordings before and after optimization.
* Investigate memory growth when performance degrades over time.
* Measure performance under realistic user conditions.

# 🗁 Key Takeaways

* The Performance panel analyzes browser runtime performance.
* Performance recordings capture browser activity over time.
* The Main thread is essential for JavaScript execution and rendering coordination.
* Long tasks can delay user interactions and rendering.
* Call Tree, Bottom-Up, and Flame Chart views help identify expensive functions.
* Layout, paint, and compositing activity influence rendering performance.
* Frame analysis helps identify dropped frames and animation problems.
* CPU and network throttling simulate constrained environments.
* The Performance API provides application-level timing measurements.
