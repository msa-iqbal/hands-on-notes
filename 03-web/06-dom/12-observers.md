# DOM Observers

DOM observers are browser APIs that allow JavaScript to monitor changes in the document or browser environment without continuously checking for those changes.

Instead of repeatedly querying the DOM, an observer registers a callback that the browser invokes when a particular event or condition occurs.

The main observer APIs used in web development are:

* `MutationObserver`
* `IntersectionObserver`
* `ResizeObserver`
* `PerformanceObserver`

Each observer monitors a different kind of change.

# 🗁 Observer APIs Overview

| API | What it observes | Common use cases |
| --- | --- | --- |
| `MutationObserver` | DOM mutations | Detecting added, removed, or modified elements |
| `IntersectionObserver` | Element intersection with a root or viewport | Lazy loading, infinite scrolling, visibility tracking |
| `ResizeObserver` | Element dimension changes | Responsive components, dynamic layouts |
| `PerformanceObserver` | Performance timeline entries | Monitoring long tasks, resource loading, layout shifts |

Observers generally use callbacks to deliver information asynchronously.

# 🗁 MutationObserver

`MutationObserver` monitors changes to the DOM tree.

It can detect:

* Child elements being added or removed.
* Attributes being added, removed, or modified.
* Text content changes inside nodes.

Create a `MutationObserver` instance:

```javascript
const observer = new MutationObserver((mutations) => {
  console.log(mutations);
});
```

The callback receives an array of `MutationRecord` objects and the observer instance.

Start observing an element:

```javascript
const target = document.querySelector("#app");

observer.observe(target, {
  childList: true,
  subtree: true
});
```

The observer now detects child-list changes within `#app`, including changes inside its descendants.

# 🗁 MutationObserver Configuration

The `observe()` method accepts a configuration object that determines which mutations should be monitored.

**childList**

Detects direct child node additions and removals.

```javascript
observer.observe(target, {
  childList: true
});
```

**attributes**

Detects attribute changes.

```javascript
observer.observe(target, {
  attributes: true
});
```

**characterData**

Detects changes to text node data.

```javascript
observer.observe(target, {
  characterData: true,
  subtree: true
});
```

**subtree**

Extends observation to all descendants of the target.

```javascript
observer.observe(target, {
  childList: true,
  subtree: true
});
```

Without `subtree: true`, only changes directly affecting the target are observed.

**attributeFilter**

Limits attribute observation to specific attributes.

```javascript
observer.observe(target, {
  attributes: true,
  attributeFilter: ["class", "style", "data-state"]
});
```

**attributeOldValue**

Includes the previous attribute value in mutation records.

```javascript
observer.observe(target, {
  attributes: true,
  attributeOldValue: true
});
```

**characterDataOldValue**

Includes the previous text-node value.

```javascript
observer.observe(target, {
  characterData: true,
  characterDataOldValue: true,
  subtree: true
});
```

At least one of `childList`, `attributes`, or `characterData` must be enabled.

# 🗁 Understanding MutationRecord

Each mutation record describes a detected DOM change.

Important properties include:

| Property | Description |
| --- | --- |
| `type` | Mutation type: `childList`, `attributes`, or `characterData` |
| `target` | Node where the mutation occurred |
| `addedNodes` | Nodes added to the target |
| `removedNodes` | Nodes removed from the target |
| `attributeName` | Name of the modified attribute |
| `attributeNamespace` | Namespace of the modified attribute, if applicable |
| `oldValue` | Previous value when the relevant old-value option is enabled |
| `previousSibling` | Previous sibling of changed nodes |
| `nextSibling` | Next sibling of changed nodes |

Example:

```javascript
const observer = new MutationObserver((mutations) => {
  for (const mutation of mutations) {
    console.log("Type:", mutation.type);
    console.log("Target:", mutation.target);

    if (mutation.type === "childList") {
      console.log("Added:", mutation.addedNodes);
      console.log("Removed:", mutation.removedNodes);
    }

    if (mutation.type === "attributes") {
      console.log("Attribute:", mutation.attributeName);
      console.log("Old value:", mutation.oldValue);
    }
  }
});
```

# 🗁 MutationObserver Practical Example

Monitor dynamically added elements:

```html
<div id="container"></div>

<button id="add-button">Add Item</button>
```

```javascript
const container = document.querySelector("#container");
const button = document.querySelector("#add-button");

const observer = new MutationObserver((mutations) => {
  for (const mutation of mutations) {
    mutation.addedNodes.forEach((node) => {
      if (node.nodeType === Node.ELEMENT_NODE) {
        console.log("New element:", node);
      }
    });
  }
});

observer.observe(container, {
  childList: true
});

button.addEventListener("click", () => {
  const item = document.createElement("p");

  item.textContent = "New item";

  container.append(item);
});
```

Whenever a new paragraph is inserted into the container, the observer receives a mutation record.

# 🗁 MutationObserver Methods

`MutationObserver` provides three important methods.

**observe()**

Starts observing a target node.

```javascript
observer.observe(target, {
  childList: true,
  subtree: true
});
```

**disconnect()**

Stops observing all targets registered with that observer.

```javascript
observer.disconnect();
```

**takeRecords()**

Returns pending mutation records and removes them from the observer's record queue.

```javascript
const records = observer.takeRecords();

console.log(records);
```

This is useful when pending mutations need to be processed synchronously before disconnecting.

# 🗁 Preventing MutationObserver Loops

A mutation observer callback can modify the DOM, creating additional mutations.

For example:

```javascript
const observer = new MutationObserver(() => {
  target.textContent = "Updated";
});

observer.observe(target, {
  childList: true,
  subtree: true
});
```

Changing `textContent` can create another mutation, causing the callback to run again.

Avoid unnecessary DOM modifications inside observer callbacks.

Use conditions to prevent repeated updates:

```javascript
const observer = new MutationObserver(() => {
  if (target.textContent !== "Updated") {
    target.textContent = "Updated";
  }
});
```

Also consider disconnecting the observer when monitoring is no longer necessary.

# 🗁 IntersectionObserver

`IntersectionObserver` asynchronously observes whether a target element intersects with a root element or the viewport.

It is commonly used for:

* Lazy loading images.
* Infinite scrolling.
* Revealing elements when they become visible.
* Tracking visible content.
* Triggering animations when elements enter the viewport.

Create an observer:

```javascript
const observer = new IntersectionObserver((entries) => {
  console.log(entries);
});
```

Observe an element:

```javascript
const target = document.querySelector("#target");

observer.observe(target);
```

By default, the browser viewport is used as the root.

# 🗁 IntersectionObserver Configuration

The constructor accepts a callback and an optional configuration object.

```javascript
const observer = new IntersectionObserver(callback, {
  root: null,
  rootMargin: "0px",
  threshold: 0
});
```

**root**

Defines the element used as the observation root.

* `null` uses the viewport.
* An element uses that element as the root.

```javascript
const observer = new IntersectionObserver(callback, {
  root: document.querySelector("#scroll-container")
});
```

When an element is used as the root, it must be an appropriate ancestor of the target.

**rootMargin**

Expands or shrinks the root's effective intersection area.

```javascript
const observer = new IntersectionObserver(callback, {
  rootMargin: "100px"
});
```

This can trigger loading before an element actually enters the visible viewport.

Negative margins shrink the effective root area.

```javascript
const observer = new IntersectionObserver(callback, {
  rootMargin: "-50px 0px"
});
```

**threshold**

Defines the intersection ratio at which the observer callback should be notified.

```javascript
const observer = new IntersectionObserver(callback, {
  threshold: 0.5
});
```

The callback is triggered when the intersection ratio crosses the configured threshold.

You can provide multiple thresholds:

```javascript
const observer = new IntersectionObserver(callback, {
  threshold: [0, 0.25, 0.5, 0.75, 1]
});
```

The intersection ratio represents the proportion of the target's area that intersects the root's intersection area.

# 🗁 IntersectionObserverEntry

The observer callback receives an array of `IntersectionObserverEntry` objects.

Important properties include:

| Property | Description |
| --- | --- |
| `target` | Observed element |
| `isIntersecting` | Whether the target intersects the root |
| `intersectionRatio` | Proportion of the target area intersecting the root |
| `boundingClientRect` | Target's bounding rectangle |
| `intersectionRect` | Rectangle representing the intersection area |
| `rootBounds` | Root intersection rectangle, when available |
| `time` | Time when the intersection was recorded |

