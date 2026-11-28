# Database Query Builders

A query builder is a programming tool that allows developers to construct database queries through a structured API instead of writing SQL statements manually.

It provides methods for building operations such as:

* SELECT
* INSERT
* UPDATE
* DELETE
* JOIN
* WHERE
* ORDER BY
* GROUP BY
* LIMIT
* OFFSET

A query builder translates these method calls into SQL statements that can be executed by a database driver.

For example, raw SQL:

```sql
SELECT id, name, email
FROM users
WHERE is_active = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

Equivalent query using Knex.js:

```typescript
const users = await knex("users")
  .select("id", "name", "email")
  .where("is_active", true)
  .orderBy("created_at", "desc")
  .limit(10);
```

Both approaches produce a database query with the same general purpose.

# 🗁 Why Use a Query Builder?

Query builders provide a convenient middle ground between raw SQL and traditional ORMs.

They are useful when developers want structured query construction without introducing a full object-relational mapping layer.

Important benefits include:

* Programmatic SQL construction.
* Parameterized query values.
* Dynamic filtering.
* Conditional query composition.
* Reusable query logic.
* Database dialect support.
* Improved readability for complex filters.
* Integration with transaction APIs.
* Less repetitive SQL string manipulation.

Query builders are particularly useful in backend applications where queries depend on user-selected filters, sorting, pagination, and search conditions.

# 🗁 How a Query Builder Works

A query builder translates method calls into SQL.

Example:

```typescript
const query = knex("users")
  .select("id", "name")
  .where("is_active", true);
```

The query builder constructs the SQL representation.

A simplified execution flow:

```text
Application Code
       |
       v
Query Builder API
       |
       v
Query Construction
       |
       v
SQL Generation
       |
       v
Database Driver
       |
       v
Database Server
       |
       v
Query Results
```

Some query builders generate SQL immediately, while others build an intermediate query representation and generate SQL during execution.

# 🗁 Query Builder vs ORM vs Raw SQL

These approaches solve related but different problems.

| Feature | Raw SQL | Query Builder | ORM |
| --- | --- | --- | --- |
| Query construction | SQL statements | Structured API | Model-oriented API |
| SQL control | Full | High | Depends on ORM |
| Abstraction | Minimal | Moderate | Higher |
| Object mapping | Manual | Usually manual | Often automatic |
| Relationships | Explicit joins | Explicit joins | Often model-defined |
| Dynamic filters | Manual composition | Convenient | Usually supported |
| Type safety | Requires additional tooling | Depends on tool | Often integrated |
| Complex SQL | Excellent | Depends on tool | Can be restrictive |
| Database portability | Manual | Often supported | Varies |

A query builder does not necessarily provide the entity management, identity map, relationship persistence, and automatic object mapping associated with a traditional ORM.

Some tools combine both approaches.

# 🗁 Popular Node.js Query Builders

Common query-building tools include:

| Tool | Characteristics |
| --- | --- |
| Knex.js | SQL query builder with migrations and transaction support |
| Kysely | Type-safe TypeScript SQL query builder |
| Drizzle ORM | SQL-oriented TypeScript database toolkit |
| Objection.js | ORM built on Knex.js |
| Slonik | PostgreSQL-focused SQL client with tagged-template query construction |

Drizzle is commonly categorized as an ORM, but its SQL-oriented API also serves query-building use cases.

# 🗁 Getting Started with Knex.js

Knex.js is a SQL query builder that supports several relational databases.

It also provides migration and transaction APIs.

Install Knex and PostgreSQL dependencies:

```bash
npm install knex pg
```

Create a Knex configuration:

```bash
npx knex init
```

Example `knexfile.js`:

```javascript
export default {
  development: {
    client: "pg",

    connection: process.env.DATABASE_URL,

    migrations: {
      directory: "./database/migrations",
    },
  },
};
```

Create a Knex instance:

```typescript
import knex from "knex";

export const db = knex({
  client: "pg",
  connection: process.env.DATABASE_URL,
  pool: {
    min: 2,
    max: 10,
  },
});
```

The `db` instance can now construct and execute queries.

# 🗁 SELECT Queries

The `select()` method retrieves records from a table.

Example:

```typescript
const users = await db("users")
  .select("id", "name", "email");
