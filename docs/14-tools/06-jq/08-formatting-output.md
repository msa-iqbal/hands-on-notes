# jq Formatting Output

`jq` provides several options and built-in functions for controlling how JSON data is displayed, transformed, and exported.

Proper output formatting is important when working with APIs, configuration files, shell scripts, automation pipelines, and data-processing workflows.

This document covers:

* Pretty-printed JSON.
* Compact JSON output.
* Raw string output.
* JSON indentation and colorization.
* Sorting object keys.
* Output formatting functions.
* Multiple output formats.
* Writing formatted JSON to files.
* Shell scripting integration.

# 🗁 Pretty-Printed JSON

By default, jq formats JSON output with indentation and line breaks.

Example input:

```json
{"name":"Alice","age":28,"active":true}
```

Command:

```bash
jq '.' user.json
```

Output:

```json
{
  "name": "Alice",
  "age": 28,
  "active": true
}
```

Pretty printing improves readability when inspecting JSON documents.

**Format an API response:**

```bash
curl -s https://api.example.com/users | jq '.'
```

**Format a nested JSON object:**

```bash
jq '.user' data.json
```

The default output is suitable for human inspection and debugging.

# 🗁 Compact JSON Output

Use the `-c` or `--compact-output` option to generate JSON without unnecessary whitespace.

Command:

```bash
jq -c '.' user.json
```

Output:

```json
{"name":"Alice","age":28,"active":true}
```

Compact output is useful when:

* Sending JSON to another command.
* Reducing output size.
* Generating JSON Lines.
* Storing JSON in logs.
* Communicating with APIs or services that expect compact JSON.

**Compact an API response:**

```bash
curl -s https://api.example.com/users | jq -c '.'
```

**Compact selected properties:**

```bash
jq -c '{name, age}' user.json
```

# 🗁 Raw String Output

Use the `-r` or `--raw-output` option to print strings without JSON quotation marks.

Example input:

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
```

Command:

```bash
jq -r '.name' user.json
```

Output:

```text
Alice
```

Without `-r`, the output includes JSON quotation marks:

```json
"Alice"
```

**Extract an email address:**

```bash
jq -r '.email' user.json
```

**Extract multiple names:**

```bash
jq -r '.users[].name' users.json
```

**Use extracted values in shell scripts:**

```bash
USERNAME=$(jq -r '.name' user.json)

