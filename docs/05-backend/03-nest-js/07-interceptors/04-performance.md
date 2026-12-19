# NestJS Interceptor Performance

Performance optimization is the process of improving an application's responsiveness, throughput, resource utilization, and execution efficiency.

In NestJS applications, interceptors can help monitor and improve performance by providing reusable mechanisms for:

* Measuring request execution time.
* Detecting slow endpoints.
* Enforcing request timeouts.
* Caching frequently requested data.
* Avoiding unnecessary response transformations.
* Monitoring asynchronous operations.
* Recording performance metrics.
* Identifying inefficient request-response behavior.

Because interceptors wrap controller execution, they are useful for implementing application-wide performance monitoring.

However, interceptors should be designed carefully. An interceptor that performs expensive work on every request can become a performance bottleneck itself.

# 🗁 Understanding Request Performance

A typical HTTP request passes through several application layers.

```text
Incoming Request
       |
       v
    Middleware
       |
       v
     Guards
       |
       v
      Pipes
       |
       v
   Interceptors
       |
       v
 Controller Handler
       |
       v
    Services
       |
       v
    Database
       |
       v
  Response Processing
       |
       v
Outgoing Response
```

The total response time can be influenced by:

* Middleware execution.
* Authentication and authorization.
* Validation and transformation.
* Controller execution.
* Service operations.
* Database queries.
* External API calls.
* Response serialization.
* Network communication.

An interceptor can measure the execution time of the handler pipeline, but this measurement should not automatically be interpreted as the complete network round-trip time.

# 🗁 Measuring Request Execution Time

One of the simplest performance-monitoring techniques is measuring how long a request takes to complete its handler execution.

Node.js provides the `performance` API through `node:perf_hooks`.

Create:

`common/interceptors/performance.interceptor.ts`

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
export class PerformanceInterceptor
  implements NestInterceptor {

  private readonly logger = new Logger(
    PerformanceInterceptor.name,
  );

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    const request = context
      .switchToHttp()
      .getRequest();

    const method = request.method;
    const url = request.originalUrl ?? request.url;

    const startedAt = performance.now();

    return next.handle().pipe(
      finalize(() => {
        const duration =
          performance.now() - startedAt;

        this.logger.log({
          method,
          url,
          durationMs: Number(duration.toFixed(2)),
        });
      }),
    );
  }
}
```

`performance.now()` provides a high-resolution monotonic timestamp.

The `finalize()` operator executes when the handler Observable completes, errors, or is unsubscribed.

This makes it useful for measuring the handler pipeline's elapsed time regardless of its outcome.

# 🗁 Understanding Performance.now()

JavaScript provides different timing APIs.

| API | Purpose |
| --- | --- |
| `Date.now()` | Returns the current Unix timestamp in milliseconds |
| `performance.now()` | Returns a high-resolution monotonic timestamp |
| `process.hrtime.bigint()` | Returns a high-resolution monotonic time value in nanoseconds |

Example using `performance.now()`:

```typescript
import {
  performance,
} from 'node:perf_hooks';

const startedAt = performance.now();

// Perform an operation.

const duration = performance.now() - startedAt;

console.log(`Execution time: ${duration.toFixed(2)}ms`);
```

For elapsed-time measurement, prefer a monotonic clock because wall-clock time can change due to system clock adjustments.

# 🗁 Detecting Slow Requests

An endpoint that consistently takes several seconds to respond may indicate a performance problem.

A performance interceptor can identify requests exceeding a defined threshold.

```typescript
@Injectable()
export class SlowRequestInterceptor
  implements NestInterceptor {

  private readonly logger = new Logger(
    SlowRequestInterceptor.name,
  );

  private readonly thresholdMs = 1000;

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    const request = context
      .switchToHttp()
      .getRequest();

    const startedAt = performance.now();

    return next.handle().pipe(
      finalize(() => {
        const duration =
          performance.now() - startedAt;

        if (duration > this.thresholdMs) {
          this.logger.warn({
            method: request.method,
            url: request.originalUrl ?? request.url,
            durationMs: Number(duration.toFixed(2)),
            message: 'Slow request detected',
          });
        }
      }),
    );
  }
}
```

This interceptor logs requests that exceed one second.

The threshold should be based on the application's latency requirements rather than an arbitrary universal value.

# 🗁 Understanding Request Timeouts

A timeout limits how long an operation is allowed to run.

For example, an API endpoint may need to stop waiting when an external service takes too long.

RxJS provides the `timeout()` operator.

Example:

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  RequestTimeoutException,
} from '@nestjs/common';

import {
  timeout,
} from 'rxjs';

@Injectable()
export class TimeoutInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      timeout({
        first: 5000,
      }),
    );
  }
}
```

