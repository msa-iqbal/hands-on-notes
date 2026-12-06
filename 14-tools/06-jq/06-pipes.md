# jq Pipes

In `jq`, the pipe operator (`|`) passes the output of one filter as the input to another filter. It is one of the most important features of jq because it allows complex JSON processing to be built from small, reusable operations.

A jq pipeline works similarly to a Unix shell pipeline, but it operates on JSON values rather than lines of text.

```bash
jq '.users | .[] | .name' users.json
```

This pipeline:

1. Selects the `users` property.
2. Iterates over each user.
3. Extracts the `name` property.

# 🗁 Understanding the Pipe Operator

The pipe operator connects two filters.

```jq
filter1 | filter2
```

The output produced by `filter1` becomes the input to `filter2`.

Example JSON:

```json
{
  "name": "Alice",
  "age": 28,
  "active": true
}
```

Extract the name:

```bash
jq '. | .name' user.json
```

Output:

```json
"Alice"
```

The identity filter (`.`) returns the entire input unchanged, so `. | .name` is equivalent to `.name`.

# 🗁 Chaining Multiple Filters

You can connect multiple filters to build a processing pipeline.

```bash
jq '.users | .[] | .name | ascii_upcase' users.json
```

Example input:

```json
{
  "users": [
    {
      "name": "Alice"
    },
    {
      "name": "Bob"
    }
  ]
}
```

Output:

```json
"ALICE"
"BOB"
```

Each filter receives the previous filter's output.

# 🗁 Processing Arrays with Pipes

Pipes are especially useful when working with arrays.

**Extract every array element:**

```bash
jq '.users | .[]' users.json
```

**Extract a property from every element:**

```bash
jq '.users | .[] | .email' users.json
```

**Transform every element:**

```bash
jq '.users | .[] | .name | ascii_upcase' users.json
```

**Select users and extract their names:**

```bash
jq '.users | .[] | select(.active == true) | .name' users.json
```

# 🗁 Combining Pipes with `map()`

The `map()` function applies a filter to every element of an array and collects the results into a new array.

Using iteration:

```bash
jq '.users | .[] | .name' users.json
```

Using `map()`:

```bash
jq '.users | map(.name)' users.json
```

The first expression produces a stream of individual names. The second produces one array containing all names.

**Transform values with `map()`:**

```bash
jq '.numbers | map(. * 2)' data.json
```

**Filter elements with `map(select())`:**

```bash
jq '.users | map(select(.active == true))' users.json
```

**Transform nested properties:**

```bash
jq '.users | map(.name |= ascii_upcase)' users.json
```

# 🗁 Combining Pipes with `select()`

The `select()` function filters values according to a condition.

Example:

```json
{
  "products": [
    {
      "name": "Laptop",
      "price": 1200,
      "available": true
    },
    {
      "name": "Mouse",
      "price": 25,
      "available": true
    },
    {
      "name": "Keyboard",
      "price": 80,
      "available": false
    }
  ]
}
```

**Select available products:**

```bash
jq '.products[] | select(.available == true)' products.json
```

**Select products above a price:**

```bash
jq '.products[] | select(.price > 100)' products.json
```

**Select and extract product names:**

```bash
jq '.products[] | select(.available) | .name' products.json
```

**Select, transform, and format:**

```bash
jq '.products[] | select(.available) | {product: .name, cost: .price}' products.json
```

# 🗁 Pipes with Object Construction

Pipes can transform existing objects into new structures.

Input:

```json
{
  "first_name": "Alice",
  "last_name": "Smith",
  "age": 28,
  "email": "alice@example.com"
}
```

**Create a new object:**

```bash
jq '. | {name: .first_name, surname: .last_name}' user.json
```

**Calculate a new property:**

```bash
jq '. | {name: .first_name, age: .age, next_year_age: (.age + 1)}' user.json
```

**Convert strings to uppercase:**

```bash
jq '. | {name: (.first_name | ascii_upcase), email: .email}' user.json
```

# 🗁 Parentheses and Filter Grouping

Parentheses control the evaluation of expressions and make complex pipelines easier to understand.

**Calculate a value:**

```bash
jq '.price | (. * 1.15)' product.json
```

**Calculate a nested expression:**

```bash
jq '.items | map({name: .name, total: (.price * .quantity)})' order.json
```

**Use a pipeline inside an object:**

```bash
jq '{uppercase_name: (.name | ascii_upcase)}' user.json
```

Parentheses are particularly useful when combining arithmetic, object construction, and multiple filters.

# 🗁 Understanding Multiple Outputs

A jq filter can produce multiple results. When a filter produces a stream, the next filter runs separately for each result.

Example:

```json
{
  "numbers": [10, 20, 30]
}
```

Command:

```bash
jq '.numbers[] | . * 2' numbers.json
```

