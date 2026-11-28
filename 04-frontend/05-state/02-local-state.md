# Local State

Local state is application data managed within a specific component or a small group of closely related components.

It controls how an individual component behaves and responds to user interactions.

Examples include:

* Whether a dropdown is open.
* Whether a modal is visible.
* The current value of an input.
* Which tab is selected.
* Whether a password is visible.
* A component's loading status.
* The current step of a multi-step interface.

Local state is one of the fundamental concepts in React development.

It allows components to manage their own behavior without requiring a centralized state management solution.

# 🗁 What Is Local State?

Consider a password visibility toggle.

The visibility state only matters to the password input component.

```tsx
import { useState } from "react";

function PasswordInput() {
  const [visible, setVisible] = useState(false);

  return (
    <div>
      <input
        type={visible ? "text" : "password"}
        placeholder="Enter password"
      />

      <button
        type="button"
        onClick={() => setVisible((current) => !current)}
      >
        {visible ? "Hide Password" : "Show Password"}
      </button>
    </div>
  );
}
```

Here:

* `visible` is local state.
* `setVisible` updates the state.
* The component controls its own behavior.
* Other components do not need direct access to this value.

Local state keeps component-specific information close to the component responsible for it.

# 🗁 Why Use Local State?

Not every state value needs to be shared across an application.

For example, consider a dropdown menu:

```tsx
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button
        type="button"
        aria-expanded={isOpen}
        onClick={() => setIsOpen((current) => !current)}
      >
        Menu
      </button>

      {isOpen && (
        <div>
          <a href="/profile">Profile</a>
          <a href="/settings">Settings</a>
        </div>
      )}
    </div>
  );
}
```

The dropdown's open state belongs to the dropdown component.

Putting this value in a global store would add unnecessary complexity.

**Benefits of local state:**

* Simple implementation.
* Clear state ownership.
* Reduced architectural complexity.
* Easier component testing.
* Fewer unnecessary dependencies.
* Better separation of component responsibilities.
* Less coordination between unrelated components.

# 🗁 Managing Local State with useState

React's `useState` hook is the most common way to manage local component state.

Syntax:

```tsx
const [state, setState] = useState(initialValue);
```

Where:

* `state` is the current state value.
* `setState` schedules a state update.
* `initialValue` defines the initial state.

Example:

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>{count}</h2>

      <button
        type="button"
        onClick={() => setCount(count + 1)}
      >
        Increment
      </button>
    </div>
  );
}
```

React schedules another render when the state is updated to a different value according to its state update behavior.

# 🗁 Different Types of Local State

Local state can represent different kinds of information.

**Boolean state**

Used for conditions such as visibility, selection, and activation.

```tsx
const [isOpen, setIsOpen] = useState(false);
```

**String state**

Used for text input, search queries, and selected text values.

```tsx
const [search, setSearch] = useState("");
```

**Numeric state**

Used for counters, quantities, and selected indexes.

```tsx
const [quantity, setQuantity] = useState(1);
```

**Array state**

Used for collections of locally managed values.

```tsx
const [items, setItems] = useState<string[]>([]);
```

**Object state**

Used for related values that belong to the same component.

```tsx
const [user, setUser] = useState({
  name: "",
  email: "",
});
```

Choose a state structure that reflects the actual relationship between the values.

# 🗁 Updating Local State

React state should be updated through its setter rather than modified directly.

Incorrect:

```tsx
const [count, setCount] = useState(0);

function increment() {
  count = count + 1;
}
```

Correct:

```tsx
const [count, setCount] = useState(0);

