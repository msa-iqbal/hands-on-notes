# Redis HyperLogLogs

A **Redis HyperLogLog (HLL)** is a probabilistic data structure designed to estimate the number of unique elements in a dataset.

It is particularly useful when an application needs to count distinct values across a large dataset without storing every individual value.

For example, consider an application that tracks website visitors.

If 100,000 requests arrive during a day, many may come from the same visitors. Counting unique visitors requires identifying distinct visitor IDs rather than counting every request.

A Redis HyperLogLog can estimate the number of unique visitors using a very small and nearly fixed amount of memory.

# 🗁 Understanding Cardinality

**Cardinality** refers to the number of distinct elements in a collection.

Consider this dataset:

```text
visitor-101
visitor-102
visitor-103
visitor-101
visitor-104
visitor-102
visitor-105
```

Total elements:

```text
7
```

Unique elements:

```text
5
```

The cardinality is therefore `5`.

In Redis, different data structures can calculate cardinality:

| Data structure | Command | Counting behavior |
| --- | --- | --- |
| Set | `SCARD` | Exact |
| HyperLogLog | `PFCOUNT` | Approximate |
| Bitmap | `BITCOUNT` | Exact count of set bits |

A Set stores individual members, while a HyperLogLog maintains a compact statistical representation that estimates their distinct count.

# 🗁 How HyperLogLog Works

HyperLogLog uses hashing and probabilistic estimation to approximate the number of distinct elements.

Conceptually, it works through these stages:

* Input elements are passed through a hash function.
* The resulting hash values are examined for statistical patterns.
* The algorithm uses multiple registers to record information about those patterns.
* A statistical estimation formula combines the register values to estimate cardinality.

The important idea is that HyperLogLog does not need to remember every original element.

It retains statistical information sufficient for estimating the number of unique elements.

Redis uses a HyperLogLog implementation with:

* **16,384 registers**.
* A standard relative error of approximately **0.81%**.
* A maximum representation size of approximately **12 KB** per HyperLogLog key, excluding Redis key and object overhead.

The actual encoded representation can be smaller for low-cardinality datasets.

The memory requirement is therefore much smaller than storing millions of unique identifiers in a conventional Set.

# 🗁 PFADD

`PFADD` adds one or more elements to a HyperLogLog.

Syntax:

```redis
PFADD key element [element ...]
```

Example:

```redis
PFADD visitors:2026-11-24 visitor:101
PFADD visitors:2026-11-24 visitor:102
PFADD visitors:2026-11-24 visitor:103
```

Add multiple visitors in one command:

```redis
PFADD visitors:2026-11-24 visitor:104 visitor:105 visitor:106
```

Add an existing visitor:

```redis
PFADD visitors:2026-11-24 visitor:101
```

Adding an existing element does not increase the estimated cardinality simply because it was submitted again.

Return values:

* `1`: The internal HyperLogLog representation changed.
* `0`: The representation did not change.

Important: A return value of `1` does not mean exactly one new unique element was added. It indicates that the internal representation changed.

# 🗁 PFCOUNT

`PFCOUNT` estimates the number of unique elements represented by one or more HyperLogLog keys.

Syntax:

```redis
PFCOUNT key [key ...]
```

Example:

```redis
PFADD visitors:2026-11-24 visitor:101 visitor:102 visitor:103
PFADD visitors:2026-11-24 visitor:102 visitor:104 visitor:105
```

Count unique visitors:

```redis
PFCOUNT visitors:2026-11-24
```

Possible result:

```text
5
```

Although HyperLogLog is probabilistic, the result is returned as an integer estimate.

You can also count the estimated cardinality across multiple HyperLogLogs:

```redis
PFCOUNT visitors:2026-11-24 visitors:2026-11-23
```

Redis estimates the cardinality of the union of the supplied HyperLogLogs.

This is useful for calculating unique visitors across multiple days.

The estimate is not guaranteed to equal the actual number of unique elements.

# 🗁 PFMERGE

