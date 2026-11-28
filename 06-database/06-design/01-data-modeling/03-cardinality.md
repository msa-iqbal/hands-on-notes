# Cardinality in Database Design

**Cardinality** describes the number of instances of one entity that can be associated with instances of another entity through a relationship.

It is an important part of Entity-Relationship (ER) modeling because it defines how entities are connected and helps determine how relationships should be implemented in a relational database.

For example:

* One customer can place multiple orders.
* One employee may have one department.
* One student can enroll in multiple courses.
* One course can have multiple students.

These examples represent different cardinality rules.

Understanding cardinality helps prevent incorrect relationships, unnecessary data duplication, and invalid database structures.

# 🗁 What Is Cardinality?

Consider two entities:

```text
Customer
-------------------------
customer_id (PK)
name

Order
-------------------------
order_id (PK)
customer_id (FK)
order_date
```

A customer can place multiple orders, but each order belongs to one customer.

The relationship is:

```text
Customer (1) ───────── (N) Order
```

Here:

* `1` represents one customer.
* `N` represents multiple orders.

This is a one-to-many relationship.

Cardinality defines the maximum number of entity instances that can participate in a relationship. Minimum participation is described separately through optionality or participation constraints.

# 🗁 Types of Cardinality

The three fundamental cardinality types are:

* One-to-One (1:1)
* One-to-Many (1:N)
* Many-to-Many (M:N)

### 🖆 One-to-One (1:1)

A **one-to-one relationship** means one instance of an entity can be associated with at most one instance of another entity, and vice versa.

Example: A user has one profile, and each profile belongs to one user.

```text
User (1) ───────── (1) UserProfile
```

Possible relational structure:

```text
User
-------------------------
user_id (PK)
username
email

UserProfile
-------------------------
profile_id (PK)
user_id (FK, UNIQUE)
biography
avatar_url
```

PostgreSQL implementation:

```sql
CREATE TABLE app_user (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE user_profile (
    profile_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE
        REFERENCES app_user(user_id),
    biography TEXT,
    avatar_url TEXT
);
```

The `UNIQUE` constraint ensures that the same user cannot be referenced by multiple profile rows.

The `NOT NULL` constraint ensures that every profile references a user.

**Important:** This implementation guarantees that every profile has exactly one user, but it does not guarantee that every user has a profile. A user can exist without a corresponding profile.

One-to-one relationships are useful when:

* Separating optional or rarely accessed information.
* Isolating sensitive information.
* Splitting a large entity into smaller logical parts.
* Supporting different lifecycle or access requirements.

### 🖆 One-to-Many (1:N)

A **one-to-many relationship** means one instance of an entity can be associated with multiple instances of another entity, while each instance on the many side is associated with at most one instance on the one side.

Example: A department has multiple employees, but each employee belongs to one department.

```text
Department (1) ───────── (N) Employee
```

Possible relational structure:

```text
Department
-------------------------
department_id (PK)
name

Employee
-------------------------
employee_id (PK)
department_id (FK)
name
salary
```

PostgreSQL implementation:

```sql
CREATE TABLE department (
    department_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE employee (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    department_id BIGINT NOT NULL
        REFERENCES department(department_id),
    name VARCHAR(150) NOT NULL,
    salary NUMERIC(12, 2)
);
```

The foreign key is stored on the many side, which is the `Employee` table.

One department can be referenced by multiple employee records.

One-to-many relationships are common in applications:

* Customer → Orders
* Department → Employees
* Category → Products
* Author → Books
* Blog → Posts
* Company → Branches

### 🖆 Many-to-Many (M:N)

A **many-to-many relationship** means multiple instances of one entity can be associated with multiple instances of another entity.

Example: Students enroll in courses.

```text
Student (N) ───────── (N) Course
```

A student can enroll in multiple courses, and a course can have multiple students.

A relational database does not normally implement this relationship using a direct foreign key in either entity table.

Instead, it introduces a junction table, also called an associative or bridge table.

```text
Student
-------------------------
student_id (PK)
name

Enrollment
-------------------------
student_id (PK, FK)
course_id (PK, FK)
enrollment_date
grade

Course
-------------------------
course_id (PK)
title
```

PostgreSQL implementation:

```sql
CREATE TABLE student (
    student_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE course (
    course_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(150) NOT NULL
);

CREATE TABLE enrollment (
    student_id BIGINT NOT NULL
        REFERENCES student(student_id),
    course_id BIGINT NOT NULL
        REFERENCES course(course_id),
    enrollment_date DATE NOT NULL DEFAULT CURRENT_DATE,
    grade NUMERIC(5, 2),

    PRIMARY KEY (student_id, course_id)
);
```

The junction table transforms one many-to-many relationship into two one-to-many relationships:

```text
Student (1) ───── (N) Enrollment

Course  (1) ───── (N) Enrollment
```

The junction table can also store attributes that belong to the relationship, such as enrollment date and grade.

