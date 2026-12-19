# Selecting Data with jq

Selecting data is one of the most important operations in `jq`. JSON documents often contain nested objects, arrays, and complex structures. jq provides filters that let you extract specific values, navigate nested structures, select array elements, and retrieve multiple fields efficiently.

This guide covers the techniques used to access and extract data from JSON documents.

# 🗁 Understanding JSON Data Selection

Consider the following JSON document:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com",
  "active": true,
  "profile": {
    "department": "Engineering",
    "role": "Developer",
    "location": "Dhaka"
  },
  "skills": ["JavaScript", "Python", "Docker"],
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
}
```

Save it as `user.json`.

Basic selection syntax:

```bash
jq 'FILTER' user.json
```

The filter determines which values jq extracts from the input.

# 🗁 Selecting the Entire JSON Document

The identity filter (`.`) returns the complete input.

```bash
jq '.' user.json
```

Use it to:

* Display JSON in a readable format.
* Inspect an unfamiliar JSON document.
* Pass the entire document through a jq pipeline.

Compact output:

```bash
jq -c '.' user.json
```

# 🗁 Selecting Object Properties

Use `.property` to access an object property.

```bash
jq '.name' user.json
```

Output:

```json
"Alice"
```

Select multiple properties independently:

```bash
jq '.id, .name, .email' user.json
```

Output:

```json
101
"Alice"
"alice@example.com"
```

Select a property using bracket notation:

```bash
jq '.["name"]' user.json
```

Bracket notation is useful when property names contain special characters or spaces.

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
jq '.["first name"]' data.json
jq '.["user-id"]' data.json
jq '.["email.address"]' data.json
```

# 🗁 Selecting Nested Object Properties

Use chained property access to navigate nested objects.

```bash
jq '.profile.department' user.json
```

Output:

```json
"Engineering"
```

Retrieve the user's role:

```bash
jq '.profile.role' user.json
```

Retrieve the user's location:

```bash
jq '.profile.location' user.json
```

You can combine multiple nested property selections:

```bash
jq '.profile.department, .profile.role' user.json
```

Nested selection follows this structure:

```mermaid
flowchart TD
    A["JSON Document"] --> B["profile"]
    B --> C["department"]
    B --> D["role"]
    B --> E["location"]
```

# 🗁 Selecting Array Elements

Arrays contain ordered values. jq uses zero-based indexing to access individual elements.

Consider:

```json
{
  "skills": ["JavaScript", "Python", "Docker"]
}
```

Select the first element:

```bash
jq '.skills[0]' user.json
```

Output:

```json
"JavaScript"
```

Select the second element:

```bash
jq '.skills[1]' user.json
```

Select the third element:

```bash
jq '.skills[2]' user.json
```

Select the last element:

```bash
jq '.skills[-1]' user.json
```

Select the second-last element:

```bash
jq '.skills[-2]' user.json
```

# 🗁 Selecting Array Ranges with Slicing

Array slicing extracts a range of elements.

Syntax:

```jq
.[START:END]
```

The start index is inclusive, while the end index is exclusive.

Example:

```bash
jq '.skills[0:2]' user.json
```

Output:

```json
[
  "JavaScript",
  "Python"
]
```

Select everything from the second element onward:

```bash
jq '.skills[1:]' user.json
```

Select everything before the third element:

```bash
jq '.skills[:2]' user.json
```

Select the entire array:

```bash
jq '.skills[:]' user.json
```

# 🗁 Selecting All Array Elements

Use `[]` to iterate over an array and emit each element as a separate jq result.

```bash
jq '.skills[]' user.json
```

Output:

```json
"JavaScript"
"Python"
"Docker"
```

This is useful when processing each array element individually.

For example, retrieve every skill in lowercase:

```bash
jq '.skills[] | ascii_downcase' user.json
```

Output:

```json
"javascript"
"python"
"docker"
```

