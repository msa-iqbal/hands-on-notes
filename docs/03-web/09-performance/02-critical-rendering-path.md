# Critical Rendering Path

The Critical Rendering Path (CRP) is the sequence of operations a browser performs to convert HTML, CSS, and JavaScript into visible pixels on the screen.

It describes how the browser processes resources, constructs the document and styling models, calculates layout, and renders content.

Understanding the critical rendering path helps developers optimize initial page rendering and reduce the time users spend waiting for meaningful content.

# 🗁 How the Critical Rendering Path Works

When a browser loads a webpage, it performs several related operations:

* Downloads the HTML document.
* Parses HTML and constructs the DOM.
* Downloads and processes CSS.
* Constructs the CSS Object Model (CSSOM).
* Combines the DOM and CSSOM into a render tree.
* Calculates element positions and dimensions through layout.
* Paints visual elements.
* Composites layers into the final displayed page.

```mermaid
flowchart TD
    A["HTML Document"] --> B["HTML Parsing"]
    B --> C["DOM Tree"]

    D["CSS Stylesheets"] --> E["CSS Parsing"]
    E --> F["CSSOM Tree"]

    C --> G["Render Tree Construction"]
    F --> G

    G --> H["Layout"]
    H --> I["Paint"]
    I --> J["Compositing"]
    J --> K["Rendered Web Page"]
```

A simplified representation:

```text
HTML
 |
 v
DOM Construction
 |
 +----------------------+
 |                      |
 v                      v
CSS Download         JavaScript
 |                      |
 v                      |
CSSOM Construction      |
 |                      |
 +----------+-----------+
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
      Visible Webpage
```

The actual browser rendering pipeline is more complex. Some operations can overlap, repeat, or be skipped depending on the changes being processed.

# 🗁 Document Object Model (DOM)

The DOM represents an HTML document as a tree of objects.

The browser constructs the DOM while parsing HTML.

Example:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Website</title>
  </head>

  <body>
    <h1>Hello World</h1>

    <p>Welcome to my website.</p>
  </body>
</html>
```

A simplified DOM tree:

```text
Document
 |
 +-- html
      |
      +-- head
      |    |
      |    +-- title
      |
      +-- body
           |
           +-- h1
           |
           +-- p
```

The DOM provides the structural representation of the document.

JavaScript can interact with this representation to read, create, modify, and remove elements.

DOM construction is generally incremental. The browser does not necessarily need to finish downloading the entire HTML document before it can begin processing the available markup.

# 🗁 CSS Object Model (CSSOM)

The CSS Object Model represents the styling information associated with a document.

The browser parses CSS stylesheets and constructs the CSSOM.

Example:

```css
body {
  font-family: Arial, sans-serif;
}

h1 {
  color: blue;
  font-size: 32px;
}

p {
  color: gray;
}
```

A simplified CSSOM representation:

```text
CSSOM
 |
 +-- body
 |    |
 |    +-- font-family: Arial
 |
 +-- h1
 |    |
 |    +-- color: blue
 |    +-- font-size: 32px
 |
 +-- p
      |
      +-- color: gray
```

The browser needs styling information to determine how document elements should be displayed.

External stylesheets are generally render-blocking because the browser may need their contents before it can produce the correct rendering.

CSS processing can also affect script execution because scripts may need access to computed styles.

# 🗁 Render Tree Construction

The render tree combines the document structure and applicable styling information to determine which elements participate in visual rendering.

It contains rendering information for visible content.

Important distinctions:

* The DOM represents document structure.
* The CSSOM represents styling information.
* The render tree represents the content and styles needed for rendering.

Example:

```html
<body>
  <h1>Hello World</h1>

  <p>Welcome to my website.</p>

  <div hidden>
    Hidden content
  </div>
</body>
```

```css
h1 {
  color: blue;
}

p {
  color: gray;
}
```

The hidden element does not participate in the normal visual render tree because it is not displayed.

However, not every element excluded from visual rendering is absent from the DOM.

For example:

* `display: none` removes an element from the rendering tree.
* `visibility: hidden` generally preserves its layout space while making it invisible.
* `opacity: 0` makes an element transparent but does not remove it from layout or necessarily from the accessibility tree.

The browser also considers pseudo-elements and other generated content when constructing the visual representation.

# 🗁 Layout Calculation

Layout determines the position and dimensions of elements in the document.

It is also commonly called reflow.

During layout, the browser calculates properties such as:

* Element width.
* Element height.
* Position.
* Margins.
* Padding.
* Text wrapping.
* Relationships between parent and child elements.
* Grid and flexbox dimensions.

Example:

```css
.container {
  width: 800px;
  padding: 20px;
}

