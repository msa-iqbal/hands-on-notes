# Azure Cosmos DB

Azure Cosmos DB is a globally distributed, fully managed NoSQL database service provided by Microsoft Azure.

It is designed for applications that require low-latency data access, flexible data models, elastic scalability, and high availability across geographic regions.

Azure Cosmos DB supports multiple APIs and data models, allowing developers to build modern applications without managing database infrastructure.

Common use cases include:

* Real-time applications.
* IoT platforms.
* E-commerce systems.
* Gaming applications.
* User profile management.
* Globally distributed SaaS applications.
* Event-driven applications.
* Applications requiring low-latency data access.

# 🗁 What Is Azure Cosmos DB?

Azure Cosmos DB is a Platform as a Service (PaaS) database service.

Microsoft manages the underlying infrastructure, replication, availability, and database service operations.

Developers focus on:

* Data modeling.
* Query design.
* Partitioning.
* Consistency configuration.
* Throughput management.
* Application integration.
* Security and access control.

Unlike a traditional relational database, Cosmos DB is designed around distributed NoSQL data storage.

```mermaid
flowchart TD
    App["Application"]
    SDK["Cosmos DB SDK"]
    Service["Azure Cosmos DB"]
    Partition["Distributed Partitions"]
    Replicas["Replicated Data"]
    Regions["Azure Regions"]

    App --> SDK
    SDK --> Service
    Service --> Partition
    Partition --> Replicas
    Replicas --> Regions
```

# 🗁 Azure Cosmos DB Features

Important capabilities include:

**Global Distribution**

Data can be replicated across multiple Azure regions to support geographically distributed applications.

**Low-Latency Access**

Cosmos DB is designed to provide low-latency data operations for supported workloads.

**Automatic Scaling**

Throughput can be configured and scaled according to application requirements.

**Multiple APIs**

Applications can interact with Cosmos DB using supported APIs, including NoSQL, MongoDB-compatible, Cassandra, Gremlin, and Table APIs.

**Flexible Data Models**

The NoSQL API supports JSON documents with flexible structures.

**Consistency Levels**

Applications can select a consistency model according to their correctness and latency requirements.

**Automatic Indexing**

The NoSQL API automatically indexes properties by default, with configurable indexing policies.

# 🗁 Azure Cosmos DB Account Architecture

A Cosmos DB account is the top-level resource used to manage database service configuration.

For the NoSQL API, the resource hierarchy is:

```mermaid
flowchart TD
    Subscription["Azure Subscription"]
    ResourceGroup["Resource Group"]
    Account["Cosmos DB Account"]
    Database["Database"]
    Container["Container"]
    Items["JSON Items"]

    Subscription --> ResourceGroup
    ResourceGroup --> Account
    Account --> Database
    Database --> Container
    Container --> Items
```

**Cosmos DB Account**

Contains service-level configuration such as API, regional distribution, networking, and consistency settings.

**Database**

Provides a logical organization for containers.

**Container**

Stores items and defines important configuration such as partition keys, indexing policies, and throughput where applicable.

**Items**

Individual JSON documents stored inside a NoSQL API container.

# 🗁 Cosmos DB APIs

Azure Cosmos DB provides several APIs for different application requirements.

| API | Data model | Typical use case |
|---|---|---|
| NoSQL | JSON documents | Modern cloud-native applications |
| MongoDB | MongoDB-compatible document interface | Applications using MongoDB tooling and drivers |
| Cassandra | Wide-column | Cassandra-oriented workloads |
| Gremlin | Graph | Relationship and graph workloads |
| Table | Key-value | Applications using Azure Table-compatible interfaces |

API capabilities, compatibility, and feature availability vary. Selecting an API should be based on application requirements and supported service features.

# 🗁 Azure Cosmos DB for NoSQL

The NoSQL API is designed for storing and querying JSON documents.

Example document:

```json
{
  "id": "user-1001",
  "name": "Muhammad Iqbal",
  "email": "iqbal@example.com",
  "role": "developer",
  "active": true,
  "profile": {
    "country": "Bangladesh",
    "language": "English"
  }
}
```

Documents can contain:

* Strings.
* Numbers.
* Boolean values.
* Arrays.
* Nested objects.
* Null values.

Different documents in the same container can have different properties.

# 🗁 Containers and Items

A container is the primary unit of data storage and partitioning in the Cosmos DB NoSQL API.

A container includes:

* Partition key configuration.
* Indexing policy.
* Unique key policy, when configured.
* Throughput configuration, when provisioned at the container level.
* Conflict resolution configuration for applicable multi-region write scenarios.

Example structure:

```text
Cosmos DB Account
└── Database: ApplicationDB
    ├── Container: Users
    │   ├── Item: user-1001
    │   ├── Item: user-1002
    │   └── Item: user-1003
    └── Container: Orders
        ├── Item: order-1001
        └── Item: order-1002
```

# 🗁 Partitioning

Partitioning distributes data across physical partitions to support scalability.

A partition key determines how items are logically grouped and distributed.

For example, an application may use `/userId` as its partition key.

```json
{
  "id": "order-1001",
  "userId": "user-1001",
  "product": "Laptop",
  "total": 1200
}
```

The partition key value is:

```text
user-1001
```

Items with the same partition key value belong to the same logical partition.

```mermaid
flowchart TD
    Container["Orders Container"]
    Key["Partition Key: /userId"]
    P1["Partition: user-1001"]
    P2["Partition: user-1002"]
    P3["Partition: user-1003"]

    Container --> Key
    Key --> P1
    Key --> P2
    Key --> P3
```

# 🗁 Logical and Physical Partitions

**Logical Partition**

A logical partition contains all items sharing the same partition key value.

**Physical Partition**

A physical partition is an underlying storage and compute unit managed by Cosmos DB.

Multiple logical partitions can be hosted on one physical partition.

Cosmos DB manages the distribution of physical partitions as the container scales.

# 🗁 Choosing a Partition Key

A good partition key is essential for scalability and query performance.

Consider these characteristics:

* High cardinality.
* Even distribution of data.
* Even distribution of request volume.
* Alignment with common query patterns.
* Avoidance of oversized logical partitions.
* Avoidance of hot partitions.

Example candidates:

| Partition key | Suitability |
|---|---|
| `/userId` | Good for user-oriented workloads |
| `/tenantId` | Useful for multi-tenant applications |
| `/country` | May create uneven distribution |
| `/status` | Usually low cardinality |
| `/orderId` | High cardinality but may not support common queries efficiently |

A partition key should reflect both data distribution and application access patterns.

# 🗁 Throughput and Request Units

Cosmos DB uses Request Units (RUs) to measure the resources consumed by database operations.

An RU represents a normalized measure of processing resources used for requests.

Operations consume different amounts of RUs depending on factors such as:

* Item size.
* Query complexity.
* Number of items scanned.
* Index usage.
* Data distribution.
* Operation type.

Examples:

| Operation | RU consumption |
|---|---|
| Point read | Usually low |
| Insert | Depends on item size and indexing |
| Replace | Depends on item size and indexing |
| Delete | Depends on operation and data |
| Cross-partition query | Can be comparatively expensive |
| Complex query | Depends on query execution |

# 🗁 Provisioned Throughput

Provisioned throughput reserves a configured amount of request capacity.

It can be configured at different resource levels depending on the account and database configuration.

**Database-Level Throughput**

Multiple containers share the throughput allocated to their database.

**Container-Level Throughput**

A container receives its own configured throughput.

Example:

```text
Database: ApplicationDB
Provisioned Throughput: 10,000 RU/s

Containers:
    Users
    Orders
    Products

All containers share database-level throughput.
```

Provisioned throughput is suitable for workloads with predictable capacity requirements.

# 🗁 Autoscale Throughput

Autoscale dynamically adjusts throughput within a configured maximum.

For example:

```text
Maximum Throughput: 10,000 RU/s

Workload Demand:
    Low traffic  -> Lower throughput
    Medium traffic -> Increased throughput
    High traffic -> Up to configured maximum
```

Autoscale is useful for applications with variable or unpredictable workloads.

It helps avoid manually adjusting throughput whenever traffic changes.

# 🗁 Serverless Capacity

Cosmos DB serverless is designed for workloads with intermittent or unpredictable usage.

Characteristics include:

* Pay-per-request consumption.
* No manually provisioned RU/s requirement.
* Suitable for low-volume and intermittent workloads.
* Different scalability and feature constraints compared with provisioned throughput.

Serverless is not automatically the most economical option for continuously busy applications. Compare workload patterns and pricing before selecting a capacity model.

# 🗁 Consistency Levels

Distributed databases must balance data consistency, availability, latency, and partition tolerance.

Azure Cosmos DB provides five consistency levels.

