# Database Selection

Database selection is the process of choosing a database technology that best satisfies an application's functional, performance, scalability, security, availability, and operational requirements.

Cloud platforms provide many database services, but no single database is suitable for every workload.

A database that performs well for transactional applications may not be appropriate for large-scale analytical processing. Similarly, a document database optimized for flexible application data may not provide the relational constraints required by financial systems.

Effective database selection begins with understanding the application's data and access patterns.

# 🗁 Why Database Selection Matters

The database is a foundational component of application architecture.

An unsuitable database choice can introduce:

* Poor query performance.
* Complex data consistency requirements.
* Expensive infrastructure.
* Difficult scaling.
* Operational overhead.
* Migration challenges.
* Vendor lock-in.
* Reliability problems.

A suitable database reduces unnecessary complexity and provides an appropriate foundation for future growth.

# 🗁 Database Categories

Cloud databases can be grouped into several major categories.

| Database category | Data model | Common workloads |
|---|---|---|
| Relational | Tables and relationships | Transactions, financial systems |
| Document | JSON-like documents | User profiles, product catalogs |
| Key-value | Keys and values | Sessions, caching |
| Wide-column | Rows and column families | Telemetry, high-throughput data |
| Graph | Nodes and relationships | Social networks, recommendations |
| Time-series | Timestamped measurements | Monitoring, IoT |
| Data warehouse | Analytical tables and datasets | Reporting, business intelligence |
| Search database | Indexed documents | Full-text search and log exploration |
| In-memory database | Memory-resident structures | Caching, real-time processing |

Some products support multiple interfaces or models. Evaluate the actual service capabilities rather than relying only on product labels.

# 🗁 Relational vs NoSQL Selection

A primary architectural decision is whether the application requires a relational database or a non-relational database.

| Requirement | Relational database | NoSQL database |
|---|---|---|
| Structured relationships | Strong support | Product-dependent |
| Complex joins | Native SQL support | Often limited or application-managed |
| Flexible document structures | Possible with specialized types | Commonly supported |
| Referential integrity | Commonly supported | Often application-managed |
| Horizontal distribution | Available with varying complexity | Common design characteristic |
| Transaction support | Commonly comprehensive | Product-dependent |
| Access-pattern optimization | Queries and indexes | Often central to data modeling |

Choose a relational database when the application depends on structured relationships, complex queries, constraints, and transactional consistency.

Choose a NoSQL database when its specific data model, scaling behavior, access patterns, and consistency guarantees better match the workload.

Do not select NoSQL simply because an application is expected to grow. Relational databases can also scale significantly.

# 🗁 Identify Application Requirements

Before selecting a database, document the application requirements.

**Functional requirements**

* What information must be stored?
* What relationships exist between records?
* Which operations must be atomic?
* Are complex queries required?
* Does the application require full-text search?
* Is historical data retained?

**Non-functional requirements**

* Expected request volume.
* Read-to-write ratio.
* Latency requirements.
* Availability targets.
* Recovery objectives.
* Data consistency requirements.
* Security and compliance requirements.
* Geographic distribution.
* Budget constraints.

These requirements form the foundation of the database evaluation process.

# 🗁 Understand Data Characteristics

Data characteristics influence the database model.

| Data characteristic | Possible database choice |
|---|---|
| Structured records with relationships | Relational |
| Flexible JSON documents | Document |
| Simple key-based retrieval | Key-value |
| Large distributed datasets with known row-key access | Wide-column |
| Highly connected entities | Graph |
| Timestamped measurements | Time-series |
| Large analytical datasets | Data warehouse |
| Text search and relevance ranking | Search engine |

Consider both current data requirements and expected future changes.

For example, a product catalog may contain optional attributes that differ across product categories. A document database may represent this flexibility naturally, while a relational database can also support it using structured tables and JSON columns.

# 🗁 Workload Analysis

Workload analysis identifies how frequently and how heavily the application uses the database.

Important workload characteristics include:

* Read operations per second.
* Write operations per second.
* Concurrent users.
* Average and peak request sizes.
* Query complexity.
* Transaction frequency.
* Dataset size.
* Data growth rate.
* Peak traffic patterns.
* Batch processing requirements.

A workload should be evaluated using realistic traffic assumptions.

For example:

| Workload | Reads | Writes | Likely consideration |
|---|---|---|---|
| E-commerce catalog | High | Moderate | Read optimization and indexing |
| Payment processing | Moderate | High | Transactions and consistency |
| IoT telemetry | High | Very high | Ingestion throughput and partitioning |
| User sessions | Very high | High | Low-latency key-value access |
| Business reporting | Large scans | Batch ingestion | Analytical processing |

Do not size a database using average traffic alone. Peak traffic and sudden bursts can determine the required capacity.

# 🗁 Query Pattern Evaluation

Query patterns are among the most important database selection criteria.

Document the application's major queries before choosing a database.

Example e-commerce queries:

```sql
SELECT *
FROM orders
WHERE customer_id = 501
ORDER BY created_at DESC;
```

```sql
SELECT status, COUNT(*)
FROM orders
GROUP BY status;
```

```sql
SELECT
    customers.name,
    orders.total
FROM customers
JOIN orders
    ON customers.id = orders.customer_id;
```

A relational database naturally supports these types of queries.

A NoSQL database may require carefully designed partition keys, secondary indexes, denormalized records, or application-side aggregation.

Evaluate the complexity and cost of implementing the required queries in each candidate database.

# 🗁 Transaction and Consistency Requirements

Transaction requirements can eliminate unsuitable database candidates.

Determine whether the application needs:

* Atomic updates across multiple records.
* Consistent reads after writes.
* Isolation between concurrent transactions.
* Conditional updates.
* Optimistic concurrency control.
* Cross-region consistency.
* Exactly-once business effects through idempotent workflows.

For example, transferring money between two accounts requires coordinated balance updates.

A relational database with ACID transactions is often a natural choice.

Some NoSQL databases also provide transactions or conditional operations, but their scope and limitations vary.

# 🗁 Scalability Requirements

Evaluate how the database should handle future workload growth.

**Vertical scaling**

Increase CPU, memory, or storage capacity.

**Horizontal scaling**

Distribute data or workload across multiple nodes, partitions, or replicas.

**Read scaling**

Add read replicas or other read-optimized infrastructure.

**Sharding**

Divide data across multiple database partitions or nodes.

**Serverless scaling**

Use provider-managed capacity adjustment according to workload behavior.

Consider the operational complexity of each approach.

A database that can theoretically scale to a large workload may still require significant application changes, partition-key redesign, or additional infrastructure.

# 🗁 Availability and Reliability

Availability requirements determine how much downtime an application can tolerate.

Consider:

* Single-zone versus multi-zone deployment.
* Automatic failover.
* Replica behavior.
* Regional disaster recovery.
* Backup frequency.
* Point-in-time recovery.
* Maintenance windows.
* Service-level agreements.
* Failure detection and recovery time.

Define recovery objectives before choosing a service.

| Requirement | Question |
|---|---|
| Availability | How much downtime is acceptable? |
| RPO | How much recent data loss is acceptable? |
| RTO | How quickly must service recover? |
| Regional resilience | Must the database survive a regional outage? |
| Backup retention | How long must historical backups remain available? |

High availability and disaster recovery solve different problems. A standby replica may protect against some infrastructure failures, but it does not necessarily protect against accidental deletion or logical corruption.

# 🗁 Performance Requirements

Performance evaluation should consider:

* Query latency.
* Transaction latency.
* Throughput.
* Connection capacity.
* Index performance.
* Replication lag.
* Storage IOPS.
* Cache hit ratio.
* Network latency.
* Contention and locking.

Set measurable performance targets.

For example:

```text
API database read latency:
  p50: below 20 ms
  p95: below 100 ms
  p99: below 250 ms
```

These are example targets, not universal database benchmarks. Actual requirements depend on the application and measurement environment.

