# Strict Mode

React Strict Mode is a development tool that helps identify potential problems in React applications.

It enables additional checks that help developers detect:

* Impure rendering logic.
* Missing effect cleanup.
* Missing ref callback cleanup.
* Deprecated API usage.
* Unexpected component lifecycle behavior.

Strict Mode does not introduce a new rendering architecture or change how application features are supposed to work.

Instead, it helps developers identify code that may behave incorrectly under React's rendering and lifecycle behavior.

# 🗁 What Is React Strict Mode?

`StrictMode` is a built-in React component that enables additional development checks for its descendants.

It is imported from React.

```jsx
import { StrictMode } from "react";

function App() {
  return (
    <StrictMode>
      <h1>Hello React</h1>
    </StrictMode>
  );
}

export default App;
```

Strict Mode does not render an additional DOM element.

It is a development-only wrapper that helps React detect potential issues.

# 🗁 Enabling Strict Mode

The recommended approach is to wrap the application at its root.

Example using `createRoot()`:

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

Now Strict Mode checks apply to the application components inside the wrapper.

You can also enable Strict Mode around a particular section of the application.

```jsx
import { StrictMode } from "react";

function App() {
  return (
    <div>
      <h1>My Application</h1>

      <StrictMode>
        <Dashboard />
        <UserProfile />
      </StrictMode>
    </div>
  );
}
```

Only the wrapped subtree receives these additional checks.

For most applications, enabling Strict Mode at the root is recommended.

# 🗁 Strict Mode Is Development-Only

Strict Mode's additional checks are enabled in development.

They do not run as additional production checks.

For example:

```jsx
import { StrictMode } from "react";

function App() {
  return (
    <StrictMode>
      <Dashboard />
    </StrictMode>
  );
}
```

In development, React may intentionally invoke certain logic more than once to identify problems.

In production, these extra development checks are not performed.

This distinction is important when comparing console output between development and production builds.

# 🗁 Detecting Impure Rendering

React expects component rendering to be pure.

A component should calculate its output without modifying external values or producing side effects.

Consider this incorrect example:

```jsx
let total = 0;

function Product({ price }) {
  total += price;

  return <p>Price: ${price}</p>;
}
```

Every render modifies the external `total` variable.

If React invokes the component multiple times, the value changes unexpectedly.

Strict Mode helps expose this type of problem by invoking rendering logic more than once in development.

Better:

```jsx
function Product({ price }) {
  return <p>Price: ${price}</p>;
}
```

If a total is needed, calculate it from the actual product data:

```jsx
function ProductSummary({ products }) {
  const total = products.reduce(
    (sum, product) => sum + product.price,
    0
  );

  return <p>Total: ${total}</p>;
}
```

This calculation is pure because it does not mutate the original data or an external variable.

# 🗁 Detecting Impure State Updaters

State updater functions should also be pure.

Incorrect:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((previous) => {
      console.log("Updating count");

      return previous + 1;
    });
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

Logging inside an updater is a side effect.

Strict Mode may invoke updater functions more than once in development to help detect impurity.

Better:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    console.log("Increment requested");

    setCount((previous) => previous + 1);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

The updater now performs only the calculation.

Side effects belong in the event handler or an appropriate effect.

# 🗁 Detecting Missing Effect Cleanup

One of the most important Strict Mode checks concerns effects.

Effects often connect React components to external systems.

Examples include:

* Browser event listeners.
* Timers.
* WebSocket connections.
* Subscriptions.
* Third-party libraries.

When a component is removed, these external resources may need cleanup.

Consider an incorrect effect:

```jsx
import { useEffect } from "react";

function WindowTracker() {
  useEffect(() => {
    function handleResize() {
      console.log(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);
  }, []);

  return <h1>Window Tracker</h1>;
}
```

The event listener is registered, but it is never removed.

If the component is mounted and unmounted repeatedly, unnecessary listeners may accumulate.

Better:

```jsx
import { useEffect } from "react";

function WindowTracker() {
  useEffect(() => {
    function handleResize() {
      console.log(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return <h1>Window Tracker</h1>;
}
```

The cleanup function removes the event listener.

# 🗁 Strict Mode Effect Behavior

When Strict Mode is enabled at the application root, React performs an additional development-only setup and cleanup cycle for effects during initial mounting.

Conceptually:

```text
Component mounts
       |
       v
Effect setup
       |
       v
Effect cleanup
       |
       v
Effect setup again
```

This helps verify that an effect can correctly clean up and restart.

