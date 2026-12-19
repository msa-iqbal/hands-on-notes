# SQL NULL Functions

NULL functions are SQL functions and expressions used to handle missing, unknown, or undefined values in database records.

In relational databases, NULL represents the absence of a known value. It is not the same as zero, an empty string, or FALSE.

NULL handling is important for applications that manage:

* Optional user information.
* Incomplete customer profiles.
* Missing payment details.
* Unavailable product information.
* Optional configuration values.
* Financial calculations.
* Data imports and migrations.
* Reports and analytics.

PostgreSQL provides several functions and expressions for handling NULL values, including `COALESCE()`, `NULLIF()`, `GREATEST()`, `LEAST()`, and the `IS NULL` and `IS NOT NULL` predicates.

# 🗁 Understanding NULL

NULL represents a missing or unknown value.

Consider a users table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150),
    phone VARCHAR(20),
    age INTEGER
);
```

Insert sample records:

```sql
INSERT INTO users (name, email, phone, age)
VALUES
    ('Alice', 'alice@example.com', '01710000001', 25),
    ('Bob', NULL, '01710000002', 30),
    ('Charlie', 'charlie@example.com', NULL, NULL),
    ('David', '', '01710000004', 0),
    ('Emma', NULL, NULL, 28);
```

The table contains different kinds of values:

| Name | Email | Phone | Age |
| --- | --- | --- | ---: |
| Alice | <alice@example.com> | 01710000001 | 25 |
| Bob | NULL | 01710000002 | 30 |
| Charlie | <charlie@example.com> | NULL | NULL |
| David | Empty string | 01710000004 | 0 |
| Emma | NULL | NULL | 28 |

Understand these distinctions:

| Value | Meaning |
| --- | --- |
| `NULL` | Missing or unknown value |
| `0` | Numeric zero |
| `''` | Empty string |
| `FALSE` | Boolean false |
| `' '` | String containing whitespace |

These values are not interchangeable.

# 🗁 NULL and SQL Three-Valued Logic

SQL uses three-valued logic when evaluating expressions involving NULL.

The possible logical results are:

* TRUE
* FALSE
* UNKNOWN

For example:

```sql
SELECT NULL = NULL;
```

Result:

```text
NULL
```

The comparison is UNKNOWN because SQL cannot determine whether two unknown values are equal.

Another example:

```sql
SELECT NULL > 10;
```

Result:

```text
NULL
```

A comparison involving NULL generally produces UNKNOWN.

This behavior affects WHERE, HAVING, JOIN conditions, and other SQL expressions.

# 🗁 IS NULL

`IS NULL` checks whether a value is NULL.

Syntax:

```sql
column IS NULL
```

Example:

```sql
SELECT *
FROM users
WHERE email IS NULL;
```

This retrieves users whose email is missing.

Find users without phone numbers:

```sql
SELECT *
FROM users
WHERE phone IS NULL;
```

Find users whose age is missing:

```sql
SELECT *
FROM users
WHERE age IS NULL;
```

Use IS NULL instead of the equality operator.

Incorrect:

```sql
SELECT *
FROM users
WHERE email = NULL;
```

Correct:

```sql
SELECT *
FROM users
WHERE email IS NULL;
```

# 🗁 IS NOT NULL

`IS NOT NULL` checks whether a value contains a non-NULL value.

Syntax:

```sql
column IS NOT NULL
```

Example:

```sql
SELECT *
FROM users
WHERE email IS NOT NULL;
```

Find users with phone numbers:

```sql
SELECT *
FROM users
WHERE phone IS NOT NULL;
```

Find users whose age is available:

```sql
SELECT *
FROM users
WHERE age IS NOT NULL;
```

# 🗁 COALESCE()

`COALESCE()` returns the first non-NULL value from a list of expressions.

It is one of the most commonly used NULL-handling functions.

Syntax:

```sql
COALESCE(value1, value2, ..., fallback_value)
```

Example:

```sql
SELECT COALESCE(NULL, NULL, 'Hello');
```

Result:

```text
Hello
```

Another example:

```sql
SELECT COALESCE(NULL, 'Default Value', 'Another Value');
```

Result:

```text
Default Value
```

PostgreSQL evaluates the arguments from left to right and returns the first non-NULL expression.

**Replace NULL with a default value**

```sql
SELECT
    name,
    COALESCE(email, 'No email provided') AS email
