# Frontend Performance Basics

Frontend performance is the measure of how efficiently a web application loads, renders, responds to user interactions, and maintains a smooth experience across different devices and network conditions.

A performant frontend does more than load quickly. It helps users understand what is happening, interact without unnecessary delays, and navigate an interface without unexpected visual changes.

Performance is an essential part of frontend engineering because it directly affects usability, accessibility, user satisfaction, and application reliability.

# 🗁 What Is Frontend Performance?

Frontend performance describes how efficiently the browser delivers and executes the resources required to display and operate a web application.

It includes several dimensions:

* **Loading performance:** How quickly the application starts displaying useful content.
* **Runtime performance:** How efficiently JavaScript executes and the application updates.
* **Interaction performance:** How quickly the interface responds to user input.
* **Visual stability:** Whether content remains stable instead of unexpectedly shifting.
* **Resource efficiency:** How effectively the application uses network bandwidth, memory, CPU, and other resources.

A frontend application can perform well in one area while performing poorly in another.

For example:

* A page might load quickly but become unresponsive when a user opens a complex dropdown.
* A dashboard might respond quickly but repeatedly shift its layout while images load.
* A website might have excellent performance on a desktop but struggle on low-end mobile devices.

Good performance engineering considers the entire user experience.

# 🗁 Why Frontend Performance Matters

Frontend performance affects both users and the business.

**User experience**

* Users can access information without unnecessary waiting.
* Interactions feel immediate and predictable.
* Navigation becomes smoother.
* Content remains visually stable.
* The application works more reliably on different devices.

**Business impact**

* Better user engagement.
* Reduced abandonment caused by slow experiences.
* Improved conversion opportunities.
* Better customer satisfaction.
* More efficient use of infrastructure and network resources.

**Engineering impact**

* More predictable application behavior.
* Better resource utilization.
* Easier identification of performance regressions.
* More maintainable performance standards.

Performance should be treated as an ongoing engineering requirement rather than a final optimization task.

# 🗁 Perceived Performance vs Measured Performance

Frontend performance has two important perspectives.

**Measured performance**

Measured performance describes observable technical behavior using metrics and profiling tools.

Examples include:

* Largest Contentful Paint (LCP).
* Interaction to Next Paint (INP).
* Cumulative Layout Shift (CLS).
* Time to First Byte (TTFB).
* Total Blocking Time (TBT).
* JavaScript execution time.
* Network request duration.

**Perceived performance**

Perceived performance describes how fast an application feels to its users.

For example, a user might perceive an application as responsive when:

* A button immediately displays a loading state.
* Navigation provides instant visual feedback.
* A skeleton placeholder appears while content loads.
* Previously visited content appears immediately.
* Long-running operations provide progress information.

An operation may still require several seconds, but clear feedback makes the experience feel more responsive.

**Important distinction:**

Perceived performance does not replace actual performance.

A loading animation cannot compensate for unnecessarily slow application behavior. The goal is to improve actual performance while communicating progress effectively.

# 🗁 Core Areas of Frontend Performance

Frontend performance can be divided into several engineering areas.

**Loading performance**

Loading performance concerns how quickly a page becomes useful.

Important considerations:

* HTML response time.
* CSS and JavaScript delivery.
* Critical resource loading.
* Image loading.
* Font loading.
* Server response time.
* Network latency.

**Runtime performance**

Runtime performance concerns how efficiently the application operates after loading.

Important considerations:

* JavaScript execution.
* React rendering.
* DOM updates.
* Event handling.
* Memory consumption.
* Layout and paint operations.

**Interaction performance**

Interaction performance concerns the responsiveness of user interactions.

Examples:

* Clicking buttons.
* Opening menus.
* Typing into search fields.
* Submitting forms.
* Navigating between application sections.
* Updating complex tables.

Long-running JavaScript tasks can prevent the browser from responding promptly.

**Visual stability**

Visual stability concerns unexpected changes in page layout.

Examples of unstable behavior:

* An image loads without reserved dimensions and pushes content downward.
* An advertisement appears above an existing paragraph.
* A font swap changes text dimensions.
* A component expands unexpectedly after rendering.

Reserving space for content and controlling layout changes helps maintain visual stability.

**Resource efficiency**

Resource efficiency concerns how effectively an application uses available resources.

Examples:

* Avoiding unnecessary JavaScript execution.
* Reducing redundant network requests.
* Reusing cached resources.
* Optimizing image delivery.
* Avoiding excessive DOM elements.
* Preventing memory leaks.

