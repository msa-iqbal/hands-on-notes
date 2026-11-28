# API Rate Limiting

Rate limiting is an API protection mechanism that controls how frequently a client can make requests within a defined period.

It helps prevent excessive API usage, protects backend resources, and maintains service availability for legitimate users.

For example, an API might allow each authenticated user to make:

```text
100 requests per minute
```

If a client exceeds this limit, the API can reject additional requests temporarily.

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30
```

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later."
  }
}
```

Rate limiting is commonly used in public APIs, authentication endpoints, payment services, file uploads, search endpoints, and other resource-intensive operations.

# 🗁 What Is Rate Limiting?

Rate limiting defines how many requests a client can make within a specific time interval.

A rate limit generally consists of:

* **Limit:** Maximum number of permitted requests.
* **Time window:** Period during which requests are counted.
* **Identity:** Client, user, API key, IP address, or another identifier.
* **Enforcement:** Action taken when the limit is exceeded.
* **Reset behavior:** When the client can make requests again.

Example:

```text
Maximum Requests: 100
Time Window: 60 seconds
Client: user-101
```

The client can make up to 100 requests during the configured window.

The 101st request may receive a `429 Too Many Requests` response.

# 🗁 Why Rate Limiting Matters

Without rate limiting, a client could send an unlimited number of requests.

This can create several problems:

* Excessive CPU consumption.
* Database connection exhaustion.
* Increased memory usage.
* Unnecessary network traffic.
* Increased infrastructure costs.
* API abuse and automated scraping.
* Brute-force authentication attempts.
* Denial-of-service conditions.
* Reduced availability for other users.

Consider an API receiving requests from multiple clients:

```text
Client A ── 20 requests/minute ──┐
Client B ── 50 requests/minute ──┤
Client C ── 5000 requests/minute ├──> API Server
Client D ── 15 requests/minute ──┘
```

An unrestricted client can consume resources needed by everyone else.

Rate limiting helps enforce predictable usage and protect shared infrastructure.

# 🗁 Rate Limiting vs Throttling

Rate limiting and throttling are related but describe different aspects of traffic control.

**Rate limiting**

Defines the maximum request rate permitted for a client or resource.

**Throttling**

Controls how traffic is handled when demand exceeds available capacity or an allowed rate.

Depending on the system, throttling may delay requests, reduce processing rates, queue work, or reject requests.

Example:

```text
Rate Limit:
100 requests per minute

Throttling:
Delay requests when the permitted processing rate is reached.
```

Some API frameworks use these terms interchangeably, so always check the behavior provided by the implementation.

# 🗁 Common Rate Limiting Strategies

Different algorithms provide different trade-offs in accuracy, memory usage, and implementation complexity.

Common approaches include:

* Fixed window counter.
* Sliding window log.
* Sliding window counter.
* Token bucket.
* Leaky bucket.

# 🗁 Fixed Window Counter

The fixed window algorithm divides time into fixed intervals and counts requests within each interval.

Example configuration:

```text
Limit: 5 requests
Window: 60 seconds
```

Suppose the window begins at 10:00:00.

```text
10:00:00 - 10:01:00

Request 1  → Allowed
Request 2  → Allowed
Request 3  → Allowed
Request 4  → Allowed
Request 5  → Allowed
Request 6  → Rejected
```

At 10:01:00, a new window starts and the counter resets.

**Advantages**

* Simple implementation.
* Low memory consumption.
* Efficient counter storage.
* Easy to understand and maintain.

**Disadvantages**

* Requests can burst around window boundaries.
* Traffic may temporarily exceed the intended average rate.

For example:

```text
10:00:59 → 5 requests
10:01:00 → 5 requests
```

A client can make 10 requests within approximately one second even though the configured limit is five requests per minute.

This is called the fixed-window boundary burst problem.

# 🗁 Sliding Window Log

The sliding window log algorithm stores the timestamp of each accepted request.

For every incoming request:

* Remove timestamps outside the current window.
* Count the remaining timestamps.
* Reject the request if the limit is reached.
* Otherwise, record the current timestamp and allow the request.

Example:

```text
Limit: 5 requests
Window: 60 seconds
Current Time: 10:01:00
```

The system counts requests made between:

```text
10:00:00 and 10:01:00
```

Older timestamps are removed as the window moves forward.

**Advantages**

