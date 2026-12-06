# Filtering Data with jq

Filtering is one of the most powerful features of `jq`. While data selection extracts specific properties or array elements, filtering determines which values should be retained based on conditions.

With jq, you can:

* Select objects that satisfy specific conditions.
* Filter arrays using comparison operators.
* Match strings and patterns.
* Check whether properties exist.
* Combine multiple conditions.
* Filter nested JSON structures.
* Exclude unwanted records.
* Process API responses based on business rules.

This guide focuses on filtering JSON data using jq expressions and predicates.

# 🗁 Understanding the `select()` Function

The `select()` function evaluates a condition and returns the input only when that condition is true.

Syntax:

```jq
select(CONDITION)
```

Example JSON:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "age": 28,
    "department": "Engineering",
    "active": true
  },
  {
    "id": 2,
    "name": "Bob",
    "age": 35,
    "department": "Marketing",
    "active": false
  },
  {
    "id": 3,
    "name": "Charlie",
    "age": 24,
    "department": "Engineering",
    "active": true
  },
  {
    "id": 4,
    "name": "David",
    "age": 30,
    "department": "IT",
    "active": true
  }
]
```

Save the document as `employees.json`.

Select employees whose age is greater than 25:

```bash
jq '.[] | select(.age > 25)' employees.json
```

Select active employees:

```bash
jq '.[] | select(.active == true)' employees.json
```

The `select()` function can be used with arrays, streams, and other jq expressions.

# 🗁 Filtering with Comparison Operators

Comparison operators allow you to evaluate relationships between values.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal to | `.age == 30` |
| `!=` | Not equal to | `.department != "IT"` |
| `>` | Greater than | `.age > 25` |
| `<` | Less than | `.age < 30` |
| `>=` | Greater than or equal to | `.age >= 30` |
| `<=` | Less than or equal to | `.age <= 30` |

Select employees older than 25:

```bash
jq '.[] | select(.age > 25)' employees.json
```

Select employees younger than 30:

```bash
jq '.[] | select(.age < 30)' employees.json
```

Select employees aged 30 or older:

```bash
jq '.[] | select(.age >= 30)' employees.json
```

Select employees whose department is not Engineering:

```bash
jq '.[] | select(.department != "Engineering")' employees.json
```

# 🗁 Filtering with Equality

Use `==` to match an exact value.

Select employees from Engineering:

```bash
jq '.[] | select(.department == "Engineering")' employees.json
```

Select employees named Alice:

```bash
jq '.[] | select(.name == "Alice")' employees.json
```

Select inactive employees:

```bash
jq '.[] | select(.active == false)' employees.json
```

Boolean values do not require explicit equality comparisons.

These expressions are equivalent for ordinary Boolean fields:

```bash
jq '.[] | select(.active == true)' employees.json
jq '.[] | select(.active)' employees.json
```

For false values:

```bash
jq '.[] | select(.active == false)' employees.json
jq '.[] | select(.active | not)' employees.json
```

# 🗁 Combining Conditions with Logical Operators

jq supports logical operators for combining multiple conditions.

| Operator | Meaning |
|---|---|
| `and` | Both conditions must be true |
| `or` | At least one condition must be true |
| `not` | Negates a condition |

Select active employees older than 25:

```bash
jq '.[] | select(.active and .age > 25)' employees.json
```

Select employees from Engineering or IT:

```bash
jq '.[] | select(.department == "Engineering" or .department == "IT")' employees.json
```

Select employees who are not active:

```bash
jq '.[] | select(.active | not)' employees.json
```

Combine multiple conditions:

```bash
jq '.[] |
  select(
    .active == true and
    .age >= 25 and
    .department == "Engineering"
  )' employees.json
```

Use parentheses when a condition contains several logical operators and grouping needs to be explicit.

```bash
jq '.[] |
  select(
    (.department == "Engineering" or .department == "IT")
    and .active
  )' employees.json
```

# 🗁 Filtering with the `IN` Function

The `IN` function checks whether a value exists among a set of values.

Example:

```bash
jq '.[] |
  select(
    .department |
    IN("Engineering", "IT")
  )' employees.json
```

Another approach uses an array and `index()`:

```bash
jq '.[] |
  select(
    ["Engineering", "IT"] |
    index(.department) != null
  )' employees.json
