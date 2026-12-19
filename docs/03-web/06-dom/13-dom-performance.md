# DOM Performance

DOM performance refers to how efficiently JavaScript interacts with the Document Object Model (DOM) and how those interactions affect browser rendering.

Every DOM operation has a potential cost. Creating elements, changing styles, modifying attributes, reading layout information, and updating large sections of the document can all affect application responsiveness.

Understanding DOM performance helps developers build interfaces that render smoothly, respond quickly, and scale efficiently.

# 🗁 Understanding DOM Performance

The browser maintains several structures involved in displaying a web page:

* **DOM:** Represents the document's HTML structure.
* **CSSOM:** Represents the document's CSS rules and computed styling information.
* **Render tree:** Combines relevant DOM and CSS information for rendering.
* **Layout:** Calculates element positions and dimensions.
* **Paint:** Draws visual elements.
* **Compositing:** Combines rendered layers into the final screen output.

JavaScript DOM operations can cause some of these stages to run again.

For example:

```javascript
const box = document.querySelector(".box");

box.style.width = "300px";
box.style.height = "200px";
box.style.backgroundColor = "blue";
```

These changes may require the browser to recalculate styles, layout, and painting.

The actual rendering work depends on the property being changed and the browser's optimization strategies.

# 🗁 DOM Manipulation Costs

DOM operations have different performance characteristics.

Common operations include:

| Operation | Examples | Potential impact |
| --- | --- | --- |
| Querying | `querySelector()` | Usually inexpensive, but repeated complex queries can add overhead |
| Reading | `textContent`, `getAttribute()` | Usually inexpensive |
| Creating | `createElement()` | Creates nodes without immediately inserting them |
| Inserting | `append()`, `prepend()` | Can trigger rendering work |
| Removing | `remove()` | Can trigger rendering work |
| Attribute changes | `setAttribute()` | May affect styling or behavior |
| Style changes | `element.style` | May trigger style recalculation, layout, or paint |
| Layout reads | `offsetWidth`, `getBoundingClientRect()` | May force pending layout calculations |

A large number of DOM operations can become expensive when they repeatedly trigger browser rendering work.

# 🗁 Minimize Unnecessary DOM Access

Repeatedly querying the same element is often unnecessary.

Less efficient:

```javascript
document.querySelector("#username").value = "alex";

document.querySelector("#username").classList.add("active");

document.querySelector("#username").focus();
```

Better:

```javascript
const username = document.querySelector("#username");

username.value = "alex";
username.classList.add("active");
username.focus();
```

Caching references makes the code easier to maintain and avoids repeated selector evaluation.

However, caching every DOM element indefinitely is not necessary. Keep references where reuse provides a meaningful benefit.

# 🗁 Avoid Repeated DOM Updates

Updating the DOM inside a loop can create unnecessary rendering work.

Less efficient:

```javascript
const list = document.querySelector("#list");

for (let i = 0; i < 1000; i++) {
  const item = document.createElement("li");

  item.textContent = `Item ${i}`;

  list.append(item);
}
```

A better approach is to build the elements first and insert them together.

```javascript
const list = document.querySelector("#list");
const fragment = document.createDocumentFragment();

for (let i = 0; i < 1000; i++) {
  const item = document.createElement("li");

  item.textContent = `Item ${i}`;

  fragment.append(item);
}

list.append(fragment);
```

`DocumentFragment` provides a lightweight container for building a group of nodes before inserting them into the document.

This reduces repeated live-document insertion operations.

Modern browsers already optimize many DOM updates, so fragments are not guaranteed to make every workload faster. Measure performance in the actual application.

# 🗁 DocumentFragment

A `DocumentFragment` is a container that holds DOM nodes without being part of the active document tree.

Create one:

```javascript
const fragment = document.createDocumentFragment();
```

Add elements:

```javascript
const item = document.createElement("li");

item.textContent = "JavaScript";

fragment.append(item);
```

Insert the fragment:

```javascript
const list = document.querySelector("#list");

list.append(fragment);
```

When a fragment is inserted, its children are moved into the target element. The fragment itself is not inserted as a visible element.

This is useful for:

* Building lists.
* Rendering tables.
* Generating repeated components.
* Preparing complex DOM structures.
* Grouping multiple node insertions.

# 🗁 Using insertAdjacentHTML()

`insertAdjacentHTML()` parses an HTML string and inserts the resulting nodes at a specified position.

```javascript
const container = document.querySelector("#container");

container.insertAdjacentHTML(
  "beforeend",
  "<p>New content</p>"
);
```

It supports four positions:

| Position | Description |
| --- | --- |
| `beforebegin` | Before the target element |
| `afterbegin` | Inside the target, before its first child |
| `beforeend` | Inside the target, after its last child |
| `afterend` | After the target element |

Example:

```javascript
container.insertAdjacentHTML(
  "afterbegin",
  "<h2>New heading</h2>"
);
```

This can be convenient when inserting a known HTML template.

However, never insert untrusted user input directly into HTML strings. Use safe DOM APIs such as `textContent` when displaying plain text.

# 🗁 Replacing DOM Content

The `replaceChildren()` method replaces all existing children with the supplied nodes.

```javascript
const container = document.querySelector("#container");

const heading = document.createElement("h2");

heading.textContent = "Updated Content";

container.replaceChildren(heading);
```

It can also clear an element:

```javascript
container.replaceChildren();
```

For repeated rendering, replacing a container's children can simplify updates.

However, replacing nodes also replaces their associated DOM state, including direct event listeners and references to the old nodes.

Use this approach when replacing the content is appropriate.

# 🗁 Reduce Layout Thrashing

Layout thrashing occurs when JavaScript repeatedly alternates between changing layout-related properties and reading layout information.

Consider:

```javascript
const boxes = document.querySelectorAll(".box");

boxes.forEach((box) => {
  box.style.width = "200px";

  console.log(box.offsetWidth);
});
```

The browser may need to recalculate layout after each write before returning the next layout measurement.

This can cause repeated synchronous layout calculations.

A better approach separates reads and writes.

```javascript
const boxes = document.querySelectorAll(".box");

// Read phase
const measurements = [...boxes].map((box) => {
  return box.offsetWidth;
});

// Write phase
boxes.forEach((box, index) => {
  box.style.width = `${measurements[index] + 20}px`;
});
```

The general principle is:

* Perform layout reads together.
* Perform DOM and style writes together.
* Avoid alternating reads and writes unnecessarily.

This helps the browser batch rendering work.

# 🗁 Forced Synchronous Layout

A forced synchronous layout occurs when JavaScript requests layout information while the browser has pending style or layout changes.

For example:

```javascript
const box = document.querySelector(".box");

box.style.width = "300px";

console.log(box.offsetWidth);
```

The browser may need to calculate layout immediately to provide the correct width.

Common layout-dependent properties and methods include:

* `offsetWidth`
* `offsetHeight`
* `offsetTop`
* `offsetLeft`
* `clientWidth`
* `clientHeight`
* `scrollWidth`
* `scrollHeight`
* `getBoundingClientRect()`
* Some computed style reads through `getComputedStyle()`

These APIs are useful and should not be avoided entirely.

The goal is to avoid unnecessary layout reads after DOM or style changes.

# 🗁 CSS Classes Instead of Repeated Inline Styles

Repeatedly modifying individual style properties can create unnecessary JavaScript work.

Instead, define styles in CSS and toggle classes.

Less maintainable:

```javascript
const box = document.querySelector(".box");

box.style.backgroundColor = "blue";
box.style.color = "white";
box.style.padding = "20px";
box.style.borderRadius = "8px";
```

Better:

```css
.box.active {
  background-color: blue;
  color: white;
  padding: 20px;
  border-radius: 8px;
}
```

```javascript
const box = document.querySelector(".box");

box.classList.add("active");
```

This separates styling from behavior and makes visual changes easier to manage.

Class changes can still trigger style recalculation, layout, or paint depending on the affected CSS properties.

# 🗁 Prefer Efficient Animation Properties

Some CSS properties require layout or paint work when animated.

Properties such as:

* `width`
* `height`
* `top`
* `left`
* `margin`
* `padding`

can cause expensive rendering updates.

For many animations, `transform` and `opacity` are preferable because browsers can often handle them through compositing.

Example:

```css
.card {
  transition:
    transform 200ms ease,
    opacity 200ms ease;
}

.card:hover {
  transform: translateY(-8px);
  opacity: 0.9;
}
```

This does not guarantee compositor-only rendering in every situation, but it is generally a good starting point for smooth animations.

# 🗁 Event Delegation for Large DOM Trees

Attaching individual event listeners to thousands of elements can increase memory usage and setup work.

Instead, use event delegation.

Less efficient:

```javascript
const buttons = document.querySelectorAll(".delete-button");

buttons.forEach((button) => {
  button.addEventListener("click", () => {
    button.closest(".item").remove();
  });
});
```

Better:

```javascript
const list = document.querySelector("#list");

list.addEventListener("click", (event) => {
  const button = event.target.closest(".delete-button");

  if (!button || !list.contains(button)) return;

  button.closest(".item").remove();
});
```

