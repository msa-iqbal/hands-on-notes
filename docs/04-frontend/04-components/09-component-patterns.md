# Component Patterns

Component patterns are reusable approaches for structuring, composing, and managing UI components.

They help frontend developers solve recurring interface problems without repeatedly inventing new architectures.

A good component pattern improves:

* Reusability.
* Maintainability.
* Separation of concerns.
* API consistency.
* Composition.
* Testability.
* Scalability.
* Developer experience.

Component patterns are not rigid rules. They are architectural techniques that should be selected according to the requirements of an application.

# 🗁 What Are Component Patterns?

A component pattern describes a commonly useful way to organize components and their responsibilities.

For example, consider a reusable button component.

A simple implementation:

```tsx
function Button() {
  return <button>Click Me</button>;
}
```

As an application grows, buttons may need:

* Different visual variants.
* Different sizes.
* Loading states.
* Disabled states.
* Icons.
* Custom event handlers.
* Native HTML attributes.

Instead of creating separate components for every variation, we can use a configurable component API.

```tsx
type ButtonProps = {
  children: React.ReactNode;
  variant?: "primary" | "secondary" | "danger";
  size?: "small" | "medium" | "large";
  disabled?: boolean;
};

function Button({
  children,
  variant = "primary",
  size = "medium",
  disabled = false,
}: ButtonProps) {
  return (
    <button
      type="button"
      className={`button button-${variant} button-${size}`}
      disabled={disabled}
    >
      {children}
    </button>
  );
}
```

This is an example of a configurable reusable component pattern.

# 🗁 Composition Pattern

Composition is the practice of building complex interfaces by combining smaller components.

Instead of creating one large component responsible for everything, divide the interface into smaller components with focused responsibilities.

Example:

```tsx
function ProductCard() {
  return (
    <article className="product-card">
      <img src="/product.jpg" alt="Wireless headphones" />

      <div className="product-card-content">
        <h2>Wireless Headphones</h2>
        <p>High-quality wireless audio.</p>

        <button type="button">
          Add to Cart
        </button>
      </div>
    </article>
  );
}
```

A more composable implementation:

```tsx
function ProductCard() {
  return (
    <Card>
      <Card.Image
        src="/product.jpg"
        alt="Wireless headphones"
      />

      <Card.Content>
        <Card.Title>
          Wireless Headphones
        </Card.Title>

        <Card.Description>
          High-quality wireless audio.
        </Card.Description>

        <Card.Actions>
          <Button>Add to Cart</Button>
        </Card.Actions>
      </Card.Content>
    </Card>
  );
}
```

The second implementation separates the responsibilities of the card, image, content, title, description, actions, and button.

**When to use composition:**

* Components have multiple independent sections.
* Consumers need flexible layouts.
* Component variations are difficult to represent through props.
* UI elements should be independently reusable.

# 🗁 Container and Presentational Pattern

The container and presentational pattern separates application logic from visual presentation.

**Container components** manage responsibilities such as:

* Data fetching.
* State management.
* Event handling.
* Business logic.
* Data transformation.

**Presentational components** focus on:

* Rendering UI.
* Displaying supplied data.
* Receiving event callbacks.
* Maintaining visual consistency.

Example:

```tsx
type User = {
  id: number;
  name: string;
  email: string;
};

type UserListProps = {
  users: User[];
  onSelect: (user: User) => void;
};

function UserList({
  users,
  onSelect,
}: UserListProps) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          <button
            type="button"
            onClick={() => onSelect(user)}
          >
            {user.name}
          </button>
        </li>
      ))}
    </ul>
  );
}
```

Container:

```tsx
function UserListContainer() {
  const [users, setUsers] = React.useState<User[]>([]);

  React.useEffect(() => {
    async function loadUsers() {
      const response = await fetch("/api/users");
      const data = await response.json();

      setUsers(data);
    }

    loadUsers();
  }, []);

  function handleSelect(user: User) {
    console.log("Selected user:", user);
  }

  return (
    <UserList
      users={users}
      onSelect={handleSelect}
    />
  );
}
```

The `UserList` component does not know where its data comes from.

The container controls the data and passes it into the presentational component.

**Advantages:**

* Easier component testing.
* Clear separation of responsibilities.
* Better reuse of presentation components.
* Simpler visual customization.

**Limitations:**

* Can introduce unnecessary wrapper components.
* May create excessive indirection for simple interfaces.
* Modern hooks and composition can often provide the same separation without enforcing two distinct component categories.

Use this pattern when the separation provides meaningful architectural value.