For example:

```jsx
import { useEffect } from "react";

function Example() {
  useEffect(() => {
    console.log("Effect setup");

    return () => {
      console.log("Effect cleanup");
    };
  }, []);

  return <h1>Strict Mode Example</h1>;
}
```

In development with root-level Strict Mode, the console can show:

```text
Effect setup
Effect cleanup
Effect setup
```

This is intentional.

It does not mean React is randomly mounting the component multiple times in production.

The goal is to expose effects that depend on being executed exactly once.

# 🗁 Effects Should Support Setup and Cleanup

An effect should establish a connection and provide a corresponding cleanup operation when necessary.

Example with an event listener:

```jsx
import { useEffect, useState } from "react";

function WindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    function updateWidth() {
      setWidth(window.innerWidth);
    }

    window.addEventListener("resize", updateWidth);

    return () => {
      window.removeEventListener("resize", updateWidth);
    };
  }, []);

  return <p>Window width: {width}px</p>;
}
```

The effect:

* Registers the event listener.
* Updates the state when the window resizes.
* Removes the listener during cleanup.

This makes the effect safe to restart.

# 🗁 Detecting Missing Ref Callback Cleanup

React also uses Strict Mode to help detect problems with callback refs.

A callback ref receives a DOM element when React attaches it.

When the element is removed, the callback ref must release any resources it manages.

Example:

```jsx
function Input() {
  return (
    <input
      ref={(element) => {
        console.log("Attached:", element);
      }}
    />
  );
}
```

Modern React supports returning a cleanup function from a callback ref.

```jsx
function Input() {
  return (
    <input
      ref={(element) => {
        console.log("Attached:", element);

        return () => {
          console.log("Detached:", element);
        };
      }}
    />
  );
}
```

This allows the callback ref to clean up resources when the ref is detached.

Strict Mode performs additional development checks on callback refs to help reveal missing cleanup.

# 🗁 Detecting Deprecated APIs

React evolves over time.

Some older APIs become deprecated or are replaced by newer approaches.

Strict Mode helps identify certain outdated APIs and patterns.

Examples include:

* Legacy class component lifecycle methods.
* Legacy context APIs.
* Deprecated string refs.
* Other APIs that React has marked for migration.

For example, older class components sometimes used lifecycle methods such as:

```jsx
class Example extends React.Component {
  componentWillMount() {
    // Legacy lifecycle logic
  }

  render() {
    return <h1>Hello</h1>;
  }
}
```

Modern React code should generally use supported lifecycle methods or function components with appropriate hooks.

Strict Mode warnings help identify code that may need updating.

# 🗁 Strict Mode with Class Components

Strict Mode also checks class component behavior.

For example:

```jsx
import { Component } from "react";

class Counter extends Component {
  state = {
    count: 0,
  };

  render() {
    return (
      <button
        onClick={() =>
          this.setState((previous) => ({
            count: previous.count + 1,
          }))
        }
      >
        Count: {this.state.count}
      </button>
    );
  }
}
```

Strict Mode can expose unsafe lifecycle patterns and impure rendering behavior in class components.

Although function components and hooks are common in modern React applications, Strict Mode is relevant to both component styles.

# 🗁 Strict Mode and Network Requests

Developers sometimes notice that a network request appears twice in development.

This can happen when an effect performs a request and Strict Mode runs an additional setup and cleanup cycle.

Example:

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function loadUsers() {
      const response = await fetch("/api/users");
      const data = await response.json();

      setUsers(data);
    }

    loadUsers();
  }, []);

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

The effect does not provide cleanup for the request.

A better approach uses `AbortController`:

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const response = await fetch("/api/users", {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Failed to load users");
        }

        const data = await response.json();

        setUsers(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    loadUsers();

    return () => {
      controller.abort();
    };
  }, []);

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

When React cleans up the effect, the request is aborted when possible.

This prevents an obsolete request from continuing unnecessarily.

However, aborting a request does not guarantee that a server-side operation was never received or processed.

For operations that change server data, use appropriate request semantics and idempotency strategies rather than relying on effect execution frequency.

# 🗁 Why Disabling Strict Mode Is Not the Solution

A common reaction to repeated development logs or network requests is to remove Strict Mode.

This hides the symptoms without necessarily fixing the underlying issue.

For example:

```jsx
createRoot(document.getElementById("root")).render(
  <App />
);
```

Removing Strict Mode disables its additional checks.

However, it does not automatically fix:

* Missing cleanup.
* Impure components.
* Unstable component identities.
* Incorrect effect dependencies.
* Resource leaks.

The better approach is to understand why the extra execution exposes a problem and correct the implementation.

# 🗁 Strict Mode at Different Tree Levels

Strict Mode can be applied to the whole application or to a specific subtree.

Root-level usage:

```jsx
import { StrictMode } from "react";

function AppRoot() {
  return (
    <StrictMode>
      <App />
    </StrictMode>
  );
}
```

Subtree usage:

```jsx
import { StrictMode } from "react";

function App() {
  return (
    <div>
      <Header />

      <StrictMode>
        <Dashboard />
        <Settings />
      </StrictMode>

      <Footer />
    </div>
  );
}
```

There is an important distinction: when Strict Mode is enabled only below the root, React does not perform every initial effect behavior that could produce an impossible parent-child lifecycle sequence.

For consistent application-wide checks, root-level Strict Mode is generally preferable.

# 🗁 Common Strict Mode Misunderstandings

| Misunderstanding | Actual behavior |
| --- | --- |
| Strict Mode creates extra DOM elements | It does not add DOM elements |
| Strict Mode runs additional checks in production | Its additional checks are development-only |
| Every component always renders exactly twice | The exact behavior depends on the check and context |
| Repeated effect execution is a React bug | It helps reveal effects that cannot safely restart |
| Strict Mode is only for function components | It also checks class component behavior |
| Removing Strict Mode fixes missing cleanup | It only removes the additional development checks |
| Every repeated network request is harmless | Requests can have real server-side consequences |
| Strict Mode is a performance optimization | Its primary purpose is detecting potential problems |

# 🗁 Best Practices

* Enable Strict Mode at the application root.
* Keep rendering logic pure.
* Avoid side effects during rendering.
* Provide cleanup for subscriptions and event listeners.
* Make effects safe to restart.
* Clean up timers and external resources.
* Use callback ref cleanup when managing external resources.
* Avoid relying on effects executing exactly once.
* Handle aborted network requests correctly.
* Use supported React APIs.
* Investigate warnings instead of hiding them.
* Test application behavior in both development and production builds.

# 🗁 Practice Exercises

**Exercise: Enable Strict Mode**

Create a React application.

Requirements:

* Wrap the application in `StrictMode`.
* Add a component that logs during rendering.
* Observe development console output.
* Compare behavior with Strict Mode disabled.

**Exercise: Detect Impure Rendering**

Create a component that modifies an external variable during rendering.

Requirements:

* Observe the result in Strict Mode.
* Identify why repeated execution changes the output.
* Refactor the component to remain pure.

**Exercise: Effect Cleanup**

Create a window resize listener.

Requirements:

* Register the event listener inside `useEffect`.
* Add a cleanup function.
* Observe setup and cleanup behavior.
* Verify that listeners do not accumulate.

**Exercise: Timer Cleanup**

Create a timer component.

Requirements:

* Start an interval inside an effect.
* Update a counter periodically.
* Clear the interval during cleanup.
* Test mounting and unmounting.
* Verify that only one active timer remains.

**Exercise: Callback Ref Cleanup**

Create a component that uses a callback ref.

Requirements:

* Observe when the DOM element is attached.
* Return a cleanup function.
* Observe detachment.
* Test the behavior in Strict Mode.

**Exercise: Fetch Cleanup**

Create a component that fetches API data.

Requirements:

* Use `fetch()`.
* Implement `AbortController`.
* Handle aborted requests.
* Handle other errors.
* Observe effect setup and cleanup in development.

**Exercise: Deprecated API Investigation**

Explore an older React component implementation.

Requirements:

* Identify deprecated APIs or lifecycle patterns.
* Observe relevant Strict Mode warnings.
* Refactor the component using supported React patterns.

# 🗁 Key Takeaways

* Strict Mode is a development-only tool for identifying potential React problems.
* It does not create additional DOM elements.
* It helps detect impure rendering logic.
* It performs additional development checks on state updater functions.
* It helps expose missing effect cleanup.
* It performs additional checks on callback refs.
* It helps identify deprecated APIs.
* Root-level Strict Mode performs additional effect setup and cleanup checks.
* Repeated development execution is intentional.
* Effects should be designed to clean up and restart correctly.
* Network operations should handle cancellation and server-side side effects appropriately.
* Disabling Strict Mode hides additional checks rather than fixing underlying problems.
* Enabling Strict Mode helps make React applications more predictable and maintainable.
