# Reconciliation

Reconciliation is the process React uses to determine what needs to change in the user interface when application data or state changes.

React applications are declarative. Developers describe what the UI should look like for a given state, and React determines how to update the actual DOM.

Instead of manually finding and modifying DOM elements, React compares the previous and next render results and calculates the necessary updates.

Understanding reconciliation helps developers write predictable components, manage component identity, preserve state correctly, and avoid unnecessary rendering work.

# 🗁 What Is Reconciliation?

Reconciliation is React's process of comparing the previous rendered element tree with the next element tree to determine the required changes.

Consider a component:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Counter</h1>
      <p>{count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

Initially, React renders:

```jsx
<div>
  <h1>Counter</h1>
  <p>0</p>
  <button>Increment</button>
</div>
```

After clicking the button, the state changes and React renders the component again.

The next result is conceptually:

```jsx
<div>
  <h1>Counter</h1>
  <p>1</p>
  <button>Increment</button>
</div>
```

React compares the previous and next results and identifies that the displayed text inside the paragraph needs to change.

It does not need to recreate the entire DOM tree.

# 🗁 Why Reconciliation Is Necessary

Modern applications frequently update their interfaces.

Examples include:

* Updating counters.
* Adding products to shopping carts.
* Displaying notifications.
* Updating form validation messages.
* Filtering search results.
* Changing navigation states.
* Loading API data.
* Updating dashboard statistics.

Without an efficient update process, applications could perform unnecessary DOM operations.

Reconciliation helps React determine the changes needed to keep the browser DOM synchronized with the rendered application.

# 🗁 React Element Trees

When React renders a component, it produces a description of the desired UI.

Consider:

```jsx
function App() {
  return (
    <div className="container">
      <h1>Hello React</h1>
      <p>Learn reconciliation.</p>
    </div>
  );
}
```

The result can be represented conceptually as a tree:

```text
App
└── div.container
    ├── h1
    │   └── "Hello React"
    └── p
        └── "Learn reconciliation."
```

When application state changes, React can produce another element tree.

React then compares the relevant previous and next results.

The tree representation is a conceptual model; React's internal implementation uses additional structures and algorithms.

# 🗁 The Basic Reconciliation Process

A simplified reconciliation workflow looks like this:

```text
State or props change
        |
        v
Component renders again
        |
        v
New React elements are produced
        |
        v
React reconciles previous and next results
        |
        v
Required changes are identified
        |
        v
React commits necessary DOM updates
```

The important distinction is that rendering and committing are different phases.

* Rendering calculates what the UI should look like.
* Reconciliation determines how the new result relates to the previous result.
* Committing applies the necessary changes to the host environment, such as the browser DOM.

# 🗁 Comparing Element Types

Element type is an important factor in determining whether React can preserve an existing component or DOM instance.

Consider:

```jsx
function App({ isAdmin }) {
  if (isAdmin) {
    return <AdminDashboard />;
  }

  return <UserDashboard />;
}
```

When `isAdmin` changes, React sees a different component type at that position.

The previous component is removed, and the new component is mounted.

This means the previous component's local state is not preserved as the state of the new component.

The same principle applies to different DOM element types.

Example:

```jsx
function Heading({ isHeading }) {
  return isHeading
    ? <h1>Hello</h1>
    : <p>Hello</p>;
}
```

Switching between `h1` and `p` changes the element type.

React replaces the corresponding element rather than treating the two types as the same element.

# 🗁 Updating Elements of the Same Type

When React encounters the same element type at the same relevant tree position, it can generally reuse the existing DOM node and update changed properties.

Example:

```jsx
function App({ active }) {
  return (
    <button
      className={active ? "active" : "inactive"}
    >
      Submit
    </button>
  );
}
```

The element type remains `button`.

When `active` changes, React can update the class rather than replacing the entire button.

The same principle applies to text content.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}
```

Changing `name` updates the displayed text while retaining the same heading element.

# 🗁 Component Identity

Component identity determines whether React treats a rendered component as the same component instance across updates.

Identity is influenced by:

* Component type.
* Position in the rendered tree.
* Key, when present.

When React preserves component identity, its state can generally be preserved.

When identity changes, React removes the old component instance and creates a new one.

Example:

```jsx
import { useState } from "react";

function Profile() {
  const [name, setName] = useState("");

  return (
    <input
      value={name}
      onChange={(event) => setName(event.target.value)}
      placeholder="Enter name"
    />
  );
}