# 🗁 Selecting Nested Array Elements

You can combine object property access and array indexing.

Select the first project:

```bash
jq '.projects[0]' user.json
```

Output:

```json
{
  "name": "Website",
  "status": "completed"
}
```

Select the first project's name:

```bash
jq '.projects[0].name' user.json
```

Select the second project's status:

```bash
jq '.projects[1].status' user.json
```

Select every project name:

```bash
jq '.projects[].name' user.json
```

Output:

```json
"Website"
"API"
```

Select every project status:

```bash
jq '.projects[].status' user.json
```

# 🗁 Selecting Multiple Properties with Object Construction

You can create a new object containing only the properties you need.

Syntax:

```jq
{
  "new_key": .original_key
}
```

Example:

```bash
jq '{
  username: .name,
  email: .email
}' user.json
```

Output:

```json
{
  "username": "Alice",
  "email": "alice@example.com"
}
```

Select nested properties:

```bash
jq '{
  name: .name,
  department: .profile.department,
  role: .profile.role
}' user.json
```

You can also use shorthand object construction when the output key and input property have the same name:

```bash
jq '{
  id,
  name,
  email
}' user.json
```

Output:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com"
}
```

# 🗁 Selecting Multiple Fields from Arrays

Suppose you have an array of users:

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
    "department": "Marketing"
  },
  {
    "id": 3,
    "name": "Charlie",
    "department": "Engineering"
  }
]
```

Save it as `users.json`.

Select every user's name:

```bash
jq '.[].name' users.json
```

Select each user's ID and name:

```bash
jq '.[] | {id, name}' users.json
```

Output:

```json
{
  "id": 1,
  "name": "Alice"
}
{
  "id": 2,
  "name": "Bob"
}
{
  "id": 3,
  "name": "Charlie"
}
```

Create an array containing only names:

```bash
jq '[.[].name]' users.json
```

Output:

```json
[
  "Alice",
  "Bob",
  "Charlie"
]
```

The square brackets around the jq expression collect the generated results into an array.

# 🗁 Selecting Properties Dynamically

Use a variable to access a property when its name is determined at runtime.

Example:

```bash
jq --arg key "name" '.[$key]' user.json
```

Output:

```json
"Alice"
```

Another example:

```bash
jq --arg key "department" '.profile[$key]' user.json
```

Output:

```json
"Engineering"
```

For numeric array indexes, use `--argjson`:

```bash
jq --argjson index 1 '.skills[$index]' user.json
```

Output:

```json
"Python"
```

The difference:

* `--arg` passes a value as a JSON string.
* `--argjson` parses the supplied value as JSON.

# 🗁 Optional Property Selection

Some JSON documents may not contain every expected property.

Use the optional object identifier operator (`?`) to avoid errors when accessing a property on a missing or null parent.

Example:

```bash
jq '.profile?.department' user.json
```

Optional array iteration:

```bash
jq '.skills[]?' user.json
```

For an optional property that might be absent:

```bash
jq '.phone?' user.json
```

A missing property generally produces `null`; optional access is especially useful when the parent value may be null or have an incompatible type.

# 🗁 Selecting Object Keys and Values

Use `keys` to retrieve object property names.

```bash
jq 'keys' user.json
```

Output:

```json
[
  "active",
  "email",
  "id",
  "name",
  "profile",
  "projects",
  "skills"
]
```

The keys are returned in sorted order.

Use `keys_unsorted` when you want keys without sorting them:

```bash
jq 'keys_unsorted' user.json
```

Use `values` to retrieve an object's property values:

```bash
jq 'values' user.json
```

For nested objects:

```bash
jq '.profile | keys' user.json
```

Output:

```json
[
  "department",
  "location",
  "role"
]
```

# 🗁 Selecting Array Length and Object Size

Use `length` to determine the size of arrays, objects, strings, and other supported JSON values.

Array length:

```bash
jq '.skills | length' user.json
```

