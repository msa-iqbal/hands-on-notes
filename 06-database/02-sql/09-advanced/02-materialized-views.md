# Materialized Views

A **materialized view** is a database object that stores the result of a query physically so that the database can retrieve previously calculated results without executing the original query every time.

It is commonly used to improve query performance when working with:

* Large datasets.
* Complex table joins.
* Expensive aggregate calculations.
* Frequently requested reports.
* Repeated analytical queries.

Unlike an ordinary view, which generally stores a query definition, a materialized view stores the result produced by that query.

Materialized views are a database feature whose implementation and maintenance capabilities vary across database management systems.

# 🗁 How Materialized Views Work

A materialized view is created from a query that retrieves or calculates data from one or more database tables.

The database executes the query and stores its result.

When an application requests data from the materialized view, the database retrieves the stored result rather than necessarily executing the original query again.

A typical workflow involves:

* Defining a query that produces the required dataset.
* Creating a materialized view based on that query.
* Executing the defining query and storing its result.
* Accessing the stored results when needed.
* Refreshing the materialized view when its results need updating.

For example, an e-commerce application may frequently calculate total sales for every product.

If the `orders` table contains millions of records, calculating these totals repeatedly can consume considerable database resources.

A materialized view can store the aggregated results and make reporting queries more efficient.

# 🗁 View vs Materialized View

Both ordinary views and materialized views provide a reusable way to access data through a saved query.

However, they differ in how query results are handled.

| Feature | Ordinary View | Materialized View |
| --- | --- | --- |
| Stores query definition | Yes | Yes |
| Physically stores query results | Generally no | Yes |
| Data retrieval | Evaluates the underlying query when accessed | Reads stored query results |
| Query performance | Depends on the underlying query and optimization | Can be faster for expensive queries |
| Data freshness | Generally reflects current underlying data when queried | Depends on its refresh strategy |
| Storage requirement | Usually minimal additional storage | Requires storage for query results |
| Maintenance | Generally no manual refresh | Requires refresh or maintenance |
| Indexing | Depends on database-specific features | Depends on database-specific support |

# 🗁 General Conceptual Structure

A materialized view represents a stored result of a query.

The following pseudocode illustrates the concept:

```text
CREATE MATERIALIZED VIEW view_name
AS
    SELECT
        grouping_column,
        AGGREGATE_FUNCTION(value_column)
    FROM source_table
    GROUP BY grouping_column;
```

This is conceptual pseudocode, not a guarantee of portable SQL syntax.

The actual creation statement and supported features depend on the database management system.

# 🗁 Practical Example

Imagine an e-commerce database with an `orders` table:

```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    customer_id INTEGER,
    total_amount DECIMAL(10, 2),
    order_status VARCHAR(30),
    created_at TIMESTAMP
);
```

A reporting application frequently needs total completed sales grouped by customer.

The query might look like this:

```sql
SELECT
    customer_id,
    SUM(total_amount) AS total_sales
FROM orders
WHERE order_status = 'completed'
GROUP BY customer_id;
```

For a large dataset, executing this aggregation repeatedly may be expensive.

A materialized view can store the results of this query so reporting applications can retrieve the precomputed totals.

The exact statement used to create and access that materialized view depends on the database system.

# 🗁 Materialized View Refresh

A materialized view contains stored results. These results do not necessarily change automatically when the underlying tables are modified.

Consider the following situation:

* A materialized view stores total sales for each customer.
* A new completed order is inserted into the `orders` table.
* The stored materialized-view result may still contain the previous total.
* A refresh operation updates the stored result using the defining query or another supported maintenance mechanism.

A **refresh** is the process of updating a materialized view so that its stored results reflect the underlying data according to the database's refresh behavior.

# 🗁 Refresh Strategies

Database systems may provide different strategies for maintaining materialized-view results.

**Complete refresh**

* Re-executes the defining query.
* Rebuilds or replaces the stored result.
* May require substantial resources for large datasets.
* Is relatively straightforward conceptually.

**Incremental refresh**

