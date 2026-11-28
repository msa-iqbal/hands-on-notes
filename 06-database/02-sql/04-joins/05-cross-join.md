# SQL CROSS JOIN

A **CROSS JOIN** combines every row from one table with every row from another table.

Unlike INNER JOIN, LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN, CROSS JOIN does not require a matching condition.

It produces the **Cartesian product** of the two tables.

For example:

* Table A contains 3 rows.
* Table B contains 4 rows.
* CROSS JOIN produces 12 rows.

The result contains every possible combination of rows from both tables.

CROSS JOIN is useful for:

* Generating product variations.
* Creating combinations of dates and resources.
* Building test datasets.
* Generating schedules.
* Creating reporting dimensions.
* Comparing every item against every other item.
* Producing combinations for analytical queries.

# 🗁 Understanding CROSS JOIN

Consider two tables.

**colors**

| id | color |
| ---: | --- |
| 1 | Red |
| 2 | Blue |
| 3 | Green |

**sizes**

| id | size |
| ---: | --- |
| 1 | Small |
| 2 | Medium |
| 3 | Large |

Suppose you want every possible combination of color and size.

```sql
SELECT
    c.color,
    s.size
FROM colors c
CROSS JOIN sizes s;
```

Result:

| color | size |
| --- | --- |
| Red | Small |
| Red | Medium |
| Red | Large |
| Blue | Small |
| Blue | Medium |
| Blue | Large |
| Green | Small |
| Green | Medium |
| Green | Large |

There are 3 colors and 3 sizes.

Therefore:

```text
3 × 3 = 9 rows
```

Every color is combined with every size.

# 🗁 CROSS JOIN Syntax

The basic syntax is:

```sql
SELECT
    table1.column1,
    table2.column2
FROM table1
CROSS JOIN table2;
```

Example:

```sql
SELECT
    employees.name,
    departments.name
FROM employees
CROSS JOIN departments;
```

This generates every possible employee-department combination.

There is no ON clause because CROSS JOIN does not perform matching based on a relationship.

# 🗁 Understanding the Cartesian Product

A Cartesian product is the combination of every row from one dataset with every row from another dataset.

Suppose:

**table_a**

| id | name |
|---:|---|
| 1 | Alice |
| 2 | Bob |

**table_b**

| id | city |
|---:|---|
| 10 | Dhaka |
| 20 | Gazipur |
| 30 | Chattogram |

Query:

```sql
SELECT
    a.name,
    b.city
FROM table_a a
CROSS JOIN table_b b;
```

Result:

| name | city |
| --- | --- |
| Alice | Dhaka |
| Alice | Gazipur |
| Alice | Chattogram |
| Bob | Dhaka |
| Bob | Gazipur |
| Bob | Chattogram |

The number of rows is calculated as:

\[
R = A \times B
\]

Where:

* \(R\) = total result rows.
* \(A\) = number of rows in the first table.
* \(B\) = number of rows in the second table.

For example:

| Table A | Table B | Result |
| ---: | ---: | ---: |
| 2 | 3 | 6 |
| 5 | 4 | 20 |
| 10 | 10 | 100 |
| 100 | 50 | 5,000 |
| 1,000 | 1,000 | 1,000,000 |

With multiple CROSS JOIN operations, the row count multiplies across all participating tables.

# 🗁 CROSS JOIN with Multiple Tables

You can combine more than two tables using CROSS JOIN.

Consider:

**colors**

| color |
| --- |
| Red |
| Blue |

**sizes**

| size |
| --- |
| Small |
| Large |

**materials**

| material |
| --- |
| Cotton |
| Polyester |

Query:

```sql
SELECT
    c.color,
    s.size,
    m.material
FROM colors c
CROSS JOIN sizes s
CROSS JOIN materials m;
```

Result:

| color | size | material |
| --- | --- | --- |
| Red | Small | Cotton |
| Red | Small | Polyester |
| Red | Large | Cotton |
| Red | Large | Polyester |
| Blue | Small | Cotton |
| Blue | Small | Polyester |
| Blue | Large | Cotton |
| Blue | Large | Polyester |

The total number of combinations is:

\[
2 \times 2 \times 2 = 8
\]

This approach is useful for generating product configurations and testing different combinations.

# 🗁 CROSS JOIN with WHERE

Although CROSS JOIN does not require a matching condition, you can filter its results using WHERE.

Example:

```sql
SELECT
    c.color,
    s.size
FROM colors c
CROSS JOIN sizes s
WHERE c.color = 'Red';
```

This generates all combinations and returns only those involving Red.

