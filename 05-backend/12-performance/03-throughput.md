# Throughput

Throughput is the amount of work a system successfully processes within a specific period.

In backend development, throughput measures how much traffic or workload an application can handle over time.

For example, if an API successfully processes 500 requests in one second, its throughput is:

```text
Throughput = 500 requests/second
```

Throughput is an important performance characteristic because it helps developers understand system capacity, resource utilization, and scalability.

A backend application should not only respond quickly to individual requests but also process an appropriate volume of requests reliably under concurrent workloads.

# 🗁 What Is Throughput?

Throughput measures the rate at which a system completes work.

It can be expressed using different units depending on the workload.

| System | Throughput Unit |
| --- | --- |
| HTTP API | Requests per second (RPS) |
| Web server | Requests per second |
| Database | Queries per second (QPS) |
| Message broker | Messages per second |
| File processing | Files per second |
| Network | Bits per second (bps) |
| Data processing | Records per second |
| Background workers | Jobs per second |

Example:

```text
Total Completed Requests: 12,000
Measurement Duration: 60 seconds

Throughput = 12,000 / 60

Throughput = 200 requests/second
```

Throughput measures completed work, not merely incoming work.

For example, if an application receives 1,000 requests per second but completes only 700 requests per second, its successful processing throughput is not 1,000 requests per second.

# 🗁 Throughput vs Latency

Latency and throughput describe different aspects of system performance.

**Latency** measures how long an operation takes.

**Throughput** measures how much work a system completes within a given time.

Example:

```text
API A:
Average Latency: 50ms
Throughput:      100 RPS

API B:
Average Latency: 100ms
Throughput:      500 RPS
```

API B has higher throughput, while API A has lower average latency.

Neither metric alone provides a complete picture of system performance.

| Characteristic | Latency | Throughput |
| --- | --- | --- |
| Measures | Time per operation | Work completed per time |
| Typical unit | Milliseconds | Requests per second |
| Main concern | Responsiveness | Processing capacity |
| Optimization | Reduce operation duration | Increase completed work |
| Example | 80ms per request | 1,000 RPS |

A well-designed backend system should maintain acceptable latency while handling the required throughput.

# 🗁 Throughput vs Bandwidth

Throughput and bandwidth are related but different concepts.

**Bandwidth** is the maximum theoretical data-transfer capacity of a communication channel.

**Throughput** is the actual rate at which data is successfully transferred or processed.

Example:

```text
Network Bandwidth:  1 Gbps
Actual Throughput:  700 Mbps
```

The actual throughput may be lower because of:

* Network congestion.
* Protocol overhead.
* Packet loss.
* Retransmissions.
* Hardware limitations.
* Server processing capacity.
* Network configuration.

For backend applications, bandwidth is especially relevant when transferring large files, streaming data, or handling high-volume API traffic.

# 🗁 Throughput vs Capacity

Throughput describes the actual amount of work completed during a measurement period.

Capacity describes the amount of work a system can handle under defined conditions.

Example:

```text
Maximum Tested Capacity: 2,000 RPS
Current Throughput:        800 RPS
```

The system is currently processing 800 requests per second, while testing indicates that it can handle up to approximately 2,000 requests per second under the tested workload and acceptance criteria.

Capacity is not a single permanent value. It depends on:

* Hardware resources.
* Application architecture.
* Request complexity.
* Database performance.
* Dependency availability.
* Latency requirements.
* Error-rate limits.
* Concurrency.
* Workload distribution.

A system that handles 2,000 RPS with a 5% error rate and extremely high latency may not have an acceptable usable capacity of 2,000 RPS.

# 🗁 Throughput Calculation

The basic throughput formula is:

\[
\text{Throughput} =
\frac{\text{Completed Operations}}{\text{Elapsed Time}}
\]

Example:

```text
Completed Requests = 30,000
Elapsed Time       = 60 seconds

Throughput = 30,000 / 60

Throughput = 500 RPS
```

For a system processing messages:

```text
Completed Messages = 120,000
Elapsed Time       = 60 seconds

Throughput = 120,000 / 60

Throughput = 2,000 messages/second
```

