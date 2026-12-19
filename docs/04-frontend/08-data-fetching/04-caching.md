# Caching

Caching is the process of storing previously retrieved or computed data so that it can be reused without repeating the original operation.

Frontend applications frequently request the same information multiple times. Without caching, every request may require another network round trip, increasing latency, server workload, bandwidth consumption, and unnecessary processing.

Caching improves application performance by keeping reusable data closer to where it is needed.

However, caching introduces an important challenge: **how do we keep cached data sufficiently fresh and consistent?**

Understanding caching strategies, cache invalidation, HTTP caching, browser storage, and server-state caching is essential for building scalable frontend applications.

# 🗁 Understanding Caching

Consider an application that displays a list of products.

Without caching:

```text
User Opens Products Page
          |
          v
    API Request
          |
          v
    Backend Server
          |
          v
    Database Query
          |
          v
    Return Products
          |
          v
    Render Interface
```

If the user navigates away and returns, the application may repeat the entire process.

With caching:

```text
User Opens Products Page
          |
          v
    Check Cache
          |
       +--+--+
       |     |
     Found  Missing
       |     |
       v     v
    Use     API Request
    Cache      |
       |       v
       |    Backend
       |       |
       |       v
       |    Response
       |       |
       |       v
       |    Update Cache
       |       |
       +---+---+
           |
           v
      Render UI
```

The application can reuse cached information instead of making unnecessary requests.

# 🗁 Benefits of Caching

Caching provides several important benefits.

**Reduced network requests**

Previously retrieved data can be reused.

**Faster response times**

Reading data from a nearby cache is often faster than contacting a remote server.

**Reduced server workload**

The backend processes fewer repeated requests.

**Improved user experience**

Previously loaded content can appear immediately during navigation.

**Better offline capabilities**

Some cached resources and application data may remain available without an active network connection.

**Reduced bandwidth consumption**

Repeatedly downloading unchanged resources becomes unnecessary.

# 🗁 Understanding Cache Layers

Caching can happen at several levels of a frontend architecture.

```text
Frontend Application
       |
       v
  React Query Cache
       |
       v
   Browser Cache
       |
       v
   Service Worker
       |
       v
       CDN
       |
       v
 Reverse Proxy Cache
       |
       v
  Backend Cache
       |
       v
    Database
```

Each layer has different responsibilities.

| Cache layer | Typical purpose |
| --- | --- |
| Component state | Reuse data within a component |
| Application memory | Share cached data across components |
| Server-state cache | Manage remote application data |
| Browser HTTP cache | Reuse HTTP responses |
| Service Worker cache | Support offline resources and custom request strategies |
| CDN cache | Deliver shared resources from edge locations |
| Backend cache | Reduce repeated server-side computation |
| Database cache | Accelerate database operations |

Frontend developers primarily work with component state, application memory, server-state caches, browser caching, and service workers.

However, understanding the other layers helps when diagnosing caching behavior across an entire application.

# 🗁 Client-Side In-Memory Caching

In-memory caching stores data in JavaScript memory while the application remains active.

A simple example uses a `Map`.

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

const userCache = new Map<number, User>();

async function getUser(id: number): Promise<User> {
  const cachedUser = userCache.get(id);

  if (cachedUser) {
    return cachedUser;
  }

  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    throw new Error("Unable to fetch user");
  }

  const user: User = await response.json();

  userCache.set(id, user);

  return user;
}
```

Usage:

```ts
const firstUser = await getUser(10);
const secondUser = await getUser(10);
```

The second call reuses the cached result while it remains in the map.

Advantages:

* Fast access.
* Simple implementation.
* No additional network requests for cache hits.
* Easy integration with JavaScript applications.

Limitations:

* Data disappears when the page is refreshed.
* Cache is limited to the current JavaScript runtime.
* No automatic expiration.
* No automatic synchronization between browser tabs.
* Manual invalidation is required.

This implementation is useful for understanding the concept, but production applications usually need more sophisticated cache management.

# 🗁 Implementing Cache Expiration

Cached data should not necessarily remain valid forever.

Time-based expiration is commonly implemented using a timestamp.

```ts
interface CacheEntry<T> {
  data: T;
  expiresAt: number;
}

const cache = new Map<string, CacheEntry<unknown>>();

function setCache<T>(
  key: string,
  data: T,
  ttl: number,
): void {
  cache.set(key, {
    data,
    expiresAt: Date.now() + ttl,
  });
}

