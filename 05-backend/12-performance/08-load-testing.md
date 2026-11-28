# Load Testing

Load testing is a performance testing technique used to evaluate how an application, API, database, or infrastructure behaves under a specific amount of expected workload.

It helps developers understand whether a backend system can handle normal and peak traffic while maintaining acceptable response times, throughput, and reliability.

Load testing helps identify:

* Performance bottlenecks.
* Slow API endpoints.
* Database limitations.
* Connection pool exhaustion.
* Memory and CPU constraints.
* Network limitations.
* Application failures under concurrent traffic.
* Infrastructure capacity requirements.

For backend developers, load testing is essential for validating application performance before deploying changes to production.

# 🗁 What Is Load Testing?

Load testing evaluates application behavior under a defined workload.

A workload typically describes:

* Number of virtual users.
* Number of concurrent requests.
* Request rate.
* Test duration.
* User behavior.
* Data volume.
* Request distribution.

Example:

```text
Application Load Test

Virtual Users:       500
Test Duration:       10 minutes
Target Request Rate: 200 requests/second
Endpoints:
  GET /products
  GET /users
  POST /orders

Measurements:
  Response Time
  Throughput
  Error Rate
  CPU Usage
  Memory Usage
```

The objective is to determine whether the application can handle its expected workload without unacceptable degradation.

# 🗁 Load Testing vs Other Performance Tests

Performance testing includes several testing techniques.

**Load Testing**

Evaluates application behavior under expected or anticipated workloads.

**Stress Testing**

Pushes the application beyond its expected capacity to identify breaking points and failure behavior.

**Spike Testing**

Evaluates application behavior when traffic increases or decreases suddenly.

**Soak Testing**

Runs sustained workloads over an extended period to identify memory leaks, resource exhaustion, and gradual performance degradation.

**Capacity Testing**

Determines the maximum workload an application can handle while meeting defined performance requirements.

**Scalability Testing**

Evaluates how application performance changes when resources or application instances are increased.

| Testing Type | Main Objective |
| --- | --- |
| Load Testing | Validate expected workload |
| Stress Testing | Find system limits |
| Spike Testing | Evaluate sudden traffic changes |
| Soak Testing | Identify long-term degradation |
| Capacity Testing | Determine supported capacity |
| Scalability Testing | Evaluate scaling behavior |

These techniques complement each other and are often combined in a performance testing strategy.

# 🗁 Why Load Testing Matters

An application can work perfectly with a few users and still fail under production traffic.

For example:

```text
Development Environment

10 Users
Response Time: 50ms
Error Rate: 0%
```

Under production-like traffic:

```text
High Traffic

5,000 Users
Response Time: 4,000ms
Error Rate: 15%
```

Possible causes include:

* Insufficient database connections.
* Expensive database queries.
* CPU-intensive operations.
* Unbounded concurrency.
* Memory leaks.
* External API limitations.
* Incorrect caching.
* Infrastructure capacity constraints.

Load testing reveals these problems before they affect real users.

# 🗁 Important Load Testing Metrics

A load test should measure more than the number of requests an application can process.

**Response Time**

The time required to complete a request.

Example:

```text
Average Response Time: 120ms
```

**Latency Percentiles**

Percentiles describe the distribution of response times.

Common percentiles:

* P50: Median response time.
* P90: 90% of requests complete within this duration.
* P95: 95% of requests complete within this duration.
* P99: 99% of requests complete within this duration.

Example:

```text
P50:  80ms
P90: 150ms
P95: 220ms
P99: 600ms
```

P99 is particularly useful for identifying slow requests that may not significantly affect the average.

**Throughput**

The number of requests or operations completed within a period.

Common measurements:

* Requests per second (RPS).
* Queries per second (QPS).
* Transactions per second (TPS).

**Error Rate**

The percentage of requests that fail.

Formula:

```text
Error Rate =
    Failed Requests / Total Requests
    × 100
```

Example:

```text
Total Requests:  10,000
Failed Requests: 100

Error Rate = 100 / 10,000 × 100

Error Rate = 1%
```

**Concurrent Users**

The number of users simultaneously interacting with the application.

**Resource Utilization**

Measures resource consumption:

* CPU utilization.
* Memory utilization.
* Disk I/O.
* Network bandwidth.
* Database connections.

**Saturation**

Saturation indicates how close a resource is to its practical capacity.

Examples:

* CPU consistently near full utilization.
* Database connection pools fully occupied.
* Requests accumulating in a queue.
* Disk I/O becoming a bottleneck.

