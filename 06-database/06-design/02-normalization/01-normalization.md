# Database Normalization

**Database normalization** is the process of organizing data in a relational database to reduce unnecessary duplication, improve data integrity, and make data structures easier to maintain.

Normalization divides data into logically related tables and establishes relationships between them using keys.

It helps prevent common data management problems, including:

* Data duplication.
* Inconsistent information.
* Insertion anomalies.
* Update anomalies.
* Deletion anomalies.

For example, imagine storing customer information repeatedly in every order record.

| order_id | customer_id | customer_name | customer_email | product |
| ---: | ---: | --- | --- | --- |
| 1001 | 101 | Alice | <alice@example.com> | Laptop |
| 1002 | 101 | Alice | <alice@example.com> | Mouse |
| 1003 | 102 | Bob | <bob@example.com> | Keyboard |

Alice's name and email are repeated for every order.

If Alice changes her email address, every related order record must be updated. Missing even one update creates inconsistent data.

Normalization addresses this problem by separating customer information from order information.

# 🗁 What Is Database Normalization?

Database normalization organizes relational data according to specific rules called **normal forms**.

Each normal form introduces requirements that help eliminate particular types of redundancy and dependency problems.

The commonly discussed normal forms include:

* First Normal Form (1NF).
* Second Normal Form (2NF).
* Third Normal Form (3NF).
* Boyce-Codd Normal Form (BCNF).
* Fourth Normal Form (4NF).
* Fifth Normal Form (5NF).

For most application database designs, understanding 1NF, 2NF, and 3NF provides a strong foundation.

BCNF and higher normal forms address more specialized dependency problems.

# 🗁 Why Is Normalization Important?

Normalization improves database structure in several ways.

### 🖆 Reduces Data Redundancy

Redundancy occurs when the same information is unnecessarily stored in multiple places.

Consider:

| employee_id | employee_name | department_id | department_name |
| ---: | --- | ---: | --- |
| 1 | Alice | 10 | Engineering |
| 2 | Bob | 10 | Engineering |
| 3 | Charlie | 20 | Marketing |
| 4 | David | 20 | Marketing |

The department name is repeated for every employee belonging to that department.

A normalized design separates the entities:

**Department**

| department_id | department_name |
| ---: | --- |
| 10 | Engineering |
| 20 | Marketing |

**Employee**

| employee_id | employee_name | department_id |
| ---: | --- | ---: |
| 1 | Alice | 10 |
| 2 | Bob | 10 |
| 3 | Charlie | 20 |
| 4 | David | 20 |

Department information is now stored once and referenced by employees.

### 🖆 Prevents Update Anomalies

An update anomaly occurs when the same information must be updated in multiple rows.

For example, if Engineering changes its name, every employee record containing the old department name must be updated.

In the normalized design, only one department record needs to change.

### 🖆 Prevents Insertion Anomalies

An insertion anomaly occurs when information cannot be inserted without also inserting unrelated information.

For example, if department information exists only inside employee records, a new department cannot be stored until at least one employee is assigned to it.

Separating departments into their own table allows a department to exist independently.

### 🖆 Prevents Deletion Anomalies

A deletion anomaly occurs when deleting one record unintentionally removes other information that should be preserved.

For example, if the last employee of a department is deleted and the department information exists only in the employee table, the department's information disappears too.

A separate department table prevents this problem.

# 🗁 Database Anomalies

Consider this unnormalized structure:

| student_id | student_name | course_id | course_name | instructor |
| ---: | --- | --- | --- | --- |
| 101 | Alice | 10 | Database | John |
| 101 | Alice | 20 | Networking | David |
| 102 | Bob | 10 | Database | John |

This table contains several problems.

| Anomaly | Explanation |
| --- | --- |
| Update anomaly | Changing a course name requires updating multiple rows. |
| Insertion anomaly | A course cannot be stored independently without an enrollment record. |
| Deletion anomaly | Deleting the last enrollment may remove the only stored course information. |

Normalization separates these concepts into appropriate tables.

# 🗁 Functional Dependencies

Functional dependencies are fundamental to understanding normalization.

A **functional dependency** describes a relationship in which one attribute or group of attributes determines another attribute or group of attributes.

It is represented as:

\[
X \rightarrow Y
\]

This means that the value of `X` uniquely determines the value of `Y`.

For example:

```text
student_id → student_name
```

A student's ID determines the student's name.

Another example:

```text
course_id → course_name
```

A course ID determines its course name.

Consider:

| student_id | student_name |
| ---: | --- |
| 101 | Alice |
| 102 | Bob |
| 103 | Charlie |

If each student ID identifies exactly one student, then `student_id` functionally determines `student_name`.

### 🖆 Types of Functional Dependencies

**Trivial functional dependency**

A dependency is trivial when the right-hand attributes are already included in the left-hand attributes.

Example:

\[
(student\_id, course\_id) \rightarrow student\_id
\]

**Non-trivial functional dependency**

A dependency is non-trivial when the right-hand attributes are not entirely contained in the left-hand attributes.

Example:

\[
student\_id \rightarrow student\_name
\]

