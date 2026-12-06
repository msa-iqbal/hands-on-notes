# SQL Injection

SQL Injection (SQLi) is a security vulnerability that occurs when an application incorporates untrusted input into SQL statements without properly separating data from executable SQL instructions.

An attacker may manipulate database queries to access, modify, delete, or otherwise interact with data beyond the application's intended permissions.

SQL Injection is one of the most important web application security vulnerabilities because databases frequently contain sensitive information, authentication records, business data, and confidential user information.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand how SQL Injection works.
* Identify vulnerable SQL query construction patterns.
* Understand common SQL Injection techniques.
* Prevent SQL Injection using parameterized queries.
* Apply secure database access patterns in backend applications.
* Test applications for SQL Injection vulnerabilities.
* Understand the limitations of ORM-based protection.

# 🗁 Understanding SQL Injection

SQL Injection occurs when an application treats untrusted input as part of an SQL command rather than as data.

Consider an application that authenticates users using an SQL query.

Unsafe implementation:

```javascript
const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
  AND password = '${password}'
`;
```

The application inserts user-controlled values directly into the SQL statement.

This creates an opportunity for an attacker to alter the query's intended structure.

### 🖆 Normal Query Execution

Suppose the application receives:

```text
email: user@example.com
password: user-supplied-password
```

The resulting SQL statement is:

```sql
SELECT *
FROM users
WHERE email = 'user@example.com'
AND password = 'user-supplied-password';
```

The database interprets the supplied values as part of the SQL statement.

### 🖆 Vulnerable Query Construction

If an application directly concatenates input into SQL, specially crafted input can change the logical conditions of the query.

The problem is not that SQL accepts special characters. The problem is that the application fails to distinguish between SQL syntax and user-controlled data.

### 🖆 The Core Vulnerability

```mermaid
flowchart TD
    A["User Input"] --> B["Application"]
    B --> C["String Concatenation"]
    C --> D["SQL Statement"]
    D --> E["Database Parser"]
    E --> F["Query Execution"]

    G["Attacker-Controlled Input"] --> C
    G -.-> H["Unexpected SQL Structure"]
    H -.-> E
```

# 🗁 How SQL Injection Happens

SQL Injection generally follows a sequence of events.

### 🖆 Step 1: Identify an Input Point

An attacker identifies an application feature that accepts user-controlled input.

Examples:

* Login forms.
* Search fields.
* URL parameters.
* API request bodies.
* Filtering and sorting parameters.
* Report-generation interfaces.

### 🖆 Step 2: Identify Database Interaction

The input is processed by backend code that constructs or executes an SQL statement.

### 🖆 Step 3: Determine Whether Input Is Interpreted as SQL

The attacker examines how the application handles unexpected input.

A vulnerable application may allow input to alter the intended SQL statement.

### 🖆 Step 4: Exploit the Vulnerability

Depending on database permissions and application behavior, exploitation may result in:

* Authentication bypass.
* Unauthorized data retrieval.
* Modification of database records.
* Deletion of data.
* Access to database metadata.
* Execution of database-specific operations.

### 🖆 Step 5: Assess the Impact

The consequences depend on the database account's permissions, database configuration, application architecture, and available database features.

# 🗁 Types of SQL Injection

SQL Injection has several forms. Understanding these categories helps security engineers identify vulnerabilities and select appropriate testing techniques.

### 🖆 In-Band SQL Injection

In-band SQL Injection occurs when an attacker can use the same communication channel to send malicious input and receive the results.

It is generally easier to identify because the application exposes database-related output through its normal response.

Two common forms are error-based and UNION-based SQL Injection.

### 🖆 Error-Based SQL Injection

Error-based SQL Injection uses database error behavior to reveal information about the database or query structure.

Potentially exposed information includes:

* Database engine details.
* Table or column names.
* Query structure.
* Database error messages.
* Internal implementation details.

Applications should not expose raw database errors to users.

### 🖆 UNION-Based SQL Injection

UNION-based SQL Injection abuses SQL's `UNION` operator to combine results from multiple queries.

The vulnerability exists when an attacker can manipulate a query in a way that allows unintended result sets to be returned.

A vulnerable search or lookup endpoint may expose information from unrelated database tables.

### 🖆 Blind SQL Injection

Blind SQL Injection occurs when an application does not directly return database results or useful database errors.

Instead, an attacker infers information from differences in application behavior.

Two common forms are:

**Boolean-Based Blind SQL Injection**

The attacker observes whether a request produces different responses depending on whether a database condition evaluates to true or false.

**Time-Based Blind SQL Injection**

The attacker observes response-time differences caused by database operations that deliberately introduce delays.

Time-based testing can be noisy and may be affected by network latency, caching, application load, and database performance.

### 🖆 Out-of-Band SQL Injection

Out-of-band SQL Injection occurs when the database can communicate with an external system through a separate channel.

It may be possible when:

* The database supports external network operations.
* Outbound communication is permitted.
* The database account has sufficient privileges.
* The attacker can cause an observable external interaction.

This technique is highly dependent on database features and infrastructure configuration.

### 🖆 SQL Injection Classification

```mermaid
flowchart TD
    A["SQL Injection"] --> B["In-Band"]
    A --> C["Blind"]
    A --> D["Out-of-Band"]

    B --> E["Error-Based"]
    B --> F["UNION-Based"]

    C --> G["Boolean-Based"]
    C --> H["Time-Based"]