function getCache<T>(key: string): T | null {
  const entry = cache.get(key);

  if (!entry) {
    return null;
  }

  if (Date.now() >= entry.expiresAt) {
    cache.delete(key);
    return null;
  }

  return entry.data as T;
}
```

Usage:

```ts
setCache("users", users, 60_000);

const cachedUsers = getCache<User[]>("users");
```

The `ttl` value represents the time to live in milliseconds.

In this example, cached data expires after one minute.

# 🗁 Cache Invalidation

Cache invalidation is the process of removing or updating cached data when it is no longer considered valid.

It is one of the most important challenges in caching.

Consider this sequence:

* The application fetches a product.
* The product is cached.
* The user updates the product price.
* The old product remains in the cache.
* The interface displays outdated information.

The cache must be updated or invalidated after the mutation.

Common invalidation strategies include:

**Time-based invalidation**

Cached data expires after a specified duration.

**Event-based invalidation**

A mutation or event invalidates related cache entries.

**Manual invalidation**

Application logic explicitly removes or updates cached data.

**Version-based invalidation**

A cache key includes a version or identifier that changes when the underlying data changes.

Example:

```ts
cache.delete("users");
```

Or clear the entire cache:

```ts
cache.clear();
```

Invalidation should be targeted whenever possible. Clearing everything unnecessarily reduces the performance benefits of caching.

# 🗁 Understanding Cache-Aside

Cache-aside is a common caching strategy in which the application checks the cache first and retrieves data from the original source when the cache misses.

The workflow:

```text
       Request Data
            |
            v
       Check Cache
            |
        +---+---+
        |       |
       Hit     Miss
        |       |
        v       v
    Return    Fetch From
    Cached     API
     Data       |
                v
           Update Cache
                |
                v
            Return Data
```

Example:

```ts
async function getProducts(): Promise<Product[]> {
  const cachedProducts = getCache<Product[]>("products");

  if (cachedProducts) {
    return cachedProducts;
  }

  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  const products: Product[] = await response.json();

  setCache("products", products, 60_000);

  return products;
}
```

This approach is easy to understand and implement.

However, cache invalidation, concurrent requests, and stale data handling still need consideration.

# 🗁 Preventing Duplicate Requests

When multiple components request the same resource simultaneously, they may trigger duplicate network requests.

For example:

```text
Component A ----+
                |
Component B ----+----> GET /api/users
                |
Component C ----+
```

Request deduplication allows identical requests to share the same in-flight Promise.

A simple implementation:

```ts
const requestCache = new Map<string, Promise<unknown>>();

async function fetchOnce<T>(url: string): Promise<T> {
  const existingRequest = requestCache.get(url);

  if (existingRequest) {
    return existingRequest as Promise<T>;
  }

  const request = fetch(url)
    .then(async (response) => {
      if (!response.ok) {
        throw new Error("Request failed");
      }

      return response.json() as Promise<T>;
    })
    .finally(() => {
      requestCache.delete(url);
    });

  requestCache.set(url, request);

  return request as Promise<T>;
}
```

This shares only concurrent requests. It does not retain successful responses after the Promise settles.

A production implementation should also consider request options, query parameters, authentication context, cancellation, and error behavior when determining whether two requests are truly equivalent.

# 🗁 Browser HTTP Caching

Browsers can cache HTTP responses according to caching directives returned by servers.

The most important response header is:

```http
Cache-Control: max-age=3600
```

This tells the browser that the response can be considered fresh for 3600 seconds, subject to the applicable caching rules.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=3600

{
  "id": 10,
  "name": "Laptop"
}
```

The browser may reuse the response without contacting the server while it remains fresh.

# 🗁 Understanding Cache-Control Directives

`Cache-Control` provides directives that control caching behavior.

| Directive | Purpose |
| --- | --- |
| `max-age` | Maximum freshness lifetime in seconds |
| `s-maxage` | Freshness lifetime for shared caches |
| `no-cache` | Requires revalidation before reuse |
| `no-store` | Prevents storing the response in caches |
| `public` | Allows shared caches to store the response |
| `private` | Restricts storage to private caches |
| `must-revalidate` | Requires successful validation once stale |
| `immutable` | Indicates that the response will not change while fresh |
| `stale-while-revalidate` | Allows stale reuse while revalidation happens in the background |

