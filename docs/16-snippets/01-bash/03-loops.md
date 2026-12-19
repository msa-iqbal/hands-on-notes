# Bash Loops

Loops allow Bash scripts to execute a block of commands repeatedly. Instead of writing the same commands multiple times, you can use loops to automate repetitive tasks.

Loops are useful for:

* Processing files and directories.
* Iterating through arrays and lists.
* Performing repetitive calculations.
* Monitoring system resources.
* Automating user and account management.
* Processing command output.
* Repeating operations until a condition changes.

Bash provides several looping structures:

* `for` loop
* `while` loop
* `until` loop
* `select` loop
* Nested loops
* Loop-control statements such as `break` and `continue`

# 🗁 for Loop

The `for` loop iterates over a list of values and executes a block of commands for each value.

Syntax:

```bash
for variable in value1 value2 value3; do
    commands
done
```

Example:

```bash
#!/usr/bin/env bash

for name in Alice Bob Charlie; do
    echo "Hello, $name!"
done
```

Output:

```text
Hello, Alice!
Hello, Bob!
Hello, Charlie!
```

The loop works as follows:

1. Assigns the first value to the variable.
2. Executes the commands inside the loop.
3. Assigns the next value.
4. Repeats until all values are processed.
5. Exits after the final iteration.

The `done` keyword closes the loop.

# 🗁 Iterating Over Numbers

A `for` loop can iterate over a sequence of numbers using brace expansion.

Example:

```bash
#!/usr/bin/env bash

for number in {1..5}; do
    echo "Number: $number"
done
```

Output:

```text
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
```

Specify an increment:

```bash
for number in {0..10..2}; do
    echo "$number"
done
```

Output:

```text
0
2
4
6
8
10
```

Brace expansion is performed by the shell before the loop executes. It works with literal values, not dynamically expanded variables.

For dynamic ranges, use arithmetic `for` loops.

# 🗁 C-Style for Loop

Bash supports a C-style `for` loop with initialization, condition, and update expressions.

Syntax:

```bash
for (( initialization; condition; update )); do
    commands
done
```

Example:

```bash
#!/usr/bin/env bash

for ((i = 1; i <= 5; i++)); do
    echo "Iteration: $i"
done
```

Output:

```text
Iteration: 1
Iteration: 2
Iteration: 3
Iteration: 4
Iteration: 5
```

The three expressions have different responsibilities:

| Expression | Purpose |
|---|---|
| Initialization | Sets the initial value |
| Condition | Determines whether another iteration should execute |
| Update | Changes the variable after each iteration |

You can also count backward:

```bash
for ((i = 5; i >= 1; i--)); do
    echo "$i"
done
```

Output:

```text
5
4
3
2
1
```

# 🗁 Dynamic Numeric Ranges

C-style loops are useful when the iteration range depends on variables.

Example:

```bash
#!/usr/bin/env bash

start=1
end=10
step=2

for ((i = start; i <= end; i += step)); do
    echo "$i"
done
```

Output:

```text
1
3
5
7
9
```

Unlike brace expansion, arithmetic expressions can use variables and calculated values.

# 🗁 Iterating Over Arrays

A `for` loop can iterate over the elements of an indexed array.

Example:

```bash
#!/usr/bin/env bash

servers=("web01" "web02" "db01" "cache01")

for server in "${servers[@]}"; do
    echo "Server: $server"
done
```

Output:

```text
Server: web01
Server: web02
Server: db01
Server: cache01
```

Use `"${array[@]}"` to preserve each array element as a separate value, including elements containing spaces.

Avoid unquoted array expansion:

```bash
for server in ${servers[@]}; do
    echo "$server"
done
```

Unquoted expansion can cause word splitting and pathname expansion.

# 🗁 Iterating Over Associative Arrays

Associative arrays store values using named keys.

Example:

```bash
#!/usr/bin/env bash

declare -A users=(
    [admin]="Administrator"
    [editor]="Content Editor"
    [viewer]="Read Only"
)

for role in "${!users[@]}"; do
    echo "$role: ${users[$role]}"
done
```

Output order is not guaranteed.

Use `"${!users[@]}"` to retrieve the keys and `"${users[$role]}"` to retrieve the corresponding values.

