# URL State

URL state is application information stored in the browser's URL.

It allows an application to represent navigation, filters, search queries, pagination, selected resources, and other interface states through URL paths, query parameters, and hash fragments.

Examples include:

* Search queries.
* Selected product categories.
* Pagination numbers.
* Sorting preferences.
* Active tabs.
* Selected filters.
* Current documentation section.
* Selected product or article.
* Modal or view states that should be shareable.

URL state is particularly useful when application state should be bookmarkable, shareable, navigable, or restorable after a page reload.

# 🗁 What Is URL State?

Consider an e-commerce application.

A user filters products by category and sorts them by price.

Instead of storing these values only inside React state, the application can represent them in the URL.

```text
https://example.com/products?category=electronics&sort=price&page=2
```

This URL communicates the current interface state:

* Category: electronics.
* Sorting: price.
* Page: 2.

The user can copy the URL and share it with another person.

The recipient can open the same URL and see the same filter configuration, assuming the underlying data and permissions allow it.

# 🗁 Why Use URL State?

URL state provides several important benefits.

**Shareability**

Users can share a URL containing the current application state.

**Bookmarkability**

Users can bookmark a specific search, filter, or resource.

**Browser navigation**

The Back and Forward buttons can restore previous navigation states.

**Persistence across reloads**

URL values remain available after refreshing the page.

**Deep linking**

Users can navigate directly to a specific resource or application view.

**Improved usability**

Users do not need to recreate the same filters or search conditions every time they revisit a page.

# 🗁 Types of URL State

A URL contains several parts that can represent different kinds of state.

Consider:

```text
https://example.com/products/101?category=electronics&page=2#reviews
```

| URL part | Example | Typical purpose |
| --- | --- | --- |
| Origin | `https://example.com` | Protocol and domain |
| Pathname | `/products/101` | Resource or route |
| Query string | `?category=electronics&page=2` | Filters, search, pagination |
| Hash | `#reviews` | Specific section or location |

Each part has a different responsibility.

# 🗁 Path Parameters

Path parameters identify a resource or a specific route.

Example:

```text
/products/101
```

Here, `101` identifies a product.

In React Router, a dynamic route can access the parameter:

```tsx
import { useParams } from "react-router";

function ProductPage() {
  const { productId } = useParams();

  return <h1>Product ID: {productId}</h1>;
}
```

For an application using React Router, dynamic route parameters are useful for:

* Product identifiers.
* User profile identifiers.
* Blog post slugs.
* Order identifiers.
* Documentation sections.

Path parameters usually identify which resource is being viewed rather than how a collection is filtered.

# 🗁 Query Parameters

Query parameters store additional information in the URL.

Example:

```text
/products?category=electronics&page=2
```

Query parameters are commonly used for:

* Search queries.
* Filters.
* Sorting.
* Pagination.
* Date ranges.
* Selected views.
* Optional display settings.

The `URLSearchParams` API provides a convenient way to read and modify query parameters.

```tsx
const params = new URLSearchParams(window.location.search);

const category = params.get("category");
const page = params.get("page");
```

For the following URL:

```text
/products?category=electronics&page=2
```

The results are:

```tsx
category === "electronics";
page === "2";
```

Query parameter values are strings, so convert them when working with numeric or boolean values.

# 🗁 Hash Fragments

A URL hash identifies a fragment within a document.

Example:

```text
/documentation#installation
```

The browser can navigate to the element with the corresponding ID.

```tsx
<section id="installation">
  <h2>Installation</h2>
</section>
```

Hashes are useful for:

* Table-of-contents navigation.
* Documentation sections.
* Page anchors.
* Specific content locations.
* Some client-side view states.

Read the current hash:

```tsx
const hash = window.location.hash;
```

A hash is not automatically sent to the server in an HTTP request.

# 🗁 URL State vs Local State

URL state and local state serve different purposes.

| URL state | Local state |
| --- | --- |
| Stored in the URL | Stored in component memory |
| Can survive page reloads | Usually resets when the component is remounted |
| Can be shared through a link | Not directly shareable |
| Integrates with browser navigation | Does not automatically integrate with browser history |
| Suitable for navigational and shareable state | Suitable for temporary UI state |
| Examples: filters and pagination | Examples: dropdown visibility and input focus |

A search input can use both.

For example:

* Local state stores the text currently being typed.
* URL state stores the submitted search query.

This avoids updating browser history on every keystroke when that behavior is not desirable.

# 🗁 URL State vs Global State

