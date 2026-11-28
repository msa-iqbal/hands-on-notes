# Rendering Optimization in React

Rendering optimization is the process of improving how React components render and update when application data changes.

React applications frequently re-render components in response to state updates, prop changes, and context updates. Although React is designed to make rendering efficient, unnecessary rendering work can affect application performance as an application grows.

Rendering optimization helps reduce unnecessary calculations, component executions, DOM updates, and expensive operations.

The goal is not to prevent every render. It is to ensure that React performs only the work necessary to keep the interface synchronized with application state.

# 🗁 What Is Rendering Optimization?

Rendering optimization means improving the efficiency of React's rendering process.

Consider this component:

```jsx
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  console.log("App rendered");

  return (
    <div>
      <h1>Counter Application</h1>

      <p>Count: {count}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase
      </button>

      <UserProfile />
    </div>
  );
}

function UserProfile() {
  console.log("UserProfile rendered");

  return <h2>Welcome, Developer</h2>;
}
```

Whenever `count` changes:

* `App` renders again.
* `UserProfile` is also called again.
* React calculates the updated element tree.
* React determines which DOM changes are necessary.

The `UserProfile` component does not depend on `count`, but it still renders because its parent renders.

For a small application, this is usually harmless. In a large application, repeated rendering of expensive components can become a performance problem.

# 🗁 Understanding React Rendering

React rendering generally involves two major phases:

**Render phase**

React calls component functions and calculates the next UI representation.

During this phase, React determines what the interface should look like.

**Commit phase**

React applies the necessary changes to the DOM.

For example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return <h1>{count}</h1>;
}
```

When `count` changes:

* React renders the component.
* React compares the resulting UI with the previous result.
* React commits the required DOM update.

A component rendering does not necessarily mean that React changes the actual DOM.

This distinction is important when analyzing performance.

# 🗁 Common Causes of Re-rendering

React components can render again for several reasons.

**State updates**

When a component's state changes, React schedules an update.

```jsx
const [count, setCount] = useState(0);

setCount(10);
```

**Parent component renders**

When a parent renders, its child components normally render again unless an applicable optimization allows React to skip them.

**Props change**

When a component receives new props, React may render it again.

```jsx
<UserProfile name={userName} />
```

**Context changes**

Components consuming a context can render when the provider supplies a different context value.

**External store updates**

Components subscribing to external stores through supported subscription mechanisms can render when their subscribed data changes.

Understanding these causes helps identify where optimization is useful.

# 🗁 React.memo

`React.memo` is a higher-order component that allows React to skip rendering a component when its props have not changed according to its comparison behavior.

Example without memoization:

```jsx
import { useState } from "react";

function UserProfile({ name }) {
  console.log("UserProfile rendered");

  return <h2>{name}</h2>;
}

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase
      </button>

      <UserProfile name="Alex" />
    </div>
  );
}
```

The child renders whenever the parent renders.

Now use `React.memo`:

```jsx
import { memo, useState } from "react";

