# Request Processing in Next.js

Request processing describes how Next.js receives, analyzes, routes, executes, and responds to incoming HTTP requests.

Understanding this process is essential for building scalable applications, debugging routing problems, implementing authentication, optimizing performance, and designing reliable backend integrations.

A request may pass through several parts of the Next.js architecture:

* HTTP request handling.
* Configuration-based headers and redirects.
* Proxy execution.
* URL rewriting.
* Route matching.
* Server Components.
* Route Handlers.
* Data fetching.
* Response generation.
* Streaming and caching.

Understanding how these stages interact helps you decide where application logic belongs.

# 🗁 Understanding the Request Lifecycle

When a browser requests a Next.js application, the request enters the Next.js server or hosting platform.

Next.js processes the request and determines how to respond.

A simplified lifecycle:

```text
Browser
   |
   | HTTP Request
   v
Next.js Server / Hosting Platform
   |
   v
Request Processing
   |
   +---- Configured Headers
   |
   +---- Configured Redirects
   |
   +---- Proxy
   |
   +---- Rewrites
   |
   v
Route Matching
   |
   +---- Page Route
   |
   +---- Route Handler
   |
   +---- Static Asset
   |
   v
Application Execution
   |
   +---- Authentication
   |
   +---- Data Fetching
   |
   +---- Rendering
   |
   v
Response Generation
   |
   +---- HTML
   |
   +---- JSON
   |
   +---- Redirect
   |
   +---- Error
   |
   v
Browser
```

This is a conceptual overview rather than a complete description of every internal routing and rendering step.

The actual processing path depends on the request type, route configuration, caching behavior, and deployment environment.

# 🗁 Understanding an HTTP Request

An HTTP request contains information that tells the server what resource the client wants and how it wants to interact with it.

Example:

```http
GET /api/products?page=1 HTTP/1.1
Host: example.com
Accept: application/json
User-Agent: Mozilla/5.0
Authorization: Bearer example-token
```

Important request components:

| Component | Description |
| --- | --- |
| Method | Defines the requested operation |
| URL | Identifies the requested resource |
| Headers | Provide additional request information |
| Query parameters | Supply URL-based parameters |
| Body | Carries submitted data |
| Cookies | Store client-side state |

Common HTTP methods:

| Method | Typical purpose |
| --- | --- |
| GET | Retrieve information |
| POST | Submit or create information |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |
| OPTIONS | Discover communication options or handle CORS preflight |

Next.js uses these request details to determine how the application should respond.

# 🗁 Understanding Request URLs

A request URL contains several components.

Example:

```text
https://example.com/products/101?category=electronics&page=2
```

| Component | Value |
| --- | --- |
| Protocol | `https` |
| Hostname | `example.com` |
| Pathname | `/products/101` |
| Query string | `category=electronics&page=2` |
| Product ID | `101` |

In a Route Handler or Proxy, you can inspect the URL using the standard `URL` API.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  const category = request.nextUrl.searchParams.get(
    "category"
  );

  const page = request.nextUrl.searchParams.get(
    "page"
  );

  console.log({
    pathname,
    category,
    page,
  });

  return NextResponse.next();
}
```

The `nextUrl` property provides convenient access to URL information in Next.js request-processing code.

# 🗁 Understanding Request Headers

HTTP headers provide metadata about a request.

Example:

```http
GET /dashboard HTTP/1.1
Host: example.com
Accept: text/html
Accept-Language: en-US
User-Agent: Mozilla/5.0
Cookie: theme=dark
```

Headers can communicate:

* Accepted content types.
* Preferred languages.
* Authentication credentials.
* Client information.
* Caching preferences.
* Content formats.
* Origin information.

You can read request headers in a Route Handler:

```tsx
// app/api/example/route.ts

export async function GET(request: Request) {
  const userAgent = request.headers.get("user-agent");

  const acceptLanguage = request.headers.get(
    "accept-language"
  );

  return Response.json({
    userAgent,
    acceptLanguage,
  });
}
```

In Server Components, Next.js provides the asynchronous `headers()` function.

```tsx
// app/dashboard/page.tsx

import { headers } from "next/headers";

