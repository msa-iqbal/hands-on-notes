# Rendering Basics

Rendering is the process through which React turns component descriptions into user interface updates.

React components describe what the interface should look like for a particular set of props, state, and context. React evaluates these descriptions and updates the DOM when necessary.

Understanding rendering is essential for working with:

* Components.
* Props and state.
* Conditional UI.
* Lists and keys.
* Hooks.
* Performance optimization.
* Component lifecycle behavior.
* React reconciliation.

# 🗁 What Is Rendering?

Rendering is the process of calling React components to determine what should appear in the user interface.

Consider a simple component:

```jsx
function Welcome() {
  return <h1>Hello, React!</h1>;
}
```

When React renders this component, it evaluates the JSX and creates a description of the UI.

React then uses that description to determine what needs to be displayed or updated in the DOM.

The basic flow is:

```text
React Component
       |
       v
Component Execution
       |
       v
JSX Description
       |
       v
React Element Tree
       |
       v
Reconciliation
       |
       v
DOM Updates
       |
       v
Browser Displays UI
```

Rendering does not necessarily mean that React updates the browser DOM every time a component executes.

React can render a component, compare its output with the previous result, and determine that no DOM changes are necessary.

# 🗁 React Elements and Components

React elements and React components are related but different concepts.

**React component**

A component is a function or class that describes part of the user interface.

```jsx
function Greeting() {
  return <h1>Hello!</h1>;
}
```

**React element**

A React element is an object describing what React should render.

```jsx
const element = <h1>Hello!</h1>;
```

Conceptually, the element describes:

* The type of element.
* Its properties.
* Its children.

A simplified conceptual representation is:

```javascript
{
  type: "h1",
  props: {
    children: "Hello!"
  }
}
```

This is an illustrative representation, not the exact internal structure of every React element.

A component can return one element, multiple elements wrapped in a fragment, or `null`.

```jsx
function UserInfo() {
  return (
    <>
      <h2>John</h2>
      <p>Software Engineer</p>
    </>
  );
}
```

# 🗁 Initial Rendering

Initial rendering happens when React first displays a component tree.

For a client-side React application, the usual entry point is `createRoot()`.

```jsx
import { createRoot } from "react-dom/client";
import App from "./App";

const root = createRoot(
  document.getElementById("root")
);

root.render(<App />);
```

The process is:

* React creates a root associated with the DOM container.
* `root.render()` requests rendering of the application.
* React evaluates the component tree.
* React commits the required DOM changes.
* The browser displays the interface.

Example application:

```jsx
function App() {
  return (
    <main>
      <h1>My Application</h1>
      <p>Welcome to React rendering.</p>
    </main>
  );
}

export default App;
```

The first render establishes the initial user interface.

# 🗁 Re-rendering

A re-render happens when React evaluates a component again to determine whether its output needs to change.

Common reasons include:

* The component's state changes.
* Its parent component renders again.
* A consumed context value changes.
* An external store subscription reports an update.

Consider a counter:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((previousCount) => previousCount + 1);
  }

  return (
    <div>
      <h1>Count: {count}</h1>

      <button onClick={increment}>
        Increment
      </button>
    </div>
  );
}
```

When the button is clicked:

* `increment()` executes.
* `setCount()` requests a state update.
* React schedules an update.
* React renders the component again.
* React calculates the new UI description.
* React commits necessary DOM changes.

The displayed count changes because the component's state changed.

# 🗁 What Triggers a Re-render?

Understanding what causes rendering is important for debugging and performance optimization.

**State updates**

Updating state can trigger a render.

```jsx
import { useState } from "react";

function Example() {
  const [name, setName] = useState("John");

  return (
    <button onClick={() => setName("Alex")}>
      Change Name: {name}
    </button>
  );
}
```

Calling a state setter requests an update.

However, React may skip rendering work when the next state is identical to the previous state according to its `Object.is` comparison.

**Parent component renders**

When a parent component renders, React normally evaluates its child components again.

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Parent Count: {count}
      </button>

      <Child />
    </div>
  );
}

function Child() {
  console.log("Child rendered");

  return <p>Child component</p>;
}
```

