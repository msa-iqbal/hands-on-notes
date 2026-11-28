# Portals in React

React Portals provide a way to render a component's children into a different location in the DOM tree without changing their position in the React component tree.

They are especially useful when building interfaces that need to escape the layout constraints of their parent elements.

Common use cases include:

* Modals and dialogs.
* Tooltips.
* Dropdown menus.
* Notifications.
* Toast messages.
* Floating action panels.
* Overlay components.

Portals allow React components to maintain their normal React relationships while rendering their DOM elements elsewhere.

# 🗁 Understanding the Problem Portals Solve

Consider a modal component rendered inside a container with CSS properties such as:

```css
.container {
  position: relative;
  overflow: hidden;
  transform: translateZ(0);
}
```

These properties can affect how child elements are positioned and displayed.

For example:

* `overflow: hidden` can clip content extending beyond the container.
* Certain positioned elements can be constrained by their containing blocks.
* Transforms can create new containing blocks and stacking contexts.
* A child element may appear behind another element because of stacking-context rules.

Increasing `z-index` does not always solve these problems because stacking contexts have their own ordering rules.

A modal rendered inside the container may therefore fail to cover the entire screen.

Portals solve this problem by allowing the modal's DOM elements to be rendered elsewhere, commonly directly under `document.body`.

# 🗁 Understanding React Portals

A normal React component renders its output inside its parent DOM element.

Example:

```jsx
function App() {
  return (
    <div id="app">
      <Dashboard />
    </div>
  );
}
```

The resulting DOM structure might look like this:

```text
body
└── div#app
    └── Dashboard
```

With a portal, a component can render its children into a different DOM container.

```text
body
├── div#app
│   └── Dashboard
│
└── div#modal-root
    └── Modal
```

The important distinction is:

* The React component remains part of the original React tree.
* Its DOM output is inserted into the specified portal container.

# 🗁 createPortal

React provides the `createPortal` function from the `react-dom` package.

Syntax:

```jsx
createPortal(children, domNode);
```

Parameters:

* `children`: React elements that should be rendered.
* `domNode`: An existing DOM node where the elements should be inserted.

Example:

```jsx
import { createPortal } from "react-dom";

function Modal() {
  return createPortal(
    <div className="modal">
      <h2>Hello from a Portal</h2>
    </div>,
    document.body
  );
}
```

The modal is rendered directly inside `document.body`, even though the `Modal` component can be used inside another React component.

# 🗁 Creating a Modal with Portals

First, create a modal component.

```jsx
import { createPortal } from "react-dom";

function Modal({ children, onClose }) {
  return createPortal(
    <div className="modal-backdrop">
      <div className="modal">
        <button onClick={onClose}>
          Close
        </button>

        {children}
      </div>
    </div>,
    document.body
  );
}

export default Modal;
```

Use the modal in the application:

```jsx
import { useState } from "react";
import Modal from "./Modal";

function App() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <h1>React Portal Example</h1>

      <button onClick={() => setIsOpen(true)}>
        Open Modal
      </button>

      {isOpen && (
        <Modal onClose={() => setIsOpen(false)}>
          <h2>Welcome</h2>
          <p>This modal is rendered through a portal.</p>
        </Modal>
      )}
    </div>
  );
}

export default App;
```

Example CSS:

```css
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 1000;

  display: flex;
  align-items: center;
  justify-content: center;

  background: rgb(0 0 0 / 50%);
}

.modal {
  width: min(90%, 500px);
  padding: 24px;

  background: white;
  border-radius: 12px;
}
```

The modal can now render outside the DOM hierarchy of the application container.

# 🗁 Creating a Dedicated Portal Container

Rendering directly into `document.body` is convenient, but larger applications may benefit from dedicated portal containers.

Example HTML:

```html
<!doctype html>
<html lang="en">
  <head>
    <title>React Portals</title>
  </head>

  <body>
    <div id="root"></div>

    <div id="modal-root"></div>

    <div id="toast-root"></div>

    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

The application can retrieve the modal container:

```jsx
import { createPortal } from "react-dom";

function Modal({ children }) {
  const modalRoot = document.getElementById("modal-root");

  if (!modalRoot) {
    throw new Error("Modal root element was not found.");
  }

  return createPortal(
    <div className="modal-backdrop">
      <div className="modal">
        {children}
      </div>
    </div>,
    modalRoot
  );
}
```

A dedicated container makes it easier to organize different types of overlays.

# 🗁 React Tree vs DOM Tree

One of the most important characteristics of portals is that the React tree and DOM tree can be different.

Consider this example:

```jsx
function Parent() {
  return (
    <div onClick={() => console.log("Parent clicked")}>
      <Modal>
        <button>Click Me</button>
      </Modal>
    </div>
  );
}
```

Even if the modal is rendered outside the parent DOM element, the modal remains a React child of `Parent`.

This means React's component relationships are preserved.

Understanding this distinction helps explain how context and event propagation behave with portals.

# 🗁 Event Bubbling Through Portals

Events originating inside a portal propagate according to the React component tree, not the physical DOM tree.

Example:

```jsx
import { createPortal } from "react-dom";

