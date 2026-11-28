# Rewrites in Next.js

Rewrites allow a Next.js application to serve content from a different destination while keeping the original URL visible in the browser.

They are useful for creating clean URLs, integrating external APIs, migrating legacy routes, implementing localization, and routing requests to different application services.

For example, a user visits:

```text
https://example.com/products
```

Next.js internally serves content from:

```text
https://example.com/catalog
```

The browser continues displaying `/products`.

Rewrites provide an abstraction between the public URL and the actual content destination.

# 🗁 Understanding Rewrites

A rewrite maps an incoming URL to another destination without performing a browser-visible redirect.

Consider this example:

```text
Browser Request
      |
      v
/products
      |
      v
Next.js Rewrite
      |
      v
/catalog
      |
      v
Render Catalog Page
      |
      v
Browser Displays /products
```

The user does not see the internal destination in the address bar.

This differs from redirects, where the browser navigates to another URL.

# 🗁 Why Use Rewrites?

Rewrites solve several common routing problems.

Common use cases include:

* Creating user-friendly URLs.
* Hiding internal route structures.
* Integrating external services.
* Migrating from legacy URL structures.
* Routing requests to different backend services.
* Implementing localization.
* Supporting multiple application versions.
* Maintaining backward compatibility.

Example:

An application internally stores product pages under `/catalog/products`, but you want users to access them through `/products`.

A rewrite makes this possible without duplicating the page implementation.

# 🗁 Rewrites in next.config.ts

Next.js supports static rewrite configuration through `next.config.ts`.

The `rewrites()` function returns an array of rewrite rules.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/products",
        destination: "/catalog",
      },
    ];
  },
};

export default nextConfig;
```

Now visiting:

```text
/products
```

internally serves:

```text
/catalog
```

The browser URL remains `/products`.

The destination can be an internal application route or an external URL.

# 🗁 Understanding Source and Destination

Every rewrite rule has two important properties.

| Property | Meaning |
| --- | --- |
| `source` | Incoming URL pattern |
| `destination` | URL that should receive the request |

Example:

```tsx
{
  source: "/old-blog",
  destination: "/blog",
}
```

The browser requests `/old-blog`, but Next.js serves the `/blog` destination.

The source is the public-facing route, while the destination identifies the actual content location.

# 🗁 Rewriting Multiple Routes

You can define multiple rewrite rules.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/products",
        destination: "/catalog",
      },
      {
        source: "/old-blog",
        destination: "/blog",
      },
      {
        source: "/contact-us",
        destination: "/contact",
      },
    ];
  },
};

export default nextConfig;
```

Each rule maps a public URL to its internal destination.

This is useful when an application has several legacy or alternative URL structures.

# 🗁 Dynamic Rewrites

Rewrites support dynamic path parameters.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/products/:id",
        destination: "/catalog/products/:id",
      },
    ];
  },
};

export default nextConfig;
```

Request:

```text
/products/101
```

Destination:

```text
/catalog/products/101
```

The dynamic `:id` parameter is transferred from the source to the destination.

# 🗁 Matching Multiple Path Segments

Use path modifiers to match nested routes.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/docs/:path*",
        destination: "/documentation/:path*",
      },
    ];
  },
};

export default nextConfig;
```

Examples:

| Incoming URL | Destination |
| --- | --- |
| `/docs` | `/documentation` |
| `/docs/getting-started` | `/documentation/getting-started` |
| `/docs/react/hooks` | `/documentation/react/hooks` |

The `:path*` modifier matches zero or more path segments.

Other useful modifiers:

| Modifier | Meaning |
| --- | --- |
| `:path` | One path segment |
| `:path*` | Zero or more segments |
| `:path+` | One or more segments |
| `:path?` | Optional segment |

# 🗁 Rewriting Query Parameters

Rewrites can preserve or transform query parameters.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/search",
        destination: "/products",
      },
    ];
  },
};