When `Parent` renders after a state update, React also evaluates `Child`.

Even if `Child` receives no props, it can still render again because its parent rendered.

**Context updates**

A component consuming a context value can render again when that context value changes.

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext("light");

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={theme}>
      <button
        onClick={() => {
          setTheme((previousTheme) =>
            previousTheme === "light" ? "dark" : "light"
          );
        }}
      >
        Change Theme
      </button>

      <ThemeDisplay />
    </ThemeContext.Provider>
  );
}

function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  return <p>Current theme: {theme}</p>;
}
```

When the context value changes, `ThemeDisplay` receives the updated value and can render again.

**External store updates**

Components subscribing to external stores through mechanisms such as `useSyncExternalStore` can render when the subscribed snapshot changes.

# 🗁 Rendering Does Not Always Update the DOM

One of the most important React concepts is the difference between rendering and committing.

**Rendering phase**

During rendering, React:

* Calls component functions.
* Reads props, state, and context.
* Calculates the next UI description.
* Determines what changes are necessary.

**Commit phase**

During committing, React applies necessary changes to the host environment, such as the browser DOM.

Example:

```jsx
function Greeting({ name }) {
  console.log("Component rendered");

  return <h1>Hello, {name}</h1>;
}
```

If the component renders again with the same `name`, React still evaluates the component, but it may not need to modify the DOM.

The distinction:

| Operation | Meaning |
| --- | --- |
| Component execution | JavaScript component function runs |
| Rendering | React calculates the next UI |
| Reconciliation | React compares previous and next results |
| Commit | React applies necessary changes |
| Browser painting | Browser displays visual updates |

React rendering and browser painting are separate processes.

# 🗁 Rendering and Props

Props are inputs passed from a parent component to a child component.

When a parent renders, it may pass new props to its children.

```jsx
function App() {
  return <User name="John" />;
}

function User({ name }) {
  return <h2>Hello, {name}</h2>;
}
```

The child uses the received props to calculate its UI.

When the parent passes a different name:

```jsx
function App() {
  const [name, setName] = useState("John");

  return (
    <>
      <User name={name} />

      <button onClick={() => setName("Alex")}>
        Change User
      </button>
    </>
  );
}
```

The child renders with the updated prop value.

Props should be treated as read-only inputs. A child should not directly modify its parent's props.

# 🗁 Rendering and State

State represents information that can change over time and affects the UI.

```jsx
import { useState } from "react";

function Toggle() {
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div>
      <button
        onClick={() => setIsVisible((previous) => !previous)}
      >
        Toggle
      </button>

      {isVisible && <p>Hello, React!</p>}
    </div>
  );
}
```

When the state changes:

* React schedules an update.
* The component renders again.
* The conditional expression is evaluated again.
* React determines whether the paragraph should exist in the resulting UI.
* The commit phase applies the required DOM changes.

State does not directly modify the DOM. It describes the data from which React calculates the UI.

# 🗁 Rendering and Component Trees

React applications are structured as component trees.

Consider:

```jsx
function App() {
  return (
    <Dashboard>
      <Sidebar />
      <MainContent>
        <Header />
        <Profile />
      </MainContent>
    </Dashboard>
  );
}
```

The component tree can be represented as:

```text
App
└── Dashboard
    ├── Sidebar
    └── MainContent
        ├── Header
        └── Profile
