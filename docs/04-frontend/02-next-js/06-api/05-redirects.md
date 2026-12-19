# Redirects in Next.js

Redirects are used to send users from one URL to another.

They are an essential part of web application navigation and are commonly used for:

* Redirecting unauthenticated users to a login page.
* Moving users after successful form submissions.
* Redirecting old URLs to new URLs.
* Handling renamed or removed pages.
* Redirecting users based on application conditions.
* Managing authentication and authorization workflows.
* Preventing access to unavailable resources.

Next.js provides several ways to implement redirects, depending on where and when the redirect needs to happen.

# 🗁 Understanding HTTP Redirects

An HTTP redirect is a server response that instructs the client to navigate to another URL.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-page
```

The `Location` header contains the destination URL.

The browser receives the redirect response and requests the destination.

A redirect response usually contains:

* An HTTP status code.
* A `Location` response header.
* An optional response body.

# 🗁 Understanding Redirect Status Codes

HTTP defines several redirect status codes.

| Status Code | Name | Purpose |
| --- | --- | --- |
| `301` | Moved Permanently | Resource has permanently moved |
| `302` | Found | Temporary redirect |
| `303` | See Other | Redirects to another resource, commonly using GET |
| `304` | Not Modified | Uses a cached representation; not a navigation redirect |
| `307` | Temporary Redirect | Temporary redirect preserving the request method |
| `308` | Permanent Redirect | Permanent redirect preserving the request method |

The distinction between `302` and `307`, and between `301` and `308`, is important.

* `301` and `302` have historical behavior that can allow clients to change a POST request into a GET request.
* `307` and `308` preserve the original HTTP method and request body.

Use the appropriate status code according to the intended behavior.

# 🗁 Understanding Redirects in Next.js

Next.js provides multiple redirect mechanisms.

| Method | Common Use Case |
| --- | --- |
| `redirect()` | Redirect during rendering or server-side application logic |
| `permanentRedirect()` | Permanently redirect from application code |
| `NextResponse.redirect()` | Redirect in Route Handlers or Proxy |
| `redirects()` in `next.config.ts` | Configure URL redirects centrally |
| `useRouter().push()` | Client-side navigation |
| `useRouter().replace()` | Client-side navigation without adding history |

Each method serves a different purpose.

# 🗁 Using redirect()

The `redirect()` function is provided by `next/navigation`.

It redirects users to another URL from supported server-side contexts.

Import it:

```tsx
import { redirect } from "next/navigation";
```

Example:

```tsx
// app/dashboard/page.tsx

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

When the condition is true, Next.js redirects the user to `/login`.

The component does not continue rendering its normal page content after the redirect.

# 🗁 Where redirect() Can Be Used

The `redirect()` function is commonly used in:

* Server Components.
* Server Actions.
* Route Handlers.
* Other supported server-side application logic.

Example in a Server Component:

```tsx
import { redirect } from "next/navigation";

export default async function ProfilePage() {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  return <h1>Welcome, {user.name}</h1>;
}
```

Example in a Server Action:

```tsx
// app/actions.ts

"use server";

import { redirect } from "next/navigation";

export async function createPost(formData: FormData) {
  const title = formData.get("title");

  const post = await savePost({
    title: String(title),
  });

  redirect(`/posts/${post.id}`);
}
```

After creating the post, the user is redirected to its page.

# 🗁 Redirect Behavior in Server Actions

When `redirect()` is called inside a Server Action, Next.js uses a redirect response appropriate for the action flow.

A successful Server Action commonly redirects using HTTP `303 See Other` behavior.

This is useful for the Post/Redirect/Get pattern:

```text
Browser
   |
   | POST /create-post
   v
Server Action
   |
   | Save post
   | Redirect to /posts/123
   v
Browser
   |
   | GET /posts/123
   v
Post Page
```

This prevents a page refresh from simply resubmitting the original form POST in the normal navigation flow.

# 🗁 Understanding redirect() as Control Flow

`redirect()` works by terminating the current rendering or execution flow through a special framework mechanism.

It is not an ordinary function that returns a destination value.

Avoid swallowing it inside a broad `try/catch`.

Incorrect:

```tsx
import { redirect } from "next/navigation";

export default async function Page() {
  try {
    const user = await getCurrentUser();

    if (!user) {
      redirect("/login");
    }
  } catch {
    return <p>Something went wrong.</p>;
  }

  return <h1>Dashboard</h1>;
}
```

