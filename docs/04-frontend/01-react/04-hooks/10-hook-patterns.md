# React Hook Patterns

React Hooks provide a flexible way to manage state, synchronize components with external systems, access shared data, and organize reusable logic.

As React applications grow, using Hooks effectively requires more than understanding individual APIs. Developers must also understand how to combine Hooks, structure their dependencies, organize state, and avoid unnecessary complexity.

This document covers practical Hook patterns that help build maintainable, predictable, and scalable React applications.

# 🗁 What Are Hook Patterns?

Hook patterns are reusable approaches for organizing and combining React Hooks to solve common development problems.

They help developers:

* Separate application logic from presentation.
* Reuse stateful behavior.
* Manage complex state transitions.
* Synchronize with external systems.
* Avoid unnecessary rendering work.
* Organize dependencies.
* Build reusable abstractions.
* Improve component maintainability.

Common patterns include:

* State initialization patterns.
* Functional state updates.
* Derived state.
* State reducer patterns.
* Custom Hook composition.
* Effect synchronization.
* Subscription patterns.
* Shared state through Context.
* Memoization patterns.
* Controlled and uncontrolled state.
* Previous-value tracking.
* Resource cleanup.

# 🗁 State Initialization Pattern

State initialization is the process of defining the initial value of a component's state.

For simple values, initialize state directly.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return <h2>{count}</h2>;
}
```

For expensive initial calculations, use lazy initialization.

```jsx
function createInitialState() {
  console.log("Initializing state...");

  return {
    count: 0,
    history: [],
    settings: {
      theme: "light"
    }
  };
}

function Counter() {
  const [state, setState] = useState(
    createInitialState
  );

  return <h2>{state.count}</h2>;
}
```

Passing the initializer function allows React to use its result as the initial state rather than recalculating it on every render.

For `useReducer`, use the optional third argument:

```jsx
const [state, dispatch] = useReducer(
  reducer,
  initialArg,
  createInitialState
);
```

**When to use this pattern:**

* Initial state requires expensive computation.
* Initial data needs transformation.
* State is initialized from browser storage.
* Complex initial objects need to be constructed.

# 🗁 Functional State Update Pattern

Functional state updates calculate the next state using the previous state.

This is useful when multiple updates depend on the current state.

Example:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(current => current + 1);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

The updater function receives the latest pending state value.

This is particularly useful when multiple updates are queued.

```jsx
function handleIncrement() {
  setCount(current => current + 1);
  setCount(current => current + 1);
  setCount(current => current + 1);
}
```

React processes these updater functions in sequence, producing an increase of three.

Compare this with:

```jsx
function handleIncrement() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
}
```

All three expressions use the same state snapshot from the current render. Consequently, they request the same next value rather than three sequential increments.

**When to use this pattern:**

* Incrementing or decrementing counters.
* Updating arrays based on previous contents.
* Updating objects using previous properties.
* Avoiding stale state in callbacks.
* Performing multiple related state updates.

# 🗁 Derived State Pattern

Derived state is a value calculated from existing props or state.

Instead of storing values that can be calculated, derive them during rendering.

Example:

```jsx
import { useState } from "react";

function ShoppingCart() {
  const [price, setPrice] = useState(100);
  const [quantity, setQuantity] = useState(2);

  const total = price * quantity;

  return (
    <div>
      <p>Price: {price}</p>
      <p>Quantity: {quantity}</p>
      <p>Total: {total}</p>
    </div>
  );
}
```

The `total` value does not need separate state because it can be calculated from `price` and `quantity`.

Avoid redundant state:

```jsx
const [price, setPrice] = useState(100);
const [quantity, setQuantity] = useState(2);
const [total, setTotal] = useState(200);
```

This introduces synchronization problems because `total` must be updated whenever either input changes.

For expensive derived calculations, use `useMemo` when profiling justifies it.

```jsx
const total = useMemo(() => {
  return products.reduce(
    (sum, product) =>
      sum + product.price * product.quantity,
    0
  );
}, [products]);
```

**When to use this pattern:**

* Calculating totals.
* Filtering collections.
* Computing statistics.
* Formatting existing data.
* Building values from multiple state variables.

# 🗁 State Reducer Pattern

The reducer pattern centralizes state transition logic inside a reducer function.

It is useful when several actions modify related state.

```jsx
import { useReducer } from "react";

const initialState = {
  count: 0,
  history: []
};