function Modal() {
  return createPortal(
    <button>
      Click Inside Modal
    </button>,
    document.body
  );
}

function App() {
  return (
    <div
      onClick={() => {
        console.log("Parent clicked");
      }}
    >
      <h1>Portal Example</h1>

      <Modal />
    </div>
  );
}
```

Clicking the button triggers the parent React event handler.

Although the button exists elsewhere in the DOM, React still recognizes its component-tree relationship with `App`.

This behavior is important when handling:

* Modal interactions.
* Click-outside detection.
* Event delegation.
* Nested interactive components.

If an event should not reach a parent React handler, it can be stopped with:

```jsx
<button
  onClick={(event) => event.stopPropagation()}
>
  Click Me
</button>
```

# 🗁 Context Inside Portals

React context works normally inside portals.

A portal does not break the React component tree.

Example:

```jsx
import {
  createContext,
  useContext,
} from "react";

import { createPortal } from "react-dom";

const ThemeContext = createContext("light");

function Modal() {
  const theme = useContext(ThemeContext);

  return createPortal(
    <div className={`modal ${theme}`}>
      Current theme: {theme}
    </div>,
    document.body
  );
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Modal />
    </ThemeContext.Provider>
  );
}
```

The modal receives the `dark` theme even though its DOM elements are rendered outside the provider's DOM subtree.

Context follows React component relationships rather than physical DOM placement.

# 🗁 Conditional Rendering with Portals

Portals can be rendered conditionally like normal React components.

Example:

```jsx
import { useState } from "react";
import { createPortal } from "react-dom";

function Modal({ isOpen, children }) {
  if (!isOpen) {
    return null;
  }

  return createPortal(
    <div className="modal-backdrop">
      <div className="modal">
        {children}
      </div>
    </div>,
    document.body
  );
}

function App() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>
        Open
      </button>

      <Modal isOpen={isOpen}>
        <h2>Modal Content</h2>

        <button onClick={() => setIsOpen(false)}>
          Close
        </button>
      </Modal>
    </>
  );
}
```

When `isOpen` becomes false, the modal returns `null` and its portal content is removed.

# 🗁 Building a Toast Notification with Portals

Portals are also useful for notifications that should appear above the main application interface.

Example:

```jsx
import { createPortal } from "react-dom";

function Toast({ message }) {
  const toastRoot = document.getElementById("toast-root");

  if (!toastRoot) {
    throw new Error("Toast root element was not found.");
  }

  return createPortal(
    <div className="toast">
      {message}
    </div>,
    toastRoot
  );
}

export default Toast;
```

Usage:

```jsx
import { useState } from "react";
import Toast from "./Toast";

function App() {
  const [showToast, setShowToast] = useState(false);

  return (
    <div>
      <button onClick={() => setShowToast(true)}>
        Show Notification
      </button>

      {showToast && (
        <Toast message="Your changes have been saved." />
      )}
    </div>
  );
}
```

Example CSS:

```css
.toast {
  position: fixed;
  right: 20px;
  bottom: 20px;

  padding: 14px 20px;

  color: white;
  background: #222;
  border-radius: 8px;
}
```

A complete toast system would also manage dismissal, timing, multiple notifications, and accessibility announcements.

# 🗁 Portals and Accessibility

Rendering a modal through a portal does not automatically make it accessible.

A production modal should consider:

* Keyboard navigation.
* Focus management.
* Focus restoration.
* Escape-key handling.
* Accessible naming.
* Modal semantics.
* Background interaction restrictions.
* Screen reader announcements.

For a modal dialog, the appropriate semantic structure commonly includes:

```jsx
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title"
>
  <h2 id="dialog-title">
    Confirm Action
  </h2>

  <p>Are you sure you want to continue?</p>
</div>
```

A complete implementation must also ensure that keyboard focus remains within the dialog while it is open and returns to the triggering element when the dialog closes.

For complex dialogs, using a well-tested accessible dialog primitive or native HTML `<dialog>` element is often preferable to implementing all focus behavior manually.

# 🗁 Portals and CSS Stacking Contexts

One of the main benefits of portals is escaping unwanted ancestor stacking contexts.

Consider:

```css
.sidebar {
  position: relative;
  z-index: 10;
  transform: translateX(0);
}

