# Amazon ElastiCache

Amazon ElastiCache is a fully managed in-memory caching service provided by AWS. It improves application performance by storing frequently accessed data in memory, reducing database queries, and lowering response times.

ElastiCache supports two major open-source in-memory engines:

* **Redis OSS:** An advanced in-memory data store supporting data structures, persistence options, replication, transactions, and more.
* **Memcached:** A distributed in-memory caching system designed for simple key-value caching with a multithreaded architecture.

ElastiCache is commonly used alongside relational databases, NoSQL databases, and application servers to reduce database load and improve application responsiveness.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Amazon ElastiCache is and why it is used.
* The difference between Redis OSS and Memcached.
* How ElastiCache clusters and nodes work.
* How to configure and connect to an ElastiCache deployment.
* How caching strategies improve application performance.
* How to secure, monitor, and troubleshoot ElastiCache.
* How to integrate ElastiCache with an application.

# 🗁 Caching Fundamentals

### 🖆 What Is Caching?

Caching is the process of temporarily storing frequently accessed data in a faster storage layer so that future requests can retrieve it without repeating expensive operations.

For example, an application may retrieve a user's profile from a database. Instead of querying the database every time, it can store the result in a cache.

```mermaid
flowchart TD
    A[Application Request] --> B{Cache Lookup}
    B -->|Cache Hit| C[Return Cached Data]
    B -->|Cache Miss| D[Query Database]
    D --> E[Store Result in Cache]
    E --> F[Return Data]
```

### 🖆 Why Use Caching?

Caching provides several benefits:

* **Lower latency:** Memory access is significantly faster than disk-based database access.
* **Reduced database load:** Frequently requested data can be served without querying the database.
* **Improved scalability:** Applications can handle more requests with fewer database operations.
* **Better user experience:** Faster responses improve application responsiveness.
* **Cost optimization:** Reduced database workloads can lower infrastructure costs.

### 🖆 Cache Hit and Cache Miss

A cache lookup has two possible outcomes.

**Cache Hit**

A cache hit occurs when the requested data already exists in the cache.

```text
Application → Cache → Cached Data
```

The application returns the cached result without querying the primary database.

**Cache Miss**

A cache miss occurs when the requested data is not available in the cache.

```text
Application → Cache → Database → Cache
```

The application retrieves the data from the database and may store it in the cache for subsequent requests.

### 🖆 Cache Hit Ratio

The cache hit ratio measures how frequently requested data is found in the cache.

\[
\text{Hit Ratio} =
\frac{\text{Cache Hits}}
{\text{Cache Hits}+\text{Cache Misses}}
\times 100
\]

For example:

* Cache hits: 900
* Cache misses: 100
* Total requests: 1,000

The cache hit ratio is 90%.

A higher hit ratio generally indicates effective caching, although the appropriate target depends on the application's access patterns.

### 🖆 Cache Eviction

A cache has limited memory. When it becomes full, it may need to remove existing entries to make room for new data.

Common eviction strategies include:

* **LRU:** Least Recently Used; removes data that has not been accessed recently.
* **LFU:** Least Frequently Used; removes data accessed less frequently.
* **FIFO:** First In, First Out; removes the oldest inserted entries.
* **TTL-based expiration:** Removes entries after a configured lifetime.

The available eviction policies depend on the selected cache engine and its configuration.

# 🗁 Amazon ElastiCache Architecture

### 🖆 Core Components

Amazon ElastiCache deployments use several infrastructure components.

| Component | Description |
|---|---|
| Cache engine | Redis OSS or Memcached |
| Cache node | Compute and memory resources running the cache engine |
| Cluster | A logical collection of cache resources |
| Subnet group | Defines the subnets available to an ElastiCache deployment |
| Parameter group | Controls engine-specific configuration parameters |
| Security group | Controls network access to cache resources |
| Replication group | Manages Redis OSS replication and related configuration |

### 🖆 Cache Nodes

A cache node is an individual compute instance running a caching engine.

Each node provides memory and processing capacity for cache operations.

Node characteristics include:

* Memory capacity.
* CPU resources.
* Network performance.
* Supported engine versions.
* Node-specific pricing.

Applications connect to cache endpoints rather than managing the underlying cache nodes directly.

### 🖆 Redis OSS Architecture

