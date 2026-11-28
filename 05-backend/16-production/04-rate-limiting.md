# Rate Limiting

**Rate Limiting** is a technique used to control how many requests a client can make to an application within a defined period.

It protects backend systems from excessive traffic, automated abuse, brute-force attempts, and resource exhaustion.

For example, an API might allow a client to make:

* 100 requests per minute.
* 10 login attempts per 15 minutes.
* 1,000 requests per hour.

When a client exceeds the configured limit, the server can reject additional requests temporarily.

Example:

```text
Client
  │
  │  Request 1
  │  Request 2
  │  Request 3
  │  ...
  │  Request 101
  ▼
Rate Limiter
  │
  ├── Within limit ──────► Backend API
  │
  └── Limit exceeded ───► HTTP 429
```

Rate limiting is commonly implemented in:

* REST APIs.
* GraphQL APIs.
* Authentication systems.
* Public-facing applications.
* Payment services.
* SaaS platforms.
* Microservices.
* API gateways.

# 🗁 Why Rate Limiting Matters

Without rate limiting, a client can send an excessive number of requests and consume application resources.

This can lead to:

* High CPU utilization.
* Increased memory consumption.
* Database overload.
* Excessive external API usage.
* Increased infrastructure costs.
* Slow response times.
* Service unavailability.
* Brute-force authentication attempts.
* Automated scraping and abuse.

Rate limiting helps maintain application availability and predictable resource consumption.

# 🗁 How Rate Limiting Works

A rate limiter tracks requests associated with a particular identity.

That identity may be:

* IP address.
* User ID.
* API key.
* Access token.
* Organization ID.
* Client application.
* A combination of multiple identifiers.

A typical rate-limiting process:

* A client sends a request.
* The application identifies the client.
* The rate limiter retrieves the client's request history or counter.
* The limiter evaluates the configured policy.
* If the request is allowed, the counter or request history is updated.
* If the limit is exceeded, the application returns HTTP 429.

Example policy:

```text
Limit: 5 requests
Window: 60 seconds

Request 1  → Allowed
Request 2  → Allowed
Request 3  → Allowed
Request 4  → Allowed
Request 5  → Allowed
Request 6  → Rejected
```

The exact behavior depends on the selected rate-limiting algorithm.

# 🗁 Rate Limiting Algorithms

Several algorithms are used to implement rate limiting.

Common approaches include:

* Fixed Window Counter.
* Sliding Window Log.
* Sliding Window Counter.
* Token Bucket.
* Leaky Bucket.

Each algorithm has different characteristics.

# 🗁 Fixed Window Counter

The **Fixed Window Counter** divides time into fixed intervals and tracks the number of requests within each interval.

Example policy:

```text
Limit: 5 requests per minute

10:00:00 - 10:00:59
Maximum: 5 requests

10:01:00 - 10:01:59
Maximum: 5 requests
```

The counter resets when the next window begins.

Example:

```text
Window 1
──────────────
Request 1  ✓
Request 2  ✓
Request 3  ✓
Request 4  ✓
Request 5  ✓
Request 6  ✗

Counter resets

Window 2
──────────────
Request 1  ✓
Request 2  ✓
```

**Implementation Concept**

```typescript
interface RateLimitRecord {
  count: number;
  resetAt: number;
}

const requests = new Map<string, RateLimitRecord>();

function fixedWindowRateLimit(
  key: string,
  limit: number,
  windowMs: number,
): boolean {
  const now = Date.now();

  let record = requests.get(key);

  if (!record || now >= record.resetAt) {
    record = {
      count: 0,
      resetAt: now + windowMs,
    };
  }

  if (record.count >= limit) {
    requests.set(key, record);

    return false;
  }

  record.count++;

  requests.set(key, record);

  return true;
}
```

Usage:

```typescript
const allowed = fixedWindowRateLimit(
  "user:123",
  5,
  60_000,
);

console.log(allowed);
```

**Advantages**

* Simple implementation.
* Low memory requirements.
* Efficient counter operations.
* Easy to implement using Redis.

**Disadvantages**

* Can allow traffic bursts around window boundaries.
* Requests are grouped into arbitrary time intervals.
* Does not provide precise rolling-window behavior.

For example, a client could make five requests at 10:00:59 and another five at 10:01:00.

This allows ten requests within approximately two seconds despite a limit of five per minute.

# 🗁 Sliding Window Log

The **Sliding Window Log** records the timestamp of every request.

When a new request arrives:

* Remove timestamps older than the configured window.
* Count the remaining requests.
* Reject the request if the limit has been reached.
* Otherwise, record the new request timestamp.

Example:

```text
Limit: 5 requests per 60 seconds

Current time: 10:01:30

Request timestamps:
10:00:40
10:00:55
10:01:05
10:01:15
10:01:25
```

All five requests are within the last 60 seconds.

A sixth request is rejected.

**Implementation Concept**

```typescript
const requestLogs = new Map<string, number[]>();

function slidingWindowLog(
  key: string,
  limit: number,
  windowMs: number,
): boolean {
  const now = Date.now();

  const timestamps = requestLogs.get(key) ?? [];

  const validTimestamps = timestamps.filter(
    (timestamp) => now - timestamp < windowMs,
  );

  if (validTimestamps.length >= limit) {
    requestLogs.set(key, validTimestamps);

    return false;
  }

  validTimestamps.push(now);

  requestLogs.set(key, validTimestamps);

  return true;
}
```

**Advantages**

* Accurate rolling-window enforcement.
* Avoids fixed-window boundary bursts.
* Easy to understand.

**Disadvantages**

* Stores individual request timestamps.
* Memory usage increases with request volume.
* Requires cleanup of expired timestamps.
* Can become expensive for high-volume applications.

# 🗁 Sliding Window Counter

The **Sliding Window Counter** combines the previous fixed window and the current fixed window to estimate the request count for a rolling interval.

It uses:

* Previous window counter.
* Current window counter.
* Percentage of the previous window that overlaps the rolling interval.

Formula:

\[
C = C_{\text{current}} +
C_{\text{previous}} \times (1 - \alpha)
\]

Where:

* \(C\) is the estimated request count.
* \(C_{\text{current}}\) is the current window count.
* \(C_{\text{previous}}\) is the previous window count.
* \(\alpha\) is the elapsed fraction of the current window.

Example:

```text
Limit: 100 requests per minute

Previous window count: 80
Current window count: 40

Elapsed fraction: 0.25

Estimated count:

40 + 80 × (1 - 0.25)

40 + 60 = 100
```

The estimated count reaches the configured limit.

**Advantages**

* Lower memory consumption than a sliding log.
* Smoother behavior than a fixed window.
* Suitable for distributed rate limiting.
* Efficient counter-based implementation.

**Disadvantages**

* Uses an approximation.
* Does not track every request individually.
* Requires careful handling of window boundaries.

# 🗁 Token Bucket

The **Token Bucket** algorithm maintains a bucket containing tokens.

Each incoming request consumes one token.

Tokens are replenished at a configured rate until the bucket reaches its maximum capacity.

For example:

```text
Bucket capacity: 10 tokens
Refill rate: 2 tokens per second

Initial tokens: 10

Request 1 → 9 tokens
Request 2 → 8 tokens
Request 3 → 7 tokens

After 1 second:
2 tokens are replenished

Current tokens: 9
```

A request is allowed if at least one token is available.

Otherwise, it is rejected or delayed, depending on the implementation.

**Implementation Concept**

```typescript
interface TokenBucket {
  tokens: number;
  lastRefill: number;
}

const buckets = new Map<string, TokenBucket>();

function tokenBucket(
  key: string,
  capacity: number,
  refillRate: number,
): boolean {
  const now = Date.now();

  let bucket = buckets.get(key);

  if (!bucket) {
    bucket = {
      tokens: capacity,
      lastRefill: now,
    };
  }

  const elapsedSeconds =
    (now - bucket.lastRefill) / 1000;

  const replenished =
    elapsedSeconds * refillRate;

  bucket.tokens = Math.min(
    capacity,
    bucket.tokens + replenished,
  );

  bucket.lastRefill = now;

  if (bucket.tokens < 1) {
    buckets.set(key, bucket);

    return false;
  }

  bucket.tokens -= 1;

  buckets.set(key, bucket);

  return true;
}
```

Usage:

```typescript
const allowed = tokenBucket(
  "user:123",
  10,
  2,
);
```

**Advantages**

* Supports controlled bursts.
* Allows flexible traffic patterns.
* Efficient state management.
* Suitable for API gateways and distributed services.

**Disadvantages**

* Requires careful token-refill calculations.
* Burst capacity must be configured appropriately.
* Distributed implementations require shared or coordinated state.

# 🗁 Leaky Bucket

The **Leaky Bucket** algorithm processes incoming requests at a controlled rate.

