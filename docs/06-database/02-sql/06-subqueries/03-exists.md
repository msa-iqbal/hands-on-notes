# SQL EXISTS and NOT EXISTS

`EXISTS` and `NOT EXISTS` are SQL subquery operators used to determine whether a subquery returns at least one row.

They are commonly used to check relationships between tables without retrieving the matching rows themselves.

* `EXISTS` returns TRUE when the subquery returns at least one row.
* `NOT EXISTS` returns TRUE when the subquery returns no rows.

In PostgreSQL, these operators are especially useful for:

* Finding records with related records.
* Finding records without related records.
* Checking whether customers have placed orders.
* Finding departments with employees.
* Identifying orphaned records.
* Filtering data based on relationships.
* Implementing semi-join and anti-join patterns.

# 🗁 Understanding EXISTS

The basic syntax is:

```sql
SELECT columns
FROM table_name
WHERE EXISTS (
    SELECT 1
    FROM another_table
    WHERE condition
);
```

The inner query determines whether at least one matching row exists.

The value selected by the subquery does not matter. PostgreSQL only checks whether the subquery produces rows.

For example:

```sql
SELECT *
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.id = e.department_id
);
```

This returns employees whose department exists.

The condition:

```sql
d.id = e.department_id
```

connects the inner query to the outer query.

The subquery is correlated because it references `e.department_id`.

# 🗁 Sample Database

Use the following tables for the examples.

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary NUMERIC(12, 2) NOT NULL,
    department_id BIGINT REFERENCES departments(id)
);

CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    amount NUMERIC(12, 2) NOT NULL,
    order_date DATE NOT NULL
);
```

Insert departments:

```sql
INSERT INTO departments (name)
VALUES
    ('Engineering'),
    ('Marketing'),
    ('Finance'),
    ('Human Resources');
```

Insert employees:

```sql
INSERT INTO employees (name, salary, department_id)
VALUES
    ('Alice', 80000, 1),
    ('Bob', 65000, 1),
    ('Charlie', 55000, 2),
    ('David', 90000, 3),
    ('Emma', 70000, 3);
```

Insert customers:

```sql
INSERT INTO customers (name)
VALUES
    ('John'),
    ('Sarah'),
    ('Michael'),
    ('Emily'),
    ('Daniel');
```

Insert orders:

```sql
INSERT INTO orders (customer_id, amount, order_date)
VALUES
    (1, 250.00, '2026-01-10'),
    (1, 150.00, '2026-01-15'),
    (2, 500.00, '2026-02-05'),
    (3, 120.00, '2026-02-12'),
    (3, 300.00, '2026-02-20');
```

In this dataset:

* John has two orders.
* Sarah has one order.
* Michael has two orders.
* Emily has no orders.
* Daniel has no orders.
* Human Resources has no employees.

# 🗁 EXISTS: Find Records with Matching Rows

Find customers who have placed at least one order:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Expected result:

| id | name |
| ---: | --- |
| 1 | John |
| 2 | Sarah |
| 3 | Michael |

The inner query checks whether an order exists for each customer.

A customer appears in the result even if they have multiple orders. EXISTS does not multiply the outer rows.

**Find departments containing employees**

```sql
SELECT
    d.id,
    d.name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

This returns Engineering, Marketing, and Finance.

Human Resources is excluded because it has no employees.

**Find employees belonging to existing departments**

```sql
SELECT
    e.id,
    e.name,
    e.department_id
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.id = e.department_id
);
```

A foreign key normally guarantees this relationship in the sample schema, but EXISTS is useful when working with legacy or loosely constrained data.

# 🗁 NOT EXISTS: Find Records Without Matching Rows

`NOT EXISTS` returns TRUE when the subquery produces no rows.

Find customers who have never placed an order:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Expected result:

| id | name |
|---:|---|
| 4 | Emily |
| 5 | Daniel |

The inner query finds no matching orders for these customers.

**Find departments without employees**

```sql
SELECT
    d.id,
    d.name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

Expected result:

| id | name |
|---:|---|
| 4 | Human Resources |

**Find employees without matching orders**

If an employee-related orders table exists, the same pattern can identify employees who have never generated an order.

```sql
SELECT
    e.id,
    e.name
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM employee_orders o
    WHERE o.employee_id = e.id
);
```

This example assumes an `employee_orders` table with an `employee_id` column.

# 🗁 EXISTS with Additional Conditions

EXISTS can contain multiple conditions.

Find customers who have placed an order worth more than 300:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
      AND o.amount > 300
);
```

