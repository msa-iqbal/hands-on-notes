# Caching in React

Caching is a technique for storing previously retrieved or computed data so that it can be reused without repeating the original operation.

In React applications, caching is particularly important when working with APIs, remote databases, and expensive computations.

Without caching, an application may repeatedly request the same information from a backend, increasing network traffic, server workload, and response time.

Caching helps improve:

* Application performance.
* Response times.
* User experience.
* Network efficiency.
* Backend scalability.
* Data availability during navigation.

Understanding caching is essential when building larger React applications that depend on external data.

# 🗁 Understanding Caching

Consider an application that retrieves a list of products from an API.

```jsx
useEffect(() => {
  async function fetchProducts() {
    const response = await fetch("/api/products");
    const data = await response.json();

    setProducts(data);
  }

  fetchProducts();
}, []);
```

Whenever the component mounts, it sends a request to the API.

Imagine that the user:

* Opens the product page.
* Navigates to another page.
* Returns to the product page.

The application may request the same product information again.

If the information has not changed, repeating the request is unnecessary.

Caching allows the application to reuse previously retrieved data.

# 🗁 How Caching Works

A basic caching process looks like this:

```text
       React Component
              |
              v
       Request Product Data
              |
              v
        Check Cache
          /     \
         /       \
        v         v
      Found     Not Found
        |           |
        v           v
   Return Data   Fetch API
                    |
                    v
                Store Data
                    |
                    v
                Return Data
```

The application checks whether the requested information already exists in the cache.

* If the data exists and is considered valid, it can be reused.
* If the data does not exist or is stale, the application retrieves updated information.
* The retrieved information can then be stored for future use.

# 🗁 Types of Caching

Caching can happen at different layers of an application.

**Browser HTTP cache**

The browser stores HTTP responses according to caching headers and request policies.

**Application memory cache**

JavaScript stores previously retrieved data in memory while the application is running.

**React server-state cache**

Libraries such as TanStack Query and SWR maintain caches of remote data.

**Persistent browser storage**

Applications can store data in mechanisms such as `localStorage`, IndexedDB, or the Cache API.

**Service Worker cache**

Service Workers can intercept requests and provide cached responses, including support for offline experiences.

**CDN and server-side cache**

Infrastructure can cache responses closer to users or reduce repeated backend operations.

These caching mechanisms serve different purposes and can work together.

# 🗁 In-Memory Caching

In-memory caching stores data in JavaScript variables while the application is running.

A simple example:

```javascript
const cache = new Map();

async function getProducts() {
  if (cache.has("products")) {
    console.log("Returning cached products");

    return cache.get("products");
  }

  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  const products = await response.json();

  cache.set("products", products);

  return products;
}
```

Usage:

```javascript
const products = await getProducts();
```

The first call retrieves the products from the API.

Subsequent calls reuse the cached value.

`Map` is useful for application-level caching because it supports efficient key-based storage.

However, this example does not provide expiration, invalidation, persistence, or protection against simultaneous duplicate requests.

# 🗁 Cache Keys

A cache key identifies a particular cached value.

For example:

```javascript
const cache = new Map();

cache.set("products", products);
cache.set("users", users);
cache.set("categories", categories);
```

Each key represents a different resource.

For parameterized requests, the key must include the relevant parameters.

Example:

```javascript
const cacheKey = `user-${userId}`;
```

A more complete key might include:

* Resource name.
* User ID.
* Search query.
* Page number.
* Sorting order.
* Filter values.
* Relevant authorization context.

Incorrect cache keys can cause unrelated requests to share the wrong data.

# 🗁 Caching with React State

React state can hold fetched data so that components can reuse it while they remain mounted.

Example:

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    async function fetchProducts() {
      const response = await fetch("/api/products");

      if (!response.ok) {
        throw new Error("Unable to fetch products");
      }

      const data = await response.json();

      setProducts(data);
    }

    fetchProducts();
  }, []);

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

