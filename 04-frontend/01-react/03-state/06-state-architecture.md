# React State Architecture

State architecture is the way an application organizes, owns, distributes, and updates its state.

As React applications grow, managing state becomes more complex. A component may contain local state, share data with sibling components, consume application-wide information, or depend on data retrieved from a server.

Without a clear state architecture, applications can develop problems such as duplicated data, inconsistent values, excessive prop drilling, unnecessary rendering, and difficult-to-maintain update logic.

A good state architecture establishes clear ownership, predictable data flow, and appropriate boundaries between different types of state.

# 🗁 What Is State Architecture?

State architecture describes how state is structured and managed throughout a React application.

It answers several important questions:

* Which component owns a particular state value?
* Which components need access to that value?
* Should the state be local or shared?
* Where should updates happen?
* Can the value be derived from existing data?
* Should the state be managed by React, a server-state library, or another solution?
* How should related state values be organized?

Consider a dashboard application:

```text
App
 |
 +-- Authentication
 |
 +-- Dashboard
 |    |
 |    +-- Sidebar
 |    |
 |    +-- Header
 |    |
 |    +-- Statistics
 |    |
 |    +-- RecentOrders
 |
 +-- NotificationSystem
```

Different parts of the application may require different state ownership strategies.

For example:

* A dropdown's open state may belong to the dropdown component.
* The selected dashboard filter may belong to the dashboard.
* Authentication information may be shared across several application areas.
* Server-fetched orders may be managed through a server-state solution.
* A search query may be stored in the URL.

State architecture helps determine where each value belongs.

# 🗁 Types of State in React Applications

React applications commonly manage several categories of state.

**Local UI state**

Information used by an individual component.

Examples:

* Dropdown visibility.
* Modal visibility.
* Active accordion item.
* Temporary input interaction state.

**Shared client state**

Information needed by multiple components.

Examples:

* Shopping cart contents.
* Selected application theme.
* Current authenticated user information.
* Shared filters.

**Server state**

Information originating from an external server.

Examples:

* User profiles.
* Product catalogs.
* Orders.
* Notifications.
* API responses.

**URL state**

Information represented in the browser URL.

Examples:

* Search queries.
* Pagination.
* Sorting options.
* Selected filters.
* Active resource identifiers.

**Form state**

Information associated with form interactions.

Examples:

* Input values.
* Validation errors.
* Submission status.
* Dirty and touched fields.

**Derived state**

Values calculated from existing props or state.

Examples:

* Product counts.
* Shopping cart totals.
* Filtered collections.
* Form validity.

These categories can overlap conceptually. For example, a form may contain local state, while a search filter may be represented in URL state.

# 🗁 State Ownership

State ownership identifies which component or system is responsible for maintaining a particular value.

A state value should have a clear owner.

Consider:

```jsx id="t9rj1a"
import { useState } from "react";

function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen((value) => !value)}>
        Toggle
      </button>

      {isOpen && <p>Dropdown content</p>}
    </div>
  );
}
```

The dropdown owns its visibility state because no other component needs to manage it.

Now consider a shared shopping cart:

```jsx id="u8hx4f"
function App() {
  const [cartItems, setCartItems] = useState([]);

  return (
    <>
      <Header cartItems={cartItems} />

      <ProductList
        cartItems={cartItems}
        setCartItems={setCartItems}
      />

      <CartSummary cartItems={cartItems} />
    </>
  );
}
```

The application-level component owns the shared cart state.

Its descendants receive the data and necessary update capabilities.

**Ownership principles:**

* Keep state close to the components that use it.
* Lift state when multiple components need to coordinate it.
* Avoid multiple independent owners for the same information.
* Keep ownership explicit and predictable.

# 🗁 Choosing the Correct State Location

The location of state depends on its scope and responsibilities.

A practical decision process:

```text id="p8p4ja"
Does only one component need the state?
             |
       +-----+-----+
       |           |
      Yes          No
       |           |
       v           v
   Local State   Find Common Parent
                       |
                       v
               Is Prop Passing Manageable?
                       |
                 +-----+-----+
                 |           |
                Yes          No
                 |           |
                 v           v
             Parent       Context or
              State       State Library
```

Additional considerations:

* If the value belongs in a shareable URL, consider URL state.
* If the value represents remote data, consider server-state management.
* If the value is calculated from other data, derive it instead of storing it.
* If the state involves complex transitions, consider a reducer.

Choosing the correct location prevents unnecessary architectural complexity.

# 🗁 Single Source of Truth

A single source of truth means maintaining one authoritative representation of a particular piece of information.

Consider a shopping cart.

An application should not independently maintain conflicting cart contents in:

* The header.
* The product listing.
* The cart page.
* The checkout page.

Instead, these components should consume the same authoritative cart state.

```text id="b7xg6f"
             Cart State
                 |
       +---------+---------+
       |         |         |
     Header   Products   Checkout
       |         |         |
       +---------+---------+
                 |
          Same Cart Data
```

This approach prevents synchronization problems.

**Incorrect architecture:**

```jsx id="e1b4mg"
function App() {
  const [headerCart, setHeaderCart] = useState([]);
  const [pageCart, setPageCart] = useState([]);
  const [checkoutCart, setCheckoutCart] = useState([]);

  // Multiple independent representations
}
```

Each state variable can become inconsistent with the others.

**Better architecture:**

```jsx id="0qf0r8"
function App() {
  const [cartItems, setCartItems] = useState([]);

  return (
    <>
      <Header cartItems={cartItems} />

      <ShoppingPage
        cartItems={cartItems}
        setCartItems={setCartItems}
      />

      <Checkout cartItems={cartItems} />
    </>
  );
}
```

There is one authoritative cart value.

# 🗁 Local State Architecture

Local state belongs to the component that uses it.

It is appropriate for short-lived interactions and isolated UI behavior.

```jsx id="7qsp2r"
function Accordion() {
  const [isExpanded, setIsExpanded] = useState(false);

  return (
    <section>
      <button
        onClick={() =>
          setIsExpanded((previousValue) => !previousValue)
        }
      >
        {isExpanded ? "Collapse" : "Expand"}
      </button>

      {isExpanded && <p>Additional information.</p>}
    </section>
  );
}
```

This state should not be moved into a global store without a real sharing requirement.

**Benefits:**

* Simple component logic.
* Clear state ownership.
* Fewer unnecessary dependencies.
* Easier component reuse.
* Smaller shared state surface.

# 🗁 Shared State Architecture

Shared state is needed when multiple components depend on the same changing information.

For small component trees, lifting state to a common parent is usually sufficient.

```jsx id="9fjk4w"
function App() {
  const [theme, setTheme] = useState("light");

  return (
    <Dashboard
      theme={theme}
      onThemeChange={setTheme}
    />
  );
}

function Dashboard({ theme, onThemeChange }) {
  return (
    <div>
      <p>Current theme: {theme}</p>

      <button
        onClick={() =>
          onThemeChange((previousTheme) =>
            previousTheme === "light" ? "dark" : "light"
          )
        }
      >
        Toggle Theme
      </button>
    </div>
  );
}
```

For larger trees, React Context can distribute shared values without manually passing props through every intermediate component.

For complex global state, a dedicated state-management library may provide additional capabilities.

The Context and state-management sections cover these approaches in greater detail.

# 🗁 Server State Architecture

Server state represents information maintained by an external system and retrieved by the frontend.

Examples include:

* User records.
* Product information.
* Orders.
* Payment information.
* Notifications.

Unlike ordinary local state, server data has additional characteristics:

* It can change independently of the current browser session.
* Multiple users may modify the same records.
* Data can become stale.
* Requests can fail.
* Responses can arrive at different times.
* Cached results may need revalidation.

A simple implementation can use local state and an effect:

```jsx id="m1vtxz"
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);
  const [status, setStatus] = useState("loading");
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        setStatus("loading");
        setError(null);

        const response = await fetch("/api/users", {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);
        setStatus("success");
      } catch (error) {
        if (error.name === "AbortError") {
          return;
        }

        setError(error.message);
        setStatus("error");
      }
    }

    loadUsers();

    return () => controller.abort();
  }, []);

  if (status === "loading") {
    return <p>Loading users...</p>;
  }

  if (status === "error") {
    return <p>{error}</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

This example demonstrates basic request management.

In larger applications, a server-state library can provide caching, request deduplication, background refetching, invalidation, and other capabilities.

Examples include TanStack Query and SWR.

Server state should not automatically be duplicated into a global client-state store.

# 🗁 URL State Architecture

URL state stores application information in the browser's address.

For example:

```text id="4d8v3n"
https://example.com/products?category=electronics&page=2&sort=price
```

The URL represents:

* Category: `electronics`
* Page: `2`
* Sort order: `price`

In React applications, the browser's `URLSearchParams` API can read and update query parameters.

**Reading URL state:**

```jsx id="1yqprz"
const params = new URLSearchParams(window.location.search);

