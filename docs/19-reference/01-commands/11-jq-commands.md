# jq Commands

`jq` is a lightweight command-line JSON processor used to parse, filter, transform, and manipulate JSON data.

It is particularly useful for:

* Reading and formatting JSON files.
* Extracting specific JSON properties.
* Filtering arrays and objects.
* Transforming JSON structures.
* Modifying JSON values.
* Processing REST API responses.
* Working with nested JSON objects.
* Automating JSON processing in shell scripts.
* Integrating JSON data into CI/CD pipelines.

Unlike traditional text-processing tools, `jq` understands JSON structures, including objects, arrays, strings, numbers, booleans, and null values.

# 🗁 Installation

Check whether jq is installed:

```bash
jq --version
```

Install on Debian or Ubuntu:

```bash
sudo apt update
sudo apt install jq
```

Install on Fedora:

```bash
sudo dnf install jq
```

Install on Arch Linux:

```bash
sudo pacman -S jq
```

Install on macOS using Homebrew:

```bash
brew install jq
```

Install on Windows using winget:

```powershell
winget install jqlang.jq
```

Install on Windows using Chocolatey:

```powershell
choco install jq
```

Verify the installation:

```bash
jq --version
```

# 🗁 Basic Syntax

```bash
jq [OPTIONS] FILTER [FILE...]
```

General structure:

```bash
jq '.property' file.json
```

| Component | Description |
|---|---|
| `jq` | JSON processor |
| `OPTIONS` | Controls input and output behavior |
| `FILTER` | Expression describing the operation |
| `FILE` | JSON input file |

Example `user.json`:

```json
{
  "id": 101,
  "name": "Alice",
  "role": "Developer",
  "active": true
}
```

Print the entire JSON document:

```bash
jq '.' user.json
```

Extract the name:

```bash
jq '.name' user.json
```

Output:

```json
"Alice"
```

Print the value without JSON quotation marks:

```bash
jq -r '.name' user.json
```

Output:

```text
Alice
```

# 🗁 Understanding JSON Data Types

jq supports standard JSON data types.

| JSON Type | Example |
|---|---|
| Object | `{"name":"Alice"}` |
| Array | `[10,20,30]` |
| String | `"Hello"` |
| Number | `100` |
| Boolean | `true` |
| Null | `null` |

Create JSON values directly:

```bash
jq -n '{
  name: "Alice",
  age: 25,
  active: true,
  skills: ["JavaScript", "Python"]
}'
```

The `-n` option runs the filter without reading standard input.

# 🗁 Accessing Object Properties

Use `.property` to access an object property.

```bash
jq '.name' user.json
```

Access multiple properties:

```bash
jq '.name, .role' user.json
```

Access nested properties:

```bash
jq '.address.city' user.json
```

Use bracket notation for property names containing special characters:

```bash
jq '.["first-name"]' user.json
```

Access a property containing spaces:

```bash
jq '.["user email"]' user.json
```

Access a property with a dynamically selected name:

```bash
jq --arg key "name" '.[$key]' user.json
```

# 🗁 Working with Nested Objects

Example `user.json`:

```json
{
  "id": 101,
  "name": "Alice",
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh",
    "postalCode": "1207"
  },
  "department": {
    "name": "Engineering",
    "manager": "John"
  }
}
```

Extract the city:

```bash
jq '.address.city' user.json
```

Extract the country:

```bash
jq '.address.country' user.json
```

Extract the department name:

```bash
jq '.department.name' user.json
```

Extract multiple nested properties:

```bash
jq '{
  name: .name,
  city: .address.city,
  department: .department.name
}' user.json
```

# 🗁 Working with Arrays

