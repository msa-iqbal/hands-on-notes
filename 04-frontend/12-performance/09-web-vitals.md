# Web Vitals

Web Vitals are a set of metrics developed by Google to measure important aspects of the user experience on websites.

They help developers understand how users experience a webpage in terms of:

* Loading performance.
* Interactivity.
* Visual stability.
* Responsiveness.

A website can look visually attractive and still provide a poor user experience if it loads slowly, responds late to user actions, or shifts content unexpectedly.

Web Vitals provide measurable indicators that help identify and improve these problems.

# 🗁 Understanding Core Web Vitals

Core Web Vitals are a subset of Web Vitals focused on three important aspects of user experience:

* Largest Contentful Paint (LCP).
* Interaction to Next Paint (INP).
* Cumulative Layout Shift (CLS).

<text>These metrics measure loading performance, responsiveness, and visual stability.</text>

| Metric | Measures | Good |
| --- | --- | --- |
| LCP | Loading performance | 2.5 seconds or less |
| INP | Interaction responsiveness | 200 milliseconds or less |
| CLS | Visual stability | 0.1 or less |

These thresholds are evaluated at the 75th percentile of page visits, commonly reported separately for mobile and desktop.

# 🗁 Largest Contentful Paint (LCP)

Largest Contentful Paint measures how long it takes for the largest content element in the viewport to become visible.

The LCP element is commonly:

* A large hero image.
* A prominent banner.
* A large heading.
* A significant text block.
* A poster image.

Example:

```text
Page Navigation
      |
      v
HTML Document
      |
      v
Page Rendering
      |
      v
Largest Visible Content Appears
      |
      v
LCP Recorded
```

**LCP thresholds**

| Rating | LCP |
| --- | --- |
| Good | ≤ 2.5 seconds |
| Needs Improvement | > 2.5s and ≤ 4.0s |
| Poor | > 4.0 seconds |

**Common causes of poor LCP**

* Slow server response time.
* Large unoptimized images.
* Render-blocking CSS.
* Excessive JavaScript execution.
* Delayed resource discovery.
* Slow font loading.
* Unnecessary redirects.
* Poor CDN configuration.

**Improving LCP**

Optimize the resource responsible for the LCP element.

For an important hero image:

```html
<img
  src="/images/hero.webp"
  alt="Main promotional banner"
  width="1600"
  height="700"
  fetchpriority="high"
/>
```

Important considerations:

* Compress the image.
* Serve an appropriately sized image.
* Use modern image formats where suitable.
* Avoid lazy-loading the LCP image.
* Use `fetchpriority="high"` selectively.
* Ensure the browser can discover the resource early.
* Reduce server response time.
* Remove unnecessary render-blocking resources.

For an image used as a CSS background, consider whether an HTML image element would provide better resource discovery and accessibility.

# 🗁 Interaction to Next Paint (INP)

Interaction to Next Paint measures the responsiveness of a page to user interactions.

It evaluates the delay between an interaction and the next visual update presented by the browser.

Common interactions include:

* Clicking a button.
* Selecting a menu item.
* Typing into an input.
* Opening a dropdown.
* Interacting with a dialog.
* Submitting a form.

**INP thresholds**

| Rating | INP |
| --- | --- |
| Good | ≤ 200 ms |
| Needs Improvement | > 200 ms and ≤ 500 ms |
| Poor | > 500 ms |

**Understanding interaction processing**

An interaction generally involves several stages:

```text
User Interaction
       |
       v
Input Delay
       |
       v
Event Handler Processing
       |
       v
Presentation Delay
       |
       v
Next Visual Update
```

* Input delay: Time before the event handler can begin processing.
* Processing duration: Time spent executing event handlers and related JavaScript.
* Presentation delay: Time required to calculate and present the visual update.

**Common causes of poor INP**

* Long-running JavaScript tasks.
* Excessive event handler processing.
* Expensive rendering operations.
* Large DOM updates.
* Heavy synchronous calculations.
* Excessive third-party scripts.
* Unnecessary React component updates.