The broad `catch` can accidentally catch the redirect control-flow exception.

Better:

```tsx
import { redirect } from "next/navigation";

export default async function Page() {
  let user;

  try {
    user = await getCurrentUser();
  } catch {
    return <p>Unable to load user information.</p>;
  }

  if (!user) {
    redirect("/login");
  }

  return <h1>Dashboard</h1>;
}
```

Keep redirect calls outside broad error-catching blocks.

# 🗁 Using permanentRedirect()

Next.js provides `permanentRedirect()` for permanent redirects from application code.

Import it:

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

This permanently redirects the old profile URL to the new one.

`permanentRedirect()` uses HTTP `308 Permanent Redirect` behavior.

Use it when the old URL should no longer be the canonical destination.

# 🗁 redirect() vs permanentRedirect()

Both functions redirect users, but their intended permanence differs.

| Feature | redirect() | permanentRedirect() |
| --- | --- | --- |
| Purpose | General redirect | Permanent redirect |
| Status code | Usually `307` outside Server Actions | `308` |
| Server Action behavior | Uses `303` behavior | Uses `303` behavior |
| Typical use | Authentication and conditional navigation | Permanently changed URLs |

Choose the function based on the intended redirect semantics.

# 🗁 Using NextResponse.redirect()

Next.js provides `NextResponse` from `next/server`.

It can create redirect responses in Route Handlers and Proxy.

Example:

```tsx
// app/api/old-route/route.ts

import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.redirect(
    new URL("/new-route", "https://example.com"),
    307
  );
}
```

For an application-relative destination, you can also use the incoming request URL:

```tsx
// app/api/old-route/route.ts

import { NextResponse } from "next/server";

export async function GET(request: Request) {
  const destination = new URL("/new-route", request.url);

  return NextResponse.redirect(destination);
}
```

This creates a redirect response with the destination in the `Location` header.

The default redirect status is temporary. Specify a status explicitly when the required behavior is important.

# 🗁 Redirecting in Route Handlers

Route Handlers can return redirects using either the standard `Response` API or `NextResponse`.

Example using `Response.redirect()`:

```tsx
// app/api/redirect/route.ts

export async function GET(request: Request) {
  const destination = new URL("/dashboard", request.url);

  return Response.redirect(destination, 307);
}
```

Example using `NextResponse`:

```tsx
import { NextResponse } from "next/server";

export async function GET(request: Request) {
  const destination = new URL("/dashboard", request.url);

  return NextResponse.redirect(destination, 307);
}
```

Both approaches are useful.

Use `NextResponse` when you also need Next.js-specific response functionality.

# 🗁 Redirecting Based on Authentication

A common use case is redirecting unauthenticated users to a login page.

Example:

```tsx
// app/dashboard/page.tsx

import { redirect } from "next/navigation";
import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const sessionCookie = cookieStore.get("session");

  if (!sessionCookie) {
    redirect("/login");
  }

  const session = await validateSession(
    sessionCookie.value
  );

  if (!session) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>
    </main>
  );
}
```

The important step is validating the session rather than merely checking whether a cookie exists.

In a real application, `validateSession()` should verify the session against the authoritative session store.

# 🗁 Preserving the Intended Destination

After authentication, it is often useful to return users to the page they originally wanted to access.

Example:

```tsx
import { redirect } from "next/navigation";
import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  if (!session) {
    redirect("/login?next=%2Fdashboard");
  }

  return <h1>Dashboard</h1>;
}
```

After login, the application can redirect to the intended destination.

However, never blindly redirect to an arbitrary URL received from a query parameter.

Validate the destination to prevent open redirect vulnerabilities.

A simple local-path validation helper:

```tsx
function getSafeRedirectPath(value: string | null) {
  if (!value) {
    return "/dashboard";
  }

  if (
    !value.startsWith("/") ||
    value.startsWith("//") ||
    value.includes("\\")
  ) {
    return "/dashboard";
  }

  return value;
}
```

For production applications, use a carefully defined allowlist of valid destinations when appropriate.

# 🗁 Configuring Redirects in next.config.ts

Next.js supports centralized redirect configuration through `next.config.ts`.

This is useful when URLs change permanently or temporarily.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/old-about",
        destination: "/about",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

When a user visits `/old-about`, Next.js redirects them to `/about`.

The `permanent` option determines the redirect behavior:

* `true` uses a permanent `308` redirect.
* `false` uses a temporary `307` redirect.

# 🗁 Redirecting Multiple Routes

