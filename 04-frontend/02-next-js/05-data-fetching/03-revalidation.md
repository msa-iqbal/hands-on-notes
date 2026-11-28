# Revalidation in Next.js

Revalidation is the process of refreshing cached data when the underlying information changes or when a specified amount of time has passed.

Caching improves performance by reusing previously retrieved data. However, cached data can become outdated.

For example:

* A product's price changes.
* An administrator publishes a new article.
* A user updates their profile.
* Inventory quantities change.
* A dashboard's statistics are updated.

Revalidation helps Next.js maintain a balance between performance and data freshness.

# 🗁 Understanding Revalidation

Consider an application that caches product information.

When a user visits the products page, Next.js retrieves the products and stores the result in the Data Cache.

If an administrator updates a product, the cached information may no longer represent the current database state.

Revalidation provides mechanisms to refresh that information.

**Basic workflow:**

```text
Application requests data
          |
          v
   Is cached data valid?
          |
     +----+----+
     |         |
    Yes        No
     |         |
     v         v
 Return      Retrieve
 cached      fresh data
 data           |
     |          v
     |       Update cache
     |          |
     +----+-----+
          |
          v
      Render UI
```

Revalidation can happen through different strategies depending on the application's requirements.

# 🗁 Revalidation Strategies

Next.js supports several approaches to revalidation.

* **Time-based revalidation:** Refresh cached data after a configured time interval.
* **Path-based revalidation:** Invalidate cached data associated with a route using `revalidatePath()`.
* **Tag-based revalidation:** Invalidate cached data associated with a tag using `revalidateTag()`.
* **On-demand revalidation:** Trigger revalidation after a specific event, such as updating a database record.
* **Cache lifetime configuration:** Define how long cached functions or components should remain reusable when using Cache Components.

Each approach solves a different problem.

| Strategy | Typical use case |
| --- | --- |
| Time-based | Product catalogs and articles |
| Path-based | Refreshing a particular route |
| Tag-based | Refreshing related data |
| On-demand | Refreshing after a mutation |
| Cache lifetime | Controlling reusable cached functions |

# 🗁 Time-Based Revalidation

Time-based revalidation refreshes cached data according to a configured interval.

Use the `next.revalidate` option when fetching data with Next.js `fetch()`.

**Example: Revalidate every 60 seconds**

```tsx
// lib/products.ts

export async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      next: {
        revalidate: 60,
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

The value `60` represents seconds.

The cached data becomes eligible for revalidation after the configured interval.

**How it works:**

* The first request retrieves and caches the data.
* Subsequent requests can reuse the cached result.
* After the interval expires, a later request can trigger revalidation.
* Depending on the caching behavior, stale data may be served while fresh data is retrieved.
* Once refreshed, subsequent requests can use the updated result.

Time-based revalidation is useful when data changes periodically but does not need to be refreshed after every update.

# 🗁 Choosing Revalidation Intervals

Different resources require different refresh intervals.

| Resource | Example interval |
| --- | ---: |
| Product catalog | 300 seconds |
| Blog articles | 3600 seconds |
| Documentation | 86400 seconds |
| Public categories | 1800 seconds |
| Frequently changing inventory | 30–60 seconds |

These are starting points, not universal rules.

Choose intervals according to:

* How frequently the data changes.
* How quickly users need to see updates.
* The cost of retrieving fresh data.
* The performance requirements of the application.
* The business impact of displaying stale information.

# 🗁 Path-Based Revalidation

Path-based revalidation invalidates cached data associated with a specific route.

Next.js provides the `revalidatePath()` function from `next/cache`.

**Example: Revalidate the products page**

```tsx
// app/actions/product.ts

"use server";

import { revalidatePath } from "next/cache";

export async function refreshProducts() {
  revalidatePath("/products");
}
```

Calling `refreshProducts()` invalidates the relevant cached route data for `/products`.

When the route is requested again, Next.js can regenerate the necessary data and route output.

**Revalidating a dynamic route:**

```tsx
"use server";

import { revalidatePath } from "next/cache";

export async function refreshProduct(productId: string) {
  revalidatePath(`/products/${productId}`);
}
```

This is useful when an individual product page needs to be refreshed after an update.

**Revalidating a layout:**

```tsx
"use server";

import { revalidatePath } from "next/cache";

export async function refreshProductSection() {
  revalidatePath("/products", "layout");
}
```

The second argument controls the scope:

* `"page"` targets the page at the specified path.
* `"layout"` targets the layout and its descendant routes.

When omitted, the default type is `"page"`.

Path-based revalidation is useful when you know which route needs refreshing.

# 🗁 Tag-Based Revalidation

Tag-based revalidation invalidates cached data associated with a specific tag.

It is especially useful when the same data appears on multiple pages.

For example, product information may appear on:

* `/products`
* `/products/keyboard`
* `/dashboard`
* `/categories/electronics`

Instead of invalidating every route separately, associate the relevant data with a shared tag.

**Step: Assign a cache tag**

```tsx
// lib/products.ts