Redis OSS supports replication and partitioning through different deployment configurations.

A typical replication group can contain:

* A primary node that accepts writes.
* One or more replica nodes that receive replicated data.
* Optional cluster-mode sharding across multiple node groups.

```mermaid
flowchart TD
    A[Application] --> B[Redis Primary]
    B --> C[Replica 1]
    B --> D[Replica 2]
    C --> E[Read Operations]
    D --> E
```

The primary handles writes, while replicas can serve supported read operations.

Replication is generally asynchronous, so replicas may temporarily lag behind the primary.

### 🖆 Memcached Architecture

Memcached uses a distributed architecture in which data is spread across multiple independent cache nodes.

```mermaid
flowchart TD
    A[Application] --> B[Cache Client]
    B --> C[Node 1]
    B --> D[Node 2]
    B --> E[Node 3]
```

The application or its caching client determines which node stores a particular key.

Memcached does not provide Redis-style built-in replication or persistence. If a node becomes unavailable, cached data stored on that node may be lost and must be repopulated.

### 🖆 Redis OSS vs Memcached

| Feature | Redis OSS | Memcached |
|---|---|---|
| Data model | Multiple data structures | Simple key-value |
| Replication | Supported | Not built in |
| Persistence | Supported by engine, subject to configuration | Not supported |
| Clustering | Supported | Client-side distribution |
| Transactions | Supported by engine | Not supported |
| Pub/Sub | Supported | Not supported |
| Multithreading | Primarily command execution on a main thread, with additional I/O threading in supported versions | Multithreaded |
| Use cases | Caching, counters, sessions, queues, data structures | Simple object and query caching |

Choose Redis OSS when you need richer data structures, replication, or advanced cache operations.

Choose Memcached when you need a straightforward distributed memory cache with simple key-value operations.

# 🗁 ElastiCache Deployment Modes

### 🖆 Redis OSS Cluster Mode Disabled

In cluster mode disabled, a Redis OSS replication group has one primary shard.

It can contain:

* One primary node.
* Zero or more replica nodes.

The primary handles writes, while replicas can handle read traffic when the application uses suitable endpoints and read-routing behavior.

This configuration is appropriate when the workload fits within the memory and scaling limits of a single shard.

### 🖆 Redis OSS Cluster Mode Enabled

Cluster mode enabled distributes data across multiple shards.

Each shard has a primary node and may have replica nodes.

```mermaid
flowchart TD
    A[Application] --> B[Redis Cluster Endpoint]
    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]
    C --> F[Primary and Replicas]
    D --> G[Primary and Replicas]
    E --> H[Primary and Replicas]
```

Benefits include:

* Horizontal data partitioning.
* Increased aggregate memory capacity.
* Increased throughput across shards.
* Better scalability for large workloads.

Applications must use a Redis cluster-aware client when connecting to a cluster-mode-enabled deployment.

### 🖆 Memcached Cluster

A Memcached cluster consists of multiple independent cache nodes.

The client distributes keys across nodes, commonly through consistent hashing or another key-distribution strategy.

Adding or removing nodes can change key placement, potentially causing cache misses while the cache is repopulated.

### 🖆 Choosing a Deployment Mode

Consider the following factors:

* Required memory capacity.
* Expected read and write throughput.
* Application compatibility with cluster-aware clients.
* High availability requirements.
* Replication requirements.
* Operational complexity.
* Scaling requirements.

# 🗁 Creating an ElastiCache Deployment

### 🖆 Prerequisites

Before creating an ElastiCache deployment, prepare:

* An AWS account.
* A VPC.
* Private subnets in suitable Availability Zones.
* A security group.
* An application environment with network access to the cache.
* An appropriate cache engine and node type.

For production deployments, place cache resources in private subnets and avoid exposing them directly to the public internet.

### 🖆 Creating a Redis OSS Cache

To create a Redis OSS cache:

1. Open the AWS Management Console.
2. Navigate to Amazon ElastiCache.
3. Select Redis OSS-compatible cache creation.
4. Choose the deployment configuration.
5. Select the engine version.
6. Configure the cache name.
7. Select the node type and capacity.
8. Configure the number of replicas or shards as required.
9. Select the VPC and subnet group.
10. Configure security groups.
11. Configure encryption and authentication.
12. Review the settings and create the deployment.

