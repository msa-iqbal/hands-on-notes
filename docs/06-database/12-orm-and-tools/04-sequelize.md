# Sequelize

Sequelize is a promise-based Object-Relational Mapping (ORM) library for Node.js. It allows developers to interact with relational databases using JavaScript or TypeScript instead of writing SQL for every database operation.

It supports several relational database systems:

* PostgreSQL
* MySQL
* MariaDB
* SQLite
* Microsoft SQL Server

Sequelize provides models, associations, validations, transactions, migrations, query methods, and connection management.

This document focuses primarily on Sequelize v6, whose API is widely used in existing Node.js applications. Sequelize v7 introduces architectural and API changes, so check the documentation for your installed major version.

### 🖆 What You Will Learn

* Understand Sequelize architecture and core concepts.
* Configure database connections.
* Define models and attributes.
* Perform CRUD operations.
* Create model associations.
* Query and filter records.
* Execute transactions.
* Manage database migrations.
* Improve query performance.
* Integrate Sequelize into a Node.js application.

# 🗁 Sequelize Fundamentals

### 🖆 What Is Sequelize?

Sequelize is an ORM that maps relational database tables to JavaScript model classes.

Instead of manually writing SQL:

```sql
SELECT *
FROM users
WHERE id = 1;
```

You can use Sequelize:

```javascript
const user = await User.findByPk(1);
```

Sequelize translates model operations into SQL queries and returns JavaScript objects representing database records.

### 🖆 How Sequelize Works

Sequelize provides an abstraction layer between an application and a relational database.

```text
Node.js Application
        |
        v
Sequelize Models
        |
        v
Sequelize ORM
        |
        v
Database Driver
        |
        v
Relational Database
```

The main components are:

| Component | Responsibility |
| --- | --- |
| Sequelize instance | Database connection and configuration |
| Model | Represents a database table |
| Attribute | Represents a table column |
| Instance | Represents an individual database record |
| Association | Defines relationships between models |
| Query interface | Provides database operations |
| Transaction | Groups operations into an atomic unit |
| Migration | Manages database schema changes |

### 🖆 Sequelize vs Raw SQL

Raw SQL:

```javascript
const [users] = await sequelize.query(
  "SELECT * FROM users WHERE active = :active",
  {
    replacements: {
      active: true
    },
    type: QueryTypes.SELECT
  }
);
```

Sequelize model query:

```javascript
const users = await User.findAll({
  where: {
    active: true
  }
});
```

Both approaches can execute database queries. Sequelize provides model-level abstractions, while raw SQL offers more direct control over database-specific features.

### 🖆 Supported Database Drivers

Install the appropriate driver for your database.

| Database | Driver |
| --- | --- |
| PostgreSQL | `pg` and `pg-hstore` |
| MySQL | `mysql2` |
| MariaDB | `mariadb` |
| SQLite | `sqlite3` |
| Microsoft SQL Server | `tedious` |

Install only the driver required by your application.

# 🗁 Installing Sequelize

### 🖆 Create a Node.js Project

Create a project directory:

```bash
mkdir sequelize-app
cd sequelize-app
```

Initialize npm:

```bash
npm init -y
```

### 🖆 Install Sequelize

Install Sequelize v6:

```bash
npm install sequelize@^6
```

For PostgreSQL:

```bash
npm install pg pg-hstore
```

For MySQL:

```bash
npm install mysql2
```

For SQLite:

```bash
npm install sqlite3
```

### 🖆 Suggested Project Structure

A modular project structure helps separate database configuration, models, migrations, and application logic.

```text
sequelize-app/
│
├── src/
│   ├── config/
│   │   └── database.js
│   │
│   ├── models/
│   │   ├── index.js
│   │   └── user.model.js
│   │
│   ├── repositories/
│   │   └── user.repository.js
│   │
│   ├── services/
│   │   └── user.service.js
│   │
│   ├── controllers/
│   │   └── user.controller.js
│   │
│   └── app.js
│
├── migrations/
├── seeders/
├── .env
├── .sequelizerc
└── package.json
```

The structure is flexible. Small applications may use fewer directories, while larger applications benefit from separating persistence, business logic, and HTTP handling.

# 🗁 Database Configuration

### 🖆 Creating a Sequelize Instance

A Sequelize instance represents the application's database connection configuration and connection pool.

Create `src/config/database.js`:

```javascript
const { Sequelize } = require("sequelize");

const sequelize = new Sequelize(
  process.env.DB_NAME,
  process.env.DB_USER,
  process.env.DB_PASSWORD,
  {
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT || 5432),
    dialect: "postgres",
    logging: false,
    pool: {
      max: 10,
      min: 0,
      acquire: 30000,
      idle: 10000
    }
  }
);

module.exports = sequelize;
```

### 🖆 Environment Variables

Create a `.env` file:

```env
DB_NAME=application_db
DB_USER=postgres
DB_PASSWORD=secret
DB_HOST=localhost
DB_PORT=5432
```

Install dotenv:

```bash
npm install dotenv
```

Load environment variables before initializing the database:

```javascript
require("dotenv").config();

const sequelize = require("./config/database");
```

Do not commit real credentials to source control.

### 🖆 Testing the Connection

Use `authenticate()` to verify that Sequelize can connect to the database.

```javascript
const sequelize = require("./config/database");

async function connectDatabase() {
  try {
    await sequelize.authenticate();

    console.log("Database connection established.");
  } catch (error) {
    console.error("Database connection failed:", error);
    process.exit(1);
  }
}

module.exports = connectDatabase;
```

`authenticate()` checks the connection. It does not create or synchronize database tables.

### 🖆 Closing the Connection

Close the connection pool when the application shuts down.

```javascript
await sequelize.close();
```

In a long-running application, normally keep the Sequelize instance alive for the lifetime of the process.

# 🗁 Sequelize Models

### 🖆 What Is a Model?

A Sequelize model represents a database table.

A model defines:

