# SQL INNER JOIN

An **INNER JOIN** is used to combine rows from two or more tables based on a related column.

It returns only the rows that satisfy the specified join condition.

In relational databases, information is commonly distributed across multiple tables to reduce duplication and maintain relationships.

For example, an e-commerce database might store customers and their orders separately:

**customers**

| id | name | email |
| ---: | --- | --- |
| 1 | Alice | <alice@example.com> |
| 2 | Bob | <bob@example.com> |
| 3 | Charlie | <charlie@example.com> |

**orders**

| id | customer_id | total |
| ---: | ---: | ---: |
| 101 | 1 | 150.00 |
| 102 | 1 | 250.00 |
| 103 | 2 | 100.00 |
| 104 | 5 | 300.00 |

The `customers` table stores customer information.

The `orders` table stores orders and references customers through `customer_id`.

To retrieve customer names alongside their orders, you can use INNER JOIN.

# 🗁 Why INNER JOIN Is Needed

Suppose you want to retrieve:

* Customer names.
* Order IDs.
* Order totals.

These values exist in different tables.

You could execute separate queries:

```sql
SELECT *
FROM customers;
```

```sql
SELECT *
FROM orders;
```

However, this requires the application to match related records itself.

INNER JOIN allows PostgreSQL to combine related records directly.

```sql
SELECT
    customers.name,
    orders.id AS order_id,
    orders.total
FROM customers
INNER JOIN orders
    ON customers.id = orders.customer_id;
```

Result:

| name | order_id | total |
| --- | ---: | ---: |
| Alice | 101 | 150.00 |
| Alice | 102 | 250.00 |
| Bob | 103 | 100.00 |

Charlie does not appear because Charlie has no matching order.

Order 104 does not appear because its `customer_id` does not match any customer.

Only matching records are returned.

# 🗁 INNER JOIN Syntax

The basic syntax is:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
INNER JOIN table2
    ON table1.related_column = table2.related_column;
```

Components:

| Component | Purpose |
| --- | --- |
| SELECT | Specifies the columns to retrieve |
| FROM | Specifies the primary table |
| INNER JOIN | Specifies the table to combine |
| ON | Defines the relationship between records |
| WHERE | Optionally filters the joined result |

The `ON` condition determines which rows match.

# 🗁 INNER JOIN with Primary and Foreign Keys

INNER JOIN commonly uses relationships established through primary and foreign keys.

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
    customer_id BIGINT NOT NULL,
    total NUMERIC(10, 2) NOT NULL,

    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(id)
);
```

Here:

* `customers.id` is the primary key.
* `orders.customer_id` is the foreign key.
* One customer can have multiple orders.
* Each order belongs to one customer.

Join the tables:

```sql
SELECT
    customers.id AS customer_id,
    customers.name,
    orders.id AS order_id,
    orders.total
FROM customers
INNER JOIN orders
    ON customers.id = orders.customer_id;
```

The join condition connects the primary key of `customers` with the foreign key of `orders`.

**Important:** INNER JOIN does not require an explicitly declared foreign key. It can join tables using any valid condition. However, primary and foreign keys are commonly used to represent relational connections.

# 🗁 Understanding the ON Condition

The `ON` clause specifies how rows from two tables are related.

Example:

```sql
SELECT *
FROM customers
INNER JOIN orders
    ON customers.id = orders.customer_id;
```

This condition:

```sql
customers.id = orders.customer_id
```

means PostgreSQL should match customer records with order records whose `customer_id` references that customer.

Consider:

**customers**

| id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

**orders**

| id | customer_id |
| ---: | ---: |
| 101 | 1 |
| 102 | 1 |
| 103 | 2 |

Matching relationships:

| customers.id | orders.customer_id | Result |
| ---: | ---: | --- |
| 1 | 1 | Match |
| 1 | 1 | Match |
| 2 | 2 | Match |
| 3 | No match | Excluded |

The result contains three rows.

# 🗁 INNER JOIN with Table Aliases

Aliases provide shorter names for tables.

Instead of writing full table names repeatedly:

```sql
SELECT
    customers.name,
    orders.id,
    orders.total
FROM customers
INNER JOIN orders
    ON customers.id = orders.customer_id;
```

You can write:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers AS c
INNER JOIN orders AS o
    ON c.id = o.customer_id;
```

Here:

* `c` is an alias for `customers`.
* `o` is an alias for `orders`.

Aliases make complex queries easier to read.

The `AS` keyword is optional for table aliases:

```sql
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