| Consistency level | Description |
|---|---|
| Strong | Reads return the most recent committed write according to strong consistency guarantees |
| Bounded Staleness | Reads may lag behind writes within configured limits |
| Session | Provides read-your-writes and related session guarantees |
| Consistent Prefix | Reads never observe writes out of order |
| Eventual | Replicas eventually converge when updates stop |

# 🗁 Strong Consistency

Strong consistency ensures that reads return the latest committed write according to the service's strong consistency guarantees.

It provides the strongest consistency model but can increase latency and reduce availability characteristics compared with weaker models during regional disruptions.

Common use cases:

* Financial records.
* Critical inventory operations.
* Systems requiring strict read-after-write behavior across clients.

# 🗁 Bounded Staleness

Bounded staleness allows reads to lag behind writes within configured time or version bounds.

This provides a middle ground between strong and weaker consistency models.

Common use cases:

* Distributed business applications.
* Systems requiring controlled replication delay.
* Applications where some bounded data staleness is acceptable.

# 🗁 Session Consistency

Session consistency provides guarantees within a client session.

Important characteristics include:

* Read-your-writes consistency.
* Monotonic reads.
* Consistent behavior within the session context.

Common use cases:

* User profiles.
* Shopping carts.
* Interactive applications.
* User-specific application workflows.

Session consistency is a common choice for applications that need predictable behavior without requiring global strong consistency.

# 🗁 Consistent Prefix

Consistent Prefix ensures that reads observe writes in the order they were committed.

For example, if updates are written in this order:

```text
Update A
Update B
Update C
```

A reader may observe:

```text
A
A, B
A, B, C
```

But should not observe:

```text
B
A, C
```

This is useful when ordering matters but the newest write does not need to be immediately visible everywhere.

# 🗁 Eventual Consistency

Eventual consistency allows replicas to temporarily return different values.

When updates stop and replication completes, replicas eventually converge.

Common use cases:

* Social media feeds.
* Product recommendations.
* Analytics data.
* Non-critical distributed application data.

# 🗁 Consistency Level Comparison

```mermaid
flowchart TD
    Strong["Strong"]
    Bounded["Bounded Staleness"]
    Session["Session"]
    Prefix["Consistent Prefix"]
    Eventual["Eventual"]

    Strong --> Bounded
    Bounded --> Session
    Session --> Prefix
    Prefix --> Eventual
```

This diagram represents a conceptual progression from stronger to weaker consistency guarantees, not a literal hierarchy of service configuration or a ranking of application suitability.

# 🗁 Creating an Azure Cosmos DB Account

Azure CLI can create a Cosmos DB account using the NoSQL API.

Create a resource group:

```bash
az group create \
  --name rg-cosmos-lab \
  --location eastus
```

Create a Cosmos DB account:

```bash
az cosmosdb create \
  --name cosmospractice001 \
  --resource-group rg-cosmos-lab \
  --locations regionName=eastus failoverPriority=0 \
  --default-consistency-level Session
```

The account name must be globally unique.

Inspect the account:

```bash
az cosmosdb show \
  --name cosmospractice001 \
  --resource-group rg-cosmos-lab \
  --output table
```

# 🗁 Creating a Database

Create a NoSQL database:

```bash
az cosmosdb sql database create \
  --account-name cosmospractice001 \
  --resource-group rg-cosmos-lab \
  --name ApplicationDB
```

List databases:

```bash
az cosmosdb sql database list \
  --account-name cosmospractice001 \
  --resource-group rg-cosmos-lab \
  --output table
```

# 🗁 Creating a Container

Create a container with `/userId` as the partition key.

```bash
az cosmosdb sql container create \
  --account-name cosmospractice001 \
  --resource-group rg-cosmos-lab \
  --database-name ApplicationDB \
  --name Users \
  --partition-key-path "/userId" \
  --throughput 400
```

The throughput setting is an example provisioned capacity. Availability and minimum throughput requirements depend on the account configuration and service rules.

# 🗁 Inserting Documents

Documents can be inserted using Cosmos DB SDKs, REST APIs, or supported development tools.

Example document:

```json
{
  "id": "user-1001",
  "userId": "user-1001",
  "name": "Muhammad Iqbal",
  "email": "iqbal@example.com",
  "role": "developer",
  "active": true
}
```

The `id` property uniquely identifies an item within its logical partition.

The partition key value must match the configured partition key path.

# 🗁 Querying Documents

Cosmos DB for NoSQL supports a SQL-like query language.

Example:

```sql
SELECT *
FROM c
WHERE c.active = true
```

Select specific properties:

```sql
SELECT
    c.id,
    c.name,
    c.email
FROM c
WHERE c.role = "developer"
```

Filter by partition key:

```sql
SELECT *
FROM c
WHERE c.userId = "user-1001"
```

Queries can be scoped to a partition or executed across multiple partitions depending on the query and request configuration.

# 🗁 Point Reads

A point read retrieves an item using its unique identifier and partition key.

It is generally more efficient than executing a query when both values are already known.

Conceptual example:

```text
Container: Users
Item ID: user-1001
Partition Key: user-1001

Point Read:
    Read item directly using ID and partition key.
```

A point read is particularly useful for APIs that retrieve records by a known resource identifier.

# 🗁 Indexing

Cosmos DB for NoSQL automatically indexes item properties by default.

Indexing supports efficient query execution without requiring developers to create traditional database indexes manually.

Indexing policies can be customized to:

* Include selected properties.
* Exclude unnecessary properties.
* Reduce indexing overhead.
* Optimize query workloads.

Example indexing policy:

```json
{
  "indexingMode": "consistent",
  "automatic": true,
  "includedPaths": [
    {
      "path": "/*"
    }
  ],
  "excludedPaths": [
    {
      "path": "/largePayload/*"
    }
  ]
}
```

Excluding unused properties can reduce write overhead and index storage, but queries that depend on excluded properties may require additional consideration.

# 🗁 Change Feed

The Cosmos DB change feed provides an ordered stream of changes to items in a container.

It can be used to build event-driven application architectures.

Common use cases:

* Synchronizing data between services.
* Updating search indexes.
* Triggering background processing.
* Building materialized views.
* Processing application events.

```mermaid
flowchart TD
    App["Application"]
    Container["Cosmos DB Container"]
    Feed["Change Feed"]
    Function["Azure Function"]
    Service["Downstream Service"]

    App --> Container
    Container --> Feed
    Feed --> Function
    Function --> Service
```

The change feed processor library helps applications consume changes across multiple workers.

# 🗁 Global Distribution

Cosmos DB can replicate data across multiple Azure regions.

Regional distribution can improve application availability and provide geographically closer data access.

A multi-region architecture may look like this:

```mermaid
flowchart TD
    App1["Application - Asia"]
    App2["Application - Europe"]
    App3["Application - North America"]

    Region1["Cosmos DB Region - Asia"]
    Region2["Cosmos DB Region - Europe"]
    Region3["Cosmos DB Region - North America"]

    App1 --> Region1
    App2 --> Region2
    App3 --> Region3

    Region1 <-->|Replication| Region2
    Region2 <-->|Replication| Region3
    Region1 <-->|Replication| Region3
```

Regional replication, read availability, and write configuration depend on the account's selected capabilities.

# 🗁 Multi-Region Writes

Multi-region writes allow applications to write to multiple configured regions.

This can reduce write latency for geographically distributed applications.

Important considerations include:

* Conflict resolution.
* Regional availability.
* Application retry behavior.
* Data consistency requirements.
* Partition key design.

When concurrent writes target the same item, conflict resolution behavior determines how the final state is selected or handled.

# 🗁 Conflict Resolution

Distributed applications can generate conflicting updates when multiple regions modify the same item.

Cosmos DB provides conflict resolution mechanisms for applicable multi-region write configurations.

Common approaches include:

* Last-write-wins conflict resolution.
* Custom conflict resolution using supported stored procedures.

Application data models should be designed to minimize conflicts where possible.

# 🗁 Security and Access Control

Cosmos DB provides multiple security mechanisms.

**Microsoft Entra Authentication**

Supports identity-based authentication for authorized users and applications.

**Role-Based Access Control**

Provides data-plane permissions through supported role assignments.

**Resource Tokens**

Can provide scoped access to selected resources.

**Network Security**

Supports network access controls, including private endpoints and firewall configuration.

**Encryption**

Cosmos DB encrypts data at rest and supports encrypted communication in transit.

# 🗁 Connection Methods

Applications can connect to Cosmos DB using:

* Azure SDKs.
* REST APIs.
* Supported MongoDB drivers for the MongoDB API.
* Supported client tools.
* Azure Portal data explorer.

Common SDK ecosystems include:

| Language | SDK |
|---|---|
| .NET | Azure Cosmos DB .NET SDK |
| Java | Azure Cosmos DB Java SDK |
| JavaScript / TypeScript | Azure Cosmos DB JavaScript SDK |
| Python | Azure Cosmos DB Python SDK |
| Go | Azure Cosmos DB Go SDK |

