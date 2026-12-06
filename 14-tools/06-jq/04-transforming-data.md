# Transforming Data with jq

Data transformation is the process of converting JSON data from one structure or representation into another.

While selection extracts values and filtering identifies relevant records, transformation modifies, reshapes, combines, and generates new JSON output.

jq provides a powerful collection of operators and functions for transforming JSON data without writing a separate programming script.

With jq, you can:

* Rename object properties.
* Add, update, and remove properties.
* Transform strings and numbers.
* Convert arrays into objects and objects into arrays.
* Reshape nested JSON structures.
* Merge multiple objects.
* Generate calculated fields.
* Transform API responses into application-friendly formats.
* Normalize inconsistent JSON data.

# 🗁 Understanding jq Transformation

Consider the following JSON document:

```json
{
  "id": 101,
  "first_name": "Alice",
  "last_name": "Johnson",
  "age": 28,
  "salary": 50000,
  "department": "Engineering",
  "skills": ["JavaScript", "Python", "Docker"]
}
```

Save it as `employee.json`.

Original data:

```bash
jq '.' employee.json
```

Transformation example:

```bash
jq '{
  id,
  name: (.first_name + " " + .last_name),
  age,
  department
}' employee.json
```

Output:

```json
{
  "id": 101,
  "name": "Alice Johnson",
  "age": 28,
  "department": "Engineering"
}
```

The original input remains unchanged unless you explicitly write the transformed output back to a file.

# 🗁 Renaming Object Properties

Use object construction to rename properties.

Original JSON:

```json
{
  "first_name": "Alice",
  "last_name": "Johnson",
  "email_address": "alice@example.com"
}
```

Rename `first_name` to `firstName`:

```bash
jq '{
  firstName: .first_name,
  lastName: .last_name,
  email: .email_address
}' employee.json
```

Output:

```json
{
  "firstName": "Alice",
  "lastName": "Johnson",
  "email": "alice@example.com"
}
```

This technique creates a new object with the desired property names.

# 🗁 Adding New Object Properties

Use the update operator (`+`) to add properties to an object.

Example:

```bash
jq '. + {
  status: "active",
  country: "Bangladesh"
}' employee.json
```

Output includes the original properties and the new properties.

You can add calculated values:

```bash
jq '. + {
  full_name: (.first_name + " " + .last_name),
  annual_salary: (.salary * 12)
}' employee.json
```

Add a nested object:

```bash
jq '. + {
  address: {
    city: "Gazipur",
    country: "Bangladesh"
  }
}' employee.json
```

# 🗁 Updating Existing Properties

Use the assignment operator (`=`) to update a property.

```bash
jq '.department = "IT"' employee.json
```

Update multiple properties:

```bash
jq '
  .department = "IT" |
  .age = 29
' employee.json
```

Use the update-assignment operator (`|=`) to transform an existing value using its current value.

Increase age by one:

```bash
jq '.age |= . + 1' employee.json
```

Increase salary by 10%:

```bash
jq '.salary |= (. * 1.10)' employee.json
```

Convert the department name to uppercase:

```bash
jq '.department |= ascii_upcase' employee.json
```

Difference:

| Operator | Purpose |
|---|---|
| `=` | Assign the result of an expression to a path |
| `|=` | Transform the existing value at a path |
| `+=` | Add a value using the appropriate addition operation |
| `-=` | Subtract a value using the appropriate subtraction operation |

# 🗁 Removing Object Properties

Use `del()` to remove properties from an object.

Remove one property:

```bash
jq 'del(.age)' employee.json
```

Remove multiple properties:

```bash
jq 'del(.age, .salary)' employee.json
```

Remove nested properties:

```bash
jq 'del(.address.city)' employee.json
```

Remove an entire nested object:

```bash
jq 'del(.profile)' employee.json
```

Remove an array element using its index:

```bash
jq 'del(.skills[1])' employee.json
```

The remaining array elements are shifted automatically.

# 🗁 Transforming Strings

jq provides several built-in string functions.

**Convert to uppercase**

```bash
jq '.first_name | ascii_upcase' employee.json
```

**Convert to lowercase**

```bash
jq '.department | ascii_downcase' employee.json
```

**Calculate string length**

```bash
jq '.first_name | length' employee.json
```

**Combine strings**

```bash
jq '.first_name + " " + .last_name' employee.json
```

