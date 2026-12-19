# Caching

Caching is a technique that stores previously retrieved or generated data so it can be reused instead of repeatedly performing the same operation.

In frontend development, caching improves application performance by reducing:

* Network requests.
* Server processing.
* Database queries.
* Resource download times.
* Repeated computations.
* Unnecessary rendering and data fetching.

Caching is especially important for applications that serve large amounts of data, static assets, images, and frequently accessed resources.

# 🗁 Understanding Caching

Without caching, a browser may request the same resource repeatedly.

For example:

```text
Browser
   |
   | Request image
   v
Application Server
   |
   | Retrieve image
   v
Browser
```

When caching is enabled:

```text
Browser
   |
   | Request image
   v
Browser Cache
   |
   | Cache Hit
   v
Return Cached Image
```

If the resource is already cached and remains valid, the browser can reuse it without downloading it again.

**Cache hit**

A cache hit occurs when the requested resource is available in the cache.

**Cache miss**

A cache miss occurs when the requested resource is not available or cannot be reused.

The resource must then be retrieved or generated again.

**Cache invalidation**

Cache invalidation is the process of marking cached data as outdated or removing it when the underlying data changes.

Cache invalidation is one of the most important challenges in caching because stale data can produce incorrect application behavior.

# 🗁 Why Caching Matters

Caching improves frontend performance in several ways.

**Faster page loading**

Previously downloaded resources can be reused.

**Reduced bandwidth**

Repeated downloads can be avoided.

**Lower server load**

Servers receive fewer unnecessary requests.

**Improved scalability**

Caching reduces repeated processing and helps applications serve more users.

**Better user experience**

Returning visitors can experience faster navigation and content loading.

**Improved resilience**

Some cached resources may remain available when the network connection is temporarily unavailable, depending on the caching strategy.

# 🗁 Types of Caching

Caching can happen at different layers of a web application.

Common caching layers include:

* Browser cache.
* HTTP cache.
* CDN cache.
* Service Worker cache.
* Application memory cache.
* Framework data cache.
* Server-side cache.
* Database cache.

Each layer has different responsibilities and invalidation rules.

# 🗁 Browser Caching

Browser caching stores resources locally on the user's device.

Examples include:

* CSS files.
* JavaScript files.
* Images.
* Fonts.
* Other static assets.

When the user revisits a page, the browser may reuse previously downloaded resources.

For example:

```text
First Visit
    |
    v
Download CSS
    |
    v
Store in Browser Cache
    |
    v
Second Visit
    |
    v
Reuse Cached CSS
```

Browser caching is primarily controlled through HTTP caching headers and browser caching policies.

# 🗁 HTTP Caching

HTTP caching allows browsers and intermediary caches to store and reuse HTTP responses.

The server communicates caching policies through response headers.

Important HTTP caching headers include:

* `Cache-Control`.
* `Expires`.
* `ETag`.
* `Last-Modified`.
* `Vary`.

**Cache-Control**

`Cache-Control` defines caching behavior.

Example:

```http
Cache-Control: public, max-age=3600
```

This allows the response to be stored by shared caches and browsers for up to 3600 seconds, subject to HTTP caching rules.

Common directives:

| Directive | Purpose |
| --- | --- |
| `public` | Allows shared caches to store the response |
| `private` | Restricts storage to private caches |
| `no-cache` | Requires validation before reuse |
| `no-store` | Prevents storing the response |
| `max-age` | Defines freshness lifetime in seconds |
| `s-maxage` | Defines freshness lifetime for shared caches |
| `must-revalidate` | Requires validation once the response becomes stale |
| `immutable` | Indicates that the resource will not change during its freshness lifetime |

**Important distinction: `no-cache` vs `no-store`**

These directives are not equivalent.

`no-cache` does not mean that the browser cannot store the response. It means the response must be validated before reuse.

`no-store` instructs caches not to store the response.

Example:

```http
Cache-Control: no-cache
```

The browser may store the response but must validate it before reusing it.

```http
Cache-Control: no-store
```

The response should not be stored by caches.

**Expires**

`Expires` specifies an absolute date and time after which a response is considered stale.

Example:

```http
Expires: Wed, 25 Nov 2026 10:00:00 GMT
```

`Cache-Control: max-age` generally takes precedence when both are present.

# 🗁 Cache Validation with ETag

An ETag is an HTTP response header containing an identifier for a particular version of a resource.

Example response:

```http
HTTP/1.1 200 OK
ETag: "product-v1"
Cache-Control: no-cache
```

When the browser requests the resource again, it can send:

