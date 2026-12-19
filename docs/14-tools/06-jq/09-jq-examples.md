# jq Practical Examples

`jq` is a powerful command-line JSON processor used for extracting, filtering, transforming, validating, and formatting JSON data.

This document brings together practical jq examples commonly used in software development, API integration, DevOps, Linux administration, automation, and data processing.

The examples cover:

* JSON data extraction and filtering.
* Array and object manipulation.
* API response processing.
* Data transformation.
* Aggregation and reporting.
* Configuration management.
* Shell scripting integration.
* JSON validation and error handling.
* Real-world automation workflows.

# 🗁 Sample JSON Dataset

Use the following sample dataset throughout this document.

Create `users.json`:

```json
{
  "users": [
    {
      "id": 1,
      "name": "Alice",
      "email": "alice@example.com",
      "age": 28,
      "department": "Engineering",
      "salary": 6000,
      "active": true,
      "skills": ["JavaScript", "Python", "Docker"]
    },
    {
      "id": 2,
      "name": "Bob",
      "email": "bob@example.com",
      "age": 35,
      "department": "Marketing",
      "salary": 4500,
      "active": true,
      "skills": ["SEO", "Analytics"]
    },
    {
      "id": 3,
      "name": "Charlie",
      "email": "charlie@example.com",
      "age": 22,
      "department": "Engineering",
      "salary": 7000,
      "active": false,
      "skills": ["Go", "Kubernetes"]
    },
    {
      "id": 4,
      "name": "David",
      "email": "david@example.com",
      "age": 30,
      "department": "Sales",
      "salary": 5000,
      "active": true,
      "skills": ["Communication", "CRM"]
    }
  ]
}
```

# 🗁 Basic Data Extraction

**Extract the complete JSON document:**

```bash
jq '.' users.json
```

**Extract the users array:**

```bash
jq '.users' users.json
```

**Extract the first user:**

```bash
jq '.users[0]' users.json
```

**Extract the first user's name:**

```bash
jq -r '.users[0].name' users.json
```

**Extract all user names:**

```bash
jq -r '.users[].name' users.json
```

**Extract all email addresses:**

```bash
jq -r '.users[].email' users.json
```

**Extract multiple properties:**

```bash
jq '.users[] | {id, name, email}' users.json
```

**Extract nested array values:**

```bash
jq -r '.users[].skills[]' users.json
```

# 🗁 Filtering Records

**Find active users:**

```bash
jq '.users[] | select(.active == true)' users.json
```

**Find inactive users:**

```bash
jq '.users[] | select(.active == false)' users.json
```

**Find users older than 25:**

```bash
jq '.users[] | select(.age > 25)' users.json
```

**Find users earning more than 5000:**

```bash
jq '.users[] | select(.salary > 5000)' users.json
```

**Find Engineering employees:**

```bash
jq '.users[] | select(.department == "Engineering")' users.json
```

**Find users with multiple conditions:**

```bash
jq '.users[] | select(.active and .age > 25)' users.json
```

**Find users matching either condition:**

```bash
jq '.users[] | select(.department == "Engineering" or .department == "Sales")' users.json
```

**Find users with a specific skill:**

```bash
jq '.users[] | select(.skills | index("Docker"))' users.json
```

**Find users whose names contain a substring:**

```bash
jq '.users[] | select(.name | contains("li"))' users.json
```

# 🗁 Array Processing

**Count all users:**

```bash
jq '.users | length' users.json
```

**Get the first three users:**

```bash
jq '.users[:3]' users.json
```

**Get the last user:**

```bash
jq '.users[-1]' users.json
```

**Get unique departments:**

```bash
jq '[.users[].department] | unique' users.json
```

**Sort users by age:**

```bash
jq '.users | sort_by(.age)' users.json
```

**Sort users by salary in descending order:**

```bash
jq '.users | sort_by(.salary) | reverse' users.json
```

**Extract users' names into an array:**

```bash
jq '[.users[].name]' users.json
```

**Extract only active users into an array:**

```bash
jq '[.users[] | select(.active)]' users.json
```

**Flatten all user skills into one array:**

```bash
jq '[.users[].skills[]]' users.json
```

**Get unique skills:**

```bash
jq '[.users[].skills[]] | unique' users.json
```

# 🗁 Object Transformation

**Create a simplified user object:**

