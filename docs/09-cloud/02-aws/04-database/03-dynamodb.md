# Amazon DynamoDB

Amazon DynamoDB is a fully managed NoSQL database service provided by Amazon Web Services (AWS). It supports key-value and document data models and is designed for applications that require predictable low-latency performance, flexible item structures, and managed scalability.

Unlike relational databases, DynamoDB does not require traditional relational schemas, foreign keys, or SQL-based joins. Instead, data access is organized around primary keys, secondary indexes, and application access patterns.

DynamoDB is commonly used for high-traffic web applications, mobile applications, gaming platforms, IoT systems, session management, shopping carts, and event-driven architectures.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What DynamoDB is and how it differs from relational databases.
* Tables, items, attributes, and primary keys.
* Partition keys and sort keys.
* Secondary indexes and projections.
* Read and write capacity modes.
* Query and Scan operations.
* Conditional writes and transactions.
* Global Tables and Streams.
* Time to Live (TTL).
* DynamoDB security, monitoring, and cost optimization.
* How to create and access DynamoDB tables.

# 🗁 What Is Amazon DynamoDB?

DynamoDB is a serverless, fully managed NoSQL database service.

AWS manages the underlying infrastructure and many operational responsibilities, including:

* Database infrastructure provisioning.
* Infrastructure maintenance.
* Software patching.
* Storage management.
* Availability mechanisms.
* Managed capacity and scaling options.
* Integration with AWS monitoring and security services.

Developers interact with DynamoDB through AWS APIs, SDKs, the AWS CLI, and supported database tools.

DynamoDB is designed primarily for operational workloads that require scalable, low-latency access to application data. It is not a general-purpose relational database or a replacement for every analytical database use case.

### 🖆 Key Features

Important DynamoDB capabilities include:

* Key-value and document data models.
* Flexible item attributes.
* On-demand and provisioned capacity modes.
* Automatic scaling options.
* Encryption at rest.
* Point-in-time recovery.
* Global Tables.
* DynamoDB Streams.
* Transactions.
* Time to Live.
* Fine-grained access control through IAM.
* Integration with AWS Lambda and other AWS services.

### 🖆 DynamoDB vs Relational Databases

| Feature | Relational Database | DynamoDB |
|---|---|---|
| Data model | Relational tables | Key-value and document |
| Schema | Defined table structure | Flexible item attributes |
| Query language | SQL | DynamoDB API and PartiQL |
| Relationships | Foreign keys and joins | Usually modeled into access patterns |
| Scaling | Depends on database architecture | Managed scaling capabilities |
| Transactions | Supported | Supported with service-specific limits |
| Indexing | Multiple index types | Primary and secondary indexes |
| Infrastructure | Depends on deployment model | Fully managed |

### 🖆 DynamoDB Use Cases

Common use cases include:

* User profiles.
* Shopping carts.
* Session storage.
* Gaming leaderboards.
* Product catalogs.
* IoT device state.
* Application metadata.
* Event-driven workloads.
* High-volume API backends.
* Real-time operational applications.

DynamoDB works particularly well when application access patterns can be designed around predictable key-based queries.

# 🗁 DynamoDB Data Model

DynamoDB uses a data model consisting of tables, items, and attributes.

### 🖆 Tables

A DynamoDB table is a collection of items.

Every table has a primary key that uniquely identifies each item.

Unlike a traditional relational table, items in the same DynamoDB table can have different non-key attributes, provided they conform to the table's primary key structure and applicable data constraints.

Example table:

**Users**

| userId | name | email | status |
|---|---|---|---|
| U001 | Ahmed | <ahmed@example.com> | active |
| U002 | Sara | <sara@example.com> | active |
| U003 | John | <john@example.com> | inactive |

The table uses `userId` as its partition key.

### 🖆 Items

An item is an individual record in a DynamoDB table.

Items are similar to rows in relational databases, but their non-key attributes are flexible.

Example item:

```json
{
  "userId": "U001",
  "name": "Ahmed",
  "email": "ahmed@example.com",
  "status": "active",
  "age": 28
}
```

Another item in the same table may contain additional attributes:

```json
{
  "userId": "U002",
  "name": "Sara",
  "email": "sara@example.com",
  "status": "active",
  "department": "Engineering"
}
```

The table does not require every item to contain identical non-key attributes.

### 🖆 Attributes

An attribute is a named data element within an item.

DynamoDB supports several attribute types.

