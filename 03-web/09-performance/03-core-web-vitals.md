# Core Web Vitals

Core Web Vitals are a set of standardized web performance metrics developed by Google to measure important aspects of real-world user experience.

They focus on three major dimensions:

* **Loading performance:** How quickly the main content becomes visible.
* **Interactivity:** How quickly the page responds to user interactions.
* **Visual stability:** How much the page layout shifts unexpectedly.

The current Core Web Vitals consist of:

* Largest Contentful Paint (LCP).
* Interaction to Next Paint (INP).
* Cumulative Layout Shift (CLS).

These metrics help developers evaluate website performance using measurable user-experience signals.

# 🗁 Why Core Web Vitals Matter

A website can technically finish loading while still providing a poor user experience.

For example:

* A large hero image takes several seconds to appear.
* A button responds slowly after being clicked.
* Page content unexpectedly moves while a user is reading.
* A form becomes unresponsive during JavaScript execution.

Core Web Vitals help identify these problems.

They are useful for:

* Measuring real-world website performance.
* Identifying user-experience problems.
* Establishing performance targets.
* Monitoring production applications.
* Evaluating optimization improvements.
* Supporting search performance analysis.

Core Web Vitals are also used as part of Google's page experience considerations, but achieving perfect scores does not guarantee higher search rankings.

# 🗁 The Three Core Web Vitals

```mermaid
flowchart TD
    A["Google Core Web Vitals"] --> B["LCP"]
    A --> C["INP"]
    A --> D["CLS"]

    B --> E["Largest Contentful Paint"]
    C --> F["Interaction to Next Paint"]
    D --> G["Cumulative Layout Shift"]

    E --> H["Loading Performance"]
    F --> I["Interactivity"]
    G --> J["Visual Stability"]

    H --> K["User Experience"]
    I --> K
    J --> K
```

| Metric | Measures | Good Threshold |
| --- | --- | --- |
| LCP | Loading performance | ≤ 2.5 seconds |
| INP | Interaction responsiveness | ≤ 200 milliseconds |
| CLS | Visual stability | ≤ 0.1 |

These thresholds are evaluated at the 75th percentile of page visits.

The assessment is performed separately for mobile and desktop experiences when sufficient field data is available.

A page should meet the good threshold for all three metrics to achieve a good Core Web Vitals assessment.

# 🗁 Largest Contentful Paint (LCP)

LCP measures how long it takes for the largest eligible content element visible within the viewport to render.

It helps developers understand when the main content becomes visible to users.

Common LCP elements include:

* Large images.
* Hero images.
* Poster images.
* Background images loaded through CSS.
* Large text blocks.

```mermaid
flowchart TD
    A["User Navigates to Web Page"] --> B["Browser Requests HTML"]
    B --> C["HTML Parsing"]
    C --> D["Load CSS, JavaScript, and Images"]
    D --> E["Render Page Content"]

    E --> F["Identify Largest Contentful Element"]
    F --> G["LCP Element Rendered"]

    G --> H["Measure LCP Time"]
    H --> I{"LCP Performance"}

    I -->|≤ 2.5 seconds| J["Good"]
    I -->|2.5–4 seconds| K["Needs Improvement"]
    I -->|> 4 seconds| L["Poor"]
```

**LCP thresholds**

| Rating | Time |
| --- | --- |
| Good | ≤ 2.5 seconds |
| Needs Improvement | > 2.5 and ≤ 4 seconds |
| Poor | > 4 seconds |

**Common LCP problems**

* Slow server response times.
* Large unoptimized images.
* Render-blocking CSS.
* Excessive JavaScript.
* Late resource discovery.
* Poor resource prioritization.
* Slow image delivery.

**Optimization strategies**

* Improve server response time.
* Optimize image formats and dimensions.
* Prioritize the main content image.
* Avoid lazy-loading the LCP image.
* Use preload selectively for important images.
* Reduce render-blocking resources.
* Optimize critical CSS.
* Reduce unnecessary JavaScript execution.

Detailed documentation: `04-lcp.md`.

# 🗁 Interaction to Next Paint (INP)

INP measures the responsiveness of a page to user interactions throughout a visit.

It evaluates the latency of interactions such as:

* Clicking buttons.
* Selecting checkboxes.
* Typing into input fields.
* Opening menus.
* Interacting with navigation elements.

```mermaid
flowchart TD
    A["User Interaction"] --> B["Input Delay"]
    B --> C["Event Processing"]
    C --> D["Presentation Delay"]
    D --> E["Next Visual Frame Rendered"]

    E --> F["Measure Interaction to Next Paint"]
    F --> G{"INP Performance"}

    G -->|≤ 200 ms| H["Good"]
    G -->|200–500 ms| I["Needs Improvement"]
    G -->|> 500 ms| J["Poor"]
```