An important distinction:

* `no-cache` does not mean that a response cannot be stored.
* `no-store` instructs caches not to store the response.

For example:

```http
Cache-Control: no-cache
```

The browser may store the response but must validate it before reusing it.

For sensitive responses, an application may use:

```http
Cache-Control: no-store
```

# 🗁 Understanding ETags

An ETag is an HTTP response validator that identifies a particular version of a resource representation.

Example response:

```http
HTTP/1.1 200 OK
ETag: "product-v1"
Cache-Control: no-cache
Content-Type: application/json
```

When requesting the resource again, the browser or client can send:

```http
GET /api/products/10 HTTP/1.1
If-None-Match: "product-v1"
```

If the resource has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
ETag: "product-v1"
```

The `304` response tells the client that its stored representation remains valid.

This avoids transferring the full response body again.

ETags are especially useful for resources that change infrequently.

# 🗁 Understanding Last-Modified

The `Last-Modified` header indicates when a resource was last modified.

Example:

```http
HTTP/1.1 200 OK
Last-Modified: Wed, 18 Nov 2026 10:00:00 GMT
```

A later request can include:

```http
If-Modified-Since: Wed, 18 Nov 2026 10:00:00 GMT
```

If the resource has not changed, the server can return `304 Not Modified`.

ETags generally provide more precise validation than timestamps, but both mechanisms are useful.

# 🗁 Fetch API Cache Options

The Fetch API provides a `cache` option that controls how a request interacts with the browser's HTTP cache.

```ts
const response = await fetch("/api/products", {
  cache: "no-store",
});
```

Common values:

| Value | Behavior |
| --- | --- |
| `default` | Uses the browser's normal HTTP cache behavior |
| `no-store` | Bypasses the HTTP cache and does not store the response |
| `reload` | Bypasses the cache when fetching but updates it with the response |
| `no-cache` | Performs conditional revalidation when possible |
| `force-cache` | Uses a matching cached response when available, even if stale |
| `only-if-cached` | Uses only a matching cached response; otherwise fails |

Example:

```ts
const response = await fetch("/api/configuration", {
  cache: "no-cache",
});
```

This option controls browser HTTP caching behavior. It does not automatically configure every intermediary cache or a framework's separate server-side data cache.

# 🗁 LocalStorage Caching

`localStorage` stores string values persistently in the browser.

It is useful for small, non-sensitive data that should survive page reloads.

Example:

```ts
const products = [
  { id: 1, name: "Laptop" },
  { id: 2, name: "Keyboard" },
];

localStorage.setItem(
  "products",
  JSON.stringify(products),
);
```

Retrieve the data:

```ts
const storedProducts = localStorage.getItem("products");

const products = storedProducts
  ? JSON.parse(storedProducts)
  : [];
```

A helper can encapsulate serialization:

```ts
function setStoredData<T>(key: string, data: T): void {
  localStorage.setItem(key, JSON.stringify(data));
}

function getStoredData<T>(key: string): T | null {
  const value = localStorage.getItem(key);

  if (!value) {
    return null;
  }

  try {
    return JSON.parse(value) as T;
  } catch {
    return null;
  }
}
```

Limitations:

* Stores strings rather than arbitrary JavaScript objects.
* Synchronous access can block the main thread.
* Storage capacity is limited.
* Data is accessible to JavaScript running on the same origin.
* Stored data can become outdated.
* It is not a secure storage location for sensitive authentication credentials.

Do not treat data stored in localStorage as trusted or validated.

# 🗁 SessionStorage Caching

`sessionStorage` is similar to localStorage but is scoped to a browser tab's page session.

Example:

```ts
sessionStorage.setItem(
  "search-results",
  JSON.stringify(results),
);
```

Retrieve:

```ts
const results = sessionStorage.getItem("search-results");
```

Typical characteristics:

| Feature | localStorage | sessionStorage |
| --- | --- | --- |
| Persistence | Across browser sessions | Until the page session ends |
| Scope | Same origin | Same origin and top-level browsing context |
| Capacity | Limited | Limited |
| API | Synchronous | Synchronous |
| Data format | Strings | Strings |

Use sessionStorage for temporary state that should survive reloads within a tab but does not need long-term persistence.

# 🗁 IndexedDB Caching

IndexedDB is a browser database designed for storing larger amounts of structured data.

Unlike localStorage, IndexedDB provides asynchronous operations and supports more complex data structures.

Common use cases include:

* Offline applications.
* Large datasets.
* Cached records.
* User-generated content.
* Structured application data.

A basic example:

```ts
const request = indexedDB.open("AppDatabase", 1);

