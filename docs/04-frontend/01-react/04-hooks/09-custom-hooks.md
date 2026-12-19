# Custom Hooks

Custom Hooks are reusable JavaScript functions that allow developers to extract and share stateful logic between React components.

They help organize component logic, reduce duplication, and create reusable abstractions around React features such as state, Effects, context, and other Hooks.

Instead of repeating the same logic across multiple components, you can move that logic into a custom Hook and reuse it wherever needed.

# 🗁 What Are Custom Hooks?

A custom Hook is a JavaScript function whose name starts with `use` and that can call other React Hooks.

For example:

```jsx
function useCounter() {
  // Custom Hook logic
}
```

A custom Hook can use built-in Hooks:

```jsx
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(current => current + 1);
  }

  function decrement() {
    setCount(current => current - 1);
  }

  return {
    count,
    increment,
    decrement
  };
}
```

A component can consume this custom Hook:

```jsx
function Counter() {
  const {
    count,
    increment,
    decrement
  } = useCounter();

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={increment}>Increment</button>

      <button onClick={decrement}>Decrement</button>
    </div>
  );
}
```

The custom Hook manages the counter logic, while the component focuses on rendering the interface.

# 🗁 Why Custom Hooks Are Needed

As React applications grow, components often contain repeated logic.

For example, multiple components may need to:

* Manage counters.
* Fetch data.
* Track browser events.
* Store values in local storage.
* Manage form state.
* Handle authentication information.
* Detect online or offline status.
* Synchronize with browser APIs.

Without custom Hooks, developers may duplicate the same logic in several components.

Consider two components that independently manage counters:

```jsx
function CounterOne() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}

function CounterTwo() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

Both components contain similar state management logic.

A custom Hook can extract that logic:

```jsx
function useCounter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount(current => current + 1);
  }

  return {
    count,
    increment
  };
}
```

Now both components can reuse it:

```jsx
function CounterOne() {
  const { count, increment } = useCounter();

  return (
    <button onClick={increment}>
      Counter One: {count}
    </button>
  );
}

function CounterTwo() {
  const { count, increment } = useCounter();

  return (
    <button onClick={increment}>
      Counter Two: {count}
    </button>
  );
}
```

The duplicated logic is removed without duplicating component state.

# 🗁 Rules of Custom Hooks

Custom Hooks follow the same Rules of Hooks as built-in Hooks.

**Custom Hook names must start with `use`.**

Correct:

```jsx
function useCounter() {}
function useLocalStorage() {}
function useFetch() {}
```

Incorrect:

```jsx
function counter() {}
function getUsers() {}
function fetchData() {}
```

The `use` prefix allows React's Hooks tooling to recognize custom Hooks and apply the appropriate linting rules.

**Call Hooks at the top level.**

Hooks must not be called conditionally, inside loops, or inside nested functions.

Incorrect:

```jsx
function useCounter(enabled) {
  if (enabled) {
    const [count, setCount] = useState(0);
  }
}
```

Correct:

```jsx
function useCounter(enabled) {
  const [count, setCount] = useState(0);

  return {
    count: enabled ? count : 0
  };
}
```

**Call custom Hooks from React components or other custom Hooks.**

Correct:

```jsx
function useUser() {
  const [user, setUser] = useState(null);

  return { user, setUser };
}

function Profile() {
  const { user } = useUser();

  return <h2>{user?.name}</h2>;
}
```

Custom Hooks are not ordinary utility functions. They participate in React's rendering and Hook state model.

# 🗁 Custom Hooks and State Isolation

An important concept is that custom Hooks share logic, not automatically the same state instance.

Consider:

```jsx
function useCounter() {
  const [count, setCount] = useState(0);

  return {
    count,
    increment: () =>
      setCount(current => current + 1)
  };
}
```

Two components use the same custom Hook:

```jsx
function CounterOne() {
  const counter = useCounter();

  return (
    <button onClick={counter.increment}>
      Counter One: {counter.count}
    </button>
  );
}

function CounterTwo() {
  const counter = useCounter();

  return (
    <button onClick={counter.increment}>
      Counter Two: {counter.count}
    </button>
  );
}
```

Each component receives its own independent state.

```text
CounterOne
    |
    +-- useCounter()
           |
           +-- count: 0