Find customers who placed an order during February 2026:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
      AND o.order_date >= DATE '2026-02-01'
      AND o.order_date < DATE '2026-03-01'
);
```

Find customers who have at least one order above their average order amount:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
      AND o.amount > (
          SELECT AVG(o2.amount)
          FROM orders o2
          WHERE o2.customer_id = c.id
      )
);
```

This example contains a nested correlated subquery.

# 🗁 EXISTS with UPDATE

EXISTS can control which records are updated.

Add an account status column:

```sql
ALTER TABLE customers
ADD COLUMN account_status VARCHAR(20)
DEFAULT 'inactive';
```

Mark customers with orders as active:

```sql
UPDATE customers c
SET account_status = 'active'
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Mark customers without orders as inactive:

```sql
UPDATE customers c
SET account_status = 'inactive'
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

You can also update all customers in one statement:

```sql
UPDATE customers c
SET account_status = CASE
    WHEN EXISTS (
        SELECT 1
        FROM orders o
        WHERE o.customer_id = c.id
    )
    THEN 'active'
    ELSE 'inactive'
END;
```

# 🗁 EXISTS with DELETE

EXISTS and NOT EXISTS can identify records to delete.

Delete orders belonging to customers who no longer exist:

```sql
DELETE FROM orders o
WHERE NOT EXISTS (
    SELECT 1
    FROM customers c
    WHERE c.id = o.customer_id
);
```

With an enforced foreign key, such orphaned orders cannot normally exist. This pattern is useful for cleanup in databases without appropriate referential constraints.

Delete customers who have never placed an order:

```sql
DELETE FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Before deleting production records, inspect the target rows:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

You can execute a deletion inside a transaction and verify the affected rows before committing.

```sql
BEGIN;

DELETE FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
)
RETURNING id, name;

-- COMMIT;
-- ROLLBACK;
```

Choose `COMMIT` to retain the changes or `ROLLBACK` to undo them.

# 🗁 EXISTS vs IN

Both EXISTS and IN can filter rows based on values returned by a subquery.

**Using IN**

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE c.id IN (
    SELECT o.customer_id
    FROM orders o
);
```

**Using EXISTS**

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Both return customers who have orders.

However, their NULL semantics differ.

**Important NULL behavior with NOT IN**

Consider:

```sql
SELECT 1
WHERE 5 NOT IN (1, 2, NULL);
```

This does not return a row.

The presence of NULL makes the comparison unknown when no equal value is found.

By contrast:

```sql
SELECT 1
WHERE NOT EXISTS (
    SELECT 1
    FROM (VALUES (1), (2), (NULL)) AS values_table(value)
    WHERE values_table.value = 5
);
```

This returns a row because no value satisfies the equality condition.

For anti-join requirements, `NOT EXISTS` is generally safer than `NOT IN` when the subquery's result may contain NULL.

| Feature | EXISTS | IN |
| --- | --- | --- |
| Main purpose | Check matching rows | Check value membership |
| Correlation | Commonly correlated | Can be correlated or independent |
| NULL behavior | Based on whether rows satisfy the condition | Can produce UNKNOWN |
| Duplicate matching values | Do not change existence | Do not change membership |
| Common use | Relationship checks | Value comparisons |

# 🗁 EXISTS vs JOIN

EXISTS and JOIN can sometimes produce equivalent results, but their behavior differs.

**Using EXISTS**

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

**Using INNER JOIN**

```sql
SELECT
    c.id,
    c.name
FROM customers c
INNER JOIN orders o
    ON o.customer_id = c.id;
```

The JOIN returns one row for every matching order.

A customer with two orders appears twice.

EXISTS returns each qualifying customer once because it only checks whether a match exists.

You could remove duplicates with DISTINCT:

```sql
SELECT DISTINCT
    c.id,
    c.name
FROM customers c
INNER JOIN orders o
    ON o.customer_id = c.id;
```

However, when the requirement is simply to check whether related rows exist, EXISTS expresses the intention more directly.

# 🗁 Semi-Joins