Output:

```json
20
40
60
```

Each array element is processed independently.

By contrast:

```bash
jq '.numbers | map(. * 2)' numbers.json
```

Output:

```json
[
  20,
  40,
  60
]
```

The difference is important:

* `.[]` produces a stream of individual values.
* `map()` collects transformed values into an array.

# 🗁 Pipes with `reduce()`

The `reduce` function processes a stream and combines its values into a single result.

Example:

```json
{
  "numbers": [10, 20, 30, 40]
}
```

**Calculate the total:**

```bash
jq '.numbers | reduce .[] as $n (0; . + $n)' numbers.json
```

Output:

```json
100
```

**Calculate the product:**

```bash
jq '.numbers | reduce .[] as $n (1; . * $n)' numbers.json
```

Output:

```json
240000
```

**Build an object from an array:**

```bash
jq '.users | reduce .[] as $user ({}; .[$user.id] = $user.name)' users.json
```

The initial value is `{}`. Each user adds a property to the accumulated object.

# 🗁 Pipes with Variables

Variables make pipelines easier to read and maintain.

Use `as` to assign a value to a variable.

```bash
jq '.users[] as $user | $user.name' users.json
```

**Filter using a variable:**

```bash
jq '.users[] as $user | select($user.age >= 18) | $user.name' users.json
```

**Use a variable in object construction:**

```bash
jq '.users[] as $user | {
  name: $user.name,
  email: $user.email
}' users.json
```

**Store a calculated value:**

```bash
jq '.price as $price | {
  original: $price,
  discounted: ($price * 0.9)
}' product.json
```

Variables are useful when the same input value is needed multiple times.

# 🗁 Nested Pipelines

Nested JSON structures often require several connected filters.

Example input:

```json
{
  "departments": [
    {
      "name": "Engineering",
      "employees": [
        {
          "name": "Alice",
          "salary": 5000
        },
        {
          "name": "Bob",
          "salary": 6000
        }
      ]
    },
    {
      "name": "Marketing",
      "employees": [
        {
          "name": "Charlie",
          "salary": 4500
        }
      ]
    }
  ]
}
```

**Extract department names:**

```bash
jq '.departments[] | .name' company.json
```

**Extract all employee names:**

```bash
jq '.departments[] | .employees[] | .name' company.json
```

**Extract employees with salaries above 5000:**

```bash
jq '.departments[] | .employees[] | select(.salary > 5000)' company.json
```

**Include department information with each employee:**

```bash
jq '.departments[] as $department |
  $department.employees[] |
  {
    department: $department.name,
    employee: .name,
    salary: .salary
  }' company.json
```

# 🗁 Error Handling in Pipelines

A pipeline may encounter missing properties, null values, or incompatible data types.

**Provide a default value:**

```bash
jq '.user.name // "Unknown"' data.json
```

**Handle missing arrays:**

```bash
jq '(.users // []) | .[] | .name' data.json
```

**Handle null values:**

```bash
jq '.user.email // "No email available"' data.json
```

**Use optional object access:**

```bash
jq '.user?.profile?.name' data.json
```

The optional operator helps avoid errors when traversing missing or null intermediate values.

**Use `try` for recoverable errors:**

```bash
jq 'try (.user.age + 1) catch "Invalid age"' data.json
```

Error handling should be intentional. A fallback value should represent a meaningful default rather than silently hiding invalid data.

# 🗁 Real-World Pipeline Examples

**Extract active users from an API response:**

```bash
curl -s https://api.example.com/users |
jq '.users[] | select(.active == true) | .name'
```

**Get product names and prices:**

```bash
jq '.products[] | {name: .name, price: .price}' products.json
```

**Calculate total order value:**

```bash
jq '[.items[] | .price * .quantity] | add' order.json
```

**Extract unique email addresses:**

```bash
jq '[.users[].email] | unique' users.json
```

**Sort users by age:**

```bash
jq '.users | sort_by(.age)' users.json
```

**Find the most expensive product:**

```bash
jq '.products | max_by(.price)' products.json
```

**Create a compact API summary:**

```bash
jq '{
  total_users: (.users | length),
  active_users: ([.users[] | select(.active)] | length),
  names: [.users[].name]
}' users.json
```

**Process multiple JSON files:**

```bash
jq '.users[] | .name' data/*.json
```

When multiple files are provided, jq processes their JSON input values in sequence. Each file must contain valid JSON input.

# 🗁 Pipeline Execution Flow

The following diagram illustrates how a jq pipeline processes JSON data.

```mermaid
flowchart TD
    A["JSON Input"] --> B["Filter: Select Array"]
    B --> C["Filter: Iterate Elements"]
    C --> D["Filter: Select Matching Values"]
    D --> E["Filter: Extract Properties"]
    E --> F["Filter: Transform Values"]
    F --> G["JSON Output"]
```

