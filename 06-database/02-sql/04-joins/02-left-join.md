# SQL LEFT JOIN

A **LEFT JOIN**, also called **LEFT OUTER JOIN**, combines rows from two tables while preserving every row from the left table.

It returns:

* All rows from the left table.
* Matching rows from the right table.
* NULL values for right-table columns when no matching record exists.

LEFT JOIN is especially useful when you need to retrieve all records from one table, even when related records do not exist in another table.

Common use cases include:

* Finding customers who have never placed an order.
* Listing all employees, including those without departments.
* Displaying all products, including products that have never been sold.
* Identifying records with missing relationships.
* Generating reports that include zero-activity records.
* Building dashboards with complete datasets.

# 🗁 Understanding LEFT JOIN

Consider an e-commerce database with two tables.

**customers**

| id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |
| 4 | David |

**orders**

| id | customer_id | total |
| ---: | ---: | ---: |
| 101 | 1 | 150.00 |
| 102 | 1 | 250.00 |
| 103 | 2 | 100.00 |

The customers table contains four customers, but only Alice and Bob have orders.

Suppose you want to retrieve every customer along with their orders.

Using INNER JOIN:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

This excludes Charlie and David because they have no matching orders.

Using LEFT JOIN:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

Result:

| name | order_id | total |
| --- | ---: | ---: |
| Alice | 101 | 150.00 |
| Alice | 102 | 250.00 |
| Bob | 103 | 100.00 |
| Charlie | NULL | NULL |
| David | NULL | NULL |

All customers appear in the result.

Charlie and David have NULL values in the order columns because they do not have matching orders.

# 🗁 LEFT JOIN Syntax

The basic syntax is:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
LEFT JOIN table2
    ON table1.related_column = table2.related_column;
```

You can also write:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
LEFT OUTER JOIN table2
    ON table1.related_column = table2.related_column;
```

`LEFT JOIN` and `LEFT OUTER JOIN` are equivalent in PostgreSQL.

Components:

| Component | Purpose |
| --- | --- |
| SELECT | Specifies the columns to retrieve |
| FROM | Defines the left table |
| LEFT JOIN | Defines the right table to join |
| ON | Specifies the matching condition |
| WHERE | Filters the resulting rows |

The table appearing after FROM is the **left table**.

The table appearing after LEFT JOIN is the **right table**.

# 🗁 Understanding the Left and Right Tables

The position of a table determines whether its unmatched rows are preserved.

Example:

```sql
SELECT *
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

Here:

* `customers` is the left table.
* `orders` is the right table.

Every customer is preserved.

Now reverse the tables:

```sql
SELECT *
FROM orders o
LEFT JOIN customers c
    ON o.customer_id = c.id;
```

Every order is preserved instead.

The direction of LEFT JOIN matters.

# 🗁 LEFT JOIN with Primary and Foreign Keys

LEFT JOIN commonly uses primary and foreign key relationships.

Consider these tables:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);
```

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    total NUMERIC(10, 2) NOT NULL
);
```

Retrieve all customers and their orders:

```sql
SELECT
    c.id AS customer_id,
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

The foreign key establishes the relationship between the tables.

However, LEFT JOIN does not require a declared foreign key. It only requires a valid join condition.

# 🗁 LEFT JOIN with WHERE

You can combine LEFT JOIN with WHERE to filter the resulting rows.

Example:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE c.name = 'Alice';
```

This returns Alice and her matching orders.

Another example:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE o.total > 100;
```

This returns only rows where the order total is greater than 100.

**Important:** The second query excludes customers without orders because `o.total` is NULL for unmatched rows. The WHERE condition evaluates to UNKNOWN for those rows, so they are filtered out.

This effectively removes the unmatched rows from the result.

# 🗁 Finding Records Without Matching Rows

One of the most useful applications of LEFT JOIN is finding records that do not have a related record.

For example, find customers who have never placed an order.

```sql
SELECT
    c.id,
    c.name,
    c.email
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE o.id IS NULL;
```

How it works:

* PostgreSQL preserves every customer.
* Matching orders are attached where available.
* Customers without orders receive NULL values for order columns.
* WHERE selects only rows where `o.id` is NULL.

Result:

| id | name | email |
| ---: | --- | --- |
| 3 | Charlie | <charlie@example.com> |
| 4 | David | <david@example.com> |

This technique is called an **anti-join pattern**.

You can also use NOT EXISTS for the same requirement:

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

Both approaches can be useful. PostgreSQL may optimize them using similar execution strategies.

# 🗁 LEFT JOIN with Multiple Tables

You can combine several tables while preserving rows from the first table.

Consider:

```text
customers
├── id
├── name
└── email

orders
├── id
├── customer_id
└── total

order_items
├── id
├── order_id
├── product_id
└── quantity

products
├── id
├── name
└── price
```

Retrieve all customers and any available order and product information:

```sql
SELECT
    c.name AS customer_name,
    o.id AS order_id,
    p.name AS product_name,
    oi.quantity
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
LEFT JOIN order_items oi
    ON o.id = oi.order_id
LEFT JOIN products p
    ON oi.product_id = p.id;
```

This query preserves customers even when they have no orders.

For customers with orders but no matching order items, the order information remains while order-item and product columns can be NULL.

The behavior of each join depends on its position and matching condition.

# 🗁 LEFT JOIN with Multiple Conditions

The ON clause can contain multiple conditions.

Example:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
   AND o.total > 100;
```

This preserves every customer but attaches only orders greater than 100.

Suppose Alice has two orders:

| id | customer_id | total |
| ---: | ---: | ---: |
| 101 | 1 | 150.00 |
| 102 | 1 | 80.00 |

The result contains Alice's order 101, but not order 102.

A customer without an order greater than 100 still appears with NULL order columns.

This is different from putting the condition in WHERE:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE o.total > 100;
```

The WHERE condition filters out unmatched rows.

**Key distinction:**

* A condition in ON controls which right-side rows qualify as matches.
* A condition in WHERE filters the final joined result.

This distinction is particularly important for outer joins.

# 🗁 LEFT JOIN with IS NULL

The IS NULL condition helps identify unmatched rows.

Example:

```sql
SELECT
    c.id,
    c.name
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE o.id IS NULL;
```

This returns customers without matching orders.

Use a right-table column that is guaranteed to be non-NULL for actual matching records, such as its primary key.

Avoid checking a nullable right-table column because a matching record could legitimately contain NULL in that column.

# 🗁 LEFT JOIN with COUNT

LEFT JOIN is useful for counting related records while keeping records with zero matches.

Example:

```sql
SELECT
    c.id,
    c.name,
    COUNT(o.id) AS total_orders
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
GROUP BY
    c.id,
    c.name;
```

Result:

| id | name | total_orders |
| ---: | --- | ---: |
| 1 | Alice | 2 |
| 2 | Bob | 1 |
| 3 | Charlie | 0 |
| 4 | David | 0 |

Notice that `COUNT(o.id)` is used instead of `COUNT(*)`.

Why?

An unmatched customer still produces one result row with NULL values for the order columns.

* `COUNT(*)` counts that joined row.
* `COUNT(o.id)` ignores the NULL order ID.

Therefore, `COUNT(o.id)` correctly returns zero for customers without orders.

# 🗁 LEFT JOIN with SUM and COALESCE

You can calculate totals while preserving records without matching rows.

Example:

```sql
SELECT
    c.id,
    c.name,
    COALESCE(SUM(o.total), 0) AS total_spent
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
GROUP BY
    c.id,
    c.name;
```

`SUM(o.total)` returns NULL when no non-NULL values exist.

`COALESCE` replaces that NULL with zero.

Example result:

| id | name | total_spent |
| ---: | --- | ---: |
| 1 | Alice | 400.00 |
| 2 | Bob | 100.00 |
| 3 | Charlie | 0.00 |
| 4 | David | 0.00 |

# 🗁 LEFT JOIN with ORDER BY

You can sort joined results using columns from either table.

Example:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
ORDER BY
    c.name ASC,
    o.total DESC;
```

To display customers without orders first:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
ORDER BY o.id NULLS FIRST;
```

PostgreSQL supports explicit NULL ordering through `NULLS FIRST` and `NULLS LAST`.

# 🗁 LEFT JOIN with LIMIT and OFFSET

LEFT JOIN can be combined with LIMIT and OFFSET.

Example:

```sql
SELECT
    c.name,
    o.id AS order_id
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
ORDER BY c.id, o.id
LIMIT 10 OFFSET 0;
```

This returns the first ten joined rows.

**Important:** Pagination applies to the joined result, not necessarily to unique customers.

If one customer has multiple orders, that customer can occupy multiple result rows.

When implementing customer-level pagination, select or paginate customers separately before joining their related data.

# 🗁 LEFT JOIN and NULL Values

A LEFT JOIN introduces NULL values for unmatched right-side columns.

Example:

```sql
SELECT
    c.name,
    o.id,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

For a customer without orders:

```text
name    | id   | total
--------|------|------
Charlie | NULL | NULL
```

These NULL values indicate that no matching order row was found.

They do not necessarily mean that the original orders table contains NULL values.

This distinction is important when filtering and aggregating joined results.

# 🗁 LEFT JOIN and Duplicate Rows

LEFT JOIN can produce multiple rows for one record in the left table.

This happens when multiple right-side records match the same left-side record.

Example:

**customers**

| id | name |
|---:|---|
| 1 | Alice |
| 2 | Bob |

**orders**

| id | customer_id |
| ---: | ---: |
| 101 | 1 |
| 102 | 1 |
| 103 | 1 |

Query:

```sql
SELECT
    c.name,
    o.id AS order_id
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

Result:

| name | order_id |
| --- | ---: |
| Alice | 101 |
| Alice | 102 |
| Alice | 103 |
| Bob | NULL |

Alice appears three times because three orders match her record.

Bob appears once with NULL order information.

This is normal one-to-many join behavior.

# 🗁 LEFT JOIN with DISTINCT

If you only need unique customers who have matching orders, use DISTINCT:

```sql
SELECT DISTINCT
    c.id,
    c.name
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

However, this query also includes customers without orders because it is a LEFT JOIN.

If you need only customers with orders, INNER JOIN is more appropriate.

Use DISTINCT only when duplicate result rows are genuinely unnecessary.

# 🗁 LEFT JOIN vs INNER JOIN

The primary difference is how unmatched left-side rows are handled.

| Feature | INNER JOIN | LEFT JOIN |
| --- | --- | --- |
| Matching rows | Included | Included |
| Unmatched left rows | Excluded | Included |
| Unmatched right rows | Excluded | Excluded |
| NULLs for unmatched right columns | No unmatched rows | Yes |
| Find left-side records without matches | Requires another technique | Commonly uses IS NULL |

**INNER JOIN example:**

```sql
SELECT
    c.name,
    o.id AS order_id
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

Only customers with matching orders appear.

**LEFT JOIN example:**

```sql
SELECT
    c.name,
    o.id AS order_id
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

Every customer appears, regardless of whether an order exists.

# 🗁 LEFT JOIN and NOT EXISTS

Both LEFT JOIN and NOT EXISTS can identify records without matching records.

Using LEFT JOIN:

```sql
SELECT
    c.id,
    c.name
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE o.id IS NULL;
```

Using NOT EXISTS:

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

Both express an anti-join requirement.

NOT EXISTS is often a particularly clear choice when the requirement is simply to find records with no related records.

PostgreSQL can optimize both approaches effectively.

# 🗁 LEFT JOIN Performance

LEFT JOIN performance depends on:

* Table size.
* Join conditions.
* Available indexes.
* Data distribution.
* Query selectivity.
* PostgreSQL query planner decisions.

Useful practices include:

**Index foreign key columns**

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

This can improve queries that join orders through `customer_id`.

PostgreSQL automatically creates indexes for primary keys and unique constraints, but not automatically for foreign key columns on the referencing table.

**Select only required columns**

Prefer:

```sql
SELECT
    c.name,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

Instead of retrieving every column using `SELECT *`.

**Keep join conditions accurate**

Incorrect join conditions can generate unexpectedly large result sets.

**Be careful with filters**

Moving a condition from ON to WHERE can change the behavior of LEFT JOIN.

**Inspect execution plans**

```sql
EXPLAIN
SELECT
    c.name,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

PostgreSQL may use Nested Loop, Hash Join, or Merge Join depending on the query and available statistics.

# 🗁 Common Mistakes

**Using WHERE to filter the right table unintentionally**

Incorrect when unmatched customers must remain:

```sql
SELECT
    c.name,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
WHERE o.total > 100;
```

This removes customers without orders.

Correct when the requirement is to preserve all customers but attach only qualifying orders:

```sql
SELECT
    c.name,
    o.total
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
   AND o.total > 100;
```

**Using COUNT(*) instead of COUNT(right_table.id)**

Incorrect for counting matching orders:

```sql
SELECT
    c.name,
    COUNT(*) AS total_orders
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
GROUP BY c.name;
```

A customer without orders can still have one NULL-extended joined row, so COUNT(*) returns 1.

Correct:

```sql
SELECT
    c.name,
    COUNT(o.id) AS total_orders
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id
GROUP BY c.id, c.name;
```

**Checking a nullable column for unmatched rows**

Incorrect if `o.status` can legitimately be NULL:

```sql
WHERE o.status IS NULL;
```

Prefer checking the right table's primary key:

```sql
WHERE o.id IS NULL;
```

**Assuming one row per left-side record**

Multiple matching right-side rows produce multiple result rows.

**Using DISTINCT to hide incorrect joins**

DISTINCT does not repair an incorrect relationship.

Inspect the ON condition and understand the expected cardinality.

**Confusing NULL with zero**

An unmatched record produces NULL values, not numeric zero.

Use COALESCE when a numeric default is required.

**Paginating joined rows instead of parent records**

LIMIT and OFFSET operate on the result rows. A one-to-many join can split a customer's orders across pages.

# 🗁 Practical Exercises

Use the following database tables:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT REFERENCES customers(id),
    order_date DATE DEFAULT CURRENT_DATE,
    total NUMERIC(10, 2) NOT NULL
);

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price NUMERIC(10, 2) NOT NULL
);

CREATE TABLE order_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT REFERENCES orders(id),
    product_id BIGINT REFERENCES products(id),
    quantity INTEGER NOT NULL
);
```