Example:

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    console.log("Target:", entry.target);
    console.log("Visible:", entry.isIntersecting);
    console.log("Ratio:", entry.intersectionRatio);
  });
});
```

`isIntersecting` indicates geometric intersection, not necessarily that the element is unobstructed or actually visible to the user.

# 🗁 Lazy Loading Images

Lazy loading delays image loading until an image approaches the viewport.

```html
<img
  class="lazy-image"
  data-src="/images/photo.jpg"
  alt="A landscape"
  width="800"
  height="500"
>
```

```javascript
const images = document.querySelectorAll(".lazy-image");

const observer = new IntersectionObserver((entries, observer) => {
  entries.forEach((entry) => {
    if (!entry.isIntersecting) return;

    const image = entry.target;

    image.src = image.dataset.src;

    image.removeAttribute("data-src");

    observer.unobserve(image);
  });
}, {
  rootMargin: "200px"
});

images.forEach((image) => {
  observer.observe(image);
});
```

The image begins loading when it approaches the viewport.

For ordinary images, native browser lazy loading is often simpler:

```html
<img
  src="/images/photo.jpg"
  loading="lazy"
  alt="A landscape"
  width="800"
  height="500"
>
```

Use `IntersectionObserver` when you need custom loading behavior or more control over visibility.

# 🗁 Infinite Scrolling

Infinite scrolling loads additional content when a user approaches the end of a list.

A sentinel element can be observed to detect when more content should load.

```html
<div id="items"></div>
<div id="sentinel"></div>
```

```javascript
const items = document.querySelector("#items");
const sentinel = document.querySelector("#sentinel");

let page = 1;
let loading = false;
let finished = false;

async function loadMore() {
  if (loading || finished) return;

  loading = true;

  try {
    const response = await fetch(`/api/items?page=${page}`);

    if (!response.ok) {
      throw new Error("Failed to load items");
    }

    const data = await response.json();

    if (data.items.length === 0) {
      finished = true;
      observer.disconnect();
      return;
    }

    data.items.forEach((item) => {
      const element = document.createElement("p");

      element.textContent = item.title;

      items.append(element);
    });

    page++;
  } catch (error) {
    console.error(error);
  } finally {
    loading = false;
  }
}

const observer = new IntersectionObserver((entries) => {
  if (entries.some((entry) => entry.isIntersecting)) {
    loadMore();
  }
}, {
  rootMargin: "300px"
});

observer.observe(sentinel);
```

The loading flag prevents multiple concurrent requests.

A production implementation should also handle retries, request cancellation, duplicate content, and accessible loading status.

# 🗁 IntersectionObserver Methods

**observe()**

Starts observing a target.

```javascript
observer.observe(target);
```

**unobserve()**

Stops observing a specific target.

```javascript
observer.unobserve(target);
```

**disconnect()**

Stops observing all targets.

```javascript
observer.disconnect();
```

**takeRecords()**

Returns pending intersection records and clears the queue.

```javascript
const records = observer.takeRecords();
```

# 🗁 ResizeObserver

`ResizeObserver` monitors changes to an element's dimensions.

It is useful when a component needs to respond to its own size rather than relying only on viewport dimensions.

Common use cases include:

* Responsive charts.
* Resizable panels.
* Dynamic component layouts.
* Text fitting.
* Embedded widgets.
* Container-dependent behavior.

Create an observer:

```javascript
const observer = new ResizeObserver((entries) => {
  console.log(entries);
});
```

Observe an element:

```javascript
const container = document.querySelector("#container");

