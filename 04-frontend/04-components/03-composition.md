# Component Composition

Component composition is the practice of building complex user interfaces by combining smaller, independent components.

Instead of creating large components that control every detail, developers compose smaller components together to create flexible and maintainable interfaces.

Composition is one of the most important concepts in React and modern component-based frontend architecture.

It encourages reusable building blocks, reduces unnecessary coupling, and allows components to evolve independently.

# 🗁 What Is Component Composition?

Component composition means combining multiple components to create a larger component.

For example, a dashboard might be composed of:

```text
Dashboard
├── Header
│   ├── Logo
│   └── UserMenu
├── Sidebar
│   └── NavigationItem
└── MainContent
    ├── PageHeading
    ├── Statistics
    │   └── StatCard
    └── RecentActivity
```

Each component handles a particular responsibility.

The parent component determines how these pieces fit together.

Example:

```tsx
function Header() {
  return <header>Application Header</header>;
}

function Sidebar() {
  return <aside>Navigation Sidebar</aside>;
}

function MainContent() {
  return <main>Dashboard Content</main>;
}

function Dashboard() {
  return (
    <div>
      <Header />
      <Sidebar />
      <MainContent />
    </div>
  );
}
```

The `Dashboard` component composes three smaller components into one interface.

# 🗁 Why Composition Matters

Composition provides several architectural benefits.

**Reusability**

The same component can be used in different compositions.

**Flexibility**

Consumers can arrange components according to their requirements.

**Separation of concerns**

Each component can focus on a specific responsibility.

**Maintainability**

Changes to one component do not necessarily require changes to every component that uses it.

**Testability**

Smaller components can be tested independently.

**Extensibility**

New functionality can often be introduced by composing additional components instead of modifying existing ones.

# 🗁 Parent and Child Composition

The simplest form of composition is placing one component inside another.

Example:

```tsx
function UserAvatar() {
  return (
    <img
      src="/avatar.png"
      alt="User"
      className="size-10 rounded-full"
    />
  );
}

function UserProfile() {
  return (
    <div className="flex items-center gap-3">
      <UserAvatar />

      <div>
        <h2 className="font-semibold">Alex Morgan</h2>
        <p className="text-sm text-gray-500">
          Software Engineer
        </p>
      </div>
    </div>
  );
}
```

Here:

* `UserProfile` is the parent.
* `UserAvatar` is a child.
* The parent controls where the child appears.

This creates a clear component hierarchy.

# 🗁 The children Prop

React provides a special prop called `children`.

It represents the content placed between a component's opening and closing tags.

Example:

```tsx
function Card({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="rounded-xl border p-5 shadow-sm">
      {children}
    </div>
  );
}
```

Usage:

```tsx
<Card>
  <h2 className="text-xl font-semibold">
    Account Information
  </h2>

  <p className="mt-2 text-gray-600">
    Manage your account settings.
  </p>
</Card>
```

The `Card` component controls the outer structure, while the consumer controls its internal content.

This is one of the most common composition patterns in React.

# 🗁 Composition with Multiple Regions

Some components need more than one content area.

For example, a page layout may contain a header, sidebar, and main content.

Instead of hardcoding every region, accept them as separate props.

```tsx
type PageLayoutProps = {
  header: React.ReactNode;
  sidebar: React.ReactNode;
  children: React.ReactNode;
};

function PageLayout({
  header,
  sidebar,
  children,
}: PageLayoutProps) {
  return (
    <div>
      <header>{header}</header>

      <div className="flex">
        <aside>{sidebar}</aside>

        <main className="flex-1">
          {children}
        </main>
      </div>
    </div>
  );
}
```

Usage:

```tsx
<PageLayout
  header={<h1>My Application</h1>}
  sidebar={<nav>Dashboard | Settings</nav>}
>
  <h2>Welcome Back</h2>
  <p>Your dashboard content goes here.</p>
</PageLayout>
```

This approach is sometimes called named slots or slot-based composition.

Each prop represents a specific content region.

# 🗁 Composition with Named Components

For more complex interfaces, a component can expose several related subcomponents.

