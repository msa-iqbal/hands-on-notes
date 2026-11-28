# Third Normal Form (3NF)

**Third Normal Form (3NF)** is a database normalization level that reduces redundancy caused by inappropriate dependencies between non-key attributes.

A relation satisfies 3NF when:

* It satisfies Second Normal Form (2NF).
* It contains no transitive dependency of non-prime attributes on candidate keys.

The formal definition is slightly more precise:

A relation is in 3NF if, for every non-trivial functional dependency:

```text
X → A
```

at least one of the following conditions holds:

* `X` is a superkey.
* `A` is a prime attribute.

This formal definition matters because 3NF permits certain dependencies that a stricter normal form, Boyce-Codd Normal Form (BCNF), does not.

# 🗁 Understanding Transitive Dependency

A **transitive dependency** occurs when an attribute depends on a candidate key through another non-key attribute.

Consider:

```text
employee_id → department_id

department_id → department_name
```

These dependencies imply:

```text
employee_id → department_name
```

The employee's department name is determined indirectly through `department_id`.

The dependency chain is:

```text
employee_id
     |
     v
department_id
     |
     v
department_name
```

Here:

* `employee_id` identifies an employee.
* `department_id` identifies a department.
* `department_name` describes that department.

If department information is stored repeatedly in employee records, updating a department name may require changing multiple rows.

3NF addresses this type of redundancy.

# 🗁 Example: Employee and Department

Consider the following table:

**Employee**

| employee_id | employee_name | department_id | department_name |
| ---: | --- | ---: | --- |
| 101 | Alice | 10 | Engineering |
| 102 | Bob | 20 | Marketing |
| 103 | Charlie | 10 | Engineering |
| 104 | David | 30 | Finance |

Assume:

* Each employee belongs to one department.
* Each department has a unique identifier.
* A department has one name.

The candidate key is:

```text
employee_id
```

Functional dependencies:

```text
employee_id → employee_name

employee_id → department_id

department_id → department_name
```

Therefore:

```text
employee_id → department_id → department_name
```

The department name depends on the employee identifier through the department identifier.

This creates a transitive dependency.

The employee table can satisfy 2NF because its candidate key contains only one attribute, but it does not satisfy 3NF under these assumptions.

# 🗁 Converting a Table to 3NF

The solution is to separate department information from employee information.

### 🖆 Create the Department Table

**Department**

| department_id | department_name |
| ---: | --- |
| 10 | Engineering |
| 20 | Marketing |
| 30 | Finance |

Each department is stored once.

### 🖆 Create the Employee Table

**Employee**

| employee_id | employee_name | department_id |
| ---: | --- | ---: |
| 101 | Alice | 10 |
| 102 | Bob | 20 |
| 103 | Charlie | 10 |
| 104 | David | 30 |

The employee table references the department table through `department_id`.

The resulting structure is:

```text
Department
----------
department_id (PK)
department_name

Employee
--------
employee_id (PK)
employee_name
department_id (FK)
```

The functional dependencies are now:

```text
employee_id → employee_name, department_id

department_id → department_name
```

Each table stores facts about its own entity.

The transitive dependency has been removed from the Employee relation.

# 🗁 Implementing 3NF in PostgreSQL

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

Insert departments:

```sql
INSERT INTO department (department_name)
VALUES
    ('Engineering'),
    ('Marketing'),
    ('Finance');
```

Insert employees:

```sql
INSERT INTO employee (
    employee_name,
    department_id
)
VALUES
    ('Alice', 1),
    ('Bob', 2),
    ('Charlie', 1),
    ('David', 3);
```

Retrieve employees with their department information:

```sql
SELECT
    employee.employee_id,
    employee.employee_name,
    department.department_id,
    department.department_name
FROM employee
LEFT JOIN department
    ON employee.department_id = department.department_id
ORDER BY employee.employee_id;
```

The `LEFT JOIN` preserves employees who do not currently belong to a department.

# 🗁 Another Example: Student and University

Consider:

| student_id | student_name | university_id | university_name |
| ---: | --- | ---: | --- |
| 1 | Alice | 100 | North University |
| 2 | Bob | 200 | Central University |
| 3 | Charlie | 100 | North University |

Assume each student belongs to one university and each university has one unique identifier.

Functional dependencies:

```text
student_id → student_name

student_id → university_id

university_id → university_name
```

The university name depends on the student through the university identifier.