export default nextConfig;
```

Request:

```text
/search?q=laptop&category=electronics
```

The destination receives the query parameters:

```text
/products?q=laptop&category=electronics
```

You can also define query parameters in the destination.

```tsx
{
  source: "/legacy-search",
  destination: "/search?type=legacy",
}
```

This maps the legacy route to a search destination with an additional query parameter.

When designing complex parameter mappings, test how source and destination parameters combine.

# 🗁 Rewrites with has Conditions

The `has` property allows a rewrite rule to match only when a particular request condition exists.

Supported condition types include:

* `header`
* `cookie`
* `query`
* `host`

Example using a request header:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/dashboard",
        has: [
          {
            type: "header",
            key: "x-app-version",
            value: "beta",
          },
        ],
        destination: "/dashboard/beta",
      },
    ];
  },
};

export default nextConfig;
```

When a request to `/dashboard` includes:

```http
x-app-version: beta
```

Next.js serves `/dashboard/beta`.

Otherwise, this particular rewrite does not match.

# 🗁 Rewrites with missing Conditions

The `missing` property allows a rewrite to match when a specified condition is absent.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/dashboard",
        missing: [
          {
            type: "cookie",
            key: "dashboard-version",
          },
        ],
        destination: "/dashboard/guest",
      },
    ];
  },
};

export default nextConfig;
```

This rewrite applies when the specified cookie is missing.

The `has` and `missing` properties are useful for request-dependent routing without writing custom Proxy logic.

# 🗁 Rewrites with Host Conditions

You can use the incoming hostname to select a destination.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/",
        has: [
          {
            type: "host",
            value: "shop.example.com",
          },
        ],
        destination: "/shop",
      },
      {
        source: "/",
        has: [
          {
            type: "host",
            value: "blog.example.com",
          },
        ],
        destination: "/blog",
      },
    ];
  },
};

export default nextConfig;
```

The same application can serve different content based on the requested hostname.

This is useful for multi-domain applications and simple multi-tenant routing.

# 🗁 External Rewrites

A rewrite can send requests to an external URL.

This is especially useful when integrating a frontend application with a separate backend service.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/api/:path*",
        destination: "https://api.example.com/:path*",
      },
    ];
  },
};

export default nextConfig;
```

Now the frontend can request:

```ts
const response = await fetch("/api/products");
const products = await response.json();
```

The request is rewritten to:

```text
https://api.example.com/products
```

The browser continues using the frontend application's origin.

This can simplify frontend API configuration and reduce the need to expose a separate backend hostname directly to browser code.

External rewrites are still subject to deployment networking, backend availability, and the destination server's behavior.

# 🗁 Rewrites for API Proxying

A common architecture uses Next.js as a frontend gateway to a separate backend.

Example architecture:

```text
Browser
   |
   | GET /api/products
   v
Next.js Application
   |
   | Rewrite
   v
Backend API
   |
   | JSON Response
   v
Next.js Response
   |
   v
Browser
```

Example configuration:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const API_URL = process.env.API_URL;

const nextConfig: NextConfig = {
  async rewrites() {
    if (!API_URL) {
      return [];
    }

    return [
      {
        source: "/api/:path*",
        destination: `${API_URL}/:path*`,
      },
    ];
  },
};

export default nextConfig;
```

Environment configuration:

```env
API_URL=https://api.example.com
```

This example assumes that `API_URL` is configured appropriately for the deployment environment.

Do not prefix private backend configuration with `NEXT_PUBLIC_` unless it is intentionally safe to expose to browser code.

# 🗁 Rewrites with Proxy

Next.js Proxy can implement request-dependent rewrites using `NextResponse.rewrite()`.

This is useful when the destination depends on runtime request information.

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

The browser requests `/special`, but Next.js serves `/special-content`.

Unlike static configuration, Proxy can inspect cookies, headers, and other request information before selecting a destination.

# 🗁 Static Rewrites vs Proxy Rewrites

Both approaches can rewrite URLs, but they solve slightly different problems.

