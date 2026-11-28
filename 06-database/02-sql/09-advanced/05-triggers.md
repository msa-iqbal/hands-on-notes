# Database Triggers

A **database trigger** is a database object that automatically executes a predefined operation when a specified event occurs in the database.

Unlike a stored procedure, which is generally executed explicitly by an application or database user, a trigger is activated automatically when its triggering event takes place.

Triggers are commonly used to:

* Maintain audit records.
* Track changes to database records.
* Enforce certain data-related rules.
* Maintain related data.
* Record important database events.
* Perform automatic actions when data is inserted, updated, or deleted.

Triggers are supported by many relational database systems, but their syntax, available events, execution timing, and capabilities vary between database engines.

# 🗁 How Database Triggers Work

A trigger is associated with a database object, usually a table or view, and responds to a configured event.

A typical trigger workflow looks like this:

* A developer defines a trigger.
* The trigger is associated with a database object.
* A triggering event occurs.
* The database automatically executes the trigger's logic.
* The trigger performs its configured operation according to the database's rules.

For example, consider an application that stores employee information.

Whenever an employee's salary changes, the application may need to record:

* The employee identifier.
* The previous salary.
* The new salary.
* The time of the change.
* The user responsible for the change.

A trigger can automatically record this information in an audit table whenever a salary update occurs.

# 🗁 General Trigger Structure

The following pseudocode illustrates the general structure of a database trigger:

```text
CREATE TRIGGER trigger_name
    TRIGGER_TIMING
    TRIGGER_EVENT
    ON target_table

BEGIN
    -- Trigger implementation
    -- SQL statements
END;
```

This is conceptual pseudocode, not portable SQL syntax.

Actual trigger definitions differ between database systems.

For example, some systems use separate statements for defining a trigger and its procedural body, while others provide different event and execution syntax.

# 🗁 Trigger Events

A trigger is activated by a particular event.

Common data-related trigger events include:

**INSERT**

Activated when new records are inserted into a table.

Example use cases:

* Recording newly created customer accounts.
* Generating audit records.
* Maintaining related information.

**UPDATE**

Activated when existing records are modified.

Example use cases:

* Tracking changes to employee salaries.
* Recording changes to customer information.
* Maintaining modification history.

**DELETE**

Activated when records are removed.

Example use cases:

* Recording deleted records.
* Maintaining audit history.
* Performing related cleanup operations.

Some database systems also support triggers for events such as:

* Database schema changes.
* Table creation or deletion.
* User login or other database-level events.

These capabilities are database-specific.

# 🗁 Trigger Execution Timing

Triggers may execute at different points relative to the triggering event.

The two common timing categories are:

**BEFORE triggers**

Execute before the triggering operation is completed.

Common purposes:

* Validate incoming data.
* Modify values before they are stored, where supported.
* Prevent operations that violate specified rules.

**AFTER triggers**

Execute after the triggering operation has occurred.

Common purposes:

* Record audit information.
* Update related data.
* Perform additional operations based on a completed change.

Some database systems provide additional timing options, such as `INSTEAD OF` triggers.

An `INSTEAD OF` trigger executes in place of the original operation and is commonly used with views where supported.

The available timing options and their behavior depend on the database engine.

# 🗁 Row-Level vs Statement-Level Triggers

Database triggers can execute once for each affected row or once for the entire triggering statement.

**Row-level triggers**

* Execute separately for each affected row.
* Can access information associated with individual rows, depending on the database system.
* Useful when each changed record requires individual processing.

Example:

An update statement modifies 100 employee records.

A row-level trigger may execute 100 times.

**Statement-level triggers**

* Execute once for the triggering SQL statement.
* Can respond to an operation affecting multiple rows.
* Useful for operations that require one action per statement rather than one action per record.

Example:

An update statement modifies 100 employee records.

A statement-level trigger may execute only once.

Not every database system supports both trigger types in the same way.

