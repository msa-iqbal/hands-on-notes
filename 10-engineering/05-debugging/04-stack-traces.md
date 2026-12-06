# Stack Traces

A stack trace is a diagnostic report that describes the sequence of function calls active when an error or exception occurs. It helps developers identify where a problem originated, how execution reached that location, and which parts of the application were involved.

Stack traces are essential debugging tools in JavaScript, TypeScript, Node.js, backend applications, and distributed systems.

When an application fails, the stack trace provides a path through the execution flow that can lead developers toward the root cause.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain what a stack trace represents.
* Understand stack frames and function-call sequences.
* Read and interpret JavaScript and Node.js stack traces.
* Identify the original error location.
* Trace errors through multiple function calls.
* Understand asynchronous stack traces.
* Debug errors involving promises and `async`/`await`.
* Recognize common stack trace patterns.
* Use stack traces effectively in production debugging.

# 🗁 Understanding Stack Traces

### 🖆 What Is a Stack Trace?

A stack trace is a representation of the active function-call sequence at a particular point in program execution.

When one function calls another, the runtime maintains information about the active calls. This information is commonly represented as a call stack.

If an error occurs, the runtime can generate a stack trace showing the relevant function calls and source locations.

Consider:

```javascript
function calculateTotal() {
  throw new Error("Calculation failed");
}

function processOrder() {
  calculateTotal();
}

function submitOrder() {
  processOrder();
}

submitOrder();
```

A simplified stack trace might look like:

```text
Error: Calculation failed
    at calculateTotal (app.js:2:9)
    at processOrder (app.js:6:3)
    at submitOrder (app.js:10:3)
    at app.js:13:1
```

This indicates:

* The error originated in `calculateTotal()`.
* `calculateTotal()` was called by `processOrder()`.
* `processOrder()` was called by `submitOrder()`.
* The application initially invoked `submitOrder()`.

The stack trace provides a path from the error location toward its callers.

### 🖆 Why Stack Traces Matter

Stack traces help developers:

* Locate the source of an exception.
* Understand the execution path.
* Identify unexpected function calls.
* Trace errors through multiple application layers.
* Investigate failures in asynchronous operations.
* Diagnose production incidents.
* Improve error reporting and monitoring.
* Distinguish error origins from downstream failures.

# 🗁 Call Stack Fundamentals

### 🖆 What Is a Call Stack?

A call stack is a runtime data structure that tracks active function calls.

It generally follows the Last In, First Out (LIFO) principle.

When a function is called, its execution context is added to the stack. When that function returns, its frame is removed.

Example:

```javascript
function first() {
  second();
}

function second() {
  third();
}

function third() {
  console.log("Executing third");
}

first();
```

The execution sequence is:

```mermaid
flowchart TD
    A["Call first()"] --> B["Call second()"]
    B --> C["Call third()"]
    C --> D["Execute console.log()"]
    D --> E["Return from third()"]
    E --> F["Return from second()"]
    F --> G["Return from first()"]
```

### 🖆 Stack Frames

A stack frame represents information associated with a function invocation.

Depending on the runtime and debugging environment, a frame can expose:

* Function name.
* Source file.
* Line number.
* Column number.
* Local variables.
* Arguments.
* Scope information.
* Calling location.

Example:

```text
Error: Invalid operation
    at calculateTax (billing.js:15:12)
    at generateInvoice (invoice.js:42:5)
    at processPayment (payment.js:28:3)
```

Each `at` entry represents a frame or stack location in the displayed trace.

The first frame is commonly the immediate error location, while subsequent frames show the callers.

### 🖆 Stack Trace Direction

A common JavaScript stack trace is displayed from the most recent call toward earlier callers.

For example:

```text
Error: User not found
    at findUser (user-service.js:20:9)
    at getProfile (profile-controller.js:14:16)
    at handleRequest (server.js:35:5)
```

Read it as:

1. `handleRequest()` called `getProfile()`.
2. `getProfile()` called `findUser()`.
3. `findUser()` encountered the error.

Do not confuse the displayed stack-trace order with the chronological order in which functions were originally called.

# 🗁 Anatomy of a JavaScript Stack Trace

### 🖆 Error Name

The error name identifies the general category of failure.

