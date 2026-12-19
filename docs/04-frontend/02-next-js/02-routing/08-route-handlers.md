# Next.js Route Handlers

Route Handlers allow you to create custom HTTP endpoints inside a Next.js application.

They provide a way to handle HTTP requests and return HTTP responses without creating a separate backend server.

Route Handlers are particularly useful for:

* Building REST APIs.
* Receiving form submissions.
* Processing webhook requests.
* Reading and writing application data.
* Integrating external services.
* Handling authentication-related endpoints.
* Returning JSON responses.
* Processing file uploads.

They use the Web Request and Response APIs and are defined inside the App Router using a special `route.ts` or `route.js` file.

# 🗁 What Are Route Handlers?

A Route Handler is a server-side function that handles incoming HTTP requests for a specific URL.

For example, consider this structure:

```text
app/
└── api/
    └── users/
        └── route.ts
```

The `route.ts` file defines an API endpoint:

```text
GET /api/users
POST /api/users
```

You can implement different HTTP methods inside the same file.

```tsx
// app/api/users/route.ts

export async function GET() {
  return Response.json({
    message: "Users retrieved successfully",
  });
}

export async function POST() {
  return Response.json({
    message: "User created successfully",
  });
}
```

Next.js automatically associates the exported HTTP method functions with the corresponding request methods.

# 🗁 Route Handler File Convention

Route Handlers use the following naming convention:

```text
route.ts
```

or:

```text
route.js
```

Example project structure:

```text
app/
├── page.tsx
│
├── about/
│   └── page.tsx
│
└── api/
    ├── users/
    │   └── route.ts
    │
    └── products/
        └── route.ts
```

This creates the following endpoints:

| File | Endpoint |
| --- | --- |
| `app/api/users/route.ts` | `/api/users` |
| `app/api/products/route.ts` | `/api/products` |

A Route Handler is different from a page.

* `page.tsx` renders a user interface.
* `route.ts` handles HTTP requests and returns HTTP responses.

You cannot define a `page.tsx` and a `route.ts` for the same route segment at the same level.

# 🗁 Supported HTTP Methods

Next.js Route Handlers support these HTTP methods:

| Method | Purpose |
| --- | --- |
| GET | Retrieve data |
| POST | Create or process data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without a response body |
| OPTIONS | Describe communication options |

Example:

```tsx
// app/api/users/route.ts

export async function GET() {
  return Response.json({
    method: "GET",
  });
}

export async function POST() {
  return Response.json({
    method: "POST",
  });
}

export async function PUT() {
  return Response.json({
    method: "PUT",
  });
}

export async function PATCH() {
  return Response.json({
    method: "PATCH",
  });
}

export async function DELETE() {
  return Response.json({
    method: "DELETE",
  });
}
```

Next.js also handles unsupported HTTP methods by returning an appropriate `405 Method Not Allowed` response.

# 🗁 Creating a GET Endpoint

The GET method is used to retrieve resources.

Example:

```tsx
// app/api/users/route.ts

const users = [
  {
    id: 1,
    name: "John",
    email: "john@example.com",
  },
  {
    id: 2,
    name: "Sarah",
    email: "sarah@example.com",
  },
];

export async function GET() {
  return Response.json({
    success: true,
    data: users,
  });
}
```

Request:

```http
GET /api/users
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "John",
      "email": "john@example.com"
    },
    {
      "id": 2,
      "name": "Sarah",
      "email": "sarah@example.com"
    }
  ]
}
```

You can test this endpoint using:

* Browser address bar for simple GET requests.
* Postman.
* Insomnia.
* cURL.
* JavaScript `fetch()`.

# 🗁 Creating a POST Endpoint

The POST method is commonly used to create a resource or submit data.

Route Handler:

```tsx
// app/api/users/route.ts

interface CreateUserInput {
  name: string;
  email: string;
}

export async function POST(request: Request) {
  const body: CreateUserInput = await request.json();

  const user = {
    id: crypto.randomUUID(),
    name: body.name,
    email: body.email,
  };

  return Response.json(
    {
      success: true,
      message: "User created successfully",
      data: user,
    },
    {
      status: 201,
    }
  );
}
```

Request:

```http
POST /api/users
Content-Type: application/json
```

Request body:

```json
{
  "name": "Alex",
  "email": "alex@example.com"
}
```

