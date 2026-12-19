# Second Normal Form (2NF)

**Second Normal Form (2NF)** is a database normalization level that eliminates partial dependencies of non-prime attributes on candidate keys.

A relation is in 2NF when:

* It already satisfies First Normal Form (1NF).
* Every non-prime attribute is fully functionally dependent on every candidate key.

In simpler terms, when a table uses a composite candidate key, non-key attributes must depend on the entire key rather than only part of it.

2NF is particularly important when designing tables that represent many-to-many relationships.

# 🗁 Understanding Composite Keys

A **composite key** is a key consisting of two or more attributes.

Consider a student enrollment table:

| student_id | course_id | student_name | course_name | grade |
| ---: | ---: | --- | --- | --- |
| 101 | 10 | Alice | Database | 90 |
| 101 | 20 | Alice | Networking | 85 |
| 102 | 10 | Bob | Database | 88 |

Assume:

* A student can enroll in multiple courses.
* A course can contain multiple students.
* A student can enroll in a particular course only once.

The combination of `student_id` and `course_id` uniquely identifies each enrollment.

Therefore, the composite candidate key is:

```text
(student_id, course_id)
```

However, not every attribute depends on both columns.

Consider these functional dependencies:

```text
student_id → student_name

course_id → course_name

(student_id, course_id) → grade
```

The student name depends only on `student_id`.

The course name depends only on `course_id`.

The grade depends on the complete enrollment key.

This means the table contains partial dependencies.

# 🗁 What Is a Partial Dependency?

A **partial dependency** occurs when a non-prime attribute depends on only a proper subset of a candidate key.

Consider:

```text
(student_id, course_id) → student_name
```

Although the complete key identifies the student name, the `student_id` alone is sufficient:

```text
student_id → student_name
```

Therefore, `student_name` is partially dependent on the composite key.

Similarly:

```text
course_id → course_name
```

The course name depends on only part of the composite key.

These partial dependencies violate 2NF.

### 🖆 Full Functional Dependency

An attribute is fully functionally dependent on a candidate key when it depends on the entire key and not on any proper subset of that key.

For example:

```text
(student_id, course_id) → grade
```

Assuming grades are recorded per student-course enrollment, neither `student_id` nor `course_id` independently determines the grade.

The complete combination is required.

Therefore, `grade` is fully functionally dependent on the composite key.

# 🗁 Prime and Non-Prime Attributes

Understanding prime and non-prime attributes is important for applying 2NF correctly.

**Prime attribute:** An attribute that belongs to at least one candidate key.

**Non-prime attribute:** An attribute that does not belong to any candidate key.

For the enrollment table:

| Attribute | Classification |
| --- | --- |
| student_id | Prime |
| course_id | Prime |
| student_name | Non-prime |
| course_name | Non-prime |
| grade | Non-prime |

The composite candidate key consists of `student_id` and `course_id`.

The non-prime attributes must be fully functionally dependent on every candidate key for the relation to satisfy 2NF.

# 🗁 Example: Converting a Table to 2NF

Consider the following table:

**StudentEnrollment**

| student_id | course_id | student_name | course_name | grade |
| ---: | ---: | --- | --- | --- |
| 101 | 10 | Alice | Database | 90 |
| 101 | 20 | Alice | Networking | 85 |
| 102 | 10 | Bob | Database | 88 |
| 103 | 20 | Charlie | Networking | 92 |

Candidate key:

```text
(student_id, course_id)
```

Functional dependencies:

```text
student_id → student_name

course_id → course_name

(student_id, course_id) → grade
```

The problem is that student and course information is repeated across enrollment records.

### 🖆 Step: Identify Partial Dependencies

The partial dependencies are:

```text
student_id → student_name

course_id → course_name
```

The complete enrollment key determines the grade:

```text
(student_id, course_id) → grade
```

### 🖆 Step: Separate Student Information

Create a Student table.

**Student**

| student_id | student_name |
| ---: | --- |
| 101 | Alice |
| 102 | Bob |
| 103 | Charlie |

The student name is now stored once for each student.

### 🖆 Step: Separate Course Information

Create a Course table.

**Course**

| course_id | course_name |
| ---: | --- |
| 10 | Database |
| 20 | Networking |

The course name is now stored once for each course.

### 🖆 Step: Create the Enrollment Table

**Enrollment**

| student_id | course_id | grade |
| ---: | ---: | ---: |
| 101 | 10 | 90 |
| 101 | 20 | 85 |
| 102 | 10 | 88 |
| 103 | 20 | 92 |

The enrollment table contains the composite key and the attribute that depends on the complete key.

The resulting structure is:

```text
Student
-------
student_id (PK)
student_name

Course
------
course_id (PK)
course_name

Enrollment
----------
student_id (PK, FK)
course_id  (PK, FK)
grade
```