echo "Hello, $USERNAME"
```

Raw output is particularly useful when extracting strings for shell variables and command arguments. However, extracted values should still be handled carefully when passed into shell commands.

# 🗁 Raw Output with Multiple Results

The `-r` option prints each string result separately.

Example:

```json
{
  "users": [
    {"name": "Alice"},
    {"name": "Bob"},
    {"name": "Charlie"}
  ]
}
```

Command:

```bash
jq -r '.users[].name' users.json
```

Output:

```text
Alice
Bob
Charlie
```

You can also use `-j` to produce raw output without adding a newline after each result.

```bash
jq -j '.users[].name' users.json
```

Output:

```text
AliceBobCharlie
```

Use `-j` only when concatenated output is intentional.

# 🗁 JSON Lines Output

JSON Lines (JSONL) is a format where each line contains one independent JSON value.

Example:

```json
{"id":1,"name":"Alice"}
{"id":2,"name":"Bob"}
{"id":3,"name":"Charlie"}
```

Use `-c` to produce compact JSON values on separate lines:

```bash
jq -c '.users[]' users.json
```

This is useful for:

* Log processing.
* Streaming data.
* Data pipelines.
* Batch processing.
* Importing records into other tools.

**Generate JSON Lines from an array:**

```bash
jq -c '.users[]' users.json > users.jsonl
```

**Read JSON Lines:**

```bash
jq -r '.name' users.jsonl
```

Each input line is processed as an individual JSON document.

# 🗁 Colorized JSON Output

By default, jq may colorize output when writing to an interactive terminal.

Use `-C` or `--color-output` to force colored output:

```bash
jq -C '.' user.json
```

Use `-M` or `--monochrome-output` to disable color:

```bash
jq -M '.' user.json
```

Colorized output helps distinguish:

* Strings.
* Numbers.
* Boolean values.
* Null values.
* Object keys.

Forcing color may be useful when viewing output in a compatible terminal. Disable it when sending output to tools that do not expect terminal escape sequences.

# 🗁 Sorting Object Keys

Use `-S` or `--sort-keys` to sort object keys alphabetically.

Example input:

```json
{
  "zebra": 10,
  "apple": 20,
  "banana": 30
}
```

Command:

```bash
jq -S '.' data.json
```

Output:

```json
{
  "apple": 20,
  "banana": 30,
  "zebra": 10
}
```

Sorting keys is useful for:

* Consistent JSON output.
* Configuration comparisons.
* Code reviews.
* Testing.
* Generating predictable files.

**Combine compact output and sorted keys:**

```bash
jq -cS '.' data.json
```

Object key ordering does not change JSON object semantics. It only changes the presentation order.

# 🗁 ASCII-Only Output

Use `-a` or `--ascii-output` to escape non-ASCII characters in output.

Example input:

```json
{
  "name": "বাংলাদেশ",
  "city": "ঢাকা"
}
```

Command:

```bash
jq -a '.' data.json
```

The output represents non-ASCII characters using Unicode escape sequences.

This can help when working with systems that require ASCII-only output.

Without this option, jq normally outputs Unicode characters directly when supported by the environment.

# 🗁 Slurp Mode

Use `-s` or `--slurp` to read all input JSON values and combine them into a single array.

Example input file:

```json
{"id":1,"name":"Alice"}
{"id":2,"name":"Bob"}
{"id":3,"name":"Charlie"}
```

Command:

```bash
jq -s '.' users.jsonl
```

Output:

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

Slurp mode is useful when:

* Combining multiple JSON documents.
* Processing JSON Lines as one array.
* Calculating statistics across multiple input documents.
* Aggregating records.

**Calculate the number of input documents:**

```bash
jq -s 'length' users.jsonl
```

**Combine all input objects into an array:**

```bash
jq -s '.' users.jsonl
```

# 🗁 Null Input Mode

Use `-n` or `--null-input` to run a jq filter without reading standard input.

This is useful for generating new JSON documents.

**Generate an object:**

```bash
jq -n '{
  application: "MyApp",
  version: "1.0.0",
  environment: "production"
}'
```

**Generate an array:**

```bash
jq -n '[1, 2, 3, 4, 5]'
```

**Generate a dynamic object:**

```bash
jq -n --arg name "Alice" --argjson age 28 '{
  name: $name,
  age: $age
}'
```

The `--arg` option passes a string argument, while `--argjson` parses its argument as JSON.

# 🗁 Formatting Numbers

jq provides numeric functions for controlling calculated values.

**Round a number:**

```bash
jq '.price | round' product.json
```

**Round down:**

```bash
jq '.price | floor' product.json
```

**Round up:**

```bash
jq '.price | ceil' product.json
```

**Calculate a rounded percentage:**

```bash
jq '((.completed / .total) * 100) | round' progress.json
```

**Format a number as a string:**

```bash
jq '"$\( .price | tostring )"' product.json
```

For fixed decimal formatting, use `@sprintf`:

```bash
jq '@sprintf("%.2f"; .price)' product.json
```

The `@sprintf` formatter returns a string.

Example input:

```json
{
  "price": 125.5
}
```

Output:

```json
"125.50"
```

# 🗁 Formatting Strings

jq supports several functions for modifying string presentation.

**Convert to uppercase:**

```bash
jq '.name | ascii_upcase' user.json
```

**Convert to lowercase:**

```bash
jq '.name | ascii_downcase' user.json
```

**Trim leading and trailing whitespace:**

```bash
jq '.name | gsub("^\\s+|\\s+$"; "")' user.json
```

**Replace text:**

```bash
jq '.description | gsub("old"; "new")' product.json
```

**Split a string:**

```bash
jq '.tags | split(",")' data.json
```

**Join an array into a string:**

```bash
jq '.tags | join(", ")' data.json
```

# 🗁 Formatting Dates and Timestamps

jq includes date and time functions for processing supported date representations.

**Convert an ISO date into a timestamp:**

```bash
jq -n '"2026-12-04T10:30:00Z" | fromdateiso8601'
```

**Convert a Unix timestamp into an ISO date:**

```bash
jq -n '1796380200 | todateiso8601'
```

**Extract the year, month, and day:**

```bash
jq -n '"2026-12-04T10:30:00Z" | fromdateiso8601 | gmtime'
```

The `gmtime` function returns a broken-down UTC time representation.

**Format a timestamp as a readable date:**

```bash
jq -n '
  "2026-12-04T10:30:00Z"
  | fromdateiso8601
  | strftime("%Y-%m-%d %H:%M:%S UTC")
