# React Hooks Basics

React Hooks are functions that allow function components to use React features such as state, context, references, effects, and performance optimizations.

Before Hooks were introduced, class components were commonly used to manage component state and lifecycle behavior.

Hooks made it possible to use these capabilities directly inside function components.

They also introduced a reusable way to organize component logic through custom Hooks.

Understanding Hooks is essential for building modern React applications because many React APIs and libraries rely on them.

# 🗁 What Are React Hooks?

Hooks are special React functions that let function components access React features.

Some commonly used Hooks include:

| Hook | Purpose |
| --- | --- |
| `useState` | Manage component state |
| `useEffect` | Synchronize with external systems |
| `useRef` | Store values without triggering renders |
| `useContext` | Read context values |
| `useReducer` | Manage state through a reducer |
| `useMemo` | Cache calculation results |
| `useCallback` | Cache function definitions |
| `useId` | Generate unique IDs for accessibility |

**Example:**

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}

export default Counter;
```

In this example:

* `useState` is a React Hook.
* It provides state management to the function component.
* Calling its setter requests an update.
* React renders the component with the updated state.

# 🗁 Why Were Hooks Introduced?

Before Hooks, React class components were commonly used for stateful logic and lifecycle methods.

**Class component example:**

```jsx
import { Component } from "react";

class Counter extends Component {
  constructor(props) {
    super(props);

    this.state = {
      count: 0,
    };
  }

  increment = () => {
    this.setState({
      count: this.state.count + 1,
    });
  };

  render() {
    return (
      <button onClick={this.increment}>
        Count: {this.state.count}
      </button>
    );
  }
}
```

The same functionality can be implemented with Hooks:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}
```

Hooks address several challenges associated with traditional class-based component logic.

**Reduced class-related complexity**

Function components can use state and other React capabilities without class syntax, constructors, or manual method binding.

**Reusable stateful logic**

Custom Hooks allow developers to extract and reuse logic across components.

**Better logic organization**

Related logic can be grouped together instead of being distributed across lifecycle methods.

**Simpler composition**

Multiple Hooks can be composed inside a component or another custom Hook.

# 🗁 Rules of Hooks

React Hooks follow specific rules that allow React to associate Hook calls with the correct component state and other internal information.

These rules are essential for predictable Hook behavior.

**Call Hooks at the top level**

Call Hooks directly inside function components or custom Hooks.

Do not call them inside:

* Conditions.
* Loops.
* Nested functions.
* Event handlers.
* Callback functions.
* `try` or `catch` blocks.

**Incorrect:**

```jsx
function Counter({ enabled }) {
  if (enabled) {
    const [count, setCount] = useState(0);
  }

  return <p>Counter</p>;
}
```

The Hook is called conditionally.

**Correct:**

```jsx
function Counter({ enabled }) {
  const [count, setCount] = useState(0);

  if (!enabled) {
    return null;
  }

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}
```

The Hook is always called before the conditional return.

**Call Hooks only from React function components or custom Hooks**

Hooks should not be called from ordinary JavaScript functions.

**Incorrect:**

```jsx
function calculateValue() {
  const [value, setValue] = useState(0);

  return value;
}
```

This is an ordinary function, not a React component or custom Hook.

**Correct custom Hook:**

```jsx
function useCounter() {
  const [count, setCount] = useState(0);

  return {
    count,
    setCount,
  };
}
```

The function is a custom Hook because its name starts with `use` and it uses React Hooks.

# 🗁 Why Hook Call Order Matters

React relies on the order of Hook calls to associate Hook state with the correct component.

Consider:

```jsx
function Example() {
  const [name, setName] = useState("Alice");
  const [age, setAge] = useState(25);

  return (
    <div>
      <p>{name}</p>
      <p>{age}</p>
    </div>
  );
}
```

Conceptually, React associates Hook calls in their execution order:

```text
Component: Example

First Hook  → name state
Second Hook → age state
```

If Hook calls become conditional, their order can change between renders.

**Incorrect example:**

```jsx
function Example({ showAge }) {
  const [name, setName] = useState("Alice");

  if (showAge) {
    const [age, setAge] = useState(25);
  }

  const [email, setEmail] = useState("");

  return <p>{name}</p>;
}
```

When `showAge` changes, the Hook execution order changes.

This violates the Rules of Hooks.

The solution is to call Hooks unconditionally at the top level or move independent stateful logic into a separate component.

# 🗁 Hooks Must Not Be Called in Event Handlers

Event handlers execute in response to user interactions.

