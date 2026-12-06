# Log Levels

Log levels, also called logging severity levels, classify log events according to their importance and impact. They help developers and operations teams distinguish routine application activity from warnings, failures, and critical system conditions.

A consistent log-level strategy makes logs easier to filter, search, monitor, and analyze. It also helps automated monitoring systems determine which events should trigger alerts.

# 🗁 Why Log Levels Matter

Without severity levels, a logging system may contain thousands of messages with no clear indication of which events require attention.

Log levels solve this problem by providing a standardized classification.

For example:

* An application starting successfully is informational.
* A deprecated configuration option is a warning.
* A database connection failure is an error.
* A system-wide failure that prevents the application from operating may be critical or fatal.

Log levels help with:

* Identifying important events quickly.
* Filtering logs during troubleshooting.
* Creating severity-based alerts.
* Reducing unnecessary log noise.
* Measuring application reliability.
* Prioritizing incident investigation.

# 🗁 Common Log Levels

The most common logging levels are:

| Level | Purpose | Example |
|---|---|---|
| TRACE | Extremely detailed execution information | Entering a specific function |
| DEBUG | Diagnostic information for developers | Database query parameters |
| INFO | Normal application events | Application started |
| WARN | Unexpected conditions that do not currently prevent operation | Retry limit approaching |
| ERROR | An operation failed | Database query failed |
| FATAL | A critical failure prevents continued operation | Application cannot initialize |

Not every logging framework supports all these levels. Some frameworks use `WARNING` instead of `WARN`, or `CRITICAL` instead of `FATAL`.

# 🗁 TRACE Level

TRACE is generally the most detailed logging level.

It records fine-grained information about program execution, such as:

* Function entry and exit.
* Detailed execution paths.
* Variable state transitions.
* Internal processing steps.
* Detailed protocol or request processing.

Example:

```text
2026-11-29T10:15:32Z TRACE Entering calculateTotal()
2026-11-29T10:15:32Z TRACE Item count: 3
2026-11-29T10:15:32Z TRACE Exiting calculateTotal()
```

TRACE is useful when investigating complex application behavior.

It can generate substantial log volume, so it is usually enabled selectively.

# 🗁 DEBUG Level

DEBUG records diagnostic information useful during development and troubleshooting.

Typical examples include:

* Configuration values that are safe to disclose.
* Database operation details.
* Request processing information.
* Cache hit and miss events.
* Internal application state.

Example:

```text
2026-11-29T10:15:32Z DEBUG Connecting to database host=db.internal
2026-11-29T10:15:33Z DEBUG Connection established
```

DEBUG is commonly enabled in development and staging environments. Production systems may enable it temporarily for specific services or investigations.

Sensitive information, including passwords and authentication tokens, must not be logged.

# 🗁 INFO Level

INFO records normal application events that are useful for understanding system activity.

Examples include:

* Application startup and shutdown.
* Successful user authentication.
* Completed background jobs.
* Successful deployment operations.
* Scheduled task execution.

Example:

```text
2026-11-29T10:15:32Z INFO Application started
2026-11-29T10:16:10Z INFO User authenticated userId=1024
2026-11-29T10:17:00Z INFO Scheduled job completed
```

INFO should provide meaningful operational visibility without producing excessive noise.

# 🗁 WARN Level

WARN identifies an unexpected condition that deserves attention but has not necessarily caused an operation to fail.

Examples include:

* API rate limits approaching.
* A temporary network interruption.
* Deprecated configuration options.
* High memory utilization.
* Failed operations that were successfully retried.

Example:

```text
2026-11-29T10:15:32Z WARN API rate limit approaching remaining=10
2026-11-29T10:16:20Z WARN Database connection retry attempt=2
```

Warnings can indicate conditions that may develop into production incidents if left unresolved.

# 🗁 ERROR Level

ERROR identifies a failure in an operation or component.

Examples include:

* Database queries failing.
* HTTP requests returning unexpected failures.
* External API requests timing out.
* File operations failing.
* Background jobs terminating unsuccessfully.

Example:

```text
2026-11-29T10:15:32Z ERROR Database connection failed
2026-11-29T10:16:10Z ERROR Payment processing failed transactionId=TX-1024
```

An ERROR event does not always mean the entire application is unavailable. A single request or background operation may fail while the rest of the system continues operating.

# 🗁 FATAL Level

FATAL represents a severe failure that prevents an application or critical component from continuing normal operation.

Examples include:

* Required configuration is missing.
* Application initialization fails.
* Essential infrastructure dependencies are unavailable.
* A critical internal invariant is violated.

Example:

```text
2026-11-29T10:15:32Z FATAL Application initialization failed
```

Some logging frameworks call this level `CRITICAL` or `SEVERE`.

Not all applications need a separate FATAL level. In many systems, ERROR is sufficient for recording failures, while process exit status and monitoring communicate whether the application stopped.

# 🗁 Log Level Hierarchy

Logging levels are usually ordered from least severe to most severe.

```text
TRACE
  |
DEBUG
  |
INFO
  |
WARN
  |
ERROR
  |
FATAL
```

When a logging threshold is configured, events at that level and above are generally recorded.

For example, if the threshold is `WARN`, the logger typically records:

* WARN
* ERROR
* FATAL

It excludes:

* TRACE
* DEBUG
* INFO

This allows operators to control the amount of generated log data.

# 🗁 Logging Thresholds

A logging threshold determines the minimum severity level that should be processed.