CounterTwo
    |
    +-- useCounter()
           |
           +-- count: 0
```

Updating CounterOne does not automatically update CounterTwo.

This is because each custom Hook call creates its own Hook state within the component that called it.

If multiple components need to share the same state, use a shared mechanism such as:

* Context.
* A state management library.
* A common parent component that owns the state.

# 🗁 Custom Hook with useState

A custom Hook can encapsulate simple state management.

Example: `useToggle`

```jsx
import { useState } from "react";

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue(current => !current);
  }

  function setTrue() {
    setValue(true);
  }

  function setFalse() {
    setValue(false);
  }

  return {
    value,
    toggle,
    setTrue,
    setFalse
  };
}
```

Using the Hook:

```jsx
function ToggleExample() {
  const {
    value,
    toggle,
    setTrue,
    setFalse
  } = useToggle();

  return (
    <div>
      <h2>{value ? "Enabled" : "Disabled"}</h2>

      <button onClick={toggle}>
        Toggle
      </button>

      <button onClick={setTrue}>
        Enable
      </button>

      <button onClick={setFalse}>
        Disable
      </button>
    </div>
  );
}
```

Other components can reuse the same behavior without rewriting the state logic.

# 🗁 Custom Hook with useEffect

Custom Hooks can encapsulate synchronization with external systems.

Example: `useDocumentTitle`

```jsx
import { useEffect } from "react";

