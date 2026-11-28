# Global State

Global state is application data that multiple components or features need to access and update across different parts of an application.

Unlike local state, which belongs to a component or a small component subtree, global state is shared across a broader application scope.

Examples include:

* Authenticated user information.
* Application theme.
* Shopping cart contents.
* User permissions.
* Language preferences.
* Notifications.
* Application-wide settings.
* Shared UI state.

Global state management provides a way to coordinate shared information without passing props through every intermediate component.

# 🗁 What Is Global State?

Consider an e-commerce application.

Several unrelated components may need access to the shopping cart:

* Header displays the cart item count.
* Product pages allow users to add products.
* Cart page displays selected products.
* Checkout page calculates the order total.
* Navigation displays cart-related information.

Without shared state, these components would need complicated communication through their parent components.

Global state provides a common source of truth.

```text
                 Application
                      |
                Global State
                      |
          +-----------+-----------+
          |           |           |
        Header     Products      Cart
          |           |           |
       Item Count   Add Item   Display Items
                                  |
                               Checkout
```

Each component can access the shared information according to the application's state management architecture.

# 🗁 Local State vs Global State

| Local state | Global state |
| --- | --- |
| Belongs to a component or small subtree | Shared across application features |
| Usually managed with `useState` or `useReducer` | Managed through Context, external stores, or state libraries |
| Limited scope | Broader scope |
| Usually passed through nearby component boundaries | Accessible through shared state interfaces |
| Suitable for temporary UI behavior | Suitable for shared application information |
| Easier to isolate | Requires careful ownership and update design |

Neither approach is universally better.

The correct choice depends on how many components need the information and how they interact with it.

# 🗁 Why Global State Is Needed

Consider this component hierarchy:

```text
App
├── Header
│   └── CartButton
├── Main
│   ├── ProductPage
│   │   └── ProductList
│   │       └── ProductCard
│   └── CartPage
│       └── CartItems
└── Footer
```

Suppose `ProductCard` needs to update the shopping cart, while `CartButton` needs to display the current item count.

Without shared state, information may need to travel through several intermediate components.

This creates prop drilling.

Global state can eliminate unnecessary intermediate prop passing.

# 🗁 Understanding Prop Drilling

Prop drilling happens when data is passed through components that do not actually need it.

Example:

```tsx
type User = {
  name: string;
};

function App() {
  const user = {
    name: "Alex",
  };

  return <Dashboard user={user} />;
}

function Dashboard({ user }: { user: User }) {
  return <Sidebar user={user} />;
}

function Sidebar({ user }: { user: User }) {
  return <Profile user={user} />;
}

function Profile({ user }: { user: User }) {
  return <h2>{user.name}</h2>;
}
```

Only `Profile` needs the user information, but `Dashboard` and `Sidebar` must forward it.

For a small application, this may be acceptable.

However, extensive prop drilling can make component interfaces difficult to maintain.

Shared state mechanisms can provide a cleaner alternative.

# 🗁 React Context API

React Context allows components to share values without explicitly passing props through every intermediate component.

It is a built-in React mechanism for sharing information within a component subtree.

Common use cases include:

* Theme settings.
* Authentication information.
* Locale preferences.
* Shared application configuration.
* Dependency injection.

Example:

```tsx
import {
  createContext,
  useContext,
  useState,
  type ReactNode,
} from "react";

type Theme = "light" | "dark";

type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextValue | null>(
  null
);

function ThemeProvider({
  children,
}: {
  children: ReactNode;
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
      "useTheme must be used inside ThemeProvider"
    );
  }

  return context;
}
```

Wrap the application with the provider:

```tsx
function App() {
  return (
    <ThemeProvider>
      <Dashboard />
    </ThemeProvider>
  );
}
```

Consume the shared state:

```tsx
function ThemeButton() {
  const { theme, toggleTheme } = useTheme();

  return (
    <button type="button" onClick={toggleTheme}>
      Current theme: {theme}
    </button>
  );
}
```

Any descendant of `ThemeProvider` can access the context through `useTheme()`.

# 🗁 Context Provider Placement

Provider placement determines which components can access the shared value.

Example:

```tsx
function App() {
  return (
    <ThemeProvider>
      <Header />
      <Main />
      <Footer />
    </ThemeProvider>
  );
}
```

All three sections can consume the theme context.

A provider does not have to wrap the entire application.

You can scope it to a specific feature:

```tsx
function App() {
  return (
    <>
      <Header />

      <ShoppingCartProvider>
        <ShoppingCart />
        <Checkout />
      </ShoppingCartProvider>

      <Footer />
    </>
  );
}
```

This keeps shopping cart state within the part of the application that needs it.

# 🗁 Global State with useReducer and Context

For more complex shared state, combine `useReducer` with Context.

The reducer defines how state changes, while Context makes the state and dispatch function available to descendants.

Example:

```tsx
import {
  createContext,
  useContext,
  useReducer,
  type ReactNode,
} from "react";

type CartItem = {
  id: number;
  name: string;
  quantity: number;
};

type CartState = {
  items: CartItem[];
};

type CartAction =
  | { type: "add"; item: CartItem }
  | { type: "remove"; id: number }
  | { type: "clear" };

const initialState: CartState = {
  items: [],
};

function cartReducer(
  state: CartState,
  action: CartAction
): CartState {
  switch (action.type) {
    case "add": {
      const existing = state.items.find(
        (item) => item.id === action.item.id
      );

      if (existing) {
        return {
          ...state,
          items: state.items.map((item) =>
            item.id === action.item.id
              ? {
                  ...item,
                  quantity: item.quantity + action.item.quantity,
                }
              : item
          ),
        };
      }

      return {
        ...state,
        items: [...state.items, action.item],
      };
    }

    case "remove":
      return {
        ...state,
        items: state.items.filter(
          (item) => item.id !== action.id
        ),
      };

    case "clear":
      return initialState;

    default:
      return state;
  }
}

type CartContextValue = {
  state: CartState;
  dispatch: React.Dispatch<CartAction>;
};

const CartContext =
  createContext<CartContextValue | null>(null);

function CartProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [state, dispatch] = useReducer(
    cartReducer,
    initialState
  );

  return (
    <CartContext.Provider value={{ state, dispatch }}>
      {children}
    </CartContext.Provider>
  );
}

function useCart() {
  const context = useContext(CartContext);

  if (!context) {
    throw new Error(
      "useCart must be used inside CartProvider"
    );
  }

  return context;
}
```

A component can now access the shared cart:

```tsx
function CartButton() {
  const { state } = useCart();

  const itemCount = state.items.reduce(
    (total, item) => total + item.quantity,
    0
  );

  return <button type="button">Cart ({itemCount})</button>;
}
```

Another component can update it:

```tsx
function AddToCartButton() {
  const { dispatch } = useCart();

  function addProduct() {
    dispatch({
      type: "add",
      item: {
        id: 1,
        name: "Keyboard",
        quantity: 1,
      },
    });
  }

  return (
    <button type="button" onClick={addProduct}>
      Add to Cart
    </button>
  );
}
```

This architecture separates state transition logic from the components that consume the state.

# 🗁 External State Management Libraries

React Context and reducers are sufficient for many applications.

However, larger applications may benefit from dedicated state management libraries.

Popular options include:

| Library | Main approach | Typical use case |
| --- | --- | --- |
| Redux Toolkit | Centralized store and reducers | Complex application state |
| Zustand | Lightweight external store | Simple shared state |
| Jotai | Atomic state model | Fine-grained shared state |
| MobX | Observable reactive state | Reactive application models |
| XState | State machines and statecharts | Complex workflows |
| Valtio | Proxy-based reactive state | Mutable-style state interfaces |

These libraries offer different architectural approaches.

The best choice depends on application complexity, team experience, debugging requirements, and performance characteristics.

# 🗁 Redux Toolkit

Redux Toolkit is the recommended standard approach for writing Redux logic.

It provides tools for:

* Creating stores.
* Defining reducers.
* Managing actions.
* Updating immutable state.
* Organizing feature slices.
* Integrating middleware.
* Debugging state transitions.

Redux follows a predictable unidirectional data flow.

```text
       User Interaction
              |
              v
         Dispatch Action
              |
              v
           Reducer
              |
              v
          Store Update
              |
              v
        UI Re-render
```