FROM users;
```

Possible result:

| name | email |
| --- | --- |
| Alice | <alice@example.com> |
| Bob | No email provided |
| Charlie | <charlie@example.com> |
| David | Empty string |
| Emma | No email provided |

Notice that COALESCE does not replace empty strings. An empty string is not NULL.

**Replace missing phone numbers**

```sql
SELECT
    name,
    COALESCE(phone, 'Not available') AS phone
FROM users;
```

**Provide multiple fallback values**

```sql
SELECT
    name,
    COALESCE(
        email,
        phone,
        'No contact information'
    ) AS contact
FROM users;
```

The expression returns:

* Email if available.
* Otherwise, phone if available.
* Otherwise, the fallback text.

**Use COALESCE() in calculations**

Consider an orders table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    amount NUMERIC(12, 2),
    discount NUMERIC(12, 2)
);
```

Insert sample records:

```sql
INSERT INTO orders (customer_name, amount, discount)
VALUES
    ('Alice', 1000, 100),
    ('Bob', 1500, NULL),
    ('Charlie', NULL, 50),
    ('David', 2000, 0);
```

Calculate the final amount while treating a missing discount as zero:

```sql
SELECT
    customer_name,
    amount,
    COALESCE(discount, 0) AS discount,
    amount - COALESCE(discount, 0) AS final_amount
FROM orders;
```

This prevents a missing discount from making the subtraction result NULL.

However, a missing amount remains NULL because COALESCE only replaces the values explicitly covered by its expression.

# 🗁 NULLIF()

`NULLIF()` compares two expressions.

If they are equal, it returns NULL. Otherwise, it returns the first expression.

Syntax:

```sql
NULLIF(value1, value2)
```

Example:

```sql
SELECT NULLIF(10, 10);
```

Result:

```text
NULL
```

Another example:

```sql
SELECT NULLIF(10, 20);
```

Result:

```text
10
```

**Prevent division by zero**

One common use of NULLIF() is preventing division-by-zero errors.

Incorrect:

```sql
SELECT 100 / 0;
```

This produces a division-by-zero error.

Correct:

```sql
SELECT 100 / NULLIF(0, 0);
```

Result:

```text
NULL
```

Because NULLIF(0, 0) returns NULL, the division produces NULL instead of raising a division-by-zero error.

**Calculate a success percentage**

Consider:

```sql
SELECT
    successful_orders,
    total_orders,
    (
        successful_orders::NUMERIC
        / NULLIF(total_orders, 0)
    ) * 100 AS success_percentage
FROM order_statistics;
```

When total_orders is zero, the percentage becomes NULL rather than causing an error.

**Convert empty strings into NULL**

```sql
SELECT NULLIF('', '');
```

Result:

```text
NULL
```

This is useful when processing imported data that uses empty strings to represent missing values.

Example:

```sql
SELECT
    name,
    NULLIF(email, '') AS normalized_email
FROM users;
```

This converts empty email strings into NULL while preserving existing non-empty values.

# 🗁 COALESCE() vs NULLIF()

These functions solve different problems.

| Function | Purpose | Example | Result |
| --- | --- | --- | --- |
| `COALESCE()` | Returns the first non-NULL value | `COALESCE(NULL, 10)` | `10` |
| `NULLIF()` | Returns NULL when two values are equal | `NULLIF(10, 10)` | `NULL` |

Use COALESCE() when you need a fallback value.

Use NULLIF() when you need to convert a particular value into NULL.

They can also be combined:

```sql
SELECT COALESCE(
    NULLIF('', ''),
    'Default Value'
);
```

Result:

```text
Default Value
```

This first converts the empty string into NULL and then supplies a fallback value.

# 🗁 GREATEST() and LEAST() with NULL

PostgreSQL supports GREATEST() and LEAST() for comparing multiple values.

`GREATEST()` returns the largest non-NULL value.

```sql
SELECT GREATEST(10, 25, 15);
```

Result:

```text
25
```

