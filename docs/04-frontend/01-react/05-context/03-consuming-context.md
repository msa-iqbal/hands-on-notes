# Consuming Context in React

Consuming Context means reading shared values from a React Context object inside a component.

React provides the `useContext` Hook as the primary way to access Context values.

It allows components to access data provided by an ancestor without receiving that data through props at every level of the component tree.

Understanding Context consumption is important for building reusable components, accessing shared application state, and organizing large React applications.

# 🗁 What Does Consuming Context Mean?

When a component reads a value from a Context provider, it is consuming that Context.

Consider this component hierarchy:

```text
App
 └── AuthProvider
      └── Dashboard
           └── Sidebar
                └── UserProfile
```

Suppose `AuthProvider` provides the authenticated user.

`UserProfile` can access that user directly through Context, even though `Dashboard` and `Sidebar` do not receive or forward the user as props.

This is Context consumption.

# 🗁 Using the useContext Hook

React provides `useContext` to read a Context value.

Syntax:

```jsx
const value = useContext(SomeContext);
```

The Hook accepts a Context object and returns the value from the nearest matching provider above the consuming component.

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

Because no provider exists above `ThemeDisplay`, the component receives the default value `"light"`.

# 🗁 Consuming Context from a Provider

A provider supplies the value that its descendant components can consume.

```jsx
import {
  createContext,
  useContext
} from "react";

const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <ThemeDisplay />
    </ThemeContext.Provider>
  );
}

function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  return <h2>{theme}</h2>;
}
```

The displayed value is `"dark"` because the nearest provider supplies that value.

The Context consumer does not need to know how the value was created or managed.

# 🗁 Consuming Object Values

Context can provide objects containing multiple related values.

Example:

```jsx
const UserContext = createContext(null);

function App() {
  const user = {
    name: "Muhammad",
    email: "user@example.com",
    role: "Software Engineer"
  };

  return (
    <UserContext.Provider value={user}>
      <UserProfile />
    </UserContext.Provider>
  );
}
```

Consume the object:

```jsx
function UserProfile() {
  const user = useContext(UserContext);

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <p>{user.role}</p>
    </div>
  );
}
```

You can access individual properties through object destructuring:

```jsx
function UserProfile() {
  const {
    name,
    email,
    role
  } = useContext(UserContext);

  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
      <p>{role}</p>
    </div>
  );
}
```

Destructuring makes components cleaner when they need only a few properties.

# 🗁 Consuming Multiple Contexts

A component can consume multiple Contexts using multiple `useContext` calls.

This is useful when a component depends on several independent application features.

Example:

```jsx
import { useContext } from "react";

function Dashboard() {
  const theme = useContext(ThemeContext);
  const user = useContext(UserContext);
  const language = useContext(LanguageContext);

  return (
    <main>
      <h1>Welcome, {user.name}</h1>
      <p>Theme: {theme}</p>
      <p>Language: {language}</p>
    </main>
  );
}
```

Each `useContext` call reads from its corresponding Context.

React resolves each value independently using the nearest matching provider.

# 🗁 Consuming Context Through Custom Hooks

Calling `useContext` directly in every component can create repetitive code.

A custom Hook can provide a consistent interface for accessing a Context.

Example:

**AuthContext.jsx**

```jsx
import {
  createContext,
  useContext
} from "react";

export const AuthContext = createContext(null);

export function useAuth() {
  const context = useContext(AuthContext);

  if (context === null) {
    throw new Error(
      "useAuth must be used within AuthProvider"
    );
  }

  return context;
}
```

**Component.jsx**

```jsx
import { useAuth } from "./AuthContext";

function UserProfile() {
  const {
    user,
    isAuthenticated
  } = useAuth();

  if (!isAuthenticated) {
    return <p>Please sign in.</p>;
  }

  return <h2>{user.name}</h2>;
}
```

The component does not need to import the Context object or handle missing-provider validation itself.

This approach improves consistency and makes future implementation changes easier.

# 🗁 Consuming Context with State Updates

Context can expose both shared state and functions for updating it.

Example:

```jsx
const CounterContext = createContext(null);

function CounterProvider({ children }) {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(current => current + 1);
  }

  function decrement() {
    setCount(current => current - 1);
  }

  return (
    <CounterContext.Provider
      value={{
        count,
        increment,
        decrement
      }}
    >
      {children}
    </CounterContext.Provider>
  );
}
```

Consume and update the shared state:

```jsx
function Counter() {
  const {
    count,
    increment,
    decrement
  } = useContext(CounterContext);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={increment}>
        Increment
      </button>

      <button onClick={decrement}>
        Decrement
      </button>
    </div>
  );
}
```

Multiple components consuming this Context can access the same shared counter state.

When one component updates the state, other consumers receive the updated Context value.

