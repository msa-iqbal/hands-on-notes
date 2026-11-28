# useMemo in React

`useMemo` is a React Hook that caches the result of a calculation between renders. It helps avoid repeating expensive calculations when the inputs to those calculations have not changed.

It is primarily a performance optimization tool. It can also help preserve stable object and array references when those references are passed to memoized child components or used as dependencies in other Hooks.

# 🗁 What Is useMemo?

React components execute again when their state, props, or relevant context changes. During each render, JavaScript expressions inside the component body are evaluated again.

Consider this example:

```jsx
function ProductList({ products, searchTerm }) {
  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <ul>
      {filteredProducts.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Every time `ProductList` renders, the filtering calculation runs again—even if `products` and `searchTerm` have not changed.

For a small list, this is usually inexpensive. For a large dataset or a complex calculation, repeated work may become costly.

`useMemo` allows React to reuse the previous calculation result when its dependencies remain unchanged.

```jsx
import { useMemo } from "react";

function ProductList({ products, searchTerm }) {
  const filteredProducts = useMemo(() => {
    return products.filter((product) =>
      product.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]);

  return (
    <ul>
      {filteredProducts.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Now React can reuse the cached result when both `products` and `searchTerm` remain unchanged.

# 🗁 useMemo Syntax

```jsx
const cachedValue = useMemo(calculateValue, dependencies);
```

The Hook accepts two arguments:

* `calculateValue`: A function that performs the calculation and returns a value.
* `dependencies`: An array containing every reactive value used by the calculation.

The returned value is the result of the calculation, either newly computed or retrieved from the previous render's cache.

Example:

```jsx
import { useMemo } from "react";

function Example({ price, quantity }) {
  const total = useMemo(() => {
    return price * quantity;
  }, [price, quantity]);

  return <p>Total: {total}</p>;
}
```

# 🗁 How useMemo Works

React compares the dependencies from the current render with those from the previous render.

It uses `Object.is` to compare each dependency.

The behavior is:

* If the dependencies have not changed, React reuses the cached value.
* If at least one dependency has changed, React executes the calculation again and caches its new result.
* If the component renders without a dependency array, the calculation runs on every render.

Example:

```jsx
import { useMemo, useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  const [theme, setTheme] = useState("light");

  const squaredValue = useMemo(() => {
    console.log("Calculating square...");

    return count * count;
  }, [count]);

  return (
    <div>
      <p>Count: {count}</p>
      <p>Squared: {squaredValue}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase Count
      </button>

      <button
        onClick={() =>
          setTheme((value) => (value === "light" ? "dark" : "light"))
        }
      >
        Change Theme
      </button>

      <p>Theme: {theme}</p>
    </div>
  );
}
```

When `count` changes, React recalculates the square.

When only `theme` changes, React reuses the previous square.

The component still renders when its state changes. `useMemo` does not prevent rendering; it only allows React to skip a calculation.

# 🗁 Caching Expensive Calculations

One of the most common use cases for `useMemo` is expensive data processing.

For example, filtering and sorting a large product collection:

```jsx
import { useMemo, useState } from "react";

function ProductCatalog({ products }) {
  const [searchTerm, setSearchTerm] = useState("");
  const [sortOrder, setSortOrder] = useState("asc");

  const visibleProducts = useMemo(() => {
    const filtered = products.filter((product) =>
      product.name.toLowerCase().includes(searchTerm.toLowerCase())
    );

    return filtered.sort((a, b) => {
      const comparison = a.name.localeCompare(b.name);

      return sortOrder === "asc" ? comparison : -comparison;
    });
  }, [products, searchTerm, sortOrder]);

  return (
    <section>
      <input
        value={searchTerm}
        onChange={(event) => setSearchTerm(event.target.value)}
        placeholder="Search products"
      />

      <select
        value={sortOrder}
        onChange={(event) => setSortOrder(event.target.value)}
      >
        <option value="asc">Ascending</option>
        <option value="desc">Descending</option>
      </select>

      <ul>
        {visibleProducts.map((product) => (
          <li key={product.id}>
            {product.name} - ${product.price}
          </li>
        ))}
      </ul>
    </section>
  );
}
```

The calculation runs again when:

* The `products` reference changes.
* The search term changes.
* The sorting order changes.

It does not need to run again when unrelated component state changes.

Notice that `filter()` creates a new array before `sort()` mutates it. This avoids mutating the original `products` prop.

# 🗁 Dependency Array

The dependency array determines when React should recalculate a memoized value.

**With an empty dependency array**

```jsx
const result = useMemo(() => {
  return calculateSomething();
}, []);
```

The calculation normally runs during the initial render and its result is reused on subsequent renders.

The calculation must not depend on changing props, state, or other reactive values omitted from the dependency list. An empty array does not make changing values safe to ignore.

**With dependencies**

```jsx
const fullName = useMemo(() => {
  return `${firstName} ${lastName}`;
}, [firstName, lastName]);
```

React recalculates the value whenever either dependency changes.

**Without a dependency array**

```jsx
const result = useMemo(() => {
  return calculateSomething();
});
```

The calculation executes on every render. This provides no caching benefit, so the Hook is generally unnecessary in this form.

# 🗁 useMemo and Object References

JavaScript compares objects and arrays by reference rather than by their contents.

Consider:

```jsx
function SearchResults({ items }) {
  const options = {
    sortBy: "name",
    direction: "asc",
  };

  const results = searchItems(items, options);

  return <Results items={results} />;
}
```

Every render creates a new `options` object.

Even if its properties are identical, its reference is different.

This can cause unnecessary recalculations when the object is used as a dependency:

```jsx
function SearchResults({ items }) {
  const options = {
    sortBy: "name",
    direction: "asc",
  };

  const results = useMemo(() => {
    return searchItems(items, options);
  }, [items, options]);

  return <Results items={results} />;
}
```

This example does not provide the intended caching because `options` is recreated on every render.

A better solution is to create the object inside the memoized calculation:

```jsx
function SearchResults({ items }) {
  const results = useMemo(() => {
    const options = {
      sortBy: "name",
      direction: "asc",
    };

    return searchItems(items, options);
  }, [items]);

  return <Results items={results} />;
}
```

Now the calculation depends only on `items`.

If an object itself must be reused outside the calculation, it can also be memoized:

```jsx
const options = useMemo(() => {
  return {
    sortBy: "name",
    direction: "asc",
  };
}, []);

const results = useMemo(() => {
  return searchItems(items, options);
}, [items, options]);
```

However, prefer the simpler approach when possible.

# 🗁 useMemo with React.memo

`React.memo` allows React to skip rendering a component when its props have not changed according to its comparison behavior.

`useMemo` can help provide stable object or array props to such components.

Without `useMemo`:

```jsx
import { memo, useState } from "react";

const UserProfile = memo(function UserProfile({ user }) {
  console.log("UserProfile rendered");

  return <h2>{user.name}</h2>;
});

function Dashboard() {
  const [count, setCount] = useState(0);

  const user = {
    name: "Alex",
    role: "Developer",
  };

  return (
    <div>
      <UserProfile user={user} />

      <button onClick={() => setCount((value) => value + 1)}>
        Count: {count}
      </button>
    </div>
  );
}
```

Every time `Dashboard` renders, it creates a new `user` object.

`React.memo` sees a changed object reference and renders `UserProfile` again.

With `useMemo`:

```jsx
import { memo, useMemo, useState } from "react";

const UserProfile = memo(function UserProfile({ user }) {
  console.log("UserProfile rendered");

  return <h2>{user.name}</h2>;
});

function Dashboard() {
  const [count, setCount] = useState(0);

  const user = useMemo(() => {
    return {
      name: "Alex",
      role: "Developer",
    };
  }, []);

  return (
    <div>
      <UserProfile user={user} />

      <button onClick={() => setCount((value) => value + 1)}>
        Count: {count}
      </button>
    </div>
  );
}
```

Now the `user` reference remains stable between renders while its dependencies remain unchanged.

This allows `React.memo` to skip unnecessary child renders when the other props are also unchanged.

# 🗁 useMemo vs useCallback vs React.memo

These three APIs support different performance optimization strategies.

| API | Purpose | What it optimizes |
| --- | --- | --- |
| `useMemo` | Caches a calculated value | Repeated calculations and reference stability |
| `useCallback` | Caches a function reference | Function identity |
| `React.memo` | Memoizes a component | Unnecessary component rendering |

Example:

```jsx
const calculatedValue = useMemo(() => {
  return calculateTotal(items);
}, [items]);

const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);

const MemoizedComponent = memo(MyComponent);
```

An important distinction:

```jsx
const value = useMemo(() => calculateValue(), [dependency]);

const callback = useCallback(() => doSomething(), [dependency]);
```

`useMemo` returns the result of a calculation.

`useCallback` returns a cached function reference.

Conceptually, `useCallback` is similar to:

```jsx
const callback = useMemo(() => {
  return () => doSomething();
}, [dependency]);
```

# 🗁 useMemo for Referential Stability

Sometimes the main reason to use `useMemo` is not computational performance. It is to maintain a stable reference.

For example, an object used as a dependency of another Hook:

```jsx
import { useEffect, useMemo } from "react";

function ChatRoom({ roomId }) {
  const options = useMemo(() => {
    return {
      serverUrl: "https://example.com",
      roomId,
    };
  }, [roomId]);

  useEffect(() => {
    const connection = createConnection(options);

    connection.connect();

    return () => connection.disconnect();
  }, [options]);

  return <p>Connected to room: {roomId}</p>;
}
```

The `options` reference remains stable unless `roomId` changes.

However, if the object is only needed inside the Effect, creating it directly inside the Effect is often simpler:

```jsx
import { useEffect } from "react";

function ChatRoom({ roomId }) {
  useEffect(() => {
    const options = {
      serverUrl: "https://example.com",
      roomId,
    };

    const connection = createConnection(options);

    connection.connect();

    return () => connection.disconnect();
  }, [roomId]);

  return <p>Connected to room: {roomId}</p>;
}
```

This avoids introducing an unnecessary memoization layer.

# 🗁 Pure Calculations and Side Effects

The function passed to `useMemo` must be pure.

A pure calculation:

* Produces the same result for the same inputs.
* Does not modify external state.
* Does not perform side effects.
* Does not mutate props or existing state.

Correct:

```jsx
const totalPrice = useMemo(() => {
  return products.reduce((total, product) => {
    return total + product.price;
  }, 0);
}, [products]);
```

Incorrect:

```jsx
const totalPrice = useMemo(() => {
  localStorage.setItem("total", "100");

  return products.reduce((total, product) => {
    return total + product.price;
  }, 0);
}, [products]);
```

The second example performs a side effect inside the calculation.

Side effects belong in event handlers or `useEffect`, depending on what triggers them.

```jsx
useEffect(() => {
  localStorage.setItem("total", String(totalPrice));
}, [totalPrice]);
```

Do not use `useMemo` to perform API requests, update state, manipulate the DOM, or subscribe to external systems.

# 🗁 Strict Mode and Development Behavior

When React Strict Mode is enabled, React may call the `useMemo` calculation function twice during development to help detect accidental impurities.

For example:

```jsx
const result = useMemo(() => {
  console.log("Calculating...");

  return expensiveCalculation(data);
}, [data]);
```

You may see the calculation log more than once during development.

This does not mean the production calculation necessarily runs twice.

Your calculation should remain pure and safe to execute more than once.

# 🗁 useMemo Is Not State

A memoized value is not a replacement for React state.

Use state when a value represents information that changes over time and should trigger rendering.

Use `useMemo` when a value can be derived from existing inputs and recalculating it would be unnecessarily expensive.

Incorrect approach:

```jsx
const [total, setTotal] = useState(0);

useEffect(() => {
  setTotal(price * quantity);
}, [price, quantity]);
```

This creates redundant state and requires an additional update.

Better:

```jsx
const total = useMemo(() => {
  return price * quantity;
}, [price, quantity]);
```

For a trivial calculation, even `useMemo` is unnecessary:

```jsx
const total = price * quantity;
```

Derived values should generally be calculated directly unless memoization provides a measurable benefit.

# 🗁 Common Mistakes

**Using useMemo for every calculation**

```jsx
const fullName = useMemo(() => {
  return firstName + " " + lastName;
}, [firstName, lastName]);
```

String concatenation is inexpensive. Direct calculation is simpler:

```jsx
const fullName = firstName + " " + lastName;
```

**Missing dependencies**

```jsx
const total = useMemo(() => {
  return price * quantity;
}, [price]);
```

The calculation also depends on `quantity`. Omitting it can produce a stale result.

Correct:

```jsx
const total = useMemo(() => {
  return price * quantity;
}, [price, quantity]);
```

**Mutating existing data**

```jsx
const sortedProducts = useMemo(() => {
  return products.sort((a, b) => a.price - b.price);
}, [products]);
```

`sort()` mutates the original array. This can unexpectedly modify props or state.

Correct:

```jsx
const sortedProducts = useMemo(() => {
  return [...products].sort((a, b) => a.price - b.price);
}, [products]);
```

**Expecting useMemo to prevent component rendering**

`useMemo` caches a calculation, not the component itself. The component may still render when its state or props change.

**Using useMemo as permanent storage**

React treats memoization as a performance optimization, not a semantic guarantee. React may discard a cached value in certain situations, so application correctness must not depend on the cache surviving forever.

**Using an empty dependency array for changing values**

```jsx
const result = useMemo(() => {
  return calculateValue(count);
}, []);
```

This calculation captures the initial `count` and can return an outdated result.

Correct:

```jsx
const result = useMemo(() => {
  return calculateValue(count);
}, [count]);
```

# 🗁 Dependency Management and Exhaustive Deps

Every reactive value referenced inside the calculation should be included in the dependency array.

Reactive values generally include:

* Props.
* State variables.
* Variables and functions declared inside the component.
* Other values that can change between renders.

React's `exhaustive-deps` lint rule helps detect missing dependencies.

Avoid suppressing this rule just to make memoization appear stable.

If a dependency changes on every render, investigate why it is unstable. Sometimes moving an object or function inside the calculation is a better solution than adding more memoization.

# 🗁 React Compiler and Automatic Memoization

React Compiler can automatically optimize component code in supported configurations.

It can reduce the need to manually add `useMemo`, `useCallback`, and `React.memo` for many common optimization cases.

However, automatic memoization depends on the project's React Compiler setup and supported code patterns. It should not be assumed to exist in every React project.

Understanding manual memoization remains useful for maintaining existing applications, diagnosing performance problems, and understanding React's rendering behavior.

# 🗁 When Should You Use useMemo?

Use `useMemo` when:

* A calculation is measurably expensive.
* A large dataset requires filtering, sorting, or aggregation.
* An object or array must maintain a stable reference for an optimization.
* A memoized child component receives a calculated object or array.
* A value is used as a dependency of another Hook and unnecessary recalculation causes a performance problem.

Avoid it when:

* The calculation is inexpensive.
* The value is only used once in a simple expression.
* It introduces unnecessary complexity.
* The value should actually be managed as state.
* You are using it to hide incorrect dependency relationships.

The best approach is to measure performance first, identify the expensive operation, and then apply memoization where it provides a real benefit.

# 🗁 Practical Example: Dashboard Statistics

Consider a dashboard that displays statistics from a collection of transactions.

```jsx
import { useMemo, useState } from "react";

function TransactionDashboard({ transactions }) {
  const [category, setCategory] = useState("all");

  const statistics = useMemo(() => {
    const filteredTransactions =
      category === "all"
        ? transactions
        : transactions.filter(
            (transaction) => transaction.category === category
          );

    const totalAmount = filteredTransactions.reduce(
      (total, transaction) => total + transaction.amount,
      0
    );

    const transactionCount = filteredTransactions.length;

    const averageAmount =
      transactionCount > 0 ? totalAmount / transactionCount : 0;

    return {
      totalAmount,
      transactionCount,
      averageAmount,
    };
  }, [transactions, category]);

  return (
    <section>
      <h2>Transaction Dashboard</h2>

      <select
        value={category}
        onChange={(event) => setCategory(event.target.value)}
      >
        <option value="all">All Categories</option>
        <option value="food">Food</option>
        <option value="transport">Transport</option>
        <option value="shopping">Shopping</option>
      </select>

      <div>
        <p>Total: ${statistics.totalAmount.toFixed(2)}</p>
        <p>Transactions: {statistics.transactionCount}</p>
        <p>Average: ${statistics.averageAmount.toFixed(2)}</p>
      </div>
    </section>
  );
}

export default TransactionDashboard;
```

The statistics are recalculated when:

* The transaction collection changes.
* The selected category changes.

Unrelated state changes do not require recalculating the statistics.

# 🗁 Best Practices

* Use `useMemo` for calculations that are expensive enough to justify caching.
* Measure performance before introducing memoization.
* Always provide a complete dependency array.
* Keep calculation functions pure.
* Avoid mutating props, state, or existing arrays and objects.
* Prefer direct calculations for inexpensive expressions.
* Use `useMemo` to stabilize references only when reference stability matters.
* Do not use memoization as a replacement for state.
* Keep dependency relationships simple and understandable.
* Follow React's `exhaustive-deps` lint recommendations.
* Remember that memoization is an optimization, not a correctness guarantee.
* Consider React Compiler when it is available and configured in the project.

# 🗁 Practical Exercises

**Exercise: Expensive Filtering**

Create a product list containing at least 1,000 products.

* Add a search input.
* Filter products by name.
* Use `useMemo` to cache the filtered result.
* Add an unrelated counter state.
* Verify that changing the counter does not require recalculating the filtered result.

**Exercise: Sorting and Filtering**

Create a list of employees.

* Filter employees by department.
* Sort employees by salary.
* Add ascending and descending sorting options.
* Use `useMemo` with the correct dependencies.
* Avoid mutating the original employee array.

**Exercise: Dashboard Statistics**

Create a sales dashboard.

* Calculate total revenue.
* Calculate average order value.
* Calculate the number of orders.
* Filter orders by status.
* Cache the calculated statistics using `useMemo`.

**Exercise: Memoized Child Component**

Create a parent component and a child component wrapped in `React.memo`.

* Pass an object from the parent to the child.
* Observe what happens when the parent updates unrelated state.
* Use `useMemo` to stabilize the object reference.
* Compare the child rendering behavior.

# 🗁 Key Takeaways

* `useMemo` caches the result of a calculation between renders.
* Its syntax is `useMemo(calculateValue, dependencies)`.
* React compares dependencies using `Object.is`.
* The calculation runs again when a dependency changes.
* It can optimize expensive filtering, sorting, and aggregation.
* It can preserve stable object and array references.
* It does not prevent the component itself from rendering.
* It must contain pure calculations, not side effects.
* It is not a replacement for state or permanent storage.
* It should be introduced when it provides a meaningful performance benefit.
* React Compiler may automate many memoization optimizations in supported projects.

`useMemo` is a performance optimization that helps React applications avoid unnecessary calculations. The goal is not to memoize everything, but to identify expensive work and cache its result when the inputs remain unchanged.
