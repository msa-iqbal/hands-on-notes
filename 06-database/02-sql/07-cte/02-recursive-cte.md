# Recursive Common Table Expressions (Recursive CTEs)

A Recursive Common Table Expression (Recursive CTE) is a CTE that references its own result to perform repeated query operations.

In PostgreSQL, recursive CTEs are defined using `WITH RECURSIVE`.

They are particularly useful for querying hierarchical and tree-structured data.

Common applications include:

* Organizational hierarchies.
* Employee-manager relationships.
* Category and subcategory trees.
* Product category structures.
* Folder and file hierarchies.
* Graph traversal.
* Dependency relationships.
* Generating sequences of numbers or dates.
* Finding all descendants or ancestors of a record.

Unlike a regular CTE, a recursive CTE repeatedly processes rows until no additional rows are produced.

# 🗁 Understanding Recursive CTEs

A recursive CTE consists of two primary components:

* **Anchor member:** Produces the initial result set. It does not reference the recursive CTE itself.
* **Recursive member:** References the recursive CTE and produces additional rows based on previously generated results.

These components are commonly combined using `UNION ALL`.

Conceptually:

```text
        Anchor Query
              |
              v
       Initial Results
              |
              v
       Recursive Query
              |
              v
      Additional Results
              |
              v
      More Recursive Work
              |
              v
       No More Results?
          /       \
        Yes        No
         |          |
         v          |
       Finish <-----+
```

PostgreSQL repeatedly evaluates the recursive member using the rows generated in the previous iteration.

The process stops when an iteration produces no additional rows.

# 🗁 Basic Recursive CTE Syntax

```sql
WITH RECURSIVE cte_name AS (
    -- Anchor member
    SELECT
        initial_columns

    UNION ALL

    -- Recursive member
    SELECT
        recursive_columns
    FROM cte_name
    WHERE termination_condition
)
SELECT *
FROM cte_name;
```

The important parts are:

* `WITH RECURSIVE` enables recursive query definitions.
* `cte_name` identifies the recursive CTE.
* The anchor member generates initial rows.
* `UNION ALL` combines anchor and recursive results.
* The recursive member references `cte_name`.
* The termination condition determines when recursion stops.
* The final query retrieves the complete result.

The anchor and recursive members must return compatible column counts and data types.

# 🗁 Generate a Number Sequence

A simple way to understand recursive CTEs is to generate a sequence of numbers.

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
    WHERE number < 10
)
SELECT *
FROM numbers;
```

Expected result:

| number |
| ---: |
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| 6 |
| 7 |
| 8 |
| 9 |
| 10 |

How it works:

* The anchor query generates `1`.
* The recursive query generates `2`.
* The next iteration generates `3`.
* The process continues.
* When the current number reaches `10`, the condition `number < 10` becomes false.
* No additional rows are generated, so recursion stops.

The recursive query does not directly call itself as a programming-language function. PostgreSQL manages the iterative evaluation.

# 🗁 Generate a Number Sequence with a Custom Starting Value

You can change the starting number and termination condition.

```sql
WITH RECURSIVE numbers AS (
    SELECT 5 AS number

    UNION ALL

    SELECT number + 5
    FROM numbers
    WHERE number < 50
)
SELECT *
FROM numbers;
```

Expected result:

```text
5
10
15
20
25
30
35
40
45
50
```

You can also generate a descending sequence:

```sql
WITH RECURSIVE numbers AS (
    SELECT 10 AS number

    UNION ALL

    SELECT number - 1
    FROM numbers
    WHERE number > 1
)
SELECT *
FROM numbers;
```

Expected result:

```text
10
9
8
7
6
5
4
3
2
1
```

# 🗁 Generate Dates with Recursive CTEs

Recursive CTEs can generate date sequences.

Example: Generate dates from January 1 through January 10, 2026.

```sql
WITH RECURSIVE dates AS (
    SELECT DATE '2026-01-01' AS date_value

    UNION ALL

    SELECT date_value + INTERVAL '1 day'
    FROM dates
    WHERE date_value < DATE '2026-01-10'
)
SELECT date_value::date
FROM dates;
```

A simpler version uses date arithmetic directly:

```sql
WITH RECURSIVE dates AS (
    SELECT DATE '2026-01-01' AS date_value

    UNION ALL

    SELECT date_value + 1
    FROM dates
    WHERE date_value < DATE '2026-01-10'
)
SELECT *
FROM dates;
```

This pattern can be useful for generating reporting calendars or filling missing dates in datasets.

For straightforward sequence generation, PostgreSQL also provides `generate_series()`:

```sql
SELECT *
FROM generate_series(
    DATE '2026-01-01',
    DATE '2026-01-10',
    INTERVAL '1 day'
) AS dates(date_value);
```

Use recursive CTEs when the next value depends on previous query results or relationships. Use `generate_series()` when a simple regular sequence is sufficient.

# 🗁 Understanding Hierarchical Data

Many database relationships form hierarchies.

Examples:

```text
Company
├── Engineering
│   ├── Backend
│   └── Frontend
├── Marketing
│   ├── SEO
│   └── Content
└── Finance
    ├── Accounting
    └── Payroll
