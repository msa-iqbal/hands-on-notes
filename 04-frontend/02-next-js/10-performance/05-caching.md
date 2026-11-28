# Next.js Caching

Caching is a performance technique that stores previously computed or retrieved data so that future requests can reuse it instead of repeating expensive operations.

In Next.js, caching helps reduce:

* Repeated API requests.
* Database queries.
* Server-side computation.
* Rendering time.
* Network traffic.
* Infrastructure costs.

Caching is particularly important in applications that frequently display the same data, such as product catalogs, blog posts, dashboards, documentation, and public content.

However, caching introduces a trade-off: **performance versus data freshness**. A good caching strategy improves response times without serving incorrect or unnecessarily outdated data.

# 🗁 Understanding the Next.js Caching Architecture

Next.js uses several caching mechanisms. They operate at different layers and have different lifetimes.

The main mechanisms include:

* Request memoization.
* Data Cache.
* Full Route Cache.
* Client-side Router Cache.
* Browser and CDN caching.

Understanding their differences is essential because clearing one cache does not necessarily clear the others.

# 🗁 Request Memoization

Request memoization prevents duplicate identical data requests during a single server render.

For example:

```tsx
async function getUser(id: string) {
  const response = await fetch(
    `https://api.example.com/users/${id}`
  );

  if (!response.ok) {
    throw new Error("Failed to fetch user");
  }

  return response.json();
}
```

If multiple Server Components call `getUser("123")` during the same rendering process, compatible identical GET fetch requests can be deduplicated.

```tsx
async function UserProfile() {
  const user = await getUser("123");

  return <h1>{user.name}</h1>;
}

async function UserDetails() {
  const user = await getUser("123");

  return <p>{user.email}</p>;
}
```

The framework can reuse the result of the identical request within that render.

Important characteristics:

* It applies within a rendering/request scope.
* It does not create a persistent cache across independent requests.
* It is different from the persistent Data Cache.
* It primarily applies to compatible `GET` fetch requests in the React component rendering process.

Request memoization is useful when several components need the same data during one render.

# 🗁 Data Cache

The Data Cache stores data fetched from external sources so it can be reused across requests.

In modern Next.js versions, server-side `fetch` requests are not cached by default. You must explicitly configure caching when you want persistent reuse.

**Opt into caching:**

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

The `force-cache` option allows Next.js to reuse a cached response according to its caching and revalidation configuration.

**Disable caching:**

```tsx
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

Use `no-store` when every request should retrieve fresh data.

**Configure time-based revalidation:**