```

# 🗁 Common SQL Injection Entry Points

SQL Injection is not limited to login forms. Any application functionality that builds SQL statements using untrusted input may be affected.

### 🖆 Login Forms

Authentication queries may be vulnerable when email addresses, usernames, or passwords are concatenated into SQL statements.

### 🖆 Search Functionality

Search fields may be vulnerable when search terms are directly inserted into database queries.

### 🖆 URL Parameters

Example:

```http
GET /api/products?category=electronics
```

The backend may use the `category` parameter to construct a database query.

### 🖆 Filtering and Sorting

Applications frequently accept parameters such as:

```text
status
category
sort
order
page
limit
```

These parameters must be handled safely.

Values used as SQL identifiers or keywords require special handling because ordinary query parameters generally cannot represent table names, column names, or SQL keywords.

### 🖆 API Request Bodies

Example:

```json
{
  "email": "user@example.com",
  "status": "active"
}
```

JSON input is not inherently safe. The backend must still validate values and use secure database APIs.

### 🖆 Administrative Reports

Dynamic reporting systems sometimes allow users to select columns, filters, or sorting expressions.

These features require strict control over which database operations users are allowed to request.

# 🗁 Vulnerable SQL Query Patterns

Understanding insecure coding patterns is essential for identifying SQL Injection vulnerabilities.

### 🖆 String Concatenation

Unsafe:

```javascript
const query =
  "SELECT * FROM users WHERE email = '" +
  email +
  "'";
```

The application inserts the input directly into SQL syntax.

### 🖆 Template Literals

Unsafe:

```javascript
const query = `
  SELECT *
  FROM products
  WHERE category = '${category}'
`;
```

Template literals improve readability but do not provide SQL Injection protection.

### 🖆 Dynamic Query Construction

Unsafe:

```javascript
const query = `
  SELECT *
  FROM users
  ORDER BY ${sortColumn}
`;
```

The sorting column is inserted directly into the SQL statement.

Even when other query values are parameterized, dynamically inserting identifiers can create SQL Injection vulnerabilities.

### 🖆 Unsafe ORM Usage

An ORM does not automatically protect every query.

Unsafe raw-query example:

```javascript
const users = await sequelize.query(
  `SELECT * FROM users WHERE email = '${email}'`
);
```

Using an ORM does not make string concatenation safe.

# 🗁 SQL Injection Prevention

The most effective defense is to separate SQL instructions from user-controlled data.

### 🖆 Parameterized Queries

Parameterized queries allow the application to define the SQL statement separately from the values supplied by users.

The database driver handles the parameter values as data rather than interpreting them as SQL syntax.

Example using PostgreSQL and Node.js:

```javascript
const result = await pool.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

Here:

* `$1` is a parameter placeholder.
* `email` is supplied separately.
* The database driver binds the value safely.

### 🖆 Parameterized Queries with Multiple Values

```javascript
const result = await pool.query(
  `
    SELECT id, name, email
    FROM users
    WHERE status = $1
    AND department_id = $2
  `,
  ["active", departmentId]
);
```

Each placeholder represents a separate value.

### 🖆 Prepared Statements

Prepared statements separate query structure from parameter values.

Conceptually:

```mermaid
sequenceDiagram
    participant App as Application
    participant DB as Database

    App->>DB: Prepare SQL statement
    DB-->>App: Statement prepared
    App->>DB: Execute with parameter values
    DB->>DB: Process values as data
    DB-->>App: Query results
```

The statement structure is established independently of the supplied values.

### 🖆 Input Validation

Input validation ensures that application data follows the expected format.

Examples:

| Input | Expected Validation |
|---|---|
| User ID | Positive integer or valid identifier |
| Email | Valid email format |
| Status | Approved application values |
| Page number | Positive integer |
| Page size | Integer within an allowed range |
| Sort direction | `ASC` or `DESC` |
| Category | Existing permitted category |

Input validation is an additional security layer. It does not replace parameterized queries.

### 🖆 Allowlist-Based Validation

When users can choose a sorting column, use an explicit allowlist.

```javascript
const allowedSortColumns = {
  name: "name",
  price: "price",
  createdAt: "created_at"
};

const sortColumn =
  allowedSortColumns[req.query.sort] ?? "created_at";

const result = await pool.query(
  `
    SELECT id, name, price
    FROM products
    ORDER BY ${sortColumn}
  `
);
```

The dynamic SQL identifier comes only from a fixed set of developer-controlled values.

For sorting direction:

```javascript
const direction =
  req.query.direction === "asc" ? "ASC" : "DESC";
```

The direction is also selected from a fixed allowlist.

This approach is appropriate for controlled SQL identifiers and keywords. Ordinary user-supplied values should still use parameters.

### 🖆 Least-Privilege Database Accounts

The application should connect to the database using an account with only the permissions it needs.

For example:

* A read-only reporting service should not have write permissions.
* A normal application account should not have database administration privileges.
* Database schema changes should use a separate deployment identity.
* Administrative operations should use tightly controlled accounts.

Parameterized queries prevent SQL Injection through values, but least privilege limits the damage if another vulnerability exists.

### 🖆 Safe Error Handling

Avoid exposing raw database errors to users.

Unsafe response:

```javascript
res.status(500).json({
  error: error.message
});
```

Safer response:

```javascript
logger.error({
  event: "database_operation_failed",
  requestId: req.id
});

res.status(500).json({
  message: "An unexpected error occurred"
});
```

Detailed diagnostic information should remain in appropriately protected server-side logs.

# 🗁 SQL Injection Prevention in Different Technologies

Different database drivers use different placeholder conventions. The security principle remains the same: bind values separately from SQL instructions.

### 🖆 PostgreSQL with Node.js

Using the `pg` package:

```javascript
const result = await pool.query(
  "SELECT * FROM users WHERE id = $1",
  [userId]
);
```

PostgreSQL uses numbered placeholders such as `$1`, `$2`, and `$3`.

### 🖆 MySQL with Node.js

Using a MySQL driver:

```javascript
const [rows] = await connection.execute(
  "SELECT * FROM users WHERE email = ?",
  [email]
);
```

MySQL drivers commonly use `?` placeholders.

Use the driver's documented parameterized execution method rather than assuming every query API handles placeholders identically.

### 🖆 SQLite with Node.js

Using a SQLite prepared statement API:

```javascript
const statement = db.prepare(
  "SELECT * FROM users WHERE id = ?"
);

const user = statement.get(userId);
```

The placeholder is bound separately from the SQL statement.

### 🖆 PHP with PDO

```php
$stmt = $pdo->prepare(
    "SELECT * FROM users WHERE email = :email"
);

$stmt->execute([
    "email" => $email
]);

$user = $stmt->fetch();
```

PDO supports named and positional parameters.

### 🖆 Python with SQLite

```python
cursor.execute(
    "SELECT * FROM users WHERE email = ?",
    (email,)
)

user = cursor.fetchone()
```

Do not construct SQL statements by concatenating user-controlled values.

# 🗁 SQL Injection and ORMs

Object-Relational Mapping (ORM) tools provide abstractions for database operations.

Common examples include:

* Prisma
* Sequelize
* TypeORM
* Drizzle ORM
* SQLAlchemy
* Django ORM
* Entity Framework

ORMs often generate parameterized queries for ordinary operations, but developers can still introduce SQL Injection through unsafe raw SQL, dynamic identifiers, or improperly constructed query fragments.

### 🖆 Safe ORM Query

Illustrative Prisma example:

```typescript
const user = await prisma.user.findUnique({
  where: {
    email: userEmail
  }
});
```