* Table name.
* Column names.
* Column data types.
* Primary keys.
* Constraints.
* Default values.
* Validations.
* Model-level configuration.

For example, a `User` model can represent a `users` table.

### 🖆 Defining a Model

Create `src/models/user.model.js`:

```javascript
const { DataTypes } = require("sequelize");
const sequelize = require("../config/database");

const User = sequelize.define(
  "User",
  {
    id: {
      type: DataTypes.INTEGER,
      primaryKey: true,
      autoIncrement: true
    },

    name: {
      type: DataTypes.STRING(100),
      allowNull: false
    },

    email: {
      type: DataTypes.STRING(150),
      allowNull: false,
      unique: true
    },

    active: {
      type: DataTypes.BOOLEAN,
      defaultValue: true
    }
  },
  {
    tableName: "users",
    timestamps: true
  }
);

module.exports = User;
```

Sequelize models can be defined using `sequelize.define()` or by extending `Model`.

### 🖆 Understanding Model Attributes

| Attribute | Purpose |
| --- | --- |
| `type` | Defines the database data type |
| `primaryKey` | Marks a primary key |
| `autoIncrement` | Enables automatic numeric generation |
| `allowNull` | Controls NULL values |
| `unique` | Creates a uniqueness constraint |
| `defaultValue` | Defines a default value |
| `validate` | Defines application-level validation rules |
| `references` | Defines a foreign key reference |

### 🖆 Common Sequelize Data Types

| Sequelize Data Type | Typical Database Representation |
| --- | --- |
| `DataTypes.STRING` | VARCHAR |
| `DataTypes.TEXT` | TEXT |
| `DataTypes.INTEGER` | INTEGER |
| `DataTypes.BIGINT` | BIGINT |
| `DataTypes.FLOAT` | FLOAT |
| `DataTypes.DOUBLE` | DOUBLE PRECISION or equivalent |
| `DataTypes.DECIMAL` | DECIMAL |
| `DataTypes.BOOLEAN` | BOOLEAN or dialect equivalent |
| `DataTypes.DATE` | Timestamp or datetime |
| `DataTypes.DATEONLY` | DATE |
| `DataTypes.JSON` | JSON where supported |
| `DataTypes.UUID` | UUID where supported |

Actual SQL types and capabilities depend on the database dialect.

### 🖆 Model Options

Sequelize provides options to customize model behavior.

```javascript
const Product = sequelize.define(
  "Product",
  {
    name: {
      type: DataTypes.STRING,
      allowNull: false
    },

    price: {
      type: DataTypes.DECIMAL(10, 2),
      allowNull: false
    }
  },
  {
    tableName: "products",
    timestamps: true,
    underscored: true,
    paranoid: false,
    freezeTableName: true
  }
);
```

Important options:

| Option | Description |
| --- | --- |
| `tableName` | Explicit database table name |
| `timestamps` | Automatically manages timestamps |
| `underscored` | Uses snake_case column names for automatically generated attributes |
| `paranoid` | Enables soft deletion |
| `freezeTableName` | Prevents automatic table-name pluralization |
| `createdAt` | Configures the creation timestamp attribute |
| `updatedAt` | Configures the update timestamp attribute |

### 🖆 Timestamps

By default, Sequelize adds:

* `createdAt`
* `updatedAt`

Example:

```javascript
const User = sequelize.define("User", {
  name: DataTypes.STRING
});
```

When timestamps are enabled, Sequelize manages these fields during supported create and update operations.

Disable timestamps when they are not needed:

```javascript
{
  timestamps: false
}
```

### 🖆 Custom Primary Keys

A primary key does not have to be an auto-incrementing integer.

```javascript
const { randomUUID } = require("crypto");

const User = sequelize.define("User", {
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },

  name: DataTypes.STRING
});
```

UUIDs can be useful when identifiers need to be generated independently of a central database sequence.

# 🗁 CRUD Operations

CRUD represents the four fundamental database operations:

* Create
* Read
* Update
* Delete

Sequelize provides model methods for these operations.

### 🖆 Create Records

Use `create()` to insert a record.

```javascript
const user = await User.create({
  name: "Muhammad",
  email: "muhammad@example.com"
});

console.log(user.id);
```

Sequelize generates an INSERT statement and returns the created model instance.

### 🖆 Create Multiple Records

Use `bulkCreate()`:

```javascript
const users = await User.bulkCreate([
  {
    name: "Ali",
    email: "ali@example.com"
  },
  {
    name: "Ahmed",
    email: "ahmed@example.com"
  }
]);
```

For bulk operations, understand the dialect's behavior and the options available for validation and duplicate handling.

```javascript
await User.bulkCreate(records, {
  validate: true
});
```

### 🖆 Find All Records

Use `findAll()`:

```javascript
const users = await User.findAll();

console.log(users);
```

### 🖆 Find a Record by Primary Key

Use `findByPk()`:

```javascript
const user = await User.findByPk(1);

if (!user) {
  throw new Error("User not found");
}
```

### 🖆 Find One Record

Use `findOne()`:

```javascript
const user = await User.findOne({
  where: {
    email: "muhammad@example.com"
  }
});
```

`findOne()` returns the first matching record or `null`.

Without an explicit order, the first matching record is not guaranteed to be a particular row.

### 🖆 Update Records

Use `update()`:

```javascript
const [affectedRows] = await User.update(
  {
    name: "Muhammad Iqbal"
  },
  {
    where: {
      id: 1
    }
  }
);

console.log(affectedRows);
```

The return value includes the number of affected rows. Returning updated records is dialect-dependent and requires appropriate options.

You can also update an individual instance:

```javascript
const user = await User.findByPk(1);

if (user) {
  user.name = "Updated Name";

  await user.save();
}
```

### 🖆 Delete Records

Use `destroy()`:

```javascript
const deletedRows = await User.destroy({
  where: {
    id: 1
  }
});
```

Delete all matching records:

```javascript
await User.destroy({
  where: {
    active: false
  }
});
```

