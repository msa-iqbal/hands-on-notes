# Grep Practical Examples

`grep` is a powerful command-line utility for searching text using literal strings, regular expressions, and advanced matching options.

It is commonly used by developers, system administrators, DevOps engineers, and security professionals to inspect logs, search source code, analyze configuration files, and troubleshoot Linux systems.

This document provides practical `grep` examples for everyday development and system administration tasks.

# 🗁 Basic Text Searching

**Search for a word in a file:**

```bash
grep "error" application.log
```

**Search without case sensitivity:**

```bash
grep -i "error" application.log
```

**Search for multiple words:**

```bash
grep -E "error|warning|critical" application.log
```

**Search for a complete word:**

```bash
grep -w "failed" application.log
```

**Search for a string at the beginning of a line:**

```bash
grep "^ERROR" application.log
```

**Search for a string at the end of a line:**

```bash
grep "failed$" application.log
```

# 🗁 Searching Multiple Files

Search several files simultaneously:

```bash
grep "database" app.log database.log server.log
```

Search all text files in the current directory:

```bash
grep "database" *.txt
```

Search all files with a specific extension:

```bash
grep "TODO" *.js
```

Display filenames and matching line numbers:

```bash
grep -Hn "TODO" *.js
```

Search multiple files while ignoring case:

```bash
grep -Hin "connection failed" *.log
```

# 🗁 Recursive Directory Searching

Search for a pattern throughout a directory:

```bash
grep -r "TODO" ./src/
```

Display filenames and line numbers:

```bash
grep -rn "TODO" ./src/
```

Search recursively without case sensitivity:

```bash
grep -rin "password" ./config/
```

Search only JavaScript files:

```bash
grep -rn \
  --include="*.js" \
  "console.log" ./src/
```

Search JavaScript and TypeScript files:

```bash
grep -rn \
  --include="*.js" \
  --include="*.ts" \
  "TODO" ./src/
```

Exclude dependency directories:

```bash
grep -rn \
  --exclude-dir="node_modules" \
  --exclude-dir=".git" \
  "TODO" .
```

Exclude generated files:

```bash
grep -rn \
  --exclude="*.min.js" \
  --exclude="*.map" \
  "function" ./src/
```

# 🗁 Searching Source Code

**Find function declarations in JavaScript:**

```bash
grep -rnE \
  "function[[:space:]]+[[:alnum:]_]+" \
  ./src/
```

**Find arrow functions:**

```bash
grep -rnE \
  "=[[:space:]]*\([^)]*\)[[:space:]]*=>" \
  ./src/
```

This is a simple pattern for locating common parenthesized arrow-function assignments. It does not identify every possible JavaScript arrow function.

**Find class declarations:**

```bash
grep -rnE \
  "class[[:space:]]+[[:alnum:]_]+" \
  ./src/
```

**Find import statements:**

```bash
grep -rnE \
  "^[[:space:]]*import[[:space:]]" \
  ./src/
```

**Find exported declarations:**

```bash
grep -rnE \
  "^[[:space:]]*export[[:space:]]" \
  ./src/
```

**Find debugging statements:**

```bash
grep -rn "console.log" ./src/
```

**Find TODO and FIXME comments:**

```bash
grep -rnE "TODO|FIXME" ./src/
```

# 🗁 Searching Configuration Files

**Find database host settings:**

```bash
grep -rnE \
  "DB_HOST|DATABASE_HOST" \
  ./config/
```

**Find port configuration:**

```bash
grep -rnE \
  "PORT[[:space:]]*=" \
  .env* ./config/
```

**Find enabled settings:**

```bash
grep -rinE \
  "enabled[[:space:]]*=[[:space:]]*true" \
  ./config/
```

**Find commented configuration lines:**

```bash
grep -rnE \
  "^[[:space:]]*#" \
  ./config/
```

**Find configuration lines that are not comments or empty:**

```bash
grep -rnE \
  "^[[:space:]]*[^#[:space:]]" \
  ./config/
```

Be careful when searching `.env` files because their output may contain credentials or other sensitive configuration values.