| Type | Description | Example |
|---|---|---|
| String (`S`) | Text value | `"Ahmed"` |
| Number (`N`) | Numeric value | `"125"` |
| Binary (`B`) | Binary data | Encoded byte sequence |
| Boolean (`BOOL`) | True or false | `true` |
| Null (`NULL`) | Null value | `true` |
| List (`L`) | Ordered collection | `["red", "blue"]` |
| Map (`M`) | Nested document | `{"city":"Dhaka"}` |
| String Set (`SS`) | Unique strings | `["admin","user"]` |
| Number Set (`NS`) | Unique numbers | `["10","20","30"]` |
| Binary Set (`BS`) | Unique binary values | Binary collection |

Important considerations:

* DynamoDB numbers are represented as strings in its low-level JSON API format.
* Lists preserve element order.
* Maps contain named attributes.
* Sets contain unique values and are unordered.
* Empty sets are not supported.
* DynamoDB does not support empty string or binary values for primary key attributes.

### 🖆 Flexible Schema

DynamoDB uses a flexible item structure.

For example, a `Products` table can contain:

```json
{
  "productId": "P001",
  "name": "Laptop",
  "price": 950
}
```

Another item can contain:

```json
{
  "productId": "P002",
  "name": "Keyboard",
  "price": 45,
  "brand": "ExampleBrand",
  "wireless": true
}
```

The primary key structure remains consistent, while non-key attributes can vary.

Flexible schemas do not eliminate the need for data modeling. Applications should still validate data and maintain consistent attribute types.

### 🖆 Item Size

DynamoDB items have a maximum size of 400 KB, including attribute names and values.

This limit affects data modeling decisions.

For larger objects, consider storing the object in Amazon S3 and keeping its identifier or location in DynamoDB.

# 🗁 DynamoDB Primary Keys

### 🖆 What Is a Primary Key?

A primary key uniquely identifies an item in a DynamoDB table.

DynamoDB supports two primary key structures:

* Partition key.
* Partition key and sort key.

The primary key attributes must use supported scalar types: String, Number, or Binary.

### 🖆 Partition Key

A partition key is a primary key consisting of one attribute.

Example:

```text
Table: Users

Partition Key: userId
```

Sample items:

| userId | name |
|---|---|
| U001 | Ahmed |
| U002 | Sara |
| U003 | John |

Each item must have a unique partition key value.

DynamoDB uses partition key values as part of its internal data distribution and access strategy.

### 🖆 Partition Key and Sort Key

A composite primary key contains:

* Partition key.
* Sort key.

Together, these attributes uniquely identify an item.

Example:

```text
Table: Orders

Partition Key: customerId
Sort Key: orderId
```

Sample items:

| customerId | orderId | amount |
|---|---|---:|
| C001 | O001 | 250 |
| C001 | O002 | 450 |
| C002 | O003 | 300 |

Multiple items can share the same partition key as long as their combined primary key values are unique.

The sort key also allows related items to be queried and ordered within a partition key value.

### 🖆 Partition Key Design

Partition key design strongly affects DynamoDB performance and scalability.

A good partition key should generally:

* Distribute requests across many key values.
* Avoid concentrating excessive traffic on one key.
* Match important application access patterns.
* Support predictable query behavior.
* Provide a suitable distribution of read and write activity.

Poor partition key design can create hot partitions or uneven traffic distribution.

### 🖆 Hot Partitions

A hot partition occurs when a disproportionate amount of traffic targets a limited portion of a table's underlying storage.

For example:

```text
Partition Key: country

Most requests:
country = "Bangladesh"
```

If nearly all traffic targets one partition key value, that access pattern can create uneven workload distribution.

Possible improvements include:

* Choosing a higher-cardinality partition key.
* Using composite keys.
* Distributing write traffic across key values.
* Using write sharding where appropriate.
* Redesigning application access patterns.

DynamoDB adaptive capacity can help with uneven workloads, but it does not eliminate the need for good partition key design.

# 🗁 DynamoDB Indexes

### 🖆 What Is an Index?

An index provides an alternative way to retrieve items without scanning an entire table.

DynamoDB supports:

* Local Secondary Indexes (LSIs).
* Global Secondary Indexes (GSIs).

Indexes should be designed according to application query requirements.

### 🖆 Local Secondary Index

A Local Secondary Index uses the same partition key as the base table but a different sort key.

Example:

```text
Table: Orders

Partition Key: customerId
Sort Key: orderId

LSI:
Partition Key: customerId
Sort Key: orderDate
```

This allows the application to query a customer's orders using the alternative sort key.

Important characteristics:

* Uses the table's partition key.
* Has an alternative sort key.
* Must be created when the table is created.
* Shares the table's partition-key structure.
* Supports strongly consistent and eventually consistent reads.
* Has a 10 GB item collection size limit per partition key value.

### 🖆 Global Secondary Index

