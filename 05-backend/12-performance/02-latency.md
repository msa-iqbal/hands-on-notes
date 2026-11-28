# Latency

Latency is the amount of time required for an operation, request, or communication to complete.

In backend development, latency is one of the most important performance characteristics because it directly affects how quickly users receive responses from an application.

For example, when a user opens an e-commerce product page, several operations may occur:

* The browser sends an HTTP request.
* The backend authenticates the request.
* The application retrieves product information.
* The database executes queries.
* The application processes the results.
* The backend sends an HTTP response.

The time spent across these operations contributes to the overall response latency.

Understanding latency helps developers identify slow operations, improve API responsiveness, and build applications that remain responsive under load.

# 🗁 What Is Latency?

Latency measures the elapsed time between an operation starting and the relevant completion or response event.

It is commonly measured in:

* Nanoseconds (ns).
* Microseconds (µs).
* Milliseconds (ms).
* Seconds (s).

For backend applications, milliseconds are commonly used.

Example:

```text
Request Received: 10:00:00.000
Response Sent:    10:00:00.150

Latency = 150ms
```

Lower latency generally indicates a faster operation.

However, acceptable latency depends on the operation and its requirements.

For example:

| Operation | Example Latency Target |
| --- | ---: |
| In-memory lookup | Microseconds |
| Redis lookup | Sub-millisecond to a few milliseconds |
| Database query | A few milliseconds to tens of milliseconds |
| Internal API request | Tens of milliseconds |
| External API request | Tens to hundreds of milliseconds |
| Large file processing | Seconds or longer |

These are illustrative targets, not universal guarantees.

# 🗁 Latency vs Response Time

Latency and response time are closely related, but their measurement boundaries can differ.

**Latency** generally describes the delay associated with an operation or communication.

**Response Time** describes the elapsed time between a request being submitted and its response being received.

For an HTTP request, client-observed response time may include:

```text
Client
  |
  | DNS Lookup
  |
  | TCP Connection
  |
  | TLS Handshake
  |
  | HTTP Request
  |
  v
Backend Server
  |
  | Authentication
  |
  | Business Logic
  |
  | Database Query
  |
  | Response Generation
  |
  v
Client Receives Response
```

The server may report 100ms of request-processing duration while the client observes 180ms of total response time.

The difference can come from DNS, connection establishment, network transmission, and other client-side overhead.

Always define the measurement boundary when discussing latency.

# 🗁 Types of Latency

Different system components introduce different forms of latency.

**Network Latency**

Time required for data to travel between network endpoints.

It is affected by:

* Physical distance.
* Network routing.
* Congestion.
* Packet loss.
* Network equipment.
* Connection quality.

**Application Latency**

Time spent processing application-level operations.

It may include:

* Authentication.
* Validation.
* Business logic.
* Serialization.
* Middleware execution.

**Database Latency**

Time associated with database operations.

Common causes include:

* Slow queries.
* Missing indexes.
* Lock contention.
* Connection pool exhaustion.
* Disk I/O.
* Large result sets.

**Disk Latency**

Time required to complete storage operations.

It can affect:

* File uploads.
* File downloads.
* Database storage.
* Logging.
* Backup operations.

**Queue Latency**

Time a message or job spends waiting before processing begins.

For example, a background job might wait 500ms in a queue before a worker starts executing it.

**External Service Latency**

Time spent waiting for an external dependency.

Examples include:

* Payment gateways.
* Email providers.
* Authentication services.
* Third-party APIs.

# 🗁 Network Latency

Network latency describes the delay involved in communication between two endpoints.

A common measurement is Round-Trip Time (RTT).

RTT measures the time between sending a packet and receiving its corresponding response.

Example:

```text
Client                       Server
  |                            |
  |-------- Request ---------->|
  |                            |
  |<------- Response ----------|
  |                            |
  |                            |

RTT = Request and response elapsed time
```

