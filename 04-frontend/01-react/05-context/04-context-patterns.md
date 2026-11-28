# Context Patterns

Context patterns describe practical ways to organize and use React Context in real applications. They help determine where shared state belongs, how providers should be structured, how consumers should access shared values, and how to avoid unnecessary rendering and architectural complexity.

Context is most effective when it represents a clearly defined application concern rather than becoming a container for every piece of shared state.

# 🗁 Why Context Patterns Matter

Using Context is straightforward, but designing a maintainable Context architecture requires several decisions:

* Which parts of the application should share state?
* Where should each provider live?
* Should state and dispatch use separate contexts?
* When should Context work with `useReducer`?
* How should nested providers behave?
* How can unnecessary re-renders be reduced?
* When should an external state-management solution be preferred?

Without a consistent architecture, an application can gradually accumulate large providers, tightly coupled components, unnecessary dependencies, and difficult-to-test state management.

# 🗁 Organizing Context by Domain

A useful pattern is to organize Context around application domains or features.

For example, an application might have separate contexts for authentication, theme preferences, shopping cart data, and notifications.

```text
src/
├── app/
│   ├── App.jsx
│   └── providers/
│       └── AppProviders.jsx
│
├── features/
│   ├── auth/
│   │   ├── AuthContext.jsx
│   │   ├── AuthProvider.jsx
│   │   └── useAuth.js
│   │
│   ├── cart/
│   │   ├── CartContext.jsx
│   │   ├── CartProvider.jsx
│   │   └── useCart.js
│   │
│   └── notifications/
│       ├── NotificationContext.jsx
│       ├── NotificationProvider.jsx
│       └── useNotifications.js
│
└── shared/
    └── theme/
        ├── ThemeContext.jsx
        ├── ThemeProvider.jsx
        └── useTheme.js
```

Each feature owns its Context, provider, and public consumption API.

Common Context domains include:

| Context | Responsibility |
| --- | --- |
| AuthContext | Current user and authentication state |
| ThemeContext | Theme mode and appearance preferences |
| LocaleContext | Language and localization preferences |
| CartContext | Shopping cart state and operations |
| SettingsContext | Application-level user preferences |
| NotificationContext | Application notifications |
| PermissionsContext | Client-side permission information |

A Context should represent a meaningful shared concern. Avoid creating a Context for every small component state.

# 🗁 State and Dispatch Separation

When using Context with `useReducer`, state and dispatch can be provided through separate contexts.

This allows components that only dispatch actions to avoid subscribing to the state Context.

```jsx
import { createContext, useContext, useReducer } from "react";

const CartStateContext = createContext(null);
const CartDispatchContext = createContext(null);

const initialState = {
  items: [],
};

function cartReducer(state, action) {
  switch (action.type) {
    case "cart/item-added":
      return {
        ...state,
        items: [...state.items, action.payload],
      };

    case "cart/cleared":
      return {
        ...state,
        items: [],
      };

    default:
      return state;
  }
}

export function CartProvider({ children }) {
  const [state, dispatch] = useReducer(
    cartReducer,
    initialState
  );

  return (
    <CartStateContext.Provider value={state}>
      <CartDispatchContext.Provider value={dispatch}>
        {children}
      </CartDispatchContext.Provider>
    </CartStateContext.Provider>
  );
}

export function useCartState() {
  const context = useContext(CartStateContext);

  if (context === null) {
    throw new Error(
      "useCartState must be used inside CartProvider"
    );
  }

  return context;
}

export function useCartDispatch() {
  const context = useContext(CartDispatchContext);

  if (context === null) {
    throw new Error(
      "useCartDispatch must be used inside CartProvider"
    );
  }

  return context;
}
```

A component that only dispatches an action can consume the dispatch Context:

```jsx
function ClearCartButton() {
  const dispatch = useCartDispatch();

  return (
    <button
      onClick={() => dispatch({ type: "cart/cleared" })}
    >
      Clear cart
    </button>
  );
}
```

