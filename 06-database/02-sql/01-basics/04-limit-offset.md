# SQL LIMIT and OFFSET

The `LIMIT` and `OFFSET` clauses control how many rows a query returns and where the returned result set begins.

They are commonly used for:

* Implementing pagination in web applications.
* Displaying a limited number of records.
* Retrieving the newest records.
* Building product listings.
* Loading data in smaller batches.
* Creating dashboards and reports.

For example, an e-commerce application may contain thousands of products, but displaying every product on a single page would be inefficient.

Instead, the application can retrieve a small number of products at a time.

PostgreSQL supports both `LIMIT` and `OFFSET` as part of the `SELECT` statement.

# 🗁 What Is LIMIT?

`LIMIT` restricts the maximum number of rows returned by a query.

Syntax:

```sql
SELECT columns
FROM table_name
LIMIT number_of_rows;
```

Example:

```sql
SELECT *
FROM users
LIMIT 3;
```

This query returns at most three rows.

If the table contains five records, only three are returned.

**Selecting a specific number of products:**

```sql
SELECT *
FROM products
LIMIT 5;
```

This retrieves at most five products.

**Important:** Without `ORDER BY`, PostgreSQL does not guarantee which rows will be returned.

If you need predictable results, combine `LIMIT` with `ORDER BY`.

```sql
SELECT *
FROM products
ORDER BY price DESC
LIMIT 5;
```

This retrieves the five most expensive products.

# 🗁 What Is OFFSET?

`OFFSET` specifies how many rows to skip before returning results.

Syntax:

```sql
SELECT columns
FROM table_name
OFFSET number_of_rows;
```

Example:

```sql
SELECT *
FROM users
OFFSET 2;
```

This skips the first two rows and returns the remaining rows.

`OFFSET` is commonly combined with `LIMIT`.

```sql
SELECT *
FROM users
LIMIT 2 OFFSET 2;
```

This skips two rows and retrieves the next two rows.

# 🗁 Combining LIMIT and OFFSET

The combination of `LIMIT` and `OFFSET` is frequently used to implement pagination.

Syntax:

```sql
SELECT columns
FROM table_name
ORDER BY column_name
LIMIT page_size
OFFSET number_of_rows_to_skip;
```

Example:

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT 5 OFFSET 0;
```

This retrieves the first five products.

The next query:

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT 5 OFFSET 5;
```

Skips the first five products and retrieves the next five.

The following query:

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT 5 OFFSET 10;
```

Skips the first ten products and retrieves the next five.

# 🗁 Understanding Pagination

Pagination divides a large result set into smaller groups called pages.

Consider a table containing 25 products.

Assume the application displays five products per page.

<box border radius="lg" padding={3} gap={3}>
  **Pagination example**

  <grid columns={5} gap={1}>
    {#each [1,2,3,4,5] as n}
      <grid-item>
        <box background="rgba(59,130,246,0.13)" radius="md" padding={2} align="center">
          <title size="lg" color="default" tabularNums>{n}</title>
          <caption>Page 1</caption>
        </box>
      </grid-item>
    {/each}
  </grid>
  <grid columns={5} gap={1}>
    {#each [6,7,8,9,10] as n}
      <grid-item>
        <box background="rgba(16,185,129,0.13)" radius="md" padding={2} align="center">
          <title size="lg" color="default" tabularNums>{n}</title>
          <caption>Page 2</caption>
        </box>
      </grid-item>
    {/each}
  </grid>
  <grid columns={5} gap={1}>
    {#each [11,12,13,14,15] as n}
      <grid-item>
        <box background="rgba(168,85,247,0.13)" radius="md" padding={2} align="center">
          <title size="lg" color="default" tabularNums>{n}</title>
          <caption>Page 3</caption>
        </box>
      </grid-item>
    {/each}
  </grid>
  <caption color="secondary">Each group represents five consecutive products. The remaining pages follow the same pattern.</caption>
</box>

The pagination formula is:

```text
OFFSET = (page_number - 1) * page_size
```

Where:

* `page_number` is the requested page.
* `page_size` is the number of rows per page.
* `OFFSET` is the number of rows to skip.

For five products per page:

| Page | LIMIT | OFFSET |
| ---: | ---: | ---: |
| 1 | 5 | 0 |
| 2 | 5 | 5 |
| 3 | 5 | 10 |
| 4 | 5 | 15 |
| 5 | 5 | 20 |

SQL examples:

**Page 1**

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 5 OFFSET 0;
```

