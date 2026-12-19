# Fetch Error Handling

Fetch error handling is the process of detecting, managing, and recovering from errors that occur during HTTP communication.

The Fetch API uses Promises to handle asynchronous requests. However, not every unsuccessful request causes the Fetch Promise to reject.

For example:

* A network failure normally rejects the Fetch Promise.
* A CORS failure normally rejects the Fetch Promise.
* An aborted request rejects the Fetch Promise.
* A `404 Not Found` response normally fulfills the Fetch Promise.
* A `500 Internal Server Error` response normally fulfills the Fetch Promise.
* Invalid JSON causes the response parsing Promise to reject.

Understanding these differences is essential for building reliable frontend applications.

# 🗁 Types of Fetch Errors

Fetch errors can be divided into several categories.

| Error category | Example | Behavior |
| --- | --- | --- |
| Network errors | DNS failure, connection failure | Fetch Promise rejects |
| HTTP errors | 400, 404, 500 | Fetch Promise normally fulfills |
| CORS errors | Server does not permit the origin | Fetch Promise rejects |
| Abort errors | Request cancelled | Fetch Promise rejects |
| Timeout errors | Timeout signal expires | Fetch Promise rejects |
| Parsing errors | Invalid JSON response | Body parsing Promise rejects |
| Application errors | Unexpected response structure | Application-defined error |

Each category requires appropriate handling.

# 🗁 Network Errors

Network errors occur when the browser cannot successfully complete the request.

Possible causes include:

* No network connection.
* DNS resolution failure.
* Server unavailable.
* Connection refused.
* TLS connection failure.
* Browser-enforced CORS restrictions.

Example:

```javascript
try {
  const response = await fetch("/api/users");

  console.log(response);
} catch (error) {
  console.error("Network request failed:", error);
}
```

The catch block handles rejected Fetch Promises.

Fetch does not always provide enough information to identify the exact underlying network failure. Browser security restrictions can also hide specific causes.

# 🗁 HTTP Errors

HTTP errors occur when the server returns an unsuccessful HTTP status code.

Common examples:

* `400 Bad Request`
* `401 Unauthorized`
* `403 Forbidden`
* `404 Not Found`
* `409 Conflict`
* `422 Unprocessable Content`
* `429 Too Many Requests`
* `500 Internal Server Error`
* `502 Bad Gateway`
* `503 Service Unavailable`

These responses normally do not reject the Fetch Promise.

Therefore, checking `response.ok` is necessary.

```javascript
async function getUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`);
  }

  return response.json();
}
```

Throwing an error converts an unsuccessful HTTP response into a rejected Promise that can be handled by `catch`.

# 🗁 Using try...catch

The `try...catch` statement handles errors from asynchronous operations when using `await`.

```javascript
async function getUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const users = await response.json();

    return users;
  } catch (error) {
    console.error("Unable to load users:", error);
  }
}

getUsers();
```

The `try` block contains operations that might fail.

The `catch` block handles rejected Promises and explicitly thrown errors.

# 🗁 Using Promise.catch()

You can also handle Fetch errors using Promise chaining.

```javascript
fetch("/api/users")
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    return response.json();
  })
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error("Request failed:", error);
  });