**Important:** The composite primary key above allows only one enrollment record for each student-course pair. If students can enroll in the same course multiple times, use a different key strategy, such as an enrollment ID or a composite key that includes an attempt number.

# 🗁 Minimum and Maximum Cardinality

Cardinality is often expressed using minimum and maximum participation values.

A common notation is:

```text
(minimum, maximum)
```

Examples:

| Notation | Meaning |
| --- | --- |
| (0, 1) | Zero or one |
| (1, 1) | Exactly one |
| (0, N) | Zero or many |
| (1, N) | One or many |

Consider a customer-order relationship.

```text
Customer: (0, N)
Order:    (1, 1)
```

This means:

* A customer can have zero or many orders.
* Each order must belong to exactly one customer.

Another example:

```text
Employee:  (0, 1)
Department: (0, N)
```

Depending on the direction of interpretation, these constraints can describe an employee optionally belonging to one department, while a department can have zero or many employees.

Minimum and maximum cardinality help capture business rules more precisely than simply writing `1:N`.

# 🗁 Cardinality vs. Participation

These concepts are related but not identical.

**Cardinality** describes how many instances can be associated.

**Participation** describes whether participation is mandatory or optional.

For example:

```text
Customer (0..N) ───────── (1..1) Order
```

The customer side has:

* Minimum: 0
* Maximum: Many

The order side has:

* Minimum: 1
* Maximum: 1

This communicates more information than a simple `1:N` label.

A customer does not need to place an order, but every order must belong to exactly one customer.

# 🗁 Cardinality Notation

Different ER modeling conventions represent cardinality in different ways.

### 🖆 Numeric Notation

Uses numbers and letters:

```text
Customer (1) ───────── (N) Order
```

This is straightforward and commonly used in introductory database diagrams.

### 🖆 Crow's Foot Notation

Crow's Foot notation uses symbols to represent optionality and multiplicity.

<text id="crowfoot-placeholder"> </text>

```text
||  Exactly one
o|  Zero or one
|<  One or many
o<  Zero or many
```

The symbols are read at the endpoint of a relationship line.

Examples:

```text
Customer ||────────o< Order
```

Interpretation:

* Each order belongs to exactly one customer.
* A customer can have zero or many orders.

Another example:

```text
User ||────────o| UserProfile
```

Interpretation:

* A profile belongs to exactly one user.
* A user can have zero or one profile.

### 🖆 UML Multiplicity

UML class diagrams use numeric ranges:

```text
1       Exactly one
0..1    Zero or one
*       Zero or many
1..*    One or many
```

For example:

```text
Customer "1" ───────── "0..*" Order
```

UML multiplicity is particularly useful when modeling software systems alongside database structures.

# 🗁 Implementing Cardinality with SQL Constraints

Cardinality is a conceptual rule, but relational databases enforce it using constraints and table structures.

### 🖆 Enforcing One-to-One

Use a foreign key and a unique constraint.

```sql
CREATE TABLE user_profile (
    profile_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE
        REFERENCES app_user(user_id)
);
```

### 🖆 Enforcing One-to-Many

Place a foreign key on the many side.

```sql
CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL
        REFERENCES customer(customer_id)
);
```

Multiple orders can reference the same customer.

### 🖆 Enforcing Many-to-Many

Create a junction table with foreign keys.

```sql
CREATE TABLE product_tag (
    product_id BIGINT NOT NULL REFERENCES product(product_id),
    tag_id BIGINT NOT NULL REFERENCES tag(tag_id),

    PRIMARY KEY (product_id, tag_id)
);
```

A product can have multiple tags, and a tag can belong to multiple products.

# 🗁 Advanced Cardinality Considerations

### 🖆 Optional Foreign Keys

A nullable foreign key allows a record to exist without an associated parent.

Example:

```sql
CREATE TABLE employee (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    department_id BIGINT
        REFERENCES department(department_id)
);
```

Here, an employee can have no department.

This represents optional participation from the employee side.

### 🖆 Unique Constraints and One-to-One Relationships

A foreign key without a unique constraint normally allows multiple child records to reference the same parent.

For example:

```sql
user_id BIGINT REFERENCES app_user(user_id)
```

This does not enforce one-to-one cardinality.

Adding `UNIQUE` changes the maximum number of child records referencing a user to one:

```sql
user_id BIGINT UNIQUE REFERENCES app_user(user_id)
```

### 🖆 Composite Foreign Keys

Some relationships depend on multiple columns.

Example:

```sql
CREATE TABLE enrollment (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,

    PRIMARY KEY (student_id, course_id),

    FOREIGN KEY (student_id)
        REFERENCES student(student_id),

    FOREIGN KEY (course_id)
        REFERENCES course(course_id)
);
```

Composite keys can enforce uniqueness across combinations of related entities.

### 🖆 Business Rules Beyond Simple Cardinality

Some requirements cannot be fully expressed using ordinary foreign keys.

