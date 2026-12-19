# PostgreSQL Arrays

PostgreSQL supports native array data types, allowing multiple values of the same element type to be stored in a single column.

Arrays are useful when an application needs to store a collection of related values without creating a separate table for every simple collection.

For example, a product might have multiple tags, an employee might have multiple skills, or an article might have multiple categories.

Instead of storing these values in separate columns, PostgreSQL can store them in an array.

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    tags TEXT[]
);
```

Example record:

```text
id | name     | tags
---+----------+--------------------------------
1  | Laptop   | {electronics,computer,portable}
```

PostgreSQL arrays support insertion, retrieval, filtering, updating, multidimensional structures, and array functions.

# 🗁 What Is an Array?

An array is an ordered collection of values of the same data type.

For example:

```sql
ARRAY[10, 20, 30, 40]
```

A text array:

```sql
ARRAY['JavaScript', 'TypeScript', 'Python']
```

A Boolean array:

```sql
ARRAY[TRUE, FALSE, TRUE]
```

An array can contain zero or more elements, including `NULL` elements.

PostgreSQL arrays can have multiple dimensions, although their elements must have a compatible element type.

# 🗁 Array Data Types

PostgreSQL supports arrays of many built-in and user-defined data types.

Examples:

| Array Type | Description |
| --- | --- |
| `INTEGER[]` | Integer array |
| `BIGINT[]` | Big integer array |
| `TEXT[]` | Text array |
| `VARCHAR[]` | Variable-length character array |
| `BOOLEAN[]` | Boolean array |
| `NUMERIC[]` | Numeric array |
| `DATE[]` | Date array |
| `TIMESTAMP[]` | Timestamp array |
| `UUID[]` | UUID array |
| `JSONB[]` | JSONB array |

You can define an array by appending `[]` to a data type.

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    skills TEXT[],
    project_ids INTEGER[]
);
```

Each array column stores multiple values of its declared element type.

# 🗁 Create a Table with Array Columns

Create a table containing different array types:

```sql
CREATE TABLE students (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    subjects TEXT[],
    scores INTEGER[],
    active_days BOOLEAN[]
);
```

The table contains:

* `subjects`: An array of text values.
* `scores`: An array of integers.
* `active_days`: An array of Boolean values.

You can also define arrays using the SQL standard `ARRAY` syntax:

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    tags TEXT ARRAY
);
```

Both `TEXT[]` and `TEXT ARRAY` declare an array of text values.

# 🗁 Insert Array Values

PostgreSQL provides two common ways to construct arrays.

**Using curly braces:**

```sql
INSERT INTO students (name, subjects, scores)
VALUES (
    'Alice',
    '{"Mathematics", "Physics", "Chemistry"}',
    '{90, 85, 95}'
);
```

**Using the ARRAY constructor:**

```sql
INSERT INTO students (name, subjects, scores)
VALUES (
    'Bob',
    ARRAY['Mathematics', 'Computer Science'],
    ARRAY[88, 92]
);
```

Both approaches create PostgreSQL arrays.

Insert multiple records:

```sql
INSERT INTO students (name, subjects, scores)
VALUES
(
    'Charlie',
    ARRAY['Physics', 'Mathematics'],
    ARRAY[78, 89]
),
(
    'David',
    ARRAY['Computer Science', 'English'],
    ARRAY[95, 87]
);
```

# 🗁 Insert Arrays Containing NULL Values

Arrays can contain `NULL` elements.

```sql
INSERT INTO students (name, subjects, scores)
VALUES (
    'Eve',
    ARRAY['Mathematics', NULL, 'Physics'],
    ARRAY[90, NULL, 85]
);
```

A `NULL` array element represents a missing value at that position.

It is different from an array that is itself SQL `NULL`.

For example:

```sql
-- SQL NULL array
INSERT INTO students (name, subjects)
VALUES ('Frank', NULL);

-- Empty array
INSERT INTO students (name, subjects)
VALUES ('Grace', ARRAY[]::TEXT[]);

-- Array containing a NULL element
INSERT INTO students (name, subjects)
VALUES ('Helen', ARRAY[NULL]::TEXT[]);
```

These three values have different meanings.

# 🗁 Retrieve Array Values

You can retrieve arrays using ordinary SQL queries.

```sql
SELECT *
FROM students;
```

Retrieve a specific array column:

```sql
SELECT
    name,
    subjects
