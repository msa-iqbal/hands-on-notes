# useCallback Hook

The `useCallback` Hook is a React performance optimization Hook that allows you to cache a function definition between renders.

It is particularly useful when passing callback functions to memoized child components, using functions as dependencies in other Hooks, or maintaining stable function references.

Without `useCallback`, functions declared inside a component are generally recreated whenever that component renders.

`useCallback` helps preserve a function reference until its dependencies change.

# 🗁 What Is useCallback?

`useCallback` is a built-in React Hook that returns a memoized function.

The basic syntax is:

```jsx
const cachedFunction = useCallback(
  functionToCache,
  [dependencies]
);
```

It accepts two arguments:

* **Function:** The function you want React to cache.
* **Dependencies:** An array containing every reactive value referenced by the function.

It returns the cached function.

Example:

```jsx
import { useCallback, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const handleIncrement = useCallback(() => {
    setCount(current => current + 1);
  }, []);

  return (
    <button onClick={handleIncrement}>
      Count: {count}
    </button>
  );
}
```

The function reference remains stable across renders because its dependency list is empty.

# 🗁 Why useCallback Is Needed

JavaScript creates a new function object whenever a function expression is evaluated.

Consider:

```jsx
function Dashboard() {
  const handleClick = () => {
    console.log("Button clicked");
  };

  return <button onClick={handleClick}>Click</button>;
}
```

Every time `Dashboard` renders, a new `handleClick` function is created.

For ordinary event handlers, this is usually not a problem.

However, function reference changes can matter when functions are passed to memoized child components.

```jsx
import { memo, useState } from "react";

const ChildButton = memo(function ChildButton({
  onClick
}) {
  console.log("ChildButton rendered");

  return (
    <button onClick={onClick}>
      Child Button
    </button>
  );
});

function Dashboard() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log("Child button clicked");
  };

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <ChildButton onClick={handleClick} />
    </div>
  );
}
```

Even though `ChildButton` uses `React.memo`, it renders again when the parent creates a new `handleClick` reference.

This happens because the callback prop is different.

Using `useCallback` can preserve the function reference:

```jsx
import {
  memo,
  useCallback,
  useState
} from "react";

const ChildButton = memo(function ChildButton({
  onClick
}) {
  console.log("ChildButton rendered");

  return (
    <button onClick={onClick}>
      Child Button
    </button>
  );
});

function Dashboard() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child button clicked");
  }, []);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <ChildButton onClick={handleClick} />
    </div>
  );
}
```

Now the callback reference remains stable, allowing `React.memo` to skip rendering `ChildButton` when its other props remain unchanged.

# 🗁 Understanding Dependencies

The dependency array determines when React must use a new function definition.

React compares dependencies with their previous values using `Object.is`.

**With an empty dependency array**

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

The function reference is reused across renders.

**With dependencies**

```jsx
const handleUpdate = useCallback(() => {
  console.log(userId);
}, [userId]);
```

React uses a new function when `userId` changes.

**Without a dependency array**

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
});
```

Without a dependency array, a new function is created on every render. This generally provides no memoization benefit.

# 🗁 useCallback with State

One common use case is creating callbacks that update state.

Consider:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleIncrement = useCallback(() => {
    setCount(count + 1);
  }, [count]);

  return (
    <button onClick={handleIncrement}>
      Count: {count}
    </button>
  );
}
```

Because the callback reads `count`, it must include `count` in its dependency array.

Whenever `count` changes, React uses a new callback.

There is another approach: use a functional state update.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleIncrement = useCallback(() => {
    setCount(current => current + 1);
  }, []);

  return (
    <button onClick={handleIncrement}>
      Count: {count}
    </button>
  );
}
```

The updater function receives the latest pending state, so the callback does not need to capture `count`.

This can help keep callback references stable.

# 🗁 useCallback with Multiple State Values

Consider a component that updates two independent values.

```jsx
import { useCallback, useState } from "react";

