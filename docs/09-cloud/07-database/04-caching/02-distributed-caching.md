# Distributed Caching

Distributed caching is an approach in which cached data is stored in a shared caching system that can be accessed by multiple application instances, services, or servers.

Unlike local in-memory caching, where each application instance maintains its own cache, distributed caching provides a centralized or logically shared cache layer.

It is commonly used in cloud-native applications, microservices, e-commerce platforms, SaaS products, APIs, and high-traffic web applications.

Popular distributed caching technologies include Redis, Memcached, and managed cloud caching services.

# 🗁 What Is Distributed Caching?

Distributed caching stores frequently accessed data across one or more network-accessible cache nodes.

Multiple application instances can retrieve and update cached values through the shared cache.

```mermaid
flowchart TB
    A[Load Balancer] --> B[Application Instance 1]
    A --> C[Application Instance 2]
    A --> D[Application Instance 3]

    B --> E[Distributed Cache]
    C --> E
    D --> E

    E --> F[Primary Database]
```

For example, consider an application running on three application servers.

With local caching, each server maintains a separate copy of cached data. With distributed caching, all three servers can access a shared cache.

# 🗁 Local Cache vs Distributed Cache

| Feature | Local cache | Distributed cache |
|---|---|---|
| Storage location | Application process memory | Separate cache infrastructure |
| Access | In-process | Network request |
| Latency | Usually lower | Includes network latency |
| Sharing | Usually limited to one process | Shared across instances |
| Scalability | Limited by instance memory | Can scale independently |
| Consistency | Copies may differ between instances | Shared state simplifies coordination |
| Failure impact | Usually isolated to one process | Cache failure may affect multiple instances |
| Operations | Relatively simple | Requires infrastructure management |

Local caching is useful for small, instance-specific data.

Distributed caching is useful when multiple application instances need access to shared cached data.

# 🗁 Why Distributed Caching Is Important

**Horizontal scalability**

Application instances can be added or removed without requiring each instance to maintain an independent copy of the entire shared cache.

**Shared application state**

All instances can access common cached information such as sessions, configuration, and frequently requested records.

**Reduced database workload**

Repeated reads can be served from the cache instead of querying the primary database.

**Improved response time**

Frequently accessed data can be retrieved from memory rather than repeatedly performing expensive database operations.

**Independent scaling**

The cache infrastructure can be scaled separately from application compute resources.

**Centralized cache management**

Cache policies, expiration, monitoring, and access controls can be managed through a shared infrastructure layer.

# 🗁 Distributed Cache Architecture

A typical architecture includes application instances, a cache cluster, and a persistent database.

```mermaid
flowchart TB
    U[Users] --> LB[Load Balancer]

    LB --> A1[Application Instance 1]
    LB --> A2[Application Instance 2]
    LB --> A3[Application Instance 3]

    A1 --> C[Distributed Cache Cluster]
    A2 --> C
    A3 --> C

    C --> DB[Primary Database]

    DB --> B[Backup and Recovery]
```

The application communicates with the cache through a network connection.

The cache stores temporary copies of frequently accessed data.

The database remains the persistent data source in architectures where the cache is not designed to provide the required durability.

# 🗁 Distributed Cache Deployment Models

Distributed caching can use several deployment models.

**Single cache node**

A single cache server provides a shared cache endpoint.

```mermaid
flowchart TB
    A[Application Instances] --> B[Single Cache Node]
```

Advantages:

* Simple deployment.
* Straightforward configuration.
* Suitable for development and small workloads.

Limitations:

* Single point of failure.
* Limited capacity.
* Scaling may require downtime or migration.

**Primary and replica**

A primary cache node handles writes while one or more replicas provide copies of cache data and may serve reads.

```mermaid
flowchart TB
    A[Applications] --> P[Primary Cache]
    P --> R1[Replica 1]
    P --> R2[Replica 2]
```

Advantages:

* Improved availability when configured with automatic failover.
* Additional read capacity in supported configurations.
* Redundancy through replication.

