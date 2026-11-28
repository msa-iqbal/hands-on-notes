# React Props

Props (short for properties) are used to pass data from one React component to another.

They allow components to receive dynamic information from their parent components and use that information to render their UI.

Without props, components often contain hardcoded values, making them difficult to reuse.

For example, consider a user profile component:

```jsx
function UserProfile() {
  return (
    <div>
      <h2>Muhammad</h2>
      <p>Software Engineer</p>
    </div>
  );
}
```

This component always displays the same user information.

Using props, we can make it reusable:

```jsx
function UserProfile({ name, role }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{role}</p>
    </div>
  );
}

function App() {
  return (
    <>
      <UserProfile
        name="Muhammad"
        role="Software Engineer"
      />

      <UserProfile
        name="Sarah"
        role="Frontend Developer"
      />
    </>
  );
}
```

Now the same component can display different information depending on the props it receives.

# 🗁 What Are Props?

Props are read-only inputs passed to a component by its parent.

They allow a component to:

* Receive dynamic data.
* Configure its appearance.
* Control its rendered content.
* Share information between parent and child components.
* Support reusable component designs.

Consider this relationship:

```text
Parent Component
       |
       | passes props
       ▼
Child Component
       |
       | uses props
       ▼
Rendered UI
```

Example:

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  return <Welcome name="Muhammad" />;
}
```

Here:

* `App` is the parent component.
* `Welcome` is the child component.
* `name="Muhammad"` is a prop passed to `Welcome`.
* `props.name` accesses the received value.

# 🗁 Passing Props

Props are passed to components using JSX attributes.

```jsx
function User({ name, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
}

function App() {
  return (
    <User
      name="Muhammad"
      age={25}
    />
  );
}
```

Different JavaScript values can be passed as props.

**String values**

```jsx
<User name="Muhammad" />
```

**Number values**

```jsx
<User age={25} />
```

**Boolean values**

```jsx
<User isActive={true} />
```

Boolean shorthand:

```jsx
<User isActive />
```

**Variables**

```jsx
function App() {
  const username = "Muhammad";
  const userAge = 25;

  return (
    <User
      name={username}
      age={userAge}
    />
  );
}
```

**Expressions**

```jsx
<User age={20 + 5} />
```

**Arrays**

```jsx
function App() {
  const skills = ["JavaScript", "React", "TypeScript"];

  return <User skills={skills} />;
}
```

**Objects**

```jsx
function App() {
  const user = {
    name: "Muhammad",
    role: "Software Engineer",
  };

  return <User user={user} />;
}
```

# 🗁 Receiving Props

A function component receives props as its first argument.

There are two common ways to access them.

**Using the props object**

```jsx
function User(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.role}</p>
    </div>
  );
}
```

**Using destructuring**

```jsx
function User({ name, role }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{role}</p>
    </div>
  );
}
```

Destructuring is commonly preferred because it makes the component code shorter and easier to read.

Both approaches access the same props.

# 🗁 Destructuring Props

JavaScript destructuring allows specific properties to be extracted from an object.

Since React passes props as an object, destructuring is a convenient way to receive them.

```jsx
function Product({ name, price, category }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Price: ${price}</p>
      <p>Category: {category}</p>
    </div>
  );
}
```

The equivalent implementation without destructuring:

```jsx
function Product(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>Price: ${props.price}</p>
      <p>Category: {props.category}</p>
    </div>
  );
}
```

Destructuring can also rename properties:

```jsx
function User({ name: username, role: jobTitle }) {
  return (
    <div>
      <h2>{username}</h2>
      <p>{jobTitle}</p>
    </div>
  );
}
```

# 🗁 Default Props Values

A component can define default values for props using JavaScript default parameters.

These values are used when a prop is missing or explicitly set to `undefined`.

```jsx
function User({ name = "Guest", role = "Visitor" }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{role}</p>
    </div>
  );
}

function App() {
  return (
    <>
      <User name="Muhammad" role="Developer" />
      <User />
    </>
  );
}
```

The first component displays the provided values.

The second component displays the default values.

Default values also work with the complete props object:

```jsx
function User(props) {
  const name = props.name ?? "Guest";

  return <h2>{name}</h2>;
}
```

The nullish coalescing operator `??` provides a fallback when the value is `null` or `undefined`.

# 🗁 Passing Functions as Props

Props can contain functions as well as data.

This allows a parent component to provide behavior that a child component can execute.

```jsx
function Button({ onClick }) {
  return (
    <button onClick={onClick}>
      Click Me
    </button>
  );
}