```tsx
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      next: {
        revalidate: 300,
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

This configures a revalidation interval of 300 seconds.

The exact caching behavior can depend on the Next.js version, rendering mode, and cache configuration.

# 🗁 Full Route Cache

The Full Route Cache stores the rendered output of eligible routes on the server.

Instead of rendering the entire route for every request, Next.js can reuse previously generated output.

For example, a public documentation page might be rendered and cached because its content does not depend on the individual visitor.

```tsx
export default async function DocumentationPage() {
  const response = await fetch(
    "https://api.example.com/documentation",
    {
      cache: "force-cache",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch documentation");
  }

  const documentation = await response.json();

  return (
    <main>
      <h1>{documentation.title}</h1>
      <p>{documentation.content}</p>
    </main>
  );
}
```

When the route is eligible for static output, Next.js can cache the rendered result.

Important points:

* Static rendering can produce reusable route output.
* Dynamic data and request-specific APIs can affect route rendering.
* Uncached data can influence whether a route is dynamically rendered.
* Revalidation can update cached route output.
* The Full Route Cache is separate from the Data Cache.

Do not assume every route is automatically stored in this cache.

# 🗁 Client-side Router Cache

The Router Cache stores previously visited route segments in the browser's Next.js navigation system.

It helps make client-side navigation faster by reusing previously fetched and prefetched route data.

For example:

```tsx
import Link from "next/link";

export default function Navigation() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/products">Products</Link>
      <Link href="/about">About</Link>
    </nav>
  );
}
```

Next.js can prefetch eligible linked routes and reuse route segments during navigation.

The Router Cache:

* Exists on the client.
* Improves navigation performance.
* Can reuse previously fetched route information.
* Has behavior and lifetime rules that vary by Next.js version and configuration.
* Is not the same as the server-side Data Cache.

# 🗁 Browser and CDN Caching

Caching does not happen exclusively inside Next.js.

Browsers and Content Delivery Networks can also cache HTTP responses and static assets.

For example, an image response might include:

```http
Cache-Control: public, max-age=31536000, immutable
```

This instructs compatible caches to store the resource for one year.

Common directives include:

| Directive | Purpose |
| --- | --- |
| `public` | Allows shared caches to store the response |
| `private` | Restricts storage to private caches |
| `no-cache` | Requires revalidation before reuse |
| `no-store` | Prevents storing the response |
| `max-age` | Defines freshness lifetime in seconds |
| `s-maxage` | Defines freshness lifetime for shared caches |
| `immutable` | Indicates that the resource will not change during its freshness lifetime |

For example, versioned static assets are good candidates for long-lived caching:

```http
Cache-Control: public, max-age=31536000, immutable
```

Personalized account responses should generally not be stored in shared caches.

# 🗁 Choosing the Right Caching Strategy

Different types of data require different caching policies.

| Data type | Suggested strategy |
| --- | --- |
| Public documentation | Persistent caching |
| Blog articles | Persistent caching with revalidation |
| Product catalog | Persistent caching with invalidation |
| Public categories | Persistent caching |
| User profile | Request-specific or carefully isolated caching |
| Shopping cart | Fresh, user-specific data |
| Financial transactions | Fresh data with strict isolation |
| Live dashboard | Uncached or short-lived data |
| Search results | Depends on freshness and personalization requirements |

The correct strategy depends on how frequently the data changes and how quickly users must see updates.

# 🗁 Time-based Revalidation

Time-based revalidation allows cached data to be refreshed after a configured interval.

For example:

```tsx
async function getArticles() {
  const response = await fetch(
    "https://api.example.com/articles",
    {
      next: {
        revalidate: 600,
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch articles");
  }

  return response.json();
}
```

The configured interval is 600 seconds.

This is useful for content that changes occasionally but does not require immediate updates.

Examples include:

* Blog articles.
* Public product listings.
* News categories.
* Documentation.
* Public statistics.

Time-based revalidation is not necessarily a strict guarantee that every request after the interval waits for a fresh response. Depending on the cache and revalidation mechanism, stale content may be served while the cache is refreshed.

# 🗁 On-demand Revalidation

Sometimes data changes because of a user action, such as publishing an article or updating a product.

Waiting for a time-based revalidation interval may not be appropriate.

Next.js provides APIs for invalidating cached data.

**Using `revalidatePath`:**

```tsx
import { revalidatePath } from "next/cache";

export async function updateArticle() {
  // Update the article in your database.

  revalidatePath("/articles");
}
```

This invalidates cached information associated with the specified route path.

**Using `revalidateTag`:**

```tsx
import { revalidateTag } from "next/cache";

export async function getArticles() {
  const response = await fetch(
    "https://api.example.com/articles",
    {
      next: {
        tags: ["articles"],
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch articles");
  }

  return response.json();
}
```

You can associate cached data with a tag and invalidate it later:

```tsx
"use server";

import { revalidateTag } from "next/cache";

export async function refreshArticles() {
  revalidateTag("articles", "max");
}
```

The `"max"` profile uses stale-while-revalidate behavior: stale data may be served while the cache refreshes.

**Using `updateTag`:**

In supported modern Next.js versions, `updateTag` is available in Server Actions when immediate expiration and read-your-own-writes behavior are required.

```tsx
"use server";

import { updateTag } from "next/cache";

export async function updateArticle() {
  // Update the article in your database.

  updateTag("articles");
}
```

Use these APIs according to their intended semantics:

| API | Purpose |
| --- | --- |
| `revalidatePath()` | Revalidate cached route data associated with a path |
| `revalidateTag(tag, "max")` | Mark tagged data for stale-while-revalidate |
| `updateTag()` | Immediately expire tagged data from a Server Action |

The available APIs and their behavior depend on the Next.js version and caching model.

# 🗁 Caching Database Queries

Not all data access uses `fetch`.

Applications often retrieve information directly from databases using an ORM or database client.

For example:

```tsx
import { db } from "@/lib/db";

export async function getProducts() {
  return db.product.findMany({
    where: {
      published: true,
    },
  });
}
```

This database query is not automatically equivalent to a persistent Next.js Data Cache entry.

For persistent caching, modern Next.js projects can use Cache Components when enabled and supported by the project's version and configuration.

Example:

```tsx
import { cacheLife, cacheTag } from "next/cache";
import { db } from "@/lib/db";

export async function getProducts() {
  "use cache";

  cacheLife("hours");
  cacheTag("products");

  return db.product.findMany({
    where: {
      published: true,
    },
  });
}
```

Here:

* `"use cache"` marks the function for caching.
* `cacheLife()` configures the cache lifetime.
* `cacheTag()` associates the result with a tag.
* The cached result can be invalidated through supported tag invalidation APIs.

Cache Components require the appropriate Next.js configuration. Do not assume this syntax is available in every existing project.

# 🗁 Caching and Personalized Data

Personalized data requires special care.

Consider a dashboard that retrieves information for the currently authenticated user.

```tsx
async function getDashboardData(userId: string) {
  const response = await fetch(
    `https://api.example.com/users/${userId}/dashboard`,
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch dashboard");
  }

  return response.json();
}
```

Using `no-store` avoids reusing a persistent cached response for this request.

If personalized data is cached, the caching strategy must correctly isolate users and account for authorization context.

Never assume that adding a user ID to a URL alone is sufficient to make every caching configuration safe.

Consider:

* Authentication state.
* Authorization permissions.
* User-specific database records.
* Tenant or organization boundaries.
* Cache keys and cache tags.
* Shared CDN behavior.
* Sensitive response headers.

A cache configuration error can expose one user's data to another user.

# 🗁 Cache Invalidation Strategy

Cache invalidation determines when stored data should no longer be reused.

Common approaches include:

**Time-based invalidation**

Refresh data after a defined interval.

**Path-based invalidation**

Invalidate route-related cached output when a page changes.

**Tag-based invalidation**

Invalidate related cached data using a shared tag.

**Immediate expiration**

Expire relevant cached data when a write operation completes, where the API supports it.

For example, an e-commerce application might use:

```text
products
product-123
categories
category-electronics
```

Updating a product could invalidate its individual tag and the general product listing tag.

This allows related views to receive updated data without invalidating unrelated content.

# 🗁 Common Caching Mistakes

**Assuming fetch is always cached**

Modern Next.js versions do not automatically persistently cache every server-side fetch request.

**Confusing memoization with persistent caching**

Request memoization only deduplicates compatible requests within a rendering scope. It does not provide a long-lived cache across independent requests.

**Caching personalized responses publicly**

This can expose private information between users.

**Using excessively long cache lifetimes**

Users may continue seeing outdated information longer than expected.

**Invalidating the wrong cache**

Clearing a Data Cache entry does not necessarily mean every browser or CDN has discarded its copy.

**Using unnecessary `no-store`**

Disabling caching for every request can increase database load, API traffic, and server costs.

**Overusing cache invalidation**

Invalidating everything after every update can eliminate the performance benefits of caching.

**Ignoring cache tags**

A well-designed tag strategy makes targeted invalidation easier.

# 🗁 Practical Example: Cached Product Catalog

Consider an application that displays a public product catalog.

```tsx
// lib/products.ts

export async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      next: {
        revalidate: 3600,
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

Use the function in a Server Component:

```tsx
// app/products/page.tsx

import { getProducts } from "@/lib/products";

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <main>
      <h1>Products</h1>

      <ul>
        {products.map((product: {
          id: string;
          name: string;
        }) => (
          <li key={product.id}>
            {product.name}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

When an administrator updates the catalog, a Server Action can invalidate its cache:

```tsx
// app/products/actions.ts

"use server";

import { revalidateTag } from "next/cache";

export async function refreshProductCatalog() {
  // Perform the catalog update before invalidating the cache.

  revalidateTag("products", "max");
}
```

This example demonstrates:

* Explicit persistent fetch caching.
* Time-based revalidation.
* Tag-based cache organization.
* On-demand invalidation.
* Server-side data retrieval.

The actual database update or external API mutation should be implemented before invalidating the tag.

# 🗁 Debugging Caching Issues

When cached data does not behave as expected, investigate the following:

* Check whether the fetch request uses `force-cache`, `no-store`, or a revalidation option.
* Verify whether the route is statically or dynamically rendered.
* Check whether request-specific APIs influence rendering.
* Confirm that the expected cache tag or path is being invalidated.
* Verify whether a browser or CDN is serving an older response.
* Inspect response headers such as `Cache-Control`.
* Test behavior in production mode, not only development mode.
* Check the Next.js version and whether Cache Components are enabled.

Development mode can behave differently from production, so always verify caching behavior with a production build.

# 🗁 Best Practices

* Cache public and frequently reused data when appropriate.
* Use `no-store` for data that must be fetched fresh.
* Choose revalidation intervals based on actual business requirements.
* Use descriptive cache tags.
* Prefer targeted invalidation over clearing unrelated caches.
* Keep personalized data isolated between users.
* Understand the difference between server, client, browser, and CDN caches.
* Avoid caching sensitive information in shared caches.
* Monitor database queries and API request frequency.
* Test cache behavior in production-like environments.
* Document the caching policy for important application data.

# 🗁 Practical Exercises

**Exercise: Understand Cache Behavior**

* Create a Next.js page that fetches public data.
* Test the request with `cache: "force-cache"`.
* Change it to `cache: "no-store"`.
* Compare the behavior across requests.

**Exercise: Implement Time-based Revalidation**

* Fetch a list of products.
* Configure a 60-second revalidation interval.
* Observe how the data changes after the interval.

**Exercise: Implement Tag-based Invalidation**

* Add a `products` cache tag.
* Create a Server Action that updates a product.
* Use `revalidateTag()` after the update.
* Verify that the catalog receives refreshed data.

**Exercise: Compare Cache Layers**

* Investigate request memoization.
* Identify the Data Cache.
* Examine the Full Route Cache.
* Observe client-side navigation and Router Cache behavior.
* Inspect browser caching headers.

**Exercise: Protect Personalized Data**

* Build a user-specific dashboard.
* Fetch data using the authenticated user's identity.
* Ensure one user's response cannot be reused for another user.
* Verify the behavior across multiple accounts.

# 🗁 Key Takeaways

* Caching improves performance by reusing previously retrieved or generated data.
* Next.js has multiple caching mechanisms with different scopes and lifetimes.
* Request memoization is not the same as persistent caching.
* Modern Next.js fetch requests are not persistently cached by default.
* `force-cache` opts into persistent fetch caching.
* `no-store` requests fresh data without persistent caching.
* Time-based revalidation refreshes data according to a configured interval.
* `revalidatePath()` and `revalidateTag()` support targeted invalidation.
* `updateTag()` provides immediate tag expiration in supported Server Actions.
* Cache Components provide additional caching capabilities when enabled.
* Personalized data must be isolated correctly.
* A reliable caching strategy balances performance, freshness, and data security.