```

Select all columns:

```typescript
const users = await db("users").select("*");
```

Select one record:

```typescript
const user = await db("users")
  .where("id", 1)
  .first();
```

Use explicit field selection whenever possible instead of retrieving unnecessary columns.

# 🗁 WHERE Conditions

The `where()` method filters database records.

Example:

```typescript
const users = await db("users")
  .where("is_active", true);
```

Multiple conditions:

```typescript
const users = await db("users")
  .where("is_active", true)
  .where("role", "admin");
```

These conditions are combined using AND.

Comparison operators:

```typescript
const users = await db("users")
  .where("age", ">", 18);
```

Alternative syntax:

```typescript
const users = await db("users")
  .where({
    is_active: true,
    role: "admin",
  });
```

# 🗁 OR Conditions

Use `orWhere()` to combine alternative conditions.

Example:

```typescript
const users = await db("users")
  .where("role", "admin")
  .orWhere("role", "editor");
```

This represents:

```sql
SELECT *
FROM users
WHERE role = 'admin'
   OR role = 'editor';
```

For complex conditions, group related expressions.

```typescript
const users = await db("users")
  .where("is_active", true)
  .where((builder) => {
    builder
      .where("role", "admin")
      .orWhere("role", "editor");
  });
```

This produces the logical equivalent of:

```sql
WHERE is_active = TRUE
  AND (role = 'admin' OR role = 'editor')
```

Grouping conditions is important because SQL operator precedence can change query results.

# 🗁 IN and NOT IN Conditions

Use `whereIn()` to match records against a list of values.

```typescript
const users = await db("users")
  .whereIn("role", ["admin", "editor"]);
```

Use `whereNotIn()` to exclude values:

```typescript
const users = await db("users")
  .whereNotIn("role", ["guest", "blocked"]);
```

These methods are useful when filtering by multiple identifiers or categories.

# 🗁 NULL Conditions

SQL uses `NULL` to represent missing or unknown values.

Use `whereNull()`:

```typescript
const users = await db("users")
  .whereNull("deleted_at");
```

Use `whereNotNull()`:

```typescript
const users = await db("users")
  .whereNotNull("email_verified_at");
```

Do not compare SQL NULL using ordinary equality operators.

Use `IS NULL` or `IS NOT NULL` semantics.

# 🗁 LIKE and Pattern Matching

Use `whereLike()` when supported by the Knex version and database dialect.

```typescript
const users = await db("users")
  .whereLike("name", "%Muhammad%");
```

For case-insensitive matching in PostgreSQL:

```typescript
const users = await db("users")
  .whereRaw("name ILIKE ?", ["%muhammad%"]);
```

Raw SQL fragments should use parameter bindings for values.

Do not interpolate untrusted input into SQL strings.

# 🗁 ORDER BY

Use `orderBy()` to sort records.

Ascending:

```typescript
const users = await db("users")
  .orderBy("name", "asc");
```

Descending:

```typescript
const users = await db("users")
  .orderBy("created_at", "desc");
```

Multiple sorting conditions:

```typescript
const users = await db("users")
  .orderBy([
    {
      column: "created_at",
      order: "desc",
    },
    {
      column: "name",
      order: "asc",
    },
  ]);
```

Use deterministic ordering when implementing pagination.

A unique tie-breaker, such as the primary key, helps ensure predictable results when multiple records have identical sort values.

# 🗁 LIMIT and OFFSET

Use `limit()` and `offset()` to control the number of returned records.

Example:

```typescript
const users = await db("users")
  .select("*")
  .orderBy("id", "asc")
  .limit(10)
  .offset(20);
```

This skips 20 records and retrieves the next 10.

These methods are useful for offset-based pagination.

However, large offsets can become expensive because the database may need to scan and discard many rows.

Cursor-based pagination can be more efficient for large datasets.

# 🗁 INSERT Queries

Use `insert()` to create records.

Example:

```typescript
const result = await db("users").insert({
  name: "Muhammad",
  email: "muhammad@example.com",
  is_active: true,
});
```

Insert multiple records:

```typescript
await db("users").insert([
  {
    name: "User One",
    email: "one@example.com",
  },
  {
    name: "User Two",
    email: "two@example.com",
  },
]);
```

For PostgreSQL, retrieve inserted records using `returning()`:

```typescript
const [user] = await db("users")
  .insert({
    name: "Muhammad",
    email: "muhammad@example.com",
  })
  .returning(["id", "name", "email"]);