For data transfer:

\[
\text{Throughput} =
\frac{\text{Transferred Data}}{\text{Elapsed Time}}
\]

Example:

```text
Transferred Data = 500 MB
Elapsed Time     = 10 seconds

Throughput = 50 MB/s
```

Always specify the measurement unit and whether the measurement represents successful, failed, or total completed operations.

# 🗁 Requests Per Second (RPS)

Requests per second is a common throughput measurement for HTTP services.

It represents the number of HTTP requests processed within one second.

Example:

```text
Time Window: 1 second

Incoming Requests:  1,000
Completed Requests: 950
Failed Requests:     50

Total Completion Rate: 950 RPS
Successful Rate:       950 RPS
Failure Rate:           50 requests/second
```

If a monitoring system reports request throughput, check whether it includes all responses or only successful responses.

RPS is useful for:

* API capacity planning.
* Load testing.
* Server benchmarking.
* Autoscaling decisions.
* Production monitoring.
* Comparing application versions.

# 🗁 Queries Per Second (QPS)

Queries per second measures how many database queries a database system processes per second.

Example:

```text
Database Queries:  25,000
Measurement Time:  10 seconds

QPS = 2,500
```

QPS is useful when analyzing database workload.

However, query count alone does not represent database performance.

Consider two workloads:

```text
Workload A:
2,000 simple indexed lookups per second

Workload B:
2,000 expensive analytical queries per second
```

Both have the same QPS, but their CPU, memory, disk I/O, and execution-time requirements can be very different.

Database throughput should be evaluated alongside:

* Query latency.
* CPU utilization.
* Memory usage.
* Disk I/O.
* Lock contention.
* Connection utilization.
* Cache hit ratio.
* Transaction rate.

# 🗁 Transactions Per Second (TPS)

Transactions per second measures how many transactions a system completes within one second.

It is commonly used in database and payment-processing systems.

A transaction may contain multiple individual queries or operations.

Example:

```text
One Payment Transaction:

- Validate payment
- Check account balance
- Record payment
- Update account balance
- Store transaction history
```

If the system completes 500 payment transactions per second, its TPS is 500.

The number of database queries may be significantly higher than 500 QPS because each transaction can execute several queries.

TPS is particularly useful for systems where business operations consist of multiple related actions.

# 🗁 Throughput and Concurrency

Concurrency is the number of operations that are in progress at the same time.

Throughput is the number of operations completed within a period.

Increasing concurrency can increase throughput because the system can process more operations simultaneously.

However, excessive concurrency may reduce throughput because of resource contention.

Example:

```text
Concurrency: 10
Throughput:  100 RPS

Concurrency: 50
Throughput:  400 RPS

Concurrency: 100
Throughput:  650 RPS

Concurrency: 500
Throughput:  550 RPS
```

In this example, throughput increases initially but decreases when concurrency becomes excessive.

Possible reasons include:

* CPU saturation.
* Database connection exhaustion.
* Memory pressure.
* Context switching.
* Lock contention.
* Network congestion.
* Event loop delays.

The goal is not to maximize concurrency indefinitely. The goal is to find an efficient concurrency level that satisfies performance requirements.

# 🗁 Little's Law

Little's Law describes the relationship between the average number of items in a system, throughput, and average time spent in the system.

\[
L = \lambda W
\]

Where:

* \(L\) = Average number of items in the system.
* \(\lambda\) = Average throughput.
* \(W\) = Average time spent in the system.

Example:

```text
Average Concurrent Requests = 100
Average Latency              = 0.2 seconds

Throughput = 100 / 0.2

Throughput = 500 requests/second
```

This relationship is useful for understanding request concurrency and throughput.

The quantities must use consistent measurement boundaries and represent a stable system over the observation period.

Little's Law does not mean that simply increasing concurrency will always increase throughput.

# 🗁 Factors Affecting Throughput

Several factors influence backend throughput.

**CPU Utilization**

CPU-intensive operations can limit the number of requests processed per second.

Examples include:

* Image processing.
* Encryption.
* Compression.
* Complex calculations.
* Data transformation.

