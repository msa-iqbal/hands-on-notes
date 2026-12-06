# Backend Runtime Error

A backend runtime error occurs when an application encounters an unexpected condition while executing its code.

Unlike syntax errors or dependency installation failures, runtime errors generally occur after the application has started or while it is processing a request, executing business logic, or running a background task.

Runtime errors can affect individual API requests, background workers, scheduled jobs, or the entire application process.

Common examples include:

* Unhandled exceptions.
* Null or undefined value access.
* Invalid type conversions.
* Array or object access errors.
* Database query exceptions.
* File access failures.
* Arithmetic errors.
* Invalid function arguments.
* Resource exhaustion.
* Asynchronous execution failures.
* Unhandled promise rejections.
* Deadlocks and concurrency-related failures.

Typical symptoms include:

* API requests return HTTP `500 Internal Server Error`.
* Application processes terminate unexpectedly.
* Background jobs fail repeatedly.
* Stack traces appear in application logs.
* Some endpoints work while others fail.
* Errors occur only with particular input data.
* Application behavior becomes unpredictable under load.

The objective is to reproduce the failure, identify the exact execution path, determine the root cause, apply a controlled correction, and verify that the affected functionality works reliably.

# 🗁 Understand the Runtime Error Lifecycle

A runtime error generally occurs while the application executes an operation.

```mermaid id="qz1f6d"
flowchart TD
    A["Application Running"] --> B["Receive Request or Execute Task"]
    B --> C["Execute Application Logic"]
    C --> D["Call Function or Dependency"]
    D --> E{"Execution Successful?"}
    E -->|Yes| F["Continue Processing"]
    F --> G["Return Result"]
    E -->|No| H["Runtime Error Occurs"]
    H --> I["Exception Handling"]
    I --> J{"Error Handled?"}
    J -->|Yes| K["Log Error and Return Controlled Response"]
    J -->|No| L["Unhandled Exception"]
    L --> M["Request Failure or Process Termination"]
```

The consequences depend on where the error occurs and how the application handles exceptions.

For example:

* A handled validation error may return HTTP `400`.
* An unhandled application exception may return HTTP `500`.
* An unhandled background-job exception may terminate the job.
* An uncaught exception in a process's main execution path may terminate the application.
* A memory-related runtime failure may affect the entire process.

# 🗁 Identify Common Runtime Error Categories

| Category | Example | Possible cause |
|---|---|---|
| Null reference | `Cannot read properties of null` | Accessing a missing object |
| Type error | `TypeError` | Invalid operation for a value's type |
| Reference error | `ReferenceError` | Accessing an undefined identifier |
| Index error | `IndexError` | Accessing an invalid sequence position |
| Attribute error | `AttributeError` | Accessing a missing object attribute |
| Database exception | Query execution failure | Invalid SQL, constraints, or connectivity |
| File exception | `FileNotFoundError` | Missing file or incorrect path |
| Arithmetic error | `ZeroDivisionError` | Invalid mathematical operation |
| Timeout | Operation exceeded deadline | Slow dependency or blocking operation |
| Memory error | `OutOfMemoryError` | Insufficient available memory |
| Promise rejection | `UnhandledPromiseRejection` | Asynchronous failure without proper handling |
| Concurrency error | Deadlock or race condition | Incorrect synchronization or shared state |

# 🗁 Step 1: Read the Complete Error Message

Start by collecting the complete error message and stack trace.

Example Node.js error:

```text
TypeError: Cannot read properties of undefined (reading 'email')
    at getUserEmail (/opt/backend/services/user.js:18:21)
    at processRequest (/opt/backend/controllers/user.js:42:12)
```

Example Python error:

```text
Traceback (most recent call last):
  File "app.py", line 25, in get_user
    return user.email
AttributeError: 'NoneType' object has no attribute 'email'
```

Example Java error:

```text
java.lang.NullPointerException:
Cannot invoke "String.length()" because "name" is null
```

Identify:

* Exception type.
* Error message.
* Source file.
* Line number.
* Function or method name.
* Request or job that triggered the error.
* Relevant input data.
* Runtime and application versions.

The first application-level stack frame is often a useful starting point, but inspect the complete stack trace to understand how execution reached that location.

# 🗁 Step 2: Inspect Application Logs

Application logs help identify when the error occurred and which operation triggered it.

For a systemd-managed application:

```bash
sudo journalctl -u my-backend.service -n 200
```

Follow logs continuously:

```bash
sudo journalctl -u my-backend.service -f
```

For Docker:

```bash
docker logs --tail 200 backend-container
```

For Kubernetes:

```bash
kubectl logs backend-pod
```

For a specific container in a multi-container Pod:

```bash
kubectl logs backend-pod -c backend
```

Look for:

* Exception type and message.
* Stack traces.
* Request identifiers.
* Input validation failures.
* Database errors.
* External service failures.
* Repeated error patterns.
* Application restarts.

Correlate the error timestamp with deployment events, configuration changes, and user requests.

Avoid logging passwords, authentication tokens, or sensitive personal information.

# 🗁 Step 3: Reproduce the Runtime Error

A reproducible failure is easier to investigate than an intermittent error.

Identify the operation that triggers the problem.

For an API endpoint:

```bash
curl -i http://localhost:3000/api/users/123
```

For a POST request:

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Example User","email":"user@example.com"}'
```

Try different input conditions:

* Valid input.
* Missing required fields.
* Empty values.
* Null values.
* Unexpected data types.
* Boundary values.
* Nonexistent resource identifiers.
* Large payloads.

Determine whether the error is:

* Consistent.
* Input-dependent.
* Environment-dependent.
* Intermittent.
* Related to application load.
* Limited to a particular user or endpoint.

Use a safe test environment whenever possible. Avoid reproducing destructive operations against production data.

# 🗁 Step 4: Inspect the Failing Code

Use the stack trace to locate the failing operation.

For example, this Node.js code may fail:

```javascript
function getUserEmail(user) {
    return user.email.toLowerCase();
}
```

If `user` is `null` or `undefined`, accessing `email` causes a runtime error.

A safer implementation validates the input:

```javascript
function getUserEmail(user) {
    if (!user || typeof user.email !== "string") {
        throw new Error("Valid user email is required");
    }

    return user.email.toLowerCase();
}
```

Check:

* Variable initialization.
* Function arguments.
* Return values.
* Object properties.
* Array access.
* Type conversions.
* Asynchronous operations.
* Error handling.
* External dependency responses.

Do not simply suppress the exception. Correct the invalid assumption or condition that caused it.

# 🗁 Step 5: Investigate Null and Undefined Values

Null-related errors are common in backend applications.

For example:

```javascript
const user = await findUser(userId);

console.log(user.email);
```

If the database query returns no matching user, `user` may be `null`.

Use explicit validation:

```javascript
const user = await findUser(userId);

if (!user) {
    throw new Error("User not found");
}

console.log(user.email);
```

In Python:

```python
user = find_user(user_id)

if user is None:
    raise ValueError("User not found")

print(user.email)
```

In Java:

```java
User user = userRepository.findById(userId)
    .orElseThrow(() -> new IllegalArgumentException("User not found"));
```

Check:

* Database query results.
* Optional values.
* Missing request fields.
* External API responses.
* Function return values.
* Uninitialized variables.
* Object lifecycle and initialization order.

Use meaningful application-specific exceptions rather than allowing unexpected null values to propagate through the application.

# 🗁 Step 6: Investigate Type Errors

Type errors occur when an operation receives a value of an unexpected type.

Example:

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}

console.log(calculateTotal("invalid", 5));
```

Validate input types before performing operations.

```javascript
function calculateTotal(price, quantity) {
    if (
        typeof price !== "number" ||
        typeof quantity !== "number" ||
        !Number.isFinite(price) ||
        !Number.isFinite(quantity)
    ) {
        throw new TypeError("Price and quantity must be finite numbers");
    }

    return price * quantity;
}
```

