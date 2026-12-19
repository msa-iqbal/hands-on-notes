# Arrays and Objects in jq

Arrays and objects are the two primary container types in JSON. Understanding how to manipulate them is essential when working with APIs, configuration files, application data, and automation scripts.

jq provides powerful operations for creating, accessing, modifying, combining, and iterating over arrays and objects.

In this guide, you will learn how to:

* Create and manipulate arrays.
* Access array elements and ranges.
* Add, remove, and update array elements.
* Sort, reverse, and deduplicate arrays.
* Create and modify JSON objects.
* Access object properties dynamically.
* Iterate over object keys and values.
* Convert between arrays and objects.
* Merge nested objects.
* Transform complex JSON structures.

# 🗁 Understanding JSON Arrays

An array is an ordered collection of JSON values enclosed in square brackets.

Example:

```json
{
  "languages": [
    "JavaScript",
    "Python",
    "PHP",
    "Go"
  ]
}
```

Arrays can contain different JSON types:

```json
[
  "Alice",
  28,
  true,
  null,
  {
    "department": "Engineering"
  },
  ["JavaScript", "Python"]
]
```

Array indexes start at zero.

```text
Index:    0        1       2       3
Value:  Alice    Bob    Charlie  David
```

# 🗁 Creating Arrays

Use square brackets to construct arrays.

Create a simple array:

```bash
jq -n '["JavaScript", "Python", "PHP"]'
```

Create an array containing different data types:

```bash
jq -n '[
  "Alice",
  28,
  true,
  null
]'
```

Create an array containing objects:

```bash
jq -n '[
  {
    "id": 1,
    "name": "Alice"
  },
  {
    "id": 2,
    "name": "Bob"
  }
]'
```

Create an array from existing properties:

```bash
jq '[.name, .email, .department]' employee.json
```

# 🗁 Accessing Array Elements

Use an index to retrieve an individual element.

Example:

```json
{
  "skills": [
    "JavaScript",
    "Python",
    "Docker",
    "Kubernetes"
  ]
}
```

Access the first element:

```bash
jq '.skills[0]' employee.json
```

Access the second element:

```bash
jq '.skills[1]' employee.json
```

Access the last element:

```bash
jq '.skills[-1]' employee.json
```

Access the second-last element:

```bash
jq '.skills[-2]' employee.json
```

Retrieve multiple elements:

```bash
jq '.skills[0], .skills[2]' employee.json
```

# 🗁 Array Slicing

Array slicing extracts a portion of an array.

Syntax:

```jq
.[START:END]
```

The starting index is inclusive, while the ending index is exclusive.

Select the first two elements:

```bash
jq '.skills[0:2]' employee.json
```

Select elements from index one onward:

```bash
jq '.skills[1:]' employee.json
```

Select elements before index three:

```bash
jq '.skills[:3]' employee.json
```

Select the entire array:

```bash
jq '.skills[:]' employee.json
```

# 🗁 Iterating Over Arrays

Use `[]` to iterate over an array and emit each element separately.

```bash
jq '.skills[]' employee.json
```

Output:

```json
"JavaScript"
"Python"
"Docker"
"Kubernetes"
```

Iterate over an array of objects:

```json
{
  "employees": [
    {
      "id": 1,
      "name": "Alice"
    },
    {
      "id": 2,
      "name": "Bob"
    }
  ]
}
```

Retrieve every employee name:

```bash
jq '.employees[].name' employees.json
```

Retrieve every employee object:

```bash
jq '.employees[]' employees.json
```

# 🗁 Adding Array Elements

Use `+` to concatenate arrays.

```bash
jq '.skills + ["Go"]' employee.json
```

Append multiple elements:

```bash
jq '.skills + ["Go", "Rust"]' employee.json
```

Use `+=` to update an existing array:

```bash
jq '.skills += ["Go"]' employee.json
```

Prepend elements:

```bash
jq '.skills |= ["HTML", "CSS"] + .' employee.json
```

Append an element using `|=`:

```bash
jq '.skills |= . + ["Kubernetes"]' employee.json
```

# 🗁 Removing Array Elements

Use `del()` with an array index.

Remove the first element:

```bash
jq 'del(.skills[0])' employee.json
```

Remove the second element:

```bash
jq 'del(.skills[1])' employee.json
```