function reducer(state, action) {
  switch (action.type) {
    case "increment": {
      const nextCount = state.count + 1;

      return {
        count: nextCount,
        history: [...state.history, nextCount]
      };
    }

    case "decrement": {
      const nextCount = state.count - 1;

      return {
        count: nextCount,
        history: [...state.history, nextCount]
      };
    }

    case "reset":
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
      <h2>{state.count}</h2>

      <button
        onClick={() => dispatch({ type: "increment" })}
      >
        Increment
      </button>

      <button
        onClick={() => dispatch({ type: "decrement" })}
      >
        Decrement
      </button>

      <button
        onClick={() => dispatch({ type: "reset" })}
      >
        Reset
      </button>
    </div>
  );
}
```

The reducer determines how each action transforms the state.

Keep reducers pure and perform side effects outside them.

**When to use this pattern:**

* Complex forms.
* Shopping carts.
* Todo applications.
* Multi-step workflows.
* State with several related properties.
* Components with many state transition actions.

# 🗁 Custom Hook Composition Pattern

Custom Hooks can be combined to create more specialized reusable behavior.

Instead of building one large custom Hook, divide responsibilities into smaller Hooks.

Consider a search interface.

```jsx
import { useMemo, useState } from "react";

function useSearch(items) {
  const [searchTerm, setSearchTerm] = useState("");

  const filteredItems = useMemo(() => {
    return items.filter(item =>
      item.name
        .toLowerCase()
        .includes(searchTerm.toLowerCase())
    );
  }, [items, searchTerm]);

  return {
    searchTerm,
    setSearchTerm,
    filteredItems
  };
}
```

Now create a pagination Hook:

```jsx
import { useMemo, useState } from "react";

function usePagination(items, pageSize = 10) {
  const [currentPage, setCurrentPage] = useState(1);

  const totalPages = Math.ceil(
    items.length / pageSize
  );

  const paginatedItems = useMemo(() => {
    const startIndex = (currentPage - 1) * pageSize;

    return items.slice(
      startIndex,
      startIndex + pageSize
    );
  }, [items, currentPage, pageSize]);

  function nextPage() {
    setCurrentPage(current =>
      Math.min(current + 1, Math.max(totalPages, 1))
    );
  }

  function previousPage() {
    setCurrentPage(current =>
      Math.max(current - 1, 1)
    );
  }

  return {
    currentPage,
    totalPages,
    paginatedItems,
    nextPage,
    previousPage
  };
}
```

Combine them in a component:

```jsx
function ProductPage({ products }) {
  const {
    searchTerm,
    setSearchTerm,
    filteredItems
  } = useSearch(products);

  const {
    currentPage,
    totalPages,
    paginatedItems,
    nextPage,
    previousPage
  } = usePagination(filteredItems, 10);

  return (
    <div>
      <input
        value={searchTerm}
        onChange={event =>
          setSearchTerm(event.target.value)
        }
        placeholder="Search products"
      />

      <ProductList products={paginatedItems} />

      <button onClick={previousPage}>
        Previous
      </button>

      <span>
        {currentPage} / {totalPages}
      </span>

      <button onClick={nextPage}>
        Next
      </button>
    </div>
  );
}
```

This demonstrates how small Hooks can be composed into a larger feature.

In a production implementation, consider resetting or clamping the current page when filtering changes the number of pages.

**When to use this pattern:**

* Complex dashboards.
* Search and filtering interfaces.
* Pagination systems.
* Reusable form workflows.
* Feature-specific state logic.

# 🗁 Effect Synchronization Pattern

`useEffect` synchronizes a component with external systems.

Examples include:

* Browser event listeners.
* Timers.
* WebSocket connections.
* Third-party libraries.
* External subscriptions.
* Network synchronization.

A good Effect has a clear synchronization responsibility.

Example:

```jsx
import { useEffect, useState } from "react";

