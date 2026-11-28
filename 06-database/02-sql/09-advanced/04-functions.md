# Database Functions

A **database function** is a reusable routine that performs a specific operation and returns a value or result.

Functions can be used to:

* Perform calculations.
* Transform data.
* Validate values.
* Process strings and dates.
* Apply reusable business rules.
* Return results from database queries.

Database functions are commonly divided into two broad categories:

* **Built-in functions:** Functions provided by the database management system.
* **User-defined functions (UDFs):** Functions created by developers to implement custom operations.

Functions are available in many relational database systems, but their syntax, supported features, return types, and execution behavior vary between database engines.

# 🗁 Built-in Functions

Built-in functions are predefined functions provided by a database system.

They allow developers to perform common operations without implementing the underlying logic themselves.

Common categories include:

**String functions**

Used to manipulate text values.

Examples of operations:

* Convert text to uppercase or lowercase.
* Calculate string length.
* Extract part of a string.
* Replace text.
* Remove unnecessary spaces.

**Numeric functions**

Used to perform mathematical calculations.

Examples of operations:

* Round numbers.
* Calculate absolute values.
* Find minimum or maximum values.
* Perform mathematical transformations.

**Date and time functions**

Used to work with dates, times, and timestamps.

Examples of operations:

* Retrieve the current date.
* Retrieve the current timestamp.
* Extract date components.
* Calculate date differences.
* Perform date arithmetic.

**Aggregate functions**

Used to calculate results from multiple rows.

Examples include:

* `COUNT()`
* `SUM()`
* `AVG()`
* `MIN()`
* `MAX()`

**Null-handling functions**

Used to handle missing or unknown values.

Examples of operations:

* Replace `NULL` with a fallback value.
* Return an alternative value when an expression is `NULL`.
* Evaluate whether an expression is `NULL`.

The exact function names and behavior may differ across database systems.

# 🗁 User-Defined Functions

A **user-defined function (UDF)** is a function created by a developer to perform a custom operation.

Instead of repeatedly writing the same calculation or transformation in multiple queries, developers can define the logic once and reuse it.

For example, an application may frequently calculate a discounted product price.

The calculation could be represented as:

```text
discounted_price = original_price - discount_amount
```

A user-defined function can encapsulate this calculation and allow queries or other database routines to reuse it.

# 🗁 General Structure of a Function

A function definition generally includes:

* A function name.
* Input parameters, if required.
* Parameter data types.
* A return data type.
* The function's implementation logic.

The following is conceptual pseudocode, not portable SQL syntax:

```text
CREATE FUNCTION function_name(
    parameter_name DATA_TYPE
)
RETURNS RETURN_DATA_TYPE

BEGIN
    -- Function implementation

    RETURN result;
END;
```

The actual syntax depends on the database system and its supported procedural language.

Some systems support SQL-based functions, while others provide additional procedural languages for implementing functions.

# 🗁 Creating a User-Defined Function

Consider an e-commerce application that needs to calculate a discounted product price.

The calculation is:

```text
discounted_price =
    original_price - (original_price * discount_percentage / 100)
```

A conceptual function definition could look like this:

```text
FUNCTION calculate_discounted_price(
    original_price,
    discount_percentage
)
RETURNS discounted_price

BEGIN
    discounted_price =
        original_price -
        (original_price * discount_percentage / 100);

    RETURN discounted_price;
END;
```

This example illustrates the function's logic rather than executable SQL.

A database-specific implementation must declare parameter types, return types, and the appropriate function body syntax.

# 🗁 Calling a Function

A function is invoked by referencing its name and supplying the required arguments.

Many database systems allow functions to be called directly inside SQL expressions.

For example:

```sql
SELECT function_name(argument);
```

A conceptual example:

```sql
SELECT calculate_discounted_price(1000, 10);
```

Expected result:

```text
900
```

The function receives the original price and discount percentage, performs the calculation, and returns the resulting price.

The exact invocation syntax depends on the database system.

# 🗁 Function Parameters

Parameters allow functions to receive values from the calling query or application.

For example, a function calculating a discounted price may accept:

* Original price.
* Discount percentage.

Parameters make functions reusable because the same function can process different values.

A function may have:

**No parameters**

Performs an operation without receiving explicit arguments.

**Single parameter**

Receives one value for processing.

**Multiple parameters**

Receives several values to perform a more complex operation.

**Default parameters**

Some database systems allow parameters to have default values, so callers do not need to provide every argument.

Parameter support and declaration rules vary across database systems.

# 🗁 Return Values

A function produces a result according to its declared return behavior.

Common return categories include:

**Scalar return**

Returns a single value, such as:

* Integer.
* Decimal.
* Text.
* Boolean.
* Date or timestamp.

Example:

```text
calculate_tax(1000) → 150
```

**Composite or structured return**

Some database systems allow functions to return structured values containing multiple fields.

Example:

```text
get_customer(101) →
{
    id: 101,
    name: "Alex",
    email: "alex@example.com"
}
```

**Table return**