Remove multiple elements:

```bash
jq 'del(.skills[0], .skills[2])' employee.json
```

Remove the last element:

```bash
jq 'del(.skills[-1])' employee.json
```

The remaining elements are shifted to maintain consecutive indexes.

# 🗁 Updating Array Elements

Use assignment to replace an element.

```bash
jq '.skills[0] = "TypeScript"' employee.json
```

Update an element based on its current value:

```bash
jq '.skills[0] |= ascii_upcase' employee.json
```

Update multiple elements:

```bash
jq '
  .skills[0] = "TypeScript" |
  .skills[1] = "Java"
' employee.json
```

Transform every array element:

```bash
jq '.skills |= map(ascii_upcase)' employee.json
```

# 🗁 Array Length

Use `length` to count array elements.

```bash
jq '.skills | length' employee.json
```

Count employees:

```bash
jq '.employees | length' employees.json
```

Check whether an array is empty:

```bash
jq '.skills | length == 0' employee.json
```

Check whether an array contains elements:

```bash
jq '.skills | length > 0' employee.json
```

# 🗁 Sorting Arrays

Use `sort` to sort an array in ascending order.

```bash
echo '[5, 2, 8, 1, 3]' | jq 'sort'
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

Sort strings alphabetically:

```bash
echo '["Python", "JavaScript", "Go", "PHP"]' |
jq 'sort'
```

Sort objects by a property:

```json
[
  {
    "name": "Alice",
    "age": 28
  },
  {
    "name": "Bob",
    "age": 24
  },
  {
    "name": "Charlie",
    "age": 32
  }
]
```

Command:

```bash
jq 'sort_by(.age)' employees.json
```

Sort by name:

```bash
jq 'sort_by(.name)' employees.json
```

Sort in descending order:

```bash
jq 'sort_by(.age) | reverse' employees.json
```

# 🗁 Reversing Arrays

Use `reverse` to reverse the order of array elements.

```bash
echo '[1, 2, 3, 4, 5]' | jq 'reverse'
```

Output:

```json
[
  5,
  4,
  3,
  2,
  1
]
```

Reverse an existing array:

```bash
jq '.skills |= reverse' employee.json
```

# 🗁 Removing Duplicate Array Elements

Use `unique` to remove duplicate values.

```bash
echo '["PHP", "Python", "PHP", "Go", "Python"]' |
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

`unique` sorts the array while removing duplicates.

For arrays of objects, specify the property used to identify duplicates:

```bash
jq 'unique_by(.id)' employees.json
```

This keeps one object per distinct `id` value and sorts the resulting array by that key.

To preserve the first occurrence order instead:

```bash
jq '
  reduce .[] as $item
    ([];
     if any(.[]; .id == $item.id)
     then .
     else . + [$item]
     end)
' employees.json
```

# 🗁 Combining Arrays

Use `+` to concatenate arrays.

```bash
jq -n '["A", "B"] + ["C", "D"]'
```

Output:

```json
[
  "A",
  "B",
  "C",
  "D"
]
```

Combine arrays from separate files:

```bash
jq -s '.[0] + .[1]' first.json second.json
```

Use `flatten` to convert nested arrays into a single-level array:

```bash
echo '[1, [2, 3], [4, [5, 6]]]' |
jq 'flatten'
```

Output:

```json
[
  1,
  2,
  3,
  4,
  5,
  6
]
```

# 🗁 Understanding JSON Objects

An object is an unordered collection of key-value pairs enclosed in curly braces.