You can configure multiple redirects in the same `redirects()` function.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/old-blog",
        destination: "/blog",
        permanent: true,
      },
      {
        source: "/old-contact",
        destination: "/contact",
        permanent: true,
      },
      {
        source: "/temporary-page",
        destination: "/new-page",
        permanent: false,
      },
    ];
  },
};

export default nextConfig;
```

This keeps URL migration rules centralized instead of scattering them across components.

# 🗁 Dynamic Redirects

Redirect configuration supports dynamic path parameters.

Example:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/old-blog/:slug",
        destination: "/blog/:slug",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

Examples:

| Old URL | New URL |
| --- | --- |
| `/old-blog/react` | `/blog/react` |
| `/old-blog/nextjs` | `/blog/nextjs` |
| `/old-blog/typescript` | `/blog/typescript` |

Dynamic segments allow one rule to handle many URLs.

# 🗁 Wildcard Redirects

Wildcards can match multiple path segments.

Example:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/old-docs/:path*",
        destination: "/docs/:path*",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

This can redirect:

* `/old-docs`
* `/old-docs/react`
* `/old-docs/react/hooks`

to their corresponding new locations.

# 🗁 Conditional Redirects

Next.js redirect configuration can use conditions such as headers, cookies, and query values.

Example using a header condition:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/legacy",
        has: [
          {
            type: "header",
            key: "x-legacy-client",
            value: "true",
          },
        ],
        destination: "/legacy-client",
        permanent: false,
      },
    ];
  },
};

export default nextConfig;
```

This redirect applies when the request matches the specified header condition.

Conditional redirect rules are useful for migration and compatibility scenarios.

# 🗁 Client-Side Redirects with useRouter()

For interactive client-side navigation, Next.js provides `useRouter()` from `next/navigation`.

