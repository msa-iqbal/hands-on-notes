# Rendering Performance

Rendering performance describes how efficiently a browser updates and displays the visual interface of a web application.

Every time an application changes its interface, the browser may need to perform operations such as:

* JavaScript execution.
* DOM updates.
* Style calculations.
* Layout calculations.
* Painting.
* Compositing.

If these operations are unnecessarily expensive, the application may become slow, animations may stutter, and user interactions may feel unresponsive.

Rendering performance is particularly important in applications with frequently changing interfaces, complex layouts, large data tables, dashboards, animations, and interactive components.

# 🗁 Understanding Browser Rendering

The browser transforms HTML, CSS, and JavaScript into the visual interface displayed on the screen.

A simplified rendering pipeline:

```text
HTML + CSS + JavaScript
          |
          v
      DOM / CSSOM
          |
          v
       Style
      Calculation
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
      Final Pixels
```

The browser does not necessarily execute every stage after every change.

The operations required depend on the type of change.

For example:

* Changing an element's width may require layout, paint, and compositing.
* Changing its background color may require paint and compositing.
* Changing its transform may be handled primarily by compositing when the browser can optimize the operation.

Understanding which stages are triggered by different CSS and DOM changes helps developers avoid unnecessary rendering work.

# 🗁 Style Calculation

Style calculation determines which CSS rules apply to each DOM element.

The browser considers:

* Stylesheet rules.
* CSS selectors.
* Selector specificity.
* Inheritance.
* CSS custom properties.
* Media queries.
* Pseudo-classes.
* Inline styles.

Example:

```html
<div class="card">
  <h2>Product</h2>
  <p>Product description</p>
</div>
```

```css
.card {
  padding: 20px;
  background: white;
}

.card h2 {
  font-size: 24px;
}

.card p {
  color: #666;
}
```

When relevant styles change, the browser may need to recalculate the computed styles of affected elements.

This is commonly referred to as style recalculation.

Excessive DOM changes and broad style invalidations can increase the amount of work required.

**Best practices:**

* Avoid unnecessarily complex DOM structures.
* Use maintainable CSS selectors.
* Avoid repeatedly changing inline styles when a class change is sufficient.
* Avoid unnecessary DOM mutations.
* Keep component styling predictable.

Modern browsers optimize CSS matching extensively, so selector complexity alone is rarely the primary performance bottleneck. Measure before rewriting selectors.

# 🗁 Layout and Reflow

Layout determines the size and position of elements in the document.

For example:

```css
.container {
  display: flex;
  gap: 20px;
}

.card {
  width: 300px;
  padding: 16px;
}
```

The browser calculates the dimensions and positions of the container and its children.

Layout may be triggered by changes to properties such as:

* `width`.
* `height`.
* `padding`.
* `margin`.
* `display`.
* `position`.
* `font-size`.
* `line-height`.
* Content dimensions.

A layout update can affect more than the element that changed.

For example, changing the height of an element near the top of a document may move many elements below it.

**Reflow**

Reflow is a commonly used term for recalculating element layout after changes that affect geometry.

Example:

```javascript
const box = document.querySelector(".box");

box.style.width = "500px";
```

The browser may need to recalculate layout because the element's dimensions have changed.

Repeated unnecessary layout calculations can reduce rendering performance.

# 🗁 Paint and Repaint

Painting is the process of drawing visual properties into graphical layers or drawing surfaces.

Examples include:

* Text.
* Background colors.
* Borders.
* Shadows.
* Images.
* Gradients.

Changing a visual property may require repainting affected areas.

Example:

```javascript
const box = document.querySelector(".box");

box.style.backgroundColor = "blue";
```

Changing the background color generally requires paint work but does not normally require layout.

**Repaint**

Repaint refers to redrawing visual content after a change that does not necessarily affect layout.

Some changes may trigger both layout and paint.

For example:

```javascript
box.style.width = "500px";
```

Changing width can affect geometry and require both operations.

# 🗁 Compositing

Compositing combines graphical layers into the final image displayed by the browser.

Modern browsers may create separate composited layers for certain elements and rendering operations.

Some visual changes can be handled efficiently during compositing without repeating layout or paint.

Examples often suitable for compositor-based animation include:

* `transform`.
* `opacity`.

Example:

```css
.box {
  transition: transform 300ms ease;
}

.box:hover {
  transform: translateX(20px);
}
```

Another example:

```css
.fade {
  transition: opacity 300ms ease;
}

.fade:hover {
  opacity: 0.5;
}
```