function OnlineStatus() {
  const [isOnline, setIsOnline] = useState(
    navigator.onLine
  );

  useEffect(() => {
    function handleOnline() {
      setIsOnline(true);
    }

    function handleOffline() {
      setIsOnline(false);
    }

    window.addEventListener(
      "online",
      handleOnline
    );

    window.addEventListener(
      "offline",
      handleOffline
    );

    return () => {
      window.removeEventListener(
        "online",
        handleOnline
      );

      window.removeEventListener(
        "offline",
        handleOffline
      );
    };
  }, []);

  return (
    <p>
      Status: {isOnline ? "Online" : "Offline"}
    </p>
  );
}
```

The Effect subscribes to browser events and removes the listeners during cleanup.

For server-rendered applications, browser-specific values such as `navigator.onLine` must be accessed in a browser-safe manner.

**When to use this pattern:**

* Synchronizing with browser APIs.
* Managing subscriptions.
* Connecting to external services.
* Setting up timers.
* Synchronizing with third-party libraries.

# 🗁 Effect Cleanup Pattern

Effects that create external resources should clean them up.

Examples include:

* Event listeners.
* Timers.
* WebSocket connections.
* Observers.
* Subscriptions.
* Requests that support cancellation.

Example using an interval:

```jsx
import { useEffect, useState } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const intervalId = setInterval(() => {
      setSeconds(current => current + 1);
    }, 1000);

    return () => {
      clearInterval(intervalId);
    };
  }, []);

  return <h2>{seconds}</h2>;
}
```

The cleanup function prevents the interval from continuing after the component is removed.

For subscriptions, follow the same pattern:

```jsx
useEffect(() => {
  const subscription = externalService.subscribe(
    handleUpdate
  );

  return () => {
    subscription.unsubscribe();
  };
}, []);
```

**When to use this pattern:**

Whenever an Effect creates a resource or establishes a subscription that must be released.

# 🗁 Stable Callback Pattern

Function references normally change when a component renders.

`useCallback` can preserve a function reference when that is useful.

```jsx
import {
  memo,
  useCallback,
  useState
} from "react";

const SaveButton = memo(function SaveButton({
  onSave
}) {
  return (
    <button onClick={onSave}>
      Save
    </button>
  );
});

function Editor() {
  const [text, setText] = useState("");

  const handleSave = useCallback(() => {
    console.log("Saving:", text);
  }, [text]);

  return (
    <div>
      <input
        value={text}
        onChange={event =>
          setText(event.target.value)
        }
      />

      <SaveButton onSave={handleSave} />
    </div>
  );
}
```

The callback remains stable while `text` remains unchanged.

When `text` changes, the callback is recreated to capture the updated value.

Do not memoize every event handler automatically. Use this pattern when stable references provide a meaningful benefit.

# 🗁 Memoized Value Pattern

`useMemo` caches a calculated value between renders.

It is particularly useful for expensive derived calculations.

```jsx
import { useMemo, useState } from "react";

function ProductList({ products }) {
  const [category, setCategory] = useState("all");

  const filteredProducts = useMemo(() => {
    if (category === "all") {
      return products;
    }

    return products.filter(
      product => product.category === category
    );
  }, [products, category]);

  return (
    <div>
      <button onClick={() => setCategory("all")}>
        All
      </button>

      <button onClick={() => setCategory("electronics")}>
        Electronics
      </button>

      <button onClick={() => setCategory("books")}>
        Books
      </button>

      <ProductItems products={filteredProducts} />
    </div>
  );
}
```

The filtered collection is recalculated when `products` or `category` changes.

Memoization should be based on actual performance requirements, not applied to every calculation.

# 🗁 Shared State with Context Pattern

Context allows multiple components to access shared values without passing props through every intermediate component.

A common pattern combines Context with `useReducer`.

```jsx
import {
  createContext,
  useContext,
  useReducer
} from "react";

const CartStateContext = createContext(null);
const CartDispatchContext = createContext(null);

function cartReducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, action.payload];

    case "remove":
      return state.filter(
        item => item.id !== action.payload
      );

    default:
      return state;
  }
}

function CartProvider({ children }) {
  const [cart, dispatch] = useReducer(
    cartReducer,
    []
  );

  return (
    <CartStateContext.Provider value={cart}>
      <CartDispatchContext.Provider value={dispatch}>
        {children}
      </CartDispatchContext.Provider>
    </CartStateContext.Provider>
  );
}

function useCartState() {
  const context = useContext(CartStateContext);

  if (context === null) {
    throw new Error(
      "useCartState must be used inside CartProvider"
    );
  }

  return context;
}

function useCartDispatch() {
  const context = useContext(CartDispatchContext);

  if (context === null) {
    throw new Error(
      "useCartDispatch must be used inside CartProvider"
    );
  }

  return context;
}
```

Components can access shared cart data:

```jsx
function CartCount() {
  const cart = useCartState();

  return <p>Items: {cart.length}</p>;
}
```

Other components can dispatch actions:

```jsx
function AddToCartButton({ product }) {
  const dispatch = useCartDispatch();

  return (
    <button
      onClick={() =>
        dispatch({
          type: "add",
          payload: product
        })
      }
    >
      Add to Cart
    </button>
  );
}
```

This separates state access from state modification.

For larger applications, consider whether Context's update behavior is sufficient or whether a dedicated state management solution is more appropriate.

# 🗁 Previous Value Pattern

Sometimes a component needs to compare the current value with the value from the previous render.

A ref can store the previous value without triggering another render.

```jsx
import {
  useEffect,
  useRef
} from "react";

