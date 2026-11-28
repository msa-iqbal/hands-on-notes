# Conditional Rendering

Conditional rendering is the technique of displaying different UI elements based on specific conditions.

In React, components can decide what to render using ordinary JavaScript expressions and control-flow statements.

Conditional rendering is commonly used for:

* Showing or hiding elements.
* Displaying loading indicators.
* Handling errors.
* Managing authentication interfaces.
* Displaying different content based on user roles.
* Showing empty states.
* Rendering different layouts based on application state.
* Handling permissions and feature availability.

# 🗁 What Is Conditional Rendering?

Conditional rendering means displaying UI elements only when certain conditions are satisfied.

For example, a user interface may display a welcome message when a user is authenticated and a login message otherwise.

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }

  return <h1>Please log in.</h1>;
}
```

When `isLoggedIn` is `true`, React renders the welcome message.

When it is `false`, React renders the login message.

The basic flow is:

```text
       Condition
           |
           v
     Is condition true?
        /       \
      Yes        No
       |          |
       v          v
   UI Option A  UI Option B
```

# 🗁 Conditional Rendering with if Statements

JavaScript `if` statements are useful when rendering logic involves multiple conditions or more complex decisions.

```jsx
function UserStatus({ isLoggedIn }) {
  if (isLoggedIn) {
    return <p>You are logged in.</p>;
  }

  return <p>You are not logged in.</p>;
}
```

You can also use `if` statements to return different components.

```jsx
function Dashboard({ role }) {
  if (role === "admin") {
    return <AdminDashboard />;
  }

  if (role === "editor") {
    return <EditorDashboard />;
  }

  if (role === "user") {
    return <UserDashboard />;
  }

  return <AccessDenied />;
}
```

This approach is especially useful when:

* Multiple conditions determine the UI.
* Different conditions require different component trees.
* The rendering logic needs early returns.
* The JSX would otherwise become difficult to read.

# 🗁 Conditional Rendering with Ternary Operators

The ternary operator provides a compact way to select between two expressions.

Syntax:

```javascript
condition ? expressionIfTrue : expressionIfFalse
```

React example:

```jsx
function LoginButton({ isLoggedIn }) {
  return (
    <button>
      {isLoggedIn ? "Logout" : "Login"}
    </button>
  );
}
```

If `isLoggedIn` is `true`, the button displays `Logout`.

Otherwise, it displays `Login`.

You can also conditionally render entire components.

```jsx
function UserPanel({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? <Dashboard /> : <LoginForm />}
    </div>
  );
}
```

Ternary operators are best when there are two clear alternatives.

Avoid deeply nested ternary expressions because they make rendering logic harder to understand.

# 🗁 Conditional Rendering with Logical AND

The logical AND operator (`&&`) is useful when an element should appear only when a condition is true.

```jsx
function Notification({ hasMessage }) {
  return (
    <div>
      <h1>Dashboard</h1>

      {hasMessage && (
        <p>You have a new notification.</p>
      )}
    </div>
  );
}
```

When `hasMessage` is `true`, React renders the paragraph.

When it is `false`, React renders nothing for that expression.

**Important: Avoid the zero-rendering mistake**

JavaScript's `&&` operator returns the first falsy operand, not necessarily a boolean.

Consider:

```jsx
function ProductList({ products }) {
  return (
    <div>
      {products.length && <ProductItems products={products} />}
    </div>
  );
}
```

When `products.length` is `0`, the expression evaluates to `0`.

React renders that number instead of rendering nothing.

A better implementation is:

```jsx
function ProductList({ products }) {
  return (
    <div>
      {products.length > 0 && (
        <ProductItems products={products} />
      )}
    </div>
  );
}
```

You can also use:

```jsx
{Boolean(products.length) && (
  <ProductItems products={products} />
)}
```

Always ensure that the left-hand side of `&&` produces the intended boolean condition.

# 🗁 Conditional Rendering with Logical OR

The logical OR operator (`||`) can provide fallback content when a value is falsy.

```jsx
function UserProfile({ name }) {
  return (
    <h1>
      {name || "Guest User"}
    </h1>
  );
}
```

If `name` is an empty string, `null`, or `undefined`, the fallback is displayed.

However, `||` treats values such as `0`, `false`, and `""` as falsy.

When only `null` and `undefined` should trigger a fallback, use the nullish coalescing operator (`??`).

```jsx
function ProductPrice({ price }) {
  return (
    <p>
      Price: {price ?? "Not available"}
    </p>
  );
}
```

This preserves a valid numeric value of `0`.

# 🗁 Conditional Rendering with Null

React components can return `null` to render nothing.

```jsx
function AdminPanel({ isAdmin }) {
  if (!isAdmin) {
    return null;
  }

  return <h2>Admin Panel</h2>;
}
```

This is useful when an entire component should be hidden.

You can also return `null` from a nested conditional expression.

```jsx
function Notification({ message }) {
  return message ? (
    <p>{message}</p>
  ) : null;
}
```

Returning `null` is different from rendering an empty HTML element.

```jsx
function Example({ visible }) {
  return (
    <div>
      {visible ? <p>Visible content</p> : null}
    </div>
  );
}
```

When `visible` is false, the paragraph is not included in the rendered output.

# 🗁 Conditional Rendering with Element Variables

Sometimes conditional UI becomes easier to understand when assigned to a variable before returning JSX.

```jsx
function AuthStatus({ isLoggedIn }) {
  let content;

  if (isLoggedIn) {
    content = <h2>Welcome back!</h2>;
  } else {
    content = <h2>Please log in.</h2>;
  }

  return (
    <div>
      {content}
    </div>
  );
}
```

This approach separates the rendering decision from the main JSX.

It is useful when:

* The conditional logic is moderately complex.
* Multiple elements need to be rendered together.
* The main component's JSX should remain readable.

# 🗁 Conditional Rendering with Switch Statements

A `switch` statement is useful when an interface has several mutually exclusive states.

```jsx
function StatusMessage({ status }) {
  switch (status) {
    case "loading":
      return <p>Loading...</p>;

    case "success":
      return <p>Data loaded successfully.</p>;

    case "error":
      return <p>Something went wrong.</p>;

    case "empty":
      return <p>No data available.</p>;

    default:
      return <p>Waiting for data.</p>;
  }
}
```

This is often clearer than deeply nested ternary expressions.

Switch statements work particularly well for:

* Request states.
* Order statuses.
* Authentication states.
* Multi-step workflows.
* Application modes.

# 🗁 Conditional Rendering with Multiple Conditions

A component may need to evaluate multiple conditions before deciding what to display.

```jsx
function UserDashboard({ user, isLoading, error }) {
  if (isLoading) {
    return <p>Loading dashboard...</p>;
  }

  if (error) {
    return <p>Unable to load dashboard.</p>;
  }

  if (!user) {
    return <p>User not found.</p>;
  }

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

This pattern uses early returns.

Early returns keep the main rendering path simple and reduce nested conditions.

The order of conditions matters.

For example, a loading state should generally be handled before checking whether the loaded data exists.

# 🗁 Conditional Rendering with Loading States

Applications frequently need to display different content while data is being retrieved.

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function loadUsers() {
      try {
        const response = await fetch("/api/users");

        if (!response.ok) {
          throw new Error("Unable to load users");
        }

        const data = await response.json();

        setUsers(data);
      } catch (error) {
        setError(error.message);
      } finally {
        setIsLoading(false);
      }
    }

    loadUsers();
  }, []);

  if (isLoading) {
    return <p>Loading users...</p>;
  }

  if (error) {
    return <p role="alert">{error}</p>;
  }

  if (users.length === 0) {
    return <p>No users found.</p>;
  }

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

