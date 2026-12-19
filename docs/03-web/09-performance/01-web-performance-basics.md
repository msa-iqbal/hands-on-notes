# Web Performance Basics

Web performance is the study and optimization of how efficiently websites and web applications load, execute, respond to users, and render content.

A performant website delivers useful content quickly, responds smoothly to interactions, and maintains a stable visual layout across different devices and network conditions.

Understanding the fundamentals of web performance helps developers identify bottlenecks and make informed optimization decisions.

# 🗁 Understanding Page Load Performance

Page loading is a sequence of browser and network operations that transform a URL into an interactive web page.

A simplified loading process:

* The browser receives a navigation request.
* DNS resolves the domain name.
* A connection is established with the server.
* The browser sends an HTTP request.
* The server processes the request and returns a response.
* The browser parses HTML.
* The browser discovers and downloads resources.
* CSS is parsed and the CSSOM is constructed.
* JavaScript is downloaded and executed.
* The browser constructs the render tree.
* Layout, painting, and compositing produce the visible page.

Each stage can introduce delays.

For example:

* Slow DNS resolution delays connection establishment.
* Slow server processing increases response time.
* Large HTML responses take longer to transfer.
* Render-blocking CSS delays rendering.
* Large JavaScript bundles increase download and execution time.
* Unoptimized images delay important visual content.

# 🗁 Important Performance Concepts

**Latency**

Latency is the time required for data to travel between two points in a network.

High latency can make websites feel slow even when the available bandwidth is high.

**Bandwidth**

Bandwidth describes the maximum data transfer capacity of a network connection.

A connection with higher bandwidth can transfer more data per unit of time.

**Throughput**

Throughput is the actual amount of data successfully transferred over a period.

It depends on factors such as bandwidth, network congestion, latency, and protocol overhead.

**Time to First Byte (TTFB)**

TTFB measures the time from the start of a navigation request until the first byte of the response arrives.

It includes multiple stages, such as:

* Redirect handling.
* Service worker startup, when applicable.
* DNS lookup.
* Connection establishment.
* TLS negotiation.
* Request transmission.
* Server processing.

**First Contentful Paint (FCP)**

FCP measures the time from navigation until the browser renders the first content from the DOM.

Examples include text, images, SVG elements, and non-white canvas content.

**Largest Contentful Paint (LCP)**

LCP measures when the largest eligible content element visible within the viewport is rendered.

It commonly represents a prominent image, poster image, or text block.

**Interaction to Next Paint (INP)**

INP measures interaction responsiveness by observing interaction latency throughout a page visit.

It considers input delay, event processing, and presentation delay.

**Cumulative Layout Shift (CLS)**

CLS measures unexpected visual layout shifts during a page's lifecycle.

These metrics are covered in their dedicated documentation files.

# 🗁 Critical Rendering Path

The critical rendering path describes the sequence of steps the browser performs to convert HTML, CSS, and JavaScript into rendered pixels.

Its major stages include:

* DOM construction.
* CSSOM construction.
* Render tree construction.
* Layout.
* Paint.
* Compositing.

The critical rendering path is important because resources that block these stages can delay the first meaningful visual content.

For example, a stylesheet required for the initial page appearance can delay rendering until the browser has downloaded and processed it.

Optimizing the critical rendering path involves reducing unnecessary blocking resources and prioritizing content needed for the initial viewport.

# 🗁 Render-Blocking Resources

Some resources prevent the browser from rendering content until they are processed.

**CSS**

Stylesheets can block rendering because the browser needs style information to determine how elements should appear.

```html
<link rel="stylesheet" href="/css/styles.css" />
```

Strategies include:

* Remove unused CSS.
* Reduce stylesheet size.
* Split CSS when appropriate.
* Inline small critical CSS when beneficial.
* Load non-critical styles without delaying initial rendering when appropriate.

**JavaScript**

Classic scripts without `async` or `defer` can block HTML parsing.

```html
<script src="/js/app.js"></script>
```

Use appropriate loading strategies:

```html
<script defer src="/js/app.js"></script>
```

```html
<script async src="/js/analytics.js"></script>
```

Use `defer` for classic scripts that depend on parsed HTML or execution order. Use `async` for independent scripts that do not depend on a particular execution sequence.

Module scripts are deferred by default unless their loading behavior is changed.

