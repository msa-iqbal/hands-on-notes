# Bash Conditions

Conditional statements allow Bash scripts to make decisions based on conditions. They control which commands execute depending on whether an expression evaluates to true or false.

Conditions are essential for:

* Validating user input.
* Checking whether files and directories exist.
* Comparing strings and numbers.
* Handling command success and failure.
* Controlling application and system workflows.
* Implementing access checks and automation logic.

Bash provides several conditional mechanisms:

* `if`, `elif`, and `else` statements.
* `[[ ... ]]` conditional expressions.
* `[ ... ]` test commands.
* `(( ... ))` arithmetic conditions.
* `case` statements.
* Logical operators and command exit statuses.

# 🗁 Basic if Statement

The `if` statement executes commands when a condition succeeds.

Syntax:

```bash
if condition; then
    commands
fi
```

Example:

```bash
#!/usr/bin/env bash

age=25

if [[ "$age" -ge 18 ]]; then
    echo "You are an adult."
fi
```

Output:

```text
You are an adult.
```

The `fi` keyword closes an `if` statement.

In Bash, a condition is considered successful when the command or expression returns an exit status of `0`.

An unsuccessful condition returns a non-zero exit status.

# 🗁 if-else Statement

Use `else` to execute an alternative block when the condition fails.

Syntax:

```bash
if condition; then
    commands_if_true
else
    commands_if_false
fi
```

Example:

```bash
#!/usr/bin/env bash

age=16

if [[ "$age" -ge 18 ]]; then
    echo "Access granted."
else
    echo "Access denied."
fi
```

Output:

```text
Access denied.
```

# 🗁 if-elif-else Statement

Use `elif` to test multiple conditions in sequence.

Syntax:

```bash
if condition1; then
    commands
elif condition2; then
    commands
elif condition3; then
    commands
else
    commands
fi
```

Example:

```bash
#!/usr/bin/env bash

marks=85

if [[ "$marks" -ge 90 ]]; then
    echo "Grade: A+"
elif [[ "$marks" -ge 80 ]]; then
    echo "Grade: A"
elif [[ "$marks" -ge 70 ]]; then
    echo "Grade: B"
elif [[ "$marks" -ge 60 ]]; then
    echo "Grade: C"
else
    echo "Grade: F"
fi
```

Output:

```text
Grade: A
```

Bash evaluates conditions from top to bottom. Once a condition succeeds, its block executes and the remaining branches are skipped.

Order conditions carefully. More specific or higher-threshold conditions should generally appear before broader conditions.

# 🗁 Numeric Comparisons

Bash provides comparison operators for integer values.

| Operator | Meaning |
|---|---|
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-gt` | Greater than |
| `-ge` | Greater than or equal to |
| `-lt` | Less than |
| `-le` | Less than or equal to |

Example:

```bash
#!/usr/bin/env bash

a=20
b=10

if [[ "$a" -gt "$b" ]]; then
    echo "$a is greater than $b"
fi
```

Output:

```text
20 is greater than 10
```

Additional examples:

```bash
[[ "$a" -eq "$b" ]]  # Equal
[[ "$a" -ne "$b" ]]  # Not equal
[[ "$a" -ge "$b" ]]  # Greater than or equal
[[ "$a" -lt "$b" ]]  # Less than
[[ "$a" -le "$b" ]]  # Less than or equal
```

These operators compare integer values, not arbitrary floating-point numbers.

# 🗁 Arithmetic Conditions

Bash supports arithmetic evaluation using `(( ... ))`.

This is often more readable than using `-eq`, `-gt`, and similar operators for numeric expressions.

Example:

```bash
#!/usr/bin/env bash

number=15

if (( number > 10 )); then
    echo "Number is greater than 10."
fi
```

Output:

```text
Number is greater than 10.
```

Arithmetic comparisons:

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `>=` | Greater than or equal |
| `<` | Less than |
| `<=` | Less than or equal |

Example:

```bash
#!/usr/bin/env bash

a=20
b=10

if (( a > b )); then
    echo "A is greater than B."
fi

if (( a == 20 )); then
    echo "A equals 20."