`LEAST()` returns the smallest non-NULL value.

```sql
SELECT LEAST(10, 25, 15);
```

Result:

```text
10
```

An important PostgreSQL behavior is that NULL arguments are ignored if at least one non-NULL argument exists.

Example:

```sql
SELECT GREATEST(10, NULL, 25);
```

Result:

```text
25
```

Another example:

```sql
SELECT LEAST(NULL, 10, 5);
```

Result:

```text
5
```

If every argument is NULL, the result is NULL.

```sql
SELECT GREATEST(NULL, NULL, NULL);
```

Result:

```text
NULL
```

This behavior differs from the behavior of some other database systems.

**Use GREATEST() and LEAST() with table data**

```sql
SELECT
    name,
    age,
    GREATEST(age, 18) AS minimum_age
FROM users;
```

For a NULL age, GREATEST() returns 18 because PostgreSQL ignores the NULL argument.

If that is not the desired behavior, handle NULL explicitly:

```sql
SELECT
    name,
    CASE
        WHEN age IS NULL THEN NULL
        ELSE GREATEST(age, 18)
    END AS minimum_age
FROM users;
```

# 🗁 CASE and NULL Handling

`CASE` provides conditional logic for handling NULL values.

Syntax:

```sql
CASE
    WHEN condition THEN result
    ELSE default_result
END
```

Example:

```sql
SELECT
    name,
    CASE
        WHEN email IS NULL THEN 'Email missing'
        ELSE email
    END AS email_status
FROM users;
```

Another example:

```sql
SELECT
    name,
    CASE
        WHEN age IS NULL THEN 'Unknown'
        WHEN age < 18 THEN 'Minor'
        ELSE 'Adult'
    END AS age_category
FROM users;
```

CASE is useful when NULL handling requires more complex business rules than a simple fallback value.

# 🗁 NULL Handling in Aggregate Functions

Aggregate functions behave differently when NULL values are present.

Consider:

```sql
CREATE TABLE employee_salaries (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    salary NUMERIC(12, 2)
);
```

Insert sample records:

```sql
INSERT INTO employee_salaries
    (employee_name, salary)
VALUES
    ('Alice', 50000),
    ('Bob', 60000),
    ('Charlie', NULL),
    ('David', 70000),
    ('Emma', NULL);
```

**COUNT(*)**

Counts all rows, including rows containing NULL values.

```sql
SELECT COUNT(*)
FROM employee_salaries;
```

Result:

```text
5
```

**COUNT(column)**

Counts only non-NULL values in the specified column.

```sql
SELECT COUNT(salary)
FROM employee_salaries;
```

Result:

```text
3
```

**SUM()**

Ignores NULL values when calculating the sum.

```sql
SELECT SUM(salary)
FROM employee_salaries;
```

Result:

```text
180000
```

**AVG()**

Ignores NULL values when calculating the average.

```sql
SELECT AVG(salary)
FROM employee_salaries;
```

Result:

```text
60000
```

**MIN() and MAX()**

Ignore NULL values when calculating minimum and maximum values.

```sql
SELECT
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employee_salaries;
```

**Replace NULL in aggregate results**

```sql
SELECT COALESCE(
    SUM(salary),
    0
) AS total_salary
FROM employee_salaries
WHERE salary < 0;
```

If no matching non-NULL values exist, SUM() returns NULL. COALESCE() converts that result into zero.

Remember that COUNT(*) returns zero when no rows match, while SUM(), AVG(), MIN(), and MAX() generally return NULL when there are no non-NULL input values.

# 🗁 NULL Handling in WHERE Conditions

Comparisons involving NULL produce UNKNOWN rather than TRUE or FALSE.

Example:

```sql
SELECT *
FROM users
WHERE age = NULL;
```

This does not retrieve rows with NULL ages.

Correct:

```sql
SELECT *
FROM users
WHERE age IS NULL;
```

Consider:

```sql
SELECT *
FROM users
WHERE age > 18;
```

Rows with NULL ages are excluded because the comparison evaluates to UNKNOWN.

A condition in WHERE retains only rows for which the condition evaluates to TRUE.

**Combine NULL conditions**