The exact console options depend on the selected deployment type and currently supported engine features.

### 🖆 Creating a Memcached Cache

To create a Memcached cache:

1. Open Amazon ElastiCache.
2. Start the cache creation workflow.
3. Select Memcached.
4. Choose the engine version.
5. Configure the cache name.
6. Select the node type.
7. Specify the number of nodes.
8. Configure the subnet group.
9. Attach an appropriate security group.
10. Review and create the cache.

### 🖆 Choosing a Node Type

Node types determine the memory, CPU, and network resources available to the cache.

Consider:

* Expected working-set size.
* Peak memory usage.
* Request throughput.
* Network bandwidth.
* Growth expectations.
* Cost constraints.

Monitor actual utilization before increasing or decreasing node capacity.

# 🗁 ElastiCache Networking

### 🖆 VPC and Subnet Groups

ElastiCache resources are deployed inside a VPC.

A subnet group identifies the subnets where ElastiCache can place its nodes.

For production environments:

* Use private subnets.
* Distribute resources across Availability Zones when appropriate.
* Keep application and cache networking within controlled network boundaries.
* Avoid unnecessary cross-Region traffic.

### 🖆 Security Groups

Security groups control inbound and outbound network traffic to cache resources.

Common default ports are:

| Engine | Default Port |
|---|---:|
| Redis OSS | 6379 |
| Memcached | 11211 |

A typical security group rule allows inbound traffic from the application server's security group.

Example:

```text
Type: Custom TCP
Port: 6379
Source: Application Security Group
```

Avoid allowing unrestricted access from `0.0.0.0/0`.

### 🖆 Cache Endpoints

ElastiCache provides endpoints that applications use to connect to cache resources.

Common endpoint types include:

* **Primary endpoint:** Used for write operations in supported Redis OSS replication configurations.
* **Reader endpoint:** Distributes read connections across available replicas.
* **Node endpoint:** Connects to a specific cache node.
* **Configuration endpoint:** Used by cluster-aware clients to discover cluster topology in supported Redis OSS cluster configurations.
* **Memcached configuration endpoint:** Helps compatible clients discover the current Memcached node configuration.

Endpoint availability depends on the engine and deployment mode.

### 🖆 Connecting Across VPCs

Applications may need to connect to an ElastiCache deployment from another VPC.

Possible networking approaches include:

* VPC peering.
* AWS Transit Gateway.
* Other supported private network connectivity arrangements.

Configure routes, security groups, and DNS resolution correctly.

# 🗁 Redis OSS Data Structures

### 🖆 Strings

Strings store text or binary data.

They are useful for:

* Caching API responses.
* Storing session values.
* Maintaining counters.
* Storing serialized objects.

Example:

```redis
SET user:1001 "Muhammad"
GET user:1001
```

Set an expiration:

```redis
SET user:1001 "Muhammad" EX 3600
```

The key expires after 3,600 seconds.

### 🖆 Hashes

Hashes store collections of field-value pairs under a single key.

They are useful for representing structured objects.

```redis
HSET user:1001 name "Muhammad" email "user@example.com"
HGET user:1001 name
HGETALL user:1001
```

### 🖆 Lists

Lists store ordered collections of strings.

They are useful for simple queues and ordered collections.

```redis
LPUSH tasks "task-1"
LPUSH tasks "task-2"
RPOP tasks
LRANGE tasks 0 -1
```

### 🖆 Sets

Sets store unique, unordered values.

They are useful for:

* Unique visitor tracking.
* Tags.
* Membership checks.
* Relationship collections.

```redis
SADD users:active "user-1" "user-2" "user-3"
SISMEMBER users:active "user-1"
SMEMBERS users:active
```

### 🖆 Sorted Sets

Sorted sets store unique members associated with numeric scores.

They are useful for:

* Leaderboards.
* Ranking systems.
* Priority-based collections.
* Time-based ordering.

```redis
ZADD leaderboard 100 "user-1"
ZADD leaderboard 250 "user-2"
ZADD leaderboard 180 "user-3"

ZREVRANGE leaderboard 0 -1 WITHSCORES
```

### 🖆 Other Redis Capabilities

Redis OSS also supports additional capabilities depending on the engine version and AWS service configuration.

