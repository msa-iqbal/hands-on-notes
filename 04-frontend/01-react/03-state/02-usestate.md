# Managing State with useState

React provides the `useState` API to manage changing data inside function components.

It allows a component to remember information between renders and update its user interface when that information changes.

In this section, `useState` is studied from the perspective of **state management**: how to initialize state, update values, manage objects and arrays, and organize component data.

The broader React Hooks concepts, including the Rules of Hooks and Hook composition, are covered in the dedicated Hooks section.

# 🗁 What Is useState?

`useState` is a React API that allows function components to manage local state.

**Import:**

```jsx
import { useState } from "react";
```

**Syntax:**

```jsx
const [state, setState] = useState(initialValue);
```

It provides two values:

* `state`: The current state value for the current render.
* `setState`: A function that requests an update to that state.

**Example:**

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default Counter;
```

**How it works:**

* The component starts with a count of `0`.
* Clicking the button requests an update.
* React processes the update.
* The component renders again with the new count.
* The interface displays the updated value.

# 🗁 Initial State

Initial state is the value used when React initializes a state variable for a component instance.

You can use different JavaScript data types as initial values.

**Number:**

```jsx
const [count, setCount] = useState(0);
```

**String:**

```jsx
const [name, setName] = useState("");
```

**Boolean:**

```jsx
const [isVisible, setIsVisible] = useState(false);
```

**Array:**

```jsx
const [items, setItems] = useState([]);
```

**Object:**

```jsx
const [user, setUser] = useState({
  name: "",
  email: "",
});
```

**Null:**

```jsx
const [selectedProduct, setSelectedProduct] = useState(null);
```

Choose an initial value that represents the expected starting condition of the component.

# 🗁 Updating State

The state setter function requests a new state value.

There are two common approaches to updating state.

**Direct update**

Pass the next value directly to the setter.

```jsx
const [name, setName] = useState("Guest");

function updateName() {
  setName("Alice");
}
```

This is appropriate when the next value is already known.

**Functional update**

Pass a function that calculates the next state from the previous state.

```jsx
const [count, setCount] = useState(0);

function increment() {
  setCount((previousCount) => previousCount + 1);
}
```

React supplies the pending state value to the updater function.

Use this approach when the next value depends on the previous value.

# 🗁 Direct Updates vs Functional Updates

Consider a counter that needs to increment three times.

**Direct updates:**

```jsx
function incrementThreeTimes() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
}
```

If `count` is initially `0`, each expression uses the same state snapshot.

All three updates request the value `1`, so the final result is `1`.

**Functional updates:**

```jsx
function incrementThreeTimes() {
  setCount((previousCount) => previousCount + 1);
  setCount((previousCount) => previousCount + 1);
  setCount((previousCount) => previousCount + 1);
}
```

React processes these updater functions in sequence:

* First update: `0` becomes `1`.
* Second update: `1` becomes `2`.
* Third update: `2` becomes `3`.

The final result is `3`.

**Practical rule:**

* Use direct updates when the next value is known independently.
* Use functional updates when calculating the next value from previous state.
* Prefer functional updates when multiple updates may be queued.

# 🗁 State as a Snapshot

React state behaves like a snapshot associated with a particular render.

Calling a setter does not immediately change the state variable inside the currently executing function.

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

On the first click:

* The current `count` is `0`.
* `setCount(1)` requests an update.
* `console.log(count)` still prints `0`.
* React processes the update and renders with `count` equal to `1`.

This behavior ensures that each render works with a consistent state snapshot.

# 🗁 Lazy Initial State

Sometimes calculating the initial state requires an expensive operation.

You can pass an initializer function to `useState` so React can calculate the initial value when initializing the component instance.

**Ordinary initialization:**

```jsx
const [data, setData] = useState(
  calculateInitialData()
);
```

JavaScript evaluates `calculateInitialData()` whenever the component function executes.

**Lazy initialization:**

```jsx
const [data, setData] = useState(
  calculateInitialData
);
```

React calls the initializer to obtain the initial state.

**Example:**

```jsx
import { useState } from "react";

function calculateInitialCount() {
  console.log("Calculating initial count...");

  return 100;
}

