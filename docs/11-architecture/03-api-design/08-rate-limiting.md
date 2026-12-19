# Rate Limiting

Rate limiting is an API protection mechanism that controls how frequently a client can send requests within a defined period.

It helps prevent resource exhaustion, abusive traffic, brute-force attacks, accidental request floods, and excessive consumption of backend resources.

Rate limiting is an important part of API security, performance management, and service reliability.

# 🗁 What Is Rate Limiting?

Rate limiting restricts the number of requests a client can make within a specified time window.

For example:

```text
API Endpoint: GET /api/products

Limit: 100 requests
Window: 1 minute

Client:
  Requests 1–100 → Allowed
  Request 101 → Rejected
```

When a client exceeds its allowed request limit, the server typically responds with:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please try again later."
}
```

Rate limits can be applied to:

* Individual users.
* API keys.
* IP addresses.
* Authenticated accounts.
* Organizations or tenants.
* API endpoints.
* Application-wide traffic.
* Specific resource-intensive operations.

# 🗁 Why Rate Limiting Matters

An API without traffic controls can become vulnerable to excessive requests.

Rate limiting provides several benefits.

**Preventing abuse**

It limits automated scripts, abusive clients, and excessive API consumption.

**Protecting backend resources**

It prevents uncontrolled traffic from exhausting CPU, memory, database connections, and other resources.

**Reducing brute-force attempts**

Authentication endpoints can restrict repeated login attempts.

**Maintaining service availability**

Traffic controls help prevent one client from consuming resources needed by other clients.

**Controlling infrastructure costs**

Rate limiting can reduce unnecessary requests to paid third-party services and resource-intensive backend operations.

**Fair resource allocation**

Multi-tenant systems can prevent one tenant from monopolizing shared infrastructure.

# 🗁 Rate Limit Terminology

Understanding common terms makes rate-limit policies easier to design.

| Term | Meaning |
|---|---|
| Request quota | Maximum number of allowed requests |
| Time window | Period during which requests are counted |
| Request counter | Number of requests already consumed |
| Rate-limit key | Identifier used to track a client or resource |
| Burst | Short period of unusually high request activity |
| Throttling | Delaying or restricting excessive traffic |
| Quota | Allocated usage allowance |
| Reset time | When the current limit becomes available again |
| Retry delay | Suggested waiting period before another request |

A rate limit is often expressed as:

```text
100 requests per minute
```

This means a client can make up to 100 requests during the defined one-minute policy window.

The exact behavior depends on the selected rate-limiting algorithm.

# 🗁 Rate Limiting vs Throttling

Rate limiting and throttling are related but not identical.

**Rate limiting** defines how many requests a client is allowed to make within a specified period.

**Throttling** controls excessive traffic by slowing down, delaying, rejecting, or otherwise restricting requests.

For example:

```text
Rate limit:
  Maximum 100 requests per minute.

Throttling:
  Delay requests when traffic exceeds
  the service's processing capacity.
```

An API may enforce a rate limit by rejecting requests, while another system may queue or delay them.

# 🗁 Rate Limiting Strategies

Different APIs require different rate-limiting algorithms.

Common approaches include:

* Fixed Window Counter.
* Sliding Window Log.
* Sliding Window Counter.
* Token Bucket.
* Leaky Bucket.

Each algorithm has different characteristics regarding accuracy, burst handling, memory usage, and implementation complexity.

# 🗁 Fixed Window Counter

The Fixed Window Counter algorithm divides time into fixed intervals.

For example:

```text
Limit: 100 requests
Window: 60 seconds

12:00:00–12:00:59 → 100 requests
12:01:00–12:01:59 → 100 requests
```

The counter resets when a new window begins.

**How it works**

1. Identify the client.
2. Determine the current time window.
3. Read the client's request counter.
4. Reject the request if the limit is reached.
5. Otherwise increment the counter.
6. Allow the request.

Example:

```text
Client: user-42
Window: 12:00
Limit: 5