Imagine a bucket with a small hole at the bottom:

* Requests enter the bucket.
* Requests are processed at a steady rate.
* If the bucket becomes full, additional requests are rejected or dropped.

Example:

```text
Incoming requests:
10 requests per second

Processing capacity:
2 requests per second

Queue capacity:
5 requests

Requests are processed steadily.
Excess requests are rejected when the queue is full.
```

**Advantages**

* Smooths traffic bursts.
* Provides predictable processing rates.
* Useful for controlling downstream workloads.

**Disadvantages**

* May introduce additional latency.
* Requires queue management.
* Excess traffic can be rejected.
* Does not provide the same burst flexibility as a token bucket.

# 🗁 Algorithm Comparison

| Algorithm | Burst Handling | Accuracy | Memory Usage | Common Use |
| --- | --- | --- | --- | --- |
| Fixed Window | Can allow boundary bursts | Moderate | Low | Basic API limits |
| Sliding Window Log | Strict rolling-window behavior | High | High | Precise limits |
| Sliding Window Counter | Smoother than fixed windows | Approximate | Low | Distributed APIs |
| Token Bucket | Allows controlled bursts | High for token accounting | Low | API gateways |
| Leaky Bucket | Smooths incoming traffic | Depends on queue behavior | Queue-dependent | Traffic shaping |

Choose an algorithm according to traffic patterns, fairness requirements, infrastructure, and implementation complexity.

# 🗁 Rate Limiting by IP Address

IP-based rate limiting groups requests by the client's IP address.

Example:

```text
192.0.2.10 → 100 requests/minute
192.0.2.11 → 100 requests/minute
192.0.2.12 → 100 requests/minute
```

This approach is useful for public endpoints and unauthenticated clients.

However, IP-based limiting has limitations:

* Multiple users may share one public IP address.
* Mobile users may change IP addresses.
* Corporate networks often use NAT.
* Attackers may distribute traffic across many IP addresses.
* Proxy configurations can affect the observed client address.

When running behind a reverse proxy, configure trusted proxy handling correctly.

Never blindly trust arbitrary client-supplied `X-Forwarded-For` values.

# 🗁 Rate Limiting by User ID

Authenticated applications can apply limits to individual user accounts.

Example:

```text
user:101 → 100 requests/minute
user:102 → 100 requests/minute
user:103 → 100 requests/minute
```

This is usually more reliable than IP-based limiting for authenticated users.

Example key:

```typescript
const key = `user:${user.id}`;
```

User-based limits are useful for:

* Account-specific API quotas.
* Subscription-based plans.
* Expensive application operations.
* Fair resource allocation.

# 🗁 Rate Limiting by API Key

Public APIs often identify clients using API keys.

Example:

```text
API Key A → 1,000 requests/hour
API Key B → 5,000 requests/hour
API Key C → 10,000 requests/hour
```

Different customers can receive different quotas.

Example:

```typescript
interface ApiPlan {
  requestsPerMinute: number;
}

const plans: Record<string, ApiPlan> = {
  free: {
    requestsPerMinute: 60,
  },

  pro: {
    requestsPerMinute: 600,
  },

  enterprise: {
    requestsPerMinute: 3000,
  },
};
```

The server should determine the customer's plan from trusted server-side information rather than accepting an arbitrary limit supplied by the client.

# 🗁 Rate Limiting by Endpoint

Different endpoints may require different limits.

For example:

| Endpoint | Example Limit |
| --- | --- |
| `GET /products` | 100 requests/minute |
| `GET /profile` | 60 requests/minute |
| `POST /login` | 5 attempts per 15 minutes |
| `POST /password/reset` | 3 requests per hour |
| `POST /payments` | 10 requests/minute |

Authentication, password recovery, and payment operations often need stricter policies than ordinary read endpoints.

The appropriate policy depends on business requirements and abuse risk.

# 🗁 HTTP 429 Too Many Requests

