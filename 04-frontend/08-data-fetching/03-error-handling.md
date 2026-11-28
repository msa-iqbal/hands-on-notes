# Error Handling

Error handling is the process of detecting, managing, and responding to failures that occur during application execution.

Frontend applications interact with APIs, browser capabilities, authentication systems, databases through backend services, and third-party platforms. Any of these dependencies can fail.

A reliable frontend application should anticipate failures, communicate meaningful feedback, preserve recoverable data, and provide appropriate recovery mechanisms.

Error handling is not simply displaying an error message. It is an architectural concern that affects application reliability, user experience, debugging, security, and maintainability.

# 🗁 Understanding Frontend Errors

Frontend errors can originate from several sources.

**Network errors**

Occur when the browser cannot establish or maintain communication with a server.

Examples:

* Internet connection failure.
* DNS resolution failure.
* Connection timeout.
* Server unreachable.
* Request aborted.

**HTTP errors**

Occur when a server responds with an unsuccessful HTTP status code.

Examples:

* `400 Bad Request`
* `401 Unauthorized`
* `403 Forbidden`
* `404 Not Found`
* `409 Conflict`
* `422 Unprocessable Content`
* `429 Too Many Requests`
* `500 Internal Server Error`
* `503 Service Unavailable`

**Application errors**

Occur when application logic encounters an unexpected condition.

Examples:

* Invalid state transitions.
* Missing required data.
* Unexpected null values.
* Failed business rules.
* Incorrect assumptions about API responses.

**Validation errors**

Occur when user input does not satisfy expected constraints.

Examples:

* Invalid email address.
* Missing required fields.
* Password does not meet requirements.
* Invalid file format.

**Rendering errors**

Occur when a component fails during rendering or lifecycle processing.

Examples:

* Accessing properties of `undefined`.
* Invalid component assumptions.
* Unexpected rendering exceptions.

**Authentication and authorization errors**

Occur when a user cannot authenticate or does not have permission to perform an operation.

Examples:

* Expired session.
* Invalid credentials.
* Insufficient permissions.
* Missing authentication token.

# 🗁 Understanding the Error Handling Lifecycle

A typical error-handling workflow looks like this:

```text
Application Operation
        |
        v
   Execute Request
        |
        v
  Request Successful?
       / \
     Yes  No
      |    |
      v    v
 Process  Identify
  Data     Error
             |
             v
       Classify Error
             |
             v
       Handle Error
             |
       +-----+------+
       |            |
       v            v
    Recover       Report
       |            |
       v            v
   Update UI    Log Details
```

A good error-handling system separates error detection, classification, recovery, user feedback, and diagnostics.

# 🗁 Understanding JavaScript Errors

JavaScript provides the built-in `Error` object for representing runtime failures.

```ts
const error = new Error("Something went wrong");

console.log(error.message);
console.log(error.name);
console.log(error.stack);
```

Important properties:

| Property | Description |
| --- | --- |
| `name` | Error type or name |
| `message` | Human-readable error message |
| `stack` | Stack trace showing where the error originated |

Throw an error:

```ts
function divide(a: number, b: number): number {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }

  return a / b;
}
```

Handle it:

```ts
try {
  const result = divide(10, 0);

  console.log(result);
} catch (error) {
  console.error(error);
}
```

The `throw` statement interrupts normal execution and transfers control to the nearest matching error handler.

# 🗁 Understanding try, catch, and finally

JavaScript uses `try`, `catch`, and `finally` to manage exceptions.

```ts
try {
  // Code that may throw an error.
} catch (error) {
  // Handle the error.
} finally {
  // Cleanup code.
}
```

**try**

Contains operations that may fail.

**catch**

Executes when an exception is thrown inside the corresponding `try` block.

**finally**

Executes after the `try` and `catch` processing, whether the operation succeeds or fails.

Example:

```ts
async function fetchUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Unable to fetch users");
    }

    return await response.json();
  } catch (error) {
    console.error("Request failed:", error);

    throw error;
  } finally {
    console.log("Request completed");
  }
}
```

