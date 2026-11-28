# Functional Components

Functional components are the standard way to define UI components in modern React applications. They are JavaScript functions that describe what should appear on the screen by returning React elements, usually written with JSX.

They provide a simple and composable way to organize an application into reusable pieces of UI.

# 🗁 What Are Functional Components?

A functional component is a JavaScript function that:

* Has a name beginning with an uppercase letter.
* Accepts a single `props` parameter when it needs input from its parent.
* Returns a React node describing the UI.
* Can be rendered inside other components using JSX.

Example:

```jsx
function Welcome() {
  return <h1>Welcome to React!</h1>;
}

export default Welcome;
```

To render the component:

```jsx
function App() {
  return (
    <main>
      <Welcome />
    </main>
  );
}
```

React calls `Welcome` when it needs to render that component and uses its returned JSX to determine the UI.

A functional component is not an HTML element. It is a JavaScript function that participates in React's rendering process.

# 🗁 Anatomy of a Functional Component

Consider the following example:

```jsx
function UserProfile() {
  const userName = "Muhammad";
  const role = "Software Engineer";

  return (
    <section>
      <h2>{userName}</h2>
      <p>{role}</p>
    </section>
  );
}
```

The component contains several parts:

* **Function declaration:** Defines the component using JavaScript.
* **Component name:** `UserProfile` identifies the component.
* **Component body:** Contains JavaScript expressions and statements.
* **Local variables:** Store values used to construct the UI.
* **Return statement:** Returns the React node.
* **JSX:** Describes the structure of the rendered interface.

A component can contain calculations, conditionals, helper functions, and other JavaScript logic before returning JSX.

# 🗁 Ways to Define Functional Components

React supports different JavaScript function syntaxes for defining components. These approaches are equivalent in their fundamental React behavior.

**Function declaration**

```jsx
function Greeting() {
  return <h1>Hello, World!</h1>;
}

export default Greeting;
```

This syntax is straightforward and commonly used.

**Function expression**

```jsx
const Greeting = function () {
  return <h1>Hello, World!</h1>;
};

export default Greeting;
```

Here, an anonymous function is assigned to a constant.

**Arrow function**

```jsx
const Greeting = () => {
  return <h1>Hello, World!</h1>;
};

export default Greeting;
```

Arrow functions provide a concise syntax.

**Implicit return**

When a component contains only a JSX return expression, an arrow function can use parentheses for an implicit return.

```jsx
const Greeting = () => (
  <h1>Hello, World!</h1>
);

export default Greeting;
```

All these approaches define valid functional components. Choose a consistent style across the project.

# 🗁 Component Naming Conventions

React distinguishes custom components from built-in HTML elements through capitalization.

Custom component names must begin with an uppercase letter.

```jsx
function Header() {
  return <header>Website Header</header>;
}

function App() {
  return (
    <main>
      <Header />
    </main>
  );
}
```

Lowercase JSX names are interpreted as built-in HTML elements.

```jsx
function App() {
  return (
    <main>
      <header>Website Header</header>
    </main>
  );
}
```

The following naming conventions are useful:

| Element | Convention | Example |
| --- | --- | --- |
| Component | PascalCase | `UserProfile` |
| Function | camelCase | `formatDate` |
| Variable | camelCase | `userName` |
| Constant | camelCase or UPPER_SNAKE_CASE, depending on meaning | `apiUrl` |
| CSS class | kebab-case | `user-profile` |

Prefer meaningful component names that describe their responsibility.

# 🗁 Rendering Functional Components

React components are rendered through JSX using their component names as custom elements.

```jsx
function Header() {
  return <h1>My Website</h1>;
}

function Footer() {
  return <footer>Copyright 2026</footer>;
}

function App() {
  return (
    <div>
      <Header />
      <main>
        <p>Welcome to my website.</p>
      </main>
      <Footer />
    </div>
  );
}
```

React builds a component tree from this structure:

```text
App
├── Header
└── Footer
```

The component tree represents the relationships between components in the rendered UI.

A component can be rendered multiple times:

```jsx
function Product() {
  return <article>Product information</article>;
}

function App() {
  return (
    <section>
      <Product />
      <Product />
      <Product />
    </section>
  );
}
```