Examples include:

* HyperLogLog for approximate cardinality estimation.
* Bitmaps for compact binary-state tracking.
* Geospatial indexes for location-based operations.
* Pub/Sub for message broadcasting.
* Transactions for grouped command execution.
* Lua scripting for server-side command execution.

Select data structures based on the application's access patterns rather than treating Redis as a general-purpose relational database.

# 🗁 Caching Strategies

### 🖆 Cache-Aside Pattern

Cache-aside is one of the most common application caching patterns.

The application checks the cache first. If the data is missing, it queries the database and stores the result in the cache.

```mermaid
sequenceDiagram
    participant App as Application
    participant Cache
    participant DB as Database

    App->>Cache: Get data
    alt Cache hit
        Cache-->>App: Return cached data
    else Cache miss
        Cache-->>App: Not found
        App->>DB: Query data
        DB-->>App: Return data
        App->>Cache: Store data with TTL
        App-->>App: Return data
    end
```

Example pseudocode:

```javascript
async function getUser(userId) {
  const cacheKey = `user:${userId}`;

  const cachedUser = await redis.get(cacheKey);

  if (cachedUser !== null) {
    return JSON.parse(cachedUser);
  }

  const user = await database.users.findById(userId);

  if (user) {
    await redis.set(
      cacheKey,
      JSON.stringify(user),
      { EX: 3600 }
    );
  }

  return user;
}
```

Advantages:

* The application controls cache population.
* Uncached data can be retrieved from the primary database.
* Frequently accessed data can be served quickly.

Disadvantages:

* Cache misses require database access.
* Application code must manage cache consistency.
* Multiple simultaneous misses can create a database load spike.

### 🖆 Write-Through Caching

In write-through caching, the application updates the primary database and cache as part of the same logical write workflow.

```mermaid
flowchart TD
    A[Application Write] --> B[Update Database]
    B --> C[Update Cache]
    C --> D[Return Success]
```

The application should define how it handles failures between the two updates. A database transaction does not automatically include an external cache operation.

Advantages:

* Cached data is updated during successful write workflows.
* Frequently accessed records are less likely to become stale.

Disadvantages:

* Writes require additional operations.
* Cache and database consistency still require careful failure handling.

### 🖆 Write-Behind Caching

Write-behind caching updates the cache first and persists changes to the database asynchronously.

```mermaid
flowchart TD
    A[Application Write] --> B[Update Cache]
    B --> C[Queue or Background Worker]
    C --> D[Persist to Database]
```

Advantages:

* Can reduce write latency.
* Can combine or batch database writes.

Disadvantages:

* Requires reliable background processing.
* Data may be lost if changes are not durably recorded.
* Recovery and ordering become more complex.

Use this pattern only when its durability and consistency trade-offs are acceptable.

### 🖆 Read-Through Caching

In read-through caching, the cache layer is responsible for loading missing data from the underlying data source.

The application requests data through the caching abstraction, which retrieves and stores missing values.

The cache-loading mechanism may be implemented by application code or an additional caching layer; it is not automatically provided for every ElastiCache deployment.

### 🖆 Time-to-Live (TTL)

TTL determines how long cached data remains available before expiration.

Example:

```redis
SET product:1001 '{"name":"Keyboard","price":50}' EX 1800
```

The value expires after 30 minutes.

TTL helps prevent stale entries from remaining indefinitely.

Choose expiration periods based on:

* Data update frequency.
* Acceptable staleness.
* Database load.
* Cache memory capacity.
* Business requirements.

### 🖆 Cache Invalidation

Cache invalidation removes or updates cached values when their underlying source data changes.

Example:

```redis
DEL user:1001
```

The next request can retrieve the latest value from the database and repopulate the cache.

For applications with related cache keys, maintain a clear invalidation strategy to avoid stale data.

# 🗁 ElastiCache Integration with Applications

### 🖆 Application Integration Overview

A typical application architecture uses ElastiCache between the application and its primary database.

```mermaid
flowchart TD
    A[Client] --> B[Application]
    B --> C[Amazon ElastiCache]
    C -->|Cache Miss| D[Primary Database]
    D --> C
    C --> B
    B --> A
```

The application remains responsible for deciding which data to cache, how to expire it, and how to handle cache failures.

### 🖆 Connecting from Node.js