The component supports several UI states:

| State | Display |
| --- | --- |
| Loading | Loading message |
| Error | Error message |
| Empty | Empty state |
| Success | User list |

This is a common pattern for API-driven React applications.

# 🗁 Conditional Rendering Based on Authentication

Conditional rendering can display different interfaces depending on authentication state.

```jsx
function App({ user }) {
  return (
    <div>
      {user ? (
        <Dashboard user={user} />
      ) : (
        <LoginPage />
      )}
    </div>
  );
}
```

A more explicit implementation:

```jsx
function App({ user }) {
  if (!user) {
    return <LoginPage />;
  }

  return (
    <Dashboard user={user} />
  );
}
```

The UI changes based on whether a user object exists.

However, hiding an interface element is not authorization.

Protected data and operations must also be enforced by the server or another trusted authorization boundary.

# 🗁 Conditional Rendering Based on User Roles

Applications often provide different interfaces for different user roles.

```jsx
function Dashboard({ user }) {
  if (user.role === "admin") {
    return <AdminDashboard />;
  }

  if (user.role === "manager") {
    return <ManagerDashboard />;
  }

  if (user.role === "employee") {
    return <EmployeeDashboard />;
  }

  return <AccessDenied />;
}
```

For larger applications, role-based UI decisions can be extracted into reusable components or permission utilities.

Example:

```jsx
function CanAccess({ permission, user, children }) {
  if (!user?.permissions?.includes(permission)) {
    return null;
  }

  return children;
}
```

