# Bash Snippets

Bash (Bourne Again Shell) is a command-line interpreter and scripting language commonly used on Linux and Unix-like operating systems.

This section provides reusable Bash commands and scripts for everyday shell operations, automation, file management, text processing, process control, networking, and system administration.

The examples are designed as practical references that can be adapted for interactive terminal use, shell scripts, and automated workflows.

# 🗁 Objectives

This collection aims to help you:

* Write reusable Bash commands and scripts.
* Automate repetitive Linux administration tasks.
* Manage variables, conditions, loops, and functions.
* Work with files, directories, and text streams.
* Inspect and manage running processes.
* Perform common networking operations.
* Build reliable command-line automation.
* Apply safe scripting practices.

# 🗁 Folder Structure

The Bash snippets are organized into the following documents:

| File | Description |
|---|---|
| `01-variables.md` | Variable declaration, assignment, expansion, environment variables, and parameter handling |
| `02-conditions.md` | Conditional expressions, test operators, and decision-making |
| `03-loops.md` | `for`, `while`, and `until` loops, iteration, and loop control |
| `04-functions.md` | Function declaration, arguments, return statuses, and reusable logic |
| `05-arrays.md` | Indexed arrays, associative arrays, iteration, and array operations |
| `06-files-and-directories.md` | File and directory creation, inspection, copying, moving, permissions, and cleanup |
| `07-text-processing.md` | Text manipulation using `grep`, `sed`, `awk`, `cut`, `sort`, and related utilities |
| `08-processes.md` | Process inspection, signals, background jobs, and process management |
| `09-networking.md` | Network inspection, connectivity testing, DNS lookup, and common network operations |
| `10-system-administration.md` | System information, storage, users, services, logs, and administrative automation |

# 🗁 Learning Path

The documents follow a progression from basic scripting concepts to practical system administration.

```mermaid
flowchart TD
    A["Bash Snippets"] --> B["Variables"]
    B --> C["Conditions"]
    C --> D["Loops"]
    D --> E["Functions"]
    E --> F["Arrays"]
    F --> G["Files and Directories"]
    G --> H["Text Processing"]
    H --> I["Processes"]
    I --> J["Networking"]
    J --> K["System Administration"]
```

This is a recommended learning sequence, not a restriction. Individual documents can also be used independently as quick references.

# 🗁 Bash Environment

Most examples target Bash on Linux.

Check the installed Bash version:

```bash
bash --version
```

Find the Bash executable:

```bash
command -v bash
```

Display the current shell:

```bash
echo "$SHELL"
```

Check which shell is interpreting the current command:

```bash
ps -p "$$" -o comm=
```

The `SHELL` environment variable normally identifies the user's configured login shell. It does not necessarily identify the shell currently executing a script.

# 🗁 Running Bash Scripts

Create a script:

```bash
nano hello.sh
```

Example:

```bash
#!/usr/bin/env bash

echo "Hello, Bash!"
```

Make it executable:

```bash
chmod +x hello.sh
```

Execute it:

```bash
./hello.sh
```

Alternatively, run it explicitly through Bash:

```bash
bash hello.sh
```

The shebang line identifies the interpreter used when the executable script is launched directly.

# 🗁 Recommended Script Structure

A consistent script structure improves readability and maintainability.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

# Script description:
# Demonstrates a basic Bash script structure.

main() {
    printf '%s\n' "Script started."

    # Main operations go here.

    printf '%s\n' "Script completed."
}