A Global Secondary Index can use a different partition key and an optional sort key.

Example:

```text
Table: Users

Primary Key:
Partition Key: userId

GSI:
Partition Key: email
```

This allows queries using the email attribute.

A GSI can also have a sort key.

Important characteristics:

* Can use a different partition key.
* Can use a different sort key.
* Can be created after table creation.
* Has its own provisioned capacity settings when using provisioned mode.
* Supports eventually consistent reads only.
* Does not support strongly consistent reads.

### 🖆 LSI vs GSI

| Feature | LSI | GSI |
|---|---|---|
| Partition key | Same as table | Can be different |
| Sort key | Different from table | Optional and configurable |
| Creation | At table creation | At or after table creation |
| Consistent reads | Strong and eventual | Eventual only |
| Capacity | Uses table capacity | Separate capacity in provisioned mode |
| Item collection size | 10 GB per partition key value | No equivalent LSI item collection limit |
| Main purpose | Alternative sorting within a partition | Alternative query access patterns |

### 🖆 Projection

Projection determines which attributes are stored in an index.

Common projection types:

* `KEYS_ONLY`: Stores table and index key attributes.
* `INCLUDE`: Stores selected additional attributes.
* `ALL`: Stores all attributes from the base table items.

Choosing an appropriate projection can reduce index storage and help support required queries.

A query that needs attributes not projected into an index may require additional retrieval from the base table, depending on the index and operation.

# 🗁 DynamoDB Read and Write Operations

DynamoDB provides item-level API operations for creating, retrieving, updating, and deleting data.

### 🖆 PutItem

`PutItem` creates a new item or replaces an existing item with the same primary key.

Example:

```bash
aws dynamodb put-item \
  --table-name Users \
  --item '{
    "userId": {"S": "U001"},
    "name": {"S": "Ahmed"},
    "email": {"S": "ahmed@example.com"}
  }'
```

By default, an existing item with the same key is replaced.

Use a condition expression when replacement should happen only under specific conditions.

### 🖆 GetItem

`GetItem` retrieves a specific item using its complete primary key.

Example:

```bash
aws dynamodb get-item \
  --table-name Users \
  --key '{
    "userId": {"S": "U001"}
  }'
```

`GetItem` is suitable when the complete primary key is known.

For a composite primary key, both the partition key and sort key must be provided.

### 🖆 UpdateItem

`UpdateItem` modifies attributes of an existing item or creates an item if it does not already exist.

Example:

```bash
aws dynamodb update-item \
  --table-name Users \
  --key '{
    "userId": {"S": "U001"}
  }' \
  --update-expression "SET #status = :status" \
  --expression-attribute-names '{
    "#status": "status"
  }' \
  --expression-attribute-values '{
    ":status": {"S": "active"}
  }'
```

Update expressions support operations such as:

* `SET`
* `REMOVE`
* `ADD`
* `DELETE`

These operations allow attributes to be updated without replacing the entire item.

### 🖆 DeleteItem

`DeleteItem` removes an item using its primary key.

Example:

```bash
aws dynamodb delete-item \
  --table-name Users \
  --key '{
    "userId": {"S": "U001"}
  }'
```

Condition expressions can prevent deletion when specified requirements are not satisfied.

### 🖆 Batch Operations

DynamoDB supports batch operations for processing multiple items.

Important operations include:

* `BatchGetItem`
* `BatchWriteItem`

Batch operations reduce the number of individual API calls.

Important limitations:

* `BatchGetItem` supports up to 100 items per request.
* `BatchWriteItem` supports up to 25 put or delete operations per request.
* Batch operations are not transactional.
* Unprocessed items may be returned and should be retried.

Applications should implement retries with exponential backoff and jitter when appropriate.

# 🗁 Query and Scan

### 🖆 Query Operation

`Query` retrieves items based on a specific partition key value.

It can also apply conditions to the sort key when the table or index has one.

Example:

```bash
aws dynamodb query \
  --table-name Orders \
  --key-condition-expression "customerId = :customer" \
  --expression-attribute-values '{
    ":customer": {"S": "C001"}
  }'
```

A query can retrieve all matching items for one partition key value or restrict results using sort key conditions.

Common sort key operators include:

* `=`
* `<`
* `<=`
* `>`
* `>=`
* `BETWEEN`
* `begins_with`

A Query operation reads matching items from the specified table or index. It does not require scanning every item in the table.

### 🖆 Scan Operation

`Scan` examines items in a table or index and returns matching results.

Example:

```bash
aws dynamodb scan \
  --table-name Users
```

A scan can use a filter expression to return only matching results.

