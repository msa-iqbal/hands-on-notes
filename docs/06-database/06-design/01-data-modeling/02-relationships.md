# Relationships in Database Design

A **relationship** describes an association or connection between two or more entities in a database.

Entities represent the things a system stores information about, while relationships explain how those things are connected.

For example, in an e-commerce application:

* A customer places orders.
* An order contains products.
* A product belongs to a category.
* A payment belongs to an order.

These associations are relationships.

Relationships are essential to database design because they define how data is connected, how information can be retrieved, and how business rules are enforced.

# 🗁 What Is a Relationship?

Consider two entities:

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

A customer can place orders, and each order belongs to a customer.

The relationship is:

```text
Customer ───── places ───── Order
```

The `customer_id` foreign key in the `Order` table connects an order to its customer.

This relationship allows the database to answer questions such as:

* Which orders belong to a particular customer?
* Which customer placed a particular order?
* How many orders has a customer placed?
* Which customers have never placed an order?

# 🗁 Components of a Relationship

A relationship in an entity-relationship model can have several important characteristics.

### 🖆 Relationship Name

A relationship name describes the business association between entities.

Examples:

* Customer places Order.
* Employee works in Department.
* Student enrolls in Course.
* Author writes Book.
* Product belongs to Category.

Use meaningful names that describe the relationship from the business perspective.

### 🖆 Relationship Degree

The degree describes how many entity types participate in a relationship.

Common degrees include:

* Unary relationship
* Binary relationship
* Ternary relationship

### 🖆 Cardinality

Cardinality describes how many instances of one entity can be associated with instances of another entity.

Common cardinalities include:

* One-to-one (1:1)
* One-to-many (1:N)
* Many-to-many (M:N)

Cardinality is covered in detail in the next document.

### 🖆 Participation

Participation describes whether an entity instance must participate in a relationship.

Two common classifications are:

* Total participation
* Partial participation

For example, if every order must belong to a customer, an order has mandatory participation in the customer relationship.

If a customer can exist without placing an order, customer participation is optional.

# 🗁 Types of Relationships by Degree

### 🖆 Unary Relationship

A **unary relationship**, also called a recursive relationship, occurs when an entity is associated with another instance of the same entity type.

Example: An employee manages other employees.

```text
Employee
-------------------------
employee_id (PK)
name
manager_id (FK)
```

Here, `manager_id` references another employee's `employee_id`.

Example data:

| employee_id | name | manager_id |
| --- | --- | --- |
| 1 | Alice | NULL |
| 2 | Bob | 1 |
| 3 | Charlie | 1 |
| 4 | David | 2 |

The relationship can be represented as:

```text
Employee
    |
    | manages
    |
Employee
```

A PostgreSQL implementation:

```sql
CREATE TABLE employee (
    employee_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    manager_id BIGINT REFERENCES employee(employee_id)
);
```

Insert employees:

```sql
INSERT INTO employee (name, manager_id)
VALUES
    ('Alice', NULL),
    ('Bob', 1),
    ('Charlie', 1),
    ('David', 2);
```

Retrieve employees and their managers:

```sql
SELECT
    employee.name AS employee_name,
    manager.name AS manager_name
FROM employee
LEFT JOIN employee AS manager
    ON employee.manager_id = manager.employee_id;
```

The same table participates in the relationship using two different roles:

* Employee
* Manager

Other examples include:

* Categories with parent categories.
* Employees supervising other employees.
* Users following other users.
* Organizational hierarchies.

### 🖆 Binary Relationship

A **binary relationship** connects two entity types.

It is the most common relationship type in relational database design.

Example: A customer places orders.

```text
Customer ───── places ───── Order
```

Other examples:

* Department employs Employee.
* Category contains Product.
* Author writes Book.
* User owns Account.

A binary relationship is commonly implemented using a foreign key in one of the participating tables, depending on its cardinality and business rules.

### 🖆 Ternary Relationship

A **ternary relationship** connects three entity types simultaneously.

Consider a supplier supplying a product to a particular project.

The relationship involves:

* Supplier
* Product
* Project

```text
Supplier
    \
     \
      Supply ───── Product
     /
    /
Project
```

The relationship represents a specific combination of supplier, product, and project.

A relational implementation can use an associative table:

```sql
CREATE TABLE supplier (
    supplier_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE product (
    product_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE project (
    project_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE project_supply (
    supplier_id BIGINT NOT NULL REFERENCES supplier(supplier_id),
    product_id BIGINT NOT NULL REFERENCES product(product_id),
    project_id BIGINT NOT NULL REFERENCES project(project_id),
    supplied_quantity INTEGER NOT NULL,
    supplied_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (supplier_id, product_id, project_id)
);
```

The composite primary key identifies each supplier-product-project combination.

**Important:** A ternary relationship cannot always be replaced with three independent binary relationships without changing its meaning. The combined association may contain business information that only makes sense when all three participants are considered together.

# 🗁 Relationship Attributes

Some relationships have their own attributes.

For example, consider students enrolling in courses.

The relationship may contain:

* Enrollment date
* Grade
* Enrollment status
* Completion date

These attributes describe the enrollment, not the student or the course independently.

A relational implementation:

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
    student_id BIGINT NOT NULL REFERENCES student(student_id),
    course_id BIGINT NOT NULL REFERENCES course(course_id),
    enrollment_date DATE NOT NULL DEFAULT CURRENT_DATE,
    grade NUMERIC(5, 2),
    status VARCHAR(30) NOT NULL DEFAULT 'enrolled',

    PRIMARY KEY (student_id, course_id)
);
```

Here, `enrollment_date`, `grade`, and `status` describe the relationship between a student and a course.

This is a common reason to introduce an associative entity.

# 🗁 Relationship Participation

Participation specifies whether an entity instance is required to participate in a relationship.

### 🖆 Total Participation

An entity has total participation when every instance must participate in the relationship.

Example:

Every order must belong to a customer.

```text
Customer ───── Order
                   |
                   |
             customer_id NOT NULL
```

The foreign key in the `Order` table is mandatory:

```sql
customer_id BIGINT NOT NULL REFERENCES customer(customer_id)
```

A non-null foreign key prevents an order from existing without a customer reference.

### 🖆 Partial Participation

An entity has partial participation when participation is optional.

Example:

A customer may exist without placing any orders.

```text
Customer ───── Order
```

A customer does not need an order to exist.

Similarly, an employee may not manage anyone.

In the employee example, `manager_id` can be nullable because some employees do not have a manager represented in the same table.

**Important:** `NOT NULL` enforces mandatory participation on a foreign-key column. It does not, by itself, enforce every possible participation rule in a complex relationship.

# 🗁 Identifying and Non-Identifying Relationships

Database design also distinguishes relationships based on whether the parent's key forms part of the child's primary key.

### 🖆 Identifying Relationship

An identifying relationship exists when the parent's primary key contributes to the child's primary key.

Example:

```text
Order
-------------------------
order_id (PK)

OrderItem
-------------------------
order_id (PK, FK)
line_number (PK)
product_id (FK)
quantity
```

The `OrderItem` primary key includes `order_id`.

An order item is identified within the context of its parent order.

### 🖆 Non-Identifying Relationship

A non-identifying relationship exists when the child has its own independent primary key, and the parent's primary key is stored only as a foreign key.

Example:

```text
Customer
-------------------------
customer_id (PK)

Order
-------------------------
order_id (PK)
customer_id (FK)
order_date
```

The order has its own identity. Its `customer_id` foreign key does not form part of its primary key.

Both designs are valid. The appropriate choice depends on the entity's identity and business rules.

# 🗁 Representing Relationships in Relational Databases

Relational databases implement relationships primarily through foreign keys.

### 🖆 Foreign Key on the Many Side

For a one-to-many relationship, the foreign key is normally stored on the many side.

Example:

```text
Customer (1) ───────── (N) Order
```

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customer(customer_id),
    order_date DATE NOT NULL DEFAULT CURRENT_DATE
);
```

### 🖆 Junction Table for Many-to-Many

For a many-to-many relationship, introduce a junction table.

Example:

```text
Student (N) ─── Enrollment ─── (N) Course
```

```sql
CREATE TABLE enrollment (
    student_id BIGINT NOT NULL REFERENCES student(student_id),
    course_id BIGINT NOT NULL REFERENCES course(course_id),

    PRIMARY KEY (student_id, course_id)
);
```

The junction table converts the many-to-many relationship into two one-to-many relationships.

### 🖆 Foreign Key for One-to-One

A one-to-one relationship can be implemented using a foreign key with a `UNIQUE` constraint.

Example:

```sql
CREATE TABLE user_profile (
    profile_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE REFERENCES app_user(user_id),
    biography TEXT
);
```

The unique constraint ensures that a user can be associated with at most one profile through this foreign key.