**Page 2**

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 5 OFFSET 5;
```

**Page 3**

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 5 OFFSET 10;
```

This is called offset-based pagination.

# 🗁 Calculating OFFSET in Applications

Web applications commonly calculate the offset dynamically based on the requested page.

For example, in JavaScript:

```javascript
const page = 3;
const pageSize = 10;

const offset = (page - 1) * pageSize;

console.log(offset); // 20
```

The generated SQL can use parameters:

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT $1 OFFSET $2;
```

Example parameter values:

```text
$1 = 10
$2 = 20
```

This retrieves ten products starting after the first twenty.

Using parameterized queries helps prevent SQL injection and separates query structure from user-provided values.

# 🗁 LIMIT with WHERE

You can combine `WHERE`, `ORDER BY`, and `LIMIT` to retrieve specific records efficiently.

Example:

```sql
SELECT *
FROM products
WHERE price > 100
ORDER BY price DESC
LIMIT 5;
```

This query:

* Retrieves products from the `products` table.
* Filters products with prices above 100.
* Sorts the matching products from highest to lowest price.
* Returns at most five rows.

Another example:

```sql
SELECT *
FROM users
WHERE active = TRUE
ORDER BY name ASC
LIMIT 10;
```

This retrieves the first ten active users in alphabetical order.

# 🗁 LIMIT with Multiple Sorting Columns

When multiple records have the same sorting value, PostgreSQL does not guarantee their relative order unless additional sorting criteria are supplied.

Consider:

```sql
SELECT *
FROM orders
ORDER BY order_date DESC
LIMIT 10;
```

If several orders have the same date, their relative ordering is unspecified.

A better query uses a unique identifier as a tie-breaker:

```sql
SELECT *
FROM orders
ORDER BY order_date DESC, id DESC
LIMIT 10;
```

This provides a deterministic ordering for a fixed dataset.

For pagination, deterministic ordering is particularly important because it reduces unexpected duplicate or missing records between pages.

# 🗁 LIMIT ALL

PostgreSQL supports `LIMIT ALL`, which means there is no row limit.

Example:

```sql
SELECT *
FROM users
LIMIT ALL;
```

This behaves like a query without a `LIMIT` clause.

`LIMIT ALL` is useful when constructing SQL dynamically and an unlimited result is intentionally required.

# 🗁 LIMIT 0

A limit of zero returns no rows.

Example:

```sql
SELECT *
FROM users
LIMIT 0;
```

This can be useful when you need the result structure without retrieving records.

For example, an application may use it to inspect the output columns of a query.

# 🗁 OFFSET Without LIMIT

PostgreSQL allows `OFFSET` without `LIMIT`.

Example:

```sql
SELECT *
FROM products
ORDER BY id
OFFSET 10;
```

This skips ten rows and returns everything after them.

This is useful in some data-processing scenarios, but retrieving all remaining rows may still consume significant resources.

# 🗁 FETCH FIRST and FETCH NEXT

SQL also provides the standard `FETCH` syntax for limiting returned rows.

Example:

```sql
SELECT *
FROM products
ORDER BY price DESC
FETCH FIRST 5 ROWS ONLY;
```

This is equivalent to:

```sql
SELECT *
FROM products
ORDER BY price DESC
LIMIT 5;
```

You can also use:

```sql
SELECT *
FROM products
ORDER BY id
OFFSET 5 ROWS
FETCH NEXT 5 ROWS ONLY;
```

This skips five rows and returns the next five.

Common forms include:

```sql
FETCH FIRST 10 ROWS ONLY;
```

```sql
FETCH NEXT 10 ROWS ONLY;
```

PostgreSQL supports both `LIMIT/OFFSET` and the standard `FETCH` syntax.

For PostgreSQL-focused applications, `LIMIT/OFFSET` is widely used.

# 🗁 Total Number of Pages

A pagination interface often needs to know the total number of available pages.

The total page count can be calculated using:

```text
Total Pages = CEIL(Total Records / Page Size)
```

For example:

```text
Total Records = 47
Page Size     = 10

