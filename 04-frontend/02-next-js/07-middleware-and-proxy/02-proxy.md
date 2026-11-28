# Proxy in Next.js

Proxy is a server-side request-processing mechanism that executes before a request is completed.

It allows an application to inspect incoming requests and influence how Next.js handles them.

Starting with **Next.js 16**, the traditional `middleware.ts` convention was renamed to `proxy.ts`. The exported function is also named `proxy`.

Proxy is useful for:

* Conditional redirects.
* URL rewriting.
* Authentication-related routing checks.
* Request and response header modification.
* Localization.
* A/B testing and feature-based routing.
* Request logging.
* Lightweight request filtering.

Proxy should remain focused on request interception and routing decisions. It is not intended to replace application-level authentication, authorization, or business logic.

# 🗁 Understanding Proxy

A proxy is an intermediary that receives a request and decides how to forward or handle it.

In Next.js, Proxy runs before the matched route is rendered.

A simplified request lifecycle:

```text
Browser
   |
   | HTTP Request
   v
Next.js Configuration
   |
   v
Proxy (proxy.ts)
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

Proxy can influence the request-processing flow without implementing the destination page or API endpoint itself.

# 🗁 Proxy File Convention

Next.js uses a special file convention for Proxy.

Create a `proxy.ts` or `proxy.js` file at the project root or inside the `src` directory.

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
├── proxy.ts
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
│   └── proxy.ts
│
├── next.config.ts
└── package.json
```

The Proxy file must be at the same level as the `app` or `pages` directory.

A project supports one Proxy entry file. You can organize its implementation into separate modules and import the required functions into `proxy.ts`.

# 🗁 Creating Your First Proxy

A basic Proxy function receives an incoming request and returns a response.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  console.log("Request URL:", request.url);

  return NextResponse.next();
}
```

The function can be asynchronous when necessary.

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export async function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  console.log("Processing:", pathname);

  return NextResponse.next();
}
```

`NextResponse.next()` allows the request to continue through the Next.js request-processing pipeline.

# 🗁 Understanding NextRequest

`NextRequest` represents an incoming HTTP request and extends the standard Web Request API with Next.js-specific functionality.

Import it from:

```tsx
import type { NextRequest } from "next/server";
```

Common properties:

| Property | Purpose |
| --- | --- |
| `request.url` | Complete request URL |
| `request.method` | HTTP method |
| `request.headers` | Incoming request headers |
| `request.cookies` | Access incoming cookies |
| `request.nextUrl` | Next.js URL object |

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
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

The `nextUrl` property provides access to the pathname, search parameters, and other URL information.

# 🗁 Understanding NextResponse

`NextResponse` provides Next.js-specific response functionality.

Import it from:

```tsx
import { NextResponse } from "next/server";
```

Common methods:

| Method | Purpose |
| --- | --- |
| `NextResponse.next()` | Continue request processing |
| `NextResponse.redirect()` | Redirect to another URL |
| `NextResponse.rewrite()` | Serve another destination internally |
| `NextResponse.json()` | Return a JSON response |

These methods allow Proxy to control how an incoming request is handled.

# 🗁 Continuing a Request

Use `NextResponse.next()` when the request should continue normally.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";

export function proxy() {
  return NextResponse.next();
}
```

You can modify the outgoing response before returning it.

```tsx
// proxy.ts

import { NextResponse } from "next/server";

export function proxy() {
  const response = NextResponse.next();

  response.headers.set(
    "X-App-Version",
    "1.0.0"
  );

  return response;
}
```

The custom header is included in the response sent to the browser.

# 🗁 Configuring Proxy Matcher

Proxy can be configured to execute only for selected request paths.

The `matcher` option controls which requests invoke the Proxy function.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";

export function proxy() {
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

It does not apply to unrelated routes such as:

```text
/login
/about
/products
```

Matchers should be carefully designed to avoid unnecessary execution.

# 🗁 Matching Multiple Routes

You can configure multiple paths using an array.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";

export function proxy() {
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

Proxy executes for all matching route groups.

This is useful when multiple application sections share common request-processing logic.

# 🗁 Understanding Matcher Patterns

Matcher patterns support named parameters and modifiers.

| Pattern | Meaning |
| --- | --- |
| `/dashboard` | Matches the dashboard path and its nested paths |
| `/dashboard/:path` | Matches one named path segment |
| `/dashboard/:path*` | Matches zero or more path segments |
| `/dashboard/:path+` | Matches one or more path segments |
| `/about/:path?` | Matches an optional path segment |

Example:

```tsx
export const config = {
  matcher: [
    "/dashboard/:path*",
    "/products/:path*",
  ],
};
```

Matcher values must be constants because Next.js statically analyzes them during the build.

Do not construct matcher values dynamically using variables or runtime conditions.

# 🗁 Excluding Routes from Proxy

You may want Proxy to run on most application routes while excluding static assets and specific endpoints.

A negative-lookahead pattern can accomplish this.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";

export function proxy() {
  return NextResponse.next();
}

export const config = {
  matcher: [
    "/((?!api|_next/static|_next/image|favicon.ico|sitemap.xml|robots.txt).*)",
  ],
};
```