# 🗁 INNER JOIN with WHERE

You can combine INNER JOIN with WHERE to filter matching records.

Example:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
WHERE o.total > 150;
```

This returns only matching customer orders whose total is greater than 150.

You can also filter customers:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
WHERE c.name = 'Alice';
```

This returns Alice's matching orders.

Multiple conditions can be combined:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
WHERE o.total >= 100
  AND c.name <> 'Bob';
```

# 🗁 INNER JOIN with Multiple Tables

You can join more than two tables in one query.

Consider an e-commerce database:

```text
customers
├── id
├── name
└── email

orders
├── id
├── customer_id
├── order_date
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

Relationships:

* A customer can have multiple orders.
* An order can have multiple order items.
* Each order item references a product.

Retrieve customer orders and product details:

```sql
SELECT
    c.name AS customer_name,
    o.id AS order_id,
    p.name AS product_name,
    oi.quantity,
    p.price
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
INNER JOIN order_items oi
    ON o.id = oi.order_id
INNER JOIN products p
    ON oi.product_id = p.id;
```

This query combines four tables.

The result contains matching customer, order, order item, and product records.

Example result:

| customer_name | order_id | product_name | quantity | price |
| --- | ---: | --- | ---: | ---: |
| Alice | 101 | Keyboard | 1 | 80.00 |
| Alice | 101 | Mouse | 2 | 25.00 |
| Bob | 102 | Monitor | 1 | 250.00 |

If any required relationship does not match, the corresponding joined row is excluded.

# 🗁 INNER JOIN with Multiple Conditions

The ON clause can contain more than one condition.

Example:

```sql
SELECT
    e.name AS employee_name,
    d.name AS department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id
   AND d.is_active = TRUE;
```

This joins employees to departments and matches only active departments.

You can also use logical operators:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id
   AND e.company_id = d.company_id;
```

Both department and company identifiers must match.

**Important:** Conditions in ON and WHERE can have different effects when using outer joins. For INNER JOIN, moving a filtering condition between ON and WHERE generally produces the same matching result, although the distinction remains useful for query organization and becomes important with outer joins.

# 🗁 INNER JOIN Using USING

When both tables contain a column with the same name, PostgreSQL supports the `USING` syntax.

Example:

```sql
SELECT *
FROM customers
INNER JOIN orders
USING (customer_id);
```

This requires both tables to have a `customer_id` column.

However, in the earlier example, `customers` has an `id` column while `orders` has `customer_id`. Therefore, USING cannot directly replace the ON condition.

A more suitable example:

```sql
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    department_id BIGINT
);
```

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);
```

Join using the shared column:

```sql
SELECT
    employees.id,
    departments.name
FROM employees
INNER JOIN departments
USING (department_id);
```

`USING (department_id)` is equivalent to:

```sql
ON employees.department_id = departments.department_id
```

An important difference is that USING returns the shared join column only once instead of returning separate copies from both tables when selecting `*`.

# 🗁 INNER JOIN Using Multiple Shared Columns

USING can accept multiple column names.

Example:

```sql
SELECT *
FROM table_a
INNER JOIN table_b
USING (company_id, department_id);
```

Both columns must match.

This is useful when a relationship depends on a composite key.

# 🗁 INNER JOIN with Expressions

The join condition does not have to be a simple column equality.

You can use expressions and functions.

Example:

```sql
SELECT
    u.name,
    p.title
FROM users u
INNER JOIN profiles p
    ON LOWER(u.email) = LOWER(p.email);
```

This compares email addresses without considering letter case.

Another example:

```sql
SELECT
    a.id,
    b.id
FROM table_a a
INNER JOIN table_b b
    ON a.created_at::date = b.created_at::date;
```

This matches records created on the same calendar date.

**Performance consideration:** Applying functions or casts to join columns can affect index usage. When possible, use compatible column types and suitable indexes.

# 🗁 INNER JOIN and NULL Values

SQL uses three-valued logic:

* TRUE
* FALSE
* UNKNOWN

A comparison involving NULL generally evaluates to UNKNOWN.

Example:

```sql
SELECT
    c.name,
    o.id
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

If `orders.customer_id` is NULL, that row does not match a customer through the equality condition.

Therefore, it is excluded from the INNER JOIN result.

For NULL-safe equality in PostgreSQL, you can use:

```sql
SELECT
    a.id,
    b.id
FROM table_a a
INNER JOIN table_b b
    ON a.reference_id IS NOT DISTINCT FROM b.reference_id;