function usePrevious(value) {
  const previousValue = useRef();

  useEffect(() => {
    previousValue.current = value;
  }, [value]);

  return previousValue.current;
}
```

Using the Hook:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const previousCount = usePrevious(count);

  return (
    <div>
      <h2>Current: {count}</h2>

      <h2>
        Previous: {previousCount ?? "None"}
      </h2>

      <button onClick={() => setCount(current => current + 1)}>
        Increment
      </button>
    </div>
  );
}
```

The Effect stores the current value after a commit. During the next render, the ref contains the previously committed value.

**When to use this pattern:**

* Comparing previous and current props.
* Detecting value transitions.
* Tracking previous search terms.
* Building comparison interfaces.
* Debugging state changes.

# 🗁 Controlled and Uncontrolled State Pattern

Reusable components sometimes need to support both controlled and uncontrolled behavior.

A controlled component receives its value from a parent.

An uncontrolled component manages its own internal state.

Consider a reusable toggle component:

```jsx
import { useState } from "react";

function Toggle({
  value: controlledValue,
  defaultValue = false,
  onChange
}) {
  const [internalValue, setInternalValue] =
    useState(defaultValue);

  const isControlled =
    controlledValue !== undefined;

  const value = isControlled
    ? controlledValue
    : internalValue;

  function handleToggle() {
    const nextValue = !value;

    if (!isControlled) {
      setInternalValue(nextValue);
    }

    onChange?.(nextValue);
  }

  return (
    <button
      type="button"
      aria-pressed={value}
      onClick={handleToggle}
    >
      {value ? "Enabled" : "Disabled"}
    </button>
  );
}
```

Uncontrolled usage:

```jsx
<Toggle
  defaultValue={false}
  onChange={value => console.log(value)}
/>
```

Controlled usage:

```jsx
function Settings() {
  const [enabled, setEnabled] = useState(false);

  return (
    <Toggle
      value={enabled}
      onChange={setEnabled}
    />
  );
}
```

In controlled mode, the parent owns the value and determines the next rendered state.

In uncontrolled mode, the component owns the value internally.

A production implementation should keep the component's controlled or uncontrolled mode consistent throughout its lifetime and document that contract clearly.

# 🗁 State Synchronization Pattern

Sometimes local component state needs to synchronize with an external value.

For example, a component may receive a selected user ID from a parent and fetch the corresponding user.

```jsx
import { useEffect, useState } from "react";

function UserDetails({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUser() {
      try {
        const response = await fetch(
          `/api/users/${userId}`,
          { signal: controller.signal }
        );

        if (!response.ok) {
          throw new Error("Unable to load user");
        }

        const result = await response.json();

        setUser(result);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    loadUser();

    return () => {
      controller.abort();
    };
  }, [userId]);

  return (
    <div>
      {user ? (
        <h2>{user.name}</h2>
      ) : (
        <p>Loading user...</p>
      )}
    </div>
  );
}
```

The Effect responds to changes in `userId` and synchronizes the displayed data with the selected user.

Do not use Effects to synchronize values that can be derived directly during rendering. Effects should be reserved for synchronization with external systems.

# 🗁 Debounced Value Pattern

Debouncing delays an update until a specified period has passed without another change.

It is useful for search inputs, filtering, and reducing frequent requests.

Example: `useDebounce`

```jsx
import { useEffect, useState } from "react";

function useDebounce(value, delay = 500) {
  const [debouncedValue, setDebouncedValue] =
    useState(value);

  useEffect(() => {
    const timeoutId = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(timeoutId);
    };
  }, [value, delay]);

  return debouncedValue;
}
```

Using the Hook:

```jsx
function SearchBox() {
  const [searchTerm, setSearchTerm] = useState("");

  const debouncedSearchTerm = useDebounce(
    searchTerm,
    500
  );

  useEffect(() => {
    if (!debouncedSearchTerm.trim()) {
      return;
    }

    console.log(
      "Search request:",
      debouncedSearchTerm
    );
  }, [debouncedSearchTerm]);

  return (
    <input
      value={searchTerm}
      onChange={event =>
        setSearchTerm(event.target.value)
      }
      placeholder="Search..."
    />
  );
}
```