function App() {
  function handleClick() {
    alert("Button clicked!");
  }

  return <Button onClick={handleClick} />;
}
```

Here:

* `App` defines the `handleClick` function.
* `App` passes the function to `Button`.
* `Button` receives it through the `onClick` prop.
* Clicking the button executes the parent's function.

Notice that `handleClick` is passed without parentheses.

```jsx
<Button onClick={handleClick} />
```

Passing `handleClick()` would execute the function during rendering rather than passing the function reference.

# 🗁 Passing JSX as Props

Props can also contain JSX elements.

This technique allows a parent component to customize the content rendered by a child.

```jsx
function Card({ content }) {
  return (
    <div className="card">
      {content}
    </div>
  );
}

function App() {
  return (
    <Card
      content={
        <>
          <h2>React Development</h2>
          <p>Learn component-based development.</p>
        </>
      }
    />
  );
}
```

This pattern is useful when a component needs flexible content.

A common alternative for this purpose is the special `children` prop.

# 🗁 The Children Prop

When JSX elements are placed between a component's opening and closing tags, React makes that content available through the `children` prop.

Example:

```jsx
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

function App() {
  return (
    <Card>
      <h2>React Components</h2>
      <p>Components make interfaces reusable.</p>
    </Card>
  );
}
```

The content inside `Card` is passed automatically as `children`.

This makes components more flexible because their content can be customized by the parent.

Another example:

```jsx
function Container({ children }) {
  return (
    <section className="container">
      {children}
    </section>
  );
}

function App() {
  return (
    <Container>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>
      <button>Explore</button>
    </Container>
  );
}
```

The `children` prop is especially useful for:

* Layout components.
* Card components.
* Modal components.
* Dialog components.
* Wrapper components.
* Reusable containers.

# 🗁 Passing Objects as Props

Objects allow related data to be grouped and passed through a single prop.

```jsx
function UserProfile({ user }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <p>{user.role}</p>
    </div>
  );
}

function App() {
  const user = {
    name: "Muhammad",
    email: "muhammad@example.com",
    role: "Software Engineer",
  };

  return <UserProfile user={user} />;
}
```

This approach is useful when a component requires several related properties.

You can also destructure the object inside the component:

```jsx
function UserProfile({ user }) {
  const { name, email, role } = user;

  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
      <p>{role}</p>
    </div>
  );
}
```

# 🗁 Passing Arrays as Props

Arrays are useful for passing collections of data to components.

```jsx
function SkillList({ skills }) {
  return (
    <ul>
      {skills.map((skill) => (
        <li key={skill.id}>
          {skill.name}
        </li>
      ))}
    </ul>
  );
}

function App() {
  const skills = [
    { id: 1, name: "JavaScript" },
    { id: 2, name: "React" },
    { id: 3, name: "TypeScript" },
  ];

  return <SkillList skills={skills} />;
}
```

The child component receives the array and renders its elements.

This pattern is commonly used for:

* Product collections.
* User lists.
* Navigation menus.
* Blog posts.
* Notifications.
* Dashboard statistics.

# 🗁 Props Are Read-Only

Props are read-only inputs.

A child component should never directly modify the props it receives.

Incorrect:

```jsx
function User({ name }) {
  name = "Updated Name";

  return <h2>{name}</h2>;
}
```

The component is attempting to reassign its received value.

Correct:

```jsx
function User({ name }) {
  const displayName = name || "Guest";

  return <h2>{displayName}</h2>;
}
```

If a component needs to change information, use an appropriate state-management mechanism.

For example, a parent can manage state and pass both the current value and an update function to a child.

```jsx
import { useState } from "react";

function User({ name, onChangeName }) {
  return (
    <div>
      <h2>{name}</h2>

      <button onClick={() => onChangeName("Sarah")}>
        Change Name
      </button>
    </div>
  );
}

