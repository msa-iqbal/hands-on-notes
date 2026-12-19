# Event Handlers in React

Event handlers are functions that execute in response to user interactions or browser events. They connect application behavior with the user interface.

In React, event handlers are commonly used to process button clicks, input changes, form submissions, keyboard interactions, navigation actions, and other UI events.

A well-designed event handler should respond to an interaction, coordinate the necessary state updates, and delegate complex business logic to appropriate functions or services.

# 🗁 What Are Event Handlers?

An event handler is a function that runs when a particular event occurs.

For example:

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

Here:

* `handleClick` is the event handler.
* `onClick` registers the handler.
* React invokes the handler when the button is clicked.

Event handlers are ordinary JavaScript functions. React determines when to invoke them based on the event attached to a JSX element.

# 🗁 Defining Event Handlers

There are several ways to define event handlers in React.

**Named function declaration**

```jsx
function App() {
  function handleClick() {
    console.log("Clicked");
  }

  return <button onClick={handleClick}>Click</button>;
}
```

This is useful when the handler contains multiple statements or when the same function is reused.

**Arrow function**

```jsx
function App() {
  const handleClick = () => {
    console.log("Clicked");
  };

  return <button onClick={handleClick}>Click</button>;
}
```

Arrow functions are commonly used for short component-level handlers.

**Inline arrow function**

```jsx
function App() {
  return (
    <button
      onClick={() => console.log("Clicked")}
    >
      Click
    </button>
  );
}
```

Inline handlers are convenient for simple operations.

For more complex logic, prefer a named handler to improve readability and maintainability.

# 🗁 Passing Event Handlers as Props

Reusable components should receive event handlers through props.

This allows a parent component to control what happens when a child component is interacted with.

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

The child component does not need to know how saving works. It only needs to notify its parent that the save action occurred.

This separates presentation from application behavior.

**Naming convention**

Use `onSomething` for callback props and `handleSomething` for functions that handle events internally.

```jsx
function DeleteButton({ onDelete }) {
  return (
    <button onClick={onDelete}>
      Delete
    </button>
  );
}
```

The parent can provide its own implementation:

```jsx
function ProductPage() {
  function handleDelete() {
    console.log("Deleting product");
  }

  return <DeleteButton onDelete={handleDelete} />;
}
```

# 🗁 Passing Arguments to Event Handlers

Sometimes an event handler needs additional information, such as a product ID, user ID, or selected item.

Use an arrow function to pass arguments.

```jsx
function Product({ product }) {
  function handleDelete(productId) {
    console.log("Deleting product:", productId);
  }

  return (
    <button onClick={() => handleDelete(product.id)}>
      Delete
    </button>
  );
}
```

This approach is useful when rendering dynamic lists.

```jsx
function ProductList({ products }) {
  function handleSelect(productId) {
    console.log("Selected:", productId);
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          <span>{product.name}</span>

          <button
            onClick={() => handleSelect(product.id)}
          >
            Select
          </button>
        </li>
      ))}
    </ul>
  );
}
```

Each button receives the ID belonging to its corresponding product.

# 🗁 Passing Arguments and Event Objects

When a handler needs both custom arguments and the event object, pass the event explicitly.

```jsx
function Product({ product }) {
  function handleDelete(productId, event) {
    console.log("Product ID:", productId);
    console.log("Event type:", event.type);
  }

  return (
    <button
      onClick={(event) => handleDelete(product.id, event)}
    >
      Delete
    </button>
  );
}
```

The arrow function receives the event object and forwards it with the product ID.

You can also use `bind`, although arrow functions are generally easier to read in component code.

```jsx
<button
  onClick={handleDelete.bind(null, product.id)}
>
  Delete
</button>
```

When using `bind`, the supplied arguments come before the event argument.

# 🗁 Handling Input Events

Input event handlers are commonly used to read values entered by users.

```jsx
function SearchBox() {
  function handleChange(event) {
    console.log(event.target.value);
  }

  return (
    <input
      type="search"
      onChange={handleChange}
      placeholder="Search products"
    />
  );
}
```

For text inputs, React's `onChange` handler responds as the value changes.

This is useful for:

* Search fields.
* Text inputs.
* Email fields.
* Password fields.
* Textareas.
* Select elements.

The input's current value is available through `event.target.value`.

# 🗁 Handling Form Submission

Forms use the `onSubmit` event handler.