# 🗁 Log File Analysis

**Find error messages:**

```bash
grep -i "error" application.log
```

**Find warnings and errors:**

```bash
grep -iE "warning|error" application.log
```

**Display matching line numbers:**

```bash
grep -in "error" application.log
```

**Show three lines around each error:**

```bash
grep -in -C 3 "error" application.log
```

**Show lines after a failure:**

```bash
grep -A 5 "failed" application.log
```

**Show lines before a failure:**

```bash
grep -B 5 "failed" application.log
```

**Count matching error lines:**

```bash
grep -ic "error" application.log
```

**Find logs from a specific date:**

```bash
grep "^2026-12-04" application.log
```

**Find HTTP server errors:**

```bash
grep -E '" 5[0-9]{2} ' access.log
```

This example assumes the access log uses a common format where the HTTP status code appears inside quotation marks followed by a space.

**Find HTTP client errors:**

```bash
grep -E '" 4[0-9]{2} ' access.log
```

# 🗁 Searching Linux System Logs

**Find authentication failures:**

```bash
sudo grep -i "failed" /var/log/auth.log
```

**Find SSH authentication failures:**

```bash
sudo grep -i "failed password" /var/log/auth.log
```

**Find successful SSH authentication messages:**

```bash
sudo grep -i "accepted" /var/log/auth.log
```

**Find kernel errors:**

```bash
sudo grep -iE "error|fail|critical" /var/log/kern.log
```

**Find service-related messages:**

```bash
sudo grep -i "nginx" /var/log/syslog
```

Log filenames and availability vary across Linux distributions. Some systems use `journald` instead of traditional log files.

For systemd-based systems, `journalctl` is often more appropriate:

```bash
sudo journalctl -u nginx.service
```

Search the service journal for errors:

```bash
sudo journalctl -u nginx.service | grep -i "error"
```

# 🗁 Searching Process Information

Search running processes:

```bash
ps aux | grep "nginx"
```

Avoid matching the `grep` command itself by using:

```bash
ps aux | grep "[n]ginx"
```

Alternatively, use `pgrep`:

```bash
pgrep -af nginx
```

Find processes belonging to a specific user:

```bash
ps aux | grep "username"
```

For exact process-user filtering, use:

```bash
ps -u username
```

# 🗁 Searching Command Output

`grep` can process output from other commands through a pipe.

**Find a specific package:**

```bash
dpkg -l | grep "nginx"
```

**Find a running service:**

```bash
systemctl list-units --type=service | grep "nginx"
```

**Find mounted filesystems:**

```bash
mount | grep "/dev/"
```

**Find a specific network interface:**

```bash
ip address | grep "inet "
```

**Find listening TCP ports:**

```bash
ss -lntp | grep "LISTEN"
```

**Find a specific IP address:**

```bash
ip address | grep "192.168.1"
```

For structured IP and network analysis, dedicated networking tools are generally more reliable than text matching.

# 🗁 Searching Git Repositories

Search source files while excluding Git metadata:

```bash
grep -rn \
  --exclude-dir=".git" \
  "TODO" .
```

Find references to a function:

```bash
grep -rn "getUserById" ./src/
```

Find deprecated API references:

```bash
grep -rin "deprecatedFunction" ./src/
```

Find hardcoded HTTP URLs:

```bash
grep -rnE "http://" ./src/
```

Find potential debugging statements:

```bash
grep -rnE "console\.(log|debug|warn)" ./src/
```

For repository-wide source searching, Git also provides:

```bash
git grep "TODO"
```

`git grep` searches tracked files by default and integrates directly with Git repository state.

# 🗁 Searching JSON Files

Search for a property name:

```bash
grep -rn '"username"' ./data/
```

Find JSON lines containing a particular status:

```bash
grep -rn '"status"[[:space:]]*:[[:space:]]*"active"' ./data/
```

Find lines containing a boolean property:

```bash
grep -rn '"enabled"[[:space:]]*:[[:space:]]*true' ./data/
```

