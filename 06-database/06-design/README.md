# Database Design

Database design is the process of organizing, structuring, and defining how data is stored, related, accessed, and maintained within a database system.

A good database design provides a reliable foundation for applications by ensuring data consistency, minimizing unnecessary duplication, supporting efficient queries, and making future changes manageable.

Database design is not simply about creating tables and columns. It involves understanding business requirements, identifying entities, defining relationships, choosing appropriate data types, establishing constraints, and planning for performance and scalability.

This section explores database design concepts, data modeling, normalization, relationships, schema design, and practical database patterns.

# 🗁 Contents

| #   | Topic         | What You'll Learn                                                               |
| --- | ------------- | ------------------------------------------------------------------------------- |
| 01  | Data Modeling | Entities, relationships, cardinality, primary keys, and foreign keys            |
| 02  | Normalization | Normalization principles, 1NF, 2NF, 3NF, and denormalization                    |
| 03  | Relationships | One-to-one, one-to-many, and many-to-many relationships                         |
| 04  | Schema Design | Schema structure, naming conventions, constraints, and schema evolution         |
| 05  | Patterns      | Audit fields, soft delete, polymorphic data, and multi-tenant database patterns |

# 🗁 Structure

The notes progress from **data modeling fundamentals → normalization → relationships → schema design → practical database design patterns**.

The early topics focus on modeling data correctly and defining relationships, while later topics cover schema organization, constraints, evolution, and reusable patterns for real-world applications.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 What Is Database Design?

Database design is the process of translating application and business requirements into a structured database model.

Consider an e-commerce application.

The application needs to store:

* Customers.
* Products.
* Orders.
* Order items.
* Payments.
* Shipping information.

A database design defines how these entities are represented and how they relate to one another.

Example:

```text
Customers
   |
   | Places
   v
Orders
   |
   | Contains
   v
Order Items
   |
   | References
   v
Products
```

This structure helps organize information while maintaining relationships between different parts of the application.

# 🗁 Why Database Design Matters

Database design directly affects application correctness, maintainability, and performance.

### 🖆 Data Integrity

A well-designed database prevents invalid or inconsistent data.

Examples:

* An order cannot reference a nonexistent customer.
* A product price must follow defined business rules.
* An email address can be constrained to be unique.
* Required fields cannot be left empty.

### 🖆 Reduced Data Redundancy

Database design helps avoid storing the same information unnecessarily in multiple places.

For example, storing customer contact information in every order can create duplication.

A separate customer table allows orders to reference the customer instead.

### 🖆 Query Efficiency

A carefully designed schema makes common queries easier to optimize.

Examples:

* Finding all orders belonging to a customer.
* Retrieving products in a category.
* Calculating monthly revenue.
* Finding unpaid invoices.

### 🖆 Maintainability

A clear database structure makes it easier to:

* Understand existing data.
* Add new features.
* Modify business rules.
* Debug data-related problems.
* Collaborate with other developers.

### 🖆 Scalability

Good design provides a foundation for handling growing datasets and increasing application workloads.

It helps identify opportunities for:

* Indexing.
* Partitioning.
* Replication.
* Caching.
* Data archiving.
* Read and write optimization.

# 🗁 Database Design Process

Database design typically follows several stages.

<text></text>

```text
Business Requirements
        |
        v
Requirement Analysis
        |
        v
Conceptual Data Model
        |
        v
Logical Data Model
        |
        v
Physical Data Model
        |
        v
Schema Implementation
        |
        v
Testing and Validation
        |
        v
Monitoring and Optimization
```

### 🖆 Requirement Analysis

Understand what the application needs to store and how the data will be used.

Example requirements for an e-commerce application:

* Customers can register accounts.
* Customers can place orders.
* Orders can contain multiple products.
* Products belong to categories.
* Payments are associated with orders.
* Customers can view their order history.

### 🖆 Conceptual Design

Identify the major entities and their relationships without focusing on database-specific implementation details.

Example entities:

* Customer.
* Product.
* Category.
* Order.
* Payment.

### 🖆 Logical Design

Define the structure of the data model.

This includes:

* Attributes.
* Primary keys.
* Foreign keys.
* Relationships.
* Constraints.
* Normalization.

Example:

```text
Customer
--------
customer_id
name
email

Order
-----
order_id
customer_id
order_date
status
```

### 🖆 Physical Design