RTT is commonly measured using tools such as `ping`.

```bash
ping example.com
```

Example output:

```text
64 bytes from example.com:
icmp_seq=1 ttl=55 time=32.4 ms
```

The reported `time` represents the measured round-trip time for that ICMP exchange.

Network latency is influenced by:

* Physical distance.
* Routing paths.
* Network congestion.
* Intermediate network devices.
* Transmission delays.
* Propagation delays.
* Packet processing.

RTT is not necessarily equal to application request latency because an HTTP request may involve additional connection setup, server processing, and protocol overhead.

# 🗁 One-Way Latency vs Round-Trip Time

**One-Way Latency**

Measures the time required for data to travel from one endpoint to another.

```text
Client --------------------> Server

One-way latency = 25ms
```

**Round-Trip Time**

Measures the time required for a request or packet to travel to another endpoint and for a response to return.

```text
Client --------------------> Server
Client <-------------------- Server

RTT = 50ms
```

RTT is easier to measure in many environments because both transmission directions are included in a single measurement.

Accurate one-way latency measurement requires synchronized clocks or specialized measurement techniques.

One-way latency is not always exactly half of RTT because the two directions may have different network delays.

# 🗁 Latency Breakdown

A backend request may pass through multiple stages.

Understanding the duration of each stage helps identify where time is being spent.

Example:

```text
HTTP Request
     |
     v
Authentication       10ms
     |
     v
Validation             5ms
     |
     v
Business Logic        15ms
     |
     v
Database Query        80ms
     |
     v
Serialization         10ms
     |
     v
Response Sent

Total Application Duration = 120ms
```

The database query contributes the largest portion of this example's application duration.

Optimizing a 5ms validation operation would have a smaller effect than investigating the 80ms database operation.

This is why request tracing and performance profiling are important.

# 🗁 Latency Distribution

Latency is not a single fixed value.

Different requests can take different amounts of time because of:

* Different query complexity.
* Cache hits and misses.
* Database load.
* Network conditions.
* Request payload size.
* CPU scheduling.
* Garbage collection.
* External dependencies.

Consider these request durations:

```text
Request A:  20ms
Request B:  25ms
Request C:  30ms
Request D:  35ms
Request E:  40ms
Request F:  45ms
Request G:  50ms
Request H:  60ms
Request I:  80ms
Request J: 500ms
```

Most requests complete quickly, but one request is significantly slower.

A single average cannot adequately describe this distribution.

# 🗁 Latency Percentiles

Percentiles describe the distribution of request durations.

They are essential for understanding typical and unusually slow requests.

| Percentile | Interpretation |
| --- | --- |
| P50 | 50% of requests complete within this duration |
| P75 | 75% complete within this duration |
| P90 | 90% complete within this duration |
| P95 | 95% complete within this duration |
| P99 | 99% complete within this duration |
| P99.9 | 99.9% complete within this duration |

Example:

```text
P50:  40ms
P75:  55ms
P90:  80ms
P95: 120ms
P99: 350ms
```

This indicates that most requests are relatively fast, but a small percentage take considerably longer.

**P50 Latency**

Represents the median request duration.

It is useful for understanding typical user experience.

**P95 Latency**

Represents the duration within which 95% of requests complete.

It is commonly used in service-level objectives.

**P99 Latency**

Highlights slower requests and helps identify tail-latency problems.

Percentiles should be calculated from appropriate distributions or histogram data. Averaging percentiles from separate instances or time windows does not generally produce a valid combined percentile.

# 🗁 Tail Latency

Tail latency refers to the slowest portion of a latency distribution.

It is commonly examined using P95, P99, and P99.9 measurements.

Tail latency is especially important in distributed systems.

Consider a backend endpoint that calls multiple services:

```text
API Gateway
    |
    +---- User Service        20ms
    |
    +---- Product Service     35ms
    |
    +---- Inventory Service  600ms
    |
    +---- Pricing Service     25ms
    |
    v
Combined Response
```