```

The `catch()` method handles errors propagated through the preceding Promise chain.

Both `async/await` and Promise chaining are valid approaches.

# 🗁 Handling JSON Parsing Errors

The `response.json()` method parses the response body as JSON.

It returns a Promise that rejects if the body cannot be parsed as valid JSON.

Example:

```javascript
async function getData() {
  try {
    const response = await fetch("/api/data");

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.error("Unable to process response:", error);
  }
}
```

Possible parsing problems include:

* Invalid JSON syntax.
* An empty response body when JSON is expected.
* A response containing HTML instead of JSON.
* A malformed JSON document.

Remember that `response.json()` does not automatically verify that the server returned the correct content type.

# 🗁 Checking Content-Type Before Parsing

You can inspect the response `Content-Type` header before attempting to parse JSON.

```javascript
async function getData() {
  const response = await fetch("/api/data");

  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`);
  }

  const contentType = response.headers.get("Content-Type");

  if (!contentType?.includes("application/json")) {
    throw new Error("Expected a JSON response");
  }

  return response.json();
}
```

This helps detect unexpected response formats.

However, some APIs use structured JSON media types such as `application/problem+json`. A more flexible check can account for the `+json` suffix.

```javascript
function isJsonContentType(contentType) {
  return /^application\/(?:[\w.-]+\+)?json(?:\s*;|$)/i.test(
    contentType ?? ""
  );
}
```

Usage:

```javascript
const contentType = response.headers.get("Content-Type");

if (!isJsonContentType(contentType)) {
  throw new Error("Expected a JSON response");
}
```

# 🗁 Handling Abort Errors

An AbortController can cancel a Fetch request.

When cancellation occurs, the Fetch Promise normally rejects with an `AbortError` DOMException when using the default abort reason.

```javascript
async function getUsers() {
  const controller = new AbortController();

  try {
    const response = await fetch("/api/users", {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Request cancelled");
      return null;
    }

    throw error;
  }
}
```

Handling cancellation separately prevents expected cancellation from being treated as an ordinary application failure.

Custom abort reasons may produce different rejection values, so avoid assuming every cancellation always has the same error name.

# 🗁 Handling Timeout Errors

`AbortSignal.timeout()` creates a signal that automatically aborts after a specified duration.

```javascript
async function getUsers() {
  try {
    const response = await fetch("/api/users", {
      signal: AbortSignal.timeout(5000)
    });

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    if (error.name === "TimeoutError") {
      console.error("Request timed out");
      return null;
    }

    throw error;
  }
}
```

A timeout rejection normally contains a `TimeoutError` DOMException.

# 🗁 Handling CORS Errors

Cross-Origin Resource Sharing (CORS) controls whether a browser allows JavaScript to access resources from another origin.

Example:

```javascript
fetch("https://api.example.com/users")
  .then((response) => response.json())
  .catch((error) => {
    console.error("Request failed:", error);
  });
```

If the server does not permit the requesting origin, the browser blocks access to the response.

CORS failures generally appear to JavaScript as network errors.

The browser's developer console often provides more detailed diagnostic information.

CORS configuration must be corrected on the server. Adding arbitrary request headers in frontend JavaScript does not bypass CORS restrictions.

# 🗁 Understanding Error Propagation

Errors propagate through Promise chains until they are handled.

Consider this example:

```javascript
async function loadUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Unable to retrieve users");
  }

  return response.json();
}

loadUsers()
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

The error can originate from:

* Fetch rejecting.
* The explicit `throw`.
* JSON parsing rejecting.

All these failures propagate to the final `catch()`.

# 🗁 Creating a Custom HTTP Error

JavaScript allows you to create custom error classes.

A custom HTTP error can preserve useful response information, such as status codes and response bodies.

```javascript
class HttpError extends Error {
  constructor(message, response, data = null) {
    super(message);

    this.name = "HttpError";
    this.status = response.status;
    this.statusText = response.statusText;
    this.url = response.url;
    this.data = data;
  }
}
```

You can use this class in a Fetch function:

```javascript
async function fetchJson(url, options = {}) {
  const response = await fetch(url, options);

  const contentType = response.headers.get("Content-Type");

  let data = null;

  if (response.status !== 204 && response.body !== null) {
    if (isJsonContentType(contentType)) {
      data = await response.json();
    } else {
      data = await response.text();
    }
  }

  if (!response.ok) {
    throw new HttpError(
      `HTTP Error: ${response.status}`,
      response,
      data
    );
  }

  return data;
}
```

Example:

```javascript
try {
  const users = await fetchJson("/api/users");

  console.log(users);
} catch (error) {
  if (error instanceof HttpError) {
    console.error("Status:", error.status);
    console.error("Response:", error.data);
  } else {
    console.error("Request failed:", error);
  }
}
```

This separates HTTP failures from other errors.

In this implementation, response parsing errors propagate separately rather than being converted into HttpError instances.

# 🗁 Handling API Error Responses

Many APIs return structured error information.

For example:

```json
{
  "error": "validation_failed",
  "message": "The supplied email address is invalid",
  "status": 422
}
```

You can parse and display this information.

```javascript
async function registerUser(user) {
  const response = await fetch("/api/register", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Accept": "application/json"
    },
    body: JSON.stringify(user)
  });

  const data = await response.json();

  if (!response.ok) {
    throw new Error(data.message || "Registration failed");
  }

  return data;
}
```

The server should provide meaningful error responses that help clients understand what went wrong.

Production applications should also handle cases where the error response itself is empty or contains invalid JSON.

# 🗁 Handling Empty Responses

Some successful HTTP responses do not contain a body.

A common example is `204 No Content`.

Calling `response.json()` on an empty response can cause a parsing error.

```javascript
async function deleteUser(id) {
  const response = await fetch(`/api/users/${id}`, {
    method: "DELETE"
  });

  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`);
  }

  if (response.status === 204) {
    return null;
  }

  return response.json();
}
```

Check whether the endpoint is expected to return content before parsing its body.

# 🗁 Retry Strategies

Some failures are temporary.

For example:

* Temporary network interruptions.
* `429 Too Many Requests`.
* `502 Bad Gateway`.
* `503 Service Unavailable`.
* `504 Gateway Timeout`.

A retry strategy attempts the request again after a failure.

However, retries should be designed carefully.

Do not blindly retry every HTTP error. For example, retrying a `400 Bad Request` without changing the request is unlikely to help.

A simple retry implementation:

```javascript
function delay(milliseconds) {
  return new Promise((resolve) => {
    setTimeout(resolve, milliseconds);
  });
}

async function fetchWithRetry(url, options = {}, retries = 3) {
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(url, options);

      if (response.ok) {
        return response;
      }

      const retryableStatuses = [429, 502, 503, 504];

      if (
        !retryableStatuses.includes(response.status) ||
        attempt === retries
      ) {
        throw new Error(`HTTP Error: ${response.status}`);
      }

    } catch (error) {
      if (attempt === retries) {
        throw error;
      }

      await delay(1000 * 2 ** attempt);
    }
  }
}
```

This example illustrates exponential backoff, but production implementations should also:

* Distinguish retryable HTTP failures from network failures.
* Respect the server's `Retry-After` header when applicable.
* Avoid retrying non-idempotent operations blindly.
* Apply a maximum retry duration.
* Respect cancellation signals.
* Avoid retrying permanent errors.

# 🗁 Idempotency and Safe Retries

An operation is idempotent when performing it multiple times has the same intended effect as performing it once.

HTTP methods such as GET, PUT, and DELETE are defined as idempotent in their intended semantics.

POST is not generally idempotent.

For example, retrying a payment request could create duplicate transactions if the server processes the first request but the client never receives its response.

For operations that need safe retries, APIs may support idempotency keys.

```javascript
const response = await fetch("/api/payments", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Idempotency-Key": "unique-operation-key"
  },
  body: JSON.stringify({
    amount: 100
  })
});
```

The server must implement idempotency-key handling for this mechanism to work.

# 🗁 Centralized Fetch Error Handling

In larger applications, repeating error-handling logic in every API function creates unnecessary duplication.

A reusable wrapper can centralize common behavior.

```javascript
async function apiRequest(url, options = {}) {
  try {
    const response = await fetch(url, options);

    if (!response.ok) {
      throw new Error(
        `HTTP Error: ${response.status} ${response.statusText}`
      );
    }

    if (response.status === 204) {
      return null;
    }

    return await response.json();

  } catch (error) {
    console.error("API request failed:", error);

    throw error;
  }
}
```

Usage:

```javascript
async function getUsers() {
  return apiRequest("/api/users");
}

async function createUser(user) {
  return apiRequest("/api/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(user)
  });
}
```

This implementation assumes successful responses contain JSON except for `204` responses. A more general API client should account for endpoints returning text, files, or other formats.

# 🗁 Practical Example: Complete Error Handling

The following example combines HTTP status validation, JSON parsing, timeout handling, and error propagation.

```javascript
async function fetchUsers() {
  try {
    const response = await fetch("/api/users", {
      method: "GET",
      headers: {
        Accept: "application/json"
      },
      signal: AbortSignal.timeout(5000)
    });

    if (!response.ok) {
      throw new Error(
        `HTTP Error: ${response.status}`
      );
    }

    const contentType = response.headers.get("Content-Type");

    if (!isJsonContentType(contentType)) {
      throw new Error("Invalid response content type");
    }

    const users = await response.json();

    return users;

  } catch (error) {
    if (error.name === "TimeoutError") {
      console.error("Request timed out");
    } else if (error.name === "AbortError") {
      console.error("Request was cancelled");
    } else if (error instanceof SyntaxError) {
      console.error("Invalid JSON response");
    } else {
      console.error("Unable to fetch users:", error);
    }

    throw error;
  }
}

function isJsonContentType(contentType) {
  return /^application\/(?:[\w.-]+\+)?json(?:\s*;|$)/i.test(
    contentType ?? ""
  );
}
```

This pattern provides a clear foundation for handling common Fetch failures.

# 🗁 Common Mistakes

* Assuming HTTP error statuses automatically reject Fetch.
* Forgetting to check `response.ok`.
* Treating every rejected Fetch Promise as a network connectivity problem.
* Assuming every response contains valid JSON.
* Parsing an empty response as JSON.
* Ignoring request cancellation errors.
* Retrying every failed request without considering its HTTP method.
* Retrying permanent client errors.
* Ignoring the server's `Retry-After` header.
* Swallowing errors without informing the calling function.
* Displaying internal server details or sensitive error information directly to users.

# 🗁 Best Practices

* Check `response.ok` for HTTP success.
* Use `try...catch` with `async/await`.
* Handle HTTP errors separately from network errors.
* Validate response formats before parsing when appropriate.
* Handle empty response bodies.
* Distinguish cancellation and timeout failures.
* Use custom error classes for structured error information.
* Implement retries only for appropriate failures.
* Use exponential backoff for retryable operations.
* Respect `Retry-After` when applicable.
* Consider idempotency before retrying state-changing operations.
* Propagate errors when the calling function needs to handle them.
* Log useful diagnostic information without exposing secrets.

# 🗁 Important Things to Remember

* Fetch does not reject its Promise for ordinary HTTP error statuses.
* `response.ok` identifies HTTP success responses.
* Network failures normally reject the Fetch Promise.
* JSON parsing can fail independently of the network request.
* AbortController supports request cancellation.
* `AbortSignal.timeout()` supports timeout-based cancellation.
* CORS failures are generally exposed as network errors to JavaScript.
* Retry strategies must account for HTTP status and operation semantics.
* Custom error classes help preserve HTTP response information.
* Centralized API clients reduce duplicated error-handling logic.

# 🗁 Related Topics

* Fetch API fundamentals.
* Request interface.
* Response interface.
* Headers interface.
* AbortController and AbortSignal.
* JavaScript Promises.
* Async/await.
* HTTP status codes.
* CORS.
* Idempotency and retry strategies.
