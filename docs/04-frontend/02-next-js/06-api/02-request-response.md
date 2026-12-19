# Request and Response in Next.js

HTTP Request and Response handling is a fundamental part of building APIs and web applications.

When a client communicates with a server, it sends an HTTP request. The server processes that request and returns an HTTP response.

In Next.js, Route Handlers use the standard Web Request and Response APIs to handle this communication.

Understanding these APIs is essential for building:

* REST APIs.
* Authentication endpoints.
* Form submission endpoints.
* File upload services.
* Search and filtering APIs.
* Webhook integrations.
* Database-backed applications.

# 🗁 Understanding the HTTP Request-Response Cycle

HTTP follows a request-response communication model.

```mermaid
flowchart TD
    A["Client (Browser / Application)"]
    B["HTTP Request"]
    C["Web Server"]
    D["Request Processing"]
    E["Application / Backend Logic"]
    F["Database (Optional)"]
    G["HTTP Response"]
    H["Client Receives Response"]
    I["Browser Renders Content"]

    A --> B
    B --> C
    C --> D
    D --> E
    E <--> F
    E --> G
    G --> H
    H --> I
```

The basic process:

* A client sends an HTTP request.
* The server receives the request.
* The server processes the requested operation.
* The server generates an HTTP response.
* The client receives and processes the response.

Example:

```http
GET /api/users HTTP/1.1
Host: localhost:3000
Accept: application/json
```

Server response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Users retrieved successfully"
}
```

A request and response contain several important components.

| Request | Response |
| --- | --- |
| HTTP method | HTTP status code |
| URL | Response headers |
| Headers | Response body |
| Body | Body |
| Query parameters | Cookies and metadata |

# 🗁 Understanding the Request Object

The `Request` interface represents an incoming HTTP request.

In a Next.js Route Handler, the request object provides access to:

* URL.
* HTTP method.
* Request headers.
* Request body.
* Query parameters.
* Request metadata.

Example:

```tsx
// app/api/request/route.ts

export async function GET(request: Request) {
  return Response.json({
    url: request.url,
    method: request.method,
  });
}
```

Request:

```http
GET /api/request
```

Example response:

```json
{
  "url": "http://localhost:3000/api/request",
  "method": "GET"
}
```

# 🗁 Understanding Request Properties

The Request interface provides several useful properties.

| Property | Description |
| --- | --- |
| `request.url` | Complete request URL |
| `request.method` | HTTP method |
| `request.headers` | Request headers |
| `request.body` | Request body stream |
| `request.bodyUsed` | Whether the body has been consumed |
| `request.signal` | AbortSignal associated with the request |
| `request.credentials` | Credentials mode |
| `request.cache` | Request cache mode |
| `request.redirect` | Redirect handling mode |

Example:

```tsx
export async function GET(request: Request) {
  return Response.json({
    url: request.url,
    method: request.method,
    contentType: request.headers.get("content-type"),
    bodyUsed: request.bodyUsed,
  });
}
```

Some properties are more relevant to outgoing requests or browser Fetch operations than to typical incoming Route Handler processing.

# 🗁 Accessing the Request URL

The `request.url` property returns the complete URL associated with the request.

Example:

```tsx
export async function GET(request: Request) {
  const url = new URL(request.url);

  return Response.json({
    origin: url.origin,
    pathname: url.pathname,
    search: url.search,
    host: url.host,
  });
}
```

For a request such as:

```text
http://localhost:3000/api/products?category=electronics
```

The URL contains:

| Property | Value |
| --- | --- |
| `origin` | `http://localhost:3000` |
| `pathname` | `/api/products` |
| `search` | `?category=electronics` |
| `host` | `localhost:3000` |

This is useful when building dynamic API behavior.

# 🗁 Accessing Query Parameters

Query parameters are values passed through the URL.

Example:

```text
/api/products?category=electronics&limit=10
```

Use the standard `URL` API:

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

The `get()` method retrieves the first value associated with a parameter.

Other useful methods:

| Method | Description |
| --- | --- |
| `get()` | Get the first value |
| `getAll()` | Get all values |
| `has()` | Check whether a parameter exists |
| `set()` | Set a parameter |
| `append()` | Add another value |
| `delete()` | Remove a parameter |
| `entries()` | Iterate over key-value pairs |

Example with multiple values:

```text
/api/products?tag=popular&tag=featured
```

```tsx
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);

  const tags = searchParams.getAll("tag");

  return Response.json({
    tags,
  });
}
```

Response:

```json
{
  "tags": ["popular", "featured"]
}
```

# 🗁 Validating Query Parameters

Query parameters are strings and should be validated before being used.

For example, a pagination endpoint may accept a page number and page size.

