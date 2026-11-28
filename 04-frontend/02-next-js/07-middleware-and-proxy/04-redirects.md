# Redirects in Next.js

Redirects allow a Next.js application to send users from one URL to another.

When a redirect occurs, the browser navigates to a different URL.

For example, a user visits:

```text
https://example.com/old-page
```

The application redirects the browser to:

```text
https://example.com/new-page
```

The browser's address bar changes to the destination URL.

Redirects are commonly used for:

* URL migrations.
* Authentication flows.
* Moving users after form submissions.
* Replacing outdated pages.
* Protecting access to certain routes.
* Redirecting users based on request conditions.
* Handling missing or unavailable resources.
* Maintaining SEO when URLs change.

Next.js provides several ways to implement redirects, depending on where and when the redirect decision needs to happen.

# 🗁 Understanding Redirects

A redirect is an HTTP response that instructs the browser or another HTTP client to request a different URL.

A simplified workflow:

```text
Browser
   |
   | GET /old-page
   v
Next.js Application
   |
   | Redirect Response
   | Location: /new-page
   v
Browser
   |
   | GET /new-page
   v
Next.js Application
   |
   v
Render Destination Page
   |
   v
Browser Displays /new-page
```

The browser follows the redirect and updates its current URL.

# 🗁 Understanding HTTP Redirect Status Codes

HTTP defines several status codes for redirect responses.

| Status | Name | Meaning |
| --- | --- | --- |
| `301` | Moved Permanently | Resource has permanently moved |
| `302` | Found | Temporary redirect |
| `303` | See Other | Follow-up request should use GET |
| `307` | Temporary Redirect | Temporary redirect preserving the HTTP method |
| `308` | Permanent Redirect | Permanent redirect preserving the HTTP method |

The distinction between these status codes is important.

**301 and 302**

Historically, clients may change a POST request into a GET request when following a 301 or 302 redirect.

Their behavior is not suitable when preserving the original HTTP method is required.

**307 and 308**

These status codes preserve the original HTTP method and request body.

For example, a POST request redirected with a 307 remains a POST request when the redirect is followed.

**303**

A 303 redirect instructs the client to retrieve the destination using GET.

This is especially useful after successful form submissions.

# 🗁 Redirects in next.config.ts

Next.js supports static redirects through the `redirects()` configuration function.

This is useful when redirect rules are predictable and do not depend on runtime application logic.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/old-page",
        destination: "/new-page",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

Now visiting:

```text
/old-page
```

redirects the browser to:

```text
/new-page
```

The `permanent` property determines the redirect type:

* `true`: Permanent redirect using HTTP 308.
* `false`: Temporary redirect using HTTP 307.

# 🗁 Redirecting Multiple Routes

You can define multiple redirect rules in the `redirects()` array.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/old-home",
        destination: "/",
        permanent: true,
      },
      {
        source: "/old-blog",
        destination: "/blog",
        permanent: true,
      },
      {
        source: "/contact-us",
        destination: "/contact",
        permanent: false,
      },
    ];
  },
};

export default nextConfig;
```

Each rule independently maps an old URL to its destination.

This is useful when migrating an application to a new URL structure.

# 🗁 Dynamic Redirects

Redirect configuration supports dynamic path parameters.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/old-products/:id",
        destination: "/products/:id",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

Examples:

| Incoming URL | Destination |
| --- | --- |
| `/old-products/101` | `/products/101` |
| `/old-products/202` | `/products/202` |
| `/old-products/303` | `/products/303` |

The dynamic `:id` parameter is transferred to the destination.

# 🗁 Redirecting Nested Routes

You can redirect nested paths using the `:path*` modifier.

Example:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/old-blog/:path*",
        destination: "/blog/:path*",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

Examples:

| Incoming URL | Destination |
| --- | --- |
| `/old-blog` | `/blog` |
| `/old-blog/react` | `/blog/react` |
| `/old-blog/nextjs/routing` | `/blog/nextjs/routing` |

The `:path*` modifier matches zero or more path segments.

# 🗁 Redirecting with Query Parameters

Redirect rules can preserve query parameters and include additional parameters in the destination.

Example:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/old-search",
        destination: "/search",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

Request:

```text
/old-search?q=laptop&category=electronics
```

Destination:

```text
/search?q=laptop&category=electronics
```

The incoming query parameters are preserved when they are not overridden by destination parameters.

You can also define a destination query parameter:

```tsx
{
  source: "/legacy-search",
  destination: "/search?source=legacy",
  permanent: true,
}
```

Test query parameter combinations when designing complex redirect rules.

# 🗁 Redirects with has Conditions

The `has` property allows redirect rules to match specific request conditions.

Supported condition types include:

* `header`
* `cookie`
* `query`
* `host`

Example using a header:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/dashboard",
        has: [
          {
            type: "header",
            key: "x-app-version",
            value: "legacy",
          },
        ],
        destination: "/dashboard/legacy",
        permanent: false,
      },
    ];
  },
};

export default nextConfig;
```

