# Grep Context Lines

`grep` can display lines surrounding a match, not just the matching line itself. This is useful when searching logs, configuration files, source code, and error reports where the surrounding content provides important context.

GNU `grep` provides three primary options for displaying context:

* `-A NUM`: Display lines **after** each match.
* `-B NUM`: Display lines **before** each match.
* `-C NUM`: Display lines both **before and after** each match.

These options help you understand where a match occurs and what is happening around it.

# 🗁 Sample File

Create a sample application log:

```bash
cat > application.log <<'EOF'
2026-12-01 09:00:00 INFO Application started
2026-12-01 09:01:00 INFO Database connection established
2026-12-01 09:02:00 INFO User authentication successful
2026-12-01 09:03:00 WARNING High memory usage detected
2026-12-01 09:04:00 INFO Memory monitoring started
2026-12-01 09:05:00 ERROR Database connection failed
2026-12-01 09:06:00 INFO Retrying database connection
2026-12-01 09:07:00 ERROR Database retry failed
2026-12-01 09:08:00 INFO Application shutting down
2026-12-01 09:09:00 INFO Application stopped
EOF
```

The file contains informational messages, warnings, and errors.

# 🗁 Display Lines After a Match

Use `-A` to display a specified number of lines after each matching line.

**Syntax:**

```bash
grep -A NUM "PATTERN" FILE
```

**Example:**

```bash
grep -A 2 "ERROR" application.log
```

This displays each matching error line and the next two lines.

**Use cases:**

* Inspecting events immediately after an error.
* Finding subsequent application actions.
* Investigating failed operations.

# 🗁 Display Lines Before a Match

Use `-B` to display a specified number of lines before each matching line.

**Syntax:**

```bash
grep -B NUM "PATTERN" FILE
```

**Example:**

```bash
grep -B 2 "ERROR" application.log
```

This displays the two preceding lines and each matching error line.

**Use cases:**

* Identifying events leading to a failure.
* Finding preceding configuration or initialization messages.
* Investigating application behavior before an exception.

# 🗁 Display Lines Before and After a Match

Use `-C` to display context on both sides of a matching line.

**Syntax:**

```bash
grep -C NUM "PATTERN" FILE
```

**Example:**

```bash
grep -C 2 "ERROR" application.log
```

This displays up to two lines before and two lines after each matching error.

`-C` is equivalent to combining `-A` and `-B` with the same number:

```bash
grep -A 2 -B 2 "ERROR" application.log
```

# 🗁 Use Different Before and After Context Sizes

You can combine `-A` and `-B` to control the number of surrounding lines independently.

**Example:**

```bash
grep -B 3 -A 1 "ERROR" application.log
```

This displays:

* Three lines before each matching line.
* The matching line.
* One line after each matching line.

This is useful when the preceding events are more important than subsequent events.

# 🗁 Combine Context Options with Line Numbers

Use `-n` to display line numbers alongside context output.

**Example:**

```bash
grep -n -C 2 "ERROR" application.log
```

Sample output:

```text
3-2026-12-01 09:02:00 INFO User authentication successful
4-2026-12-01 09:03:00 WARNING High memory usage detected
5-2026-12-01 09:04:00 INFO Memory monitoring started
6:2026-12-01 09:05:00 ERROR Database connection failed
7-2026-12-01 09:06:00 INFO Retrying database connection
8-2026-12-01 09:07:00 ERROR Database retry failed
9-2026-12-01 09:08:00 INFO Application shutting down
```

The exact context shown depends on the matching lines and the selected context size.

GNU `grep` uses different separators to distinguish matching lines from surrounding context:

* `:` separates a line number from a matching line.
* `-` separates a line number from a context line.

# 🗁 Customize Context Separators

By default, GNU `grep` uses `--` to separate groups of context lines when multiple matches have non-overlapping context regions.

Use `--group-separator` to customize this separator.

**Example:**

```bash
grep -C 1 --group-separator="========" "ERROR" application.log
```

To remove group separators:

```bash
grep -C 1 --no-group-separator "ERROR" application.log
```

This is useful when preparing output for scripts or reports.

# 🗁 Context with Multiple Search Patterns

You can display surrounding lines for multiple patterns using `-e`.

**Example:**

```bash
grep -C 2 -e "ERROR" -e "WARNING" application.log
```

This searches for both `ERROR` and `WARNING`, displaying two lines of context around each match.

You can also use an extended regular expression:

```bash
grep -E -C 2 "ERROR|WARNING" application.log
```

Both approaches identify either error or warning messages.

# 🗁 Context with Recursive Searching

Context options also work when searching multiple files recursively.

**Example:**

```bash
grep -rn -C 2 "ERROR" ./logs/
```

Explanation:

* `-r`: Search recursively.
* `-n`: Display line numbers.
* `-C 2`: Display two surrounding lines.
* `ERROR`: Search pattern.
* `./logs/`: Directory to search.

Include filenames in the output:

```bash
grep -rHn -C 2 "ERROR" ./logs/
```

Exclude archived logs:

```bash
grep -rn -C 2 \
  --exclude="*.gz" \
  "ERROR" ./logs/
```

# 🗁 Context with Case-Insensitive Searching

Use `-i` when the target pattern may appear in different letter cases.

**Example:**

```bash
grep -i -C 2 "error" application.log
```

This matches variations such as:

```text
ERROR
Error
error
```

Combine case-insensitive matching with recursive searching:

```bash
grep -rin -C 2 "database" ./logs/
```

# 🗁 Context with Inverted Matching

The `-v` option displays lines that do not match a pattern. It can also be combined with context options.

**Example:**

```bash
grep -v -C 1 "INFO" application.log
```

This selects lines that do not contain `INFO` and displays their surrounding context.