```tsx
// app/api/products/route.ts

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);

  const page = Number(searchParams.get("page") ?? "1");
  const limit = Number(searchParams.get("limit") ?? "10");

  if (
    !Number.isInteger(page) ||
    !Number.isInteger(limit) ||
    page < 1 ||
    limit < 1 ||
    limit > 100
  ) {
    return Response.json(
      {
        success: false,
        message: "Invalid pagination parameters.",
      },
      {
        status: 400,
      }
    );
  }

  return Response.json({
    page,
    limit,
  });
}
```

Validation prevents malformed values from reaching database queries or business logic.

# 🗁 Accessing Request Headers

HTTP headers provide additional information about a request.

Examples:

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer token
User-Agent: Mozilla/5.0
```

Use `request.headers.get()` to retrieve a header.

```tsx
export async function GET(request: Request) {
  const contentType = request.headers.get("content-type");
  const authorization = request.headers.get("authorization");

  return Response.json({
    contentType,
    authorizationProvided: Boolean(authorization),
  });
}
```

Avoid returning authentication tokens or other sensitive header values in API responses.

# 🗁 Understanding Content-Type

The `Content-Type` header describes the media type of the request or response body.

Common content types:

| Content-Type | Purpose |
| --- | --- |
| `application/json` | JSON data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Form submissions containing files |
| `text/plain` | Plain text |
| `text/html` | HTML documents |
| `application/xml` | XML data |
| `application/octet-stream` | Binary data |

Example JSON request:

```http
POST /api/users
Content-Type: application/json
```

Body:

```json
{
  "name": "John",
  "email": "john@example.com"
}
```

The server can parse it using:

```tsx
const body = await request.json();
```

# 🗁 Reading a JSON Request Body

Use `request.json()` when the request body contains JSON.

Example:

```tsx
// app/api/users/route.ts

export async function POST(request: Request) {
  const body = await request.json();

  return Response.json({
    received: true,
    data: body,
  });
}
```

Example request:

```javascript
const response = await fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    name: "John",
    email: "john@example.com",
  }),
});

const result = await response.json();

console.log(result);
```

**Important:** Request bodies are streams and can generally be consumed only once.

For example, do not call `request.json()` and then attempt to call `request.text()` on the same already-consumed body.

If the raw body is required for signature verification, read it as text or bytes first and parse or verify that representation as needed.

# 🗁 Reading FormData

Use `request.formData()` when the request contains form data.

Example:

```tsx
// app/api/users/route.ts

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

Client-side request:

```javascript
const formData = new FormData();

formData.append("name", "John");
formData.append("email", "john@example.com");

const response = await fetch("/api/users", {
  method: "POST",
  body: formData,
});

const result = await response.json();
```

When sending `FormData` with `fetch()`, do not manually set the `Content-Type` header. The browser must generate the multipart boundary.

# 🗁 Reading Text and Binary Request Bodies

The Request API supports different body-reading methods.

**Read plain text:**

```tsx
export async function POST(request: Request) {
  const text = await request.text();

  return Response.json({
    received: text,
  });
}
```

**Read a Blob:**

```tsx
export async function POST(request: Request) {
  const blob = await request.blob();

  return Response.json({
    size: blob.size,
    type: blob.type,
  });
}
```

**Read an ArrayBuffer:**

```tsx
export async function POST(request: Request) {
  const buffer = await request.arrayBuffer();

  return Response.json({
    size: buffer.byteLength,
  });
}
```

These methods are useful for text processing, file uploads, and binary integrations.

# 🗁 Understanding the Response Object

The `Response` interface represents an HTTP response.

It allows you to define:

* Response body.
* HTTP status code.
* Status message.
* Response headers.
* Redirect behavior.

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

# 🗁 Creating JSON Responses

The simplest way to return JSON is with `Response.json()`.

```tsx
export async function GET() {
  return Response.json({
    success: true,
    message: "Data retrieved successfully.",
  });
}
```

You can also provide a status code and headers.