However, filtering does not mean DynamoDB reads only the matching items. The scan evaluates the scanned data before applying the filter.

A Scan operation can therefore consume substantial read capacity even when it returns relatively few items.

### 🖆 Query vs Scan

| Feature | Query | Scan |
|---|---|---|
| Access pattern | Partition key-based | Examines table or index items |
| Efficiency | Usually more efficient for targeted access | Can consume substantial capacity |
| Sort key conditions | Supported | Not used as a key condition |
| Filtering | Supported | Supported |
| Typical use | Application queries | Administrative or broad data retrieval |

Prefer `Query` when the application's access pattern can be represented by the table or index keys.

### 🖆 Pagination

DynamoDB operations may return partial results.

For example, Query and Scan operations return up to 1 MB of evaluated data per request before pagination.

Applications use pagination to retrieve additional results.

The response can include `LastEvaluatedKey`.

The next request supplies that value as `ExclusiveStartKey`.

Example:

```bash
aws dynamodb query \
  --table-name Orders \
  --key-condition-expression "customerId = :customer" \
  --expression-attribute-values '{
    ":customer": {"S": "C001"}
  }' \
  --limit 20
```

When more results are available, the response can contain a continuation key.

Applications should continue querying until no continuation key remains.

The `Limit` parameter controls the maximum number of items evaluated for the request; filtering and result size can affect how many items are returned.

# 🗁 DynamoDB Capacity Modes

DynamoDB offers two primary capacity modes:

* Provisioned capacity.
* On-demand capacity.

Understanding read and write capacity is important when designing and optimizing DynamoDB workloads.

### 🖆 Read Capacity Unit

A Read Capacity Unit (RCU) represents the following standard read capacity:

* One strongly consistent read per second for an item up to 4 KB.
* Two eventually consistent reads per second for an item up to 4 KB.

Transactional reads consume twice the capacity of standard strongly consistent reads.

Larger items require proportionally more read capacity, with read operations rounded according to DynamoDB capacity calculation rules.

### 🖆 Write Capacity Unit

A Write Capacity Unit (WCU) represents one standard write per second for an item up to 1 KB.

Transactional writes consume twice the capacity of standard writes.

Larger items require additional write capacity. Write operations are rounded according to DynamoDB capacity calculation rules.

### 🖆 Provisioned Capacity Mode

Provisioned mode allows developers to configure read and write capacity.

Example:

```text
Read Capacity Units: 100
Write Capacity Units: 50
```

Provisioned capacity is suitable for workloads with predictable traffic patterns.

Applications can use Application Auto Scaling to adjust provisioned capacity according to configured policies.

### 🖆 On-Demand Capacity Mode

On-demand mode automatically accommodates application traffic without requiring developers to configure read and write capacity units.

It is useful for:

* Unpredictable workloads.
* Applications with variable traffic.
* New applications without reliable traffic estimates.
* Intermittent workloads.

On-demand mode is billed based on request usage rather than configured provisioned capacity.

DynamoDB still has service quotas and scaling behavior that should be considered when planning sudden traffic increases.

### 🖆 Provisioned vs On-Demand

| Feature | Provisioned | On-Demand |
|---|---|---|
| Capacity configuration | Explicit RCU/WCU | Managed automatically |
| Traffic predictability | Best for predictable workloads | Suitable for variable workloads |
| Scaling | Manual or automatic policies | Managed automatically |
| Billing | Configured capacity | Request usage |
| Capacity planning | Required | Reduced |

### 🖆 Adaptive Capacity

DynamoDB uses adaptive capacity to help manage uneven workload distribution.

It can allocate available capacity more effectively to frequently accessed partitions.

Adaptive capacity helps with certain uneven traffic patterns, but it does not eliminate the need for good partition key design.

# 🗁 Conditional Writes and Transactions

### 🖆 Condition Expressions

Condition expressions allow an operation to execute only when specified conditions are satisfied.

Example:

```bash
aws dynamodb put-item \
  --table-name Users \
  --item '{
    "userId": {"S": "U004"},
    "name": {"S": "David"}
  }' \
  --condition-expression "attribute_not_exists(userId)"
```

This prevents replacing an item when the key already exists.

Common condition functions include:

* `attribute_exists`
* `attribute_not_exists`
* `begins_with`
* `contains`
* `size`

Conditions are useful for preventing accidental overwrites and enforcing application rules.

### 🖆 Conditional Updates

Example:

```bash
aws dynamodb update-item \
  --table-name Products \
  --key '{
    "productId": {"S": "P001"}
  }' \
  --update-expression "SET stock = stock - :quantity" \
  --condition-expression "stock >= :quantity" \
  --expression-attribute-values '{
    ":quantity": {"N": "1"}
  }'
```

