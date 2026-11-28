# Performance Debugging

Performance debugging is the process of identifying, analyzing, and resolving problems that make a frontend application slow, unresponsive, unstable, or resource-intensive.

A frontend application can experience performance problems in several areas:

* JavaScript execution.
* Browser rendering.
* Network requests.
* Image and font loading.
* React component rendering.
* Memory consumption.
* CSS calculations.
* Third-party scripts.
* API communication.

Performance debugging helps developers understand what is actually causing a problem instead of applying random optimizations.

# 🗁 Why Performance Debugging Matters

A website may work correctly but still provide a poor user experience.

For example:

* A button takes several seconds to respond.
* A page freezes while rendering a large list.
* Images appear slowly.
* Scrolling becomes inconsistent.
* Navigation feels delayed.
* Memory consumption increases over time.
* The browser becomes unresponsive.

These problems can negatively affect usability, accessibility, conversion rates, and user satisfaction.

Performance debugging helps identify the underlying causes and verify that optimizations produce measurable improvements.

# 🗁 Understanding the Browser Performance Pipeline

Before debugging performance, understand how browsers process web applications.

A simplified browser pipeline:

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
     |
     v
Display
```

Important stages:

**HTML Parsing**

The browser parses HTML and constructs the Document Object Model (DOM).

**CSS Parsing**

The browser processes stylesheets and constructs the CSS Object Model (CSSOM).

**Render Tree**

The browser combines relevant DOM and style information to determine what should be rendered.

**Layout**

The browser calculates element positions and dimensions.

**Paint**

The browser draws visual elements.

**Compositing**

The browser combines rendered layers to produce the final displayed frame.

Performance problems can occur at different stages.

For example:

* Large DOM trees can increase style and layout work.
* Expensive layout calculations can delay rendering.
* Large paint regions can increase drawing work.
* Excessive JavaScript can block the main thread.

# 🗁 Main Thread Performance

The browser main thread handles several important operations.

These include:

* JavaScript execution.
* DOM manipulation.
* Style calculations.
* Layout.
* Event processing.
* Some painting operations.

When JavaScript occupies the main thread for too long, the browser may be unable to respond to user interactions promptly.

Example:

```javascript
function expensiveCalculation() {
  const start = performance.now();

  while (performance.now() - start < 3000) {
    // Simulate expensive synchronous work.
  }
}

document
  .querySelector("#calculate")
  .addEventListener("click", expensiveCalculation);
```

When the button is clicked, the main thread is blocked for approximately three seconds.

During this time, the browser may struggle to process other interactions and render updates.

This is a common example of a long-running task.

# 🗁 Long Tasks

A long task is a task that occupies the browser's main thread for more than 50 milliseconds.

Long tasks can delay:

* User interactions.
* Rendering updates.
* Input processing.
* Animation frames.

Example:

```javascript
function processLargeDataset(items) {
  for (const item of items) {
    performExpensiveOperation(item);
  }
}
```

If the dataset is large, the operation may block the main thread.

A better approach may be to divide the work into smaller chunks.

```javascript
function processLargeDataset(items) {
  const chunkSize = 100;

  let index = 0;

  function processChunk() {
    const end = Math.min(
      index + chunkSize,
      items.length
    );

    for (; index < end; index++) {
      performExpensiveOperation(items[index]);
    }

    if (index < items.length) {
      setTimeout(processChunk, 0);
    }
  }

  processChunk();
}
```

This gives the browser opportunities to process other tasks between chunks.

For CPU-intensive calculations, a Web Worker may be more appropriate.

# 🗁 Chrome DevTools Performance Panel

Chrome DevTools provides tools for investigating browser performance.

The Performance panel records browser activity over time.

It can help identify:

* Long JavaScript tasks.
* Expensive event handlers.
* Layout operations.
* Paint operations.
* Rendering delays.
* Network activity.
* Animation problems.

**Opening the Performance panel**

```text
Chrome
  |
  v
Developer Tools
  |
  v
Performance
  |
  v
Record
  |
  v
Perform User Interaction
  |
  v
Stop Recording
  |
  v