```bash
jq '.users[] | {
  username: .name,
  email: .email
}' users.json
```

**Rename properties:**

```bash
jq '.users[] | {
  user_id: .id,
  full_name: .name,
  department_name: .department
}' users.json
```

**Add a calculated property:**

```bash
jq '.users[] | . + {
  annual_salary: (.salary * 12)
}' users.json
```

**Add a status property:**

```bash
jq '.users[] | . + {
  status: (if .active then "Active" else "Inactive" end)
}' users.json
```

**Remove sensitive properties:**

```bash
jq '.users[] | del(.email, .salary)' users.json
```

**Update a property:**

```bash
jq '.users |= map(.active = true)' users.json
```

**Convert names to uppercase:**

```bash
jq '.users |= map(.name |= ascii_upcase)' users.json
```

# 🗁 Salary and Financial Calculations

**Calculate total salary:**

```bash
jq '[.users[].salary] | add' users.json
```

**Calculate average salary:**

```bash
jq '[.users[].salary] | add / length' users.json
```

**Find the highest salary:**

```bash
jq '[.users[].salary] | max' users.json
```

**Find the lowest salary:**

```bash
jq '[.users[].salary] | min' users.json
```

**Find the highest-paid user:**

```bash
jq '.users | max_by(.salary)' users.json
```

**Calculate total active-user salary:**

```bash
jq '[.users[] | select(.active) | .salary] | add' users.json
```

**Calculate monthly salary with a 10% increment:**

```bash
jq '.users[] | {
  name,
  old_salary: .salary,
  new_salary: (.salary * 1.10)
}' users.json
```

**Calculate salary after a 15% deduction:**

```bash
jq '.users[] | {
  name,
  salary_after_deduction: (.salary * 0.85)
}' users.json
```

**Round calculated salary values:**

```bash
jq '.users[] | {
  name,
  salary: (.salary * 1.075 | round)
}' users.json
```

# 🗁 Grouping and Aggregation

**Group users by department:**

```bash
jq '.users | sort_by(.department) | group_by(.department)' users.json
```

**Count employees in each department:**

```bash
jq '
  .users
  | sort_by(.department)
  | group_by(.department)
  | map({
      department: .[0].department,
      employee_count: length
    })
' users.json
```

**Calculate department-wise average salary:**

```bash
jq '
  .users
  | sort_by(.department)
  | group_by(.department)
  | map({
      department: .[0].department,
      average_salary: (map(.salary) | add / length)
    })
' users.json
```

**Calculate department-wise total salary:**

```bash
jq '
  .users
  | sort_by(.department)
  | group_by(.department)
  | map({
      department: .[0].department,
      total_salary: (map(.salary) | add)
    })
' users.json
```

**Generate a department summary:**

```bash
jq '
  .users
  | sort_by(.department)
  | group_by(.department)
  | map({
      department: .[0].department,
      total_employees: length,
      active_employees: ([.[] | select(.active)] | length),
      total_salary: (map(.salary) | add)
    })
' users.json
```

# 🗁 Searching and Matching

**Find a user by ID:**

```bash
jq '.users[] | select(.id == 2)' users.json
```

**Find a user by email:**

```bash
jq '.users[] | select(.email == "alice@example.com")' users.json
```

**Check whether a user exists:**

```bash
jq 'any(.users[]; .id == 3)' users.json
```

**Find users with names beginning with a specific letter:**

```bash
jq '.users[] | select(.name | startswith("A"))' users.json
```

**Find users with emails ending in a domain:**

```bash
jq '.users[] | select(.email | endswith("@example.com"))' users.json
```

**Perform case-insensitive matching:**

```bash
jq '.users[] | select(.name | ascii_downcase | contains("alice"))' users.json
```

**Find users with at least one skill:**

```bash
jq '.users[] | select(.skills | length > 0)' users.json
```

# 🗁 Generating Reports

**Generate a basic user report:**

```bash
jq '{
  total_users: (.users | length),
  active_users: ([.users[] | select(.active)] | length),
  inactive_users: ([.users[] | select(.active == false)] | length)
}' users.json
```

**Generate a department report:**

```bash
jq '
  .users
  | sort_by(.department)
  | group_by(.department)
  | map({
      department: .[0].department,
      employees: map(.name),
      employee_count: length
    })
' users.json
```

**Generate a user directory:**

```bash
jq '
  .users
  | map({
      id,
      name,
      email,
      department
    })
' users.json
```