The decomposition removes the partial dependencies.

Each resulting table satisfies the relevant 2NF requirements.

# 🗁 Implementing 2NF in PostgreSQL

Create the Student table:

```sql
CREATE TABLE student (
    student_id BIGINT PRIMARY KEY,
    student_name VARCHAR(150) NOT NULL
);
```

Create the Course table:

```sql
CREATE TABLE course (
    course_id BIGINT PRIMARY KEY,
    course_name VARCHAR(150) NOT NULL
);
```

Create the Enrollment table:

```sql
CREATE TABLE enrollment (
    student_id BIGINT NOT NULL
        REFERENCES student(student_id),

    course_id BIGINT NOT NULL
        REFERENCES course(course_id),

    grade NUMERIC(5, 2),

    PRIMARY KEY (student_id, course_id)
);
```

Insert sample records:

```sql
INSERT INTO student (student_id, student_name)
VALUES
    (101, 'Alice'),
    (102, 'Bob'),
    (103, 'Charlie');

INSERT INTO course (course_id, course_name)
VALUES
    (10, 'Database'),
    (20, 'Networking');

INSERT INTO enrollment (student_id, course_id, grade)
VALUES
    (101, 10, 90),
    (101, 20, 85),
    (102, 10, 88),
    (103, 20, 92);
```

Retrieve enrollment information:

```sql
SELECT
    student.student_id,
    student.student_name,
    course.course_id,
    course.course_name,
    enrollment.grade
FROM enrollment
JOIN student
    ON enrollment.student_id = student.student_id
JOIN course
    ON enrollment.course_id = course.course_id
ORDER BY student.student_id, course.course_id;
```

The query reconstructs the combined information using relationships between the normalized tables.

# 🗁 Another Example: Order Items

Consider an order item table:

| order_id | product_id | order_date | product_name | quantity | unit_price |
| ---: | ---: | --- | --- | ---: | ---: |
| 1001 | 501 | 2026-01-10 | Laptop | 1 | 900 |
| 1001 | 502 | 2026-01-10 | Mouse | 2 | 20 |
| 1002 | 501 | 2026-01-11 | Laptop | 1 | 900 |

Assume:

* An order can contain multiple products.
* A product can appear in multiple orders.
* A product appears at most once per order.
* `order_id` and `product_id` together identify an order item.

Candidate key:

```text
(order_id, product_id)
```

Functional dependencies:

```text
order_id → order_date

product_id → product_name

(order_id, product_id) → quantity, unit_price
```

The dependencies show that `order_date` and `product_name` depend on only part of the composite key.

A suitable decomposition is:

**Order**

```text
order_id (PK)
order_date
```

**Product**

```text
product_id (PK)
product_name
```

**OrderItem**

```text
order_id (PK, FK)
product_id (PK, FK)
quantity
unit_price
```

### 🖆 Why Keep unit_price in OrderItem?

The current product price and the price charged in a historical order are different business facts.

A product's current price may change after an order is placed.

The order item should preserve the price charged at the time of purchase.

This is not an unnecessary partial dependency. Under the stated assumptions, the charged price depends on the specific order-product combination.

Normalization must preserve business meaning, not simply remove every repeated-looking value.

# 🗁 Can a Table Be in 1NF but Not 2NF?

Yes.

A table can satisfy 1NF while still containing partial dependencies.

Consider:

| student_id | course_id | student_name | grade |
| ---: | ---: | --- | ---: |
| 101 | 10 | Alice | 90 |
| 101 | 20 | Alice | 85 |
| 102 | 10 | Bob | 88 |

Each cell contains one value, and rows are identified by the composite key.

Therefore, the table can satisfy 1NF.

However:

```text
student_id → student_name
```

The student name depends only on part of the composite key.

Therefore, the table does not satisfy 2NF.

This demonstrates that 1NF and 2NF solve different problems.

# 🗁 Does Every Table Need Decomposition for 2NF?

No.

A relation with no partial dependencies can already satisfy 2NF.

For example:

**Product**

| product_id | product_name | price |
| ---: | --- | ---: |
| 501 | Laptop | 900 |
| 502 | Mouse | 20 |
| 503 | Keyboard | 50 |

Assume `product_id` is the only candidate key.

All non-prime attributes depend on the complete candidate key:

```text
product_id → product_name, price
```

There is no composite candidate key with a proper subset on which a non-prime attribute could partially depend.

Therefore, the table satisfies 2NF if it also satisfies 1NF.

**Important:** 2NF does not require splitting every table. It requires eliminating the relevant partial dependencies.

# 🗁 Important: Single-Column Candidate Keys

If every candidate key consists of only one attribute, the relation automatically satisfies 2NF once it satisfies 1NF.

A single-attribute key has no nonempty proper subset that could determine a non-prime attribute.