The interceptor applies a five-second limit to the first Observable emission.

If no value is emitted within that period, RxJS raises a timeout error.

NestJS applications should map timeout errors to an appropriate HTTP response.

One way is to use `catchError()`:

```typescript
import {
  catchError,
  timeout,
  throwError,
} from 'rxjs';

return next.handle().pipe(
  timeout({
    first: 5000,
  }),

  catchError((error) => {
    if (error.name === 'TimeoutError') {
      return throwError(
        () => new RequestTimeoutException(
          'Request processing timed out',
        ),
      );
    }

    return throwError(() => error);
  }),
);
```

The timeout operator does not necessarily cancel the underlying database query or external operation.

For reliable cancellation, the underlying operation must support cancellation, such as an `AbortSignal` or another cancellation mechanism.

# 🗁 Understanding Timeout Scope

A timeout applied to an interceptor's handler Observable has a specific scope.

It measures time until the first emitted value.

This distinction matters when handling:

* Ordinary HTTP responses.
* Long-running Observables.
* Server-Sent Events.
* Streaming responses.

For ordinary HTTP handlers that return a single result, a first-emission timeout is often appropriate.

For streaming endpoints, the timeout behavior should be designed separately.

A timeout between emissions can be implemented using different RxJS timeout configurations, depending on the intended behavior.

# 🗁 Implementing Response Caching

Caching stores previously computed results so that future requests can reuse them.

Without caching:

```text
Request
   |
   v
Controller
   |
   v
Service
   |
   v
Database
   |
   v
Response
```

With caching:

```text
Request
   |
   v
Cache Lookup
   |
   +----> Cache Hit
   |          |
   |          v
   |       Response
   |
   +----> Cache Miss
              |
              v
           Service
              |
              v
           Database
              |
              v
          Store Result
              |
              v
           Response
```

Caching can reduce:

* Database queries.
* Repeated computation.
* External API requests.
* Response latency.
* Application resource consumption.

However, caching introduces consistency and invalidation concerns.

# 🗁 Understanding NestJS Cache Manager

NestJS supports caching through `@nestjs/cache-manager`.

Install the package:

```bash
npm install @nestjs/cache-manager cache-manager
```

Register the cache module:

```typescript
import {
  CacheModule,
} from '@nestjs/cache-manager';

@Module({
  imports: [
    CacheModule.register({
      ttl: 60000,
      max: 100,
    }),
  ],
})
export class AppModule {}
```

The exact configuration and TTL units depend on the installed `cache-manager` version. In current versions, TTL is generally expressed in milliseconds.

This example configures a default expiration of 60 seconds and a maximum of 100 cached entries.

For production deployments with multiple application instances, use a shared cache store such as Redis rather than relying on separate in-memory caches.

# 🗁 Using Cache Interceptors

NestJS provides `CacheInterceptor` for caching HTTP responses.

Example:

```typescript
import {
  Controller,
  Get,
  UseInterceptors,
} from '@nestjs/common';

import {
  CacheInterceptor,
} from '@nestjs/cache-manager';

@Controller('products')
@UseInterceptors(CacheInterceptor)
export class ProductsController {
  @Get()
  findAll() {
    return this.productsService.findAll();
  }
}
```

The interceptor can reuse cached responses for supported requests.

By default, cache behavior is designed around eligible GET requests.

Cache keys and cache policies should be reviewed carefully when requests vary by user, tenant, locale, query parameters, or authorization context.

Never allow one user's private response to be served to another user through an insufficiently scoped cache key.

# 🗁 Customizing Cache Behavior

You can customize cache expiration for a specific endpoint.

NestJS provides `@CacheTTL()`.