`grep` searches JSON as plain text. It does not understand JSON structure, nesting, or data types. Use `jq` when accurate structural JSON filtering is required.

# 🗁 Searching YAML Files

Find a service declaration:

```bash
grep -rnE \
  "^[[:space:]]*-[[:space:]]*name:" \
  ./kubernetes/
```

Find image declarations:

```bash
grep -rnE \
  "^[[:space:]]*image:" \
  ./kubernetes/
```

Find replica settings:

```bash
grep -rnE \
  "^[[:space:]]*replicas:" \
  ./kubernetes/
```

Find YAML files containing a specific value:

```bash
grep -rn "ClusterIP" ./kubernetes/
```

As with JSON, `grep` does not parse YAML structure. Use a YAML-aware tool when indentation, nesting, or data types matter.

# 🗁 Searching HTML and CSS

**Find HTML elements:**

```bash
grep -rinE "<(div|section|article)" ./public/
```

**Find CSS class selectors:**

```bash
grep -rnE "\.[[:alnum:]_-]+" ./styles/
```

**Find CSS ID selectors:**

```bash
grep -rnE "#[[:alnum:]_-]+" ./styles/
```

**Find media queries:**

```bash
grep -rn "@media" ./styles/
```

**Find CSS variables:**

```bash
grep -rnE -- "--[[:alnum:]_-]+[[:space:]]*:" ./styles/
```

These patterns are useful for quick searches, but they do not fully parse HTML or CSS syntax.

# 🗁 Searching for Files Containing a Pattern

List only filenames containing a match:

```bash
grep -rl "TODO" ./src/
```

List files without a match:

```bash
grep -rL "TODO" ./src/
```

Search recursively and display only filenames:

```bash
grep -rl \
  --include="*.js" \
  "console.log" ./src/
```

Find files containing a particular environment variable:

```bash
grep -rl "DATABASE_URL" ./config/
```

# 🗁 Counting Matches

**Count matching lines in a file:**

```bash
grep -c "ERROR" application.log
```

**Count matching lines across files:**

```bash
grep -c "ERROR" *.log
```

Each file gets its own count.

**Count total matching lines across multiple files:**

```bash
grep -h "ERROR" *.log | wc -l
```

**Count matching occurrences rather than matching lines:**

```bash
grep -o "ERROR" application.log | wc -l
```

The distinction matters:

* `grep -c` counts lines containing a match.
* `grep -o ... | wc -l` counts non-overlapping matched occurrences.

# 🗁 Searching with Word Boundaries

Find complete words rather than matching substrings:

```bash
grep -w "cat" animals.txt
```

This can match `cat` but not `catalog`.

Use a regular-expression word boundary when needed:

```bash
grep -E '\bcat\b' animals.txt
```

GNU `grep` also supports `-w` for matching complete words.

# 🗁 Searching Empty and Non-Empty Lines

Find empty lines:

```bash
grep -n '^$' file.txt
```

Find lines containing only whitespace:

```bash
grep -nE '^[[:space:]]*$' file.txt
```

Find non-empty lines:

```bash
grep -n '.' file.txt
```

Find lines that contain at least one non-whitespace character:

```bash
grep -n '[^[:space:]]' file.txt
```

# 🗁 Searching Compressed Log Files

GNU `grep` does not automatically decompress `.gz` files.

Use `zgrep` to search gzip-compressed logs:

```bash
zgrep "ERROR" application.log.gz
```

Search without case sensitivity:

```bash
zgrep -i "error" application.log.gz
```

Search several compressed files:

```bash
zgrep -i "failed" *.gz
```

Search with line numbers:

```bash
zgrep -n "ERROR" application.log.gz
```

# 🗁 Searching Files with Null-Safe Filenames

When filenames contain spaces or unusual characters, combine `find`, `-print0`, and `xargs -0`.

**Example:**

```bash
find ./src -type f -print0 |
  xargs -0 grep -n "TODO"
```

This safely passes filenames containing spaces, tabs, or newline characters to `grep`.

To limit the search to JavaScript files:

```bash
find ./src -type f -name "*.js" -print0 |
  xargs -0 grep -n "TODO"
```

# 🗁 Using Grep in Shell Scripts

`grep` returns an exit status that can be used in conditional statements.

Exit statuses:

| Exit status | Meaning |
|---|---|
| `0` | At least one match was found |
| `1` | No match was found |
| `2` | An error occurred |

**Example:**

```bash
#!/usr/bin/env bash

if grep -q "ERROR" application.log; then
    echo "Errors detected"
else
    echo "No errors found"
fi
```

The `-q` option suppresses normal output and returns the search status.

For scripts that need to distinguish no matches from actual errors, handle exit statuses explicitly:

```bash
#!/usr/bin/env bash

if grep -q "ERROR" application.log; then
    echo "Errors detected"
else
    status=$?

    if [ "$status" -eq 1 ]; then
        echo "No errors found"
    else
        echo "Unable to search the log file"
        exit "$status"
    fi
fi
```

# 🗁 Practical Log Monitoring Script

The following script searches a log file for errors and warnings.

```bash
#!/usr/bin/env bash

LOG_FILE="./application.log"

if [ ! -f "$LOG_FILE" ]; then
    echo "Log file not found: $LOG_FILE"
    exit 1
fi

echo "Searching application logs..."

grep -inE "ERROR|WARNING|CRITICAL" "$LOG_FILE"

status=$?

if [ "$status" -eq 0 ]; then
    echo "Matching log entries found."
elif [ "$status" -eq 1 ]; then
    echo "No matching log entries found."
else
    echo "An error occurred while searching."
    exit "$status"
fi
```

Save the script:

```bash
nano monitor-logs.sh
```

Make it executable:

```bash
chmod +x monitor-logs.sh
```

Run it:

```bash
./monitor-logs.sh
```

# 🗁 Common Grep Command Combinations

| Command | Purpose |
|---|---|
| `grep -in "error" file.log` | Case-insensitive search with line numbers |
| `grep -rn "TODO" ./src/` | Recursive search with line numbers |
| `grep -rli "password" ./config/` | List matching filenames, ignoring case |
| `grep -v "^#" config.conf` | Exclude comment lines |
| `grep -E "error|warning" file.log` | Search multiple patterns |
| `grep -n -C 3 "ERROR" file.log` | Display matching lines and surrounding context |
| `grep -oE "[0-9]+" file.txt` | Extract numeric sequences |
| `grep -c "success" file.log` | Count matching lines |
| `grep -L "TODO" *.js` | List files without matches |
| `grep -q "active" config.txt` | Test for a match without displaying output |

# 🗁 Common Mistakes and Troubleshooting

**Searching the wrong directory**

Check the current directory:

```bash
pwd
```

List available files:

```bash
ls -la
```

Use an explicit path when possible.

**Patterns containing special characters**

Regular-expression characters have special meanings. Use fixed-string searching with `-F` when you want literal text:

```bash
grep -F "user.name = admin" config.txt
```

**Unexpected matches**

Use `-w` for complete-word matching or `-x` for matching an entire line:

```bash
grep -w "admin" users.txt
grep -x "admin" users.txt
```

**Files containing binary data**

Ignore binary files:

```bash
grep -I "pattern" *
```

Treat binary files as text when appropriate:

```bash
grep -a "pattern" binary-file
```

**Permission denied errors**

Use appropriate permissions or run the search with `sudo` when authorized:

```bash
sudo grep -rn "ERROR" /var/log/
```

**Too much output**

Limit the number of matching lines:

```bash
grep -m 10 "ERROR" application.log
```

With multiple input files, `-m 10` limits matching lines per input file.

**A pipeline hides the original command's exit status**

In Bash, use `pipefail` when the success of every command in a pipeline matters:

```bash
set -o pipefail

grep "ERROR" application.log | wc -l
```

Without `pipefail`, the pipeline normally returns the exit status of its final command.

# 🗁 Grep Search Workflow