When a client exceeds a rate limit, the server commonly returns:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30
```

Response body:

```json
{
  "error": "Too Many Requests",
  "message": "Rate limit exceeded. Try again later."
}
```

HTTP status `429` indicates that the client has sent too many requests within a given period.

The `Retry-After` header can tell the client how long to wait before retrying.

It can contain either:

* A delay in seconds.
* An HTTP date.

Example:

```http
Retry-After: 30
```

This tells the client to wait approximately 30 seconds.

# 🗁 Rate Limit Response Headers

Rate-limit headers communicate quota information to clients.

Common fields include:

```http
RateLimit-Limit: 100
RateLimit-Remaining: 25
RateLimit-Reset: 30
```

These fields illustrate a common rate-limit reporting convention. Exact header names and semantics depend on the API's chosen standard and implementation.

An API may also use the standardized `RateLimit` and `RateLimit-Policy` fields defined by the relevant HTTP specification.

Clients should follow the API's documented response format rather than assuming every server uses identical headers.

# 🗁 Implementing Rate Limiting in Express

Express applications can use the `express-rate-limit` package.

Install:

```bash
npm install express-rate-limit
```

Create a rate limiter:

```typescript
import rateLimit from "express-rate-limit";

const limiter = rateLimit({
  windowMs: 60 * 1000,

  limit: 100,

  standardHeaders: "draft-8",

  legacyHeaders: false,

  message: {
    error: "Too Many Requests",
    message: "Please try again later.",
  },
});
```

Apply it to an API:

```typescript
import express from "express";

const app = express();

app.use("/api", limiter);
```

This applies the limiter to requests under `/api`.

For an authentication endpoint, use a stricter limiter:

```typescript
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,

  limit: 5,

  standardHeaders: "draft-8",

  legacyHeaders: false,

  message: {
    error: "Too Many Requests",
    message: "Too many login attempts.",
  },
});

app.post("/auth/login", loginLimiter, loginHandler);
```

For production, configure an appropriate shared store when multiple application instances need to enforce the same limits.

# 🗁 Redis-Based Rate Limiting

An in-memory rate limiter stores counters inside the application's process.

This creates a problem when an application runs multiple instances.

Example:

```text
                 Load Balancer
                       │
             ┌─────────┼─────────┐
             ▼         ▼         ▼
          Server A  Server B  Server C
             │         │         │
          Counter   Counter   Counter
             5         5         5
```

Each instance maintains its own counter.

A client might receive a larger effective quota simply by sending requests to different instances.

**Redis** provides shared storage for distributed rate limiting.

```text
             Load Balancer
                   │
          ┌────────┼────────┐
          ▼        ▼        ▼
       Server A Server B Server C
          │        │        │
          └────────┼────────┘
                   │
                   ▼
                 Redis
             Shared Counter
```

All application instances access the same rate-limit state.

Install:

```bash
npm install redis
```

Connect to Redis:

```typescript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL,
});

await redis.connect();
```

A simple fixed-window Redis implementation:

```typescript
async function redisRateLimit(
  key: string,
  limit: number,
  windowSeconds: number,
): Promise<boolean> {
  const redisKey = `rate-limit:${key}`;

  const count = await redis.incr(redisKey);

  if (count === 1) {
    await redis.expire(redisKey, windowSeconds);
  }

  return count <= limit;
}
```

Usage:

```typescript
const allowed = await redisRateLimit(
  "user:123",
  100,
  60,
);
```

This example demonstrates the basic concept.

For production, the increment and expiration operations should be performed atomically, for example with a Redis Lua script or another atomic operation. Otherwise, a failure between `INCR` and `EXPIRE` can leave a counter without an expiration.

# 🗁 Atomic Redis Rate Limiting

Redis supports Lua scripts for executing multiple operations atomically.

Example fixed-window implementation:

```lua
local count = redis.call("INCR", KEYS[1])

if count == 1 then
  redis.call("EXPIRE", KEYS[1], ARGV[1])
end

return count
```

Execute it from Node.js:

```typescript
const script = `
  local count = redis.call("INCR", KEYS[1])

  if count == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
  end

  return count
`;