In Python:

```python
def calculate_total(price, quantity):
    if not isinstance(price, (int, float)):
        raise TypeError("Price must be numeric")

    if not isinstance(quantity, (int, float)):
        raise TypeError("Quantity must be numeric")

    return price * quantity
```

Check:

* API request validation.
* Database column types.
* JSON serialization and deserialization.
* Implicit type conversion.
* Function argument types.
* External API response schemas.

Use schema validation at application boundaries to prevent invalid data from reaching business logic.

# 🗁 Step 7: Investigate Database Runtime Exceptions

Database operations can generate runtime exceptions even when the database connection itself is working.

Common causes:

* Invalid SQL statements.
* Missing database tables or columns.
* Unique constraint violations.
* Foreign key violations.
* Invalid data types.
* Transaction failures.
* Query timeouts.
* Deadlocks.
* Unexpected query results.

For PostgreSQL, inspect recent database logs:

```bash
sudo journalctl -u postgresql -n 100
```

For MySQL:

```bash
sudo journalctl -u mysql -n 100
```

Inspect the database schema and compare it with the application models.

Check whether recent migrations were applied:

```bash
npm run migrate
```

The actual migration command depends on the application's framework.

For a failing query, reproduce it using a database client with representative test data.

Do not automatically rerun a failed transaction without understanding whether the operation is safe to repeat. Some operations may have partially completed or produced external side effects.

# 🗁 Step 8: Investigate File and Filesystem Exceptions

Runtime errors may occur when the application accesses files that are unavailable or inaccessible.

Example Python error:

```text
FileNotFoundError: [Errno 2] No such file or directory
```

Check the file:

```bash
ls -l /path/to/application/file
```

Check the current working directory:

```bash
pwd
```

Check permissions:

```bash
stat /path/to/application/file
```

Check the service account:

```bash
sudo systemctl cat my-backend.service
```

Common causes:

* Incorrect relative path.
* Missing deployment asset.
* Insufficient permissions.
* File deleted during execution.
* Incorrect volume mount.
* Invalid temporary directory.
* Disk space exhaustion.

Prefer explicitly configured storage paths and controlled file-access handling.

# 🗁 Step 9: Investigate Asynchronous Runtime Errors

Asynchronous operations introduce additional failure conditions.

In Node.js, an unhandled promise rejection may occur when a rejected promise has no appropriate error handler.

Problematic example:

```javascript
async function loadUser(userId) {
    const user = await database.findUser(userId);
    return user.email;
}
```

If the database operation fails or returns no user, the function may reject or throw an exception.

Use explicit error handling:

```javascript
async function loadUser(userId) {
    try {
        const user = await database.findUser(userId);

        if (!user) {
            throw new Error("User not found");
        }

        return user.email;
    } catch (error) {
        logger.error("Unable to load user", {
            userId,
            error: error.message
        });

        throw error;
    }
}
```

Check:

* Missing `await`.
* Unhandled promise rejections.
* Rejected promises in background tasks.
* Incorrect callback error handling.
* Operations that continue after request cancellation.
* Missing timeout handling.
* Errors lost between asynchronous layers.

For background workers, ensure failures are logged and the job's retry or failure policy is applied deliberately.

# 🗁 Step 10: Check External Service Failures

Backend applications frequently call external services.

Examples include:

* Payment gateways.
* Email services.
* Identity providers.
* Cloud storage.
* Third-party APIs.
* Message brokers.

An external service failure can surface as an application runtime exception.

Test network connectivity:

```bash
curl -I https://api.example.com/health
```

Check DNS resolution:

```bash
getent hosts api.example.com
```

Check a service port:

```bash
nc -vz api.example.com 443
```

Investigate:

* Connection timeouts.
* TLS certificate errors.
* Invalid credentials.
* Unexpected response formats.
* Rate limits.
* Service unavailability.
* Invalid request payloads.

