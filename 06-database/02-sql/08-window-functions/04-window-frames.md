# SQL Window Frames

A window frame defines the subset of rows within a window partition that a window function uses for its calculation.

While `PARTITION BY` determines which rows belong to the same group, a frame determines which rows within that group are included for the current row.

Window frames are particularly useful for:

* Calculating running totals.
* Computing moving averages.
* Analyzing recent transactions.
* Calculating rolling sums.
* Comparing current and previous records.
* Measuring cumulative performance.
* Performing time-series analysis.
* Building financial and analytical reports.

PostgreSQL supports three window frame modes:

* `ROWS`
* `RANGE`
* `GROUPS`

Understanding their differences is essential for writing accurate analytical queries.

# 🗁 What Is a Window Frame?

Consider an employee table:

| id | name | salary |
| ---: | --- | ---: |
| 1 | Alice | 90000 |
| 2 | Bob | 80000 |
| 3 | Charlie | 70000 |
| 4 | David | 60000 |
| 5 | Emma | 50000 |

Suppose you want to calculate a cumulative salary total.

For each employee, the calculation includes their salary and all salaries belonging to preceding rows in the defined order.

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS cumulative_salary
FROM employees;
```

Result:

| name | salary | cumulative_salary |
| --- | ---: | ---: |
| Alice | 90000 | 90000 |
| Bob | 80000 | 170000 |
| Charlie | 70000 | 240000 |
| David | 60000 | 300000 |
| Emma | 50000 | 350000 |

The frame changes for every row.

Conceptually:

```text
Alice:
[ Alice ]

Bob:
[ Alice, Bob ]

Charlie:
[ Alice, Bob, Charlie ]

David:
[ Alice, Bob, Charlie, David ]

Emma:
[ Alice, Bob, Charlie, David, Emma ]
```

The frame determines which records contribute to each calculation.

# 🗁 Window Frame Syntax

The general syntax is:

```sql
function_name(expression)
OVER (
    [PARTITION BY expression]
    [ORDER BY expression]
    [frame_mode]
    [frame_start]
    [frame_end]
    [frame_exclusion]
)
```

A frame specification generally follows this structure:

```sql
ROWS BETWEEN frame_start AND frame_end
```

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary DESC
        ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
    ) AS recent_salary_total
FROM employees;
```

This calculates the sum of the current row and the immediately preceding row.

# 🗁 Frame Modes

PostgreSQL supports three frame modes.

| Mode | Determines frame boundaries using |
| --- | --- |
| ROWS | Individual row positions |
| RANGE | Ordering values and peer groups |
| GROUPS | Peer-group positions |

The mode determines how PostgreSQL interprets frame offsets.

# 🗁 ROWS Frame

`ROWS` defines the frame using physical row positions in the ordered partition.

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN 1 PRECEDING
                 AND CURRENT ROW
    ) AS two_row_total
FROM employees;
```

For every employee, the calculation includes:

* The current employee.
* The immediately preceding employee.

Example:

| name | salary | two_row_total |
| --- | ---: | ---: |
| Alice | 90000 | 90000 |
| Bob | 80000 | 170000 |
| Charlie | 70000 | 150000 |
| David | 60000 | 130000 |
| Emma | 50000 | 110000 |

The first row has no preceding row, so its frame contains only itself.

**ROWS with preceding and following**

```sql
SELECT
    name,
    salary,
    AVG(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN 1 PRECEDING
                 AND 1 FOLLOWING
    ) AS nearby_average
FROM employees;
```

For each row, the frame contains up to three rows:

* One preceding row.
* The current row.
* One following row.

The first and last rows have smaller frames because fewer neighboring rows exist.

**Common use cases**

* Moving averages over a fixed number of records.
* Running totals.
* Previous and next record calculations.
* Transaction-based analysis.

# 🗁 RANGE Frame

`RANGE` defines frame boundaries using the ordering values rather than individual row positions.

Rows with equal ordering values are peers.

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary
        RANGE BETWEEN UNBOUNDED PRECEDING
                  AND CURRENT ROW
    ) AS cumulative_salary
FROM employees;
```

When multiple employees have the same salary, they are included together in the frame for the current salary value.

Consider:

| name | salary |
| --- | ---: |
| Alice | 90000 |
| Bob | 80000 |
| Charlie | 80000 |
| David | 60000 |

Using ascending salary order:

| name | salary | cumulative_salary |
| --- | ---: | ---: |
| David | 60000 | 60000 |
| Bob | 80000 | 220000 |
| Charlie | 80000 | 220000 |
| Alice | 90000 | 310000 |

Bob and Charlie receive the same cumulative result because they are peers.

**RANGE with value offsets**

PostgreSQL also supports value-based offsets for RANGE frames when the ordering and offset types are compatible.

For example, calculate sales within the preceding six days of each sale date:

```sql
SELECT
    sale_date,
    sales_amount,
    SUM(sales_amount) OVER (
        ORDER BY sale_date
        RANGE BETWEEN INTERVAL '6 days' PRECEDING
                  AND CURRENT ROW
    ) AS seven_day_sales
FROM sales;
```

This uses a date-based range rather than a fixed number of records.

A value-offset RANGE frame requires a single ORDER BY expression in PostgreSQL.

**Common use cases**

* Date-based rolling calculations.
* Cumulative calculations with tied ordering values.
* Value-range analysis.
* Time-series reporting.

# 🗁 GROUPS Frame

`GROUPS` defines frame boundaries using peer groups.

A peer group contains rows with equal values across all window ORDER BY expressions.

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary
        GROUPS BETWEEN 1 PRECEDING
                   AND CURRENT ROW
    ) AS salary_group_total
FROM employees;
```

The frame includes the current salary group and the previous distinct salary group.

Consider:

| name | salary |
| --- | ---: |
| Alice | 90000 |
| Bob | 80000 |
| Charlie | 80000 |
| David | 60000 |
| Emma | 60000 |
| Frank | 50000 |

With ascending salary order:

| name | salary | salary_group_total |
| --- | ---: | ---: |
| Frank | 50000 | 50000 |
| David | 60000 | 170000 |
| Emma | 60000 | 170000 |
| Bob | 80000 | 220000 |
| Charlie | 80000 | 220000 |
| Alice | 90000 | 250000 |

The frame moves between distinct salary groups instead of individual rows.

**Common use cases**

* Calculations across distinct value groups.
* Peer-group analysis.
* Rolling calculations based on ranked categories.
* Analytical queries where ties must be treated together.

# 🗁 Comparing ROWS, RANGE, and GROUPS

Consider this ordered dataset:

| name | salary |
| --- | ---: |
| Alice | 50000 |
| Bob | 50000 |
| Charlie | 60000 |
| David | 70000 |
| Emma | 70000 |
| Frank | 80000 |

The three frame modes interpret the following expression differently:

```sql
BETWEEN 1 PRECEDING AND CURRENT ROW
```

**ROWS**

Includes the current physical row and one preceding row.

**RANGE**

Includes the current ordering value and its preceding value range, with peers included according to the ordering.

**GROUPS**

Includes the current peer group and one preceding peer group.

| Mode | Unit | How it moves |
| --- | --- | --- |
| ROWS | Rows | One physical row at a time |
| RANGE | Ordering values | By value boundaries |
| GROUPS | Peer groups | One distinct peer group at a time |

Choose the mode according to whether your calculation is record-based, value-based, or peer-group-based.

# 🗁 Frame Boundaries

Frame boundaries determine where a frame begins and ends.

PostgreSQL supports several boundary options.

| Boundary | Meaning |
| --- | --- |
| `UNBOUNDED PRECEDING` | Start of the partition |
| `n PRECEDING` | A specified offset before the current position |
| `CURRENT ROW` | Current row or current peer group, depending on mode |
| `n FOLLOWING` | A specified offset after the current position |
| `UNBOUNDED FOLLOWING` | End of the partition |

The interpretation of an offset depends on the frame mode.

# 🗁 UNBOUNDED PRECEDING

`UNBOUNDED PRECEDING` starts the frame at the beginning of the partition.

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS cumulative_salary
FROM employees;
```

This creates a running total beginning with the first ordered row.

# 🗁 UNBOUNDED FOLLOWING