# 🗁 OLD and NEW Values

Some database systems provide special references that allow triggers to access values associated with the triggering operation.

Two common concepts are:

**OLD**

Represents the previous version of a row.

Commonly useful during:

* UPDATE operations.
* DELETE operations.

**NEW**

Represents the new version of a row.

Commonly useful during:

* INSERT operations.
* UPDATE operations.

For example, when an employee's salary changes:

```text
OLD.salary = 50000
NEW.salary = 60000
```

The trigger can use these values to record the salary change.

The exact names, availability, and usage rules depend on the database system and trigger type.

# 🗁 Practical Example: Audit Logging

Imagine an employee management application.

The database contains an `employees` table:

```sql
CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10, 2)
);
```

An audit table records salary changes:

```sql
CREATE TABLE salary_audit (
    id INTEGER PRIMARY KEY,
    employee_id INTEGER,
    old_salary DECIMAL(10, 2),
    new_salary DECIMAL(10, 2),
    changed_at TIMESTAMP
);
```

Whenever an employee's salary changes, the application needs to insert an audit record.

The conceptual trigger logic is:

```text
WHEN an employee salary is updated:

    INSERT INTO salary_audit (
        employee_id,
        old_salary,
        new_salary,
        changed_at
    )
    VALUES (
        employee.id,
        OLD.salary,
        NEW.salary,
        CURRENT_TIMESTAMP
    );
```

This example illustrates the intended behavior rather than executable SQL.

The actual trigger implementation depends on the database engine.

# 🗁 Database-Specific Trigger Syntax

Trigger syntax is not completely portable across database systems.

Different database engines provide different mechanisms for defining trigger events, timing, procedural bodies, and access to old and new row values.

For example:

* PostgreSQL supports triggers with functions and procedural languages such as PL/pgSQL.
* MySQL supports triggers associated with table events.
* Microsoft SQL Server uses DML triggers and provides special logical tables such as `inserted` and `deleted`.
* Oracle Database supports triggers implemented through PL/SQL.

The general trigger concept remains similar, but implementations must follow the relevant database documentation.

# 🗁 Trigger Execution and Transactions

Triggers often execute as part of the database operation that activates them.

For example, an update operation may activate a trigger that inserts an audit record.

Conceptually:

```text
BEGIN TRANSACTION

    UPDATE employee salary

    Trigger executes:
        INSERT salary audit record

COMMIT
```

In many relational database systems, trigger operations participate in the transaction of the triggering statement.

If the transaction is rolled back, the trigger's transactional database changes are generally rolled back as well.

This behavior is important for maintaining data consistency.

However, exact behavior can differ for external effects, non-transactional storage engines, and database-specific trigger features.

# 🗁 Common Types of Triggers

Triggers can be categorized according to the events and objects they monitor.

**DML triggers**

Respond to data manipulation operations.

Common events:

* INSERT.
* UPDATE.
* DELETE.

Typical uses:

* Audit logging.
* Data validation.
* Maintaining related records.

**DDL triggers**

Respond to data definition operations where supported.

Examples of monitored operations may include:

* CREATE.
* ALTER.
* DROP.

Typical uses:

* Monitoring schema modifications.
* Auditing database structure changes.
* Enforcing selected administrative policies.

**Database event triggers**

Respond to database-level events supported by particular database systems.

Examples may include:

* Login events.
* Startup events.
* Shutdown events.

These trigger categories are not universally available across database engines.

# 🗁 Triggers vs Stored Procedures

Triggers and stored procedures are both database routines, but they differ in how they are executed.

| Feature | Trigger | Stored Procedure |
| --- | --- | --- |
| Execution | Automatically activated by an event | Explicitly invoked |
| Activation | Associated with a triggering event | Called by an application or database user |
| Parameters | Usually receives event-related context | Can accept explicitly supplied parameters |
| Main purpose | Automatically respond to database events | Perform reusable database operations |
| Typical use | Auditing and automatic data-related actions | Business operations and workflows |
| Execution timing | Determined by trigger configuration | Determined by the caller |
| Reusability | Associated with specific database events | Can be explicitly reused by different callers |

