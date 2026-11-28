# Error Handling in Next.js

Error handling is the process of detecting, managing, and responding to unexpected problems that occur while an application is running.

In a Next.js application, errors can occur during:

* Data fetching.
* Database operations.
* Server Component rendering.
* Client Component execution.
* Form submissions.
* Server Actions.
* Route Handler execution.
* Authentication and authorization.
* External API communication.

A reliable application should handle these situations gracefully instead of exposing technical errors or leaving users with a broken interface.

The Next.js App Router provides built-in error-handling conventions and integrates with React's error boundaries.

# 🗁 Understanding Errors in Next.js

Errors can be divided into two broad categories.

**Expected errors**

These are predictable situations that an application should handle as part of normal operation.

Examples:

* Invalid form input.
* Incorrect login credentials.
* A requested product does not exist.
* A user does not have permission to perform an operation.
* An API returns a validation error.
* A payment is declined.

Expected errors should generally be handled explicitly and communicated through meaningful application responses.

**Unexpected errors**

These occur when something goes wrong unexpectedly.

Examples:

* Database connection failure.
* Unhandled exceptions.
* Unexpected API response structures.
* Programming mistakes.
* Unexpected runtime failures.

Unexpected errors should be logged appropriately and handled through error boundaries or other recovery mechanisms.

# 🗁 Understanding the Error Handling Architecture

The Next.js App Router provides several mechanisms for handling errors.

| Mechanism | Purpose |
| --- | --- |
| `try/catch` | Handle errors around specific operations |
| `error.tsx` | Handle rendering errors in a route segment |
| `global-error.tsx` | Handle errors in the root layout |
| `notFound()` | Handle missing resources |
| Server Action state | Return expected form errors |
| Route Handler responses | Communicate HTTP errors |
| React Error Boundaries | Isolate client rendering failures |

Each mechanism handles a different type of failure.

# 🗁 Handling Errors with try/catch

JavaScript provides `try/catch` for handling exceptions.

Use it when an operation may fail and the application needs to respond appropriately.

**Example:**

```tsx
async function getProducts() {
  try {
    const response = await fetch(
      "https://api.example.com/products",
      {
        cache: "no-store",
      }
    );

    if (!response.ok) {
      throw new Error(
        `Request failed with status ${response.status}`
      );
    }

    return await response.json();
  } catch (error) {
    console.error("Product fetching failed:", error);

    throw new Error("Unable to load products");
  }
}
```

**How it works:**

* `try` contains the operation that may fail.
* `catch` receives an exception.
* The application logs the underlying failure.
* A controlled error is thrown for the calling component to handle.

Remember that `fetch()` does not automatically throw an exception for HTTP error responses such as `404` or `500`.

Always check `response.ok` when the response status matters.

# 🗁 Handling Errors in Server Components

Server Components can throw errors during rendering or data fetching.

The nearest applicable error boundary can catch rendering errors and display an alternative interface.

Example:

```tsx
// app/products/page.tsx

async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <main>
      <h1>Products</h1>

      {products.map(
        (product: { id: number; name: string }) => (
          <p key={product.id}>{product.name}</p>
        )
      )}
    </main>
  );
}
```

If the operation throws an error, Next.js can render the nearest applicable error boundary.

You do not need to manually wrap every Server Component with `try/catch` simply to display a route-level error interface.

# 🗁 The error.tsx Convention

Next.js provides a special file named `error.tsx`.

It creates an error boundary for a route segment.

Example project structure:

```text
app/
├── layout.tsx
├── page.tsx
└── products/
    ├── page.tsx
    └── error.tsx
```

**Create an error component:**

```tsx
// app/products/error.tsx

"use client";

type ErrorProps = {
  error: Error & {
    digest?: string;
  };
  reset: () => void;
};

export default function ProductsError({
  error,
  reset,
}: ErrorProps) {
  return (
    <main>
      <h1>Something went wrong!</h1>

      <p>We could not load the products.</p>

      <button onClick={reset}>
        Try again
      </button>
    </main>
  );
}
```

**Important details:**

* `error.tsx` must be a Client Component.
* `error` contains information about the error.
* `reset` is a function provided by Next.js.
* Calling `reset()` attempts to render the affected segment again.
* The error boundary handles errors from its descendant component tree.

The `reset()` function retries rendering. It does not guarantee that the underlying problem has been resolved.

# 🗁 Understanding the reset Function

The `reset` function allows users to retry a failed rendering operation.

For example, a temporary API failure might disappear after the user retries.

```tsx
"use client";

export default function ErrorPage({
  reset,
}: {
  reset: () => void;
}) {
  return (
    <section>
      <h2>Unable to load this page.</h2>

      <button onClick={reset}>
        Retry
      </button>
    </section>
  );
}
```