# 🗁 Querying Related Entities

Relationships make it possible to retrieve connected information using SQL joins.

Example: Retrieve customers and their orders.

```sql
SELECT
    customer.customer_id,
    customer.name,
    orders.order_id,
    orders.order_date
FROM customer
INNER JOIN orders
    ON customer.customer_id = orders.customer_id;
```

Retrieve all customers, including customers without orders:

```sql
SELECT
    customer.customer_id,
    customer.name,
    orders.order_id
FROM customer
LEFT JOIN orders
    ON customer.customer_id = orders.customer_id;
```

Retrieve the courses associated with each student:

```sql
SELECT
    student.name AS student_name,
    course.title AS course_title,
    enrollment.enrollment_date,
    enrollment.grade
FROM enrollment
INNER JOIN student
    ON enrollment.student_id = student.student_id
INNER JOIN course
    ON enrollment.course_id = course.course_id;
```

These queries demonstrate how relationships connect information stored across multiple tables.

# 🗁 Common Relationship Modeling Mistakes

**Treating every relationship as one-to-many**

Some business associations are genuinely many-to-many and require a junction table.

**Using separate binary relationships instead of a meaningful ternary relationship**

This can lose information about combinations involving three entities.

**Storing relationship attributes in the wrong entity**

For example, an enrollment grade belongs to a particular student-course enrollment, not to the student or course globally.

**Ignoring optional participation**

A nullable foreign key may be required when the association is optional.

**Using a foreign key without appropriate uniqueness**

A foreign key alone does not enforce one-to-one cardinality. A `UNIQUE` constraint is needed on the referencing column.

**Confusing relationships with foreign keys**

A relationship is a conceptual association between entities. A foreign key is a database constraint used to enforce referential integrity.

**Assuming a foreign key guarantees every business rule**

Foreign keys enforce references, but additional constraints, indexes, triggers, or application logic may be needed for more complex requirements.

# 🗁 Best Practices

* Identify relationships from actual business rules.
* Give relationships meaningful names.
* Determine their degree and cardinality.
* Define whether participation is mandatory or optional.
* Use foreign keys to enforce referential integrity.
* Use junction tables for many-to-many relationships.
* Store relationship-specific attributes in the appropriate associative entity.
* Use composite keys when the combination naturally identifies a relationship instance.
* Add unique constraints when the relationship requires uniqueness.
* Validate the model against real application workflows.

# 🗁 Practice Exercises

### 🖆 Exercise: Employee Management System

A company has employees and departments.

Requirements:

* Every employee belongs to one department.
* A department can have multiple employees.
* An employee can manage other employees.
* Some employees do not manage anyone.

Identify:

* The participating entities.
* The binary relationship.
* The unary relationship.
* The appropriate foreign keys.
* Mandatory and optional participation.

### 🖆 Exercise: University Management System

Requirements:

* Students enroll in courses.
* Courses can have multiple students.
* Each enrollment has a date and grade.
* Instructors teach courses.

Identify:

* The entities.
* The relationships.
* The associative entity.
* Relationship attributes.
* The appropriate relational implementation.

### 🖆 Exercise: Project Supply System

Requirements:

* Suppliers supply products.
* Products are supplied for projects.
* A supplier may supply the same product to multiple projects.
* Each supply record stores a quantity and delivery date.

Determine why a ternary relationship may be necessary and design the corresponding relational tables.

# 🗁 Knowledge Check

* What is a relationship in database design?
* What is the difference between an entity and a relationship?
* What is the difference between unary, binary, and ternary relationships?
* What is total participation?
* What is partial participation?
* What distinguishes identifying and non-identifying relationships?
* Why do many-to-many relationships require a junction table in a relational database?
* Where should relationship-specific attributes be stored?
* What is the difference between a conceptual relationship and a foreign key?

# 🗁 Key Takeaways

* Relationships describe associations between entities.
* Relationship degree identifies how many entity types participate.
* Unary relationships connect instances of the same entity type.
* Binary relationships connect two entity types.
* Ternary relationships connect three entity types.
* Participation defines whether involvement in a relationship is mandatory or optional.
* Identifying relationships include the parent's key in the child's primary key.
* Relational databases commonly implement relationships using foreign keys and junction tables.
* Correct relationship modeling preserves business meaning and data integrity.

# 🗁 Further Reading

* [Database Design Basics — Microsoft Learn](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [Entity–Relationship Model — Wikipedia](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)