Output:

```json
3
```

Object property count:

```bash
jq '.profile | length' user.json
```

Output:

```json
3
```

String length:

```bash
jq '.name | length' user.json
```

Output:

```json
5
```

Retrieve the number of projects:

```bash
jq '.projects | length' user.json
```

# 🗁 Selecting the First and Last Array Elements

Use `first` and `last` to retrieve individual elements from an array or a stream of results.

Example:

```bash
jq '.skills | first' user.json
```

Output:

```json
"JavaScript"
```

Retrieve the last element:

```bash
jq '.skills | last' user.json
```

Output:

```json
"Docker"
```

You can also use array indexing:

```bash
jq '.skills[0]' user.json
jq '.skills[-1]' user.json
```

# 🗁 Selecting Data from API Responses

API responses often contain nested objects and arrays.

Example response:

```json
{
  "status": "success",
  "data": {
    "users": [
      {
        "id": 1,
        "name": "Alice",
        "email": "alice@example.com"
      },
      {
        "id": 2,
        "name": "Bob",
        "email": "bob@example.com"
      }
    ],
    "total": 2
  }
}
```

Extract all user names:

```bash
jq '.data.users[].name' response.json
```

Extract user IDs and emails:

```bash
jq '.data.users[] | {id, email}' response.json
```

Retrieve the total number of users:

```bash
jq '.data.total' response.json
```

Retrieve the first user's complete information:

```bash
jq '.data.users[0]' response.json
```

Use cURL and jq together:

```bash
curl -s https://api.example.com/users |
jq '.data.users[].name'
```

# 🗁 Selecting Data from Standard Input

jq can read JSON directly from standard input.

```bash
cat user.json | jq '.name'
```

You can also use a pipeline:

```bash
curl -s https://api.example.com/users |
jq '.[].name'
```

For a direct command without a file:

```bash
echo '{"name":"Alice","age":28}' |
jq '.name'
```

Output:

```json
"Alice"
```

# 🗁 Combining Selection with Other Filters

Selection becomes more powerful when combined with jq operators.

Extract every skill and convert it to uppercase:

```bash
jq '.skills[] | ascii_upcase' user.json
```

Select project names and create an array:

```bash
jq '[.projects[].name]' user.json
```

Create a summary object:

```bash
jq '{
  username: .name,
  department: .profile.department,
  skill_count: (.skills | length),
  project_count: (.projects | length)
}' user.json
```

Output:

```json
{
  "username": "Alice",
  "department": "Engineering",
  "skill_count": 3,
  "project_count": 2
}
```

# 🗁 Common jq Selection Operators

| Operator | Purpose | Example |
|---|---|---|
| `.` | Select entire input | `jq '.' file.json` |
| `.name` | Select object property | `jq '.name' file.json` |
| `.["key"]` | Select property using bracket notation | `jq '.["first name"]' file.json` |
| `.user.name` | Select nested property | `jq '.user.name' file.json` |
| `.[0]` | Select array element | `jq '.[0]' file.json` |
| `.[-1]` | Select last array element | `jq '.[-1]' file.json` |
| `.[1:3]` | Select array slice | `jq '.[1:3]' file.json` |
| `.[]` | Iterate over array elements | `jq '.[]' file.json` |
| `.[]?` | Optional array iteration | `jq '.[]?' file.json` |
| `{name}` | Construct object using shorthand | `jq '{name}' file.json` |
| `keys` | Retrieve object keys | `jq 'keys' file.json` |
| `values` | Retrieve object values | `jq 'values' file.json` |
| `length` | Calculate size | `jq 'length' file.json` |
| `first` | Select first stream result | `jq 'first' file.json` |
| `last` | Select last stream result | `jq 'last' file.json` |

# 🗁 Common Mistakes

**Using the wrong array index**

Incorrect:

```bash
jq '.skills[3]' user.json
```

There are only three elements, so index `3` is out of range.