These properties are often preferable for animations because they can avoid repeated layout calculations.

However, compositor-only behavior is not guaranteed in every situation. The browser's rendering pipeline depends on the element, effects, layer structure, and implementation.

# 🗁 Layout vs Paint vs Composite

Understanding the differences helps identify expensive visual updates.

| Operation | Responsibility | Example |
| --- | --- | --- |
| Style | Calculate applicable CSS | Changing a class |
| Layout | Calculate size and position | Changing width |
| Paint | Draw visual properties | Changing background |
| Composite | Combine layers | Updating transform |

A simplified comparison:

```text
Change width
    |
    v
Style
    |
    v
Layout
    |
    v
Paint
    |
    v
Composite
```

```text
Change background
    |
    v
Style
    |
    v
Paint
    |
    v
Composite
```

```text
Change transform
    |
    v
Composite
```

The last example represents an optimized case, not a universal guarantee.

# 🗁 Forced Synchronous Layout

Forced synchronous layout happens when JavaScript requests layout-dependent information after making changes that invalidate the current layout.

The browser may need to calculate layout immediately to return an accurate measurement.

Consider:

```javascript
const box = document.querySelector(".box");

box.style.width = "500px";

const height = box.offsetHeight;

console.log(height);
```

After changing the width, reading `offsetHeight` may force the browser to perform layout before returning the value.

This is not inherently incorrect, but repeated forced layout calculations can become expensive.

# 🗁 Layout Thrashing

Layout thrashing occurs when JavaScript repeatedly alternates between DOM writes and layout-dependent reads.

Problematic example:

```javascript
const elements = document.querySelectorAll(".item");

elements.forEach((element) => {
  element.style.width = "300px";

  const height = element.offsetHeight;

  element.style.height = `${height + 20}px`;
});
```

The browser may need to perform layout repeatedly because each read follows a write that invalidates layout.

A better approach separates reads and writes.

```javascript
const elements = [...document.querySelectorAll(".item")];

// Read layout information first.
const heights = elements.map((element) => {
  return element.offsetHeight;
});

// Perform DOM writes afterward.
elements.forEach((element, index) => {
  element.style.width = "300px";
  element.style.height = `${heights[index] + 20}px`;
});
```

This reduces repeated read-write alternation.

However, the width changes can still cause a layout calculation, and the measured heights were collected before those changes. Whether this produces the intended result depends on the application logic.

**General principle:**

* Perform layout reads together.
* Perform DOM writes together.
* Avoid unnecessary synchronous measurements.
* Measure only when the result is actually needed.

# 🗁 The Main Thread and Rendering

The browser main thread handles many operations required for application responsiveness.

These include:

* JavaScript execution.
* DOM event handling.
* Style calculations.
* Layout.
* Some painting-related work.
* Other browser tasks.

When JavaScript blocks the main thread, the browser may not be able to process pending interactions or rendering work promptly.

Example:

```javascript
function expensiveCalculation() {
  let result = 0;

  for (let index = 0; index < 100000000; index++) {
    result += index;
  }

  return result;
}

console.log(expensiveCalculation());
```

This operation may occupy the main thread long enough to make the page feel frozen.

Possible solutions include:

* Reducing unnecessary calculations.
* Splitting expensive work into smaller tasks.
* Using Web Workers for suitable CPU-intensive operations.
* Avoiding unnecessary synchronous processing.
* Reducing expensive component updates.

# 🗁 Understanding the Event Loop

JavaScript execution and browser rendering are coordinated through the event loop.

A simplified model:

```text
          JavaScript Call Stack
                  |
                  v
             Task Queue
                  |
                  v
              Event Loop
                  |
                  v
          Microtask Checkpoint
                  |
                  v
          Rendering Opportunity
                  |
                  v
             Next Task
```

The browser processes JavaScript tasks and microtasks, then performs rendering work when appropriate.

A long-running task can delay the next opportunity to update the screen.

Consider:

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timeout callback");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise callback");
});

