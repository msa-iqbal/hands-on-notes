# jq Fundamentals

jq is a command-line JSON processor designed to parse, query, filter, and transform structured JSON data.

It provides a powerful expression language that makes it possible to manipulate JSON without writing a separate application.

For developers and system administrators, jq is especially useful for:

* Extracting data from REST API responses.
* Processing application configuration files.
* Filtering structured logs.
* Transforming JSON datasets.
* Automating backend and DevOps workflows.
* Integrating JSON processing into Bash scripts.
* Working with Docker and Kubernetes command output.

This document introduces jq's architecture, syntax, filters, data types, expressions, input processing, and fundamental operations.

# 🗁 Understanding JSON

JSON (JavaScript Object Notation) is a lightweight data-interchange format used to represent structured information.

jq operates directly on JSON values.

### 🖆 JSON Example

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com",
  "age": 28,
  "active": true,
  "skills": [
    "JavaScript",
    "Python",
    "Docker"
  ],
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

### 🖆 JSON Structure

```mermaid
flowchart TD
    A["JSON Document"] --> B["Object"]
    B --> C["Properties"]
    C --> D["String"]
    C --> E["Number"]
    C --> F["Boolean"]
    C --> G["Array"]
    C --> H["Nested Object"]
    G --> I["Array Elements"]
    H --> J["Nested Properties"]
```

# 🗁 What Is jq?

jq is a filter-based processor.

It receives JSON input, evaluates a jq expression, and produces output.

### 🖆 Processing Architecture

```mermaid
flowchart LR
    A["Input Source"] --> B["JSON Parser"]
    B --> C["jq Filter Engine"]
    C --> D["JSON Output"]
    C --> E["Raw Text Output"]
```

Example:

```bash
echo '{"name":"Alice","age":28}' |
jq '.name'
```

Output:

```json
"Alice"
```

The filter `.name` selects the `name` property from the input object.

# 🗁 Installation

### 🖆 Ubuntu and Debian

```bash
sudo apt update
sudo apt install jq
```

### 🖆 Fedora

```bash
sudo dnf install jq
```

### 🖆 Arch Linux

```bash
sudo pacman -S jq
```

### 🖆 macOS

```bash
brew install jq
```

### 🖆 Windows

```powershell
winget install jqlang.jq
```

### 🖆 Verify Installation

```bash
jq --version
```

Example:

```text
jq-1.7.1
```

The exact version depends on the installed package.

# 🗁 jq Command Syntax

### 🖆 General Syntax

```bash
jq [options] 'filter' [file...]
```

| Component | Description |
|---|---|
| `jq` | Starts the JSON processor |
| `options` | Controls input and output behavior |
| `filter` | jq expression applied to input |
| `file` | One or more input files |

### 🖆 Basic Example

```bash
jq '.name' user.json
```

### 🖆 Read from Standard Input

```bash
cat user.json | jq '.name'
```

### 🖆 Process Multiple JSON Files

```bash
jq '.name' user1.json user2.json
```

jq processes the JSON input values from the supplied files in sequence.

### 🖆 Read Inline JSON

```bash
echo '{"name":"Alice","age":28}' |
jq '.'
```

### 🖆 Read JSON from an API

```bash
curl -sS https://jsonplaceholder.typicode.com/users |
jq '.'
```

# 🗁 jq Filters

A filter describes how jq should process its input.

Filters can:

* Select values.
* Extract properties.
* Iterate over arrays.
* Construct new objects.
* Perform calculations.
* Apply conditions.
* Combine multiple operations.

### 🖆 Identity Filter

The identity filter `.` returns the complete input value.

```bash
echo '{"name":"Alice","age":28}' |
jq '.'
```

### 🖆 Property Filter

```bash
echo '{"name":"Alice","age":28}' |
jq '.name'
```

Output:

```json
"Alice"
```

### 🖆 Multiple Property Selection

```bash
echo '{"name":"Alice","age":28,"active":true}' |
jq '.name, .age'
```

Output:

```json
"Alice"
28
```

### 🖆 Nested Property Selection

```bash
echo '{
  "user": {
    "profile": {
      "name": "Alice"
    }
  }
}' |
jq '.user.profile.name'
```

