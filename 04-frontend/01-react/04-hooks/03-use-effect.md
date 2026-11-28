# React useEffect Hook

The `useEffect` Hook allows function components to synchronize with external systems.

External systems include:

* Browser APIs.
* DOM event listeners.
* Timers and intervals.
* Network connections.
* WebSocket connections.
* Third-party libraries.
* Browser document properties.
* Subscriptions.

`useEffect` is particularly useful when a component needs to perform work after React commits changes to the DOM.

It also provides a cleanup mechanism for releasing resources when an effect is no longer needed.

# 🗁 What Is useEffect?

`useEffect` is a built-in React Hook that lets you synchronize a component with an external system.

**Basic syntax:**

```jsx
import { useEffect } from "react";

useEffect(() => {
  // Synchronization logic

  return () => {
    // Cleanup logic
  };
}, [dependencies]);
```

The Hook accepts two arguments:

| Argument | Description |
| --- | --- |
| Setup function | Contains the synchronization logic |
| Dependency array | Determines when React must re-synchronize the effect |

The setup function may optionally return a cleanup function.

**Example:**

```jsx
import { useEffect } from "react";

function PageTitle() {
  useEffect(() => {
    document.title = "React Application";
  }, []);

  return <h1>Welcome</h1>;
}
```

In this example:

* React renders the component.
* React commits the UI.
* The effect updates the browser document title.
* The empty dependency array indicates that the effect has no reactive dependencies.

# 🗁 Why useEffect Is Needed

React components primarily describe what the UI should look like for the current props and state.

However, applications frequently need to interact with systems outside React.

For example:

* Subscribe to browser events.
* Start a timer.
* Connect to a WebSocket.
* Synchronize a document title.
* Subscribe to an external data source.

These operations are not simply UI calculations.

`useEffect` provides a mechanism for synchronizing these external systems with the component's lifecycle.

**Example without an effect:**

```jsx
function PageTitle() {
  document.title = "React Application";

  return <h1>Welcome</h1>;
}
```

This directly modifies an external system during rendering.

Rendering should remain free of side effects because React may render components more than once or abandon a render before committing it.

**Using useEffect:**

```jsx
import { useEffect } from "react";

function PageTitle() {
  useEffect(() => {
    document.title = "React Application";
  }, []);

  return <h1>Welcome</h1>;
}
```

The external synchronization happens after React commits the component.

# 🗁 How useEffect Works

The general process is:

```text
Component Render
       |
       v
React Commits UI
       |
       v
Effect Setup Runs
       |
       v
External System Synchronizes
       |
       v
Dependencies Change?
       |
       +---- Yes ----> Cleanup Previous Effect
       |                         |
       |                         v
       |                  Run New Setup
       |
       +---- No -----> Continue
```

When the component is removed, React runs the cleanup function for the active effect.

An effect is not simply a component lifecycle callback. It describes how to start and stop synchronization with an external system.

# 🗁 useEffect Without a Dependency Array

When the dependency array is omitted, the effect runs after every committed render.

**Example:**

```jsx
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Component rendered");
  });

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}
```

The effect runs after the initial commit and after every subsequent commit caused by rendering this component.

Use this form only when synchronization genuinely needs to happen after every commit.

# 🗁 useEffect With an Empty Dependency Array

An empty dependency array means the effect has no reactive dependencies.

**Example:**

```jsx
import { useEffect } from "react";

function Welcome() {
  useEffect(() => {
    console.log("Component committed");

    return () => {
      console.log("Cleanup");
    };
  }, []);

  return <h1>Welcome</h1>;
}
```

The effect setup runs after the initial commit.

Its cleanup runs when the component is removed.

In development Strict Mode, React may perform an additional setup and cleanup cycle to help detect incorrect effect behavior.

Therefore, an empty dependency array should not be interpreted as an unconditional guarantee that the setup function executes exactly once in every environment.

# 🗁 useEffect With Dependencies

A dependency array tells React which reactive values the effect uses.

React compares each dependency with its previous value using `Object.is`.

When a dependency changes, React runs the previous cleanup function and then executes the new setup function.

**Example:**

```jsx
import { useEffect, useState } from "react";

function UserProfile() {
  const [userId, setUserId] = useState(1);

  useEffect(() => {
    console.log("Current user:", userId);
  }, [userId]);

  return (
    <div>
      <p>User ID: {userId}</p>

      <button onClick={() => setUserId((id) => id + 1)}>
        Next User
      </button>
    </div>
  );
}
```