```

The second expression has a scope problem: inside the pipe, `.` refers to the array of departments, not the employee object. Use a variable to preserve the employee:

```bash
jq '.[] as $employee |
  select(
    ["Engineering", "IT"] |
    index($employee.department) != null
  )' employees.json
```

A concise alternative is:

```bash
jq '.[] |
  select(.department == "Engineering" or .department == "IT")' employees.json
```

# 🗁 Filtering with String Matching

jq provides several functions for matching strings.

**Using `contains()`**

Check whether a string contains a substring:

```bash
jq '.[] | select(.name | contains("Ali"))' employees.json
```

This matches names containing `Ali`.

**Using `startswith()`**

Check whether a string begins with a specific value:

```bash
jq '.[] | select(.name | startswith("A"))' employees.json
```

**Using `endswith()`**

Check whether a string ends with a specific value:

```bash
jq '.[] | select(.name | endswith("e"))' employees.json
```

**Using `test()`**

Check whether a string matches a regular expression:

```bash
jq '.[] | select(.name | test("^A"))' employees.json
```

Match names ending in `e`:

```bash
jq '.[] | select(.name | test("e$"))' employees.json
```

Perform case-insensitive matching:

```bash
jq '.[] | select(.name | test("alice"; "i"))' employees.json
```

# 🗁 Filtering with Regular Expressions

The `test()` function supports regular expressions and is useful for more advanced string matching.

Match names containing only alphabetic characters:

```bash
jq '.[] | select(.name | test("^[A-Za-z]+$"))' employees.json
```

Match names beginning with A, B, or C:

```bash
jq '.[] | select(.name | test("^[ABC]"))' employees.json
```

Match names containing a sequence of digits:

```bash
jq '.[] | select(.name | test("[0-9]+"))' employees.json
```

Match a department containing `Eng` or `IT`:

```bash
jq '.[] |
  select(.department | test("Eng|IT"))' employees.json
```

Use the `i` flag for case-insensitive matching:

```bash
jq '.[] |
  select(.department | test("engineering"; "i"))' employees.json
```

# 🗁 Filtering by Property Existence

JSON objects do not always contain the same properties.

Use `has()` to check whether an object contains a specific key.

```bash
jq '.[] | select(has("age"))' employees.json
```

Check for the `department` property:

```bash
jq '.[] | select(has("department"))' employees.json
```

Check for a property that may be absent:

```bash
jq '.[] | select(has("email"))' employees.json
```

You can also use `keys` or `keys_unsorted` to inspect available object properties.

```bash
jq '.[] | keys' employees.json
```

# 🗁 Filtering Null and Missing Values

A JSON property may contain `null`, or the property may not exist.

These are different situations:

```json
{
  "id": 1,
  "email": null
}
```

```json
{
  "id": 2
}
```

Select objects where email is not null:

```bash
jq '.[] | select(.email != null)' employees.json
```

Select objects where email is null or missing:

```bash
jq '.[] | select(.email == null)' employees.json
```

Select objects where the email property exists and is not null:

```bash
jq '.[] |
  select(has("email") and .email != null)' employees.json
```

Use `has()` when the distinction between a missing property and an explicitly null property matters.

# 🗁 Filtering Empty Arrays and Objects

jq can determine whether an array or object contains data.

Consider:

```json
[
  {
    "id": 1,
    "skills": ["JavaScript", "Python"]
  },
  {
    "id": 2,
    "skills": []
  },
  {
    "id": 3,
    "skills": ["Docker"]
  }
]
```

Select employees with at least one skill:

```bash
jq '.[] | select(.skills | length > 0)' employees.json
```

Select employees with no skills:

```bash
jq '.[] | select(.skills | length == 0)' employees.json
```

Select non-empty objects:

```bash
jq '.[] | select(.profile | length > 0)' employees.json
```

# 🗁 Filtering by Array Membership

The `index()` function returns the first index of a matching value, or `null` if no match exists.

Example JSON:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "skills": ["JavaScript", "Python"]
  },
  {
    "id": 2,
    "name": "Bob",
    "skills": ["PHP", "Laravel"]
  },
  {
    "id": 3,
    "name": "Charlie",
    "skills": ["Python", "Docker"]
  }
]
```

Select employees who know Python:

```bash
jq '.[] | select(.skills | index("Python") != null)' employees.json
```

