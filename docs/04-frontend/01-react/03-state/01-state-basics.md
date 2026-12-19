# React State Basics

State is one of the fundamental concepts in React. It allows components to store information that can change over time and update their user interface when that information changes.

Without state, a component generally renders based on its props and other fixed values. With state, components can respond to user interactions, network responses, application events, and other changes.

Understanding state is essential for building interactive React applications.

# 🗁 What Is State?

State is data that a component manages over time.

Examples of state include:

* Whether a dropdown is open or closed.
* The current value of an input field.
* The selected tab.
* Items in a shopping cart.
* The current page in pagination.
* Whether data is loading.
* The result of an API request.

Consider a counter:

```jsx
function Counter() {
  return (
    <div>
      <p>Count: 0</p>
      <button>Increment</button>
    </div>
  );
}
```

This component always displays `0`. Clicking the button does not change anything because the component does not manage state.

A stateful counter can remember its current value and update the interface whenever the value changes.

# 🗁 State vs Props

Props and state are both important sources of data in React, but they serve different purposes.

**Props** are values passed from a parent component to a child component.

**State** is data managed by a component itself or by another state owner.

| Feature | Props | State |
| --- | --- | --- |
| Ownership | Parent component or another source | Component or state owner |
| Purpose | Pass information | Store changing information |
| Modification | Read-only from the receiving component's perspective | Updated through state APIs |
| Data flow | Parent to child | Updates trigger affected rendering |
| Reusability | Configures component behavior | Controls component behavior over time |

**Example using props:**

```jsx
function UserProfile({ name }) {
  return <h2>Welcome, {name}</h2>;
}

function App() {
  return <UserProfile name="Alice" />;
}
```

The `UserProfile` component receives its name through props.

**Example using state:**

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

The counter manages its own changing value.

A parent can also own state and pass it down through props. The important distinction is ownership, not simply where the data is displayed.

# 🗁 Why Does React Need State?

React uses state to keep track of information that affects the rendered interface.

When state changes, React schedules the component to render again so that the interface can reflect the latest state.

For example, consider a visibility toggle:

```jsx
import { useState } from "react";

function Toggle() {
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div>
      <button
        onClick={() => setIsVisible(!isVisible)}
      >
        Toggle Visibility
      </button>

      {isVisible && <p>Hello, React!</p>}
    </div>
  );
}
```

When the button is clicked:

* The current visibility value is read.
* The state update is requested.
* React schedules a render.
* The component evaluates the updated state.
* The UI displays or hides the paragraph.

State makes interactive interfaces possible without manually manipulating the DOM.

# 🗁 Understanding the useState Hook

React provides the `useState` Hook for adding state to function components.

**Syntax:**

```jsx
const [state, setState] = useState(initialValue);
```

The `useState` Hook returns an array containing:

* The current state value.
* A setter function used to request a state update.

**Example:**

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

In this example:

* `count` represents the current state value.
* `setCount` requests a state update.
* `0` is the initial state value.

The `useState` Hook is covered in detail in the dedicated Hooks section. This section focuses on understanding state as a concept and designing state correctly.

# 🗁 State Is a Snapshot

React state behaves like a snapshot for a particular render.

When React renders a component, it provides that render with a specific state value. Event handlers created during that render also see that snapshot.

Calling a setter does not directly modify the state variable inside the currently executing function.

**Example:**

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);

    console.log(count);
  }

  return (
    <button onClick={handleClick}>
      Count: {count}
    </button>
  );
}
```

When the button is clicked for the first time:

* `count` is `0` in the current render.
* `setCount(1)` requests an update.
* `console.log(count)` still prints `0`.
* React processes the update and renders with `count` equal to `1`.

This behavior is intentional.

The current render's state remains unchanged. A later render receives the updated value.

# 🗁 State Updates and Rendering

A state setter schedules an update. React determines when to process that update and render the affected component.

Conceptually:

```text
User interaction
       |
       v
Event handler executes
       |
       v
State update requested
       |
       v
React processes updates
       |
       v
Component renders again
       |
       v
