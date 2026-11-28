# Denormalization

**Denormalization** is the deliberate introduction of redundant data or precomputed information into a database to improve read performance, simplify queries, or reduce the cost of repeatedly calculating complex results.

It is commonly used in applications where read operations are frequent, expensive joins are common, or data must be presented in a form optimized for a particular workload.

Denormalization is not the opposite of good database design. It is a deliberate trade-off between:

* Read performance.
* Write performance.
* Storage consumption.
* Data consistency.
* Query complexity.
* Maintenance overhead.

A well-designed denormalized database starts with a clear understanding of the source of truth and a strategy for keeping duplicated data consistent.

# 🗁 Normalization vs Denormalization

Normalization organizes data into related tables to reduce redundancy and prevent update anomalies.

Denormalization intentionally introduces redundancy or precomputed results to make certain operations faster or simpler.

### 🖆 Normalized Design

Consider an e-commerce database.

**Customer**

| customer_id | customer_name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |

**Order**

| order_id | customer_id | order_date |
| ---: | ---: | --- |
| 1001 | 1 | 2026-01-10 |
| 1002 | 2 | 2026-01-11 |

**OrderItem**

| order_item_id | order_id | product_name | quantity | unit_price |
| ---: | ---: | --- | ---: | ---: |
| 1 | 1001 | Laptop | 1 | 900 |
| 2 | 1001 | Mouse | 2 | 20 |
| 3 | 1002 | Keyboard | 1 | 50 |

To retrieve an order with customer and item information, the application needs to join multiple tables.

```sql
SELECT
    o.order_id,
    o.order_date,
    c.customer_name,
    oi.product_name,
    oi.quantity,
    oi.unit_price
FROM orders AS o
JOIN customer AS c
    ON o.customer_id = c.customer_id
JOIN order_item AS oi
    ON o.order_id = oi.order_id;
```

This structure avoids repeating customer information across every order item.

### 🖆 Denormalized Design

Suppose the application frequently displays order summaries.

We could store customer information directly in an order summary table.

**OrderSummary**

| order_id | customer_id | customer_name | order_date | total_amount |
| ---: | ---: | --- | --- | ---: |
| 1001 | 1 | Alice | 2026-01-10 | 940 |
| 1002 | 2 | Bob | 2026-01-11 | 50 |

Now a common order summary query becomes simpler:

```sql
SELECT
    order_id,
    customer_name,
    order_date,
    total_amount
FROM order_summary;
```

The customer name is duplicated, and the total amount is precomputed.

This can reduce query complexity and repeated aggregation work.

However, changes to customer information or order contents may require updating the summary.

# 🗁 Why Denormalization Is Used

### 🖆 Improve Read Performance

Applications often execute read queries much more frequently than write queries.

Denormalization can reduce:

* Repeated joins.
* Expensive aggregations.
* Runtime calculations.
* Data transformations.
* Repeated access to related tables.

For example, a dashboard that displays millions of aggregated transactions may benefit from precomputed daily summaries.

### 🖆 Reduce Query Complexity

A normalized schema may require several joins to retrieve information.

A denormalized structure can place frequently accessed information together.

This is especially useful for:

* Reporting systems.
* Analytics dashboards.
* Product catalog pages.
* Activity feeds.
* Search results.
* Read-heavy APIs.

### 🖆 Support High-Volume Applications

At scale, repeatedly calculating the same information can consume substantial database resources.

Precomputed values can reduce CPU usage, disk I/O, and query execution time when the workload justifies the additional storage and maintenance.

### 🖆 Optimize Data Access Patterns

Different application features may need different representations of the same underlying data.

For example:

* An order management screen needs detailed order records.
* A customer dashboard needs order totals.
* An analytics report needs monthly sales grouped by category.

Instead of executing expensive queries for every request, the database can maintain specialized read-oriented structures.

# 🗁 Common Denormalization Techniques

### 🖆 Duplicate Frequently Accessed Data

Store selected attributes from a related table in another table.

Normalized structure:

```text
Customer
--------
customer_id
customer_name

Order
-----
order_id
customer_id
```

Denormalized structure:

```text
Customer
--------
customer_id
customer_name

Order
-----
order_id
customer_id
customer_name
```

The order table contains a copy of the customer name.

This can eliminate a join for queries that need the customer's name.

However, the correct meaning of the duplicated value matters.