```http
GET /api/products HTTP/1.1
If-None-Match: "product-v1"
```

If the resource has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
ETag: "product-v1"
```

The browser reuses its stored response body.

If the resource has changed, the server returns a new response, usually with status `200 OK` and a new ETag.

This process is called conditional request validation.

**Advantages:**

* Avoids retransmitting unchanged response bodies.
* Reduces bandwidth consumption.
* Keeps cached resources synchronized with the server.
* Works well for resources that change occasionally.

# 🗁 Cache Validation with Last-Modified

`Last-Modified` indicates when a resource was last modified.

Example response:

```http
Last-Modified: Tue, 20 Oct 2026 08:00:00 GMT
```

A subsequent request may include:

```http
If-Modified-Since: Tue, 20 Oct 2026 08:00:00 GMT
```

If the resource has not changed, the server can return:

```http
HTTP/1.1 304 Not Modified
```

Otherwise, the server returns the updated resource.

ETags generally provide more precise validation than modification timestamps, although both mechanisms are useful.

# 🗁 Public vs Private Caching

HTTP caches can be categorized according to where they operate.

**Private cache**

A private cache belongs to an individual user, typically the browser.

Example:

```http
Cache-Control: private, max-age=600
```

This allows the browser to cache the response for ten minutes but prevents shared caches from storing it.

**Shared cache**

A shared cache serves multiple users.

Examples:

* Reverse proxies.
* CDN edge caches.
* Gateway caches.

Example:

```http
Cache-Control: public, max-age=300, s-maxage=3600
```

Here:

* Browser freshness lifetime: 300 seconds.
* Shared cache freshness lifetime: 3600 seconds.

The `s-maxage` directive overrides `max-age` for shared caches.

Private or personalized responses should use an appropriate caching policy to prevent unintended sharing between users.

# 🗁 CDN Caching

A Content Delivery Network (CDN) stores resources across geographically distributed servers.

When users request a resource, the CDN may serve it from a nearby edge location.

Example:

```text
                 Origin Server
                       |
                       |
                CDN Network
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Edge A       Edge B       Edge C
          |            |            |
          v            v            v
       Users        Users        Users
```

CDN caching is particularly useful for:

* Images.
* Videos.
* CSS.
* JavaScript.
* Fonts.
* Public API responses.

**CDN cache hit**

The CDN already has a fresh copy of the requested resource.

The CDN serves the cached response without contacting the origin.

**CDN cache miss**

The CDN does not have a reusable response.

It retrieves the resource from the origin and may cache it for future requests.

**CDN cache invalidation**

When a resource changes, the CDN may need to:

* Purge a specific URL.
* Purge a group of resources.
* Wait for the configured cache lifetime.
* Use versioned URLs.

Versioned asset filenames are often more reliable than repeatedly purging static resources.

# 🗁 Service Worker Caching

A Service Worker is a JavaScript worker that can intercept certain network requests and provide custom caching behavior.

It operates separately from the main browser thread.

Service Workers are commonly used for:

* Offline functionality.
* Progressive Web Applications.
* Custom resource caching.
* Network fallback strategies.
* Background synchronization.

A Service Worker requires a secure context, generally HTTPS, with localhost treated as a secure context for development.

**Registering a Service Worker**

```javascript
if ("serviceWorker" in navigator) {
  window.addEventListener("load", async () => {
    try {
      await navigator.serviceWorker.register("/sw.js");
      console.log("Service Worker registered");
    } catch (error) {
      console.error("Service Worker registration failed:", error);
    }
  });
}
```

**Creating a basic Service Worker**

```javascript
const CACHE_NAME = "app-cache-v1";

const STATIC_ASSETS = [
  "/",
  "/index.html",
  "/styles.css",
  "/app.js",
];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(STATIC_ASSETS);
    })
  );
});

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name))
      );
    })
  );
});

self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") {
    return;
  }

  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      return cachedResponse || fetch(event.request);
    })
  );
});
```

This example demonstrates basic precaching and cache-first request handling.

A production implementation should carefully handle:

* Navigation requests.
* Cache misses.
* Failed network requests.
* Runtime caching.
* Cache versioning.
* Updates.
* Authentication and private resources.

# 🗁 Service Worker Caching Strategies

Different resources require different caching strategies.

**Cache First**

The application checks the cache before requesting the network.

```text
Request
   |
   v
Check Cache
   |
   +---- Found ----> Return Cached Response
   |
   +---- Missing --> Network Request
