# Render and Commit

React rendering is the process of calculating what the user interface should look like, while committing is the process of applying the necessary changes to the host environment, such as the browser DOM.

Understanding these two phases is essential for understanding how React updates components, manages state, handles effects, and optimizes rendering performance.

A component rendering does not necessarily mean React will recreate its DOM elements. React can render components, compare the resulting elements, and commit only the necessary changes.

# 🗁 What Is Rendering?

Rendering is the process through which React calls components to determine what the UI should look like.

A component can render because of:

* Its state changing.
* Its parent rendering again.
* Its props changing.
* A context value it consumes changing.
* An external store subscription notifying it of a change.

Example:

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

export default Counter;
```

When the component initially appears, React calls `Counter()` to calculate its output.

When the button is clicked, the state changes and React schedules another render.

The component executes again with the updated state.

# 🗁 What Is Committing?

Committing is the phase in which React applies the required changes to the host environment.

In a browser application, this usually means updating the DOM.

For example, suppose the previous UI contains:

```html
<p>0</p>
```

After the counter changes, React determines that the text should become:

```html
<p>1</p>
```

During the commit phase, React applies the necessary DOM update.

The existing paragraph element can remain in place while its text content changes.

Committing may involve:

* Inserting DOM elements.
* Updating DOM properties.
* Updating text content.
* Removing DOM elements.
* Attaching and detaching refs.
* Running relevant effect cleanup and setup operations at their appropriate lifecycle points.

# 🗁 Rendering vs Committing

Rendering and committing are separate responsibilities.

| Rendering | Committing |
| --- | --- |
| Calculates the next UI | Applies changes to the host environment |
| Calls component functions | Updates the DOM |
| Produces React elements | Performs necessary host mutations |
| Determines what should change | Makes the changes effective |
| Can be repeated or interrupted in concurrent rendering | Applies a completed update |

A component can render without producing any DOM changes.

This distinction is important when debugging React applications.

# 🗁 The Render and Commit Workflow

A simplified React update workflow:

```text
Initial render or update
          |
          v
React schedules rendering work
          |
          v
Render phase
          |
          v
Components execute
          |
          v
React calculates the next UI
          |
          v
Reconciliation
          |
          v
Commit phase
          |
          v
DOM mutations and ref updates
          |
          v
Browser paints the updated UI
```

This is a conceptual overview. React may perform additional scheduling and internal work depending on the update.

# 🗁 Initial Rendering

Initial rendering happens when a React application first mounts its component tree.

A typical client-side application uses `createRoot()`.

```jsx
import { createRoot } from "react-dom/client";
import App from "./App";

const root = createRoot(
  document.getElementById("root")
);

root.render(<App />);
```

The process involves:

* Creating the React root.
* Rendering the root component.
* Rendering its descendants.
* Preparing the required DOM representation.
* Committing the initial DOM changes.

After the initial commit, the browser can display the application.

# 🗁 Updating an Existing Component

After the initial render, state or other updates may cause React to render components again.

Example:

```jsx
import { useState } from "react";

function Profile() {
  const [name, setName] = useState("John");

  return (
    <div>
      <h1>{name}</h1>

      <button onClick={() => setName("Alex")}>
        Change Name
      </button>
    </div>
  );
}
```

Initially:

```text
John
```

After clicking the button:

```text
Alex
```

The update follows this process:

* The state setter schedules an update.
* React renders the component again.
* React calculates the next element tree.
* React reconciles the previous and next results.
* React commits the necessary DOM changes.

The browser then displays the updated text.

# 🗁 The Render Phase in Detail

The render phase determines what the next UI should look like.

During this phase, React:

* Executes component functions.
* Evaluates JSX.
* Reads current props and state.
* Calculates child elements.
* Reconciles the new results with previous results.
* Determines the necessary updates.

Example:

```jsx
function UserCard({ user }) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </article>
  );
}
```

Calling this component produces a description of the UI based on the current `user` prop.

The render phase should remain pure.

A component should not directly perform side effects while rendering.

Avoid:

```jsx
function UserProfile() {
  document.title = "User Profile";

  return <h1>User Profile</h1>;
}
```

Better:

```jsx
import { useEffect } from "react";