```typescript
import {
  CacheTTL,
} from '@nestjs/cache-manager';

@Get()
@CacheTTL(30000)
findAll() {
  return this.productsService.findAll();
}
```

This configures a 30-second TTL in versions using millisecond-based cache TTL values.

You can also configure a custom cache key using `@CacheKey()`:

```typescript
import {
  CacheKey,
} from '@nestjs/cache-manager';

@Get()
@CacheKey('products:all')
findAll() {
  return this.productsService.findAll();
}
```

A custom key must uniquely represent the response being cached.

Avoid reusing a single key for different users or request variations when their results differ.

# 🗁 Understanding Cache Invalidation

Cache invalidation means removing or refreshing cached data when the underlying source changes.

For example:

```text
GET /products
     |
     v
Cache Result
     |
     v
Client Receives Products

PATCH /products/10
     |
     v
Update Database
     |
     v
Invalidate Product Cache
```

If the application does not invalidate stale entries, clients may receive outdated information.

Common invalidation strategies include:

* Time-based expiration.
* Explicit cache deletion.
* Cache replacement after updates.
* Event-driven invalidation.
* Versioned cache keys.

For example, when a product changes, invalidate the relevant product-list and product-detail cache entries.

Caching should be designed together with the application's data consistency requirements.

# 🗁 Understanding Request Deduplication

Multiple requests may trigger the same expensive operation at approximately the same time.

For example:

```text
Request A ----+
              |
Request B ----+----> Same Database Query
              |
Request C ----+
```

Without coordination, the application may execute the same query several times.

Request deduplication or single-flight processing allows concurrent requests to share one in-progress operation.

Conceptually:

```text
Request A ----+
              |
Request B ----+----> Shared Operation
              |           |
Request C ----+           v
                       One Result
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          Request A     Request B     Request C
```

This technique is especially useful for expensive cache misses and external API requests.

It is usually better implemented in a dedicated caching or service layer rather than as a generic response interceptor.

# 🗁 Avoiding Expensive Interceptor Operations

Interceptors execute as part of request processing.

An expensive interceptor can slow down every request within its scope.

Avoid:

* Synchronous filesystem operations.
* Large JSON serialization operations.
* Expensive cryptographic computations on every request without need.
* Repeated database queries for logging.
* Unnecessary deep cloning.
* Large response transformations.
* Blocking CPU-intensive calculations.

For example, avoid synchronous file access in an interceptor:

```typescript
// Avoid performing synchronous filesystem work
// for every incoming request.
```

Prefer asynchronous operations and dedicated services when additional work is necessary.

# 🗁 Measuring Response Size

Response size is another useful performance metric.

Large responses can increase:

* Serialization time.
* Memory usage.
* Network transfer time.
* Client-side processing time.

A simple response-size measurement can be performed by serializing the returned data.

```typescript
return next.handle().pipe(
  tap((data) => {
    const sizeBytes = Buffer.byteLength(
      JSON.stringify(data),
      'utf8',
    );

    this.logger.debug({
      sizeBytes,
      message: 'Response payload measured',
    });
  }),
);
```

This is a rough measurement of the serialized JSON payload.

It does not include HTTP headers, compression effects, transport framing, or the final network transfer size.

Avoid serializing very large responses solely for measurement because doing so can introduce significant CPU and memory overhead.

# 🗁 Monitoring Performance Metrics

Performance monitoring helps identify patterns across many requests.

Useful metrics include:

| Metric | Meaning |
| --- | --- |
| Request count | Number of requests |
| Request duration | Time spent processing requests |
| Error rate | Percentage of failed requests |
| Throughput | Requests processed per unit of time |
| Cache hit rate | Percentage of cache lookups served from cache |
| Response size | Amount of response data |
| Database latency | Time spent waiting for database operations |

A single request's execution time is useful for debugging.

Aggregated metrics are more useful for understanding application performance over time.

# 🗁 Understanding Percentile Latency

Average response time does not fully describe application performance.

Suppose an API receives 1,000 requests:

* Most requests complete in 50 milliseconds.
* A small number take several seconds.

The average can hide those slow requests.

Percentiles provide a more useful view.