```

Suitable for:

* Versioned static assets.
* Logos.
* Fonts.
* Images that rarely change.

Advantages:

* Fast response when cached.
* Reduces network requests.

Disadvantages:

* May serve outdated content if invalidation is poorly managed.

**Network First**

The application tries the network before using the cache.

```text
Request
   |
   v
Network Request
   |
   +---- Success ----> Return Network Response
   |
   +---- Failure ----> Return Cached Response
```

Suitable for:

* Frequently updated content.
* News feeds.
* Data that should remain reasonably fresh.

Advantages:

* Prefers current data.
* Provides offline fallback.

Disadvantages:

* Depends on network response time.
* May be slower than cache-first.

**Stale While Revalidate**

The application immediately returns a cached response while requesting an updated version in the background.

```text
Request
   |
   v
Check Cache
   |
   +---- Found ----> Return Cached Response
   |                       |
   |                       v
   |                 Fetch Update
   |                       |
   |                       v
   |                 Update Cache
   |
   +---- Missing ----------> Network Request
```

Suitable for:

* Avatars.
* Public content.
* Frequently accessed resources where slightly stale data is acceptable.

Advantages:

* Fast response.
* Background updates.
* Good user experience for suitable content.

Disadvantages:

* The first response may be outdated.
* Cache updates require careful error handling.

**Network Only**

Always use the network without serving a cached response.

Suitable for:

* Operations that must reach the server.
* Requests that should not be fulfilled from cached data.

**Cache Only**

Use only an existing cached resource.

Suitable for:

* Controlled offline experiences.
* Resources that are guaranteed to be precached.

# 🗁 Application-Level Caching

Applications can cache data in memory or persistent browser storage.

Common browser storage mechanisms include:

* JavaScript variables.
* React state.
* `sessionStorage`.
* `localStorage`.
* IndexedDB.
* Cache API.

Each has different capabilities.

| Storage | Lifetime | Typical use |
| --- | --- | --- |
| In-memory cache | Until page or application context is discarded | Temporary data |
| sessionStorage | Current tab session | Temporary session-specific data |
| localStorage | Across browser sessions | Small persistent preferences |
| IndexedDB | Across browser sessions | Larger structured datasets |
| Cache API | According to application policy | HTTP request and response caching |

Do not treat these storage mechanisms as interchangeable.

For example, `localStorage` stores strings, while IndexedDB supports structured data and larger datasets.

# 🗁 React Data Caching

React applications frequently retrieve data from APIs.

Without caching, components may repeatedly request the same data.

Example without a dedicated cache:

```jsx
import { useEffect, useState } from "react";

export default function Products() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    async function loadProducts() {
      const response = await fetch("/api/products");
      const data = await response.json();

      setProducts(data);
    }

    loadProducts();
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

This component does not implement application-level request deduplication or a reusable server-state cache.

A data-fetching library can provide caching, request deduplication, background updates, and invalidation.

# 🗁 TanStack Query Caching

TanStack Query is a popular library for managing asynchronous server state.

Install:

```bash
npm install @tanstack/react-query
```

Configure the provider:

```jsx
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

const queryClient = new QueryClient();

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Products />
    </QueryClientProvider>
  );
}
```

Fetch and cache data:

```jsx
import { useQuery } from "@tanstack/react-query";

async function fetchProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}

export default function Products() {
  const {
    data,
    isPending,
    isError,
    error,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
    staleTime: 60_000,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <ul>
      {data.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Important concepts:

**Query key**

Identifies cached data.

```javascript
queryKey: ["products"]
```

Different query keys represent different cached queries.

**staleTime**

Defines how long data is considered fresh.

```javascript
staleTime: 60_000
```

Here, data is considered fresh for 60 seconds.

**gcTime**

Defines how long inactive query data remains in memory before garbage collection.

```javascript
gcTime: 300_000
```

Here, inactive data can remain cached for five minutes.

**Invalidation**

Marks matching cached queries as stale and can trigger refetching for active observers.

```javascript
queryClient.invalidateQueries({
  queryKey: ["products"],
});
```

**Important:** `staleTime` and `gcTime` control TanStack Query's client-side cache behavior. They are not equivalent to HTTP cache headers or server-side caching policies.

# 🗁 Cache Invalidation in React

When data changes, related cached data may become outdated.

For example, after creating a product, the cached product list should be refreshed.

Example:

```jsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

