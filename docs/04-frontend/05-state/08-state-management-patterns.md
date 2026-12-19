# State Management Patterns

State management patterns are reusable approaches for organizing, updating, sharing, and synchronizing application state.

As frontend applications grow, state becomes more complex. Components need to share information, asynchronous operations need coordination, and different parts of the application need predictable ways to access and update data.

Without a clear state-management strategy, applications can develop:

* Duplicated state.
* Unnecessary component re-renders.
* Tightly coupled components.
* Inconsistent data.
* Complex prop drilling.
* Difficult-to-maintain update logic.
* Unpredictable asynchronous behavior.

State management patterns provide architectural solutions to these problems.

# 🗁 Why State Management Patterns Matter

Consider an e-commerce application.

Different features need access to related information:

```text
                Application
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
    Products       Cart          Account
       |             |             |
       |             |             |
       v             v             v
   Product List  Cart Items    User Profile
       |             |             |
       +-------------+-------------+
                     |
                     v
                Checkout
```

The cart information may be needed by:

* Product cards.
* Navigation header.
* Cart page.
* Checkout page.
* Order summary.

If every component maintains its own cart state, the application can become inconsistent.

A state-management pattern provides a predictable way to share and update that information.

# 🗁 Local State Pattern

Local state keeps information inside the component that owns it.

React's `useState` is the most common implementation.

Example:

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button
        onClick={() => setCount((current) => current + 1)}
      >
        Increment
      </button>
    </div>
  );
}
```

Use local state when:

* Only one component needs the information.
* The information is temporary.
* The state does not need to survive navigation.
* Sharing it would introduce unnecessary complexity.

Examples include:

* Modal visibility.
* Dropdown visibility.
* Input values.
* Accordion expansion.
* Temporary UI selections.

Local state should be the default choice when broader sharing is unnecessary.

# 🗁 Colocated State Pattern

Colocation means keeping state close to the components that use it.

Instead of placing every state variable in a global store, keep each piece of state near its actual consumers.

Example:

```text
ProductPage
    |
    +-- ProductDetails
    |
    +-- ProductGallery
    |       |
    |       +-- SelectedImage State
    |
    +-- ProductQuantity
    |       |
    |       +-- Quantity State
    |
    +-- AddToCartButton
```

The selected image belongs naturally to the gallery.

The quantity belongs naturally to the quantity selector.

The cart itself may require a broader state-management solution.

Advantages:

* Less unnecessary state sharing.
* Easier component maintenance.
* Smaller state ownership boundaries.
* Fewer unrelated re-renders.
* More reusable components.

Colocation reduces the amount of state that needs to be managed globally.

# 🗁 Lifting State Up Pattern

Lifting state up means moving shared state to the closest common parent of the components that need it.

Example:

```text
             ProductPage
                  |
          Selected Tab State
                  |
          +-------+-------+
          |               |
          v               v
       TabList         TabContent
```

Implementation:

```tsx
import { useState } from "react";

type Tab = "description" | "reviews";

function ProductPage() {
  const [activeTab, setActiveTab] =
    useState<Tab>("description");

  return (
    <div>
      <TabList
        activeTab={activeTab}
        onChange={setActiveTab}
      />

      <TabContent activeTab={activeTab} />
    </div>
  );
}

function TabList({
  activeTab,
  onChange,
}: {
  activeTab: Tab;
  onChange: (tab: Tab) => void;
}) {
  return (
    <div>
      <button
        onClick={() => onChange("description")}
        aria-pressed={activeTab === "description"}
      >
        Description
      </button>

      <button
        onClick={() => onChange("reviews")}
        aria-pressed={activeTab === "reviews"}
      >
        Reviews
      </button>
    </div>
  );
}

function TabContent({
  activeTab,
}: {
  activeTab: Tab;
}) {
  return (
    <div>
      {activeTab === "description"
        ? "Product description"
        : "Customer reviews"}
    </div>
  );
}
```

The parent owns the state, and the children receive values and callbacks through props.

Use lifting state up when:

* Multiple sibling components need the same information.
* The shared state is relatively simple.
* A global store would be excessive.

# 🗁 Props Down and Events Up Pattern

This pattern is also known as unidirectional data flow.

Data moves from parent components to children through props.

Events and callbacks communicate user interactions back to the parent.

```text
          Parent Component
                 |
                 | Props
                 v
          Child Component
                 |
                 | Callback
                 v
          Parent Component
                 |
                 v
            Update State