The search value updates immediately, but the debounced value changes only after the user stops typing for the specified delay.

# 🗁 Subscription Pattern with useSyncExternalStore

When React components need to subscribe to an external store, `useSyncExternalStore` provides a dedicated integration mechanism.

It is useful for:

* External state stores.
* Browser APIs.
* Shared mutable data sources.
* Libraries that expose subscription APIs.

Basic signature:

```jsx
const snapshot = useSyncExternalStore(
  subscribe,
  getSnapshot,
  getServerSnapshot
);
```

Example:

```jsx
import { useSyncExternalStore } from "react";

const onlineStore = {
  subscribe(callback) {
    window.addEventListener("online", callback);
    window.addEventListener("offline", callback);

    return () => {
      window.removeEventListener("online", callback);
      window.removeEventListener("offline", callback);
    };
  },

  getSnapshot() {
    return navigator.onLine;
  },

  getServerSnapshot() {
    return true;
  }
};

function useOnlineStatus() {
  return useSyncExternalStore(
    onlineStore.subscribe,
    onlineStore.getSnapshot,
    onlineStore.getServerSnapshot
  );
}

function NetworkStatus() {
  const isOnline = useOnlineStatus();

  return (
    <p>
      {isOnline ? "Online" : "Offline"}
    </p>
  );
}
```

This pattern is preferable to manually implementing external store subscriptions with state and Effects when the data source is an external store.

The server snapshot should represent a suitable initial value for the application's server-rendering and hydration behavior.

# 🗁 Avoiding Unnecessary Effects

One of the most important Hook patterns is knowing when not to use an Effect.

Effects are intended for synchronization with external systems.

They are not necessary for every state update or calculation.

Unnecessary Effect:

```jsx
function ProductSummary({ products }) {
  const [total, setTotal] = useState(0);

  useEffect(() => {
    const result = products.reduce(
      (sum, product) => sum + product.price,
      0
    );

    setTotal(result);
  }, [products]);

  return <h2>Total: {total}</h2>;
}
```

This creates an additional state update and render.

Prefer deriving the value directly:

```jsx
function ProductSummary({ products }) {
  const total = products.reduce(
    (sum, product) => sum + product.price,
    0
  );

  return <h2>Total: {total}</h2>;
}
```

Similarly, do not use an Effect just to respond to a user action.

Instead of:

```jsx
useEffect(() => {
  if (submitted) {
    saveForm();
  }
}, [submitted]);
```

Prefer:

```jsx
function handleSubmit(event) {
  event.preventDefault();

  saveForm();
}
```

This keeps event-driven logic inside the event handler.

# 🗁 Combining Hooks in Real Applications

A production component may combine several Hooks to implement a complete feature.

Consider a product management interface.