A component that displays cart data consumes the state Context:

```jsx
function CartSummary() {
  const cart = useCartState();

  return <p>Items: {cart.items.length}</p>;
}
```

**Important considerations:**

* Reducer dispatch functions have stable identity.
* A dispatch-only consumer does not subscribe to state changes through the state Context.
* State consumers still re-render when the state Context value changes.
* Splitting Context does not automatically prevent every unnecessary render.
* For simple state, separate contexts may introduce more complexity than value.

Use this pattern when state and action consumers are meaningfully different parts of the application.

# 🗁 Context with useReducer

`useReducer` is useful when shared state contains multiple related values and transitions.

For example, a shopping cart may support:

* Adding products.
* Removing products.
* Updating quantities.
* Applying discounts.
* Clearing the cart.
* Calculating totals.

Instead of exposing many unrelated state setters, define actions that represent meaningful operations.

```jsx
const initialState = {
  items: [],
  discount: 0,
};

function cartReducer(state, action) {
  switch (action.type) {
    case "cart/item-added":
      return {
        ...state,
        items: [...state.items, action.payload],
      };

    case "cart/item-removed":
      return {
        ...state,
        items: state.items.filter(
          (item) => item.id !== action.payload
        ),
      };

    case "cart/discount-applied":
      return {
        ...state,
        discount: action.payload,
      };

    case "cart/cleared":
      return initialState;

    default:
      return state;
  }
}
```

The provider owns the reducer and exposes state and dispatch through Context.

**Action design principles:**

* Use descriptive action names.
* Represent meaningful business operations.
* Include required data in `payload`.
* Keep reducer functions pure.
* Never mutate the existing state.
* Keep network requests and other side effects outside reducers.

For larger applications, action names can use domain prefixes such as `cart/item-added` and `auth/session-expired`.

# 🗁 Provider Composition

Applications often require several providers.

A provider composition pattern creates a single component responsible for assembling them.

```jsx
function AppProviders({ children }) {
  return (
    <ThemeProvider>
      <AuthProvider>
        <CartProvider>
          <NotificationProvider>
            {children}
          </NotificationProvider>
        </CartProvider>
      </AuthProvider>
    </ThemeProvider>
  );
}

export default AppProviders;
```

The application can then use one root provider:

```jsx
import AppProviders from "./app/providers/AppProviders";

function App() {
  return (
    <AppProviders>
      <MainApplication />
    </AppProviders>
  );
}
```

This keeps the root component readable and centralizes provider composition.

**Provider ordering matters.**

A provider can only consume another provider when it is rendered beneath that provider.

For example:

```jsx
<AuthProvider>
  <CartProvider>
    <Application />
  </CartProvider>
</AuthProvider>
```

Here, `CartProvider` can consume authentication Context because it is inside `AuthProvider`.

The reverse arrangement does not provide the same dependency:

```jsx
<CartProvider>
  <AuthProvider>
    <Application />
  </AuthProvider>
</CartProvider>
```

In this arrangement, `CartProvider` cannot consume authentication Context from the nested `AuthProvider`.

Organize providers according to their actual dependencies rather than arbitrary nesting preferences.

# 🗁 Scoped and Nested Providers

Context always resolves the nearest matching provider above the consuming component.

This makes scoped providers useful when different parts of an application need independent state.

```jsx
function WorkspaceLayout() {
  return (
    <WorkspaceProvider workspaceId="workspace-1">
      <WorkspaceDashboard />
    </WorkspaceProvider>
  );
}
```

Another workspace can have its own provider:

```jsx
function AnotherWorkspace() {
  return (
    <WorkspaceProvider workspaceId="workspace-2">
      <WorkspaceDashboard />
    </WorkspaceProvider>
  );
}
```

Each provider instance can maintain independent state.

Nested providers can also override an outer Context value:

```jsx
<ThemeProvider value="light">
  <MainApplication />

  <ThemeProvider value="dark">
    <AdminPanel />
  </ThemeProvider>
</ThemeProvider>
```