Limitations:

* Replication may be asynchronous.
* Replicas may temporarily contain stale data.
* Failover behavior depends on the technology and deployment configuration.

**Sharded cache cluster**

Data is distributed across multiple cache nodes.

```mermaid
flowchart TB
    A[Applications] --> B[Cache Cluster]
    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]
    C --> F[Partitioned Data]
    D --> G[Partitioned Data]
    E --> H[Partitioned Data]
```

Advantages:

* Increased aggregate memory capacity.
* Distribution of workload.
* Horizontal scaling.

Limitations:

* More complex operations.
* Key distribution must be designed carefully.
* Rebalancing and node failures require coordination.

# 🗁 Redis Distributed Caching

Redis is commonly used as a distributed cache because it provides fast in-memory operations and multiple data structures.

Common capabilities include:

* String and hash storage.
* Lists, sets, and sorted sets.
* Expiration and eviction.
* Transactions and scripting.
* Replication.
* Cluster-based partitioning.
* Pub/Sub messaging.
* Streams.

A Redis deployment can use a single node, replication with failover, or Redis Cluster depending on availability and scaling requirements.

Example:

```bash
redis-cli -h redis.example.internal -p 6379
```

Store a value:

```redis
SET product:100 '{"name":"Laptop","price":1200}' EX 300
```

Retrieve it:

```redis
GET product:100
```

Check remaining expiration time:

```redis
TTL product:100
```

Delete the value:

```redis
DEL product:100
```

The example assumes that the client has network access and the required authentication and TLS configuration.

# 🗁 Memcached Distributed Caching

Memcached is a distributed memory object caching system.

It provides simple key-value storage and is designed for high-performance caching.

Typical use cases include:

* Database query results.
* Rendered page fragments.
* API response objects.
* Frequently accessed application data.

Example:

```text
set product:100 0 300 20
{"name":"Laptop","price":1200}
```

Retrieve the object:

```text
get product:100
```

Memcached clients commonly distribute keys across servers using consistent hashing or related distribution strategies.

Memcached does not provide the same persistence and advanced data-structure capabilities as Redis.

# 🗁 Cache Partitioning and Sharding

Sharding divides cached data across multiple nodes.

Each cache node stores only a portion of the overall key space.

For example:

```text
product:100  -> Shard 1
product:200  -> Shard 2
product:300  -> Shard 3
product:400  -> Shard 1
```

A client or cluster routing mechanism determines where a key belongs.

Common partitioning approaches include:

**Hash-based partitioning**

A hash function maps keys to partitions.

**Range-based partitioning**

Keys are assigned to partitions based on defined ranges.

**Consistent hashing**

Keys and nodes are mapped onto a logical hash ring to reduce key movement when the cluster membership changes.

Consistent hashing is commonly used in distributed cache clients and some distributed storage designs.

# 🗁 Consistent Hashing

Consistent hashing distributes keys across a set of cache nodes.

When a node is added or removed, only a portion of keys generally needs to be reassigned.

```mermaid
flowchart TD
    A[Key] --> B[Hash Function]
    B --> C[Hash Ring]
    C --> D[Next Responsible Node]
    D --> E[Cache Node]
```

Without consistent hashing, a simple modulo-based distribution such as `hash(key) % nodeCount` can remap many keys when the node count changes.

Consistent hashing reduces unnecessary cache movement and helps maintain cache effectiveness during cluster changes.

Virtual nodes can improve distribution balance when physical nodes have different capacities.

# 🗁 Replication in Distributed Caches

Replication creates copies of cache data on multiple nodes.

It can improve availability and support additional read capacity.

```mermaid
flowchart TB
    A[Application] --> P[Primary Node]
    P --> R1[Replica Node 1]
    P --> R2[Replica Node 2]
```

Replication does not necessarily guarantee strong consistency.

For example, asynchronous replication may allow a replica to temporarily return an older value.

Consider:

```text
Primary:
  user:100 = "Updated"

Replica:
  user:100 = "Previous"
```

