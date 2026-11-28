# Data Fetching

Data fetching is the process of requesting, receiving, validating, and managing data from external sources such as REST APIs, GraphQL APIs, databases exposed through backend services, and third-party platforms.

In frontend applications, data fetching connects the user interface to backend systems. A well-designed fetching strategy makes applications reliable, maintainable, secure, and efficient.

This document covers practical data-fetching techniques, API communication, reusable request services, error handling, cancellation, authentication, and common architectural patterns.

# 🗁 Understanding the Data Fetching Lifecycle

A typical frontend data-fetching operation follows this lifecycle:

```text
User Interaction
      |
      v
Frontend Component
      |
      v
API Service
      |
      v
HTTP Request
      |
      v
Backend API
      |
      v
Database / External Service
      |
      v
HTTP Response
      |
      v
Response Validation
      |
      v
Application State
      |
      v
UI Rendering
```

Each stage has a distinct responsibility:

* **User interaction:** Triggers an operation, such as opening a page or submitting a search.
* **Frontend component:** Determines when data is needed.
* **API service:** Encapsulates request construction and communication.
* **Backend API:** Processes the request and communicates with data sources.
* **Response validation:** Checks whether received data matches the expected structure.
* **Application state:** Stores the data needed by the interface.
* **UI rendering:** Displays the resulting information.

Separating these responsibilities makes the application easier to maintain and test.

# 🗁 Choosing Where Data Should Be Fetched

Data can be fetched in different execution environments. The appropriate choice depends on the application's architecture and the nature of the data.

**Browser-side fetching**

The browser makes requests after the application loads or when the user interacts with the interface.

```tsx
const response = await fetch("/api/products");
const products = await response.json();
```

Useful when:

* Data depends on user interaction.
* Data changes frequently.
* Browser APIs or user-specific client state are required.
* The application uses client-side data-fetching libraries.

**Server-side fetching**

The server requests data before returning the rendered page or response.

```ts
const response = await fetch("https://api.example.com/products");

if (!response.ok) {
  throw new Error("Unable to fetch products");
}

const products = await response.json();
```

Useful when:

* Data is needed to generate the initial page.
* API credentials must remain private.
* Data access should happen in a trusted server environment.
* Initial rendering should not depend on a separate browser request.

**Hybrid fetching**

Many applications combine both approaches.

For example:

* Fetch initial product data on the server.
* Fetch additional products in the browser.
* Refresh user-specific information after interaction.
* Submit mutations through authenticated backend endpoints.

The goal is not to fetch everything in one environment. It is to place each request where it makes the most architectural sense.

# 🗁 Fetch API Fundamentals

The native Fetch API provides a standard interface for making HTTP requests.

```ts
const response = await fetch("/api/users");

const users = await response.json();

console.log(users);
```

`fetch()` returns a Promise that resolves to a `Response` object.

Importantly, an HTTP error such as `404` or `500` does not normally reject the Fetch Promise. The response must be checked explicitly.

```ts
const response = await fetch("/api/users");

if (!response.ok) {
  throw new Error(`HTTP error: ${response.status}`);
}

const users = await response.json();
```

The `ok` property is `true` for successful HTTP status codes in the `200–299` range.

# 🗁 Sending Query Parameters

Query parameters are commonly used for searching, filtering, sorting, and pagination.

```ts
const params = new URLSearchParams({
  search: "laptop",
  category: "electronics",
  page: "1",
  limit: "20",
});

const response = await fetch(`/api/products?${params}`);

if (!response.ok) {
  throw new Error("Unable to fetch products");
}

const products = await response.json();
```

Using `URLSearchParams` automatically handles URL encoding.

For optional parameters:

```ts
const params = new URLSearchParams();

if (search) {
  params.set("search", search);
}

if (category) {
  params.set("category", category);
}

const response = await fetch(`/api/products?${params}`);
```

Avoid manually concatenating untrusted values into URLs.

# 🗁 Sending Request Headers

Headers provide additional information about an HTTP request.

```ts
const response = await fetch("/api/users", {
  headers: {
    Accept: "application/json",
  },
});
```

Common headers include:

| Header | Purpose |
| --- | --- |
| `Accept` | Specifies acceptable response formats |
| `Content-Type` | Describes the request body format |
| `Authorization` | Provides authentication credentials |
| `Cache-Control` | Communicates caching directives |
| `If-None-Match` | Supports conditional requests using ETags |

Example with bearer authentication:

```ts
const response = await fetch("/api/profile", {
  headers: {
    Authorization: `Bearer ${accessToken}`,
    Accept: "application/json",
  },
});
```

Authentication tokens should be handled according to the application's security architecture. Never expose private API keys or server-only secrets in browser code.

# 🗁 Sending Request Bodies

For requests that create or modify resources, data is commonly sent in the request body.

```ts
const userData = {
  name: "John Doe",
  email: "john@example.com",
};

const response = await fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Accept: "application/json",
  },
  body: JSON.stringify(userData),
});

if (!response.ok) {
  throw new Error("Unable to create user");
}

const createdUser = await response.json();
```

The `JSON.stringify()` method converts a JavaScript value into JSON text.

Remember:

* `GET` requests should not normally contain request bodies.
* `POST` commonly creates resources or triggers operations.
* `PUT` commonly replaces a resource representation.
* `PATCH` partially updates a resource.
* `DELETE` requests resource removal.

The actual semantics depend on the API contract.

# 🗁 Handling Different Response Formats

Not every API returns JSON.

Fetch supports several response-reading methods.

```ts
const response = await fetch("/api/data");

const json = await response.json();
const text = await response.text();
const blob = await response.blob();
const buffer = await response.arrayBuffer();
const formData = await response.formData();
```

Choose the method according to the response format.

For example, downloading an image:

```ts
const response = await fetch("/api/image");

if (!response.ok) {
  throw new Error("Unable to download image");
}

const imageBlob = await response.blob();

const imageUrl = URL.createObjectURL(imageBlob);
```

When the generated object URL is no longer needed, release it:

```ts
URL.revokeObjectURL(imageUrl);
```

# 🗁 Handling Empty Responses

Some successful requests return no response body.

A common example is `204 No Content`.

Calling `response.json()` on an empty response can throw a parsing error.

Handle this explicitly:

```ts
const response = await fetch("/api/users/123", {
  method: "DELETE",
});

if (!response.ok) {
  throw new Error("Unable to delete user");
}

if (response.status === 204) {
  console.log("User deleted successfully");
} else {
  const result = await response.json();
  console.log(result);
}
```

The response status and API contract should determine how the body is processed.

# 🗁 Creating a Reusable API Client

As applications grow, writing `fetch()` logic inside every component creates duplication.

Common problems include:

* Repeated base URLs.
* Repeated headers.
* Inconsistent error handling.
* Duplicated authentication logic.
* Different response parsing strategies.
* Difficult testing and maintenance.

A reusable API client centralizes these responsibilities.

A possible project structure:

```text
src/
├── services/
│   ├── api-client.ts
│   ├── user-service.ts
│   └── product-service.ts
├── types/
│   ├── user.ts
│   └── product.ts
└── features/
    ├── users/
    └── products/
```

# 🗁 Defining an API Error

Create a custom error class to preserve useful HTTP information.

```ts
export class ApiError extends Error {
  constructor(
    message: string,
    public status: number,
    public details?: unknown,
  ) {
    super(message);

    this.name = "ApiError";
  }
}
```

This allows application code to distinguish HTTP errors from ordinary JavaScript errors.

# 🗁 Implementing the API Client

```ts
import { ApiError } from "./api-error";

const API_BASE_URL = "/api";

type ApiRequestOptions = Omit<RequestInit, "body"> & {
  body?: unknown;
};

export async function apiRequest<T>(
  endpoint: string,
  options: ApiRequestOptions = {},
): Promise<T> {
  const {
    headers,
    body,
    ...requestOptions
  } = options;

  const requestHeaders = new Headers(headers);

  requestHeaders.set("Accept", "application/json");

  let requestBody: BodyInit | undefined;

  if (body !== undefined) {
    if (
      body instanceof FormData ||
      body instanceof Blob ||
      typeof body === "string"
    ) {
      requestBody = body;
    } else {
      requestHeaders.set(
        "Content-Type",
        "application/json",
      );

      requestBody = JSON.stringify(body);
    }
  }

  const response = await fetch(
    `${API_BASE_URL}${endpoint}`,
    {
      ...requestOptions,
      headers: requestHeaders,
      body: requestBody,
    },
  );

  const contentType = response.headers.get("content-type");

  let responseData: unknown = null;

  if (response.status !== 204) {
    if (contentType?.includes("application/json")) {
      responseData = await response.json();
    } else {
      responseData = await response.text();
    }
  }

  if (!response.ok) {
    const message =
      typeof responseData === "object" &&
      responseData !== null &&
      "message" in responseData &&
      typeof responseData.message === "string"
        ? responseData.message
        : `Request failed with status ${response.status}`;

    throw new ApiError(
      message,
      response.status,
      responseData,
    );
  }

  return responseData as T;
}
```