Common JavaScript error types include:

| Error type | Meaning |
|---|---|
| `Error` | General application error |
| `TypeError` | An operation is incompatible with a value's type |
| `ReferenceError` | An invalid or unavailable variable reference |
| `SyntaxError` | Invalid JavaScript syntax |
| `RangeError` | A value is outside an acceptable range |
| `URIError` | An invalid URI-related operation |
| `AggregateError` | Multiple errors represented together |

Example:

```javascript
const user = null;

console.log(user.name);
```

This produces a `TypeError` because the program attempts to access a property on `null`.

### 🖆 Error Message

The error message describes what went wrong.

Example:

```text
TypeError: Cannot read properties of null (reading 'name')
```

A useful error message should communicate the failed operation and relevant context.

Custom errors can provide more meaningful messages:

```javascript
throw new Error("Unable to load customer profile");
```

### 🖆 Function Name

The function name identifies the function associated with a stack frame.

Example:

```text
at calculateInvoice (invoice.js:25:10)
```

Here, `calculateInvoice` is the function name.

Anonymous functions may appear with generated names, inferred names, or without a meaningful function name.

### 🖆 File Name

The file name identifies the source file associated with the stack frame.

Example:

```text
at calculateInvoice (invoice.js:25:10)
```

The source file is:

```text
invoice.js
```

### 🖆 Line and Column Numbers

The location identifies the position associated with a stack frame.

Example:

```text
invoice.js:25:10
```

This means:

* File: `invoice.js`
* Line: `25`
* Column: `10`

Line and column numbers help locate the relevant source statement.

They may refer to generated JavaScript rather than original TypeScript when source maps are unavailable or not configured correctly.

# 🗁 Reading Stack Traces

### 🖆 Step-by-Step Interpretation

Consider this example:

```text
TypeError: Cannot read properties of undefined (reading 'email')
    at sendWelcomeEmail (notification.js:12:24)
    at registerUser (user-service.js:35:5)
    at handleRegistration (auth-controller.js:18:3)
    at processRequest (server.js:50:7)
```

Interpret it systematically.

**Identify the error type:**

```text
TypeError
```

The program attempted an invalid operation involving a value's type.

**Read the error message:**

```text
Cannot read properties of undefined (reading 'email')
```

The code attempted to read an `email` property from an undefined value.

**Find the immediate failure location:**

```text
sendWelcomeEmail (notification.js:12:24)
```

Start investigating this location.

**Trace the callers:**

```text
registerUser
handleRegistration
processRequest
```

These functions show how execution reached the failing operation.

### 🖆 Find the Root Cause, Not Just the Last Error

The first stack frame often identifies where the exception was thrown, but that location is not necessarily where the underlying defect originated.

Example:

```javascript
function sendEmail(user) {
  console.log(user.email);
}

function registerUser(request) {
  sendEmail(request.user);
}

registerUser({
  body: {
    name: "Alice"
  }
});
```

The failure occurs in `sendEmail()` because `user` is undefined.

However, the underlying problem is that `registerUser()` passes `request.user` even though the provided object contains `request.body`.

A correction might be:

```javascript
function sendEmail(user) {
  if (!user || !user.email) {
    throw new Error("A valid user email is required");
  }

  console.log(user.email);
}

function registerUser(request) {
  sendEmail(request.body);
}
```

The stack trace identifies the failure path. Inspecting the data flow reveals the underlying defect.

# 🗁 Common JavaScript Error Examples

### 🖆 TypeError

```javascript
const user = null;

console.log(user.email);
```

Possible output:

```text
TypeError: Cannot read properties of null (reading 'email')
```

Investigation:

* Check the value of `user`.
* Identify where it was initialized.
* Inspect the function arguments.
* Verify whether an API or database operation returned `null`.

### 🖆 ReferenceError

```javascript
function calculate() {
  console.log(total);
}

calculate();
```

Possible output:

```text
ReferenceError: total is not defined
```

Investigation:

* Check whether `total` was declared.
* Inspect variable scope.
* Verify spelling and naming.
* Check whether the variable exists in the expected module or block.

### 🖆 RangeError

```javascript
const numbers = new Array(-5);
```

Possible output:

```text
RangeError: Invalid array length
```

Investigation:

* Inspect the supplied length.
* Verify numeric boundaries.
* Check input validation.
* Identify calculations that can produce negative or invalid values.

### 🖆 SyntaxError

```javascript
const user = {
  name: "Alice"
  email: "alice@example.com"
};
```

This code is invalid because a comma is missing after the `name` property.

Investigation:

* Check the reported source location.
* Review surrounding syntax.
* Inspect generated code when using transpilers or build tools.

# 🗁 Creating and Inspecting Error Stack Traces

### 🖆 Using the Error Object

JavaScript errors expose a `stack` property in common runtime environments.

Example:

```javascript
try {
  throw new Error("Something went wrong");
} catch (error) {
  console.log(error.name);
  console.log(error.message);
  console.log(error.stack);
}
```

The output contains the error name, message, and stack information when supported.

The exact stack format depends on the runtime.

### 🖆 Custom Error Classes

Custom error classes help represent application-specific failures.

```javascript
class ValidationError extends Error {
  constructor(message, field) {
    super(message);

    this.name = "ValidationError";
    this.field = field;
  }
}

function validateUser(user) {
  if (!user.email) {
    throw new ValidationError(
      "Email is required",
      "email"
    );
  }
}

try {
  validateUser({});
} catch (error) {
  console.error(error.name);
  console.error(error.message);
  console.error(error.stack);
}
```

Custom errors preserve useful error information while adding application-specific context.

### 🖆 Error Cause

The `cause` option allows an error to retain the underlying error that caused it.

This is useful when translating low-level errors into higher-level application errors.

```javascript
async function loadUser(userId) {
  try {
    return await database.findUser(userId);
  } catch (error) {
    throw new Error("Unable to load user", {
      cause: error
    });
  }
}

loadUser(42).catch(error => {
  console.error(error.message);
  console.error(error.cause);
});
```

The outer error communicates the operation that failed, while `cause` preserves the original error.

Error cause is useful for maintaining error context across architectural layers.

# 🗁 Asynchronous Stack Traces

### 🖆 Why Asynchronous Stack Traces Are Different

Asynchronous execution introduces boundaries where a function may return control before another operation completes.

For example:

```javascript
async function loadUser() {
  const response = await fetch("/api/users/1");
  return response.json();
}

async function initialize() {
  const user = await loadUser();
  console.log(user);
}

initialize();
```

The asynchronous operations do not behave like a simple sequence of synchronous function calls.

Modern runtimes and debuggers can preserve parts of the asynchronous call chain, but the amount of information varies.

### 🖆 Promise Stack Traces

Consider:

```javascript
function getUser() {
  return Promise.reject(
    new Error("User lookup failed")
  );
}

function loadProfile() {
  return getUser().then(user => {
    return user.profile;
  });
}

loadProfile().catch(error => {
  console.error(error.stack);
});
```

The stack trace can help identify where the rejection originated.

However, promise callbacks may execute after the original synchronous call stack has unwound.

Use debugger async-stack support when available.

### 🖆 Async and Await Errors

```javascript
async function fetchUser() {
  throw new Error("Unable to fetch user");
}

async function getProfile() {
  return await fetchUser();
}

async function initializeApplication() {
  try {
    await getProfile();
  } catch (error) {
    console.error(error.stack);
  }
}

initializeApplication();
```

The stack trace may include asynchronous function boundaries.

When debugging, inspect:

* The original throwing function.
* The `await` expressions.
* The promise rejection.
* The error-handling function.
* The calling sequence.

### 🖆 Nested Asynchronous Operations

```javascript
async function loadAccount() {
  const response = await fetch("/api/account");
  return response.json();
}

async function loadTransactions() {
  const account = await loadAccount();

  const response = await fetch(
    `/api/accounts/${account.id}/transactions`
  );

  return response.json();
}

async function dashboard() {
  const transactions = await loadTransactions();

  console.log(transactions);
}

dashboard().catch(error => {
  console.error(error.stack);
});
```

If an error occurs while loading transactions, inspect the stack trace and the data passed between asynchronous operations.

Also distinguish:

* Network errors.
* HTTP errors.
* JSON parsing errors.
* Application-level validation errors.
* Rejected promises.