```sql
SELECT *
FROM users
WHERE email IS NULL
   OR phone IS NULL;
```

Find users who have both email and phone:

```sql
SELECT *
FROM users
WHERE email IS NOT NULL
  AND phone IS NOT NULL;
```

# 🗁 NULL Handling in JOIN Operations

NULL values can affect JOIN conditions.

Consider two tables:

```sql
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE customer_profiles (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT,
    bio TEXT
);
```

Insert sample data:

```sql
INSERT INTO customers (id, name)
VALUES
    (1, 'Alice'),
    (2, 'Bob'),
    (3, 'Charlie');

INSERT INTO customer_profiles (id, customer_id, bio)
VALUES
    (1, 1, 'Software Engineer'),
    (2, 2, NULL);
```

Perform a LEFT JOIN:

```sql
SELECT
    customers.name,
    customer_profiles.bio
FROM customers
LEFT JOIN customer_profiles
    ON customers.id = customer_profiles.customer_id;
```

Possible result:

| name | bio |
| --- | --- |
| Alice | Software Engineer |
| Bob | NULL |
| Charlie | NULL |

Bob has a matching profile, but its bio is NULL.

Charlie has no matching profile, so the LEFT JOIN generates NULL values for the missing right-side row.

This distinction is important when analyzing joined data.

**Replace missing profile information**

```sql
SELECT
    customers.name,
    COALESCE(
        customer_profiles.bio,
        'No profile information'
    ) AS bio
FROM customers
LEFT JOIN customer_profiles
    ON customers.id = customer_profiles.customer_id;
```

COALESCE() handles both cases with the same fallback. If you need to distinguish a missing joined row from an existing row containing NULL, check the joined table's non-null primary key.

# 🗁 NULL-Safe Comparison with IS DISTINCT FROM

PostgreSQL provides `IS DISTINCT FROM` and `IS NOT DISTINCT FROM` for NULL-safe comparisons.

Unlike ordinary equality operators, these expressions treat NULL as a comparable state.

**IS DISTINCT FROM**

Returns TRUE when two values are different, treating NULL as a comparable value.

```sql
SELECT NULL IS DISTINCT FROM NULL;
```

Result:

```text
FALSE
```

```sql
SELECT NULL IS DISTINCT FROM 10;
```

Result:

```text
TRUE
```

```sql
SELECT 10 IS DISTINCT FROM 20;
```

Result:

```text
TRUE
```

**IS NOT DISTINCT FROM**

Returns TRUE when two values are equal, including when both are NULL.

```sql
SELECT NULL IS NOT DISTINCT FROM NULL;
```

Result:

```text
TRUE
```

```sql
SELECT 10 IS NOT DISTINCT FROM 10;
```

Result:

```text
TRUE
```

These expressions are useful when comparing nullable columns.

Example:

```sql
SELECT *
FROM users
WHERE age IS DISTINCT FROM 25;
```

This returns users whose age is different from 25, including users whose age is NULL.

# 🗁 NULL Handling with NOT IN

NULL can produce unexpected results when using NOT IN.

Example:

```sql
SELECT 1
WHERE 1 NOT IN (2, NULL);
```

The result is no row.

The expression is equivalent to checking whether 1 differs from both 2 and NULL. The second comparison evaluates to UNKNOWN, so the complete condition does not become TRUE.

When the subquery can return NULL, NOT EXISTS is often a safer alternative.

Example:

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM customer_profiles p
    WHERE p.customer_id = c.id
);
```

This retrieves customers without a matching profile, without being affected by unrelated NULL values in the subquery result.

# 🗁 NULL Handling During INSERT and UPDATE

NULL values can be inserted explicitly when a column permits NULL.

Example:

```sql
INSERT INTO users (name, email, phone, age)
VALUES (
    'Frank',
    NULL,
    NULL,
    NULL
);
```

You can also omit nullable columns:

```sql
INSERT INTO users (name)
VALUES ('Grace');
```

The omitted columns receive their default values or NULL when no default is defined.

**Update a value to NULL**

```sql
UPDATE users
SET email = NULL
WHERE id = 1;
```

**Replace NULL values**

```sql
UPDATE users
SET email = 'unknown@example.com'
WHERE email IS NULL;
```

**Update NULL values using COALESCE()**

```sql
UPDATE users
SET phone = COALESCE(phone, 'Not provided')
WHERE phone IS NULL;
```

Choose the replacement carefully. Storing placeholder text in a field intended for real contact information may create data-quality problems. Keeping NULL can be more appropriate.

# 🗁 NULL Constraints and DEFAULT Values

PostgreSQL supports constraints that control whether a column can contain NULL.

**NOT NULL**

Prevents a column from storing NULL values.

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL
);
```