**Memory Availability**

Memory exhaustion and excessive allocation can reduce throughput.

Memory pressure may trigger frequent garbage collection or cause the application to become unstable.

**Database Performance**

A slow database can become a bottleneck when many requests depend on database operations.

**Network Capacity**

Limited network bandwidth can restrict throughput, particularly for large payloads.

**Connection Pool Size**

A database connection pool that is too small can cause requests to wait.

A pool that is too large can overload the database.

**Application Architecture**

Poorly designed request flows, unnecessary service calls, and blocking operations can reduce throughput.

**External Dependencies**

A slow payment gateway or third-party API can limit the rate at which requests complete.

**Lock Contention**

Concurrent operations competing for the same resources can reduce processing efficiency.

**Garbage Collection**

Frequent or expensive garbage collection can reduce the amount of time available for useful application work.

# 🗁 Throughput Bottlenecks

A bottleneck is a component that limits the overall processing capacity of a system.

Consider this backend architecture:

```text
Incoming Requests
       |
       v
  Load Balancer
       |
       v
  Application Servers
       |
       v
    Database
       |
       v
  External Payment API
```

Suppose the components have these processing capacities:

| Component | Capacity |
| --- | ---: |
| Load Balancer | 5,000 RPS |
| Application Servers | 3,000 RPS |
| Database | 1,200 RPS |
| Payment API | 800 RPS |

If every request requires the payment API, the overall throughput cannot exceed the effective capacity of the slowest required component.

In this simplified example, the payment API is the bottleneck.

In real systems, capacities depend on request mix, concurrency, resource usage, and dependency behavior.

To improve throughput:

* Identify the limiting component.
* Measure its resource utilization.
* Analyze its processing behavior.
* Optimize or scale it.
* Measure the system again.

# 🗁 Increasing Application Throughput

Backend throughput can be improved through several techniques.

**Optimize Algorithms**

Reduce unnecessary computation and choose appropriate data structures.

**Use Asynchronous I/O**

Avoid blocking the application while waiting for network or storage operations.

**Improve Database Queries**

Use indexes, efficient queries, pagination, and appropriate query batching.

**Introduce Caching**

Avoid repeatedly performing expensive operations.

**Reuse Connections**

Connection pooling reduces the overhead of repeatedly creating connections.

**Use Bounded Concurrency**

Allow independent operations to execute concurrently without overwhelming dependencies.

**Scale Horizontally**

Add application instances to distribute workload.

**Use Background Processing**

Move non-critical work outside the synchronous request-response path.

**Reduce Payload Size**

Smaller payloads require less processing and network transmission.

**Optimize Serialization**

Reduce unnecessary serialization and deserialization work.

# 🗁 Horizontal Scaling and Throughput

Horizontal scaling increases capacity by adding more application instances.

Example:

```text
                 Load Balancer
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Server A     Server B     Server C
       500 RPS      500 RPS      500 RPS
          |            |            |
          +------------+------------+
                       |
                       v
                    Database
```

If each server can process 500 RPS, three servers may collectively handle approximately 1,500 RPS under suitable conditions.

However, horizontal scaling does not guarantee linear throughput growth.

Shared dependencies may become bottlenecks:

* Database capacity.
* Redis capacity.
* External APIs.
* Network bandwidth.
* Shared storage.
* Message brokers.

Scaling application servers without considering downstream dependencies can move the bottleneck rather than eliminate it.

# 🗁 Vertical Scaling and Throughput

Vertical scaling increases the resources available to a single machine.

Examples include:

* More CPU cores.
* Faster processors.
* Additional RAM.
* Faster storage.
* Higher network capacity.

Vertical scaling can improve throughput when the application is constrained by resources that benefit from a larger machine.

However, it has limitations:

* Hardware upgrades have practical limits.
* Larger machines can become expensive.
* A single machine remains a potential failure point.
* Some workloads do not scale efficiently with additional CPU cores.

Many production systems combine vertical and horizontal scaling.

# 🗁 Node.js and Throughput

Node.js is designed around an event-driven, non-blocking I/O model.

