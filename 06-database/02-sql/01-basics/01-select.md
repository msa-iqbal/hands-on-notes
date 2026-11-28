# SQL SELECT Statement

The `SELECT` statement is used to retrieve data from one or more database tables.

It is one of the most frequently used SQL statements because applications, reports, dashboards, and database administrators constantly need to read stored information.

With `SELECT`, you can:

* Retrieve all columns from a table.
* Retrieve specific columns.
* Retrieve calculated values.
* Use expressions and aliases.
* Retrieve distinct values.
* Combine data from multiple tables.
* Filter and sort results.
* Perform aggregate calculations.

This document focuses on the fundamentals of `SELECT`, including its syntax, column selection, expressions, aliases, and practical usage.

# 🗁 What Is SELECT?

`SELECT` is an SQL query statement that retrieves information from a database.

Basic syntax:

```sql
SELECT column1, column2
FROM table_name;
```

Example:

```sql
SELECT name, email
FROM users;
```

This query retrieves the `name` and `email` columns from the `users` table.

The original table remains unchanged because `SELECT` retrieves data rather than modifying it.

# 🗁 Sample Database

The examples throughout this document use an e-commerce database.

Consider the following `users` table:

**users**

| id | name | email | city | active |
| ---: | --- | --- | --- | --- |
| 1 | Alice | <alice@example.com> | Dhaka | TRUE |
| 2 | Bob | <bob@example.com> | Chattogram | TRUE |
| 3 | Charlie | <charlie@example.com> | Sylhet | FALSE |
| 4 | David | <david@example.com> | Dhaka | TRUE |
| 5 | Emma | <emma@example.com> | Khulna | FALSE |

Example table creation:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150),
    city VARCHAR(100),
    active BOOLEAN
);
```

Insert sample records:

```sql
INSERT INTO users (name, email, city, active)
VALUES
    ('Alice', 'alice@example.com', 'Dhaka', TRUE),
    ('Bob', 'bob@example.com', 'Chattogram', TRUE),
    ('Charlie', 'charlie@example.com', 'Sylhet', FALSE),
    ('David', 'david@example.com', 'Dhaka', TRUE),
    ('Emma', 'emma@example.com', 'Khulna', FALSE);
```

# 🗁 Selecting All Columns

The asterisk (`*`) selects all columns from a table.

Syntax:

```sql
SELECT *
FROM table_name;
```

Example:

```sql
SELECT *
FROM users;
```

Result:

| id | name | email | city | active |
| ---: | --- | --- | --- | --- |
| 1 | Alice | <alice@example.com> | Dhaka | TRUE |
| 2 | Bob | <bob@example.com> | Chattogram | TRUE |
| 3 | Charlie | <charlie@example.com> | Sylhet | FALSE |
| 4 | David | <david@example.com> | Dhaka | TRUE |
| 5 | Emma | <emma@example.com> | Khulna | FALSE |

The `*` tells the database to return every column in the selected table.

**When to use `SELECT *`:**

* Exploring an unfamiliar table.
* Inspecting sample data.
* Debugging database records.
* Quickly testing queries during development.

**Why avoid `SELECT *` in many production queries?**

* It retrieves unnecessary columns.
* It can increase network traffic.
* It may require additional data processing.
* It makes application dependencies less explicit.
* Adding new columns can unexpectedly change the returned result structure.

For production application queries, explicitly selecting required columns is generally preferable.

# 🗁 Selecting Specific Columns

You can retrieve only the columns needed by your application.

Syntax:

```sql
SELECT column1, column2
FROM table_name;
```

Example:

```sql
SELECT name, email
FROM users;
```

Result:

| name | email |
| --- | --- |
| Alice | <alice@example.com> |
| Bob | <bob@example.com> |
| Charlie | <charlie@example.com> |
| David | <david@example.com> |
| Emma | <emma@example.com> |

Only the requested columns are returned.

**Selecting one column:**

```sql
SELECT name
FROM users;
```

**Selecting multiple columns:**

```sql
SELECT id, name, city
FROM users;
```

Column order in the `SELECT` clause determines the order of columns in the result.

For example:

```sql
SELECT email, name, id
FROM users;
```

The result columns appear in this order:

```text
email | name | id
```

# 🗁 Selecting Columns from Multiple Tables

When working with multiple tables, you can qualify a column using its table name.

Syntax:

```sql
SELECT table_name.column_name
FROM table_name;
```

Example:

```sql
SELECT users.name, users.email
FROM users;
```

You can also use table aliases:

```sql
SELECT u.name, u.email
FROM users AS u;
```

Here:

* `users` is the original table.
* `u` is its alias.
* `u.name` references the `name` column.
* `u.email` references the `email` column.

Table aliases become particularly useful when joining multiple tables.

# 🗁 Selecting Calculated Values

`SELECT` can return expressions and calculated values without requiring those expressions to be stored in a table.

Example:

```sql
SELECT 10 + 20;
```

Result:

| ?column? |
|---:|
| 30 |

You can perform arithmetic operations:

```sql
SELECT
    100 + 50 AS addition,
    100 - 50 AS subtraction,
    100 * 50 AS multiplication,
    100 / 50 AS division;
