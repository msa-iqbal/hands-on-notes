# NestJS Interceptor Logging

Logging is the process of recording application events, requests, responses, errors, and operational information.

In backend applications, logging helps developers understand:

* What happened inside the application.
* Which endpoint received a request.
* How long a request took.
* Whether an operation succeeded or failed.
* Where an error occurred.
* Which component produced an event.
* How the application behaves in production.

NestJS interceptors provide a convenient way to implement request-response logging without repeating logging code inside every controller.

A logging interceptor can observe the request before the controller handler executes and record the result after the handler completes.

# 🗁 Why Use an Interceptor for Logging?

Without an interceptor, developers may add logging statements to individual controllers.

Example:

```typescript
@Get('users')
findAll() {
  console.log('GET /users');

  const users = this.usersService.findAll();

  console.log('Users retrieved');

  return users;
}
```

Repeating this logic across many controllers creates several problems:

* Duplicated code.
* Inconsistent log formats.
* Difficult maintenance.
* Missing request information.
* Inconsistent execution-time measurement.

An interceptor centralizes this behavior.

```text
Incoming Request
       |
       v
Logging Interceptor
       |
       | Record Request
       v
Controller Handler
       |
       | Execute Business Logic
       v
Logging Interceptor
       |
       | Record Completion
       v
Outgoing Response
```

The controller can focus on business logic while the interceptor handles logging.

# 🗁 Understanding NestJS Logger

NestJS provides a built-in `Logger` class.

Import it from:

```typescript
import {
  Logger,
} from '@nestjs/common';
```

Example:

```typescript
import {
  Injectable,
  Logger,
} from '@nestjs/common';

@Injectable()
export class UsersService {
  private readonly logger = new Logger(UsersService.name);

  findAll() {
    this.logger.log('Retrieving users');

    return [];
  }
}
```

The logger supports several logging levels.

| Method | Purpose |
| --- | --- |
| `log()` | General application information |
| `error()` | Errors and failures |
| `warn()` | Potentially problematic situations |
| `debug()` | Detailed debugging information |
| `verbose()` | Highly detailed diagnostic information |
| `fatal()` | Critical failures |

Example:

```typescript
this.logger.log('Application started');

this.logger.warn('High memory usage detected');

this.logger.error('Database connection failed');

this.logger.debug('Processing request metadata');

this.logger.verbose('Detailed execution information');

this.logger.fatal('Critical application failure');
```

Logging levels help separate routine events from important operational problems.

# 🗁 Creating a Basic Logging Interceptor

Create:

`common/interceptors/logging.interceptor.ts`

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  Logger,
} from '@nestjs/common';

import {
  tap,
} from 'rxjs';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(
    LoggingInterceptor.name,
  );

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    const request = context
      .switchToHttp()
      .getRequest();

    const { method, url } = request;

    const startedAt = Date.now();

    this.logger.log(
      `Incoming Request: ${method} ${url}`,
    );

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - startedAt;

        this.logger.log(
          `Completed Request: ${method} ${url} - ${duration}ms`,
        );
      }),
    );
  }
}
```

The interceptor performs these operations:

* Retrieves the HTTP request.
* Reads the HTTP method and URL.
* Records the request start time.
* Logs the incoming request.
* Executes the controller handler.
* Measures elapsed time.
* Logs successful completion.

Example output:

```text
[Nest] 12345 - LOG [LoggingInterceptor] Incoming Request: GET /users

[Nest] 12345 - LOG [LoggingInterceptor] Completed Request: GET /users - 24ms
```

# 🗁 Understanding Execution-Time Measurement

Execution-time measurement helps identify slow endpoints.

Use `Date.now()` to record the start and end timestamps.

```typescript
const startedAt = Date.now();

return next.handle().pipe(
  tap(() => {
    const duration = Date.now() - startedAt;

    this.logger.log(
      `Request completed in ${duration}ms`,
    );
  }),
);
```

For more precise elapsed-time measurement, Node.js provides `performance.now()`.

```typescript
import {
  performance,
} from 'node:perf_hooks';

