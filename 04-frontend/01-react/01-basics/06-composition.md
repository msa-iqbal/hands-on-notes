# React Component Composition

Component composition is the practice of building complex user interfaces by combining smaller, independent React components.

Instead of creating one large component that handles everything, developers divide the interface into smaller pieces and assemble them into a complete application.

For example, an e-commerce application might contain:

* Header
* Navigation
* Product listing
* Product cards
* Shopping cart
* Footer

Each component handles a specific part of the interface.

```jsx
function App() {
  return (
    <>
      <Header />
      <Navigation />
      <ProductList />
      <Footer />
    </>
  );
}
```

This approach is fundamental to building maintainable and scalable React applications.

# 🗁 What Is Component Composition?

Component composition means combining multiple components to create larger UI structures.

A component can:

* Render other components.
* Receive components or JSX through props.
* Wrap other components.
* Organize components into layouts.
* Combine reusable UI elements.

Consider this example:

```jsx
function Header() {
  return <header>Application Header</header>;
}

function Sidebar() {
  return <aside>Sidebar Navigation</aside>;
}

function MainContent() {
  return <main>Main Content</main>;
}

function Footer() {
  return <footer>Application Footer</footer>;
}

function App() {
  return (
    <div className="app">
      <Header />

      <div className="layout">
        <Sidebar />
        <MainContent />
      </div>

      <Footer />
    </div>
  );
}
```

The `App` component composes smaller components into a complete application layout.

# 🗁 Why Component Composition?

Component composition provides several benefits.

**Reusability**

Components can be combined in different ways and reused across multiple pages.

**Separation of concerns**

Each component can focus on a specific UI responsibility.

**Maintainability**

Smaller components are easier to understand, debug, and modify.

**Flexibility**

Parent components can control how child components are arranged and what content they display.

**Scalability**

New features can be added by composing existing components or introducing new ones.

**Consistency**

Shared components help maintain consistent UI patterns across an application.

# 🗁 Parent and Child Composition

In React, components can be nested inside other components.

The component that renders another component is commonly called its parent, while the rendered component is its child.

```jsx
function UserProfile() {
  return <h2>User Profile</h2>;
}

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <UserProfile />
    </div>
  );
}

function App() {
  return <Dashboard />;
}
```

Component hierarchy:

```text
App
└── Dashboard
    └── UserProfile
```

This hierarchy describes how the components are composed.

# 🗁 Composition Using Children

The `children` prop is one of the most important composition techniques in React.

It allows a component to receive arbitrary JSX content between its opening and closing tags.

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
      <h2>React Development</h2>
      <p>Learn reusable component patterns.</p>
      <button>Explore</button>
    </Card>
  );
}
```

The `Card` component does not need to know what content it will contain.

It only defines the outer structure and renders whatever its parent provides.

This makes it highly reusable.

Another example:

```jsx
function PageLayout({ children }) {
  return (
    <div className="page-layout">
      <header>Application Header</header>

      <main>{children}</main>

      <footer>Application Footer</footer>
    </div>
  );
}

function HomePage() {
  return (
    <PageLayout>
      <h1>Welcome Home</h1>
      <p>This is the home page.</p>
    </PageLayout>
  );
}
```

The layout controls the shared page structure, while the parent provides page-specific content.

# 🗁 Multiple Composition Slots

A component can accept multiple JSX props, allowing different sections of its UI to be customized independently.

These are often called composition slots.

```jsx
function DashboardLayout({
  header,
  sidebar,
  content,
  footer,
}) {
  return (
    <div className="dashboard">
      <header>{header}</header>

      <div className="dashboard-body">
        <aside>{sidebar}</aside>
        <main>{content}</main>
      </div>

      <footer>{footer}</footer>
    </div>
  );
}
```

Using the component:

```jsx
function App() {
  return (
    <DashboardLayout
      header={<h1>Admin Dashboard</h1>}
      sidebar={<nav>Dashboard | Users | Settings</nav>}
      content={<p>Welcome to the admin panel.</p>}
      footer={<p>Copyright 2026</p>}
    />
  );
}
```

Each prop provides content for a different part of the layout.

This approach is useful when a component has multiple independently customizable regions.

# 🗁 Specialized Components

A specialized component is designed for a particular purpose while still following reusable composition principles.

For example, a generic card can be used to build a product card.

```jsx
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