function useDocumentTitle(title) {
  useEffect(() => {
    document.title = title;
  }, [title]);
}
```

Using the Hook:

```jsx
function Dashboard() {
  const [count, setCount] = useState(0);

  useDocumentTitle(`Count: ${count}`);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

Whenever `count` changes, the custom Hook updates the browser document title.

The component does not need to know the details of the Effect.

# 🗁 Custom Hook for Browser Events

Browser events often require the same setup and cleanup logic across components.

A custom Hook can encapsulate that behavior.

Example: `useWindowSize`

```jsx
import { useEffect, useState } from "react";

function getWindowSize() {
  return {
    width: window.innerWidth,
    height: window.innerHeight
  };
}

function useWindowSize() {
  const [size, setSize] = useState(getWindowSize);

  useEffect(() => {
    function handleResize() {
      setSize(getWindowSize());
    }

    window.addEventListener("resize", handleResize);

    return () => {
      window.removeEventListener(
        "resize",
        handleResize
      );
    };
  }, []);

  return size;
}
```

Using the Hook:

```jsx
function ResponsiveLayout() {
  const { width, height } = useWindowSize();

  return (
    <div>
      <h2>Window Dimensions</h2>

      <p>Width: {width}px</p>
      <p>Height: {height}px</p>
    </div>
  );
}
```

The Hook manages:

* Initial window dimensions.
* Resize event subscription.
* State updates.
* Event listener cleanup.

This implementation assumes a browser environment. For applications that render on the server, initialize browser-dependent values in a server-safe way and read `window` after the component mounts.

# 🗁 Custom Hook for Local Storage

Local storage allows browser applications to persist data between page reloads and browser sessions.

A custom Hook can combine React state with the Web Storage API.

Example: `useLocalStorage`

```jsx
import { useState } from "react";

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const storedValue = localStorage.getItem(key);

      return storedValue !== null
        ? JSON.parse(storedValue)
        : initialValue;
    } catch {
      return initialValue;
    }
  });

  function updateValue(nextValue) {
    setValue(current => {
      const resolvedValue =
        typeof nextValue === "function"
          ? nextValue(current)
          : nextValue;

      try {
        localStorage.setItem(
          key,
          JSON.stringify(resolvedValue)
        );
      } catch (error) {
        console.error(
          "Unable to save to localStorage:",
          error
        );
      }

      return resolvedValue;
    });
  }

  return [value, updateValue];
}
```

Using the Hook:

```jsx
function ThemeSettings() {
  const [theme, setTheme] = useLocalStorage(
    "theme",
    "light"
  );

  return (
    <div>
      <h2>Theme: {theme}</h2>

      <button
        onClick={() =>
          setTheme(current =>
            current === "light" ? "dark" : "light"
          )
        }
      >
        Toggle Theme
      </button>
    </div>
  );
}
```

This example demonstrates the basic pattern. A production implementation should also consider server rendering, storage access failures, cross-tab synchronization, and changes to the storage key.

# 🗁 Custom Hook for Data Fetching

Data fetching is a common use case for custom Hooks.

Multiple components may need to fetch data and manage:

* Loading status.
* Returned data.
* Errors.
* Request cancellation.

A reusable Hook can encapsulate these responsibilities.

Example: `useFetch`

```jsx
import { useEffect, useState } from "react";

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchData() {
      setLoading(true);
      setError(null);

      try {
        const response = await fetch(url, {
          signal: controller.signal
        });

        if (!response.ok) {
          throw new Error(
            `HTTP Error: ${response.status}`
          );
        }

        const result = await response.json();

        setData(result);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchData();

    return () => {
      controller.abort();
    };
  }, [url]);

  return {
    data,
    loading,
    error
  };
}
```

Using the Hook:

```jsx
function Users() {
  const {
    data: users,
    loading,
    error
  } = useFetch("/api/users");

  if (loading) {
    return <p>Loading users...</p>;
  }

  if (error) {
    return <p>Something went wrong: {error.message}</p>;
  }

  return (
    <ul>
      {users?.map(user => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

The Hook handles the request lifecycle, allowing the component to focus on displaying the result.

This is a basic example. Production applications may need caching, deduplication, retries, request coordination, and more sophisticated server-state management. Libraries such as TanStack Query are often better suited to those requirements.

# 🗁 Custom Hook for Form Management

Forms often contain repeated state and event handling logic.

A custom Hook can manage form values and updates.

Example: `useForm`

```jsx
import { useState } from "react";

function useForm(initialValues) {
  const [values, setValues] = useState(initialValues);

  function handleChange(event) {
    const { name, value, type, checked } = event.target;

    setValues(current => ({
      ...current,
      [name]: type === "checkbox" ? checked : value
    }));
  }

  function reset() {
    setValues(initialValues);
  }

  return {
    values,
    handleChange,
    reset
  };
}
```

Using the Hook:

```jsx
function RegistrationForm() {
  const {
    values,
    handleChange,
    reset
  } = useForm({
    username: "",
    email: "",
    acceptTerms: false
  });

  function handleSubmit(event) {
    event.preventDefault();

    console.log(values);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="username"
        value={values.username}
        onChange={handleChange}
        placeholder="Username"
      />

      <input
        name="email"
        type="email"
        value={values.email}
        onChange={handleChange}
        placeholder="Email"
      />

      <label>
        <input
          name="acceptTerms"
          type="checkbox"
          checked={values.acceptTerms}
          onChange={handleChange}
        />

        Accept terms
      </label>

      <button type="submit">Submit</button>

      <button type="button" onClick={reset}>
        Reset
      </button>
    </form>
  );
}
```

This Hook can be extended with validation, touched fields, submission status, and error management.

# 🗁 Custom Hook with useReducer

Custom Hooks can also encapsulate complex state transitions.

Example: `useCounter`

```jsx
import { useReducer } from "react";

function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return state + 1;

    case "decrement":
      return state - 1;

    case "reset":
      return 0;

    default:
      return state;
  }
}

