# Middleware in Next.js

Middleware is a request-processing mechanism that allows application code to execute before a request is completed.

It can inspect incoming requests and influence how Next.js handles them.

Middleware is commonly used for:

* Authentication checks.
* Conditional redirects.
* URL rewriting.
* Request and response header modification.
* Request logging.
* Localization.
* Feature-based routing.
* Access checks before rendering.

**Important version note:** Starting with Next.js 16, the `middleware.ts` convention was deprecated and renamed to `proxy.ts`. The functionality remains similar, but the newer Proxy convention uses the Node.js runtime. This document explains the Middleware concept and its traditional implementation; the next document covers the modern Proxy convention.

# 🗁 Understanding Middleware

Middleware executes before the application completes handling an incoming request.

It can inspect request information and decide what should happen next.

A simplified request lifecycle:

```text
Browser
   |
   | HTTP Request
   v
Next.js Middleware
   |
   | Inspect Request
   |
   +------ Redirect
   |
   +------ Rewrite
   |
   +------ Modify Headers
   |
   +------ Return Response
   |
   +------ Continue
             |
             v
       Next.js Routing
             |
             v
       Page or Route Handler
             |
             v
       HTTP Response
             |
             v
          Browser
```

Middleware acts as an intermediate request-processing layer.

It can make routing decisions before the destination page or Route Handler is executed.

# 🗁 Middleware File Convention

In traditional Next.js versions, Middleware is implemented using a `middleware.ts` or `middleware.js` file.

The file is placed at the project root or inside the `src` directory.

Example:

```text
my-next-app/
├── app/
│   ├── page.tsx
│   ├── login/
│   │   └── page.tsx
│   └── dashboard/
│       └── page.tsx
│
├── middleware.ts
├── next.config.ts
└── package.json
```

When using a `src` directory:

```text
my-next-app/
├── src/
│   ├── app/
│   │   ├── page.tsx
│   │   └── dashboard/
│   │       └── page.tsx
│   │
│   └── middleware.ts
│
├── next.config.ts
└── package.json
```

The Middleware file should be located at the same level as the `app` or `pages` directory.

A project uses one Middleware entry file rather than creating separate nested Middleware files for individual routes.

# 🗁 Creating Your First Middleware

A basic Middleware function receives the incoming request.

Example for traditional Next.js Middleware:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  console.log("Request URL:", request.url);

  return NextResponse.next();
}
```

`NextResponse.next()` allows the request to continue to the next processing stage.

The function can also be asynchronous when asynchronous operations are required.

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export async function middleware(request: NextRequest) {
  console.log("Processing:", request.nextUrl.pathname);

  return NextResponse.next();
}
```

# 🗁 Understanding NextRequest

Next.js provides `NextRequest`, which extends the standard Web Request API with additional Next.js functionality.

Import it from:

```tsx
import type { NextRequest } from "next/server";
```

Useful properties include:

| Property | Purpose |
| --- | --- |
| `request.url` | Complete request URL |
| `request.method` | HTTP request method |
| `request.headers` | Incoming request headers |
| `request.cookies` | Access request cookies |
| `request.nextUrl` | Next.js URL object |

Example:

```tsx
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  const method = request.method;

  const userAgent = request.headers.get("user-agent");

  console.log({
    pathname,
    method,
    userAgent,
  });

  return NextResponse.next();
}
```

The `nextUrl` property provides convenient access to the URL and its query parameters.

# 🗁 Understanding NextResponse

`NextResponse` is provided by `next/server`.

It extends the standard response functionality with Next.js-specific operations.

Common methods:

| Method | Purpose |
| --- | --- |
| `NextResponse.next()` | Continue request processing |
| `NextResponse.redirect()` | Redirect to another URL |
| `NextResponse.rewrite()` | Internally serve another destination |
| `NextResponse.json()` | Return a JSON response |

These methods allow Middleware to control request processing without implementing an entire backend endpoint.

# 🗁 Continuing a Request

Use `NextResponse.next()` when the request should continue normally.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";

export function middleware() {
  return NextResponse.next();
}
```

You can also modify the response headers while allowing the request to continue.

```tsx
// middleware.ts

import { NextResponse } from "next/server";

