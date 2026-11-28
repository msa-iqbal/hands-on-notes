# Foreign Keys in Database Design

A **foreign key** is a column or combination of columns in one table that references a candidate key in another table, usually its primary key.

Foreign keys establish relationships between tables and enforce **referential integrity**, ensuring that references between related records remain valid.

For example, consider an e-commerce application with customers and orders.

A customer can place multiple orders, but every order must belong to an existing customer.

```text
Customer
-------------------------
customer_id (PK)
name
email

Order
-------------------------
order_id (PK)
customer_id (FK)
order_date
total_amount
```

The `customer_id` column in the `Order` table references `customer_id` in the `Customer` table.

This prevents an order from referencing a customer that does not exist.

# 🗁 What Is a Foreign Key?

A foreign key is a referential constraint that connects records across tables.

Consider these tables:

**Customer**

| customer_id | name |
| ---: | --- |
| 101 | Alice |
| 102 | Bob |
| 103 | Charlie |

**Order**

| order_id | customer_id | total_amount |
| ---: | ---: | ---: |
| 1001 | 101 | 250.00 |
| 1002 | 101 | 150.00 |
| 1003 | 102 | 400.00 |

The `customer_id` column in `Order` is a foreign key.

It establishes these relationships:

* Order `1001` belongs to Alice.
* Order `1002` belongs to Alice.
* Order `1003` belongs to Bob.

Multiple orders can reference the same customer because this is a one-to-many relationship.

# 🗁 Parent and Child Tables

Foreign key relationships commonly involve two roles.

### 🖆 Parent Table

The parent table contains the referenced key.

Example:

```sql
CREATE TABLE customer (
    customer_id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);
```

Here, `customer` is the parent table.

### 🖆 Child Table

The child table contains the foreign key referencing the parent.

Example:

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    order_date DATE NOT NULL,

    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customer(customer_id)
);
```

Here, `orders` is the child table.

The relationship is:

```text
Customer (Parent)
        |
        | customer_id
        |
        v
Order (Child)
        |
        customer_id (FK)
```

A child record cannot reference a nonexistent parent record when the foreign key constraint is enforced.

# 🗁 Characteristics of Foreign Keys

### 🖆 Referential Integrity

A foreign key ensures that a non-null reference points to an existing referenced key.

For example:

```sql
INSERT INTO orders (
    order_id,
    customer_id,
    order_date
)
VALUES (
    1004,
    999,
    CURRENT_DATE
);
```

If customer `999` does not exist, PostgreSQL rejects the insertion.

This prevents orphaned records.

### 🖆 Foreign Keys Can Contain NULL

A foreign key does not necessarily need to have a value.

For example:

```sql
CREATE TABLE employee (
    employee_id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    department_id BIGINT,

    FOREIGN KEY (department_id)
        REFERENCES department(department_id)
);
```

Here, `department_id` can be `NULL`.

This allows an employee to exist without being assigned to a department.

If every employee must belong to a department, use `NOT NULL`.

```sql
department_id BIGINT NOT NULL
    REFERENCES department(department_id)