Each JSX occurrence represents a separate position for the component in the UI.

# 🗁 Returning React Nodes

A functional component returns a React node. JSX is the most common way to describe that node, but components can return other supported React node types.

**Returning JSX**

```jsx
function Message() {
  return <p>Hello!</p>;
}
```

**Returning a fragment**

A fragment groups multiple elements without introducing an additional DOM element.

```jsx
function UserDetails() {
  return (
    <>
      <h2>John Doe</h2>
      <p>Software Developer</p>
    </>
  );
}
```

**Returning text**

```jsx
function Status() {
  return "Application is running";
}
```

**Returning `null`**

A component can return `null` when it should render nothing.

```jsx
function Notification() {
  const hasNotification = false;

  if (!hasNotification) {
    return null;
  }

  return <p>You have a new notification.</p>;
}
```

**Returning an array of nodes**

```jsx
function NavigationItems() {
  return [
    <li key="home">Home</li>,
    <li key="about">About</li>,
    <li key="contact">Contact</li>
  ];
}
```

When returning multiple sibling elements from an array, each element needs a stable key.

# 🗁 Using JavaScript Logic Inside Components

A functional component can execute ordinary JavaScript before returning JSX.

```jsx
function ProductSummary() {
  const productName = "Laptop";
  const price = 1200;
  const tax = 120;

  const totalPrice = price + tax;

  return (
    <article>
      <h2>{productName}</h2>
      <p>Price: ${price}</p>
      <p>Tax: ${tax}</p>
      <strong>Total: ${totalPrice}</strong>
    </article>
  );
}
```

JavaScript expressions can also be embedded directly inside JSX using curly braces.

```jsx
function Statistics() {
  const totalUsers = 1500;
  const activeUsers = 1200;

  return (
    <section>
      <p>Total users: {totalUsers}</p>
      <p>Active users: {activeUsers}</p>
      <p>
        Inactive users: {totalUsers - activeUsers}
      </p>
    </section>
  );
}
```

Use JavaScript before the return statement for multi-step calculations and logic. Use JSX expressions for straightforward values.

# 🗁 Conditional Rendering

Components can decide what to render based on conditions.

**Using `if` statements**

```jsx
function AccountStatus() {
  const isLoggedIn = true;

  if (isLoggedIn) {
    return <h2>Welcome back!</h2>;
  }

  return <h2>Please log in.</h2>;
}
```

**Using the ternary operator**

```jsx
function AccountStatus() {
  const isLoggedIn = true;

  return (
    <div>
      {isLoggedIn ? (
        <h2>Welcome back!</h2>
      ) : (
        <h2>Please log in.</h2>
      )}
    </div>
  );
}
```

**Using logical AND**

```jsx
function Notification() {
  const hasMessage = true;

  return (
    <div>
      {hasMessage && <p>You have a new message.</p>}
    </div>
  );
}
```

For complex conditional logic, prefer ordinary JavaScript statements before the return rather than deeply nested expressions inside JSX.

# 🗁 Component Purity

A pure component produces the same output when given the same inputs, provided its rendering context is unchanged.

A component should calculate its output without modifying external variables or causing unrelated side effects during rendering.

**Pure component**

```jsx
function Price({ amount, tax }) {
  const total = amount + tax;

  return <p>Total: ${total}</p>;
}
```

The result depends on its inputs and does not modify external data.

**Impure component**

```jsx
let counter = 0;

function CounterDisplay() {
  counter++;

  return <p>Counter: {counter}</p>;
}
```

This component modifies an external variable during rendering. Repeated renders can produce unexpected results.

React expects rendering logic to be pure because it may render components more than once, restart rendering, or perform rendering work that does not ultimately get committed to the screen.

Keep rendering predictable:

* Do not modify external variables during rendering.
* Do not directly modify props.
* Avoid changing global state during rendering.
* Do not perform network requests during rendering.
* Keep calculations deterministic.
* Handle side effects through appropriate React mechanisms.

# 🗁 Component Identity and Definition Location

React identifies components by their type and their position in the component tree. Component identity matters because it influences whether React can preserve existing component state and DOM-related information between renders.