function CreateProduct() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (product) => {
      const response = await fetch("/api/products", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(product),
      });

      if (!response.ok) {
        throw new Error("Failed to create product");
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
          name: "Mechanical Keyboard",
        })
      }
    >
      Create Product
    </button>
  );
}
```

The mutation creates a product and invalidates the product-list query after success.

This ensures active consumers can retrieve updated data.

# 🗁 Next.js Caching

Next.js provides several caching mechanisms, particularly for applications using the App Router.

These mechanisms have different purposes and should not be confused with browser caching.

Important concepts include:

* Request memoization.
* Data caching.
* Full Route Cache.
* Router Cache.
* HTTP caching.
* CDN caching.

Their behavior depends on the Next.js version and configuration.

**Request Memoization**

Request memoization can deduplicate identical `GET` fetch requests made during the same server render.

For example:

```jsx
async function getProduct(id) {
  const response = await fetch(
    `https://api.example.com/products/${id}`
  );

  if (!response.ok) {
    throw new Error("Failed to fetch product");
  }

  return response.json();
}
```

If identical supported requests occur within the same render, Next.js can reuse the result instead of performing duplicate work.

Request memoization is different from persistent data caching.

**Data Cache**

The Data Cache stores eligible server-side data across requests according to the configured caching behavior.

In modern Next.js versions, ordinary `fetch` requests are not persistently cached by default unless caching is explicitly configured or another caching mechanism applies.

Example:

```jsx
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "force-cache",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

The `force-cache` option requests cache reuse according to Next.js caching behavior.

For data that should be fetched without using the persistent Data Cache:

```jsx
const response = await fetch(
  "https://api.example.com/products",
  {
    cache: "no-store",
  }
);
```

**Revalidation**

Revalidation refreshes cached data.

Time-based revalidation:

```jsx
const response = await fetch(
  "https://api.example.com/products",
  {
    next: {
      revalidate: 60,
    },
  }
);
```

This configures a 60-second revalidation interval for the eligible cached request.

Tag-based revalidation:

```jsx
const response = await fetch(
  "https://api.example.com/products",
  {
    next: {
      tags: ["products"],
    },
  }
);
```

A Server Function or Route Handler can invalidate the associated tag.

```jsx
"use server";

import { revalidateTag } from "next/cache";

export async function refreshProducts() {
  revalidateTag("products", "max");
}
```

The `"max"` profile uses stale-while-revalidate behavior: stale data may be served while fresh data is obtained.

In a Server Action where immediate expiration is required, `updateTag("products")` is another option in supported Next.js versions.

**Full Route Cache**

The Full Route Cache stores eligible rendered route output on the server.

It is primarily associated with statically rendered routes.

Dynamic rendering and other route configuration choices affect whether a route is eligible.

**Router Cache**

The Router Cache stores route segments on the client to support faster navigation.

It is separate from the browser's HTTP cache and the server-side Data Cache.

**Cache Components**

Newer Next.js configurations may support Cache Components through directives and APIs such as:

* `"use cache"`.
* `cacheLife`.
* `cacheTag`.

These features have configuration and version requirements. They should not be mixed indiscriminately with older caching examples.

# 🗁 Cache Invalidation Strategies

Different applications require different invalidation approaches.

**Time-based expiration**

Cache entries expire after a configured duration.

Example:

```text
Cache Lifetime: 300 seconds
```

Suitable for:

* Public product catalogs.
* Frequently updated content.
* Data that tolerates a bounded period of staleness.

**Manual invalidation**

The application explicitly invalidates a cache entry when data changes.

Suitable for:

* Product updates.
* Profile changes.
* Administrative actions.

**Versioned resources**

Generate a new URL whenever a static asset changes.

Example:

```text
app.abc123.js
app.xyz789.js
```

The browser treats different URLs as different resources.

Suitable for:

* JavaScript bundles.
* CSS files.
* Images.
* Fonts.

**Tag-based invalidation**

Group related cached resources under tags and invalidate them together.

Suitable for:

* Product categories.
* Blog collections.
* User-related application data.

# 🗁 Cache Busting

Cache busting is a technique for ensuring that updated resources are not mistakenly replaced by older cached versions.

A common method is filename hashing.

Example:

```text
main.8a2f91.js
main.4bd731.js
```

When the file content changes, its generated filename changes.

This allows long-lived caching without serving outdated versions.

Another method is query-string versioning:

```text
styles.css?v=2
```

However, fingerprinted filenames are generally a stronger approach for production build assets because they provide explicit content-based versioning.

# 🗁 Caching Security Considerations

Caching can introduce security and privacy problems if sensitive data is stored or shared incorrectly.

Important considerations:

**Personalized responses**

Responses containing private user information should not accidentally be stored in a shared cache.

**Authentication**

Do not assume that a cached response is safe merely because a request includes an authentication header.

