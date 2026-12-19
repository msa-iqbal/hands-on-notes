# Stored Procedures

A **stored procedure** is a named collection of SQL statements and procedural instructions stored inside a database. Applications and database clients can execute it whenever they need to perform a particular operation.

Instead of sending several SQL statements individually from an application, you can define the operation once in the database and execute it by calling the procedure.

Stored procedures are commonly used to:

* Group multiple database operations into one reusable unit.
* Centralize business rules and database operations.
* Perform complex data modifications.
* Validate data before performing operations.
* Control transactions when supported by the database.
* Reduce repeated SQL code across applications.

Stored procedures are a database programming concept. Their exact syntax, procedural language, and capabilities vary between database management systems.

# 🗁 Stored Procedure vs Regular SQL Query

A regular SQL query performs a specific database operation when executed.

A stored procedure represents a reusable database operation that can contain multiple SQL statements, variables, conditions, loops, and other procedural logic, depending on the database system.

| Feature | Regular SQL Query | Stored Procedure |
| --- | --- | --- |
| Purpose | Perform a database operation | Execute a reusable database operation |
| Reusability | Query must be reused by the application or client | Defined once and called when needed |
| Multiple statements | Usually executed separately or as a script | Can group multiple statements |
| Procedural logic | Limited in ordinary queries | Supported by many database systems |
| Parameters | Query parameters | Procedure parameters |
| Storage | Usually stored in application code or SQL files | Stored as a database object |
| Execution | Execute the query | Call or execute the procedure |

# 🗁 How Stored Procedures Work

A typical stored procedure workflow looks like this:

* A developer defines a procedure in the database.
* The database stores its definition.
* An application or database client calls the procedure.
* The database executes its statements and procedural logic.
* The procedure may return results, output parameters, or a status depending on the database system.

For example, imagine an application that needs to transfer money between two bank accounts.

The operation may require:

* Checking whether both accounts exist.
* Checking whether the source account has sufficient funds.
* Deducting money from the source account.
* Adding money to the destination account.
* Recording the transaction.

Instead of implementing these database operations as separate application-level queries, a stored procedure can encapsulate the operation.

# 🗁 General Structure

Stored procedure syntax is not identical across database systems.

The following is conceptual pseudocode showing the general structure rather than executable, vendor-specific SQL:

```sql
CREATE PROCEDURE procedure_name(
    parameter_name DATA_TYPE
)
BEGIN
    -- SQL statements

    -- Variables and procedural logic
    -- Conditional statements
    -- Repeated operations

END;
```

The exact syntax depends on the database engine and its procedural language.

For example, different systems may use different keywords, parameter declarations, block delimiters, and procedure invocation syntax.

# 🗁 Creating a Stored Procedure

A stored procedure is generally created using a procedure-definition statement.

Conceptually:

```sql
CREATE PROCEDURE get_customer_by_id(
    customer_id_parameter
)
BEGIN
    SELECT *
    FROM customers
    WHERE id = customer_id_parameter;
END;
```

This example illustrates a procedure that retrieves a customer using an identifier.

The parameter receives a value when the procedure is called.

The actual parameter declaration, data type, variable reference, and block syntax must be adapted to the target database system.

# 🗁 Calling a Stored Procedure

After creating a procedure, an application or database client can invoke it.

A common invocation pattern is:

```sql
CALL procedure_name(argument);
```

Some database systems use different invocation statements or support additional execution options.

For example, the conceptual call might look like:

```sql
CALL get_customer_by_id(101);
```

The database executes the stored procedure using the supplied argument.

# 🗁 Procedure Parameters

Parameters allow a stored procedure to receive values from the application or calling environment.

They make procedures reusable because the same procedure can execute with different input values.

Common parameter categories include:

**Input parameters (IN)**

* Receive values from the caller.
* Used to provide information required by the procedure.
* Commonly used for identifiers, names, amounts, and filtering conditions.

**Output parameters (OUT)**

* Allow a procedure to return a value through a parameter.
* Useful for returning calculated values, identifiers, or operation results.

**Input/output parameters (INOUT)**

* Receive an initial value from the caller.
* May be modified during execution.
* Return the modified value to the caller.