.card {
  width: 50%;
  margin: 10px;
}
```

The browser calculates the final dimensions and positions based on the document structure, styles, viewport, and layout algorithms.

Layout can be triggered by changes such as:

* Adding or removing DOM elements.
* Changing element dimensions.
* Changing font properties.
* Resizing the viewport.
* Modifying layout-related CSS properties.

Unnecessary layout calculations can negatively affect runtime performance.

# 🗁 Paint

Painting is the process of converting visual elements into drawing instructions.

The browser determines how elements should appear visually.

Painted properties include:

* Text.
* Background colors.
* Borders.
* Shadows.
* Images.
* Outlines.
* Other visual decorations.

Example:

```css
.card {
  background-color: white;
  border: 1px solid #ddd;
  box-shadow: 0 4px 12px rgb(0 0 0 / 10%);
}
```

The browser generates the necessary painting operations to display these visual properties.

A change to a paint-only property may require repainting without recalculating layout.

For example:

```javascript
element.style.backgroundColor = "red";
```

This changes the visual appearance without normally changing the element's dimensions or position.

# 🗁 Compositing

Compositing combines painted layers into the final displayed image.

Browsers may create separate compositing layers for elements that benefit from independent rendering.

Examples include:

* Certain transformed elements.
* Video elements.
* Some animations.
* Elements with specific compositing-related properties.

The browser combines these layers to produce the final frame.

Compositing can sometimes allow visual updates without repeating layout or paint.

For example:

```css
.card {
  transition: transform 200ms ease;
}

.card:hover {
  transform: translateY(-5px);
}
```

Transform-based animations can often be handled efficiently by the compositor.

However, using `transform` does not guarantee that every animation runs entirely on the compositor. Actual behavior depends on browser implementation and rendering conditions.

# 🗁 JavaScript and the Critical Rendering Path

JavaScript can influence how the browser processes HTML and renders a page.

Classic scripts without `async` or `defer` can block HTML parsing.

```html
<script src="/js/app.js"></script>
```

When the parser encounters this script, it generally pauses HTML parsing while the script is fetched and executed.

The script may modify the DOM or access document information, so the browser must account for its execution before continuing.

**Using defer**

```html
<script defer src="/js/app.js"></script>
```

The browser downloads the script in parallel with HTML parsing.

Deferred classic scripts execute after HTML parsing completes and before `DOMContentLoaded`, preserving their document order.

**Using async**

```html
<script async src="/js/analytics.js"></script>
```

The browser downloads the script in parallel with HTML parsing.

It executes as soon as it is ready, potentially interrupting HTML parsing. Execution order is not guaranteed.

Use `async` for independent scripts that do not depend on document parsing order or other scripts.

**Using module scripts**

```html
<script type="module" src="/js/main.js"></script>
```

Module scripts are deferred by default.

They are fetched using module loading rules and execute after their dependency graph is ready, subject to module loading semantics.

Choosing the correct loading strategy helps reduce unnecessary delays in document processing.

# 🗁 Render-Blocking CSS

CSS can delay initial rendering because the browser needs the relevant styling information to produce the correct visual output.

Example:

```html
<head>
  <link rel="stylesheet" href="/css/main.css" />
</head>
```

The stylesheet is discovered and downloaded while the browser processes the document.

Large stylesheets or slow stylesheet responses can delay rendering.

Optimization strategies include:

* Remove unused CSS.
* Minimize stylesheet size.
* Avoid unnecessary CSS dependencies.
* Split styles when doing so reduces initial loading work.
* Inline critical CSS when appropriate.
* Load non-critical styles without unnecessarily delaying initial rendering.

**Critical CSS**

Critical CSS refers to the styles needed to render the initial visible portion of a page.

Example:

```html
<head>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
    }

    .hero {
      min-height: 400px;
      display: grid;
      place-items: center;
    }
  </style>

  <link rel="stylesheet" href="/css/main.css" />
</head>
```

Inlining critical CSS can reduce the need for an additional stylesheet request before the initial viewport can be styled.

However, excessive inline CSS increases HTML size and can reduce caching efficiency.

Use it selectively.

# 🗁 Resource Discovery and Prioritization

The browser discovers resources while parsing HTML, processing stylesheets, and executing scripts.

Some resources are discovered late because they are referenced inside CSS or JavaScript.

For example:

```css
.hero {
  background-image: url("/images/hero.webp");
}
```

The browser generally needs to download and parse the stylesheet before discovering this background image.

A preload hint can help the browser discover important resources earlier.

```html
<link
  rel="preload"
  as="image"
  href="/images/hero.webp"
/>
```

Preload should be used selectively for resources that are important to the initial rendering process.

Other useful resource hints include:

**Preconnect**

Establishes an early connection to an important external origin.

```html
<link
  rel="preconnect"
  href="https://fonts.googleapis.com"
/>
```

**DNS Prefetch**

Allows the browser to perform DNS resolution earlier.

```html
<link
  rel="dns-prefetch"
  href="//example.com"
/>
```

**Prefetch**

Hints that a resource may be needed for a future navigation or operation.

```html
<link
  rel="prefetch"
  href="/pages/dashboard.html"
/>
```

These hints should be used according to actual resource requirements. Overusing them can waste network and processing resources.

# 🗁 Layout Thrashing

Layout thrashing occurs when JavaScript repeatedly alternates between modifying layout and reading layout-dependent properties.

Example:

```javascript
const elements = document.querySelectorAll(".item");

