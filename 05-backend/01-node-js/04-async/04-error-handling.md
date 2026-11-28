# Node.js Asynchronous Error Handling

Error handling is an essential part of asynchronous programming in Node.js.

Asynchronous operations introduce additional failure scenarios because errors may occur after the original function has already returned.

Examples include:

* A file cannot be found.
* A database connection fails.
* An HTTP request times out.
* An external API returns an unsuccessful response.
* A Promise rejects.
* A background task fails.
* A stream emits an error.
* A child process exits unexpectedly.

Node.js provides several mechanisms for handling asynchronous errors, including callbacks, Promises, async/await, event emitters, and process-level error events.

Understanding these mechanisms helps build reliable backend applications.

# 🗁 Understanding Asynchronous Errors

A synchronous error occurs while the current JavaScript execution is running.

Example:

```javascript
function getUser() {
  throw new Error("User not found");
}

try {
  getUser();
} catch (error) {
  console.error(error.message);
}
```

The `try...catch` block handles the error because it occurs during the synchronous function call.

An asynchronous error can occur later, after the original function has returned.

Example:

```javascript
try {
  setTimeout(() => {
    throw new Error("Something went wrong");
  }, 1000);
} catch (error) {
  console.error(error.message);
}
```

The outer `try...catch` does not catch this error.

The timer callback executes later, outside the original synchronous execution.

This distinction is fundamental to asynchronous error handling.

# 🗁 Error-First Callbacks

Traditional Node.js callback APIs commonly use the error-first callback convention.

The first callback argument represents an error.

The second argument usually contains the successful result.

General structure:

```javascript
function operation(callback) {
  // Perform an asynchronous operation.

  callback(error, result);
}
```

Example using the filesystem:

```javascript
import { readFile } from "node:fs";

readFile("message.txt", "utf8", (error, data) => {
  if (error) {
    console.error("File reading failed:", error.message);
    return;
  }

  console.log(data);
});
```

The callback checks the error before accessing the result.

This is important because a failed operation may not provide a meaningful result.

# 🗁 Handling Callback Errors

Always handle errors passed to callbacks before using their results.

Example:

```javascript
import { readFile } from "node:fs";

readFile("users.json", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  try {
    const users = JSON.parse(data);

    console.log(users);
  } catch (parseError) {
    console.error(
      "Invalid JSON:",
      parseError.message
    );
  }
});
```

There are two separate failure possibilities:

* The filesystem operation may fail.
* The JSON parsing operation may fail.

The callback handles the asynchronous filesystem error, while the inner `try...catch` handles the synchronous parsing error.

# 🗁 Why try...catch Does Not Catch Callback Errors

A `try...catch` block only catches exceptions thrown during its synchronous execution, including exceptions thrown by functions called synchronously within it.

Example:

```javascript
try {
  readFile("message.txt", "utf8", (error, data) => {
    if (error) {
      throw error;
    }

    console.log(data);
  });
} catch (error) {
  console.error(error.message);
}
```

This does not reliably handle the error thrown inside the callback.

The callback runs asynchronously, after the outer `try` block has completed.

Correct approach:

```javascript
readFile("message.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error.message);
    return;
  }

  console.log(data);
});
```

Handle callback errors inside the callback itself or convert the operation into a Promise.

# 🗁 Promise Rejections

A Promise becomes rejected when an asynchronous operation fails or an error is thrown inside a Promise executor or handler.

Example:

```javascript
function getUser() {
  return Promise.reject(
    new Error("User not found")
  );
}

getUser().catch((error) => {
  console.error(error.message);
});
```

The `.catch()` method registers a rejection handler.

It receives the rejection reason.

Prefer rejecting with an `Error` object instead of arbitrary strings or values.

# 🗁 Catching Errors in Promise Chains

A `.catch()` handler can handle errors from earlier stages of a Promise chain.

Example:

```javascript
getUser()
  .then((user) => {
    return getOrders(user.id);
  })
  .then((orders) => {
    return getOrderDetails(orders[0].id);
  })
  .then((details) => {
    console.log(details);
  })
  .catch((error) => {
    console.error(
      "Request failed:",
      error.message
    );
  });
```

The final `.catch()` handles rejections from:

* `getUser()`.
* `getOrders()`.
* `getOrderDetails()`.
* Errors thrown inside any preceding `.then()` handler.

This is one of the main advantages of Promise chaining.

# 🗁 Error Propagation in Promise Chains

Errors propagate through a Promise chain until a rejection handler handles them.

Example:

```javascript
Promise.resolve("Start")
  .then(() => {
    throw new Error("Processing failed");
  })
  .then((result) => {
    console.log("This will not execute");
  })
  .catch((error) => {
    console.error(error.message);
  })
  .then(() => {
    console.log("Execution continued");
  });
```

Output:

```text
Processing failed
Execution continued
```

The thrown error rejects the Promise returned by the first `.then()`.

The next fulfillment handler is skipped.

The `.catch()` handles the rejection and returns normally, allowing the following `.then()` to execute.

# 🗁 Rethrowing Errors

Sometimes an error should be logged but still propagated to the caller.

Example:

```javascript
function getUser() {
  return fetchUserFromDatabase()
    .catch((error) => {
      console.error("Database error:", error);

      throw error;
    });
}
```

The error is logged and then rethrown.

The returned Promise remains rejected.

This allows higher-level application code to decide whether to retry, return an HTTP error, or perform another recovery action.

# 🗁 Recovering from Promise Errors

A rejection handler can recover from a failed operation by returning a normal value.

Example:

```javascript
getUser()
  .catch((error) => {
    console.error(error.message);

    return {
      id: null,
      name: "Guest",
    };
  })
  .then((user) => {
    console.log(user);
  });
```

The next handler receives the fallback object.

Use recovery only when the fallback represents a valid application behavior.

Silently replacing important failures with default values can hide defects.

# 🗁 Async/Await Error Handling

Async/await allows rejected Promises to be handled with `try...catch`.

Example:

```javascript
async function getUser() {
  throw new Error("User not found");
}

async function main() {
  try {
    const user = await getUser();

    console.log(user);
  } catch (error) {
    console.error(error.message);
  }
}

main();
```

When the awaited Promise rejects, JavaScript throws the rejection reason at the `await` expression.

The surrounding `catch` block handles it.

# 🗁 Handling Multiple Asynchronous Operations

A single `try...catch` block can handle failures from several awaited operations.

Example:

```javascript
async function getOrderSummary(userId) {
  try {
    const user = await getUser(userId);

    const orders = await getOrders(user.id);

    const payments = await getPayments(user.id);

    return {
      user,
      orders,
      payments,
    };
  } catch (error) {
    console.error(
      "Unable to load order summary:",
      error.message
    );

    throw error;
  }
}
```

If any operation fails, execution moves to the `catch` block.

The error is then rethrown so the caller can handle it.

# 🗁 Local Error Handling

Not every failure should reject an entire workflow.

Sometimes an individual operation can fail while the rest of the workflow continues.

Example:

```javascript
async function getUserProfile(userId) {
  const user = await getUser(userId);

  let avatar = null;

  try {
    avatar = await getAvatar(userId);
  } catch (error) {
    console.error(
      "Avatar loading failed:",
      error.message
    );
  }

  return {
    user,
    avatar,
  };
}
```

The user is required, but the avatar is optional.

If avatar loading fails, the function still returns the user information.

This is an example of localized error recovery.

# 🗁 Handling Errors with Promise.all()

`Promise.all()` rejects when one of its input Promises rejects.

Example:

```javascript
async function getDashboard(userId) {
  try {
    const [
      user,
      orders,
      settings,
    ] = await Promise.all([
      getUser(userId),
      getOrders(userId),
      getSettings(userId),
    ]);

    return {
      user,
      orders,
      settings,
    };
  } catch (error) {
    console.error(
      "Dashboard loading failed:",
      error.message
    );

    throw error;
  }
}
```

If one operation rejects, the aggregate Promise rejects.

The other operations are not automatically cancelled.

# 🗁 Handling Partial Failures with Promise.allSettled()

Use `Promise.allSettled()` when all operations should be allowed to finish, regardless of individual failures.

Example:

```javascript
async function getDashboard(userId) {
  const results = await Promise.allSettled([
    getUser(userId),
    getOrders(userId),
    getSettings(userId),
  ]);

  const [
    userResult,
    ordersResult,
    settingsResult,
  ] = results;

  return {
    user:
      userResult.status === "fulfilled"
        ? userResult.value
        : null,

    orders:
      ordersResult.status === "fulfilled"
        ? ordersResult.value
        : [],

    settings:
      settingsResult.status === "fulfilled"
        ? settingsResult.value
        : null,
  };
}
```

Each operation has its own outcome.

This is useful when a backend endpoint combines required and optional resources.

# 🗁 Handling Errors in Loops

When processing multiple items asynchronously, decide whether one failure should stop the entire workflow.

Sequential processing with individual error handling:

```javascript
async function processUsers(users) {
  const results = [];

  for (const user of users) {
    try {
      const result = await saveUser(user);

      results.push({
        userId: user.id,
        status: "success",
        result,
      });
    } catch (error) {
      results.push({
        userId: user.id,
        status: "failed",
        error: error.message,
      });
    }
  }

  return results;
}
```

Each item is processed independently.

A failed item does not prevent later items from being processed.

For concurrent processing, use `Promise.allSettled()`:

```javascript
async function processUsers(users) {
  const results = await Promise.allSettled(
    users.map((user) => saveUser(user))
  );

  return results;
}
```

For large workloads, limit concurrency to avoid overwhelming external services or databases.

# 🗁 Error Handling with finally

The `finally` block executes after a `try` block finishes, regardless of whether it succeeds or throws.

Example:

```javascript
async function loadData() {
  try {
    const data = await fetchData();

    console.log(data);
  } catch (error) {
    console.error(error.message);
  } finally {
    console.log("Operation completed");
  }
}
```

Common use cases include:

* Releasing resources.
* Closing connections.
* Clearing timers.
* Resetting loading indicators.
* Releasing locks.
* Cleaning up temporary files.

Example:

```javascript
async function processFile() {
  const file = await openFile();

  try {
    await processData(file);
  } finally {
    await file.close();
  }
}
```

The cleanup runs whether processing succeeds or fails.

If cleanup itself fails, that failure can replace the original error. More complex cleanup logic may need to preserve and report both failures.

# 🗁 Creating Custom Errors

Custom error classes make application errors easier to identify and handle.

Example:

```javascript
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);

    this.name = "AppError";
    this.statusCode = statusCode;
  }
}
```

Create specialized errors by extending the base class.

```javascript
class NotFoundError extends AppError {
  constructor(message = "Resource not found") {
    super(message, 404);

    this.name = "NotFoundError";
  }
}

class ValidationError extends AppError {
  constructor(message = "Invalid input") {
    super(message, 400);

    this.name = "ValidationError";
  }
}
```

Usage:

```javascript
async function getUser(userId) {
  if (!userId) {
    throw new ValidationError("User ID is required");
  }

  const user = await findUser(userId);

  if (!user) {
    throw new NotFoundError("User does not exist");
  }

  return user;
}
```

The caller can identify the error type and respond appropriately.

# 🗁 Preserving Error Causes

Sometimes an error occurs because another operation failed.

JavaScript supports the `cause` option when constructing an Error.

Example:

```javascript
async function getUser(userId) {
  try {
    return await database.findUser(userId);
  } catch (error) {
    throw new Error(
      "Unable to retrieve user",
      {
        cause: error,
      }
    );
  }
}
```

The original error remains available through `error.cause`.

This preserves the underlying failure while providing a more meaningful message at the application boundary.

Custom error classes can also support this pattern.

# 🗁 Error Handling with Node.js Filesystem

Filesystem operations can fail for several reasons:

* A file does not exist.
* Permission is denied.
* A directory does not exist.
* The path is invalid.
* Storage is unavailable.
* A file is already in use by another process or operation.

Example:

```javascript
import {
  readFile,
} from "node:fs/promises";

async function readConfiguration() {
  try {
    const content = await readFile(
      "config.json",
      "utf8"
    );

    return JSON.parse(content);
  } catch (error) {
    if (error.code === "ENOENT") {
      console.error("Configuration file not found");
    } else if (error.code === "EACCES") {
      console.error("Permission denied");
    } else if (error instanceof SyntaxError) {
      console.error("Invalid JSON configuration");
    } else {
      console.error("Unexpected error:", error);
    }

    throw error;
  }
}
```

Node.js filesystem errors commonly expose a `code` property that identifies the operating-system-level error category.

Checking error codes is often more reliable than matching error message strings.

# 🗁 Error Handling with Fetch

The global `fetch()` API rejects for certain network-level failures, but an unsuccessful HTTP status does not normally reject its Promise.

Example:

```javascript
async function getUser(userId) {
  try {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/users/${userId}`
    );

    if (!response.ok) {
      throw new Error(
        `HTTP request failed: ${response.status}`
      );
    }

    return await response.json();
  } catch (error) {
    console.error(
      "Unable to retrieve user:",
      error.message
    );

    throw error;
  }
}
```

The explicit `response.ok` check converts an unsuccessful HTTP response into an application-level error.

The `catch` block handles both network failures and the error created by the status check.

# 🗁 Understanding Abort Errors

Some asynchronous operations support cancellation through `AbortController`.

Example:

```javascript
async function fetchData() {
  const controller = new AbortController();

  const timer = setTimeout(() => {
    controller.abort();
  }, 5000);

  try {
    const response = await fetch(
      "https://example.com",
      {
        signal: controller.signal,
      }
    );

    if (!response.ok) {
      throw new Error(
        `HTTP error: ${response.status}`
      );
    }

    return await response.text();
  } catch (error) {
    if (error.name === "AbortError") {
      console.error("Request was cancelled");
    } else {
      console.error("Request failed:", error.message);
    }

    throw error;
  } finally {
    clearTimeout(timer);
  }
}
```

Cancellation is different from an ordinary application failure.

It may represent a timeout, user action, or shutdown request.

The exact error type can depend on the API and runtime.

# 🗁 Error Events in EventEmitters

Node.js EventEmitters provide a special `error` event.

If an EventEmitter emits an `error` event without an appropriate listener, Node.js throws the error and may terminate the process.

Example:

```javascript
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("error", (error) => {
  console.error(
    "Emitter error:",
    error.message
  );
});

emitter.emit(
  "error",
  new Error("Something failed")
);
```

The listener handles the emitted error.

Important considerations:

* Register error listeners when working with EventEmitters that may emit errors.
* An error listener should implement meaningful recovery or reporting.
* Listening for an `error` event does not automatically recover the underlying operation.
* Do not confuse EventEmitter error events with Promise rejections.

# 🗁 Error Handling in Node.js Streams

Streams use EventEmitter behavior and can emit `error` events.

Example:

```javascript
import {
  createReadStream,
} from "node:fs";

const stream = createReadStream("large-file.txt");

stream.on("data", (chunk) => {
  console.log(chunk.length);
});

stream.on("error", (error) => {
  console.error("Stream failed:", error.message);
});

stream.on("end", () => {
  console.log("Reading completed");
});
```

A stream can fail while opening, reading, writing, or processing data.

For stream pipelines, prefer `node:stream/promises` when using Promise-based error handling.

Example:

```javascript
import {
  pipeline,
} from "node:stream/promises";

import {
  createReadStream,
  createWriteStream,
} from "node:fs";

async function copyFile() {
  try {
    await pipeline(
      createReadStream("source.txt"),
      createWriteStream("destination.txt")
    );

    console.log("Copy completed");
  } catch (error) {
    console.error(
      "Pipeline failed:",
      error.message
    );
  }
}
```

`pipeline()` coordinates the streams and rejects when the pipeline fails.

It also handles stream cleanup more reliably than manually connecting several stream events.

# 🗁 Error Handling in Child Processes

Child processes can fail to start, emit errors, or exit with a nonzero exit code.

Example:

```javascript
import {
  spawn,
} from "node:child_process";

const child = spawn("node", ["--version"]);

child.on("error", (error) => {
  console.error(
    "Unable to start process:",
    error.message
  );
});

child.on("close", (code, signal) => {
  if (code !== 0) {
    console.error(
      "Process failed:",
      { code, signal }
    );

    return;
  }

  console.log("Process completed successfully");
});
```

The `error` event handles failures such as an inability to start the process.

The `close` event reports that the process has terminated and its standard I/O streams have closed.

A nonzero exit code usually indicates that the command failed.

# 🗁 Unhandled Promise Rejections

An unhandled rejection occurs when a Promise rejects without an appropriate rejection handler.

Example:

```javascript
async function processPayment() {
  throw new Error("Payment failed");
}

