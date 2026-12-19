# 🗁 Refs in React

Refs (references) provide a way to access and interact with values that are not directly needed for rendering a React component.

They are commonly used to:

* Access DOM elements.
* Manage input focus.
* Control media elements.
* Store mutable values between renders.
* Integrate third-party JavaScript libraries.
* Measure element dimensions.
* Manage timers and other external resources.

React provides the `useRef` hook for creating and managing refs inside functional components.

Understanding refs is important when building interactive interfaces that need to interact with the browser DOM or maintain mutable values without triggering re-renders.

# 🗁 Understanding Refs

A ref is an object containing a mutable `current` property.

Example:

```jsx
import { useRef } from "react";

function App() {
  const countRef = useRef(0);

  return (
    <button
      onClick={() => {
        countRef.current += 1;

        console.log(countRef.current);
      }}
    >
      Increment
    </button>
  );
}
```

The ref stores a value that remains available across component renders.

Unlike React state, changing `ref.current` does not trigger a re-render.

# 🗁 Creating Refs with useRef

React provides the `useRef` hook.

Syntax:

```javascript
const ref = useRef(initialValue);
```

Parameters:

* `initialValue`: The initial value assigned to the ref.

Return value:

* An object containing a mutable `current` property.

Example:

```jsx
import { useRef } from "react";

function Example() {
  const nameRef = useRef("React");

  console.log(nameRef.current);

  return <h1>{nameRef.current}</h1>;
}
```

The returned object remains the same between renders of the component instance.

Changing its `current` property does not cause React to render again.

# 🗁 Refs vs State

Refs and state can both store values, but they serve different purposes.

| Feature | useRef | useState |
|---|---|---|
| Stores values | Yes | Yes |
| Preserves values between renders | Yes | Yes |
| Changing value triggers rendering | No | Yes |
| Mutable directly | Yes | No, use state setters |
| Suitable for UI rendering | Usually no | Yes |
| Common use | DOM access, timers, mutable references | UI state |

Example using state:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

Every successful state update schedules a re-render.

Example using a ref:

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

The ref value changes, but React does not update the displayed interface.

Use state when a value affects what should be rendered.

Use refs when a value must persist between renders but does not itself need to trigger rendering.

# 🗁 Accessing DOM Elements

One of the most common uses of refs is accessing DOM elements directly.

Example:

```jsx
import { useRef } from "react";

function SearchInput() {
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
```

The `ref` attribute connects the DOM element to the ref object.

After React commits the element to the DOM, `inputRef.current` references the actual input element.

The application can then call DOM methods such as:

* `focus()`.
* `blur()`.
* `scrollIntoView()`.
* `select()`.
* `getBoundingClientRect()`.

This is useful when implementing interactions that require direct DOM access.

# 🗁 Managing Input Focus

Refs are useful for automatically focusing inputs.

Example:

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

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

The input receives focus after the component mounts and the DOM element becomes available.

# 🗁 Managing Multiple DOM References

A component may need to access multiple DOM elements.

Each element can have its own ref.

```jsx
import { useRef } from "react";

function Form() {
  const firstNameRef = useRef(null);
  const lastNameRef = useRef(null);
  const emailRef = useRef(null);

  function focusEmail() {
    emailRef.current.focus();
  }

  return (
    <form>
      <input
        ref={firstNameRef}
        placeholder="First name"
      />

      <input
        ref={lastNameRef}
        placeholder="Last name"
      />

      <input
        ref={emailRef}
        type="email"
        placeholder="Email"
      />

      <button type="button" onClick={focusEmail}>
        Focus Email
      </button>
    </form>
  );
}
```

For a dynamic collection of elements, refs can also be stored in a `Map` or an array using callback refs.

# 🗁 Storing Mutable Values

Refs can store mutable values that must persist across renders.

Example:

```jsx
import { useRef, useState } from "react";

function Counter() {
  const renderCount = useRef(0);

  const [count, setCount] = useState(0);

  renderCount.current += 1;

  return (
    <div>
      <p>Count: {count}</p>

      <p>Render count: {renderCount.current}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increment
      </button>
    </div>
  );
}
```

The ref retains its value between renders.

However, modifying a ref during rendering is generally discouraged unless it is part of a predictable initialization pattern. In this example, incrementing during rendering is also affected by development Strict Mode behavior.

A safer approach for tracking events or external values is to update the ref in an event handler or an effect.

```jsx
import { useRef, useState } from "react";

function Counter() {
  const renderCount = useRef(0);

  const [count, setCount] = useState(0);

  function increment() {
    renderCount.current += 1;

    setCount((value) => value + 1);
  }

  return (
    <div>
      <p>Count: {count}</p>

      <p>Increment operations: {renderCount.current}</p>

      <button onClick={increment}>
        Increment
      </button>
    </div>
  );
}
```