```

`IS NOT DISTINCT FROM` treats two NULL values as equal.

Use this only when matching NULL values is actually part of the intended relationship.

# 🗁 INNER JOIN and Duplicate Results

An INNER JOIN can return multiple rows for one record from the first table.

This happens when multiple records in the second table match it.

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
| 104 | 2 |

Query:

```sql
SELECT
    c.name,
    o.id AS order_id
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

Result:

| name | order_id |
| --- | ---: |
| Alice | 101 |
| Alice | 102 |
| Alice | 103 |
| Bob | 104 |

Alice appears three times because she has three matching orders.

This is expected behavior, not an error.

If you need one row per customer, you may need aggregation or DISTINCT, depending on the requirement.

Example:

```sql
SELECT DISTINCT
    c.id,
    c.name
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

This returns each matching customer once.

# 🗁 INNER JOIN with Aggregate Functions

INNER JOIN can be combined with aggregate functions to summarize related records.

Example: Calculate the total number of orders per customer.

```sql
SELECT
    c.id,
    c.name,
    COUNT(o.id) AS total_orders
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
GROUP BY
    c.id,
    c.name;
```

Example result:

| id | name | total_orders |
| ---: | --- | ---: |
| 1 | Alice | 3 |
| 2 | Bob | 1 |

Calculate total order value per customer:

```sql
SELECT
    c.id,
    c.name,
    SUM(o.total) AS total_spent
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
GROUP BY
    c.id,
    c.name;
```

Customers without matching orders are excluded because INNER JOIN only returns matching records.

# 🗁 INNER JOIN with ORDER BY

You can sort joined results using columns from either table.

Example:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
ORDER BY o.total DESC;
```

This displays the highest-value orders first.

Sort by customer name and then order value:

```sql
SELECT
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
ORDER BY
    c.name ASC,
    o.total DESC;
```

# 🗁 INNER JOIN vs CROSS JOIN

These joins behave differently.

**INNER JOIN**

Returns rows that satisfy a join condition.

```sql
SELECT *
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

**CROSS JOIN**

Returns every possible combination of rows from both tables.

```sql
SELECT *
FROM customers
CROSS JOIN orders;
```

If the first table has 3 rows and the second has 4 rows, CROSS JOIN returns 12 rows.

INNER JOIN returns only the combinations satisfying its join condition.

# 🗁 INNER JOIN vs LEFT JOIN

The main difference is how unmatched rows are handled.

**INNER JOIN**

Returns only matching rows.

```sql
SELECT
    c.name,
    o.id AS order_id
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

**LEFT JOIN**

Returns all rows from the left table, including rows without a match in the right table.

```sql
SELECT
    c.name,
    o.id AS order_id
FROM customers c
LEFT JOIN orders o
    ON c.id = o.customer_id;
```

For a customer without orders:

* INNER JOIN excludes the customer.
* LEFT JOIN includes the customer with NULL values for order columns.

LEFT JOIN will be covered in the next document.

# 🗁 INNER JOIN Performance

Join performance depends on table size, indexes, data distribution, and PostgreSQL's query planner.

Useful practices include:

**Index foreign key columns**

Example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

This can help queries that join orders using `customer_id`.

PostgreSQL automatically creates an index for a primary key or unique constraint, but it does not automatically create an index on the referencing side of a foreign key.

**Select only required columns**

Prefer:

```sql
SELECT
    c.name,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

Instead of:

```sql
SELECT *
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

Selecting only necessary columns reduces unnecessary data retrieval.

**Use compatible data types**

Join columns should ideally use compatible types.

Avoid unnecessary conversions in join conditions.

**Filter early when appropriate**

Use selective conditions to reduce the number of rows processed.

```sql
SELECT
    c.name,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id
WHERE o.total > 500;
```

**Inspect the execution plan**

Use:

```sql
EXPLAIN
SELECT
    c.name,
    o.total
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

PostgreSQL may choose different join algorithms depending on the query and available statistics.

Common algorithms include:

* Nested Loop Join
* Hash Join
* Merge Join

These execution strategies will be explored in the query-performance section.

# 🗁 Common Mistakes

**Missing ON condition**

Incorrect:

```sql
SELECT *
FROM customers
INNER JOIN orders;
```

PostgreSQL requires a join condition for this form of INNER JOIN.

Use:

```sql
SELECT *
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

**Joining unrelated columns**

Incorrect:

```sql
SELECT *
FROM customers c
INNER JOIN orders o
    ON c.id = o.total;
```

