# Next.js Dynamic Rendering

Dynamic Rendering is a rendering strategy in which Next.js generates a route's output at request time rather than relying exclusively on previously generated static output.

It is particularly useful when a page depends on information that can change between requests or differs from one visitor to another.

Common examples include:

* User dashboards.
* Account profile pages.
* Shopping carts.
* Personalized product recommendations.
* Authentication-dependent pages.
* Pages displaying request-specific information.
* Search results based on request parameters.

# 🗁 What Is Dynamic Rendering?

Dynamic Rendering means that Next.js renders a route when a request arrives.

Unlike Static Rendering, where eligible route output can be generated ahead of time, Dynamic Rendering allows the server to access request-specific information while producing the response.

Consider an application with a dashboard:

```tsx
// app/dashboard/page.tsx

import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  return (
    <main>
      <h1>Dashboard</h1>

      <p>
        Session: {session?.value ?? "No session"}
      </p>
    </main>
  );
}
```

The page accesses cookies associated with the incoming request.

Because the output depends on request-specific information, it requires dynamic rendering in the normal App Router rendering model.

# 🗁 Static Rendering vs Dynamic Rendering

The primary difference is when the route output is generated.

```text
STATIC RENDERING

Build / Prerendering
        |
        v
  Generated Output
        |
        v
    User Request
        |
        v
  Reused Output


DYNAMIC RENDERING

    User Request
        |
        v
  Request Processing
        |
        v
   Server Rendering
        |
        v
    HTML Response
        |
        v
       Browser
```

| Feature | Static Rendering | Dynamic Rendering |
| --- | --- | --- |
| Rendering | Ahead of requests | At request time |
| Request-specific data | Not suitable for shared output | Supported |
| Personalization | Requires a separate strategy | Naturally supported |
| Server execution | Primarily during prerendering | During requests |
| Typical use | Blogs and documentation | Dashboards and user accounts |

Dynamic Rendering does not mean that every operation must always be repeated. Data caching, request memoization, and other caching mechanisms can still reduce unnecessary work.

# 🗁 How Next.js Determines Dynamic Rendering

The App Router determines whether a route can be prerendered based on its code, data dependencies, and rendering configuration.

Certain APIs and operations introduce request-time dependencies.

Important examples include:

* `cookies()`
* `headers()`
* Request-dependent `searchParams`
* Uncached data access in rendering contexts.
* Explicit dynamic rendering configuration.

For example:

```tsx
// app/profile/page.tsx

import { headers } from "next/headers";

export default async function ProfilePage() {
  const headersList = await headers();

  const userAgent = headersList.get("user-agent");

  return (
    <main>
      <h1>Profile</h1>
      <p>User agent: {userAgent}</p>
    </main>
  );
}
```

The `headers()` API reads information from the incoming request.

Consequently, the route needs request-time rendering.

**Important:** A Server Component does not automatically make a route dynamic. A route can use Server Components and still be statically rendered.

# 🗁 Dynamic Rendering with cookies()

Cookies allow a server-rendered page to access information stored in the incoming request.

This is commonly used for authentication and personalization.

Example:

```tsx
// app/account/page.tsx

import { cookies } from "next/headers";

export default async function AccountPage() {
  const cookieStore = await cookies();

  const theme = cookieStore.get("theme")?.value;

  return (
    <main>
      <h1>Account Settings</h1>

      <p>
        Selected Theme: {theme ?? "Default"}
      </p>
    </main>
  );
}
```

The `cookies()` API is asynchronous in modern Next.js versions, so it should be awaited.

Cookies are useful for:

* Authentication sessions.
* User preferences.
* Shopping cart identifiers.
* Language preferences.
* Other request-specific settings.

# 🗁 Dynamic Rendering with headers()

The `headers()` API provides access to incoming HTTP request headers.

Example:

```tsx
// app/device/page.tsx

import { headers } from "next/headers";

export default async function DevicePage() {
  const headersList = await headers();

  const userAgent = headersList.get("user-agent");

  return (
    <main>
      <h1>Request Information</h1>

      <p>
        User Agent: {userAgent ?? "Unknown"}
      </p>
    </main>
  );
}
```

Possible use cases include:

* Reading forwarded request information.
* Inspecting content negotiation headers.
* Accessing request metadata.
* Integrating with reverse proxies.

Avoid using request headers as a replacement for proper authentication or authorization.

# 🗁 Dynamic Rendering with searchParams

The `searchParams` prop allows a page to access URL query parameters.

For example:

```text
/products?category=electronics&sort=price
```

The page can read these values:

```tsx
// app/products/page.tsx

interface ProductsPageProps {
  searchParams: Promise<{
    category?: string;
    sort?: string;
  }>;
}

export default async function ProductsPage({
  searchParams,
}: ProductsPageProps) {
  const { category, sort } = await searchParams;

  return (
    <main>
      <h1>Products</h1>

      <p>Category: {category ?? "All"}</p>
      <p>Sort: {sort ?? "Default"}</p>
    </main>
  );
}
```

The `searchParams` prop is asynchronous in modern Next.js App Router versions.

Using request-specific search parameters makes the page dependent on the incoming request.

This is useful for:

* Search pages.
* Filtering.
* Sorting.
* Pagination.
* Dynamic result pages.

# 🗁 Dynamic Rendering with Uncached Data Fetching

A route may need to retrieve fresh data from an external API during each request.

For example:

```tsx
// app/live-products/page.tsx

interface Product {
  id: number;
  name: string;
  price: number;
}

export default async function LiveProductsPage() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const products: Product[] = await response.json();

  return (
    <main>
      <h1>Live Products</h1>

      {products.map((product) => (
        <article key={product.id}>
          <h2>{product.name}</h2>
          <p>${product.price}</p>
        </article>
      ))}
    </main>
  );
}
```

The `cache: "no-store"` option tells Next.js not to use the persistent Data Cache for this fetch.

This is appropriate when the application requires fresh data for each request.

However, it does not mean that every possible layer of caching in the infrastructure is disabled. CDN, reverse-proxy, browser, and upstream API caching are separate concerns.

# 🗁 Forcing Dynamic Rendering

Next.js provides route segment configuration for explicitly selecting dynamic rendering.

Example:

```tsx
// app/dashboard/page.tsx

export const dynamic = "force-dynamic";

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>
    </main>
  );
}
```

The `force-dynamic` option forces the route to be dynamically rendered.

It is useful when the route must always be processed at request time.

However, do not use it automatically for every page. Use the rendering strategy that matches the page's actual requirements.

# 🗁 Dynamic Routes and Dynamic Rendering

Dynamic routes and Dynamic Rendering are different concepts.

**Dynamic Routes**

Dynamic Routes use parameters in the URL.

Example:

```text
/products/[id]
/users/[username]
/blog/[slug]
```

**Dynamic Rendering**

Dynamic Rendering determines when the route output is generated.

A dynamic route can still be statically prerendered using `generateStaticParams()`.

For example:

```tsx
// app/products/[id]/page.tsx

interface ProductPageProps {
  params: Promise<{
    id: string;
  }>;
}

export async function generateStaticParams() {
  return [
    { id: "101" },
    { id: "102" },
  ];
}

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  return (
    <main>
      <h1>Product {id}</h1>
    </main>
  );
}
```

This dynamic route can be prerendered for the specified IDs.

The presence of `[id]` in the folder name does not automatically mean Dynamic Rendering.

# 🗁 Dynamic Rendering with Authentication

Authentication is one of the most common reasons for using Dynamic Rendering.

A dashboard might need to identify the current user before displaying information.

Example:

```tsx
// app/dashboard/page.tsx

import { cookies } from "next/headers";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  if (!session) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome back!</p>
    </main>
  );
}
```

This example checks whether a session cookie exists.

In a real application, checking for a cookie alone is insufficient. The application must validate the session against a trusted authentication system and verify the user's authorization before accessing protected data.

A typical authentication workflow looks like this:

```text
User Request
     |
     v
Read Session Cookie
     |
     v
Validate Session
     |
     v
Is Session Valid?
     |
  +--+--+
  |     |
 Yes    No
  |     |
  v     v
Load   Redirect
Data   to Login
  |
  v
Render Dashboard
```

# 🗁 Dynamic Rendering and Personalization

Dynamic Rendering is useful when different users should receive different content.

For example, an e-commerce application may display a personalized dashboard.

```tsx
// app/account/page.tsx

import { cookies } from "next/headers";

export default async function AccountPage() {
  const cookieStore = await cookies();

  const userId = cookieStore.get("user-id")?.value;

  if (!userId) {
    return <h1>Guest Account</h1>;
  }

  return (
    <main>
      <h1>Your Account</h1>
      <p>Account ID: {userId}</p>
    </main>
  );
}
```

In production, the user ID should come from a validated session rather than being trusted directly from an arbitrary cookie.

Personalized output must be handled carefully to prevent one user's private information from being served to another user through shared caches.

# 🗁 Dynamic Rendering and Caching

Dynamic Rendering does not mean that caching is unavailable.

Next.js has multiple caching mechanisms that serve different purposes.

