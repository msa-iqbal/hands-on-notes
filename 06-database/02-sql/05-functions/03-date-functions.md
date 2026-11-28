# SQL Date and Time Functions

Date and time functions are built-in SQL functions used to retrieve, manipulate, calculate, format, and analyze date and time values.

They are essential for applications that manage:

* User registration dates.
* Order and payment timestamps.
* Employee attendance.
* Subscription expiration.
* Booking and appointment schedules.
* Financial transactions.
* Audit logs.
* Reports grouped by day, month, quarter, or year.
* Time-based analytics.

PostgreSQL provides dedicated date and time data types and a comprehensive set of functions for working with temporal data.

# 🗁 Understanding Date and Time Data Types

Before learning date and time functions, understand the main PostgreSQL date and time data types.

| Data Type | Description | Example |
| --- | --- | --- |
| `DATE` | Stores a calendar date | `2026-11-24` |
| `TIME` | Stores a time of day | `14:30:00` |
| `TIMESTAMP` | Stores date and time without time zone | `2026-11-24 14:30:00` |
| `TIMESTAMPTZ` | Stores an absolute point in time, displayed using the session time zone | `2026-11-24 14:30:00+06` |
| `INTERVAL` | Stores a duration or time interval | `3 days` |

**DATE**

```sql
SELECT DATE '2026-11-24';
```

**TIME**

```sql
SELECT TIME '14:30:00';
```

**TIMESTAMP**

```sql
SELECT TIMESTAMP '2026-11-24 14:30:00';
```

**TIMESTAMPTZ**

```sql
SELECT TIMESTAMPTZ '2026-11-24 14:30:00+06';
```

**INTERVAL**

```sql
SELECT INTERVAL '3 days';
```

# 🗁 Current Date and Time Functions

PostgreSQL provides several functions for retrieving the current date and time.

| Function | Description |
| --- | --- |
| `CURRENT_DATE` | Returns the current date |
| `CURRENT_TIME` | Returns the current time with time zone |
| `LOCALTIME` | Returns the current time without time zone |
| `CURRENT_TIMESTAMP` | Returns the current transaction timestamp |
| `LOCALTIMESTAMP` | Returns the current transaction timestamp without time zone |
| `NOW()` | Returns the current transaction timestamp |
| `STATEMENT_TIMESTAMP()` | Returns the start time of the current statement |
| `CLOCK_TIMESTAMP()` | Returns the actual current wall-clock time |

**CURRENT_DATE**

Returns the current date.

```sql
SELECT CURRENT_DATE;
```

Possible result:

```text
2026-11-24
```

**CURRENT_TIME**

Returns the current time with time zone.

```sql
SELECT CURRENT_TIME;
```

**LOCALTIME**

Returns the current time without time zone.

```sql
SELECT LOCALTIME;
```

**CURRENT_TIMESTAMP**

Returns the current transaction timestamp.

```sql
SELECT CURRENT_TIMESTAMP;
```

**NOW()**

Returns the current transaction timestamp.

```sql
SELECT NOW();
```

NOW() and CURRENT_TIMESTAMP are equivalent in PostgreSQL.

**LOCALTIMESTAMP**

Returns the current transaction timestamp without time zone.

```sql
SELECT LOCALTIMESTAMP;
```

**STATEMENT_TIMESTAMP()**

Returns the timestamp at which the current SQL statement started.

```sql
SELECT STATEMENT_TIMESTAMP();
```

**CLOCK_TIMESTAMP()**

Returns the actual current wall-clock time when the function is evaluated.

```sql
SELECT CLOCK_TIMESTAMP();
```

# 🗁 Transaction Time vs Statement Time vs Clock Time

These functions have different time semantics.

| Function | Time reference |
| --- | --- |
| `NOW()` | Transaction start |
| `CURRENT_TIMESTAMP` | Transaction start |
| `TRANSACTION_TIMESTAMP()` | Transaction start |
| `STATEMENT_TIMESTAMP()` | Statement start |
| `CLOCK_TIMESTAMP()` | Actual evaluation time |

Example:

```sql
BEGIN;

SELECT NOW(), CLOCK_TIMESTAMP();

SELECT pg_sleep(2);

SELECT NOW(), CLOCK_TIMESTAMP();

COMMIT;
```

The NOW() value remains constant throughout the transaction.

CLOCK_TIMESTAMP() changes because it returns the actual time when evaluated.

This distinction is important when generating audit timestamps and measuring elapsed execution time.

# 🗁 Preparing Sample Data

Create an orders table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    order_date DATE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample records:

```sql
INSERT INTO orders
    (customer_name, amount, order_date, created_at)
VALUES
    ('Alice', 1200.00, '2026-01-10', '2026-01-10 09:30:00+06'),
    ('Bob', 2500.00, '2026-02-15', '2026-02-15 11:45:00+06'),
    ('Charlie', 1800.00, '2026-03-20', '2026-03-20 14:15:00+06'),
    ('David', 3200.00, '2026-03-25', '2026-03-25 16:30:00+06'),
    ('Emma', 1500.00, '2026-04-05', '2026-04-05 10:00:00+06');
```

These records will be used throughout the examples.

# 🗁 EXTRACT()

`EXTRACT()` retrieves a specific component from a date or timestamp.

Syntax:

```sql
EXTRACT(field FROM source)
```

Common fields:

| Field | Description |
| --- | --- |
| `YEAR` | Year |
| `MONTH` | Month |
| `DAY` | Day of the month |
| `HOUR` | Hour |
| `MINUTE` | Minute |
| `SECOND` | Second |
| `DOW` | Day of week, Sunday = 0 |
| `ISODOW` | ISO day of week, Monday = 1 |
| `DOY` | Day of year |
| `WEEK` | ISO week number |
| `QUARTER` | Quarter of year |
| `CENTURY` | Century |
| `EPOCH` | Seconds since the Unix epoch |

**Extract the year**

```sql
SELECT EXTRACT(
    YEAR FROM DATE '2026-11-24'
);
```

Result:

```text
2026
```

**Extract the month**

```sql
SELECT EXTRACT(
    MONTH FROM DATE '2026-11-24'
);
```

Result:

```text
11
```

**Extract the day**

```sql
SELECT EXTRACT(
    DAY FROM DATE '2026-11-24'
);
```

Result:

```text
24
```

**Extract multiple components**

```sql
SELECT
    EXTRACT(YEAR FROM created_at) AS year,
    EXTRACT(MONTH FROM created_at) AS month,
    EXTRACT(DAY FROM created_at) AS day
FROM orders;
```

**Extract the hour and minute**

```sql
SELECT
    EXTRACT(HOUR FROM created_at) AS hour,
    EXTRACT(MINUTE FROM created_at) AS minute
FROM orders;
```

# 🗁 DATE_PART()

`DATE_PART()` extracts a component from a date, timestamp, or interval.

Syntax:

```sql
DATE_PART('field', source)
```

Example:

```sql
SELECT DATE_PART(
    'year',
    TIMESTAMP '2026-11-24 14:30:00'
);
```

Result:

```text
2026
```

Extract the month:

```sql
SELECT DATE_PART(
    'month',
    TIMESTAMP '2026-11-24 14:30:00'
);
```

DATE_PART() and EXTRACT() perform similar operations.

EXTRACT() is generally preferred in modern PostgreSQL SQL because it uses standard SQL syntax.

# 🗁 DATE_TRUNC()

`DATE_TRUNC()` truncates a timestamp to a specified precision.

It is particularly useful for grouping timestamps by year, month, week, day, or hour.

Syntax:

```sql
DATE_TRUNC(field, source [, time_zone])
```

Common precision values:

* `MILLENNIUM`
* `CENTURY`
* `DECADE`
* `YEAR`
* `QUARTER`
* `MONTH`
* `WEEK`
* `DAY`
* `HOUR`
* `MINUTE`
* `SECOND`

**Truncate to year**

```sql
SELECT DATE_TRUNC(
    'year',
    TIMESTAMP '2026-11-24 14:30:45'
);
```

Result:

```text
2026-01-01 00:00:00
```

**Truncate to month**

```sql
SELECT DATE_TRUNC(
    'month',
    TIMESTAMP '2026-11-24 14:30:45'
);
```

Result:

```text
2026-11-01 00:00:00
```

**Truncate to day**

```sql
SELECT DATE_TRUNC(
    'day',
    TIMESTAMP '2026-11-24 14:30:45'
);
```

Result:

```text
2026-11-24 00:00:00
```

**Truncate to hour**

```sql
SELECT DATE_TRUNC(
    'hour',
    TIMESTAMP '2026-11-24 14:30:45'
);
```

Result:

```text
2026-11-24 14:00:00
```

**Group orders by month**

```sql
SELECT
    DATE_TRUNC('month', created_at) AS order_month,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_amount
FROM orders
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY order_month;
```

This generates monthly order summaries.

# 🗁 TO_CHAR()

`TO_CHAR()` converts dates, timestamps, and numeric values into formatted text.

Syntax:

```sql
TO_CHAR(value, format)
```

**Format a date**

```sql
SELECT TO_CHAR(
    DATE '2026-11-24',
    'DD-MM-YYYY'
);
```

Result:

```text
24-11-2026
```

**Format a timestamp**

```sql
SELECT TO_CHAR(
    TIMESTAMP '2026-11-24 14:30:45',
    'DD Mon YYYY HH12:MI:SS AM'
);
```

Possible result:

```text
24 Nov 2026 02:30:45 PM
```

**Common formatting patterns**

| Pattern | Description | Example |
| --- | --- | --- |
| `YYYY` | Four-digit year | 2026 |
| `YY` | Two-digit year | 26 |
| `MM` | Month number | 11 |
| `Mon` | Abbreviated month | Nov |
| `Month` | Full month name | November |
| `DD` | Day of month | 24 |
| `Dy` | Abbreviated weekday | Tue |
| `Day` | Full weekday | Tuesday |
| `HH24` | Hour, 24-hour format | 14 |
| `HH12` | Hour, 12-hour format | 02 |
| `MI` | Minutes | 30 |
| `SS` | Seconds | 45 |
| `AM` | Meridian indicator | PM |
| `OF` | Time zone offset | +06:00 |

**Format order timestamps**

```sql
SELECT
    id,
    TO_CHAR(created_at, 'DD Mon YYYY HH24:MI') AS formatted_date
FROM orders;
```

TO_CHAR returns text, not a date or timestamp. Use it for presentation rather than date arithmetic or filtering.

# 🗁 TO_DATE()

`TO_DATE()` converts a text value into a DATE using a specified format.

Syntax:

```sql
TO_DATE(text, format)
```

Example:

```sql
SELECT TO_DATE(
    '24-11-2026',
    'DD-MM-YYYY'
);
```

Result:

```text
2026-11-24
```

Another example:

```sql
SELECT TO_DATE(
    '11/24/2026',
    'MM/DD/YYYY'
);
```

**Convert text stored in a table**

```sql
SELECT
    TO_DATE('24-11-2026', 'DD-MM-YYYY') AS converted_date;
```

Use TO_DATE when importing or processing date values represented as text.

For values already stored as DATE, conversion is unnecessary.

# 🗁 TO_TIMESTAMP()

`TO_TIMESTAMP()` converts text into a timestamp with time zone using a specified format.

Syntax:

```sql
TO_TIMESTAMP(text, format)
```

Example:

```sql
SELECT TO_TIMESTAMP(
    '24-11-2026 14:30:00',
    'DD-MM-YYYY HH24:MI:SS'
);
```

The resulting timestamp is interpreted using the applicable session time zone when the input does not provide an explicit time zone.

For reliable cross-system data exchange, include an explicit time zone or offset in the input whenever possible.

# 🗁 AGE()

`AGE()` calculates the interval between two timestamps or dates.

Syntax:

```sql
AGE(timestamp1, timestamp2)
```

The result is expressed as a symbolic interval containing years, months, and days where applicable.

**Calculate age between two dates**