If the API must wait for every service, the slow inventory service can dominate the overall response time.

Common causes of tail latency include:

* Uneven workload distribution.
* Slow database queries.
* Garbage collection pauses.
* CPU contention.
* Network congestion.
* Queue backlogs.
* Resource exhaustion.
* Slow external services.
* Lock contention.

# 🗁 Latency Budgets

A latency budget defines how much time each operation is allowed to consume within an overall response-time target.

Suppose an API has a 300ms response-time objective.

Its budget could be divided as follows:

| Operation | Budget |
| --- | ---: |
| Authentication | 20ms |
| Validation | 10ms |
| Business Logic | 40ms |
| Database Operations | 120ms |
| External Services | 60ms |
| Serialization and Other Work | 20ms |
| Remaining Margin | 30ms |
| **Total** | **300ms** |

This breakdown helps teams establish expectations for individual components.

Latency budgets are useful for:

* API design.
* Microservice architecture.
* Database optimization.
* External dependency management.
* Performance testing.
* Production monitoring.

A latency budget is a planning tool, not a guarantee that each component will always consume its assigned duration.

# 🗁 Causes of High Latency

High latency can originate from many parts of a backend system.

**Inefficient Algorithms**

An algorithm with unnecessary computational complexity can increase processing time as input size grows.

**Slow Database Queries**

Missing indexes, expensive joins, and inefficient query patterns can increase database latency.

**N+1 Queries**

Executing one query for a collection and then another query for every individual record creates unnecessary database round trips.

**External API Dependencies**

A slow third-party service can delay the entire request.

**Synchronous Blocking Operations**

Blocking operations prevent the Node.js event loop from processing other callbacks.

**Excessive Network Communication**

Repeated service calls increase communication overhead.

**Large Payloads**

Large request and response bodies require additional processing and transmission time.

**Connection Pool Exhaustion**

Requests may wait for available database connections.

**Resource Contention**

CPU, memory, disk, and network contention can increase operation duration.

**Garbage Collection**

Memory allocation and garbage collection activity can affect application responsiveness.

# 🗁 Reducing Network Latency

Network-related latency can be improved through several techniques.

* Deploy services closer to their users.
* Use a Content Delivery Network (CDN).
* Reduce unnecessary network round trips.
* Reuse HTTP connections.
* Use HTTP/2 or HTTP/3 where appropriate.
* Compress suitable payloads.
* Reduce request and response sizes.
* Avoid unnecessary service-to-service communication.
* Use efficient network routing.
* Configure appropriate timeouts.

For example, connection reuse avoids establishing a new TCP connection for every HTTP request.

# 🗁 Reducing Database Latency

Database optimization can significantly improve backend response times.

Useful techniques include:

* Create appropriate indexes.
* Analyze query execution plans.
* Avoid selecting unnecessary columns.
* Use pagination.
* Eliminate N+1 queries.
* Optimize joins.
* Reduce unnecessary database round trips.
* Use connection pooling.
* Cache frequently accessed data.
* Avoid unnecessarily long transactions.
* Monitor lock contention.

Example:

```sql
EXPLAIN ANALYZE
SELECT id, customer_id, total
FROM orders
WHERE customer_id = 100;
```

`EXPLAIN ANALYZE` executes the query and reports its actual execution details, helping identify expensive operations.

# 🗁 Reducing Application Latency

Application-level improvements include:

* Simplifying expensive business logic.
* Avoiding repeated computations.
* Reducing unnecessary object creation.
* Using efficient data structures.
* Avoiding synchronous blocking operations.
* Performing independent asynchronous operations concurrently.
* Moving suitable CPU-intensive work to worker threads.
* Avoiding excessive serialization and deserialization.
* Using efficient validation and transformation pipelines.

Example of sequential asynchronous operations:

```typescript
const user = await getUser(userId);

const settings = await getSettings(userId);

const permissions = await getPermissions(userId);
```