Not every database system supports these parameter modes in the same way.

# 🗁 Variables and Procedural Logic

Many database systems provide procedural extensions that allow stored procedures to do more than execute ordinary SQL statements.

Depending on the database system, procedural features may include:

* Local variables.
* Conditional statements.
* Loops.
* Exception handling.
* Cursors.
* Dynamic SQL.
* Transaction management.

For example, a procedure might calculate a discount based on an order amount:

```text
IF order_amount >= 1000 THEN
    discount = 10%
ELSE
    discount = 5%
END IF
```

This is illustrative procedural pseudocode, not portable SQL syntax.

The procedural language determines how these operations are written.

# 🗁 Stored Procedures and Transactions

Stored procedures can be used to organize multiple database operations into a logical unit.

Consider a bank transfer:

```text
BEGIN TRANSACTION

    Deduct amount from source account

    Add amount to destination account

    Record the transaction

COMMIT
```

If an operation fails, the transaction may need to be rolled back:

```text
BEGIN TRANSACTION

    Perform transfer operations

    IF an operation fails:
        ROLLBACK
    ELSE:
        COMMIT
```

This is conceptual transaction logic.

Important considerations:

* Transaction control inside procedures varies by database system.
* Some systems allow procedures to manage transactions directly.
* Others restrict transaction control depending on the execution context.
* Application-managed transactions may be preferable in some architectures.
* A procedure should not assume that all its statements are automatically atomic.

The transaction behavior must be understood before implementing critical operations.

# 🗁 Stored Procedures vs Functions

Stored procedures and database functions are both reusable database routines, but they serve different purposes.

| Feature | Stored Procedure | Database Function |
| --- | --- | --- |
| Main purpose | Perform an operation | Calculate or return a value |
| Invocation | Usually called using a procedure invocation statement | Often used in SQL expressions |
| Return behavior | May return results or output parameters | Returns a defined result |
| Data modification | Commonly used for modifications | Depends on database restrictions |
| Transaction control | May be supported | Often more restricted |
| Usage | Business operations and workflows | Calculations and reusable expressions |

These are general distinctions. Exact behavior depends on the database engine.

# 🗁 Advantages of Stored Procedures

**Reusability**

A procedure can be created once and executed multiple times by different applications or clients.

**Centralized database logic**

Database operations and selected business rules can be maintained in one place.

**Reduced application-side repetition**

Applications can call a single procedure instead of repeatedly implementing the same sequence of database operations.

**Access control**

Database permissions can allow users to execute a procedure without granting direct access to every underlying table, depending on the database's security model.

**Reduced network communication**

A procedure can execute multiple database operations within the database server, potentially reducing repeated application-to-database round trips.

**Maintainability**

Changes to a centralized procedure can benefit multiple applications that use it, provided the procedure's interface remains compatible.

# 🗁 Disadvantages of Stored Procedures

**Database dependency**

Procedural languages and syntax vary between database systems. Moving procedures between database engines may require rewriting them.

**Testing complexity**

Procedures may require database-specific test environments and testing strategies.

**Debugging difficulty**

Debugging procedural database code can be more complicated than debugging ordinary application code, depending on available tools.

**Business logic distribution**

If business rules are divided between application code and stored procedures without clear boundaries, the overall system becomes harder to understand and maintain.

**Version control challenges**

Procedure definitions should be maintained through database migration files or another controlled deployment process.

**Database workload**

Complex procedures can increase database server workload, particularly when they perform expensive queries or large amounts of procedural processing.

# 🗁 Security Considerations

Stored procedures can help implement database security, but they are not automatically secure.

Important practices include:

* Use parameterized inputs rather than constructing SQL statements through unsafe string concatenation.
* Validate input values.
* Apply the principle of least privilege.
* Grant execution permissions only to authorized users and applications.
* Understand the difference between execution under caller privileges and elevated or owner privileges.
* Avoid exposing sensitive data through returned results or error messages.
* Review dynamic SQL carefully.
* Audit important database operations.

Dynamic SQL deserves particular attention because constructing SQL statements from untrusted input can introduce SQL injection vulnerabilities.