When the incoming request contains:

```http
x-app-version: legacy
```

the browser is redirected to `/dashboard/legacy`.

Otherwise, this particular redirect rule does not match.

# 🗁 Redirects with missing Conditions

The `missing` property allows a redirect rule to match when a specified request condition is absent.

Example:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/dashboard",
        missing: [
          {
            type: "cookie",
            key: "session",
          },
        ],
        destination: "/login",
        permanent: false,
      },
    ];
  },
};

export default nextConfig;
```

This rule redirects requests to `/dashboard` when the session cookie is missing.

However, cookie presence alone does not establish that a session is valid.

Use trusted server-side authentication logic to validate the actual session and enforce permissions.

# 🗁 Redirecting Based on Hostname

You can use the incoming hostname to determine whether a redirect should happen.

Example:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/:path*",
        has: [
          {
            type: "host",
            value: "old.example.com",
          },
        ],
        destination: "https://example.com/:path*",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

This redirects requests from the old domain to the new domain while preserving the path.

Hostname matching is useful for:

* Domain migrations.
* Canonical domain enforcement.
* Legacy domain support.
* Multi-domain applications.

For more advanced host-dependent routing, Proxy can provide additional request-processing control.

# 🗁 Redirects with the redirect() Function

Next.js provides a `redirect()` function from `next/navigation`.

It can be used in:

* Server Components.
* Server Actions.
* Route Handlers.

Example:

```tsx
// app/dashboard/page.tsx

import { redirect } from "next/navigation";

export default function DashboardPage() {
  const isAuthenticated = false;

  if (!isAuthenticated) {
    redirect("/login");
  }

  return <h1>Dashboard</h1>;
}
```

When `redirect()` executes, Next.js stops rendering the current route and initiates navigation to the specified destination.

The function throws an internal control-flow exception to terminate rendering.

Do not swallow this exception inside a broad `try/catch` block.

# 🗁 Understanding redirect() Status Codes

The status code used by `redirect()` depends on the execution context.

| Context | Typical status |
| --- | --- |
| Server Component | 307 |
| Server Action | 303 |
| Route Handler | 307 |
| Streaming response | Client-side redirect handling |

For a permanent redirect, use `permanentRedirect()`.

`redirect()` is generally used for temporary navigation decisions.

# 🗁 Permanent Redirects with permanentRedirect()

Next.js provides `permanentRedirect()` for permanent navigation changes.

Import it from:

```tsx
import { permanentRedirect } from "next/navigation";
```

Example:

```tsx
// app/old-profile/page.tsx

import { permanentRedirect } from "next/navigation";

export default function OldProfilePage() {
  permanentRedirect("/profile");
}
```

This indicates that the resource has permanently moved.

The function typically produces an HTTP 308 redirect when a redirect response can be sent.

Use permanent redirects only when the destination is intended to remain the new location.

# 🗁 Redirecting After Form Submission

Redirects are commonly used after successful form submissions.

Example using a Server Action:

```tsx
// app/actions.ts

"use server";

import { redirect } from "next/navigation";

export async function createPost(formData: FormData) {
  const title = formData.get("title");

  if (typeof title !== "string" || !title.trim()) {
    throw new Error("A title is required.");
  }

  // Application-specific database operation.
  const post = await savePost({
    title,
  });

  redirect(`/posts/${post.id}`);
}
```

The form:

```tsx
// app/create-post/page.tsx

import { createPost } from "@/app/actions";

