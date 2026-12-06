# Capacity Estimation

Capacity estimation is the process of predicting the computational, storage, network, and infrastructure resources required to operate a software system under an expected workload.

It helps system designers understand how much traffic an application must handle, how much data it will store, how much bandwidth it will consume, and what resources are needed to maintain acceptable performance.

Capacity estimation is an important part of system design because infrastructure decisions made without workload analysis can lead to under-provisioning, over-provisioning, unexpected costs, and production failures.

# 🗁 What Is Capacity Estimation?

Capacity estimation determines the resources a system needs to satisfy its workload and non-functional requirements.

It answers questions such as:

* How many users will use the application?
* How many requests will arrive per second?
* What is the expected peak traffic?
* How much data will the system store?
* How much network bandwidth is required?
* How many application instances are needed?
* How much database capacity is required?
* How many messages must background workers process?
* What infrastructure capacity is needed during traffic spikes?

Capacity estimation is not an exact prediction of future usage. It is an engineering process based on assumptions, available data, workload models, and measurable requirements.

### 🖆 Why Capacity Estimation Matters

Capacity estimation helps engineers:

* Select appropriate infrastructure.
* Estimate server and database requirements.
* Predict storage growth.
* Plan network bandwidth.
* Identify potential bottlenecks.
* Design horizontal and vertical scaling strategies.
* Estimate infrastructure costs.
* Plan caching and background processing.
* Prepare for traffic spikes.
* Define performance testing workloads.

### 🖆 Capacity Estimation in System Design

```mermaid id="w9m7kd"
flowchart TD
    A["Understand Requirements"] --> B["Estimate Users"]
    B --> C["Estimate Traffic"]
    C --> D["Estimate Read and Write Workload"]
    D --> E["Estimate Storage"]
    E --> F["Estimate Bandwidth"]
    F --> G["Estimate Compute Resources"]
    G --> H["Identify Bottlenecks"]
    H --> I["Plan Scaling Strategy"]
    I --> J["Validate with Load Testing"]
```

# 🗁 Understanding Workload

A workload describes the amount and type of work performed by a system during a period.

Before estimating infrastructure capacity, engineers must understand how users and system components generate work.

### 🖆 User Population

Identify the number of users expected to interact with the system.

Common measurements include:

* Total registered users.
* Daily Active Users (DAU).
* Monthly Active Users (MAU).
* Concurrent users.
* Peak concurrent users.

These measurements represent different aspects of application usage.

For example, an application may have:

* 1,000,000 registered users.
* 100,000 daily active users.
* 20,000 peak concurrent users.

The number of registered users alone does not determine server capacity.

### 🖆 Daily Active Users

Daily Active Users represent the number of distinct users who interact with an application during a day.

### 🖆 Monthly Active Users

Monthly Active Users represent the number of distinct users who interact with an application during a month.

### 🖆 Concurrent Users

Concurrent users are users actively interacting with the system at the same time.

Concurrent users influence:

* Application memory.
* Connection pools.
* Database connections.
* Request-processing capacity.
* Network utilization.

### 🖆 Requests Per User

Estimate how many requests each active user generates.

For example, a shopping application may generate requests for:

* Authentication.
* Product browsing.
* Search.
* Product details.
* Cart updates.
* Checkout.
* Order tracking.

User activity patterns determine request volume more accurately than user counts alone.

# 🗁 Requests Per Second

Requests Per Second (RPS) measures the number of requests received or processed by a system every second.

It is one of the most important metrics in capacity estimation.

### 🖆 Basic RPS Formula

$$
RPS = \frac{\text{Total Requests}}{\text{Time in Seconds}}
$$

For daily traffic:

$$
Average\ RPS = \frac{\text{Daily Requests}}{86,400}
$$

There are 86,400 seconds in one day.

### 🖆 Example: Daily Request Estimation

Assume an application receives 8,640,000 requests per day.

$$
Average\ RPS = \frac{8,640,000}{86,400}
$$

$$
Average\ RPS = 100
$$

