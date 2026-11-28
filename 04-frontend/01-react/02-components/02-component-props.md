# Component Props

Props (short for *properties*) are the mechanism React uses to pass data from a parent component to a child component.

They allow components to receive external data and render different UI based on that data. Props make components reusable, configurable, and easier to compose.

Instead of creating separate components for every variation of an interface, you can create one component and customize its behavior through props.

# 🗁 What Are Props?

Props are read-only inputs provided to a component by its parent.

Consider a component that displays a user's name:

```jsx
function UserProfile(props) {
  return <h2>{props.name}</h2>;
}

function App() {
  return (
    <main>
      <UserProfile name="John" />
      <UserProfile name="Sarah" />
      <UserProfile name="David" />
    </main>
  );
}
```

Each `UserProfile` instance receives a different `name` prop.

The rendered output is conceptually:

```text
John
Sarah
David
```

The parent component supplies the data, and the child component uses that data to determine what it renders.

# 🗁 How Props Work

The data flow between components is unidirectional, meaning it moves from parent to child.

```text
          Parent Component
                 |
          Passes props
                 |
        ┌────────┼────────┐
        |        |        |
      Child A  Child B  Child C
        |        |        |
      Render   Render   Render
```

For example:

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  return (
    <div>
      <Greeting name="Muhammad" />
    </div>
  );
}
```

The process:

* `App` renders `Greeting`.
* `App` passes the `name` property.
* React provides the component with its props.
* `Greeting` reads `props.name`.
* The component returns JSX using that value.

# 🗁 Passing Props to Components

Props are passed using JSX attributes.

```jsx
function Product(props) {
  return (
    <article>
      <h2>{props.name}</h2>
      <p>${props.price}</p>
    </article>
  );
}

function App() {
  return (
    <Product
      name="Laptop"
      price={1200}
    />
  );
}
```

The JSX attributes become properties of the component's props object.

Conceptually, the child receives:

```javascript
{
  name: "Laptop",
  price: 1200
}
```

String values can be passed using quotes, while JavaScript values and expressions use curly braces.

# 🗁 Accessing Props

A component receives props through its first parameter.

You can access individual properties using dot notation.

```jsx
function User(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>{props.email}</p>
      <p>{props.role}</p>
    </div>
  );
}

function App() {
  return (
    <User
      name="John Doe"
      email="john@example.com"
      role="Developer"
    />
  );
}
```

Here:

* `props.name` accesses the name.
* `props.email` accesses the email.
* `props.role` accesses the role.

The `props` parameter contains all properties passed by the parent component.

# 🗁 Destructuring Props

JavaScript destructuring provides a cleaner way to extract properties from an object.

Instead of writing:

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

You can destructure the required properties directly in the function parameter:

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

This is commonly used in modern React applications.

Destructuring can also happen inside the function body:

```jsx
function User(props) {
  const { name, role } = props;

  return (
    <div>
      <h2>{name}</h2>
      <p>{role}</p>
    </div>
  );
}
```

Both approaches are valid. Use whichever makes the component easier to understand.

# 🗁 Passing Different Data Types

Props can carry different JavaScript data types.

**String props**

```jsx
function Greeting({ name }) {
  return <h2>Hello, {name}!</h2>;
}

<Greeting name="John" />
```

**Number props**

```jsx
function Age({ value }) {
  return <p>Age: {value}</p>;
}

<Age value={25} />
```

**Boolean props**

```jsx
function Status({ isActive }) {
  return (
    <p>{isActive ? "Active" : "Inactive"}</p>
  );
}

<Status isActive={true} />
```

Boolean props can use shorthand syntax when the intended value is `true`:

```jsx
<Status isActive />
```

An omitted boolean prop is generally `undefined`, not automatically `false` unless the component defines a default.

**Array props**

```jsx
function Skills({ items }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item}>{item}</li>
      ))}
    </ul>
  );
}

function App() {
  const skills = ["JavaScript", "React", "TypeScript"];

  return <Skills items={skills} />;
}
```

**Object props**

```jsx
function UserCard({ user }) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </article>
  );
}

function App() {
  const user = {
    name: "Sarah",
    email: "sarah@example.com"
  };

  return <UserCard user={user} />;
}
```

**Function props**

Functions can also be passed as props. This allows a child component to request that its parent perform an operation.

```jsx
function ActionButton({ onAction }) {
  return (
    <button onClick={onAction}>
      Perform Action
    </button>
  );
}

function App() {
  function handleAction() {
    console.log("Action requested");
  }

  return <ActionButton onAction={handleAction} />;
}
```

The child receives the function reference and invokes it when needed.

# 🗁 Default Props

Sometimes a component should display a fallback value when a particular prop is not provided.

JavaScript default parameters provide a straightforward solution.

```jsx
function Greeting({ name = "Guest" }) {
  return <h1>Welcome, {name}!</h1>;
}