* Accurate rolling-window enforcement.
* Avoids fixed-window boundary bursts.
* Straightforward conceptual model.

**Disadvantages**

* Stores individual request timestamps.
* Memory consumption grows with request volume.
* Requires timestamp cleanup.

This algorithm is useful when precise rolling-window behavior is important and request volume is manageable.

# 🗁 Sliding Window Counter

The sliding window counter algorithm combines the previous and current fixed-window counters.

It estimates the number of requests in the current rolling window by weighting the previous window's counter.

The calculation is:

\[
C = C_{\text{current}} +
C_{\text{previous}} \times (1-P)
\]

Where:

* \(C\) is the estimated request count.
* \(C_{\text{current}}\) is the current window's request count.
* \(C_{\text{previous}}\) is the previous window's request count.
* \(P\) is the elapsed fraction of the current window.

Example:

```text
Previous Window Count: 100
Current Window Count: 40
Elapsed Current Window: 25%
```

The estimated count is:

\[
C = 40 + 100 \times (1 - 0.25)
\]

\[
C = 115
\]

A configured limit of 120 would permit another request.

**Advantages**

* Lower memory usage than a full sliding window log.
* Smoother behavior around window boundaries.
* Suitable for distributed counters.

**Disadvantages**

* Uses an approximation.
* Does not know the exact timestamps of previous requests.
* Requires correct counter and time-window management.

# 🗁 Token Bucket

The token bucket algorithm allows requests when sufficient tokens are available.

A bucket has:

* A maximum token capacity.
* A token refill rate.
* A current token count.

Each accepted request consumes one token.

Tokens are replenished over time until the bucket reaches its maximum capacity.

Example:

```text
Bucket Capacity: 10 tokens
Refill Rate: 1 token/second
Request Cost: 1 token
```

If the bucket contains 10 tokens, the client can immediately make 10 requests.

After those requests consume all tokens, another request must wait for a token to become available.

```text
Initial Tokens: 10
      |
      v
Request → Consume 1 Token
      |
      v
Remaining Tokens: 9
      |
      v
Refill Over Time
      |
      v
Bucket Restored
```

**Advantages**

* Supports controlled bursts.
* Limits long-term request rates.
* Flexible token refill policies.
* Suitable for APIs with varying traffic patterns.

**Disadvantages**

* Requires accurate token accounting.
* Distributed implementations need atomic updates.
* Configuration can be less intuitive than a fixed counter.

Token bucket is a popular choice when an API should allow occasional bursts without permitting sustained excessive traffic.

# 🗁 Leaky Bucket

The leaky bucket algorithm processes incoming requests at a controlled rate.

Requests enter a queue and leave at a configured processing rate.

Example:

```text
Incoming Requests
       |
       v
   +-------+
   | Queue |
   +-------+
       |
       v
Controlled Processing Rate
       |
       v
   API Service
```

If the queue reaches its capacity, additional requests may be rejected.

**Advantages**

* Smooths incoming traffic.
* Controls the processing rate.
* Helps protect downstream services.
* Useful for systems that need predictable workloads.

**Disadvantages**

* Requires queue management.
* Can increase request latency.
* Queue overflow needs an explicit policy.
* Long queues can consume memory.

The leaky bucket is particularly useful when controlling how quickly work reaches a downstream system.

# 🗁 Comparing Rate Limiting Algorithms

| Algorithm | Memory Usage | Burst Handling | Accuracy |
| --- | --- | --- | --- |
| Fixed Window | Low | Boundary bursts possible | Exact per fixed window |
| Sliding Window Log | High | Smooth | Exact rolling window |
| Sliding Window Counter | Low | Smooth approximation | Approximate |
| Token Bucket | Low | Allows configured bursts | Controlled token accounting |
| Leaky Bucket | Depends on queue | Smooths traffic | Controlled processing rate |

There is no universally best algorithm.

Choose based on the API's traffic patterns, infrastructure, latency requirements, and enforcement goals.

# 🗁 Identifying API Clients

Rate limiting requires a reliable way to identify clients.

Common identifiers include:

**IP Address**

Useful for anonymous public endpoints.

```text
192.0.2.10
```

**Authenticated User ID**

Useful for controlling usage per account.

```text
user-101
```

**API Key**

Useful for developer platforms and machine-to-machine integrations.

```text
api-key-abc123
```

**Tenant ID**