This updates stock only when enough inventory remains.

The condition and update are evaluated as part of the same operation, preventing an application from relying on a separate read followed by an unprotected write.

### 🖆 DynamoDB Transactions

DynamoDB supports transactional operations.

Important APIs include:

* `TransactWriteItems`
* `TransactGetItems`

Transactions allow multiple supported operations to succeed or fail together.

Use cases include:

* Updating an account balance and transaction record.
* Reserving inventory.
* Maintaining related application state.
* Coordinating multiple item changes.

Transactions have service-specific limits and additional capacity costs. They should be used when atomic multi-item operations are required.

# 🗁 DynamoDB Streams

### 🖆 What Are DynamoDB Streams?

DynamoDB Streams capture changes made to items in a table.

Stream records can contain information about item changes.

Common change types include:

* `INSERT`
* `MODIFY`
* `REMOVE`

Streams are useful for event-driven architectures.

Stream records are retained for up to 24 hours.

### 🖆 Stream View Types

DynamoDB supports several stream view types:

| View type | Captured data |
|---|---|
| `KEYS_ONLY` | Only the modified item's key attributes |
| `NEW_IMAGE` | The item after modification |
| `OLD_IMAGE` | The item before modification |
| `NEW_AND_OLD_IMAGES` | Both previous and updated item data |

### 🖆 DynamoDB Streams Architecture

```mermaid
flowchart TD
    APP[Application]
    TABLE[DynamoDB Table]
    STREAM[DynamoDB Stream]
    LAMBDA[AWS Lambda]
    TARGET[Downstream Service]

    APP --> TABLE
    TABLE --> STREAM
    STREAM --> LAMBDA
    LAMBDA --> TARGET
```

Example use cases:

* Updating a search index.
* Sending notifications.
* Synchronizing data.
* Maintaining derived records.
* Triggering workflows.

### 🖆 Lambda Integration

AWS Lambda can consume DynamoDB Stream records through an event source mapping.

A Lambda function can process changes and trigger downstream operations.

Because event processing can involve retries and duplicate processing, consumers should be designed to handle repeated events safely.

Applications should also monitor stream processing failures and ensure that records are processed within the stream's retention period.

# 🗁 DynamoDB Global Tables

### 🖆 What Are Global Tables?

DynamoDB Global Tables provide multi-Region, multi-active replication.

They allow applications to access replicated table data from multiple AWS Regions.

A simplified architecture:

```mermaid
flowchart TB
    subgraph REGION1[Region A]
        APP1[Application A]
        TABLE1[DynamoDB Table]
    end

    subgraph REGION2[Region B]
        APP2[Application B]
        TABLE2[DynamoDB Table]
    end

    subgraph REGION3[Region C]
        APP3[Application C]
        TABLE3[DynamoDB Table]
    end

    APP1 --> TABLE1
    APP2 --> TABLE2
    APP3 --> TABLE3

    TABLE1 <--> TABLE2
    TABLE2 <--> TABLE3
    TABLE3 <--> TABLE1
```

### 🖆 Global Tables Benefits

* Multi-Region availability.
* Local database access for distributed applications.
* Cross-Region replication.
* Improved geographic resilience.
* Support for globally distributed workloads.

### 🖆 Replication Considerations

Global Tables use replication between Regions. Replication is asynchronous, so updates may not be immediately visible everywhere.

Applications should account for:

* Replication latency.
* Concurrent updates.
* Conflict resolution behavior.
* Regional failure scenarios.
* Data consistency requirements.

Global Tables do not automatically eliminate application-level consistency concerns.

# 🗁 DynamoDB Time to Live

### 🖆 What Is TTL?

Time to Live (TTL) allows DynamoDB to automatically delete expired items.

An application configures a designated attribute containing an expiration timestamp.

The attribute must contain a Unix epoch timestamp expressed in seconds.

Example:

```json
{
  "sessionId": "S001",
  "userId": "U001",
  "expiresAt": 1790000000
}
```

When the item expires, DynamoDB's background TTL process can remove it.

TTL deletion is asynchronous. Expired items may remain visible for some time after their expiration timestamp.

Applications should not rely on TTL for precise-time deletion or immediate access control.

### 🖆 TTL Use Cases

* Session expiration.
* Temporary authentication tokens.
* Short-lived application data.
* Temporary reservations.
* Expiring event records.
* Temporary cache-like records.

### 🖆 Configuring TTL

Enable TTL on a table:

```bash
aws dynamodb update-time-to-live \
  --table-name Sessions \
  --time-to-live-specification \
  "Enabled=true,AttributeName=expiresAt"
```