An unrestricted `destroy()` can delete every matching row, including all rows when no condition is supplied. Use conditions deliberately.

### 🖆 Save and Reload Instances

Save changes:

```javascript
const user = await User.findByPk(1);

user.name = "New Name";

await user.save();
```

Reload the instance from the database:

```javascript
await user.reload();
```

These instance methods are useful when working with individual records.

# 🗁 Querying and Filtering

### 🖆 The Where Option

Sequelize uses the `where` option to filter records.

```javascript
const users = await User.findAll({
  where: {
    active: true
  }
});
```

Multiple properties normally use AND semantics.

```javascript
const users = await User.findAll({
  where: {
    active: true,
    role: "admin"
  }
});
```

Equivalent logical condition:

```sql
WHERE active = true
  AND role = 'admin'
```

### 🖆 Comparison Operators

Sequelize provides operators through `Op`.

```javascript
const { Op } = require("sequelize");
```

Greater than:

```javascript
const products = await Product.findAll({
  where: {
    price: {
      [Op.gt]: 100
    }
  }
});
```

Common operators:

| Operator | Meaning |
| --- | --- |
| `Op.eq` | Equal |
| `Op.ne` | Not equal |
| `Op.gt` | Greater than |
| `Op.gte` | Greater than or equal |
| `Op.lt` | Less than |
| `Op.lte` | Less than or equal |
| `Op.in` | Matches a list |
| `Op.notIn` | Does not match a list |
| `Op.between` | Between two values |
| `Op.notBetween` | Outside a range |
| `Op.like` | SQL LIKE |
| `Op.iLike` | Case-insensitive LIKE in supported dialects |
| `Op.is` | IS comparison |
| `Op.not` | Negation |

### 🖆 IN Operator

```javascript
const users = await User.findAll({
  where: {
    id: {
      [Op.in]: [1, 2, 3]
    }
  }
});
```

### 🖆 BETWEEN Operator

```javascript
const products = await Product.findAll({
  where: {
    price: {
      [Op.between]: [100, 500]
    }
  }
});
```

### 🖆 LIKE Operator

```javascript
const users = await User.findAll({
  where: {
    name: {
      [Op.like]: "%Muhammad%"
    }
  }
});
```

For PostgreSQL, use `Op.iLike` for case-insensitive matching:

```javascript
const users = await User.findAll({
  where: {
    name: {
      [Op.iLike]: "%muhammad%"
    }
  }
});
```

### 🖆 OR Conditions

```javascript
const users = await User.findAll({
  where: {
    [Op.or]: [
      { role: "admin" },
      { role: "manager" }
    ]
  }
});
```

### 🖆 Combining AND and OR

```javascript
const users = await User.findAll({
  where: {
    active: true,

    [Op.or]: [
      { role: "admin" },
      { role: "manager" }
    ]
  }
});
```

This represents:

```sql
WHERE active = true
  AND (
    role = 'admin'
    OR role = 'manager'
  )
```

### 🖆 NULL Conditions

Use `null` for SQL NULL comparisons:

```javascript
const users = await User.findAll({
  where: {
    deletedAt: null
  }
});
```

This produces an IS NULL condition.

# 🗁 Sorting and Pagination

### 🖆 Ordering Records

Use `order`:

```javascript
const users = await User.findAll({
  order: [
    ["createdAt", "DESC"]
  ]
});
```

Multiple ordering conditions:

```javascript
const users = await User.findAll({
  order: [
    ["role", "ASC"],
    ["createdAt", "DESC"]
  ]
});
```

### 🖆 Limit and Offset

Use `limit` and `offset` for pagination:

```javascript
const users = await User.findAll({
  limit: 10,
  offset: 20
});
```

This retrieves up to ten records after skipping the first twenty.

### 🖆 Pagination with Count

Use `findAndCountAll()`:

```javascript
const result = await User.findAndCountAll({
  where: {
    active: true
  },

  limit: 10,
  offset: 0,

  order: [
    ["createdAt", "DESC"]
  ]
});

console.log(result.count);
console.log(result.rows);
```

The result contains:

* `count`: Total matching count under the query's counting semantics.
* `rows`: Records returned for the requested page.

With grouping, the count can have a different shape. When joins or grouped queries are involved, inspect the generated SQL and count behavior.

### 🖆 Offset Pagination Limitations

Large offsets can become expensive because the database may need to process and discard many preceding rows.

For large datasets, keyset pagination is often more efficient.

Example using an ordered ID:

```javascript
const users = await User.findAll({
  where: {
    id: {
      [Op.gt]: lastSeenId
    }
  },

  order: [
    ["id", "ASC"]
  ],

  limit: 20
});
```

For non-unique sort columns, use a stable tie-breaker such as a primary key and construct the corresponding compound cursor condition.

# 🗁 Selecting Attributes

### 🖆 Selecting Specific Columns

Use `attributes`:

```javascript
const users = await User.findAll({
  attributes: [
    "id",
    "name",
    "email"
  ]
});
```

This avoids retrieving unnecessary columns.

### 🖆 Excluding Columns

```javascript
const users = await User.findAll({
  attributes: {
    exclude: [
      "password",
      "updatedAt"
    ]
  }
});
```

Explicitly select fields intended for API responses. Excluding a sensitive field in one query does not guarantee that other queries will exclude it.

### 🖆 Aliasing Attributes

```javascript
const users = await User.findAll({
  attributes: [
    "id",
    ["name", "fullName"]
  ]
});
```

The returned result exposes the selected field under the alias.

### 🖆 Aggregate Functions

Sequelize supports database aggregate functions through `fn()` and `col()`.

```javascript
const { fn, col } = require("sequelize");

const result = await User.findAll({
  attributes: [
    [fn("COUNT", col("id")), "userCount"]
  ],

  raw: true
});
```

Other common aggregate functions include:

* `COUNT`
* `SUM`
* `AVG`
* `MIN`
* `MAX`