**Split a string**

```bash
echo '"Alice Johnson"' |
jq 'split(" ")'
```

Output:

```json
[
  "Alice",
  "Johnson"
]
```

**Join an array of strings**

```bash
echo '["Alice", "Johnson"]' |
jq 'join(" ")'
```

Output:

```json
"Alice Johnson"
```

**Remove surrounding whitespace**

```bash
echo '"  Alice  "' |
jq 'trim'
```

Output:

```json
"Alice"
```

**Replace text**

Use `gsub()` to replace every matching occurrence:

```bash
echo '"hello hello world"' |
jq 'gsub("hello"; "hi")'
```

Output:

```json
"hi hi world"
```

Use `sub()` to replace only the first matching occurrence:

```bash
echo '"hello hello world"' |
jq 'sub("hello"; "hi")'
```

Output:

```json
"hi hello world"
```

# 🗁 Formatting Strings

Use `@uri`, `@html`, `@csv`, `@tsv`, and other formatters to convert values into different representations.

URL encoding:

```bash
echo '"hello world"' |
jq '@uri'
```

Output:

```json
"hello%20world"
```

HTML escaping:

```bash
echo '"<h1>Hello</h1>"' |
jq '@html'
```

CSV formatting:

```bash
echo '["Alice", 28, "Engineering"]' |
jq '@csv'
```

Output:

```json
"\"Alice\",28,\"Engineering\""
```

TSV formatting:

```bash
echo '["Alice", 28, "Engineering"]' |
jq '@tsv'
```

These formatters are useful when generating reports, URLs, and structured text output.

# 🗁 Transforming Numbers

jq supports arithmetic operations and mathematical functions.

Given:

```json
{
  "price": 1200,
  "quantity": 5,
  "discount": 0.10
}
```

Calculate the total:

```bash
jq '.price * .quantity' product.json
```

Calculate the discounted price:

```bash
jq '.price * (1 - .discount)' product.json
```

Calculate the total after discount:

```bash
jq '(.price * .quantity) * (1 - .discount)' product.json
```

Round a number:

```bash
echo '12.567' | jq 'round'
```

Output:

```json
13
```

Round to two decimal places:

```bash
echo '12.567' |
jq '(. * 100 | round) / 100'
```

Output:

```json
12.57
```

Convert a number to a string:

```bash
echo '123' | jq 'tostring'
```

Convert a numeric string into a number:

```bash
echo '"123"' | jq 'tonumber'
```

# 🗁 Transforming Arrays

jq provides several functions for modifying arrays.

Example:

```json
{
  "skills": ["JavaScript", "Python", "Docker"]
}
```

**Append an element**

```bash
jq '.skills += ["Kubernetes"]' employee.json
```

**Concatenate arrays**

```bash
jq '.skills + ["Go", "Rust"]' employee.json
```

**Reverse an array**

```bash
jq '.skills |= reverse' employee.json
```

**Sort an array**

```bash
echo '[5, 2, 8, 1, 3]' |
jq 'sort'
```

Output:

```json
[
  1,
  2,
  3,
  5,
  8
]
```

**Remove duplicate values**

```bash
echo '["PHP", "Python", "PHP", "Go"]' |
jq 'unique'
```

Output:

```json
[
  "Go",
  "PHP",
  "Python"
]
```

`unique` sorts the values while removing duplicates.

**Add an element at the beginning**

```bash
jq '.skills |= ["HTML", "CSS"] + .' employee.json
```

**Get an array slice**

```bash
jq '.skills[0:2]' employee.json
```

# 🗁 Transforming Array Elements with `map()`

Use `map()` to apply a transformation to every array element.

Given:

```json
{
  "employees": [
    {"name": "Alice", "salary": 50000},
    {"name": "Bob", "salary": 60000},
    {"name": "Charlie", "salary": 45000}
  ]
}
```

Increase every salary by 10%:

```bash
jq '.employees |= map(.salary *= 1.10)' employees.json
```

Convert every name to uppercase:

```bash
jq '.employees |= map(.name |= ascii_upcase)' employees.json
```

Create a new array containing only employee names:

```bash
jq '[.employees[].name]' employees.json
```

Create transformed employee objects:

```bash
jq '.employees |= map({
  employee_name: .name,
  monthly_salary: .salary
})' employees.json
```

# 🗁 Transforming Arrays with `map_values()`