Select employees who know Docker:

```bash
jq '.[] | select(.skills | index("Docker") != null)' employees.json
```

Select employees who do not know PHP:

```bash
jq '.[] | select(.skills | index("PHP") == null)' employees.json
```

# 🗁 Filtering Nested Arrays

Nested arrays are common in API responses and application data.

Example:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "projects": [
      {
        "name": "Website",
        "status": "completed"
      },
      {
        "name": "API",
        "status": "in-progress"
      }
    ]
  },
  {
    "id": 2,
    "name": "Bob",
    "projects": [
      {
        "name": "Mobile App",
        "status": "completed"
      }
    ]
  },
  {
    "id": 3,
    "name": "Charlie",
    "projects": []
  }
]
```

Select employees who have at least one project:

```bash
jq '.[] | select(.projects | length > 0)' employees.json
```

Select employees with a completed project:

```bash
jq '.[] |
  select(
    any(.projects[]; .status == "completed")
  )' employees.json
```

Select employees with an in-progress project:

```bash
jq '.[] |
  select(
    any(.projects[]; .status == "in-progress")
  )' employees.json
```

Select employees whose projects are all completed:

```bash
jq '.[] |
  select(
    all(.projects[]; .status == "completed")
  )' employees.json
```

Important: `all()` returns true for an empty input stream. If at least one project must exist, combine it with a length check:

```bash
jq '.[] |
  select(
    (.projects | length > 0) and
    all(.projects[]; .status == "completed")
  )' employees.json
```

# 🗁 Using `any()` and `all()`

The `any()` and `all()` functions evaluate conditions across arrays or streams.

**Using `any()`**

Returns true when at least one value satisfies the condition.

```bash
jq 'any(.[]; .active == true)' employees.json
```

For each employee, check whether any project is completed:

```bash
jq '.[] |
  select(any(.projects[]; .status == "completed"))' employees.json
```

**Using `all()`**

Returns true when every value satisfies the condition.

```bash
jq 'all(.[]; .active == true)' employees.json
```

Check whether every project is completed:

```bash
jq '.[] |
  select(all(.projects[]; .status == "completed"))' employees.json
```

The empty-stream behavior is important:

* `any(empty)` returns `false`.
* `all(empty)` returns `true`.

Account for this when processing potentially empty arrays.

# 🗁 Filtering by Data Type

Use `type` to inspect the JSON type of a value.

```bash
jq '.[] | select(.age | type == "number")' employees.json
```

Select records whose name is a string:

```bash
jq '.[] | select(.name | type == "string")' employees.json
```

Select records where active is Boolean:

```bash
jq '.[] | select(.active | type == "boolean")' employees.json
```

Select records where skills is an array:

```bash
jq '.[] | select(.skills | type == "array")' employees.json
```

Common JSON types returned by jq:

| JSON value | jq `type` result |
|---|---|
| `"Alice"` | `"string"` |
| `28` | `"number"` |
| `true` | `"boolean"` |
| `null` | `"null"` |
| `[]` | `"array"` |
| `{}` | `"object"` |

# 🗁 Filtering with Variables

Variables make complex filters easier to read and maintain.

Use `as` to bind the current input to a variable.

```bash
jq '.[] as $employee |
  select($employee.age > 25) |
  $employee.name' employees.json
```

Select employees from Engineering and return their names:

```bash
jq '.[] as $employee |
  select($employee.department == "Engineering") |
  $employee.name' employees.json