Some database systems support functions that return a set of rows or a table-like result.

Example:

```text
get_active_customers() →
[
    { id: 101, name: "Alex" },
    { id: 102, name: "Sam" }
]
```

The available return types and their usage depend on the database engine.

# 🗁 Types of User-Defined Functions

Database systems may support several categories of user-defined functions.

**Scalar functions**

* Return a single value.
* Commonly perform calculations or transformations.
* Can often be used in expressions and query projections.

Example use cases:

* Calculate a tax amount.
* Format a product code.
* Calculate a discounted price.

**Table-valued functions**

* Return multiple rows.
* Can provide table-like results.
* May be used as a data source in queries, depending on the database system.

Example use cases:

* Retrieve customers belonging to a category.
* Return products within a price range.
* Generate a dataset from supplied parameters.

**Aggregate user-defined functions**

* Perform calculations across multiple input rows.
* Produce a combined result.
* Require specific database support and implementation mechanisms.

Example use cases:

* Calculate specialized statistics.
* Combine values using custom aggregation logic.
* Perform domain-specific calculations.

Not every database system supports all these function categories in the same way.

# 🗁 Functions vs Stored Procedures

Functions and stored procedures are both reusable database routines.

However, they have different purposes and execution characteristics.

| Feature | Function | Stored Procedure |
| --- | --- | --- |
| Main purpose | Calculate or return a result | Perform a database operation |
| Return behavior | Designed to return a result | May return results or output parameters |
| Invocation | Often used inside SQL expressions or queries | Usually executed through a procedure invocation statement |
| Parameters | Accept input parameters | May support input, output, and input/output parameters |
| Query integration | Often usable within SQL expressions | Generally invoked as a separate operation |
| Data modification | Depends on database restrictions | Commonly used for data modifications |
| Transaction control | Often restricted | May be supported |
| Typical use | Calculations and reusable transformations | Multi-step database operations |

These are general distinctions rather than universal rules.

Some database systems allow functions to modify data, while others impose strict restrictions.

# 🗁 Functions vs Views

Functions and views can both help organize reusable database logic.

However, they serve different purposes.

| Feature | Function | View |
| --- | --- | --- |
| Main purpose | Perform an operation and return a result | Represent a reusable query |
| Parameters | May accept parameters | Ordinary views generally do not accept parameters |
| Logic | Can contain calculations and procedural logic | Generally contains a query definition |
| Return behavior | Scalar, structured, or table-like results | Presents query results as a virtual table |
| Invocation | Called using function syntax | Queried like a table |

A function is useful when reusable processing or parameterized behavior is required.

A view is useful when a reusable query should be exposed as a virtual table.

# 🗁 Deterministic and Non-Deterministic Functions

Functions can also be classified according to whether their results depend only on their input values.

**Deterministic functions**

A deterministic function returns the same result when given the same inputs, assuming the relevant execution environment and underlying data remain unchanged.

Example:

```text
square(5) → 25
square(5) → 25
```

The same input produces the same output.

**Non-deterministic functions**

A non-deterministic function may return different results even when called without changing its explicit arguments.

Examples include functions that depend on:

* Current date and time.
* Random values.
* Session-specific information.
* External or changing data.

Example:

```text
current_timestamp() → Current date and time
```

The result changes as time passes.

Deterministic classification can affect optimization, indexing, caching, and other database behaviors.

The rules for declaring or recognizing deterministic functions vary between database systems.

# 🗁 Function Side Effects

A side effect occurs when executing a function changes something outside the function's returned result.

Examples include:

* Modifying database records.
* Writing to external resources.
* Changing session state.
* Producing external effects.

Database systems impose different restrictions on function side effects.

Many systems encourage functions to behave predictably and avoid unnecessary modifications, particularly when functions are used inside queries.

A function that modifies data may also introduce unexpected behavior when called from a query that processes many rows.

Before implementing a function, understand the database system's rules regarding data modification and side effects.

# 🗁 Function Execution and Performance

Functions can improve code organization and reuse, but they do not automatically improve query performance.

Consider a query that invokes a user-defined function for every row in a large table.

If the function performs expensive calculations or additional database queries, the overall query may become slow.

Important performance considerations include:

* Number of function invocations.
* Complexity of the function's implementation.
* Whether the function executes additional queries.
* Whether the database can optimize or inline the function.
* Whether the function is called once or repeatedly for each row.
* Whether the function introduces unnecessary data access.

For example, invoking a simple calculation for a small dataset may be inexpensive.

Invoking a function that performs multiple database queries for millions of rows may create a significant performance bottleneck.

Always evaluate function performance using realistic workloads.

# 🗁 Advantages of Database Functions

**Reusability**

A function can be defined once and reused across multiple queries and database operations.

**Code organization**

Complex calculations and transformations can be separated from individual queries.

**Consistency**

Centralizing a calculation helps ensure that different applications use the same implementation.

**Maintainability**

Changes to shared function logic can benefit multiple consumers.

**Query integration**

Functions can often be used directly within SQL expressions, projections, filters, and other query operations.