The application receives an average of 100 requests per second.

### 🖆 Estimating Requests from Users

Assume:

* 100,000 daily active users.
* 80 requests per user per day.

Total daily requests:

$$
100,000 \times 80 = 8,000,000
$$

Average RPS:

$$
\frac{8,000,000}{86,400} \approx 92.59
$$

The average request rate is approximately 93 RPS.

### 🖆 Peak RPS

Average traffic does not represent the maximum workload.

Traffic may increase during:

* Business hours.
* Promotional campaigns.
* Product launches.
* Seasonal events.
* News events.
* Scheduled processing periods.

A simple estimation model is:

$$
Peak\ RPS = Average\ RPS \times Peak\ Multiplier
$$

If average RPS is 100 and the peak multiplier is 5:

$$
Peak\ RPS = 100 \times 5 = 500
$$

The system should be evaluated against an expected peak of 500 RPS.

A peak multiplier is an assumption. Real traffic patterns should be measured whenever historical data is available.

# 🗁 Read and Write Workload

Most applications perform different types of operations.

Read operations retrieve existing information.

Write operations create, update, or delete information.

### 🖆 Read Operations

Examples:

* Retrieve product information.
* View customer profiles.
* Search records.
* Retrieve order history.
* Display dashboard data.

### 🖆 Write Operations

Examples:

* Create customer accounts.
* Place orders.
* Update inventory.
* Record transactions.
* Modify user profiles.

### 🖆 Read-to-Write Ratio

The read-to-write ratio describes the relationship between read and write requests.

Suppose:

* 90% of requests are reads.
* 10% of requests are writes.

The ratio is:

$$
Read:Write = 90:10 = 9:1
$$

For a total workload of 1,000 RPS:

$$
Read\ RPS = 1,000 \times 0.90 = 900
$$

$$
Write\ RPS = 1,000 \times 0.10 = 100
$$

This information helps determine whether the system needs read replicas, caching, write optimization, or other database scaling strategies.

### 🖆 Read-Heavy Systems

Examples:

* News websites.
* Product catalogs.
* Public information portals.
* Social media feeds.

These systems may benefit from:

* Caching.
* Content delivery networks.
* Read replicas.
* Search indexes.

### 🖆 Write-Heavy Systems

Examples:

* Financial transaction platforms.
* Telemetry ingestion systems.
* Event collection platforms.
* High-volume logging systems.

These systems may require:

* Efficient write paths.
* Batching.
* Partitioning.
* Queue-based ingestion.
* Write-optimized storage.

# 🗁 Throughput Estimation

Throughput measures how much work a system completes within a given period.

It may represent:

* Requests per second.
* Transactions per second.
* Messages per second.
* Files processed per minute.
* Records written per second.

### 🖆 Request Throughput

Suppose a service processes 2,000 requests every second.

Its request throughput is:

$$
Throughput = 2,000\ requests/second
$$

### 🖆 Transaction Throughput

A transaction may involve multiple internal operations.

For example, one order transaction may require:

* Validate cart.
* Check inventory.
* Create order.
* Record payment state.
* Update inventory.

Therefore, application request throughput and database transaction throughput are not necessarily equal.

### 🖆 Processing Capacity

If a worker processes 200 messages per second and there are 5 identical workers:

$$
Total\ Capacity = 200 \times 5
$$

$$
Total\ Capacity = 1,000\ messages/second
$$

This assumes the workers scale approximately linearly and that the message broker, network, and downstream dependencies can support the workload.

# 🗁 Storage Estimation

Storage estimation predicts how much persistent data a system will accumulate.

It is especially important for systems that store:

* User records.
* Transactions.
* Orders.
* Logs.
* Images.
* Videos.
* Documents.
* Events.
* Backups.

### 🖆 Basic Storage Formula

$$
Storage = Number\ of\ Records \times Average\ Record\ Size
$$

### 🖆 Example: User Database

Assume:

* 5,000,000 users.
* Average record size: 2 KB.

Raw storage:

$$
5,000,000 \times 2KB = 10,000,000KB
$$

Using decimal units:

$$
Storage = 10GB
$$

This is the approximate raw record storage, excluding indexes, metadata, replication, and backups.

### 🖆 Storage Growth

Storage requirements increase over time as new records are added.

A simple growth estimate is:

$$
Future\ Storage = Current\ Storage + Daily\ Growth \times Days
$$

Assume:

* Current storage: 100 GB.
* Daily growth: 2 GB.
* Planning period: 365 days.

$$
Future\ Storage = 100 + (2 \times 365)
$$

$$
Future\ Storage = 830GB
$$

This linear estimate assumes a constant growth rate.

For rapidly growing systems, use measured growth trends and account for retention policies.

### 🖆 Database Storage Overhead

Actual database storage can exceed raw record size because of:

* Indexes.
* Transaction logs.
* Internal metadata.
* Page and block overhead.
* Replication.
* Temporary operations.
* Backups.

A practical capacity plan should estimate these additional requirements rather than treating raw record storage as the complete requirement.

# 🗁 Storage Estimation for Different Data Types

### 🖆 Structured Data

Examples:

* User profiles.
* Orders.
* Payments.
* Inventory records.

Structured data is commonly stored in relational databases.

### 🖆 Semi-Structured Data

Examples:

* JSON documents.
* Application events.
* Flexible metadata.

Document databases and relational databases with JSON support may be suitable.

### 🖆 Unstructured Data

Examples:

* Images.
* Videos.
* Audio.
* Documents.
* Backups.

Object storage is commonly used for large unstructured files.

### 🖆 Example: Image Storage

Assume:

* 100,000 users.
* Each user uploads 10 images.
* Average image size: 2 MB.

Total images:

$$
100,000 \times 10 = 1,000,000
$$

Total storage:

$$
1,000,000 \times 2MB = 2,000,000MB
$$

$$
Storage = 2,000GB = 2TB
$$

This estimate excludes thumbnails, transformed versions, replication, and backups.

# 🗁 Bandwidth Estimation

Bandwidth estimation determines the network capacity required to transfer data between users, application servers, databases, and external services.

### 🖆 Basic Bandwidth Formula

$$
Bandwidth = RPS \times Average\ Data\ Size
$$

The result is a data transfer rate.

### 🖆 Example: API Response Bandwidth

Assume:

* 500 requests per second.
* Average response size: 20 KB.

$$
Bandwidth = 500 \times 20KB
$$

$$
Bandwidth = 10,000KB/s
$$

Using decimal units:

$$
Bandwidth = 10MB/s
$$

Converting bytes per second to bits per second:

$$
10MB/s \times 8 = 80Mbps
$$

The response traffic is approximately 80 Mbps.

This excludes protocol overhead, request payloads, retransmissions, and other network traffic.

### 🖆 Upload and Download Bandwidth

A system may have different inbound and outbound bandwidth requirements.

**Inbound traffic:**

* API requests.
* File uploads.
* Event ingestion.
* User-generated content.

**Outbound traffic:**

* API responses.
* File downloads.
* Streaming content.
* Notifications.

Both directions should be estimated independently when their workloads differ significantly.

# 🗁 Network Traffic Estimation

Network traffic includes more than application request and response payloads.

Consider:

* Client-to-server traffic.
* Server-to-database traffic.
* Inter-service communication.
* Replication traffic.
* Queue traffic.
* Backup transfers.
* Monitoring traffic.
* External API communication.

### 🖆 Example: Internal Network Traffic

Suppose:

* Application receives 500 requests per second.
* Each request causes an average of 3 internal service calls.
* Each internal call transfers 5 KB.

Internal traffic:

$$
500 \times 3 \times 5KB = 7,500KB/s
$$

$$
Internal\ Traffic = 7.5MB/s
$$

This illustrates why internal communication should be considered in distributed systems.

# 🗁 Latency and Response Time

Latency describes the delay involved in communication or processing.