function ProfileEditor() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  const handleNameChange = useCallback((event) => {
    setName(event.target.value);
  }, []);

  const handleEmailChange = useCallback((event) => {
    setEmail(event.target.value);
  }, []);

  return (
    <div>
      <input
        value={name}
        onChange={handleNameChange}
        placeholder="Name"
      />

      <input
        value={email}
        onChange={handleEmailChange}
        placeholder="Email"
      />

      <p>Name: {name}</p>
      <p>Email: {email}</p>
    </div>
  );
}
```

These callbacks do not read the current state values, so their dependency arrays can remain empty.

However, these particular callbacks are simple event handlers. Memoizing them may not provide a meaningful performance improvement unless stable references are needed by child components or another dependency.

# 🗁 useCallback with React.memo

`React.memo` can skip rendering a child when its props remain unchanged.

However, a new callback reference can cause the child to render again.

Example:

```jsx
import { memo, useState } from "react";

const SaveButton = memo(function SaveButton({
  onSave
}) {
  console.log("SaveButton rendered");

  return (
    <button onClick={onSave}>
      Save
    </button>
  );
});

function Editor() {
  const [text, setText] = useState("");

  const handleSave = () => {
    console.log("Saving:", text);
  };

  return (
    <div>
      <input
        value={text}
        onChange={event => setText(event.target.value)}
      />

      <SaveButton onSave={handleSave} />
    </div>
  );
}
```

The `handleSave` function changes whenever `Editor` renders.

Therefore, `SaveButton` receives a new prop reference.

Optimize the callback with `useCallback`:

```jsx
import {
  memo,
  useCallback,
  useState
} from "react";

const SaveButton = memo(function SaveButton({
  onSave
}) {
  console.log("SaveButton rendered");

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
        onChange={event => setText(event.target.value)}
      />

      <SaveButton onSave={handleSave} />
    </div>
  );
}
```

The callback reference remains stable while `text` remains unchanged.

When `text` changes, the callback is recreated because it needs the latest value.

# 🗁 useCallback with useEffect

Functions can also be dependencies of Effects.

Consider:

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  function loadUser() {
    return fetch(`/api/users/${userId}`)
      .then(response => response.json());
  }

  useEffect(() => {
    loadUser().then(setUser);
  }, [loadUser]);

  return <div>{user?.name}</div>;
}
```

The `loadUser` function is recreated on every render.

Because its reference changes, the Effect may run again after every render.

One solution is to use `useCallback`:

```jsx
import {
  useCallback,
  useEffect,
  useState
} from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  const loadUser = useCallback(async () => {
    const response = await fetch(
      `/api/users/${userId}`
    );

    if (!response.ok) {
      throw new Error("Failed to load user");
    }

    return response.json();
  }, [userId]);

  useEffect(() => {
    let ignore = false;

    loadUser()
      .then(data => {
        if (!ignore) {
          setUser(data);
        }
      })
      .catch(error => {
        if (!ignore) {
          console.error(error);
        }
      });

    return () => {
      ignore = true;
    };
  }, [loadUser]);

  return <div>{user?.name}</div>;
}
```

Now `loadUser` changes only when `userId` changes.

However, `useCallback` is not always necessary for this pattern.

A simpler approach is often to define the asynchronous function inside the Effect:

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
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
          throw new Error("Failed to load user");
        }

        const data = await response.json();

        setUser(data);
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

  return <div>{user?.name}</div>;
}
```

This approach keeps the function inside the Effect and avoids needing a callback dependency.

Choose the simplest structure that correctly represents the synchronization logic.

# 🗁 useCallback with Custom Hooks

Custom Hooks often return functions that consumers may pass to child components or use as dependencies.

Consider a custom Hook for managing a counter:

```jsx
import {
  useCallback,
  useState
} from "react";

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = useCallback(() => {
    setCount(current => current + 1);
  }, []);

  const decrement = useCallback(() => {
    setCount(current => current - 1);
  }, []);

  const reset = useCallback(() => {
    setCount(initialValue);
  }, [initialValue]);

  return {
    count,
    increment,
    decrement,
    reset
  };
}
```

Using the custom Hook:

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

      <button onClick={increment}>+</button>

      <button onClick={decrement}>-</button>

      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

The custom Hook exposes reusable state and stable callback functions.

Notice that `reset` depends on `initialValue`, because it reads that value from the surrounding render.

# 🗁 useCallback and useMemo

Both Hooks provide memoization, but they cache different things.

| Feature | useCallback | useMemo |
| --- | --- | --- |
| Purpose | Cache a function | Cache a calculated value |
| Returns | Function | Calculation result |
| Common use | Stable event handlers | Expensive calculations |
| Dependencies | Control function recreation | Control recalculation |
| Typical integration | `React.memo` | Derived values and stable objects |

Example using `useCallback`:

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

Example using `useMemo`:

```jsx
const total = useMemo(() => {
  return price * quantity;
}, [price, quantity]);
```

Conceptually, `useCallback` is similar to memoizing a function with `useMemo`:

```jsx
const handleClick = useMemo(() => {
  return () => {
    console.log("Clicked");
  };
}, []);
```

For caching functions, prefer `useCallback` because it communicates your intention more clearly.

# 🗁 Stable Function References

A stable function reference means the function retains the same identity across renders while its dependencies remain unchanged.

Consider:

```jsx
const first = () => console.log("Hello");