function useCounter(initialValue = 0) {
  const [count, dispatch] = useReducer(
    counterReducer,
    initialValue
  );

  return {
    count,
    increment: () => dispatch({ type: "increment" }),
    decrement: () => dispatch({ type: "decrement" }),
    reset: () => dispatch({ type: "reset" })
  };
}
```

Using the Hook:

```jsx
function Counter() {
  const {
    count,
    increment,
    decrement,
    reset
  } = useCounter(10);

  return (
    <div>
      <h2>{count}</h2>

      <button onClick={increment}>Increment</button>
      <button onClick={decrement}>Decrement</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

The component does not need to understand the reducer implementation.

It simply uses the API exposed by the custom Hook.

# 🗁 Returning Values from Custom Hooks

A custom Hook can return different JavaScript structures depending on its purpose.

**Returning an object**

```jsx
function useCounter() {
  const [count, setCount] = useState(0);

  return {
    count,
    setCount
  };
}
```

Usage:

```jsx
const { count, setCount } = useCounter();
```

Objects are useful when returning several named values.

**Returning an array**

```jsx
function useToggle() {
  const [value, setValue] = useState(false);

  return [value, setValue];
}
```

Usage:

```jsx
const [isOpen, setIsOpen] = useToggle();
```

Arrays are useful when returning a small number of values that naturally follow a positional pattern, similar to `useState`.

Choose a return structure that makes the Hook easy to understand and use.

# 🗁 Custom Hooks and Context

Custom Hooks can simplify access to shared application state.

Consider a Context that stores authentication information.

```jsx
import {
  createContext,
  useContext
} from "react";

const AuthContext = createContext(null);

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

A component can consume authentication information:

```jsx
function Profile() {
  const { user, logout } = useAuth();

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

The custom Hook provides a consistent interface for accessing Context and handles the error case when the provider is missing.

The actual shared state is still managed by the Context provider.

# 🗁 Custom Hooks and Component Architecture

Custom Hooks are useful for separating behavior from presentation.

Consider a dashboard component that handles:

* User fetching.
* Search.
* Filtering.
* Pagination.
* Loading states.
* Error handling.

Putting everything into one component can make it difficult to maintain.

Instead, separate the logic:

```text
Dashboard
    |
    +-- useUsers()
    |      |
    |      +-- Fetch users
    |      +-- Loading state
    |      +-- Error state
    |
    +-- useUserSearch()
    |      |
    |      +-- Search term
    |      +-- Filter users
    |
    +-- usePagination()
           |
           +-- Current page
           +-- Page navigation
```

The component can then focus on composition:

```jsx
function Dashboard() {
  const {
    users,
    loading,
    error
  } = useUsers();

  const {
    searchTerm,
    setSearchTerm,
    filteredUsers
  } = useUserSearch(users);

  const {
    currentPage,
    paginatedItems,
    nextPage,
    previousPage
  } = usePagination(filteredUsers, 10);

  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>{error.message}</p>;
  }

  return (
    <div>
      <input
        value={searchTerm}
        onChange={event =>
          setSearchTerm(event.target.value)
        }
        placeholder="Search users"
      />

      <UserList users={paginatedItems} />

      <button onClick={previousPage}>
        Previous
      </button>

      <span>Page {currentPage}</span>

      <button onClick={nextPage}>
        Next
      </button>
    </div>
  );
}
```

The individual Hooks are responsible for their own logic and can be reused elsewhere.

# 🗁 Custom Hooks vs Utility Functions

Custom Hooks and utility functions are both useful for code reuse, but they serve different purposes.

| Feature | Custom Hook | Utility Function |
| --- | --- | --- |
| Uses React Hooks | Yes | No |
| Manages component state | Can | No |
| Uses Effects | Can | No |
| Depends on React rendering | Yes, when using Hooks | No |
| Can be called from components | Yes | Yes |
| Can be called conditionally | No, when calling a Hook | Yes, subject to normal JavaScript rules |
| Typical purpose | Reusable stateful logic | General reusable computation |

Utility function example:

```jsx
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

Custom Hook example:

```jsx
function useCounter() {
  const [count, setCount] = useState(0);

  return {
    count,
    increment: () =>
      setCount(current => current + 1)
  };
}
```

Use utility functions for independent calculations and transformations.

Use custom Hooks when logic depends on React's state, lifecycle, context, or other Hooks.

# 🗁 Custom Hooks and Testing

Custom Hooks can be tested independently from their consuming components.

For example, consider:

```jsx
import { useState } from "react";

export function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  function increment() {
    setCount(current => current + 1);
  }

  function decrement() {
    setCount(current => current - 1);
  }

  return {
    count,
    increment,
    decrement
  };
}
```

You can test it using React Testing Library's `renderHook` utility:

```jsx
import {
  describe,
  it,
  expect
} from "vitest";

import {
  renderHook,
  act
} from "@testing-library/react";

import { useCounter } from "./useCounter";

describe("useCounter", () => {
  it("initializes with the provided value", () => {
    const { result } = renderHook(() =>
      useCounter(5)
    );

    expect(result.current.count).toBe(5);
  });

  it("increments the counter", () => {
    const { result } = renderHook(() =>
      useCounter(0)
    );

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });

  it("decrements the counter", () => {
    const { result } = renderHook(() =>
      useCounter(5)
    );

    act(() => {
      result.current.decrement();
    });

    expect(result.current.count).toBe(4);
  });
});
```

`renderHook` executes the custom Hook within a test React environment.

`act` ensures that updates related to the interaction are processed before assertions.

Testing custom Hooks independently can make complex behavior easier to verify.

# 🗁 Common Custom Hook Mistakes

**Forgetting the `use` prefix**

Incorrect:

```jsx
function counter() {
  const [count, setCount] = useState(0);
}
```

Correct:

```jsx
function useCounter() {
  const [count, setCount] = useState(0);
}
```

**Calling Hooks conditionally**

Incorrect:

```jsx
function useUser(enabled) {
  if (enabled) {
    const [user, setUser] = useState(null);
  }
}
```

Correct:

```jsx
function useUser(enabled) {
  const [user, setUser] = useState(null);

  return enabled ? user : null;
}
```

**Assuming custom Hooks share state**

Calling the same custom Hook from two components creates independent Hook state unless the Hook uses a shared state mechanism such as Context.

**Putting too much logic into one custom Hook**

A custom Hook should have a clear responsibility.

Avoid building one enormous Hook that handles unrelated application concerns.

**Using custom Hooks for simple calculations**

A normal utility function is usually better for logic that does not need React features.

**Ignoring cleanup**

Custom Hooks that subscribe to events, create timers, or connect to external resources should clean them up appropriately.

**Creating hidden dependencies**

A custom Hook should make its inputs and returned behavior clear. Avoid relying on undocumented global state or unrelated component assumptions.

# 🗁 Best Practices

* Name custom Hooks with the `use` prefix.
* Give each Hook a clear responsibility.
* Reuse stateful logic rather than duplicating it.
* Follow the Rules of Hooks.
* Return a clear and consistent API.
* Keep component rendering logic separate from reusable behavior.
* Use utility functions when React features are unnecessary.
* Include correct dependencies in Effects and callbacks.
* Clean up external subscriptions and resources.
* Consider server rendering when accessing browser APIs.
* Test complex custom Hooks independently.
* Avoid creating abstractions that make simple logic harder to understand.

# 🗁 Practical Exercises

**useToggle**

Build a custom Hook that supports:

* Toggle.
* Set true.
* Set false.
* Initialize with a custom Boolean.

Use it in multiple components.

**useCounter**

Create a counter Hook with:

* Increment.
* Decrement.
* Reset.
* Set custom value.
* Configurable initial value.

**useLocalStorage**

Create a Hook that:

* Reads an initial value from local storage.
* Updates React state.
* Persists changes.
* Handles invalid stored JSON.
* Supports functional state updates.

**useWindowSize**

Build a Hook that:

* Tracks viewport width.
* Tracks viewport height.
* Responds to resize events.
* Removes event listeners during cleanup.
* Works safely in a server-rendered application.

**useFetch**

Build a data-fetching Hook that manages:

* Loading.
* Data.
* Errors.
* Request cancellation.
* Changes to the request URL.

**useForm**

Create a form Hook that manages:

* Form values.
* Field changes.
* Validation errors.
* Submission state.
* Form reset.

**useOnlineStatus**

Build a Hook that tracks browser connectivity using the `online` and `offline` window events.

**useDebounce**

Create a Hook that delays updating a value until a specified period has passed without further changes.

# 🗁 Key Takeaways

* Custom Hooks are reusable functions that encapsulate React logic.
* Their names must start with `use`.
* They can call built-in Hooks and other custom Hooks.
* They follow the Rules of Hooks.
* Each custom Hook call normally has independent state.
* Custom Hooks share logic, not automatically shared state.
* They help separate behavior from presentation.
* They can encapsulate state, Effects, context, and browser API interactions.
* Utility functions remain preferable for logic that does not require React features.
* Custom Hooks can be tested independently.

**Core principle:** Custom Hooks allow you to extract reusable stateful behavior from components while keeping each component's interface and rendering logic focused.
