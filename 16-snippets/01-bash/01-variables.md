# Bash Variables

Variables in Bash are used to store and manipulate data during script execution. They allow scripts to work with dynamic values instead of relying on hardcoded information.

Variables can store strings, numbers, command output, file paths, configuration values, and other data.

Bash variables are dynamically typed. You do not need to declare a variable's data type before assigning a value.

Example:

```bash
#!/usr/bin/env bash

name="Muhammad"
age=30

echo "Name: $name"
echo "Age: $age"
```

Output:

```text
Name: Muhammad
Age: 30
```

# 🗁 Variable Declaration and Assignment

In Bash, variables are created when values are assigned to them.

Syntax:

```bash
variable_name=value
```

Example:

```bash
username="admin"
hostname="ubuntu-server"
port=8080
```

Important rules:

* Do not put spaces around the assignment operator.
* Variable names can contain letters, numbers, and underscores.
* Variable names cannot begin with a number.
* Variable names are case-sensitive.
* Use descriptive names to improve readability.

Valid examples:

```bash
name="John"
user_name="admin"
server2="production"
MAX_RETRIES=5
```

Invalid examples:

```bash
# Spaces around assignment operator
name = "John"

# Variable name begins with a number
2server="production"

# Hyphens are not valid in variable names
user-name="admin"
```

# 🗁 Accessing Variables

Use the dollar sign (`$`) to access a variable's value.

Example:

```bash
name="Developer"

echo "$name"
printf '%s\n' "$name"
```

Output:

```text
Developer
Developer
```

Braces can explicitly identify the variable name.

```bash
name="Bash"

echo "${name}Scripting"
```

Output:

```text
BashScripting
```

Without braces, Bash would interpret `$nameScripting` as a different variable.

# 🗁 Variable Naming Conventions

Consistent naming makes scripts easier to understand and maintain.

Common conventions:

| Convention | Example | Typical Usage |
|---|---|---|
| Lowercase | `username` | Local script variables |
| Snake case | `user_name` | Multiword variables |
| Uppercase | `MAX_RETRIES` | Constants and environment variables |
| Descriptive names | `backup_directory` | Configuration and operational values |

Bash does not enforce these conventions, but using them consistently improves maintainability.

# 🗁 Local and Global Variables

By default, variables assigned in a Bash script are available throughout the current shell execution environment.

Functions can also define local variables using the `local` keyword.

**Global variable:**

```bash
#!/usr/bin/env bash

username="admin"

show_username() {
    echo "$username"
}

show_username
```

**Local variable:**

```bash
#!/usr/bin/env bash

show_message() {
    local message="Hello from function"

    echo "$message"
}

show_message
```

A local variable is limited to the function in which it is declared and its dynamically scoped function calls.

Example:

```bash
#!/usr/bin/env bash

name="Global"

show_name() {
    local name="Local"

    echo "Inside function: $name"
}

show_name

echo "Outside function: $name"
```

Output:

```text
Inside function: Local
Outside function: Global
```

Use `local` for temporary function variables to prevent unintended modification of variables outside the function.

# 🗁 Read-Only Variables

The `readonly` keyword makes a variable read-only.

Example:

```bash
#!/usr/bin/env bash

readonly APP_NAME="MyApplication"
readonly PORT=8080

echo "$APP_NAME"
echo "$PORT"
```

Attempting to change a read-only variable produces an error.

```bash
APP_NAME="NewApplication"
```

Read-only variables are useful for configuration values that should not change during script execution.

A variable can also be declared and assigned using:

```bash
declare -r VERSION="1.0.0"
```

# 🗁 Environment Variables

Environment variables provide configuration values to processes.

Unlike ordinary shell variables, environment variables are inherited by child processes when exported.

Example:

```bash
APP_ENV="production"

export APP_ENV
```

Or declare and export in one command:

```bash
export APP_PORT=8080
```

Inspect the value:

```bash
echo "$APP_ENV"
```

List environment variables:

```bash
printenv
```

Inspect a specific variable:

```bash
printenv APP_ENV
```