A `fetch()` call does not automatically reject for HTTP error status codes such as 404 or 500. Check `response.ok` when appropriate.

# 🗁 Stack Traces in Node.js

### 🖆 Unhandled Exceptions

Node.js reports uncaught exceptions with stack information.

Example:

```javascript
function startServer() {
  initializeDatabase();
}

function initializeDatabase() {
  throw new Error("Database initialization failed");
}

startServer();
```

An uncaught exception can terminate the process.

The stack trace helps identify the failure location and calling sequence.

### 🖆 Unhandled Promise Rejections

An unhandled promise rejection occurs when a promise rejects without an appropriate rejection handler.

Example:

```javascript
async function connectDatabase() {
  throw new Error("Database connection failed");
}

connectDatabase();
```

Handle asynchronous failures explicitly:

```javascript
async function startApplication() {
  try {
    await connectDatabase();
  } catch (error) {
    console.error("Startup failed:", error.stack);
    process.exitCode = 1;
  }
}

startApplication();
```

Using `process.exitCode` allows Node.js to exit with a failure status after pending operations finish.

### 🖆 Increasing Stack Trace Depth

Node.js supports configuration of stack trace depth through `Error.stackTraceLimit`.

Example:

```javascript
Error.stackTraceLimit = 50;

function levelOne() {
  levelTwo();
}

function levelTwo() {
  levelThree();
}

function levelThree() {
  throw new Error("Deep execution failure");
}

levelOne();
```

Increasing the limit can expose more frames when investigating deeply nested calls.

However, excessively large traces can create noisy diagnostic output.

### 🖆 Capturing Stack Traces Without Throwing

An error object can be created to capture the current stack without throwing it.

```javascript
function traceExecution() {
  const error = new Error("Execution checkpoint");

  console.log(error.stack);
}

function processRequest() {
  traceExecution();
}

processRequest();
```

This can be useful for temporary diagnostics.

Avoid using stack capture indiscriminately in performance-sensitive code.

# 🗁 Stack Traces Across Application Layers

### 🖆 Controller and Service Layers

Consider a typical backend architecture:

```mermaid
flowchart TD
    A["HTTP Request"] --> B["Controller"]
    B --> C["Service"]
    C --> D["Repository"]
    D --> E["Database"]
    E -->|Failure| F["Database Error"]
    F --> G["Repository Error Handling"]
    G --> H["Service Error Handling"]
    H --> I["Controller Error Handling"]
    I --> J["HTTP Error Response"]
```

An error may originate in the database layer and propagate through the repository, service, and controller.

Example:

```javascript
async function findUserById(userId) {
  return database.users.findById(userId);
}

async function getUserProfile(userId) {
  const user = await findUserById(userId);

  if (!user) {
    throw new Error("User not found");
  }

  return user;
}

async function userController(request, response) {
  try {
    const user = await getUserProfile(request.params.id);

    response.json(user);
  } catch (error) {
    console.error(error.stack);

    response.status(500).json({
      message: "Unable to retrieve user"
    });
  }
}
```

The stack trace helps connect the failure to the application layer responsible for it.

### 🖆 Error Propagation

An error can propagate through several function calls until it reaches an error handler.

```javascript
function databaseOperation() {
  throw new Error("Database unavailable");
}

function repository() {
  databaseOperation();
}

function service() {
  repository();
}

function controller() {
  service();
}

try {
  controller();
} catch (error) {
  console.error(error.stack);
}
```

Avoid replacing useful error information with generic errors that discard the original cause.

When translating errors, preserve the original error through `cause` or an equivalent error-handling strategy.

# 🗁 Source Maps and Stack Trace Accuracy

### 🖆 Generated JavaScript

TypeScript and modern JavaScript build systems often transform source code.

For example:

```text
src/
  user-service.ts

dist/
  user-service.js
  user-service.js.map
```

A runtime may report a stack trace pointing to:

```text
dist/user-service.js:42:15
```

But the developer may need to investigate:

```text
src/user-service.ts
```

Source maps connect generated locations to original source locations.

### 🖆 TypeScript Configuration