console.log("End");
```

Expected output:

```text
Start
End
Promise callback
Timeout callback
```

The synchronous code executes first.

The Promise callback runs as a microtask.

The timer callback runs later as a task when its timer becomes eligible and the event loop processes it.

Excessive microtask scheduling can also delay rendering opportunities because the browser processes pending microtasks before moving on.

# 🗁 requestAnimationFrame()

`requestAnimationFrame()` schedules a callback before the browser performs a repaint.

It is useful for coordinating JavaScript animations with the browser's rendering cycle.

Example:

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

The browser schedules the animation callback before an upcoming repaint.

This is generally preferable to using `setInterval()` for visual animations.

**Why use requestAnimationFrame()?**

* Synchronizes animation updates with browser rendering.
* Avoids unnecessary updates when the browser is not repainting.
* Supports smoother frame scheduling.
* Helps prevent excessive visual update frequency.

The browser may pause or throttle callbacks when a page is in the background.

# 🗁 Understanding Frame Rate

Frame rate describes how frequently a display updates its image.

It is measured in frames per second (FPS).

Common examples:

| Frame rate | Time per frame |
| --- | ---: |
| 30 FPS | 33.33 ms |
| 60 FPS | 16.67 ms |
| 90 FPS | 11.11 ms |
| 120 FPS | 8.33 ms |

At 60 FPS, the browser has approximately 16.67 milliseconds per frame.

This is the overall frame interval, not a guarantee that JavaScript has the entire interval available.

The browser must also perform style calculations, layout, paint, compositing, and other work.

If rendering consistently takes longer than the available frame interval, animations may appear choppy.

**Dropped frames**

Dropped frames occur when the browser cannot produce updates at the expected display cadence.

They can be caused by:

* Expensive JavaScript.
* Complex layouts.
* Excessive painting.
* Large numbers of DOM elements.
* Heavy visual effects.
* Main-thread contention.

# 🗁 Optimizing CSS Animations

CSS animations can often use properties that avoid repeated layout calculations.

Prefer:

```css
.card {
  transition: transform 200ms ease;
}

.card:hover {
  transform: translateY(-8px);
}
```

Instead of:

```css
.card {
  transition: margin-top 200ms ease;
}

.card:hover {
  margin-top: -8px;
}
```

The `transform` approach can often be handled more efficiently than changing layout-affecting properties such as `margin`.

Another example:

```css
.modal {
  opacity: 0;
  transform: translateY(20px);

  transition:
    opacity 200ms ease,
    transform 200ms ease;
}

.modal.is-open {
  opacity: 1;
  transform: translateY(0);
}
```

**Best practices:**

* Prefer `transform` and `opacity` for suitable animations.
* Avoid animating layout-affecting properties unnecessarily.
* Avoid excessive blur and large shadow animations.
* Keep animation complexity reasonable.
* Respect the user's reduced-motion preference.

Example:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

This is a broad fallback pattern. Individual applications should ensure that disabling motion does not remove essential feedback or functionality.

# 🗁 The will-change Property

The CSS `will-change` property provides a hint that an element is likely to change in the future.

Example:

```css
.animated-card {
  will-change: transform;
}
```

It may help browsers prepare for certain rendering changes.

However, it should not be applied to every element.

Excessive use can increase memory consumption and create unnecessary compositing layers.

Use it only when profiling identifies a meaningful benefit.

For example:

```css
.animated-card {
  transition: transform 200ms ease;
}

.animated-card.is-animating {
  will-change: transform;
}
```

The hint can be enabled near an animation and removed afterward when appropriate.

# 🗁 React Rendering Performance

React rendering performance concerns how efficiently React calculates and commits updates to the user interface.

React components may render when:

* Their state changes.
* Their parent renders.
* Their consumed context changes.
* External stores notify subscribed components.

A React render does not necessarily mean that the browser DOM changes.

React first calculates the next UI representation.

It then commits the necessary changes to the DOM.

Simplified process:

```text
State / Props / Context Change
             |
             v
       React Render
             |
             v
      Reconciliation
             |
             v
        Commit Phase
             |
             v
          DOM Update
             |
             v
     Browser Rendering
```

Understanding the difference between React rendering and browser rendering is important.

A component can render without producing meaningful DOM changes.

# 🗁 Avoiding Unnecessary React Renders

Consider:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <div>
      <h2>Counter</h2>

      <p>{count}</p>

      <button onClick={handleClick}>
        Increment
      </button>
    </div>
  );
}
```

When the state changes, React renders the component again.

This is expected behavior.

However, a parent component may also cause child components to render again.

Example:

```jsx
function ProductList({ products }) {
  return (
    <div>
      {products.map((product) => (
        <ProductCard
          key={product.id}
          product={product}
        />
      ))}
    </div>
  );
}

function ProductCard({ product }) {
  console.log("ProductCard rendered");

  return <article>{product.name}</article>;
}
```