Use representative datasets and realistic concurrent workloads when benchmarking candidates.

# 🗁 Security and Compliance

Database security requirements may influence which cloud services and deployment regions are suitable.

Evaluate:

* Encryption at rest.
* Encryption in transit.
* Identity integration.
* Database-level roles.
* Network isolation.
* Private connectivity.
* Audit logging.
* Backup encryption.
* Key management.
* Data residency.
* Regulatory requirements.
* Retention and deletion policies.

Consider whether the provider offers the controls required by the organization's security policies.

Also evaluate the responsibilities that remain with the application team.

# 🗁 Managed Database vs Self-Managed Database

Choosing a database engine and choosing its deployment model are separate decisions.

| Consideration | Managed database | Self-managed database |
|---|---|---|
| Infrastructure maintenance | Provider-managed | Customer-managed |
| Operating system access | Usually restricted | Full control |
| Engine configuration | Service-dependent | Extensive control |
| Backup automation | Commonly available | Customer implements |
| Scaling | Managed options | Customer designs |
| Maintenance flexibility | Provider-defined | Customer-controlled |
| Operational workload | Lower | Higher |
| Custom extensions | Service-dependent | Greater flexibility |

Managed databases are usually preferable when standard database functionality and reduced operational effort are sufficient.

Self-managed databases may be appropriate when specialized extensions, unsupported configurations, operating-system access, or infrastructure-level customization are necessary.

# 🗁 Cloud Provider Comparison

The following table maps common requirements to representative managed services.

| Requirement | AWS | Google Cloud | Azure |
|---|---|---|---|
| Managed PostgreSQL | RDS for PostgreSQL, Aurora PostgreSQL-Compatible | Cloud SQL for PostgreSQL, AlloyDB | Azure Database for PostgreSQL |
| Managed MySQL | RDS for MySQL, Aurora MySQL-Compatible | Cloud SQL for MySQL | Azure Database for MySQL |
| Managed SQL Server | RDS for SQL Server | SQL Server on Compute Engine or partner solutions | Azure SQL Database, Azure SQL Managed Instance |
| Document database | DynamoDB, DocumentDB | Firestore | Cosmos DB |
| Wide-column database | Keyspaces | Bigtable | Cosmos DB Cassandra API |
| Globally distributed relational | Aurora Global Database for supported designs | Spanner | Azure SQL and Cosmos DB options depending on workload |
| Data warehouse | Redshift | BigQuery | Fabric Warehouse, Azure Synapse Analytics |

The table lists representative options, not exact feature equivalents. Compare database engine compatibility, consistency, regional support, networking, and pricing before making a final selection.

# 🗁 Cost Evaluation

Database cost should be evaluated over the entire application lifecycle.

Common cost components include:

* Compute capacity.
* Storage.
* Backup storage.
* I/O operations.
* Data transfer.
* Read replicas.
* Multi-region deployment.
* Licensing.
* Monitoring.
* Support.
* Migration.
* Administration.

A simplified monthly cost model:

\[
C_{total} =
C_{compute} +
C_{storage} +
C_{backup} +
C_{network} +
C_{replicas} +
C_{operations}
\]

The lowest infrastructure price may not produce the lowest total cost of ownership.

A database that requires extensive administration, expensive application workarounds, or frequent performance tuning can become more expensive over time.

# 🗁 Vendor Lock-In and Portability

Vendor lock-in occurs when an application becomes highly dependent on provider-specific database features, APIs, or operational mechanisms.

Examples include:

* Proprietary query APIs.
* Provider-specific data types.
* Custom database extensions.
* Specialized replication mechanisms.
* Cloud-specific authentication.
* Provider-specific indexing behavior.

Ways to improve portability include:

* Prefer standard SQL where practical.
* Use documented migration procedures.
* Keep application data access behind repository or service boundaries.
* Avoid unnecessary provider-specific features.
* Maintain regular export and restore tests.
* Document migration dependencies.

Complete portability is not always desirable. Provider-specific capabilities can provide substantial performance and operational benefits.