INP evaluates the delay between an interaction and the next visual update presented by the browser.

An interaction's latency consists of three phases:

* **Input delay:** Time between the user's interaction and the start of event callbacks.
* **Processing duration:** Time spent executing event callbacks.
* **Presentation delay:** Time required to calculate and display the next visual update.

**INP thresholds**

| Rating | Duration |
| --- | --- |
| Good | ≤ 200 milliseconds |
| Needs Improvement | > 200 and ≤ 500 milliseconds |
| Poor | > 500 milliseconds |

**Common INP problems**

* Long-running JavaScript tasks.
* Expensive event handlers.
* Excessive DOM updates.
* Large synchronous calculations.
* Third-party scripts.
* Main-thread congestion.
* Unnecessary rendering work.

**Optimization strategies**

* Break long tasks into smaller tasks.
* Reduce JavaScript execution time.
* Avoid unnecessary DOM operations.
* Use Web Workers for suitable background processing.
* Keep event handlers efficient.
* Reduce unnecessary application rendering.
* Schedule non-critical work appropriately.

Detailed documentation: `05-inp.md`.

# 🗁 Cumulative Layout Shift (CLS)

CLS measures unexpected visual layout shifts during a page's lifecycle.

A layout shift occurs when a visible element changes its position between rendered frames without an expected user interaction causing the change.

```mermaid
flowchart TD
    A["Web Page Rendering"] --> B["Content Elements Displayed"]
    B --> C["Dynamic Content Loads"]

    C --> D{"Unexpected Layout Movement?"}

    D -->|Yes| E["Element Positions Change"]
    D -->|No| F["Layout Remains Stable"]

    E --> G["Calculate Layout Shift Score"]
    F --> H["No Layout Shift Contribution"]

    G --> I["Accumulate Layout Shift Scores"]
    H --> I

    I --> J["Final CLS Score"]
    J --> K{"CLS Performance"}

    K -->|≤ 0.1| L["Good"]
    K -->|0.1–0.25| M["Needs Improvement"]
    K -->|> 0.25| N["Poor"]
```

Examples include:

* An image loads without reserved dimensions.
* An advertisement appears and pushes content downward.
* A web font changes text dimensions after loading.
* Dynamically inserted content moves existing elements.
* A banner appears above content after the page has rendered.

**CLS thresholds**

| Rating | Score |
| --- | --- |
| Good | ≤ 0.1 |
| Needs Improvement | > 0.1 and ≤ 0.25 |
| Poor | > 0.25 |

**Optimization strategies**

* Specify image width and height.
* Reserve space for advertisements and embedded content.
* Avoid inserting content above existing content unexpectedly.
* Use appropriate font-loading strategies.
* Prefer transform-based animations when suitable.
* Provide stable dimensions for dynamic components.

Detailed documentation: `06-cls.md`.

# 🗁 Understanding the 75th Percentile

Core Web Vitals are evaluated using field data at the 75th percentile.

The 75th percentile, also called P75, means that 75% of the measured experiences have a value at or below the reported result.

For example, suppose the LCP measurements are:

```text
1.2s
1.5s
1.8s
2.0s
2.2s
2.4s
2.8s
3.1s
3.5s
4.2s
```

The P75 value is approximately 3.1 seconds.

This indicates that a significant portion of users experience loading performance at or below that value, while the remaining experiences are slower.

The 75th percentile provides a more user-focused assessment than relying only on average performance.

# 🗁 Field Data vs. Lab Data

Core Web Vitals can be investigated using field and lab measurements.

**Field data**

Field data represents performance experienced by actual users.

Common sources include:

* Chrome User Experience Report (CrUX).
* PageSpeed Insights field data.
* Real User Monitoring systems.

Advantages:

* Reflects real devices and networks.
* Captures real-world interaction patterns.
* Helps identify production performance problems.
* Supports monitoring over time.

Limitations:

* Data availability depends on the source and eligibility requirements.
* It may not provide detailed diagnostic information.
* Results can vary across devices, locations, and user populations.

**Lab data**

Lab data is collected in controlled environments.

Common tools include:

* Lighthouse.
* Chrome DevTools.
* WebPageTest.

Advantages:

* Repeatable testing conditions.
* Detailed performance diagnostics.
* Useful for debugging.
* Easier comparison between code changes.

Limitations:

* Does not represent every real user.
* Results depend on test configuration.
* Some real-world interactions may not be reproduced.