Example `users.json`:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "role": "Developer"
  },
  {
    "id": 2,
    "name": "Bob",
    "role": "Designer"
  },
  {
    "id": 3,
    "name": "Charlie",
    "role": "Administrator"
  }
]
```

Print the complete array:

```bash
jq '.' users.json
```

Access the first element:

```bash
jq '.[0]' users.json
```

Access the second element:

```bash
jq '.[1]' users.json
```

Access the last element:

```bash
jq '.[-1]' users.json
```

Access a property of the first element:

```bash
jq '.[0].name' users.json
```

Get the number of elements:

```bash
jq 'length' users.json
```

# 🗁 Iterating Over Arrays

Use `.[]` to iterate over array elements.

```bash
jq '.[]' users.json
```

Print all user names:

```bash
jq '.[].name' users.json
```

Print all user roles:

```bash
jq '.[].role' users.json
```

Extract multiple fields from every object:

```bash
jq '.[] | {id, name}' users.json
```

Generate a list of names:

```bash
jq '[.[] | .name]' users.json
```

The brackets collect the generated results into a new JSON array.

# 🗁 Array Slicing

Extract elements using array slices.

Get the first two elements:

```bash
jq '.[0:2]' users.json
```

Get elements from index 1 to index 3:

```bash
jq '.[1:3]' users.json
```

Get all elements except the first:

```bash
jq '.[1:]' users.json
```

Get all elements except the last:

```bash
jq '.[:-1]' users.json
```

# 🗁 Filtering Arrays

Use `select()` to filter elements based on conditions.

Find users with the role `Developer`:

```bash
jq '.[] | select(.role == "Developer")' users.json
```

Find users with ID greater than 1:

```bash
jq '.[] | select(.id > 1)' users.json
```

Find administrators:

```bash
jq '.[] | select(.role == "Administrator")' users.json
```

Find users whose names start with `A`:

```bash
jq '.[] | select(.name | startswith("A"))' users.json
```

Find users whose names contain `li`:

```bash
jq '.[] | select(.name | contains("li"))' users.json
```

Find users with multiple conditions:

```bash
jq '.[] | select(.id > 1 and .role == "Designer")' users.json
```

# 🗁 Comparison Operators

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `and` | Logical AND |
| `or` | Logical OR |
| `not` | Logical NOT |

Examples:

```bash
jq '.[] | select(.id >= 2)' users.json
jq '.[] | select(.role != "Developer")' users.json
jq '.[] | select(.id > 1 and .id < 3)' users.json
jq '.[] | select(.role == "Developer" or .role == "Designer")' users.json
jq '.[] | select(.active | not)' users.json
```

# 🗁 Selecting Multiple Properties

Use object construction to select specific fields.

```bash
jq '.[] | {id, name}' users.json
```

Rename selected properties:

```bash
jq '.[] | {
  user_id: .id,
  username: .name,
  user_role: .role
}' users.json
```

Select nested properties:

```bash
jq '.[] | {
  name,
  city: .address.city
}' users.json
```

Create a new array containing selected properties:

```bash
jq '[.[] | {
  id,
  name,
  role
}]' users.json
```

# 🗁 Raw Output

Use `-r` to print strings without JSON quotation marks.

```bash
jq -r '.name' user.json
```

Print all names:

```bash
jq -r '.[].name' users.json
```

Print multiple values as plain text:

```bash
jq -r '.[] | "\(.id) \(.name) \(.role)"' users.json
```

Output:

```text
1 Alice Developer
2 Bob Designer
3 Charlie Administrator
```

Raw output is especially useful when passing extracted values into shell scripts.

# 🗁 Compact JSON Output

Use `-c` to produce compact JSON output.

```bash
jq -c '.' user.json
```

Instead of pretty-printed JSON, the result appears on one line.

Compact output is useful for:

* Processing JSON in shell pipelines.
* Producing newline-delimited JSON records.
* Reducing unnecessary whitespace.
* Passing JSON between command-line tools.

# 🗁 Pretty-Printed JSON

By default, jq formats JSON with indentation.

```bash
jq '.' data.json
```

Use `--indent` to specify indentation width:

```bash
jq --indent 4 '.' data.json
```

Use compact output when formatting is not required:

```bash
jq -c '.' data.json
```

# 🗁 Sorting Arrays

Sort a numeric array:

```bash
jq 'sort' numbers.json
```

Sort an array of objects by a property:

```bash
jq 'sort_by(.name)' users.json
```

Sort by ID:

```bash
jq 'sort_by(.id)' users.json
```

Sort by ID in descending order:

```bash
jq 'sort_by(.id) | reverse' users.json
```

Sort by multiple properties:

```bash
jq 'sort_by(.role, .name)' users.json
```

# 🗁 Unique Values

Use `unique` to remove duplicate values from an array.

```bash
jq 'unique' values.json
```

Get unique roles:

```bash
jq '[.[].role] | unique' users.json
```

Get unique names:

```bash
jq '[.[].name] | unique' users.json
```

Use `unique_by()` to remove duplicate objects based on a property:

```bash
jq 'unique_by(.id)' users.json
```

`unique` sorts its result. If original ordering must be preserved, use a different approach, such as tracking previously encountered values.

# 🗁 Array Length and Aggregation

Get the number of elements:

```bash
jq 'length' users.json
```

Count users:

```bash
jq '[.[]] | length' users.json
```

Count developers:

```bash
jq '[.[] | select(.role == "Developer")] | length' users.json
```

Calculate the sum of numeric values:

```bash
jq '[.[] | .price] | add' products.json
```

Calculate the average:

```bash
jq '[.[] | .price] | add / length' products.json
```

For potentially empty arrays, use a condition to avoid division by zero:

```bash
jq '
  [.[] | .price] as $prices
  | if ($prices | length) > 0
    then ($prices | add) / ($prices | length)
    else null
    end