```

Example:

```tsx
function Parent() {
  const [name, setName] = useState("Alex");

  return (
    <Child
      name={name}
      onNameChange={setName}
    />
  );
}

function Child({
  name,
  onNameChange,
}: {
  name: string;
  onNameChange: (value: string) => void;
}) {
  return (
    <input
      value={name}
      onChange={(event) =>
        onNameChange(event.target.value)
      }
    />
  );
}
```

This approach makes ownership explicit.

The parent owns the state, while the child receives the information and communicates changes through a callback.

# 🗁 Context Provider Pattern

React Context allows components to consume shared information without passing props through every intermediate component.

A provider makes a value available to its descendant components.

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

const ThemeContext =
  createContext<ThemeContextValue | null>(null);

function ThemeProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [theme, setTheme] =
    useState<Theme>("light");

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

Usage:

```tsx
function ThemeButton() {
  const { theme, toggleTheme } = useTheme();

  return (
    <button onClick={toggleTheme}>
      Current theme: {theme}
    </button>
  );
}
```

Context is useful for information shared by many descendants.

Common examples include:

* Theme.
* Locale.
* Authentication information.
* Application configuration.
* Dependency injection.

Context is not automatically a complete replacement for a dedicated state-management library.

# 🗁 Reducer Pattern

The reducer pattern centralizes state transitions in a pure function.

A reducer receives the current state and an action, then returns the next state.

```tsx
import { useReducer } from "react";

type State = {
  count: number;
};

type Action =
  | { type: "INCREMENT" }
  | { type: "DECREMENT" }
  | { type: "RESET" };

const initialState: State = {
  count: 0,
};

function reducer(
  state: State,
  action: Action
): State {
  switch (action.type) {
    case "INCREMENT":
      return {
        count: state.count + 1,
      };

    case "DECREMENT":
      return {
        count: state.count - 1,
      };

    case "RESET":
      return initialState;

    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(
    reducer,
    initialState
  );

  return (
    <div>
      <p>{state.count}</p>

      <button
        onClick={() => dispatch({ type: "INCREMENT" })}
      >
        Increment
      </button>

      <button
        onClick={() => dispatch({ type: "DECREMENT" })}
      >
        Decrement
      </button>

      <button
        onClick={() => dispatch({ type: "RESET" })}
      >
        Reset
      </button>
    </div>
  );
}
```

Use reducers when:

* State contains multiple related properties.
* Updates involve several conditions.
* Multiple components need to trigger related transitions.
* State transitions should be centralized and testable.

Reducers should remain pure: do not perform API calls, mutate external data, or execute other side effects inside them.

# 🗁 Custom Hook Pattern

Custom hooks encapsulate reusable stateful logic.

They allow multiple components to share behavior without sharing the same state instance.

Example:

```tsx
import { useState } from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount((current) => current + 1);
  }

  function decrement() {
    setCount((current) => current - 1);
  }

  function reset() {
    setCount(initialValue);
  }

  return {
    count,
    increment,
    decrement,
    reset,
  };
}
```

Usage:

```tsx
function Counter() {
  const {
    count,
    increment,
    decrement,
    reset,
  } = useCounter();

  return (
    <div>
      <p>{count}</p>

      <button onClick={increment}>
        +
      </button>

      <button onClick={decrement}>
        -
      </button>

      <button onClick={reset}>
        Reset
      </button>
    </div>
  );
}
```

Each component calling `useCounter()` receives its own state instance.

A custom hook shares logic, not automatically the state itself.

# 🗁 External Store Pattern

An external store keeps state outside individual React components.

Components subscribe to the store and receive updates when relevant state changes.

```text
             External Store
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Header   CartPage  Checkout
```

Examples of external state-management libraries include:

* Zustand.
* Redux Toolkit.
* Jotai.
* Valtio.

External stores are useful when:

* Many distant components need shared client state.
* State transitions are complex.
* State needs centralized inspection.
* State updates should be independent of component hierarchy.

The React `useSyncExternalStore` hook provides a built-in way to subscribe to external stores safely.

# 🗁 Zustand Pattern

Zustand is a lightweight state-management library.

It provides a store that components can access through hooks.

Install:

```bash
npm install zustand
```

Create a store:

```tsx
import { create } from "zustand";

