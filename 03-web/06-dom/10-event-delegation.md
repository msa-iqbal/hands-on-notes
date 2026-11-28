# DOM Event Delegation

Event delegation is a JavaScript technique in which a single event listener is attached to a parent element to handle events originating from its child elements.

Instead of registering separate event listeners on multiple child elements, event delegation uses event propagation to handle interactions centrally.

It is particularly useful when working with:

* Dynamic lists.
* Tables and data grids.
* Navigation menus.
* Dropdown menus.
* Shopping carts.
* Frequently updated components.
* Large collections of interactive elements.

Event delegation helps reduce the number of event listeners and makes dynamically generated interfaces easier to manage.

# 🗁 Understanding Event Delegation

Consider a list containing multiple buttons.

HTML:

```html
<ul id="menu">
  <li><button>Home</button></li>
  <li><button>About</button></li>
  <li><button>Contact</button></li>
</ul>
```

Without event delegation, you might attach a separate listener to every button.

```javascript
const buttons = document.querySelectorAll("#menu button");

buttons.forEach((button) => {
  button.addEventListener("click", () => {
    console.log(button.textContent);
  });
});
```

This works, but every new button requires another event listener.

Event delegation solves this by attaching one listener to the parent.

```javascript
const menu = document.querySelector("#menu");

menu.addEventListener("click", (event) => {
  console.log(event.target.textContent);
});
```

When a button is clicked, its click event bubbles up to the parent `ul`.

The parent listener receives the event and can determine which child initiated it.

# 🗁 How Event Delegation Works

Event delegation relies on event bubbling.

The process works as follows:

* A user interacts with a child element.
* The browser dispatches an event on the event target.
* The event propagates through its ancestors during the bubbling phase.
* The parent element's event listener receives the event.
* JavaScript identifies the original target and determines what action to perform.

Example DOM structure:

```text
document
   |
  body
   |
  ul#menu
   |
  li
   |
  button  <-- Event target
```

The event travels upward:

```text
button → li → ul#menu → body → document
```

The listener attached to `ul#menu` can handle the button interaction without attaching a listener directly to the button.

# 🗁 Using event.target

The `event.target` property identifies the original event target.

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

When the button is clicked, the target is the button rather than the container.

However, event targets can also be nested elements.

Consider:

```html
<button id="button">
  <span>Click Me</span>
</button>
```

If the user clicks the `span`, `event.target` refers to the `span`, not the button.

This is important when implementing event delegation.

# 🗁 Using closest()

The `closest()` method searches the element itself and its ancestors for the nearest element matching a CSS selector.

It is particularly useful when event targets may be nested inside interactive elements.

Example:

```html
<div id="container">
  <button class="action">
    <span>Delete</span>
  </button>
</div>
```

```javascript
const container = document.querySelector("#container");

container.addEventListener("click", (event) => {
  const button = event.target.closest(".action");

  if (!button || !container.contains(button)) {
    return;
  }

  console.log("Action button clicked");
});
```

Even when the user clicks the nested `span`, `closest(".action")` finds the parent button.

The `container.contains(button)` check ensures that the matched button belongs to the delegated container.

This is a reliable pattern for handling nested markup.

# 🗁 Using matches()

The `matches()` method checks whether an element matches a CSS selector.

Example:

```javascript
const container = document.querySelector("#container");

container.addEventListener("click", (event) => {
  if (event.target.matches(".action")) {
    console.log("Action clicked");
  }
});
```

This works when the event target itself matches the selector.

Unlike `closest()`, `matches()` does not search parent elements.

Use `matches()` for direct target matching and `closest()` when nested elements should resolve to their nearest matching ancestor.

# 🗁 Handling Multiple Actions

A single delegated listener can handle multiple types of actions.

HTML:

```html
<div id="actions">
  <button data-action="edit">Edit</button>
  <button data-action="delete">Delete</button>
  <button data-action="view">View</button>
</div>
```

JavaScript:

```javascript
const actions = document.querySelector("#actions");

actions.addEventListener("click", (event) => {
  const button = event.target.closest("button[data-action]");

  if (!button || !actions.contains(button)) {
    return;
  }

  const action = button.dataset.action;

  switch (action) {
    case "edit":
      console.log("Editing...");
      break;

    case "delete":
      console.log("Deleting...");
      break;

    case "view":
      console.log("Viewing...");
      break;
  }
});
```

This pattern is useful for components containing multiple actions.

The `data-action` attribute identifies the operation, while the delegated listener handles the interaction.

# 🗁 Event Delegation with Dynamic Elements

One of the most important advantages of event delegation is that it works with dynamically added child elements.

Consider a list where users can add new items.

HTML:

```html
<ul id="todo-list">
  <li>
    <button class="delete">Delete</button>
    <span>Learn JavaScript</span>
  </li>
</ul>

<button id="add-item">Add Item</button>
```

JavaScript:

```javascript
const todoList = document.querySelector("#todo-list");

const addButton = document.querySelector("#add-item");

let itemCount = 1;

// Add new items.
addButton.addEventListener("click", () => {
  itemCount++;

  const item = document.createElement("li");

  item.innerHTML = `
    <button class="delete">Delete</button>
    <span>Task ${itemCount}</span>
  `;

  todoList.append(item);
});

// Handle deletion through event delegation.
todoList.addEventListener("click", (event) => {
  const deleteButton = event.target.closest(".delete");

  if (!deleteButton || !todoList.contains(deleteButton)) {
    return;
  }

  deleteButton.closest("li").remove();
});
```

The delegated listener handles both existing and newly created delete buttons.

There is no need to register additional event listeners when new items are added.

For applications that insert untrusted content, avoid building HTML with `innerHTML`. Create elements with `document.createElement()` and assign user-provided text through `textContent`.

# 🗁 Event Delegation vs Individual Event Listeners

Both approaches can handle user interactions, but they have different characteristics.

| Feature | Individual Listeners | Event Delegation |
| --- | --- | --- |
| Listener placement | On each child | On a common ancestor |
| Number of listeners | Usually more | Usually fewer |
| Dynamic elements | Requires additional registration | Usually works automatically |
| Event bubbling dependency | Not required | Required for the delegated event |
| Event target inspection | Often unnecessary | Commonly required |
| Centralized handling | Less centralized | More centralized |
| Best suited for | Independent or specialized elements | Collections of similar interactive elements |

Event delegation is not automatically faster in every situation. The best approach depends on the component structure, event frequency, and complexity of the handlers.

# 🗁 Events That Do Not Bubble

Traditional event delegation relies on bubbling, but not every event bubbles.

Examples of events that do not normally bubble include:

* `focus`
* `blur`
* `mouseenter`
* `mouseleave`
* `load`
* `unload`

For focus-related delegation, use `focusin` and `focusout`, which bubble.

Example:

```javascript
const form = document.querySelector("#form");

form.addEventListener("focusin", (event) => {
  if (event.target.matches("input")) {
    console.log("Input focused");
  }
});

form.addEventListener("focusout", (event) => {
  if (event.target.matches("input")) {
    console.log("Input lost focus");
  }
});
```

For mouse boundary interactions, `mouseover` and `mouseout` bubble, but their behavior includes transitions between descendants.

Pointer events also provide useful bubbling alternatives, such as `pointerover` and `pointerout`.

# 🗁 Event Delegation with Capture

Event delegation can also use the capturing phase.

Example:

```javascript
const container = document.querySelector("#container");

container.addEventListener("click", (event) => {
  console.log("Capturing listener");

  console.log(event.target);
}, {
  capture: true
});
```

The listener executes during the capturing phase rather than waiting for the event to bubble.

Capturing is useful when handling events before they reach their targets, including certain events whose propagation behavior requires special handling.

# 🗁 Event Delegation and stopPropagation()

Event delegation depends on events reaching the parent listener.

If an intermediate element calls `stopPropagation()`, the event may never reach the delegated listener.

Example:

```html
<div id="parent">
  <div id="child">
    <button id="button">Click Me</button>
  </div>
</div>
```

```javascript
const parent = document.querySelector("#parent");

const child = document.querySelector("#child");

const button = document.querySelector("#button");

parent.addEventListener("click", () => {
  console.log("Parent listener");
});

child.addEventListener("click", (event) => {
  event.stopPropagation();
});
```

Clicking the button prevents the event from reaching the parent during bubbling.

This is an important consideration when combining event delegation with components that stop propagation.

# 🗁 Event Delegation with Tables

Event delegation is particularly useful for tables containing many rows and actions.

HTML:

```html
<table id="users-table">
  <thead>
    <tr>
      <th>Name</th>
      <th>Action</th>
    </tr>
  </thead>

  <tbody>
    <tr data-id="101">
      <td>Alice</td>
      <td>
        <button data-action="edit">Edit</button>
        <button data-action="delete">Delete</button>
      </td>
    </tr>

    <tr data-id="102">
      <td>Bob</td>
      <td>
        <button data-action="edit">Edit</button>
        <button data-action="delete">Delete</button>
      </td>
    </tr>
  </tbody>
</table>
```

JavaScript:

```javascript
const table = document.querySelector("#users-table");

table.addEventListener("click", (event) => {
  const button = event.target.closest("button[data-action]");

  if (!button || !table.contains(button)) {
    return;
  }

  const row = button.closest("tr");

  const userId = row.dataset.id;

  const action = button.dataset.action;

  if (action === "edit") {
    console.log("Editing user:", userId);
  }

  if (action === "delete") {
    console.log("Deleting user:", userId);
  }
});
```