A normalized design separates the entities.

**University**

```text
university_id (PK)
university_name
```

**Student**

```text
student_id (PK)
student_name
university_id (FK)
```

This prevents university details from being repeated across student records.

# 🗁 Understanding the Formal 3NF Definition

The simplified explanation of 3NF is useful, but the formal definition is necessary for complex schemas.

For every non-trivial functional dependency:

```text
X → A
```

the relation satisfies 3NF if:

* `X` is a superkey, or
* `A` is a prime attribute.

A **superkey** is an attribute set that uniquely identifies every row.

A **prime attribute** is an attribute that belongs to at least one candidate key.

A **non-trivial functional dependency** means the dependent attribute is not already included in the determinant.

For example:

```text
employee_id → employee_name
```

is non-trivial when `employee_name` is not part of `employee_id`.

### 🖆 Why Does 3NF Allow Prime Attributes?

Consider a relation:

```text
R(A, B, C)
```

with candidate keys:

```text
(A, B)

(A, C)
```

All three attributes are prime because each belongs to at least one candidate key.

Suppose the relation has this functional dependency:

```text
B → C
```

`B` is not a superkey, but `C` is prime.

Therefore, this dependency satisfies the formal 3NF condition.

This is an important distinction between 3NF and BCNF.

# 🗁 2NF vs 3NF

| Aspect | 2NF | 3NF |
| --- | --- | --- |
| Requirement | Must satisfy 1NF | Must satisfy 2NF |
| Main concern | Partial dependencies | Transitive and other disallowed dependencies |
| Key dependency | Non-prime attributes must depend on the entire candidate key | Every non-trivial FD must have a superkey determinant or prime dependent attribute |
| Typical issue | Attribute depends on part of a composite key | Non-key attribute determines another non-prime attribute |
| Main benefit | Removes partial dependency redundancy | Reduces redundancy caused by indirect dependencies |

### 🖆 Example Comparison

**2NF violation:**

```text
(student_id, course_id) → grade

student_id → student_name
```

The student name depends on only part of a composite key.

**3NF violation:**

```text
employee_id → department_id

department_id → department_name
```

The department name depends on the employee identifier through another non-key attribute.

These are different types of functional dependency problems.

# 🗁 Understanding BCNF

**Boyce-Codd Normal Form (BCNF)** is a stronger normal form than 3NF.

A relation is in BCNF when, for every non-trivial functional dependency:

```text
X → A
```

`X` must be a superkey.

Unlike 3NF, BCNF does not provide an exception for a prime attribute on the right-hand side.

### 🖆 3NF vs BCNF

| Aspect | 3NF | BCNF |
| --- | --- | --- |
| Determinant | Superkey or prime dependent attribute | Must be a superkey |
| Strictness | Less restrictive | More restrictive |
| Prime attribute exception | Allowed | Not allowed |
| Dependency preservation | A suitable 3NF decomposition can preserve dependencies | A BCNF decomposition may not preserve every dependency |

BCNF is useful when a relation still contains redundancy even though it satisfies 3NF.

For this curriculum, the key distinction is that 3NF permits certain dependencies involving prime attributes, while BCNF requires every determinant to be a superkey.

# 🗁 Lossless Decomposition

When decomposing a relation into smaller relations, the original information should be reconstructable without introducing incorrect combinations of rows.

This property is called **lossless decomposition**.

For the employee example:

```text
Employee(employee_id, employee_name, department_id, department_name)
```

Decompose into:

```text
Employee(employee_id, employee_name, department_id)

Department(department_id, department_name)
```

The shared attribute is:

```text
department_id
```

Because `department_id` uniquely identifies a department, joining the two relations reconstructs the original employee-department information without generating spurious rows.

Example:

```sql
SELECT
    employee.employee_id,
    employee.employee_name,
    department.department_id,
    department.department_name
FROM employee
JOIN department
    ON employee.department_id = department.department_id;
```

# 🗁 Dependency Preservation

A decomposition is **dependency preserving** when the original functional dependencies can be enforced by checking the decomposed relations individually, without requiring joins.

For example:

```text
employee_id → employee_name, department_id

department_id → department_name
```

After decomposition:

* The Employee table enforces the employee-related dependency.
* The Department table enforces the department-related dependency.

Both dependencies remain directly enforceable in their respective relations.

Losslessness and dependency preservation are separate properties. A good normalization design should consider both.