```

Variables are particularly useful when a pipeline changes the current input and you still need access to the original object.

# 🗁 Filtering with `map()`

The `map()` function applies a filter to every element of an array and collects the results into a new array.

Select active employees using `map()`:

```bash
jq 'map(select(.active == true))' employees.json
```

Select Engineering employees:

```bash
jq 'map(select(.department == "Engineering"))' employees.json
```

Select employees older than 25 and return only their names:

```bash
jq 'map(select(.age > 25) | .name)' employees.json
```

Difference between `map()` and direct iteration:

```bash
jq '.[] | select(.active)' employees.json
```

This emits matching objects as separate results.

```bash
jq 'map(select(.active))' employees.json
```

This returns one array containing the matching objects.

# 🗁 Filtering with `map_values()`

`map_values()` applies a filter to the values of an object or array without changing its keys.

Example:

```json
{
  "employee1": {
    "name": "Alice",
    "active": true
  },
  "employee2": {
    "name": "Bob",
    "active": false
  }
}
```

Filter the object values:

```bash
jq 'map_values(select(.active == true))' employees.json
```

Unlike `map()`, which operates on array elements and produces an array, `map_values()` operates on the values of an object or array while preserving the container structure. For object entries whose filter produces no result, the corresponding value is omitted.

# 🗁 Filtering API Responses

API responses commonly include metadata and nested collections.

Example:

```json
{
  "status": "success",
  "data": {
    "users": [
      {
        "id": 1,
        "name": "Alice",
        "role": "admin",
        "active": true
      },
      {
        "id": 2,
        "name": "Bob",
        "role": "user",
        "active": false
      },
      {
        "id": 3,
        "name": "Charlie",
        "role": "admin",
        "active": true
      }
    ],
    "total": 3
  }
}
```

Save it as `api-response.json`.

Select active users:

```bash
jq '.data.users[] | select(.active)' api-response.json
```

Select administrators:

```bash
jq '.data.users[] | select(.role == "admin")' api-response.json
```

Select active administrators:

```bash
jq '.data.users[] |
  select(.active and .role == "admin")' api-response.json
```

Return only the names of active administrators:

```bash
jq '.data.users[] |
  select(.active and .role == "admin") |
  .name' api-response.json
```

Create an array of matching users:

```bash
jq '[.data.users[] |
  select(.active and .role == "admin")]' api-response.json
```

# 🗁 Filtering Data from cURL Requests

You can combine cURL and jq to filter live API responses.

Retrieve active users:

```bash
curl -s https://api.example.com/users |
jq '.[] | select(.active == true)'
```

Retrieve products with a price greater than 1000:

```bash
curl -s https://api.example.com/products |
jq '.[] | select(.price > 1000)'
```

Retrieve successful transactions:

```bash
curl -s https://api.example.com/transactions |
jq '.[] | select(.status == "success")'
```

Filter API responses and extract specific properties:

```bash
curl -s https://api.example.com/users |
jq '.[] |
  select(.active) |
  {
    id,
    name,
    email
  }'
```

For production scripts, check the HTTP status and handle API errors separately rather than assuming every response contains the expected JSON structure.

# 🗁 Filtering with Environment Variables

Use `--arg` to pass shell variables safely into jq.

Example:

```bash
DEPARTMENT="Engineering"

jq --arg department "$DEPARTMENT" \
  '.[] | select(.department == $department)' \
  employees.json
```

Use a numeric threshold with `--argjson`:

```bash
MIN_AGE=25

jq --argjson age "$MIN_AGE" \
  '.[] | select(.age >= $age)' \
  employees.json
```

Use multiple parameters:

```bash
DEPARTMENT="Engineering"
MIN_AGE=25

jq \
  --arg department "$DEPARTMENT" \
  --argjson age "$MIN_AGE" \
  '.[] |
   select(
     .department == $department and
     .age >= $age
   )' employees.json
```

# 🗁 Filtering with `empty`

The `empty` filter produces no output.

It is useful for explicitly excluding values from a stream.

Example:

```bash
jq '.[] |
  if .active then . else empty end' employees.json
```

This returns only active employees.

The same result can be achieved more concisely:

```bash
jq '.[] | select(.active)' employees.json
```

Use `empty` when building more complex conditional pipelines.

# 🗁 Filtering with Conditional Expressions

jq supports `if`, `then`, and `else` expressions.

Syntax:

```jq
if CONDITION then VALUE else OTHER_VALUE end
```

Example:

```bash
jq '.[] |
  if .age >= 30 then .name else empty end' employees.json
```

Return a label based on employee age:

```bash
jq '.[] |
  {
    name,
    age,
    category: (
      if .age >= 30 then "Senior"
      elif .age >= 25 then "Mid-level"
      else "Junior"
      end
    )
  }' employees.json
```

Unlike `select()`, conditional expressions can transform values as well as exclude them.

# 🗁 Filtering and Sorting Together

Filtering can be combined with `sort_by()`.

Select active employees and sort by age:

```bash
jq '[.[] |
  select(.active)] |
  sort_by(.age)' employees.json