```sql
SELECT AGE(
    DATE '2026-11-24',
    DATE '2000-05-10'
);
```

Possible result:

```text
26 years 6 mons 14 days
```

**Calculate the age of a record**

```sql
SELECT
    id,
    customer_name,
    AGE(CURRENT_DATE, order_date) AS order_age
FROM orders;
```

**Calculate age using the current date**

```sql
SELECT AGE(DATE '2000-05-10');
```

When one argument is supplied, PostgreSQL compares the supplied date or timestamp with the current transaction timestamp.

AGE returns a calendar-based interval, not simply a fixed number of elapsed days.

# 🗁 NOW() and CURRENT_TIMESTAMP

Both functions return the current transaction timestamp.

Example:

```sql
SELECT NOW();
```

```sql
SELECT CURRENT_TIMESTAMP;
```

They are useful for automatically recording when database operations occur.

Example:

```sql
INSERT INTO orders (
    customer_name,
    amount,
    order_date,
    created_at
)
VALUES (
    'Frank',
    2100.00,
    CURRENT_DATE,
    NOW()
);
```

If `created_at` already has a default value of CURRENT_TIMESTAMP, you can omit it from the INSERT statement.

# 🗁 INTERVAL

`INTERVAL` represents a duration of time.

It can be added to or subtracted from DATE and TIMESTAMP values.

Examples:

**Add days**

```sql
SELECT DATE '2026-11-24' + INTERVAL '5 days';
```

Result:

```text
2026-11-29 00:00:00
```

**Subtract days**

```sql
SELECT DATE '2026-11-24' - INTERVAL '3 days';
```

**Add months**

```sql
SELECT DATE '2026-11-24' + INTERVAL '2 months';
```

**Add years**

```sql
SELECT DATE '2026-11-24' + INTERVAL '1 year';
```

**Add multiple units**

```sql
SELECT
    TIMESTAMP '2026-11-24 14:30:00'
    + INTERVAL '2 days 3 hours 30 minutes';
```

**Subtract an interval**

```sql
SELECT
    CURRENT_TIMESTAMP - INTERVAL '7 days';
```

Common interval units:

| Unit | Example |
| --- | --- |
| Microseconds | `INTERVAL '500 microseconds'` |
| Seconds | `INTERVAL '30 seconds'` |
| Minutes | `INTERVAL '15 minutes'` |
| Hours | `INTERVAL '3 hours'` |
| Days | `INTERVAL '7 days'` |
| Weeks | `INTERVAL '2 weeks'` |
| Months | `INTERVAL '3 months'` |
| Years | `INTERVAL '1 year'` |

Calendar months and years are not fixed durations in seconds. Adding one month to a date can produce different numbers of elapsed days depending on the starting month.

# 🗁 Date Arithmetic

PostgreSQL supports arithmetic operations on date and time values.

**Add an integer to a DATE**

```sql
SELECT DATE '2026-11-24' + 5;
```

Result:

```text
2026-11-29
```

**Subtract an integer from a DATE**

```sql
SELECT DATE '2026-11-24' - 5;
```

**Subtract two dates**

```sql
SELECT DATE '2026-11-24' - DATE '2026-11-01';
```

Result:

```text
23
```

The result is the number of days between the dates.

**Subtract timestamps**

```sql
SELECT
    TIMESTAMP '2026-11-24 15:00:00'
    - TIMESTAMP '2026-11-24 10:00:00';
```

Result:

```text
05:00:00
```

The result is an interval.

# 🗁 MAKE_DATE()

`MAKE_DATE()` constructs a DATE from year, month, and day components.

Syntax:

```sql
MAKE_DATE(year, month, day)
```

Example:

```sql
SELECT MAKE_DATE(2026, 11, 24);
```

Result:

```text
2026-11-24
```

This is useful when date components are stored separately.

Example:

```sql
SELECT
    MAKE_DATE(2026, 11, 24) AS generated_date;
```

PostgreSQL validates the supplied calendar date and reports an error for invalid values.

# 🗁 MAKE_TIMESTAMP()

`MAKE_TIMESTAMP()` constructs a timestamp from individual date and time components.