observer.observe(container);
```

The callback receives an array of `ResizeObserverEntry` objects.

# 🗁 ResizeObserverEntry

Important properties include:

| Property | Description |
| --- | --- |
| `target` | Observed element |
| `contentRect` | Content box dimensions and position |
| `contentBoxSize` | Content box size information |
| `borderBoxSize` | Border box size information |
| `devicePixelContentBoxSize` | Content box dimensions in device pixels |

Read an element's dimensions:

```javascript
const observer = new ResizeObserver((entries) => {
  entries.forEach((entry) => {
    console.log(entry.contentRect.width);
    console.log(entry.contentRect.height);
  });
});
```

The `contentRect` property is retained for compatibility. For modern implementations, `contentBoxSize` and `borderBoxSize` provide more detailed box-size information.

# 🗁 ResizeObserver Box Options

The `observe()` method accepts an optional box configuration.

**content-box**

Observes changes to the content box.

```javascript
observer.observe(container, {
  box: "content-box"
});
```

**border-box**

Observes changes to the border box.

```javascript
observer.observe(container, {
  box: "border-box"
});
```

**device-pixel-content-box**

Observes the content box in device pixels.

```javascript
observer.observe(container, {
  box: "device-pixel-content-box"
});
```

The device-pixel option is useful for applications such as high-resolution canvas rendering. Browser support and availability can vary.

# 🗁 Responsive Component Example

A component can change its layout based on its own width.

```html
<div id="card-container">
  <div class="card">
    Responsive Card
  </div>
</div>
```

```css
.card {
  padding: 16px;
  background: #eee;
}

.card.compact {
  padding: 8px;
  font-size: 14px;
}
```

```javascript
const container = document.querySelector("#card-container");
const card = container.querySelector(".card");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const width = entry.contentRect.width;

    card.classList.toggle("compact", width < 400);
  }
});

observer.observe(container);
```

The component adapts when its container changes size, regardless of whether the viewport itself changes.

# 🗁 ResizeObserver Loop Issues

A resize observer callback can modify the observed element's dimensions.

This can trigger another resize notification.

```javascript
const observer = new ResizeObserver((entries) => {
  entries.forEach((entry) => {
    entry.target.style.width = "500px";
  });
});
```

If the callback repeatedly causes additional size changes, the browser may report a ResizeObserver loop error.

Avoid unnecessary size modifications inside resize callbacks.

Useful practices include:

* Compare the new dimensions with the current state before updating.
* Avoid continuously changing the observed element's own dimensions.
* Prefer updating child elements when appropriate.
* Schedule visual updates with `requestAnimationFrame()` when necessary.
* Keep layout changes predictable.

# 🗁 ResizeObserver Methods

**observe()**

Starts observing an element.

```javascript
observer.observe(container);
```

**unobserve()**

Stops observing one element.

```javascript
observer.unobserve(container);
```

**disconnect()**

Stops observing all registered elements.

```javascript
observer.disconnect();
```

# 🗁 PerformanceObserver

`PerformanceObserver` monitors performance entries produced by the browser's Performance Timeline.

It can help measure:

* Resource loading.
* Navigation timing.
* Largest Contentful Paint.
* Layout shifts.
* Long tasks.
* User interaction timing.

Create an observer:

```javascript
const observer = new PerformanceObserver((list) => {
  console.log(list.getEntries());
});
```

Start observing supported entry types:

```javascript
observer.observe({
  type: "resource",
  buffered: true
});
```

The `buffered` option allows the observer to receive matching entries that were recorded before observation began, when supported for the selected entry type.

# 🗁 Performance Entry Types

Common performance entry types include:

| Entry type | Description |
| --- | --- |
| `navigation` | Navigation timing information |
| `resource` | Resource loading performance |
| `paint` | Paint timing information |
| `mark` | Application-defined performance markers |
| `measure` | Application-defined performance measurements |
| `longtask` | Long tasks on the main thread |
| `largest-contentful-paint` | Largest Contentful Paint candidates |
| `layout-shift` | Layout shift information |
| `event` | Event timing information |

Available entry types depend on browser support.

Check supported types:

```javascript
console.log(PerformanceObserver.supportedEntryTypes);
```

# 🗁 Observing Resource Loading

Monitor resource loading performance:

```javascript
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("Resource:", entry.name);
    console.log("Duration:", entry.duration);
    console.log("Start time:", entry.startTime);
  }
});

observer.observe({
  type: "resource",
  buffered: true
});
```

This can help identify slow images, scripts, stylesheets, and other resources.

# 🗁 Measuring Custom Performance

The Performance API allows applications to create custom marks and measurements.

```javascript
performance.mark("operation-start");

// Perform application work.

performance.mark("operation-end");

