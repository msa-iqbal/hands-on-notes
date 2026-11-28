# React Architecture

React Architecture describes how React applications are structured, how components communicate, how state is managed, and how rendering responsibilities are organized.

Understanding React architecture helps developers build applications that are:

* Maintainable.
* Scalable.
* Reusable.
* Testable.
* Performant.
* Easier to debug.
* Easier to extend.

React provides a component-based programming model, but it does not prescribe one universal application architecture.

Developers must choose appropriate patterns for component organization, state management, data fetching, routing, and application structure.

This document explores React's internal architecture and practical application architecture.

# 🗁 What Is React Architecture?

React architecture can be understood through two perspectives.

**React's internal architecture**

Describes how React processes updates, renders components, reconciles changes, and commits updates to the interface.

Important concepts include:

* React elements.
* Components.
* Fibers.
* Reconciliation.
* Rendering.
* Commit phase.
* Scheduling.
* Hooks.

**Application architecture**

Describes how developers organize the codebase and application responsibilities.

Important concepts include:

* Component structure.
* Feature organization.
* State management.
* Data fetching.
* Routing.
* Services.
* Custom Hooks.
* Error handling.
* Reusable UI.

Both perspectives are important when developing production React applications.

# 🗁 React's Core Architecture

React applications are built around a component-based model.

A component describes a part of the user interface.

Components can contain other components, creating a tree-like structure.

Example:

```jsx
function App() {
  return (
    <Layout>
      <Header />

      <MainContent>
        <Sidebar />
        <Dashboard />
      </MainContent>

      <Footer />
    </Layout>
  );
}
```

Conceptual component tree:

```text
App
 |
 +-- Layout
      |
      +-- Header
      |
      +-- MainContent
      |     |
      |     +-- Sidebar
      |     |
      |     +-- Dashboard
      |
      +-- Footer
```

Each component manages a specific part of the interface.

This structure encourages separation of concerns and component reuse.

# 🗁 React Elements

A React element is a lightweight description of what should appear in the UI.

JSX is commonly used to create React elements.

Example:

```jsx
const element = <h1>Hello React</h1>;
```

Conceptually, JSX is transformed into React element creation operations.

With the modern JSX transform, the compiler uses functions from the JSX runtime rather than requiring developers to import React in every JSX file.

A React element is not the actual DOM node.

It describes what React should render.

Example:

```jsx
const element = {
  type: "h1",
  props: {
    children: "Hello React",
  },
};
```

This is a simplified conceptual representation, not the exact internal structure of every React element.

# 🗁 Components and Component Trees

Components are the primary building blocks of React applications.

They can be organized into hierarchical structures.

Example:

```jsx
function ProductPage() {
  return (
    <PageLayout>
      <ProductHeader />

      <ProductDetails>
        <ProductImage />
        <ProductInformation />
      </ProductDetails>

      <ProductReviews />
    </PageLayout>
  );
}
```

A component tree helps React understand the relationship between UI elements.

It also helps developers organize application responsibilities.

Good component boundaries should represent meaningful interface or behavioral responsibilities.

# 🗁 Understanding React Fiber

React Fiber is React's internal reconciliation architecture.

It was introduced to make rendering work more flexible and support capabilities such as interruptible rendering.

Fiber represents units of work that React can process during rendering.

Each Fiber node contains information about a component or another part of the React tree.

A Fiber node conceptually tracks:

* Component type.
* Pending and memoized props.
* State and update queues.
* Parent relationships.
* Child relationships.
* Sibling relationships.
* Effect information.
* Work-in-progress information.

Fiber allows React to organize rendering work into manageable units.

# 🗁 Fiber Tree Structure

React maintains internal Fiber structures to represent the application tree.

Conceptually:

```text
Root Fiber
    |
    v
App Fiber
    |
    +----------------+
    |                |
    v                v
Header Fiber      Main Fiber
                     |
                     +----------------+
                     |                |
                     v                v
                Sidebar Fiber    Content Fiber
```

Fiber nodes contain references to related nodes.

Important relationships include:

* `child`: First child Fiber.
* `sibling`: Next sibling Fiber.
* `return`: Parent Fiber.

These relationships help React traverse and process the tree.

Fiber is an internal implementation detail. Application developers generally do not need to manipulate Fiber nodes directly.

# 🗁 Current Tree and Work-In-Progress Tree

React uses two related Fiber trees during rendering.

