# useCallback in React

`useCallback` is a React Hook that caches a function definition between renders. It helps preserve a stable function reference when the dependencies have not changed.

It is particularly useful when passing callbacks to memoized child components or when a function is used as a dependency of another Hook.

# 🗁 What Is useCallback?

In React, a component can render multiple times when its state, props, or context changes.

Functions declared inside a component are recreated whenever that component renders.

Consider this example:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log("Button clicked");
  };

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}
```

Every render creates a new `handleClick` function.

This is normally not a problem. However, when passing functions to memoized child components, a new function reference can cause unnecessary child renders.

`useCallback` allows React to reuse the previous function reference while its dependencies remain unchanged.

```jsx
import { useCallback, useState } from "react";

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Button clicked");
  }, []);

  return (
    <div>
      <button onClick={() => setCount((value) => value + 1)}>
        Count: {count}
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}
```

Now React can reuse the same `handleClick` reference between renders.

# 🗁 useCallback Syntax

```jsx
const cachedFunction = useCallback(function, dependencies);
```

The Hook accepts two arguments:

* `function`: The function definition that React should cache.
* `dependencies`: An array containing every reactive value referenced by the function.

Example:

```jsx
const handleSubmit = useCallback(() => {
  console.log("Submitted:", userId);
}, [userId]);
```

React returns the same function reference until one of its dependencies changes.

# 🗁 How useCallback Works

React compares the dependencies from the current render with the dependencies from the previous render using `Object.is`.

Its behavior:

* If dependencies remain unchanged, React returns the previously cached function.
* If a dependency changes, React returns the function created during the current render.
* If the dependency array is omitted, a new function is returned on every render.

Example:

```jsx
import { useCallback, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Current count:", count);
  }, [count]);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase
      </button>

      <button onClick={handleClick}>
        Log Count
      </button>
    </div>
  );
}
```

When `count` changes, React creates and returns a new callback because the function depends on the updated value.

When other unrelated state changes, React can reuse the cached function.

# 🗁 useCallback with React.memo

One of the most common use cases for `useCallback` is preventing unnecessary rendering of memoized child components.

Consider this example without `useCallback`:

```jsx
import { memo, useState } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child rendered");

  return <button onClick={onClick}>Child Button</button>;
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    console.log("Child button clicked");
  };

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase Count
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}
```

Although `Child` is wrapped in `React.memo`, it renders again when `Parent` renders.

Why?

* `Parent` creates a new `handleClick` function.
* The new function has a different reference.
* `React.memo` detects that the `onClick` prop changed.
* React renders `Child` again.

Now use `useCallback`:

```jsx
import { memo, useCallback, useState } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child rendered");

  return <button onClick={onClick}>Child Button</button>;
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child button clicked");
  }, []);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase Count
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}
```

Now `handleClick` maintains the same reference between renders.

When the parent updates `count`, the child can skip rendering because its callback prop remains unchanged.

This optimization works when the child's other props are also unchanged.

# 🗁 useCallback with Dependencies

A callback may use props, state, or other values declared inside a component.

These values must be included in its dependency array.

Example:

```jsx
import { useCallback, useState } from "react";

function ShoppingCart() {
  const [quantity, setQuantity] = useState(1);

  const handleAddToCart = useCallback(() => {
    console.log("Adding quantity:", quantity);
  }, [quantity]);

  return (
    <div>
      <p>Quantity: {quantity}</p>

      <button onClick={() => setQuantity((value) => value + 1)}>
        Increase Quantity
      </button>

      <button onClick={handleAddToCart}>
        Add to Cart
      </button>
    </div>
  );
}
```

Whenever `quantity` changes, React returns a new callback that captures the updated quantity.

If you omit `quantity` from the dependency array, the callback can continue using an outdated value.

# 🗁 Functional State Updates

Sometimes a callback needs to update state based on its previous value.

You can use a functional state update to avoid depending on the current state value directly.

Without a functional update:

```jsx
const increment = useCallback(() => {
  setCount(count + 1);
}, [count]);
```

The callback depends on `count`, so its reference changes whenever `count` changes.

With a functional update:

```jsx
const increment = useCallback(() => {
  setCount((previousCount) => previousCount + 1);
}, []);
```

Now the callback does not need `count` as a dependency.

React provides the latest state value to the updater function.

This is particularly useful when creating stable callbacks that update state.

# 🗁 useCallback with useEffect

Functions can also be dependencies of `useEffect`.

Consider this example:

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  const fetchUser = () => {
    return fetch(`/api/users/${userId}`)
      .then((response) => response.json());
  };

  useEffect(() => {
    fetchUser().then(setUser);
  }, [fetchUser]);

  return <div>{user?.name}</div>;
}
```