processPayment();
```

The returned Promise rejects, but the application does not handle it.

Modern Node.js uses `throw` as the default unhandled rejection mode.

Under this behavior, an unhandled rejection is raised as an uncaught exception and can terminate the process.

Always handle Promise rejections at the appropriate application boundary.

# 🗁 Floating Promises

A floating Promise is a Promise that is started but not properly awaited, returned, or handled.

Example:

```javascript
async function createOrder() {
  saveOrderToDatabase();

  return {
    status: "created",
  };
}
```

The database operation may fail after `createOrder()` has already returned its result.

The rejection may become unhandled.

Correct approach:

```javascript
async function createOrder() {
  await saveOrderToDatabase();

  return {
    status: "created",
  };
}
```

Alternatively, return the Promise directly when no additional asynchronous work is required.

```javascript
function createOrder() {
  return saveOrderToDatabase();
}
```

Avoid starting asynchronous operations without defining how their failures should be handled.

# 🗁 Process-Level Error Events

Node.js provides process-level events for observing serious application errors.

Two important events are:

* `uncaughtException`
* `unhandledRejection`

Example:

```javascript
process.on("unhandledRejection", (reason, promise) => {
  console.error(
    "Unhandled rejection:",
    reason
  );
});
```

An uncaught exception example:

```javascript
process.on("uncaughtException", (error, origin) => {
  console.error(
    "Uncaught exception:",
    {
      message: error.message,
      origin,
    }
  );

  process.exitCode = 1;
});
```

These handlers are primarily useful for last-resort diagnostics and controlled shutdown.

They should not be treated as ordinary application error-handling mechanisms.

After an uncaught exception, application state may be inconsistent. A process should generally perform only limited synchronous cleanup, report the failure, and terminate rather than continuing normal operation.

# 🗁 Logging Asynchronous Errors

Good error logging helps identify the source and context of a failure.

Example:

```javascript
async function createUser(userData) {
  try {
    return await database.createUser(userData);
  } catch (error) {
    logger.error({
      message: "User creation failed",
      error: {
        name: error.name,
        message: error.message,
        stack: error.stack,
      },
    });

    throw error;
  }
}
```

Useful logging information includes:

* Error message.
* Error type.
* Stack trace.
* Operation name.
* Request or correlation ID.
* Relevant resource identifier.
* Timestamp.
* Retry attempt, when applicable.

Avoid logging passwords, authentication tokens, private keys, or other sensitive information.

# 🗁 Error Handling at Application Boundaries

Errors should be handled at the appropriate architectural boundary.

For example, in a backend application:

| Layer | Error Handling Responsibility |
| --- | --- |
| Database layer | Detect and propagate database failures |
| Service layer | Handle business rules and domain failures |
| Controller layer | Convert application outcomes into HTTP responses |
| Error middleware | Format and return HTTP error responses |
| Process boundary | Handle fatal failures and shutdown |

A database service should generally not decide which HTTP status code to return.

Instead, it should communicate the failure to the application layer responsible for HTTP responses.

This separation keeps business logic independent of transport-specific concerns.

# 🗁 Common Error Handling Mistakes

**Using an Outer try...catch for Callback Errors**

A callback executes later, so the outer synchronous `try...catch` cannot catch exceptions thrown inside it.

**Ignoring Promise Rejections**

A rejected Promise without a handler can become an unhandled rejection.

**Forgetting await**

An async function may return before the operation completes if its Promise is not awaited or returned.

**Swallowing Errors**

Catching an error without logging, recovering, or rethrowing it can hide application failures.

**Using Generic Errors Everywhere**

Custom error types and error codes provide more meaningful handling.

**Assuming Promise.all() Cancels Other Work**

It rejects when an input rejects, but the remaining operations may continue.

**Using Process-Level Handlers as Normal Control Flow**

Global handlers are not substitutes for local error handling.

**Ignoring Stream Errors**

Streams can emit errors independently of the code that created them.

**Confusing HTTP Errors with Network Errors**

A `404` response from `fetch()` is not normally a rejected Promise. Check the HTTP status explicitly.

# 🗁 Practical Exercises

* Read a file using callbacks and handle its error-first callback.
* Read a file using Promises and handle rejection.
* Parse JSON and handle syntax errors separately.
* Build a Promise chain with centralized error handling.
* Throw an error inside a `.then()` handler.
* Recover from a rejected Promise with fallback data.
* Rethrow an error after logging it.
* Use `try...catch` with multiple awaited operations.
* Handle optional operations without failing the entire workflow.
* Compare `Promise.all()` and `Promise.allSettled()` error handling.
* Create custom application error classes.
* Preserve the original error using the `cause` property.
* Handle filesystem errors using `error.code`.
* Handle unsuccessful HTTP responses.
* Cancel an HTTP request with `AbortController`.
* Listen for EventEmitter error events.
* Handle stream errors using `pipeline()`.
* Detect child-process failures.
* Build a centralized Express error middleware.
* Implement structured error logging.
* Design an application-level error-handling strategy.

# 🗁 Key Takeaways

* Synchronous `try...catch` does not automatically catch errors from later asynchronous callbacks.
* Node.js callback APIs commonly use the error-first callback convention.
* Promise rejections should be handled using `.catch()` or `try...catch` with `await`.
* Errors propagate through Promise chains until handled.
* Rethrowing preserves failures for higher-level handling.
* Local error recovery allows optional operations to fail independently.
* `Promise.allSettled()` is useful when partial results matter.
* `finally` is useful for cleanup.
* Custom error classes improve application-level error handling.
* Error causes preserve the original failure context.
* EventEmitters and streams have their own error-event behavior.
* Child processes require handling both startup errors and exit results.
* Floating Promises can produce unhandled rejections.
* Process-level error handlers are a last-resort mechanism.
* Structured logging helps diagnose asynchronous failures.
* Good error handling separates infrastructure failures, business errors, and transport-level responses.