Analyze Timeline
```

**Recording a performance profile**

* Open the application.
* Open Chrome DevTools.
* Select the Performance panel.
* Start recording.
* Reproduce the performance problem.
* Stop recording.
* Inspect the recorded timeline.

For more representative results, test with realistic CPU and network conditions.

# 🗁 Understanding the Performance Timeline

The Performance panel displays browser activity on a timeline.

Important sections include:

**Main**

Shows main-thread activity such as JavaScript execution, style calculation, layout, and event processing.

**Network**

Displays network requests occurring during the recording.

**Frames**

Shows frame rendering information and can help identify dropped or delayed frames.

**Timings**

Displays important performance events and markers.

**Interactions**

Helps investigate interaction timing and responsiveness.

The exact timeline tracks depend on the browser version and recording configuration.

# 🗁 Identifying Expensive JavaScript

JavaScript execution can become expensive when code performs unnecessary calculations, processes large datasets, or updates too many elements.

Example:

```javascript
function renderProducts(products) {
  products.forEach((product) => {
    const element = document.createElement("div");

    element.textContent = product.name;

    document.body.appendChild(element);
  });
}
```

Repeated DOM insertion may create unnecessary rendering work.

A `DocumentFragment` can help batch DOM construction:

```javascript
function renderProducts(products) {
  const fragment = document.createDocumentFragment();

  products.forEach((product) => {
    const element = document.createElement("div");

    element.textContent = product.name;

    fragment.appendChild(element);
  });

  document.body.appendChild(fragment);
}
```

This reduces repeated insertion into the live document.

For modern applications, prefer the framework's rendering model rather than manually manipulating DOM nodes managed by React or another UI framework.

**Using the Bottom-Up view**

In the Performance panel, the Bottom-Up view helps identify functions that consume significant execution time.

Inspect:

* Self time.
* Total time.
* Call count.
* Function hierarchy.

**Self time** represents time spent directly in a function, excluding its child calls.

**Total time** includes time spent in the function and its descendants.

Focus on functions that consume significant time during the recorded interaction.

# 🗁 JavaScript Profiling with Performance API

The browser Performance API provides methods for measuring application operations.

**Using performance.now()**

```javascript
const start = performance.now();

performExpensiveOperation();

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

`performance.now()` provides a high-resolution timestamp relative to the document's time origin.

It is useful for measuring short operations.

**Using performance.mark()**

Marks identify important points in the performance timeline.

```javascript
performance.mark("calculation-start");

performExpensiveOperation();

performance.mark("calculation-end");
```

**Using performance.measure()**

Measures the duration between marks.

```javascript
performance.measure(
  "calculation-duration",
  "calculation-start",
  "calculation-end"
);

const measurements = performance.getEntriesByName(
  "calculation-duration"
);

console.log(measurements);
```

This creates a named measurement that can also appear in browser performance tooling.

**Cleaning up performance entries**

```javascript
performance.clearMarks();
performance.clearMeasures();
```

Use these methods when measurements are repeatedly generated and old entries are no longer needed.

# 🗁 Measuring Long Tasks

The Performance Observer API can observe supported performance entries.

For browsers that support long-task observation:

```javascript
if (
  "PerformanceObserver" in window &&
  PerformanceObserver.supportedEntryTypes?.includes("longtask")
) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      console.log({
        duration: entry.duration,
        startTime: entry.startTime,
        name: entry.name,
      });
    }
  });

  observer.observe({
    type: "longtask",
    buffered: true,
  });
}
```

This example records observed long tasks.

It is useful for investigating main-thread blocking in supported environments.

# 🗁 Debugging Layout and Rendering Problems

Layout problems occur when the browser must repeatedly calculate element dimensions and positions.

Common causes include:

* Frequent DOM changes.
* Reading layout properties after modifying styles.
* Complex CSS selectors.
* Large DOM trees.
* Animations involving layout properties.

**Forced synchronous layout**

A forced synchronous layout occurs when JavaScript requests layout information while the browser has pending layout changes.

Example:

```javascript
const element = document.querySelector(".box");

element.style.width = "500px";

const width = element.offsetWidth;

console.log(width);
```