Response time measures the total time observed by the caller from request initiation until the response is received.

A simplified response-time model is:

$$
Response\ Time =
Network\ Time + Processing\ Time
$$

For distributed systems, processing may involve multiple sequential dependencies.

### 🖆 Example: Request Latency

Suppose an API request involves:

* Network time: 20 ms.
* API processing: 30 ms.
* Database query: 40 ms.
* External service: 100 ms.

Total sequential time:

$$
20 + 30 + 40 + 100 = 190ms
$$

The estimated response time is 190 milliseconds, excluding additional overhead.

### 🖆 Sequential vs Parallel Operations

Sequential operations add to the total response time.

Parallel operations may reduce the overall duration because independent operations execute simultaneously.

```mermaid id="9z5fdq"
flowchart TD
    A["API Request"] --> B["Sequential Processing"]
    B --> C["Database Query"]
    C --> D["External API"]
    D --> E["Response"]

    A --> F["Parallel Processing"]
    F --> G["Database Query"]
    F --> H["External API"]
    G --> I["Wait for Required Results"]
    H --> I
    I --> J["Response"]
```

Parallel processing is useful only when operations are independent and the system can safely coordinate their results.

# 🗁 CPU and Memory Estimation

Compute capacity depends on the complexity and volume of application processing.

### 🖆 CPU Requirements

CPU demand is influenced by:

* Request-processing complexity.
* Serialization and deserialization.
* Encryption.
* Compression.
* Data transformation.
* Business logic.
* Concurrent workload.

A simplified model estimates CPU core demand using measured processing time.

$$
CPU\ Cores =
\frac{RPS \times CPU\ Time\ Per\ Request}{Target\ CPU\ Utilization}
$$

Where CPU time is measured in seconds.

Example:

* Workload: 1,000 RPS.
* CPU time per request: 0.002 seconds.
* Target CPU utilization: 0.70.

$$
CPU\ Cores = \frac{1,000 \times 0.002}{0.70}
$$

$$
CPU\ Cores \approx 2.86
$$

Approximately 3 CPU cores would be required under these simplified assumptions.

Real capacity planning should include measurement variability, workload distribution, background jobs, operating-system overhead, and redundancy.

### 🖆 Memory Requirements

Memory demand depends on:

* Application runtime.
* Active sessions.
* In-memory caches.
* Request buffers.
* Database connection pools.
* Concurrent tasks.
* Background workers.

A rough model is:

$$
Memory =
Base\ Memory + (Concurrent\ Tasks \times Memory\ Per\ Task)
$$

For example:

* Base memory: 500 MB.
* Concurrent tasks: 1,000.
* Average additional memory per task: 0.5 MB.

$$
Memory = 500 + (1,000 \times 0.5)
$$

$$
Memory = 1,000MB
$$

The estimate is approximately 1 GB before additional operating-system and runtime overhead.

# 🗁 Database Capacity Estimation

Databases often become bottlenecks when workload increases.

Database capacity planning should consider more than storage size.

Important factors include:

* Read queries per second.
* Write queries per second.
* Transaction throughput.
* Connection count.
* Query complexity.
* Index size.
* Lock contention.
* Replication lag.
* Disk IOPS.
* Backup and recovery requirements.

### 🖆 Database Connections

Suppose an application has:

* 10 application instances.
* 50 database connections per instance.

Total potential connections:

$$
10 \times 50 = 500
$$

The database may need to support up to 500 application connections, assuming every configured connection can be active simultaneously.

Connection pooling can reduce the number of actual database connections required.

### 🖆 Database Read Capacity

Read-heavy workloads may benefit from:

* Read replicas.
* Caching.
* Query optimization.
* Appropriate indexing.
* Database partitioning.

### 🖆 Database Write Capacity

Write-heavy workloads may benefit from:

* Efficient transaction design.
* Batch operations.
* Asynchronous processing.
* Partitioning.
* Write optimization.

Database performance should be measured using representative queries and realistic data volumes.

# 🗁 Cache Capacity Estimation

