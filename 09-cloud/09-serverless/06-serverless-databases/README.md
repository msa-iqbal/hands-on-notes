# Serverless Databases

Serverless databases provide data storage and database capabilities without requiring developers to provision, configure, patch, or manage database servers directly. The cloud provider manages much of the underlying infrastructure, allowing applications to access data through APIs, database drivers, or managed service integrations.

Serverless databases commonly support automatic scaling, usage-based pricing, managed availability, and simplified operational management. They are particularly useful for event-driven applications, microservices, APIs, and workloads with variable or unpredictable traffic.

This section explores how serverless databases work, how applications interact with them, and how to select and operate them effectively.

# 🗁 Learning Objectives

By completing this section, you will understand:

* What serverless databases are and how they differ from traditional databases.
* How serverless database architectures work.
* The differences between relational and NoSQL serverless databases.
* How automatic scaling and capacity management operate.
* How applications connect to serverless databases.
* How to manage connections and concurrency.
* How serverless database pricing models work.
* How to design reliable, secure, and scalable data access.
* How to select an appropriate serverless database for an application.

# 🗁 Section Structure

This directory contains the following learning material:

```text
06-serverless-databases/
├── README.md
└── 01-serverless-data.md
```

# 🗁 Core Concepts

**Serverless database:** A managed database service that abstracts much of the infrastructure administration and provides database capacity through a managed service interface.

**On-demand capacity:** Database resources are allocated or scaled according to workload demand, depending on the service's capacity model.

**Automatic scaling:** The database adjusts supported resources or throughput based on demand and configured limits.

**Connection management:** The process of establishing, reusing, limiting, and releasing database connections to prevent resource exhaustion.

**Usage-based pricing:** Charges are based on consumption metrics such as requests, storage, throughput, compute capacity, or execution duration.

**Managed availability:** The provider handles infrastructure-level availability mechanisms, although application-level resilience remains the application's responsibility.

# 🗁 Serverless Database Architecture

A typical serverless application accesses a managed database through an application function or service.

```mermaid
flowchart TD
    A["Client Application"] --> B["API Gateway"]
    B --> C["Serverless Function"]
    C --> D["Database Access Layer"]
    D --> E["Serverless Database"]
    E --> F["Managed Storage"]
    C --> G["Logging and Monitoring"]
    E --> G
```

The application sends a request through an API endpoint. A serverless function processes the request and communicates with the database through an appropriate driver, API, or managed integration.

The database service manages its underlying infrastructure according to its service model.

# 🗁 Database Categories

Serverless database offerings generally include several data models:

| Category | Description | Typical Use Cases |
|---|---|---|
| Relational | Structured data with tables and SQL | Transactions and business applications |
| Document | Flexible document-oriented storage | Catalogs, profiles, and content |
| Key-value | Data organized around unique keys | Sessions, caching, and preferences |
| Wide-column | Distributed data organized into column families | Large-scale distributed workloads |
| Graph | Data represented through nodes and relationships | Recommendation and relationship analysis |
| Time-series | Data optimized for time-stamped records | Monitoring and telemetry |

Not every category has the same serverless capabilities. Availability, scaling behavior, consistency guarantees, and pricing depend on the specific database product.

# 🗁 Serverless Database Characteristics

* Managed infrastructure and database operations.
* Automatic or configurable capacity scaling.
* Consumption-based or capacity-based billing.
* Managed backups and recovery capabilities, depending on the service.
* Integration with cloud identity and access management.
* Support for application APIs and database connectivity.
* Distributed availability options.
* Service-specific throughput and connection limits.

# 🗁 Serverless Database Design Considerations

When designing an application around a serverless database, consider:

* **Data model:** Select a relational or non-relational model based on application requirements.
* **Access patterns:** Design schemas and indexes around expected queries.
* **Connections:** Avoid creating excessive database connections during function scaling.
* **Concurrency:** Control simultaneous requests to protect database capacity.
* **Consistency:** Understand the consistency guarantees provided by the database.
* **Transactions:** Verify transaction scope and limitations.
* **Latency:** Consider network distance, connection establishment, and query execution.
* **Scaling:** Understand how database capacity responds to sudden traffic increases.
* **Cost:** Evaluate request volume, storage, compute, throughput, and data transfer charges.
* **Security:** Apply least-privilege permissions, encryption, and secure secret management.
* **Recovery:** Understand backup retention, point-in-time recovery, and restoration procedures.

# 🗁 Serverless Databases and Application Functions

Serverless functions can create database connections for individual invocations or reuse connections when their execution environments remain available.

However, function scaling can create a large number of concurrent database connections. This can exhaust connection limits or overload the database.

Common approaches include:

* Reusing database clients where the runtime supports safe reuse.
* Using connection pooling or managed connection proxies.
* Applying concurrency limits.
* Using short-lived connections when appropriate.
* Implementing request timeouts.
* Buffering workloads through queues.
* Monitoring active connections and query performance.

Connection reuse must not be treated as a guarantee that an execution environment or connection will remain available.

# 🗁 Common Cloud Database Services

Examples of managed database services with serverless or on-demand capabilities include:

| Provider | Service | Database Model |
|---|---|---|
| AWS | Amazon Aurora Serverless | Relational |
| AWS | Amazon DynamoDB | Key-value and document |
| Azure | Azure Cosmos DB serverless | NoSQL |
| Google Cloud | Firestore | Document |
| Google Cloud | BigQuery on-demand | Analytical data warehouse |
| Multiple providers | Managed PostgreSQL offerings | Relational |

Service capabilities and deployment models differ. A managed database is not automatically serverless; verify its actual capacity and pricing model.

# 🗁 Prerequisites

Before studying this section, you should understand:

* Database fundamentals.
* SQL and relational database concepts.
* NoSQL database concepts.
* Basic cloud computing architecture.
* Serverless functions and API gateways.
* Database connections and transactions.
* Authentication and authorization fundamentals.

# 🗁 Practical Learning Path

1. Understand serverless database fundamentals.
2. Compare serverless and provisioned database models.
3. Explore relational and NoSQL serverless services.
4. Connect a serverless function to a managed database.
5. Implement safe connection management.
6. Test concurrent database requests.
7. Evaluate scaling behavior and costs.
8. Apply security, monitoring, backup, and recovery practices.

# 🗁 Expected Outcome

After completing this section, you should be able to explain serverless database architectures, identify suitable database services, connect serverless applications to managed databases, and design data access patterns that account for scalability, concurrency, security, reliability, and cost.
