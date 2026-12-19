# SQL Injection

**SQL Injection (SQLi)** is a security vulnerability that occurs when an application incorporates untrusted input into an SQL statement in a way that allows the input to alter the intended query structure.

An attacker may exploit SQL injection to:

* Bypass authentication.
* Read confidential database records.
* Modify or delete stored information.
* Access data belonging to other users.
* Execute unauthorized database operations.
* In some configurations, interact with database features that affect the underlying server.

SQL injection is primarily a failure of input handling and query construction. The most effective defense is to separate SQL instructions from user-supplied data through parameterized queries.

# 🗁 How SQL Injection Works

Consider an application that authenticates users using a login form.

The application receives:

```text
Username: alice
Password: secret123
```

A vulnerable implementation constructs SQL through string concatenation:

```javascript
const username = req.body.username;
const password = req.body.password;

const query = `
    SELECT *
    FROM users
    WHERE username = '${username}'
    AND password = '${password}'
`;
```

The application expects the input to be ordinary values.

However, if an attacker supplies specially crafted input, the resulting SQL can have a different meaning than the developer intended.

For example, an input containing SQL syntax may change the logical conditions of the `WHERE` clause.

The fundamental problem is that the application treats data as part of the SQL program.

# 🗁 SQL Injection Example

Consider this vulnerable query:

```sql
SELECT *
FROM users
WHERE username = 'alice'
AND password = 'secret123';
```

The intended behavior is to retrieve a user only when both credentials match.

A vulnerable application might allow an attacker to manipulate the query's Boolean expression.

For example, a crafted username could introduce an always-true condition and alter the remaining query structure.

The important security lesson is that user-controlled input must never be allowed to become executable SQL syntax.

# 🗁 Main Types of SQL Injection

SQL injection can occur in several forms depending on how the application processes database queries and returns information.

# 🗁 In-Band SQL Injection

In-band SQL injection occurs when an attacker can use the same communication channel to submit malicious input and observe the resulting database information.

Two common forms are:

**Error-based SQL Injection**

The attacker attempts to obtain information through database error messages.

Detailed database errors may expose:

* Table names.
* Column names.
* Database versions.
* Query fragments.
* Internal database implementation details.

Applications should avoid returning raw database errors to clients.

**Union-based SQL Injection**

The attacker attempts to combine results from an unintended query with the application's original query using `UNION`.

For example, a vulnerable application may expose records that were not intended to be returned.

The `UNION` operator requires compatible column counts and compatible data types between the participating queries.

# 🗁 Blind SQL Injection

Blind SQL injection occurs when an application does not directly expose query results or useful database errors, but the attacker can infer information through observable behavior.

Two common forms are:

**Boolean-based Blind SQL Injection**

The attacker supplies conditions that evaluate to true or false and observes differences in application responses.

For example:

* One response may indicate that a record exists.
* Another response may indicate that it does not exist.

Repeated observations can reveal information about the underlying database.

**Time-based Blind SQL Injection**

The attacker attempts to infer query behavior through response delays.

A conditional database operation may produce a noticeable delay when a particular condition is true.

Even when database results are not directly visible, timing differences can become an information channel.

# 🗁 Out-of-Band SQL Injection

Out-of-band SQL injection occurs when an attacker causes a database to communicate through a separate channel.

This depends on database capabilities, network configuration, and available functions.

For example, a database may have functionality that can initiate external network interactions.

Out-of-band techniques are less universally applicable than in-band techniques, but they demonstrate why database server privileges and network access must also be restricted.

# 🗁 Common SQL Injection Entry Points

Any application input that influences database queries may become an injection entry point.

Common examples include:

* Login forms.
* Search fields.
* URL query parameters.
* Request body fields.
* HTTP headers.
* Sorting and filtering parameters.
* Product identifiers.
* Report-generation filters.
* Administrative interfaces.
* GraphQL resolvers that construct SQL.
* Background jobs processing external data.

Input does not need to come directly from a browser. Data received from third-party APIs, imported files, message queues, and other services should also be treated as untrusted unless its integrity and meaning are established.

# 🗁 Parameterized Queries

The most important SQL injection defense is using **parameterized queries**, also known as prepared statements.

A parameterized query separates the SQL structure from the values supplied by users.