' products.json
```

# 🗁 String Functions

jq provides several built-in string functions.

| Function | Description |
|---|---|
| `length` | Returns string length |
| `ascii_downcase` | Converts ASCII characters to lowercase |
| `ascii_upcase` | Converts ASCII characters to uppercase |
| `contains(value)` | Checks whether a value is contained |
| `startswith(value)` | Checks the beginning of a string |
| `endswith(value)` | Checks the end of a string |
| `split(separator)` | Splits a string |
| `join(separator)` | Joins array elements |
| `ltrimstr(value)` | Removes a matching prefix |
| `rtrimstr(value)` | Removes a matching suffix |
| `gsub(regex; replacement)` | Replaces all matching occurrences |
| `sub(regex; replacement)` | Replaces the first matching occurrence |
| `test(regex)` | Tests a regular expression |

Examples:

Get string length:

```bash
jq '.name | length' user.json
```

Convert to uppercase:

```bash
jq '.name | ascii_upcase' user.json
```

Convert to lowercase:

```bash
jq '.name | ascii_downcase' user.json
```

Check whether a string contains text:

```bash
jq '.name | contains("Ali")' user.json
```

Replace text:

```bash
jq '.name | gsub("Alice"; "Bob")' user.json
```

Remove a prefix:

```bash
jq '.name | ltrimstr("Mr. ")' user.json
```

Test a string against a regular expression:

```bash
jq '.email | test("@example\\.com$")' user.json
```

# 🗁 String Interpolation

Use `\()` to insert values into strings.

```bash
jq '.[] | "User: \(.name), Role: \(.role)"' users.json
```

Create a formatted message:

```bash
jq '.[] | "User \(.id) is \(.name)"' users.json
```

Combine values with text:

```bash
jq '"Welcome \(.name) from \(.address.city)"' user.json
```

String interpolation is useful for generating readable output and shell-friendly reports.

# 🗁 Creating JSON Objects

Use object construction to generate new JSON objects.

```bash
jq -n '{
  id: 101,
  name: "Alice",
  role: "Developer"
}'
```

Create an object using variables:

```bash
jq -n \
  --arg name "Alice" \
  --arg role "Developer" \
  '{
    name: $name,
    role: $role
  }'
```

Create a JSON object containing a numeric value:

```bash
jq -n \
  --arg name "Alice" \
  --argjson age 25 \
  '{
    name: $name,
    age: $age
  }'