```tsx
export async function POST() {
  return Response.json(
    {
      success: true,
      message: "Resource created.",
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

This method automatically sets the JSON content type.

# 🗁 Understanding Response Properties

The Response interface provides several useful properties.

| Property | Description |
| --- | --- |
| `response.status` | HTTP status code |
| `response.statusText` | Status message |
| `response.ok` | Whether status is in the 200–299 range |
| `response.headers` | Response headers |
| `response.body` | Response body stream |
| `response.bodyUsed` | Whether the body has been consumed |
| `response.redirected` | Whether the response followed a redirect |
| `response.type` | Response type |

Example:

```tsx
export async function GET() {
  const response = Response.json(
    {
      message: "Success",
    },
    {
      status: 200,
    }
  );

  return Response.json({
    status: response.status,
    ok: response.ok,
    contentType: response.headers.get("content-type"),
  });
}
```

In a Route Handler, these properties can also be useful when constructing or transforming responses.

# 🗁 Understanding HTTP Status Codes

HTTP status codes communicate the outcome of a request.

They are divided into five categories.

| Category | Range | Meaning |
| --- | --- | --- |
| Informational | 100–199 | Request processing information |
| Successful | 200–299 | Request succeeded |
| Redirection | 300–399 | Further action or redirection |
| Client Error | 400–499 | Request or client-side problem |
| Server Error | 500–599 | Server-side failure |

Common status codes:

| Status | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 413 | Content Too Large |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Choose status codes according to the actual outcome of the operation.

# 🗁 Setting Response Headers

Response headers provide metadata about the returned response.

Example:

```tsx
export async function GET() {
  return new Response("Hello", {
    headers: {
      "Content-Type": "text/plain",
      "Cache-Control": "no-store",
      "X-App-Version": "1.0.0",
    },
  });
}
```

Headers can communicate:

* Content type.
* Cache policy.
* Security policies.
* Cookies.
* CORS permissions.
* Custom application metadata.

For security-sensitive headers, define consistent policies across the application.

# 🗁 Using NextResponse

Next.js provides `NextResponse` as an extended response utility.

Import it from `next/server`.

```tsx
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({
    message: "Hello from Next.js",
  });
}
```

It also provides additional functionality.

**Redirect:**

```tsx
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.redirect(
    new URL("/dashboard", "https://example.com")
  );
}
```

**Rewrite:**

```tsx
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.rewrite(
    new URL("/internal", "https://example.com")
  );
}
```

**Set a cookie:**

```tsx
import { NextResponse } from "next/server";

export async function GET() {
  const response = NextResponse.json({
    success: true,
  });

  response.cookies.set("theme", "dark");

  return response;
}
```

Use `NextResponse` when its additional features are useful. Standard `Response` is sufficient for many endpoints.

# 🗁 Handling Empty Responses

Some HTTP operations do not need to return a response body.

For example, a successful DELETE operation may return `204 No Content`.

```tsx
export async function DELETE() {
  // Delete resource.

  return new Response(null, {
    status: 204,
  });
}
```

A `204` response must not contain a response body.

The client should use the status code rather than trying to parse JSON from an empty response.

# 🗁 Handling Errors in Request Processing

Incoming requests can contain malformed JSON, invalid parameters, or unexpected data.

Handle these conditions explicitly.

Example:

```tsx
// app/api/users/route.ts

import { z } from "zod";

const userSchema = z.object({
  name: z.string().trim().min(2),
  email: z.string().email(),
});

export async function POST(request: Request) {
  let body: unknown;

  try {
    body = await request.json();
  } catch {
    return Response.json(
      {
        success: false,
        message: "Invalid JSON request body.",
      },
      {
        status: 400,
      }
    );
  }

  const result = userSchema.safeParse(body);

  if (!result.success) {
    return Response.json(
      {
        success: false,
        message: "Validation failed.",
        errors: result.error.flatten().fieldErrors,
      },
      {
        status: 422,
      }
    );
  }

  return Response.json(
    {
      success: true,
      data: result.data,
    },
    {
      status: 201,
    }
  );
}
```

This separates malformed request syntax from valid JSON containing invalid application data.

# 🗁 Handling Request Cancellation

Requests can be cancelled when a client disconnects or explicitly aborts an operation.

The Request API exposes an `AbortSignal` through `request.signal`.

Example:

```tsx
export async function GET(request: Request) {
  try {
    const response = await fetch(
      "https://api.example.com/products",
      {
        signal: request.signal,
        cache: "no-store",
      }
    );

    if (!response.ok) {
      return Response.json(
        {
          message: "Unable to retrieve products.",
        },
        {
          status: 502,
        }
      );
    }

    const products = await response.json();

    return Response.json(products);
  } catch (error) {
    if (
      error instanceof Error &&
      error.name === "AbortError"
    ) {
      throw error;
    }

    console.error("Product request failed:", error);

    return Response.json(
      {
        message: "Unexpected server error.",
      },
      {
        status: 500,
      }
    );
  }
}
```

Cancellation handling is useful for operations that depend on long-running external requests.

Do not assume that every server operation can be cancelled automatically when a client disconnects. Cancellation behavior depends on the runtime and the underlying operation.

# 🗁 Understanding Request and Response Streams

Request and Response bodies can be represented as streams.

A stream allows data to be processed incrementally rather than loading the entire body into memory at once.

This is particularly useful for:

* Large file transfers.
* Streaming responses.
* Large data exports.
* Real-time data delivery.

Example reading a response stream:

```tsx
export async function GET() {
  const stream = new ReadableStream({
    start(controller) {
      controller.enqueue(
        new TextEncoder().encode("Hello ")
      );

      controller.enqueue(
        new TextEncoder().encode("World")
      );

      controller.close();
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/plain",
    },
  });
}
```

The client receives the response as streamed data.

# 🗁 Sending Requests from the Client

Client-side JavaScript can communicate with Route Handlers using `fetch()`.

Example:

```tsx
const response = await fetch("/api/users");