Instead of concatenating values into SQL text, the application sends the query and its parameters separately.

**Vulnerable approach**

```javascript
const query = `
    SELECT *
    FROM users
    WHERE email = '${email}'
`;

const result = await db.query(query);
```

**Secure approach using PostgreSQL and node-postgres**

```javascript
const query = `
    SELECT *
    FROM users
    WHERE email = $1
`;

const result = await db.query(query, [email]);
```

The `$1` placeholder represents a parameter value.

The database driver sends the parameter separately rather than treating its contents as SQL syntax.

**Secure approach using MySQL**

```javascript
const [rows] = await connection.execute(
    `
        SELECT *
        FROM users
        WHERE email = ?
    `,
    [email]
);
```

**Secure approach using SQLite**

```javascript
const statement = db.prepare(`
    SELECT *
    FROM users
    WHERE email = ?
`);

const user = statement.get(email);
```

**Secure approach using Python and psycopg**

```python
cursor.execute(
    """
    SELECT *
    FROM users
    WHERE email = %s
    """,
    (email,)
)
```

Notice that parameter placeholder syntax differs between database drivers.

Always follow the parameterization API and placeholder format documented by the driver.

# 🗁 Prepared Statements

A prepared statement separates query structure from parameter values.

Conceptually, the process involves:

* Defining an SQL statement.
* Declaring parameter positions.
* Supplying parameter values.
* Executing the statement.

Example in PostgreSQL:

```sql
PREPARE find_user(text) AS
SELECT *
FROM users
WHERE email = $1;
```

Execute it:

```sql
EXECUTE find_user('alice@example.com');
```

Release it:

```sql
DEALLOCATE find_user;
```

Prepared statements can also improve efficiency when the same query is executed repeatedly, depending on the driver and database execution strategy.

However, prepared statements are not a substitute for authorization. A perfectly parameterized query can still expose data that the current user is not authorized to access.

# 🗁 Dynamic SQL and Identifiers

Parameterized queries protect values, but they generally cannot parameterize SQL identifiers or syntax elements.

Identifiers include:

* Table names.
* Column names.
* Schema names.
* Database names.

Consider a sorting feature:

```javascript
const sortColumn = req.query.sort;

const query = `
    SELECT *
    FROM products
    ORDER BY ${sortColumn}
`;
```

The `sortColumn` value is inserted directly into the SQL statement.

This is unsafe because the input is being used as SQL syntax rather than as a parameter value.

**Use an allowlist**

```javascript
const allowedColumns = {
    name: "name",
    price: "price",
    createdAt: "created_at"
};

const sortColumn =
    allowedColumns[req.query.sort] ?? "created_at";

const query = `
    SELECT *
    FROM products
    ORDER BY ${sortColumn}
`;

const result = await db.query(query);
```

The application accepts only predefined identifiers.

**Handle sort direction separately**

```javascript
const allowedDirections = ["ASC", "DESC"];

const direction = allowedDirections.includes(
    req.query.direction?.toUpperCase()
)
    ? req.query.direction.toUpperCase()
    : "ASC";

const query = `
    SELECT *
    FROM products
    ORDER BY created_at ${direction}
`;

const result = await db.query(query);
```

The direction is selected from a fixed set of SQL keywords.

The general rule is:

* Parameterize values.
* Allowlist identifiers.
* Allowlist SQL keywords and structural choices.
* Never directly interpolate arbitrary user input into SQL syntax.

# 🗁 Input Validation

Input validation checks whether supplied data satisfies the application's expected format and business rules.

Examples:

| Input | Validation |
| --- | --- |
| Email | Valid email format |
| User ID | Expected integer or UUID format |
| Page number | Positive integer within limits |
| Sort field | Approved field name |
| Sort direction | `ASC` or `DESC` |
| Date | Valid date within business rules |
| Status | Approved enumeration value |

Example:

```javascript
function validateUserId(value) {
    const userId = Number(value);

    if (
        !Number.isInteger(userId) ||
        userId <= 0
    ) {
        throw new Error("Invalid user ID");
    }

    return userId;
}
```

Validation improves data quality and reduces unexpected application behavior.

However, input validation alone does not reliably prevent SQL injection. A string that passes validation can still contain SQL syntax.

Use validation alongside parameterized queries.