**Current tree**

Represents the UI that has been committed and is currently active.

**Work-in-progress tree**

Represents the next version of the UI that React is preparing.

Conceptual flow:

```text
Current Fiber Tree
       |
       v
State Update
       |
       v
Build Work-in-Progress Tree
       |
       v
Reconcile Changes
       |
       v
Commit Changes
       |
       v
New Current Fiber Tree
```

React can prepare a new tree without immediately replacing the currently committed interface.

This architecture supports concurrent rendering.

# 🗁 Understanding Reconciliation

Reconciliation is the process React uses to compare the previous rendered tree with the next rendered tree.

React determines which changes are necessary.

Example:

```jsx
function Counter({ count }) {
  return (
    <div>
      <h1>Counter</h1>
      <p>{count}</p>
    </div>
  );
}
```

Suppose the value changes from `1` to `2`.

React can preserve the existing DOM structure and update only the text that changed.

It does not need to recreate the entire DOM tree.

Reconciliation uses information such as:

* Element type.
* Element position.
* Keys.
* Component identity.
* Previous and next props.

Stable keys are particularly important when rendering collections.

# 🗁 React Rendering Architecture

React rendering generally involves two major phases.

**Render phase**

During this phase, React:

* Processes updates.
* Calls relevant components.
* Calculates the next UI.
* Reconciles elements.
* Prepares the changes needed for the next commit.

The render phase can be interrupted or restarted when React uses concurrent rendering.

**Commit phase**

During this phase, React applies the necessary changes.

It can:

* Update DOM nodes.
* Update references.
* Run layout effects.
* Complete the committed update.

The commit phase is synchronous.

Conceptual flow:

```text
State or Props Change
        |
        v
Schedule Update
        |
        v
Render Phase
        |
        v
Reconciliation
        |
        v
Commit Phase
        |
        v
Update DOM
        |
        v
Browser Paint
```

This separation is fundamental to understanding React's rendering behavior.

# 🗁 Understanding the Virtual DOM

The Virtual DOM is a common term used to describe React's in-memory representation of UI elements.

React elements describe the desired interface.

React compares the previous and next descriptions to determine what needs to change.

Example:

```jsx
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <p>Welcome to React</p>
    </div>
  );
}
```

When application state changes, React calculates a new element tree.

Reconciliation determines the required updates.

The actual DOM is updated during the commit phase.

The Virtual DOM should not be understood as a guarantee that React always performs fewer operations than direct DOM manipulation.

Its main architectural benefit is declarative UI description and efficient coordination of updates.

# 🗁 Understanding One-Way Data Flow

React follows a one-way data flow model.

Data generally moves from parent components to child components through props.

Example:

```jsx
function App() {
  const user = {
    name: "Alex",
  };

  return <UserProfile user={user} />;
}

function UserProfile({ user }) {
  return <h1>{user.name}</h1>;
}
```

The parent owns the data and passes it to the child.

Conceptually:

```text
Parent Component
       |
       | Props
       v
Child Component
       |
       v
Rendered UI
```

When a child needs to request a state change, the parent can pass a callback.

Example:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <Child
      count={count}
      onIncrement={() => setCount((value) => value + 1)}
    />
  );
}

function Child({ count, onIncrement }) {
  return (
    <button onClick={onIncrement}>
      Count: {count}
    </button>
  );
}
```

The parent remains responsible for its state.

# 🗁 State Management Architecture

React applications can manage state at different levels.

**Local state**

State owned by a single component.

Example:

```jsx
const [isOpen, setIsOpen] = useState(false);
```

Useful for:

* Dropdown visibility.
* Modal state.
* Local form interactions.
* Component-specific controls.

**Shared state**

State shared between related components.

It can be managed by lifting state to a common parent or using Context.

**Global state**

State shared across many application features.

Examples include:

* Authenticated user information.
* Application preferences.
* Shopping cart state.
* Global notifications.

Libraries such as Redux Toolkit and Zustand can help manage complex shared state.

**Server state**

Data owned by a backend system.

Examples include:

* User records.
* Products.
* Orders.
* Transactions.
* Remote application settings.

Libraries such as TanStack Query help manage server-state concerns.

# 🗁 Separating Client State and Server State

Client state and server state have different responsibilities.

| Client state | Server state |
| --- | --- |
| Owned by the frontend | Owned by a backend system |
| Updated through UI interactions | Retrieved from remote systems |
| Usually available immediately | May require network requests |
| Examples: modal and theme state | Examples: users and products |
| Often managed with React state or a store | Often managed with query libraries |

A common architectural mistake is putting all application data into one global state store.

A better approach is to choose state ownership according to the data's responsibility.

# 🗁 Component Architecture Patterns

React applications commonly use several component patterns.

**Container and Presentational Components**

Container components manage data and behavior.

Presentational components focus on rendering.

Example:

```jsx
function UserContainer() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch("/api/user")
      .then((response) => response.json())
      .then(setUser);
  }, []);

  return <UserProfile user={user} />;
}

