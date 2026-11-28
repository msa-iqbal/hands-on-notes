# Route Handlers in Next.js

Route Handlers allow you to create custom HTTP endpoints inside a Next.js application.

They provide a way to handle incoming HTTP requests and return HTTP responses using the Web Request and Response APIs.

Route Handlers are commonly used for:

* Building REST APIs.
* Retrieving application data.
* Creating and updating database records.
* Deleting resources.
* Receiving webhook events.
* Integrating third-party services.
* Processing file uploads.
* Handling authentication-related endpoints.
* Supporting mobile applications and external clients.

Unlike Server Actions, which primarily handle server-side mutations initiated by React components, Route Handlers expose HTTP endpoints that can be accessed through standard HTTP requests.

# 🗁 Understanding Route Handlers

A Route Handler is defined in a special file named `route.ts` or `route.js`.

Example:

```text
app/
├── api/
│   └── users/
│       └── route.ts
└── page.tsx
```

The `route.ts` file defines the HTTP behavior for the `/api/users` endpoint.

**Example:**

```tsx
// app/api/users/route.ts

export async function GET() {
  return Response.json({
    message: "Users API",
  });
}
```

When a client sends a GET request to `/api/users`, Next.js executes the `GET` function and returns its response.

# 🗁 Supported HTTP Methods

Next.js Route Handlers support the following HTTP methods:

| Method | Purpose |
| --- | --- |
| GET | Retrieve resources |
| POST | Create resources or process submissions |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without a response body |
| OPTIONS | Describe communication options |

**Example:**

```tsx
// app/api/example/route.ts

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

Each exported HTTP method function handles its corresponding request method.

If a request uses an unsupported method, Next.js responds with `405 Method Not Allowed`.

# 🗁 Creating Your First API Endpoint

Create the following file:

```text
app/
└── api/
    └── hello/
        └── route.ts
```

**Implementation:**

```tsx
// app/api/hello/route.ts

export async function GET() {
  return Response.json({
    success: true,
    message: "Hello from Next.js API!",
  });
}
```

Start the development server:

```bash
npm run dev
```

Visit:

```text
http://localhost:3000/api/hello
```

Expected response:

```json
{
  "success": true,
  "message": "Hello from Next.js API!"
}
```

You have created your first Next.js API endpoint.

# 🗁 Route Handler File Conventions

Route Handlers use the `route.ts` or `route.js` filename.

They can exist at different levels of the App Router directory.

Example:

```text
app/
├── api/
│   ├── route.ts
│   ├── users/
│   │   ├── route.ts
│   │   └── [id]/
│   │       └── route.ts
│   └── products/
│       └── route.ts
├── dashboard/
│   └── page.tsx
└── page.tsx
```

Corresponding endpoints:

| File | Endpoint |
| --- | --- |
| `app/api/route.ts` | `/api` |
| `app/api/users/route.ts` | `/api/users` |
| `app/api/users/[id]/route.ts` | `/api/users/:id` |
| `app/api/products/route.ts` | `/api/products` |

A `route.ts` file cannot exist at the same route segment level as a `page.tsx` file.

For example, do not define both `app/api/users/page.tsx` and `app/api/users/route.ts` for the same segment.

# 🗁 Handling GET Requests

The GET method retrieves data from a server.

It is commonly used to fetch:

* Users.
* Products.
* Orders.
* Categories.
* Dashboard information.

**Example:**

```tsx
// app/api/products/route.ts

const products = [
  {
    id: 1,
    name: "Laptop",
    price: 1200,
  },
  {
    id: 2,
    name: "Keyboard",
    price: 80,
  },
];

export async function GET() {
  return Response.json(products);
}
```

Request:

```http
GET /api/products
```

Response:

```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 1200
  },
  {
    "id": 2,
    "name": "Keyboard",
    "price": 80
  }
]
```

In a real application, the data would generally come from a database or another service.

# 🗁 Handling POST Requests

POST requests are commonly used to create resources or submit data.

The request body can be read using `request.json()` when the client sends JSON.

**Example:**

```tsx
// app/api/users/route.ts

export async function POST(request: Request) {
  const body = await request.json();

  const user = {
    id: crypto.randomUUID(),
    name: body.name,
    email: body.email,
  };

  return Response.json(
    {
      success: true,
      user,
    },
    {
      status: 201,
    }
  );
}
```

Example request:

```http
POST /api/users
Content-Type: application/json
```

Request body:

```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