performance.measure(
  "operation-duration",
  "operation-start",
  "operation-end"
);
```

Observe custom measurements:

```javascript
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name);
    console.log(entry.duration);
  }
});

observer.observe({
  type: "measure",
  buffered: true
});
```

This helps developers measure the execution time of important application operations.

# 🗁 Managing PerformanceObserver

The `PerformanceObserver` interface provides several useful methods.

**observe()**

Starts observing performance entries.

```javascript
observer.observe({
  entryTypes: ["mark", "measure"]
});
```

The `entryTypes` configuration observes multiple entry types in one observer.

Alternatively, `type` can be used to observe a single entry type and can support the `buffered` option.

**disconnect()**

Stops observing performance entries.

```javascript
observer.disconnect();
```

**takeRecords()**

Returns pending performance entries and clears the observer's queue.

```javascript
const records = observer.takeRecords();
```

# 🗁 Observer Lifecycle and Cleanup

Observers should be disconnected or unobserved when they are no longer needed.

For example:

```javascript
const observer = new IntersectionObserver((entries) => {
  // Handle intersection changes.
});

observer.observe(target);

// Later, when observation is no longer needed:
observer.unobserve(target);
```

For observers monitoring multiple elements:

```javascript
observer.disconnect();
```

Cleanup is especially important in:

* Single-page applications.
* Component-based frameworks.
* Dynamically created interfaces.
* Modal and dialog systems.
* Long-running applications.

Without proper cleanup, unnecessary callbacks and retained references can increase memory usage and application complexity.

# 🗁 Choosing the Correct Observer

Choose an observer based on the type of change you need to monitor.

**Use MutationObserver when:**

* DOM elements are added or removed dynamically.
* Attributes change and those changes matter to your application.
* Text nodes are modified by external scripts or components.

**Use IntersectionObserver when:**

* Elements enter or leave a viewport or scroll container.
* Images should load near the viewport.
* Content should load as users scroll.

**Use ResizeObserver when:**

* A component's dimensions change.
* Layout depends on the size of a container.
* A chart or canvas needs to adapt to available space.

**Use PerformanceObserver when:**

* Runtime performance needs monitoring.
* Resource timing information is required.
* Core Web Vitals-related performance entries need to be collected.

# 🗁 Best Practices

* Use the observer API designed for the change being monitored.
* Avoid polling the DOM with repeated timers when an observer is suitable.
* Keep observer callbacks lightweight.
* Filter mutation records before performing expensive work.
* Use `unobserve()` when an individual target is no longer relevant.
* Use `disconnect()` when the observer is no longer needed.
* Avoid modifying observed elements in ways that repeatedly trigger callbacks.
* Use `rootMargin` to prepare resources before they become visible.
* Use suitable intersection thresholds for visibility requirements.
* Avoid assuming intersection means an element is unobstructed.
* Check browser support for specialized performance entry types.
* Clean up observers when components are removed.

# 🗁 Common Mistakes

**Forgetting to call `observe()`**

Creating an observer does not automatically start observation.

```javascript
const observer = new MutationObserver(callback);

observer.observe(target, {
  childList: true
});
```

**Using MutationObserver to detect element visibility**

MutationObserver monitors DOM mutations, not viewport intersection.

Use IntersectionObserver for visibility-related behavior.

**Using window resize events for every component**

The window's dimensions can remain unchanged while an individual element changes size.

Use ResizeObserver when the component's own dimensions matter.

**Assuming every PerformanceObserver entry type is supported**

Check available entry types before relying on specialized metrics.

**Forgetting cleanup**

Disconnect observers when their work is complete to prevent unnecessary observation.

# 🗁 Summary

* DOM observers monitor changes asynchronously through callback functions.
* `MutationObserver` detects changes to the DOM tree, attributes, and text nodes.
* `IntersectionObserver` detects intersection between targets and a root.
* `ResizeObserver` monitors element dimension changes.
* `PerformanceObserver` monitors entries in the Performance Timeline.
* `observe()` starts monitoring.
* `unobserve()` stops monitoring a specific target where supported.
* `disconnect()` stops all observation for an observer.
* `takeRecords()` retrieves pending records and clears the queue.
* Proper cleanup and lightweight callbacks help maintain application performance.