```

Result:

| addition | subtraction | multiplication | division |
|---:|---:|---:|---:|
| 150 | 50 | 5000 | 2 |

Common arithmetic operators:

| Operator | Operation |
| --- | --- |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulo (remainder) |

Example:

```sql
SELECT 17 % 5 AS remainder;
```

Result:

| remainder |
|---:|
| 2 |

# 🗁 Selecting Expressions from Table Columns

Expressions can operate on existing column values.

Consider a `products` table:

| id | name | price |
| ---: | --- | ---: |
| 1 | Laptop | 1000.00 |
| 2 | Keyboard | 50.00 |
| 3 | Mouse | 25.00 |

Example:

```sql
SELECT
    name,
    price,
    price * 1.10 AS price_with_tax
FROM products;
```

Result:

| name | price | price_with_tax |
| --- | ---: | ---: |
| Laptop | 1000.00 | 1100.00 |
| Keyboard | 50.00 | 55.00 |
| Mouse | 25.00 | 27.50 |

The expression calculates a new value for each returned row.

The calculation does not modify the original `price` column.

# 🗁 Using Column Aliases

An alias assigns a temporary name to a column or expression in a query result.

Aliases improve readability and make calculated columns easier to understand.

Syntax:

```sql
SELECT column_name AS alias_name
FROM table_name;
```

Example:

```sql
SELECT
    name AS product_name,
    price AS product_price
FROM products;
```

Result:

| product_name | product_price |
| --- | ---: |
| Laptop | 1000.00 |
| Keyboard | 50.00 |
| Mouse | 25.00 |

You can omit the `AS` keyword:

```sql
SELECT
    name product_name,
    price product_price
FROM products;
```

Both forms are valid in PostgreSQL.

**Aliasing calculated expressions:**

```sql
SELECT
    price,
    price * 0.15 AS tax_amount,
    price * 1.15 AS total_price
FROM products;
```

**Aliases containing spaces:**

Use double quotes when an alias contains spaces or requires a particular capitalization.

```sql
SELECT
    name AS "Product Name",
    price AS "Product Price"
FROM products;
```

In PostgreSQL, unquoted identifiers are folded to lowercase. Quoted identifiers preserve their specified case and must be referenced using the same quoted spelling.

# 🗁 Selecting String Values

A `SELECT` statement can return string literals.

String values are written inside single quotes.

Example:

```sql
SELECT 'Hello, World!' AS message;
```

Result:

| message |
|---|
| Hello, World! |

You can return multiple values:

```sql
SELECT
    'Alice' AS name,
    'Dhaka' AS city,
    'Bangladesh' AS country;
```

Result:

| name | city | country |
|---|---|---|
| Alice | Dhaka | Bangladesh |

String literals can also be combined with table columns.

```sql
SELECT
    name,
    'Bangladesh' AS country