Database-specific functions may require raw SQL or dialect-specific expressions.

# 🗁 Associations and Relationships

Associations define relationships between Sequelize models.

Sequelize supports:

* One-to-One
* One-to-Many
* Many-to-Many

### 🖆 One-to-One Relationship

Use `hasOne()` and `belongsTo()`.

Example: A user has one profile.

```javascript
User.hasOne(Profile, {
  foreignKey: "userId"
});

Profile.belongsTo(User, {
  foreignKey: "userId"
});
```

The `profiles` table contains the foreign key.

Conceptually:

```text
users
-----
id
name

profiles
--------
id
userId
bio
```

A unique constraint on `profiles.userId` is necessary to enforce a true one-to-one relationship at the database level.

### 🖆 One-to-Many Relationship

Example: A user can create multiple posts.

```javascript
User.hasMany(Post, {
  foreignKey: "userId"
});

Post.belongsTo(User, {
  foreignKey: "userId"
});
```

The foreign key belongs to the `posts` table.

```text
users
-----
id
name

posts
-----
id
title
userId
```

One user can have multiple posts, while each post references one user.

### 🖆 Many-to-Many Relationship

Example: Students can enroll in multiple courses, and each course can have multiple students.

```javascript
Student.belongsToMany(Course, {
  through: Enrollment,
  foreignKey: "studentId"
});

Course.belongsToMany(Student, {
  through: Enrollment,
  foreignKey: "courseId"
});
```

The junction model:

```javascript
const Enrollment = sequelize.define(
  "Enrollment",
  {
    studentId: {
      type: DataTypes.INTEGER,
      primaryKey: true
    },

    courseId: {
      type: DataTypes.INTEGER,
      primaryKey: true
    }
  },
  {
    tableName: "enrollments",
    timestamps: false
  }
);
```

A composite primary key prevents duplicate student-course pairs.

### 🖆 Association Aliases

Aliases help when a model has multiple relationships with another model.

```javascript
User.hasMany(Post, {
  as: "posts",
  foreignKey: "authorId"
});

Post.belongsTo(User, {
  as: "author",
  foreignKey: "authorId"
});
```

When querying associations, use the alias:

```javascript
const users = await User.findAll({
  include: [
    {
      model: Post,
      as: "posts"
    }
  ]
});
```

Association aliases must match the aliases used in model definitions.

# 🗁 Eager Loading and Lazy Loading

### 🖆 Eager Loading

Eager loading retrieves associated records as part of a query using `include`.

```javascript
const users = await User.findAll({
  include: [
    {
      model: Post,
      as: "posts"
    }
  ]
});
```

This allows application code to access associated posts without issuing a separate query for every user.

Sequelize commonly generates JOIN-based SQL for eager loading.

### 🖆 Selecting Associated Attributes

```javascript
const users = await User.findAll({
  include: [
    {
      model: Post,
      as: "posts",
      attributes: [
        "id",
        "title"
      ]
    }
  ]
});
```

### 🖆 Filtering Associated Records

```javascript
const users = await User.findAll({
  include: [
    {
      model: Post,
      as: "posts",
      where: {
        published: true
      },
      required: false
    }
  ]
});
```

`required: false` requests outer-join behavior, allowing users without matching published posts to remain in the result.

When `required` is true, Sequelize uses inner-join behavior for that include. An include with a `where` condition commonly becomes required by default unless configured otherwise.

### 🖆 Lazy Loading

Lazy loading retrieves associated records separately when needed.

```javascript
const user = await User.findByPk(1);

const posts = await user.getPosts();
```

Sequelize generates association accessor methods such as:

* `getPosts()`
* `setPosts()`
* `addPost()`
* `addPosts()`
* `removePost()`
* `countPosts()`

The exact methods depend on the association type and alias.

### 🖆 Avoiding the N+1 Query Problem

Consider:

```javascript
const users = await User.findAll();

for (const user of users) {
  const posts = await user.getPosts();

  console.log(posts);
}
```

If there are 100 users, this can execute 101 queries:

* One query to retrieve users.
* One additional query per user.

Prefer eager loading when the associated data is needed for all retrieved records:

```javascript
const users = await User.findAll({
  include: [
    {
      model: Post,
      as: "posts"
    }
  ]
});
```

Eager loading is not automatically faster in every situation. Large joined result sets can create duplication and memory overhead, so inspect query plans and result sizes.

# 🗁 Model Validations and Constraints

### 🖆 Model Validation

Sequelize supports application-level validation.

```javascript
const User = sequelize.define("User", {
  email: {
    type: DataTypes.STRING,
    allowNull: false,

    validate: {
      isEmail: true,
      notEmpty: true
    }
  },

  age: {
    type: DataTypes.INTEGER,

    validate: {
      min: 18,
      max: 100
    }
  }
});
```

Validations run in Sequelize before the database operation.

### 🖆 Common Validators

| Validator | Purpose |
| --- | --- |
| `isEmail` | Validates email format |
| `isUrl` | Validates URL format |
| `isInt` | Requires an integer |
| `isNumeric` | Requires numeric input |
| `isAlpha` | Allows alphabetic characters |
| `notEmpty` | Rejects empty strings |
| `len` | Validates string length |
| `min` | Defines a minimum value |
| `max` | Defines a maximum value |
| `isIn` | Restricts values to a list |

### 🖆 Database Constraints

Constraints are enforced by the database itself.

```javascript
const User = sequelize.define("User", {
  email: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true
  }
});
```

Common database constraints include:

* Primary key.
* Foreign key.
* Unique.
* Not null.
* Check constraints.

Application validation improves error handling, but database constraints remain essential for data integrity, especially when multiple applications or processes access the same database.

# 🗁 Soft Deletion

### 🖆 What Is Soft Deletion?

Soft deletion marks a record as deleted instead of physically removing it.

Sequelize supports this through paranoid models.