```jsx
import {
  useCallback,
  useMemo,
  useState
} from "react";

function useProducts(initialProducts) {
  const [products, setProducts] = useState(
    initialProducts
  );

  const addProduct = useCallback(product => {
    setProducts(current => [
      ...current,
      product
    ]);
  }, []);

  const removeProduct = useCallback(id => {
    setProducts(current =>
      current.filter(product => product.id !== id)
    );
  }, []);

  return {
    products,
    addProduct,
    removeProduct
  };
}

function ProductManager({ initialProducts }) {
  const [searchTerm, setSearchTerm] = useState("");

  const {
    products,
    addProduct,
    removeProduct
  } = useProducts(initialProducts);

  const filteredProducts = useMemo(() => {
    return products.filter(product =>
      product.name
        .toLowerCase()
        .includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]);

  return (
    <div>
      <input
        value={searchTerm}
        onChange={event =>
          setSearchTerm(event.target.value)
        }
        placeholder="Search products"
      />

      <button
        onClick={() =>
          addProduct({
            id: crypto.randomUUID(),
            name: "New Product"
          })
        }
      >
        Add Product
      </button>

      <ul>
        {filteredProducts.map(product => (
          <li key={product.id}>
            {product.name}

            <button
              onClick={() =>
                removeProduct(product.id)
              }
            >
              Remove
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

This example combines:

* `useState` for search input.
* A custom Hook for product management.
* `useCallback` for stable operations.
* `useMemo` for derived filtering.

Each Hook has a clear responsibility.

The component coordinates those responsibilities and renders the interface.

# 🗁 Common Hook Pattern Mistakes

**Calling Hooks conditionally**

Incorrect:

```jsx
if (isLoggedIn) {
  const [user, setUser] = useState(null);
}
```

Hooks must be called at the top level of a component or custom Hook.

**Using Effects for derived state**

Avoid storing values that can be calculated directly from existing props or state.

**Overusing memoization**

`useMemo` and `useCallback` introduce additional complexity. Use them when they provide a meaningful optimization.

**Creating overly large custom Hooks**

A custom Hook should have a clear responsibility. Divide unrelated behavior into smaller Hooks.

**Sharing state through independent custom Hook calls**

Calling the same custom Hook from different components does not automatically share state.

Use Context or another shared state mechanism when shared state is required.

**Ignoring Effect cleanup**

External subscriptions, timers, and other resources should be cleaned up appropriately.

**Using stale closures**

Ensure callback and Effect dependencies correctly represent the reactive values used by their logic.

**Duplicating derived state**

Avoid maintaining multiple state variables that represent values already derivable from existing data.

**Using Hooks to solve problems that do not require React**

Pure calculations and data transformations should generally be ordinary JavaScript functions.

# 🗁 Hook Pattern Selection Guide

| Requirement | Recommended pattern |
| --- | --- |
| Simple local state | `useState` |
| Complex state transitions | `useReducer` |
| Expensive initial state | Lazy initialization |
| Value derived from existing state | Derived state |
| Expensive calculation | `useMemo` |
| Stable callback reference | `useCallback` |
| Reusable stateful logic | Custom Hook |
| Shared application state | Context or state manager |
| External subscriptions | `useSyncExternalStore` |
| Browser event synchronization | `useEffect` |
| External resource cleanup | Effect cleanup |
| Previous render value | `useRef` with an Effect |
| Delayed input value | Debouncing custom Hook |
| Reusable component state ownership | Controlled/uncontrolled pattern |

# 🗁 Best Practices

* Follow the Rules of Hooks.
* Keep Hooks at the top level.
* Use each Hook for its intended responsibility.
* Prefer derived values over redundant state.
* Keep Effects focused on external synchronization.
* Clean up subscriptions and external resources.
* Use functional state updates when updates depend on previous state.
* Extract repeated stateful logic into custom Hooks.
* Compose smaller Hooks instead of building large abstractions.
* Use `useReducer` when state transitions become complex.
* Use Context for genuinely shared state.
* Apply memoization based on performance requirements.
* Avoid unnecessary Effects and state synchronization.
* Keep custom Hook APIs simple and predictable.
* Test important reusable behavior independently.

# 🗁 Practical Exercises

**Custom Hook Collection**

Build a small collection of reusable Hooks:

* `useToggle`
* `useCounter`
* `usePrevious`
* `useDebounce`
* `useWindowSize`
* `useLocalStorage`
* `useOnlineStatus`

**Search and Pagination**

Build a product listing page with:

* Search input.
* Category filtering.
* Sorting.
* Pagination.
* Empty results.
* Loading state.

Separate reusable behavior into custom Hooks.

**Shopping Cart**

Build a shopping cart using:

* `useReducer` for cart transitions.
* `useMemo` for expensive derived calculations.
* `useCallback` where stable callback references are useful.
* Context for shared access.
* Custom Hooks for cart operations.

**Authentication Interface**

Build an authentication interface with:

* Authentication Context.
* A custom `useAuth` Hook.
* Login and logout operations.
* Protected interface sections.
* Loading and error states.

**Responsive Dashboard**

Build a dashboard using:

* A viewport-size Hook.
* A reusable search Hook.
* A pagination Hook.
* Derived statistics.
* Memoized child components where appropriate.

**External Store Integration**

Create a small external store with:

* A subscription function.
* A snapshot function.
* A custom Hook using `useSyncExternalStore`.
* Components that respond to store changes.

# 🗁 Key Takeaways

* Hook patterns describe reusable approaches to managing React behavior.
* `useState` is suitable for straightforward local state.
* `useReducer` organizes complex state transitions.
* Derived state avoids unnecessary synchronization.
* Custom Hooks extract and compose reusable stateful logic.
* `useEffect` synchronizes components with external systems.
* Effect cleanup prevents resource leaks.
* `useMemo` and `useCallback` support performance optimization.
* Context provides shared state access.
* `useSyncExternalStore` integrates React with external stores.
* Good Hook architecture improves readability, reuse, and maintainability.

**Core principle:** Effective React Hook usage is not about using more Hooks. It is about selecting and combining the right Hooks to keep state, behavior, synchronization, and rendering responsibilities clear.
