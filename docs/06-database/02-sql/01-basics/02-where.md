# SQL WHERE Clause

The `WHERE` clause is used to filter records based on specified conditions.

It allows you to retrieve only the rows that satisfy a particular condition instead of returning every record from a table.

For example, an e-commerce application may need to:

* Retrieve users who live in Dhaka.
* Find products priced above $100.
* Display orders with a specific status.
* Find customers whose accounts are active.
* Retrieve products within a particular price range.

The `WHERE` clause is one of the most important parts of SQL because it allows applications to retrieve targeted information efficiently.

# 🗁 What Is WHERE?

`WHERE` specifies a condition that each row must satisfy to be included in the query result.

Basic syntax:

```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

Example:

```sql
SELECT *
FROM users
WHERE city = 'Dhaka';
```

This query retrieves only users whose city is `Dhaka`.

Result:

| id | name | email | city | active |
| ---: | --- | --- | --- | --- |
| 1 | Alice | <alice@example.com> | Dhaka | TRUE |
| 4 | David | <david@example.com> | Dhaka | TRUE |

Rows that do not satisfy the condition are excluded from the result.

**Important:** `WHERE` filters rows, not columns. Column selection is handled by the `SELECT` clause.

# 🗁 Comparison Operators

Comparison operators compare two values and produce a Boolean result: `TRUE`, `FALSE`, or `NULL` (unknown).

PostgreSQL supports the following common comparison operators:

| Operator | Meaning | Example |
| --- | --- | --- |
| `=` | Equal to | `price = 100` |
| `<>` | Not equal to | `price <> 100` |
| `!=` | Not equal to | `price != 100` |
| `>` | Greater than | `price > 100` |
| `<` | Less than | `price < 100` |
| `>=` | Greater than or equal to | `price >= 100` |
| `<=` | Less than or equal to | `price <= 100` |

`<>` is the standard SQL not-equal operator. PostgreSQL also accepts `!=`.

**Equal to (`=`)**

```sql
SELECT *
FROM users
WHERE city = 'Dhaka';
```

**Not equal to (`<>`)**

```sql
SELECT *
FROM users
WHERE city <> 'Dhaka';
```

**Greater than (`>`)**

```sql
SELECT *
FROM products
WHERE price > 100;
```

**Less than (`<`)**

```sql
SELECT *
FROM products
WHERE price < 100;
```

**Greater than or equal to (`>=`)**

```sql
SELECT *
FROM products
WHERE price >= 100;
```

**Less than or equal to (`<=`)**

```sql
SELECT *
FROM products
WHERE price <= 100;
```

These operators are useful for comparing numeric values, dates, strings, and other comparable data types.

# 🗁 AND Operator

The `AND` operator combines multiple conditions.

A row is returned only when all conditions evaluate to `TRUE`.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE condition1
  AND condition2;
```

Example:

```sql
SELECT *
FROM users
WHERE city = 'Dhaka'
  AND active = TRUE;
```

This retrieves users who:

* Live in Dhaka.
* Have an active account.

Both conditions must be satisfied.

You can combine more than two conditions:

```sql
SELECT *
FROM products
WHERE price > 100
  AND price < 1000
  AND category_id = 2;
```

This retrieves products priced between 100 and 1000, excluding the boundary values, that belong to category 2.

# 🗁 OR Operator

The `OR` operator combines conditions where at least one condition must evaluate to `TRUE`.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE condition1
   OR condition2;
```

Example:

```sql
SELECT *
FROM users
WHERE city = 'Dhaka'
   OR city = 'Chattogram';
```

This retrieves users who live in either Dhaka or Chattogram.

Multiple conditions are supported:

```sql
SELECT *
FROM products
WHERE price < 50
   OR category_id = 3;
```

A product is included if its price is below 50 or its category ID is 3.

# 🗁 NOT Operator

The `NOT` operator reverses a Boolean condition.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE NOT condition;
```

Example:

```sql
SELECT *
FROM users
WHERE NOT active;
```

This retrieves users whose `active` value is `FALSE`.

Another example:

```sql
SELECT *
FROM products
WHERE NOT price > 100;
```

This retrieves products whose price is not greater than 100, including prices equal to or below 100.

A clearer alternative is:

```sql
SELECT *
FROM products
WHERE price <= 100;
```

`NOT` can also be used with other SQL conditions, such as `IN`, `BETWEEN`, and `LIKE`.

# 🗁 Combining AND, OR, and NOT

You can combine logical operators to create more complex conditions.

Example:

```sql
SELECT *
FROM users
WHERE city = 'Dhaka'
  AND active = TRUE
   OR city = 'Chattogram';
```

SQL evaluates `AND` before `OR`.

Therefore, the condition is interpreted as:

```sql
WHERE (city = 'Dhaka' AND active = TRUE)
   OR city = 'Chattogram';
```