A common mistake is defining a component inside another component.

**Avoid nested component definitions**

```jsx
function App() {
  function UserCard() {
    return <article>User information</article>;
  }

  return (
    <main>
      <UserCard />
    </main>
  );
}
```

Every time `App` executes, a new `UserCard` function is created. Its component type is therefore different from the previous render's nested function.

This can cause React to treat it as a different component and reset its state or recreate its subtree.

**Prefer defining components outside**

```jsx
function UserCard() {
  return <article>User information</article>;
}

function App() {
  return (
    <main>
      <UserCard />
    </main>
  );
}
```

Now `UserCard` has a stable component type between renders.

If a component needs values from its parent, pass those values through props or use an appropriate shared data mechanism instead of defining the component inside the parent.

# 🗁 Extracting Logic Into Helper Functions

Functional components can use ordinary JavaScript helper functions to keep rendering logic readable.

```jsx
function formatCurrency(amount) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD"
  }).format(amount);
}

function ProductPrice() {
  const price = 1250;

  return (
    <article>
      <h2>Product</h2>
      <p>{formatCurrency(price)}</p>
    </article>
  );
}
```

A helper function is not automatically a React component.

Compare:

```jsx
function formatName(name) {
  return name.trim().toUpperCase();
}

function UserProfile() {
  const name = formatName(" John Doe ");

  return <h2>{name}</h2>;
}
```

`formatName()` is a regular JavaScript function called directly. It does not represent a separate UI component.

Use a React component when a piece of UI deserves its own component identity, composition, or reusable rendering responsibility. Use a helper function for calculations, formatting, and other non-UI logic.

# 🗁 Component Organization

As an application grows, components should be organized into logical files and folders.

A simple project structure might look like this:

```text
src/
├── components/
│   ├── Header.jsx
│   ├── Footer.jsx
│   └── UserCard.jsx
│
├── pages/
│   └── HomePage.jsx
│
├── utils/
│   └── formatCurrency.js
│
├── App.jsx
└── main.jsx
```

A component can be exported as a default export:

```jsx
function Header() {
  return <header>My Website</header>;
}

export default Header;
```

Or as a named export:

```jsx
export function Header() {
  return <header>My Website</header>;
}
```

Import them accordingly:

```jsx
import Header from "./components/Header";
```

For a named export:

```jsx
import { Header } from "./components/Header";
```

Choose the export style that fits the project's conventions and maintain consistency.

# 🗁 Functional Components and Rendering

Understanding the basic rendering process helps explain how functional components work.

At a high level:

* React encounters a component in the component tree.
* React executes the component function to calculate its returned React node.
* React compares the resulting UI description with the previous one.
* React determines what changes are necessary.
* React commits the required updates to the host environment, such as the browser DOM.

For example:

```jsx
function App() {
  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>
    </main>
  );
}
```

The function describes the desired UI. React manages the rendering and DOM updates.

A component function should not manually create or update DOM elements. React handles those operations through its rendering system.

# 🗁 Functional Components and Lifecycle Concepts

Functional components do not use class-based lifecycle methods such as:

* `componentDidMount`
* `componentDidUpdate`
* `componentWillUnmount`

Instead, function components participate in React's rendering model and use Hooks when they need additional capabilities.

Hooks are covered separately in the Hooks section.

It is important to understand that a function component is not simply a function that runs once when the page loads. React may execute it multiple times as part of rendering.

The execution of a component function and the lifecycle of the component's rendered UI are related concepts, but they are not identical.

# 🗁 Best Practices

* Use PascalCase for component names.
* Keep each component focused on a clear responsibility.
* Prefer small, readable component functions.
* Keep component definitions outside other components.
* Use meaningful names that communicate purpose.
* Keep rendering logic pure.
* Avoid unnecessary calculations and deeply nested conditions in JSX.
* Extract repeated UI into reusable components.
* Extract non-UI calculations into helper functions.
* Use fragments when multiple elements are needed without an extra DOM wrapper.
* Keep component files and folders organized.
* Follow consistent export and import conventions.
* Avoid manually manipulating the DOM when React can manage the UI.

# 🗁 Common Mistakes