**Generate a compact report:**

```bash
jq -c '{
  total: (.users | length),
  active: ([.users[] | select(.active)] | length),
  average_salary: ([.users[].salary] | add / length)
}' users.json
```

**Generate a CSV report:**

```bash
jq -r '
  ["ID", "Name", "Email", "Department", "Salary", "Status"],
  (
    .users[]
    | [
        .id,
        .name,
        .email,
        .department,
        .salary,
        (if .active then "Active" else "Inactive" end)
      ]
  )
  | @csv
' users.json > user-report.csv
```

# 🗁 Working with API Responses

Many APIs return nested JSON structures containing metadata and data arrays.

Example API response:

```json
{
  "status": "success",
  "message": "Users retrieved",
  "data": {
    "total": 2,
    "users": [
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
}
```

**Extract the API status:**

```bash
jq -r '.status' response.json
```

**Extract all returned users:**

```bash
jq '.data.users[]' response.json
```

**Extract user names:**

```bash
jq -r '.data.users[].name' response.json
```

**Check whether the request succeeded:**

```bash
jq -e '.status == "success"' response.json
```

**Handle optional response fields:**

```bash
jq '.data.users // []' response.json
```

**Process an API response directly:**

```bash
curl -fsS https://api.example.com/users |
jq '.data.users[] | {id, name}'
```

The `-f` option makes curl fail on HTTP error responses, while `-sS` suppresses progress output but preserves error messages.

# 🗁 Working with Nested JSON

Example:

```json
{
  "company": {
    "name": "Example Technologies",
    "departments": [
      {
        "name": "Engineering",
        "employees": [
          {
            "name": "Alice",
            "role": "Developer"
          },
          {
            "name": "Bob",
            "role": "Architect"
          }
        ]
      },
      {
        "name": "Marketing",
        "employees": [
          {
            "name": "Charlie",
            "role": "Manager"
          }
        ]
      }
    ]
  }
}
```

**Extract company name:**

```bash
jq -r '.company.name' company.json
```

**Extract department names:**

```bash
jq -r '.company.departments[].name' company.json
```

**Extract all employee names:**

```bash
jq -r '.company.departments[].employees[].name' company.json
```

**Extract employees with their departments:**

```bash
jq '
  .company.departments[] as $department
  | $department.employees[]
  | {
      department: $department.name,
      employee: .name,
      role: .role
    }
' company.json
```

**Count employees across all departments:**

```bash
jq '[.company.departments[].employees[]] | length' company.json
```

# 🗁 Working with Environment Variables

jq supports passing shell variables into filters.

**Pass a string variable:**

```bash
NAME="Alice"

jq --arg name "$NAME" '.users[] | select(.name == $name)' users.json
```

**Pass a numeric value as JSON:**

```bash
MIN_AGE=25

jq --argjson age "$MIN_AGE" '.users[] | select(.age >= $age)' users.json
```

**Pass multiple arguments:**

```bash
DEPARTMENT="Engineering"
MIN_SALARY=5000

jq \
  --arg department "$DEPARTMENT" \
  --argjson salary "$MIN_SALARY" \
  '.users[] | select(.department == $department and .salary >= $salary)' \
  users.json
```

Use `--arg` for strings and `--argjson` for values that should be parsed as JSON.

# 🗁 Updating JSON Files

jq can modify JSON data and write the result to another file.

**Activate all users:**

```bash
jq '.users |= map(.active = true)' users.json > updated-users.json
```

**Increase salaries by 10%:**

```bash
jq '.users |= map(.salary *= 1.10)' users.json > updated-users.json
```

**Remove inactive users:**

```bash
jq '.users |= map(select(.active))' users.json > active-users.json
```

**Add a new property:**

```bash
jq '.users |= map(.status = "verified")' users.json > verified-users.json
```

**Update a specific user:**

```bash
jq '(.users[] | select(.id == 2) | .department) = "Engineering"' users.json > updated-users.json
```

**Update a file safely:**

```bash
tmp_file=$(mktemp)

if jq '.users |= map(.active = true)' users.json > "$tmp_file"; then
  mv "$tmp_file" users.json
else
  rm -f "$tmp_file"
  exit 1
fi
```

Avoid redirecting directly to the same file being read. Shell redirection can truncate the input before jq processes it.

# 🗁 JSON Validation

