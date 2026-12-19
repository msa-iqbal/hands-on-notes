# Database Integration

Database integration is the process of connecting a backend application to a database so that the application can store, retrieve, update, and delete persistent data.

A backend application typically communicates with a database through a database driver, client library, ORM, or query builder.

For example, an e-commerce backend may integrate with PostgreSQL to manage:

* User accounts.
* Products.
* Orders.
* Payments.
* Inventory.
* Customer addresses.
* Shipping information.

Database integration connects application logic with persistent storage while keeping database communication reliable, secure, and maintainable.

# 🗁 Database Integration Architecture

A typical backend database integration follows this architecture:

```text
Client
  |
  v
HTTP Request
  |
  v
Controller
  |
  v
Service Layer
  |
  v
Repository / Data Access Layer
  |
  v
Database Client / Driver
  |
  v
Connection Pool
  |
  v
Database Server
  |
  v
Persistent Storage
```

Each layer has a specific responsibility.

| Layer | Responsibility |
| --- | --- |
| Controller | Receives HTTP requests |
| Service | Implements business logic |
| Repository | Encapsulates database operations |
| Database client | Provides database communication APIs |
| Connection pool | Manages reusable database connections |
| Database server | Executes queries and manages data |

This separation prevents business logic from becoming tightly coupled to database communication details.

# 🗁 Database Drivers and Client Libraries

A database driver allows an application to communicate with a database.

Different databases require different drivers or client libraries.

| Database | Node.js Driver / Client |
| --- | --- |
| PostgreSQL | `pg` |
| MySQL | `mysql2` |
| MongoDB | `mongodb` |
| SQLite | `better-sqlite3` |
| Redis | `redis` |
| Microsoft SQL Server | `mssql` |

For PostgreSQL:

```bash
npm install pg
npm install -D @types/pg
```

For MySQL:

```bash
npm install mysql2
```

For MongoDB:

```bash
npm install mongodb
```

The driver provides low-level database operations, such as establishing connections, executing queries, and retrieving results.

# 🗁 Installing PostgreSQL for Node.js

We will use PostgreSQL and the `pg` package for the following examples.

Install the dependency:

```bash
npm install pg
```

Install TypeScript definitions when needed:

```bash
npm install -D @types/pg
```

A simple project structure:

```text
src/
├── config/
│   └── database.ts
├── database/
│   └── users.repository.ts
├── services/
│   └── users.service.ts
├── controllers/
│   └── users.controller.ts
└── app.ts
```

# 🗁 Environment Configuration

Database credentials should not be hardcoded in application source code.

Use environment variables instead.

Example `.env`:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=app_db
DB_USER=app_user
DB_PASSWORD=replace-with-a-secure-secret
```

Install the dotenv package if your application does not already load environment variables:

```bash
npm install dotenv
```

Load the environment configuration:

```typescript
import "dotenv/config";
```

In production, use the deployment platform's secret-management or environment-configuration mechanism instead of relying on a committed `.env` file.

Never commit real database credentials to version control.

# 🗁 Creating a Database Connection

A basic PostgreSQL connection can be created using `Client`.

```typescript
import { Client } from "pg";

const client = new Client({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT ?? 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
});

await client.connect();

const result = await client.query(
  "SELECT NOW()"
);

console.log(result.rows);

await client.end();
```

The connection lifecycle includes:

* Creating a client.
* Establishing a database connection.
* Executing queries.
* Processing results.
* Closing the connection.

A single client is useful for simple scripts and operations that need a dedicated connection.

For a long-running backend server, a connection pool is generally more appropriate.

# 🗁 Creating a Database Connection Pool

A connection pool maintains multiple reusable database connections.

Instead of creating a new connection for every query, the application acquires an available connection from the pool.

Create `src/config/database.ts`:

```typescript
import { Pool } from "pg";

export const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT ?? 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,

  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});
```

Important options:

| Option | Purpose |
| --- | --- |
| `host` | Database server hostname |
| `port` | Database server port |
| `database` | Database name |
| `user` | Database username |
| `password` | Database password |
| `max` | Maximum pool connections |
| `idleTimeoutMillis` | Time before an idle connection is closed |
| `connectionTimeoutMillis` | Maximum time to wait when establishing a connection |

The pool should be created once and reused throughout the application lifecycle.

# 🗁 Testing the Database Connection

A simple query can verify database connectivity.

```typescript
import { pool } from "./config/database.js";