Another example:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM employees e
CROSS JOIN departments d
WHERE d.id = 10;
```

This returns every employee combined with department 10.

The WHERE clause filters the Cartesian product.

**Important:** If you intend to match related records, use the appropriate JOIN with an ON condition rather than relying on an accidental or unnecessarily large Cartesian product.

# 🗁 CROSS JOIN with Conditions

CROSS JOIN can be combined with filtering conditions to generate selected combinations.

Example:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM employees e
CROSS JOIN departments d
WHERE e.department_id = d.id;
```

This returns matching employee-department combinations.

Although the result is equivalent to an INNER JOIN using the same equality condition, INNER JOIN communicates the relationship more clearly.

Preferred approach:

```sql
SELECT
    e.name,
    d.name AS department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.id;
```

Use CROSS JOIN when all combinations are intentional.

# 🗁 CROSS JOIN and INNER JOIN Comparison

| Feature | CROSS JOIN | INNER JOIN |
| --- | --- | --- |
| Matching condition | Not required | Normally uses ON or USING |
| Result | Every combination | Matching combinations |
| Cartesian product | Yes | Only when the condition permits every pair |
| Row count | Product of input row counts | Depends on matching records |
| Typical use | Generate combinations | Retrieve related records |

CROSS JOIN is not a replacement for ordinary relational joins.

# 🗁 CROSS JOIN vs Comma-Separated FROM

PostgreSQL also supports an older syntax for generating Cartesian products.

```sql
SELECT
    c.color,
    s.size
FROM colors c, sizes s;
```

This produces the same combinations as:

```sql
SELECT
    c.color,
    s.size
FROM colors c
CROSS JOIN sizes s;
```

The explicit CROSS JOIN syntax is generally preferred because it makes the intended operation easier to understand.

Be careful with comma-separated table references and additional joins because their parsing and grouping rules can differ from explicit JOIN syntax.

# 🗁 CROSS JOIN with VALUES

PostgreSQL supports VALUES expressions as a convenient way to create small temporary datasets.

Example:

```sql
SELECT
    c.color,
    s.size
FROM
    (VALUES ('Red'), ('Blue')) AS c(color)
CROSS JOIN
    (VALUES ('Small'), ('Medium'), ('Large')) AS s(size);
```

Result:

| color | size |
| --- | --- |
| Red | Small |
| Red | Medium |
| Red | Large |
| Blue | Small |
| Blue | Medium |
| Blue | Large |

This is useful when you need combinations without creating permanent database tables.

# 🗁 CROSS JOIN with Generate Series

PostgreSQL provides `generate_series()` for generating sequences of values.

You can combine it with CROSS JOIN to create combinations of dates, numbers, and other generated values.

Example:

```sql
SELECT
    d.day_number,
    h.hour_number
FROM generate_series(1, 7) AS d(day_number)
CROSS JOIN generate_series(0, 23) AS h(hour_number);
```

This generates every hour for every day in a seven-day period.

Result conceptually:

| day_number | hour_number |
| ---: | ---: |
| 1 | 0 |
| 1 | 1 |
| 1 | 2 |
| ... | ... |
| 2 | 0 |
| 2 | 1 |
| ... | ... |
| 7 | 23 |

Total combinations:

\[
7 \times 24 = 168
\]

This is particularly useful for:

* Hourly reports.
* Scheduling systems.
* Time-series analysis.
* Generating calendar dimensions.
* Filling missing time intervals in reports.

# 🗁 CROSS JOIN for Product Variations

An online store may offer products with different colors and sizes.

Example tables:

```sql
CREATE TABLE product_colors (
    id BIGINT PRIMARY KEY,
    color VARCHAR(50) NOT NULL
);

CREATE TABLE product_sizes (
    id BIGINT PRIMARY KEY,
    size VARCHAR(20) NOT NULL
);
```

Insert sample values:

```sql
INSERT INTO product_colors (id, color)
VALUES
    (1, 'Black'),
    (2, 'White'),
    (3, 'Blue');

INSERT INTO product_sizes (id, size)
VALUES
    (1, 'S'),
    (2, 'M'),
    (3, 'L'),
    (4, 'XL');
```

Generate all possible product variations:

```sql
SELECT
    c.color,
    s.size
FROM product_colors c
CROSS JOIN product_sizes s
ORDER BY c.color, s.size;
```

Result:

| color | size |
| --- | --- |
| Black | L |
| Black | M |
| Black | S |
| Black | XL |
| Blue | L |
| Blue | M |
| Blue | S |
| Blue | XL |
| White | L |
| White | M |
| White | S |
| White | XL |

Total variations:

\[
3 \times 4 = 12
\]

This can help generate candidate product variants before applying business rules such as stock availability or pricing.

# 🗁 CROSS JOIN for Employee Scheduling

Suppose a company has employees and work shifts.

**employees**