# 🗁 Compound Components Pattern

Compound components are a group of related components that work together through shared state or context.

They allow consumers to compose a component using a declarative API.

Example usage:

```tsx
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
    Profile Information
  </Tabs.Content>

  <Tabs.Content value="settings">
    Account Settings
  </Tabs.Content>
</Tabs>
```

Each child has a specific responsibility, but the parent coordinates their behavior.

A simplified implementation:

```tsx
import {
  createContext,
  useContext,
  useState,
} from "react";

type TabsContextValue = {
  activeTab: string;
  setActiveTab: (value: string) => void;
};

const TabsContext = createContext<TabsContextValue | null>(
  null
);

function useTabs() {
  const context = useContext(TabsContext);

  if (!context) {
    throw new Error(
      "Tabs components must be used inside Tabs."
    );
  }

  return context;
}

function Tabs({
  defaultValue,
  children,
}: {
  defaultValue: string;
  children: React.ReactNode;
}) {
  const [activeTab, setActiveTab] = useState(defaultValue);

  return (
    <TabsContext.Provider
      value={{ activeTab, setActiveTab }}
    >
      <div>{children}</div>
    </TabsContext.Provider>
  );
}

function TabsTrigger({
  value,
  children,
}: {
  value: string;
  children: React.ReactNode;
}) {
  const { activeTab, setActiveTab } = useTabs();

  return (
    <button
      type="button"
      aria-pressed={activeTab === value}
      onClick={() => setActiveTab(value)}
    >
      {children}
    </button>
  );
}

function TabsContent({
  value,
  children,
}: {
  value: string;
  children: React.ReactNode;
}) {
  const { activeTab } = useTabs();

  if (activeTab !== value) {
    return null;
  }

  return <div>{children}</div>;
}

Tabs.List = function TabsList({
  children,
}: {
  children: React.ReactNode;
}) {
  return <div>{children}</div>;
};

Tabs.Trigger = TabsTrigger;
Tabs.Content = TabsContent;
```

This example demonstrates shared state and compound component composition. It is not a complete accessible tabs implementation; production tabs should implement the appropriate tab roles, relationships, focus behavior, and keyboard interactions.

**Common use cases:**

* Tabs.
* Accordions.
* Menus.
* Dropdowns.
* Dialogs.
* Select components.
* Navigation systems.

**Advantages:**

* Flexible component composition.
* Declarative APIs.
* Shared state without passing many props.
* Clear relationships between component parts.

**Limitations:**

* Requires careful context design.
* Can introduce hidden dependencies.
* Requires documentation about valid component combinations.

# 🗁 Controlled Components Pattern

A controlled component receives its current value through props and reports changes through callbacks.

The parent component owns the state.

Example:

```tsx
type InputProps = {
  value: string;
  onChange: (value: string) => void;
};

function Input({
  value,
  onChange,
}: InputProps) {
  return (
    <input
      value={value}
      onChange={(event) => onChange(event.target.value)}
    />
  );
}
```

Usage:

```tsx
function App() {
  const [name, setName] = React.useState("");

  return (
    <div>
      <Input
        value={name}
        onChange={setName}
      />

      <p>Hello, {name}</p>
    </div>
  );
}
```

The parent controls the value and can coordinate it with other application state.

**When to use:**

* Form fields.
* Search inputs.
* Select controls.
* Checkboxes.
* Date pickers.
* Components requiring external state synchronization.

# 🗁 Uncontrolled Components Pattern

An uncontrolled component manages its own internal state or relies on the DOM to maintain its current value.

For example:

```tsx
function SearchInput() {
  const inputRef = React.useRef<HTMLInputElement>(null);

  function handleSearch() {
    const value = inputRef.current?.value;

    console.log("Searching:", value);
  }

  return (
    <div>
      <input
        ref={inputRef}
        type="search"
        defaultValue=""
      />

      <button type="button" onClick={handleSearch}>
        Search
      </button>
    </div>
  );
}
```

The parent does not control every input update.

**Advantages:**

* Less state management.
* Useful for simple forms.
* Can integrate with native browser form behavior.

**Limitations:**

* Harder to coordinate with other components.
* Less convenient for immediate validation.
* External state synchronization requires additional work.

Controlled and uncontrolled components are both useful. Select the approach according to the component's requirements.

# 🗁 Render Props Pattern

Render props allow a component to share behavior by receiving a function that returns UI.

Example:

```tsx
type ToggleProps = {
  children: (value: {
    isOpen: boolean;
    toggle: () => void;
  }) => React.ReactNode;
};

function Toggle({ children }: ToggleProps) {
  const [isOpen, setIsOpen] = React.useState(false);

  function toggle() {
    setIsOpen((current) => !current);
  }

  return (
    <>
      {children({
        isOpen,
        toggle,
      })}
    </>
  );
}
```

Usage:

```tsx
<Toggle>
  {({ isOpen, toggle }) => (
    <div>
      <button type="button" onClick={toggle}>
        {isOpen ? "Close" : "Open"}
      </button>

      {isOpen && <p>Additional content</p>}
    </div>
  )}
</Toggle>
```

The component owns the behavior, while the consumer controls how the UI is rendered.

**Advantages:**

* Flexible rendering.
* Reusable behavior.
* Consumer-controlled presentation.

**Limitations:**

* Can create deeply nested callback structures.
* May make component trees harder to read.
* Custom hooks often provide a simpler alternative for sharing logic.

# 🗁 Custom Hooks Pattern

Custom hooks extract reusable stateful logic from components.

They allow multiple components to share behavior without sharing their UI structure.

Example:

```tsx
import { useState } from "react";

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue((current) => !current);
  }

  return {
    value,
    toggle,
    setValue,
  };
}
```

Usage:

```tsx
function Sidebar() {
  const { value: isOpen, toggle } = useToggle();

  return (
    <div>
      <button type="button" onClick={toggle}>
        Toggle Sidebar
      </button>

      {isOpen && <aside>Sidebar Content</aside>}
    </div>
  );
}
```

Another component can reuse the same hook:

```tsx
function FAQItem() {
  const { value: expanded, toggle } = useToggle();

  return (
    <section>
      <button
        type="button"
        aria-expanded={expanded}
        onClick={toggle}
      >
        What is React?
      </button>

      {expanded && (
        <p>React is a library for building user interfaces.</p>
      )}
    </section>
  );
}
```

Each hook invocation has independent state unless it explicitly connects to shared external state.

**Use custom hooks when:**

* Multiple components share the same stateful behavior.
* Logic should be separated from rendering.
* Components need common browser interactions.
* Data synchronization logic is reusable.

# 🗁 Higher-Order Components Pattern

A Higher-Order Component (HOC) is a function that receives a component and returns an enhanced component.

Conceptually:

```tsx
const EnhancedComponent = withFeature(Component);
```

Example:

```tsx
type WithLoadingProps = {
  isLoading: boolean;
};

function withLoading<P extends object>(
  WrappedComponent: React.ComponentType<P>
) {
  return function WithLoading({
    isLoading,
    ...props
  }: P & WithLoadingProps) {
    if (isLoading) {
      return <p>Loading...</p>;
    }

    return <WrappedComponent {...(props as P)} />;
  };
}
```

Usage:

```tsx
function UserProfile({ name }: { name: string }) {
  return <h2>{name}</h2>;
}

const UserProfileWithLoading = withLoading(UserProfile);

function App() {
  return (
    <UserProfileWithLoading
      name="Alex"
      isLoading={false}
    />
  );
}
```

HOCs were widely used for cross-cutting component behavior, including authentication, permissions, and data subscriptions.

Modern React applications often prefer custom hooks and composition for many of these use cases.

**Advantages:**

* Reusable component enhancement.
* Useful for cross-cutting concerns.
* Can wrap components with common behavior.

**Limitations:**

* Can introduce additional component layers.
* May complicate prop types.
* Can make debugging and component composition harder.
* Requires care when handling refs and static properties.

# 🗁 Provider Pattern

The provider pattern uses React Context to make shared values available to components within a particular tree.

Example:

```tsx
import {
  createContext,
  useContext,
  useState,
} from "react";

type Theme = "light" | "dark";

const ThemeContext = createContext<{
  theme: Theme;
  toggleTheme: () => void;
} | null>(null);

function ThemeProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  const [theme, setTheme] = useState<Theme>("light");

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

function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error(
      "useTheme must be used inside ThemeProvider."
    );
  }

  return context;
}
```

Usage:

```tsx
function ThemeButton() {
  const { theme, toggleTheme } = useTheme();

  return (
    <button type="button" onClick={toggleTheme}>
      Current Theme: {theme}
    </button>
  );
}
```

Application:

```tsx
function App() {
  return (
    <ThemeProvider>
      <ThemeButton />
    </ThemeProvider>
  );
}
```

**Common use cases:**

* Theme management.
* Authentication context.
* Locale settings.
* Application configuration.
* Shared component state.

Avoid placing unrelated or frequently changing values into one enormous provider. Separate contexts according to responsibility and update requirements.