The `export` command marks a shell variable for inclusion in the environment of subsequently executed child processes.

# 🗁 Common Environment Variables

Linux and Bash provide several commonly used environment variables.

| Variable | Description |
|---|---|
| `HOME` | Current user's home directory |
| `USER` | Username associated with the current session |
| `SHELL` | Configured login shell |
| `PATH` | Directories searched for executable commands |
| `PWD` | Current working directory |
| `OLDPWD` | Previous working directory |
| `HOSTNAME` | Hostname, when provided in the environment |
| `LANG` | Default locale setting |
| `TERM` | Terminal type |
| `EDITOR` | Preferred command-line editor |
| `TMPDIR` | Temporary directory preference used by many programs |

Inspect several variables:

```bash
echo "Home: $HOME"
echo "User: $USER"
echo "Shell: $SHELL"
echo "Path: $PATH"
echo "Directory: $PWD"
```

Not every environment variable is guaranteed to exist in every execution environment.

# 🗁 The PATH Variable

`PATH` contains a colon-separated list of directories that the shell searches when executing commands without an explicit path.

Example:

```bash
echo "$PATH"
```

Temporarily add a directory:

```bash
export PATH="$PATH:$HOME/bin"
```

Place the directory first in the search order:

```bash
export PATH="$HOME/bin:$PATH"
```

Inspect the executable selected by the shell:

```bash
command -v bash
```

Important considerations:

* Use absolute directory paths when possible.
* Avoid adding untrusted directories to `PATH`.
* Do not overwrite the existing value accidentally.
* Understand that directory order determines command lookup precedence.

# 🗁 Unset Variables

The `unset` command removes a variable from the current shell environment.

Example:

```bash
username="admin"

echo "$username"

unset username

echo "${username:-Not defined}"
```

Output:

```text
admin
Not defined
```

Removing an exported variable also removes it from the current shell's environment.

```bash
export API_URL="https://api.example.com"

unset API_URL
```

# 🗁 Default Values and Parameter Expansion

Bash parameter expansion provides useful ways to handle missing or empty variables.

Consider these operators:

| Syntax | Behavior |
|---|---|
| `${var:-default}` | Use default when `var` is unset or empty |
| `${var-default}` | Use default only when `var` is unset |
| `${var:=default}` | Assign default when `var` is unset or empty |
| `${var=default}` | Assign default only when `var` is unset |
| `${var:?message}` | Display an error and exit a non-interactive shell if `var` is unset or empty |
| `${var?message}` | Display an error if `var` is unset |

Example:

```bash
#!/usr/bin/env bash

username="${USERNAME:-guest}"

echo "Welcome, $username"
```

If `USERNAME` is unset or empty, the script uses `guest`.

**Default value without assignment:**

```bash
name=""

echo "${name:-Anonymous}"
```

Output:

```text
Anonymous
```

**Assign a default value:**

```bash
name=""

name="${name:=Anonymous}"

echo "$name"
```

Output:

```text
Anonymous
```

**Require a variable:**

```bash
#!/usr/bin/env bash

: "${DATABASE_URL:?DATABASE_URL must be configured}"

echo "Database configuration is available."
```

This is useful for validating required configuration before a script performs its main operations.

# 🗁 Variable Length

Use `${#variable}` to determine the length of a variable's value.

Example:

```bash
username="developer"

echo "${#username}"
```

Output:

```text
9
```

This is useful for input validation and string processing.

# 🗁 String Manipulation

Bash supports several parameter expansion operations for manipulating strings.

**Remove a matching prefix:**

```bash
file="backup.tar.gz"

echo "${file#*.}"
```

Output:

```text
tar.gz
```

**Remove the longest matching prefix:**

```bash
file="backup.tar.gz"

echo "${file##*.}"
```

Output:

```text
gz
```

**Remove a matching suffix:**

```bash
file="backup.tar.gz"

echo "${file%.*}"
```

Output:

```text
backup.tar
```

**Remove the longest matching suffix:**

```bash
file="backup.tar.gz"

echo "${file%%.*}"
```

Output:

```text
backup
```