main "$@"
```

Important options:

| Option | Purpose |
|---|---|
| `-e` | Exit when an unhandled command fails, subject to Bash's documented exceptions |
| `-E` | Inherit the `ERR` trap in functions, command substitutions, and subshell environments |
| `-u` | Treat unset variables and parameters as errors |
| `-o pipefail` | Return a failing status when a command in a pipeline fails |

These options improve error detection but do not replace explicit error handling. Their behavior depends on execution context, so test scripts carefully.

# 🗁 Common Bash Utilities

The following utilities appear frequently throughout the collection.

| Command | Purpose |
|---|---|
| `echo` | Display text |
| `printf` | Format and display output |
| `read` | Read user input |
| `test` | Evaluate conditional expressions |
| `grep` | Search text using patterns |
| `sed` | Transform text streams |
| `awk` | Process structured text |
| `find` | Locate files and directories |
| `xargs` | Build command arguments from input |
| `cut` | Extract fields or character ranges |
| `sort` | Sort text |
| `uniq` | Identify or remove adjacent duplicate lines |
| `tr` | Translate or delete characters |
| `wc` | Count lines, words, and bytes |
| `tee` | Write output to a file and standard output |
| `date` | Display or format date and time |
| `id` | Display user and group identity information |
| `ps` | Display process information |
| `kill` | Send signals to processes |
| `curl` | Transfer data using URLs |
| `ip` | Inspect and configure network interfaces and routes |

# 🗁 Shell Quoting and Expansion

Bash interprets special characters and performs several types of expansion.

Understanding quoting is essential for writing reliable scripts.

| Syntax | Behavior |
|---|---|
| `'text'` | Preserves literal characters inside single quotes |
| `"text"` | Allows variable expansion and command substitution |
| `$(command)` | Executes a command and substitutes its output |
| `${variable}` | Expands a variable |
| `\$` | Escapes a dollar sign |
| `\` | Escapes the following character outside single quotes |

Example:

```bash
name="Developer"

printf '%s\n' 'Hello $name'
printf '%s\n' "Hello $name"
```

Output:

```text
Hello $name
Hello Developer
```

Use quotes around variable expansions when passing values as individual command arguments:

```bash
file="project notes.txt"

cat "$file"
```

Without quotes, spaces and wildcard characters may cause unintended word splitting or pathname expansion.

# 🗁 Exit Status and Error Handling

Bash commands return an exit status.

* `0` generally indicates success.
* A nonzero status indicates failure or another condition defined by the command.

Inspect the previous command's exit status:

```bash
command_that_might_fail

status=$?

printf 'Exit status: %s\n' "$status"
```

Use conditional execution:

```bash
mkdir -p backups && echo "Directory ready"
```

```bash
if cp source.txt destination.txt; then
    echo "Copy successful"
else
    echo "Copy failed"
fi
```

Avoid relying exclusively on `$?` when a direct conditional is clearer.

# 🗁 Script Portability and Compatibility

Bash scripts are not automatically compatible with every shell.

For example:

* Bash supports indexed and associative arrays.
* Bash supports `[[ ... ]]` conditional expressions.
* POSIX `sh` does not support all Bash-specific features.
* Shell behavior can differ between operating systems and Bash versions.

Use an appropriate shebang:

```bash
#!/usr/bin/env bash
```

For scripts intended to run under POSIX-compatible shells, use:

```sh
#!/bin/sh
```

Do not assume that a script written for Bash can be executed unchanged by `sh`.

# 🗁 Security and Best Practices

Follow these practices when writing Bash scripts:

* Quote variable expansions where appropriate.
* Validate user input before using it.
* Avoid evaluating untrusted input with `eval`.
* Use arrays when constructing commands with multiple arguments.
* Avoid storing passwords or API keys directly in scripts.
* Check command results when failures matter.
* Use absolute paths when execution context may vary.
* Prefer `mktemp` for creating temporary files safely.
* Use appropriate file permissions.
* Avoid unnecessary execution with root privileges.
* Test destructive operations before running them against important data.
* Use ShellCheck to identify common scripting problems.

Example of safe argument handling:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

files=(
    "report one.txt"
    "report two.txt"
)

for file in "${files[@]}"; do
    printf 'Processing: %s\n' "$file"
done
```

The `"${files[@]}"` expansion preserves each array element as a separate argument.

# 🗁 ShellCheck and Script Validation

ShellCheck is a static analysis tool that identifies common mistakes and portability issues in shell scripts.

Install it on Debian or Ubuntu:

```bash
sudo apt update
sudo apt install shellcheck
```

Analyze a script:

```bash
shellcheck script.sh
```

Run a Bash syntax check:

```bash
bash -n script.sh
```

ShellCheck helps identify potential problems, while `bash -n` checks syntax without executing the script. Neither replaces functional testing.

# 🗁 Practical Applications

Bash is particularly useful for:

* Automating file backups.
* Managing application logs.
* Monitoring system resources.
* Managing users and permissions.
* Running scheduled maintenance tasks.
* Checking network connectivity.
* Deploying applications.
* Automating software installation.
* Processing command output.
* Managing Linux services.

# 🗁 Summary

This Bash collection provides practical references for shell scripting, automation, file operations, text processing, process management, networking, and Linux administration.

Start with variables and conditions, then progress through loops, functions, arrays, and system operations.

Use the examples as building blocks for maintainable scripts and reliable command-line workflows.