# 🗁 Resource Optimization

Websites depend on different resources, and each resource type introduces performance considerations.

**HTML**

* Keep markup concise.
* Avoid unnecessary document complexity.
* Compress responses.
* Use efficient server-side rendering when appropriate.

**CSS**

* Remove unused rules.
* Minimize unnecessary selectors and declarations.
* Avoid excessive stylesheet dependencies.
* Prioritize critical styles.

**JavaScript**

* Remove unused code.
* Split large bundles.
* Load code when needed.
* Avoid expensive execution during initial rendering.
* Minimize unnecessary dependencies.

**Images**

* Choose appropriate formats.
* Resize images for their display dimensions.
* Use responsive image techniques.
* Compress images.
* Lazy-load offscreen images when appropriate.

**Fonts**

* Use appropriate font formats.
* Limit unnecessary font weights and styles.
* Subset fonts when beneficial.
* Use suitable font-display behavior.
* Preload critical fonts selectively.

# 🗁 Network Performance Fundamentals

Network performance affects how quickly resources reach the browser.

Important considerations include:

**HTTP caching**

Caching allows browsers and intermediary systems to reuse previously downloaded resources.

Useful HTTP headers include:

* `Cache-Control`
* `ETag`
* `Last-Modified`
* `Expires`

Example:

```http
Cache-Control: public, max-age=31536000, immutable
```

This is commonly appropriate for versioned static assets whose URLs change when their contents change.

**Compression**

Compression reduces the number of bytes transferred over the network.

Common technologies include:

* Gzip.
* Brotli.

Compression is particularly useful for text-based resources such as HTML, CSS, JavaScript, and JSON.

**Content Delivery Networks**

A CDN distributes content through geographically distributed servers.

Benefits include:

* Reduced distance between users and content.
* Faster static asset delivery.
* Reduced load on origin servers.
* Improved availability and scalability.

**Connection reuse**

HTTP connection reuse reduces the overhead of repeatedly establishing connections.

Modern HTTP protocols also provide improvements such as multiplexing and more efficient connection handling.

# 🗁 Browser Runtime Performance

A website can load quickly but still feel slow when its JavaScript execution blocks the browser.

The browser main thread performs important work, including:

* JavaScript execution.
* Event handling.
* DOM processing.
* Style calculation.
* Layout.
* Painting coordination.

Long-running tasks can prevent the browser from responding promptly to user interactions.

A task that occupies the main thread for more than 50 milliseconds is considered a long task by the browser's Long Tasks API.

Example of potentially expensive work:

```javascript
function processLargeDataset(items) {
  const results = [];

  for (const item of items) {
    results.push(expensiveCalculation(item));
  }

  return results;
}
```

Possible optimization strategies:

* Break large operations into smaller tasks.
* Avoid unnecessary DOM updates.
* Use Web Workers for suitable CPU-intensive operations.
* Debounce or throttle frequent event handlers when appropriate.
* Avoid unnecessary synchronous calculations.
* Profile execution using browser developer tools.

# 🗁 Main Thread and Web Workers

The main thread is responsible for much of the browser's user interface work.

JavaScript that occupies the main thread can delay input handling and rendering.

Web Workers allow suitable JavaScript operations to execute in a separate worker thread.

```javascript
// main.js

const worker = new Worker("/worker.js");

worker.postMessage({
  operation: "calculate",
  values: [10, 20, 30]
});

worker.addEventListener("message", (event) => {
  console.log("Worker result:", event.data);
});
```

```javascript
// worker.js

self.addEventListener("message", (event) => {
  const { values } = event.data;

  const result = values.reduce(
    (total, value) => total + value,
    0
  );

  self.postMessage(result);
});
```

Workers cannot directly manipulate the DOM.

They are useful for suitable background computation, data processing, and other tasks that do not require direct DOM access.

# 🗁 Measuring Performance

Performance optimization should begin with measurement.

Useful browser APIs include:

**Performance API**

The Performance API provides access to timing and performance entries.

```javascript
const navigationEntries = performance.getEntriesByType("navigation");

console.log(navigationEntries);
```

**Performance Observer**

`PerformanceObserver` allows applications to observe performance entries.

```javascript
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.startTime, entry.duration);
  }
});

observer.observe({
  type: "longtask",
  buffered: true
});
```

Browser support and available entry types vary. Check support before relying on a particular performance entry.

