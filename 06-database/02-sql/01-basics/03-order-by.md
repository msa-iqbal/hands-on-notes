# SQL ORDER BY Clause

The `ORDER BY` clause is used to sort query results based on one or more columns or expressions.

It allows you to control the order in which records are returned from a database.

For example, an e-commerce application may need to:

* Display products from lowest to highest price.
* Show users alphabetically by name.
* Display the newest orders first.
* Rank products by sales amount.
* Sort records using multiple columns.
* Place NULL values at the beginning or end of results.

By default, SQL does not guarantee the order of returned rows. Use `ORDER BY` whenever a specific result order is required.

# 🗁 What Is ORDER BY?

`ORDER BY` specifies the sorting order of rows returned by a query.

Basic syntax:

```sql
SELECT column1, column2
FROM table_name
ORDER BY column_name;
```

Example:

```sql
SELECT *
FROM users
ORDER BY name;
```

This retrieves users sorted alphabetically by their names.

The default sorting direction is ascending (`ASC`).

# 🗁 ASC — Ascending Order

`ASC` sorts values from lowest to highest.

Syntax:

```sql
SELECT columns
FROM table_name
ORDER BY column_name ASC;
```

Example:

```sql
SELECT *
FROM products
ORDER BY price ASC;
```

Result:

| id | name | price |
| ---: | --- | ---: |
| 3 | Mouse | 25.00 |
| 2 | Keyboard | 50.00 |
| 1 | Laptop | 1000.00 |

Ascending order depends on the data type:

| Data type | Ascending order |
| --- | --- |
| Numbers | Lowest to highest |
| Text | Alphabetical according to collation rules |
| Dates | Oldest to newest |
| Timestamps | Earliest to latest |

Because ascending order is the default, these queries are equivalent:

```sql
SELECT *
FROM products
ORDER BY price;
```

```sql
SELECT *
FROM products
ORDER BY price ASC;
```

Explicitly writing `ASC` can improve readability.

# 🗁 DESC — Descending Order

`DESC` sorts values from highest to lowest.

Syntax:

```sql
SELECT columns
FROM table_name
ORDER BY column_name DESC;
```

Example:

```sql
SELECT *
FROM products
ORDER BY price DESC;
```

Result:

| id | name | price |
| ---: | --- | ---: |
| 1 | Laptop | 1000.00 |
| 2 | Keyboard | 50.00 |
| 3 | Mouse | 25.00 |

Descending order behaves as follows:

| Data type | Descending order |
| --- | --- |
| Numbers | Highest to lowest |
| Text | Reverse of the applicable collation order |
| Dates | Newest to oldest |
| Timestamps | Latest to earliest |

# 🗁 Sorting by Multiple Columns

You can sort query results using multiple columns.

Syntax:

```sql
SELECT columns
FROM table_name
ORDER BY column1 ASC, column2 DESC;
```

PostgreSQL sorts using the first column. If multiple rows have equal values in that column, it uses the next column to determine their relative order.

Example:

```sql
SELECT *
FROM users
ORDER BY city ASC, name ASC;
```

This sorts users:

* First by city alphabetically.
* Then by name alphabetically within each city.

Another example:

```sql
SELECT *
FROM products
ORDER BY category_id ASC, price DESC;
```

This sorts products by category and displays the most expensive products first within each category.

You can use different sorting directions for different columns:

```sql
SELECT *
FROM users
ORDER BY city ASC, active DESC, name ASC;
```

Each column has its own sorting direction.

# 🗁 Sorting by Column Position

PostgreSQL allows you to reference selected columns by their positions in the `SELECT` list.

Example:

```sql
SELECT id, name, price
FROM products
ORDER BY 3 DESC;
```

Here, `3` refers to the third selected expression, which is `price`.

This is equivalent to:

```sql
SELECT id, name, price
FROM products
ORDER BY price DESC;
```

Although positional ordering is supported, using explicit column names is generally more readable and maintainable.

Changing the `SELECT` column order can otherwise change the meaning of the positional reference.

# 🗁 Sorting by Column Aliases

You can sort query results using column aliases defined in the `SELECT` clause.

Example:

```sql
SELECT
    name,
    price * 1.10 AS final_price
FROM products
ORDER BY final_price DESC;
```