Useful for multi-tenant applications.

```text
tenant-101
```

**Combination of Identifiers**

An API can enforce different limits for the same request using multiple identities.

For example:

```text
Global API Limit
       |
       v
Tenant Limit
       |
       v
User Limit
       |
       v
Endpoint Limit
```

A request must satisfy every applicable policy.

# 🗁 IP-Based Rate Limiting

IP-based rate limiting identifies clients by their network address.

Example:

```text
Client IP: 192.0.2.10
Limit: 100 requests/minute
```

This is useful for anonymous endpoints, such as:

* Public search.
* Login attempts.
* Registration.
* Password reset.
* Public content APIs.

However, IP-based limits have limitations.

Multiple users may share one public IP address through NAT, while a single user may access an API through multiple IP addresses.

A malicious client may also distribute requests across different IP addresses.

IP-based rate limiting should therefore be combined with other controls where appropriate.

# 🗁 Reverse Proxies and Client IP Detection

When an application runs behind a reverse proxy, load balancer, or CDN, the direct connection IP may belong to the proxy rather than the original client.

Forwarding headers such as:

```http
X-Forwarded-For: 192.0.2.10
```

may contain the original client address.

In Express, proxy trust must be configured carefully:

```javascript
app.set("trust proxy", 1);
```

The number or configuration must match the actual trusted proxy topology.

Do not blindly trust arbitrary client-supplied forwarding headers.

Only trusted proxies should be allowed to supply the address used for rate limiting.

Incorrect proxy trust configuration can let attackers spoof their apparent client IP and bypass limits.

# 🗁 User-Based Rate Limiting

Authenticated APIs can identify clients through the authenticated user.

Example:

```javascript
const key = `user:${req.user.id}`;
```

This is generally more meaningful than IP-based limiting for account-specific operations.

A user might have:

```text
Free Plan:
100 requests/minute

Pro Plan:
1000 requests/minute

Enterprise Plan:
5000 requests/minute
```

The rate limiter can load the appropriate policy from the user's subscription or tenant configuration.

The identity must come from verified authentication context, not an untrusted request body or query parameter.

# 🗁 Endpoint-Specific Rate Limits

Different endpoints have different resource requirements and abuse risks.

For example:

| Endpoint | Example Limit |
| --- | ---: |
| Public content | 100 requests/minute |
| Search | 30 requests/minute |
| Login | 5 attempts/minute |
| Password reset | 3 requests/hour |
| File upload | 10 requests/minute |
| Payment creation | 10 requests/minute |

These values are illustrative, not universal recommendations.

A login endpoint may require stricter protection than a lightweight health endpoint.

A search endpoint may need a lower limit because each request triggers expensive database queries.

Endpoint-specific policies provide more control than one global limit.

# 🗁 Implementing Rate Limiting in Express

Express applications can use middleware to enforce rate limits.

A commonly used package is `express-rate-limit`.

Install it:

```bash
npm install express-rate-limit
```

Import and configure the middleware:

```javascript
import express from "express";
import { rateLimit } from "express-rate-limit";

const app = express();

const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: {
    error: {
      code: "RATE_LIMIT_EXCEEDED",
      message: "Too many requests. Please try again later.",
    },
  },
});

app.use("/api", apiLimiter);

app.get("/api/users", (req, res) => {
  res.json({
    data: [],
  });
});

app.listen(3000);
```

This example applies a limit of 100 requests per minute to routes under `/api`.

The package's default store is suitable for a single application process or development environment, but it does not automatically provide shared counters across multiple instances.

Production deployments with multiple instances should use an appropriate shared store.

# 🗁 Route-Specific Rate Limiting

You can apply different limits to different endpoints.

```javascript
import express from "express";
import { rateLimit } from "express-rate-limit";

const app = express();

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

const searchLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 30,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.post("/api/login", loginLimiter, loginHandler);

app.get("/api/search", searchLimiter, searchHandler);
```

This allows the application to apply policies according to endpoint sensitivity and processing cost.

# 🗁 Custom Rate Limiting Middleware

A simple in-memory fixed-window implementation helps explain the underlying mechanism.