Total Pages   = CEIL(47 / 10)
              = 5
```

PostgreSQL can calculate the number of matching records:

```sql
SELECT COUNT(*)
FROM products;
```

To count only products matching a filter:

```sql
SELECT COUNT(*)
FROM products
WHERE price > 100;
```

The application can use this count to calculate pagination metadata.

For example:

```javascript
const totalRecords = 47;
const pageSize = 10;

const totalPages = Math.ceil(totalRecords / pageSize);

console.log(totalPages); // 5
```

The `COUNT` aggregate function will be covered in the SQL Functions section.

# 🗁 Pagination Response Structure

A REST API commonly returns pagination information alongside the requested records.

Example JSON response:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Laptop",
      "price": 1000
    },
    {
      "id": 2,
      "name": "Keyboard",
      "price": 50
    }
  ],
  "pagination": {
    "currentPage": 1,
    "pageSize": 10,
    "totalRecords": 47,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

The database query retrieves the requested page, while the backend calculates the pagination metadata.

A typical backend implementation:

```javascript
const page = Math.max(1, Number(req.query.page) || 1);
const pageSize = 10;

const offset = (page - 1) * pageSize;

const result = await db.query(
  `
  SELECT id, name, price
  FROM products
  ORDER BY id ASC
  LIMIT $1 OFFSET $2
  `,
  [pageSize, offset]
);
```

In a production API, validate and cap the requested page size to prevent clients from requesting excessively large result sets.

# 🗁 Performance Considerations

Offset-based pagination is straightforward, but its performance can decrease when accessing deeper pages.

Consider:

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 20 OFFSET 100000;
```

PostgreSQL may need to locate and process many preceding rows before returning the requested page.

Even though the application receives only 20 rows, the database may perform considerably more work.

**Why large OFFSET values can be expensive:**

* Many preceding rows may need to be scanned or skipped.
* The database still performs work for rows that are not returned.
* Sorting may become expensive without suitable indexes.
* Concurrent data changes can affect page consistency.

**Practical improvements:**

* Use an appropriate index for the sorting columns.
* Retrieve only the required columns.
* Avoid unnecessarily large page sizes.
* Use deterministic sorting.
* Consider cursor-based pagination for large datasets.
* Use `EXPLAIN ANALYZE` to investigate query performance.

# 🗁 Offset-Based vs Cursor-Based Pagination

There are two common pagination strategies.

**Offset-based pagination**

Uses `LIMIT` and `OFFSET` to skip rows.