This sorts products by their calculated final price.

You can also use the alias directly without explicitly writing `AS`:

```sql
SELECT
    name,
    price * 1.10 final_price
FROM products
ORDER BY final_price DESC;
```

Column aliases are useful when sorting calculated expressions because they avoid repeating complex calculations.

# 🗁 Sorting by Expressions

`ORDER BY` can sort rows using expressions rather than only existing columns.

Example:

```sql
SELECT
    name,
    price
FROM products
ORDER BY price * 1.10 DESC;
```

This sorts products based on their price after adding 10%.

Another example:

```sql
SELECT
    name,
    LENGTH(name) AS name_length
FROM users
ORDER BY LENGTH(name) DESC;
```

This sorts users by the length of their names, from longest to shortest.

You can also sort by mathematical expressions:

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY price * 2 DESC;
```

The expression is evaluated for sorting purposes. It does not modify stored values.

# 🗁 Sorting Text Values

Text columns can be sorted alphabetically.

Example:

```sql
SELECT *
FROM users
ORDER BY name ASC;
```

Descending text order:

```sql
SELECT *
FROM users
ORDER BY name DESC;
```

Text sorting depends on the database's collation configuration.

A collation defines language- and locale-dependent rules for comparing and sorting text.

For example, sorting behavior involving uppercase letters, lowercase letters, and accented characters can differ between collations.

PostgreSQL supports explicit collation selection:

```sql
SELECT name
FROM users
ORDER BY name COLLATE "C";
```

The `"C"` collation uses a simple byte-oriented ordering rather than language-specific alphabetical rules.

Use an appropriate collation when application requirements depend on language-aware sorting.

# 🗁 Sorting NULL Values

PostgreSQL supports explicit NULL positioning through:

* `NULLS FIRST`
* `NULLS LAST`

By default:

| Sorting direction | Default NULL position |
| --- | --- |
| `ASC` | NULL values last |
| `DESC` | NULL values first |

Consider a `products` table:

| id | name | price |
| ---: | --- | ---: |
| 1 | Laptop | 1000.00 |
| 2 | Keyboard | NULL |
| 3 | Mouse | 25.00 |
| 4 | Monitor | NULL |

**NULLS FIRST**

```sql
SELECT *
FROM products
ORDER BY price ASC NULLS FIRST;
```

This places NULL values before non-NULL prices.

**NULLS LAST**

```sql
SELECT *
FROM products
ORDER BY price ASC NULLS LAST;
```

This places NULL values after non-NULL prices.

You can combine NULL positioning with descending order:

```sql
SELECT *
FROM products
ORDER BY price DESC NULLS LAST;
```

This is useful when displaying the most expensive products first while keeping products without a price at the end.

# 🗁 Sorting Dates and Timestamps

Date and timestamp columns can be sorted chronologically.

Consider an `orders` table:

| id | user_id | order_date |
| ---: | ---: | --- |
| 1 | 2 | 2026-01-15 |
| 2 | 1 | 2026-01-05 |
| 3 | 3 | 2026-01-25 |

**Oldest orders first**

```sql
SELECT *
FROM orders
ORDER BY order_date ASC;
```

**Newest orders first**

```sql
SELECT *
FROM orders
ORDER BY order_date DESC;
```

For application dashboards, newest-first ordering is common:

```sql
SELECT id, user_id, order_date
FROM orders
ORDER BY order_date DESC;
```

When two orders have the same date, their relative order is not guaranteed unless another sorting expression is supplied.

Use a unique identifier as a secondary sort key:

```sql
SELECT *
FROM orders
ORDER BY order_date DESC, id DESC;
```

This creates a predictable order when multiple records share the same date.

# 🗁 Sorting Boolean Values

Boolean values can also be sorted.

PostgreSQL orders Boolean values as:

```text
FALSE < TRUE
```

Example:

```sql
SELECT *
FROM users
ORDER BY active ASC;
```

This places inactive users before active users.

Descending order:

```sql
SELECT *
FROM users
ORDER BY active DESC;
```

This places active users before inactive users.

You can combine Boolean sorting with another column:

```sql
SELECT *
FROM users
ORDER BY active DESC, name ASC;
```

This displays active users first and sorts names alphabetically within each Boolean group.

# 🗁 ORDER BY with WHERE

`ORDER BY` can be combined with `WHERE` to filter records before sorting the resulting rows.

Example:

```sql
SELECT *
FROM products
WHERE price >= 100
ORDER BY price DESC;
```

Logical processing:

* `FROM` identifies the source table.
* `WHERE` filters rows.
* `SELECT` determines the returned expressions.
* `ORDER BY` sorts the resulting rows.

This query retrieves products costing at least 100 and sorts them from most expensive to least expensive.

Another example:

```sql
SELECT id, name, city
FROM users
WHERE active = TRUE
ORDER BY city ASC, name ASC;
```

This retrieves active users and sorts them by city and name.

# 🗁 ORDER BY with LIMIT and OFFSET

`ORDER BY` is commonly combined with `LIMIT` and `OFFSET` for pagination.

Example:

```sql
SELECT *
FROM products
ORDER BY price DESC
LIMIT 5;
```

This retrieves the five most expensive products.

To skip the first five rows:

```sql
SELECT *
FROM products
ORDER BY price DESC
LIMIT 5 OFFSET 5;
```

This retrieves the next five rows.

A deterministic ordering is important for reliable pagination.

For example:

```sql
SELECT *
FROM orders
ORDER BY order_date DESC, id DESC
LIMIT 10 OFFSET 20;
```

The unique `id` acts as a tie-breaker when multiple orders have the same date.

`LIMIT` and `OFFSET` will be covered in their dedicated document.

# 🗁 ORDER BY with DISTINCT

`ORDER BY` can be used with `DISTINCT` to sort unique results.

Example:

```sql
SELECT DISTINCT city
FROM users
ORDER BY city ASC;
```

This retrieves unique city names and sorts them alphabetically.

In PostgreSQL, when using `SELECT DISTINCT`, an `ORDER BY` expression must appear in the selected output list.

For example, this is invalid:

```sql
SELECT DISTINCT city
FROM users
ORDER BY name;
```

The `name` column is not part of the distinct result.

The valid alternative is:

```sql
SELECT DISTINCT city
FROM users
ORDER BY city;
```

# 🗁 ORDER BY with CASE Expressions

`CASE` allows conditional logic inside an SQL expression.

You can use it to define custom sorting priorities.

Example:

```sql
SELECT *
FROM orders
ORDER BY
    CASE status
        WHEN 'pending' THEN 1
        WHEN 'processing' THEN 2
        WHEN 'shipped' THEN 3
        WHEN 'delivered' THEN 4
        ELSE 5
    END;