| URL state | Global state |
| --- | --- |
| Stored in the browser URL | Stored in an application state system |
| Naturally shareable | Not automatically shareable |
| Supports browser history | Requires additional navigation integration |
| Suitable for navigational information | Suitable for shared application information |
| Can be read during routing | Usually accessed through a store or provider |

Examples:

| Information | Suitable state |
| --- | --- |
| Current product category | URL state |
| Current search query | URL state |
| Current pagination page | URL state |
| User authentication status | Authentication state |
| Theme preference | Global or persistent client state |
| Modal visibility | Local state |
| Shopping cart data | Server state or shared client state, depending on ownership |

The important question is whether the information should be represented as part of the current navigable location.

# 🗁 Reading Query Parameters with JavaScript

The browser provides the `URL` and `URLSearchParams` APIs.

Example:

```tsx
const url = new URL(window.location.href);

const search = url.searchParams.get("search");
const page = url.searchParams.get("page");
const category = url.searchParams.get("category");
```

A complete URL example:

```text
https://example.com/products?search=keyboard&page=2&category=electronics
```

Reading individual values:

```tsx
const params = new URLSearchParams(
  window.location.search
);

const search = params.get("search") ?? "";
const page = Number(params.get("page") ?? "1");
const category = params.get("category") ?? "all";
```

For production applications, validate parsed values.

For example, a page number should be a positive integer rather than an arbitrary string.

```tsx
function parsePage(value: string | null): number {
  const page = Number(value);

  if (!Number.isInteger(page) || page < 1) {
    return 1;
  }

  return page;
}
```

# 🗁 Updating Query Parameters

You can modify query parameters using `URLSearchParams`.

Example:

```tsx
const params = new URLSearchParams(
  window.location.search
);

params.set("page", "3");
params.set("category", "electronics");

console.log(params.toString());
```

Result:

```text
page=3&category=electronics
```

To remove a parameter:

```tsx
params.delete("category");
```

To check whether a parameter exists:

```tsx
params.has("page");
```

To retrieve all values for a parameter:

```tsx
params.getAll("tag");
```

This is useful when a query parameter appears multiple times.

Example:

```text
/products?tag=react&tag=typescript
```

# 🗁 Updating the Browser URL

The History API provides methods for modifying the browser URL without performing a full page reload.

**pushState()**

Adds a new entry to the browser history.

```tsx
const url = new URL(window.location.href);

url.searchParams.set("page", "2");

window.history.pushState({}, "", url);
```

This creates a new history entry.

The user can press Back to return to the previous URL.

**replaceState()**

Replaces the current history entry.

```tsx
const url = new URL(window.location.href);

url.searchParams.set("search", "react");

window.history.replaceState({}, "", url);
```

This changes the current history entry instead of adding another one.

# 🗁 pushState vs replaceState

| `pushState()` | `replaceState()` |
| --- | --- |
| Adds a history entry | Replaces the current entry |
| Back navigation can return to the previous URL | Does not create a new entry |
| Useful for meaningful navigation changes | Useful for frequent updates |
| Can create many history entries if overused | Prevents unnecessary history entries |

Example use cases:

* Changing pagination may use `pushState()`.
* Updating a search query on every keystroke may use `replaceState()`.

Choose based on the expected browser navigation behavior.

# 🗁 Browser Back and Forward Navigation

The browser provides a `popstate` event when the active history entry changes through navigation.

Example:

```tsx
import { useEffect, useState } from "react";

function useCurrentPage() {
  const [page, setPage] = useState(() => {
    return new URLSearchParams(
      window.location.search
    ).get("page") ?? "1";
  });

  useEffect(() => {
    function handlePopState() {
      const params = new URLSearchParams(
        window.location.search
      );

      setPage(params.get("page") ?? "1");
    }

    window.addEventListener(
      "popstate",
      handlePopState
    );

    return () => {
      window.removeEventListener(
        "popstate",
        handlePopState
      );
    };
  }, []);

  return page;
}
```

This keeps the displayed page value synchronized when the user navigates through browser history.

Important: Calling `pushState()` or `replaceState()` does not itself dispatch a `popstate` event.

The event is associated with history traversal, such as using Back or Forward.

# 🗁 Managing URL State with React Router

React Router provides hooks for working with URL state.

Important hooks include:

* `useParams()`
* `useSearchParams()`
* `useLocation()`
* `useNavigate()`

These hooks provide a routing-aware alternative to manually managing the browser History API.

# 🗁 useSearchParams