The goal is to make vendor dependencies intentional and understood.

# 🗁 Database Selection Decision Process

A structured selection process reduces subjective decisions.

```mermaid id="j1n6qr"
flowchart TD
    A[Define Application Requirements] --> B[Analyze Data Model]
    B --> C[Identify Query Patterns]
    C --> D{Complex Relationships and Transactions?}
    D -->|Yes| E[Evaluate Relational Databases]
    D -->|No| F[Evaluate NoSQL Databases]
    E --> G[Evaluate Performance and Scaling]
    F --> G
    G --> H[Evaluate Availability and Security]
    H --> I[Compare Cost and Operations]
    I --> J[Benchmark Candidates]
    J --> K{Requirements Satisfied?}
    K -->|No| L[Refine Architecture or Candidate]
    L --> J
    K -->|Yes| M[Select Database]
```

A practical process:

1. Document application requirements.
2. Identify entities and relationships.
3. List major access patterns.
4. Determine transaction and consistency requirements.
5. Estimate workload and growth.
6. Define availability and recovery objectives.
7. Identify security and compliance constraints.
8. Shortlist suitable database technologies.
9. Compare managed services.
10. Benchmark realistic workloads.
11. Estimate total cost of ownership.
12. Document the final decision.

# 🗁 Database Decision Matrix

A decision matrix can compare candidate databases using weighted criteria.

Example:

| Criterion | Weight | Candidate A | Candidate B |
|---|---:|---:|---:|
| Data model fit | 20% | 5 | 4 |
| Performance | 20% | 4 | 5 |
| Scalability | 15% | 4 | 5 |
| Availability | 15% | 5 | 4 |
| Security | 10% | 4 | 5 |
| Operational simplicity | 10% | 5 | 3 |
| Cost | 10% | 4 | 4 |

Use a consistent scoring scale, such as 1 to 5.

The weighted score is calculated as:

\[
S = \sum_{i=1}^{n} w_i s_i
\]

Where:

* \(S\) is the total weighted score.
* \(w_i\) is the normalized criterion weight.
* \(s_i\) is the candidate's score for that criterion.

For example, Candidate A:

\[
S_A =
(0.20 \times 5) +
(0.20 \times 4) +
(0.15 \times 4) +
(0.15 \times 5) +
(0.10 \times 4) +
(0.10 \times 5) +
(0.10 \times 4)
\]

\[
S_A = 4.45
\]

Candidate scores are illustrative. A decision matrix supports structured comparison but does not replace technical validation.

# 🗁 Polyglot Persistence

Polyglot persistence is the use of multiple database technologies within one application or distributed system.

For example, an e-commerce platform may use:

* PostgreSQL for orders and payments.
* DynamoDB for high-scale application metadata.
* Redis for caching and temporary state.
* OpenSearch for product search.
* A data warehouse for analytics.

```mermaid id="8g8aj5"
flowchart TB
    A[Application Platform] --> B[Order Service]
    A --> C[Catalog Service]
    A --> D[Search Service]
    A --> E[Analytics Pipeline]
    B --> F[PostgreSQL]
    C --> G[Document or Key-Value Database]
    D --> H[Search Database]
    E --> I[Data Warehouse]
```

Advantages:

* Each workload can use an appropriate data model.
* Specialized databases can improve performance.
* Independent services can scale separately.

Disadvantages:

* More operational complexity.
* Multiple backup and recovery systems.
* Data synchronization challenges.
* Increased monitoring requirements.
* More complicated consistency boundaries.
* Higher total infrastructure costs.

Use polyglot persistence when the benefits justify the additional complexity.

# 🗁 Practical Lab: Select a Database for an Application

Design the database architecture for an e-commerce application.

**Application requirements**

* User registration and authentication.
* Product catalog.
* Shopping carts.
* Order management.
* Payment processing.
* Inventory tracking.
* Product search.
* Business analytics.

**Tasks**

