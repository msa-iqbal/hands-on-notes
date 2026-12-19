# One-to-Many Relationships

A **one-to-many (1:N) relationship** is a database relationship in which one record in a table can be associated with multiple records in another table, while each record on the many side belongs to at most one record on the one side.

For example:

* One customer can place multiple orders.
* One department can have multiple employees.
* One category can contain multiple products.
* One blog author can publish multiple articles.
* One company can have multiple branches.

One-to-many relationships are among the most common relationships in relational database design.

They are typically implemented using:

* Primary keys.
* Foreign keys.
* `NOT NULL` constraints when participation is mandatory.
* Appropriate indexes on referencing columns.

# 🗁 Understanding One-to-Many Relationships

Consider an e-commerce application.

A customer can place multiple orders, but each order belongs to one customer.

**Customer**

| customer_id | customer_name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

**Orders**

| order_id | customer_id | order_date | total_amount |
| ---: | ---: | --- | ---: |
| 1001 | 1 | 2026-01-10 | 940 |
| 1002 | 1 | 2026-01-12 | 120 |
| 1003 | 2 | 2026-01-15 | 250 |

Here:

* Alice has two orders.
* Bob has one order.
* Charlie has no orders.

The relationship is:

```text
Customer                  Orders
------------------        ------------------
customer_id (PK)  1 ---- N order_id (PK)
customer_name              customer_id (FK)
                            order_date
                            total_amount
```

The primary key of Customer is referenced by the foreign key in Orders.

This allows multiple order records to reference the same customer.

# 🗁 Understanding Cardinality and Optionality

A one-to-many relationship describes the maximum number of related records. Optionality describes whether participation is required.

Consider:

```text
Customer  1 -------- 0..N  Orders
```

This means:

* A customer can have zero or many orders.
* Every order must belong to exactly one customer.

Other combinations are possible.

### 🖆 One-to-Many with Mandatory Child Participation

Every order must belong to a customer.

```text
Customer  1 -------- 0..N  Orders
```

The foreign key in Orders must be `NOT NULL`.

### 🖆 One-to-Many with Optional Child Participation

A record on the many side may exist without a parent.

For example, an employee may not yet be assigned to a department.

```text
Department  0..1 -------- 0..N  Employee
```

The employee's `department_id` can be `NULL`.

### 🖆 Mandatory Parent Participation

A business rule may require every customer to have at least one order.

This is different from requiring every order to belong to a customer.

A normal foreign key cannot guarantee that every customer has an order. Additional database logic or application-level workflow is needed to enforce that requirement.

# 🗁 Implementing One-to-Many Relationships in PostgreSQL

The standard approach is to place the foreign key on the many side.

### 🖆 Create the Customer Table

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    customer_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

### 🖆 Create the Orders Table

```sql
CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id),

    order_date TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    total_amount NUMERIC(12, 2) NOT NULL
        CHECK (total_amount >= 0)
);
```

The important constraint is:

```sql
customer_id BIGINT NOT NULL
    REFERENCES customer(customer_id)
```

It guarantees:

* Every order must reference a customer.
* The referenced customer must exist.
* Multiple orders can reference the same customer.

A foreign key does not automatically create an index on the referencing column in PostgreSQL.

For frequently queried relationships, create an index:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

### 🖆 Insert Sample Data

Insert customers:

```sql
INSERT INTO customer (customer_name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com');
```

Insert orders:

```sql
INSERT INTO orders (
    customer_id,
    total_amount
)
VALUES
    (1, 940),
    (1, 120),
    (2, 250);
```

Customer `1` now has two orders.

Customer `2` has one order.

Customer `3` has no orders.

# 🗁 Querying One-to-Many Relationships

### 🖆 Retrieve All Customers and Their Orders

Use an `INNER JOIN`:

```sql
SELECT
    customer.customer_id,
    customer.customer_name,
    orders.order_id,
    orders.order_date,
    orders.total_amount
FROM customer
INNER JOIN orders
    ON customer.customer_id = orders.customer_id
ORDER BY
    customer.customer_id,
    orders.order_id;
```

This returns only customers who have matching orders.

### 🖆 Retrieve All Customers, Including Those Without Orders

Use a `LEFT JOIN`:

```sql
SELECT
    customer.customer_id,
    customer.customer_name,
    orders.order_id,
    orders.total_amount
FROM customer
LEFT JOIN orders
    ON customer.customer_id = orders.customer_id
ORDER BY customer.customer_id;
```

This returns every customer.

Customers without orders have `NULL` values in the order columns.

### 🖆 Count Orders for Each Customer