The effect runs:

* After the initial commit.
* Whenever `userId` changes.

It does not run merely because the component renders again with the same `userId`.

# 🗁 Dependency Array Comparison

The three common dependency configurations behave differently.

| Dependency configuration | Behavior |
| --- | --- |
| No dependency array | After every committed render |
| `[]` | After initial commit, with development Strict Mode behavior considered |
| `[value]` | After initial commit and when `value` changes |

**Examples:**

```jsx
// After every committed render
useEffect(() => {
  console.log("Rendered");
});
```

```jsx
// No reactive dependencies
useEffect(() => {
  console.log("Mounted");
}, []);
```

```jsx
// When count changes
useEffect(() => {
  console.log(count);
}, [count]);
```

The dependency array must have a constant number of items and should be written inline.

# 🗁 Effect Cleanup Function

The cleanup function releases resources created by the effect.

It is returned from the setup function.

**Syntax:**

```jsx
useEffect(() => {
  // Setup

  return () => {
    // Cleanup
  };
}, [dependencies]);
```

React runs cleanup:

* Before re-running an effect whose dependencies have changed.
* When the component is removed.
* During the additional development Strict Mode setup and cleanup cycle.

**Example:**

```jsx
import { useEffect } from "react";

function WindowResize() {
  useEffect(() => {
    function handleResize() {
      console.log(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return <h1>Resize the browser window</h1>;
}
```

The effect registers a resize listener.

The cleanup removes that exact listener.

Without cleanup, repeated subscriptions can cause duplicate event handling and unnecessary resource usage.

# 🗁 Synchronizing With Browser Events

Browser events are a common use case for effects.

**Example: Track window width**

```jsx
import { useEffect, useState } from "react";

function WindowWidth() {
  const [width, setWidth] = useState(0);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    handleResize();

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return <p>Window width: {width}px</p>;
}
```

This implementation:

* Reads the initial browser width after mounting.
* Subscribes to resize events.
* Updates the state when the browser is resized.
* Removes the event listener during cleanup.

Initializing with `0` also avoids reading `window` during server rendering.

# 🗁 Synchronizing With Timers

Effects can manage timers such as `setInterval` and `setTimeout`.

**Example: Digital counter**

```jsx
import { useEffect, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const intervalId = setInterval(() => {
      setSeconds((previousSeconds) => previousSeconds + 1);
    }, 1000);

    return () => {
      clearInterval(intervalId);
    };
  }, []);

  return <h1>Elapsed: {seconds}s</h1>;
}
```

The effect:

* Starts an interval.
* Updates the counter every second.
* Clears the interval when the component is removed.

Using a functional state update avoids capturing an outdated `seconds` value.

# 🗁 Synchronizing With Network Requests

Effects can perform network requests when a component needs to synchronize with remote data.

**Example: Fetch a user**

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUser() {
      setLoading(true);
      setError(null);

      try {
        const response = await fetch(
          `https://jsonplaceholder.typicode.com/users/${userId}`,
          {
            signal: controller.signal,
          }
        );

        if (!response.ok) {
          throw new Error("Failed to fetch user");
        }

        const data = await response.json();

        setUser(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          setError(error.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchUser();

    return () => {
      controller.abort();
    };
  }, [userId]);

  if (loading) {
    return <p>Loading user...</p>;
  }

  if (error) {
    return <p>Error: {error}</p>;
  }

  return <h2>{user?.name}</h2>;
}
```

This example:

* Fetches user data based on `userId`.
* Re-fetches when `userId` changes.
* Aborts the previous request during cleanup.
* Tracks loading and error states.

For production applications, dedicated data-fetching solutions are often preferable because they can provide caching, deduplication, retries, and request coordination.

# 🗁 Preventing Race Conditions

When multiple asynchronous requests are triggered, an older request may finish after a newer request.

This can cause stale data to overwrite newer data.

Consider a component that fetches user information whenever `userId` changes.

If the request for user 1 takes longer than the request for user 2, the response for user 1 could arrive last.

An `AbortController` helps cancel outdated requests when the effect is cleaned up.

Another approach is an ignore flag:

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    let ignore = false;

    async function fetchUser() {
      const response = await fetch(
        `https://jsonplaceholder.typicode.com/users/${userId}`
      );

      const data = await response.json();

      if (!ignore) {
        setUser(data);
      }
    }

    fetchUser();

    return () => {
      ignore = true;
    };
  }, [userId]);

  return <h2>{user?.name ?? "Loading..."}</h2>;
}
```

The cleanup prevents an outdated request from updating the component's state.

For real applications, also handle failed responses and network errors.

# 🗁 Effect Dependencies and Closures

An effect captures values from the render in which its setup function was created.

This behavior comes from JavaScript closures.

Consider:

```jsx
import { useEffect, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const intervalId = setInterval(() => {
      console.log(count);
    }, 1000);

    return () => {
      clearInterval(intervalId);
    };
  }, []);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}