FROM students;
```

Convert an array into a readable string:

```sql
SELECT
    name,
    array_to_string(subjects, ', ') AS subject_list
FROM students;
```

The second argument specifies the delimiter between array elements.

# 🗁 Access Array Elements

PostgreSQL uses array subscripts to access individual elements.

By default, PostgreSQL arrays use one-based indexing.

```sql
SELECT
    subjects[1] AS first_subject,
    subjects[2] AS second_subject
FROM students;
```

For an array:

```sql
ARRAY['Mathematics', 'Physics', 'Chemistry']
```

The indexes are:

| Index | Value |
| --- | --- |
| `1` | Mathematics |
| `2` | Physics |
| `3` | Chemistry |

Unlike JSON arrays, which use zero-based indexing, PostgreSQL arrays normally start at index one.

Access an element using a variable index:

```sql
SELECT subjects[2]
FROM students
WHERE id = 1;
```

# 🗁 Access Array Slices

An array slice retrieves a range of elements.

Syntax:

```sql
array_name[start_index:end_index]
```

Example:

```sql
SELECT
    ARRAY[10, 20, 30, 40, 50][2:4];
```

Result:

```text
{20,30,40}
```

Use a slice with a table column:

```sql
SELECT
    name,
    scores[1:2] AS first_two_scores
FROM students;
```

Array slices are useful when only part of an array is required.

# 🗁 Check Array Dimensions and Length

PostgreSQL provides several functions for inspecting arrays.

**Get the number of elements in an array:**

```sql
SELECT cardinality(
    ARRAY[10, 20, 30, 40]
);
```

Result:

```text
4
```

**Get the length of a specific dimension:**

```sql
SELECT array_length(
    ARRAY[10, 20, 30, 40],
    1
);
```

Result:

```text
4
```

**Get the number of dimensions:**

```sql
SELECT array_ndims(
    ARRAY[10, 20, 30]
);
```

Result:

```text
1
```

**Get the lower and upper bounds:**

```sql
SELECT
    array_lower(ARRAY[10, 20, 30], 1),
    array_upper(ARRAY[10, 20, 30], 1);
```

Result:

```text
1 | 3
```

These functions help inspect array structures and boundaries.

# 🗁 Check Whether an Array Contains a Value

PostgreSQL provides operators for checking array contents.

**The `ANY` operator:**

```sql
SELECT *
FROM students
WHERE 'Mathematics' = ANY(subjects);
```

This returns students whose `subjects` array contains `Mathematics`.

**The `ALL` operator:**

```sql
SELECT *
FROM students
WHERE 90 >= ALL(scores);
```

This checks whether the condition is true for every array element.

`ANY` and `ALL` also have specific behavior when arrays are empty or contain `NULL` values.

# 🗁 Array Containment Operators

PostgreSQL provides operators for comparing array contents.

**Contains (`@>`):**

```sql
SELECT *
FROM students
WHERE subjects @> ARRAY['Mathematics'];
```

This returns arrays containing the specified element.

**Contained by (`<@`):**

```sql
SELECT *
FROM students
WHERE subjects <@ ARRAY[
    'Mathematics',
    'Physics',
    'Chemistry'
];
```

This checks whether every element in the left array appears in the right array.

**Overlap (`&&`):**

```sql
SELECT *
FROM students
WHERE subjects && ARRAY[
    'Physics',
    'Computer Science'
];
```

This returns arrays sharing at least one element with the supplied array.

These operators are useful for filtering records based on collection membership.

# 🗁 Compare Arrays

PostgreSQL supports array comparison.

```sql
SELECT
    ARRAY[1, 2, 3] = ARRAY[1, 2, 3];
```

Result:

```text
true
```

Different values:

```sql
SELECT
    ARRAY[1, 2, 3] = ARRAY[1, 2, 4];