This implementation provides:

* A centralized API base URL.
* Consistent request headers.
* Automatic JSON serialization.
* Support for `FormData`, `Blob`, and string bodies.
* JSON and text response handling.
* Empty `204` response handling.
* Structured HTTP errors.
* Generic TypeScript response types.

For production systems, consider additional requirements such as malformed JSON handling, content-type validation, timeout policies, authentication refresh, and runtime schema validation.

# 🗁 Creating Type-Safe API Services

Instead of calling the API client directly from every component, create domain-specific service functions.

Define a user type:

```ts
export interface User {
  id: number;
  name: string;
  email: string;
}
```

Create a user service:

```ts
import { apiRequest } from "./api-client";
import type { User } from "../types/user";

export const userService = {
  getAll(): Promise<User[]> {
    return apiRequest<User[]>("/users");
  },

  getById(id: number): Promise<User> {
    return apiRequest<User>(`/users/${id}`);
  },

  create(data: Omit<User, "id">): Promise<User> {
    return apiRequest<User>("/users", {
      method: "POST",
      body: data,
    });
  },

  update(
    id: number,
    data: Partial<Omit<User, "id">>,
  ): Promise<User> {
    return apiRequest<User>(`/users/${id}`, {
      method: "PATCH",
      body: data,
    });
  },

  delete(id: number): Promise<void> {
    return apiRequest<void>(`/users/${id}`, {
      method: "DELETE",
    });
  },
};
```

Components now work with meaningful domain operations:

```ts
const users = await userService.getAll();

const user = await userService.getById(10);
```

This separation improves readability and makes it easier to replace an API implementation without rewriting UI components.

# 🗁 Understanding TypeScript and Runtime Validation

TypeScript improves development-time type checking, but it does not validate external API responses at runtime.

Consider:

```ts
interface User {
  id: number;
  name: string;
}

const user = await response.json() as User;
```

The type assertion tells TypeScript to treat the value as `User`. It does not verify that the server actually returned those properties.

An API could return:

```json
{
  "id": "invalid",
  "username": "John"
}
```

TypeScript would not automatically detect this mismatch.

For external or untrusted data, use runtime validation.

For example, with Zod:

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
});

type User = z.infer<typeof UserSchema>;

const response = await fetch("/api/users/1");

if (!response.ok) {
  throw new Error("Unable to fetch user");
}

const rawData: unknown = await response.json();

const user = UserSchema.parse(rawData);
```

Runtime validation helps detect:

* Unexpected response structures.
* Missing properties.
* Incorrect data types.
* Invalid values.
* API contract changes.

Use validation where the reliability of external data matters.

# 🗁 React Data Fetching with useEffect

For simple client-side fetching, React's `useEffect` can synchronize a component with an external API.

```tsx
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