async function checkDatabaseConnection() {
  const result = await pool.query(
    "SELECT NOW() AS current_time"
  );

  console.log(result.rows[0]);
}

checkDatabaseConnection()
  .catch((error) => {
    console.error(
      "Database connection failed:",
      error
    );

    process.exitCode = 1;
  })
  .finally(async () => {
    await pool.end();
  });
```

For a running application, do not close the shared pool after every query. Close it during application shutdown.

A database connectivity check is also useful when implementing application readiness checks.

# 🗁 Executing SQL Queries

The `query()` method executes SQL statements.

Example:

```typescript
const result = await pool.query(
  "SELECT * FROM users"
);

console.log(result.rows);
```

The result contains information about the executed query.

Common result properties:

| Property | Description |
| --- | --- |
| `rows` | Retrieved records |
| `rowCount` | Number of affected or retrieved rows, depending on the command and driver |
| `command` | SQL command name |
| `fields` | Metadata about returned columns |

Example:

```typescript
const result = await pool.query(
  "SELECT id, name, email FROM users"
);

console.log(result.rows);
console.log(result.rowCount);
```

Avoid retrieving unnecessary columns with `SELECT *` when an endpoint only needs a few fields.

# 🗁 Parameterized Queries

Parameterized queries separate SQL instructions from supplied values.

This is an essential security practice.

Unsafe example:

```typescript
const email = req.body.email;

const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

If an attacker supplies malicious SQL syntax, string interpolation can alter the intended query.

Use parameters instead:

```typescript
const result = await pool.query(
  "SELECT id, name, email FROM users WHERE email = $1",
  [email]
);
```

PostgreSQL uses positional placeholders such as `$1`, `$2`, and `$3`.

Example with multiple parameters:

```typescript
const result = await pool.query(
  `
    SELECT id, name, email
    FROM users
    WHERE age >= $1
      AND status = $2
  `,
  [18, "active"]
);
```

Parameterized queries protect values from being interpreted as SQL instructions.

They do not automatically parameterize table names, column names, or SQL keywords. For dynamic identifiers, use strict allowlists or appropriate identifier-escaping utilities.

# 🗁 Database CRUD Integration

CRUD represents the four basic data operations:

* Create.
* Read.
* Update.
* Delete.

A backend repository can encapsulate these operations.

Create `src/database/users.repository.ts`:

```typescript
import { pool } from "../config/database.js";

export interface CreateUserInput {
  name: string;
  email: string;
}

export async function createUser(
  input: CreateUserInput
) {
  const result = await pool.query(
    `
      INSERT INTO users (name, email)
      VALUES ($1, $2)
      RETURNING id, name, email
    `,
    [input.name, input.email]
  );

  return result.rows[0];
}

export async function findAllUsers() {
  const result = await pool.query(
    `
      SELECT id, name, email
      FROM users
      ORDER BY id
    `
  );

  return result.rows;
}

export async function findUserById(id: number) {
  const result = await pool.query(
    `
      SELECT id, name, email
      FROM users
      WHERE id = $1
    `,
    [id]
  );

  return result.rows[0] ?? null;
}

export async function updateUser(
  id: number,
  input: CreateUserInput
) {
  const result = await pool.query(
    `
      UPDATE users
      SET name = $1,
          email = $2
      WHERE id = $3
      RETURNING id, name, email
    `,
    [input.name, input.email, id]
  );

  return result.rows[0] ?? null;
}

export async function deleteUser(id: number) {
  const result = await pool.query(
    `
      DELETE FROM users
      WHERE id = $1
      RETURNING id
    `,
    [id]
  );

  return result.rows[0] ?? null;
}
```

The repository owns database operations and returns data to the calling layer.

Notice that the queries return only public user fields rather than exposing every database column.

# 🗁 Service Layer Integration

The service layer contains business logic and uses the repository for persistence.

Create `src/services/users.service.ts`:

```typescript
import * as usersRepository from "../database/users.repository.js";

export async function registerUser(input: {
  name: string;
  email: string;
}) {
  const existingUser =
    await findUserByEmail(input.email);

  if (existingUser) {
    throw new Error("Email already registered");
  }

  return usersRepository.createUser(input);
}
```

The example requires a corresponding repository function:

```typescript
export async function findUserByEmail(email: string) {
  const result = await pool.query(
    `
      SELECT id, name, email
      FROM users
      WHERE email = $1
    `,
    [email]
  );

  return result.rows[0] ?? null;
}
```

The service checks application-level requirements before creating a record.

However, a pre-insert uniqueness check does not eliminate race conditions. A database unique constraint must remain authoritative, and the service should translate unique-constraint violations into an appropriate application error.

# 🗁 Controller Integration

The controller handles HTTP communication.

Example using Express:

```typescript
import { Request, Response, NextFunction } from "express";
import * as usersRepository from "../database/users.repository.js";

export async function getUsers(
  req: Request,
  res: Response,
  next: NextFunction
) {
  try {
    const users = await usersRepository.findAllUsers();

    res.status(200).json({
      data: users,
    });
  } catch (error) {
    next(error);
  }
}
```

A route can use the controller:

```typescript
import express from "express";
import { getUsers } from "./controllers/users.controller.js";

const app = express();

app.use(express.json());

app.get("/users", getUsers);
```

In Express 5, rejected promises from async route handlers are forwarded to error-handling middleware automatically. The explicit `try/catch` pattern above is also valid and makes the error-forwarding behavior visible. In Express 4, explicit forwarding or an async wrapper is generally needed.

# 🗁 Database Integration with NestJS

NestJS applications commonly organize database integration through modules and providers.

A database provider can expose a shared database client.

Example:

```typescript
import { Pool } from "pg";

export const DATABASE_POOL = "DATABASE_POOL";

export const databaseProviders = [
  {
    provide: DATABASE_POOL,

    useFactory: () => {
      return new Pool({
        host: process.env.DB_HOST,
        port: Number(process.env.DB_PORT ?? 5432),
        database: process.env.DB_NAME,
        user: process.env.DB_USER,
        password: process.env.DB_PASSWORD,
        max: 10,
      });
    },
  },
];
```

Create a database module:

```typescript
import { Module } from "@nestjs/common";
import { databaseProviders } from "./database.providers";

@Module({
  providers: [...databaseProviders],
  exports: [DATABASE_POOL],
})
export class DatabaseModule {}
```

A feature module can import `DatabaseModule` and inject the database provider into its repository or service.

For production applications, register pool cleanup through an appropriate NestJS lifecycle hook, such as `OnApplicationShutdown`.

# 🗁 Handling Database Errors

Database operations can fail for several reasons:

* Connection failures.
* Query syntax errors.
* Unique constraint violations.
* Foreign key violations.
* Not-null constraint violations.
* Transaction failures.
* Query timeouts.
* Deadlocks.
* Database server unavailability.

Applications should translate database-specific failures into meaningful application errors.

Example:

```typescript
try {
  return await usersRepository.createUser(input);
} catch (error) {
  if (
    error &&
    typeof error === "object" &&
    "code" in error &&
    error.code === "23505"
  ) {
    throw new Error("Email already registered");
  }

  throw error;
}
```

`23505` is PostgreSQL's unique-violation SQLSTATE code.

Production code should use a dedicated error-mapping layer rather than scattering database-specific error checks throughout controllers and services.

Avoid exposing raw SQL, connection strings, database credentials, or internal database error details to API clients.

# 🗁 Database Connection Failure Handling

A database connection may become unavailable while an application is running.

A robust application should:

* Detect connection failures.
* Apply appropriate timeouts.
* Handle temporary failures.
* Avoid unlimited retry loops.
* Log relevant operational information.
* Expose accurate readiness status.
* Recover connections when the database becomes available.
* Avoid accepting traffic that requires an unavailable database.

Do not retry every database error indiscriminately. Constraint violations and invalid SQL are not temporary connectivity failures.

Retries should be bounded and use backoff where appropriate.

# 🗁 Graceful Database Shutdown

A backend application should release database resources when it shuts down.

For a PostgreSQL connection pool:

```typescript
import { pool } from "./config/database.js";

async function shutdown() {
  console.log("Closing database pool...");

  await pool.end();

  console.log("Database pool closed");
}
```