**Sensitive browser storage**

Avoid storing highly sensitive credentials or session secrets in JavaScript-accessible storage.

**Cache isolation**

Ensure that cached data belonging to one user cannot be reused for another user.

**Service Worker scope**

A Service Worker can intercept requests within its scope. Keep its scope and caching rules appropriately restricted.

**Authorization checks**

Caching does not replace server-side authentication and authorization.

Every protected operation must enforce access controls independently of the cache.

# 🗁 Common Caching Mistakes

**Caching everything indefinitely**

Frequently changing data can become outdated.

Use suitable expiration and invalidation strategies.

**Using no-cache when no storage is required**

`no-cache` permits storage but requires validation.

Use `no-store` when responses must not be stored.

**Confusing browser caching with application caching**

HTTP caching and React query caching are separate systems.

Configure each according to its responsibility.

**Ignoring cache invalidation**

A successful update can leave stale data in other parts of the application.

Invalidate or update related cache entries.

**Caching private responses publicly**

Shared caches can expose personalized data if response policies are incorrect.

Use suitable private caching policies.

**Using excessive cache invalidation**

Purging every resource after every update can eliminate caching benefits.

Invalidate only the affected resources.

**Ignoring versioned assets**

Long-lived cached assets without versioning can leave users running outdated application code.

Use fingerprinted filenames.

**Using Service Worker caching without an update strategy**

Old cached assets may remain available after deployment.

Implement cache versioning and controlled cleanup.

**Assuming every Next.js fetch is cached**

Caching defaults and behavior vary across framework versions and configurations.

Configure and verify the intended behavior explicitly.

# 🗁 Best Practices

* Choose a caching strategy for each resource type.
* Use HTTP cache headers intentionally.
* Prefer fingerprinted filenames for static assets.
* Use long-lived caching for immutable, versioned resources.
* Use conditional requests for resources that need validation.
* Configure CDN caching for suitable public resources.
* Use Service Workers when offline or custom caching behavior is required.
* Use a server-state library for complex client-side data caching.
* Understand the difference between fresh data and cached data.
* Invalidate related resources after mutations.
* Avoid publicly caching private or personalized responses.
* Test cache behavior after production deployments.
* Inspect caching headers in browser developer tools.
* Verify the actual caching behavior of the deployed application.

# 🗁 Practical Exercises

**Exercise: Inspect browser caching**

Create a webpage with:

* One CSS file.
* One JavaScript file.
* One image.
* One font.

Configure caching headers on the server.

Open Chrome DevTools and inspect:

* Response headers.
* Cache status.
* Transfer sizes.
* Network requests after reloading.

**Exercise: Implement ETag validation**

Create a small HTTP endpoint that returns a resource with an ETag.

Implement conditional requests using `If-None-Match`.

Verify that unchanged resources return `304 Not Modified`.

**Exercise: Configure Service Worker caching**

Create a basic Service Worker.

* Precache application assets.
* Implement cache-first behavior.
* Add a network fallback.
* Update the cache version.
* Remove outdated caches.

Test the application while offline.

**Exercise: Implement TanStack Query**

Create a React application with a product API.

* Fetch products with `useQuery`.
* Configure `staleTime`.
* Configure `gcTime`.
* Create a product using `useMutation`.
* Invalidate the product query after successful creation.

Observe how repeated requests behave.

**Exercise: Implement Next.js revalidation**

Create a Next.js application with a product listing.

* Fetch products using an explicitly configured caching strategy.
* Add a cache tag.
* Update a product through a Server Action.
* Revalidate the associated tag.
* Verify the updated data.

**Exercise: Compare caching strategies**

Test the following approaches:

* Cache First.
* Network First.
* Stale While Revalidate.
* Network Only.

Compare response times, network requests, and offline behavior.

# 🗁 Key Takeaways

* Caching stores reusable resources and data to reduce repeated work.
* Browser, HTTP, CDN, Service Worker, and application caches operate at different layers.
* `Cache-Control` defines important HTTP caching policies.
* `ETag` and `Last-Modified` support conditional validation.
* `304 Not Modified` allows browsers to reuse stored response bodies.
* CDN caching reduces repeated requests to origin servers.
* Service Workers support custom caching and offline experiences.
* Cache First, Network First, and Stale While Revalidate serve different requirements.
* TanStack Query provides client-side server-state caching.
* Next.js has multiple caching mechanisms with version-dependent behavior.
* Cache invalidation is essential when application data changes.
* Versioned filenames help prevent outdated static assets.
* Cache policies must account for privacy, authentication, and authorization.