Syntax:

```sql
MAKE_TIMESTAMP(
    year,
    month,
    day,
    hour,
    minute,
    seconds
)
```

Example:

```sql
SELECT MAKE_TIMESTAMP(
    2026,
    11,
    24,
    14,
    30,
    45
);
```

Result:

```text
2026-11-24 14:30:45
```

Use this function when date and time components are stored separately.

# 🗁 MAKE_INTERVAL()

`MAKE_INTERVAL()` constructs an interval using individual units.

Syntax:

```sql
MAKE_INTERVAL(
    years,
    months,
    weeks,
    days,
    hours,
    mins,
    secs
)
```

Example:

```sql
SELECT MAKE_INTERVAL(
    years => 1,
    months => 2,
    days => 10
);
```

Result:

```text
1 year 2 mons 10 days
```

Named arguments make the function easier to read.

# 🗁 EXTRACT(EPOCH FROM ...)

EPOCH returns the number of seconds since the Unix epoch for timestamps.

The Unix epoch begins at:

```text
1970-01-01 00:00:00 UTC
```

Example:

```sql
SELECT EXTRACT(
    EPOCH FROM TIMESTAMPTZ '2026-11-24 00:00:00+00'
);
```

This returns the Unix timestamp in seconds.

**Convert seconds into a timestamp**

```sql
SELECT TO_TIMESTAMP(1795478400);
```

TO_TIMESTAMP interprets the input as seconds since the Unix epoch and returns a timestamp with time zone.

**Calculate elapsed seconds**

```sql
SELECT EXTRACT(
    EPOCH FROM (
        TIMESTAMP '2026-11-24 15:00:00'
        - TIMESTAMP '2026-11-24 10:00:00'
    )
);
```

Result:

```text
18000
```

This represents five hours in seconds.

# 🗁 DATE and TIMESTAMP Comparisons

Date and timestamp values can be compared using standard comparison operators.

Example:

```sql
SELECT *
FROM orders
WHERE order_date = DATE '2026-03-20';
```

Find orders after a specific date:

```sql
SELECT *
FROM orders
WHERE order_date > DATE '2026-02-01';
```

Find orders within a date range:

```sql
SELECT *
FROM orders
WHERE order_date BETWEEN
    DATE '2026-01-01'
    AND DATE '2026-03-31';
```

BETWEEN includes both boundary values.

For timestamps, be careful with inclusive end dates.

For example:

```sql
SELECT *
FROM orders
WHERE created_at BETWEEN
    TIMESTAMPTZ '2026-03-01 00:00:00+06'
    AND TIMESTAMPTZ '2026-03-31 00:00:00+06';
```

This does not include the entire final day of March.

A better approach is a half-open interval:

```sql
SELECT *
FROM orders
WHERE created_at >= TIMESTAMPTZ '2026-03-01 00:00:00+06'
  AND created_at < TIMESTAMPTZ '2026-04-01 00:00:00+06';
```

This includes every timestamp in March without relying on a fabricated end-of-day time.

# 🗁 Date and Time with GROUP BY

Date functions are commonly used to generate time-based reports.

**Group orders by year**

```sql
SELECT
    EXTRACT(YEAR FROM order_date) AS order_year,
    COUNT(*) AS total_orders
FROM orders
GROUP BY EXTRACT(YEAR FROM order_date)
ORDER BY order_year;
```

**Group orders by month**

```sql
SELECT
    DATE_TRUNC('month', created_at) AS order_month,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_amount
FROM orders
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY order_month;
```

**Group orders by day**

```sql
SELECT
    order_date,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_amount
FROM orders
GROUP BY order_date
ORDER BY order_date;
```

**Group orders by weekday**

```sql
SELECT
    EXTRACT(ISODOW FROM order_date) AS weekday_number,
    COUNT(*) AS total_orders
FROM orders
GROUP BY EXTRACT(ISODOW FROM order_date)
ORDER BY weekday_number;
```

ISO weekday numbering uses Monday = 1 through Sunday = 7.

# 🗁 AT TIME ZONE