`PFMERGE` merges multiple HyperLogLogs into a destination HyperLogLog.

Syntax:

```redis
PFMERGE destination source [source ...]
```

Example:

```redis
PFADD visitors:monday visitor:101 visitor:102 visitor:103
PFADD visitors:tuesday visitor:102 visitor:103 visitor:104
PFADD visitors:wednesday visitor:104 visitor:105 visitor:106
```

Merge the daily HyperLogLogs:

```redis
PFMERGE visitors:weekly visitors:monday visitors:tuesday visitors:wednesday
```

Count unique visitors across the week:

```redis
PFCOUNT visitors:weekly
```

Possible result:

```text
6
```

The visitor IDs appearing in multiple daily datasets are counted once in the combined estimate.

Important characteristics:

* The destination key is overwritten.
* The source HyperLogLogs remain unchanged.
* The merged result is another HyperLogLog.
* `PFMERGE` is useful for combining independently maintained cardinality summaries.

# 🗁 HyperLogLog Command Summary

| Command | Purpose |
| --- | --- |
| `PFADD` | Add elements to a HyperLogLog |
| `PFCOUNT` | Estimate unique cardinality |
| `PFMERGE` | Merge multiple HyperLogLogs |

These three commands provide the main interface for working with Redis HyperLogLogs.

# 🗁 Practical Example: Website Unique Visitors

Imagine a website that needs to estimate its daily unique visitors.

Create a HyperLogLog for the current day:

```redis
PFADD analytics:visitors:2026-11-24 user:1001
PFADD analytics:visitors:2026-11-24 user:1002
PFADD analytics:visitors:2026-11-24 user:1003
PFADD analytics:visitors:2026-11-24 user:1001
PFADD analytics:visitors:2026-11-24 user:1004
```

Estimate daily unique visitors:

```redis
PFCOUNT analytics:visitors:2026-11-24
```

Possible result:

```text
4
```

Add an expiration policy:

```redis
EXPIRE analytics:visitors:2026-11-24 2592000
```

This retains the daily summary for up to 30 days.

The application can now maintain compact daily visitor statistics without storing every visitor ID in Redis.

# 🗁 Practical Example: Weekly Unique Visitors

Suppose each day has its own HyperLogLog.

```redis
PFADD visitors:mon user:101 user:102 user:103
PFADD visitors:tue user:102 user:103 user:104
PFADD visitors:wed user:104 user:105 user:106
```

Estimate unique visitors across all three days:

```redis
PFCOUNT visitors:mon visitors:tue visitors:wed
```

Alternatively, merge them into a weekly summary:

```redis
PFMERGE visitors:weekly visitors:mon visitors:tue visitors:wed
```

Then:

```redis
PFCOUNT visitors:weekly
```

This provides an estimated weekly distinct visitor count.

It is important to distinguish the following metrics:

* **Daily unique visitors:** Distinct visitors within one day.
* **Weekly unique visitors:** Distinct visitors across the entire week.
* **Total visits:** Number of requests or visits, including repeated visitors.

Adding daily unique visitor counts does not produce the weekly unique visitor count because the same visitor may appear on multiple days.

# 🗁 HyperLogLog vs Set

Both Redis Sets and HyperLogLogs can help with distinct counting, but their storage and accuracy characteristics are different.

| Feature | Set | HyperLogLog |
| --- | --- | --- |
| Cardinality | Exact | Approximate |
| Stores original members | Yes | No |
| Memory usage | Grows with members | Bounded for Redis HLL |
| Membership checks | Supported | Not supported |
| Retrieve members | Supported | Not supported |
| Union | Exact | Approximate cardinality |
| Typical use | Exact membership and deduplication | Large-scale distinct counting |

Use a Set when you need exact membership information or must retrieve the individual elements.

Use HyperLogLog when the primary requirement is estimating the number of distinct elements with minimal memory usage.

# 🗁 HyperLogLog vs Bitmap

