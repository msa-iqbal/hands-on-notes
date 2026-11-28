# Resize Observer API

The **Resize Observer API** allows JavaScript to observe changes in the dimensions of an HTML element.

It notifies your application whenever an observed element's size changes, regardless of whether the change comes from a viewport resize, content updates, CSS changes, or changes to its parent layout.

This makes it useful for building responsive components that need to react to their own dimensions rather than the dimensions of the browser window.

# 🗁 Why Resize Observer Is Needed

Traditionally, developers used the `resize` event on the `window` object to detect size changes.

However, the window resize event only detects changes to the browser viewport. It does not directly detect when an individual element changes size.

For example:

* A sidebar expands or collapses.
* A dashboard panel changes dimensions.
* A card becomes wider because its parent layout changes.
* A chart container changes size.
* A component is resized without resizing the browser window.

Resize Observer solves this problem by observing individual elements.

# 🗁 Resize Observer vs Window Resize

| Feature | Window Resize | Resize Observer |
| --- | --- | --- |
| Observes viewport | Yes | No |
| Observes individual elements | No | Yes |
| Detects parent layout changes | Indirectly | Yes, when observed element changes size |
| Detects content-driven resizing | Not directly | Yes |
| Callback receives dimensions | No | Yes |
| Typical use | Viewport responsiveness | Component responsiveness |

Use `window.resize` when your logic depends on viewport dimensions.

Use `ResizeObserver` when your logic depends on an element's dimensions.

# 🗁 Creating a Resize Observer

Create an observer using the `ResizeObserver` constructor.

The constructor accepts a callback function that runs whenever an observed element's size changes.

```javascript
const observer = new ResizeObserver((entries) => {
  console.log("Element size changed");
});
```

The callback receives an array of `ResizeObserverEntry` objects.

Each entry represents an observed element whose dimensions have changed.

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    console.log(entry.target);
    console.log(entry.contentRect.width);
    console.log(entry.contentRect.height);
  }
});
```

# 🗁 Observing an Element

Use the `observe()` method to start observing an element.

```html
<div id="card">
  Resize this card
</div>
```

```javascript
const card = document.querySelector("#card");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    console.log("Width:", entry.contentRect.width);
    console.log("Height:", entry.contentRect.height);
  }
});

observer.observe(card);
```

The callback runs when the observed element's size changes. It also receives an initial observation notification after observation begins.

# 🗁 Observing Multiple Elements

A single observer can monitor multiple elements.

```html
<div class="card">Card One</div>
<div class="card">Card Two</div>
<div class="card">Card Three</div>
```

```javascript
const cards = document.querySelectorAll(".card");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    console.log({
      element: entry.target,
      width: entry.contentRect.width,
      height: entry.contentRect.height
    });
  }
});

cards.forEach((card) => {
  observer.observe(card);
});
```

Each changed element is reported through its own entry.

# 🗁 Unobserving an Element

Use `unobserve()` to stop observing a specific element.

```javascript
observer.unobserve(card);
```

Other elements registered with the same observer continue to be observed.

# 🗁 Disconnecting an Observer

Use `disconnect()` to stop observing every element registered with an observer.

```javascript
observer.disconnect();
```

This is useful when a component is removed or an observation process is no longer needed.

# 🗁 ResizeObserverEntry

Each callback entry contains information about the observed element and its dimensions.

Important properties include:

| Property | Description |
| --- | --- |
| `target` | The observed DOM element |
| `contentRect` | Content area dimensions |
| `contentBoxSize` | Content box dimensions in logical axes |
| `borderBoxSize` | Border box dimensions in logical axes |
| `devicePixelContentBoxSize` | Content box dimensions in device pixels |

Example:

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    console.log("Element:", entry.target);

    console.log("Content:", entry.contentRect);

    console.log("Content Box:", entry.contentBoxSize);

    console.log("Border Box:", entry.borderBoxSize);
  }
});
```

# 🗁 contentRect

The `contentRect` property provides the dimensions of an element's content area.

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;

    console.log(width, height);
  }
});
```

It exposes familiar physical dimensions:

* `width`: Content width.
* `height`: Content height.
* `top`, `right`, `bottom`, and `left`: Content rectangle coordinates.

`contentRect` is widely supported and remains useful for compatibility. However, modern implementations should generally prefer the box-size properties when logical dimensions or specific box measurements are needed.

# 🗁 contentBoxSize

The `contentBoxSize` property provides the content box dimensions using logical axes.

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const size = entry.contentBoxSize[0];

    console.log("Inline Size:", size.inlineSize);
    console.log("Block Size:", size.blockSize);
  }
});
```