`useSearchParams()` reads and updates query parameters.

Example:

```tsx
import { useSearchParams } from "react-router";

function Products() {
  const [searchParams, setSearchParams] =
    useSearchParams();

  const category =
    searchParams.get("category") ?? "all";

  const page = Number(
    searchParams.get("page") ?? "1"
  );

  function changeCategory(value: string) {
    setSearchParams((current) => {
      const next = new URLSearchParams(current);

      next.set("category", value);
      next.set("page", "1");

      return next;
    });
  }

  return (
    <div>
      <p>Category: {category}</p>
      <p>Page: {page}</p>

      <button
        type="button"
        onClick={() => changeCategory("electronics")}
      >
        Electronics
      </button>
    </div>
  );
}
```

React Router handles navigation when the search parameters change.

The example resets pagination when the category changes because the previous page may not exist in the newly filtered results.

# 🗁 useLocation

`useLocation()` provides information about the current location.

Example:

```tsx
import { useLocation } from "react-router";

function CurrentLocation() {
  const location = useLocation();

  return (
    <div>
      <p>Path: {location.pathname}</p>
      <p>Search: {location.search}</p>
      <p>Hash: {location.hash}</p>
    </div>
  );
}
```

It is useful when a component needs to react to navigation changes.

Possible applications include:

* Tracking page views.
* Resetting route-specific UI.
* Displaying navigation context.
* Synchronizing interface behavior with the current URL.

# 🗁 useNavigate

`useNavigate()` performs programmatic navigation.

Example:

```tsx
import { useNavigate } from "react-router";

function ProductActions() {
  const navigate = useNavigate();

  function openProduct() {
    navigate("/products/101");
  }

  function goBack() {
    navigate(-1);
  }

  return (
    <div>
      <button
        type="button"
        onClick={openProduct}
      >
        View Product
      </button>

      <button
        type="button"
        onClick={goBack}
      >
        Go Back
      </button>
    </div>
  );
}
```

You can also navigate with query parameters:

```tsx
navigate("/products?category=electronics&page=1");
```

Use the router's navigation APIs rather than manually changing the URL when working within a router-managed application.

# 🗁 Search Input and URL Synchronization

Search interfaces commonly combine local state and URL state.

A useful pattern is:

* Local state tracks the text being typed.
* The URL stores the committed search query.
* Search results are derived from the committed query.

Example:

```tsx
import {
  useSearchParams,
} from "react-router";

import {
  useEffect,
  useState,
} from "react";

function SearchPage() {
  const [searchParams, setSearchParams] =
    useSearchParams();

  const urlQuery = searchParams.get("q") ?? "";

  const [input, setInput] = useState(urlQuery);

  useEffect(() => {
    setInput(urlQuery);
  }, [urlQuery]);

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    setSearchParams((current) => {
      const next = new URLSearchParams(current);

      if (input.trim()) {
        next.set("q", input.trim());
      } else {
        next.delete("q");
      }

      return next;
    });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={input}
        onChange={(event) => setInput(event.target.value)}
        placeholder="Search..."
      />

      <button type="submit">
        Search
      </button>

      <p>Current query: {urlQuery}</p>
    </form>
  );
}
```

The user can type without immediately changing the URL.

Submitting the form commits the search value to the URL.

# 🗁 URL State and Debouncing

Sometimes an application should update the URL automatically while the user types.

Updating the URL on every keystroke can create excessive navigation or history entries.

Debouncing delays an operation until the user stops typing for a specified period.

Example:

```tsx
import {
  useEffect,
  useState,
} from "react";

import {
  useSearchParams,
} from "react-router";

function SearchInput() {
  const [searchParams, setSearchParams] =
    useSearchParams();

  const [query, setQuery] = useState(
    searchParams.get("q") ?? ""
  );

  useEffect(() => {
    const timeout = setTimeout(() => {
      setSearchParams(
        (current) => {
          const next = new URLSearchParams(current);

          if (query.trim()) {
            next.set("q", query.trim());
          } else {
            next.delete("q");
          }

          return next;
        },
        { replace: true }
      );
    }, 400);

    return () => {
      clearTimeout(timeout);
    };
  }, [query, setSearchParams]);

  return (
    <input
      value={query}
      onChange={(event) => setQuery(event.target.value)}
      placeholder="Search products"
    />
  );
}
```

The `{ replace: true }` option replaces the current history entry rather than adding a new entry for every debounced update.

This example demonstrates the basic pattern. A production implementation should also define how input state responds to external navigation and how default or empty query values are represented.