.modal {
  position: fixed;
  z-index: 9999;
}
```

The modal's large `z-index` does not guarantee that it will appear above elements belonging to a higher stacking context.

A portal can move the modal outside the sidebar's stacking context.

However, portals do not eliminate all stacking-context rules.

The portal's destination element still participates in its own DOM hierarchy and stacking contexts.

Choose a suitable portal destination and define a consistent overlay-layer strategy.

# 🗁 Portals and Server-Side Rendering

Portals require a DOM destination.

The browser's `document` object does not exist during server rendering.

Therefore, accessing `document.body` directly during server rendering can cause errors.

A common solution is to create the portal only after the component mounts.

Example:

```jsx
import {
  useEffect,
  useState,
} from "react";

import { createPortal } from "react-dom";

function Modal({ children }) {
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    setMounted(true);
  }, []);

  if (!mounted) {
    return null;
  }

  return createPortal(
    <div className="modal">
      {children}
    </div>,
    document.body
  );
}
```

The component initially renders without the portal.

After mounting in the browser, it creates the portal.

This pattern is useful in applications that support server-side rendering.

# 🗁 Portals vs Normal Rendering

| Feature | Normal Rendering | Portal Rendering |
| --- | --- | --- |
| DOM location | Inside the parent DOM hierarchy | In a specified DOM container |
| React tree relationship | Preserved | Preserved |
| Context access | Supported | Supported |
| React event propagation | Through React tree | Through React tree |
| DOM event location | Parent DOM hierarchy | Portal destination hierarchy |
| Common use | Normal page content | Modals, overlays, notifications |

Portals change where elements are mounted in the DOM, not how React manages their component relationships.

# 🗁 Common Portal Mistakes

**Assuming portals create separate React roots**

A portal does not create an independent React application. It remains part of the original React tree.

**Expecting DOM event propagation**

React event propagation follows the React tree, while native DOM event propagation follows the actual DOM hierarchy.

**Ignoring accessibility**

A portal alone does not provide keyboard navigation, focus trapping, or dialog semantics.

**Using an invalid portal destination**

The destination must be an existing DOM node.

**Accessing document during server rendering**

Browser globals must not be accessed in code that executes during server rendering.

**Assuming portals solve every z-index issue**

The destination still participates in normal CSS stacking-context rules.

**Creating unnecessary portal containers**

Use portals when there is a meaningful DOM-placement requirement, not simply because a component is reusable.

# 🗁 Portals Best Practices

* Use portals for overlays and components that need to escape ancestor layout constraints.
* Keep the React component hierarchy logical.
* Use dedicated portal containers when they improve organization.
* Remember that React events propagate through the React tree.
* Remember that native DOM events follow the DOM tree.
* Implement appropriate focus management and keyboard interaction.
* Use semantic HTML and accessible dialog attributes.
* Handle missing portal containers explicitly.
* Account for server-side rendering.
* Establish a consistent stacking-context and overlay strategy.
* Prefer existing accessible primitives for complex modal and dialog behavior.

# 🗁 Practical Exercises

**Exercise: Build a Basic Modal**

Create a modal component using `createPortal`.

* Create a dedicated modal container.
* Render modal content through a portal.
* Add open and close controls.
* Add a backdrop.
* Prevent accidental modal closure when clicking inside the dialog.

**Exercise: Build a Toast System**

Create a notification component.

* Create a dedicated toast container.
* Render notifications through portals.
* Support success and error messages.
* Allow users to dismiss notifications.
* Display multiple notifications.

**Exercise: Explore Event Propagation**

Build a parent component with an event handler.

* Render a child component through a portal.
* Add a click handler to the portal content.
* Observe how React event propagation behaves.
* Compare it with native DOM event propagation.

**Exercise: Build an Accessible Dialog**

Create a modal dialog.

* Add appropriate dialog semantics.
* Move focus into the dialog when it opens.
* Support Escape-key dismissal.
* Prevent background interaction while open.
* Restore focus to the triggering element when it closes.

**Exercise: Explore Stacking Contexts**

Create a page with multiple positioned elements.

* Add a container with `overflow: hidden`.
* Add a transformed parent element.
* Render an overlay normally.
* Render another overlay through a portal.
* Compare their positioning and stacking behavior.

# 🗁 Key Takeaways

* Portals allow React elements to render into a different DOM location.
* React provides `createPortal` from `react-dom`.
* Portals are especially useful for modals, dialogs, tooltips, and notifications.
* Portal elements remain part of their original React component tree.
* Context continues to work inside portals.
* React event propagation follows the React tree.
* Native DOM event propagation follows the actual DOM tree.
* Portals can help escape ancestor overflow and stacking-context constraints.
* A portal does not automatically provide accessibility.
* Server-rendered applications must account for the absence of browser DOM APIs.

React Portals provide a powerful way to separate DOM placement from component organization while preserving React's normal rendering and interaction model.