`UNBOUNDED FOLLOWING` extends the frame to the end of the partition.

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN CURRENT ROW
                 AND UNBOUNDED FOLLOWING
    ) AS remaining_salary
FROM employees;
```

The calculation includes the current employee and every employee after them in the specified order.

This can be useful for calculating remaining totals or reverse cumulative metrics.

# 🗁 PRECEDING and FOLLOWING

These boundaries specify offsets relative to the current row or ordering position.

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN 2 PRECEDING
                 AND CURRENT ROW
    ) AS three_row_total
FROM employees;
```

The frame contains the current row and up to two preceding rows.

Another example:

```sql
SELECT
    name,
    salary,
    AVG(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN CURRENT ROW
                 AND 2 FOLLOWING
    ) AS next_three_average
FROM employees;
```

The frame contains the current row and up to two following rows.

# 🗁 CURRENT ROW

`CURRENT ROW` identifies the current row or the current row's peer boundary, depending on the frame mode.

For ROWS:

```sql
ROWS BETWEEN CURRENT ROW AND CURRENT ROW
```

Only the current physical row is included.

For RANGE and GROUPS, CURRENT ROW identifies the current row's peer-group boundaries.

This distinction is important when ordering values contain duplicates.

# 🗁 Default Window Frame

In PostgreSQL, when a window function has an ORDER BY clause but no explicit frame, the default frame is:

```sql
RANGE BETWEEN UNBOUNDED PRECEDING
          AND CURRENT ROW
```

This means:

* Start at the beginning of the partition.
* Include rows through the current row.
* Include peers of the current row.

Example:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary
    ) AS cumulative_salary
FROM employees;
```

This query uses the default RANGE frame.

If multiple employees have equal salaries, they can receive identical cumulative totals.

For predictable row-by-row accumulation, explicitly define the frame:

```sql
SELECT
    name,
    salary,
    SUM(salary) OVER (
        ORDER BY salary, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS cumulative_salary
FROM employees;
```

# 🗁 Moving Average

A moving average calculates an average over a changing window of rows.

It is commonly used in:

* Financial analysis.
* Sales reporting.
* Performance monitoring.
* Time-series analytics.
* Trend detection.

Example: Calculate the average salary across the current and two preceding employees.

```sql
SELECT
    name,
    salary,
    AVG(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN 2 PRECEDING
                 AND CURRENT ROW
    ) AS moving_average
FROM employees;
```

Each result uses up to three records.

The first row uses one record.

The second row uses two records.

Subsequent rows use three records.

**Moving average per department**

```sql
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, id
        ROWS BETWEEN 2 PRECEDING
                 AND CURRENT ROW
    ) AS department_moving_average
FROM employees;
```

The calculation restarts independently for each department.

# 🗁 Rolling Sales Analysis

Consider a sales table:

```sql
CREATE TABLE sales (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sale_date DATE NOT NULL,
    sales_amount NUMERIC(12, 2) NOT NULL
);
```

Insert sample data:

```sql
INSERT INTO sales (sale_date, sales_amount)
VALUES
    ('2026-01-01', 1000),
    ('2026-01-02', 1500),
    ('2026-01-03', 1200),
    ('2026-01-04', 1800),
    ('2026-01-05', 2000),
    ('2026-01-06', 1700),
    ('2026-01-07', 2200);
```

Calculate a three-row moving average:

```sql
SELECT
    sale_date,
    sales_amount,
    AVG(sales_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 2 PRECEDING
                 AND CURRENT ROW
    ) AS three_row_average