export function middleware() {
  const response = NextResponse.next();

  response.headers.set(
    "X-App-Version",
    "1.0.0"
  );

  return response;
}
```

This adds a custom header to the outgoing response.

# 🗁 Configuring Middleware Matcher

By default, Middleware can be invoked for many incoming requests.

The `matcher` configuration allows you to specify which routes should execute Middleware.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";

export function middleware() {
  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

This matcher applies to:

```text
/dashboard
/dashboard/settings
/dashboard/profile
/dashboard/users/123
```

It does not apply to unrelated paths such as:

```text
/login
/about
/products
```

Matchers should be designed carefully to avoid unnecessary execution.

# 🗁 Matching Multiple Routes

You can configure multiple paths.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";

export function middleware() {
  return NextResponse.next();
}

export const config = {
  matcher: [
    "/dashboard/:path*",
    "/admin/:path*",
    "/account/:path*",
  ],
};
```

Middleware now executes for the selected route groups.

This is useful when multiple protected sections share request-processing logic.

# 🗁 Excluding Routes from Middleware

Matcher patterns can use regular expressions to exclude specific routes.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";

export function middleware() {
  return NextResponse.next();
}

export const config = {
  matcher: [
    "/((?!api|_next/static|_next/image|favicon.ico).*)",
  ],
};
```

This pattern excludes paths beginning with:

* `/api`
* `/_next/static`
* `/_next/image`

It also excludes `/favicon.ico`.

Negative matching is useful when applying Middleware broadly while avoiding unnecessary execution on specific resources.

Always test matcher expressions against real application URLs.

# 🗁 Conditional Middleware

Middleware can inspect request information and execute different logic depending on the request.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  if (pathname.startsWith("/admin")) {
    console.log("Admin section requested.");
  }

  return NextResponse.next();
}
```

You can also inspect query parameters:

```tsx
export function middleware(request: NextRequest) {
  const campaign = request.nextUrl.searchParams.get("campaign");

  if (campaign === "summer") {
    console.log("Summer campaign request.");
  }

  return NextResponse.next();
}
```

This allows request handling to depend on URL information.

# 🗁 Authentication Checks in Middleware

A common Middleware use case is checking whether a request appears to have an authentication session.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const session = request.cookies.get("session");

  if (!session) {
    const loginUrl = new URL("/login", request.url);

    loginUrl.searchParams.set(
      "next",
      request.nextUrl.pathname
    );

    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

The workflow:

```text
Request /dashboard
       |
       v
Middleware
       |
       v
Session Cookie Exists?
       |
   +---+---+
   |       |
  No      Yes
   |       |
   v       v
 Login   Continue
```

This is an optimistic session-presence check.

It does not prove that the session is valid or that the user has permission to access the resource.

The application must perform authoritative authentication and authorization checks in its server-side data-access or application logic.

# 🗁 Redirecting with Middleware

Middleware can redirect users based on request conditions.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const isAuthenticated = false;

  if (!isAuthenticated) {
    return NextResponse.redirect(
      new URL("/login", request.url)
    );
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

The redirect sends the browser to the login page.

You can also preserve the original destination using a query parameter.

```tsx
const loginUrl = new URL("/login", request.url);

loginUrl.searchParams.set(
  "next",
  request.nextUrl.pathname
);

return NextResponse.redirect(loginUrl);
```

Validate any destination supplied through query parameters before redirecting to it after authentication.

# 🗁 Rewriting Requests with Middleware

A rewrite allows Next.js to serve another destination without changing the URL displayed in the browser.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const destination = new URL(
    "/maintenance",
    request.url
  );

  return NextResponse.rewrite(destination);
}
```

The browser continues displaying the original URL, while Next.js serves the destination.

This is useful for:

* Feature experiments.
* Maintenance pages.
* Localization.
* Internal routing.
* Conditional content delivery.

# 🗁 Modifying Request Headers

Middleware can modify headers forwarded to the downstream application.

Use a new `Headers` instance rather than modifying the incoming request object directly.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const requestHeaders = new Headers(request.headers);

  requestHeaders.set(
    "x-current-path",
    request.nextUrl.pathname
  );

  return NextResponse.next({
    request: {
      headers: requestHeaders,
    },
  });
}
```

The downstream Route Handler or application code can read the forwarded header.

```tsx
// app/api/example/route.ts

export async function GET(request: Request) {
  const pathname = request.headers.get("x-current-path");

  return Response.json({
    pathname,
  });
}
```

This technique passes request metadata to downstream code.

Do not use a client-controlled header as trusted authentication or authorization information.

# 🗁 Modifying Response Headers

Middleware can also modify outgoing response headers.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";

export function middleware() {
  const response = NextResponse.next();

  response.headers.set(
    "X-Frame-Options",
    "SAMEORIGIN"
  );

  response.headers.set(
    "X-Content-Type-Options",
    "nosniff"
  );

  return response;
}
```

These headers are sent with the response to the browser.

For application-wide static header rules, `next.config.ts` may be a simpler solution.

# 🗁 Accessing Cookies in Middleware

`NextRequest` provides cookie access through its `cookies` property.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const theme = request.cookies.get("theme");

  console.log("Theme:", theme?.value);

  return NextResponse.next();
}
```

You can also modify outgoing cookies through the response.

```tsx
// middleware.ts

import { NextResponse } from "next/server";

export function middleware() {
  const response = NextResponse.next();

  response.cookies.set("theme", "dark", {
    path: "/",
    sameSite: "lax",
  });

  return response;
}
```

The browser receives the corresponding `Set-Cookie` response header.

# 🗁 Middleware for Localization

Middleware can inspect request information and redirect users to localized routes.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  const supportedLocales = ["en", "bn"];

  const hasLocale = supportedLocales.some(
    (locale) =>
      pathname === `/${locale}` ||
      pathname.startsWith(`/${locale}/`)
  );

  if (hasLocale) {
    return NextResponse.next();
  }

  const acceptLanguage = request.headers.get(
    "accept-language"
  );

  const locale = acceptLanguage?.startsWith("bn")
    ? "bn"
    : "en";

  return NextResponse.redirect(
    new URL(`/${locale}${pathname}`, request.url)
  );
}
```

This example demonstrates basic language selection.

A production localization system should account for language negotiation, regional language tags, user preferences, existing locale prefixes, and default locale behavior.

# 🗁 Middleware for Feature Flags

Feature flags allow an application to enable or disable functionality without changing the application's deployment.

Middleware can select a variant based on request information.

Example:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const variant = Math.random() < 0.5 ? "a" : "b";

  const destination = new URL(
    `/experiments/${variant}`,
    request.url
  );

  return NextResponse.rewrite(destination);
}
```