Consider a card with a header, content area, and footer.

```tsx
type CardSectionProps = {
  children: React.ReactNode;
};

function Card({ children }: CardSectionProps) {
  return (
    <article className="rounded-xl border bg-white shadow-sm">
      {children}
    </article>
  );
}

function CardHeader({ children }: CardSectionProps) {
  return (
    <header className="border-b p-4">
      {children}
    </header>
  );
}

function CardContent({ children }: CardSectionProps) {
  return <div className="p-4">{children}</div>;
}

function CardFooter({ children }: CardSectionProps) {
  return (
    <footer className="border-t p-4">
      {children}
    </footer>
  );
}
```

Usage:

```tsx
<Card>
  <CardHeader>
    <h2 className="font-semibold">Subscription</h2>
  </CardHeader>

  <CardContent>
    <p>Your current plan is Professional.</p>
  </CardContent>

  <CardFooter>
    <button type="button">Manage Plan</button>
  </CardFooter>
</Card>
```

These components can also be exposed through a compound API such as `Card.Header` and `Card.Content`, if that convention suits the library.

# 🗁 Compound Components Pattern

Compound components are a composition pattern in which multiple related components work together to provide one larger interface.

A common example is a tab system.

Its API might look like:

```tsx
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
    Profile content
  </Tabs.Content>

  <Tabs.Content value="settings">
    Settings content
  </Tabs.Content>
</Tabs>
```

Each subcomponent has a specific responsibility:

* `Tabs` manages shared tab state.
* `Tabs.List` groups the tab controls.
* `Tabs.Trigger` represents an individual tab.
* `Tabs.Content` displays the corresponding panel.

Compound components often use React Context to share state between their parts.

This pattern is useful when several components need to coordinate behavior while allowing consumers to control their arrangement.

# 🗁 Composition with React Context

React Context allows components to access shared information without passing props through every intermediate component.

This is especially useful for compound components.

The following example implements a simplified accordion.

```tsx
import {
  createContext,
  useContext,
  useState,
} from "react";

type AccordionContextValue = {
  open: boolean;
  toggle: () => void;
};

const AccordionContext =
  createContext<AccordionContextValue | null>(null);

function useAccordion() {
  const context = useContext(AccordionContext);

  if (!context) {
    throw new Error(
      "Accordion components must be used inside Accordion."
    );
  }

  return context;
}

function Accordion({
  children,
}: {
  children: React.ReactNode;
}) {
  const [open, setOpen] = useState(false);

  function toggle() {
    setOpen((current) => !current);
  }

  return (
    <AccordionContext.Provider value={{ open, toggle }}>
      <section>{children}</section>
    </AccordionContext.Provider>
  );
}

function AccordionTrigger({
  children,
}: {
  children: React.ReactNode;
}) {
  const { open, toggle } = useAccordion();

  return (
    <button
      type="button"
      aria-expanded={open}
      onClick={toggle}
    >
      {children}
    </button>
  );
}

function AccordionContent({
  children,
}: {
  children: React.ReactNode;
}) {
  const { open } = useAccordion();

  if (!open) {
    return null;
  }

  return <div>{children}</div>;
}
```

Usage:

```tsx
<Accordion>
  <AccordionTrigger>
    What is React?
  </AccordionTrigger>

  <AccordionContent>
    React is a JavaScript library for building user interfaces.
  </AccordionContent>
</Accordion>
```

This example demonstrates shared state between related components.

A production accordion may need additional behavior, such as keyboard navigation, controlled state, multiple open sections, and accessible relationships between triggers and panels.

# 🗁 Composition vs Inheritance

Inheritance is a common object-oriented programming technique where one class derives behavior from another.

React generally favors composition over inheritance for building reusable UI structures.

**Inheritance-style thinking:**

```text
BaseButton
├── PrimaryButton
├── SecondaryButton
└── DangerButton
```

**Composition-style thinking:**

```tsx
<Button variant="primary">
  Save
</Button>

<Button variant="secondary">
  Cancel
</Button>

<Button variant="danger">
  Delete
</Button>
```

Composition allows developers to combine components and customize their content without creating deep inheritance hierarchies.