# 🗁 Node.js Integration

Install the Cosmos DB SDK:

```bash
npm install @azure/cosmos
```

Create a client:

```javascript
const { CosmosClient } = require("@azure/cosmos");

const client = new CosmosClient({
    endpoint: process.env.COSMOS_ENDPOINT,
    key: process.env.COSMOS_KEY
});

module.exports = client;
```

Create a database and container:

```javascript
const client = require("./cosmos-client");

async function initializeDatabase() {
    const { database } = await client.databases.createIfNotExists({
        id: "ApplicationDB"
    });

    const { container } = await database.containers.createIfNotExists({
        id: "Users",
        partitionKey: {
            paths: ["/userId"]
        }
    });

    return container;
}

module.exports = initializeDatabase;
```

Insert a document:

```javascript
async function createUser(container, user) {
    const { resource } = await container.items.create(user);

    return resource;
}
```

Query documents:

```javascript
async function getActiveUsers(container) {
    const querySpec = {
        query: "SELECT * FROM c WHERE c.active = @active",
        parameters: [
            {
                name: "@active",
                value: true
            }
        ]
    };

    const { resources } = await container.items
        .query(querySpec)
        .fetchAll();

    return resources;
}
```

For production applications, use managed identity or another supported secure credential mechanism instead of embedding account keys in source code.

# 🗁 Monitoring and Diagnostics

Azure Monitor provides monitoring capabilities for Cosmos DB.

Important metrics include:

* Total request units consumed.
* Normalized RU consumption.
* Request count.
* Throttled requests.
* Server-side latency.
* Availability.
* Data usage.
* Physical partition distribution.

A common operational issue is HTTP status code `429`, which indicates that a request has been rate-limited because available throughput has been exceeded.

SDKs generally include retry behavior for throttled requests, subject to configured retry policies and service responses.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Request returns 429 | Throughput limit exceeded | Review RU consumption and partition distribution |
| High query latency | Cross-partition query or inefficient filtering | Review query metrics and partition key usage |
| Hot partition | Uneven request distribution | Review partition key cardinality and workload |
| Authentication failure | Invalid credentials or role assignment | Verify identity and data-plane permissions |
| Item not found | Incorrect ID or partition key | Check both values |
| Unexpected consistency | Consistency configuration or session context | Inspect account and client settings |
| High RU consumption | Large scans or expensive indexing | Review query execution and indexing policy |
| Regional connectivity issue | Network or regional availability problem | Inspect regional configuration and connectivity |
| Duplicate processing | Application retry or change feed handling | Make downstream processing idempotent |

# 🗁 Best Practices

* Choose partition keys based on access patterns and workload distribution.
* Avoid low-cardinality partition keys where they can create hot partitions.
* Prefer point reads when both item ID and partition key are known.
* Use parameterized queries.
* Monitor RU consumption.
* Review indexing policies for large or frequently updated documents.
* Select consistency levels according to application requirements.
* Use autoscale for suitable variable workloads.
* Use private endpoints for private network access where appropriate.
* Prefer managed identity for supported application authentication.
* Design change feed consumers to handle retries and duplicate processing.
* Test regional failover and recovery procedures.
* Keep document structures aligned with application query patterns.

# 🗁 Practical Lab

**Objective:** Create an Azure Cosmos DB NoSQL account, database, and container, then insert and query JSON documents using Node.js.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-cosmos-practice \
  --location eastus
```

**Step 2: Create a Cosmos DB account**

```bash
az cosmosdb create \
  --name cosmoslabpractice001 \
  --resource-group rg-cosmos-practice \
  --locations regionName=eastus failoverPriority=0 \
  --default-consistency-level Session
```

**Step 3: Create a database**

```bash
az cosmosdb sql database create \
  --account-name cosmoslabpractice001 \
  --resource-group rg-cosmos-practice \
  --name PracticeDB
```

**Step 4: Create a container**

```bash
az cosmosdb sql container create \
  --account-name cosmoslabpractice001 \
  --resource-group rg-cosmos-practice \
  --database-name PracticeDB \
  --name Users \
  --partition-key-path "/userId" \
  --throughput 400
```

**Step 5: Retrieve account credentials**

For this learning lab, retrieve the account endpoint and key:

```bash
az cosmosdb show \
  --name cosmoslabpractice001 \
  --resource-group rg-cosmos-practice \
  --query documentEndpoint \
  --output tsv
