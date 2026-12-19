# Next.js Navigation

Navigation is the process of moving users between different pages and routes within an application.

Next.js provides a built-in navigation system designed for the App Router. It supports client-side navigation, browser history, prefetching, dynamic routes, redirects, and programmatic navigation.

Understanding Next.js navigation is essential for building fast, interactive, and user-friendly applications.

# 🗁 Understanding Next.js Navigation

In a traditional website, navigating between pages usually requests a new HTML document from the server.

Next.js provides client-side navigation through its routing system.

When users navigate using Next.js navigation components:

* The browser does not need to reload the entire document.
* Next.js requests and renders the necessary route content.
* Shared layouts can remain mounted.
* The application can preserve relevant client-side state.
* Navigation can be optimized through route prefetching.

Next.js supports several navigation mechanisms:

| Method | Purpose |
| --- | --- |
| `Link` | Declarative navigation between routes |
| `useRouter()` | Programmatic navigation |
| `redirect()` | Redirect from Server Components and server-side operations |
| `permanentRedirect()` | Permanent redirect |
| `usePathname()` | Read the current pathname |
| `useSearchParams()` | Read URL query parameters |
| `useParams()` | Read dynamic route parameters |
| `notFound()` | Display the route's not-found UI |

# 🗁 Link Component

The `Link` component is the primary way to navigate between routes in Next.js.

It extends the standard HTML anchor element with Next.js navigation capabilities.

Import it from `next/link`.

```tsx
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Home Page</h1>

      <Link href="/about">
        About
      </Link>

      <Link href="/contact">
        Contact
      </Link>
    </main>
  );
}
```

When users click these links, Next.js performs client-side navigation where possible.

**Why use Link instead of a regular anchor?**

```tsx
// Next.js navigation
<Link href="/about">
  About
</Link>

// Traditional browser navigation
<a href="/about">
  About
</a>
```

A regular anchor performs a normal browser navigation, generally loading a new document.

The Next.js `Link` component enables client-side navigation and integrates with Next.js route optimizations.

Use `Link` for ordinary navigation whenever possible.

# 🗁 Link with Dynamic Routes

Next.js supports dynamic routes through folders such as `[id]`.

For example:

```text
app/
└── products/
    ├── page.tsx
    └── [id]/
        └── page.tsx
```

The dynamic route can be accessed through:

```text
/products/101
/products/102
/products/103
```

You can generate links dynamically.

```tsx
import Link from "next/link";

const products = [
  { id: "101", name: "Keyboard" },
  { id: "102", name: "Mouse" },
  { id: "103", name: "Monitor" },
];

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <article key={product.id}>
          <h2>{product.name}</h2>

          <Link href={`/products/${product.id}`}>
            View Details
          </Link>
        </article>
      ))}
    </main>
  );
}
```

This approach is useful for product listings, user profiles, blog posts, and other dynamic resources.

# 🗁 Link with Query Parameters

You can navigate to a route with query parameters.

For example:

```tsx
import Link from "next/link";

export default function ProductsPage() {
  return (
    <main>
      <Link href="/products?category=electronics">
        Electronics
      </Link>

      <Link href="/products?category=clothing">
        Clothing
      </Link>
    </main>
  );
}
```

The resulting URLs are:

```text
/products?category=electronics
/products?category=clothing
```

You can also construct URLs using the `URLSearchParams` API.

```tsx
const params = new URLSearchParams({
  category: "electronics",
  sort: "price",
});

const href = `/products?${params.toString()}`;
```

This is particularly useful when handling filters, sorting, pagination, and search.

# 🗁 Dynamic Link Styling

You can style the currently active navigation link by comparing the current pathname with the destination.

For this, use `usePathname()` from `next/navigation`.