request.onupgradeneeded = () => {
  const database = request.result;

  database.createObjectStore("products", {
    keyPath: "id",
  });
};

request.onsuccess = () => {
  const database = request.result;

  const transaction = database.transaction(
    "products",
    "readwrite",
  );

  const store = transaction.objectStore("products");

  store.put({
    id: 1,
    name: "Laptop",
    price: 1200,
  });
};
```

This example demonstrates database creation and storing a record.

Real applications should also handle transaction failures, version changes, blocked upgrades, and database lifecycle management.

Libraries such as Dexie can make IndexedDB easier to work with.

# 🗁 Service Worker Caching

A Service Worker is a background script that can intercept network requests and apply custom caching strategies.

It is commonly used to support Progressive Web Apps and offline experiences.

Example:

```js
const CACHE_NAME = "app-static-v1";

const STATIC_ASSETS = [
  "/",
  "/index.html",
  "/offline.html",
];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(STATIC_ASSETS);
    }),
  );
});
```

Intercept requests:

```js
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      return cachedResponse || fetch(event.request);
    }),
  );
});
```

This demonstrates a cache-first strategy.

Service Workers can implement more sophisticated strategies depending on the type of resource and the application's offline requirements.

# 🗁 Common Service Worker Caching Strategies

**Cache First**

Check the cache before making a network request.

```text
Request
   |
   v
Check Cache
   |
 +---+---+
 |       |
Found   Missing
 |       |
 v       v
Return  Network
Cache   Request
```

Useful for:

* Versioned static assets.
* Fonts.
* Images.
* Resources that change infrequently.

**Network First**

Try the network first and use the cache when the network is unavailable.

```text
Request
   |
   v
Network
   |
 +---+---+
 |       |
Success Failure
 |       |
 v       v
Update  Check
Cache   Cache
 |       |
 v       v
Return  Return
        Cached
```

Useful for:

* Frequently updated content.
* News feeds.
* Some user-facing data.
* Resources where freshness is important.

**Stale While Revalidate**

Return cached content immediately while fetching an updated version in the background.

```text
Request
   |
   v
Check Cache
   |
 +---+---+
 |       |
Found   Missing
 |       |
 v       v
Return  Network
Cache   Request
 |
 v
Fetch Updated Data
 |
 v
Update Cache
```

Useful for:

* Avatars.
* Public content.
* Product information.
* Frequently viewed resources where slightly stale data is acceptable.

**Network Only**

Always retrieve the resource from the network.

Useful for:

* Operations that must contact the server.
* Certain real-time requests.
* Sensitive operations that should not use cached responses.

**Cache Only**

Retrieve data exclusively from the cache.

Useful for:

* Resources that must already exist locally.
* Offline application assets.
* Specific offline workflows.

These strategies should be selected according to data freshness, sensitivity, and offline requirements.

# 🗁 Managing Cache Versions

Service Worker caches often use versioned names.

```js
const CACHE_NAME = "app-cache-v2";
```

When a new version is installed, outdated caches can be removed.

```js
self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name)),
      );
    }),
  );
});
```

Versioned cache names help prevent older assets from remaining available after a deployment.

Carefully coordinate cache cleanup with application updates and active clients.

# 🗁 Caching with TanStack Query

TanStack Query provides a dedicated cache for server state.

It manages cached query results, freshness, background fetching, and invalidation.

Example:

```tsx
import { useQuery } from "@tanstack/react-query";