Its architecture allows a process to handle many concurrent I/O operations without creating a separate operating-system thread for every request.

Example:

```typescript
import express from "express";

const app = express();

app.get("/users/:id", async (req, res) => {
  const user = await database.user.findUnique({
    where: {
      id: req.params.id,
    },
  });

  res.json(user);
});

app.listen(3000);
```

While the database operation is waiting for I/O, Node.js can continue processing other eligible callbacks.

However, CPU-intensive synchronous work can block the event loop.

Example of potentially blocking work:

```typescript
app.get("/calculate", (req, res) => {
  let result = 0;

  for (let i = 0; i < 1_000_000_000; i++) {
    result += i;
  }

  res.json({ result });
});
```

During this computation, the event loop cannot process other JavaScript callbacks on that thread.

For CPU-intensive workloads, consider:

* Worker threads.
* Separate worker processes.
* Background job systems.
* Dedicated computation services.
* More efficient algorithms.

Node.js throughput depends on workload characteristics, not merely the number of incoming requests.

# 🗁 Bounded Concurrency

Running independent operations concurrently can improve throughput.

However, unbounded concurrency can overload downstream services.

Consider this example:

```typescript
const results = await Promise.all(
  userIds.map((id) => getUser(id))
);
```

If `userIds` contains thousands of entries, this may trigger thousands of simultaneous operations.

A better approach is to limit concurrency.

Using the `p-limit` package:

```typescript
import pLimit from "p-limit";

const limit = pLimit(10);

const results = await Promise.all(
  userIds.map((id) =>
    limit(() => getUser(id))
  )
);
```

This limits the number of concurrently executing `getUser` operations to ten.

The optimal concurrency limit depends on database capacity, network behavior, operation cost, and application requirements.

# 🗁 Measuring Throughput in Node.js

Throughput can be measured by counting completed operations over a time interval.

Example:

```typescript
let completedRequests = 0;

let failedRequests = 0;

app.use((req, res, next) => {
  res.on("finish", () => {
    if (res.statusCode >= 200 && res.statusCode < 400) {
      completedRequests++;
    } else {
      failedRequests++;
    }
  });

  next();
});

setInterval(() => {
  console.log({
    successfulRequestsPerSecond:
      completedRequests,

    failedRequestsPerSecond:
      failedRequests,
  });

  completedRequests = 0;
  failedRequests = 0;
}, 1000);
```

This example counts completed responses during each one-second interval.

For a real application, use a metrics library such as `prom-client` instead of relying on an in-memory counter and console output.

Also consider whether the measurement should include all HTTP statuses, successful responses only, or specific business operations.

# 🗁 Measuring Throughput With Prometheus

Prometheus counters can measure completed HTTP requests.

Example:

```typescript
import {
  Counter,
  Registry,
} from "prom-client";

const register = new Registry();

const httpRequestsTotal = new Counter({
  name: "http_requests_total",
  help: "Total number of completed HTTP requests",
  labelNames: [
    "method",
    "route",
    "status_code",
  ],
});

register.registerMetric(httpRequestsTotal);
```

Increment the counter when a response finishes:

```typescript
app.use((req, res, next) => {
  res.on("finish", () => {
    httpRequestsTotal.inc({
      method: req.method,
      route: req.route?.path ?? "unmatched",
      status_code: String(res.statusCode),
    });
  });

  next();
});
```

Calculate total request throughput using PromQL:

```promql
sum(
  rate(http_requests_total[1m])
)
```

This returns the average rate of completed requests per second over the selected one-minute window.

Successful request throughput can be calculated separately:

```promql
sum(
  rate(http_requests_total{
    status_code=~"2.."
  }[1m])
)
```

The exact status-code filter should match the application's definition of success.

Avoid using high-cardinality labels such as user IDs, request IDs, or arbitrary URL parameters.

# 🗁 Load Testing Throughput

Load testing measures how an application performs under simulated traffic.

It helps determine:

* Maximum sustainable throughput.
* Latency under load.
* Error rate.
* Resource utilization.
* Concurrency limits.
* Bottlenecks.
* Scaling behavior.