```tsx
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";

const navigation = [
  { label: "Home", href: "/" },
  { label: "About", href: "/about" },
  { label: "Products", href: "/products" },
  { label: "Contact", href: "/contact" },
];

export default function Navigation() {
  const pathname = usePathname();

  return (
    <nav>
      {navigation.map((item) => {
        const isActive = pathname === item.href;

        return (
          <Link
            key={item.href}
            href={item.href}
            className={isActive ? "active" : ""}
            aria-current={isActive ? "page" : undefined}
          >
            {item.label}
          </Link>
        );
      })}
    </nav>
  );
}
```

This is a Client Component because `usePathname()` is a client-side navigation hook.

For nested routes, you may need more flexible matching.

```tsx
const isActive =
  pathname === item.href ||
  (item.href !== "/" && pathname.startsWith(`${item.href}/`));
```

This allows `/products/101` to keep the Products navigation item active.

# 🗁 Programmatic Navigation with useRouter

Sometimes navigation needs to happen after a user action rather than through a link.

Examples include:

* Redirecting after login.
* Navigating after form submission.
* Returning to a previous page.
* Moving to a checkout page after adding an item.
* Navigating after completing an operation.

Next.js provides `useRouter()` for programmatic navigation.

Import it from `next/navigation`.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function DashboardButton() {
  const router = useRouter();

  function handleNavigation() {
    router.push("/dashboard");
  }

  return (
    <button onClick={handleNavigation}>
      Go to Dashboard
    </button>
  );
}
```

`useRouter()` must be used inside a Client Component.

# 🗁 Important useRouter Methods

The App Router provides several navigation methods.

| Method | Description |
| --- | --- |
| `router.push()` | Navigate to a URL and add a history entry |
| `router.replace()` | Navigate without adding a new history entry |
| `router.back()` | Navigate to the previous history entry |
| `router.forward()` | Navigate to the next history entry |
| `router.refresh()` | Request fresh route data and refresh the current route |
| `router.prefetch()` | Prefetch a route for faster navigation |

**router.push()**

Adds a new entry to the browser history.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function ProfileButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.push("/profile")}>
      Open Profile
    </button>
  );
}
```

**router.replace()**

Replaces the current history entry.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function LoginButton() {
  const router = useRouter();

  function handleLogin() {
    router.replace("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}
```

This is useful when users should not return to the previous route through the browser's Back button.

For example, after successful authentication, you may not want the login page to remain as the previous history entry.

**router.back()**

Navigates to the previous history entry.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function BackButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.back()}>
      Go Back
    </button>
  );
}
```

**router.forward()**

Navigates to the next history entry when one exists.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function ForwardButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.forward()}>
      Go Forward
    </button>
  );
}
```

**router.refresh()**

Refreshes the current route by requesting a new Server Component payload.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function RefreshButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.refresh()}>
      Refresh Data
    </button>
  );
}
```

This is useful when server-rendered data needs to be requested again.

However, `router.refresh()` does not automatically invalidate every server-side cache. If cached data must be invalidated, use the appropriate revalidation mechanism.

**router.prefetch()**

Prefetches a route so that subsequent navigation can be faster.

```tsx
"use client";

import { useRouter } from "next/navigation";
import { useEffect } from "react";

export default function PrefetchButton() {
  const router = useRouter();

  useEffect(() => {
    router.prefetch("/dashboard");
  }, [router]);

  return (
    <button onClick={() => router.push("/dashboard")}>
      Open Dashboard
    </button>
  );
}
```

Use manual prefetching when there is a specific reason to prepare a route before navigation.

# 🗁 Navigation with Redirect

Next.js provides `redirect()` for server-side and framework-managed navigation.

Import it from `next/navigation`.

```tsx
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const isAuthenticated = false;

  if (!isAuthenticated) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>
    </main>
  );
}
```

When the condition is satisfied, Next.js redirects the user to the specified destination.

Unlike `router.push()`, `redirect()` is not a hook and does not require a Client Component.

It can be used in:

* Server Components.
* Server Actions.
* Route Handlers.

It can also be used in client-rendered component execution, but its use is framework-controlled rather than an event-handler navigation method.