Output:

```json
"Alice"
```

### 🖆 Array Element Selection

```bash
echo '{"skills":["JavaScript","Python","Docker"]}' |
jq '.skills[0]'
```

Output:

```json
"JavaScript"
```

### 🖆 Array Iteration

```bash
echo '{"skills":["JavaScript","Python","Docker"]}' |
jq '.skills[]'
```

Output:

```json
"JavaScript"
"Python"
"Docker"
```

# 🗁 JSON Data Types

jq supports all standard JSON data types.

### 🖆 Object

An object contains key-value pairs.

```json
{
  "name": "Alice",
  "age": 28
}
```

Select an object property:

```bash
jq '.name' user.json
```

### 🖆 Array

An array contains an ordered collection of values.

```json
[
  "JavaScript",
  "Python",
  "Docker"
]
```

Select the first element:

```bash
jq '.[0]' skills.json
```

### 🖆 String

A string represents textual data.

```json
"Alice"
```

### 🖆 Number

Numbers can be integers or decimal values.

```json
28
```

```json
99.95
```

### 🖆 Boolean

Boolean values are `true` or `false`.

```json
true
```

### 🖆 Null

`null` represents the absence of a value.

```json
null
```

# 🗁 Inspecting JSON Types

The `type` filter identifies the type of a JSON value.

### 🖆 Inspect an Entire Document

```bash
jq 'type' user.json
```

For an object, the result is:

```json
"object"
```

### 🖆 Inspect a Property

```bash
jq '.age | type' user.json
```

Output:

```json
"number"
```

### 🖆 Inspect an Array

```bash
jq '.skills | type' user.json
```

Output:

```json
"array"
```

### 🖆 Inspect Individual Array Elements

```bash
jq '.skills[] | type' user.json
```

### 🖆 Check a Property's Type

```bash
jq '.active | type == "boolean"' user.json
```

Output:

```json
true
```

# 🗁 Understanding jq Expressions

jq expressions are built from filters and operators.

### 🖆 Property Access

```bash
jq '.name' user.json
```

### 🖆 Array Indexing

```bash
jq '.skills[1]' user.json
```

### 🖆 Pipe Operator

The pipe operator `|` passes the output of one filter into another.

```bash
jq '.skills | length' user.json
```

Output:

```json
3
```

### 🖆 Comma Operator

The comma operator produces multiple outputs.

```bash
jq '.name, .email' user.json
```

### 🖆 Array Construction

Use square brackets to collect filter outputs into an array.

```bash
jq '[.skills[]]' user.json
```

### 🖆 Object Construction

Create a new object:

```bash
jq '{
  username: .name,
  contact: .email
}' user.json
```

# 🗁 Input Processing

jq can read JSON from different sources.

### 🖆 Read from a File

```bash
jq '.' data.json
```

### 🖆 Read from Standard Input

```bash
cat data.json | jq '.'
```

### 🖆 Read from Echo

```bash
echo '{"status":"success"}' | jq '.'
```

### 🖆 Read from cURL

```bash
curl -sS https://api.example.com/status |
jq '.'
```

### 🖆 Read from a Here-Document

```bash
jq '.' <<'EOF'
{
  "application": "Backend API",
  "version": "1.0.0",
  "enabled": true
}
EOF
```

### 🖆 Read Multiple JSON Documents

When multiple valid JSON values appear in the input stream, jq processes them individually.

```bash
printf '%s\n' \
  '{"id":1}' \
  '{"id":2}' \
  '{"id":3}' |
jq '.id'
```

Output:

```text
1
2
3
```

### 🖆 Slurp Multiple JSON Values into an Array

Use `-s` to collect all input JSON values into one array before applying the filter.

```bash
printf '%s\n' \
  '{"id":1}' \
  '{"id":2}' \
  '{"id":3}' |
jq -s '.'
```

Output:

```json
[
  {
    "id": 1
  },
  {
    "id": 2
  },
  {
    "id": 3
  }
]
```

# 🗁 Output Formatting

jq provides several options for controlling output.

### 🖆 Pretty-Printed Output

```bash
jq '.' data.json
```

### 🖆 Compact JSON Output

Use `-c`:

```bash
jq -c '.' data.json
```

