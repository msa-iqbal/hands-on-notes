# Component Composition

Component composition is the practice of building complex user interfaces by combining smaller, independent React components.

Instead of creating large components that handle everything, composition allows developers to divide an interface into smaller pieces with clear responsibilities and combine them to create complete application features.

It is one of the fundamental design principles of React.

# 🗁 What Is Component Composition?

Component composition means combining multiple components to build a larger component or interface.

For example, a dashboard might contain:

* Header
* Sidebar
* Navigation
* Main content
* Statistics
* Recent activities
* Footer

Each part can be implemented as an independent component and combined inside a parent component.

```jsx
function Header() {
  return <header>Dashboard Header</header>;
}

function Sidebar() {
  return <aside>Sidebar Navigation</aside>;
}

function MainContent() {
  return <main>Dashboard Content</main>;
}

function Footer() {
  return <footer>Dashboard Footer</footer>;
}

function Dashboard() {
  return (
    <div>
      <Header />
      <Sidebar />
      <MainContent />
      <Footer />
    </div>
  );
}

export default Dashboard;
```

The `Dashboard` component composes smaller components into one complete interface.

# 🗁 Why Component Composition Matters

Component composition helps manage application complexity.

Without composition, developers often create large components containing unrelated responsibilities.

As an application grows, these components become difficult to understand, test, reuse, and maintain.

Composition provides several benefits:

* **Reusability:** Components can be reused in different parts of an application.
* **Maintainability:** Smaller components are easier to modify.
* **Separation of concerns:** Each component can focus on a specific responsibility.
* **Readability:** Component relationships make the UI structure easier to understand.
* **Flexibility:** Components can be combined in different ways.
* **Testability:** Smaller units can be tested independently.
* **Scalability:** Large interfaces can be organized into manageable component hierarchies.

# 🗁 Parent and Child Composition

A parent component can compose multiple child components.

```jsx
function UserAvatar() {
  return <img src="/avatar.png" alt="User avatar" />;
}

function UserName() {
  return <h2>John Doe</h2>;
}

function UserRole() {
  return <p>Software Engineer</p>;
}

function UserProfile() {
  return (
    <section>
      <UserAvatar />
      <UserName />
      <UserRole />
    </section>
  );
}
```

The `UserProfile` component combines three smaller components.

The relationship looks like this:

```text
UserProfile
├── UserAvatar
├── UserName
└── UserRole
```

This is a simple example of a component hierarchy.

# 🗁 Composition Through the Children Prop

The `children` prop is one of the most important tools for component composition.

It allows a component to receive arbitrary content between its opening and closing tags.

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
      <p>This is a reusable card component.</p>
      <button>Learn More</button>
    </Card>
  );
}
```

The `Card` component controls the outer structure, while the parent decides what content belongs inside it.

This separation makes the component flexible.

The same component can display different content:

```jsx
function App() {
  return (
    <div>
      <Card>
        <h2>Profile</h2>
        <p>User profile information.</p>
      </Card>

      <Card>
        <h2>Settings</h2>
        <p>Application settings.</p>
      </Card>

      <Card>
        <h2>Notifications</h2>
        <p>Your recent notifications.</p>
      </Card>
    </div>
  );
}
```

A single component supports multiple use cases without knowing the details of the content it receives.

# 🗁 Composition Through Named Slots

Sometimes a component needs several distinct content areas rather than one general `children` area.

You can create named slots by defining ordinary props that receive React nodes.

```jsx
function PageLayout({ header, sidebar, content, footer }) {
  return (
    <div className="page-layout">
      <header>{header}</header>

      <div className="page-body">
        <aside>{sidebar}</aside>
        <main>{content}</main>
      </div>

      <footer>{footer}</footer>
    </div>
  );
}

function App() {
  return (
    <PageLayout
      header={<h1>My Application</h1>}
      sidebar={<nav>Navigation</nav>}
      content={<p>Main application content.</p>}
      footer={<p>Copyright 2026</p>}
    />
  );
}
```

Each prop represents a separate content area.

This pattern is useful for:

* Page layouts.
* Dashboard structures.
* Modal windows.
* Dialogs.
* Reusable templates.
* Complex UI containers.

The component defines the structure, while the parent supplies the content for each slot.

# 🗁 Specialized Components

A reusable component can be composed with specialized components that provide predefined behavior or appearance.

For example, a generic card can be used to create profile, product, and notification cards.

```jsx
function Card({ title, children }) {
  return (
    <article className="card">
      <h2>{title}</h2>
      {children}
    </article>
  );
}

function ProfileCard() {
  return (
    <Card title="User Profile">
      <p>Name: John Doe</p>
      <p>Role: Developer</p>
    </Card>
  );
}

