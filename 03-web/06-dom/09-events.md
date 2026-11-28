# DOM Events

DOM events are actions or occurrences that happen in the browser and can be detected and handled using JavaScript.

Events allow web applications to respond to user interactions and browser activities, such as:

* Clicking buttons and links.
* Typing into input fields.
* Submitting forms.
* Moving the mouse.
* Pressing keyboard keys.
* Scrolling pages.
* Loading documents.
* Resizing browser windows.
* Changing input values.

JavaScript uses event listeners to execute specific functions when these events occur.

# 🗁 Understanding DOM Events

An event represents an occurrence in the browser that can be observed by JavaScript.

For example, when a user clicks a button, the browser generates a `click` event.

HTML:

```html
<button id="button" type="button">
  Click Me
</button>
```

JavaScript:

```javascript
const button = document.querySelector("#button");

button.addEventListener("click", () => {
  console.log("Button clicked!");
});
```

Whenever the button is clicked, the registered callback executes.

This is the foundation of event-driven programming in frontend development.

# 🗁 addEventListener()

The `addEventListener()` method registers an event listener on an element.

Syntax:

```javascript
element.addEventListener(event, callback, options);
```

Parameters:

| Parameter | Description |
| --- | --- |
| `event` | Event type, such as `click` or `submit` |
| `callback` | Function executed when the event occurs |
| `options` | Optional listener configuration |

Example:

```javascript
const button = document.querySelector("#button");

function handleClick() {
  console.log("Button clicked!");
}

button.addEventListener("click", handleClick);
```

The callback function is not executed immediately. It executes when the specified event occurs.

**Using an anonymous function**

```javascript
button.addEventListener("click", function () {
  console.log("Button clicked!");
});
```

**Using an arrow function**

```javascript
button.addEventListener("click", () => {
  console.log("Button clicked!");
});
```

All three approaches register event listeners.

# 🗁 removeEventListener()

The `removeEventListener()` method removes a previously registered event listener.

Syntax:

```javascript
element.removeEventListener(event, callback, options);
```

Example:

```javascript
const button = document.querySelector("#button");

function handleClick() {
  console.log("Button clicked!");
}

button.addEventListener("click", handleClick);

button.removeEventListener("click", handleClick);
```

After removal, the callback no longer executes for that listener.

**Important:** The callback reference must match the function originally registered.

Incorrect:

```javascript
button.addEventListener("click", () => {
  console.log("Clicked");
});

button.removeEventListener("click", () => {
  console.log("Clicked");
});
```

These are two different function objects, so the listener is not removed.

Correct:

```javascript
function handleClick() {
  console.log("Clicked");
}

button.addEventListener("click", handleClick);

button.removeEventListener("click", handleClick);
```

The listener's event type, callback, and capture configuration must match for successful removal.

# 🗁 The Event Object

When an event occurs, the browser passes an event object to the callback.

This object contains information about the event, including:

* Event type.
* Target element.
* Current event-handling element.
* Mouse coordinates.
* Keyboard key information.
* Event propagation controls.
* Default browser behavior controls.

Example:

```javascript
const button = document.querySelector("#button");

button.addEventListener("click", (event) => {
  console.log(event);
});
```

The event object is commonly named `event` or `e`.

```javascript
button.addEventListener("click", (e) => {
  console.log(e.type);
});
```

Output:

```text
click
```

# 🗁 event.target

The `target` property identifies the original event target.

Example:

```html
<div id="container">
  <button id="button">Click Me</button>
</div>
```

```javascript
const container = document.querySelector("#container");

container.addEventListener("click", (event) => {
  console.log(event.target);
});
```

When the button is clicked, `event.target` refers to the button because it is the element where the event originated.

The target may be a descendant of the element where the listener was registered.

# 🗁 event.currentTarget

The `currentTarget` property identifies the element whose event listener is currently executing.

Example:

```javascript
const container = document.querySelector("#container");

container.addEventListener("click", (event) => {
  console.log("Target:", event.target);

  console.log("Current Target:", event.currentTarget);
});
```

When the button is clicked:

* `event.target` refers to the button.
* `event.currentTarget` refers to the container.

**target vs currentTarget**

| Property | Meaning |
| --- | --- |
| `event.target` | Original event target |
| `event.currentTarget` | Element whose listener is executing |

This distinction is particularly important when working with nested elements and event delegation.

# 🗁 Common Mouse Events

Mouse events allow applications to respond to mouse interactions.