# 🗁 State Reducer Pattern

The state reducer pattern allows consumers to customize how a component updates its state.

Instead of hardcoding every state transition, the component accepts a reducer function.

Example:

```tsx
type CounterState = {
  count: number;
};

type CounterAction =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "reset" };

function counterReducer(
  state: CounterState,
  action: CounterAction
): CounterState {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };

    case "decrement":
      return { count: state.count - 1 };

    case "reset":
      return { count: 0 };

    default:
      return state;
  }
}
```

A reusable component can use the reducer:

```tsx
function Counter() {
  const [state, dispatch] = React.useReducer(
    counterReducer,
    { count: 0 }
  );

  return (
    <div>
      <p>{state.count}</p>

      <button
        type="button"
        onClick={() => dispatch({ type: "increment" })}
      >
        Increment
      </button>

      <button
        type="button"
        onClick={() => dispatch({ type: "decrement" })}
      >
        Decrement
      </button>

      <button
        type="button"
        onClick={() => dispatch({ type: "reset" })}
      >
        Reset
      </button>
    </div>
  );
}
```

A customizable reducer can be useful when a component library needs to support consumer-specific state transitions.

# 🗁 Slot Pattern

The slot pattern allows consumers to provide custom content for specific component positions.

It is useful when a component has a stable structure but needs flexible content.

Example:

```tsx
type PageLayoutProps = {
  header: React.ReactNode;
  sidebar?: React.ReactNode;
  children: React.ReactNode;
  footer?: React.ReactNode;
};

function PageLayout({
  header,
  sidebar,
  children,
  footer,
}: PageLayoutProps) {
  return (
    <div className="page-layout">
      <header>{header}</header>

      <div className="page-content">
        {sidebar && (
          <aside>{sidebar}</aside>
        )}

        <main>{children}</main>
      </div>

      {footer && (
        <footer>{footer}</footer>
      )}
    </div>
  );
}
```

Usage:

```tsx
<PageLayout
  header={<h1>Dashboard</h1>}
  sidebar={<DashboardNavigation />}
  footer={<p>Copyright 2026</p>}
>
  <DashboardContent />
</PageLayout>
```

Slots provide more structural flexibility than a single `children` prop.

# 🗁 Polymorphic Component Pattern

A polymorphic component can render different underlying HTML elements while maintaining a shared component API.

For example, a visual text component might render as a heading, paragraph, or span.

Conceptually:

```tsx
<Text as="p">Description</Text>

<Text as="h1">Page Title</Text>

<Text as="span">Inline Text</Text>
```

A simplified TypeScript implementation:

```tsx
type TextProps = {
  as?: "p" | "span" | "h1" | "h2";
  children: React.ReactNode;
};

function Text({
  as: Component = "p",
  children,
}: TextProps) {
  return (
    <Component>
      {children}
    </Component>
  );
}
```

This example supports a limited set of elements. Production polymorphic components often require more advanced TypeScript types to preserve the correct native attributes and ref types for each selected element.

**Advantages:**

* Flexible semantic elements.
* Consistent visual styling.
* Reduced duplication.

**Limitations:**

* Complex TypeScript definitions.
* Potentially confusing APIs.
* Semantic mistakes if consumers select inappropriate elements.

Polymorphism should not allow visual convenience to override correct HTML semantics.

# 🗁 Provider and Compound Component Combination

Complex components often combine multiple patterns.

For example, a dropdown may use:

* A provider for shared state.
* Compound components for its public API.
* Composition for flexible content.
* Refs for focus management.
* Custom hooks for internal behavior.

Usage:

```tsx
<Dropdown>
  <Dropdown.Trigger>
    Account
  </Dropdown.Trigger>

  <Dropdown.Content>
    <Dropdown.Item>
      Profile
    </Dropdown.Item>

    <Dropdown.Item>
      Settings
    </Dropdown.Item>

    <Dropdown.Item>
      Logout
    </Dropdown.Item>
  </Dropdown.Content>
</Dropdown>
```

This API provides a declarative interface while allowing the dropdown to manage its internal behavior.

Complex interactive components should also implement the appropriate keyboard and accessibility patterns.

# 🗁 Choosing the Right Component Pattern

Different patterns solve different architectural problems.

| Pattern | Primary purpose |
| --- | --- |
| Composition | Combine smaller components |
| Container and presentational | Separate logic from presentation |
| Compound components | Coordinate related components |
| Controlled components | Parent manages component state |
| Uncontrolled components | Component or DOM manages state |
| Render props | Share behavior through rendering functions |
| Custom hooks | Reuse stateful logic |
| Higher-order components | Enhance components |
| Provider | Share state or configuration |
| State reducer | Customize state transitions |
| Slot | Provide flexible content regions |
| Polymorphic component | Render different semantic elements |