# 🗁 URL State for Filters

Filters are a common use case for query parameters.

Example URL:

```text
/products?category=electronics&brand=logitech&sort=price
```

Representing filters in the URL allows users to share their current product selection.

Example:

```tsx
function ProductFilters() {
  const [searchParams, setSearchParams] =
    useSearchParams();

  const category =
    searchParams.get("category") ?? "";

  const brand =
    searchParams.get("brand") ?? "";

  function updateFilter(
    key: string,
    value: string
  ) {
    setSearchParams((current) => {
      const next = new URLSearchParams(current);

      if (value) {
        next.set(key, value);
      } else {
        next.delete(key);
      }

      next.delete("page");

      return next;
    });
  }

  return (
    <div>
      <select
        value={category}
        onChange={(event) =>
          updateFilter("category", event.target.value)
        }
      >
        <option value="">All Categories</option>
        <option value="electronics">Electronics</option>
        <option value="clothing">Clothing</option>
      </select>

      <select
        value={brand}
        onChange={(event) =>
          updateFilter("brand", event.target.value)
        }
      >
        <option value="">All Brands</option>
        <option value="logitech">Logitech</option>
        <option value="razer">Razer</option>
      </select>
    </div>
  );
}
```

Each filter is represented by a query parameter.

This makes the filter configuration persistent and shareable.

# 🗁 URL State for Pagination

Pagination state should often be represented in the URL.

Example:

```text
/products?page=3&limit=20
```

This allows users to return to a specific page after refreshing or navigating away.

Example:

```tsx
function Pagination() {
  const [searchParams, setSearchParams] =
    useSearchParams();

  const page = Math.max(
    1,
    Number(searchParams.get("page") ?? "1") || 1
  );

  function changePage(nextPage: number) {
    setSearchParams((current) => {
      const next = new URLSearchParams(current);

      next.set("page", String(nextPage));

      return next;
    });
  }

  return (
    <div>
      <button
        type="button"
        disabled={page <= 1}
        onClick={() => changePage(page - 1)}
      >
        Previous
      </button>

      <span>Page {page}</span>

      <button
        type="button"
        onClick={() => changePage(page + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

The backend should still validate the requested page and determine whether it contains results.

# 🗁 URL State for Tabs

Tabs can also use query parameters when users should be able to link directly to a specific tab.

Example:

```text
/dashboard?tab=analytics
```

Implementation:

```tsx
function DashboardTabs() {
  const [searchParams, setSearchParams] =
    useSearchParams();

  const activeTab =
    searchParams.get("tab") ?? "overview";

  function selectTab(tab: string) {
    setSearchParams((current) => {
      const next = new URLSearchParams(current);

      next.set("tab", tab);

      return next;
    });
  }

  return (
    <div>
      <div role="tablist" aria-label="Dashboard sections">
        <button
          type="button"
          role="tab"
          aria-selected={activeTab === "overview"}
          onClick={() => selectTab("overview")}
        >
          Overview
        </button>

        <button
          type="button"
          role="tab"
          aria-selected={activeTab === "analytics"}
          onClick={() => selectTab("analytics")}
        >
          Analytics
        </button>
      </div>

      {activeTab === "overview" && (
        <div role="tabpanel">Overview Content</div>
      )}

      {activeTab === "analytics" && (
        <div role="tabpanel">Analytics Content</div>
      )}
    </div>
  );
}
```

A production tab component should also implement complete keyboard navigation and appropriate tab-panel relationships.

# 🗁 URL State in Next.js App Router

Next.js App Router provides built-in mechanisms for reading route parameters and query parameters.

Important APIs include:

* `params` in page and layout props.
* `searchParams` in page props.
* `useParams()`.
* `useSearchParams()`.
* `usePathname()`.
* `useRouter()`.

Server Components can read URL information without accessing browser APIs.

Example page:

```tsx
type ProductsPageProps = {
  searchParams: Promise<{
    category?: string;
    page?: string;
  }>;
};

export default async function ProductsPage({
  searchParams,
}: ProductsPageProps) {
  const {
    category,
    page,
  } = await searchParams;

  const currentPage = Math.max(
    1,
    Number(page) || 1
  );

  return (
    <main>
      <h1>Products</h1>

      <p>Category: {category ?? "All"}</p>

      <p>Page: {currentPage}</p>
    </main>
  );
}
```

Modern Next.js App Router versions expose `searchParams` as an asynchronous value.

Await it before reading its properties.

# 🗁 useSearchParams in Next.js

Client Components can use `useSearchParams()` from `next/navigation`.

Example:

```tsx
"use client";