| Metric | Meaning |
| --- | --- |
| p50 | 50% of requests complete within this time |
| p90 | 90% of requests complete within this time |
| p95 | 95% of requests complete within this time |
| p99 | 99% of requests complete within this time |

For example:

```text
p50 = 45ms
p90 = 120ms
p95 = 250ms
p99 = 1200ms
```

This indicates that most requests are fast, but the slowest one percent experience substantially higher latency.

Percentile measurements should be collected across many requests using a metrics or observability system.

# 🗁 Using Performance Metrics with OpenTelemetry

OpenTelemetry provides vendor-neutral observability instrumentation.

It supports:

* Distributed tracing.
* Metrics.
* Context propagation.
* Instrumentation.
* Exporting telemetry data.

In NestJS applications, OpenTelemetry can help identify which part of a request is responsible for latency.

For example:

```text
HTTP Request
     |
     v
NestJS Controller
     |
     v
User Service
     |
     v
Database Query
     |
     v
External API
```

A trace can record the duration of each operation.

This is more informative than measuring only the total controller execution time.

A typical production architecture may combine:

* Interceptors for application-level request logging.
* OpenTelemetry instrumentation for traces and metrics.
* A metrics backend for aggregation.
* A monitoring dashboard for visualization.

# 🗁 Performance Testing

Performance improvements should be measured rather than assumed.

Common testing techniques include:

**Load testing**

Measures behavior under an expected workload.

**Stress testing**

Pushes the application beyond normal capacity to identify breaking points.

**Spike testing**

Measures behavior during sudden traffic increases.

**Soak testing**

Runs sustained traffic over an extended period to identify gradual degradation.

Example tools:

* k6.
* Artillery.
* Apache JMeter.
* autocannon.

Useful measurements include:

* Requests per second.
* p50, p95, and p99 latency.
* Error rate.
* CPU utilization.
* Memory consumption.
* Database connection usage.

An interceptor can provide application-level timing information, while load-testing tools measure behavior from the client side.

# 🗁 Best Practices

* Measure performance before attempting optimization.
* Use `performance.now()` for elapsed-time measurement.
* Use `finalize()` to record handler lifecycle duration.
* Define realistic slow-request thresholds.
* Apply timeouts to operations with clear latency requirements.
* Ensure underlying operations support cancellation when cancellation is required.
* Cache only data with an appropriate consistency policy.
* Use cache keys that account for relevant request context.
* Invalidate stale cache entries after data changes.
* Avoid expensive synchronous work inside interceptors.
* Avoid serializing large responses unnecessarily.
* Monitor p95 and p99 latency, not only averages.
* Use distributed tracing to investigate cross-service latency.
* Validate improvements through load testing.
* Keep performance instrumentation lightweight.

# 🗁 Key Takeaways

* Interceptors can monitor and influence request performance.
* `performance.now()` provides high-resolution elapsed-time measurement.
* `finalize()` is useful for measuring handler lifecycle duration.
* RxJS `timeout()` can enforce time limits on Observable emissions.
* Timeouts do not automatically cancel underlying operations.
* Caching reduces repeated work and database access.
* `CacheInterceptor` supports HTTP response caching.
* Cache invalidation is essential for maintaining data freshness.
* Request deduplication can prevent duplicate concurrent operations.
* Response size and serialization can affect performance.
* Percentile latency provides a better view of slow requests than averages alone.
* OpenTelemetry helps investigate performance across distributed services.
* Load testing validates application performance under realistic workloads.

# 🗁 Practice Exercises

* Create a performance interceptor.
* Measure request execution time using `performance.now()`.
* Log requests exceeding a configurable threshold.
* Implement a timeout interceptor.
* Test timeout behavior with asynchronous handlers.
* Configure NestJS CacheModule.
* Apply CacheInterceptor to a GET endpoint.
* Configure custom cache keys and TTL values.
* Implement cache invalidation after updating a product.
* Compare in-memory caching with Redis-backed caching.
* Measure response payload size.
* Record request duration and error metrics.
* Collect p50, p95, and p99 latency measurements.
* Integrate OpenTelemetry instrumentation.
* Run load tests and identify slow endpoints.
* Compare application performance before and after optimization.

The objective is to build a performance-aware NestJS application using interceptors, caching, timeouts, metrics, and observability techniques.