Example:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com",
  "active": true
}
```

Object keys are strings, while values can contain any valid JSON type.

An object can contain nested objects and arrays:

```json
{
  "id": 101,
  "name": "Alice",
  "profile": {
    "department": "Engineering",
    "location": "Dhaka"
  },
  "skills": [
    "JavaScript",
    "Python"
  ]
}
```

# 🗁 Creating Objects

Use curly braces to construct objects.

```bash
jq -n '{
  "name": "Alice",
  "age": 28,
  "active": true
}'
```

Create an object from existing input properties:

```bash
jq '{
  id: .id,
  employee_name: .name,
  email: .email
}' employee.json
```

Use shorthand when the output key matches the input property:

```bash
jq '{
  id,
  name,
  email
}' employee.json
```

Create nested objects:

```bash
jq '{
  name,
  profile: {
    department: .department,
    location: .location
  }
}' employee.json
```

# 🗁 Accessing Object Properties

Use dot notation:

```bash
jq '.name' employee.json
```

Access nested properties:

```bash
jq '.profile.department' employee.json
```

Use bracket notation:

```bash
jq '.["name"]' employee.json
```

Bracket notation is necessary for keys containing spaces, punctuation, or characters unsuitable for ordinary dot notation.

Example:

```json
{
  "first name": "Alice",
  "user-id": 101,
  "email.address": "alice@example.com"
}
```

Access these properties:

```bash
jq '.["first name"]' employee.json
jq '.["user-id"]' employee.json
jq '.["email.address"]' employee.json
```

# 🗁 Adding Object Properties

Use `+` to combine an object with another object.

```bash
jq '. + {
  "department": "Engineering"
}' employee.json
```

Add multiple properties:

```bash
jq '. + {
  "country": "Bangladesh",
  "active": true
}' employee.json
```

Add nested objects:

```bash
jq '. + {
  "address": {
    "city": "Gazipur",
    "country": "Bangladesh"
  }
}' employee.json
```

# 🗁 Updating Object Properties

Use `=` to assign new values.

```bash
jq '.name = "Bob"' employee.json
```

Update nested properties:

```bash
jq '.profile.department = "IT"' employee.json
```

Use `|=` to transform existing values:

```bash
jq '.name |= ascii_upcase' employee.json
```

Increase a numeric property:

```bash
jq '.age |= . + 1' employee.json
```

Update several properties:

```bash
jq '
  .name = "Bob" |
  .active = false |
  .age |= . + 1
' employee.json
```

# 🗁 Removing Object Properties

Use `del()` to remove properties.

Remove one property:

```bash
jq 'del(.email)' employee.json
```

Remove multiple properties:

```bash
jq 'del(.email, .age)' employee.json
```

Remove nested properties:

```bash
jq 'del(.profile.location)' employee.json
```

Remove the entire nested object:

```bash
jq 'del(.profile)' employee.json
```

# 🗁 Retrieving Object Keys

Use `keys` to retrieve object property names.

```bash
jq 'keys' employee.json
```

Output:

```json
[
  "active",
  "email",
  "id",
  "name",
  "profile",
  "skills"
]
```

`keys` returns object keys in sorted order.

Use `keys_unsorted` when you do not need sorting:

```bash
jq 'keys_unsorted' employee.json
```

Retrieve nested object keys:

```bash
jq '.profile | keys' employee.json
```

# 🗁 Retrieving Object Values

Use `values` to retrieve an object's values.

```bash
jq 'values' employee.json
```

Retrieve nested values:

```bash
jq '.profile | values' employee.json
```

Iterate over all values:

```bash
jq '.[]' employee.json
```

# 🗁 Checking Object Properties

Use `has()` to check whether an object contains a property.

```bash
jq 'has("email")' employee.json
```

Check for a nested property:

```bash
jq '.profile | has("department")' employee.json
```

Check whether a property exists before using it:

```bash
jq '
  if has("email")
  then .email
  else "Email not available"
  end
' employee.json
```

# 🗁 Iterating Over Object Properties

Use `.[]` to emit the values of an object.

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
jq '.[]' employee.json
```

Output:

```json
"Alice"
28
"Engineering"
```

Use `to_entries` when you need both keys and values:

```bash
jq 'to_entries[]' employee.json
```

Output:

```json
{
  "key": "name",
  "value": "Alice"
}
{
  "key": "age",
  "value": 28
}
{
  "key": "department",
  "value": "Engineering"
}
```

# 🗁 Dynamic Object Property Access

Use bracket notation with a variable to access properties dynamically.

```bash
jq --arg key "name" '.[$key]' employee.json
```

Use a dynamic nested key:

```bash
jq --arg key "department" '.profile[$key]' employee.json
```

Use `--argjson` when the dynamic key or index is represented by a JSON value:

```bash
jq --argjson index 1 '.skills[$index]' employee.json
```

# 🗁 Converting Objects into Arrays

Use `to_entries()` to convert an object into an array of key-value objects.

```bash
jq 'to_entries' employee.json
```

Example output:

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

Transform each entry:

```bash
jq '
  to_entries |
  map({
    property: .key,
    data: .value
  })
' employee.json
```

# 🗁 Converting Arrays into Objects

Use `from_entries()` to construct an object from key-value entries.

Example:

```json
[
  {
    "key": "name",
    "value": "Alice"
  },
  {
    "key": "age",
    "value": 28
  }
]
```

Command:

```bash
jq 'from_entries' entries.json
```

Output:

```json
{
  "name": "Alice",
  "age": 28
}
```

You can also construct an object directly from an array of records.

Given:

```json
[
  {
    "id": 1,
    "name": "Alice"
  },
  {
    "id": 2,
    "name": "Bob"
  }
]
```

Command:

```bash
jq '
  map({
    key: (.id | tostring),
    value: .name
  }) |
  from_entries
' employees.json
```

Output:

```json
{
  "1": "Alice",
  "2": "Bob"
}
```

# 🗁 Indexing Arrays into Objects with `INDEX()`

`INDEX()` creates an object indexed by a selected field.

Example:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "department": "Engineering"
  },
  {
    "id": 2,
    "name": "Bob",
    "department": "IT"
  }
]
```

Command:

```bash
jq 'INDEX(.id | tostring)' employees.json
```

Output:

```json
{
  "1": {
    "id": 1,
    "name": "Alice",
    "department": "Engineering"
  },
  "2": {
    "id": 2,
    "name": "Bob",
    "department": "IT"
  }
}
```

This is useful when records need to be accessed quickly by an identifier within a jq expression.

# 🗁 Merging Objects

Use `+` to merge two objects.

```bash
jq -n '
  {
    name: "Alice",
    department: "Engineering"
  } +
  {
    active: true,
    location: "Dhaka"
  }
'
```

Output:

```json
{
  "name": "Alice",
  "department": "Engineering",
  "active": true,
  "location": "Dhaka"
}
```

When both objects contain the same key, the right-hand value takes precedence.

```bash
jq -n '
  {
    department: "Engineering"
  } +
  {
    department: "IT"
  }
'
```

Output:

```json
{
  "department": "IT"
}
```

# 🗁 Deep Merging Nested Objects

Use `*` to recursively merge objects.

First object:

```json
{
  "name": "Alice",
  "profile": {
    "department": "Engineering",
    "city": "Dhaka"
  }
}
```

Second object:

```json
{
  "active": true,
  "profile": {
    "department": "IT",
    "country": "Bangladesh"
  }
}
```

Merge them:

```bash
jq -s '.[0] * .[1]' first.json second.json
```

Output:

```json
{
  "name": "Alice",
  "profile": {
    "department": "IT",
    "city": "Dhaka",
    "country": "Bangladesh"
  },
  "active": true
}
```

The `*` operator recursively merges nested objects. It is not a general-purpose recursive merge for all JSON value types.

# 🗁 Combining Arrays and Objects

Real-world JSON structures frequently combine arrays and objects.

Example:

```json
{
  "department": "Engineering",
  "employees": [
    {
      "id": 1,
      "name": "Alice",
      "skills": ["JavaScript", "Python"]
    },
    {
      "id": 2,
      "name": "Bob",
      "skills": ["Docker", "Kubernetes"]
    }
  ]
}
```

Retrieve all employee names:

```bash
jq '.employees[].name' company.json
```

Retrieve all employee skills:

```bash
jq '.employees[].skills[]' company.json
```

Generate an employee summary:

```bash
jq '{
  department,
  employee_count: (.employees | length),
  employees: [
    .employees[] |
    {
      id,
      name,
      skill_count: (.skills | length)
    }
  ]
}' company.json
```

# 🗁 Grouping Arrays into Objects

Use `group_by()` to group array elements by a property.

Example:

```json
[
  {
    "name": "Alice",
    "department": "Engineering"
  },
  {
    "name": "Bob",
    "department": "IT"
  },
  {
    "name": "Charlie",
    "department": "Engineering"
  },
  {
    "name": "David",
    "department": "IT"
  }
]
```

Group employees by department:

```bash
jq 'group_by(.department)' employees.json
```

Output:

```json
[
  [
    {
      "name": "Alice",
      "department": "Engineering"
    },
    {
      "name": "Charlie",
      "department": "Engineering"
    }
  ],
  [
    {
      "name": "Bob",
      "department": "IT"
    },
    {
      "name": "David",
      "department": "IT"
    }
  ]
]
```

Create a department summary:

```bash
jq '
  group_by(.department) |
  map({
    department: .[0].department,
    employee_count: length,
    employees: map(.name)
  })
