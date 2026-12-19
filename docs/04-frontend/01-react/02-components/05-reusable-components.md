# Reusable Components

Reusable components are React components designed to be used in multiple places within an application or across different applications.

Instead of duplicating the same UI structure and behavior throughout a project, developers create components that can be configured through props and composed with other components.

Reusable components are essential for building maintainable, consistent, and scalable React applications.

# 🗁 What Are Reusable Components?

A reusable component is a component that can serve multiple use cases without requiring its internal implementation to be rewritten.

For example, an application may need buttons in several places:

* Login form.
* Registration form.
* Product page.
* Navigation bar.
* Dashboard.
* Settings page.

Instead of creating separate button implementations, you can build one reusable component.

```jsx
function Button({ children }) {
  return (
    <button className="button">
      {children}
    </button>
  );
}

function App() {
  return (
    <div>
      <Button>Login</Button>
      <Button>Register</Button>
      <Button>Save Changes</Button>
    </div>
  );
}

export default App;
```

The same `Button` component is reused with different content.

# 🗁 Why Reusable Components Matter

Reusable components reduce duplication and establish consistent UI patterns.

Their main benefits include:

* **Code reuse:** Write an implementation once and use it in multiple places.
* **Consistency:** Maintain a common appearance and behavior.
* **Maintainability:** Update shared components instead of editing duplicated implementations.
* **Scalability:** Build larger applications from smaller building blocks.
* **Testability:** Test individual components independently.
* **Productivity:** Reduce repetitive development work.
* **Separation of concerns:** Keep reusable UI logic separate from page-specific logic.

For example, changing a shared button's padding or border radius can update every location where that component is used.

# 🗁 Reusability Through Props

Props allow components to support different configurations.

A component should not be limited to one fixed set of values when those values can reasonably be provided by its parent.

**Less reusable implementation**

```jsx
function UserCard() {
  return (
    <article className="user-card">
      <h2>John Doe</h2>
      <p>Software Engineer</p>
    </article>
  );
}
```

This component always displays the same user.

**Reusable implementation**

```jsx
function UserCard({ name, role }) {
  return (
    <article className="user-card">
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}

function App() {
  return (
    <div>
      <UserCard
        name="John Doe"
        role="Software Engineer"
      />

      <UserCard
        name="Sarah"
        role="UI Designer"
      />
    </div>
  );
}
```

Now the component supports different users without changing its implementation.

# 🗁 Reusability Through the Children Prop

The `children` prop allows a component to receive flexible content.

This is useful when the component's outer structure remains the same but its internal content varies.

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
    <div>
      <Card>
        <h2>Profile</h2>
        <p>Manage your personal information.</p>
      </Card>

      <Card>
        <h2>Settings</h2>
        <p>Configure your application.</p>
      </Card>

      <Card>
        <h2>Notifications</h2>
        <p>View your latest notifications.</p>
      </Card>
    </div>
  );
}
```

The `Card` component controls the shared structure, while the parent controls the content.

# 🗁 Reusability Through Configuration

A reusable component can expose configuration options through props.

For example, a button may support different visual variants and disabled states.

```jsx
function Button({
  children,
  variant = "primary",
  disabled = false
}) {
  return (
    <button
      className={`button button-${variant}`}
      disabled={disabled}
    >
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

      <Button disabled>
        Processing
      </Button>
    </div>
  );
}
```

The component exposes a small configuration interface without requiring callers to understand its internal implementation.

# 🗁 Reusable Components and Single Responsibility

A reusable component should have a clear responsibility.

For example, consider a product card.

It may need to display:

* Product name.
* Product image.
* Product price.
* Product description.
* Availability status.

A focused component can handle this presentation without also managing unrelated application responsibilities.

```jsx
function ProductCard({ product }) {
  return (
    <article className="product-card">
      <img
        src={product.image}
        alt={product.name}
      />

      <h2>{product.name}</h2>

      <p>{product.description}</p>

      <strong>${product.price}</strong>

      <p>
        {product.available ? "In Stock" : "Out of Stock"}
      </p>
    </article>
  );
}
```

This component focuses on displaying product information.

Product retrieval, authentication, payment processing, and other unrelated responsibilities should be handled by appropriate application layers.

# 🗁 Reusable Components and Separation of Concerns

Reusable components become easier to maintain when their responsibilities are separated.

Consider a product page with:

* Product data.
* Product presentation.
* User interaction.
* Page layout.

These concerns can be organized into separate components.

```jsx
function ProductImage({ src, alt }) {
  return <img src={src} alt={alt} />;
}

function ProductDetails({ product }) {
  return (
    <section>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <strong>${product.price}</strong>
    </section>
  );
}

function ProductActions({ onAddToCart }) {
  return (
    <button onClick={onAddToCart}>
      Add to Cart
    </button>
  );
}