| Configured Threshold | Recorded Levels |
|---|---|
| TRACE | TRACE, DEBUG, INFO, WARN, ERROR, FATAL |
| DEBUG | DEBUG, INFO, WARN, ERROR, FATAL |
| INFO | INFO, WARN, ERROR, FATAL |
| WARN | WARN, ERROR, FATAL |
| ERROR | ERROR, FATAL |
| FATAL | FATAL |

Actual behavior can vary by logging framework and configuration.

Example using a generic configuration:

```yaml
logging:
  level:
    root: INFO
    application: DEBUG
    database: WARN
```

This configuration expresses different thresholds for different components:

* Root logging records INFO and more severe events.
* Application logging records DEBUG and more severe events.
* Database logging records WARN and more severe events.

# 🗁 Log Levels in Node.js

Node.js provides basic console methods for different kinds of messages.

```javascript
console.debug("Debugging application state");

console.info("Application started");

console.warn("Memory usage is increasing");

console.error("Database connection failed");
```

The built-in console API does not provide a universal TRACE or FATAL severity system. For production applications, structured logging libraries such as Pino and Winston provide more advanced level management.

Example with Pino:

```javascript
import pino from "pino";

const logger = pino({
  level: process.env.LOG_LEVEL || "info"
});

logger.trace("Entering request handler");

logger.debug("Processing request");

logger.info("Application started");

logger.warn("API rate limit approaching");

logger.error("Database connection failed");

logger.fatal("Application cannot continue");
```

The configured threshold determines which messages are emitted.

# 🗁 Log Levels in Python

Python's standard `logging` module provides the following commonly used levels:

| Python Level | Numeric Value |
|---|---:|
| DEBUG | 10 |
| INFO | 20 |
| WARNING | 30 |
| ERROR | 40 |
| CRITICAL | 50 |

Python does not define TRACE as a built-in logging level.

Example:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

logging.debug("Debugging application state")
logging.info("Application started")
logging.warning("API rate limit approaching")
logging.error("Database connection failed")
logging.critical("Application cannot continue")
```

Because the threshold is INFO, DEBUG messages are filtered out.

# 🗁 Choosing the Appropriate Log Level

Use the following guidelines when deciding which severity level to assign:

| Situation | Recommended Level |
|---|---|
| Detailed function execution | TRACE |
| Diagnostic variable information | DEBUG |
| Application startup | INFO |
| Successful background task | INFO |
| Temporary retry | WARN |
| Deprecated configuration | WARN |
| Failed API request | ERROR |
| Failed database operation | ERROR |
| Application cannot initialize | FATAL or CRITICAL |

A useful rule is to classify an event based on its operational impact rather than how dramatic its message sounds.

For example, a failed request caused by invalid user input may not represent a server-side ERROR. It may be better recorded as an informational or security-relevant event, depending on the application's logging policy.

# 🗁 Logging Level Best Practices

**Use Levels Consistently**

Define a logging policy so that different services classify similar events in the same way.

**Avoid Overusing ERROR**

If every expected validation failure is logged as ERROR, dashboards and alerts become noisy.

**Keep DEBUG and TRACE Controlled**

Detailed diagnostic messages can generate large volumes of data and expose internal implementation details.

**Use WARN for Recoverable Problems**

Warnings should identify conditions that deserve attention without incorrectly implying that the entire system has failed.

**Include Context**

A severity level alone is not enough. Include service names, request IDs, error codes, and relevant operational context.

**Configure Production Thresholds Carefully**

INFO is a common production baseline, but the appropriate threshold depends on the application's observability requirements.

**Separate Logging from Alerting Policy**

Not every ERROR requires an immediate incident alert. Alerting should consider event frequency, impact, and service health.

# 🗁 Practical Example: Severity-Based Logging

Consider an API handling payment requests:

```javascript
function processPayment(payment) {
  if (!payment) {
    logger.warn("Payment request received without payment data");
    return;
  }

  logger.info("Payment processing started", {
    paymentId: payment.id
  });

  try {
    // Perform payment processing.

    logger.info("Payment processing completed", {
      paymentId: payment.id
    });
  } catch (error) {
    logger.error("Payment processing failed", {
      paymentId: payment.id,
      errorCode: error.code
    });
  }
}
```

This example distinguishes between an invalid request, normal processing events, and an actual processing failure.

A production implementation should also ensure that payment details and other sensitive information are excluded from logs.

# 🗁 Common Mistakes

| Mistake | Why It Is a Problem |
|---|---|
| Logging everything as INFO | Makes important events difficult to identify |
| Using ERROR for expected conditions | Creates noisy alerts |
| Using DEBUG in production indefinitely | Increases storage costs and may expose internal details |
| Inconsistent severity definitions | Makes cross-service analysis unreliable |
| Logging errors without context | Makes troubleshooting difficult |
| Treating every ERROR as a critical incident | Causes unnecessary alerts |
| Ignoring warnings | Allows potential failures to develop unnoticed |

# 🗁 Key Takeaways

* Log levels classify events by severity and operational importance.
* TRACE and DEBUG provide detailed diagnostic information.
* INFO records normal application activity.
* WARN identifies unexpected but potentially recoverable conditions.
* ERROR records failed operations.
* FATAL or CRITICAL represents failures that prevent continued operation.
* Logging thresholds control which events are emitted.
* Consistent severity policies improve troubleshooting, monitoring, and alert quality.
