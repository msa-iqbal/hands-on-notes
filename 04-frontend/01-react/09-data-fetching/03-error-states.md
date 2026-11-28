# Error States in React

Error handling is an essential part of building reliable React applications.

Frontend applications depend on external systems such as APIs, databases accessed through backend services, authentication providers, and third-party services. These systems can fail for many reasons.

Examples include:

* Network connectivity problems.
* Server errors.
* Invalid API responses.
* Authentication failures.
* Authorization failures.
* Missing resources.
* Invalid user input.
* Request timeouts.
* Unexpected application errors.

An error state represents a situation in which an operation cannot complete successfully.

A good error-handling strategy helps users understand what happened, recover when possible, and continue using the application.

# 🗁 Understanding Error States

Consider a React component that retrieves products from an API.

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    async function fetchProducts() {
      const response = await fetch(
        "https://api.example.com/products"
      );

      const data = await response.json();

      setProducts(data);
    }

    fetchProducts();
  }, []);

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

This implementation assumes that:

* The network request always succeeds.
* The server always returns a valid response.
* The response always contains the expected data.
* The response body can always be parsed.

Real applications cannot make these assumptions.

If the API is unavailable, the request may fail. If the server returns an error response, the component may still attempt to process it as successful data.

Error handling makes these situations manageable.

# 🗁 Common Types of Errors

Understanding the source of an error helps determine how the application should respond.

**Network errors**

Occur when the browser cannot complete a request because of connectivity problems, DNS failures, connection errors, or similar issues.

**HTTP errors**

Occur when the server returns an unsuccessful HTTP status.

Common examples:

| Status | Meaning |
| --- | --- |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 408 | Request Timeout |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

**Application errors**

Occur when frontend code encounters an unexpected condition, such as accessing a missing property or processing an invalid data structure.

**Validation errors**

Occur when submitted information does not satisfy the application's validation rules.

**Authentication errors**

Occur when the user cannot be authenticated, for example because credentials are invalid or a session has expired.

**Authorization errors**

Occur when an authenticated user does not have permission to perform an operation.

# 🗁 Understanding Fetch Error Handling

The browser's `fetch()` API rejects its Promise for certain request failures, such as network errors and aborted requests.

However, it does not automatically reject the Promise for HTTP error statuses.

For example, a `404` response still resolves to a `Response` object.

Therefore, check `response.ok` explicitly.

```javascript
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  if (!response.ok) {
    throw new Error(
      `HTTP error: ${response.status}`
    );
  }

  return response.json();
}
```

The `response.ok` property is `true` for HTTP statuses from 200 through 299.

If the response is unsuccessful, throwing an error transfers control to the caller's error-handling logic.

# 🗁 Handling Errors with try...catch

JavaScript provides `try...catch` for handling exceptions.

Example:

```javascript
async function fetchProducts() {
  try {
    const response = await fetch(
      "https://api.example.com/products"
    );

    if (!response.ok) {
      throw new Error(
        `Request failed: ${response.status}`
      );
    }

    const products = await response.json();

    console.log(products);
  } catch (error) {
    console.error("Unable to fetch products:", error);
  }
}
```

The `try` block contains operations that may fail.

The `catch` block handles errors thrown by those operations.

For asynchronous operations, `await` allows rejected Promises to be handled by the surrounding `try...catch`.

# 🗁 Managing Error State with useState

React's `useState` Hook can store an error message or error object.