| id | name |
| ---: | --- |
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |

**shifts**

| id | shift_name |
| ---: | --- |
| 1 | Morning |
| 2 | Evening |
| 3 | Night |

Generate all possible employee-shift assignments:

```sql
SELECT
    e.id AS employee_id,
    e.name,
    s.id AS shift_id,
    s.shift_name
FROM employees e
CROSS JOIN shifts s;
```

This creates nine possible assignments.

You can then filter combinations based on scheduling rules:

```sql
SELECT
    e.name,
    s.shift_name
FROM employees e
CROSS JOIN shifts s
WHERE NOT (
    e.name = 'Alice'
    AND s.shift_name = 'Night'
);
```

This excludes Alice's Night shift combination.

More complex scheduling systems can apply availability, workload, skill, and time-overlap constraints.

# 🗁 CROSS JOIN for Reporting

Suppose you want a report showing every product category for every month, including combinations with no sales.

You can generate the complete category-month grid and then LEFT JOIN the sales data.

Example:

```sql
WITH months AS (
    SELECT generate_series(
        DATE '2026-01-01',
        DATE '2026-12-01',
        INTERVAL '1 month'
    )::date AS month
)
SELECT
    c.name AS category,
    m.month,
    COALESCE(SUM(s.amount), 0) AS total_sales
FROM categories c
CROSS JOIN months m
LEFT JOIN sales s
    ON s.category_id = c.id
   AND DATE_TRUNC('month', s.sale_date) = m.month
GROUP BY
    c.name,
    m.month
ORDER BY
    c.name,
    m.month;
```

How it works:

* `months` generates twelve monthly values.
* CROSS JOIN generates every category-month combination.
* LEFT JOIN attaches matching sales.
* Missing sales remain NULL before aggregation.
* COALESCE displays zero for categories without sales.

This is a useful reporting pattern because it preserves periods with no activity.

# 🗁 CROSS JOIN and Empty Tables

If either input table contains zero rows, the Cartesian product contains zero rows.

Example:

```sql
SELECT *
FROM empty_table
CROSS JOIN employees;
```

Result:

```text
0 rows
```

The row-count formula still applies:

\[
0 \times N = 0
\]

# 🗁 CROSS JOIN and NULL Values

CROSS JOIN does not compare values between tables.

Therefore, NULL values do not prevent combinations from being generated.

Example:

**table_a**

| value |
|---|
| Alice |
| NULL |

**table_b**

| city |
| --- |
| Dhaka |
| Gazipur |

Query:

```sql
SELECT
    a.value,
    b.city
FROM table_a a
CROSS JOIN table_b b;
```

Result:

| value | city |
| --- | --- |
| Alice | Dhaka |
| Alice | Gazipur |
| NULL | Dhaka |
| NULL | Gazipur |

Every row is combined regardless of NULL values.

# 🗁 CROSS JOIN Performance

CROSS JOIN can produce very large result sets.

For example:

```text
Table A: 100,000 rows
Table B: 100,000 rows

Result:
10,000,000,000 rows
```

This can consume substantial CPU, memory, disk, and network resources.

Important practices:

**Estimate the result size before executing**

```sql
SELECT
    (SELECT COUNT(*) FROM table_a)
    *
    (SELECT COUNT(*) FROM table_b) AS expected_rows;
```

**Filter input datasets when possible**

```sql
SELECT
    a.name,
    b.city
FROM (
    SELECT *
    FROM table_a
    WHERE active = TRUE
) a
CROSS JOIN (
    SELECT *
    FROM table_b
    WHERE enabled = TRUE
) b;
```

**Generate only necessary combinations**

Avoid combining entire tables when a smaller set of values is sufficient.

**Apply meaningful constraints**

```sql
SELECT
    e.name,
    s.shift_name
FROM employees e
CROSS JOIN shifts s
WHERE s.shift_name <> 'Night';
```

**Use EXPLAIN to inspect execution plans**

```sql
EXPLAIN
SELECT
    a.name,
    b.city
FROM table_a a
CROSS JOIN table_b b;
```

PostgreSQL commonly evaluates a Cartesian product using a nested loop plan.

Indexes do not eliminate the fundamental requirement to produce every requested combination.

# 🗁 Common Mistakes

**Using CROSS JOIN when INNER JOIN is required**

Incorrect for matching related records:

```sql
SELECT *
FROM employees
CROSS JOIN departments;
```

If you need only employees and their actual departments, use INNER JOIN.

**Forgetting that CROSS JOIN multiplies rows**

Two large tables can generate an enormous result set.

Estimate the output size before executing the query.

**Assuming CROSS JOIN requires an ON clause**

It does not require a matching condition.

**Using comma-separated FROM without understanding its behavior**