Reading `offsetWidth` can force the browser to calculate layout immediately.

This is sometimes called layout thrashing when repeated reads and writes cause unnecessary layout calculations.

**Avoid layout thrashing**

Poor approach:

```javascript
const boxes = document.querySelectorAll(".box");

boxes.forEach((box) => {
  box.style.width = `${box.offsetWidth + 10}px`;
});
```

Better approach:

```javascript
const boxes = document.querySelectorAll(".box");

const widths = Array.from(boxes, (box) => {
  return box.offsetWidth;
});

boxes.forEach((box, index) => {
  box.style.width = `${widths[index] + 10}px`;
});
```

The improved version groups layout reads before style writes.

For large interfaces, use CSS layout systems and framework-driven updates where possible.

# 🗁 Debugging Paint and Compositing

Paint and compositing problems can cause slow animations and inconsistent scrolling.

The browser may need to repaint large regions when visual properties change.

Animations involving properties such as `width`, `height`, `top`, and `left` can trigger layout or paint work.

For many animations, `transform` and `opacity` are preferable because they can often be handled more efficiently.

Example:

```css
.card {
  transition: transform 200ms ease;
}

.card:hover {
  transform: translateY(-5px);
}
```

Use `will-change` carefully:

```css
.animated-element {
  will-change: transform;
}
```

Applying `will-change` to too many elements can increase memory usage and compositing overhead.

**Chrome paint debugging**

Chrome DevTools provides rendering-related diagnostics through the Rendering panel.

Useful options include:

* Paint flashing.
* Layout shift regions.
* Layer borders.
* Frame rendering statistics.

These features help identify unnecessary painting and visual movement.

# 🗁 Debugging Network Performance

Network performance affects how quickly application resources arrive.

Common problems include:

* Large JavaScript bundles.
* Unoptimized images.
* Slow API responses.
* Too many network requests.
* Render-blocking resources.
* Missing compression.
* Poor caching policies.
* Excessive redirects.

**Chrome Network panel**

Open DevTools and select Network.

Inspect:

* Request URL.
* Resource type.
* Status code.
* Transferred size.
* Resource size.
* Start time.
* Duration.
* Initiator.
* Response headers.

**Important network concepts**

**Transferred size**

The amount of data transferred over the network, including applicable response overhead.

**Resource size**

The resource's decoded or uncompressed size as represented by the DevTools interface.

These values can differ because compression reduces transferred data.

**Waterfall**

The waterfall shows when requests start and how long they take.

It helps identify:

* Slow requests.
* Request dependencies.
* Resource discovery delays.
* Long server response times.
* Network contention.

**Initiator**

The initiator identifies what caused a request, such as an HTML document, stylesheet, or JavaScript module.

This is useful for tracing unexpected resource downloads.

# 🗁 Debugging API Performance

Frontend applications frequently depend on APIs.

A slow API can make an application feel unresponsive even when the frontend code is efficient.

Example:

```javascript
async function fetchProducts() {
  const start = performance.now();

  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const products = await response.json();

  const end = performance.now();

  console.log(`Request and parsing: ${end - start} ms`);

  return products;
}
```

This measures the elapsed time for the request and response parsing.

For deeper investigation, inspect the Network panel and distinguish:

* DNS lookup.
* Connection setup.
* TLS negotiation.
* Request sending.
* Waiting for response.
* Response download.
* Client-side processing.

**Common API optimization techniques**

* Reduce unnecessary requests.
* Use pagination.
* Avoid requesting unused fields.
* Compress responses.
* Use suitable caching.
* Reduce server processing time.
* Avoid duplicate requests.
* Use parallel requests when dependencies allow.
* Implement request cancellation when appropriate.

# 🗁 React Performance Debugging

React applications introduce additional performance considerations.

Common problems include:

* Unnecessary component renders.
* Expensive calculations.
* Large component trees.
* Repeated state updates.
* Unstable props.
* Excessive context updates.
* Large lists without virtualization.

**React Developer Tools**

React Developer Tools provides components and profiling features.

Install the browser extension and open its Profiler.

Record interactions to inspect:

* Components that rendered.
* Render duration.
* Commit duration.
* Render frequency.
* Why a component rendered, when supported.