```

The returned result shape depends on the database dialect and driver.

# 🗁 UPDATE Queries

Use `update()` to modify existing records.

Example:

```typescript
const affectedRows = await db("users")
  .where("id", 1)
  .update({
    name: "Updated Name",
  });
```

For PostgreSQL:

```typescript
const updatedUsers = await db("users")
  .where("id", 1)
  .update({
    name: "Updated Name",
  })
  .returning(["id", "name"]);
```

Always apply appropriate conditions to update operations.

An update without a `WHERE` condition can modify every row in the table.

# 🗁 DELETE Queries

Use `del()` to delete records.

Example:

```typescript
const deletedRows = await db("users")
  .where("id", 1)
  .del();
```

For PostgreSQL, retrieve deleted records:

```typescript
const deletedUsers = await db("users")
  .where("id", 1)
  .del()
  .returning("*");
```

Be especially careful with destructive operations.

For applications that need recoverable records, consider soft deletion instead of immediately deleting rows.

# 🗁 JOIN Queries

Joins combine related data from multiple tables.

Suppose there are two tables:

```text
users
-----
id
name

orders
------
id
user_id
total
```

An INNER JOIN returns matching records.

```typescript
const orders = await db("orders")
  .join(
    "users",
    "orders.user_id",
    "users.id"
  )
  .select(
    "orders.id",
    "orders.total",
    "users.name"
  );
```

This retrieves orders together with their associated user names.

# 🗁 LEFT JOIN

A LEFT JOIN returns all records from the left table and matching records from the right table.

```typescript
const users = await db("users")
  .leftJoin(
    "orders",
    "users.id",
    "orders.user_id"
  )
  .select(
    "users.id",
    "users.name",
    "orders.id as order_id"
  );
```

Users without orders are still included.

The order-related columns contain NULL when no matching order exists.

# 🗁 RIGHT JOIN and FULL OUTER JOIN

Knex provides methods for different join types.

RIGHT JOIN:

```typescript
const result = await db("users")
  .rightJoin(
    "orders",
    "users.id",
    "orders.user_id"
  );
```

FULL OUTER JOIN:

```typescript
const result = await db("users")
  .fullOuterJoin(
    "orders",
    "users.id",
    "orders.user_id"
  );
```

Database support varies for some join types.

PostgreSQL supports both RIGHT JOIN and FULL OUTER JOIN.

# 🗁 GROUP BY

Use `groupBy()` to group rows by one or more columns.

Example:

```typescript
const result = await db("orders")
  .select("user_id")
  .count("* as total_orders")
  .groupBy("user_id");
```

This calculates the number of orders for each user.

Multiple grouping columns:

```typescript
const result = await db("orders")
  .select("user_id", "status")
  .count("* as total")
  .groupBy("user_id", "status");
```

# 🗁 HAVING

Use `having()` to filter grouped results.

Example:

```typescript
const result = await db("orders")
  .select("user_id")
  .count("* as total_orders")
  .groupBy("user_id")
  .having("count(*)", ">", 5);
```

This returns users with more than five orders.

Use `WHERE` for filtering individual rows before grouping and `HAVING` for filtering groups after aggregation.

# 🗁 Aggregate Functions

Query builders support SQL aggregate functions.

Common aggregate functions include:

| Function | Purpose |
| --- | --- |
| `COUNT()` | Counts rows |
| `SUM()` | Calculates a total |
| `AVG()` | Calculates an average |
| `MIN()` | Returns the minimum value |
| `MAX()` | Returns the maximum value |

Examples:

```typescript
const totalUsers = await db("users")
  .count("* as total");
```

```typescript
const result = await db("orders")
  .sum("total as revenue");
```

```typescript
const result = await db("products")
  .avg("price as average_price");
```

Aggregate result types can vary by database driver.

For example, PostgreSQL commonly returns some aggregate numeric values as strings.

# 🗁 DISTINCT Queries

Use `distinct()` to retrieve unique values.

Example:

```typescript
const roles = await db("users")
  .distinct("role");