The component keeps the fetched products in state.

However, local component state is not a general-purpose shared cache.

If the component unmounts, its state is discarded. Another component may need to retrieve the same data again.

For shared server data, a dedicated caching strategy is often more appropriate.

# 🗁 Creating a Simple Cache with Expiration

Cached data can become outdated.

A common solution is Time to Live (TTL), which defines how long a cached value remains valid.

Example:

```javascript
const cache = new Map();

async function getProducts() {
  const cacheKey = "products";

  const cached = cache.get(cacheKey);

  const now = Date.now();

  if (cached && now < cached.expiresAt) {
    return cached.data;
  }

  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  const data = await response.json();

  cache.set(cacheKey, {
    data,
    expiresAt: now + 60_000,
  });

  return data;
}
```

Here, the cached data remains valid for 60 seconds.

After expiration, the next request retrieves fresh data.

TTL is useful when data changes periodically and does not need to be refreshed after every interaction.

However, expiration alone does not guarantee that the cached data is correct. Some applications also need explicit invalidation when mutations occur.

# 🗁 Cache Invalidation

Cache invalidation means marking cached data as outdated or removing it so that updated information can be retrieved.

Consider an application that caches a product list.

The user updates a product price.

The cached product list now contains outdated information.

The application should invalidate the affected cache entry.

Example:

```javascript
const cache = new Map();

async function getProducts() {
  if (cache.has("products")) {
    return cache.get("products");
  }

  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  const products = await response.json();

  cache.set("products", products);

  return products;
}

async function updateProduct(id, updates) {
  const response = await fetch(`/api/products/${id}`, {
    method: "PATCH",

    headers: {
      "Content-Type": "application/json",
    },

    body: JSON.stringify(updates),
  });

  if (!response.ok) {
    throw new Error("Unable to update product");
  }

  cache.delete("products");

  return response.json();
}
```

After updating a product, the product-list cache is removed.

The next request retrieves fresh information.

Common cache invalidation strategies include:

* Time-based expiration.
* Manual invalidation.
* Invalidation after mutations.
* Tag-based invalidation.
* Version-based invalidation.
* Revalidation after a background request.

Cache invalidation is one of the most important parts of designing a reliable caching strategy.

# 🗁 HTTP Caching

HTTP caching allows browsers and intermediary caches to store responses according to HTTP headers.

The backend controls important caching behavior through response headers.

For example:

```http
Cache-Control: public, max-age=3600
```

This indicates that the response may be stored by shared caches and considered fresh for up to 3600 seconds.

Another example:

```http
Cache-Control: no-store
```

This instructs caches not to store the response.

Useful directives include:

| Directive | Meaning |
| --- | --- |
| `public` | Response may be stored by shared caches |
| `private` | Response is intended for private caches |
| `max-age` | Maximum freshness lifetime in seconds |
| `no-cache` | Stored responses must be revalidated before reuse |
| `no-store` | Do not store the response |
| `must-revalidate` | Stale responses must be revalidated before reuse |
| `s-maxage` | Freshness lifetime for shared caches |

Important distinction:

`no-cache` does not mean that the response cannot be stored. It means that the stored response must be revalidated before reuse.

# 🗁 ETag and Conditional Requests

An ETag is an HTTP response header containing a validator for a resource representation.

It helps clients determine whether a cached response is still current.

Example response:

```http
HTTP/1.1 200 OK
ETag: "product-version-123"
Cache-Control: no-cache
Content-Type: application/json
```

A subsequent request can include:

```http
If-None-Match: "product-version-123"
```

If the resource has not changed, the server may respond:

```http
HTTP/1.1 304 Not Modified
ETag: "product-version-123"
```

The browser can reuse its existing cached representation instead of downloading the full response again.

This reduces unnecessary data transfer.

# 🗁 Cache-Control with Fetch

The Fetch API supports a `cache` option that influences the browser's HTTP cache behavior.

Example:

```javascript
async function getProducts() {
  const response = await fetch("/api/products", {
    cache: "no-cache",
  });

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
}
```

Common Fetch cache modes include:

| Mode | Behavior |
| --- | --- |
| `default` | Uses the browser's normal HTTP caching behavior |
| `no-store` | Bypasses the HTTP cache and avoids storing the response |
| `reload` | Fetches from the network and updates the cache |
| `no-cache` | Revalidates a matching cached response when possible |
| `force-cache` | Uses a matching cached response even if stale |
| `only-if-cached` | Uses a cached response only; requires compatible request mode |

These options control browser HTTP caching. They do not automatically configure React state or a server-state library's cache.

# 🗁 Persistent Caching with localStorage

`localStorage` stores string data in the browser and keeps it across page reloads and browser sessions.

Example:

```javascript
function saveProducts(products) {
  localStorage.setItem(
    "products",
    JSON.stringify(products)
  );
}

function getCachedProducts() {
  const stored = localStorage.getItem("products");

  return stored ? JSON.parse(stored) : null;
}
```

Usage:

```javascript
const cachedProducts = getCachedProducts();

if (cachedProducts) {
  console.log("Using stored products:", cachedProducts);
}
```

To store fetched data:

```javascript
async function fetchProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  const products = await response.json();

  saveProducts(products);

  return products;
}
```

Advantages:

* Data survives page reloads.
* Simple API.
* Useful for small amounts of non-sensitive data.
* Supported by modern browsers.

Limitations:

* Stores strings rather than native JavaScript objects.
* Has limited storage capacity.
* Is synchronous.
* Can be unavailable or restricted in some browser environments.
* Data can become outdated.
* Must not be treated as a secure storage location.

Never store passwords, private API secrets, or sensitive authentication tokens in `localStorage`.

# 🗁 Persistent Caching with IndexedDB

IndexedDB is a browser database for storing structured data.

It is more suitable than `localStorage` for larger datasets and asynchronous storage operations.

Common use cases include:

* Offline applications.
* Large cached datasets.
* Local-first applications.
* Draft documents.
* Structured application data.
* Synchronization queues.

Unlike `localStorage`, IndexedDB supports structured values and database-style transactions.

Example using the browser API:

```javascript
const request = indexedDB.open("AppDatabase", 1);

request.onupgradeneeded = (event) => {
  const database = event.target.result;

  database.createObjectStore("products", {
    keyPath: "id",
  });
};

request.onsuccess = (event) => {
  const database = event.target.result;

  console.log("Database opened:", database.name);
};
```

This creates an IndexedDB database and a `products` object store.

In larger applications, libraries such as Dexie.js can simplify IndexedDB operations.

# 🗁 Caching with TanStack Query

TanStack Query is a server-state management library that provides caching, background refetching, request deduplication, and cache invalidation.

Install it:

```bash
npm install @tanstack/react-query
```

Configure the application:

```jsx
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ProductPage />
    </QueryClientProvider>
  );
}
```

Fetch products:

```jsx
import { useQuery } from "@tanstack/react-query";

async function fetchProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
}

function ProductPage() {
  const {
    data: products,
    isPending,
    error,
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
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

The query key identifies the cached data.

When another component requests the same query key with compatible query configuration, TanStack Query can reuse the cached result.

# 🗁 Understanding staleTime and gcTime

TanStack Query provides important cache configuration options.

**staleTime**

Defines how long successfully retrieved data is considered fresh.

While data is fresh, certain automatic refetch triggers will not refetch it.

**gcTime**

Defines how long inactive query data remains in memory before garbage collection.

Example:

```jsx
const { data } = useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,

  staleTime: 60_000,
  gcTime: 300_000,
});
```

This configuration means:

* Data is considered fresh for 60 seconds.
* Inactive cached data can remain available for up to 300 seconds before garbage collection.

These settings solve different problems.

| Option | Purpose |
| --- | --- |
| `staleTime` | Controls data freshness |
| `gcTime` | Controls retention of inactive cached data |

A query becoming stale does not automatically mean it immediately sends another request. Refetching depends on configured triggers and application behavior.

# 🗁 Query Keys and Cache Organization

TanStack Query uses query keys to identify cached data.

Examples:

```javascript
["products"]