Usage:

```jsx
function Dashboard({ user }) {
  return (
    <div>
      <h1>Dashboard</h1>

      <CanAccess
        user={user}
        permission="manage-users"
      >
        <button>
          Manage Users
        </button>
      </CanAccess>
    </div>
  );
}
```

The component controls presentation based on the available permission information.

The backend must independently enforce the same permission requirements.

# 🗁 Conditional Rendering with State

State is frequently used to show or hide UI elements.

```jsx
import { useState } from "react";

function ToggleMessage() {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <div>
      <button
        onClick={() => setIsVisible((previous) => !previous)}
      >
        {isVisible ? "Hide Message" : "Show Message"}
      </button>

      {isVisible && (
        <p>Hello! This message is visible.</p>
      )}
    </div>
  );
}
```

When the user clicks the button:

* React state changes.
* React schedules a render.
* The condition is evaluated again.
* The UI is updated.

This pattern is useful for:

* Dropdown menus.
* Modals.
* Tooltips.
* Expandable sections.
* Navigation menus.
* Password visibility controls.

# 🗁 Conditional Rendering with Modal Components

A modal can be rendered only when its visibility state is true.

```jsx
import { useState } from "react";

function Modal({ onClose }) {
  return (
    <div role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <h2 id="modal-title">Confirmation</h2>

      <p>Are you sure you want to continue?</p>

      <button onClick={onClose}>
        Close
      </button>
    </div>
  );
}

function App() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen(true)}>
        Open Modal
      </button>

      {isOpen && (
        <Modal onClose={() => setIsOpen(false)} />
      )}
    </div>
  );
}
```

The modal component is mounted when `isOpen` becomes true and removed when it becomes false.

A production modal should also implement appropriate keyboard handling, focus management, focus restoration, and accessible dismissal behavior.

# 🗁 Conditional Rendering with CSS

Sometimes an element should remain mounted but become visually hidden.

CSS can control visibility without removing the component from the React tree.

```jsx
function Example({ isVisible }) {
  return (
    <div
      className={isVisible ? "visible" : "hidden"}
    >
      Conditional content
    </div>
  );
}
```

CSS:

```css
.visible {
  display: block;
}

.hidden {
  display: none;
}
```

There are important differences between CSS hiding and conditional rendering.

| Conditional rendering | CSS hiding |
| --- | --- |
| Element can be removed from the React tree | Element remains mounted |
| Component state is reset when it unmounts | Component state is preserved |
| Effects clean up when the component unmounts | Effects remain active |
| No DOM element is present while hidden | DOM element remains present |
| Useful for genuinely conditional UI | Useful when preserving mounted state matters |

Other CSS techniques, such as `visibility: hidden` or opacity, have different layout, interaction, and accessibility behavior.

Choose the technique based on the intended behavior.

# 🗁 Conditional Rendering and Component State Preservation

React associates state with a component's position and identity in the render tree.

When a component is removed from the tree, its local state is discarded.