React updates the DOM when necessary
```

React may batch multiple state updates to reduce unnecessary rendering work.

A component rendering again does not necessarily mean React changes every DOM element. React compares the new rendered output with the previous output and applies the necessary DOM updates.

# 🗁 State Is Local and Isolated

State declared inside a component belongs to that component instance.

Two instances of the same component have independent state.

**Example:**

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

function App() {
  return (
    <div>
      <Counter />
      <Counter />
    </div>
  );
}
```

Each counter maintains its own value.

If the first counter reaches `5`, the second counter remains at `0` until it is updated independently.

This isolation makes components reusable without unintentionally sharing internal state.

# 🗁 State Ownership

State ownership determines which component is responsible for managing a particular piece of information.

Choosing the correct owner is important for predictable application architecture.

Consider a search interface:

```jsx
function SearchBox() {
  const [query, setQuery] = useState("");

  return (
    <input
      value={query}
      onChange={(event) => setQuery(event.target.value)}
    />
  );
}
```

Here, `SearchBox` owns the search query.

If multiple components need the same query, the state may belong in their nearest common parent.

**Example:**

```jsx
import { useState } from "react";

function SearchInput({ query, onQueryChange }) {
  return (
    <input
      value={query}
      onChange={(event) =>
        onQueryChange(event.target.value)
      }
    />
  );
}

function SearchResults({ query }) {
  return <p>Searching for: {query}</p>;
}

function SearchPage() {
  const [query, setQuery] = useState("");

  return (
    <div>
      <SearchInput
        query={query}
        onQueryChange={setQuery}
      />

      <SearchResults query={query} />
    </div>
  );
}
```

`SearchPage` owns the state because both child components need access to the same information.

The general principle is to place state at the lowest common ancestor of the components that need to coordinate around it.

# 🗁 Types of State in React

React applications manage different kinds of state depending on the requirements.

**Local UI state**

State used by a single component or a small component group.

Examples:

* Dropdown visibility.
* Modal visibility.
* Selected tab.
* Input focus state.

**Shared UI state**

State needed by multiple components.

Examples:

* Active navigation item.
* Selected product variant.
* Shopping cart visibility.
* Shared filters.

**Form state**

State associated with user input and form interactions.

Examples:

* Field values.
* Validation errors.
* Submission status.
* Dirty and touched fields.

**Server state**

Data obtained from an external source, such as an API or database.

Examples:

* User profiles.
* Product catalogs.
* Orders.
* Notifications.

Server state has additional concerns, including caching, synchronization, loading, and error handling.

**URL state**

State represented in the browser's URL.

Examples:

* Search parameters.
* Pagination.
* Filters.
* Selected categories.
* Active resource identifiers.

These categories are explored in more detail throughout the frontend state-management curriculum.

# 🗁 State and JavaScript Variables

Ordinary JavaScript variables do not automatically cause React components to render again when their values change.

**Incorrect approach:**

```jsx
function Counter() {
  let count = 0;

  function increment() {
    count++;
    console.log(count);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

Clicking the button changes the local variable, but React does not know that the rendered output needs to be updated.

The component also initializes `count` to `0` again whenever it renders.

**Correct approach:**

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

React state persists between renders and its setter schedules an update.

# 🗁 State Should Be Treated as Immutable

React state should be treated as read-only.

Instead of modifying an existing state object or array, create a new value and pass it to the state setter.

**Incorrect object update:**

```jsx
user.name = "Alice";
setUser(user);
```

This directly mutates the existing object.

**Correct object update:**

```jsx
setUser({
  ...user,
  name: "Alice",
});
```

**Incorrect array update:**

```jsx
items.push("New item");
setItems(items);
```

This mutates the existing array.

**Correct array update:**

```jsx
setItems((previousItems) => [
  ...previousItems,
  "New item",
]);
```

Immutable updates make state changes easier to reason about and allow React to detect changes through reference comparisons.

# 🗁 State vs Derived Data

Not every value used by a component needs to be stored in state.

If a value can be calculated from existing props or state, it is usually better to calculate it during rendering.

**Unnecessary state:**

```jsx
function ProductList({ products }) {
  const [productCount, setProductCount] = useState(
    products.length
  );

  return <p>Products: {productCount}</p>;
}
```

The `productCount` state duplicates information already available from `products`.

It can become inconsistent when the product list changes.

**Better approach:**

```jsx
function ProductList({ products }) {
  const productCount = products.length;

  return <p>Products: {productCount}</p>;
}
```

Derived data should generally be calculated rather than stored separately.

# 🗁 When Should You Use State?

Use state when information:

* Changes over time.
* Affects the rendered output.
* Must persist across renders of the same component instance.
* Responds to user interactions or external events.
* Needs to trigger an interface update when changed.

Examples:

```jsx
const [isOpen, setIsOpen] = useState(false);

