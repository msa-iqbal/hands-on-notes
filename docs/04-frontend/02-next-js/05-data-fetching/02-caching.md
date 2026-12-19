# Caching in Next.js

Caching is a technique used to store previously retrieved or generated data so that it can be reused instead of performing the same expensive operation repeatedly.

In Next.js, caching improves application performance by reducing unnecessary network requests, database queries, server processing, and rendering work.

The App Router provides several caching mechanisms that operate at different stages of an application's lifecycle.

Understanding these mechanisms is important because caching affects:

* Application performance.
* Data freshness.
* Server resource consumption.
* Database load.
* Rendering behavior.
* User experience.
* Application scalability.

# 🗁 Understanding Caching

Without caching, an application may repeatedly perform the same operation whenever a user requests a page.

For example:

```tsx
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  return response.json();
}
```

If thousands of users request the same products, the application may repeatedly contact the external API.

Caching can reduce these repeated operations by storing and reusing previously retrieved results.

**Basic caching workflow:**

```text
User requests a page
        |
        v
Application requests data
        |
        v
Is cached data available?
        |
   +----+----+
   |         |
  Yes        No
   |         |
   v         v
Return     Fetch from
cached     data source
data         |
   |         v
   |      Store result
   |      if caching
   |      is enabled
   |         |
   +----+----+
        |
        v
    Render page
```

# 🗁 Caching in the Next.js App Router

Next.js provides multiple caching mechanisms.

The main concepts include:

* **Request Memoization:** Deduplicates identical `fetch` requests during a single server render.
* **Data Cache:** Stores data fetched through Next.js caching mechanisms for reuse across requests.
* **Full Route Cache:** Stores eligible rendered route output, including the HTML and React Server Component payload.
* **Router Cache:** Stores previously visited or prefetched route segments in the browser.

These mechanisms have different responsibilities and lifetimes.

| Mechanism | Purpose | Location |
| --- | --- | --- |
| Request Memoization | Deduplicates identical requests during rendering | Server render |
| Data Cache | Reuses cached data across requests | Server |
| Full Route Cache | Reuses rendered route output | Server |
| Router Cache | Reuses previously fetched route segments | Browser |

The distinction matters because invalidating one cache does not necessarily mean every other cache is invalidated in the same way.

# 🗁 Request Memoization

Request Memoization prevents identical `fetch` requests from executing repeatedly during a single React server render.

Consider a page that retrieves the same user in multiple components.

```tsx
async function getUser() {
  const response = await fetch(
    "https://api.example.com/users/1"
  );

  return response.json();
}
```

Two Server Components may call the same function:

```tsx
async function UserProfile() {
  const user = await getUser();

  return <h2>{user.name}</h2>;
}
```

```tsx
async function UserDetails() {
  const user = await getUser();

  return <p>{user.email}</p>;
}
```

During the same server render, identical `GET` fetch requests can be memoized so that React reuses the result.

**Important characteristics:**

* It operates within a single render lifecycle.
* It avoids duplicate identical fetch operations.
* It does not provide persistent caching across separate user requests.
* It is distinct from the persistent Next.js Data Cache.
* It applies to eligible `fetch` requests, not automatically to arbitrary database calls.

For database queries, use an appropriate caching strategy when deduplication or persistent reuse is required.

# 🗁 The Data Cache

The Data Cache stores data retrieved through Next.js caching mechanisms.

Unlike request memoization, the Data Cache can persist across separate incoming requests and deployments, depending on the runtime and cache infrastructure.

In modern Next.js, `fetch` requests are not cached by default.

You can explicitly enable caching when the data does not need to be refreshed on every request.

**Example: Cache API data**