Response:

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "generated-id",
    "name": "Alex",
    "email": "alex@example.com"
  }
}
```

The example demonstrates request handling. A production endpoint should validate the request body and persist the resource in a database.

# 🗁 Understanding Request and Response

Route Handlers use standard Web API objects:

* `Request`
* `Response`

These APIs are available in the Next.js server runtime.

**Request**

The Request object represents the incoming HTTP request.

You can use it to access:

* Request method.
* URL.
* Headers.
* Request body.
* Query parameters.
* Cookies through the appropriate Next.js API.

Example:

```tsx
export async function POST(request: Request) {
  const method = request.method;
  const url = request.url;

  return Response.json({
    method,
    url,
  });
}
```

**Response**

The Response object represents the HTTP response returned to the client.

Example:

```tsx
export async function GET() {
  return new Response("Hello from Next.js", {
    status: 200,
    headers: {
      "Content-Type": "text/plain",
    },
  });
}
```

You can also return JSON conveniently:

```tsx
export async function GET() {
  return Response.json({
    message: "Hello from API",
  });
}
```

# 🗁 Reading Request Bodies

Different requests can contain different body formats.

The Request API provides methods for reading them.

| Method | Purpose |
| --- | --- |
| `request.json()` | Read JSON data |
| `request.text()` | Read plain text |
| `request.formData()` | Read form data |
| `request.arrayBuffer()` | Read binary data |
| `request.blob()` | Read binary data as a Blob |

Example:

```tsx
export async function POST(request: Request) {
  const body = await request.json();

  return Response.json({
    received: body,
  });
}
```

The request body is a stream and should be consumed appropriately. Avoid trying to read the same body multiple times unless you explicitly clone the request before consuming it.

# 🗁 Handling Query Parameters

Route Handlers can read query parameters from the incoming request URL.

Example request:

```text
GET /api/products?category=electronics&sort=price
```

Implementation:

```tsx
// app/api/products/route.ts

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);

  const category = searchParams.get("category");
  const sort = searchParams.get("sort");

  return Response.json({
    category,
    sort,
  });
}
```

Response:

```json
{
  "category": "electronics",
  "sort": "price"
}
```

You can use query parameters for:

* Filtering.
* Sorting.
* Searching.
* Pagination.
* Selecting response formats.

# 🗁 Handling Dynamic Route Parameters

Route Handlers can also use dynamic route segments.

Example:

```text
app/
└── api/
    └── users/
        └── [id]/
            └── route.ts
```

This creates endpoints such as:

```text
GET /api/users/101
GET /api/users/102
DELETE /api/users/101
```

In current Next.js App Router versions, Route Handler `params` is asynchronous.

Example:

```tsx
// app/api/users/[id]/route.ts

interface RouteContext {
  params: Promise<{
    id: string;
  }>;
}

export async function GET(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;

  return Response.json({
    userId: id,
  });
}
```

You can also implement DELETE:

```tsx
export async function DELETE(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;

  return Response.json({
    message: "User deleted successfully",
    userId: id,
  });
}
```

A real implementation should verify that the user exists and is authorized to delete it.

# 🗁 Updating Resources with PUT

PUT is generally used to replace a resource with a new representation.

Example:

```tsx
// app/api/users/[id]/route.ts

interface RouteContext {
  params: Promise<{
    id: string;
  }>;
}

export async function PUT(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;
  const body = await request.json();

  const updatedUser = {
    id,
    ...body,
  };

  return Response.json({
    message: "User replaced successfully",
    data: updatedUser,
  });
}
```

A complete implementation should validate the submitted representation and perform the corresponding database update.

# 🗁 Partially Updating Resources with PATCH

PATCH is generally used to update selected fields of a resource.

Example:

```tsx
// app/api/users/[id]/route.ts

interface RouteContext {
  params: Promise<{
    id: string;
  }>;
}

export async function PATCH(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;
  const body = await request.json();

  return Response.json({
    message: "User updated successfully",
    userId: id,
    changes: body,
  });
}
```

Example request:

```json
{
  "name": "Updated Name"
}
```

Unlike a full replacement, a PATCH operation usually modifies only the supplied fields.

# 🗁 Deleting Resources with DELETE

DELETE is used to remove a resource.

Example:

```tsx
// app/api/users/[id]/route.ts

interface RouteContext {
  params: Promise<{
    id: string;
  }>;
}

export async function DELETE(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;

  // Perform the database deletion here.

  return new Response(null, {
    status: 204,
  });
}
```

A `204 No Content` response indicates that the operation succeeded without returning a response body.

# 🗁 Handling Errors

Route Handlers should return meaningful HTTP status codes and consistent error responses.

Example:

```tsx
// app/api/users/route.ts

