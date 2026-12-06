# Bash Functions

Functions are reusable blocks of commands that perform a specific task. They help organize Bash scripts into smaller, manageable, and reusable units.

Instead of writing the same commands repeatedly, you can define a function once and call it whenever needed.

Functions are useful for:

* Reusing common operations.
* Organizing large scripts into logical sections.
* Reducing duplicated code.
* Improving readability and maintainability.
* Separating application logic from implementation details.
* Simplifying debugging and testing.
* Creating reusable automation utilities.

A Bash function can accept arguments, execute commands, return an exit status, and produce output.

# 🗁 Defining a Function

Bash supports two common function declaration styles.

**Style 1: Using the `function` keyword**

```bash
function greet {
    echo "Hello, World!"
}
```

**Style 2: Using the POSIX-style declaration**

```bash
greet() {
    echo "Hello, World!"
}
```

Both styles define a function named `greet`.

The second style is generally preferred when writing scripts that may need to run in other POSIX-compatible shells, although the script's shebang and other syntax must also be compatible.

# 🗁 Calling a Function

After defining a function, call it by writing its name.

Example:

```bash
#!/usr/bin/env bash

greet() {
    echo "Hello, World!"
}

greet
```

Output:

```text
Hello, World!
```

A function must be defined before it is called during normal sequential execution.

You do not need parentheses when calling a Bash function.

Correct:

```bash
greet
```

Incorrect:

```bash
greet()
```

The latter is function-definition syntax, not the normal way to invoke a function.

# 🗁 Function Naming Conventions

Function names should describe the operation they perform.

Examples:

```bash
show_message() {
    echo "System ready."
}

check_service_status() {
    systemctl is-active ssh
}

create_backup_directory() {
    mkdir -p ./backups
}
```

Recommended naming practices:

* Use descriptive names.
* Prefer lowercase letters.
* Separate words with underscores.
* Use action-oriented names.
* Avoid names that conflict with shell built-ins or commonly used commands.
* Keep naming conventions consistent throughout a project.

# 🗁 Function Parameters

Functions can receive arguments just like scripts.

Inside a function, positional parameters refer to the arguments passed to that function.

| Parameter | Meaning |
|---|---|
| `$1` | First function argument |
| `$2` | Second function argument |
| `$3` | Third function argument |
| `$#` | Number of function arguments |
| `$@` | All function arguments |
| `$*` | All function arguments as a combined value |

Example:

```bash
#!/usr/bin/env bash

greet() {
    echo "Hello, $1!"
}

greet "Alice"
greet "Bob"
```

Output:

```text
Hello, Alice!
Hello, Bob!
```

The argument is assigned to `$1` when the function is invoked.

# 🗁 Multiple Function Arguments

A function can accept multiple arguments.

Example:

```bash
#!/usr/bin/env bash

create_user_info() {
    local username="$1"
    local role="$2"
    local department="$3"

    printf 'Username: %s\n' "$username"
    printf 'Role: %s\n' "$role"
    printf 'Department: %s\n' "$department"
}

create_user_info "alice" "admin" "IT"
```

Output:

```text
Username: alice
Role: admin
Department: IT
```

Use meaningful local variable names instead of repeatedly referencing positional parameters throughout a complex function.

# 🗁 Processing All Function Arguments

Use `"$@"` when a function needs to process every argument while preserving argument boundaries.

Example:

```bash
#!/usr/bin/env bash

show_arguments() {
    for argument in "$@"; do
        printf 'Argument: %s\n' "$argument"
    done
}

show_arguments apple banana "green apple"
```

Output:

```text
Argument: apple
Argument: banana
Argument: green apple
```

The quoted `"$@"` expansion preserves each argument as a separate value, including arguments containing spaces.

Avoid unquoted `$@` because word splitting and pathname expansion can alter the original arguments.

# 🗁 Counting Function Arguments

Use `$#` to determine how many arguments were passed to a function.

Example:

```bash
#!/usr/bin/env bash

show_argument_count() {
    printf 'Total arguments: %s\n' "$#"
}

show_argument_count apple banana cherry
```

Output:

```text
Total arguments: 3
```

This is useful when validating function input.

# 🗁 Local Variables

By default, variables assigned inside Bash functions are generally available in the surrounding shell environment.

Use the `local` keyword to declare variables whose scope is limited to the function and its dynamically scoped descendants.

Example:

```bash
#!/usr/bin/env bash

username="admin"

show_user() {
    local username="guest"

    echo "Inside function: $username"
}

show_user

echo "Outside function: $username"
```

Output:

```text
Inside function: guest
Outside function: admin
```

The local variable temporarily shadows the variable with the same name in the surrounding scope.

Local variables help prevent accidental changes to global variables.

# 🗁 Global Variables

A global variable is accessible throughout the current shell environment unless shadowed by a local variable.

Example:

```bash
#!/usr/bin/env bash

application="Inventory System"

show_application() {
    echo "Application: $application"
}

show_application
```

Output:

```text
Application: Inventory System
```

Functions can read and modify global variables.

Example:

```bash
#!/usr/bin/env bash

counter=0

increase_counter() {
    ((counter += 1))
}

increase_counter
increase_counter
increase_counter

echo "Counter: $counter"
```

Output:

```text
Counter: 3
```

Use global variables deliberately. Excessive global state makes scripts harder to understand and maintain.

# 🗁 local Variables and Dynamic Scope

Bash uses dynamic scoping for local variables.

A local variable declared in one function can be visible to another function called from it.

Example:

```bash
#!/usr/bin/env bash

show_value() {
    echo "Value: $message"
}

main() {
    local message="Hello from main"
    show_value
}

main
```

Output:

```text
Value: Hello from main
```

Although `show_value` does not declare `message`, it can access the dynamically scoped local variable from its caller.

This behavior differs from lexical scoping in many programming languages.

Be aware of dynamic scope when designing reusable functions, because it can create hidden dependencies between functions.

# 🗁 Returning Values from Functions

Bash functions do not return arbitrary data through the `return` statement.

The `return` keyword sets the function's exit status, which is an integer from `0` to `255`.

Example:

```bash
#!/usr/bin/env bash

check_number() {
    if (( $1 > 0 )); then
        return 0
    else
        return 1
    fi
}

if check_number 10; then
    echo "Positive number."
else
    echo "Zero or negative number."
fi
```

Output:

```text
Positive number.
```

By convention:

* Exit status `0` indicates success.
* A non-zero exit status indicates failure or a specific unsuccessful condition.

Use `return` to communicate whether an operation succeeded, not to return strings or complex values.

# 🗁 Capturing Function Output

Use command substitution to capture output produced by a function.

Example:

```bash
#!/usr/bin/env bash

get_username() {
    echo "admin"
}

username=$(get_username)

echo "Username: $username"
```

Output:

```text
Username: admin
```

Command substitution executes the function in a subshell environment.

This means variable changes made inside the function do not persist in the calling shell.

Example:

```bash
#!/usr/bin/env bash

counter=0

increase_counter() {
    ((counter += 1))
    echo "$counter"
}

result=$(increase_counter)

echo "Result: $result"
echo "Original counter: $counter"
```

Output:

```text
Result: 1
Original counter: 0
```

The function runs in a subshell because its output is captured through command substitution.

# 🗁 Returning Multiple Values

A function can produce multiple values through standard output.

Example:

```bash
#!/usr/bin/env bash

get_system_info() {
    printf '%s\n' "$(hostname)"
    printf '%s\n' "$(uname -r)"
    printf '%s\n' "$(date +%F)"
}

system_info=$(get_system_info)

printf '%s\n' "$system_info"
```

Output resembles:

```text
server01
6.x.x
2026-12-05
```

You can also capture output into an array using `mapfile`.

Example:

```bash
#!/usr/bin/env bash

get_user_info() {
    printf '%s\n' "admin" "IT" "Active"
}

mapfile -t user_info < <(get_user_info)

printf 'Username: %s\n' "${user_info[0]}"
printf 'Department: %s\n' "${user_info[1]}"
printf 'Status: %s\n' "${user_info[2]}"
```

Output:

```text
Username: admin
Department: IT
Status: Active
```

This approach is suitable for simple line-oriented values. If returned values can contain newlines or arbitrary binary data, use a more appropriate structured format or another communication mechanism.

# 🗁 Function Exit Status

A function's exit status is normally the status of its last executed command unless an explicit `return` is used.

Example:

```bash
#!/usr/bin/env bash

check_directory() {
    [[ -d "$1" ]]
}

if check_directory "/etc"; then
    echo "Directory exists."
else
    echo "Directory does not exist."
fi
```

The conditional expression determines the function's exit status.