FROM users;
```

Every returned user receives the same constant country value in the result.

This does not add a permanent column to the table.

# 🗁 Selecting Boolean Values

SQL supports Boolean values.

In PostgreSQL, Boolean literals include:

* `TRUE`
* `FALSE`
* `NULL` (unknown Boolean state)

Example:

```sql
SELECT
    TRUE AS is_active,
    FALSE AS is_deleted;
```

Result:

| is_active | is_deleted |
|---|---|
| TRUE | FALSE |

You can also return Boolean expressions:

```sql
SELECT
    100 > 50 AS is_greater,
    10 = 20 AS is_equal,
    5 < 10 AS is_less;
```

Result:

| is_greater | is_equal | is_less |
|---|---|---|
| TRUE | FALSE | TRUE |

# 🗁 Selecting Date and Time Values

PostgreSQL provides several date and time types and functions.

You can retrieve the current date:

```sql
SELECT CURRENT_DATE;
```

Retrieve the current time:

```sql
SELECT CURRENT_TIME;
```

Retrieve the current timestamp:

```sql
SELECT CURRENT_TIMESTAMP;
```

Return multiple temporal values:

```sql
SELECT
    CURRENT_DATE AS today,
    CURRENT_TIME AS current_time,
    CURRENT_TIMESTAMP AS current_timestamp;
```

These expressions are evaluated by the database.

The exact displayed timestamp depends on the database session's time zone and formatting configuration.

# 🗁 Using Functions in SELECT

SQL functions can be used directly inside the `SELECT` clause.

Examples:

```sql
SELECT
    UPPER('hello') AS uppercase_text,
    LOWER('WORLD') AS lowercase_text,
    LENGTH('Database') AS character_count;
```

Result:

| uppercase_text | lowercase_text | character_count |
|---|---|---:|
| HELLO | world | 8 |

Functions can also operate on table columns.

```sql
SELECT
    name,
    UPPER(name) AS uppercase_name
FROM users;
```

This returns the original name and its uppercase representation.

More function categories will be covered in the SQL Functions section.

# 🗁 DISTINCT — Preview

`DISTINCT` removes duplicate rows from a query result.

Example:

```sql
SELECT DISTINCT city
FROM users;
```

Result:

| city |
| --- |
| Dhaka |
| Chattogram |
| Sylhet |
| Khulna |

Although multiple users may live in Dhaka, the city appears only once.

`DISTINCT` can also operate on multiple columns:

```sql
SELECT DISTINCT city, active
FROM users;
```

In this case, uniqueness is determined by the combination of `city` and `active`.

The dedicated DISTINCT document covers this feature in detail.

# 🗁 SELECT Execution Order

SQL statements are written in a particular syntax order, but the database processes their logical query operations according to a different conceptual order.

For a basic query:

```sql
SELECT name, city
FROM users
WHERE active = TRUE
ORDER BY name
LIMIT 10;
```

The simplified logical processing order is:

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

This is a conceptual logical order, not a guarantee of the physical execution order chosen by the query optimizer.

Understanding logical processing order helps explain why a column alias defined in `SELECT` generally cannot be referenced in the same query's `WHERE` clause.

# 🗁 SELECT with Comments

SQL supports comments that help explain queries.

**Single-line comments:**

```sql
-- Retrieve user names and email addresses
SELECT name, email
FROM users;
```

**Multi-line comments:**

```sql
/*
Retrieve product information.
Only the selected columns are returned.
*/

