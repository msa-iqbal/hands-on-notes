# State Management

State management is the discipline of organizing how application data is stored, updated, shared, and synchronized throughout a frontend application.

In React applications, state management determines how components access information, respond to changes, and maintain consistent UI behavior.

A small application may work perfectly with React's built-in `useState` hook. However, as an application grows, multiple components may depend on the same data, asynchronous operations become more complex, and state transitions become harder to coordinate.

A well-designed state management architecture provides predictable updates, clear ownership, maintainable component boundaries, and reliable application behavior.

# 🗁 Understanding State Management

Consider an e-commerce application.

Users can:

* Browse products.
* Add products to a cart.
* Update quantities.
* Remove products.
* Apply discount codes.
* View checkout information.

Different components need access to related information.

```text
                    Application
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      Navbar          Products        Checkout
          |              |              |
          v              v              v
      Cart Count    Add to Cart     Order Summary
          |              |              |
          +--------------+--------------+
                         |
                         v
                    Cart State
```

Without a shared state management strategy, each component might maintain its own cart information.

This can produce inconsistent values.

For example:

* The navbar displays three products.
* The cart page displays two products.
* The checkout page calculates a different total.

A centralized source of truth helps prevent these inconsistencies.

# 🗁 State Management Responsibilities

A state management solution generally handles several responsibilities.

**State storage**

Maintains application information.

```tsx
const [count, setCount] = useState(0);
```

**State updates**

Changes information through defined operations.

```tsx
setCount((current) => current + 1);
```

**State distribution**

Makes information available to the components that need it.

```tsx
const theme = useTheme();
```

**State synchronization**

Keeps related application areas consistent.

For example, updating a shopping cart should update its count and calculated total.

**State persistence**

Preserves selected information across page reloads or application sessions when required.

**State transitions**

Defines how the application moves from one state to another.

For example:

```text
Idle → Loading → Success
              ↘ Error
```

# 🗁 Built-in React State Management

React provides several built-in tools for managing state.

| API | Primary responsibility |
| --- | --- |
| `useState` | Manage simple component state |
| `useReducer` | Manage complex state transitions |
| `useContext` | Share values across a component tree |
| `useRef` | Maintain mutable values without triggering rendering |
| Custom hooks | Encapsulate reusable stateful logic |
| `useSyncExternalStore` | Subscribe to external stores |

These APIs can handle many application requirements without requiring an external state management library.

Example using `useState`:

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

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

For simple component-level state, this is usually sufficient.

# 🗁 State Management with useReducer

`useReducer` is useful when state transitions involve multiple related values or complex update rules.

Instead of defining separate state setters for every operation, a reducer processes actions and returns the next state.

Example:

```tsx
import { useReducer } from "react";

type State = {
  count: number;
};

type Action =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "reset" };

function reducer(state: State, action: Action): State {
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
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, {
    count: 0,
  });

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

The reducer defines the rules for changing the state.

This approach is useful when several operations affect the same state structure.

# 🗁 State Management with Context API

React Context allows components to access shared values without passing props through every intermediate component.

Example:

```tsx
import {
  createContext,
  useContext,
  useState,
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

Any descendant component can access the shared theme:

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

Context is useful for distributing shared values, but it does not automatically provide all the features of a dedicated state management library.

For example, it does not automatically provide:

* Advanced state selectors.
* Middleware.
* Time-travel debugging.
* Server-state caching.
* Request deduplication.
* Persistence management.

# 🗁 External State Management Libraries

External libraries provide additional capabilities for managing application state.

Popular options include:

| Library | Main approach | Common use cases |
| --- | --- | --- |
| Redux Toolkit | Centralized predictable store | Large application state |
| Zustand | Lightweight external store | Shared client state |
| Jotai | Atomic state | Independent reactive state |
| MobX | Observable state | Reactive application models |
| XState | State machines and actors | Complex workflows |
| TanStack Query | Server-state management | API data and caching |

These libraries solve different problems.

They should not be treated as interchangeable alternatives.

# 🗁 Redux Toolkit

Redux Toolkit is the recommended approach for writing Redux applications.

It provides utilities that simplify store configuration, reducer creation, immutable updates, and asynchronous workflows.

Important concepts include:

* Store.
* Slice.
* Reducer.
* Action.
* Dispatch.
* Selector.
* Middleware.

Example slice:

```tsx
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

type CartItem = {
  id: number;
  name: string;
  quantity: number;
};

type CartState = {
  items: CartItem[];
};

const initialState: CartState = {
  items: [],
};

const cartSlice = createSlice({
  name: "cart",
  initialState,
  reducers: {
    addItem(state, action: PayloadAction<CartItem>) {
      const existingItem = state.items.find(
        (item) => item.id === action.payload.id
      );

      if (existingItem) {
        existingItem.quantity += action.payload.quantity;
      } else {
        state.items.push(action.payload);
      }
    },

    removeItem(state, action: PayloadAction<number>) {
      state.items = state.items.filter(
        (item) => item.id !== action.payload
      );
    },

    clearCart(state) {
      state.items = [];
    },
  },
});

export const {
  addItem,
  removeItem,
  clearCart,
} = cartSlice.actions;

export default cartSlice.reducer;
```

Redux Toolkit uses Immer internally, allowing reducer logic to use mutation-like syntax while producing immutable state updates.

Store configuration:

```tsx
import { configureStore } from "@reduxjs/toolkit";
import cartReducer from "./cartSlice";

export const store = configureStore({
  reducer: {
    cart: cartReducer,
  },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

Application provider:

```tsx
import { Provider } from "react-redux";
import { store } from "./store";

function App() {
  return (
    <Provider store={store}>
      <ShoppingApplication />
    </Provider>
  );
}
```

Using the store:

```tsx
import { useDispatch, useSelector } from "react-redux";
import type { RootState, AppDispatch } from "./store";
import { addItem } from "./cartSlice";

function ProductButton() {
  const dispatch = useDispatch<AppDispatch>();

  const cartItems = useSelector(
    (state: RootState) => state.cart.items
  );

  return (
    <div>
      <p>Cart items: {cartItems.length}</p>

      <button
        type="button"
        onClick={() =>
          dispatch(
            addItem({
              id: 1,
              name: "Keyboard",
              quantity: 1,
            })
          )
        }
      >
        Add to Cart
      </button>
    </div>
  );
}
```

Redux Toolkit is particularly useful when an application requires explicit state transitions, centralized state ownership, middleware, and mature debugging capabilities.

# 🗁 Zustand

Zustand is a lightweight state management library that provides a simple store API.

It does not require wrapping the entire application in a provider for ordinary store usage.

Example:

```tsx
import { create } from "zustand";

type CartItem = {
  id: number;
  name: string;
  quantity: number;
};

type CartStore = {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (id: number) => void;
  clearCart: () => void;
};

const useCartStore = create<CartStore>((set) => ({
  items: [],

  addItem: (item) =>
    set((state) => ({
      items: [...state.items, item],
    })),

  removeItem: (id) =>
    set((state) => ({
      items: state.items.filter(
        (item) => item.id !== id
      ),
    })),

  clearCart: () => set({ items: [] }),
}));
```

Using the store:

```tsx
function Cart() {
  const items = useCartStore((state) => state.items);

  return (
    <div>
      <h2>Shopping Cart</h2>

      {items.map((item) => (
        <p key={item.id}>
          {item.name} × {item.quantity}
        </p>
      ))}
    </div>
  );
}
```

Updating the store:

```tsx
function AddToCartButton() {
  const addItem = useCartStore((state) => state.addItem);

  return (
    <button
      type="button"
      onClick={() =>
        addItem({
          id: 1,
          name: "Keyboard",
          quantity: 1,
        })
      }
    >
      Add to Cart
    </button>
  );
}
```

Zustand is useful when an application needs shared client state without the additional structure of a larger state management architecture.

# 🗁 Jotai

Jotai uses atomic state.

Instead of maintaining one large centralized state object, developers create independent atoms that components can read and update.

Example:

```tsx
import { atom, useAtom } from "jotai";

const countAtom = atom(0);

function Counter() {
  const [count, setCount] = useAtom(countAtom);

  return (
    <div>
      <p>Count: {count}</p>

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

Derived atoms can calculate values from other atoms:

```tsx
import { atom } from "jotai";

const priceAtom = atom(100);
const quantityAtom = atom(2);

const totalAtom = atom((get) => {
  return get(priceAtom) * get(quantityAtom);
});
```

This makes Jotai useful for applications with independently managed state values and derived relationships.

# 🗁 MobX

MobX is a reactive state management library based on observable state.

When observable data changes, dependent computations and components can react automatically.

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

  get doubleCount() {
    return this.count * 2;
  }
}

const counterStore = new CounterStore();
```

React integration:

```tsx
import { observer } from "mobx-react-lite";

const Counter = observer(() => {
  return (
    <div>
      <p>{counterStore.count}</p>
      <p>Double: {counterStore.doubleCount}</p>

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

MobX is useful when an application benefits from observable models and reactive derived computations.

# 🗁 State Machines with XState

State machines model application behavior using explicitly defined states and transitions.

For example, a login workflow might contain:

```text
Idle
 |
 v
Submitting
 |       \
 v        v
Success   Error
```

A state machine helps prevent invalid combinations of state.

For example, instead of maintaining independent booleans:

```tsx
const [isLoading, setIsLoading] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);
const [isError, setIsError] = useState(false);
```

Use one explicit status:

```tsx
type LoginStatus =
  | "idle"
  | "submitting"
  | "success"
  | "error";
```

Now the application cannot accidentally represent itself as simultaneously loading, successful, and failed through these independent status values.

State-machine libraries such as XState provide more advanced tools for defining transitions, guards, actors, and asynchronous workflows.

They are particularly useful for complex interactions, multi-step processes, and business workflows.

# 🗁 Server-State Management

Server state should be treated differently from client-owned application state.

Consider a product catalog fetched from an API.

A traditional implementation may manually manage:

* Data.
* Loading.
* Errors.
* Cache.
* Refetching.
* Background updates.
* Request cancellation.

A server-state library handles many of these responsibilities.

For example, TanStack Query:

```tsx
import {
  useQuery,
} from "@tanstack/react-query";

function Products() {
  const {
    data,
    isPending,
    isError,
    error,
  } = useQuery({
    queryKey: ["products"],
    queryFn: async () => {
      const response = await fetch("/api/products");

      if (!response.ok) {
        throw new Error("Failed to fetch products.");
      }

      return response.json();
    },
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <ul>
      {data.map((product: { id: number; name: string }) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

TanStack Query manages server-data caching and synchronization separately from ordinary client UI state.

# 🗁 State Management vs Server-State Management

These concepts are related but serve different responsibilities.

| Concern | Client-state management | Server-state management |
| --- | --- | --- |
| Ownership | Frontend application | Remote system |
| Examples | Theme, modal, cart UI | Users, products, orders |
| Updates | Local actions | Network requests and mutations |
| Caching | Application-dependent | Important built-in concern |
| Synchronization | Component and store coordination | Server synchronization |
| Staleness | Usually not applicable in the same way | Important consideration |
| Common tools | Zustand, Redux, Context | TanStack Query, SWR |

A common architecture uses both.

For example:

* Zustand manages a temporary shopping cart UI state.
* TanStack Query manages product and inventory data from the server.
* URL parameters manage product filters.
* React state manages whether a filter panel is expanded.

# 🗁 State Persistence

Sometimes state needs to survive browser refreshes or application restarts.

Common persistence mechanisms include:

**Local storage**

Persists string data in the browser across sessions.

```tsx
localStorage.setItem("theme", "dark");

const theme = localStorage.getItem("theme");
```

**Session storage**

Persists data within the current browser tab's session.

```tsx
sessionStorage.setItem("active-tab", "settings");
```

**IndexedDB**

Provides structured browser storage for larger or more complex client-side data.

**Backend persistence**

Stores authoritative application information on the server, often in a database.

Choose persistence based on the importance, sensitivity, size, and lifetime of the data.

Do not treat browser storage as a secure place for sensitive authentication credentials.

# 🗁 Performance Considerations

State architecture can affect application rendering performance.

Important considerations include:

* Avoid unnecessary global state updates.
* Select only the store values a component needs.
* Avoid creating overly broad Context dependencies.
* Keep frequently changing state close to its consumers.
* Use memoization only when it addresses a measured problem.
* Avoid duplicating large data structures unnecessarily.
* Normalize relational data when appropriate.
* Use stable identifiers for collection items.
* Avoid expensive calculations during every render when they become a measured bottleneck.

For example, a Zustand component can subscribe to a specific value:

```tsx
function CartCount() {
  const count = useCartStore(
    (state) => state.items.length
  );

  return <span>{count}</span>;
}
```

Selecting a specific value can reduce unnecessary updates compared with subscribing to the entire store.

# 🗁 State Management Architecture for Real Applications

A practical frontend architecture may organize state responsibilities like this:

```text
Application
    |
    +-- Local UI State
    |      |
    |      +-- useState
    |      +-- useReducer
    |
    +-- Shared Client State
    |      |
    |      +-- Zustand / Redux Toolkit
    |      +-- Context
    |
    +-- Server State
    |      |
    |      +-- TanStack Query / SWR
    |
    +-- URL State
    |      |
    |      +-- Search Parameters
    |      +-- Route Parameters
    |
    +-- Form State
           |
           +-- React Hook Form
           +-- Formik
```

This architecture separates different kinds of state according to their ownership and requirements.

It does not mean every project needs every library.

A smaller application may use only React state and Context. A large application may benefit from dedicated solutions for server data, complex forms, and shared client state.

# 🗁 State Management Best Practices

* Start with React's built-in state tools.
* Introduce external libraries when requirements justify them.
* Separate client state from server state.
* Establish clear state ownership.
* Keep local interactions local.
* Use selectors to subscribe to relevant data.
* Prefer immutable state updates.
* Avoid duplicated and derived state.
* Model complex workflows explicitly.
* Keep asynchronous behavior predictable.
* Persist only information that genuinely needs persistence.
* Test reducers, actions, selectors, and important state transitions.
* Document important architectural decisions.

# 🗁 Common State Management Mistakes

| Mistake | Consequence | Better approach |
| --- | --- | --- |
| Using one global store for everything | Excessive coupling | Separate state by responsibility |
| Mixing server and client state | Unclear data ownership | Use appropriate tools for each |
| Introducing Redux into every project | Unnecessary complexity | Choose tools according to requirements |
| Storing derived values | Synchronization problems | Calculate derived data |
| Mutating state incorrectly | Unreliable rendering | Use immutable updates |
| Using Context for every update | Broad component subscriptions | Use appropriate state selectors or stores |
| Persisting all application data | Storage and consistency problems | Persist selectively |
| Ignoring loading and error states | Incomplete UI behavior | Model asynchronous states explicitly |
| Overusing memoization | More complexity without measurable benefit | Optimize based on profiling |

# 🗁 Practical Exercise: Build a Shopping Cart Store

Create a shopping cart using Zustand or Redux Toolkit.

The store should support:

* Adding products.
* Removing products.
* Updating quantities.
* Clearing the cart.
* Calculating item counts.
* Calculating the total price.
* Preventing invalid quantities.

Requirements:

* Use TypeScript.
* Define clear state types.
* Keep derived values synchronized through selectors or calculations.
* Avoid mutating state outside the library's supported update mechanism.
* Write tests for the important operations.

# 🗁 Practical Exercise: Compare State Management Libraries

Implement the same counter or shopping cart using:

* React Context and `useReducer`.
* Redux Toolkit.
* Zustand.
* Jotai.

Compare:

* Setup complexity.
* State organization.
* Component integration.
* Update patterns.
* Performance characteristics.
* Developer experience.
* Testing requirements.

Choose the most appropriate approach for a small application and a larger application.

# 🗁 Practical Exercise: Design a Dashboard State Architecture

Design a dashboard with:

* Authentication.
* User preferences.
* Sidebar navigation.
* Notifications.
* Search filters.
* Paginated tables.
* API data.
* Editable forms.

Identify the appropriate state management strategy for each feature.

Explain which values belong in local state, global state, server state, URL state, and form state.

# 🗁 Key Takeaways

* State management organizes how frontend application data is stored, updated, shared, and synchronized.
* React provides built-in tools including `useState`, `useReducer`, and `useContext`.
* Redux Toolkit provides structured centralized state management.
* Zustand offers lightweight shared client state.
* Jotai uses independent reactive atoms.
* MobX provides observable reactive state.
* XState models complex workflows through state machines and transitions.
* TanStack Query and SWR focus on server-state management.
* Different state categories often require different management strategies.
* State architecture should prioritize clear ownership, predictable updates, performance, and maintainability.
* The best state management solution is the simplest architecture that satisfies the application's actual requirements.