# 🗁 Understanding the Browser Rendering Process

A browser transforms application resources into pixels displayed on the screen.

A simplified rendering pipeline looks like this:

```text
HTML
 |
 v
DOM Construction
 |
 v
CSS
 |
 v
CSSOM Construction
 |
 v
DOM + CSSOM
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
Pixels on Screen
```

The major stages are:

* **DOM construction:** The browser parses HTML and builds the Document Object Model.
* **CSSOM construction:** The browser processes CSS and creates the CSS Object Model.
* **Render tree:** The browser combines relevant DOM and CSS information.
* **Layout:** The browser calculates element dimensions and positions.
* **Paint:** The browser draws visual properties such as text, backgrounds, and borders.
* **Compositing:** The browser combines rendered layers into the final displayed image.

JavaScript can influence this process by changing the DOM, CSS, or application state.

Understanding these stages helps identify why certain frontend operations are expensive.

For example, repeatedly changing an element's dimensions can trigger layout calculations, while unnecessary DOM updates can increase rendering work.

# 🗁 Main Thread and Browser Responsiveness

The browser's main thread handles many important frontend operations.

These include:

* JavaScript execution.
* DOM processing.
* Style calculations.
* Layout calculations.
* Event handling.
* Some rendering-related work.

When JavaScript occupies the main thread for too long, the browser may be unable to process user interactions promptly.

Consider this example:

```javascript
const start = performance.now();

while (performance.now() - start < 3000) {
  // Simulates expensive synchronous work.
}

console.log("Finished");
```

This loop blocks the main thread for approximately three seconds.

During that time, the browser may struggle to:

* Respond to clicks.
* Process keyboard input.
* Update animations.
* Render pending visual changes.

A task that occupies the main thread for more than 50 milliseconds is generally classified as a long task.

Long tasks can be addressed through techniques such as:

* Breaking work into smaller tasks.
* Avoiding unnecessary synchronous computation.
* Moving suitable computation into Web Workers.
* Reducing expensive rendering operations.
* Scheduling non-critical work appropriately.

# 🗁 Network Fundamentals and Performance

Network behavior has a significant impact on frontend loading performance.

Two important concepts are latency and bandwidth.

**Latency**

Latency is the time required for data to travel between two points in a network.

High latency increases the delay before a request receives a response.

**Bandwidth**

Bandwidth describes the maximum data transfer capacity of a network connection.

Low bandwidth increases the time required to transfer large resources.

These concepts are related but not interchangeable.

For example:

* A connection can have high bandwidth but high latency.
* A connection can have low latency but limited bandwidth.

Frontend applications should account for both.

**Other important network considerations:**

* Number of network requests.
* Response payload size.
* Server processing time.
* DNS resolution.
* TLS connection establishment.
* Connection reuse.
* Compression.
* CDN distribution.

A page that loads many small resources can suffer from request overhead, especially on high-latency connections.

A page that loads a few extremely large resources can suffer from transfer time and memory consumption.

Performance optimization requires understanding the actual bottleneck.

# 🗁 Critical Rendering Path

The critical rendering path is the sequence of operations required for the browser to render the initial page content.

Resources that block or delay this process can negatively affect loading performance.

For example:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />

    <title>Performance Example</title>

    <link rel="stylesheet" href="/styles.css" />
  </head>

  <body>
    <h1>Welcome</h1>

    <p>Application content</p>

    <script src="/app.js"></script>
  </body>
