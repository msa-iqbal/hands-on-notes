# React Component Patterns

React component patterns are reusable design approaches for organizing component responsibilities, managing state, sharing behavior, and building flexible component APIs.

A component pattern provides a proven way to solve a recurring design problem. Instead of creating every component from scratch, developers can apply patterns that make components easier to understand, maintain, test, and extend.

Common React component patterns include:

* Presentational and container components
* Controlled and uncontrolled components
* Compound components
* Provider pattern
* Render props
* Higher-order components
* Custom hooks for logic reuse
* Polymorphic components
* Slot-based composition
* State reducer pattern
* Error boundary pattern

Not every pattern is appropriate for every situation. Choose a pattern based on the problem rather than introducing abstractions unnecessarily.

# 🗁 Presentational and Container Components

The presentational/container pattern separates user interface rendering from data and application logic.

**Presentational components** focus primarily on displaying information.

**Container components** handle data retrieval, state management, and application logic, then pass the required information to presentational components.

**Presentational component:**

```jsx
function UserProfile({ user }) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </article>
  );
}

export default UserProfile;
```

**Container component:**

```jsx
import { useEffect, useState } from "react";
import UserProfile from "./UserProfile";

function UserProfileContainer() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    async function loadUser() {
      const response = await fetch("/api/user");
      const data = await response.json();

      setUser(data);
    }

    loadUser();
  }, []);

  if (!user) {
    return <p>Loading user...</p>;
  }

  return <UserProfile user={user} />;
}

export default UserProfileContainer;
```

**Responsibilities:**

| Presentational | Container |
| --- | --- |
| Displays UI | Coordinates application logic |
| Receives data through props | Obtains or manages data |
| Handles visual states | Handles data and state transitions |
| Focuses on appearance | Focuses on behavior |

**Modern React perspective:**

This pattern remains useful, but React applications do not need a strict separation between every visual component and its container.

A component can manage its own state, call custom hooks, and render its interface when that produces a simpler design.

Use this pattern when separating complex data coordination from reusable UI meaningfully improves the architecture.

# 🗁 Controlled and Uncontrolled Components

Controlled and uncontrolled components describe two approaches to managing component state.

**Controlled components**

A controlled component receives its current value through props and reports changes through callbacks. Its parent owns the authoritative state.

```jsx
import { useState } from "react";

function SearchInput() {
  const [search, setSearch] = useState("");

  return (
    <input
      type="text"
      value={search}
      onChange={(event) => setSearch(event.target.value)}
      placeholder="Search..."
    />
  );
}
```

The input displays the value supplied by React state.

**Uncontrolled components**

An uncontrolled component manages its own internal state. The parent can interact with it through callbacks or refs without controlling every state update.

```jsx
import { useRef } from "react";

function SearchInput() {
  const inputRef = useRef(null);

  function handleSearch() {
    console.log(inputRef.current.value);
  }

  return (
    <div>
      <input ref={inputRef} type="text" />

      <button onClick={handleSearch}>
        Search
      </button>
    </div>
  );
}
```

**Comparison:**

| Controlled | Uncontrolled |
| --- | --- |
| Parent owns the value | Component or DOM owns the value |
| Value comes through props | Value is accessed internally or through a ref |
| Changes are communicated through callbacks | Parent does not control every update |
| Easier to coordinate with other state | Useful for simpler, independent interactions |

**When to use:**

* Controlled: Search fields, filters, synchronized inputs, and components requiring external validation.
* Uncontrolled: Simple inputs, file inputs, and components where external state synchronization is unnecessary.

A reusable component may support both approaches, but its API should define clear ownership rules. Avoid mixing controlled and uncontrolled behavior unpredictably.

# 🗁 Compound Components

Compound components are multiple related components that work together as a single logical interface.

They share behavior and state while allowing consumers to control the internal structure through composition.

A common example is a tab system.

**Usage:**

```jsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Trigger value="profile">
      Profile
    </Tabs.Trigger>

    <Tabs.Trigger value="settings">
      Settings
    </Tabs.Trigger>
  </Tabs.List>

  <Tabs.Content value="profile">
    Profile information
  </Tabs.Content>

  <Tabs.Content value="settings">
    Account settings
  </Tabs.Content>
</Tabs>
```

The parent `Tabs` component manages the selected tab, while its child components access the shared state.

**Implementation:**