const category = params.get("category") ?? "all";
const page = Number(params.get("page") ?? 1);
```

**Updating URL state:**

```jsx id="8whb83"
const params = new URLSearchParams(window.location.search);

params.set("category", "electronics");

const query = params.toString();

window.history.pushState(
  null,
  "",
  `${window.location.pathname}?${query}`
);
```

In production applications, routing libraries and framework navigation APIs are often preferable because they coordinate navigation, rendering, and browser history.

**Benefits of URL state:**

* Users can bookmark application views.
* URLs can be shared with other users.
* Browser back and forward navigation can restore previous views.
* Search and filter settings can survive page reloads.

Use URL state for information that should be navigable or shareable.

# 🗁 Form State Architecture

Form state represents information associated with user input and submission.

A form may contain:

* Input values.
* Validation errors.
* Touched fields.
* Submission status.
* Dirty state.

For a small form, component-local state may be sufficient.

```jsx id="0nbq8x"
function LoginForm() {
  const [formData, setFormData] = useState({
    email: "",
    password: "",
  });

  const [errors, setErrors] = useState({});

  function handleChange(event) {
    const { name, value } = event.target;

    setFormData((previousData) => ({
      ...previousData,
      [name]: value,
    }));
  }

  function handleSubmit(event) {
    event.preventDefault();

    const nextErrors = {};

    if (!formData.email.includes("@")) {
      nextErrors.email = "Enter a valid email";
    }

    if (formData.password.length < 8) {
      nextErrors.password = "Password must contain at least 8 characters";
    }

    setErrors(nextErrors);

    if (Object.keys(nextErrors).length === 0) {
      console.log("Form submitted");
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        value={formData.email}
        onChange={handleChange}
        placeholder="Email"
      />

      {errors.email && <p>{errors.email}</p>}

      <input
        name="password"
        type="password"
        value={formData.password}
        onChange={handleChange}
        placeholder="Password"
      />

      {errors.password && <p>{errors.password}</p>}

      <button type="submit">Login</button>
    </form>
  );
}
```

For complex forms, a dedicated form-management library can simplify validation, field registration, and submission workflows.

# 🗁 State Colocation

State colocation means keeping state near the components that actually need it.

Consider:

```text id="e6pzfn"
App
 |
 +-- Dashboard
      |
      +-- UserSection
      |    |
      |    +-- UserProfile
      |
      +-- SettingsSection
           |
           +-- ThemeSelector
```

If only `UserProfile` needs an editing modal's visibility, the modal state should remain in `UserProfile`.

If both `UserProfile` and another component need the same user information, that shared information should be owned by an appropriate common parent.

This creates a useful balance between local and shared state.

**Benefits:**

* Reduces unnecessary state sharing.
* Makes components easier to reuse.
* Limits dependencies between components.
* Simplifies component testing.
* Keeps unrelated updates isolated.

# 🗁 State Normalization

State normalization is the practice of storing related entities in a structured format that avoids unnecessary duplication and deeply nested relationships.

Consider an application that stores users and their posts.

**Nested structure:**

```jsx id="e9i2nt"
const [data, setData] = useState({
  users: [
    {
      id: 1,
      name: "Alice",
      posts: [
        {
          id: 101,
          title: "React Basics",
        },
      ],
    },
  ],
});
```

If a post needs to be updated, the application must create new objects throughout the nested structure.

For larger datasets, this can become difficult to maintain.

**Normalized structure:**

```jsx id="o1k9rj"
const [data, setData] = useState({
  users: {
    1: {
      id: 1,
      name: "Alice",
    },
  },

  posts: {
    101: {
      id: 101,
      userId: 1,
      title: "React Basics",
    },
  },
});
```

Now users and posts are stored independently and connected through identifiers.

**Advantages:**

* Reduces duplicated entity data.
* Makes individual records easier to update.
* Simplifies relationships between entities.
* Avoids deeply nested update operations.
* Improves consistency when entities are shared across screens.

Normalization is particularly useful for applications with complex relational data.

# 🗁 State Machines and State Transitions

Some application features have several related states and transitions.

For example, a network request might have:

```text id="3z9mrf"
Idle
 |
 v
Loading
 |
 +-------> Success
 |
 +-------> Error
```

Managing these states through unrelated boolean variables can produce invalid combinations.

For example:

```jsx id="n9p3rf"
const [isLoading, setIsLoading] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);
const [isError, setIsError] = useState(false);
```

This allows combinations such as:

```text id="0v6wqa"
isLoading = true
isSuccess = true
isError = true
```

Such a combination may not make sense for a single request.

A single status value is often clearer:

```jsx id="d2i0ks"
const [status, setStatus] = useState("idle");
```

Possible values:

* `idle`
* `loading`
* `success`
* `error`

For more complex transitions, `useReducer` or a state-machine library can make the architecture easier to maintain.

# 🗁 Reducer-Based State Architecture

A reducer centralizes state transitions in one function.

This is useful when several actions modify related state values.

```jsx id="0r78xa"
const initialState = {
  count: 0,
};