Request 1 → 1
Request 2 → 2
Request 3 → 3
Request 4 → 4
Request 5 → 5
Request 6 → Rejected
```

**Advantages**

* Simple implementation.
* Low memory requirements.
* Easy to understand.
* Efficient with Redis counters.

**Disadvantages**

The fixed-window approach can allow a burst around window boundaries.

For example:

```text
12:00:59 → 100 requests
12:01:00 → 100 requests
```

A client could send 200 requests in approximately two seconds while technically remaining within both windows.

**Redis implementation**

```text
Key: rate-limit:user-42:12:00
Value: 100
TTL: Remaining seconds in the window
```

A production implementation should increment and initialize the counter atomically, typically using a Redis script or an equivalent atomic operation.

# 🗁 Sliding Window Log

The Sliding Window Log algorithm stores the timestamp of each request.

When a new request arrives, timestamps outside the current window are removed.

The server then counts the remaining timestamps.

Example:

```text
Limit: 5 requests
Window: 60 seconds

Stored timestamps:
12:00:10
12:00:20
12:00:30
12:00:40
12:00:50

New request:
12:00:55

Result:
Rejected
```

At 12:01:11, the timestamp from 12:00:10 falls outside the 60-second window, allowing another request.

**How it works**

1. Identify the client.
2. Remove expired request timestamps.
3. Count the remaining timestamps.
4. Compare the count with the limit.
5. Reject or record the new request.

**Advantages**

* Accurate rolling-window enforcement.
* No fixed-window boundary burst problem.
* Easy to reason about.

**Disadvantages**

* Stores individual request timestamps.
* Requires more memory.
* Can become expensive for high-volume clients.

# 🗁 Sliding Window Counter

The Sliding Window Counter algorithm combines the current and previous fixed-window counters.

It estimates the number of requests within a rolling window by weighting the previous window according to how much of it overlaps the current window.

For example:

```text
Limit: 100 requests

Previous window count: 80
Current window count: 30

Current window progress: 25%

Estimated usage:

80 × 0.75 + 30 = 90
```

The estimated request count is 90.

The next request may be allowed because the estimated usage remains below the limit.

A general formula is:

$$
C = C_{previous}(1-p) + C_{current}
$$

Where:

* \(C\) is the estimated request count.
* \(C_{previous}\) is the previous window's count.
* \(C_{current}\) is the current window's count.
* \(p\) is the elapsed fraction of the current window.

**Advantages**

* More accurate than a simple fixed window.
* Uses less memory than a full request log.
* Handles window-boundary bursts more effectively.

**Disadvantages**

* Uses an approximation rather than exact request timestamps.
* Requires careful handling of time-window transitions.

# 🗁 Token Bucket Algorithm

The Token Bucket algorithm allows clients to make requests using available tokens.

A bucket has:

* A maximum capacity.
* A current token count.
* A token refill rate.

Each incoming request consumes one token.

If tokens are available, the request is allowed. Otherwise, the request is rejected or delayed.

Example:

```text
Bucket Capacity: 10 tokens
Refill Rate: 2 tokens/second

Initial Tokens: 10

Request 1 → 9 tokens
Request 2 → 8 tokens
Request 3 → 7 tokens
```

After one second, two tokens are added, up to the maximum capacity.

**How it works**

1. Create a bucket for the client.
2. Refill tokens according to elapsed time.
3. Cap tokens at the configured capacity.
4. Check whether at least one token exists.
5. Consume a token if available.
6. Allow or reject the request.

**Advantages**

* Supports controlled bursts.
* Handles variable traffic patterns.
* Allows sustained request rates.
* Suitable for APIs and distributed services.

**Disadvantages**

* Requires accurate token accounting.
* Distributed implementations need shared state or coordinated allocation.
* Configuration requires balancing burst capacity and sustained traffic.

# 🗁 Leaky Bucket Algorithm

The Leaky Bucket algorithm processes incoming requests at a controlled rate.

Requests enter a queue and leave at a fixed or configured processing rate.

If the queue becomes full, additional requests are rejected.

Example:

```text
Queue Capacity: 10 requests
Processing Rate: 2 requests/second

Incoming Requests:
  Request 1
  Request 2
  Request 3
  Request 4

Processing:
  2 requests per second
