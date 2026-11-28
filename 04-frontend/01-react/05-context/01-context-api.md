# React Context API

The React Context API provides a mechanism for sharing data across a component tree without manually passing props through every intermediate component.

It is particularly useful when multiple components need access to the same information, such as authentication state, application themes, language preferences, or shared configuration.

Context helps reduce prop drilling and provides a built-in way to distribute shared values throughout a React application.

# 🗁 What Is Context API?

Context is a React feature that allows components to read values from a distant parent without explicitly receiving those values through props at every level.

Normally, data flows from parent components to child components through props.

Consider this component hierarchy:

```text
App
 └── Dashboard
      └── Sidebar
           └── UserProfile
                └── Avatar
```

Suppose `App` owns the authenticated user's information, but `Avatar` needs to display the user's profile picture.

Without Context, every intermediate component must receive and forward the user data.

This is called prop drilling.

Context allows `Avatar` to access the shared user information directly from a provider higher in the component tree.

# 🗁 Why Context API?

As applications grow, passing the same props through multiple component layers becomes difficult to maintain.

Context helps solve this problem.

Common use cases include:

* Authentication information.
* Current application theme.
* Language and localization settings.
* User preferences.
* Shared application configuration.
* Feature flags.
* Shopping cart information.
* Application-wide state that several components need.

Context is most useful when information is needed by multiple components at different levels of a component tree.

# 🗁 Understanding Prop Drilling

Prop drilling happens when a component passes data through intermediate components that do not actually need that data.

Example without Context:

```jsx
function App() {
  const user = {
    name: "Muhammad",
    role: "Developer"
  };

  return <Dashboard user={user} />;
}

function Dashboard({ user }) {
  return <Sidebar user={user} />;
}

function Sidebar({ user }) {
  return <UserProfile user={user} />;
}

function UserProfile({ user }) {
  return <Avatar user={user} />;
}

function Avatar({ user }) {
  return <h2>{user.name}</h2>;
}
```

Only `Avatar` needs the user information, but every intermediate component must receive and forward it.

This creates unnecessary dependencies between components.

Context can eliminate this forwarding chain.

# 🗁 Creating Context

React provides the `createContext` function to create a Context object.

```jsx
import { createContext } from "react";

const UserContext = createContext(null);
```

The function accepts an optional default value.

The returned Context object provides:

* `Provider`: Makes a value available to descendant components.
* `Consumer`: An older API for reading Context values. Modern components generally use `useContext`.

In modern React, the Context object can be used directly as a provider in React 19 and later.

# 🗁 Understanding Default Values

The default value is returned when a component reads a Context without a matching provider above it.

Example:

```jsx
import {
  createContext,
  useContext
} from "react";

const ThemeContext = createContext("light");

function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  return <h2>Current theme: {theme}</h2>;
}
```

If `ThemeDisplay` is rendered without a matching provider, it receives `"light"`.

The default value is a fallback, not automatically shared mutable state.

For example:

```jsx
const UserContext = createContext(null);
```

Here, `null` indicates that no provider value is available.

Choosing an appropriate default value is important because it determines what consumers receive outside a provider.

# 🗁 Providing Context Values

A provider makes a value available to components beneath it.

React 19 introduced a shorter provider syntax:

```jsx
<UserContext value={user}>
  <Dashboard />
</UserContext>
```

The traditional `.Provider` syntax remains supported:

```jsx
<UserContext.Provider value={user}>
  <Dashboard />
</UserContext.Provider>
```

Both approaches provide the same Context value.

For applications supporting React versions before React 19, use `.Provider`.

Example:

```jsx
import { createContext } from "react";

export const UserContext = createContext(null);

function App() {
  const user = {
    name: "Muhammad",
    role: "Developer"
  };

  return (
    <UserContext.Provider value={user}>
      <Dashboard />
    </UserContext.Provider>
  );
}
```

Every descendant of the provider can access the supplied user object.

# 🗁 Consuming Context with useContext

The `useContext` Hook reads the nearest matching provider value.

Syntax:

```jsx
const value = useContext(SomeContext);
```

Example:

```jsx
import { useContext } from "react";
import { UserContext } from "./UserContext";

function UserProfile() {
  const user = useContext(UserContext);

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </div>
  );
}
```

The component does not need to receive `user` through props.

It reads the value directly from the nearest `UserContext` provider.

# 🗁 Complete Context Example

Consider a simple application that shares user information.

**UserContext.jsx**

