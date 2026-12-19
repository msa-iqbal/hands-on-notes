# One-to-One Relationships

A **one-to-one (1:1) relationship** is a database relationship in which one record in a table is associated with at most one record in another table, and vice versa.

For example:

* One user has one profile.
* One employee has one employee identification card.
* One country has one current capital record, under a particular data model.
* One vehicle has one registered vehicle identification record.

In a one-to-one relationship, each record on either side can be associated with zero or one record on the other side, depending on the business rules.

One-to-one relationships are commonly implemented using:

* Primary keys.
* Foreign keys.
* Unique constraints.
* Shared primary keys.

# 🗁 Understanding One-to-One Relationships

Consider a user management application.

A user has a profile containing additional information.

**User**

| user_id | username | email |
| ---: | --- | --- |
| 1 | alice | <alice@example.com> |
| 2 | bob | <bob@example.com> |
| 3 | charlie | <charlie@example.com> |

**UserProfile**

| profile_id | user_id | bio |
| ---: | ---: | --- |
| 101 | 1 | Software Engineer |
| 102 | 2 | Database Administrator |
| 103 | 3 | Web Developer |

Each profile belongs to exactly one user.

Each user can have at most one profile.

The relationship is:

```text
User                  UserProfile
---------             -------------
user_id (PK)  1 ---- 0..1 user_id (FK, UNIQUE)
username                    bio
email
```

The `UNIQUE` constraint on `UserProfile.user_id` prevents multiple profiles from referencing the same user.

The foreign key ensures that a profile cannot reference a nonexistent user.

# 🗁 Understanding Cardinality and Optionality

A one-to-one relationship does not necessarily mean that both records must always exist.

Consider these possibilities:

### 🖆 One-to-One Mandatory on Both Sides

Every user must have exactly one profile, and every profile must belong to exactly one user.

```text
User  1 -------- 1  UserProfile
```

This requires the database design and business operations to guarantee that both records exist.

A foreign key and `NOT NULL` alone do not guarantee that every user has a corresponding profile.

### 🖆 One-to-One Optional on One Side

Every profile must belong to one user, but a user may not have a profile.

```text
User  1 -------- 0..1  UserProfile
```

This is a common design for optional profile information.

### 🖆 One-to-One Optional on Both Sides

Either entity may exist without the other.

```text
Entity A  0..1 -------- 0..1  Entity B
```

This can be appropriate when two independently managed entities may be associated later.

Understanding optionality is important because cardinality alone does not describe whether participation is mandatory.

# 🗁 Implementing One-to-One Relationships in PostgreSQL

There are two common relational implementation strategies.

### 🖆 Separate Primary Key and Unique Foreign Key

This approach gives each table its own primary key.

Create the User table:

```sql
CREATE TABLE app_user (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    username VARCHAR(100) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

Create the UserProfile table:

```sql
CREATE TABLE user_profile (
    profile_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    user_id BIGINT NOT NULL UNIQUE
        REFERENCES app_user(user_id),

    bio TEXT,
    avatar_url TEXT
);
```

The important constraint is:

```sql
user_id BIGINT NOT NULL UNIQUE
```

It provides three guarantees:

* `NOT NULL` requires every profile to reference a user.
* `UNIQUE` prevents multiple profiles from referencing the same user.
* `REFERENCES` ensures the referenced user exists.

Together, these constraints enforce that each profile belongs to exactly one user and each user has at most one profile.

However, they do not require every user to have a profile.

### 🖆 Insert Sample Data

```sql
INSERT INTO app_user (username, email)
VALUES
    ('alice', 'alice@example.com'),
    ('bob', 'bob@example.com');
```

Create profiles:

```sql
INSERT INTO user_profile (
    user_id,
    bio,
    avatar_url
)
VALUES
    (1, 'Software Engineer', '/avatars/alice.png'),
    (2, 'Database Administrator', '/avatars/bob.png');
```

Attempting to create another profile for the same user fails:

```sql
INSERT INTO user_profile (
    user_id,
    bio
)
VALUES (
    1,
    'Another profile'
);
```

The operation violates the unique constraint on `user_id`.

### 🖆 Query Related Records

Use an `INNER JOIN` when only users with profiles should be returned:

```sql
SELECT
    u.user_id,
    u.username,
    p.bio,
    p.avatar_url
FROM app_user AS u
INNER JOIN user_profile AS p
    ON u.user_id = p.user_id;