A function can also explicitly return the status of another command.

Example:

```bash
#!/usr/bin/env bash

check_service() {
    systemctl is-active --quiet "$1"
    return $?
}

if check_service ssh; then
    echo "Service is active."
else
    echo "Service is not active."
fi
```

In this example, `return $?` is unnecessary because the function would naturally return the status of the last command.

A simpler version is:

```bash
check_service() {
    systemctl is-active --quiet "$1"
}
```

# 🗁 Using return with Explicit Status Codes

Example:

```bash
#!/usr/bin/env bash

validate_username() {
    local username="$1"

    if [[ -z "$username" ]]; then
        echo "Username is required." >&2
        return 1
    fi

    if [[ ! "$username" =~ ^[a-z_][a-z0-9_-]*$ ]]; then
        echo "Invalid username." >&2
        return 2
    fi

    return 0
}

if validate_username "admin"; then
    echo "Username is valid."
else
    echo "Username validation failed."
fi
```

This function uses different non-zero exit statuses to represent different validation failures.

Document custom status codes when other parts of a script depend on their meanings.

# 🗁 Function Variables and readonly

The `readonly` keyword prevents a variable from being reassigned or unset.

Example:

```bash
#!/usr/bin/env bash

show_configuration() {
    local readonly app_name="Inventory"
    echo "Application: $app_name"
}

show_configuration
```

This is useful for values that should remain unchanged during a function's execution.

Be aware that `readonly` is a shell attribute. It is not a general-purpose immutable data structure.

# 🗁 Default Function Arguments

Bash does not support default function parameters in the same way as languages such as Python or JavaScript.

You can implement defaults using parameter expansion.

Example:

```bash
#!/usr/bin/env bash

greet() {
    local name="${1:-Guest}"

    echo "Hello, $name!"
}

greet "Alice"
greet
```

Output:

```text
Hello, Alice!
Hello, Guest!
```

The expression:

```bash
${1:-Guest}
```

uses `Guest` when `$1` is unset or empty.

To use a default only when the parameter is unset, use:

```bash
${1-Guest}
```

The distinction is important when an empty string is a valid argument.

# 🗁 Required Function Arguments

Validate required arguments before using them.

Example:

```bash
#!/usr/bin/env bash

create_backup() {
    local source="$1"
    local destination="$2"

    if [[ -z "$source" || -z "$destination" ]]; then
        echo "Usage: create_backup SOURCE DESTINATION" >&2
        return 1
    fi

    if [[ ! -e "$source" ]]; then
        echo "Source does not exist: $source" >&2
        return 1
    fi

    mkdir -p -- "$destination" || return 1
    cp -a -- "$source" "$destination/"
}

create_backup "./documents" "./backups"
```

The function checks its inputs before performing the operation.

For more complex functions, validate argument count, types, allowed values, and filesystem conditions explicitly.

# 🗁 Recursive Functions

A recursive function calls itself to solve a problem by reducing it into smaller problems.

Example: Calculate factorial.

```bash
#!/usr/bin/env bash

factorial() {
    local number="$1"

    if (( number <= 1 )); then
        echo 1
        return
    fi

    local previous
    previous=$(factorial "$((number - 1))")

    echo "$((number * previous))"
}

result=$(factorial 5)

echo "Factorial: $result"
```

Output:

```text
Factorial: 120
```

The factorial operation is defined as:

$$
n! = n \times (n-1)!
$$

With the base case:

$$
0! = 1
$$

Recursive functions need a base case to stop recursion.

Without one, recursion can continue until the shell reaches resource or execution limits.

Bash is not optimized for deep recursion. Iterative solutions are generally more efficient for large inputs.

# 🗁 Recursive Directory Processing

A function can recursively traverse directories.

Example:

```bash
#!/usr/bin/env bash

list_files() {
    local directory="$1"

    while IFS= read -r -d '' file; do
        printf '%s\n' "$file"
    done < <(find "$directory" -type f -print0)
}

list_files "./documents"
```

Although the function is named `list_files`, the traversal is performed by `find`, which handles recursive directory traversal and unusual filenames more reliably than manually recursive shell functions.

# 🗁 Nested Function Calls

A function can call other functions.

Example:

```bash
#!/usr/bin/env bash

show_header() {
    echo "===================="
    echo "SYSTEM INFORMATION"
    echo "===================="
}

show_hostname() {
    echo "Hostname: $(hostname)"
}

show_kernel() {
    echo "Kernel: $(uname -r)"
}

show_system_info() {
    show_header
    show_hostname
    show_kernel
}

show_system_info
```

This approach separates responsibilities into smaller functions.

A larger script can use a main function to coordinate the execution of other functions.

# 🗁 Function Definition Order

Bash normally executes commands sequentially.

A function should be defined before it is called.

Example:

```bash
#!/usr/bin/env bash

first_function() {
    echo "First function."
}

second_function() {
    first_function
    echo "Second function."
}

second_function
```

Output:

```text
First function.
Second function.
```

If a function calls another function, the called function must already be defined when that call is executed.

For larger scripts, define reusable functions near the beginning and invoke the main function at the end.

# 🗁 Function Libraries

A function library is a separate Bash file containing reusable functions.

For example, create a file named `common.sh`.

```bash
#!/usr/bin/env bash

log_info() {
    printf '[INFO] %s\n' "$*"
}

log_error() {
    printf '[ERROR] %s\n' "$*" >&2
}

check_command() {
    command -v "$1" >/dev/null 2>&1
}
```

Create another script named `main.sh`.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

source "./common.sh"

log_info "Application started."

if check_command curl; then
    log_info "curl is installed."
else
    log_error "curl is not installed."
fi
```

The `source` command loads and executes the contents of another file in the current shell.

The `.` command is an equivalent alternative:

```bash
. "./common.sh"
```

Functions defined in the sourced file become available to the calling script.

# 🗁 source vs Executing a Script

There is an important difference between sourcing a file and executing it.

**Sourcing:**

```bash
source "./common.sh"
```

* Executes the file in the current shell.
* Makes its functions available to the current shell.
* Can modify the caller's variables and shell options.
* Does not create a separate process for the sourced file.

**Executing:**

```bash
bash "./common.sh"
```

* Starts a separate Bash process.
* Changes to variables do not affect the parent shell.
* Functions defined in that process are not automatically available to the parent shell.
* The child process has its own execution environment.

Use `source` when you need to load functions or configuration into the current shell.

# 🗁 Preventing Duplicate Library Loading

A library may be sourced multiple times unintentionally.

Use a guard variable to avoid executing its initialization logic repeatedly.

Example:

```bash
#!/usr/bin/env bash

if [[ -n "${COMMON_SH_LOADED:-}" ]]; then
    return 0
fi

COMMON_SH_LOADED=1

log_info() {
    printf '[INFO] %s\n' "$*"
}
```

The `return` statement exits the sourced file without terminating the calling shell.

A unique guard variable should be used for each library.

# 🗁 Exporting Functions

Bash can export functions to child Bash processes using `export -f`.

Example:

```bash
#!/usr/bin/env bash

greet() {
    echo "Hello from exported function."
}

export -f greet

bash -c 'greet'
```

Output:

```text
Hello from exported function.
```

Exported functions are available to child Bash processes that inherit the exported function environment.

Function export is Bash-specific and is not a portable mechanism for sharing functions with arbitrary shell programs.

For reusable application logic, sourcing a function library is often clearer.

# 🗁 Function Tracing and Debugging

Bash provides tracing features that help debug function execution.

Use `set -x` to display commands as they execute.

Example:

```bash
#!/usr/bin/env bash

show_message() {
    echo "Function started."
    echo "Function completed."
}

set -x

show_message

set +x
```

Example tracing output:

```text
+ show_message
+ echo 'Function started.'
Function started.
+ echo 'Function completed.'
Function completed.
+ set +x
```

You can also use the `-x` option when executing a script:

```bash
bash -x script.sh
```

Use `set +x` to disable tracing.

Tracing is useful for troubleshooting, but avoid enabling it around commands that handle passwords, access tokens, or other sensitive values because traced arguments may appear in logs or terminal output.

# 🗁 Function Tracing with DEBUG Trap

The `DEBUG` trap can execute a command before many shell commands.

Example:

```bash
#!/usr/bin/env bash

trap 'printf "[DEBUG] %s\n" "$BASH_COMMAND"' DEBUG

show_message() {
    echo "Hello."
}

show_message
```

This can provide detailed execution information.

The `DEBUG` trap has scope and inheritance behavior that can affect function execution. For ordinary debugging, `set -x` is generally simpler.

# 🗁 Error Handling Inside Functions

Functions should report failures using exit statuses.

Example:

```bash
#!/usr/bin/env bash