| Event | Description |
| --- | --- |
| `click` | Mouse click or equivalent activation |
| `dblclick` | Double-click |
| `mousedown` | Mouse button pressed |
| `mouseup` | Mouse button released |
| `mousemove` | Mouse pointer moves |
| `mouseenter` | Pointer enters an element |
| `mouseleave` | Pointer leaves an element |
| `mouseover` | Pointer moves onto an element or one of its descendants |
| `mouseout` | Pointer moves away from an element or one of its descendants |
| `contextmenu` | Context menu is requested, commonly through right-click |

Example:

```javascript
const box = document.querySelector("#box");

box.addEventListener("mouseenter", () => {
  console.log("Mouse entered");
});

box.addEventListener("mouseleave", () => {
  console.log("Mouse left");
});
```

# 🗁 Mouse Coordinates

Mouse events expose several coordinate properties.

| Property | Coordinate System |
| --- | --- |
| `clientX` | Horizontal position relative to the viewport |
| `clientY` | Vertical position relative to the viewport |
| `pageX` | Horizontal position relative to the document |
| `pageY` | Vertical position relative to the document |
| `screenX` | Horizontal position relative to the screen |
| `screenY` | Vertical position relative to the screen |
| `offsetX` | Horizontal position relative to the event target's padding edge |
| `offsetY` | Vertical position relative to the event target's padding edge |

Example:

```javascript
document.addEventListener("click", (event) => {
  console.log("Client:", event.clientX, event.clientY);

  console.log("Page:", event.pageX, event.pageY);

  console.log("Screen:", event.screenX, event.screenY);
});
```

These coordinates are useful for drag-and-drop interactions, custom tooltips, drawing applications, and pointer-based interfaces.

# 🗁 Common Keyboard Events

Keyboard events allow applications to detect key interactions.

| Event | Description |
| --- | --- |
| `keydown` | A key is pressed |
| `keyup` | A key is released |

Example:

```javascript
document.addEventListener("keydown", (event) => {
  console.log("Key:", event.key);
});
```

When the user presses the Enter key, the output is:

```text
Enter
```

**event.key vs event.code**

The `key` property represents the key value produced by the keyboard interaction.

The `code` property identifies the physical key location on a standard keyboard layout.

```javascript
document.addEventListener("keydown", (event) => {
  console.log("Key:", event.key);

  console.log("Code:", event.code);
});
```

For example, pressing the physical key in the usual Q position might produce:

```text
Key: q
Code: KeyQ
```

The actual `key` value can differ based on keyboard layout and modifier keys.

# 🗁 Keyboard Modifier Keys

Keyboard events provide properties for detecting modifier keys.

| Property | Description |
| --- | --- |
| `ctrlKey` | Whether Ctrl is pressed |
| `shiftKey` | Whether Shift is pressed |
| `altKey` | Whether Alt is pressed |
| `metaKey` | Whether Meta is pressed, commonly Command on macOS |

Example:

```javascript
document.addEventListener("keydown", (event) => {
  if (event.ctrlKey && event.key.toLowerCase() === "s") {
    console.log("Save shortcut detected");
  }
});
```

For a real application, call `event.preventDefault()` when you intentionally want to replace the browser's default shortcut behavior.

# 🗁 Common Form Events

Form events allow applications to respond to user input and form interactions.

| Event | Description |
| --- | --- |
| `input` | An input's value changes through user interaction |
| `change` | A control's value is committed or changed according to that control's behavior |
| `submit` | A form submission is initiated |
| `reset` | A form reset is initiated |
| `focus` | An element receives focus |
| `blur` | An element loses focus |
| `invalid` | A form control fails constraint validation |

Example:

```html
<input id="username" type="text" placeholder="Enter username">
```

```javascript
const username = document.querySelector("#username");

username.addEventListener("input", (event) => {
  console.log(event.target.value);
});
```

The `input` event fires as the user changes the value.

# 🗁 input vs change

The `input` and `change` events are related, but their timing differs.

**input event**

Typically fires whenever the value changes through user interaction.

```javascript
username.addEventListener("input", (event) => {
  console.log("Current value:", event.target.value);
});
```

**change event**

Fires when a control's value is committed according to that control's behavior.

```javascript
username.addEventListener("change", (event) => {
  console.log("Committed value:", event.target.value);
});
```

For text inputs, `change` commonly fires when the user commits a new value, such as by moving focus away from the field.