const second = () => console.log("Hello");

console.log(first === second); // false
```

The two functions have identical behavior but different references.

In React, reference identity can influence:

* `React.memo` prop comparisons.
* Effect dependency comparisons.
* Memoized calculations that depend on functions.
* Other Hooks and custom Hook behavior.

`useCallback` helps preserve function identity when required.

Remember that a stable reference does not mean the function's captured values automatically update. Its dependencies determine when React creates a new function.

# 🗁 Closures and Stale State

JavaScript closures allow functions to access variables from the scope where they were created.

This is important when using `useCallback`.

Consider:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleIncrement = useCallback(() => {
    setCount(count + 1);
  }, []);

  return (
    <button onClick={handleIncrement}>
      Count: {count}
    </button>
  );
}
```

This example contains a bug.

The callback captures the initial `count` value because its dependency array is empty.

After the first update, it continues using that stale value.

One solution is to include `count`:

```jsx
const handleIncrement = useCallback(() => {
  setCount(count + 1);
}, [count]);
```

Another solution is to use a functional update:

```jsx
const handleIncrement = useCallback(() => {
  setCount(current => current + 1);
}, []);
```

Both are valid.

Use the approach that best matches the values the callback needs.

# 🗁 useCallback with Event Handlers

`useCallback` is often used with event handlers in reusable components.

Example:

```jsx
import {
  memo,
  useCallback,
  useState
} from "react";

const TodoItem = memo(function TodoItem({
  todo,
  onToggle,
  onRemove
}) {
  return (
    <li>
      <label>
        <input
          type="checkbox"
          checked={todo.completed}
          onChange={() => onToggle(todo.id)}
        />

        {todo.title}
      </label>

      <button onClick={() => onRemove(todo.id)}>
        Remove
      </button>
    </li>
  );
});

function TodoList({ initialTodos }) {
  const [todos, setTodos] = useState(initialTodos);

  const handleToggle = useCallback((id) => {
    setTodos(current =>
      current.map(todo =>
        todo.id === id
          ? {
              ...todo,
              completed: !todo.completed
            }
          : todo
      )
    );
  }, []);

  const handleRemove = useCallback((id) => {
    setTodos(current =>
      current.filter(todo => todo.id !== id)
    );
  }, []);

  return (
    <ul>
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onToggle={handleToggle}
          onRemove={handleRemove}
        />
      ))}
    </ul>
  );
}
```

The callback references remain stable because the state updates use functional updater functions.

However, each `TodoItem` also receives its own `todo` object. When that object changes, the corresponding child should render again.

Memoizing callbacks does not prevent necessary rendering caused by changed data.

# 🗁 Common useCallback Mistakes

**Using an empty dependency array incorrectly**

Incorrect:

```jsx
const handleUpdate = useCallback(() => {
  console.log(userId);
}, []);
```

If `userId` changes, the callback continues using the value captured by its original closure.

Correct:

```jsx
const handleUpdate = useCallback(() => {
  console.log(userId);
}, [userId]);
```

**Using useCallback for every function**

