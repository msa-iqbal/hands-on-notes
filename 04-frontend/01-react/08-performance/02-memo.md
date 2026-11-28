# React.memo

`React.memo` is a React API that allows a component to skip rendering when its props have not changed.

It is a performance optimization that can reduce unnecessary component rendering, especially when a component is expensive to render and frequently receives the same props.

By default, when a parent component renders again, React also renders its child components.

`React.memo` can prevent some of these child renders by comparing the previous props with the new props.

# 🗁 What Is React.memo?

`memo` is a higher-order component that wraps a React component and returns a memoized version of it.

Example:

```jsx
import { memo } from "react";

const UserCard = memo(function UserCard({ name, email }) {
  console.log("UserCard rendered");

  return (
    <div>
      <h2>{name}</h2>
      <p>{email}</p>
    </div>
  );
});

export default UserCard;
```

When the parent component renders again, React compares the previous and next props.

If the props are unchanged according to the comparison, React can reuse the previous rendered result instead of rendering `UserCard` again.

# 🗁 Understanding the Problem Without React.memo

Consider a parent component with a child component.

```jsx
import { useState } from "react";

function Child() {
  console.log("Child rendered");

  return <h2>Child Component</h2>;
}

function Parent() {
  const [count, setCount] = useState(0);

  console.log("Parent rendered");

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child />
    </div>
  );
}

export default Parent;
```

When the button is clicked:

* `Parent` renders again because its state changes.
* `Child` also renders because its parent renders.
* The child output remains the same.

For an inexpensive child, this is usually not a problem.

However, if the child performs expensive rendering work, avoiding unnecessary renders may improve performance.

# 🗁 Optimizing with React.memo

Wrap the child component with `memo`.

```jsx
import { memo, useState } from "react";

const Child = memo(function Child() {
  console.log("Child rendered");

  return <h2>Child Component</h2>;
});

function Parent() {
  const [count, setCount] = useState(0);

  console.log("Parent rendered");

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child />
    </div>
  );
}

export default Parent;
```

Now:

* `Parent` renders when its state changes.
* React checks the child's props.
* The child has no props.
* Its previous and next props are equivalent.
* React can skip rendering the child.

The child may still render for other reasons, such as its own state or consumed context changing.

# 🗁 How React.memo Works

By default, `memo` compares each prop in the previous render with the corresponding prop in the next render using `Object.is`.

Conceptually:

```text
Previous props
      |
      v
New props
      |
      v
Compare each prop using Object.is
      |
      v
Are all props equal?
      |
   Yes | No
      | 
      v
Skip | Render component
render|
```

Example:

```jsx
Object.is("John", "John"); // true

Object.is(10, 10); // true

Object.is(true, true); // true

Object.is({}, {}); // false

Object.is([], []); // false
```

Primitive values are generally straightforward to compare.

Objects, arrays, and functions are compared by reference.

This distinction is important when using `React.memo`.

# 🗁 React.memo with Primitive Props

Primitive values work well with the default shallow prop comparison.

Example:

```jsx
import { memo, useState } from "react";

const UserCard = memo(function UserCard({ name, age }) {
  console.log("UserCard rendered");

  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
});

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <UserCard name="John" age={25} />
    </div>
  );
}

export default App;
```

When `count` changes, the parent renders again.

However, the child's primitive props remain unchanged.

React can skip rendering `UserCard`.

# 🗁 React.memo with Object Props

Objects create a common memoization problem.

Consider:

```jsx
import { memo, useState } from "react";

const UserCard = memo(function UserCard({ user }) {
  console.log("UserCard rendered");

  return <h2>{user.name}</h2>;
});

function App() {
  const [count, setCount] = useState(0);

  const user = {
    name: "John",
    email: "john@example.com",
  };

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <UserCard user={user} />
    </div>
  );
}
```

Although the object contains the same values, a new object is created whenever `App` renders.

Therefore:

```jsx
Object.is(previousUser, nextUser); // false
```

React treats the prop as changed and renders `UserCard` again.

# 🗁 Stabilizing Object Props with useMemo

When a stable object reference is useful, `useMemo` can preserve it between renders.