# 🗁 Escaping User Input

Escaping attempts to transform special characters so that they are interpreted as data rather than SQL syntax.

However, manual SQL escaping is error-prone because escaping rules vary by:

* Database engine.
* Character encoding.
* SQL dialect.
* String literal context.
* Driver implementation.
* SQL statement structure.

A character that is safe in one context may have a different meaning in another.

Therefore:

* Prefer parameterized queries.
* Avoid manually constructing SQL string literals.
* Use database-driver escaping APIs only when specifically required by a supported database API.
* Never assume HTML escaping or JavaScript string escaping protects SQL queries.

# 🗁 SQL Injection in Authentication

Authentication queries are particularly sensitive because SQL injection may allow attackers to bypass intended login checks.

A secure application should not compare passwords directly inside a dynamically constructed SQL statement.

A better authentication process is:

**Retrieve the user**

```javascript
const result = await db.query(
    `
        SELECT id, email, password_hash
        FROM users
        WHERE email = $1
    `,
    [email]
);

const user = result.rows[0];
```

**Verify the password**

```javascript
import bcrypt from "bcrypt";

if (!user) {
    throw new Error("Invalid credentials");
}

const validPassword = await bcrypt.compare(
    password,
    user.password_hash
);

if (!validPassword) {
    throw new Error("Invalid credentials");
}
```

Passwords should be stored using a suitable password-hashing algorithm, such as Argon2id or bcrypt, rather than plaintext or reversible encryption.

Additional authentication controls should include:

* Rate limiting.
* Account lockout or progressive delays where appropriate.
* Secure session management.
* Multi-factor authentication where required.
* Generic authentication failure responses.
* Audit logging of suspicious activity.

# 🗁 SQL Injection in Search Features

Search features frequently accept arbitrary user input.

A parameterized search query protects the SQL structure.

```javascript
const searchTerm = req.query.q;

const result = await db.query(
    `
        SELECT id, name, description
        FROM products
        WHERE name ILIKE $1
    `,
    [`%${searchTerm}%`]
);
```

This prevents the search term from becoming executable SQL syntax.

However, `%` and `_` retain their wildcard meaning in `LIKE` and `ILIKE` patterns.

If the application intends to search for literal characters, it must additionally escape wildcard characters according to the database's pattern-matching rules.

SQL injection prevention and search-pattern semantics are separate concerns.

# 🗁 SQL Injection in Stored Procedures

Stored procedures are not automatically immune to SQL injection.

A stored procedure can still be vulnerable if it concatenates untrusted input into dynamic SQL.

**Unsafe PostgreSQL example**

```sql
CREATE OR REPLACE FUNCTION find_customer(
    customer_name text
)
RETURNS SETOF customers
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY EXECUTE
        'SELECT * FROM customers WHERE name = '''
        || customer_name
        || '''';
END;
$$;
```

The input is incorporated directly into SQL text.

**Safer PostgreSQL example**

```sql
CREATE OR REPLACE FUNCTION find_customer(
    customer_name text
)
RETURNS SETOF customers
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN QUERY EXECUTE
        'SELECT * FROM customers WHERE name = $1'
    USING customer_name;
END;
$$;
```

The `USING` clause supplies the value separately.

For dynamic identifiers, PostgreSQL provides `format()` with identifier and literal formatting options.

Example:

```sql
EXECUTE format(
    'SELECT * FROM %I WHERE name = $1',
    table_name
)
USING customer_name;
```

`%I` safely quotes an SQL identifier. It does not determine whether the selected table is authorized or appropriate.

Dynamic identifiers should still be restricted through an allowlist.

# 🗁 SQL Injection in ORM Applications

Object-relational mappers (ORMs) often provide safe query APIs that parameterize values automatically.

However, using an ORM does not guarantee protection against SQL injection.

**Safe Prisma example**

```javascript
const users = await prisma.user.findMany({
    where: {
        email: userEmail
    }
});
```

**Safe TypeORM example**

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .where("user.email = :email", {
        email: userEmail
    })
    .getMany();