```

Each node can have a parent node.

A common relational design stores this relationship using a self-referencing foreign key.

# 🗁 Create an Employee Hierarchy Table

Create an employees table with a manager relationship:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    manager_id BIGINT REFERENCES employees(id)
);
```

The `manager_id` column references another employee in the same table.

* An employee with a manager has that manager's ID.
* A top-level manager has `manager_id = NULL`.
* Multiple employees can reference the same manager.

Insert sample employees:

```sql
INSERT INTO employees (name, manager_id)
VALUES
    ('Alice', NULL),
    ('Bob', 1),
    ('Charlie', 1),
    ('David', 2),
    ('Emma', 2),
    ('Frank', 3),
    ('Grace', 3);
```

The hierarchy looks like this:

```text
Alice
├── Bob
│   ├── David
│   └── Emma
└── Charlie
    ├── Frank
    └── Grace
```

Alice is the top-level manager.

Bob and Charlie report to Alice.

David and Emma report to Bob.

Frank and Grace report to Charlie.

# 🗁 Retrieve All Employees Under a Manager

Find all employees who report directly or indirectly to Alice.

```sql
WITH RECURSIVE employee_hierarchy AS (
    -- Anchor: Start with Alice's direct reports
    SELECT
        id,
        name,
        manager_id,
        1 AS level
    FROM employees
    WHERE manager_id = 1

    UNION ALL

    -- Recursive member: Find the next level
    SELECT
        e.id,
        e.name,
        e.manager_id,
        eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
SELECT *
FROM employee_hierarchy
ORDER BY level, id;
```

Expected result:

| id | name | manager_id | level |
| ---: | --- | ---: | ---: |
| 2 | Bob | 1 | 1 |
| 3 | Charlie | 1 | 1 |
| 4 | David | 2 | 2 |
| 5 | Emma | 2 | 2 |
| 6 | Frank | 3 | 2 |
| 7 | Grace | 3 | 2 |

How it works:

* The anchor query retrieves Alice's direct reports.
* The first recursive iteration finds employees managed by Bob and Charlie.
* Additional iterations would find deeper descendants.
* The process ends when no additional employees are found.

The `level` column tracks each employee's depth beneath the selected manager.

# 🗁 Retrieve the Entire Hierarchy Including the Root

The previous example starts with Alice's direct reports.

To include Alice herself, change the anchor condition:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id,
        0 AS level
    FROM employees
    WHERE id = 1

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id,
        eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
SELECT *
FROM employee_hierarchy
ORDER BY level, id;
```

Expected structure:

| name | level |
| --- | ---: |
| Alice | 0 |
| Bob | 1 |
| Charlie | 1 |
| David | 2 |
| Emma | 2 |
| Frank | 2 |
| Grace | 2 |

The root starts at level zero.

Each recursive iteration increases the depth by one.

# 🗁 Build a Hierarchical Path

Sometimes you need to display the complete path from the root to each employee.

A recursive CTE can maintain a path column.

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id,
        name::text AS path,
        0 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id,
        eh.path || ' -> ' || e.name,
        eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
SELECT
    id,
    name,
    path,
    level
FROM employee_hierarchy
ORDER BY level, id;
```