`AT TIME ZONE` converts between timestamp values and time zones.

Its behavior depends on the input type.

**Convert a timestamp without time zone into a time-zone-aware timestamp**

```sql
SELECT
    TIMESTAMP '2026-11-24 14:30:00'
    AT TIME ZONE 'Asia/Dhaka';
```

This interprets the timestamp as 2:30 PM in Dhaka and converts it into a `TIMESTAMPTZ` value.

**Convert a time-zone-aware timestamp into local wall-clock time**

```sql
SELECT
    TIMESTAMPTZ '2026-11-24 08:30:00+00'
    AT TIME ZONE 'Asia/Dhaka';
```

This returns a timestamp without time zone representing the corresponding local time in Dhaka.

**Useful time-zone names**

```sql
SELECT *
FROM pg_timezone_names
WHERE name IN (
    'Asia/Dhaka',
    'Asia/Kolkata',
    'UTC',
    'Europe/London',
    'America/New_York'
);
```

Use named time zones when working with regional time rules.

A fixed offset such as `+06:00` does not represent all historical or future time-zone rules for a region.

# 🗁 Time Zone Configuration

PostgreSQL uses the session time zone when displaying and interpreting certain timestamp operations.

Check the current setting:

```sql
SHOW TIME ZONE;
```

Set the time zone for the current session:

```sql
SET TIME ZONE 'Asia/Dhaka';
```

Or:

```sql
SET TIME ZONE 'UTC';
```

The session time zone affects the display of `TIMESTAMPTZ` values.

It does not change the underlying instant stored by PostgreSQL.

For most application systems, storing event timestamps as `TIMESTAMPTZ` and handling user-specific display time zones separately is a reliable design.

# 🗁 TIMESTAMP vs TIMESTAMPTZ

These two types have different semantics.

**TIMESTAMP**

Stores a date and time without time-zone information.

```sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_time TIMESTAMP
);
```

**TIMESTAMPTZ**

Stores an absolute instant in time.

```sql
CREATE TABLE appointments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    appointment_time TIMESTAMPTZ
);
```

PostgreSQL converts TIMESTAMPTZ input to an internal UTC-based representation and displays it using the current session time zone.

It does not retain the original time-zone name or input offset as separate information.

Use TIMESTAMP for values that represent local wall-clock time without a time-zone interpretation, such as a recurring opening time.

Use TIMESTAMPTZ for events that represent an actual moment in time, such as a payment, login, or transaction.

# 🗁 CURRENT_DATE with INSERT and UPDATE

Date and time functions are commonly used when inserting and updating records.

**Insert the current date**

```sql
INSERT INTO orders (
    customer_name,
    amount,
    order_date
)
VALUES (
    'Frank',
    2100.00,
    CURRENT_DATE
);
```

**Update a timestamp**

```sql
UPDATE orders
SET created_at = CURRENT_TIMESTAMP
WHERE id = 1;
```

**Set a default timestamp**

```sql
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Now PostgreSQL automatically supplies the current transaction timestamp when a payment is inserted without an explicit created_at value.

# 🗁 Finding Records from the Last N Days

You can use INTERVAL to retrieve recent records.

Example:

```sql
SELECT *
FROM orders
WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '7 days';
```

This retrieves orders from the last seven days relative to the current transaction timestamp.

**Find records from the last month**

```sql
SELECT *
FROM orders
WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '1 month';
```

**Find records from the last year**

```sql
SELECT *
FROM orders
WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '1 year';
```

These conditions are generally index-friendly because they compare the stored column directly with a calculated boundary.

# 🗁 Finding Records for Today

For a DATE column:

```sql
SELECT *
FROM orders
WHERE order_date = CURRENT_DATE;
```

For a TIMESTAMPTZ column, use a half-open interval based on the relevant local time zone.

Example for Dhaka:

```sql
SELECT *
FROM orders
WHERE created_at >= (
    CURRENT_DATE::timestamp
    AT TIME ZONE 'Asia/Dhaka'
)
AND created_at < (
    (CURRENT_DATE + 1)::timestamp
    AT TIME ZONE 'Asia/Dhaka'
);
```

This identifies records belonging to the current calendar day in Dhaka.

The boundaries are converted into absolute timestamps, allowing PostgreSQL to compare the stored TIMESTAMPTZ values correctly.

# 🗁 Date Functions and Indexing

Applying functions to indexed columns can affect index usage.

Consider:

```sql
SELECT *
FROM orders
WHERE DATE(created_at) = DATE '2026-03-20';
```

Although this query is readable, applying DATE() to the indexed column may prevent a regular B-tree index on `created_at` from being used as a direct range lookup.

A better approach is:

```sql
SELECT *
FROM orders
WHERE created_at >= TIMESTAMPTZ '2026-03-20 00:00:00+06'
  AND created_at < TIMESTAMPTZ '2026-03-21 00:00:00+06';