const UserProfile = memo(function UserProfile({ name }) {
  console.log("UserProfile rendered");

  return <h2>{name}</h2>;
});

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase
      </button>

      <UserProfile name="Alex" />
    </div>
  );
}
```

Now React can skip rendering `UserProfile` when its props remain unchanged.

By default, React compares each prop using `Object.is`.

Important points:

* `React.memo` is a performance optimization.
* It does not prevent rendering when the component's own state changes.
* It does not prevent rendering when consumed context changes.
* A changed prop can cause the component to render again.
* React may still render a memoized component in certain situations.

# 🗁 useMemo for Expensive Calculations

Expensive calculations inside component bodies run again whenever the component renders.

Example:

```jsx
function ProductList({ products }) {
  const filteredProducts = products.filter((product) => {
    return product.price > 100;
  });

  return (
    <ul>
      {filteredProducts.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

If `products` contains thousands of records, repeated filtering may become expensive.

Use `useMemo` to cache the calculation:

```jsx
import { useMemo } from "react";

function ProductList({ products }) {
  const filteredProducts = useMemo(() => {
    return products.filter((product) => product.price > 100);
  }, [products]);

  return (
    <ul>
      {filteredProducts.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

React recalculates the filtered result when the `products` dependency changes.

For inexpensive calculations, direct computation is usually simpler.

# 🗁 useCallback for Stable Function References

Functions declared inside components are recreated during rendering.

When passed to memoized child components, these new references can prevent the child from skipping a render.

Example:

```jsx
import { memo, useState } from "react";

const SaveButton = memo(function SaveButton({ onSave }) {
  console.log("SaveButton rendered");

  return <button onClick={onSave}>Save</button>;
});

function Editor() {
  const [count, setCount] = useState(0);

  const handleSave = () => {
    console.log("Saving...");
  };

  return (
    <div>
      <button onClick={() => setCount((value) => value + 1)}>
        Count: {count}
      </button>

      <SaveButton onSave={handleSave} />
    </div>
  );
}
```

The `handleSave` reference changes on every render.

Use `useCallback` when stable function identity provides a meaningful optimization:

```jsx
import { memo, useCallback, useState } from "react";

const SaveButton = memo(function SaveButton({ onSave }) {
  console.log("SaveButton rendered");

  return <button onClick={onSave}>Save</button>;
});

function Editor() {
  const [count, setCount] = useState(0);

  const handleSave = useCallback(() => {
    console.log("Saving...");
  }, []);

  return (
    <div>
      <button onClick={() => setCount((value) => value + 1)}>
        Count: {count}
      </button>

      <SaveButton onSave={handleSave} />
    </div>
  );
}
```

Now the callback reference remains stable between renders while its dependencies remain unchanged.

# 🗁 Avoiding Unnecessary State

Redundant state can introduce additional renders and synchronization problems.

Consider:

```jsx
import { useEffect, useState } from "react";

function Product({ price, quantity }) {
  const [total, setTotal] = useState(0);

  useEffect(() => {
    setTotal(price * quantity);
  }, [price, quantity]);

  return <p>Total: {total}</p>;
}
```

The total is derived directly from existing props.

This implementation requires an Effect and another state update.

A better approach:

```jsx
function Product({ price, quantity }) {
  const total = price * quantity;

  return <p>Total: {total}</p>;
}
```

Use state for information that genuinely changes independently. Calculate derived values directly unless their computation is expensive enough to justify memoization.

# 🗁 State Colocation

State colocation means keeping state as close as possible to the components that actually need it.

Consider an application where a search input is managed at the top level:

```jsx
function App() {
  const [search, setSearch] = useState("");

  return (
    <div>
      <Header />
      <Sidebar />
      <SearchPanel search={search} setSearch={setSearch} />
      <Footer />
    </div>
  );
}
```

Every update to `search` causes `App` to render, which can also cause its children to render.

If the search state is only needed by `SearchPanel`, move it there:

```jsx
function SearchPanel() {
  const [search, setSearch] = useState("");

  return (
    <section>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
        placeholder="Search..."
      />

      <p>Searching for: {search}</p>
    </section>
  );
}
```

Now search updates do not require the parent to render.

State colocation can reduce unnecessary rendering without introducing additional memoization.

# 🗁 Component Composition

Component composition is another effective way to reduce unnecessary rendering.

Instead of making a large parent responsible for every part of an interface, split the application into smaller components.

Example:

```jsx
function App() {
  return (
    <div>
      <Header />
      <MainContent />
      <Footer />
    </div>
  );
}
```

A stateful component can also accept stable children from its parent:

```jsx
import { useState } from "react";

function ModalContainer({ children }) {
  const [open, setOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setOpen(true)}>
        Open Modal
      </button>

      {open && (
        <div>
          {children}

          <button onClick={() => setOpen(false)}>
            Close
          </button>
        </div>
      )}
    </div>
  );
}

function App() {
  return (
    <ModalContainer>
      <ExpensiveContent />
    </ModalContainer>
  );
}
```

When `ModalContainer` updates its own state, the `children` prop can remain the same reference because it was created by the parent.

This composition pattern can avoid unnecessary execution of expensive child components.

# 🗁 Context Optimization

Context allows components to share data without manually passing props through every intermediate component.

However, when a provider value changes, components consuming that context may render again.

Consider:

```jsx
import { createContext, useState } from "react";

const UserContext = createContext(null);

function App() {
  const [user, setUser] = useState({
    name: "Alex",
    role: "Developer",
  });

  return (
    <UserContext.Provider value={{ user, setUser }}>
      <Dashboard />
    </UserContext.Provider>
  );
}
```

The provider creates a new object whenever `App` renders.

A memoized provider value can preserve its reference when its dependencies remain unchanged:

```jsx
import { createContext, useMemo, useState } from "react";

const UserContext = createContext(null);

function App() {
  const [user, setUser] = useState({
    name: "Alex",
    role: "Developer",
  });

  const contextValue = useMemo(() => {
    return {
      user,
      setUser,
    };
  }, [user]);

  return (
    <UserContext.Provider value={contextValue}>
      <Dashboard />
    </UserContext.Provider>
  );
}
```

This can prevent context consumers from receiving an unnecessary context update when the provider renders but its actual value remains unchanged.

For larger applications, consider splitting unrelated contexts so that components subscribe only to the data they need.

# 🗁 Avoiding Unnecessary Effects

Effects are intended for synchronizing React with external systems.

Using Effects to calculate values that can be derived during rendering often introduces unnecessary state updates.

Avoid:

```jsx
useEffect(() => {
  setFilteredItems(
    items.filter((item) => item.active)
  );
}, [items]);
```

Prefer:

```jsx
const filteredItems = items.filter((item) => item.active);
```

If filtering is expensive:

```jsx
const filteredItems = useMemo(() => {
  return items.filter((item) => item.active);
}, [items]);
```

Reducing unnecessary Effects can simplify state flow and avoid additional rendering cycles.

# 🗁 List Rendering Optimization

Rendering large lists can become expensive because React must create and reconcile many elements.

Consider:

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

For a list containing thousands of records, rendering every item at once can consume significant resources.

Useful optimization strategies include:

* Stable and unique keys.
* Pagination.
* Infinite scrolling.
* Filtering and sorting.
* Memoized list items when appropriate.
* Virtualization for very large lists.

# 🗁 List Virtualization

Virtualization, also called windowing, renders only the items currently visible in the viewport rather than rendering the entire collection.

For example, an application may contain 10,000 records, but only 20 rows are visible at a time.

Without virtualization:

```text
10,000 records
       |
       v
10,000 DOM rows
```

With virtualization:

```text
10,000 records
       |
       v
Visible viewport
       |
       v
Approximately 20 DOM rows
```

A popular library for this approach is `react-window`.

Example using its current `List` API:

```jsx
import { List } from "react-window";

const users = Array.from({ length: 10000 }, (_, index) => ({
  id: index,
  name: `User ${index + 1}`,
}));

function UserList() {
  return (
    <List
      rowComponent={({ index, style }) => (
        <div style={style}>
          {users[index].name}
        </div>
      )}
      rowCount={users.length}
      rowHeight={40}
      style={{ height: 400, width: 300 }}
    />
  );
}
```

Virtualization is especially useful for:

* Large tables.
* Activity feeds.
* Chat histories.
* Log viewers.
* Product catalogs.
* Large administrative interfaces.

The exact API depends on the virtualization library and its version.

# 🗁 Avoiding Unnecessary DOM Updates

React uses reconciliation to determine which parts of the DOM need updating.

Good component and state design helps keep those updates small.

For example, avoid rebuilding large sections of the interface when only a small portion needs to change.

Use:

* Focused state ownership.
* Stable list keys.
* Small reusable components.
* Derived data instead of duplicated state.
* Memoization when profiling demonstrates a benefit.

Remember that rendering a component does not necessarily mean its DOM nodes are recreated.

# 🗁 Debouncing Expensive Updates

Some user interactions generate frequent updates.

A search input is a common example.

Updating search results after every keystroke can trigger expensive filtering or network requests.

Debouncing delays execution until the user stops typing for a specified period.

Example:

```jsx
import { useEffect, useState } from "react";

function SearchBox() {
  const [search, setSearch] = useState("");
  const [debouncedSearch, setDebouncedSearch] = useState("");

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedSearch(search);
    }, 300);

    return () => clearTimeout(timer);
  }, [search]);

  useEffect(() => {
    if (!debouncedSearch.trim()) {
      return;
    }

    console.log("Searching for:", debouncedSearch);
  }, [debouncedSearch]);

  return (
    <input
      value={search}
      onChange={(event) => setSearch(event.target.value)}
      placeholder="Search products..."
    />
  );
}
```

Here, the search operation runs after the user stops typing for 300 milliseconds.

Debouncing is useful for:

* Search requests.
* Autocomplete.
* Form validation.
* Expensive filtering.
* User input processing.

# 🗁 useTransition and Non-Urgent Updates

React provides `useTransition` to mark certain state updates as non-urgent transitions.

This allows urgent updates, such as typing into an input, to remain responsive while React works on less urgent UI updates.

Example:

```jsx
import { useState, useTransition } from "react";