Insert sample data:

```sql
INSERT INTO customers (name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com'),
    ('David', 'david@example.com');

INSERT INTO orders (customer_id, total)
VALUES
    (1, 150.00),
    (1, 250.00),
    (2, 100.00);

INSERT INTO products (name, price)
VALUES
    ('Keyboard', 80.00),
    ('Mouse', 25.00),
    ('Monitor', 250.00);

INSERT INTO order_items (order_id, product_id, quantity)
VALUES
    (1, 1, 1),
    (1, 2, 2),
    (2, 3, 1);
```

**Exercise: Basic LEFT JOIN**

* Retrieve all customers and their order IDs.
* Retrieve all customers and their order totals.
* Include customers without orders.
* Compare the result with INNER JOIN.

**Exercise: Find Missing Relationships**

* Find customers who have never placed an order.
* Find products that have never appeared in an order item.
* Find orders that have no associated order items.

**Exercise: Filtering**

* Retrieve all customers and orders greater than 100.
* Preserve customers without qualifying orders.
* Compare placing the condition in ON and WHERE.

**Exercise: Aggregation**

* Count orders per customer.
* Calculate total spending per customer.
* Display zero for customers without orders.
* Count order items per order.

**Exercise: Multiple Tables**

* Retrieve all customers and their products.
* Include customers without orders.
* Include orders without order items where possible.
* Display customer names, order IDs, and product names.

**Exercise: NULL Handling**

* Identify unmatched customers.
* Use IS NULL and IS NOT NULL.
* Compare a nullable right-side column with its primary key.
* Use COALESCE to replace missing numeric values.

**Exercise: DISTINCT**

* Retrieve unique customers using LEFT JOIN.
* Compare the result with an INNER JOIN.
* Determine whether DISTINCT is necessary.

**Exercise: NOT EXISTS**

* Find customers without orders using LEFT JOIN.
* Solve the same problem using NOT EXISTS.
* Compare the two query structures.

**Exercise: Performance**

* Create an index on `orders.customer_id`.
* Execute EXPLAIN on a LEFT JOIN query.
* Inspect the execution plan.
* Compare query plans before and after adding the index.

# 🗁 Knowledge Check

* What is LEFT JOIN?
* What is the difference between LEFT JOIN and LEFT OUTER JOIN?
* Which table is preserved in a LEFT JOIN?
* What happens when no matching right-side record exists?
* Why does LEFT JOIN produce NULL values?
* How does LEFT JOIN differ from INNER JOIN?
* What is an anti-join?
* How can you find customers without orders?
* Why should you check a right-table primary key when searching for unmatched rows?
* What is the difference between placing a condition in ON and WHERE?
* Why can COUNT(*) produce unexpected results with LEFT JOIN?
* Why is COUNT(right_table.id) useful?
* How can COALESCE replace NULL with zero?
* Can LEFT JOIN return multiple rows for one left-side record?
* What is the difference between LEFT JOIN and NOT EXISTS?
* Does PostgreSQL automatically index foreign key columns?
* Why can LIMIT and OFFSET be problematic with one-to-many joins?
* Which join algorithms can PostgreSQL use?
* When should you use LEFT JOIN instead of INNER JOIN?
* How can LEFT JOIN help identify missing or incomplete data?

# 🗁 Key Takeaways

* LEFT JOIN preserves every row from the left table.
* Matching rows from the right table are included.
* Unmatched right-side columns contain NULL.
* LEFT JOIN and LEFT OUTER JOIN are equivalent.
* ON defines matching conditions.
* WHERE filters the final joined result.
* Conditions in ON and WHERE can produce different results.
* LEFT JOIN with IS NULL is a common anti-join pattern.
* NOT EXISTS is another way to find records without matches.
* COUNT(right_table.id) correctly counts matching records.
* COALESCE can replace NULL values with appropriate defaults.
* One-to-many relationships can produce multiple result rows.
* Appropriate indexes can improve join performance.
* LEFT JOIN is useful for reporting, auditing, and finding missing relationships.

# 🗁 Further Reading

* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — Subquery Expressions](https://www.postgresql.org/docs/current/functions-subquery.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