Here, the ref tracks how many times the increment handler has run without independently causing rendering.

# 🗁 Storing Timer IDs

Refs are useful for storing timer identifiers.

Example:

```jsx
import { useRef } from "react";

function Timer() {
  const timerRef = useRef(null);

  function startTimer() {
    if (timerRef.current !== null) {
      return;
    }

    timerRef.current = setInterval(() => {
      console.log("Timer running...");
    }, 1000);
  }

  function stopTimer() {
    clearInterval(timerRef.current);

    timerRef.current = null;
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

The timer ID persists between renders without requiring React state.

For production code, the timer should also be cleared when the component unmounts.

```jsx
import { useEffect, useRef } from "react";

function Timer() {
  const timerRef = useRef(null);

  useEffect(() => {
    timerRef.current = setInterval(() => {
      console.log("Timer running...");
    }, 1000);

    return () => {
      clearInterval(timerRef.current);
    };
  }, []);

  return <p>Timer is running.</p>;
}
```

The cleanup function prevents the timer from continuing after the component is removed.

# 🗁 Measuring DOM Elements

Refs allow access to DOM measurement APIs.

For example, `getBoundingClientRect()` returns the position and dimensions of an element.

```jsx
import { useRef } from "react";

function Box() {
  const boxRef = useRef(null);

  function measureBox() {
    const rect = boxRef.current.getBoundingClientRect();

    console.log({
      width: rect.width,
      height: rect.height,
      top: rect.top,
      left: rect.left,
    });
  }

  return (
    <div>
      <div
        ref={boxRef}
        style={{
          width: "200px",
          height: "100px",
          background: "lightblue",
        }}
      >
        Measurement Box
      </div>

      <button onClick={measureBox}>
        Measure Element
      </button>
    </div>
  );
}
```

This is useful for:

* Tooltips.
* Popovers.
* Dropdown positioning.
* Custom animations.
* Drag-and-drop interfaces.
* Responsive layout calculations.

For continuous observation of element size, `ResizeObserver` is often more appropriate than measuring only after a button click.

# 🗁 Controlling Media Elements

Refs can interact with native browser media elements.

Example:

```jsx
import { useRef } from "react";

function VideoPlayer() {
  const videoRef = useRef(null);

  function playVideo() {
    videoRef.current.play();
  }

  function pauseVideo() {
    videoRef.current.pause();
  }

  return (
    <div>
      <video
        ref={videoRef}
        width="500"
        src="/videos/demo.mp4"
      />

      <div>
        <button onClick={playVideo}>
          Play
        </button>

        <button onClick={pauseVideo}>
          Pause
        </button>
      </div>
    </div>
  );
}
```

The ref gives the component access to the native video element.

This allows direct interaction with browser media APIs.

# 🗁 Callback Refs

React also supports callback refs.

Instead of passing a ref object, a function can receive the DOM element when React attaches the ref.

Example:

```jsx
function Input() {
  function setInputRef(element) {
    if (element) {
      element.focus();
    }
  }

  return (
    <input
      ref={setInputRef}
      placeholder="Enter your name"
    />
  );
}
```

Callback refs are useful when an application needs to perform custom logic when an element is attached or detached.

In React 19, callback refs can also return cleanup functions.

Example:

```jsx
function Input() {
  function setInputRef(element) {
    if (!element) {
      return;
    }

    console.log("Input attached");

    return () => {
      console.log("Input detached");
    };
  }

  return <input ref={setInputRef} />;
}
```

When using callback refs, avoid creating unnecessary new callback functions on every render if doing so causes repeated detach and attach behavior.

# 🗁 Forwarding Refs

Sometimes a parent component needs access to a DOM element inside a child component.

Ref forwarding allows a child component to expose a ref to an element it manages.

In React 18 and earlier, `forwardRef` is commonly used.

Example:

```jsx
import { forwardRef } from "react";

const CustomInput = forwardRef(function CustomInput(
  props,
  ref
) {
  return (
    <input
      {...props}
      ref={ref}
    />
  );
});

export default CustomInput;
```

Parent component:

```jsx
import { useRef } from "react";
import CustomInput from "./CustomInput";

function App() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current.focus();
  }

  return (
    <div>
      <CustomInput
        ref={inputRef}
        placeholder="Enter your name"
      />

      <button onClick={focusInput}>
        Focus Input
      </button>
    </div>
  );
}
```

The parent can now access the input managed by the child.

**React 19 note:** Function components can receive `ref` as a regular prop, so `forwardRef` is no longer necessary for new React 19 components. It remains relevant when working with older React versions and existing component libraries.

React 19 example:

```jsx
function CustomInput({ ref, ...props }) {
  return (
    <input
      {...props}
      ref={ref}
    />
  );
}
```

# 🗁 useImperativeHandle

`useImperativeHandle` allows a component to customize the value exposed through its ref.

Instead of exposing the entire DOM element, a component can expose only selected methods.

Example:

```jsx
import {
  useImperativeHandle,
  useRef,
} from "react";

