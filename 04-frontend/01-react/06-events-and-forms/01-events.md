# Events in React

Events are actions or interactions that occur within an application. Examples include clicking a button, typing into an input, submitting a form, hovering over an element, pressing a keyboard key, or selecting an option.

React provides an event-handling system that allows components to respond to user interactions and update the interface accordingly.

Understanding events is essential for building interactive React applications, from simple buttons to complex forms, navigation systems, and application workflows.

# 🗁 What Are Events?

An event represents an action or occurrence that an application can detect and respond to.

Common browser events include:

| Event | Description |
| --- | --- |
| `click` | User clicks an element |
| `dblclick` | User double-clicks an element |
| `input` | User changes an input value |
| `change` | An input value is committed or changed |
| `submit` | User submits a form |
| `focus` | An element receives focus |
| `blur` | An element loses focus |
| `keydown` | User presses a keyboard key |
| `keyup` | User releases a keyboard key |
| `mouseover` | Pointer moves onto an element or descendant |
| `mouseout` | Pointer leaves an element or descendant |
| `mouseenter` | Pointer enters an element |
| `mouseleave` | Pointer leaves an element |
| `scroll` | An element or document is scrolled |
| `load` | A resource finishes loading |

JavaScript can listen for these events and execute functions when they occur.

# 🗁 Event Handling in React

React uses event props to register event handlers on JSX elements.

For example, the browser's `click` event is handled using React's `onClick` prop.

```jsx
function App() {
  function handleClick() {
    console.log("Button clicked!");
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

When the user clicks the button, React invokes `handleClick`.

The function is passed as a reference:

```jsx
<button onClick={handleClick}>
  Click Me
</button>
```

Do not invoke the function directly during rendering:

```jsx
// Incorrect: executes during rendering.
<button onClick={handleClick()}>
  Click Me
