# React useState Hook

The `useState` Hook is a built-in React Hook that allows function components to maintain and update state.

It provides a way to store values between renders and trigger a re-render when those values change.

The `useState` Hook is commonly used for:

* Counter values.
* Form inputs.
* Toggle states.
* Modal visibility.
* Selected tabs.
* Dropdown menus.
* User interface preferences.
* Component-level data.

# 🗁 What Is useState?

`useState` is a React Hook that returns two values:

* The current state value.
* A function used to update that state.

**Basic syntax:**

```jsx
const [state, setState] = useState(initialState);
```

Where:

| Part | Description |
| --- | --- |
| `state` | Current state value |
| `setState` | State update function |
| `useState` | React Hook |
| `initialState` | Initial state value |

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

export default Counter;
```

Initially, `count` is `0`.

When the button is clicked:

* `setCount` requests a state update.
* React schedules another render.
* The component receives the updated state.
* The UI displays the new value.

# 🗁 Importing useState

Before using `useState`, import it from React.

```jsx
import { useState } from "react";
```

You can also access it through the React namespace:

```jsx
import React from "react";

function Counter() {
  const [count, setCount] = React.useState(0);

  return <p>{count}</p>;
}
```

Both approaches are valid.

The named import is commonly preferred because it makes the Hook dependency explicit.

# 🗁 Initial State

The initial state determines the value used when a component is initialized.

React supports different initial value types.

**Number:**

```jsx
const [count, setCount] = useState(0);
```

**String:**

```jsx
const [name, setName] = useState("Alice");
```

**Boolean:**

```jsx
const [isOpen, setIsOpen] = useState(false);
```

**Array:**

```jsx
const [users, setUsers] = useState([]);
```

**Object:**

```jsx
const [user, setUser] = useState({
  name: "Alice",
  age: 25,
});
```

**Null:**

```jsx
const [selectedUser, setSelectedUser] = useState(null);
```

Choose an initial value that represents the intended state of the component.

# 🗁 State Is Preserved Between Renders

A function component executes again when React renders it.

Ordinary local variables are recreated during each execution.

However, state managed by `useState` is preserved between renders for the same component instance.

**Ordinary variable:**

```jsx
function Counter() {
  let count = 0;

  function increment() {
    count++;
    console.log(count);
  }

  return <button onClick={increment}>Increment</button>;
}
```

The variable does not preserve its value across component renders.

**Using useState:**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((previousCount) => previousCount + 1);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

React preserves the state value between renders and provides the appropriate value when the component executes again.

# 🗁 Updating State

The state setter function requests an update to the corresponding state.

**Syntax:**

```jsx
setState(nextState);
```

Example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(10)}>
        Set to 10
      </button>
    </div>
  );
}
```

When the button is clicked, the next state becomes `10`.

The setter does not directly modify the current state variable.

Instead, it requests a future render with the new state.

# 🗁 Functional State Updates

When the next state depends on the previous state, use an updater function.

**Syntax:**

```jsx
setState((previousState) => {
  return nextState;
});
```

Example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((previousCount) => previousCount + 1);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

The updater function receives the previous state and returns the next state.

This approach is especially useful when multiple updates depend on the same state value.

**Multiple updates:**

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function incrementThreeTimes() {
    setCount((previous) => previous + 1);
    setCount((previous) => previous + 1);
    setCount((previous) => previous + 1);
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={incrementThreeTimes}>
        Increment Three Times
      </button>
    </div>
  );
}
```

Each updater receives the result of the preceding queued update.

The final value increases by three.

# 🗁 Lazy Initial State

Sometimes calculating the initial state requires an expensive operation.

If you pass a function to `useState`, React uses it as a lazy initializer.

**Without lazy initialization:**

```jsx
const [products, setProducts] = useState(
  loadProductsFromStorage()
);
```

The expression `loadProductsFromStorage()` is evaluated whenever the component function executes, even though React only uses its result as the initial state once for that component instance.

**With lazy initialization:**

```jsx
const [products, setProducts] = useState(() => {
  return loadProductsFromStorage();
});
```

React calls the initializer to obtain the initial state.

**Example:**

```jsx
import { useState } from "react";