```

**How it works**

1. Incoming requests enter a queue.
2. The system processes requests at a controlled rate.
3. The queue stores requests waiting for processing.
4. Requests exceeding queue capacity are rejected.

**Advantages**

* Smooths traffic bursts.
* Produces predictable processing rates.
* Useful for protecting downstream systems.

**Disadvantages**

* Introduces request latency.
* Requires queue management.
* Long queues can increase memory usage.
* Not every API request can reasonably be delayed.

# 🗁 Comparing Rate-Limiting Algorithms

| Algorithm | Accuracy | Burst Handling | Memory Usage | Typical Use |
|---|---|---|---|---|
| Fixed Window | Basic | Boundary bursts possible | Low | Simple API quotas |
| Sliding Window Log | High | Precise rolling control | High | Strict usage limits |
| Sliding Window Counter | Approximate | Better boundary handling | Low | General-purpose APIs |
| Token Bucket | Controlled rate with bursts | Supports configured bursts | Low | Public APIs |
| Leaky Bucket | Controlled output rate | Smooths incoming bursts | Queue-dependent | Traffic shaping |

The best algorithm depends on the API's traffic profile and resource constraints.

# 🗁 Choosing a Rate-Limit Key

A rate-limit key determines which requests share the same counter or quota.

Common choices include:

**IP address**

```text
rate-limit:ip:203.0.113.10
```

Useful for anonymous endpoints, but multiple users may share one public IP address.

**Authenticated user**

```text
rate-limit:user:42
```

Useful for applications with authenticated accounts.

**API key**

```text
rate-limit:api-key:client-123
```

Useful for developer platforms and public APIs.

**Tenant**

```text
rate-limit:tenant:company-42
```

Useful for multi-tenant SaaS applications.

**Endpoint**

```text
rate-limit:user:42:POST:/api/orders
```

Useful when different endpoints have different resource requirements.

A production API can combine multiple keys and policies.

For example:

```text
Per IP:
  1,000 requests per hour

Per authenticated user:
  300 requests per minute

Per tenant:
  50,000 requests per day

Per payment endpoint:
  10 requests per minute
```

These values are illustrative and should be based on measured capacity and business requirements.

# 🗁 Rate Limiting by API Endpoint

Different endpoints have different resource requirements.

A lightweight endpoint:

```http
GET /api/health
```

May require only minimal restrictions.

A database-intensive endpoint:

```http
GET /api/reports/financial
```

May need a stricter limit.

An authentication endpoint:

```http
POST /api/auth/login
```

May require aggressive abuse protection.

A payment endpoint:

```http
POST /api/payments
```

May require both rate limiting and idempotency.

Example policy:

| Endpoint | Example Limit |
|---|---|
| GET /products | 100/minute |
| GET /reports | 10/minute |
| POST /auth/login | 5/minute |
| POST /payments | 10/minute |
| POST /contact | 3/minute |

The actual limits should reflect expected legitimate usage, abuse risk, and backend capacity.

# 🗁 HTTP Rate-Limit Headers

APIs should communicate rate-limit information to clients.

Common headers include:

```http
HTTP/1.1 200 OK
RateLimit-Limit: 100
RateLimit-Remaining: 42
RateLimit-Reset: 30
```

These are illustrative header values. The exact header conventions should follow the API's documented policy and the applicable standard.

A server may also use the widely recognized `Retry-After` header:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{
  "error": "rate_limit_exceeded",
  "message": "Request limit exceeded."
}
```

`Retry-After` can communicate either a delay in seconds or an HTTP date.

Clients should respect this guidance rather than immediately retrying.

# 🗁 HTTP 429 Too Many Requests

The standard HTTP status code for rate-limit rejection is:

```http
429 Too Many Requests
```

Example response:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 60

{
  "error": "too_many_requests",
  "message": "You have exceeded the allowed request rate.",
  "retry_after": 60
}
```

A useful response should communicate:

* That the request was rejected because of a rate limit.
* When the client may retry, when known.
* Which limit was exceeded, if appropriate.
* A machine-readable error identifier.

Avoid exposing internal infrastructure details.

# 🗁 Rate Limiting with Redis

Redis is commonly used for distributed rate limiting because it provides fast shared storage and atomic operations.

A simplified fixed-window design:

```text
Key:
  rate-limit:user:42