```jsx
import { createContext } from "react";

export const UserContext = createContext(null);
```

**App.jsx**

```jsx
import { UserContext } from "./UserContext";
import Dashboard from "./Dashboard";

function App() {
  const user = {
    name: "Muhammad",
    role: "Software Engineer"
  };

  return (
    <UserContext.Provider value={user}>
      <Dashboard />
    </UserContext.Provider>
  );
}

export default App;
```

**Dashboard.jsx**

```jsx
import UserProfile from "./UserProfile";

function Dashboard() {
  return (
    <main>
      <h1>Dashboard</h1>
      <UserProfile />
    </main>
  );
}

export default Dashboard;
```

**UserProfile.jsx**

```jsx
import { useContext } from "react";
import { UserContext } from "./UserContext";

function UserProfile() {
  const user = useContext(UserContext);

  return (
    <section>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </section>
  );
}

export default UserProfile;
```

Notice that `Dashboard` does not receive or forward the user information.

Only the component that needs the information consumes the Context.

# 🗁 Context Provider Placement

A Context provider should be placed at the level where its value is needed.

Example:

```jsx
function App() {
  return (
    <UserProvider>
      <Dashboard />
      <Settings />
    </UserProvider>
  );
}
```

Both `Dashboard` and `Settings` can access the shared user Context.

A provider can also wrap only a specific section:

```jsx
function App() {
  return (
    <main>
      <PublicPage />

      <UserProvider>
        <Dashboard />
        <Settings />
      </UserProvider>
    </main>
  );
}
```

Here, only components beneath `UserProvider` receive its value.

Provider placement determines the scope of shared data.

# 🗁 Nested Context Providers

React allows multiple providers to be nested.

This is useful when an application needs several independent shared values.

Example:

```jsx
function App() {
  return (
    <ThemeProvider>
      <AuthProvider>
        <LanguageProvider>
          <Dashboard />
        </LanguageProvider>
      </AuthProvider>
    </ThemeProvider>
  );
}
```

The Dashboard can consume all three Context values.

Each provider manages a separate concern:

* `ThemeProvider`: Application appearance.
* `AuthProvider`: Authentication information.
* `LanguageProvider`: Localization preferences.

Keep providers organized and avoid unnecessary nesting when a simpler structure is sufficient.

# 🗁 Nearest Provider Resolution

When multiple providers for the same Context exist, React uses the closest matching provider above the consuming component.

Example:

```jsx
const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Dashboard />
    </ThemeContext.Provider>
  );
}

function Dashboard() {
  return (
    <ThemeContext.Provider value="blue">
      <Settings />
    </ThemeContext.Provider>
  );
}

function Settings() {
  const theme = useContext(ThemeContext);

  return <h2>{theme}</h2>;
}
```

`Settings` receives `"blue"` because the nearest provider supplies that value.

This behavior makes Context useful for scoped overrides.

For example, a dashboard may use a dark theme while a specific embedded widget uses a different theme.

# 🗁 Context with Multiple Values

A Context value can be any JavaScript value.

It can contain:

* Strings.
* Numbers.
* Booleans.
* Arrays.
* Objects.
* Functions.
* Reducer dispatch functions.

Example:

```jsx
const AppContext = createContext(null);

function App() {
  const appData = {
    user: {
      name: "Muhammad"
    },
    theme: "dark",
    language: "en",
    isAuthenticated: true
  };

  return (
    <AppContext.Provider value={appData}>
      <Dashboard />
    </AppContext.Provider>
  );
}
```

Consumer:

```jsx
function Dashboard() {
  const app = useContext(AppContext);

  return (
    <div>
      <h2>{app.user.name}</h2>
      <p>{app.theme}</p>
      <p>{app.language}</p>
    </div>
  );
}
```

Although this works, combining unrelated application concerns into one large Context can create unnecessary re-rendering and maintenance problems.

Separate Contexts are often preferable when values have different responsibilities or update frequencies.

# 🗁 Updating Context Values

Context itself does not provide a state management mechanism.

To make Context values dynamic, combine it with a state Hook such as `useState`.

Example:

```jsx
import {
  createContext,
  useState
} from "react";

export const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  function toggleTheme() {
    setTheme(current =>
      current === "light" ? "dark" : "light"
    );
  }

  return (
    <ThemeContext.Provider
      value={{
        theme,
        toggleTheme
      }}
    >
      {children}
    </ThemeContext.Provider>
  );
}

export default ThemeProvider;
```

Consumer:

```jsx
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext";

function ThemeSwitcher() {
  const { theme, toggleTheme } =
    useContext(ThemeContext);

  return (
    <div>
      <p>Current theme: {theme}</p>

      <button onClick={toggleTheme}>
        Toggle Theme
      </button>
    </div>
  );
}
```

When `setTheme` updates the state, the provider renders again with the updated Context value.

Components consuming that Context receive the new value.

# 🗁 Context and State Management

Context and state management solve related but different problems.

Context distributes values through a component tree.

State Hooks manage changing data.

They are frequently combined:

```jsx
const [user, setUser] = useState(null);

return (
  <UserContext.Provider value={{ user, setUser }}>
    {children}
  </UserContext.Provider>
);
```

In this example:

* `useState` owns the user state.
* Context distributes the state and update function.
* Consumers can read and update the shared value.

For more complex state transitions, Context can be combined with `useReducer`.

# 🗁 Context and Component Reusability

Components that consume Context depend on that Context being available.

For example:

```jsx
function UserName() {
  const user = useContext(UserContext);

  return <h2>{user.name}</h2>;
}
```

This component cannot obtain its intended user value unless an appropriate provider exists.

To improve flexibility, components can sometimes receive data through props instead.

A useful design principle is to distinguish between:

* Components that need application-level shared state.
* Generic components that should remain independent of application-specific Context.

For example, a reusable `Avatar` component can accept a `src` prop rather than directly consuming authentication Context.

```jsx
function Avatar({ src, alt }) {
  return (
    <img
      src={src}
      alt={alt}
      width="48"
      height="48"
    />
  );
}
```

A Context-aware container can provide the required data:

```jsx
function UserAvatar() {
  const user = useContext(UserContext);

  return (
    <Avatar
      src={user.avatar}
      alt={user.name}
    />
  );
}
```

This keeps the generic component reusable.

# 🗁 Context API Limitations

Context is useful, but it is not a universal replacement for every state management solution.

Important limitations include:

* Consumers re-render when their consumed Context value changes.
* A large Context can cause unnecessary updates.
* Context does not automatically provide state persistence.
* Context does not automatically provide asynchronous data caching.
* Context does not replace server-state management.
* Complex application state can become difficult to organize.
* Deep provider nesting can reduce readability.
* Components become dependent on provider availability.

Context should be introduced when its benefits justify the additional shared dependency.

# 🗁 Context API Best Practices

* Create Contexts around clear responsibilities.
* Place providers as close as practical to their consumers.
* Use custom Hooks to encapsulate Context access.
* Separate unrelated Context values.
* Avoid putting frequently changing unrelated values into one Context.
* Use `useState` or `useReducer` to manage changing Context values.
* Provide meaningful default values.
* Use explicit errors when a required provider is missing.
* Keep generic reusable components independent of application-specific Context where practical.
* Avoid using Context merely to eliminate every prop.
* Use specialized state management or server-state tools when the requirements exceed Context's capabilities.

# 🗁 Practical Exercises

**Theme Context**

Create a theme system with:

* Light theme.
* Dark theme.
* Theme provider.
* Theme toggle.
* Components that consume the current theme.

**Authentication Context**

Create an authentication Context containing:

* Current user.
* Authentication status.
* Login function.
* Logout function.
* Loading state.

**Language Context**

Create a language provider supporting:

* English.
* Bengali.
* Language switching.
* Shared language access.
* Translated interface labels.

**Shopping Cart Context**

Create a cart system with:

* Shared cart items.
* Add item.
* Remove item.
* Update quantity.
* Calculate total.
* Display cart count in the navigation bar.

**Nested Context Exercise**

Create an application with:

* Global theme Context.
* Authentication Context.
* A dashboard with a nested theme provider.
* A widget that overrides the global theme.

Observe how the nearest provider determines the value received by each component.

# 🗁 Key Takeaways

* Context provides shared values to descendant components.
* It helps eliminate unnecessary prop drilling.
* `createContext` creates a Context object.
* Providers make values available to descendants.
* `useContext` reads the nearest matching provider value.
* Default values are used when no matching provider exists.
* Nested providers allow scoped Context values.
* Context can be combined with `useState` and `useReducer`.
* Context distributes state but does not independently manage state transitions.
* Large or frequently changing Context values can cause unnecessary rendering work.
* Custom Hooks make Context consumption cleaner and safer.

**Core principle:** Use Context to distribute shared values across a component tree, and use state management mechanisms to determine how those values change.
