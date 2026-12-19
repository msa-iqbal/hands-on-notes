# SQL DISTINCT Clause

The `DISTINCT` keyword is used to eliminate duplicate rows from a query result.

It allows you to retrieve unique values or unique combinations of values from one or more columns.

For example, an e-commerce application may need to:

* Retrieve a list of unique customer cities.
* Display available product categories.
* Find unique order statuses.
* Identify unique combinations of product attributes.
* Remove duplicate rows from a query result.

Without `DISTINCT`, SQL normally returns every matching row, including duplicates.

# 🗁 What Is DISTINCT?

`DISTINCT` instructs the database to return only unique rows from the selected columns.

Basic syntax:

```sql
SELECT DISTINCT column_name
FROM table_name;
```

Example:

```sql
SELECT DISTINCT city
FROM users;
```

Suppose the `users` table contains:

| id | name | city |
| ---: | --- | --- |
| 1 | Alice | Dhaka |
| 2 | Bob | Chattogram |
| 3 | Charlie | Dhaka |
| 4 | David | Sylhet |
| 5 | Emma | Chattogram |

The query returns:

| city |
| --- |
| Dhaka |
| Chattogram |
| Sylhet |

Although multiple users live in the same city, each city appears only once.

The original table remains unchanged. `DISTINCT` only affects the query result.

# 🗁 DISTINCT with Multiple Columns

You can apply `DISTINCT` to multiple columns.

In this case, PostgreSQL considers the combination of selected column values when determining whether rows are duplicates.

Syntax:

```sql
SELECT DISTINCT column1, column2
FROM table_name;
```

Example:

```sql
SELECT DISTINCT city, active
FROM users;
```

Result:

| city | active |
| --- | --- |
| Dhaka | TRUE |
| Chattogram | TRUE |
| Sylhet | FALSE |
| Khulna | FALSE |

The combination of `city` and `active` must be unique.

Consider these records:

| city | active |
| --- | --- |
| Dhaka | TRUE |
| Dhaka | TRUE |
| Dhaka | FALSE |
| Sylhet | TRUE |

The distinct result is:

| city | active |
| --- | --- |
| Dhaka | TRUE |
| Dhaka | FALSE |
| Sylhet | TRUE |

Notice that Dhaka appears twice because the associated `active` values are different.

**Important:** `DISTINCT` does not independently remove duplicates from each selected column. It removes duplicate combinations of the entire selected row.

# 🗁 DISTINCT with SELECT *

You can use `DISTINCT` with the asterisk (`*`).

Example:

```sql
SELECT DISTINCT *
FROM users;
```

This removes completely duplicate rows from the result.

However, if every row has a unique primary key, the complete rows are naturally different.

For example:

| id | name | city |
|---:|---|---|
| 1 | Alice | Dhaka |
| 2 | Alice | Dhaka |

Even though the `name` and `city` values are identical, the rows are distinct because their IDs differ.

Therefore:

```sql
SELECT DISTINCT name, city
FROM users;
```

returns one combination, while:

```sql
SELECT DISTINCT *
FROM users;
```

returns both rows.

Use explicit column selection when you want to identify unique business values.

# 🗁 DISTINCT with WHERE

You can combine `DISTINCT` with `WHERE` to filter rows before removing duplicates.

Example:

```sql
SELECT DISTINCT city
FROM users
WHERE active = TRUE;
```

This retrieves unique cities containing at least one active user.

Another example:

```sql
SELECT DISTINCT category_id
FROM products
WHERE price > 100;
```

This retrieves category IDs associated with products priced above 100.

The conceptual processing sequence is:

```text
FROM
  |
  v
WHERE
  |
  v
SELECT
  |
  v
DISTINCT
  |
  v
ORDER BY
  |
  v
LIMIT / OFFSET
```

The database first identifies matching rows and then removes duplicate selected results.

# 🗁 DISTINCT with ORDER BY

`DISTINCT` can be combined with `ORDER BY` to retrieve unique values in a particular order.

Example:

```sql
SELECT DISTINCT city
FROM users
ORDER BY city ASC;
```

This retrieves unique city names alphabetically.

Descending order:

```sql
SELECT DISTINCT city
FROM users
ORDER BY city DESC;
```

**PostgreSQL rule:** When using `SELECT DISTINCT`, an `ORDER BY` expression must appear in the selected output list.

For example, this query is invalid:

```sql
SELECT DISTINCT city
FROM users
ORDER BY name;
```

The `name` column is not part of the distinct result.