function Users() {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    async function fetchUsers() {
      const response = await fetch("/api/users");

      if (!response.ok) {
        throw new Error("Unable to fetch users");
      }

      const data: User[] = await response.json();

      setUsers(data);
    }

    fetchUsers().catch(console.error);
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

The effect runs after the component commits.

The empty dependency array means the effect does not re-run because of ordinary component re-renders. React Strict Mode can run an additional development-only setup and cleanup cycle to help detect unsafe effects.

This example demonstrates the basic pattern. Real applications should also handle cancellation, errors, and request state explicitly.

# 🗁 Preventing Race Conditions

A race condition can occur when multiple requests are started before earlier requests finish.

For example:

* A user searches for `React`.
* A request starts.
* The user changes the search to `Next.js`.
* Another request starts.
* The `Next.js` response arrives first.
* The older `React` response arrives afterward.

Without protection, outdated data may overwrite newer results.

One solution is to cancel the previous request using `AbortController`.

```tsx
import { useEffect, useState } from "react";

function SearchUsers({ query }: { query: string }) {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    const controller = new AbortController();

    async function search() {
      try {
        const response = await fetch(
          `/api/users?search=${encodeURIComponent(query)}`,
          {
            signal: controller.signal,
          },
        );

        if (!response.ok) {
          throw new Error("Search failed");
        }

        const data: User[] = await response.json();

        setUsers(data);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name === "AbortError"
        ) {
          return;
        }

        console.error(error);
      }
    }

    search();

    return () => {
      controller.abort();
    };
  }, [query]);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

When `query` changes, React cleans up the previous effect before starting the next one. The previous request is aborted, preventing its result from being applied in the normal Fetch API flow.

# 🗁 Request Cancellation with AbortController

`AbortController` provides a standard way to cancel asynchronous operations that support an `AbortSignal`.

```ts
const controller = new AbortController();

try {
  const response = await fetch("/api/users", {
    signal: controller.signal,
  });

  const users = await response.json();

  console.log(users);
} catch (error) {
  if (
    error instanceof Error &&
    error.name === "AbortError"
  ) {
    console.log("Request cancelled");
  } else {
    throw error;
  }
}
```

Cancel the request:

```ts
controller.abort();
```

A controller can also be used with multiple requests that should share the same cancellation lifecycle.

Common use cases include:

* Component unmounting.
* Search input changes.
* Navigation to another page.
* Cancelling obsolete requests.
* Request timeout policies.

# 🗁 Request Timeouts

A request can take longer than the application should reasonably wait.

Modern environments support `AbortSignal.timeout()`.

```ts
const response = await fetch("/api/users", {
  signal: AbortSignal.timeout(5000),
});
```

This creates a signal that aborts after five seconds.

You can also combine cancellation sources:

```ts
const controller = new AbortController();

const signal = AbortSignal.any([
  controller.signal,
  AbortSignal.timeout(5000),
]);

const response = await fetch("/api/users", {
  signal,
});
```

The request is aborted when either the controller is aborted or the timeout expires.

A timeout is not the same as a server-side failure. Handle timeout and cancellation errors according to the application's requirements.

# 🗁 Authentication and Credentials

Frontend applications commonly communicate with protected APIs.

Two common authentication approaches are bearer tokens and cookie-based sessions.

**Bearer token authentication**

```ts
const response = await fetch("/api/profile", {
  headers: {
    Authorization: `Bearer ${accessToken}`,
  },
});
```

The token is included in the authorization header.

**Cookie-based authentication**

```ts
const response = await fetch(
  "https://api.example.com/profile",
  {
    credentials: "include",
  },
);
```

The `credentials` option controls whether credentials such as cookies are sent and whether applicable `Set-Cookie` response headers are respected.

Its values include:

| Value | Behavior |
| --- | --- |
| `omit` | Excludes credentials |
| `same-origin` | Sends credentials for same-origin requests; default |
| `include` | Includes credentials for cross-origin requests when permitted |

For cross-origin cookie authentication, the backend must configure CORS appropriately, including an explicit allowed origin and `Access-Control-Allow-Credentials: true`.

Cookie-based authentication also requires appropriate CSRF protections for state-changing operations.

Never assume that CORS alone provides authentication or authorization.

# 🗁 Understanding CORS

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a web page can access resources from another origin.

An origin consists of:

* Scheme.
* Host.
* Port.

For example:

```text
Frontend:
http://localhost:3000

Backend:
http://localhost:5000
```

These are different origins because their ports differ.

The backend must return appropriate CORS headers to permit browser access.

A typical response might include:

```http
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```

For credentialed requests, the server must also include:

```http
Access-Control-Allow-Credentials: true
```

A wildcard origin (`*`) cannot be used for credentialed CORS requests.

Some cross-origin requests trigger a preflight `OPTIONS` request. The browser uses this request to check whether the actual request is permitted.

CORS is enforced by browsers. It does not prevent direct requests from tools or backend services.

# 🗁 Debouncing Search Requests

Search interfaces can generate too many requests when every keystroke triggers an API call.

Debouncing delays execution until the user stops typing for a specified period.

```tsx
import { useEffect, useState } from "react";

function SearchBox() {
  const [query, setQuery] = useState("");
  const [debouncedQuery, setDebouncedQuery] = useState("");

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedQuery(query);
    }, 400);

    return () => {
      clearTimeout(timer);
    };
  }, [query]);

  useEffect(() => {
    if (!debouncedQuery.trim()) {
      return;
    }

    const controller = new AbortController();

    async function search() {
      try {
        const response = await fetch(
          `/api/search?q=${encodeURIComponent(debouncedQuery)}`,
          {
            signal: controller.signal,
          },
        );

        if (!response.ok) {
          throw new Error("Search failed");
        }

        const results = await response.json();

        console.log(results);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name === "AbortError"
        ) {
          return;
        }

        console.error(error);
      }
    }

    search();

    return () => {
      controller.abort();
    };
  }, [debouncedQuery]);

  return (
    <input
      value={query}
      onChange={(event) => setQuery(event.target.value)}
      placeholder="Search..."
    />
  );
}
```

The first effect delays updates to `debouncedQuery`. The second effect fetches data only when that delayed value changes.

Debouncing is useful for:

* Search suggestions.
* Product filtering.
* User lookup.
* Autocomplete.
* Live search interfaces.

# 🗁 Understanding Retries and Idempotency

A failed request does not always mean the operation should be repeated.

For example, a temporary network failure may make a retry useful. However, repeating a payment request could accidentally create duplicate transactions if the backend does not protect against duplicate submissions.

An operation is idempotent when repeating it has the same intended effect as performing it once.

Common HTTP method semantics:

| Method | Typically idempotent? |
| --- | --- |
| GET | Yes |
| HEAD | Yes |
| PUT | Yes |
| DELETE | Yes |
| POST | No |
| PATCH | Not guaranteed |

A retry policy should consider:

* The type of request.
* Whether the failure is temporary.
* The response status.
* Whether the operation is idempotent.
* Whether the backend supports idempotency keys.
* Whether the request has already been processed.

For example, retrying a `GET` after a temporary network failure is generally safer than blindly repeating a `POST`.

A backend can support idempotency keys for operations such as payment creation:

```ts
const response = await fetch("/api/payments", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Idempotency-Key": crypto.randomUUID(),
  },
  body: JSON.stringify(paymentData),
});
```

The server must implement and enforce the idempotency-key behavior. Sending the header alone does not guarantee protection against duplicates.

# 🗁 Using TanStack Query for Server State

As applications become more complex, managing remote data with individual `useEffect` calls becomes difficult.

Common requirements include:

* Caching.
* Refetching.
* Request deduplication.
* Background synchronization.
* Pagination.
* Mutation handling.
* Optimistic updates.
* Cache invalidation.

Libraries such as TanStack Query and SWR provide specialized tools for these requirements.

TanStack Query separates server state from ordinary local UI state.

Install it:

```bash
npm install @tanstack/react-query
```

Create a query client:

```tsx
import {
  QueryClient,
  QueryClientProvider,
} from "@tanstack/react-query";