function increment() {
  setCount(count + 1);
}
```

The setter schedules a React state update.

# 🗁 Functional State Updates

When the next state depends on the previous state, use the functional update form.

```tsx
setCount((previousCount) => previousCount + 1);
```

This is especially important when multiple updates are scheduled before React processes them.

Consider:

```tsx
function incrementThreeTimes() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
}
```

These updates all calculate their next value from the same render's `count`.

If the initial count is `0`, the resulting value is `1`, not `3`.

Use functional updates:

```tsx
function incrementThreeTimes() {
  setCount((current) => current + 1);
  setCount((current) => current + 1);
  setCount((current) => current + 1);
}
```

Now each update is calculated from the preceding queued update.

The final value increases by three.

# 🗁 Managing Boolean State

Boolean state is useful for controlling component visibility and interaction states.

Example:

```tsx
function Modal() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button
        type="button"
        onClick={() => setIsOpen(true)}
      >
        Open Modal
      </button>

      {isOpen && (
        <div role="dialog" aria-modal="true" aria-labelledby="modal-title">
          <h2 id="modal-title">Confirmation</h2>

          <p>Are you sure?</p>

          <button
            type="button"
            onClick={() => setIsOpen(false)}
          >
            Close
          </button>
        </div>
      )}
    </>
  );
}
```

This example demonstrates conditional rendering driven by local state. A production modal must also implement proper focus management, keyboard interaction, and background interaction handling; use the native `<dialog>` element or an established accessible dialog primitive when appropriate.

Boolean state commonly represents:

* `isOpen`
* `isVisible`
* `isLoading`
* `isDisabled`
* `isSelected`
* `isExpanded`
* `hasError`

Use descriptive names that clearly communicate what the boolean represents.

# 🗁 Managing String State

String state is frequently used for form fields and search inputs.

Example:

```tsx
function SearchBox() {
  const [query, setQuery] = useState("");

  return (
    <div>
      <input
        type="search"
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search products"
      />

      <p>Search query: {query}</p>
    </div>
  );
}
```

The input is controlled because its displayed value comes from React state.

String state can also represent:

* Selected categories.
* Status messages.
* Text filters.
* Active navigation identifiers.
* User-entered descriptions.

# 🗁 Managing Numeric State

Numeric state is useful for counters, quantities, pagination, and selected indexes.

Example:

```tsx
function QuantitySelector() {
  const [quantity, setQuantity] = useState(1);

  function increase() {
    setQuantity((current) => current + 1);
  }

  function decrease() {
    setQuantity((current) => Math.max(1, current - 1));
  }

  return (
    <div>
      <button
        type="button"
        onClick={decrease}
        disabled={quantity <= 1}
      >
        -
      </button>

      <span>{quantity}</span>

      <button
        type="button"
        onClick={increase}
      >
        +
      </button>
    </div>
  );
}
```

The minimum quantity is maintained through the update logic.

# 🗁 Managing Array State

Array state is useful for lists and collections.

Example:

```tsx
function TodoList() {
  const [tasks, setTasks] = useState<string[]>([]);

  function addTask() {
    setTasks((current) => [
      ...current,
      `Task ${current.length + 1}`,
    ]);
  }

  function removeTask(task: string) {
    setTasks((current) =>
      current.filter((item) => item !== task)
    );
  }

  return (
    <div>
      <button type="button" onClick={addTask}>
        Add Task
      </button>

      <ul>
        {tasks.map((task) => (
          <li key={task}>
            {task}

            <button
              type="button"
              onClick={() => removeTask(task)}
            >
              Remove
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

Important array operations include:

| Operation | Typical approach |
| --- | --- |
| Add item | Spread syntax |
| Remove item | `filter()` |
| Update item | `map()` |
| Find item | `find()` |
| Check item | `some()` |
| Reorder items | Copy and sort |

Avoid directly modifying an existing state array using methods such as `push()`, `pop()`, or `splice()`.

These methods mutate the original array.

# 🗁 Managing Object State

Object state is useful when several related values belong to one component.

Example:

```tsx
type User = {
  name: string;
  email: string;
  age: number;
};

function UserForm() {
  const [user, setUser] = useState<User>({
    name: "",
    email: "",
    age: 0,
  });

  function updateName(name: string) {
    setUser((current) => ({
      ...current,
      name,
    }));
  }

  return (
    <div>
      <input
        value={user.name}
        onChange={(event) => updateName(event.target.value)}
        placeholder="Name"
      />

      <p>{user.name}</p>
    </div>
  );
}
```

The spread operator preserves the other properties while replacing the updated property.

Remember that React state updates replace the state value rather than automatically merging object properties.

# 🗁 Local State and Immutability

React treats state as a snapshot associated with a particular render.

Objects and arrays stored in state should be treated as immutable.

Incorrect object update:

```tsx
const [user, setUser] = useState({
  name: "Alex",
  age: 25,
});

function updateAge() {
  user.age = 26;

  setUser(user);
}
```

Correct object update:

```tsx
function updateAge() {
  setUser((current) => ({
    ...current,
    age: 26,
  }));
}
```

Incorrect array update:

```tsx
const [items, setItems] = useState<string[]>([]);

function addItem() {
  items.push("New Item");

  setItems(items);
}
```

Correct array update:

```tsx
function addItem() {
  setItems((current) => [
    ...current,
    "New Item",
  ]);
}
```

Immutable updates make changes easier to detect and reason about.

# 🗁 Initializing Local State

A state initializer can be a value or a function.

**Direct initialization**

```tsx
const [count, setCount] = useState(0);
```

**Lazy initialization**

```tsx
const [preferences, setPreferences] = useState(() => {
  return {
    theme: "light",
    language: "en",
  };
});
```

The lazy initializer function is used to calculate the initial state when the component initializes.

This can be useful when initialization requires an expensive calculation.

For example:

```tsx
const [items, setItems] = useState(() => {
  return Array.from(
    { length: 1000 },
    (_, index) => `Item ${index + 1}`
  );
});
```

React uses the initial state for that component instance. Changing the initializer later does not automatically reset the existing state.

# 🗁 Local State and Component Rendering

When local state changes, React schedules the component to render again.

Example:

```tsx
function Profile() {
  const [name, setName] = useState("Alex");

  console.log("Profile rendered");

  return (
    <div>
      <h2>{name}</h2>

      <button
        type="button"
        onClick={() => setName("Jordan")}
      >
        Change Name
      </button>
    </div>
  );
}
```

After the state update, React evaluates the component again and updates the necessary parts of the UI.

Important details:

* A state update schedules rendering; it does not immediately mutate the current render's state variable.
* Each render receives a snapshot of state.
* State updates may be batched.
* React may skip rendering work when the next state is identical according to its state comparison.
* Rendering a component does not necessarily mean every DOM element is recreated.

# 🗁 State and Closures

Functions created during a render capture values from that render.

This behavior is related to JavaScript closures.

Example:

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  function logCount() {
    console.log(count);
  }

  return (
    <button type="button" onClick={logCount}>
      Log Count
    </button>
  );
}
```

The `logCount` function sees the state value from the render in which it was created.

This is an important concept when working with:

* Event handlers.
* Effects.
* Asynchronous operations.
* Timers.
* Subscriptions.

When an update depends on the previous state, functional updates often avoid stale-value problems.

# 🗁 Local State vs Props

Local state and props are different mechanisms.

| Local state | Props |
| --- | --- |
| Owned by the component | Received from a parent |
| Updated through state setters or reducers | Updated by the parent rendering new props |
| Can trigger a new render | New prop values can trigger a new render |
| Represents internally managed information | Represents externally supplied information |
| Can be private to the component | Forms part of the component's public interface |

Example:

```tsx
function Greeting({ name }: { name: string }) {
  const [visible, setVisible] = useState(true);

  return (
    <div>
      {visible && <h2>Hello, {name}</h2>}

      <button
        type="button"
        onClick={() => setVisible((current) => !current)}
      >
        Toggle Greeting
      </button>
    </div>
  );
}
```

Here:

* `name` is a prop.
* `visible` is local state.

The parent controls the name, while the component controls whether the greeting is visible.

# 🗁 Local State vs Derived State

Derived state is information calculated from existing props or state.

For example:

```tsx
function Product() {
  const [price] = useState(100);
  const [quantity, setQuantity] = useState(2);

  const total = price * quantity;

  return (
    <div>
      <p>Price: {price}</p>
      <p>Quantity: {quantity}</p>
      <p>Total: {total}</p>

      <button
        type="button"
        onClick={() => setQuantity((current) => current + 1)}
      >
        Increase Quantity
      </button>
    </div>
  );
}
```

`total` is calculated from existing state.

It does not need its own state variable.

Avoid storing values that can be calculated directly unless there is a specific reason to do so.

# 🗁 Lifting Local State

Sometimes multiple components need the same local state.

In that situation, move the state to their nearest common parent.

Example:

```tsx
function SearchInput({
  value,
  onChange,
}: {
  value: string;
  onChange: (value: string) => void;
}) {
  return (
    <input
      value={value}
      onChange={(event) => onChange(event.target.value)}
    />
  );
}

function SearchResults({
  query,
}: {
  query: string;
}) {
  return <p>Searching for: {query}</p>;
}

function SearchPage() {
  const [query, setQuery] = useState("");

  return (
    <div>
      <SearchInput
        value={query}
        onChange={setQuery}
      />

      <SearchResults query={query} />
    </div>
  );
}
```

Both child components depend on the same value.

The parent owns the state and distributes it through props.

This technique is called lifting state up.

# 🗁 Local State with useReducer

For more complex local state, `useReducer` can provide clearer update logic.

Example:

```tsx
import { useReducer } from "react";

type FormState = {
  name: string;
  email: string;
};

type FormAction =
  | { type: "update-name"; value: string }
  | { type: "update-email"; value: string }
  | { type: "reset" };

const initialState: FormState = {
  name: "",
  email: "",
};

function formReducer(
  state: FormState,
  action: FormAction
): FormState {
  switch (action.type) {
    case "update-name":
      return {
        ...state,
        name: action.value,
      };

    case "update-email":
      return {
        ...state,
        email: action.value,
      };

    case "reset":
      return initialState;
  }
}

function Form() {
  const [state, dispatch] = useReducer(
    formReducer,
    initialState
  );

  return (
    <form>
      <input
        value={state.name}
        onChange={(event) =>
          dispatch({
            type: "update-name",
            value: event.target.value,
          })
        }
        placeholder="Name"
      />

      <input
        value={state.email}
        onChange={(event) =>
          dispatch({
            type: "update-email",
            value: event.target.value,
          })
        }
        placeholder="Email"
      />

      <button
        type="button"
        onClick={() => dispatch({ type: "reset" })}
      >
        Reset
      </button>
    </form>
  );
}
```

`useReducer` is still local state management here. It does not automatically make state global.

# 🗁 When to Use Local State

Local state is appropriate when:

* Only one component needs the information.
* A small group of closely related components shares the information.
* The state represents temporary UI behavior.
* The information does not need to be globally accessible.
* The value does not need to be shareable through the URL.
* A dedicated global store would add unnecessary complexity.

Examples:

| Feature | Suitable local state |
| --- | --- |
| Modal | Open or closed |
| Dropdown | Expanded or collapsed |
| Password input | Visible or hidden |
| Counter | Current count |
| Search field | Current input |
| Accordion | Expanded section |
| Tabs | Active tab, if only used locally |
| Form | Temporary field values |

# 🗁 When Local State Is Not Enough

Local state becomes difficult to manage when:

* Many unrelated components need the same information.
* Several application features depend on the same data.
* State must survive navigation or reloads.
* Complex workflows require coordinated transitions.
* Server data needs caching and synchronization.
* Prop drilling becomes difficult to maintain.

In these situations, consider:

* Lifting state to a common ancestor.
* React Context.
* A dedicated client-state library.
* Server-state management.
* URL-based state.
* Persistent storage.

The correct choice depends on who owns the information and which components need it.

# 🗁 Common Local State Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Mutating state directly | React may not detect the intended change | Use immutable updates |
| Using state for every value | Unnecessary rendering and complexity | Use ordinary variables for non-reactive calculations |
| Duplicating derived values | Synchronization problems | Calculate derived values |
| Using global state unnecessarily | Excessive architecture | Keep state local |
| Passing too many unrelated props | Unclear component responsibilities | Refactor component boundaries |
| Ignoring functional updates | Incorrect updates under queued state changes | Use updater functions |
| Storing duplicate copies of shared data | Inconsistent UI | Establish a clear source of truth |
| Assuming state setters update immediately | Incorrect assumptions about render snapshots | Understand React's update model |

# 🗁 Local State Best Practices

* Keep state close to the components that use it.
* Use descriptive state variable names.
* Prefer `useState` for simple state.
* Use `useReducer` for complex local transitions.
* Use functional updates when the next value depends on the previous value.
* Treat state objects and arrays as immutable.
* Avoid unnecessary state variables.
* Calculate derived values during rendering when practical.
* Lift state only when multiple components need coordinated access.
* Keep component-specific UI behavior out of global stores.
* Test important state transitions and interaction behavior.

# 🗁 Practical Exercise: Build a Todo Component

Create a Todo component using local state.

Requirements:

* Add new tasks.
* Remove tasks.
* Mark tasks as completed.
* Display the total task count.
* Display the completed task count.
* Prevent empty task submission.

Use an array of objects:

```tsx
type Todo = {
  id: number;
  title: string;
  completed: boolean;
};
```

Keep the todo list in local state and calculate the task counts from the array.

# 🗁 Practical Exercise: Build an Accordion

Create an accordion component.

Requirements:

* Support multiple accordion items.
* Expand and collapse items.
* Use local state.
* Provide accessible button controls.
* Expose the expanded state through `aria-expanded`.
* Associate each trigger with its content panel.
* Support keyboard interaction through native buttons.

Implement both single-open and multiple-open variations.

# 🗁 Practical Exercise: Build a Product Quantity Selector

Create a quantity selector using local state.

Requirements:

* Increase quantity.
* Decrease quantity.
* Set a minimum quantity of one.
* Support a configurable maximum.
* Disable controls when appropriate.
* Display the calculated total price.
* Keep the calculated total derived from price and quantity.

# 🗁 Key Takeaways

* Local state is information managed within a component or closely related component group.
* React's `useState` hook is the primary tool for simple local state.
* `useReducer` is useful for more complex local state transitions.
* State can contain primitive values, arrays, and objects.
* React state should be updated immutably.
* Functional updates are useful when the next value depends on the previous value.
* State updates schedule rendering rather than immediately changing the current render's snapshot.
* Props and local state serve different responsibilities.
* Derived values should generally be calculated instead of stored separately.
* Lift state to a common parent when multiple components need coordinated access.
* Keep state local unless there is a clear reason to share or persist it.