# 🗁 Common 3NF Mistakes

**Confusing 2NF and 3NF**

2NF addresses partial dependencies. 3NF addresses dependencies that violate its formal rule, commonly explained through transitive dependencies.

**Assuming every repeated value is a 3NF violation**

Repeated values may be perfectly valid. The important issue is the functional dependency between attributes.

**Ignoring candidate keys**

3NF considers all candidate keys and prime attributes, not only the declared primary key.

**Assuming every non-key determinant violates 3NF**

A non-superkey determinant can still satisfy 3NF when the dependent attribute is prime.

**Confusing foreign keys with normalization**

Adding a foreign key helps enforce referential integrity, but a foreign key alone does not prove that a relation satisfies 3NF.

**Assuming 3NF eliminates every form of redundancy**

Some redundancy can remain in a 3NF relation. BCNF addresses certain remaining cases.

**Over-normalizing without understanding business rules**

The correct functional dependencies come from the actual domain. They cannot be determined reliably from column names alone.

# 🗁 Best Practices

* Identify all candidate keys before analyzing dependencies.
* Determine prime and non-prime attributes.
* Document functional dependencies explicitly.
* Look for non-key attributes that determine other non-prime attributes.
* Separate independent entities into their own relations.
* Use primary keys and foreign keys to connect related entities.
* Preserve business rules with appropriate constraints.
* Verify that decomposition is lossless.
* Check whether dependencies remain enforceable after decomposition.
* Consider BCNF when a relation still contains problematic redundancy.
* Validate the design with realistic data and queries.

# 🗁 Practice Exercises

### 🖆 Exercise: Employee and Department

Consider:

| employee_id | employee_name | department_id | department_name |
| ---: | --- | ---: | --- |
| 101 | Alice | 10 | Engineering |
| 102 | Bob | 20 | Marketing |
| 103 | Charlie | 10 | Engineering |

Assume each employee belongs to one department.

Determine:

* Candidate key.
* Functional dependencies.
* Transitive dependencies.
* Whether the table satisfies 2NF.
* Why the table violates 3NF.
* How to decompose the table.

### 🖆 Exercise: Product and Category

Consider:

| product_id | product_name | category_id | category_name |
| ---: | --- | ---: | --- |
| 501 | Laptop | 10 | Electronics |
| 502 | Mouse | 10 | Electronics |
| 503 | Chair | 20 | Furniture |

Assume every product belongs to one category and each category has one name.

Identify the functional dependencies and design a 3NF structure.

### 🖆 Exercise: University Database

Design a university database containing:

* Students.
* Departments.
* Courses.
* Instructors.
* Enrollments.

Define the candidate keys and functional dependencies.

Identify possible transitive dependencies and decompose the relations into 3NF.

# 🗁 Knowledge Check

* What is Third Normal Form?
* What is a transitive dependency?
* How does a transitive dependency differ from a partial dependency?
* What is a prime attribute?
* What is a superkey?
* What are the two conditions in the formal 3NF definition?
* Can a relation satisfy 2NF but fail 3NF?
* Can a non-superkey determine an attribute without violating 3NF?
* What is the difference between 3NF and BCNF?
* What is lossless decomposition?
* What is dependency preservation?
* Does adding a foreign key automatically guarantee 3NF?

# 🗁 Key Takeaways

* Third Normal Form builds on 2NF.
* It reduces redundancy caused by functional dependencies that violate the 3NF conditions.
* Transitive dependencies commonly occur when one non-key attribute determines another non-key attribute.
* The formal 3NF definition considers every non-trivial functional dependency.
* A dependency satisfies 3NF when its determinant is a superkey or its dependent attribute is prime.
* 3NF is less restrictive than BCNF.
* Decomposition should preserve information and, where possible, functional dependencies.
* Primary keys and foreign keys help represent relationships between normalized entities.
* Correct normalization depends on accurate business rules and functional dependencies.

# 🗁 Further Reading

* [Database Normalization — Wikipedia](https://en.wikipedia.org/wiki/Database_normalization)
* [Third Normal Form — Wikipedia](https://en.wikipedia.org/wiki/Third_normal_form)
* [Boyce-Codd Normal Form — Wikipedia](https://en.wikipedia.org/wiki/Boyce%E2%80%93Codd_normal_form)
* [Functional Dependency — Wikipedia](https://en.wikipedia.org/wiki/Functional_dependency)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