The configured attribute must contain valid numeric Unix epoch timestamps for items that should expire.

# 🗁 DynamoDB Backup and Recovery

### 🖆 On-Demand Backups

DynamoDB supports on-demand backups.

They create backups that can be retained independently of normal table operations.

Use cases include:

* Before major application changes.
* Long-term retention.
* Migration preparation.
* Disaster recovery.

### 🖆 Point-in-Time Recovery

Point-in-time recovery (PITR) allows restoration of a table to a selected point within its supported recovery window.

It provides continuous backup protection for supported DynamoDB tables.

PITR can help recover from:

* Accidental deletions.
* Unintended updates.
* Application errors.
* Data corruption caused by application operations.

Restoration creates a new table rather than overwriting the existing table.

### 🖆 Backup vs PITR

| Feature | On-demand backup | PITR |
|---|---|---|
| Backup creation | Explicit | Continuous |
| Recovery point | Backup timestamp | Selected point in recovery window |
| Typical use | Milestone backups | Fine-grained recovery |
| Restoration | New table | New table |

### 🖆 Enabling Point-in-Time Recovery

Example:

```bash
aws dynamodb update-continuous-backups \
  --table-name Users \
  --point-in-time-recovery-specification \
  PointInTimeRecoveryEnabled=true
```

Check the backup configuration:

```bash
aws dynamodb describe-continuous-backups \
  --table-name Users
```

# 🗁 DynamoDB Security

### 🖆 IAM Permissions

IAM controls access to DynamoDB resources and operations.

Policies can restrict:

* Table access.
* Item-level access.
* Read operations.
* Write operations.
* Index access.
* Backup and restore operations.
* Stream access.

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:REGION:ACCOUNT_ID:table/Users"
    }
  ]
}
```

Replace the Region, account ID, and table name with the actual values.

For index queries, the policy may also need to authorize the relevant index ARN.

### 🖆 Fine-Grained Access Control

DynamoDB supports fine-grained access control through IAM conditions.

For example, an application can restrict users to items associated with their own user identifier.

This can be implemented using supported condition keys such as `dynamodb:LeadingKeys`.

Fine-grained policies should be tested carefully to ensure that users cannot access unauthorized records.

### 🖆 Encryption at Rest

DynamoDB encrypts table data at rest.

AWS Key Management Service (AWS KMS) provides encryption key management.

Depending on configuration, tables can use:

* AWS-owned keys.
* AWS-managed KMS keys.
* Customer-managed KMS keys.

Encryption protects stored data and supported backup data.

### 🖆 Encryption in Transit

DynamoDB API communication uses HTTPS and TLS.

Applications should use AWS SDKs or supported clients with secure transport configurations.

### 🖆 VPC Endpoints

DynamoDB can be accessed privately from a VPC using a DynamoDB gateway endpoint.

Benefits include:

* Private access to DynamoDB.
* Reduced dependence on public internet routing.
* VPC route-table-based access.
* IAM policy integration.

A gateway endpoint is different from an interface endpoint and does not use the same endpoint architecture.

# 🗁 DynamoDB Monitoring

### 🖆 Amazon CloudWatch Metrics

DynamoDB integrates with Amazon CloudWatch.

Useful metrics include:

| Metric | Purpose |
|---|---|
| ConsumedReadCapacityUnits | Read capacity consumption |
| ConsumedWriteCapacityUnits | Write capacity consumption |
| ProvisionedReadCapacityUnits | Configured read capacity |
| ProvisionedWriteCapacityUnits | Configured write capacity |
| ReadThrottleEvents | Throttled read requests |
| WriteThrottleEvents | Throttled write requests |
| SuccessfulRequestLatency | Successful request latency |
| SystemErrors | Internal service errors |
| UserErrors | Client-side request errors |

Some metrics are reported at table or index level, while others are available at different aggregation levels.

### 🖆 Throttling

Throttling occurs when requests exceed available capacity or encounter relevant service limits.

Possible causes:

* Insufficient provisioned capacity.
* Hot partition keys.
* Sudden traffic spikes.
* Large item sizes.
* Inefficient access patterns.

Solutions:

* Review consumed capacity.
* Enable or adjust auto scaling.
* Consider on-demand mode.
* Improve partition key distribution.
* Reduce unnecessary reads and writes.
* Implement exponential backoff and retries with jitter.

### 🖆 CloudTrail

AWS CloudTrail records supported DynamoDB API activity.

It can help investigate:

* Table creation and deletion.
* Configuration changes.
* Administrative operations.
* API activity captured by supported event types.

Use CloudTrail together with CloudWatch for operational visibility and auditing.

# 🗁 DynamoDB Data Modeling

### 🖆 Access Pattern-Driven Design

DynamoDB data modeling should begin with application access patterns.

Instead of designing tables around normalized entities first, identify the queries the application must execute.

Example e-commerce access patterns:

* Retrieve a customer profile.
* List orders for a customer.
* Retrieve an order by identifier.
* Find products by category.
* Retrieve products by status.
* List recent customer activity.

After identifying these patterns, design partition keys, sort keys, and indexes to support them.

### 🖆 Composite Key Design

A composite key can represent multiple related entity types.

Example:

```text
Partition Key: PK
Sort Key: SK
```

Possible items:

| PK | SK | Entity |
|---|---|---|
| CUSTOMER#C001 | PROFILE | Customer |
| CUSTOMER#C001 | ORDER#O001 | Order |
| CUSTOMER#C001 | ORDER#O002 | Order |
| CUSTOMER#C001 | ADDRESS#A001 | Address |

This design allows related items to be retrieved using a single partition key.

For example, querying `CUSTOMER#C001` can retrieve the customer's profile, orders, and addresses.