For checkboxes and select controls, the event behavior differs because their value changes are committed through different interactions.

# 🗁 Form Submit Event

The `submit` event occurs when a form submission is initiated.

Example:

```html
<form id="registration-form">
  <input type="text" name="username" required>

  <button type="submit">Register</button>
</form>
```

```javascript
const form = document.querySelector("#registration-form");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  console.log("Form submitted");

  console.log(new FormData(form));
});
```

The `preventDefault()` method prevents the browser's default form submission behavior.

The event can be triggered by clicking a submit button or submitting the form through keyboard interaction.

When native constraint validation fails, the normal submission process is blocked and the `submit` event does not fire.

# 🗁 Common Window and Document Events

Some events are associated with the browser window or document rather than individual elements.

| Event | Description |
| --- | --- |
| `DOMContentLoaded` | HTML parsing is complete and the DOM is ready |
| `load` | A resource and its dependent resources have finished loading |
| `beforeunload` | A document is about to be unloaded |
| `unload` | A document is being unloaded |
| `resize` | The window is resized |
| `scroll` | An element or document is scrolled |
| `hashchange` | The URL fragment changes |
| `popstate` | The active history entry changes through history navigation |
| `visibilitychange` | The document's visibility state changes |
| `online` | The browser reports a network connection as available |
| `offline` | The browser reports that it has lost its network connection |

Example:

```javascript
window.addEventListener("resize", () => {
  console.log("Window resized");
});

window.addEventListener("scroll", () => {
  console.log("Page scrolled");
});
```

For performance-sensitive scroll handling, avoid performing expensive layout calculations on every event.

# 🗁 Event Propagation

Event propagation describes how events travel through the DOM tree.

The DOM event model has three phases:

* **Capturing phase:** The event travels from the document toward the target.
* **Target phase:** The event reaches its target.
* **Bubbling phase:** The event travels back through ancestors toward the document.

Example:

```html
<div id="parent">
  <button id="child">Click Me</button>
</div>
```

```javascript
const parent = document.querySelector("#parent");

const child = document.querySelector("#child");

parent.addEventListener("click", () => {
  console.log("Parent clicked");
});

child.addEventListener("click", () => {
  console.log("Child clicked");
});
```

Clicking the button produces:

```text
Child clicked
Parent clicked
```

This happens because the click event bubbles from the button to its parent.

Event propagation is particularly important when multiple elements have listeners.

# 🗁 Event Capturing

By default, event listeners are registered for the bubbling phase.

You can register a capturing listener by passing `true` as the third argument.

```javascript
parent.addEventListener("click", () => {
  console.log("Parent capturing");
}, true);

child.addEventListener("click", () => {
  console.log("Child clicked");
});
```

Clicking the button produces:

```text
Parent capturing
Child clicked
```

You can also use the options object:

```javascript
parent.addEventListener("click", handleClick, {
  capture: true
});
```

The `capture` option determines whether the listener runs during capturing or bubbling.

# 🗁 stopPropagation()

The `stopPropagation()` method prevents an event from continuing through the remaining propagation path.

Example:

```javascript
parent.addEventListener("click", () => {
  console.log("Parent clicked");
});

child.addEventListener("click", (event) => {
  event.stopPropagation();

  console.log("Child clicked");
});
```

Output:

```text
Child clicked
```

The event still occurs on the button, but it does not continue bubbling to the parent.

`stopPropagation()` does not prevent other listeners on the same element from executing.

# 🗁 stopImmediatePropagation()

The `stopImmediatePropagation()` method stops further propagation and prevents other listeners registered on the same element from executing for that event.

Example:

```javascript
button.addEventListener("click", (event) => {
  console.log("First listener");

  event.stopImmediatePropagation();
});

button.addEventListener("click", () => {
  console.log("Second listener");
});
```

Output:

```text
First listener
```

The second listener does not execute.

Use this method carefully because it can interfere with other event handlers attached to the same element.

# 🗁 preventDefault()

The `preventDefault()` method prevents the browser's default action associated with an event, when that action is cancelable.

Example:

```html
<a id="link" href="https://example.com">
  Visit Website
</a>
```

```javascript
const link = document.querySelector("#link");

link.addEventListener("click", (event) => {
  event.preventDefault();

  console.log("Navigation prevented");
});
```

Clicking the link no longer performs its normal navigation.

Common use cases include:

* Preventing default form submission.
* Implementing custom link behavior.
* Preventing default context menus.
* Handling keyboard interactions.
* Implementing custom drag-and-drop behavior.