```

Use `--arg` for string values and `--argjson` when the supplied argument is already valid JSON.

# 🗁 Adding Properties

Use object construction to add new properties.

```bash
jq '. + {active: true}' user.json
```

Add multiple properties:

```bash
jq '. + {
  active: true,
  verified: false
}' user.json
```

Add a nested property:

```bash
jq '. + {
  metadata: {
    source: "api",
    version: 1
  }
}' user.json
```

# 🗁 Updating Properties

Use `|=` to update an existing property.

Change the user's name:

```bash
jq '.name |= "Bob"' user.json
```

Increment an age:

```bash
jq '.age |= . + 1' user.json
```

Convert a name to uppercase:

```bash
jq '.name |= ascii_upcase' user.json
```

Update a nested property:

```bash
jq '.address.city |= "Chattogram"' user.json
```

Update a property in every array element:

```bash
jq 'map(.active = true)' users.json
```

# 🗁 Deleting Properties

Use `del()` to remove object properties.

Remove the email property:

```bash
jq 'del(.email)' user.json
```

Remove multiple properties:

```bash
jq 'del(.email, .password)' user.json
```

Remove a nested property:

```bash
jq 'del(.address.postalCode)' user.json
```

Remove a property from every array element:

```bash
jq 'map(del(.password))' users.json
```

# 🗁 Mapping Arrays

Use `map()` to transform every array element.

Extract names:

```bash
jq 'map(.name)' users.json
```

Increase every price by 10 percent:

```bash
jq 'map(.price *= 1.10)' products.json
```

Add a status property:

```bash
jq 'map(. + {status: "active"})' users.json
```

Remove unnecessary properties:

```bash
jq 'map(del(.password, .token))' users.json
```

# 🗁 Flattening Arrays

Use `flatten` to flatten nested arrays.

Example:

```json
[
  [1, 2],
  [3, 4],
  [5, [6, 7]]
]
```

Flatten all levels:

```bash
jq 'flatten' nested.json
```

Flatten one level:

```bash
jq 'flatten(1)' nested.json
```

# 🗁 Working with Objects

Use `keys` to list object keys.

```bash
jq 'keys' user.json
```

Use `keys_unsorted` to retrieve keys without sorting them:

```bash
jq 'keys_unsorted' user.json
```

Get all object values:

```bash
jq '.[]' user.json
```

Get object entries as key-value pairs:

```bash
jq 'to_entries' user.json
```

Convert key-value entries back into an object:

```bash
jq 'from_entries' entries.json
```

Create an object from selected fields:

```bash
jq '{
  username: .name,
  department: .department.name
}' user.json
```

# 🗁 Checking Whether Properties Exist

Use `has()` to check whether an object contains a property.

```bash
jq 'has("email")' user.json
```

Check a nested property:

```bash
jq '.address | has("city")' user.json
```

Use `in` to check whether a key exists in an object:

```bash
jq '"email" as $key | . | has($key)' user.json
```

Select records containing an email property:

```bash
jq '.[] | select(has("email"))' users.json
```

# 🗁 Handling Missing and Null Values

A missing property and a property explicitly set to `null` are different situations.

Use `//` to provide a fallback for `null` or missing values:

```bash
jq '.email // "Not provided"' user.json
```

Use `?` to suppress certain errors:

```bash
jq '.address.city?' user.json
```

Use optional iteration:

```bash
jq '.users[]?' data.json
```

Use `has()` to distinguish whether a property exists:

```bash
jq 'has("email")' user.json
```

Check whether a property is null:

```bash
jq '.email == null' user.json
```

The `//` operator also treats `false` as a value that should trigger the fallback. If `false` must be preserved, use an explicit null check.

```bash
jq 'if .active == null then true else .active end' user.json
```

# 🗁 Alternative and Fallback Operators

Use `//` to provide fallback values.

```bash
jq '.name // "Unknown"' user.json
```

Provide a fallback for multiple fields:

```bash
jq '{
  name: (.name // "Unknown"),
  email: (.email // "Not provided")
}' user.json
```