Install a Redis client:

```bash
npm install redis
```

Create a connection:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL
});

redis.on("error", (error) => {
  console.error("Redis connection error:", error);
});

await redis.connect();
```

Example environment variable:

```env
REDIS_URL=redis://your-cache-endpoint:6379
```

For an encrypted connection, use the appropriate `rediss://` URL and TLS configuration.

### 🖆 Storing and Retrieving Data

```javascript
await redis.set(
  "user:1001",
  JSON.stringify({
    id: 1001,
    name: "Muhammad"
  }),
  {
    EX: 3600
  }
);

const user = await redis.get("user:1001");

console.log(JSON.parse(user));
```

### 🖆 Handling Cache Misses

```javascript
async function getProduct(productId) {
  const key = `product:${productId}`;

  const cached = await redis.get(key);

  if (cached) {
    return JSON.parse(cached);
  }

  const product = await database.products.findById(productId);

  if (product) {
    await redis.set(key, JSON.stringify(product), {
      EX: 1800
    });
  }

  return product;
}
```

This implementation uses a cache-aside strategy.

### 🖆 Cache Failure Handling

A cache is generally an optimization rather than the authoritative source of application data.

Applications should define behavior for:

* Cache connection failures.
* Cache timeouts.
* Cache misses.
* Expired values.
* Serialization errors.
* Authentication failures.

For non-critical cached data, an application may fall back to the primary database when the cache is unavailable.

However, uncontrolled fallback can overload the database during a cache outage. Use timeouts, circuit breakers, concurrency limits, and appropriate fallback policies.

# 🗁 Security and Access Control

### 🖆 Network Security

Use security groups to restrict access to approved application resources.

Recommended practices:

* Deploy cache nodes in private subnets.
* Permit only required application security groups.
* Restrict access to administrative clients.
* Avoid public exposure.
* Review network access periodically.

### 🖆 Encryption at Rest

ElastiCache supports encryption at rest for supported configurations.

Depending on the deployment and service options, encryption can use AWS-managed or customer-managed AWS KMS keys.

Encryption at rest protects stored cache data and supported persistence-related data.

### 🖆 Encryption in Transit

Encryption in transit protects data exchanged between applications and cache nodes.

Use TLS-enabled connections when supported and required by the selected engine and configuration.

Ensure application clients are configured to validate certificates and use the appropriate TLS settings.

### 🖆 Authentication and Authorization

For Redis OSS-compatible deployments, authentication and access control can be configured through supported mechanisms such as:

* AUTH tokens where supported.
* Redis ACL users and user groups.
* IAM authentication for supported ElastiCache configurations.

Use the least-privilege principle.

Avoid embedding credentials directly in source code. Store secrets in an appropriate secrets-management service and rotate them according to operational requirements.

### 🖆 Security Best Practices

* Use private network access.
* Enable encryption at rest and in transit where supported.
* Apply least-privilege access policies.
* Rotate credentials.
* Restrict administrative access.
* Monitor connection and authentication failures.
* Keep client libraries updated.
* Avoid storing sensitive information in cache longer than necessary.

# 🗁 High Availability and Scalability

### 🖆 Replication

Redis OSS replication maintains copies of primary-node data on replica nodes.

Replicas can improve read scalability and support recovery workflows.

Replication is generally asynchronous, so a replica may temporarily contain older data than the primary.

### 🖆 Multi-AZ Deployment

Multi-AZ configurations distribute suitable Redis OSS replication-group resources across multiple Availability Zones.

This helps reduce the impact of an Availability Zone failure.

When configured for automatic failover, ElastiCache can promote an available replica to primary when the existing primary becomes unavailable.

### 🖆 Automatic Failover

Automatic failover reduces the need for manual intervention during certain node failures.

Applications should still handle:

* Temporary connection failures.
* DNS changes.
* Connection re-establishment.
* Retry behavior.
* Brief periods of reduced availability.

Use connection pooling and clients that correctly handle endpoint changes.

### 🖆 Scaling Redis OSS

Scaling options depend on the deployment mode.

Common approaches include:

* **Vertical scaling:** Changing the node type to increase or decrease available resources.
* **Horizontal scaling:** Adding shards in supported cluster-mode-enabled configurations.
* **Replica scaling:** Adding or removing replicas to adjust read capacity and redundancy.