</html>
```

The browser must process the HTML and relevant CSS before it can fully calculate and render the page.

A traditional script without `async` or `defer` can block HTML parsing while it is fetched and executed.

For a non-module script that does not need to execute during HTML parsing, `defer` is often appropriate:

```html
<script src="/app.js" defer></script>
```

For JavaScript modules:

```html
<script type="module" src="/app.js"></script>
```

Module scripts are deferred by default.

Critical rendering path optimization focuses on delivering important resources efficiently without delaying the initial visual experience.

# 🗁 Performance Budgets

A performance budget defines acceptable limits for an application's performance characteristics.

It helps teams prevent performance regressions as an application grows.

A performance budget can cover:

* JavaScript bundle size.
* CSS file size.
* Image dimensions and file size.
* Number of network requests.
* Largest Contentful Paint.
* Interaction to Next Paint.
* Cumulative Layout Shift.
* Total page transfer size.

Example performance budget:

| Metric | Example target |
| --- | ---: |
| LCP | At most 2.5 seconds |
| INP | At most 200 milliseconds |
| CLS | At most 0.1 |
| Initial JavaScript | At most 200 KB |
| Initial CSS | At most 100 KB |
| Critical image | At most 150 KB |

These resource limits are illustrative project-specific budgets, not universal web standards. Actual limits should reflect application requirements and measurement conditions.

Core Web Vitals use the following thresholds for a good user experience when measured at the 75th percentile:

| Metric | Good threshold |
| --- | ---: |
| LCP | ≤ 2.5 seconds |
| INP | ≤ 200 milliseconds |
| CLS | ≤ 0.1 |

A performance budget makes optimization measurable and helps developers identify problems before they reach production.

# 🗁 Performance Measurement: Lab vs Field Data

Performance can be measured using two complementary approaches.

**Lab data**

Lab data is collected in a controlled testing environment.

Examples:

* Lighthouse audits.
* Chrome DevTools performance recordings.
* Local browser profiling.
* Automated performance tests.

Advantages:

* Repeatable testing conditions.
* Easier debugging.
* Detailed diagnostic information.
* Useful for comparing changes.

Limitations:

* May not represent real user devices.
* May not reproduce real network conditions.
* Cannot fully represent every production scenario.

**Field data**

Field data is collected from actual users interacting with the application.

Examples:

* Chrome User Experience Report (CrUX).
* Real User Monitoring (RUM).
* Production analytics with performance measurements.

Advantages:

* Represents real user environments.
* Includes different devices and network conditions.
* Reveals production performance problems.
* Helps identify issues that controlled tests may miss.

Limitations:

* Results vary between users.
* Reproducing a specific issue can be difficult.
* Aggregated data may hide individual problems.

**Why both matter**

Lab testing helps developers diagnose and prevent problems.

Field monitoring helps determine whether those improvements actually benefit users.

A reliable performance strategy uses both.

# 🗁 The Performance Optimization Lifecycle

Frontend performance optimization should follow a repeatable engineering process.

```text
Establish Baseline
       |
       v
Measure Performance
       |
       v
Identify Bottlenecks
       |
       v
Prioritize Problems
       |
       v
Implement Optimization
       |
       v
Measure Again
       |
       v
Validate Improvements
       |
       v
Monitor Production
       |
       +------> Repeat
```

**Establish a baseline**

Measure the current application before making changes.

Without a baseline, it is difficult to determine whether an optimization actually improved performance.

**Measure performance**

Collect relevant metrics using browser tools and performance monitoring.

**Identify bottlenecks**

Determine which resources, operations, or rendering activities are responsible for delays.

**Prioritize problems**

Focus on issues with the greatest user impact.

A large performance improvement to a frequently visited page is generally more valuable than a minor improvement to an rarely used component.

**Implement optimization**

Apply targeted changes rather than optimizing randomly.

**Validate improvements**

Repeat measurements under comparable conditions.

**Monitor production**

Observe real user performance and identify regressions.

# 🗁 Common Frontend Performance Problems

Several problems frequently affect frontend applications.

**Unnecessary JavaScript**

Large amounts of JavaScript increase transfer, parsing, compilation, and execution costs.

**Excessive rendering**

Unnecessary component updates and expensive rendering operations can reduce responsiveness.

**Large network payloads**

Oversized images, fonts, stylesheets, and scripts increase loading time.

**Unoptimized images**

Serving unnecessarily large images wastes bandwidth and delays visual rendering.

**Render-blocking resources**

Some CSS and JavaScript resources delay the browser's ability to display content.

**Excessive network requests**

Many independent requests can introduce additional connection and scheduling overhead.

**Layout thrashing**

Repeatedly alternating between layout reads and DOM writes can trigger unnecessary synchronous layout calculations.

Example of potentially expensive code:

```javascript
const elements = document.querySelectorAll(".item");

elements.forEach((element) => {
  const height = element.offsetHeight;

  element.style.height = `${height + 10}px`;
});
```

A better approach is to separate layout reads from writes:

```javascript
const elements = [...document.querySelectorAll(".item")];

const heights = elements.map((element) => {
  return element.offsetHeight;
});