A practical selection guide:

* Use composition when consumers need flexible component structures.
* Use controlled state when the parent must coordinate behavior.
* Use uncontrolled state for simpler independent interactions.
* Use custom hooks to reuse behavior.
* Use compound components for closely related interactive components.
* Use providers for shared values across component trees.
* Use slots for flexible layout regions.
* Use polymorphism when changing the underlying element provides genuine value.

Avoid combining patterns simply because they are available.

# 🗁 Common Component Pattern Mistakes

**Overengineering**

Creating complex abstractions for components that have only one simple use case.

**Excessive prop configuration**

Building components with dozens of boolean props that create difficult-to-understand combinations.

**Unnecessary context**

Using Context for every shared value, even when ordinary props would be simpler.

**Excessive component wrappers**

Creating multiple layers that add no meaningful responsibility.

**Poor separation of concerns**

Combining API requests, business rules, state transitions, and complex presentation inside one component.

**Inconsistent component APIs**

Using different prop names and behavior conventions for components that serve similar purposes.

**Ignoring accessibility**

Creating reusable interactions without keyboard behavior, accessible names, and focus management.

**Premature abstraction**

Turning every repeated markup fragment into a configurable component before understanding whether the repetition represents a stable design concept.

# 🗁 Component Pattern Best Practices

* Start with clear component responsibilities.
* Prefer composition over deeply nested configuration.
* Keep component APIs predictable.
* Use TypeScript to define meaningful prop contracts.
* Separate reusable behavior from reusable presentation when appropriate.
* Keep state close to the components that need it.
* Use Context for genuinely shared values.
* Avoid unnecessary abstraction.
* Preserve semantic HTML.
* Include accessibility in every interactive component.
* Document supported component combinations.
* Test behavior independently from presentation when possible.
* Prefer patterns that make the component easier to understand and maintain.

# 🗁 Practical Exercise: Build a Reusable Card System

Create a card system using composition and compound components.

Required structure:

```tsx
<Card>
  <Card.Header>
    <Card.Title>Product Name</Card.Title>
    <Card.Description>
      Product description
    </Card.Description>
  </Card.Header>

  <Card.Content>
    Product details
  </Card.Content>

  <Card.Footer>
    <Button>View Product</Button>
  </Card.Footer>
</Card>
```

Requirements:

* Create separate card subcomponents.
* Support optional header and footer sections.
* Allow arbitrary children.
* Keep the API predictable.
* Use semantic HTML.
* Support custom styling.

# 🗁 Practical Exercise: Build a Reusable Dropdown

Create a dropdown using the compound component pattern.

Required API:

```tsx
<Dropdown>
  <Dropdown.Trigger>
    Open Menu
  </Dropdown.Trigger>

  <Dropdown.Content>
    <Dropdown.Item>Profile</Dropdown.Item>
    <Dropdown.Item>Settings</Dropdown.Item>
    <Dropdown.Item>Logout</Dropdown.Item>
  </Dropdown.Content>
</Dropdown>
```

Requirements:

* Manage open and closed states.
* Support controlled and uncontrolled usage.
* Close when an item is selected.
* Handle appropriate outside interactions.
* Implement keyboard navigation.
* Manage focus correctly.
* Expose appropriate accessibility attributes.

# 🗁 Practical Exercise: Compare Component Patterns

Implement the same toggle interface using:

* Controlled components.
* Uncontrolled components.
* Render props.
* Custom hooks.
* Compound components.

Compare the implementations based on:

* API simplicity.
* Reusability.
* Flexibility.
* State ownership.
* Testability.
* Maintainability.

Identify which pattern is most appropriate for each implementation and explain why.

# 🗁 Key Takeaways

* Component patterns provide reusable solutions to recurring UI architecture problems.
* Composition allows complex interfaces to be assembled from focused components.
* Container and presentational separation can clarify data and rendering responsibilities.
* Compound components provide flexible APIs for related component groups.
* Controlled and uncontrolled patterns define different approaches to state ownership.
* Render props, custom hooks, and higher-order components support reusable behavior in different ways.
* Provider patterns make shared values available across component trees.
* Slot and polymorphic patterns provide flexibility in component structure and rendering.
* No single pattern is appropriate for every component.
* Good component architecture balances flexibility, simplicity, accessibility, and maintainability.