The ORM handles the query structure and value binding.

### 🖆 Unsafe Raw SQL

```typescript
const users = await prisma.$queryRawUnsafe(
  `SELECT * FROM users WHERE email = '${userEmail}'`
);
```

This is unsafe because the input is inserted into the SQL statement.

### 🖆 Safer Raw SQL

```typescript
const users = await prisma.$queryRaw`
  SELECT *
  FROM users
  WHERE email = ${userEmail}
`;
```

The tagged-template API supports parameter binding.

Always consult the ORM's documentation for the security guarantees of the specific API being used.

# 🗁 SQL Injection Testing

SQL Injection testing should be performed only against applications and environments for which testing is authorized.

The goal is to identify whether user-controlled input can alter SQL query behavior.

### 🖆 Manual Testing

A security tester should inspect:

* Input fields that reach database queries.
* API parameters used in database filters.
* Search and sorting functionality.
* Authentication-related database operations.
* Raw SQL execution paths.
* Error handling and response behavior.

Testing should use a controlled environment and non-destructive test data.

### 🖆 Automated Testing

Several tools can assist with SQL Injection assessment.

| Tool | Purpose |
|---|---|
| OWASP ZAP | Web application security testing |
| Burp Suite | Intercepting proxy and application security testing |
| sqlmap | Automated SQL Injection detection and assessment |
| Semgrep | Static analysis for vulnerable code patterns |
| CodeQL | Semantic code analysis and vulnerability detection |

Automated findings require manual verification. Tools may produce false positives or fail to identify business-logic vulnerabilities.

### 🖆 Static Application Security Testing

SAST can identify risky query construction patterns before deployment.

Examples of patterns to review:

* String concatenation in SQL queries.
* Template literals containing user-controlled values.
* Unsafe raw-query APIs.
* Dynamic query fragments.
* Untrusted data flowing into database execution functions.

### 🖆 Dynamic Application Security Testing

DAST evaluates the running application and can help identify whether external input affects database query behavior.

A DAST process should account for authentication, authorization, application state, and the possibility of false positives.

### 🖆 SQL Injection Testing Workflow

```mermaid
flowchart TD
    A["Define Authorized Scope"] --> B["Identify Database-Driven Inputs"]
    B --> C["Trace Input to SQL Execution"]
    C --> D["Perform Controlled Tests"]
    D --> E["Analyze Application Responses"]
    E --> F{"SQL Injection Confirmed?"}
    F -->|Yes| G["Document Evidence and Impact"]
    F -->|No| H["Record Testing Results"]
    G --> I["Apply Remediation"]
    H --> J["Review Coverage"]
    I --> K["Retest"]
    K --> L["Close Finding"]
```

# 🗁 Common SQL Injection Mistakes

### 🖆 Escaping Input Manually

Developers sometimes attempt to prevent SQL Injection by manually escaping special characters.

This is error-prone because escaping behavior varies by database engine, connection settings, encoding, and SQL context.

Prefer parameterized queries.

### 🖆 Relying Only on Input Validation

Input validation cannot reliably replace query parameterization.

An email address, search phrase, or product name may contain characters that are valid data but could alter a poorly constructed SQL statement.

### 🖆 Assuming ORM Means Automatic Security

ORMs reduce the need to write raw SQL, but unsafe raw-query APIs and dynamic query construction can still introduce vulnerabilities.

### 🖆 Hiding Database Errors Without Fixing the Vulnerability

Suppressing SQL errors may reduce information disclosure, but it does not prevent SQL Injection.

The query construction must still be corrected.

### 🖆 Using Weak Database Permissions

Even if an application has parameterized queries, excessive database permissions increase the impact of other security weaknesses.

### 🖆 Trusting Frontend Validation

Client-side validation can be bypassed.

Validation and authorization must be enforced on the server.

# 🗁 SQL Injection Security Architecture

A secure database access architecture should establish clear boundaries between external input, application logic, and database execution.

```mermaid
flowchart TD
    A["Client Request"] --> B["API Controller"]
    B --> C["Authentication"]
    C --> D["Authorization"]
    D --> E["Input Validation"]
    E --> F["Application Service"]
    F --> G["Repository or Data Access Layer"]
    G --> H["Parameterized SQL"]
    H --> I["Database"]

    I --> J["Query Results"]
    J --> K["Response Mapping"]
    K --> L["Client Response"]

    M["Least-Privilege Database Account"] -.-> I
    N["Protected Server-Side Logging"] -.-> F
```

