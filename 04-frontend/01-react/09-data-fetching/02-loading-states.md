# Loading States in React

Loading states are visual feedback mechanisms that communicate to users that an application is currently retrieving data, processing an operation, or waiting for an external response.

In React applications, data fetching is asynchronous. A request may take a few milliseconds or several seconds depending on network conditions, server performance, and response size.

Without loading feedback, users may see an empty page and assume that the application is broken.

Loading states make asynchronous operations understandable and improve the overall user experience.

# 🗁 Understanding Loading States

Consider a component that retrieves products from an API.

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    async function fetchProducts() {
      const response = await fetch(
        "https://fakestoreapi.com/products"
      );

      const data = await response.json();

      setProducts(data);
    }

    fetchProducts();
  }, []);

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

Initially, `products` is an empty array.

While the request is running, the component displays an empty list. When the request finishes, the products appear.

The user receives no indication that anything is happening.

A loading state solves this problem by explicitly representing the request lifecycle.

# 🗁 The Data-Fetching Lifecycle

A typical data-fetching operation has several states:

```text
        Request Starts
              |
              v
          Loading
          /     \
         /       \
        v         v
     Success    Error
        |         |
        v         v
   Display Data  Show Error
```

The three fundamental states are:

* **Loading:** The request is in progress.
* **Success:** The request completed successfully and data is available.
* **Error:** The request failed.

Applications may also need additional states, such as idle, refreshing, submitting, or empty.

# 🗁 Managing Loading State with useState

React's `useState` Hook can track whether a request is running.

