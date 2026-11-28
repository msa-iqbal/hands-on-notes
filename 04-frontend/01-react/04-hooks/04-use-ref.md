# React useRef Hook

The `useRef` Hook is a built-in React Hook that allows function components to retain a mutable value between renders without triggering a re-render when that value changes.

It is commonly used for:

* Accessing DOM elements.
* Managing input focus.
* Storing timer and interval IDs.
* Keeping mutable values between renders.
* Integrating with third-party libraries.
* Tracking previous values.
* Managing imperative operations.

Unlike state, changing a ref does not trigger a component re-render.

# 🗁 What Is useRef?

`useRef` returns a mutable object containing a `current` property.

**Syntax:**

```jsx
const ref = useRef(initialValue);
```

The returned object has this general structure:

```jsx
{
  current: initialValue
}
```

**Example:**

```jsx
import { useRef } from "react";

function Example() {
  const myRef = useRef(100);

  console.log(myRef.current);

  return <h1>React useRef</h1>;
}
```

Output:

```text
100
```

You can read and update the `current` property:

```jsx
myRef.current = 200;
```

The ref object remains the same between renders of the same component instance.

# 🗁 useRef vs useState

Both Hooks preserve information between renders, but they serve different purposes.

| Feature | useRef | useState |
| --- | --- | --- |
| Stores values | Yes | Yes |
| Preserves values between renders | Yes | Yes |
| Updating triggers a render | No | Yes, when React considers the new state different |
| Mutable value | Yes | Treat state as immutable |
| Typical purpose | References and mutable data | UI-related data |

**Using useState:**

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

Updating `count` requests a re-render.

**Using useRef:**

```jsx
import { useRef } from "react";

function Counter() {
  const countRef = useRef(0);

  function increment() {
    countRef.current += 1;

    console.log(countRef.current);
  }

  return (
    <button onClick={increment}>
      Increment
    </button>
  );
}
```

Updating `countRef.current` does not trigger a re-render.

Use state when a value must affect the rendered UI. Use refs when a value must persist but changing it should not itself update the UI.

# 🗁 Accessing DOM Elements

One of the most common uses of `useRef` is accessing DOM elements directly.

React normally manages the DOM based on component rendering.

However, some operations require direct access to a DOM element.

For example:

* Focusing an input.
* Scrolling an element.
* Measuring dimensions.
* Playing or pausing media.
* Integrating with browser APIs.

**Example: Input Focus**

```jsx
import { useRef } from "react";

function SearchForm() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current.focus();
  }

  return (
    <div>
      <input
        ref={inputRef}
        type="text"
        placeholder="Search..."
      />

      <button onClick={focusInput}>
        Focus Input
      </button>
    </div>
  );
}

export default SearchForm;
```

How it works:

* `useRef(null)` creates a ref object.
* The `ref` attribute connects it to the input element.
* React assigns the DOM element to `inputRef.current` when the element is mounted.
* Calling `focus()` focuses the input.

When the element is removed, React resets the DOM ref to `null`.

# 🗁 Managing Input Focus

Refs are useful for automatically focusing inputs.

```jsx
import { useEffect, useRef } from "react";

function LoginForm() {
  const emailRef = useRef(null);

  useEffect(() => {
    emailRef.current?.focus();
  }, []);

  return (
    <form>
      <input
        ref={emailRef}
        type="email"
        placeholder="Enter email"
      />

      <input
        type="password"
        placeholder="Enter password"
      />

      <button type="submit">Login</button>
    </form>
  );
}
```

The effect runs after the component commits, when the input DOM element is available.

# 🗁 Storing Mutable Values

Refs can store values that need to persist between renders but do not need to appear in the UI.

**Example: Tracking a counter without rendering**

```jsx
import { useRef } from "react";

function ClickTracker() {
  const clicks = useRef(0);

  function handleClick() {
    clicks.current += 1;

    console.log("Total clicks:", clicks.current);
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

Every click updates the ref value.

The component does not re-render because of this update.

The latest value remains available to future event handlers.

# 🗁 Storing Timer IDs

A timer ID is a good example of information that needs to persist but does not necessarily affect the UI.

**Example: Start and Stop Timer**

```jsx
import { useRef } from "react";

