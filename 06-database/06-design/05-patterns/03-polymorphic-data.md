# Polymorphic Data

Polymorphic data modeling is a database design approach in which one record can be associated with different entity types.

Instead of creating a separate relationship structure for every possible entity, a polymorphic relationship uses a combination of an entity type and an entity identifier.

For example, a comment system might allow comments to belong to:

* Blog posts
* Products
* Videos
* Images
* Discussion threads

Rather than creating separate comment tables for each entity, a polymorphic design can store all comments in one table.

This pattern is common in content management systems, activity feeds, notification systems, attachment management, and other applications involving multiple entity types.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What polymorphic data means in database design.
* How polymorphic relationships work.
* How to implement polymorphic associations in PostgreSQL.
* The advantages and disadvantages of this pattern.
* How polymorphic relationships differ from traditional foreign keys.
* Alternative database modeling strategies.
* How to implement polymorphic associations in application code.
* How to preserve data integrity and query performance.

# 🗁 Understanding Polymorphic Relationships

### 🖆 Traditional Relationship

Consider an application with posts and products.

Both entity types can receive comments.

A traditional design might create separate tables:

```sql
CREATE TABLE posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL
);

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);

CREATE TABLE post_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    post_id BIGINT NOT NULL REFERENCES posts(id),
    body TEXT NOT NULL
);

CREATE TABLE product_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id),
    body TEXT NOT NULL
);
```

This design provides strong foreign-key integrity, but it duplicates much of the comment structure.

As more entity types are introduced, additional comment tables may be required.

### 🖆 Polymorphic Relationship

A polymorphic design uses a common table:

```sql
CREATE TABLE comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    commentable_type VARCHAR(50) NOT NULL,
    commentable_id BIGINT NOT NULL,
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Example records:

| id | commentable_type | commentable_id | body |
| ---: | --- | ---: | --- |
| 1 | post | 101 | Great article |
| 2 | product | 205 | Excellent product |
| 3 | post | 102 | Useful information |
| 4 | video | 305 | Interesting video |

The combination of `commentable_type` and `commentable_id` identifies the associated entity.

For example:

```text
commentable_type = 'post'
commentable_id   = 101
```

This represents a comment associated with post `101`.

The relationship is polymorphic because the same table can reference multiple entity types.

# 🗁 Core Components of Polymorphic Data

### 🖆 Entity Type

The entity type identifies the kind of object being referenced.

Examples:

```text
post
product
video
image
```

It determines which entity table should be queried.

### 🖆 Entity Identifier

The entity identifier identifies the specific record inside the corresponding entity table.

For example:

```text
type = post
id   = 101
```

The application interprets this as:

```sql
SELECT *
FROM posts
WHERE id = 101;
```

For another type:

```text
type = product
id   = 205
```

The application queries the products table instead.

### 🖆 Polymorphic Pair

The type and identifier must be treated as one logical reference.

```text
(commentable_type, commentable_id)
```

The identifier alone is insufficient because different tables may contain the same numeric ID.

For example:

```text
posts.id    = 101
products.id = 101
```

These represent different entities.

# 🗁 Implementing Polymorphic Data in PostgreSQL

### 🖆 Creating Entity Tables

```sql
CREATE TABLE posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE videos (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Creating the Polymorphic Table

```sql
CREATE TABLE comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    commentable_type VARCHAR(50) NOT NULL,
    commentable_id BIGINT NOT NULL,

    body TEXT NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_comments_commentable_type
        CHECK (
            commentable_type IN (
                'post',
                'product',
                'video'
            )
        )
);
```

The `CHECK` constraint prevents unsupported entity types.

However, it does not verify that the referenced record actually exists.

### 🖆 Adding a Composite Index

```sql
CREATE INDEX idx_comments_commentable
ON comments (
    commentable_type,
    commentable_id
);
```

This index supports queries that retrieve comments for a particular entity.

```sql
SELECT *
FROM comments
WHERE commentable_type = 'post'
  AND commentable_id = 101
ORDER BY created_at DESC;
```

### 🖆 Inserting Polymorphic Records

```sql
INSERT INTO comments (
    commentable_type,
    commentable_id,
    body
)
VALUES
    ('post', 101, 'Great article'),
    ('product', 205, 'Excellent product'),
    ('video', 305, 'Very informative');
```

All three records are stored in the same table.

# 🗁 Referential Integrity Challenges

One of the biggest limitations of a conventional polymorphic association is the lack of a standard foreign-key constraint.

### 🖆 Why a Normal Foreign Key Cannot Be Used

A foreign key references one specific table.

For example:

```sql
commentable_id BIGINT REFERENCES posts(id)
```

This allows comments to reference posts, but not products or videos.

A conventional foreign key cannot dynamically select its referenced table based on another column's value.

Therefore, this structure:

```text
commentable_type
commentable_id
```

does not automatically guarantee that the referenced entity exists.

### 🖆 Consequences

Consider:

```sql
INSERT INTO comments (
    commentable_type,
    commentable_id,
    body
)
VALUES (
    'post',
    999999,
    'Invalid reference'
);
```

If post `999999` does not exist, PostgreSQL can still accept the row because no foreign key validates the reference.

Potential problems include:

* References to nonexistent records.
* Orphaned comments after physical deletion.
* Incorrect entity types.
* Inconsistent deletion behavior.
* Application-level integrity becoming more complicated.

### 🖆 Application-Level Validation

The application can validate the target before inserting a comment.

Conceptually:

```javascript
async function createComment({
    type,
    entityId,
    body
}) {
    const allowedTypes = {
        post: "posts",
        product: "products",
        video: "videos"
    };

    const table = allowedTypes[type];

    if (!table) {
        throw new Error("Unsupported entity type");
    }

    const entity = await pool.query(
        `SELECT id FROM ${table} WHERE id = $1`,
        [entityId]
    );

    if (entity.rowCount === 0) {
        throw new Error("Referenced entity does not exist");
    }

    return pool.query(
        `
        INSERT INTO comments (
            commentable_type,
            commentable_id,
            body
        )
        VALUES ($1, $2, $3)
        RETURNING *
        `,
        [type, entityId, body]
    );
}
```

The table name comes exclusively from a fixed allowlist. SQL parameters cannot safely substitute table identifiers.

This example validates existence, but a separate transaction or stronger database-level design may be needed to prevent concurrent deletion between validation and insertion.

# 🗁 Database-Level Integrity Strategies

When referential integrity is important, there are alternatives to relying exclusively on application validation.

### 🖆 Strategy: Trigger-Based Validation

A PostgreSQL trigger can validate that a referenced record exists.

```sql
CREATE OR REPLACE FUNCTION validate_commentable()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    CASE NEW.commentable_type
        WHEN 'post' THEN
            PERFORM 1
            FROM posts
            WHERE id = NEW.commentable_id
            FOR KEY SHARE;

        WHEN 'product' THEN
            PERFORM 1
            FROM products
            WHERE id = NEW.commentable_id
            FOR KEY SHARE;

        WHEN 'video' THEN
            PERFORM 1
            FROM videos
            WHERE id = NEW.commentable_id
            FOR KEY SHARE;

        ELSE
            RAISE EXCEPTION
                'Unsupported commentable type: %',
                NEW.commentable_type;
    END CASE;

    IF NOT FOUND THEN
        RAISE EXCEPTION
            'Referenced entity does not exist';
    END IF;

    RETURN NEW;
END;
$$;
```

Create the trigger:

```sql
CREATE TRIGGER trg_validate_commentable
BEFORE INSERT OR UPDATE OF
    commentable_type,
    commentable_id
ON comments
FOR EACH ROW
EXECUTE FUNCTION validate_commentable();
```

`FOR KEY SHARE` helps protect the referenced row against concurrent deletion or key-changing updates while the transaction is active.

A complete design must also consider physical deletion of referenced records. A corresponding deletion policy or trigger is needed to prevent orphaned references.

### 🖆 Strategy: Common Parent Entity

Another approach is to introduce a shared entity table.

```sql
CREATE TABLE content_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    content_type VARCHAR(50) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_content_items_type
        CHECK (
            content_type IN (
                'post',
                'product',
                'video'
            )
        )
);
```

Each specific entity references the common parent.

```sql
CREATE TABLE posts (
    id BIGINT PRIMARY KEY REFERENCES content_items(id),
    title VARCHAR(255) NOT NULL
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY REFERENCES content_items(id),
    name VARCHAR(255) NOT NULL
);

CREATE TABLE videos (
    id BIGINT PRIMARY KEY REFERENCES content_items(id),
    title VARCHAR(255) NOT NULL
);
```

Now comments can reference one common table:

```sql
CREATE TABLE comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    content_item_id BIGINT NOT NULL REFERENCES content_items(id),
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

This provides a real foreign key for the comment relationship.

However, the database still needs additional constraints or controlled creation logic to guarantee that each `content_items` row has exactly one matching subtype row and that the subtype agrees with `content_type`.

The common parent design is useful when multiple entity types share a meaningful lifecycle or common identity.

### 🖆 Strategy: Separate Relationship Tables

Another option is to use separate comment tables or relationship tables.

```sql
CREATE TABLE post_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    post_id BIGINT NOT NULL REFERENCES posts(id),
    body TEXT NOT NULL
);

CREATE TABLE product_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id),
    body TEXT NOT NULL
);
```

This creates more tables but preserves conventional foreign-key integrity.

Choose this approach when strong relational integrity is more important than having one centralized relationship table.

# 🗁 Querying Polymorphic Relationships

### 🖆 Retrieving Comments for One Entity

```sql
SELECT
    id,
    body,
    created_at
FROM comments
WHERE commentable_type = 'post'
  AND commentable_id = 101
ORDER BY created_at DESC;
```

### 🖆 Counting Comments by Entity Type

```sql
SELECT
    commentable_type,
    COUNT(*) AS total_comments
FROM comments
GROUP BY commentable_type
ORDER BY total_comments DESC;
```

### 🖆 Retrieving Comments with Entity Information

Because the referenced table varies by type, the query must handle different entity tables.

```sql
SELECT
    c.id AS comment_id,
    c.body,
    c.commentable_type,
    p.title AS entity_title