```javascript
const requestCounts = new Map();

function rateLimiter({
  windowMs,
  limit,
}) {
  return (req, res, next) => {
    const key = req.ip;
    const now = Date.now();

    const existing = requestCounts.get(key);

    if (!existing || now >= existing.resetAt) {
      requestCounts.set(key, {
        count: 1,
        resetAt: now + windowMs,
      });

      return next();
    }

    if (existing.count >= limit) {
      const retryAfter = Math.ceil(
        (existing.resetAt - now) / 1000
      );

      res.set("Retry-After", String(retryAfter));

      return res.status(429).json({
        error: {
          code: "RATE_LIMIT_EXCEEDED",
          message: "Too many requests",
        },
      });
    }

    existing.count += 1;

    next();
  };
}

app.use(
  "/api",
  rateLimiter({
    windowMs: 60 * 1000,
    limit: 100,
  })
);
```

This example demonstrates the fixed-window counter concept.

It is not a complete production implementation because:

* Counters exist only in process memory.
* Different server instances do not share counters.
* The map needs expiration and cleanup.
* Process restarts reset all counters.
* Concurrent operations are not coordinated across instances.
* A large number of unique client identities can consume memory.

Use a shared rate-limiting store and an established implementation for production workloads.

# 🗁 Distributed Rate Limiting

A single server can maintain counters in memory.

However, production applications commonly run multiple instances.

```text
              Load Balancer
                    |
          +---------+---------+
          |         |         |
          v         v         v
       API 1     API 2     API 3
          |         |         |
          +---------+---------+
                    |
                    v
               Shared Redis
```

If each server maintains its own counter, a client may distribute requests across instances and exceed the intended global limit.

A shared store allows all instances to coordinate.

Redis is commonly used because it provides fast shared storage and atomic operations.

# 🗁 Redis-Based Rate Limiting

A Redis-based rate limiter can maintain request counters in a shared store.

A simple fixed-window design uses:

```text
rate-limit:user-101:2026-11-22T10:00
```

The key identifies the user and time window.

A request can increment the counter:

```redis
INCR rate-limit:user-101:2026-11-22T10:00
```

The first request should establish an expiration time:

```redis
EXPIRE rate-limit:user-101:2026-11-22T10:00 60
```

However, performing `INCR` and `EXPIRE` as separate operations can introduce a failure window.

A production implementation should execute the counter update and expiration assignment atomically, for example through a Redis Lua script or an appropriate Redis transaction.

Conceptual Lua script:

```lua
local count = redis.call("INCR", KEYS[1])

if count == 1 then
  redis.call("EXPIRE", KEYS[1], ARGV[1])
end

return count
```

The application can compare the returned count with the configured limit.

If the count exceeds the limit, it responds with `429 Too Many Requests`.

For production systems, consider an established Redis-backed rate-limiting library rather than implementing every algorithm manually.

# 🗁 Rate Limiting with Redis and Express

A Redis-backed store can be integrated with Express rate-limiting middleware.

For example, using `rate-limit-redis` with a compatible Redis client:

```bash
npm install express-rate-limit rate-limit-redis redis
```

```javascript
import express from "express";
import { createClient } from "redis";
import { rateLimit } from "express-rate-limit";
import { RedisStore } from "rate-limit-redis";

const app = express();

const redis = createClient({
  url: process.env.REDIS_URL,
});

await redis.connect();

const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,

  store: new RedisStore({
    sendCommand: (...args) => redis.sendCommand(args),
  }),

  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.use("/api", apiLimiter);

app.listen(3000);
```

The shared Redis store allows application instances using the same store configuration to enforce coordinated limits.

The Redis connection should be managed as part of the application's lifecycle, including error handling and graceful shutdown.

# 🗁 HTTP Rate Limit Headers

Rate limit headers help clients understand their current request allowance.

Common header concepts include:

| Header | Purpose |
| --- | --- |
| `RateLimit-Limit` | Advertised request limit |
| `RateLimit-Remaining` | Remaining request allowance |
| `RateLimit-Reset` | Time until the limit resets |
| `Retry-After` | Suggested wait before retrying |

The standardized `RateLimit` header fields are defined by the relevant HTTP specification, while legacy implementations may use headers such as `X-RateLimit-Limit` and `X-RateLimit-Remaining`.

Example:

```http
HTTP/1.1 200 OK
RateLimit-Limit: 100
RateLimit-Remaining: 42
RateLimit-Reset: 30
Content-Type: application/json
```

A client can use these values to avoid unnecessary requests.