Install the packages:

```bash
npm install @reduxjs/toolkit react-redux
```

Create a slice:

```tsx
import {
  createSlice,
  type PayloadAction,
} from "@reduxjs/toolkit";

type CounterState = {
  value: number;
};

const initialState: CounterState = {
  value: 0,
};

const counterSlice = createSlice({
  name: "counter",
  initialState,
  reducers: {
    increment: (state) => {
      state.value += 1;
    },

    decrement: (state) => {
      state.value -= 1;
    },

    incrementByAmount: (
      state,
      action: PayloadAction<number>
    ) => {
      state.value += action.payload;
    },
  },
});

export const {
  increment,
  decrement,
  incrementByAmount,
} = counterSlice.actions;

export default counterSlice.reducer;
```

Redux Toolkit uses Immer internally, allowing reducer code to use mutation-like syntax while producing immutable state updates.

Create the store:

```tsx
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "./counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});

export type RootState = ReturnType<
  typeof store.getState
>;

export type AppDispatch = typeof store.dispatch;
```

Provide the store:

```tsx
import { Provider } from "react-redux";
import { store } from "./store";

function App() {
  return (
    <Provider store={store}>
      <Dashboard />
    </Provider>
  );
}
```

Consume the state:

```tsx
import {
  useDispatch,
  useSelector,
} from "react-redux";

import type {
  AppDispatch,
  RootState,
} from "./store";

function Counter() {
  const count = useSelector(
    (state: RootState) => state.counter.value
  );

  const dispatch = useDispatch<AppDispatch>();

  return (
    <div>
      <h2>{count}</h2>

      <button
        type="button"
        onClick={() => dispatch(increment())}
      >
        Increment
      </button>

      <button
        type="button"
        onClick={() => dispatch(decrement())}
      >
        Decrement
      </button>
    </div>
  );
}
```

Redux Toolkit is particularly useful when application state has many coordinated transitions and benefits from centralized debugging.

# 🗁 Zustand

Zustand is a lightweight state management library with a simple store-based API.

It does not require React Context providers for ordinary store usage.

Install:

```bash
npm install zustand
```

Create a store:

```tsx
import { create } from "zustand";

type CounterStore = {
  count: number;
  increment: () => void;
  decrement: () => void;
};

const useCounterStore = create<CounterStore>((set) => ({
  count: 0,

  increment: () =>
    set((state) => ({
      count: state.count + 1,
    })),

  decrement: () =>
    set((state) => ({
      count: state.count - 1,
    })),
}));
```

Consume the store:

```tsx
function Counter() {
  const count = useCounterStore(
    (state) => state.count
  );

  const increment = useCounterStore(
    (state) => state.increment
  );

  return (
    <div>
      <h2>{count}</h2>

      <button type="button" onClick={increment}>
        Increment
      </button>
    </div>
  );
}
```

Zustand is useful when you need shared client state without the additional structure of Redux.

# 🗁 Jotai

Jotai uses atomic state management.

An atom represents an individual piece of state.

Components can subscribe to the atoms they need.

Install:

```bash
npm install jotai
```

Create an atom:

```tsx
import { atom } from "jotai";

export const countAtom = atom(0);
```

Consume and update it:

```tsx
import { useAtom } from "jotai";
import { countAtom } from "./atoms";

function Counter() {
  const [count, setCount] = useAtom(countAtom);

  return (
    <div>
      <h2>{count}</h2>

      <button
        type="button"
        onClick={() => setCount((current) => current + 1)}
      >
        Increment
      </button>
    </div>
  );
}
```

Jotai is useful when state is naturally divided into independent values with specific dependencies.

# 🗁 MobX

MobX is a reactive state management library based on observables.

It tracks state usage and updates observers when relevant observable values change.

Install:

```bash
npm install mobx mobx-react-lite
```

Example:

```tsx
import { makeAutoObservable } from "mobx";

class CounterStore {
  count = 0;

  constructor() {
    makeAutoObservable(this);
  }

  increment() {
    this.count += 1;
  }

  decrement() {
    this.count -= 1;
  }
}

export const counterStore = new CounterStore();
```

Consume the store:

```tsx
import { observer } from "mobx-react-lite";
import { counterStore } from "./counterStore";

const Counter = observer(() => {
  return (
    <div>
      <h2>{counterStore.count}</h2>

      <button
        type="button"
        onClick={() => counterStore.increment()}
      >
        Increment
      </button>
    </div>
  );
});
```

MobX can be useful when managing complex reactive models and relationships between observable values.

# 🗁 XState

XState manages application behavior using finite state machines and statecharts.

It is useful when an application has well-defined states and transitions.

For example, a payment process might have these states:

```text
          Idle
           |
           v
        Processing
         /     \
        v       v
     Success   Failure
        |        |
        v        v
      Done     Retry
```

Install:

```bash
npm install xstate @xstate/react
```

Define a machine:

```tsx
import { createMachine } from "xstate";

export const paymentMachine = createMachine({
  id: "payment",

  initial: "idle",

  states: {
    idle: {
      on: {
        PAY: "processing",
      },
    },

    processing: {
      on: {
        SUCCESS: "success",
        FAILURE: "failure",
      },
    },

    success: {
      type: "final",
    },

    failure: {
      on: {
        RETRY: "processing",
      },
    },
  },
});
```

XState is particularly useful for workflows where arbitrary boolean flags would make valid transitions difficult to enforce.

# 🗁 Global State vs Server State

One of the most important architectural decisions is distinguishing client-side global state from server state.

These are different categories of application data.

**Client state**

Information primarily managed by the frontend.

Examples:

* Theme preferences.
* Sidebar visibility.
* Selected dashboard layout.
* Temporary client-side filters.
* Shopping cart UI state.

**Server state**

Information owned by a backend system and retrieved through network requests.

Examples:

* User profiles.
* Product catalogs.
* Orders.
* Comments.
* Notifications from a backend.

Server state introduces additional concerns:

* Network latency.
* Loading states.
* Errors.
* Cache invalidation.
* Refetching.
* Synchronization.
* Concurrent updates.
* Stale data.

A dedicated server-state library such as TanStack Query is often more suitable for these responsibilities than putting every API response into a general-purpose global store.

# 🗁 TanStack Query for Server State

TanStack Query manages asynchronous server data.

It provides:

* Query caching.
* Background refetching.
* Loading and error states.
* Cache invalidation.
* Mutations.
* Pagination and infinite queries.
* Request deduplication.

Install:

```bash
npm install @tanstack/react-query
```

Create a query client:

```tsx
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Dashboard />
    </QueryClientProvider>
  );
}
```

Fetch server data:

```tsx
import { useQuery } from "@tanstack/react-query";

type User = {
  id: number;
  name: string;
};

async function fetchUsers(): Promise<User[]> {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}

function Users() {
  const {
    data: users,
    isPending,
    isError,
    error,
  } = useQuery({
    queryKey: ["users"],
    queryFn: fetchUsers,
  });

  if (isPending) {
    return <p>Loading users...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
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

This keeps server data management separate from ordinary client-side global state.

# 🗁 Choosing a Global State Solution

Different applications have different requirements.

| Requirement | Suitable solution |
| --- | --- |
| Simple shared values | React Context |
| Shared state with explicit transitions | Context + `useReducer` |
| Complex centralized application state | Redux Toolkit |
| Lightweight shared client state | Zustand |
| Independent reactive state units | Jotai |
| Observable application models | MobX |
| Complex workflows and transitions | XState |
| Remote API data and caching | TanStack Query |

Avoid selecting a library simply because it is popular.

Start with the simplest solution that satisfies the application's actual requirements.

# 🗁 Global State Architecture

A maintainable global state architecture should have clear ownership and boundaries.

Example:

```text
src/
├── app/
│   ├── App.tsx
│   └── providers.tsx
│
├── features/
│   ├── auth/
│   │   ├── authStore.ts
│   │   └── authTypes.ts
│   │
│   ├── cart/
│   │   ├── cartStore.ts
│   │   └── cartTypes.ts
│   │
│   └── products/
│       ├── productQueries.ts
│       └── productTypes.ts
│
├── shared/
│   └── stores/
│
└── main.tsx
```

Possible responsibilities:

* `auth`: authentication-related client state.
* `cart`: shopping cart state.
* `products`: product server-state queries.
* `providers`: application-level provider composition.
* `shared/stores`: genuinely cross-feature client state.

This is an architectural example, not a mandatory folder structure.

Organize state according to feature ownership and application complexity.

# 🗁 Provider Composition

Applications may need several providers.

For example:

* Theme provider.
* Authentication provider.
* Redux provider.
* Query client provider.
* Router provider.

Instead of nesting everything directly inside the application entry point, centralize provider composition.

```tsx
import type { ReactNode } from "react";
import { Provider } from "react-redux";
import { QueryClientProvider } from "@tanstack/react-query";