```

Equivalent SQL:

```sql
SELECT DISTINCT role
FROM users;
```

For multiple columns:

```typescript
const result = await db("orders")
  .distinct("user_id", "status");
```

# 🗁 Subqueries

A subquery is a query nested inside another query.

Query builders can compose subqueries.

Example:

```typescript
const activeUsers = db("users")
  .select("id")
  .where("is_active", true);

const orders = await db("orders")
  .whereIn("user_id", activeUsers);
```

This retrieves orders belonging to active users.

Subqueries are useful for filtering, aggregation, and more complex database operations.

# 🗁 EXISTS Queries

`EXISTS` checks whether a subquery returns at least one row.

Example:

```typescript
const users = await db("users")
  .whereExists(function () {
    this.select("*")
      .from("orders")
      .whereRaw("orders.user_id = users.id");
  });
```

This retrieves users who have at least one order.

For raw SQL fragments, use bindings for dynamic values and keep identifiers controlled by the application.

# 🗁 UNION Queries

UNION combines the results of multiple SELECT queries.

Example:

```typescript
const administrators = db("users")
  .select("id", "name")
  .where("role", "admin");

const editors = db("users")
  .select("id", "name")
  .where("role", "editor");

const users = await administrators.union([
  editors,
]);
```

`UNION` removes duplicate rows.

`UNION ALL` preserves duplicates and may be more efficient when deduplication is unnecessary.

The combined queries must return compatible column structures.

# 🗁 Common Table Expressions (CTEs)

A Common Table Expression provides a named temporary result set within a SQL statement.

CTEs improve the readability of complex queries.

Example:

```typescript
const result = await db
  .with("active_users", (query) => {
    query
      .select("id", "name")
      .from("users")
      .where("is_active", true);
  })
  .select("*")
  .from("active_users");
```

Equivalent SQL:

```sql
WITH active_users AS (
    SELECT id, name
    FROM users
    WHERE is_active = TRUE
)
SELECT *
FROM active_users;
```

CTEs can also be useful for recursive queries and more advanced data processing.

# 🗁 Dynamic Query Construction

Dynamic queries are built based on runtime conditions.

For example, an API may support:

* Searching by name.
* Filtering by role.
* Filtering by account status.
* Sorting by creation date.
* Pagination.

A query builder makes these conditions easier to compose.

Example:

```typescript
interface UserFilters {
  search?: string;
  role?: string;
  isActive?: boolean;
}

async function getUsers(filters: UserFilters) {
  const query = db("users")
    .select("id", "name", "email");

  if (filters.search) {
    query.where("name", "ilike", `%${filters.search}%`);
  }

  if (filters.role) {
    query.where("role", filters.role);
  }

  if (filters.isActive !== undefined) {
    query.where("is_active", filters.isActive);
  }

  return query.orderBy("id", "desc");
}
```

The query is assembled only with the filters supplied by the caller.

# 🗁 Reusable Query Functions

Common query logic can be extracted into reusable functions.

Example:

```typescript
function activeUsersQuery() {
  return db("users")
    .where("is_active", true);
}

async function getActiveUsers() {
  return activeUsersQuery()
    .select("id", "name", "email");
}

async function countActiveUsers() {
  const result = await activeUsersQuery()
    .count("* as total");

  return result[0].total;
}
```

Reusable query functions reduce duplication.

However, keep shared query logic focused and avoid creating abstractions that hide important database behavior.

# 🗁 Query Builder and Transactions

Knex supports transaction-aware query execution.

Example:

```typescript
await db.transaction(async (trx) => {
  const [order] = await trx("orders")
    .insert({
      user_id: 1,
      status: "pending",
    })
    .returning("*");

  await trx("order_items").insert({
    order_id: order.id,
    product_id: 10,
    quantity: 2,
  });

  return order;
});
```

All queries use the transaction object `trx`.

If an operation fails, the transaction is rolled back.

Do not accidentally use the global `db` instance for operations that must participate in the transaction.

# 🗁 Query Builder and Raw SQL

Query builders cannot always represent every database feature conveniently.

Knex provides `raw()` for SQL expressions.

Example:

```typescript
const result = await db("orders")
  .select("user_id")
  .select(
    db.raw("SUM(total) AS total_revenue")
  )
  .groupBy("user_id");