Register shutdown handling:

```typescript
process.on("SIGTERM", () => {
  shutdown()
    .then(() => {
      process.exitCode = 0;
    })
    .catch((error) => {
      console.error("Shutdown failed:", error);
      process.exitCode = 1;
    });
});
```

A production server should coordinate shutdown across its HTTP server, background workers, message consumers, and database connections.

The application should stop accepting new work before releasing resources that active requests still need.

# 🗁 Database Integration Testing

Database integration tests verify that application code communicates with a real database correctly.

Typical tests include:

* Creating a record.
* Retrieving a record.
* Updating a record.
* Deleting a record.
* Handling missing records.
* Enforcing unique constraints.
* Enforcing foreign key constraints.
* Rolling back transactions.
* Handling connection failures.

Example using a test:

```typescript
describe("Users Repository", () => {
  beforeAll(async () => {
    await pool.query(`
      CREATE TABLE IF NOT EXISTS users (
        id BIGSERIAL PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        email VARCHAR(255) NOT NULL UNIQUE
      )
    `);
  });

  afterAll(async () => {
    await pool.query("DROP TABLE IF EXISTS users");
    await pool.end();
  });

  it("creates a user", async () => {
    const user = await createUser({
      name: "Muhammad",
      email: "muhammad@example.com",
    });

    expect(user.name).toBe("Muhammad");
    expect(user.email).toBe("muhammad@example.com");
  });
});
```

In a real test suite, use an isolated test database or schema and ensure tests clean up their data reliably. Avoid sharing a mutable database with development or production workloads.

# 🗁 Common Database Integration Mistakes

* Creating a new connection for every query.
* Creating multiple pools unnecessarily.
* Hardcoding credentials.
* Using SQL string concatenation.
* Returning entire database records without filtering sensitive fields.
* Mixing SQL operations directly into controllers.
* Ignoring connection failures.
* Failing to close database pools.
* Retrying permanent database errors.
* Assuming an application-level uniqueness check is sufficient.
* Ignoring query timeouts.
* Testing against production data.
* Exposing raw database errors to clients.
* Failing to validate environment configuration at startup.

# 🗁 Best Practices

* Use a database driver or client appropriate for the database.
* Keep database configuration centralized.
* Validate required environment variables during startup.
* Use connection pooling for long-running backend applications.
* Use parameterized queries.
* Separate controllers, services, and repositories where appropriate.
* Select only the columns an operation needs.
* Handle database errors consistently.
* Enforce data integrity with database constraints.
* Use an isolated database for integration testing.
* Implement readiness checks.
* Close database resources during graceful shutdown.
* Monitor connection pool usage and query performance.
* Keep sensitive database information out of logs and API responses.

# 🗁 Key Takeaways

* Database integration connects backend application logic to persistent storage.
* Drivers and client libraries provide database communication.
* Connection pools reuse database connections efficiently.
* Parameterized queries help prevent SQL injection.
* Repository layers encapsulate database operations.
* Service layers enforce business rules.
* Controllers handle HTTP communication.
* Database constraints remain essential for data integrity.
* Error handling should distinguish temporary failures from permanent failures.
* Graceful shutdown must release database resources.
* Integration tests verify real database behavior.

# 🗁 Practical Exercises

* Install PostgreSQL and create a development database.
* Install the Node.js `pg` package.
* Configure database credentials through environment variables.
* Create a reusable connection pool.
* Implement a database connectivity check.
* Build a repository with complete CRUD operations.
* Add a service layer for user registration.
* Create Express routes for database-backed operations.
* Implement parameterized search queries.
* Handle unique constraint violations.
* Connect PostgreSQL to a NestJS application using dependency injection.
* Implement database readiness checks.
* Add graceful database pool shutdown.
* Write integration tests using an isolated test database.
* Test behavior when the database becomes unavailable.

# 🗁 Further Reading

* [node-postgres Documentation](https://node-postgres.com/)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [PostgreSQL Connection Pooling](https://node-postgres.com/features/pooling)
* [PostgreSQL Queries](https://node-postgres.com/features/queries)
* [NestJS Database Integration](https://docs.nestjs.com/techniques/database)
* [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