Implement suitable timeouts, bounded retries, and controlled error handling.

Avoid unlimited retries, which can amplify failures and increase load on an already unhealthy dependency.

# 🗁 Step 11: Check Runtime Resource Exhaustion

Some runtime failures occur because the application cannot obtain sufficient system resources.

Common symptoms include:

* Out-of-memory errors.
* Process termination.
* Excessive garbage collection.
* File descriptor exhaustion.
* Thread exhaustion.
* Connection pool exhaustion.

Check memory:

```bash
free -h
```

Check CPU and process usage:

```bash
top
```

Inspect process memory:

```bash
ps aux --sort=-%mem | head
```

Check disk capacity:

```bash
df -h
```

Check open file descriptor limits:

```bash
ulimit -n
```

Inspect process limits:

```bash
cat /proc/PID/limits
```

Replace `PID` with the actual process ID.

Investigate whether the application:

* Retains unnecessary objects.
* Creates excessive concurrent operations.
* Opens files without closing them.
* Creates unbounded queues.
* Uses large in-memory data structures.
* Fails to release database connections.
* Performs expensive synchronous operations.

Resource exhaustion should be investigated separately from ordinary application exceptions.

# 🗁 Step 12: Investigate Concurrency and Race Conditions

Concurrency problems occur when multiple operations interact with shared state in an unsafe order.

A race condition may produce inconsistent or unpredictable results depending on execution timing.

Common causes:

* Multiple workers modifying the same record.
* Shared mutable objects.
* Incorrect synchronization.
* Duplicate background jobs.
* Concurrent file writes.
* Transaction conflicts.
* Improper locking.

Investigate:

* Request timestamps.
* Worker identifiers.
* Transaction boundaries.
* Database lock information.
* Shared-state access.
* Retry behavior.
* Duplicate processing.

Use database transactions, atomic operations, appropriate locking, or concurrency-safe data structures where necessary.

Do not assume that increasing the number of workers will solve a concurrency problem.

# 🗁 Step 13: Inspect Recent Code and Configuration Changes

Runtime failures may begin immediately after a deployment or configuration update.

Review recent changes:

```bash
git log --oneline -10
```

Inspect modified files:

```bash
git diff HEAD~1 HEAD
```

Check deployment history and configuration changes.

Investigate:

* Recent code commits.
* Dependency upgrades.
* Database migrations.
* Environment variable changes.
* API contract changes.
* Runtime upgrades.
* Infrastructure modifications.

If the issue is directly associated with a recent release, consider rolling back to the last known-good version according to the deployment procedure.

Before rollback, consider database migration compatibility and external side effects.

# 🗁 Step 14: Improve Exception Handling

Applications should handle expected failures explicitly and prevent sensitive internal details from reaching clients.

A simple Express error-handling middleware:

```javascript
function errorHandler(error, req, res, next) {
    logger.error("Request failed", {
        requestId: req.id,
        message: error.message,
        stack: error.stack
    });

    if (res.headersSent) {
        return next(error);
    }

    res.status(500).json({
        error: "Internal Server Error",
        requestId: req.id
    });
}
```

Register the middleware after application routes:

```javascript
app.use(errorHandler);
```

Good exception-handling practices include:

* Catch errors at appropriate application boundaries.
* Preserve useful error context.
* Log stack traces securely.
* Return consistent API error responses.
* Use meaningful HTTP status codes.
* Avoid exposing stack traces to clients.
* Do not silently ignore exceptions.
* Distinguish expected business errors from unexpected system failures.

# 🗁 Step 15: Verify the Correction

After fixing the runtime problem, verify the affected operation.

Test the application health endpoint:

```bash
curl -i http://localhost:3000/health
```

Test the previously failing endpoint:

```bash
curl -i http://localhost:3000/api/users/123
```

Run automated tests:

```bash
npm test
```

For Python:

```bash
python -m pytest
```

For Java Maven:

```bash
mvn verify
```