FROM sales
ORDER BY sale_date;
```

This is a three-row moving average, not necessarily a three-calendar-day average.

If dates are missing, the frame still counts physical records.

For a calendar-based rolling period, use a suitable RANGE frame or generate a complete date series before applying a ROWS frame.

# 🗁 Running Totals with Frames

Running totals are one of the most common uses of window frames.

Example:

```sql
SELECT
    sale_date,
    sales_amount,
    SUM(sales_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS running_total
FROM sales
ORDER BY sale_date;
```

The calculation includes every previous row and the current row.

**Running total by year**

```sql
SELECT
    sale_date,
    sales_amount,
    SUM(sales_amount) OVER (
        PARTITION BY EXTRACT(YEAR FROM sale_date)
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS yearly_running_total
FROM sales
ORDER BY sale_date;
```

The running total restarts at the beginning of each year.

# 🗁 Frame Exclusion

PostgreSQL supports frame exclusion options that remove selected rows from the frame.

The available options include:

| Option | Behavior |
| --- | --- |
| `EXCLUDE CURRENT ROW` | Excludes the current row |
| `EXCLUDE GROUP` | Excludes the current row and its peers |
| `EXCLUDE TIES` | Excludes peers but retains the current row |
| `EXCLUDE NO OTHERS` | Does not exclude any rows |

Example: Calculate the average salary of other employees in the department, excluding the current employee.

```sql
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND UNBOUNDED FOLLOWING
        EXCLUDE CURRENT ROW
    ) AS average_other_employees
FROM employees;
```

This can be useful for peer comparisons.

If a partition contains only one employee, excluding that employee leaves no input rows, so the average is NULL.

# 🗁 LAST_VALUE() and Frame Boundaries

Some window functions are particularly sensitive to frame definitions.

`LAST_VALUE()` returns the value from the last row in the current frame, not automatically the last row of the entire partition.

Consider:

```sql
SELECT
    name,
    salary,
    LAST_VALUE(salary) OVER (
        ORDER BY salary DESC
    ) AS last_salary
FROM employees;
```

Because the default ordered frame ends at the current row and its peers, the result may not be the final salary in the entire partition.

To retrieve the final salary in the full partition:

```sql
SELECT
    name,
    salary,
    LAST_VALUE(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND UNBOUNDED FOLLOWING
    ) AS lowest_salary
FROM employees;
```

The frame now extends to the end of the partition.

**Using FIRST_VALUE()**

```sql
SELECT
    name,
    salary,
    FIRST_VALUE(salary) OVER (
        ORDER BY salary DESC, id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND UNBOUNDED FOLLOWING
    ) AS highest_salary
FROM employees;
```

This returns the highest salary for every employee.

Understanding the frame is important when working with FIRST_VALUE(), LAST_VALUE(), and NTH_VALUE().

# 🗁 Combining Multiple Frames

A query can use different frame definitions for different calculations.

Example:

```sql
SELECT
    sale_date,
    sales_amount,

    SUM(sales_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS running_total,

    AVG(sales_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 2 PRECEDING
                 AND CURRENT ROW
    ) AS moving_average,

    SUM(sales_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN CURRENT ROW
                 AND 2 FOLLOWING
    ) AS upcoming_sales_total

FROM sales
ORDER BY sale_date;
```

The query calculates:

* Cumulative sales.
* A three-row moving average.
* A current-and-next-two-rows sales total.

Each calculation uses a different frame.

# 🗁 Common Mistakes

**Confusing PARTITION BY with frame boundaries**

PARTITION BY defines the complete group.

The frame selects rows within that group for the current calculation.

**Using ROWS when a date range is required**

ROWS counts records, not calendar days.

A seven-row frame does not guarantee a seven-day period.

**Ignoring duplicate ordering values**

RANGE and GROUPS treat peer rows together.

If individual row-by-row calculations are required, use ROWS and deterministic ordering.

**Assuming the default frame covers the entire partition**

With ORDER BY, PostgreSQL's default frame ends at the current row and its peers.

Use UNBOUNDED FOLLOWING when the complete partition is required.

**Misunderstanding CURRENT ROW**

CURRENT ROW behaves differently in ROWS versus RANGE and GROUPS.

**Using LAST_VALUE() without understanding the frame**

LAST_VALUE() returns the last value in the current frame, which may not be the final value in the partition.

**Using an invalid frame boundary combination**

A frame start cannot logically follow its frame end.

For example, a frame cannot begin at UNBOUNDED FOLLOWING or end at UNBOUNDED PRECEDING.

**Ignoring missing dates**

A three-row moving average over daily sales does not necessarily represent three consecutive calendar days.

# 🗁 Performance Best Practices

Window frames can require sorting and processing large partitions.

Consider the following practices.

**Use suitable indexes**

For date-ordered sales calculations:

```sql
CREATE INDEX idx_sales_sale_date
ON sales(sale_date);
```

For department salary analysis:

```sql
CREATE INDEX idx_employees_department_salary
ON employees(department_id, salary DESC, id);
```

An index may help PostgreSQL satisfy ordering requirements, but the optimizer determines whether it is beneficial.

**Filter rows appropriately**

Avoid processing records that are not needed for the calculation.

However, ensure that filtering does not remove historical rows required for running totals or moving averages.

**Keep partitions manageable**

Large partitions may require substantial sorting and memory.

Choose partition columns that reflect the actual analytical requirement.

**Use explicit frame definitions**

Explicit frames make the calculation easier to understand and reduce ambiguity.

**Inspect execution plans**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    sale_date,
    sales_amount,
    SUM(sales_amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS running_total
FROM sales;
```

Review:

* WindowAgg operations.
* Sort operations.
* Execution time.
* Actual row counts.
* Buffer usage.
* Temporary-file activity.

# 🗁 Practical Exercises

Use the employees, departments, and sales tables.

**ROWS**

* Calculate a running salary total.
* Calculate the sum of the current and previous two employees.
* Calculate a three-row moving average.
* Calculate a forward-looking total using FOLLOWING.
* Repeat the calculations independently for each department.

**RANGE**

* Calculate cumulative salary with duplicate salary values.
* Compare RANGE with ROWS.
* Calculate sales within a seven-day value range.
* Investigate how peer rows affect cumulative results.

**GROUPS**

* Calculate totals across the current and previous salary groups.
* Compare GROUPS with ROWS when duplicate salaries exist.
* Calculate rolling totals across distinct sales-value groups.

**Frame boundaries**

* Use UNBOUNDED PRECEDING.
* Use UNBOUNDED FOLLOWING.
* Experiment with PRECEDING and FOLLOWING.
* Compare CURRENT ROW behavior across all three frame modes.

**Advanced calculations**

* Calculate a seven-row moving average.
* Calculate a calendar-based seven-day sales total.
* Calculate average salary excluding the current employee.
* Use FIRST_VALUE() and LAST_VALUE() with explicit frames.
* Combine multiple window frames in one report.

**Performance**

* Create appropriate indexes.
* Inspect execution plans.
* Compare different frame definitions.
* Test queries with larger datasets.

# 🗁 Knowledge Check

* What is a SQL window frame?
* How does a frame differ from a partition?
* What are the three PostgreSQL frame modes?
* How does ROWS work?
* How does RANGE work?
* How does GROUPS work?
* How are peer groups defined?
* What does UNBOUNDED PRECEDING mean?
* What does UNBOUNDED FOLLOWING mean?
* How do PRECEDING and FOLLOWING work?
* What is the default frame for an ordered aggregate window in PostgreSQL?
* Why can tied ordering values produce identical cumulative totals?
* How does a moving average work?
* What is the difference between a three-row and a three-day moving average?
* What does EXCLUDE CURRENT ROW do?
* Why can LAST_VALUE() return an unexpected result?
* How can indexes and EXPLAIN ANALYZE help optimize window-frame queries?

# 🗁 Key Takeaways

* A window frame defines the rows used by a window function for the current row.
* PARTITION BY determines the group, while the frame determines the relevant subset.
* PostgreSQL supports ROWS, RANGE, and GROUPS.
* ROWS works with physical row positions.
* RANGE works with ordering values and peers.
* GROUPS works with peer-group positions.
* Frame boundaries include PRECEDING, CURRENT ROW, and FOLLOWING.
* Explicit frames make running totals and moving averages easier to reason about.
* The default ordered aggregate frame is RANGE from UNBOUNDED PRECEDING through CURRENT ROW.
* FIRST_VALUE(), LAST_VALUE(), and NTH_VALUE() can be sensitive to frame definitions.
* Calendar-based calculations and record-based calculations require different frame strategies.
* Suitable indexes and execution-plan analysis help improve performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — Window Functions](https://www.postgresql.org/docs/current/functions-window.html)
* [PostgreSQL Documentation — Window Function Calls and Frames](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)
* [PostgreSQL Documentation — SELECT and WINDOW Clause](https://www.postgresql.org/docs/current/sql-select.html)
* [PostgreSQL Documentation — EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
