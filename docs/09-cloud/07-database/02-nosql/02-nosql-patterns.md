# NoSQL Database Patterns

NoSQL database patterns are architectural and data-modeling techniques used to build scalable, reliable, and efficient applications on non-relational databases.

Unlike relational database design, which often begins with entities, relationships, and normalization, NoSQL design typically begins with application access patterns.

The central question is:

**How will the application read, write, update, and distribute its data?**

A suitable NoSQL pattern can reduce database requests, improve latency, distribute workload, and simplify application architecture.

This document explores common patterns for document, key-value, and wide-column databases, along with practical implementation considerations.

# 🗁 Access Pattern-Driven Design

Access patterns describe how an application interacts with stored data.

Consider an e-commerce application:

| Access pattern | Example |
|---|---|
| Get user | Retrieve a user by ID |
| Get product | Retrieve product details |
| List user orders | Retrieve orders for a customer |
| Find orders by status | Retrieve pending orders |
| Get recent activity | Retrieve the latest user events |
| Update inventory | Decrease available stock |
| Get product catalog | Retrieve products by category |

These requirements should be identified before designing the database structure.

A relational database may use joins to retrieve related entities. A NoSQL database may instead store duplicated data, embed related records, or maintain separate access-oriented indexes.

# 🗁 Denormalization Pattern

Denormalization stores duplicated or precomputed information to optimize common read operations.

For example, an order may contain a snapshot of the customer's name and shipping address.

```json
{
  "orderId": "order-1001",
  "userId": "user-501",
  "customer": {
    "name": "Alex",
    "shippingAddress": "Dhaka, Bangladesh"
  },
  "total": 250.00,
  "status": "pending"
}
```

The order can be displayed without retrieving the customer document separately.

**Advantages**

* Fewer database requests.
* Reduced application-side joins.
* Faster read operations.
* Self-contained records for common queries.

**Disadvantages**

* Duplicated information.
* More complicated updates.
* Potential data inconsistency.
* Increased storage consumption.

Use denormalization when read performance and predictable access patterns justify the additional write complexity.

# 🗁 Embedding Pattern

Embedding stores related information inside a parent document.

For example, a user profile may contain a small set of preferences:

```json
{
  "userId": "user-501",
  "name": "Alex",
  "preferences": {
    "theme": "dark",
    "language": "en",
    "notifications": true
  }
}
```

Embedding works well when:

* Related information is frequently retrieved together.
* The embedded data has a bounded size.
* The child data belongs to the parent.
* Updates can be handled within the database's supported atomicity boundaries.

Avoid embedding unbounded collections such as years of transaction history or millions of activity records.

# 🗁 Referencing Pattern

Referencing stores related records separately and connects them through identifiers.

Example:

```json
{
  "userId": "user-501",
  "name": "Alex"
}
```

```json
{
  "orderId": "order-1001",
  "userId": "user-501",
  "total": 250.00
}
```

The application retrieves the related records using their identifiers.

Referencing is useful when:

* Related data grows independently.
* Records are shared by multiple entities.
* Data is frequently updated independently.
* Embedded documents would become too large.
* Different access patterns require separate storage.

The trade-off is that retrieving related information may require additional database requests or application-side aggregation.

# 🗁 Aggregate Pattern

An aggregate is a group of related data treated as a logical unit for reading or modification.

For example, an order may contain:

* Order information.
* Line items.
* Pricing details.
* Shipping information.
* Payment status.

A document database may store these related fields in one document.