The content box includes the element's content but excludes padding, borders, and margins.

# 🗁 borderBoxSize

The `borderBoxSize` property provides the dimensions of the border box.

It includes:

* Content.
* Padding.
* Borders.

It excludes margins.

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const size = entry.borderBoxSize[0];

    console.log("Inline Size:", size.inlineSize);
    console.log("Block Size:", size.blockSize);
  }
});
```

Use this property when your component needs to respond to the complete element dimensions, including padding and borders.

# 🗁 devicePixelContentBoxSize

The `devicePixelContentBoxSize` property provides content box dimensions in device pixels.

This is especially useful when rendering graphics on a high-resolution display.

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const size = entry.devicePixelContentBoxSize?.[0];

    if (size) {
      console.log("Device Pixel Width:", size.inlineSize);
      console.log("Device Pixel Height:", size.blockSize);
    }
  }
});
```

Unlike CSS pixel dimensions, device pixel dimensions account for the display's pixel density.

For example, a content area measuring 300 CSS pixels on a display with a device pixel ratio of 2 may require approximately 600 device pixels for a sharp canvas rendering.

# 🗁 ResizeObserverSize

The `contentBoxSize`, `borderBoxSize`, and `devicePixelContentBoxSize` properties contain `ResizeObserverSize` objects.

Each object exposes two dimensions:

| Property | Description |
| --- | --- |
| `inlineSize` | Size along the inline axis |
| `blockSize` | Size along the block axis |

These are logical dimensions rather than fixed physical width and height.

The properties are arrays because an element can have multiple fragments in certain layout situations, such as fragmented content across columns.

Most ordinary elements produce a single entry.

For practical code, use the first entry when you know your layout does not require handling multiple fragments:

```javascript
const size = entry.contentBoxSize[0];

const inlineSize = size.inlineSize;
const blockSize = size.blockSize;
```

A compatibility-friendly helper can handle implementations that expose a single object instead of an array:

```javascript
function getBoxSize(boxSize) {
  return Array.isArray(boxSize) ? boxSize[0] : boxSize;
}
```

# 🗁 Logical Dimensions vs Physical Dimensions

CSS uses two different dimension concepts.

**Physical dimensions:**

* Width
* Height

**Logical dimensions:**

* Inline size
* Block size

In the default horizontal writing mode:

* `inlineSize` corresponds to width.
* `blockSize` corresponds to height.

In a vertical writing mode, their relationship changes.

```css
.vertical {
  writing-mode: vertical-rl;
}
```

For vertical writing:

* `inlineSize` generally corresponds to height.
* `blockSize` generally corresponds to width.

Logical dimensions make components more adaptable to different writing modes and international layouts.

# 🗁 Box Options

The `observe()` method accepts an optional configuration object containing a `box` option.

Available values:

| Option | Observed dimensions |
| --- | --- |
| `content-box` | Content box |
| `border-box` | Border box |
| `device-pixel-content-box` | Content box in device pixels |

**Content Box**

```javascript
observer.observe(element, {
  box: "content-box"
});
```

This is the default observation box.

**Border Box**

```javascript
observer.observe(element, {
  box: "border-box"
});
```

Use this when changes to padding or borders should also trigger observations.

**Device Pixel Content Box**

```javascript
observer.observe(element, {
  box: "device-pixel-content-box"
});
```

Use this for applications that need precise device-pixel dimensions, such as canvas rendering.

Support for device-pixel observation varies, so provide a fallback when necessary.

# 🗁 Responsive Component Behavior

Resize Observer allows a component to change its behavior according to its own available space.

For example, a card can switch between compact and expanded layouts.

```html
<div class="card">
  <h3>Dashboard Card</h3>
  <p>Responsive component content.</p>
</div>
```

```css
.card {
  padding: 20px;
  background: #f1f5f9;
  border-radius: 8px;
}

.card.compact {
  padding: 10px;
  font-size: 14px;
}
```

```javascript
const card = document.querySelector(".card");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const width = entry.contentRect.width;

    card.classList.toggle("compact", width < 300);
  }
});

observer.observe(card);
```

The component responds to its own dimensions instead of relying on viewport breakpoints.

For purely visual styling, CSS container queries are often preferable. Resize Observer is useful when JavaScript behavior must also change.

