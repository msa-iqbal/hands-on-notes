# Interaction to Next Paint (INP)

**Interaction to Next Paint (INP)** is a Core Web Vital that measures a web page's responsiveness to user interactions.

It evaluates how quickly the browser presents the next visual update after a user interacts with the page.

Common interactions include:

* Clicking a button.
* Selecting a navigation item.
* Opening a dropdown menu.
* Typing into an input field.
* Selecting a checkbox.
* Interacting with a dialog.
* Using other supported pointer, keyboard, or touch interactions.

INP helps determine whether a page responds quickly and consistently throughout a user's visit.

For example, when a user clicks a button to open a menu, the browser should display the menu without noticeable delay.

A page may load quickly but still feel slow if its JavaScript execution blocks user interactions.

# 🗁 INP Performance Thresholds

INP is evaluated at the 75th percentile (P75) of real user visits.

| Rating | INP |
| --- | --- |
| Good | ≤ 200 ms |
| Needs Improvement | > 200 and ≤ 500 ms |
| Poor | > 500 ms |

Lower INP values indicate better responsiveness.

Measurements should be evaluated separately for mobile and desktop experiences when sufficient field data is available.

# 🗁 Understanding an Interaction

An interaction is a user action that causes the browser to process an event and potentially update the interface.

An interaction can contain multiple event callbacks.

For example, clicking a button may trigger:

* `pointerdown`
* `pointerup`
* `click`

These events can execute JavaScript, update application state, modify the DOM, and cause the browser to render a new frame.

INP measures the time from the beginning of the interaction until the next frame is presented.

# 🗁 The Three Phases of INP

An interaction's latency can be divided into three phases.

| Phase | Description |
| --- | --- |
| Input Delay | Time between the user interaction and the start of its event callbacks |
| Processing Duration | Time required to execute the event callbacks |
| Presentation Delay | Time between callback completion and the next visual update |

The relationship is:

```text
User Interaction
       |
       v
   Input Delay
       |
       v
Processing Duration
       |
       v
Presentation Delay
       |
       v
   Next Paint
```

The total interaction latency is:

```text
INP = Input Delay
    + Processing Duration
    + Presentation Delay
```

Understanding these phases helps identify the actual source of responsiveness problems.

# 🗁 Input Delay

Input Delay measures how long the browser waits before it can begin processing the event callbacks associated with an interaction.

The most common cause is a busy main thread.

For example, a user clicks a button while the browser is executing a large JavaScript task.

The browser cannot immediately process the click because JavaScript execution is occupying the main thread.

Common causes:

* Long-running JavaScript tasks.
* Expensive synchronous computations.
* Large JavaScript bundles.
* Heavy third-party scripts.
* Excessive event handlers.
* Expensive initialization logic.
* Large amounts of work during page loading.

Optimization strategies:

* Reduce long-running JavaScript tasks.
* Break large computations into smaller tasks.
* Defer non-critical JavaScript.
* Remove unnecessary third-party scripts.
* Avoid expensive synchronous operations.
* Move suitable computations into Web Workers.
* Keep initialization work lightweight.

# 🗁 Processing Duration

Processing Duration measures how long the event callbacks take to execute.

A single interaction may trigger multiple event listeners.

For example:

```javascript
const button = document.querySelector("#save-button");

button.addEventListener("click", () => {
  validateForm();
  saveData();
  updateInterface();
});
```

If these operations are expensive, the browser may take a long time to finish processing the interaction.

Common causes:

* Complex calculations.
* Large DOM updates.
* Expensive state updates.
* Repeated layout measurements.
* Inefficient event handlers.
* Synchronous data processing.
* Excessive application logic.

Optimization strategies:

* Simplify event handlers.
* Avoid unnecessary calculations.
* Reduce the number of DOM operations.
* Avoid repeated DOM queries when unnecessary.
* Batch related updates.
* Use efficient data structures and algorithms.
* Move CPU-intensive work to Web Workers when appropriate.

# 🗁 Presentation Delay

Presentation Delay measures how long the browser takes to present the next visual update after the interaction's event callbacks finish.

Even when JavaScript finishes quickly, the browser may still need time to process rendering work.

Common causes:

* Expensive style recalculation.
* Large layout operations.
* Complex paint operations.
* Excessive DOM elements.
* Large visual updates.
* CSS effects that require expensive rendering.
* Framework rendering overhead.

Optimization strategies:

* Reduce unnecessary DOM updates.
* Minimize layout thrashing.
* Avoid unnecessarily complex visual effects.
* Prefer efficient CSS properties for animations.
* Reduce excessive DOM complexity.
* Avoid repeatedly measuring and modifying layout in the same task.
* Keep visual updates focused on the elements that actually changed.