Components inside `AdminPanel` consume the nearest theme provider and receive the dark theme.

This pattern is useful for:

* Multi-tenant applications.
* Independent editors.
* Nested workspaces.
* Embedded widgets.
* Reusable components with isolated state.
* Localized sections of an application.

A scoped provider should have a clear lifecycle and ownership model.

# 🗁 Context Performance Patterns

React Context has an important subscription characteristic: when a provider receives a different value according to `Object.is`, React updates consumers of that Context.

Native `useContext` does not provide built-in selection of individual fields.

Consider:

```jsx
const AppContext = createContext(null);

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState("light");
  const [notifications, setNotifications] = useState([]);

  const value = {
    user,
    theme,
    notifications,
    setUser,
    setTheme,
    setNotifications,
  };

  return (
    <AppContext.Provider value={value}>
      {children}
    </AppContext.Provider>
  );
}
```

A theme component consuming this Context also subscribes to the entire Context value.

Changes to unrelated fields can cause that consumer to re-render.

There are several ways to improve the architecture.

**Split Context by responsibility**

```jsx
<UserContext.Provider value={user}>
  <ThemeContext.Provider value={theme}>
    <NotificationContext.Provider value={notifications}>
      {children}
    </NotificationContext.Provider>
  </ThemeContext.Provider>
</UserContext.Provider>
```

Now a theme consumer does not subscribe to user or notification Context updates.

**Split context-consuming components**

Keep the Context consumer small and pass selected values to presentation components.

```jsx
function UserProfileContainer() {
  const user = useContext(UserContext);

  return <UserProfile user={user} />;
}

function UserProfile({ user }) {
  return <h2>{user.name}</h2>;
}
```

This separates state subscription from presentation.

**Stabilize provider values when necessary**

```jsx
import { useMemo, useState } from "react";

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  const toggleTheme = () => {
    setTheme((current) =>
      current === "light" ? "dark" : "light"
    );
  };

  const value = useMemo(
    () => ({ theme, toggleTheme }),
    [theme]
  );

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

Memoization can prevent a new object from being created on unrelated provider renders.

However, when `theme` changes, the Context value changes and its consumers still update.

Use `useMemo` and `useCallback` when they solve an actual identity or rendering problem. They should not be added automatically to every provider.

React Compiler can also optimize many calculations and function identities automatically when enabled and applicable. Understand the actual behavior of your build configuration before adding manual memoization everywhere.

**Use selector-based state solutions when needed**

For applications requiring granular subscriptions to individual state fields, consider a Context selector library or an external store with selector support.

These solutions can reduce updates to components that only depend on unchanged portions of state.

# 🗁 Avoiding Giant Global Context

A common architectural mistake is creating one Context for the entire application.

```jsx
const GlobalContext = createContext(null);
```

It may eventually contain:

```text
GlobalContext
├── Authentication
├── User profile
├── Theme
├── Locale
├── Shopping cart
├── Notifications
├── Dashboard filters
├── Form state
├── API responses
└── Application settings
```

This design creates unnecessary coupling.

Problems include:

* Unrelated features become dependent on one provider.
* Changes can trigger updates across unrelated consumers.
* The provider becomes difficult to maintain.
* Testing requires more setup.
* Feature ownership becomes unclear.
* State transitions become harder to understand.

Prefer multiple focused contexts with clear responsibilities.

However, avoid the opposite extreme: creating a separate provider for every small state value. A Context should exist because it solves a real sharing or dependency problem.

# 🗁 Context as Dependency Injection

Context can provide shared services, configuration, and infrastructure dependencies to components.

For example, an application may need an API client.

```jsx
const ApiClientContext = createContext(null);

export function ApiClientProvider({ client, children }) {
  return (
    <ApiClientContext.Provider value={client}>
      {children}
    </ApiClientContext.Provider>
  );
}