**Replace the first matching substring:**

```bash
text="Linux is powerful"

echo "${text/Linux/Ubuntu}"
```

Output:

```text
Ubuntu is powerful
```

**Replace all matching substrings:**

```bash
text="red blue red green"

echo "${text//red/black}"
```

Output:

```text
black blue black green
```

# 🗁 Command Substitution

Command substitution captures the output of a command and stores it in a variable.

Preferred syntax:

```bash
variable=$(command)
```

Example:

```bash
current_date=$(date +%Y-%m-%d)

echo "$current_date"
```

Capture the current directory:

```bash
current_directory=$(pwd)

echo "$current_directory"
```

Capture the number of files in a directory:

```bash
file_count=$(find . -maxdepth 1 -type f | wc -l)

echo "Files: $file_count"
```

Command substitution removes trailing newline characters from the command output.

Avoid the older backtick syntax:

```bash
current_date=`date`
```

The `$(...)` syntax is easier to read and supports nesting more naturally.

# 🗁 Arithmetic Variables

Bash supports integer arithmetic through arithmetic expansion.

Syntax:

```bash
$((expression))
```

Example:

```bash
a=10
b=5

sum=$((a + b))
difference=$((a - b))
product=$((a * b))
division=$((a / b))
remainder=$((a % b))

echo "Sum: $sum"
echo "Difference: $difference"
echo "Product: $product"
echo "Division: $division"
echo "Remainder: $remainder"
```

Output:

```text
Sum: 15
Difference: 5
Product: 50
Division: 2
Remainder: 0
```

Bash arithmetic uses integers by default. Division truncates the fractional part.

**Increment and decrement:**

```bash
counter=10

((counter++))
echo "$counter"

((counter--))
echo "$counter"
```

Output:

```text
11
10
```

**Compound assignment:**

```bash
counter=10

((counter += 5))
echo "$counter"

((counter *= 2))
echo "$counter"
```

Output:

```text
15
30
```

# 🗁 Integer and Floating-Point Calculations

Bash's built-in arithmetic does not provide general floating-point arithmetic.

For decimal calculations, use external tools such as `awk` or `bc`.

Using `awk`:

```bash
result=$(awk 'BEGIN { printf "%.2f", 10 / 3 }')

echo "$result"
```

Output:

```text
3.33
```

Using `bc`:

```bash
result=$(echo "scale=2; 10 / 3" | bc)

echo "$result"
```

Output:

```text
3.33
```

The required external utility must be installed and available in `PATH`.

# 🗁 Special Bash Variables

Bash provides special parameters that contain information about the current script, process, and command execution.

| Variable | Description |
|---|---|
| `$0` | Name or invocation path of the current shell script |
| `$1`, `$2`, etc. | Positional arguments |
| `$#` | Number of positional arguments |
| `$@` | All positional arguments as separate words when quoted |
| `$*` | All positional arguments as a single word when quoted |
| `$?` | Exit status of the most recently executed command |
| `$$` | Process ID of the current shell |
| `$!` | Process ID of the most recently started background job |
| `$_` | Last argument of the previous simple command, subject to Bash's rules |

Example:

```bash
#!/usr/bin/env bash

echo "Script: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Argument count: $#"
```

Execute:

```bash
bash script.sh hello world
```

Output:

```text
Script: script.sh
First argument: hello
Second argument: world
Argument count: 2
```

# 🗁 Positional Parameters

Positional parameters allow scripts to receive values from the command line.

Example:

```bash
#!/usr/bin/env bash

username="$1"
department="$2"

echo "Username: $username"
echo "Department: $department"
```

Execute:

```bash
bash employee.sh admin IT
```

Output:

```text
Username: admin
Department: IT
```

For scripts that require arguments, validate them before use:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