function Timer() {
  const intervalRef = useRef(null);

  function startTimer() {
    if (intervalRef.current !== null) {
      return;
    }

    intervalRef.current = setInterval(() => {
      console.log("Timer running...");
    }, 1000);
  }

  function stopTimer() {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  }

  return (
    <div>
      <button onClick={startTimer}>
        Start
      </button>

      <button onClick={stopTimer}>
        Stop
      </button>
    </div>
  );
}
```

The interval ID is stored in a ref so both event handlers can access it.

For a complete timer interface that displays elapsed time, use state for the visible time and a ref for the interval ID.

# 🗁 Tracking Previous Values

A ref can store a value from a previous render.

**Example: Previous Counter Value**

```jsx
import { useEffect, useRef, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  const previousCount = useRef(null);

  useEffect(() => {
    previousCount.current = count;
  }, [count]);

  return (
    <div>
      <h2>Current: {count}</h2>

      <h2>Previous: {previousCount.current}</h2>

      <button onClick={() => setCount((value) => value + 1)}>
        Increment
      </button>
    </div>
  );
}
```

How it works:

* The ref initially contains `null`.
* React renders the component with the current count.
* The effect stores the current count in the ref after the commit.
* On the next render, the ref contains the value saved by the previous effect.

This technique is useful for comparing values across renders.

# 🗁 Measuring DOM Elements

Refs can access DOM measurement methods such as:

* `getBoundingClientRect()`
* `offsetWidth`
* `offsetHeight`
* `clientWidth`
* `clientHeight`
* `scrollWidth`
* `scrollHeight`

**Example: Measure an Element**

```jsx
import { useRef, useState } from "react";

function BoxMeasurement() {
  const boxRef = useRef(null);
  const [width, setWidth] = useState(0);

  function measureBox() {
    const element = boxRef.current;

    if (!element) {
      return;
    }

    setWidth(element.getBoundingClientRect().width);
  }

  return (
    <div>
      <div
        ref={boxRef}
        style={{
          width: "300px",
          height: "150px",
          background: "lightblue",
        }}
      >
        Measurement Box
      </div>

      <button onClick={measureBox}>
        Measure Width
      </button>

      <p>Width: {width}px</p>
    </div>
  );
}
```

The ref accesses the DOM element, while state stores the measurement displayed in the UI.

# 🗁 useRef and Re-rendering

Updating `ref.current` does not trigger a component render.

**Example:**

```jsx
import { useRef, useState } from "react";