export function useApiClient() {
  const client = useContext(ApiClientContext);

  if (client === null) {
    throw new Error(
      "useApiClient must be used inside ApiClientProvider"
    );
  }

  return client;
}
```

A component can access the configured client without importing a global singleton:

```jsx
function UserDashboard() {
  const api = useApiClient();

  // Use the provided API client.
  return <div>User dashboard</div>;
}
```

Other suitable dependencies include:

* Logging services.
* Analytics clients.
* Feature flag configurations.
* Application configuration.
* Localization services.
* Repository or service interfaces.

This is a form of dependency injection: components receive dependencies from their surrounding application environment.

Keep service implementations and business logic in appropriate modules. A provider should coordinate dependency availability, not become an enormous service layer.

# 🗁 Context and Custom Hooks as a Feature API

A useful pattern is to expose Context through custom Hooks rather than requiring components to import Context objects directly.

```jsx
const AuthContext = createContext(null);

export function useAuth() {
  const context = useContext(AuthContext);

  if (context === null) {
    throw new Error(
      "useAuth must be used inside AuthProvider"
    );
  }

  return context;
}
```

Consumers then use a feature-oriented API:

```jsx
function Profile() {
  const { user, logout } = useAuth();

  if (!user) {
    return <p>Please sign in.</p>;
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

This provides several benefits:

* Consumers do not need to know the internal Context structure.
* Provider validation is centralized.
* The implementation can change without rewriting every consumer.
* Feature-specific logic can be added to the custom Hook.
* Components express their dependencies clearly.

A custom Hook becomes the public interface of the feature.

# 🗁 Context with Server Rendering and Hydration

React applications using server rendering require careful handling of shared state.

A provider can participate in rendering server-generated HTML and then continue on the client during hydration.

However, request-specific mutable state should not be stored in a shared server module singleton.

For example, avoid:

```jsx
// Dangerous architecture for request-specific server state.
export const sharedState = {
  currentUser: null,
};
```

If multiple requests share the same mutable object, one request could affect another.

Prefer request-scoped data and provider instances.

Important principles:

* Keep request-specific state isolated per request.
* Pass appropriate initial data into the provider.
* Avoid shared mutable module-level state for user sessions.
* Ensure the initial client render is compatible with server-rendered HTML.
* Access browser-only APIs only in an appropriate client-side lifecycle.
* Keep secrets and private server credentials out of client Context.

In frameworks such as Next.js, server and client component boundaries must also be respected. Interactive Context providers generally belong in client components, while server components can fetch data and pass serializable initial values to appropriate client boundaries.

Context is not a replacement for secure server-side authentication or authorization.

# 🗁 Context and Browser Persistence

Context stores application state in memory. It does not automatically persist values after a page reload.

If preferences need to survive reloads, use an appropriate persistence mechanism such as:

* `localStorage` for browser-local persistent preferences.
* `sessionStorage` for tab-session preferences.
* Cookies when server and client both need access to suitable state.
* A backend database for account-level preferences that must follow the user across devices.

Example of a simple theme provider using lazy initialization:

```jsx
import { createContext, useState } from "react";

const ThemeContext = createContext(null);

function getInitialTheme() {
  if (typeof window === "undefined") {
    return "light";
  }

  return localStorage.getItem("theme") ?? "light";
}

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(getInitialTheme);

  function changeTheme(nextTheme) {
    setTheme(nextTheme);
    localStorage.setItem("theme", nextTheme);
  }

  return (
    <ThemeContext.Provider
      value={{ theme, changeTheme }}
    >
      {children}
    </ThemeContext.Provider>
  );
}
```

This example illustrates browser persistence, but server rendering needs additional consideration.

If the server renders `light` while the browser initializes from stored `dark`, the initial output can differ and cause a hydration mismatch.

Possible approaches include:

* Reading a server-accessible cookie and passing the initial preference to the client.
* Rendering a consistent initial value and synchronizing browser storage after hydration.
* Using a framework-supported mechanism for reading request-specific preferences.

Also consider cross-tab synchronization. The browser `storage` event can notify other tabs when a storage value changes.

Do not treat Context itself as the persistence layer. Context distributes the current in-memory value; another mechanism owns durable storage.

# 🗁 Context and Asynchronous Operations

Context providers sometimes manage asynchronous operations such as authentication initialization or loading user preferences.

A provider can coordinate these operations and expose their lifecycle to consumers.

```jsx
import { createContext, useEffect, useState } from "react";

const UserContext = createContext(null);

export function UserProvider({ children }) {
  const [user, setUser] = useState(null);
  const [status, setStatus] = useState("loading");

  useEffect(() => {
    const controller = new AbortController();

    async function loadUser() {
      try {
        setStatus("loading");

        const response = await fetch("/api/me", {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Unable to load user");
        }

        const data = await response.json();

        setUser(data);
        setStatus("success");
      } catch (error) {
        if (error.name !== "AbortError") {
          setStatus("error");
        }
      }
    }

    loadUser();

    return () => {
      controller.abort();
    };
  }, []);

  return (
    <UserContext.Provider value={{ user, status }}>
      {children}
    </UserContext.Provider>
  );
}
```

This example demonstrates request cancellation and lifecycle management.

For production applications, also consider:

* Authentication expiration.
* Retry behavior.
* Error recovery.
* Loading indicators.
* Request deduplication.
* Cache invalidation.
* Race conditions between requests.

Context can expose shared client-side state, but it is not automatically a server-state cache.

For complex remote data requirements, dedicated server-state libraries or framework data-fetching facilities are generally more appropriate.

# 🗁 Testing Context Patterns

Context providers should be testable independently from the entire application.

A common pattern is creating a custom render helper that wraps components with the required providers.

```jsx
import { render } from "@testing-library/react";
import { AuthProvider } from "./AuthProvider";

function renderWithProviders(
  ui,
  { providerProps = {}, ...options } = {}
) {
  return render(
    <AuthProvider {...providerProps}>
      {ui}
    </AuthProvider>,
    options
  );
}
```

A test can then use the helper:

```jsx
import { screen } from "@testing-library/react";
import { renderWithProviders } from "./test-utils";
import Profile from "./Profile";

test("displays the current user", () => {
  renderWithProviders(<Profile />);

  expect(
    screen.getByText(/profile/i)
  ).toBeInTheDocument();
});
```

For more complex providers, allow test-specific initial values or dependency injection.

Testing considerations:

* Test consumers with the real provider when practical.
* Test reducers independently.
* Test provider behavior and state transitions.
* Test missing-provider errors.
* Use isolated provider instances between tests.
* Mock external services at the appropriate boundary.
* Avoid depending on shared mutable test state.

A provider should not require the entire production application to run before its behavior can be tested.

# 🗁 Real-World Feature Architecture

Consider an e-commerce application with authentication, shopping cart, theme preferences, and notifications.

A possible architecture:

```text
src/
├── app/
│   ├── App.jsx
│   └── providers/
│       └── AppProviders.jsx
│
├── features/
│   ├── auth/
│   │   ├── AuthContext.jsx
│   │   ├── AuthProvider.jsx
│   │   └── useAuth.js
│   │
│   ├── cart/
│   │   ├── CartContext.jsx
│   │   ├── CartProvider.jsx
│   │   ├── cartReducer.js
│   │   └── useCart.js
│   │
│   └── notifications/
│       ├── NotificationContext.jsx
│       ├── NotificationProvider.jsx
│       └── useNotifications.js
│
└── shared/
    └── theme/
        ├── ThemeContext.jsx
        ├── ThemeProvider.jsx
        └── useTheme.js
```

The root provider composition:

```jsx
function AppProviders({ children }) {
  return (
    <ThemeProvider>
      <AuthProvider>
        <CartProvider>
          <NotificationProvider>
            {children}
          </NotificationProvider>
        </CartProvider>
      </AuthProvider>
    </ThemeProvider>
  );
}
```

Each feature owns its state and behavior.

For example:

* `AuthProvider` manages authentication-related client state.
* `CartProvider` manages cart operations.
* `ThemeProvider` manages appearance preferences.
* `NotificationProvider` manages temporary application notifications.

The shopping cart can consume authentication information if the architecture requires it, provided the provider ordering supports that dependency.

This structure keeps features independent while allowing controlled communication through explicit interfaces.

# 🗁 Common Context Anti-Patterns

| Anti-pattern | Problem | Better approach |
| --- | --- | --- |
| One giant global Context | Unrelated features become coupled | Split by domain |
| Context for every state value | Excessive provider complexity | Share only state that needs sharing |
| Putting all business logic in providers | Providers become difficult to maintain | Extract services and domain functions |
| Storing every API response in Context | Context becomes an unsuitable data cache | Use server-state solutions where appropriate |
| Unnecessary memoization | Adds complexity without meaningful benefit | Profile before optimizing |
| Mutable shared server state | Can leak state between requests | Use request-scoped state |
| Direct browser API access during server rendering | Can cause runtime errors | Guard browser-only operations |
| Context without a clear owner | State lifecycle becomes confusing | Define feature ownership |
| Exposing internal implementation everywhere | Consumers become tightly coupled | Use custom Hooks |

# 🗁 Best Practices

* Organize Context around meaningful application domains.
* Keep providers focused and small.
* Use custom Hooks as the public API for consuming Context.
* Use `useReducer` when shared state has complex transitions.
* Separate state and dispatch when it meaningfully improves subscriptions.
* Compose providers in a deliberate dependency order.
* Use scoped providers when independent state instances are needed.
* Split unrelated Context values to reduce unnecessary updates.
* Keep reducers pure and side effects outside reducer functions.
* Use memoization only when it provides a real benefit.
* Keep persistence separate from Context.
* Handle asynchronous requests with proper cleanup and cancellation.
* Avoid request-specific mutable server singletons.
* Test providers, reducers, and consumers independently.
* Consider external stores when Context no longer provides suitable subscription behavior.

# 🗁 Practice Exercises

**Exercise: Theme Context**

Build a theme feature that:

* Supports light and dark themes.
* Exposes a `useTheme` Hook.
* Provides a function to switch themes.
* Persists the selected preference.
* Handles server rendering without an initial hydration mismatch.

**Exercise: Shopping Cart Context**

Build a cart feature using `useReducer` that supports:

* Adding products.
* Removing products.
* Updating quantities.
* Clearing the cart.
* Calculating the total price.
* Separating state and dispatch contexts.

**Exercise: Provider Composition**

Create an application with:

* `AuthProvider`.
* `ThemeProvider`.
* `CartProvider`.
* `NotificationProvider`.

Compose them through a single `AppProviders` component and verify that provider dependencies work correctly.

**Exercise: Scoped Context**

Create a dashboard containing two independent workspace instances.

Each workspace should have its own selected project and filters. Updating one workspace must not modify the other.

**Exercise: Performance Investigation**

Create a Context containing several unrelated values.

Observe how consumers render when individual values change. Then split the Context by responsibility and compare the rendering behavior.

# 🗁 Key Takeaways

* Context architecture is about defining clear state ownership and sharing boundaries.
* Domain-based Context organization improves maintainability.
* State and dispatch separation can reduce unnecessary subscriptions.
* `useReducer` works well for complex shared state transitions.
* Provider composition simplifies application setup.
* Nested providers enable scoped state and value overrides.
* Native `useContext` subscribes to the complete Context value.
* Context is useful for dependency injection and shared configuration.
* Persistence, remote data caching, and authentication security require separate architectural decisions.
* Custom Hooks provide a clean public API for Context-based features.

A well-designed Context architecture keeps shared state predictable, feature boundaries clear, and components independent of unnecessary implementation details.