```jsx
import { memo, useMemo, useState } from "react";

const UserCard = memo(function UserCard({ user }) {
  console.log("UserCard rendered");

  return <h2>{user.name}</h2>;
});

function App() {
  const [count, setCount] = useState(0);

  const user = useMemo(
    () => ({
      name: "John",
      email: "john@example.com",
    }),
    []
  );

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <UserCard user={user} />
    </div>
  );
}
```

Now the `user` reference remains stable while its dependencies remain unchanged.

Consequently, `React.memo` can skip rendering `UserCard` when only `count` changes.

Use this technique when profiling shows that stabilizing the object reference provides a meaningful benefit.

# 🗁 React.memo with Array Props

Arrays behave like objects during reference comparison.

Consider:

```jsx
const ProductList = memo(function ProductList({ products }) {
  console.log("ProductList rendered");

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
});

function App() {
  const [count, setCount] = useState(0);

  const products = [
    { id: 1, name: "Laptop" },
    { id: 2, name: "Keyboard" },
  ];

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <ProductList products={products} />
    </div>
  );
}
```

A new array is created on every parent render.

Even if its contents are identical, the reference changes.

To preserve the reference:

```jsx
const products = useMemo(
  () => [
    { id: 1, name: "Laptop" },
    { id: 2, name: "Keyboard" },
  ],
  []
);
```

This can allow the memoized component to skip unnecessary renders.

# 🗁 React.memo with Function Props

Functions are also compared by reference.

Consider:

```jsx
import { memo, useState } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      Click Child
    </button>
  );
});

function Parent() {
  const [count, setCount] = useState(0);

  function handleClick() {
    console.log("Child clicked");
  }

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}
```

Every parent render creates a new `handleClick` function.

The function reference changes, so the memoized child renders again.

# 🗁 Stabilizing Function Props with useCallback

`useCallback` can preserve a function reference between renders while its dependencies remain unchanged.

```jsx
import { memo, useCallback, useState } from "react";

const Child = memo(function Child({ onClick }) {
  console.log("Child rendered");

  return (
    <button onClick={onClick}>
      Click Child
    </button>
  );
});

function Parent() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Child clicked");
  }, []);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <Child onClick={handleClick} />
    </div>
  );
}
```

Now the callback reference remains stable.

When `count` changes, React can skip rendering the child because its `onClick` prop remains unchanged.

# 🗁 React.memo with Component State

`React.memo` only optimizes rendering caused by unchanged props.

It does not prevent a component from rendering when its own state changes.

Example:

```jsx
import { memo, useState } from "react";

const Counter = memo(function Counter({ title }) {
  const [count, setCount] = useState(0);

  console.log("Counter rendered");

  return (
    <div>
      <h2>{title}</h2>

      <p>{count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
});
```

The component renders when its own `count` state changes, even if its props remain unchanged.

This is expected behavior.

# 🗁 React.memo with Context

A memoized component can still render when a context value it consumes changes.

Example:

```jsx
import { createContext, memo, useContext, useState } from "react";

const ThemeContext = createContext("light");

const ThemeDisplay = memo(function ThemeDisplay() {
  const theme = useContext(ThemeContext);

  console.log("ThemeDisplay rendered");

  return <p>Current theme: {theme}</p>;
});

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={theme}>
      <button
        onClick={() =>
          setTheme((previous) =>
            previous === "light" ? "dark" : "light"
          )
        }
      >
        Toggle Theme
      </button>

      <ThemeDisplay />
    </ThemeContext.Provider>
  );
}
```

When the context value changes, `ThemeDisplay` renders again.

`React.memo` does not block updates from context consumed by the component.

This is important when designing applications with frequently changing global context values.

# 🗁 React.memo with a Custom Comparison Function

By default, `memo` compares props using `Object.is`.

You can provide a custom comparison function when the default comparison is insufficient.

Syntax:

```jsx
memo(Component, arePropsEqual);
```

Example:

```jsx
import { memo } from "react";

const UserCard = memo(
  function UserCard({ user }) {
    return (
      <div>
        <h2>{user.name}</h2>
        <p>{user.email}</p>
      </div>
    );
  },
  (previousProps, nextProps) => {
    return (
      previousProps.user.name === nextProps.user.name &&
      previousProps.user.email === nextProps.user.email
    );
  }
);
```