1. Identify the data entities and relationships.
2. Classify each workload as transactional, operational, or analytical.
3. Identify the most important query patterns.
4. Define consistency requirements for orders and inventory.
5. Define expected read and write traffic.
6. Select candidate database services.
7. Evaluate availability and recovery requirements.
8. Compare security and compliance capabilities.
9. Estimate infrastructure and operational costs.
10. Document the final architecture decision.

**Suggested starting architecture**

| Workload | Suggested database category |
|---|---|
| Orders and payments | Relational |
| Product catalog | Relational or document |
| Shopping cart | Key-value or relational |
| Product search | Search engine |
| Analytics | Data warehouse |
| Temporary sessions | Key-value |

These are starting points, not mandatory choices. A simpler architecture using fewer database technologies may be preferable for a smaller application.

**Expected outcome**

A database selection document explaining the chosen technology, alternatives considered, trade-offs, and operational requirements.

# 🗁 Architecture Decision Record

Record the database decision in an Architecture Decision Record (ADR).

Suggested structure:

```markdown
# ADR: Database Selection

### Context

Describe the application requirements and constraints.

### Decision

Document the selected database and deployment model.

### Alternatives Considered

List other candidate databases.

### Rationale

Explain why the selected option satisfies the requirements.

### Consequences

Document benefits, limitations, operational costs, and vendor dependencies.

### Validation

Describe benchmarks, migration tests, and recovery tests.
```

An ADR makes architectural decisions understandable and reviewable as requirements evolve.

# 🗁 Common Database Selection Mistakes

**Choosing based on popularity**

A popular database may not match the workload.

**Choosing based only on scalability**

Scalability does not compensate for unsuitable data modeling or query capabilities.

**Ignoring transaction requirements**

An application may require atomic operations that a candidate database cannot provide conveniently.

**Ignoring operational complexity**

Multiple specialized databases can increase maintenance and monitoring costs.

**Comparing only compute prices**

Backup, storage, data transfer, licensing, and administration also contribute to cost.

**Ignoring migration requirements**

Provider-specific features can make future migrations expensive.

**Skipping realistic benchmarks**

Synthetic benchmarks may not represent production queries, data distributions, or concurrency.

# 🗁 Best Practices

* Start with business and application requirements.
* Document data entities and access patterns.
* Understand transaction and consistency requirements.
* Evaluate workload characteristics and growth.
* Define RPO, RTO, and availability targets.
* Compare managed and self-managed deployment models.
* Evaluate security, compliance, and regional availability.
* Benchmark realistic datasets and query patterns.
* Calculate total cost of ownership.
* Document vendor-specific dependencies.
* Use an ADR to record the decision.
* Reassess database suitability when application requirements change.

# 🗁 Knowledge Check

1. Why is database selection an architectural decision?
2. What are the major categories of cloud databases?
3. When is a relational database a suitable choice?
4. What is the importance of workload analysis?
5. How do query patterns influence NoSQL data modeling?
6. What are RPO and RTO?
7. Why should database benchmarks use realistic workloads?
8. What is total cost of ownership?
9. What is vendor lock-in?
10. What is polyglot persistence?
11. Why can using multiple databases increase operational complexity?
12. What information should be recorded in a database selection ADR?

# 🗁 Key Takeaways

* Database selection should be driven by application requirements and workload characteristics.
* Relational, document, key-value, wide-column, graph, time-series, and analytical databases serve different purposes.
* Data models, query patterns, consistency, and transactions are primary selection criteria.
* Availability, security, scalability, and recovery objectives must be evaluated.
* Total cost includes more than database compute and storage.
* Vendor lock-in and operational complexity should be understood.
* Polyglot persistence can provide workload-specific benefits but increases system complexity.
* Benchmarking and architecture decision records improve selection quality.

# 🗁 Further Reading

* [AWS Database Selection Guide](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/database.html)
* [Google Cloud Database Options](https://cloud.google.com/products/databases)
* [Azure Database Services](https://azure.microsoft.com/products/category/databases/)
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
* [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
* [Microsoft Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