Example:

```json
{"name":"Alice","age":28}
```

### 🖆 Raw String Output

Use `-r`:

```bash
jq -r '.name' user.json
```

Output:

```text
Alice
```

### 🖆 Sort Object Keys

Use `-S`:

```bash
jq -S '.' user.json
```

This sorts object keys in the output.

### 🖆 Disable Colored Output

```bash
jq -M '.' user.json
```

### 🖆 Enable Colored Output

```bash
jq -C '.' user.json
```

### 🖆 Output Multiple Values

```bash
jq '.name, .email, .age' user.json
```

Each result is emitted as a separate JSON value.

# 🗁 Error Handling Fundamentals

jq reports errors when input JSON is invalid or when a filter performs an unsupported operation.

### 🖆 Invalid JSON

```bash
echo '{"name":"Alice"' | jq '.'
```

The missing closing brace causes a parsing error.

### 🖆 Missing Property

```bash
echo '{"name":"Alice"}' |
jq '.email'
```

Output:

```json
null
```

A missing object property normally evaluates to `null`.

### 🖆 Accessing a Property on Null

```bash
echo '{"user":null}' |
jq '.user.name'
```

This produces an error because the property access attempts to operate on `null`.

Use optional access when null values are expected:

```bash
echo '{"user":null}' |
jq '.user?.name'
```

Output:

```json
null
```

### 🖆 Validate JSON Without Producing Output

```bash
jq empty data.json
```

This command checks whether the input contains valid JSON.

### 🖆 Use jq Exit Status

```bash
jq -e '.active == true' user.json
```

The `-e` option adjusts the exit status based on the final output:

* Exit status `0` for a result other than `false` or `null`.
* Exit status `1` when the final result is `false` or `null`.
* Exit status `4` when no valid result is produced.
* Parsing and runtime errors also produce nonzero exit statuses.

# 🗁 jq and Shell Integration

jq is commonly used inside Bash scripts to extract and transform JSON data.

### 🖆 Extract a Value into a Variable

```bash
#!/usr/bin/env bash

NAME=$(jq -r '.name' user.json)

echo "Name: $NAME"
```

### 🖆 Extract a Nested Value

```bash
#!/usr/bin/env bash

CITY=$(jq -r '.address.city' user.json)

echo "City: $CITY"
```

### 🖆 Read Array Elements

```bash
#!/usr/bin/env bash

jq -r '.skills[]' user.json |
while IFS= read -r skill; do
    printf 'Skill: %s\n' "$skill"
done
```

For arbitrary JSON strings containing newlines, tabs, or other special characters, use a structured interchange method such as JSON Lines rather than assuming one line always represents one complete string value.

### 🖆 Pass a Shell Variable to jq

Use `--arg`:

```bash
NAME="Alice"

jq --arg name "$NAME" \
  '.name = $name' user.json
```

### 🖆 Pass a JSON Value to jq

Use `--argjson`:

```bash
AGE=30

jq --argjson age "$AGE" \
  '.age = $age' user.json
```

### 🖆 Generate JSON Without Input

Use `-n`:

```bash
jq -n '{
  application: "Backend API",
  version: "1.0.0",
  enabled: true
}'
```

# 🗁 Practical Example: User Management Data