```

**Safe Sequelize example**

```javascript
const users = await User.findAll({
    where: {
        email: userEmail
    }
});
```

Raw SQL APIs require special attention.

**Prisma parameterized raw query**

```javascript
const users = await prisma.$queryRaw`
    SELECT *
    FROM users
    WHERE email = ${userEmail}
`;
```

Avoid unsafe raw-query APIs when they interpolate untrusted input into SQL.

For example, Prisma's `$queryRawUnsafe` requires careful handling and should not receive dynamically concatenated untrusted SQL.

The same principle applies to TypeORM, Sequelize, Drizzle, and other database libraries.

# 🗁 Second-Order SQL Injection

Second-order SQL injection occurs when malicious input is stored in the database and later incorporated unsafely into a different SQL statement.

The initial database operation may be parameterized and safe.

The vulnerability appears when another part of the application retrieves the stored value and uses it to construct dynamic SQL.

Example scenario:

* A user submits a value that is stored safely.
* An administrator later uses that value in a reporting feature.
* The reporting feature concatenates the stored value into SQL.
* The resulting query becomes vulnerable.

This demonstrates why database-stored values should not automatically be trusted.

All data must be handled safely whenever it is used to construct SQL.

# 🗁 Database-Specific Considerations

SQL injection techniques and defenses vary across database systems.

| Database | Common parameter style | Important consideration |
| --- | --- | --- |
| PostgreSQL | `$1`, `$2` | Parameterized execution and safe dynamic SQL |
| MySQL | `?` | Prepared statements and account privileges |
| SQLite | `?`, `:name` | Prepared statements through the database API |
| SQL Server | `@name` | Parameterized commands and dynamic SQL handling |
| Oracle | `:name` | Bind variables and safe dynamic SQL |

The syntax differs, but the underlying security principle is the same: separate data from executable SQL.

# 🗁 Defense in Depth

Parameterized queries are the primary defense, but secure database applications should implement additional layers.

**Least privilege**

Database accounts should have only the permissions needed by their application responsibilities.

**Restricted database network access**

Allow connections only from trusted application hosts and administrative networks.

**Safe error handling**

Do not expose raw SQL statements, stack traces, or database errors to external clients.

**Secure secrets management**

Store database credentials outside source code and rotate them appropriately.

**Monitoring and auditing**

Monitor unusual query patterns, failed authentication attempts, unexpected access, and suspicious database activity.

**Dependency updates**

Keep database drivers, ORMs, and database servers updated.

**Security testing**

Include SQL injection tests in application security reviews and automated testing pipelines.

# 🗁 Logging and Monitoring

Database and application logs can help identify suspicious activity.

Useful indicators include:

* Repeated database syntax errors.
* Unexpected query execution failures.
* Unusual access to sensitive tables.
* Unexpected changes to database records.
* Unusual query volume from a single account.
* Unexpected database connections.
* Repeated authentication failures.
* Queries executed by accounts that should not perform those operations.

Avoid logging plaintext passwords, authentication tokens, or sensitive personal data.

Application logs should include enough contextual information to investigate an event without exposing confidential values.

# 🗁 SQL Injection Testing

Testing should be performed only against systems you own or are authorized to assess.

Useful testing methods include:

**Code review**

Search for:

* SQL string concatenation.
* Template interpolation inside raw SQL.
* Unsafe dynamic SQL.
* Untrusted values used as table or column names.
* ORM raw-query APIs.
* Stored procedures that construct dynamic statements.

**Automated static analysis**

Static analysis tools can identify potentially unsafe data flows from user input to SQL execution.

**Dynamic security testing**

Security testing tools can submit controlled test inputs and inspect application behavior for injection vulnerabilities.

**Database permission testing**

Verify that compromised application credentials cannot perform unauthorized database operations.

**Regression testing**

Add tests to ensure that previously identified injection vulnerabilities remain fixed.

# 🗁 Example Secure Express API

The following example combines input validation, parameterized SQL, password verification, and generic authentication responses.

```javascript
import express from "express";
import bcrypt from "bcrypt";
import { Pool } from "pg";

const app = express();

app.use(express.json());

const pool = new Pool({
    connectionString: process.env.DATABASE_URL
});

