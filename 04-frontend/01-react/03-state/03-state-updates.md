# React State Updates

State updates are the mechanism through which React components respond to changing data.

When a user interacts with an application, data changes frequently. A button may increment a counter, a form may update user information, or a shopping cart may receive a new product.

React provides state setter functions to request these changes and coordinate the resulting renders.

Understanding state updates is essential for building predictable React applications, especially when working with complex objects, arrays, multiple updates, and asynchronous operations.

# 🗁 What Is a State Update?

A state update is a request to change the state value managed by a React component.

Consider a counter:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(count + 1);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

When the button is clicked:

* React executes the event handler.
* The handler requests a new state value using `setCount`.
* React schedules and processes the update.
* React renders the component using the updated state.
* React commits the necessary changes to the DOM.

The state variable in the currently executing render does not change immediately.

# 🗁 State Update Lifecycle

A typical state update follows this sequence:

```text
User Interaction
       |
       v
Event Handler Executes
       |
       v
State Update Requested
       |
       v
React Queues the Update
       |
       v
React Processes Updates
       |
       v
Component Renders
       |
       v
React Commits Changes
       |
       v
Updated UI
```

The rendering process has two important phases.

**Render phase**

React calls the component functions to calculate the next UI based on the updated state and props.

**Commit phase**

React applies the necessary changes to the DOM and updates the visible interface.

A render does not necessarily mean that every DOM element is recreated. React calculates the required changes and commits only the necessary updates.

# 🗁 Direct Value Updates

A direct update passes the next state value to the setter function.

```jsx
const [name, setName] = useState("Alice");

function updateName() {
  setName("Bob");
}
```

The new value does not depend on the previous state.

Another example:

```jsx
const [isOpen, setIsOpen] = useState(false);

function openModal() {
  setIsOpen(true);
}
```

Direct updates are useful when the next value is already known.

Common examples include:

* Setting a selected tab.
* Updating a form field.
* Opening or closing a modal.
* Replacing a search query.
* Selecting a product.

# 🗁 Functional State Updates

A functional update passes an updater function to the state setter.

React provides the pending state value as the function argument.

```jsx
const [count, setCount] = useState(0);

function increment() {
  setCount((previousCount) => previousCount + 1);
}
```

The updater calculates the next state from the previous state.

**General syntax:**

```jsx
setState((previousState) => {
  return nextState;
});
```

For a simple expression:

```jsx
setCount((previousCount) => previousCount + 1);
```

Use functional updates when:

* The next value depends on the previous value.
* Multiple updates may be queued.
* Updates need to compose correctly.
* The current event handler might use an older render snapshot.

Updater functions should be pure. They must calculate and return the next state without modifying external data or producing side effects.

# 🗁 Queued State Updates

React can queue multiple state updates and process them together.

Consider this example:

```jsx
function handleClick() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
}
```

Assume the current state is `0`.

Each expression reads `count` from the same render snapshot.

Therefore, all three calls request the value `1`.

The final state becomes:

```text
0 → 1
```

The updates do not automatically become:

```text
0 → 1 → 2 → 3
```

To compose multiple updates, use updater functions.

```jsx
function handleClick() {
  setCount((previousCount) => previousCount + 1);
  setCount((previousCount) => previousCount + 1);
  setCount((previousCount) => previousCount + 1);
}
```

React processes the updater functions in sequence:

```text
Initial state: 0

First updater:  0 → 1
Second updater: 1 → 2
Third updater:  2 → 3

Final state: 3
```

This behavior is important when multiple updates depend on previous state.

# 🗁 State Batching

Batching means React groups multiple state updates into a single rendering process when possible.

Consider:

```jsx
function handleClick() {
  setName("Alice");
  setAge(25);
  setIsActive(true);
}
```

React can process these updates together instead of rendering separately after every setter call.

This reduces unnecessary rendering work.

Modern React supports automatic batching across many update sources, including:

* React event handlers.
* Promise callbacks.
* Timer callbacks.
* Native event handlers.
* Other asynchronous callbacks.

**Example:**

```jsx
function handleClick() {
  setTimeout(() => {
    setCount((previousCount) => previousCount + 1);
    setIsActive(true);
  }, 1000);
}
```

With automatic batching, these updates can be processed together.

Batching does not mean state setters change the current render snapshot. It only affects how React processes updates and schedules rendering.

# 🗁 State Snapshots and Stale Values

Every render receives its own state snapshot.

An event handler created during that render also refers to the values from that render.

```jsx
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

If the current state is `0`, the console prints `0`, even though the handler requested an update to `1`.

This is expected behavior.

**Stale state example:**

```jsx
function handleClick() {
  setTimeout(() => {
    setCount(count + 1);
  }, 3000);
}
```

The callback captures the `count` value from the render in which `handleClick` executed.

If the count changes before the timeout runs, this callback may calculate its update using an outdated value.

**Better approach:**

```jsx
function handleClick() {
  setTimeout(() => {
    setCount((previousCount) => previousCount + 1);
  }, 3000);
}
```

The functional updater uses the pending state when React processes the update.

This makes the update more reliable when state may change between scheduling and execution.

# 🗁 Updating Object State Immutably

React state objects should be treated as immutable.

Instead of modifying an existing object, create a new object containing the updated properties.

**Initial state:**

```jsx
const [user, setUser] = useState({
  name: "Alice",
  email: "alice@example.com",
  age: 25,
});
```

**Incorrect update:**

```jsx
user.name = "Bob";