# 🗁 Iterating Over Files

A `for` loop can process files matching a shell pattern.

Example:

```bash
#!/usr/bin/env bash

for file in *.txt; do
    [[ -e "$file" ]] || continue

    echo "Processing: $file"
done
```

The existence check handles the case where no `.txt` files match and the pattern remains unexpanded.

Without this check, a script could attempt to process a literal filename such as `*.txt`.

For filenames containing spaces or special characters, quote variable expansions:

```bash
for file in *.log; do
    [[ -f "$file" ]] || continue

    cp -- "$file" "/tmp/backup/"
done
```

The `--` marks the end of command options for commands that support it, preventing filenames beginning with `-` from being interpreted as options.

# 🗁 Iterating Over Command-Line Arguments

Bash provides special parameters for processing arguments passed to a script.

| Parameter | Meaning |
|---|---|
| `$0` | Script name or invocation path |
| `$1`, `$2`, ... | Individual positional arguments |
| `$#` | Number of positional arguments |
| `$@` | All positional arguments |
| `$*` | All positional arguments as a combined value |

Use `"$@"` to iterate over arguments while preserving each argument as a separate item.

Example:

```bash
#!/usr/bin/env bash

for argument in "$@"; do
    echo "Argument: $argument"
done
```

Execute:

```bash
bash script.sh apple banana "green apple"
```

Output:

```text
Argument: apple
Argument: banana
Argument: green apple
```

This is the preferred approach for processing arbitrary command-line arguments.

# 🗁 while Loop

The `while` loop executes commands as long as its condition succeeds.

Syntax:

```bash
while condition; do
    commands
done
```

Example:

```bash
#!/usr/bin/env bash

counter=1

while [[ "$counter" -le 5 ]]; do
    echo "Counter: $counter"
    ((counter += 1))
done
```

Output:

```text
Counter: 1
Counter: 2
Counter: 3
Counter: 4
Counter: 5
```

The loop works as follows:

1. Evaluates the condition.
2. Executes the loop body if the condition succeeds.
3. Updates the relevant variables.
4. Evaluates the condition again.
5. Exits when the condition fails.

A `while` loop may execute zero times if its initial condition is false.

# 🗁 Infinite while Loop

A `while` loop can run continuously using a condition that always succeeds.

Example:

```bash
#!/usr/bin/env bash

while true; do
    echo "Monitoring system..."
    sleep 5
done
```

This script repeatedly displays a message every five seconds.

Stop it with `Ctrl+C`.

Infinite loops are useful for:

* Monitoring services.
* Background workers.
* Repeated health checks.
* Long-running automation processes.

Always provide an appropriate exit condition or termination mechanism.

# 🗁 Reading Input with while

A `while` loop can repeatedly collect input from users.

Example:

```bash
#!/usr/bin/env bash

while true; do
    read -r -p "Enter your name (or quit): " name

    if [[ "$name" == "quit" ]]; then
        echo "Goodbye!"
        break
    fi

    echo "Hello, $name!"
done
```

The loop continues until the user enters `quit`.

The `break` statement terminates the loop.

# 🗁 Reading Files with while

A common Bash pattern uses `while read` to process files line by line.

Example:

```bash
#!/usr/bin/env bash

file="users.txt"

while IFS= read -r line || [[ -n "$line" ]]; do
    echo "User: $line"
done < "$file"
```

Important components:

* `IFS=` prevents leading and trailing whitespace from being removed.
* `read -r` prevents backslashes from being interpreted as escape characters.
* `line` stores the current line.
* `|| [[ -n "$line" ]]` handles a final line that does not end with a newline.
* `< "$file"` redirects the file into the loop.

This approach is generally preferable to using `for line in $(cat file)` because command substitution and word splitting can corrupt lines containing spaces, tabs, or special characters.

# 🗁 Reading CSV-Like Files

For simple, line-oriented data, `while read` can process fields using a delimiter.

Example:

```bash
#!/usr/bin/env bash

file="users.csv"

while IFS=, read -r username role department; do
    printf 'User: %s | Role: %s | Department: %s\n' \
        "$username" "$role" "$department"
done < "$file"
```

Example input:

```text
alice,admin,IT
bob,editor,Marketing
charlie,viewer,Finance
```