| Mechanism | Purpose |
| --- | --- |
| Request memoization | Reuses equivalent data requests within a rendering lifecycle where supported |
| Data Cache | Stores reusable results from supported data-fetching operations |
| Full Route Cache | Stores prerendered route output |
| Router Cache | Stores route segments in the client-side navigation system |

A dynamically rendered route can still use cached data.

For example:

```tsx
// app/dashboard/page.tsx

import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  const response = await fetch(
    "https://api.example.com/public/settings",
    {
      cache: "force-cache",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch settings");
  }

  const settings = await response.json();

  return (
    <main>
      <h1>Dashboard</h1>

      <p>
        Session: {session ? "Available" : "Missing"}
      </p>

      <p>Site Name: {settings.siteName}</p>
    </main>
  );
}
```

The route can be dynamically rendered because it reads request cookies, while the public settings data can be cached.

This separation is important for building efficient applications.

# 🗁 Dynamic Rendering and Streaming

Dynamic pages can use Streaming to send content progressively rather than waiting for every part of the page to finish rendering.

Next.js supports Streaming through:

* `loading.tsx`.
* React Suspense.
* Asynchronous Server Components.

Example:

```tsx
// app/dashboard/page.tsx

import { Suspense } from "react";

async function UserInformation() {
  const response = await fetch(
    "https://api.example.com/user",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch user information");
  }

  const user = await response.json();

  return <h2>Welcome, {user.name}</h2>;
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<p>Loading user information...</p>}>
        <UserInformation />
      </Suspense>
    </main>
  );
}
```

The Suspense boundary allows the surrounding page content to be rendered while the asynchronous component is loading.

The exact timing of streamed output depends on the route's rendering behavior and the location of the Suspense boundaries.

# 🗁 When Should You Use Dynamic Rendering?

Choose Dynamic Rendering when the page depends on information that must be evaluated during the request.

Common scenarios include:

**User dashboards**

Each authenticated user sees their own data.

**Shopping carts**

The contents depend on the current user's session.

**Account settings**

Preferences and account details are user-specific.

**Search results**

The response depends on request query parameters.

**Authorization-dependent pages**

The server must verify permissions before returning protected content.

**Live or frequently changing data**

The page needs fresh information instead of previously generated output.

# 🗁 Common Mistakes

**Assuming every dynamic route requires Dynamic Rendering**

A route such as `/products/[id]` can be statically prerendered using `generateStaticParams()`.

**Assuming Dynamic Rendering disables all caching**

Data caching can still be used inside a dynamically rendered route.

**Using cookies without validating sessions**

A cookie value should not be treated as proof of authentication without server-side validation.

**Caching personalized output publicly**

Shared caching of user-specific information can expose private data.

**Using `force-dynamic` everywhere**

Forcing every route to be dynamic can increase unnecessary server work.

**Forgetting to await request APIs**

Modern Next.js uses asynchronous request APIs such as `cookies()`, `headers()`, `params`, and `searchParams` in their applicable contexts.

**Confusing dynamic rendering with client rendering**

Dynamic Rendering happens on the server at request time. Client Components are a React component architecture and can still be prerendered on the server.

# 🗁 Practical Exercises

**Exercise: Dynamic dashboard**

Create a dashboard that reads a session cookie and displays account information.

**Exercise: Request headers**

Build a page that reads the incoming user-agent header.

**Exercise: Search page**

Create a page that reads query parameters and displays filtered results.

**Exercise: Uncached data**

Fetch information with `cache: "no-store"` and inspect how the route behaves.

**Exercise: Mixed caching**

Create a dynamic dashboard that reads session information while fetching public settings with `cache: "force-cache"`.

**Exercise: Authentication**

Implement server-side session validation and redirect unauthenticated users to a login page.

**Exercise: Streaming**

Use Suspense to stream an asynchronous component inside a dynamically rendered page.

# 🗁 Key Takeaways

* Dynamic Rendering generates route output at request time.
* It is useful for personalized and request-dependent pages.
* `cookies()` and `headers()` provide access to incoming request information.
* `searchParams` allows pages to read URL query parameters.
* `cache: "no-store"` prevents a fetch from using the persistent Next.js Data Cache.
* `dynamic = "force-dynamic"` explicitly opts a route into dynamic rendering.
* Dynamic Routes and Dynamic Rendering are different concepts.
* Dynamic routes can be statically prerendered.
* Dynamic Rendering does not automatically disable every caching mechanism.
* Authentication and authorization should be handled securely on the server.
* Streaming can improve the perceived loading experience of dynamic pages.