```javascript
const User = sequelize.define(
  "User",
  {
    name: DataTypes.STRING,
    email: DataTypes.STRING
  },
  {
    paranoid: true,
    timestamps: true
  }
);
```

Sequelize adds a `deletedAt` timestamp column.

### 🖆 Soft Delete

```javascript
await User.destroy({
  where: {
    id: 1
  }
});
```

The record remains in the database, but Sequelize marks its `deletedAt` field.

### 🖆 Retrieve Deleted Records

```javascript
const users = await User.findAll({
  paranoid: false
});
```

### 🖆 Restore a Deleted Record

```javascript
await User.restore({
  where: {
    id: 1
  }
});
```

### 🖆 Permanent Deletion

Use `force: true`:

```javascript
await User.destroy({
  where: {
    id: 1
  },
  force: true
});
```

Soft deletion changes query behavior, but it does not automatically solve retention, privacy, or data-cleanup requirements. Database constraints and uniqueness rules must also account for deleted records.

# 🗁 Raw SQL Queries

### 🖆 Why Use Raw SQL?

ORM abstractions are useful for common operations, but complex queries may be easier to express using SQL.

Sequelize provides `sequelize.query()`.

```javascript
const { QueryTypes } = require("sequelize");

const users = await sequelize.query(
  "SELECT * FROM users",
  {
    type: QueryTypes.SELECT
  }
);
```

### 🖆 Parameterized Queries

Use replacements or bind parameters to safely pass values.

```javascript
const users = await sequelize.query(
  "SELECT * FROM users WHERE active = :active",
  {
    replacements: {
      active: true
    },
    type: QueryTypes.SELECT
  }
);
```

Bind parameters:

```javascript
const users = await sequelize.query(
  "SELECT * FROM users WHERE email = $email",
  {
    bind: {
      email: "user@example.com"
    },
    type: QueryTypes.SELECT
  }
);
```

Parameterized queries help prevent SQL injection through values.

They do not safely parameterize SQL identifiers such as table names, column names, or sort directions. Validate or allowlist dynamic identifiers.

### 🖆 Query Types

Common query types include:

* `QueryTypes.SELECT`
* `QueryTypes.INSERT`
* `QueryTypes.UPDATE`
* `QueryTypes.DELETE`
* `QueryTypes.BULKUPDATE`
* `QueryTypes.BULKDELETE`

The result structure depends on the query type and dialect.

# 🗁 Transactions

### 🖆 What Is a Transaction?

A transaction groups multiple database operations into one logical unit.

A transaction should satisfy the ACID properties:

* Atomicity
* Consistency
* Isolation
* Durability

Example: Transferring money between two bank accounts requires both balance updates to succeed together.

### 🖆 Managed Transactions

A managed transaction automatically commits when its callback completes successfully and rolls back when the callback throws an error.

```javascript
await sequelize.transaction(async (transaction) => {
  await Account.decrement(
    "balance",
    {
      by: 100,
      where: {
        id: 1
      },
      transaction
    }
  );

  await Account.increment(
    "balance",
    {
      by: 100,
      where: {
        id: 2
      },
      transaction
    }
  );
});
```

The transaction object must be passed to every operation that belongs to the transaction.

### 🖆 Transaction with Explicit Options

```javascript
await sequelize.transaction(
  {
    isolationLevel:
      Transaction.ISOLATION_LEVELS.READ_COMMITTED
  },
  async (transaction) => {
    await User.create(
      {
        name: "Ali",
        email: "ali@example.com"
      },
      {
        transaction
      }
    );
  }
);
```

Import `Transaction` from Sequelize:

```javascript
const {
  Sequelize,
  Transaction
} = require("sequelize");
```

Supported isolation levels depend on the database dialect.

### 🖆 Unmanaged Transactions

An unmanaged transaction gives explicit control over commit and rollback.

```javascript
const transaction = await sequelize.transaction();

try {
  await User.create(
    {
      name: "Ali",
      email: "ali@example.com"
    },
    {
      transaction
    }
  );

  await transaction.commit();
} catch (error) {
  await transaction.rollback();

  throw error;
}
```

Managed transactions are generally easier to maintain because their lifecycle is handled through the callback.

### 🖆 Transaction Best Practices

* Keep transactions as short as possible.
* Pass the transaction object to every participating query.
* Avoid external API calls while holding database locks.
* Choose isolation levels based on consistency requirements.
* Handle deadlocks and transient failures with controlled retries.
* Avoid unnecessary nested transaction structures.
* Use database constraints to protect important invariants.

# 🗁 Migrations

### 🖆 What Are Migrations?

Migrations are version-controlled scripts that modify database schemas over time.

They allow teams to apply database changes consistently across environments.

Common migration operations include:

* Create tables.
* Add columns.
* Remove columns.
* Change column types.
* Add indexes.
* Add constraints.
* Rename tables.

### 🖆 Installing Sequelize CLI

For Sequelize v6 projects, install the CLI:

```bash
npm install --save-dev sequelize-cli
```

Initialize the project:

```bash
npx sequelize-cli init
```

This generates directories such as:

```text
config/
models/
migrations/
seeders/
```

### 🖆 Creating a Migration

```bash
npx sequelize-cli migration:generate --name create-users
```

Example migration:

```javascript
"use strict";

module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.createTable("users", {
      id: {
        type: Sequelize.INTEGER,
        primaryKey: true,
        autoIncrement: true,
        allowNull: false
      },

      name: {
        type: Sequelize.STRING(100),
        allowNull: false
      },

      email: {
        type: Sequelize.STRING(150),
        allowNull: false,
        unique: true
      },

      createdAt: {
        type: Sequelize.DATE,
        allowNull: false
      },

      updatedAt: {
        type: Sequelize.DATE,
        allowNull: false
      }
    });
  },

  async down(queryInterface) {
    await queryInterface.dropTable("users");
  }
};
```

### 🖆 Running Migrations

```bash
npx sequelize-cli db:migrate
```

The CLI tracks executed migrations in its metadata table.

### 🖆 Reverting a Migration