```

A component tree helps explain rendering relationships.

When a parent component renders, its descendants are generally evaluated again unless React can skip some work through mechanisms such as memoization.

A state update inside a child can also cause that child to render without requiring its parent component to render again.

Rendering behavior depends on the source of the update and the component tree.

# 🗁 The Difference Between Rendering and Mounting

Rendering and mounting are not interchangeable.

**Mounting**

Mounting happens when a component is added to the React tree for the first time.

**Rendering**

Rendering happens whenever React evaluates a component to calculate its UI.

A component can render multiple times during its lifetime.

Example:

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

The component mounts on its initial appearance.

Each state update can cause another render, but it does not necessarily mount a new component instance.

A component unmounts when it is removed from the React tree.

# 🗁 Pure Rendering

React components should ideally behave like pure functions of their inputs.

A pure component produces the same output when given the same props, state, and context, assuming the same relevant environment.

Example:

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

The output depends on the `name` prop.

An impure component might modify external data during rendering:

```jsx
let total = 0;

function Product() {
  total += 1;

  return <p>Total: {total}</p>;
}
```

This is problematic because rendering may happen more than once, may be restarted, or may be discarded before committing.

Avoid performing side effects during rendering.

Examples of operations that should not happen directly during rendering include:

* Modifying global variables.
* Directly changing DOM elements.
* Sending network requests.
* Starting timers.
* Subscribing to external event listeners.
* Mutating existing props or state objects.

Perform side effects in appropriate event handlers, Effects, or other lifecycle-aware integrations.

# 🗁 Rendering and Strict Mode

React Strict Mode helps identify potential problems during development.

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

Strict Mode enables additional development-only checks.

For example, React may invoke component rendering logic more than once to help detect impure rendering.

This can produce repeated console messages:

```jsx
function App() {
  console.log("Rendering App");

  return <h1>Hello React</h1>;
}
```

Repeated logs during development do not necessarily indicate a production performance problem.

Strict Mode does not intentionally double-render every component in production.

It is important to keep components pure rather than relying on a specific number of render executions.

# 🗁 Rendering and Event Handlers

Event handlers execute in response to user interactions.

Updating state inside an event handler requests a new render.

```jsx
import { useState } from "react";

function LikeButton() {
  const [likes, setLikes] = useState(0);

  function handleLike() {
    setLikes((previousLikes) => previousLikes + 1);
  }

  return (
    <button onClick={handleLike}>
      Likes: {likes}
    </button>
  );
}
```

The event handler itself does not automatically cause rendering.

The state update is what requests the new render.

This distinction matters when debugging unnecessary updates.

# 🗁 Rendering and Batching

React can group multiple state updates into a single rendering update.

This behavior is called batching.

Example:

```jsx
import { useState } from "react";

function Profile() {
  const [name, setName] = useState("John");
  const [age, setAge] = useState(25);

  function updateProfile() {
    setName("Alex");
    setAge(30);
  }

  return (
    <div>
      <p>Name: {name}</p>
      <p>Age: {age}</p>

      <button onClick={updateProfile}>
        Update Profile
      </button>
    </div>
  );
}
```

React can process both updates together rather than rendering after each setter call.

Modern React supports automatic batching in many asynchronous contexts as well.

Batching helps reduce unnecessary rendering work and keeps updates consistent.

# 🗁 Rendering Performance Basics

Not every render is a performance problem.

React is designed to evaluate components and update the DOM efficiently.

However, unnecessary or expensive rendering can affect application performance.

Common performance problems include:

* Expensive calculations during rendering.
* Large component trees with frequent updates.
* Unnecessary state stored too high in the component tree.
* Repeated creation of expensive derived data.
* Large lists rendered without virtualization.
* Unnecessary context updates affecting many consumers.

A good first step is to identify the actual source of expensive work.

Useful React tools include:

* React Developer Tools.
* Components panel.
* Profiler.
* Browser Performance panel.

Optimization techniques should be applied based on measurement rather than assumptions.

# 🗁 Basic Rendering Optimization

**Keep state close to where it is used**

If a state value is needed only by one component, avoid placing it unnecessarily high in the component tree.

```jsx
function SearchPanel() {
  const [query, setQuery] = useState("");

  return (
    <input
      value={query}
      onChange={(event) => setQuery(event.target.value)}
    />
  );
}
```

Keeping local state inside the component can prevent unrelated parts of the application from being affected by its updates.

**Extract independent components**

```jsx
function Dashboard() {
  return (
    <main>
      <Header />
      <Sidebar />
      <DashboardContent />
    </main>
  );
}
```

Component extraction improves organization and creates opportunities for targeted optimization.

However, splitting components does not automatically prevent rendering.

**Use memoization when appropriate**

React provides `memo`, `useMemo`, and `useCallback` for specific optimization scenarios.

For example:

```jsx
import { memo } from "react";