SELECT id, name, price
FROM products;
```

Comments are ignored during normal SQL statement execution.

# 🗁 SELECT Best Practices

* Select only the columns required by the application.
* Use meaningful column aliases.
* Qualify column names when working with multiple tables.
* Use consistent SQL formatting and indentation.
* Avoid unnecessary expressions and calculations.
* Use `SELECT *` mainly for exploration and debugging.
* Use explicit column lists in production queries.
* Understand the data types returned by expressions.
* Use parentheses when complex expressions require clearer grouping.
* Test queries with realistic datasets.
* Use `EXPLAIN` when investigating query execution.
* Remember that `SELECT` does not modify the original table data.

# 🗁 Common Mistakes

**Using a nonexistent column**

Incorrect:

```sql
SELECT username
FROM users;
```

If the table contains `name` rather than `username`, PostgreSQL reports a column error.

Correct:

```sql
SELECT name
FROM users;
```

**Forgetting the FROM clause**

Incorrect:

```sql
SELECT name;
```

This is valid only when `name` is otherwise available as an expression or reference in the query context. It cannot retrieve a table's column without specifying its source.

Correct:

```sql
SELECT name
FROM users;
```

**Using single quotes for column identifiers**

Incorrect:

```sql
SELECT 'name'
FROM users;
```

This returns the literal string `name` for every row.

Correct:

```sql
SELECT name
FROM users;
```

**Confusing aliases with permanent column names**

```sql
SELECT
    price * 1.10 AS final_price
FROM products;
```

`final_price` exists only in the query result. It does not become a permanent table column.

**Assuming SELECT always returns records in a predictable order**

Without `ORDER BY`, SQL does not guarantee the order of returned rows.

Use:

```sql
SELECT *
FROM users
ORDER BY id;
```

when a specific order is required.

# 🗁 Practical Exercises

Use the sample `users` and `products` tables to practice.

**Exercise: Basic Column Selection**

* Retrieve every column from `users`.
* Retrieve only `name` and `email`.
* Retrieve only `id`, `name`, and `city`.
* Change the column order in the result.

**Exercise: Expressions**

* Calculate the price of each product after adding 10%.
* Calculate a 15% discount for each product.
* Return the sum of 100 and 250.
* Calculate the remainder of 29 divided by 6.

**Exercise: Aliases**

* Rename `name` to `user_name`.
* Rename `price` to `product_price`.
* Create an alias called `discounted_price`.
* Create an alias containing a space.

**Exercise: Literal Values**

* Return your name as a string.
* Return `TRUE` and `FALSE` as Boolean values.
* Return the current date.
* Return the current timestamp.
* Add a constant country column to a user query.

**Exercise: Functions**

* Convert all user names to uppercase.
* Convert all emails to lowercase.
* Calculate the length of every user name.
* Return the current date using a SQL expression.

**Exercise: Combined SELECT**

Write a query that retrieves:

* User name.
* User email.
* User city.
* A constant country value of `Bangladesh`.

Give each returned column a meaningful alias.

# 🗁 Knowledge Check

* What is the purpose of the `SELECT` statement?
* What does the asterisk (`*`) represent?
* How do you select specific columns from a table?
* How can you reference a column using its table name?
* What is a column alias?
* What is the difference between a column alias and a permanent table column?
* How do you perform arithmetic calculations inside `SELECT`?
* How do you return a string literal?
* What is the difference between single quotes and double quotes in PostgreSQL?
* How can you retrieve the current date and timestamp?
* Can SQL functions be used inside the `SELECT` clause?
* What does `DISTINCT` do?
* Does `SELECT` modify the original table?
* Does SQL guarantee result ordering without `ORDER BY`?
* What is the conceptual logical processing order of a SELECT query?

# 🗁 Key Takeaways

* `SELECT` retrieves information from database tables.
* The asterisk (`*`) selects all available columns.
* Explicit column selection improves query clarity and avoids unnecessary data retrieval.
* Expressions allow calculations directly inside SQL queries.
* Aliases provide meaningful names for returned columns and expressions.
* SQL can return string literals, Boolean values, and date/time expressions.
* Functions can be used inside `SELECT`.
* `DISTINCT` removes duplicate result rows.
* Without `ORDER BY`, result ordering is not guaranteed.
* `SELECT` retrieves data without modifying the original table.

# 🗁 Further Reading

* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — Value Expressions](https://www.postgresql.org/docs/current/sql-expressions.html)
* [PostgreSQL Documentation — Functions and Operators](https://www.postgresql.org/docs/current/functions.html)
* [PostgreSQL Documentation — Date/Time Functions](https://www.postgresql.org/docs/current/functions-datetime.html)