FROM comments AS c
JOIN posts AS p
    ON c.commentable_id = p.id
WHERE c.commentable_type = 'post';
```

For multiple types, use separate joins:

```sql
SELECT
    c.id,
    c.body,
    c.commentable_type,
    COALESCE(
        p.title,
        pr.name,
        v.title
    ) AS entity_name
FROM comments AS c
LEFT JOIN posts AS p
    ON c.commentable_type = 'post'
   AND c.commentable_id = p.id
LEFT JOIN products AS pr
    ON c.commentable_type = 'product'
   AND c.commentable_id = pr.id
LEFT JOIN videos AS v
    ON c.commentable_type = 'video'
   AND c.commentable_id = v.id;
```

As the number of entity types grows, these queries become increasingly complicated.

# 🗁 Common Polymorphic Use Cases

### 🖆 Comments and Reviews

A comment or review can belong to different content types.

```text
comments
├── post
├── product
├── video
└── discussion
```

This is useful when all comment records share similar fields and behavior.

### 🖆 Attachments and Media

An attachment system can associate files with different entities.

```text
attachments
├── user
├── post
├── product
└── invoice
```

Example schema:

```sql
CREATE TABLE attachments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    attachable_type VARCHAR(50) NOT NULL,
    attachable_id BIGINT NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    storage_key TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The actual file should generally be stored in an object-storage system or file service, while the database stores its metadata and storage reference.

### 🖆 Activity Feeds

An activity record can refer to different subjects.

```text
activities
├── user
├── post
├── comment
└── product
```

Example:

```sql
CREATE TABLE activities (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    actor_id BIGINT NOT NULL,
    subject_type VARCHAR(50) NOT NULL,
    subject_id BIGINT NOT NULL,
    action VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

An activity might represent:

```text
User 10 liked Post 101
User 20 purchased Product 205
User 30 commented on Video 305
```

The polymorphic reference allows one activity structure to describe multiple kinds of events.

### 🖆 Notifications

A notification can point to different resources.

```sql
CREATE TABLE notifications (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    recipient_id BIGINT NOT NULL,
    notifiable_type VARCHAR(50) NOT NULL,
    notifiable_id BIGINT NOT NULL,
    message TEXT NOT NULL,
    read_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A notification may refer to a comment, order, message, or other application entity.

For security-sensitive notification systems, authorization must be checked against the actual referenced entity before exposing its contents.

# 🗁 Polymorphic Data in ORMs

Many object-relational mappers support polymorphic associations.

### 🖆 Laravel Eloquent Example

Laravel provides built-in polymorphic relationships.

A model can define:

```php
class Comment extends Model
{
    public function commentable()
    {
        return $this->morphTo();
    }
}
```

A post can define:

```php
class Post extends Model
{
    public function comments()
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

A product can define:

```php
class Product extends Model
{
    public function comments()
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

The conventional columns are:

```text
commentable_type
commentable_id
```

Laravel can resolve the related model using the stored type.

For maintainability, applications can configure a morph map so database records store stable aliases instead of fully qualified PHP class names.

### 🖆 ORM Design Considerations

* Understand how the ORM stores entity types.
* Use stable aliases instead of coupling persisted data to implementation-specific class names.
* Validate supported entity types.
* Consider how the ORM handles deletion and restoration.
* Do not assume ORM relationship features automatically provide database-level foreign-key integrity.
* Verify generated SQL and indexes for important queries.

# 🗁 Polymorphic Associations vs Alternative Designs

### 🖆 Comparison

| Design | Referential Integrity | Flexibility | Complexity |
| --- | --- | --- | --- |
| Separate relationship tables | Strong | Moderate | More tables |
| Polymorphic type and ID | Not automatic | High | Application-managed |
| Common parent entity | Strong for parent reference | High | More schema design |
| JSON-based references | Not automatic | High | Complex validation |

### 🖆 When to Use Polymorphic Associations

Consider polymorphic associations when:

* Many entity types share the same relationship structure.
* The relationship fields are consistent across entity types.
* New entity types may be introduced frequently.
* Centralized querying and management are valuable.
* The application can reliably enforce reference validity.

### 🖆 When to Avoid Them

Avoid a conventional type-and-ID association when:

* Strong database-enforced foreign keys are essential.
* The related entity types have significantly different behavior.
* The application requires complex relational joins across many entity types.
* Referential integrity cannot be reliably maintained.
* Deletion and retention rules differ substantially between entity types.

# 🗁 Polymorphic Data in MongoDB

MongoDB supports flexible document structures, making polymorphic data modeling natural in many applications.

### 🖆 Embedded Polymorphic Data

An activity document can store different subject types:

```javascript
{
    _id: ObjectId("674a00000000000000000001"),

    actorId: ObjectId("674a00000000000000000002"),

    subject: {
        type: "post",
        id: ObjectId("674a00000000000000000003")
    },

    action: "liked",

    createdAt: new Date()
}
```

Another activity can reference a product:

```javascript
{
    actorId: ObjectId("674a00000000000000000004"),

    subject: {
        type: "product",
        id: ObjectId("674a00000000000000000005")
    },

    action: "reviewed",

    createdAt: new Date()
}
```

### 🖆 Querying by Entity Type

```javascript
db.activities.find({
    "subject.type": "post",
    "subject.id": ObjectId("674a00000000000000000003")
});
```

### 🖆 Indexing Polymorphic References

```javascript
db.activities.createIndex({
    "subject.type": 1,
    "subject.id": 1
});
```

This compound index supports queries filtering by both type and identifier.

### 🖆 MongoDB References

MongoDB also provides a DBRef convention for representing references, but DBRefs do not automatically enforce cross-collection foreign-key integrity.

Application logic or an appropriate data-access strategy must still validate referenced documents.

For frequently accessed data, embedding a small amount of stable display information can reduce additional lookups. Avoid embedding duplicated information without a clear consistency strategy.

# 🗁 Best Practices

* Use clear, consistent names such as `commentable_type` and `commentable_id`.
* Restrict entity types to an explicit allowlist.
* Use stable type aliases instead of implementation-specific class names.
* Create indexes on the type-and-identifier pair.
* Validate referenced records before creating associations.
* Define behavior for physical deletion of referenced entities.
* Use transactions when several records must be created or changed together.
* Consider a common parent entity when database-enforced referential integrity is important.
* Avoid polymorphic associations when entity-specific behavior makes the shared structure difficult to maintain.
* Keep authorization checks independent of the polymorphic reference.
* Document supported entity types and lifecycle policies.
* Monitor query plans as the number of entity types grows.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Comment System

Create tables for:

* `posts`
* `products`
* `videos`
* `comments`

Requirements:

* Comments must support all three entity types.
* Use a type-and-identifier association.
* Restrict entity types with a `CHECK` constraint.
* Create a composite index.
* Write queries to retrieve comments by entity.

### 🖆 Exercise: Improve Referential Integrity

Implement a PostgreSQL trigger that validates the referenced entity.

Then consider:

* What happens when a referenced entity is physically deleted?
* How can concurrent deletion be handled?
* Would a common parent entity be a better design?

### 🖆 Exercise: Build an Attachment System

Create an `attachments` table supporting:

* Users
* Posts
* Products
* Invoices

Include:

* File metadata.
* Storage keys.
* Entity type.
* Entity identifier.
* Creation timestamp.

Design indexes and document the deletion policy.

### 🖆 Exercise: Compare Database Designs

Implement the same comment system using:

* Separate relationship tables.
* A polymorphic type-and-ID association.
* A common parent entity.

Compare:

* Query complexity.
* Referential integrity.
* Schema flexibility.
* Maintenance requirements.

# 🗁 Knowledge Check

### 🖆 Questions

* What is a polymorphic relationship?
* Why are both entity type and entity identifier necessary?
* Why can't a conventional foreign key dynamically reference different tables?
* What is the main integrity risk of a type-and-ID association?
* What does a partial or composite index contribute to polymorphic queries?
* How can a trigger validate a polymorphic reference?
* What is the purpose of a common parent entity?
* How do ORM morph maps improve maintainability?
* Does MongoDB DBRef automatically enforce referential integrity?
* When should a polymorphic association be avoided?

### 🖆 Answers

* It is a relationship where one record can reference different entity types.
* The type identifies the table or collection, while the identifier identifies the record.
* A conventional foreign key references one predefined table.
* The database does not automatically guarantee that the referenced entity exists.
* It improves lookup performance for queries filtering by entity type and identifier.
* A trigger can inspect the type, query the appropriate table, and reject invalid references.
* It provides a shared identity that other tables can reference through ordinary foreign keys.
* They store stable aliases instead of implementation-specific class names.
* No. DBRef is a reference convention, not automatic cross-collection integrity enforcement.
* Avoid it when strict database-level referential integrity or substantially different relationship behavior is required.

# 🗁 Key Takeaways

* Polymorphic associations allow one relationship table to reference multiple entity types.
* A type-and-ID pair is the foundation of the conventional pattern.
* PostgreSQL cannot enforce a normal foreign key across dynamically selected tables.
* Application validation and database triggers can help maintain reference integrity.
* A common parent entity offers an alternative with stronger relational integrity.
* Separate relationship tables remain appropriate when strict foreign-key enforcement is essential.
* Indexing, authorization, deletion policies, and lifecycle management are important parts of the design.
* The best approach depends on the application's integrity requirements and relationship complexity.

# 🗁 Further Reading

* PostgreSQL Documentation — Constraints: <https://www.postgresql.org/docs/current/ddl-constraints.html>
* PostgreSQL Documentation — Triggers: <https://www.postgresql.org/docs/current/triggers.html>
* PostgreSQL Documentation — Indexes: <https://www.postgresql.org/docs/current/indexes.html>
* Laravel Documentation — Eloquent Relationships: <https://laravel.com/docs/eloquent-relationships>
* MongoDB Documentation — Database References: <https://www.mongodb.com/docs/manual/reference/database-references/>

* MongoDB Documentation — Data Modeling: <https://www.mongodb.com/docs/manual/data-modeling/#> 🗁 Polymorphic Data

Polymorphic data modeling is a database design approach in which one record can be associated with different entity types.

Instead of creating a separate relationship structure for every possible entity, a polymorphic relationship uses a combination of an entity type and an entity identifier.

For example, a comment system might allow comments to belong to:

* Blog posts
* Products
* Videos
* Images
* Discussion threads

Rather than creating separate comment tables for each entity, a polymorphic design can store all comments in one table.

This pattern is common in content management systems, activity feeds, notification systems, attachment management, and other applications involving multiple entity types.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What polymorphic data means in database design.
* How polymorphic relationships work.
* How to implement polymorphic associations in PostgreSQL.
* The advantages and disadvantages of this pattern.
* How polymorphic relationships differ from traditional foreign keys.
* Alternative database modeling strategies.
* How to implement polymorphic associations in application code.
* How to preserve data integrity and query performance.

# 🗁 Understanding Polymorphic Relationships

### 🖆 Traditional Relationship

Consider an application with posts and products.

Both entity types can receive comments.

A traditional design might create separate tables:

```sql
CREATE TABLE posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL
);

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);

CREATE TABLE post_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    post_id BIGINT NOT NULL REFERENCES posts(id),
    body TEXT NOT NULL
);

CREATE TABLE product_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id),
    body TEXT NOT NULL
);
```

This design provides strong foreign-key integrity, but it duplicates much of the comment structure.

As more entity types are introduced, additional comment tables may be required.

### 🖆 Polymorphic Relationship

A polymorphic design uses a common table:

```sql
CREATE TABLE comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    commentable_type VARCHAR(50) NOT NULL,
    commentable_id BIGINT NOT NULL,
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Example records:

| id | commentable_type | commentable_id | body |
| ---: | --- | ---: | --- |
| 1 | post | 101 | Great article |
| 2 | product | 205 | Excellent product |
| 3 | post | 102 | Useful information |
| 4 | video | 305 | Interesting video |

The combination of `commentable_type` and `commentable_id` identifies the associated entity.

For example:

```text
commentable_type = 'post'
commentable_id   = 101
```

This represents a comment associated with post `101`.

The relationship is polymorphic because the same table can reference multiple entity types.

# 🗁 Core Components of Polymorphic Data

### 🖆 Entity Type

The entity type identifies the kind of object being referenced.

Examples:

```text
post
product
video
image
```

It determines which entity table should be queried.

### 🖆 Entity Identifier

The entity identifier identifies the specific record inside the corresponding entity table.

For example:

```text
type = post
id   = 101
```

The application interprets this as:

```sql
SELECT *
FROM posts
WHERE id = 101;
```

For another type:

```text
type = product
id   = 205
```

The application queries the products table instead.

### 🖆 Polymorphic Pair

The type and identifier must be treated as one logical reference.

```text
(commentable_type, commentable_id)
```

The identifier alone is insufficient because different tables may contain the same numeric ID.

For example:

```text
posts.id    = 101
products.id = 101
```

These represent different entities.

# 🗁 Implementing Polymorphic Data in PostgreSQL

### 🖆 Creating Entity Tables

```sql
CREATE TABLE posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE videos (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Creating the Polymorphic Table

```sql
CREATE TABLE comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    commentable_type VARCHAR(50) NOT NULL,
    commentable_id BIGINT NOT NULL,

    body TEXT NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_comments_commentable_type
        CHECK (
            commentable_type IN (
                'post',
                'product',
                'video'
            )
        )
);
```

The `CHECK` constraint prevents unsupported entity types.

However, it does not verify that the referenced record actually exists.

### 🖆 Adding a Composite Index

```sql
CREATE INDEX idx_comments_commentable
ON comments (
    commentable_type,
    commentable_id
);
```

This index supports queries that retrieve comments for a particular entity.

```sql
SELECT *
FROM comments
WHERE commentable_type = 'post'
  AND commentable_id = 101
ORDER BY created_at DESC;
```

### 🖆 Inserting Polymorphic Records

```sql
INSERT INTO comments (
    commentable_type,
    commentable_id,
    body
)
VALUES
    ('post', 101, 'Great article'),
    ('product', 205, 'Excellent product'),
    ('video', 305, 'Very informative');
```

All three records are stored in the same table.

# 🗁 Referential Integrity Challenges

One of the biggest limitations of a conventional polymorphic association is the lack of a standard foreign-key constraint.

### 🖆 Why a Normal Foreign Key Cannot Be Used

A foreign key references one specific table.

For example:

```sql
commentable_id BIGINT REFERENCES posts(id)
```

This allows comments to reference posts, but not products or videos.

A conventional foreign key cannot dynamically select its referenced table based on another column's value.

Therefore, this structure:

```text
commentable_type
commentable_id
```

does not automatically guarantee that the referenced entity exists.

### 🖆 Consequences

Consider:

```sql
INSERT INTO comments (
    commentable_type,
    commentable_id,
    body
)
VALUES (
    'post',
    999999,
    'Invalid reference'
);
```

If post `999999` does not exist, PostgreSQL can still accept the row because no foreign key validates the reference.

Potential problems include:

* References to nonexistent records.
* Orphaned comments after physical deletion.
* Incorrect entity types.
* Inconsistent deletion behavior.
* Application-level integrity becoming more complicated.

### 🖆 Application-Level Validation

The application can validate the target before inserting a comment.

Conceptually:

```javascript
async function createComment({
    type,
    entityId,
    body
}) {
    const allowedTypes = {
        post: "posts",
        product: "products",
        video: "videos"
    };

    const table = allowedTypes[type];

    if (!table) {
        throw new Error("Unsupported entity type");
    }

    const entity = await pool.query(
        `SELECT id FROM ${table} WHERE id = $1`,
        [entityId]
    );

    if (entity.rowCount === 0) {
        throw new Error("Referenced entity does not exist");
    }

    return pool.query(
        `
        INSERT INTO comments (
            commentable_type,
            commentable_id,
            body
        )
        VALUES ($1, $2, $3)
        RETURNING *
        `,
        [type, entityId, body]
    );
}
```

The table name comes exclusively from a fixed allowlist. SQL parameters cannot safely substitute table identifiers.

This example validates existence, but a separate transaction or stronger database-level design may be needed to prevent concurrent deletion between validation and insertion.

# 🗁 Database-Level Integrity Strategies

When referential integrity is important, there are alternatives to relying exclusively on application validation.

### 🖆 Strategy: Trigger-Based Validation

A PostgreSQL trigger can validate that a referenced record exists.

```sql
CREATE OR REPLACE FUNCTION validate_commentable()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    CASE NEW.commentable_type
        WHEN 'post' THEN
            PERFORM 1
            FROM posts
            WHERE id = NEW.commentable_id
            FOR KEY SHARE;

        WHEN 'product' THEN
            PERFORM 1
            FROM products
            WHERE id = NEW.commentable_id
            FOR KEY SHARE;

        WHEN 'video' THEN
            PERFORM 1
            FROM videos
            WHERE id = NEW.commentable_id
            FOR KEY SHARE;

        ELSE
            RAISE EXCEPTION
                'Unsupported commentable type: %',
                NEW.commentable_type;
    END CASE;

    IF NOT FOUND THEN
        RAISE EXCEPTION
            'Referenced entity does not exist';
    END IF;

    RETURN NEW;
END;
$$;
```

Create the trigger:

```sql
CREATE TRIGGER trg_validate_commentable
BEFORE INSERT OR UPDATE OF
    commentable_type,
    commentable_id
ON comments
FOR EACH ROW
EXECUTE FUNCTION validate_commentable();
```

`FOR KEY SHARE` helps protect the referenced row against concurrent deletion or key-changing updates while the transaction is active.

A complete design must also consider physical deletion of referenced records. A corresponding deletion policy or trigger is needed to prevent orphaned references.

### 🖆 Strategy: Common Parent Entity

Another approach is to introduce a shared entity table.

```sql
CREATE TABLE content_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    content_type VARCHAR(50) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_content_items_type
        CHECK (
            content_type IN (
                'post',
                'product',
                'video'
            )
        )
);
```

Each specific entity references the common parent.

```sql
CREATE TABLE posts (
    id BIGINT PRIMARY KEY REFERENCES content_items(id),
    title VARCHAR(255) NOT NULL
);

CREATE TABLE products (
    id BIGINT PRIMARY KEY REFERENCES content_items(id),
    name VARCHAR(255) NOT NULL
);

CREATE TABLE videos (
    id BIGINT PRIMARY KEY REFERENCES content_items(id),
    title VARCHAR(255) NOT NULL
);
```

Now comments can reference one common table:

```sql
CREATE TABLE comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    content_item_id BIGINT NOT NULL REFERENCES content_items(id),
    body TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

This provides a real foreign key for the comment relationship.

However, the database still needs additional constraints or controlled creation logic to guarantee that each `content_items` row has exactly one matching subtype row and that the subtype agrees with `content_type`.

The common parent design is useful when multiple entity types share a meaningful lifecycle or common identity.

### 🖆 Strategy: Separate Relationship Tables

Another option is to use separate comment tables or relationship tables.

```sql
CREATE TABLE post_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    post_id BIGINT NOT NULL REFERENCES posts(id),
    body TEXT NOT NULL
);

CREATE TABLE product_comments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id BIGINT NOT NULL REFERENCES products(id),
    body TEXT NOT NULL
);
```

This creates more tables but preserves conventional foreign-key integrity.

Choose this approach when strong relational integrity is more important than having one centralized relationship table.

# 🗁 Querying Polymorphic Relationships

### 🖆 Retrieving Comments for One Entity

```sql
SELECT
    id,
    body,
    created_at
FROM comments
WHERE commentable_type = 'post'
  AND commentable_id = 101
ORDER BY created_at DESC;
```

### 🖆 Counting Comments by Entity Type

```sql
SELECT
    commentable_type,
    COUNT(*) AS total_comments
FROM comments
GROUP BY commentable_type
ORDER BY total_comments DESC;
```

### 🖆 Retrieving Comments with Entity Information

Because the referenced table varies by type, the query must handle different entity tables.

```sql
SELECT
    c.id AS comment_id,
    c.body,
    c.commentable_type,
    p.title AS entity_title
FROM comments AS c
JOIN posts AS p
    ON c.commentable_id = p.id
WHERE c.commentable_type = 'post';
```

For multiple types, use separate joins:

```sql
SELECT
    c.id,
    c.body,
    c.commentable_type,
    COALESCE(
        p.title,
        pr.name,
        v.title
    ) AS entity_name
FROM comments AS c
LEFT JOIN posts AS p
    ON c.commentable_type = 'post'
   AND c.commentable_id = p.id
LEFT JOIN products AS pr
    ON c.commentable_type = 'product'
   AND c.commentable_id = pr.id
LEFT JOIN videos AS v
    ON c.commentable_type = 'video'
   AND c.commentable_id = v.id;
```

As the number of entity types grows, these queries become increasingly complicated.

# 🗁 Common Polymorphic Use Cases

### 🖆 Comments and Reviews

A comment or review can belong to different content types.

```text
comments
├── post
├── product
├── video
└── discussion
```

This is useful when all comment records share similar fields and behavior.

### 🖆 Attachments and Media

An attachment system can associate files with different entities.

```text
attachments
├── user
├── post
├── product
└── invoice
```

Example schema:

```sql
CREATE TABLE attachments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    attachable_type VARCHAR(50) NOT NULL,
    attachable_id BIGINT NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    storage_key TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The actual file should generally be stored in an object-storage system or file service, while the database stores its metadata and storage reference.

### 🖆 Activity Feeds

An activity record can refer to different subjects.

```text
activities
├── user
├── post
├── comment
└── product
```

Example:

```sql
CREATE TABLE activities (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    actor_id BIGINT NOT NULL,
    subject_type VARCHAR(50) NOT NULL,
    subject_id BIGINT NOT NULL,
    action VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

An activity might represent:

```text
User 10 liked Post 101
User 20 purchased Product 205
User 30 commented on Video 305
```

The polymorphic reference allows one activity structure to describe multiple kinds of events.

### 🖆 Notifications

A notification can point to different resources.

```sql
CREATE TABLE notifications (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    recipient_id BIGINT NOT NULL,
    notifiable_type VARCHAR(50) NOT NULL,
    notifiable_id BIGINT NOT NULL,
    message TEXT NOT NULL,
    read_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A notification may refer to a comment, order, message, or other application entity.

For security-sensitive notification systems, authorization must be checked against the actual referenced entity before exposing its contents.

# 🗁 Polymorphic Data in ORMs

Many object-relational mappers support polymorphic associations.

### 🖆 Laravel Eloquent Example

Laravel provides built-in polymorphic relationships.

A model can define:

```php
class Comment extends Model
{
    public function commentable()
    {
        return $this->morphTo();
    }
}
```

A post can define:

```php
class Post extends Model
{
    public function comments()
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

A product can define:

```php
class Product extends Model
{
    public function comments()
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

The conventional columns are:

```text
commentable_type
commentable_id
```

Laravel can resolve the related model using the stored type.

For maintainability, applications can configure a morph map so database records store stable aliases instead of fully qualified PHP class names.

### 🖆 ORM Design Considerations

* Understand how the ORM stores entity types.
* Use stable aliases instead of coupling persisted data to implementation-specific class names.
* Validate supported entity types.
* Consider how the ORM handles deletion and restoration.
* Do not assume ORM relationship features automatically provide database-level foreign-key integrity.
* Verify generated SQL and indexes for important queries.

# 🗁 Polymorphic Associations vs Alternative Designs

### 🖆 Comparison

| Design | Referential Integrity | Flexibility | Complexity |
| --- | --- | --- | --- |
| Separate relationship tables | Strong | Moderate | More tables |
| Polymorphic type and ID | Not automatic | High | Application-managed |
| Common parent entity | Strong for parent reference | High | More schema design |
| JSON-based references | Not automatic | High | Complex validation |

### 🖆 When to Use Polymorphic Associations

Consider polymorphic associations when:

* Many entity types share the same relationship structure.
* The relationship fields are consistent across entity types.
* New entity types may be introduced frequently.
* Centralized querying and management are valuable.
* The application can reliably enforce reference validity.

### 🖆 When to Avoid Them

Avoid a conventional type-and-ID association when:

* Strong database-enforced foreign keys are essential.
* The related entity types have significantly different behavior.
* The application requires complex relational joins across many entity types.
* Referential integrity cannot be reliably maintained.
* Deletion and retention rules differ substantially between entity types.

# 🗁 Polymorphic Data in MongoDB

MongoDB supports flexible document structures, making polymorphic data modeling natural in many applications.

### 🖆 Embedded Polymorphic Data

An activity document can store different subject types:

```javascript
{
    _id: ObjectId("674a00000000000000000001"),

    actorId: ObjectId("674a00000000000000000002"),

    subject: {
        type: "post",
        id: ObjectId("674a00000000000000000003")
    },

    action: "liked",

    createdAt: new Date()
}
```

Another activity can reference a product:

```javascript
{
    actorId: ObjectId("674a00000000000000000004"),

    subject: {
        type: "product",
        id: ObjectId("674a00000000000000000005")
    },

    action: "reviewed",

    createdAt: new Date()
}
```

### 🖆 Querying by Entity Type

```javascript
db.activities.find({
    "subject.type": "post",
    "subject.id": ObjectId("674a00000000000000000003")
});
```

### 🖆 Indexing Polymorphic References

```javascript
db.activities.createIndex({
    "subject.type": 1,
    "subject.id": 1
});
```

This compound index supports queries filtering by both type and identifier.

### 🖆 MongoDB References

MongoDB also provides a DBRef convention for representing references, but DBRefs do not automatically enforce cross-collection foreign-key integrity.

Application logic or an appropriate data-access strategy must still validate referenced documents.

For frequently accessed data, embedding a small amount of stable display information can reduce additional lookups. Avoid embedding duplicated information without a clear consistency strategy.

# 🗁 Best Practices

* Use clear, consistent names such as `commentable_type` and `commentable_id`.
* Restrict entity types to an explicit allowlist.
* Use stable type aliases instead of implementation-specific class names.
* Create indexes on the type-and-identifier pair.
* Validate referenced records before creating associations.
* Define behavior for physical deletion of referenced entities.
* Use transactions when several records must be created or changed together.
* Consider a common parent entity when database-enforced referential integrity is important.
* Avoid polymorphic associations when entity-specific behavior makes the shared structure difficult to maintain.
* Keep authorization checks independent of the polymorphic reference.
* Document supported entity types and lifecycle policies.
* Monitor query plans as the number of entity types grows.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Comment System

Create tables for:

* `posts`
* `products`
* `videos`
* `comments`

Requirements:

* Comments must support all three entity types.
* Use a type-and-identifier association.
* Restrict entity types with a `CHECK` constraint.
* Create a composite index.
* Write queries to retrieve comments by entity.

### 🖆 Exercise: Improve Referential Integrity

Implement a PostgreSQL trigger that validates the referenced entity.

Then consider:

* What happens when a referenced entity is physically deleted?
* How can concurrent deletion be handled?
* Would a common parent entity be a better design?

### 🖆 Exercise: Build an Attachment System

Create an `attachments` table supporting:

* Users
* Posts
* Products
* Invoices

Include:

* File metadata.
* Storage keys.
* Entity type.
* Entity identifier.
* Creation timestamp.

Design indexes and document the deletion policy.

### 🖆 Exercise: Compare Database Designs

Implement the same comment system using:

* Separate relationship tables.
* A polymorphic type-and-ID association.
* A common parent entity.

Compare:

* Query complexity.
* Referential integrity.
* Schema flexibility.
* Maintenance requirements.

# 🗁 Knowledge Check

### 🖆 Questions

* What is a polymorphic relationship?
* Why are both entity type and entity identifier necessary?
* Why can't a conventional foreign key dynamically reference different tables?
* What is the main integrity risk of a type-and-ID association?
* What does a partial or composite index contribute to polymorphic queries?
* How can a trigger validate a polymorphic reference?
* What is the purpose of a common parent entity?
* How do ORM morph maps improve maintainability?
* Does MongoDB DBRef automatically enforce referential integrity?
* When should a polymorphic association be avoided?

### 🖆 Answers

* It is a relationship where one record can reference different entity types.
* The type identifies the table or collection, while the identifier identifies the record.
* A conventional foreign key references one predefined table.
* The database does not automatically guarantee that the referenced entity exists.
* It improves lookup performance for queries filtering by entity type and identifier.
* A trigger can inspect the type, query the appropriate table, and reject invalid references.
* It provides a shared identity that other tables can reference through ordinary foreign keys.
* They store stable aliases instead of implementation-specific class names.
* No. DBRef is a reference convention, not automatic cross-collection integrity enforcement.
* Avoid it when strict database-level referential integrity or substantially different relationship behavior is required.

# 🗁 Key Takeaways

* Polymorphic associations allow one relationship table to reference multiple entity types.
* A type-and-ID pair is the foundation of the conventional pattern.
* PostgreSQL cannot enforce a normal foreign key across dynamically selected tables.
* Application validation and database triggers can help maintain reference integrity.
* A common parent entity offers an alternative with stronger relational integrity.
* Separate relationship tables remain appropriate when strict foreign-key enforcement is essential.
* Indexing, authorization, deletion policies, and lifecycle management are important parts of the design.
* The best approach depends on the application's integrity requirements and relationship complexity.

# 🗁 Further Reading

* PostgreSQL Documentation — Constraints: <https://www.postgresql.org/docs/current/ddl-constraints.html>
* PostgreSQL Documentation — Triggers: <https://www.postgresql.org/docs/current/triggers.html>
* PostgreSQL Documentation — Indexes: <https://www.postgresql.org/docs/current/indexes.html>
* Laravel Documentation — Eloquent Relationships: <https://laravel.com/docs/eloquent-relationships>
* MongoDB Documentation — Database References: <https://www.mongodb.com/docs/manual/reference/database-references/>
* MongoDB Documentation — Data Modeling: <https://www.mongodb.com/docs/manual/data-modeling/>