The replica may not yet have received the latest update.

Applications should choose read and write behavior according to their consistency requirements.

# 🗁 Cache Consistency Strategies

Distributed caching introduces consistency challenges because cached data may be accessed and modified by multiple application instances.

Common strategies include:

**Cache-aside**

The application reads from the cache first and retrieves missing values from the database.

**Write-through**

The cache layer updates the database as part of the write operation.

**Write-behind**

Changes are written to the cache and persisted asynchronously.

**Event-driven invalidation**

Database changes generate events that update or invalidate related cache entries.

**Version-based validation**

Cache entries include version identifiers that help applications detect outdated values.

No single strategy is appropriate for every workload.

# 🗁 Cache Invalidation Across Instances

Consider an application with three instances sharing a distributed cache.

```mermaid
sequenceDiagram
    participant A as Application 1
    participant B as Application 2
    participant C as Shared Cache
    participant D as Database

    A->>D: Update Product
    D-->>A: Update Successful
    A->>C: Delete product:100
    B->>C: Read product:100
    C-->>B: Cache Miss
    B->>D: Fetch Updated Product
    D-->>B: Updated Product
    B->>C: Store Updated Product
```

Because the cache is shared, invalidation by one application instance affects subsequent reads from other instances.

For complex systems, event-driven invalidation can coordinate changes across multiple services.

Use durable event delivery, retries, and idempotent consumers when invalidation events must not be lost.

# 🗁 Distributed Locking

A distributed lock coordinates access to a shared resource across multiple application instances.

For example, multiple workers may attempt to rebuild the same expensive cached object.

A lock can help ensure that only one worker performs the refresh at a time.

A basic Redis lock can be acquired using:

```redis
SET lock:product:100 unique-token NX PX 10000
```

Meaning:

* `NX`: Create the key only if it does not already exist.
* `PX 10000`: Set an expiration of 10,000 milliseconds.
* `unique-token`: A unique ownership value generated by the lock holder.

Release the lock only if the stored token matches the owner's token.

A safe release operation uses an atomic script:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
end

return 0
```

Important considerations:

* Use unique lock ownership tokens.
* Set an appropriate expiration.
* Prevent a previous lock owner from deleting another owner's lock.
* Handle process crashes and network interruptions.
* Consider fencing tokens when protected operations must reject stale lock holders.

A simple Redis lock should not automatically be treated as a complete distributed consensus or transaction coordination mechanism.

# 🗁 Cache Stampede in Distributed Systems

A cache stampede becomes especially problematic when multiple application instances experience the same cache miss.

```mermaid
flowchart TB
    A[Cache Entry Expires] --> B[Application Instance 1]
    A --> C[Application Instance 2]
    A --> D[Application Instance 3]

    B --> E[Database Query]
    C --> F[Database Query]
    D --> G[Database Query]

    E --> H[Database Load Spike]
    F --> H
    G --> H
