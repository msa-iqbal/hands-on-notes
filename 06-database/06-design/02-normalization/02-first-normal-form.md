# First Normal Form (1NF)

**First Normal Form (1NF)** is the first formal level of relational database normalization.

A table satisfies 1NF when every attribute contains a single value from its defined domain for each row, and the table does not contain repeating groups of attributes.

In practical terms:

* Each column represents one attribute.
* Each cell contains one value.
* Repeating groups are not stored as multiple columns.
* Each row can be uniquely identified.
* Each column contains values of a consistent type and domain.

1NF provides the foundation for organizing relational data before applying higher normal forms such as 2NF and 3NF.

# 🗁 What Is First Normal Form?

Consider a customer table:

| customer_id | name | phone_numbers |
| ---: | --- | --- |
| 101 | Alice | 01711111111, 01822222222 |
| 102 | Bob | 01933333333 |
| 103 | Charlie | 01644444444, 01555555555 |

The `phone_numbers` column contains multiple phone numbers in a single cell.

This design makes individual phone numbers difficult to search, validate, update, and manage independently.

It violates the intended atomic-value structure of 1NF.

A 1NF design separates the phone numbers into individual rows.

| customer_id | name | phone_number |
| ---: | --- | --- |
| 101 | Alice | 01711111111 |
| 101 | Alice | 01822222222 |
| 102 | Bob | 01933333333 |
| 103 | Charlie | 01644444444 |
| 103 | Charlie | 01555555555 |

Now each cell contains one phone number.

However, this is not necessarily the best final design because customer names are repeated. Higher normalization can address that redundancy.

# 🗁 Core Rules of First Normal Form

### 🖆 Atomic Values

Each cell should contain one value from the attribute's defined domain.

For example, instead of storing:

```text
name = "Muhammad Iqbal"
```

a system may need separate attributes:

```text
first_name = "Muhammad"
last_name  = "Iqbal"
```

Whether a value needs to be divided depends on application requirements.

A full name can be a perfectly valid atomic value if the application treats it as one indivisible attribute.

**Important:** Atomicity is relative to the data model and the operations the application needs to perform. It does not mean every string must be split into individual characters or words.

### 🖆 No Repeating Groups

A table should not represent repeated values using multiple columns such as:

```text
phone_1
phone_2
phone_3
```

This design introduces a fixed limit and makes querying and updating difficult.

Instead, represent each phone number as a separate row in a related table.

### 🖆 Unique Row Identification

Rows should be distinguishable through a candidate key.

A primary key is commonly used to enforce this requirement.

Example:

```sql
CREATE TABLE customer (
    customer_id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);
```

The primary key ensures that each customer record has a unique identifier.

### 🖆 Consistent Attribute Domains

Each column should contain values belonging to its defined domain.

For example:

* `customer_id` stores customer identifiers.
* `email` stores email addresses.
* `created_at` stores timestamps.
* `price` stores monetary values using an appropriate numeric type.

Avoid storing unrelated information in the same column.

# 🗁 Example: Converting an Unnormalized Table to 1NF

Consider an order table:

| order_id | customer_name | products |
| ---: | --- | --- |
| 1001 | Alice | Laptop, Mouse |
| 1002 | Bob | Keyboard |
| 1003 | Charlie | Monitor, Keyboard, Mouse |

The `products` column contains multiple values.

This violates the intended atomic structure.

### 🖆 Step: Identify the Repeating Group

The repeating group is:

```text
products = Laptop, Mouse
```

A single order can contain multiple products.

### 🖆 Step: Separate Repeating Values into Rows

Convert the table into:

| order_id | customer_name | product |
| ---: | --- | --- |
| 1001 | Alice | Laptop |
| 1001 | Alice | Mouse |
| 1002 | Bob | Keyboard |
| 1003 | Charlie | Monitor |
| 1003 | Charlie | Keyboard |
| 1003 | Charlie | Mouse |

Each cell now contains one product value.

This satisfies the atomic-value requirement.

However, `customer_name` is repeated for every product in an order. The design may be improved further through normalization.

### 🖆 Step: Design a Better Relational Structure

Separate orders and order items.