**Validate JSON syntax:**

```bash
jq empty users.json
```

A successful command indicates that the input contains valid JSON.

**Display a validation message:**

```bash
if jq empty users.json >/dev/null 2>&1; then
  echo "Valid JSON"
else
  echo "Invalid JSON"
fi
```

**Validate that the root is an object:**

```bash
jq -e 'type == "object"' users.json >/dev/null
```

**Validate the required users array:**

```bash
jq -e '
  (.users | type) == "array"
' users.json >/dev/null
```

**Validate required user fields:**

```bash
jq -e '
  (.users | type == "array")
  and all(.users[];
    (.id | type == "number")
    and (.name | type == "string")
    and (.email | type == "string")
    and (.active | type == "boolean")
  )
' users.json >/dev/null
```

The `-e` option makes jq return a nonzero exit status when the final output is `false`, `null`, or no output is produced.

# 🗁 Handling Missing Values and Errors

**Provide a default value:**

```bash
jq '.user.name // "Unknown"' data.json
```

**Handle a missing array:**

```bash
jq '(.users // []) | map(.name)' data.json
```

**Handle optional nested properties:**

```bash
jq '.user?.profile?.email // "Not provided"' data.json
```

**Catch an error:**

```bash
jq 'try (.user.age + 1) catch "Invalid age"' data.json
```

**Check the type before processing:**

```bash
jq '
  if (.users | type) == "array" then
    .users | length
  else
    error("Expected users to be an array")
  end
' data.json
```

Explicit validation is preferable when missing or malformed data should be treated as an error rather than silently replaced.

# 🗁 Working with Multiple JSON Files

**Process several files:**

```bash
jq -r '.name' user1.json user2.json user3.json
```

**Process all JSON files in a directory:**

```bash
jq -r '.name' data/*.json
```

**Combine multiple JSON documents into an array:**

```bash
jq -s '.' data/*.json
```

**Calculate the total number of records across files:**

```bash
jq -s 'map(.users // []) | add | length' data/*.json
```

**Combine user arrays from multiple files:**

```bash
jq -s '[.[] | .users[]]' data/*.json
```

# 🗁 Shell Scripting with jq

jq is frequently used in Bash scripts to extract structured data.

Create `user-info.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

INPUT_FILE="${1:-users.json}"

if [[ ! -f "$INPUT_FILE" ]]; then
  echo "Error: File not found: $INPUT_FILE" >&2
  exit 1
fi

if ! jq empty "$INPUT_FILE" >/dev/null 2>&1; then
  echo "Error: Invalid JSON file" >&2
  exit 1
fi

TOTAL_USERS=$(jq '.users | length' "$INPUT_FILE")

ACTIVE_USERS=$(jq '[.users[] | select(.active)] | length' "$INPUT_FILE")

echo "User Statistics"
echo "---------------"
echo "Total Users: $TOTAL_USERS"
echo "Active Users: $ACTIVE_USERS"

echo
echo "User Names:"

jq -r '.users[].name' "$INPUT_FILE"
```

Make it executable:

```bash
chmod +x user-info.sh
```

Run:

```bash
./user-info.sh users.json
```

This script validates the input file, calculates user statistics, and displays user names.

# 🗁 Processing HTTP Requests

jq is commonly combined with curl to process REST API responses.

**GET request:**

```bash
curl -fsS https://api.example.com/users |
jq '.'
```

**Extract selected fields:**

```bash
curl -fsS https://api.example.com/users |
jq '.data[] | {id, name, email}'
```

**POST request with JSON:**

```bash
curl -fsS -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice",
    "email": "alice@example.com"
  }' |
jq '.'
```

**Extract a response token:**

```bash
curl -fsS https://api.example.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"example"}' |
jq -r '.access_token'
```

Use secure credential-handling mechanisms in real applications instead of embedding passwords in scripts or command history.

# 🗁 DevOps and Configuration Management

jq is useful for extracting information from deployment configurations and service metadata.

Example `deployment.json`:

```json
{
  "application": "web-api",
  "environment": "production",
  "version": "2.4.1",
  "replicas": 3,
  "resources": {
    "cpu": "500m",
    "memory": "512Mi"
  }
}
```

**Extract application information:**

```bash
jq '{
  application,
  environment,
  version
}' deployment.json
```

**Extract resource configuration:**

```bash
jq '.resources' deployment.json
```