Consider:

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
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div>
      <button onClick={() => setIsVisible(!isVisible)}>
        Toggle Counter
      </button>

      {isVisible && <Counter />}
    </div>
  );
}
```

When the counter is hidden, it is removed from the React tree.

When it is displayed again, it mounts as a new component instance with its initial state.

If you need to preserve the counter state while hiding it, keep it mounted and use an appropriate visibility strategy.

# 🗁 Conditional Rendering with Optional Chaining

Optional chaining can safely access nested values when an object may be missing.

```jsx
function UserProfile({ user }) {
  return (
    <div>
      <h1>{user?.name ?? "Guest"}</h1>

      <p>
        {user?.address?.city ?? "City unavailable"}
      </p>
    </div>
  );
}
```

Here:

* `user?.name` safely accesses the name.
* `user?.address?.city` safely accesses nested address information.
* `??` provides fallback values when the result is `null` or `undefined`.

Optional chaining helps avoid runtime errors when data is not available.

# 🗁 Conditional Rendering with Arrays

You can use conditions when rendering arrays of data.

```jsx
function ProductList({ products }) {
  if (!products || products.length === 0) {
    return <p>No products available.</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

This example handles the empty state before rendering the list.

For more complex list behavior, filtering and conditional rendering can be combined.

```jsx
function ActiveUsers({ users }) {
  const activeUsers = users.filter(
    (user) => user.isActive
  );

  if (activeUsers.length === 0) {
    return <p>No active users.</p>;
  }

  return (
    <ul>
      {activeUsers.map((user) => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

The filtering operation calculates which items should appear, while the rendering logic determines how they are displayed.

# 🗁 Conditional Rendering with Enums and Constants

For interfaces with several states, constants can make conditions easier to maintain.

```jsx
const ORDER_STATUS = {
  PENDING: "pending",
  PROCESSING: "processing",
  SHIPPED: "shipped",
  DELIVERED: "delivered",
  CANCELLED: "cancelled",
};

function OrderStatus({ status }) {
  switch (status) {
    case ORDER_STATUS.PENDING:
      return <p>Order is pending.</p>;

    case ORDER_STATUS.PROCESSING:
      return <p>Order is being processed.</p>;

    case ORDER_STATUS.SHIPPED:
      return <p>Order has been shipped.</p>;

    case ORDER_STATUS.DELIVERED:
      return <p>Order has been delivered.</p>;

    case ORDER_STATUS.CANCELLED:
      return <p>Order was cancelled.</p>;

    default:
      return <p>Unknown order status.</p>;
  }
}
```

Centralized constants reduce repeated string literals and make status handling easier to maintain.

# 🗁 Conditional Rendering Best Practices

* Use `if` statements for complex rendering decisions.
* Use ternary operators for simple two-way conditions.
* Use `&&` when rendering something only if a boolean condition is true.
* Avoid using numeric values directly with `&&` when zero might be rendered.
* Use `??` when only `null` and `undefined` should trigger a fallback.
* Use early returns to simplify component logic.
* Extract complex UI branches into smaller components.
* Handle loading, error, empty, and success states explicitly.
* Avoid deeply nested ternary expressions.
* Understand the difference between unmounting and hiding an element with CSS.
* Remember that unmounting can reset local component state.
* Do not treat conditional rendering as a security or authorization mechanism.
* Keep rendering conditions predictable and easy to understand.

# 🗁 Common Conditional Rendering Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Using `&&` with a number | Zero may appear in the UI | Use an explicit boolean comparison |
| Deeply nested ternaries | Rendering logic becomes difficult to read | Use `if` or `switch` |
| Missing fallback UI | Users see an empty or confusing interface | Handle loading, error, and empty states |
| Accessing nested properties directly | Undefined values can cause errors | Use optional chaining |
| Assuming CSS hiding unmounts components | State and Effects remain active | Use conditional rendering when unmounting is required |
| Assuming hidden components preserve state after unmounting | Local state is discarded | Keep the component mounted when state preservation is required |
| Treating hidden buttons as authorization | Protected operations may still be accessible | Enforce authorization on the server |
| Using ` | | ` for every fallback | Valid values such as zero are replaced | Use `??` when appropriate |

# 🗁 Practice Exercises

**Exercise: Authentication Interface**

Create an authentication interface with:

* Login button.
* Logout button.
* Welcome message.
* Dashboard content.

Requirements:

* Display the login interface when the user is logged out.
* Display the dashboard when the user is logged in.
* Toggle the authentication state.

**Exercise: Loading and Error States**

Create a component that displays:

* Loading indicator.
* Error message.
* Empty state.
* Successful data.

Requirements:

* Use state to represent each condition.
* Use early returns.
* Display the correct UI for every state.

**Exercise: Dropdown Menu**

Build a dropdown menu.

Requirements:

* Show and hide the menu.
* Change the button label based on visibility.
* Display menu items only when the menu is open.

**Exercise: Role-Based Dashboard**

Create an application with three roles:

* Admin.
* Manager.
* Employee.

Requirements:

* Render a different dashboard for each role.
* Display an access-denied message for unknown roles.
* Use a `switch` statement.

**Exercise: Product Availability**

Create a product component.

Requirements:

* Display product information when available.
* Display an out-of-stock message when unavailable.
* Display a loading state while product data is being retrieved.
* Display an error state when loading fails.

**Exercise: Component State Preservation**

Create a counter inside a conditionally rendered component.

Requirements:

* Increment the counter.
* Hide and display the component.
* Observe what happens to its state.
* Change the implementation to preserve the counter state while hidden.

# 🗁 Key Takeaways

* Conditional rendering displays UI based on JavaScript conditions.
* React supports `if`, ternary operators, logical AND, logical OR, and `switch` statements.
* Returning `null` renders nothing.
* Early returns simplify complex component logic.
* State and props commonly determine which UI is displayed.
* Loading, error, empty, and success states are common conditional rendering patterns.
* Conditional rendering can add or remove components from the React tree.
* Unmounting a component can discard its local state.
* CSS hiding preserves the mounted component but does not remove it from the React tree.
* Optional chaining and nullish coalescing help handle missing data.
* Conditional rendering controls presentation, not backend authorization.