Example:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true
  }
}
```

Ensure that:

* Source maps are generated.
* The debugger can locate the generated JavaScript.
* Source-map references are valid.
* The deployed build matches the source revision.
* Build artifacts are not stale.

### 🖆 Production Source Maps

Production source maps should be handled carefully.

They can reveal original source structure and implementation details.

Choose an appropriate strategy for generating, storing, and accessing production source maps. Restrict access to private debugging artifacts where necessary.

# 🗁 Common Stack Trace Problems

### 🖆 Stack Trace Is Too Short

Possible causes:

* The runtime's stack trace depth limit.
* Asynchronous execution boundaries.
* Framework or runtime behavior.
* Stack frames omitted by the environment.

Investigate the runtime configuration and debugger's async-stack options.

### 🖆 Anonymous Function Names

Example:

```text
at Array.map (<anonymous>)
```

or:

```text
at <anonymous> (app.js:15:8)
```

Possible causes:

* Anonymous callbacks.
* Dynamically generated functions.
* Minification.
* Missing function names.
* Runtime-generated code.

Use meaningful function names when they improve readability and debugging.

### 🖆 Stack Trace Points to Generated Code

Possible causes:

* Missing source maps.
* Incorrect source-map paths.
* Transpiled output.
* Bundled or minified code.
* Mismatched build artifacts.

Verify the build and source-map configuration.

### 🖆 Error Appears Far from Its Origin

An error may be caught and rethrown by another layer.

Example:

```javascript
async function loadData() {
  throw new Error("Original failure");
}

async function processData() {
  try {
    return await loadData();
  } catch {
    throw new Error("Data processing failed");
  }
}
```

The new error can obscure the original failure if the original error is discarded.

Preserve the original cause:

```javascript
async function processData() {
  try {
    return await loadData();
  } catch (error) {
    throw new Error("Data processing failed", {
      cause: error
    });
  }
}
```

### 🖆 Excessively Large Stack Traces

Large traces can make important information difficult to find.

Improve readability by:

* Limiting unnecessary stack depth.
* Removing repetitive wrapper layers where appropriate.
* Using structured error reporting.
* Preserving relevant original causes.
* Grouping related errors in monitoring tools.

# 🗁 Stack Trace Best Practices

### 🖆 Preserve Original Errors

When wrapping an error, retain the original error as its cause.

```javascript
try {
  await repository.findUser(userId);
} catch (error) {
  throw new Error("Unable to retrieve user", {
    cause: error
  });
}
```

This maintains the relationship between the high-level operation and the underlying failure.

### 🖆 Use Meaningful Error Messages

Prefer:

```javascript
throw new Error("Unable to create invoice for the requested order");
```

Over:

```javascript
throw new Error("Failed");
```

Include enough context to identify the failed operation without exposing sensitive information.

### 🖆 Avoid Swallowing Errors

Avoid silently ignoring failures:

```javascript
try {
  await saveUser(user);
} catch (error) {
  // Ignoring the error
}
```

Handle the error intentionally, propagate it, or record an appropriate diagnostic event.

### 🖆 Separate Internal Diagnostics from Client Responses

Internal stack traces are useful to developers but can expose implementation details.

A backend should generally return a controlled error response to clients while retaining appropriate diagnostic information in protected logs or monitoring systems.

Example:

```javascript
try {
  await processPayment(order);
} catch (error) {
  logger.error({
    message: "Payment processing failed",
    error
  });

  response.status(500).json({
    message: "Unable to process payment"
  });
}
```

Ensure the logger serializes error information correctly, including stack and cause where supported.

### 🖆 Correlate Errors with Requests

For backend applications, include a request or correlation ID in diagnostic events.

Example:

```javascript
logger.error({
  message: "Request processing failed",
  requestId,
  error
});
```

This makes it easier to connect a stack trace with:

* An HTTP request.
* A user operation.
* A background job.
* A distributed trace.
* Related application logs.

### 🖆 Avoid Logging Sensitive Data

Do not expose:

* Passwords.
* Authentication tokens.
* Session cookies.
* Private keys.
* Payment credentials.
* Unnecessary personal information.

Log only the information needed for diagnosis.

# 🗁 Practical Exercises

### 🖆 Exercise: Interpret a Stack Trace

Analyze this stack trace:

```text
TypeError: Cannot read properties of undefined (reading 'price')
    at calculateItemTotal (cart-service.js:12:22)
    at calculateCartTotal (cart-service.js:28:18)
    at checkout (checkout-controller.js:45:9)
    at processRequest (server.js:80:5)