```

Common mitigation techniques include:

* Distributed locks.
* Request coalescing.
* Background refresh.
* Randomized expiration.
* Early refresh.
* Stale-while-revalidate.
* Rate limiting.

A distributed lock can coordinate cache refreshes across application instances, provided its ownership and failure semantics are handled correctly.

# 🗁 Cache Eviction Policies

A distributed cache has finite memory capacity.

When memory becomes constrained, entries may be removed according to an eviction policy.

Common policies include:

| Policy | Description |
|---|---|
| LRU | Evicts least recently used entries |
| LFU | Evicts least frequently used entries |
| FIFO | Evicts oldest inserted entries |
| Random | Evicts randomly selected entries |
| TTL-based expiration | Removes entries after their expiration |
| No eviction | Rejects or fails writes when memory limits are reached, depending on implementation |

Redis supports configurable eviction policies, including variants of LRU, LFU, random eviction, and TTL-based eviction.

Memcached also uses an LRU-oriented eviction mechanism.

The appropriate policy depends on access patterns and memory requirements.

# 🗁 Distributed Cache Failure Handling

A distributed cache is an additional dependency. Applications should be designed to handle its failure.

Possible failure scenarios include:

* Cache node unavailable.
* Network partition.
* Connection timeout.
* Authentication failure.
* Memory exhaustion.
* Cluster failover.
* Excessive request load.
* Replication lag.

A cache failure strategy may include:

1. Apply short connection and request timeouts.
2. Limit retries and use backoff with jitter.
3. Fall back to the database when safe.
4. Protect the database with rate limiting or concurrency controls.
5. Use circuit breakers where appropriate.
6. Monitor cache health and backend load.
7. Restore cache availability without overwhelming the database.

A cache fallback can itself cause a database overload if all application instances immediately redirect traffic to the database.

# 🗁 Connection Pooling

Application instances should manage cache connections efficiently.

Creating a new network connection for every cache operation can introduce unnecessary overhead.

Use an appropriate connection pool or reusable client connection model.

Important considerations include:

* Maximum connections.
* Connection timeout.
* Idle connection handling.
* Retry behavior.
* TLS configuration.
* Authentication.
* Command timeouts.
* Client-side queue limits.

The correct configuration depends on the cache technology and client library.

# 🗁 Distributed Caching in Microservices

Microservices can use a shared distributed cache for selected cross-service data or maintain separate caches for individual service responsibilities.

```mermaid
flowchart TB
    A[API Gateway] --> B[User Service]
    A --> C[Product Service]
    A --> D[Order Service]

    B --> E[User Cache]
    C --> F[Product Cache]
    D --> G[Order Cache]

    E --> H[User Database]
    F --> I[Product Database]
    G --> J[Order Database]
```

Separate caches can improve service isolation.

A shared cache can reduce duplicated data and support cross-service access, but it also introduces coupling and shared failure risks.

Best practices include:

* Define ownership of cached data.
* Use clear key namespaces.
* Avoid sharing internal cache schemas between unrelated services.
* Establish expiration and invalidation policies.
* Secure access by service identity.
* Avoid using the cache as an undocumented communication channel.
* Monitor cache usage by service.

# 🗁 Distributed Caching in Cloud Platforms

Cloud providers offer managed caching services that reduce the operational effort of deploying and maintaining cache infrastructure.

| Provider | Service | Common use |
|---|---|---|
| AWS | ElastiCache | Managed Redis-compatible and Memcached caching |
| AWS | MemoryDB | Durable in-memory database workloads |
| Google Cloud | Memorystore | Managed in-memory caching |
| Microsoft Azure | Azure Managed Redis | Managed Redis-based workloads |

Managed services may provide capabilities such as:

* Automated provisioning.
* Monitoring.
* Maintenance.
* Replication.
* High availability.
* Backups or persistence where supported.
* Scaling options.
* Network integration.
* Encryption and access controls.

Available features depend on the service, engine, tier, region, and configuration.

# 🗁 Security Considerations

Distributed caches are network-accessible infrastructure and must be protected.

Important security practices include:

**Private networking**

Place cache resources in private network environments and restrict access to authorized application workloads.

**Authentication**

Require appropriate credentials or identity-based authentication where supported.

**Encryption in transit**

Use TLS when supported and appropriate for the deployment.

**Encryption at rest**

Enable available encryption options when cached data requires protection.

**Least privilege**

Restrict which services and identities can access cache endpoints.

**Secret management**

Store credentials in a managed secrets system rather than source code or container images.

**Data minimization**

Avoid caching sensitive information unless the application has a clear requirement and suitable protections.

**Network isolation**

Restrict cache ports and security rules to approved application networks.

# 🗁 Monitoring Distributed Caches

Monitoring is necessary to understand cache performance and operational health.

Important metrics include:

| Metric | Purpose |
|---|---|
| Hit ratio | Measures successful cache retrievals |
| Miss ratio | Measures cache misses |
| Memory utilization | Measures memory consumption |
| Evictions | Tracks removed entries |
| CPU utilization | Measures processing load |
| Network throughput | Measures incoming and outgoing traffic |
| Connection count | Tracks connected clients |
| Command latency | Measures operation response time |
| Replication lag | Measures delay between primary and replicas |
| Error rate | Detects failed operations |
| Key count | Tracks stored keys |
| Failover events | Tracks availability changes |

Monitor application-level metrics as well as cache infrastructure metrics.

A cache may report healthy CPU and memory utilization while the application still experiences high latency due to network problems or inefficient access patterns.

# 🗁 Capacity Planning

Distributed cache capacity planning should consider:

* Number of cached keys.
* Average serialized value size.
* Key and metadata overhead.
* Replication overhead.
* Memory reserved for operations.
* Expected peak traffic.
* Expiration behavior.
* Eviction policy.
* Growth rate.
* Failover capacity.

A simplified memory estimate is:

```text
Required Memory =
    Total Cached Data Size
    + Key and Metadata Overhead
    + Replication Overhead
    + Operational Headroom