elements.forEach((element) => {
  element.style.width = "200px";

  console.log(element.offsetHeight);
});
```

Reading `offsetHeight` may force the browser to calculate pending layout changes.

Repeating this process inside a loop can cause unnecessary synchronous layout calculations.

A better approach is to separate DOM writes from layout reads.

```javascript
const elements = document.querySelectorAll(".item");

// Read phase
const heights = Array.from(elements, (element) => {
  return element.offsetHeight;
});

// Write phase
elements.forEach((element) => {
  element.style.width = "200px";
});
```

For complex animations and visual updates, `requestAnimationFrame()` can help schedule changes around browser rendering.

```javascript
requestAnimationFrame(() => {
  element.style.transform = "translateX(100px)";
});
```

Avoid unnecessary layout-dependent reads and repeated DOM writes.

# 🗁 Forced Synchronous Layout

A forced synchronous layout occurs when JavaScript requests layout-dependent information before the browser has completed pending layout work.

Common layout-dependent properties include:

* `offsetWidth`
* `offsetHeight`
* `clientWidth`
* `clientHeight`
* `scrollWidth`
* `scrollHeight`
* `getBoundingClientRect()`

Example:

```javascript
element.style.width = "300px";

const width = element.offsetWidth;
```

The browser may need to perform layout immediately to return the updated width.

This can become expensive when repeated across many elements.

Best practices:

* Batch DOM reads together.
* Batch DOM writes together.
* Avoid repeatedly reading layout properties after modifying styles.
* Use `ResizeObserver` when observing size changes.
* Profile layout activity in browser developer tools.

# 🗁 Improving the Critical Rendering Path

The goal of critical rendering path optimization is to make important content appear as early as reasonably possible.

Useful strategies include:

**Optimize HTML delivery**

* Keep the initial HTML response efficient.
* Avoid unnecessarily large documents.
* Use compression.
* Improve server response time.

**Optimize CSS**

* Remove unused styles.
* Minimize critical stylesheet size.
* Inline critical CSS selectively.
* Avoid unnecessary stylesheet chains.

**Optimize JavaScript**

* Use `defer` or module scripts where appropriate.
* Split large bundles.
* Remove unused code.
* Reduce main-thread execution.
* Delay non-essential application functionality.

**Optimize images**

* Use suitable image formats.
* Serve responsive image sizes.
* Prioritize important above-the-fold images.
* Lazy-load appropriate offscreen images.
* Provide image dimensions to reduce layout shifts.

**Optimize fonts**

* Limit font variants.
* Preload critical fonts selectively.
* Use appropriate font-display behavior.
* Avoid unnecessary font dependencies.

# 🗁 Measuring Critical Rendering Path Performance

Browser developer tools help identify bottlenecks.

**Chrome DevTools Performance panel**

Useful information includes:

* Main-thread activity.
* HTML parsing.
* JavaScript execution.
* Style recalculation.
* Layout events.
* Paint operations.
* Compositing.
* Long tasks.

**Chrome DevTools Network panel**

Useful information includes:

* Resource discovery order.
* Request priority.
* Download duration.
* Response size.
* Blocking time.
* Caching behavior.
* Waterfall dependencies.

**Lighthouse**

Lighthouse can identify potential rendering bottlenecks and suggest improvements.

Common audit opportunities include:

* Eliminate render-blocking resources.
* Reduce unused CSS.
* Reduce unused JavaScript.
* Properly size images.
* Preload key requests.
* Reduce initial server response time.

# 🗁 Common Critical Rendering Path Mistakes

* Loading large stylesheets unnecessarily.
* Using parser-blocking scripts without a reason.
* Loading unnecessary JavaScript during initial rendering.
* Preloading too many resources.
* Inlining excessive CSS.
* Failing to prioritize the main content image.
* Performing repeated synchronous layout calculations.
* Updating large parts of the DOM unnecessarily.
* Ignoring font-loading behavior.
* Treating every CSS property change as equally expensive.
* Assuming compositing always eliminates rendering costs.

# 🗁 Best Practices

* Understand the browser rendering pipeline.
* Keep the critical rendering path efficient.
* Prioritize resources required for initial rendering.
* Minimize render-blocking CSS and JavaScript.
* Use appropriate script-loading strategies.
* Avoid unnecessary DOM manipulation.
* Batch layout reads and writes.
* Optimize images and fonts.
* Use resource hints selectively.
* Profile real browser rendering behavior.
* Measure improvements rather than relying on assumptions.

# 🗁 Summary

The Critical Rendering Path describes how browsers transform HTML, CSS, and JavaScript into visible content.

Its major stages include DOM construction, CSSOM construction, render tree construction, layout, paint, and compositing.

Optimizing these stages helps browsers display important content sooner and reduces unnecessary rendering work.

A strong understanding of the critical rendering path is essential for diagnosing loading delays, improving rendering performance, and building responsive web applications.