Plan scaling operations carefully because some changes may require node replacement or temporary topology changes.

### 🖆 Scaling Memcached

Memcached capacity can be adjusted by changing node types or adding and removing nodes.

Because data distribution is generally handled by clients, changing the number of nodes may cause keys to map to different nodes.

Applications should tolerate cache misses during these changes.

# 🗁 Monitoring and Performance

### 🖆 Amazon CloudWatch Metrics

Amazon ElastiCache publishes monitoring metrics to CloudWatch.

Useful metrics include:

| Metric | Purpose |
|---|---|
| CPUUtilization | Measures CPU usage |
| FreeableMemory | Measures available memory |
| DatabaseMemoryUsagePercentage | Indicates Redis memory utilization |
| CacheHits | Counts successful cache lookups |
| CacheMisses | Counts unsuccessful cache lookups |
| CurrConnections | Tracks current connections |
| NewConnections | Tracks newly established connections |
| NetworkBytesIn | Measures inbound network traffic |
| NetworkBytesOut | Measures outbound network traffic |
| Evictions | Tracks keys removed because of memory pressure |
| ReplicationLag | Indicates replication delay where applicable |

Metric availability and dimensions vary by engine and deployment configuration.

### 🖆 Cache Hit Ratio Monitoring

A useful performance indicator is the cache hit ratio.

Monitor cache hits and misses together to determine whether the cache is serving application requests effectively.

A low hit ratio may indicate:

* Poor cache-key design.
* Very short TTL values.
* Insufficient memory.
* Unpredictable access patterns.
* Frequent cache invalidation.
* A working set larger than available cache capacity.

### 🖆 Memory Monitoring

Monitor memory utilization and eviction behavior.

High memory usage may result from:

* Too many cached entries.
* Large values.
* Long TTL periods.
* Inefficient data structures.
* Memory fragmentation.
* Unexpected growth in application data.

Possible solutions include:

* Increasing node memory.
* Adding shards where supported.
* Reducing cached object sizes.
* Reviewing TTL settings.
* Selecting a suitable eviction policy.
* Removing unnecessary cached data.

### 🖆 Connection Monitoring

Monitor connection counts and connection failures.

A large number of new connections may indicate that the application is repeatedly opening connections instead of reusing them.

Use connection pooling or persistent connections where appropriate.

### 🖆 Performance Optimization

Recommended practices:

* Use efficient cache keys.
* Avoid unnecessarily large cached values.
* Set appropriate TTL values.
* Reuse connections.
* Avoid expensive commands on large collections.
* Use pipelining when suitable.
* Avoid blocking operations in latency-sensitive paths.
* Monitor network and CPU utilization.
* Select the correct node type.
* Test under realistic workloads.

# 🗁 Backup and Data Recovery

### 🖆 Redis OSS Backups

Supported Redis OSS ElastiCache configurations provide backup capabilities.

Backups can be used to restore cache data or create a new cache deployment.

Depending on the configuration, backups can be scheduled or created manually.

### 🖆 Backup Considerations

Consider:

* Backup frequency.
* Retention requirements.
* Recovery time objectives.
* Recovery point objectives.
* Storage costs.
* Restoration procedures.

Not every cache workload requires persistent backups. For disposable cache data, repopulating the cache from the primary database may be sufficient.

### 🖆 Restoring from a Backup

A typical recovery process is:

1. Open the ElastiCache console.
2. Navigate to the available backups.
3. Select the required backup.
4. Start the restore or replication-group creation workflow.
5. Configure the new deployment.
6. Review networking and security settings.
7. Complete the operation.
8. Update application configuration to use the appropriate endpoint.

A restored deployment should be tested before directing production traffic to it.

# 🗁 Pricing and Cost Optimization

### 🖆 ElastiCache Pricing Factors

ElastiCache costs depend on the selected engine, node type, deployment configuration, and AWS Region.

Common cost factors include:

* Cache node usage.
* Node size and count.
* Reserved node pricing where available.
* Backup storage.
* Data transfer.
* Additional supported features.

Always check current AWS pricing for the selected Region and deployment configuration.

### 🖆 Cost Optimization Strategies