const startedAt = performance.now();

return next.handle().pipe(
  tap(() => {
    const duration = performance.now() - startedAt;

    this.logger.log(
      `Request completed in ${duration.toFixed(2)}ms`,
    );
  }),
);
```

`performance.now()` uses a high-resolution monotonic clock, making it suitable for measuring elapsed time.

For application performance monitoring, remember that handler execution time is not necessarily the same as total network response time.

# 🗁 Logging Successful and Failed Requests

The `tap()` operator can observe successful emissions, but it does not handle errors by itself.

Use `catchError()` to observe failed executions.

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  Logger,
} from '@nestjs/common';

import {
  catchError,
  throwError,
  tap,
} from 'rxjs';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(
    LoggingInterceptor.name,
  );

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    const request = context
      .switchToHttp()
      .getRequest();

    const { method, url } = request;

    const startedAt = Date.now();

    this.logger.log(
      `Request started: ${method} ${url}`,
    );

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - startedAt;

        this.logger.log(
          `Request succeeded: ${method} ${url} - ${duration}ms`,
        );
      }),

      catchError((error) => {
        const duration = Date.now() - startedAt;

        this.logger.error(
          `Request failed: ${method} ${url} - ${duration}ms`,
          error.stack,
        );

        return throwError(() => error);
      }),
    );
  }
}
```

The interceptor:

* Logs successful handler execution.
* Logs errors raised during handler execution.
* Preserves the original error by rethrowing it.

This is important because logging should not silently convert failed requests into successful responses.

# 🗁 Understanding Finalize

RxJS provides the `finalize()` operator.

It executes when the Observable terminates, whether through completion, error, or unsubscription.

This makes it useful for cleanup and recording elapsed time.

Example:

```typescript
import {
  finalize,
} from 'rxjs';

return next.handle().pipe(
  finalize(() => {
    const duration = Date.now() - startedAt;

    this.logger.log(
      `Request lifecycle finished in ${duration}ms`,
    );
  }),
);
```

Unlike `tap()`'s completion callback, `finalize()` also runs when the Observable terminates with an error or is unsubscribed.

A useful distinction:

| Operator | Behavior |
| --- | --- |
| `tap()` | Observes values, completion, and errors |
| `catchError()` | Handles an error and may replace or rethrow it |
| `finalize()` | Runs cleanup when execution terminates |

# 🗁 Logging HTTP Status Codes

A logging interceptor may need to record the HTTP response status.

The Express response object exposes `statusCode`.

Example:

```typescript
const response = context
  .switchToHttp()
  .getResponse();

return next.handle().pipe(
  finalize(() => {
    this.logger.log(
      `HTTP ${response.statusCode}`,
    );
  }),
);
```

This works with the Express HTTP adapter.

If the application supports multiple NestJS HTTP adapters, avoid assuming Express-specific APIs everywhere.

Also, an interceptor's `finalize()` callback records lifecycle termination, not necessarily successful delivery of the response to the remote client.

# 🗁 Understanding Structured Logging

Structured logging records information as organized fields rather than relying only on free-form text.

Traditional log:

```text
GET /users completed in 24ms
```

Structured log:

```json
{
  "level": "info",
  "method": "GET",
  "url": "/users",
  "durationMs": 24,
  "message": "Request completed"
}
```

Structured logs are easier to:

* Search.
* Filter.
* Aggregate.
* Analyze.
* Send to monitoring systems.
* Correlate with distributed traces.

A simple structured logger can use JSON output.

```typescript
const logEntry = {
  level: 'info',
  method,
  url,
  durationMs: duration,
  message: 'Request completed',
};

this.logger.log(
  JSON.stringify(logEntry),
);
```

For production systems, use a dedicated structured logging library rather than manually formatting every log entry.