# 🗁 Understanding Long Tasks

A **long task** is a task that occupies the main thread for more than 50 milliseconds.

Long tasks can delay user interactions because the browser generally cannot process input callbacks while a JavaScript task is running.

Example:

```javascript
function expensiveCalculation() {
  let total = 0;

  for (let i = 0; i < 100000000; i++) {
    total += i;
  }

  return total;
}

document.querySelector("#calculate").addEventListener("click", () => {
  const result = expensiveCalculation();

  console.log(result);
});
```

The calculation may block the main thread, delaying other interactions and visual updates.

A long task is not automatically equivalent to poor INP, but it can contribute significantly to interaction latency.

# 🗁 Breaking Up Long Tasks

Instead of executing a large amount of work in one task, divide it into smaller tasks.

Example using `setTimeout`:

```javascript
function processItems(items) {
  let index = 0;

  function processChunk() {
    const end = Math.min(index + 100, items.length);

    while (index < end) {
      processItem(items[index]);
      index++;
    }

    if (index < items.length) {
      setTimeout(processChunk, 0);
    }
  }

  processChunk();
}
```

This approach gives the browser opportunities to process other work between chunks.

However, `setTimeout` does not guarantee immediate execution or a specific scheduling priority.

For more advanced scheduling, consider `scheduler.yield()` where supported, with an appropriate fallback strategy.

Example:

```javascript
async function processItems(items) {
  for (let i = 0; i < items.length; i++) {
    processItem(items[i]);

    if (i % 100 === 0) {
      if ("scheduler" in window && "yield" in scheduler) {
        await scheduler.yield();
      } else {
        await new Promise((resolve) => setTimeout(resolve, 0));
      }
    }
  }
}
```

The goal is to prevent one large task from monopolizing the main thread.

# 🗁 Using Web Workers

Web Workers allow suitable JavaScript computations to run outside the main thread.

This can improve responsiveness when an application performs expensive calculations.

Main JavaScript:

```javascript
const worker = new Worker("/workers/calculation.js");

worker.postMessage({
  numbers: [10, 20, 30, 40]
});

worker.addEventListener("message", (event) => {
  console.log("Result:", event.data);
});
```

Worker file:

```javascript
self.addEventListener("message", (event) => {
  const numbers = event.data.numbers;

  const total = numbers.reduce((sum, number) => {
    return sum + number;
  }, 0);

  self.postMessage(total);
});
```

Web Workers are useful for:

* Data processing.
* Complex calculations.
* Parsing large datasets.
* Image processing.
* Background computation.

Workers cannot directly manipulate the DOM. Their communication with the main thread generally happens through messages.

# 🗁 Debouncing and Throttling

Frequent event callbacks can create unnecessary work.

Debouncing and throttling help control how often a function executes.

**Debouncing**

Debouncing delays execution until a specified period has passed without another event.

Useful for:

* Search inputs.
* Autocomplete.
* Form validation.
* Window resizing.

Example:

```javascript
function debounce(callback, delay) {
  let timeout;

  return (...args) => {
    clearTimeout(timeout);

    timeout = setTimeout(() => {
      callback(...args);
    }, delay);
  };
}

const searchInput = document.querySelector("#search");

searchInput.addEventListener(
  "input",
  debounce((event) => {
    console.log("Search:", event.target.value);
  }, 300)
);
```

**Throttling**

Throttling limits how frequently a function executes.

Useful for:

* Scroll events.
* Pointer movement.
* Repeated resize events.
* Continuous position tracking.

Example:

```javascript
function throttle(callback, delay) {
  let lastExecution = 0;

  return (...args) => {
    const now = Date.now();

    if (now - lastExecution >= delay) {
      lastExecution = now;
      callback(...args);
    }
  };
}

window.addEventListener(
  "scroll",
  throttle(() => {
    console.log("Scroll position:", window.scrollY);
  }, 100)
);
```

These techniques reduce unnecessary processing, but they should not be applied indiscriminately to interactions where immediate feedback is important.

# 🗁 Optimize DOM Operations

Large or inefficient DOM updates can increase interaction processing and presentation delay.

Avoid repeatedly modifying the DOM inside expensive loops.

Less efficient:

```javascript
const list = document.querySelector("#list");

items.forEach((item) => {
  const li = document.createElement("li");

  li.textContent = item;

  list.appendChild(li);
});
```

For larger collections, build the elements in a detached fragment and append them together:

```javascript
const list = document.querySelector("#list");
const fragment = document.createDocumentFragment();

items.forEach((item) => {
  const li = document.createElement("li");

  li.textContent = item;

  fragment.appendChild(li);
});

list.appendChild(fragment);
```