### 🖆 Architectural Responsibilities

| Layer | Responsibility |
|---|---|
| Client | Submit data and display results |
| API Controller | Parse and validate request structure |
| Authentication | Establish user identity |
| Authorization | Verify permissions |
| Application Service | Enforce business rules |
| Repository | Execute secure database operations |
| Database | Store and retrieve data |
| Logging | Record relevant security and operational events |

The repository or data-access layer should centralize database interaction where practical, making query construction easier to review and test.

# 🗁 SQL Injection Incident Response

If SQL Injection is discovered in a production application, remediation should address both the vulnerable code and the potential consequences of exploitation.

### 🖆 Immediate Actions

* Identify the affected endpoints and database queries.
* Assess whether sensitive data may have been accessed or modified.
* Review database and application logs.
* Restrict excessive database permissions.
* Apply temporary mitigations where necessary.
* Preserve relevant evidence for investigation.

### 🖆 Remediation

* Replace unsafe query construction with parameterized queries.
* Review all similar query paths.
* Remove unnecessary database privileges.
* Improve error handling.
* Add automated security tests.
* Scan related application components.
* Review exposed credentials and rotate them if compromise is suspected.

### 🖆 Recovery and Verification

* Deploy the corrected application.
* Retest the vulnerable endpoints.
* Verify that unauthorized query manipulation is no longer possible.
* Review data integrity.
* Monitor for suspicious database activity.
* Document the incident and lessons learned.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Vulnerable Search Endpoint

Create a small application in an isolated development environment.

Implement a search endpoint that uses direct string concatenation in a database query.

Then:

* Identify why the implementation is vulnerable.
* Trace how user input reaches SQL execution.
* Replace the query with parameterized SQL.
* Compare the behavior of both implementations.
* Add tests that verify user input remains data.

Do not use a production database or real user information.

### 🖆 Exercise: Secure a Login Endpoint

Build a login endpoint using PostgreSQL and Node.js.

Requirements:

* Accept an email address and password.
* Retrieve the account using a parameterized query.
* Verify the password using a dedicated password-hashing library.
* Return generic authentication failure messages.
* Record security events without logging credentials.
* Apply appropriate rate limiting.
* Avoid revealing whether an account exists.

### 🖆 Exercise: Review Dynamic Sorting

Implement a product listing endpoint that supports:

* Sorting by name.
* Sorting by price.
* Sorting by creation date.
* Ascending and descending order.
* Pagination.

Requirements:

* Use an allowlist for SQL identifiers.
* Validate pagination values.
* Use parameterized values for filters.
* Reject or safely normalize unsupported sort options.

### 🖆 Exercise: Security Code Review

Review the following patterns and identify the problem:

```javascript
const query = `SELECT * FROM orders WHERE id = ${orderId}`;
```

```javascript
const query = `
  SELECT * FROM products
  WHERE category = '${category}'
`;
```

```javascript
const query = `
  SELECT * FROM users
  ORDER BY ${req.query.sort}
`;
```

For each example:

* Identify the untrusted input.
* Explain the vulnerability.
* Propose a secure implementation.
* Explain how you would test the correction.

# 🗁 Key Takeaways

* SQL Injection occurs when untrusted input changes the structure or meaning of an SQL statement.
* It can affect authentication, search, filtering, sorting, reporting, and API endpoints.
* Common categories include in-band, blind, and out-of-band SQL Injection.
* Parameterized queries are the primary defense for user-supplied SQL values.
* SQL identifiers and keywords require controlled allowlists rather than ordinary value parameters.
* Input validation adds protection but does not replace parameterization.
* ORMs help reduce risk but do not automatically secure unsafe raw SQL.
* Least-privilege database accounts limit the impact of successful attacks.
* Database errors should not expose internal implementation details.
* Security testing should combine code review, automated analysis, and controlled runtime testing.

# 🗁 Further Reading

* [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
* [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
* [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
* [PostgreSQL Documentation – SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)
* [Node.js PostgreSQL Client – node-postgres](https://node-postgres.com/)
* [MySQL Documentation – Prepared Statements](https://dev.mysql.com/doc/refman/8.4/en/sql-prepared-statements.html)
* [Prisma Documentation – Raw Queries](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries)