```

This sorts orders according to a custom business-defined priority rather than alphabetical status order.

Another example:

```sql
SELECT *
FROM products
ORDER BY
    CASE
        WHEN price >= 1000 THEN 1
        WHEN price >= 500 THEN 2
        ELSE 3
    END,
    price DESC;
```

This groups expensive products first, followed by medium-priced and lower-priced products. Within each group, prices are sorted from highest to lowest.

Conditional sorting is useful for:

* Custom priority systems.
* Business-specific rankings.
* Status-based dashboards.
* Personalized product listings.

# 🗁 ORDER BY and Performance

Sorting can require additional database processing.

PostgreSQL may use:

* An explicit sorting operation.
* An existing index.
* An index scan that already provides the required ordering.
* Other query execution strategies selected by the planner.

Consider:

```sql
SELECT *
FROM products
ORDER BY price DESC;
```

An appropriate B-tree index may help PostgreSQL retrieve rows in the required order without performing a separate sort.

Example:

```sql
CREATE INDEX idx_products_price
ON products (price);
```

PostgreSQL can scan a B-tree index in either direction.

For queries with multiple sorting columns, a composite index may be useful:

```sql
CREATE INDEX idx_users_city_name
ON users (city ASC, name ASC);
```

An index does not guarantee that a query will avoid sorting. Its usefulness depends on the query, filters, data distribution, and execution plan.

**Performance considerations:**

* Avoid sorting unnecessarily large result sets.
* Use `LIMIT` when only a small number of sorted rows are needed.
* Create indexes based on actual query patterns.
* Use deterministic sorting for pagination.
* Inspect execution plans when sorting becomes expensive.

# 🗁 Common Mistakes

**Assuming rows have a default order**

Incorrect assumption:

```sql
SELECT *
FROM users;
```

The returned rows are not guaranteed to follow insertion order or primary-key order.

Correct:

```sql
SELECT *
FROM users
ORDER BY id ASC;
```

**Forgetting the sorting direction**

```sql
SELECT *
FROM products
ORDER BY price;
```

This sorts in ascending order by default.

Use `DESC` when highest values should appear first.

**Sorting by an ambiguous column name**

When multiple tables contain the same column name, qualify it using the table name or alias.

```sql
SELECT u.name, o.order_date
FROM users AS u
JOIN orders AS o
    ON o.user_id = u.id