```jsx
import {
  createContext,
  useContext,
  useState,
} from "react";

const TabsContext = createContext(null);

function useTabs() {
  const context = useContext(TabsContext);

  if (!context) {
    throw new Error(
      "Tabs components must be used inside Tabs"
    );
  }

  return context;
}

function Tabs({ children, defaultValue }) {
  const [activeTab, setActiveTab] = useState(defaultValue);

  return (
    <TabsContext.Provider
      value={{ activeTab, setActiveTab }}
    >
      <div>{children}</div>
    </TabsContext.Provider>
  );
}

function List({ children }) {
  return <div role="tablist">{children}</div>;
}

function Trigger({ value, children }) {
  const { activeTab, setActiveTab } = useTabs();

  return (
    <button
      type="button"
      role="tab"
      aria-selected={activeTab === value}
      onClick={() => setActiveTab(value)}
    >
      {children}
    </button>
  );
}

function Content({ value, children }) {
  const { activeTab } = useTabs();

  if (activeTab !== value) {
    return null;
  }

  return (
    <div role="tabpanel">
      {children}
    </div>
  );
}

Tabs.List = List;
Tabs.Trigger = Trigger;
Tabs.Content = Content;

export default Tabs;
```

**Advantages:**

* Flexible component structure.
* Shared state without passing props through every intermediate component.
* Clear relationship between related components.
* Consumers control the arrangement of child components.
* Complex UI components can expose a readable API.

**Important considerations:**

* Child components must be used within their parent.
* Context should contain only the state and behavior required by the compound components.
* Interactive components should implement complete keyboard and accessibility behavior. The simplified example above demonstrates state sharing, not a complete production-ready tabs implementation.

Common compound component examples include:

* Tabs
* Accordion
* Dropdown menus
* Select components
* Dialogs
* Navigation menus

# 🗁 Provider Pattern

The provider pattern makes shared data or behavior available to a group of descendant components through React Context.

Instead of passing the same props through multiple component levels, a provider exposes the required values to components inside its tree.

**Example:**

```jsx
import {
  createContext,
  useContext,
  useState,
} from "react";

const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  function toggleTheme() {
    setTheme((current) =>
      current === "light" ? "dark" : "light"
    );
  }

  return (
    <ThemeContext.Provider
      value={{ theme, toggleTheme }}
    >
      {children}
    </ThemeContext.Provider>
  );
}

function ThemeButton() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error(
      "ThemeButton must be inside ThemeProvider"
    );
  }

  return (
    <button onClick={context.toggleTheme}>
      Current theme: {context.theme}
    </button>
  );
}

function App() {
  return (
    <ThemeProvider>
      <ThemeButton />
    </ThemeProvider>
  );
}
```

**Advantages:**

* Avoids unnecessary prop drilling.
* Centralizes shared state or services.
* Makes related components easier to coordinate.
* Supports application-level configuration.

**Common use cases:**

* Authentication state
* Theme configuration
* Localization
* Feature flags
* Application settings
* Shared component state

**Important:** Context is not automatically a replacement for every state-management solution. Keep state local when only one component or a small component group needs it.

The Context API and provider architecture are covered in greater detail in the dedicated Context section.

# 🗁 Render Props Pattern

The render props pattern shares component behavior by accepting a function as a prop. The component calls that function and passes it the data or behavior it manages.

**Example:**

```jsx
function MouseTracker({ render }) {
  const [position, setPosition] = useState({
    x: 0,
    y: 0,
  });

  function handleMouseMove(event) {
    setPosition({
      x: event.clientX,
      y: event.clientY,
    });
  }

  return (
    <div
      onMouseMove={handleMouseMove}
      style={{ height: "200px" }}
    >
      {render(position)}
    </div>
  );
}
```

**Usage:**

```jsx
function App() {
  return (
    <MouseTracker
      render={({ x, y }) => (
        <p>
          Mouse position: {x}, {y}
        </p>
      )}
    />
  );
}
```

The `MouseTracker` component handles mouse tracking, while the consumer decides how to display the position.

**Advantages:**

* Reuses behavior across different interfaces.
* Gives consumers control over rendering.
* Makes component behavior customizable.

**Limitations:**

* Nested render functions can make JSX harder to read.
* Multiple render props may complicate component APIs.
* Hooks often provide a simpler approach to sharing stateful logic.

Render props remain relevant when a component needs to delegate rendering decisions to its consumer.