* Updates only the affected portions of the stored result.
* Can reduce the amount of work required.
* Requires mechanisms to identify changes in underlying data.
* Is not supported in the same way by every database system.

**Scheduled refresh**

* Refreshes the materialized view at predefined intervals.
* Useful for reports that do not require continuously updated results.
* Can be coordinated with database or external scheduling systems.

**On-demand refresh**

* Refreshes the materialized view when requested.
* Useful when updates are required after particular operations or events.
* Gives applications or administrators more control over data freshness.

The available strategies, scheduling capabilities, and refresh behavior depend on the database engine.

# 🗁 Data Freshness and Consistency

Data freshness describes how closely the stored results of a materialized view reflect the latest changes in the underlying data.

A materialized view may be:

* Up to date immediately after a refresh.
* Slightly outdated when refreshed periodically.
* Significantly outdated when refresh operations are infrequent.

For example, a daily sales report may only need to be refreshed once every day.

However, a financial dashboard displaying near-real-time account information may require a different data-maintenance strategy.

When designing a materialized-view solution, consider:

* How frequently underlying data changes.
* How quickly changes must appear in reports.
* How expensive refresh operations are.
* Whether users can tolerate temporarily outdated results.
* Whether the database supports incremental maintenance.

A materialized view should be designed around the application's data-freshness requirements rather than assuming that stored results are always current.

# 🗁 Indexing Materialized Views

A materialized view stores data physically, so some database systems allow indexes to be created on its stored results.

An index can improve retrieval performance when applications frequently:

* Filter materialized-view data.
* Search using specific columns.
* Sort results.
* Join the materialized view with other tables.

For example, imagine a materialized view containing customer sales totals.

An index on `customer_id` may improve queries that frequently retrieve sales information for a particular customer.

However, indexes introduce additional storage and maintenance overhead.

The database's indexing capabilities and restrictions for materialized views must be considered before implementation.

# 🗁 Advantages of Materialized Views

**Improved query performance**

Expensive calculations and aggregations can be performed during refresh rather than every time a report is requested.

**Reduced repeated computation**

Frequently requested results can be stored and reused.

**Reporting optimization**

Materialized views are useful for dashboards, business intelligence, and analytical reporting.

**Reduced database workload**

Applications can retrieve precomputed results instead of repeatedly executing expensive queries.

**Simplified reporting queries**

Applications can access prepared datasets rather than repeatedly writing complex joins and aggregations.

**Predictable analytical workloads**

Precomputed results can help reduce the cost of frequently executed reporting queries.

# 🗁 Disadvantages of Materialized Views

**Additional storage**

Stored query results require physical database storage.

**Data freshness**

Results may become outdated when underlying tables change.

**Refresh overhead**

Refreshing a materialized view consumes database resources such as CPU, memory, and disk I/O.

**Maintenance complexity**

Large materialized views require an appropriate refresh strategy.

**Index maintenance**

Indexes on materialized views introduce additional storage and maintenance costs.

**Database dependency**

Materialized-view capabilities, syntax, and refresh behavior vary between database systems.

# 🗁 Materialized Views vs Summary Tables

Materialized views and summary tables can both store precomputed results, but they are different database concepts.

| Feature | Materialized View | Summary Table |
| --- | --- | --- |
| Definition | Database object based on a stored query | Ordinary table containing summarized data |
| Physical storage | Stores query results | Stores explicitly managed rows |
| Maintenance | Database-specific refresh mechanisms | Application logic, SQL statements, or scheduled jobs |
| Query definition | Associated with the materialized view | Usually maintained separately |
| Flexibility | Depends on database implementation | Highly flexible |
| Portability | Varies by database system | Ordinary tables are widely supported |

A summary table may be more appropriate when an application needs complete control over how individual records are inserted, updated, deleted, and aggregated.

A materialized view may be preferable when the database provides suitable built-in mechanisms for storing and refreshing query results.

# 🗁 Common Use Cases

**Business intelligence**

* Sales reports.
* Revenue summaries.
* Customer analytics.
* Product performance reports.

**E-commerce systems**

* Daily sales totals.
* Product popularity.
* Customer purchase summaries.
* Inventory reporting.