A semi-join returns rows from one table when matching rows exist in another table.

It returns columns from the left-side relation without multiplying its rows based on the number of matches.

SQL commonly expresses a semi-join using EXISTS.

Example:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Conceptually:

```text
Customers
    |
    | Check matching orders
    |
    +---- Matching customer IDs
    |
Return each qualifying customer once
```

A semi-join is useful when the related table is only needed to determine whether a relationship exists.

PostgreSQL may implement suitable EXISTS queries using a physical semi-join strategy.

# 🗁 Anti-Joins

An anti-join returns rows from one table when no matching rows exist in another table.

SQL commonly expresses an anti-join using NOT EXISTS.

Example:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Conceptually:

```text
Customers
    |
    | Check matching orders
    |
    +---- No matching customer ID
    |
Return customers without orders
```

Anti-joins are useful for:

* Finding customers without orders.
* Finding products without sales.
* Finding departments without employees.
* Finding users without login activity.
* Identifying missing relationships.
* Detecting incomplete data.

PostgreSQL can implement suitable NOT EXISTS queries using a physical anti-join strategy.

# 🗁 EXISTS with Multiple Tables

The subquery can contain joins between multiple tables.

Suppose you want to find customers who purchased a product from a particular category.

Assume these additional tables:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    category VARCHAR(100) NOT NULL
);

CREATE TABLE order_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT REFERENCES orders(id),
    product_id BIGINT REFERENCES products(id),
    quantity INTEGER NOT NULL
);
```

Find customers who purchased products in the Electronics category:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    INNER JOIN order_items oi
        ON oi.order_id = o.id
    INNER JOIN products p
        ON p.id = oi.product_id
    WHERE o.customer_id = c.id
      AND p.category = 'Electronics'
);
```

Find customers who have never purchased products in that category:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    INNER JOIN order_items oi
        ON oi.order_id = o.id
    INNER JOIN products p
        ON p.id = oi.product_id
    WHERE o.customer_id = c.id
      AND p.category = 'Electronics'
);
```

The outer customer query only returns customers satisfying the existence condition.

# 🗁 EXISTS with CTEs

A common table expression can make complex existence checks easier to understand.

Find customers who have placed orders:

```sql
WITH customers_with_orders AS (
    SELECT DISTINCT customer_id
    FROM orders
)
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM customers_with_orders cwo
    WHERE cwo.customer_id = c.id
);
```

You can also use a CTE to prepare a filtered dataset:

```sql
WITH expensive_orders AS (
    SELECT
        id,
        customer_id,
        amount
    FROM orders
    WHERE amount >= 300
)
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM expensive_orders eo
    WHERE eo.customer_id = c.id
);
```

CTEs can improve readability, especially when the matching logic involves multiple tables or conditions.

# 🗁 Performance and Indexing

EXISTS is often efficient because the database only needs to establish whether a qualifying row exists.

Once existence is established, additional matching rows are not necessary for the logical result.

However, actual execution depends on the query planner, table sizes, statistics, indexes, and query conditions.

**Index the relationship column**

For customer-order checks:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

For employee-department checks:

```sql
CREATE INDEX idx_employees_department_id
ON employees(department_id);
```

**Use composite indexes for additional filters**

Suppose you frequently check whether a customer has placed an order above a particular amount:

```sql
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
      AND o.amount > 300
);
```

A composite index may help:

```sql
CREATE INDEX idx_orders_customer_amount
ON orders(customer_id, amount);
```

The most suitable index depends on query patterns and data distribution.

**Inspect the execution plan**

```sql
EXPLAIN ANALYZE
SELECT
    c.id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

Review:

* Whether PostgreSQL uses an index.
* Whether a nested-loop, hash, or merge strategy is selected.
* Actual execution time.
* Estimated and actual row counts.
* The number of loops.
* Buffer activity when using `EXPLAIN (ANALYZE, BUFFERS)`.

Do not assume EXISTS is always faster than JOIN or IN. Compare execution plans using representative data.

# 🗁 Common Mistakes

**Selecting unnecessary columns inside EXISTS**

This works:

```sql
WHERE EXISTS (
    SELECT *
    FROM orders o
    WHERE o.customer_id = c.id
)
```

However, this is usually clearer:

```sql
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
)
```

The selected value does not affect the existence test.