# 🗁 Higher-Order Components (HOCs)

A higher-order component is a function that receives a component and returns an enhanced component.

It is a pattern for reusing component behavior without modifying the original component.

**Basic structure:**

```jsx
function withFeature(WrappedComponent) {
  function EnhancedComponent(props) {
    // Additional behavior

    return <WrappedComponent {...props} />;
  }

  return EnhancedComponent;
}
```

**Example:**

```jsx
function withLoading(WrappedComponent) {
  return function EnhancedComponent({
    isLoading,
    ...props
  }) {
    if (isLoading) {
      return <p>Loading...</p>;
    }

    return <WrappedComponent {...props} />;
  };
}
```

**Using the HOC:**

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

const UserListWithLoading = withLoading(UserList);

function App() {
  return (
    <UserListWithLoading
      isLoading={false}
      users={[
        { id: 1, name: "Alice" },
        { id: 2, name: "Bob" },
      ]}
    />
  );
}
```

**Advantages:**

* Reuses behavior across multiple components.
* Can add cross-cutting functionality.
* Does not require modifying the wrapped component.

**Limitations:**

* Multiple HOCs can create deeply nested component structures.
* Prop naming collisions can occur.
* Debugging component wrappers can become difficult.
* Static properties and refs require additional handling when necessary.

**Modern perspective:**

Custom hooks have replaced many common HOC use cases because they allow components to reuse stateful logic directly.

However, HOCs remain relevant in existing React libraries, legacy applications, and certain component-enhancement architectures.

# 🗁 Custom Hooks as a Logic Reuse Pattern

Custom hooks allow developers to extract reusable stateful logic from components.

Unlike HOCs and render props, custom hooks do not need to wrap components or control their rendering.

**Example:**

```jsx
import { useEffect, useState } from "react";

function useWindowWidth() {
  const [width, setWidth] = useState(
    window.innerWidth
  );

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener(
        "resize",
        handleResize
      );
    };
  }, []);

  return width;
}
```

**Usage:**

```jsx
function ResponsiveMessage() {
  const width = useWindowWidth();

  return (
    <p>
      {width < 768 ? "Mobile layout" : "Desktop layout"}
    </p>
  );
}
```

Multiple components can call the same custom hook and reuse its logic. Each hook invocation has its own independent state unless the hook explicitly uses shared state or an external store.

**When to use:**

* Reusing data-fetching logic.
* Managing browser events.
* Sharing form or validation behavior.
* Encapsulating subscriptions.
* Managing reusable stateful behavior.

A custom hook is generally a good choice when the problem is sharing logic rather than sharing an entire component interface.

# 🗁 Polymorphic Components

A polymorphic component can render different underlying HTML elements or React components while maintaining a consistent API.

A common implementation uses an `as` prop.

**Example:**

```jsx
function Text({
  as: Component = "p",
  children,
  ...props
}) {
  return (
    <Component {...props}>
      {children}
    </Component>
  );
}
```

**Usage:**

```jsx
function App() {
  return (
    <>
      <Text>
        This renders as a paragraph.
      </Text>

      <Text as="h1">
        This renders as a heading.
      </Text>

      <Text as="label" htmlFor="email">
        Email address
      </Text>
    </>
  );
}
```

The same component can render different element types without duplicating its shared behavior or styling.

**Advantages:**

* Flexible component APIs.
* Less duplicated styling logic.
* Useful for design-system components.
* Allows semantic HTML choices.

**TypeScript considerations:**

A production polymorphic component should preserve the props of the selected element.

For example:

* `as="a"` should support anchor-specific properties such as `href`.
* `as="button"` should support button-specific properties such as `disabled`.
* Invalid combinations should be rejected by TypeScript where possible.
* Ref types should match the selected element.

**Accessibility considerations:**

Changing the underlying element changes its semantics and native behavior.

A styled button rendered as a `div` does not automatically behave like a real button. Always choose the correct semantic element and implement the required keyboard and accessibility behavior.

# 🗁 Slot-Based Composition Pattern

Slot-based composition allows a component to accept content intended for specific positions in its interface.

Instead of requiring consumers to follow one fixed internal layout, the component exposes flexible content slots.

**Example:**

```jsx
function Card({
  header,
  children,
  footer,
}) {
  return (
    <article className="card">
      {header && (
        <header className="card-header">
          {header}
        </header>
      )}

      <div className="card-body">
        {children}
      </div>

      {footer && (
        <footer className="card-footer">
          {footer}
        </footer>
      )}
    </article>
  );
}
```

**Usage:**

```jsx
function App() {
  return (
    <Card
      header={<h2>Account Details</h2>}
      footer={<button>Save Changes</button>}
    >
      <p>Manage your account information.</p>
    </Card>
  );
}
```

**Advantages:**

* Flexible component structure.
* Clear separation between layout and content.
* Supports reusable page sections and layouts.
* Makes component APIs expressive.

Slot-based composition is particularly useful in design systems, where components need consistent structure but flexible content.

# 🗁 State Reducer Pattern

The state reducer pattern allows a component to expose control over how its internal state changes.

Instead of hardcoding every state transition, the component delegates state updates to a reducer function that can be customized by its consumer.

**Example:**

```jsx
import { useReducer } from "react";

function defaultReducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    case "decrement":
      return state - 1;

    default:
      return state;
  }
}

function Counter({
  reducer = defaultReducer,
  initialValue = 0,
}) {
  const [count, dispatch] = useReducer(
    reducer,
    initialValue
  );

  return (
    <div>
      <p>Count: {count}</p>

      <button
        onClick={() => dispatch({ type: "increment" })}
      >
        Increment
      </button>

      <button
        onClick={() => dispatch({ type: "decrement" })}
      >
        Decrement
      </button>
    </div>
  );
}
```

A consumer can provide a custom reducer:

```jsx
function customReducer(state, action) {
  if (action.type === "increment") {
    return Math.min(state + 1, 5);
  }

  return defaultReducer(state, action);
}
```

**Usage:**

```jsx
<Counter reducer={customReducer} />
```

Now the consumer can customize the counter's behavior without rewriting the component.

**When to use:**

* Highly reusable interactive components.
* Components with complex state transitions.
* Libraries that need to expose state customization.
* Components where consumers need to override default behavior.

This pattern is more advanced than ordinary controlled state. Use it when the additional flexibility solves a real requirement.

# 🗁 Error Boundary Pattern

Error boundaries are components that catch rendering errors in their descendant component tree and display fallback UI instead of allowing the entire affected part of the application to fail.

They are useful for isolating failures in complex applications.

**Example:**

```jsx
import { Component } from "react";

class ErrorBoundary extends Component {
  constructor(props) {
    super(props);

    this.state = {
      hasError: false,
    };
  }

  static getDerivedStateFromError() {
    return {
      hasError: true,
    };
  }