export async function POST(request: Request) {
  try {
    const body = await request.json();

    if (!body.name || !body.email) {
      return Response.json(
        {
          success: false,
          message: "Name and email are required",
        },
        {
          status: 400,
        }
      );
    }

    return Response.json(
      {
        success: true,
        message: "User created successfully",
      },
      {
        status: 201,
      }
    );
  } catch {
    return Response.json(
      {
        success: false,
        message: "Invalid request body",
      },
      {
        status: 400,
      }
    );
  }
}
```

Common HTTP status codes:

| Status | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 500 | Internal Server Error |

Use status codes that accurately describe the outcome of the operation.

# 🗁 Handling HTTP Headers

You can read request headers using the Request object.

```tsx
export async function GET(request: Request) {
  const authorization = request.headers.get("authorization");
  const contentType = request.headers.get("content-type");

  return Response.json({
    authorization,
    contentType,
  });
}
```

You can also set response headers.

```tsx
export async function GET() {
  return Response.json(
    {
      message: "Success",
    },
    {
      headers: {
        "Cache-Control": "no-store",
        "X-Application": "Next.js",
      },
    }
  );
}
```

Headers are useful for caching, content negotiation, authentication, and cross-origin configuration.

Never expose secret credentials or sensitive internal information through response headers.

# 🗁 Handling Cookies

Next.js provides the `cookies()` API for reading and modifying cookies in server-side contexts.

In current Next.js versions, `cookies()` is asynchronous.

Example:

```tsx
// app/api/session/route.ts

import { cookies } from "next/headers";

export async function GET() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  return Response.json({
    authenticated: Boolean(session),
  });
}
```

You can also set a cookie through the response:

```tsx
export async function POST() {
  const response = Response.json({
    success: true,
  });

  response.headers.append(
    "Set-Cookie",
    "theme=dark; Path=/; HttpOnly; SameSite=Lax; Secure"
  );

  return response;
}
```

For production authentication, configure cookie properties carefully:

* `HttpOnly` prevents access through browser JavaScript.
* `Secure` restricts transmission to HTTPS.
* `SameSite` controls cross-site cookie behavior.
* `Path` defines the URL scope.
* `Max-Age` or `Expires` controls lifetime.

Use the Next.js `cookies()` API when appropriate, especially for structured cookie handling.

# 🗁 CORS in Route Handlers

Cross-Origin Resource Sharing (CORS) controls whether browsers allow frontend applications from different origins to access an endpoint.

For example:

```text
Frontend: https://frontend.example.com
API:      https://api.example.com
```

These are different origins.

A Route Handler can configure CORS headers.

```tsx
// app/api/public/route.ts

const corsHeaders = {
  "Access-Control-Allow-Origin": "https://frontend.example.com",
  "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization",
};

export async function OPTIONS() {
  return new Response(null, {
    status: 204,
    headers: corsHeaders,
  });
}

export async function GET() {
  return Response.json(
    {
      message: "Public API response",
    },
    {
      headers: corsHeaders,
    }
  );
}
```

For credentialed cross-origin requests, configure the allowed origin explicitly and use the appropriate credential headers. Wildcard origins cannot be used with credentialed CORS requests.

CORS is a browser-enforced access mechanism, not an authentication or authorization system.

# 🗁 Using Route Handlers with a Database

Route Handlers can interact with databases through server-side libraries.

For example, imagine a Prisma-based application.

```tsx
// app/api/users/route.ts

import { prisma } from "@/lib/prisma";

export async function GET() {
  const users = await prisma.user.findMany();

  return Response.json({
    success: true,
    data: users,
  });
}
```

Creating a user:

```tsx
export async function POST(request: Request) {
  const body = await request.json();

  const user = await prisma.user.create({
    data: {
      name: body.name,
      email: body.email,
    },
  });

  return Response.json(
    {
      success: true,
      data: user,
    },
    {
      status: 201,
    }
  );
}
```

A production implementation should validate incoming data, enforce unique constraints, handle database errors, and apply authorization checks.

# 🗁 Calling Route Handlers from React

You can call your Route Handlers from Client Components using the browser's `fetch()` API.

Example:

```tsx
"use client";

import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

export default function UsersPage() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch("/api/users");

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const result = await response.json();

        setUsers(result.data);
      } catch (error) {
        console.error(error);
      } finally {
        setLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (loading) {
    return <p>Loading users...</p>;
  }

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <article key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </article>
      ))}
    </main>
  );
}
```

This example demonstrates client-side fetching from an internal API endpoint.

For data needed only by a Server Component, calling your own Route Handler is often unnecessary. Access the database or service directly from server-side code to avoid an additional HTTP request.

# 🗁 Route Handlers and Server Actions

Both Route Handlers and Server Actions allow server-side operations, but they serve different purposes.

| Feature | Route Handlers | Server Actions |
| --- | --- | --- |
| Main purpose | HTTP API endpoints | Server-side application mutations |
| Invocation | HTTP requests | Framework-managed function calls |
| HTTP methods | Explicitly defined | Framework-managed |
| External API clients | Suitable | Not intended as a general public API |
| Form integration | Through HTTP requests | Direct form action integration |
| Typical use | REST APIs and webhooks | Form submissions and application mutations |

Use Route Handlers when you need a clearly defined HTTP interface.

Use Server Actions when implementing server-side operations directly integrated with your Next.js application.

# 🗁 Route Handlers and Caching

Route Handler caching behavior depends on the HTTP method, request characteristics, and Next.js version.

In current App Router behavior:

* GET Route Handlers are not cached by default.
* You can explicitly opt into caching where supported and appropriate.
* Methods such as POST, PUT, PATCH, and DELETE are not cached as ordinary response-producing GET requests.
* Request-specific data and dynamic APIs can affect caching behavior.

For example, a GET handler can explicitly opt into a static response where appropriate:

```tsx
// app/api/config/route.ts