```

For example:

```text
Number of keys:             1,000,000
Average value size:         2 KB
Raw value storage:          2,000,000 KB

Additional memory:
    Keys and metadata
    Allocator overhead
    Replication
    Operational headroom
```

The actual required memory will be higher than raw serialized value size. Measure real workloads rather than relying exclusively on theoretical estimates.

# 🗁 Practical Lab: Shared Redis Cache

Build a small Node.js application in which multiple application instances share one Redis cache.

**Requirements**

* Node.js.
* Docker.
* Redis.
* Redis client library.

Start Redis:

```bash
docker run -d \
  --name shared-redis \
  -p 6379:6379 \
  redis:latest
```

Create the project:

```bash
mkdir distributed-cache-lab
cd distributed-cache-lab

npm init -y
npm install redis
```

Create `cache.js`:

```javascript
const { createClient } = require("redis");

const client = createClient({
  url: process.env.REDIS_URL || "redis://localhost:6379"
});

client.on("error", (error) => {
  console.error("Redis error:", error);
});

async function connect() {
  if (!client.isOpen) {
    await client.connect();
  }
}

module.exports = {
  client,
  connect
};
```

Create `server.js`:

```javascript
const http = require("node:http");
const { client, connect } = require("./cache");

const instance = process.env.INSTANCE_NAME || "instance-1";
const port = Number(process.env.PORT || 3000);

async function start() {
  await connect();

  const server = http.createServer(async (req, res) => {
    try {
      if (req.url === "/cache") {
        const key = "shared:message";

        let value = await client.get(key);
        let status = "HIT";

        if (value === null) {
          status = "MISS";
          value = `Created by ${instance}`;

          await client.set(key, value, {
            EX: 300
          });
        }

        res.writeHead(200, {
          "Content-Type": "application/json"
        });

        res.end(JSON.stringify({
          instance,
          status,
          value
        }));

        return;
      }

      if (req.url === "/reset") {
        await client.del("shared:message");

        res.writeHead(200);
        res.end("Cache cleared");

        return;
      }

      res.writeHead(404);
      res.end("Not found");
    } catch (error) {
      console.error(error);

      res.writeHead(500);
      res.end("Internal server error");
    }
  });

  server.listen(port, () => {
    console.log(`${instance} listening on ${port}`);
  });
}