const queryClient = new QueryClient();

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Users />
    </QueryClientProvider>
  );
}
```

Fetch data with `useQuery`:

```tsx
import { useQuery } from "@tanstack/react-query";

function Users() {
  const query = useQuery({
    queryKey: ["users"],
    queryFn: () => userService.getAll(),
  });

  if (query.isPending) {
    return <p>Loading users...</p>;
  }

  if (query.isError) {
    return <p>Unable to load users.</p>;
  }

  return (
    <ul>
      {query.data.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

The `queryKey` identifies the cached data. The `queryFn` defines how the data is retrieved.

For example:

```ts
["users"]
["users", 10]
["products", { category: "electronics" }]
```

Different query keys represent different pieces of server state.

TanStack Query also supports cache invalidation, mutations, and background refetching. Those topics are explored in later data-fetching documents.

# 🗁 Using SWR

SWR is another popular library for managing remote data in React applications.

Install it:

```bash
npm install swr
```

Example:

```tsx
import useSWR from "swr";

const fetcher = async (url: string) => {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("Unable to fetch data");
  }

  return response.json();
};

function Users() {
  const {
    data,
    error,
    isLoading,
  } = useSWR("/api/users", fetcher);

  if (isLoading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>Something went wrong.</p>;
  }

  return (
    <ul>
      {data.map((user: User) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

SWR provides caching, request deduplication, revalidation, and other server-state features.

# 🗁 Comparing Data Fetching Approaches

| Approach | Best suited for |
| --- | --- |
| Fetch API | Native HTTP requests |
| Axios | Applications preferring Axios features and interceptors |
| React `useEffect` | Simple component-level client fetching |
| React Router loaders | Route-driven data requirements |
| TanStack Query | Complex server-state management |
| SWR | Lightweight remote data synchronization |
| Server-side fetching | Initial rendering and private server-side access |

No single solution is ideal for every application.

A small application may work well with Fetch and a reusable API service. A larger application with complex caching and synchronization requirements may benefit from TanStack Query or SWR.

# 🗁 Best Practices

* Keep HTTP communication outside presentation components when practical.
* Centralize common request configuration.
* Use TypeScript types for expected data structures.
* Validate external data at runtime when reliability requires it.
* Check `response.ok` before treating an HTTP response as successful.
* Handle empty responses correctly.
* Cancel obsolete requests.
* Avoid race conditions when fetching data based on changing input.
* Use query parameters for filtering, searching, and pagination.
* Avoid exposing private credentials in frontend bundles.
* Configure CORS on the backend rather than trying to bypass browser security.
* Use secure session and token-handling strategies.
* Apply retries only when the operation and failure type permit them.
* Prefer a server-state library when caching and synchronization become complex.
* Avoid unnecessary requests and duplicate fetching.
* Keep API service functions focused on domain operations.
* Treat network responses as untrusted input.
* Use consistent error types and error-handling conventions.

# 🗁 Common Mistakes

**Assuming Fetch rejects on HTTP errors**

```ts
const response = await fetch("/api/users");

// Incorrect: HTTP 404 does not normally reject the Promise.
```

Check `response.ok`.

**Calling `response.json()` on an empty response**

Handle `204 No Content` separately.

**Assuming TypeScript validates API responses**

Type assertions do not perform runtime validation.

**Fetching directly inside every component**

Repeated request logic makes applications difficult to maintain.

**Ignoring request cancellation**

Obsolete requests can waste resources and produce stale results.

**Retrying every failed mutation**

Repeated non-idempotent operations can create duplicate side effects.

**Putting private API keys in frontend environment variables**

Build-time frontend variables may become visible in browser bundles. Keep private credentials on the server.

**Using localStorage as the default location for sensitive authentication tokens**

Choose token and session storage according to the application's threat model. Secure, HttpOnly cookies are commonly used for session-based authentication.

**Treating CORS as an authentication mechanism**

CORS controls browser access to cross-origin responses. It does not replace server-side authorization.

# 🗁 Practical Exercises

**Exercise: Build a reusable API client**

Create an API client that supports:

* Base URL configuration.
* Custom request headers.
* JSON request bodies.
* JSON and text responses.
* HTTP error handling.
* Empty responses.

**Exercise: Build a user service**

Create service methods for:

* Fetching all users.
* Fetching one user.
* Creating a user.
* Updating a user.
* Deleting a user.

**Exercise: Implement search**

Build a search component that:

* Accepts user input.
* Debounces requests.
* Cancels obsolete requests.
* Displays the latest matching results.

**Exercise: Add runtime validation**

Use Zod to validate API responses before passing them into application logic.

**Exercise: Integrate TanStack Query**

Implement a user list using `useQuery` and compare its behavior with a basic `useEffect` implementation.

# 🗁 Key Takeaways

* Data fetching connects frontend applications to backend services.
* Fetch API provides native HTTP communication.
* HTTP errors must be checked through the response status.
* Reusable API clients reduce duplication and standardize request behavior.
* Domain-specific services keep API logic separate from UI components.
* TypeScript does not validate external data at runtime.
* AbortController helps cancel obsolete requests.
* Debouncing reduces unnecessary search requests.
* Authentication, CORS, and CSRF are separate security concerns.
* Retries must account for HTTP method semantics and idempotency.
* TanStack Query and SWR simplify complex server-state management.
* Choosing the correct execution environment improves performance, security, and maintainability.