`map_values()` transforms the values of an object or array.

Example:

```json
{
  "employee1": 50000,
  "employee2": 60000,
  "employee3": 45000
}
```

Increase every value by 10%:

```bash
jq 'map_values(. * 1.10)' salaries.json
```

Output:

```json
{
  "employee1": 55000,
  "employee2": 66000,
  "employee3": 49500
}
```

This is useful when object keys must remain unchanged while their values are transformed.

# 🗁 Transforming Objects with `to_entries()`

Use `to_entries()` to convert an object into an array of key-value objects.

Example:

```json
{
  "name": "Alice",
  "age": 28,
  "department": "Engineering"
}
```

Command:

```bash
jq 'to_entries' employee.json
```

Output:

```json
[
  {
    "key": "name",
    "value": "Alice"
  },
  {
    "key": "age",
    "value": 28
  },
  {
    "key": "department",
    "value": "Engineering"
  }
]
```

This representation is useful when processing object properties dynamically.

# 🗁 Transforming Entries with `from_entries()`

Use `from_entries()` to convert key-value entries back into an object.

Example:

```bash
jq 'to_entries | from_entries' employee.json
```

The output reconstructs the original object.

You can modify keys and values before reconstruction.

Convert object keys to uppercase:

```bash
jq '
  to_entries |
  map(.key |= ascii_upcase) |
  from_entries
' employee.json
```

Convert string values to uppercase while preserving other types:

```bash
jq '
  to_entries |
  map(
    if (.value | type) == "string"
    then .value |= ascii_upcase
    else .
    end
  ) |
  from_entries
' employee.json
```

# 🗁 Converting Arrays into Objects

You can construct objects from array elements.

Given:

```json
[
  {"id": 1, "name": "Alice"},
  {"id": 2, "name": "Bob"},
  {"id": 3, "name": "Charlie"}
]
```

Convert the array into an object indexed by employee ID:

```bash
jq 'map({(.id | tostring): .name}) | add' employees.json
```

Output:

```json
{
  "1": "Alice",
  "2": "Bob",
  "3": "Charlie"
}
```

A more direct approach uses `INDEX()`:

```bash
jq 'INDEX(.id | tostring)' employees.json
```

This creates an object keyed by the string representation of each ID.

For a simpler key-value transformation, use:

```bash
jq 'map({key: (.id | tostring), value: .name}) |
  from_entries' employees.json
```

# 🗁 Merging JSON Objects

Use `+` to combine objects.

Example:

```bash
echo '{"name":"Alice"}' |
jq '. + {"department":"Engineering"}'
```

Output:

```json
{
  "name": "Alice",
  "department": "Engineering"
}
```

Merge two objects:

```bash
jq -s '.[0] + .[1]' first.json second.json
```

If both objects contain the same key, the value from the right-hand object takes precedence.

Example:

`first.json`:

```json
{
  "name": "Alice",
  "department": "Engineering"
}
```

`second.json`:

```json
{
  "department": "IT",
  "active": true
}
```

Command:

```bash
jq -s '.[0] + .[1]' first.json second.json
```

Output:

```json
{
  "name": "Alice",
  "department": "IT",
  "active": true
}
```

The `+` operator performs a shallow object merge. Nested objects are not recursively merged.

# 🗁 Deep Merging Objects with `*`

The multiplication operator (`*`) performs recursive object merging when both operands are objects.

Example:

`first.json`:

```json
{
  "name": "Alice",
  "profile": {
    "department": "Engineering",
    "location": "Dhaka"
  }
}
```

`second.json`:

```json
{
  "profile": {
    "department": "IT",
    "role": "Developer"
  }
}
```

Command:

```bash
jq -s '.[0] * .[1]' first.json second.json
```

Output:

```json
{
  "name": "Alice",
  "profile": {
    "department": "IT",
    "location": "Dhaka",
    "role": "Developer"
  }
}
```

For nested objects, `*` recursively merges their properties. Conflicting values from the right-hand object take precedence. It is not a universal deep-merge operation for every JSON type.

# 🗁 Restructuring Nested JSON

You can convert deeply nested JSON into a flatter structure.

Original JSON:

```json
{
  "id": 101,
  "name": "Alice",
  "profile": {
    "department": "Engineering",
    "location": {
      "city": "Dhaka",
      "country": "Bangladesh"
    }
  }
}
```