async function atomicRateLimit(
  key: string,
  limit: number,
  windowSeconds: number,
): Promise<boolean> {
  const count = Number(
    await redis.eval(script, {
      keys: [`rate-limit:${key}`],
      arguments: [String(windowSeconds)],
    }),
  );

  return count <= limit;
}
```

Redis executes the script atomically relative to other Redis commands.

For more advanced requirements, use a carefully designed sliding-window or token-bucket implementation.

# 🗁 Rate Limiting in API Gateways

API gateways can enforce rate limits before requests reach backend services.

Examples of gateway technologies include:

* NGINX.
* Kong.
* Traefik.
* Amazon API Gateway.
* Cloudflare.
* Envoy.

Example NGINX configuration:

```nginx
http {
    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;

    server {
        listen 80;

        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;

            proxy_pass http://backend;
        }
    }
}
```

Explanation:

* `limit_req_zone` defines a shared request-limiting zone.
* `$binary_remote_addr` identifies clients by IP address.
* `zone=api_limit:10m` allocates memory for tracking state.
* `rate=10r/s` defines the processing rate.
* `burst=20` allows a temporary burst.
* `nodelay` allows permitted burst requests without intentionally delaying them.

NGINX uses a leaky-bucket-style request-limiting mechanism.

A gateway can centralize traffic policies and reduce the need to implement identical limits in every backend service.

# 🗁 Rate Limiting and Distributed Systems

Distributed applications require consistent rate-limit state across instances.

Common approaches include:

* Shared Redis counters.
* API gateway enforcement.
* Distributed quota services.
* Atomic database operations.
* Dedicated rate-limiting infrastructure.

Important considerations include:

**Consistency**

All application instances should evaluate limits against a consistent shared state when strict global quotas are required.

**Atomicity**

Concurrent requests must not incorrectly exceed a limit because of race conditions.

**Latency**

Every rate-limit check introduces some processing overhead. Remote storage calls should be efficient.

**Availability**

Decide what happens if the rate-limit storage becomes unavailable.

**Key Expiration**

Temporary counters should expire to prevent unbounded storage growth.

**High Availability**

Redis deployments should account for replication, failover, persistence requirements, and operational recovery.

# 🗁 Rate Limiting vs Throttling

Rate limiting and throttling are related but different traffic-control concepts.

**Rate Limiting**

Defines how many requests a client can make within a period.

Example:

```text
Maximum 100 requests per minute.
```

**Throttling**

Controls the rate at which requests are processed or accepted.

Example:

```text
Process requests at no more than 10 per second.
```

A rate limiter may reject requests immediately after the quota is exhausted.

A throttling system may delay, queue, or slow down processing to control resource consumption.

In practice, systems often combine both techniques.

# 🗁 Rate Limiting vs Quotas

A **Rate Limit** controls request frequency over a short period.

A **Quota** controls total usage over a larger period.

Example:

```text
Rate Limit:
100 requests per minute

Daily Quota:
50,000 requests per day