```sql
SELECT
    customer.customer_id,
    customer.customer_name,
    COUNT(orders.order_id) AS total_orders
FROM customer
LEFT JOIN orders
    ON customer.customer_id = orders.customer_id
GROUP BY
    customer.customer_id,
    customer.customer_name
ORDER BY customer.customer_id;
```

Use `COUNT(orders.order_id)` rather than `COUNT(*)` when counting matching orders with a `LEFT JOIN`.

`COUNT(*)` counts the preserved customer row even when no order exists.

### 🖆 Calculate Total Spending Per Customer

```sql
SELECT
    customer.customer_id,
    customer.customer_name,
    COUNT(orders.order_id) AS total_orders,
    COALESCE(SUM(orders.total_amount), 0) AS total_spent
FROM customer
LEFT JOIN orders
    ON customer.customer_id = orders.customer_id
GROUP BY
    customer.customer_id,
    customer.customer_name
ORDER BY total_spent DESC;
```

`COALESCE` converts a `NULL` aggregate result into zero.

### 🖆 Retrieve Customers with Multiple Orders

```sql
SELECT
    customer.customer_id,
    customer.customer_name,
    COUNT(orders.order_id) AS total_orders
FROM customer
INNER JOIN orders
    ON customer.customer_id = orders.customer_id
GROUP BY
    customer.customer_id,
    customer.customer_name
HAVING COUNT(orders.order_id) > 1;
```

`HAVING` filters groups after aggregation.

# 🗁 Another Example: Department and Employees

A department can contain multiple employees, but each employee belongs to at most one department.

**Department**

| department_id | department_name |
| ---: | --- |
| 10 | Engineering |
| 20 | Marketing |
| 30 | Finance |

**Employee**

| employee_id | employee_name | department_id |
| ---: | --- | ---: |
| 101 | Alice | 10 |
| 102 | Bob | 10 |
| 103 | Charlie | 20 |
| 104 | David | 30 |

The relationship is:

```text
Department 1 -------- N Employee
```

### 🖆 PostgreSQL Implementation

Create the Department table:

```sql
CREATE TABLE department (
    department_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    department_name VARCHAR(150) NOT NULL UNIQUE
);
```

Create the Employee table:

```sql
CREATE TABLE employee (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    employee_name VARCHAR(150) NOT NULL,

    department_id BIGINT
        REFERENCES department(department_id)
);
```

The foreign key is nullable, so an employee may exist without being assigned to a department.

To require every employee to belong to a department, use:

```sql
department_id BIGINT NOT NULL
    REFERENCES department(department_id)
```

### 🖆 Retrieve Employees with Department Names

```sql
SELECT
    employee.employee_id,
    employee.employee_name,
    department.department_name
FROM employee
LEFT JOIN department
    ON employee.department_id = department.department_id;
```

The `LEFT JOIN` includes employees who have not been assigned to a department.

# 🗁 One-to-Many Relationships with Three Tables

Real applications often contain multiple levels of relationships.

Consider:

```text
Customer
   |
   | 1:N
   v
Orders
   |
   | 1:N
   v
OrderItem
```

The relationships are:

* One customer can have multiple orders.
* One order can contain multiple order items.
* Each order item belongs to one order.

### 🖆 Create the Tables

Customer:

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    customer_name VARCHAR(150) NOT NULL
);
```

Orders:

```sql
CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id),

    order_date TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

OrderItem:

```sql
CREATE TABLE order_item (
    order_item_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    order_id BIGINT NOT NULL
        REFERENCES orders(order_id)
        ON DELETE CASCADE,

    product_name VARCHAR(150) NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL
        CHECK (unit_price >= 0)
);
```

### 🖆 Retrieve Complete Order Information

```sql
SELECT
    customer.customer_name,
    orders.order_id,
    orders.order_date,
    order_item.product_name,
    order_item.quantity,
    order_item.unit_price
FROM customer
INNER JOIN orders
    ON customer.customer_id = orders.customer_id
INNER JOIN order_item
    ON orders.order_id = order_item.order_id
ORDER BY
    orders.order_id,
    order_item.order_item_id;
```

This query traverses multiple one-to-many relationships.

An order with multiple items produces multiple result rows, one for each item.

# 🗁 Referential Actions

When a parent record is deleted or updated, the database needs a defined policy for its child records.

Consider:

```sql
CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id)
        ON DELETE RESTRICT
);
```

PostgreSQL supports these referential actions:

| Action | Behavior |
| --- | --- |
| `NO ACTION` | Rejects an operation that violates the foreign key when checked |
| `RESTRICT` | Immediately prevents deletion or key update while references exist |
| `CASCADE` | Deletes or updates matching child references |
| `SET NULL` | Sets the foreign key to `NULL` |
| `SET DEFAULT` | Sets the foreign key to its default value |