**Full functional dependency**

An attribute is fully functionally dependent on a composite key when it depends on the entire key, not just part of it.

Example:

\[
(student\_id, course\_id) \rightarrow grade
\]

Neither `student_id` nor `course_id` alone determines the grade for a particular enrollment.

**Partial dependency**

A partial dependency occurs when a non-key attribute depends on only part of a composite candidate key.

Example:

\[
(student\_id, course\_id) \rightarrow student\_name
\]

But:

\[
student\_id \rightarrow student\_name
\]

The student name depends on only part of the composite key.

Partial dependencies are important when understanding Second Normal Form.

**Transitive dependency**

A transitive dependency occurs when a non-key attribute depends on another non-key attribute through a functional dependency.

Example:

\[
employee\_id \rightarrow department\_id
\]

\[
department\_id \rightarrow department\_name
\]

Therefore:

\[
employee\_id \rightarrow department\_name
\]

This dependency is relevant when understanding Third Normal Form.

# 🗁 Normal Forms Overview

Each normal form introduces additional rules for organizing data.

| Normal Form | Main Requirement |
| --- | --- |
| 1NF | Atomic attribute values and no repeating groups |
| 2NF | 1NF and no partial dependency of non-prime attributes on candidate keys |
| 3NF | 2NF and no prohibited transitive dependencies involving non-prime attributes |
| BCNF | Every non-trivial determinant must be a superkey |
| 4NF | No non-trivial multivalued dependencies unless the determinant is a superkey |
| 5NF | Every non-trivial join dependency must be implied by candidate keys |

These normal forms build upon one another.

The following documents explore 1NF, 2NF, and 3NF individually.

# 🗁 Practical Example: Normalizing a Student Database

Consider an initial student enrollment table:

| student_id | student_name | course_id | course_name | instructor |
| ---: | --- | ---: | --- | --- |
| 101 | Alice | 10 | Database | John |
| 101 | Alice | 20 | Networking | David |
| 102 | Bob | 10 | Database | John |
| 103 | Charlie | 20 | Networking | David |

Assume:

* Each student ID identifies one student.
* Each course ID identifies one course.
* Each course has one instructor.
* A student can enroll in multiple courses.
* A course can have multiple students.

The candidate key is:

```text
(student_id, course_id)
```

Relevant functional dependencies:

```text
student_id → student_name

course_id → course_name, instructor

(student_id, course_id) → enrollment information
```

The original table mixes information about three different concepts:

* Student.
* Course.
* Enrollment.

A normalized structure separates them.

**Student**

```text
student_id (PK)
student_name
```

**Course**

```text
course_id (PK)
course_name
instructor
```

**Enrollment**

```text
student_id (PK, FK)
course_id (PK, FK)
```

This design reduces repeated student and course information.

PostgreSQL implementation:

```sql
CREATE TABLE student (
    student_id BIGINT PRIMARY KEY,
    student_name VARCHAR(150) NOT NULL
);

CREATE TABLE course (
    course_id BIGINT PRIMARY KEY,
    course_name VARCHAR(150) NOT NULL,
    instructor VARCHAR(150) NOT NULL
);

CREATE TABLE enrollment (
    student_id BIGINT NOT NULL REFERENCES student(student_id),
    course_id BIGINT NOT NULL REFERENCES course(course_id),

    PRIMARY KEY (student_id, course_id)
);
```

The tables can be joined to retrieve the original information:

```sql
SELECT
    student.student_id,
    student.student_name,
    course.course_id,
    course.course_name,
    course.instructor
FROM enrollment
JOIN student
    ON enrollment.student_id = student.student_id
JOIN course
    ON enrollment.course_id = course.course_id;
```

Normalization does not mean losing the ability to retrieve combined information. It means storing information in appropriate places and reconstructing related data through relationships.

# 🗁 Normalization and Database Design

Normalization should be considered during the conceptual and logical database design stages.

A practical workflow:

* Identify entities.
* Identify attributes.
* Define candidate keys.
* Determine functional dependencies.
* Identify repeating groups and multivalued attributes.
* Analyze partial dependencies.
* Analyze transitive dependencies.
* Decompose tables where necessary.
* Define primary and foreign keys.
* Verify that the decomposition preserves information and important dependencies.

### 🖆 Lossless Decomposition

A decomposition is **lossless** when joining the decomposed tables reconstructs exactly the original relation without introducing spurious rows or losing information.

For example, separating students and courses from enrollments should preserve the original student-course associations.

A poorly designed decomposition can produce incorrect combinations when tables are joined again.

### 🖆 Dependency Preservation

A decomposition is dependency-preserving when the original functional dependencies can be enforced by checking the decomposed relations without needing to join them.

This matters because database constraints should remain practical to enforce.

Lossless decomposition and dependency preservation are important properties when evaluating a normalized schema.

# 🗁 Normalization vs. Denormalization

Normalization and denormalization are complementary database design techniques.