```json
{
  "orderId": "order-1001",
  "status": "confirmed",
  "items": [
    {
      "productId": "product-10",
      "quantity": 2,
      "unitPrice": 50
    },
    {
      "productId": "product-20",
      "quantity": 1,
      "unitPrice": 100
    }
  ],
  "total": 200,
  "shipping": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

The aggregate provides a convenient boundary for application operations.

However, aggregate boundaries should reflect actual consistency and update requirements. A very large aggregate can create contention and inefficient writes.

# 🗁 Single-Table Design Pattern

Single-table design stores multiple logical entity types in one database table or collection.

This approach is especially common in DynamoDB applications.

Instead of creating separate tables for users, orders, and products, a single table can use carefully designed partition and sort keys.

Example:

| PK | SK | Entity | Data |
|---|---|---|---|
| USER#501 | PROFILE | User | User profile |
| USER#501 | ORDER#1001 | Order | Order details |
| USER#501 | ORDER#1002 | Order | Order details |
| PRODUCT#10 | DETAILS | Product | Product details |

The partition key groups related items, while the sort key distinguishes item types and supports ordered queries.

Example item:

```json
{
  "PK": "USER#501",
  "SK": "ORDER#1001",
  "entityType": "ORDER",
  "status": "confirmed",
  "total": 200
}
```

**Advantages**

* Efficient partition-key-based queries.
* Fewer tables to manage.
* Related records can be retrieved together.
* Supports access-pattern-oriented data modeling.

**Disadvantages**

* Requires careful key design.
* Data models can be harder to understand.
* New access patterns may require index changes.
* Entity types share table-level capacity and operational constraints.

Single-table design is not mandatory for every DynamoDB application. Multiple tables may be simpler when entities have independent lifecycles or different operational requirements.

# 🗁 Composite Key Pattern

A composite key combines multiple values into one key.

For example:

```text
PK = TENANT#100
SK = ORDER#2026-12-01#ORDER-5001
```

Composite keys can represent:

* Tenant identifiers.
* Entity types.
* Dates.
* Categories.
* Statuses.
* Sequential or sortable identifiers.

A composite key enables queries using known key prefixes or ranges, depending on the database's query capabilities.

Choose a consistent delimiter and encoding strategy. Ensure values cannot create ambiguous key boundaries.

# 🗁 Secondary Index Pattern

Secondary indexes support queries that cannot be efficiently served by the primary key.

For example, an application may need to retrieve orders by user ID and also find orders by status.

A secondary index can represent an alternative access path:

```text
Primary key:
PK = USER#501
SK = ORDER#1001

Secondary index:
GSI1PK = STATUS#PENDING
GSI1SK = 2026-12-01#ORDER#1001
```

The exact index design depends on the database service.

Important considerations:

* Indexes consume storage.
* Index updates may increase write costs.
* Some indexes are maintained asynchronously.
* Queries may have different consistency guarantees.
* Sparse indexes can omit records without indexed attributes.

Design indexes around known queries rather than creating an index for every field.

# 🗁 Materialized View Pattern

A materialized view stores precomputed data for a specific query or reporting requirement.

For example, an order service may maintain a customer summary:

```json
{
  "userId": "user-501",
  "totalOrders": 18,
  "completedOrders": 15,
  "pendingOrders": 3,
  "totalSpent": 4250
}
```

The application can retrieve the summary without scanning all orders.

A materialized view can be maintained through:

* Application-level updates.
* Database change streams.
* Event-driven processing.
* Scheduled aggregation jobs.
* Stream-processing systems.

The main challenge is keeping the view synchronized with the source records.

Define whether the application can tolerate temporary inconsistency and how failed updates will be recovered.

# 🗁 Write-Through Pattern

In a write-through design, the application updates the primary data store and its associated derived data as part of the write workflow.

For example:

```mermaid
flowchart TD
    A[Application Write] --> B[Primary Database]
    B --> C[Update Derived Data]
    C --> D[Return Result]
```

This approach can keep frequently accessed data relatively current.

However, updating multiple independent systems does not automatically create an atomic transaction. A failure between operations may leave the systems inconsistent.

Use transactions where supported, or adopt an explicit recovery mechanism such as an outbox pattern.

# 🗁 Write-Behind Pattern

In a write-behind design, the application accepts a write and updates secondary systems asynchronously.

```mermaid
flowchart TD
    A[Application] --> B[Primary Database]
    B --> C[Event or Message]
    C --> D[Background Worker]
    D --> E[Secondary Store]