### 🖆 Single-Table Design

Single-table design stores multiple entity types in one DynamoDB table.

It uses carefully designed partition and sort keys to support multiple access patterns.

Benefits can include:

* Fewer tables.
* Efficient related-item retrieval.
* Reduced need for joins.
* Flexible access patterns.

However, single-table design increases modeling complexity and is not mandatory for every DynamoDB application.

Multiple-table designs are also valid when they simplify application architecture and operational management.

### 🖆 Denormalization

DynamoDB applications often duplicate selected data to optimize reads.

For example, an order item may contain customer information needed by the order details page.

Denormalization can reduce the number of requests required to assemble application data.

However, duplicated attributes introduce synchronization responsibilities.

Applications must decide how to maintain consistency when the original data changes.

# 🗁 DynamoDB Cost Management

### 🖆 Pricing Components

DynamoDB costs can include:

* Read request usage.
* Write request usage.
* Provisioned read and write capacity.
* Storage consumption.
* Backup storage.
* Restore operations.
* Global Tables replication.
* Streams and data transfer.
* Additional monitoring or export features.

The exact pricing model depends on capacity mode, Region, configuration, and usage.

### 🖆 Cost Optimization

Recommended practices:

* Choose the appropriate capacity mode.
* Design efficient partition and sort keys.
* Avoid unnecessary scans.
* Use projections to reduce index storage.
* Review unused indexes.
* Monitor consumed capacity.
* Configure TTL for suitable temporary data.
* Review backup retention requirements.
* Evaluate Global Tables replication costs.
* Use batch operations where appropriate.

### 🖆 Capacity Planning

For provisioned mode, estimate expected read and write workloads.

Consider:

* Average item size.
* Read consistency requirements.
* Write frequency.
* Transactional operations.
* Peak traffic.
* Traffic distribution across partition keys.

Use CloudWatch metrics to adjust capacity based on observed application behavior.

# 🗁 DynamoDB Troubleshooting

### 🖆 Provisioned Throughput Exceeded

Possible causes:

* Too many read requests.
* Too many write requests.
* Insufficient provisioned capacity.
* Uneven partition traffic.

Solutions:

* Review consumed capacity.
* Enable or adjust auto scaling.
* Increase provisioned capacity.
* Improve partition key distribution.
* Reduce unnecessary requests.

### 🖆 Conditional Check Failed

A conditional operation fails when its condition expression evaluates to false.

Possible causes:

* Item already exists.
* Expected attribute is missing.
* Inventory is insufficient.
* The item changed before the update.

Solutions:

* Inspect the current item.
* Verify the condition expression.
* Handle conditional failures in application logic.
* Reconsider concurrent update behavior.

### 🖆 Query Returns No Results

Possible causes:

* Incorrect partition key.
* Incorrect sort key condition.
* Wrong data type.
* Incorrect table or index.
* Missing item.

Solutions:

* Verify the primary key values.
* Check attribute data types.
* Confirm the index configuration.
* Inspect the stored item structure.
* Validate the application's query expression.

### 🖆 Slow Application Requests

Possible causes:

* Inefficient scans.
* Excessive individual requests.
* Large item payloads.
* Poor key design.
* Retry storms.
* Network latency.

Solutions:

* Replace scans with targeted queries where possible.
* Use batch operations.
* Reduce unnecessary attributes.
* Review partition key design.
* Implement appropriate retry strategies.
* Monitor request latency.

# 🗁 DynamoDB Best Practices

### 🖆 Data Modeling