create_directory() {
    local directory="$1"

    if [[ -z "$directory" ]]; then
        echo "Directory name is required." >&2
        return 1
    fi

    if ! mkdir -p -- "$directory"; then
        echo "Failed to create directory: $directory" >&2
        return 1
    fi

    echo "Directory created: $directory"
    return 0
}

if create_directory "./data"; then
    echo "Operation successful."
else
    echo "Operation failed."
fi
```

This design allows the calling code to decide how to respond to an error.

# 🗁 Functions with set -e

The `set -e` option can cause a script to exit when certain commands fail, but its behavior depends on the command's execution context.

For example, commands used in `if`, `while`, `until`, and certain compound expressions have different error-handling behavior.

Do not rely on `set -e` as a replacement for explicit error handling.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

create_backup() {
    local source="$1"
    local destination="$2"

    if [[ ! -e "$source" ]]; then
        echo "Source not found: $source" >&2
        return 1
    fi

    if ! mkdir -p -- "$destination"; then
        echo "Unable to create destination." >&2
        return 1
    fi

    if ! cp -a -- "$source" "$destination/"; then
        echo "Backup operation failed." >&2
        return 1
    fi
}

if create_backup "./documents" "./backups"; then
    echo "Backup completed."
else
    echo "Backup failed." >&2
    exit 1
fi
```

Explicit checks make function behavior easier to understand and maintain.

# 🗁 Practical Example: Logging Functions

Logging functions help standardize application messages.

Example:

```bash
#!/usr/bin/env bash

log_info() {
    printf '[INFO] %s\n' "$*"
}

log_warning() {
    printf '[WARNING] %s\n' "$*" >&2
}

log_error() {
    printf '[ERROR] %s\n' "$*" >&2
}

log_info "Application started."
log_warning "Disk usage is high."
log_error "Database connection failed."
```

Output:

```text
[INFO] Application started.
[WARNING] Disk usage is high.
[ERROR] Database connection failed.
```

Sending warnings and errors to standard error helps separate diagnostic messages from normal output.

# 🗁 Practical Example: Validate Linux Commands

A reusable function can check whether required commands are installed.

Example:

```bash
#!/usr/bin/env bash

check_command() {
    local command_name="$1"

    if command -v "$command_name" >/dev/null 2>&1; then
        return 0
    fi

    printf 'Required command not found: %s\n' "$command_name" >&2
    return 1
}

for command_name in curl git tar; do
    if check_command "$command_name"; then
        echo "$command_name is available."
    else
        echo "$command_name is missing."
    fi
done
```

The `command -v` builtin checks whether a command is available in the current shell environment.

# 🗁 Practical Example: Disk Usage Monitoring

This example uses a function to retrieve filesystem usage.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

get_disk_usage() {
    local filesystem="$1"

    df -P "$filesystem" | awk 'NR == 2 {print $5}' | tr -d '%'
}

check_disk_usage() {
    local filesystem="$1"
    local threshold="${2:-80}"
    local usage

    usage=$(get_disk_usage "$filesystem")

    if [[ ! "$usage" =~ ^[0-9]+$ ]]; then
        echo "Unable to determine disk usage." >&2
        return 1
    fi

    if (( usage >= threshold )); then
        echo "WARNING: $filesystem usage is ${usage}%."
    else
        echo "OK: $filesystem usage is ${usage}%."
    fi
}

check_disk_usage "/" 80
```

The script separates data retrieval from threshold checking.

This makes the functions easier to reuse in other monitoring scripts.

# 🗁 Practical Example: Backup Utility

This example combines multiple functions into a simple backup script.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

log_info() {
    printf '[INFO] %s\n' "$*"
}

log_error() {
    printf '[ERROR] %s\n' "$*" >&2
}

validate_source() {
    local source="$1"

    if [[ ! -e "$source" ]]; then
        log_error "Source does not exist: $source"
        return 1
    fi
}

create_backup_directory() {
    local destination="$1"

    if ! mkdir -p -- "$destination"; then
        log_error "Cannot create backup directory."
        return 1
    fi
}

perform_backup() {
    local source="$1"
    local destination="$2"
    local timestamp

    timestamp=$(date '+%Y%m%d_%H%M%S')

    local backup_name
    backup_name="${source##*/}_${timestamp}.tar.gz"

    if tar -czf "$destination/$backup_name" -C "$(dirname -- "$source")" "${source##*/}"; then
        log_info "Backup created: $backup_name"
    else
        log_error "Backup failed."
        return 1
    fi
}

main() {
    local source="${1:-./documents}"
    local destination="${2:-./backups}"

    validate_source "$source"
    create_backup_directory "$destination"
    perform_backup "$source" "$destination"

    log_info "Backup process completed."
}

main "$@"
```