```tsx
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

The `force-cache` option opts into the Next.js Data Cache.

Repeated requests can reuse the cached result instead of retrieving the data from the external API every time.

**Example: Do not cache API data**

```tsx
async function getOrders() {
  const response = await fetch(
    "https://api.example.com/orders",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch orders");
  }

  return response.json();
}
```

The `no-store` option opts out of the Data Cache and requests fresh data.

This is useful for information that must reflect the latest state, such as frequently changing account information.

# 🗁 Choosing a Caching Strategy

Different types of data require different caching strategies.

| Data | Suggested strategy |
| --- | --- |
| Public product catalog | Cache |
| Blog articles | Cache with revalidation |
| Documentation pages | Cache |
| Public categories | Cache |
| User-specific orders | Usually uncached |
| Account balance | Fresh data |
| Frequently changing inventory | Revalidate or fetch fresh |
| Static configuration | Cache |

The correct strategy depends on how frequently the underlying data changes and how important immediate freshness is.

Do not cache everything indiscriminately.

# 🗁 Time-Based Revalidation

Time-based revalidation allows cached data to be reused for a specified period before it becomes eligible for revalidation.

Next.js supports this through the `next.revalidate` option.

**Example: Revalidate every hour**

```tsx
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      next: {
        revalidate: 3600,
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

The value `3600` represents seconds.

This configures the data to be revalidated after one hour.

**Common revalidation intervals:**

| Interval | Seconds | Suitable data |
| --- | ---: | --- |
| 1 minute | 60 | Frequently updated public data |
| 5 minutes | 300 | Product inventory |
| 15 minutes | 900 | Dashboard summaries |
| 1 hour | 3600 | Product catalogs |
| 24 hours | 86400 | Articles and documentation |

Time-based revalidation does not mean that a request will execute at the exact moment the interval expires.

The framework can serve stale cached data while triggering revalidation according to its caching behavior.

# 🗁 Cache Tags

Cache tags allow related cached data to be grouped logically.

They are useful when a specific operation needs to invalidate cached data without affecting unrelated entries.

**Example: Assigning a cache tag**

```tsx
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "force-cache",
      next: {
        tags: ["products"],
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

The cached response is associated with the `products` tag.

You can associate multiple tags with a request:

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    cache: "force-cache",
    next: {
      tags: ["products", "catalog"],
    },
  }
);
```

Now the cached entry is associated with both tags.

Cache tags are particularly useful for applications containing related resources such as:

* Products.
* Categories.
* Blog posts.
* User profiles.
* Dashboard statistics.

Detailed cache invalidation workflows are covered in the revalidation document.

# 🗁 The Full Route Cache

The Full Route Cache stores eligible rendered route output on the server.

For an eligible statically rendered route, Next.js can cache:

* HTML generated for the route.
* React Server Component payload.

This allows subsequent requests to reuse previously generated output instead of rendering the route again.

**Example: Static page**

```tsx
// app/about/page.tsx

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Welcome to our application.</p>
    </main>
  );
}
```

This page does not depend on request-specific information or uncached data.

It is eligible for static rendering and Full Route Cache behavior.

**Example: Dynamic data**

```tsx
// app/profile/page.tsx

import { cookies } from "next/headers";

export default async function ProfilePage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  return (
    <main>
      <h1>Profile</h1>
      <p>
        Session: {session ? "Available" : "Unavailable"}
      </p>
    </main>
  );
}
```

Using request-specific information such as cookies can make a route dynamically rendered.

Dynamic rendering means the route output is generated for the incoming request rather than reused as a single static Full Route Cache entry.

**Important distinction:** Dynamic rendering does not automatically mean every data request is uncached. Data caching and route rendering are separate mechanisms.

# 🗁 The Router Cache

The Router Cache stores previously fetched React Server Component route segments in the browser.

It is used by the Next.js App Router to make navigation between routes faster.

For example:

```text
User visits /products
        |
        v
Next.js loads route data
        |
        v
Router Cache stores eligible segments
        |
        v
User visits /about
        |
        v
User navigates back to /products
        |
        v
Previously cached route data
may be reused
```

The Router Cache can improve:

* Client-side navigation.
* Back and forward navigation.
* Prefetched navigation.
* Perceived application responsiveness.

**Important characteristics:**

* It exists on the client.
* It stores route-segment data rather than replacing the server Data Cache.
* Its lifetime and reuse behavior depend on the route, navigation, and current Next.js version.
* It can be affected by navigation, refreshes, and server-side cache invalidation mechanisms.

Do not confuse browser-side Router Cache behavior with server-side Data Cache behavior.

# 🗁 Caching with Direct Database Queries

The Next.js Data Cache is closely integrated with the extended `fetch` API.

Direct database queries do not automatically become entries in the Data Cache.

For example:

```tsx
import { prisma } from "@/lib/prisma";

export async function getProducts() {
  return prisma.product.findMany();
}
```

This database query executes whenever the function is called, unless another caching mechanism is used.

For reusable caching around database operations, Next.js provides the `use cache` directive in supported versions and configurations.

**Example using `use cache`:**

```tsx
import { cacheLife, cacheTag } from "next/cache";

export async function getProducts() {
  "use cache";

  cacheLife("hours");
  cacheTag("products");

  return prisma.product.findMany({
    orderBy: {
      createdAt: "desc",
    },
  });
}
```

This example uses the Cache Components caching model available in modern Next.js versions.

The `use cache` directive marks the function for caching, while:

* `cacheLife()` defines the cache lifetime profile.
* `cacheTag()` associates a tag with the cached result.

**Important:** The `use cache` model depends on the Next.js version and Cache Components configuration. Follow the configuration and API documentation for the version used by your project. Do not assume this directive is interchangeable with ordinary `fetch` caching.

# 🗁 Cache Components and the use cache Directive

Modern Next.js introduces Cache Components as a more explicit caching model.

With Cache Components enabled, developers can use the `use cache` directive to define reusable cached functions and components.

Example:

```tsx
async function getCachedProducts() {
  "use cache";

  return [
    {
      id: 1,
      name: "Keyboard",
    },
    {
      id: 2,
      name: "Mouse",
    },
  ];
}
```

A component can use the cached function:

```tsx
export default async function ProductsPage() {
  const products = await getCachedProducts();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </main>
  );
}
```

The Cache Components model provides more control over which functions and components are cached.

It is important to distinguish this model from the traditional Data Cache and Full Route Cache concepts.

When working with a project that has Cache Components enabled, follow its caching rules rather than assuming every traditional caching example behaves identically.

# 🗁 Caching and Dynamic Rendering

Caching and rendering are related but separate concepts.

A route can use dynamic rendering while still consuming cached data.

For example:

```tsx
import { cookies } from "next/headers";

async function getPublicProducts() {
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

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  const products = await getPublicProducts();

  return (
    <main>
      <h1>Dashboard</h1>

      <p>
        Session: {session ? "Authenticated" : "Guest"}
      </p>

      <p>Products: {products.length}</p>
    </main>
  );
}
```

The route uses request-specific cookie information, while the public product request explicitly opts into the Data Cache.

This separation makes it possible to build personalized applications without unnecessarily fetching the same public data for every request.

# 🗁 Common Caching Mistakes

**Assuming every fetch request is cached**

Modern Next.js versions do not cache `fetch` requests by default.

Configure caching explicitly when required.

**Using force-cache for sensitive user-specific data**

Caching user-specific information without carefully considering identity and isolation can expose data to unintended users.

Choose an appropriate strategy for private data.

**Confusing request memoization with persistent caching**

Request memoization deduplicates eligible requests during a render.

The Data Cache stores data for reuse across requests.

They solve different problems.

**Assuming dynamic rendering disables all data caching**

A dynamically rendered route can still use explicitly cached data.

**Assuming database queries are automatically cached**

Direct database access does not automatically use the Next.js Data Cache.

Use an appropriate caching strategy for database operations.

**Caching data without considering invalidation**

Cached data can become outdated.

Design a strategy for refreshing or invalidating cached entries when the underlying data changes.

**Using excessive cache lifetimes**

Long-lived cached data can create stale user experiences when the underlying information changes frequently.

Choose cache lifetimes based on business requirements.

# 🗁 Best Practices

* Understand the difference between the four major caching mechanisms.
* Explicitly configure `fetch` caching when the application requires it.
* Use `force-cache` for reusable data that can tolerate caching.
* Use `no-store` when fresh request-time data is required.
* Use time-based revalidation for data that changes periodically.
* Use cache tags to organize related cached resources.
* Avoid caching sensitive information without a carefully designed isolation strategy.
* Remember that direct database queries are not automatically Data Cache entries.
* Use the `use cache` model when supported and appropriate for your project.
* Understand how dynamic rendering interacts with data caching.
* Design cache invalidation alongside cache creation.
* Test caching behavior in production-like environments.

# 🗁 Practical Exercises

**Exercise: Cache an API Request**

* Create a products service function.
* Fetch products from a public API.
* Configure `cache: "force-cache"`.
* Observe how the cached response is reused.

**Exercise: Disable Data Caching**

* Create an orders service function.
* Configure `cache: "no-store"`.
* Compare its behavior with a cached request.

**Exercise: Implement Time-Based Revalidation**

* Fetch product data.
* Configure a revalidation interval of 300 seconds.
* Observe how the cached data is refreshed.

**Exercise: Add Cache Tags**

* Add a `products` tag to a cached API request.
* Add a `categories` tag to another request.
* Design an invalidation strategy for each resource.

**Exercise: Explore the Four Caching Mechanisms**

* Identify Request Memoization in repeated server fetches.
* Inspect Data Cache behavior.
* Explore static route output and Full Route Cache eligibility.
* Navigate between routes and observe Router Cache behavior.

**Exercise: Cache Database Queries**

* Create a database-backed service function.
* Explore the `use cache` directive in a compatible Next.js project.
* Configure a cache lifetime.
* Associate the cached result with a tag.

# 🗁 Key Takeaways

* Caching improves performance by reducing repeated operations.
* Request Memoization deduplicates eligible requests during a single render.
* The Data Cache stores reusable data across requests.
* The Full Route Cache stores eligible rendered route output.
* The Router Cache improves client-side navigation.
* Modern Next.js versions do not cache `fetch` requests by default.
* `force-cache` explicitly opts into Data Cache usage.
* `no-store` opts out of the Data Cache.
* `next.revalidate` configures time-based revalidation.
* Cache tags organize cached data for targeted invalidation.
* Direct database queries require an appropriate caching strategy.
* Cache Components provide the `use cache` directive in supported configurations.
* Caching and dynamic rendering are separate concepts.
* Every caching strategy should account for data freshness and invalidation.