fi
```

Arithmetic evaluation treats a non-zero result as true and zero as false.

Variable names generally do not need `$` inside arithmetic expressions.

Be careful when using arithmetic commands as standalone commands under `set -e`: a zero arithmetic result produces a non-zero command status.

# 🗁 String Comparisons

Bash supports string comparison operators inside `[[ ... ]]`.

| Operator | Meaning |
|---|---|
| `==` | Strings are equal |
| `!=` | Strings are different |
| `<` | String sorts before another string |
| `>` | String sorts after another string |
| `-z` | String is empty |
| `-n` | String is not empty |

**Equality:**

```bash
#!/usr/bin/env bash

username="admin"

if [[ "$username" == "admin" ]]; then
    echo "Administrator detected."
fi
```

**Inequality:**

```bash
status="inactive"

if [[ "$status" != "active" ]]; then
    echo "Account is not active."
fi
```

**Empty string:**

```bash
username=""

if [[ -z "$username" ]]; then
    echo "Username is empty."
fi
```

**Non-empty string:**

```bash
username="developer"

if [[ -n "$username" ]]; then
    echo "Username is provided."
fi
```

When comparing strings, quote variable expansions to avoid unexpected behavior and improve clarity.

# 🗁 Lexicographical String Comparison

The `<` and `>` operators inside `[[ ... ]]` perform lexicographical comparisons using the current locale's collation rules.

Example:

```bash
#!/usr/bin/env bash

first="apple"
second="banana"

if [[ "$first" < "$second" ]]; then
    echo "$first comes before $second."
fi
```

Output:

```text
apple comes before banana.
```

For predictable results across environments, set an appropriate locale when the exact ordering matters.

```bash
export LC_ALL=C
```

Do not confuse string ordering with numeric comparison.

For example:

```bash
[[ "100" < "20" ]]
```

This is a string comparison, not a numeric comparison.

Use arithmetic evaluation for numeric values:

```bash
(( 100 < 20 ))
```

# 🗁 File and Directory Conditions

Bash provides file-test operators to check file types, permissions, and properties.

| Operator | Meaning |
|---|---|
| `-e` | Path exists |
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-L` | Symbolic link exists |
| `-r` | Path is readable |
| `-w` | Path is writable |
| `-x` | Path is executable |
| `-s` | File exists and has a size greater than zero |
| `-b` | Block device exists |
| `-c` | Character device exists |
| `-p` | Named pipe exists |
| `-S` | Unix domain socket exists |
| `-O` | File is owned by the effective user ID |
| `-G` | File is owned by the effective group ID |
| `-N` | File has been modified since it was last read |

**Check whether a file exists:**

```bash
#!/usr/bin/env bash

file="config.txt"

if [[ -e "$file" ]]; then
    echo "Path exists."
else
    echo "Path does not exist."
fi
```

**Check whether a regular file exists:**

```bash
if [[ -f "config.txt" ]]; then
    echo "Regular file found."
fi
```

**Check whether a directory exists:**

```bash
if [[ -d "/var/log" ]]; then
    echo "Log directory exists."
fi
```

**Check file permissions:**

```bash
file="backup.sh"

if [[ -r "$file" ]]; then
    echo "File is readable."
fi

if [[ -w "$file" ]]; then
    echo "File is writable."
fi

if [[ -x "$file" ]]; then
    echo "File is executable."
fi
```

These tests indicate permissions and access as evaluated for the current process. They do not guarantee that a later operation will succeed because permissions, filesystems, or paths can change.

# 🗁 Comparing Files

Bash supports conditions for comparing file metadata.

| Operator | Meaning |
|---|---|
| `-nt` | First file is newer than the second |
| `-ot` | First file is older than the second |
| `-ef` | Both paths refer to the same file |

Example:

```bash
#!/usr/bin/env bash

file1="source.txt"
file2="backup.txt"

if [[ "$file1" -nt "$file2" ]]; then
    echo "Source is newer than backup."
fi
```

Check whether two paths refer to the same file:

```bash
if [[ "$file1" -ef "$file2" ]]; then
    echo "Both paths reference the same file."
fi
```

These operators are useful for backup scripts, synchronization checks, and file-management automation.

# 🗁 Logical AND Operator

The logical AND operator requires all specified conditions to succeed.

Inside `[[ ... ]]`, use `&&`.

Example:

```bash
#!/usr/bin/env bash

age=25
country="Bangladesh"

if [[ "$age" -ge 18 && "$country" == "Bangladesh" ]]; then
    echo "Conditions satisfied."
fi
```

Output:

```text
Conditions satisfied.
```

The command executes the conditional block only when both conditions are true.

# 🗁 Logical OR Operator

The logical OR operator succeeds when at least one condition succeeds.

Inside `[[ ... ]]`, use `||`.

Example:

```bash
#!/usr/bin/env bash

role="editor"

if [[ "$role" == "admin" || "$role" == "editor" ]]; then
    echo "Access permitted."
fi
```

Output:

```text
Access permitted.
```

# 🗁 Logical NOT Operator

The logical NOT operator reverses the result of a condition.

Inside `[[ ... ]]`, use `!`.

Example:

```bash
#!/usr/bin/env bash

file="config.txt"

if [[ ! -f "$file" ]]; then
    echo "Configuration file not found."
fi
```

This is useful for checking whether a required resource is missing.

# 🗁 Combining Multiple Conditions

You can combine AND, OR, and NOT operators to create more complex conditions.

Example:

```bash
#!/usr/bin/env bash

username="admin"
status="active"
role="editor"

if [[ "$username" == "admin" && "$status" == "active" ]] ||
   [[ "$role" == "admin" ]]; then
    echo "Access permitted."
else
    echo "Access denied."
fi
```

Using separate conditional groups improves readability and makes logical precedence easier to understand.

# 🗁 The test Command

The `test` command evaluates conditional expressions.

These forms are equivalent:

```bash
test "$age" -ge 18
```

```bash
[ "$age" -ge 18 ]
```

Example:

```bash
#!/usr/bin/env bash

age=21

if test "$age" -ge 18; then
    echo "Adult."
fi
```

The square-bracket form is commonly used in shell scripts.

Important syntax rules:

* A space is required after `[`.
* A space is required before `]`.
* Quote variable expansions.
* The closing `]` is a separate command argument.

Correct:

```bash
if [ "$status" = "active" ]; then
    echo "Active."
fi
```

Incorrect:

```bash
if ["$status" = "active"]; then
    echo "Active."
fi
```

# 🗁 The [[ ]] Conditional Expression

Bash provides `[[ ... ]]` as an extended conditional expression.

It offers features beyond the traditional `[ ... ]` test command.

Example:

```bash
#!/usr/bin/env bash

filename="report.txt"

if [[ "$filename" == *.txt ]]; then
    echo "Text file detected."
fi
```

Advantages of `[[ ... ]]` include:

* No pathname expansion or word splitting on ordinary unquoted variable expansions within the expression.
* Pattern matching with `==` and `!=`.
* Regular-expression matching with `=~`.
* Logical operators such as `&&` and `||`.
* Safer handling of empty variables in many conditional expressions.

`[[ ... ]]` is a Bash feature and is not portable to every POSIX shell.

Use `[ ... ]` when writing scripts that must work with a wider range of POSIX-compatible shells.

# 🗁 Pattern Matching in Conditions

The `[[ ... ]]` expression supports shell pattern matching.

Example:

```bash
#!/usr/bin/env bash

filename="backup.tar.gz"

if [[ "$filename" == *.gz ]]; then
    echo "Compressed archive detected."
fi
```

Common patterns:

| Pattern | Meaning |
|---|---|
| `*` | Matches zero or more characters |
| `?` | Matches exactly one character |
| `[abc]` | Matches one character from the set |
| `[0-9]` | Matches one character in the range |
| `[!abc]` | Matches one character not in the set |

Example:

```bash
#!/usr/bin/env bash

filename="report2026.txt"

if [[ "$filename" == report*.txt ]]; then
    echo "Report file detected."
fi
```

When using `==` inside `[[ ... ]]`, an unquoted right-hand pattern is interpreted as a shell pattern.

Quoting the pattern makes it a literal string:

```bash
pattern="*.txt"

if [[ "$filename" == $pattern ]]; then
    echo "Matches the pattern."
fi
```

# 🗁 Regular Expression Matching

Bash supports regular-expression matching with the `=~` operator inside `[[ ... ]]`.

Example:

```bash
#!/usr/bin/env bash

email="developer@example.com"

if [[ "$email" =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Email format looks valid."
else
    echo "Invalid email format."
fi
```

The regular expression is interpreted using POSIX extended regular expression syntax.

Important points:

* The right-hand regular expression should generally be unquoted.
* Quoting the entire regular expression makes it a literal string.
* Matching does not automatically validate whether an email address actually exists.
* Regular expressions should be designed according to the validation requirements.

Capture matched groups using the `BASH_REMATCH` array.

Example:

```bash
#!/usr/bin/env bash

version="v2.15.3"

if [[ "$version" =~ ^v([0-9]+)\.([0-9]+)\.([0-9]+)$ ]]; then
    echo "Major: ${BASH_REMATCH[1]}"
    echo "Minor: ${BASH_REMATCH[2]}"
    echo "Patch: ${BASH_REMATCH[3]}"
fi
```

Output:

```text
Major: 2
Minor: 15
Patch: 3
```

`BASH_REMATCH[0]` contains the entire matched string, while subsequent elements contain captured groups.

# 🗁 Command Exit Status Conditions

In Bash, commands communicate success or failure through exit statuses.

* `0` indicates success.
* A non-zero value indicates failure or another command-specific status.

Use a command directly as an `if` condition.

Example:

```bash
#!/usr/bin/env bash

if ping -c 1 -W 2 example.com >/dev/null 2>&1; then
    echo "Host is reachable."
else
    echo "Host is unreachable."
fi
```

This is generally preferable to manually checking `$?` immediately afterward.

Another example:

```bash
#!/usr/bin/env bash

if mkdir -p "/tmp/application-data"; then
    echo "Directory is ready."
else
    echo "Directory creation failed."
    exit 1
fi
```

A command's exit status is not always a simple indication of a universal success condition. Interpret it according to that command's documented behavior.

# 🗁 Checking Exit Status with $?

The special parameter `$?` contains the exit status of the most recently executed command.

Example:

```bash
#!/usr/bin/env bash

mkdir -p "/tmp/test-directory"

status=$?

if [[ "$status" -eq 0 ]]; then
    echo "Command succeeded."
else
    echo "Command failed with status: $status"
fi
```

Store `$?` immediately if you need to inspect it. Any subsequent command can overwrite its value.

A direct `if` condition is usually simpler:

```bash
if mkdir -p "/tmp/test-directory"; then
    echo "Command succeeded."
else
    echo "Command failed."
fi
```

# 🗁 The case Statement

The `case` statement compares a value against multiple patterns.

It is useful when a script needs to handle several known options or commands.

Syntax:

```bash
case "$variable" in
    pattern1)
        commands
        ;;
    pattern2)
        commands
        ;;
    *)
        default_commands
        ;;
esac
```

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter a choice (start, stop, restart): " action

case "$action" in
    start)
        echo "Starting service..."
        ;;
    stop)
        echo "Stopping service..."
        ;;
    restart)
        echo "Restarting service..."
        ;;
    *)
        echo "Invalid action."
        ;;
esac
```

The `;;` terminates a case branch, while `esac` closes the statement.

# 🗁 Multiple Patterns in case

Multiple patterns can share the same command block by separating patterns with `|`.

Example:

```bash
#!/usr/bin/env bash

read -r -p "Enter file name: " filename

case "$filename" in
    *.jpg|*.jpeg|*.png)
        echo "Image file."
        ;;
    *.pdf)
        echo "PDF document."
        ;;
    *.txt|*.md)
        echo "Text document."
        ;;
    *)
        echo "Unknown file type."
        ;;
esac
```

This is useful for extension-based processing, command selection, and menu-driven scripts.

# 🗁 case Terminators

Bash provides several case terminators.

| Terminator | Behavior |
|---|---|
| `;;` | Stops processing the case statement after the matching branch |
| `;&` | Executes the next branch's commands without testing its pattern |
| `;;&` | Continues testing subsequent patterns |

Example using `;&`:

```bash
#!/usr/bin/env bash

value="start"

case "$value" in
    start)
        echo "Starting..."
        ;&
    stop)
        echo "Stopping..."
        ;;
esac
```

Output:

```text
Starting...
Stopping...
```

Example using `;;&`:

```bash
#!/usr/bin/env bash