Example:

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchProducts() {
      try {
        const response = await fetch(
          "https://fakestoreapi.com/products"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch products");
        }

        const data = await response.json();

        setProducts(data);
      } catch (error) {
        console.error(error);
      } finally {
        setLoading(false);
      }
    }

    fetchProducts();
  }, []);

  if (loading) {
    return <p>Loading products...</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

Important details:

* `loading` initially starts as `true`.
* The request begins inside the Effect.
* Successful data is stored using `setProducts()`.
* The `finally` block executes whether the request succeeds or fails.
* `setLoading(false)` indicates that the request has finished.

This is a basic loading-state implementation.

# 🗁 Using Separate Loading, Error, and Data States

A production application should distinguish between loading, successful results, and failures.

Example:

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchProducts() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          "https://fakestoreapi.com/products"
        );

        if (!response.ok) {
          throw new Error(
            `Request failed: ${response.status}`
          );
        }

        const data = await response.json();

        setProducts(data);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    }

    fetchProducts();
  }, []);

  if (loading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>Error: {error}</p>;
  }

  if (products.length === 0) {
    return <p>No products found.</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

This implementation handles several possible outcomes:

| State | UI |
| --- | --- |
| Loading | Loading products... |
| Error | Error message |
| Empty | No products found |
| Success | Product list |

Keeping these states separate makes the interface easier to understand and maintain.

# 🗁 Conditional Rendering for Loading States

React supports several ways to render loading feedback.

**Early return**

```jsx
if (loading) {
  return <p>Loading...</p>;
}
```

This is useful when the entire component should display a loading screen.

**Ternary operator**

```jsx
return (
  <div>
    {loading ? (
      <p>Loading...</p>
    ) : (
      <ProductList products={products} />
    )}
  </div>
);
```

**Logical AND**

```jsx
return (
  <div>
    {loading && <p>Loading...</p>}

    {!loading && (
      <ProductList products={products} />
    )}
  </div>
);
```

Choose the approach that makes the component's rendering logic easiest to understand.

# 🗁 Creating a Reusable Loading Component

If multiple pages need loading feedback, create a reusable component.

```jsx
function Loading() {
  return (
    <div className="loading">
      <p>Loading...</p>
    </div>
  );
}

export default Loading;
```

Use it wherever necessary:

```jsx
import Loading from "./Loading";

function ProductPage({ loading, products }) {
  if (loading) {
    return <Loading />;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

A reusable loading component provides consistent feedback across the application.

# 🗁 Loading Spinners

A spinner is a visual indicator that an operation is in progress.

Example:

```jsx
function Spinner() {
  return (
    <div className="spinner" role="status">
      <span className="visually-hidden">
        Loading...
      </span>
    </div>
  );
}
```

CSS:

```css
.spinner {
  width: 36px;
  height: 36px;

  border: 4px solid #ddd;
  border-top-color: #2563eb;

  border-radius: 50%;

  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

Usage:

```jsx
function ProductPage({ loading }) {
  return (
    <section>
      {loading ? <Spinner /> : <p>Products loaded.</p>}
    </section>
  );
}
```

A spinner is useful for short operations where the interface can remain simple.

For longer operations, additional context may be helpful.

# 🗁 Skeleton Loading

Skeleton loading displays placeholder shapes that resemble the structure of the content being loaded.

Instead of showing a blank area or spinner, the application displays temporary representations of the expected UI.

Example:

```jsx
function ProductSkeleton() {
  return (
    <div className="product-skeleton">
      <div className="skeleton-image" />
      <div className="skeleton-title" />
      <div className="skeleton-description" />
      <div className="skeleton-price" />
    </div>
  );
}
```

CSS:

```css
.product-skeleton {
  width: 260px;
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.skeleton-image,
.skeleton-title,
.skeleton-description,
.skeleton-price {
  background: #e5e7eb;
  border-radius: 6px;
  animation: pulse 1.5s ease-in-out infinite;
}

.skeleton-image {
  height: 160px;
  margin-bottom: 16px;
}

.skeleton-title {
  width: 70%;
  height: 20px;
  margin-bottom: 12px;
}

.skeleton-description {
  width: 100%;
  height: 14px;
  margin-bottom: 8px;
}

.skeleton-price {
  width: 35%;
  height: 18px;
}

@keyframes pulse {
  50% {
    opacity: 0.5;
  }
}
```

Usage:

```jsx
function ProductPage({ loading, products }) {
  if (loading) {
    return <ProductSkeleton />;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

Skeletons are particularly useful for:

* Product cards.
* User profile pages.
* Dashboard widgets.
* Article lists.
* Content-heavy layouts.

They help preserve the expected page structure while data is being retrieved.

# 🗁 Loading Multiple Components Independently

A dashboard often contains several independent data sources.

For example:

* User information.
* Sales statistics.
* Recent orders.
* Notifications.

If every component shares one global loading state, the entire dashboard may remain blocked until all requests finish.

A better approach is to manage loading independently for each section.

```jsx
function Dashboard() {
  return (
    <main>
      <UserProfile />
      <SalesStatistics />
      <RecentOrders />
      <Notifications />
    </main>
  );
}
```

Each component can retrieve its own data and display its own loading state.

Benefits include:

* Independent loading feedback.
* Faster display of available information.
* Better component isolation.
* Improved user experience.
* Easier error handling.

This is an important architectural pattern for large applications.

# 🗁 Refreshing State vs Initial Loading

Initial loading and background refreshing are different situations.

**Initial loading**

The application does not yet have data to display.

```jsx
if (loading && products.length === 0) {
  return <p>Loading products...</p>;
}
```

**Background refreshing**

The application already has data but is requesting an updated version.

In this situation, keeping the existing content visible is usually better than replacing the entire page with a loading screen.

```jsx
function ProductList({ products, refreshing }) {
  return (
    <section>
      {refreshing && <p>Refreshing products...</p>}

      <ul>
        {products.map((product) => (
          <li key={product.id}>{product.title}</li>
        ))}
      </ul>
    </section>
  );
}
```

This distinction becomes particularly important when building dashboards, search interfaces, and applications with frequently changing data.

# 🗁 Loading State for Button Actions

Loading states are also important for operations triggered by user interactions.

For example, submitting a form should provide feedback while the request is processing.

```jsx
import { useState } from "react";

function SubmitButton() {
  const [loading, setLoading] = useState(false);

  async function handleSubmit() {
    try {
      setLoading(true);

      const response = await fetch(
        "https://api.example.com/submit",
        {
          method: "POST",
        }
      );

      if (!response.ok) {
        throw new Error("Submission failed");
      }

      console.log("Submitted successfully");
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  }

  return (
    <button
      onClick={handleSubmit}
      disabled={loading}
    >
      {loading ? "Submitting..." : "Submit"}
    </button>
  );
}
```

Disabling the button while the operation is running helps prevent accidental repeated submissions.

For important operations, the backend should also implement appropriate protections against duplicate requests.

# 🗁 Preventing Duplicate Requests

A loading state can be used to prevent multiple requests from being started through repeated clicks.

```jsx
import { useState } from "react";

function DownloadButton() {
  const [loading, setLoading] = useState(false);

  async function handleDownload() {
    if (loading) {
      return;
    }

    try {
      setLoading(true);

      const response = await fetch(
        "https://api.example.com/report"
      );

      if (!response.ok) {
        throw new Error("Download failed");
      }

      const file = await response.blob();

      console.log("File received:", file);
    } catch (error) {
      console.error(error);
    } finally {
      setLoading(false);
    }
  }

  return (
    <button
      onClick={handleDownload}
      disabled={loading}
    >
      {loading ? "Downloading..." : "Download Report"}
    </button>
  );
}
```

The disabled button provides a useful UI-level safeguard.

For operations that must never execute twice, such as payments or order creation, also enforce idempotency or duplicate-request protection on the backend.

# 🗁 Accessible Loading Indicators

Loading feedback should also be understandable to users who rely on assistive technologies.

Use appropriate accessibility attributes.

```jsx
function LoadingContent() {
  return (
    <section
      aria-busy="true"
      aria-live="polite"
    >
      <p role="status">
        Loading content...
      </p>
    </section>
  );
}
```

Important attributes:

| Attribute | Purpose |
| --- | --- |
| `role="status"` | Identifies a status message |
| `aria-live="polite"` | Announces updates without unnecessarily interrupting the user |
| `aria-busy="true"` | Indicates that a region is being updated |
| `aria-label` | Provides an accessible name when needed |

When loading finishes, update the busy state to `false`.

Do not rely exclusively on animation or color to communicate loading information.

# 🗁 Loading States with TanStack Query

For larger applications, manually managing loading, error, and data states in every component becomes repetitive.

TanStack Query provides built-in server-state management.

Install it:

```bash
npm install @tanstack/react-query
```

Create a Query Client:

```jsx
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Dashboard />
    </QueryClientProvider>
  );
}
```

Fetch data using `useQuery`:

```jsx
import { useQuery } from "@tanstack/react-query";

async function fetchProducts() {
  const response = await fetch(
    "https://fakestoreapi.com/products"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}

function ProductList() {
  const {
    data: products,
    isPending,
    isError,
    error,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

TanStack Query manages important server-state concerns, including:

* Loading status.
* Error status.
* Cached data.
* Request deduplication.
* Background refetching.
* Cache invalidation.

Its status properties distinguish between an initial pending request and other fetching situations.

For example, `isFetching` indicates that a request is currently running, including background refetches.

# 🗁 React Suspense and Loading UI

React Suspense provides a declarative way to display fallback UI while supported child components are waiting for something.

Example:

```jsx
import { Suspense, lazy } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

Here, `Suspense` displays the fallback while the lazy-loaded component's JavaScript module is loading.

Important distinction:

* `React.lazy()` supports code-splitting with Suspense.
* Suspense can also work with supported data-fetching integrations and frameworks.
* Wrapping an ordinary `fetch()` call inside a component does not automatically make it Suspense-compatible.

Suspense is especially useful for controlling loading boundaries in larger applications.

# 🗁 Common Loading State Mistakes

**Displaying an empty screen**

Users may assume the application is broken when there is no visible feedback.

**Using one loading state for the entire application**

Independent sections may unnecessarily wait for unrelated requests.

**Hiding existing content during background refreshes**

Replacing useful content with a full-page spinner can make the interface feel unstable.

**Forgetting to reset loading state**

If loading is not updated in every request outcome, the interface may remain stuck.

Using `finally` is a useful way to ensure cleanup.

**Ignoring duplicate submissions**

Users may accidentally submit the same operation multiple times.

**Ignoring accessibility**

Visual loading indicators should also communicate their state to assistive technologies.

**Treating every request as initial loading**

Initial loading, background refreshing, and user-triggered mutations often require different UI behavior.

# 🗁 Best Practices

* Always provide feedback for operations that take noticeable time.
* Separate loading, error, empty, and success states.
* Use reusable loading components.
* Prefer skeletons for structured content.
* Use spinners for simple short-running operations.
* Keep existing data visible during background refreshing when appropriate.
* Manage loading independently for independent dashboard sections.
* Disable buttons during operations that should not be repeated.
* Use `finally` to reset loading state.
* Add accessible status messages.
* Consider TanStack Query or SWR for more complex server-state requirements.
* Use Suspense for supported asynchronous boundaries.
* Avoid unnecessary global loading states.

# 🗁 Practical Exercises

**Exercise: Product Loading Screen**

Build a product listing page using an API.

Implement:

* Initial loading indicator.
* Product list.
* Empty state.
* Error message.

**Exercise: Skeleton Cards**

Create a reusable product skeleton.

Display several skeleton cards while products are being retrieved.

Replace them with actual product cards when the request succeeds.

**Exercise: Dashboard Loading**

Build a dashboard containing:

* User profile.
* Sales statistics.
* Recent orders.
* Notifications.

Give each section an independent loading state.

**Exercise: Background Refresh**

Create a product page with a refresh button.

Keep existing products visible while the application retrieves updated information.

**Exercise: Form Submission**

Create a registration form.

Implement:

* Loading button text.
* Disabled submission button.
* Success feedback.
* Error feedback.
* Loading reset after completion.

**Exercise: TanStack Query**

Rebuild your product listing using TanStack Query.

Compare its loading-state management with the native `useState` and `useEffect` implementation.

# 🗁 Key Takeaways

* Loading states communicate the progress of asynchronous operations.
* The basic request lifecycle includes loading, success, and error states.
* React's `useState` can manage loading information.
* Conditional rendering controls which loading UI appears.
* Spinners and skeletons provide different types of feedback.
* Independent loading states improve dashboard responsiveness.
* Initial loading and background refreshing should be treated differently.
* Button loading states help prevent repeated user actions.
* Accessibility attributes make loading information available to assistive technologies.
* TanStack Query simplifies server-state loading management.
* Suspense provides declarative fallback UI for supported asynchronous operations.

A well-designed loading experience makes asynchronous React applications feel more responsive, predictable, and reliable.