If it represents the customer's current name, it must be synchronized when the customer changes their name.

If it represents the name recorded at purchase time, it is a historical snapshot and should not necessarily change later.

### 🖆 Store Precomputed Aggregates

Suppose an application frequently displays the total number of orders and total spending for each customer.

Without denormalization:

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders,
    SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id;
```

For a large dataset, this aggregation may be expensive when executed repeatedly.

A summary table can store the results.

```sql
CREATE TABLE customer_summary (
    customer_id BIGINT PRIMARY KEY,
    total_orders BIGINT NOT NULL DEFAULT 0,
    total_spent NUMERIC(14, 2) NOT NULL DEFAULT 0,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The application can retrieve the summary directly:

```sql
SELECT
    customer_id,
    total_orders,
    total_spent
FROM customer_summary
WHERE customer_id = 1;
```

The summary must be updated whenever relevant order data changes.

### 🖆 Store Calculated Values

Some values are repeatedly calculated from other attributes.

For example:

```text
quantity × unit_price = line_total
```

A system may store `line_total` rather than calculating it every time.

```sql
CREATE TABLE order_item (
    order_item_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_name VARCHAR(150) NOT NULL,
    quantity INTEGER NOT NULL,
    unit_price NUMERIC(12, 2) NOT NULL,
    line_total NUMERIC(14, 2) NOT NULL
);
```

A generated column can be used when the value is a deterministic expression based on columns in the same row.

```sql
CREATE TABLE order_item (
    order_item_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_name VARCHAR(150) NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL CHECK (unit_price >= 0),

    line_total NUMERIC(14, 2)
        GENERATED ALWAYS AS (quantity * unit_price) STORED
);
```

This avoids manually maintaining the calculated value.

A generated column is not the same as storing an arbitrary application-maintained aggregate. PostgreSQL generated expressions cannot calculate values from other rows or tables.

### 🖆 Use Summary Tables

Summary tables store aggregated information at a particular level of detail.

For example, an e-commerce system might store daily sales totals.

```sql
CREATE TABLE daily_sales (
    sales_date DATE PRIMARY KEY,
    total_orders BIGINT NOT NULL DEFAULT 0,
    total_revenue NUMERIC(16, 2) NOT NULL DEFAULT 0
);
```

A reporting query can retrieve precomputed data:

```sql
SELECT
    sales_date,
    total_orders,
    total_revenue
FROM daily_sales
WHERE sales_date >= DATE '2026-01-01'
ORDER BY sales_date;
```

Summary tables are useful for:

* Business intelligence.
* Reporting.
* Analytics dashboards.
* Financial summaries.
* Operational monitoring.

### 🖆 Embed Related Data

Some database models store related information inside a single record.

For example, a MongoDB order document might contain embedded items:

```json
{
  "_id": 1001,
  "customerId": 1,
  "customerName": "Alice",
  "items": [
    {
      "productId": 501,
      "productName": "Laptop",
      "quantity": 1,
      "unitPrice": 900
    },
    {
      "productId": 502,
      "productName": "Mouse",
      "quantity": 2,
      "unitPrice": 20
    }
  ],
  "totalAmount": 940
}
```

This allows the application to retrieve the order and its items in one document read.

Embedding is a data-modeling strategy that can involve denormalization. It should be selected according to access patterns, document growth, update frequency, and relationship cardinality.

# 🗁 Denormalization in PostgreSQL

PostgreSQL provides several features that can support denormalized read models.

### 🖆 Materialized Views

A **materialized view** stores the result of a query physically.

Unlike a regular view, which executes its defining query when accessed, a materialized view stores previously calculated results.

Example:

```sql
CREATE MATERIALIZED VIEW customer_order_summary AS
SELECT
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.customer_name;
```

Retrieve the stored results:

```sql
SELECT *
FROM customer_order_summary;
```

Refresh the materialized view:

```sql
REFRESH MATERIALIZED VIEW customer_order_summary;
```

For concurrent refreshes:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY customer_order_summary;
```

Concurrent refresh requires a suitable unique index on the materialized view and has additional restrictions.

Example:

```sql
CREATE UNIQUE INDEX
    idx_customer_order_summary_customer
ON customer_order_summary (customer_id);
```

Materialized views are useful when:

* The underlying query is expensive.
* Results can be slightly stale.
* Refreshing the result is less expensive than recalculating it for every request.

They are not automatically refreshed whenever the source tables change.

### 🖆 Application-Maintained Summary Tables

An application can update summary tables when business events occur.

For example, when an order is completed, the application updates the customer's aggregate information.

```sql
BEGIN;

INSERT INTO orders (
    order_id,
    customer_id,
    total_amount
)
VALUES (
    1001,
    1,
    940
);

INSERT INTO customer_summary (
    customer_id,
    total_orders,
    total_spent
)
VALUES (
    1,
    1,
    940
)
ON CONFLICT (customer_id)
DO UPDATE SET
    total_orders = customer_summary.total_orders + 1,
    total_spent = customer_summary.total_spent
        + EXCLUDED.total_spent,
    updated_at = NOW();

COMMIT;
```

Both changes occur within one transaction.

If the transaction fails, neither change is committed.

In production, the application must also consider idempotency. Retrying the same order-processing operation must not increment the summary twice.

### 🖆 Indexes Are Not Denormalization

Indexes improve data retrieval without necessarily duplicating application-level business facts.

For example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

This can improve queries filtering by customer.

An index maintains an additional data structure, but it does not mean that the relational schema has been denormalized.

Use indexing and query optimization before introducing unnecessary data duplication.

# 🗁 Consistency Challenges

Denormalization introduces additional responsibilities because duplicated information must remain accurate.

Consider:

**Customer**

| customer_id | customer_name |
|---:|---|
| 1 | Alice |

**Order**

| order_id | customer_id | customer_name |
| ---: | ---: | --- |
| 1001 | 1 | Alice |
| 1002 | 1 | Alice |

Suppose Alice changes her name.

The Customer table is updated:

```sql
UPDATE customer
SET customer_name = 'Alice Smith'
WHERE customer_id = 1;
```

But the duplicated values in Order remain unchanged unless the application also updates them.

This creates inconsistent data if both locations are intended to represent the current customer name.

### 🖆 Update Anomaly

The same fact is stored in multiple places.

A change must be propagated to every relevant copy.

### 🖆 Insert Anomaly

A denormalized structure may require additional values to be supplied when inserting a record, even when those values could otherwise be obtained from related entities.

### 🖆 Delete Anomaly

Deleting one record may accidentally remove information that is duplicated nowhere else.

### 🖆 Stale Data

A summary or duplicated attribute may represent an older state than the authoritative source.

This is particularly important when updates happen asynchronously.

# 🗁 Strategies for Maintaining Consistency

### 🖆 Transactional Updates

Update the source data and its denormalized representation within the same database transaction.

```sql
BEGIN;

UPDATE orders
SET total_amount = 1000
WHERE order_id = 1001;

UPDATE customer_summary
SET total_spent = total_spent + 60,
    updated_at = NOW()
WHERE customer_id = 1;

COMMIT;
```

This example assumes the previous order total was 940 and the new total is 1000.

The application must ensure the summary adjustment is applied exactly once.

### 🖆 Database Triggers

Triggers can automatically maintain derived information when source rows change.

Example:

```sql
CREATE OR REPLACE FUNCTION update_order_summary()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE customer_summary
    SET total_orders = total_orders + 1,
        total_spent = total_spent + NEW.total_amount,
        updated_at = NOW()
    WHERE customer_id = NEW.customer_id;

    RETURN NEW;
END;
$$;
```

Create the trigger:

```sql
CREATE TRIGGER trg_order_summary_insert
AFTER INSERT ON orders
FOR EACH ROW
EXECUTE FUNCTION update_order_summary();
```

This is a simplified insert-only example.

A production implementation must also handle updates, deletes, customer reassignment, summary initialization, and duplicate business events.

Triggers should be documented because they introduce database-side behavior that may not be visible in application code.

### 🖆 Asynchronous Updates

Some applications update denormalized data through background workers.

A typical workflow is:

```text
Application
    |
    v
Write authoritative data
    |
    v
Publish durable event
    |
    v
Background worker
    |
    v
Update read model
```

This reduces synchronous work but introduces eventual consistency.

A user may briefly see an older summary after the underlying transaction commits.

For reliable event publication, the transactional outbox pattern can store the business change and an event record in the same database transaction. A separate worker publishes the event and handles retries.

### 🖆 Periodic Reconciliation

Applications can periodically compare summary data with the authoritative source.

For example:

```sql
SELECT
    customer_id,
    COUNT(*) AS calculated_orders,
    COALESCE(SUM(total_amount), 0) AS calculated_spending
FROM orders
GROUP BY customer_id;
```

Compare these results with `customer_summary`.

Reconciliation can identify:

* Missed updates.
* Duplicate processing.
* Failed background jobs.
* Incorrect calculations.
* Data corruption.

Reconciliation is a useful safety mechanism, but it should not replace a sound consistency strategy.

# 🗁 Denormalization and CQRS

**Command Query Responsibility Segregation (CQRS)** separates the models used to change data from those used to read data.

A typical architecture looks like:

```text
                 Application
                      |
             +--------+--------+
             |                 |
             v                 v
        Write Model        Read Model
             |                 |
             v                 v
       Normalized DB      Denormalized DB
             |                 ^
             |                 |
             +---- Events -----+
```

The write model handles business operations and maintains authoritative state.

The read model contains data shaped for particular queries.

For example:

* The write model stores customers, orders, and order items separately.
* The read model stores a customer dashboard containing order counts, spending totals, and recent purchases.

CQRS can use denormalized read models, but CQRS and denormalization are not the same concept.

A system can use CQRS without a separate database, and a database can be denormalized without implementing CQRS.

# 🗁 Denormalization in Different Database Systems

### 🖆 Relational Databases

Common approaches include:

* Duplicating selected columns.
* Summary tables.
* Materialized views.
* Precomputed aggregates.
* Stored calculated values.
* Reporting-specific tables.

### 🖆 Document Databases

Document databases often support embedding related data in a document.

Example:

```json
{
  "_id": 1001,
  "customer": {
    "customerId": 1,
    "name": "Alice"
  },
  "items": [
    {
      "productId": 501,
      "name": "Laptop",
      "quantity": 1
    }
  ]
}
```

This structure is optimized for retrieving the complete order.

However, if the customer's name changes, embedded copies may need synchronization unless they intentionally represent historical snapshots.

### 🖆 Redis

Redis is often used to store denormalized, application-ready data.

For example:

```text
customer:1:summary
```

A Redis Hash might contain:

```text
name          Alice
total_orders  15
total_spent   2500.00
```

The application can retrieve this information without performing a relational aggregation on every request.

Redis can serve as a cache or read model, but the architecture must define which system is authoritative and how Redis data is rebuilt or synchronized.

# 🗁 When Should You Denormalize?

Denormalization is appropriate when measured workload characteristics justify the trade-offs.

Common scenarios include:

| Scenario | Possible technique |
| --- | --- |
| Expensive repeated joins | Duplicate selected attributes |
| Repeated aggregations | Summary tables |
| Expensive reporting queries | Materialized views |
| Read-heavy dashboards | Precomputed read models |
| Frequently accessed related documents | Embedded documents |
| Repeated calculations | Stored calculated values |
| Search-oriented access | Dedicated search/read model |

### 🖆 Signs That Denormalization May Help

* A query is consistently expensive.
* The same aggregation is executed frequently.
* A read endpoint performs many costly joins.
* The application needs a specialized representation for reporting.
* Read latency is a measured bottleneck.
* The cost of maintaining duplicated data is acceptable.

# 🗁 When Should You Avoid Denormalization?

Avoid introducing redundancy when:

* The workload is small.
* Query performance is already acceptable.
* Data changes frequently.
* Consistency requirements are strict and synchronization is difficult.
* The duplicated data has no clearly defined source of truth.
* The application has not measured the actual bottleneck.
* A suitable index or query improvement can solve the problem.

Denormalization should not be the first response to every slow query.

# 🗁 Normalization, Denormalization, Caching, and Materialized Views

These concepts are related but different.

| Concept | Purpose |
| --- | --- |
| Normalization | Organize facts to reduce redundancy and anomalies |
| Denormalization | Introduce redundancy or precomputed data for specific workloads |
| Caching | Keep reusable data in a faster-access storage layer |
| Materialized view | Store the result of a database query |
| CQRS | Separate write and read models |

A materialized view can be a denormalized read representation.

A cache can hold denormalized data.

However, not every cache is a database denormalization, and not every denormalized design uses caching.

# 🗁 Measuring the Impact of Denormalization

Before changing the schema, measure the existing workload.

### 🖆 Examine Query Plans

Use PostgreSQL's `EXPLAIN ANALYZE`:

```sql
EXPLAIN ANALYZE
SELECT
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent
FROM customer AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
GROUP BY
    c.customer_id,
    c.customer_name;
```

Inspect:

* Execution time.
* Sequential scans.
* Index scans.
* Join methods.
* Actual row counts.
* Sort operations.
* Aggregate operations.
* Estimated versus actual row counts.

### 🖆 Compare Before and After

Measure:

* Read latency.
* Write latency.
* Database CPU usage.
* Disk I/O.
* Storage consumption.
* Cache hit rate where applicable.
* Update complexity.
* Data consistency.
* Maintenance cost.

A faster SELECT query is not automatically a better overall design if it creates expensive writes or difficult consistency problems.

# 🗁 Best Practices

* Start with a clear normalized data model.
* Identify the authoritative source of every fact.
* Measure query performance before introducing redundancy.
* Denormalize only the attributes or calculations that provide measurable benefits.
* Keep duplicated values semantically clear.
* Distinguish current values from historical snapshots.
* Use transactions when synchronous consistency is required.
* Use durable event processing when asynchronous read-model updates are appropriate.
* Make background processing idempotent.
* Monitor stale data and failed synchronization.
* Build reconciliation mechanisms for important derived data.
* Document triggers and other hidden update behavior.
* Re-evaluate denormalized structures as workloads evolve.

# 🗁 Practice Exercises

### 🖆 Exercise: E-Commerce Dashboard

Design a dashboard that displays:

* Customer name.
* Total orders.
* Total spending.
* Most recent order date.

The underlying database contains Customer, Orders, and OrderItem tables.

Determine:

* How to calculate the dashboard data using normalized tables.
* Which values could be precomputed.
* Whether a summary table or materialized view is appropriate.
* How the summary should be updated.
* How to handle duplicate event processing.

### 🖆 Exercise: Product Catalog

A product listing page frequently displays:

* Product name.
* Category name.
* Brand name.
* Current price.
* Average rating.
* Number of reviews.

Design a denormalized read model.

Explain:

* Which values should be copied or aggregated.
* Which source tables remain authoritative.
* How price changes affect the read model.
* How review updates affect the rating.
* How stale information should be handled.

### 🖆 Exercise: Historical Orders

An order contains a product name and price at the time of purchase.

The product's name and price may change later.

Determine:

* Which values should be stored in the order item.
* Why historical snapshots are useful.
* Whether copying these values is always an undesirable normalization violation.
* How to preserve accurate invoices.

### 🖆 Exercise: Performance Investigation

A dashboard query takes several seconds to execute.

Before denormalizing it, identify the measurements and database features you would investigate.

Consider:

* Indexes.
* Query plans.
* Join cardinality.
* Aggregation cost.
* Table statistics.
* Materialized views.
* Summary tables.
* Application caching.

# 🗁 Knowledge Check

* What is denormalization?
* Why might a database intentionally store redundant data?
* How does denormalization differ from normalization?
* What is a summary table?
* What is a materialized view?
* How does a materialized view differ from a regular view?
* Why does denormalization create consistency challenges?
* What is an update anomaly?
* What is eventual consistency?
* How can database transactions maintain consistency?
* What is the transactional outbox pattern?
* How does CQRS relate to denormalization?
* Is an index the same as denormalization?
* When should you avoid denormalization?
* Why should performance be measured before changing a schema?

# 🗁 Key Takeaways

* Denormalization deliberately introduces redundant or precomputed data to optimize specific workloads.
* It can reduce joins, repeated calculations, and aggregation costs.
* Common techniques include duplicated attributes, summary tables, materialized views, and embedded documents.
* Denormalization increases storage and maintenance requirements.
* Duplicated data needs a clearly defined source of truth and consistency strategy.
* Transactions, triggers, background workers, and reconciliation can help maintain derived data.
* CQRS can use denormalized read models, but the concepts are not identical.
* Indexing and query optimization should be considered before unnecessary duplication.
* Historical snapshots can be legitimate business facts rather than accidental redundancy.
* Denormalization should be guided by measured performance requirements.

# 🗁 Further Reading

* [Database Normalization — Wikipedia](https://en.wikipedia.org/wiki/Database_normalization)
* [PostgreSQL Documentation — Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
* [PostgreSQL Documentation — REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
* [Microsoft Learn — Database Design Basics](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics)