**Financial applications**

* Account summaries.
* Transaction aggregations.
* Periodic financial reports.

**Monitoring systems**

* Aggregated application metrics.
* Historical usage statistics.
* System performance summaries.

**Data warehouses**

* Precomputed analytical datasets.
* Reporting dimensions.
* Aggregated fact data.

# 🗁 Materialized Views vs Caching

Materialized views and caching both reduce repeated computation, but they operate at different levels.

| Feature | Materialized View | Cache |
| --- | --- | --- |
| Main purpose | Store precomputed database query results | Store frequently accessed data |
| Storage location | Database-managed storage | Memory or an external caching system |
| Data source | Database query | Application or another data source |
| Maintenance | Database-specific refresh mechanisms | Cache expiration, invalidation, or updates |
| Typical use | Reporting and analytical queries | Frequently accessed application data |

Materialized views are particularly useful when expensive database queries need reusable stored results.

Caching is often more suitable for frequently requested application data that benefits from fast access outside the normal query execution path.

Both techniques can be used together in the same architecture.

# 🗁 Best Practices

* Use materialized views for expensive queries that are executed frequently.
* Choose a refresh strategy based on application freshness requirements.
* Avoid refreshing large materialized views unnecessarily.
* Schedule refresh operations during suitable periods when possible.
* Create indexes based on actual query patterns.
* Monitor refresh duration and resource consumption.
* Evaluate incremental maintenance where supported.
* Document how and when each materialized view is refreshed.
* Consider whether an ordinary view or direct query would be sufficient.
* Consider summary tables when more control over data maintenance is required.
* Measure performance before and after introducing materialized views.
* Review the database engine's specific implementation and limitations.

# 🗁 Practice Exercises

**Beginner**

* Explain what a materialized view is.
* Describe the difference between an ordinary view and a materialized view.
* Explain why materialized views require additional storage.
* Describe why materialized-view results can become outdated.

**Intermediate**

* Design a materialized view conceptually for total sales grouped by customer.
* Explain the purpose of refreshing a materialized view.
* Compare complete refresh and incremental refresh.
* Explain when a summary table might be more appropriate.
* Describe how indexing can improve materialized-view retrieval.

**Advanced**

* Design a materialized-view strategy for a reporting dashboard.
* Create a refresh strategy for a system with millions of orders.
* Explain the trade-off between data freshness and query performance.
* Compare materialized views and caching in a large application.
* Evaluate whether a materialized view, summary table, or ordinary view is the best solution for a reporting requirement.

# 🗁 Knowledge Check

* What is a materialized view?
* How does it differ from an ordinary view?
* Why does a materialized view require physical storage?
* What happens when the underlying tables change?
* What is a materialized-view refresh?
* What is the difference between complete and incremental refresh?
* Why is data freshness important?
* How can indexes improve materialized-view performance?
* What are the advantages and disadvantages of materialized views?
* When should you use a materialized view instead of a summary table?
* How are materialized views different from caching?
* Why should materialized-view implementation be studied separately for each database system?

# 🗁 Key Takeaways

* A materialized view stores the result of a database query physically.
* It can improve performance for frequently executed and expensive queries.
* Unlike an ordinary view, its stored results may become outdated.
* Refreshing updates stored results according to the database's supported maintenance mechanism.
* Complete and incremental refresh are different approaches to maintaining stored results.
* Indexes can improve retrieval performance where supported.
* Materialized views introduce storage and maintenance overhead.
* Their syntax, refresh capabilities, and implementation vary across database systems.
* Database-specific implementation details belong in the documentation for the relevant database engine.

# 🗁 Further Learning

* [ISO/IEC 9075 — SQL Standard](https://www.iso.org/standard/76583.html)
* [PostgreSQL Documentation — Materialized Views](https://www.postgresql.org/docs/current/rules-materializedviews.html)
* [PostgreSQL Documentation — REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-refreshmaterializedview.html)
* [Oracle Database Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/)
* [Microsoft Learn — Indexed Views](https://learn.microsoft.com/en-us/sql/relational-databases/views/create-indexed-views)