Undo the latest migration:

```bash
npx sequelize-cli db:migrate:undo
```

Undo all migrations:

```bash
npx sequelize-cli db:migrate:undo:all
```

### 🖆 Generating Models and Migrations

```bash
npx sequelize-cli model:generate \
  --name User \
  --attributes name:string,email:string
```

This generates a model and a migration.

Review generated files before applying them. Generated definitions may need additional constraints, indexes, defaults, and naming adjustments.

### 🖆 Migration Best Practices

* Commit migration files to version control.
* Do not modify migrations already applied in shared environments.
* Review SQL generated by migration operations.
* Use explicit migrations instead of production schema synchronization.
* Back up important data before destructive schema changes.
* Make production changes compatible with currently running application versions.
* Prefer expand-and-contract migrations for changes that require zero-downtime deployment.

### 🖆 Expand-and-Contract Migration

A safer strategy for changing a production column:

1. Add the new column without removing the old one.
2. Deploy application code that can work with both columns.
3. Backfill existing records.
4. Switch application reads and writes to the new column.
5. Verify that old-column usage has stopped.
6. Remove the old column in a later migration.

This reduces deployment-time compatibility problems.

# 🗁 Seeders

### 🖆 What Are Seeders?

Seeders insert initial or sample data into a database.

They are useful for:

* Development data.
* Testing fixtures.
* Initial configuration records.
* Reference data.

### 🖆 Creating a Seeder

```bash
npx sequelize-cli seed:generate --name demo-users
```

Example:

```javascript
"use strict";

module.exports = {
  async up(queryInterface) {
    await queryInterface.bulkInsert("users", [
      {
        name: "Ali",
        email: "ali@example.com",
        createdAt: new Date(),
        updatedAt: new Date()
      },
      {
        name: "Ahmed",
        email: "ahmed@example.com",
        createdAt: new Date(),
        updatedAt: new Date()
      }
    ]);
  },

  async down(queryInterface) {
    await queryInterface.bulkDelete(
      "users",
      {
        email: [
          "ali@example.com",
          "ahmed@example.com"
        ]
      }
    );
  }
};
```

The exact `where` syntax and behavior should be checked for the installed Sequelize CLI and dialect. For reliable rollback, use stable identifiers or another explicit selection strategy.

### 🖆 Running Seeders

```bash
npx sequelize-cli db:seed:all
```

Undo the most recent seeder:

```bash
npx sequelize-cli db:seed:undo
```

Undo all seeders:

```bash
npx sequelize-cli db:seed:undo:all
```

Seeders are not necessarily executed automatically when migrations run. Manage them as a separate deployment step.

# 🗁 Sequelize Hooks

### 🖆 What Are Hooks?

Hooks are lifecycle callbacks executed around model operations.

Examples include:

* Before creating a record.
* After creating a record.
* Before updating a record.
* After deleting a record.

### 🖆 Defining Hooks

```javascript
const User = sequelize.define(
  "User",
  {
    name: DataTypes.STRING,
    email: DataTypes.STRING
  },
  {
    hooks: {
      beforeCreate: async (user) => {
        user.email = user.email.toLowerCase();
      }
    }
  }
);
```

### 🖆 Common Hooks

| Hook | Execution |
| --- | --- |
| `beforeValidate` | Before validation |
| `afterValidate` | After validation |
| `beforeCreate` | Before insertion |
| `afterCreate` | After insertion |
| `beforeUpdate` | Before update |
| `afterUpdate` | After update |
| `beforeDestroy` | Before deletion |
| `afterDestroy` | After deletion |
| `beforeSave` | Before create or update save |
| `afterSave` | After create or update save |

### 🖆 Global Hooks

Hooks can also be configured on the Sequelize instance.

```javascript
sequelize.addHook(
  "beforeCreate",
  "normalizeEmail",
  async (instance) => {
    if (instance.email) {
      instance.email = instance.email.toLowerCase();
    }
  }
);
```

### 🖆 Hook Limitations

Bulk operations may execute bulk hooks instead of individual instance hooks.

For example:

```javascript
await User.update(
  { active: false },
  {
    where: {
      role: "temporary"
    }
  }
);
```

This does not automatically execute every individual instance's `beforeUpdate` hook.

Use `individualHooks: true` when individual hooks are necessary, understanding that this may require loading and processing individual records.

Do not rely on hooks as the only enforcement mechanism for critical database integrity rules.

# 🗁 Scopes

### 🖆 What Are Scopes?

Scopes are reusable model query configurations.

They help centralize common filters and query options.

### 🖆 Defining Scopes

```javascript
const User = sequelize.define(
  "User",
  {
    name: DataTypes.STRING,
    active: DataTypes.BOOLEAN,
    role: DataTypes.STRING
  },
  {
    defaultScope: {
      attributes: {
        exclude: ["password"]
      }
    },

    scopes: {
      active: {
        where: {
          active: true
        }
      },

      administrators: {
        where: {
          role: "admin"
        }
      }
    }
  }
);
```

### 🖆 Using Scopes

```javascript
const users = await User.scope("active").findAll();
```

Combine scopes:

```javascript
const administrators = await User.scope(
  "active",
  "administrators"
).findAll();
```

Remove default and named scopes:

```javascript
const users = await User.unscoped().findAll();
```

Scopes improve reuse, but they should not be treated as an authorization boundary. Access-control decisions must be enforced by application authorization logic and, where appropriate, database permissions.

# 🗁 Connection Pooling

### 🖆 What Is Connection Pooling?

Opening a database connection for every request is expensive.

Sequelize maintains a pool of reusable database connections.

Example:

```javascript
const sequelize = new Sequelize(
  database,
  username,
  password,
  {
    dialect: "postgres",

    pool: {
      max: 10,
      min: 2,
      acquire: 30000,
      idle: 10000
    }
  }
);
```

### 🖆 Pool Configuration