Other optimization techniques:

* Update only the elements that need changes.
* Avoid unnecessary DOM reconstruction.
* Use event delegation for repeated elements where appropriate.
* Avoid expensive selectors inside frequently executed callbacks.
* Avoid unnecessary layout measurements.
* Keep component updates small and focused.

# 🗁 Avoid Layout Thrashing

Layout thrashing happens when JavaScript repeatedly alternates between changing layout-related properties and reading layout measurements.

This can force the browser to perform repeated synchronous layout calculations.

Less efficient:

```javascript
const boxes = document.querySelectorAll(".box");

boxes.forEach((box) => {
  const height = box.offsetHeight;

  box.style.height = `${height + 10}px`;
});
```

A better approach is to separate layout reads from writes:

```javascript
const boxes = document.querySelectorAll(".box");

const heights = Array.from(boxes, (box) => {
  return box.offsetHeight;
});

boxes.forEach((box, index) => {
  box.style.height = `${heights[index] + 10}px`;
});
```

This reduces repeated read-write alternation.

# 🗁 Improve Visual Feedback

A responsive interface should provide immediate visual feedback when users interact with it.

For example, a save button can immediately display a pending state while the actual operation continues.

```javascript
const saveButton = document.querySelector("#save");

saveButton.addEventListener("click", async () => {
  saveButton.disabled = true;
  saveButton.textContent = "Saving...";

  try {
    await saveData();

    saveButton.textContent = "Saved";
  } catch (error) {
    saveButton.textContent = "Try Again";

    console.error(error);
  } finally {
    saveButton.disabled = false;
  }
});
```

Useful feedback patterns include:

* Loading indicators.
* Button state changes.
* Progress indicators.
* Immediate menu and dialog rendering.
* Optimistic UI updates where appropriate.
* Clear success and error states.

Visual feedback improves perceived responsiveness, but it does not replace optimizing actual interaction latency.

# 🗁 JavaScript Frameworks and INP

Framework-based applications can experience poor INP when interactions trigger excessive rendering or expensive state updates.

Common problems:

* Re-rendering large component trees.
* Expensive computations during rendering.
* Unnecessary state updates.
* Large synchronous event handlers.
* Excessive effects triggered by state changes.
* Expensive reconciliation and DOM updates.

Optimization strategies:

* Keep component state as local as practical.
* Avoid unnecessary re-renders.
* Memoize expensive calculations when appropriate.
* Use framework scheduling and transition features where suitable.
* Virtualize very large lists.
* Avoid expensive synchronous rendering.
* Split large bundles and defer non-critical code.
* Profile before adding memoization.

For example, React provides `useTransition` to mark certain state updates as non-urgent.

```jsx
import { useState, useTransition } from "react";

function SearchResults({ items }) {
  const [query, setQuery] = useState("");
  const [filteredItems, setFilteredItems] = useState(items);

  const [isPending, startTransition] = useTransition();

  function handleChange(event) {
    const value = event.target.value;

    setQuery(value);

    startTransition(() => {
      setFilteredItems(
        items.filter((item) => {
          return item.name.includes(value);
        })
      );
    });
  }

  return (
    <section>
      <input value={query} onChange={handleChange} />

      {isPending && <p>Updating results...</p>}

      <ul>
        {filteredItems.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

Transitions help React schedule non-urgent updates. They do not make expensive calculations intrinsically faster, and expensive synchronous work can still block the main thread.

# 🗁 Measuring INP with Field Data

Field data measures actual user interactions across real browsing sessions.

Useful sources include:

* Chrome User Experience Report (CrUX).
* PageSpeed Insights.
* Real User Monitoring (RUM).
* The `web-vitals` JavaScript library.

Field measurements help identify problems that may not appear during a single controlled test.

For example, a page may perform well on a powerful desktop but respond slowly on a lower-powered mobile device.

# 🗁 Measuring INP with the Web Vitals Library

The `web-vitals` library provides an implementation for collecting INP measurements.

Install:

```bash
npm install web-vitals
```

Example:

```javascript
import { onINP } from "web-vitals";

onINP((metric) => {
  console.log({
    name: metric.name,
    value: metric.value,
    rating: metric.rating,
    id: metric.id
  });
});
```

The callback provides information about the INP metric.

For production monitoring, send these measurements to an analytics or monitoring endpoint together with useful context, such as the page URL and device information.

Avoid collecting unnecessary personal information.

# 🗁 Measuring Long Tasks

The PerformanceObserver API can observe long tasks in supported browsers.

Example:

```javascript
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log("Long task duration:", entry.duration);
    console.log("Start time:", entry.startTime);
  }
});