**Chrome DevTools**

Use the Performance panel to investigate:

* Main-thread activity.
* Long tasks.
* JavaScript execution.
* Rendering operations.
* Layout and paint events.
* Interaction delays.
* Frame rendering.

Use the Network panel to investigate:

* Request timing.
* Response sizes.
* Resource priorities.
* Caching behavior.
* Network bottlenecks.
* Slow API responses.

# 🗁 Field and Lab Measurement

Performance measurement should account for both controlled testing and real-world usage.

**Lab measurement**

Useful for:

* Reproducing problems.
* Comparing code changes.
* Investigating JavaScript execution.
* Identifying render-blocking resources.
* Testing under controlled network conditions.

Common tools include Lighthouse and WebPageTest.

**Field measurement**

Useful for:

* Understanding real user experiences.
* Monitoring production performance.
* Identifying device-specific issues.
* Detecting geographic differences.
* Measuring actual interaction responsiveness.

Common approaches include CrUX and Real User Monitoring.

A good optimization process uses lab measurements to investigate problems and field measurements to evaluate actual user outcomes.

# 🗁 Mobile Performance

Mobile devices often have different performance characteristics from desktop computers.

Common constraints include:

* Lower CPU performance.
* Limited memory.
* Variable network quality.
* Higher network latency.
* Smaller screens.
* Battery limitations.

Mobile-first performance optimization should consider these constraints.

Recommended practices:

* Serve appropriately sized images.
* Minimize JavaScript execution.
* Reduce unnecessary network requests.
* Avoid expensive animations.
* Optimize font delivery.
* Load below-the-fold content when needed.
* Test on realistic mobile hardware and network conditions.

Do not assume that a desktop performance score represents the experience on mobile devices.

# 🗁 Performance Optimization Principles

Effective performance engineering follows several principles.

**Measure before optimizing**

Identify actual bottlenecks instead of guessing.

**Prioritize user experience**

Focus on improvements that users can perceive.

**Optimize critical resources**

Prioritize resources required for the initial viewport and important interactions.

**Reduce unnecessary work**

Avoid downloading, parsing, executing, or rendering resources that are not needed.

**Use progressive loading**

Make useful content available early while loading secondary resources later.

**Avoid premature optimization**

Do not introduce complexity without evidence that it improves performance.

**Validate every change**

Compare measurements before and after optimization.

# 🗁 Common Performance Mistakes

* Optimizing based only on file size.
* Ignoring JavaScript execution time.
* Loading every resource immediately.
* Using oversized images.
* Preloading too many resources.
* Applying lazy loading to above-the-fold images indiscriminately.
* Adding unnecessary third-party scripts.
* Ignoring caching headers.
* Testing only on fast desktop hardware.
* Treating Lighthouse scores as the complete definition of performance.
* Ignoring real-user monitoring.
* Making changes without comparing results.

# 🗁 Practical Performance Checklist

**Loading**

* [ ] Server responses are reasonably fast.
* [ ] Critical resources are prioritized.
* [ ] Render-blocking resources are minimized.
* [ ] Images are appropriately sized and compressed.
* [ ] Fonts are optimized.
* [ ] Unnecessary JavaScript is removed.

**Runtime**

* [ ] Long-running main-thread tasks are minimized.
* [ ] DOM updates are efficient.
* [ ] Expensive calculations are optimized.
* [ ] Workers are used for suitable background tasks.
* [ ] Unnecessary event listeners and re-renders are avoided.

**Network**

* [ ] Static assets use appropriate caching.
* [ ] Text resources are compressed.
* [ ] Network requests are efficient.
* [ ] CDN delivery is considered where beneficial.
* [ ] API responses contain only necessary data.

**Measurement**

* [ ] Lab performance is measured.
* [ ] Real-user performance is monitored.
* [ ] Mobile performance is tested.
* [ ] Performance budgets are defined.
* [ ] Changes are validated against a baseline.

# 🗁 Summary

Web performance fundamentals cover resource loading, browser rendering, network communication, JavaScript execution, and user interaction responsiveness.

A performant application minimizes unnecessary work, prioritizes important content, uses resources efficiently, and responds quickly to user actions.

The most effective approach is to measure actual behavior, identify the largest bottlenecks, apply targeted optimizations, and continuously validate improvements.