const UserCard = memo(function UserCard({ name }) {
  return <h2>{name}</h2>;
});
```

`memo` can skip rendering when the component's props are unchanged according to its comparison behavior, provided no other update source requires it to render.

Memoization is an optimization tool, not a requirement for every component.

# 🗁 Common Rendering Misconceptions

| Misconception | Correct understanding |
| --- | --- |
| Every render updates the DOM | React may render without committing DOM changes |
| Rendering means browser painting | Rendering and browser painting are separate |
| Only state changes trigger renders | Parent renders, context, and external store updates can also trigger them |
| Every child always renders independently | Child rendering is related to parent rendering and other update sources |
| Rendering is always expensive | Many renders are inexpensive |
| Strict Mode double rendering happens in production | Additional render checks are development-only |
| Event handlers cause renders automatically | State updates and other React update sources request renders |
| Mounting and rendering are identical | Mounting is an initial insertion; rendering can happen repeatedly |
| Memoization should be used everywhere | Optimize measured performance problems |

# 🗁 Best Practices

* Keep component rendering pure.
* Treat props and state as read-only.
* Avoid side effects during rendering.
* Keep state close to the components that need it.
* Understand the difference between rendering and committing.
* Use React Developer Tools to inspect rendering behavior.
* Do not optimize components without identifying a performance problem.
* Use Strict Mode during development.
* Prefer functional state updates when the next value depends on the previous value.
* Extract components to improve organization and maintainability.
* Use memoization when it provides measurable benefits.
* Remember that React rendering does not always mean a DOM update.

# 🗁 Practice Exercises

**Exercise: Counter Rendering**

Create a counter with:

* Increment button.
* Decrement button.
* Reset button.

Requirements:

* Log component rendering.
* Observe how state updates trigger rendering.
* Explain why the DOM only changes where necessary.

**Exercise: Parent and Child Rendering**

Create a parent component with two child components.

Requirements:

* Update state in the parent.
* Observe which components render again.
* Move one state value into a child.
* Compare the rendering behavior.

**Exercise: Context Rendering**

Create a theme context.

Requirements:

* Provide light and dark themes.
* Create multiple context consumers.
* Change the theme.
* Observe which components respond to the context update.

**Exercise: Strict Mode**

Wrap an application in `StrictMode`.

Requirements:

* Log component execution.
* Add an Effect with cleanup.
* Observe development behavior.
* Explain why components and Effects must tolerate additional development checks.

**Exercise: Rendering Optimization**

Create a dashboard with:

* Search input.
* User list.
* User profile.
* Statistics panel.

Requirements:

* Identify unnecessary rendering.
* Keep state close to its usage.
* Profile the application.
* Apply memoization only where useful.

# 🗁 Key Takeaways

* Rendering is how React calculates the user interface from component inputs.
* Components return React elements that describe the UI.
* Initial rendering establishes the first interface.
* Re-rendering recalculates the interface after relevant updates.
* State, parent renders, context changes, and external store updates can trigger rendering.
* Rendering does not necessarily cause DOM changes.
* React separates rendering from committing.
* Mounting, rendering, and unmounting describe different stages of a component's existence.
* Components should remain pure during rendering.
* Strict Mode performs additional development checks.
* Batching can combine multiple state updates.
* Performance optimization should be guided by measurement.