The `fetchUser` function is recreated on every render.

Because it is an Effect dependency, this can cause the Effect to run again after every render.

One possible solution is `useCallback`:

```jsx
import { useCallback, useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  const fetchUser = useCallback(() => {
    return fetch(`/api/users/${userId}`)
      .then((response) => response.json());
  }, [userId]);

  useEffect(() => {
    fetchUser().then(setUser);
  }, [fetchUser]);

  return <div>{user?.name}</div>;
}
```

The callback reference changes when `userId` changes, so the Effect runs when the relevant user changes.

However, if a function is only needed inside an Effect, defining it directly inside the Effect is often simpler:

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    async function fetchUser() {
      const response = await fetch(`/api/users/${userId}`);
      const data = await response.json();

      setUser(data);
    }

    fetchUser();
  }, [userId]);

  return <div>{user?.name}</div>;
}
```

This avoids an unnecessary callback dependency.

# 🗁 useCallback vs useMemo

Both Hooks cache values between renders, but they serve different purposes.

| Feature | useCallback | useMemo |
| --- | --- | --- |
| Purpose | Cache a function reference | Cache a calculated value |
| Returns | Function | Calculation result |
| Calculation | Does not execute the callback to obtain a value | Executes the calculation function |
| Main use | Stable callbacks | Expensive calculations and stable values |

Example with `useCallback`:

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

Example with `useMemo`:

```jsx
const total = useMemo(() => {
  return price * quantity;
}, [price, quantity]);
```

Conceptually, `useCallback` is equivalent to using `useMemo` to return a function:

```jsx
const handleClick = useMemo(() => {
  return () => {
    console.log("Clicked");
  };
}, []);
```

Use `useCallback` when you want to cache a function reference. Use `useMemo` when you want to cache the result of a calculation.

# 🗁 useCallback vs React.memo

These APIs solve different problems.

| API | Responsibility |
| --- | --- |
| `useCallback` | Preserves a function reference |
| `React.memo` | Can skip rendering a component when its props remain unchanged |

They are often used together.

```jsx
import { memo, useCallback, useState } from "react";

const SaveButton = memo(function SaveButton({ onSave }) {
  console.log("SaveButton rendered");

  return <button onClick={onSave}>Save</button>;
});

function Editor() {
  const [content, setContent] = useState("");

  const handleSave = useCallback(() => {
    console.log("Saving:", content);
  }, [content]);

  return (
    <div>
      <textarea
        value={content}
        onChange={(event) => setContent(event.target.value)}
      />

      <SaveButton onSave={handleSave} />
    </div>
  );
}
```

The child can skip rendering when its callback prop remains unchanged. When `content` changes, the callback changes too, so the child receives a new prop.

# 🗁 useCallback Without Dependencies

A dependency array should normally be provided.

Without one:

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
});
```

React returns a new function on every render, providing no caching benefit.

With an empty array:

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

React can reuse the same function reference between renders.

Use an empty dependency array only when the callback does not rely on changing reactive values.

With dependencies:

```jsx
const handleClick = useCallback(() => {
  console.log(userId);
}, [userId]);
```

React returns a new function when `userId` changes.

# 🗁 Pure Callback Functions and Side Effects

Unlike the calculation function passed to `useMemo`, a callback passed to `useCallback` is not executed during rendering just because it is declared.

It executes when something invokes it, such as an event handler or another function.

This makes it appropriate for event handling and other operations.

Example:

```jsx
const handleSubmit = useCallback(async () => {
  await fetch("/api/submit", {
    method: "POST",
    body: JSON.stringify(formData),
  });
}, [formData]);
```

The request runs when `handleSubmit` is invoked, not when React creates or returns the callback.

Keep callback dependencies complete and avoid stale values.

# 🗁 Common Mistakes

**Using useCallback everywhere**

```jsx
const getFullName = useCallback(() => {
  return firstName + " " + lastName;
}, [firstName, lastName]);
```

If the function does not need a stable reference, ordinary function declaration is simpler.

**Missing dependencies**