The query may execute if the data types are compatible, but the relationship is incorrect.

Always identify the actual relationship between the tables.

**Using ambiguous column names**

Incorrect:

```sql
SELECT id
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

Both tables contain an `id` column.

Use qualified column names:

```sql
SELECT
    c.id AS customer_id,
    o.id AS order_id
FROM customers c
INNER JOIN orders o
    ON c.id = o.customer_id;
```

**Assuming one row per parent record**

A customer with multiple orders appears multiple times.

This is normal one-to-many join behavior.

**Using DISTINCT to hide an incorrect join**

DISTINCT removes duplicate result rows, but it does not fix an incorrect relationship.

Understand the join condition before using DISTINCT.

**Forgetting that unmatched records disappear**

INNER JOIN excludes records without a matching row.

Use LEFT JOIN when unmatched rows from the left table must remain in the result.

**Ignoring NULL behavior**

Equality comparisons involving NULL do not produce a match.

Use an appropriate NULL-safe comparison only when the data relationship requires it.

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
    customer_id BIGINT NOT NULL REFERENCES customers(id),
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
    order_id BIGINT NOT NULL REFERENCES orders(id),
    product_id BIGINT NOT NULL REFERENCES products(id),
    quantity INTEGER NOT NULL
);
```

Insert sample data:

```sql
INSERT INTO customers (name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com');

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
    (2, 3, 1),
    (3, 2, 1);
```

**Exercise: Basic INNER JOIN**

* Retrieve customer names and order IDs.
* Retrieve customer names and order totals.
* Retrieve customer emails and order dates.

**Exercise: Aliases**

* Rewrite the previous queries using table aliases.
* Use meaningful aliases for every selected column.

**Exercise: Filtering**

* Retrieve orders greater than 100.
* Retrieve only Alice's orders.
* Retrieve orders placed by Alice or Bob.
* Retrieve orders with totals between 100 and 200.

**Exercise: Multiple Tables**

* Retrieve customer names, order IDs, and product names.
* Retrieve customer names, product names, and quantities.
* Retrieve customer names, product prices, and order totals.

**Exercise: Aggregation**

* Count orders per customer.
* Calculate total spending per customer.
* Calculate the number of products purchased in each order.
* Calculate the total quantity of each product sold.

**Exercise: Multiple Conditions**

* Join customers and orders using their relationship.
* Add an additional filtering condition in ON.
* Compare the result with the same condition in WHERE.

**Exercise: USING**

* Create two tables with a shared column name.
* Join them using USING.
* Compare USING with ON.

**Exercise: NULL Handling**

* Insert a table containing NULL reference values.
* Compare ordinary equality with IS NOT DISTINCT FROM.
* Observe how the matching results change.

**Exercise: Performance**

* Create an index on `orders.customer_id`.
* Run EXPLAIN on a join query.
* Observe the execution plan.
* Compare the plan before and after creating the index.

# 🗁 Knowledge Check

* What is INNER JOIN?
* What does the ON clause do?
* What happens when a row has no matching record?
* What is the difference between INNER JOIN and CROSS JOIN?
* What is the relationship between primary keys and foreign keys in a join?
* Can INNER JOIN work without a declared foreign key?
* What are table aliases?
* Why should column names be qualified?
* Can you join more than two tables?
* What happens when one customer has multiple orders?
* What is the difference between ON and USING?
* Can USING accept multiple column names?
* How does NULL affect an equality join condition?
* What does IS NOT DISTINCT FROM do?
* Can INNER JOIN be combined with WHERE?
* Can INNER JOIN be combined with aggregate functions?
* Why might DISTINCT be needed after a join?
* Does PostgreSQL automatically index foreign key columns?
* What are Nested Loop, Hash, and Merge joins?
* When should LEFT JOIN be used instead of INNER JOIN?

# 🗁 Key Takeaways

* INNER JOIN combines rows from related tables.
* Only records satisfying the join condition are returned.
* The ON clause defines how records match.
* Primary keys and foreign keys commonly represent join relationships.
* Table aliases improve readability.
* Multiple tables can be joined in one query.
* WHERE filters the joined result.
* USING provides a convenient alternative when join columns share the same name.
* A one-to-many relationship can produce multiple rows for one parent record.
* NULL values do not match through ordinary equality.
* INNER JOIN can be combined with sorting and aggregate functions.
* Appropriate indexes can improve join performance.
* LEFT JOIN should be used when unmatched left-side records must also appear.

# 🗁 Further Reading

* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL Documentation — Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