**Check replica count:**

```bash
jq -e '.replicas >= 2' deployment.json
```

**Update deployment version:**

```bash
jq '.version = "2.5.0"' deployment.json > updated-deployment.json
```

**Generate deployment environment variables:**

```bash
jq -r '
  "APP_NAME=\(.application)",
  "APP_ENV=\(.environment)",
  "APP_VERSION=\(.version)"
' deployment.json
```

Be careful when generating shell configuration files from untrusted JSON values. Use proper escaping or structured environment-file handling.

# 🗁 Docker and Kubernetes JSON Processing

Docker and Kubernetes tools can expose structured information that jq can process.

**Inspect Docker containers:**

```bash
docker inspect my-container | jq '.[0].State'
```

**Extract container names:**

```bash
docker inspect my-container | jq -r '.[0].Name'
```

**List running containers with Docker JSON output:**

```bash
docker ps --format '{{json .}}' |
jq -r '.Names'
```

**Extract Kubernetes pod names:**

```bash
kubectl get pods -o json |
jq -r '.items[].metadata.name'
```

**Extract pod names and namespaces:**

```bash
kubectl get pods -o json |
jq -r '
  .items[]
  | [
      .metadata.name,
      .metadata.namespace
    ]
  | @tsv
'
```

**Extract container images from pods:**

```bash
kubectl get pods -o json |
jq -r '.items[].spec.containers[].image'
```

**Find pods that are not running:**

```bash
kubectl get pods -o json |
jq -r '
  .items[]
  | select(.status.phase != "Running")
  | .metadata.name
'
```

These commands require the corresponding Docker or Kubernetes CLI and access permissions.

# 🗁 Git and Repository Automation

jq can process JSON metadata generated by development tools and APIs.

**Extract package information:**

```bash
jq '{
  name,
  version,
  description
}' package.json
```

**List npm scripts:**

```bash
jq -r '.scripts | keys[]' package.json
```

**Extract dependencies:**

```bash
jq '.dependencies' package.json
```

**Extract development dependencies:**

```bash
jq '.devDependencies' package.json
```

**Combine dependencies:**

```bash
jq '(.dependencies // {}) + (.devDependencies // {})' package.json
```

This is a shallow object merge. If both objects contain the same package key, the value from the right-hand object takes precedence.

**Extract repository information:**

```bash
jq '.repository' package.json
```

# 🗁 Creating Custom Functions

Custom functions help reduce repeated expressions.

**Create a reusable uppercase function:**

```bash
jq '
  def uppercase:
    ascii_upcase;

  .users[].name | uppercase
' users.json
```

**Create an average function:**

```bash
jq '
  def average:
    if length == 0 then null else add / length end;

  [.users[].salary] | average
' users.json
```

**Create an active-user function:**

```bash
jq '
  def active_users:
    map(select(.active));

  .users | active_users
' users.json
```

**Create a reusable user summary:**

```bash
jq '
  def user_summary:
    {
      id,
      name,
      department,
      status: (if .active then "Active" else "Inactive" end)
    };

  .users | map(user_summary)
' users.json
```

# 🗁 JSON Transformation Pipeline

A practical JSON-processing workflow can be represented as follows:

```mermaid
flowchart TD
    A["JSON Source"] --> B["Read Input"]
    B --> C["Validate JSON"]
    C --> D{"Valid?"}
    D -->|No| E["Report Error"]
    D -->|Yes| F["Extract Required Data"]
    F --> G["Filter Records"]
    G --> H["Transform Structure"]
    H --> I["Format Output"]
    I --> J["Save or Send Results"]
```

# 🗁 Performance and Optimization

When processing large JSON files, consider the following techniques.

**Select only required properties:**

```bash
jq '.users[] | {id, name}' users.json
```

**Filter before transforming:**

```bash
jq '.users[] | select(.active) | {name, email}' users.json
```

**Avoid unnecessary intermediate arrays:**

```bash
jq '[.users[] | select(.active) | .salary] | add' users.json
```

**Use compact output for machine processing:**

```bash
jq -c '.users[]' users.json
```

**Use streaming for very large JSON documents:**

```bash
jq --stream '.' large.json
```

The `--stream` option produces path/value events instead of loading the document as a conventional complete JSON structure. Stream processing requires filters designed for that event representation; it is not a drop-in replacement for ordinary jq expressions.