| Aspect | Normalization | Denormalization |
| --- | --- | --- |
| Main goal | Reduce redundancy | Optimize selected read patterns |
| Data duplication | Minimized where appropriate | Intentionally introduced |
| Data consistency | Easier to maintain centrally | Requires synchronization |
| Read queries | May require more joins | Can require fewer joins |
| Write operations | Often simpler for independent facts | May require multiple updates |
| Common use | Transactional databases | Read-heavy workloads and reporting |

### 🖆 When to Normalize

Normalization is particularly useful when:

* Data changes frequently.
* Consistency is important.
* Multiple records share the same information.
* Relationships need clear ownership.
* The application performs many inserts and updates.
* Business rules require reliable constraints.

### 🖆 When to Consider Denormalization

Denormalization may be useful when:

* Read performance is a demonstrated bottleneck.
* Frequently executed queries require expensive joins.
* Reporting workloads need precomputed results.
* Data is intentionally stored as a historical snapshot.
* A read model is maintained separately from the transactional model.

Denormalization should be driven by measured requirements rather than assumptions that fewer joins always mean better performance.

# 🗁 Common Normalization Mistakes

**Assuming normalization means creating as many tables as possible**

Normalization is about dependencies and data correctness, not maximizing table count.

**Ignoring functional dependencies**

Without understanding which attributes determine other attributes, it is difficult to identify partial and transitive dependencies correctly.

**Treating every repeated value as a normalization problem**

Repeated values can be legitimate. For example, a product may appear in multiple order items. The important question is whether the repetition violates the intended dependencies.

**Confusing normalization with indexing**

Normalization organizes data logically. Indexing improves data access performance. They solve different problems.

**Assuming normalized databases never duplicate data**

Some duplication is legitimate, such as storing the unit price charged on an order item even when the product has a current price.

**Denormalizing too early**

Premature denormalization introduces synchronization complexity without proven performance benefits.

**Ignoring lossless decomposition**

Breaking tables apart without considering their relationships can produce incorrect results when joined.

# 🗁 Best Practices

* Identify candidate keys before applying normal forms.
* Understand functional dependencies.
* Normalize transactional data to an appropriate level.
* Separate independent entities into their own tables.
* Use primary and foreign keys to preserve relationships.
* Avoid storing the same independently maintained fact in multiple places.
* Preserve historical values when business requirements demand them.
* Verify lossless decomposition.
* Consider dependency preservation.
* Use denormalization only when justified by workload measurements.
* Review schema design as business requirements evolve.

# 🗁 Practice Exercises

### 🖆 Exercise: Employee Management

Consider this table:

| employee_id | employee_name | department_id | department_name |
| ---: | --- | ---: | --- |
| 1 | Alice | 10 | Engineering |
| 2 | Bob | 10 | Engineering |
| 3 | Charlie | 20 | Marketing |

Identify:

* The candidate key.
* Functional dependencies.
* Repeated information.
* Potential update anomalies.
* Appropriate normalized tables.

### 🖆 Exercise: Student Enrollment

Consider:

| student_id | student_name | course_id | course_name | grade |
| ---: | --- | ---: | --- | --- |
| 101 | Alice | 10 | Database | 90 |
| 101 | Alice | 20 | Networking | 85 |
| 102 | Bob | 10 | Database | 88 |

Assume the composite key is `(student_id, course_id)`.

Identify:

* Partial dependencies.
* Full functional dependencies.
* Which attributes belong in Student, Course, and Enrollment.
* How to decompose the table without losing enrollment information.

### 🖆 Exercise: Database Design Analysis

Design a database for an online store with:

* Customers.
* Products.
* Categories.
* Orders.
* Order items.
* Payments.

Determine the functional dependencies for each entity and explain where repeated information should be separated.

# 🗁 Knowledge Check

* What is database normalization?
* Why is normalization important?
* What are insertion, update, and deletion anomalies?
* What is a functional dependency?
* What is a candidate key?
* What is a partial dependency?
* What is a transitive dependency?
* What is the difference between lossless decomposition and dependency preservation?
* What is the difference between normalization and denormalization?
* Why should denormalization be based on measured performance requirements?

# 🗁 Key Takeaways

* Normalization organizes relational data to reduce unnecessary redundancy and prevent anomalies.
* Functional dependencies describe how attributes determine other attributes.
* Candidate keys are essential for identifying dependencies and applying normal forms.
* First Normal Form addresses atomic values and repeating groups.
* Second Normal Form eliminates partial dependencies of non-prime attributes on candidate keys.
* Third Normal Form addresses transitive dependency problems involving non-prime attributes.
* Lossless decomposition ensures that normalized tables can reconstruct the original information correctly.
* Dependency preservation helps maintain constraints without unnecessary joins.
* Denormalization can improve selected read workloads but introduces consistency responsibilities.

# 🗁 Further Reading

* [PostgreSQL Documentation — Database Design](https://www.postgresql.org/docs/current/ddl.html)
* [Database Normalization — Wikipedia](https://en.wikipedia.org/wiki/Database_normalization)
* [Database Design Basics — Microsoft Learn](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics)
* [Functional Dependency — Wikipedia](https://en.wikipedia.org/wiki/Functional_dependency)