function Counter() {
  const [count, setCount] = useState(
    calculateInitialCount
  );

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

**Important considerations:**

* Pass the function itself, not the result of calling it.
* Initializer functions should be pure.
* React may invoke initializers more than once in development Strict Mode to detect accidental side effects.

# 🗁 Managing Object State

Objects are commonly used to represent structured component data.

For example, a user profile might contain:

```jsx
const [user, setUser] = useState({
  name: "Alice",
  email: "alice@example.com",
  age: 25,
});
```

React state should be treated as immutable. Instead of changing the existing object, create a new object with the updated properties.

**Incorrect update:**

```jsx
user.name = "Bob";

setUser(user);
```

This directly mutates the existing object.

**Correct update:**

```jsx
setUser({
  ...user,
  name: "Bob",
});
```

The spread operator copies the existing properties, and the new `name` replaces the previous value.

**Functional object update:**

```jsx
setUser((previousUser) => ({
  ...previousUser,
  age: previousUser.age + 1,
}));
```

This is particularly useful when the new object depends on the previous state.

# 🗁 Updating Nested Objects

The spread operator creates a shallow copy. Nested objects must also be copied when their properties need to change.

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

Both the outer object and the modified nested object receive new references.

Unmodified nested values can retain their existing references.

# 🗁 Managing Array State

Arrays are useful for storing collections of data.

For example:

```jsx
const [items, setItems] = useState([
  "Keyboard",
  "Mouse",
  "Monitor",
]);
```

Treat arrays in state as immutable. Use operations that create new arrays rather than modifying the existing array.

**Adding an item:**

```jsx
setItems((previousItems) => [
  ...previousItems,
  "Headphones",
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

**Replacing the entire array:**

```jsx
setItems(newItems);
```

**Common array operations:**

| Operation | Recommended approach |
| --- | --- |
| Add | Spread syntax or `concat()` |
| Remove | `filter()` |
| Update | `map()` |
| Find | `find()` |
| Check | `some()` |
| Transform | `map()` |

Avoid directly mutating state arrays with methods such as `push()`, `pop()`, `splice()`, `sort()`, and `reverse()`.

Some of these methods modify the original array. If you need to sort or reverse an array, create a copy first.

```jsx
setItems((previousItems) =>
  [...previousItems].sort()
);
```

# 🗁 Managing Multiple State Variables

A component can manage multiple independent state values.

```jsx
import { useState } from "react";

function UserForm() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [isSubscribed, setIsSubscribed] = useState(false);

  return (
    <div>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="Name"
      />

      <input
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Email"
      />

      <label>
        <input
          type="checkbox"
          checked={isSubscribed}
          onChange={(event) =>
            setIsSubscribed(event.target.checked)
          }
        />

        Subscribe to updates
      </label>
    </div>
  );
}
```

Each state variable represents a separate piece of information.

This approach is useful when values have different responsibilities or are updated independently.

# 🗁 Grouping Related State

When multiple values represent one logical entity, storing them in an object can make state easier to organize.

**Example:**

```jsx
import { useState } from "react";

function UserForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    age: "",
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value,
    }));
  }

  return (
    <div>
      <input
        name="name"
        value={formData.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <input
        name="age"
        value={formData.age}
        onChange={handleChange}
        placeholder="Age"
      />
    </div>
  );
}
```

**Use separate state variables when:**

* Values are independent.
* They have different responsibilities.
* They are updated separately.

**Use an object when:**

* Values represent one logical entity.
* Several fields belong to the same form or configuration.
* Grouping them improves readability.

Avoid combining unrelated values into one large state object.

# 🗁 Function Values in State

JavaScript functions can also be stored as state values.

However, `useState` interprets a function passed directly to it as an initializer. Similarly, a function passed directly to the setter is interpreted as an updater.

To store a function itself, wrap it in another function.

**Storing a function:**

```jsx
const [handler, setHandler] = useState(
  () => () => console.log("Hello")
);
```

**Updating the stored function:**

```jsx
setHandler(() => () => console.log("Updated"));
```

This distinction matters when the state value itself needs to be a function.

# 🗁 Resetting State

A component can reset state by passing its original value to the setter.

```jsx
import { useState } from "react";