```

Result:

```text
false
```

Array comparisons are performed element by element, using the element type's comparison behavior.

Array dimensionality and bounds can also affect comparisons when the element contents are otherwise equal.

# 🗁 Append Elements to an Array

Use `array_append()` to add an element to the end of an array.

```sql
SELECT array_append(
    ARRAY[10, 20, 30],
    40
);
```

Result:

```text
{10,20,30,40}
```

You can also use the `||` concatenation operator:

```sql
SELECT ARRAY[10, 20, 30] || 40;
```

Append an element to a table column:

```sql
UPDATE students
SET subjects = array_append(
    subjects,
    'Biology'
)
WHERE id = 1;
```

# 🗁 Prepend Elements to an Array

Use `array_prepend()` to add an element at the beginning.

```sql
SELECT array_prepend(
    5,
    ARRAY[10, 20, 30]
);
```

Result:

```text
{5,10,20,30}
```

You can also use concatenation:

```sql
SELECT 5 || ARRAY[10, 20, 30];
```

# 🗁 Concatenate Arrays

Use `array_cat()` to combine arrays.

```sql
SELECT array_cat(
    ARRAY[10, 20],
    ARRAY[30, 40]
);
```

Result:

```text
{10,20,30,40}
```

The concatenation operator also works:

```sql
SELECT
    ARRAY[10, 20] || ARRAY[30, 40];
```

Concatenation is useful when combining collections from different sources.

# 🗁 Remove Array Elements

Use `array_remove()` to remove all occurrences of a particular value from a one-dimensional array.

```sql
SELECT array_remove(
    ARRAY[10, 20, 30, 20],
    20
);
```

Result:

```text
{10,30}
```

Remove an element from a table column:

```sql
UPDATE students
SET subjects = array_remove(
    subjects,
    'Physics'
)
WHERE id = 1;
```

For removing elements by position, use array slicing, concatenation, or another suitable transformation.

# 🗁 Replace Array Elements

Use `array_replace()` to replace every occurrence of a specified value.

```sql
SELECT array_replace(
    ARRAY[10, 20, 30, 20],
    20,
    99
);
```

Result:

```text
{10,99,30,99}
```

Replace values in a table column:

```sql
UPDATE students
SET subjects = array_replace(
    subjects,
    'Mathematics',
    'Advanced Mathematics'
)
WHERE id = 1;
```

# 🗁 Unnest Arrays into Rows

The `unnest()` function expands an array into individual rows.

```sql
SELECT unnest(
    ARRAY['JavaScript', 'TypeScript', 'Python']
);
```

Result:

```text
JavaScript
TypeScript
Python
```

Use `unnest()` with a table:

```sql
SELECT
    name,
    unnest(subjects) AS subject
FROM students;
```

Each array element becomes a separate result row.

A more explicit approach uses `CROSS JOIN LATERAL`:

```sql
SELECT
    s.name,
    subject
FROM students s
CROSS JOIN LATERAL unnest(s.subjects) AS subject;
```

This approach makes the relationship between each student and their expanded subjects clear.

# 🗁 Expand Multiple Arrays Together

PostgreSQL allows multiple arrays to be passed to `unnest()`.

```sql
SELECT *
FROM unnest(
    ARRAY['Alice', 'Bob', 'Charlie'],
    ARRAY[90, 85, 95]
) AS results(name, score);
```

Result:

```text
Alice   | 90
Bob     | 85
Charlie | 95
```

The arrays are expanded in parallel.

If the arrays have different lengths, PostgreSQL pads the shorter arrays with `NULL` values.

# 🗁 Aggregate Rows into Arrays

Use `array_agg()` to collect multiple rows into a single array.

Example table:

```sql
CREATE TABLE employee_skills (
    employee_id BIGINT,
    skill TEXT
);
```

Insert sample records:

```sql
INSERT INTO employee_skills
VALUES
    (1, 'JavaScript'),
    (1, 'TypeScript'),
    (1, 'Node.js'),
    (2, 'Python'),
    (2, 'Django');
```

Aggregate skills:

```sql
SELECT
    employee_id,
    array_agg(skill) AS skills
FROM employee_skills
GROUP BY employee_id;
```

Specify an order:

```sql
SELECT
    employee_id,
    array_agg(skill ORDER BY skill) AS skills