```

The effect captures the initial `count` value.

Because the dependency array is empty, the effect does not re-synchronize when `count` changes.

The interval continues logging the captured value.

One solution is to include `count` as a dependency:

```jsx
useEffect(() => {
  const intervalId = setInterval(() => {
    console.log(count);
  }, 1000);

  return () => {
    clearInterval(intervalId);
  };
}, [count]);
```

Another solution is to use a functional updater when the effect needs to update state based on its previous value.

Choose the solution according to the synchronization requirement.

# 🗁 Understanding Effect Dependencies

Every reactive value used inside an effect should generally be included in its dependency array.

Reactive values include:

* Props.
* State.
* Variables declared inside the component.
* Functions declared inside the component.

**Example:**

```jsx
function UserProfile({ userId }) {
  const [name, setName] = useState("");

  useEffect(() => {
    console.log(userId, name);
  }, [userId, name]);

  return <p>{name}</p>;
}
```

Both `userId` and `name` are dependencies.

Values that do not change between renders, such as imported functions and module-level constants, generally do not need to be included.

React's `exhaustive-deps` lint rule helps identify missing dependencies.

Do not suppress dependency warnings simply to prevent an effect from running.

Instead, restructure the effect so its dependencies represent the actual synchronization requirements.

# 🗁 Avoiding Unnecessary Effects

Not every operation belongs inside `useEffect`.

Effects are intended for synchronizing with external systems.

Calculations based entirely on existing props and state usually belong directly in rendering.

**Unnecessary effect:**

```jsx
function ShoppingCart() {
  const [price, setPrice] = useState(100);
  const [quantity, setQuantity] = useState(2);
  const [total, setTotal] = useState(200);

  useEffect(() => {
    setTotal(price * quantity);
  }, [price, quantity]);

  return <h2>Total: {total}</h2>;
}
```

The `total` value is derived from other state values.

It does not need separate state or an effect.

**Better approach:**

```jsx
function ShoppingCart() {
  const [price, setPrice] = useState(100);
  const [quantity, setQuantity] = useState(2);

  const total = price * quantity;

  return <h2>Total: {total}</h2>;
}
```

This avoids an unnecessary render cycle and keeps the data model simpler.

# 🗁 useEffect vs Event Handlers

Use effects for synchronization caused by rendering and reactive values.

Use event handlers for operations caused by specific user interactions.

**Unnecessary effect:**

```jsx
function LoginButton() {
  const [shouldLogin, setShouldLogin] = useState(false);

  useEffect(() => {
    if (shouldLogin) {
      console.log("Login requested");
    }
  }, [shouldLogin]);

  return (
    <button onClick={() => setShouldLogin(true)}>
      Login
    </button>
  );
}
```

The login action is directly caused by a button click.

**Better approach:**

```jsx
function LoginButton() {
  function handleLogin() {
    console.log("Login requested");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}
```

This keeps interaction logic in the event handler instead of introducing unnecessary state and effects.

# 🗁 useEffect vs useLayoutEffect

Both Hooks allow function components to synchronize with external systems, but their timing differs.

| Feature | `useEffect` | `useLayoutEffect` |
| --- | --- | --- |
| Timing | After commit, generally after browser paint | After DOM mutations and before browser paint |
| Main purpose | External synchronization | Layout measurement and visual correction |
| Blocks painting | Generally does not | Can block browser painting |
| Typical usage | Subscriptions, requests, document synchronization | Measuring elements, preventing visual layout flicker |

**useEffect example:**

```jsx
useEffect(() => {
  console.log("Effect executed");
}, []);
```

**useLayoutEffect example:**

```jsx
import { useLayoutEffect, useRef } from "react";

function Tooltip() {
  const tooltipRef = useRef(null);

  useLayoutEffect(() => {
    const height = tooltipRef.current?.getBoundingClientRect().height;

    console.log("Tooltip height:", height);
  }, []);

  return <div ref={tooltipRef}>Tooltip content</div>;
}
```

Use `useLayoutEffect` only when work must happen before the browser paints the updated screen.

Prefer `useEffect` for ordinary synchronization.

# 🗁 useEffect and Strict Mode

React Strict Mode helps identify potential problems during development.

When Strict Mode is enabled, React may run an additional effect setup and cleanup cycle during initial development mounting.

**Example:**

```jsx
import { StrictMode, useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Setup");

    return () => {
      console.log("Cleanup");
    };
  }, []);

  return <h1>Hello React</h1>;
}