If these operations are independent, they can be executed concurrently:

```typescript
const [
  user,
  settings,
  permissions,
] = await Promise.all([
  getUser(userId),
  getSettings(userId),
  getPermissions(userId),
]);
```

The concurrent version can reduce total elapsed time when the operations can safely run independently.

However, concurrency should be bounded when operations consume limited resources such as database connections.

# 🗁 Caching and Latency

Caching reduces latency by avoiding repeated expensive operations.

Example without caching:

```text
Request
   |
   v
Database Query
   |
   v
Return Result

Database Duration: 80ms
```

Example with caching:

```text
Request
   |
   v
Redis Lookup
   |
   +---- Hit ----> Return Result
   |
   +---- Miss
          |
          v
      Database Query
          |
          v
      Store in Redis
          |
          v
      Return Result
```

If a cache hit takes 2ms instead of an 80ms database query, the operation may become significantly faster.

Actual performance depends on network topology, serialization, cache load, and other overhead.

Caching is particularly useful for:

* Frequently accessed data.
* Expensive database queries.
* Product catalogs.
* User configuration.
* Reference data.
* Computed results.

# 🗁 Measuring Latency in Node.js

Node.js provides the `node:perf_hooks` module for performance measurement.

Example:

```typescript
import {
  performance,
} from "node:perf_hooks";

async function getUser(userId: string) {
  const start = performance.now();

  try {
    const user = await database.user.findUnique({
      where: {
        id: userId,
      },
    });

    return user;
  } finally {
    const duration = performance.now() - start;

    console.log({
      operation: "getUser",
      durationMs: duration,
    });
  }
}
```

`performance.now()` returns a high-resolution timestamp relative to the current process's performance time origin.

It is useful for measuring elapsed durations inside a process.

For production systems, use structured metrics and tracing rather than relying exclusively on console output.

# 🗁 Measuring HTTP Request Latency With Express

A middleware can measure application-side request duration.

```typescript
import express from "express";
import {
  performance,
} from "node:perf_hooks";

const app = express();

app.use((req, res, next) => {
  const start = performance.now();

  res.on("finish", () => {
    const duration =
      performance.now() - start;

    console.log({
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      durationMs: Number(
        duration.toFixed(2)
      ),
    });
  });

  next();
});
```

This records the elapsed time between middleware execution and response completion.

It is an application-side measurement, not the full client-observed network response time.

In production, avoid logging sensitive query parameters or request data.

# 🗁 Measuring Latency With Prometheus

Prometheus histograms are commonly used to measure request-duration distributions.

Example using `prom-client`:

```typescript
import express from "express";
import {
  Histogram,
  Registry,
} from "prom-client";

const app = express();

const register = new Registry();

const httpDuration = new Histogram({
  name: "http_request_duration_seconds",

  help: "HTTP request duration in seconds",

  labelNames: [
    "method",
    "route",
    "status_code",
  ],

  buckets: [
    0.005,
    0.01,
    0.025,
    0.05,
    0.1,
    0.25,
    0.5,
    1,
    2.5,
    5,
  ],
});

register.registerMetric(httpDuration);

app.use((req, res, next) => {
  const end = httpDuration.startTimer();

  res.on("finish", () => {
    end({
      method: req.method,
      route: req.route?.path ?? "unmatched",
      status_code: String(res.statusCode),
    });
  });

  next();
});

app.get("/metrics", async (req, res) => {
  res.setHeader(
    "Content-Type",
    register.contentType
  );

  res.end(await register.metrics());
});
```

The histogram records request durations in seconds.

Prometheus can calculate an estimated P95 latency from histogram buckets:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

This calculates an estimated P95 request duration over a five-minute window.

Histogram bucket selection should reflect the application's latency objectives and observed behavior.

# 🗁 Distributed Tracing and Latency

Distributed tracing helps identify where latency originates across multiple services.