Hooks must be called during the rendering of a component or custom Hook, not inside an event handler.

**Incorrect:**

```jsx
function Counter() {
  function handleClick() {
    const [count, setCount] = useState(0);
  }

  return <button onClick={handleClick}>Click</button>;
}
```

**Correct:**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount((previousCount) => previousCount + 1);
  }

  return (
    <button onClick={handleClick}>
      Count: {count}
    </button>
  );
}
```

Call the Hook at the top level and use its returned values inside event handlers.

# 🗁 Built-in Hooks

React provides several built-in Hooks for different purposes.

**State Hooks**

Used for managing component state.

```jsx
const [count, setCount] = useState(0);
```

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

**Context Hook**

Used to read values from React Context.

```jsx
const theme = useContext(ThemeContext);
```

**Ref Hooks**

Used to maintain references and mutable values.

```jsx
const inputRef = useRef(null);
```

**Effect Hooks**

Used to synchronize components with external systems.

```jsx
useEffect(() => {
  document.title = "React Application";
}, []);
```

**Performance Hooks**

Used for specific performance optimizations.

```jsx
const result = useMemo(() => calculateValue(data), [data]);
```

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

**Other Hooks**

React also provides Hooks for additional capabilities, including:

* `useId`
* `useTransition`
* `useDeferredValue`
* `useSyncExternalStore`
* `useImperativeHandle`
* `useLayoutEffect`
* `useInsertionEffect`
* `useDebugValue`
* `useActionState`
* `useOptimistic`

These Hooks have specialized purposes and are covered where relevant in the curriculum.

# 🗁 Custom Hooks

A custom Hook is a JavaScript function that uses React Hooks to encapsulate and reuse stateful logic.

Custom Hooks must start with the `use` naming convention.

**Example:**

```jsx
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount((previousCount) => previousCount + 1);
  }

  function decrement() {
    setCount((previousCount) => previousCount - 1);
  }

  function reset() {
    setCount(initialValue);
  }

  return {
    count,
    increment,
    decrement,
    reset,
  };
}
```

A component can use the custom Hook:

```jsx
function Counter() {
  const {
    count,
    increment,
    decrement,
    reset,
  } = useCounter(10);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={increment}>Increment</button>
      <button onClick={decrement}>Decrement</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

Custom Hooks share logic, not state instances.

Each component calling `useCounter()` receives its own independent Hook state unless the custom Hook explicitly connects to shared state through Context or another shared mechanism.

# 🗁 Hooks and Component Reusability

Hooks make it possible to extract behavior from components.

Without custom Hooks, similar logic might be duplicated across several components.

For example, multiple components may need browser window dimensions.

A custom Hook can encapsulate that behavior:

```jsx
import { useEffect, useState } from "react";

function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return width;
}
```

Components can reuse the Hook:

```jsx
function ResponsiveLayout() {
  const width = useWindowWidth();

  return (
    <p>
      {width < 768 ? "Mobile Layout" : "Desktop Layout"}
    </p>
  );
}
```

In server-rendered applications, browser globals such as `window` should not be accessed during server rendering. Initialize browser-dependent values safely in an effect or use an appropriate external-store subscription.

# 🗁 Hooks and Lifecycle Behavior

Hooks allow function components to perform work associated with different stages of component behavior.

Class components traditionally use lifecycle methods such as:

| Class lifecycle method | Common Hook-related approach |
| --- | --- |
| `componentDidMount` | Sometimes `useEffect` |
| `componentDidUpdate` | Sometimes `useEffect` |
| `componentWillUnmount` | Effect cleanup |
| `shouldComponentUpdate` | Sometimes `memo` |
| `getSnapshotBeforeUpdate` | Sometimes `useLayoutEffect` |

These are conceptual comparisons, not exact one-to-one replacements.

For example, `useEffect` is primarily intended for synchronizing with external systems rather than reproducing class lifecycle methods mechanically.

# 🗁 Hooks and React Rendering

Hooks are connected to React's rendering process.

When React renders a function component, the component executes and its Hook calls provide the values associated with that render.

For example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

The general process is:

```text
Initial Render
      |
      v
Component Executes
      |
      v
Hook Values Are Read
      |
      v
UI Is Calculated
      |
      v
React Commits UI
      |
      v
User Interaction
      |
      v
State Update Requested
      |
      v
Component Renders Again
```

Hooks provide access to React-managed capabilities during this process.

# 🗁 Hook Naming Convention

React custom Hooks should begin with the `use` prefix followed by a descriptive name.

**Good names:**

```jsx
useAuth()
useCounter()
useWindowWidth()
useLocalStorage()
useFetchUsers()
useForm()
```

**Poor names:**

```jsx
getAuth()
counter()
windowWidth()
fetchUsers()
```

The `use` prefix communicates that the function follows Hook rules and may use React Hook functionality.

It also helps React's linting tools identify Hook usage.

# 🗁 React Hooks Linting

The official React Hooks linting rules help detect incorrect Hook usage and common mistakes.

Install the recommended React Hooks ESLint plugin through your project's linting configuration.

The plugin provides rules such as:

* `rules-of-hooks`
* `exhaustive-deps`

**Example of a Hook order problem:**

```jsx
function Example({ enabled }) {
  if (enabled) {
    useEffect(() => {
      console.log("Enabled");
    }, []);
  }

  return <p>Example</p>;
}
```

The `rules-of-hooks` rule detects this conditional Hook call.

**Example of a dependency problem:**

```jsx
function Example({ userId }) {
  useEffect(() => {
    console.log(userId);
  }, []);

  return <p>User: {userId}</p>;
}
```

The effect uses `userId` but does not include it in the dependency array.

The `exhaustive-deps` rule can identify this missing dependency.

Correct implementation:

```jsx
function Example({ userId }) {
  useEffect(() => {
    console.log(userId);
  }, [userId]);

  return <p>User: {userId}</p>;
}
```

Linting helps maintain predictable Hook behavior and catches issues before they become difficult to debug.

# 🗁 Common Hook Mistakes

**Calling Hooks conditionally**

Hooks must maintain a consistent call order.

**Calling Hooks inside loops**

Loop execution can change the number and order of Hook calls.

**Calling Hooks inside ordinary functions**

Hooks should be called from function components or custom Hooks.

**Using incorrect custom Hook names**

Custom Hooks should begin with `use`.

**Treating custom Hooks as shared state containers**

Custom Hooks share reusable logic. Their internal state is independent for each component instance unless they connect to a shared state source.

**Ignoring effect dependencies**

Effects should declare the reactive values they use, following React's dependency rules.

**Using effects for everything**

Not every calculation or interaction requires an effect. Use rendering logic for calculations and event handlers for user interactions.

# 🗁 Best Practices

* Prefer function components with Hooks for modern React development.
* Call Hooks only at the top level.
* Call Hooks only from function components or custom Hooks.
* Follow consistent Hook naming conventions.
* Keep custom Hooks focused on reusable behavior.
* Avoid unnecessary effects.
* Include correct effect dependencies.
* Use the official React Hooks linting rules.
* Keep state ownership clear.
* Do not use Hooks to replace every architectural pattern.
* Choose the appropriate Hook for each responsibility.

# 🗁 Practical Exercises

**Exercise: Built-in Hooks Identification**

Identify the purpose of:

* `useState`
* `useEffect`
* `useRef`
* `useContext`
* `useReducer`
* `useMemo`
* `useCallback`

Write one practical example for each.

**Exercise: Rules of Hooks**

Review several components containing:

* Conditional Hook calls.
* Hooks inside loops.
* Hooks inside event handlers.
* Hooks inside ordinary functions.

Identify and correct every violation.

**Exercise: Custom Counter Hook**

Create a custom `useCounter` Hook supporting:

* Increment.
* Decrement.
* Reset.
* Custom initial value.

Use it in two separate components and verify that their state is independent.

**Exercise: Window Width Hook**

Create a custom Hook that tracks the browser window width.

Use an effect to subscribe to the resize event and clean up the event listener.

**Exercise: Hook Dependency Analysis**

Create components with effects that use props and state.

Identify the reactive dependencies and correct missing dependency problems.

**Exercise: Refactoring**

Find duplicated stateful logic in multiple components.

Extract the reusable logic into a custom Hook.

# 🗁 Key Takeaways

* Hooks are React functions that provide access to React capabilities in function components.
* They support state, effects, context, references, and performance optimizations.
* Hooks reduce the need for class-based component logic.
* Hooks must follow consistent call-order rules.
* Call Hooks only at the top level of function components or custom Hooks.
* Custom Hooks encapsulate and reuse stateful logic.
* Custom Hooks share logic, not automatically shared state.
* Different Hooks solve different problems.
* Effects are intended for synchronization with external systems.
* React Hooks linting rules help prevent common mistakes.
* Understanding Hooks is fundamental to modern React development.