```

```bash
az cosmosdb keys list \
  --name cosmoslabpractice001 \
  --resource-group rg-cosmos-practice \
  --type keys \
  --query primaryMasterKey \
  --output tsv
```

Keep the returned key out of source control and do not expose it in application logs.

**Step 6: Create a Node.js project**

```bash
mkdir cosmos-practice
cd cosmos-practice

npm init -y
npm install @azure/cosmos dotenv
```

**Step 7: Configure environment variables**

Create `.env`:

```env
COSMOS_ENDPOINT=https://cosmoslabpractice001.documents.azure.com:443/
COSMOS_KEY=YOUR_COSMOS_ACCOUNT_KEY
```

Add `.env` to `.gitignore`.

**Step 8: Create a client**

Create `cosmos.js`:

```javascript
require("dotenv").config();

const { CosmosClient } = require("@azure/cosmos");

const client = new CosmosClient({
    endpoint: process.env.COSMOS_ENDPOINT,
    key: process.env.COSMOS_KEY
});

module.exports = client;
```

**Step 9: Insert and query documents**

Create `index.js`:

```javascript
const client = require("./cosmos");

async function main() {
    const { database } = await client.databases.createIfNotExists({
        id: "PracticeDB"
    });

    const { container } = await database.containers.createIfNotExists({
        id: "Users",
        partitionKey: {
            paths: ["/userId"]
        },
        throughput: 400
    });

    const user = {
        id: "user-1001",
        userId: "user-1001",
        name: "Muhammad Iqbal",
        email: "iqbal@example.com",
        role: "developer",
        active: true
    };

    await container.items.upsert(user);

    const query = {
        query: "SELECT * FROM c WHERE c.active = @active",
        parameters: [
            {
                name: "@active",
                value: true
            }
        ]
    };

    const { resources } = await container.items
        .query(query)
        .fetchAll();

    console.log(resources);
}

main().catch(console.error);
```

The example uses `upsert` so repeated executions update the same item rather than creating duplicate items with the same ID and partition key.

**Step 10: Run the application**

```bash
node index.js
```

**Step 11: Verify the data**

Open the Azure Portal and navigate to:

```text
Azure Cosmos DB
    → cosmoslabpractice001
        → Data Explorer
            → PracticeDB
                → Users
```

Inspect the inserted JSON document.

**Step 12: Clean up**

```bash
az group delete \
  --name rg-cosmos-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is Azure Cosmos DB?
2. Why is Cosmos DB classified as a NoSQL database service?
3. What is the difference between a Cosmos DB account, database, container, and item?
4. What APIs does Azure Cosmos DB support?
5. What is a partition key?
6. What is the difference between logical and physical partitions?
7. Why can a poor partition key create a hot partition?
8. What is a Request Unit?
9. What is the difference between provisioned throughput and autoscale?
10. When is serverless capacity useful?
11. What are the five Cosmos DB consistency levels?
12. What is session consistency?
13. What is bounded staleness?
14. What is the purpose of the change feed?
15. How does global distribution improve application availability?
16. What is multi-region write capability?
17. How does conflict resolution work?
18. Why are point reads generally preferable when the item ID and partition key are known?
19. What does HTTP status code 429 indicate?
20. How can managed identity improve Cosmos DB security?

# 🗁 Official Documentation

* [Introduction to Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/introduction)
* [Azure Cosmos DB for NoSQL](https://learn.microsoft.com/azure/cosmos-db/nosql/overview)
* [Partitioning and Horizontal Scaling](https://learn.microsoft.com/azure/cosmos-db/partitioning-overview)
* [Request Units](https://learn.microsoft.com/azure/cosmos-db/request-units)
* [Provisioned Throughput](https://learn.microsoft.com/azure/cosmos-db/set-throughput)
* [Autoscale Throughput](https://learn.microsoft.com/azure/cosmos-db/provision-throughput-autoscale)
* [Consistency Levels](https://learn.microsoft.com/azure/cosmos-db/consistency-levels)
* [Global Distribution](https://learn.microsoft.com/azure/cosmos-db/distribute-data-globally)
* [Change Feed](https://learn.microsoft.com/azure/cosmos-db/change-feed)
* [Indexing Policies](https://learn.microsoft.com/azure/cosmos-db/index-policy)
* [Azure Cosmos DB Security](https://learn.microsoft.com/azure/cosmos-db/database-security)
* [Node.js SDK](https://learn.microsoft.com/azure/cosmos-db/nosql/quickstart-nodejs)