ORDER BY o.order_date DESC;
```

**Using positional sorting unnecessarily**

Although `ORDER BY 2` is valid, `ORDER BY name` is generally easier to understand.

**Ignoring NULL positioning**

Remember that PostgreSQL defaults to NULLS LAST for ascending order and NULLS FIRST for descending order.

Specify the desired behavior explicitly when it matters.

**Using non-deterministic sorting for pagination**

Sorting by a non-unique column alone may cause records to move between pages when values are tied or data changes.

Include a unique tie-breaker when consistent ordering is required.

# 🗁 Practical Exercises

Use the sample `users`, `products`, and `orders` tables from the previous SQL documents.

**Exercise: Basic Sorting**

* Retrieve users alphabetically by name.
* Retrieve users in reverse alphabetical order.
* Retrieve products from lowest to highest price.
* Retrieve products from highest to lowest price.
* Sort orders from oldest to newest.

**Exercise: Multiple Columns**

* Sort users by city and then name.
* Sort products by category and then price.
* Sort orders by status and then order date.
* Sort users by account status and then name.

**Exercise: Aliases and Expressions**

* Calculate a 10% tax-inclusive product price and sort by it.
* Calculate the length of user names and sort from longest to shortest.
* Sort products using a calculated discount price.
* Use a column alias in the `ORDER BY` clause.

**Exercise: NULL Values**

Create sample records with nullable prices.

* Sort prices with NULL values first.
* Sort prices with NULL values last.
* Sort prices in descending order while keeping NULL values last.

**Exercise: Dates and Pagination**

* Retrieve the newest ten orders.
* Skip the first ten orders and retrieve the next ten.
* Sort orders by date and then ID.
* Retrieve the five most expensive products.

**Exercise: Custom Sorting**

Use a `CASE` expression to sort order statuses in this priority:

* Pending
* Processing
* Shipped
* Delivered

Write another query that sorts users with active accounts first.

# 🗁 Knowledge Check

* What is the purpose of `ORDER BY`?
* What is the default sorting direction?
* What is the difference between `ASC` and `DESC`?
* How can you sort using multiple columns?
* How does PostgreSQL handle NULL values during sorting?
* What are `NULLS FIRST` and `NULLS LAST`?
* Can you sort using a column alias?
* Can you sort using a calculated expression?
* What does `ORDER BY 3` represent?
* Why is explicit ordering important for pagination?
* How can a B-tree index help with sorting?
* Why should you include a unique tie-breaker when sorting paginated results?
* How can a `CASE` expression implement custom sorting?
* Does SQL guarantee a particular order without `ORDER BY`?

# 🗁 Key Takeaways

* `ORDER BY` sorts rows returned by a query.
* `ASC` sorts values in ascending order.
* `DESC` sorts values in descending order.
* Ascending order is the default.
* Multiple columns can be used to establish sorting priorities.
* Column aliases and expressions can be used for sorting.
* PostgreSQL supports explicit NULL positioning.
* Date, timestamp, Boolean, and text values can be sorted.
* `CASE` expressions enable custom business-specific sorting.
* `ORDER BY` is essential for predictable pagination.
* Suitable indexes can improve sorting performance.
* Without `ORDER BY`, result ordering is not guaranteed.

# 🗁 Further Reading

* [PostgreSQL Documentation — Sorting Rows](https://www.postgresql.org/docs/current/queries-order.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html)
* [PostgreSQL Documentation — Collation Support](https://www.postgresql.org/docs/current/collation.html)
* [PostgreSQL Documentation — Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