Correct:

```bash
jq '.skills[2]' user.json
```

**Forgetting the array iterator**

Incorrect:

```bash
jq '.projects.name' user.json
```

Correct:

```bash
jq '.projects[].name' user.json
```

**Confusing strings and property names**

Incorrect:

```bash
jq '.["name]' user.json
```

Correct:

```bash
jq '.["name"]' user.json
```

**Using dot notation for a property containing spaces**

Incorrect:

```bash
jq '.first name' user.json
```

Correct:

```bash
jq '.["first name"]' user.json
```

**Expecting multiple selections to produce one array**

This expression:

```bash
jq '.id, .name' user.json
```

emits two separate results.

To construct an object:

```bash
jq '{id, name}' user.json
```

To construct an array:

```bash
jq '[.id, .name]' user.json
```

# 🗁 Best Practices

* Understand the JSON structure before writing complex filters.
* Use `.` to inspect unfamiliar JSON documents.
* Prefer direct property access for simple extraction.
* Use bracket notation for property names containing spaces or special characters.
* Remember that array indexes start at zero.
* Use `[]` to iterate over array elements.
* Use object construction to produce clean, predictable output.
* Use `--arg` and `--argjson` instead of manually interpolating shell variables into jq expressions.
* Use optional access when input structures may contain null or incompatible parent values.
* Test filters against representative API responses, including empty arrays and missing properties.
* Combine selection with other filters to avoid unnecessary processing in shell scripts.

# 🗁 Practical Exercises

**Exercise 1: Basic property selection**

Given:

```json
{
  "name": "Alice",
  "age": 28,
  "city": "Dhaka"
}
```

Tasks:

* Extract the name.
* Extract the age.
* Extract the city.
* Extract the name and city separately.

**Exercise 2: Nested object selection**

Given:

```json
{
  "employee": {
    "name": "Rahim",
    "department": "IT",
    "address": {
      "city": "Gazipur",
      "country": "Bangladesh"
    }
  }
}
```

Tasks:

* Extract the employee's name.
* Extract the department.
* Extract the city.
* Extract the country.

**Exercise 3: Array selection**

Given:

```json
{
  "languages": ["JavaScript", "Python", "PHP", "Go", "Rust"]
}
```

Tasks:

* Select the first language.
* Select the last language.
* Select the second and third languages.
* Extract every language separately.
* Count the languages.

**Exercise 4: Object construction**

Given:

```json
{
  "id": 10,
  "name": "Karim",
  "email": "karim@example.com",
  "department": "Development",
  "salary": 50000
}
```

Tasks:

* Create an object containing only `id` and `name`.
* Rename `department` to `team`.
* Create an object containing `name`, `email`, and `salary`.

**Exercise 5: API response selection**

Given:

```json
{
  "success": true,
  "result": {
    "products": [
      {
        "id": 1,
        "name": "Laptop",
        "price": 75000
      },
      {
        "id": 2,
        "name": "Keyboard",
        "price": 1500
      },
      {
        "id": 3,
        "name": "Mouse",
        "price": 800
      }
    ],
    "count": 3
  }
}
```

Tasks:

* Extract every product name.
* Extract every product price.
* Retrieve the first product.
* Create an array containing only product names.
* Create an array of objects containing each product's `name` and `price`.

# 🗁 Summary

jq provides a flexible set of filters for selecting data from JSON documents.

The most important selection techniques are:

* Object property access with `.property`.
* Nested property access with `.parent.child`.
* Bracket notation with `.["property name"]`.
* Array indexing with `[INDEX]`.
* Array slicing with `[START:END]`.
* Array iteration with `[]`.
* Object construction with `{key}` and `{new_key: .old_key}`.
* Dynamic property selection with `--arg`.
* Object inspection with `keys` and `values`.
* Data sizing with `length`.

These techniques form the foundation for filtering, transforming, and processing complex JSON data with jq.