If `ProductList` renders again, its child components may also render again.

For a small list, this is usually inexpensive.

For a large or complex interface, unnecessary rendering may become a performance concern.

# 🗁 React.memo()

`React.memo()` is a higher-order component that can skip rendering a component when its props are unchanged according to React's comparison.

Example:

```jsx
import { memo } from "react";

const ProductCard = memo(function ProductCard({ product }) {
  console.log("ProductCard rendered");

  return (
    <article>
      <h2>{product.name}</h2>
      <p>{product.price}</p>
    </article>
  );
});

export default ProductCard;
```

React compares the previous and next props using shallow equality by default.

If the props are unchanged, React can reuse the previous rendered result.

However, if the parent creates a new object on every render, the reference changes.

Example:

```jsx
<ProductCard
  product={{
    name: "Keyboard",
    price: 50,
  }}
/>
```

The object is recreated on each parent render, so the memoized component may still render.

Memoization should be applied where it provides measurable value.

# 🗁 useMemo()

`useMemo()` caches the result of a calculation between renders while its dependencies remain unchanged.

Example:

```jsx
import { useMemo, useState } from "react";

export default function ProductList({ products }) {
  const [search, setSearch] = useState("");

  const filteredProducts = useMemo(() => {
    return products.filter((product) =>
      product.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [products, search]);

  return (
    <div>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
        placeholder="Search products"
      />

      {filteredProducts.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}
```

The filtering calculation is recomputed when `products` or `search` changes.

`useMemo()` is useful when a calculation is expensive enough to justify caching.

It should not be used indiscriminately for simple calculations.

# 🗁 useCallback()

`useCallback()` caches a function definition between renders while its dependencies remain unchanged.

Example:

```jsx
import { memo, useCallback, useState } from "react";

const Button = memo(function Button({ onClick }) {
  console.log("Button rendered");

  return <button onClick={onClick}>Increment</button>;
});

export default function Counter() {
  const [count, setCount] = useState(0);

  const increment = useCallback(() => {
    setCount((current) => current + 1);
  }, []);

  return (
    <div>
      <p>{count}</p>

      <Button onClick={increment} />
    </div>
  );
}
```

Without `useCallback()`, a new function reference would be created during each render.

With `useCallback()`, the function reference remains stable while its dependencies remain unchanged.

This is especially useful when passing callbacks to memoized children or when a stable function reference is required by another optimization.

# 🗁 State Architecture and Rendering

How application state is organized can significantly affect rendering behavior.

Consider an application with:

* Navigation.
* Search.
* Product list.
* Shopping cart.
* User profile.

If every state value is stored in one large parent component, changes may cause many unrelated descendants to render.

A better architecture separates state according to ownership and usage.

Example:

```text
Application
   |
   +-- Navigation
   |     |
   |     +-- Menu State
   |
   +-- Product Section
   |     |
   |     +-- Search State
   |     +-- Product List
   |
   +-- Shopping Cart
         |
         +-- Cart State
```

Useful practices include:

* Keep local state close to the components that use it.
* Avoid unnecessary global state.
* Split large components into meaningful smaller components.
* Avoid passing unrelated state through large component trees.
* Use context carefully because context updates can affect all consuming components.
* Measure rendering behavior before introducing complex optimizations.

# 🗁 Virtualization

Rendering a very large collection of DOM elements can become expensive.

Virtualization solves this by rendering only the visible portion of a list or table.

Consider a list containing 10,000 records.

Rendering every record creates a large DOM tree.

With virtualization, the application renders only the items currently visible and a small additional buffer.

```text
10,000 Total Records
         |
         v
   Virtualization
         |
         v
Visible Items + Buffer
         |
         v
   Small DOM Tree
```

Popular React virtualization libraries include:

* TanStack Virtual.
* React Virtuoso.

Virtualization is useful for:

* Large tables.
* Search results.
* Activity feeds.
* Product catalogs.
* Log viewers.
* Administrative dashboards.

It is not necessary for every list. For small collections, normal rendering is usually simpler and sufficiently fast.

# 🗁 Measuring Rendering Performance

Rendering optimizations should be based on actual measurements.

**Chrome DevTools Performance**

Useful for identifying:

* Long JavaScript tasks.
* Style recalculation.
* Layout operations.
* Paint activity.
* Dropped frames.
* Expensive event handlers.

A basic workflow:

* Open Chrome DevTools.
* Select the Performance panel.
* Start recording.
* Perform the interaction that feels slow.
* Stop recording.
* Inspect the main-thread activity.
* Identify expensive operations.