function App() {
  const [name, setName] = useState("Muhammad");

  return (
    <User
      name={name}
      onChangeName={setName}
    />
  );
}
```

The parent owns the state, while the child requests an update through the callback.

# 🗁 Props vs State

Props and state both influence what a component renders, but they serve different purposes.

| Feature | Props | State |
| --- | --- | --- |
| Purpose | Pass data into a component | Manage data within a component |
| Ownership | Controlled by the parent | Managed by the component that owns it |
| Modification | Read-only in the receiving component | Updated through state setters or dispatch |
| Data flow | Parent to child | Can affect the component and its descendants |
| Updates | Change when the parent provides new values | Change through state updates |
| Main use | Configuration and communication | Dynamic and interactive data |

Example of props:

```jsx
function User({ name }) {
  return <h2>{name}</h2>;
}

function App() {
  return <User name="Muhammad" />;
}
```

Example of state:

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

Props provide external inputs, while state represents data managed through React's state mechanisms.

# 🗁 Props Drilling

Props drilling occurs when data needs to pass through multiple intermediate components to reach a deeply nested child.

Example:

```jsx
function App() {
  const username = "Muhammad";

  return <Dashboard username={username} />;
}

function Dashboard({ username }) {
  return <Profile username={username} />;
}

function Profile({ username }) {
  return <UserInfo username={username} />;
}

function UserInfo({ username }) {
  return <h2>{username}</h2>;
}
```

The data flows through:

```text
App
 |
 ▼
Dashboard
 |
 ▼
Profile
 |
 ▼
UserInfo
```

Even though `Dashboard` and `Profile` do not use the username directly, they must pass it along.

For larger applications, this can become difficult to maintain.

Possible solutions include:

* Component composition.
* React Context.
* Dedicated state-management libraries.
* Better component ownership and data-flow design.

Props drilling is not automatically a problem. Passing props through a few layers is often perfectly reasonable.

# 🗁 Props Spreading

JavaScript spread syntax allows an object’s properties to be passed as individual component props.

```jsx
function User({ name, age, role }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Role: {role}</p>
    </div>
  );
}

function App() {
  const user = {
    name: "Muhammad",
    age: 25,
    role: "Software Engineer",
  };

  return <User {...user} />;
}
```

This is equivalent to:

```jsx
<User
  name={user.name}
  age={user.age}
  role={user.role}