When the user clicks the button, Next.js attempts to render the affected route segment again.

This is useful for temporary failures such as:

* Network interruptions.
* Temporary service unavailability.
* Intermittent data retrieval failures.

For persistent errors, the application should provide an appropriate recovery path rather than encouraging endless retries.

# 🗁 Nested Error Boundaries

Next.js supports nested error boundaries.

Each route segment can define its own `error.tsx`.

Example structure:

```text
app/
├── layout.tsx
├── error.tsx
└── dashboard/
    ├── layout.tsx
    ├── error.tsx
    ├── page.tsx
    └── analytics/
        ├── error.tsx
        └── page.tsx
```

This allows different sections to handle failures independently.

For example:

* Dashboard errors can be handled by `dashboard/error.tsx`.
* Analytics errors can be handled by `analytics/error.tsx`.
* Other application-level route errors can be handled by the root-level `error.tsx`.

The nearest applicable boundary handles an error.

This helps prevent a failure in one section from unnecessarily replacing the entire application interface.

# 🗁 The Root Layout and global-error.tsx

The root `error.tsx` boundary cannot catch errors thrown by the root layout because it is nested inside that layout.

Next.js provides `global-error.tsx` for handling errors in the root layout.

Example structure:

```text
app/
├── layout.tsx
├── page.tsx
├── error.tsx
└── global-error.tsx
```

**Example global error component:**

```tsx
// app/global-error.tsx

"use client";

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & {
    digest?: string;
  };
  reset: () => void;
}) {
  return (
    <html lang="en">
      <body>
        <main>
          <h1>Application Error</h1>

          <p>
            Something unexpected happened.
          </p>

          <button onClick={reset}>
            Try again
          </button>
        </main>
      </body>
    </html>
  );
}
```

**Important characteristics:**

* `global-error.tsx` must be a Client Component.
* It handles errors that reach the root-level boundary.
* It replaces the root layout while displaying the error interface.
* It must define its own `<html>` and `<body>` elements.

Use this file for application-level rendering failures that cannot be handled by the ordinary root error boundary.

# 🗁 Handling Missing Resources with notFound

A missing resource is often an expected application condition rather than an unexpected runtime failure.

Next.js provides `notFound()` from `next/navigation`.

**Example:**

```tsx
// app/products/[id]/page.tsx

import { notFound } from "next/navigation";
import { getProductById } from "@/lib/services/product.service";

type PageProps = {
  params: Promise<{
    id: string;
  }>;
};

export default async function ProductPage({
  params,
}: PageProps) {
  const { id } = await params;

  const product = await getProductById(id);

  if (!product) {
    notFound();
  }

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </main>
  );
}
```

Calling `notFound()` terminates rendering for the current route segment and displays the nearest applicable not-found UI.

# 🗁 The not-found.tsx Convention

Next.js provides a special `not-found.tsx` file for displaying missing-resource interfaces.

Example structure:

```text
app/
├── not-found.tsx
└── products/
    ├── [id]/
    │   └── page.tsx
    └── not-found.tsx
```

**Example:**

```tsx
// app/products/not-found.tsx

import Link from "next/link";

export default function ProductNotFound() {
  return (
    <main>
      <h1>Product Not Found</h1>

      <p>The requested product does not exist.</p>

      <Link href="/products">
        Browse Products
      </Link>
    </main>
  );
}
```

A segment-level `not-found.tsx` can provide a more specific interface for that section.

A root `not-found.tsx` handles unmatched routes and can also provide the root-level not-found UI.

# 🗁 Handling Expected Errors in Server Actions

Not every error should be thrown as an exception.

For expected failures, Server Actions can return structured state to the client.

For example:

* Invalid input.
* Duplicate email addresses.
* Incorrect credentials.
* Business-rule violations.

**Server Action:**

```tsx
// app/actions/user.ts

"use server";

type UserFormState = {
  success: boolean;
  message: string;
};

export async function createUser(
  previousState: UserFormState,
  formData: FormData
): Promise<UserFormState> {
  const name = formData.get("name");
  const email = formData.get("email");

  if (
    typeof name !== "string" ||
    !name.trim()
  ) {
    return {
      success: false,
      message: "Name is required.",
    };
  }

  if (
    typeof email !== "string" ||
    !email.trim()
  ) {
    return {
      success: false,
      message: "Email is required.",
    };
  }

  // Validate the email and perform the database operation.

  return {
    success: true,
    message: "User created successfully.",
  };
}
```

**Client Component:**