However, the table can still contain transitive dependencies and fail 3NF.

# 🗁 Normalization Anomalies Removed by 2NF

Consider the original enrollment table.

### 🖆 Update Anomaly

Alice's name appears in multiple enrollment records.

Changing her name requires updating every matching row.

After decomposition, the name is stored once in Student.

### 🖆 Insertion Anomaly

A new student cannot be represented in the original enrollment table without creating an enrollment record.

After decomposition, a student can be inserted independently.

### 🖆 Deletion Anomaly

Deleting a student's last enrollment could remove the only remaining record containing that student's name.

After decomposition, deleting an enrollment does not automatically delete the student record.

# 🗁 Common 2NF Mistakes

**Confusing 2NF with 1NF**

1NF addresses atomic values and repeating groups. 2NF addresses partial dependencies.

**Assuming every composite-key table violates 2NF**

A composite key does not automatically imply a violation. The relevant question is whether non-prime attributes depend on only part of a candidate key.

**Ignoring candidate keys other than the primary key**

2NF applies to every candidate key, not just the selected primary key.

**Treating all repeated values as partial dependencies**

Repeated values alone do not prove a functional dependency. Dependencies must follow from the business rules.

**Removing historical business facts**

A value such as an order item's charged price may legitimately depend on the complete order-item key, even when the product has a separate current price.

**Assuming 2NF guarantees 3NF**

A table can satisfy 2NF and still contain transitive dependencies.

# 🗁 Best Practices

* Identify all candidate keys, not only the primary key.
* Pay special attention to composite keys.
* Determine functional dependencies from actual business rules.
* Identify prime and non-prime attributes.
* Check whether non-prime attributes depend on the complete candidate key.
* Decompose tables when partial dependencies exist.
* Use primary and foreign keys to preserve relationships.
* Preserve historical facts when they represent distinct business events.
* Verify that decomposition is lossless.
* Check for transitive dependencies after achieving 2NF.

# 🗁 Practice Exercises

### 🖆 Exercise: Employee Project Assignment

Consider:

| employee_id | project_id | employee_name | project_name | hours |
| ---: | ---: | --- | --- | ---: |
| 1 | 101 | Alice | Website | 20 |
| 1 | 102 | Alice | API | 15 |
| 2 | 101 | Bob | Website | 25 |

Assume the composite candidate key is:

```text
(employee_id, project_id)
```

Determine:

* Functional dependencies.
* Partial dependencies.
* Non-prime attributes.
* Appropriate tables for a 2NF design.

### 🖆 Exercise: Order Management

Consider:

| order_id | product_id | order_date | product_name | quantity |
| ---: | ---: | --- | --- | ---: |
| 1001 | 501 | 2026-01-10 | Laptop | 1 |
| 1001 | 502 | 2026-01-10 | Mouse | 2 |
| 1002 | 501 | 2026-01-11 | Laptop | 1 |

Identify which attributes depend on:

* `order_id`.
* `product_id`.
* `(order_id, product_id)`.

Decompose the table into a 2NF structure.

### 🖆 Exercise: Design Analysis

Design a database for a university with:

* Students.
* Courses.
* Instructors.
* Student enrollments.
* Enrollment grades.

Determine the candidate keys and functional dependencies.

Identify which tables require decomposition to achieve 2NF.

# 🗁 Knowledge Check

* What is Second Normal Form?
* What is a composite key?
* What is a partial dependency?
* What is a full functional dependency?
* What are prime and non-prime attributes?
* Why does 2NF apply to every candidate key?
* Can a table satisfy 1NF but fail 2NF?
* Does every table with a composite key violate 2NF?
* Why does a table with only single-attribute candidate keys automatically satisfy 2NF when it satisfies 1NF?
* Why can an order item's historical unit price legitimately depend on a composite key?
* Can a table satisfy 2NF but fail 3NF?

# 🗁 Key Takeaways

* Second Normal Form requires 1NF and the absence of partial dependencies of non-prime attributes on candidate keys.
* A partial dependency occurs when an attribute depends on only part of a composite candidate key.
* A full functional dependency requires the complete candidate key.
* Prime attributes belong to at least one candidate key.
* Non-prime attributes do not belong to any candidate key.
* 2NF applies to every candidate key, not only the primary key.
* Tables with only single-attribute candidate keys automatically satisfy 2NF when they satisfy 1NF.
* Decomposition separates facts about independent entities and relationships.
* Historical business facts must be modeled according to their actual meaning.
* Achieving 2NF does not automatically guarantee 3NF.

# 🗁 Further Reading

* [Database Normalization — Wikipedia](https://en.wikipedia.org/wiki/Database_normalization)
* [Functional Dependency — Wikipedia](https://en.wikipedia.org/wiki/Functional_dependency)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [Database Design Basics — Microsoft Learn](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics)