You can check whether an event's default action can be canceled:

```javascript
console.log(event.cancelable);
```

Calling `preventDefault()` does not stop event propagation.

# 🗁 preventDefault vs stopPropagation

These methods control different aspects of event behavior.

| Method | Purpose |
| --- | --- |
| `preventDefault()` | Prevents the browser's default action |
| `stopPropagation()` | Stops further event propagation |
| `stopImmediatePropagation()` | Stops propagation and remaining listeners on the current target |

For example, you can prevent a link from navigating without stopping the event from bubbling to its parent.

```javascript
link.addEventListener("click", (event) => {
  event.preventDefault();

  console.log("Navigation prevented");
});
```

# 🗁 Event Listener Options

The third argument of `addEventListener()` accepts a boolean or an options object.

Common options include:

| Option | Description |
| --- | --- |
| `capture` | Registers the listener for the capturing phase |
| `once` | Automatically removes the listener after its first invocation |
| `passive` | Indicates that the listener will not call `preventDefault()` |
| `signal` | Associates the listener with an `AbortSignal` |

**once**

The listener executes only once.

```javascript
button.addEventListener("click", () => {
  console.log("This runs once");
}, {
  once: true
});
```

**passive**

A passive listener promises not to cancel the event's default action.

```javascript
window.addEventListener("scroll", () => {
  console.log("Scrolling");
}, {
  passive: true
});
```

Calling `preventDefault()` from a passive listener has no effect.

**signal**

An `AbortController` can remove an event listener.

```javascript
const controller = new AbortController();

button.addEventListener("click", () => {
  console.log("Clicked");
}, {
  signal: controller.signal
});

// Remove the listener.
controller.abort();
```

This is useful when managing multiple event listeners or cleaning up component behavior.

# 🗁 Event Object Properties and Methods

The event object exposes useful properties and methods.

| Property or Method | Purpose |
| --- | --- |
| `type` | Event type |
| `target` | Original event target |
| `currentTarget` | Element whose listener is executing |
| `bubbles` | Indicates whether the event bubbles |
| `cancelable` | Indicates whether its default action can be canceled |
| `defaultPrevented` | Indicates whether its default action has been prevented |
| `eventPhase` | Current propagation phase |
| `timeStamp` | Time associated with event creation |
| `preventDefault()` | Prevents the default action |
| `stopPropagation()` | Stops further propagation |
| `stopImmediatePropagation()` | Stops remaining listeners and propagation |
| `composedPath()` | Returns the event's propagation path |

Example:

```javascript
button.addEventListener("click", (event) => {
  console.log("Type:", event.type);

  console.log("Target:", event.target);

  console.log("Bubbles:", event.bubbles);

  console.log("Cancelable:", event.cancelable);

  console.log("Default prevented:", event.defaultPrevented);

  console.log("Propagation path:", event.composedPath());
});
```

# 🗁 Custom Events

JavaScript allows developers to create and dispatch custom events.

Custom events are useful for communication between independent components.

Example:

```javascript
const notificationEvent = new CustomEvent("notification", {
  detail: {
    message: "Profile updated successfully",
    type: "success"
  }
});
```

Register a listener:

```javascript
document.addEventListener("notification", (event) => {
  console.log(event.detail.message);

  console.log(event.detail.type);
});
```

Dispatch the event:

```javascript
document.dispatchEvent(notificationEvent);
```

Output:

```text
Profile updated successfully
success
```

The `detail` property carries application-specific data.

# 🗁 dispatchEvent()

The `dispatchEvent()` method programmatically dispatches an event on a target.

Example:

```javascript
const button = document.querySelector("#button");

button.addEventListener("custom-action", (event) => {
  console.log("Custom action executed");

  console.log(event.detail);
});

const customEvent = new CustomEvent("custom-action", {
  detail: {
    userId: 101
  },
  bubbles: true
});

button.dispatchEvent(customEvent);
```

The registered listener executes synchronously during `dispatchEvent()`.

Custom events do not automatically perform browser actions associated with native events.

# 🗁 Event Handler Properties

DOM elements also expose event handler properties such as `onclick`, `onchange`, and `onsubmit`.

Example:

```javascript
const button = document.querySelector("#button");

button.onclick = () => {
  console.log("Button clicked");
};
```

However, assigning another function to the same event handler property replaces the previous handler.

```javascript
button.onclick = () => {
  console.log("First handler");
};

button.onclick = () => {
  console.log("Second handler");
};
```