For .NET:

```bash
dotnet test
```

Check the latest logs:

```bash
sudo journalctl -u my-backend.service -n 100
```

Confirm that:

* The original error no longer occurs.
* Valid requests return expected responses.
* Invalid requests are handled correctly.
* Database operations work.
* Background jobs complete successfully.
* No new unhandled exceptions appear.
* Resource usage remains stable.
* The application remains healthy under normal workload.

# 🗁 Common Runtime Errors and Solutions

| Error | Likely cause | Corrective action |
|---|---|---|
| `TypeError` | Invalid data type or operation | Validate input and correct type handling |
| `ReferenceError` | Undefined identifier | Verify variable declaration and scope |
| `NullPointerException` | Null object reference | Validate object initialization and null handling |
| `AttributeError` | Missing object attribute | Verify object type and available attributes |
| `IndexError` | Invalid sequence index | Check bounds before accessing elements |
| `ZeroDivisionError` | Division by zero | Validate divisor before calculation |
| `FileNotFoundError` | Missing file or incorrect path | Verify file location and deployment contents |
| `DatabaseException` | Query or transaction failure | Inspect database logs and query details |
| `UnhandledPromiseRejection` | Unhandled asynchronous failure | Add appropriate rejection handling |
| `OutOfMemoryError` | Memory exhaustion | Investigate memory usage and allocation patterns |
| `TimeoutError` | Operation exceeded its deadline | Inspect dependency latency and timeout configuration |
| `Deadlock` | Conflicting concurrent operations | Investigate transaction ordering and locking |

# 🗁 Prevent Future Runtime Errors

**Input validation**

* Validate request payloads.
* Check required fields.
* Enforce expected data types.
* Validate boundary values.
* Reject malformed input before business logic execution.

**Application code quality**

* Handle null and undefined values.
* Use meaningful exceptions.
* Avoid unsafe type assumptions.
* Handle asynchronous failures.
* Keep functions focused and predictable.
* Review error-prone code paths.

**Database reliability**

* Validate database query results.
* Use transactions where appropriate.
* Handle constraint violations.
* Apply migrations consistently.
* Monitor query performance.

**Operational reliability**

* Configure structured logging.
* Monitor application health.
* Track resource utilization.
* Use request correlation IDs.
* Configure appropriate timeouts.
* Monitor background workers.
* Maintain deployment rollback procedures.

**Testing**

* Write unit tests for edge cases.
* Test invalid input.
* Test missing records.
* Test external dependency failures.
* Include integration tests.
* Run regression tests before deployment.

# 🗁 Troubleshooting Checklist

Use this checklist when a backend runtime error occurs.

* [ ] Capture the complete error message and stack trace.
* [ ] Identify the affected endpoint, function, or background task.
* [ ] Inspect application logs.
* [ ] Reproduce the failure safely.
* [ ] Identify the exact failing source-code location.
* [ ] Check null values and uninitialized objects.
* [ ] Validate data types and function arguments.
* [ ] Inspect database operations.
* [ ] Check file paths and permissions.
* [ ] Investigate asynchronous error handling.
* [ ] Check external service availability.
* [ ] Inspect CPU, memory, and file descriptor usage.
* [ ] Investigate concurrency problems.
* [ ] Review recent deployments and configuration changes.
* [ ] Apply a controlled correction.
* [ ] Run unit and integration tests.
* [ ] Verify API responses and background jobs.
* [ ] Monitor application stability.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Backend runtime errors occur when application code encounters an unexpected condition during execution.

Common causes include invalid input, null references, incorrect types, database exceptions, filesystem problems, asynchronous failures, external service errors, and resource exhaustion.

Start by examining the complete stack trace and application logs. Reproduce the failure, locate the failing operation, and investigate the data and dependencies involved.

Apply a targeted correction, add appropriate exception handling, and verify the affected functionality through automated tests and actual API requests.

Reliable runtime error handling should prevent unexpected failures from becoming uncontrolled application outages.