Caching reduces repeated database access and improves response time.

Cache sizing depends on:

* Number of cached objects.
* Average object size.
* Cache hit rate.
* TTL.
* Memory overhead.
* Eviction policy.
* Expected concurrency.

### 🖆 Basic Cache Memory Formula

$$
Cache\ Memory =
Number\ of\ Objects \times Average\ Object\ Size
$$

Assume:

* 500,000 cached objects.
* Average object size: 2 KB.

$$
500,000 \times 2KB = 1GB
$$

This is raw object storage. Actual memory requirements will be higher because of metadata and implementation overhead.

### 🖆 Cache Hit Ratio

The cache hit ratio measures the percentage of requests served directly from the cache.

$$
Hit\ Ratio =
\frac{Cache\ Hits}{Total\ Cache\ Requests}
\times 100
$$

If:

* Cache hits: 900,000.
* Total cache requests: 1,000,000.

$$
Hit\ Ratio = 90\%
$$

A high cache hit ratio can reduce database workload, but it does not automatically guarantee better application performance. Cache latency, invalidation, data freshness, and memory pressure also matter.

# 🗁 Message Queue Capacity Estimation

Message queues buffer work between producers and consumers.

Capacity estimation should consider:

* Messages produced per second.
* Messages consumed per second.
* Average message size.
* Queue retention period.
* Consumer processing time.
* Number of workers.
* Retry behavior.
* Dead-letter volume.

### 🖆 Message Volume

Suppose:

* 1,000 messages per second.
* Average message size: 5 KB.

Message ingress:

$$
1,000 \times 5KB = 5MB/s
$$

### 🖆 Queue Storage

If messages are retained for one hour:

$$
Messages = 1,000 \times 3,600
$$

$$
Messages = 3,600,000
$$

Raw message storage:

$$
3,600,000 \times 5KB = 18GB
$$

This is an approximate raw storage requirement, excluding broker overhead, metadata, replication, and retained message copies.

### 🖆 Consumer Capacity

Suppose:

* One worker processes 100 messages per second.
* There are 10 workers.

$$
Consumer\ Capacity = 100 \times 10
$$

$$
Consumer\ Capacity = 1,000\ messages/second
$$

The consumers can theoretically keep up with the producer rate under these assumptions.

If incoming traffic consistently exceeds processing capacity, the queue backlog will grow.

# 🗁 Concurrency Estimation

Concurrency estimates the number of operations being processed or actively waiting at the same time.

### 🖆 Little's Law

Little's Law describes the relationship between average concurrency, throughput, and time spent in a system.

$$
L = \lambda \times W
$$

Where:

* \(L\) = Average number of items in the system.
* \(\lambda\) = Average arrival rate.
* \(W\) = Average time spent in the system.

Example:

* Arrival rate: 200 requests per second.
* Average response time: 0.25 seconds.

$$
L = 200 \times 0.25
$$

$$
L = 50
$$

The system has approximately 50 requests in progress on average.

This estimate is useful for reasoning about connection pools, worker concurrency, and request-processing capacity.

# 🗁 Growth and Safety Margins

Capacity planning should account for growth and unexpected demand.

### 🖆 Growth Estimation

A simple compound growth model is:

$$
Future\ Workload = Current\ Workload \times (1 + g)^t
$$

Where:

* \(g\) = Growth rate per period.
* \(t\) = Number of periods.

Example:

Assume:

* Current daily traffic: 1 million requests.
* Monthly growth: 10%.
* Planning period: 6 months.

$$
Future\ Traffic = 1,000,000 \times (1.10)^6
$$

$$
Future\ Traffic \approx 1,771,561
$$

Expected daily traffic is approximately 1.77 million requests after six months.

### 🖆 Capacity Headroom

Capacity headroom is the unused capacity maintained to accommodate workload variation and unexpected demand.

For example, if expected peak demand is 1,000 RPS and the target headroom is 30%:

$$
Required\ Capacity = 1,000 \times 1.30
$$