```

Tasks:

* Identify the error type.
* Identify the immediate failure location.
* Determine which function called the failing function.
* Trace execution back to the request handler.
* Identify which input should be inspected first.
* Propose a correction.

### 🖆 Exercise: Preserve Error Causes

Implement a function that:

* Calls a repository function.
* Catches a database error.
* Throws a new application-level error.
* Preserves the original error using `cause`.
* Logs the resulting error chain.

### 🖆 Exercise: Debug an Async Failure

```javascript
async function fetchOrder(orderId) {
  const response = await fetch(`/api/orders/${orderId}`);

  return response.json();
}

async function generateInvoice(orderId) {
  const order = await fetchOrder(orderId);

  if (!order.items.length) {
    throw new Error("Order contains no items");
  }

  return order.items.reduce(
    (total, item) => total + item.price,
    0
  );
}

generateInvoice(1001).catch(error => {
  console.error(error.stack);
});
```

Tasks:

* Investigate a failed network request.
* Inspect the parsed response.
* Investigate an order with no items.
* Inspect the stack trace for each failure.
* Improve HTTP error handling.
* Add validation for missing or malformed order data.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a stack trace?
2. What is a call stack?
3. What does a stack frame represent?
4. How is a JavaScript stack trace commonly ordered?
5. What information does `file.js:20:10` provide?
6. What is the difference between an error message and a stack trace?
7. Why can the first stack frame differ from the original source of a defect?
8. What is the purpose of `Error.cause`?
9. Why are asynchronous stack traces more complicated?
10. What problem do source maps solve?
11. Why should internal stack traces generally not be returned to API clients?
12. How does a correlation ID improve production debugging?

### 🖆 Answers

1. A diagnostic representation of function calls associated with an error or execution point.
2. A runtime structure that tracks active function calls.
3. Information associated with a particular function invocation.
4. Commonly from the immediate error location toward earlier callers.
5. The file name, line number, and column number.
6. An error message describes the failure; a stack trace shows the associated execution path.
7. The immediate failure may result from invalid data or incorrect behavior originating in a caller.
8. It preserves the underlying error when a higher-level error is created.
9. Asynchronous operations introduce execution boundaries where ordinary synchronous call relationships are not sufficient.
10. They map generated code locations back to original source files.
11. They can expose internal implementation details and sensitive information.
12. It connects diagnostic events to a specific request or operation across application components.

# 🗁 Stack Trace Debugging Checklist

### 🖆 Error Identification

* [ ] Identify the error type.
* [ ] Read the complete error message.
* [ ] Locate the first relevant stack frame.
* [ ] Identify the source file, line, and column.
* [ ] Determine whether the error is synchronous or asynchronous.

### 🖆 Root Cause Investigation

* [ ] Inspect the failing function.
* [ ] Review its arguments and local variables.
* [ ] Trace the calling functions.
* [ ] Verify data passed between application layers.
* [ ] Inspect asynchronous operations.
* [ ] Check error handling and error propagation.
* [ ] Examine the original cause when errors are wrapped.

### 🖆 Production Diagnostics

* [ ] Preserve useful stack information.
* [ ] Include request or correlation IDs.
* [ ] Use appropriate source maps.
* [ ] Avoid logging sensitive data.
* [ ] Keep internal diagnostics separate from public responses.
* [ ] Verify that the error is reproducible and understood.
* [ ] Add tests that prevent regression.

# 🗁 Key Takeaways

* Stack traces reveal the function-call sequence associated with an error.
* Stack frames identify function names and source locations.
* The first relevant frame usually identifies where an exception was thrown.
* Following the callers helps reconstruct the execution path.
* The location where an error occurs is not always where its underlying defect originates.
* JavaScript errors expose stack information through the `stack` property in common runtimes.
* `Error.cause` preserves underlying failures when creating higher-level errors.
* Asynchronous stack traces require attention to promise and `async`/`await` execution.
* Source maps connect generated JavaScript to original TypeScript and source files.
* Structured error reporting and correlation IDs improve production diagnosis.
* Good error handling preserves diagnostic information without exposing internal details to clients.