The example rethrows the error after logging it. This allows the calling function to decide how to handle the failure.

Do not swallow errors accidentally.

# 🗁 Handling Fetch API Errors

The Fetch API distinguishes between network-level failures and HTTP-level failures.

A network failure usually rejects the Fetch Promise.

An HTTP response such as `404` or `500` normally resolves the Promise successfully with a `Response` object.

Incorrect:

```ts
try {
  const response = await fetch("/api/users");

  const users = await response.json();

  console.log(users);
} catch (error) {
  console.error(error);
}
```

This does not detect ordinary HTTP error responses.

Correct:

```ts
try {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const users = await response.json();

  console.log(users);
} catch (error) {
  console.error(error);
}
```

Always inspect the response status before treating the result as successful.

# 🗁 Understanding HTTP Status Codes

HTTP status codes help identify the result of a request.

| Status | Meaning | Typical frontend response |
| --- | --- | --- |
| `200` | OK | Process returned data |
| `201` | Created | Show successful creation |
| `204` | No Content | Handle an empty response |
| `400` | Bad Request | Show request-related feedback |
| `401` | Unauthorized | Request authentication |
| `403` | Forbidden | Show permission-related feedback |
| `404` | Not Found | Show missing-resource feedback |
| `409` | Conflict | Explain conflicting data |
| `422` | Unprocessable Content | Display validation feedback |
| `429` | Too Many Requests | Respect retry guidance |
| `500` | Internal Server Error | Show a general failure message |
| `502` | Bad Gateway | Indicate temporary service failure |
| `503` | Service Unavailable | Suggest retrying later |
| `504` | Gateway Timeout | Indicate that the server took too long |

Status codes provide useful context, but their exact interpretation should follow the backend API contract.

# 🗁 Creating Custom Error Classes

Large applications benefit from structured errors instead of generic error messages.

Create an HTTP error class:

```ts
export class HttpError extends Error {
  constructor(
    message: string,
    public status: number,
    public details?: unknown,
  ) {
    super(message);

    this.name = "HttpError";
  }
}
```

Use it when a request fails:

```ts
async function getUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new HttpError(
      "Unable to retrieve users",
      response.status,
    );
  }

  return response.json();
}
```

Now the calling code can inspect the status:

```ts
try {
  const users = await getUsers();

  console.log(users);
} catch (error) {
  if (error instanceof HttpError) {
    console.error("HTTP status:", error.status);
  } else {
    console.error("Unexpected error:", error);
  }
}
```

Custom error classes make error handling more predictable.

# 🗁 Building an Application Error Model

A frontend application may encounter several categories of errors.

Instead of scattering error checks throughout the application, define a consistent model.

```ts
export type AppErrorCode =
  | "NETWORK_ERROR"
  | "HTTP_ERROR"
  | "VALIDATION_ERROR"
  | "AUTHENTICATION_ERROR"
  | "AUTHORIZATION_ERROR"
  | "UNKNOWN_ERROR";

export interface AppError {
  code: AppErrorCode;
  message: string;
  status?: number;
  details?: unknown;
}
```

This model separates the error category from its display message.

For example:

```ts
const error: AppError = {
  code: "NETWORK_ERROR",
  message: "Unable to connect to the server",
};
```

An application can use the error code for behavior and the message for user feedback.

# 🗁 Creating an API Error Handler

A reusable error handler can convert different failures into a consistent application format.

```ts
import { HttpError } from "./http-error";

export function normalizeError(error: unknown): AppError {
  if (error instanceof HttpError) {
    if (error.status === 401) {
      return {
        code: "AUTHENTICATION_ERROR",
        message: "Please sign in again.",
        status: error.status,
        details: error.details,
      };
    }

    if (error.status === 403) {
      return {
        code: "AUTHORIZATION_ERROR",
        message: "You do not have permission to perform this action.",
        status: error.status,
      };
    }

    return {
      code: "HTTP_ERROR",
      message: error.message,
      status: error.status,
      details: error.details,
    };
  }

  if (
    error instanceof Error &&
    error.name === "AbortError"
  ) {
    return {
      code: "UNKNOWN_ERROR",
      message: "The request was cancelled.",
    };
  }

  if (error instanceof TypeError) {
    return {
      code: "NETWORK_ERROR",
      message: "Unable to communicate with the server.",
    };
  }

  return {
    code: "UNKNOWN_ERROR",
    message: "An unexpected error occurred.",
  };
}
```