An important distinction: Lighthouse provides lab measurements and does not directly measure field INP. It reports Total Blocking Time (TBT) as a lab diagnostic metric that can help identify responsiveness problems.

# 🗁 Measuring Core Web Vitals

Several tools help measure and analyze Core Web Vitals.

**Google PageSpeed Insights**

PageSpeed Insights provides:

* Field data when available.
* Lighthouse lab results.
* Performance diagnostics.
* Optimization recommendations.
* Core Web Vitals assessment.

Website: <https://pagespeed.web.dev/>

**Chrome DevTools**

Chrome DevTools helps investigate:

* Rendering performance.
* Long JavaScript tasks.
* Layout shifts.
* Interaction delays.
* Resource loading.
* Main-thread activity.

**Chrome User Experience Report (CrUX)**

CrUX provides real-user experience data collected from eligible Chrome users.

It can be accessed through tools and services such as PageSpeed Insights, the CrUX API, and CrUX dashboards.

**Search Console**

Google Search Console includes a Core Web Vitals report that groups URLs based on available field performance data.

Website: <https://search.google.com/search-console/>

**web-vitals JavaScript library**

The `web-vitals` library allows developers to collect Core Web Vitals measurements from real users.

```bash
npm install web-vitals
```

Example:

```javascript
import { onCLS, onINP, onLCP } from "web-vitals";

function sendToAnalytics(metric) {
  console.log({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    id: metric.id
  });
}

onCLS(sendToAnalytics);
onINP(sendToAnalytics);
onLCP(sendToAnalytics);
```

The library provides metric values and metadata that can be sent to an analytics or monitoring service.

For production monitoring, measurements should be associated with relevant page information while respecting user privacy.

# 🗁 Core Web Vitals and Other Performance Metrics

Core Web Vitals are part of a larger performance measurement ecosystem.

| Metric | Purpose | Core Web Vital |
| --- | --- | --- |
| TTFB | Initial server response timing | No |
| FCP | First content rendering | No |
| LCP | Main content loading | Yes |
| INP | Interaction responsiveness | Yes |
| CLS | Visual stability | Yes |
| TBT | Main-thread blocking in lab tests | No |
| Speed Index | Visual content progression | No |

Understanding the differences helps developers select appropriate measurements for specific problems.

For example:

* Use TTFB to investigate initial response delays.
* Use LCP to evaluate main content loading.
* Use INP to investigate interaction responsiveness.
* Use CLS to evaluate unexpected layout movement.
* Use TBT to identify potential main-thread blocking in lab tests.

# 🗁 Core Web Vitals Optimization Workflow

A practical optimization workflow:

**Establish a baseline**

* Test important application routes.
* Collect field data when available.
* Run controlled lab tests.
* Record current metric values.

**Identify the weakest metric**

Determine whether the main problem involves:

* Loading performance.
* Interaction responsiveness.
* Visual stability.

**Investigate the cause**

Use browser developer tools and performance diagnostics to identify the underlying issue.

**Apply targeted improvements**

Examples:

* Optimize the LCP image.
* Reduce JavaScript execution time.
* Reserve space for dynamically loaded content.

**Measure again**

Repeat the tests and compare the results with the original baseline.

**Monitor production**

Collect real-user measurements to verify that the improvement benefits actual users.

# 🗁 Common Core Web Vitals Mistakes

* Treating Lighthouse scores as equivalent to field performance.
* Optimizing average values instead of understanding P75.
* Ignoring mobile performance.
* Lazy-loading the LCP image.
* Using large JavaScript bundles.
* Ignoring long-running event handlers.
* Loading images without reserved dimensions.
* Fixing visual shifts using arbitrary CSS spacing.
* Measuring only the homepage.
* Assuming one successful test guarantees good real-user performance.
* Treating Core Web Vitals as the complete definition of website quality.

# 🗁 Best Practices

* Monitor LCP, INP, and CLS independently.
* Evaluate field data at the 75th percentile.
* Test both mobile and desktop experiences.
* Use lab tools to diagnose performance problems.
* Use field data to validate real-world improvements.
* Prioritize the weakest user-experience metric.
* Optimize critical resources.
* Keep JavaScript execution efficient.
* Prevent unexpected layout shifts.
* Monitor performance continuously.
* Establish measurable performance budgets.

# 🗁 Summary

Core Web Vitals provide a practical framework for measuring important aspects of web user experience.

LCP evaluates loading performance, INP evaluates interaction responsiveness, and CLS evaluates visual stability.

Successful optimization requires understanding the metrics, identifying real bottlenecks, using appropriate diagnostic tools, and validating improvements through real-user data.