function Products() {
  const query = useQuery({
    queryKey: ["products"],
    queryFn: async () => {
      const response = await fetch("/api/products");

      if (!response.ok) {
        throw new Error("Unable to fetch products");
      }

      return response.json() as Promise<Product[]>;
    },
    staleTime: 60_000,
  });

  if (query.isPending) {
    return <p>Loading products...</p>;
  }

  if (query.isError) {
    return <p>Unable to load products.</p>;
  }

  return (
    <ul>
      {query.data.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

The `staleTime` option specifies how long the query data is considered fresh.

In this example, the data is considered fresh for one minute.

# 🗁 Understanding staleTime and gcTime

TanStack Query distinguishes between freshness and cache retention.

**staleTime**

Determines how long data remains fresh.

While data is fresh, automatic refetch triggers such as mount, focus, or reconnect generally do not refetch that query.

**gcTime**

Determines how long inactive query data remains in the cache before garbage collection.

Example:

```tsx
const query = useQuery({
  queryKey: ["products"],
  queryFn: getProducts,
  staleTime: 60_000,
  gcTime: 300_000,
});
```

| Option | Example | Purpose |
| --- | ---: | --- |
| `staleTime` | 1 minute | Freshness duration |
| `gcTime` | 5 minutes | Retention after a query becomes inactive |

These options solve different problems.

A query can become stale while its cached data remains available.

Stale data is not necessarily deleted. It may still be displayed while a background refetch occurs.

# 🗁 Invalidating TanStack Query Cache

After modifying server data, related cached queries may need to be invalidated.

```tsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

function CreateProduct() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: createProduct,

    onSuccess: async () => {
      await queryClient.invalidateQueries({
        queryKey: ["products"],
      });
    },
  });

  return (
    <button
      onClick={() => {
        mutation.mutate({
          name: "Keyboard",
          price: 100,
        });
      }}
    >
      Create Product
    </button>
  );
}
```

Invalidating a query marks matching cached data as stale and can trigger refetching for active queries.

This keeps server-state data synchronized after mutations.

# 🗁 Persisting TanStack Query Cache

By default, TanStack Query's cache is held in memory.

It does not automatically survive a complete page reload.

Persistence can be added through the TanStack Query persistence packages.

A typical architecture uses:

* `@tanstack/react-query`
* `@tanstack/react-query-persist-client`
* A persistence storage implementation.

Conceptually:

```text
TanStack Query Cache
        |
        v
Persistence Layer
        |
        v
Browser Storage
        |
        v
Page Reload
        |
        v
Restore Cached Data
```

Persistence requires decisions about:

* Cache expiration.
* Serialization.
* Application versioning.
* User-specific data.
* Logout cleanup.
* Data migration.
* Sensitive information.

Do not persist sensitive server data indiscriminately.

# 🗁 Caching with SWR

SWR also provides a cache for remote data.

Example:

```tsx
import useSWR from "swr";

const fetcher = async (url: string) => {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("Unable to fetch products");
  }

  return response.json();
};

function Products() {
  const { data, error, isLoading } = useSWR(
    "/api/products",
    fetcher,
  );

  if (isLoading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>Unable to load products.</p>;
  }

  return (
    <ul>
      {data.map((product: Product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

SWR automatically manages caching and revalidation according to its configuration.

Its cache can be shared between components using the same key and provider.

# 🗁 CDN Caching

A Content Delivery Network (CDN) stores copies of resources at geographically distributed edge locations.

When a user requests a cacheable resource, the CDN may serve it from a nearby location rather than contacting the origin server.

```text
        User
          |
          v
      CDN Edge
          |
      +---+---+
      |       |
     Hit     Miss
      |       |
      v       v
   Return   Origin
   Cached   Server
   Resource    |
               v
           Store Copy
               |
               v
           Return Data
```

CDN caching is especially useful for:

* Images.
* Fonts.
* JavaScript bundles.
* CSS files.
* Public API responses.
* Static website assets.

A common caching header:

```http
Cache-Control: public, max-age=31536000, immutable
```

This is suitable for versioned or content-hashed assets that will not change at the same URL.

Avoid applying long-lived public caching to personalized or sensitive responses.

# 🗁 Cache Invalidation After Mutations

Mutations can make previously cached information outdated.

Consider a product update:

```ts
async function updateProduct(
  id: number,
  data: Partial<Product>,
) {
  const response = await fetch(`/api/products/${id}`, {
    method: "PATCH",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(data),
  });

  if (!response.ok) {
    throw new Error("Unable to update product");
  }

  return response.json();
}
```

After the update, the application may need to refresh:

* The individual product.
* The product list.
* Category-specific product results.
* Dashboard statistics that depend on the product.

A well-designed cache key structure makes related invalidation easier.

Example:

```ts
const queryKeys = {
  products: ["products"] as const,

  product: (id: number) =>
    ["products", id] as const,

  category: (category: string) =>
    ["products", "category", category] as const,
};
```

Then invalidate related queries:

```ts
await queryClient.invalidateQueries({
  queryKey: queryKeys.products,
});
```

The correct invalidation scope depends on how the application's query keys are organized.

# 🗁 Caching and Security

Caching is also a security concern.

Sensitive data should not be placed into caches without understanding their scope and persistence.

Important considerations:

* Browser caches can retain previously retrieved responses.
* localStorage and IndexedDB are accessible to same-origin JavaScript.
* Service Worker caches can preserve data across page reloads.
* Shared caches such as CDNs must not accidentally serve one user's private response to another user.
* User-specific cache keys should account for authentication context.
* Logout workflows should clear or isolate user-specific cached data.
* Sensitive HTTP responses may require `Cache-Control: no-store`.

For example, a private profile response may use:

```http
Cache-Control: private, no-store
```

Choose caching rules according to the sensitivity of the resource and the application's security model.

# 🗁 Common Caching Mistakes

**Caching everything indefinitely**

Data can become outdated and inconsistent.

**Confusing stale data with missing data**

A stale cache entry may still be useful while a refresh occurs.

**Using localStorage for every type of data**

Large or frequently updated datasets are better suited to more appropriate storage mechanisms.

**Ignoring cache invalidation**

Mutations can leave outdated information in the interface.

**Using overly broad cache keys**

Unrelated resources may collide or share incorrect cached data.

**Using the same cache key for different users**

User-specific data must be isolated appropriately.

**Assuming Fetch cache options configure every cache layer**

Browser HTTP caching, service worker caching, CDN caching, and framework caching are separate mechanisms.

**Using long-lived public caching for private information**

Shared caches must not expose personalized responses.

**Persisting sensitive data without a security model**

Browser persistence should be deliberate.

**Clearing the entire cache after every mutation**

Overly broad invalidation wastes useful cached data and increases network traffic.

# 🗁 Best Practices

* Select caching strategies according to data freshness requirements.
* Define clear cache keys.
* Use appropriate expiration policies.
* Understand the difference between fresh and stale data.
* Invalidate related data after mutations.
* Prefer targeted invalidation over clearing everything.
* Use HTTP caching headers for reusable network resources.
* Use ETags or Last-Modified for conditional revalidation.
* Use browser storage according to the size and persistence requirements.
* Use Service Workers for deliberate offline and resource-caching strategies.
* Consider TanStack Query or SWR for complex server-state caching.
* Version static assets and service worker caches.
* Separate public and user-specific cached data.
* Avoid persisting sensitive information unnecessarily.
* Monitor cache hit rates and unexpected stale-data behavior.

# 🗁 Practical Exercises

**Exercise: Build an in-memory cache**

Implement a reusable cache using `Map` with:

* `setCache()`
* `getCache()`
* `deleteCache()`
* `clearCache()`
* Time-based expiration.

**Exercise: Implement cache-aside**

Create a product service that checks the cache before requesting data from an API.

**Exercise: Explore HTTP caching**

Configure a backend endpoint to return:

* `Cache-Control`
* `ETag`
* `Last-Modified`

Inspect the requests and responses using browser developer tools.

**Exercise: Implement browser persistence**

Store non-sensitive application preferences using localStorage and compare them with sessionStorage.

**Exercise: Build an offline resource cache**

Create a Service Worker that caches static assets and displays an offline page when the network is unavailable.

**Exercise: Integrate TanStack Query**

Implement product fetching with:

* `staleTime`
* `gcTime`
* Query keys
* Cache invalidation
* Background refetching.

**Exercise: Implement cache invalidation**

Update a product and ensure that its related cached list and detail queries are refreshed.

# 🗁 Key Takeaways

* Caching stores reusable data to reduce repeated operations.
* Different cache layers serve different architectural purposes.
* In-memory caches are fast but generally do not survive page reloads.
* Cache expiration controls how long cached data remains reusable.
* Cache invalidation is essential for maintaining data consistency.
* HTTP caching uses directives such as `Cache-Control`, ETags, and Last-Modified.
* localStorage and sessionStorage provide browser persistence for small string-based values.
* IndexedDB supports larger structured browser datasets.
* Service Workers enable custom caching strategies and offline capabilities.
* TanStack Query and SWR provide specialized server-state caching.
* `staleTime` controls freshness, while `gcTime` controls inactive cache retention in TanStack Query.
* CDN caching improves delivery of reusable public resources.
* Caching must account for authentication, privacy, and data isolation.