| Feature | Bitmap | HyperLogLog |
| --- | --- | --- |
| Representation | Individual bits | Probabilistic registers |
| Counting | Exact set-bit count | Approximate cardinality |
| Input mapping | Requires bit offsets | Accepts arbitrary string elements |
| Memory | Depends on highest offset | Bounded per Redis key |
| Membership checks | Supported through bit offsets | Not supported |
| Typical use | Boolean states | Unique visitor estimation |

A Bitmap is suitable when entities can be mapped to compact offsets.

A HyperLogLog is suitable when elements have arbitrary identifiers and only their distinct count matters.

# 🗁 Node.js Integration with Redis

The following example uses the official Node.js Redis client, `redis`.

Install the package:

```bash
npm install redis
```

Create a Redis connection:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

Add visitor IDs:

```javascript
const visitors = [
  "user:1001",
  "user:1002",
  "user:1003",
  "user:1001",
  "user:1004",
];

await redis.pfAdd(
  "analytics:visitors:2026-11-24",
  visitors
);
```

Estimate unique visitors:

```javascript
const uniqueVisitors = await redis.pfCount(
  "analytics:visitors:2026-11-24"
);

console.log("Estimated unique visitors:", uniqueVisitors);
```

Merge daily summaries:

```javascript
await redis.pfMerge(
  "analytics:visitors:weekly",
  [
    "analytics:visitors:2026-11-24",
    "analytics:visitors:2026-11-25",
    "analytics:visitors:2026-11-26",
  ]
);
```

Estimate weekly unique visitors:

```javascript
const weeklyVisitors = await redis.pfCount(
  "analytics:visitors:weekly"
);

console.log("Estimated weekly visitors:", weeklyVisitors);
```

Close the connection:

```javascript
await redis.close();
```

# 🗁 Designing a Unique Visitor Analytics Service

A practical backend architecture can maintain one HyperLogLog per day.

Example key structure:

```text
analytics:visitors:2026-11-22
analytics:visitors:2026-11-23
analytics:visitors:2026-11-24
analytics:visitors:2026-11-25
```

When a visitor arrives:

* Identify the visitor using an application-level identifier.
* Determine the appropriate reporting date and timezone.
* Add the identifier to that day's HyperLogLog.
* Set an expiration policy for the daily key.
* Query `PFCOUNT` when a report is requested.

Example:

```javascript
async function recordVisitor(visitorId, date) {
  const key = `analytics:visitors:${date}`;

  await redis.pfAdd(key, visitorId);

  await redis.expire(key, 60 * 60 * 24 * 30);
}
```

Retrieve daily visitor estimates:

```javascript
async function getDailyVisitors(date) {
  const key = `analytics:visitors:${date}`;

  return redis.pfCount(key);
}
```

Retrieve unique visitors across several days:

```javascript
async function getUniqueVisitors(keys) {
  return redis.pfCount(keys);
}
```

This approach works well for dashboards and aggregate analytics where approximate cardinality is acceptable.

For production systems, consider how visitor identity is generated, how reporting timezones are handled, and whether the retention policy matches the reporting requirements.

# 🗁 Accuracy and Memory Considerations

HyperLogLog trades exactness for memory efficiency.

Redis documents a standard error rate of approximately 0.81% for its implementation.

This is a statistical error characteristic, not a guarantee that every individual estimate will fall within exactly that percentage.

For example, if the actual number of unique visitors is 1,000,000, an estimate may be close to that value without necessarily being identical.

Memory usage is approximately 12 KB per fully populated HyperLogLog, with smaller representations possible for low-cardinality data.

Consider these factors:

* Do not use HyperLogLog when exact counts are mandatory.
* Do not use it when individual members must be retrieved.
* Use a stable visitor identifier when tracking distinct visitors.
* Keep reporting periods separate when daily and monthly metrics are needed.
* Use `PFMERGE` for combined summaries.
* Apply expiration to temporary analytics keys.
* Avoid assuming that summing separate HyperLogLog estimates produces a distinct union count.