function CustomInput({ ref }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current.focus();
    },

    clear() {
      inputRef.current.value = "";
    },
  }));

  return (
    <input
      ref={inputRef}
      placeholder="Enter your name"
    />
  );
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

      <button onClick={() => inputRef.current.focus()}>
        Focus
      </button>

      <button onClick={() => inputRef.current.clear()}>
        Clear
      </button>
    </div>
  );
}
```

The parent receives a controlled imperative interface rather than unrestricted access to the internal DOM element.

For React 18 and earlier, the child component must use `forwardRef` to receive the ref.

Use imperative handles selectively. Prefer declarative props and state when they can express the desired behavior.

# 🗁 Ref Cleanup

Refs attached to DOM elements are managed by React.

When an element is removed, React clears its object ref by setting `current` to `null`.

This matters because a component should not assume that a referenced element always exists.

Example:

```jsx
function Input({ ref }) {
  return (
    <input
      ref={ref}
      type="text"
    />
  );
}
```

A parent should handle the possibility that the ref is unavailable:

```jsx
function App() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <>
      <Input ref={inputRef} />

      <button onClick={focusInput}>
        Focus
      </button>
    </>
  );
}
```

Optional chaining prevents an error if the referenced element is not currently mounted.

# 🗁 Common Ref Mistakes

**Using refs for values that should trigger rendering**

Changing `ref.current` does not update the UI.

Use state when the interface must react to a value change.

**Reading or writing refs during rendering**

Unpredictable ref mutations during rendering can conflict with React's rendering model.

Prefer event handlers and effects for ordinary ref operations.

**Accessing DOM elements before they exist**

A DOM ref is generally `null` before its element is committed.

Access it in event handlers, effects, or callback refs.

**Forgetting cleanup**

Timers, event listeners, observers, and other external resources must be cleaned up appropriately.

**Exposing too much internal DOM access**

A reusable component should expose only the imperative operations that its parent actually needs.

**Using refs to bypass React unnecessarily**

Direct DOM manipulation should be limited to cases where React's declarative model is insufficient.

# 🗁 Refs Best Practices

* Use `useRef` for mutable values that do not need to trigger rendering.
* Use refs to access DOM elements when necessary.
* Prefer state for values that affect the rendered interface.
* Access DOM refs after React commits the corresponding elements.
* Use optional chaining when a referenced element might be unavailable.
* Clean up timers and external resources.
* Use callback refs when attachment and detachment need custom handling.
* Use `useImperativeHandle` to expose a limited imperative API.
* Keep direct DOM manipulation minimal.
* Avoid reading or writing refs during rendering except for predictable initialization patterns.
* Remember that refs persist only for the lifetime of their component instance.

# 🗁 Practical Exercises

**Exercise: Focus Management**

Build a search interface.

* Create an input with `useRef`.
* Focus the input when the page loads.
* Add a button that focuses the input.
* Add another button that selects the input text.

**Exercise: Timer Management**

Build a timer.

* Store the interval ID in a ref.
* Add start and stop buttons.
* Prevent multiple intervals from running simultaneously.
* Clear the interval when the component unmounts.

**Exercise: DOM Measurement**

Create a responsive information panel.

* Attach a ref to the panel.
* Measure its width and height.
* Display the measurements.
* Use `ResizeObserver` to detect size changes.

**Exercise: Custom Input Component**

Build a reusable input component.

* Accept normal input props.
* Forward or expose a ref.
* Allow a parent component to focus the input.
* Support clearing the input through an imperative method.

**Exercise: Video Controller**

Build a custom video player.

* Use a ref to access a video element.
* Implement play and pause controls.
* Add a button to restart playback.
* Display the current playback time.

**Exercise: Ref vs State**

Build two counters.

* Use state for one counter.
* Use a ref for the other.
* Observe which counter updates the interface.
* Explain why the two approaches behave differently.

# 🗁 Key Takeaways

* Refs provide access to mutable values that persist between renders.
* `useRef` creates a ref object with a `current` property.
* Updating `ref.current` does not trigger a re-render.
* DOM refs allow interaction with browser elements.
* Refs are useful for focus management, measurements, timers, and media controls.
* Callback refs provide custom element attachment and detachment behavior.
* `forwardRef` is commonly used in React 18 and earlier.
* React 19 allows function components to receive refs as props.
* `useImperativeHandle` exposes a controlled imperative interface.
* Refs should not replace state when a value needs to affect rendering.
* External resources associated with refs should be cleaned up properly.

Refs are an important part of React's integration with the browser. Used appropriately, they provide controlled access to imperative operations while keeping most application logic declarative.