Monthly Quota:
1,000,000 requests per month
```

An API provider may enforce all three policies.

A client can remain within its per-minute rate limit while exhausting its daily quota.

# 🗁 Security Considerations

Rate limiting is an important security control, especially for public-facing applications.

Useful applications include:

**Brute-Force Protection**

Restrict repeated authentication attempts.

**Password Reset Abuse**

Limit password-reset requests to reduce account enumeration and email abuse.

**OTP Abuse**

Restrict one-time-password generation and verification attempts.

**Scraping Protection**

Limit automated collection of application data.

**API Abuse Prevention**

Prevent clients from consuming excessive resources.

**Resource Protection**

Protect expensive operations such as report generation, image processing, and external API calls.

Rate limiting alone does not provide complete protection against distributed denial-of-service attacks. It should be combined with infrastructure-level traffic filtering, authentication, bot protection, and other security controls.

# 🗁 Handling Trusted Proxies

Applications behind reverse proxies may receive forwarded client IP addresses.

Express provides proxy configuration:

```typescript
app.set("trust proxy", 1);
```

The value `1` means the application trusts one proxy hop.

Use a value or trust configuration that accurately matches the deployment topology.

Incorrect proxy trust settings can allow clients to manipulate the IP address used for rate limiting.

Never configure proxy trust broadly without understanding which network components are trusted.

# 🗁 Choosing a Rate-Limiting Strategy

| Requirement | Suitable Approach |
| --- | --- |
| Simple per-minute API limit | Fixed Window |
| Strict rolling-window limit | Sliding Window Log |
| Efficient approximate rolling limit | Sliding Window Counter |
| Controlled traffic bursts | Token Bucket |
| Smooth processing rate | Leaky Bucket |
| Multiple backend instances | Shared Redis or gateway |
| Different customer plans | API-key or user-based policies |
| Authentication protection | Endpoint-specific limits |

The best strategy depends on the required accuracy, traffic volume, acceptable burst size, and operational complexity.

# 🗁 Common Rate-Limiting Mistakes

**Using In-Memory Counters in Distributed Applications**

Each server maintains independent state, making limits inconsistent.

**Trusting Client-Supplied Identity**

Never accept an arbitrary user ID or subscription tier as the rate-limit identity without authentication and server-side verification.

**Incorrect Proxy Configuration**

An incorrect client IP can cause users to bypass limits or share limits unexpectedly.

**Using the Same Limit for Every Endpoint**

Login, password reset, payment, and ordinary read operations have different risk profiles.

**Ignoring Distributed Race Conditions**

Concurrent requests can exceed a limit if counter operations are not atomic.

**Forgetting Counter Expiration**

Counters without expiration can consume storage indefinitely.

**Returning HTTP 200 for Rejected Requests**

Use HTTP 429 when rejecting requests because of rate limits.

**Not Communicating Retry Information**

Clients benefit from `Retry-After` and documented quota headers.

**Blocking Legitimate Users**

Overly restrictive policies can affect users behind shared IP addresses.

**Relying Only on Rate Limiting for DDoS Protection**

Application-level limits do not replace network-level and infrastructure-level defenses.

# 🗁 Best Practices

* Select an algorithm based on traffic patterns and business requirements.
* Use authenticated identities for user-specific limits.
* Apply stricter policies to sensitive endpoints.
* Use API keys for public API client identification.
* Store shared rate-limit state in Redis or an API gateway when necessary.
* Make counter updates atomic.
* Set expiration times for temporary state.
* Configure trusted proxies correctly.
* Return HTTP 429 when requests exceed limits.
* Provide useful retry information.
* Monitor rejected requests and unusual traffic patterns.
* Consider subscription tiers and customer quotas.
* Avoid unnecessarily restrictive IP-based policies.
* Test concurrent requests and distributed deployments.
* Define a deliberate failure policy for rate-limit storage outages.

# 🗁 Practical Exercises

**Exercise: Build a Fixed Window Rate Limiter**

Create an Express middleware that allows 100 requests per minute per IP address.

Return HTTP 429 after the limit is reached.

**Exercise: Create Endpoint-Specific Limits**

Implement different policies for:

```text
POST /auth/login
POST /auth/register
POST /auth/password/reset
GET  /api/products
POST /api/payments
```

**Exercise: Add User-Based Rate Limiting**

Authenticate users and enforce separate request limits using their user IDs.

**Exercise: Implement a Token Bucket**

Build a token bucket with:

```text
Capacity: 10 tokens
Refill rate: 2 tokens/second
```

Test burst traffic and token replenishment.

**Exercise: Implement Redis-Based Limiting**

Move rate-limit state from an in-memory Map to Redis.

Test the behavior across multiple application instances.

**Exercise: Add Rate-Limit Headers**

Return appropriate limit, remaining quota, and reset information.

Include a `Retry-After` header when rejecting requests.

**Exercise: Test Concurrent Requests**

Send multiple requests simultaneously and verify that the configured limit is enforced correctly.

**Exercise: Configure NGINX Rate Limiting**

Place an NGINX reverse proxy in front of your backend.

Configure a request rate and burst allowance.

**Exercise: Implement Subscription-Based Limits**

Create free, pro, and enterprise API plans.

Apply different request limits based on trusted customer subscription data.

**Exercise: Monitor Rate-Limit Events**

Record rejected requests and build a dashboard showing:

* Requests per client.
* Rejected requests.
* Most frequently limited endpoints.
* Rate-limit violations over time.

# 🗁 Key Takeaways

* Rate limiting controls how frequently clients can access an application.
* It protects backend resources from excessive traffic and abuse.
* Fixed Window is simple but can allow boundary bursts.
* Sliding Window Log provides precise rolling-window enforcement.
* Sliding Window Counter offers an efficient approximation.
* Token Bucket allows controlled bursts.
* Leaky Bucket smooths traffic.
* HTTP 429 indicates that a client has exceeded a rate limit.
* Redis provides shared state for distributed rate limiting.
* Atomic operations are essential for reliable distributed counters.
* API gateways can enforce centralized traffic policies.
* Endpoint-specific and identity-based limits improve security and fairness.
* Rate limiting complements, but does not replace, broader security controls.

# 🗁 Further Reading

* [RFC 6585: Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585)
* [RFC 9333: RateLimit Fields for HTTP](https://www.rfc-editor.org/rfc/rfc9333)
* [Express Rate Limit Documentation](https://express-rate-limit.mintlify.app/)
* [Redis Documentation](https://redis.io/docs/latest/)
* [NGINX: Limiting Request Processing](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
* [Cloudflare: Rate Limiting](https://developers.cloudflare.com/waf/rate-limiting-rules/)
* [Kong: Rate Limiting Plugin](https://docs.konghq.com/hub/kong-inc/rate-limiting/)