function UserProfile({ user }) {
  if (!user) {
    return <p>Loading...</p>;
  }

  return <h1>{user.name}</h1>;
}
```

This pattern separates data-related responsibilities from presentation.

For many modern applications, custom Hooks and feature-based organization provide a more flexible alternative.

**Compound Components**

Multiple related components work together through a shared interface.

Example:

```jsx
<Tabs>
  <Tabs.List>
    <Tabs.Trigger value="profile">
      Profile
    </Tabs.Trigger>

    <Tabs.Trigger value="settings">
      Settings
    </Tabs.Trigger>
  </Tabs.List>

  <Tabs.Content value="profile">
    <Profile />
  </Tabs.Content>

  <Tabs.Content value="settings">
    <Settings />
  </Tabs.Content>
</Tabs>
```

**Custom Hooks**

Custom Hooks extract reusable stateful logic.

Example:

```jsx
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(
    navigator.onLine
  );

  useEffect(() => {
    function handleOnline() {
      setIsOnline(true);
    }

    function handleOffline() {
      setIsOnline(false);
    }

    window.addEventListener("online", handleOnline);
    window.addEventListener("offline", handleOffline);

    return () => {
      window.removeEventListener("online", handleOnline);
      window.removeEventListener("offline", handleOffline);
    };
  }, []);

  return isOnline;
}
```

Custom Hooks allow multiple components to reuse behavior without duplicating implementation.

# 🗁 Application Layer Architecture

Larger React applications benefit from separating responsibilities into layers.

A practical structure may include:

**Presentation layer**

Responsible for UI rendering.

Examples:

* Pages.
* Layouts.
* Components.
* UI primitives.

**Application layer**

Coordinates application behavior.

Examples:

* Custom Hooks.
* Feature workflows.
* State orchestration.
* User interactions.

**Data access layer**

Responsible for communicating with external data sources.

Examples:

* API clients.
* Service functions.
* Query definitions.
* Data transformation.

**Infrastructure layer**

Contains shared technical integrations.

Examples:

* HTTP configuration.
* Authentication integration.
* Logging.
* Monitoring.
* Environment configuration.

Conceptual architecture:

```text
React Application
       |
       v
Presentation Layer
       |
       v
Application Layer
       |
       v
Data Access Layer
       |
       v
Backend / External Services
```

The exact number of layers depends on application complexity.

Avoid introducing unnecessary abstraction into small applications.

# 🗁 Feature-Based Architecture

Feature-based architecture organizes code around business capabilities instead of only technical file types.

Example:

```text
src/
├── app/
│   ├── App.jsx
│   ├── router.jsx
│   └── providers.jsx
│
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── index.js
│   │
│   ├── products/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── index.js
│   │
│   └── orders/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       └── index.js
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── utilities/
│   └── services/
│
└── main.jsx
```

Each feature owns its related functionality.

For example, the products feature can contain:

* Product components.
* Product-specific Hooks.
* Product API operations.
* Product validation.
* Product-related types.

This improves maintainability as an application grows.

# 🗁 Routing Architecture

Routing determines which page or view should be rendered for a particular URL.

A React application can use a routing library such as React Router.

Example:

```jsx
import {
  createBrowserRouter,
  RouterProvider,
} from "react-router-dom";