| Feature | `next.config.ts` | Proxy |
| --- | --- | --- |
| Configuration | Static rewrite rules | Runtime request logic |
| Dynamic path parameters | Supported | Supported |
| External destinations | Supported | Supported |
| Request headers | Conditional matching | Full request inspection |
| Cookie inspection | Conditional matching | Full cookie access |
| Complex conditions | Limited declarative conditions | Custom logic |
| Best for | Predictable route mappings | Request-dependent routing |

Use `next.config.ts` when rewrite rules can be described declaratively.

Use Proxy when routing decisions require custom request-processing logic.

# 🗁 Rewrite Execution Order

Next.js supports three rewrite phases through `rewrites()`:

* `beforeFiles`
* `afterFiles`
* `fallback`

The returned object determines when each group of rewrite rules is evaluated.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return {
      beforeFiles: [
        {
          source: "/legacy",
          destination: "/new-page",
        },
      ],

      afterFiles: [
        {
          source: "/old-products/:path*",
          destination: "/products/:path*",
        },
      ],

      fallback: [
        {
          source: "/external/:path*",
          destination: "https://external.example.com/:path*",
        },
      ],
    };
  },
};

export default nextConfig;
```

**`beforeFiles`**

Runs after configured headers, redirects, and Proxy, but before filesystem route matching.

It can take priority over an existing page or file at the source path.

**`afterFiles`**

Runs after filesystem routes have been checked.

If no filesystem route matches, Next.js evaluates these rewrites before proceeding to dynamic route resolution and fallback handling.

**`fallback`**

Runs after the normal filesystem and dynamic route matching process has failed.

It is useful for sending unmatched routes to a legacy application or external service.

# 🗁 Rewrites and Redirects

Rewrites and redirects are both URL-mapping techniques, but their behavior differs.

Consider the following redirect:

```tsx
// next.config.ts