A trigger is useful when an operation must happen automatically whenever a particular event occurs.

A stored procedure is useful when an application needs to execute a specific database operation explicitly.

# 🗁 Triggers vs Functions

Functions and triggers both contain reusable database logic, but they have different responsibilities.

| Feature | Trigger | Function |
| --- | --- | --- |
| Main purpose | Respond to database events | Perform an operation and return a result |
| Invocation | Automatically activated | Usually explicitly called |
| Association | Associated with a database object or event | Defined as a reusable routine |
| Return behavior | Depends on trigger implementation | Designed to return a defined result |
| Typical use | Audit logging and automatic actions | Calculations and data transformations |

Some database systems require trigger logic to be implemented through a function or procedural routine.

This does not make the function and trigger the same database object.

# 🗁 Advantages of Database Triggers

**Automatic execution**

Triggers execute automatically when their configured events occur.

**Audit logging**

They can record changes without requiring every application operation to implement separate audit logic.

**Data consistency**

They can help maintain related data and enforce certain database-level rules.

**Centralized event handling**

Multiple applications using the same database can benefit from shared trigger behavior.

**Reduced repeated application logic**

Applications do not need to independently implement every database event-handling operation.

# 🗁 Disadvantages of Database Triggers

**Hidden execution**

Triggers execute automatically, so developers may not immediately realize that an SQL operation activates additional database logic.

**Debugging complexity**

Unexpected trigger execution can make application behavior difficult to troubleshoot.

**Performance overhead**

Triggers add work to the original database operation.

**Execution order complexity**

Multiple triggers associated with the same event may introduce ordering and dependency concerns.

**Maintenance difficulty**

Changes to trigger logic can affect applications that depend on the underlying tables.

**Recursive behavior**

Certain trigger designs can cause repeated or recursive execution, potentially resulting in unexpected behavior.

**Database dependency**

Trigger syntax, supported events, and execution behavior differ across database systems.

# 🗁 Security Considerations

Triggers execute automatically, so their permissions and side effects should be carefully reviewed.

Important practices include:

* Restrict permissions to create, modify, and remove triggers.
* Validate data before using it in additional operations.
* Avoid unsafe dynamic SQL.
* Review the privileges under which trigger logic executes.
* Protect sensitive audit information.
* Avoid exposing confidential data through error messages.
* Monitor unexpected trigger execution.
* Document triggers that modify additional tables.
* Review external side effects carefully.

Some database systems support trigger execution under different security contexts.

Understanding these rules is particularly important when triggers access sensitive tables or perform privileged operations.

# 🗁 Performance Considerations

Triggers can introduce additional work whenever their associated events occur.

For example, an application may update thousands of employee records in one statement.

If each updated row activates a trigger that performs several expensive queries, the total execution time can increase significantly.

Important considerations include:

* Number of affected rows.
* Number of triggers associated with the operation.
* Complexity of trigger logic.
* Additional queries executed by triggers.
* Indexes on tables accessed by triggers.
* Locking and transaction duration.
* Whether row-level or statement-level execution is more appropriate.

Best practices include:

* Keep trigger logic small and focused.
* Avoid unnecessary database queries inside triggers.
* Avoid expensive calculations for every affected row.
* Use appropriate indexes.
* Test bulk operations with triggers enabled.
* Monitor transaction duration and locking behavior.

# 🗁 When to Use Database Triggers

Triggers are useful when a database event must automatically activate additional database logic.

Common examples include:

**Audit logging**

Record who changed a record, what changed, and when it changed.

**Change tracking**

Maintain a history of selected database modifications.

**Data validation**

Enforce certain rules before data is accepted.

**Related data maintenance**