This works for simple delimiter-separated records. It is not a complete CSV parser because standard CSV supports quoted fields, embedded delimiters, and multiline values.

Use a dedicated CSV parser when processing general-purpose CSV files.

# 🗁 Processing Command Output with while

Command output can be redirected into a loop using process substitution.

Example:

```bash
#!/usr/bin/env bash

while IFS= read -r user; do
    echo "Account: $user"
done < <(cut -d: -f1 /etc/passwd)
```

The process substitution syntax:

```bash
<(command)
```

provides the command's output through a file-like interface.

This approach keeps the loop in the current shell, so variables modified inside the loop remain available afterward.

# 🗁 Pipeline Subshell Behavior

A common Bash behavior can cause unexpected results when using loops with pipelines.

Example:

```bash
#!/usr/bin/env bash

count=0

printf '%s\n' apple banana cherry |
while IFS= read -r item; do
    ((count += 1))
done

echo "Count: $count"
```

In Bash, each command in a pipeline normally executes in a subshell environment, so changes to `count` inside the loop do not affect the parent shell.

The output is:

```text
Count: 0
```

Use process substitution when you need to preserve variable changes:

```bash
#!/usr/bin/env bash

count=0

while IFS= read -r item; do
    ((count += 1))
done < <(printf '%s\n' apple banana cherry)

echo "Count: $count"
```

Output:

```text
Count: 3
```

Bash also provides the `lastpipe` shell option, which can allow the last pipeline command to execute in the current shell under specific conditions. Process substitution is often clearer for this use case.

# 🗁 until Loop

The `until` loop executes commands while its condition fails.

It continues until the condition becomes successful.

Syntax:

```bash
until condition; do
    commands
done
```

Example:

```bash
#!/usr/bin/env bash

counter=1

until [[ "$counter" -gt 5 ]]; do
    echo "Counter: $counter"
    ((counter += 1))
done
```

Output:

```text
Counter: 1
Counter: 2
Counter: 3
Counter: 4
Counter: 5
```

The difference between `while` and `until` is:

| Loop | Execution condition |
|---|---|
| `while` | Continues while the condition succeeds |
| `until` | Continues while the condition fails |

# 🗁 Practical until Loop Example

An `until` loop can wait for a service to become available.

Example:

```bash
#!/usr/bin/env bash

host="127.0.0.1"
port=8080

until timeout 1 bash -c "echo > /dev/tcp/$host/$port" 2>/dev/null; do
    echo "Waiting for service..."
    sleep 2
done

echo "Service is available."
```

This example uses Bash's `/dev/tcp` feature to attempt a TCP connection.

The loop continues until the connection attempt succeeds.

In production scripts, include a timeout or maximum retry count so the script does not wait indefinitely.

# 🗁 select Loop

The `select` loop creates a simple numbered menu in the terminal.

Syntax:

```bash
select variable in option1 option2 option3; do
    commands
done
```

Example:

```bash
#!/usr/bin/env bash

select choice in Start Stop Restart Exit; do
    case "$choice" in
        Start)
            echo "Starting service..."
            ;;
        Stop)
            echo "Stopping service..."
            ;;
        Restart)
            echo "Restarting service..."
            ;;
        Exit)
            echo "Exiting..."
            break
            ;;
        *)
            echo "Invalid selection."
            ;;
    esac
done
```

Example interaction:

```text
1) Start
2) Stop
3) Restart
4) Exit
#?
```

The user enters a number corresponding to a menu option.

The selected value is assigned to the variable.

If the user enters an invalid selection, the variable becomes empty.

The `select` loop is useful for interactive command-line menus and administration tools.

# 🗁 Customizing the select Prompt

The `PS3` variable controls the prompt displayed by a `select` loop.

Example:

```bash
#!/usr/bin/env bash

PS3="Choose an operation: "

select choice in Install Update Remove Exit; do
    case "$choice" in
        Install)
            echo "Installing..."
            ;;
        Update)
            echo "Updating..."
            ;;
        Remove)
            echo "Removing..."
            ;;
        Exit)
            break
            ;;
        *)
            echo "Invalid option."
            ;;
    esac
done
```

This creates a more descriptive interactive prompt.

# 🗁 Nested Loops