Correct:

```sql
SELECT DISTINCT city
FROM users
ORDER BY city;
```

If you need to sort unique cities based on another value, you may need a grouped query or a subquery that defines how the sorting value should be determined.

# 🗁 DISTINCT with Expressions

You can apply `DISTINCT` to calculated expressions.

Example:

```sql
SELECT DISTINCT LOWER(city) AS normalized_city
FROM users;
```

This returns unique city values after converting them to lowercase.

For example, if the table contains:

```text
Dhaka
DHAKA
dhaka
Chattogram
```

The result contains:

```text
dhaka
chattogram
```

Another example:

```sql
SELECT DISTINCT
    price * 1.10 AS final_price
FROM products;
```

This returns unique calculated prices.

`DISTINCT` evaluates the selected expressions when determining duplicate rows.

# 🗁 DISTINCT and NULL Values

`DISTINCT` treats NULL values as duplicates for duplicate elimination.

Example:

```sql
SELECT DISTINCT phone
FROM users;
```

Suppose the `users` table contains:

| id | name | phone |
| ---: | --- | --- |
| 1 | Alice | 01700000001 |
| 2 | Bob | NULL |
| 3 | Charlie | 01800000003 |
| 4 | David | NULL |

The result contains:

| phone |
| --- |
| 01700000001 |
| NULL |
| 01800000003 |

Only one NULL appears.

This behavior is specific to duplicate elimination. It does not mean that ordinary SQL comparisons treat NULL values as equal.

# 🗁 COUNT(DISTINCT)

`COUNT(DISTINCT expression)` counts the number of unique, non-NULL values.

Example:

```sql
SELECT COUNT(DISTINCT city) AS unique_city_count
FROM users;
```

Result:

| unique_city_count |
|---:|
| 4 |

The query counts the number of different cities represented in the table.

Another example:

```sql
SELECT COUNT(DISTINCT category_id) AS category_count
FROM products;
```

This counts the number of unique non-NULL category IDs.

**Important:** `COUNT(DISTINCT column)` ignores NULL values.

For example:

```sql
SELECT COUNT(DISTINCT phone)
FROM users;
```

NULL phone values are not included in the count.

# 🗁 COUNT(DISTINCT) with Multiple Columns

PostgreSQL supports counting distinct combinations of multiple expressions.

Example:

```sql
SELECT COUNT(DISTINCT (city, active))
FROM users;
```

This counts unique combinations of `city` and `active`.

For example:

| city | active |
| --- | --- |
| Dhaka | TRUE |
| Dhaka | TRUE |
| Dhaka | FALSE |
| Sylhet | TRUE |

The count is `3`.

The row expression syntax:

```sql
COUNT(DISTINCT (column1, column2))
```

is useful when uniqueness depends on multiple values.

Unlike `COUNT(DISTINCT single_column)`, a row expression containing NULL fields is not automatically excluded just because one of its fields is NULL. The row expression itself is non-NULL.

# 🗁 DISTINCT ON — PostgreSQL Feature

PostgreSQL provides an additional feature called `DISTINCT ON`.

It returns the first row from each group of rows sharing the same specified expression values.

Syntax:

```sql
SELECT DISTINCT ON (column_name)
    column1,
    column2
FROM table_name
ORDER BY column_name, sorting_column;
```

Example:

Consider an `orders` table:

| id | user_id | order_date | total |
| ---: | ---: | --- | ---: |
| 1 | 10 | 2026-01-05 | 100 |
| 2 | 10 | 2026-01-15 | 250 |
| 3 | 20 | 2026-01-08 | 150 |
| 4 | 20 | 2026-01-20 | 300 |
| 5 | 30 | 2026-01-12 | 200 |

Suppose you want the latest order for every user.

```sql
SELECT DISTINCT ON (user_id)
    id,
    user_id,
    order_date,
    total
FROM orders
ORDER BY user_id, order_date DESC;
```

Result:

| id | user_id | order_date | total |
| ---: | ---: | --- | ---: |
| 2 | 10 | 2026-01-15 | 250 |
| 4 | 20 | 2026-01-20 | 300 |
| 5 | 30 | 2026-01-12 | 200 |

The query works as follows:

* `DISTINCT ON (user_id)` identifies groups based on user IDs.
* `ORDER BY user_id` groups the rows into the required ordering.
* `order_date DESC` places the newest order first within each user.
* PostgreSQL returns the first row from each group.

**Important DISTINCT ON rules:**