Example:

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchProducts() {
      try {
        const response = await fetch(
          "https://api.example.com/products"
        );

        if (!response.ok) {
          throw new Error("Unable to load products");
        }

        const data = await response.json();

        setProducts(data);
      } catch (error) {
        setError(error.message);
      }
    }

    fetchProducts();
  }, []);

  if (error) {
    return <p>Error: {error}</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

The component stores the error message and displays it when a request fails.

However, this example does not distinguish between loading, success, and error states.

A more complete implementation handles all three.

# 🗁 Managing Loading, Error, and Success States

A common approach is to maintain separate state variables for request status and data.

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchProducts() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          "https://fakestoreapi.com/products"
        );

        if (!response.ok) {
          throw new Error(
            `Request failed: ${response.status}`
          );
        }

        const data = await response.json();

        setProducts(data);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    }

    fetchProducts();
  }, []);

  if (loading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>Unable to load products: {error}</p>;
  }

  if (products.length === 0) {
    return <p>No products available.</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

This component supports four UI conditions:

| Condition | Display |
| --- | --- |
| Loading | Loading message |
| Error | Error message |
| Empty | No products available |
| Success | Product list |

Separating these conditions makes the application easier to maintain.

# 🗁 Using a Request Status Variable

For more complex request logic, separate Boolean variables can become difficult to manage.

For example:

```jsx
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);
const [success, setSuccess] = useState(false);
```

These variables can accidentally represent contradictory states.

An alternative is to use a single status value.

```jsx
const [status, setStatus] = useState("idle");
```

Possible values:

```text
idle
loading
success
error
```

Example:

```jsx
import { useEffect, useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [status, setStatus] = useState("loading");
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchProducts() {
      try {
        setStatus("loading");
        setError(null);

        const response = await fetch(
          "https://fakestoreapi.com/products"
        );

        if (!response.ok) {
          throw new Error("Unable to fetch products");
        }

        const data = await response.json();

        setProducts(data);
        setStatus("success");
      } catch (error) {
        setError(error.message);
        setStatus("error");
      }
    }

    fetchProducts();
  }, []);

  if (status === "loading") {
    return <p>Loading products...</p>;
  }

  if (status === "error") {
    return <p>Error: {error}</p>;
  }

  if (status === "success" && products.length === 0) {
    return <p>No products found.</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.title}</li>
      ))}
    </ul>
  );
}
```

A single status variable makes the request lifecycle easier to reason about.

For larger workflows with many possible transitions, a reducer or state machine can provide even stronger guarantees.

# 🗁 Creating Reusable Error Components

Applications often display similar error messages in different places.

Instead of repeating the same markup, create a reusable component.

```jsx
function ErrorMessage({ message }) {
  return (
    <div className="error-message" role="alert">
      <h3>Something went wrong</h3>
      <p>{message}</p>
    </div>
  );
}

export default ErrorMessage;
```

CSS:

```css
.error-message {
  padding: 16px;
  border: 1px solid #dc2626;
  border-radius: 8px;
  background: #fef2f2;
  color: #991b1b;
}
```

Usage:

```jsx
function ProductPage({ error }) {
  if (error) {
    return <ErrorMessage message={error} />;
  }

  return <ProductList />;
}
```

Reusable error components provide consistent presentation and simplify maintenance.

# 🗁 Handling Different HTTP Status Codes

Not all HTTP errors should produce the same user experience.

For example:

* A `401` may require authentication.
* A `403` indicates insufficient permission.
* A `404` means the requested resource was not found.
* A `429` indicates rate limiting.
* A `500` indicates a server-side failure.

You can inspect the response status and handle different cases.

```javascript
async function getUser(id) {
  const response = await fetch(
    `https://api.example.com/users/${id}`
  );

  if (response.status === 401) {
    throw new Error("Please sign in to continue");
  }

  if (response.status === 403) {
    throw new Error("You do not have permission");
  }

  if (response.status === 404) {
    throw new Error("User not found");
  }

  if (!response.ok) {
    throw new Error("Unable to retrieve user");
  }

  return response.json();
}
```

For larger applications, you can create a centralized HTTP client that converts server responses into consistent application errors.

# 🗁 Creating Custom Error Classes

JavaScript allows developers to define custom error classes.

This is useful when different parts of an application need to identify specific error types.

Example:

```javascript
class ApiError extends Error {
  constructor(message, status) {
    super(message);

    this.name = "ApiError";
    this.status = status;
  }
}
```

Use it in an API service:

```javascript
async function getProducts() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  if (!response.ok) {
    throw new ApiError(
      "Unable to retrieve products",
      response.status
    );
  }

  return response.json();
}
```

Handle it:

```javascript
try {
  const products = await getProducts();

  console.log(products);
} catch (error) {
  if (error instanceof ApiError) {
    console.error("API status:", error.status);
  } else {
    console.error("Unexpected error:", error);
  }
}
```

Custom errors help distinguish API failures from other application errors.

# 🗁 Retry Mechanisms

Some failures are temporary.

For example:

* A server may be temporarily unavailable.
* A network connection may be interrupted.
* A request may receive a temporary rate-limit response.

A retry mechanism attempts an operation again after a failure.

Example:

```javascript
async function fetchWithRetry(url, retries = 3) {
  let lastError;

  for (let attempt = 0; attempt < retries; attempt++) {
    try {
      const response = await fetch(url);

      if (!response.ok) {
        throw new Error(
          `HTTP error: ${response.status}`
        );
      }

      return await response.json();
    } catch (error) {
      lastError = error;

      if (attempt === retries - 1) {
        break;
      }

      const delay = 1000 * 2 ** attempt;

      await new Promise((resolve) => {
        setTimeout(resolve, delay);
      });
    }
  }

  throw lastError;
}
```

This implementation uses exponential backoff:

| Attempt | Delay |
| --- | --- |
| First retry | 1 second |
| Second retry | 2 seconds |
| Third retry | 4 seconds |

A production retry strategy should distinguish between retryable and non-retryable errors.

For example, repeatedly retrying a `400` validation error is generally pointless.

For `429` responses, respect the server's `Retry-After` header when provided.

Also consider request idempotency before retrying operations that create payments, orders, or other important resources.

# 🗁 Handling Request Timeouts

A request may take too long to complete.

The `AbortController` API can cancel a request after a specified duration.

Example:

```javascript
async function fetchWithTimeout(url, timeout = 5000) {
  const controller = new AbortController();

  const timeoutId = setTimeout(() => {
    controller.abort();
  }, timeout);

  try {
    const response = await fetch(url, {
      signal: controller.signal,
    });

    if (!response.ok) {
      throw new Error(
        `HTTP error: ${response.status}`
      );
    }

    return await response.json();
  } catch (error) {
    if (error.name === "AbortError") {
      throw new Error("Request timed out or was cancelled");
    }

    throw error;
  } finally {
    clearTimeout(timeoutId);
  }
}
```

The request is aborted when the timeout expires.

The same abort mechanism can also be used for user-triggered cancellation or Effect cleanup.

# 🗁 Handling Errors in Event Handlers

Some errors occur during user interactions rather than initial data fetching.

For example, a user may submit a form and the backend may reject the operation.

```jsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState(null);

  async function handleSubmit(event) {
    event.preventDefault();

    try {
      setError(null);

      const response = await fetch(
        "https://api.example.com/login",
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({
            email,
            password,
          }),
        }
      );

      if (!response.ok) {
        throw new Error("Invalid login credentials");
      }

      console.log("Login successful");
    } catch (error) {
      setError(error.message);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        placeholder="Email"
      />

      <input
        type="password"
        value={password}
        onChange={(event) => setPassword(event.target.value)}
        placeholder="Password"
      />

      <button type="submit">Login</button>

      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

Event-handler errors should be handled explicitly.

React Error Boundaries do not automatically catch errors thrown by ordinary event handlers or asynchronous callbacks.

# 🗁 React Error Boundaries

Error Boundaries are React components that catch rendering errors in their descendant component trees.

They provide fallback UI when a child component throws an error during rendering or certain React lifecycle operations.

Example:

```jsx
import { Component } from "react";

class ErrorBoundary extends Component {
  constructor(props) {
    super(props);

    this.state = {
      hasError: false,
    };
  }

  static getDerivedStateFromError(error) {
    return {
      hasError: true,
    };
  }

  componentDidCatch(error, errorInfo) {
    console.error("Rendering error:", error);
    console.error("Component stack:", errorInfo.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong.</h2>;
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

Usage:

```jsx
import ErrorBoundary from "./ErrorBoundary";

function App() {
  return (
    <ErrorBoundary>
      <Dashboard />
    </ErrorBoundary>
  );
}
```

If a descendant component throws an error during rendering, the Error Boundary displays its fallback UI.

Important distinctions:

* Error Boundaries catch errors in descendant rendering.
* They do not automatically catch ordinary event-handler errors.
* They do not automatically catch errors from asynchronous callbacks such as `setTimeout`.
* They do not automatically catch server-side rendering errors in the same way as client rendering boundaries.

Error Boundaries protect UI rendering, while `try...catch` handles asynchronous operations and event-driven failures.

# 🗁 Resetting Error States

Sometimes users should be able to retry an operation after a failure.

A retry button can trigger the request again.

```jsx
import { useState } from "react";

function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  async function fetchProducts() {
    try {
      setLoading(true);
      setError(null);

      const response = await fetch(
        "https://fakestoreapi.com/products"
      );

      if (!response.ok) {
        throw new Error("Unable to fetch products");
      }

      const data = await response.json();

      setProducts(data);
    } catch (error) {
      setError(error.message);
    } finally {
      setLoading(false);
    }
  }

  return (
    <section>
      <button
        onClick={fetchProducts}
        disabled={loading}
      >
        {loading ? "Loading..." : "Retry"}
      </button>

      {error && <p role="alert">{error}</p>}

      {products.map((product) => (
        <p key={product.id}>{product.title}</p>
      ))}
    </section>
  );
}
```

The user can attempt the operation again without reloading the entire page.

# 🗁 Error Handling with TanStack Query

TanStack Query provides built-in error-state management for server-state requests.

Example:

```jsx
import { useQuery } from "@tanstack/react-query";