export async function getProducts() {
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

**Step: Revalidate the tag**

```tsx
// app/actions/product.ts

"use server";

import { revalidateTag } from "next/cache";

export async function refreshProducts() {
  revalidateTag("products", "max");
}
```

In modern Next.js, `revalidateTag()` accepts a cache-life profile as its second argument.

The `"max"` profile uses stale-while-revalidate behavior:

* Existing stale data can be served.
* Next.js marks the tagged data for revalidation.
* Fresh data is retrieved when needed.

This is useful when immediate consistency is not required.

**Important:** `revalidateTag()` invalidates matching tagged cache entries. It does not mean every route or every unrelated cache entry is cleared.

# 🗁 Immediate Revalidation with updateTag

For workflows that require the user to see their own changes immediately, modern Next.js provides `updateTag()`.

`updateTag()` is designed for Server Actions.

**Example:**

```tsx
// app/actions/product.ts

"use server";

import { updateTag } from "next/cache";
import { prisma } from "@/lib/prisma";

export async function updateProduct(
  productId: string,
  name: string
) {
  await prisma.product.update({
    where: {
      id: productId,
    },
    data: {
      name,
    },
  });

  updateTag("products");
}
```

The operation updates the database and immediately expires the matching tagged cache entry.

The next request that needs that data waits for fresh data instead of relying on the previous cached result.

**When to use it:**

* A user updates their profile.
* A user edits a product.
* A user changes an account setting.
* An application requires read-your-own-writes behavior.

`updateTag()` is specifically intended for Server Actions and should not be treated as a replacement for every use of `revalidateTag()`.

# 🗁 Revalidation with Server Actions

Server Actions can update application data and trigger cache revalidation in the same operation.

This creates a convenient workflow for forms and mutations.

**Example: Updating a product**

```tsx
// app/actions/product.ts

"use server";

import { revalidatePath } from "next/cache";
import { prisma } from "@/lib/prisma";

export async function updateProduct(
  productId: string,
  formData: FormData
) {
  const name = formData.get("name");

  if (typeof name !== "string" || !name.trim()) {
    throw new Error("Product name is required");
  }

  await prisma.product.update({
    where: {
      id: productId,
    },
    data: {
      name: name.trim(),
    },
  });

  revalidatePath("/products");
  revalidatePath(`/products/${productId}`);
}
```

**Example: Using the Server Action**

```tsx
// app/products/edit-product-form.tsx

"use client";

import { updateProduct } from "@/app/actions/product";

type EditProductFormProps = {
  productId: string;
  name: string;
};

export default function EditProductForm({
  productId,
  name,
}: EditProductFormProps) {
  const action = updateProduct.bind(null, productId);

  return (
    <form action={action}>
      <input
        type="text"
        name="name"
        defaultValue={name}
        required
      />

      <button type="submit">
        Update Product
      </button>
    </form>
  );
}
```

**Workflow:**

* The user submits the form.
* The Server Action receives the form data.
* The server validates the input.
* The database record is updated.
* Relevant cached paths are invalidated.
* Subsequent requests can render the updated information.

For production applications, also perform authorization checks and validate the product identifier before modifying the database.

# 🗁 Revalidation with Route Handlers

Route Handlers can also trigger cache revalidation.

This is useful when an external system updates application data.

Examples include:

* A CMS publishing a new article.
* An external inventory system updating products.
* A payment provider notifying your application.
* A third-party service sending a webhook.

**Example: Revalidation endpoint**

```tsx
// app/api/revalidate/route.ts

import { revalidateTag } from "next/cache";
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const secret = request.headers.get("x-webhook-secret");

  if (secret !== process.env.WEBHOOK_SECRET) {
    return NextResponse.json(
      { message: "Unauthorized" },
      { status: 401 }
    );
  }

  revalidateTag("products", "max");

  return NextResponse.json({
    revalidated: true,
  });
}
```

An external service can send a POST request to this endpoint after updating product information.

**Security considerations:**

* Protect the endpoint with a secret or another authentication mechanism.
* Validate incoming webhook payloads.
* Verify webhook signatures when the provider supports them.
* Never expose webhook secrets to browser code.
* Avoid allowing unauthenticated users to invalidate arbitrary cached resources.

# 🗁 Revalidation with Cache Components

When Cache Components are enabled, cached functions can use cache lifetime and tag APIs.

For example:

```tsx
// lib/products.ts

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

The function uses:

* `use cache` to mark the function for caching.
* `cacheLife()` to define its cache lifetime.
* `cacheTag()` to associate the cached result with a tag.

A Server Action can invalidate the tagged data:

```tsx
"use server";

import { updateTag } from "next/cache";

export async function refreshProductData() {
  updateTag("products");
}
```

Cache Components are a distinct caching model. Their APIs and configuration should be used according to the Next.js version and project configuration.

# 🗁 Revalidating Data from Multiple Sources

A single business operation may affect several resources.

For example, updating a product can affect:

* The product details page.
* The product catalog.
* Category listings.
* Dashboard statistics.

You can associate multiple tags with cached requests.

```tsx
async function getProduct(productId: string) {
  const response = await fetch(
    `https://api.example.com/products/${productId}`,
    {
      cache: "force-cache",
      next: {
        tags: [
          "products",
          `product-${productId}`,
        ],
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch product");
  }

  return response.json();
}
```

After an update, invalidate the relevant tags:

```tsx
"use server";

import { updateTag } from "next/cache";

export async function refreshProduct(productId: string) {
  updateTag("products");
  updateTag(`product-${productId}`);
}
```

This allows related cached data to be refreshed without invalidating unrelated resources.

# 🗁 Choosing Between revalidatePath, revalidateTag, and updateTag

These APIs serve different purposes.

| API | Purpose | Typical context |
| --- | --- | --- |
| `revalidatePath()` | Revalidate data associated with a route path | Server Actions and Route Handlers |
| `revalidateTag()` | Revalidate tagged cached data | Server Actions and Route Handlers |
| `updateTag()` | Immediately expire tagged cached data | Server Actions |

**Use `revalidatePath()` when:**

* A specific page needs refreshing.
* A route's cached output needs invalidation.
* The operation is naturally associated with a known URL.

**Use `revalidateTag()` when:**

* The same cached data is shared across several routes.
* You want tag-based invalidation.
* Stale-while-revalidate behavior is acceptable.

**Use `updateTag()` when:**

* A Server Action changes data.
* The user should immediately see their own update.
* Read-your-own-writes behavior is important.

# 🗁 Common Revalidation Mistakes

**Using the wrong cache tag**

If a request is tagged with `"products"` but the application invalidates `"product"`, the intended cache entries will not be matched.

Use consistent tag names.

**Expecting time-based revalidation to run at an exact time**

The configured interval makes data eligible for revalidation. It does not guarantee a background refresh at the exact expiration timestamp.

**Invalidating only one route when data is shared**

If multiple pages depend on the same cached data, path-based invalidation may not express the complete data relationship.

Consider cache tags.

**Using revalidateTag without understanding its profile**

Modern Next.js supports cache-life profiles as the second argument to `revalidateTag()`.

Choose the appropriate behavior instead of assuming every call immediately expires data.

**Using updateTag outside Server Actions**

`updateTag()` is designed for Server Actions. Use the appropriate revalidation API for Route Handlers and other supported contexts.

**Forgetting authorization**

A user should not be able to trigger sensitive mutations or invalidate protected data without appropriate authorization.

**Revalidating before a successful database update**

If the database operation fails, invalidating the cache unnecessarily can cause additional work.

Perform the mutation first, then trigger the appropriate revalidation.

# 🗁 Best Practices

* Choose a revalidation strategy according to data freshness requirements.
* Use time-based revalidation for periodically changing information.
* Use path-based revalidation when a known route needs refreshing.
* Use tags when cached data is shared across multiple routes.
* Use `updateTag()` for immediate expiration after Server Action mutations.
* Perform database updates before invalidating their associated cache entries.
* Keep cache tags consistent and meaningful.
* Secure webhook-based revalidation endpoints.
* Validate incoming data before updating resources.
* Authorize mutations on the server.
* Avoid invalidating unrelated cached resources.
* Test revalidation behavior in a production-like environment.
* Document cache dependencies in larger applications.

# 🗁 Practical Exercises

**Exercise: Time-Based Revalidation**

* Create a products service function.
* Cache the API response.
* Configure a revalidation interval of 60 seconds.
* Observe how the application retrieves updated data.

**Exercise: Path-Based Revalidation**

* Create a products page.
* Create a Server Action that updates a product.
* Call `revalidatePath("/products")`.
* Verify that subsequent requests can display updated data.

**Exercise: Tag-Based Revalidation**

* Assign a `products` tag to a cached request.
* Use the same data in multiple routes.
* Call `revalidateTag("products", "max")`.
* Observe how the tagged data is revalidated.

**Exercise: Immediate Cache Expiration**

* Create a Server Action that updates a product.
* Associate the cached data with a tag.
* Call `updateTag()` after the database update.
* Verify that the next read uses fresh data.

**Exercise: Webhook Revalidation**

* Create a protected Route Handler.
* Add a webhook secret.
* Trigger revalidation after receiving a valid request.
* Reject unauthorized requests.

**Exercise: Multiple Cache Dependencies**

* Create product and category data services.
* Assign separate tags to their cached results.
* Update a product.
* Invalidate only the data affected by that operation.

# 🗁 Key Takeaways

* Revalidation refreshes cached data when it becomes outdated.
* Time-based revalidation uses `next.revalidate`.
* `revalidatePath()` invalidates cached data associated with a route.
* `revalidateTag()` targets cached data associated with a tag.
* `updateTag()` immediately expires tagged data and is intended for Server Actions.
* Cache tags are useful when data is shared across multiple routes.
* Server Actions can combine database mutations with cache revalidation.
* Route Handlers support webhook-driven revalidation.
* Cache Components provide additional lifetime and tag controls.
* Revalidation should be designed around business requirements, data dependencies, and freshness expectations.