Use `if`, `then`, and `else` for conditional output:

```bash
jq '
  if .active then
    "Active"
  else
    "Inactive"
  end
' user.json
```

# 🗁 Working with Numbers

Calculate values:

```bash
jq '.price * .quantity' order.json
```

Round a number:

```bash
jq '.price | round' product.json
```

Round to two decimal places:

```bash
jq '.price * 100 | round / 100' product.json
```

Calculate a percentage:

```bash
jq '.completed / .total * 100' task.json
```

Use a safe division:

```bash
jq '
  if .total != 0
  then (.completed / .total * 100)
  else 0
  end
' task.json
```

# 🗁 Working with Multiple JSON Files

Read multiple input files:

```bash
jq '.' file1.json file2.json
```

Process each input independently:

```bash
jq '.name' users1.json users2.json
```

Combine arrays from two files:

```bash
jq -s 'add' users1.json users2.json
```

Use `-s` to read all input JSON values into an array.

Combine multiple JSON documents into one array:

```bash
jq -s '.' file1.json file2.json
```

# 🗁 Slurp Mode

Use `-s` or `--slurp` to read all input JSON values into a single array.

```bash
jq -s '.' records.json
```

Calculate the total of values from multiple JSON documents:

```bash
jq -s 'map(.amount) | add' transactions.json
```

Combine multiple JSON files:

```bash
jq -s 'add' *.json
```

This last example assumes every input document is an array. If the files contain objects, use an appropriate transformation instead.

# 🗁 Streaming JSON Output

Use `--stream` to process large JSON documents incrementally.

```bash
jq --stream '.' large.json
```

Streaming mode emits path/value information rather than ordinary complete objects.

It is useful when:

* JSON documents are too large for convenient in-memory processing.
* Only selected values from large structures are required.
* Processing needs to operate incrementally.

Example: inspect streamed path/value pairs:

```bash
jq --stream 'select(length == 2)' large.json
```

Streaming filters require a different processing approach from normal jq filters. Test them carefully against the structure of the input document.

# 🗁 Working with JSON Lines

JSON Lines, also called NDJSON, stores one JSON value per line.

Example `users.ndjson`:

```json
{"id":1,"name":"Alice"}
{"id":2,"name":"Bob"}
{"id":3,"name":"Charlie"}
```

Process every line:

```bash
jq '.' users.ndjson
```

Extract names:

```bash
jq -r '.name' users.ndjson
```

Filter records:

```bash
jq 'select(.id > 1)' users.ndjson
```

Generate compact JSON output:

```bash
jq -c '{id, name}' users.ndjson
```

# 🗁 Working with REST APIs

`jq` is commonly used with `curl` to process REST API responses.

Retrieve JSON data:

```bash
curl -s https://api.github.com/users/octocat
```

Extract the username:

```bash
curl -s https://api.github.com/users/octocat | jq -r '.login'
```

Extract multiple properties:

```bash
curl -s https://api.github.com/users/octocat \
  | jq '{
      login,
      name,
      company,
      location,
      public_repos
    }'
```

Retrieve repository names:

```bash
curl -s https://api.github.com/users/octocat/repos \
  | jq -r '.[].name'
```

Filter repositories by a property:

```bash
curl -s https://api.github.com/users/octocat/repos \
  | jq '.[] | select(.fork == false) | .name'
```

For reliable automation, also check HTTP status codes and handle API errors before assuming the response contains the expected JSON structure.

# 🗁 Working with Authentication Tokens

Use `jq` to extract tokens from JSON authentication responses.

Example `auth.json`:

```json
{
  "access_token": "example-token",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

Extract the token:

```bash
jq -r '.access_token' auth.json
```

Extract the token type:

```bash
jq -r '.token_type' auth.json
```

Use the token in an HTTP request:

```bash
TOKEN=$(jq -r '.access_token' auth.json)

curl -H "Authorization: Bearer $TOKEN" \
  https://api.example.com/profile