This demonstrates basic A/B routing.

For consistent user experiences, do not generate a completely random variant on every request.

Instead, use a stable assignment mechanism, such as a persisted experiment cookie or a server-managed assignment.

# 🗁 Middleware Execution Order

Middleware runs at a specific point in the Next.js request-processing lifecycle.

The documented execution order includes:

```text
1. Headers from next.config.ts
          |
          v
2. Redirects from next.config.ts
          |
          v
3. Middleware
          |
          v
4. beforeFiles Rewrites
          |
          v
5. Filesystem Routes
          |
          v
6. afterFiles Rewrites
          |
          v
7. Dynamic Routes
          |
          v
8. fallback Rewrites
```

Understanding execution order helps when debugging unexpected redirects, rewrites, and route matching.

# 🗁 Middleware Runtime

Middleware historically used the Edge Runtime by default.

The Edge Runtime provides a restricted server-side execution environment designed for request processing.

It does not expose every Node.js API.

This affects which libraries and dependencies can be used.

For example, a library that depends on Node.js-specific modules may not work in an Edge Runtime environment.

Next.js 15.5 introduced stable Node.js runtime support for Middleware.

In Next.js 16, the newer Proxy convention uses the Node.js runtime by default, and its runtime cannot be configured through the Proxy file.

The runtime distinction matters when migrating older applications.

# 🗁 Middleware Limitations

Middleware is useful, but it is not intended to replace the entire backend architecture.

Important limitations and design considerations:

* Avoid slow database operations during every request.
* Do not place complex business logic in Middleware.
* Do not rely on Middleware as the only authorization boundary.
* Avoid expensive external API calls.
* Consider the runtime supported by the Next.js version.
* Use matchers to prevent unnecessary execution.
* Avoid relying on shared mutable global state.
* Do not assume Middleware executes only for browser page navigations.
* Ensure that relevant API and Server Action requests receive appropriate protection.

Middleware should focus on lightweight request-processing decisions.

# 🗁 Middleware vs Express Middleware

Next.js Middleware and Express.js middleware share a name but have different architectural conventions.