```

Create an index:

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at);
```

The range condition can use this index efficiently when the planner determines that doing so is beneficial.

**Expression index alternative**

If the application frequently queries using the same date expression, an expression index may be useful.

However, the expression must be immutable. Expressions that depend on session time-zone settings may not qualify.

For time-zone-specific reporting, explicit range boundaries are often the simpler and more flexible design.

# 🗁 Common Mistakes

**Confusing TIMESTAMP and TIMESTAMPTZ**

TIMESTAMP does not represent an absolute instant. TIMESTAMPTZ does.

**Assuming NOW() changes during a transaction**

NOW() remains constant throughout the current transaction.

Use CLOCK_TIMESTAMP() when actual evaluation time is required.

**Using TO_CHAR for date filtering**

TO_CHAR returns text. Prefer direct date or timestamp comparisons for filtering.

**Ignoring time zones**

The same TIMESTAMPTZ value can display differently in different session time zones.

**Using an inclusive end-of-day timestamp**

A boundary such as `23:59:59` can miss fractional-second values. Prefer half-open intervals.

**Assuming a month always contains 30 days**

Calendar months have different lengths. Use calendar intervals rather than approximating months with a fixed number of days.

**Confusing AGE with elapsed seconds**

AGE returns a calendar-based interval. Use timestamp subtraction or EXTRACT(EPOCH) when exact elapsed seconds are required.

**Applying functions to indexed columns unnecessarily**

Use range conditions when possible to preserve efficient index access.

**Storing dates as text**

Use DATE, TIME, TIMESTAMP, or TIMESTAMPTZ instead of VARCHAR for values that represent dates and times.

# 🗁 Practical Exercises

Create a table:

```sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(150) NOT NULL,
    event_date DATE NOT NULL,
    starts_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample records:

```sql
INSERT INTO events
    (title, event_date, starts_at)
VALUES
    (
        'Database Workshop',
        '2026-01-10',
        '2026-01-10 09:00:00+06'
    ),
    (
        'SQL Training',
        '2026-02-15',
        '2026-02-15 10:30:00+06'
    ),
    (
        'PostgreSQL Seminar',
        '2026-03-20',
        '2026-03-20 14:00:00+06'
    ),
    (
        'Backend Conference',
        '2026-04-05',
        '2026-04-05 16:00:00+06'
    );