Example:

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function LoginButton() {
  const router = useRouter();

  function handleLogin() {
    router.push("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Continue
    </button>
  );
}
```

`router.push()` navigates to another route and adds a browser history entry.

This is client-side navigation, not an HTTP redirect response.

Use it when navigation depends on a client-side interaction.

# 🗁 Understanding router.replace()

The `replace()` method navigates to another route without adding a new browser history entry.

Example:

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function LoginForm() {
  const router = useRouter();

  function handleLoginSuccess() {
    router.replace("/dashboard");
  }

  return (
    <button onClick={handleLoginSuccess}>
      Complete Login
    </button>
  );
}
```

The user cannot return to the previous route using the browser's Back button through the history entry that was replaced.

Common use cases include:

* Removing a temporary authentication route.
* Replacing a completed onboarding step.
* Preventing navigation back to a form after completion.

# 🗁 router.push() vs router.replace()

| Feature | `push()` | `replace()` |
| --- | --- | --- |
| Navigation | Client-side | Client-side |
| Adds history entry | Yes | No |
| Back button | Can return to previous entry | Previous entry was replaced |
| Common use | Normal navigation | Replacing current route |

Both methods are available through `useRouter()` in Client Components.

# 🗁 Redirecting with Redirecting Conditions in Proxy

Proxy can inspect requests and redirect users before a route is processed.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const session = request.cookies.get("session");

  if (
    request.nextUrl.pathname.startsWith("/dashboard") &&
    !session
  ) {
    const loginUrl = new URL("/login", request.url);

    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

This example checks whether a session cookie exists.

It does not validate the session itself.

For security-sensitive authorization, validate the actual session and permissions in the server-side data-access or authorization layer as well.

Proxy is useful for request-level routing decisions, but it should not be the only security boundary.

# 🗁 Redirecting with Search Parameters

Sometimes a redirect should preserve or modify query parameters.

Example:

```tsx
import { NextResponse } from "next/server";

export async function GET(request: Request) {
  const currentUrl = new URL(request.url);

  const destination = new URL("/search", request.url);

  const query = currentUrl.searchParams.get("q");

  if (query) {
    destination.searchParams.set("q", query);
  }

  return NextResponse.redirect(destination);
}
```

A request such as:

```text
/api/search?q=react
```

is redirected to:

```text
/search?q=react
```

Using the URL API is safer and easier to maintain than manually concatenating URL strings.

# 🗁 Understanding Redirect Loops

A redirect loop occurs when two or more URLs continuously redirect to one another.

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
```

This can happen when:

* Authentication conditions are incorrect.
* Redirect rules conflict.
* Middleware or Proxy logic redirects repeatedly.
* URL normalization is inconsistent.

To prevent redirect loops:

* Define clear authentication conditions.
* Exclude login and public routes from inappropriate redirect rules.
* Avoid overlapping redirect configuration.
* Test both authenticated and unauthenticated requests.
* Inspect redirect chains in browser developer tools.

# 🗁 Redirecting vs Rewriting

Redirects and rewrites are different routing mechanisms.

A redirect tells the browser to navigate to another URL.

A rewrite internally serves another destination without changing the URL shown in the browser.

| Feature | Redirect | Rewrite |
| --- | --- | --- |
| Browser URL changes | Yes | No |
| New navigation request | Usually yes | No external navigation required |
| Uses `Location` header | Yes | No |
| Common use | URL migration | Internal routing |

Example redirect:

```tsx
import { redirect } from "next/navigation";

redirect("/new-page");
```

Example rewrite:

```tsx
// next.config.ts

const nextConfig = {
  async rewrites() {
    return [
      {
        source: "/products",
        destination: "/internal/products",
      },
    ];
  },
};

export default nextConfig;
```

A rewrite keeps `/products` visible in the browser while Next.js serves the destination internally.

# 🗁 Choosing the Correct Redirect Method

Use the following decision guide:

| Requirement | Recommended Method |
| --- | --- |
| Redirect during Server Component rendering | `redirect()` |
| Permanently move a resource in application logic | `permanentRedirect()` |
| Redirect from a Route Handler | `NextResponse.redirect()` or `Response.redirect()` |
| Configure permanent URL migrations | `next.config.ts` redirects |
| Navigate after a client interaction | `router.push()` |
| Replace the current client-side history entry | `router.replace()` |
| Redirect based on incoming request conditions | Proxy |

Choosing the right method keeps routing logic predictable and maintainable.

# 🗁 Redirect Best Practices

* Use permanent redirects only when a URL has genuinely moved permanently.
* Use temporary redirects for temporary navigation conditions.
* Prefer centralized configuration for large URL migrations.
* Use `redirect()` for server-side conditional navigation.
* Use `router.push()` for client-side interaction.
* Validate dynamic redirect destinations.
* Prevent open redirect vulnerabilities.
* Avoid redirect loops.
* Preserve query parameters when necessary.
* Do not rely on Proxy alone for authorization.
* Use the correct HTTP status code when preserving request methods matters.
* Test redirects with both GET and POST requests where relevant.
* Remember that redirects and rewrites have different browser behavior.

# 🗁 Practical Exercises

**Exercise: Basic Redirect**

* Create an old route.
* Use `redirect()` to navigate to a new route.
* Verify the destination.

**Exercise: Permanent Redirect**

* Create an old profile route.
* Use `permanentRedirect()`.
* Inspect the HTTP status code.

**Exercise: Route Handler Redirect**

* Create an API endpoint.
* Redirect requests to another URL using `NextResponse.redirect()`.
* Inspect the `Location` response header.

**Exercise: Centralized Redirect Configuration**

* Configure multiple redirects in `next.config.ts`.
* Add a permanent redirect.
* Add a temporary redirect.
* Test each URL.

**Exercise: Authentication Redirect**

* Create a protected dashboard.
* Read the session cookie.
* Validate the session.
* Redirect unauthenticated users to login.
* Return authenticated users to the dashboard.

**Exercise: Client-Side Navigation**

* Create a Client Component.
* Use `router.push()` after a button click.
* Use `router.replace()` in another example.
* Compare browser history behavior.

**Exercise: Redirect Loop Prevention**

* Create two routes with conflicting redirect conditions.
* Observe the redirect loop.
* Correct the conditions.
* Verify that navigation works normally.

# 🗁 Key Takeaways

* Redirects send clients from one URL to another.
* HTTP redirect behavior is determined by status codes and the `Location` header.
* `redirect()` handles conditional server-side navigation.
* `permanentRedirect()` creates permanent redirects.
* `NextResponse.redirect()` is useful in Route Handlers and Proxy.
* `next.config.ts` supports centralized redirect configuration.
* `router.push()` performs client-side navigation and adds a history entry.
* `router.replace()` navigates without adding a history entry.
* `307` and `308` preserve the original request method.
* `301` and `302` may have historical method-changing behavior.
* Redirects change the browser's destination URL, while rewrites do not.
* Dynamic redirect destinations must be validated to prevent open redirects.
* Authentication redirects should be based on validated sessions, not merely cookie existence.