**Important:** `redirect()` throws a framework-handled control-flow exception. Avoid placing it inside a broad `try/catch` that would accidentally catch and suppress the redirect.

# 🗁 Permanent Redirect

Use `permanentRedirect()` when a resource has permanently moved to another URL.

```tsx
import { permanentRedirect } from "next/navigation";

export default function OldProductPage() {
  permanentRedirect("/products/new-product");
}
```

A permanent redirect communicates that the destination has changed permanently.

In Next.js, `permanentRedirect()` normally produces an HTTP 308 redirect response.

# 🗁 Redirect vs router.push vs router.replace

These methods have different responsibilities.

| Method | Typical usage | History behavior |
| --- | --- | --- |
| `router.push()` | Client-side navigation | Adds history entry |
| `router.replace()` | Client-side navigation | Replaces current entry |
| `redirect()` | Server/framework-managed redirect | Uses redirect response semantics |
| `permanentRedirect()` | Permanent resource relocation | Permanent redirect response |

Choose the navigation method according to where the navigation occurs and how browser history should behave.

# 🗁 Reading the Current Pathname

Next.js provides `usePathname()` to access the current pathname.

Import it from `next/navigation`.

```tsx
"use client";

import { usePathname } from "next/navigation";

export default function CurrentPath() {
  const pathname = usePathname();

  return (
    <div>
      Current path: {pathname}
    </div>
  );
}
```

For example, if the current URL is:

```text
https://example.com/products/101?category=electronics
```

The returned pathname is:

```text
/products/101
```

It does not include the query string.

Common use cases include:

* Active navigation links.
* Breadcrumbs.
* Navigation analytics.
* Route-dependent UI.
* Conditional component rendering.

# 🗁 Reading Query Parameters with useSearchParams

Use `useSearchParams()` to read query parameters from the current URL.

```tsx
"use client";

import { useSearchParams } from "next/navigation";

export default function SearchPage() {
  const searchParams = useSearchParams();

  const category = searchParams.get("category");
  const sort = searchParams.get("sort");

  return (
    <main>
      <h1>Products</h1>

      <p>Category: {category}</p>
      <p>Sort: {sort}</p>
    </main>
  );
}
```

For this URL:

```text
/products?category=electronics&sort=price
```

The values are:

```text
category = electronics
sort = price
```

Useful methods include:

| Method | Purpose |
| --- | --- |
| `get()` | Get the first value |
| `getAll()` | Get all values for a key |
| `has()` | Check whether a key exists |
| `keys()` | Iterate over parameter names |
| `values()` | Iterate over values |
| `entries()` | Iterate over key-value pairs |
| `toString()` | Serialize the parameters |

`useSearchParams()` returns a read-only URLSearchParams-like object.

To update query parameters, construct a new `URLSearchParams` instance and navigate to the updated URL.

# 🗁 Reading Dynamic Parameters with useParams

Use `useParams()` to access dynamic route parameters from a Client Component.

Consider:

```text
app/
└── products/
    └── [id]/
        └── page.tsx
```

The route can be accessed through:

```text
/products/101
```

A Client Component can read the parameter:

```tsx
"use client";

import { useParams } from "next/navigation";

export default function ProductInfo() {
  const params = useParams<{ id: string }>();

  return (
    <div>
      Product ID: {params.id}
    </div>
  );
}
```

For a dynamic route with multiple parameters:

```text
app/
└── blog/
    └── [category]/
        └── [slug]/
            └── page.tsx
```

You can access both parameters:

```tsx
"use client";

import { useParams } from "next/navigation";

export default function BlogInfo() {
  const params = useParams<{
    category: string;
    slug: string;
  }>();

  return (
    <div>
      <p>Category: {params.category}</p>
      <p>Slug: {params.slug}</p>
    </div>
  );
}
```

# 🗁 Updating Query Parameters

Query parameters are useful for maintaining shareable application state.

For example, a product listing may support:

* Category filters.
* Sorting.
* Search terms.
* Pagination.