The table has only one delegated listener, regardless of how many rows it contains.

This is especially useful when table rows are dynamically loaded from an API.

# 🗁 Event Delegation with Forms

A form can handle interactions from multiple input elements through one delegated listener.

HTML:

```html
<form id="profile-form">
  <input name="username" type="text">

  <input name="email" type="email">

  <select name="role">
    <option value="user">User</option>
    <option value="admin">Admin</option>
  </select>
</form>
```

JavaScript:

```javascript
const form = document.querySelector("#profile-form");

form.addEventListener("input", (event) => {
  const target = event.target;

  if (target.matches("input")) {
    console.log(target.name, target.value);
  }
});

form.addEventListener("change", (event) => {
  const target = event.target;

  if (target.matches("select")) {
    console.log("Selected role:", target.value);
  }
});
```

This approach is useful for large forms, dynamically generated fields, and centralized form behavior.

# 🗁 Practical Example: Shopping Cart Actions

HTML:

```html
<div id="cart">
  <div class="cart-item" data-id="101">
    <span>Keyboard</span>

    <button data-action="increase">+</button>

    <button data-action="decrease">-</button>

    <button data-action="remove">Remove</button>
  </div>

  <div class="cart-item" data-id="102">
    <span>Mouse</span>

    <button data-action="increase">+</button>

    <button data-action="decrease">-</button>

    <button data-action="remove">Remove</button>
  </div>
</div>
```

JavaScript:

```javascript
const cart = document.querySelector("#cart");

cart.addEventListener("click", (event) => {
  const button = event.target.closest("button[data-action]");

  if (!button || !cart.contains(button)) {
    return;
  }

  const item = button.closest(".cart-item");

  const productId = item.dataset.id;

  const action = button.dataset.action;

  switch (action) {
    case "increase":
      console.log("Increase quantity:", productId);
      break;

    case "decrease":
      console.log("Decrease quantity:", productId);
      break;

    case "remove":
      item.remove();
      break;
  }
});
```

This demonstrates how a single event listener can manage multiple actions across a collection of elements.

# 🗁 Best Practices

* Attach delegated listeners to the closest common ancestor that remains stable.
* Use `event.target` to identify the original event target.
* Use `closest()` when interactive elements contain nested markup.
* Check that the matched element belongs to the delegated container.
* Use `data-action` attributes to identify different operations.
* Prefer event types that bubble when implementing delegation.
* Use `focusin` and `focusout` for delegated focus handling.
* Avoid excessive delegation to `document` when a smaller parent is sufficient.
* Keep delegated event handlers focused and readable.
* Be aware of `stopPropagation()` in nested components.
* Consider the Shadow DOM when events cross component boundaries.

# 🗁 Common Mistakes

* Assuming every DOM event bubbles.
* Attaching a delegated listener to an element that does not contain the intended targets.
* Using `event.target.matches()` when the actual target may be a nested child.
* Forgetting to verify that a matched element belongs to the delegated container.
* Using `stopPropagation()` in child components without considering parent listeners.
* Attaching too many delegated listeners to `document`.
* Assuming event delegation automatically handles events that do not propagate to the listener.
* Using event delegation when individual elements require substantially different behavior.

# 🗁 Summary

Event delegation is a technique for handling events from multiple child elements through a single listener on a common ancestor.

It relies primarily on event bubbling and commonly uses:

| API | Purpose |
| --- | --- |
| `addEventListener()` | Registers the delegated listener |
| `event.target` | Identifies the original event target |
| `closest()` | Finds the nearest matching ancestor |
| `matches()` | Checks whether an element matches a selector |
| `contains()` | Checks whether an element belongs to a container |
| `dataset` | Reads custom data attributes |
| `stopPropagation()` | Stops further event propagation |

Event delegation is particularly valuable for dynamic interfaces because newly inserted child elements can be handled without registering additional listeners.

# 🗁 Further Reading

* [MDN — Event Bubbling](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Event_bubbling)
* [MDN — Event.target](https://developer.mozilla.org/en-US/docs/Web/API/Event/target)
* [MDN — Event.currentTarget](https://developer.mozilla.org/en-US/docs/Web/API/Event/currentTarget)
* [MDN — Element.closest()](https://developer.mozilla.org/en-US/docs/Web/API/Element/closest)
* [MDN — Element.matches()](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches)
* [MDN — Element.contains()](https://developer.mozilla.org/en-US/docs/Web/API/Node/contains)
* [MDN — Event.stopPropagation()](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation)