import {
  useSearchParams,
  useRouter,
  usePathname,
} from "next/navigation";

function ProductFilters() {
  const searchParams = useSearchParams();
  const pathname = usePathname();
  const router = useRouter();

  const category =
    searchParams.get("category") ?? "all";

  function changeCategory(value: string) {
    const params = new URLSearchParams(
      searchParams.toString()
    );

    params.set("category", value);
    params.delete("page");

    router.push(`${pathname}?${params.toString()}`);
  }

  return (
    <button
      type="button"
      onClick={() => changeCategory("electronics")}
    >
      Current category: {category}
    </button>
  );
}
```

The hooks provide:

* `useSearchParams()`: reads the current query parameters.
* `usePathname()`: reads the current pathname.
* `useRouter()`: performs navigation.

`useSearchParams()` returns a read-only interface, so create a new `URLSearchParams` instance before modifying values.

For statically rendered routes, using `useSearchParams()` in a Client Component can require a surrounding Suspense boundary in production builds.

# 🗁 useParams in Next.js

`useParams()` reads dynamic route parameters inside Client Components.

Example:

```tsx
"use client";

import { useParams } from "next/navigation";

function ProductDetails() {
  const params = useParams<{
    productId: string;
  }>();

  return <h1>Product: {params.productId}</h1>;
}
```

For a route such as:

```text
app/products/[productId]/page.tsx
```

The URL:

```text
/products/101
```

provides:

```tsx
params.productId === "101";
```

# 🗁 useRouter in Next.js

`useRouter()` from `next/navigation` provides navigation methods.

Example:

```tsx
"use client";

import { useRouter } from "next/navigation";

function NavigationButtons() {
  const router = useRouter();

  return (
    <div>
      <button
        type="button"
        onClick={() => router.push("/dashboard")}
      >
        Dashboard
      </button>

      <button
        type="button"
        onClick={() => router.back()}
      >
        Back
      </button>

      <button
        type="button"
        onClick={() => router.refresh()}
      >
        Refresh
      </button>
    </div>
  );
}
```

Common methods include:

| Method | Purpose |
| --- | --- |
| `push()` | Navigate and add a history entry |
| `replace()` | Navigate without adding a history entry |
| `back()` | Navigate backward |
| `forward()` | Navigate forward |
| `refresh()` | Refresh the current route's server-rendered data |
| `prefetch()` | Prefetch a route |

Use `router.push()` and `router.replace()` for navigation rather than manually modifying `window.history` inside Next.js applications.

# 🗁 URL State Validation

URL values are external input.

Users can manually modify query parameters, so never assume that they contain valid values.

Example:

```text
/products?page=-100
```

Another example:

```text
/products?sort=invalid-value
```

Validate query parameters before using them.

```tsx
type SortOrder = "price" | "name" | "rating";

function parseSortOrder(
  value: string | null
): SortOrder {
  if (
    value === "price" ||
    value === "name" ||
    value === "rating"
  ) {
    return value;
  }

  return "name";
}
```

For more complex applications, schema validation libraries such as Zod can provide structured parsing.

```tsx
import { z } from "zod";

const productQuerySchema = z.object({
  page: z.coerce.number().int().positive().default(1),

  sort: z
    .enum(["price", "name", "rating"])
    .default("name"),

  category: z.string().optional(),
});
```

Validation should happen at the appropriate application boundary, and backend APIs must independently validate request parameters.

# 🗁 URL State Encoding

Some application state requires structured values.

For example:

```text
/products?filters={"category":"electronics","minPrice":50}
```

Storing arbitrary JSON directly in a query parameter can make URLs difficult to read and maintain.

Prefer simple, descriptive parameters when possible:

```text
/products?category=electronics&minPrice=50
```

For more complex structures, consider a defined serialization format.

Example:

```tsx
const filters = {
  category: "electronics",
  minPrice: 50,
};

const encoded = encodeURIComponent(
  JSON.stringify(filters)
);

const params = new URLSearchParams();

params.set("filters", encoded);
```

To decode:

```tsx
const raw = params.get("filters");

const filters = raw
  ? JSON.parse(raw)
  : {};