| Option | Description |
| --- | --- |
| `max` | Maximum connections in the pool |
| `min` | Minimum connections maintained |
| `acquire` | Maximum time to acquire a connection |
| `idle` | Time before an unused connection may be released |

### 🖆 Pool Sizing

Suppose an application has four Node.js instances and each instance allows ten database connections.

```text
4 Application Instances
        |
        v
4 Connection Pools
        |
        v
10 Connections Per Pool
        |
        v
40 Potential Connections
```

The database must be able to handle the combined connection demand from all application instances and other clients.

Pool sizing should consider:

* Database connection limits.
* Number of application instances.
* Query execution time.
* Concurrent workload.
* Connection usage by background workers.
* Whether an external connection pooler is used.

# 🗁 Performance Optimization

### 🖆 Avoid SELECT *

Retrieve only the columns required by the application.

```javascript
const users = await User.findAll({
  attributes: [
    "id",
    "name",
    "email"
  ]
});
```

Reducing unnecessary data transfer can improve query efficiency.

### 🖆 Use Appropriate Indexes

Indexes improve lookup performance when they match query patterns.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

This can improve queries filtering by email:

```javascript
const user = await User.findOne({
  where: {
    email: "user@example.com"
  }
});
```

Indexes also increase storage requirements and write costs. Measure before adding them.

### 🖆 Avoid N+1 Queries

Use eager loading for required associations rather than issuing queries inside loops.

### 🖆 Use Pagination

Avoid retrieving an entire large table when only a small page is required.

### 🖆 Use Bulk Operations

When inserting many records, `bulkCreate()` can reduce the number of database round trips.

### 🖆 Use Raw Queries When Appropriate

Complex aggregations, recursive queries, specialized database functions, and dialect-specific features may be more efficient or clearer in SQL.

### 🖆 Inspect Generated SQL

Enable query logging during development:

```javascript
const sequelize = new Sequelize(
  database,
  username,
  password,
  {
    dialect: "postgres",
    logging: console.log
  }
);
```

For more control:

```javascript
logging: (sql, timing) => {
  console.log({
    sql,
    timing
  });
},

benchmark: true
```

Use database-native tools such as PostgreSQL `EXPLAIN ANALYZE` to understand execution plans and identify bottlenecks.

# 🗁 Error Handling

### 🖆 Common Sequelize Errors

| Error | Meaning |
| --- | --- |
| `SequelizeValidationError` | Model validation failed |
| `SequelizeUniqueConstraintError` | Unique constraint violation |
| `SequelizeForeignKeyConstraintError` | Foreign key constraint violation |
| `SequelizeDatabaseError` | Database execution error |
| `SequelizeConnectionError` | Database connection error |
| `SequelizeTimeoutError` | Connection acquisition or query timeout, depending on context |

### 🖆 Handling Validation Errors

```javascript
try {
  await User.create({
    name: "",
    email: "invalid-email"
  });
} catch (error) {
  if (error.name === "SequelizeValidationError") {
    const messages = error.errors.map(
      (item) => item.message
    );

    console.error(messages);
  } else {
    throw error;
  }
}
```

### 🖆 Handling Unique Constraint Errors

```javascript
try {
  await User.create({
    name: "Ali",
    email: "existing@example.com"
  });
} catch (error) {
  if (error.name === "SequelizeUniqueConstraintError") {
    console.error("Email already exists.");
  } else {
    throw error;
  }
}
```

Validation performed by the application does not replace database constraints. Concurrent requests can still attempt to insert the same unique value, so the database constraint must remain authoritative.

# 🗁 Sequelize in an Express Application

### 🖆 Database Model

Assume the `User` model has already been defined.

```javascript
const User = require("./models/user.model");
```

### 🖆 Express Controller

```javascript
const User = require("../models/user.model");

async function getUsers(req, res, next) {
  try {
    const users = await User.findAll({
      attributes: [
        "id",
        "name",
        "email"
      ],

      order: [
        ["createdAt", "DESC"]
      ]
    });

    res.json({
      data: users
    });
  } catch (error) {
    next(error);
  }
}

async function createUser(req, res, next) {
  try {
    const user = await User.create({
      name: req.body.name,
      email: req.body.email
    });

    res.status(201).json({
      data: user
    });
  } catch (error) {
    next(error);
  }
}

module.exports = {
  getUsers,
  createUser
};
```

### 🖆 Application Startup

```javascript
require("dotenv").config();

const express = require("express");
const sequelize = require("./config/database");

const app = express();

app.use(express.json());

async function startServer() {
  try {
    await sequelize.authenticate();

    console.log("Database connected.");

    app.listen(3000, () => {
      console.log("Server running on port 3000");
    });
  } catch (error) {
    console.error("Application startup failed:", error);
    process.exit(1);
  }
}

startServer();
```

In production, apply migrations as a controlled deployment step before starting application instances. Do not rely on automatic schema synchronization to manage production database changes.

# 🗁 Sequelize vs Prisma vs TypeORM

These ORMs solve similar problems but have different design philosophies.

| Feature | Sequelize | Prisma | TypeORM |
| --- | --- | --- | --- |
| Primary language | JavaScript / TypeScript | JavaScript / TypeScript | JavaScript / TypeScript |
| Data modeling | JavaScript models | Prisma schema | Decorators or EntitySchema |
| Query API | Model methods | Generated client | Repositories and QueryBuilder |
| Migrations | Sequelize CLI | Prisma Migrate | TypeORM CLI |
| Relations | Associations | Schema relations | Entity relations |
| Raw SQL | Supported | Supported | Supported |
| Runtime abstraction | Model-based ORM | Generated database client | Entity-based ORM |
| TypeScript experience | Available, with varying inference | Strong generated typing | Decorator-based typing |

### 🖆 When to Choose Sequelize

Sequelize is useful when:

* Working with an existing Sequelize application.
* Building Node.js applications with relational databases.
* Using JavaScript-first model definitions.
* Needing established associations and query APIs.
* Working in an ecosystem where Sequelize CLI is already integrated.