export default async function DashboardPage() {
  const requestHeaders = await headers();

  const userAgent = requestHeaders.get("user-agent");

  return (
    <main>
      <h1>Dashboard</h1>
      <p>User Agent: {userAgent}</p>
    </main>
  );
}
```

The `headers()` function is read-only. To modify outgoing response headers, use an appropriate response API or configuration.

# 🗁 Understanding Request Cookies

Cookies allow the browser to send stored values with subsequent requests.

Example request:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session=abc123; theme=dark
```

In Proxy:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const session = request.cookies.get("session");

  const theme = request.cookies.get("theme");

  console.log({
    session: session?.value,
    theme: theme?.value,
  });

  return NextResponse.next();
}
```

In Server Components:

```tsx
// app/dashboard/page.tsx

import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const theme = cookieStore.get("theme")?.value;

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Theme: {theme}</p>
    </main>
  );
}
```

The `cookies()` function is asynchronous in modern Next.js versions.

Cookies are commonly used for:

* Authentication sessions.
* User preferences.
* Localization.
* Shopping cart identifiers.
* Feature assignments.

Never treat a cookie value as trustworthy without appropriate server-side validation.

# 🗁 Understanding the Next.js Request Pipeline

Next.js has a documented order for several routing-related features.

A simplified routing sequence is:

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

This sequence describes the documented routing configuration stages.

Rendering, caching, streaming, and other internal processing can introduce additional behavior beyond this simplified sequence.

# 🗁 Configured Headers

Next.js supports static response headers through `next.config.ts`.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: "/:path*",
        headers: [
          {
            key: "X-Content-Type-Options",
            value: "nosniff",
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

This adds the configured response header to matching routes.

Static headers are useful when the same configuration should apply consistently without request-dependent logic.

# 🗁 Configured Redirects

Next.js can redirect requests before normal route rendering.

Example:

```tsx
// next.config.ts