'
```

Date and time formatting depends on the available jq functions and runtime environment. Use UTC explicitly when consistency across systems is important.

# 🗁 JSON Encoding and Decoding

jq provides functions for converting between JSON values and JSON text.

**Convert a JSON value into a JSON string:**

```bash
jq -c 'tojson' data.json
```

**Decode a JSON string into a JSON value:**

```bash
jq 'fromjson' encoded.json
```

Example:

```bash
jq -n '"{\"name\":\"Alice\",\"age\":28}" | fromjson'
```

Output:

```json
{
  "name": "Alice",
  "age": 28
}
```

**Encode an object inside a string:**

```bash
jq -n '{name: "Alice", age: 28} | tojson'
```

Output:

```json
"{\"name\":\"Alice\",\"age\":28}"
```

# 🗁 JSON String Escaping

Use `@json` to convert a value into JSON-escaped text.

Example:

```bash
jq -n '"Hello\nWorld" | @json'
```

Output:

```json
"\"Hello\\nWorld\""
```

The `@json` formatter is useful when JSON values need to be embedded safely inside another text representation.

Other useful formatters include:

| Formatter | Purpose |
|---|---|
| `@json` | JSON-encode a value |
| `@text` | Convert a value to text |
| `@html` | Escape HTML-sensitive characters |
| `@uri` | URI-percent-encode a string |
| `@csv` | Format an array as CSV |
| `@tsv` | Format an array as tab-separated values |
| `@base64` | Encode data as Base64 |
| `@base64d` | Decode Base64 data |
| `@sh` | Escape values for shell-oriented output |
| `@urid` | Decode URI-percent-encoded text |

# 🗁 CSV Output

Use `@csv` to format an array as CSV.

Example input:

```json
[
  ["ID", "Name", "Age"],
  [1, "Alice", 28],
  [2, "Bob", 35],
  [3, "Charlie", 22]
]
```

Command:

```bash
jq -r '.[] | @csv' users.json
```

Output:

```csv
"ID","Name","Age"
1,"Alice",28
2,"Bob",35
3,"Charlie",22
```

**Convert an array of objects into CSV:**

```bash
jq -r '
  ["ID", "Name", "Age"],
  (.users[] | [.id, .name, .age])
  | @csv
' users.json
```

Save the result:

```bash
jq -r '
  ["ID", "Name", "Age"],
  (.users[] | [.id, .name, .age])
  | @csv
' users.json > users.csv
```

The `@csv` formatter expects an array of scalar values. Build each CSV row as an array before applying it.

# 🗁 TSV Output

Use `@tsv` to generate tab-separated values.

Command:

```bash
jq -r '
  ["ID", "Name", "Age"],
  (.users[] | [.id, .name, .age])
  | @tsv