* Design tables around access patterns.
* Choose high-cardinality partition keys where appropriate.
* Use sort keys for related data.
* Create indexes only for required queries.
* Avoid unnecessary scans.
* Use denormalization deliberately.
* Validate attribute types at the application layer.
* Consider item size limits when designing documents.

### 🖆 Performance

* Use `Query` for targeted access.
* Avoid frequent full-table scans.
* Monitor throttling.
* Apply exponential backoff with jitter for retryable failures.
* Use batch operations for suitable workloads.
* Keep item sizes within practical limits.
* Monitor index usage and capacity consumption.

### 🖆 Security

* Apply least-privilege IAM policies.
* Enable appropriate encryption.
* Use TLS-based API communication.
* Restrict item access where necessary.
* Monitor administrative activity.
* Protect application credentials.
* Review resource policies and cross-account access.

### 🖆 Reliability

* Enable point-in-time recovery.
* Create on-demand backups before important changes.
* Test restoration procedures.
* Use Global Tables when multi-Region requirements justify them.
* Design event consumers to handle duplicate processing.
* Implement retry and error-handling strategies.
* Monitor stream processing and replication behavior.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Users Table

Create a DynamoDB table named `Users`.

Configuration:

```text
Table Name: Users
Partition Key: userId
Partition Key Type: String
Capacity Mode: On-Demand
```

Tasks:

1. Create the table through the AWS Console.
2. Insert three user items.
3. Retrieve an item using `GetItem`.
4. Update a user's status.
5. Delete an item.
6. Inspect the resulting table.

### 🖆 Exercise: Create an Orders Table

Create a table named `Orders`.

Configuration:

```text
Partition Key: customerId
Sort Key: orderId
```

Tasks:

1. Insert multiple orders for one customer.
2. Insert orders for another customer.
3. Query orders for a specific customer.
4. Add a sort key condition.
5. Test pagination.
6. Compare Query and Scan behavior.

### 🖆 Exercise: Create a Global Secondary Index

Create a GSI on the `Users` table.

Configuration:

```text
GSI Partition Key: email
```

Tasks:

1. Add the index.
2. Wait until the index becomes active.
3. Query a user by email.
4. Compare the GSI query with a table scan.
5. Review index projection settings.

### 🖆 Exercise: Configure DynamoDB Streams

Tasks:

1. Enable DynamoDB Streams.
2. Select `NEW_AND_OLD_IMAGES`.
3. Create a Lambda function.
4. Configure the DynamoDB Stream event source.
5. Insert a new item.
6. Update an existing item.
7. Delete an item.
8. Inspect the Lambda execution logs.

### 🖆 Exercise: Configure TTL

Tasks:

1. Create a table named `Sessions`.
2. Add an `expiresAt` numeric attribute.
3. Enable TTL using `expiresAt`.
4. Insert an item with an expiration timestamp.
5. Observe the asynchronous deletion process.
6. Verify the result.

### 🖆 Exercise: Configure Backup and Recovery

Tasks:

1. Enable point-in-time recovery.
2. Insert sample records.
3. Modify and delete selected records.
4. Restore the table to an earlier point.
5. Verify the recovered data.
6. Document the recovery procedure.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Amazon DynamoDB?
2. What are the differences between relational and NoSQL databases?
3. What is a DynamoDB table?
4. What is an item?
5. What is an attribute?
6. What is the purpose of a partition key?
7. How does a composite primary key work?
8. What is a hot partition?
9. What is the difference between an LSI and a GSI?
10. What is the difference between Query and Scan?
11. What are RCU and WCU?
12. What is the difference between provisioned and on-demand capacity?
13. What is a condition expression?
14. What are DynamoDB transactions?
15. What is DynamoDB Streams?
16. What are Global Tables?
17. How does TTL work?
18. What is point-in-time recovery?
19. How can IAM restrict DynamoDB access?
20. Why should DynamoDB data modeling begin with access patterns?

# 🗁 Summary

Amazon DynamoDB is a fully managed NoSQL database service designed for scalable key-value and document workloads.

Its fundamental concepts include:

* Tables, items, and attributes.
* Partition keys and sort keys.
* Local and global secondary indexes.
* Get, Put, Update, Delete, Query, and Scan operations.
* Provisioned and on-demand capacity.
* Conditional writes and transactions.
* DynamoDB Streams and Lambda integration.
* Global Tables and multi-Region replication.
* Time to Live.
* Backup and point-in-time recovery.
* IAM security and CloudWatch monitoring.
* Access pattern-driven data modeling.

The most important DynamoDB design principle is to understand application access patterns before selecting table keys and indexes. A well-designed data model is essential for predictable performance, scalability, and cost efficiency.