  componentDidCatch(error, info) {
    console.error("Component error:", error);
    console.error("Component details:", info);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>Something went wrong.</h2>
          <button
            onClick={() =>
              this.setState({ hasError: false })
            }
          >
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

**Usage:**

```jsx
function App() {
  return (
    <ErrorBoundary>
      <Dashboard />
    </ErrorBoundary>
  );
}
```

**Important characteristics:**

* Error boundaries are implemented using class components.
* They catch errors during rendering and certain lifecycle operations in descendant components.
* They do not automatically catch event-handler errors, ordinary asynchronous callback errors, or errors thrown inside the boundary itself.
* They can be placed around individual application sections to isolate failures.

Detailed error boundary architecture belongs in the advanced React topics.

# 🗁 Comparing Component Patterns

| Pattern | Primary purpose | Typical use case |
| --- | --- | --- |
| Presentational/container | Separate UI from data coordination | Complex data-driven screens |
| Controlled/uncontrolled | Define state ownership | Inputs and interactive components |
| Compound components | Coordinate related child components | Tabs and accordions |
| Provider | Share values with descendants | Themes and authentication |
| Render props | Share behavior through a rendering function | Customizable interactive components |
| HOC | Enhance existing components | Legacy behavior reuse |
| Custom hooks | Reuse stateful logic | Browser events and data fetching |
| Polymorphic | Support different underlying elements | Design-system components |
| Slot-based | Provide flexible content positions | Cards and page layouts |
| State reducer | Customize state transitions | Reusable complex widgets |
| Error boundary | Isolate rendering failures | Application error handling |

# 🗁 Choosing the Right Pattern

Start with the actual design problem.

| Problem | Recommended approach |
| --- | --- |
| Multiple components need the same stateful logic | Custom hooks |
| Related child components need shared state | Compound components |
| Many descendants need common configuration | Provider pattern |
| A component needs different underlying HTML elements | Polymorphic component |
| A component needs flexible header, body, and footer content | Slot-based composition |
| Consumers need control over state transitions | State reducer |
| A component should isolate rendering failures | Error boundary |
| Existing components need shared enhancement logic | HOC, where appropriate |
| Rendering should be delegated to the consumer | Render props |
| Data coordination and UI rendering are difficult to maintain together | Presentational/container |

**A practical decision-making process:**

* Identify whether the problem concerns state, behavior, rendering, or structure.
* Prefer simple props and composition when they are sufficient.
* Use custom hooks for reusable stateful logic.
* Use Context when related descendants genuinely need shared values.
* Use compound components when several components form one coordinated interface.
* Introduce advanced patterns only when they improve flexibility or maintainability.

# 🗁 Common Anti-Patterns

**Using patterns without a real requirement**

Introducing providers, HOCs, or reducer abstractions for simple components increases complexity.

**Creating overly generic components**

A component that supports dozens of unrelated props becomes difficult to understand and maintain.

**Overusing Context**

Putting all application state into one large context can cause unnecessary coupling and make updates harder to reason about.

**Mixing controlled and uncontrolled behavior**

A component should have clear state ownership. Switching between controlled and uncontrolled modes unexpectedly leads to unpredictable behavior.

**Overusing render props and HOCs**

These patterns are still useful, but custom hooks and ordinary composition are often simpler in modern React.

**Ignoring semantic HTML**

Polymorphic components should preserve the correct meaning and behavior of their rendered elements.

**Duplicating component responsibilities**

A reusable component should have a clear purpose rather than becoming responsible for unrelated features.

# 🗁 Best Practices

* Choose patterns based on actual component requirements.
* Prefer composition over deeply nested component wrappers.
* Use custom hooks for reusable stateful logic.
* Keep component APIs small and predictable.
* Define clear state ownership.
* Use Context only when shared descendant access is useful.
* Keep compound components logically related.
* Preserve semantic HTML and accessibility.
* Avoid unnecessary abstractions.
* Document advanced component APIs.
* Test behavior as well as rendered output.
* Refactor toward a pattern when complexity justifies it rather than applying patterns preemptively.

# 🗁 Practical Exercises

**Exercise: Build a compound accordion**

Create an accordion with the following API:

```jsx
<Accordion>
  <Accordion.Item value="one">
    <Accordion.Trigger>
      What is React?
    </Accordion.Trigger>

    <Accordion.Content>
      React is a JavaScript library for building user interfaces.
    </Accordion.Content>
  </Accordion.Item>
</Accordion>
```

Requirements:

* Share the expanded item state.
* Support opening and closing items.
* Prevent child components from being used outside the parent.
* Use semantic and accessible markup.

**Exercise: Build a reusable polymorphic button**

Create a component that supports:

```jsx
<Button>Save</Button>

<Button as="a" href="/dashboard">
  Dashboard
</Button>
```

Requirements:

* Support different HTML elements.
* Forward appropriate props.
* Preserve semantic behavior.
* Add TypeScript types if using TypeScript.

**Exercise: Build a custom hook**

Create a `useOnlineStatus` hook that:

* Tracks whether the browser is online.
* Listens to `online` and `offline` events.
* Cleans up event listeners.
* Can be reused by multiple components.

**Exercise: Build a configurable counter**

Create a counter component that:

* Uses an internal reducer.
* Accepts a custom reducer.
* Supports an initial value.
* Allows consumers to customize state transitions.

**Exercise: Compare component patterns**

Build the same interactive feature using:

* Render props.
* A higher-order component.
* A custom hook.

Compare their implementation complexity, readability, and reusability.

# 🗁 Key Takeaways

* Component patterns solve recurring React architecture problems.
* Presentational/container components separate visual rendering from data coordination.
* Controlled and uncontrolled components define state ownership.
* Compound components coordinate related components through shared behavior.
* Providers expose shared values to descendant components.
* Render props and HOCs provide behavior reuse, although custom hooks often offer simpler alternatives.
* Polymorphic components support flexible rendering while preserving semantic requirements.
* Slot-based composition provides flexible component structure.
* State reducer patterns allow consumers to customize state transitions.
* Error boundaries isolate rendering failures.
* Good component architecture comes from selecting the simplest pattern that solves the problem.