```

### 🖆 Foreign Keys Can Reference Unique Keys

A foreign key can reference a primary key or another eligible unique key.

Example:

```sql
CREATE TABLE customer (
    customer_id BIGINT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

Another table can reference the unique email:

```sql
CREATE TABLE customer_settings (
    settings_id BIGINT PRIMARY KEY,
    customer_email VARCHAR(255) NOT NULL
        REFERENCES customer(email)
);
```

However, referencing a stable primary key is generally preferable because business attributes such as email addresses may change.

### 🖆 Multiple Foreign Keys

A table can contain multiple foreign keys.

Example:

An order item references both an order and a product.

```sql
CREATE TABLE order_item (
    order_item_id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL
        REFERENCES orders(order_id),
    product_id BIGINT NOT NULL
        REFERENCES product(product_id),
    quantity INTEGER NOT NULL
);
```

Each foreign key maintains a separate relationship.

# 🗁 Creating Foreign Keys in PostgreSQL

### 🖆 Foreign Key During Table Creation

```sql
CREATE TABLE department (
    department_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE employee (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    department_id BIGINT NOT NULL,
    name VARCHAR(150) NOT NULL,

    CONSTRAINT fk_employee_department
        FOREIGN KEY (department_id)
        REFERENCES department(department_id)
);
```

This establishes a one-to-many relationship:

```text
Department (1) ───────── (N) Employee
```

### 🖆 Inline Foreign Key Syntax

For a single-column foreign key, PostgreSQL also supports inline syntax:

```sql
CREATE TABLE employee (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    department_id BIGINT NOT NULL
        REFERENCES department(department_id),
    name VARCHAR(150) NOT NULL
);
```

Both approaches create a foreign key constraint.

Named constraints are useful when you need to inspect, modify, or remove constraints later.

### 🖆 Adding a Foreign Key to an Existing Table

```sql
ALTER TABLE employee
ADD CONSTRAINT fk_employee_department
FOREIGN KEY (department_id)
REFERENCES department(department_id);
```

Before adding the constraint, check for invalid references:

```sql
SELECT employee.*
FROM employee
LEFT JOIN department
    ON employee.department_id = department.department_id
WHERE employee.department_id IS NOT NULL
  AND department.department_id IS NULL;
```

If this query returns records, those references must be corrected before the constraint can be validated.

### 🖆 Removing a Foreign Key

```sql
ALTER TABLE employee
DROP CONSTRAINT fk_employee_department;
```

Removing a foreign key removes the referential integrity rule, not the underlying column.

# 🗁 Foreign Key Actions

What should happen when a referenced parent record is updated or deleted?

Relational databases provide referential actions to control this behavior.

PostgreSQL supports the following actions:

* `NO ACTION`
* `RESTRICT`
* `CASCADE`
* `SET NULL`
* `SET DEFAULT`

### 🖆 NO ACTION

`NO ACTION` prevents an operation that would leave an invalid foreign key reference.

It is the default behavior in PostgreSQL.

Example:

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT REFERENCES customer(customer_id)
        ON DELETE NO ACTION
);
```

If an order references a customer, deleting that customer normally fails.

PostgreSQL's `NO ACTION` constraint can be deferred when the constraint is declared deferrable.

### 🖆 RESTRICT

`RESTRICT` prevents deletion or update of a referenced parent key when dependent child records exist.

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id)
        ON DELETE RESTRICT
);
```

Unlike deferrable `NO ACTION`, `RESTRICT` cannot be deferred.

For ordinary immediate constraints, both actions often produce the same practical result.

### 🖆 CASCADE

`CASCADE` automatically propagates a parent deletion or key update to referencing child records.

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id)
        ON DELETE CASCADE
);
```

If a customer is deleted, their associated orders are deleted automatically.

For updates:

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id)
        ON UPDATE CASCADE
);
```

Changing a referenced customer key updates corresponding foreign key values.

Use cascading behavior only when the dependent records should genuinely follow the lifecycle of their parent.

### 🖆 SET NULL

`SET NULL` changes the child foreign key to `NULL` when its referenced parent is deleted or its referenced key is updated.

```sql
CREATE TABLE employee (
    employee_id BIGINT PRIMARY KEY,
    department_id BIGINT
        REFERENCES department(department_id)
        ON DELETE SET NULL
);
```

This is useful when an employee should remain in the database even after a department is removed.

The foreign key column must permit null values for this behavior to succeed.

### 🖆 SET DEFAULT