function ProductPage({ product, onAddToCart }) {
  return (
    <main>
      <ProductImage
        src={product.image}
        alt={product.name}
      />

      <ProductDetails product={product} />

      <ProductActions onAddToCart={onAddToCart} />
    </main>
  );
}
```

Each component has a distinct presentation or interaction responsibility.

This separation makes the interface easier to extend and maintain.

# 🗁 Reusable Components and Callback Props

Some components need to notify their parent when a user performs an action.

Function props, commonly called callback props, provide this communication mechanism.

```jsx
function DeleteButton({ onDelete }) {
  return (
    <button
      type="button"
      onClick={onDelete}
    >
      Delete
    </button>
  );
}

function UserCard({ user }) {
  function handleDelete() {
    console.log(`Deleting ${user.name}`);
  }

  return (
    <article>
      <h2>{user.name}</h2>
      <DeleteButton onDelete={handleDelete} />
    </article>
  );
}
```

The child button does not need to know how deletion works. It only invokes the callback provided by its parent.

This keeps the button reusable in different application contexts.

# 🗁 Reusable Components and Native HTML Attributes

Reusable components should preserve useful native HTML functionality.

For example, a custom button should support attributes such as:

* `type`
* `disabled`
* `className`
* `aria-label`
* `onClick`

```jsx
function Button({
  children,
  variant = "primary",
  ...rest
}) {
  return (
    <button
      className={`button button-${variant}`}
      {...rest}
    >
      {children}
    </button>
  );
}
```

Usage:

```jsx
function App() {
  return (
    <div>
      <Button type="button">
        Save
      </Button>

      <Button
        type="submit"
        disabled
        aria-label="Submit form"
      >
        Submit
      </Button>
    </div>
  );
}
```

The component provides its own styling while preserving standard button attributes.

Be careful when forwarding props. Component-specific properties should be handled intentionally rather than passed blindly to DOM elements.

# 🗁 Reusable Form Components

Forms are another common area where reusable components provide significant value.

A reusable input component can standardize labels, input attributes, and error presentation.

```jsx
function FormField({
  label,
  name,
  type = "text",
  error,
  ...rest
}) {
  const errorId = error ? `${name}-error` : undefined;

  return (
    <div className="form-field">
      <label htmlFor={name}>
        {label}
      </label>

      <input
        id={name}
        name={name}
        type={type}
        aria-invalid={Boolean(error)}
        aria-describedby={errorId}
        {...rest}
      />

      {error && (
        <p id={errorId} className="error">
          {error}
        </p>
      )}
    </div>
  );
}