This pattern excludes paths beginning with:

* `/api`
* `/_next/static`
* `/_next/image`

It also excludes the specified metadata files.

Be careful when excluding API routes. If Proxy performs an authentication-related redirect, excluding APIs means those API requests will not receive that Proxy logic.

API endpoints must still enforce their own authentication and authorization requirements.

# 🗁 Conditional Matching with has and missing

Matcher configuration can also depend on request headers, cookies, and query parameters.

The `has` option matches when specified request conditions are present.

The `missing` option matches when specified conditions are absent.

Example:

```tsx
export const config = {
  matcher: [
    {
      source: "/dashboard/:path*",
      has: [
        {
          type: "header",
          key: "x-app-version",
        },
      ],
    },
  ],
};
```

This matcher applies to dashboard requests containing the specified header.

You can also match a specific query parameter:

```tsx
export const config = {
  matcher: [
    {
      source: "/products/:path*",
      has: [
        {
          type: "query",
          key: "preview",
          value: "true",
        },
      ],
    },
  ],
};
```

This is useful when Proxy behavior depends on request metadata.

# 🗁 Redirecting with Proxy

Redirecting sends the browser to another URL.

Use `NextResponse.redirect()`.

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

The browser receives a redirect response and navigates to the new URL.

You can also redirect based on query parameters or request headers.

For simple static redirects, prefer the `redirects` configuration in `next.config.ts`. Use Proxy when the decision requires request-specific logic.

# 🗁 Rewriting with Proxy

A rewrite serves another destination without changing the URL displayed in the browser.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  if (pathname === "/special") {
    return NextResponse.rewrite(
      new URL("/special-content", request.url)
    );
  }

  return NextResponse.next();
}
```

When a user visits `/special`, Next.js internally serves `/special-content`.

The browser continues displaying `/special`.

Rewrites are useful for:

* A/B testing.
* Internal route mapping.
* Localization.
* Feature-based content delivery.
* Legacy URL compatibility.

# 🗁 Redirect vs Rewrite

Redirects and rewrites have different browser behavior.

| Feature | Redirect | Rewrite |
| --- | --- | --- |
| Browser URL changes | Yes | No |
| Destination visible to browser | Yes | No |
| Internal routing | No | Yes |
| Common use case | Moving users to another URL | Serving alternate content |
| Typical response | Redirect status | Destination response |

Use a redirect when the browser should navigate to a different URL.

Use a rewrite when the browser should retain its original URL.

# 🗁 Authentication Checks with Proxy

Proxy can perform lightweight authentication checks before a protected page is rendered.

A common approach is checking whether a session cookie exists.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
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

The request flow:

```text
Request /dashboard
       |
       v
      Proxy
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

This is an optimistic check.

A cookie's presence does not prove that the session is valid, has not expired, or belongs to a user with the required permissions.

The actual session must be validated by trusted server-side application logic.

# 🗁 Authorization Must Be Enforced at the Data Layer

Proxy should not be the only security boundary.

A user might access application functionality through:

* A Server Component.
* A Server Action.
* A Route Handler.
* Another server-side function.
* A request path that is not covered by the matcher.

Every sensitive operation must verify the user's identity and permissions.

Example of a server-side authorization check:

```tsx
// lib/auth.ts

export async function requireUser() {
  const session = await verifySession();

  if (!session) {
    throw new Error("Unauthorized");
  }

  return session.user;
}
```

`verifySession()` represents an application-specific function that validates the session using a trusted authentication implementation.

A protected server-side operation can then use the verified user:

```tsx
// lib/dashboard.ts

import { requireUser } from "@/lib/auth";

export async function getDashboardData() {
  const user = await requireUser();

  return getDashboardForUser(user.id);
}
```

`getDashboardForUser()` represents application-specific data-access logic.

The security principle is:

* Proxy provides early request-level filtering.
* Server-side authentication validates identity.
* Authorization verifies access to the requested resource.
* Data-access functions enforce ownership and permissions.