**Confusing EXISTS with retrieving matching records**

EXISTS only determines whether matching rows exist. It does not automatically return columns from the subquery.

Use JOIN or LATERAL when you need related columns.

**Using NOT IN with nullable values**

A NULL in the subquery result can make NOT IN behave unexpectedly.

Consider NOT EXISTS when checking for missing relationships.

**Ignoring correlation conditions**

Without the relationship condition, a subquery may check whether any row exists anywhere in the inner table rather than whether a related row exists for the current outer row.

**Assuming EXISTS returns one matching row**

EXISTS returns a Boolean condition. It does not return the matching record.

**Using DISTINCT unnecessarily**

EXISTS already avoids multiplying outer rows because of multiple inner matches.

**Ignoring indexes**

Large relationship tables may benefit from indexes on the columns used in correlated conditions.

# 🗁 Practical Exercises

Use the sample database and write queries for the following requirements.

**EXISTS exercises**

* Find customers who have placed at least one order.
* Find departments that have employees.
* Find customers with an order above 200.
* Find customers who placed an order during February 2026.
* Find customers who purchased an Electronics product.
* Find employees whose department exists.
* Find customers who have at least one order above their average order amount.

**NOT EXISTS exercises**

* Find customers who have never placed an order.
* Find departments without employees.
* Find products that have never been purchased.
* Find customers who have never purchased an Electronics product.
* Find employees without matching records in a test dataset.
* Find orders without matching customers in a dataset without enforced foreign keys.

**Comparison exercises**

* Write a customer-order query using EXISTS.
* Rewrite it using INNER JOIN.
* Compare the returned rows.
* Rewrite the query using IN.
* Compare NOT EXISTS with NOT IN when NULL values are present.
* Explain why DISTINCT may be necessary for the JOIN version.

**Modification exercises**

* Update customer statuses using EXISTS.
* Update customer statuses using NOT EXISTS.
* Delete customers without orders in a transaction.
* Inspect the affected records using RETURNING.
* Roll back the transaction and verify the original data.

**Performance exercises**

* Create an index on orders.customer_id.
* Create a composite index on orders(customer_id, amount).
* Run EXPLAIN ANALYZE for existence queries.
* Compare plans with and without indexes.
* Compare EXISTS and JOIN using a larger dataset.

# 🗁 Knowledge Check

* What does EXISTS evaluate?
* What does NOT EXISTS evaluate?
* Does EXISTS return matching rows?
* Why is SELECT 1 commonly used inside EXISTS?
* What is a correlated subquery?
* How can EXISTS find customers with orders?
* How can NOT EXISTS find customers without orders?
* What is a semi-join?
* What is an anti-join?
* How does EXISTS differ from INNER JOIN?
* Why can INNER JOIN produce duplicate outer records?
* How does EXISTS differ from IN?
* Why can NOT IN behave unexpectedly when NULL values exist?
* Can EXISTS be used inside UPDATE and DELETE?
* How can EXISTS work with multiple joined tables?
* What indexes can improve correlated existence checks?
* How can EXPLAIN ANALYZE help investigate performance?

# 🗁 Key Takeaways

* EXISTS checks whether a subquery returns at least one row.
* NOT EXISTS checks whether a subquery returns no rows.
* The selected columns inside EXISTS do not affect its Boolean result.
* Correlated EXISTS queries commonly reference outer-table columns.
* EXISTS is useful for relationship checks without retrieving related records.
* NOT EXISTS is a natural way to identify missing relationships.
* EXISTS commonly represents a semi-join.
* NOT EXISTS commonly represents an anti-join.
* JOINs can produce duplicate outer rows when multiple matching records exist.
* NOT EXISTS avoids the NULL-related pitfalls associated with NOT IN in many anti-join scenarios.
* Indexes on relationship columns can improve query performance.
* PostgreSQL's query planner determines the physical execution strategy.

# 🗁 Further Reading

* [PostgreSQL Documentation — Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
* [PostgreSQL Documentation — EXISTS](https://www.postgresql.org/docs/current/functions-subquery.html#FUNCTIONS-SUBQUERY-EXISTS)
* [PostgreSQL Documentation — IN and NOT IN](https://www.postgresql.org/docs/current/functions-subquery.html#FUNCTIONS-SUBQUERY-IN)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