Only the second handler remains assigned.

Using `addEventListener()` is generally preferable because it supports multiple listeners for the same event type.

# 🗁 Practical Example: Interactive Counter

HTML:

```html
<div class="counter">
  <button id="decrement" type="button">-</button>

  <span id="count">0</span>

  <button id="increment" type="button">+</button>
</div>

<button id="reset" type="button">Reset</button>
```

JavaScript:

```javascript
const countElement = document.querySelector("#count");

const incrementButton = document.querySelector("#increment");

const decrementButton = document.querySelector("#decrement");

const resetButton = document.querySelector("#reset");

let count = 0;

function updateCount() {
  countElement.textContent = count;
}

incrementButton.addEventListener("click", () => {
  count++;

  updateCount();
});

decrementButton.addEventListener("click", () => {
  count--;

  updateCount();
});

resetButton.addEventListener("click", () => {
  count = 0;

  updateCount();
});
```

This example demonstrates event listeners, callbacks, state management, and DOM updates.

# 🗁 Practical Example: Keyboard Shortcut

HTML:

```html
<div id="editor" contenteditable="true">
  Start typing...
</div>
```

JavaScript:

```javascript
document.addEventListener("keydown", (event) => {
  const isSaveShortcut =
    (event.ctrlKey || event.metaKey) &&
    event.key.toLowerCase() === "s";

  if (!isSaveShortcut) {
    return;
  }

  event.preventDefault();

  console.log("Saving document...");
});
```

This example supports Ctrl + S on Windows and Linux, and Command + S on macOS.

A production editor would connect this shortcut to its actual save operation.

# 🗁 Best Practices

* Prefer `addEventListener()` over inline HTML event attributes.
* Use named callback functions when listeners need to be removed.
* Use `removeEventListener()` or `AbortController` for cleanup.
* Understand the difference between `target` and `currentTarget`.
* Use `preventDefault()` only when replacing or intentionally canceling browser behavior.
* Avoid unnecessary use of `stopPropagation()`.
* Use passive listeners for suitable high-frequency events when the default action should not be canceled.
* Use the `once` option for one-time event handling.
* Keep event callbacks focused and delegate complex operations to separate functions.
* Use custom events for explicit communication between independent components.
* Consider keyboard accessibility when implementing pointer-based interactions.
* Clean up listeners when components or application resources are no longer needed.

# 🗁 Common Mistakes

* Calling a callback immediately instead of passing its reference to `addEventListener()`.

  Incorrect:

  ```javascript
  button.addEventListener("click", handleClick());
  ```

  Correct:

  ```javascript
  button.addEventListener("click", handleClick);
  ```

* Attempting to remove a listener with a different anonymous function.
* Confusing `event.target` with `event.currentTarget`.
* Assuming `preventDefault()` stops event propagation.
* Assuming `stopPropagation()` prevents the browser's default action.
* Using `onclick` when multiple independent listeners are required.
* Forgetting to clean up listeners when managing dynamically created components.
* Assuming every event bubbles.
* Calling `preventDefault()` from a passive listener.
* Using mouse-only interactions without keyboard alternatives.

# 🗁 Summary

DOM events make web applications interactive by allowing JavaScript to respond to browser activities and user interactions.

The most important concepts include:

| Concept | Purpose |
| --- | --- |
| `addEventListener()` | Registers an event listener |
| `removeEventListener()` | Removes an event listener |
| Event object | Provides information about an event |
| `target` | Identifies the original event target |
| `currentTarget` | Identifies the current listener target |
| Event propagation | Describes how events travel through the DOM |
| `preventDefault()` | Cancels a default browser action |
| `stopPropagation()` | Stops further propagation |
| `CustomEvent` | Creates application-specific events |
| `dispatchEvent()` | Programmatically dispatches an event |

A solid understanding of DOM events is essential for building interactive frontend applications and understanding more advanced topics such as event delegation.

# 🗁 Further Reading

* [MDN — Introduction to Events](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Events)
* [MDN — EventTarget.addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)
* [MDN — EventTarget.removeEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener)
* [MDN — Event](https://developer.mozilla.org/en-US/docs/Web/API/Event)
* [MDN — Event Bubbling](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Event_bubbling)
* [MDN — Event.preventDefault()](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault)
* [MDN — CustomEvent](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent)
* [MDN — EventTarget.dispatchEvent()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/dispatchEvent)