$$
Required\ Capacity = 1,300\ RPS
$$

Headroom should be based on workload uncertainty, scaling speed, failure scenarios, and service objectives.

### 🖆 Redundancy Considerations

A system should not be sized only for normal operating conditions.

Capacity planning may need to account for:

* One application instance failing.
* A database replica becoming unavailable.
* Traffic shifting to another region.
* Queue backlogs after downtime.
* Recovery operations running alongside normal traffic.

# 🗁 End-to-End Capacity Estimation Example

Consider an e-commerce application with the following assumptions:

* 100,000 daily active users.
* 50 requests per user per day.
* Peak multiplier: 4.
* Read-to-write ratio: 90:10.
* Average response size: 15 KB.
* Each day creates 100,000 order records.
* Average order record size: 2 KB.

### 🖆 Daily Request Volume

$$
100,000 \times 50 = 5,000,000
$$

Daily requests: 5 million.

### 🖆 Average RPS

$$
\frac{5,000,000}{86,400} \approx 57.87
$$

Average RPS: approximately 58.

### 🖆 Peak RPS

$$
57.87 \times 4 \approx 231.48
$$

Peak RPS: approximately 232.

### 🖆 Read and Write Traffic

Using the average workload:

$$
Read\ RPS = 57.87 \times 0.90
$$

$$
Read\ RPS \approx 52.08
$$

$$
Write\ RPS = 57.87 \times 0.10
$$

$$
Write\ RPS \approx 5.79
$$

### 🖆 Average Response Bandwidth

$$
57.87 \times 15KB \approx 868KB/s
$$

Approximately 0.87 MB/s of average response payload traffic.

### 🖆 Daily Order Storage

$$
100,000 \times 2KB = 200,000KB
$$

Approximately 200 MB of raw order records per day.

### 🖆 Annual Order Storage

$$
200MB \times 365 = 73,000MB
$$

Approximately 73 GB of raw order records per year.

This example provides an initial estimate. A production design would also account for request types, peak distribution, database indexes, customer records, product data, logs, replication, backups, and infrastructure overhead.

# 🗁 Capacity Estimation Worksheet

Use the following worksheet to organize assumptions and calculations.

| Metric | Example Input | Unit |
|---|---:|---|
| Daily active users | 100,000 | Users |
| Requests per user per day | 50 | Requests |
| Daily requests | 5,000,000 | Requests |
| Average RPS | 57.87 | Requests/second |
| Peak multiplier | 4 | Multiplier |
| Peak RPS | 231.48 | Requests/second |
| Read percentage | 90 | % |
| Write percentage | 10 | % |
| Average response size | 15 | KB |
| Average bandwidth | 868 | KB/second |
| Daily order records | 100,000 | Records |
| Average order size | 2 | KB |
| Daily order storage | 200 | MB |

The values above are illustrative. Replace them with measured or agreed workload assumptions for the system being designed.

# 🗁 Common Capacity Estimation Mistakes

### 🖆 Using Registered Users as Concurrent Users

Not every registered user is active at the same time.

Use activity patterns and concurrency assumptions.

### 🖆 Ignoring Peak Traffic

Average traffic can hide severe workload spikes.

Estimate average and peak workloads separately.

### 🖆 Ignoring Data Growth

Storage requirements increase over time.

Include retention, indexing, replication, and backup overhead.

### 🖆 Ignoring Internal Network Traffic

Distributed applications generate traffic between services, databases, queues, and storage systems.

Include internal communication in network estimates.

### 🖆 Assuming Linear Scaling

Adding more instances does not always produce proportional capacity.

Shared databases, locks, network limits, and external dependencies can become bottlenecks.

### 🖆 Ignoring Background Jobs

Reports, notifications, scheduled tasks, and data processing consume compute and storage resources.

### 🖆 Confusing Bandwidth With Throughput

Bandwidth represents data-transfer capacity. Throughput measures the actual rate of completed work or data transfer.

### 🖆 Overlooking Resource Headroom

A system operating continuously at its theoretical maximum has little room for workload variation or failures.