A trace represents the journey of a request through a distributed system.

Each operation is represented by a span.

Example:

```text
Trace: GET /api/orders/100

API Gateway          150ms
  |
  +-- Authentication  10ms
  |
  +-- Order Service  120ms
        |
        +-- Database  80ms
        |
        +-- Payment   30ms
```

Tracing helps answer questions such as:

* Which service consumed the most time?
* Which database query was slow?
* Which external API increased latency?
* Where did a request spend most of its time?
* Which downstream dependency caused a delay?

OpenTelemetry provides standard APIs and instrumentation for collecting distributed traces.

# 🗁 Timeouts and Latency Control

Timeouts limit how long an application waits for an operation.

Without timeouts, a request may remain pending indefinitely when a dependency becomes unresponsive.

Example using `AbortSignal.timeout()`:

```typescript
async function getExternalData() {
  const response = await fetch(
    "https://api.example.com/data",
    {
      signal: AbortSignal.timeout(3000),
    }
  );

  if (!response.ok) {
    throw new Error(
      `Request failed: ${response.status}`
    );
  }

  return response.json();
}
```

The request is configured with a three-second timeout.

Timeouts should be designed according to the application's latency requirements and dependency behavior.

A timeout does not automatically cancel every underlying operation in every system. Cancellation support depends on the API being used.

# 🗁 Latency and Retries

Retries can improve reliability when failures are temporary.

However, retries can also increase latency.

Example:

```text
First Attempt:  500ms
Second Attempt: 500ms
Third Attempt:  500ms

Total Attempt Time: 1,500ms
```

Additional retry delays increase the total time further.

Use retries carefully:

* Retry only appropriate failures.
* Apply exponential backoff.
* Add jitter.
* Set maximum retry attempts.
* Respect an overall request deadline.
* Avoid retrying non-idempotent operations without appropriate safeguards.

Retries can amplify traffic during outages and make an already overloaded service slower.

# 🗁 Latency and Queueing

Requests may spend time waiting before processing begins.

Consider a worker system:

```text
Incoming Jobs
      |
      v
  Job Queue
      |
      | Waiting Time: 400ms
      |
      v
  Worker Starts
      |
      | Processing Time: 100ms
      |
      v
  Job Completed
```

Total elapsed time:

```text
400ms + 100ms = 500ms
```

Queue waiting time is different from execution time.

Monitoring both helps distinguish worker-processing problems from insufficient processing capacity.

Queue latency can increase when:

* Incoming work exceeds processing capacity.
* Too few workers are available.
* Jobs take too long.
* Workers are blocked.
* A downstream dependency is slow.

# 🗁 Service-Level Indicators and Objectives

Latency is commonly measured through Service-Level Indicators (SLIs) and Service-Level Objectives (SLOs).

**SLI**

A quantitative measurement of service performance.

Example:

```text
Percentage of HTTP requests completed
within 300ms.
```

**SLO**

A target for an SLI over a defined period.

Example:

```text
99% of eligible requests should complete
within 300ms over a rolling 30-day period.
```

A latency SLO should clearly define:

* Which requests are included.
* How latency is measured.
* Whether client-side or server-side duration is used.
* The target percentile or threshold.
* The measurement window.
* How failures and timeouts are handled.

SLOs help teams prioritize performance work based on user experience.

# 🗁 Common Latency Optimization Mistakes

**Optimizing the Wrong Component**

Improving an operation that contributes very little to total latency may have negligible impact.

**Ignoring Tail Latency**

A good P50 does not guarantee a good P99.

**Measuring Only on Localhost**

Local testing hides real network delays and production infrastructure behavior.

**Using Excessive Retries**

Retries can increase response time and amplify system load.

**Running Unbounded Concurrent Operations**

Too much concurrency can exhaust database connections and increase contention.

**Ignoring External Dependencies**

A backend cannot consistently respond faster than its critical dependencies allow without changing its architecture or response strategy.