function App() {
  return (
    <div>
      <Greeting name="John" />
      <Greeting />
    </div>
  );
}
```

The output is:

```text
Welcome, John!
Welcome, Guest!
```

A default parameter is used when the property is missing or its value is `undefined`.

It does not replace values such as `null`, `false`, or an empty string.

For example:

```jsx
function Status({ isActive = true }) {
  return <p>{isActive ? "Active" : "Inactive"}</p>;
}
```

```jsx
<Status />
<Status isActive={false} />
```

The first component uses `true`, while the second explicitly uses `false`.

# 🗁 Props Are Read-Only

Props should never be modified by the receiving component.

React treats props as read-only inputs. A child component should use them to calculate its output, not change the values it receives.

Incorrect:

```jsx
function User({ name }) {
  name = "Updated Name";

  return <h2>{name}</h2>;
}
```

Correct:

```jsx
function User({ name }) {
  const displayName = name.toUpperCase();

  return <h2>{displayName}</h2>;
}
```

The second example derives a new value without modifying the original prop.

If a value needs to change through user interaction, use an appropriate state-management approach rather than modifying props. State is covered separately.

# 🗁 Passing Props Between Multiple Components

Props can be passed through multiple component levels.

```jsx
function UserDetails({ name, role }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>{role}</p>
    </div>
  );
}

function UserCard({ user }) {
  return (
    <article>
      <UserDetails
        name={user.name}
        role={user.role}
      />
    </article>
  );
}

function App() {
  const user = {
    name: "John Doe",
    role: "Software Engineer"
  };

  return <UserCard user={user} />;
}
```

Here:

* `App` passes the `user` object to `UserCard`.
* `UserCard` extracts the required values.
* `UserCard` passes those values to `UserDetails`.
* `UserDetails` renders the information.

This is an example of explicit data flow through a component hierarchy.

When many intermediate components only pass props without using them, the application may develop a pattern called prop drilling. Context and other state-management approaches can help when that becomes difficult to maintain.

# 🗁 The Special `children` Prop

React provides a special prop called `children`.

It represents the content placed between a component's opening and closing JSX tags.

```jsx
function Card({ children }) {
  return (
    <article className="card">
      {children}
    </article>
  );
}

function App() {
  return (
    <Card>
      <h2>Welcome</h2>
      <p>This content is passed as children.</p>
    </Card>
  );
}
```

The `Card` component does not need to know what content it receives. It simply renders that content inside its layout.

`children` can contain:

* Text.
* JSX elements.
* Other React components.
* Arrays of React nodes.
* Conditional content.
* Other supported React node types.

This is one of the most useful mechanisms for creating flexible components.

# 🗁 Spreading Props

JavaScript object spread syntax can be used to pass multiple properties to a component.

```jsx
function User({ name, role, location }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
      <p>{location}</p>
    </article>
  );
}

function App() {
  const user = {
    name: "Sarah",
    role: "Designer",
    location: "Dhaka"
  };

  return <User {...user} />;
}
```

The spread syntax passes each property individually.

Conceptually, this is equivalent to:

```jsx
<User
  name="Sarah"
  role="Designer"
  location="Dhaka"
/>
```

You can also combine spread props with explicit props:

```jsx
<User {...user} role="Frontend Developer" />
```

When properties overlap, later properties take precedence. In this example, the explicit `role` value overrides `user.role`.

Use prop spreading carefully. Explicit props can make component usage easier to understand, while excessive spreading may hide which values a component actually receives.

# 🗁 Forwarding Props to HTML Elements

Sometimes a component needs to accept additional properties and pass them to a native HTML element.

```jsx
function Button({ children, ...rest }) {
  return (
    <button {...rest}>
      {children}
    </button>
  );
}

function App() {
  return (
    <Button
      type="button"
      className="primary-button"
      disabled={false}
      onClick={() => console.log("Clicked")}
    >
      Save
    </Button>
  );
}
```

Here:

* `children` contains the button content.
* `...rest` collects the remaining properties.
* `{...rest}` forwards those properties to the native button.

This pattern is useful when creating reusable UI components that should preserve standard HTML attributes and event handlers.

Be intentional about which props are forwarded. Internal component-specific properties should not accidentally become invalid DOM attributes.

# 🗁 Props and Component Reusability

Props allow one component to support multiple configurations.

```jsx
function Button({ children, variant = "primary" }) {
  return (
    <button className={`button button-${variant}`}>
      {children}
    </button>
  );
}