### 🖆 ON DELETE CASCADE

```sql
FOREIGN KEY (customer_id)
REFERENCES customer(customer_id)
ON DELETE CASCADE
```

Deleting a customer automatically deletes all related orders.

This is appropriate only when the child records should share the parent's deletion lifecycle.

### 🖆 ON DELETE SET NULL

```sql
department_id BIGINT
    REFERENCES department(department_id)
    ON DELETE SET NULL
```

Deleting a department removes the department association from its employees without deleting the employees.

The referencing column must allow `NULL`.

### 🖆 ON DELETE RESTRICT

```sql
customer_id BIGINT NOT NULL
    REFERENCES customer(customer_id)
    ON DELETE RESTRICT
```

A customer cannot be deleted while related orders exist.

This is often suitable for business records that must be retained.

**Important:** `SET DEFAULT` only works when the resulting default value satisfies the foreign key. Referential actions should reflect business ownership and retention requirements, not simply convenience.

# 🗁 One-to-Many Relationships in MongoDB

MongoDB supports one-to-many relationships through embedding or referencing.

### 🖆 Embedded Documents

Store multiple related records inside one parent document.

Example:

```json
{
  "_id": 1,
  "customerName": "Alice",
  "orders": [
    {
      "orderId": 1001,
      "totalAmount": 940
    },
    {
      "orderId": 1002,
      "totalAmount": 120
    }
  ]
}
```

This approach is useful when:

* Related data is usually retrieved together.
* The number of child records is limited.
* The embedded array does not grow without bound.
* Child records share the parent's lifecycle.

### 🖆 Referenced Documents

Store each order separately and reference the customer.

**customers**

```json
{
  "_id": 1,
  "customerName": "Alice"
}
```

**orders**

```json
{
  "_id": 1001,
  "customerId": 1,
  "totalAmount": 940
}
```

Create an index:

```javascript
db.orders.createIndex({ customerId: 1 });
```

Retrieve orders for a customer:

```javascript
db.orders.find({
  customerId: 1
});
```

MongoDB references do not automatically enforce foreign key integrity. The application must ensure that referenced customers exist and handle deletion or reassignment appropriately.

### 🖆 Embedding vs Referencing

| Aspect | Embedding | Referencing |
| --- | --- | --- |
| Related data | Stored inside parent | Stored separately |
| Read pattern | Convenient for combined reads | May require multiple queries or `$lookup` |
| Data duplication | Can occur | Usually reduced |
| Growth | Risk with unbounded arrays | Better for large child collections |
| Independent updates | May require parent document updates | Child documents can be updated separately |
| Referential integrity | Managed within document structure | Usually application-managed |

For unbounded one-to-many relationships, referencing is generally preferable to continually growing an embedded array.

# 🗁 One-to-Many Relationships in Application Architecture

Consider a Node.js application using PostgreSQL.

A service can retrieve a customer and all associated orders.

```javascript
async function getCustomerOrders(pool, customerId) {
  const result = await pool.query(
    `
      SELECT
        c.customer_id,
        c.customer_name,
        o.order_id,
        o.order_date,
        o.total_amount
      FROM customer AS c
      LEFT JOIN orders AS o
        ON c.customer_id = o.customer_id
      WHERE c.customer_id = $1
      ORDER BY o.order_date DESC
    `,
    [customerId]
  );

  return result.rows;
}
```

The parameterized query prevents user input from being interpreted as SQL syntax.

For an API response, the application may want to group the flat result rows into a customer object containing an array of orders.

Example response:

```json
{
  "customerId": 1,
  "customerName": "Alice",
  "orders": [
    {
      "orderId": 1001,
      "totalAmount": 940
    },
    {
      "orderId": 1002,
      "totalAmount": 120
    }
  ]
}
```

This demonstrates how a relational one-to-many relationship can be represented as a nested object in an API.

# 🗁 Indexing One-to-Many Relationships

Foreign key columns are frequently used for joins, filtering, and aggregation.

PostgreSQL automatically creates an index for a primary key or unique constraint, but it does not automatically create an index on the referencing foreign key column.

For example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

This can help queries such as:

```sql
SELECT *
FROM orders
WHERE customer_id = 1;
```

It can also help joins:

```sql
SELECT
    customer.customer_name,
    orders.order_id
FROM customer
JOIN orders
    ON customer.customer_id = orders.customer_id;
```

### 🖆 Composite Indexes

If queries frequently filter by customer and sort by order date, consider:

```sql
CREATE INDEX idx_orders_customer_date
ON orders(customer_id, order_date DESC);
```

This index may help queries such as:

```sql
SELECT *
FROM orders
WHERE customer_id = 1
ORDER BY order_date DESC;
```