Value:
  15

Expiration:
  60 seconds
```

A basic Redis command sequence might look like:

```redis
INCR rate-limit:user:42
EXPIRE rate-limit:user:42 60
```

However, this sequence is not fully safe as a production implementation.

If the application crashes after `INCR` but before `EXPIRE`, the key may remain without an expiration.

A Redis Lua script can atomically increment the counter and set the expiration when the key is first created.

Conceptual script:

```lua
local current = redis.call("INCR", KEYS[1])

if current == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
end

return current
```

Application logic:

```javascript
const count = await redis.eval(
  fixedWindowScript,
  1,
  rateLimitKey,
  windowSeconds
);

if (count > limit) {
  return res.status(429).json({
    error: "rate_limit_exceeded"
  });
}
```

This example assumes that the Redis client exposes an `eval` method with this argument convention.

A production implementation must also handle Redis failures, key construction, clock behavior, and the exact window semantics.

# 🗁 Node.js and Express Rate Limiting

A common approach in Express is to use a dedicated rate-limiting middleware.

Installation:

```bash
npm install express-rate-limit
```

Basic implementation:

```javascript
import express from "express";
import { rateLimit } from "express-rate-limit";

const app = express();

const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,

  standardHeaders: true,
  legacyHeaders: false,

  message: {
    error: "rate_limit_exceeded",
    message: "Too many requests. Please try again later."
  }
});

app.use("/api", apiLimiter);

app.get("/api/products", (req, res) => {
  res.json({
    message: "Products retrieved successfully"
  });
});

app.listen(3000);
```

This example applies a shared policy to routes under `/api`.

For production systems with multiple application instances, configure a shared store such as Redis rather than relying on per-process memory.

# 🗁 Rate Limiting by User

Authenticated applications often need user-specific limits.

Example:

```javascript
const userRateLimit = rateLimit({
  windowMs: 60 * 1000,
  limit: 50,

  keyGenerator: (req) => {
    return `user:${req.user.id}`;
  },

  standardHeaders: true,
  legacyHeaders: false
});
```

This example assumes authentication middleware has already populated `req.user`.

When using IP-based identification, ensure the application's proxy configuration is correct. Otherwise, all clients may appear to share a proxy IP, or an attacker may manipulate forwarded headers if the proxy trust boundary is incorrectly configured.

# 🗁 Rate Limiting Behind a Reverse Proxy

Applications commonly run behind:

* Nginx.
* HAProxy.
* Cloud load balancers.
* API gateways.
* CDN providers.

The application may see the proxy's IP address rather than the original client address.

For example:

```text
Client IP:
  203.0.113.10

Reverse Proxy IP:
  10.0.0.5

Application sees:
  10.0.0.5
```

Forwarded headers such as `X-Forwarded-For` can communicate the original client address.

However, these headers must only be trusted when supplied by known and correctly configured proxies.

Incorrect proxy trust configuration can allow clients to spoof their IP-based rate-limit identity.

# 🗁 Rate Limiting in API Gateways

An API gateway can enforce rate limits before requests reach backend services.

```mermaid
flowchart TD
    A[API Client] --> B[API Gateway]
    B --> C{Rate Limit Check}

    C -->|Allowed| D[Backend Service]
    C -->|Exceeded| E[HTTP 429 Response]

    D --> F[Database]
    D --> G[External Service]
```

Benefits include:

* Centralized traffic policies.
* Reduced backend load.
* Consistent client quotas.
* API-key-based enforcement.
* Endpoint-specific policies.
* Easier integration with authentication and analytics.

However, gateway-level limits may need to be complemented by service-level protection for expensive operations.

# 🗁 Distributed Rate Limiting

A distributed application may run several application instances.

```mermaid
flowchart TD
    A[API Clients] --> B[Load Balancer]

    B --> C[Application Instance 1]
    B --> D[Application Instance 2]
    B --> E[Application Instance 3]

    C --> F[Shared Redis]
    D --> F
    E --> F
```

If each application instance maintains an independent counter, a client can exceed the intended global limit by sending requests across instances.

For example:

```text
Configured limit:
  100 requests per minute

Instance 1:
  100 requests

