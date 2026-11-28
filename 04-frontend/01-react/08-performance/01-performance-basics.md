# Performance Basics

React performance is about making applications responsive, efficient, and smooth while maintaining a good user experience.

As an application grows, it may contain:

* Hundreds of components.
* Large collections of data.
* Complex state management.
* Frequent user interactions.
* Expensive calculations.
* Multiple API requests.
* Large JavaScript bundles.
* Complex rendering logic.

Without proper performance management, these factors can make an application slow or difficult to use.

React provides several mechanisms for managing rendering performance, while browser APIs and development tools help identify bottlenecks.

# 🗁 What Is React Performance?

React performance describes how efficiently a React application processes updates and delivers its user interface.

A performant application should:

* Respond quickly to user interactions.
* Avoid unnecessary computation.
* Minimize expensive rendering work.
* Update the UI efficiently.
* Load resources efficiently.
* Maintain smooth animations and scrolling.
* Handle large datasets effectively.

Performance is not simply about reducing the number of component renders.

A component may render frequently without causing a noticeable problem, while another component may render only occasionally but perform an expensive calculation.

The objective is to identify and optimize actual bottlenecks.

# 🗁 Understanding Rendering Performance

React uses a rendering process to calculate the UI whenever relevant application inputs change.

Consider:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Counter</h1>
      <p>{count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

When the state changes:

* React schedules an update.
* The component renders again.
* React reconciles the new result.
* React commits the necessary changes.

This process is generally efficient.

However, problems can occur when rendering involves expensive calculations or causes large parts of an application to execute unnecessarily.

# 🗁 Common React Performance Problems

React applications can experience several types of performance issues.

| Problem | Description |
| --- | --- |
| Unnecessary renders | Components render when their output does not need to change |
| Expensive calculations | Large computations run repeatedly |
| Large component trees | Updates trigger substantial rendering work |
| Large lists | Too many DOM elements are rendered |
| Large bundles | Too much JavaScript must be downloaded and evaluated |
| Unnecessary network requests | Data is requested repeatedly without an appropriate strategy |
| Poor state architecture | Frequently changing state causes unrelated components to update |
| Expensive effects | Effects perform unnecessary work or cause repeated updates |
| Layout and paint costs | Browser rendering work becomes expensive |
| Memory leaks | Unreleased resources accumulate over time |

Each problem requires a different optimization strategy.

# 🗁 Component Rendering

A React component can render again when:

* Its state changes.
* Its parent renders again.
* Its props change.
* A context value it consumes changes.
* An external store subscription notifies it.

Example:

```jsx
import { useState } from "react";

function UserProfile({ user }) {
  console.log("UserProfile rendered");

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}

function App() {
  const [count, setCount] = useState(0);

  const user = {
    name: "John",
    email: "john@example.com",
  };

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <UserProfile user={user} />
    </div>
  );
}
```

Every time `App` renders, it creates a new `user` object.

Consequently, `UserProfile` receives a new object reference.

This matters when using memoization because shallow prop comparisons treat the new object as changed.

It is not necessarily a performance problem in this small example, but it becomes relevant when components perform expensive work.

# 🗁 Understanding Unnecessary Renders

An unnecessary render is a render that does not contribute useful changes to the UI or that performs work which could reasonably be avoided.

Example:

```jsx
import { useState } from "react";

function Child() {
  console.log("Child rendered");

  return <h2>Child Component</h2>;
}

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <Child />
    </div>
  );
}
```

When the parent state changes, the parent renders again.

The child also renders because its parent rendered.

If the child is expensive, avoiding unnecessary child renders may be useful.

However, a render is not automatically a DOM update.

React can render a component and determine that no meaningful DOM changes are necessary.

# 🗁 State Architecture and Performance

State placement strongly influences rendering behavior.

Consider:

```jsx
import { useState } from "react";

function App() {
  const [search, setSearch] = useState("");

  return (
    <div>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
      />

      <Header />
      <Sidebar />
      <Dashboard />
      <Footer />
    </div>
  );
}
```

Every time the search input changes, `App` renders again.

Its child components may also render again.

If the search state is only needed by a small search component, keeping it closer to where it is used may reduce unnecessary work.

Better:

```jsx
import { useState } from "react";

function SearchBox() {
  const [search, setSearch] = useState("");

  return (
    <input
      value={search}
      onChange={(event) => setSearch(event.target.value)}
      placeholder="Search..."
    />
  );
}

function App() {
  return (
    <div>
      <Header />
      <SearchBox />
      <Sidebar />
      <Dashboard />
      <Footer />
    </div>
  );
}
```

Now search updates are managed inside `SearchBox`.

This technique is called state colocation.

It can reduce the number of components affected by frequent state changes.

# 🗁 Avoiding Unnecessary State

Not every value needs to be stored in React state.

Consider:

```jsx
import { useState } from "react";

function ProductList({ products }) {
  const [search, setSearch] = useState("");
  const [filteredProducts, setFilteredProducts] = useState([]);

  function handleSearch(value) {
    setSearch(value);

    setFilteredProducts(
      products.filter((product) =>
        product.name.toLowerCase().includes(value.toLowerCase())
      )
    );
  }

  return (
    <div>
      <input
        value={search}
        onChange={(event) => handleSearch(event.target.value)}
      />

      {filteredProducts.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}
```

Here, `filteredProducts` is derived from `products` and `search`.

Maintaining both values as state creates additional synchronization work.

Better:

```jsx
import { useState } from "react";

function ProductList({ products }) {
  const [search, setSearch] = useState("");

  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
      />

      {filteredProducts.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}
```

This removes unnecessary state synchronization.

For expensive filtering operations, memoization may be considered after measuring the actual cost.

# 🗁 Referential Equality

JavaScript compares objects and arrays by reference, not by their contents.

Example:

```javascript
const first = { name: "John" };
const second = { name: "John" };

console.log(first === second);
```

Output:

```text
false
```

Although the objects contain the same values, they are different objects.

This matters in React because memoization tools often compare dependencies and props using reference equality.

Consider:

```jsx
function App() {
  const settings = {
    theme: "dark",
  };

  return <Dashboard settings={settings} />;
}
```

Every render creates a new object.

Even if the theme remains unchanged, the object reference changes.

This can prevent memoized components from skipping renders.

The solution is not to memoize every object automatically. First determine whether the changing reference creates meaningful performance costs.

# 🗁 Measuring Performance Before Optimization

Performance optimization should be based on evidence.

Avoid changing application architecture simply because a component renders frequently.

A useful process is:

* Identify a performance problem.
* Reproduce the problem.
* Measure the affected operation.
* Find the actual bottleneck.
* Apply an appropriate optimization.
* Measure again.
* Confirm that functionality remains correct.

For example, if a dashboard takes too long to update, investigate whether the cost comes from:

* Component rendering.
* Expensive calculations.
* Network requests.
* DOM updates.
* Browser layout.
* JavaScript execution.

Optimizing the wrong layer may produce little or no improvement.

# 🗁 React Developer Tools

React Developer Tools is a browser extension for inspecting React applications.

It provides two important panels:

**Components**

Allows developers to:

* Inspect the component tree.
* View component props.
* Inspect state and context.
* Observe component hierarchy.
* Debug component behavior.

**Profiler**

Allows developers to:

* Record rendering activity.
* Identify components that rendered.
* Inspect commit durations.
* Compare rendering performance.
* Find expensive component updates.

Profiler data helps determine whether memoization or state restructuring is actually useful.

# 🗁 React Profiler Component

React provides a `Profiler` component that measures rendering performance programmatically.

Example:

```jsx
import { Profiler } from "react";

function onRender(
  id,
  phase,
  actualDuration,
  baseDuration,
  startTime,
  commitTime
) {
  console.log({
    id,
    phase,
    actualDuration,
    baseDuration,
    startTime,
    commitTime,
  });
}

function App() {
  return (
    <Profiler id="Dashboard" onRender={onRender}>
      <Dashboard />
    </Profiler>
  );
}
```

Important callback parameters:

| Parameter | Description |
| --- | --- |
| `id` | Identifier of the profiled tree |
| `phase` | Either `"mount"` or `"update"` |
| `actualDuration` | Time spent rendering the committed update |
| `baseDuration` | Estimated rendering cost without optimizations |
| `startTime` | When React began rendering the update |
| `commitTime` | When React committed the update |

The `Profiler` callback is useful for collecting rendering measurements.

Profiling itself adds overhead, so use it as a diagnostic tool rather than leaving detailed instrumentation everywhere.

# 🗁 React.memo

`React.memo` is a higher-order component that can skip rendering a component when its props have not changed according to its comparison.

Example:

```jsx
import { memo } from "react";

const UserCard = memo(function UserCard({ user }) {
  console.log("UserCard rendered");

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
});

export default UserCard;
```

If the parent renders again but the `user` prop remains referentially equal, React can reuse the previous rendered result.

However, a new object reference can prevent this optimization.

`React.memo` is useful when:

* A component renders frequently.
* Its props often remain unchanged.
* Rendering the component is relatively expensive.
* Profiling shows that skipping renders provides value.

It is not necessary for every component.

# 🗁 useMemo

`useMemo` caches the result of a calculation between renders.

Example:

```jsx
import { useMemo, useState } from "react";

function ProductList({ products }) {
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
      />

      {filteredProducts.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}
```

React recalculates the filtered list when `products` or `search` changes.

Otherwise, it can reuse the cached result.

`useMemo` is useful when a calculation is expensive or when stable references are important for another optimization.

It also adds some complexity and should not be used indiscriminately.

# 🗁 useCallback

`useCallback` caches a function definition between renders.

Example:

```jsx
import { useCallback, useState } from "react";

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Button clicked");
  }, []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <MemoizedChild onClick={handleClick} />
    </div>
  );
}
```

When the parent renders again, `handleClick` retains its reference while its dependencies remain unchanged.

This can help memoized child components avoid unnecessary renders caused by new function references.

Use `useCallback` when stable function identity provides a measurable benefit or is required by another hook's dependency behavior.

# 🗁 Code Splitting

Code splitting divides application JavaScript into smaller bundles.

Instead of downloading every part of an application immediately, users can load some features only when needed.

For example:

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

The dashboard component is loaded through a dynamic import when React needs to render it.

Code splitting is especially useful for:

* Large dashboards.
* Admin panels.
* Settings pages.
* Reporting modules.
* Features that are not immediately required.

It can reduce the amount of JavaScript needed for the initial application load.

# 🗁 Lazy Loading

Lazy loading delays loading resources until they are needed.

React's `lazy()` allows components to be loaded on demand.

Other examples include:

* Loading images when they approach the viewport.
* Loading route-specific components.
* Loading large editor libraries only when required.
* Loading optional application modules.

Example:

```jsx
import { lazy, Suspense, useState } from "react";

const Settings = lazy(() => import("./Settings"));

function App() {
  const [showSettings, setShowSettings] = useState(false);

  return (
    <div>
      <button onClick={() => setShowSettings(true)}>
        Open Settings
      </button>

      {showSettings && (
        <Suspense fallback={<p>Loading settings...</p>}>
          <Settings />
        </Suspense>
      )}
    </div>
  );
}
```

The settings component is loaded when the user opens the feature.

# 🗁 List Virtualization

Rendering thousands of DOM elements can increase memory usage and browser rendering costs.

List virtualization renders only the visible items and a small surrounding buffer.

Example use cases:

* Large tables.
* Product catalogs.
* Chat messages.
* Activity feeds.
* User directories.

Popular libraries include:

* `react-window`.
* `@tanstack/react-virtual`.

Virtualization is particularly useful when a large collection contains many complex elements.

For small collections, ordinary list rendering is usually simpler and sufficient.

# 🗁 Debouncing and Throttling

Debouncing and throttling control how frequently a function executes.

They are useful for high-frequency events such as:

* Search input.
* Window resizing.
* Scroll events.
* Mouse movement.
* API requests triggered by user input.

**Debouncing**

Debouncing delays execution until a period of inactivity has passed.

Example:

```jsx
import { useEffect, useState } from "react";

function SearchBox() {
  const [query, setQuery] = useState("");
  const [debouncedQuery, setDebouncedQuery] = useState("");

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedQuery(query);
    }, 400);

    return () => {
      clearTimeout(timer);
    };
  }, [query]);

  return (
    <div>
      <input
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search..."
      />

      <p>Search value: {debouncedQuery}</p>
    </div>
  );
}
```

The debounced value updates after the user stops typing for approximately 400 milliseconds.

**Throttling**

Throttling limits how frequently a function can execute within a time interval.

For example, a scroll handler might execute at most once every 200 milliseconds.

Debouncing is often useful for search requests, while throttling is useful for frequently occurring events that should continue to produce periodic updates.

# 🗁 Image Optimization

Images can significantly affect application loading performance.

Useful techniques include:

* Using appropriately sized images.
* Compressing images.
* Choosing modern formats such as WebP or AVIF.
* Using responsive image sources.
* Providing image dimensions.
* Lazy-loading images outside the initial viewport.
* Avoiding unnecessarily large image downloads.

Example:

```jsx
function ProductImage({ product }) {
  return (
    <img
      src={product.image}
      alt={product.name}
      width="400"
      height="300"
      loading="lazy"
    />
  );
}
```

Image dimensions help the browser reserve space before the image loads, reducing unexpected layout shifts.

Avoid lazy-loading images that are immediately visible and important to the initial page experience.

# 🗁 Bundle Size Optimization

The JavaScript bundle affects how quickly an application can load and execute.

A large bundle can increase:

* Download time.
* JavaScript parsing time.
* Compilation time.
* Execution time.
* Memory usage.

Useful optimization techniques include:

* Removing unused dependencies.
* Using tree-shakeable packages.
* Applying code splitting.
* Avoiding unnecessarily large libraries.
* Importing only the required functionality.
* Analyzing production bundles.

For example, importing an entire utility library when only one function is required may increase the bundle size depending on the package and build configuration.

Bundle analysis helps identify the largest contributors.

# 🗁 Network Performance

Frontend performance also depends on how efficiently data is requested and delivered.

Common strategies include:

* Caching API responses.
* Avoiding duplicate requests.
* Paginating large datasets.
* Using appropriate loading states.
* Prefetching important resources.
* Cancelling obsolete requests.
* Compressing API responses.
* Reducing unnecessary payload fields.

For example, loading an entire database collection into the browser is usually less efficient than requesting only the records required for the current page.

# 🗁 Browser Rendering Performance

React is only one part of frontend performance.

The browser also performs work to display the interface.

Important browser operations include:

* JavaScript execution.
* Style calculation.
* Layout.
* Painting.
* Compositing.

Frequent DOM measurements combined with DOM mutations can cause layout thrashing.

Example of a potentially expensive pattern:

```javascript
const element = document.querySelector(".box");

for (let index = 0; index < 100; index++) {
  element.style.width = `${index}px`;

  console.log(element.offsetWidth);
}
```

Reading layout information after every style mutation may force the browser to recalculate layout repeatedly.

Batch DOM reads and writes where possible, and avoid unnecessary direct DOM manipulation in React applications.

# 🗁 Core Web Vitals

Core Web Vitals are Google's user experience metrics for measuring important aspects of web performance.

The current core metrics include:

| Metric | Measures | Good threshold |
| --- | --- | --- |
| LCP | Largest Contentful Paint | 2.5 seconds or less |
| INP | Interaction to Next Paint | 200 milliseconds or less |
| CLS | Cumulative Layout Shift | 0.1 or less |

These thresholds are evaluated at the 75th percentile of page visits.

**Largest Contentful Paint (LCP)**

Measures how quickly the largest visible content element is rendered.

It often relates to:

* Hero images.
* Main headings.
* Large content sections.
* Server response time.
* Resource loading.

**Interaction to Next Paint (INP)**

Measures interaction responsiveness across a page's lifetime.

It helps identify delays caused by:

* Expensive JavaScript.
* Long-running event handlers.
* Excessive rendering work.
* Main-thread blocking.

**Cumulative Layout Shift (CLS)**

Measures unexpected visual movement during page loading and interaction.

Common causes include:

* Images without reserved dimensions.
* Dynamically injected content.
* Late-loading advertisements.
* Web font changes.
* Elements inserted above existing content.

Core Web Vitals help evaluate actual user experience rather than only component rendering behavior.

# 🗁 Measuring Performance with Browser Tools

Browser developer tools provide several useful performance diagnostics.

**Performance panel**

Helps inspect:

* JavaScript execution.
* Long tasks.
* Layout calculations.
* Painting operations.
* Main-thread activity.
* Interaction delays.

**Network panel**

Helps inspect:

* Request duration.
* Response size.
* Duplicate requests.
* Caching behavior.
* Resource loading order.
* API response times.

**Memory panel**

Helps investigate:

* JavaScript heap usage.
* Retained objects.
* Detached DOM nodes.
* Potential memory leaks.

**Lighthouse**

Provides automated performance audits and recommendations.

It can help evaluate:

* Loading performance.
* Accessibility.
* Best practices.
* SEO.
* Progressive web application characteristics.

Use both laboratory measurements and real-user monitoring where appropriate.

# 🗁 Performance Optimization Strategy

A practical optimization workflow:

```text
Identify a performance problem
          |
          v
Reproduce the problem
          |
          v
Measure application behavior
          |
          v
Identify the bottleneck
          |
          v
Choose an appropriate optimization
          |
          v
Implement the optimization
          |
          v
Measure again
          |
          v
Verify correctness and improvement
```

For example:

| Bottleneck | Possible optimization |
| --- | --- |
| Expensive component rendering | Component decomposition, `memo` |
| Expensive calculations | `useMemo`, algorithm improvements |
| Unstable callback references | `useCallback` where useful |
| Large initial bundle | Code splitting and lazy loading |
| Large lists | Pagination or virtualization |
| Frequent search requests | Debouncing and caching |
| Excessive state updates | State colocation and batching |
| Large images | Compression and responsive images |
| Layout shifts | Reserve image and content dimensions |
| Repeated API requests | Appropriate caching and request deduplication |

# 🗁 Common Performance Optimization Mistakes

| Mistake | Why it is problematic |
| --- | --- |
| Memoizing every component | Adds complexity without guaranteed improvement |
| Using `useMemo` for trivial calculations | Cache management may cost more than the calculation |
| Using `useCallback` everywhere | Stable references may not provide meaningful value |
| Optimizing without profiling | The actual bottleneck may remain unchanged |
| Rendering everything in a large list | Can increase DOM and browser rendering costs |
| Loading every feature immediately | Increases initial JavaScript payload |
| Storing derived values unnecessarily | Creates synchronization complexity |
| Ignoring image dimensions | Can cause layout shifts |
| Making components unnecessarily complex to avoid renders | Reduces maintainability |
| Ignoring browser performance | React optimization alone cannot solve every issue |

# 🗁 Best Practices

* Measure before optimizing.
* Keep component rendering pure.
* Keep state close to where it is used.
* Avoid unnecessary state.
* Use stable keys for dynamic collections.
* Apply memoization selectively.
* Use code splitting for large features.
* Lazy-load resources when appropriate.
* Virtualize very large lists.
* Debounce or throttle high-frequency operations when needed.
* Optimize images and fonts.
* Cache data appropriately.
* Monitor Core Web Vitals.
* Use browser developer tools and React Developer Tools.
* Verify that every optimization improves real application behavior.

# 🗁 Practice Exercises

**Exercise: Component Rendering Analysis**

Create a dashboard with multiple child components.

Requirements:

* Add state to the parent.
* Log child rendering.
* Observe which components render after state changes.
* Use React Developer Tools Profiler.
* Identify unnecessary rendering work.

**Exercise: State Colocation**

Create an application with:

* Header.
* Sidebar.
* Search box.
* Dashboard.
* Footer.

Requirements:

* Initially keep search state in the parent.
* Observe the rendering behavior.
* Move search state into the search component.
* Compare the results.

**Exercise: Memoization**

Create a parent component and an expensive child component.

Requirements:

* Measure rendering performance.
* Apply `React.memo`.
* Experiment with `useMemo`.
* Experiment with `useCallback`.
* Compare performance before and after optimization.

**Exercise: Large Dataset**

Generate a collection of 10,000 records.

Requirements:

* Render the complete collection.
* Measure scrolling performance.
* Implement pagination.
* Implement virtualization.
* Compare the results.

**Exercise: Search Optimization**

Build a searchable product catalog.

Requirements:

* Implement search.
* Add debouncing.
* Avoid unnecessary API requests.
* Handle loading and error states.
* Compare request counts.

**Exercise: Code Splitting**

Create an application with several large sections.

Requirements:

* Identify components that are not immediately required.
* Implement `React.lazy()`.
* Add `Suspense` fallbacks.
* Inspect production bundle output.
* Compare initial loading behavior.

**Exercise: Core Web Vitals**

Build a simple landing page.

Requirements:

* Measure LCP.
* Measure INP.
* Measure CLS.
* Identify the largest performance problems.
* Optimize images and layout.
* Measure again.

**Exercise: Performance Investigation**

Use browser developer tools on an existing React application.

Requirements:

* Inspect JavaScript execution.
* Identify long tasks.
* Inspect network requests.
* Investigate memory usage.
* Identify at least three optimization opportunities.

# 🗁 Key Takeaways

* React performance is about efficient rendering, computation, loading, and interaction.
* A component rendering again does not necessarily mean the DOM changes.
* State architecture strongly influences rendering behavior.
* State colocation can reduce unnecessary updates.
* Derived values should generally be calculated rather than duplicated in state.
* `React.memo` can skip component renders when props remain unchanged.
* `useMemo` caches calculation results.
* `useCallback` caches function references.
* Code splitting reduces the amount of JavaScript needed initially.
* Lazy loading delays loading until a feature is needed.
* Virtualization improves performance for large collections.
* Debouncing and throttling control high-frequency operations.
* Image and bundle optimization improve loading performance.
* Core Web Vitals measure important aspects of real user experience.
* React Developer Tools and browser developer tools help identify bottlenecks.
* Measure first, optimize the actual problem, and measure again.