This retrieves:

* Active users from Dhaka.
* All users from Chattogram, regardless of account status.

**Use parentheses to make complex conditions explicit.**

Example:

```sql
SELECT *
FROM users
WHERE active = TRUE
  AND (
      city = 'Dhaka'
      OR city = 'Chattogram'
  );
```

This retrieves active users from either Dhaka or Chattogram.

Parentheses improve readability and prevent unexpected logical results.

# 🗁 IN Operator

The `IN` operator checks whether a value matches any value in a specified list.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE column_name IN (value1, value2, value3);
```

Example:

```sql
SELECT *
FROM users
WHERE city IN ('Dhaka', 'Chattogram', 'Sylhet');
```

This is equivalent to:

```sql
SELECT *
FROM users
WHERE city = 'Dhaka'
   OR city = 'Chattogram'
   OR city = 'Sylhet';
```

`IN` makes queries shorter and easier to read when comparing a column against multiple possible values.

**NOT IN**

`NOT IN` excludes values from a specified list.

```sql
SELECT *
FROM users
WHERE city NOT IN ('Dhaka', 'Chattogram');
```

This retrieves users whose cities are neither Dhaka nor Chattogram.

**Important NULL behavior:**

If a `NOT IN` list contains `NULL`, comparisons may evaluate to unknown and unexpectedly exclude rows.

For example:

```sql
SELECT *
FROM users
WHERE city NOT IN ('Dhaka', NULL);
```

This does not behave like a simple exclusion of Dhaka. Rows generally fail to satisfy the condition because the comparison against `NULL` is unknown.

Avoid including `NULL` in a `NOT IN` list unless its behavior is intentional.

# 🗁 BETWEEN Operator

The `BETWEEN` operator checks whether a value falls within an inclusive range.

Syntax:

```sql
SELECT columns
FROM table_name
WHERE column_name BETWEEN lower_value AND upper_value;
```

Example:

```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 500;
```

This retrieves products with prices greater than or equal to 100 and less than or equal to 500.

The equivalent condition is:

```sql
SELECT *
FROM products
WHERE price >= 100
  AND price <= 500;
```

**NOT BETWEEN**

```sql
SELECT *
FROM products
WHERE price NOT BETWEEN 100 AND 500;
```

This retrieves products outside the inclusive range.

`BETWEEN` also works with dates.

```sql
SELECT *
FROM orders
WHERE order_date BETWEEN DATE '2026-01-01'
                     AND DATE '2026-01-31';
```

This works as expected when `order_date` is a `DATE`.

For timestamp columns, be careful: the upper boundary represents midnight at the beginning of the specified date. A safer pattern for a complete month is:

```sql
SELECT *
FROM orders
WHERE order_date >= TIMESTAMP '2026-01-01 00:00:00'
  AND order_date <  TIMESTAMP '2026-02-01 00:00:00';
```

This includes every timestamp in January.

# 🗁 LIKE Operator

The `LIKE` operator performs pattern matching on string values.

It is commonly used to search for text that matches a particular pattern.

PostgreSQL supports two important wildcard characters:

| Wildcard | Meaning |
| --- | --- |
| `%` | Matches zero or more characters |
| `_` | Matches exactly one character |

**Starts with a specific value**

```sql
SELECT *
FROM users
WHERE name LIKE 'A%';
```

This retrieves names beginning with `A`.

Examples of matching values:

```text
Alice
Andrew
Adam
```

**Ends with a specific value**

```sql
SELECT *
FROM users
WHERE name LIKE '%a';
```

This retrieves names ending with `a`.

**Contains a specific value**

```sql
SELECT *
FROM users
WHERE name LIKE '%li%';
```

This retrieves names containing `li` anywhere.

**Matches a single character**

```sql
SELECT *
FROM users
WHERE name LIKE '_o%';
```

This retrieves names whose second character is `o`.

For example:

```text
Bob
Tom
```

**Case sensitivity**

In PostgreSQL:

* `LIKE` is case-sensitive.
* `ILIKE` performs case-insensitive matching.

Example:

```sql
SELECT *
FROM users
WHERE name ILIKE 'a%';
```

This matches names beginning with either uppercase or lowercase `a`.

**NOT LIKE**

```sql
SELECT *
FROM users
WHERE name NOT LIKE 'A%';
```

This excludes names beginning with uppercase `A`.

# 🗁 NULL Values and IS NULL

`NULL` represents missing, unknown, or unavailable information.

It is not equivalent to:

* Zero (`0`).
* An empty string (`''`).
* `FALSE`.
* A regular string containing the word `'NULL'`.

Consider a table:

| id | name | phone |
| ---: | --- | --- |
| 1 | Alice | 01700000001 |
| 2 | Bob | NULL |
| 3 | Charlie | 01800000003 |

To retrieve rows where `phone` is NULL, use `IS NULL`.

```sql
SELECT *
FROM users
WHERE phone IS NULL;
```

Result:

| id | name | phone |
|---:|---|---|
| 2 | Bob | NULL |

To retrieve rows where `phone` is not NULL:

```sql
SELECT *
FROM users
WHERE phone IS NOT NULL;
```

**Why not use `= NULL`?**

Incorrect:

```sql
SELECT *
FROM users
WHERE phone = NULL;
```

Correct:

```sql
SELECT *
FROM users
WHERE phone IS NULL;
```

SQL uses three-valued logic to handle NULL:

* `TRUE`
* `FALSE`
* `UNKNOWN`

Comparisons involving `NULL` generally produce `UNKNOWN`, not `TRUE` or `FALSE`.

For example:

```sql
SELECT
    NULL = NULL AS equality_result,
    NULL <> NULL AS inequality_result,
    NULL IS NULL AS null_check;