Instance 2:
  100 requests

Instance 3:
  100 requests

Potential combined traffic:
  300 requests
```

A shared counter allows all instances to enforce a common policy.

Distributed implementations must consider:

* Atomic counter updates.
* Shared storage availability.
* Network latency.
* Clock synchronization.
* Redis failover behavior.
* Hot keys.
* Multi-region coordination.
* Approximate versus strict enforcement.

# 🗁 Rate Limiting and Multi-Tenant Systems

Multi-tenant applications must balance resource usage across organizations.

A tenant-specific policy might look like:

```text
Free Plan:
  100 requests/minute

Professional Plan:
  1,000 requests/minute

Enterprise Plan:
  10,000 requests/minute
```

These are example tiers, not recommended universal values.

Tenant-level limits should be enforced independently of individual user limits when the goal is to protect shared organization resources.

A complete policy may combine:

```text
Global limit
  +
Tenant limit
  +
User limit
  +
Endpoint limit
```

This creates multiple layers of protection.

# 🗁 Rate Limiting for Authentication

Authentication endpoints are common targets for brute-force attacks.

Example policy:

```text
Endpoint:
  POST /auth/login

Limit:
  5 failed attempts per minute
```

Consider applying additional controls:

* Account-based attempt tracking.
* IP-based traffic limits.
* Progressive delays.
* Temporary account restrictions.
* Monitoring and alerting.
* Multi-factor authentication.
* Credential-stuffing detection.

Do not rely exclusively on IP addresses because attackers can distribute requests across many addresses, while legitimate users may share one IP.

# 🗁 Rate Limiting for Expensive Operations

Some operations consume significantly more resources than others.

Examples include:

* PDF generation.
* Video processing.
* Large report generation.
* Machine learning inference.
* Bulk imports.
* Database exports.
* Image transformations.

These endpoints may require lower request limits, concurrency limits, or background job queues.

A request-count limit alone may not protect a service when different requests have significantly different processing costs.

Weighted rate limiting can assign different token costs to different operations.

Example:

```text
GET /products:
  Cost = 1 token

GET /reports:
  Cost = 10 tokens

POST /exports:
  Cost = 25 tokens
```

This makes the limit more closely reflect actual resource consumption.

# 🗁 Rate Limiting and Concurrency Limits

Rate limiting controls request frequency over time.

Concurrency limiting controls how many operations can execute simultaneously.

For example:

```text
Rate Limit:
  100 requests per minute

Concurrency Limit:
  10 active report-generation jobs