# 🗁 Modifying Request Headers

Proxy can add or modify request headers forwarded to downstream application code.

Use a new `Headers` instance.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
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

The downstream Route Handler can read the custom header:

```tsx
// app/api/example/route.ts

export async function GET(request: Request) {
  const pathname = request.headers.get("x-current-path");

  return Response.json({
    pathname,
  });
}
```

This is useful for passing request metadata to downstream code.

Never treat arbitrary client-supplied headers as trusted authentication or authorization information.

# 🗁 Modifying Response Headers

You can modify response headers independently of the forwarded request headers.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";

export function proxy() {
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

These headers are included in the outgoing HTTP response.

For simple application-wide static headers, consider configuring them in `next.config.ts` instead.

# 🗁 Request Headers vs Response Headers

These two operations are different.

Forwarding modified request headers:

```tsx
return NextResponse.next({
  request: {
    headers: requestHeaders,
  },
});
```

Modifying outgoing response headers:

```tsx
const response = NextResponse.next();

response.headers.set(
  "X-App-Version",
  "1.0.0"
);

return response;
```

The first changes the request information available to downstream application code.

The second changes the response received by the client.

Do not confuse the two.

# 🗁 Working with Cookies

Proxy can read incoming cookies using `request.cookies`.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const theme = request.cookies.get("theme");

  console.log("Theme:", theme?.value);

  return NextResponse.next();
}
```

You can also set a cookie on the outgoing response.

```tsx
// proxy.ts

import { NextResponse } from "next/server";

export function proxy() {
  const response = NextResponse.next();

  response.cookies.set("theme", "dark", {
    path: "/",
    sameSite: "lax",
  });

  return response;
}
```

The response includes the corresponding `Set-Cookie` header.

Cookie configuration should consider:

* `httpOnly`
* `secure`
* `sameSite`
* `path`
* `maxAge`
* `expires`

For authentication cookies, use appropriate security attributes and a trusted session-management implementation.

# 🗁 Localization with Proxy

Proxy can inspect incoming requests and redirect users to localized routes.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

const supportedLocales = ["en", "bn"];

export function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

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

This is a simplified language-selection example.

A production localization implementation should also handle:

* Regional language preferences.
* Existing locale prefixes.
* User-selected language preferences.
* Default locale behavior.
* Language negotiation.
* Localized route structure.

# 🗁 A/B Testing with Proxy

A/B testing allows an application to serve different page variants to different users.

Proxy can select an internal destination based on a stable experiment assignment.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const variantCookie = request.cookies.get(
    "experiment"
  );

  const variant = variantCookie?.value === "b"
    ? "b"
    : "a";

  const destination = new URL(
    `/experiments/${variant}`,
    request.url
  );

  return NextResponse.rewrite(destination);
}
```

The example assumes that the experiment cookie has already been assigned.

A complete experiment system should:

* Assign users to variants.
* Persist assignments consistently.
* Validate cookie values.
* Track experiment exposure.
* Avoid repeatedly changing a user's variant.

# 🗁 Handling CORS with Proxy

Cross-Origin Resource Sharing (CORS) controls whether browsers allow frontend applications from one origin to access resources from another origin.

Proxy can add CORS headers to requests matching an API path.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

const allowedOrigins = [
  "https://example.com",
  "https://app.example.com",
];

export function proxy(request: NextRequest) {
  const origin = request.headers.get("origin");

  const isAllowedOrigin =
    origin !== null && allowedOrigins.includes(origin);

  const isPreflight = request.method === "OPTIONS";

  const headers = new Headers({
    "Access-Control-Allow-Methods":
      "GET, POST, PUT, PATCH, DELETE, OPTIONS",

    "Access-Control-Allow-Headers":
      "Content-Type, Authorization",
  });

  if (isAllowedOrigin) {
    headers.set("Access-Control-Allow-Origin", origin);
    headers.set("Vary", "Origin");
  }

  if (isPreflight) {
    return new Response(null, {
      status: 204,
      headers,
    });
  }

  const response = NextResponse.next();

  headers.forEach((value, key) => {
    response.headers.set(key, value);
  });

  return response;
}

export const config = {
  matcher: ["/api/:path*"],
};
```

This example demonstrates basic CORS handling.

A production CORS configuration must also consider credentials, allowed methods, allowed headers, preflight caching, and the exact set of permitted origins.

When credentials are enabled, do not use a wildcard origin.

CORS is a browser access-control mechanism, not an authentication or authorization system.

# 🗁 Returning a Direct Response

Proxy can return a response directly without continuing to a page or Route Handler.

Example:

```tsx
// proxy.ts