### 🖆 When to Choose Prisma

Prisma may be preferable when:

* Strong generated TypeScript types are a priority.
* A declarative schema is preferred.
* Developer experience and autocomplete are major concerns.
* The team prefers Prisma's generated query API.

### 🖆 When to Choose TypeORM

TypeORM may be preferable when:

* Entity-based modeling is important.
* Decorators fit the project's architecture.
* Repository and EntityManager patterns are preferred.
* The application already uses TypeORM conventions.

There is no universally best ORM. Database capabilities, team familiarity, application requirements, query complexity, and long-term maintenance should guide the decision.

# 🗁 Best Practices

### 🖆 Model Design

* Define explicit table and column names when consistency matters.
* Use appropriate data types.
* Define primary keys and foreign keys.
* Add unique constraints for business rules.
* Keep model definitions aligned with database migrations.
* Avoid using models as substitutes for domain-level business logic.

### 🖆 Query Design

* Retrieve only necessary attributes.
* Use appropriate filtering and ordering.
* Add pagination to large result sets.
* Avoid N+1 queries.
* Use parameterized raw SQL.
* Inspect generated SQL for complex queries.

### 🖆 Transaction Management

* Keep transactions short.
* Pass transaction objects consistently.
* Handle rollback and retry scenarios.
* Avoid external network calls inside database transactions.
* Use database constraints for important invariants.

### 🖆 Production Configuration

* Use environment-based configuration.
* Disable verbose SQL logging unless required.
* Configure connection pools according to deployment scale.
* Use migrations to manage schema changes.
* Avoid `sync({ alter: true })` and `sync({ force: true })` in production workflows.
* Monitor connection usage and slow queries.

### 🖆 Security

* Never concatenate untrusted values into raw SQL.
* Use parameterized queries.
* Validate and authorize incoming requests.
* Avoid returning password hashes or sensitive columns.
* Use least-privilege database credentials.
* Keep database drivers and Sequelize dependencies updated.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a User Management System

Create a Node.js application using Express, Sequelize, and PostgreSQL.

Requirements:

* Configure a PostgreSQL connection.
* Create a `User` model.
* Define `id`, `name`, `email`, and `active` attributes.
* Create a migration for the users table.
* Implement user creation.
* Implement user retrieval by ID.
* Implement user listing with pagination.
* Implement user updates.
* Implement user deletion.
* Add email uniqueness validation and a database constraint.

### 🖆 Exercise: Build a Blog System

Create these models:

```text
User
-----
id
name
email

Post
----
id
title
content
published
userId

Comment
-------
id
content
postId
userId
```

Requirements:

* One user can create multiple posts.
* One post can contain multiple comments.
* One user can write multiple comments.
* Implement all required associations.
* Retrieve posts with their authors.
* Retrieve posts with their comments.
* Add pagination to post listings.
* Prevent unnecessary queries.
* Use transactions when multiple related records must be created together.

### 🖆 Exercise: Build a Transaction-Based Transfer

Create an account transfer operation.

Requirements:

* Retrieve the source account.
* Check the available balance.
* Decrease the source balance.
* Increase the destination balance.
* Execute all database operations in one transaction.
* Reject transfers with insufficient funds.
* Ensure both balance changes succeed or neither is committed.
* Consider concurrent transfers and use suitable locking or conditional updates.

# 🗁 Knowledge Check

1. What is Sequelize, and why is it used?
2. What is the purpose of a Sequelize instance?
3. What is the difference between a model and a model instance?
4. What is the purpose of `sequelize.authenticate()`?
5. How do you define a primary key?
6. What is the difference between `findOne()` and `findByPk()`?
7. What is the purpose of the `where` option?
8. How do `Op.and` and `Op.or` work?
9. What is the difference between `hasMany()` and `belongsTo()`?
10. How do you define a many-to-many association?
11. What is eager loading?
12. How does the N+1 query problem occur?
13. What is the difference between validation and database constraints?
14. What is paranoid mode?
15. What is the purpose of migrations?
16. What is the difference between managed and unmanaged transactions?
17. Why is connection pooling important?
18. When should you use raw SQL instead of model methods?
19. Why should production applications avoid automatic schema synchronization?
20. How can you inspect SQL generated by Sequelize?

# 🗁 Key Takeaways

* Sequelize is a promise-based ORM for Node.js.
* It supports PostgreSQL, MySQL, MariaDB, SQLite, and Microsoft SQL Server.
* Models represent database tables.
* Model instances represent individual database records.
* CRUD operations are available through model methods.
* Operators support filtering and logical conditions.
* Associations define relationships between models.
* Eager loading can reduce N+1 query problems.
* Validations and database constraints serve different purposes.
* Paranoid models support soft deletion.
* Raw SQL provides direct control over complex database operations.
* Transactions group related operations into an atomic unit.
* Migrations provide version-controlled schema management.
* Hooks provide lifecycle callbacks.
* Scopes make reusable query configurations possible.
* Connection pooling improves database connection management.
* Generated SQL and database execution plans should be inspected when optimizing performance.

# 🗁 Further Reading

* [Sequelize Official Documentation](https://sequelize.org/docs/v6/)
* [Sequelize API Reference](https://sequelize.org/api/v6/identifiers.html)
* [Sequelize Model Basics](https://sequelize.org/docs/v6/core-concepts/model-basics/)
* [Sequelize Associations](https://sequelize.org/docs/v6/core-concepts/assocs/)
* [Sequelize Querying](https://sequelize.org/docs/v6/core-concepts/model-querying-basics/)
* [Sequelize Transactions](https://sequelize.org/docs/v6/other-topics/transactions/)
* [Sequelize Migrations](https://sequelize.org/docs/v6/other-topics/migrations/)
* [Sequelize Hooks](https://sequelize.org/docs/v6/other-topics/hooks/)
* [Sequelize Connection Pool](https://sequelize.org/docs/v6/other-topics/connection-pool/)