```

Use parameter bindings:

```typescript
const result = await db.raw(
  "SELECT * FROM users WHERE email = ?",
  ["muhammad@example.com"]
);
```

Knex distinguishes between value bindings and identifier bindings.

For example:

```typescript
const result = await db.raw(
  "SELECT ?? FROM ?? WHERE ?? = ?",
  [
    "email",
    "users",
    "id",
    1,
  ]
);
```

Here:

* `??` represents an identifier.
* `?` represents a value.

Identifiers such as table names and column names should still come from trusted application-controlled values.

# 🗁 Query Builder and SQL Injection

Query builders normally parameterize values, reducing SQL injection risks.

Safe:

```typescript
const users = await db("users")
  .where("email", userInput);
```

Unsafe:

```typescript
const users = await db.raw(
  `SELECT * FROM users WHERE email = '${userInput}'`
);
```

Never concatenate untrusted input directly into SQL statements.

Dynamic identifiers require special attention because SQL parameters generally cannot represent table names, column names, or sort directions.

Unsafe:

```typescript
query.orderBy(request.query.sort);
```

A safer approach uses an allowlist:

```typescript
const allowedColumns = [
  "name",
  "created_at",
  "email",
] as const;

type SortColumn =
  (typeof allowedColumns)[number];

function isSortColumn(
  value: string
): value is SortColumn {
  return allowedColumns.includes(
    value as SortColumn
  );
}

const requestedSort = String(
  request.query.sort ?? "created_at"
);

const sortColumn = isSortColumn(requestedSort)
  ? requestedSort
  : "created_at";

const users = await db("users")
  .orderBy(sortColumn, "desc");
```

Apply the same allowlist principle to sort directions and other dynamic SQL identifiers.

# 🗁 Query Builder with Kysely

Kysely is a TypeScript-first SQL query builder.

It provides compile-time checking of table names, column names, and query structures when the database schema types are correctly defined.

Install Kysely and PostgreSQL dependencies:

```bash
npm install kysely pg
```

Define database types:

```typescript
import {
  Generated,
  Kysely,
  PostgresDialect,
} from "kysely";

import { Pool } from "pg";

interface UsersTable {
  id: Generated<number>;
  name: string;
  email: string;
  is_active: boolean;
}

interface Database {
  users: UsersTable;
}
```

Create the database instance:

```typescript
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

const db = new Kysely<Database>({
  dialect: new PostgresDialect({
    pool,
  }),
});
```

# 🗁 Kysely SELECT Queries

Example:

```typescript
const users = await db
  .selectFrom("users")
  .select([
    "id",
    "name",
    "email",
  ])
  .where("is_active", "=", true)
  .execute();
```

Find one record:

```typescript
const user = await db
  .selectFrom("users")
  .selectAll()
  .where("id", "=", 1)
  .executeTakeFirst();
```

The TypeScript schema types help detect invalid table names and column references during development.

# 🗁 Kysely INSERT Queries

Example:

```typescript
const user = await db
  .insertInto("users")
  .values({
    name: "Muhammad",
    email: "muhammad@example.com",
    is_active: true,
  })
  .returningAll()
  .executeTakeFirstOrThrow();
```

The database generates the ID because it is defined as a generated field.

# 🗁 Kysely UPDATE Queries

Example:

```typescript
await db
  .updateTable("users")
  .set({
    name: "Updated Name",
  })
  .where("id", "=", 1)
  .execute();
```

# 🗁 Kysely DELETE Queries

Example:

```typescript
await db
  .deleteFrom("users")
  .where("id", "=", 1)
  .execute();
```

# 🗁 Kysely JOIN Queries

Example:

```typescript
const orders = await db
  .selectFrom("orders")
  .innerJoin(
    "users",
    "users.id",
    "orders.user_id"
  )
  .select([
    "orders.id",
    "orders.total",
    "users.name",
  ])
  .execute();