value="admin"

case "$value" in
    admin)
        echo "Administrator role."
        ;;&
    *)
        echo "Role processed."
        ;;
esac
```

Output:

```text
Administrator role.
Role processed.
```

These advanced terminators are useful in specialized workflows, but ordinary `;;` is sufficient for most scripts.

# 🗁 Nested Conditions

An `if` statement can contain another `if` statement.

This is called a nested conditional.

Example:

```bash
#!/usr/bin/env bash

username="admin"
password="secret123"

if [[ "$username" == "admin" ]]; then
    if [[ "$password" == "secret123" ]]; then
        echo "Login successful."
    else
        echo "Invalid password."
    fi
else
    echo "Unknown user."
fi
```

Nested conditions are useful when a second decision depends on the result of a first decision.

For complex validation, consider separating checks into functions to improve readability and testability.

# 🗁 Conditional Expressions with Functions

Functions can encapsulate reusable conditions.

Example:

```bash
#!/usr/bin/env bash

is_root() {
    [[ "$EUID" -eq 0 ]]
}

if is_root; then
    echo "Running as root."
else
    echo "Running as a regular user."
fi
```

Another example:

```bash
#!/usr/bin/env bash

is_valid_port() {
    local port="$1"

    [[ "$port" =~ ^[0-9]+$ ]] &&
        (( port >= 1 && port <= 65535 ))
}

port=8080

if is_valid_port "$port"; then
    echo "Valid port."
else
    echo "Invalid port."
fi
```

A function used as a condition should return an appropriate exit status.

# 🗁 Practical Example: User Access Validation

This example checks whether a username and account status satisfy an access policy.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

username="${1:-}"
status="${2:-}"

if [[ -z "$username" || -z "$status" ]]; then
    echo "Usage: $0 USERNAME STATUS" >&2
    exit 1
fi

if [[ "$status" == "active" && "$username" == "admin" ]]; then
    echo "Administrator access granted."
elif [[ "$status" == "active" ]]; then
    echo "Standard access granted."
else
    echo "Access denied."
fi
```

Execute:

```bash
bash access.sh admin active
```

Output:

```text
Administrator access granted.
```

This is an illustrative decision-making example, not a replacement for real authentication and authorization controls.

# 🗁 Practical Example: Disk Space Monitoring

Conditions can be used to monitor disk utilization and generate alerts.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

threshold=80

usage=$(df -P / | awk 'NR == 2 { gsub(/%/, "", $5); print $5 }')

if [[ ! "$usage" =~ ^[0-9]+$ ]]; then
    echo "Unable to determine disk usage." >&2
    exit 1
fi

if (( usage >= threshold )); then
    echo "WARNING: Disk usage is ${usage}%."
else
    echo "Disk usage is normal: ${usage}%."
fi
```

The script:

1. Defines a disk usage threshold.
2. Retrieves filesystem utilization.
3. Removes the percentage sign.
4. Validates the resulting numeric value.
5. Compares usage against the threshold.
6. Displays an appropriate status message.

# 🗁 Practical Example: Service Status Check

A service-monitoring script can use conditional statements to inspect systemd service status.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

service_name="ssh"

if systemctl is-active --quiet "$service_name"; then
    echo "$service_name is running."
else
    echo "$service_name is not running."
fi
```

To check whether a service is enabled at startup:

```bash
if systemctl is-enabled --quiet "$service_name"; then
    echo "$service_name is enabled."
else
    echo "$service_name is not enabled."
fi
```

These checks distinguish runtime activity from startup configuration.

# 🗁 Practical Example: Backup File Validation

Conditions can validate backup files before further processing.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

backup_file="/backups/database.sql"

if [[ ! -e "$backup_file" ]]; then
    echo "Backup file does not exist." >&2
    exit 1
elif [[ ! -f "$backup_file" ]]; then
    echo "Backup path is not a regular file." >&2
    exit 1
elif [[ ! -s "$backup_file" ]]; then
    echo "Backup file is empty." >&2
    exit 1
else
    echo "Backup file is available."