The context lines themselves may contain `INFO`, because they are included to provide surrounding information.

# 🗁 Understanding Overlapping Context Groups

When multiple matching lines are close together, their context ranges can overlap.

GNU `grep` merges overlapping or adjacent context groups instead of printing the same context lines repeatedly.

Consider:

```text
Line 1: Application started
Line 2: Database connected
Line 3: ERROR: Query failed
Line 4: Retrying query
Line 5: ERROR: Retry failed
Line 6: Application stopped
```

Command:

```bash
grep -C 1 "ERROR" sample.log
```

The two matches have overlapping context ranges. GNU `grep` displays the combined region rather than duplicating the shared lines.

When separate groups remain, GNU `grep` inserts a `--` separator by default.

# 🗁 Context in Real-World Log Analysis

**Find errors with surrounding events:**

```bash
grep -n -C 3 "ERROR" /var/log/syslog
```

**Find failed SSH authentication attempts:**

```bash
grep -i -B 2 -A 2 "failed password" /var/log/auth.log
```

**Inspect database connection failures:**

```bash
grep -i -C 4 "connection refused" application.log
```

**Find warnings and errors together:**

```bash
grep -Ein -C 2 "warning|error|critical" application.log
```

**Search application logs recursively:**

```bash
grep -rni -C 3 \
  --include="*.log" \
  "exception" ./application/
```

**Inspect context around a specific HTTP status code:**

```bash
grep -n -C 2 "500 Internal Server Error" access.log
```

# 🗁 Context Options Reference

| Option | Description |
|---|---|
| `-A NUM` | Display NUM lines after a match |
| `-B NUM` | Display NUM lines before a match |
| `-C NUM` | Display NUM lines before and after a match |
| `-n` | Display line numbers |
| `-i` | Ignore letter case |
| `-r` | Search directories recursively |
| `-H` | Always display filenames |
| `-E` | Interpret patterns as extended regular expressions |
| `-v` | Select non-matching lines |
| `--group-separator=STR` | Customize context group separator |
| `--no-group-separator` | Disable context group separators |

# 🗁 Troubleshooting

**No surrounding lines appear**

Check whether the requested number of lines actually exists before or after the matching line. Context is limited by the beginning and end of the file.

**Too much output is displayed**

Reduce the context size:

```bash
grep -C 1 "ERROR" application.log
```

**Context groups contain unexpected lines**

Check whether multiple matches are close together. GNU `grep` merges overlapping or adjacent context groups.

**Line numbers are missing**

Add `-n`:

```bash
grep -n -C 2 "ERROR" application.log
```

**Multiple files are searched but filenames are missing**

Use `-H`:

```bash
grep -rHn -C 2 "ERROR" ./logs/
```

**Context separators are confusing**

Disable them:

```bash
grep -C 2 --no-group-separator "ERROR" application.log
```

# 🗁 Best Practices

* Use `-C` when you need a balanced view of events around a match.
* Use `-B` when investigating what happened before a failure.
* Use `-A` when investigating what happened after an event.
* Combine context options with `-n` for easier navigation.
* Use `-i` when log message capitalization is inconsistent.
* Start with a small context size and increase it when necessary.
* Combine context options with recursive search for large log directories.
* Avoid unnecessarily large context sizes when searching large log files.

# 🗁 Practical Exercises

**Exercise 1: Display two lines after each error**

Search `application.log` and display two lines after every `ERROR` match.

**Exercise 2: Display three lines before each warning**

Find `WARNING` messages and show the three preceding lines.

**Exercise 3: Display balanced context**

Find database-related messages and show two lines before and after each match.

**Exercise 4: Add line numbers**

Display three lines of context around every error, including line numbers.

**Exercise 5: Search multiple patterns**

Find both `ERROR` and `WARNING` messages and display one line of context on each side.

**Exercise 6: Recursive log analysis**

Search all `.log` files inside `./logs/` for `connection failed`, ignoring letter case and displaying two surrounding lines.

**Exercise 7: Customize separators**

Search for `ERROR` with one line of context and replace the default group separator with `==========`.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
grep -A 2 "ERROR" application.log
```

**Solution 2:**

```bash
grep -B 3 "WARNING" application.log
```

**Solution 3:**

```bash
grep -C 2 "database" application.log
```

**Solution 4:**

```bash
grep -n -C 3 "ERROR" application.log
```

**Solution 5:**

```bash
grep -E -C 1 "ERROR|WARNING" application.log
```

**Solution 6:**

```bash
grep -rin -C 2 \
  --include="*.log" \
  "connection failed" ./logs/
```

**Solution 7:**

```bash
grep -C 1 \
  --group-separator="==========" \
  "ERROR" application.log
```

# 🗁 How Context Searching Works

The following diagram illustrates how `grep` selects matching lines and their surrounding context.

```mermaid
flowchart TD
    A["Read input file"] --> B["Search for pattern"]
    B --> C{"Matching line found?"}
    C -->|No| D["Continue searching"]
    D --> B
    C -->|Yes| E["Identify matching line"]
    E --> F{"Select context option"}
    F -->|"-A NUM"| G["Include following lines"]
    F -->|"-B NUM"| H["Include preceding lines"]
    F -->|"-C NUM"| I["Include preceding and following lines"]
    G --> J["Merge overlapping context groups"]
    H --> J
    I --> J
    J --> K["Format and display output"]
```

# 🗁 Summary

`grep` context options help you investigate matching lines together with their surrounding content.

The three most important options are:

* `-A`: Lines after a match.
* `-B`: Lines before a match.
* `-C`: Lines before and after a match.

For everyday troubleshooting, this command is particularly useful:

```bash
grep -n -C 3 "ERROR" application.log
```

It displays matching errors with line numbers and three surrounding lines, making it easier to understand the events associated with a failure.