# 🗁 Creating a Structured Logging Interceptor

Example:

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  Logger,
} from '@nestjs/common';

import {
  finalize,
} from 'rxjs';

import {
  performance,
} from 'node:perf_hooks';

@Injectable()
export class StructuredLoggingInterceptor
  implements NestInterceptor {

  private readonly logger = new Logger(
    StructuredLoggingInterceptor.name,
  );

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    const request = context
      .switchToHttp()
      .getRequest();

    const response = context
      .switchToHttp()
      .getResponse();

    const startedAt = performance.now();

    const method = request.method;
    const url = request.originalUrl ?? request.url;

    return next.handle().pipe(
      finalize(() => {
        const durationMs = Number(
          (performance.now() - startedAt).toFixed(2),
        );

        const entry = {
          level: 'info',
          method,
          url,
          statusCode: response.statusCode,
          durationMs,
          message: 'HTTP request completed',
        };

        this.logger.log(
          JSON.stringify(entry),
        );
      }),
    );
  }
}
```

This example is designed for an Express-based NestJS application.

It records a structured request-completion event.

For accurate error classification, combine interceptor logging with an exception filter or centralized observability layer.

# 🗁 Understanding Request Correlation IDs

In distributed applications, a single user operation may generate requests across several services.

A correlation ID helps associate related logs.

Example:

```text
Frontend
   |
   | Request ID: req-123
   v
API Gateway
   |
   | Request ID: req-123
   v
User Service
   |
   | Request ID: req-123
   v
Database Service
```

Without a correlation ID, identifying related events across services can be difficult.

A correlation ID can be:

* Generated by the application.
* Received from a trusted upstream service.
* Propagated to downstream services.

A basic interceptor can retrieve a request ID established by middleware:

```typescript
const requestId = request.requestId;

this.logger.log({
  requestId,
  method: request.method,
  url: request.url,
});
```

For a complete implementation, use middleware or an established tracing integration to generate and propagate request context consistently.

Do not blindly trust arbitrary client-provided identifiers for security decisions.

# 🗁 Avoiding Sensitive Information in Logs

Logging is useful, but careless logging can expose confidential information.

Avoid logging:

* Passwords.
* Access tokens.
* Refresh tokens.
* Authorization headers.
* Session identifiers.
* API secrets.
* Private keys.
* Sensitive personal information.
* Full payment-card details.

For example, avoid this:

```typescript
this.logger.log(
  JSON.stringify(request.headers),
);
```

Request headers may contain authentication credentials.

Instead, select only safe fields:

```typescript
this.logger.log({
  method: request.method,
  url: request.url,
  userAgent: request.headers['user-agent'],
});
```

Even URLs and user-agent values should be reviewed for sensitive data before logging.

For example, query parameters can contain email addresses, access tokens, or other confidential information.

Use allowlists and redaction policies when recording request metadata.

# 🗁 Registering the Logging Interceptor Globally

For application-wide logging, register the interceptor using `APP_INTERCEPTOR`.

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  APP_INTERCEPTOR,
} from '@nestjs/core';

import {
  StructuredLoggingInterceptor,
} from './common/interceptors/structured-logging.interceptor';

@Module({
  providers: [
    {
      provide: APP_INTERCEPTOR,
      useClass: StructuredLoggingInterceptor,
    },
  ],
})
export class AppModule {}
```

This automatically applies the interceptor across the application.

It also allows dependency injection into the interceptor.

# 🗁 Logging with a Dedicated Logging Library

NestJS's built-in logger is useful for basic application logging.

Production applications may require additional capabilities:

* Structured JSON logging.
* Log levels and filtering.
* Log rotation.
* Multiple output transports.
* Centralized log aggregation.
* Request context.
* Redaction.
* Integration with monitoring systems.

Common Node.js logging libraries include:

* Pino.
* Winston.

For high-throughput Node.js services, Pino is a popular structured logging option.

Example installation:

```bash
npm install nestjs-pino pino-http
```