const [selectedTab, setSelectedTab] = useState("home");

const [quantity, setQuantity] = useState(1);

const [formData, setFormData] = useState({
  name: "",
  email: "",
});

const [status, setStatus] = useState("idle");
```

# 🗁 When Should You Avoid State?

Avoid storing information in state when it does not need to trigger rendering or can be derived from existing data.

Examples:

**Constant configuration**

```jsx
const MAX_ITEMS = 10;
```

**Calculated values**

```jsx
const totalPrice = quantity * unitPrice;
```

**Temporary values used only during a function execution**

```jsx
function calculateTotal(items) {
  let total = 0;

  for (const item of items) {
    total += item.price;
  }

  return total;
}
```

**DOM references**

Use `useRef` when you need to retain a mutable value or reference a DOM element without triggering rendering for every change.

The dedicated Hooks section covers refs in detail.

# 🗁 Common State Management Mistakes

**Mutating state directly**

Changing objects or arrays without creating new references can cause incorrect or unexpected behavior.

**Duplicating derived state**

Storing calculated values separately introduces synchronization problems.

**Placing state too high in the component tree**

Unnecessary global or parent-level state can increase coupling.

**Placing shared state too low**

If sibling components need to coordinate, their state may belong in a common parent.

**Expecting immediate state changes**

A setter schedules an update; it does not change the current render's state snapshot.

**Using ordinary variables for persistent UI data**

Ordinary local variables do not persist across renders.

**Creating too much state**

Excessive state makes components harder to maintain and increases the number of possible inconsistent states.

# 🗁 Best Practices

* Keep state as local as possible.
* Lift state only when multiple components need to coordinate.
* Treat state as immutable.
* Avoid storing values that can be derived.
* Use meaningful state names.
* Keep related state values organized.
* Choose the appropriate state owner.
* Avoid unnecessary duplication.
* Separate UI state from server state when their responsibilities differ.
* Understand that state updates schedule rendering rather than modifying the current render snapshot.

# 🗁 Practical Exercises

**Exercise: Counter**

Create a counter that supports:

* Increment.
* Decrement.
* Reset.
* A minimum value of zero.

**Exercise: Visibility Toggle**

Build a component that:

* Displays a message.
* Hides the message when a button is clicked.
* Displays it again when clicked.

**Exercise: Multiple Counters**

Render three instances of the same counter component.

Verify that changing one counter does not affect the others.

**Exercise: Shared Search State**

Create a search page containing:

* A search input.
* A heading showing the current search query.
* A result section displaying the query.

Manage the query in their common parent.

**Exercise: Shopping Cart**

Create a simple cart that stores:

* Product name.
* Product price.
* Quantity.

Calculate the total price from the cart items without storing the total as separate state.

# 🗁 Key Takeaways

* State represents changing information managed by a React component or another state owner.
* Props pass information between components, while state manages changing data.
* React provides `useState` for managing state in function components.
* State is a snapshot associated with a particular render.
* State updates schedule rendering.
* Each component instance maintains independent local state.
* Shared state should be owned by an appropriate common parent.
* State should be treated as immutable.
* Derived values should generally be calculated instead of stored.
* Good state architecture starts with clear ownership and minimal duplication.
