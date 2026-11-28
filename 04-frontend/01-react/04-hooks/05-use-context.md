# React useContext Hook

The `useContext` Hook allows function components to read and subscribe to values provided by a React Context.

Context provides a way to share data across multiple components without manually passing props through every intermediate component.

It is commonly used for application-wide or shared information such as:

* Authentication information.
* Current user data.
* Theme preferences.
* Language settings.
* Application configuration.
* Shopping cart information.
* Shared UI preferences.

`useContext` works with the React Context API and helps components access shared values from a context provider.

# 🗁 What Is useContext?

`useContext` is a built-in React Hook that reads the value of a Context object.

**Syntax:**

```jsx
const value = useContext(SomeContext);
```

Where:

| Part | Description |
| --- | --- |
| `useContext` | React Hook used to read context |
| `SomeContext` | Context object created with `createContext` |
| `value` | Current context value available to the component |

**Example:**

```jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

function App() {
  return <ThemeDisplay />;
}

function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  return <h1>Current theme: {theme}</h1>;
}

export default App;
```

Output:

```text
Current theme: light
```

The component reads the default context value because no matching provider exists above it.

# 🗁 Why useContext Is Needed

In React, data is commonly passed from parent components to child components through props.

This is called prop drilling when data must pass through several intermediate components that do not directly need it.

**Example without Context:**

```jsx
function App() {
  const user = {
    name: "Alice",
    role: "Admin",
  };

  return <Dashboard user={user} />;
}

function Dashboard({ user }) {
  return <Profile user={user} />;
}

function Profile({ user }) {
  return <UserInfo user={user} />;
}

function UserInfo({ user }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </div>
  );
}
```

The `user` object passes through multiple components.

In larger applications, this can make component interfaces unnecessarily complicated.

**Using Context:**

```jsx
import { createContext, useContext } from "react";

const UserContext = createContext(null);

function App() {
  const user = {
    name: "Alice",
    role: "Admin",
  };

  return (
    <UserContext.Provider value={user}>
      <Dashboard />
    </UserContext.Provider>
  );
}

function Dashboard() {
  return <Profile />;
}

function Profile() {
  return <UserInfo />;
}

function UserInfo() {
  const user = useContext(UserContext);

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </div>
  );
}
```

Now `UserInfo` reads the user directly from Context.

The intermediate components do not need to receive or forward the user prop.

# 🗁 Creating a Context

React provides the `createContext` function to create a Context object.

**Syntax:**

```jsx
const MyContext = createContext(defaultValue);
```

The default value is used when a component has no matching provider above it in the component tree.

**Example:**

```jsx
import { createContext } from "react";

const ThemeContext = createContext("light");
```

The Context object exposes:

* `Provider` — provides a value to descendant components.
* `Consumer` — an older way to read context values.

Modern function components generally use `useContext` rather than `Consumer`.

# 🗁 Providing Context Values

A Context provider makes a value available to components inside its subtree.

**Example:**

```jsx
import { createContext } from "react";

const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Dashboard />
    </ThemeContext.Provider>
  );
}
```

The `value` prop determines the context value provided to descendants.

Every descendant that reads this Context receives the closest matching provider's value.

# 🗁 Consuming Context With useContext

A component can read a Context value by calling `useContext`.

**Example:**

```jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  return <h1>Theme: {theme}</h1>;
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <ThemeDisplay />
    </ThemeContext.Provider>
  );
}
```

Output:

```text
Theme: dark
```

The component reads the value from the nearest matching provider above it.

# 🗁 Understanding Provider Scope

A provider makes its value available only to components inside its subtree.

**Example:**

```jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  return <p>Theme: {theme}</p>;
}

function App() {
  return (
    <>
      <ThemeDisplay />

      <ThemeContext.Provider value="dark">
        <ThemeDisplay />
      </ThemeContext.Provider>
    </>
  );
}
```

Output:

```text
Theme: light
Theme: dark
```

The first component uses the default value.

The second component receives the value from its provider.

A provider does not affect components rendered outside its subtree.

# 🗁 Updating Context Values

Context itself does not provide a dedicated state update function.

A common pattern is to combine Context with `useState`.

The provider owns the state and exposes both the current value and its setter.

**Example: Theme Context**

```jsx
import {
  createContext,
  useContext,
  useState,
} from "react";

const ThemeContext = createContext(null);

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Dashboard />
    </ThemeContext.Provider>
  );
}

function Dashboard() {
  return (
    <div>
      <ThemeDisplay />
      <ThemeToggle />
    </div>
  );
}

function ThemeDisplay() {
  const { theme } = useContext(ThemeContext);

  return <h2>Current theme: {theme}</h2>;
}

function ThemeToggle() {
  const { setTheme } = useContext(ThemeContext);

  return (
    <button
      onClick={() =>
        setTheme((previousTheme) =>
          previousTheme === "light" ? "dark" : "light"
        )
      }
    >
      Toggle Theme
    </button>
  );
}
```

How it works:

* The provider owns the theme state.
* The provider exposes the current theme and its setter.
* Descendant components consume the Context.
* Calling the setter updates the provider's state.
* React renders affected consumers with the updated Context value.

# 🗁 Context With useReducer

For more complex shared state, Context can be combined with `useReducer`.

This separates state transition logic from the components that consume it.

**Example:**

```jsx
import {
  createContext,
  useContext,
  useReducer,
} from "react";

const CounterContext = createContext(null);

function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return {
        count: state.count + 1,
      };

    case "decrement":
      return {
        count: state.count - 1,
      };

    case "reset":
      return {
        count: 0,
      };

    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function CounterProvider({ children }) {
  const [state, dispatch] = useReducer(counterReducer, {
    count: 0,
  });

  return (
    <CounterContext.Provider value={{ state, dispatch }}>
      {children}
    </CounterContext.Provider>
  );
}

function CounterDisplay() {
  const { state } = useContext(CounterContext);

  return <h2>Count: {state.count}</h2>;
}

function CounterControls() {
  const { dispatch } = useContext(CounterContext);

  return (
    <div>
      <button onClick={() => dispatch({ type: "increment" })}>
        Increment
      </button>

      <button onClick={() => dispatch({ type: "decrement" })}>
        Decrement
      </button>

      <button onClick={() => dispatch({ type: "reset" })}>
        Reset
      </button>
    </div>
  );
}

function App() {
  return (
    <CounterProvider>
      <CounterDisplay />
      <CounterControls />
    </CounterProvider>
  );
}

export default App;
```

The reducer manages state transitions, while Context distributes the state and dispatch function.

# 🗁 Multiple Contexts

An application can use multiple Context objects for different responsibilities.

For example:

* ThemeContext.
* AuthContext.
* LanguageContext.
* SettingsContext.

**Example:**

```jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");
const LanguageContext = createContext("en");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <LanguageContext.Provider value="bn">
        <Dashboard />
      </LanguageContext.Provider>
    </ThemeContext.Provider>
  );
}

function Dashboard() {
  const theme = useContext(ThemeContext);
  const language = useContext(LanguageContext);

  return (
    <div>
      <p>Theme: {theme}</p>
      <p>Language: {language}</p>
    </div>
  );
}
```

Each Context manages a separate value.

Keeping unrelated responsibilities in separate Context objects can improve maintainability.

# 🗁 Nested Providers

A Context can have multiple providers in different parts of the component tree.

When a component reads a Context, React uses the closest matching provider above that component.

**Example:**

```jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  return <p>{theme}</p>;
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <ThemeDisplay />

      <ThemeContext.Provider value="blue">
        <ThemeDisplay />
      </ThemeContext.Provider>
    </ThemeContext.Provider>
  );
}
```

Output:

```text
dark
blue
```

The inner provider overrides the outer provider's value for its own subtree.

# 🗁 Context Default Values

The default value passed to `createContext` is a fallback.

It is used only when there is no matching provider above the consumer.

**Example:**

```jsx
const UserContext = createContext("Guest");
```

If a component does not have a matching provider, `useContext(UserContext)` returns `"Guest"`.

A provider with `value={undefined}` does not cause React to fall back to the default value.

Instead, consumers receive `undefined`.

**Important:** The default value is not automatically updated when the provider's value changes.

# 🗁 Custom Context Hooks

A custom Hook can encapsulate Context consumption and provide a cleaner API.

It can also enforce that a component must be rendered inside the appropriate provider.

**Example:**

```jsx
import {
  createContext,
  useContext,
  useState,
} from "react";

const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  function login(userData) {
    setUser(userData);
  }

  function logout() {
    setUser(null);
  }

  return (
    <AuthContext.Provider
      value={{
        user,
        login,
        logout,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  const context = useContext(AuthContext);

  if (context === null) {
    throw new Error(
      "useAuth must be used inside AuthProvider"
    );
  }

  return context;
}
```

A component can consume authentication functionality through the custom Hook:

```jsx
function UserProfile() {
  const { user, logout } = useAuth();

  if (!user) {
    return <p>Please log in.</p>;
  }

  return (
    <div>
      <h2>{user.name}</h2>

      <button onClick={logout}>
        Logout
      </button>
    </div>
  );
}
```

This pattern provides:

* A consistent Context API.
* Centralized access logic.
* Better error messages.
* Cleaner component implementations.
* Easier future refactoring.

# 🗁 Context Value and Re-rendering

When a provider receives a different `value`, React updates the Context consumers that read that Context.

React compares the previous and next provider values using `Object.is`.

**Example:**

```jsx
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}
```

The expression:

```jsx
{ theme, setTheme }
```

creates a new object whenever the provider renders.

Even if `theme` has not changed, the new object has a different identity.

This can cause Context consumers to receive an update unnecessarily.

One optimization is to memoize the provider value.

```jsx
import {
  createContext,
  useMemo,
  useState,
} from "react";

const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  const value = useMemo(() => ({
    theme,
    setTheme,
  }), [theme]);

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

Now the Context value retains its object identity when `theme` has not changed.

Memoization is an optimization, not a correctness requirement.

# 🗁 Context Performance Considerations

Context is convenient, but it is not automatically an ideal solution for every shared state requirement.

Important considerations include:

**Broad consumer updates**

When a Context value changes, components consuming that Context are updated even if they only use a particular property that did not change.

**Large Context objects**

Putting unrelated values into one large Context can cause unnecessary consumer updates.

**Frequently changing values**

Rapidly changing values may make Context less suitable as the only state distribution mechanism.

**Provider value identity**

Creating new objects and functions during every provider render can cause avoidable Context updates.

**Optimization strategies**

* Split unrelated Context responsibilities.
* Keep providers close to the components that need them.
* Memoize provider values when useful.
* Separate frequently changing state from relatively stable values.
* Consider a dedicated state management library when application requirements become more complex.

# 🗁 Context vs Props

Context and props are both ways to provide data to components.

They solve different problems.

| Feature | Props | Context |
| --- | --- | --- |
| Data flow | Explicit parent-to-child | Provider-to-descendant |
| Best for | Component-specific inputs | Shared descendant data |
| Prop drilling | May occur | Helps avoid it |
| Reusability | Makes dependencies explicit | Can introduce hidden dependencies |
| Scope | Direct component relationship | Provider subtree |

Props should remain the default approach for ordinary component communication.

Use Context when multiple descendants need access to the same information.

# 🗁 Context vs Global State Management

Context is a data distribution mechanism.

It allows components to access values provided higher in the component tree.

It does not automatically provide every feature of a dedicated state management solution.

| Feature | React Context | Dedicated state management |
| --- | --- | --- |
| Shared values | Yes | Yes |
| State updates | Through state or reducers | Depends on the library |
| Selective subscriptions | Limited with standard Context | Often supported |
| Built-in caching | No | Depends on the solution |
| DevTools | React DevTools | Often dedicated DevTools |
| Middleware | Not built in | May be available |
| Complex state workflows | Possible, but manual | Often better supported |

Context can be sufficient for many applications.

Libraries such as Redux Toolkit, Zustand, and Jotai provide additional capabilities when application requirements justify them.

# 🗁 React 19 Context Provider Syntax

React 19 supports rendering a Context object directly as a provider.

**Traditional syntax:**

```jsx
<ThemeContext.Provider value="dark">
  <Dashboard />