`SET DEFAULT` changes the child foreign key to its default value.

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT DEFAULT 1
        REFERENCES customer(customer_id)
        ON DELETE SET DEFAULT
);
```

The default value must still satisfy the foreign key constraint after the operation.

For example, customer `1` must exist if the default value is `1`.

# 🗁 Foreign Key Actions Comparison

| Action | Parent deletion effect |
| --- | --- |
| NO ACTION | Rejects deletion if references remain when checked |
| RESTRICT | Immediately rejects deletion if references remain |
| CASCADE | Deletes referencing child records |
| SET NULL | Sets referencing child columns to NULL |
| SET DEFAULT | Sets referencing child columns to their defaults |

Choose actions according to business ownership and data-retention requirements.

For example:

* Deleting an order may reasonably delete its order items.
* Deleting a customer may not justify deleting financial transaction records.
* Deleting a department may justify setting employees' department references to `NULL`.

# 🗁 Composite Foreign Keys

A composite foreign key references a candidate key consisting of multiple columns.

Consider a course enrollment system.

```sql
CREATE TABLE student (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE course (
    course_id BIGINT PRIMARY KEY,
    title VARCHAR(150) NOT NULL
);

CREATE TABLE enrollment (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrollment_date DATE NOT NULL DEFAULT CURRENT_DATE,

    PRIMARY KEY (student_id, course_id),

    FOREIGN KEY (student_id)
        REFERENCES student(student_id),

    FOREIGN KEY (course_id)
        REFERENCES course(course_id)
);
```

This example contains two individual foreign keys and one composite primary key.

A composite foreign key can also reference a composite candidate key.

Example:

```sql
CREATE TABLE product (
    product_id BIGINT NOT NULL,
    version INTEGER NOT NULL,
    name VARCHAR(150) NOT NULL,

    PRIMARY KEY (product_id, version)
);

CREATE TABLE order_item (
    order_item_id BIGINT PRIMARY KEY,
    product_id BIGINT NOT NULL,
    product_version INTEGER NOT NULL,

    FOREIGN KEY (product_id, product_version)
        REFERENCES product(product_id, version)
);
```

The combination of `product_id` and `product_version` must identify an existing product version.

# 🗁 Self-Referencing Foreign Keys

A foreign key can reference another record in the same table.

This is called a self-referencing foreign key.

Example: An employee hierarchy.

```sql
CREATE TABLE employee (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    manager_id BIGINT,

    CONSTRAINT fk_employee_manager
        FOREIGN KEY (manager_id)
        REFERENCES employee(employee_id)
);
```

Example data:

| employee_id | name | manager_id |
| ---: | --- | ---: |
| 1 | Alice | NULL |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 2 |

Retrieve employees with their managers:

```sql
SELECT
    employee.name AS employee_name,
    manager.name AS manager_name
FROM employee
LEFT JOIN employee AS manager
    ON employee.manager_id = manager.employee_id;
```

A self-referencing foreign key guarantees that a non-null manager ID references an existing employee.

It does not automatically prevent circular management relationships. Additional business rules may be necessary to prevent cycles.

# 🗁 Foreign Keys and Indexes

In PostgreSQL, creating a foreign key does not automatically create an index on the referencing columns.

However, the referenced primary key or unique key already has a supporting unique index.

Consider:

```sql
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id)
);
```

An index on `orders.customer_id` may improve:

* Customer-to-order joins.
* Queries filtering by customer.
* Parent deletion and update checks.
* Referential integrity checks involving child records.

Create an index when appropriate:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

For a composite foreign key, an index beginning with the referencing columns in the relevant order may be useful.

Index design should follow actual query patterns and workload requirements.

# 🗁 Foreign Keys and Transactions

Foreign key checks are integrated with database transaction processing.

Consider:

```sql
BEGIN;

INSERT INTO customer (customer_id, name)
VALUES (200, 'David');

INSERT INTO orders (order_id, customer_id, order_date)
VALUES (2001, 200, CURRENT_DATE);