Examples:

* A department must always have at least one employee.
* A project must have at least two assigned employees.
* A user can have at most three active subscriptions.
* An order must contain at least one order item.

These rules may require:

* Triggers.
* Transactional application logic.
* Carefully designed database procedures.
* Additional constraints or specialized schema structures.

A foreign key guarantees referential integrity, not every business-level participation rule.

# 🗁 Practical Example: E-Commerce Cardinality

Consider these requirements:

* A customer can place multiple orders.
* Every order belongs to exactly one customer.
* An order contains multiple products.
* A product can appear in multiple orders.
* An order can have multiple payment attempts.
* Each payment attempt belongs to one order.

The cardinalities are:

| Relationship | Cardinality |
| --- | --- |
| Customer → Order | One-to-many |
| Order → Product | Many-to-many |
| Order → Payment | One-to-many |

A simplified schema:

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customer(customer_id),
    order_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE product (
    product_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(12, 2) NOT NULL
);

CREATE TABLE order_item (
    order_id BIGINT NOT NULL REFERENCES orders(order_id),
    product_id BIGINT NOT NULL REFERENCES product(product_id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(12, 2) NOT NULL CHECK (unit_price >= 0),

    PRIMARY KEY (order_id, product_id)
);

CREATE TABLE payment (
    payment_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES orders(order_id),
    amount NUMERIC(12, 2) NOT NULL CHECK (amount >= 0),
    status VARCHAR(30) NOT NULL
);
```

This schema implements the relationships through foreign keys and an associative table.

The `order_item` table also stores `unit_price` so that historical order pricing is preserved when the product's current price changes.

# 🗁 Common Cardinality Mistakes

**Assuming every foreign key represents one-to-one**

A foreign key alone does not prevent multiple records from referencing the same parent.

**Forgetting optional participation**

A nullable foreign key and a mandatory foreign key represent different business rules.

**Implementing many-to-many directly**

A relational design normally requires a junction table to represent many-to-many associations.

**Confusing minimum and maximum cardinality**

One-to-many does not automatically mean every parent must have at least one child.

**Ignoring historical relationships**

An order may need to preserve the product price at purchase time rather than relying on the current product price.

**Using uniqueness incorrectly**

A unique constraint should reflect a real business rule. Applying it unnecessarily can prevent valid records.

# 🗁 Best Practices

* Define minimum and maximum cardinality for important relationships.
* Distinguish optional from mandatory participation.
* Use foreign keys for referential integrity.
* Add `UNIQUE` constraints when enforcing one-to-one relationships.
* Use junction tables for many-to-many relationships.
* Use composite keys where they naturally represent relationship identity.
* Document complex business rules separately.
* Validate cardinality against actual application workflows.
* Test constraints using realistic insert and update scenarios.

# 🗁 Practice Exercises

### 🖆 Exercise: School Management System

Requirements:

* A school has multiple departments.
* Each department has multiple teachers.
* A teacher belongs to one department.
* A teacher can teach multiple courses.
* A course can have multiple teachers.

Determine:

* The cardinality of each relationship.
* The minimum and maximum participation.
* Which relationships require junction tables.

### 🖆 Exercise: Online Marketplace

Requirements:

* A seller can publish multiple products.
* A product belongs to one seller.
* A customer can place multiple orders.
* An order can contain multiple products.
* A product can appear in multiple orders.

Draw the ER relationships using Crow's Foot notation and identify the necessary foreign keys.

### 🖆 Exercise: One-to-One Relationship

Design a user and user-profile relationship where:

* Every profile must belong to exactly one user.
* A user may or may not have a profile.
* A user cannot have multiple profiles.

Write the PostgreSQL table definition and explain how `NOT NULL`, `FOREIGN KEY`, and `UNIQUE` enforce the rules.

# 🗁 Knowledge Check

* What does cardinality describe?
* What is the difference between one-to-one and one-to-many?
* How is a many-to-many relationship implemented in a relational database?
* What does `(0, 1)` mean?
* What does `(1, N)` mean?
* How does cardinality differ from participation?
* Why is a unique constraint important in a one-to-one relationship?
* What is Crow's Foot notation?
* Can a foreign key enforce every business-level cardinality rule?
* Why should minimum and maximum participation be documented?

# 🗁 Key Takeaways

* Cardinality describes the maximum number of associations between entity instances.
* One-to-one relationships associate at most one instance on each side.
* One-to-many relationships associate one instance with multiple instances.
* Many-to-many relationships associate multiple instances on both sides.
* Minimum and maximum values provide more precise relationship constraints.
* Participation defines whether an association is mandatory or optional.
* Foreign keys, unique constraints, and junction tables implement cardinality rules in relational databases.
* Correct cardinality modeling is essential for data integrity and reliable application behavior.

# 🗁 Further Reading

* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [Database Design Basics — Microsoft Learn](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics)
* [Entity–Relationship Model — Wikipedia](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)