# 🗁 Stored Procedures in Different Database Systems

Stored procedure implementations differ across database management systems.

| Database System | Procedural Language or Implementation |
| --- | --- |
| PostgreSQL | PL/pgSQL and other supported procedural languages |
| MySQL | Stored programs using MySQL procedural SQL |
| Microsoft SQL Server | Transact-SQL (T-SQL) |
| Oracle Database | PL/SQL |
| MariaDB | Stored programs using MariaDB procedural SQL |

The general concept remains similar, but syntax, parameter modes, transaction behavior, error handling, and supported features differ.

This distinction is important when learning SQL: a procedure written for one database should not be assumed to work unchanged in another.

# 🗁 Best Practices

* Use descriptive procedure names that communicate their purpose.
* Keep procedures focused on a clearly defined operation.
* Use parameters instead of hardcoding values.
* Validate inputs before performing important operations.
* Handle errors and exceptional conditions appropriately.
* Use transactions when multiple operations must succeed or fail together.
* Avoid unnecessary procedural logic when a straightforward SQL statement is sufficient.
* Apply appropriate permissions to procedure execution.
* Document parameters, expected results, and side effects.
* Maintain procedure definitions through version-controlled database migrations.
* Avoid mixing application responsibilities and database responsibilities without a clear architectural boundary.
* Test procedures with valid, invalid, boundary, and failure-case inputs.

# 🗁 Practical Use Cases

Stored procedures are commonly useful in scenarios such as:

**Banking operations**

* Money transfers.
* Account balance updates.
* Transaction recording.

**E-commerce systems**

* Order creation.
* Inventory updates.
* Payment status changes.
* Order cancellation workflows.

**User management**

* User registration operations.
* Account status updates.
* Role assignment.

**Reporting systems**

* Generating business reports.
* Aggregating operational data.
* Producing reusable database reports.

**Enterprise applications**

* Centralized business operations.
* Data validation.
* Multi-step database workflows.

# 🗁 Practice Exercises

**Beginner**

* Explain what a stored procedure is.
* Describe the difference between a regular SQL query and a stored procedure.
* Identify three advantages of stored procedures.
* Explain the purpose of input and output parameters.

**Intermediate**

* Design a conceptual procedure for retrieving a customer by ID.
* Design a procedure that calculates a product's final price after applying a discount.
* Describe how a procedure could handle an order creation workflow.
* Compare stored procedures and database functions.

**Advanced**

* Design a transaction-safe bank transfer procedure.
* Explain how stored procedure execution permissions can improve database security.
* Describe the risks of using dynamic SQL.
* Explain how you would version-control and deploy stored procedure changes.
* Compare stored procedure implementations across PostgreSQL, MySQL, and SQL Server.

# 🗁 Knowledge Check

* What is a stored procedure?
* Where is a stored procedure defined and stored?
* How does an application execute a stored procedure?
* What is the purpose of procedure parameters?
* What are the differences between IN, OUT, and INOUT parameters?
* How can stored procedures organize transactional operations?
* What are the differences between stored procedures and functions?
* Why is stored procedure syntax database-dependent?
* How can stored procedures contribute to database security?
* What are the disadvantages of placing too much business logic inside the database?

# 🗁 Key Takeaways

* A stored procedure is a reusable database routine containing SQL statements and potentially procedural logic.
* Procedures can group multiple database operations into a single callable unit.
* Parameters allow procedures to receive input and, where supported, return output values.
* Stored procedures can help centralize database operations and enforce access control.
* Transaction handling and procedural capabilities vary between database systems.
* Stored procedure syntax is not universally portable across database engines.
* SQL concepts should be understood separately from database-specific implementations.

# 🗁 Further Learning

* [ISO/IEC 9075 — SQL Standard](https://www.iso.org/standard/76583.html)
* [PostgreSQL Documentation — SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)
* [MySQL Documentation — Stored Objects](https://dev.mysql.com/doc/refman/8.4/en/stored-objects.html)
* [Microsoft Learn — Transact-SQL Reference](https://learn.microsoft.com/en-us/sql/t-sql/language-reference)
* [Oracle Database — PL/SQL Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/)
