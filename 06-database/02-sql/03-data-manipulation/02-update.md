# SQL UPDATE Statement

The `UPDATE` statement is a Data Manipulation Language (DML) command used to modify existing records in a database table.

It allows you to change stored information without deleting and recreating the records.

Common use cases include:

* Updating user profile information.
* Changing product prices.
* Modifying inventory quantities.
* Updating order statuses.
* Correcting inaccurate records.
* Changing account permissions or settings.
* Updating timestamps and audit information.

In PostgreSQL, UPDATE can modify one or multiple rows, calculate new values using expressions, use data from other tables, and return the modified records.

# 🗁 What Is UPDATE?

`UPDATE` modifies existing records in a table.

Basic syntax:

```sql
UPDATE table_name
SET column1 = value1,
    column2 = value2
WHERE condition;
```

Example:

```sql
UPDATE users
SET name = 'Alice Smith'
WHERE id = 1;
```

This changes the name of the user whose ID is `1`.

**Before UPDATE**

| id | name | email |
| ---: | --- | --- |
| 1 | Alice | <alice@example.com> |
| 2 | Bob | <bob@example.com> |

**After UPDATE**

| id | name | email |
| ---: | --- | --- |
| 1 | Alice Smith | <alice@example.com> |
| 2 | Bob | <bob@example.com> |

Only the specified column is modified. Other columns retain their existing values.

# 🗁 Basic UPDATE Syntax

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

Example:

```sql
UPDATE products
SET price = 89.99
WHERE id = 10;
```

This changes the price of the product with ID `10`.

You can update multiple columns in one statement:

```sql
UPDATE users
SET
    name = 'John Smith',
    email = 'john@example.com',
    age = 30
WHERE id = 5;
```

All specified columns are updated for the matching record.

# 🗁 Understanding the WHERE Clause

The `WHERE` clause determines which records PostgreSQL updates.

Example:

```sql
UPDATE users
SET is_active = FALSE
WHERE id = 10;
```

Only the user with ID `10` is affected.

You can use different conditions:

**Comparison condition**

```sql
UPDATE products
SET price = 100
WHERE price < 50;
```

**Multiple conditions**

```sql
UPDATE users
SET is_active = FALSE
WHERE age < 18
  AND is_verified = FALSE;
```

**IN operator**

```sql
UPDATE users
SET account_type = 'premium'
WHERE id IN (1, 2, 3);
```

**BETWEEN operator**

```sql
UPDATE products
SET discount = 10
WHERE price BETWEEN 100 AND 500;
```

**LIKE operator**

```sql
UPDATE users
SET account_type = 'business'
WHERE email LIKE '%@company.com';
```

Always understand the condition before executing an UPDATE statement.

# 🗁 Updating Without WHERE

An UPDATE statement without a WHERE clause affects every row in the target table.

Example:

```sql
UPDATE users
SET is_active = FALSE;
```

This sets `is_active` to `FALSE` for every user.

Another example:

```sql
UPDATE products
SET price = price * 1.10;
```

This increases the price of every product by 10%.

Updating every row is sometimes intentional, but accidentally omitting WHERE can cause serious data loss or incorrect application behavior.

Before executing an UPDATE, inspect the affected records:

```sql
SELECT *
FROM users
WHERE id = 10;
```

For more complex conditions, run the exact SELECT condition first:

```sql
SELECT *
FROM users
WHERE age < 18
  AND is_verified = FALSE;
```

This helps verify which records will be affected.

# 🗁 Updating Values Using Expressions

PostgreSQL allows expressions in the SET clause.

This means you can calculate new values using existing column values.

Example:

```sql
UPDATE products
SET price = price * 1.10;
```

This increases all product prices by 10%.

Another example:

```sql
UPDATE inventory
SET stock = stock - 5
WHERE product_id = 10;
```

This reduces the stock quantity by five.

You can also perform calculations using multiple columns:

```sql
UPDATE employees
SET total_compensation = salary + bonus;
```