```jsx
const handleClick = useCallback(() => {
  console.log(userId);
}, []);
```

This callback captures the initial `userId`.

Correct:

```jsx
const handleClick = useCallback(() => {
  console.log(userId);
}, [userId]);
```

**Expecting useCallback to prevent rendering**

`useCallback` does not stop a component from rendering. It only caches a function reference.

**Using useCallback without a dependency array**

```jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
});
```

This provides no reference stability.

**Using useCallback to fix every Effect**

Sometimes moving a function inside an Effect is simpler and more reliable than memoizing it.

**Ignoring exhaustive-deps**

Do not remove required dependencies simply to keep a callback reference stable. Correct dependency relationships are more important than preserving a reference.

# 🗁 Strict Mode and Development Behavior

React Strict Mode may call component functions more than once during development to help identify impure rendering logic.

The function passed to `useCallback` is a function definition, not a calculation that React executes to produce its return value.

Do not confuse callback creation with callback invocation.

Your components and callbacks should still follow React's rules and avoid relying on a particular number of development renders.

# 🗁 React Compiler and Automatic Memoization

React Compiler can automatically optimize many function and value references in supported configurations.

This can reduce the need for manually adding `useCallback`, `useMemo`, and `React.memo`.

However, this depends on the project using a supported and configured compiler setup. Manual knowledge remains important for understanding existing code and diagnosing performance behavior.

# 🗁 When Should You Use useCallback?

Use `useCallback` when:

* Passing a callback to a child component wrapped in `React.memo`.
* A function is a dependency of another Hook and its reference stability matters.
* A callback is passed to a custom Hook that relies on stable references.
* A stable function reference is needed by an optimized component or library integration.
* You want to avoid recreating a callback when its dependencies remain unchanged.

Avoid it when:

* The function is inexpensive and its reference does not matter.
* The callback is only used inside an Effect where it can be declared directly.
* It makes dependency relationships more complicated.
* You are using it without a measurable or architectural reason.

# 🗁 Best Practices

* Use `useCallback` when function identity matters.
* Combine it with `React.memo` when stable callback props help prevent unnecessary child renders.
* Include all reactive dependencies.
* Prefer functional state updates when they remove unnecessary state dependencies.
* Avoid memoizing every event handler by default.
* Do not use it as a replacement for `useMemo`.
* Do not expect it to prevent component rendering.
* Consider moving functions inside Effects when they are only used there.
* Use React DevTools Profiler to identify actual rendering bottlenecks.
* Consider React Compiler when available in the project.

# 🗁 Practical Exercises

**Exercise: Counter Callback**

Create a counter component.

* Create an increment callback using `useCallback`.
* Update the counter using a functional state update.
* Keep the callback independent of the current count.
* Verify that it remains stable between renders.

**Exercise: Memoized Child Component**

Create a parent component and a child wrapped with `React.memo`.

* Pass a function from the parent to the child.
* Update unrelated parent state.
* Observe how the child renders.
* Apply `useCallback` and compare the behavior.

**Exercise: Todo Application**

Create a todo application.

* Add a todo.
* Delete a todo.
* Toggle completion.
* Create callbacks for each operation.
* Use functional state updates where appropriate.
* Pass callbacks to memoized todo components.

**Exercise: Search Application**

Create a search component.

* Maintain a search query.
* Create a search callback using `useCallback`.
* Pass it to a child component.
* Add unrelated state to the parent.
* Observe whether the callback reference remains stable.

**Exercise: Custom Hook**

Create a custom Hook called `useCounter`.

* Maintain a counter using `useState`.
* Return an increment callback.
* Return a decrement callback.
* Use `useCallback` for both functions.
* Test the Hook in multiple components.

# 🗁 Key Takeaways

* `useCallback` caches a function reference between renders.
* Its syntax is `useCallback(function, dependencies)`.
* React compares dependencies using `Object.is`.
* A dependency change produces a new callback reference.
* It is useful when passing callbacks to memoized child components.
* It can stabilize function dependencies used by other Hooks.
* Functional state updates can eliminate unnecessary dependencies.
* It does not prevent component rendering.
* It is different from `useMemo` and `React.memo`.
* Avoid using it for every function.
* React Compiler can automate many memoization optimizations in supported projects.

`useCallback` is primarily about function identity, not making the function's execution faster. Use it when preserving a function reference provides a meaningful optimization or satisfies a dependency requirement.