```

Use a `LEFT JOIN` when users without profiles should also be included:

```sql
SELECT
    u.user_id,
    u.username,
    p.bio,
    p.avatar_url
FROM app_user AS u
LEFT JOIN user_profile AS p
    ON u.user_id = p.user_id;
```

The second query returns every user, with `NULL` values for profile columns when no profile exists.

# 🗁 Shared Primary Key Relationship

Another approach is to use the parent's primary key as the child's primary key and foreign key.

For example:

```sql
CREATE TABLE app_user (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    username VARCHAR(100) NOT NULL UNIQUE
);
```

Create the profile table:

```sql
CREATE TABLE user_profile (
    user_id BIGINT PRIMARY KEY
        REFERENCES app_user(user_id),

    bio TEXT,
    avatar_url TEXT
);
```

Here, `user_profile.user_id` is both:

* The primary key of `user_profile`.
* A foreign key referencing `app_user.user_id`.

This guarantees that each user can have at most one profile.

It also means the profile does not need an independent identifier.

### 🖆 Insert a Profile

```sql
INSERT INTO user_profile (
    user_id,
    bio,
    avatar_url
)
VALUES (
    1,
    'Software Engineer',
    '/avatars/alice.png'
);
```

A second profile for the same user cannot be inserted because the primary key must be unique.

### 🖆 When to Use a Shared Primary Key

This approach is useful when:

* The child record has no independent identity.
* The child is an extension of the parent entity.
* The child cannot exist independently.
* The relationship is tightly coupled.

Examples include:

* User and user profile.
* Employee and employee details.
* Product and product specifications.
* Account and account settings.

# 🗁 Separate Primary Key vs Shared Primary Key

| Aspect | Unique Foreign Key | Shared Primary Key |
| --- | --- | --- |
| Child primary key | Independent identifier | Parent identifier |
| Foreign key | Separate column | Same column as primary key |
| Child identity | Independent | Depends on parent |
| Flexibility | More flexible | More tightly coupled |
| Typical use | Independently identified child | Extension of parent |

Both approaches can enforce a one-to-one relationship.

The correct choice depends on whether the child entity needs an independent identity.

# 🗁 Enforcing Mandatory Participation

A standard foreign key enforces that a child references an existing parent. It does not enforce that every parent has a child.

For example:

```sql
CREATE TABLE app_user (
    user_id BIGINT PRIMARY KEY
);

CREATE TABLE user_profile (
    user_id BIGINT PRIMARY KEY
        REFERENCES app_user(user_id)
);
```

This guarantees that every profile has a user.

It does not guarantee that every user has a profile.

If the business rule requires every user to have exactly one profile, consider these approaches:

### 🖆 Store Both Attributes in One Table

If the profile information is always required and belongs to the same lifecycle, storing it directly in the user table may be the simplest solution.

```sql
CREATE TABLE app_user (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY
        PRIMARY KEY,

    username VARCHAR(100) NOT NULL UNIQUE,
    bio TEXT NOT NULL
);
```

### 🖆 Use a Transaction to Create Both Records

The application can insert the user and profile within one transaction.

```sql
BEGIN;

INSERT INTO app_user (username)
VALUES ('alice')
RETURNING user_id;

-- Use the returned user_id here.
INSERT INTO user_profile (user_id, bio)
VALUES (1, 'Software Engineer');