```

Avoid printing tokens in terminal logs or exposing them in shell tracing output.

# 🗁 Shell Variables and jq

Use command substitution to capture jq output.

```bash
USERNAME=$(jq -r '.name' user.json)

echo "$USERNAME"
```

Capture a numeric value:

```bash
USER_ID=$(jq -r '.id' user.json)
```

Pass shell variables safely into jq:

```bash
NAME="Alice"

jq --arg name "$NAME" '.name = $name' user.json
```

Pass numeric or JSON values:

```bash
jq --argjson active true '.active = $active' user.json
```

Use the extracted value in a condition:

```bash
if jq -e '.active == true' user.json > /dev/null; then
    echo "User is active"
else
    echo "User is inactive"
fi
```

# 🗁 Working with Files

Read JSON from a file:

```bash
jq '.' data.json
```

Write transformed output to another file:

```bash
jq '.active = true' user.json > updated.json
```

Compact a JSON file:

```bash
jq -c '.' data.json > compact.json
```

Validate and pretty-print JSON:

```bash
jq '.' data.json > formatted.json
```

Overwrite a file safely using a temporary file:

```bash
jq '.active = true' user.json > user.tmp &&
mv user.tmp user.json
```

Writing directly to the same input file with shell redirection is unsafe because the shell may truncate the file before jq reads it.

# 🗁 JSON Validation

Use jq to validate JSON syntax.

```bash
jq empty data.json
```

If the JSON is valid, jq exits successfully without printing the document.

If the JSON is invalid, jq reports a parsing error.

Validate multiple files:

```bash
for file in *.json; do
    if jq empty "$file"; then
        echo "Valid: $file"
    else
        echo "Invalid: $file"
    fi
done
```

Check whether a required property exists:

```bash
jq -e 'has("name")' user.json
```

Check whether an array is empty:

```bash
jq -e 'length > 0' users.json
```

The `-e` option changes the exit status based on the final output value, making it useful for validation and automation.

# 🗁 JSON Output Options

| Option | Description |
|---|---|
| `-r` | Output strings without JSON quotation marks |
| `-c` | Produce compact JSON output |
| `-n` | Run without reading input |
| `-s` | Read all input JSON values into an array |
| `-e` | Set exit status based on the final output |
| `-f` | Read filter from a file |
| `-r0` | Separate raw output strings using NUL characters |
| `-S` | Sort object keys |
| `-M` | Disable color output |
| `-C` | Enable color output |
| `--arg` | Pass a string variable |
| `--argjson` | Pass a JSON variable |
| `--slurpfile` | Read JSON values from a file into an array |
| `--rawfile` | Read a file as a raw string |
| `--stream` | Parse input in streaming mode |
| `--tab` | Use tab indentation |
| `--indent N` | Set indentation width |
| `--version` | Display jq version |

# 🗁 Using jq in CI/CD Pipelines

jq is useful for inspecting JSON configuration, API responses, and deployment metadata in automation pipelines.

Validate a deployment configuration:

```bash
jq empty deployment.json
```

Extract an application version:

```bash
VERSION=$(jq -r '.version' package.json)

echo "Deploying version: $VERSION"
```

Check a deployment status:

```bash
if jq -e '.status == "success"' response.json > /dev/null; then
    echo "Deployment successful"
else
    echo "Deployment failed"
    exit 1
fi
```

Generate a deployment payload:

```bash
jq -n \
  --arg version "$VERSION" \
  --arg environment "production" \
  '{
    version: $version,
    environment: $environment
  }' > deployment-payload.json
```

Extract Docker image information:

```bash
jq -r '.services[].image' compose.json
```

Inspect Kubernetes JSON output:

```bash
kubectl get pods -o json | jq -r '.items[].metadata.name'
```

Find pods that are not running:

```bash
kubectl get pods -o json \
  | jq -r '.items[] | select(.status.phase != "Running") | .metadata.name'