import { store } from "./store";
import { queryClient } from "./queryClient";
import { ThemeProvider } from "./ThemeProvider";

export function AppProviders({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <Provider store={store}>
      <QueryClientProvider client={queryClient}>
        <ThemeProvider>
          {children}
        </ThemeProvider>
      </QueryClientProvider>
    </Provider>
  );
}
```

Application usage:

```tsx
function App() {
  return (
    <AppProviders>
      <Dashboard />
    </AppProviders>
  );
}
```

Provider composition keeps application setup organized.

# 🗁 Performance Considerations

Global state can introduce unnecessary rendering if subscriptions are too broad.

Consider a Context provider:

```tsx
<ThemeContext.Provider
  value={{ theme, toggleTheme }}
>
  {children}
</ThemeContext.Provider>
```

When the provider's value changes, components consuming that context are notified.

For frequently changing state, broad Context usage can cause unnecessary updates in consumers that do not need every part of the value.

Useful strategies include:

* Split unrelated contexts.
* Keep state close to its consumers.
* Avoid placing rapidly changing state in broad application contexts without considering subscription behavior.
* Use selector-based subscriptions where appropriate.
* Separate server state from client state.
* Avoid unnecessary derived state.
* Profile actual rendering behavior before optimizing.
* Avoid excessive memoization without evidence.

Libraries such as Redux Toolkit, Zustand, and Jotai provide subscription mechanisms that can help components subscribe to specific pieces of state.

# 🗁 Persisting Global State

Some global state should survive page reloads.

Examples include:

* Theme preference.
* Language preference.
* Selected display settings.
* Shopping cart information.

Browser storage options include:

| Storage | Lifetime | Typical use |
| --- | --- | --- |
| React state | Component instance lifetime | Temporary UI state |
| `localStorage` | Across browser sessions | Persistent preferences |
| `sessionStorage` | Current browser tab session | Temporary session data |
| Cookies | Configurable expiration | Server-readable preferences and session identifiers |
| IndexedDB | Persistent browser storage | Larger structured client-side data |

Example using `localStorage`:

```tsx
import { useEffect, useState } from "react";

type Theme = "light" | "dark";

function ThemePreference() {
  const [theme, setTheme] = useState<Theme>(() => {
    const saved = localStorage.getItem("theme");

    return saved === "dark" ? "dark" : "light";
  });

  useEffect(() => {
    localStorage.setItem("theme", theme);
  }, [theme]);

  return (
    <button
      type="button"
      onClick={() =>
        setTheme((current) =>
          current === "light" ? "dark" : "light"
        )
      }
    >
      Theme: {theme}
    </button>
  );
}
```

This example assumes a browser-only React environment. In server-rendered applications, accessing browser storage during initial rendering requires a hydration-safe approach.

Persist only the information that actually needs persistence.

Do not store sensitive authentication credentials or secrets in browser storage without a carefully designed security architecture.

# 🗁 Global State and Authentication

Authentication information is commonly shared across many components.

Examples include:

* Current user profile.
* Authentication status.
* User roles.
* Application permissions.

A simple client-side authentication context might expose:

```tsx
type AuthUser = {
  id: string;
  name: string;
  role: string;
};

type AuthContextValue = {
  user: AuthUser | null;
  isAuthenticated: boolean;
};
```

Components can use this information to adjust their presentation.

```tsx
function UserMenu() {
  const { user } = useAuth();

  if (!user) {
    return <a href="/login">Sign In</a>;
  }

  return <p>Welcome, {user.name}</p>;
}
```

However, client-side global state is not an authorization boundary.

Backend endpoints must independently verify authentication and permissions before allowing protected operations.

# 🗁 Testing Global State

Global state should be tested independently and through its consumers.

For reducer-based state:

```tsx
import { describe, expect, it } from "vitest";