One listener handles events from multiple current and future child elements.

Event delegation is particularly useful for:

* Large lists.
* Tables.
* Menus.
* Dynamic components.
* Frequently updated interfaces.

# 🗁 Avoid Excessive DOM Size

A large DOM tree can increase the cost of:

* Style recalculation.
* Layout.
* Painting.
* DOM queries.
* Accessibility tree updates.

For example, rendering thousands of table rows at once can create unnecessary work when only a small portion is visible.

Possible solutions include:

* Pagination.
* Virtual scrolling.
* Lazy rendering.
* Removing unused elements.
* Simplifying deeply nested structures.
* Reusing components where appropriate.

# 🗁 Virtual Scrolling

Virtual scrolling renders only the visible portion of a large list instead of creating every item in the DOM.

For example, an application may have 10,000 records but display only the records currently visible in the viewport, plus a small buffer.

Conceptually:

```text
Full dataset: 10,000 items

DOM:
  Visible items: 20
  Buffer items: 5

Rendered elements: 25
```

When the user scrolls, the application updates the rendered items.

Virtual scrolling is useful for:

* Large data tables.
* Activity feeds.
* Chat histories.
* Product catalogs.
* Log viewers.

It requires additional logic for scroll position, item dimensions, keyboard navigation, and accessibility.

# 🗁 Debouncing DOM-Related Events

Some events can fire many times in a short period.

Examples include:

* `input`
* `scroll`
* `resize`
* `mousemove`

Running expensive DOM operations on every event can affect responsiveness.

Debouncing delays execution until events stop occurring for a specified period.

```javascript
function debounce(callback, delay = 300) {
  let timeoutId;

  return (...args) => {
    clearTimeout(timeoutId);

    timeoutId = setTimeout(() => {
      callback(...args);
    }, delay);
  };
}
```

Example with a search input:

```javascript
const searchInput = document.querySelector("#search");

const handleSearch = debounce((event) => {
  console.log("Search:", event.target.value);
}, 300);

searchInput.addEventListener("input", handleSearch);
```

This avoids running the search operation after every keystroke.

Debouncing is appropriate when only the final event in a burst matters.

# 🗁 Throttling DOM-Related Events

Throttling limits how frequently a function can execute.

It is useful for events such as scrolling or pointer movement when periodic updates are required.

```javascript
function throttle(callback, delay = 100) {
  let lastExecution = 0;

  return (...args) => {
    const now = Date.now();

    if (now - lastExecution < delay) return;

    lastExecution = now;

    callback(...args);
  };
}
```

Example:

```javascript
const handleScroll = throttle(() => {
  console.log(window.scrollY);
}, 100);

window.addEventListener("scroll", handleScroll);
```

Debouncing waits until activity stops. Throttling limits execution frequency while activity continues.

# 🗁 requestAnimationFrame()

`requestAnimationFrame()` schedules a callback before the browser's next repaint.

It is useful for coordinating visual updates with the browser's rendering cycle.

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

The browser controls the callback timing based on its rendering schedule.

This is generally preferable to using `setInterval()` for frame-based visual animation.

For high-frequency event handlers, `requestAnimationFrame()` can also help group visual updates.

```javascript
let frameRequested = false;

window.addEventListener("scroll", () => {
  if (frameRequested) return;

  frameRequested = true;

  requestAnimationFrame(() => {
    console.log(window.scrollY);

    frameRequested = false;
  });
});
```

This pattern limits visual update work to at most one scheduled callback per rendering frame.

# 🗁 Content Visibility

The CSS `content-visibility` property can allow the browser to skip rendering work for content that is not currently needed.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px;
}
```

`content-visibility: auto` allows the browser to skip certain rendering work for off-screen content while retaining it in the DOM.

`contain-intrinsic-size` provides an estimated size that helps the browser reserve space before the content is rendered.

This can improve rendering performance for long documents.

It does not remove the content from the DOM, and it does not replace pagination or virtualization for every large-data use case.

# 🗁 Measuring DOM Performance

Performance optimization should be based on measurements rather than assumptions.

Useful browser tools include:

* Chrome DevTools Performance panel.
* Chrome DevTools Rendering panel.
* Lighthouse.
* Performance API.
* Web Vitals tools.

The Performance panel helps identify:

* Long JavaScript tasks.
* Repeated style recalculations.
* Forced synchronous layouts.
* Expensive painting.
* Excessive event handling.
* Rendering bottlenecks.

Record a performance trace while reproducing the slow interaction.

Then inspect the main-thread activity to identify the actual bottleneck.

# 🗁 Performance API for DOM Operations

The Performance API can measure the duration of application operations.

```javascript
performance.mark("render-start");