export const dynamic = "force-static";

export async function GET() {
  return Response.json({
    application: "Hands-on Notes",
    version: "1.0.0",
  });
}
```

Use caching only when the response is safe to reuse across requests.

Avoid caching user-specific or sensitive responses publicly.

# 🗁 Route Handlers and Runtime Environments

Route Handlers can run in supported Next.js server runtimes.

The two important runtime options are:

* Node.js Runtime.
* Edge Runtime.

**Node.js Runtime**

The Node.js Runtime is the default runtime for Route Handlers.

It supports Node.js APIs and a broad range of server-side libraries.

```tsx
export const runtime = "nodejs";
```

**Edge Runtime**

The Edge Runtime is designed for lightweight request processing in supported environments.

```tsx
export const runtime = "edge";
```

Runtime availability depends on the deployment platform and the APIs required by your application.

If your database driver or dependency requires Node.js APIs, use the Node.js Runtime.

# 🗁 Route Handlers Best Practices

* Use `route.ts` for HTTP endpoint definitions.
* Keep endpoint responsibilities focused.
* Validate all incoming request data.
* Authenticate and authorize protected operations.
* Return meaningful HTTP status codes.
* Use consistent response structures.
* Handle errors without exposing internal details.
* Avoid placing database logic directly inside large Route Handler functions.
* Keep secrets in server-side environment variables.
* Configure CORS only when cross-origin access is required.
* Use appropriate caching policies.
* Avoid unnecessary HTTP calls to your own Route Handlers from Server Components.
* Verify webhook signatures before processing webhook events.
* Apply rate limiting where appropriate.
* Test endpoints independently of the user interface.

# 🗁 Common Mistakes

**Using page.tsx instead of route.ts**

A page renders a user interface. A Route Handler processes HTTP requests.

**Defining unsupported methods**

Only supported HTTP method exports are recognized by the Route Handler convention.

**Forgetting to await request.json()**

Reading a request body is asynchronous.

```tsx
const body = await request.json();
```

**Not validating request data**

TypeScript types do not validate incoming JSON at runtime.

Use a validation library or explicit runtime checks.

**Returning incorrect status codes**

A successful resource creation should generally return `201 Created`, while a successful deletion without a response body can return `204 No Content`.

**Exposing sensitive information**

Never return passwords, private tokens, secret keys, or internal database details in API responses.

**Assuming CORS provides security**

CORS does not replace authentication, authorization, or server-side validation.

**Calling internal APIs unnecessarily**

Server Components can often access databases or backend services directly without making another HTTP request to your own Route Handler.

# 🗁 Practical Exercises

**Exercise: Users API**

Create a users endpoint supporting GET and POST.

**Exercise: Dynamic API**

Create `/api/users/[id]` with GET, PATCH, and DELETE methods.

**Exercise: Product filtering**

Create a products endpoint that supports category and sorting query parameters.

**Exercise: Request validation**

Validate incoming user data and return meaningful error responses.

**Exercise: Database integration**

Connect a Route Handler to PostgreSQL through Prisma or another database library.

**Exercise: Authentication**

Protect a users endpoint so only authorized users can retrieve sensitive information.

**Exercise: File upload**

Create a Route Handler that receives multipart form data and processes an uploaded file.

**Exercise: CORS**

Configure an endpoint to allow requests from a specific frontend origin.

# 🗁 Key Takeaways

* Route Handlers create server-side HTTP endpoints in the Next.js App Router.
* They use `route.ts` or `route.js`.
* Supported methods include GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS.
* Route Handlers use standard Web Request and Response APIs.
* `Response.json()` provides a convenient way to return JSON.
* Query parameters are accessible through the request URL.
* Dynamic route parameters are available through asynchronous `params`.
* Route Handlers can interact with databases and external services.
* They support authentication, authorization, validation, and CORS configuration.
* GET Route Handlers are not cached by default in current App Router behavior.
* Route Handlers are suitable for REST APIs, webhooks, and HTTP integrations.
* Server Actions are often more appropriate for application-specific server mutations.