COMMIT;
```

Both records can be created within the same transaction.

If a statement fails, the transaction can be rolled back:

```sql
ROLLBACK;
```

PostgreSQL also supports deferrable foreign key constraints.

Example:

```sql
CREATE TABLE child (
    child_id BIGINT PRIMARY KEY,
    parent_id BIGINT NOT NULL,

    CONSTRAINT fk_child_parent
        FOREIGN KEY (parent_id)
        REFERENCES parent(parent_id)
        DEFERRABLE INITIALLY DEFERRED
);
```

A deferred constraint is checked at transaction commit rather than immediately after every statement.

This can be useful when related records must temporarily be arranged in an order that would otherwise violate an immediate constraint.

The constraint can also be checked explicitly:

```sql
SET CONSTRAINTS fk_child_parent IMMEDIATE;
```

Only constraints declared deferrable can be deferred.

# 🗁 Foreign Keys and Referential Integrity

Referential integrity prevents invalid relationships between records.

Consider the following conditions:

| Operation | Result |
| --- | --- |
| Insert order with existing customer | Allowed |
| Insert order with nonexistent customer | Rejected |
| Insert order with NULL customer ID when nullable | Allowed |
| Delete unreferenced customer | Allowed |
| Delete referenced customer with NO ACTION | Rejected |
| Delete referenced customer with CASCADE | Child orders deleted |

These rules help maintain consistency even when multiple applications or database clients modify the same data.

# 🗁 Common Foreign Key Mistakes

**Using incompatible data types**

The referencing and referenced columns should use compatible data types.

For example, avoid designing one identifier as `BIGINT` and its reference as an unrelated textual representation.

**Forgetting NOT NULL**

A foreign key permits `NULL` unless the column is also declared `NOT NULL`.

A foreign key alone does not guarantee mandatory participation.

**Assuming foreign keys create indexes on child columns**

PostgreSQL automatically indexes the referenced primary or unique key, but not the referencing column.

**Using CASCADE without understanding its impact**

A single parent deletion can remove many dependent records, potentially across multiple levels of relationships.

**Deleting important historical records**

Financial, audit, and transaction records may need to be preserved even when their associated customer or account is no longer active.

**Ignoring orphaned records in existing data**

Adding a foreign key to an existing table can fail if invalid references already exist.

**Assuming foreign keys prevent cycles**

A self-referencing foreign key ensures that the referenced record exists, but does not automatically prevent circular relationships.

**Using foreign keys as authorization**

Referential integrity does not determine whether a user is authorized to access or modify a record.

# 🗁 Best Practices

* Define foreign keys for relationships that require referential integrity.
* Use compatible data types for referenced and referencing columns.
* Give important constraints meaningful names.
* Use `NOT NULL` when participation is mandatory.
* Choose deletion and update actions according to business requirements.
* Index foreign-key columns when query patterns and workload justify it.
* Avoid unnecessary cascading deletes.
* Preserve historical records where required.
* Validate existing data before adding constraints.
* Use transactions when creating or modifying related records.
* Document complex relationship rules.

# 🗁 Practical Exercises

### 🖆 Exercise: E-Commerce Database

Create the following tables:

* Customer
* Order
* Product
* OrderItem
* Payment

Requirements:

* Every order must belong to an existing customer.
* Every order item must reference an existing order.
* Every order item must reference an existing product.
* Every payment must reference an existing order.
* Deleting an order should delete its order items.
* Deleting a customer should not automatically delete financial records.

Implement the foreign keys and appropriate referential actions.

### 🖆 Exercise: Employee Hierarchy

Create an employee table with:

* Employee ID
* Name
* Manager ID

Requirements:

* Every manager must be an existing employee.
* Some employees may have no manager.
* Deleting an employee who manages others should not silently delete those employees.

Implement the self-referencing foreign key and explain your deletion strategy.

### 🖆 Exercise: Composite Foreign Key

Create a product-version table where:

* A product can have multiple versions.
* Each version is identified by a product ID and version number.
* Order items must reference a valid product version.

Implement the composite primary key and composite foreign key.

# 🗁 Knowledge Check

* What is a foreign key?
* What is referential integrity?
* What is the difference between parent and child tables?
* Can a foreign key contain NULL?
* Can a foreign key reference a unique constraint instead of a primary key?
* What is the difference between `CASCADE` and `SET NULL`?
* What is the difference between `NO ACTION` and `RESTRICT` in PostgreSQL?
* What is a composite foreign key?
* Does PostgreSQL automatically create an index on foreign-key columns?
* What is a self-referencing foreign key?
* What is a deferrable foreign key constraint?
* Why should cascading deletion be designed carefully?

# 🗁 Key Takeaways

* A foreign key connects related tables through referenced key values.
* Foreign keys enforce referential integrity.
* Parent tables contain referenced keys, while child tables contain foreign keys.
* Foreign keys can reference primary keys or eligible unique keys.
* Foreign keys can be nullable unless declared `NOT NULL`.
* Referential actions control what happens when referenced values are updated or deleted.
* Composite foreign keys can reference composite candidate keys.
* Self-referencing foreign keys represent hierarchical relationships.
* PostgreSQL does not automatically create indexes on referencing columns.
* Proper foreign key design protects database consistency and supports reliable relationships.

# 🗁 Further Reading

* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
* [PostgreSQL Documentation — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