Expressions make it possible to perform calculations directly inside the database.

# 🗁 Updating with CASE

The `CASE` expression allows conditional logic inside an UPDATE statement.

Example:

```sql
UPDATE products
SET
    discount = CASE
        WHEN price >= 500 THEN 20
        WHEN price >= 200 THEN 10
        ELSE 5
    END;
```

This assigns different discount values depending on the product price.

Another example:

```sql
UPDATE users
SET account_status = CASE
    WHEN is_verified = TRUE THEN 'active'
    ELSE 'pending'
END;
```

CASE is useful when multiple records need different values based on their existing data.

# 🗁 Updating NULL Values

You can use UPDATE to assign NULL to a nullable column.

Example:

```sql
UPDATE users
SET phone = NULL
WHERE id = 5;
```

To replace NULL values with a default or another value:

```sql
UPDATE users
SET phone = 'Not provided'
WHERE phone IS NULL;
```

Remember that NULL is not equal to an ordinary value.

Incorrect:

```sql
UPDATE users
SET phone = 'Unknown'
WHERE phone = NULL;
```

Correct:

```sql
UPDATE users
SET phone = 'Unknown'
WHERE phone IS NULL;
```

Use `IS NULL` and `IS NOT NULL` to test NULL values.

# 🗁 UPDATE with RETURNING

PostgreSQL supports the `RETURNING` clause to retrieve records modified by an UPDATE statement.

Syntax:

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition
RETURNING column1, column2;
```

Example:

```sql
UPDATE users
SET name = 'Alice Johnson'
WHERE id = 1
RETURNING id, name, email;
```

PostgreSQL returns the updated record.

You can return every column:

```sql
UPDATE products
SET price = 99.99
WHERE id = 10
RETURNING *;
```

You can also return expressions:

```sql
UPDATE products
SET price = price * 1.10
WHERE category_id = 5
RETURNING
    id,
    name,
    price AS updated_price;
```

RETURNING is especially useful in backend applications because the application can receive the updated data without executing a separate SELECT statement.

If no rows match the WHERE condition, the UPDATE succeeds without modifying any rows and RETURNING produces an empty result.

# 🗁 UPDATE Multiple Rows

A single UPDATE statement can modify multiple matching records.

Example:

```sql
UPDATE users
SET is_active = FALSE
WHERE last_login < CURRENT_DATE - INTERVAL '1 year';
```

This deactivates users who have not logged in during the previous year.

Another example:

```sql
UPDATE products
SET price = price * 0.90
WHERE category_id = 3;
```

This reduces prices by 10% for all products in category `3`.

The number of affected rows depends on the WHERE condition.

# 🗁 UPDATE with FROM

PostgreSQL supports an additional `FROM` clause in UPDATE statements.

This allows you to update a table using data from another table.

Syntax:

```sql
UPDATE target_table
SET target_column = source_table.source_column
FROM source_table
WHERE target_table.id = source_table.id;
```

Example:

Suppose you have two tables:

```sql
CREATE TABLE employees (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    department_id BIGINT
);