["products", 10]

["products", {
  category: "electronics",
}]

["users", userId]

["orders", {
  page: 1,
  status: "pending",
}]
```

Query keys should contain every parameter that affects the returned data.

Example:

```jsx
function ProductList({ category }) {
  const { data } = useQuery({
    queryKey: ["products", category],

    queryFn: () => fetchProducts(category),
  });

  return (
    <ul>
      {data?.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

When the category changes, the query key changes, allowing TanStack Query to maintain separate cached results.

# 🗁 Cache Invalidation with TanStack Query

After changing server data, related cached queries may become outdated.

TanStack Query provides `invalidateQueries()`.

Example:

```jsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

function UpdateProduct() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async ({ id, updates }) => {
      const response = await fetch(`/api/products/${id}`, {
        method: "PATCH",

        headers: {
          "Content-Type": "application/json",
        },

        body: JSON.stringify(updates),
      });

      if (!response.ok) {
        throw new Error("Unable to update product");
      }

      return response.json();
    },

    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ["products"],
      });
    },
  });

  return (
    <button
      onClick={() =>
        mutation.mutate({
          id: 1,
          updates: {
            price: 120,
          },
        })
      }
      disabled={mutation.isPending}
    >
      Update Product
    </button>
  );
}
```

After a successful mutation, the product queries become stale.

Active queries can then refetch according to their configuration.

# 🗁 Prefetching Data

Prefetching retrieves data before a component actually needs it.

For example, when a user hovers over a navigation link, the application may begin retrieving the destination's data.

TanStack Query supports prefetching:

```javascript
await queryClient.prefetchQuery({
  queryKey: ["products"],

  queryFn: fetchProducts,

  staleTime: 60_000,
});
```

When the component later requests the same query, it can reuse the prefetched result if it is still available and fresh.

Prefetching can improve perceived navigation speed.

However, prefetch only when there is a reasonable chance that the user will need the data. Unnecessary prefetching consumes network resources.

# 🗁 Background Refetching

Background refetching updates cached data while allowing users to continue viewing existing information.

For example:

```jsx
const {
  data: products,
  isFetching,
} = useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,
  staleTime: 30_000,
});
```

Display a refresh indicator:

```jsx
function ProductList() {
  const {
    data: products,
    isPending,
    isFetching,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  return (
    <section>
      {isFetching && <p>Refreshing products...</p>}

      {products.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </section>
  );
}
```

The application can continue displaying cached data while a background request runs.

This provides a smoother experience than replacing the entire interface with a loading screen.

# 🗁 Caching with SWR

SWR is another popular React data-fetching library.

Its name comes from the stale-while-revalidate strategy.

The basic approach is:

* Return cached data when available.
* Revalidate data in the background.
* Update the interface when fresh data arrives.

Install it:

```bash
npm install swr
```

Example:

```jsx
import useSWR from "swr";

const fetcher = async (url) => {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
};

function ProductList() {
  const {
    data: products,
    error,
    isLoading,
    isValidating,
  } = useSWR("/api/products", fetcher);

  if (isLoading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>{error.message}</p>;
  }

  return (
    <section>
      {isValidating && <p>Updating...</p>}

      {products.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </section>
  );
}
```

SWR provides caching, revalidation, request deduplication, and other useful server-state features.

# 🗁 Choosing the Right Caching Strategy

Different caching requirements call for different mechanisms.

| Requirement | Suitable approach |
| --- | --- |
| Cache data within a running application | In-memory cache |
| Store small data across reloads | localStorage |
| Store larger structured browser data | IndexedDB |
| Cache HTTP responses | Browser HTTP cache |
| Manage API data in React | TanStack Query or SWR |
| Support offline requests | Service Worker and Cache API |
| Cache static assets globally | CDN |
| Cache backend computations | Server-side cache |

These mechanisms are not mutually exclusive.

A production application may use browser HTTP caching, TanStack Query, IndexedDB, and server-side caching together.

# 🗁 Common Caching Mistakes

**Using stale data without revalidation**

Cached data may no longer represent the current server state.

**Using incorrect cache keys**

Different requests may accidentally share the same cache entry.

**Never invalidating cached data**

Mutations can leave the interface displaying outdated information.

**Caching sensitive information carelessly**

Browser storage is accessible to JavaScript running in the page. Sensitive information requires careful security design.

**Confusing staleTime with gcTime**

Freshness and inactive cache retention are separate concepts.

**Caching everything permanently**

Not every piece of data should be cached indefinitely.

**Prefetching unnecessary data**

Excessive prefetching wastes network resources and can increase server load.

**Ignoring cache ownership**

Multiple caching layers can produce confusing behavior when their invalidation and freshness rules are not coordinated.

# 🗁 Best Practices

* Identify which data benefits from caching.
* Choose appropriate cache keys.
* Define freshness and expiration policies.
* Invalidate affected data after successful mutations.
* Use background refetching when appropriate.
* Avoid storing sensitive information in browser storage.
* Prefer IndexedDB for larger structured browser datasets.
* Use TanStack Query or SWR for complex server-state management.
* Use HTTP caching headers to control browser and intermediary caching.
* Consider prefetching predictable navigation data.
* Coordinate multiple caching layers.
* Measure network traffic and performance before adding unnecessary complexity.

# 🗁 Practical Exercises

**Exercise: Build an In-Memory Cache**

Create a reusable JavaScript function that retrieves products from an API.

* Store successful responses in a `Map`.
* Reuse cached results.
* Add a TTL of 60 seconds.
* Remove expired entries.

**Exercise: Cache API Responses**

Create a product listing page.

* Retrieve products from an API.
* Store the response in `localStorage`.
* Display cached products immediately when available.
* Retrieve updated products from the server.
* Handle invalid or unavailable stored data.

**Exercise: Implement Cache Invalidation**

Create a product management interface.

* Retrieve and cache products.
* Update a product.
* Invalidate the product cache.
* Retrieve fresh information.

**Exercise: TanStack Query Configuration**

Build a product page using TanStack Query.

Experiment with:

* `staleTime`.
* `gcTime`.
* Query keys.
* Background refetching.
* Manual invalidation.
* Prefetching.

Observe how each option changes application behavior.

**Exercise: Build a Local-First Cache**

Create an application that stores structured product records in IndexedDB.

* Load records from local storage.
* Display available cached information.
* Retrieve updated records from a backend.
* Synchronize the local dataset after successful requests.

**Exercise: Compare Caching Libraries**

Implement the same data-fetching interface using TanStack Query and SWR.

Compare:

* Cache behavior.
* Revalidation.
* Error handling.
* Request deduplication.
* Developer experience.

# 🗁 Key Takeaways

* Caching stores previously retrieved data for reuse.
* Caching reduces unnecessary network requests and improves response times.
* Cache keys identify individual cached resources.
* TTL controls how long cached data remains valid.
* Cache invalidation prevents outdated data from being reused incorrectly.
* HTTP caching uses response headers and conditional requests.
* ETags support efficient response validation.
* `localStorage` provides simple persistent browser storage.
* IndexedDB supports larger structured datasets.
* TanStack Query provides server-state caching and invalidation.
* SWR implements stale-while-revalidate data fetching.
* `staleTime` controls freshness, while `gcTime` controls inactive cache retention.
* Prefetching can improve perceived navigation performance.
* Background refetching keeps cached information available while updates are retrieved.

Effective caching is not simply about storing more data. It is about deciding what to cache, how long to keep it, when to refresh it, and how to ensure that users receive reliable information.