```mermaid
flowchart TD
    A["Identify the file or directory"] --> B["Choose the search pattern"]
    B --> C{"Literal text or regex?"}
    C -->|Literal| D["Use grep -F"]
    C -->|Regex| E["Use grep -E or grep"]
    D --> F["Choose search options"]
    E --> F
    F --> G{"Search scope"}
    G -->|Single file| H["Search file"]
    G -->|Multiple files| I["Search file list"]
    G -->|Directory tree| J["Use recursive search"]
    H --> K["Inspect matching output"]
    I --> K
    J --> K
    K --> L{"Need more information?"}
    L -->|Yes| M["Add context, line numbers, or filters"]
    M --> K
    L -->|No| N["Use or process the results"]
```

# 🗁 Best Practices

* Quote search patterns to prevent unintended shell expansion.
* Use `-F` for literal strings and `-E` for extended regular expressions.
* Combine `-r`, `-n`, and `-i` when investigating large source trees.
* Exclude generated directories such as `node_modules`, `.git`, and build outputs.
* Use `-q` for conditional checks in scripts.
* Use `-l` when only matching filenames are needed.
* Use `-o` when extracting matched text.
* Use `-C` when investigating events around log entries.
* Prefer `git grep` for tracked source code in Git repositories.
* Prefer `jq` and YAML-aware tools when searching structured data.
* Avoid printing secrets from environment files and sensitive configuration.
* Use `find -print0` with `xargs -0` for filenames that may contain unusual characters.

# 🗁 Practical Exercises

**Exercise 1: Basic search**

Search `application.log` for the word `ERROR`, ignoring letter case.

**Exercise 2: Multiple patterns**

Search for `ERROR`, `WARNING`, and `CRITICAL` in a log file.

**Exercise 3: Recursive source search**

Find all `TODO` comments inside JavaScript and TypeScript files under `./src/`.

**Exercise 4: Exclude directories**

Search the current project for `console.log` while excluding `node_modules` and `.git`.

**Exercise 5: Context search**

Find database errors and display three lines before and after each match.

**Exercise 6: Count occurrences**

Count the number of `ERROR` occurrences in `application.log`, not merely the number of matching lines.

**Exercise 7: Find configuration settings**

Search configuration files for `DATABASE_HOST`.

**Exercise 8: Find empty lines**

Display all empty lines in `notes.txt` with line numbers.

**Exercise 9: List matching files**

List all `.js` files under `./src/` containing `deprecatedFunction`.

**Exercise 10: Write a shell condition**

Write a Bash condition that prints `Configuration found` if `DATABASE_URL` exists in `.env`.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
grep -i "ERROR" application.log
```

**Solution 2:**

```bash
grep -iE "ERROR|WARNING|CRITICAL" application.log
```

**Solution 3:**

```bash
grep -rnE \
  --include="*.js" \
  --include="*.ts" \
  "TODO" ./src/
```

**Solution 4:**

```bash
grep -rn \
  --exclude-dir="node_modules" \
  --exclude-dir=".git" \
  "console.log" .
```

**Solution 5:**

```bash
grep -in -C 3 "database.*error\|error.*database" application.log
```

**Solution 6:**

```bash
grep -o "ERROR" application.log | wc -l
```

**Solution 7:**

```bash
grep -rn "DATABASE_HOST" ./config/
```

**Solution 8:**

```bash
grep -n '^$' notes.txt
```

**Solution 9:**

```bash
grep -rl \
  --include="*.js" \
  "deprecatedFunction" ./src/
```

**Solution 10:**

```bash
if grep -q "DATABASE_URL" .env; then
    echo "Configuration found"
else
    echo "Configuration not found"
fi
```

# 🗁 Summary

`grep` is an essential Linux command-line tool for searching and analyzing text.

Its practical applications include:

* Searching application logs and system logs.
* Finding code references and debugging statements.
* Inspecting configuration files.
* Searching directories recursively.
* Filtering command output.
* Extracting matching text and counting results.
* Automating checks in shell scripts.

Mastering `grep` makes command-line troubleshooting, source-code investigation, and system administration significantly more efficient.