**Using Cache Without Measuring**

A cache can introduce additional network and serialization overhead when its benefits do not justify the cost.

**Confusing Server Duration With Client Response Time**

These measurements have different boundaries and should not be compared without understanding their definitions.

# 🗁 Practical Exercise

Build an API endpoint that retrieves order information from PostgreSQL and returns related customer information.

Measure and optimize its latency.

**Initial Implementation**

* Retrieve the order.
* Retrieve the customer.
* Retrieve the order items.
* Return the combined result.

**Measurement Tasks**

* Measure total endpoint duration.
* Measure each database operation separately.
* Record P50, P95, and P99 latency.
* Measure client-observed response time.
* Record request throughput.
* Identify the slowest operation.

**Optimization Tasks**

* Inspect database query execution plans.
* Add appropriate indexes.
* Eliminate N+1 queries.
* Combine suitable database operations.
* Introduce Redis caching.
* Compare sequential and concurrent independent operations.
* Configure connection pooling.
* Test different concurrency levels.
* Introduce an external API dependency.
* Measure the effect of timeout and retry policies.

**Tracing Tasks**

* Add OpenTelemetry instrumentation.
* Generate distributed traces.
* Inspect individual spans.
* Identify the largest latency contributor.
* Compare traces before and after optimization.

Record the results:

| Measurement | Before | After |
| --- | --- | --- |
| P50 Latency | Measure | Measure |
| P95 Latency | Measure | Measure |
| P99 Latency | Measure | Measure |
| Database Duration | Measure | Measure |
| Throughput | Measure | Measure |
| Error Rate | Measure | Measure |

The objective is to understand latency at the application, database, network, and distributed-system levels.

# 🗁 Knowledge Check

* What is latency?
* How is latency measured?
* What is the difference between latency and response time?
* What are the main types of latency?
* What is network latency?
* What is Round-Trip Time?
* What is the difference between one-way latency and RTT?
* Why is server-side duration different from client-observed response time?
* What is latency breakdown?
* What are latency percentiles?
* What do P50, P95, and P99 represent?
* What is tail latency?
* What is a latency budget?
* What causes high backend latency?
* How can database latency be reduced?
* How does caching reduce latency?
* How can sequential asynchronous operations increase latency?
* How can `Promise.all()` reduce elapsed time?
* Why can unbounded concurrency increase latency?
* How can Node.js measure elapsed time?
* How do Prometheus histograms help measure latency?
* How does distributed tracing help identify latency bottlenecks?
* Why are timeouts important?
* How can retries increase latency?
* What is queue latency?
* What is the difference between an SLI and an SLO?

# 🗁 Key Takeaways

* Latency measures the elapsed time associated with an operation.
* Client-observed response time can include network and connection overhead beyond server processing.
* Backend latency can originate from application code, databases, networks, storage, queues, and external dependencies.
* RTT measures the round-trip duration of a network exchange.
* Percentiles provide insight into latency distributions.
* Tail latency reveals unusually slow requests.
* Latency budgets help allocate time across application components.
* Profiling and distributed tracing help identify the actual source of delays.
* Database optimization, caching, connection reuse, and efficient concurrency can reduce latency.
* Timeouts and retry policies must be designed carefully.
* Prometheus histograms can support latency monitoring.
* SLOs provide measurable latency targets.
* Effective latency optimization requires measurement before and after every meaningful change.

# 🗁 Further Reading

* [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)
* [Node.js Diagnostics](https://nodejs.org/en/learn/diagnostics)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [Prometheus Histograms](https://prometheus.io/docs/practices/histograms/)
* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
* [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
* [PostgreSQL EXPLAIN Documentation](https://www.postgresql.org/docs/current/using-explain.html)
* [MDN Performance API](https://developer.mozilla.org/en-US/docs/Web/API/Performance)
* [Grafana k6 Documentation](https://grafana.com/docs/k6/latest/)