Translate the logical model into implementation-specific database structures.

This includes:

* Database tables.
* Column data types.
* Indexes.
* Constraints.
* Storage considerations.
* Partitioning strategies.
* Database-specific features.

### 🖆 Implementation and Validation

Create the schema, insert sample data, and test whether it satisfies application requirements.

Validate:

* Data integrity.
* Relationship correctness.
* Query behavior.
* Performance.
* Transaction requirements.

# 🗁 Database Design Levels

Database design is commonly divided into three levels.

### 🖆 Conceptual Data Model

The conceptual model describes the business entities and their relationships.

It focuses on what information the application needs.

Example:

```text
Customer ---- Places ---- Order
Order ------- Contains -- Product
```

Characteristics:

* Business-oriented.
* Independent of database technology.
* Focuses on entities and relationships.
* Avoids implementation details.

### 🖆 Logical Data Model

The logical model describes entities, attributes, keys, and relationships in more detail.

Example:

```text
Customer
--------
customer_id
name
email

Order
-----
order_id
customer_id
order_date

Product
-------
product_id
name
price
```

Characteristics:

* Defines attributes.
* Identifies primary keys.
* Defines foreign-key relationships.
* Applies normalization principles.
* Generally remains independent of a specific database engine.

### 🖆 Physical Data Model

The physical model defines how the database will actually be implemented.

Example using PostgreSQL:

```sql
CREATE TABLE customers (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    order_date TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);
```

Characteristics:

* Database-specific.
* Defines actual data types.
* Defines indexes and constraints.
* Considers storage and performance.
* Includes implementation details.

# 🗁 Database Design Principles

A good database design follows several important principles.

### 🖆 Model Real-World Concepts

Database entities should represent meaningful business concepts.

For example:

* A customer is an entity.
* An order is an entity.
* A payment is an entity.
* An address may be an entity or an attribute structure, depending on its lifecycle and reuse.

### 🖆 Give Every Entity a Clear Identity

Entities should have a reliable way to identify individual records.

For relational databases, this is commonly achieved using primary keys.

Example:

```sql
CREATE TABLE products (
    product_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL
);
```

### 🖆 Define Relationships Explicitly

Relationships should reflect actual business rules.

For example:

* One customer can place many orders.
* One order can contain many order items.
* Each order item references a product.

### 🖆 Maintain Data Integrity

Use appropriate constraints to protect data correctness.

Examples:

* `PRIMARY KEY`
* `FOREIGN KEY`
* `UNIQUE`
* `NOT NULL`
* `CHECK`

### 🖆 Avoid Unnecessary Duplication

Store each fact in an appropriate place.

For example, customer email addresses normally belong in a customer table rather than being repeatedly copied into every order.

However, some historical or reporting requirements justify deliberate duplication.

### 🖆 Choose Appropriate Data Types

Use data types that represent the intended values accurately.

Examples:

* `INTEGER` for suitable whole numbers.
* `BIGINT` for larger integer ranges.
* `VARCHAR` or `TEXT` for strings.
* `DATE` for calendar dates.
* `TIMESTAMPTZ` for timestamps representing instants.
* `NUMERIC` for exact decimal values such as financial amounts.
* `BOOLEAN` for true/false values.

### 🖆 Design for Query Patterns

Understand how the application reads and writes data.

For example, if an application frequently retrieves orders by customer and creation date, the schema and indexes should support that access pattern.

### 🖆 Keep Business Rules Understandable

Database constraints should enforce rules that belong at the data layer.

Complex application workflows may also require validation and transactional logic in the application.

# 🗁 Database Design Example: E-commerce

Consider a simple e-commerce system.

### 🖆 Business Requirements

The system must support:

* Customer registration.
* Product management.
* Product categories.
* Order placement.
* Multiple products per order.
* Payment tracking.

### 🖆 Identify Entities

```text
Customers
Categories
Products
Orders
Order Items
Payments
```

### 🖆 Define Relationships

```text
Customer
   |
   | One-to-Many
   v
Orders
   |
   | One-to-Many
   v
Order Items
   |
   | Many-to-One
   v
Products
   |
   | Many-to-One
   v
Categories

Orders
   |
   | One-to-Many
   v
Payments
```

This is an illustrative model. Whether an order can have multiple payments depends on the payment and refund requirements of the application.

### 🖆 Define the Tables