function Example() {
  const valueRef = useRef(0);
  const [count, setCount] = useState(0);

  function updateRef() {
    valueRef.current += 1;

    console.log(valueRef.current);
  }

  return (
    <div>
      <p>State: {count}</p>
      <p>Ref: {valueRef.current}</p>

      <button onClick={updateRef}>
        Update Ref
      </button>

      <button onClick={() => setCount((value) => value + 1)}>
        Update State
      </button>
    </div>
  );
}
```

Clicking **Update Ref** changes the stored value but does not re-render the component.

Clicking **Update State** triggers a re-render, which can make the latest ref value visible.

This illustrates why refs should not be used as a replacement for state when displaying changing values.

# 🗁 useRef and Closures

Refs are useful when callbacks need access to the latest mutable value without recreating the callback every time that value changes.

**Example:**

```jsx
import { useEffect, useRef, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  const countRef = useRef(count);

  useEffect(() => {
    countRef.current = count;
  }, [count]);

  useEffect(() => {
    const intervalId = setInterval(() => {
      console.log("Latest count:", countRef.current);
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

The interval callback reads the latest value stored in the ref instead of relying on the state snapshot captured when the effect was created.

# 🗁 Passing Refs to Child Components

A parent component may need access to a DOM element or imperative functionality inside a child component.

Modern React supports passing refs to function components as props.

**Example using React 19:**

```jsx
function CustomInput({ ref, ...props }) {
  return (
    <input
      ref={ref}
      {...props}
    />
  );
}
```

The parent can pass its ref directly:

```jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  return (
    <div>
      <CustomInput
        ref={inputRef}
        placeholder="Enter your name"
      />

      <button onClick={() => inputRef.current?.focus()}>
        Focus Input
      </button>
    </div>
  );
}
```

In React 18 and earlier, function components generally use `forwardRef` to receive refs from parents.

**React 18 and earlier example:**

```jsx
import { forwardRef } from "react";

const CustomInput = forwardRef(function CustomInput(
  props,
  ref
) {
  return (
    <input
      ref={ref}
      {...props}
    />
  );
});
```

React 19 allows `ref` to be passed as a regular prop, making `forwardRef` unnecessary for new React 19 components.

# 🗁 useImperativeHandle

`useImperativeHandle` allows a child component to expose a controlled set of imperative methods through a ref.

This is useful when a parent needs specific functionality without receiving unrestricted access to the child's internal DOM structure.

**Example:**

```jsx
import {
  useImperativeHandle,
  useRef,
} from "react";

function CustomInput({ ref }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current?.focus();
    },

    clear() {
      if (inputRef.current) {
        inputRef.current.value = "";
      }
    },
  }));

  return <input ref={inputRef} />;
}
```

Parent component:

```jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  return (
    <div>
      <CustomInput ref={inputRef} />

      <button onClick={() => inputRef.current?.focus()}>
        Focus
      </button>

      <button onClick={() => inputRef.current?.clear()}>
        Clear
      </button>
    </div>
  );
}
```

The parent can call only the methods exposed by the child.

For React 18 and earlier, combine `forwardRef` with `useImperativeHandle`.

Use imperative handles sparingly. Prefer props and state for ordinary data flow.

# 🗁 Ref Callback

React also supports callback refs.

A callback ref is a function passed to the `ref` attribute.

React calls it with the DOM node when the node is attached and with `null` when it is detached.

**Example:**

```jsx
function Example() {
  function handleRef(node) {
    if (node) {
      console.log("Element attached:", node);
    } else {
      console.log("Element detached");
    }
  }

  return <input ref={handleRef} />;
}
```

Callback refs are useful when:

* Managing multiple DOM elements.
* Dynamically tracking elements.
* Integrating with external libraries.
* Performing custom attachment and cleanup logic.

React 19 also supports returning a cleanup function from a callback ref.

**Example:**

```jsx
function Example() {
  function handleRef(node) {
    if (!node) {
      return;
    }

    console.log("Attached");

    return () => {
      console.log("Detached");
    };
  }

  return <input ref={handleRef} />;
}
```

# 🗁 Rules and Limitations of useRef

`useRef` follows the Rules of Hooks.

**Call it at the top level**

```jsx
function Example() {
  const inputRef = useRef(null);

  return <input ref={inputRef} />;
}
```

Do not call it inside conditions, loops, or nested functions.

**Do not read or write refs during rendering**

Avoid accessing or modifying mutable ref values during rendering.

For example:

```jsx
function Example() {
  const countRef = useRef(0);

  countRef.current += 1;

  return <p>{countRef.current}</p>;
}
```

This is an unsafe rendering pattern because rendering should remain pure.

Read or update refs inside event handlers, effects, callback refs, or other appropriate non-rendering logic.

A ref may be initialized with a deterministic value during render, but avoid using it as a mutable rendering mechanism.

**Do not use refs for UI state**

If a value changes what the user sees, state is generally the appropriate choice.

**Do not mutate DOM unnecessarily**

React should remain responsible for normal UI rendering. Use refs for imperative operations that genuinely require direct access.

# 🗁 Common useRef Mistakes

**Expecting a re-render after updating a ref**

Changing `ref.current` does not trigger rendering.

**Using refs instead of state**

If the UI must update when a value changes, use state.

**Accessing DOM refs before mounting**

A DOM ref may initially contain `null`.

Use it after the element has been attached.

**Forgetting null checks**

Conditionally rendered elements may not exist.

```jsx
inputRef.current?.focus();
```

**Mutating refs during rendering**

Keep render logic pure.

**Forgetting timer cleanup**

Clear timers and intervals when they are no longer needed.

**Exposing too much child functionality**

Use `useImperativeHandle` to expose only the operations a parent actually needs.

# 🗁 Best Practices

* Use refs for values that must persist without triggering renders.
* Use refs for DOM access and imperative operations.
* Use state for values that affect the UI.
* Initialize DOM refs with `null`.
* Check whether a DOM element exists before accessing it.
* Keep ref mutations outside rendering.
* Clean up timers, subscriptions, and external resources.
* Use callback refs when dynamic attachment behavior is required.
* Use `useImperativeHandle` when a child needs to expose a limited imperative API.
* Avoid direct DOM manipulation when normal React rendering can handle the requirement.

# 🗁 Practical Exercises

**Exercise: Focus Input**

Create a search component with a button that focuses the input using a ref.

**Exercise: Click Tracker**

Use a ref to count button clicks without triggering additional renders.

Display the stored value only after another state update.

**Exercise: Timer Management**

Create a timer with start and stop buttons.

Store the interval ID in a ref and clear it correctly.

**Exercise: Previous Value**

Create a custom `usePrevious` Hook that stores the previous value of a state or prop.

**Exercise: DOM Measurement**

Create a component that measures an element's width and height using `getBoundingClientRect()`.

**Exercise: Video Controls**

Use a ref to control an HTML video element with play and pause buttons.

**Exercise: Custom Input API**

Create a reusable input component that exposes `focus()` and `clear()` methods through `useImperativeHandle`.

**Exercise: Callback Ref**

Create a component that detects when a DOM element is attached and detached.

# 🗁 Key Takeaways

* `useRef` stores mutable values between renders.
* It returns an object containing a `current` property.
* Updating `ref.current` does not trigger a re-render.
* Refs are commonly used for DOM access and imperative operations.
* Refs can store timer IDs, previous values, and mutable information.
* Use state instead of refs when a value must update the UI.
* DOM refs are populated when their elements are attached.
* Use `useImperativeHandle` to expose controlled functionality from child components.
* React 19 supports passing refs as regular props to function components.
* Refs should not be used as a substitute for React's rendering and state management.