Example execution:

```bash
bash backup.sh ./documents ./backups
```

The script uses separate functions for:

* Logging.
* Source validation.
* Backup directory creation.
* Archive creation.
* Main application execution.

# 🗁 Practical Example: Service Management

Functions can group common systemd operations.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

check_service() {
    local service="$1"

    if systemctl is-active --quiet "$service"; then
        echo "$service is running."
    else
        echo "$service is not running."
        return 1
    fi
}

start_service() {
    local service="$1"

    if systemctl start "$service"; then
        echo "$service started successfully."
    else
        echo "Failed to start $service." >&2
        return 1
    fi
}

stop_service() {
    local service="$1"

    if systemctl stop "$service"; then
        echo "$service stopped successfully."
    else
        echo "Failed to stop $service." >&2
        return 1
    fi
}

check_service ssh
```

Administrative operations may require elevated privileges, depending on system configuration.

# 🗁 Function Execution Flow

The following diagram illustrates how a Bash function is defined, called, executed, and returned.

```mermaid
flowchart TD
    A([Script Starts]) --> B[Define Function]
    B --> C[Execute Main Script]
    C --> D[Call Function]
    D --> E[Receive Arguments]
    E --> F[Execute Function Body]
    F --> G{Operation Successful?}
    G -->|Yes| H[Return Status 0]
    G -->|No| I[Return Non-Zero Status]
    H --> J[Continue Caller]
    I --> J
    J --> K([Script Continues])
```

# 🗁 Common Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Calling an undefined function | Bash cannot find the function | Define it before calling |
| Using parentheses when calling | Incorrect invocation syntax | Call the function by name |
| Forgetting `local` | Variables may unintentionally affect the surrounding shell | Declare function-local variables |
| Using `return` for strings | `return` only sets an exit status | Use standard output |
| Ignoring function arguments | Incorrect or incomplete operations | Validate required parameters |
| Using unquoted `$@` | Arguments may be split or expanded | Use `"$@"` |
| Depending excessively on globals | Creates hidden dependencies | Pass arguments explicitly |
| Ignoring exit statuses | Errors may go unnoticed | Check function results |
| Capturing output without understanding subshells | Variable changes may not persist | Understand command substitution |
| Creating uncontrolled recursion | Can exhaust shell resources | Use a valid base case |
| Sourcing untrusted files | Executes their contents in the current shell | Load only trusted libraries |
| Using overly large functions | Makes debugging and maintenance difficult | Split responsibilities into smaller functions |

# 🗁 Best Practices

1. Use descriptive function names.
2. Keep each function focused on one responsibility.
3. Prefer lowercase names with underscores.
4. Declare temporary variables with `local`.
5. Pass dependencies through arguments when practical.
6. Use `"$@"` to preserve argument boundaries.
7. Validate required arguments before executing operations.
8. Use exit statuses to communicate success and failure.
9. Send diagnostic messages to standard error.
10. Use standard output for values intended to be captured.
11. Avoid unnecessary global variables.
12. Define reusable functions before invoking them.
13. Separate reusable functions into library files when appropriate.
14. Use explicit error handling instead of relying exclusively on `set -e`.
15. Avoid deeply recursive functions for large workloads.
16. Document function parameters and expected return statuses.
17. Avoid function names that conflict with shell built-ins.
18. Keep sourced libraries free from unexpected application side effects.

# 🗁 Summary

Bash functions provide a way to organize scripts into reusable blocks of commands.

Important concepts include:

* Function declaration and invocation.
* Positional parameters and argument handling.
* Local and global variables.
* Dynamic variable scoping.
* Capturing function output.
* Returning exit statuses.
* Default and required arguments.
* Recursive and nested function calls.
* Function libraries and sourcing.
* Exporting functions.
* Debugging and error handling.

Functions improve code reuse, readability, and maintainability. Combining them with variables, conditionals, loops, and error handling makes it possible to build structured and reliable Bash automation scripts.