```

# 🗁 Error Handling

Display jq errors:

```bash
jq '.user.name' invalid.json
```

Use `try` and `catch` to handle errors:

```bash
jq 'try .user.name catch "Unable to read user name"' data.json
```

Use optional access when a property may be missing:

```bash
jq '.user?.name?' data.json
```

Use `-e` for command success checks:

```bash
jq -e '.status == "success"' response.json
```

Check whether a JSON property contains a valid value:

```bash
jq -e '.access_token != null and .access_token != ""' auth.json
```

# 🗁 Common Mistakes

**Forgetting the leading dot**

Incorrect:

```bash
jq 'name' user.json
```

Correct:

```bash
jq '.name' user.json
```

**Confusing object and array access**

Object property:

```bash
jq '.name' user.json
```

Array element:

```bash
jq '.[0]' users.json
```

**Using raw output for objects**

`-r` removes JSON quotation marks from strings. It does not convert arbitrary JSON objects into plain text.

**Using `--arg` for numeric values**

`--arg` always creates a string.

Use:

```bash
jq -n --argjson age 25 '{age: $age}'
```

**Overwriting the input file directly**

Avoid:

```bash
jq '.active = true' user.json > user.json
```

Use a temporary output file instead.

**Assuming every API response is successful JSON**

HTTP errors, authentication failures, rate limits, and server errors may return different response structures.

**Treating `null` and missing properties as identical**

Use `has()` and explicit null comparisons when the distinction matters.

**Using jq for general CSV parsing**

jq is designed for JSON. Use a CSV-aware tool for complex CSV structures.

# 🗁 Practical Command Cheat Sheet

```bash
# Pretty-print JSON
jq '.' data.json

# Compact JSON
jq -c '.' data.json

# Extract a property
jq '.name' user.json

# Print a string without quotes
jq -r '.name' user.json

# Extract a nested property
jq '.address.city' user.json

# Access the first array element
jq '.[0]' users.json

# Access the last array element
jq '.[-1]' users.json

# Extract all names
jq '.[].name' users.json

# Count array elements
jq 'length' users.json

# Filter by a property
jq '.[] | select(.active == true)' users.json

# Filter by a numeric condition
jq '.[] | select(.age >= 18)' users.json

# Select specific properties
jq '.[] | {id, name}' users.json

# Sort by name
jq 'sort_by(.name)' users.json

# Remove duplicate values
jq 'unique' values.json

# Add a property
jq '. + {active: true}' user.json

# Update a property
jq '.name = "Bob"' user.json

# Delete a property
jq 'del(.password)' user.json

# Convert text to uppercase
jq '.name | ascii_upcase' user.json

# Calculate a total
jq '[.[].price] | add' products.json

# Validate JSON
jq empty data.json

# Check whether a property exists
jq 'has("email")' user.json

# Read multiple JSON files into an array
jq -s '.' file1.json file2.json

# Create JSON without an input file
jq -n '{name: "Alice", active: true}'

# Pass a string variable
jq --arg name "Alice" '.name = $name' user.json

# Pass a numeric variable
jq --argjson age 25 '.age = $age' user.json

# Extract API response data
curl -s https://api.github.com/users/octocat | jq -r '.login'

# Read Kubernetes pod names
kubectl get pods -o json | jq -r '.items[].metadata.name'
```

# 🗁 jq vs grep vs sed vs awk

| Tool | Primary Purpose | Typical Use |
|---|---|---|
| `grep` | Pattern searching | Find matching text |
| `sed` | Stream editing | Replace or remove text |
| `awk` | Structured text processing | Extract fields and calculate values |
| `jq` | JSON processing | Query and transform JSON structures |

Example workflow:

```bash
curl -s https://api.example.com/users \
  | jq -r '.[] | select(.active == true) | .email'
```

This retrieves JSON data, filters active users, and extracts their email addresses.

# 🗁 Official Documentation

* jq official website: <https://jqlang.org/>
* jq manual: <https://jqlang.org/manual/>
* jq GitHub repository: <https://github.com/jqlang/jq>
* jq download and installation: <https://jqlang.org/download/>