**Improving INP**

Break up long tasks:

```javascript
function processItems(items) {
  const chunkSize = 100;

  let index = 0;

  function processChunk() {
    const end = Math.min(
      index + chunkSize,
      items.length
    );

    for (; index < end; index++) {
      processItem(items[index]);
    }

    if (index < items.length) {
      setTimeout(processChunk, 0);
    }
  }

  processChunk();
}
```

This example divides work into smaller chunks, allowing the browser opportunities to process other tasks between chunks.

Other optimization techniques:

* Reduce unnecessary JavaScript execution.
* Avoid expensive synchronous operations in event handlers.
* Use Web Workers for suitable CPU-intensive tasks.
* Keep React component updates focused.
* Reduce unnecessary DOM changes.
* Use efficient event handling.
* Avoid excessive third-party scripts.

# 🗁 Cumulative Layout Shift (CLS)

Cumulative Layout Shift measures unexpected visual movement of page content.

A layout shift occurs when visible elements move without the user initiating that movement.

Example:

```text
Before Image Loads:

+--------------------------+
| Navigation               |
+--------------------------+
| Article Heading          |
+--------------------------+
| Article Text             |
+--------------------------+

After Image Loads:

+--------------------------+
| Navigation               |
+--------------------------+
| Large Image              |
+--------------------------+
| Article Heading          |
+--------------------------+
| Article Text             |
+--------------------------+
```

The article heading and text move downward because the image did not have reserved space.

**CLS thresholds**

| Rating | CLS |
| --- | --- |
| Good | ≤ 0.1 |
| Needs Improvement | > 0.1 and ≤ 0.25 |
| Poor | > 0.25 |

**Common causes of poor CLS**

* Images without dimensions.
* Dynamically injected advertisements.
* Late-loading web fonts.
* Content inserted above existing content.
* Embedded content without reserved dimensions.
* Animations that change layout properties.

**Improving CLS**

Specify image dimensions:

```html
<img
  src="/images/product.webp"
  alt="Product"
  width="800"
  height="600"
/>
```

Reserve space for responsive media:

```css
.product-image {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
```

Reserve space for advertisements:

```css
.advertisement {
  min-height: 250px;
}
```

Prefer animations using `transform` and `opacity` rather than properties that trigger layout changes.

For web fonts:

* Use appropriate fallback fonts.
* Configure `font-display` intentionally.
* Consider font metric overrides.
* Preload only critical fonts when beneficial.

# 🗁 Understanding Field Data and Lab Data

Web performance measurements can be collected in two main ways.

**Lab data**

Lab data is collected in a controlled testing environment.

It helps developers reproduce performance problems and investigate their causes.

Examples:

* Lighthouse.
* Chrome DevTools.
* WebPageTest.

Advantages:

* Repeatable testing conditions.
* Detailed diagnostic information.
* Useful during development.
* Helps compare changes.

Limitations:

* Does not necessarily represent actual user devices.
* Network and CPU conditions may differ from real-world usage.
* A single test cannot represent every user experience.

**Field data**

Field data comes from real users interacting with a website.

It reflects actual usage conditions, including:

* Different devices.
* Different network connections.
* Different browsers.
* Different geographical locations.
* Real user interactions.

Examples:

* Chrome UX Report (CrUX).
* Real User Monitoring (RUM).
* PageSpeed Insights field data.

Advantages:

* Represents real-world experiences.
* Reveals problems that controlled testing may miss.
* Helps evaluate production performance.

Limitations:

* Results depend on available traffic and collected data.
* It may take time to observe the effects of changes.
* It does not always provide enough diagnostic detail by itself.

**Important distinction:** Lab data helps diagnose performance. Field data helps determine how users actually experience the application.

# 🗁 Lighthouse

Lighthouse is an automated auditing tool available through Chrome DevTools and other development workflows.