* `DISTINCT ON` is a PostgreSQL-specific extension.
* The expressions in `DISTINCT ON` must match the leftmost `ORDER BY` expressions.
* Additional `ORDER BY` expressions determine which row is selected within each group.
* Without an appropriate `ORDER BY`, the selected row may be unpredictable.

For deterministic results when dates can be identical, include a unique tie-breaker:

```sql
SELECT DISTINCT ON (user_id)
    id,
    user_id,
    order_date,
    total
FROM orders
ORDER BY user_id, order_date DESC, id DESC;
```

This ensures the highest ID wins when multiple orders have the same date.

# 🗁 DISTINCT ON vs GROUP BY

Both `DISTINCT ON` and `GROUP BY` can help produce one result per group, but they solve different problems.

| Feature | DISTINCT ON | GROUP BY |
| --- | --- | --- |
| Primary purpose | Select one row per group | Group rows for calculations |
| Returns original rows | Yes, selected rows | Returns grouped expressions |
| Aggregate functions | Not required | Commonly used |
| PostgreSQL-specific | Yes | No, standard SQL |
| Select latest record per group | Convenient | Usually requires additional query logic |

Example using `DISTINCT ON`:

```sql
SELECT DISTINCT ON (user_id)
    user_id,
    order_date,
    total
FROM orders
ORDER BY user_id, order_date DESC;
```

Example using `GROUP BY`:

```sql
SELECT
    user_id,
    COUNT(*) AS total_orders,
    SUM(total) AS total_spent
FROM orders
GROUP BY user_id;
```

The first query selects one order per user. The second calculates statistics for each user.

# 🗁 DISTINCT vs GROUP BY

`DISTINCT` and `GROUP BY` can sometimes produce similar results.

Using `DISTINCT`:

```sql
SELECT DISTINCT city
FROM users;
```

Using `GROUP BY`:

```sql
SELECT city
FROM users
GROUP BY city;
```

Both queries return unique city values.

However, `GROUP BY` is primarily designed for grouping rows and performing aggregate calculations.

Example:

```sql
SELECT
    city,
    COUNT(*) AS user_count
FROM users
GROUP BY city;
```

Result:

| city | user_count |
| --- | ---: |
| Dhaka | 2 |
| Chattogram | 1 |
| Sylhet | 1 |
| Khulna | 1 |

Use `DISTINCT` when you simply need unique result rows.

Use `GROUP BY` when you need calculations or analysis for groups of records.

# 🗁 DISTINCT vs UNION

`UNION` combines the results of multiple queries and removes duplicate rows by default.

Example:

```sql
SELECT city
FROM users

UNION

SELECT city
FROM suppliers;
```

This returns unique city values across both result sets.

By comparison, `DISTINCT` removes duplicates from a single query result:

```sql
SELECT DISTINCT city
FROM users;
```

`UNION ALL` preserves duplicates:

```sql
SELECT city
FROM users

UNION ALL

SELECT city
FROM suppliers;
```

Use:

* `DISTINCT` to remove duplicate rows from one query result.
* `UNION` to combine query results and remove duplicates.
* `UNION ALL` to combine query results while preserving duplicates.

# 🗁 Performance Considerations

Removing duplicate rows requires additional database processing.

PostgreSQL may use:

* Hash-based duplicate elimination.
* Sorting followed by duplicate elimination.
* Other query execution strategies selected by the planner.

Example:

```sql
SELECT DISTINCT city
FROM users;
```

For a large table, PostgreSQL must identify unique city values.

**Performance considerations:**

* Avoid `DISTINCT` when the selected data is already guaranteed to be unique.
* Select only the columns needed for duplicate elimination.
* Understand whether uniqueness is required across one column or multiple columns.
* Use existing indexes where they help the query plan.
* Consider `GROUP BY` when aggregate calculations are also required.
* Inspect execution plans with `EXPLAIN ANALYZE` when queries become expensive.

An index does not guarantee that PostgreSQL will use it for a `DISTINCT` query.

For example, a unique constraint on a column already guarantees uniqueness for non-NULL values, making `DISTINCT` unnecessary for that column.

# 🗁 Common Mistakes

**Using DISTINCT on the wrong columns**

```sql
SELECT DISTINCT id, city
FROM users;
```

If `id` is unique, this will generally return every user.

If you need unique cities, select only the city:

```sql
SELECT DISTINCT city
FROM users;
```

**Assuming DISTINCT removes duplicates from each column independently**

```sql
SELECT DISTINCT city, active
FROM users;
```