### 🖆 Treating Estimates as Guarantees

Capacity estimates are hypotheses that must be validated with realistic benchmarks and production measurements.

# 🗁 Capacity Estimation Validation

After initial calculations, validate the assumptions through testing and monitoring.

### 🖆 Load Testing

Verify system behavior under expected workloads.

### 🖆 Stress Testing

Identify the point at which the system stops meeting its service objectives.

### 🖆 Spike Testing

Evaluate behavior during sudden increases in traffic.

### 🖆 Soak Testing

Identify long-term resource problems under sustained workload.

### 🖆 Benchmarking

Measure the performance of individual components and operations.

### 🖆 Production Monitoring

Compare actual system behavior with the original assumptions.

Monitor:

* Request rate.
* Latency percentiles.
* Error rate.
* CPU and memory usage.
* Database connections.
* Disk I/O.
* Network traffic.
* Cache hit ratio.
* Queue depth.
* Worker utilization.

Capacity estimates should be revised when measured workload patterns differ from assumptions.

# 🗁 Practical Exercises

### 🖆 Exercise: Social Media Platform

Assume:

* 500,000 daily active users.
* 100 requests per user per day.
* Peak multiplier: 5.
* Average response size: 25 KB.
* Read-to-write ratio: 95:5.

Calculate:

1. Daily request volume.
2. Average RPS.
3. Peak RPS.
4. Read RPS.
5. Write RPS.
6. Average response bandwidth.
7. Peak response bandwidth.

### 🖆 Exercise: File Storage Application

Assume:

* 50,000 users.
* Each user uploads 20 files.
* Average file size: 5 MB.
* Monthly storage growth: 10%.

Calculate:

1. Total file count.
2. Initial raw storage.
3. Storage after six months.
4. Storage after one year.
5. Additional capacity needed for a chosen backup and replication strategy.

### 🖆 Exercise: Message Processing System

Assume:

* 2,000 incoming messages per second.
* Average message size: 4 KB.
* Each worker processes 250 messages per second.
* Messages must be retained for 30 minutes.

Calculate:

1. Message ingress bandwidth.
2. Number of messages retained.
3. Raw queue storage.
4. Minimum worker count needed to match incoming throughput.
5. Additional workers required for a chosen safety margin.

### 🖆 Exercise: Application Server Capacity

Assume:

* 1,200 RPS.
* CPU time per request: 3 milliseconds.
* Target CPU utilization: 60%.
* Each server has 4 CPU cores.

Calculate:

1. Total CPU core demand.
2. Theoretical minimum server count.
3. Additional servers needed for redundancy and headroom.

# 🗁 Knowledge Check

1. What is capacity estimation?
2. Why is workload analysis necessary before selecting infrastructure?
3. What is the difference between DAU, MAU, and concurrent users?
4. How is average RPS calculated?
5. Why should peak RPS be estimated separately?
6. What does a read-to-write ratio describe?
7. How is raw database storage estimated?
8. What factors increase actual database storage beyond raw record size?
9. How is bandwidth calculated from RPS and response size?
10. What is the difference between throughput and bandwidth?
11. What does Little's Law describe?
12. Why is queue backlog important in capacity planning?
13. What is capacity headroom?
14. Why should capacity estimates be validated through load testing?
15. What problems can occur when a system is sized only for average traffic?

# 🗁 Key Takeaways

* Capacity estimation predicts the resources required to operate a system under expected workloads.
* User population, activity patterns, and concurrency are different measurements.
* Average and peak RPS should be estimated separately.
* Read and write workloads influence database architecture and scaling decisions.
* Storage estimation must account for data growth, indexes, metadata, replication, and backups.
* Bandwidth estimation should include both external and internal network traffic.
* CPU, memory, database, cache, and queue capacity must be considered together.
* Little's Law connects throughput, response time, and average concurrency.
* Growth assumptions and safety margins help prepare systems for future demand.
* Capacity estimates must be validated through realistic performance tests and production monitoring.