app.post("/login", async (req, res, next) => {
    try {
        const { email, password } = req.body;

        if (
            typeof email !== "string" ||
            typeof password !== "string" ||
            email.length > 254 ||
            password.length > 1024
        ) {
            return res.status(400).json({
                message: "Invalid request"
            });
        }

        const result = await pool.query(
            `
                SELECT id, email, password_hash
                FROM users
                WHERE email = $1
                LIMIT 1
            `,
            [email]
        );

        const user = result.rows[0];

        if (!user) {
            return res.status(401).json({
                message: "Invalid credentials"
            });
        }

        const passwordMatches = await bcrypt.compare(
            password,
            user.password_hash
        );

        if (!passwordMatches) {
            return res.status(401).json({
                message: "Invalid credentials"
            });
        }

        return res.status(200).json({
            message: "Authentication successful",
            user: {
                id: user.id,
                email: user.email
            }
        });
    } catch (error) {
        next(error);
    }
});

app.listen(3000);
```

This example demonstrates SQL injection prevention, not a complete production authentication system. A production implementation should also provide secure session or token issuance, rate limiting, CSRF protections where applicable, and centralized error handling.

# 🗁 Common SQL Injection Prevention Mistakes

**Using string concatenation with validation**

Validation does not make arbitrary SQL concatenation safe.

**Assuming an ORM prevents every injection**

Raw SQL and dynamically constructed queries can still introduce vulnerabilities.

**Parameterizing identifiers**

Most SQL parameter APIs bind values, not table names or column names. Use allowlists for identifiers.

**Trusting database-stored values**

Stored values may originate from untrusted users and can become dangerous when reused in dynamic SQL.

**Relying only on WAF rules**

A Web Application Firewall can provide an additional security layer, but it cannot replace safe query construction.

**Using administrative database accounts**

A SQL injection vulnerability becomes more damaging when the application account has excessive privileges.

**Exposing detailed database errors**

Detailed errors can help attackers understand the database structure and query behavior.

# 🗁 Practical Exercise

Build a secure product search API using Node.js, Express, and PostgreSQL.

Assume the database contains:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    category VARCHAR(100),
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

Implement the following features:

* Search products by name.
* Filter products by category.
* Filter products by minimum and maximum price.
* Sort products by name, price, or creation date.
* Support ascending and descending sorting.
* Add pagination.
* Use parameterized queries for all user-supplied values.
* Use allowlists for sorting columns and directions.
* Validate numeric ranges and pagination limits.
* Return generic errors without exposing database internals.

Then test the API with:

* Normal search terms.
* Empty input.
* SQL-looking strings.
* Invalid sort columns.
* Invalid sort directions.
* Negative pagination values.
* Unexpected data types.

Confirm that user input remains data rather than becoming executable SQL.

# 🗁 Knowledge Check

1. What is SQL injection?
2. Why is SQL string concatenation dangerous?
3. What is the difference between in-band and blind SQL injection?
4. How do parameterized queries prevent SQL injection?
5. Why can't ordinary query parameters safely replace table or column names?
6. What is the purpose of an allowlist?
7. Why does input validation alone not prevent SQL injection?
8. Can stored procedures contain SQL injection vulnerabilities?
9. What is second-order SQL injection?
10. Why can ORM applications still be vulnerable?
11. How does least privilege reduce the impact of SQL injection?
12. Why should database error messages not be exposed to clients?

# 🗁 Key Takeaways

* SQL injection occurs when untrusted input changes the intended structure or behavior of an SQL statement.
* Parameterized queries are the primary defense against SQL injection.
* Dynamic identifiers and SQL keywords require strict allowlisting.
* Input validation is useful but does not replace parameterized queries.
* Stored procedures and ORM raw-query APIs can still introduce injection vulnerabilities.
* Stored database values must not automatically be trusted.
* Least privilege limits the damage caused by compromised application queries.
* Secure error handling, monitoring, and security testing provide additional protection.

# 🗁 Further Reading

* OWASP SQL Injection Prevention Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>
* OWASP SQL Injection: <https://owasp.org/www-community/attacks/SQL_Injection>
* PostgreSQL Dynamic SQL: <https://www.postgresql.org/docs/current/plpgsql-statements.html>
* PostgreSQL Prepared Statements: <https://www.postgresql.org/docs/current/sql-prepare.html>
* MySQL Prepared Statements: <https://dev.mysql.com/doc/refman/8.4/en/sql-prepared-statements.html>
* PortSwigger SQL Injection Guide: <https://portswigger.net/web-security/sql-injection>
