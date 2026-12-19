# Many-to-Many Relationships

A many-to-many (M:N) relationship occurs when multiple records in one entity can be associated with multiple records in another entity.

For example:

* A student can enroll in multiple courses.
* A course can have multiple students.
* Each student-course association represents an enrollment.

In a relational database, this relationship is implemented using a **junction table**, also known as a bridge table or associative table.

### 🖆 Real-World Examples

| Entity A | Entity B | Relationship |
| --- | --- | --- |
| Students | Courses | Students enroll in courses |
| Users | Roles | Users have multiple roles |
| Products | Categories | Products belong to multiple categories |
| Posts | Tags | Posts can have multiple tags |
| Authors | Books | Authors can write multiple books |
| Employees | Projects | Employees work on multiple projects |

# 🗁 Understanding Many-to-Many Relationships

Consider two entities:

* `students`
* `courses`

A student can enroll in several courses, and each course can contain several students.

A direct foreign key in either table cannot represent this relationship correctly.

For example, adding `course_id` to the `students` table would allow each student to reference only one course. Similarly, adding `student_id` to the `courses` table would allow each course to reference only one student.

Storing multiple IDs in a single column is also not a proper relational solution.

The solution is to introduce a third table called `enrollments`.

### 🖆 Relationship Diagram

```text
┌──────────────────┐
│     students     │
├──────────────────┤
│ PK id            │
│    name          │
│    email         │
└────────┬─────────┘
         │
         │ 1
         │
         │ N
┌────────▼─────────┐
│    enrollments   │
├──────────────────┤
│ PK, FK student_id│
│ PK, FK course_id │
│    enrolled_at   │
│    grade         │
└────────┬─────────┘
         │
         │ N
         │
         │ 1
┌────────▼─────────┐
│      courses     │
├──────────────────┤
│ PK id            │
│    title         │
│    description   │
└──────────────────┘
```

The resulting structure contains two one-to-many relationships:

* One student can have many enrollment records.
* One course can have many enrollment records.

Together, these relationships represent a many-to-many relationship between students and courses.

# 🗁 Junction Table

A junction table connects two entities through foreign keys.

For a students-courses relationship, the junction table contains:

| Column | Purpose |
| --- | --- |
| `student_id` | References a student |
| `course_id` | References a course |
| `enrolled_at` | Records the enrollment date |
| `grade` | Stores the student's grade |

The two foreign keys identify the records being associated.

### 🖆 Example Data

**students**

| id | name |
| --- | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

**courses**

| id | title |
| --- | --- |
| 101 | Database Design |
| 102 | Web Development |
| 103 | Networking |

**enrollments**

| student_id | course_id | grade |
| --- | --- | --- |
| 1 | 101 | A |
| 1 | 102 | B |
| 2 | 101 | A |
| 2 | 103 | B |
| 3 | 102 | A |

From this data:

* Alice is enrolled in Database Design and Web Development.
* Bob is enrolled in Database Design and Networking.
* Charlie is enrolled in Web Development.
* Database Design has Alice and Bob.
* Web Development has Alice and Charlie.

The junction table stores each association as a separate row.

# 🗁 Creating a Many-to-Many Relationship in PostgreSQL

Let's create the three tables.

### 🖆 Creating the Students Table