describe("cartReducer", () => {
  it("adds an item to the cart", () => {
    const state = {
      items: [],
    };

    const nextState = cartReducer(state, {
      type: "add",
      item: {
        id: 1,
        name: "Keyboard",
        quantity: 1,
      },
    });

    expect(nextState.items).toHaveLength(1);
    expect(nextState.items[0].name).toBe("Keyboard");
  });
});
```

Important testing scenarios include:

* Initial state.
* Valid state transitions.
* Invalid or unsupported actions.
* Adding and removing items.
* Updating existing records.
* Resetting state.
* Multiple components consuming the same state.
* Provider configuration.
* Persistence behavior.
* Loading and error behavior for server state.

Use integration tests to verify that application components interact correctly with shared state.

# 🗁 Common Global State Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Making everything global | Unnecessary complexity | Keep component-specific state local |
| Using Context for every state problem | Broad update subscriptions may become inefficient | Choose tools based on state requirements |
| Mixing server and client state | Difficult caching and synchronization | Use dedicated server-state management |
| Duplicating the same data in multiple stores | Inconsistent application state | Maintain a clear source of truth |
| Creating one enormous store | Poor separation of responsibilities | Organize state by feature |
| Overusing providers | Difficult application composition | Scope providers appropriately |
| Persisting everything | Stale or unnecessary data | Persist only required state |
| Treating frontend permissions as security | Protected operations can be bypassed | Enforce authorization on the server |
| Selecting libraries without requirements | Unnecessary dependencies and complexity | Start with the simplest suitable solution |

# 🗁 Global State Best Practices

* Identify which components actually need shared information.
* Establish a clear source of truth.
* Keep local state local.
* Use Context for suitable subtree-level sharing.
* Use reducers for complex state transitions.
* Organize external stores around application features.
* Separate client state from server state.
* Avoid duplicating data across state management systems.
* Keep state updates predictable.
* Persist only necessary information.
* Design provider boundaries intentionally.
* Test important state transitions.
* Optimize based on profiling rather than assumptions.
* Keep authorization decisions on the backend.

# 🗁 Practical Exercise: Build a Global Theme System

Create a theme management system using React Context.

Requirements:

* Support light and dark themes.
* Provide a theme toggle.
* Make the theme available to multiple components.
* Apply the theme to the application interface.
* Persist the user's preference.
* Provide a reusable `useTheme()` hook.

# 🗁 Practical Exercise: Build a Shopping Cart Store

Implement a shopping cart using Zustand or Redux Toolkit.

Requirements:

* Add products.
* Remove products.
* Update product quantities.
* Prevent invalid quantities.
* Calculate the total number of items.
* Calculate the total price.
* Clear the cart.
* Share cart information between product, header, and checkout components.

Keep calculated totals derived from the cart data rather than storing duplicate values.

# 🗁 Practical Exercise: Compare State Management Approaches

Implement the same counter feature using:

* React Context with `useState`.
* Context with `useReducer`.
* Redux Toolkit.
* Zustand.
* Jotai.

Compare:

* Setup complexity.
* Component integration.
* Update logic.
* Subscription behavior.
* Testing.
* Maintainability.

The goal is to understand the architectural differences rather than memorize APIs.

# 🗁 Key Takeaways

* Global state is shared application information accessible across multiple components or features.
* It reduces unnecessary prop drilling and provides coordinated state management.
* React Context is useful for sharing values within a component subtree.
* Context combined with `useReducer` provides structured shared state transitions.
* Redux Toolkit offers a predictable centralized state architecture.
* Zustand provides lightweight store-based state management.
* Jotai uses independent atoms for fine-grained state composition.
* MobX uses observable reactive state.
* XState models complex workflows through state machines and statecharts.
* Server state is different from client-side global state and often benefits from dedicated caching tools.
* Global state should have clear ownership, boundaries, and a single source of truth.
* Not every state value belongs in a global store.