const router = createBrowserRouter([
  {
    path: "/",
    element: <HomePage />,
  },
  {
    path: "/products",
    element: <ProductsPage />,
  },
  {
    path: "/products/:id",
    element: <ProductDetailsPage />,
  },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

Routing architecture should consider:

* Route organization.
* Nested layouts.
* Dynamic routes.
* Authentication requirements.
* Error handling.
* Loading states.
* Navigation behavior.

For larger applications, routes can be organized by feature.

# 🗁 Data Fetching Architecture

Data fetching should be separated from UI components when doing so improves reuse and maintainability.

A service function can handle API communication.

Example:

```javascript
// features/products/services/product-service.js

export async function getProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
}
```

A custom Hook can coordinate the data with React.

Example:

```jsx
import { useEffect, useState } from "react";
import { getProducts } from "../services/product-service";

export function useProducts() {
  const [products, setProducts] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let ignore = false;

    async function loadProducts() {
      try {
        const data = await getProducts();

        if (!ignore) {
          setProducts(data);
        }
      } catch (err) {
        if (!ignore) {
          setError(err);
        }
      } finally {
        if (!ignore) {
          setIsLoading(false);
        }
      }
    }

    loadProducts();

    return () => {
      ignore = true;
    };
  }, []);

  return {
    products,
    isLoading,
    error,
  };
}
```

A component consumes the Hook:

```jsx
function ProductsPage() {
  const {
    products,
    isLoading,
    error,
  } = useProducts();

  if (isLoading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>Unable to load products.</p>;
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

For production applications, a server-state library can provide additional capabilities such as caching, request deduplication, retries, and background refetching.

# 🗁 Provider Architecture

React Context allows values to be shared across a component tree without passing props through every intermediate component.

Providers are commonly used for application-wide dependencies.

Examples include:

* Authentication context.
* Theme context.
* Localization context.
* Query clients.
* Application configuration.

Example:

```jsx
function AppProviders({ children }) {
  return (
    <ThemeProvider>
      <AuthProvider>
        <QueryProvider>
          {children}
        </QueryProvider>
      </AuthProvider>
    </ThemeProvider>
  );
}
```

Application entry point:

```jsx
function App() {
  return (
    <AppProviders>
      <Router />
    </AppProviders>
  );
}
```

A centralized provider composition keeps the application entry point clean.

However, providers should be introduced according to actual application requirements.

# 🗁 Error Handling Architecture

Reliable React applications need error handling at multiple levels.

**Component-level handling**

Handles expected local failures.

Examples:

* Form validation.
* Missing optional data.
* Failed individual actions.

**Feature-level handling**

Uses Error Boundaries to isolate rendering failures.

Examples:

* Dashboard failure.
* Product widget failure.
* Complex editor failure.

**Application-level handling**

Provides a general fallback for unexpected rendering failures.

**API-level handling**

Manages network and backend errors.

Examples:

* Unauthorized requests.
* Validation failures.
* Server errors.
* Network timeouts.

A layered error-handling strategy prevents one failure from unnecessarily affecting unrelated parts of the application.

# 🗁 Performance Architecture

Performance should be considered throughout the application architecture.

Important strategies include:

* Component composition.
* Avoiding unnecessary state.
* Keeping state close to where it is used.
* Memoization when useful.
* Code splitting.
* Lazy loading.
* Virtualized lists.
* Efficient data fetching.
* Caching.
* Image optimization.
* Avoiding unnecessary context updates.

Example of lazy-loaded feature architecture:

```jsx
import {
  lazy,
  Suspense,
} from "react";

const ReportsPage = lazy(
  () => import("./features/reports/pages/ReportsPage")
);

function App() {
  return (
    <Suspense fallback={<p>Loading reports...</p>}>
      <ReportsPage />
    </Suspense>
  );
}
```

Performance improvements should be guided by measurement rather than applying every optimization automatically.

# 🗁 Testing Architecture

Testing should cover different application responsibilities.

**Unit tests**

Test isolated functions and logic.

**Component tests**

Test individual components and their behavior.

**Integration tests**

Test interactions between multiple components or application modules.

**End-to-end tests**

Test complete user workflows through the application.

A useful testing structure might look like:

```text
src/
└── features/
    └── products/
        ├── components/
        │   ├── ProductCard.jsx
        │   └── ProductCard.test.jsx
        │
        ├── services/
        │   ├── product-service.js
        │   └── product-service.test.js
        │
        └── pages/
            ├── ProductsPage.jsx
            └── ProductsPage.test.jsx
```

The testing strategy should reflect the application's architecture and critical workflows.

# 🗁 Example: Production-Oriented React Architecture

The following is an example structure for a medium-to-large React application.

```text
src/
├── app/
│   ├── App.jsx
│   ├── router.jsx
│   ├── providers.jsx
│   └── config.js
│
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── pages/
│   │   └── index.js
│   │
│   ├── dashboard/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── pages/
│   │   └── index.js
│   │
│   └── products/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       ├── pages/
│       └── index.js
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── utilities/
│   ├── constants/
│   └── types/
│
├── infrastructure/
│   ├── api/
│   ├── logging/
│   └── monitoring/
│
├── styles/
│   ├── globals.css
│   └── tokens.css
│
└── main.jsx
```

This architecture provides:

* Clear feature ownership.
* Reusable shared components.
* Centralized application configuration.
* Separation between UI and infrastructure.
* Independent feature development.
* Better testing boundaries.

It is a starting point, not a mandatory structure for every React project.

# 🗁 React Architecture Best Practices

* Organize components around clear responsibilities.
* Prefer composition over unnecessarily complicated inheritance patterns.
* Keep state close to the components that need it.
* Use Context for appropriate shared dependencies.
* Separate server state from client state.
* Organize large applications by feature.
* Extract reusable logic into custom Hooks.
* Separate API communication from presentation when beneficial.
* Use Error Boundaries for rendering failure isolation.
* Apply code splitting to expensive or rarely used features.
* Keep rendering pure.
* Introduce abstractions when they solve real problems.
* Test important application workflows.
* Measure performance before applying optimizations.
* Maintain clear module boundaries and public interfaces.

# 🗁 Common Architecture Mistakes

**Overengineering small applications**

Adding many layers and abstractions before they are necessary increases complexity.

**Creating oversized components**

Large components often combine too many responsibilities.

**Putting everything in global state**

Global state should not become a replacement for thoughtful state ownership.

**Mixing server and client state**

Remote data and local interaction state have different lifecycle and synchronization requirements.

**Creating unnecessary shared components**

Not every repeated-looking component needs to become a universal abstraction.

**Coupling every feature together**

Features should have clear boundaries and should avoid unnecessary dependencies on one another.

**Ignoring error handling**

An application should have a consistent strategy for expected failures and unexpected rendering errors.

**Optimizing without measurement**

Memoization and complex abstractions can increase maintenance costs without providing meaningful performance improvements.

# 🗁 Practical Exercises

**Exercise: Understand the Component Tree**

Build an application containing:

* Header.
* Sidebar.
* Main content.
* Dashboard widgets.
* Footer.

Draw the component hierarchy and identify each component's responsibility.

**Exercise: Implement State Ownership**

Create a shopping cart interface.

* Keep modal state local.
* Share cart state between related components.
* Separate remote product data from local cart interactions.
* Identify where each state should live.

**Exercise: Build a Feature-Based Structure**

Create a small product management application.

* Organize products, authentication, and dashboard features.
* Create feature-specific components.
* Extract reusable Hooks.
* Separate API services.
* Define public feature exports.

**Exercise: Implement Provider Composition**

Create providers for:

* Theme.
* Authentication.
* Query management.

Compose them through one application provider component.

**Exercise: Add Error Handling**

* Create a global Error Boundary.
* Add feature-level boundaries.
* Handle API failures.
* Provide useful fallback interfaces.
* Integrate error reporting.

**Exercise: Optimize Application Architecture**

Build a page containing a large list and multiple independent widgets.

* Use code splitting.
* Apply transitions where appropriate.
* Introduce memoization only when justified.
* Measure performance.
* Compare the results.

**Exercise: Design a Production Architecture**

Create a complete architecture proposal for an application with:

* Authentication.
* Dashboard.
* Products.
* Orders.
* User management.
* Notifications.
* API integration.

Define module boundaries, state ownership, routing, error handling, and testing responsibilities.

# 🗁 Key Takeaways

* React architecture has both internal and application-level dimensions.
* Components are the fundamental building blocks of React applications.
* React Fiber organizes rendering work into manageable units.
* Reconciliation determines the changes required between rendered trees.
* React separates rendering from committing.
* React follows a one-way data flow model.
* State should be organized according to ownership and responsibility.
* Client state and server state should be treated differently.
* Feature-based architecture improves scalability.
* Context and providers help organize shared dependencies.
* Error Boundaries improve rendering failure isolation.
* Performance, testing, and error handling should be architectural considerations.
* There is no single architecture that fits every React application.

A strong React architecture is not defined by the number of folders, libraries, or abstractions it contains. It is defined by clear responsibilities, manageable dependencies, predictable data flow, and the ability to evolve as application requirements grow.