FROM employee_skills
GROUP BY employee_id;
```

Ordering inside `array_agg()` is important when the result must have a predictable element order.

# 🗁 Create Arrays from Query Results

You can construct arrays using a subquery.

```sql
SELECT ARRAY(
    SELECT skill
    FROM employee_skills
    WHERE employee_id = 1
    ORDER BY skill
);
```

This returns an array containing the matching skills.

You can also use `array_agg()`:

```sql
SELECT array_agg(skill ORDER BY skill)
FROM employee_skills
WHERE employee_id = 1;
```

One difference is that `ARRAY(SELECT ...)` returns an empty array when the subquery returns no rows, whereas `array_agg()` returns SQL `NULL` when there are no input rows.

# 🗁 Array Functions

PostgreSQL provides several built-in array functions.

| Function | Purpose |
| --- | --- |
| `array_append()` | Adds an element to the end |
| `array_prepend()` | Adds an element to the beginning |
| `array_cat()` | Concatenates arrays |
| `array_remove()` | Removes matching elements |
| `array_replace()` | Replaces matching elements |
| `array_length()` | Returns the length of a dimension |
| `cardinality()` | Returns the total number of elements |
| `array_ndims()` | Returns the number of dimensions |
| `array_lower()` | Returns the lower bound |
| `array_upper()` | Returns the upper bound |
| `array_position()` | Returns the first matching element position |
| `array_positions()` | Returns all matching element positions |
| `array_to_string()` | Converts an array into text |
| `string_to_array()` | Converts text into an array |
| `unnest()` | Expands an array into rows |
| `array_agg()` | Aggregates values into an array |

# 🗁 Find an Element Position

Use `array_position()` to find the first occurrence of an element.

```sql
SELECT array_position(
    ARRAY['JavaScript', 'Python', 'Node.js'],
    'Python'
);
```

Result:

```text
2
```

Find all matching positions:

```sql
SELECT array_positions(
    ARRAY[10, 20, 10, 30, 10],
    10
);
```

Result:

```text
{1,3,5}
```

These functions are useful when array element positions matter.

# 🗁 Convert Strings into Arrays

Use `string_to_array()` to split text into an array.

```sql
SELECT string_to_array(
    'JavaScript,Python,Node.js',
    ','
);
```

Result:

```text
{JavaScript,Python,Node.js}
```

Specify a custom delimiter:

```sql
SELECT string_to_array(
    'red|green|blue',
    '|'
);
```

An optional third argument can specify a string that should become a `NULL` element:

```sql
SELECT string_to_array(
    'Alice,Unknown,Bob',
    ',',
    'Unknown'
);
```

# 🗁 Convert Arrays into Strings

Use `array_to_string()` to convert an array into a text value.

```sql
SELECT array_to_string(
    ARRAY['JavaScript', 'Python', 'Node.js'],
    ', '
);
```

Result:

```text
JavaScript, Python, Node.js
```

You can provide an optional replacement for `NULL` elements:

```sql
SELECT array_to_string(
    ARRAY['Alice', NULL, 'Bob'],
    ', ',
    'Unknown'
);
```

Result:

```text
Alice, Unknown, Bob
```

# 🗁 Multidimensional Arrays

PostgreSQL supports arrays with multiple dimensions.

A two-dimensional array:

```sql
SELECT ARRAY[
    [10, 20, 30],
    [40, 50, 60]
];
```

This represents a structure with two rows and three columns.

Access an element:

```sql
SELECT
    (ARRAY[
        [10, 20, 30],
        [40, 50, 60]
    ])[2][3];
```

Result:

```text
60
```

Inspect the dimensions:

```sql
SELECT array_ndims(
    ARRAY[
        [10, 20, 30],
        [40, 50, 60]
    ]
);
```

Result:

```text
2
```

Multidimensional arrays are useful for matrix-like or grid-like data.

# 🗁 Array Dimensions and Bounds

PostgreSQL arrays can have non-default lower bounds.

For example:

```sql
SELECT '[0:2]={10,20,30}'::INTEGER[];
```

The array uses indexes zero through two rather than the usual one through three.

Inspect its bounds:

```sql
SELECT
    array_lower(
        '[0:2]={10,20,30}'::INTEGER[],
        1
    ) AS lower_bound,
    array_upper(
        '[0:2]={10,20,30}'::INTEGER[],
        1
    ) AS upper_bound;