export default function CreatePostPage() {
  return (
    <form action={createPost}>
      <input
        type="text"
        name="title"
        placeholder="Post title"
        required
      />

      <button type="submit">
        Create Post
      </button>
    </form>
  );
}
```

After the post is successfully created, the user is redirected to its page.

`savePost()` represents application-specific database logic.

If validation fails, handle the error through an appropriate form-state or validation pattern instead of treating every error as a redirect.

# 🗁 Redirecting in Route Handlers

Route Handlers can redirect requests using `Response.redirect()` or the Next.js `redirect()` function.

Example using `Response.redirect()`:

```tsx
// app/api/old-route/route.ts

export async function GET(request: Request) {
  const destination = new URL(
    "/api/new-route",
    request.url
  );

  return Response.redirect(destination, 307);
}
```

This returns an HTTP redirect response.

You can also use `NextResponse.redirect()`:

```tsx
// app/api/old-route/route.ts

import { NextResponse } from "next/server";

export async function GET(request: Request) {
  return NextResponse.redirect(
    new URL("/api/new-route", request.url)
  );
}
```

Use the appropriate response API depending on whether you need standard Web API functionality or Next.js-specific response features.

# 🗁 Redirecting with Proxy

Proxy is useful when redirects depend on incoming request information.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  if (pathname === "/old-dashboard") {
    return NextResponse.redirect(
      new URL("/dashboard", request.url)
    );
  }

  return NextResponse.next();
}
```

This redirects users from `/old-dashboard` to `/dashboard`.

Proxy can inspect:

* Cookies.
* Headers.
* Query parameters.
* Request methods.
* Pathnames.
* Hostnames.

This makes it suitable for request-dependent redirects.

For new Next.js applications, use the modern `proxy.ts` convention rather than creating a new `middleware.ts` file.

# 🗁 Choosing the Right Redirect Method

Next.js provides several redirect mechanisms.

| Method | Best use case |
| --- | --- |
| `next.config.ts` redirects | Static URL migrations |
| `redirect()` | Server-side conditional navigation |
| `permanentRedirect()` | Permanent server-side navigation |
| `Response.redirect()` | Standard HTTP redirects in Route Handlers |
| `NextResponse.redirect()` | Redirects in Proxy or Route Handlers |
| `router.push()` | Client-side navigation with history |
| `router.replace()` | Client-side navigation without a new history entry |

Choose the method based on where the redirect decision belongs.

# 🗁 Client-Side Navigation with useRouter

In Client Components, Next.js provides `useRouter()` from `next/navigation`.

It supports imperative navigation.

