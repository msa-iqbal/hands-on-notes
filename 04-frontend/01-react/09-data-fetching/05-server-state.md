# Server State in React

Server state is data that originates from an external system, usually a backend API or database, and is retrieved by a frontend application.

Examples include:

* User profiles.
* Product catalogs.
* Orders and transactions.
* Notifications.
* Comments and posts.
* Dashboard statistics.
* Inventory information.
* Application settings stored on a backend.

In React applications, managing server state requires more than simply storing values with `useState`.

Server state has its own lifecycle, including fetching, caching, synchronization, loading, error handling, and updates.

Understanding server state helps developers build scalable React applications that communicate reliably with backend systems.

# 🗁 Understanding Server State

Consider an e-commerce application.

The backend stores products in a database:

```text
Database
   |
   v
Backend API
   |
   v
React Application
   |
   v
Product Interface
```

The React application retrieves product information through an API.

```javascript
const response = await fetch("/api/products");

const products = await response.json();
```

The retrieved products are server state because their authoritative source is the backend.

React can display and temporarily cache this information, but the backend remains responsible for maintaining the actual data.

# 🗁 Client State vs Server State

Client state and server state represent different categories of application data.

**Client state**

Client state is owned and managed by the frontend application.

Examples:

* Whether a modal is open.
* Selected navigation item.
* Current theme.
* Expanded sidebar.
* Temporary form input.
* Active tab.

**Server state**

Server state originates from an external data source.

Examples:

* Authenticated user profile.
* Product information.
* Orders.
* Messages.
* Inventory records.

| Characteristic | Client State | Server State |
| --- | --- | --- |
| Ownership | Frontend | Backend or external system |
| Source | User interactions and application logic | API or remote data source |
| Persistence | Depends on application storage | Usually persisted remotely |
| Loading | Usually immediate | May require network requests |
| Synchronization | Local application responsibility | Requires coordination with server |
| Caching | Optional | Often important |
| Examples | Modal state, theme | Products, users, orders |

A common architectural mistake is treating server state and client state as if they have identical responsibilities.

They should be managed according to their different lifecycles.

# 🗁 Why Server State Is Different

Server state introduces challenges that ordinary React state does not automatically solve.

**Asynchronous retrieval**

Data may take time to arrive from an API.

**Network failures**

Requests can fail because of connectivity problems, server errors, or authorization failures.

**Data freshness**

Information may change on the backend while the application is open.

**Shared access**

Multiple components may need the same remote information.

**Caching**

Repeated requests should often reuse previously retrieved data.

**Synchronization**

Mutations performed by one component may affect data displayed elsewhere.

**Concurrency**

Multiple requests can execute simultaneously and finish in an unexpected order.

These concerns make server-state management a separate architectural responsibility.

# 🗁 Managing Server State with useState and useEffect

React provides built-in hooks that can implement basic server-state fetching.