This removes duplicate combinations, not duplicate values independently from each column.

**Confusing DISTINCT with GROUP BY**

Both can return unique values, but `GROUP BY` is designed for grouping and aggregate calculations.

**Using DISTINCT unnecessarily**

If a column is already unique because of a primary key or unique constraint, `DISTINCT` may add unnecessary processing.

**Forgetting NULL behavior**

`DISTINCT` returns a single NULL for multiple NULL values in the selected expression.

However, `COUNT(DISTINCT column)` ignores NULL values.

**Misusing DISTINCT ON**

Incorrect:

```sql
SELECT DISTINCT ON (user_id)
    user_id,
    order_date
FROM orders
ORDER BY order_date DESC;
```

The leftmost `ORDER BY` expression does not match `user_id`.

Correct:

```sql
SELECT DISTINCT ON (user_id)
    user_id,
    order_date
FROM orders
ORDER BY user_id, order_date DESC;
```

**Assuming DISTINCT ON chooses the latest row automatically**

The ordering must explicitly specify which row should be selected.

# 🗁 Practical Exercises

Use the sample `users`, `products`, and `orders` tables from previous SQL documents.

**Exercise: Basic DISTINCT**

* Retrieve unique user cities.
* Retrieve unique product category IDs.
* Retrieve unique order statuses.
* Retrieve unique account status values.

**Exercise: Multiple Columns**

* Retrieve unique combinations of city and account status.
* Retrieve unique combinations of category and price.
* Explain why the same city may appear more than once when selecting multiple columns.

**Exercise: Filtering and Sorting**

* Retrieve unique cities belonging to active users.
* Retrieve unique category IDs for products priced above 100.
* Retrieve unique cities in alphabetical order.
* Retrieve unique order statuses in descending order.

**Exercise: Counting Unique Values**

* Count unique user cities.
* Count unique product categories.
* Count unique order statuses.
* Count unique phone numbers.
* Compare `COUNT(*)` with `COUNT(DISTINCT city)`.

**Exercise: NULL Handling**

Create a table containing duplicate values and multiple NULL values.

* Retrieve distinct values.
* Count distinct non-NULL values.
* Explain why the result of `SELECT DISTINCT` differs from `COUNT(DISTINCT ...)`.

**Exercise: DISTINCT ON**

Using the `orders` table:

* Retrieve the latest order for every user.
* Retrieve the earliest order for every user.
* Retrieve the highest-value order for every user.
* Add an ID tie-breaker to make the selection deterministic.

**Exercise: Compare Approaches**

Write equivalent queries using `DISTINCT` and `GROUP BY` to retrieve unique cities.

Explain when you would choose each approach.

# 🗁 Knowledge Check

* What is the purpose of `DISTINCT`?
* How does `DISTINCT` identify duplicate rows?
* What happens when multiple columns are selected with `DISTINCT`?
* Does `SELECT DISTINCT *` always remove duplicate-looking records?
* How does `DISTINCT` handle NULL values?
* What is the difference between `DISTINCT` and `COUNT(DISTINCT column)`?
* Can `DISTINCT` be combined with `WHERE`?
* Can `DISTINCT` be combined with `ORDER BY`?
* What is `DISTINCT ON`?
* Is `DISTINCT ON` part of standard SQL?
* Why must `DISTINCT ON` expressions match the leftmost `ORDER BY` expressions?
* What is the difference between `DISTINCT` and `GROUP BY`?
* What is the difference between `DISTINCT` and `UNION`?
* Why can `DISTINCT` affect query performance?
* When is using `DISTINCT` unnecessary?

# 🗁 Key Takeaways

* `DISTINCT` removes duplicate rows from query results.
* Uniqueness is determined by all selected expressions together.
* `SELECT DISTINCT *` removes only completely duplicate rows.
* `DISTINCT` treats NULL values as duplicates for elimination.
* `COUNT(DISTINCT column)` counts unique non-NULL values.
* `DISTINCT` can be combined with filtering, sorting, and expressions.
* PostgreSQL provides `DISTINCT ON` for selecting one row per group.
* `DISTINCT ON` requires appropriate ordering to select predictable rows.
* `GROUP BY` is more suitable for aggregate calculations.
* `UNION` combines query results while removing duplicates.
* Unnecessary duplicate elimination can introduce additional database work.

# 🗁 Further Reading

* [PostgreSQL Documentation — SELECT DISTINCT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — DISTINCT ON](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — GROUP BY](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — UNION](https://www.postgresql.org/docs/current/queries-union.html)