function ProductCard() {
  return (
    <Card>
      <h2>Laptop</h2>
      <p>High-performance laptop.</p>
      <strong>$1200</strong>
    </Card>
  );
}
```

Here:

* `Card` provides a reusable container.
* `ProductCard` defines product-specific content.
* `ProductCard` composes the generic `Card` component.

This separates general presentation from specialized UI behavior.

# 🗁 Layout Components

Layout components define the overall structure of an interface.

They commonly contain shared regions such as headers, navigation, sidebars, and content areas.

Example:

```jsx
function MainLayout({ children }) {
  return (
    <div className="main-layout">
      <Header />

      <div className="main-layout-body">
        <Sidebar />

        <main className="main-content">
          {children}
        </main>
      </div>

      <Footer />
    </div>
  );
}
```

A page can reuse the layout:

```jsx
function HomePage() {
  return (
    <MainLayout>
      <h1>Home Page</h1>
      <p>Welcome to the application.</p>
    </MainLayout>
  );
}

function SettingsPage() {
  return (
    <MainLayout>
      <h1>Settings</h1>
      <p>Manage your application preferences.</p>
    </MainLayout>
  );
}
```

Both pages share the same layout while providing different content.

# 🗁 Compound Components

Compound components are a composition pattern in which several related components work together as one logical UI unit.

For example, a card might contain:

* Card header
* Card title
* Card content
* Card footer

Example:

```jsx
function Card({ children }) {
  return <article className="card">{children}</article>;
}

function CardHeader({ children }) {
  return <header className="card-header">{children}</header>;
}

function CardContent({ children }) {
  return <div className="card-content">{children}</div>;
}

function CardFooter({ children }) {
  return <footer className="card-footer">{children}</footer>;
}

function App() {
  return (
    <Card>
      <CardHeader>
        <h2>User Profile</h2>
      </CardHeader>

      <CardContent>
        <p>Name: Muhammad</p>
        <p>Role: Software Engineer</p>
      </CardContent>

      <CardFooter>
        <button>Edit Profile</button>
      </CardFooter>
    </Card>
  );
}
```

Each component has a specific responsibility, but together they form one cohesive card interface.

More advanced compound components can share internal state through React Context.

# 🗁 Composition vs Inheritance

React generally favors composition over inheritance for sharing and organizing UI behavior.

| Feature | Composition | Inheritance |
| --- | --- | --- |
| Approach | Combine smaller components | Extend a parent class |
| Reusability | Reuse and arrange components | Reuse inherited behavior |
| Flexibility | Highly flexible | More tightly coupled |
| React usage | Recommended approach | Rarely needed for UI composition |
| Structure | Components contain other components | Classes extend other classes |

Composition example:

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

function ProfileCard() {
  return (
    <Card>
      <h2>Muhammad</h2>
      <p>Software Engineer</p>
    </Card>
  );
}
```

React class inheritance is not the usual way to reuse UI functionality.

Instead, developers typically use component composition, custom Hooks, and shared utility functions.

# 🗁 Data-Driven Composition

Composition can also be combined with data-driven rendering.

Instead of manually writing repeated components, an array of data can determine which elements are rendered.

```jsx
function ProductCard({ product }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>${product.price}</p>
    </article>
  );
}

function ProductList() {
  const products = [
    { id: 1, name: "Laptop", price: 1200 },
    { id: 2, name: "Keyboard", price: 80 },
    { id: 3, name: "Monitor", price: 350 },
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

The `ProductList` component composes multiple instances of `ProductCard`.

This pattern is useful for product catalogs, user directories, dashboards, and other data-driven interfaces.

# 🗁 Conditional Composition

Components can also be composed conditionally.

This allows an application to render different UI structures depending on application data or user permissions.

```jsx
function AdminPanel() {
  return <h2>Admin Panel</h2>;
}

function UserPanel() {
  return <h2>User Panel</h2>;
}

function Dashboard({ role }) {
  return (
    <main>
      <h1>Dashboard</h1>

      {role === "admin" ? (
        <AdminPanel />
      ) : (
        <UserPanel />
      )}
    </main>
  );
}