Do not assume every API uses the same header format or reset semantics. Document the exact contract.

# 🗁 Handling 429 Too Many Requests

When a client exceeds the configured rate limit, the API should normally return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json
```

Response body:

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please retry later.",
    "retryAfter": 30
  }
}
```

The `Retry-After` header communicates when the client should retry.

A client should not immediately retry a rate-limited request in a tight loop.

For automated clients, use exponential backoff with jitter when appropriate.

Example:

```javascript
function calculateRetryDelay(attempt) {
  const baseDelay = 1000;
  const maxDelay = 30000;

  const exponentialDelay = Math.min(
    baseDelay * 2 ** attempt,
    maxDelay
  );

  const jitter = Math.random() * 1000;

  return exponentialDelay + jitter;
}
```

This reduces synchronized retries from many clients.

For `429` responses, the client should also respect a valid `Retry-After` value when provided.

# 🗁 Rate Limiting and Authentication

Authentication endpoints need specialized rate-limiting policies.

Examples include:

* Login attempts.
* Password reset requests.
* Email verification requests.
* One-time password verification.
* Account registration.
* Token refresh operations.

A useful approach combines multiple identities.

For example:

```text
Login Request
     |
     +---- IP-Based Limit
     |
     +---- Account-Based Limit
     |
     +---- Device or Risk-Based Controls
```

IP-based limiting helps control high-volume traffic from one network address.

Account-based limiting helps prevent attackers from distributing attempts across multiple IP addresses against the same account.

Be careful not to allow attackers to permanently lock out another user's account simply by exhausting an account-specific request limit.

Use suitable authentication protections and abuse detection alongside rate limiting.

# 🗁 Rate Limiting and API Plans

Public API platforms often provide different usage limits for different subscription plans.

Example:

| Plan | Example Limit |
| --- | ---: |
| Free | 60 requests/minute |
| Pro | 600 requests/minute |
| Business | 3000 requests/minute |
| Enterprise | Custom |

These are illustrative values.

The rate limiter can retrieve a policy based on the authenticated user's subscription or tenant.

```javascript
async function getRateLimitForUser(user) {
  const limits = {
    free: 60,
    pro: 600,
    business: 3000,
  };

  return limits[user.plan] ?? 60;
}
```

In a production application, plan information should come from a trusted server-side source.

Changing a client-supplied plan name must never increase the user's permitted request rate.

# 🗁 Global and Local Rate Limits

Rate limiting can be applied at different infrastructure layers.

**Global Rate Limit**

Controls overall traffic entering the system.

**Tenant Rate Limit**

Controls traffic generated by a customer organization.

**User Rate Limit**

Controls traffic generated by an individual account.

**Endpoint Rate Limit**

Controls traffic to a particular operation.

**Infrastructure Rate Limit**

Protects a database, payment provider, or another downstream dependency.

Example:

```text
                 Incoming Request
                        |
                        v
                 Global Rate Limit
                        |
                        v
                 Tenant Rate Limit
                        |
                        v
                  User Rate Limit
                        |
                        v
                Endpoint Rate Limit
                        |
                        v
                Business Operation
```

Layered enforcement makes it easier to protect both the API as a whole and individual resources.

# 🗁 Rate Limiting at the API Gateway

An API gateway can enforce rate limits before requests reach application servers.

```text
Client
  |
  v
API Gateway
  |
  +---- Authentication
  |
  +---- Rate Limiting
  |
  +---- Request Validation
  |
  v
Backend Services
```

Benefits include:

* Centralized traffic policies.
* Protection before application execution.
* Shared enforcement across services.
* API key and consumer-based limits.
* Reduced load on backend applications.

However, application-level limits may still be necessary.

A gateway may enforce general request quotas, while an individual service enforces business-specific limits such as payment attempts or expensive report generation.

# 🗁 Rate Limiting and Denial of Service

Rate limiting helps reduce the impact of excessive request traffic, but it is not a complete DDoS protection mechanism.

A distributed attack can originate from many different IP addresses.

Other protective mechanisms may include:

* CDN-based traffic filtering.
* Web application firewalls.
* Network-level filtering.
* Bot detection.
* Connection limits.
* Request size limits.
* Authentication and abuse detection.
* Infrastructure-level traffic protection.

Rate limiting should be one layer in a broader defense strategy.

# 🗁 Choosing the Right Algorithm

