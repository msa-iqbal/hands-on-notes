# React Components

Components are the fundamental building blocks of React applications.

A React component is a reusable, independent piece of UI that describes what should appear on the screen.

Instead of building an entire application inside one large component, React allows developers to divide the interface into smaller, manageable pieces.

For example, a dashboard might contain:

* Header
* Sidebar
* Navigation
* User profile
* Statistics cards
* Data table
* Footer

Each part can be developed as a separate component and combined to build the complete interface.

```jsx
function App() {
  return (
    <div>
      <Header />
      <Sidebar />
      <Dashboard />
      <Footer />
    </div>
  );
}
```

This component-based approach makes applications easier to develop, maintain, test, and scale.

# 🗁 What Is a React Component?

A React component is typically a JavaScript function that returns a React element describing a part of the user interface.

```jsx
function Welcome() {
  return <h1>Welcome to React!</h1>;
}

export default Welcome;
```

The component can then be imported and rendered inside another component.

```jsx
import Welcome from "./Welcome";

function App() {
  return (
    <main>
      <Welcome />
    </main>
  );
}

export default App;
```

Here:

* `Welcome` is a React component.
* `<Welcome />` is JSX syntax used to render that component.
* `App` is another component that uses `Welcome`.

# 🗁 Why Use Components?

Components provide several architectural and development benefits.

**Reusability**

A component can be used in multiple places.

```jsx
function Button() {
  return <button>Click Me</button>;
}

function App() {
  return (
    <div>
      <Button />
      <Button />
      <Button />
    </div>
  );
}
```

**Maintainability**

Breaking a large interface into smaller components makes individual parts easier to understand and modify.

**Separation of concerns**

Different components can represent different responsibilities within the interface.

**Testability**

Individual components can be tested independently.

**Scalability**

A component-based architecture allows applications to grow without placing the entire UI inside one enormous component.

**Consistency**

Reusable components help maintain consistent UI behavior and appearance across an application.

# 🗁 Creating a Component

A simple React component can be created using a JavaScript function.

```jsx
function Header() {
  return (
    <header>
      <h1>My Application</h1>
    </header>
  );
}

export default Header;
```

A component generally follows these conventions:

* Component names start with an uppercase letter.
* Components return React-compatible renderable content.
* Components should have a clear responsibility.
* Components can be exported and imported into other files.
* Components can be composed together to build larger interfaces.

# 🗁 Function Components

Function components are the standard way to create React components.

```jsx
function Greeting() {
  return <h1>Hello, World!</h1>;
}
```

They are ordinary JavaScript functions with React rendering behavior.

Function components can also use:

* Props to receive input.
* Hooks to manage state and other React features.
* JavaScript logic to prepare rendering data.
* Other components to construct complex interfaces.

Example:

```jsx
function UserProfile() {
  const name = "Muhammad";
  const role = "Software Engineer";

  return (
    <section>
      <h2>{name}</h2>
      <p>{role}</p>
    </section>
  );
}
```

# 🗁 Using Components

A component can be rendered inside another component using JSX.

```jsx
function Header() {
  return <h1>Application Header</h1>;
}

function Content() {
  return <p>Application content goes here.</p>;
}

function Footer() {
  return <footer>Copyright 2026</footer>;
}

function App() {
  return (
    <>
      <Header />
      <Content />
      <Footer />
    </>
  );
}

export default App;
```

React builds the resulting interface by rendering the components within `App`.

# 🗁 Component File Structure

In real applications, components are commonly organized into separate files.

Example project structure:

```text
src/
├── components/
│   ├── Header.jsx
│   ├── Sidebar.jsx
│   ├── Footer.jsx
│   └── Button.jsx
│
├── pages/
│   └── Home.jsx
│
├── App.jsx
└── main.jsx
```

**Header.jsx**

```jsx
function Header() {
  return (
    <header>
      <h1>My Application</h1>
    </header>
  );
}

export default Header;
```

**Footer.jsx**