```sql
CREATE TABLE students (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

### 🖆 Creating the Courses Table

```sql
CREATE TABLE courses (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    description TEXT
);
```

### 🖆 Creating the Enrollments Junction Table

```sql
CREATE TABLE enrollments (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,

    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    grade VARCHAR(2),

    PRIMARY KEY (student_id, course_id),

    CONSTRAINT fk_enrollments_student
        FOREIGN KEY (student_id)
        REFERENCES students(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_enrollments_course
        FOREIGN KEY (course_id)
        REFERENCES courses(id)
        ON DELETE CASCADE
);
```

The `enrollments` table contains two foreign keys:

* `student_id` references `students.id`.
* `course_id` references `courses.id`.

Its composite primary key prevents the same student from enrolling in the same course more than once.

The `ON DELETE CASCADE` actions automatically remove related enrollment records when a student or course is deleted.

This is appropriate when enrollment records have no independent retention requirement. If historical enrollment records must be retained, consider soft deletion, archival, or another lifecycle strategy.

# 🗁 Composite Primary Key vs Surrogate Primary Key

There are two common ways to identify records in a junction table.

### 🖆 Composite Primary Key

A composite primary key combines the two foreign keys.

```sql
CREATE TABLE enrollments (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,

    enrolled_at TIMESTAMPTZ DEFAULT NOW(),

    PRIMARY KEY (student_id, course_id),

    FOREIGN KEY (student_id)
        REFERENCES students(id),

    FOREIGN KEY (course_id)
        REFERENCES courses(id)
);
```

The combination of `student_id` and `course_id` uniquely identifies an enrollment.

For example:

| student_id | course_id |
| --- | --- |
| 1 | 101 |
| 1 | 102 |
| 2 | 101 |

The following combination cannot be inserted twice:

```text
(1, 101)
```

**Advantages:**

* Naturally represents the relationship.
* Prevents duplicate associations.
* Does not require an additional identifier.
* Enforces relationship uniqueness directly.

**Disadvantages:**

* Other tables referencing an enrollment must use both columns.
* ORMs and APIs may require additional handling for composite identifiers.
* Changing either key changes the identity of the junction record.

### 🖆 Surrogate Primary Key

A surrogate primary key introduces a separate identifier.

```sql
CREATE TABLE enrollments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,

    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    grade VARCHAR(2),

    CONSTRAINT uq_student_course
        UNIQUE (student_id, course_id),

    FOREIGN KEY (student_id)
        REFERENCES students(id),

    FOREIGN KEY (course_id)
        REFERENCES courses(id)
);
```

Here:

* `id` uniquely identifies the enrollment record.
* `UNIQUE (student_id, course_id)` prevents duplicate student-course associations.

The unique constraint is still necessary. A surrogate ID alone would allow duplicate relationships.

**Advantages:**

* Provides a simple identifier for APIs and other referencing tables.
* Makes it easier for other entities to reference an enrollment.
* Can be useful when the association has an independent lifecycle.

**Disadvantages:**

* Introduces an additional column.
* Requires a separate uniqueness constraint for the relationship.
* Adds an identifier that may not have independent business meaning.

### 🖆 Choosing the Appropriate Approach

| Situation | Recommended approach |
| --- | --- |
| Simple junction table | Composite primary key |
| Association needs independent references | Surrogate primary key |
| Other tables reference the association | Often surrogate primary key |
| Relationship must be unique | Composite PK or unique constraint |
| Association has substantial business behavior | Consider modeling it as an independent entity |

Both approaches are valid. Choose based on the association's identity, lifecycle, and application requirements.

# 🗁 Relationship Attributes

A junction table does not always contain only foreign keys.

Sometimes, the relationship itself has additional information.

For example, a student's enrollment has its own properties:

* Enrollment date
* Grade
* Enrollment status
* Completion date
* Payment status

These attributes describe the relationship between a student and a course, not either entity independently.

```sql
CREATE TABLE enrollments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,

    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMPTZ,

    grade VARCHAR(2),

    status VARCHAR(20) NOT NULL DEFAULT 'active',

    CONSTRAINT uq_student_course
        UNIQUE (student_id, course_id),

    CONSTRAINT chk_enrollment_status
        CHECK (
            status IN ('active', 'completed', 'cancelled')
        ),

    FOREIGN KEY (student_id)
        REFERENCES students(id)
        ON DELETE CASCADE,

    FOREIGN KEY (course_id)
        REFERENCES courses(id)
        ON DELETE CASCADE
);
```

The junction table is now an **associative entity** because it represents a relationship with its own attributes and business rules.

This distinction becomes important as an application grows.

For example, an enrollment may eventually have payments, certificates, attendance records, and examination results. Other tables may reference the enrollment itself.

# 🗁 Inserting Many-to-Many Records

First, insert students.

```sql
INSERT INTO students (name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com');
```

Insert courses.

```sql
INSERT INTO courses (title, description)
VALUES
    ('Database Design', 'Learn relational database design'),
    ('Web Development', 'Learn modern web development'),
    ('Networking', 'Learn computer networking');
```

Insert enrollment relationships.

```sql
INSERT INTO enrollments (student_id, course_id, grade)
VALUES
    (1, 1, 'A'),
    (1, 2, 'B'),
    (2, 1, 'A'),
    (2, 3, 'B'),
    (3, 2, 'A');
```

Each inserted row creates one relationship between a student and a course.

When using generated IDs in real applications, retrieve the actual IDs from the database rather than assuming they start at a particular value.

### 🖆 Preventing Duplicate Relationships

With a composite primary key, trying to insert the same pair twice violates the primary key constraint.

```sql
INSERT INTO enrollments (student_id, course_id)
VALUES (1, 1);
```

If the table uses a surrogate ID and a unique constraint, the same duplicate is rejected by the unique constraint instead.

You can also use PostgreSQL's `ON CONFLICT` syntax:

```sql
INSERT INTO enrollments (student_id, course_id)
VALUES (1, 1)
ON CONFLICT (student_id, course_id)
DO NOTHING;
```

This avoids inserting an association that already exists.

If an existing relationship should be updated instead, use `DO UPDATE` with an appropriate update policy.

# 🗁 Querying Many-to-Many Relationships

To retrieve useful information, join the two entity tables through the junction table.

### 🖆 Retrieve All Courses for a Student

```sql
SELECT
    s.name AS student_name,
    c.title AS course_title,
    e.enrolled_at,
    e.grade
FROM students AS s
JOIN enrollments AS e
    ON e.student_id = s.id
JOIN courses AS c
    ON c.id = e.course_id
WHERE s.id = 1;
```

This returns all courses associated with Alice.

### 🖆 Retrieve All Students in a Course

```sql
SELECT
    c.title AS course_title,
    s.name AS student_name,
    e.grade
FROM courses AS c
JOIN enrollments AS e
    ON e.course_id = c.id
JOIN students AS s
    ON s.id = e.student_id
WHERE c.id = 1;
```

This retrieves all students enrolled in Database Design.

### 🖆 Retrieve All Students and Their Courses

```sql
SELECT
    s.id AS student_id,
    s.name AS student_name,
    c.title AS course_title
FROM students AS s
JOIN enrollments AS e
    ON e.student_id = s.id
JOIN courses AS c
    ON c.id = e.course_id
ORDER BY s.name, c.title;
```

### 🖆 Include Students Without Enrollments

Use `LEFT JOIN` when students without any enrollment should also appear.

```sql
SELECT
    s.id,
    s.name,
    c.title AS course_title
FROM students AS s
LEFT JOIN enrollments AS e
    ON e.student_id = s.id
LEFT JOIN courses AS c
    ON c.id = e.course_id
ORDER BY s.name;
```

Students without courses appear with `NULL` in the course columns.

### 🖆 Count Students Enrolled in Each Course

```sql
SELECT
    c.id,
    c.title,
    COUNT(e.student_id) AS total_students
FROM courses AS c
LEFT JOIN enrollments AS e
    ON e.course_id = c.id
GROUP BY c.id, c.title
ORDER BY total_students DESC;
```

`COUNT(e.student_id)` returns zero for a course without enrollments.

Using `COUNT(*)` here would count the preserved course row even when no enrollment exists.

### 🖆 Find Students Enrolled in Both of Two Courses

Suppose we want students enrolled in courses with IDs `1` and `2`.

```sql
SELECT
    s.id,
    s.name
FROM students AS s
JOIN enrollments AS e
    ON e.student_id = s.id
WHERE e.course_id IN (1, 2)
GROUP BY s.id, s.name
HAVING COUNT(DISTINCT e.course_id) = 2;
```

The `HAVING` condition ensures that each returned student has both course relationships.

### 🖆 Check Whether a Relationship Exists

Use `EXISTS` when you only need to determine whether a relationship is present.

```sql
SELECT
    s.id,
    s.name
FROM students AS s
WHERE EXISTS (
    SELECT 1
    FROM enrollments AS e
    WHERE e.student_id = s.id
      AND e.course_id = 1
);
```

This returns students enrolled in course `1`.

`EXISTS` expresses an existence check without requiring the application to retrieve every matching enrollment row.

# 🗁 Updating and Deleting Relationships

A relationship can be managed independently of its two entities.

### 🖆 Add a Relationship

Enroll a student in a course:

```sql
INSERT INTO enrollments (student_id, course_id)
VALUES (2, 2);
```

### 🖆 Update Relationship Attributes

Change a student's grade:

```sql
UPDATE enrollments
SET grade = 'A'
WHERE student_id = 1
  AND course_id = 2;
```

### 🖆 Remove a Relationship

Remove an enrollment without deleting the student or course:

```sql
DELETE FROM enrollments
WHERE student_id = 1
  AND course_id = 2;
```

Deleting a junction record removes only the association.

The student and course remain in their respective tables.

### 🖆 Delete an Entity

```sql
DELETE FROM students
WHERE id = 1;
```

If the foreign key uses `ON DELETE CASCADE`, the associated enrollment records are deleted automatically.

Choose referential actions according to the data's lifecycle and retention requirements.

# 🗁 Indexing Junction Tables

Indexes are important because junction tables are frequently queried from both directions.

Consider this composite primary key:

```sql
PRIMARY KEY (student_id, course_id)
```

In PostgreSQL, this creates a unique B-tree index on:

```text
(student_id, course_id)
```

This index is useful for queries that begin with `student_id`, such as retrieving all courses for a student.

However, it is not equally efficient for queries that filter only by `course_id`.

Create a reverse index when course-to-student lookups are common:

```sql
CREATE INDEX idx_enrollments_course_student
ON enrollments (course_id, student_id);
```

Now both access patterns have suitable indexes:

| Query pattern | Suitable index |
| --- | --- |
| Find courses for a student | `(student_id, course_id)` |
| Find students for a course | `(course_id, student_id)` |
| Check whether a specific pair exists | `(student_id, course_id)` |

PostgreSQL does not automatically create indexes on referencing foreign-key columns. The primary key index covers lookups beginning with `student_id`, but the reverse index is useful for `course_id` lookups.

Do not add indexes blindly. Consider actual query patterns, table size, write overhead, and query plans.

# 🗁 Common Design Mistakes

### 🖆 Storing Multiple IDs in One Column

Avoid storing values like:

```text
course_ids = "1,2,3,4"
```

This makes filtering, joining, validation, and updating relationships difficult.

It also prevents ordinary foreign-key constraints from validating each individual ID.

Use a junction table instead.

### 🖆 Making One Foreign Key Unique

Consider:

```sql
CREATE TABLE enrollments (
    student_id BIGINT UNIQUE,
    course_id BIGINT
);
```

Making `student_id` unique restricts each student to only one enrollment.

That changes the relationship into a one-to-many structure rather than many-to-many.

Neither foreign key should be individually unique when multiple associations are allowed.

### 🖆 Forgetting Relationship Uniqueness

Without a composite primary key or a suitable unique constraint, duplicate associations may be inserted.

For example:

| student_id | course_id |
| --- | --- |
| 1 | 101 |
| 1 | 101 |
| 1 | 101 |

This may cause incorrect counts, duplicate query results, and inconsistent application behavior.

Enforce uniqueness at the database level.

### 🖆 Placing Relationship Attributes in the Wrong Table

A student's grade in a course belongs to the enrollment relationship.

It should not be stored directly in `students` because one student can have different grades in different courses.

It should not be stored directly in `courses` because each student may have a different grade.

Place relationship-specific attributes in the junction table.

### 🖆 Ignoring Reverse Query Performance

A composite index on `(student_id, course_id)` does not replace an index on `(course_id, student_id)` for every query pattern.

Design indexes according to how the relationship is accessed.

### 🖆 Deleting Historical Relationships Carelessly

Cascade deletion may be convenient, but it can remove records needed for audits, reporting, or historical records.

If the association has retention requirements, consider soft deletion, archival, or a separate historical record model.

# 🗁 Many-to-Many Relationships in MongoDB

MongoDB is a document database, so many-to-many relationships can be represented differently from relational databases.

Two common approaches are arrays of references and separate association collections.

### 🖆 Using Arrays of References

A student document may contain course IDs:

```json
{
  "_id": 1,
  "name": "Alice",
  "course_ids": [101, 102]
}
```

A course document may contain student IDs:

```json
{
  "_id": 101,
  "title": "Database Design",
  "student_ids": [1, 2]
}
```

This approach can work for relatively small, manageable relationships.

However, maintaining both arrays introduces synchronization concerns. Updating one side without updating the other can produce inconsistent data.

MongoDB does not enforce cross-collection foreign-key integrity.

### 🖆 Using a Separate Association Collection

For larger or more complex relationships, create a dedicated collection:

```json
{
  "_id": 1001,
  "student_id": 1,
  "course_id": 101,
  "enrolled_at": "2026-11-24T09:00:00Z",
  "grade": "A",
  "status": "active"
}
```

Create a unique compound index:

```javascript
db.enrollments.createIndex(
  { student_id: 1, course_id: 1 },
  { unique: true }
);
```

This approach resembles a relational junction table.

It is useful when:

* Relationships can grow significantly.
* Relationship records have their own attributes.
* Relationships need independent queries.
* The association has its own lifecycle.

### 🖆 Choosing a MongoDB Modeling Approach

| Requirement | Possible approach |
| --- | --- |
| Small, bounded relationship | Embedded arrays or references |
| Large or unbounded relationship | Separate association collection |
| Relationship has additional attributes | Separate association collection |
| Both directions are queried frequently | Carefully indexed references or association collection |
| Cross-collection consistency is required | Application logic and, where necessary, transactions |

MongoDB provides `$lookup` for joining collections in aggregation pipelines. It does not provide automatic relational foreign-key enforcement.

# 🗁 Many-to-Many vs One-to-Many

| Feature | One-to-Many | Many-to-Many |
| --- | --- | --- |
| Relationship | One parent to many children | Many records on both sides |
| Foreign key | Stored on the many side | Stored in a junction table |
| Junction table | Not normally required | Required in a relational implementation |
| Example | Department → Employees | Students ↔ Courses |
| Relationship attributes | May belong to child | Often belong to junction table |
| Duplicate association prevention | Depends on constraints | Composite PK or unique constraint |

A many-to-many relationship is structurally implemented using two one-to-many relationships connected through a junction table.

# 🗁 Practical Exercises

### 🖆 Exercise: Users and Roles

Design a database where:

* A user can have multiple roles.
* A role can be assigned to multiple users.
* Each assignment records when the role was granted.
* The same role cannot be assigned to the same user twice.

Requirements:

* Create `users`.
* Create `roles`.
* Create a junction table named `user_roles`.
* Use appropriate primary and foreign keys.
* Add a uniqueness constraint.
* Write queries to retrieve all roles for a user and all users with a particular role.

### 🖆 Exercise: Products and Categories

Design a product catalog where:

* A product can belong to multiple categories.
* A category can contain multiple products.
* Each product-category association records when it was created.

Requirements:

* Create `products`.
* Create `categories`.
* Create `product_categories`.
* Prevent duplicate associations.
* Retrieve all categories for a product.
* Retrieve all products in a category.
* Count products in each category, including categories with zero products.

### 🖆 Exercise: Authors and Books

Design a publishing database where:

* A book can have multiple authors.
* An author can write multiple books.
* Each author-book relationship records the author's contribution role.

Requirements:

* Create `authors`.
* Create `books`.
* Create `book_authors`.
* Store the contribution role in the junction table.
* Retrieve all authors of a book.
* Retrieve all books written by an author.

# 🗁 Knowledge Check

* What is a many-to-many relationship?
* Why is a junction table necessary in a relational database?
* What is the difference between a junction table and an associative entity?
* How does a composite primary key prevent duplicate relationships?
* Why might a junction table use a surrogate primary key?
* Where should relationship-specific attributes be stored?
* Why should foreign-key columns not individually be unique in a typical many-to-many relationship?
* Why might a reverse composite index be useful?
* What is the difference between deleting a relationship and deleting an entity?
* How can many-to-many relationships be represented in MongoDB?

# 🗁 Key Takeaways

* A many-to-many relationship connects multiple records from both entities.
* Relational databases implement M:N relationships through junction tables.
* A junction table contains foreign keys referencing both related entities.
* A composite primary key or unique constraint prevents duplicate associations.
* A surrogate primary key is useful when the association needs an independent identifier.
* Relationship-specific attributes belong in the junction table.
* Two one-to-many relationships form the relational implementation of a many-to-many relationship.
* Indexes should support queries in both directions when needed.
* Deleting a relationship should not automatically mean deleting either related entity.
* MongoDB can represent these relationships using arrays of references or dedicated association collections.

# 🗁 Further Reading

* [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL — Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL — Table Expressions and Joins](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [MongoDB — Model Relationships Between Documents](https://www.mongodb.com/docs/manual/applications/data-models-relationships/)
