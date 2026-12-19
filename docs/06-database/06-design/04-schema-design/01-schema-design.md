# Schema Design

Database schema design is the process of defining how data is organized, stored, related, constrained, and accessed within a database.

A database schema describes the logical structure of a database, including:

* Tables and collections
* Columns and data types
* Primary keys and foreign keys
* Relationships between entities
* Constraints and validation rules
* Indexes
* Views and other database objects

A well-designed schema provides a reliable foundation for an application. It helps maintain data integrity, reduce unnecessary duplication, improve query performance, and make future changes easier.

Schema design is not simply about creating tables. It is about translating business requirements into a consistent and maintainable data model.

# 🗁 Why Schema Design Matters

Poor schema design can create problems throughout an application's lifecycle.

| Problem | Possible consequence |
| --- | --- |
| Duplicate data | Inconsistent records and update anomalies |
| Missing constraints | Invalid or incomplete data |
| Incorrect relationships | Broken references and unreliable queries |
| Poor data types | Storage waste and incorrect values |
| Missing indexes | Slow database queries |
| Excessive indexes | Slower writes and additional storage |
| Inconsistent naming | Difficult maintenance |
| Poor normalization | Unnecessary redundancy |
| Inflexible structure | Expensive future modifications |

A carefully designed schema helps prevent these problems before application development becomes dependent on them.

# 🗁 Database Schema Design Process

Schema design generally progresses from understanding business requirements to implementing and validating the database structure.

### 🖆 Understand Business Requirements

Start by understanding what the application needs to store and how the data will be used.

For example, consider an online learning platform.

Its requirements might include:

* Users can register and maintain profiles.
* Users can enroll in multiple courses.
* Courses can have multiple students.
* Instructors can create courses.
* Courses contain multiple lessons.
* Students can submit assignments.
* Each enrollment has a status and enrollment date.
* Payments must be recorded for paid courses.

These requirements help identify the entities, relationships, attributes, and business rules.

Avoid creating tables before understanding the underlying requirements.

# 🗁 Identify Entities

Entities represent important objects or concepts about which the application needs to store information.

For the learning platform, possible entities include:

| Entity | Description |
| --- | --- |
| Users | Registered platform users |
| Profiles | Additional user information |
| Courses | Available courses |
| Lessons | Course content |
| Enrollments | Student-course associations |
| Assignments | Course assignments |
| Submissions | Student assignment submissions |
| Payments | Payment transactions |

Each entity will usually become a table in a relational database.

An entity does not necessarily need its own table in every design. The final structure depends on its attributes, lifecycle, relationships, and access patterns.

# 🗁 Identify Attributes

Attributes describe the properties of an entity.

For example, a `users` entity might contain:

| Attribute | Description |
| --- | --- |
| id | Unique user identifier |
| name | User's full name |
| email | User's email address |
| password_hash | Securely stored password hash |
| created_at | Account creation timestamp |
| updated_at | Last modification timestamp |

A `courses` entity might contain:

| Attribute | Description |
| --- | --- |
| id | Unique course identifier |
| title | Course title |
| description | Course description |
| price | Course price |
| instructor_id | Reference to the instructor |
| created_at | Course creation timestamp |

Choose attributes according to actual business requirements rather than storing every potentially useful value.

# 🗁 Identify Relationships

Determine how entities are associated with one another.

Examples:

| Relationship | Cardinality |
| --- | --- |
| User → Profile | One-to-one |
| Instructor → Courses | One-to-many |
| Student ↔ Courses | Many-to-many |
| Course → Lessons | One-to-many |
| Assignment