Flatten the structure:

```bash
jq '{
  id,
  name,
  department: .profile.department,
  city: .profile.location.city,
  country: .profile.location.country
}' employee.json
```

Output:

```json
{
  "id": 101,
  "name": "Alice",
  "department": "Engineering",
  "city": "Dhaka",
  "country": "Bangladesh"
}
```

You can also create a nested structure from flat properties:

```bash
jq '{
  id,
  name,
  profile: {
    department,
    location: {
      city,
      country
    }
  }
}' employee.json
```

This assumes the corresponding properties exist at the top level.

# 🗁 Generating Calculated Properties

Transformation often involves generating values from existing data.

Given:

```json
{
  "first_name": "Alice",
  "last_name": "Johnson",
  "monthly_salary": 50000
}
```

Generate a full name:

```bash
jq '{
  full_name: (.first_name + " " + .last_name)
}' employee.json
```

Calculate annual salary:

```bash
jq '. + {
  annual_salary: (.monthly_salary * 12)
}' employee.json
```

Calculate a 10% bonus:

```bash
jq '. + {
  bonus: (.monthly_salary * 0.10)
}' employee.json
```

Generate a complete employee summary:

```bash
jq '{
  full_name: (.first_name + " " + .last_name),
  monthly_salary,
  annual_salary: (.monthly_salary * 12),
  bonus: (.monthly_salary * 0.10)
}' employee.json
```

# 🗁 Handling Missing Values During Transformation

JSON input may contain missing or null properties.

Use the alternative operator (`//`) to provide a fallback value.

```bash
jq '{
  name: (.name // "Unknown"),
  email: (.email // "Not provided")
}' employee.json
```

The `//` operator uses the right-hand expression when the left-hand expression produces only `false`, `null`, or no results.

Use explicit null checking when `false` is a meaningful value that must be preserved:

```bash
jq '{
  active: (
    if has("active") and .active != null
    then .active
    else false
    end
  )
}' employee.json
```

This prevents a valid Boolean `false` from being replaced by a fallback value.

# 🗁 Generating JSON from Scratch

jq can create new JSON documents without requiring an input file.

Generate an object:

```bash
jq -n '{
  name: "Alice",
  age: 28,
  active: true
}'
```

Generate an array:

```bash
jq -n '[
  "JavaScript",
  "Python",
  "Docker"
]'
```

Generate an object using shell variables:

```bash
NAME="Alice"
AGE=28

jq -n \
  --arg name "$NAME" \
  --argjson age "$AGE" \
  '{
    name: $name,
    age: $age
  }'
```

The `-n` option runs the filter without reading standard input.

# 🗁 Using `reduce()` for Data Transformation

`reduce()` processes a stream of values while maintaining an accumulated result.

Syntax:

```jq
reduce EXPRESSION as $VARIABLE
  (INITIAL_VALUE; UPDATE_EXPRESSION)
```

Calculate the sum of numbers:

```bash
echo '[10, 20, 30, 40]' |
jq 'reduce .[] as $number (0; . + $number)'
```

Output:

```json
100
```

Build an object from an array:

```bash
echo '[
  {"id": 1, "name": "Alice"},
  {"id": 2, "name": "Bob"}
]' |
jq 'reduce .[] as $employee
  ({};
   .[$employee.id | tostring] = $employee.name)'
```

Output:

```json
{
  "1": "Alice",
  "2": "Bob"
}
```

`reduce()` is particularly useful for custom aggregations and transformations that cannot be expressed conveniently with basic `map()` operations.

# 🗁 Practical API Response Transformation

Consider an API response:

```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": 1,
        "first_name": "Alice",
        "last_name": "Johnson",
        "email": "alice@example.com",
        "active": true
      },
      {
        "id": 2,
        "first_name": "Bob",
        "last_name": "Smith",
        "email": "bob@example.com",
        "active": false
      }
    ],
    "total": 2
  }
}
```

Save it as `api-response.json`.

Transform the response into a simplified user list:

```bash
jq '{
  total: .data.total,
  users: [
    .data.users[] |
    {
      id,
      name: (.first_name + " " + .last_name),
      email,
      active
    }
  ]
}' api-response.json
```

Output:

```json
{
  "total": 2,
  "users": [
    {
      "id": 1,
      "name": "Alice Johnson",
      "email": "alice@example.com",
      "active": true
    },
    {
      "id": 2,
      "name": "Bob Smith",
      "email": "bob@example.com",
      "active": false
    }
  ]
}
```

You can combine transformation with filtering:

```bash
jq '{
  users: [
    .data.users[] |
    select(.active) |
    {
      id,
      name: (.first_name + " " + .last_name),
      email
    }
  ]
}' api-response.json
```

# 🗁 Combining cURL and jq Transformations

Retrieve an API response and transform it directly:

```bash
curl -s https://api.example.com/users |
jq '[
  .data.users[] |
  {
    id,
    full_name: (.first_name + " " + .last_name),
    email
  }
]'
```

Transform product information:

```bash
curl -s https://api.example.com/products |
jq '[
  .data.products[] |
  {
    product_name: .name,
    price: .price,
    discounted_price: (.price * 0.90)
  }
]'
```

Generate a compact JSON response:

```bash
curl -s https://api.example.com/users |
jq -c '.data.users[] | {id, name, email}'
```

# 🗁 Writing Transformed Output to a File

Use shell redirection to save transformed JSON.

```bash
jq '{
  id,
  name,
  department
}' employee.json > employee-summary.json
```

Use `-o` only when supported by the particular jq command or version; standard output redirection is sufficient for saving normal jq output.

For compact JSON:

```bash
jq -c '.' employee.json > employee-compact.json
```

For in-place file replacement, write to a temporary file first:

```bash
jq '.age |= . + 1' employee.json > employee.tmp &&
mv employee.tmp employee.json
```

This avoids truncating the input file before jq reads it.

For important files, use a backup or write to a separate output file.

# 🗁 Transformation Workflow

The following diagram shows a typical JSON transformation process.

```mermaid
flowchart TD
    A["Original JSON"] --> B["Inspect Structure"]
    B --> C["Select Required Data"]
    C --> D["Filter Unwanted Records"]
    D --> E["Transform Values"]
    E --> F["Restructure Objects and Arrays"]
    F --> G["Validate Output"]
    G --> H["Save or Send JSON"]
```

# 🗁 Common Transformation Functions

| Function or operator | Purpose | Example |
|---|---|---|
| `=` | Assign a value to a path | `.age = 30` |
| `\|=` | Transform an existing value | `.age \|= . + 1` |
| `del()` | Remove properties or array elements | `del(.age)` |
| `ascii_upcase` | Convert ASCII text to uppercase | `.name \| ascii_upcase` |
| `ascii_downcase` | Convert ASCII text to lowercase | `.name \| ascii_downcase` |
| `split()` | Split a string | `split(" ")` |
| `join()` | Join array elements | `join(", ")` |
| `sub()` | Replace first match | `sub("old"; "new")` |
| `gsub()` | Replace all matches | `gsub("old"; "new")` |
| `map()` | Transform array elements | `map(. * 2)` |
| `map_values()` | Transform object or array values | `map_values(. + 1)` |
| `reverse` | Reverse an array or string | `reverse` |
| `sort` | Sort an array | `sort` |
| `unique` | Sort and remove duplicates | `unique` |
| `to_entries()` | Convert object into key-value entries | `to_entries` |
| `from_entries()` | Convert entries into an object | `from_entries` |
| `keys` | Retrieve object keys | `keys` |
| `values` | Retrieve object values | `values` |
| `reduce()` | Accumulate values | `reduce .[] as $x (0; . + $x)` |

# 🗁 Common Mistakes

**Confusing `=` and `|=`**

Assignment:

```bash
jq '.age = 30' employee.json
```

Update the existing value:

```bash
jq '.age |= . + 1' employee.json
```

**Expecting `+` to perform a deep merge**

The `+` operator performs a shallow object merge.

Use `*` when recursively merging nested objects.

**Overwriting input files directly**

Avoid writing output to the same file being read:

```bash
jq '.age = 30' employee.json > employee.json
```

Shell redirection truncates the file before jq reads it.

Use a temporary file instead.

**Confusing `map()` and `map_values()`**

* `map()` transforms array elements.
* `map_values()` transforms the values of an object or array while preserving the container structure.

**Ignoring data types**

Arithmetic operations require compatible numeric values.

Convert numeric strings when necessary:

```bash
jq '.price |= tonumber' product.json
```

This assumes the original value is a valid numeric string.

