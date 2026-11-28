# useMemo Hook

The `useMemo` Hook is a React performance optimization Hook that allows you to cache the result of an expensive calculation between renders.

It helps avoid unnecessarily repeating calculations when the inputs have not changed.

Instead of recalculating a value on every render, React can reuse the previously calculated value when its dependencies remain the same.

# 🗁 What Is useMemo?

`useMemo` is a built-in React Hook that memoizes the result of a calculation.

The basic syntax is:

```jsx
const cachedValue = useMemo(
  () => calculateValue(),
  [dependencies]
);
```

It accepts two arguments:

* **Calculation function:** A function that returns the value you want to cache.
* **Dependencies:** An array containing all reactive values used by the calculation.

It returns the calculated value.

Example:

```jsx
import { useMemo } from "react";

function ProductList({ products, searchTerm }) {
  const filteredProducts = useMemo(() => {
    return products.filter(product =>
      product.name
        .toLowerCase()
        .includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]);

  return (
    <ul>
      {filteredProducts.map(product => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

Here, React can reuse the previous filtered result when neither `products` nor `searchTerm` has changed.

# 🗁 Why useMemo Is Needed

React components execute their rendering logic again when they receive relevant updates.

This means calculations inside a component normally run again on every render.

Consider this example:

```jsx
function ProductList({ products }) {
  const filteredProducts = products.filter(
    product => product.price > 100
  );

  return (
    <ul>
      {filteredProducts.map(product => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

The filtering operation runs whenever `ProductList` renders.

For a small array, this is usually inexpensive.

However, imagine filtering thousands of records, sorting large datasets, or performing complex calculations.

Repeated calculations may become expensive.

`useMemo` can cache the result:

```jsx
import { useMemo } from "react";

function ProductList({ products }) {
  const filteredProducts = useMemo(() => {
    return products.filter(
      product => product.price > 100
    );
  }, [products]);

  return (
    <ul>
      {filteredProducts.map(product => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

Now React can reuse the filtered array while the `products` dependency remains unchanged.

# 🗁 Understanding Dependencies

The dependency array tells React when the cached calculation may need to be recomputed.

React compares each dependency with its previous value using `Object.is`.

There are three common dependency patterns.

**With an empty dependency array**

```jsx
const value = useMemo(() => {
  return calculateValue();
}, []);
```

The calculation runs during initial rendering and is reused across subsequent renders.

React may perform additional development checks, so do not rely on the calculation executing exactly once.

**With dependencies**

```jsx
const total = useMemo(() => {
  return price * quantity;
}, [price, quantity]);
```

React recalculates the value when either `price` or `quantity` changes.

**Without a dependency array**

```jsx
const total = useMemo(() => {
  return price * quantity;
});
```

Without a dependency array, the calculation runs on every render.

This generally provides no memoization benefit.

# 🗁 useMemo with Expensive Calculations

Consider an application that calculates the total value of a large collection of products.

```jsx
function calculateTotal(products) {
  console.log("Calculating total...");

  return products.reduce((total, product) => {
    return total + product.price * product.quantity;
  }, 0);
}
```

Without memoization:

```jsx
function ShoppingCart({ products }) {
  const total = calculateTotal(products);

  return <h2>Total: ${total}</h2>;
}
```

Every render recalculates the total.

With `useMemo`:

```jsx
import { useMemo } from "react";

function ShoppingCart({ products }) {
  const total = useMemo(() => {
    return calculateTotal(products);
  }, [products]);

  return <h2>Total: ${total}</h2>;
}
```

The calculation is reused when the `products` reference remains unchanged.

This is useful when:

* Calculations are computationally expensive.
* Large collections require filtering or sorting.
* Derived values depend on multiple inputs.
* Profiling shows that repeated calculations affect performance.

# 🗁 useMemo with Filtering and Searching

Search functionality often involves filtering data based on user input.

```jsx
import { useMemo, useState } from "react";

const users = [
  { id: 1, name: "Alice", role: "Admin" },
  { id: 2, name: "Bob", role: "Developer" },
  { id: 3, name: "Charlie", role: "Designer" },
  { id: 4, name: "David", role: "Developer" }
];

function UserSearch() {
  const [searchTerm, setSearchTerm] = useState("");

  const filteredUsers = useMemo(() => {
    return users.filter(user =>
      user.name
        .toLowerCase()
        .includes(searchTerm.toLowerCase())
    );
  }, [searchTerm]);

  return (
    <div>
      <input
        value={searchTerm}
        onChange={event =>
          setSearchTerm(event.target.value)
        }
        placeholder="Search users..."
      />

      <ul>
        {filteredUsers.map(user => (
          <li key={user.id}>
            {user.name} - {user.role}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

The filtered list is recalculated when the search term changes.

In this particular example, the dataset is small, so memoization is not necessary for performance. It demonstrates the API rather than a guaranteed optimization.

# 🗁 useMemo with Sorting

Sorting can be another expensive operation when working with large datasets.

```jsx
import { useMemo, useState } from "react";

function ProductTable({ products }) {
  const [sortOrder, setSortOrder] = useState("asc");

  const sortedProducts = useMemo(() => {
    return [...products].sort((a, b) => {
      if (sortOrder === "asc") {
        return a.price - b.price;
      }

      return b.price - a.price;
    });
  }, [products, sortOrder]);

  return (
    <div>
      <button
        onClick={() =>
          setSortOrder(current =>
            current === "asc" ? "desc" : "asc"
          )
        }
      >
        Sort: {sortOrder}
      </button>

      <ul>
        {sortedProducts.map(product => (
          <li key={product.id}>
            {product.name}: ${product.price}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

Notice the use of:

```jsx
[...products].sort(...)
```

The spread operator creates a new array before sorting.

This prevents mutation of the original `products` array.

# 🗁 useMemo with Derived State

Derived values are values calculated from existing props or state.

For example:

```jsx
const subtotal = price * quantity;

const tax = subtotal * taxRate;

const total = subtotal + tax;
```

These calculations are straightforward and usually do not require `useMemo`.

However, if the derived calculation is expensive, memoization may be useful.

```jsx
const statistics = useMemo(() => {
  return {
    total: orders.length,
    revenue: orders.reduce(
      (sum, order) => sum + order.amount,
      0
    ),
    average:
      orders.length > 0
        ? orders.reduce(
            (sum, order) => sum + order.amount,
            0
          ) / orders.length
        : 0
  };
}, [orders]);
```

The result is an object containing calculated statistics.

You can use the returned object directly:

```jsx
<h2>Total Orders: {statistics.total}</h2>

<h2>Revenue: {statistics.revenue}</h2>

<h2>Average: {statistics.average}</h2>
```

Do not use `useMemo` simply because a value is derived. Ordinary calculations are often clearer without it.

# 🗁 useMemo and Referential Equality

One important use of `useMemo` is preserving object and array references between renders.

JavaScript creates a new object or array whenever an object literal or array literal is evaluated.

For example:

```jsx
function Dashboard() {
  const options = {
    theme: "dark",
    layout: "grid"
  };

  return <Widget options={options} />;
}
```

Every render creates a new `options` object.

Even when its properties are identical, its reference is different.

```jsx
const first = { theme: "dark" };
const second = { theme: "dark" };

console.log(first === second); // false
```

Memoization can preserve the reference:

```jsx
import { useMemo } from "react";

function Dashboard() {
  const options = useMemo(() => {
    return {
      theme: "dark",
      layout: "grid"
    };
  }, []);

  return <Widget options={options} />;
}
```

Now React can reuse the same memoized object while its dependencies remain unchanged.

This is particularly useful when passing objects or arrays to memoized child components.

# 🗁 useMemo with React.memo

`React.memo` is a component memoization mechanism that can skip rendering a child when its props have not changed according to its comparison behavior.

Consider:

```jsx
import { memo, useState } from "react";

const UserProfile = memo(function UserProfile({
  user
}) {
  console.log("UserProfile rendered");

  return <h2>{user.name}</h2>;
});

function Dashboard() {
  const [count, setCount] = useState(0);

  const user = {
    name: "Alice",
    role: "Developer"
  };

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <UserProfile user={user} />
    </div>
  );
}
```

Although `UserProfile` is wrapped in `memo`, the parent creates a new `user` object on every render.

The new reference causes the child to render again.

Use `useMemo` to preserve the object reference:

```jsx
import { memo, useMemo, useState } from "react";

const UserProfile = memo(function UserProfile({
  user
}) {
  console.log("UserProfile rendered");

  return <h2>{user.name}</h2>;
});

function Dashboard() {
  const [count, setCount] = useState(0);

  const user = useMemo(() => ({
    name: "Alice",
    role: "Developer"
  }), []);

  return (
    <div>
      <button onClick={() => setCount(count + 1)}>
        Count: {count}
      </button>

      <UserProfile user={user} />
    </div>
  );
}
```

Now the `user` reference remains stable, allowing `React.memo` to skip unnecessary child renders when other props remain unchanged.

Important distinction:

* `React.memo` memoizes component rendering based on props.
* `useMemo` memoizes a calculated value.
* They solve related but different optimization problems.

# 🗁 useMemo with useCallback

`useMemo` and `useCallback` are closely related.

`useMemo` caches the result of a calculation.

```jsx
const value = useMemo(() => {
  return calculateValue();
}, [dependency]);
```

`useCallback` caches a function definition.

```jsx
const handleClick = useCallback(() => {
  performAction();
}, [dependency]);
```

Conceptually, `useCallback` can be expressed using `useMemo`:

```jsx
const handleClick = useMemo(() => {
  return () => {
    performAction();
  };
}, [dependency]);
```

However, use `useCallback` when your intention is specifically to cache a function.

A detailed discussion of `useCallback` is covered in its dedicated chapter.

# 🗁 Dependency Management

Dependencies are one of the most important parts of using `useMemo` correctly.

Every reactive value referenced inside the calculation must be included in the dependency array.

Incorrect:

```jsx
const filteredUsers = useMemo(() => {
  return users.filter(user =>
    user.name.includes(searchTerm)
  );
}, [users]);
```

The calculation also uses `searchTerm`, but it is missing from the dependency list.

Correct:

```jsx
const filteredUsers = useMemo(() => {
  return users.filter(user =>
    user.name.includes(searchTerm)
  );
}, [users, searchTerm]);
```

Missing dependencies can produce stale calculations.

The dependency list should describe the actual values used by the calculation, not an arbitrary collection of values.

React's Hooks linting rules can help detect missing dependencies.

# 🗁 Object Dependencies

A common mistake is creating an object outside the calculation and then using it as a dependency.

```jsx
function ProductList({ products }) {
  const options = {
    minPrice: 100,
    maxPrice: 500
  };

  const filteredProducts = useMemo(() => {
    return products.filter(product =>
      product.price >= options.minPrice &&
      product.price <= options.maxPrice
    );
  }, [products, options]);

  return <div>{filteredProducts.length}</div>;
}
```

The `options` object is recreated on every render.

Therefore, its reference changes and the calculation runs again.

One solution is to move the object inside the calculation:

```jsx
function ProductList({ products }) {
  const filteredProducts = useMemo(() => {
    const options = {
      minPrice: 100,
      maxPrice: 500
    };

    return products.filter(product =>
      product.price >= options.minPrice &&
      product.price <= options.maxPrice
    );
  }, [products]);

  return <div>{filteredProducts.length}</div>;
}
```

Now the dependency array only needs `products`.

If the options are dynamic, depend on their primitive values:

```jsx
const filteredProducts = useMemo(() => {
  return products.filter(product =>
    product.price >= minPrice &&
    product.price <= maxPrice
  );
}, [products, minPrice, maxPrice]);
```

# 🗁 useMemo and State Updates

Memoized calculations must be based on current state and props.

Consider:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  const doubled = useMemo(() => {
    return count * 2;
  }, [count]);

  return (
    <div>
      <h2>Count: {count}</h2>

      <h2>Doubled: {doubled}</h2>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

Whenever `count` changes, React recalculates `doubled`.

For this simple multiplication, `useMemo` is unnecessary:

```jsx
const doubled = count * 2;
```

This is easier to understand and has less overhead.

Memoization should solve an actual performance problem rather than add complexity to ordinary calculations.

# 🗁 useMemo Is Not a State Management Tool

`useMemo` should not be used as a replacement for state.

Incorrect:

```jsx
const [count, setCount] = useState(0);

const value = useMemo(() => {
  return count + 1;
}, [count]);
```

If you need to store and update a value based on user interaction, use state.

If you need to calculate a value from existing state or props, derive it directly or memoize it when necessary.

Also, do not rely on `useMemo` for correctness or persistent storage.

React treats memoization as a performance optimization and may discard cached values in certain circumstances.

Your component must still produce correct behavior if the calculation runs again.

# 🗁 useMemo and Strict Mode

React Strict Mode performs additional development checks to help identify impure rendering logic.

A `useMemo` calculation may run more than once during development.

For example:

```jsx
const result = useMemo(() => {
  console.log("Calculating...");

  return expensiveCalculation(data);
}, [data]);
```

You may observe more than one calculation during development.

This does not mean memoization is broken.

The calculation must remain pure so that repeated execution produces the same result for the same inputs.

Do not perform side effects inside a `useMemo` calculation.

# 🗁 When Not to Use useMemo

Memoization has its own costs and should not be applied automatically.

Avoid `useMemo` when:

* The calculation is inexpensive.
* The component renders infrequently.
* The dependency values change on almost every render.
* Memoization makes the code harder to understand.
* You are using it only to avoid writing a normal calculation.
* You need to perform a side effect.
* You are trying to store state persistently.

For example:

```jsx
const fullName = `${firstName} ${lastName}`;
```

This is already efficient and readable.

There is no practical reason to write:

```jsx
const fullName = useMemo(() => {
  return `${firstName} ${lastName}`;
}, [firstName, lastName]);
```

Prefer simple code unless measurement or a specific optimization requirement justifies memoization.

# 🗁 React Compiler and Automatic Memoization

Modern React development can also use React Compiler.

React Compiler can automatically optimize components and values by applying memoization where appropriate.

When the compiler is correctly configured, it can reduce the need for manually adding `useMemo`, `useCallback`, and `React.memo`.

However:

* Compiler availability depends on project configuration.
* Existing applications may not use it.
* Manual memoization may still be useful in some situations.
* Understanding memoization remains important for debugging and performance analysis.

Do not add manual memoization everywhere simply because an application uses React.

# 🗁 Measuring Performance

The best way to decide whether `useMemo` is necessary is to measure performance.

Useful React tools include:

**React Developer Tools Profiler**

The Profiler helps identify:

* Components that render frequently.
* Expensive rendering operations.
* Changes that trigger re-renders.
* Components that may benefit from optimization.

**Browser Performance tools**

Browser developer tools can help inspect:

* JavaScript execution time.
* Long-running tasks.
* Main-thread activity.
* Memory usage.
* Rendering performance.

**React Profiler API**

React also provides a Profiler component for measuring rendering performance programmatically.

```jsx
import { Profiler } from "react";

function onRender(
  id,
  phase,
  actualDuration,
  baseDuration
) {
  console.log({
    id,
    phase,
    actualDuration,
    baseDuration
  });
}

function App() {
  return (
    <Profiler id="Dashboard" onRender={onRender}>
      <Dashboard />
    </Profiler>
  );
}
```

`actualDuration` measures the rendering time for the current update.

`baseDuration` estimates the rendering time of the entire subtree without optimizations.

Profiling helps determine whether an optimization actually improves performance.

# 🗁 Best Practices

* Use `useMemo` for expensive calculations when necessary.
* Include every reactive dependency used by the calculation.
* Keep memoized calculations pure.
* Avoid mutating arrays or objects inside calculations.
* Use stable references when they provide a measurable benefit.
* Combine `useMemo` with `React.memo` when optimizing child rendering.
* Do not memoize simple calculations unnecessarily.
* Do not use `useMemo` as a replacement for state.
* Do not use it to perform side effects.
* Measure performance before and after optimization.
* Keep correctness independent of the memoized cache.

# 🗁 Practical Exercises

**Product Filtering**

Create a product listing page that:

* Displays a collection of products.
* Filters products by name.
* Filters products by price range.
* Memoizes the filtered result.

**Product Sorting**

Extend the product listing page with:

* Sort by price ascending.
* Sort by price descending.
* Sort alphabetically.
* Preserve the original product array.

**Shopping Cart Statistics**

Build a shopping cart that calculates:

* Total products.
* Total quantity.
* Subtotal.
* Tax.
* Final total.

Use `useMemo` for expensive derived calculations where appropriate.

**Dashboard Analytics**

Create a dashboard that displays:

* Total users.
* Active users.
* Total revenue.
* Average order value.
* Orders grouped by status.

Use memoization for expensive aggregation operations.

**Optimize Child Rendering**

Create a parent component with:

* A counter.
* A memoized child component.
* An object passed as a child prop.

Observe how a new object reference affects rendering. Then use `useMemo` to stabilize the reference and compare the results with React Developer Tools.

# 🗁 Key Takeaways

* `useMemo` caches the result of a calculation.
* It accepts a calculation function and dependency array.
* React compares dependencies using `Object.is`.
* The calculation runs again when dependencies change.
* It is useful for expensive calculations and stable object or array references.
* It can help optimize child components used with `React.memo`.
* It does not replace state management.
* It should not contain side effects.
* It is a performance optimization, not a correctness guarantee.
* Profiling should guide optimization decisions.

**Core principle:** Use `useMemo` when recalculating a value is measurably expensive or when preserving a reference helps avoid unnecessary rendering work.