start().catch(console.error);
```

Run two instances in separate terminals:

```bash
INSTANCE_NAME=instance-1 PORT=3001 node server.js
```

```bash
INSTANCE_NAME=instance-2 PORT=3002 node server.js
```

Clear the cache:

```bash
curl http://localhost:3001/reset
```

Request from the first instance:

```bash
curl http://localhost:3001/cache
```

Expected response:

```json
{
  "instance": "instance-1",
  "status": "MISS",
  "value": "Created by instance-1"
}
```

Request from the second instance:

```bash
curl http://localhost:3002/cache
```

Expected response:

```json
{
  "instance": "instance-2",
  "status": "HIT",
  "value": "Created by instance-1"
}
```

The second application instance retrieves the value created by the first instance because both use the same Redis cache.

**Lab tasks**

1. Add a route to update a shared cache value.
2. Add a route to delete individual keys.
3. Configure different TTL values.
4. Run three or more application instances.
5. Measure cache hit and miss counts.
6. Simulate Redis unavailability and implement controlled fallback behavior.
7. Add a distributed lock to coordinate cache refresh.
8. Configure Redis authentication and TLS in a suitable test environment.

**Expected outcome**

A working demonstration of shared cache state across multiple application instances.

# 🗁 Common Distributed Caching Mistakes

**Using one cache node for critical production workloads**

A single node can become a performance bottleneck and single point of failure.

**Ignoring network latency**

A distributed cache requires network communication, so it may be slower than a local cache for small or frequently accessed values.

**Assuming replicas are always current**

Asynchronous replication can produce temporarily stale reads.

**Using unbounded cache keys**

Uncontrolled key creation can consume memory and trigger excessive evictions.

**Ignoring cache stampedes**

Multiple application instances can overwhelm the database after a shared cache miss.

**Using unsafe distributed locks**

Incorrect lock ownership and release behavior can cause concurrent workers to modify the same resource.

**Ignoring failure scenarios**

A cache outage can redirect large amounts of traffic toward the primary database.

**Over-sharing cache data between microservices**

Shared cache schemas can introduce hidden service dependencies.

# 🗁 Best Practices

* Choose a cache topology according to workload and availability requirements.
* Use local caching only for data that can safely be duplicated across instances.
* Use distributed caching when multiple application instances need shared state.
* Design key namespaces consistently.
* Use appropriate TTL and eviction policies.
* Monitor cache hit ratio, latency, memory, and evictions.
* Plan for node failures and failover.
* Use consistent hashing where client-side partitioning requires it.
* Protect against cache stampedes.
* Implement safe distributed locking only when coordination is necessary.
* Configure connection pooling and request timeouts.
* Secure cache endpoints using private networking and appropriate access controls.
* Test cache outages and recovery behavior.
* Keep persistent business data in an appropriate durable data store.

# 🗁 Knowledge Check

1. What is distributed caching?
2. How does distributed caching differ from local caching?
3. Why is distributed caching useful in horizontally scaled applications?
4. What are the common cache deployment models?
5. What is cache sharding?
6. How does consistent hashing work?
7. What is the difference between replication and sharding?
8. Why can replicas return stale data?
9. What is distributed locking?
10. Why should distributed locks use unique ownership tokens?
11. How can distributed caching cause a cache stampede?
12. What is the purpose of cache eviction policies?
13. How should an application respond when its cache becomes unavailable?
14. Which metrics are important for distributed cache monitoring?
15. Why should microservices define cache ownership and key namespaces?

# 🗁 Key Takeaways

* Distributed caching provides shared cached data across multiple application instances.
* It improves scalability and reduces repeated database access.
* Redis and Memcached are common distributed caching technologies.
* Cache clusters can use replication, sharding, or both.
* Consistent hashing helps distribute keys while reducing unnecessary remapping.
* Replication improves redundancy but does not automatically guarantee strong consistency.
* Distributed locking can coordinate cache refreshes and other shared operations.
* Failure handling, capacity planning, security, and monitoring are essential.
* Managed cloud caching services reduce infrastructure administration.
* Distributed caching should complement persistent storage rather than replace it without explicit durability guarantees.

# 🗁 Further Reading

* [Redis Documentation](https://redis.io/docs/latest/)
* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Memcached Documentation](https://docs.memcached.org/)
* [Amazon ElastiCache Documentation](https://docs.aws.amazon.com/elasticache/)
* [Amazon MemoryDB Documentation](https://docs.aws.amazon.com/memorydb/)
* [Google Cloud Memorystore Documentation](https://cloud.google.com/memorystore/docs)
* [Azure Managed Redis Documentation](https://learn.microsoft.com/azure/redis/)