export default function Root() {
  return (
    <StrictMode>
      <App />
    </StrictMode>
  );
}
```

A development console may show:

```text
Setup
Cleanup
Setup
```

This behavior helps verify that effects correctly clean up resources.

The extra development cycle is not the same as a production remount.

A correctly implemented effect should tolerate setup and cleanup being repeated.

Do not use arbitrary flags or workarounds to suppress this behavior. Make setup and cleanup symmetrical.

# 🗁 Common useEffect Mistakes

**Missing dependencies**

An effect may use outdated values when reactive dependencies are missing.

**Incorrect dependency arrays**

An empty array should not be used simply to force an effect to execute once.

**Missing cleanup**

Event listeners, timers, subscriptions, and connections may remain active after they are no longer needed.

**Direct side effects during rendering**

External synchronization should not happen directly inside the component's render body.

**Using effects for derived values**

Calculate values from props and state during rendering instead of storing redundant state.

**Using effects for user interactions**

Handle direct user actions inside event handlers.

**Infinite effect loops**

An effect that updates a dependency on every execution can repeatedly trigger itself.

Example:

```jsx
function Example() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    setCount(count + 1);
  }, [count]);

  return <p>{count}</p>;
}
```

The effect updates `count`, which causes another render and another effect execution.

Avoid unnecessary state updates inside effects.

**Incorrect cleanup**

Cleanup should release the resource created by the corresponding setup.

# 🗁 Best Practices

* Use `useEffect` for synchronization with external systems.
* Keep effect responsibilities focused.
* Include all required reactive dependencies.
* Return cleanup functions for subscriptions, timers, and event listeners.
* Use functional state updates when appropriate.
* Handle asynchronous errors.
* Prevent outdated asynchronous requests from updating state.
* Prefer event handlers for interaction-driven logic.
* Avoid effects for values that can be calculated during rendering.
* Prefer `useEffect` over `useLayoutEffect` unless pre-paint synchronization is necessary.
* Keep development Strict Mode enabled to identify effect problems.
* Consider dedicated data-fetching libraries for complex server-state requirements.

# 🗁 Practical Exercises

**Exercise: Document Title**

Create a component that updates the browser document title whenever a counter changes.

**Exercise: Window Resize**

Create a component that tracks browser width and height using resize events.

Make sure to remove the event listener during cleanup.

**Exercise: Digital Timer**

Create a timer that increments every second.

Clear the interval when the component is removed.

**Exercise: User Fetching**

Fetch user information based on a dynamic `userId` prop.

Include loading and error states.

**Exercise: Request Cancellation**

Implement request cancellation with `AbortController`.

Verify that outdated requests cannot overwrite newer results.

**Exercise: Event Subscription**

Subscribe to a browser event and clean up the subscription correctly.

**Exercise: Dependency Analysis**

Create effects that use multiple props and state values.

Identify every required dependency and verify the behavior when each value changes.

**Exercise: Remove Unnecessary Effects**

Find components that use effects to calculate derived values.

Refactor them to calculate those values directly during rendering.

# 🗁 Key Takeaways

* `useEffect` synchronizes components with external systems.
* Effects run after React commits UI changes.
* Dependency arrays determine when effects need to re-synchronize.
* Missing dependency arrays cause effects to run after every committed render.
* Empty dependency arrays indicate no reactive dependencies.
* Cleanup functions release resources and prevent unwanted subscriptions.
* Effects capture values from the render in which they are created.
* Functional state updates can help avoid stale state when updating values.
* Asynchronous effects should handle cancellation or outdated responses.
* Effects should not replace event handlers or ordinary calculations.
* `useLayoutEffect` is available for synchronization that must happen before browser paint.
* React Strict Mode helps identify effects that do not clean up correctly.