**DEFAULT**

Provides a value when an INSERT statement omits the column.

```sql
CREATE TABLE notifications (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    message TEXT NOT NULL,
    is_read BOOLEAN DEFAULT FALSE
);
```

Insert a record:

```sql
INSERT INTO notifications (message)
VALUES ('Welcome to the application');
```

The `is_read` column receives FALSE.

Important distinction:

* DEFAULT is applied when a column is omitted or when DEFAULT is explicitly requested.
* Explicitly inserting NULL does not automatically trigger the default.
* NOT NULL prevents NULL from being stored.

Example:

```sql
INSERT INTO notifications (message, is_read)
VALUES ('Another notification', NULL);
```

This violates the NOT NULL constraint only if the column was defined with NOT NULL. In the table above, it is nullable, so the NULL value is accepted.

# 🗁 NULL Handling and Data Cleaning

Imported data frequently contains inconsistent representations of missing values.

For example:

* NULL
* Empty strings
* Strings containing spaces
* Text such as `'N/A'`
* Text such as `'Unknown'`

These values require normalization before they can be handled consistently.

**Convert empty strings into NULL**

```sql
SELECT
    NULLIF(email, '') AS normalized_email
FROM users;
```

**Treat empty strings and NULL as missing**

```sql
SELECT
    COALESCE(
        NULLIF(TRIM(email), ''),
        'No email provided'
    ) AS email
FROM users;
```

This handles:

* NULL values.
* Empty strings.
* Strings containing only whitespace.

For a permanent data-cleaning operation:

```sql
UPDATE users
SET email = NULL
WHERE email IS NOT NULL
  AND TRIM(email) = '';
```

You should also normalize other placeholder values when the data-import rules establish that they represent missing information.

# 🗁 Common Mistakes

**Using equality to compare NULL**

Incorrect:

```sql
WHERE email = NULL
```

Correct:

```sql
WHERE email IS NULL
```

**Confusing NULL with zero**

NULL means missing or unknown. Zero is a valid numeric value.

**Confusing NULL with an empty string**

An empty string is a real string value, not NULL.

**Assuming COALESCE() replaces empty strings**

COALESCE() only skips NULL values.

Use NULLIF() when empty strings should also be treated as missing.

**Assuming NULL equals NULL**

Ordinary equality comparisons involving NULL produce UNKNOWN.

Use IS NOT DISTINCT FROM for NULL-safe equality.

**Ignoring NULL in arithmetic**

Arithmetic involving NULL generally returns NULL.

```sql
SELECT 100 + NULL;
```

Result:

```text
NULL
```

Use COALESCE() when a missing numeric value should be treated as a defined fallback.

**Using NOT IN with nullable subqueries**

A NULL in the subquery result can cause unexpected filtering behavior.

Consider NOT EXISTS when checking for missing relationships.

**Replacing every NULL with zero**

Zero may have a different business meaning from unknown or missing data.

Choose fallback values according to the application's business rules.

**Assuming DEFAULT replaces explicit NULL**

A column default does not automatically replace an explicitly supplied NULL.

# 🗁 Practical Exercises

Create a table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150),
    phone VARCHAR(20),
    salary NUMERIC(12, 2),
    bonus NUMERIC(12, 2)
);
```

Insert sample records:

```sql
INSERT INTO employees
    (name, email, phone, salary, bonus)
VALUES
    ('Alice', 'alice@example.com', '01710000001', 50000, 5000),
    ('Bob', NULL, '01710000002', 60000, NULL),
    ('Charlie', 'charlie@example.com', NULL, NULL, 3000),
    ('David', '', '01710000004', 45000, 0),
    ('Emma', NULL, NULL, 70000, NULL);