function UserProfile() {
  useEffect(() => {
    document.title = "User Profile";
  }, []);

  return <h1>User Profile</h1>;
}
```

The effect performs the external operation after the component has committed.

# 🗁 Why Rendering Must Be Pure

React expects components to behave like pure functions with respect to their inputs.

Conceptually:

```text
UI = f(props, state, context)
```

For the same inputs, a component should calculate the same output.

A component should avoid:

* Modifying external variables during rendering.
* Mutating props.
* Mutating existing state objects.
* Performing network requests directly in the component body.
* Manually changing the DOM.
* Registering event listeners during rendering.
* Updating another component's state during rendering.

Example of an impure component:

```jsx
let total = 0;

function ProductPrice({ price }) {
  total += price;

  return <p>${price}</p>;
}
```

Every render changes an external variable, making the result dependent on how often React executes the component.

Better:

```jsx
function ProductPrice({ price }) {
  return <p>${price}</p>;
}
```

Calculate derived values during rendering without mutating external state.

# 🗁 React Can Render More Than Once

A component may render more than once for different reasons.

For example:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  console.log("Counter rendered");

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

The component executes:

* During initial rendering.
* When its state changes.
* When its parent renders again, unless an optimization prevents that render.
* When a consumed context value changes.

In development, React Strict Mode may also invoke components more than once to help detect impure rendering logic.

Therefore, rendering should not be used as a signal that a user-visible DOM update definitely occurred.

# 🗁 The Commit Phase in Detail

After React completes the necessary render work, it can commit the result.

For browser applications, the commit phase applies the required changes to the DOM.

Conceptually, commit work includes:

**Before mutation**

React performs certain work that needs to happen before DOM mutations.

**Mutation**

React applies necessary changes to the DOM, such as inserting, updating, and removing elements.

**Layout-related work**

React attaches refs and runs relevant layout effect cleanup and setup operations.

The exact internal implementation contains more detail, but these stages help explain the relationship between DOM mutations and layout effects.

# 🗁 DOM Updates Are Not the Same as Component Rendering

Consider:

```jsx
import { useState } from "react";

