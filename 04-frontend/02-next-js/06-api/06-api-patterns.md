# API Patterns in Next.js

API patterns are reusable architectural approaches for designing, organizing, and implementing application programming interfaces.

A well-designed API provides a consistent way for clients to communicate with backend services.

In Next.js, API functionality can be implemented using Route Handlers, Server Actions, Server Components, and external backend services.

Understanding API patterns helps you build applications that are maintainable, scalable, secure, and easier to test.

# 🗁 Understanding API Architecture

An API provides a communication interface between different parts of an application.

For example, a React frontend can communicate with a Next.js API to retrieve products.

```text
Frontend
   |
   | HTTP Request
   v
Next.js API
   |
   v
Business Logic
   |
   v
Database
   |
   v
Next.js API
   |
   | HTTP Response
   v
Frontend
```

Each layer has a different responsibility.

| Layer | Responsibility |
| --- | --- |
| Frontend | Displays data and handles user interactions |
| API | Receives requests and returns responses |
| Business Logic | Implements application rules |
| Data Access | Reads and writes database records |
| Database | Stores persistent application data |

Separating these responsibilities makes applications easier to maintain.

# 🗁 Understanding Route Handlers

Route Handlers are Next.js App Router endpoints that implement HTTP methods.

They are defined using a `route.ts` or `route.js` file inside the `app` directory.

Example structure:

```text
app/
└── api/
    └── products/
        ├── route.ts
        └── [id]/
            └── route.ts
```

The first file handles collection-level operations.

The second handles operations for an individual product.

Example:

```tsx
// app/api/products/route.ts

export async function GET() {
  return Response.json({
    products: [],
  });
}
```

A Route Handler can export functions for supported HTTP methods, including:

* `GET`
* `POST`
* `PUT`
* `PATCH`
* `DELETE`
* `HEAD`
* `OPTIONS`

# 🗁 Understanding REST API Patterns

REST (Representational State Transfer) is an architectural style commonly used for HTTP APIs.

A REST-oriented API exposes resources through URLs and uses HTTP methods to describe operations.

Example product endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/products` | Retrieve products |
| GET | `/api/products/123` | Retrieve one product |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/123` | Replace a product |
| PATCH | `/api/products/123` | Partially update a product |
| DELETE | `/api/products/123` | Delete a product |

REST encourages resource-oriented endpoint design.

For example:

```text
/api/users
/api/products
/api/orders
/api/categories
```

Prefer resource names over action-oriented endpoint names when designing conventional REST interfaces.

# 🗁 Building a Collection Endpoint

A collection endpoint handles operations on multiple resources.

Example:

```tsx
// app/api/products/route.ts

import { NextResponse } from "next/server";

export async function GET() {
  const products = await getProducts();

  return NextResponse.json({
    success: true,
    data: products,
  });
}
```

This endpoint retrieves the product collection.

The `getProducts()` function represents application-specific data-access logic.

# 🗁 Building a Resource Endpoint

A resource endpoint handles operations on a specific resource.

Example:

```tsx
// app/api/products/[id]/route.ts

import { NextResponse } from "next/server";

type Context = {
  params: Promise<{
    id: string;
  }>;
};

export async function GET(
  request: Request,
  { params }: Context
) {
  const { id } = await params;

  const product = await getProductById(id);

  if (!product) {
    return NextResponse.json(
      {
        success: false,
        message: "Product not found.",
      },
      {
        status: 404,
      }
    );
  }

  return NextResponse.json({
    success: true,
    data: product,
  });
}
```

In modern Next.js versions, dynamic Route Handler parameters are asynchronous.

Always await `params` before accessing its values.

# 🗁 Understanding API Request Validation

Never assume that incoming request data is valid.

Clients can send:

* Missing properties.
* Incorrect data types.
* Invalid identifiers.
* Unexpected values.
* Malformed JSON.
* Excessively large payloads.

Validate request data before passing it to business logic or database operations.

Example using manual validation:

```tsx
// app/api/products/route.ts

import { NextResponse } from "next/server";

export async function POST(request: Request) {
  let body: unknown;

  try {
    body = await request.json();
  } catch {
    return NextResponse.json(
      {
        success: false,
        message: "Invalid JSON body.",
      },
      {
        status: 400,
      }
    );
  }

  if (
    typeof body !== "object" ||
    body === null ||
    !("name" in body) ||
    typeof body.name !== "string" ||
    body.name.trim().length === 0
  ) {
    return NextResponse.json(
      {
        success: false,
        message: "A valid product name is required.",
      },
      {
        status: 400,
      }
    );
  }

  return NextResponse.json(
    {
      success: true,
      message: "Product data validated.",
    },
    {
      status: 201,
    }
  );
}
```

For larger applications, schema validation libraries such as Zod can make validation more consistent.

# 🗁 Using Schema Validation

Schema validation defines the expected structure and constraints of incoming data.

Example using Zod:

```tsx
// app/api/products/route.ts

import { NextResponse } from "next/server";
import { z } from "zod";

const productSchema = z.object({
  name: z.string().min(1).max(100),
  price: z.number().positive(),
  description: z.string().max(1000).optional(),
});

export async function POST(request: Request) {
  let body: unknown;

  try {
    body = await request.json();
  } catch {
    return NextResponse.json(
      {
        message: "Invalid JSON.",
      },
      {
        status: 400,
      }
    );
  }

  const result = productSchema.safeParse(body);

  if (!result.success) {
    return NextResponse.json(
      {
        message: "Validation failed.",
        errors: result.error.flatten(),
      },
      {
        status: 422,
      }
    );
  }

  const product = await createProduct(result.data);

  return NextResponse.json(
    {
      data: product,
    },
    {
      status: 201,
    }
  );
}
```

`safeParse()` returns a structured result instead of throwing a validation exception.

This makes it convenient to handle invalid requests.

# 🗁 Understanding Standard API Responses

A consistent response structure makes frontend integration easier.

One common response format is:

```json
{
  "success": true,
  "data": {
    "id": "123",
    "name": "Keyboard"
  },
  "message": "Product retrieved successfully."
}
```

An error response might look like:

```json
{
  "success": false,
  "message": "Product not found.",
  "code": "PRODUCT_NOT_FOUND"
}
```

You do not need to include every field in every response.

Choose a response contract that suits the application and apply it consistently.

# 🗁 Understanding HTTP Status Codes

Use appropriate HTTP status codes to communicate the result of an API operation.

| Status | Meaning | Common Use |
| --- | --- | --- |
| `200` | OK | Successful request |
| `201` | Created | Resource created |
| `202` | Accepted | Request accepted for asynchronous processing |
| `204` | No Content | Successful operation without a response body |
| `400` | Bad Request | Invalid request |
| `401` | Unauthorized | Authentication required or invalid |
| `403` | Forbidden | Insufficient permission |
| `404` | Not Found | Resource does not exist |
| `409` | Conflict | Resource state conflict |
| `415` | Unsupported Media Type | Unsupported request format |
| `422` | Unprocessable Content | Request data failed validation |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected server failure |
| `503` | Service Unavailable | Service temporarily unavailable |

A successful API response should not always return `200`.

For example, use `201` when creating a resource and `204` when a successful operation intentionally returns no body.

# 🗁 Understanding API Error Handling

An API should handle expected failures explicitly.

Common error categories include:

* Validation errors.
* Authentication errors.
* Authorization errors.
* Resource-not-found errors.
* Database errors.
* External service errors.
* Unexpected application errors.

Example:

```tsx
// app/api/products/[id]/route.ts

import { NextResponse } from "next/server";

type Context = {
  params: Promise<{
    id: string;
  }>;
};

export async function GET(
  request: Request,
  { params }: Context
) {
  try {
    const { id } = await params;

    const product = await getProductById(id);

    if (!product) {
      return NextResponse.json(
        {
          success: false,
          message: "Product not found.",
        },
        {
          status: 404,
        }
      );
    }

    return NextResponse.json({
      success: true,
      data: product,
    });
  } catch (error) {
    console.error("Product API error:", error);

    return NextResponse.json(
      {
        success: false,
        message: "An unexpected error occurred.",
      },
      {
        status: 500,
      }
    );
  }
}
```