```

**Exercise: Current Date and Time**

* Retrieve the current date.
* Retrieve the current time.
* Retrieve the current transaction timestamp.
* Compare NOW() and CURRENT_TIMESTAMP.
* Compare NOW() and CLOCK_TIMESTAMP() inside a transaction.

**Exercise: EXTRACT**

* Extract the year from event_date.
* Extract the month from starts_at.
* Extract the day of the month.
* Extract the hour and minute.
* Extract the weekday using DOW and ISODOW.
* Extract the quarter of the year.

**Exercise: DATE_TRUNC**

* Truncate timestamps to the year.
* Truncate timestamps to the month.
* Truncate timestamps to the day.
* Truncate timestamps to the hour.
* Generate monthly event counts.

**Exercise: TO_CHAR**

* Format dates as DD-MM-YYYY.
* Format timestamps using a 24-hour clock.
* Display month names.
* Generate readable event schedules.
* Format timestamps using different patterns.

**Exercise: Date Conversion**

* Convert text into a DATE.
* Convert text into a timestamp.
* Compare TO_DATE and direct date literals.
* Construct dates using MAKE_DATE.
* Construct timestamps using MAKE_TIMESTAMP.

**Exercise: AGE and INTERVAL**

* Calculate the age of each event.
* Add seven days to event_date.
* Add three months to event_date.
* Calculate the interval between two timestamps.
* Compare calendar intervals with elapsed seconds.

**Exercise: Time Zones**

* Display the current session time zone.
* Set the session time zone to UTC.
* Set the session time zone to Asia/Dhaka.
* Convert a local timestamp using AT TIME ZONE.
* Compare the same TIMESTAMPTZ value across different session time zones.

**Exercise: Filtering**

* Find events from a particular month.
* Find events from the last seven days.
* Find events scheduled today.
* Find events between two timestamps.
* Retrieve all records from a specific calendar month using half-open intervals.

**Exercise: Reporting**

* Count events by year.
* Count events by month.
* Generate daily event reports.
* Calculate monthly revenue using date grouping.
* Group events by weekday.

**Exercise: Performance**

* Create an index on starts_at.
* Compare DATE(starts_at) filtering with timestamp range filtering.
* Inspect both queries using EXPLAIN ANALYZE.
* Observe how PostgreSQL uses the index.

# 🗁 Knowledge Check

* What are date and time functions?
* What is the difference between DATE and TIMESTAMP?
* What is TIMESTAMPTZ?
* What is the purpose of INTERVAL?
* What does CURRENT_DATE return?
* What is the difference between NOW() and CLOCK_TIMESTAMP()?
* What is the difference between transaction time and statement time?
* What does EXTRACT() do?
* What is the difference between EXTRACT() and DATE_PART()?
* What does DATE_TRUNC() do?
* What does TO_CHAR() return?
* What is the purpose of TO_DATE()?
* What is the difference between TO_DATE() and TO_TIMESTAMP()?
* What does AGE() calculate?
* How does PostgreSQL handle date arithmetic?
* What is the difference between adding an integer and adding an interval to a DATE?
* What does EXTRACT(EPOCH FROM ...) return?
* How does AT TIME ZONE work?
* Why should event timestamps generally use TIMESTAMPTZ?
* Why are half-open date ranges useful?
* Why can applying DATE() to an indexed timestamp affect performance?
* How can DATE_TRUNC() support monthly reports?

# 🗁 Key Takeaways

* PostgreSQL provides dedicated types for dates, times, timestamps, and intervals.
* CURRENT_DATE returns the current date.
* NOW() and CURRENT_TIMESTAMP return the transaction timestamp.
* STATEMENT_TIMESTAMP() returns the statement start time.
* CLOCK_TIMESTAMP() returns the actual current time when evaluated.
* EXTRACT() and DATE_PART() retrieve date and time components.
* DATE_TRUNC() groups timestamps at a specified precision.
* TO_CHAR() formats temporal values as text.
* TO_DATE() and TO_TIMESTAMP() convert formatted text into temporal values.
* AGE() calculates a calendar-based interval.
* INTERVAL supports date and timestamp arithmetic.
* AT TIME ZONE converts between time-zone-aware and time-zone-free timestamp representations.
* TIMESTAMPTZ is appropriate for events representing absolute points in time.
* Half-open ranges provide reliable timestamp filtering.
* Range conditions can preserve efficient index usage.

# 🗁 Further Reading

* [PostgreSQL Documentation — Date/Time Functions and Operators](https://www.postgresql.org/docs/current/functions-datetime.html)
* [PostgreSQL Documentation — Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
* [PostgreSQL Documentation — Formatting Functions](https://www.postgresql.org/docs/current/functions-formatting.html)
* [PostgreSQL Documentation — Time Zone Support](https://www.postgresql.org/docs/current/datatype-datetime.html#DATATYPE-TIMEZONES)
* [PostgreSQL Documentation — Indexes](https://www.postgresql.org/docs/current/indexes.html)