```sql
CREATE TABLE customers (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE categories (
    category_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE products (
    product_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    category_id BIGINT REFERENCES categories(category_id),
    name VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL CHECK (price >= 0)
);

CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(customer_id),
    order_date TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    status VARCHAR(30) NOT NULL
);

CREATE TABLE order_items (
    order_item_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(order_id),
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL CHECK (unit_price >= 0)
);

CREATE TABLE payments (
    payment_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(order_id),
    amount NUMERIC(12, 2) NOT NULL CHECK (amount > 0),
    payment_status VARCHAR(30) NOT NULL,
    paid_at TIMESTAMPTZ
);
```

Notice that `order_items.unit_price` stores the product price at the time of purchase.

This is intentional historical data, not necessarily unwanted duplication.

If the product price changes later, an existing order should still preserve its original purchase price.

# 🗁 Common Database Design Mistakes

### 🖆 Storing Multiple Values in One Column

Poor design:

| customer_id | phone_numbers |
|---:|---|
| 1 | 01700000000, 01800000000 |

This makes individual phone-number validation and querying difficult.

A separate related table is usually more appropriate when multiple phone numbers must be managed independently.

### 🖆 Using Unclear Column Names

Poor examples:

```text
id
val
data
type
```

Better examples:

```text
customer_id
product_price
payment_status
created_at
```

Use names that communicate the meaning of the stored data.

### 🖆 Missing Constraints

Without appropriate constraints, invalid data can enter the database.

For example, an order referencing a nonexistent customer should normally be rejected.

### 🖆 Ignoring Historical Data

Suppose a product price changes after a customer places an order.

If the order always calculates its value from the current product price, historical order totals can become incorrect.

Store the relevant purchase-time values when the business requires historical accuracy.

### 🖆 Premature Denormalization

Duplicating data without a clear reason introduces synchronization problems.

Start with a clear logical model, then denormalize selectively when measured performance or application requirements justify it.

### 🖆 Designing Without Query Requirements

A database may be structurally valid but inefficient for the application's actual access patterns.

Understand important reads, writes, reports, and transactional operations before finalizing the physical design.

# 🗁 Database Design Documentation

Database design should be documented so developers and administrators can understand the structure.

Useful documentation includes:

* Entity descriptions.
* Attribute definitions.
* Data types.
* Primary keys.
* Foreign keys.
* Relationships.
* Constraints.
* Indexes.
* Business rules.
* Naming conventions.
* Data lifecycle and retention rules.

An Entity Relationship Diagram (ERD) is especially useful for visualizing the database structure.

# 🗁 Database Design Tools

Common database design and modeling tools include:

* [dbdiagram.io](https://dbdiagram.io/)
* [DBeaver](https://dbeaver.io/)
* [pgModeler](https://pgmodeler.io/)
* [MySQL Workbench](https://www.mysql.com/products/workbench/)
* [DataGrip](https://www.jetbrains.com/datagrip/)
* [Draw.io](https://www.drawio.com/)

These tools help create diagrams, inspect schemas, document relationships, and plan database structures.

# 🗁 Knowledge Check

* What is database design?
* Why is database design important?
* What are the three major levels of database design?
* What is the difference between a conceptual and logical data model?
* What is a physical data model?
* Why are primary keys important?
* What is the purpose of foreign keys?
* How do constraints improve data integrity?
* Why should data types be selected carefully?
* What is data redundancy?
* Why should historical business values sometimes be preserved?
* Why should database design consider application query patterns?
* What is an Entity Relationship Diagram?
* Why is premature denormalization problematic?

# 🗁 Key Takeaways

* Database design translates business requirements into a structured data model.
* A good design improves integrity, consistency, maintainability, and performance.
* Conceptual, logical, and physical models represent different levels of database design.
* Entities, attributes, keys, relationships, and constraints form the foundation of relational database design.
* Appropriate data types and constraints protect data correctness.
* Historical business information may require intentional duplication.
* Query patterns should influence physical database design.
* Database documentation and ERDs help teams understand and maintain database structures.

# 🗁 Further Reading

* [Database Design Fundamentals](https://www.ibm.com/think/topics/database-design)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [MySQL Documentation](https://dev.mysql.com/doc/)
* [Database Normalization](https://en.wikipedia.org/wiki/Database_normalization)
* [Entity–Relationship Model](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)
* [dbdiagram.io](https://dbdiagram.io/)