```tsx
// app/users/create-user-form.tsx

"use client";

import { useActionState } from "react";
import { createUser } from "@/app/actions/user";

const initialState = {
  success: false,
  message: "",
};

export default function CreateUserForm() {
  const [state, formAction, pending] = useActionState(
    createUser,
    initialState
  );

  return (
    <form action={formAction}>
      <input
        type="text"
        name="name"
        placeholder="Name"
        required
      />

      <input
        type="email"
        name="email"
        placeholder="Email"
        required
      />

      <button type="submit" disabled={pending}>
        {pending ? "Creating..." : "Create User"}
      </button>

      {state.message && (
        <p
          role="status"
          aria-live="polite"
        >
          {state.message}
        </p>
      )}
    </form>
  );
}
```

This pattern allows the application to return predictable validation messages without triggering a route-level error boundary.

For a real application, also validate input with a schema and perform database operations with appropriate authorization.

# 🗁 Handling Errors in Route Handlers

Route Handlers expose HTTP endpoints, so they should return meaningful HTTP status codes and response bodies.

**Example:**

```tsx
// app/api/products/route.ts

import { NextResponse } from "next/server";
import { getProducts } from "@/lib/services/product.service";

export async function GET() {
  try {
    const products = await getProducts();

    return NextResponse.json(products);
  } catch (error) {
    console.error("Product API error:", error);

    return NextResponse.json(
      {
        message: "Unable to retrieve products.",
      },
      {
        status: 500,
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
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Choose the status code that accurately represents the failure.

Do not return `200 OK` for every operation simply because the server successfully generated a response.

# 🗁 Handling Authentication and Authorization Errors

Authentication and authorization failures should be handled deliberately.

**Authentication** determines whether the user is logged in or otherwise verified.

**Authorization** determines whether the authenticated user is allowed to perform a particular operation.

For example:

```tsx
// lib/services/order.service.ts

import "server-only";

import { auth } from "@/lib/auth";
import { prisma } from "@/lib/prisma";

export async function getMyOrders() {
  const session = await auth();

  if (!session?.user?.id) {
    throw new Error("Unauthorized");
  }

  return prisma.order.findMany({
    where: {
      userId: session.user.id,
    },
  });
}
```

In production, choose an explicit error-handling strategy for authentication failures.

For page navigation, redirecting an unauthenticated user to a login page may be appropriate.

For an API request, returning an HTTP `401` response may be more appropriate.

For an authenticated user without the required permission, use an appropriate authorization response such as `403 Forbidden`.

Never rely only on hiding UI elements to protect sensitive operations. Authorization must be enforced on the server.

# 🗁 Client Component Error Boundaries

React Error Boundaries catch errors thrown during rendering and certain lifecycle operations in their descendant component tree.

They are useful for isolating failures in Client Components.

Next.js `error.tsx` provides an integrated route-level error boundary.

For more granular client-side isolation, a custom React Error Boundary can be useful.

**Example:**

```tsx
"use client";

import React, {
  Component,
  type ErrorInfo,
  type ReactNode,
} from "react";

type Props = {
  children: ReactNode;
};

type State = {
  hasError: boolean;
};

export class ErrorBoundary extends Component<Props, State> {
  state: State = {
    hasError: false,
  };

  static getDerivedStateFromError(): State {
    return {
      hasError: true,
    };
  }

  componentDidCatch(
    error: Error,
    info: ErrorInfo
  ) {
    console.error("Component error:", error, info);
  }

  render() {
    if (this.state.hasError) {
      return <p>Something went wrong.</p>;
    }

    return this.props.children;
  }
}
```

**Usage:**

```tsx
import { ErrorBoundary } from "@/components/error-boundary";
import ProductWidget from "@/components/product-widget";

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <ErrorBoundary>
        <ProductWidget />
      </ErrorBoundary>
    </main>
  );
}
```

This custom boundary is a Client Component.

# 🗁 What Error Boundaries Do Not Catch

Error boundaries do not catch every kind of JavaScript error.

In particular, they do not automatically catch:

* Errors inside event handlers.
* Errors inside ordinary asynchronous callbacks.
* Errors from `setTimeout()` callbacks.
* Errors in server-side operations that occur outside the boundary's rendering process.
* Errors thrown by the error boundary itself.

For example, an event handler should handle its own failures:

```tsx
"use client";