# 🗁 Consuming Reducer-Based Context

When a provider uses `useReducer`, consumers can access shared state and dispatch actions.

Example:

```jsx
const TodoStateContext = createContext(null);
const TodoDispatchContext = createContext(null);
```

A consumer that reads the state:

```jsx
function TodoList() {
  const todos = useContext(TodoStateContext);

  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>
          {todo.title}
        </li>
      ))}
    </ul>
  );
}
```

A consumer that dispatches an action:

```jsx
function AddTodoButton() {
  const dispatch = useContext(TodoDispatchContext);

  function addTodo() {
    dispatch({
      type: "add",
      payload: {
        id: crypto.randomUUID(),
        title: "Learn React Context"
      }
    });
  }

  return (
    <button onClick={addTodo}>
      Add Todo
    </button>
  );
}
```

Separating state and dispatch Contexts allows components to subscribe only to the Context they need.

# 🗁 Understanding the Nearest Provider

When multiple providers for the same Context exist, React reads the value from the nearest matching provider above the consumer.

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

`Settings` receives `"blue"` rather than `"dark"`.

This happens because the provider inside `Dashboard` is closer to `Settings`.

The outer provider remains available to other descendants that are not inside the nested provider.

# 🗁 Provider Scope and Context Consumption

A component can only consume values from providers above it in the rendered component tree.

Consider:

```jsx
function App() {
  return (
    <ThemeProvider>
      <Dashboard />
    </ThemeProvider>
  );
}
```

`Dashboard` and its descendants can consume the theme Context.

However, a component rendered outside `ThemeProvider` cannot access that provider's value.

An important detail is that a provider does not provide its value to the component that creates it through a wrapper.

Incorrect:

```jsx
function ThemeProvider() {
  const theme = useContext(ThemeContext);

  return (
    <ThemeContext.Provider value="dark">
      <Dashboard />
    </ThemeContext.Provider>
  );
}
```

The `useContext` call reads from a provider above `ThemeProvider`, not from the provider returned by the same component.

Correct:

```jsx
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("dark");

  return (
    <ThemeContext.Provider value={theme}>
      {children}
    </ThemeContext.Provider>
  );
}
```

If a component needs to consume the value it provides, place the consumer inside a descendant component.

# 🗁 Consuming Default Context Values

A Context default value is used when there is no matching provider above the consumer.

Example:

```jsx
const LanguageContext = createContext("en");

function LanguageDisplay() {
  const language = useContext(LanguageContext);

  return <p>Language: {language}</p>;
}
```

Without a provider, the value is `"en"`.

With a provider:

```jsx
<LanguageContext.Provider value="bn">
  <LanguageDisplay />
</LanguageContext.Provider>
```

The value becomes `"bn"`.

A common pattern is to use `null` as the default when a provider is required.

```jsx
const AuthContext = createContext(null);
```

Then validate access through a custom Hook:

```jsx
function useAuth() {
  const context = useContext(AuthContext);

  if (context === null) {
    throw new Error(
      "useAuth must be used within AuthProvider"
    );
  }

  return context;
}
```

This prevents consumers from silently operating without required provider configuration.

# 🗁 Consuming Context in Conditional UI

Context values can control which interface elements are displayed.

Example:

```jsx
function Navigation() {
  const { user, isAuthenticated } = useAuth();

  return (
    <nav>
      <a href="/">Home</a>

      {isAuthenticated ? (
        <>
          <span>Welcome, {user.name}</span>
          <button>Logout</button>
        </>
      ) : (
        <a href="/login">Login</a>
      )}
    </nav>
  );
}
```

Context makes shared application information accessible to components that need it.

For authentication interfaces, remember that hiding a button or page element is not a substitute for server-side authorization.

# 🗁 Context Updates and Re-rendering

When a provider receives a different `value`, React updates components consuming that Context.

Example:

```jsx
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={theme}>
      {children}
    </ThemeContext.Provider>
  );
}
```

A component consuming `ThemeContext` receives the updated value whenever `theme` changes.

Important behavior:

* Context consumers subscribe to their consumed Context.
* A changed provider value causes consumers to receive the new value.
* React compares previous and next Context values using `Object.is`.
* `memo` does not prevent a component from receiving updates to a Context it consumes.
* Components that do not consume the changed Context are not automatically subscribed to it.

For example:

```jsx
function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  console.log("ThemeDisplay rendered");

  return <h2>{theme}</h2>;
}
```

When the provider changes the theme, `ThemeDisplay` receives the new value.

# 🗁 Context Value Identity

Context values are compared by identity.

Consider:

```jsx
<SettingsContext.Provider
  value={{
    theme: "dark",
    language: "en"
  }}
>
  {children}
</SettingsContext.Provider>
```

A new object is created whenever the provider renders.