```

Conceptual result:

| equality_result | inequality_result | null_check |
|---|---|---|
| NULL | NULL | TRUE |

A `WHERE` clause returns rows only when its condition evaluates to `TRUE`. Rows evaluating to `FALSE` or `UNKNOWN` are excluded.

# 🗁 IS DISTINCT FROM

PostgreSQL supports `IS DISTINCT FROM` for NULL-safe comparisons.

Unlike ordinary comparison operators, it treats `NULL` as a comparable value.

Example:

```sql
SELECT
    NULL IS DISTINCT FROM NULL AS result1,
    NULL IS DISTINCT FROM 10 AS result2,
    10 IS DISTINCT FROM 10 AS result3;
```

Result:

| result1 | result2 | result3 |
|---|---|---|
| FALSE | TRUE | FALSE |

You can also use it in a `WHERE` clause.

```sql
SELECT *
FROM users
WHERE phone IS DISTINCT FROM '01700000001';
```

This returns rows whose phone value differs from the specified value, including rows where `phone` is NULL.

The inverse operator is:

```sql
IS NOT DISTINCT FROM
```

It considers two NULL values equal for comparison purposes.

# 🗁 EXISTS Operator — Preview

`EXISTS` checks whether a subquery returns at least one row.

It returns a Boolean result.

Example:

```sql
SELECT *
FROM users AS u
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.id
);
```

This retrieves users who have at least one matching order.

`EXISTS` is particularly useful when checking relationships between tables.

It will be covered in greater detail in the Subqueries section.

# 🗁 WHERE with Different Data Types

The `WHERE` clause can filter values of different data types.

**Numeric columns**

```sql
SELECT *
FROM products
WHERE price >= 100;
```

**Text columns**

```sql
SELECT *
FROM users
WHERE city = 'Dhaka';
```

**Boolean columns**

```sql
SELECT *
FROM users
WHERE active = TRUE;
```

You can also write:

```sql
SELECT *
FROM users
WHERE active;
```

**Date columns**

```sql
SELECT *
FROM orders
WHERE order_date >= DATE '2026-01-01';
```

**Timestamp columns**

```sql
SELECT *
FROM orders
WHERE created_at >= TIMESTAMP '2026-01-01 00:00:00';
```

Use values compatible with the column's data type. PostgreSQL supports explicit type literals, such as `DATE`, `TIME`, and `TIMESTAMP`.

# 🗁 WHERE and Indexes

Indexes can help PostgreSQL locate matching rows without scanning every row in a table.

For example:

```sql
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

If an appropriate index exists on `email`, PostgreSQL may use it to locate the matching record efficiently.

Create an index:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

However, an index does not guarantee that PostgreSQL will use it for every query.

The query planner considers:

* Table size.
* Number of matching rows.
* Index selectivity.
* Available indexes.
* Estimated execution cost.
* Statistics about the table.

For small tables or conditions matching a large percentage of rows, a sequential scan may be more efficient.

Indexing and query optimization are covered in dedicated sections.

# 🗁 WHERE vs HAVING

Both `WHERE` and `HAVING` filter query results, but they operate at different stages.

| Feature | WHERE | HAVING |
| --- | --- | --- |
| Filters | Individual rows | Groups |
| Processing stage | Before grouping | After grouping |
| Aggregate conditions | Cannot directly filter aggregate results | Can filter aggregate results |
| Common use | Filter records | Filter grouped results |

Example using `WHERE`:

```sql
SELECT *
FROM products
WHERE price > 100;
```

This filters individual products.

Example using `HAVING`:

```sql
SELECT
    category_id,
    COUNT(*) AS product_count
FROM products
GROUP BY category_id
HAVING COUNT(*) > 5;
```

This retrieves categories containing more than five products.

The `GROUP BY` and aggregate concepts will be covered in their dedicated documents.

# 🗁 Common Mistakes

**Using `=` instead of `IS NULL`**

Incorrect:

```sql
WHERE phone = NULL;
```

Correct:

```sql
WHERE phone IS NULL;
```

**Forgetting quotes around string values**

Incorrect:

```sql
WHERE city = Dhaka;
```

Correct:

```sql
WHERE city = 'Dhaka';
```

**Using `AND` when `OR` is required**

Incorrect:

```sql
WHERE city = 'Dhaka'
  AND city = 'Chattogram';
```

A single city value cannot satisfy both conditions simultaneously.

Correct:

```sql
WHERE city = 'Dhaka'
   OR city = 'Chattogram';
```

**Ignoring operator precedence**

Incorrectly assuming `OR` is evaluated before `AND` can produce unexpected results.

Use parentheses to make the intended logic explicit.

**Using `BETWEEN` without understanding its boundaries**

`BETWEEN` includes both endpoints.

For timestamps, use an exclusive upper boundary when filtering complete date periods.

**Using `NOT IN` with NULL values**

A NULL inside a `NOT IN` list can make the condition evaluate to UNKNOWN.

Ensure the list is free of NULL values or choose an alternative approach.

**Using `LIKE` when case-insensitive matching is required**

In PostgreSQL, use `ILIKE` when case-insensitive pattern matching is intended.

# 🗁 Practical Exercises

Use the sample `users` and `products` tables from the SELECT document.

**Exercise: Basic Filtering**

* Retrieve users who live in Dhaka.
* Retrieve users who are active.
* Retrieve users who are inactive.
* Retrieve products priced above 100.
* Retrieve products priced below 50.

**Exercise: Comparison Operators**

* Find products priced exactly 100.
* Find products priced at least 500.
* Find products priced no more than 200.
* Find products whose price is not 100.

**Exercise: Logical Operators**

* Find active users from Dhaka.
* Find users from Dhaka or Sylhet.
* Find inactive users who live in Khulna.
* Find products priced above 100 and below 1000.
* Find products priced below 50 or belonging to category 3.

**Exercise: IN and BETWEEN**

* Find users from Dhaka, Sylhet, or Khulna.
* Find users who do not live in Dhaka or Chattogram.
* Find products priced between 100 and 500.
* Find products outside the price range of 100 to 500.

**Exercise: Pattern Matching**

* Find users whose names begin with `A`.
* Find users whose names end with `e`.
* Find users whose names contain `ar`.
* Find users whose emails contain `example`.
* Find users whose names begin with `a`, regardless of case.

**Exercise: NULL Handling**

Create a `customers` table with a nullable `phone` column.

* Insert records with both NULL and non-NULL phone numbers.
* Retrieve customers without phone numbers.
* Retrieve customers with phone numbers.
* Compare NULL values using `IS DISTINCT FROM`.

**Exercise: Combined Conditions**

Write a query that retrieves active users from Dhaka or Chattogram.

Write another query that retrieves products that:

* Cost between 100 and 1000.
* Belong to category 2 or category 3.
* Have a non-NULL price.

# 🗁 Knowledge Check

* What is the purpose of the `WHERE` clause?
* What is the difference between `=` and `<>`?
* What is the difference between `AND` and `OR`?
* What does the `NOT` operator do?
* Why are parentheses useful when combining conditions?
* What is the purpose of the `IN` operator?
* Does `BETWEEN` include its boundary values?
* What do `%` and `_` represent in a `LIKE` pattern?
* What is the difference between `LIKE` and `ILIKE` in PostgreSQL?
* Why should you use `IS NULL` instead of `= NULL`?
* What is SQL's three-valued logic?
* What is the difference between `IS DISTINCT FROM` and `<>`?
* What is the difference between `WHERE` and `HAVING`?
* How can an index improve a filtered query?
* Why can `NOT IN` behave unexpectedly when its list contains NULL?

# 🗁 Key Takeaways

* `WHERE` filters rows based on specified conditions.
* Comparison operators evaluate relationships between values.
* `AND`, `OR`, and `NOT` combine or reverse conditions.
* Parentheses make complex logical conditions explicit.
* `IN` checks membership in a list of values.
* `BETWEEN` checks an inclusive range.
* `LIKE` and `ILIKE` perform case-sensitive and case-insensitive pattern matching, respectively.
* `IS NULL` and `IS NOT NULL` handle missing values.
* PostgreSQL's `IS DISTINCT FROM` supports NULL-safe comparisons.
* SQL uses three-valued logic: TRUE, FALSE, and UNKNOWN.
* `WHERE` filters individual rows, while `HAVING` filters grouped results.
* Appropriate indexes can improve filtering performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — WHERE Clause](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html)
* [PostgreSQL Documentation — Pattern Matching](https://www.postgresql.org/docs/current/functions-matching.html)
* [PostgreSQL Documentation — Logical Operators](https://www.postgresql.org/docs/current/functions-logical.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