Response:

```json
{
  "success": true,
  "user": {
    "id": "generated-id",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```

The `201 Created` status indicates that a resource was successfully created.

This example demonstrates request handling. Production applications must validate the body and persist the resource.

# 🗁 Handling PUT Requests

PUT is generally used to replace an existing resource.

Example:

```tsx
// app/api/users/[id]/route.ts

type RouteContext = {
  params: Promise<{
    id: string;
  }>;
};

export async function PUT(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;
  const body = await request.json();

  const updatedUser = {
    id,
    name: body.name,
    email: body.email,
  };

  return Response.json({
    success: true,
    user: updatedUser,
  });
}
```

Request:

```http
PUT /api/users/123
Content-Type: application/json
```

Body:

```json
{
  "name": "Updated Name",
  "email": "updated@example.com"
}
```

The example constructs a replacement representation. A real implementation should verify that the resource exists and persist the update.

# 🗁 Handling PATCH Requests

PATCH is generally used to partially update a resource.

Unlike PUT, a PATCH request does not necessarily replace the entire resource.

Example:

```tsx
// app/api/users/[id]/route.ts

type RouteContext = {
  params: Promise<{
    id: string;
  }>;
};

export async function PATCH(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;
  const body = await request.json();

  const updatedFields = {
    id,
    ...body,
  };

  return Response.json({
    success: true,
    user: updatedFields,
  });
}
```

Request:

```http
PATCH /api/users/123
Content-Type: application/json
```

Body:

```json
{
  "name": "Updated Name"
}
```

Only the submitted field is intended to change.

A production implementation should explicitly allow permitted fields rather than spreading arbitrary request properties into database updates.

# 🗁 Handling DELETE Requests

DELETE requests remove resources.

Example:

```tsx
// app/api/users/[id]/route.ts

type RouteContext = {
  params: Promise<{
    id: string;
  }>;
};

export async function DELETE(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;

  // Delete the user from the database.

  return Response.json({
    success: true,
    message: `User ${id} deleted successfully.`,
  });
}
```

A successful deletion may return:

* `200 OK` with a response body.
* `204 No Content` without a response body.

Example using `204`:

```tsx
export async function DELETE() {
  // Perform deletion.

  return new Response(null, {
    status: 204,
  });
}
```

# 🗁 Accessing Dynamic Route Parameters

Route Handlers support dynamic route segments.

Example structure:

```text
app/
└── api/
    └── products/
        └── [id]/
            └── route.ts
```

The `[id]` segment represents a dynamic value.

For example:

```text
/api/products/101
/api/products/102
/api/products/103
```

The parameter is available through the second argument passed to the handler.

**Example:**

```tsx
// app/api/products/[id]/route.ts

type RouteContext = {
  params: Promise<{
    id: string;
  }>;
};

export async function GET(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;

  return Response.json({
    productId: id,
  });
}
```

In modern Next.js App Router versions, dynamic `params` are asynchronous and should be awaited.

# 🗁 Accessing Query Parameters

Query parameters are values passed through a URL.

Example:

```text
/api/products?category=electronics&limit=10
```

Use `request.nextUrl.searchParams` or the standard URL API to access them.

**Example:**

```tsx
// app/api/products/route.ts

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);

  const category = searchParams.get("category");
  const limit = searchParams.get("limit");

  return Response.json({
    category,
    limit,
  });
}
```

Response:

```json
{
  "category": "electronics",
  "limit": "10"
}
```

Query parameter values are strings.

Validate and convert them before using them in database queries or calculations.

# 🗁 Working with Request Headers

HTTP headers contain additional information about a request.

Examples include:

* Content type.
* Authorization credentials.
* User agent.
* Accepted response formats.
* Custom request identifiers.

Use `request.headers` to access incoming headers.

**Example:**

```tsx
export async function GET(request: Request) {
  const contentType = request.headers.get("content-type");
  const userAgent = request.headers.get("user-agent");

  return Response.json({
    contentType,
    userAgent,
  });
}
```

You can also create custom response headers.

```tsx
export async function GET() {
  return Response.json(
    {
      message: "Hello",
    },
    {
      headers: {
        "X-App-Version": "1.0.0",
      },
    }
  );
}
```

# 🗁 Working with Request Bodies

A Route Handler can receive different types of request bodies.

Common methods include:

| Method | Purpose |
| --- | --- |
| `request.json()` | Read JSON data |
| `request.text()` | Read text data |
| `request.formData()` | Read form data |
| `request.blob()` | Read binary data |
| `request.arrayBuffer()` | Read binary data as an ArrayBuffer |

**JSON example:**

```tsx
export async function POST(request: Request) {
  const body = await request.json();

  return Response.json({
    received: body,
  });
}
```

**FormData example:**

```tsx
export async function POST(request: Request) {
  const formData = await request.formData();

  const name = formData.get("name");
  const email = formData.get("email");

  return Response.json({
    name,
    email,
  });
}
```

Choose the method that matches the request's content type.

# 🗁 Using NextRequest and NextResponse

Next.js provides extended request and response APIs.

They are available from `next/server`.

**NextRequest**

`NextRequest` extends the standard Web Request API with additional Next.js functionality.

For example:

```tsx
import { NextRequest } from "next/server";

export async function GET(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  const searchParams = request.nextUrl.searchParams;

  return Response.json({
    pathname,
    search: searchParams.toString(),
  });
}
```

**NextResponse**

`NextResponse` extends the standard Web Response API with additional Next.js functionality.

Example:

```tsx
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({
    message: "Hello from Next.js",
  });
}
```

It also provides utilities for redirects, rewrites, and cookie handling.

Standard `Request` and `Response` are sufficient for many Route Handlers. Use the extended APIs when their additional features are useful.

# 🗁 Returning JSON Responses

Most REST-style endpoints return JSON.

You can use the standard `Response.json()` method.

Example:

```tsx
export async function GET() {
  return Response.json({
    success: true,
    data: [
      {
        id: 1,
        name: "Laptop",
      },
    ],
  });
}
```

You can specify status codes and headers:

```tsx
export async function POST() {
  return Response.json(
    {
      success: true,
      message: "Created successfully",
    },
    {
      status: 201,
      headers: {
        "Cache-Control": "no-store",
      },
    }
  );
}
```

Use consistent response structures across your API.

# 🗁 Returning Different Response Types

Route Handlers are not limited to JSON.

They can return text, HTML, files, and other response types.

**Plain text:**

```tsx
export async function GET() {
  return new Response("Hello World", {
    headers: {
      "Content-Type": "text/plain",
    },
  });
}
```

**HTML:**

```tsx
export async function GET() {
  return new Response(
    "<h1>Hello from Next.js</h1>",
    {
      headers: {
        "Content-Type": "text/html; charset=utf-8",
      },
    }
  );
}
```

For HTML generated from dynamic or user-provided data, use appropriate escaping and sanitization to avoid injection vulnerabilities.

# 🗁 Handling Errors in Route Handlers

A Route Handler should return appropriate HTTP errors when an operation fails.

Example:

```tsx
// app/api/users/[id]/route.ts

import { NextResponse } from "next/server";

type RouteContext = {
  params: Promise<{
    id: string;
  }>;
};

export async function GET(
  request: Request,
  { params }: RouteContext
) {
  const { id } = await params;

  if (!id) {
    return NextResponse.json(
      {
        success: false,
        message: "User ID is required.",
      },
      {
        status: 400,
      }
    );
  }

  // Retrieve the user.

  return NextResponse.json({
    success: true,
    userId: id,
  });
}
```

Common HTTP error responses:

| Status | Usage |
| --- | --- |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Access denied |
| 404 | Resource not found |
| 409 | Resource conflict |
| 422 | Validation failure |
| 429 | Rate limit exceeded |
| 500 | Unexpected server failure |
| 503 | Service unavailable |

Do not expose internal exceptions, database queries, or stack traces in public responses.

# 🗁 Integrating a Database

Route Handlers can communicate directly with a database through server-side database libraries.

For example, using Prisma:

```tsx
// app/api/users/route.ts

import { prisma } from "@/lib/prisma";

export async function GET() {
  const users = await prisma.user.findMany({
    select: {
      id: true,
      name: true,
      email: true,
    },
  });

  return Response.json({
    success: true,
    data: users,
  });
}
```

The database operation executes on the server.

Use a server-only database module and select only the fields that should be exposed through the API.

# 🗁 Validating Request Data

Never assume that incoming request data is valid.

A client can send malformed, unexpected, or malicious input.

Use schema validation before performing operations.

Example with Zod:

```tsx
// app/api/users/route.ts

import { z } from "zod";

const userSchema = z.object({
  name: z.string().trim().min(2),
  email: z.string().email(),
});

export async function POST(request: Request) {
  const body = await request.json();

  const result = userSchema.safeParse(body);

  if (!result.success) {
    return Response.json(
      {
        success: false,
        errors: result.error.flatten().fieldErrors,
      },
      {
        status: 422,
      }
    );
  }

  const userData = result.data;

  // Save validated userData.

  return Response.json(
    {
      success: true,
      data: userData,
    },
    {
      status: 201,
    }
  );
}
```

For production use, malformed JSON should also be handled appropriately because `request.json()` can throw an exception.

# 🗁 Implementing Authentication

Route Handlers are accessible through HTTP requests.

Protect private endpoints by checking authentication on the server.

Example:

```tsx
// app/api/profile/route.ts

import { NextResponse } from "next/server";
import { auth } from "@/lib/auth";

export async function GET() {
  const session = await auth();

  if (!session?.user?.id) {
    return NextResponse.json(
      {
        message: "Authentication required.",
      },
      {
        status: 401,
      }
    );
  }

  return NextResponse.json({
    user: {
      id: session.user.id,
    },
  });
}
```

The `auth()` function represents an application authentication helper.

The exact implementation depends on the authentication library being used.

# 🗁 Handling OPTIONS Requests and CORS

CORS stands for Cross-Origin Resource Sharing.

It controls whether browser-based JavaScript running on one origin can access resources from another origin.

An origin consists of:

* Scheme.
* Host.
* Port.

For example:

```text
http://localhost:3000
http://localhost:4000
```

These are different origins because their ports differ.

You can define an OPTIONS handler and return CORS headers.

Example:

```tsx
const allowedOrigin = "https://example.com";

export async function OPTIONS() {
  return new Response(null, {
    status: 204,
    headers: {
      "Access-Control-Allow-Origin": allowedOrigin,
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type, Authorization",
    },
  });
}
```

You must also include the appropriate CORS headers on actual responses.

CORS is a browser-enforced cross-origin access mechanism. It is not authentication or authorization.

Avoid allowing arbitrary origins when exposing private or credentialed endpoints.

# 🗁 Caching Route Handler Responses

Route Handler caching behavior depends on the HTTP method and configuration.

GET Route Handlers are not cached by default in current Next.js versions.

You can explicitly opt into static caching for an appropriate GET Route Handler.

Example:

```tsx
// app/api/products/route.ts

export const dynamic = "force-static";

export async function GET() {
  const products = [
    {
      id: 1,
      name: "Laptop",
    },
    {
      id: 2,
      name: "Keyboard",
    },
  ];

  return Response.json(products);
}
```

Use static caching when the response is suitable for reuse.

For user-specific or frequently changing data, choose an appropriate dynamic or uncached strategy.

Never accidentally cache private responses that could expose one user's information to another.

# 🗁 Handling Webhooks

Webhooks allow external services to send HTTP requests to your application when events occur.

Examples:

* Payment completed.
* Subscription created.
* Order updated.
* User registered.
* Deployment completed.

A Route Handler can receive webhook events.

Example:

```tsx
// app/api/webhooks/route.ts

export async function POST(request: Request) {
  const payload = await request.text();

  console.log("Webhook received:", payload);

  return Response.json({
    received: true,
  });
}
```

This is only a basic receiving example.

Production webhook implementations should:

* Verify the provider's signature.
* Validate the event payload.
* Reject unauthorized requests.
* Handle duplicate event delivery.
* Use idempotent processing.
* Avoid trusting unsigned event data.
* Return appropriate response statuses.

For signature verification, preserve the raw request body when required by the provider's SDK.

# 🗁 Handling File Uploads

Route Handlers can receive files through `FormData`.

Example:

```tsx
// app/api/upload/route.ts

export async function POST(request: Request) {
  const formData = await request.formData();

  const file = formData.get("file");

  if (!(file instanceof File) || file.size === 0) {
    return Response.json(
      {
        success: false,
        message: "A file is required.",
      },
      {
        status: 400,
      }
    );
  }

  if (file.size > 5 * 1024 * 1024) {
    return Response.json(
      {
        success: false,
        message: "File is too large.",
      },
      {
        status: 413,
      }
    );
  }

  // Validate content and store the file.

  return Response.json({
    success: true,
    message: "File received successfully.",
  });
}
```

