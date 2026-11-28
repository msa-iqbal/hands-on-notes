# Lists and Keys

Lists and keys are fundamental concepts in React when rendering collections of data.

Most applications work with collections such as:

* Users.
* Products.
* Orders.
* Messages.
* Notifications.
* Categories.
* Navigation links.
* Dashboard records.

React allows developers to transform JavaScript arrays into collections of UI elements.

Keys help React identify individual elements between renders so it can correctly track changes when items are added, removed, or reordered.

# 🗁 Rendering Lists in React

JavaScript arrays can be transformed into React elements using the `map()` method.

Example:

```jsx
function UserList() {
  const users = [
    "John",
    "Alex",
    "Sarah",
    "Michael",
  ];

  return (
    <ul>
      {users.map((user) => (
        <li key={user}>
          {user}
        </li>
      ))}
    </ul>
  );
}

export default UserList;
```

The `map()` method:

* Iterates over the array.
* Executes a callback for each item.
* Returns a new array containing the callback results.
* Allows React to render the resulting elements.

Conceptually, the result is:

```jsx
<ul>
  <li>John</li>
  <li>Alex</li>
  <li>Sarah</li>
  <li>Michael</li>
</ul>
```

This is one of the most common patterns in React applications.

# 🗁 Understanding the map() Method

The JavaScript `map()` method creates a new array by transforming every item in an existing array.

Syntax:

```javascript
const newArray = array.map((item, index, array) => {
  return transformedItem;
});
```

Parameters:

| Parameter | Description |
| --- | --- |
| `item` | Current array element |
| `index` | Current element's position |
| `array` | Original array |

Example:

```javascript
const numbers = [1, 2, 3, 4];

const doubled = numbers.map((number) => {
  return number * 2;
});

console.log(doubled);
```

Output:

```javascript
[2, 4, 6, 8]
```

In React, the transformed values are commonly JSX elements.

```jsx
const items = ["HTML", "CSS", "JavaScript"];

const elements = items.map((item) => (
  <li key={item}>{item}</li>
));
```

You can then render them:

```jsx
function Skills() {
  const items = ["HTML", "CSS", "JavaScript"];

  return <ul>{items.map((item) => <li key={item}>{item}</li>)}</ul>;
}
```

# 🗁 Rendering Arrays of Objects

Real applications usually render objects rather than simple strings.

Example:

```jsx
function ProductList() {
  const products = [
    {
      id: 1,
      name: "Laptop",
      price: 1200,
    },
    {
      id: 2,
      name: "Keyboard",
      price: 80,
    },
    {
      id: 3,
      name: "Mouse",
      price: 40,
    },
  ];

  return (
    <div>
      {products.map((product) => (
        <div key={product.id}>
          <h3>{product.name}</h3>
          <p>Price: ${product.price}</p>
        </div>
      ))}
    </div>
  );
}
```

Each object contains:

* A unique identifier.
* A product name.
* A price.

React uses the `id` as the key to identify each rendered item.

Using a stable identifier is generally the best approach.

# 🗁 What Are Keys in React?

A key is a special attribute that helps React identify elements within a collection.

Example:

```jsx
function Users() {
  const users = [
    { id: 101, name: "John" },
    { id: 102, name: "Alex" },
    { id: 103, name: "Sarah" },
  ];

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

Here, each list item has a unique key.

Keys help React understand:

* Which items are new.
* Which items were removed.
* Which items changed.
* Which items moved to another position.

Keys are especially important when collections change dynamically.

# 🗁 Why Keys Are Important

Consider a list of users:

```text
Before update:

John
Alex
Sarah
```

Now insert a new user at the beginning:

```text
After update:

Michael
John
Alex
Sarah
```

React needs to identify the relationship between the previous and next lists.

With stable keys:

```text
Before:

101 → John
102 → Alex
103 → Sarah

After:

104 → Michael
101 → John
102 → Alex
103 → Sarah
```

React can identify the existing items by their keys and recognize that a new item has been inserted.

Without stable keys, React may associate elements with the wrong items, especially when list positions change.

# 🗁 Key Requirements

React keys should follow these principles:

* Keys must be unique among siblings.
* Keys should remain stable between renders.
* Keys should identify the underlying data item.
* Keys should not change unnecessarily.
* Keys are required for elements directly returned from a list mapping operation.

A key does not need to be globally unique across the entire application.

For example, two separate lists can use the same key values because each list has its own sibling collection.

# 🗁 Using Database IDs as Keys

Database-generated IDs are usually excellent React keys.

Example API data:

```json
[
  {
    "id": "usr_101",
    "name": "John"
  },
  {
    "id": "usr_102",
    "name": "Alex"
  },
  {
    "id": "usr_103",
    "name": "Sarah"
  }
]
```

React component:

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

Database IDs are useful because they are generally:

* Stable.
* Unique within the relevant data collection.
* Independent of display order.
* Available when the data is retrieved.

For applications that create records locally before saving them, assign a stable identifier when creating each record and preserve it throughout its lifetime.

# 🗁 Using Array Index as a Key

The array index can technically be used as a key.

```jsx
function Skills() {
  const skills = [
    "HTML",
    "CSS",
    "JavaScript",
  ];

  return (
    <ul>
      {skills.map((skill, index) => (
        <li key={index}>
          {skill}
        </li>
      ))}
    </ul>
  );
}
```

However, index keys are risky when list items can:

* Be inserted.
* Be removed.
* Be reordered.
* Be filtered.
* Change identity while retaining the same position.

Consider:

```text
Initial list:

0 → John
1 → Alex
2 → Sarah
```

After removing John:

```text
New list:

0 → Alex
1 → Sarah
```

The index keys now refer to different people.

React may reuse existing component instances for the wrong data items.

This can cause problems with:

* Local component state.
* Input values.
* Focus.
* Animations.
* DOM element identity.

**When are index keys acceptable?**

Index keys can be acceptable when:

* The list is static.
* Items are never reordered.
* Items are never inserted or removed.
* Items do not change their identity or position.

Even then, stable data identifiers are preferable when available.

# 🗁 Why Random Keys Are a Bad Idea

Avoid generating random keys during rendering.

Incorrect:

```jsx
function ProductList({ products }) {
  return (
    <ul>
      {products.map((product) => (
        <li key={Math.random()}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

Every render produces different keys.

React treats the items as new elements instead of matching them with their previous instances.

Consequences include:

* Unnecessary unmounting and mounting.
* Lost component state.
* Lost input values.
* Repeated DOM creation.
* Reduced rendering performance.

Generate stable identifiers when data is created, not repeatedly during rendering.

# 🗁 The key Prop Is Not Passed to Components

The `key` prop is a special React attribute.

It is used internally for reconciliation and is not available as a normal component prop.

Incorrect:

```jsx
function UserCard(props) {
  return (
    <h2>{props.key}</h2>
  );
}
```

React does not pass `key` through `props`.

If a component needs the identifier, pass it separately.

```jsx
function UserCard({ userId, name }) {
  return (
    <div>
      <p>ID: {userId}</p>
      <h2>{name}</h2>
    </div>
  );
}

function UserList({ users }) {
  return (
    <div>
      {users.map((user) => (
        <UserCard
          key={user.id}
          userId={user.id}
          name={user.name}
        />
      ))}
    </div>
  );
}
```

Here:

* `key` identifies the component instance within its siblings.
* `userId` is ordinary application data.

# 🗁 Keys with Custom Components

Keys should be placed on the outermost element returned directly by the mapping operation.

Correct:

```jsx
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

Incorrect:

```jsx
function UserList({ users }) {
  return (
    <div>
      {users.map((user) => (
        <UserCard user={user} />
      ))}
    </div>
  );
}
```

Adding the key inside `UserCard` does not satisfy the key requirement for the list returned by `map()`.

# 🗁 Keys with Multiple Elements

Sometimes one list item needs to return multiple sibling elements.

A fragment can group these elements.

Incorrect:

```jsx
function UserList({ users }) {
  return (
    <div>
      {users.map((user) => (
        <>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </>
      ))}
    </div>
  );
}
```

The shorthand fragment syntax does not accept a `key` prop.

Use the explicit `Fragment` component.

```jsx
import { Fragment } from "react";

function UserList({ users }) {
  return (
    <div>
      {users.map((user) => (
        <Fragment key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </Fragment>
      ))}
    </div>
  );
}
```

This allows React to identify the complete group as one list item.

# 🗁 Rendering Nested Lists

Lists can contain other lists.

For example, a category may contain multiple products.

```jsx
function Categories({ categories }) {
  return (
    <div>
      {categories.map((category) => (
        <section key={category.id}>
          <h2>{category.name}</h2>

          <ul>
            {category.products.map((product) => (
              <li key={product.id}>
                {product.name}
              </li>
            ))}
          </ul>
        </section>
      ))}
    </div>
  );
}
```

Each mapped collection needs keys among its own siblings.

The category keys and product keys belong to separate collections.

# 🗁 Rendering Lists with Filtering

You can filter an array before rendering it.

```jsx
function ActiveUsers({ users }) {
  const activeUsers = users.filter(
    (user) => user.isActive
  );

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

The `filter()` method returns a new array containing only the elements that satisfy the condition.

Using stable IDs means filtering does not change the identity of the remaining list items.

You can also combine filtering and mapping:

```jsx
function ActiveUsers({ users }) {
  return (
    <ul>
      {users
        .filter((user) => user.isActive)
        .map((user) => (
          <li key={user.id}>
            {user.name}
          </li>
        ))}
    </ul>
  );
}
```

For complex operations, separating the transformation into variables often improves readability.

# 🗁 Rendering Lists with Sorting

Sorting can change the order of elements.

```jsx
function ProductList({ products }) {
  const sortedProducts = [...products].sort(
    (a, b) => a.price - b.price
  );

  return (
    <ul>
      {sortedProducts.map((product) => (
        <li key={product.id}>
          {product.name} - ${product.price}
        </li>
      ))}
    </ul>
  );
}
```

The spread operator creates a shallow copy before sorting.

This is important because `sort()` mutates the original array.

Stable keys allow React to identify products even when their positions change.

# 🗁 Rendering Lists with Search

A search interface often filters a collection based on user input.

```jsx
import { useState } from "react";

function ProductSearch({ products }) {
  const [query, setQuery] = useState("");

  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <div>
      <input
        type="search"
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search products..."
      />

      {filteredProducts.length === 0 ? (
        <p>No products found.</p>
      ) : (
        <ul>
          {filteredProducts.map((product) => (
            <li key={product.id}>
              {product.name}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

This example combines:

* Controlled input state.
* Array filtering.
* Conditional rendering.
* List rendering.
* Stable keys.

# 🗁 Rendering Lists with Conditional Items

Sometimes individual items should only be displayed when they satisfy a condition.

```jsx
function Navigation({ links }) {
  return (
    <nav>
      <ul>
        {links.map((link) =>
          link.isVisible ? (
            <li key={link.id}>
              <a href={link.href}>
                {link.label}
              </a>
            </li>
          ) : null
        )}
      </ul>
    </nav>
  );
}
```

Each visible list item has a stable key.

Alternatively, filter the list first:

```jsx
const visibleLinks = links.filter(
  (link) => link.isVisible
);
```

Then render the filtered array.

Filtering first can make more complex list transformations easier to understand.

# 🗁 Keys and Component State

Keys influence component identity and state preservation.

Consider a reusable input component:

```jsx
import { useState } from "react";

function UserInput({ user }) {
  const [name, setName] = useState(user.name);

  return (
    <div>
      <h2>{user.name}</h2>

      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
      />
    </div>
  );
}
```

Now render it using different users:

```jsx
function App({ user }) {
  return (
    <UserInput user={user} />
  );
}
```

If the same component remains at the same tree position, React may preserve its local state when the `user` prop changes.

This means the input state may still contain the previous user's edited name.

If each user should have an independent component identity, use a key:

```jsx
function App({ user }) {
  return (
    <UserInput
      key={user.id}
      user={user}
    />
  );
}
```

When the key changes, React treats the component as a different instance and resets its local state.

This is a useful technique for switching between records in editing interfaces.

# 🗁 Keys and Reconciliation

Reconciliation is the process React uses to compare previous and next UI descriptions and determine the required updates.

Keys help React match elements across different renders.

For example:

```jsx
const previous = [
  { id: "a", name: "John" },
  { id: "b", name: "Alex" },
];

const next = [
  { id: "c", name: "Sarah" },
  { id: "a", name: "John" },
  { id: "b", name: "Alex" },
];
```

React can use the keys to identify:

* `c` as a new item.
* `a` as an existing item.
* `b` as an existing item.

Without stable keys, matching elements becomes less reliable when list items change position.

Keys are one part of React's reconciliation process. Element types and tree positions also influence identity.

# 🗁 Dynamic Lists and Adding Items

Applications often allow users to add new items dynamically.

```jsx
import { useState } from "react";

function TodoList() {
  const [todos, setTodos] = useState([
    { id: "todo-1", text: "Learn React" },
    { id: "todo-2", text: "Build a project" },
  ]);

  function addTodo() {
    const newTodo = {
      id: crypto.randomUUID(),
      text: "New task",
    };

    setTodos((previousTodos) => [
      ...previousTodos,
      newTodo,
    ]);
  }

  return (
    <div>
      <button onClick={addTodo}>
        Add Todo
      </button>

      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

The identifier is generated when the new item is created, not during rendering.

This keeps the key stable throughout the item's lifetime.

# 🗁 Dynamic Lists and Removing Items

Removing an item can be implemented using `filter()`.

```jsx
import { useState } from "react";

function TodoList() {
  const [todos, setTodos] = useState([
    { id: "todo-1", text: "Learn React" },
    { id: "todo-2", text: "Build a project" },
    { id: "todo-3", text: "Practice React" },
  ]);

  function removeTodo(id) {
    setTodos((previousTodos) =>
      previousTodos.filter((todo) => todo.id !== id)
    );
  }

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          {todo.text}

          <button onClick={() => removeTodo(todo.id)}>
            Remove
          </button>
        </li>
      ))}
    </ul>
  );
}
```

The filter operation creates a new array without the selected item.

Stable keys allow React to preserve the identity of the remaining items.

# 🗁 Dynamic Lists and Updating Items

You can update a particular item using `map()`.

```jsx
import { useState } from "react";

function TodoList() {
  const [todos, setTodos] = useState([
    { id: "todo-1", text: "Learn React", completed: false },
    { id: "todo-2", text: "Build a project", completed: false },
  ]);

  function toggleTodo(id) {
    setTodos((previousTodos) =>
      previousTodos.map((todo) =>
        todo.id === id
          ? { ...todo, completed: !todo.completed }
          : todo
      )
    );
  }

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>
          <label>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />

            {todo.text}
          </label>
        </li>
      ))}
    </ul>
  );
}
```

This example demonstrates:

* Immutable state updates.
* Stable list keys.
* Controlled checkboxes.
* Item-specific event handlers.

# 🗁 Rendering Large Lists

Rendering thousands of elements can become expensive.

For example:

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

If `users` contains tens of thousands of records, rendering every item may create unnecessary DOM and layout work.

A technique called list virtualization renders only the items currently needed in the visible region, plus a small buffer.

Common virtualization libraries include:

* `react-window`.
* `@tanstack/react-virtual`.

Virtualization is useful for:

* Large tables.
* Activity feeds.
* Chat histories.
* Product catalogs.
* Long user directories.

Stable keys remain important when using virtualization.

# 🗁 Common List Rendering Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Missing keys | React cannot reliably identify list items | Provide stable keys |
| Using array indexes for dynamic lists | Component identity can become incorrect | Use stable item IDs |
| Generating random keys during rendering | Components repeatedly remount | Generate IDs when creating records |
| Placing keys inside child components | The mapped element still lacks a key | Put keys on elements returned by `map()` |
| Expecting `props.key` to work | React does not pass keys as normal props | Pass the ID separately |
| Using duplicate sibling keys | React cannot reliably distinguish elements | Ensure sibling keys are unique |
| Mutating arrays with `sort()` | Original state data is modified | Sort a copy |
| Rendering large collections without optimization | Excessive DOM and rendering work | Consider virtualization |
| Using unstable identifiers | Component state can attach to the wrong record | Preserve stable identifiers |

# 🗁 Best Practices

* Use `map()` to transform arrays into JSX.
* Prefer stable database or application-generated IDs.
* Keep keys unique among siblings.
* Keep keys stable across renders.
* Avoid array indexes when list items can change.
* Never generate random keys during rendering.
* Place keys on the outermost mapped element.
* Pass IDs separately when child components need them.
* Use fragments with explicit keys for multiple sibling elements.
* Use immutable array operations when updating React state.
* Copy arrays before using mutating methods such as `sort()`.
* Handle empty collections with appropriate UI.
* Consider virtualization for very large lists.

# 🗁 Practice Exercises

**Exercise: User List**

Create a user list containing:

* User ID.
* Name.
* Email.
* Role.

Requirements:

* Render users with `map()`.
* Use stable IDs as keys.
* Display each user in a reusable component.

**Exercise: Todo Application**

Create a todo application.

Requirements:

* Add tasks.
* Remove tasks.
* Mark tasks as completed.
* Update task descriptions.
* Use stable IDs.
* Avoid mutating existing state arrays.

**Exercise: Product Catalog**

Build a product catalog.

Requirements:

* Render products.
* Search products by name.
* Filter by category.
* Sort by price.
* Display an empty state.
* Preserve stable keys during filtering and sorting.

**Exercise: Nested Categories**

Create categories containing multiple products.

Requirements:

* Render category names.
* Render nested product lists.
* Use unique keys for each sibling collection.
* Display an empty message when a category has no products.

**Exercise: Reconciliation Experiment**

Create a list of stateful input components.

Requirements:

* Add an item at the beginning.
* Remove an item from the middle.
* Reorder the list.
* Compare stable IDs with array indexes as keys.
* Observe how input state behaves.

**Exercise: Large List**

Generate a collection of several thousand users.

Requirements:

* Render the collection.
* Observe browser performance.
* Implement list virtualization.
* Compare rendering and scrolling performance.

# 🗁 Key Takeaways

* React uses JavaScript arrays to render collections of elements.
* The `map()` method is commonly used to transform data into JSX.
* Keys help React identify list elements across renders.
* Stable identifiers are generally the best keys.
* Array indexes are risky for dynamic lists.
* Random keys cause unnecessary component remounting.
* Keys are special React attributes and are not available through `props`.
* Every mapped sibling collection needs appropriate keys.
* Keys influence component identity and state preservation.
* Immutable array operations help maintain predictable React state.
* List virtualization improves performance for large collections.
* Correct keys make dynamic list rendering more predictable and reliable.