```

The parsed value must be validated before being trusted.

Avoid putting passwords, access tokens, private personal information, or other secrets in URLs.

URLs may appear in browser history, server logs, analytics systems, and referrer information.

# 🗁 Choosing What Belongs in the URL

Not every application state should be stored in the URL.

A useful decision table:

| State | URL suitable? | Reason |
| --- | --- | --- |
| Search query | Yes | Shareable search |
| Product category | Yes | Shareable filter |
| Pagination | Yes | Restorable navigation |
| Sorting | Yes | Reproducible result ordering |
| Current product ID | Yes | Identifies a resource |
| Documentation section | Yes | Deep linking |
| Modal visibility | Sometimes | Useful if the modal represents a shareable view |
| Password input | No | Sensitive information |
| Hover state | No | Temporary interaction |
| Input focus | No | Ephemeral interface behavior |
| Authentication secret | No | Sensitive information |
| Shopping cart contents | Usually not directly | Better represented by backend or client state |

A useful rule is:

**If a user should be able to copy, bookmark, reload, or navigate back to a particular state, consider storing that state in the URL.**

# 🗁 Common URL State Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Storing everything in query parameters | URLs become difficult to manage | Store only navigational or shareable state |
| Ignoring URL validation | Invalid values can break the interface | Parse and validate input |
| Using `pushState()` for every keystroke | Browser history becomes cluttered | Use debouncing and replacement where appropriate |
| Modifying URLs outside the router | Router state can become inconsistent | Use routing APIs |
| Duplicating URL state in React state | Values can become unsynchronized | Establish a clear source of truth |
| Forgetting browser Back and Forward behavior | Interface may display outdated values | Synchronize with navigation changes |
| Using query parameters for secrets | Sensitive data may leak | Use secure server-side mechanisms |
| Ignoring default values | URLs become unnecessarily long | Omit values that can be safely inferred |
| Failing to reset pagination after filtering | The selected page may no longer exist | Reset dependent parameters |

# 🗁 URL State Best Practices

* Use path parameters to identify resources.
* Use query parameters for filters, search, sorting, and pagination.
* Use hash fragments for document sections and anchors.
* Keep URLs descriptive and predictable.
* Validate all URL-provided values.
* Use router APIs when working within a routing framework.
* Choose between `push` and `replace` based on expected history behavior.
* Avoid storing sensitive information in URLs.
* Avoid unnecessary duplication between URL state and component state.
* Synchronize UI behavior with browser navigation.
* Reset dependent query parameters when their parent filters change.
* Keep URL serialization simple and stable.
* Design URLs that users can understand and share.

# 🗁 Practical Exercise: Build a Search Page

Create a product search page using React Router.

Requirements:

* Store the search query in the URL.
* Restore the query when the page loads.
* Support search submission.
* Preserve the query after refreshing.
* Support browser Back and Forward navigation.
* Display an empty state when no search query exists.

# 🗁 Practical Exercise: Build a Product Filter System

Create a product filtering interface.

Requirements:

* Store category in the URL.
* Store brand in the URL.
* Store minimum price in the URL.
* Store sorting preference in the URL.
* Preserve existing query parameters when changing one filter.
* Reset pagination when filters change.
* Allow users to share the filtered URL.

# 🗁 Practical Exercise: Build URL-Based Pagination

Create a paginated data interface.

Requirements:

* Store the current page in the URL.
* Support Previous and Next buttons.
* Support direct navigation to a page.
* Validate page numbers.
* Preserve other filters while changing pages.
* Support browser Back and Forward navigation.
* Display the current page number.

# 🗁 Practical Exercise: Build a Shareable Dashboard

Create a dashboard with URL-driven tabs and filters.

Requirements:

* Store the active tab in the URL.
* Store the selected date range in the URL.
* Restore the selected dashboard view after refreshing.
* Allow users to share a dashboard URL.
* Validate unsupported tab values.
* Implement accessible tab interactions.

# 🗁 Key Takeaways

* URL state stores application information in the browser URL.
* Path parameters identify resources and routes.
* Query parameters represent search, filters, sorting, and pagination.
* Hash fragments identify document sections or page locations.
* URL state supports sharing, bookmarking, deep linking, and browser navigation.
* Local state is better suited to temporary interface behavior.
* `URLSearchParams` provides a standard API for managing query parameters.
* `pushState()` adds a browser history entry, while `replaceState()` replaces the current entry.
* React Router provides `useSearchParams()`, `useLocation()`, `useParams()`, and `useNavigate()`.
* Next.js App Router provides URL hooks and asynchronous page search parameters.
* URL values must be validated because users can modify them.
* Sensitive information should never be placed in URLs.
* URL state should be used when an interface state needs to be navigable, restorable, or shareable.