| Feature | Next.js Middleware | Express Middleware |
| --- | --- | --- |
| Environment | Next.js request lifecycle | Express application |
| Main purpose | Intercept and influence requests | Process request-response cycle |
| Entry point | `middleware.ts` | `app.use()` or route handlers |
| Request continuation | `NextResponse.next()` | `next()` |
| Redirect | `NextResponse.redirect()` | `res.redirect()` |
| Rewrite | `NextResponse.rewrite()` | Usually implemented through application or proxy logic |

Do not assume Express middleware libraries can be directly used in Next.js Middleware.

# 🗁 Middleware vs Route Handlers

Middleware and Route Handlers serve different purposes.

| Feature | Middleware | Route Handler |
| --- | --- | --- |
| Execution | Before request completion | Handles a specific endpoint |
| Main purpose | Request processing | API implementation |
| HTTP methods | Inspects incoming method | Explicit method exports |
| Redirects | Yes | Yes |
| Rewrites | Yes | Not its primary role |
| JSON response | Supported through response APIs | Common use case |
| Database operations | Avoid expensive operations | Suitable when required |

Use Middleware for lightweight request-level decisions.

Use Route Handlers for actual API operations and backend functionality.

# 🗁 Migrating from Middleware to Proxy

Next.js 16 deprecated the `middleware.ts` filename in favor of `proxy.ts`.

The migration is generally straightforward.

Traditional implementation:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  return NextResponse.next();
}
```

Modern implementation:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  return NextResponse.next();
}
```

The primary changes are:

* Rename `middleware.ts` to `proxy.ts`.
* Rename the exported function from `middleware` to `proxy`.
* Review runtime assumptions.
* Review configuration flags that include the old Middleware naming.

The request-processing concepts remain similar.

# 🗁 Best Practices

* Keep Middleware lightweight.
* Use matchers to target specific routes.
* Avoid unnecessary database queries.
* Avoid expensive external API requests.
* Use redirects for navigation decisions.
* Use rewrites for internal destination changes.
* Use `NextResponse.next()` to continue processing.
* Distinguish forwarded request headers from response headers.
* Validate redirect destinations.
* Treat cookie presence as an optimistic check, not proof of authentication.
* Enforce authorization inside Server Actions, Route Handlers, and data-access functions.
* Understand runtime limitations before choosing dependencies.
* Prefer `next.config.ts` redirects and headers for simple static configuration.
* Prefer modern Proxy conventions in Next.js 16 and later.

# 🗁 Practical Exercises

**Exercise: Create Middleware**

* Create a `middleware.ts` file in a compatible Next.js version.
* Log incoming request paths.
* Return `NextResponse.next()`.
* Verify that matching requests execute the function.

**Exercise: Configure Matchers**

* Apply Middleware to `/dashboard`.
* Add `/admin`.
* Exclude unrelated public routes.
* Test the matcher configuration.

**Exercise: Authentication Check**

* Create a session cookie.
* Check whether it exists in Middleware.
* Redirect requests without the cookie to `/login`.
* Validate the actual session inside the protected server-side application logic.

**Exercise: Request Headers**

* Add a custom request header.
* Forward it using `NextResponse.next()`.
* Read it inside a Route Handler.

**Exercise: Response Headers**

* Add `X-App-Version`.
* Add `X-Content-Type-Options`.
* Inspect the outgoing response.

**Exercise: Localization**

* Detect the preferred language.
* Redirect users to `/en` or `/bn`.
* Handle requests that already contain a locale prefix.

**Exercise: URL Rewriting**

* Rewrite `/special` to an internal destination.
* Verify that the browser URL remains unchanged.

**Exercise: Feature Flags**

* Create two experimental page variants.
* Assign users consistently to a variant.
* Use a cookie to preserve the assignment.

**Exercise: Middleware Migration**

* Create a traditional Middleware example.
* Rename the file to `proxy.ts`.
* Rename the exported function.
* Verify that the new convention works in Next.js 16.

# 🗁 Key Takeaways

* Middleware executes before a request is completed.
* It can inspect requests and influence routing.
* Traditional Middleware uses `middleware.ts`.
* `NextRequest` provides access to request information.
* `NextResponse` provides methods for continuing, redirecting, rewriting, and responding.
* Matchers control which routes execute Middleware.
* Middleware can inspect cookies and modify request or response headers.
* Authentication checks in Middleware should be treated as preliminary checks.
* Authorization must be enforced in the actual server-side operation.
* Middleware should remain lightweight.
* Middleware and Route Handlers have different responsibilities.
* Next.js 16 deprecated the Middleware convention in favor of Proxy.
* The modern Proxy convention is covered in the next document.