```

Sort in descending order:

```bash
jq '[.[] |
  select(.active)] |
  sort_by(.age) |
  reverse' employees.json
```

Select Engineering employees and sort by name:

```bash
jq '[.[] |
  select(.department == "Engineering")] |
  sort_by(.name)' employees.json
```

The array construction ensures the filtered results are collected before sorting.

# 🗁 Filtering and Counting Together

Use `length` to count the results of a filter.

Count active employees:

```bash
jq '[.[] | select(.active)] | length' employees.json
```

Count Engineering employees:

```bash
jq '[.[] |
  select(.department == "Engineering")] |
  length' employees.json
```

Count employees older than 25:

```bash
jq '[.[] |
  select(.age > 25)] |
  length' employees.json
```

Count employees with at least one skill:

```bash
jq '[.[] |
  select(.skills | length > 0)] |
  length' employees.json
```

# 🗁 Filtering Workflow

The following diagram illustrates a typical jq filtering workflow.

```mermaid
flowchart TD
    A["JSON Input"] --> B["Select Array or Object"]
    B --> C["Evaluate Condition"]
    C --> D{"Condition True?"}
    D -->|Yes| E["Keep Matching Value"]
    D -->|No| F["Discard Value"]
    E --> G["Transform or Extract Fields"]
    F --> H["Next Input Value"]
    G --> H
    H --> I{"More Values?"}
    I -->|Yes| C
    I -->|No| J["Output Results"]
```

# 🗁 Common Filtering Patterns

| Requirement | jq expression |
|---|---|
| Active records | `.[] \| select(.active)` |
| Inactive records | `.[] \| select(.active == false)` |
| Age greater than 25 | `.[] \| select(.age > 25)` |
| Exact department | `.[] \| select(.department == "IT")` |
| Multiple departments | `.[] \| select(.department == "IT" or .department == "HR")` |
| Non-null email | `.[] \| select(.email != null)` |
| Existing property | `.[] \| select(has("email"))` |
| String contains text | `.[] \| select(.name \| contains("Ali"))` |
| String starts with A | `.[] \| select(.name \| startswith("A"))` |
| Array contains value | `.[] \| select(.skills \| index("Python") != null)` |
| Array is not empty | `.[] \| select(.skills \| length > 0)` |
| Nested array has a match | `.[] \| select(any(.projects[]; .status == "completed"))` |
| Count matching records | `[.[] \| select(.active)] \| length` |

# 🗁 Common Mistakes

**Forgetting `select()`**

Incorrect:

```bash
jq '.[] | .age > 25' employees.json
```

This produces Boolean results rather than filtering employee objects.

Correct:

```bash
jq '.[] | select(.age > 25)' employees.json
```

**Using assignment instead of comparison**

Incorrect:

```bash
jq '.[] | select(.active = true)' employees.json
```

Correct:

```bash
jq '.[] | select(.active == true)' employees.json
```

**Confusing `and` with `or`**

This condition:

```bash
jq '.[] |
  select(.age > 25 and .active)' employees.json
```

requires both conditions to be true.

This condition:

```bash
jq '.[] |
  select(.age > 25 or .active)' employees.json
```

requires at least one condition to be true.

**Filtering an object as if it were an array**

Incorrect:

```bash
jq '.[] | select(.age > 25)' user.json
```

If `user.json` contains one object rather than an array, `.[]` iterates over its property values.

Correct:

```bash
jq 'select(.age > 25)' user.json
```

**Assuming a missing property is always safe**

A missing property generally evaluates to `null`, but applying an operation to an incompatible value can still produce an error.

For example, calling `length` on an unexpected number may fail.

Use appropriate type checks when input structures are inconsistent:

```bash
jq '.[] |
  select(
    (.skills | type) == "array" and
    (.skills | length > 0)
  )' employees.json
```

**Forgetting empty-array behavior with `all()`**

This expression:

```bash
jq '.[] |
  select(all(.projects[]; .status == "completed"))' employees.json
```

also matches objects whose `projects` array is empty.

Require at least one project when that is the intended rule:

```bash
jq '.[] |
  select(
    (.projects | length > 0) and
    all(.projects[]; .status == "completed")
  )' employees.json