# 🗁 Best Practices

* Break complex transformations into small, understandable filters.
* Use meaningful variable names with `as`.
* Use `map()` when the desired result is an array.
* Use `.[]` when individual stream outputs are appropriate.
* Use parentheses to clarify nested expressions.
* Handle missing properties with `//` when a meaningful default exists.
* Use `select()` to filter values before performing expensive transformations.
* Avoid repeating complex expressions unnecessarily.
* Test each pipeline stage independently when debugging.
* Use `jq -c` when compact JSON output is required.
* Use `jq -r` when extracting raw strings for shell scripts.
* Remember that a stream of results and an array containing results are different outputs.

# 🗁 Common Mistakes

**Mistake: Expecting `.[]` to return an array**

```bash
jq '.users[] | .name' users.json
```

This produces individual output values, not one array.

To produce an array:

```bash
jq '[.users[] | .name]' users.json
```

**Mistake: Using an invalid pipeline order**

```bash
jq '.name | .users[]' users.json
```

This attempts to access `users` on the value produced by `.name`.

Correct:

```bash
jq '.users[] | .name' users.json
```

**Mistake: Forgetting parentheses in calculations**

```bash
jq '.items | map(.price * .quantity)' order.json
```

This is valid for calculating each item's value. However, it does not calculate the grand total.

Correct:

```bash
jq '[.items[] | .price * .quantity] | add' order.json
```

**Mistake: Confusing `map()` with iteration**

```bash
jq '.users | map(.name)' users.json
```

This returns an array.

```bash
jq '.users[] | .name' users.json
```

This returns a stream of individual names.

# 🗁 Practical Exercises

Use the following JSON data:

```json
{
  "employees": [
    {
      "id": 1,
      "name": "Alice",
      "department": "Engineering",
      "salary": 6000,
      "active": true
    },
    {
      "id": 2,
      "name": "Bob",
      "department": "Marketing",
      "salary": 4500,
      "active": true
    },
    {
      "id": 3,
      "name": "Charlie",
      "department": "Engineering",
      "salary": 7000,
      "active": false
    },
    {
      "id": 4,
      "name": "David",
      "department": "Sales",
      "salary": 5000,
      "active": true
    }
  ]
}
```

Save it as `employees.json`.

**Beginner Exercises**

1. Extract all employee names.
2. Extract all employee salaries.
3. Select only active employees.
4. Extract names of Engineering employees.
5. Convert all employee names to uppercase.

**Intermediate Exercises**

1. Select employees earning more than 5000.
2. Return employee names and departments as new objects.
3. Calculate the total salary of all employees.
4. Return active employees as an array.
5. Sort employees by salary in descending order.

**Advanced Exercises**

 1. Calculate the average salary of active employees.
 2. Group employees by department.
 3. Create an object containing total employees, active employees, and inactive employees.
 4. Create a department-wise employee count.
 5. Build a new object indexed by employee ID.

# 🗁 Exercise Solutions

**1. Extract all employee names**

```bash
jq '.employees[].name' employees.json
```

**2. Extract all employee salaries**

```bash
jq '.employees[].salary' employees.json
```

**3. Select active employees**

```bash
jq '.employees[] | select(.active == true)' employees.json
```

**4. Extract Engineering employee names**

```bash
jq '.employees[] | select(.department == "Engineering") | .name' employees.json
```

**5. Convert names to uppercase**

```bash
jq '.employees[].name | ascii_upcase' employees.json
```

**6. Select employees earning more than 5000**

```bash
jq '.employees[] | select(.salary > 5000)' employees.json
```

**7. Return names and departments**

```bash
jq '.employees | map({name: .name, department: .department})' employees.json
```

**8. Calculate total salary**

```bash
jq '[.employees[].salary] | add' employees.json
```

**9. Return active employees as an array**

```bash
jq '[.employees[] | select(.active)]' employees.json
```

**10. Sort by salary in descending order**

```bash
jq '.employees | sort_by(.salary) | reverse' employees.json
```

**11. Calculate average active employee salary**

```bash
jq '[.employees[] | select(.active) | .salary] | add / length' employees.json
```

**12. Group employees by department**

```bash
jq '.employees | group_by(.department)' employees.json
```

**13. Create employee statistics**

```bash
jq '{
  total: (.employees | length),
  active: ([.employees[] | select(.active)] | length),
  inactive: ([.employees[] | select(.active == false)] | length)
}' employees.json
```

**14. Department-wise employee count**

```bash
jq '.employees | group_by(.department) |
  map({
    department: .[0].department,
    employee_count: length
  })' employees.json
```

**15. Build an object indexed by employee ID**

```bash
jq '.employees | INDEX(.id | tostring)' employees.json
```
