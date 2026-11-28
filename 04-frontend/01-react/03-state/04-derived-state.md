# Derived State in React

Derived state refers to values that can be calculated from existing props, state, or other available data.

Instead of storing every value independently, React components can calculate values during rendering.

This approach keeps state minimal, prevents duplicated information, and reduces synchronization problems.

For example, if a component stores a list of products, the number of products can be calculated using the array's `length` property. There is usually no need to maintain a separate state variable for the product count.

# 🗁 What Is Derived State?

Derived state is a value calculated from existing data.

Consider a component that stores a user's first and last names.

```jsx
import { useState } from "react";

function UserProfile() {
  const [firstName, setFirstName] = useState("Muhammad");
  const [lastName, setLastName] = useState("Iqbal");

  const fullName = `${firstName} ${lastName}`;

  return <h2>{fullName}</h2>;
}
```

Here:

* `firstName` is state.
* `lastName` is state.
* `fullName` is derived from both state values.

The component does not need a separate state variable for `fullName`.

Whenever either name changes, React renders the component again and calculates the updated full name.

# 🗁 Source State vs Derived State

Understanding the difference between source state and derived state is important.

**Source state**

Source state represents information that the application needs to remember and manage.

```jsx
const [quantity, setQuantity] = useState(2);
const [unitPrice, setUnitPrice] = useState(100);
```

**Derived state**

Derived values are calculated from existing information.

```jsx
const totalPrice = quantity * unitPrice;
```

The relationship is:

```text
Source State
    |
    |-- quantity
    |
    |-- unitPrice
    |
    v
Derived Value
    |
    v
totalPrice
```

The source values are stored, while the calculated result is derived during rendering.

# 🗁 Why Derived State Matters

Storing unnecessary derived values introduces additional complexity.

Consider:

```jsx
import { useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([
    "Keyboard",
    "Mouse",
    "Monitor",
  ]);

  const [productCount, setProductCount] = useState(3);

  function addProduct(product) {
    setProducts((previousProducts) => [
      ...previousProducts,
      product,
    ]);

    setProductCount((previousCount) => previousCount + 1);
  }

  return (
    <div>
      <p>Products: {productCount}</p>

      <button onClick={() => addProduct("Headphones")}>
        Add Product
      </button>
    </div>
  );
}
```

The component stores the same information twice:

* The product collection.
* The number of products.

If the product array changes but the count does not update correctly, the interface becomes inconsistent.

**Better approach:**

```jsx
import { useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([
    "Keyboard",
    "Mouse",
    "Monitor",
  ]);

  const productCount = products.length;

  function addProduct(product) {
    setProducts((previousProducts) => [
      ...previousProducts,
      product,
    ]);
  }

  return (
    <div>
      <p>Products: {productCount}</p>

      <button onClick={() => addProduct("Headphones")}>
        Add Product
      </button>
    </div>
  );
}
```

Now the count always reflects the current array.

# 🗁 Derived Values During Rendering

React components execute during rendering.

This makes rendering a natural place to calculate values from props and state.

```jsx
function ShoppingCart() {
  const [quantity, setQuantity] = useState(3);
  const [price, setPrice] = useState(50);

  const subtotal = quantity * price;
  const tax = subtotal * 0.1;
  const total = subtotal + tax;

  return (
    <div>
      <p>Quantity: {quantity}</p>
      <p>Price: ${price}</p>
      <p>Subtotal: ${subtotal}</p>
      <p>Tax: ${tax}</p>
      <p>Total: ${total}</p>
    </div>
  );
}
```

These values are recalculated whenever the component renders.

There is no need to store `subtotal`, `tax`, or `total` separately because they depend entirely on existing values.

# 🗁 Derived State from Props

A component can derive values from props as well as local state.

**Example:**

```jsx
function UserCard({ user }) {
  const fullName = `${user.firstName} ${user.lastName}`;

  const isAdult = user.age >= 18;

  return (
    <div>
      <h2>{fullName}</h2>
      <p>{isAdult ? "Adult" : "Minor"}</p>
    </div>
  );
}
```

The component receives user information through props and calculates additional values.

Props should not be copied into local state without a specific reason.

# 🗁 Filtering Derived Data

Filtering is a common example of derived data.

Consider a product collection:

```jsx
import { useState } from "react";

function ProductList() {
  const [products] = useState([
    { id: 1, name: "Keyboard", price: 80 },
    { id: 2, name: "Mouse", price: 30 },
    { id: 3, name: "Monitor", price: 250 },
    { id: 4, name: "Headphones", price: 120 },
  ]);

  const [searchTerm, setSearchTerm] = useState("");

  const filteredProducts = products.filter((product) =>
    product.name
      .toLowerCase()
      .includes(searchTerm.toLowerCase())
  );

  return (
    <div>
      <input
        value={searchTerm}
        onChange={(event) => setSearchTerm(event.target.value)}
        placeholder="Search products"
      />

      {filteredProducts.map((product) => (
        <p key={product.id}>
          {product.name} - ${product.price}
        </p>
      ))}
    </div>
  );
}
```

The source data consists of:

* `products`
* `searchTerm`

The filtered collection is derived from those values.

Whenever the search term changes, React recalculates the filtered collection during rendering.

There is no need for a separate `filteredProducts` state variable.

# 🗁 Sorting Derived Data

Sorting can also be performed during rendering.

However, JavaScript's `sort()` method modifies the original array.

When the array comes from state or props, sort a copy instead.

```jsx
function ProductList({ products }) {
  const sortedProducts = [...products].sort(
    (a, b) => a.price - b.price
  );

  return (
    <ul>
      {sortedProducts.map((product) => (
        <li key={product.id}>
          {product.name} - ${product.price}
        </li>
      ))}
    </ul>
  );
}
```

The original product array remains unchanged.

# 🗁 Combining Filtering and Sorting

Applications often need multiple transformations.

For example, a product catalog might support:

* Searching by name.
* Filtering by category.
* Sorting by price.

```jsx
function ProductCatalog({ products }) {
  const [searchTerm, setSearchTerm] = useState("");
  const [category, setCategory] = useState("all");
  const [sortOrder, setSortOrder] = useState("asc");

  const visibleProducts = products
    .filter((product) => {
      const matchesSearch = product.name
        .toLowerCase()
        .includes(searchTerm.toLowerCase());

      const matchesCategory =
        category === "all" ||
        product.category === category;

      return matchesSearch && matchesCategory;
    })
    .sort((a, b) => {
      return sortOrder === "asc"
        ? a.price - b.price
        : b.price - a.price;
    });

  return (
    <div>
      <input
        value={searchTerm}
        onChange={(event) => setSearchTerm(event.target.value)}
        placeholder="Search products"
      />

      <select
        value={category}
        onChange={(event) => setCategory(event.target.value)}
      >
        <option value="all">All categories</option>
        <option value="electronics">Electronics</option>
        <option value="accessories">Accessories</option>
      </select>

      <select
        value={sortOrder}
        onChange={(event) => setSortOrder(event.target.value)}
      >
        <option value="asc">Price: Low to High</option>
        <option value="desc">Price: High to Low</option>
      </select>

      {visibleProducts.map((product) => (
        <p key={product.id}>
          {product.name} - ${product.price}
        </p>
      ))}
    </div>
  );
}
```

The component stores only the information that users can change directly.

The visible product collection is calculated from the current values.

# 🗁 Derived Boolean Values

Boolean values can also be derived from existing state.

**Example:**

```jsx
const [email, setEmail] = useState("");
const [password, setPassword] = useState("");

const isFormValid =
  email.includes("@") && password.length >= 8;
```

The component can use the result to control a button:

```jsx
<button disabled={!isFormValid}>
  Submit
</button>
```

Other examples include:

```jsx
const isEmpty = products.length === 0;

const hasProducts = products.length > 0;

const isCartEmpty = cartItems.length === 0;

const canCheckout =
  cartItems.length > 0 && isAuthenticated;
```

These values do not need independent state because they can be calculated from existing data.

# 🗁 Derived State and Conditional Rendering

Derived values can simplify conditional rendering.

```jsx
function Account({ user }) {
  const isVerified = user.emailVerified;
  const hasSubscription = user.subscription !== null;

  return (
    <div>
      {isVerified && <p>Email verified</p>}

      {hasSubscription
        ? <p>Premium account</p>
        : <p>Free account</p>}
    </div>
  );
}
```

Calculating meaningful conditions before returning JSX makes components easier to read.

# 🗁 Derived State vs Stored State

Not every calculated-looking value should be derived.

Some values represent independent information that must be remembered even when they could be calculated from other data.

Consider a user editing a form.

The original server-provided user data and the user's current unsaved input are different pieces of information.

```jsx
function ProfileEditor({ initialUser }) {
  const [formData, setFormData] = useState(() => ({
    name: initialUser.name,
    email: initialUser.email,
  }));

  const fullName = formData.name;

  return (
    <form>
      <input
        value={formData.name}
        onChange={(event) =>
          setFormData((previousData) => ({
            ...previousData,
            name: event.target.value,
          }))
        }
      />

      <p>Current name: {fullName}</p>
    </form>
  );
}
```