type CartState = {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
};

const useCartStore = create<CartState>((set) => ({
  count: 0,

  increment: () =>
    set((state) => ({
      count: state.count + 1,
    })),

  decrement: () =>
    set((state) => ({
      count: state.count - 1,
    })),

  reset: () =>
    set({
      count: 0,
    }),
}));
```

Consume the store:

```tsx
function CartCounter() {
  const count = useCartStore(
    (state) => state.count
  );

  const increment = useCartStore(
    (state) => state.increment
  );

  return (
    <button onClick={increment}>
      Cart Items: {count}
    </button>
  );
}
```

Selectors allow components to subscribe to specific pieces of state.

This can reduce unnecessary re-renders when unrelated store properties change.

# 🗁 Redux Toolkit Pattern

Redux Toolkit is the recommended standard approach for writing Redux applications.

It provides structured state updates, slices, reducers, and middleware integration.

Install:

```bash
npm install @reduxjs/toolkit react-redux
```

Create a slice:

```tsx
import {
  createSlice,
  type PayloadAction,
} from "@reduxjs/toolkit";

type CartState = {
  count: number;
};

const initialState: CartState = {
  count: 0,
};

const cartSlice = createSlice({
  name: "cart",

  initialState,

  reducers: {
    increment(state) {
      state.count += 1;
    },

    decrement(state) {
      state.count -= 1;
    },

    setCount(
      state,
      action: PayloadAction<number>
    ) {
      state.count = action.payload;
    },
  },
});

export const {
  increment,
  decrement,
  setCount,
} = cartSlice.actions;

export default cartSlice.reducer;
```

Redux Toolkit uses Immer internally, allowing reducer code to express immutable updates using mutation-like syntax.

The actual Redux state remains immutable.

Redux Toolkit is useful for applications that benefit from a centralized, structured state architecture and a mature ecosystem.

# 🗁 Atomic State Pattern

Atomic state management divides application state into small independent units called atoms.

Each atom represents an individual piece of state.

Instead of maintaining one large global state object, components subscribe to the atoms they need.

```text
              Application State
                     |
          +----------+----------+
          |          |          |
          v          v          v
       User Atom  Theme Atom  Cart Atom
```

Libraries that support this pattern include:

* Jotai.
* Recoil.

Jotai example:

```tsx
import { atom, useAtom } from "jotai";

const countAtom = atom(0);

function Counter() {
  const [count, setCount] = useAtom(countAtom);

  return (
    <button
      onClick={() =>
        setCount((current) => current + 1)
      }
    >
      Count: {count}
    </button>
  );
}
```

All components using the same atom access the same state.

Atomic state is useful when application state consists of many independently updated values.

# 🗁 Server State Pattern

Server state represents information owned by a backend system.

Examples include:

* User profiles.
* Product lists.
* Orders.
* Comments.
* Inventory.
* Notifications.

Unlike ordinary client state, server state has additional concerns:

* Network requests.
* Caching.
* Stale data.
* Request deduplication.
* Background refetching.
* Pagination.
* Optimistic updates.
* Synchronization with backend changes.

A dedicated server-state library can manage these concerns.

Common options include:

* TanStack Query.
* SWR.
* RTK Query.

Example using TanStack Query:

```tsx
import {
  useQuery,
} from "@tanstack/react-query";

type Product = {
  id: number;
  name: string;
};

async function fetchProducts(): Promise<Product[]> {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to load products");
  }

  return response.json();
}