It evaluates several aspects of a webpage, including:

* Performance.
* Accessibility.
* Best Practices.
* SEO.

**Running Lighthouse**

Open Chrome DevTools:

```text
Chrome
  |
  v
Developer Tools
  |
  v
Lighthouse
  |
  v
Select Device Mode
  |
  v
Analyze Page Load
  |
  v
Review Report
```

A Lighthouse performance report may include:

* First Contentful Paint (FCP).
* Largest Contentful Paint (LCP).
* Total Blocking Time (TBT).
* Cumulative Layout Shift (CLS).
* Speed Index.

INP is a field metric and is not directly measured by a standard Lighthouse navigation audit. Total Blocking Time is a useful lab diagnostic, but it is not interchangeable with INP.

# 🗁 First Contentful Paint (FCP)

First Contentful Paint measures the time from navigation until the browser renders the first content from the DOM.

Content may include:

* Text.
* Images.
* SVG elements.
* Non-white canvas elements.

FCP helps developers understand how quickly users see the first visible content.

**FCP thresholds**

| Rating | FCP |
| --- | --- |
| Good | ≤ 1.8 seconds |
| Needs Improvement | > 1.8s and ≤ 3.0s |
| Poor | > 3.0 seconds |

**Improving FCP**

* Reduce server response time.
* Avoid unnecessary redirects.
* Optimize critical CSS.
* Reduce render-blocking resources.
* Improve resource delivery.
* Minimize unnecessary JavaScript.

# 🗁 Time to First Byte (TTFB)

Time to First Byte measures the time between a request being initiated and the first byte of the response arriving.

It provides insight into server and network response performance.

A simplified breakdown:

```text
Request
   |
   v
Redirects
   |
   v
Connection Setup
   |
   v
Server Processing
   |
   v
First Response Byte
```

**TTFB thresholds**

| Rating | TTFB |
| --- | --- |
| Good | ≤ 800 ms |
| Needs Improvement | > 800 ms and ≤ 1800 ms |
| Poor | > 1800 ms |

**Improving TTFB**

* Reduce server-side processing time.
* Optimize database queries.
* Use suitable caching.
* Use geographically appropriate CDN infrastructure.
* Reduce unnecessary redirects.
* Optimize backend dependencies.
* Improve hosting and server configuration.

TTFB is an important diagnostic metric, but it is not itself one of the three Core Web Vitals.

# 🗁 Total Blocking Time (TBT)

Total Blocking Time measures the total blocking portion of long tasks between First Contentful Paint and Time to Interactive in a Lighthouse navigation audit.

A task is considered a long task when it occupies the main thread for more than 50 milliseconds.

The blocking portion of a task is its duration beyond 50 milliseconds.

Example:

```text
Task A:  80 ms
Blocking: 30 ms

Task B: 120 ms
Blocking: 70 ms

Task C:  40 ms
Blocking:  0 ms

Total Blocking Time: 100 ms
```

**TBT thresholds**

| Rating | TBT |
| --- | --- |
| Good | ≤ 200 ms |
| Needs Improvement | > 200 ms and ≤ 600 ms |
| Poor | > 600 ms |

These are Lighthouse scoring thresholds commonly used for lab analysis.

**Improving TBT**

* Reduce JavaScript bundle size.
* Split large JavaScript bundles.
* Defer non-critical scripts.
* Break up long tasks.
* Remove unnecessary third-party scripts.
* Reduce expensive initialization.
* Move suitable CPU-intensive work to Web Workers.

TBT is a lab metric and a useful diagnostic for responsiveness. It does not replace field-measured INP.

# 🗁 Speed Index

Speed Index measures how quickly visible page content is populated during loading.

It evaluates the visual progression of the page rather than measuring a single resource or interaction.

A lower Speed Index generally indicates that visible content appears sooner.

**Improving Speed Index**

* Render important content early.
* Optimize above-the-fold images.
* Reduce render-blocking resources.
* Avoid unnecessary client-side rendering delays.
* Prioritize critical CSS and resources.