# 🗁 Virtual Users and Concurrency

A virtual user represents a simulated user executing a defined interaction with the application.

For example:

```text
Virtual User

Open Product Page
       |
       v
View Product Details
       |
       v
Add Product to Cart
       |
       v
Create Order
```

A load testing tool can simulate many virtual users simultaneously.

However, virtual users and requests per second are not equivalent.

A virtual user may:

* Execute multiple requests.
* Wait between requests.
* Perform different operations.
* Spend time thinking between actions.

For example, 100 virtual users do not necessarily generate 100 requests per second.

Actual request rate depends on request duration, user behavior, and pacing.

# 🗁 Closed and Open Workload Models

Load testing tools can model traffic using different workload approaches.

**Closed Workload Model**

A fixed number of virtual users repeatedly execute operations.

When a user finishes an operation, it may begin another.

Example:

```text
10 Virtual Users
       |
       v
Execute Requests
       |
       v
Wait for Responses
       |
       v
Repeat
```

When response times increase, users may complete fewer operations per second.

**Open Workload Model**

Requests are scheduled independently of the completion of previous requests.

Example:

```text
Target Arrival Rate

100 Requests/Second
          |
          v
      Application
          |
          v
Measure Response Time
```

Open workload models are useful when validating systems against externally determined traffic arrival rates.

Choosing the correct workload model is important because the wrong model can hide performance problems or produce unrealistic results.

# 🗁 Load Testing Tools

Several tools are available for testing backend performance.

| Tool | Main Purpose |
| --- | --- |
| k6 | Scriptable performance testing |
| Apache JMeter | GUI and protocol-based load testing |
| Gatling | High-performance load testing |
| Locust | Python-based load testing |
| Artillery | Node.js-oriented load testing |
| wrk | HTTP benchmarking |
| autocannon | Node.js HTTP benchmarking |
| pgbench | PostgreSQL benchmarking |
| sysbench | Database and system benchmarking |

For Node.js backend developers, k6, Artillery, and autocannon are useful options.

# 🗁 Getting Started with k6

k6 is an open-source load testing tool that allows developers to write performance tests using JavaScript.

It supports:

* Virtual users.
* Request-rate scenarios.
* HTTP testing.
* Performance thresholds.
* Checks.
* Custom metrics.
* Distributed execution through suitable infrastructure.

Install k6 using the official installation instructions:

[Grafana k6 Installation](https://grafana.com/docs/k6/latest/set-up/install-k6/)

Create a test file:

```javascript
// load-test.js

import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  vus: 10,
  duration: "30s",
};

export default function () {
  const response = http.get(
    "http://localhost:3000/api/products"
  );

  check(response, {
    "status is 200": (r) => r.status === 200,
    "response time below 500ms": (r) =>
      r.timings.duration < 500,
  });

  sleep(1);
}
```

Run the test:

```bash
k6 run load-test.js
```

This test simulates 10 virtual users for 30 seconds.

Each virtual user repeatedly requests the products endpoint and waits one second between iterations.

# 🗁 Understanding k6 Options

The `options` object controls how the test executes.

Example:

```javascript
export const options = {
  vus: 20,
  duration: "1m",
};
```

Important properties:

* `vus`: Number of virtual users.
* `duration`: Total test duration.
* `stages`: Defines changing virtual-user levels.
* `scenarios`: Defines workload execution models.
* `thresholds`: Defines performance acceptance criteria.

A staged test:

```javascript
export const options = {
  stages: [
    {
      duration: "30s",
      target: 10,
    },
    {
      duration: "1m",
      target: 50,
    },
    {
      duration: "30s",
      target: 100,
    },
    {
      duration: "30s",
      target: 0,
    },
  ],
};
```

This gradually increases traffic, holds a higher workload, and then decreases the number of virtual users.

# 🗁 Load Testing with Thresholds

Thresholds define acceptable performance requirements.

Example:

```javascript
export const options = {
  vus: 50,
  duration: "1m",

  thresholds: {
    http_req_duration: [
      "p(95)<300",
      "p(99)<800",
    ],

    http_req_failed: [
      "rate<0.01",
    ],
  },
};
```

This defines:

* P95 HTTP request duration below 300ms.
* P99 HTTP request duration below 800ms.
* HTTP request failure rate below 1%.

If a threshold is not satisfied, k6 marks the test as failed.

Thresholds help convert performance expectations into measurable acceptance criteria.

# 🗁 Testing Multiple Endpoints

Real applications expose multiple endpoints with different performance characteristics.

Example:

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

const BASE_URL = "http://localhost:3000";

export const options = {
  vus: 20,
  duration: "1m",
};

export default function () {
  const products = http.get(
    `${BASE_URL}/api/products`
  );

  check(products, {
    "products endpoint works": (r) =>
      r.status === 200,
  });

  const users = http.get(
    `${BASE_URL}/api/users`
  );

  check(users, {
    "users endpoint works": (r) =>
      r.status === 200,
  });

  sleep(1);
}
```

This tests two endpoints during the same workload.

For more realistic testing, distribute requests according to expected production traffic rather than requesting every endpoint equally.

# 🗁 Testing POST Requests

Load testing should include write operations when they are part of the application workload.

Example:

```javascript
import http from "k6/http";
import { check } from "k6";

export default function () {
  const payload = JSON.stringify({
    name: "Mechanical Keyboard",
    price: 99.99,
  });

  const params = {
    headers: {
      "Content-Type": "application/json",
    },
  };

  const response = http.post(
    "http://localhost:3000/api/products",
    payload,
    params
  );

  check(response, {
    "product created": (r) => r.status === 201,
  });
}
```

Important considerations:

* Avoid creating uncontrolled test data.
* Use dedicated test accounts.
* Understand transaction and cleanup requirements.
* Avoid duplicate operations when they are not intended.
* Include realistic request payloads.
* Measure database write performance.

# 🗁 Authentication and Load Testing

Many backend endpoints require authentication.

A load test can authenticate users and reuse their tokens.

Example:

```javascript
import http from "k6/http";
import { check } from "k6";

const BASE_URL = "http://localhost:3000";

export function setup() {
  const response = http.post(
    `${BASE_URL}/api/auth/login`,
    JSON.stringify({
      email: "loadtest@example.com",
      password: "test-password",
    }),
    {
      headers: {
        "Content-Type": "application/json",
      },
    }
  );

  check(response, {
    "login successful": (r) => r.status === 200,
  });

  return {
    token: response.json("token"),
  };
}

export default function (data) {
  const response = http.get(
    `${BASE_URL}/api/profile`,
    {
      headers: {
        Authorization: `Bearer ${data.token}`,
      },
    }
  );

  check(response, {
    "profile retrieved": (r) => r.status === 200,
  });
}
```

The `setup()` function runs before the virtual-user iterations and provides shared test data.

For realistic authentication workloads, use separate test accounts or an appropriate account-management strategy.

# 🗁 Scenario-Based Load Testing

k6 scenarios allow different workload models to run within a test.

Example:

```javascript
export const options = {
  scenarios: {
    product_browsing: {
      executor: "constant-vus",
      vus: 50,
      duration: "2m",
      exec: "browseProducts",
    },

    order_creation: {
      executor: "constant-arrival-rate",
      rate: 10,
      timeUnit: "1s",
      duration: "2m",
      preAllocatedVUs: 20,
      maxVUs: 100,
      exec: "createOrder",
    },
  },
};

export function browseProducts() {
  http.get(
    "http://localhost:3000/api/products"
  );
}

export function createOrder() {
  http.post(
    "http://localhost:3000/api/orders",
    JSON.stringify({
      productId: 100,
      quantity: 1,
    }),
    {
      headers: {
        "Content-Type": "application/json",
      },
    }
  );
}
```

This test combines:

* A fixed number of users browsing products.
* A target arrival rate for order creation.

An arrival-rate executor may need additional virtual users if requests take longer to complete. Monitor dropped iterations and ensure the load generator itself has sufficient resources.

# 🗁 Testing with Artillery

Artillery is a load testing platform that supports HTTP, WebSocket, and other workload types.

Install it:

```bash
npm install --save-dev artillery
```

Create `artillery.yml`:

```yaml
config:
  target: "http://localhost:3000"

  phases:
    - duration: 60
      arrivalRate: 10

    - duration: 60
      arrivalRate: 50

scenarios:
  - name: Product browsing
    flow:
      - get:
          url: "/api/products"

      - get:
          url: "/api/products/100"
```

Run the test:

```bash
npx artillery run artillery.yml
```

This gradually tests the API with increasing request arrival rates.

Artillery supports more advanced scenarios, including dynamic variables, authentication, and custom JavaScript logic.

# 🗁 HTTP Benchmarking with autocannon

autocannon is a Node.js HTTP benchmarking tool.

Install it:

```bash
npm install --save-dev autocannon
```

Run a benchmark:

```bash
npx autocannon \
  -c 100 \
  -d 30 \
  http://localhost:3000/api/products
```

Important options:

* `-c`: Number of concurrent connections.
* `-d`: Test duration in seconds.
* `-p`: Number of pipelined requests per connection.
* `-m`: HTTP method.

Example with POST:

```bash
npx autocannon \
  -c 20 \
  -d 30 \
  -m POST \
  -H "Content-Type: application/json" \
  -b '{"name":"Keyboard","price":99.99}' \
  http://localhost:3000/api/products
```

autocannon is useful for quickly benchmarking HTTP endpoints.

However, a simple benchmark is not a replacement for realistic user journeys and multi-stage performance tests.

# 🗁 Load Testing Node.js Applications

Node.js applications can experience performance bottlenecks under concurrent workloads.

Important areas to investigate include:

**Event Loop Blocking**

CPU-intensive synchronous operations can block the event loop.

Example:

```typescript
app.get("/report", (req, res) => {
  const result = performExpensiveCalculation();

  res.json(result);
});
```

If the calculation takes several seconds, other requests handled by the same event loop may be delayed.

Possible improvements:

* Optimize the algorithm.
* Move CPU-intensive work to worker threads.
* Use background jobs.
* Reduce unnecessary computation.

**Database Connection Pools**

Too many simultaneous requests can exhaust database connections.

Possible improvements:

* Configure connection pools carefully.
* Optimize slow queries.
* Use appropriate query timeouts.
* Reduce unnecessary database operations.

**Memory Consumption**

Large request payloads, unbounded caches, and retained objects can increase memory usage.

Possible improvements:

* Stream large data.
* Apply request-size limits.
* Use bounded caches.
* Investigate memory leaks.
* Monitor garbage collection.

**Unbounded Concurrency**

Starting unlimited asynchronous operations can overwhelm databases and external services.

Possible improvements:

* Limit concurrency.
* Apply backpressure.
* Use queues.
* Configure rate limits.

# 🗁 Database Load Testing

Database performance should be tested independently and as part of the complete application.

Important workload types include:

* Read-heavy workloads.
* Write-heavy workloads.
* Mixed read/write workloads.
* Concurrent transactions.
* Large aggregation queries.
* Bulk inserts.
* Complex joins.

PostgreSQL provides `pgbench` for benchmarking database performance.

Initialize benchmark data:

```bash
pgbench -i -s 10 my_database
```

Run a benchmark:

```bash
pgbench -c 50 -j 4 -T 60 my_database
```

This runs a 60-second benchmark using 50 clients and 4 worker threads.

Evaluate:

* Transactions per second.
* Average latency.
* Connection behavior.
* CPU usage.
* Disk I/O.
* Lock contention.

Database-only benchmarks are useful, but they do not represent the complete behavior of an application that includes API logic, serialization, authentication, and network communication.

# 🗁 Monitoring During Load Tests

A load test should run alongside infrastructure and application monitoring.

Monitor the following:

**Application Metrics**

* Request rate.
* Response latency.
* Error rate.
* Active requests.
* Event loop utilization.
* Memory usage.
* CPU usage.

**Database Metrics**

* Active connections.
* Query latency.
* Queries per second.
* Transaction throughput.
* Lock waits.
* Connection pool usage.

**Infrastructure Metrics**

* CPU utilization.
* Memory utilization.
* Disk I/O.
* Network traffic.
* Container restarts.
* Resource throttling.

**Cache Metrics**

* Cache hit ratio.
* Cache miss ratio.
* Memory usage.
* Evictions.
* Cache latency.

Useful monitoring tools:

* Prometheus.
* Grafana.
* OpenTelemetry.
* Jaeger.
* Grafana Tempo.
* Node.js `perf_hooks`.
* Database monitoring tools.

Correlating load test results with application and infrastructure metrics helps identify the actual bottleneck.

# 🗁 Performance Bottleneck Analysis

A bottleneck is a component that limits overall application performance.

Example:

```text
Load Generator
      |
      v
API Server
      |
      v
Database
      |
      v
Disk Storage
```

Suppose the test shows:

```text
API CPU Usage:        35%
Database CPU Usage:   95%
Database Connections: 100%
P95 API Latency:      2,000ms
Error Rate:           5%
```

The database is a likely bottleneck.

Potential improvements:

* Optimize expensive queries.
* Add appropriate indexes.
* Reduce N+1 queries.
* Configure connection pooling.
* Introduce caching.
* Scale database resources when appropriate.

Another example:

```text
API CPU Usage:        98%
Database CPU Usage:   30%
P95 API Latency:      1,500ms
```

The application server may be CPU-bound.

Potential improvements:

* Profile CPU-intensive operations.
* Optimize algorithms.
* Reduce synchronous processing.
* Use worker threads.
* Scale application instances.

Do not assume the component with the highest utilization is always the root cause. Use traces, profiling, and workload measurements to confirm the bottleneck.

# 🗁 Test Data Management

Realistic test data is essential for meaningful performance results.

A database with 100 records may perform very differently from a database with millions of records.

Test data should reflect:

* Realistic record counts.
* Typical field sizes.
* Data distribution.
* Relationship cardinality.
* Frequently accessed records.
* Large and small payloads.
* Common query patterns.

Avoid testing only with a small development dataset.

Also consider:

* Data cleanup.
* Test isolation.
* Unique test identities.
* Database reset procedures.
* Reproducible test environments.

# 🗁 Test Environment Design

Load tests should run in an environment that resembles production as closely as practical.

Consider:

* CPU and memory limits.
* Number of application instances.
* Database configuration.
* Cache configuration.
* Network latency.
* Reverse proxies.
* Load balancers.
* External service dependencies.

A test environment that is significantly smaller or larger than production can produce misleading results.

The load generator itself must also have enough CPU, memory, and network capacity to generate the intended workload.

# 🗁 Common Load Testing Mistakes

**Testing Only One Endpoint**

A real application contains multiple endpoints and user workflows.

Test representative application journeys.

**Using Unrealistic Traffic**

An artificial workload may not represent actual user behavior.

Model realistic traffic distribution and request patterns.

**Ignoring Percentiles**

Average latency can hide slow requests.

Measure P95 and P99 latency.

**Ignoring Errors**

A high request rate is meaningless if many requests fail.

Track error rates and successful operations.

**Testing with Small Datasets**

Small datasets may hide indexing and query performance problems.

Use production-like data volumes and distributions.

**Ignoring the Load Generator**

A load generator can become the bottleneck.

Monitor its resource utilization.

**Changing Multiple Variables at Once**

Changing application code, database settings, and infrastructure simultaneously makes results difficult to interpret.

Change one meaningful factor at a time when diagnosing a bottleneck.

**Running Only Short Tests**

Short tests may not reveal memory leaks or gradual resource exhaustion.

Include soak testing.

**Ignoring Warm-Up Effects**

JIT compilation, connection establishment, cache population, and application initialization can affect early results.

Separate warm-up behavior from steady-state measurements.

# 🗁 Establishing Performance Budgets

A performance budget defines acceptable resource usage or response-time limits.

Example:

```text
Backend API Performance Budget

P50 Latency:       < 100ms
P95 Latency:       < 300ms
P99 Latency:       < 800ms
Error Rate:        < 1%
CPU Utilization:   < 80%
Memory Usage:      < 75%
```

These values are illustrative. Actual budgets should be derived from business requirements, production measurements, and infrastructure capacity.

Performance budgets can be enforced in continuous integration pipelines.

Example:

```javascript
export const options = {
  vus: 30,
  duration: "1m",

  thresholds: {
    http_req_duration: [
      "p(95)<300",
    ],

    http_req_failed: [
      "rate<0.01",
    ],
  },
};
```

A CI pipeline can execute the test and fail when performance thresholds are not satisfied.

Avoid using noisy, uncontrolled performance tests as strict deployment gates. Use stable test environments and repeatable workloads.

# 🗁 Continuous Performance Testing

Continuous performance testing integrates performance checks into the development and deployment workflow.

Example:

```text
Developer Pushes Code
         |
         v
      CI Pipeline
         |
         v
      Build Project
         |
         v
      Run Unit Tests
         |
         v
      Run Integration Tests
         |
         v
      Run Performance Tests
         |
         v
    Evaluate Thresholds
         |
      +--+--+
      |     |
    Pass   Fail
      |     |
      v     v
   Deploy  Investigate
```

Benefits include:

* Detecting performance regressions.
* Validating optimization changes.
* Establishing performance baselines.
* Preventing major scalability problems.
* Tracking performance across releases.

Performance tests should complement functional tests rather than replace them.

# 🗁 Practical Exercise

Build a realistic load testing environment for a Node.js backend application.

**Application Requirements**

Create a backend API containing:

* User registration.
* User authentication.
* Product listing.
* Product details.
* Shopping cart.
* Order creation.
* Order history.
* Dashboard statistics.

Use PostgreSQL for persistent storage and Redis for caching.

**Load Testing Tasks**

* Install k6.
* Write a test for product listing.
* Write a test for product details.
* Test authenticated endpoints.
* Test POST requests.
* Simulate multiple virtual users.
* Create staged workloads.
* Define performance thresholds.
* Test different traffic arrival rates.
* Measure P50, P95, and P99 latency.

**Performance Testing Tasks**

Run the following scenarios:

* Normal expected workload.
* Peak workload.
* Gradual traffic increase.
* Sudden traffic spike.
* Sustained traffic over an extended period.
* Workload beyond expected capacity.

**Database Testing Tasks**

* Benchmark PostgreSQL using `pgbench`.
* Measure connection pool utilization.
* Test read-heavy workloads.
* Test write-heavy workloads.
* Investigate slow queries.
* Compare performance with and without indexes.

**Optimization Tasks**

* Introduce Redis caching.
* Eliminate N+1 queries.
* Optimize expensive database operations.
* Limit unbounded concurrency.
* Investigate event loop blocking.
* Compare performance before and after optimization.

**Monitoring Tasks**

Use Prometheus and Grafana to monitor:

* API request rate.
* API latency.
* Error rate.
* CPU usage.
* Memory usage.
* Database connections.
* Database query latency.
* Redis hit ratio.
* Network traffic.

**Results Report**

Document your results:

| Measurement | Before Optimization | After Optimization |
| --- | --- | --- |
| Average Latency | Measure | Measure |
| P95 Latency | Measure | Measure |
| P99 Latency | Measure | Measure |
| Throughput | Measure | Measure |
| Error Rate | Measure | Measure |
| CPU Utilization | Measure | Measure |
| Memory Usage | Measure | Measure |
| Database Connections | Measure | Measure |

Identify the main bottleneck, explain the changes made, and compare the results.

# 🗁 Knowledge Check

* What is load testing?
* Why is load testing important for backend applications?
* What is the difference between load testing and stress testing?
* What is spike testing?
* What is soak testing?
* What is capacity testing?
* What is scalability testing?
* What are response time and latency?
* What do P50, P95, and P99 represent?
* How is error rate calculated?
* What is throughput?
* What is a virtual user?
* Why are virtual users different from requests per second?
* What is the difference between open and closed workload models?
* What is k6?
* How do k6 virtual users and stages work?
* What are k6 thresholds?
* How can multiple API endpoints be tested?
* How can authenticated requests be tested?
* What is the purpose of scenario-based testing?
* How can database performance be evaluated?
* Why should monitoring run during load tests?
* What is a performance bottleneck?
* Why is realistic test data important?
* How can a load generator become a bottleneck?
* What is a performance budget?
* How can performance testing be integrated into CI/CD?
* Why should performance tests use repeatable workloads?

# 🗁 Key Takeaways

* Load testing evaluates backend behavior under expected workloads.
* Stress, spike, soak, capacity, and scalability testing answer different performance questions.
* Response time, percentiles, throughput, error rate, and resource utilization are essential measurements.
* Virtual users do not directly represent requests per second.
* Open and closed workload models produce different traffic patterns.
* k6, Artillery, and autocannon are useful tools for backend performance testing.
* Database, cache, application, and infrastructure performance should be evaluated together.
* Realistic traffic patterns and test data produce more meaningful results.
* Monitoring helps identify the actual source of performance bottlenecks.
* Performance thresholds turn expectations into measurable acceptance criteria.
* Continuous performance testing helps prevent performance regressions.
* Effective optimization requires measurement, controlled experimentation, and repeatable testing.

# 🗁 Further Reading

* [Grafana k6 Documentation](https://grafana.com/docs/k6/latest/)
* [k6 Test Types](https://grafana.com/docs/k6/latest/testing-guides/test-types/)
* [k6 Scenarios](https://grafana.com/docs/k6/latest/using-k6/scenarios/)
* [k6 Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)
* [Artillery Documentation](https://www.artillery.io/docs)
* [Apache JMeter](https://jmeter.apache.org/usermanual/index.html)
* [Gatling Documentation](https://docs.gatling.io/)
* [Locust Documentation](https://docs.locust.io/)
* [autocannon](https://github.com/mcollina/autocannon)
* [PostgreSQL pgbench](https://www.postgresql.org/docs/current/pgbench.html)
* [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
* [Grafana Documentation](https://grafana.com/docs/)