```jsx
function Footer() {
  return (
    <footer>
      <p>All rights reserved.</p>
    </footer>
  );
}

export default Footer;
```

**App.jsx**

```jsx
import Header from "./components/Header";
import Footer from "./components/Footer";

function App() {
  return (
    <div>
      <Header />

      <main>
        <h2>Home Page</h2>
      </main>

      <Footer />
    </div>
  );
}

export default App;
```

Separating components into files improves organization and makes the project easier to navigate.

# 🗁 Exporting and Importing Components

React components can be exported and imported using JavaScript module syntax.

**Default export**

A file can have one default export.

```jsx
function Header() {
  return <h1>Header</h1>;
}

export default Header;
```

Import it without curly braces:

```jsx
import Header from "./Header";
```

**Named export**

A file can have multiple named exports.

```jsx
export function Header() {
  return <h1>Header</h1>;
}

export function Footer() {
  return <footer>Footer</footer>;
}
```

Import named exports using curly braces:

```jsx
import { Header, Footer } from "./Layout";
```

You can also combine default and named exports in one module.

```jsx
export function Footer() {
  return <footer>Footer</footer>;
}

function Header() {
  return <h1>Header</h1>;
}

export default Header;
```

Import them:

```jsx
import Header, { Footer } from "./Layout";
```

Choose a consistent export convention throughout the project.

# 🗁 Component Composition

Component composition means building larger components by combining smaller components.

Consider an application layout:

```jsx
function Header() {
  return <header>Header</header>;
}

function Navigation() {
  return <nav>Navigation</nav>;
}

function MainContent() {
  return <main>Main Content</main>;
}

function Footer() {
  return <footer>Footer</footer>;
}

function App() {
  return (
    <div>
      <Header />
      <Navigation />
      <MainContent />
      <Footer />
    </div>
  );
}
```

Each component has a specific responsibility, while `App` combines them into a complete interface.

This approach is preferable to placing every UI element inside one large component.

# 🗁 Component Tree

React applications form a hierarchical structure called a component tree.

Consider this example:

```jsx
function Header() {
  return <header>Header</header>;
}

function Sidebar() {
  return <aside>Sidebar</aside>;
}

function DashboardContent() {
  return <main>Dashboard Content</main>;
}

function Dashboard() {
  return (
    <div>
      <Sidebar />
      <DashboardContent />
    </div>
  );
}

function App() {
  return (
    <div>
      <Header />
      <Dashboard />
    </div>
  );
}
```

The component hierarchy looks like this:

```text
App
├── Header
└── Dashboard
    ├── Sidebar
    └── DashboardContent
```

Understanding component trees is important because React uses this hierarchy when rendering and updating interfaces.

# 🗁 Component Responsibilities

A good component should have a clear and understandable responsibility.

For example, an application might have:

| Component | Responsibility |
| --- | --- |
| `Header` | Display application branding and header content |
| `Sidebar` | Display application navigation |
| `UserProfile` | Display user information |
| `ProductList` | Display a collection of products |
| `ProductCard` | Display one product |
| `Footer` | Display footer information |

Avoid creating components that handle too many unrelated responsibilities.

For example, a single component that manages navigation, user authentication, product fetching, form validation, and page layout becomes difficult to maintain.

Instead, separate responsibilities into appropriate components and supporting modules.

# 🗁 Component Rules and Best Practices

**Use PascalCase**

Component names should begin with an uppercase letter.

```jsx
function UserProfile() {
  return <h1>User Profile</h1>;
}
```

**Keep components focused**

Each component should have a clear purpose.

**Prefer composition**

Build complex interfaces by combining smaller components.

**Avoid unnecessary components**

Not every HTML element needs to become a separate component. Extract components when doing so improves reuse, clarity, or separation of concerns.

**Keep components pure where possible**

Given the same inputs, a component should produce the same rendered output. Avoid modifying external variables or performing side effects during rendering.

**Keep rendering logic simple**

Move complex calculations and application logic into appropriate functions or modules.