You can update the URL using `router.push()` or `router.replace()`.

```tsx
"use client";

import { usePathname, useRouter, useSearchParams } from "next/navigation";

export default function ProductFilters() {
  const router = useRouter();
  const pathname = usePathname();
  const searchParams = useSearchParams();

  function updateCategory(category: string) {
    const params = new URLSearchParams(searchParams.toString());

    params.set("category", category);

    router.push(`${pathname}?${params.toString()}`);
  }

  return (
    <div>
      <button onClick={() => updateCategory("electronics")}>
        Electronics
      </button>

      <button onClick={() => updateCategory("clothing")}>
        Clothing
      </button>
    </div>
  );
}
```

This changes the URL without requiring a full document reload.

Use `router.replace()` instead if filter changes should not create a separate browser history entry for every selection.

# 🗁 Reading Search Parameters in Server Components

In an App Router page, `searchParams` is available as a prop.

In current Next.js versions, it is asynchronous and should be awaited.

```tsx
interface ProductsPageProps {
  searchParams: Promise<{
    category?: string;
    sort?: string;
  }>;
}

export default async function ProductsPage({
  searchParams,
}: ProductsPageProps) {
  const params = await searchParams;

  const category = params.category;
  const sort = params.sort;

  return (
    <main>
      <h1>Products</h1>

      <p>Category: {category ?? "All"}</p>
      <p>Sort: {sort ?? "Default"}</p>
    </main>
  );
}
```

This is useful when server-rendered content depends on query parameters.

# 🗁 Navigation with Forms

Forms can also trigger navigation.

For example, a search form can navigate to a search results page.

```tsx
"use client";

import { useRouter } from "next/navigation";
import { useState } from "react";

export default function SearchForm() {
  const router = useRouter();
  const [query, setQuery] = useState("");

  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const params = new URLSearchParams({
      q: query,
    });

    router.push(`/search?${params.toString()}`);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search products"
      />

      <button type="submit">
        Search
      </button>
    </form>
  );
}
```

If the user searches for `mechanical keyboard`, the resulting URL becomes:

```text
/search?q=mechanical+keyboard
```

This makes search results shareable and accessible through browser navigation.

# 🗁 Not Found Navigation

Next.js provides `notFound()` to display a route-specific not-found interface.

Import it from `next/navigation`.

```tsx
import { notFound } from "next/navigation";

interface ProductPageProps {
  params: Promise<{
    id: string;
  }>;
}

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  const product = await getProduct(id);

  if (!product) {
    notFound();
  }

  return (
    <main>
      <h1>{product.name}</h1>
    </main>
  );
}

async function getProduct(id: string) {
  // Replace with a real database or API lookup.
  return null;
}
```

You can create a `not-found.tsx` file to define the corresponding UI.

```tsx
// app/products/[id]/not-found.tsx

import Link from "next/link";

export default function ProductNotFound() {
  return (
    <main>
      <h1>Product Not Found</h1>

      <p>The requested product does not exist.</p>

      <Link href="/products">
        Back to Products
      </Link>
    </main>
  );
}
```

# 🗁 Navigation and Browser History

Next.js navigation integrates with the browser's history API.

Consider this navigation sequence:

```text
Home
  |
  v
Products
  |
  v
Product Details
  |
  v
Checkout
```

Each navigation using `router.push()` generally adds a new history entry.

The browser Back button moves through previous entries.

The browser Forward button moves through entries that were previously visited and remain in the history stack.

Using `router.replace()` changes the current history entry instead of adding a new one.

This distinction is important when designing login flows, checkout processes, filters, and modal navigation.

# 🗁 Navigation Performance and Prefetching

Next.js can prefetch routes to improve navigation performance.

The `Link` component supports automatic prefetching behavior.

```tsx
import Link from "next/link";

export default function DashboardLink() {
  return (
    <Link href="/dashboard">
      Dashboard
    </Link>
  );
}
```

For visible links, Next.js can prefetch route resources when appropriate.