**Reduced duplication**

Common operations do not need to be repeatedly implemented in every query.

# 🗁 Disadvantages of Database Functions

**Database dependency**

Function syntax, languages, return types, and capabilities vary between database systems.

**Performance overhead**

Expensive functions can slow down queries, particularly when invoked for many rows.

**Debugging complexity**

Procedural function logic may be harder to debug than simple SQL statements.

**Testing requirements**

Functions require tests for expected results, boundary conditions, invalid inputs, and exceptional cases.

**Side effects**

Functions that modify data or interact with external resources can make query behavior more difficult to understand.

**Application and database coupling**

Placing too much business logic inside database functions can make an application more dependent on a particular database engine.

# 🗁 Security Considerations

Database functions can participate in an application's security model.

Important practices include:

* Validate function inputs.
* Use safe parameter handling.
* Avoid unsafe dynamic SQL construction.
* Apply least-privilege permissions.
* Review execution privileges carefully.
* Avoid exposing sensitive data through returned values.
* Handle errors without revealing confidential database information.
* Document functions that modify data or access sensitive records.

Some database systems support functions that execute with caller privileges, while others also provide mechanisms for elevated execution privileges.

Understand these mechanisms before granting access to functions that interact with sensitive data.

# 🗁 Best Practices

* Give functions descriptive names that explain their purpose.
* Keep each function focused on a clearly defined operation.
* Use appropriate parameter and return data types.
* Validate inputs where necessary.
* Prefer predictable and deterministic behavior when appropriate.
* Avoid unnecessary side effects.
* Avoid expensive queries inside frequently invoked functions.
* Document parameters, return values, and expected behavior.
* Test valid, invalid, boundary, and exceptional inputs.
* Maintain function definitions through version-controlled database migrations.
* Avoid placing every application business rule inside the database.
* Review database-specific restrictions before implementing advanced function behavior.

# 🗁 Common Use Cases

**E-commerce applications**

* Calculate product discounts.
* Calculate tax amounts.
* Determine shipping costs.
* Calculate order totals.

**Financial applications**

* Calculate interest.
* Calculate account fees.
* Apply financial formulas.
* Perform reusable monetary calculations.

**User management systems**

* Normalize user-provided values.
* Generate formatted identifiers.
* Calculate account-related values.

**Reporting systems**

* Calculate derived metrics.
* Transform report values.
* Generate reusable analytical results.

**Enterprise applications**

* Apply reusable data transformations.
* Implement domain-specific calculations.
* Return structured database results.

# 🗁 Practice Exercises

**Beginner**

* Explain what a database function is.
* Describe the difference between built-in and user-defined functions.
* Explain the purpose of function parameters.
* Describe why functions return values.
* Identify five common categories of built-in functions.

**Intermediate**

* Design a conceptual function for calculating a discounted product price.
* Design a function that calculates tax from a supplied amount and rate.
* Explain the difference between scalar and table-valued functions.
* Compare functions and stored procedures.
* Explain deterministic and non-deterministic functions.

**Advanced**

* Design a reusable function for calculating an order's final amount.
* Explain the performance implications of invoking functions for millions of rows.
* Describe how function side effects can affect query behavior.
* Explain how database function permissions can affect application security.
* Compare function implementations across different database systems.

# 🗁 Knowledge Check

* What is a database function?
* What is the difference between built-in and user-defined functions?
* What are the main components of a function definition?
* What is the purpose of parameters and return types?
* What is the difference between scalar and table-valued functions?
* How do aggregate functions differ from scalar functions?
* What is the difference between a function and a stored procedure?
* What is the difference between a function and a view?
* What makes a function deterministic?
* What is a side effect?
* How can functions affect query performance?
* Why should database functions be tested and version-controlled?
* Why is function syntax not universally portable across database systems?

# 🗁 Key Takeaways

* A database function is a reusable routine designed to return a result.
* Built-in functions are provided by the database system, while user-defined functions are created by developers.
* Functions can perform calculations, transformations, and reusable data-processing operations.
* Functions may return scalar values, structured results, or table-like results depending on database support.
* Functions and stored procedures serve different purposes and have different execution characteristics.
* Deterministic behavior and side effects can influence function usage and optimization.
* Poorly designed functions can introduce performance problems.
* Function syntax, capabilities, and restrictions vary across database systems.
* General function concepts belong in SQL documentation, while engine-specific implementations belong in the relevant database documentation.

# 🗁 Further Learning

* [ISO/IEC 9075 — SQL Standard](https://www.iso.org/standard/76583.html)
* [PostgreSQL Documentation — SQL Functions](https://www.postgresql.org/docs/current/xfunc-sql.html)
* [PostgreSQL Documentation — User-Defined Functions](https://www.postgresql.org/docs/current/xfunc.html)
* [MySQL Documentation — Stored Functions](https://dev.mysql.com/doc/refman/8.4/en/stored-programs-functions.html)
* [Microsoft Learn — User-Defined Functions](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/user-defined-functions)