# 🗁 Troubleshooting Common Problems

**Problem: `jq: command not found`**

Install jq on Ubuntu:

```bash
sudo apt update
sudo apt install jq
```

**Problem: Invalid JSON**

Validate the file:

```bash
jq empty data.json
```

Check for:

* Missing commas.
* Unquoted object keys.
* Trailing commas.
* Invalid quotation marks.
* Incorrect brackets.

**Problem: Cannot iterate over null**

Use a default array when appropriate:

```bash
jq '(.users // [])[]' data.json
```

**Problem: Property does not exist**

Inspect the document structure:

```bash
jq 'keys' data.json
```

Inspect nested properties:

```bash
jq '.user | keys' data.json
```

**Problem: Unexpected quotation marks**

Use raw output:

```bash
jq -r '.name' data.json
```

**Problem: Output is not an array**

Wrap the filter in brackets:

```bash
jq '[.users[].name]' users.json
```

**Problem: Incorrect grouping results**

Sort by the grouping expression first:

```bash
jq '.users | sort_by(.department) | group_by(.department)' users.json
```

# 🗁 Best Practices

* Validate JSON before processing important data.
* Use `-r` for raw string extraction.
* Use `-c` for compact JSON.
* Use `-S` for deterministic object-key ordering.
* Use `--arg` and `--argjson` instead of interpolating shell variables directly into jq expressions.
* Prefer `select()` for conditional filtering.
* Use `map()` when an array result is required.
* Handle missing properties with appropriate defaults.
* Keep custom functions reusable and focused.
* Use temporary files when modifying existing JSON files.
* Separate diagnostic output from machine-readable output.
* Use `--stream` only when its event-based processing model is appropriate.
* Avoid logging secrets, access tokens, and sensitive personal data.
* Test scripts with empty, malformed, and unexpected input.

# 🗁 Final Practice Project

Build a small command-line employee reporting tool using jq.

**Project structure:**

```text
jq-employee-report/
├── data/
│   └── employees.json
├── output/
├── scripts/
│   └── report.sh
└── README.md
```

**Requirements:**

1. Read employee information from a JSON file.
2. Validate the JSON input.
3. Count total employees.
4. Count active and inactive employees.
5. Calculate average salary.
6. Group employees by department.
7. Identify the highest-paid employee.
8. Generate a CSV report.
9. Generate a formatted JSON summary.
10. Handle missing files and invalid JSON gracefully.

**Expected summary structure:**

```json
{
  "total_employees": 4,
  "active_employees": 3,
  "inactive_employees": 1,
  "average_salary": 5625,
  "highest_paid_employee": {
    "name": "Charlie",
    "salary": 7000
  }
}
```

**Suggested implementation:**

```bash
#!/usr/bin/env bash

set -euo pipefail

INPUT="${1:-data/employees.json}"
OUTPUT_DIR="${2:-output}"

if [[ ! -f "$INPUT" ]]; then
  echo "Error: Input file not found" >&2
  exit 1
fi

if ! jq empty "$INPUT" >/dev/null 2>&1; then
  echo "Error: Invalid JSON input" >&2
  exit 1
fi

mkdir -p "$OUTPUT_DIR"

jq '{
  total_employees: (.employees | length),
  active_employees: ([.employees[] | select(.active)] | length),
  inactive_employees: ([.employees[] | select(.active == false)] | length),
  average_salary: (
    if (.employees | length) == 0 then
      null
    else
      ([.employees[].salary] | add / length)
    end
  ),
  highest_paid_employee: (
    .employees
    | if length == 0 then
        null
      else
        max_by(.salary)
        | {name, salary}
      end
  )
}' "$INPUT" > "$OUTPUT_DIR/summary.json"

jq -r '
  ["ID", "Name", "Department", "Salary", "Status"],
  (
    .employees[]
    | [
        .id,
        .name,
        .department,
        .salary,
        (if .active then "Active" else "Inactive" end)
      ]
  )
  | @csv
' "$INPUT" > "$OUTPUT_DIR/employees.csv"

echo "Reports generated successfully."
```

Run the project:

```bash
chmod +x scripts/report.sh

./scripts/report.sh data/employees.json output
```

Expected generated files:

```text
output/
├── summary.json
└── employees.csv
```

This project combines jq filtering, transformations, aggregation, validation, formatting, and Bash automation into one practical workflow.