Example:

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let ignore = false;

    async function fetchProducts() {
      try {
        const response = await fetch("/api/products");

        if (!response.ok) {
          throw new Error("Unable to fetch products");
        }

        const data = await response.json();

        if (!ignore) {
          setProducts(data);
        }
      } catch (err) {
        if (!ignore) {
          setError(err.message);
        }
      } finally {
        if (!ignore) {
          setLoading(false);
        }
      }
    }

    fetchProducts();

    return () => {
      ignore = true;
    };
  }, []);

  if (loading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

This implementation handles:

* API requests.
* Loading state.
* Error state.
* Successful responses.
* Component cleanup.

However, it does not provide a complete server-state management solution.

For example, it does not automatically provide:

* Shared caching.
* Request deduplication across components.
* Background revalidation.
* Cache invalidation.
* Mutation synchronization.
* Persistent cache management.
* Automatic refetching policies.

For a small application, manual fetching may be sufficient. As the application grows, managing these responsibilities manually becomes increasingly complicated.

# 🗁 Server-State Management Libraries

Server-state libraries provide dedicated abstractions for retrieving and maintaining remote data.

Popular options include:

* TanStack Query.
* SWR.
* RTK Query.
* Apollo Client.
* Relay.

Each library has a different design and ecosystem.

| Library | Main Purpose |
| --- | --- |
| TanStack Query | General-purpose asynchronous server-state management |
| SWR | Data fetching with caching and revalidation |
| RTK Query | API fetching and caching within Redux Toolkit |
| Apollo Client | GraphQL data fetching and normalized caching |
| Relay | GraphQL data management with a strongly structured approach |

For REST APIs and general React applications, TanStack Query is a widely used option.

# 🗁 TanStack Query Architecture

TanStack Query separates remote data management from individual React components.

Its main concepts include:

**QueryClient**

The central object responsible for managing query and mutation caches.

**QueryClientProvider**

Makes the QueryClient available throughout the React component tree.

**useQuery**

Retrieves and observes server data.

**useMutation**

Performs operations that modify server data.

**Query Key**

Uniquely identifies a query and its cached data.

**Query Function**

Defines how the application retrieves remote data.

The overall structure looks like this:

```text
React Application
       |
       v
QueryClientProvider
       |
       v
   QueryClient
       |
       +----------------+
       |                |
       v                v
   Query Cache     Mutation Cache
       |                |
       v                v
    useQuery        useMutation
       |                |
       v                v
    Fetch Data      Update Server
       |                |
       v                v
    Backend API <------+
```

# 🗁 Installing TanStack Query

Install the package:

```bash
npm install @tanstack/react-query
```

For development, install its DevTools:

```bash
npm install @tanstack/react-query-devtools
```

# 🗁 Configuring QueryClientProvider

Create a QueryClient instance and provide it to the application.

```jsx
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,
      retry: 1,
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MainApplication />
    </QueryClientProvider>
  );
}

export default App;
```

The QueryClient manages server-state queries and mutations.

The configuration establishes default behavior for queries.

Here:

* `staleTime` defines how long data is considered fresh.
* `retry` defines the number of automatic retries for failed queries.

The QueryClient should generally be created once and reused rather than recreated during every component render.

# 🗁 Fetching Server Data with useQuery

The `useQuery` hook retrieves server data and manages its lifecycle.

Example API function:

```javascript
export async function fetchProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
}
```

React component:

```jsx
import { useQuery } from "@tanstack/react-query";
import { fetchProducts } from "./api/products";

function ProductList() {
  const {
    data,
    error,
    isPending,
    isFetching,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>{error.message}</p>;
  }

  return (
    <section>
      {isFetching && <p>Refreshing...</p>}

      {data.map((product) => (
        <article key={product.id}>
          <h3>{product.name}</h3>
          <p>{product.price}</p>
        </article>
      ))}
    </section>
  );
}
```

TanStack Query manages:

* Request execution.
* Query caching.
* Loading and error status.
* Data availability.
* Background refetching.
* Query lifecycle.

The component focuses primarily on presenting the data.

# 🗁 Query Keys

Query keys identify individual queries in the cache.

Examples:

```javascript
["products"]

["product", 10]

["users", userId]

["orders", {
  page: 1,
  status: "pending",
}]
```

Query keys should include every parameter that affects the returned data.

Example:

```jsx
function ProductDetails({ productId }) {
  const { data } = useQuery({
    queryKey: ["products", productId],

    queryFn: () => fetchProduct(productId),
  });

  return <h1>{data?.name}</h1>;
}
```

When `productId` changes, the query key changes.

TanStack Query can maintain separate cache entries for different products.

# 🗁 Managing Query Status

TanStack Query exposes several useful status properties.

| Property | Purpose |
| --- | --- |
| `isPending` | Query does not currently have successful data |
| `isLoading` | Query is pending and its initial fetch is running |
| `isFetching` | A query function is currently executing |
| `isError` | Query is in an error state |
| `isSuccess` | Query has successfully retrieved data |
| `isRefetching` | A refetch is running after the initial fetch |
| `isStale` | Cached data is considered stale |

These properties help build more precise user interfaces.

Example:

```jsx
function ProductList() {
  const {
    data,
    isPending,
    isError,
    isFetching,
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
    <section>
      {isFetching && <small>Updating data...</small>}

      {data.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </section>
  );
}
```

A useful distinction is that `isPending` describes the query status, while `isFetching` describes whether a request is currently running.

A query can have existing data and still be fetching updated information.

# 🗁 Query Dependencies

Sometimes one query depends on information retrieved by another query.

For example, an application may first retrieve a user and then retrieve that user's orders.

TanStack Query supports dependent queries through the `enabled` option.

```jsx
function UserOrders({ userId }) {
  const userQuery = useQuery({
    queryKey: ["user", userId],

    queryFn: () => fetchUser(userId),

    enabled: Boolean(userId),
  });

  const ordersQuery = useQuery({
    queryKey: ["orders", userQuery.data?.id],

    queryFn: () => fetchOrders(userQuery.data.id),

    enabled: Boolean(userQuery.data?.id),
  });

  if (userQuery.isPending || ordersQuery.isPending) {
    return <p>Loading user orders...</p>;
  }

  if (userQuery.isError || ordersQuery.isError) {
    return <p>Unable to load user orders.</p>;
  }

  return (
    <ul>
      {ordersQuery.data.map((order) => (
        <li key={order.id}>
          Order #{order.id}
        </li>
      ))}
    </ul>
  );
}
```

The orders query remains disabled until the user information is available.

This prevents unnecessary requests with incomplete parameters.

# 🗁 Updating Server State with useMutation

Queries retrieve server data.

Mutations create, update, or delete server data.

Common mutation operations include:

* POST.
* PUT.
* PATCH.
* DELETE.

Example API function:

```javascript
export async function createProduct(product) {
  const response = await fetch("/api/products", {
    method: "POST",

    headers: {
      "Content-Type": "application/json",
    },

    body: JSON.stringify(product),
  });

  if (!response.ok) {
    throw new Error("Unable to create product");
  }

  return response.json();
}
```

Use `useMutation`:

```jsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

function CreateProduct() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: createProduct,

    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ["products"],
      });
    },
  });

  function handleCreate() {
    mutation.mutate({
      name: "Keyboard",
      price: 80,
    });
  }

  return (
    <div>
      <button
        onClick={handleCreate}
        disabled={mutation.isPending}
      >
        Create Product
      </button>

      {mutation.isPending && <p>Creating...</p>}

      {mutation.isSuccess && <p>Product created.</p>}

      {mutation.isError && (
        <p>{mutation.error.message}</p>
      )}
    </div>
  );
}
```

After successfully creating a product, the application invalidates the product query.

TanStack Query can then retrieve updated product information.

# 🗁 Cache Invalidation and Synchronization

When a mutation changes server data, cached queries may become outdated.

Consider these queries:

```javascript
["products"]

["products", 10]

["products", {
  category: "electronics",
}]
```

A product update might affect all three cached representations.

Invalidate the relevant query hierarchy:

```javascript
queryClient.invalidateQueries({
  queryKey: ["products"],
});
```

This invalidates queries matching the specified key prefix.

You can also invalidate a specific query:

```javascript
queryClient.invalidateQueries({
  queryKey: ["products", 10],
  exact: true,
});
```

Good invalidation strategies are important for maintaining consistent interfaces.

# 🗁 Optimistic Updates

An optimistic update changes the interface before the server confirms that the operation succeeded.

For example, when a user likes a post, the interface can immediately increase the like count.

The application assumes the operation will succeed and later reconciles the result with the server.

A typical TanStack Query optimistic-update workflow includes:

* Cancel conflicting outgoing queries.
* Save the previous cached value.
* Update the cache immediately.
* Restore the previous value if the mutation fails.
* Invalidate or reconcile the affected query after completion.

Example:

```jsx
const mutation = useMutation({
  mutationFn: updateProduct,

  onMutate: async (updatedProduct) => {
    await queryClient.cancelQueries({
      queryKey: ["products"],
    });

    const previousProducts = queryClient.getQueryData([
      "products",
    ]);

    queryClient.setQueryData(
      ["products"],
      (oldProducts) =>
        oldProducts?.map((product) =>
          product.id === updatedProduct.id
            ? { ...product, ...updatedProduct }
            : product
        )
    );

    return { previousProducts };
  },

  onError: (_error, _updatedProduct, context) => {
    queryClient.setQueryData(
      ["products"],
      context.previousProducts
    );
  },

  onSettled: () => {
    queryClient.invalidateQueries({
      queryKey: ["products"],
    });
  },
});
```

Optimistic updates improve perceived responsiveness but require careful rollback and reconciliation logic.

They are most appropriate when the expected result is predictable and temporary inconsistency is acceptable.

# 🗁 Server State and Authentication

Authenticated applications need special attention when caching user-specific information.

For example:

```javascript
["user", userId]

["orders", userId]

["notifications", userId]
```

Including the user ID in relevant query keys helps separate data belonging to different users.

However, query keys alone are not a complete security boundary.

The backend must still enforce authentication and authorization on every protected request.

When a user logs out, clear sensitive cached information:

```javascript
await queryClient.cancelQueries();

queryClient.clear();
```

When another user logs in, the application should not accidentally display the previous user's cached data.

A secure design should:

* Scope user-specific queries appropriately.
* Clear sensitive cache entries during logout.
* Avoid persisting private data unnecessarily.
* Enforce authorization on the backend.
* Handle session expiration.
* Avoid placing secrets in query keys.

# 🗁 Server State and Persistence

TanStack Query normally maintains its cache in memory.

When the page reloads, that in-memory cache is lost.

Applications can persist selected query data using persistence integrations.

For example, TanStack Query provides persistence packages that can work with browser storage.

Persistent server-state caching can be useful for:

* Offline experiences.
* Faster application startup.
* Reduced repeated requests.
* Temporary network interruptions.

However, persisted data can become outdated and may expose sensitive information if stored carelessly.

Choose which queries to persist, define appropriate expiration policies, and clear user-specific persisted data when necessary.

# 🗁 Server State vs HTTP Caching

These are separate caching layers.

**HTTP caching**

Managed through browser and intermediary caching mechanisms.

It uses HTTP headers, validators, and browser cache policies.

**Server-state caching**

Managed by application libraries such as TanStack Query or SWR.

It maintains application-level query data and supports features such as invalidation and background refetching.

They can work together.

For example:

```text
React Component
      |
      v
TanStack Query Cache
      |
      v
Fetch API
      |
      v
Browser HTTP Cache
      |
      v
Network / Backend
```

A request may be satisfied by the TanStack Query cache, the browser's HTTP cache, or the backend, depending on the request and cache policies.

# 🗁 Organizing Server-State Logic

In a scalable React application, keep API operations separate from UI components.

Example project structure:

```text
src/
├── features/
│   └── products/
│       ├── api/
│       │   └── product-api.js
│       ├── hooks/
│       │   └── use-products.js
│       ├── components/
│       │   ├── product-list.jsx
│       │   └── product-card.jsx
│       └── pages/
│           └── products-page.jsx
│
├── lib/
│   └── query-client.js
│
└── app.jsx
```

API module:

```javascript
// features/products/api/product-api.js

export async function fetchProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
}
```

Custom query hook:

```javascript
// features/products/hooks/use-products.js

import { useQuery } from "@tanstack/react-query";
import { fetchProducts } from "../api/product-api";

export function useProducts() {
  return useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });
}
```

UI component:

```jsx
// features/products/components/product-list.jsx

import { useProducts } from "../hooks/use-products";

export function ProductList() {
  const {
    data,
    isPending,
    error,
  } = useProducts();

  if (isPending) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>{error.message}</p>;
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

This structure separates:

* API communication.
* Server-state management.
* UI presentation.

It also makes the code easier to test and maintain.

# 🗁 Server State Best Practices

* Treat server state and client state as separate concerns.
* Use dedicated server-state libraries when application complexity justifies them.
* Keep API functions independent from presentation components.
* Use meaningful and complete query keys.
* Define appropriate cache freshness policies.
* Handle loading, error, and empty states.
* Invalidate related queries after mutations.
* Use optimistic updates only when their rollback behavior is understood.
* Avoid duplicate server-state implementations across components.
* Clear sensitive cached data when authentication changes.
* Keep authorization enforcement on the backend.
* Use query DevTools to inspect cache behavior.
* Avoid persisting sensitive data unnecessarily.
* Design retry and refetch behavior according to the API's requirements.

# 🗁 Practical Exercises

**Exercise: Build a Server-State Product Listing**

Create a product listing application using React and TanStack Query.

* Configure QueryClientProvider.
* Create an API module.
* Retrieve products with `useQuery`.
* Display loading and error states.
* Add a product details page.
* Use query keys to identify individual products.

**Exercise: Build CRUD Operations**

Extend the application with product management.

* Create a product.
* Update a product.
* Delete a product.
* Use `useMutation`.
* Invalidate related queries after successful operations.

**Exercise: Implement Dependent Queries**

Build a user dashboard.

* Retrieve a user profile.
* Retrieve orders belonging to that user.
* Retrieve notifications.
* Use `enabled` to control dependent requests.

**Exercise: Implement Optimistic Updates**

Create a post interface.

* Display a list of posts.
* Add a like button.
* Update the cached like count immediately.
* Restore the previous value if the request fails.
* Reconcile the cache after the mutation completes.

**Exercise: Handle Authentication Changes**

Build a simple authenticated dashboard.

* Retrieve user-specific data.
* Include user identifiers in query keys where appropriate.
* Clear the query cache during logout.
* Verify that one user's cached information is never displayed to another user.

**Exercise: Compare Server-State Libraries**

Build a small API-driven interface with TanStack Query and SWR.

Compare their:

* Query APIs.
* Cache behavior.
* Revalidation.
* Mutation handling.
* Error management.
* Developer experience.

# 🗁 Key Takeaways

* Server state originates from an external system, usually a backend.
* Client state and server state have different ownership and lifecycle requirements.
* Server state requires asynchronous retrieval, caching, synchronization, and error handling.
* React's `useState` and `useEffect` can implement basic fetching but do not provide a complete shared server-state cache.
* TanStack Query and SWR simplify server-state management.
* `useQuery` retrieves remote data.
* `useMutation` creates, updates, or deletes remote data.
* Query keys identify cached server data.
* Cache invalidation helps keep data synchronized after mutations.
* Optimistic updates improve responsiveness by updating the interface before server confirmation.
* Authentication changes require careful cache management.
* Backend authorization remains essential regardless of frontend caching.
* Separating API logic, query hooks, and UI components improves maintainability.

Effective server-state management gives React applications a predictable way to retrieve, cache, update, and synchronize remote information.