Prefer explicit CROSS JOIN syntax for clarity.

**Filtering after generating unnecessary combinations**

Apply appropriate restrictions to the input datasets and result where possible.

**Assuming CROSS JOIN removes duplicates**

It does not remove duplicates.

If either input contains duplicate rows, those duplicates participate in the Cartesian product.

Use DISTINCT only when removing duplicates is part of the requirement.

**Confusing CROSS JOIN with FULL OUTER JOIN**

CROSS JOIN generates every possible combination.

FULL OUTER JOIN preserves matching and unmatched records based on a join condition.

# 🗁 Practical Exercises

Create the following tables:

```sql
CREATE TABLE colors (
    id BIGINT PRIMARY KEY,
    color VARCHAR(50)
);

CREATE TABLE sizes (
    id BIGINT PRIMARY KEY,
    size VARCHAR(20)
);

CREATE TABLE materials (
    id BIGINT PRIMARY KEY,
    material VARCHAR(50)
);
```

Insert sample records:

```sql
INSERT INTO colors VALUES
    (1, 'Red'),
    (2, 'Blue'),
    (3, 'Green');

INSERT INTO sizes VALUES
    (1, 'Small'),
    (2, 'Medium'),
    (3, 'Large');

INSERT INTO materials VALUES
    (1, 'Cotton'),
    (2, 'Polyester');
```

**Exercise: Basic CROSS JOIN**

* Combine colors and sizes.
* Retrieve all possible combinations.
* Calculate the expected number of rows.
* Verify the actual result.

**Exercise: Multiple CROSS JOINs**

* Combine colors, sizes, and materials.
* Calculate the total combinations.
* Retrieve all combinations.
* Sort the results by color and size.

**Exercise: Filtering**

* Retrieve only Red combinations.
* Exclude Large sizes.
* Retrieve combinations involving Cotton.
* Apply multiple WHERE conditions.

**Exercise: VALUES**

* Create temporary color and size datasets using VALUES.
* Combine them using CROSS JOIN.
* Compare the result with permanent tables.

**Exercise: Generate Series**

* Generate numbers from 1 to 10.
* Generate hours from 0 to 23.
* Combine them to create 240 combinations.
* Generate a seven-day, 24-hour schedule.

**Exercise: Product Variations**

* Create product colors and sizes.
* Generate every possible product variation.
* Add a material dimension.
* Calculate the total possible variants.

**Exercise: Reporting**

* Create category and month datasets.
* Generate every category-month combination.
* LEFT JOIN sales records.
* Display zero for months without sales.

**Exercise: Performance**

* Create two datasets with thousands of records.
* Estimate their Cartesian product size.
* Inspect the execution plan with EXPLAIN.
* Apply filters and compare result sizes.

# 🗁 Knowledge Check

* What is CROSS JOIN?
* What is a Cartesian product?
* Does CROSS JOIN require an ON condition?
* How is the number of resulting rows calculated?
* What happens when one input table is empty?
* What happens when either table contains NULL values?
* Can CROSS JOIN involve more than two tables?
* What is the difference between CROSS JOIN and INNER JOIN?
* What is the difference between CROSS JOIN and FULL OUTER JOIN?
* How does CROSS JOIN work with WHERE?
* What is the difference between explicit CROSS JOIN and comma-separated FROM syntax?
* How can VALUES be used with CROSS JOIN?
* How can generate_series() be combined with CROSS JOIN?
* How can CROSS JOIN help generate product variations?
* How can CROSS JOIN help create reporting dimensions?
* Why can CROSS JOIN create performance problems?
* Do indexes eliminate the cost of producing a Cartesian product?
* How can you estimate the number of resulting rows before executing a query?

# 🗁 Key Takeaways

* CROSS JOIN generates the Cartesian product of two or more datasets.
* Every row from one table is combined with every row from the other table.
* CROSS JOIN does not require an ON condition.
* The result size is the product of the input row counts.
* CROSS JOIN can generate product variations, schedules, and reporting dimensions.
* PostgreSQL supports CROSS JOIN with VALUES and generate_series().
* CROSS JOIN can be combined with WHERE to filter combinations.
* NULL values do not prevent combinations from being generated.
* CROSS JOIN does not automatically remove duplicate rows.
* Large Cartesian products can create serious performance problems.
* Use CROSS JOIN only when generating all possible combinations is intentional.

# 🗁 Further Reading

* [PostgreSQL Documentation — Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
* [PostgreSQL Documentation — VALUES Lists](https://www.postgresql.org/docs/current/queries-values.html)
* [PostgreSQL Documentation — Set Returning Functions](https://www.postgresql.org/docs/current/functions-srf.html)
* [PostgreSQL Documentation — SELECT](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