This is a starting point rather than a universal classifier. Browser `TypeError` instances can represent different problems, including programming mistakes and malformed operations. Production systems should classify errors using the context of the operation instead of assuming every `TypeError` means a network failure.

# 🗁 Handling API Errors in React

React components should present errors in a way that users can understand.

```tsx
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
}

function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const response = await fetch("/api/users", {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Unable to load users");
        }

        const data: User[] = await response.json();

        setUsers(data);
        setError(null);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name === "AbortError"
        ) {
          return;
        }

        setError(
          error instanceof Error
            ? error.message
            : "An unexpected error occurred",
        );
      }
    }

    fetchUsers();

    return () => {
      controller.abort();
    };
  }, []);

  if (error) {
    return <p role="alert">{error}</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

The component handles the error locally because it belongs to the user-list operation.

For larger applications, reusable services and server-state libraries can centralize more of this behavior.

# 🗁 Displaying Error Messages

Error messages should be understandable, actionable, and appropriate to the situation.

Technical messages are useful for developers but often confusing for users.

Avoid:

```text
TypeError: Failed to fetch
```

Prefer:

```text
Unable to connect to the server. Please check your connection and try again.
```

Examples:

| Situation | User-facing message |
| --- | --- |
| Network failure | Unable to connect. Please try again. |
| Invalid credentials | Email or password is incorrect. |
| Expired session | Your session has expired. Please sign in again. |
| Missing resource | The requested item could not be found. |
| Validation failure | Please correct the highlighted fields. |
| Server failure | Something went wrong. Please try again later. |
| Permission failure | You do not have permission to access this resource. |

Do not expose internal stack traces, SQL errors, infrastructure details, or private server information to users.

# 🗁 Inline Error Messages

Inline errors appear close to the component or field where the problem occurred.

```tsx
function EmailField() {
  const [error, setError] = useState("");

  return (
    <div>
      <label htmlFor="email">Email address</label>

      <input
        id="email"
        type="email"
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "email-error" : undefined}
      />

      {error && (
        <p id="email-error" role="alert">
          {error}
        </p>
      )}
    </div>
  );
}
```

Inline errors are useful for:

* Form validation.
* Search failures.
* Individual data widgets.
* Field-specific backend errors.
* Local component operations.

They help users identify exactly where the problem occurred.

# 🗁 Error Notifications and Toast Messages

Some errors do not require a permanent message inside the page.

Toast notifications are useful for communicating temporary events.

Examples:

* Failed to save changes.
* Unable to delete the item.
* Network connection restored.
* Background synchronization failed.

A notification system should support:

* Clear messages.
* Appropriate visual severity.
* Accessible announcements.
* Predictable dismissal behavior.
* Persistence for important errors when necessary.

Do not rely exclusively on short-lived toast notifications for critical information that users must act upon.

# 🗁 Retry Mechanisms

A retry mechanism allows users or the application to repeat a failed operation.

Example:

```tsx
function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [error, setError] = useState<string | null>(null);

  async function fetchUsers() {
    setError(null);

    try {
      const response = await fetch("/api/users");

      if (!response.ok) {
        throw new Error("Unable to load users");
      }

      const data: User[] = await response.json();

      setUsers(data);
    } catch {
      setError("Unable to load users.");
    }
  }

  useEffect(() => {
    fetchUsers();
  }, []);

  if (error) {
    return (
      <div>
        <p role="alert">{error}</p>

        <button onClick={fetchUsers}>
          Try again
        </button>
      </div>
    );
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

A production implementation should also handle request cancellation and prevent overlapping retries.

# 🗁 Automatic Retry Strategies

Some temporary failures can be handled through automatic retries.

A common strategy is exponential backoff.

The delay increases after each unsuccessful attempt.

For example:

```text
Attempt 1: Immediate
Attempt 2: Wait 1 second
Attempt 3: Wait 2 seconds
Attempt 4: Wait 4 seconds
Attempt 5: Wait 8 seconds
```

A typical formula is:

\[
delay = \min(maxDelay,\ baseDelay \times 2^{attempt})
\]

Random jitter can be added to prevent many clients from retrying simultaneously.

A retry implementation:

```ts
function sleep(ms: number): Promise<void> {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function retry<T>(
  operation: () => Promise<T>,
  maxAttempts = 3,
): Promise<T> {
  let lastError: unknown;

  for (let attempt = 0; attempt < maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (attempt === maxAttempts - 1) {
        break;
      }

      const baseDelay = 1000 * 2 ** attempt;
      const jitter = Math.random() * 250;

      await sleep(baseDelay + jitter);
    }
  }

  throw lastError;
}
```

Usage:

```ts
const users = await retry(
  () => userService.getAll(),
  3,
);
```

This basic helper retries every thrown error. Production retry logic should be more selective.

Consider:

* Retry temporary network failures.
* Retry selected server errors where appropriate.
* Respect `Retry-After` for `429` and applicable `503` responses.
* Avoid retrying authentication or validation failures without changing the request.
* Avoid blindly retrying non-idempotent operations.
* Use bounded attempts and cancellation support.

# 🗁 Handling Validation Errors

Validation errors commonly originate from user input or backend business rules.

Consider an API response:

```json
{
  "message": "Validation failed",
  "errors": {
    "email": ["Email address is already registered"],
    "password": ["Password is too short"]
  }
}
```

The frontend can map these errors to form fields.

```ts
interface ValidationErrors {
  email?: string[];
  password?: string[];
}

interface ValidationResponse {
  message: string;
  errors: ValidationErrors;
}
```

A component can display them:

```tsx
function RegisterForm() {
  const [errors, setErrors] = useState<ValidationErrors>({});

  return (
    <form>
      <div>
        <input
          type="email"
          name="email"
          aria-invalid={Boolean(errors.email)}
        />

        {errors.email?.map((message) => (
          <p key={message} role="alert">
            {message}
          </p>
        ))}
      </div>

      <div>
        <input
          type="password"
          name="password"
          aria-invalid={Boolean(errors.password)}
        />

        {errors.password?.map((message) => (
          <p key={message} role="alert">
            {message}
          </p>
        ))}
      </div>
    </form>
  );
}
```

Client-side validation improves user experience, but the backend must independently validate all important input.

# 🗁 Handling Authentication Errors

Authentication errors should be handled consistently.

A `401 Unauthorized` response generally means valid authentication credentials are missing or not accepted.

Possible frontend responses include:

* Redirecting the user to sign in.
* Refreshing an expired session when supported.
* Clearing invalid client-side authentication state.
* Displaying a session-expired message.

A `403 Forbidden` response usually means the server understood the request but refuses to authorize the operation.

The frontend should not treat every `403` as an expired session.

Example:

```ts
async function fetchProfile() {
  const response = await fetch("/api/profile", {
    credentials: "include",
  });

  if (response.status === 401) {
    window.location.assign("/login");
    return null;
  }

  if (response.status === 403) {
    throw new Error("You do not have permission to access this profile");
  }

  if (!response.ok) {
    throw new Error("Unable to load profile");
  }

  return response.json();
}
```

The backend remains responsible for enforcing authentication and authorization. Frontend route protection alone is not a security boundary.

# 🗁 Handling Request Cancellation

An aborted request is not necessarily an application failure.

For example, a user may navigate away while a request is running.

```ts
const controller = new AbortController();

try {
  const response = await fetch("/api/users", {
    signal: controller.signal,
  });

  if (!response.ok) {
    throw new Error("Unable to fetch users");
  }

  const users = await response.json();

  console.log(users);
} catch (error) {
  if (
    error instanceof Error &&
    error.name === "AbortError"
  ) {
    console.log("Request cancelled");
  } else {
    console.error(error);
  }
}
```

Cancellation should usually be treated separately from an unexpected failure.

Do not show an alarming error notification every time a component intentionally cancels an obsolete request.

# 🗁 Handling Rendering Errors with Error Boundaries

React Error Boundaries catch errors that occur while rendering descendant components and during supported lifecycle processing.

They provide a way to display fallback UI instead of allowing a rendering failure to break the entire component tree.

Example:

```tsx
import React from "react";

interface ErrorBoundaryState {
  hasError: boolean;
}

class ErrorBoundary extends React.Component<
  React.PropsWithChildren,
  ErrorBoundaryState
> {
  state: ErrorBoundaryState = {
    hasError: false,
  };

  static getDerivedStateFromError(): ErrorBoundaryState {
    return {
      hasError: true,
    };
  }

  componentDidCatch(
    error: Error,
    info: React.ErrorInfo,
  ) {
    console.error("Rendering error:", error, info);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>Something went wrong.</h2>
          <p>Please try refreshing the page.</p>
        </div>
      );
    }

    return this.props.children;
  }
}
```

Usage:

```tsx
function App() {
  return (
    <ErrorBoundary>
      <Dashboard />
    </ErrorBoundary>
  );
}
```

Error Boundaries do not automatically catch every error.

They do not generally catch:

* Event handler exceptions.
* Arbitrary asynchronous callback failures.
* Errors thrown in timers.
* Errors in the Error Boundary itself.
* Server-side rendering errors through the same client-side mechanism.

Asynchronous operations still need their own error-handling logic.

# 🗁 Error Handling with TanStack Query

TanStack Query exposes error information through query results.

```tsx
import { useQuery } from "@tanstack/react-query";

function Users() {
  const {
    data,
    error,
    isPending,
    isError,
  } = useQuery({
    queryKey: ["users"],
    queryFn: async () => {
      const response = await fetch("/api/users");

      if (!response.ok) {
        throw new Error("Unable to load users");
      }

      return response.json() as Promise<User[]>;
    },
  });

  if (isPending) {
    return <p>Loading users...</p>;
  }

  if (isError) {
    return (
      <div>
        <p role="alert">{error.message}</p>
      </div>
    );
  }

  return (
    <ul>
      {data.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

TanStack Query also supports:

* Configurable retry behavior.
* Error state management.
* Query reset mechanisms.
* Mutation error handling.
* Integration with React Error Boundaries.

For example, a query can be configured to avoid automatic retries:

```ts
const query = useQuery({
  queryKey: ["users"],
  queryFn: userService.getAll,
  retry: false,
});
```

This is useful when retries are inappropriate or should be controlled manually.

# 🗁 Logging and Monitoring Errors

Handling an error in the interface does not explain why it happened.

Production applications need error observability.

Useful diagnostic information includes:

* Error message.
* Error type.
* Stack trace.
* Request endpoint.
* HTTP status.
* Timestamp.
* Application version.
* Correlation or request ID.
* Relevant non-sensitive contextual information.

Example:

```ts
function logError(error: unknown) {
  console.error({
    timestamp: new Date().toISOString(),
    error,
  });
}
```

For production systems, dedicated monitoring tools can collect and organize errors.

Examples include:

* Sentry.
* Datadog.
* New Relic.
* OpenTelemetry-based observability platforms.

Avoid logging passwords, authentication tokens, session identifiers, private personal data, or other sensitive information.

# 🗁 Error Handling Architecture

A scalable frontend application should have clearly defined error-handling responsibilities.

Example structure:

```text
src/
├── errors/
│   ├── app-error.ts
│   ├── http-error.ts
│   ├── normalize-error.ts
│   └── error-logger.ts
├── services/
│   ├── api-client.ts
│   └── user-service.ts
├── components/
│   ├── ErrorMessage.tsx
│   ├── ErrorBoundary.tsx
│   └── RetryButton.tsx
└── features/
    └── users/
        ├── Users.tsx
        └── user-errors.ts
```

Responsibilities:

| Layer | Responsibility |
| --- | --- |
| API client | Detect HTTP and communication failures |
| Error classes | Represent structured errors |
| Error normalization | Convert failures into application categories |
| Feature services | Handle domain-specific error behavior |
| Components | Present user-friendly feedback |
| Error boundaries | Recover from supported rendering failures |
| Monitoring | Collect diagnostic information |

This structure avoids placing all error-handling logic inside individual components.

# 🗁 Common Error Handling Mistakes

**Ignoring HTTP status codes**

Fetch does not automatically reject ordinary unsuccessful HTTP responses.

**Using generic error messages everywhere**

Different failures require different recovery actions.

**Swallowing errors**

An empty `catch` block hides failures and makes debugging difficult.

**Exposing technical details to users**

Stack traces and internal server messages should not be displayed as ordinary feedback.

**Treating cancellation as a failure**

Intentional cancellation should be handled separately.

**Retrying every request indefinitely**

Retries must be bounded and based on failure type and operation semantics.

**Treating all authentication failures equally**

A `401` and a `403` generally represent different conditions.

**Relying exclusively on frontend validation**

The backend must independently validate important input.

**Using Error Boundaries for every asynchronous failure**

Error Boundaries do not replace `try/catch` around asynchronous operations.

**Logging sensitive information**

Diagnostic systems must avoid exposing secrets and private data.

# 🗁 Best Practices

* Classify errors by source and purpose.
* Use custom error classes for meaningful error information.
* Check HTTP response status codes.
* Normalize errors at appropriate architectural boundaries.
* Keep user-facing messages separate from technical diagnostics.
* Handle request cancellation independently.
* Provide retry mechanisms where recovery is safe.
* Use exponential backoff and bounded retries for suitable operations.
* Respect `Retry-After` when implementing relevant retry policies.
* Display validation errors near their corresponding fields.
* Distinguish authentication failures from authorization failures.
* Use Error Boundaries for rendering failures.
* Log useful diagnostic information without sensitive data.
* Centralize common error-handling behavior.
* Avoid swallowing unexpected exceptions.

# 🗁 Practical Exercises

**Exercise: Create custom error classes**

Implement:

* `HttpError`
* `ValidationError`
* `AuthenticationError`
* `NetworkError`

Each class should contain useful information for handling the failure.

**Exercise: Build an error normalization utility**

Create a function that converts different JavaScript errors into a consistent application error structure.

**Exercise: Handle API failures**

Build a user list that handles:

* Successful responses.
* HTTP `404`.
* HTTP `500`.
* Network failures.
* Request cancellation.

**Exercise: Implement retry behavior**

Create a retry utility with:

* Maximum attempt limits.
* Exponential backoff.
* Random jitter.
* Selective retry conditions.

**Exercise: Build a React Error Boundary**

Create a reusable Error Boundary with fallback UI and an error logging mechanism.

**Exercise: Integrate error monitoring**

Add an error-reporting service to a React application and verify that rendering failures and handled API failures are recorded appropriately.

# 🗁 Key Takeaways

* Error handling is essential for reliable frontend applications.
* Network, HTTP, validation, authentication, and rendering errors require different strategies.
* Fetch requires explicit HTTP status checking.
* Custom error classes provide structured error information.
* Error normalization creates consistent application behavior.
* User-facing messages should be understandable and actionable.
* Retry strategies should consider idempotency and temporary failures.
* Error Boundaries handle supported rendering failures, not every asynchronous exception.
* TanStack Query provides built-in query and mutation error states.
* Logging and monitoring help diagnose production failures.
* A centralized error-handling architecture improves maintainability and reliability.