Avoid returning internal exception messages, database details, stack traces, or secrets to clients.

Log useful diagnostic information on the server instead.

# 🗁 Understanding Separation of Concerns

A Route Handler should not contain every part of the application's business logic.

A better approach separates:

* HTTP request handling.
* Input validation.
* Authentication and authorization.
* Business rules.
* Database operations.
* Response formatting.

For example:

```text
app/
└── api/
    └── products/
        └── route.ts

src/
├── services/
│   └── product.service.ts
├── repositories/
│   └── product.repository.ts
├── schemas/
│   └── product.schema.ts
└── lib/
    └── database.ts
```

Each layer has a specific responsibility.

# 🗁 Understanding Service Layer Pattern

The service layer contains application business logic.

It should not depend unnecessarily on HTTP-specific objects such as `Request` or `NextResponse`.

Example:

```tsx
// src/services/product.service.ts

import { productRepository } from "@/repositories/product.repository";

export async function createProduct(input: {
  name: string;
  price: number;
}) {
  if (input.price <= 0) {
    throw new Error("Product price must be positive.");
  }

  return productRepository.create(input);
}

export async function getProducts() {
  return productRepository.findAll();
}
```

The service layer can be reused by multiple entry points.

For example:

* Route Handlers.
* Server Actions.
* Background jobs.
* Internal application workflows.

This reduces duplicated business logic.

# 🗁 Understanding Repository Pattern

The repository pattern separates data-access logic from business logic.

Example:

```tsx
// src/repositories/product.repository.ts

import { db } from "@/lib/database";

export const productRepository = {
  findAll() {
    return db.product.findMany();
  },

  findById(id: string) {
    return db.product.findUnique({
      where: {
        id,
      },
    });
  },

  create(data: {
    name: string;
    price: number;
  }) {
    return db.product.create({
      data,
    });
  },
};
```

The example assumes a database client with a Prisma-like API.

The repository provides an abstraction over database operations.

Benefits include:

* Centralized data access.
* Easier testing.
* Reduced duplication.
* Better separation of responsibilities.
* More manageable database changes.

A repository abstraction is useful when it improves the architecture; it should not be introduced merely to wrap every database call unnecessarily.

# 🗁 Combining Route Handlers, Services, and Repositories

The layers work together as follows:

```text
HTTP Request
     |
     v
Route Handler
     |
     v
Schema Validation
     |
     v
Service Layer
     |
     v
Repository Layer
     |
     v
Database
     |
     v
Repository Layer
     |
     v
Service Layer
     |
     v
Route Handler
     |
     v
HTTP Response
```

Example Route Handler:

```tsx
// app/api/products/route.ts

import { NextResponse } from "next/server";
import { z } from "zod";

import { createProduct } from "@/services/product.service";

const schema = z.object({
  name: z.string().min(1),
  price: z.number().positive(),
});

export async function POST(request: Request) {
  let body: unknown;

  try {
    body = await request.json();
  } catch {
    return NextResponse.json(
      {
        message: "Invalid JSON.",
      },
      {
        status: 400,
      }
    );
  }

  const result = schema.safeParse(body);

  if (!result.success) {
    return NextResponse.json(
      {
        message: "Invalid product data.",
        errors: result.error.flatten(),
      },
      {
        status: 422,
      }
    );
  }

  try {
    const product = await createProduct(result.data);

    return NextResponse.json(
      {
        success: true,
        data: product,
      },
      {
        status: 201,
      }
    );
  } catch (error) {
    console.error("Create product failed:", error);

    return NextResponse.json(
      {
        message: "Unable to create product.",
      },
      {
        status: 500,
      }
    );
  }
}
```