```jsx
function LoginForm() {
  function handleSubmit(event) {
    event.preventDefault();

    console.log("Processing login");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        name="email"
        required
      />

      <input
        type="password"
        name="password"
        required
      />

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

The `event.preventDefault()` method prevents the browser's default form submission behavior.

This allows React to handle the submission without triggering a traditional page navigation.

Use `type="submit"` for submission buttons and `type="button"` for buttons that perform other actions inside forms.

# 🗁 Conditional Event Handling

Sometimes an event handler should execute only when a particular condition is satisfied.

```jsx
function App() {
  const isLoggedIn = true;

  function handleClick() {
    console.log("Opening dashboard");
  }

  return (
    <button
      onClick={isLoggedIn ? handleClick : undefined}
      disabled={!isLoggedIn}
    >
      Open Dashboard
    </button>
  );
}
```

Here, the button is disabled when the user is not logged in.

Conditional event behavior can also be implemented inside the handler:

```jsx
function handleDelete() {
  if (!window.confirm("Delete this item?")) {
    return;
  }

  console.log("Item deleted");
}
```

Keeping the condition inside the handler is useful when the action has multiple validation or business rules.

# 🗁 Event Handlers with State Updates

Event handlers commonly update React state.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount((previousCount) => previousCount + 1);
  }

  function handleReset() {
    setCount(0);
  }

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={handleIncrement}>
        Increment
      </button>

      <button onClick={handleReset}>
        Reset
      </button>
    </div>
  );
}
```

The event handler requests a state update. React then renders the component using the updated state.

When an update depends on the previous state, use a functional updater:

```jsx
setCount((previousCount) => previousCount + 1);
```

This avoids relying on a potentially outdated state value captured by a closure.

# 🗁 Multiple Event Handlers

A component can register multiple event handlers for different interactions.

```jsx
function InteractiveCard() {
  function handleClick() {
    console.log("Card clicked");
  }

  function handleMouseEnter() {
    console.log("Mouse entered");
  }

  function handleMouseLeave() {
    console.log("Mouse left");
  }

  return (
    <div
      onClick={handleClick}
      onMouseEnter={handleMouseEnter}
      onMouseLeave={handleMouseLeave}
    >
      Interactive Card
    </div>
  );
}
```

Each event is handled independently.

For interactive cards, consider whether the entire element should be a semantic button or link rather than a generic `div`.

# 🗁 Event Handler Reusability

When multiple components need the same behavior, move the logic into a reusable function.

```jsx
function logAction(action) {
  console.log(`Action: ${action}`);
}

function SaveButton() {
  return (
    <button onClick={() => logAction("save")}>
      Save
    </button>
  );
}

function DeleteButton() {
  return (
    <button onClick={() => logAction("delete")}>
      Delete
    </button>
  );
}
```

For application-level behavior, reusable functions can also live in utility modules or feature-specific services.

```jsx
// productActions.js

export function validateProduct(product) {
  if (!product.name) {
    return false;
  }

  if (product.price <= 0) {
    return false;
  }

  return true;
}
```

A component can use the function inside its handler:

```jsx
import { validateProduct } from "./productActions";

function ProductForm({ product }) {
  function handleSave() {
    if (!validateProduct(product)) {
      console.log("Invalid product");
      return;
    }

    console.log("Saving product");
  }

  return (
    <button onClick={handleSave}>
      Save Product
    </button>
  );
}
```

This keeps event handling separate from reusable business rules.

# 🗁 Event Handler Identity and Re-Renders

Functions are JavaScript objects. When a component renders, functions declared inside it are generally created again.

```jsx
function Parent() {
  function handleClick() {
    console.log("Clicked");
  }

  return <Child onClick={handleClick} />;
}
```

A new `handleClick` function is created on each render of `Parent`.

This is normally not a problem.

However, function identity can matter when passing callbacks to memoized child components or using functions as dependencies in Hooks.

For example:

```jsx
import { memo, useCallback, useState } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      Click Child
    </button>
  );
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child clicked");
  }, []);

  return (
    <div>
      <p>{count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}
```

Here, `useCallback` preserves the callback identity between renders while its dependencies remain unchanged.

Important considerations:

* A new function on every render is not automatically a performance problem.
* `useCallback` is useful when function identity affects memoization or dependencies.
* `memo` can skip rendering when props remain equal, but it does not prevent a component from updating because of its own state or consumed Context.
* React Compiler can optimize many function identity patterns automatically when enabled and applicable.

Avoid adding `useCallback` to every event handler without a measurable reason.

# 🗁 Event Handlers and Side Effects

Event handlers are an appropriate place to initiate side effects in response to user actions.

Examples include:

* Sending an API request.
* Saving a document.
* Deleting a record.
* Downloading a file.
* Navigating after an action.
* Showing a notification.

Example:

```jsx
function SaveButton({ documentId }) {
  async function handleSave() {
    try {
      const response = await fetch(
        `/api/documents/${documentId}`,
        {
          method: "POST",
        }
      );

      if (!response.ok) {
        throw new Error("Unable to save document");
      }

      console.log("Document saved");
    } catch (error) {
      console.error(error);
    }
  }

  return (
    <button onClick={handleSave}>
      Save Document
    </button>
  );
}
```

The request starts when the user clicks the button.

For production applications, also manage loading states, duplicate submissions, cancellation where appropriate, and error feedback.

Do not place side effects directly inside the component's rendering logic.

# 🗁 Async Event Handlers

Event handlers can be asynchronous.

An `async` function returns a Promise, allowing the handler to use `await`.

```jsx
function UserLoader() {
  async function handleLoadUser() {
    try {
      const response = await fetch("/api/user");

      if (!response.ok) {
        throw new Error("Failed to load user");
      }

      const user = await response.json();

      console.log(user);
    } catch (error) {
      console.error(error);
    }
  }

  return (
    <button onClick={handleLoadUser}>
      Load User
    </button>
  );
}
```