export default function SaveButton() {
  async function handleSave() {
    try {
      const response = await fetch("/api/save", {
        method: "POST",
      });

      if (!response.ok) {
        throw new Error("Save failed");
      }
    } catch (error) {
      console.error("Unable to save:", error);
    }
  }

  return (
    <button onClick={handleSave}>
      Save
    </button>
  );
}
```

Use local error handling for operations that occur outside React's rendering lifecycle.

# 🗁 Logging and Monitoring Errors

Handling errors in the UI is only one part of a reliable error-management strategy.

Applications also need to record failures so developers can investigate and resolve them.

Useful error information includes:

* Error message.
* Error stack trace.
* Timestamp.
* Request or trace identifier.
* Route or operation.
* Environment.
* Relevant non-sensitive contextual information.

Next.js provides an optional `instrumentation.ts` file for registering server-side instrumentation.

For example, an application can use instrumentation to initialize monitoring tools.

External services such as Sentry or other observability platforms can help collect and analyze errors.

**Important practices:**

* Log detailed technical errors on the server.
* Show safe, understandable messages to users.
* Avoid logging passwords, access tokens, or sensitive personal information.
* Use structured logging in production.
* Monitor recurring failures.
* Track error rates and response times.
* Include correlation identifiers when tracing distributed requests.

# 🗁 Security Considerations

Error responses can accidentally reveal sensitive application information.

Avoid exposing:

* Database connection strings.
* API credentials.
* Internal server paths.
* SQL queries.
* Stack traces.
* Authentication tokens.
* Private infrastructure details.

**Avoid exposing raw errors to users:**

```tsx
catch (error) {
  return NextResponse.json(
    {
      message: String(error),
    },
    {
      status: 500,
    }
  );
}
```

This may reveal internal implementation details.

**Prefer controlled responses:**

```tsx
catch (error) {
  console.error("Internal API error:", error);

  return NextResponse.json(
    {
      message: "An unexpected error occurred.",
    },
    {
      status: 500,
    }
  );
}
```

Keep detailed diagnostic information in protected server-side logs.

# 🗁 Common Error Handling Mistakes

**Ignoring HTTP error statuses**

`fetch()` does not automatically throw for unsuccessful HTTP responses.

Check `response.ok`.

**Using error.tsx for expected validation errors**

Expected validation failures should generally be returned as structured form or application state.

**Assuming error boundaries catch everything**

Errors from event handlers and arbitrary asynchronous callbacks require explicit handling.

**Exposing technical error messages**

Users should receive useful messages without seeing internal implementation details.

**Using notFound() for every failure**

A missing resource is different from a database outage or an unexpected server exception.

Use the appropriate mechanism.

**Forgetting the global error boundary**

The root `error.tsx` cannot catch errors from the root layout itself.

Use `global-error.tsx` for that purpose.

**Retrying permanent failures indefinitely**

A retry button is useful for temporary failures, but permanent validation or authorization failures need different recovery paths.

# 🗁 Best Practices

* Distinguish expected errors from unexpected exceptions.
* Use `try/catch` around operations that need local recovery.
* Check HTTP response statuses.
* Use `error.tsx` for route-level rendering failures.
* Use `global-error.tsx` for root layout failures.
* Use `notFound()` for missing resources.
* Return structured state for expected Server Action errors.
* Return meaningful HTTP status codes from Route Handlers.
* Enforce authorization on the server.
* Use error boundaries to isolate client rendering failures.
* Log technical details securely.
* Display understandable error messages.
* Avoid exposing internal implementation details.
* Provide useful recovery actions where appropriate.

# 🗁 Practical Exercises

**Exercise: API Error Handling**

* Create a product fetching function.
* Handle unsuccessful HTTP responses.
* Add `try/catch`.
* Return or throw appropriate errors.

**Exercise: Route Error Boundary**

* Create a products route.
* Add an `error.tsx` file.
* Simulate an unexpected rendering error.
* Add a retry button using `reset()`.

**Exercise: Global Error Boundary**

* Create `global-error.tsx`.
* Implement a fallback interface.
* Add a recovery button.
* Verify that the component includes its own HTML document structure.

**Exercise: Missing Resources**

* Create a dynamic product route.
* Retrieve a product using its ID.
* Call `notFound()` when the record does not exist.
* Add a custom `not-found.tsx`.

**Exercise: Form Validation Errors**

* Create a Server Action.
* Validate submitted form data.
* Return structured validation messages.
* Display the messages using `useActionState()`.

**Exercise: Route Handler Errors**

* Create a GET Route Handler.
* Handle database failures.
* Return meaningful HTTP status codes.
* Avoid exposing internal exception details.

**Exercise: Error Monitoring**

* Add structured server-side logging.
* Record error context.
* Avoid logging sensitive information.
* Design an error monitoring strategy.

# 🗁 Key Takeaways

* Error handling is essential for reliable Next.js applications.
* Expected errors should be handled explicitly.
* Unexpected rendering errors can be handled using error boundaries.
* `error.tsx` creates a route-segment error boundary.
* `global-error.tsx` handles root layout failures.
* `reset()` attempts to retry a failed rendering operation.
* `notFound()` handles missing resources.
* Server Actions can return structured validation errors.
* Route Handlers should return meaningful HTTP status codes.
* React Error Boundaries do not catch every asynchronous or event-handler error.
* Error monitoring helps developers diagnose production failures.
* Technical details should be logged securely rather than exposed to users.