```

Result:

```text
lower_bound | upper_bound
------------+------------
0           | 2
```

PostgreSQL does not require arrays to start at index one, although one-based indexing is the default.

# 🗁 Index PostgreSQL Arrays

PostgreSQL supports GIN indexes for array columns.

A GIN index can accelerate queries that use array containment, contained-by, and overlap operators.

Create an index:

```sql
CREATE INDEX idx_students_subjects
ON students
USING GIN (subjects);
```

Find students studying Mathematics:

```sql
SELECT *
FROM students
WHERE subjects @> ARRAY['Mathematics'];
```

Find students with either Physics or Chemistry:

```sql
SELECT *
FROM students
WHERE subjects && ARRAY[
    'Physics',
    'Chemistry'
];
```

Inspect the execution plan:

```sql
EXPLAIN ANALYZE
SELECT *
FROM students
WHERE subjects @> ARRAY['Mathematics'];
```

The query planner may choose an index scan, bitmap index scan, or sequential scan depending on table size, statistics, selectivity, and cost estimates.

A GIN index adds storage and write overhead, so create one based on actual query requirements.

# 🗁 Array Constraints and Data Integrity

Array types enforce the element data type, but they do not automatically enforce every business rule.

For example:

```sql
CREATE TABLE projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    tags TEXT[] NOT NULL DEFAULT ARRAY[]::TEXT[]
);
```

This ensures that the array column cannot be SQL `NULL` and has an empty array as its default.

Require at least one element:

```sql
ALTER TABLE projects
ADD CONSTRAINT projects_tags_not_empty
CHECK (cardinality(tags) > 0);
```

Prevent `NULL` elements:

```sql
ALTER TABLE projects
ADD CONSTRAINT projects_tags_no_nulls
CHECK (array_position(tags, NULL) IS NULL);
```

These constraints help enforce simple array-level rules.

However, arrays do not provide ordinary foreign-key constraints for individual elements. If array values represent references to records in another table, a normalized relationship table is generally a better design.

# 🗁 Arrays vs JSONB

Both PostgreSQL arrays and JSONB can store collections, but they solve different problems.

| Feature | Arrays | JSONB |
| --- | --- | --- |
| Element structure | Same element type | Mixed JSON types |
| Nested objects | Not directly supported as object structures | Supported |
| Element access | Array subscripts | JSON operators and paths |
| Membership queries | Array operators | JSONB operators |
| Indexing | GIN | GIN and expression indexes |
| Data structure | Ordered collection | Objects, arrays, and scalar values |
| Typical use | Homogeneous collections | Flexible nested documents |

Use arrays when you need a collection of values with the same data type.

Use JSONB when values have nested objects, different types, or flexible document structures.

# 🗁 Arrays vs Relational Tables

Arrays can simplify some data models, but they are not a replacement for relational relationships.

Consider storing employee skills.

**Array approach:**

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100),
    skills TEXT[]
);
```

**Relational approach:**

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE skills (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) UNIQUE
);

CREATE TABLE employee_skills (
    employee_id BIGINT REFERENCES employees(id),
    skill_id BIGINT REFERENCES skills(id),
    PRIMARY KEY (employee_id, skill_id)
);
```

The relational approach provides:

* Foreign-key constraints.
* Reusable skill records.
* Easier updates to individual relationships.
* Additional attributes for each relationship.
* Better support for complex joins and reporting.

The array approach is simpler when the collection is small, homogeneous, and does not need independent relational management.

# 🗁 Practical Example: Employee Skills Management

Create an employees table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    skills TEXT[] NOT NULL DEFAULT ARRAY[]::TEXT[],
    experience_years INTEGER NOT NULL DEFAULT 0
);
```

Insert employees:

```sql
INSERT INTO employees (name, skills, experience_years)
VALUES
(
    'Alice',
    ARRAY['JavaScript', 'TypeScript', 'Node.js'],
    5
),
(
    'Bob',
    ARRAY['Python', 'Django', 'PostgreSQL'],
    4
),
(
    'Charlie',
    ARRAY['JavaScript', 'React', 'PostgreSQL'],
    3
);
```

Retrieve all employees:

```sql
SELECT *
FROM employees;
```

Find employees who know JavaScript:

```sql
SELECT *
FROM employees
WHERE 'JavaScript' = ANY(skills);
```

Find employees who know both JavaScript and PostgreSQL:

```sql
SELECT *
FROM employees
WHERE skills @> ARRAY[
    'JavaScript',
    'PostgreSQL'
];
```

Find employees who know JavaScript or Python:

```sql
SELECT *
FROM employees
WHERE skills && ARRAY[
    'JavaScript',
    'Python'
];
```

Add a skill:

```sql
UPDATE employees
SET skills = array_append(
    skills,
    'Docker'
)
WHERE id = 1;
```

Remove a skill:

```sql
UPDATE employees
SET skills = array_remove(
    skills,
    'Node.js'
)
WHERE id = 1;
```

Display each employee's skills as separate rows:

```sql
SELECT
    e.name,
    skill
FROM employees e
CROSS JOIN LATERAL unnest(e.skills) AS skill;
```

Count skills per employee:

```sql
SELECT
    name,
    cardinality(skills) AS skill_count
FROM employees;
```

Create a GIN index:

```sql
CREATE INDEX idx_employees_skills
ON employees
USING GIN (skills);
```

This example demonstrates practical array storage, filtering, modification, expansion, and indexing.

# 🗁 Practical Exercises

**Exercise: Array Basics**

* Create a `students` table with a `subjects TEXT[]` column.
* Insert records using both curly-brace notation and the `ARRAY` constructor.
* Retrieve array values.
* Access individual elements.
* Retrieve array slices.

**Exercise: Array Filtering**

* Find records containing a particular subject using `ANY`.
* Find records containing all specified subjects using `@>`.
* Find records sharing at least one subject using `&&`.
* Find records whose arrays are contained by another array using `<@`.

**Exercise: Array Modification**

* Append a new element.
* Prepend an element.
* Concatenate two arrays.
* Remove a particular element.
* Replace an existing element.
* Verify the updated records.

**Exercise: Array Functions**

* Count elements using `cardinality()`.
* Inspect dimensions using `array_ndims()`.
* Find element positions using `array_position()`.
* Convert text into an array.
* Convert an array into text.
* Expand an array using `unnest()`.

**Exercise: Array Aggregation**

* Create an employee skills table.
* Insert multiple skills for each employee.
* Aggregate skills using `array_agg()`.
* Specify a sorting order.
* Compare `ARRAY(SELECT ...)` with `array_agg()`.

**Exercise: Array Indexing**

* Create a GIN index on an array column.
* Execute containment queries.
* Execute overlap queries.
* Compare query plans using `EXPLAIN ANALYZE`.

**Exercise: Database Design**

* Model employee skills using an array.
* Model the same relationship using a junction table.
* Compare the advantages and limitations of each approach.
* Identify which model provides better data integrity for independently managed skills.

# 🗁 Knowledge Check

* What is a PostgreSQL array?
* How do you declare an array column?
* What are the two common ways to insert array values?
* Does PostgreSQL use zero-based or one-based array indexing by default?
* What is the difference between an empty array and a SQL `NULL` array?
* How do you access a specific array element?
* What does `ANY` do?
* What is the difference between `@>`, `<@`, and `&&`?
* How do you append and remove array elements?
* What does `unnest()` do?
* What is the purpose of `array_agg()`?
* How do you count array elements?
* What is a multidimensional array?
* How can you index array columns?
* When should you use an array instead of a relational table?
* Why are arrays not ideal for storing complex many-to-many relationships?

# 🗁 Key Takeaways

* PostgreSQL supports native arrays for storing collections of homogeneous values.
* Array columns are declared using types such as `TEXT[]` and `INTEGER[]`.
* Arrays use one-based indexing by default.
* Array elements can be accessed individually or through slices.
* `ANY`, `ALL`, `@>`, `<@`, and `&&` support array comparisons and filtering.
* Functions such as `array_append()`, `array_remove()`, and `array_replace()` modify array values.
* `unnest()` expands arrays into rows.
* `array_agg()` aggregates rows into arrays.
* GIN indexes can accelerate suitable array queries.
* Arrays are useful for simple collections but should not replace relational tables when foreign keys and independently managed relationships are required.

# 🗁 Further Reading

* [PostgreSQL Arrays Documentation](https://www.postgresql.org/docs/current/arrays.html)
* [PostgreSQL Array Functions and Operators](https://www.postgresql.org/docs/current/functions-array.html)
* [PostgreSQL Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
* [PostgreSQL GIN Indexes](https://www.postgresql.org/docs/current/gin.html)
* [PostgreSQL Data Types](https://www.postgresql.org/docs/current/datatype.html)