// Perform DOM rendering work.

performance.mark("render-end");

performance.measure(
  "dom-render",
  "render-start",
  "render-end"
);

const measurements = performance.getEntriesByName("dom-render");

console.log(measurements[0].duration);
```

This provides a basic way to measure how long a specific operation takes.

For more complex applications, use `PerformanceObserver` to collect performance entries asynchronously.

# 🗁 Measuring Long Tasks

A long task is a task that occupies the main thread for more than 50 milliseconds.

Long tasks can delay rendering and user interactions.

Where supported, use `PerformanceObserver` to monitor them.

```javascript
if (
  PerformanceObserver.supportedEntryTypes.includes("longtask")
) {
  const observer = new PerformanceObserver((list) => {
    for (const entry of list.getEntries()) {
      console.log("Long task duration:", entry.duration);
    }
  });

  observer.observe({
    type: "longtask",
    buffered: true
  });
}
```

Breaking expensive JavaScript work into smaller tasks can help keep the main thread responsive.

For suitable CPU-intensive tasks, consider moving computation to a Web Worker.

# 🗁 DOM Performance and Core Web Vitals

DOM performance can influence several user-experience metrics.

| Metric | What it measures | DOM-related factors |
| --- | --- | --- |
| LCP | Largest Contentful Paint | Large rendering workloads and delayed content |
| INP | Interaction to Next Paint | Expensive event handlers and DOM updates |
| CLS | Cumulative Layout Shift | Dynamic content insertion and dimension changes |

**Largest Contentful Paint (LCP)**

Measures when the largest relevant content element becomes visible.

Large DOM structures and expensive rendering work can delay this process.

**Interaction to Next Paint (INP)**

Measures interaction responsiveness across a page's lifecycle.

Expensive event handlers and large synchronous DOM updates can contribute to poor INP.

**Cumulative Layout Shift (CLS)**

Measures unexpected visual layout movement.

Inserting content without reserving space can cause layout shifts.

For example, provide image dimensions:

```html
<img
  src="/images/banner.jpg"
  width="1200"
  height="400"
  alt="Website banner"
>
```

This helps the browser reserve the correct space before the image loads.

# 🗁 Best Practices

* Cache frequently reused DOM references.
* Avoid unnecessary DOM queries and updates.
* Group related DOM insertions.
* Use `DocumentFragment` when it improves batch construction.
* Separate layout reads from DOM and style writes.
* Avoid forced synchronous layout.
* Prefer CSS classes for visual state changes.
* Use `transform` and `opacity` for many animations.
* Use event delegation for large or dynamic collections.
* Keep the DOM tree reasonably small.
* Use pagination or virtualization for large datasets.
* Debounce or throttle expensive event handlers when appropriate.
* Use `requestAnimationFrame()` for visual updates.
* Consider `content-visibility` for long documents.
* Measure actual performance before optimizing.
* Keep expensive synchronous work off the main thread when possible.

# 🗁 Common Mistakes

**Assuming every DOM operation is expensive**

Many DOM operations are inexpensive. Performance problems usually arise from unnecessary work, large workloads, or repeated rendering calculations.

**Using DocumentFragment everywhere**

Fragments can simplify batch construction, but they do not guarantee a measurable performance improvement for every update.

**Reading layout after every style change**

This can force synchronous layout and cause layout thrashing.

**Using JavaScript for work CSS can handle**

CSS transitions, animations, and layout systems often provide simpler and more efficient solutions.

**Adding too many event listeners**

Use event delegation when many child elements need similar event handling.

**Optimizing without profiling**

Measure the actual bottleneck before changing code.

# 🗁 Summary

* DOM performance concerns the cost of manipulating and rendering document elements.
* Repeated DOM updates can create unnecessary rendering work.
* `DocumentFragment` helps build groups of nodes before insertion.
* Layout thrashing occurs when DOM writes and layout reads are repeatedly interleaved.
* Forced synchronous layout can delay JavaScript execution.
* CSS classes provide a clean way to manage visual states.
* Event delegation reduces listener overhead for large dynamic collections.
* Virtual scrolling reduces the number of rendered elements.
* Debouncing and throttling control event-handler execution frequency.
* `requestAnimationFrame()` coordinates visual updates with browser rendering.
* `content-visibility` can reduce rendering work for off-screen content.
* Performance profiling helps identify real bottlenecks.
* Efficient DOM management contributes to better LCP, INP, and CLS.