* Select node types based on actual workload requirements.
* Avoid unnecessary replicas.
* Monitor utilization.
* Use suitable TTL values.
* Remove unused cache resources.
* Evaluate reserved capacity for predictable workloads.
* Avoid unnecessary cross-Availability Zone or cross-Region traffic.
* Review backup retention.
* Scale according to measured demand.

# 🗁 Troubleshooting ElastiCache

### 🖆 Connection Refused

**Possible causes:**

* Incorrect endpoint.
* Incorrect port.
* Security group restrictions.
* Network routing problems.
* Cache node unavailable.
* Incorrect TLS configuration.

**Troubleshooting:**

1. Verify the cache endpoint.
2. Verify the port.
3. Check security group inbound rules.
4. Confirm the application and cache can communicate through the VPC.
5. Test DNS resolution.
6. Check whether TLS is required.
7. Review the cache deployment status.

### 🖆 Authentication Failure

**Possible causes:**

* Incorrect credentials.
* Incorrect Redis ACL username.
* Invalid authentication token.
* Unsupported authentication configuration.
* Expired or rotated credentials.

**Troubleshooting:**

1. Verify the configured authentication mechanism.
2. Check the username and password.
3. Confirm that the application uses the correct secret.
4. Review ACL permissions.
5. Check whether credentials were recently rotated.

### 🖆 High Cache Miss Ratio

**Possible causes:**

* Cache entries expire too quickly.
* Cache keys are inconsistent.
* The cache is frequently invalidated.
* The application has low data reuse.
* Cache memory is insufficient.

**Troubleshooting:**

1. Review cache-key generation.
2. Analyze access patterns.
3. Review TTL values.
4. Monitor eviction metrics.
5. Increase capacity if justified.
6. Reevaluate the caching strategy.

### 🖆 High Memory Usage

**Possible causes:**

* Large cached values.
* Excessive key count.
* Long expiration periods.
* Inefficient data structures.
* Unexpected application behavior.

**Troubleshooting:**

1. Review memory utilization.
2. Inspect key and value sizes.
3. Check eviction metrics.
4. Review expiration settings.
5. Optimize data structures.
6. Scale the deployment when necessary.

### 🖆 High Latency

**Possible causes:**

* CPU saturation.
* Large or expensive commands.
* Network latency.
* Excessive connection creation.
* Large response payloads.
* Cross-Region access.
* Slow application-side serialization.

**Troubleshooting:**

1. Review CloudWatch metrics.
2. Inspect slow commands using supported engine tools.
3. Check CPU and memory utilization.
4. Reuse connections.
5. Optimize queries and data structures.
6. Keep the application and cache in suitable network locations.

### 🖆 Replication Lag

**Possible causes:**

* Heavy write traffic.
* Network congestion.
* Resource saturation.
* Large replication workloads.

**Troubleshooting:**

1. Monitor replication lag.
2. Review write throughput.
3. Check primary and replica resource utilization.
4. Review network performance.
5. Consider additional capacity or a different topology.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Redis OSS Cache

**Objective:** Create a Redis OSS-compatible ElastiCache deployment.

Tasks:

1. Open the ElastiCache console.
2. Create a cache in a private VPC.
3. Select an appropriate node type.
4. Configure a security group.
5. Enable supported encryption settings.
6. Record the primary endpoint.
7. Verify the deployment status.

**Expected Result:** A running Redis OSS-compatible cache deployment accessible from an authorized application environment.

### 🖆 Exercise: Connect from an EC2 Instance

**Objective:** Connect to ElastiCache from an EC2 instance.

Tasks:

1. Launch an EC2 instance in the same VPC or a connected network.
2. Configure its security group.
3. Allow the EC2 security group to access the cache.
4. Install a compatible Redis client.
5. Connect using the cache endpoint.
6. Test basic commands.

Example:

```bash
redis-cli -h YOUR_CACHE_ENDPOINT -p 6379
```

If in-transit encryption is enabled, use the appropriate TLS option supported by the client.

**Expected Result:** A successful connection from the authorized EC2 instance.

### 🖆 Exercise: Store and Retrieve Data

**Objective:** Practice basic Redis operations.

Tasks:

```redis
SET app:name "Hands-on-Notes"
GET app:name

SET user:1001 "Muhammad" EX 3600
GET user:1001

HSET product:1001 name "Keyboard" price "50"
HGETALL product:1001

DEL app:name
```