Example:

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT 10 OFFSET 20;
```

Advantages:

* Simple to implement.
* Easy to navigate directly to a page.
* Works naturally with page numbers.
* Supported by most SQL databases.

Disadvantages:

* Large offsets can become expensive.
* Concurrent inserts and deletes can shift page boundaries.
* Records can appear on multiple pages or be skipped when the dataset changes between requests.

**Cursor-based pagination**

Uses a value from the last returned record to determine where the next page begins.

Example:

```sql
SELECT *
FROM products
WHERE id > 20
ORDER BY id ASC
LIMIT 10;
```

If the previous page ended with product ID 20, this query retrieves the next ten products.

For descending order:

```sql
SELECT *
FROM products
WHERE id < 20
ORDER BY id DESC
LIMIT 10;
```

Advantages:

* Efficient for large datasets when supported by appropriate indexes.
* Avoids scanning a large number of skipped rows.
* More stable when new records are inserted before the current cursor.

Disadvantages:

* Direct page-number navigation is more difficult.
* Cursor values must be maintained between requests.
* Complex sorting requires more sophisticated cursor conditions.

For sorting by a timestamp and a unique ID:

```sql
SELECT *
FROM orders
WHERE (created_at, id) < (
    TIMESTAMP '2026-01-15 10:30:00',
    100
)
ORDER BY created_at DESC, id DESC
LIMIT 10;
```

This example assumes the previous page ended at the specified timestamp and ID. The comparison condition follows the descending order of both columns.

Cursor-based pagination is often preferable for large feeds, activity logs, and continuously growing datasets.

# 🗁 Common Mistakes

**Using LIMIT without ORDER BY**

```sql
SELECT *
FROM products
LIMIT 10;
```

This does not guarantee which ten rows are returned.

Use explicit sorting when the selected records matter.

**Using an incorrect OFFSET calculation**

Incorrect:

```javascript
const offset = page * pageSize;
```

For page-based pagination beginning at page 1, this skips too many rows.

Correct:

```javascript
const offset = (page - 1) * pageSize;
```

**Confusing LIMIT and OFFSET**

* `LIMIT` controls how many rows are returned.
* `OFFSET` controls how many rows are skipped.

**Using a negative LIMIT or OFFSET**

PostgreSQL does not accept negative values for these clauses.

Validate pagination parameters before constructing the query.

**Ignoring duplicate sorting values**

Sorting only by a non-unique column can produce inconsistent page boundaries.

Add a unique secondary sorting column.

**Using large OFFSET values unnecessarily**

For large datasets, consider cursor-based pagination instead.

**Allowing unlimited page sizes**

An API should validate and cap client-provided page sizes.

# 🗁 Practical Exercises

Use the sample `users`, `products`, and `orders` tables.

**Exercise: Basic LIMIT**

* Retrieve the first three users.
* Retrieve the first five products.
* Retrieve the ten newest orders.
* Retrieve the three most expensive products.

**Exercise: OFFSET**

* Skip the first two users.
* Retrieve products after the first five rows.
* Skip the first ten orders.
* Retrieve the next five products after skipping ten.

**Exercise: Pagination**

Assume a product listing displays ten products per page.

* Write the SQL query for page 1.
* Write the SQL query for page 2.
* Write the SQL query for page 3.
* Calculate the offset for page 8.
* Calculate the total number of pages when there are 125 products.

**Exercise: Combined Queries**

* Retrieve the five cheapest products.
* Retrieve the ten newest orders from a specific user.
* Retrieve five active users sorted alphabetically.
* Retrieve the next ten products priced above 100.

**Exercise: Application Integration**

Write a JavaScript function that accepts `page` and `pageSize`, calculates the offset, and retrieves a page of products using parameterized SQL.

**Exercise: Cursor Pagination**

* Retrieve the first ten products ordered by ID.
* Assume the final ID is 10.
* Retrieve the next ten products using a cursor condition.
* Explain why this approach avoids skipping all preceding rows.

# 🗁 Knowledge Check

* What is the purpose of `LIMIT`?
* What is the purpose of `OFFSET`?
* What happens when `LIMIT 0` is used?
* Can PostgreSQL use `OFFSET` without `LIMIT`?
* What is the formula for calculating pagination offsets?
* Why should pagination queries include `ORDER BY`?
* Why should sorting use a unique tie-breaker?
* What is the difference between `LIMIT/OFFSET` and `FETCH FIRST`?
* How can an application calculate the total number of pages?
* Why can large OFFSET values become expensive?
* What is cursor-based pagination?
* When is cursor-based pagination preferable to offset-based pagination?
* How do parameterized queries improve application security?

# 🗁 Key Takeaways

* `LIMIT` controls the maximum number of returned rows.
* `OFFSET` skips a specified number of rows.
* Combining both enables offset-based pagination.
* The pagination offset is calculated using `(page - 1) * pageSize`.
* `ORDER BY` is essential for predictable pagination.
* Unique tie-breakers improve sorting consistency.
* PostgreSQL supports the SQL-standard `FETCH FIRST` and `FETCH NEXT` syntax.
* Large OFFSET values can negatively affect performance.
* Cursor-based pagination is often more efficient for large datasets.
* Application pagination should validate and limit requested page sizes.

# 🗁 Further Reading

* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — LIMIT and OFFSET](https://www.postgresql.org/docs/current/queries-limit.html)
* [PostgreSQL Documentation — Sorting Rows](https://www.postgresql.org/docs/current/queries-order.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