A production upload endpoint should validate actual content, enforce limits, and store files in an appropriate storage service.

# 🗁 Building a REST API

A REST-style API organizes resources around endpoints and HTTP methods.

For example, a user API might use:

| Method | Endpoint | Operation |
| --- | --- | --- |
| GET | `/api/users` | List users |
| GET | `/api/users/:id` | Retrieve one user |
| POST | `/api/users` | Create a user |
| PUT | `/api/users/:id` | Replace a user |
| PATCH | `/api/users/:id` | Partially update a user |
| DELETE | `/api/users/:id` | Delete a user |

A possible project structure:

```text
app/
└── api/
    ├── users/
    │   ├── route.ts
    │   └── [id]/
    │       └── route.ts
    ├── products/
    │   ├── route.ts
    │   └── [id]/
    │       └── route.ts
    └── orders/
        ├── route.ts
        └── [id]/
            └── route.ts
```

Keep route handling focused on HTTP concerns.

Move complex business logic into reusable service modules.

# 🗁 Route Handlers vs Server Components

These features have different responsibilities.

| Feature | Route Handlers | Server Components |
| --- | --- | --- |
| Primary purpose | HTTP endpoints | UI rendering |
| Returns | HTTP responses | React elements |
| External clients | Yes | No direct HTTP endpoint |
| Database access | Yes | Yes |
| Request methods | HTTP methods | Not applicable |
| Typical use | APIs and integrations | Application pages |

Server Components can access databases directly.

They do not need to call their own Route Handlers just to retrieve server-side data.

For example, avoid making an unnecessary HTTP request from a Server Component to an API endpoint within the same application when a shared server-side service can be called directly.

# 🗁 Best Practices

* Use meaningful resource-oriented endpoint paths.
* Choose appropriate HTTP methods.
* Return correct status codes.
* Validate all incoming request data.
* Authenticate and authorize private endpoints.
* Use schema validation for complex requests.
* Keep database access on the server.
* Return only necessary data.
* Handle malformed request bodies.
* Implement CORS only when cross-origin browser access is required.
* Verify webhook signatures.
* Protect file uploads with validation and size limits.
* Avoid exposing internal errors.
* Use appropriate caching strategies.
* Keep business logic separate from HTTP handling.

# 🗁 Practical Exercises

**Exercise: Basic API**

* Create a `/api/hello` endpoint.
* Return a JSON response.
* Test it in the browser.

**Exercise: User API**

* Create a GET endpoint.
* Create a POST endpoint.
* Add dynamic user routes.
* Implement PUT, PATCH, and DELETE.

**Exercise: Query Parameters**

* Accept search parameters.
* Implement pagination.
* Add filtering.
* Validate query values.

**Exercise: Database Integration**

* Connect Prisma to a database.
* Retrieve users.
* Create users.
* Update users.
* Delete users.

**Exercise: Request Validation**

* Install Zod.
* Create request schemas.
* Validate incoming JSON.
* Return structured validation errors.

**Exercise: Authentication**

* Protect a profile endpoint.
* Return `401` for unauthenticated requests.
* Return `403` for unauthorized operations.

**Exercise: File Upload**

* Accept multipart form data.
* Validate file size.
* Validate file type and content.
* Store the file using an appropriate storage provider.

**Exercise: Webhooks**

* Create a webhook endpoint.
* Receive an external event.
* Verify its signature.
* Handle duplicate event delivery.

**Exercise: REST API Project**

Build a complete REST API for a product management application with:

* Product listing.
* Product details.
* Product creation.
* Product updates.
* Product deletion.
* Search and filtering.
* Pagination.
* Authentication.
* Authorization.
* Validation.
* Error handling.

# 🗁 Key Takeaways

* Route Handlers create HTTP endpoints inside the Next.js App Router.
* They use `route.ts` or `route.js`.
* Supported methods include GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS.
* They use standard Web Request and Response APIs.
* `NextRequest` and `NextResponse` provide additional Next.js functionality.
* Dynamic route parameters are accessed through asynchronous `params` in modern Next.js versions.
* Query parameters are accessible through `URL` or `request.nextUrl`.
* Route Handlers can communicate directly with databases.
* Request data should always be validated.
* Authentication and authorization must be enforced on the server.
* Route Handlers are suitable for REST APIs, webhooks, and external integrations.
* Server Components and Route Handlers serve different architectural purposes.