A nested loop is a loop inside another loop.

Nested loops are useful for processing multidimensional data, generating combinations, and performing repeated operations across multiple groups.

Example:

```bash
#!/usr/bin/env bash

for row in {1..3}; do
    for column in {1..3}; do
        echo "Row: $row, Column: $column"
    done
done
```

Output:

```text
Row: 1, Column: 1
Row: 1, Column: 2
Row: 1, Column: 3
Row: 2, Column: 1
Row: 2, Column: 2
Row: 2, Column: 3
Row: 3, Column: 1
Row: 3, Column: 2
Row: 3, Column: 3
```

The inner loop completes all its iterations for each iteration of the outer loop.

# 🗁 Nested Loop with break

The `break` statement terminates the innermost loop by default.

Example:

```bash
#!/usr/bin/env bash

for i in {1..3}; do
    for j in {1..5}; do
        if (( j == 3 )); then
            break
        fi

        echo "i=$i, j=$j"
    done
done
```

The inner loop stops when `j` reaches `3`, but the outer loop continues.

Bash also supports `break n`, where `n` specifies how many nested loops to exit.

Example:

```bash
#!/usr/bin/env bash

for i in {1..3}; do
    for j in {1..5}; do
        if (( i == 2 && j == 3 )); then
            break 2
        fi

        echo "i=$i, j=$j"
    done
done

echo "Loops completed."
```

`break 2` exits both the inner and outer loops.

# 🗁 continue Statement

The `continue` statement skips the remaining commands in the current iteration and moves to the next iteration.

Example:

```bash
#!/usr/bin/env bash

for number in {1..5}; do
    if (( number == 3 )); then
        continue
    fi

    echo "$number"
done
```

Output:

```text
1
2
4
5
```

The value `3` is skipped.

# 🗁 continue in Nested Loops

By default, `continue` affects only the innermost loop.

Example:

```bash
#!/usr/bin/env bash

for i in {1..3}; do
    for j in {1..3}; do
        if (( j == 2 )); then
            continue
        fi

        echo "i=$i, j=$j"
    done
done
```

The inner loop skips the iteration where `j` equals `2`, while the outer loop continues normally.

Bash also supports `continue n` to continue at the next iteration of an enclosing loop.

# 🗁 break vs continue

| Statement | Behavior |
|---|---|
| `break` | Terminates the current loop |
| `break 2` | Terminates two nested loops |
| `continue` | Skips the remainder of the current iteration |
| `continue 2` | Continues at the next iteration of the enclosing loop |

Use `break` when the loop should stop and `continue` when only the current iteration should be skipped.

# 🗁 Looping Through Directories

Loops can automate directory inspection and file management.

Example:

```bash
#!/usr/bin/env bash

directory="/var/log"

for file in "$directory"/*; do
    [[ -f "$file" ]] || continue

    printf 'File: %s\n' "$file"
done
```

This script lists regular files in the specified directory.

To include hidden files as well, use an appropriate glob configuration or explicitly include hidden-file patterns. Be careful to avoid processing `.` and `..`.

# 🗁 Looping Through Subdirectories

Use shell glob patterns to iterate through immediate subdirectories.

Example:

```bash
#!/usr/bin/env bash

directory="/home"

for item in "$directory"/*/; do
    [[ -d "$item" ]] || continue

    echo "Directory: $item"
done
```

The trailing slash in the pattern helps match directories.

For recursive directory traversal, use `find` rather than manually constructing increasingly complex glob patterns.

# 🗁 Looping Through find Results

Use process substitution to process paths returned by `find`.

Example:

```bash
#!/usr/bin/env bash

while IFS= read -r -d '' file; do
    echo "Found: $file"
done < <(find /var/log -type f -name "*.log" -print0)
```

Important components:

* `find` searches for matching files.
* `-type f` restricts results to regular files.
* `-name "*.log"` matches log filenames.
* `-print0` separates paths using null characters.
* `read -d ''` reads until a null delimiter.
* `IFS=` preserves whitespace.
* `-r` prevents backslash interpretation.

Null-delimited processing safely handles filenames containing spaces, tabs, and newlines.

# 🗁 Looping with Multiple Conditions

A loop condition can contain multiple logical expressions.

Example:

```bash
#!/usr/bin/env bash

counter=1
limit=10

while [[ "$counter" -le "$limit" ]] && (( counter % 2 == 0 )); do
    echo "$counter"
    ((counter += 1))
done
```

This loop does not execute because the initial counter value is odd.

A more useful example:

```bash
#!/usr/bin/env bash

counter=1
limit=10

while (( counter <= limit )); do
    if (( counter % 2 == 0 )); then
        echo "$counter"
    fi

    ((counter += 1))
done
```

Output:

```text
2
4
6
8
10
```

# 🗁 Looping with Arrays and Indexes

Sometimes you need an array's index as well as its value.

Use the array's index expansion.

Example:

```bash
#!/usr/bin/env bash

languages=("Bash" "Python" "JavaScript" "TypeScript")

for index in "${!languages[@]}"; do
    printf 'Index: %s | Language: %s\n' \
        "$index" "${languages[$index]}"
done
```

Output:

```text
Index: 0 | Language: Bash
Index: 1 | Language: Python
Index: 2 | Language: JavaScript
Index: 3 | Language: TypeScript
```

This also works with arrays that have non-contiguous indexes.

# 🗁 Looping with Sequence Generation

The `seq` command generates a sequence of numbers that can be used by a loop.

Example:

```bash
#!/usr/bin/env bash

for number in $(seq 1 5); do
    echo "$number"
done
```

Output:

```text
1
2
3
4
5
```

However, command substitution creates a word-splitting context and is unnecessary for simple numeric ranges.

Prefer brace expansion for literal ranges:

```bash
for number in {1..5}; do
    echo "$number"
done
```

Or use a C-style loop for dynamic ranges:

```bash
for ((number = 1; number <= 5; number++)); do
    echo "$number"
done
```

# 🗁 Loop Execution Flow

The following diagram illustrates the execution of a typical `while` loop.

```mermaid
flowchart TD
    A([Start]) --> B[Initialize Counter]
    B --> C{Condition True?}
    C -->|Yes| D[Execute Loop Body]
    D --> E[Update Counter]
    E --> C
    C -->|No| F([End])
```

# 🗁 Practical Example: Batch File Processing

This script processes all regular `.txt` files in a directory.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

source_dir="./documents"
output_dir="./processed"

if [[ ! -d "$source_dir" ]]; then
    echo "Source directory not found." >&2
    exit 1
fi

mkdir -p "$output_dir"

for file in "$source_dir"/*.txt; do
    [[ -f "$file" ]] || continue

    filename="${file##*/}"

    if cp -- "$file" "$output_dir/$filename"; then
        echo "Processed: $filename"
    else
        echo "Failed: $filename" >&2
        exit 1
    fi
done

echo "File processing completed."
```

The script:

1. Checks whether the source directory exists.
2. Creates the output directory.
3. Finds matching text files.
4. Extracts each filename.
5. Copies each file.
6. Reports success or failure.

# 🗁 Practical Example: Number Guessing Game

A `while` loop can repeatedly accept user input until the correct answer is entered.

```bash
#!/usr/bin/env bash

set -u

secret_number=7

while true; do
    read -r -p "Guess a number between 1 and 10: " guess

    if [[ ! "$guess" =~ ^[0-9]+$ ]]; then
        echo "Please enter a valid number."
        continue
    fi

    if (( guess < 1 || guess > 10 )); then
        echo "Number must be between 1 and 10."
    elif (( guess < secret_number )); then
        echo "Too low."
    elif (( guess > secret_number )); then
        echo "Too high."
    else
        echo "Correct! You won."
        break
    fi
done
```

This example demonstrates input validation, numeric comparisons, `continue`, and `break`.

# 🗁 Practical Example: Service Monitoring Loop

This example periodically checks whether a systemd service is active.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

service_name="ssh"
interval=10

while true; do
    if systemctl is-active --quiet "$service_name"; then
        echo "$(date '+%F %T') - $service_name is running."
    else
        echo "$(date '+%F %T') - WARNING: $service_name is not running."
    fi

    sleep "$interval"
done
```

The script checks the service every ten seconds.

Use `Ctrl+C` to stop the monitoring process.

For production monitoring, consider structured logging, retry limits, alerting, and a service manager such as systemd.