function App() {
  return <Profile />;
}
```

As long as the component remains at the same identity in the tree, its state is preserved across ordinary parent updates.

# 🗁 How Keys Affect Reconciliation

Keys help React match elements in collections.

Consider a list:

```jsx
function UserList({ users }) {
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

Suppose the initial data is:

```javascript
const users = [
  { id: "a", name: "John" },
  { id: "b", name: "Alex" },
  { id: "c", name: "Sarah" },
];
```

Then a new user is inserted:

```javascript
const users = [
  { id: "d", name: "Michael" },
  { id: "a", name: "John" },
  { id: "b", name: "Alex" },
  { id: "c", name: "Sarah" },
];
```

React can use the stable keys to recognize the existing items and identify the newly inserted item.

Without stable keys, React may associate existing component instances with different data items when the list changes.

Keys are particularly important when list items contain local state, input elements, or other stateful descendants.

# 🗁 Moving Elements with Keys

Consider a list of stateful components:

```jsx
import { useState } from "react";

function UserCard({ user }) {
  const [message, setMessage] = useState("");

  return (
    <div>
      <h3>{user.name}</h3>

      <input
        value={message}
        onChange={(event) => setMessage(event.target.value)}
        placeholder="Write a message"
      />
    </div>
  );
}

function UserList({ users }) {
  return (
    <div>
      {users.map((user) => (
        <UserCard
          key={user.id}
          user={user}
        />
      ))}
    </div>
  );
}
```

When the order changes, stable keys allow React to match each `UserCard` with its corresponding user.

This helps preserve each component's local state.

Using array indexes for a reorderable list can cause state to appear under the wrong user.

# 🗁 Keys Can Reset Component State

Changing a component's key tells React that it represents a different identity.

Example:

```jsx
function Chat({ contact }) {
  return (
    <ChatInput
      key={contact.id}
      contact={contact}
    />
  );
}
```

When the selected contact changes, the key changes.

React treats the new `ChatInput` as a different component instance, resetting its local state.

This is useful when:

* Switching between users.
* Changing editing records.
* Resetting forms.
* Switching between independent sessions.
* Reinitializing a stateful interface.

A key is not simply a performance hint. It also participates in component identity and state preservation.

# 🗁 Position and Component Identity

React also considers a component's position in the rendered tree.

For example:

```jsx
function App({ showHeader }) {
  return (
    <div>
      {showHeader && <Header />}
      <Profile />
    </div>
  );
}
```

When `showHeader` changes, the position of `Profile` in the child sequence changes.

React's reconciliation behavior depends on the resulting tree structure, component types, and keys. A component should not be assumed to preserve state merely because its source code remains the same.

For independent stateful items in dynamic collections, stable keys provide explicit identity.

# 🗁 Component Types Must Be Stable

Defining a component inside another component can create a new component type on every parent render.

Problematic:

```jsx
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  function Counter() {
    const [value, setValue] = useState(0);

    return (
      <button onClick={() => setValue(value + 1)}>
        Value: {value}
      </button>
    );
  }

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Parent count: {count}
      </button>

      <Counter />
    </div>
  );
}
```

Every time `App` renders, a new `Counter` function is created.

React sees a different component type and may unmount the previous instance and mount a new one.

The nested component's local state can therefore be reset unexpectedly.

Better:

```jsx
import { useState } from "react";

function Counter() {
  const [value, setValue] = useState(0);

  return (
    <button onClick={() => setValue(value + 1)}>
      Value: {value}
    </button>
  );
}

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Parent count: {count}
      </button>

      <Counter />
    </div>
  );
}
```

Define components at the module level when possible.

This keeps component types stable between parent renders.

# 🗁 Conditional Rendering and Reconciliation

Conditional rendering can change the structure of a component tree.

Example:

```jsx
function Dashboard({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? (
        <UserDashboard />
      ) : (
        <LoginPage />
      )}
    </div>
  );
}
```

When `isLoggedIn` changes, React replaces the rendered component with the other component.

The previous component's local state is no longer retained as the state of the new component.

This behavior is useful when different application states should have independent component lifecycles.

However, if a component should preserve state while its visibility changes, consider keeping it in the tree and controlling its presentation instead.

```jsx
function Panel({ visible }) {
  return (
    <section hidden={!visible}>
      <ProfileForm />
    </section>
  );
}
```

Here, `ProfileForm` remains in the tree while the section is hidden, so its local state can be preserved.

This approach has different accessibility and interaction implications from removing the component entirely.

# 🗁 Preserving State at the Same Tree Position

Consider:

```jsx
function App({ user }) {
  return (
    <div>
      <Profile user={user} />
    </div>
  );
}
```

When the `user` prop changes, React can preserve the `Profile` component's state because its type and position remain the same.

If the component should start fresh for each user, use:

```jsx
function App({ user }) {
  return (
    <div>
      <Profile
        key={user.id}
        user={user}
      />
    </div>
  );
}
```

The key makes the intended identity relationship explicit.

# 🗁 Reconciliation and Rendering Performance

Reconciliation is part of React's rendering process, but it is important to distinguish it from browser DOM updates.

A component can render again without causing every DOM element to be recreated.

For example:

```jsx
function Profile({ user }) {
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

If the component renders again but its output remains equivalent, React may not need to apply meaningful DOM changes.

This distinction matters because:

* A component rendering again does not necessarily mean the DOM is rebuilt.
* Reconciliation can identify that some elements do not need updates.
* DOM updates are only part of the overall rendering cost.
* Expensive calculations and component execution can still matter even when the DOM remains unchanged.

Performance optimization should be based on actual measurements rather than assumptions.

# 🗁 Reconciliation and React.memo

`React.memo` can skip rendering a component when its props have not changed according to React's comparison.

Example:

```jsx
import { memo } from "react";

const UserCard = memo(function UserCard({ user }) {
  console.log("UserCard rendered");

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
});
```

When the parent renders again, React can reuse the previous rendered result if the props compare equal.

However, `React.memo` is not a replacement for reconciliation.

React still needs to manage the component tree and determine the necessary updates.

Memoization is an optimization technique, not a requirement for correct reconciliation.

# 🗁 Reconciliation and Immutable State

React applications should generally treat state arrays and objects as immutable.

Incorrect:

```jsx
function TodoList() {
  const [todos, setTodos] = useState([
    "Learn React",
    "Build an application",
  ]);

  function addTodo() {
    todos.push("Practice reconciliation");

    setTodos(todos);
  }

  return null;
}
```

This mutates the existing array and passes the same reference back to the state setter.

React may ignore the update because the new state is identical to the previous state by reference.

Better:

```jsx
function TodoList() {
  const [todos, setTodos] = useState([
    "Learn React",
    "Build an application",
  ]);

  function addTodo() {
    setTodos((previousTodos) => [
      ...previousTodos,
      "Practice reconciliation",
    ]);
  }

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo}>
          {todo}
        </li>
      ))}
    </ul>
  );
}
```

Creating a new array makes the state transition explicit and allows React to detect the changed state.

For dynamic data, use stable unique identifiers instead of the task text as keys when duplicate task names are possible.

# 🗁 Common Reconciliation Mistakes

| Mistake | Consequence | Better approach |
| --- | --- | --- |
| Using unstable keys | Incorrect component identity | Use stable identifiers |
| Using array indexes for reorderable lists | State can become associated with the wrong item | Use data IDs |
| Defining components inside components | Component types change between renders | Define components outside |
| Changing keys unnecessarily | Components remount and lose local state | Keep keys stable |
| Expecting different component types to preserve state | Previous component state is discarded | Understand component identity |
| Mutating state directly | React may not detect the update correctly | Use immutable updates |
| Assuming every render updates the DOM | Incorrect performance assumptions | Separate rendering from committing |
| Using memoization everywhere | Added complexity without guaranteed benefit | Measure before optimizing |

# 🗁 Best Practices

* Understand the difference between rendering, reconciliation, and committing.
* Keep component types stable.
* Define reusable components outside their parent components.
* Use stable keys for dynamic lists.
* Use keys intentionally when component state should reset.
* Avoid unnecessary key changes.
* Use immutable state updates.
* Understand how component type and tree position affect identity.
* Use `React.memo` only when it provides measurable value.
* Profile performance before applying optimizations.
* Keep component structure predictable.

# 🗁 Practice Exercises

**Exercise: Counter Reconciliation**

Create a counter component.

Requirements:

* Display a counter value.
* Update the value through state.
* Observe how React updates the rendered text.
* Add unrelated UI elements and observe which DOM elements remain unchanged.

**Exercise: Component Identity**

Create two components:

* `UserProfile`.
* `AdminProfile`.

Requirements:

* Render one based on a condition.
* Switch between them.
* Observe how their local state behaves.
* Compare their component identities.

**Exercise: List Reordering**

Create a list of stateful input components.

Requirements:

* Give every item a stable ID.
* Add an item at the beginning.
* Remove an item.
* Reorder the collection.
* Compare stable keys with array indexes.
* Observe how input state is preserved.

**Exercise: Resetting Component State**

Create a profile editor.

Requirements:

* Display an input field.
* Switch between different users.
* Preserve input state when appropriate.
* Use a key to reset the editor when changing users.

**Exercise: Stable Component Types**

Create a parent component with a child component.

Requirements:

* First define the child inside the parent.
* Observe what happens to its state when the parent updates.
* Move the child definition outside the parent.
* Compare the results.

**Exercise: Rendering Performance**

Build a dashboard containing several components.

Requirements:

* Add state to the parent.
* Track child component renders.
* Experiment with `React.memo`.
* Use React Developer Tools Profiler.
* Compare the results.

# 🗁 Key Takeaways

* Reconciliation is React's process for comparing previous and next rendered results.
* React uses element types, tree positions, and keys to determine component identity.
* Rendering does not automatically mean the entire DOM is recreated.
* React can update existing DOM elements when their types remain compatible.
* Different component types generally cause the previous component instance to be replaced.
* Stable keys help React match collection items across renders.
* Changing a key intentionally resets component state.
* Defining components inside other components can create unstable component identities.
* Immutable state updates help React detect changes predictably.
* `React.memo` can skip some component renders but does not replace reconciliation.
* Understanding reconciliation helps prevent state bugs and unnecessary rendering work.