Update or maintain associated records when a particular database event occurs.

**Database monitoring**

Track selected schema or database-level events where supported.

# 🗁 When to Avoid Database Triggers

Triggers are not always the best solution.

Avoid unnecessary triggers when:

* The behavior is better handled explicitly by application code.
* The operation requires complex business workflows.
* Developers need direct control over execution order.
* The trigger introduces expensive operations.
* The behavior is difficult to test or maintain.
* Automatic side effects would make the system difficult to understand.

Triggers should be used intentionally rather than as a replacement for every application-level operation.

# 🗁 Best Practices

* Use triggers only when automatic event handling provides a clear benefit.
* Give triggers descriptive names.
* Keep trigger logic focused and predictable.
* Avoid unnecessary recursive trigger behavior.
* Document the events that activate each trigger.
* Document all additional tables modified by a trigger.
* Use transactions appropriately.
* Avoid expensive operations inside frequently activated triggers.
* Review trigger execution privileges.
* Test INSERT, UPDATE, and DELETE operations separately.
* Test bulk operations involving many records.
* Maintain trigger definitions through version-controlled database migrations.
* Monitor trigger-related performance overhead.
* Understand database-specific trigger behavior before implementation.

# 🗁 Practice Exercises

**Beginner**

* Explain what a database trigger is.
* Describe the difference between a trigger and a stored procedure.
* Identify the common DML trigger events.
* Explain the difference between BEFORE and AFTER triggers.
* Describe the purpose of OLD and NEW row values.

**Intermediate**

* Design a conceptual trigger for recording employee salary changes.
* Design a trigger that records deleted customer records.
* Explain the difference between row-level and statement-level triggers.
* Describe how triggers can help maintain database consistency.
* Explain how triggers participate in transactions.

**Advanced**

* Design an audit logging system using database triggers.
* Explain how recursive trigger execution can occur.
* Analyze the performance impact of row-level triggers on bulk updates.
* Compare trigger implementations in PostgreSQL, MySQL, and SQL Server.
* Explain when application-level logic is preferable to database triggers.

# 🗁 Knowledge Check

* What is a database trigger?
* How does a trigger differ from a stored procedure?
* What events can activate a DML trigger?
* What is the difference between BEFORE and AFTER triggers?
* What is an INSTEAD OF trigger?
* What is the difference between row-level and statement-level triggers?
* What are OLD and NEW values?
* What is the purpose of an audit trigger?
* How do triggers interact with transactions?
* What are the disadvantages of database triggers?
* How can triggers affect query performance?
* Why should trigger logic remain small and focused?
* Why is trigger syntax database-dependent?

# 🗁 Key Takeaways

* A database trigger is a routine that executes automatically when a configured database event occurs.
* Common DML trigger events include INSERT, UPDATE, and DELETE.
* Triggers can execute before or after an event, depending on database support.
* Row-level triggers execute for individual affected rows, while statement-level triggers execute for an entire statement.
* OLD and NEW values can provide access to previous and new row data.
* Triggers are commonly used for audit logging, change tracking, and automatic data-related operations.
* Triggers can introduce hidden execution, performance overhead, and maintenance complexity.
* Trigger behavior and implementation vary across database systems.
* General trigger concepts belong in SQL documentation, while engine-specific syntax and behavior belong in the relevant database documentation.

# 🗁 Further Learning

* [ISO/IEC 9075 — SQL Standard](https://www.iso.org/standard/76583.html)
* [PostgreSQL Documentation — Triggers](https://www.postgresql.org/docs/current/triggers.html)
* [MySQL Documentation — Using Triggers](https://dev.mysql.com/doc/refman/8.4/en/triggers.html)
* [Microsoft Learn — DML Triggers](https://learn.microsoft.com/en-us/sql/relational-databases/triggers/dml-triggers)
* [Oracle Database — PL/SQL Triggers](https://docs.oracle.com/en/database/oracle/oracle-database/)