function Counter() {
  const initialCount = 0;

  const [count, setCount] = useState(initialCount);

  function reset() {
    setCount(initialCount);
  }

  return (
    <div>
      <p>{count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <button onClick={reset}>
        Reset
      </button>
    </div>
  );
}
```

For multiple state variables, reset each value or reset the relevant state object.

React also allows you to reset a component's entire local state by changing its `key`.

```jsx
function App() {
  const [userId, setUserId] = useState(1);

  return (
    <div>
      <button onClick={() => setUserId(userId + 1)}>
        Switch User
      </button>

      <UserProfile key={userId} userId={userId} />
    </div>
  );
}
```

When the key changes, React treats the component as a new instance and initializes its state again.

This is useful when switching to a different entity should reset all of the component's local state.

# 🗁 State Update Batching

React can group multiple state updates into one rendering process. This is called batching.

**Example:**

```jsx
function handleClick() {
  setName("Alice");
  setAge(25);
  setIsActive(true);
}
```

React can process these updates together instead of rendering separately for every setter call.

Modern React supports automatic batching across many update sources, including event handlers and asynchronous callbacks.

Batching improves rendering efficiency, but it does not change the snapshot behavior of state.

# 🗁 State and Derived Values

Not every value used by a component needs to be stored as state.

If a value can be calculated from existing props or state, calculate it instead of maintaining a duplicate state value.

**Unnecessary state:**

```jsx
function ProductList({ products }) {
  const [productCount, setProductCount] = useState(
    products.length
  );

  return <p>Products: {productCount}</p>;
}
```

The product count is already available from the array.

**Better approach:**

```jsx
function ProductList({ products }) {
  const productCount = products.length;

  return <p>Products: {productCount}</p>;
}
```

Another example:

```jsx
const [quantity, setQuantity] = useState(2);
const [unitPrice, setUnitPrice] = useState(100);

const totalPrice = quantity * unitPrice;
```

The total price does not need its own state because it can be calculated from existing values.

# 🗁 State Update Patterns

The following examples demonstrate common state-management patterns.

**Toggle a boolean:**

```jsx
setIsOpen((previousValue) => !previousValue);
```

**Increment a number:**

```jsx
setCount((previousCount) => previousCount + 1);
```

**Decrement a number with a minimum:**

```jsx
setCount((previousCount) =>
  Math.max(0, previousCount - 1)
);
```

**Update one object property:**

```jsx
setUser((previousUser) => ({
  ...previousUser,
  name: "Alice",
}));
```

**Add an object to an array:**

```jsx
setProducts((previousProducts) => [
  ...previousProducts,
  {
    id: crypto.randomUUID(),
    name: "Keyboard",
    price: 80,
  },
]);
```

**Remove an object from an array:**

```jsx
setProducts((previousProducts) =>
  previousProducts.filter((product) => product.id !== id)
);
```

**Update an object inside an array:**

```jsx
setProducts((previousProducts) =>
  previousProducts.map((product) =>
    product.id === id
      ? { ...product, price: 100 }
      : product
  )
);
```

These patterns are useful in forms, dashboards, shopping carts, task managers, and other interactive applications.

# 🗁 Common State Management Mistakes

**Directly mutating objects**

Incorrect:

```jsx
user.name = "Bob";
setUser(user);
```

Correct:

```jsx
setUser((previousUser) => ({
  ...previousUser,
  name: "Bob",
}));
```

**Directly mutating arrays**

Incorrect:

```jsx
items.push("New Item");
setItems(items);
```

Correct:

```jsx
setItems((previousItems) => [
  ...previousItems,
  "New Item",
]);
```

**Ignoring previous state**

When updates depend on previous values, use functional updates.

**Duplicating derived information**

Avoid maintaining separate state for values that can be calculated from existing data.

**Expecting immediate state changes**

A setter requests an update. The current render continues using its existing state snapshot.

**Using unnecessary state variables**

Keep state minimal and avoid storing redundant information.

**Overcomplicating state objects**

Group related information, but do not combine unrelated data without a clear reason.

# 🗁 Best Practices

* Choose meaningful names for state variables.
* Use appropriate initial values.
* Use functional updates when the next value depends on previous state.
* Treat objects and arrays as immutable.
* Use lazy initialization for expensive initial calculations.
* Group related state when it improves clarity.
* Keep independent values separate when appropriate.
* Calculate derived values instead of storing duplicates.
* Reset state deliberately when changing component identity.
* Keep state structures simple and predictable.
* Use pure state updater functions.

# 🗁 Practical Exercises

**Exercise: Counter**

Build a counter with:

* Increment.
* Decrement.
* Reset.
* Increment by five.
* A minimum value of zero.

Use functional updates where appropriate.

**Exercise: Profile Editor**

Create a profile editor containing:

* Name.
* Email.
* Age.

Store the fields in an object and update them immutably.

**Exercise: Todo List**

Build a todo list that supports:

* Adding tasks.
* Removing tasks.
* Marking tasks as completed.
* Updating task descriptions.

Use immutable array operations.

**Exercise: Shopping Cart**

Create a shopping cart with:

* Product name.
* Product price.
* Quantity.
* Increase quantity.
* Decrease quantity.
* Remove product.

Calculate the total from the current cart state.

**Exercise: Lazy Initialization**

Create a component that initializes a large dataset using a function.

Compare ordinary initialization with lazy initialization and observe when the calculation executes.

**Exercise: Multiple State Updates**

Create a button that increments a counter three times.

First, use direct state updates. Then use functional state updates.

Compare the results and explain why they differ.

# 🗁 Key Takeaways

* `useState` provides local state management for React function components.
* It returns the current state value and a setter function.
* Initial state determines the starting value.
* Direct updates pass the next value to the setter.
* Functional updates calculate the next value from previous state.
* State behaves as a snapshot for each render.
* Lazy initialization is useful for expensive initial calculations.
* Objects and arrays should be updated immutably.
* Related values can be grouped into objects when appropriate.
* React batches multiple state updates to improve rendering efficiency.
* Derived values should generally be calculated instead of stored.
* Good state management requires clear ownership, minimal duplication, and predictable updates.