' users.json
```

Output:

```text
ID Name Age
1 Alice 28
2 Bob 35
3 Charlie 22
```

TSV is useful for:

* Spreadsheet imports.
* Shell-based data processing.
* Tabular reports.
* Lightweight data exports.

# 🗁 Base64 Output

Use `@base64` to encode a string or JSON value.

**Encode a string:**

```bash
jq -nr '"Hello World" | @base64'
```

Output:

```text
SGVsbG8gV29ybGQ=
```

**Decode Base64:**

```bash
jq -nr '"SGVsbG8gV29ybGQ=" | @base64d'
```

Output:

```text
Hello World
```

Base64 is an encoding format, not encryption.

# 🗁 URI Encoding

Use `@uri` to encode text for inclusion in a URI component.

Example:

```bash
jq -nr '"hello world & jq" | @uri'
```

Output:

```text
hello%20world%20%26%20jq
```

This is useful when generating URL parameters from dynamic values.

# 🗁 Shell-Safe Output

Use `@sh` when producing shell-oriented escaped arguments.

Example:

```bash
jq -nr '"Hello World'\''s jq" | @sh'
```

The result is shell-escaped text suitable for use as an argument in compatible POSIX shell contexts.

Prefer passing values through environment variables, positional parameters, or other structured interfaces whenever possible rather than constructing executable shell commands from JSON data.

# 🗁 Writing Formatted Output to Files

Use shell redirection to save formatted JSON.

**Pretty JSON:**

```bash
jq '.' data.json > formatted.json
```

**Compact JSON:**

```bash
jq -c '.' data.json > compact.json
```

**Sorted JSON:**

```bash
jq -S '.' data.json > sorted.json
```

**Raw text:**

```bash
jq -r '.users[].name' users.json > names.txt
```

**CSV output:**

```bash
jq -r '
  ["ID", "Name", "Email"],
  (.users[] | [.id, .name, .email])
  | @csv
' users.json > users.csv
```

**Safely replace a JSON file:**

```bash
tmp_file=$(mktemp)

if jq '.' data.json > "$tmp_file"; then
  mv "$tmp_file" data.json
else
  rm -f "$tmp_file"
  exit 1
fi
```

Using a temporary file prevents a failed jq operation from immediately truncating the original file.

# 🗁 Combining Output Options

jq allows multiple command-line options to be combined.

| Command | Description |
|---|---|
| `jq '.' file.json` | Pretty JSON |
| `jq -c '.' file.json` | Compact JSON |
| `jq -r '.name' file.json` | Raw string |
| `jq -C '.' file.json` | Force color |
| `jq -M '.' file.json` | Disable color |
| `jq -S '.' file.json` | Sort object keys |
| `jq -a '.' file.json` | ASCII-only output |
| `jq -s '.' file.json` | Slurp all input values into an array |
| `jq -n 'expression'` | Run without input |
| `jq -j '.[]' file.json` | Raw output without automatic newlines |
| `jq -e '.active' file.json` | Set exit status based on the final output value |

Options can be combined:

```bash
jq -cS '.' data.json
```

```bash
jq -rC '.users[].name' users.json
```

Use options according to the output format required by the next command or application.

# 🗁 Output Formatting Workflow

```mermaid
flowchart TD
    A["JSON Input"] --> B["Select and Transform Data"]
    B --> C{"Choose Output Format"}
    C --> D["Pretty JSON"]
    C --> E["Compact JSON"]
    C --> F["Raw Text"]
    C --> G["CSV / TSV"]
    C --> H["Encoded Output"]
    D --> I["Display or Save"]
    E --> I
    F --> I
    G --> I
    H --> I