You can control prefetching through the `prefetch` prop.

```tsx
<Link href="/dashboard" prefetch={false}>
  Dashboard
</Link>
```

You can also manually prefetch routes using `router.prefetch()`.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function NavigationButton() {
  const router = useRouter();

  return (
    <button
      onMouseEnter={() => router.prefetch("/dashboard")}
      onClick={() => router.push("/dashboard")}
    >
      Dashboard
    </button>
  );
}
```

Prefetching can improve perceived navigation speed, but unnecessary prefetching can consume bandwidth and server resources.

# 🗁 Navigation Best Practices

* Prefer `Link` for ordinary navigation.
* Use `useRouter()` for navigation triggered by application logic.
* Use `redirect()` for appropriate server-side redirects.
* Use `permanentRedirect()` when a resource has permanently moved.
* Use `usePathname()` for pathname-dependent UI.
* Use `useSearchParams()` for reading query parameters in Client Components.
* Use `useParams()` for dynamic route parameters in Client Components.
* Use URL parameters for shareable filters, sorting, and pagination.
* Avoid unnecessary manual prefetching.
* Use `router.replace()` when creating another browser history entry would be undesirable.
* Validate navigation destinations when they come from user-controlled input.
* Use semantic links for navigation and buttons for actions.
* Test browser Back and Forward behavior.
* Consider loading and error states during route transitions.

# 🗁 Common Mistakes

**Using useRouter inside a Server Component**

`useRouter()` is a Client Component hook.

For server-side redirects, use `redirect()` or another appropriate server-side navigation API.

**Importing navigation APIs from the wrong package**

For the App Router, import navigation APIs from:

```tsx
import { useRouter } from "next/navigation";
```

The older Pages Router uses `next/router`.

**Using buttons for ordinary navigation**

A link is more appropriate for navigation because it provides native browser behavior, accessibility, and open-in-new-tab support.

**Forgetting URL encoding**

Use `URLSearchParams` when constructing query strings instead of manually concatenating arbitrary user input.

**Assuming router.refresh() invalidates all caches**

Refreshing the current route does not automatically invalidate every cached resource.

Use the appropriate cache revalidation API when data must be invalidated.

**Using router.back() without considering navigation history**

A user may open a route directly without having a meaningful previous application page.

Provide a suitable fallback navigation when necessary.

**Ignoring active nested routes**

Comparing the pathname only with the root route can cause navigation links to appear inactive on nested pages.

# 🗁 Practical Exercises

**Exercise: Navigation menu**

Build a navigation menu using `Link` and `usePathname()`.

Highlight the active route and support nested routes.

**Exercise: Product navigation**

Create a product listing with dynamic routes and links to individual products.

**Exercise: Search functionality**

Build a search form that updates the URL with query parameters.

**Exercise: Product filters**

Implement category and sorting filters using `useSearchParams()` and `router.push()`.

**Exercise: Authentication navigation**

After a successful login, navigate to the dashboard using `router.replace()`.

**Exercise: Redirect handling**

Use `redirect()` to redirect unauthenticated users from a protected server-rendered page.

**Exercise: Browser history**

Build a small application that demonstrates `push()`, `replace()`, `back()`, and `forward()`.

# 🗁 Key Takeaways

* Next.js provides a navigation system integrated with the App Router.
* `Link` is the primary component for declarative navigation.
* `useRouter()` provides programmatic navigation methods.
* `router.push()` adds a browser history entry.
* `router.replace()` replaces the current history entry.
* `router.back()` and `router.forward()` navigate through browser history.
* `router.refresh()` requests fresh route data without automatically invalidating every cache.
* `redirect()` and `permanentRedirect()` handle server/framework-managed redirects.
* `usePathname()` reads the current pathname.
* `useSearchParams()` reads query parameters.
* `useParams()` reads dynamic route parameters.
* URL-based state makes filters, sorting, and pagination shareable.
* Prefetching can improve navigation performance.