Example paths:

```text
Alice
Alice -> Bob
Alice -> Charlie
Alice -> Bob -> David
Alice -> Bob -> Emma
Alice -> Charlie -> Frank
Alice -> Charlie -> Grace
```

The `||` operator concatenates strings in PostgreSQL.

This pattern is useful for:

* Organizational charts.
* Category breadcrumbs.
* Nested folder paths.
* Product classification paths.
* Hierarchical reports.

# 🗁 Find All Ancestors of an Employee

Recursive CTEs can also traverse a hierarchy upward.

Suppose you want to find all managers above David.

```sql
WITH RECURSIVE employee_ancestors AS (
    -- Anchor: Start with David
    SELECT
        id,
        name,
        manager_id,
        0 AS level
    FROM employees
    WHERE id = 4

    UNION ALL

    -- Recursive member: Find the current employee's manager
    SELECT
        manager.id,
        manager.name,
        manager.manager_id,
        ea.level + 1
    FROM employees manager
    INNER JOIN employee_ancestors ea
        ON manager.id = ea.manager_id
)
SELECT *
FROM employee_ancestors
ORDER BY level;
```

Expected result:

| name | level |
| --- | ---: |
| David | 0 |
| Bob | 1 |
| Alice | 2 |

The recursive member follows `manager_id` instead of finding employees who reference the current row.

This is the difference between:

* Descendant traversal: Find children of the current row.
* Ancestor traversal: Find the parent of the current row.

# 🗁 Recursive CTEs with Aggregation

A recursive CTE can generate hierarchical results that are later aggregated.

Suppose you want to count all employees under each manager, including indirect reports.

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id AS manager_id,
        id AS employee_id
    FROM employees

    UNION ALL

    SELECT
        eh.manager_id,
        e.id AS employee_id
    FROM employee_hierarchy eh
    INNER JOIN employees e
        ON e.manager_id = eh.employee_id
)
SELECT
    manager_id,
    COUNT(*) - 1 AS subordinate_count
FROM employee_hierarchy
GROUP BY manager_id
ORDER BY manager_id;
```

The anchor includes each employee as their own starting point.

The recursive member finds descendants beneath each starting employee.

`COUNT(*) - 1` excludes the employee themselves.

This produces the number of direct and indirect subordinates for each employee.

# 🗁 Recursive CTEs with Multiple Anchor Rows

A recursive CTE can begin from multiple rows.

For example, retrieve the entire hierarchy starting from every top-level manager:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id,
        0 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id,
        eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
SELECT *
FROM employee_hierarchy
ORDER BY level, id;
```

Every employee without a manager becomes a root.

The recursive member then discovers their descendants.

This is useful for databases containing multiple independent hierarchies.

# 🗁 UNION ALL vs UNION in Recursive CTEs

Recursive CTEs commonly use `UNION ALL`.

However, `UNION` can also be used.

**UNION ALL**

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
    WHERE number < 5
)
SELECT *
FROM numbers;
```

`UNION ALL` preserves all generated rows, including duplicates.

**UNION**

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION

    SELECT number + 1
    FROM numbers
    WHERE number < 5
)
SELECT *
FROM numbers;
```

`UNION` removes duplicate complete rows.

Comparison:

| Feature | UNION ALL | UNION |
| --- | --- | --- |
| Removes duplicates | No | Yes |
| Duplicate handling | Preserves rows | Removes duplicate rows |
| Processing overhead | Usually lower | Usually higher |
| Common recursive use | Most recursive traversal | Queries requiring deduplication |

Important: `UNION` is not a universal cycle-prevention mechanism.

If each recursive iteration produces a different row because of a changing depth or path column, duplicate elimination may not stop an infinite traversal.

# 🗁 Understanding Recursive Evaluation in PostgreSQL

PostgreSQL evaluates recursive CTEs iteratively.

Conceptually, it uses two working sets:

* Working table: Contains rows generated in the current iteration.
* Intermediate table: Collects rows generated for the next iteration.

The process is:

* Evaluate the anchor query.
* Store its rows as the initial working set.
* Evaluate the recursive member using the current working set.
* Store newly generated rows in the intermediate set.
* Replace the working set with the intermediate set.
* Repeat until the recursive member produces no rows.

Conceptual example:

```text
Anchor: 1

Iteration 1:
Working set: 1
Generate: 2

Iteration 2:
Working set: 2
Generate: 3

Iteration 3:
Working set: 3
Generate: 4

Iteration 4:
Working set: 4
Generate: 5

Iteration 5:
Working set: 5
Generate: No rows

Stop
```

Although the query is written recursively, PostgreSQL evaluates it using an iterative process rather than ordinary function-call recursion.

# 🗁 Preventing Infinite Recursion

A recursive CTE must have a termination strategy.

Consider this incorrect query:

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
)
SELECT *
FROM numbers;
```

There is no termination condition.

The query keeps generating additional numbers.

Always establish a valid stopping condition when recursion should be finite.

Example:

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
    WHERE number < 100
)
SELECT *
FROM numbers;
```

Other ways to control recursive traversal include:

* Tracking visited nodes.
* Detecting repeated identifiers.
* Limiting maximum depth.
* Restricting traversal to valid relationships.
* Using PostgreSQL's cycle-detection syntax.

# 🗁 Detecting Cycles with CYCLE

Hierarchical and graph data can contain cycles.

For example:

```text
Alice -> Bob
Bob -> Charlie
Charlie -> Alice
```

Following these relationships indefinitely would produce repeated traversal.

PostgreSQL supports the `CYCLE` clause for recursive CTEs.

Example:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id
    FROM employees
    WHERE id = 1

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
CYCLE id SET is_cycle USING traversal_path
SELECT
    id,
    name,
    manager_id,
    is_cycle,
    traversal_path
FROM employee_hierarchy;
```

PostgreSQL automatically tracks whether an identifier has already appeared in the current traversal path.

* `CYCLE id` identifies the column used for cycle detection.
* `SET is_cycle` creates a Boolean cycle marker.
* `USING traversal_path` creates a path-tracking column.

When a cycle is detected, the row is marked as a cycle and is not expanded further by the recursive process.

This feature is particularly useful for hierarchical and graph queries where data integrity cannot be assumed.

# 🗁 Manual Cycle Detection

You can also detect cycles using an explicitly maintained path.

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id,
        ARRAY[id] AS visited_ids,
        FALSE AS is_cycle
    FROM employees
    WHERE id = 1

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id,
        eh.visited_ids || e.id,
        e.id = ANY(eh.visited_ids)
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
    WHERE NOT eh.is_cycle
)
SELECT *
FROM employee_hierarchy;
```

Explanation:

* `ARRAY[id]` creates an array containing the starting employee ID.
* `visited_ids || e.id` appends the next employee ID.
* `e.id = ANY(eh.visited_ids)` checks whether the employee has already been visited.
* `WHERE NOT eh.is_cycle` prevents further expansion of a cycle-marked row.

This approach gives explicit control over visited identifiers.

# 🗁 Controlling Recursion Depth

Sometimes you need to limit how many hierarchy levels are retrieved.

Example: Retrieve no more than three levels below Alice.

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id,
        0 AS level
    FROM employees
    WHERE id = 1

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id,
        eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
    WHERE eh.level < 3
)
SELECT *
FROM employee_hierarchy
ORDER BY level, id;
```

The recursive condition:

```sql
WHERE eh.level < 3
```

prevents traversal beyond the specified depth.

Depth limits are useful for:

* Organizational reports.
* Nested categories.
* Comment threads.
* Folder structures.
* Large hierarchical datasets.

# 🗁 SEARCH Ordering in Recursive CTEs

PostgreSQL supports the `SEARCH` clause for generating ordering information during recursive traversal.

Two common modes are:

* `DEPTH FIRST`
* `BREADTH FIRST`

Example:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
SEARCH DEPTH FIRST BY id SET traversal_order
SELECT
    id,
    name,
    manager_id
FROM employee_hierarchy
ORDER BY traversal_order;
```

`SEARCH DEPTH FIRST` creates a sort column representing depth-first traversal order.

For breadth-first ordering:

```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
SEARCH BREADTH FIRST BY id SET traversal_order
SELECT
    id,
    name,
    manager_id
FROM employee_hierarchy
ORDER BY traversal_order;
```

The generated ordering column should be used explicitly in the final ORDER BY.

The `SEARCH` clause controls how results can be ordered; it should not be treated as a guarantee about the physical order in which PostgreSQL executes recursive iterations.

# 🗁 Tree Traversal vs Graph Traversal

A tree is a hierarchical structure where each node has at most one parent.

A graph can contain:

* Multiple incoming relationships.
* Multiple outgoing relationships.
* Cycles.
* Shared nodes.
* Multiple paths to the same node.

Recursive CTEs can traverse both structures.

For a tree:

```text
        A
       / \
      B   C
     / \
    D   E
```

For a graph:

```text
    A ---- B
    |      |
    C ---- D
```

Graph traversal requires more careful cycle detection and duplicate handling because a node can be reachable through multiple paths.

A basic graph schema might look like:

```sql
CREATE TABLE graph_nodes (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE graph_edges (
    source_id BIGINT REFERENCES graph_nodes(id),
    target_id BIGINT REFERENCES graph_nodes(id),
    PRIMARY KEY (source_id, target_id)
);
```

Find all nodes reachable from node 1:

```sql
WITH RECURSIVE reachable_nodes AS (
    SELECT
        id,
        name,
        ARRAY[id] AS path
    FROM graph_nodes
    WHERE id = 1

    UNION ALL

    SELECT
        target.id,
        target.name,
        rn.path || target.id
    FROM reachable_nodes rn
    INNER JOIN graph_edges edge
        ON edge.source_id = rn.id
    INNER JOIN graph_nodes target
        ON target.id = edge.target_id
    WHERE NOT target.id = ANY(rn.path)
)
SELECT *
FROM reachable_nodes;
```

The path prevents a node from being revisited within the same traversal path.

A node may still appear more than once if it is reachable through different paths. If the requirement is to return each reachable node only once, additional deduplication or a different traversal strategy may be appropriate.

# 🗁 Recursive CTE Performance

Recursive queries can become expensive when they traverse large hierarchies or graphs.

Consider these practices:

**Index relationship columns**

For employee hierarchies:

```sql
CREATE INDEX idx_employees_manager_id
ON employees(manager_id);
```

This helps find employees reporting to a particular manager.

For graph traversal:

```sql
CREATE INDEX idx_graph_edges_source_id
ON graph_edges(source_id);
```

This helps find outgoing edges from a node.

**Restrict the anchor query**

Start from the smallest relevant set of root records.

Avoid traversing an entire hierarchy when only one branch is required.

**Limit traversal depth when appropriate**

Use a level column and a maximum-depth condition.

**Prevent cycles**

Use CYCLE or explicit path tracking when the data may contain cyclic relationships.

**Avoid unnecessarily large path values**

Path arrays and concatenated strings grow with traversal depth. Use them only when needed.

**Inspect execution plans**

```sql
EXPLAIN ANALYZE
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        id,
        name,
        manager_id,
        0 AS level
    FROM employees
    WHERE id = 1

    UNION ALL

    SELECT
        e.id,
        e.name,
        e.manager_id,
        eh.level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.id
)
SELECT *
FROM employee_hierarchy;
```

Review:

* Recursive Union operations.
* Index scans and sequential scans.
* Actual row counts.
* Number of loops.
* Execution time.
* Memory and temporary-file activity when using more detailed execution statistics.

# 🗁 Common Mistakes

**Forgetting WITH RECURSIVE**

A recursive CTE must use the RECURSIVE keyword.

**Missing the anchor member**

Every recursive CTE needs an initial result set.

**Incorrect column types**

Anchor and recursive members must return compatible columns.

For example, use explicit casts when initializing a text path:

```sql
SELECT name::text AS path
```

**Missing the termination condition**

An unbounded recursive query can continue generating rows indefinitely.

**Confusing parent and child relationships**

For descendants, match the child foreign key against the current parent ID.

For ancestors, match the parent ID against the current row's parent reference.

**Assuming UNION automatically prevents cycles**