function ProductCard() {
  return (
    <Card title="Product">
      <p>Name: Laptop</p>
      <p>Price: $1200</p>
    </Card>
  );
}
```

The specialized components reuse the generic card structure while providing their own content.

This approach avoids duplicating common markup.

# 🗁 Compound Components

Compound components are a composition pattern in which multiple related components work together to create one logical UI component.

A parent component provides the overall structure, while its child components represent individual parts.

For example:

```jsx
function Card({ children }) {
  return <article className="card">{children}</article>;
}

function CardHeader({ children }) {
  return <header className="card-header">{children}</header>;
}

function CardBody({ children }) {
  return <div className="card-body">{children}</div>;
}

function CardFooter({ children }) {
  return <footer className="card-footer">{children}</footer>;
}

function App() {
  return (
    <Card>
      <CardHeader>
        <h2>Account Details</h2>
      </CardHeader>

      <CardBody>
        <p>Manage your account information.</p>
      </CardBody>

      <CardFooter>
        <button>Update Profile</button>
      </CardFooter>
    </Card>
  );
}
```

The resulting component structure is:

```text
Card
├── CardHeader
├── CardBody
└── CardFooter
```

Each child component has a clear responsibility, but together they form a single logical component.

Compound components are especially useful for:

* Tabs.
* Accordions.
* Menus.
* Dropdowns.
* Dialogs.
* Complex form controls.

More advanced compound components may share state through Context. That implementation detail is covered in the Context section.

# 🗁 Data-Driven Composition

Components can be composed dynamically from data.

Instead of manually writing the same component multiple times, a parent can map over an array and render a component for each item.

```jsx
function ProductCard({ product }) {
  return (
    <article className="product-card">
      <h2>{product.name}</h2>
      <p>${product.price}</p>
    </article>
  );
}

function ProductList() {
  const products = [
    { id: 1, name: "Laptop", price: 1200 },
    { id: 2, name: "Keyboard", price: 80 },
    { id: 3, name: "Mouse", price: 40 }
  ];

  return (
    <section>
      {products.map((product) => (
        <ProductCard
          key={product.id}
          product={product}
        />
      ))}
    </section>
  );
}
```

The `ProductList` component composes multiple `ProductCard` instances from the supplied data.

This is particularly useful for:

* Product catalogs.
* Navigation menus.
* User lists.
* Notifications.
* Tables.
* Search results.

# 🗁 Conditional Composition

A parent component can decide which components should appear based on application conditions.

```jsx
function UserDashboard({ isLoggedIn, isAdmin }) {
  if (!isLoggedIn) {
    return <LoginPage />;
  }

  return (
    <main>
      <Header />
      <UserProfile />

      {isAdmin && <AdminPanel />}

      <Footer />
    </main>
  );
}
```

Here:

* Logged-out users see the login page.
* Logged-in users see the dashboard.
* Administrators also see the administration panel.

Conditional composition allows interfaces to adapt to different application states and user roles.

# 🗁 Layout Composition

Layout components define the overall arrangement of other components.

They are useful when multiple pages share a common structure.

```jsx
function DashboardLayout({ children }) {
  return (
    <div className="dashboard-layout">
      <Header />

      <div className="dashboard-container">
        <Sidebar />

        <main className="dashboard-content">
          {children}
        </main>
      </div>

      <Footer />
    </div>
  );
}

function DashboardPage() {
  return (
    <DashboardLayout>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>
    </DashboardLayout>
  );
}

function SettingsPage() {
  return (
    <DashboardLayout>
      <h1>Settings</h1>
      <p>Manage your application preferences.</p>
    </DashboardLayout>
  );
}
```

Both pages reuse the same layout while providing different content.

This pattern is commonly used in:

* Admin dashboards.
* User portals.
* Documentation websites.
* E-commerce applications.
* Multi-page applications.

# 🗁 Composition and Inheritance

React encourages composition rather than inheritance for sharing and organizing component behavior.

Inheritance creates relationships in which one class derives behavior or properties from another class.

Composition builds larger structures by combining independent components.

**Inheritance-oriented design**

```text
BaseComponent
├── UserComponent
├── ProductComponent
└── AdminComponent
```

This approach can create tightly coupled hierarchies when used unnecessarily for UI reuse.

**Composition-oriented design**

```text
Page
├── Header
├── Sidebar
├── MainContent
│   ├── UserProfile
│   └── ActivityList
└── Footer
```

Each component can be developed and reused independently.

Composition generally provides greater flexibility for building React interfaces.

This does not mean JavaScript inheritance is forbidden. It means UI reuse in React is usually better expressed through component composition.

# 🗁 Composition Versus Configuration

There are two common ways to make components reusable.

**Configuration through props**

```jsx
function Button({ label, variant, disabled }) {
  return (
    <button
      className={`button ${variant}`}
      disabled={disabled}
    >
      {label}
    </button>
  );
}