Even if the object's properties are unchanged, the new reference differs from the previous one.

This can cause consumers to receive unnecessary Context updates.

Memoize the value when appropriate:

```jsx
const value = useMemo(
  () => ({
    theme,
    language
  }),
  [theme, language]
);

return (
  <SettingsContext.Provider value={value}>
    {children}
  </SettingsContext.Provider>
);
```

This preserves the object reference while its dependencies remain unchanged.

Memoization is an optimization, not a requirement for Context to work correctly.

# 🗁 Context and React.memo

`React.memo` can prevent a component from rendering again when its props have not changed.

However, it does not block updates from Context consumed by that component.

Example:

```jsx
import {
  memo,
  useContext
} from "react";

const ThemeLabel = memo(function ThemeLabel() {
  const theme = useContext(ThemeContext);

  return <p>Theme: {theme}</p>;
});
```

Even though `ThemeLabel` is memoized, it receives updates when the consumed Context value changes.

This is expected behavior.

`React.memo` is primarily a performance optimization for prop-driven rendering, not a mechanism for freezing Context consumers.

# 🗁 Consuming Context in Large Components

A large component may consume several Contexts.

Although this is supported, too many shared dependencies can make the component difficult to maintain.

Instead of making every component aware of application-wide state, introduce container or feature components.

Example:

```jsx
function UserProfileContainer() {
  const { user } = useAuth();

  return (
    <UserProfile
      name={user.name}
      avatar={user.avatar}
    />
  );
}
```

The presentation component remains independent:

```jsx
function UserProfile({ name, avatar }) {
  return (
    <div>
      <img src={avatar} alt={name} />
      <h2>{name}</h2>
    </div>
  );
}
```

This separates application data access from presentation.

It also makes the presentation component easier to reuse and test.

# 🗁 Common Context Consumption Mistakes

**Using Context outside its provider**

The consumer receives the default value or fails when accessing an unexpected value.

Use custom Hooks to validate required providers.

**Expecting a provider to affect its own component**

A provider only affects descendant components, not the component that returns it.

**Assuming custom Hooks share state automatically**

Calling the same custom Hook in different components does not create shared state unless the Hook accesses a shared mechanism such as Context.

**Using the wrong provider value**

When providers are nested, the nearest matching provider determines the consumed value.

**Destructuring a missing Context value**

If Context defaults to `null`, directly destructuring it causes an error.

Validate the value before using it.

**Consuming too many unrelated Contexts**

This can create unnecessary coupling between components and application features.

**Assuming memoization blocks Context updates**

`React.memo` does not prevent updates caused by a consumed Context changing.

**Using Context for every prop**

Props are often simpler for local parent-child communication.

Context should solve a genuine shared-data requirement.

# 🗁 Best Practices

* Use `useContext` to read shared values.
* Keep Context consumption close to where the shared data is needed.
* Use custom Hooks to provide a consistent consumption interface.
* Validate required provider availability.
* Prefer focused Contexts with clear responsibilities.
* Use destructuring for readable access to object values.
* Understand nearest-provider resolution.
* Avoid unnecessarily large components that consume many unrelated Contexts.
* Separate data access from generic presentation components.
* Use `React.memo` and memoization only for their intended performance purposes.
* Remember that Context updates are based on provider value identity.
* Do not use Context as a replacement for props when data only needs to travel one or two component levels.

# 🗁 Practical Exercises

**Theme Consumption**

Create a theme Context and build:

* A navigation component.
* A theme switcher.
* A dashboard.
* A reusable themed card.

All components should consume the same theme.

**Authentication Consumption**

Create an authentication provider and build:

* A navigation bar.
* A user profile.
* A login button.
* A logout button.
* A conditional dashboard.

Each component should consume only the authentication information it needs.

**Multiple Contexts**

Create separate providers for:

* Theme.
* Authentication.
* Language.

Build a dashboard that consumes all three.

**Nested Providers**

Create a global theme provider and a nested provider for a specific dashboard widget.

Verify that each component receives the nearest matching value.

**Presentation Separation**

Build a Context-aware container and a generic presentation component.

Pass only the required values through props to the presentation component.

# 🗁 Key Takeaways

* Context consumption means reading a shared value from a Context object.
* `useContext` is the primary Hook for consuming Context.
* A component receives the value from its nearest matching provider.
* Default values are used when no matching provider exists.
* A component cannot consume the value from a provider it returns itself.
* Multiple Contexts can be consumed in the same component.
* Custom Hooks simplify Context consumption and validation.
* Context updates notify consumers when the provider value changes.
* `React.memo` does not block updates from consumed Context.
* Separating data access from presentation improves component reuse.

**Core principle:** Consume Context where shared data is genuinely needed, and keep components independent of application-specific state whenever possible.