setUser(user);
```

This modifies the existing object and passes the same reference back to React.

React compares state values using `Object.is`. If the next state is the same reference, React may skip rendering the component.

**Correct update:**

```jsx
setUser({
  ...user,
  name: "Bob",
});
```

This creates a new object reference while preserving the unchanged properties.

**Functional immutable update:**

```jsx
setUser((previousUser) => ({
  ...previousUser,
  name: "Bob",
}));
```

This approach is preferable when the update depends on previous state.

# 🗁 Updating Nested Object State

The spread operator performs a shallow copy.

When updating a nested property, create new objects along the path to the property being changed.

**Initial state:**

```jsx
const [user, setUser] = useState({
  name: "Alice",
  address: {
    city: "Dhaka",
    country: "Bangladesh",
  },
});
```

**Updating the city:**

```jsx
setUser((previousUser) => ({
  ...previousUser,
  address: {
    ...previousUser.address,
    city: "Chittagong",
  },
}));
```

This creates:

* A new outer user object.
* A new address object.
* The unchanged properties retain their existing values.

**Multiple nested levels:**

```jsx
const [company, setCompany] = useState({
  name: "Example Inc.",
  office: {
    location: {
      city: "Dhaka",
      country: "Bangladesh",
    },
  },
});
```

Update the city:

```jsx
setCompany((previousCompany) => ({
  ...previousCompany,
  office: {
    ...previousCompany.office,
    location: {
      ...previousCompany.office.location,
      city: "Chittagong",
    },
  },
}));
```

Each modified level must receive a new object.

For deeply nested and frequently updated structures, consider normalizing the data or using a library such as Immer.

# 🗁 Updating Array State Immutably

Arrays in React state should also be treated as immutable.

Use operations that produce new arrays instead of modifying existing arrays.

**Adding an item:**

```jsx
setItems((previousItems) => [
  ...previousItems,
  "Keyboard",
]);
```

**Removing an item:**

```jsx
setItems((previousItems) =>
  previousItems.filter((item) => item !== "Mouse")
);
```

**Updating an item:**

```jsx
setItems((previousItems) =>
  previousItems.map((item) =>
    item === "Keyboard" ? "Mechanical Keyboard" : item
  )
);
```

**Prepending an item:**

```jsx
setItems((previousItems) => [
  "Monitor",
  ...previousItems,
]);
```

**Reordering an array:**

```jsx
setItems((previousItems) => {
  const nextItems = [...previousItems];

  const [movedItem] = nextItems.splice(0, 1);

  nextItems.push(movedItem);

  return nextItems;
});
```

The original array remains unchanged because the operation modifies a copy.

# 🗁 Updating Objects Inside Arrays

A common application requirement is updating one object inside an array.

Consider a task list:

```jsx
const [tasks, setTasks] = useState([
  {
    id: 1,
    title: "Learn React",
    completed: false,
  },
  {
    id: 2,
    title: "Build a project",
    completed: false,
  },
]);
```

**Mark a task as completed:**

```jsx
function completeTask(taskId) {
  setTasks((previousTasks) =>
    previousTasks.map((task) =>
      task.id === taskId
        ? { ...task, completed: true }
        : task
    )
  );
}
```

**Update a task title:**

```jsx
function updateTaskTitle(taskId, newTitle) {
  setTasks((previousTasks) =>
    previousTasks.map((task) =>
      task.id === taskId
        ? { ...task, title: newTitle }
        : task
    )
  );
}
```

**Remove a task:**

```jsx
function removeTask(taskId) {
  setTasks((previousTasks) =>
    previousTasks.filter((task) => task.id !== taskId)
  );
}
```

These patterns are useful for todo lists, product collections, user management interfaces, and dashboards.

# 🗁 Updating Multiple Related Values

Sometimes several state variables must change together to represent one logical transition.

```jsx
const [status, setStatus] = useState("idle");
const [data, setData] = useState(null);
const [error, setError] = useState(null);
```

For example, after successfully loading data:

```jsx
function handleSuccess(result) {
  setStatus("success");
  setData(result);
  setError(null);
}
```

React can batch these updates, so the component can render with the new values together.

However, multiple independent state variables can sometimes create invalid combinations.

For example:

```text
status = "loading"
data = null
error = "Request failed"
```

This might be an inconsistent application state if the intended model does not allow an error and loading status simultaneously.

When multiple values represent one logical state, consider using a single state object or a reducer to make transitions explicit.

**Grouped state example:**

```jsx
const [request, setRequest] = useState({
  status: "idle",
  data: null,
  error: null,
});
```

**Successful request:**

```jsx
setRequest({
  status: "success",
  data: result,
  error: null,
});
```

**Failed request:**

```jsx
setRequest({
  status: "error",
  data: null,
  error: "Unable to load data",
});
```

The structure makes related values easier to manage consistently.

# 🗁 State Equality and Rendering

React uses `Object.is` to compare a new state value with the current state value.

When both values are equal according to `Object.is`, React may skip rendering the component and its children.

**Example:**

```jsx
const [count, setCount] = useState(10);