function LoginForm() {
  return (
    <form>
      <FormField
        label="Email"
        name="email"
        type="email"
        placeholder="Enter your email"
      />

      <FormField
        label="Password"
        name="password"
        type="password"
        placeholder="Enter your password"
      />

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

The same `FormField` component can be reused throughout the application.

It also provides a consistent structure for labels, validation messages, and accessibility attributes.

# 🗁 Reusable Components and Data-Driven Rendering

A reusable component can be rendered multiple times using data collections.

```jsx
function UserCard({ user }) {
  return (
    <article className="user-card">
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </article>
  );
}

function UserList() {
  const users = [
    { id: 1, name: "John", role: "Developer" },
    { id: 2, name: "Sarah", role: "Designer" },
    { id: 3, name: "David", role: "Manager" }
  ];

  return (
    <section>
      {users.map((user) => (
        <UserCard
          key={user.id}
          user={user}
        />
      ))}
    </section>
  );
}
```

The `UserCard` component is reused for every item.

The parent controls which data is displayed, while the child controls how each item is presented.

Use stable, unique keys when rendering collections.

# 🗁 Reusable Components and Composition

Reusable components can be combined to build larger reusable structures.

For example:

```jsx
function Card({ children }) {
  return (
    <article className="card">
      {children}
    </article>
  );
}

function CardHeader({ children }) {
  return (
    <header className="card-header">
      {children}
    </header>
  );
}

function CardBody({ children }) {
  return (
    <div className="card-body">
      {children}
    </div>
  );
}

function CardFooter({ children }) {
  return (
    <footer className="card-footer">
      {children}
    </footer>
  );
}

function ProfileCard() {
  return (
    <Card>
      <CardHeader>
        <h2>John Doe</h2>
      </CardHeader>

      <CardBody>
        <p>Software Engineer</p>
      </CardBody>

      <CardFooter>
        <button>View Profile</button>
      </CardFooter>
    </Card>
  );
}
```

Each component has a small responsibility, and together they form a reusable component structure.

# 🗁 Component API Design

A component API is the interface through which other components configure and use it.

For React components, the API is primarily defined by their props, children, and supported behavior.

Consider a button API:

```jsx
<Button
  variant="primary"
  size="large"
  disabled={false}
>
  Save Changes
</Button>
```

This API communicates:

* The visual variant.
* The size.
* Whether interaction is disabled.
* The button content.

A good component API should be:

* Predictable.
* Easy to understand.
* Consistent.
* Flexible without being unnecessarily complicated.
* Explicit about supported behavior.

Avoid exposing dozens of unrelated props when a smaller interface would be sufficient.

Component API design is explored further in the dedicated component API topic.

# 🗁 Avoiding Overly Generic Components

A common mistake is trying to create one component that handles every possible use case.

For example:

```jsx
function UniversalComponent({
  type,
  title,
  subtitle,
  image,
  description,
  buttonText,
  buttonAction,
  isAdmin,
  isProduct,
  isProfile,
  showFooter,
  showSidebar
}) {
  // Many unrelated conditions and rendering branches
}
```

This component has too many responsibilities and becomes difficult to maintain.

Instead, create focused components that can be composed together.

```jsx
function ProductCard({ product }) {
  return (
    <Card>
      <h2>{product.name}</h2>
      <p>${product.price}</p>
    </Card>
  );
}

function ProfileCard({ user }) {
  return (
    <Card>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </Card>
  );
}
```

Both components reuse the generic `Card`, but each has a clear purpose.

A component should be reusable where reuse makes sense, not universal at the expense of clarity.

# 🗁 Component Reusability and Project Structure

A growing React project benefits from organizing reusable components separately from feature-specific components.

Example:

```text
src/
├── components/
│   ├── ui/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Card.jsx
│   │   └── Modal.jsx
│   │
│   └── layout/
│       ├── Header.jsx
│       ├── Sidebar.jsx
│       └── Footer.jsx
│
├── features/
│   ├── users/
│   │   ├── UserCard.jsx
│   │   └── UserList.jsx
│   │
│   └── products/
│       ├── ProductCard.jsx
│       └── ProductList.jsx
│
├── pages/
│   └── Dashboard.jsx
│
└── App.jsx
```

This structure separates general-purpose UI components from components associated with specific application features.

The exact organization depends on project size and architectural requirements.

# 🗁 Best Practices

* Design components around clear responsibilities.
* Use props to make components configurable.
* Use `children` for flexible nested content.
* Keep component APIs small and predictable.
* Reuse shared UI structures rather than duplicating markup.
* Use callback props for parent-child interaction.
* Preserve native HTML attributes when building custom controls.
* Use semantic HTML elements.
* Include accessibility attributes where appropriate.
* Keep feature-specific components separate from general UI components.
* Avoid creating components that handle unrelated responsibilities.
* Do not abstract every small piece of JSX unnecessarily.
* Prefer composition when multiple components need to work together.
* Test reusable components with different prop combinations.

# 🗁 Practical Example: Reusable UI Component Library

The following example demonstrates several reusable components working together.

```jsx
function Button({
  children,
  variant = "primary",
  ...rest
}) {
  return (
    <button
      className={`button button-${variant}`}
      {...rest}
    >
      {children}
    </button>
  );
}

function Card({ children }) {
  return (
    <article className="card">
      {children}
    </article>
  );
}

function CardHeader({ children }) {
  return (
    <header className="card-header">
      {children}
    </header>
  );
}

function CardBody({ children }) {
  return (
    <div className="card-body">
      {children}
    </div>
  );
}

function UserCard({ user, onViewProfile }) {
  return (
    <Card>
      <CardHeader>
        <h2>{user.name}</h2>
      </CardHeader>

      <CardBody>
        <p>{user.role}</p>

        <Button
          variant="primary"
          type="button"
          onClick={() => onViewProfile(user.id)}
        >
          View Profile
        </Button>
      </CardBody>
    </Card>
  );
}

function UserList() {
  const users = [
    { id: 1, name: "John Doe", role: "Developer" },
    { id: 2, name: "Sarah", role: "Designer" }
  ];

  function handleViewProfile(userId) {
    console.log("Viewing user:", userId);
  }

  return (
    <section>
      <h1>Users</h1>

      {users.map((user) => (
        <UserCard
          key={user.id}
          user={user}
          onViewProfile={handleViewProfile}
        />
      ))}
    </section>
  );
}

export default UserList;
```

This example combines:

* Configurable buttons.
* Flexible cards.
* Composable card sections.
* Feature-specific user cards.
* Callback props.
* Data-driven rendering.
* Reusable UI building blocks.

The components can be maintained independently and combined to create more complex interfaces.

# 🗁 Practice Exercises

* Build a reusable `Button` component with `variant`, `size`, and `disabled` props.
* Build a reusable `Card` component that accepts arbitrary children.
* Create a reusable `Input` component with label, placeholder, and error props.
* Create a `UserCard` that accepts a user object.
* Build a `ProductList` using a reusable `ProductCard`.
* Create a reusable `Modal` component that accepts a title and children.
* Create a reusable `Badge` component with different visual variants.
* Build a reusable `FormField` component that supports text, email, and password inputs.
* Create a reusable `PageLayout` component.
* Organize general UI components separately from feature-specific components.
* Refactor duplicated JSX into reusable components.
* Identify when a component has become too generic and should be divided into focused components.

# 🗁 Key Takeaways

* Reusable components are designed to serve multiple UI use cases.
* Props provide configuration and customization.
* The `children` prop enables flexible content.
* Callback props allow components to communicate through function calls.
* Composition combines reusable components into larger structures.
* Component APIs should be predictable and focused.
* Native HTML behavior and accessibility should be preserved.
* General UI components and feature-specific components serve different architectural purposes.
* Avoid both unnecessary duplication and excessive abstraction.
* Effective component reuse improves consistency, maintainability, and scalability.