**Assuming `unique` preserves the original order**

`unique` sorts values while removing duplicates. Use a different approach when preserving first-occurrence order is important.

For arrays of scalar values:

```bash
jq 'reduce .[] as $item
  ([];
   if index($item) == null
   then . + [$item]
   else .
   end)' input.json
```

# 🗁 Best Practices

* Preserve the original input when developing complex transformations.
* Use object construction to produce predictable output schemas.
* Prefer `|=` when updating a value based on its existing content.
* Use `del()` to remove unwanted properties.
* Use `map()` for array transformations.
* Use `to_entries()` and `from_entries()` for dynamic object processing.
* Use `*` for recursive merging of nested objects when appropriate.
* Validate numeric and string types before performing conversions.
* Use `--arg` and `--argjson` for safe shell-variable handling.
* Keep transformation expressions readable by formatting complex filters across multiple lines.
* Test transformations with empty arrays, missing properties, null values, and unexpected data types.
* Validate generated JSON before passing it to another application or API.

# 🗁 Practical Exercises

**Exercise 1: Rename and restructure properties**

Given:

```json
{
  "first_name": "Alice",
  "last_name": "Johnson",
  "email_address": "alice@example.com",
  "department": "Engineering"
}
```

Tasks:

* Rename `first_name` to `firstName`.
* Rename `last_name` to `lastName`.
* Rename `email_address` to `email`.
* Generate a `full_name` property.
* Create a nested `profile` object containing the department.

**Exercise 2: Update and remove properties**

Given:

```json
{
  "id": 101,
  "name": "Alice",
  "age": 28,
  "salary": 50000,
  "active": true
}
```

Tasks:

* Increase age by one.
* Increase salary by 15%.
* Change active to false.
* Remove the age property.
* Add a `country` property with the value `Bangladesh`.

**Exercise 3: Array transformations**

Given:

```json
{
  "skills": [
    "JavaScript",
    "Python",
    "PHP",
    "Python",
    "Docker"
  ]
}
```

Tasks:

* Convert all skills to uppercase.
* Sort the skills alphabetically.
* Remove duplicate skills.
* Reverse the array.
* Add `Kubernetes`.
* Generate a comma-separated string of skills.

**Exercise 4: Object transformations**

Given:

```json
{
  "employee1": 50000,
  "employee2": 60000,
  "employee3": 45000
}
```

Tasks:

* Increase every salary by 10%.
* Convert the object into an array of key-value entries.
* Reconstruct the object from those entries.
* Calculate the total salary.
* Convert all salary values into strings.

**Exercise 5: Deep object merging**

Given two files:

`first.json`:

```json
{
  "name": "Alice",
  "profile": {
    "department": "Engineering",
    "city": "Dhaka"
  }
}
```

`second.json`:

```json
{
  "active": true,
  "profile": {
    "department": "IT",
    "country": "Bangladesh"
  }
}
```

Tasks:

* Merge both objects using `+`.
* Merge both objects using `*`.
* Compare the nested `profile` objects.
* Explain why the two merge operations produce different results.

**Exercise 6: API response transformation**

Given:

```json
{
  "success": true,
  "data": {
    "products": [
      {
        "id": 1,
        "name": "Laptop",
        "price": 75000,
        "quantity": 2
      },
      {
        "id": 2,
        "name": "Keyboard",
        "price": 1500,
        "quantity": 5
      }
    ]
  }
}
```

Tasks:

* Generate a new array containing product names and prices.
* Calculate the total value of each product.
* Generate a `total_value` property.
* Create a summary object containing product count and total inventory value.
* Save the transformed result to `product-summary.json`.

# 🗁 Summary

jq provides a comprehensive set of functions for transforming JSON data.

Important techniques include:

* Object construction and property renaming.
* Assignment with `=` and update assignment with `|=`.
* Property removal with `del()`.
* String manipulation and formatting.
* Numeric calculations and conversions.
* Array transformations with `map()`.
* Object transformations with `map_values()`.
* Object-to-array conversion with `to_entries()`.
* Array-to-object conversion with `from_entries()`.
* Object merging with `+` and recursive object merging with `*`.
* Aggregation with `reduce()`.
* Generating new JSON with `-n`.

These operations allow jq to reshape raw JSON into structured, application-ready data for APIs, automation scripts, configuration management, and reporting.
