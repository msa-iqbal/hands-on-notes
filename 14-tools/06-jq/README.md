# jq

`jq` is a lightweight and powerful command-line JSON processor. It allows developers and system administrators to parse, filter, transform, extract, and manipulate JSON data directly from the terminal.

It is particularly useful when working with:

* REST APIs and HTTP responses.
* JSON configuration files.
* Application logs and monitoring data.
* Docker and Kubernetes output.
* Shell scripting and automation.
* Data transformation pipelines.
* CI/CD workflows.

Unlike text-processing tools such as `grep`, `sed`, and `awk`, jq understands JSON structures, including objects, arrays, strings, numbers, booleans, and null values.

# 🗁 What Is jq?

jq processes JSON input using a filter expression and produces JSON or formatted output.

### 🖆 Basic Processing Flow

```mermaid
flowchart LR
    A["JSON Input"] --> B["jq Filter"]
    B --> C["JSON Processing"]
    C --> D["Filtered or Transformed Output"]
```

### 🖆 Example JSON Input

Create a file named `user.json`:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com",
  "active": true,
  "skills": ["JavaScript", "Python", "Docker"]
}
```

Display the JSON using jq:

```bash
jq '.' user.json
```

Output:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com",
  "active": true,
  "skills": [
    "JavaScript",
    "Python",
    "Docker"
  ]
}
```

# 🗁 Key Features

* Parse and validate JSON input.
* Extract individual object properties.
* Filter arrays based on conditions.
* Transform JSON objects and arrays.
* Create new JSON structures.
* Perform calculations on numeric data.
* Process nested JSON documents.
* Combine multiple filters using pipes.
* Generate compact or raw output.
* Integrate JSON processing into shell scripts.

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

Using Homebrew:

```bash
brew install jq
```

### 🖆 Windows

Using Winget:

```powershell
winget install jqlang.jq
```

Using Chocolatey:

```powershell
choco install jq
```

### 🖆 Verify Installation

```bash
jq --version
```

Example:

```text
jq-1.7.1
```

The displayed version depends on the installed package.

# 🗁 Basic Usage

### 🖆 General Syntax

```bash
jq [options] 'filter' [file...]
```

Components:

| Component | Description |
|---|---|
| `jq` | Command-line JSON processor |
| `options` | Optional processing flags |
| `filter` | Expression describing the operation |
| `file` | Input JSON file |

### 🖆 Process a JSON File

```bash
jq '.' data.json
```

### 🖆 Process JSON from Standard Input

```bash
cat data.json | jq '.'
```

### 🖆 Process API Response

```bash
curl -sS https://api.example.com/users | jq '.'
```

### 🖆 Process Inline JSON

```bash
echo '{"name":"Alice","age":25}' | jq '.'
```

### 🖆 Compact JSON Output

```bash
jq -c '.' data.json
```

Example:

```json
{"name":"Alice","age":25}
```

### 🖆 Raw String Output

```bash
jq -r '.name' data.json
```

Output:

```text
Alice
```

### 🖆 Display Only JSON Values

```bash
jq -r '.skills[]' user.json
```

Output:

```text
JavaScript
Python
Docker
```

# 🗁 JSON Data Types

jq understands the standard JSON data types.

| JSON type | Example |
|---|---|
| Object | `{"name":"Alice"}` |
| Array | `["JavaScript","Python"]` |
| String | `"Alice"` |
| Number | `25` |
| Boolean | `true` |
| Null | `null` |

### 🖆 Inspect the JSON Type

```bash
jq 'type' user.json
```

### 🖆 Check Whether a Value Is a String

```bash
jq '.name | type == "string"' user.json
```

### 🖆 Check Whether a Value Is an Array

```bash
jq '.skills | type == "array"' user.json
```

# 🗁 Important jq Concepts

### 🖆 Filters

A filter determines which part of the input JSON should be selected or transformed.

Example:

```bash
jq '.name' user.json
```

### 🖆 Pipes

Pipes pass the output of one filter into another filter.

```bash
jq '.skills | length' user.json
```

### 🖆 Iteration

The `[]` operator iterates through array elements.

```bash
jq '.skills[]' user.json
```

### 🖆 Object Construction

jq can create new objects from existing data.

```bash
jq '{username: .name, contact: .email}' user.json
```

### 🖆 Conditional Processing

jq supports conditional expressions.

```bash
jq 'if .active then "Enabled" else "Disabled" end' user.json
```

# 🗁 Working with API Responses

jq is frequently used with REST APIs to extract useful information from large JSON responses.

### 🖆 Example API Request

```bash
curl -sS https://jsonplaceholder.typicode.com/users |
jq '.'
```

### 🖆 Extract User Names

```bash
curl -sS https://jsonplaceholder.typicode.com/users |
jq '.[].name'
```

### 🖆 Extract Email Addresses

```bash
curl -sS https://jsonplaceholder.typicode.com/users |
jq -r '.[].email'
```

### 🖆 Extract Selected Fields

```bash
curl -sS https://jsonplaceholder.typicode.com/users |
jq '.[] | {id, name, email}'
```