The comparison function returns:

* `true` when the component can skip rendering.
* `false` when the component should render.

Be careful when implementing custom comparisons.

A comparison function must account for every prop that affects the component's output or behavior.

Ignoring a function prop, for example, can cause a component to retain an outdated callback and its captured values.

Custom comparisons can also be more expensive than rendering the component itself.

Use them only when there is a measurable benefit.

# 🗁 React.memo and Children Props

The `children` prop is also compared like any other prop.

Consider:

```jsx
import { memo, useState } from "react";

const Container = memo(function Container({ children }) {
  console.log("Container rendered");

  return <section>{children}</section>;
});

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <Container>
        <h2>Hello React</h2>
      </Container>
    </div>
  );
}
```

The JSX expression passed as `children` creates a React element object.

When the parent renders again, a new element object is generally created.

Therefore, the `children` reference changes and `Container` may render again.

Memoization works best when the relevant props, including `children`, remain referentially stable.

# 🗁 React.memo and Component Identity

A memoized component should be declared outside the parent component whenever possible.

Good:

```jsx
import { memo, useState } from "react";

const UserCard = memo(function UserCard({ name }) {
  return <h2>{name}</h2>;
});

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        {count}
      </button>

      <UserCard name="John" />
    </div>
  );
}
```

Avoid defining the component inside another component:

```jsx
function App() {
  const [count, setCount] = useState(0);

  const UserCard = memo(function UserCard({ name }) {
    return <h2>{name}</h2>;
  });

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        {count}
      </button>

      <UserCard name="John" />
    </div>
  );
}
```

In the second example, a new component type is created every time `App` renders.

React can treat it as a different component type, causing the previous instance to be removed and a new one mounted.

This can reset state and defeat the intended memoization.

# 🗁 React.memo and Reconciliation

`React.memo` participates in React's rendering and reconciliation process.

It can allow React to skip rendering a component when its props remain unchanged.

However, it does not prevent every update.

A memoized component may still render because of:

* Its own state changing.
* A context value it consumes changing.
* An external store subscription changing.
* A parent passing different props.
* Other React update conditions.

It is an optimization mechanism, not a guarantee that the component will never render again.

# 🗁 React.memo and React Compiler

Modern React development can use React Compiler to automatically optimize component rendering and memoization opportunities.

React Compiler can reduce the need for manually applying `memo`, `useMemo`, and `useCallback` in supported projects.

However:

* Compiler adoption depends on project configuration.
* Not every project uses React Compiler.
* Manual memoization may still be appropriate in some situations.
* Pure rendering logic remains essential.
* Performance should still be measured.

Do not assume that every React project automatically receives compiler optimizations.

# 🗁 When Should You Use React.memo?

`React.memo` is most useful when:

* A component renders frequently.
* Its props often remain unchanged.
* Its rendering work is expensive.
* A parent frequently renders for unrelated reasons.
* Profiling shows that skipping the render improves performance.

It is often unnecessary when:

* A component is very small.
* Rendering is inexpensive.
* Props change on nearly every render.
* The component rarely renders.
* Memoization introduces more complexity than benefit.

Example of an unnecessary optimization:

```jsx
import { memo } from "react";

const Heading = memo(function Heading({ title }) {
  return <h1>{title}</h1>;
});
```

For a simple heading, memoization may provide no meaningful improvement.

A normal component is usually sufficient.

# 🗁 React.memo vs useMemo vs useCallback

These APIs solve related but different problems.

| API | Purpose | What it memoizes |
| --- | --- | --- |
| `React.memo` | Skip component rendering when props are unchanged | Component rendering |
| `useMemo` | Reuse a calculated result | A value |
| `useCallback` | Reuse a function reference | A function |

Example:

```jsx
import { memo, useCallback, useMemo, useState } from "react";

const ProductList = memo(function ProductList({ products, onSelect }) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          <button onClick={() => onSelect(product.id)}>
            {product.name}
          </button>
        </li>
      ))}
    </ul>
  );
});

function App({ allProducts }) {
  const [search, setSearch] = useState("");

  const products = useMemo(
    () =>
      allProducts.filter((product) =>
        product.name.toLowerCase().includes(search.toLowerCase())
      ),
    [allProducts, search]
  );

  const handleSelect = useCallback((id) => {
    console.log("Selected product:", id);
  }, []);

  return (
    <div>
      <input
        value={search}
        onChange={(event) => setSearch(event.target.value)}
      />

      <ProductList
        products={products}
        onSelect={handleSelect}
      />
    </div>
  );
}
```

Here:

* `memo` can skip rendering `ProductList` when its props are unchanged.
* `useMemo` caches the filtered product array.
* `useCallback` preserves the selection function reference.

These APIs can work together, but they should be used only when they solve an actual performance problem.

# 🗁 Common React.memo Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Memoizing every component | Adds unnecessary complexity | Memoize measured bottlenecks |
| Passing new object props | Default comparison detects a change | Stabilize references when useful |
| Passing new function props | Callback references change | Consider `useCallback` |
| Defining memoized components inside parents | Component identity changes | Declare components outside |
| Expecting memo to block state updates | Own state still triggers rendering | Understand update sources |
| Expecting memo to block context updates | Consumed context changes still trigger rendering | Structure context appropriately |
| Writing expensive custom comparisons | Comparison can cost more than rendering | Profile before adding custom logic |
| Ignoring function props in custom comparisons | Can preserve outdated behavior | Compare every behaviorally relevant prop |
| Assuming memo prevents DOM updates completely | It only optimizes component rendering | Understand reconciliation and commit behavior |

# 🗁 Best Practices

* Measure component performance before applying memoization.
* Use `React.memo` for components with expensive rendering work.
* Prefer simple and predictable component props.
* Avoid unnecessary object and function creation when stable references matter.
* Use `useMemo` for expensive calculations when appropriate.
* Use `useCallback` when stable callback identity is useful.
* Declare component definitions outside parent components.
* Keep rendering logic pure.
* Avoid custom comparison functions unless necessary.
* Remember that state and context updates can still render memoized components.
* Consider React Compiler when it is available and configured.
* Keep optimization code understandable and maintainable.

# 🗁 Practice Exercises

**Exercise: Basic React.memo**

Create a parent and child component.

Requirements:

* Add state to the parent.
* Log rendering in both components.
* Update the parent state.
* Observe child rendering.
* Wrap the child with `memo`.
* Compare the results.

**Exercise: Object Props**

Create a memoized user card.

Requirements:

* Pass a user object from the parent.
* Update unrelated parent state.
* Observe the child rendering.
* Stabilize the object with `useMemo`.
* Compare the results.

**Exercise: Function Props**

Create a memoized button component.

Requirements:

* Pass an event handler from the parent.
* Observe how a new function reference affects rendering.
* Use `useCallback`.
* Compare the rendering behavior.

**Exercise: Context and Memo**

Create a theme context.

Requirements:

* Wrap a context-consuming component with `memo`.
* Change the context value.
* Observe the component rendering.
* Explain why memoization does not block the context update.

**Exercise: Custom Comparison**

Create a memoized product card.

Requirements:

* Pass an object as a prop.
* Implement a custom comparison function.
* Compare selected fields.
* Test changes to every relevant field.
* Verify that no outdated output or callback is retained.

**Exercise: Performance Profiling**

Create a dashboard with several components.

Requirements:

* Use React Developer Tools Profiler.
* Identify components with expensive rendering.
* Apply `React.memo` selectively.
* Measure the results.
* Compare performance before and after optimization.

# 🗁 Key Takeaways

* `React.memo` is a higher-order component used to optimize component rendering.
* It can skip rendering when props remain unchanged.
* By default, props are compared using `Object.is`.
* Objects, arrays, and functions are compared by reference.
* New object and function references can prevent memoization.
* `useMemo` can stabilize calculated values.
* `useCallback` can stabilize function references.
* A memoized component can still render when its own state or consumed context changes.
* Component definitions should generally remain outside parent components.
* Custom comparison functions require careful implementation.
* React Compiler can automate some memoization opportunities in supported projects.
* `React.memo` is an optimization, not a guarantee.
* Profile first and memoize only when it provides a meaningful benefit.