/>
```

Props spreading can reduce repetitive code, but avoid passing large objects containing unrelated or unnecessary properties.

# 🗁 Special Props: key and ref

React has special attributes that have behavior beyond ordinary props.

**key**

The `key` attribute helps React identify elements in lists.

```jsx
function App() {
  const users = [
    { id: 1, name: "John" },
    { id: 2, name: "Sarah" },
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

`key` is not available as a normal prop inside the component.

If the component needs the same identifier, pass it separately:

```jsx
<UserCard
  key={user.id}
  userId={user.id}
  name={user.name}
/>
```

**ref**

A `ref` provides access to a DOM node or another value managed through React's ref mechanism.

For example, React 19 allows function components to receive `ref` as a prop:

```jsx
function TextInput({ ref }) {
  return <input ref={ref} type="text" />;
}
```

Earlier React versions generally use `forwardRef` to pass refs through function components.

Refs are explored in more detail in the React Hooks and Advanced sections.

# 🗁 Props Validation

JavaScript does not automatically enforce the shape of ordinary React props.

Several approaches can help validate props.

**TypeScript**

TypeScript allows developers to define the expected properties and their types.

```tsx
type UserProps = {
  name: string;
  age: number;
  isActive?: boolean;
};

function User({
  name,
  age,
  isActive = true,
}: UserProps) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>Status: {isActive ? "Active" : "Inactive"}</p>
    </div>
  );
}
```

Here:

* `name` must be a string.
* `age` must be a number.
* `isActive` is optional.
* TypeScript checks these types during development.

**Runtime validation**

Libraries such as Zod can validate data at runtime, particularly when data comes from APIs or external sources.

```jsx
import { z } from "zod";

const UserSchema = z.object({
  name: z.string(),
  age: z.number(),
  isActive: z.boolean().optional(),
});

const user = UserSchema.parse({
  name: "Muhammad",
  age: 25,
  isActive: true,
});
```

Runtime validation is especially useful when the data cannot be trusted to follow a TypeScript type definition.

# 🗁 Common Props Mistakes

**Forgetting curly braces for JavaScript values**

Incorrect:

```jsx
<User age="25" />
```

This passes a string.

Correct:

```jsx
<User age={25} />
```

This passes a number.

**Calling a callback while passing it**

Incorrect:

```jsx
<Button onClick={handleClick()} />
```

Correct:

```jsx
<Button onClick={handleClick} />
```

**Trying to modify props**

Incorrect:

```jsx
function User({ name }) {
  name = "Sarah";

  return <h2>{name}</h2>;
}
```

Correct:

```jsx
function User({ name }) {
  return <h2>{name}</h2>;
}
```

**Forgetting to pass required data**

Incorrect:

```jsx
function User({ name }) {
  return <h2>{name.toUpperCase()}</h2>;
}

function App() {
  return <User />;
}
```

This can cause an error because `name` is undefined.

Correct:

```jsx
function User({ name = "Guest" }) {
  return <h2>{name.toUpperCase()}</h2>;
}
```

**Passing unnecessary props**

Avoid passing unrelated properties to components. Keep component interfaces focused and understandable.

**Confusing props with state**

Do not use props as locally mutable data. Use state when the component needs to manage changing information.

# 🗁 Practical Example: Reusable Product Cards

This example demonstrates how props make a component reusable.

**ProductCard.jsx**

```jsx
function ProductCard({ name, price, category, inStock }) {
  return (
    <article className="product-card">
      <h2>{name}</h2>

      <p>Category: {category}</p>

      <p>Price: ${price}</p>

      <p>
        Status: {inStock ? "Available" : "Out of Stock"}
      </p>
    </article>
  );
}

export default ProductCard;
```

**App.jsx**

```jsx
import ProductCard from "./components/ProductCard";

function App() {
  const products = [
    {
      id: 1,
      name: "Laptop",
      price: 1200,
      category: "Electronics",
      inStock: true,
    },
    {
      id: 2,
      name: "Keyboard",
      price: 80,
      category: "Accessories",
      inStock: true,
    },
    {
      id: 3,
      name: "Monitor",
      price: 350,
      category: "Electronics",
      inStock: false,
    },
  ];

  return (
    <main>
      <h1>Our Products</h1>

      <div className="product-list">
        {products.map((product) => (
          <ProductCard
            key={product.id}
            name={product.name}
            price={product.price}
            category={product.category}
            inStock={product.inStock}
          />
        ))}
      </div>
    </main>
  );
}

export default App;
```

The same `ProductCard` component renders different products using different prop values.

This pattern is widely used in e-commerce applications, dashboards, admin panels, and content-management systems.

# 🗁 Props Best Practices

* Treat props as immutable inputs.
* Use meaningful prop names.
* Prefer destructuring when it improves readability.
* Define sensible default values for optional props.
* Pass only the data a component actually needs.
* Use callbacks to communicate child interactions to parents.
* Use `children` for flexible nested content.
* Keep component interfaces small and predictable.
* Use TypeScript for compile-time prop type checking when appropriate.
* Use runtime validation for untrusted external data.
* Avoid unnecessary props drilling, but do not introduce global state prematurely.
* Document complex component APIs.

# 🗁 Practice Exercises

**Beginner**

* Create a `User` component that accepts `name` and `age`.
* Create a `Product` component that accepts `name` and `price`.
* Pass string, number, and boolean values as props.
* Practice receiving props using destructuring.
* Create default values for optional props.

**Intermediate**

* Create a reusable `ProductCard` component.
* Pass an object containing user information to a profile component.
* Pass an array of products to a list component.
* Pass a function from a parent to a child component.
* Build a reusable `Card` component using the `children` prop.
* Practice passing JSX as a prop.

**Advanced**

* Build an e-commerce product listing using reusable components.
* Create a dashboard with several components receiving different data.
* Demonstrate props drilling across multiple component levels.
* Refactor a component to reduce unnecessary props.
* Define component prop types using TypeScript.
* Design a reusable component API with optional props, callbacks, and nested content.

# 🗁 Further Reading

* [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
* [React: Passing JSX as Children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
* [React: Responding to Events](https://react.dev/learn/responding-to-events)
* [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
* [React: Managing State](https://react.dev/learn/managing-state)