Common load-testing tools include:

* k6.
* Apache JMeter.
* Gatling.
* Locust.
* Artillery.

Example using k6:

```javascript
import http from "k6/http";

import {
  check,
  sleep,
} from "k6";

export const options = {
  vus: 50,

  duration: "1m",
};

export default function () {
  const response = http.get(
    "http://localhost:3000/api/users"
  );

  check(response, {
    "status is 200": (res) =>
      res.status === 200,
  });

  sleep(1);
}
```

Run the test:

```bash
k6 run load-test.js
```

The report includes request metrics, throughput-related measurements, response-time statistics, and checks.

A test with 50 virtual users does not necessarily generate 50 RPS. Actual throughput depends on response time, script execution, pacing, and the workload model.

# 🗁 Throughput Testing Strategies

Different testing strategies reveal different system characteristics.

**Load Testing**

Tests the application under expected or planned traffic.

Goal:

Verify that the system handles normal workload requirements.

**Stress Testing**

Gradually increases workload beyond expected capacity.

Goal:

Identify system limits and failure behavior.

**Spike Testing**

Suddenly increases traffic.

Goal:

Understand how the application responds to rapid traffic changes.

**Soak Testing**

Maintains sustained traffic over an extended period.

Goal:

Identify memory leaks, resource exhaustion, and long-term performance degradation.

**Capacity Testing**

Determines the workload a system can handle while meeting defined performance requirements.

Goal:

Establish practical operating capacity.

# 🗁 Throughput and Autoscaling

Autoscaling adjusts infrastructure capacity according to workload.

For example:

```text
Low Traffic:
2 Application Instances

Medium Traffic:
4 Application Instances

High Traffic:
8 Application Instances
```

Scaling decisions may use:

* CPU utilization.
* Memory utilization.
* Requests per second.
* Active requests.
* Queue depth.
* Queue waiting time.
* Custom application metrics.

CPU-based scaling alone may not work well for every application.

An I/O-bound application might experience increasing request queues while CPU utilization remains relatively low.

Monitoring throughput and latency together provides better insight into scaling requirements.

# 🗁 Throughput and Queue-Based Systems

Message queues allow applications to process work asynchronously.

Throughput in a queue-based system depends on:

* Message arrival rate.
* Number of workers.
* Worker processing time.
* Queue partitioning.
* Consumer concurrency.
* Downstream dependency capacity.

Example:

```text
Message Queue
      |
      +-------- Worker 1
      |
      +-------- Worker 2
      |
      +-------- Worker 3
      |
      v
  Processed Messages
```

If each worker processes 100 messages per second, three workers may process approximately 300 messages per second when processing capacity scales independently.

However, a shared database or external dependency may limit total throughput.

Always monitor both:

* Message arrival rate.
* Message processing rate.

If arrival rate continuously exceeds processing rate, the queue backlog will grow.

# 🗁 Throughput and Reliability

High throughput is not useful if the system produces excessive errors or loses data.

Consider two systems:

| Metric | System A | System B |
| --- | ---: | ---: |
| Incoming RPS | 2,000 | 2,000 |
| Successful RPS | 1,950 | 1,200 |
| Failed RPS | 50 | 800 |
| P95 Latency | 150ms | 900ms |

System A provides substantially better usable performance.

Throughput should be evaluated alongside:

* Success rate.
* Error rate.
* Latency percentiles.
* Resource utilization.
* Data correctness.
* Availability.

A useful performance target defines both the required throughput and acceptable latency and error rate.

# 🗁 Common Throughput Optimization Mistakes

**Maximizing Request Count Without Considering Success**

A system that processes many requests but fails frequently is not necessarily performing well.

**Ignoring Latency**

Increasing throughput by allowing requests to wait longer may damage user experience.

**Increasing Concurrency Without Limits**

Unbounded concurrency can overload databases and external services.

**Scaling Only Application Servers**

Shared dependencies may remain the limiting factor.

**Ignoring Workload Complexity**

A simple read request and an expensive report-generation request do not consume equal resources.

**Benchmarking Only in Development**

Development hardware and datasets may not represent production conditions.