# 🗁 Responsive Chart Resizing

Charts often need to adapt when their container changes dimensions.

```html
<div id="chart-container">
  <canvas id="chart"></canvas>
</div>
```

```css
#chart-container {
  width: 100%;
  height: 300px;
}

#chart {
  display: block;
  width: 100%;
  height: 100%;
}
```

```javascript
const container = document.querySelector("#chart-container");
const canvas = document.querySelector("#chart");

const context = canvas.getContext("2d");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;

    const dpr = window.devicePixelRatio || 1;

    canvas.width = Math.round(width * dpr);
    canvas.height = Math.round(height * dpr);

    context.setTransform(dpr, 0, 0, dpr, 0, 0);

    // Redraw the chart using CSS-pixel dimensions.
    drawChart(context, width, height);
  }
});

observer.observe(container);

function drawChart(context, width, height) {
  context.clearRect(0, 0, width, height);

  context.beginPath();
  context.moveTo(0, height);
  context.lineTo(width, 0);
  context.stroke();
}
```

The canvas backing dimensions are scaled for the device pixel ratio, while drawing coordinates remain in CSS pixels.

# 🗁 Canvas with Device Pixel Dimensions

When accurate device-pixel dimensions are important, use `devicePixelContentBoxSize` when available.

```javascript
const canvas = document.querySelector("canvas");
const context = canvas.getContext("2d");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const deviceSize = entry.devicePixelContentBoxSize?.[0];

    if (deviceSize) {
      canvas.width = deviceSize.inlineSize;
      canvas.height = deviceSize.blockSize;
    } else {
      const { width, height } = entry.contentRect;
      const dpr = window.devicePixelRatio || 1;

      canvas.width = Math.round(width * dpr);
      canvas.height = Math.round(height * dpr);
    }

    // Redraw the canvas after updating its backing dimensions.
  }
});

try {
  observer.observe(canvas, {
    box: "device-pixel-content-box"
  });
} catch {
  observer.observe(canvas, {
    box: "content-box"
  });
}
```

The fallback uses CSS pixel dimensions multiplied by the device pixel ratio.

When using the fallback, account for changes in device pixel ratio separately if your application can move between displays or browser zoom levels.

# 🗁 Responsive Text and Layout

Resize Observer can also support dynamic text or layout behavior.

```javascript
const panel = document.querySelector(".panel");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const width = entry.contentRect.width;

    if (width < 400) {
      panel.dataset.layout = "compact";
    } else {
      panel.dataset.layout = "expanded";
    }
  }
});

observer.observe(panel);
```

```css
.panel[data-layout="compact"] {
  font-size: 14px;
}

.panel[data-layout="expanded"] {
  font-size: 18px;
}
```

This approach is useful for components whose behavior depends on their actual available space.

# 🗁 Resize Observer and CSS Container Queries

CSS container queries can adapt component styling based on the size of a container.

```css
.card-container {
  container-type: inline-size;
}

.card {
  display: grid;
  grid-template-columns: 1fr;
}

@container (min-width: 500px) {
  .card {
    grid-template-columns: 1fr 1fr;
  }
}
```

Use CSS container queries when the requirement is purely visual.

Use Resize Observer when JavaScript needs to react to dimension changes, such as resizing a chart, updating a canvas, or recalculating component behavior.

# 🗁 Resize Observer Loop Problems

A Resize Observer callback can accidentally create an infinite resizing cycle.

For example:

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    entry.target.style.width =
      `${entry.contentRect.width + 10}px`;
  }
});

observer.observe(document.querySelector(".box"));
```

The callback increases the element's width every time it detects a resize.

This causes another resize notification, which changes the width again.

Browsers detect problematic resize cycles and may report:

```text
ResizeObserver loop completed with undelivered notifications.
```

# 🗁 Avoiding Resize Observer Loops

Avoid modifying the observed element's dimensions in a way that continuously triggers new observations.

Use `requestAnimationFrame()` to schedule layout changes when appropriate:

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const width = entry.contentRect.width;

    requestAnimationFrame(() => {
      entry.target.style.setProperty(
        "--observed-width",
        `${width}px`
      );
    });
  }
});
```

This schedules the update for a future animation frame.

However, `requestAnimationFrame()` does not automatically eliminate feedback loops. The underlying layout logic must still avoid repeatedly changing the observed dimensions.

Other useful practices:

* Avoid writing dimensions that directly depend on the same observed dimensions.
* Compare the new value with the previous value before applying updates.
* Prefer CSS for purely visual layout changes.
* Observe a stable parent when appropriate.
* Keep resize callbacks small and predictable.

# 🗁 Lifecycle Management

Always clean up observers when their associated components are removed.

Otherwise, unnecessary observation can continue and retain references to elements.

```javascript
const element = document.querySelector(".component");

const observer = new ResizeObserver((entries) => {
  console.log(entries);
});

observer.observe(element);

// When the component is removed:
observer.disconnect();
```

For component-based frameworks, disconnect observers during component cleanup or unmount.

Example using React:

```jsx
import { useEffect, useRef } from "react";

function ResponsiveComponent() {
  const elementRef = useRef(null);

  useEffect(() => {
    const element = elementRef.current;

    if (!element) return;

    const observer = new ResizeObserver((entries) => {
      for (const entry of entries) {
        console.log(entry.contentRect.width);
      }
    });

    observer.observe(element);

    return () => {
      observer.disconnect();
    };
  }, []);

  return <div ref={elementRef}>Responsive Component</div>;
}
```

# 🗁 Feature Detection

Check whether Resize Observer is available before using it.

```javascript
if ("ResizeObserver" in window) {
  const observer = new ResizeObserver((entries) => {
    console.log(entries);
  });

  observer.observe(document.querySelector(".box"));
} else {
  console.log("Resize Observer is not supported.");
}
```

For individual box-size properties, check their availability when needed:

```javascript
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    if (entry.borderBoxSize) {
      console.log(entry.borderBoxSize);
    } else {
      console.log(entry.contentRect);
    }
  }
});
```

Resize Observer is supported in modern major browsers. Check compatibility requirements for older browser versions and less widely supported box-size features.

# 🗁 Performance Best Practices

* Reuse an observer when multiple elements need similar observation behavior.
* Observe only the elements that actually require JavaScript size tracking.
* Keep callbacks lightweight.
* Avoid expensive DOM reads and writes inside resize callbacks.
* Batch visual updates when appropriate.
* Avoid unnecessary state updates when dimensions have not meaningfully changed.
* Disconnect observers when components are removed.
* Prefer CSS media queries and container queries for styling-only responsiveness.
* Use `devicePixelContentBoxSize` when accurate device-pixel dimensions are required and supported.

# 🗁 Complete Practical Example

This example creates a responsive panel that changes its layout according to its own width.

```html
<div class="container">
  <div class="responsive-panel">
    <h2>Responsive Panel</h2>
    <p>
      Resize the container to see the component respond.
    </p>
    <span class="status"></span>
  </div>
</div>
```

```css
.container {
  width: 100%;
  max-width: 800px;
  resize: horizontal;
  overflow: auto;
  padding: 10px;
  border: 1px solid #999;
}

.responsive-panel {
  padding: 20px;
  background: #e2e8f0;
  border-radius: 8px;
}

.responsive-panel.compact {
  padding: 10px;
  background: #fef3c7;
}

.responsive-panel.expanded {
  padding: 30px;
  background: #dcfce7;
}
```

```javascript
const container = document.querySelector(".container");
const panel = document.querySelector(".responsive-panel");
const status = document.querySelector(".status");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const width = entry.contentRect.width;

    const isCompact = width < 400;

    panel.classList.toggle("compact", isCompact);
    panel.classList.toggle("expanded", !isCompact);

    status.textContent = `Container width: ${Math.round(width)}px`;
  }
});

observer.observe(container);

// Clean up when no longer needed:
// observer.disconnect();
```

The observer monitors the container rather than the browser viewport. The panel changes its appearance when the container crosses the selected width threshold.

# 🗁 Summary

Resize Observer is a browser API for detecting changes in individual element dimensions.

Key concepts:

* `ResizeObserver`: Creates an observer.
* `observe()`: Starts observing an element.
* `unobserve()`: Stops observing one element.
* `disconnect()`: Stops all observations.
* `ResizeObserverEntry`: Provides information about a resized element.
* `contentRect`: Provides content dimensions using physical width and height.
* `contentBoxSize`: Provides logical content box dimensions.
* `borderBoxSize`: Provides logical border box dimensions.
* `devicePixelContentBoxSize`: Provides content dimensions in device pixels.
* `requestAnimationFrame()`: Can schedule visual updates outside the current callback.

Resize Observer is particularly useful for responsive JavaScript components, dashboards, charts, canvas rendering, and element-based layout behavior.