**Rendering statistics**

Chrome DevTools can display useful rendering information.

Open the Command Menu and search for rendering-related tools.

The Rendering panel provides options such as:

* Paint flashing.
* Layout shift regions.
* Layer borders.
* Frame rendering statistics.

Paint flashing helps identify areas that repaint during interactions.

**React Developer Tools Profiler**

The React Profiler helps inspect:

* Which components rendered.
* How frequently they rendered.
* How long rendering took.
* Which components contributed to an update.

Use profiling to identify expensive components before introducing memoization.

# 🗁 Common Rendering Performance Mistakes

**Animating layout properties unnecessarily**

Repeatedly changing width, height, margin, or top can trigger layout calculations.

Prefer transform-based animations where appropriate.

**Reading layout after every DOM write**

This can cause forced synchronous layout and layout thrashing.

Group reads and writes.

**Rendering unnecessarily large lists**

Thousands of DOM elements can increase rendering and memory costs.

Consider virtualization for genuinely large collections.

**Overusing React.memo()**

Memoization has its own comparison and maintenance costs.

It is not automatically beneficial for every component.

**Using useMemo() for every calculation**

Caching simple calculations can make code more complicated without producing meaningful performance gains.

**Using will-change everywhere**

Excessive compositing hints can increase resource consumption.

**Ignoring expensive JavaScript**

A rendering problem may actually be caused by long-running JavaScript that blocks the main thread.

Profile the complete interaction instead of focusing only on CSS.

**Optimizing without measurement**

An optimization may have no measurable effect or can make performance worse.

Always compare results.

# 🗁 Best Practices

* Understand the browser rendering pipeline.
* Minimize unnecessary DOM changes.
* Avoid repeated forced synchronous layouts.
* Group layout reads and writes.
* Prefer transform and opacity for suitable animations.
* Keep JavaScript tasks short.
* Use `requestAnimationFrame()` for visual animation updates.
* Keep React state close to the components that need it.
* Use memoization only when it provides measurable value.
* Virtualize genuinely large collections.
* Profile slow interactions with browser and React tools.
* Test on realistic devices and network conditions.
* Respect reduced-motion preferences.
* Validate every optimization with before-and-after measurements.

# 🗁 Practical Exercises

**Exercise: Investigate browser rendering**

Create a page with several elements.

* Change element dimensions using JavaScript.
* Change background colors.
* Animate elements using transforms.
* Record the page using Chrome DevTools Performance.
* Compare layout, paint, and compositing activity.

**Exercise: Identify layout thrashing**

Create a list containing at least 100 elements.

* Implement repeated DOM reads and writes.
* Record the performance trace.
* Separate the reads and writes.
* Compare the resulting layout activity.

**Exercise: Optimize animations**

Create a card animation using `margin-top`.

* Record the animation.
* Replace the layout-affecting property with `transform`.
* Compare the rendering behavior.
* Test with different numbers of animated elements.

**Exercise: Optimize React rendering**

Create a product list containing multiple components.

* Add rendering logs.
* Update unrelated parent state.
* Observe child rendering behavior.
* Introduce `React.memo()` where appropriate.
* Compare behavior using React Profiler.

**Exercise: Implement virtualization**

Create a list containing 10,000 records.

* Render all records normally.
* Measure performance.
* Implement virtualization using TanStack Virtual.
* Compare DOM element counts and scrolling behavior.

**Exercise: Analyze frame performance**

Create an animation using `requestAnimationFrame()`.

* Record the animation.
* Inspect frame activity.
* Introduce an expensive synchronous task.
* Observe dropped frames.
* Remove or reduce the expensive operation.
* Compare results.

# 🗁 Key Takeaways

* Browser rendering involves style calculation, layout, paint, and compositing.
* Layout determines element dimensions and positions.
* Paint draws visual properties.
* Compositing combines layers into the final displayed image.
* Forced synchronous layout can interrupt efficient rendering.
* Layout thrashing occurs when DOM reads and writes repeatedly alternate.
* `requestAnimationFrame()` coordinates visual updates with browser rendering.
* Transform and opacity are often efficient animation properties.
* React rendering and browser DOM rendering are separate processes.
* `React.memo()`, `useMemo()`, and `useCallback()` can help when used appropriately.
* Virtualization reduces the number of rendered elements in large collections.
* Rendering optimization should always be guided by profiling and measurement.