function Greeting() {
  const [count, setCount] = useState(0);

  console.log("Greeting rendered");

  return (
    <div>
      <h1>Hello React</h1>

      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

When the counter changes:

* `Greeting` renders again.
* React calculates the new UI.
* The heading remains equivalent.
* The paragraph text changes.
* React commits the necessary update.

The component function executed again, but the entire DOM tree did not need to be recreated.

This is why render counts and DOM mutation counts are different measurements.

# 🗁 Browser Painting

After React commits DOM updates, the browser performs its own rendering work to display the result.

Browser painting can involve:

* Style calculation.
* Layout calculation.
* Painting pixels.
* Compositing layers.

These are browser responsibilities rather than React's commit phase.

A simplified relationship:

```text
React render
      |
      v
React commit
      |
      v
DOM updated
      |
      v
Browser rendering pipeline
      |
      v
Updated pixels displayed
```

Not every commit necessarily causes a visible paint. Browser scheduling and whether visual output changed influence that process.

# 🗁 useEffect and the Commit Phase

`useEffect` is used to synchronize a component with external systems.

Examples include:

* Network subscriptions.
* Browser event listeners.
* Timers.
* Third-party libraries.
* Document-level integrations.

Example:

```jsx
import { useEffect, useState } from "react";

function PageTitle() {
  const [title, setTitle] = useState("Home");

  useEffect(() => {
    document.title = title;
  }, [title]);

  return (
    <div>
      <h1>{title}</h1>

      <button onClick={() => setTitle("Dashboard")}>
        Open Dashboard
      </button>
    </div>
  );
}
```

The component renders using the current title.

After the corresponding commit, React runs the effect according to its scheduling rules.

When the title changes, React runs the previous effect's cleanup if one exists, then runs the new effect setup.

For passive effects, React generally allows the browser to paint before running them, although interaction-related scheduling can differ.

# 🗁 useLayoutEffect and the Commit Phase

`useLayoutEffect` is used when an operation must happen after DOM mutations but before the browser repaints.

A common use case is measuring an element's layout.

Example:

```jsx
import { useLayoutEffect, useRef, useState } from "react";

function Tooltip() {
  const tooltipRef = useRef(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    const element = tooltipRef.current;

    if (element) {
      setHeight(element.getBoundingClientRect().height);
    }
  }, []);

  return (
    <div>
      <div ref={tooltipRef}>
        Tooltip content
      </div>

      <p>Tooltip height: {height}px</p>
    </div>
  );
}
```

The sequence is:

* React renders the component.
* React commits the DOM element.
* React attaches the ref.
* The layout effect runs.
* The element's dimensions are measured.
* The state update can trigger another render before the browser repaints.

Because layout effects can block painting, use them only when necessary.

Prefer `useEffect` for most synchronization tasks.

# 🗁 Ref Updates During Commit

Refs provide access to DOM elements or mutable values.

Example:

```jsx
import { useRef } from "react";

function SearchInput() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} type="search" />

      <button onClick={focusInput}>
        Focus Search
      </button>
    </div>
  );
}
```

React attaches the DOM node to the ref during the commit process.

When the element is removed or the ref changes, React updates the ref accordingly.

This is why a DOM ref should not be expected to contain the mounted element during the initial render.

# 🗁 Rendering Can Be Interrupted

Modern React supports concurrent rendering capabilities.

This allows React to prepare updates without requiring every rendering operation to finish synchronously.

For example, React may:

* Start rendering an update.
* Pause rendering work.
* Process a higher-priority update.
* Resume or restart the earlier work.
* Commit a completed result when appropriate.

This flexibility helps React keep interfaces responsive.

An important consequence is that render-phase code must remain pure.

React may execute rendering work that never gets committed.

Therefore, side effects must not be performed directly inside component rendering logic.

# 🗁 Synchronous and Concurrent Updates

Not all React updates have the same scheduling priority.

An urgent update might be a text input interaction.

A non-urgent update might be rendering a large search result collection.

React provides tools such as `startTransition` and `useTransition` to mark certain updates as non-urgent.

Example:

```jsx
import { useState, useTransition } from "react";

function SearchPage({ items }) {
  const [query, setQuery] = useState("");
  const [filteredQuery, setFilteredQuery] = useState("");
  const [isPending, startTransition] = useTransition();

  function handleChange(event) {
    const value = event.target.value;

    setQuery(value);

    startTransition(() => {
      setFilteredQuery(value);
    });
  }

  const results = items.filter((item) =>
    item.toLowerCase().includes(filteredQuery.toLowerCase())
  );

  return (
    <div>
      <input
        value={query}
        onChange={handleChange}
        placeholder="Search..."
      />

      {isPending && <p>Updating results...</p>}

      <ul>
        {results.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
```

The input update remains urgent, while the expensive result update is marked as a transition.

This can help React prioritize user interactions.

# 🗁 State Updates Are Scheduled

Calling a state setter requests an update.

It does not directly modify the current state variable.

Example:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(count + 1);

    console.log(count);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

The console logs the state value from the current render.

It does not immediately show the updated value because the current event handler continues using its existing render's state snapshot.

React processes the update and renders with the new state.

When multiple updates depend on previous state, use functional updates:

```jsx
function incrementThreeTimes() {
  setCount((previous) => previous + 1);
  setCount((previous) => previous + 1);
  setCount((previous) => previous + 1);
}
```

React can process these updates together while applying each updater to the previous result.

# 🗁 Batching Updates

React can group multiple state updates into a single render to reduce unnecessary work.

Example:

```jsx
import { useState } from "react";

function UserForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  function handleSubmit() {
    setName("John");
    setEmail("john@example.com");
  }

  return (
    <div>
      <button onClick={handleSubmit}>
        Fill Form
      </button>

      <p>Name: {name}</p>
      <p>Email: {email}</p>
    </div>
  );
}
```

React generally batches these updates so that the component does not need to render separately for each setter call.

Modern React also supports automatic batching in many asynchronous contexts when using the modern root API.

Batching reduces unnecessary rendering work but does not change the fact that each state update contributes to the next state.

# 🗁 Strict Mode and Rendering

React Strict Mode helps detect problems during development.

Example:

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

Strict Mode can intentionally invoke rendering logic more than once in development to help reveal impure components.

It can also perform additional development-only checks around effects and ref callbacks.

These checks do not represent the normal production rendering behavior.

If a component produces different results or performs unwanted operations when invoked repeatedly, its rendering logic may not be pure.

# 🗁 Common Render and Commit Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Performing side effects during render | Rendering may execute repeatedly or be discarded | Use effects or event handlers |
| Assuming every render updates the DOM | Confuses rendering with committing | Understand the separate phases |
| Reading DOM refs during initial render | DOM elements may not exist yet | Access refs after commit |
| Using `useLayoutEffect` unnecessarily | Can delay browser painting | Prefer `useEffect` |
| Mutating state directly | Can produce unpredictable updates | Use immutable updates |
| Treating state setters as immediate assignments | Current render retains its state snapshot | Use the next render or functional updates |
| Optimizing without profiling | Adds unnecessary complexity | Measure actual performance |
| Treating development Strict Mode behavior as production behavior | Misinterprets development checks | Understand Strict Mode |

# 🗁 Best Practices

* Keep component rendering pure.
* Separate rendering logic from side effects.
* Understand rendering, reconciliation, committing, and browser painting as distinct stages.
* Use event handlers for user-triggered operations.
* Use `useEffect` for external synchronization.
* Use `useLayoutEffect` only when work must happen before repaint.
* Access DOM elements through refs after they are committed.
* Use functional state updates when the next value depends on the previous value.
* Prefer immutable state updates.
* Use transitions for non-urgent updates when appropriate.
* Treat Strict Mode's additional development checks as an opportunity to identify bugs.
* Profile before optimizing rendering performance.

# 🗁 Practice Exercises

**Exercise: Render vs Commit**

Create a counter component.

Requirements:

* Log when the component renders.
* Update its state using a button.
* Observe the component execution.
* Inspect the DOM using browser developer tools.
* Compare component render counts with actual DOM changes.

**Exercise: Pure Rendering**

Create a product component.

Requirements:

* Accept product information through props.
* Display the product name and price.
* Avoid modifying external variables.
* Move side effects out of the render function.
* Test the component with different props.

**Exercise: Effect Timing**

Create a component using both `useEffect` and `useLayoutEffect`.

Requirements:

* Measure a DOM element.
* Update its dimensions.
* Observe when each effect runs.
* Compare the behavior.
* Identify when layout measurement is actually necessary.

**Exercise: DOM Refs**

Create an input component.

Requirements:

* Access the input using `useRef`.
* Focus the input after a button click.
* Observe when the ref becomes available.
* Avoid accessing the DOM during rendering.

**Exercise: State Batching**

Create a component with multiple state variables.

Requirements:

* Update several state values in one event handler.
* Log component rendering.
* Compare the result with separate user interactions.
* Experiment with functional state updates.

**Exercise: Concurrent Updates**

Create a search interface containing a large collection.

Requirements:

* Update the input immediately.
* Use `useTransition` for filtering.
* Display the pending state.
* Compare the interaction with a version that does not use transitions.

**Exercise: Strict Mode**

Wrap an application in `StrictMode`.

Requirements:

* Add render logging.
* Add an effect with cleanup.
* Observe development behavior.
* Verify that rendering logic remains pure.
* Compare development and production behavior.

# 🗁 Key Takeaways

* Rendering calculates what the next UI should look like.
* Committing applies necessary changes to the host environment.
* Reconciliation determines how previous and next rendered results relate.
* A component can render without causing meaningful DOM mutations.
* The browser performs its own rendering and painting work after DOM updates.
* Components should remain pure during rendering.
* Side effects belong in event handlers or appropriate effect hooks.
* `useEffect` synchronizes with external systems after commit.
* `useLayoutEffect` runs after DOM mutations and before repaint.
* Refs are attached during the commit process.
* React can interrupt or restart rendering work in concurrent rendering.
* State updates are scheduled rather than immediate assignments.
* Batching groups updates to reduce unnecessary rendering work.
* Strict Mode performs additional development checks to expose potential bugs.
