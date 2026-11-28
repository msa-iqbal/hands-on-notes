# Concurrent Rendering in React

Concurrent Rendering is a rendering capability in React that allows React to prepare, pause, resume, and abandon rendering work when necessary.

It helps React keep applications responsive when users interact with interfaces that require expensive rendering operations.

Traditional rendering generally processes an update synchronously once React begins rendering it.

Concurrent rendering gives React more flexibility to prioritize urgent updates over less urgent work.

This is particularly useful for:

* Large and complex component trees.
* Search interfaces with expensive filtering.
* Dynamic dashboards.
* Large lists and data visualizations.
* Navigation between complex application sections.
* Interfaces that combine user input with asynchronous content.
* Applications using Suspense and transitions.

Concurrent rendering is a foundation of modern React's rendering architecture.

# 🗁 Understanding Concurrent Rendering

Consider a search interface containing thousands of records.

When a user types into a search field, the application must:

* Update the input value.
* Filter a large dataset.
* Render matching results.
* Update the interface.

If all these operations are treated as equally urgent, expensive rendering can make the input feel unresponsive.

Concurrent rendering allows React to prioritize the input update while preparing less urgent UI updates.

Conceptually:

```text
User Types
    |
    v
Input Update
    |
    v
Urgent Update
    |
    v
Prepare Search Results
    |
    v
Render Results
```

React can prioritize the urgent interaction and schedule the remaining rendering work appropriately.

# 🗁 Synchronous Rendering vs Concurrent Rendering

**Synchronous rendering**

In traditional synchronous rendering, once React starts a rendering task, it generally continues processing that task until completion.

This can make large rendering operations affect responsiveness.

**Concurrent rendering**

Concurrent rendering allows React to work on rendering without requiring every update to complete in one uninterrupted operation.

React can:

* Pause rendering work.
* Resume rendering work.
* Restart rendering work.
* Abandon outdated rendering work.
* Prioritize more urgent updates.

Comparison:

| Synchronous rendering | Concurrent rendering |
| --- | --- |
| Rendering proceeds without interruption once started | Rendering work can be interrupted |
| Less flexible scheduling | More flexible scheduling |
| Expensive work can delay urgent updates | Urgent updates can receive priority |
| Does not provide concurrent scheduling capabilities | Supports concurrent scheduling capabilities |

Concurrent rendering does not mean that React executes component rendering simultaneously across multiple CPU threads.

React's concurrent rendering is primarily a scheduling and interruption model.

# 🗁 React's Concurrent Rendering Model

React can prepare a new version of the UI before committing it to the DOM.

The rendering process can be interrupted or restarted before the final result becomes visible.

Conceptually:

```text
State Update
     |
     v
Schedule Rendering Work
     |
     v
Render Phase
     |
     +----------------------+
     |                      |
     v                      v
Continue Rendering     Higher Priority Update
     |                      |
     |                      v
     |                 Pause or Restart
     |                      |
     +----------------------+
                |
                v
         Rendering Complete
                |
                v
          Commit to DOM
```

The important distinction is that rendering work can be interrupted, but the commit phase is applied synchronously.

React does not expose a partially committed DOM while it is preparing an update.

# 🗁 Understanding Interruptible Rendering

Interruptible rendering means React does not always need to finish rendering one update before responding to a more urgent update.

For example, imagine an application with:

* A search input.
* A large result list.
* A navigation menu.

When the user types into the search input, React can prioritize the input update.

If a newer update makes previously prepared rendering work obsolete, React may abandon that work and prepare a more recent version.

This prevents unnecessary rendering work from blocking more important interactions.

# 🗁 Concurrent Rendering and Priorities

Not all application updates have the same urgency.

Examples of urgent updates:

* Typing into an input.
* Clicking a button.
* Opening a menu.
* Moving a slider.
* Updating immediate interaction feedback.

Examples of non-urgent updates:

* Rendering a large search result list.
* Switching between complex views.
* Updating expensive visualizations.
* Preparing content that may suspend.

React can schedule updates according to their priority.

Developers can influence update priority through React APIs such as:

* `startTransition()`
* `useTransition()`

These APIs allow developers to mark certain updates as non-urgent.

# 🗁 Understanding startTransition

`startTransition()` marks state updates as transitions.

Transition updates are non-urgent and can be interrupted by more urgent updates.

Example:

```jsx
import {
  startTransition,
  useState,
} from "react";

function Search() {
  const [query, setQuery] = useState("");

  const [resultsQuery, setResultsQuery] = useState("");

  function handleChange(event) {
    const value = event.target.value;

    setQuery(value);

    startTransition(() => {
      setResultsQuery(value);
    });
  }

  return (
    <div>
      <input
        value={query}
        onChange={handleChange}
        placeholder="Search..."
      />

      <SearchResults query={resultsQuery} />
    </div>
  );
}
```

Here:

* `query` updates immediately.
* `resultsQuery` updates inside a transition.
* React can prioritize the input update over the result update.

The transition does not make filtering itself faster.

It helps React schedule the resulting rendering work without treating it as urgent.

# 🗁 Understanding useTransition

`useTransition()` is a Hook that provides transition-related state and functionality.

Syntax:

```jsx
const [isPending, startTransition] = useTransition();
```

It returns:

* `isPending`: Indicates whether the transition is pending.
* `startTransition`: Marks state updates as transitions.

Example:

```jsx
import {
  useState,
  useTransition,
} from "react";

function Tabs() {
  const [tab, setTab] = useState("overview");

  const [isPending, startTransition] = useTransition();

  function selectTab(nextTab) {
    startTransition(() => {
      setTab(nextTab);
    });
  }

  return (
    <div>
      <button onClick={() => selectTab("overview")}>
        Overview
      </button>

      <button onClick={() => selectTab("analytics")}>
        Analytics
      </button>

      {isPending && <p>Loading tab...</p>}

      <TabContent tab={tab} />
    </div>
  );
}
```

The pending state can be used to provide feedback while React processes a transition.

# 🗁 Concurrent Rendering and Suspense

Suspense works closely with concurrent rendering.

When a component suspends, React can delay displaying the new content until the required resource becomes available.

For example:

```jsx
import {
  lazy,
  Suspense,
  useState,
  useTransition,
} from "react";

const Dashboard = lazy(
  () => import("./Dashboard")
);

const Reports = lazy(
  () => import("./Reports")
);

function App() {
  const [page, setPage] = useState("dashboard");

  const [isPending, startTransition] = useTransition();

  function navigate(nextPage) {
    startTransition(() => {
      setPage(nextPage);
    });
  }

  return (
    <div>
      <button onClick={() => navigate("dashboard")}>
        Dashboard
      </button>

      <button onClick={() => navigate("reports")}>
        Reports
      </button>

      {isPending && <p>Preparing page...</p>}

      <Suspense fallback={<p>Loading page...</p>}>
        {page === "dashboard" ? (
          <Dashboard />
        ) : (
          <Reports />
        )}
      </Suspense>
    </div>
  );
}
```

React can preserve already visible content while preparing a transition that suspends, rather than immediately replacing the interface with a fallback in every situation.

This can make navigation feel smoother.

# 🗁 Concurrent Rendering and Automatic Batching

React 18 introduced automatic batching for updates from more sources, including promises, timers, and native event handlers when using the modern root API.

Batching means React can group multiple state updates into fewer rendering operations.