import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const apiKey = request.headers.get("x-api-key");

  if (!apiKey) {
    return Response.json(
      {
        success: false,
        message: "API key required",
      },
      {
        status: 401,
      }
    );
  }

  return Response.json({
    success: true,
  });
}
```

A direct response is useful for lightweight request rejection or simple request-level responses.

For substantial API functionality, use a Route Handler.

# 🗁 Request Processing Order

Proxy executes within the Next.js request-processing pipeline.

The documented order is:

```text
1. Headers from next.config.ts
          |
          v
2. Redirects from next.config.ts
          |
          v
3. Proxy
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

Understanding this order helps when debugging routing behavior.

# 🗁 Runtime Environment

Proxy uses the Node.js runtime by default in Next.js 16.

Unlike the traditional Middleware convention, Proxy does not support configuring its runtime through a `runtime` option.

This means:

* Node.js APIs are available according to the supported Next.js environment.
* The Proxy runtime cannot be switched to Edge Runtime through its file configuration.
* Libraries and dependencies should still be evaluated for deployment compatibility.
* Proxy should remain lightweight even when Node.js APIs are available.

Proxy is not intended for slow database operations or expensive external requests.

# 🗁 Background Tasks with waitUntil

Next.js provides `NextFetchEvent` and its `waitUntil()` method for scheduling asynchronous work that can continue after the response has been returned.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type {
  NextFetchEvent,
  NextRequest,
} from "next/server";

export function proxy(
  request: NextRequest,
  event: NextFetchEvent
) {
  event.waitUntil(
    fetch("https://analytics.example.com/events", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        pathname: request.nextUrl.pathname,
        method: request.method,
      }),
    })
  );

  return NextResponse.next();
}
```

This can be useful for lightweight analytics or logging.

The background task should not be required for the main request to succeed.

Do not use this mechanism as a substitute for a durable job queue when reliable task execution is required.

# 🗁 Organizing Proxy Logic

Although a project has one Proxy entry file, its logic can be separated into reusable modules.

Example structure:

```text
src/
├── app/
│   ├── dashboard/
│   ├── login/
│   └── page.tsx
│
├── lib/
│   └── proxy/
│       ├── authentication.ts
│       ├── localization.ts
│       ├── headers.ts
│       └── routing.ts
│
└── proxy.ts
```

The entry file coordinates the request-processing logic.

Example:

```tsx
// src/proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

import { handleAuthentication } from "@/lib/proxy/authentication";
import { handleLocalization } from "@/lib/proxy/localization";

export function proxy(request: NextRequest) {
  const authResponse = handleAuthentication(request);

  if (authResponse) {
    return authResponse;
  }

  const localeResponse = handleLocalization(request);

  if (localeResponse) {
    return localeResponse;
  }

  return NextResponse.next();
}
```

The imported functions are application-specific modules that should return a response when they need to stop or redirect the request, and otherwise return `null`.

This structure keeps the entry point small and makes individual behaviors easier to test.

# 🗁 Testing Proxy

Proxy logic should be tested independently and through integration tests.

Important test cases include:

* Matching and non-matching paths.
* Redirect destinations.
* Rewrite destinations.
* Missing session cookies.
* Invalid cookie values.
* Request header forwarding.
* Response header modification.
* Localization behavior.
* API preflight requests.
* Static asset exclusions.

Next.js provides experimental utilities through `next/experimental/testing/server` for testing Proxy matching and behavior.

Example of testing whether a path matches the configured Proxy:

```tsx
import { expect, test } from "vitest";

import { unstable_doesProxyMatch } from
  "next/experimental/testing/server";

import { config } from "../proxy";

test("matches dashboard routes", () => {
  const result = unstable_doesProxyMatch({
    config,
    nextConfig: {},
    url: "/dashboard/settings",
  });

  expect(result).toBe(true);
});
```

These testing utilities are experimental and their API may change between Next.js versions.

# 🗁 Migrating from Middleware to Proxy

Next.js 16 renamed the traditional Middleware convention.

Before migration:

```tsx
// middleware.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  return NextResponse.next();
}
```

After migration:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  return NextResponse.next();
}
```

The migration involves:

* Renaming `middleware.ts` to `proxy.ts`.
* Renaming the exported function from `middleware` to `proxy`.
* Reviewing configuration flags that use the old Middleware naming.
* Reviewing runtime assumptions.
* Testing all existing matchers and routing behavior.

Next.js provides a codemod for this migration:

```bash
npx @next/codemod@canary middleware-to-proxy .
```