function ProductList() {
  const {
    data,
    isPending,
    isError,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (isError) {
    return <p>Unable to load products.</p>;
  }

  return (
    <ul>
      {data.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

Server state should generally remain separate from ordinary client UI state.

For example, product data belongs to server state, while the currently selected product tab may belong to local UI state.

# 🗁 URL State Pattern

Some application state belongs in the URL.

Examples include:

* Search queries.
* Filters.
* Pagination.
* Sorting.
* Selected categories.
* Shareable tabs.
* Resource identifiers.

Example URL:

```text
/products?category=electronics&page=2&sort=price
```

The URL represents the current filter and pagination state.

Benefits include:

* Shareable application state.
* Browser history support.
* Bookmarkable views.
* Better navigation behavior.
* Easier restoration after refresh.

Use URL state when the information should be represented by a navigable or shareable location.

Avoid placing sensitive information in query parameters.

# 🗁 Derived State Pattern

Derived state is calculated from existing state rather than maintained independently.

Example:

```tsx
const [price, setPrice] = useState(100);
const [quantity, setQuantity] = useState(2);

const total = price * quantity;
```

The total is derived from price and quantity.

Avoid maintaining it as separate state:

```tsx
// Usually unnecessary
const [total, setTotal] = useState(200);
```

Maintaining duplicated values creates synchronization problems.

Another example:

```tsx
const [products, setProducts] = useState<Product[]>([]);
const [search, setSearch] = useState("");

const filteredProducts = products.filter((product) =>
  product.name
    .toLowerCase()
    .includes(search.toLowerCase())
);
```

The filtered list is derived from the products and search query.

For expensive calculations, `useMemo` can be considered after measuring or identifying a meaningful performance need.

# 🗁 State Normalization Pattern

Normalization organizes relational data into a structure where each entity is stored once and referenced by its identifier.

Consider this nested structure:

```tsx
const orders = [
  {
    id: 1,
    customer: {
      id: 10,
      name: "Alex",
    },
    products: [
      {
        id: 100,
        name: "Laptop",
      },
    ],
  },
];
```

If the same customer appears in many orders, the customer information may be duplicated.

A normalized structure separates entities:

```tsx
const state = {
  customers: {
    10: {
      id: 10,
      name: "Alex",
    },
  },

  products: {
    100: {
      id: 100,
      name: "Laptop",
    },
  },

  orders: {
    1: {
      id: 1,
      customerId: 10,
      productIds: [100],
    },
  },
};
```

Benefits include:

* Reduced duplication.
* Easier entity updates.
* Consistent relationships.
* Simpler lookup by identifier.

Normalization is particularly useful for complex relational application data.

# 🗁 Optimistic Update Pattern

Optimistic updates immediately update the UI before the server confirms the operation.

This makes interfaces feel more responsive.

Example scenario:

```text
User clicks Like
       |
       v
Update UI immediately
       |
       v
Send API request
       |
   +---+---+
   |       |
Success   Failure
   |       |
   v       v
Keep UI   Roll Back
```

Example using TanStack Query:

```tsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

type Todo = {
  id: number;
  title: string;
  completed: boolean;
};

function useToggleTodo() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (todo: Todo) => {
      const response = await fetch(
        `/api/todos/${todo.id}`,
        {
          method: "PATCH",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({
            completed: !todo.completed,
          }),
        }
      );

      if (!response.ok) {
        throw new Error("Unable to update todo");
      }

      return response.json();
    },

    onMutate: async (todo) => {
      await queryClient.cancelQueries({
        queryKey: ["todos"],
      });

      const previousTodos =
        queryClient.getQueryData<Todo[]>(["todos"]);

      queryClient.setQueryData<Todo[]>(
        ["todos"],
        (current = []) =>
          current.map((item) =>
            item.id === todo.id
              ? {
                  ...item,
                  completed: !item.completed,
                }
              : item
          )
      );

      return {
        previousTodos,
      };
    },

    onError: (_error, _todo, context) => {
      if (context?.previousTodos) {
        queryClient.setQueryData(
          ["todos"],
          context.previousTodos
        );
      }
    },

    onSettled: () => {
      queryClient.invalidateQueries({
        queryKey: ["todos"],
      });
    },
  });
}
```

This example updates the cached todo list immediately and restores the previous data if the request fails.

Optimistic updates are useful for:

* Likes.
* Favorites.
* Todo completion.
* Cart interactions.
* Simple inline editing.

They require careful handling when multiple concurrent updates affect the same data.

# 🗁 Persistence Pattern

Persistence stores selected state beyond the lifetime of a component or application session.

Common storage options include:

| Storage | Typical use |
| --- | --- |
| localStorage | Persistent browser preferences |
| sessionStorage | Temporary tab-specific state |
| IndexedDB | Larger structured browser data |
| Cookies | Small values and server-readable session information |
| Backend database | Durable application data |

Example:

```tsx
import { useState } from "react";

function usePersistentTheme() {
  const [theme, setTheme] = useState(() => {
    const savedTheme = localStorage.getItem("theme");

    return savedTheme === "dark"
      ? "dark"
      : "light";
  });

  function updateTheme(
    nextTheme: "light" | "dark"
  ) {
    setTheme(nextTheme);

    localStorage.setItem(
      "theme",
      nextTheme
    );
  }

  return {
    theme,
    updateTheme,
  };
}
```

This simple browser-only example reads and writes the theme.

In server-rendered applications such as Next.js, browser storage must only be accessed in a client-side context. The initial server-rendered output should also remain consistent with the initial client render to avoid hydration mismatches.

Do not persist every state value automatically.

Passwords, access tokens, and sensitive information require appropriate security and storage strategies.

# 🗁 State Synchronization Pattern

State synchronization keeps related representations of data consistent.

For example:

```text
          Backend Database
                  |
                  v
             API Response
                  |
                  v
             Query Cache
                  |
                  v
            React Components
```

When data changes, the application may need to update or invalidate the corresponding cached information.

Synchronization can happen through:

* Query invalidation.
* Refetching.
* WebSocket events.
* Server-Sent Events.
* Optimistic updates.
* Explicit cache updates.

For example, after creating a product, the application may invalidate the products query so the latest server data can be fetched.

Avoid maintaining multiple independent copies of the same information without a clear synchronization strategy.

# 🗁 State Machine Pattern

State machines model workflows using explicit states and transitions.

They are useful for interactions with clearly defined stages.

Examples include:

* Login.
* Checkout.
* File uploads.
* Payment processing.
* Multi-step forms.
* Media playback.

Example:

```text
idle
  |
  v
loading
  |
  +------+
  |      |
  v      v
success error
           |
           v
          retry
```

React's `useReducer` can handle simple state-machine logic, while XState provides more advanced statechart capabilities.

Use state machines when workflow transitions are more important than simply storing independent values.

# 🗁 Compound Component Pattern

Compound components are related components that work together while sharing state through a common parent or context.

Example:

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
    Profile content
  </Tabs.Content>

  <Tabs.Content value="settings">
    Settings content
  </Tabs.Content>
</Tabs>
```

The parent component manages the active tab, while child components consume the shared state.

This pattern is useful for reusable UI systems such as:

* Tabs.
* Accordions.
* Menus.
* Dropdowns.
* Dialogs.
* Select components.

Compound components are a component-architecture pattern that often works together with Context.

# 🗁 State Ownership Pattern

Every piece of application state should have a clear owner.

Consider a product page:

| State | Appropriate owner |
| --- | --- |
| Selected image | Product gallery |
| Selected tab | Product page or tabs component |
| Quantity | Quantity selector or product form |
| Product details | Server-state cache |
| Cart contents | Shared cart store or application state |
| Search query | URL |
| Modal visibility | Modal owner |
| Authentication session | Authentication system |

Good state ownership prevents unnecessary duplication and unclear update responsibilities.

A useful principle is to place state at the narrowest level that satisfies its consumers.

# 🗁 Choosing the Right Pattern

Different patterns solve different problems.

| Requirement | Recommended pattern |
| --- | --- |
| One component owns the state | Local state |
| Several sibling components need state | Lifting state up |
| Distant descendants need shared values | Context |
| Complex related state transitions | Reducer |
| Reusable stateful logic | Custom hook |
| Application-wide client state | External store |
| Independent shared state values | Atomic state |
| Backend-owned data | Server-state management |
| Shareable navigation state | URL state |
| Calculated values | Derived state |
| Relational data with repeated entities | Normalized state |
| Immediate UI feedback | Optimistic updates |
| State must survive refresh | Persistence |
| Complex workflow transitions | State machine |
| Coordinated reusable UI components | Compound components |

These patterns are not mutually exclusive.

A single application can use local state, Context, an external store, URL state, and server-state caching together.

# 🗁 Example: E-Commerce State Architecture

Consider a moderately complex e-commerce frontend.

```text
                    E-Commerce App
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
      Client State     Server State      URL State
          |                |                |
      +---+---+        +---+---+        +---+---+
      |       |        |       |        |       |
      v       v        v       v        v       v
     Cart   Theme   Products Orders  Search  Filters
      |
      v
   Checkout
      |
      v
 State Machine
```

A practical implementation might use:

| Concern | Solution |
| --- | --- |
| Cart and shared client state | Zustand |
| Product and order data | TanStack Query |
| Search and filtering | URL search parameters |
| Theme | Context or persisted client state |
| Gallery selection | Local state |
| Checkout workflow | Reducer or XState |
| Form validation | React Hook Form and Zod |

This separation gives each kind of state an appropriate management strategy.

# 🗁 State Management Anti-Patterns

An anti-pattern is a common implementation approach that introduces unnecessary complexity or maintenance problems.

**Putting everything in global state**

Not every state value needs to be shared across the application.

**Duplicating server data**

Keeping independent copies of the same backend data can cause synchronization problems.

**Excessive prop drilling**

Passing the same information through many unrelated component layers can make component interfaces difficult to maintain.

**Overusing Context**

Putting frequently changing, unrelated values into one large Context can cause broad consumer re-renders.

**Storing derived values independently**

Duplicating calculated values introduces unnecessary synchronization work.

**Mixing server and client state**

Backend-owned data and temporary interface state have different lifecycles and requirements.

**Creating overly complex abstractions**

Introducing multiple state libraries or elaborate state layers for a small application can make development harder rather than easier.

# 🗁 State Management Best Practices

* Identify the owner of every important state value.
* Keep state as local as practical.
* Lift state only when components need to share it.
* Use Context for appropriate shared descendant dependencies.
* Use reducers for complex transitions.
* Use external stores when shared client state justifies them.
* Keep server state separate from ordinary UI state.
* Use URL state for shareable navigation information.
* Derive values instead of duplicating them.
* Normalize complex relational data when appropriate.
* Avoid unnecessary persistence.
* Keep state transitions predictable.
* Avoid mutating state directly.
* Use selectors to subscribe to relevant external-store data.
* Test important state transitions.
* Choose tools based on application complexity rather than popularity.

# 🗁 Practical Exercise: Choose State Ownership

Design the state architecture for a dashboard containing:

* Sidebar visibility.
* User profile.
* Notification count.
* Search filters.
* Current page.
* Table sorting.
* User preferences.
* Dashboard analytics.
* Modal visibility.

For each item, decide whether it belongs to:

* Local state.
* Shared client state.
* Context.
* Server state.
* URL state.
* Persisted state.

Explain why you chose each location.

# 🗁 Practical Exercise: Build a Cart Store

Create a reusable cart store using Zustand.

Requirements:

* Add products.
* Remove products.
* Update quantities.
* Calculate subtotal.
* Calculate total item count.
* Clear the cart.
* Share cart state between the header and checkout page.

Keep calculated values derived from the cart items rather than maintaining unnecessary duplicate state.

# 🗁 Practical Exercise: Build a State Architecture

Create a small e-commerce frontend using multiple state-management patterns.

Requirements:

* React local state for product gallery selection.
* URL state for search and filters.
* TanStack Query for product fetching.
* Zustand for cart management.
* React Hook Form for checkout form state.
* Zod for validation.
* A reducer or state machine for checkout workflow.

Document the ownership and lifecycle of each state category.

# 🗁 Key Takeaways

* State-management patterns provide reusable approaches to organizing application state.
* Local state should be the default for component-specific information.
* Colocation keeps state near its consumers.
* Lifting state up allows sibling components to share information.
* Props down and events up provide unidirectional data flow.
* Context shares values across descendant components.
* Reducers centralize related state transitions.
* Custom hooks encapsulate reusable stateful logic.
* External stores manage shared client state outside component hierarchies.
* Atomic state divides shared state into independent units.
* Server state should be managed according to its caching and synchronization requirements.
* URL state makes navigation-related information shareable.
* Derived state avoids unnecessary duplication.
* Normalization helps manage complex relational data.
* Optimistic updates improve perceived responsiveness.
* Persistence allows selected state to survive component or application lifecycles.
* State machines provide explicit workflow transitions.
* Good state architecture gives every piece of state a clear owner.
* Multiple patterns can coexist in the same application.