Here:

* `formData` is stored state because it represents editable user input.
* `fullName` is derived because it is calculated from the current form data.

The key question is whether the value represents independent information that the component needs to remember or can be calculated from existing information.

# 🗁 When Should Derived Values Be Memoized?

Most derived values should simply be calculated during rendering.

However, some calculations can be expensive, especially when processing large collections or performing complex transformations.

React provides `useMemo` to cache the result of a calculation between renders.

```jsx
import { useMemo, useState } from "react";

function ProductList({ products }) {
  const [searchTerm, setSearchTerm] = useState("");

  const filteredProducts = useMemo(() => {
    return products.filter((product) =>
      product.name
        .toLowerCase()
        .includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]);

  return (
    <div>
      <input
        value={searchTerm}
        onChange={(event) => setSearchTerm(event.target.value)}
      />

      {filteredProducts.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}
```

`useMemo` recalculates the value when one of its dependencies changes.

**Important considerations:**

* Do not use memoization for every derived value.
* Start with ordinary calculations.
* Measure performance before optimizing.
* Memoization is a performance optimization, not a replacement for correct state architecture.
* A memoized value should still be treated as derived data.

The dedicated Hooks and Performance sections cover memoization in greater detail.

# 🗁 Derived State vs useEffect

A common mistake is using an effect to synchronize one state variable with another.

**Unnecessary approach:**

```jsx
function ProductList({ products }) {
  const [productCount, setProductCount] = useState(0);

  useEffect(() => {
    setProductCount(products.length);
  }, [products]);

  return <p>Products: {productCount}</p>;
}
```

This introduces an additional state update and rendering cycle.

The count can be calculated directly.

**Better approach:**

```jsx
function ProductList({ products }) {
  const productCount = products.length;

  return <p>Products: {productCount}</p>;
}
```

Use effects for synchronizing with external systems, not for calculating values that can be derived from current props or state.

# 🗁 Common Mistakes

**Storing redundant values**

Avoid maintaining both a collection and a separately synchronized count.

**Duplicating props into state unnecessarily**

Copying props into local state can cause the local value to become outdated when props change.

**Using effects for simple calculations**

Calculate values directly during rendering instead of creating unnecessary synchronization effects.

**Mutating source data during derivation**

Avoid methods such as `sort()` on the original state array. Create a copy first.

**Memoizing every calculation**

Memoization adds complexity and should be used when there is a meaningful performance reason.

**Confusing derived values with editable data**

User input, temporary edits, and independently changing information may need to be stored as state even when they originate from existing data.

# 🗁 Best Practices

* Keep stored state minimal.
* Derive values from props and state whenever practical.
* Calculate simple derived values during rendering.
* Avoid duplicate state.
* Avoid synchronization effects for values that can be calculated directly.
* Keep derived calculations pure.
* Never mutate state or props while deriving values.
* Use `useMemo` only when expensive calculations justify it.
* Separate editable data from values calculated for display.
* Give derived variables meaningful names.

# 🗁 Practical Exercises

**Exercise: Shopping Cart Summary**

Create a shopping cart with products containing:

* Name.
* Price.
* Quantity.

Derive:

* Total number of items.
* Subtotal.
* Tax.
* Final total.

Do not store these calculated values as separate state.

**Exercise: Product Search**

Create a product list with a search field.

Derive the visible products from the original collection and search term.

**Exercise: Product Filtering**

Add category filtering and price sorting.

Combine all transformations without creating separate state for the filtered and sorted collections.

**Exercise: Form Validation**

Create a registration form containing:

* Name.
* Email.
* Password.
* Confirm password.

Derive:

* Whether the email is valid.
* Whether the password meets the required length.
* Whether both passwords match.
* Whether the form can be submitted.

**Exercise: Dashboard Statistics**

Create a dashboard containing an array of orders.

Derive:

* Total order count.
* Completed order count.
* Pending order count.
* Total revenue.
* Average order value.

**Exercise: Identify Redundant State**

Review a component containing:

* `products`
* `productCount`
* `totalPrice`
* `filteredProducts`
* `searchTerm`

Identify which values should be stored and which should be derived.

# 🗁 Key Takeaways

* Derived state is calculated from existing props or state.
* Source state represents information that must be remembered.
* Derived values should generally be calculated during rendering.
* Avoid storing duplicate information.
* Filtering, sorting, counting, and validation are common derived calculations.
* Derived values automatically reflect the latest render inputs.
* Use `useMemo` when expensive calculations justify memoization.
* Avoid effects for calculations that can be performed directly.
* Keep state architecture minimal, consistent, and predictable.