if (( $# < 2 )); then
    echo "Usage: $0 USERNAME DEPARTMENT" >&2
    exit 1
fi

username="$1"
department="$2"

printf 'User: %s\nDepartment: %s\n' \
    "$username" "$department"
```

# 🗁 Handling All Positional Arguments

Use `"$@"` to preserve each argument as a separate word.

Example:

```bash
#!/usr/bin/env bash

for argument in "$@"; do
    printf 'Argument: %s\n' "$argument"
done
```

Execute:

```bash
bash script.sh "hello world" Linux 8080
```

Output:

```text
Argument: hello world
Argument: Linux
Argument: 8080
```

The difference is important:

* `"$@"` preserves each original argument separately.
* `"$*"` combines all positional arguments into one word, separated by the first character of `IFS`.

Use `"$@"` when forwarding arguments to another command or function.

# 🗁 Reading User Input into Variables

The `read` builtin accepts input from the terminal or another input stream.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter your name: " username

echo "Hello, $username"
```

The `-r` option prevents backslashes from being interpreted as escape characters.

**Read multiple values:**

```bash
read -r -p "Enter first and last name: " first_name last_name

echo "First name: $first_name"
echo "Last name: $last_name"
```

**Read a password securely:**

```bash
read -r -s -p "Enter password: " password

printf '\nPassword received.\n'
```

The `-s` option prevents terminal echo of the entered password.

Avoid printing passwords or writing them to logs.

# 🗁 IFS and Word Splitting

`IFS` stands for Internal Field Separator.

It controls how Bash separates words during operations such as unquoted expansion and `read`.

The default separators are:

* Space.
* Tab.
* Newline.

Example:

```bash
#!/usr/bin/env bash

IFS=','

read -r first second third <<< "Linux,Windows,macOS"

printf '%s\n' "$first"
printf '%s\n' "$second"
printf '%s\n' "$third"
```

Output:

```text
Linux
Windows
macOS
```

Prefer assigning a temporary `IFS` value locally when possible:

```bash
while IFS=',' read -r username department role; do
    printf '%s works in %s as %s\n' \
        "$username" "$department" "$role"
done < employees.csv
```

This approach avoids unnecessarily changing the shell's global `IFS` value.

# 🗁 Variable Scope in Subshells

A subshell is a separate shell execution environment.

Changes made to ordinary variables inside a subshell do not modify the parent shell's variables.

Example:

```bash
#!/usr/bin/env bash

name="Parent"

(
    name="Child"
    echo "Inside subshell: $name"
)

echo "Outside subshell: $name"
```

Output:

```text
Inside subshell: Child
Outside subshell: Parent
```

Common ways to create subshell environments include:

* Parentheses: `( commands )`
* Command substitution: `$(command)`
* Asynchronous command execution: `command &`

Be aware that pipelines can execute components in subshells depending on the shell configuration and pipeline position. Bash's `lastpipe` option can affect execution of the final pipeline component.

# 🗁 declare and typeset

The `declare` builtin provides additional variable attributes and declaration options.

Common options:

| Option | Purpose |
|---|---|
| `-a` | Declare an indexed array |
| `-A` | Declare an associative array |
| `-i` | Treat the variable as an integer |
| `-l` | Convert assigned values to lowercase |
| `-u` | Convert assigned values to uppercase |
| `-r` | Make a variable read-only |
| `-x` | Export a variable |
| `-p` | Display variable attributes and values |

Examples:

**Integer variable:**

```bash
declare -i count=10

count=count+5

echo "$count"
```

Output:

```text
15
```

**Lowercase variable:**

```bash
declare -l username

username="ADMIN"

echo "$username"
```

Output:

```text
admin
```

**Uppercase variable:**

```bash
declare -u department

department="information technology"

echo "$department"
```

Output:

```text
INFORMATION TECHNOLOGY
```

Inspect variable attributes:

```bash
declare -p username
```

The `typeset` builtin is also available in Bash as a synonym for `declare`.

# 🗁 Indirect Variable Expansion

Indirect expansion allows a variable's value to identify another variable.

Syntax:

```bash
${!variable_name}
```

Example:

```bash
#!/usr/bin/env bash

username="admin"
variable_name="username"

echo "${!variable_name}"
```

Output:

```text
admin
```

Indirect expansion can be useful when working with dynamically selected variable names.

However, avoid unnecessary dynamic variable references. Associative arrays are often clearer for structured key-value data.

# 🗁 Variable Validation

Validate required values before using them in scripts.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

read -r -p "Enter server hostname: " hostname

if [[ -z "$hostname" ]]; then
    echo "Hostname cannot be empty." >&2
    exit 1
fi

printf 'Server: %s\n' "$hostname"
```

Check whether a variable is set:

```bash
if [[ -v username ]]; then
    echo "username is set"
else
    echo "username is not set"
fi
```

Check whether a variable is empty:

```bash
if [[ -z "${username:-}" ]]; then
    echo "username is empty or unset"
fi
```

Check whether a variable contains a non-empty value:

```bash
if [[ -n "${username:-}" ]]; then
    echo "username has a value"
fi
```

# 🗁 Practical Example: Application Configuration

Variables are useful for centralizing application configuration.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_NAME="Inventory System"
APP_ENV="${APP_ENV:-development}"
APP_PORT="${APP_PORT:-3000}"
LOG_DIR="${LOG_DIR:-/var/log/inventory}"

printf '%s\n' "Application: $APP_NAME"
printf '%s\n' "Environment: $APP_ENV"
printf '%s\n' "Port: $APP_PORT"
printf '%s\n' "Log directory: $LOG_DIR"
```

Run with custom environment values:

```bash
APP_ENV=production APP_PORT=8080 bash app.sh
```

Output:

```text
Application: Inventory System
Environment: production
Port: 8080
Log directory: /var/log/inventory
```

# 🗁 Practical Example: Backup Configuration

A backup script can use variables to manage paths and filenames.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

SOURCE_DIR="$HOME/Documents"
BACKUP_DIR="$HOME/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/documents_$TIMESTAMP.tar.gz"

mkdir -p "$BACKUP_DIR"

if [[ ! -d "$SOURCE_DIR" ]]; then
    echo "Source directory does not exist: $SOURCE_DIR" >&2
    exit 1
fi

tar -czf "$BACKUP_FILE" -C "$SOURCE_DIR" .

printf 'Backup created: %s\n' "$BACKUP_FILE"
```

This example demonstrates variable usage for paths, timestamps, configuration, and generated filenames.

# 🗁 Common Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Adding spaces around `=` | Invalid assignment syntax | Use `name="value"` |
| Forgetting `$` | Displays the variable name instead of its value | Use `"$name"` |
| Forgetting quotes | May cause word splitting and pathname expansion | Use `"$name"` |
| Using undefined variables | Can produce unexpected behavior | Validate variables or use default expansion |
| Using `=` for numeric arithmetic | Does not perform assignment arithmetic | Use `(( ))` or `$(( ))` |
| Assuming variables are inherited | Ordinary variables are not automatically exported | Use `export` |
| Assuming global variables are local | Functions can unintentionally modify shared values | Use `local` |
| Using `"$*"` instead of `"$@"` | Combines arguments into one word | Use `"$@"` when preserving arguments |
| Treating Bash variables as floating-point numbers | Built-in arithmetic is integer-oriented | Use `awk` or `bc` |
| Storing secrets in scripts | Credentials may be exposed | Use protected secret-management mechanisms |

# 🗁 Best Practices

1. Use meaningful and consistent variable names.
2. Quote variable expansions when appropriate.
3. Use `local` inside functions.
4. Use `readonly` for values that should not change.
5. Export only variables that child processes need.
6. Validate required variables before performing operations.
7. Use `${variable:-default}` for optional configuration.
8. Prefer `"$@"` when forwarding positional arguments.
9. Use arrays rather than building commands as unquoted strings.
10. Avoid storing sensitive credentials directly in scripts.
11. Use `printf` for predictable formatted output.
12. Keep variable configuration separate from business logic.

# 🗁 Summary

Bash variables provide the foundation for dynamic and reusable shell scripts.

Understanding assignment, expansion, scope, environment variables, parameter expansion, arithmetic, positional parameters, and special variables makes it easier to build reliable automation.

Consistent naming, correct quoting, input validation, and careful handling of environment values are essential for writing maintainable Bash scripts.