# 🗁 Practical Example: Retry Failed Commands

Loops are useful for retrying operations that may fail temporarily.

Example:

```bash
#!/usr/bin/env bash

set -u

max_attempts=5
attempt=1

until curl -fsS --max-time 5 https://example.com >/dev/null; do
    if (( attempt >= max_attempts )); then
        echo "Operation failed after $attempt attempts." >&2
        exit 1
    fi

    echo "Attempt $attempt failed. Retrying..."
    ((attempt += 1))

    sleep 2
done

echo "Operation completed successfully."
```

The script:

1. Attempts an HTTP request.
2. Checks whether the request succeeds.
3. Tracks the number of attempts.
4. Waits before retrying.
5. Stops after the maximum number of attempts.

In production, use appropriate retry policies, exponential backoff, and handling for permanent errors.

# 🗁 Practical Example: User Account Processing

This script iterates over a list of usernames and checks whether each account exists.

```bash
#!/usr/bin/env bash

users=("root" "nobody" "daemon" "unknownuser")

for username in "${users[@]}"; do
    if id "$username" >/dev/null 2>&1; then
        echo "$username: Account exists."
    else
        echo "$username: Account not found."
    fi
done
```

The `id` command retrieves account information and returns a non-zero exit status when the account cannot be resolved.

This example is useful for basic Linux account audits.

# 🗁 Practical Example: Generate Backup Directories

A loop can create a series of directories for organizing backups.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

base_dir="./backups"

mkdir -p "$base_dir"

for day in {01..07}; do
    directory="$base_dir/day-$day"

    mkdir -p "$directory"

    echo "Created: $directory"
done
```

This creates seven directories:

```text
backups/
├── day-01/
├── day-02/
├── day-03/
├── day-04/
├── day-05/
├── day-06/
└── day-07/
```

# 🗁 Common Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Forgetting `done` | Loop syntax becomes incomplete | Close every loop with `done` |
| Missing spaces around loop keywords | Causes syntax errors | Follow Bash loop syntax |
| Forgetting to update a counter | Can create an infinite loop | Update loop variables correctly |
| Using unquoted array expansion | Breaks elements containing spaces | Use `"${array[@]}"` |
| Using `for line in $(cat file)` | Splits file contents into words | Use `while IFS= read -r` |
| Ignoring pipeline subshells | Variable changes may be lost | Use process substitution |
| Not handling unmatched globs | A literal pattern may be processed | Check whether each match exists |
| Using `break` incorrectly | Exits only the innermost loop by default | Use `break n` when necessary |
| Using `continue` incorrectly | Skips only the current iteration | Understand nested-loop behavior |
| Forgetting to quote filenames | Special characters can cause unexpected expansion | Quote path variables |
| Creating an uncontrolled infinite loop | Script may consume resources indefinitely | Add an exit condition or termination mechanism |

# 🗁 Best Practices

1. Choose the loop type according to the problem.
2. Use `for` when iterating over a known collection.
3. Use `while` when repetition depends on a condition.
4. Use `until` when waiting for a condition to become successful.
5. Use C-style loops for dynamic numeric ranges.
6. Quote array expansions using `"${array[@]}"`.
7. Process files line by line with `while IFS= read -r`.
8. Use null-delimited input when processing arbitrary filenames.
9. Avoid unnecessary command substitution in loops.
10. Keep loop bodies small and readable.
11. Use functions to separate complex operations.
12. Add retry limits and timeouts to monitoring and retry loops.
13. Use `break` and `continue` only when they improve clarity.
14. Be aware of subshell behavior when using pipelines.
15. Test loops with empty input, missing files, and unexpected values.

# 🗁 Summary

Loops are an essential part of Bash scripting because they allow commands to execute repeatedly without duplicating code.

The main looping structures are:

* `for` for iterating over values, arrays, files, and arguments.
* C-style `for` for numeric iteration.
* `while` for repeating commands while a condition succeeds.
* `until` for repeating commands until a condition succeeds.
* `select` for creating interactive menus.
* Nested loops for handling multiple levels of iteration.

The `break` and `continue` statements provide additional control over loop execution.

Combining loops with arrays, functions, file processing, and conditional statements makes Bash suitable for a wide range of system administration and automation tasks.