**Using lowercase component names**

```jsx
function userCard() {
  return <article>User information</article>;
}

function App() {
  return <userCard />;
}
```

JSX interprets `userCard` as an HTML-like tag rather than the custom component.

Correct:

```jsx
function UserCard() {
  return <article>User information</article>;
}

function App() {
  return <UserCard />;
}
```

**Forgetting to return JSX**

```jsx
function Greeting() {
  <h1>Hello!</h1>;
}
```

The function returns `undefined` because it has no return statement.

Correct:

```jsx
function Greeting() {
  return <h1>Hello!</h1>;
}
```

**Returning multiple adjacent elements without a wrapper**

```jsx
function Profile() {
  return (
    <h2>John Doe</h2>
    <p>Developer</p>
  );
}
```

JSX requires one enclosing element or fragment.

Correct:

```jsx
function Profile() {
  return (
    <>
      <h2>John Doe</h2>
      <p>Developer</p>
    </>
  );
}
```

**Calling a component like an ordinary function**

```jsx
function Greeting() {
  return <h1>Hello!</h1>;
}

function App() {
  return Greeting();
}
```

Although JavaScript permits this function call, it bypasses React's normal component invocation and component identity model.

Correct:

```jsx
function App() {
  return <Greeting />;
}
```

**Defining components inside components**

Avoid creating component definitions inside another component's function body. This can cause component identity problems and unnecessary subtree recreation.

**Performing side effects during rendering**

Do not make network requests, modify global variables, or manually manipulate the DOM as a side effect of executing the component function.

# 🗁 Practical Example: User Profile

```jsx
function UserProfile() {
  const user = {
    name: "John Doe",
    role: "Frontend Developer",
    location: "Dhaka, Bangladesh",
    isActive: true
  };

  return (
    <article className="user-profile">
      <h2>{user.name}</h2>
      <p>{user.role}</p>
      <p>{user.location}</p>

      <span>
        {user.isActive ? "Active" : "Inactive"}
      </span>
    </article>
  );
}

export default UserProfile;
```

This example demonstrates:

* Defining a functional component.
* Declaring local variables.
* Working with JavaScript objects.
* Embedding JavaScript expressions in JSX.
* Rendering conditional content.
* Exporting a component.

# 🗁 Practical Example: Product List

```jsx
const products = [
  {
    id: 1,
    name: "Laptop",
    price: 1200
  },
  {
    id: 2,
    name: "Keyboard",
    price: 80
  },
  {
    id: 3,
    name: "Mouse",
    price: 40
  }
];

function ProductList() {
  return (
    <section>
      <h2>Products</h2>

      {products.map((product) => (
        <article key={product.id}>
          <h3>{product.name}</h3>
          <p>Price: ${product.price}</p>
        </article>
      ))}
    </section>
  );
}

export default ProductList;
```

This example demonstrates how a functional component can transform data into UI using JavaScript expressions.

The `key` attribute helps React identify list items consistently when the list changes.

# 🗁 Practice Exercises

* Create a `Welcome` component that displays a heading and paragraph.
* Create a `ProfileCard` component that displays a person's name, occupation, and location.
* Define the same simple component using a function declaration, function expression, and arrow function.
* Create a `ProductCard` component that calculates and displays a product's final price after tax.
* Create a `Notification` component that conditionally displays a message or returns `null`.
* Create a `Dashboard` component that renders separate `Header`, `Sidebar`, `MainContent`, and `Footer` components.
* Extract a currency-formatting operation into a helper function and use it inside a component.
* Refactor a component containing repeated JSX into smaller, reusable components.
* Identify why defining a component inside another component can cause rendering problems.

# 🗁 Key Takeaways

* Functional components are JavaScript functions that return React nodes.
* They are the standard component model in modern React.
* Component names must begin with uppercase letters.
* Components are rendered through JSX using `<ComponentName />`.
* Components can contain ordinary JavaScript logic.
* JSX supports expressions, conditional rendering, and fragments.
* Rendering should remain pure and predictable.
* Component definitions should generally remain outside other component functions.
* React manages component rendering and DOM updates.
* Hooks provide additional capabilities to functional components and are covered in the upcoming sections.