const nextConfig = {
  async redirects() {
    return [
      {
        source: "/old-products",
        destination: "/products",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

The browser navigates from `/old-products` to `/products`.

Now consider a rewrite:

```tsx
// next.config.ts

const nextConfig = {
  async rewrites() {
    return [
      {
        source: "/old-products",
        destination: "/products",
      },
    ];
  },
};

export default nextConfig;
```

The browser continues displaying `/old-products`, while Next.js serves `/products`.

| Behavior | Redirect | Rewrite |
| --- | --- | --- |
| Browser navigates to destination | Yes | No |
| Address bar changes | Yes | No |
| HTTP redirect response | Yes | No |
| Internal destination mapping | No | Yes |
| Common purpose | URL migration | URL abstraction |

# 🗁 Rewrites and Route Handlers

A rewrite can map a public API path to a Route Handler.

Example:

```text
app/
└── internal/
    └── products/
        └── route.ts
```

Configuration:

```tsx
// next.config.ts

const nextConfig = {
  async rewrites() {
    return [
      {
        source: "/api/products",
        destination: "/internal/products",
      },
    ];
  },
};

export default nextConfig;
```

Route Handler:

```tsx
// app/internal/products/route.ts

export async function GET() {
  return Response.json({
    products: [
      {
        id: 1,
        name: "Keyboard",
      },
      {
        id: 2,
        name: "Mouse",
      },
    ],
  });
}
```

A request to `/api/products` is internally handled by the Route Handler at `/internal/products`.

The internal route is an implementation detail, not a security boundary. Apply authentication and authorization to the actual endpoint.

# 🗁 Rewrites and Localization

Rewrites can map localized URLs to internal content routes.

For example:

```text
/en/about
/bn/about
```

Both can serve content from an internal route structure.

A simple rewrite configuration:

```tsx
// next.config.ts

const nextConfig = {
  async rewrites() {
    return [
      {
        source: "/en/about",
        destination: "/about",
      },
      {
        source: "/bn/about",
        destination: "/about",
      },
    ];
  },
};

export default nextConfig;
```

This demonstrates URL mapping, but it does not automatically provide language-specific content.

The application must still determine which language should be rendered, for example through route parameters, request information, or an appropriate localization architecture.

For more advanced localization, Proxy may be a better choice.

# 🗁 Common Rewrite Mistakes

**Incorrect source pattern**

A rewrite may not match the intended nested paths if the pattern is too restrictive.

Use:

```tsx
{
  source: "/docs/:path*",
  destination: "/documentation/:path*",
}
```

**Redirect loop**

Avoid combining redirects and rewrites in a way that repeatedly maps between the same routes.

**Incorrect external destination**

Verify that external destination URLs are valid and reachable from the deployment environment.

**Unintended API routing**

A broad rewrite can accidentally capture API endpoints or other application routes.

**Incorrect rewrite phase**

A rewrite in `beforeFiles` can take priority over a matching filesystem route. Choose the appropriate phase deliberately.

**Exposing internal implementation assumptions**

Rewrites hide destination URLs from the browser address bar, but they do not provide access control.

**Environment configuration problems**

Ensure that external destination variables exist in every deployment environment.

# 🗁 Debugging Rewrites

When a rewrite does not work as expected, inspect the following:

* Is `next.config.ts` in the correct project location?
* Is the `rewrites()` function correctly exported?
* Does the source pattern match the requested URL?
* Is the destination valid?
* Is the correct rewrite phase being used?
* Does an earlier redirect or Proxy response intercept the request?
* Does an existing filesystem route affect the selected phase?
* Is the external destination reachable?
* Are query parameters being preserved as expected?
* Has the development server been restarted after configuration changes?

For configuration changes, restart the Next.js development server and test the resulting behavior.

# 🗁 Best Practices

* Use rewrites for internal URL mapping.
* Prefer `next.config.ts` for predictable static rewrite rules.
* Use Proxy for request-dependent rewrite decisions.
* Keep public URLs clean and meaningful.
* Use dynamic parameters carefully.
* Choose the correct rewrite phase.
* Avoid broad patterns that capture unrelated routes.
* Verify external destination availability.
* Keep sensitive backend URLs in private environment variables.
* Do not treat hidden internal routes as protected routes.
* Test source patterns and query parameter behavior.
* Avoid redirect and rewrite loops.
* Document complex route mappings.
* Preserve compatibility when migrating legacy routes.

# 🗁 Practical Exercises

**Exercise: Basic Rewrite**

* Create an internal `/catalog` page.
* Rewrite `/products` to `/catalog`.
* Verify that the browser URL remains `/products`.

**Exercise: Dynamic Rewrite**

* Create `/catalog/products/[id]`.
* Rewrite `/products/:id` to the internal route.
* Test multiple product IDs.

**Exercise: Nested Rewrite**

* Create a `/documentation` route structure.
* Map `/docs/:path*` to `/documentation/:path*`.
* Test nested documentation URLs.

**Exercise: External Rewrite**

* Configure a backend API destination.
* Rewrite `/api/:path*` to the backend.
* Test API requests.

**Exercise: Conditional Rewrite**

* Use the `has` property to match a request header.
* Route matching requests to a beta page.
* Verify that non-matching requests use normal routing.

**Exercise: Rewrite Phases**

* Create one `beforeFiles` rule.
* Create one `afterFiles` rule.
* Create one `fallback` rule.
* Observe how each phase affects route resolution.

**Exercise: Proxy Rewrite**

* Rewrite `/special` to `/special-content`.
* Add a cookie-based condition.
* Test both matching and non-matching requests.

**Exercise: Legacy Route Migration**

* Map an old URL structure to a new route structure.
* Preserve dynamic path parameters.
* Test existing links and bookmarks.

# 🗁 Key Takeaways

* Rewrites map an incoming URL to another destination without changing the browser URL.
* `source` defines the incoming URL pattern.
* `destination` defines the internal or external destination.
* Rewrites support dynamic path parameters.
* `has` and `missing` allow conditional matching.
* `next.config.ts` supports `beforeFiles`, `afterFiles`, and `fallback` rewrite phases.
* External rewrites can connect Next.js to a separate backend.
* Proxy supports request-dependent rewrites through `NextResponse.rewrite()`.
* Rewrites and redirects have different browser behavior.
* Rewrites do not provide authentication or authorization.
* Use static rewrites for predictable mappings and Proxy for custom request-dependent routing.