React does not prohibit JavaScript class inheritance, but inheritance is rarely the best tool for composing UI behavior.

# 🗁 Composition vs Configuration

These approaches solve related but different problems.

**Configuration-based components**

Consumers customize behavior through props.

```tsx
<Modal
  title="Confirm Action"
  showFooter
  showCloseButton
  confirmText="Continue"
  cancelText="Cancel"
/>
```

**Composition-based components**

Consumers provide the actual content and structure.

```tsx
<Modal>
  <Modal.Header>
    <h2>Confirm Action</h2>
  </Modal.Header>

  <Modal.Body>
    Are you sure you want to continue?
  </Modal.Body>

  <Modal.Footer>
    <button type="button">Cancel</button>
    <button type="button">Continue</button>
  </Modal.Footer>
</Modal>
```

| Configuration | Composition |
| --- | --- |
| Uses props to control predefined behavior | Uses components and children to define structure |
| Convenient for simple variations | Flexible for complex layouts |
| Can become difficult with excessive props | Can become difficult with excessive nesting |
| Good for fixed component structures | Good for customizable component structures |

Neither approach is universally better. Choose according to the component's requirements.

# 🗁 Render Props Pattern

A render prop is a function passed to a component that determines what content should be rendered.

This pattern provides flexibility by allowing consumers to control rendering while a component manages some shared behavior or data.

Example:

```tsx
type DataProviderProps<T> = {
  data: T;
  children: (data: T) => React.ReactNode;
};

function DataProvider<T>({
  data,
  children,
}: DataProviderProps<T>) {
  return <>{children(data)}</>;
}
```

Usage:

```tsx
<DataProvider data={{ name: "Alex", role: "Developer" }}>
  {(user) => (
    <div>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </div>
  )}
</DataProvider>
```

Render props were historically common for sharing component behavior.

Today, custom hooks often provide a simpler alternative when the shared behavior does not need to control rendering.

Render props remain useful when consumers need explicit control over the rendered output.

# 🗁 Higher-Order Components

A Higher-Order Component (HOC) is a function that accepts a component and returns an enhanced component.

General structure:

```tsx
function withFeature<P extends object>(
  Component: React.ComponentType<P>
) {
  return function EnhancedComponent(props: P) {
    return (
      <div className="enhanced">
        <Component {...props} />
      </div>
    );
  };
}
```

Usage:

```tsx
function UserProfile() {
  return <h2>User Profile</h2>;
}

const EnhancedUserProfile = withFeature(UserProfile);
```

HOCs have been used for concerns such as:

* Authentication checks.
* Logging.
* Shared subscriptions.
* Component enhancement.

However, custom hooks and composition are often simpler choices in modern React applications.

HOCs remain relevant in some existing codebases and libraries.

# 🗁 Avoid Prop Drilling Through Better Composition

Prop drilling occurs when data is passed through several intermediate components that do not need the data themselves.

Example:

```text
App
└── Dashboard
    └── Sidebar
        └── UserMenu
            └── UserAvatar
```

If only `UserAvatar` needs user information, passing that information through every intermediate component may create unnecessary coupling.

Possible solutions include:

* Component composition.
* React Context.
* Moving the relevant state closer to the consumer.
* An appropriate shared-state system.

For example, a parent can compose the avatar directly into a component that controls its position:

```tsx
function UserMenu({
  avatar,
}: {
  avatar: React.ReactNode;
}) {
  return (
    <div className="flex items-center gap-3">
      {avatar}
      <button type="button">Account</button>
    </div>
  );
}
```

Usage:

```tsx
<UserMenu
  avatar={<UserAvatar name="Alex" />}
/>
```

The `UserMenu` does not need to know how the avatar obtains its data.

# 🗁 Composition in Layout Components

Composition is particularly useful for reusable layouts.

Example:

```tsx
type DashboardLayoutProps = {
  header: React.ReactNode;
  sidebar: React.ReactNode;
  children: React.ReactNode;
};

function DashboardLayout({
  header,
  sidebar,
  children,
}: DashboardLayoutProps) {
  return (
    <div className="min-h-screen">
      <div>{header}</div>

      <div className="flex">
        <aside className="w-64 shrink-0">
          {sidebar}
        </aside>

        <main className="min-w-0 flex-1 p-6">
          {children}
        </main>
      </div>
    </div>
  );
}
```

Usage:

```tsx
<DashboardLayout
  header={<Header />}
  sidebar={<Sidebar />}
>
  <DashboardPage />
</DashboardLayout>
```

This layout can be reused across multiple dashboard pages while each page supplies its own content.

# 🗁 Composition in Feature-Based Architecture

Composition is not limited to individual components.

Entire application features can be composed from smaller feature-level components.

Example:

```text
ProductManagementPage
├── ProductPageHeader
├── ProductToolbar
│   ├── SearchInput
│   └── FilterDropdown
├── ProductList
│   └── ProductCard
└── ProductPagination
```

The page coordinates the overall feature.

Smaller components handle individual interface responsibilities.

This approach makes large applications easier to develop and maintain.

# 🗁 When to Use Composition

Composition is particularly useful when:

* A component has multiple customizable regions.
* Several components share related state.
* A layout must support different content.
* Components need to be assembled in different combinations.
* A component's API is becoming overloaded with configuration props.
* Different features need to reuse the same building blocks.

Avoid adding composition layers when a simple component with a few props already solves the problem clearly.

# 🗁 Common Composition Mistakes

| Mistake | Better Approach |
| --- | --- |
| Creating unnecessarily deep component trees | Keep component boundaries meaningful |
| Passing too many unrelated props | Use composition or a more focused API |
| Building one component with every possible feature | Divide responsibilities |
| Using Context for every interaction | Use local state when possible |
| Creating compound components without a real need | Start with simple components |
| Overusing render props | Consider custom hooks |
| Overusing HOCs for simple behavior | Prefer composition and hooks |
| Making every component highly configurable | Support actual use cases |
| Hiding important component dependencies | Keep APIs explicit |

# 🗁 Practical Exercise: Build a Reusable Modal

Create a modal using composition.

Required structure:

```text
Modal
├── ModalHeader
├── ModalBody
└── ModalFooter
```

Example usage:

```tsx
<Modal>
  <Modal.Header>
    <h2>Delete Project</h2>
  </Modal.Header>

  <Modal.Body>
    This action cannot be undone.
  </Modal.Body>

  <Modal.Footer>
    <button type="button">Cancel</button>
    <button type="button">Delete</button>
  </Modal.Footer>
</Modal>
```

Tasks:

* Implement the modal container.
* Create the header, body, and footer components.
* Support flexible content through `children`.
* Share modal state where necessary.
* Implement close behavior.
* Add keyboard interaction and focus management.
* Ensure the dialog is accessible.

# 🗁 Practical Exercise: Build a Compound Tabs Component

Create a reusable tab system.

Required API:

```tsx
<Tabs defaultValue="overview">
  <Tabs.List>
    <Tabs.Trigger value="overview">
      Overview
    </Tabs.Trigger>

    <Tabs.Trigger value="settings">
      Settings
    </Tabs.Trigger>
  </Tabs.List>

  <Tabs.Content value="overview">
    Overview content
  </Tabs.Content>

  <Tabs.Content value="settings">
    Settings content
  </Tabs.Content>
</Tabs>
```

Tasks:

* Manage the selected tab.
* Share state using Context.
* Support keyboard navigation.
* Add appropriate ARIA attributes.
* Display only the selected panel.
* Consider controlled and uncontrolled usage.

# 🗁 Key Takeaways

* Composition builds complex interfaces from smaller components.
* `children` is the foundation of many React composition patterns.
* Named content props support flexible component regions.
* Compound components coordinate related UI elements.
* React Context can share state across compound components.
* React generally favors composition over inheritance.
* Configuration and composition solve different component design problems.
* Render props and Higher-Order Components are useful patterns, although hooks often provide simpler alternatives.
* Composition can reduce prop drilling and unnecessary coupling.
* Use composition when it makes component APIs clearer, not simply to increase abstraction.