React does not automatically display a loading indicator or handle rejected Promises for ordinary event handlers.

You must manage those behaviors explicitly.

Example with loading state:

```jsx
import { useState } from "react";

function UserLoader() {
  const [loading, setLoading] = useState(false);
  const [user, setUser] = useState(null);
  const [error, setError] = useState("");

  async function handleLoadUser() {
    try {
      setLoading(true);
      setError("");

      const response = await fetch("/api/user");

      if (!response.ok) {
        throw new Error("Failed to load user");
      }

      const data = await response.json();

      setUser(data);
    } catch (error) {
      setError(error.message);
    } finally {
      setLoading(false);
    }
  }

  return (
    <div>
      <button
        onClick={handleLoadUser}
        disabled={loading}
      >
        {loading ? "Loading..." : "Load User"}
      </button>

      {user && <p>{user.name}</p>}
      {error && <p role="alert">{error}</p>}
    </div>
  );
}
```

This example demonstrates a simple request lifecycle:

* Start loading.
* Clear the previous error.
* Execute the request.
* Store the result or error.
* Finish loading.

# 🗁 Event Handler Patterns for Lists

Event handlers are frequently used in dynamically rendered lists.

```jsx
import { useState } from "react";

function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, title: "Learn React", completed: false },
    { id: 2, title: "Practice Hooks", completed: false },
    { id: 3, title: "Build a project", completed: false },
  ]);

  function handleToggle(todoId) {
    setTodos((currentTodos) =>
      currentTodos.map((todo) =>
        todo.id === todoId
          ? { ...todo, completed: !todo.completed }
          : todo
      )
    );
  }

  function handleDelete(todoId) {
    setTodos((currentTodos) =>
      currentTodos.filter((todo) => todo.id !== todoId)
    );
  }

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          <span>
            {todo.completed ? "Done" : "Pending"}: {todo.title}
          </span>

          <button onClick={() => handleToggle(todo.id)}>
            Toggle
          </button>

          <button onClick={() => handleDelete(todo.id)}>
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

This pattern demonstrates how event handlers can operate on individual items while keeping the list state in the parent component.

# 🗁 Common Event Handler Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Calling a handler immediately | Executes during rendering | Pass a function reference |
| Passing the wrong arguments | Handler receives unexpected data | Use an arrow function |
| Ignoring event objects | Cannot access event information | Accept the event parameter |
| Putting complex logic everywhere | Components become difficult to maintain | Extract reusable functions |
| Unnecessary `useCallback` | Adds complexity without benefit | Optimize based on actual requirements |
| Ignoring asynchronous errors | Failed requests become difficult to handle | Use `try...catch` |
| Allowing duplicate submissions | Multiple requests may execute | Manage loading and disabled states |
| Mutating state directly | Can produce incorrect rendering behavior | Use state setters and immutable updates |
| Using unclear callback prop names | Component APIs become confusing | Use `onAction` naming conventions |

# 🗁 Best Practices

* Use descriptive event handler names.
* Prefer named functions for complex interactions.
* Use inline arrow functions for simple argument passing.
* Pass callback functions through props to reusable components.
* Separate presentation logic from business logic.
* Use functional state updates when the next value depends on previous state.
* Handle asynchronous errors explicitly.
* Manage loading and submission states.
* Use `useCallback` only when stable function identity is beneficial.
* Keep event handlers focused on responding to interactions.
* Use semantic HTML for interactive elements.
* Avoid unnecessary side effects during rendering.

# 🗁 Practice Exercises

**Exercise: Reusable Action Buttons**

Create reusable components for:

* Save.
* Delete.
* Edit.
* Cancel.

Pass event handlers through props and implement their behavior in a parent component.

**Exercise: Product List**

Create a product list that supports:

* Selecting a product.
* Deleting a product.
* Updating product information.
* Passing product IDs to event handlers.

**Exercise: Async Data Loading**

Build a user loader that:

* Fetches data when a button is clicked.
* Displays a loading indicator.
* Shows successful results.
* Handles request failures.
* Prevents duplicate requests while loading.

**Exercise: Todo Application**

Create a todo application with:

* Add task.
* Complete task.
* Edit task.
* Delete task.
* Clear completed tasks.

Use separate, descriptive event handlers for each operation.

**Exercise: Callback Props**

Create a reusable modal component that accepts:

* `onClose`
* `onConfirm`
* `onCancel`

Control the modal behavior from its parent component.

# 🗁 Key Takeaways

* Event handlers are functions that respond to user interactions.
* React event handlers are attached through JSX event props.
* Callback props allow parent components to control child behavior.
* Arrow functions allow custom arguments to be passed to handlers.
* Event handlers can update state and initiate side effects.
* Asynchronous handlers require explicit loading and error management.
* Stable function identity matters when memoization or Hook dependencies depend on it.
* Reusable business logic should be separated from component-specific event handling.
* Clear event handler design improves component reusability, readability, and maintainability.