function App() {
  return <Dashboard role="admin" />;
}
```

The `Dashboard` component chooses which child component to compose into the interface.

# 🗁 Component Composition and Reusability

Composition helps separate generic UI structures from application-specific content.

Consider a reusable modal container:

```jsx
function Modal({ title, children, footer }) {
  return (
    <div className="modal">
      <header className="modal-header">
        <h2>{title}</h2>
      </header>

      <div className="modal-body">
        {children}
      </div>

      <footer className="modal-footer">
        {footer}
      </footer>
    </div>
  );
}
```

The same component can support different use cases.

Confirmation dialog:

```jsx
function DeleteConfirmation() {
  return (
    <Modal
      title="Delete Account"
      footer={
        <>
          <button>Cancel</button>
          <button>Delete</button>
        </>
      }
    >
      <p>Are you sure you want to delete this account?</p>
    </Modal>
  );
}
```

Information dialog:

```jsx
function InformationDialog() {
  return (
    <Modal
      title="Application Information"
      footer={<button>Close</button>}
    >
      <p>This application helps manage projects.</p>
    </Modal>
  );
}
```

The modal structure remains consistent while its content changes.

# 🗁 Composition Best Practices

* Build complex interfaces from small, focused components.
* Prefer composition over inheritance for UI reuse.
* Use `children` for flexible nested content.
* Use named JSX props when a component has multiple independent content regions.
* Keep generic components separate from application-specific components.
* Use layout components for shared page structures.
* Avoid excessive nesting when it makes the component tree difficult to understand.
* Avoid creating unnecessary abstractions for one-time UI elements.
* Keep data ownership and component responsibilities clear.
* Use stable keys when composing lists of components.
* Prefer explicit component APIs over passing large collections of unrelated props.
* Extract shared behavior into Hooks or utilities when component composition alone is insufficient.

# 🗁 Common Composition Mistakes

**Creating components that are too large**

Avoid putting an entire page into one component.

Instead, divide the interface into logical sections.

**Overusing wrapper components**

Avoid introducing multiple layers of components that do not provide meaningful structure or behavior.

**Using props for every nested content element**

When a component needs flexible nested content, consider using `children` instead of creating many individual props.

**Duplicating the same layout**

Extract shared layouts into reusable components.

**Mixing unrelated responsibilities**

A component should not become responsible for unrelated application features simply because it is convenient to place them together.

**Overengineering compound components**

Use compound components when their shared structure and behavior provide real value, not merely to create more files.

# 🗁 Practical Example: Composable Dashboard

The following example demonstrates how several composition techniques work together.

**Header.jsx**

```jsx
function Header() {
  return (
    <header>
      <h1>Admin Dashboard</h1>
    </header>
  );
}

export default Header;
```

**Sidebar.jsx**

```jsx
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

export default Sidebar;
```

**StatCard.jsx**

```jsx
function StatCard({ title, value }) {
  return (
    <article className="stat-card">
      <h3>{title}</h3>
      <p>{value}</p>
    </article>
  );
}

export default StatCard;
```

**DashboardContent.jsx**

```jsx
import StatCard from "./StatCard";

function DashboardContent() {
  const statistics = [
    { id: 1, title: "Users", value: 1200 },
    { id: 2, title: "Products", value: 350 },
    { id: 3, title: "Orders", value: 850 },
  ];

  return (
    <main>
      <h2>Overview</h2>

      <div className="statistics">
        {statistics.map((stat) => (
          <StatCard
            key={stat.id}
            title={stat.title}
            value={stat.value}
          />
        ))}
      </div>
    </main>
  );
}

export default DashboardContent;
```

**DashboardLayout.jsx**

```jsx
import Header from "./Header";
import Sidebar from "./Sidebar";

function DashboardLayout({ children }) {
  return (
    <div className="dashboard-layout">
      <Header />

      <div className="dashboard-body">
        <Sidebar />

        <section className="dashboard-content">
          {children}
        </section>
      </div>
    </div>
  );
}

export default DashboardLayout;
```

**App.jsx**

```jsx
import DashboardLayout from "./components/DashboardLayout";
import DashboardContent from "./components/DashboardContent";

function App() {
  return (
    <DashboardLayout>
      <DashboardContent />
    </DashboardLayout>
  );
}

export default App;
```

Component hierarchy:

```text
App
└── DashboardLayout
    ├── Header
    └── Dashboard Body
        ├── Sidebar
        └── Dashboard Content
            └── Statistics
                ├── StatCard
                ├── StatCard
                └── StatCard
```

This example demonstrates how reusable components, children, layout components, and data-driven rendering can work together to create a maintainable interface.

# 🗁 Practice Exercises

**Beginner**

* Create a `Card` component that accepts `children`.
* Create a `PageLayout` component with a header, content area, and footer.
* Compose a profile page using smaller components.
* Build a dashboard layout with a sidebar and main content.
* Reuse one component in multiple places.

**Intermediate**

* Create a modal component with title, body, and footer slots.
* Build a product listing using a reusable `ProductCard`.
* Create a compound card component with header, content, and footer.
* Create a layout that accepts different page content.
* Implement conditional composition for different user roles.

**Advanced**

* Design a composable admin dashboard architecture.
* Build a reusable modal system using composition.
* Create a compound component API for tabs or an accordion.
* Refactor a large page into smaller composable components.
* Design reusable layouts for multiple application pages.
* Evaluate when to use `children`, named JSX props, or specialized components.

# 🗁 Further Reading

* [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
* [React: Passing JSX as Children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
* [React: Thinking in React](https://react.dev/learn/thinking-in-react)
* [React: Your First Component](https://react.dev/learn/your-first-component)
* [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