# 🗁 Common Mistakes

**Expecting exact results**

HyperLogLog estimates cardinality. It does not guarantee the exact number of distinct elements.

**Using PFCOUNT as a membership check**

HyperLogLog cannot tell you whether a particular visitor was previously added.

**Assuming PFADD returns the number of new elements**

`PFADD` returns whether the internal representation changed, not how many new unique elements were added.

**Adding daily counts to calculate monthly unique visitors**

The same visitor may appear on multiple days. Use `PFCOUNT` across the daily HyperLogLogs or merge them with `PFMERGE`.

**Using HyperLogLog for financial or billing calculations**

If exact distinct counts are required for billing, compliance, or accounting, use an exact data structure or an appropriate database query.

**Assuming PFMERGE preserves the destination's previous contents**

`PFMERGE` overwrites the destination with the merged result.

**Expecting original elements to be recoverable**

HyperLogLog stores statistical information, not a recoverable collection of visitor IDs.

# 🗁 Hands-on Exercises

**Basic operations**

* Create a HyperLogLog named `visitors:today`.
* Add ten different visitor IDs.
* Add three visitor IDs again.
* Estimate the unique visitor count.
* Observe the return values from `PFADD`.
* Add more visitors and estimate the count again.

**Merging**

* Create three daily HyperLogLogs.
* Add overlapping visitor IDs.
* Count each day's estimated cardinality.
* Count the combined cardinality using multiple keys with `PFCOUNT`.
* Merge the daily summaries using `PFMERGE`.
* Compare the merged result with the separate daily estimates.

**Application development**

Build a unique visitor analytics service using Node.js and Redis.

Requirements:

* Record daily visitor identifiers.
* Estimate daily unique visitors.
* Estimate weekly unique visitors.
* Estimate monthly unique visitors.
* Maintain separate reporting periods.
* Apply expiration policies.
* Expose an API endpoint for retrieving visitor statistics.

**Architecture exercise**

Design an analytics system for a website receiving millions of daily requests.

Decide:

* How visitor identifiers will be generated.
* How daily HyperLogLog keys will be named.
* How weekly and monthly estimates will be calculated.
* How long daily summaries should be retained.
* When to use `PFCOUNT` and when to use `PFMERGE`.
* Which analytics require exact counting instead.

# 🗁 Knowledge Check

* What is cardinality?
* What problem does HyperLogLog solve?
* Why is HyperLogLog considered probabilistic?
* What does `PFADD` do?
* What does `PFCOUNT` return?
* What is the purpose of `PFMERGE`?
* What is the approximate standard error of Redis HyperLogLog?
* Why is HyperLogLog memory-efficient?
* Can HyperLogLog retrieve individual visitor IDs?
* Why should you not add daily unique visitor counts to calculate monthly unique visitors?
* When should you choose a Set instead of HyperLogLog?

# 🗁 Key Takeaways

* Redis HyperLogLog estimates the number of distinct elements in a dataset.
* It is designed for memory-efficient cardinality estimation.
* Redis provides `PFADD`, `PFCOUNT`, and `PFMERGE`.
* Its standard relative error is approximately 0.81%.
* Its maximum representation size is approximately 12 KB per key.
* It does not store or expose the original elements.
* It cannot perform membership checks.
* Multiple HyperLogLogs can be combined to estimate union cardinality.
* It is particularly useful for unique visitors, distinct events, and large-scale analytics.
* Use Sets or database queries when exact membership or exact distinct counts are required.

# 🗁 Further Reading

* [Redis HyperLogLogs](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/)
* [Redis PFADD](https://redis.io/docs/latest/commands/pfadd/)
* [Redis PFCOUNT](https://redis.io/docs/latest/commands/pfcount/)
* [Redis PFMERGE](https://redis.io/docs/latest/commands/pfmerge/)
* [HyperLogLog: The analysis of a near-optimal cardinality estimation algorithm](https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf)