</button>
```

The distinction is important:

* `handleClick` passes the function to React.
* `handleClick()` executes the function immediately.

# 🗁 React Event Naming

React event props use camelCase naming rather than the lowercase event attributes commonly used in HTML.

| HTML event attribute | React event prop |
| --- | --- |
| `onclick` | `onClick` |
| `ondblclick` | `onDoubleClick` |
| `onchange` | `onChange` |
| `onsubmit` | `onSubmit` |
| `onfocus` | `onFocus` |
| `onblur` | `onBlur` |
| `onkeydown` | `onKeyDown` |
| `onkeyup` | `onKeyUp` |
| `onmouseenter` | `onMouseEnter` |
| `onmouseleave` | `onMouseLeave` |

React event names are case-sensitive.

Use the correct camelCase event prop when attaching an event handler.

# 🗁 Common Event Types

**Mouse events**

Mouse events respond to pointer interactions.

```jsx
function MouseEvents() {
  function handleClick() {
    console.log("Clicked");
  }

  function handleDoubleClick() {
    console.log("Double-clicked");
  }

  function handleMouseEnter() {
    console.log("Pointer entered");
  }

  return (
    <div>
      <button
        onClick={handleClick}
        onDoubleClick={handleDoubleClick}
      >
        Click Button
      </button>

      <div onMouseEnter={handleMouseEnter}>
        Move your pointer here
      </div>
    </div>
  );
}
```

**Keyboard events**

Keyboard events respond to key presses and releases.

```jsx
function KeyboardEvents() {
  function handleKeyDown(event) {
    console.log("Pressed:", event.key);
  }

  function handleKeyUp(event) {
    console.log("Released:", event.key);
  }

  return (
    <input
      type="text"
      onKeyDown={handleKeyDown}
      onKeyUp={handleKeyUp}
      placeholder="Press a key"
    />
  );
}
```

The event object provides information about the key and the interaction.

**Input events**

Input events respond to changes in input elements.

```jsx
function InputEvents() {
  function handleChange(event) {
    console.log(event.target.value);
  }

  return (
    <input
      type="text"
      onChange={handleChange}
      placeholder="Enter your name"
    />
  );
}
```

In React, `onChange` for text inputs generally fires as the user changes the value, making it suitable for tracking input as the user types.

**Form events**

Form events respond to form submission.

```jsx
function LoginForm() {
  function handleSubmit(event) {
    event.preventDefault();

    console.log("Form submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" placeholder="Email" />

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

The `onSubmit` handler executes when the form is submitted.

`event.preventDefault()` prevents the browser's default form submission behavior.

# 🗁 The Event Object

React passes an event object to an event handler when the event occurs.

This object provides information about the event, its target, and the interaction.

```jsx
function handleClick(event) {
  console.log(event);
}
```

For example:

```jsx
function App() {
  function handleClick(event) {
    console.log("Event type:", event.type);
    console.log("Target:", event.target);
    console.log("Current target:", event.currentTarget);
  }

  return (
    <button onClick={handleClick}>
      Inspect Event
    </button>
  );
}
```

Common event properties and methods include:

| Property or method | Description |
| --- | --- |
| `event.type` | Event type |
| `event.target` | Element where the event originated |
| `event.currentTarget` | Element whose handler is currently executing |
| `event.key` | Keyboard key associated with the event |
| `event.code` | Physical keyboard key identifier |
| `event.clientX` | Pointer horizontal position in the viewport |
| `event.clientY` | Pointer vertical position in the viewport |
| `event.preventDefault()` | Prevents the default browser action |
| `event.stopPropagation()` | Stops event propagation |
| `event.nativeEvent` | Underlying browser event |

The available properties depend on the event type.

# 🗁 Event Target vs Current Target

Understanding the difference between `target` and `currentTarget` is important when handling nested elements.

* `target` identifies the element where the event originated.
* `currentTarget` identifies the element whose event handler is currently executing.

Example:

```jsx
function App() {
  function handleClick(event) {
    console.log("Target:", event.target);
    console.log("Current target:", event.currentTarget);
  }

  return (
    <button onClick={handleClick}>
      <span>Click Me</span>
    </button>
  );
}
```

If the user clicks directly on the `span`:

* `event.target` refers to the `span`.
* `event.currentTarget` refers to the `button`.

This distinction is especially useful when implementing event delegation and handling nested components.

# 🗁 Event Propagation

Events can travel through the DOM hierarchy.

The traditional event propagation model consists of three phases:

* Capturing phase: The event travels from the document toward the target.
* Target phase: The event reaches the element where it originated.
* Bubbling phase: The event travels back through its ancestors.

Consider this structure:

```jsx
function App() {
  function handleParentClick() {
    console.log("Parent clicked");
  }

  function handleChildClick() {
    console.log("Child clicked");
  }

  return (
    <div onClick={handleParentClick}>
      <button onClick={handleChildClick}>
        Click Me
      </button>
    </div>
  );
}
```

Clicking the button normally produces:

```text
Child clicked
Parent clicked
```

The child handler executes first, followed by the parent handler because the click event bubbles.

**Stopping propagation**

Use `event.stopPropagation()` when an event should not continue propagating to ancestor handlers.

```jsx
function App() {
  function handleParentClick() {
    console.log("Parent clicked");
  }

  function handleChildClick(event) {
    event.stopPropagation();

    console.log("Child clicked");
  }

  return (
    <div onClick={handleParentClick}>
      <button onClick={handleChildClick}>
        Click Me
      </button>
    </div>
  );
}
```

Now clicking the button produces:

```text
Child clicked
```

The parent handler does not execute for that event.

**Capturing events**

React supports capture-phase event handlers through event props ending in `Capture`.

Examples:

* `onClickCapture`
* `onKeyDownCapture`
* `onMouseDownCapture`

```jsx
function App() {
  function handleParentCapture() {
    console.log("Parent capture");
  }

  function handleChildClick() {
    console.log("Child click");
  }

  function handleParentClick() {
    console.log("Parent bubble");
  }

  return (
    <div
      onClickCapture={handleParentCapture}
      onClick={handleParentClick}
    >
      <button onClick={handleChildClick}>
        Click Me
      </button>
    </div>
  );
}
```

A typical execution order is:

```text
Parent capture
Child click
Parent bubble
```

Capturing handlers are useful for application-level interaction tracking and controlling event behavior before events reach nested elements.

# 🗁 Preventing Default Browser Behavior

Some browser events have default actions.

Examples include:

* Clicking a link navigates to another location.
* Submitting a form can trigger a page navigation.
* Pressing certain keys can trigger browser shortcuts.
* A form control may perform its built-in validation.

React event handlers can prevent these behaviors using `event.preventDefault()`.

**Preventing link navigation**

```jsx
function App() {
  function handleClick(event) {
    event.preventDefault();

    console.log("Navigation prevented");
  }

  return (
    <a href="https://example.com" onClick={handleClick}>
      Visit Website
    </a>
  );
}
```

**Preventing form submission**

```jsx
function LoginForm() {
  function handleSubmit(event) {
    event.preventDefault();

    console.log("Processing login");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" required />

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

Preventing default behavior does not stop event propagation.

These are separate operations:

* `preventDefault()` prevents the browser's default action.
* `stopPropagation()` prevents the event from continuing through the propagation path.

# 🗁 React Synthetic Events

React provides an event system commonly referred to as Synthetic Events.

A React event object follows the browser event interface while providing consistent behavior across supported environments.

For example:

```jsx
function App() {
  function handleClick(event) {
    console.log(event.type);
    console.log(event.target);
    console.log(event.nativeEvent);
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

The event object exposes familiar browser event properties and methods.

Important characteristics:

* React event handlers use React event props.
* Event objects provide a consistent interface.
* `event.nativeEvent` provides access to the underlying browser event.
* React manages event registration and dispatch internally.
* Modern React does not require manual event pooling management.

React 17 changed the primary delegation point for most supported events from the document to the React root container. This is an implementation detail that matters when integrating React with other event systems.

Most application developers do not need to manage this internal mechanism directly.

# 🗁 Passing Arguments to Event Handlers

Sometimes an event handler needs additional information beyond the event object.

You can pass arguments using an arrow function.

```jsx
function ProductList() {
  function handleDelete(productId, event) {
    console.log("Deleting:", productId);
    console.log("Event:", event);
  }

  return (
    <button
      onClick={(event) => handleDelete(101, event)}
    >
      Delete Product
    </button>
  );
}
```

The arrow function receives the React event and passes it to the handler together with the product ID.

You can also pass values without needing the event object:

```jsx
function ProductList() {
  function handleSelect(productId) {
    console.log("Selected:", productId);
  }

  return (
    <button onClick={() => handleSelect(101)}>
      Select Product
    </button>
  );
}
```

Use argument passing when a handler needs information about a particular item or component instance.

# 🗁 Event Handling with State

Events frequently trigger state updates.

For example, a counter can update its value whenever a button is clicked.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount((currentCount) => currentCount + 1);
  }

  function handleDecrement() {
    setCount((currentCount) => currentCount - 1);
  }

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={handleIncrement}>
        Increment
      </button>

      <button onClick={handleDecrement}>
        Decrement
      </button>
    </div>
  );
}
```

The event handler requests a state update, and React updates the interface when it renders the new state.

Using a functional state updater is useful when the next state depends on the previous state.

# 🗁 Event Handler Naming Conventions

Clear handler names make components easier to understand and maintain.

Common naming conventions include:

| Naming style | Example |
| --- | --- |
| `handle` prefix | `handleClick` |
| Element-specific | `handleButtonClick` |
| Domain-specific | `handleProductDelete` |
| Form-specific | `handleFormSubmit` |
| Input-specific | `handleEmailChange` |

A useful distinction is:

* `handleSomething` describes an event handler inside a component.
* `onSomething` describes an event callback prop exposed by a reusable component.

For example:

```jsx
function SaveButton({ onSave }) {
  return (
    <button onClick={onSave}>
      Save
    </button>
  );
}

function Editor() {
  function handleSave() {
    console.log("Document saved");
  }

  return <SaveButton onSave={handleSave} />;
}
```

This convention makes component APIs more predictable.

# 🗁 Accessibility and Events

Interactive elements should support both pointer and keyboard interaction where appropriate.

Use semantic HTML elements instead of creating interactive behavior on arbitrary elements.

Prefer:

```jsx
<button onClick={handleAction}>
  Perform Action
</button>
```

Instead of:

```jsx
<div onClick={handleAction}>
  Perform Action
</div>
```

Native buttons already support keyboard interaction, focus management, and appropriate accessibility semantics.

For keyboard shortcuts, provide clear behavior and avoid overriding expected browser or assistive technology interactions unnecessarily.

For example:

```jsx
function SearchBox() {
  function handleKeyDown(event) {
    if (event.key === "Enter") {
      console.log("Search submitted");
    }
  }

  return (
    <input
      type="search"
      onKeyDown={handleKeyDown}
      aria-label="Search"
      placeholder="Search..."
    />
  );
}
```

Do not use keyboard event handlers as a substitute for semantic HTML controls when native browser behavior already provides the required interaction.

# 🗁 Common Event Handling Mistakes

| Mistake | Problem | Correct approach |
| --- | --- | --- |
| Calling a handler during rendering | Executes before the event occurs | Pass a function reference |
| Using lowercase event props | React expects camelCase props | Use `onClick`, `onChange`, etc. |
| Forgetting `preventDefault()` | Browser default behavior may occur | Prevent it when necessary |
| Confusing `target` and `currentTarget` | Reads the wrong element | Understand event origin and handler element |
| Mutating state directly | React may not detect the intended update | Use state setters |
| Stopping propagation unnecessarily | Parent handlers stop receiving events | Stop only when required |
| Using clickable `div` elements unnecessarily | Loses native interaction semantics | Prefer buttons and links |
| Defining unclear handler names | Makes code difficult to maintain | Use descriptive naming conventions |

# 🗁 Best Practices

* Use React event props rather than manually registering DOM listeners for ordinary JSX interactions.
* Use camelCase event names.
* Pass handler references instead of invoking handlers during rendering.
* Keep event handlers focused on handling interactions.
* Use descriptive handler names.
* Understand event propagation and capture behavior.
* Distinguish `target` from `currentTarget`.
* Use `preventDefault()` only when overriding browser behavior is intentional.
* Use `stopPropagation()` only when event propagation must be interrupted.
* Prefer semantic HTML elements for interactive controls.
* Use functional state updates when the next state depends on previous state.
* Keep complex business operations outside presentation-specific event handlers when appropriate.

# 🗁 Practice Exercises

**Exercise: Interactive Counter**

Create a counter with:

* Increment button.
* Decrement button.
* Reset button.
* Current count display.

**Exercise: Event Inspector**

Create a component that displays:

* Event type.
* Target element.
* Current target element.
* Keyboard key when applicable.

**Exercise: Product Actions**

Create a product list with:

* Select product.
* Delete product.
* Display the selected product ID.
* Pass product IDs to event handlers.

**Exercise: Event Propagation**

Create nested parent and child elements.

Experiment with:

* Bubbling.
* Capturing.
* `stopPropagation()`.
* `preventDefault()`.

Observe how each operation changes event behavior.

**Exercise: Keyboard Interaction**

Build a search input that:

* Detects the Enter key.
* Detects the Escape key.
* Clears the search input when Escape is pressed.
* Submits the search when Enter is pressed.

# 🗁 Key Takeaways

* Events allow React components to respond to user interactions.
* React uses camelCase event props such as `onClick` and `onChange`.
* Event handlers should be passed as function references.
* React provides event objects with useful properties and methods.
* `target` identifies the event origin, while `currentTarget` identifies the element handling the event.
* Events can propagate through capturing and bubbling phases.
* `preventDefault()` and `stopPropagation()` serve different purposes.
* Event handlers commonly trigger state updates.
* Semantic HTML improves accessibility and interaction behavior.
* Good event-handling practices make interactive React components predictable and maintainable.