```

# 🗁 Best Practices

* Use `select()` for straightforward filtering.
* Use comparison operators that match the actual JSON data types.
* Group complex logical expressions with parentheses.
* Use `has()` when property existence matters.
* Distinguish missing properties from explicit `null` values.
* Validate data types before applying operations to unpredictable API responses.
* Use `any()` and `all()` for conditions involving nested arrays.
* Use `map(select(...))` when the output must remain an array.
* Use `--arg` and `--argjson` for dynamic values supplied by shell scripts.
* Avoid unnecessary transformations before filtering large datasets.
* Test empty arrays, null values, missing properties, and unexpected types.
* Keep filters readable by splitting complex expressions across multiple lines.

# 🗁 Practical Exercises

**Exercise 1: Basic filtering**

Given:

```json
[
  {"id": 1, "name": "Alice", "age": 28, "active": true},
  {"id": 2, "name": "Bob", "age": 35, "active": false},
  {"id": 3, "name": "Charlie", "age": 24, "active": true},
  {"id": 4, "name": "David", "age": 31, "active": true}
]
```

Tasks:

* Select active employees.
* Select inactive employees.
* Select employees older than 30.
* Select employees younger than 25.
* Select employees aged between 25 and 35, inclusive.

**Exercise 2: Multiple conditions**

Given the same employee data:

* Select active employees older than 25.
* Select employees named Alice or David.
* Select employees who are active or older than 30.
* Select employees who are active and younger than 30.

**Exercise 3: String filtering**

Given:

```json
[
  {"name": "Alice Johnson", "email": "alice@example.com"},
  {"name": "Bob Smith", "email": "bob@example.com"},
  {"name": "Charlie Brown", "email": "charlie@example.com"},
  {"name": "David Wilson", "email": "david@test.com"}
]
```

Tasks:

* Find names containing `Alice`.
* Find names starting with `C`.
* Find names ending with `Smith`.
* Find email addresses containing `example.com`.
* Perform case-insensitive matching for `alice`.

**Exercise 4: Property validation**

Given:

```json
[
  {"id": 1, "name": "Alice", "email": "alice@example.com"},
  {"id": 2, "name": "Bob", "email": null},
  {"id": 3, "name": "Charlie"},
  {"id": 4, "name": "David", "email": "david@example.com"}
]
```

Tasks:

* Select records containing an email property.
* Select records where email is not null.
* Select records where email is null or missing.
* Select records containing both `name` and `email`.

**Exercise 5: Nested array filtering**

Given:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "projects": [
      {"name": "Website", "status": "completed"},
      {"name": "API", "status": "in-progress"}
    ]
  },
  {
    "id": 2,
    "name": "Bob",
    "projects": [
      {"name": "Mobile App", "status": "completed"}
    ]
  },
  {
    "id": 3,
    "name": "Charlie",
    "projects": []
  }
]
```

Tasks:

* Find employees with at least one project.
* Find employees with a completed project.
* Find employees with an in-progress project.
* Find employees whose projects are all completed.
* Find employees with no projects.

**Exercise 6: API filtering**

Given:

```json
{
  "success": true,
  "data": {
    "products": [
      {"id": 1, "name": "Laptop", "price": 75000, "available": true},
      {"id": 2, "name": "Keyboard", "price": 1500, "available": true},
      {"id": 3, "name": "Mouse", "price": 800, "available": false},
      {"id": 4, "name": "Monitor", "price": 18000, "available": true}
    ]
  }
}
```

Tasks:

* Select available products.
* Select products costing more than 10000.
* Select available products costing less than 20000.
* Create an array containing available products.
* Count products costing more than 1000.
* Return only the names of available products.

# 🗁 Summary

Filtering allows jq to process JSON data according to specific conditions.

Important functions and operators include:

* `select()` for retaining matching values.
* `==`, `!=`, `>`, `<`, `>=`, and `<=` for comparisons.
* `and`, `or`, and `not` for logical conditions.
* `contains()`, `startswith()`, and `endswith()` for string matching.
* `test()` for regular-expression matching.
* `has()` for checking property existence.
* `index()` for checking array membership.
* `any()` and `all()` for evaluating collections.
* `type` for validating JSON data types.
* `map(select(...))` for filtering arrays while preserving array output.
* `empty` for producing no result.
* `if`, `then`, and `else` for conditional filtering and transformation.

These techniques make jq useful for extracting relevant records from configuration files, logs, datasets, and API responses.