```

A client may remain below the request-rate limit while still launching many expensive operations simultaneously.

Use concurrency controls where long-running tasks can exhaust workers, database connections, or memory.

# 🗁 Rate-Limit Failure Policies

A rate-limiting system depends on supporting infrastructure such as Redis or an API gateway.

If that infrastructure becomes unavailable, the application needs a defined failure policy.

**Fail-open**

Allow requests when rate-limit storage is unavailable.

Advantages:

* Maintains application availability.
* Avoids blocking legitimate traffic because of a rate-limiter outage.

Disadvantages:

* Removes or weakens traffic protection.
* Can expose backend systems to excessive traffic.

**Fail-closed**

Reject requests when rate-limit storage is unavailable.

Advantages:

* Preserves strict enforcement.
* Provides stronger protection for sensitive operations.

Disadvantages:

* Can block legitimate users.
* Makes the rate-limiter infrastructure a critical dependency.

The appropriate choice depends on the endpoint and its risk profile.

For example, a public health-check endpoint may use a different policy from an authentication or payment endpoint.

# 🗁 Monitoring and Observability

Rate limiting should be monitored like any other critical API capability.

Useful metrics include:

| Metric | Purpose |
|---|---|
| Total requests | Measures incoming traffic |
| Allowed requests | Measures accepted traffic |
| Rejected requests | Measures rate-limit enforcement |
| Rejection percentage | Identifies excessive throttling |
| Requests per client | Identifies heavy consumers |
| Redis latency | Measures rate-limit storage performance |
| Rate-limit errors | Identifies enforcement failures |
| Active concurrent requests | Measures simultaneous workload |

Useful monitoring events:

```text
rate_limit.allowed
rate_limit.rejected
rate_limit.storage_error
rate_limit.policy_updated
```

Avoid logging sensitive API keys, authentication tokens, or personal information.

# 🗁 Testing Rate Limiting

Rate-limiting tests should cover normal usage, limit boundaries, concurrent traffic, and infrastructure failures.

**Basic limit test**

* Send requests below the configured limit.
* Confirm that they succeed.
* Send requests beyond the limit.
* Confirm that the server returns `429`.

**Window reset test**

* Reach the configured limit.
* Wait until the window resets.
* Confirm that requests are accepted again.

**Concurrent request test**

* Send many requests simultaneously.
* Confirm that the limit is enforced without race-condition bypasses.

**Multiple client test**

* Use different authenticated users.
* Confirm that counters are isolated when required.

**Distributed instance test**

* Send requests through multiple application instances.
* Confirm that shared limits remain consistent.

**Proxy test**

* Verify that client identification works correctly behind trusted proxies.

**Storage failure test**

* Simulate Redis unavailability.
* Confirm that the configured fail-open or fail-closed policy works.

**Burst test**

* Generate traffic around time-window boundaries.
* Confirm that the selected algorithm behaves as expected.

# 🗁 Common Rate-Limiting Mistakes

**Using only IP-based limits**

Shared networks can cause legitimate users to consume the same quota.

**Using in-memory counters in a distributed application**

Each application instance may enforce a different limit.

**Ignoring atomicity**

Concurrent requests can bypass poorly implemented counters.

**Applying identical limits to every endpoint**

Resource-intensive operations need different policies from lightweight endpoints.

**Trusting forwarded IP headers from arbitrary clients**

This can allow identity spoofing and rate-limit bypasses.

**Returning 500 instead of 429**

A normal rate-limit rejection should use the appropriate HTTP status code.

**Ignoring legitimate traffic patterns**

Overly strict policies can make an API difficult to use.

**Allowing unbounded queues**

Delaying every excess request can create memory and latency problems.

**Failing to monitor rejected requests**

Without monitoring, the team may not recognize attacks, misconfigured clients, or inappropriate limits.

# 🗁 Best Practices

* Select an algorithm based on actual traffic requirements.
* Define limits per endpoint and client category.
* Use authenticated identities where appropriate.
* Use shared storage for distributed enforcement.
* Make counter updates atomic.
* Configure trusted proxy handling correctly.
* Return HTTP `429` for rejected requests.
* Provide useful retry information.
* Combine request-rate and concurrency limits for expensive operations.
* Apply stricter controls to authentication and sensitive endpoints.
* Monitor allowed and rejected traffic.
* Define infrastructure failure behavior.
* Test concurrent requests and window boundaries.
* Document quotas for API consumers.
* Review limits as application usage and infrastructure capacity change.

# 🗁 Implementation Checklist

* [ ] Identify endpoints that need traffic protection.
* [ ] Define rate-limit policies and time windows.
* [ ] Choose the appropriate algorithm.
* [ ] Determine the rate-limit identity key.
* [ ] Configure user, tenant, API-key, and IP limits where appropriate.
* [ ] Implement atomic counter updates.
* [ ] Configure shared storage for distributed deployments.
* [ ] Return HTTP `429 Too Many Requests`.
* [ ] Provide appropriate rate-limit and retry headers.
* [ ] Configure reverse-proxy trust correctly.
* [ ] Define fail-open or fail-closed behavior.
* [ ] Add concurrency limits for expensive operations.
* [ ] Implement monitoring and alerting.
* [ ] Test boundary conditions and concurrent traffic.
* [ ] Document rate-limit policies for API consumers.

# 🗁 Summary

Rate limiting controls how frequently clients can access an API within a defined period.

It protects backend resources, improves service reliability, limits abuse, and supports fair resource allocation.

Common algorithms include Fixed Window, Sliding Window Log, Sliding Window Counter, Token Bucket, and Leaky Bucket.

For distributed applications, shared storage and atomic operations are important for consistent enforcement. API gateways, Redis, authentication-aware policies, and monitoring provide additional protection.

A well-designed rate-limiting strategy balances resource protection with legitimate client usage.