observer.observe({
  type: "longtask",
  buffered: true
});
```

This helps identify tasks that occupy the main thread for more than 50 milliseconds.

Long-task observations are useful diagnostics, but they do not directly measure INP.

# 🗁 Debugging INP with Chrome DevTools

Chrome DevTools provides tools for identifying slow interactions.

Useful workflow:

* Open the page in Chrome.
* Open DevTools.
* Navigate to the Performance panel.
* Start recording.
* Interact with the page.
* Stop recording.
* Inspect the interaction track.
* Examine the main-thread activity.
* Identify long-running event callbacks.
* Inspect style recalculation, layout, and paint operations.

Look for:

* Long tasks before event processing.
* Expensive event handlers.
* Excessive JavaScript execution.
* Repeated style recalculation.
* Forced synchronous layout.
* Large rendering updates.
* Expensive third-party code.

The Performance panel's interaction details can help identify where time is spent across the interaction phases.

# 🗁 INP vs FID

INP replaced First Input Delay (FID) as a Core Web Vital on March 12, 2024.

Both metrics relate to responsiveness, but they measure different things.

| Feature | FID | INP |
| --- | --- | --- |
| Full Name | First Input Delay | Interaction to Next Paint |
| Measures | Delay before the first input event callback begins | Full interaction latency until the next paint |
| Interactions | First qualifying input only | Interactions throughout the page visit |
| Processing Duration | Not included | Included |
| Presentation Delay | Not included | Included |
| Status | Retired Core Web Vital | Current Core Web Vital |

FID measured only the input delay of the first qualifying interaction.

INP provides a broader view of responsiveness throughout the page lifecycle.

# 🗁 INP vs TBT

Total Blocking Time (TBT) is a laboratory metric commonly used by Lighthouse to diagnose main-thread blocking.

INP is a field Core Web Vital that measures actual user interaction responsiveness.

| Feature | INP | TBT |
| --- | --- | --- |
| Measurement | Real-user interaction responsiveness | Main-thread blocking during a lab test |
| Environment | Field data | Lab data |
| Focus | User interactions and next paint | Long tasks between FCP and TTI |
| Purpose | Evaluate responsiveness | Diagnose potential responsiveness problems |

TBT can help identify JavaScript blocking that may contribute to poor INP.

However, TBT and INP are different metrics and should not be treated as interchangeable.

# 🗁 Practical INP Optimization Workflow

Use the following workflow:

* Measure INP using field data.
* Identify the pages and interactions with poor responsiveness.
* Reproduce problematic interactions.
* Record a performance trace in Chrome DevTools.
* Determine whether input delay, processing duration, or presentation delay is the main problem.
* Reduce long-running JavaScript tasks.
* Optimize event handlers and application logic.
* Move suitable computations to Web Workers.
* Reduce unnecessary DOM and framework rendering work.
* Optimize layout, style recalculation, and painting.
* Validate improvements using real-user measurements.

# 🗁 Common INP Optimization Mistakes

* Optimizing only the initial page load.
* Ignoring interactions after the first click.
* Running expensive computations inside event handlers.
* Performing unnecessary DOM updates.
* Creating long-running synchronous tasks.
* Using debounce or throttle where immediate feedback is required.
* Assuming Web Workers can directly manipulate the DOM.
* Adding memoization without profiling.
* Treating TBT as equivalent to INP.
* Assuming visual loading indicators automatically improve measured INP.
* Testing only on powerful desktop hardware.

# 🗁 INP Optimization Checklist

* [ ] Keep INP within 200 milliseconds at P75.
* [ ] Identify interactions with poor responsiveness.
* [ ] Reduce main-thread blocking.
* [ ] Break up long-running tasks.
* [ ] Simplify event handlers.
* [ ] Optimize expensive computations.
* [ ] Use Web Workers for suitable background work.
* [ ] Reduce unnecessary DOM updates.
* [ ] Avoid layout thrashing.
* [ ] Optimize framework rendering.
* [ ] Remove unnecessary third-party JavaScript.
* [ ] Provide immediate visual feedback.
* [ ] Test on realistic mobile devices.
* [ ] Monitor real-user INP after deployment.

# 🗁 Summary

Interaction to Next Paint measures how quickly a page responds visually to user interactions.

Its latency consists of three phases:

* **Input Delay:** Time before event callbacks begin.
* **Processing Duration:** Time required to execute event callbacks.
* **Presentation Delay:** Time required to render the next visual update.

Effective INP optimization requires keeping the main thread responsive, minimizing unnecessary JavaScript execution, optimizing DOM updates, and reducing rendering work.