**React Profiler component**

React also provides a `Profiler` component.

```jsx
import { Profiler } from "react";

function onRender(
  id,
  phase,
  actualDuration,
  baseDuration,
  startTime,
  commitTime
) {
  console.log({
    id,
    phase,
    actualDuration,
    baseDuration,
    startTime,
    commitTime,
  });
}

export default function App() {
  return (
    <Profiler
      id="Dashboard"
      onRender={onRender}
    >
      <Dashboard />
    </Profiler>
  );
}
```

Important values:

* `id`: Identifier of the profiled tree.
* `phase`: Indicates whether the commit was a mount or update.
* `actualDuration`: Time spent rendering the profiled tree for the current update.
* `baseDuration`: Estimated rendering cost without memoization optimizations.
* `startTime`: When React began rendering the update.
* `commitTime`: When React committed the update.

Profiling instrumentation has overhead. Use appropriate profiling builds and tools when investigating production-like performance.

# 🗁 Debugging Unnecessary React Renders

A component may render again when its state, props, or consumed context changes.

Example:

```jsx
function ProductList({ products }) {
  console.log("ProductList rendered");

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

Use React DevTools Profiler to determine whether these renders are expensive.

**Using React.memo**

```jsx
import { memo } from "react";

const ProductList = memo(function ProductList({
  products,
}) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
});

export default ProductList;
```

`memo` can skip rendering when props remain unchanged according to its comparison behavior.

It does not prevent rendering when the component's own state or consumed context changes.

**Using useMemo**

```jsx
import { useMemo } from "react";