CREATE TABLE departments (
    id BIGINT PRIMARY KEY,
    department_name VARCHAR(100)
);
```

Add a department name to an employee table:

```sql
ALTER TABLE employees
ADD COLUMN department_name VARCHAR(100);
```

Update the employee records:

```sql
UPDATE employees AS e
SET department_name = d.department_name
FROM departments AS d
WHERE e.department_id = d.id;
```

PostgreSQL retrieves the corresponding department name and updates each matching employee record.

**Important:** Ensure that the FROM clause produces at most one matching source row for each target row. If multiple source rows match one target row, PostgreSQL uses one matching row, but which one is not predictable.

# 🗁 UPDATE with Subqueries

A subquery can provide values for an UPDATE statement.

Example:

```sql
UPDATE products
SET price = (
    SELECT AVG(price)
    FROM products
)
WHERE category_id = 5;
```

This assigns the overall average product price to products in category `5`.

A more practical example uses a related table:

```sql
UPDATE employees
SET salary = (
    SELECT average_salary
    FROM department_statistics
    WHERE department_statistics.department_id =
          employees.department_id
)
WHERE EXISTS (
    SELECT 1
    FROM department_statistics
    WHERE department_statistics.department_id =
          employees.department_id
);
```

The subquery retrieves a department's average salary.

The EXISTS condition prevents unmatched employees from being updated to NULL.

**Important:** A scalar subquery used as an assigned value must return at most one row. If it returns multiple rows, PostgreSQL raises an error.

# 🗁 UPDATE with EXISTS

The `EXISTS` operator allows UPDATE to depend on the existence of matching records in another table.

Example:

```sql
UPDATE users AS u
SET account_status = 'premium'
WHERE EXISTS (
    SELECT 1
    FROM subscriptions AS s
    WHERE s.user_id = u.id
      AND s.status = 'active'
);
```

This updates users who have an active subscription.

EXISTS is particularly useful for conditional updates based on related records.

# 🗁 UPDATE with Multiple Tables

PostgreSQL does not support the MySQL-style syntax for directly updating multiple target tables in one UPDATE statement.

For example, this is not valid PostgreSQL syntax:

```sql
UPDATE users, orders
SET users.name = 'Alice',
    orders.status = 'completed';
```

Instead, update each table separately:

```sql
UPDATE users
SET name = 'Alice'
WHERE id = 1;

UPDATE orders
SET status = 'completed'
WHERE user_id = 1;
```

If both operations must succeed or fail together, execute them inside a transaction:

```sql
BEGIN;

UPDATE users
SET name = 'Alice'
WHERE id = 1;

UPDATE orders
SET status = 'completed'
WHERE user_id = 1;

COMMIT;
```

This ensures both changes are committed together.

# 🗁 UPDATE with Schema-Qualified Tables

PostgreSQL supports multiple schemas inside a database.

Specify the schema when updating a table:

```sql
UPDATE schema_name.table_name
SET column_name = new_value
WHERE condition;
```

Example:

```sql
UPDATE inventory.products
SET price = 149.99
WHERE id = 20;
```

This modifies the product inside the `inventory` schema.

Schema qualification helps avoid ambiguity when multiple schemas contain tables with identical names.

# 🗁 UPDATE and Constraints

PostgreSQL validates table constraints when records are updated.

Common constraints include:

* PRIMARY KEY
* FOREIGN KEY
* UNIQUE
* NOT NULL
* CHECK

Consider:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    age INTEGER CHECK (age >= 18)
);
```

A valid update:

```sql
UPDATE users
SET age = 30
WHERE id = 1;
```

An invalid update because age violates the CHECK constraint:

```sql
UPDATE users
SET age = 15
WHERE id = 1;
```

An invalid update because the email already belongs to another record:

```sql
UPDATE users
SET email = 'existing@example.com'
WHERE id = 2;
```

PostgreSQL rejects updates that violate the applicable constraints.

# 🗁 UPDATE and Transactions

UPDATE operations can run inside database transactions.

Example:

```sql
BEGIN;

UPDATE products
SET price = price * 1.10
WHERE category_id = 5;

UPDATE inventory
SET stock = stock - 10
WHERE product_id = 20;

COMMIT;
```

Both operations are committed together.

If something goes wrong:

```sql
BEGIN;

UPDATE products
SET price = 0
WHERE id = 10;

ROLLBACK;
```

The original price is restored.

Transactions are particularly important when multiple changes must remain consistent.

# 🗁 UPDATE and Concurrent Transactions

PostgreSQL uses Multi-Version Concurrency Control (MVCC) to manage concurrent transactions.

When multiple transactions attempt to update the same row:

* PostgreSQL coordinates access through row-level locks.
* One transaction may wait for another to finish.
* After the first transaction commits, the waiting transaction follows the applicable isolation-level rules.
* At stronger isolation levels, a transaction may need to be retried after a serialization failure.