Create `users.json`:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "role": "admin",
    "active": true,
    "salary": 70000
  },
  {
    "id": 2,
    "name": "Bob",
    "email": "bob@example.com",
    "role": "developer",
    "active": true,
    "salary": 60000
  },
  {
    "id": 3,
    "name": "Charlie",
    "email": "charlie@example.com",
    "role": "developer",
    "active": false,
    "salary": 45000
  }
]
```

### 🖆 Display All Users

```bash
jq '.' users.json
```

### 🖆 Extract User Names

```bash
jq '.[].name' users.json
```

### 🖆 Extract Names Without Quotes

```bash
jq -r '.[].name' users.json
```

### 🖆 Count Users

```bash
jq 'length' users.json
```

### 🖆 Extract Admin Users

```bash
jq '.[] | select(.role == "admin")' users.json
```

### 🖆 Display Active Users

```bash
jq '.[] | select(.active == true)' users.json
```

### 🖆 Extract User Names and Roles

```bash
jq '.[] | {
  name,
  role
}' users.json
```

### 🖆 Calculate Total Salary

```bash
jq '[.[].salary] | add' users.json
```

### 🖆 Calculate Average Salary

```bash
jq '[.[].salary] | add / length' users.json
```

# 🗁 Common jq Operators

| Operator | Purpose |
|---|---|
| `.` | Identity filter |
| `.name` | Object property access |
| `.[]` | Iterate through array elements or object values |
| `[0]` | Array indexing |
| `\|` | Pipe output into another filter |
| `,` | Produce multiple outputs |
| `[]` | Collect filter outputs into an array |
| `{}` | Construct an object |
| `+` | Addition or compatible value combination |
| `-` | Subtraction |
| `*` | Multiplication or object multiplication |
| `/` | Division |
| `%` | Modulo |
| `==` | Equality comparison |
| `!=` | Inequality comparison |
| `>` | Greater-than comparison |
| `<` | Less-than comparison |
| `and` | Logical AND |
| `or` | Logical OR |
| `not` | Logical negation |
| `//` | Alternative operator |
| `?` | Optional error suppression |

# 🗁 Important jq Options

| Option | Description |
|---|---|
| `-r` | Output raw strings |
| `-c` | Produce compact JSON |
| `-n` | Use null as input |
| `-s` | Collect all input values into an array |
| `-e` | Set exit status based on the final output |
| `-S` | Sort object keys |
| `-R` | Read input as raw strings |
| `-M` | Disable color |
| `-C` | Enable color |
| `-f` | Read filter from a file |
| `--arg` | Pass a string variable |
| `--argjson` | Pass a JSON value |
| `--slurpfile` | Load JSON values from a file |
| `--rawfile` | Load a file as a raw string |

# 🗁 Best Practices

* Understand the JSON structure before writing complex filters.
* Use `jq '.'` to inspect unfamiliar JSON.
* Prefer structural filters over text-based parsing.
* Use `-r` when extracting strings for shell commands.
* Use `--arg` for shell strings and `--argjson` for JSON values.
* Handle missing properties and null values deliberately.
* Use `jq -e` when the result determines script success.
* Validate JSON files using `jq empty`.
* Use `-c` when compact output is required.
* Use `-S` when stable object key ordering is useful.
* Quote jq expressions with single quotes in Bash.
* Avoid manually building JSON strings through shell concatenation.
* Use `set -euo pipefail` carefully in automation scripts and handle expected failures explicitly.

# 🗁 Exercises

### 🖆 Beginner

* Install jq and check its version.
* Create a JSON file containing user information.
* Display the complete JSON document.
* Extract a property from an object.
* Display the first element of an array.
* Print all array elements using `.[]`.
* Inspect the type of a JSON value.

### 🖆 Intermediate

* Extract a nested property.
* Read JSON from an API using cURL.
* Convert pretty JSON into compact JSON.
* Generate a new object containing selected properties.
* Read multiple JSON documents using `-s`.
* Validate JSON using `jq empty`.
* Pass shell variables using `--arg` and `--argjson`.

### 🖆 Advanced

* Create a Bash script that reads a JSON configuration file.
* Extract application settings into shell variables.
* Generate a JSON document dynamically.
* Process multiple API response records.
* Use jq's exit status in an automated health check.
* Create a JSON-to-CSV transformation workflow.

# 🗁 Knowledge Check

* What is jq, and why is it useful?
* What is the purpose of the identity filter `.`?
* What is the difference between `.name` and `.skills[]`?
* What does the pipe operator do?
* What is the difference between `-r` and `-c`?
* How does jq handle a missing object property?
* What is the purpose of `-s`?
* How can you pass a Bash string into jq?
* What is the difference between `--arg` and `--argjson`?
* How can you validate JSON without printing it?
* What does the `-e` option do?
* How can jq be integrated into API automation?

# 🗁 References

* [jq Official Website](https://jqlang.org/)
* [jq Manual](https://jqlang.org/manual/)
* [jq GitHub Repository](https://github.com/jqlang/jq)
* [jq Download and Installation](https://jqlang.org/download/)
* [JSON Specification — RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)
* [Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