fi
```

This checks existence, file type, and non-zero size. For database backups, additional integrity checks are needed to establish that the contents are valid and restorable.

# 🗁 Conditional Execution with && and ||

Bash allows commands to be chained using logical operators.

**Execute the second command only if the first succeeds:**

```bash
mkdir -p /tmp/app && echo "Directory created."
```

**Execute the second command only if the first fails:**

```bash
test -f config.txt || echo "Configuration file missing."
```

**Combine both operators:**

```bash
mkdir -p /tmp/app && echo "Ready." || echo "Operation failed."
```

Be careful with chained commands. The final `||` branch can execute when the first command succeeds but the middle command fails.

For multi-step workflows, an explicit `if` statement is often clearer and easier to maintain.

# 🗁 Conditional Execution and set -e

The `set -e` option causes a non-interactive Bash shell to exit in many situations when a command returns a non-zero status.

However, its behavior has important exceptions, especially in conditional contexts.

Commands used as conditions in `if`, `while`, and `until` statements are generally exempt from causing an immediate exit.

Example:

```bash
#!/usr/bin/env bash

set -e

if grep -q "ERROR" application.log; then
    echo "Errors found."
else
    echo "No errors found."
fi
```

A failed `grep` search is an expected condition here, not necessarily a script failure.

Do not treat `set -e` as a complete error-handling strategy. Explicitly check the results of important operations and handle expected failures deliberately.

# 🗁 Conditional Flow Diagram

The following diagram illustrates a typical `if-elif-else` decision flow.

```mermaid
flowchart TD
    A([Start]) --> B[Read Input]
    B --> C{Input Valid?}
    C -->|No| D[Display Error]
    C -->|Yes| E{User Authorized?}
    E -->|Yes| F[Grant Access]
    E -->|No| G[Reject Access]
    D --> H([End])
    F --> H
    G --> H
```

# 🗁 Common Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Missing `fi` | Conditional block remains incomplete | Close every `if` statement with `fi` |
| Missing spaces in `[ ]` | Test expression syntax becomes invalid | Use `[ "$value" = "x" ]` |
| Using `=` for numeric comparison | May perform string comparison instead | Use `-eq` or `(( ))` |
| Using `>` outside `[[ ]]` | Can be interpreted as output redirection | Use `[[ "$a" > "$b" ]]` |
| Forgetting quotes | Can cause word splitting and pathname expansion | Quote variable expansions |
| Using `-z` incorrectly | Checks for an empty string, not a missing file | Use the appropriate file-test operator |
| Confusing `&&` and `||` | Produces incorrect decision logic | Verify the intended logical relationship |
| Using `==` with floating-point values | Bash arithmetic does not provide general floating-point comparison | Use `awk` or another suitable tool |
| Assuming `set -e` handles every failure | Some failing commands do not terminate the script | Use explicit error handling |
| Treating pattern matching as regular expressions | Shell patterns and regular expressions have different syntax | Use `==` for patterns and `=~` for regex |

# 🗁 Best Practices

1. Prefer `[[ ... ]]` for Bash-specific conditional expressions.
2. Use `(( ... ))` for integer arithmetic comparisons.
3. Quote variable expansions when appropriate.
4. Use descriptive variable names and readable conditions.
5. Keep complex conditions organized across multiple lines.
6. Use `case` for matching multiple known values.
7. Validate command-line arguments before processing them.
8. Check command exit statuses directly with `if`.
9. Use functions to encapsulate reusable validation logic.
10. Handle expected failures explicitly.
11. Avoid deeply nested conditional statements when simpler logic is possible.
12. Do not rely on file permission checks as a guarantee that a later operation will succeed.
13. Use regular expressions only when pattern matching is insufficient.
14. Test scripts with empty values, missing files, invalid input, and unexpected command failures.

# 🗁 Summary

Conditional statements are fundamental to Bash scripting because they allow scripts to make decisions and respond to different situations.

The most important conditional mechanisms are:

* `if`, `elif`, and `else` for decision-making.
* `[[ ... ]]` for string, file, and pattern conditions.
* `(( ... ))` for arithmetic comparisons.
* `case` for matching multiple patterns.
* `&&`, `||`, and `!` for logical operations.
* Command exit statuses for handling success and failure.

Combining these features with proper input validation and explicit error handling makes Bash scripts more reliable, readable, and maintainable.