Example:

```sql
UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

If another transaction is simultaneously modifying the same account, PostgreSQL coordinates the updates to protect data consistency.

For financial operations and inventory management, transactions and appropriate concurrency-control strategies are essential.

# 🗁 UPDATE Performance Considerations

UPDATE performance depends on the number of affected rows, indexes, constraints, triggers, and transaction workload.

Important considerations:

**Use selective conditions**

```sql
UPDATE products
SET price = 100
WHERE id = 10;
```

Avoid updating every row when only a small subset needs modification.

**Understand indexes**

Indexes can help PostgreSQL locate matching rows efficiently.

However, updating indexed columns may require index maintenance.

**Avoid unnecessary updates**

Updating a row can generate a new row version, even when the assigned value is unchanged.

For example:

```sql
UPDATE users
SET is_active = TRUE;
```

This can create unnecessary database work if many users are already active.

A more selective approach:

```sql
UPDATE users
SET is_active = TRUE
WHERE is_active = FALSE;
```

**Consider large updates**

For very large datasets, dividing updates into manageable batches can reduce transaction duration, lock duration, and operational pressure.

**Keep transactions reasonably short**

Long-running transactions can increase lock contention and delay cleanup of obsolete row versions.

# 🗁 Practical E-Commerce Example

Consider an e-commerce database with these tables:

```text
users
├── id
├── name
├── email
└── is_active

products
├── id
├── name
├── price
└── stock

orders
├── id
├── user_id
├── total
└── status
```

Update a user's profile:

```sql
UPDATE users
SET
    name = 'Alice Johnson',
    email = 'alice.johnson@example.com'
WHERE id = 1
RETURNING *;
```

Increase the price of all products by 5%:

```sql
UPDATE products
SET price = price * 1.05;
```

Reduce the stock of a specific product:

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 10
  AND stock > 0
RETURNING id, name, stock;
```

Update an order status:

```sql
UPDATE orders
SET status = 'completed'
WHERE id = 100
  AND status = 'processing'
RETURNING *;
```

Deactivate inactive users:

```sql
UPDATE users
SET is_active = FALSE
WHERE id IN (
    SELECT user_id
    FROM user_activity
    WHERE last_activity < CURRENT_DATE - INTERVAL '1 year'
);
```

These examples demonstrate how UPDATE supports everyday application data management.

# 🗁 Common Mistakes

**Forgetting WHERE**

```sql
UPDATE users
SET is_active = FALSE;
```

This updates every user.

Add an appropriate condition when only specific records should change.

**Using NULL with equality**

Incorrect:

```sql
UPDATE users
SET phone = 'Unknown'
WHERE phone = NULL;
```

Correct:

```sql
UPDATE users
SET phone = 'Unknown'
WHERE phone IS NULL;
```

**Updating the wrong records**

Always inspect the target records with SELECT before running complex updates.

**Using an incorrect expression**

```sql
UPDATE products
SET price = price + 10;
```

This increases the price by 10 currency units, not 10%.

For a 10% increase:

```sql
UPDATE products
SET price = price * 1.10;
```

**Using a subquery that returns multiple rows**

A scalar subquery must return no more than one row.

**Using UPDATE FROM with duplicate matches**

Ensure that each target row has at most one matching source row to avoid unpredictable results.

**Ignoring constraints**

Updates can violate UNIQUE, FOREIGN KEY, CHECK, and NOT NULL constraints.

**Ignoring concurrent changes**

Applications that update shared records should use appropriate transactions and concurrency-control techniques.

**Assuming UPDATE automatically changes timestamps**

PostgreSQL does not automatically update an `updated_at` column unless you explicitly assign it or implement a suitable trigger.

Example:

```sql
UPDATE users
SET
    name = 'Alice Smith',
    updated_at = CURRENT_TIMESTAMP
WHERE id = 1;
```

# 🗁 Practical Exercises

Use the PostgreSQL e-commerce database from the previous documents.

**Exercise: Basic UPDATE**