elements.forEach((element, index) => {
  element.style.height = `${heights[index] + 10}px`;
});
```

This reduces repeated read-write alternation, although the browser may still need to perform layout work.

**Poor caching strategy**

Repeatedly downloading unchanged resources wastes network resources and increases loading time.

**Memory leaks**

Unreleased event listeners, subscriptions, timers, and retained objects can increase memory consumption over time.

# 🗁 Frontend Performance Tools

Several tools help developers measure, inspect, and diagnose performance.

**Chrome DevTools**

Useful for:

* Network request analysis.
* JavaScript profiling.
* Main-thread inspection.
* Rendering performance.
* Memory profiling.
* Layout debugging.

**Lighthouse**

Useful for:

* Performance audits.
* Accessibility audits.
* Best-practice checks.
* SEO checks.
* Performance diagnostics.

**PageSpeed Insights**

Useful for:

* Lab performance information.
* Available real-world performance data.
* Core Web Vitals evaluation.
* Optimization recommendations.

**WebPageTest**

Useful for:

* Detailed loading analysis.
* Waterfall inspection.
* Different device and network configurations.
* Comparing page-loading behavior.

**React Developer Tools**

Useful for:

* Component inspection.
* React component profiling.
* Identifying unnecessary component rendering.
* Investigating rendering behavior.

No single tool provides a complete picture. Choose tools based on the problem being investigated.

# 🗁 Practical Performance Investigation

Consider a dashboard with the following problems:

* The initial page takes several seconds to display useful content.
* A large table becomes slow when filtering.
* Images shift the layout while loading.
* Navigation feels unresponsive on lower-end devices.

A practical investigation would look like this:

**Initial loading**

Use the Network panel to identify:

* Slow server responses.
* Large resources.
* Unnecessary requests.
* Render-blocking resources.

Use Lighthouse to inspect loading-related opportunities.

**Slow table filtering**

Use the Performance panel and React Profiler to investigate:

* Long-running JavaScript tasks.
* Expensive calculations.
* Excessive component rendering.
* Large DOM updates.

**Layout shifts**

Inspect images and dynamically inserted elements.

Ensure that appropriate dimensions or aspect ratios are reserved before content loads.

**Unresponsive navigation**

Record a performance trace while interacting with the application.

Inspect long tasks, event handlers, and expensive rendering operations.

After identifying the causes, implement targeted optimizations and measure again.

# 🗁 Best Practices

* Measure before optimizing.
* Optimize real user problems instead of guessing.
* Establish performance budgets early.
* Consider low-end devices and slower network connections.
* Prioritize critical content.
* Avoid unnecessary JavaScript execution.
* Keep network payloads reasonable.
* Reserve space for images and dynamically loaded content.
* Avoid long-running main-thread tasks.
* Use browser profiling tools to investigate bottlenecks.
* Monitor performance after deployment.
* Validate improvements using comparable measurements.
* Treat performance as an ongoing engineering responsibility.

# 🗁 Practical Exercises

**Exercise: Establish a performance baseline**

Choose an existing frontend application.

* Run a Lighthouse audit.
* Record its LCP, INP, and CLS values when available.
* Record its initial JavaScript and CSS transfer sizes.
* Inspect its Network waterfall.
* Save the results for comparison.

**Exercise: Investigate main-thread blocking**

Create a page containing an intentionally expensive synchronous JavaScript operation.

* Record the page using Chrome DevTools Performance.
* Locate the long task.
* Observe how the browser responds during execution.
* Break the work into smaller tasks.
* Compare the resulting interaction behavior.

**Exercise: Identify layout shifts**

Create a page containing images without reserved dimensions.

* Observe how the page changes when images load.
* Add appropriate width and height attributes.
* Repeat the test.
* Compare layout stability.

**Exercise: Create a performance budget**

For a sample application, define limits for:

* LCP.
* INP.
* CLS.
* JavaScript transfer size.
* CSS transfer size.
* Image transfer size.

Explain why each limit is appropriate for the application.

**Exercise: Build an optimization report**

Choose one performance issue and document:

* The observed problem.
* The measurement method.
* The suspected bottleneck.
* The implemented optimization.
* Before-and-after measurements.
* Whether the change improved the user experience.

# 🗁 Key Takeaways

* Frontend performance covers loading, runtime execution, interaction responsiveness, visual stability, and resource efficiency.
* Perceived performance and measured performance are related but different.
* The browser rendering pipeline explains how application resources become visible pixels.
* Long-running JavaScript tasks can block the main thread and delay interactions.
* Network latency and bandwidth affect loading in different ways.
* Performance budgets establish measurable engineering limits.
* Lab testing and real-user monitoring provide complementary insights.
* Optimization should follow a measure, diagnose, improve, and validate workflow.
* Performance is an ongoing responsibility throughout application development and maintenance.