```

Advantages:

* Lower synchronous write latency.
* Reduced coupling between services.
* Better support for asynchronous processing.

Challenges:

* Eventual consistency.
* Duplicate message delivery.
* Processing delays.
* Retry and dead-letter handling.
* Recovery after worker failures.

Use idempotent consumers and durable event delivery mechanisms.

# 🗁 Time-Series Data Pattern

Time-series workloads store measurements or events associated with timestamps.

Examples include:

* IoT sensor readings.
* Application metrics.
* Financial market events.
* Infrastructure telemetry.
* Device activity logs.

A conceptual record:

```json
{
  "deviceId": "device-1001",
  "timestamp": "2026-12-01T10:30:00Z",
  "temperature": 28.5,
  "humidity": 65
}
```

A useful partition strategy may combine a device identifier with a time bucket.

```text
device-1001#2026-12
```

Time bucketing can distribute records and make retention management easier.

However, avoid partition keys that cause all current writes to concentrate on a single partition.

# 🗁 TTL and Data Expiration Pattern

Time to Live (TTL) allows records to expire after a specified time.

It is useful for:

* Temporary sessions.
* Verification tokens.
* Short-lived cache entries.
* Temporary application state.
* Expiring event records.

Example:

```json
{
  "sessionId": "session-501",
  "userId": "user-1001",
  "expiresAt": 1796121000
}
```

Some database services use an epoch timestamp attribute to determine expiration.

TTL deletion is generally asynchronous. Applications should not depend on an expired record being physically deleted at the exact expiration second.

For security-sensitive tokens, validate expiration in application logic as well.

# 🗁 Idempotency Pattern

An idempotent operation can be repeated without causing unintended duplicate effects.

This is important when clients retry requests after network failures or uncertain responses.

For example, a payment request may include an idempotency key:

```json
{
  "idempotencyKey": "payment-request-501",
  "orderId": "order-1001",
  "amount": 250
}
```

The application stores the key and operation result.

When the same request arrives again, the system returns the previously recorded result rather than processing the payment twice.

A robust implementation should:

1. Generate a unique idempotency key.
2. Store the key with a defined uniqueness boundary.
3. Atomically coordinate key registration and operation state where possible.
4. Return the original result for duplicate requests.
5. Define key expiration and retry behavior.

Idempotency is especially important for distributed workflows involving payments, orders, and inventory.

# 🗁 Counter Pattern

The counter pattern tracks frequently changing numeric values.

Examples include:

* Page views.
* Likes.
* Download counts.
* Event totals.
* Inventory quantities.

A simple counter:

```json
{
  "productId": "product-100",
  "viewCount": 1250
}
```

Use atomic increment operations where supported.

For extremely high write volumes, a single counter can become a hot key. Distributed counters or sharded counters can distribute updates across multiple records.

The application can periodically aggregate the distributed values.

# 🗁 Leaderboard Pattern

A leaderboard stores ranked entities based on a score.

Example:

| Player | Score |
|---|---:|
| Player A | 950 |
| Player B | 875 |
| Player C | 820 |

A sorted-set data structure in a key-value database or an indexed score attribute in another database can support ranking queries.

Consider:

* Score updates.
* Tie-breaking rules.
* Ranking consistency.
* Pagination.
* High-frequency updates.
* Global versus regional leaderboards.

A leaderboard should define whether rankings must be immediately consistent or can tolerate delayed updates.

# 🗁 Adjacency List Pattern

An adjacency list represents relationships by storing identifiers that connect related entities.

It is useful for:

* Social relationships.
* Organizational hierarchies.
* Product associations.
* Dependency graphs.
* Recommendation systems.

Example:

```json
{
  "userId": "user-501",
  "follows": [
    "user-502",
    "user-503",
    "user-504"
  ]
}
```

For large or frequently changing relationship sets, store relationships as separate records rather than embedding an unbounded array.

Graph databases provide more specialized query and traversal capabilities when relationships are central to the workload.

# 🗁 Outbox Pattern

The outbox pattern helps coordinate database changes with event publication.

Without an outbox, an application might update a database successfully but fail before publishing the corresponding event.

The outbox stores the business update and event record in the same database transaction when supported.

```mermaid
flowchart TD
    A[Application Command] --> B[Database Transaction]
    B --> C[Update Business Record]
    B --> D[Insert Outbox Event]
    D --> E[Outbox Publisher]
    E --> F[Message Broker]
    F --> G[Consumer Service]
```

The publisher reads pending events and delivers them to a message broker.

Important implementation details:

* Use a unique event identifier.
* Mark successfully published events.
* Retry transient failures.
* Make consumers idempotent.
* Monitor events that remain pending.
* Define an outbox cleanup policy.

The outbox pattern provides reliable event coordination, but it does not guarantee exactly-once delivery across independent systems.

# 🗁 Saga Pattern

The saga pattern coordinates a business transaction across multiple services without requiring one global database transaction.

For example, an order workflow may involve:

1. Creating an order.
2. Reserving inventory.
3. Processing payment.
4. Scheduling shipment.

If payment fails after inventory reservation, a compensating action may release the reserved inventory.

```mermaid
flowchart TD
    A[Create Order] --> B[Reserve Inventory]
    B --> C[Process Payment]
    C --> D[Schedule Shipment]
    C -->|Failure| E[Release Inventory]
    E --> F[Cancel Order]
```

Sagas can be implemented through choreography, where services react to events, or orchestration, where a coordinator controls the workflow.

Every step should define:

* Success conditions.
* Failure conditions.
* Retry behavior.
* Compensation behavior.
* Timeout handling.
* Idempotency requirements.

# 🗁 Choosing the Right Pattern

| Requirement | Suitable pattern |
|---|---|
| Retrieve related data together | Embedding |
| Independently growing records | Referencing |
| Reduce repeated reads | Denormalization |
| Multiple entity types in one DynamoDB table | Single-table design |
| Alternative query access paths | Secondary indexes |
| Fast dashboard summaries | Materialized views |
| Large timestamped datasets | Time-series pattern |
| Temporary records | TTL |
| Safe request retries | Idempotency |
| High-frequency numeric updates | Counter |
| Ranked records | Leaderboard |
| Reliable event publication | Outbox |
| Multi-service business workflows | Saga |

Patterns can be combined. For example, an e-commerce application may use denormalized order documents, secondary indexes, idempotency keys, and the outbox pattern.

# 🗁 Practical Lab: Design an E-Commerce NoSQL Architecture

Design a NoSQL data model for an e-commerce platform.

**Requirements**

* Store users and products.
* Allow users to create orders.
* Retrieve orders by user.
* Find pending orders.
* Track product inventory.
* Prevent duplicate order creation.
* Publish order-created events.
* Maintain customer order summaries.

**Suggested logical entities**

```text
USER
  userId
  name
  email