**Use meaningful filenames**

Examples:

```text
Header.jsx
UserProfile.jsx
ProductCard.jsx
DashboardLayout.jsx
```

**Organize by responsibility**

Group related components together as the application grows.

**Use consistent exports**

Choose default exports, named exports, or a clear combination and apply the convention consistently.

# 🗁 Common Component Mistakes

**Using lowercase component names**

Incorrect:

```jsx
function header() {
  return <h1>Header</h1>;
}

function App() {
  return <header />;
}
```

Correct:

```jsx
function Header() {
  return <h1>Header</h1>;
}

function App() {
  return <Header />;
}
```

**Calling a component as a regular function**

Incorrect:

```jsx
function Header() {
  return <h1>Header</h1>;
}

function App() {
  return Header();
}
```

Correct:

```jsx
function App() {
  return <Header />;
}
```

React should manage component rendering through JSX or other React rendering APIs rather than treating components as ordinary helper functions.

**Defining components inside other components**

Avoid defining component functions inside another component's render function.

```jsx
function App() {
  function Header() {
    return <h1>Header</h1>;
  }

  return <Header />;
}
```

Defining a component this way creates a new component type during each render and can cause its state to be reset.

Prefer defining components at module scope:

```jsx
function Header() {
  return <h1>Header</h1>;
}

function App() {
  return <Header />;
}
```

**Creating overly large components**

Avoid putting an entire application inside a single component.

Instead, divide the interface into logical sections.

**Duplicating UI unnecessarily**

If the same UI structure appears repeatedly, consider extracting it into a reusable component.

# 🗁 Practical Example

Let's build a simple dashboard using multiple components.

**Header.jsx**

```jsx
function Header() {
  return (
    <header>
      <h1>Developer Dashboard</h1>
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
          <li>Dashboard</li>
          <li>Projects</li>
          <li>Settings</li>
        </ul>
      </nav>
    </aside>
  );
}

export default Sidebar;
```

**DashboardContent.jsx**

```jsx
function DashboardContent() {
  return (
    <main>
      <h2>Welcome Back!</h2>
      <p>Here is your dashboard overview.</p>
    </main>
  );
}

export default DashboardContent;
```

**Footer.jsx**

```jsx
function Footer() {
  return (
    <footer>
      <p>Developer Dashboard © 2026</p>
    </footer>
  );
}

export default Footer;
```

**App.jsx**

```jsx
import Header from "./components/Header";
import Sidebar from "./components/Sidebar";
import DashboardContent from "./components/DashboardContent";
import Footer from "./components/Footer";

function App() {
  return (
    <div className="app">
      <Header />

      <div className="layout">
        <Sidebar />
        <DashboardContent />
      </div>

      <Footer />
    </div>
  );
}

export default App;
```

The resulting component hierarchy:

```text
App
├── Header
├── Layout
│   ├── Sidebar
│   └── DashboardContent
└── Footer
```

This structure separates the interface into independent components and makes future modifications easier.

# 🗁 Practice Exercises

**Beginner**

* Create a `Header` component.
* Create a `Footer` component.
* Create a `Navbar` component.
* Import and render all three inside `App`.
* Create separate files for each component.

**Intermediate**

* Build a profile page using multiple components.
* Create a dashboard with a header, sidebar, content area, and footer.
* Create a reusable `Button` component.
* Practice default and named exports.
* Build a component tree for a simple e-commerce interface.

**Advanced**

* Design a component hierarchy for an admin dashboard.
* Separate layout components from feature components.
* Identify responsibilities that should belong to independent components.
* Refactor a large component into smaller, focused components.
* Organize components into a scalable directory structure.

# 🗁 Further Reading

* [React: Your First Component](https://react.dev/learn/your-first-component)
* [React: Importing and Exporting Components](https://react.dev/learn/importing-and-exporting-components)
* [React: Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
* [React: Thinking in React](https://react.dev/learn/thinking-in-react)
* [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