COMMIT;
```

This ensures that the application operation creates both records together.

However, it does not prevent another database client from inserting a user without a profile.

### 🖆 Use a More Advanced Database Constraint Strategy

For strict database-level enforcement, a deferred constraint trigger can validate that every parent has a corresponding child at transaction commit.

This requires careful design, particularly when records can be deleted or reassigned.

In many applications, keeping mandatory information in the same table or controlling creation through a transaction is sufficient.

# 🗁 Referential Actions

One-to-one relationships also need appropriate deletion and update behavior.

Consider:

```sql
CREATE TABLE user_profile (
    user_id BIGINT PRIMARY KEY
        REFERENCES app_user(user_id)
        ON DELETE CASCADE,

    bio TEXT
);
```

With `ON DELETE CASCADE`, deleting a user automatically deletes the associated profile.

Other possible referential actions include:

| Action | Behavior |
| --- | --- |
| `NO ACTION` | Rejects an operation that violates the foreign key when checked |
| `RESTRICT` | Prevents the referenced row from being deleted or updated while references exist |
| `CASCADE` | Propagates the delete or update |
| `SET NULL` | Sets the referencing column to `NULL` |
| `SET DEFAULT` | Sets the referencing column to its default value |

For a shared primary key, `SET NULL` is generally incompatible because the referencing column is also the primary key and therefore cannot be null.

Choose referential actions according to the lifecycle of the related entities.

# 🗁 One-to-One Relationships in ER Diagrams

A one-to-one relationship is commonly represented using one-to-one cardinality notation.

```text
+------------------+          +------------------+
|      USER        |          |   USER_PROFILE   |
+------------------+          +------------------+
| PK user_id       |  1 ---- 0..1 | PK/FK user_id |
|    username      |          |    bio           |
|    email         |          |    avatar_url    |
+------------------+          +------------------+
```

The diagram indicates:

* One user can have zero or one profile.
* One profile belongs to exactly one user.

The exact symbols used can differ between ER diagram conventions. Always distinguish maximum cardinality from mandatory or optional participation.

# 🗁 One-to-One Relationships in MongoDB

MongoDB can represent a one-to-one relationship using either embedding or referencing.

### 🖆 Embedded Document

Store profile information inside the user document:

```json
{
  "_id": 1,
  "username": "alice",
  "email": "alice@example.com",
  "profile": {
    "bio": "Software Engineer",
    "avatarUrl": "/avatars/alice.png"
  }
}
```

This is useful when:

* Profile data is usually retrieved with the user.
* The profile has a similar lifecycle.
* The embedded information remains reasonably sized.
* Atomic updates within one document are beneficial.

### 🖆 Referenced Document

Store the profile in a separate collection:

**users**

```json
{
  "_id": 1,
  "username": "alice",
  "email": "alice@example.com"
}
```

**user_profiles**

```json
{
  "_id": 101,
  "userId": 1,
  "bio": "Software Engineer",
  "avatarUrl": "/avatars/alice.png"
}
```

Create a unique index on `userId`:

```javascript
db.user_profiles.createIndex(
  { userId: 1 },
  { unique: true }
);
```

This prevents multiple profile documents from referencing the same user.

However, a unique index does not guarantee that every user has a profile. It also does not automatically enforce that every referenced `userId` exists in the users collection.

MongoDB does not provide relational foreign key constraints between collections.

Choose embedding or referencing according to access patterns, document lifecycle, consistency requirements, and data size.

# 🗁 One-to-One Relationships in Application Architecture

Consider a Node.js application using PostgreSQL.

A user service may create a user and profile together:

```javascript
async function createUserWithProfile(
  pool,
  username,
  email,
  bio
) {
  const client = await pool.connect();

  try {
    await client.query('BEGIN');

    const userResult = await client.query(
      `
        INSERT INTO app_user (username, email)
        VALUES ($1, $2)
        RETURNING user_id
      `,
      [username, email]
    );

    const userId = userResult.rows[0].user_id;

    await client.query(
      `
        INSERT INTO user_profile (user_id, bio)
        VALUES ($1, $2)
      `,
      [userId, bio]
    );

    await client.query('COMMIT');

    return { userId };
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  } finally {
    client.release();
  }
}
```

The transaction ensures that either both inserts succeed or neither is committed.

The unique and foreign key constraints remain important because they enforce the relationship even when other application code accesses the database.

# 🗁 When Should You Use a One-to-One Relationship?

Use a one-to-one relationship when two entities have a genuine one-to-one association.

Common examples include:

| Entity A | Entity B | Typical reason |
| --- | --- | --- |
| User | Profile | Optional additional user information |
| Employee | EmployeeDetails | Separating sensitive or extended data |
| Account | AccountSettings | Independent settings lifecycle |
| Product | ProductSpecifications | Separating detailed product attributes |
| Vehicle | RegistrationDetails | Separating registration information |
| Person | PassportRecord | Modeling a specific passport record per person |

These examples depend on business rules. For example, a person may have multiple historical passports, in which case the relationship would not be one-to-one.

# 🗁 When Should You Avoid a One-to-One Relationship?

A separate table is not automatically necessary just because additional columns exist.

Avoid unnecessary one-to-one tables when:

* Both sets of attributes are always accessed together.
* They share the same lifecycle.
* There is no security, ownership, or performance reason to separate them.
* The extra join provides no meaningful benefit.
* The design makes application queries unnecessarily complicated.

A one-to-one relationship may also indicate that two tables should be merged, particularly when the child has no independent meaning.

However, separating data can be useful for:

* Sensitive information.
* Optional attributes.
* Large or infrequently accessed columns.
* Different access permissions.
* Different lifecycle requirements.
* Clear domain boundaries.

# 🗁 Common Mistakes

**Forgetting the UNIQUE Constraint**

A foreign key without `UNIQUE` allows multiple child records to reference the same parent.

That creates a one-to-many relationship rather than one-to-one.

**Assuming a Foreign Key Guarantees a Child Record**

A foreign key guarantees that a child references a valid parent. It does not require every parent to have a child.

**Confusing One-to-One with Mandatory Participation**

Maximum cardinality and optionality are separate concepts.

**Creating Unnecessary Tables**

Splitting every group of attributes into another table can make a simple schema harder to maintain.

**Using CASCADE Without Understanding the Lifecycle**

Deleting a parent may unexpectedly remove related data. Select deletion behavior carefully.

**Ignoring MongoDB's Lack of Cross-Collection Foreign Keys**

A unique index prevents duplicate references but does not validate that the referenced document exists.

**Assuming Similar Column Names Establish a Relationship**

Relationships should be enforced through actual constraints, not naming conventions alone.

# 🗁 Best Practices

* Identify the actual business rule before choosing one-to-one cardinality.
* Use a unique foreign key or shared primary key.
* Use `NOT NULL` when every child must reference a parent.
* Choose a shared primary key when the child has no independent identity.
* Consider merging tables when the attributes always share the same lifecycle.
* Use appropriate referential actions.
* Distinguish optional relationships from mandatory relationships.
* Use transactions when creating related records together.
* Keep database constraints even when application validation exists.
* Document relationships clearly in ER diagrams.
* Test duplicate references and invalid foreign keys.
* Reconsider one-to-one modeling when the business relationship changes over time.

# 🗁 Practice Exercises

### 🖆 Exercise: User and Profile

Design a database where:

* Every user has a unique username.
* A user may have one profile.
* A profile must belong to an existing user.
* A profile contains a biography and avatar URL.

Create the tables using a unique foreign key.

Write SQL queries to:

* Insert users.
* Insert profiles.
* Retrieve users with profiles.
* Retrieve all users, including those without profiles.
* Prevent duplicate profiles.

### 🖆 Exercise: Employee and Employee Details

Design a database where:

* Every employee has an employee number.
* Employee details contain date of birth, address, and emergency contact.
* An employee can have at most one details record.
* Employee details cannot exist without an employee.

Implement the relationship using a shared primary key.

### 🖆 Exercise: Account and Settings

An application stores:

* Account information.
* Notification preferences.
* Theme settings.
* Language preferences.

Determine whether settings should be stored in the account table or a separate one-to-one table.

Explain your decision based on lifecycle, optionality, access patterns, and security requirements.

### 🖆 Exercise: MongoDB Relationship

Design a MongoDB user-profile relationship.

Implement both:

* An embedded profile.
* A referenced profile with a unique index.

Compare the two approaches and explain when each is appropriate.

# 🗁 Knowledge Check

* What is a one-to-one relationship?
* What is the difference between maximum cardinality and optionality?
* Why does a foreign key alone not enforce one-to-one cardinality?
* What does a unique foreign key accomplish?
* What is a shared primary key relationship?
* When should a child table have an independent primary key?
* Can a user exist without a profile in a one-to-one relationship?
* Does `NOT NULL` guarantee that every parent has a child?
* What is the purpose of `ON DELETE CASCADE`?
* When should two related tables be merged?
* How can MongoDB enforce uniqueness for a referenced one-to-one relationship?
* Does a MongoDB unique index enforce cross-collection referential integrity?

# 🗁 Key Takeaways

* A one-to-one relationship associates one record with at most one record in another table.
* A unique foreign key enforces one-to-one maximum cardinality.
* A shared primary key can represent a dependent child entity.
* Foreign keys enforce valid references but do not require every parent to have a child.
* Optionality and cardinality describe different aspects of a relationship.
* PostgreSQL supports one-to-one relationships through primary keys, unique constraints, and foreign keys.
* MongoDB supports embedding and referencing for one-to-one data models.
* A separate one-to-one table should provide a meaningful design benefit.
* Transactions and database constraints help maintain relationship integrity.

# 🗁 Further Reading

* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Foreign Keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK)
* [MongoDB Documentation — Embedded Data Models](https://www.mongodb.com/docs/manual/data-modeling/embedding/)
* [MongoDB Documentation — Referencing](https://www.mongodb.com/docs/manual/data-modeling/referencing/)
* [MongoDB Documentation — Unique Indexes](https://www.mongodb.com/docs/manual/core/index-unique/)