**Expected Result:** You can store, retrieve, inspect, expire, and delete cached values.

### 🖆 Exercise: Implement Cache-Aside

**Objective:** Integrate Redis caching with an application.

Tasks:

1. Create a database-backed API endpoint.
2. Check Redis before querying the database.
3. Retrieve data from the database on a cache miss.
4. Store the result in Redis.
5. Configure a TTL.
6. Measure cache hits and misses.
7. Test the endpoint repeatedly.

**Expected Result:** Repeated requests for the same resource can be served from the cache.

### 🖆 Exercise: Monitor Cache Performance

**Objective:** Understand ElastiCache performance metrics.

Tasks:

1. Open CloudWatch.
2. Find the ElastiCache metrics.
3. Monitor CPU utilization.
4. Monitor memory usage.
5. Compare cache hits and misses.
6. Review connection counts.
7. Identify possible performance bottlenecks.

**Expected Result:** You can use monitoring metrics to evaluate cache performance.

# 🗁 Best Practices

### 🖆 Architecture Best Practices

* Design caching around actual application access patterns.
* Keep the primary database as the authoritative data source when using ElastiCache as a cache.
* Choose Redis OSS or Memcached according to workload requirements.
* Use replication and Multi-AZ features when availability requirements justify them.
* Select cluster mode based on memory and throughput requirements.
* Avoid unnecessary cross-Region access.

### 🖆 Application Best Practices

* Use cache-aside for common database-backed application workloads.
* Set appropriate TTL values.
* Use predictable cache-key naming conventions.
* Handle cache misses and connection failures.
* Avoid caching data that changes too frequently unless invalidation is reliable.
* Make cache updates resilient to partial failures.
* Use connection pooling or persistent connections.
* Prevent cache outages from overwhelming the primary database.

### 🖆 Operational Best Practices

* Monitor memory, CPU, latency, and connection counts.
* Configure suitable alarms.
* Test failover and recovery procedures.
* Review backup requirements.
* Keep engine versions and client libraries maintained.
* Document cache topology and endpoint dependencies.
* Test scaling operations before applying them to production.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Amazon ElastiCache?
2. Which two major cache engines does ElastiCache support?
3. What is the difference between Redis OSS and Memcached?
4. What is a cache hit?
5. What is a cache miss?
6. What does TTL mean?
7. What is the cache-aside pattern?
8. What is the purpose of Redis replication?
9. What is the difference between Redis cluster mode enabled and disabled?
10. What is a Memcached node?
11. Why should cache resources generally be placed in private subnets?
12. What is the purpose of a security group?
13. Which default port is commonly used by Redis OSS?
14. Which default port is commonly used by Memcached?
15. What is the purpose of a cache endpoint?
16. Why should applications handle cache failures?
17. What does a low cache hit ratio indicate?
18. Which CloudWatch metrics help identify memory pressure?
19. How can cache invalidation prevent stale data?
20. When should an application use Redis OSS instead of Memcached?

### 🖆 Practical Knowledge Check

Design a caching architecture for an e-commerce application.

The application has:

* Product information.
* User sessions.
* Shopping cart data.
* Frequently accessed categories.
* An Amazon RDS database.

Explain:

* Which data should be cached.
* Which Redis data structures are suitable.
* How cache keys should be organized.
* Which TTL values or expiration policies should be considered.
* How product updates should invalidate cached values.
* How the application should behave when ElastiCache is unavailable.
* Which monitoring metrics should be used.

# 🗁 Summary

Amazon ElastiCache is a managed in-memory caching service that improves application performance by reducing repeated database operations.

Key concepts:

* ElastiCache supports Redis OSS and Memcached.
* Redis OSS provides advanced data structures and replication capabilities.
* Memcached provides simple distributed key-value caching.
* Cache-aside is a common application caching strategy.
* TTL controls how long cached entries remain available.
* Redis replication and Multi-AZ configurations can improve availability.
* Security groups, private subnets, authentication, and encryption protect cache resources.
* CloudWatch provides metrics for monitoring cache performance.
* Proper cache invalidation and failure handling are essential for reliable applications.

ElastiCache is most effective when its data model, deployment topology, and caching strategy are designed around the application's actual access patterns.