```

# 🗁 Best Practices

* Use pretty JSON for debugging and manual inspection.
* Use compact JSON for machine-to-machine communication when appropriate.
* Use raw output for extracting strings.
* Use JSON Lines for streaming individual records.
* Use `-S` when deterministic key ordering helps comparisons.
* Use `-M` when terminal color codes are undesirable.
* Use `-s` only when combining all input documents into one array is intended.
* Use `-n` when generating JSON without input.
* Use `@csv` and `@tsv` for structured tabular exports.
* Use `@json` when JSON encoding is required.
* Use temporary files when safely replacing existing JSON files.
* Validate generated output before passing it to another application.

# 🗁 Common Mistakes

**Mistake: Expecting raw output without `-r`**

```bash
jq '.name' user.json
```

This prints a JSON string with quotation marks.

Correct:

```bash
jq -r '.name' user.json
```

**Mistake: Confusing compact JSON with raw output**

```bash
jq -c '.name' user.json
```

This produces a compact JSON string, but it still includes JSON quotation marks.

For plain text:

```bash
jq -r '.name' user.json
```

**Mistake: Using `-s` unnecessarily**

```bash
jq -s '.' data.json
```

This combines all input documents into one array. It is not required for ordinary JSON files containing a single document.

**Mistake: Applying `@csv` directly to an object**

Incorrect:

```bash
jq -r '.users[] | @csv' users.json
```

`@csv` expects an array.

Correct:

```bash
jq -r '.users[] | [.id, .name, .email] | @csv' users.json
```

**Mistake: Assuming sorted keys change JSON meaning**

`-S` changes object key presentation order, not the semantic content of the JSON object.

# 🗁 Practical Exercises

Use the following JSON file:

```json
{
  "users": [
    {
      "id": 1,
      "name": "Alice",
      "email": "alice@example.com",
      "age": 28,
      "active": true
    },
    {
      "id": 2,
      "name": "Bob",
      "email": "bob@example.com",
      "age": 35,
      "active": true
    },
    {
      "id": 3,
      "name": "Charlie",
      "email": "charlie@example.com",
      "age": 22,
      "active": false
    }
  ]
}
```

Save it as `users.json`.

**Beginner Exercises**

1. Pretty-print the JSON file.
2. Generate compact JSON.
3. Extract all user names as raw text.
4. Extract all email addresses into a text file.
5. Sort all object keys.

**Intermediate Exercises**

1. Generate JSON Lines containing individual users.
2. Convert the users array into CSV.
3. Convert the users array into TSV.
4. Generate a JSON object without reading an input file.
5. Convert all user names to uppercase and save the result as formatted JSON.

**Advanced Exercises**

 1. Generate a CSV report containing ID, name, email, and account status.
 2. Encode all email addresses using Base64.
 3. Generate a compact JSON report containing total users and active users.
 4. Read JSON Lines and combine all records into one array.
 5. Create a shell script that extracts user information and writes a formatted report.

# 🗁 Exercise Solutions

**1. Pretty-print JSON**

```bash
jq '.' users.json
```

**2. Generate compact JSON**

```bash
jq -c '.' users.json
```

**3. Extract raw user names**

```bash
jq -r '.users[].name' users.json
```

**4. Extract email addresses into a file**

```bash
jq -r '.users[].email' users.json > emails.txt
```

**5. Sort object keys**

```bash
jq -S '.' users.json
```

**6. Generate JSON Lines**

```bash
jq -c '.users[]' users.json > users.jsonl
```

**7. Convert users into CSV**

```bash
jq -r '
  ["ID", "Name", "Email"],
  (.users[] | [.id, .name, .email])
  | @csv
' users.json
```

**8. Convert users into TSV**

```bash
jq -r '
  ["ID", "Name", "Email"],
  (.users[] | [.id, .name, .email])
  | @tsv
' users.json
```

**9. Generate JSON without input**

```bash
jq -n '{
  application: "Hands-on-Notes",
  version: "1.0",
  status: "active"
}'
```

**10. Uppercase names and save formatted JSON**

```bash
jq '.users |= map(.name |= ascii_upcase)' users.json > uppercase-users.json
```

**11. Generate a CSV report**

```bash
jq -r '
  ["ID", "Name", "Email", "Status"],
  (
    .users[]
    | [
        .id,
        .name,
        .email,
        (if .active then "Active" else "Inactive" end)
      ]
  )
  | @csv
' users.json > user-report.csv
```

**12. Encode email addresses using Base64**

```bash
jq -r '.users[].email | @base64' users.json
```

**13. Generate a compact JSON summary**

```bash
jq -c '{
  total_users: (.users | length),
  active_users: ([.users[] | select(.active)] | length)
}' users.json
```

**14. Combine JSON Lines into one array**

```bash
jq -s '.' users.jsonl
```

**15. Create a shell reporting script**

Create `user-report.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

INPUT_FILE="${1:-users.json}"
OUTPUT_FILE="${2:-user-report.txt}"

if [[ ! -f "$INPUT_FILE" ]]; then
  echo "Error: Input file not found: $INPUT_FILE" >&2
  exit 1
fi

{
  echo "USER REPORT"
  echo "==========="
  echo

  jq -r '
    .users[]
    | "ID: \(.id)\nName: \(.name)\nEmail: \(.email)\nStatus: \(if .active then "Active" else "Inactive" end)\n"
  ' "$INPUT_FILE"
} > "$OUTPUT_FILE"

echo "Report generated: $OUTPUT_FILE"
```

Make the script executable:

```bash
chmod +x user-report.sh
```

Run it:

```bash
./user-report.sh users.json report.txt
```

The script validates the input file, extracts user information, and saves a readable report.