The appropriate algorithm depends on the intended traffic behavior.

| Requirement | Suitable Approach |
| --- | --- |
| Simple request quotas | Fixed Window |
| Precise rolling limits | Sliding Window Log |
| Efficient rolling approximation | Sliding Window Counter |
| Allow controlled bursts | Token Bucket |
| Smooth downstream processing | Leaky Bucket |
| Multi-instance enforcement | Shared distributed store |
| API gateway enforcement | Gateway-native rate limiting |

For many APIs, a token bucket or sliding window counter is a practical starting point.

For sensitive operations, combine algorithm selection with account-based limits, persistent abuse controls, and business-specific policies.

# 🗁 Monitoring Rate Limits

Rate limiting should be observable.

Useful metrics include:

* Total incoming requests.
* Allowed requests.
* Rejected requests.
* Rejection rate.
* Requests by endpoint.
* Requests by tenant.
* Requests by API key.
* Rate-limit storage latency.
* Redis errors.
* Number of clients repeatedly exceeding limits.

Example structured log:

```json
{
  "event": "rate_limit_exceeded",
  "userId": "user-101",
  "endpoint": "/api/search",
  "limit": 30,
  "windowSeconds": 60,
  "requestCount": 31
}
```

Avoid logging credentials, access tokens, or sensitive request data.

Monitoring helps identify abuse, incorrect policies, legitimate clients experiencing limits, and infrastructure problems.

# 🗁 Common Rate Limiting Mistakes

**Using only in-memory counters in a distributed application**

Different instances maintain independent limits.

**Trusting arbitrary forwarding headers**

Attackers may spoof their apparent IP address.

**Applying one limit to every endpoint**

Different operations have different costs and security requirements.

**Ignoring authenticated identities**

IP-based limits alone may be insufficient for account-specific usage.

**Returning 200 for rejected requests**

Use `429 Too Many Requests` when a request is rejected because of rate limiting.

**Retrying immediately**

Aggressive retries can increase system load.

**Forgetting storage expiration**

Expired counters can accumulate and consume unnecessary storage.

**Using non-atomic counter updates**

Concurrent requests may bypass the intended limit.

**Ignoring infrastructure limits**

Application-level limits may not protect a downstream database or third-party service adequately.

**Treating rate limiting as complete DDoS protection**

Distributed attacks require additional infrastructure-level defenses.

# 🗁 Practical Exercises

**Exercise: Implement a fixed-window limiter**

Create Express middleware that permits a configured number of requests per minute.

**Exercise: Add endpoint-specific policies**

Configure separate limits for login, search, and public content endpoints.

**Exercise: Identify clients by user ID**

Use authenticated user information instead of relying exclusively on IP addresses.

**Exercise: Implement a token bucket**

Create a token bucket that supports a configurable capacity and refill rate.

**Exercise: Integrate Redis**

Move counters into Redis so multiple application instances share the same limits.

**Exercise: Return rate-limit headers**

Expose the configured limit, remaining allowance, and reset information.

**Exercise: Handle rejected requests**

Return a structured `429` response with a suitable `Retry-After` value.

**Exercise: Test concurrency**

Send many simultaneous requests and verify that the configured limit is enforced correctly.

**Exercise: Simulate abuse**

Generate traffic from multiple clients and observe how the application handles excessive requests.

**Exercise: Monitor rate limiting**

Track allowed and rejected requests using structured logs and metrics.

# 🗁 Key Takeaways

* Rate limiting controls how frequently clients can access an API.
* It protects application resources and helps maintain service availability.
* Fixed Window, Sliding Window, Token Bucket, and Leaky Bucket are common algorithms.
* Token Bucket supports controlled bursts while limiting sustained traffic.
* Rate limits can be based on IP addresses, users, API keys, tenants, or endpoints.
* Reverse proxy configuration affects reliable client IP detection.
* Distributed applications need shared counters or coordinated enforcement.
* Redis is a common choice for distributed rate-limiting storage.
* `429 Too Many Requests` indicates that a client exceeded an applicable limit.
* `Retry-After` helps clients determine when to retry.
* Authentication endpoints and expensive operations often need specialized policies.
* API gateways can enforce centralized limits, while services can enforce business-specific limits.
* Rate limiting is one layer of API security, not a complete DDoS defense.
* Monitoring and testing are essential for reliable rate-limit enforcement.