Not every function needs memoization.

```jsx
function handleClick() {
  console.log("Clicked");
}
```

This is perfectly acceptable for ordinary event handlers.

**Expecting useCallback to prevent component rendering**

`useCallback` only preserves function references. It does not prevent its owning component from rendering.

**Mutating values inside callbacks**

Incorrect:

```jsx
const handleAdd = useCallback(() => {
  items.push(newItem);
}, [items]);
```

Correct:

```jsx
const handleAdd = useCallback(() => {
  setItems(current => [...current, newItem]);
}, [newItem]);
```

**Missing dependencies**

Every reactive value referenced inside the callback must be accounted for in its dependency array.

**Confusing stable references with fresh state**

A callback with an empty dependency array can retain values from the render in which it was created. Use appropriate dependencies or functional state updates.

# 🗁 When Not to Use useCallback

Avoid adding `useCallback` when it does not provide a meaningful benefit.

For example:

```jsx
function Greeting() {
  const handleClick = () => {
    console.log("Hello");
  };

  return <button onClick={handleClick}>Say Hello</button>;
}
```

This is simple and readable.

There is usually no reason to write:

```jsx
function Greeting() {
  const handleClick = useCallback(() => {
    console.log("Hello");
  }, []);

  return <button onClick={handleClick}>Say Hello</button>;
}
```

Consider using `useCallback` when:

* Passing callbacks to memoized child components.
* Providing stable functions to custom Hooks.
* A function is a dependency of another Hook.
* Profiling identifies unnecessary rendering related to changing callback references.

Do not use it merely to make every function reference stable.

# 🗁 React Compiler and Automatic Memoization

React Compiler can automatically optimize many values and functions by applying memoization where appropriate.

With a correctly configured compiler, developers may need fewer manual calls to:

* `useMemo`
* `useCallback`
* `React.memo`

However, compiler support depends on project configuration and compatibility.

Understanding `useCallback` remains important when working with existing React applications, debugging dependencies, and understanding function identity.

# 🗁 Best Practices

* Use `useCallback` when stable function identity provides a real benefit.
* Include all reactive dependencies used by the callback.
* Prefer functional state updates when they eliminate unnecessary state dependencies.
* Combine it with `React.memo` when optimizing memoized child components.
* Avoid memoizing every event handler.
* Keep callbacks focused on a clear responsibility.
* Avoid mutating state inside callbacks.
* Do not expect `useCallback` to prevent the component itself from rendering.
* Use the simplest Effect structure possible.
* Measure performance before introducing unnecessary memoization.

# 🗁 Practical Exercises

**Counter Callbacks**

Create a counter with:

* Increment.
* Decrement.
* Reset.
* Increment by a custom amount.

Use `useCallback` and functional state updates.

**Memoized Child Component**

Create a parent component with a counter and a memoized child button.

Observe the child rendering behavior before and after stabilizing its callback prop.

**Todo Application**

Build a Todo application with:

* Add todo.
* Remove todo.
* Toggle completion.
* Edit todo.
* Clear completed todos.

Use stable callback functions where they benefit memoized child components.

**Custom Hook**

Create a `useCounter` custom Hook that returns:

* Current count.
* Increment function.
* Decrement function.
* Reset function.
* Set count function.

Use `useCallback` for the returned functions where appropriate.

**Effect Dependencies**

Create a component that uses a function inside an Effect.

Observe how declaring the function inside the component affects the Effect dependency list. Compare a `useCallback` solution with defining the function inside the Effect.

# 🗁 Key Takeaways

* `useCallback` caches a function definition between renders.
* It returns a function rather than the result of executing that function.
* Dependencies determine when React uses a new callback.
* React compares dependencies using `Object.is`.
* It helps preserve function references passed to memoized child components.
* It can be useful for functions used as Hook dependencies.
* Functional state updates can reduce callback dependencies.
* Missing dependencies can cause stale closures.
* It does not prevent the component containing the callback from rendering.
* It is a performance optimization, not a requirement for every function.

**Core principle:** Use `useCallback` when preserving a function reference helps avoid unnecessary work or correctly manage Hook dependencies.