A typical NestJS integration uses `LoggerModule`:

```typescript
import {
  LoggerModule,
} from 'nestjs-pino';

@Module({
  imports: [
    LoggerModule.forRoot({
      pinoHttp: {
        level: process.env.LOG_LEVEL ?? 'info',
      },
    }),
  ],
})
export class AppModule {}
```

Use the logging library's documented integration and configuration for the installed version.

When using a dedicated HTTP logger, avoid duplicating the same request logs in multiple interceptors unless each log has a distinct purpose.

# 🗁 Logging Levels in Different Environments

Different environments often require different logging configurations.

| Environment | Typical logging level |
| --- | --- |
| Development | `debug` |
| Testing | `error` or controlled test output |
| Staging | `info` |
| Production | `info` or `warn` |

The correct production level depends on the application's operational requirements.

Example:

```typescript
const logLevel =
  process.env.LOG_LEVEL ?? 'info';
```

Configure logging through environment variables instead of changing source code for each environment.

# 🗁 Logging Interceptor vs Middleware

Both middleware and interceptors can participate in request logging, but their capabilities differ.

| Middleware | Interceptor |
| --- | --- |
| Executes before route handler processing | Wraps handler execution |
| Works with request and response objects | Uses execution context and handler Observable |
| Can modify request and response | Can transform handler results |
| Does not naturally observe returned handler values | Can observe returned handler values |
| Useful for incoming request logging | Useful for request-response lifecycle logging |

A common design uses middleware to establish request context and an interceptor to measure handler execution and record completion.

# 🗁 Testing Logging Interceptors

Logging interceptors should be tested for:

* Request method extraction.
* URL extraction.
* Successful handler completion.
* Error logging.
* Execution-time measurement.
* Status-code recording.
* Correlation ID propagation.
* Sensitive-data redaction.

A useful test should verify that:

* The interceptor calls `next.handle()`.
* The expected logging methods are invoked.
* Errors are rethrown rather than swallowed.
* Finalization logic executes on completion and error.

Use mocked loggers and handler Observables to test the interceptor independently of the entire HTTP server.

# 🗁 Best Practices

* Use structured logging in production.
* Keep request logging centralized.
* Record request method, route, status, and execution duration.
* Use correlation IDs across services.
* Avoid logging credentials and sensitive request data.
* Use a consistent logging format.
* Configure log levels through environment variables.
* Use `finalize()` for lifecycle-completion measurements.
* Preserve errors when logging failed requests.
* Avoid duplicate logging from multiple layers.
* Use a dedicated logging library for advanced production requirements.
* Integrate logs with centralized observability systems.
* Apply retention and access-control policies to stored logs.

# 🗁 Key Takeaways

* Logging records application events and request activity.
* NestJS provides a built-in `Logger`.
* Interceptors centralize request-response logging.
* `tap()` observes successful Observable emissions.
* `catchError()` can log and rethrow failures.
* `finalize()` runs when an Observable terminates or is unsubscribed.
* `performance.now()` provides high-resolution elapsed-time measurement.
* Structured logs are easier to search and analyze.
* Correlation IDs help connect logs across services.
* Sensitive credentials must not be exposed in logs.
* Pino and Winston provide advanced logging capabilities.

# 🗁 Practice Exercises

* Create a basic logging interceptor.
* Log incoming HTTP methods and URLs.
* Measure request execution time.
* Log successful requests.
* Log failed requests without swallowing exceptions.
* Use `finalize()` to record request lifecycle completion.
* Record HTTP response status codes.
* Create JSON-formatted structured logs.
* Add request correlation IDs.
* Implement sensitive-field redaction.
* Register the logging interceptor globally.
* Configure different logging levels for development and production.
* Integrate Pino with a NestJS application.
* Test successful and failed request logging.

The objective is to build a consistent logging architecture in NestJS using interceptors, structured logs, execution-time measurement, and request correlation.