const nextConfig = {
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

When a request matches `/old-page`, Next.js returns a permanent redirect.

This is useful for URL migrations and predictable routing rules.

# 🗁 Proxy Execution

Proxy runs before the matched route is completed.

It can inspect the incoming request and determine how it should proceed.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  if (pathname === "/maintenance") {
    return NextResponse.next();
  }

  if (pathname.startsWith("/admin")) {
    const session = request.cookies.get("session");

    if (!session) {
      return NextResponse.redirect(
        new URL("/login", request.url)
      );
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/admin/:path*", "/maintenance"],
};
```

This example demonstrates request-level routing decisions.

The session check is only preliminary. The actual administrative operations must independently validate identity and permissions.

# 🗁 URL Rewriting

Rewrites map an incoming URL to another destination without changing the browser's displayed URL.

Example:

```tsx
// next.config.ts

const nextConfig = {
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

Request:

```text
/products
```

Internal destination:

```text
/catalog
```

The browser continues displaying `/products`.

Rewrites are useful for:

* Legacy route compatibility.
* External API proxying.
* Internal URL mapping.
* Multi-tenant routing.
* Localization.

# 🗁 Route Matching

After request-processing rules have been evaluated, Next.js resolves the request to an appropriate route or resource.

In the App Router, routes are defined through the `app` directory.

Example:

```text
app/
├── page.tsx
├── about/
│   └── page.tsx
├── products/
│   ├── page.tsx
│   └── [id]/
│       └── page.tsx
└── api/
    └── products/
        └── route.ts
```

Example URL mapping:

| URL | Matched resource |
| --- | --- |
| `/` | `app/page.tsx` |
| `/about` | `app/about/page.tsx` |
| `/products` | `app/products/page.tsx` |
| `/products/101` | `app/products/[id]/page.tsx` |
| `/api/products` | `app/api/products/route.ts` |

Next.js uses the filesystem route structure to identify the appropriate application entry point.

# 🗁 Dynamic Route Processing

Dynamic routes allow applications to process URLs containing variable path segments.

Example:

```text
app/
└── products/
    └── [id]/
        └── page.tsx
```

The page receives the dynamic parameter.

```tsx
// app/products/[id]/page.tsx

type ProductPageProps = {
  params: Promise<{
    id: string;
  }>;
};

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  return (
    <main>
      <h1>Product ID: {id}</h1>
    </main>
  );
}
```

Modern Next.js versions provide `params` asynchronously in Server Components.

A request to `/products/101` provides:

```text
id = 101
```

The application can use this parameter to retrieve the corresponding product.

# 🗁 Page Rendering

After a page route is matched, Next.js executes the required application code.

A Server Component can retrieve data and generate the page output.

Example:

```tsx
// app/products/page.tsx

type Product = {
  id: number;
  name: string;
};

export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products.");
  }

  const products: Product[] = await response.json();

  return (
    <main>
      <h1>Products</h1>

      <ul>
        {products.map((product) => (
          <li key={product.id}>
            {product.name}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

The Server Component executes on the server and generates the required page output.

The actual rendering strategy depends on the route's configuration, data dependencies, caching, and Next.js version.

# 🗁 Route Handler Processing

Route Handlers process HTTP requests for specific endpoints.

They are implemented using a `route.ts` or `route.js` file.

Example:

```tsx
// app/api/products/route.ts

export async function GET() {
  const products = [
    {
      id: 1,
      name: "Keyboard",
    },
    {
      id: 2,
      name: "Mouse",
    },
  ];

  return Response.json({
    products,
  });
}
```

When the browser requests:

```text
GET /api/products
```

Next.js executes the exported `GET` function and returns a JSON response.

Route Handlers are suitable for:

* REST APIs.
* Webhooks.
* External service integration.
* File uploads.
* Custom HTTP responses.
* Backend operations.

# 🗁 Understanding HTTP Responses

After processing a request, Next.js returns an HTTP response.

A response generally contains:

* Status code.
* Response headers.
* Response body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Request successful"
}
```

Common HTTP status codes:

| Status | Meaning |
| --- | --- |
| `200` | OK |
| `201` | Created |
| `204` | No Content |
| `301` | Moved Permanently |
| `302` | Found |
| `303` | See Other |
| `307` | Temporary Redirect |
| `308` | Permanent Redirect |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `405` | Method Not Allowed |
| `409` | Conflict |
| `422` | Unprocessable Content |
| `429` | Too Many Requests |
| `500` | Internal Server Error |
| `503` | Service Unavailable |

Choose status codes according to the actual result of the operation.

# 🗁 Understanding Response Types

Next.js can return different types of HTTP responses.

**HTML Response**

Used for rendered pages.

```tsx
// app/page.tsx

export default function HomePage() {
  return <h1>Hello Next.js</h1>;
}
```

**JSON Response**

Commonly used by Route Handlers.

```tsx
export async function GET() {
  return Response.json({
    message: "Hello API",
  });
}
```

**Redirect Response**

Used when the browser should navigate to another URL.

```tsx
import { redirect } from "next/navigation";

export default function Page() {
  redirect("/dashboard");
}
```

**Error Response**

Used when the request cannot be completed successfully.

```tsx
export async function GET() {
  return Response.json(
    {
      error: "Resource not found",
    },
    {
      status: 404,
    }
  );
}
```

# 🗁 Streaming and Request Processing

Next.js supports streaming responses.

Instead of waiting for the entire page to finish rendering, the server can send completed parts progressively.

A simplified workflow:

```text
Incoming Request
       |
       v
Route Rendering
       |
       v
Generate Initial UI
       |
       v
Send Initial Response
       |
       v
Generate Remaining Content
       |
       v
Stream Additional Content
       |
       v
Browser Updates UI
```

Streaming is particularly useful when a page contains slow data dependencies.

Example:

```tsx
// app/dashboard/page.tsx

import { Suspense } from "react";

async function DashboardData() {
  const data = await getDashboardData();

  return <pre>{JSON.stringify(data, null, 2)}</pre>;
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<p>Loading dashboard...</p>}>
        <DashboardData />
      </Suspense>
    </main>
  );
}
```

`getDashboardData()` represents application-specific asynchronous data-access logic.

The Suspense boundary allows the surrounding page to render while the asynchronous component is pending.

# 🗁 Caching During Request Processing

Caching can reduce repeated work and improve performance.

Next.js supports several caching mechanisms, including:

* Request memoization.
* Data Cache.
* Full Route Cache.
* Router Cache.

These mechanisms have different scopes and lifetimes.

Modern Next.js versions have changed their caching defaults over time. For example, in Next.js 15 and later, ordinary `fetch()` requests are not cached by default unless caching is explicitly configured.

Example:

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    cache: "force-cache",
  }
);
```

For a request that should always retrieve fresh data:

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    cache: "no-store",
  }
);
```

With Cache Components enabled in supported versions, features such as `use cache`, `cacheLife`, and `cacheTag` provide additional caching capabilities.

Caching decisions should be based on data freshness requirements and application behavior.

# 🗁 Authentication During Request Processing

Authentication determines who is making a request.

Authorization determines what that user is allowed to access.

A typical authenticated request may follow this process:

```text
Browser Request
       |
       v
Session Cookie
       |
       v
Proxy (Optional Early Check)
       |
       v
Protected Route
       |
       v
Server-Side Session Validation
       |
       v
Authorization Check
       |
   +---+---+
   |       |
Allowed  Denied
   |       |
   v       v
Execute  Return
Action   403
   |
   v
Return Data
```

Proxy can perform early request-level filtering.

However, the actual server-side operation must validate the session and permissions.

Example:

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

`verifySession()` represents application-specific session validation.

A protected operation:

```tsx
// lib/products.ts

import { requireUser } from "@/lib/auth";

export async function getPrivateProducts() {
  const user = await requireUser();

  return getProductsForUser(user.id);
}
```

`getProductsForUser()` represents application-specific data-access logic.

This keeps authorization close to the protected operation.

# 🗁 Error Handling During Request Processing

Errors can occur at different stages:

* Invalid request data.
* Authentication failure.
* Authorization failure.
* Missing resources.
* External API failures.
* Database failures.
* Rendering failures.
* Unexpected server errors.

Different errors require different handling strategies.

Example in a Route Handler:

```tsx
// app/api/products/route.ts

export async function GET() {
  try {
    const products = await getProducts();

    return Response.json({
      products,
    });
  } catch {
    return Response.json(
      {
        error: "Unable to retrieve products.",
      },
      {
        status: 500,
      }
    );
  }
}
```

`getProducts()` represents application-specific data-access logic.

For page rendering errors, Next.js provides error boundaries through files such as `error.tsx`.

For missing routes or resources, use `not-found.tsx` and `notFound()`.

Handle errors at the layer where they can be interpreted and reported correctly.

# 🗁 Request Processing and API Architecture

A typical application separates request processing from business logic.

Example architecture:

```text
Browser
   |
   v
Next.js Application
   |
   v
Request Processing
   |
   +---- Proxy
   |
   +---- Routing
   |
   v
Route Handler / Server Action
   |
   v
Application Service
   |
   v
Data Access Layer
   |
   v
Database
```

Responsibilities:

| Layer | Responsibility |
| --- | --- |
| Proxy | Request-level routing decisions |
| Route Handler | HTTP endpoint handling |
| Server Action | Server-side mutations and form actions |
| Service | Business rules and application operations |
| Repository | Data access |
| Database | Persistent storage |

This separation makes the application easier to maintain and test.

# 🗁 Request Processing in Development and Production

Request processing can differ between development and production environments.

**Development**

Next.js development mode provides:

* Fast Refresh.
* Development error overlays.
* Detailed error messages.
* Source maps.
* Development tooling.

**Production**

A production deployment uses optimized application output.

It may include:

* Compiled server and client bundles.
* Static assets.
* Route rendering optimizations.
* Configured caching.
* Streaming.
* Deployment-platform request routing.

Do not assume that behavior observed in development always reflects production caching, rendering, or infrastructure behavior.

Test important request-processing behavior using a production build.

# 🗁 Debugging Request Processing

When a request does not behave as expected, debug it systematically.

**Inspect the incoming request**

Check:

* URL.
* HTTP method.
* Headers.
* Cookies.
* Query parameters.
* Request body.

**Inspect routing configuration**

Check:

* `next.config.ts`.
* Redirect rules.
* Rewrite rules.
* Proxy matchers.
* Dynamic route segments.
* Route Handler locations.

**Inspect application execution**

Check:

* Server Component logic.
* Route Handler execution.
* Authentication checks.
* Data fetching.
* Database operations.
* Error boundaries.

**Inspect the response**

Check:

* HTTP status.
* Response headers.
* Response body.
* Redirect destination.
* Response timing.

Useful command:

```bash
curl -i https://example.com/api/products
```

Follow redirects:

```bash
curl -iL https://example.com/old-page
```

Send a custom header:

```bash
curl -i \
  -H "x-app-version: beta" \
  https://example.com/dashboard
```

Send a cookie:

```bash
curl -i \
  --cookie "session=example-token" \
  https://example.com/dashboard
```

These commands help isolate routing and request-handling problems without relying exclusively on browser behavior.

# 🗁 Common Request Processing Mistakes

**Putting business logic in Proxy**

Proxy should focus on lightweight request interception rather than complex application operations.

**Trusting request headers**

Client-supplied headers can be manipulated. Do not treat them as proof of identity or permissions.

**Using cookies without validation**

A cookie's existence does not prove that the session is legitimate.

**Misconfiguring matchers**

A broad matcher can intercept static assets, APIs, and unrelated routes.

**Creating redirect loops**

Ensure that redirect destinations do not repeatedly satisfy the same redirect condition.

**Confusing rewrites with redirects**

Rewrites preserve the browser URL. Redirects change it.

**Ignoring HTTP status codes**

Use meaningful status codes to describe the actual result of a request.

**Duplicating authorization logic**

Keep authorization close to the protected data or operation and apply it consistently.

**Assuming all requests render pages**

Requests may target Route Handlers, static assets, metadata files, or other resources.

**Ignoring caching behavior**

Understand the caching strategy before assuming that every request performs a fresh data fetch.

# 🗁 Best Practices

* Understand the request lifecycle before implementing routing logic.
* Keep Proxy focused on lightweight request processing.
* Use configuration for predictable headers and redirects.
* Use rewrites for internal URL mapping.
* Use Route Handlers for HTTP API operations.
* Use Server Components for server-rendered application UI.
* Validate request data at application boundaries.
* Validate sessions using trusted server-side logic.
* Enforce authorization at the data-access or operation layer.
* Return meaningful HTTP status codes.
* Handle errors at the appropriate layer.
* Understand caching behavior and data freshness.
* Use streaming for appropriate asynchronous rendering scenarios.
* Test routing behavior in development and production.
* Log useful request metadata without exposing sensitive information.
* Separate routing, business logic, and data-access responsibilities.

# 🗁 Practical Exercises

**Exercise: Inspect HTTP Requests**

* Create a Route Handler.
* Read the request method.
* Inspect request headers.
* Extract query parameters.
* Return the information as JSON.

**Exercise: Inspect Cookies**

* Create a theme cookie.
* Read it in Proxy.
* Read it in a Server Component.
* Compare both approaches.

**Exercise: Build Request Processing Rules**

* Configure global response headers.
* Add a permanent redirect.
* Create a rewrite.
* Add a Proxy matcher.
* Test the execution behavior.

**Exercise: Dynamic Route Processing**

* Create `/products/[id]`.
* Read the asynchronous route parameters.
* Retrieve a product using its ID.
* Handle missing products with `notFound()`.

**Exercise: Build an API Endpoint**

* Create `/api/products`.
* Implement GET and POST.
* Validate incoming request data.
* Return appropriate status codes.
* Handle errors.

**Exercise: Implement Authentication**

* Create a session-validation function.
* Add an early Proxy check.
* Validate the session in a Route Handler.
* Enforce resource-level authorization.

**Exercise: Implement Streaming**

* Create a page with multiple asynchronous sections.
* Add Suspense boundaries.
* Display loading fallbacks.
* Observe how content is streamed.

**Exercise: Debug Request Processing**

* Use browser developer tools.
* Inspect request and response headers.
* Test requests with `curl`.
* Identify redirect loops.
* Debug an incorrect rewrite.
* Investigate a 404 response.

**Exercise: Design a Request Architecture**

* Separate Proxy logic.
* Implement Route Handlers.
* Create application services.
* Add a repository layer.
* Connect the application to a database.
* Document the responsibilities of each layer.

# 🗁 Key Takeaways

* Request processing describes how Next.js handles incoming HTTP requests.
* Requests contain methods, URLs, headers, cookies, and optional bodies.
* Next.js has a documented routing pipeline involving headers, redirects, Proxy, rewrites, and route matching.
* Proxy handles lightweight request interception.
* Rewrites map URLs internally without changing the browser URL.
* Route matching identifies the appropriate page or endpoint.
* Server Components generate server-rendered application UI.
* Route Handlers implement HTTP endpoints.
* Responses contain status codes, headers, and bodies.
* Next.js supports streaming and multiple caching mechanisms.
* Authentication and authorization must be enforced using trusted server-side logic.
* Proper separation of routing, business logic, and data access improves application architecture.