function App() {
  return (
    <div>
      <Button variant="primary">
        Save
      </Button>

      <Button variant="secondary">
        Cancel
      </Button>

      <Button variant="danger">
        Delete
      </Button>
    </div>
  );
}
```

The same component can represent different button styles without duplicating its structure.

This improves:

* Reusability.
* Consistency.
* Maintainability.
* Separation of concerns.
* Component composition.

A good reusable component exposes a clear and understandable prop interface.

# 🗁 Common Mistakes

**Passing a string when a number is expected**

```jsx
function Product({ price }) {
  return <p>${price * 2}</p>;
}

<Product price="100" />
```

JavaScript may coerce the string during multiplication, but relying on implicit type conversion can lead to unexpected behavior.

Prefer:

```jsx
<Product price={100} />
```

**Using curly braces incorrectly**

```jsx
<User name={John} />
```

This attempts to use a JavaScript variable named `John`.

For a string literal, use:

```jsx
<User name="John" />
```

For a variable, use:

```jsx
const name = "John";

<User name={name} />
```

**Mutating props**

```jsx
function Product({ price }) {
  price = price + 100;

  return <p>${price}</p>;
}
```

Avoid assigning to received props. Derive a separate value instead.

```jsx
function Product({ price }) {
  const finalPrice = price + 100;

  return <p>${finalPrice}</p>;
}
```

**Confusing `children` with ordinary props**

```jsx
function Card({ title }) {
  return <article>{title}</article>;
}

<Card>
  <p>Card content</p>
</Card>
```

The nested paragraph is passed through `children`, not `title`.

Correct:

```jsx
function Card({ children }) {
  return <article>{children}</article>;
}
```

**Using unnecessary prop spreading**

```jsx
<User {...user} />
```

This is valid, but if a component only needs two properties, passing them explicitly may make the component interface clearer.

```jsx
<User
  name={user.name}
  email={user.email}
/>
```

# 🗁 Best Practices

* Treat props as read-only inputs.
* Use descriptive and consistent prop names.
* Destructure props when it improves readability.
* Provide sensible defaults for optional props.
* Use appropriate JavaScript data types.
* Pass functions when child components need to request parent actions.
* Use `children` for flexible component content.
* Keep component interfaces small and understandable.
* Avoid passing unnecessary data through multiple component levels.
* Forward native HTML attributes intentionally.
* Avoid excessive prop spreading.
* Document complex component props.
* Keep data flow predictable and unidirectional.

# 🗁 Practical Example: Reusable Product Card

```jsx
function ProductCard({
  name,
  description,
  price,
  discount = 0,
  isAvailable = true
}) {
  const finalPrice = price - (price * discount) / 100;

  return (
    <article className="product-card">
      <h2>{name}</h2>

      <p>{description}</p>

      <p>
        Price: ${finalPrice.toFixed(2)}
      </p>

      {discount > 0 && (
        <p>Discount: {discount}%</p>
      )}

      <p>
        {isAvailable ? "In Stock" : "Out of Stock"}
      </p>
    </article>
  );
}

function App() {
  return (
    <section>
      <ProductCard
        name="Laptop"
        description="High-performance laptop"
        price={1500}
        discount={10}
      />

      <ProductCard
        name="Keyboard"
        description="Mechanical keyboard"
        price={100}
        isAvailable={false}
      />
    </section>
  );
}

export default App;
```

This example demonstrates how a reusable component can accept multiple props, apply default values, calculate derived information, and render conditional content.

# 🗁 Practice Exercises

* Create a `Greeting` component that accepts a `name` prop.
* Create a `UserCard` component that accepts `name`, `email`, and `role`.
* Create a `ProductCard` component that accepts a product object.
* Pass string, number, boolean, array, object, and function values as props.
* Destructure props directly in a component's function parameter.
* Set default values for optional props.
* Create a `Card` component that renders nested content using `children`.
* Create a reusable `Button` component that accepts `variant`, `disabled`, and `children`.
* Forward additional HTML attributes to a native button element.
* Build a three-level component hierarchy and pass data from the top-level component to the deepest child.
* Refactor a component to avoid unnecessary prop spreading.
* Explain why a child component must not mutate its received props.

# 🗁 Key Takeaways

* Props are inputs passed from parent components to child components.
* Props support one-way data flow.
* A component receives props through its first function parameter.
* Destructuring makes accessing props more convenient.
* Props can contain strings, numbers, booleans, arrays, objects, functions, and React nodes.
* Props are read-only and should never be mutated.
* Default parameter values provide fallback values for missing or `undefined` props.
* The special `children` prop enables flexible component composition.
* Object spread syntax supports passing and forwarding multiple props.
* A well-designed prop interface makes components reusable and maintainable.