' employees.json
```

# 🗁 Flattening Nested Arrays

Use `flatten` to reduce nested array structures.

Example:

```bash
echo '[
  ["JavaScript", "Python"],
  ["Docker", "Kubernetes"],
  ["Go"]
]' | jq 'flatten'
```

Output:

```json
[
  "JavaScript",
  "Python",
  "Docker",
  "Kubernetes",
  "Go"
]
```

Specify the maximum depth:

```bash
echo '[1, [2, [3, [4]]]]' |
jq 'flatten(1)'
```

Output:

```json
[
  1,
  2,
  [
    3,
    [
      4
    ]
  ]
]
```

# 🗁 Constructing Objects from Arrays with `reduce()`

`reduce()` is useful for constructing objects from array records.

Example:

```json
[
  {
    "id": 1,
    "name": "Alice"
  },
  {
    "id": 2,
    "name": "Bob"
  },
  {
    "id": 3,
    "name": "Charlie"
  }
]
```

Create an object keyed by employee ID:

```bash
jq '
  reduce .[] as $employee
    ({};
     .[$employee.id | tostring] = $employee.name)
' employees.json
```

Output:

```json
{
  "1": "Alice",
  "2": "Bob",
  "3": "Charlie"
}
```

Unlike a simple `map()`, `reduce()` lets you build an accumulated structure using custom logic.

# 🗁 Array and Object Transformation Workflow

```mermaid
flowchart TD
    A["JSON Input"] --> B{"Container Type"}
    B -->|Array| C["Array Operations"]
    B -->|Object| D["Object Operations"]
    C --> E["Index / Iterate / Slice"]
    C --> F["Append / Delete / Sort"]
    D --> G["Access / Update / Delete"]
    D --> H["Keys / Values / Entries"]
    E --> I["Transform Data"]
    F --> I
    G --> I
    H --> I
    I --> J["Build New JSON Structure"]
    J --> K["Validate Output"]