</ThemeContext.Provider>
```

**React 19 syntax:**

```jsx
<ThemeContext value="dark">
  <Dashboard />
</ThemeContext>
```

Both approaches provide a Context value to descendants.

The traditional `.Provider` syntax remains valid and is useful for compatibility with older React versions.

# 🗁 Common useContext Mistakes

**Forgetting the provider**

A component may receive the default Context value instead of the expected application value.

**Using a provider below the consumer**

A provider only affects components inside its subtree.

**Expecting default values to update**

The default value is a fallback, not a state container.

**Passing unstable provider values**

Creating new objects or functions unnecessarily can trigger additional consumer updates.

**Putting all application state into one Context**

Unrelated state responsibilities are often easier to maintain separately.

**Using Context for every component interaction**

Props are often simpler for direct parent-child communication.

**Ignoring provider scope**

A component cannot read a provider that is rendered below it.

**Assuming Context replaces state management**

Context distributes values; another mechanism must manage changing state.

# 🗁 Best Practices

* Use Context for values shared by multiple descendants.
* Prefer props for direct component communication.
* Create separate Context objects for unrelated responsibilities.
* Keep provider components focused.
* Create custom Hooks for Context consumption when useful.
* Validate that required providers exist.
* Avoid unnecessarily large Context values.
* Optimize provider value identity when profiling shows a benefit.
* Avoid placing high-frequency state updates into broad Context providers without considering performance.
* Use dedicated state management tools when the application requires more advanced capabilities.

# 🗁 Practical Exercises

**Exercise: Theme Context**

Create a ThemeContext that supports light and dark themes.

Allow users to switch themes from different components.

**Exercise: Authentication Context**

Create an AuthContext that provides:

* Current user.
* Login function.
* Logout function.
* Authentication status.

Consume it from a navigation component and a profile component.

**Exercise: Language Context**

Create a LanguageContext that switches between English and Bangla.

Update text in multiple components using the selected language.

**Exercise: Multiple Contexts**

Create separate contexts for theme, authentication, and language.

Combine them inside an application provider hierarchy.

**Exercise: Custom Context Hook**

Create a custom `useAuth` Hook.

Make it throw a descriptive error when used outside its provider.

**Exercise: Reducer With Context**

Build a shared shopping cart using `useReducer` and Context.

Support adding, removing, and updating product quantities.

**Exercise: Performance Analysis**

Create a provider that exposes an object value.

Observe consumer updates when the provider renders.

Use `useMemo` where appropriate and compare the behavior.

# 🗁 Key Takeaways

* `useContext` reads values from a React Context.
* Context helps avoid unnecessary prop drilling.
* `createContext` creates a Context object.
* Providers distribute values to descendant components.
* Consumers receive the closest matching provider value.
* Context default values are fallbacks when no matching provider exists.
* Context can be combined with `useState` or `useReducer`.
* Custom Hooks can simplify Context consumption.
* Context updates can trigger consumer re-renders.
* Memoization and Context separation can help optimize performance.
* Props remain useful for direct component communication.
* Context distributes shared data but does not replace every state management solution.