Index design should follow actual query patterns and be validated with query plans.

# 🗁 Common Mistakes

**Placing the Foreign Key on the Wrong Side**

In a conventional one-to-many relationship, the foreign key belongs on the many side.

**Forgetting the Foreign Key Constraint**

A column named `customer_id` does not automatically create a relationship. Use a foreign key to enforce referential integrity.

**Confusing One-to-Many with Many-to-Many**

If each child can belong to multiple parents, a simple foreign key is not sufficient. A junction table is generally required.

**Making Optional Relationships Mandatory**

Using `NOT NULL` prevents records without a parent. Only use it when the business rules require that relationship.

**Using CASCADE Without Understanding Its Effects**

Deleting one parent may remove many child records. Choose deletion behavior carefully.

**Forgetting Indexes on Foreign Keys**

Foreign key columns often need indexes for efficient joins and parent deletion or update checks.

**Using COUNT(*) Incorrectly with LEFT JOIN**

When counting related records, use `COUNT(child.primary_key)` so that parents without children produce zero.

**Embedding Unbounded Arrays in MongoDB**

A parent document containing an ever-growing child array can become difficult to maintain and retrieve efficiently.

# 🗁 Best Practices

* Place the foreign key on the many side.
* Use a primary key to identify each parent record.
* Use foreign key constraints to enforce valid references.
* Apply `NOT NULL` when every child must have a parent.
* Choose referential actions according to business rules.
* Index foreign key columns when query patterns justify it.
* Use `LEFT JOIN` when parent records without children must be included.
* Use appropriate aggregation when calculating child counts or totals.
* Avoid unbounded embedded arrays in MongoDB.
* Keep referential integrity rules clear in application code and database constraints.
* Test inserts, updates, and deletions involving related records.

# 🗁 Practice Exercises

### 🖆 Exercise: Customer and Orders

Design a database where:

* A customer can place multiple orders.
* Every order must belong to one customer.
* A customer can exist without orders.
* An order contains a date and total amount.

Create the tables and write queries to:

* Insert customers.
* Insert orders.
* Retrieve all orders for a customer.
* Retrieve all customers, including those without orders.
* Count orders for each customer.
* Calculate total spending per customer.

### 🖆 Exercise: Department and Employees

Design a database where:

* A department can have multiple employees.
* An employee may optionally belong to a department.
* A department cannot be deleted while employees reference it.

Implement the relationship using PostgreSQL constraints.

### 🖆 Exercise: Blog and Comments

Design a blog database where:

* One article can have many comments.
* Every comment belongs to one article.
* An article may have no comments.
* Deleting an article should delete its comments.

Implement the relationship using `ON DELETE CASCADE`.

### 🖆 Exercise: MongoDB Customers and Orders

Create a MongoDB model for customers and orders.

Implement both embedded and referenced approaches.

Explain how each approach handles:

* Retrieving all customer orders.
* Adding a new order.
* Deleting a customer.
* Managing a large number of orders.

# 🗁 Knowledge Check

* What is a one-to-many relationship?
* Where should the foreign key be placed?
* Why can multiple child records reference the same parent?
* What is the difference between `NOT NULL` and a foreign key?
* Does a foreign key require every parent to have at least one child?
* What is the purpose of `ON DELETE CASCADE`?
* When should `ON DELETE SET NULL` be used?
* Why does PostgreSQL not automatically index every foreign key?
* Why is `COUNT(child.id)` useful with a `LEFT JOIN`?
* When should a one-to-many relationship become many-to-many?
* When should MongoDB use embedding instead of referencing?
* Why should unbounded arrays be avoided in MongoDB?

# 🗁 Key Takeaways

* A one-to-many relationship allows one parent record to have multiple child records.
* Each child record references at most one parent in the conventional relational design.
* The foreign key is stored on the many side.
* Primary keys identify records, while foreign keys enforce relationships.
* `UNIQUE` is not required on a conventional one-to-many foreign key because multiple child records must be allowed to reference the same parent.
* `NOT NULL` determines whether a child must have a parent.
* Referential actions control what happens when referenced records are deleted or updated.
* PostgreSQL does not automatically index referencing foreign key columns.
* MongoDB can implement one-to-many relationships through embedding or referencing.
* Correct cardinality, optionality, and deletion behavior must follow actual business rules.

# 🗁 Further Reading

* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [MongoDB Documentation — Embedded Data Models](https://www.mongodb.com/docs/manual/data-modeling/embedding/)
* [MongoDB Documentation — Referencing](https://www.mongodb.com/docs/manual/data-modeling/referencing/)
* [MongoDB Documentation — `$lookup`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/)