This approach keeps the HTTP layer focused on HTTP concerns.

# 🗁 Understanding Authentication Patterns

Authentication determines who is making a request.

Common authentication approaches include:

* Session-based authentication.
* JWT-based authentication.
* OAuth 2.0 and OpenID Connect.
* API keys for service-to-service access.

A typical session-based API workflow:

```text
Client
  |
  | Login Credentials
  v
Authentication Endpoint
  |
  | Validate Credentials
  v
Session Service
  |
  | Create Session
  v
HTTP-Only Cookie
  |
  v
Browser
  |
  | Authenticated Request
  v
Protected API
  |
  | Validate Session
  v
Protected Resource
```

Authentication should be centralized into reusable server-side functions where appropriate.

Example:

```tsx
// src/lib/auth.ts

import { cookies } from "next/headers";

export async function getCurrentUser() {
  const cookieStore = await cookies();

  const sessionCookie = cookieStore.get("session");

  if (!sessionCookie) {
    return null;
  }

  const session = await validateSession(
    sessionCookie.value
  );

  if (!session) {
    return null;
  }

  return session.user;
}
```

A Route Handler can reuse this function:

```tsx
// app/api/profile/route.ts

import { NextResponse } from "next/server";
import { getCurrentUser } from "@/lib/auth";

export async function GET() {
  const user = await getCurrentUser();

  if (!user) {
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
    data: user,
  });
}
```

The session validation logic should use the application's trusted session store.

# 🗁 Understanding Authorization Patterns

Authorization determines what an authenticated user is allowed to do.

For example:

* A customer can view their own orders.
* An administrator can manage all orders.
* A manager can view reports.
* A support agent can access permitted customer information.

Authentication and authorization are different responsibilities.

Example:

```tsx
export async function GET() {
  const user = await getCurrentUser();

  if (!user) {
    return Response.json(
      {
        message: "Authentication required.",
      },
      {
        status: 401,
      }
    );
  }

  if (user.role !== "admin") {
    return Response.json(
      {
        message: "Insufficient permissions.",
      },
      {
        status: 403,
      }
    );
  }

  const users = await getAllUsers();

  return Response.json({
    data: users,
  });
}
```

A production application should also enforce resource-level permissions.

For example, a user should not be able to retrieve another user's private order simply by changing an ID in the URL.

# 🗁 Understanding Pagination Patterns

Pagination divides large collections into smaller responses.

It improves performance and reduces unnecessary data transfer.

Two common approaches are:

* Offset pagination.
* Cursor pagination.

**Offset pagination**

Example:

```http
GET /api/products?page=2&limit=20
```

The server calculates the offset:

```tsx
const page = 2;
const limit = 20;

const skip = (page - 1) * limit;
```

Example Route Handler:

```tsx
// app/api/products/route.ts

export async function GET(request: Request) {
  const url = new URL(request.url);

  const page = Math.max(
    1,
    Number(url.searchParams.get("page")) || 1
  );

  const limit = Math.min(
    100,
    Math.max(
      1,
      Number(url.searchParams.get("limit")) || 20
    )
  );

  const products = await db.product.findMany({
    skip: (page - 1) * limit,
    take: limit,
  });

  return Response.json({
    data: products,
    pagination: {
      page,
      limit,
    },
  });
}
```

**Cursor pagination**

Cursor pagination retrieves records relative to a known record position.

Example:

```http
GET /api/products?cursor=product_123&limit=20
```

Cursor pagination is often more suitable for large or frequently changing datasets.

The cursor should be based on a stable, indexed ordering.

# 🗁 Understanding Filtering and Sorting

APIs often allow clients to filter and sort resources.

Example request:

```http
GET /api/products?category=electronics&sort=price&order=asc
```

Example:

```tsx
// app/api/products/route.ts

export async function GET(request: Request) {
  const url = new URL(request.url);

  const category = url.searchParams.get("category");

  const sort = url.searchParams.get("sort") ?? "createdAt";

  const order = url.searchParams.get("order") === "asc"
    ? "asc"
    : "desc";

  const allowedSortFields = [
    "createdAt",
    "price",
    "name",
  ];

  if (!allowedSortFields.includes(sort)) {
    return Response.json(
      {
        message: "Invalid sorting field.",
      },
      {
        status: 400,
      }
    );
  }

  const products = await db.product.findMany({
    where: category
      ? {
          category,
        }
      : undefined,
    orderBy: {
      [sort]: order,
    },
  });

  return Response.json({
    data: products,
  });
}
```

Always validate sorting fields and filter values.

Never directly insert arbitrary client-controlled strings into raw SQL queries.

# 🗁 Understanding Rate Limiting

Rate limiting controls how frequently a client can access an API.

It helps protect against:

* Excessive requests.
* Automated abuse.
* Brute-force attempts.
* Resource exhaustion.
* Unintended traffic spikes.

A common strategy is to allow a defined number of requests within a time window.

Example policy:

```text
100 requests per minute per user
```

A typical API response when the limit is exceeded:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

Rate limiting should use a reliable shared store in distributed deployments.

An in-memory counter inside a Route Handler is generally insufficient for production because different server instances may not share memory.

# 🗁 Understanding Idempotency

An operation is idempotent when repeating the same request has the same intended effect as performing it once.

Examples:

| HTTP Method | Typical Idempotency |
| --- | --- |
| GET | Yes |
| HEAD | Yes |
| PUT | Yes |
| DELETE | Yes |
| POST | Not guaranteed |
| PATCH | Depends on the operation |

For example, deleting an already deleted resource should not produce an additional state change.

Idempotency is especially important for payment processing, order creation, and external service integrations.

An idempotency key can help prevent duplicate processing.

Example:

```http
POST /api/payments
Idempotency-Key: 8f3a9d7c-unique-request-id
```

The server stores the key and its associated operation result.

If the same key is submitted again, the server can return the existing result instead of processing the operation again.

# 🗁 Understanding API Versioning

API versioning allows an application to evolve its API without immediately breaking existing clients.

A common approach is URL-based versioning.

Example:

```text
/api/v1/products
/api/v2/products
```

Another approach uses request headers:

```http
Accept: application/vnd.example.v2+json
```

URL-based versioning is straightforward and easy to understand.

Use versioning when changes introduce incompatible API contracts.

Not every small change requires a new API version.

# 🗁 Understanding CORS Patterns

Cross-Origin Resource Sharing (CORS) controls whether browser-based JavaScript can access responses from another origin.

For example:

```text
Frontend: https://app.example.com
API:      https://api.example.com
```

These are different origins.

The API must return appropriate CORS headers when the frontend needs cross-origin access.

Example Route Handler:

```tsx
// app/api/products/route.ts

const allowedOrigin = "https://app.example.com";

export async function GET(request: Request) {
  const origin = request.headers.get("origin");

  const headers = new Headers();

  if (origin === allowedOrigin) {
    headers.set(
      "Access-Control-Allow-Origin",
      allowedOrigin
    );

    headers.set(
      "Vary",
      "Origin"
    );
  }

  return Response.json(
    {
      data: [],
    },
    {
      headers,
    }
  );
}
```

For preflight requests, implement an appropriate `OPTIONS` response.

CORS should be configured according to the application's trusted frontend origins and credential requirements.

It is not an authentication or authorization mechanism.

# 🗁 Understanding Webhook Patterns

Webhooks allow external services to notify your application when an event occurs.

For example:

* Payment completed.
* Subscription renewed.
* Repository updated.
* Order shipped.
* User account changed.

A webhook usually sends an HTTP POST request to a registered endpoint.

Example:

```http
POST /api/webhooks/payment
Content-Type: application/json
X-Webhook-Signature: signature-value
```

A secure webhook endpoint should:

* Read the raw request body when required by the provider's signature scheme.
* Verify the signature using the provider's documented algorithm.
* Reject invalid signatures.
* Prevent replay attacks where supported.
* Handle duplicate events idempotently.
* Return an appropriate HTTP response.

Example structural implementation:

```tsx
// app/api/webhooks/payment/route.ts

import { NextResponse } from "next/server";

export async function POST(request: Request) {
  const signature = request.headers.get(
    "x-webhook-signature"
  );

  if (!signature) {
    return NextResponse.json(
      {
        message: "Missing signature.",
      },
      {
        status: 401,
      }
    );
  }

  const rawBody = await request.text();

  const isValid = await verifyWebhookSignature(
    rawBody,
    signature
  );

  if (!isValid) {
    return NextResponse.json(
      {
        message: "Invalid signature.",
      },
      {
        status: 401,
      }
    );
  }

  const event = JSON.parse(rawBody);

  await processWebhookEvent(event);

  return NextResponse.json({
    received: true,
  });
}
```

`verifyWebhookSignature()` must implement the provider's actual signature specification. Never replace signature verification with a simple comparison against an untrusted request value.

# 🗁 Understanding Server Actions vs Route Handlers

Next.js provides two major ways to perform server-side application operations.

**Route Handlers**

Route Handlers expose HTTP endpoints.

They are useful for:

* Public APIs.
* Mobile application backends.
* External integrations.
* Webhooks.
* HTTP-based communication.
* Third-party clients.

**Server Actions**

Server Actions provide a server-side mechanism for mutations initiated by the application.

They are useful for:

* Form submissions.
* Creating records.
* Updating user preferences.
* Deleting resources.
* Application-specific mutations.

Comparison:

| Feature | Route Handlers | Server Actions |
| --- | --- | --- |
| HTTP endpoint | Yes | Framework-managed action transport |
| HTTP methods | Explicitly defined | Action invocation |
| External clients | Suitable | Not designed as a general public API |
| Form integration | Manual or native | Direct form integration |
| Response control | Full HTTP response control | Framework-managed action result |
| Typical use | API contracts | Application mutations |

Both require authentication, authorization, input validation, and protection against malicious requests.

# 🗁 Understanding API Composition

API composition combines multiple operations to produce one useful response.

For example, a dashboard may need:

* User information.
* Recent orders.
* Notifications.
* Statistics.

Instead of requiring the frontend to coordinate many requests, the application can provide a dashboard endpoint.

Example:

```tsx
// app/api/dashboard/route.ts

export async function GET() {
  const user = await getCurrentUser();

  if (!user) {
    return Response.json(
      {
        message: "Authentication required.",
      },
      {
        status: 401,
      }
    );
  }

  const [orders, notifications, statistics] =
    await Promise.all([
      getRecentOrders(user.id),
      getNotifications(user.id),
      getDashboardStatistics(user.id),
    ]);

  return Response.json({
    data: {
      user,
      orders,
      notifications,
      statistics,
    },
  });
}
```

`Promise.all()` allows independent operations to run concurrently.

If one operation depends on another, execute them in the required order instead.

# 🗁 Understanding API Security

Every API endpoint should be designed with security in mind.

Important practices:

* Authenticate protected requests.
* Authorize every sensitive operation.
* Validate all incoming data.
* Use parameterized database queries.
* Apply appropriate rate limits.
* Protect cookie-based authentication against CSRF.
* Configure CORS carefully.
* Verify webhook signatures.
* Avoid exposing internal error details.
* Keep credentials in server-side environment variables.
* Avoid trusting client-supplied user IDs or roles.
* Limit response data to what the client needs.
* Use HTTPS in production.

A hidden API URL is not a security mechanism.

Every endpoint must enforce its own security requirements.

# 🗁 Understanding API Testing

API testing verifies that endpoints behave correctly under different conditions.

Important testing categories:

| Test Type | Purpose |
| --- | --- |
| Unit testing | Tests individual business functions |
| Integration testing | Tests interactions between application layers |
| API testing | Tests HTTP endpoint behavior |
| End-to-end testing | Tests complete user workflows |
| Security testing | Tests authentication, authorization, and input handling |