function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return {
        ...state,
        count: state.count + 1,
      };

    case "decrement":
      return {
        ...state,
        count: state.count - 1,
      };

    case "reset":
      return initialState;

    default:
      return state;
  }
}
```

The component can use the reducer:

```jsx id="e1fz1x"
import { useReducer } from "react";

function Counter() {
  const [state, dispatch] = useReducer(
    counterReducer,
    initialState
  );

  return (
    <div>
      <h2>{state.count}</h2>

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
```

The reducer describes how state changes in response to actions.

The dedicated Hooks section covers `useReducer` mechanics in greater detail.

# 🗁 State Architecture with Context

React Context allows values to be made available to descendant components without manually passing props through every intermediate component.

It is useful for shared values such as:

* Theme.
* Locale.
* Authentication information.
* Application configuration.

A basic example:

```jsx id="m1c8wd"
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  const value = {
    theme,
    setTheme,
  };

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

function ThemeButton() {
  const { theme, setTheme } = useContext(ThemeContext);

  return (
    <button
      onClick={() =>
        setTheme((previousTheme) =>
          previousTheme === "light" ? "dark" : "light"
        )
      }
    >
      Current theme: {theme}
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

Context distributes the state and its update function.

It does not automatically replace every form of state management or provide server-state caching.

# 🗁 State Architecture with External Libraries

For larger applications, external state-management libraries can provide additional capabilities.

Common examples include:

| Library | Primary purpose |
| --- | --- |
| Redux Toolkit | Predictable shared client state |
| Zustand | Lightweight shared client state |
| Jotai | Atom-based state management |
| TanStack Query | Server-state management and caching |
| SWR | Data fetching and revalidation |

These tools solve different problems.

Do not choose a library simply because an application has many components.

Choose it when its capabilities address a real architectural requirement.

# 🗁 State Management Decision Matrix

The following table provides a practical guide for choosing a state-management approach.

| Requirement | Recommended approach |
| --- | --- |
| One component needs a value | Local state |
| Sibling components share data | Lift state up |
| Deep descendants need shared values | Context |
| Complex local transitions | Reducer |
| Shareable filters and pagination | URL state |
| Remote API data | Server-state library |
| Complex global client state | State-management library |
| Calculated values | Derived values |
| Complex relational data | Normalized state |

These are guidelines rather than strict rules. An application can combine several approaches.

# 🗁 Organizing State in a Real Application

Consider an e-commerce application with the following structure:

```text id="r1g8yt"
src/
|
+-- app/
|   |
|   +-- App.jsx
|
+-- components/
|   |
|   +-- Header/
|   +-- ProductCard/
|   +-- SearchBar/
|   +-- CartSummary/
|
+-- features/
|   |
|   +-- products/
|   |   +-- components/
|   |   +-- hooks/
|   |   +-- api/
|   |
|   +-- cart/
|   |   +-- components/
|   |   +-- hooks/
|   |   +-- store/
|   |
|   +-- authentication/
|       +-- components/
|       +-- hooks/
|       +-- context/
|
+-- services/
|   |
|   +-- api.js
|
+-- shared/
    |
    +-- utilities/
```

A possible state ownership strategy:

| State | Location |
| --- | --- |
| Product card dropdown | ProductCard |
| Search query | URL or product feature |
| Product catalog | Server-state solution |
| Shopping cart | Shared client state |
| Authentication session | Authentication system |
| Cart total | Derived value |
| Form input values | Form component or form manager |
| Theme | Context or another shared mechanism |

The exact architecture depends on application requirements.

The important point is to assign each piece of state a clear responsibility.

# 🗁 Common State Architecture Problems

**Globalizing everything**

Putting every state value into one global store creates unnecessary dependencies.

Keep isolated UI state local.

**Duplicating server data**

Maintaining separate copies of the same API response in several places can cause inconsistent information.

Use a clear server-data ownership and caching strategy.

**Storing derived values**

Duplicating calculated information creates synchronization problems.

Derive values from their source data.

**Excessive prop drilling**

Passing unrelated props through many intermediate components makes the component tree difficult to maintain.

Consider Context or another appropriate sharing mechanism.

**Overly complex state objects**

A single enormous state object can become difficult to update and reason about.

Separate state according to ownership and responsibility.

**Unclear state ownership**

When multiple components independently modify copies of the same information, the application can become inconsistent.

Establish one authoritative owner.

**Unnecessary state lifting**

Moving local interaction state into a root component increases coupling.

Keep state close to its consumers.

# 🗁 Best Practices

* Design state ownership before adding unnecessary complexity.
* Keep state as local as practical.
* Lift state only when sharing is required.
* Maintain a single source of truth for shared information.
* Separate client state from server state.
* Use URL state for navigable and shareable information.
* Keep derived values out of stored state.
* Normalize complex relational data when appropriate.
* Use reducers for complex state transitions.
* Use Context for suitable shared values.
* Introduce external libraries only when their capabilities are needed.
* Organize state around features and responsibilities.
* Keep state updates predictable and immutable.
* Avoid unnecessary coupling between components.

# 🗁 Practical Exercises

**Exercise: State Classification**

Design a dashboard and classify the following information:

* Sidebar visibility.
* Authenticated user.
* Search query.
* Current page.
* Product records.
* Shopping cart.
* Total cart price.
* Modal visibility.
* User preferences.

Choose an appropriate state category and ownership location for each.

**Exercise: State Ownership**

Build a component tree containing:

* Header.
* Sidebar.
* Product list.
* Product filters.
* Shopping cart.
* Cart summary.

Identify the closest common parent for each shared state value.

**Exercise: E-Commerce State Architecture**

Design an e-commerce application that supports:

* Product fetching.
* Search and filtering.
* Shopping cart.
* Authentication.
* Checkout.
* User preferences.

Determine which values should use local state, shared client state, server state, URL state, or derived values.

**Exercise: Normalize Data**

Create a nested dataset containing users, posts, and comments.

Convert it into a normalized structure using identifiers.

Implement updates for individual users, posts, and comments.

**Exercise: Reducer Architecture**

Build a shopping cart reducer with actions for:

* Add item.
* Remove item.
* Increase quantity.
* Decrease quantity.
* Clear cart.

Calculate the total price as a derived value.

**Exercise: Architecture Review**

Review one of your existing React projects.

Identify:

* Duplicated state.
* Unnecessary global state.
* Excessive prop drilling.
* Derived values stored as state.
* Server data duplicated in client state.
* Components with unclear state ownership.

Refactor the application to establish clearer state boundaries.

# 🗁 Key Takeaways

* State architecture defines how application state is organized and managed.
* Every state value should have a clear owner.
* Local state should remain close to the components that need it.
* Shared state should have one authoritative source of truth.
* Server state and client state have different responsibilities.
* URL state is useful for shareable and navigable application views.
* Form state represents input and submission behavior.
* Derived values should generally be calculated rather than stored.
* State normalization simplifies complex relational data.
* Reducers help manage complex state transitions.
* Context distributes shared values through component trees.
* External libraries should solve actual architectural requirements.
* A scalable architecture balances clear ownership, predictable data flow, and minimal complexity.