Always review the generated changes and run the application's tests after migration.

# 🗁 Proxy vs Middleware

Proxy and Middleware describe closely related request-processing functionality in Next.js.

| Feature | Traditional Middleware | Modern Proxy |
| --- | --- | --- |
| File | `middleware.ts` | `proxy.ts` |
| Exported function | `middleware` | `proxy` |
| Introduced | Next.js 12 | Next.js 16 |
| Runtime | Historically Edge; Node.js support added later | Node.js by default |
| Matcher | Supported | Supported |
| Redirects | Supported | Supported |
| Rewrites | Supported | Supported |
| Header modification | Supported | Supported |
| Current convention | Deprecated | Preferred |

The change primarily clarifies the feature's role as a request-interception boundary.

# 🗁 Proxy vs Route Handlers

Proxy and Route Handlers have different responsibilities.

| Feature | Proxy | Route Handler |
| --- | --- | --- |
| Main responsibility | Request interception | Endpoint implementation |
| File | `proxy.ts` | `route.ts` |
| Location | Project root or `src/` | Inside route segments |
| Redirects | Supported | Supported |
| Rewrites | Supported | Not its primary purpose |
| JSON responses | Supported | Common use case |
| Business logic | Keep minimal | Suitable |
| Database operations | Avoid expensive work | Suitable when required |

Use Proxy to make request-level routing decisions.

Use Route Handlers to implement API endpoints and backend operations.

# 🗁 Best Practices

* Prefer `proxy.ts` in Next.js 16 and later.
* Keep Proxy focused on request interception.
* Use matchers to target relevant paths.
* Avoid expensive database queries.
* Avoid slow external API calls.
* Use `next.config.ts` for simple static redirects and headers.
* Use redirects when the browser URL should change.
* Use rewrites when the browser URL should remain unchanged.
* Distinguish forwarded request headers from outgoing response headers.
* Validate redirect destinations.
* Treat cookie presence as an optimistic authentication check.
* Enforce authorization in Server Actions, Route Handlers, and data-access functions.
* Avoid trusting arbitrary client-provided headers.
* Test matchers against real application routes.
* Do not rely on Proxy as the application's only security boundary.
* Organize complex logic into reusable modules.

# 🗁 Practical Exercises

**Exercise: Create Your First Proxy**

* Create `proxy.ts` at the project root.
* Import `NextRequest` and `NextResponse`.
* Log the incoming request pathname.
* Return `NextResponse.next()`.

**Exercise: Configure Matchers**

* Match `/dashboard/:path*`.
* Add `/admin/:path*`.
* Exclude static assets.
* Test matching and non-matching paths.

**Exercise: Implement Redirects**

* Redirect `/old-dashboard` to `/dashboard`.
* Preserve the original destination in a login redirect.
* Validate redirect destinations.

**Exercise: Implement Rewrites**

* Rewrite `/special` to `/special-content`.
* Verify that the browser URL remains unchanged.
* Create two internal page variants.

**Exercise: Implement Authentication Checks**

* Read a session cookie.
* Redirect requests without a session cookie.
* Validate the session in server-side application logic.
* Protect a Route Handler independently.

**Exercise: Modify Headers**

* Add a custom request header.
* Forward it to a Route Handler.
* Add a response header.
* Inspect both headers.

**Exercise: Implement Localization**

* Support English and Bengali routes.
* Detect the preferred language.
* Redirect users to the appropriate localized route.
* Preserve existing locale prefixes.

**Exercise: Implement CORS**

* Configure allowed origins.
* Handle preflight requests.
* Add appropriate CORS response headers.
* Test requests from allowed and disallowed origins.

**Exercise: Migrate Middleware**

* Rename `middleware.ts` to `proxy.ts`.
* Rename the exported function.
* Review runtime assumptions.
* Test all existing routing behavior.

# 🗁 Key Takeaways

* Proxy is the modern Next.js request-interception convention.
* Next.js 16 renamed Middleware to Proxy.
* The entry file is `proxy.ts` or `proxy.js`.
* The exported function is named `proxy`.
* `NextRequest` provides access to incoming request information.
* `NextResponse` supports continuing, redirecting, rewriting, and responding.
* Matchers control which requests execute Proxy.
* Proxy can modify forwarded request headers and outgoing response headers.
* Proxy can inspect and set cookies.
* Proxy is useful for optimistic authentication checks and routing decisions.
* Authorization must be enforced in server-side application logic.
* Proxy uses the Node.js runtime by default in Next.js 16.
* Keep Proxy lightweight and separate from business logic.
* Use Route Handlers for actual API functionality.