if (!response.ok) {
  throw new Error("Unable to retrieve users.");
}

const users = await response.json();

console.log(users);
```

For a POST request:

```tsx
const response = await fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    name: "John",
    email: "john@example.com",
  }),
});

if (!response.ok) {
  throw new Error("Unable to create user.");
}

const result = await response.json();

console.log(result);
```

Remember that `fetch()` does not reject automatically for HTTP error statuses such as `404` or `500`.

Check `response.ok` before treating the operation as successful.

# 🗁 Request and Response Architecture

A clean API architecture separates HTTP handling from business logic.

Example:

```text
src/
├── app/
│   └── api/
│       └── users/
│           └── route.ts
├── features/
│   └── users/
│       ├── services/
│       │   └── user.service.ts
│       ├── schemas/
│       │   └── user.schema.ts
│       └── types/
│           └── user.types.ts
└── lib/
    └── prisma.ts
```

Responsibilities:

| Layer | Responsibility |
| --- | --- |
| Route Handler | HTTP request and response |
| Schema | Input validation |
| Service | Business logic |
| Database | Data persistence |
| Types | Shared type definitions |

This separation makes the API easier to test, maintain, and extend.

# 🗁 Common Mistakes

**Reading the request body multiple times**

Request bodies are streams and are generally consumed once.

**Ignoring response status codes**

Always check the response status before assuming a request succeeded.

**Assuming query parameters are numbers**

URL parameters are strings. Convert and validate them explicitly.

**Returning sensitive headers**

Never expose authorization tokens or private credentials.

**Manually setting multipart Content-Type**

When sending browser `FormData`, let the browser generate the multipart boundary.

**Returning a body with status 204**

A `204 No Content` response must not contain a body.

**Skipping input validation**

Validate request bodies, query parameters, and route identifiers.

**Returning raw internal exceptions**

Keep technical details in protected server-side logs.

# 🗁 Best Practices

* Use the standard Web Request and Response APIs.
* Understand HTTP methods and status codes.
* Validate request bodies and query parameters.
* Check content types when processing incoming data.
* Read request bodies only once.
* Return consistent JSON structures.
* Set appropriate response headers.
* Use `NextRequest` and `NextResponse` when additional Next.js functionality is needed.
* Handle malformed JSON explicitly.
* Respect request cancellation when appropriate.
* Avoid exposing sensitive information.
* Separate HTTP handling from business logic.

# 🗁 Practical Exercises

**Exercise: Request Inspection**

* Create a GET Route Handler.
* Read the request URL.
* Read the HTTP method.
* Inspect request headers.
* Return the information as JSON.

**Exercise: Query Parameters**

* Accept `page` and `limit`.
* Validate their values.
* Implement pagination.
* Return appropriate errors for invalid input.

**Exercise: Request Body**

* Accept JSON data.
* Accept form data.
* Read plain text.
* Validate incoming data.

**Exercise: Response Handling**

* Return JSON.
* Return plain text.
* Set custom headers.
* Return different HTTP status codes.
* Implement a `204 No Content` response.

**Exercise: Validation**

* Install Zod.
* Validate request bodies.
* Handle malformed JSON.
* Return field-specific validation errors.

**Exercise: Client Communication**

* Use `fetch()` to call an API.
* Handle unsuccessful responses.
* Parse JSON responses.
* Display returned information.

**Exercise: Streaming**

* Create a streamed response.
* Send multiple chunks.
* Read the response incrementally on the client.

# 🗁 Key Takeaways

* HTTP uses a request-response communication model.
* The `Request` interface represents an incoming HTTP request.
* The `Response` interface represents an HTTP response.
* Route Handlers provide access to request URLs, headers, methods, and bodies.
* Query parameters can be accessed using the standard `URL` API.
* Request bodies can be read using `json()`, `text()`, `formData()`, `blob()`, and `arrayBuffer()`.
* `Response.json()` simplifies JSON response creation.
* HTTP status codes communicate the result of an operation.
* `NextRequest` and `NextResponse` provide additional Next.js functionality.
* Request and Response bodies use streams.
* Request validation and secure response handling are essential for reliable APIs.