async function fetchProducts() {
  const response = await fetch(
    "https://fakestoreapi.com/products"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}

function ProductList() {
  const {
    data: products,
    isPending,
    isError,
    error,
    refetch,
    isFetching,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (isError) {
    return (
      <section>
        <p role="alert">{error.message}</p>

        <button onClick={() => refetch()}>
          Try Again
        </button>
      </section>
    );
  }

  return (
    <section>
      {isFetching && <p>Refreshing...</p>}

      {products.map((product) => (
        <p key={product.id}>{product.title}</p>
      ))}
    </section>
  );
}
```

TanStack Query provides:

* Error state.
* Error information.
* Retry configuration.
* Manual refetching.
* Background refetching.
* Cached data management.

The query function must still throw an error for unsuccessful HTTP responses because `fetch()` does not reject automatically for HTTP error statuses.

# 🗁 Error Reporting and Logging

Displaying an error message to the user is not always enough.

Developers also need information to investigate and resolve problems.

Useful information includes:

* Error message.
* Error type.
* Request endpoint.
* HTTP status code.
* Timestamp.
* Relevant application context.
* Stack trace, when available.

Example:

```javascript
function logError(error, context = {}) {
  console.error({
    message: error.message,
    name: error.name,
    context,
    timestamp: new Date().toISOString(),
  });
}
```

Usage:

```javascript
try {
  await getProducts();
} catch (error) {
  logError(error, {
    operation: "getProducts",
    endpoint: "/products",
  });
}
```

Production applications may integrate monitoring platforms such as Sentry or similar error-tracking services.

Avoid logging passwords, access tokens, session cookies, or other sensitive information.

# 🗁 User-Friendly Error Messages

Technical errors are useful for developers, but they are not always appropriate for users.

For example:

```text
TypeError: Failed to fetch
```

A more helpful user-facing message might be:

```text
We couldn't load your products.
Please check your connection and try again.
```

Good error messages should:

* Explain what happened.
* Avoid unnecessary technical details.
* Suggest an appropriate next step.
* Remain specific to the operation.
* Avoid exposing internal server information.

For developers, preserve detailed error information in logs and monitoring systems.

# 🗁 Common Error Handling Mistakes

**Ignoring HTTP error statuses**

`fetch()` resolves for HTTP error responses, so check `response.ok`.

**Displaying technical errors directly**

Internal exception messages may confuse users or expose implementation details.

**Using one generic error for everything**

A validation error, permission error, and server failure require different responses.

**Forgetting to reset error state**

After a successful retry, an old error should not remain visible.

**Ignoring asynchronous errors**

Errors from event handlers and Promises need explicit handling.

**Assuming Error Boundaries catch everything**

They do not catch every asynchronous or event-driven error.

**Retrying every failed request**

Some errors are permanent and should not be retried automatically.

**Ignoring request cancellation**

An obsolete request may complete after a newer request and overwrite current data.

# 🗁 Best Practices

* Handle network failures and HTTP errors separately.
* Always check `response.ok`.
* Use `try...catch` for asynchronous operations.
* Maintain clear loading, success, and error states.
* Use meaningful user-facing messages.
* Create reusable error components.
* Use custom error classes when error categorization is useful.
* Implement retry strategies only for appropriate failures.
* Use exponential backoff for suitable transient failures.
* Support request cancellation where necessary.
* Use Error Boundaries for rendering failures.
* Add retry actions where recovery is possible.
* Log useful debugging information.
* Never expose sensitive information in error messages or logs.
* Consider TanStack Query for advanced server-state error handling.

# 🗁 Practical Exercises

**Exercise: Handle API Errors**

Create a product listing page that handles:

* Successful responses.
* HTTP `404` responses.
* HTTP `500` responses.
* Network failures.

Display an appropriate message for each condition.

**Exercise: Build a Reusable Error Component**

Create an `ErrorMessage` component.

Support:

* Error title.
* Error description.
* Optional retry button.

**Exercise: Build a Retry Mechanism**

Create a component that fetches products.

If the request fails, display a retry button that attempts the operation again.

**Exercise: Create Custom API Errors**

Create an `ApiError` class containing:

* Error message.
* HTTP status.
* Optional error code.

Use it in a reusable API service.

**Exercise: Implement Request Timeout**

Create a Fetch API utility that aborts requests after a configurable timeout.

Test successful requests and requests that exceed the timeout.

**Exercise: Create an Error Boundary**

Build an Error Boundary and test it with a component that intentionally throws an error during rendering.

Observe how the fallback UI behaves.

**Exercise: Integrate TanStack Query**

Implement a product page using TanStack Query.

Support:

* Loading.
* Error.
* Retry.
* Background refreshing.
* Successful data display.

# 🗁 Key Takeaways

* Error states represent failed or unsuccessful application operations.
* Errors can originate from networks, HTTP responses, validation, authentication, authorization, and application code.
* Fetch API requests require explicit HTTP status checking.
* `try...catch` handles rejected Promises and thrown errors.
* React state can represent request errors.
* A single request status can simplify state management.
* Custom error classes help categorize failures.
* Retry mechanisms can recover from temporary failures.
* `AbortController` supports request cancellation and timeout handling.
* Error Boundaries catch descendant rendering errors.
* TanStack Query provides built-in server-state error management.
* User-facing messages should be clear and actionable.
* Logging helps developers diagnose production failures.

Reliable error handling is essential for applications that behave predictably even when external services, network connections, or application operations fail.