function handleClick() {
  setCount(10);
}
```

The current state and requested state are both `10`.

React can skip an unnecessary update.

For objects and arrays, reference identity matters.

```jsx
const [user, setUser] = useState({
  name: "Alice",
});

function handleClick() {
  setUser(user);
}
```

The same object reference is passed back.

React may skip rendering because the reference has not changed.

Instead, create a new object when the data changes:

```jsx
setUser((previousUser) => ({
  ...previousUser,
  name: "Bob",
}));
```

**Important:** Creating a new object does not guarantee that the rendered output will visibly change. It ensures that React receives a different state reference and can process the update.

# 🗁 Avoiding Unnecessary State Updates

Not every interaction requires a state update.

For example, avoid setting state to the same value repeatedly when nothing has changed.

```jsx
function updateName(newName) {
  if (newName === name) {
    return;
  }

  setName(newName);
}
```

This guard can be useful when it avoids unnecessary application work, although React itself already performs equality checks for state updates.

Also avoid storing values that can be calculated during rendering.

**Unnecessary duplicate state:**

```jsx
const [items, setItems] = useState([]);
const [itemCount, setItemCount] = useState(0);
```

Keeping both values synchronized requires additional update logic.

**Better approach:**

```jsx
const [items, setItems] = useState([]);

const itemCount = items.length;
```

The derived value always reflects the current array.

# 🗁 Common State Update Mistakes

**Assuming setters update variables immediately**

Incorrect expectation:

```jsx
setCount(count + 1);

console.log(count); // Still the current render's value
```

The current state snapshot remains unchanged.

**Using direct updates for repeated increments**

```jsx
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);
```

These updates use the same snapshot. Use functional updates when each update depends on the previous result.

**Mutating objects**

```jsx
user.name = "Bob";
setUser(user);
```

Create a new object instead.

**Mutating arrays**

```jsx
items.push("New Item");
setItems(items);
```

Use immutable array operations instead.

**Incorrectly copying nested objects**

```jsx
setUser({
  ...user,
  address: {
    city: "Chittagong",
  },
});
```

This replaces the entire address object and discards its other properties.

Preserve the existing nested values when necessary:

```jsx
setUser({
  ...user,
  address: {
    ...user.address,
    city: "Chittagong",
  },
});
```

**Performing side effects inside updater functions**

Incorrect:

```jsx
setCount((previousCount) => {
  localStorage.setItem("count", previousCount + 1);

  return previousCount + 1;
});
```

Updater functions should be pure. Perform side effects in appropriate event handlers or effects, not inside the updater.

# 🗁 Best Practices

* Use functional updates when the next state depends on previous state.
* Treat state values as immutable.
* Create new objects and arrays when changing their contents.
* Copy every modified level of a nested structure.
* Understand that state variables represent render snapshots.
* Use batching to reduce unnecessary rendering work.
* Keep related state values consistent.
* Avoid storing redundant derived values.
* Keep updater functions pure.
* Use stable identifiers when updating objects inside arrays.
* Avoid unnecessary updates when the requested value has not changed.
* Prefer simple and predictable state transitions.

# 🗁 Practical Exercises

**Exercise: Counter Update Queue**

Create a counter with three buttons:

* Increment once.
* Increment three times.
* Increment five times.

Implement the repeated increments using functional updates.

**Exercise: Nested Profile Editor**

Create a profile object containing:

* Name.
* Email.
* Address.
* City.
* Country.

Implement independent updates for each field without mutating the original object.

**Exercise: Todo Manager**

Build a todo manager that supports:

* Adding tasks.
* Removing tasks.
* Editing task titles.
* Marking tasks as completed.
* Reordering tasks.

Use immutable array operations.

**Exercise: Shopping Cart**

Create a shopping cart that supports:

* Adding products.
* Removing products.
* Updating quantities.
* Increasing and decreasing quantities.
* Calculating the total price.

Ensure every update uses the previous state when necessary.

**Exercise: Request State**

Create a request state object with:

* `status`
* `data`
* `error`

Implement transitions for:

* Idle.
* Loading.
* Success.
* Error.

Ensure that each transition produces a consistent state object.

**Exercise: State Snapshot**

Create a button that schedules a delayed state update.

Change the state before the delay completes and compare:

* A direct update using a captured state value.
* A functional update using the pending state.

Explain the difference.

# 🗁 Key Takeaways

* State updates request changes to component state.
* React processes updates through rendering and committing.
* Direct updates pass a known next value.
* Functional updates calculate the next value from pending state.
* Multiple updates can be queued and processed together.
* Batching groups updates to reduce rendering work.
* Each render works with its own state snapshot.
* Objects and arrays must be updated immutably.
* Nested updates require copying each modified level.
* Related state values should remain consistent.
* React uses `Object.is` to compare state values.
* Pure updater functions make state transitions predictable.