function ProductList({ products, search }) {
  const filteredProducts = useMemo(() => {
    return products.filter((product) =>
      product.name
        .toLowerCase()
        .includes(search.toLowerCase())
    );
  }, [products, search]);

  return (
    <ul>
      {filteredProducts.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

`useMemo` can avoid repeating an expensive calculation when its dependencies remain unchanged.

**Using useCallback**

```jsx
import { useCallback, useState } from "react";

function ProductContainer({ products }) {
  const [selectedId, setSelectedId] = useState(null);

  const handleSelect = useCallback((id) => {
    setSelectedId(id);
  }, []);

  return (
    <ProductList
      products={products}
      selectedId={selectedId}
      onSelect={handleSelect}
    />
  );
}
```

`useCallback` caches a function definition between renders while its dependencies remain unchanged.

Use memoization when it addresses an identified performance problem rather than applying it automatically to every component.

# 🗁 Debugging Large DOM Trees

A large DOM tree can increase:

* Style calculation time.
* Layout cost.
* Memory consumption.
* Rendering complexity.

Example:

```jsx
function LargeList({ items }) {
  return (
    <div>
      {items.map((item) => (
        <div key={item.id}>
          <h3>{item.name}</h3>
          <p>{item.description}</p>
        </div>
      ))}
    </div>
  );
}
```

Rendering thousands of complex elements may affect performance.

Possible solutions:

* Paginate the data.
* Render fewer items initially.
* Use list virtualization.
* Simplify component structures.
* Avoid unnecessary nested elements.

**List virtualization**

Virtualization renders only the items currently needed for the visible area.

Libraries such as `react-window` can help implement virtualized lists.

This is especially useful for large datasets.

# 🗁 Debugging Memory Problems

Memory problems can cause:

* Increasing memory consumption.
* Slower interactions.
* Browser tab instability.
* Unexpected crashes.
* Performance degradation over time.

Common causes include:

* Event listeners that are never removed.
* Timers that continue running.
* Retained DOM references.
* Unbounded caches.
* Large objects held unnecessarily.
* Detached DOM nodes.
* Unclosed resources.

**Example: Event listener cleanup**

Problematic code:

```jsx
import { useEffect } from "react";

function WindowTracker() {
  useEffect(() => {
    window.addEventListener("resize", () => {
      console.log(window.innerWidth);
    });
  }, []);

  return null;
}
```

The listener is never removed.

Improved code:

```jsx
import { useEffect } from "react";

function WindowTracker() {
  useEffect(() => {
    function handleResize() {
      console.log(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener(
        "resize",
        handleResize
      );
    };
  }, []);

  return null;
}
```

React runs the cleanup when the effect is replaced or the component is removed.

**Using Chrome Memory tools**

Chrome DevTools provides memory profiling features.

Useful tools include:

* Heap snapshots.
* Allocation instrumentation.
* Allocation sampling.
* Memory timeline.

Take multiple heap snapshots and compare them to identify objects that remain in memory unexpectedly.

# 🗁 Debugging Event Listener Problems

Applications sometimes register too many event listeners.

For example, attaching an individual listener to hundreds of elements can create unnecessary overhead.

Event delegation can reduce the number of listeners.

```javascript
document
  .querySelector("#product-list")
  .addEventListener("click", (event) => {
    const button = event.target.closest(
      "[data-product-id]"
    );

    if (!button) {
      return;
    }

    const productId = button.dataset.productId;

    console.log("Selected:", productId);
  });
```

Instead of attaching a listener to every product button, one listener handles events through the parent element.

In React, use the framework's event handling model unless direct DOM event handling is specifically required.

# 🗁 Debugging CSS Performance

CSS can contribute to rendering costs.

Common issues include:

* Excessively complex selectors.
* Large DOM trees.
* Expensive visual effects.
* Animations that trigger layout.
* Excessive use of filters and shadows.
* Frequent style changes.

**Prefer efficient animation properties**

```css
.card {
  transition:
    transform 200ms ease,
    opacity 200ms ease;
}

.card:hover {
  transform: translateY(-4px);
  opacity: 0.95;
}
```

**Avoid unnecessary layout animations**

```css
/* Can trigger repeated layout work */
.card {
  transition: width 200ms ease;
}
```

When appropriate, animate transforms instead of dimensions.

**Use containment where appropriate**

CSS containment can limit the scope of certain layout, style, and paint calculations.

```css
.widget {
  contain: layout paint;
}
```

Containment changes rendering behavior and can affect positioning and clipping. Use it only when the component's layout requirements are compatible.

# 🗁 Debugging Images and Fonts

Large images and fonts can significantly affect page loading.

**Image debugging**

Inspect:

* Original image dimensions.
* Transferred file size.
* Image format.
* Loading priority.
* Responsive image selection.
* Lazy-loading behavior.

**Font debugging**

Inspect:

* Number of font files.
* Font file sizes.
* Font loading time.
* Unnecessary font weights.
* Font fallback behavior.
* Layout shifts during font loading.

Useful browser tools include:

* Network panel.
* Performance panel.
* Lighthouse.
* Rendering diagnostics.

# 🗁 Debugging Third-Party Scripts

Third-party scripts include resources loaded from external providers.

Examples:

* Analytics.
* Advertising.
* Chat widgets.
* Social media embeds.
* Tracking scripts.
* Payment integrations.

These scripts can introduce additional network requests and JavaScript execution.

Potential problems:

* Main-thread blocking.
* Slow external responses.
* Large script downloads.
* Unexpected layout changes.
* Excessive event listeners.

**Optimization strategies**

* Remove unused third-party scripts.
* Load non-critical scripts after important content.
* Use appropriate `async` or `defer` behavior.
* Load widgets only when needed.
* Use lightweight alternatives.
* Monitor third-party performance.

Example:

```html
<script
  src="https://example.com/analytics.js"
  async
></script>
```

The `async` attribute allows the script to download without blocking HTML parsing, but its execution can still occupy the main thread.

For scripts that should execute after HTML parsing and preserve their relative execution order, `defer` may be more appropriate.

# 🗁 Using Web Workers for Expensive Tasks

Web Workers execute JavaScript in a background worker thread instead of the main thread.

They are useful for CPU-intensive tasks that do not require direct DOM access.

Example worker file:

```javascript
// worker.js

self.addEventListener("message", (event) => {
  const numbers = event.data;

  const result = numbers.reduce(
    (total, number) => total + number,
    0
  );

  self.postMessage(result);
});
```

Main thread:

```javascript
const worker = new Worker(
  new URL("./worker.js", import.meta.url),
  {
    type: "module",
  }
);

worker.postMessage([10, 20, 30, 40]);

worker.addEventListener("message", (event) => {
  console.log("Result:", event.data);

  worker.terminate();
});
```

Advantages:

* Moves suitable calculations off the main thread.
* Helps maintain interface responsiveness.
* Supports parallel processing.

Limitations:

* Workers cannot directly manipulate the DOM.
* Data transfer has overhead.
* Worker lifecycle must be managed.
* Not every operation benefits from moving to a worker.

# 🗁 Debugging Performance in Next.js

Next.js applications include both client-side and server-side performance considerations.

Investigate the appropriate layer before optimizing.

**Client-side performance**

Inspect:

* JavaScript bundle size.
* Client Component rendering.
* Hydration.
* Image loading.
* Font loading.
* Navigation.
* Browser caching.

**Server-side performance**

Inspect:

* Server response time.
* Database queries.
* Server Component execution.
* API requests.
* Data fetching.
* Cache behavior.

**Build analysis**

Analyze production bundles to identify unexpectedly large dependencies.

For Next.js applications, the official bundle analyzer integrations can help identify large modules and chunks.

**Production builds**

Development mode is not representative of production performance.

Use:

```bash
npm run build
npm run start
```

Test the production build rather than relying only on the development server.

**Rendering strategy**

Review whether each page requires:

* Static rendering.
* Dynamic rendering.
* Server Components.
* Client Components.
* Streaming.

Avoid moving unnecessary work into the browser.

# 🗁 Performance Debugging Workflow

A structured debugging process makes optimization more reliable.

```text
Identify Performance Problem
           |
           v
Reproduce the Problem
           |
           v
Collect Measurements
           |
           v
Inspect Relevant Tools
           |
           v
Identify Root Cause
           |
           v
Apply Targeted Fix
           |
           v
Measure Again
           |
           v
Compare Results
           |
           v
Verify No Regressions
```

**Identify the problem**

Determine whether the issue involves loading, rendering, interaction, memory, or network performance.

**Reproduce the problem**

Use consistent steps and realistic conditions.

**Collect measurements**

Use browser developer tools and performance monitoring.

**Identify the root cause**

Determine which operation or resource is responsible.

**Apply a targeted fix**

Change only what is necessary to address the identified problem.

**Measure again**

Repeat the same test under comparable conditions.

**Verify improvements**

Ensure that the optimization improves the intended metric without introducing regressions elsewhere.

# 🗁 Performance Debugging Checklist

Use this checklist when investigating a slow frontend application.

**Loading performance**

* [ ] Inspect server response time.
* [ ] Inspect LCP.
* [ ] Check image sizes and formats.
* [ ] Check font loading.
* [ ] Inspect render-blocking resources.
* [ ] Review JavaScript bundle sizes.
* [ ] Check caching headers.

**JavaScript performance**

* [ ] Identify long tasks.
* [ ] Inspect expensive functions.
* [ ] Check event handler execution.
* [ ] Reduce unnecessary calculations.
* [ ] Consider Web Workers for suitable tasks.

**Rendering performance**

* [ ] Inspect layout calculations.
* [ ] Check for layout thrashing.
* [ ] Inspect paint activity.
* [ ] Review animations.
* [ ] Check DOM complexity.

**React performance**

* [ ] Profile component rendering.
* [ ] Identify unnecessary updates.
* [ ] Inspect context usage.
* [ ] Review expensive calculations.
* [ ] Consider list virtualization.

**Memory performance**

* [ ] Inspect heap snapshots.
* [ ] Check event listener cleanup.
* [ ] Check timers and subscriptions.
* [ ] Investigate detached DOM nodes.
* [ ] Review cache growth.

**Network performance**

* [ ] Inspect slow API requests.
* [ ] Review request duplication.
* [ ] Check response sizes.
* [ ] Inspect request waterfalls.
* [ ] Review CDN behavior.

**Production verification**

* [ ] Test a production build.
* [ ] Test on mobile devices.
* [ ] Compare field metrics.
* [ ] Verify Core Web Vitals.
* [ ] Monitor performance regressions.

# 🗁 Common Performance Debugging Mistakes

**Optimizing without measuring**

Changing code without identifying the actual bottleneck can waste time.

Measure before making changes.

**Using development performance as production evidence**

Development builds can include additional checks and tooling overhead.

Measure production builds for realistic results.

**Applying memoization everywhere**

Memoization introduces complexity and has its own costs.

Use profiling to determine whether it is beneficial.

**Ignoring the network**

Not every slow page is caused by JavaScript.

Inspect network requests and server response times.

**Ignoring mobile devices**

Desktop hardware can hide performance problems.

Test realistic mobile conditions.

**Optimizing the wrong metric**

Improving one measurement does not guarantee an improvement in the overall user experience.

Choose metrics based on the actual problem.

**Making too many changes simultaneously**

When multiple optimizations are applied at once, it becomes difficult to identify which change produced the improvement.

Make targeted changes and measure them independently when practical.

**Ignoring memory leaks**

A page may initially perform well but degrade after extended usage.

Test long-running sessions and repeated navigation.

# 🗁 Best Practices

* Establish performance baselines before optimization.
* Reproduce problems consistently.
* Use Chrome DevTools Performance and Network panels.
* Profile React components before applying memoization.
* Identify long tasks and main-thread blocking.
* Investigate layout thrashing and expensive rendering.
* Inspect memory usage over time.
* Optimize images, fonts, and JavaScript bundles.
* Monitor API response times.
* Test on realistic mobile devices.
* Measure production builds.
* Compare field data with lab measurements.
* Apply targeted optimizations.
* Verify improvements after every significant change.
* Monitor performance continuously after deployment.

# 🗁 Practical Exercises

**Exercise: Find a long task**

Create a page with a button that performs an expensive synchronous calculation.

* Record the interaction using Chrome DevTools.
* Identify the long task.
* Inspect its execution details.
* Divide the operation into smaller chunks.
* Compare the results.

**Exercise: Investigate React rendering**

Create a React application containing:

* A product list.
* A search input.
* A selected product state.
* Several child components.

Use React DevTools Profiler to identify unnecessary rendering.

Apply memoization only where it produces measurable improvements.

**Exercise: Investigate layout thrashing**

Create a page that repeatedly reads layout properties and modifies styles.

Record its performance.

Then group layout reads and writes.

Compare layout activity and execution time.

**Exercise: Investigate memory usage**

Create a React component that registers an event listener.

First, intentionally omit cleanup.

Mount and unmount the component repeatedly.

Then implement cleanup and inspect memory behavior.

**Exercise: Optimize a large list**

Create a list containing several thousand records.

Measure rendering and scrolling performance.

Compare:

* Rendering every item.
* Pagination.
* List virtualization.

**Exercise: Investigate network performance**

Create a page that loads several API resources and images.

Use Chrome DevTools Network to inspect:

* Request count.
* Transfer sizes.
* Request waterfalls.
* Slow responses.
* Duplicate requests.

Apply caching and resource optimization where appropriate.

**Exercise: Perform a complete performance audit**

Choose one of your frontend projects.

* Run Lighthouse.
* Inspect Core Web Vitals.
* Record JavaScript bundle sizes.
* Profile important interactions.
* Investigate memory usage.
* Identify the largest bottlenecks.
* Apply targeted improvements.
* Compare the final results with the original measurements.

Document the problems, solutions, and measured improvements.

# 🗁 Key Takeaways

* Performance debugging identifies the actual causes of frontend performance problems.
* The browser main thread is responsible for several important rendering and execution tasks.
* Long-running JavaScript can delay rendering and user interactions.
* Chrome DevTools provides Performance, Network, Memory, and Rendering diagnostics.
* The Performance API helps measure custom operations.
* Layout thrashing can cause unnecessary synchronous layout calculations.
* React DevTools Profiler helps identify expensive component rendering.
* Memory profiling helps identify leaks and unnecessary object retention.
* Web Workers move suitable CPU-intensive work away from the main thread.
* Network, image, font, and third-party script performance must also be investigated.
* Next.js performance debugging requires considering both client and server execution.
* Reliable optimization follows a measure, diagnose, fix, and verify workflow.