Example API test cases for a product endpoint:

```text
GET /api/products

- Returns 200 for a successful request.
- Returns a valid JSON response.
- Returns an empty collection when no products exist.

POST /api/products

- Returns 201 for valid product data.
- Returns 400 for malformed JSON.
- Returns 422 for invalid product data.
- Rejects unauthenticated requests.
- Rejects unauthorized users.
```

Testing both successful and unsuccessful scenarios is essential.

# 🗁 Recommended API Project Structure

A scalable Next.js API architecture might look like this:

```text
src/
├── app/
│   └── api/
│       ├── products/
│       │   ├── route.ts
│       │   └── [id]/
│       │       └── route.ts
│       ├── users/
│       │   └── route.ts
│       └── webhooks/
│           └── payment/
│               └── route.ts
│
├── services/
│   ├── product.service.ts
│   ├── user.service.ts
│   └── payment.service.ts
│
├── repositories/
│   ├── product.repository.ts
│   ├── user.repository.ts
│   └── payment.repository.ts
│
├── schemas/
│   ├── product.schema.ts
│   └── user.schema.ts
│
├── lib/
│   ├── auth.ts
│   ├── database.ts
│   └── validation.ts
│
└── types/
    └── api.ts
```

This is an architectural example, not a mandatory Next.js folder convention.

For smaller projects, a simpler structure may be more appropriate.

Organize code according to actual complexity rather than creating unnecessary abstraction layers.

# 🗁 Practical Exercises

**Exercise: Build a REST API**

* Create a products collection endpoint.
* Implement GET and POST.
* Create a dynamic product endpoint.
* Implement GET, PATCH, and DELETE.
* Return appropriate HTTP status codes.

**Exercise: Add Request Validation**

* Install Zod.
* Create product schemas.
* Validate incoming request bodies.
* Return structured validation errors.

**Exercise: Implement Service and Repository Layers**

* Create a product service.
* Create a product repository.
* Move database operations into the repository.
* Keep Route Handlers focused on HTTP behavior.

**Exercise: Implement Authentication**

* Create a login endpoint.
* Create a secure session.
* Store the session in an HTTP-only cookie.
* Protect a profile endpoint.

**Exercise: Implement Authorization**

* Add user roles.
* Protect administrator endpoints.
* Enforce ownership checks for individual resources.
* Test unauthorized access.

**Exercise: Implement Pagination**

* Add page and limit query parameters.
* Implement offset pagination.
* Add cursor pagination.
* Validate pagination parameters.

**Exercise: Implement Rate Limiting**

* Configure a rate-limiting strategy.
* Apply it to login and public API endpoints.
* Return `429 Too Many Requests` when appropriate.

**Exercise: Build a Webhook Endpoint**

* Create a webhook Route Handler.
* Read the raw request body.
* Verify a test signature.
* Handle duplicate event delivery.
* Test invalid signatures.

**Exercise: Build a Dashboard API**

* Retrieve user information.
* Retrieve recent orders.
* Retrieve notifications.
* Combine the results into one response.
* Handle failures appropriately.

# 🗁 Key Takeaways

* Route Handlers provide HTTP API endpoints in Next.js.
* REST APIs organize endpoints around resources and HTTP methods.
* Request validation protects application logic from invalid input.
* Consistent response structures simplify frontend integration.
* Appropriate HTTP status codes communicate operation results.
* Service layers contain reusable business logic.
* Repository layers organize data-access operations.
* Authentication identifies users; authorization controls their permissions.
* Pagination, filtering, and sorting make collection APIs scalable.
* Rate limiting helps protect endpoints from excessive traffic.
* Idempotency helps prevent duplicate processing.
* Webhooks require signature verification and duplicate-event handling.
* Server Actions are useful for application mutations.
* Route Handlers are suitable for HTTP APIs and external integrations.
* Every API endpoint must enforce its own security requirements.