```

# 🗁 Important Array and Object Functions

| Function or operator | Purpose |
|---|---|
| `length` | Returns the size of an array, object, or string |
| `map()` | Transforms array elements |
| `map_values()` | Transforms object or array values |
| `sort` | Sorts array elements |
| `sort_by()` | Sorts objects by a selected property |
| `reverse` | Reverses an array or string |
| `unique` | Sorts and removes duplicate values |
| `unique_by()` | Removes duplicates based on a selected key |
| `flatten` | Flattens nested arrays |
| `add` | Combines values according to jq's addition rules |
| `keys` | Retrieves sorted object keys |
| `keys_unsorted` | Retrieves object keys without sorting |
| `values` | Retrieves object values |
| `has()` | Checks whether an object contains a key |
| `to_entries()` | Converts an object into key-value entries |
| `from_entries()` | Constructs an object from entries |
| `INDEX()` | Creates an object indexed by a selected field |
| `group_by()` | Groups array elements by a selected key |
| `reduce()` | Accumulates values into a result |
| `del()` | Removes properties or array elements |

# 🗁 Common Mistakes

**Using the wrong array index**

Array indexes begin at zero.

```bash
jq '.skills[0]' employee.json
```

This retrieves the first element, not the second.

**Confusing `.[]` with `[]`**

```bash
jq '.skills[]' employee.json
```

This iterates over existing array elements.

```bash
jq '[.skills[]]' employee.json
```

This collects the generated results into a new array.

**Expecting `unique` to preserve the original order**

`unique` sorts values while removing duplicates. Use an order-preserving reduction when the original order matters.

**Using `+` for recursive object merging**

`+` performs a shallow merge. Use `*` when nested objects should be recursively merged.

**Confusing object keys with values**

```bash
jq 'keys' employee.json
```

Returns property names.

```bash
jq 'values' employee.json
```

Returns property values.

**Using `from_entries()` with an incorrect structure**

`from_entries()` expects entries containing key and value fields, conventionally `key` and `value`.

Correct:

```bash
jq '[
  {key: "name", value: "Alice"},
  {key: "age", value: 28}
] | from_entries'
```

**Assuming object property order is guaranteed**

JSON objects are logically unordered collections. Do not build application logic that depends on a particular object key order.

# 🗁 Best Practices

* Use arrays for ordered collections of values.
* Use objects for named properties and structured records.
* Use `.[]` for iteration and `[FILTER]` for collecting results into arrays.
* Use `map()` for readable array transformations.
* Use `map_values()` when object keys must remain unchanged.
* Use `to_entries()` and `from_entries()` for dynamic key-value operations.
* Use `sort_by()` when sorting arrays of objects.
* Use `unique_by()` when duplicate records should be identified by a specific property.
* Use `INDEX()` when creating lookup structures from arrays.
* Use `group_by()` for grouping records by a common property.
* Use `reduce()` for custom aggregations and object construction.
* Choose `+` or `*` based on the intended merge behavior.
* Validate input types before performing array or object operations.
* Handle empty arrays, missing properties, and null values explicitly.
* Keep complex expressions readable and test them with representative data.

# 🗁 Practical Exercises

**Exercise 1: Array manipulation**

Given:

```json
{
  "languages": [
    "JavaScript",
    "Python",
    "PHP",
    "Python",
    "Go"
  ]
}
```

Tasks:

* Retrieve the first and last elements.
* Extract the first three elements.
* Append `Rust`.
* Remove `PHP`.
* Sort the array.
* Remove duplicate values.
* Count the total number of unique languages.

**Exercise 2: Object manipulation**

Given:

```json
{
  "id": 101,
  "name": "Alice",
  "age": 28,
  "department": "Engineering",
  "salary": 50000
}
```

Tasks:

* Retrieve all keys.
* Retrieve all values.
* Add an `active` property.
* Update the department.
* Increase the salary by 10%.
* Remove the age property.
* Generate a new object containing only `id`, `name`, and `department`.

**Exercise 3: Array of objects**

Given:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "department": "Engineering",
    "salary": 50000
  },
  {
    "id": 2,
    "name": "Bob",
    "department": "IT",
    "salary": 60000
  },
  {
    "id": 3,
    "name": "Charlie",
    "department": "Engineering",
    "salary": 45000
  }
]
```

Tasks:

* Extract every employee name.
* Sort employees by salary.
* Increase every salary by 10%.
* Group employees by department.
* Generate an object indexed by employee ID.
* Calculate the total salary.

**Exercise 4: Object and array conversion**

Given:

```json
{
  "employee1": 50000,
  "employee2": 60000,
  "employee3": 45000
}
```

Tasks:

* Convert the object into an array of entries.
* Reconstruct the original object.
* Convert every value to a string.
* Increase every value by 15%.
* Create a new object containing only employees earning at least 50000.

**Exercise 5: Nested JSON transformation**

Given:

```json
{
  "company": "Example Ltd",
  "departments": [
    {
      "name": "Engineering",
      "employees": [
        {
          "id": 1,
          "name": "Alice",
          "skills": ["JavaScript", "Python"]
        },
        {
          "id": 2,
          "name": "Bob",
          "skills": ["Docker", "Kubernetes"]
        }
      ]
    },
    {
      "name": "IT",
      "employees": [
        {
          "id": 3,
          "name": "Charlie",
          "skills": ["Linux", "Networking"]
        }
      ]
    }
  ]
}
```

Tasks:

* Extract every employee name.
* Extract all employee skills into one array.
* Count total employees.
* Generate a department summary.
* Create an object indexed by employee ID.
* Flatten all skills and remove duplicates.

# 🗁 Summary

Arrays and objects provide the foundation for structured JSON processing.

Important array operations include:

* Indexing and slicing.
* Iteration and collection.
* Adding, removing, and updating elements.
* Sorting, reversing, and deduplication.
* Flattening nested arrays.
* Grouping and transforming records.

Important object operations include:

* Creating and accessing properties.
* Adding, updating, and deleting properties.
* Retrieving keys and values.
* Dynamic property access.
* Converting between objects and arrays.
* Merging nested objects.
* Building lookup structures with `INDEX()`.

Mastering these operations makes it easier to process complex JSON documents and build reliable data transformation pipelines.