UNION removes duplicate complete rows, but changing depth or path values can still produce new rows indefinitely.

**Ignoring multiple paths in graphs**

The same node can be reached through different paths.

Decide whether your application needs every path or each unique node.

**Assuming recursive result order**

Always use an explicit ORDER BY or SEARCH-generated ordering column when output order matters.

**Ignoring indexing**

Large recursive traversals can repeatedly search relationship columns. Appropriate indexes can significantly improve performance.

# 🗁 Practical Exercises

Use the employee hierarchy table.

**Basic recursion**

* Generate numbers from 1 to 100.
* Generate numbers from 100 down to 1.
* Generate dates for an entire month.
* Generate multiples of 7 up to 140.

**Employee hierarchy**

* Retrieve Alice and all descendants.
* Retrieve Alice's direct reports only.
* Retrieve all descendants of Bob.
* Find all managers above David.
* Display each employee's hierarchy level.
* Generate complete paths from the root.
* Retrieve the top three levels of the organization.
* Count direct reports for each employee.
* Count all direct and indirect reports for each employee.

**Cycle detection**

* Create a test hierarchy containing a cycle.
* Traverse the hierarchy using CYCLE.
* Identify cycle-marked rows.
* Implement manual cycle detection using arrays.
* Compare the two approaches.

**Graph traversal**

* Create graph_nodes and graph_edges.
* Connect several nodes.
* Find all nodes reachable from a starting node.
* Find nodes reachable through multiple paths.
* Prevent repeated visits within a path.
* Compare path-based results with unique-node results.

**Performance**

* Create an index on manager_id.
* Compare recursive queries with and without the index.
* Inspect plans using EXPLAIN ANALYZE.
* Test a hierarchy with thousands of employees.
* Compare full traversal with depth-limited traversal.

# 🗁 Knowledge Check

* What is a recursive CTE?
* Which keyword enables recursion in PostgreSQL?
* What is an anchor member?
* What is a recursive member?
* Why are UNION ALL and UNION used?
* How does PostgreSQL evaluate recursive CTEs?
* What determines when recursion stops?
* How can recursive CTEs generate number sequences?
* How can they generate date sequences?
* How can a self-referencing foreign key represent a hierarchy?
* How do you retrieve descendants of a manager?
* How do you retrieve ancestors of an employee?
* How can a recursive CTE build a hierarchy path?
* What is the difference between tree traversal and graph traversal?
* Why is cycle detection important?
* How does PostgreSQL's CYCLE clause work?
* What does SEARCH DEPTH FIRST do?
* What does SEARCH BREADTH FIRST do?
* How can recursion depth be limited?
* Which indexes can improve recursive traversal?

# 🗁 Key Takeaways

* Recursive CTEs use `WITH RECURSIVE` to perform repeated query operations.
* A recursive CTE contains an anchor member and a recursive member.
* The anchor generates the initial result set.
* The recursive member uses previously generated rows to produce additional results.
* PostgreSQL evaluates recursive CTEs iteratively.
* Recursion stops when an iteration generates no additional rows.
* Recursive CTEs are useful for hierarchies, trees, graphs, and sequences.
* Self-referencing foreign keys are a common way to represent hierarchical relationships.
* Recursive queries can traverse downward to descendants or upward to ancestors.
* Path tracking helps display hierarchies and prevent repeated traversal.
* PostgreSQL supports CYCLE for cycle detection and SEARCH for ordering information.
* Depth limits and appropriate indexes help control recursive query cost.
* Explicit ordering is necessary when the final result order matters.

# 🗁 Further Reading

* [PostgreSQL Documentation — WITH Queries](https://www.postgresql.org/docs/current/queries-with.html)
* [PostgreSQL Documentation — Recursive Queries](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-RECURSIVE)
* [PostgreSQL Documentation — SEARCH and CYCLE](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-SEARCH)
* [PostgreSQL Documentation — Recursive Query Evaluation](https://www.postgresql.org/docs/current/queries-with.html#QUERIES-WITH-RECURSIVE-EVALUATION)
* [PostgreSQL Documentation — Set-Returning Functions](https://www.postgresql.org/docs/current/functions-srf.html)