Example:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const [name, setName] = useState("React");

  function handleClick() {
    setCount((current) => current + 1);

    setName("Concurrent React");
  }

  return (
    <button onClick={handleClick}>
      {name}: {count}
    </button>
  );
}
```

React can batch both updates into one render rather than rendering separately for each update.

Automatic batching and concurrent rendering are related parts of modern React, but they are different concepts.

* Batching groups state updates.
* Concurrent rendering provides flexible scheduling and interruptible rendering.

# 🗁 Understanding the Render and Commit Phases

Concurrent rendering builds on React's separation between rendering and committing.

**Render phase**

During the render phase, React:

* Calls component functions.
* Calculates the next UI.
* Processes state updates.
* Determines necessary changes.
* Can pause, resume, or restart rendering work.

**Commit phase**

During the commit phase, React:

* Applies necessary DOM updates.
* Updates references.
* Runs relevant layout effects.
* Completes the committed update.

The render phase must be designed to be pure because React may execute rendering work more than once or abandon it.

Example:

```jsx
function ProductList({ products }) {
  const visibleProducts = products.filter(
    (product) => product.active
  );

  return (
    <ul>
      {visibleProducts.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

This component calculates its output without performing external side effects during rendering.

# 🗁 Why Rendering Must Be Pure

Concurrent rendering makes rendering purity especially important.

React may:

* Render a component multiple times.
* Restart rendering.
* Abandon unfinished rendering work.
* Render before committing changes.

Side effects during rendering can therefore produce unexpected behavior.

Avoid:

```jsx
let total = 0;

function ProductList({ products }) {
  total += products.length;

  return <p>{total}</p>;
}
```

The external variable is modified during rendering.

Repeated or abandoned renders can make the result incorrect.

Prefer:

```jsx
function ProductList({ products }) {
  const total = products.length;

  return <p>{total}</p>;
}
```

Use effects or event handlers for operations that must interact with external systems.

# 🗁 Concurrent Rendering Is Not Multithreading

The term concurrent can be misleading.

React concurrent rendering does not mean components execute simultaneously on multiple JavaScript threads.

In a typical browser environment, JavaScript execution runs on the main thread.

React's concurrent architecture allows rendering work to be scheduled and interrupted so that more urgent work can receive priority.

The browser still needs to execute JavaScript tasks and update the DOM.

Comparison:

| Concurrent rendering | Multithreading |
| --- | --- |
| Scheduling and interruptible rendering | Multiple execution threads |
| Can pause and restart rendering work | Threads execute independently |
| Does not require parallel component execution | Supports parallel execution |
| Managed by React's scheduler | Managed by threading APIs and runtime |

React can improve responsiveness without requiring developers to manually create worker threads.

# 🗁 Understanding React 18 and createRoot

React 18 introduced the modern root API through `createRoot()`.

Example:

```jsx
import {
  createRoot,
} from "react-dom/client";

import App from "./App";

const container = document.getElementById("root");

const root = createRoot(container);

root.render(<App />);
```

The modern root enables React's newer rendering behavior and automatic batching.

The older API:

```jsx
ReactDOM.render(<App />, container);
```

uses the legacy root behavior in React 18 and does not enable the full modern concurrent capabilities.

# 🗁 Concurrent Rendering and Strict Mode

React Strict Mode helps identify problems that may become more visible with concurrent rendering.

In development, Strict Mode can intentionally:

* Render components an additional time.
* Re-run certain effects.
* Re-run ref callbacks.
* Check for unsafe lifecycle behavior.

Example:

```jsx
import {
  StrictMode,
} from "react";

import {
  createRoot,
} from "react-dom/client";

import App from "./App";

createRoot(
  document.getElementById("root")
).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

Strict Mode does not enable concurrent rendering by itself.

It helps developers identify code that is unsafe or incorrectly implemented.

# 🗁 Concurrent Rendering and Performance

Concurrent rendering can improve perceived responsiveness by allowing React to prioritize important interactions.

However, it does not automatically make expensive computations faster.

For example:

```jsx
const results = largeArray.filter((item) =>
  item.name.includes(query)
);
```

If this filtering operation is computationally expensive, it still consumes JavaScript execution time.

Concurrent rendering primarily helps React schedule rendering work.

For expensive computations, consider:

* Better algorithms.
* Memoization.
* Web Workers.
* Virtualized lists.
* Pagination.
* Data indexing.
* Reducing unnecessary calculations.

Concurrent rendering and algorithmic optimization solve different performance problems.

# 🗁 When to Use Transitions

Transitions are useful when an update changes a substantial part of the interface but should not interrupt immediate user interaction.

Good examples include:

* Switching between complex tabs.
* Updating large search results.
* Navigating between data-heavy views.
* Updating expensive visualizations.
* Rendering filtered lists.

Avoid using transitions for controlled text input updates.

A controlled input must update immediately to keep its value synchronized with user interaction.

Example:

```jsx
function Search({ items }) {
  const [query, setQuery] = useState("");

  const [filter, setFilter] = useState("");

  function handleChange(event) {
    const value = event.target.value;

    setQuery(value);

    startTransition(() => {
      setFilter(value);
    });
  }

  return (
    <>
      <input
        value={query}
        onChange={handleChange}
      />

      <FilteredResults
        items={items}
        filter={filter}
      />
    </>
  );
}
```

Here the input state is urgent, while the result-filtering state is non-urgent.

# 🗁 Common Concurrent Rendering Mistakes

**Assuming concurrent rendering means multithreading**

React's concurrent rendering is a scheduling model, not automatic parallel JavaScript execution.

**Performing side effects during rendering**

Rendering must remain pure because React can repeat or abandon rendering work.

**Using transitions for controlled input state**

Controlled inputs should update immediately. Transition the expensive dependent UI instead.

**Expecting transitions to make calculations faster**

Transitions change update priority, not the computational complexity of an operation.

**Treating Suspense and transitions as identical**

Suspense coordinates suspended content and fallback UI. Transitions control the priority of updates.

**Assuming every update should be a transition**

Urgent interactions should remain urgent.

**Ignoring expensive synchronous calculations**

Long-running JavaScript computations can still block the main thread.

# 🗁 Concurrent Rendering Best Practices

* Keep component rendering pure.
* Use transitions for non-urgent state updates.
* Keep controlled input updates urgent.
* Combine Suspense with transitions where appropriate.
* Avoid unnecessary state updates.
* Optimize expensive calculations separately.
* Use React Profiler to investigate rendering costs.
* Use virtualization for large lists.
* Keep side effects inside appropriate effects and event handlers.
* Test application behavior under realistic interaction patterns.
* Use Strict Mode during development to identify unsafe patterns.

# 🗁 Practical Exercises

**Exercise: Explore Transition Updates**

Build a component with two state variables.

* One controls an input.
* Another controls a large result list.
* Update the input immediately.
* Update the result list inside `startTransition()`.
* Observe the interaction behavior.

**Exercise: Build a Tab Interface**

Create a dashboard with multiple expensive tabs.

* Implement tab navigation.
* Use `useTransition()`.
* Display a pending indicator.
* Keep existing content visible while preparing the next view when possible.

**Exercise: Combine Suspense and Transitions**

* Create two lazy-loaded components.
* Add a Suspense Boundary.
* Implement navigation with `startTransition()`.
* Observe loading and transition behavior.

**Exercise: Investigate Rendering Purity**

* Create a component that modifies an external variable during rendering.
* Trigger multiple state updates.
* Observe unexpected results.
* Refactor the component to use pure calculations.

**Exercise: Optimize a Large List**

Create a list containing thousands of records.

* Implement search.
* Separate urgent input state from non-urgent result state.
* Use transitions.
* Compare the interaction experience.
* Experiment with list virtualization.

**Exercise: Explore React Profiler**

* Build a component tree with several child components.
* Trigger state updates.
* Record rendering activity.
* Identify unnecessary renders.
* Apply appropriate optimizations.

# 🗁 Key Takeaways

* Concurrent rendering allows React to schedule, pause, resume, and abandon rendering work.
* It helps React prioritize urgent interactions.
* Concurrent rendering does not mean parallel execution across multiple JavaScript threads.
* React separates rendering work from the commit phase.
* The render phase must remain pure.
* `startTransition()` marks updates as non-urgent.
* `useTransition()` exposes transition pending state.
* Suspense coordinates loading and suspended rendering.
* Automatic batching groups multiple state updates.
* React 18's `createRoot()` enables the modern rendering behavior.
* Concurrent rendering improves scheduling and responsiveness, not necessarily raw computation speed.

Concurrent Rendering is a major part of modern React architecture. Understanding it helps developers build interfaces that remain responsive while handling complex rendering operations and asynchronous user experiences.