### 🖆 Count API Records

```bash
curl -sS https://jsonplaceholder.typicode.com/users |
jq 'length'
```

# 🗁 jq in Shell Scripting

jq is useful for converting structured JSON data into shell-friendly output.

### 🖆 Read a JSON Property into a Variable

```bash
#!/usr/bin/env bash

USER_NAME=$(jq -r '.name' user.json)

echo "User: $USER_NAME"
```

### 🖆 Read Multiple Values

```bash
#!/usr/bin/env bash

jq -r '"Name: \(.name), Email: \(.email)"' user.json
```

### 🖆 Loop Through JSON Array Elements

```bash
#!/usr/bin/env bash

jq -r '.skills[]' user.json |
while IFS= read -r skill; do
    echo "Skill: $skill"
done
```

### 🖆 Pass Shell Variables into jq

Use `--arg` for string values:

```bash
NAME="Alice"

jq --arg name "$NAME" \
  '.name = $name' user.json
```

Use `--argjson` for JSON values:

```bash
AGE=30

jq --argjson age "$AGE" \
  '.age = $age' user.json
```

### 🖆 Generate JSON from Shell Variables

```bash
NAME="Alice"
EMAIL="alice@example.com"

jq -n \
  --arg name "$NAME" \
  --arg email "$EMAIL" \
  '{
    name: $name,
    email: $email
  }'
```

# 🗁 Common jq Options

| Option | Description |
|---|---|
| `-r` | Output strings without JSON quotation marks |
| `-c` | Produce compact JSON output |
| `-n` | Start with null input instead of reading standard input |
| `-s` | Read all input JSON values into an array |
| `-e` | Set exit status according to the final output value |
| `-S` | Sort object keys |
| `-R` | Read input as raw strings instead of JSON |
| `-M` | Disable colored output |
| `-C` | Enable colored output |
| `-f` | Read filter expression from a file |
| `--arg` | Pass a string variable into the filter |
| `--argjson` | Pass a JSON value into the filter |
| `--slurpfile` | Read JSON values from a file into an array variable |
| `--rawfile` | Read a file as a raw string variable |
| `--version` | Display jq version |

# 🗁 Common Use Cases

### 🖆 Extract Configuration Values

```bash
jq -r '.database.host' config.json
```

### 🖆 Read Application Settings

```bash
jq '{
  environment: .environment,
  debug: .debug,
  port: .server.port
}' config.json
```

### 🖆 Filter Active Users

```bash
jq '.[] | select(.active == true)' users.json
```

### 🖆 Generate a CSV File

```bash
jq -r '.[] | [.id, .name, .email] | @csv' users.json
```

### 🖆 Format JSON for Readability

```bash
jq '.' data.json
```

### 🖆 Sort JSON Object Keys

```bash
jq -S '.' data.json
```

### 🖆 Validate JSON

```bash
jq empty data.json
```

A successful command produces no output and returns a successful exit status. Invalid JSON produces an error.

# 🗁 jq Learning Path

```mermaid
flowchart TD
    A["jq Fundamentals"] --> B["Selecting Data"]
    B --> C["Filtering"]
    C --> D["Transforming Data"]
    D --> E["Arrays and Objects"]
    E --> F["Pipes"]
    F --> G["Functions"]
    G --> H["Formatting Output"]
    H --> I["Practical Examples"]
```

# 🗁 Best Practices

* Use `jq -r` when extracting strings for shell variables.
* Use `--arg` instead of manually constructing jq expressions with shell interpolation.
* Use `--argjson` for numbers, booleans, arrays, and objects.
* Validate JSON input before processing when necessary.
* Prefer structural JSON filters over regular expressions.
* Use `jq -e` when the command's result should determine script success.
* Use `jq -c` when compact JSON is required.
* Use `jq -S` when deterministic key ordering is useful.
* Handle missing and null properties explicitly.
* Quote jq filters with single quotes in Bash to avoid unwanted shell expansion.
* Avoid using line-based shell parsing for arbitrary JSON strings.
* Check exit codes in automation scripts.

# 🗁 Exercises

### 🖆 Beginner

* Install jq and verify its version.
* Format a JSON file.
* Extract a string property.
* Display all values in an array.
* Count the elements in an array.
* Output compact JSON.

### 🖆 Intermediate

* Extract nested object properties.
* Filter an array using `select`.
* Generate a new object from existing fields.
* Convert JSON records into CSV.
* Read JSON data from an API using cURL.
* Pass shell variables into jq using `--arg`.

### 🖆 Advanced

* Build a shell script that reads API data and generates a report.
* Filter users based on multiple conditions.
* Transform nested JSON into a flat structure.
* Validate JSON files in a CI/CD workflow.
* Generate JSON configuration dynamically from environment variables.

# 🗁 References

* [jq Official Website](https://jqlang.org/)
* [jq Manual](https://jqlang.org/manual/)
* [jq GitHub Repository](https://github.com/jqlang/jq)
* [jq Download and Installation](https://jqlang.org/download/)
* [JSON Specification — RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)
* [cURL Documentation](https://curl.se/docs/)