**Customer**

```text
customer_id (PK)
customer_name
```

**Order**

```text
order_id (PK)
customer_id (FK)
```

**OrderItem**

```text
order_item_id (PK)
order_id (FK)
product_name
```

This design separates customer information, order information, and individual order items.

# 🗁 Implementing 1NF in PostgreSQL

Consider a customer and phone-number relationship.

Instead of storing multiple phone numbers in one column, create separate tables.

### 🖆 Customer Table

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) UNIQUE
);
```

### 🖆 Customer Phone Table

```sql
CREATE TABLE customer_phone (
    phone_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id),
    phone_number VARCHAR(20) NOT NULL,
    is_primary BOOLEAN NOT NULL DEFAULT FALSE,

    UNIQUE (customer_id, phone_number)
);
```

Each phone number now occupies a separate row.

Insert customers:

```sql
INSERT INTO customer (name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com');
```

Insert phone numbers:

```sql
INSERT INTO customer_phone (
    customer_id,
    phone_number,
    is_primary
)
VALUES
    (1, '01711111111', TRUE),
    (1, '01822222222', FALSE),
    (2, '01933333333', TRUE);
```

Retrieve customers and their phone numbers:

```sql
SELECT
    customer.customer_id,
    customer.name,
    customer_phone.phone_number,
    customer_phone.is_primary
FROM customer
LEFT JOIN customer_phone
    ON customer.customer_id = customer_phone.customer_id
ORDER BY customer.customer_id, customer_phone.phone_id;
```

The relational structure supports customers with any number of phone records without adding more columns.

# 🗁 Repeating Groups vs. Multiple Rows

These two structures are not equivalent.

**Repeating groups in columns:**

| student_id | course_1 | course_2 | course_3 |
| ---: | --- | --- | --- |
| 101 | Database | Networking | Security |
| 102 | Database | NULL | NULL |

**Separate rows:**

| student_id | course |
| ---: | --- |
| 101 | Database |
| 101 | Networking |
| 101 | Security |
| 102 | Database |

The second design is more flexible because:

* There is no fixed number of course columns.
* New courses can be added without changing the table structure.
* Queries can filter individual courses.
* Aggregation becomes straightforward.
* Each course association can have its own attributes.

A more complete design would also use separate `Student` and `Course` tables with an `Enrollment` junction table.

# 🗁 Is an Array Column in PostgreSQL 1NF?

This is an important practical distinction.

PostgreSQL supports array columns:

```sql
CREATE TABLE customer (
    customer_id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    phone_numbers TEXT[]
);
```

Example data:

```sql
INSERT INTO customer (customer_id, name, phone_numbers)
VALUES (
    101,
    'Alice',
    ARRAY['01711111111', '01822222222']
);
```

PostgreSQL allows multiple array elements in one column.

However, a multi-element array does not satisfy the traditional atomic-value interpretation of 1NF when each element represents a separate independently managed value.

For example, if phone numbers need individual identifiers, validation, ownership, or relationships, a separate `customer_phone` table is generally a better relational model.

Arrays are useful for genuinely collection-oriented data when their querying and integrity requirements are understood.

The presence of an array data type does not mean that every array-based design is automatically appropriate for normalized relational modeling.

# 🗁 NULL Values and First Normal Form

A `NULL` value represents missing, unknown, or inapplicable information.

A nullable column does not automatically violate 1NF.

For example:

| customer_id | name | middle_name |
| ---: | --- | --- |
| 101 | Alice | NULL |
| 102 | Bob | James |

This can satisfy 1NF because each attribute still has a single value or a missing value.

The important distinction is between:

* A single value.
* A missing value.
* Multiple values stored together.

A `NULL` value is not the same as an empty string or zero.

# 🗁 First Normal Form and Atomicity in Application Design

Consider a user address:

```text
"House 10, Road 5, Dhaka, Bangladesh"
```

If the application needs to search by city, filter by country, or validate postal codes, storing the entire address in one column may not be appropriate.

A more structured representation could be:

```text
street_address
city
postal_code
country
```

PostgreSQL example:

```sql
CREATE TABLE address (
    address_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    street_address VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    postal_code VARCHAR(20),
    country VARCHAR(100) NOT NULL
);
```

The important principle is to model attributes according to the operations and business rules the system must support.

# 🗁 Common 1NF Mistakes

**Storing comma-separated values**

For example:

```text
roles = "admin,editor,author"
```

This makes individual roles harder to query and enforce.

A separate user-role relationship table is often more appropriate.

**Creating multiple columns for repeated values**

For example:

```text
skill_1
skill_2
skill_3
```

Use a related table when skills are independently managed.

**Assuming every string must be split**

A person's full name does not always need to be divided. Atomicity depends on how the application uses the attribute.

**Assuming NULL violates 1NF**

Nullable attributes can be part of a valid 1NF table.

**Assuming 1NF eliminates all redundancy**

1NF handles atomic values and repeating groups. It does not eliminate partial or transitive dependencies.

**Assuming one value per cell guarantees a fully normalized schema**

A table can satisfy 1NF while still containing update, insertion, and deletion anomalies.

# 🗁 Best Practices

* Store one logical value per attribute for the intended data model.
* Avoid comma-separated collections in ordinary relational columns.
* Replace repeating groups with related rows.
* Define appropriate candidate keys.
* Use foreign keys to connect related tables.
* Choose attribute boundaries based on application requirements.
* Use separate tables for independently managed collections.
* Avoid fixed numbered columns such as `phone_1`, `phone_2`, and `phone_3`.
* Review the schema for anomalies that remain after achieving 1NF.

# 🗁 Practice Exercises

### 🖆 Exercise: Customer Phone Numbers

Consider:

| customer_id | name | phone_numbers |
| ---: | --- | --- |
| 101 | Alice | 01711111111, 01822222222 |
| 102 | Bob | 01933333333 |
| 103 | Charlie | 01644444444, 01555555555 |

Identify why this design violates 1NF.

Redesign the table so that each phone number is stored independently.

### 🖆 Exercise: Student Courses

Consider:

| student_id | student_name | course_1 | course_2 | course_3 |
| ---: | --- | --- | --- | --- |
| 101 | Alice | Database | Networking | Security |
| 102 | Bob | Database | NULL | NULL |
| 103 | Charlie | Networking | Security | NULL |

Convert this structure into a 1NF representation.

Then identify the tables needed for a complete relational design.

### 🖆 Exercise: Product Attributes

Consider a product table:

| product_id | name | colors |
| ---: | --- | --- |
| 1 | T-Shirt | Red, Blue, Black |
| 2 | Hoodie | Gray, Black |

Redesign the structure so each product-color association is represented independently.

Consider whether a separate `Color` entity is useful.

# 🗁 Knowledge Check

* What is First Normal Form?
* What does atomicity mean in relational database design?
* What are repeating groups?
* Why are columns such as `phone_1`, `phone_2`, and `phone_3` problematic?
* Does a nullable column violate 1NF?
* Does 1NF eliminate all data redundancy?
* Why might a separate table be preferable to a PostgreSQL array column?
* What is the difference between one value per cell and one character per cell?
* Why should atomicity be considered in relation to application requirements?
* What normal forms build upon 1NF?

# 🗁 Key Takeaways

* First Normal Form requires atomic attribute values and eliminates repeating groups.
* Each row should have a reliable identification mechanism.
* Multiple independently managed values should generally be represented as separate rows.
* Related tables can represent collections without requiring a fixed number of columns.
* Atomicity depends on the intended meaning and use of an attribute.
* NULL values do not automatically violate 1NF.
* PostgreSQL arrays are useful data types but require careful consideration in normalized relational designs.
* 1NF is only the first step; partial and transitive dependencies are addressed by higher normal forms.

# 🗁 Further Reading

* [PostgreSQL Documentation — Data Types](https://www.postgresql.org/docs/current/datatype.html)
* [PostgreSQL Documentation — Arrays](https://www.postgresql.org/docs/current/arrays.html)
* [Database Normalization — Wikipedia](https://en.wikipedia.org/wiki/Database_normalization)
* [Database Design Basics — Microsoft Learn](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics)