function SearchPage({ products }) {
  const [search, setSearch] = useState("");
  const [filteredSearch, setFilteredSearch] = useState("");
  const [isPending, startTransition] = useTransition();

  function handleSearch(event) {
    const value = event.target.value;

    setSearch(value);

    startTransition(() => {
      setFilteredSearch(value);
    });
  }

  const results = products.filter((product) =>
    product.name.toLowerCase().includes(filteredSearch.toLowerCase())
  );

  return (
    <section>
      <input
        value={search}
        onChange={handleSearch}
        placeholder="Search products..."
      />

      {isPending && <p>Updating results...</p>}

      <ul>
        {results.map((product) => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

The input state is updated urgently, while the result update is marked as a transition.

`useTransition` does not automatically make an expensive calculation faster. It helps React prioritize updates and keep the interface responsive.

For sufficiently expensive calculations, consider combining transitions with appropriate data-processing and rendering optimizations.

# 🗁 useDeferredValue

`useDeferredValue` allows a value to update at a lower priority when rendering depends on that value.

It is useful when an input should respond immediately but an expensive part of the interface can update later.

Example:

```jsx
import { useDeferredValue, useMemo, useState } from "react";

function ProductSearch({ products }) {
  const [search, setSearch] = useState("");

  const deferredSearch = useDeferredValue(search);

  const filteredProducts = useMemo(() => {
    return products.filter((product) =>
      product.name
        .toLowerCase()
        .includes(deferredSearch.toLowerCase())
    );
  }, [products, deferredSearch]);

  return (
    <section>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
        placeholder="Search products..."
      />

      <ul>
        {filteredProducts.map((product) => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

The input can update immediately while the expensive results may temporarily use the previous deferred value.

`useDeferredValue` is a scheduling tool, not a fixed-delay timer or a replacement for debouncing.

# 🗁 React Compiler and Automatic Optimization

React Compiler can automatically optimize many component values, functions, and rendering patterns in supported project configurations.

It can reduce the need for manually adding:

* `React.memo`
* `useMemo`
* `useCallback`

However, this depends on the compiler being configured and supported by the project.

Manual performance knowledge remains useful for understanding rendering behavior, identifying architectural problems, and diagnosing performance issues.

# 🗁 Measuring Rendering Performance

Do not optimize based only on assumptions.

Use React DevTools Profiler to understand which components render and how much time rendering takes.

The Profiler helps identify:

* Frequently rendering components.
* Expensive component rendering.
* Unnecessary updates.
* Components affected by state changes.
* Performance improvements after optimization.

Example using React's Profiler API:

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

Important measurements:

| Metric | Meaning |
| --- | --- |
| `actualDuration` | Time spent rendering the profiled tree for this update |
| `baseDuration` | Estimated rendering cost without optimizations |
| `phase` | Whether the profiling event is a mount or update |
| `commitTime` | Timestamp associated with the commit |

The Profiler is useful for identifying rendering bottlenecks, but it should be combined with browser performance tools when investigating network, scripting, layout, and painting performance.

# 🗁 Common Rendering Optimization Mistakes

**Memoizing every component**

Excessive memoization introduces complexity and comparison overhead without necessarily improving performance.

**Using useMemo for trivial calculations**

Simple expressions usually do not need memoization.

**Using useCallback for every event handler**

Function identity matters only when it affects an optimization or dependency relationship.

**Using React.memo without stable props**

Objects, arrays, and functions recreated on every render can prevent memoized components from skipping renders.

**Moving all state into global context**

Global state can increase the number of components affected by updates. Keep state close to the components that need it.

**Using Effects for derived state**

Calculating values in Effects often introduces unnecessary updates and synchronization complexity.

**Ignoring large lists**

Rendering thousands of DOM elements can become expensive even when individual components are simple.

**Optimizing without profiling**

A component that renders frequently is not necessarily a performance problem. Measure actual cost before changing the architecture.

# 🗁 Best Practices

* Keep component responsibilities focused.
* Place state close to the components that use it.
* Prefer derived values over redundant state.
* Use `React.memo` when stable props make it useful.
* Use `useMemo` for expensive calculations.
* Use `useCallback` when function reference stability matters.
* Avoid unnecessary Effects.
* Use stable and unique list keys.
* Apply virtualization to very large lists.
* Use debouncing for high-frequency operations when appropriate.
* Use `useTransition` and `useDeferredValue` for suitable non-urgent rendering work.
* Split large components into smaller reusable components.
* Measure performance with React DevTools Profiler.
* Consider React Compiler when supported by the project.
* Prioritize user experience rather than minimizing render counts.

# 🗁 Practical Exercises

**Exercise: Prevent Unnecessary Child Rendering**

Create a parent component containing:

* A counter.
* A user profile component.
* A button that updates the counter.

Observe how the child renders when the parent updates.

Apply `React.memo` and compare the behavior.

**Exercise: Optimize Product Filtering**

Create a product collection containing at least 5,000 records.

* Add a search input.
* Filter products by name.
* Use `useMemo` where filtering cost justifies it.
* Measure rendering performance.
* Compare the behavior before and after optimization.

**Exercise: State Colocation**

Create a dashboard containing:

* Header.
* Sidebar.
* Search panel.
* User profile.
* Footer.

Initially manage all state in the parent.

Then move each state value closer to the components that actually need it.

Observe how the rendering behavior changes.

**Exercise: Virtualized List**

Create a list containing 10,000 records.

* Render the complete list first.
* Measure its performance.
* Introduce a virtualization library.
* Compare DOM node counts and scrolling behavior.

**Exercise: Search Performance**

Create a large product search interface.

* Keep the input responsive.
* Apply debouncing to a simulated search request.
* Use `useDeferredValue` for deferred result rendering.
* Compare both techniques and understand their different purposes.

**Exercise: Performance Profiling**

Create a dashboard with several independent components.

* Open React DevTools Profiler.
* Record component updates.
* Identify expensive rendering operations.
* Apply appropriate optimizations.
* Record and compare the results.

# 🗁 Key Takeaways

* Rendering optimization improves the efficiency of React component updates.
* State updates, parent renders, prop changes, and context updates can trigger rendering.
* Component rendering does not necessarily mean the DOM changes.
* `React.memo` can skip rendering when props remain unchanged.
* `useMemo` caches expensive calculation results.
* `useCallback` preserves function references.
* State colocation reduces unnecessary updates across component trees.
* Component composition can isolate state and rendering work.
* Virtualization improves performance for very large lists.
* Debouncing reduces high-frequency operations.
* `useTransition` and `useDeferredValue` help prioritize non-urgent updates.
* React DevTools Profiler helps identify actual rendering bottlenecks.
* Optimize based on measurements rather than assumptions.

Rendering optimization is not about preventing React from rendering. It is about designing components, state, and data flow so that rendering remains efficient as an application becomes larger and more complex.