function ProductList() {
  const [products, setProducts] = useState(() => {
    const storedProducts = localStorage.getItem("products");

    return storedProducts
      ? JSON.parse(storedProducts)
      : [];
  });

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Lazy initialization is useful when initial state calculation is expensive.

For server-rendered applications, browser APIs such as `localStorage` must not be accessed during server rendering. Initialize browser-dependent state safely after mounting or use an appropriate external-store solution.

# 🗁 Updating Object State

React state objects should be treated as immutable.

Do not directly modify an existing object.

**Incorrect:**

```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: "Alice",
    age: 25,
  });

  function updateAge() {
    user.age = 26;

    setUser(user);
  }

  return <p>{user.age}</p>;
}
```

This mutates the existing object and passes the same object reference back to React.

React may skip the update because the new value is considered equal to the current value under `Object.is`.

**Correct:**

```jsx
function UserProfile() {
  const [user, setUser] = useState({
    name: "Alice",
    age: 25,
  });

  function updateAge() {
    setUser((previousUser) => ({
      ...previousUser,
      age: 26,
    }));
  }

  return <p>{user.age}</p>;
}
```

The spread operator creates a new object while preserving the existing properties.

**Updating multiple properties:**

```jsx
setUser((previousUser) => ({
  ...previousUser,
  name: "Bob",
  age: 30,
}));
```

Remember that object state updates replace the previous state value. React does not automatically merge object properties when using `useState`.

# 🗁 Updating Array State

Array state should also be updated immutably.

Avoid modifying the existing array with methods such as:

* `push()`
* `pop()`
* `splice()`
* `sort()` directly on the state array.
* `reverse()` directly on the state array.

Instead, create a new array.

**Adding an item:**

```jsx
const [users, setUsers] = useState([]);

function addUser() {
  setUsers((previousUsers) => [
    ...previousUsers,
    {
      id: Date.now(),
      name: "Alice",
    },
  ]);
}
```

**Removing an item:**

```jsx
function removeUser(userId) {
  setUsers((previousUsers) =>
    previousUsers.filter((user) => user.id !== userId)
  );
}
```

**Updating an item:**

```jsx
function updateUser(userId) {
  setUsers((previousUsers) =>
    previousUsers.map((user) =>
      user.id === userId
        ? { ...user, name: "Bob" }
        : user
    )
  );
}
```

**Replacing the entire array:**

```jsx
setUsers([
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
]);
```

These patterns create new array references and help React detect state changes correctly.

# 🗁 Lazy Initialization vs Updater Functions

Both use functions, but they serve different purposes.

| Feature | Lazy initializer | State updater |
| --- | --- | --- |
| Purpose | Calculate initial state | Calculate next state |
| When used | Initial component state | During state updates |
| Receives | No arguments | Previous state |
| Syntax | `useState(() => value)` | `setState(previous => next)` |

**Lazy initializer:**

```jsx
const [count, setCount] = useState(() => 100);
```

**State updater:**

```jsx
setCount((previousCount) => previousCount + 1);
```

Do not confuse these two function patterns.

# 🗁 State Snapshot

State behaves like a snapshot associated with a particular render.

Calling a setter does not change the state variable inside the currently executing function.

**Example:**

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

When the current value is `0`, clicking the button logs:

```text
0
```

The next render will receive `1`.

This happens because `count` belongs to the current render's snapshot.

The setter schedules an update; it does not rewrite variables in an already executing function.

# 🗁 useState and React Batching

React can group multiple state updates into a single render.

This behavior is called batching.

**Example:**

```jsx
function UserProfile() {
  const [name, setName] = useState("Alice");
  const [age, setAge] = useState(25);

  function updateProfile() {
    setName("Bob");
    setAge(30);
  }

  return (
    <button onClick={updateProfile}>
      {name} - {age}
    </button>
  );
}
```

React generally processes these updates together rather than rendering separately for each setter call.

Modern React also supports automatic batching in more situations, including updates originating from promises and timers when using React's modern rendering roots.

Batching helps reduce unnecessary rendering work.

# 🗁 Initial State Is Not Reset on Every Render

The initial value passed to `useState` is used when the component instance is initialized.

Changing the initial value passed by a parent does not automatically reset existing state.

**Example:**

```jsx
function Counter({ initialCount }) {
  const [count, setCount] = useState(initialCount);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      {count}
    </button>
  );
}
```

If the parent changes `initialCount`, the existing `count` state remains unchanged.

If resetting state when a particular identity changes is required, use a component `key`:

```jsx
function App() {
  const [initialCount, setInitialCount] = useState(0);

  return (
    <>
      <Counter
        key={initialCount}
        initialCount={initialCount}
      />

      <button onClick={() => setInitialCount(10)}>
        Reset Counter Instance
      </button>
    </>
  );
}
```

Changing the key causes React to treat the component as a new instance, resetting its state.

Use this approach when resetting the entire component state is intentional.

# 🗁 useState and the Rules of Hooks

`useState` follows the same Rules of Hooks as every other Hook.

**Valid usage:**

```jsx
function Example() {
  const [name, setName] = useState("Alice");
  const [age, setAge] = useState(25);

  return <p>{name} is {age} years old.</p>;
}
```

**Invalid usage:**

```jsx
function Example({ enabled }) {
  if (enabled) {
    const [name, setName] = useState("Alice");
  }

  return <p>Example</p>;
}
```

The Hook is called conditionally.

Call `useState` at the top level of a function component or custom Hook.

# 🗁 Common useState Mistakes

**Directly mutating objects**

Always create a new object when updating object state.

**Directly mutating arrays**

Use immutable array operations such as `map`, `filter`, and spread syntax.

**Expecting immediate state changes**

The current render's state snapshot does not change after calling a setter.

**Using stale values for dependent updates**

Use functional updates when the next state depends on the previous state.

**Expecting object merging**

`useState` replaces the previous state value rather than automatically merging object properties.

**Using an expensive initializer incorrectly**

Use lazy initialization when the initial calculation is expensive.

**Using state for values that do not affect rendering**

Not every changing value needs to be state. Values that should not trigger rendering may belong in a ref or ordinary variable, depending on their purpose.

**Using an effect to calculate derived state**

Calculate values directly during rendering when they can be derived from existing props or state.

# 🗁 Best Practices

* Use descriptive state variable names.
* Keep state as simple as possible.
* Use functional updates when dependent on previous state.
* Treat objects and arrays as immutable.
* Use lazy initialization for expensive initial calculations.
* Avoid duplicating values that can be derived.
* Keep unrelated state values separate when they have independent responsibilities.
* Use a reducer when state transitions become complex.
* Use stable and meaningful component keys when resetting component state.
* Follow the Rules of Hooks.
* Keep state as close as practical to the components that need it.

# 🗁 Practical Exercises

**Exercise: Counter**

Create a counter component with:

* Increment.
* Decrement.
* Reset.
* Custom initial value.

**Exercise: Toggle**

Create a component that toggles between visible and hidden content.

Use a boolean state value.

**Exercise: User Profile**

Create an object state containing:

* Name.
* Email.
* Age.

Implement functions to update individual properties without mutating the original object.

**Exercise: Todo List**

Create an array-based todo list supporting:

* Add task.
* Remove task.
* Update task.
* Mark task as completed.

**Exercise: Lazy Initialization**

Read an initial value from browser storage using lazy initialization.

Handle the browser-only nature of storage APIs when working with server rendering.

**Exercise: State Snapshot**

Create a component that calls a setter and logs the state immediately afterward.

Observe the difference between the current render's snapshot and the next rendered value.

**Exercise: Functional Updates**

Create a button that increments a counter three times using functional state updates.

Compare it with three direct updates using the same captured state value.

# 🗁 Key Takeaways

* `useState` allows function components to maintain state.
* It returns the current state and a setter function.
* State persists between renders for the same component instance.
* Calling a setter requests a future render.
* State values behave as snapshots for each render.
* Functional updates receive the previous state.
* Lazy initialization avoids recalculating expensive initial values on every render.
* Objects and arrays should be updated immutably.
* React can batch multiple state updates.
* The initial state is not reapplied on every render.
* Changing a component key can reset its state by creating a new component instance.
* `useState` follows the Rules of Hooks.