function App() {
  return (
    <Button
      label="Save"
      variant="primary"
      disabled={false}
    />
  );
}
```

The component exposes configuration options through props.

**Composition through children**

```jsx
function Button({ children, variant = "primary" }) {
  return (
    <button className={`button ${variant}`}>
      {children}
    </button>
  );
}

function App() {
  return (
    <Button variant="primary">
      <span>Save</span>
      <strong>Changes</strong>
    </Button>
  );
}
```

The parent controls the internal content by composing elements inside the component.

Use configuration when a component needs a small, predictable set of options. Use composition when consumers need more control over the structure or content.

These techniques can also be combined.

# 🗁 Avoiding Over-Composition

Composition is powerful, but splitting every small piece of JSX into a separate component can make an application harder to understand.

For example, creating separate components for every static paragraph, span, or heading may introduce unnecessary complexity.

Consider a component's purpose before extracting it.

A separate component is often useful when:

* The UI is reused.
* The component has independent responsibilities.
* The markup is complex enough to deserve its own abstraction.
* It has meaningful inputs or behavior.
* It improves readability of the parent.
* It can be understood and tested independently.

Keep simple markup inside its parent when extracting it would add more complexity than value.

The goal is not to maximize the number of components. The goal is to create clear and maintainable boundaries.

# 🗁 Best Practices

* Build complex interfaces from smaller components.
* Give each component a clear responsibility.
* Prefer composition over inheritance for UI reuse.
* Use `children` when a component should accept flexible content.
* Use named content props when multiple distinct content areas are needed.
* Create specialized components from reusable building blocks.
* Use compound components for related UI structures.
* Use layout components for shared page structures.
* Use data-driven composition for repeated UI.
* Keep parent-child relationships understandable.
* Avoid deeply nested component trees without a clear reason.
* Avoid extracting trivial markup into unnecessary components.
* Combine composition and props when appropriate.

# 🗁 Practical Example: Complete Dashboard

The following example combines several composition techniques to create a simple dashboard.

```jsx
function Header() {
  return (
    <header>
      <h1>Admin Dashboard</h1>
    </header>
  );
}

function Sidebar() {
  return (
    <aside>
      <nav>
        <ul>
          <li>Overview</li>
          <li>Users</li>
          <li>Products</li>
          <li>Settings</li>
        </ul>
      </nav>
    </aside>
  );
}

function Card({ title, children }) {
  return (
    <article className="card">
      <h2>{title}</h2>
      {children}
    </article>
  );
}

function Statistics() {
  const stats = [
    { id: 1, title: "Users", value: 1200 },
    { id: 2, title: "Products", value: 350 },
    { id: 3, title: "Orders", value: 850 }
  ];

  return (
    <section className="statistics">
      {stats.map((stat) => (
        <Card key={stat.id} title={stat.title}>
          <strong>{stat.value}</strong>
        </Card>
      ))}
    </section>
  );
}

function MainContent() {
  return (
    <main>
      <h2>Overview</h2>

      <Statistics />

      <Card title="Recent Activity">
        <p>New user registered.</p>
        <p>New order received.</p>
      </Card>
    </main>
  );
}

function Footer() {
  return <footer>Admin Dashboard</footer>;
}

function Dashboard() {
  return (
    <div className="dashboard">
      <Header />

      <div className="dashboard-body">
        <Sidebar />
        <MainContent />
      </div>

      <Footer />
    </div>
  );
}

export default Dashboard;
```

This example demonstrates:

* Parent-child composition.
* Reusable card components.
* The `children` prop.
* Data-driven composition.
* Layout composition.
* Separation of responsibilities.

The `Dashboard` component does not need to know the internal implementation of every child component. It only needs to compose them into the overall structure.

# 🗁 Practice Exercises

* Create a `Dashboard` component composed of `Header`, `Sidebar`, `MainContent`, and `Footer`.
* Create a reusable `Card` component that accepts arbitrary children.
* Build a `ProfileCard` using a generic `Card` component.
* Create a `PageLayout` component with named slots for its header, sidebar, content, and footer.
* Build a compound `Card` using `Card.Header`, `Card.Body`, and `Card.Footer` as separate component parts.
* Create a product list by composing reusable product cards from an array.
* Create a dashboard layout shared by two different pages.
* Build a navigation component using data-driven composition.
* Refactor a large component into smaller components with clear responsibilities.
* Compare configuration through props with composition through `children`.
* Identify an example of over-composition and simplify its component structure.

# 🗁 Key Takeaways

* Component composition combines smaller components to build larger interfaces.
* It is a fundamental React design principle.
* The `children` prop provides flexible content composition.
* Named props can act as slots for distinct content areas.
* Compound components organize related UI parts.
* Data-driven composition generates repeated UI from collections.
* Layout components provide reusable page structures.
* React generally favors composition over inheritance for UI reuse.
* Props and composition work together to create configurable components.
* Good composition improves readability, flexibility, and maintainability without creating unnecessary abstractions.