PRODUCT
  productId
  name
  price
  stockQuantity

ORDER
  orderId
  userId
  status
  items
  total
  createdAt

ORDER_SUMMARY
  userId
  totalOrders
  completedOrders
  totalSpent

OUTBOX_EVENT
  eventId
  aggregateId
  eventType
  payload
  status
  createdAt
```

**Tasks**

1. Identify the application's read and write access patterns.
2. Decide which order fields should be embedded.
3. Choose partition and sort keys for a DynamoDB-style implementation.
4. Design a secondary index for retrieving pending orders.
5. Define an idempotency strategy for order creation.
6. Describe how inventory updates should avoid overselling.
7. Design an outbox workflow for publishing order-created events.
8. Explain how order summaries will be maintained.
9. Define backup, recovery, and retention requirements.

**Expected outcome**

A documented NoSQL architecture that supports the required queries, handles retries safely, and maintains derived data through reliable workflows.

# 🗁 Common Design Mistakes

**Designing from entities instead of queries**

A theoretically clean data model may perform poorly if it does not support the application's actual access patterns.

**Creating hot partitions**

A low-cardinality or highly concentrated partition key can overload a small portion of the database.

**Embedding unbounded collections**

Large documents can create performance, size, and update problems.

**Adding indexes without a query strategy**

Unnecessary indexes increase storage and write overhead.

**Assuming exactly-once event delivery**

Distributed systems commonly require duplicate detection and idempotent processing.

**Ignoring eventual consistency**

Applications may display outdated data when they assume all replicas or derived views update immediately.

**Treating TTL as an exact scheduler**

TTL deletion is asynchronous and should not be used as a precise execution mechanism.

# 🗁 Best Practices

* Document access patterns before designing the schema.
* Select partition keys based on expected workload distribution.
* Use embedding for bounded, frequently co-read data.
* Use referencing for independently managed or unbounded data.
* Introduce denormalization only when it provides measurable value.
* Design indexes around specific queries.
* Use conditional writes and transactions where appropriate.
* Make retryable operations idempotent.
* Use an outbox when reliable database-to-event publication is required.
* Monitor hot partitions, throttling, latency, and storage growth.
* Test backup restoration and failure recovery.
* Revisit the data model as application access patterns evolve.

# 🗁 Knowledge Check

1. Why should NoSQL database design begin with access patterns?
2. What is the difference between embedding and referencing?
3. What problem does single-table design address?
4. How do composite keys support query patterns?
5. What is the purpose of a secondary index?
6. How does a materialized view improve read performance?
7. What is the difference between write-through and write-behind?
8. Why can a time-series workload require time-based partitioning?
9. Why is TTL deletion not suitable for precise scheduling?
10. How does an idempotency key prevent duplicate operations?
11. What problem does the outbox pattern solve?
12. How does a saga handle failures across multiple services?

# 🗁 Key Takeaways

* NoSQL patterns optimize data storage and retrieval around application access patterns.
* Embedding, referencing, and denormalization are fundamental data-modeling techniques.
* Single-table design and composite keys support efficient access patterns in DynamoDB-style systems.
* Secondary indexes provide alternative query paths.
* Materialized views, counters, and leaderboards optimize specialized workloads.
* TTL, idempotency, and time-series patterns address common distributed application requirements.
* Outbox and saga patterns help coordinate operations across independent services.
* Pattern selection should consider consistency, scalability, cost, and operational complexity.

# 🗁 Further Reading

* [AWS DynamoDB Data Modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling.html)
* [AWS DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
* [Google Cloud Firestore Data Model](https://cloud.google.com/firestore/docs/data-model)
* [Google Cloud Bigtable Schema Design](https://cloud.google.com/bigtable/docs/schema-design)
* [Azure Cosmos DB Data Modeling](https://learn.microsoft.com/azure/cosmos-db/nosql/modeling-data)
* [AWS Prescriptive Guidance: Saga Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html)
* [AWS Prescriptive Guidance: Transactional Outbox Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