Example:

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function LoginButton() {
  const router = useRouter();

  function handleLogin() {
    // Application-specific authentication logic.

    router.push("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}
```

`router.push()` adds a new entry to the browser's history.

The user can navigate back to the previous page using the browser's Back button.

# 🗁 Understanding router.replace()

`router.replace()` navigates to another route without adding a new history entry.

Example:

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function LoginPage() {
  const router = useRouter();

  function handleLogin() {
    // Application-specific authentication logic.

    router.replace("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Continue
    </button>
  );
}
```

Use `replace()` when returning to the previous page should not be part of the expected navigation flow.

For example, after completing a login process, you may not want the Back button to return the user to the login form.

# 🗁 router.push() vs router.replace()

| Feature | `router.push()` | `router.replace()` |
| --- | --- | --- |
| Navigation | Yes | Yes |
| Adds history entry | Yes | No |
| Replaces current entry | No | Yes |
| Browser Back behavior | Returns to previous entry | Skips replaced entry |
| Common use | Normal navigation | Replacing current navigation state |

Both methods are available through `useRouter()` in Client Components.

For simple navigation through links, prefer the Next.js `Link` component.

# 🗁 Redirecting with the Link Component

The `Link` component is the preferred way to navigate between routes using links.

Example:

```tsx
import Link from "next/link";

export default function HomePage() {
  return (
    <main>
      <h1>Welcome</h1>

      <Link href="/dashboard">
        Open Dashboard
      </Link>
    </main>
  );
}
```

`Link` provides declarative navigation and supports Next.js navigation optimizations.

It is not an HTTP redirect. It is a navigation mechanism.

Use it when the user intentionally selects a destination through the interface.

# 🗁 Redirecting from not-found Routes

Next.js provides `notFound()` for situations where a requested resource does not exist.

Example:

```tsx
// app/products/[id]/page.tsx

import { notFound } from "next/navigation";

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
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
```

`getProduct()` represents application-specific data-access logic.

`notFound()` renders the nearest applicable `not-found.tsx` UI and produces a 404 response when possible.

It is not the same as redirecting to another URL.

Use `notFound()` when the requested resource does not exist.

Use `redirect()` when the user should navigate to another destination.

# 🗁 Redirecting with External URLs

Next.js can redirect users to external websites.

Example:

```tsx
// app/external/page.tsx

import { redirect } from "next/navigation";

export default function ExternalPage() {
  redirect("https://example.com");
}
```

This navigates the user to the external destination.

However, never blindly redirect users to arbitrary URLs supplied through query parameters.

For example, this pattern is unsafe:

```tsx
redirect(searchParams.url);
```

An attacker could provide a URL that sends users to a malicious website.

Instead, validate the destination against an allowlist.

Example:

```tsx
import { redirect } from "next/navigation";

const allowedDestinations = new Set([
  "/dashboard",
  "/profile",
  "/settings",
]);

export function redirectToDestination(
  destination: string
) {
  if (!allowedDestinations.has(destination)) {
    redirect("/dashboard");
  }

  redirect(destination);
}
```

For external destinations, validate the complete origin as well as the URL.

# 🗁 Avoiding Redirect Loops

A redirect loop happens when routes repeatedly redirect to each other.

Example:

```text
/login
   |
   v
/dashboard
   |
   v
/login
   |
   v
/dashboard
   |
   v
...
```

This can happen when authentication conditions are incorrect.

Example of a problematic Proxy implementation:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  return NextResponse.redirect(
    new URL("/login", request.url)
  );
}
```

If the matcher includes `/login`, the login page may redirect to itself repeatedly.

A better implementation excludes the login route:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  if (pathname === "/login") {
    return NextResponse.next();
  }

  const session = request.cookies.get("session");

  if (!session) {
    return NextResponse.redirect(
      new URL("/login", request.url)
    );
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*", "/login"],
};
```

The example demonstrates excluding the login page from authentication redirects.

A complete authentication implementation must also validate sessions and enforce permissions server-side.

# 🗁 Redirects and SEO

Redirects are important for search engine optimization.

When changing a URL structure, permanent redirects help search engines understand that a resource has moved.

For example:

```text
Old URL:
https://example.com/old-blog

New URL:
https://example.com/blog
```

A permanent redirect communicates that the new URL is the preferred destination.

SEO considerations:

* Use permanent redirects for genuinely permanent URL changes.
* Use temporary redirects for temporary situations.
* Avoid redirect chains.
* Avoid redirect loops.
* Update internal links to point directly to the new URLs.
* Update canonical URLs when appropriate.
* Update XML sitemaps.
* Preserve relevant query parameters.
* Redirect obsolete URLs to their closest relevant replacement.
* Avoid redirecting unrelated missing pages to the homepage.

Redirects are not a replacement for a well-maintained URL architecture.

# 🗁 Redirect Execution Order

Next.js processes redirects at different stages depending on the mechanism used.

A simplified routing order is:

```text
Incoming Request
       |
       v
next.config.ts Headers
       |
       v
next.config.ts Redirects
       |
       v
Proxy
       |
       v
Configured Rewrites
       |
       v
Filesystem and Dynamic Routes
       |
       v
Route Rendering or Response
```

Important distinctions:

* Redirects configured in `next.config.ts` execute before Proxy.
* Proxy can make request-dependent redirect decisions.
* `redirect()` executes when the relevant server-side application code runs.
* Client-side navigation is handled through Next.js navigation APIs.

Understanding these differences helps when diagnosing unexpected navigation behavior.

# 🗁 Common Redirect Mistakes

**Using permanent redirects for temporary changes**

A permanent redirect can be cached by browsers and intermediaries.

Use a temporary redirect when the destination may change again.

**Creating redirect loops**

Ensure that the destination does not satisfy the same redirect condition repeatedly.

**Redirecting to untrusted URLs**

Validate user-provided destinations before redirecting.

**Using the wrong status code**

Use 307 or 308 when preserving the original HTTP method is important.

**Using redirects instead of rewrites**

If the browser should retain the original URL, use a rewrite.

**Swallowing redirect exceptions**

Do not catch and suppress the control-flow exception produced by `redirect()`.

**Ignoring authentication boundaries**

A redirect to a login page is not a substitute for authorization checks in protected operations.

**Creating redirect chains**

Redirect old URLs directly to their final destinations whenever possible.

# 🗁 Debugging Redirects

When a redirect behaves unexpectedly, inspect:

* The incoming request URL.
* The redirect destination.
* The HTTP status code.
* The response `Location` header.
* The `next.config.ts` redirect configuration.
* Proxy conditions and matchers.
* Authentication cookies.
* Query parameter handling.
* Existing redirect chains.
* Browser network requests.

You can inspect a redirect using `curl`:

```bash
curl -I https://example.com/old-page
```

To follow redirects and inspect the final response:

```bash
curl -IL https://example.com/old-page
```

The `-I` option requests response headers, while `-L` follows redirects.

For browser-side navigation, inspect the browser's Network panel and observe document requests and navigation events.

# 🗁 Best Practices

* Use `next.config.ts` for predictable static redirects.
* Use `redirect()` for server-side conditional navigation.
* Use `permanentRedirect()` for permanent server-side navigation.
* Use Proxy for request-dependent redirects.
* Use `router.push()` for client-side navigation that should add history.
* Use `router.replace()` when replacing the current history entry.
* Prefer `Link` for ordinary navigation links.
* Use 307 and 308 when preserving the HTTP method is important.
* Use 303 for Post/Redirect/Get workflows.
* Validate external redirect destinations.
* Prevent redirect loops.
* Avoid unnecessary redirect chains.
* Update internal links after URL migrations.
* Keep authentication and authorization checks separate from navigation behavior.
* Test redirects using both browsers and HTTP clients.

# 🗁 Practical Exercises

**Exercise: Basic Redirect**

* Create `/old-page`.
* Configure a redirect to `/new-page`.
* Verify that the browser URL changes.

**Exercise: Multiple Redirects**

* Create several old routes.
* Redirect each to its replacement.
* Test temporary and permanent redirects.

**Exercise: Dynamic Redirects**

* Create an old product URL structure.
* Redirect `/old-products/:id` to `/products/:id`.
* Test multiple product IDs.

**Exercise: Redirect with Query Parameters**

* Redirect `/old-search` to `/search`.
* Preserve incoming query parameters.
* Add an additional destination parameter.

**Exercise: Server-Side Redirect**

* Use `redirect()` in a Server Component.
* Redirect unauthenticated users to `/login`.
* Validate the session independently.

**Exercise: Form Submission Redirect**

* Create a Server Action.
* Process a form submission.
* Save the record.
* Redirect to the newly created resource.

**Exercise: Client-Side Navigation**

* Implement `router.push()`.
* Implement `router.replace()`.
* Compare browser Back behavior.

**Exercise: Proxy Redirect**

* Create `proxy.ts`.
* Redirect an old route to a new route.
* Add a cookie-based condition.
* Prevent redirects from affecting the login route.

**Exercise: Redirect Loop Prevention**

* Create two routes with conflicting redirect rules.
* Observe the loop.
* Correct the conditions.

**Exercise: SEO URL Migration**

* Create a legacy URL structure.
* Configure permanent redirects.
* Update internal links.
* Verify that redirect chains do not exist.

# 🗁 Key Takeaways

* Redirects send users from one URL to another.
* The browser address bar changes after a redirect.
* HTTP defines several redirect status codes, including 301, 302, 303, 307, and 308.
* `next.config.ts` supports static redirect rules.
* `redirect()` handles conditional server-side navigation.
* `permanentRedirect()` handles permanent server-side navigation.
* `NextResponse.redirect()` supports redirects in Proxy and Route Handlers.
* `router.push()` adds a browser history entry.
* `router.replace()` replaces the current history entry.
* `Link` is preferred for ordinary navigation.
* `notFound()` handles missing resources rather than redirecting.
* External redirect destinations must be validated.
* Redirect loops and chains should be avoided.
* Permanent redirects are useful for URL migrations and SEO.
* Choose the redirect mechanism based on where the decision belongs.