**Ignoring Resource Utilization**

High throughput with CPU, memory, or network saturation may be unsustainable.

**Using Unrealistic Load Tests**

Unrepresentative request patterns can produce misleading capacity estimates.

# 🗁 Practical Exercise

Build a backend API that processes user and order requests.

Measure its throughput under different workloads.

**Initial Implementation**

* Create a user endpoint.
* Create an order endpoint.
* Connect the application to PostgreSQL.
* Add Redis caching.
* Add request metrics.
* Run the application locally.

**Measurement Tasks**

* Measure completed requests per second.
* Measure successful and failed requests separately.
* Record P50, P95, and P99 latency.
* Monitor CPU utilization.
* Monitor memory utilization.
* Measure database QPS.
* Monitor database connection usage.

**Load Testing Tasks**

* Start with 10 virtual users.
* Increase to 50 virtual users.
* Increase to 100 virtual users.
* Increase to 250 virtual users.
* Continue until performance requirements are no longer satisfied.
* Record throughput and latency at every stage.

**Optimization Tasks**

* Add missing database indexes.
* Eliminate N+1 queries.
* Introduce caching.
* Reuse database connections.
* Apply bounded concurrency.
* Optimize expensive application logic.
* Add worker threads for suitable CPU-intensive tasks.
* Add another application instance.
* Compare results before and after each change.

Record the results:

| Measurement | Before | After |
| --- | --- | --- |
| Successful RPS | Measure | Measure |
| Failed RPS | Measure | Measure |
| P50 Latency | Measure | Measure |
| P95 Latency | Measure | Measure |
| P99 Latency | Measure | Measure |
| CPU Utilization | Measure | Measure |
| Memory Usage | Measure | Measure |
| Database QPS | Measure | Measure |

The objective is to find the maximum sustainable throughput while maintaining acceptable latency, reliability, and resource utilization.

# 🗁 Knowledge Check

* What is throughput?
* How is throughput calculated?
* What is the difference between latency and throughput?
* What is the difference between throughput and bandwidth?
* What is the difference between throughput and capacity?
* What are RPS, QPS, and TPS?
* Why does query count not fully describe database performance?
* What is the relationship between throughput and concurrency?
* What does Little's Law describe?
* What factors affect backend throughput?
* What is a throughput bottleneck?
* How can horizontal scaling improve throughput?
* What are the limitations of vertical scaling?
* How does Node.js handle concurrent I/O?
* Why can CPU-intensive JavaScript reduce throughput?
* Why is bounded concurrency useful?
* How can Prometheus measure request throughput?
* What is the purpose of load testing?
* What is the difference between load, stress, spike, and soak testing?
* How does autoscaling respond to workload?
* Why should queue arrival and processing rates be monitored?
* Why must throughput be evaluated alongside latency and error rate?

# 🗁 Key Takeaways

* Throughput measures completed work per unit of time.
* RPS, QPS, TPS, and messages per second describe different workload types.
* Throughput and latency are complementary performance metrics.
* Bandwidth describes communication capacity, while throughput measures actual transfer or processing rates.
* Concurrency can improve throughput, but excessive concurrency can create contention.
* Little's Law connects concurrency, throughput, and time spent in a system.
* Database performance, CPU, memory, network capacity, and external dependencies influence throughput.
* Bottleneck identification is essential for effective optimization.
* Horizontal and vertical scaling can increase capacity under suitable conditions.
* Node.js benefits from non-blocking I/O but can suffer from event-loop blocking.
* Bounded concurrency protects downstream resources.
* Prometheus counters and load-testing tools help measure throughput.
* High throughput must be achieved without sacrificing acceptable latency, reliability, or correctness.

# 🗁 Further Reading

* [Node.js Performance Documentation](https://nodejs.org/en/learn/diagnostics)
* [Prometheus Metric Types](https://prometheus.io/docs/concepts/metric_types/)
* [Prometheus Querying Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
* [Grafana k6 Documentation](https://grafana.com/docs/k6/latest/)
* [Little's Law](https://en.wikipedia.org/wiki/Little%27s_law)
* [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