# 🗁 Core Web Vitals in React

React applications can experience performance problems caused by unnecessary rendering, expensive calculations, and large JavaScript bundles.

**Reducing unnecessary rendering**

```jsx
import { memo } from "react";

const ProductCard = memo(function ProductCard({
  product,
}) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>{product.price}</p>
    </article>
  );
});

export default ProductCard;
```

`memo` can prevent some unnecessary component renders when props remain unchanged.

It should be used when profiling shows a meaningful benefit.

**Splitting application code**

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(
  () => import("./Dashboard")
);

export default function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

This allows the dashboard module to be loaded separately when required.

**Optimizing event handlers**

Avoid expensive synchronous work inside frequently triggered event handlers.

For suitable CPU-intensive operations, consider Web Workers.

**Optimizing images**

Use responsive image resources and appropriate loading priorities.

**Controlling component state**

Keep state close to the components that need it and avoid unnecessary application-wide updates.

# 🗁 Measuring Web Vitals in JavaScript

The `web-vitals` library provides APIs for collecting Core Web Vitals and related metrics.

Install:

```bash
npm install web-vitals
```

Create a measurement module:

```javascript
import {
  onCLS,
  onINP,
  onLCP,
} from "web-vitals";

function sendToAnalytics(metric) {
  const body = JSON.stringify({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    id: metric.id,
  });

  const blob = new Blob([body], {
    type: "application/json",
  });

  if (navigator.sendBeacon) {
    navigator.sendBeacon("/api/analytics", blob);
  } else {
    fetch("/api/analytics", {
      method: "POST",
      body,
      headers: {
        "Content-Type": "application/json",
      },
      keepalive: true,
    }).catch(() => {});
  }
}

onCLS(sendToAnalytics);
onINP(sendToAnalytics);
onLCP(sendToAnalytics);
```

This example collects:

* CLS.
* INP.
* LCP.

The metrics are sent to an application endpoint for analysis.

A production implementation should also consider:

* User consent and privacy requirements.
* Sampling.
* Duplicate reporting.
* Session and page identification.
* Backend validation.
* Analytics storage.
* Appropriate metric aggregation.

Avoid sending personally identifiable information as part of performance telemetry.

# 🗁 Real User Monitoring (RUM)

Real User Monitoring collects performance information from actual users.

RUM helps developers understand how their applications behave in production.

A typical architecture:

```text
User Browser
     |
     v
Web Vitals Collection
     |
     v
Analytics Endpoint
     |
     v
Metrics Storage
     |
     v
Dashboard
     |
     v
Performance Analysis
```

RUM can provide information about:

* LCP distribution.
* INP distribution.
* CLS distribution.
* Device categories.
* Browser versions.
* Network conditions.
* Page-specific performance.

Popular monitoring platforms include:

* Google Analytics.
* Sentry.
* New Relic.
* Datadog.
* SpeedCurve.

The choice depends on monitoring requirements, data retention, privacy constraints, and budget.

# 🗁 PageSpeed Insights

PageSpeed Insights is a tool for evaluating webpage performance.

It combines available field data from the Chrome UX Report with Lighthouse lab analysis.

A typical workflow:

```text
Enter Page URL
      |
      v
Run Analysis
      |
      v
Review Field Data
      |
      v
Review Lab Data
      |
      v
Identify Opportunities
      |
      v
Optimize Application
      |
      v
Measure Again
```

It can help identify:

* Poor Core Web Vitals.
* Render-blocking resources.
* Large image downloads.
* Unused JavaScript.
* Excessive network requests.
* Long main-thread tasks.

Not every URL has sufficient field data. When URL-level data is unavailable, origin-level data may be shown if available.

# 🗁 Web Vitals and SEO

Core Web Vitals are part of Google's page experience considerations.

They provide measurable signals related to user experience.

However:

* Good Core Web Vitals do not guarantee higher search rankings.
* Poor scores do not automatically mean a page cannot rank.
* Relevance and content quality remain important.
* Technical SEO and performance should be considered together.

Optimizing Core Web Vitals improves user experience regardless of ranking impact.

# 🗁 Common Web Vitals Optimization Mistakes

**Optimizing only Lighthouse scores**

A high lab score does not guarantee that real users have a good experience.

Monitor field data as well.

**Confusing TBT with INP**

TBT is a lab metric. INP measures real interaction responsiveness in field usage.

Use each metric for its intended purpose.

**Lazy-loading the LCP image**

Deferring the main hero image can make LCP worse.

Prioritize critical images.

**Ignoring mobile performance**

Mobile devices often have slower CPUs and network connections.

Test realistic mobile conditions.

**Overusing JavaScript optimization techniques**

Adding memoization everywhere does not automatically improve performance.

Profile first.

**Ignoring third-party scripts**

Analytics, advertising, and embedded widgets can consume main-thread time.

Measure their actual impact.

**Optimizing only one page**

Different routes can have different performance bottlenecks.

Measure important page templates and user journeys.

**Making changes without measurement**

Performance improvements should be verified.

Compare measurements before and after optimization.

# 🗁 Best Practices

* Monitor LCP, INP, and CLS regularly.
* Use field data to understand actual user experience.
* Use Lighthouse for controlled diagnostics.
* Optimize the LCP resource.
* Reduce long-running JavaScript tasks.
* Avoid unnecessary React rendering.
* Reserve space for images and dynamic content.
* Optimize fonts and critical resources.
* Reduce unnecessary third-party scripts.
* Test on realistic mobile devices and network conditions.
* Measure important routes independently.
* Track performance regressions after deployments.
* Use the 75th percentile when evaluating Core Web Vitals.
* Prioritize changes based on actual user impact.

# 🗁 Practical Exercises

**Exercise: Run a Lighthouse audit**

Choose a website and run Lighthouse.

Record:

* Performance score.
* LCP.
* FCP.
* CLS.
* TBT.
* Speed Index.

Identify the three most important optimization opportunities.

**Exercise: Improve LCP**

Create a page with a large hero image.

* Inspect the image resource.
* Compress the image.
* Generate responsive variants.
* Remove lazy loading from the critical image.
* Apply suitable loading priority.

Compare LCP before and after.

**Exercise: Investigate INP**

Create a page with an expensive interaction.

For example, render a large list after clicking a button.

* Measure the interaction.
* Inspect the main thread.
* Identify long tasks.
* Break up expensive work.
* Compare responsiveness.

**Exercise: Fix CLS**

Create a page with images and dynamically loaded content.

Measure CLS.

Then:

* Add image dimensions.
* Reserve space for dynamic content.
* Improve font fallback behavior.
* Avoid inserting content above existing content.

Compare the results.

**Exercise: Implement Web Vitals reporting**

Install `web-vitals`.

Collect:

* LCP.
* INP.
* CLS.

Send the measurements to a test analytics endpoint.

Inspect the received data and verify that metrics are recorded correctly.

**Exercise: Compare lab and field data**

Choose a production website with available CrUX data.

Compare:

* Lighthouse measurements.
* Field Core Web Vitals.
* Mobile and desktop results.

Identify why controlled lab measurements may differ from real-user experiences.

# 🗁 Key Takeaways

* Web Vitals measure important aspects of web user experience.
* Core Web Vitals consist of LCP, INP, and CLS.
* LCP measures loading performance.
* INP measures interaction responsiveness.
* CLS measures unexpected visual movement.
* FCP, TTFB, TBT, and Speed Index provide additional diagnostic information.
* Lab data supports controlled performance investigation.
* Field data represents actual user experiences.
* Lighthouse helps identify performance problems.
* The `web-vitals` library supports real-user metric collection.
* RUM helps monitor production performance.
* Performance optimization should be driven by measurement rather than assumptions.