```

Kysely provides a strongly typed API for constructing SQL joins.

# 🗁 Kysely Transactions

Example:

```typescript
await db.transaction().execute(
  async (trx) => {
    const order = await trx
      .insertInto("orders")
      .values({
        user_id: 1,
        status: "pending",
      })
      .returning("id")
      .executeTakeFirstOrThrow();

    await trx
      .insertInto("order_items")
      .values({
        order_id: order.id,
        product_id: 10,
        quantity: 2,
      })
      .execute();
  }
);
```

All database operations use the transaction-scoped `trx` instance.

# 🗁 Query Builder Performance

Query builders provide convenient APIs, but they do not guarantee efficient SQL.

Performance depends on:

* Generated SQL.
* Database indexes.
* Query execution plans.
* Join complexity.
* Table size.
* Data distribution.
* Connection pooling.
* Database configuration.
* Network latency.
* Result-set size.

Inspect generated SQL when optimizing queries.

Knex example:

```typescript
const query = db("users")
  .select("id", "name")
  .where("is_active", true);

console.log(query.toSQL());
```

For PostgreSQL, inspect query plans:

```sql
EXPLAIN
SELECT id, name
FROM users
WHERE is_active = TRUE;
```

To inspect actual execution behavior:

```sql
EXPLAIN ANALYZE
SELECT id, name
FROM users
WHERE is_active = TRUE;
```

`EXPLAIN ANALYZE` executes the query. Use appropriate care when testing statements that modify data.

# 🗁 Common Query Builder Mistakes

* Building overly complicated query chains.
* Forgetting to await query execution.
* Using untrusted values in raw SQL.
* Allowing arbitrary user-controlled column names.
* Forgetting parentheses when grouping conditions.
* Selecting unnecessary columns.
* Creating N+1 query patterns.
* Using offset pagination for extremely large datasets without evaluating its cost.
* Ignoring database indexes.
* Assuming query builders eliminate the need for SQL knowledge.
* Mixing global database instances with transaction-scoped instances.
* Ignoring differences between database dialects.

# 🗁 Best Practices

* Learn SQL fundamentals before relying heavily on query builders.
* Use parameterized queries.
* Allowlist dynamic table and column identifiers.
* Group complex conditions explicitly.
* Select only required columns.
* Use deterministic ordering for pagination.
* Prefer cursor pagination for large datasets when appropriate.
* Reuse focused query functions.
* Use transactions for related database operations.
* Keep transaction-scoped queries on the same transaction object.
* Inspect generated SQL for complex queries.
* Use indexes based on actual query patterns.
* Monitor slow queries.
* Test against the real database engine used in production.
* Use raw SQL when it provides clearer or more efficient control.

# 🗁 Key Takeaways

* A query builder constructs SQL through a structured programming API.
* It provides a middle ground between raw SQL and traditional ORMs.
* Knex.js and Kysely are popular Node.js query builders.
* Query builders support filtering, sorting, joins, aggregation, pagination, and subqueries.
* Dynamic query construction is useful for backend search and filtering APIs.
* Parameterized values help prevent SQL injection.
* Dynamic identifiers should be controlled through allowlists.
* Transactions require using the transaction-scoped query object.
* Query builders do not guarantee good performance.
* Understanding generated SQL and database execution plans remains essential.

# 🗁 Practical Exercises

* Install Knex.js with PostgreSQL.
* Create a database connection.
* Build SELECT queries.
* Implement filtering with WHERE and OR conditions.
* Practice IN, NOT IN, NULL, and LIKE conditions.
* Implement sorting with multiple columns.
* Build offset-based pagination.
* Create INSERT, UPDATE, and DELETE queries.
* Practice INNER JOIN and LEFT JOIN.
* Implement GROUP BY and HAVING.
* Use aggregate functions.
* Build a query containing a subquery.
* Implement dynamic search filters.
* Create reusable query functions.
* Execute multiple operations inside a transaction.
* Repeat basic queries using Kysely.
* Define a typed database schema for Kysely.
* Implement cursor pagination.
* Inspect generated SQL.
* Compare query execution plans.
* Identify and optimize a slow query.
* Build a search and filtering endpoint using a query builder.

# 🗁 Further Reading

* [Knex.js Documentation](https://knexjs.org/guide/)
* [Kysely Documentation](https://kysely.dev/)
* [Drizzle ORM Documentation](https://orm.drizzle.team/docs/overview)
* [PostgreSQL SQL Documentation](https://www.postgresql.org/docs/current/sql.html)
* [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
* [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