```

**Exercise: NULL Identification**

* Find employees without email addresses.
* Find employees without phone numbers.
* Find employees without salary information.
* Find employees whose bonus is available.
* Find employees who have both email and phone numbers.

**Exercise: COALESCE()**

* Replace missing email addresses with `'No email'`.
* Replace missing phone numbers with `'Not provided'`.
* Replace missing bonuses with zero.
* Calculate total compensation using salary and bonus.
* Provide multiple fallback contact values.

**Exercise: NULLIF()**

* Convert empty email strings into NULL.
* Convert zero into NULL.
* Prevent division-by-zero errors.
* Combine NULLIF() with COALESCE().
* Normalize empty and whitespace-only strings.

**Exercise: Aggregate Functions**

* Count all employees.
* Count employees with salary information.
* Calculate the total salary.
* Calculate the average salary.
* Find the minimum and maximum salary.
* Replace a NULL aggregate result with zero.

**Exercise: CASE**

* Classify employees with missing email addresses.
* Classify employees with missing salary information.
* Display `'Unknown'` when a value is NULL.
* Calculate salary categories using conditional logic.

**Exercise: NULL-Safe Comparisons**

* Compare two NULL values using IS DISTINCT FROM.
* Compare two NULL values using IS NOT DISTINCT FROM.
* Find employees whose salary differs from a specified value, including NULL salaries.

**Exercise: Data Cleaning**

* Convert empty strings into NULL.
* Remove leading and trailing whitespace.
* Replace missing values with suitable defaults.
* Identify inconsistent placeholder values.
* Update records containing invalid or missing information.

# 🗁 Knowledge Check

* What does NULL represent in SQL?
* What is the difference between NULL, zero, and an empty string?
* What is SQL three-valued logic?
* Why does `column = NULL` not work?
* What is the purpose of IS NULL?
* What is the difference between IS NULL and IS NOT NULL?
* What does COALESCE() return?
* How does COALESCE() handle multiple arguments?
* Does COALESCE() replace empty strings?
* What does NULLIF() do?
* How can NULLIF() prevent division-by-zero errors?
* What is the difference between COALESCE() and NULLIF()?
* How does PostgreSQL handle NULL arguments in GREATEST() and LEAST()?
* What is the difference between COUNT(*) and COUNT(column)?
* How do SUM() and AVG() handle NULL values?
* What is the purpose of IS DISTINCT FROM?
* How does NOT IN behave when its list contains NULL?
* Why can NOT EXISTS be safer than NOT IN?
* What is the difference between DEFAULT and NOT NULL?
* Does a DEFAULT value replace an explicitly inserted NULL?
* How can NULL values be normalized during data cleaning?

# 🗁 Key Takeaways

* NULL represents a missing or unknown value.
* NULL is different from zero, FALSE, and an empty string.
* SQL uses three-valued logic: TRUE, FALSE, and UNKNOWN.
* IS NULL checks for missing values.
* IS NOT NULL checks for available values.
* COALESCE() returns the first non-NULL expression.
* NULLIF() returns NULL when two expressions are equal.
* COALESCE() and NULLIF() can be combined for data normalization.
* PostgreSQL GREATEST() and LEAST() ignore NULL arguments when non-NULL arguments exist.
* CASE provides flexible conditional NULL handling.
* COUNT(*) counts rows, while COUNT(column) counts non-NULL values.
* Aggregate functions such as SUM() and AVG() generally ignore NULL inputs.
* IS DISTINCT FROM and IS NOT DISTINCT FROM provide NULL-safe comparisons.
* NULL values in NOT IN subqueries can produce unexpected results.
* DEFAULT and NOT NULL solve different data-integrity problems.
* NULL handling should follow the application's business rules rather than blindly replacing missing values.

# 🗁 Further Reading

* [PostgreSQL Documentation — Conditional Expressions](https://www.postgresql.org/docs/current/functions-conditional.html)
* [PostgreSQL Documentation — Comparison Functions and Operators](https://www.postgresql.org/docs/current/functions-comparison.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Logical Operators](https://www.postgresql.org/docs/current/functions-logical.html)