* Create a `students` table.
* Insert at least five students.
* Update one student's name.
* Update one student's email.
* Verify the changes using SELECT.

**Exercise: Multiple Columns**

* Create a `products` table.
* Insert at least five products.
* Update the name, price, and stock of one product.
* Retrieve the updated record using RETURNING.

**Exercise: Conditional UPDATE**

* Increase prices for products below a specified price.
* Deactivate users who have not logged in recently.
* Update orders with a particular status.
* Verify the affected records.

**Exercise: UPDATE with Expressions**

* Increase every product price by 10%.
* Reduce stock for a particular product.
* Calculate employee bonuses based on salary.
* Compare the values before and after each update.

**Exercise: CASE**

* Create a products table with a discount column.
* Assign discounts based on product prices.
* Use different discount percentages for different price ranges.
* Verify the results.

**Exercise: UPDATE FROM**

* Create `employees` and `departments` tables.
* Add a department name column to employees.
* Update employee department names using UPDATE FROM.
* Verify the updated records.

**Exercise: UPDATE with Subqueries**

* Create a `department_statistics` table.
* Store average salaries for departments.
* Update employee salaries or another suitable column using a scalar subquery.
* Ensure the subquery returns at most one row.

**Exercise: RETURNING**

* Update multiple products.
* Return their IDs, names, and updated prices.
* Use the returned records in an application-style workflow.

**Exercise: Transactions**

* Update a product price.
* Update its inventory.
* Commit both changes together.
* Repeat the operation and roll it back.
* Verify the final database state.

**Exercise: Safe UPDATE Workflow**

* Write a SELECT query to identify the target rows.
* Verify the matching records.
* Execute the corresponding UPDATE.
* Use RETURNING to inspect modified records.
* Perform the operation inside a transaction when appropriate.

# 🗁 Knowledge Check

* What is the purpose of the UPDATE statement?
* What is the difference between UPDATE and INSERT?
* What does the SET clause do?
* Why is WHERE important in UPDATE?
* What happens when UPDATE is executed without WHERE?
* Can UPDATE modify multiple columns?
* Can UPDATE modify multiple rows?
* How can you calculate new values using existing columns?
* What is the purpose of CASE in UPDATE?
* How do you update NULL values?
* What is the purpose of RETURNING?
* How does UPDATE FROM work in PostgreSQL?
* What is the difference between UPDATE FROM and a subquery?
* How can EXISTS be used in UPDATE?
* Can PostgreSQL update multiple target tables in one UPDATE statement?
* How do constraints affect UPDATE operations?
* How can UPDATE operations be rolled back?
* How does PostgreSQL handle concurrent updates?
* Why should large updates sometimes be divided into batches?
* Why is updating indexed columns potentially expensive?

# 🗁 Key Takeaways

* `UPDATE` modifies existing records.
* The SET clause specifies which columns and values should change.
* WHERE determines which records are affected.
* Omitting WHERE updates every row.
* Multiple columns can be updated in one statement.
* Expressions can calculate new values using existing data.
* CASE supports conditional updates.
* IS NULL and IS NOT NULL should be used for NULL comparisons.
* RETURNING retrieves modified records.
* UPDATE FROM allows data from other tables to be used.
* Subqueries and EXISTS support more advanced update conditions.
* PostgreSQL does not support updating multiple target tables in one UPDATE statement.
* Constraints are checked during updates.
* Transactions allow updates to be committed or rolled back.
* PostgreSQL uses locks and MVCC to coordinate concurrent updates.
* Large updates require attention to performance and transaction duration.
* Always verify target rows before executing important UPDATE operations.

# 🗁 Further Reading

* [PostgreSQL Documentation — UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
* [PostgreSQL Documentation — RETURNING](https://www.postgresql.org/docs/current/dml-returning.html)
* [PostgreSQL Documentation — UPDATE and Concurrency](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL Documentation — Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — MVCC](https://www.postgresql.org/docs/current/mvcc.html)
