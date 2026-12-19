# grep Fundamentals

`grep` is a standard Unix command-line utility for searching text using patterns. It examines input one line at a time and identifies lines that match a specified search expression.

It is especially useful for:

* Searching source code and configuration files.
* Analyzing application and system logs.
* Filtering command output.
* Finding specific values in large text files.
* Automating text searches in shell scripts.
* Investigating errors and unexpected behavior.

Understanding grep fundamentals provides the foundation for advanced pattern matching, regular expressions, recursive searches, and log analysis.

# 🗁 What Is grep?

The name `grep` originates from the Unix editor command:

```text
g/re/p
```

It represents a global search using a regular expression and printing matching lines.

The standard syntax is:

```bash
grep [OPTIONS] PATTERN [FILE...]
```

Example:

```bash
grep "error" application.log
```

This searches `application.log` and prints every line containing `error`.

# 🗁 Understanding the Search Process

grep follows a straightforward process:

1. Receives input from a file or standard input.
2. Reads the input line by line.
3. Compares each line against the specified pattern.
4. Determines whether the line matches.
5. Prints matching lines unless output is suppressed.
6. Returns an exit status indicating the search result.

```mermaid
flowchart TD
    A["Start grep"] --> B["Receive Input"]
    B --> C["Read Next Line"]
    C --> D["Evaluate Search Pattern"]
    D --> E{"Does the Line Match?"}
    E -->|Yes| F["Print Matching Line"]
    E -->|No| G["Skip Line"]
    F --> H{"More Input?"}
    G --> H
    H -->|Yes| C
    H -->|No| I["Return Exit Status"]
```

# 🗁 Basic Search Syntax

The simplest grep command contains a pattern and a filename.

```bash
grep "keyword" filename
```

Example file:

```text
INFO Application started
ERROR Database connection failed
WARNING Disk space is running low
INFO User logged in
ERROR Authentication failed
```

Search for `ERROR`:

```bash
grep "ERROR" application.log
```

Output:

```text
ERROR Database connection failed
ERROR Authentication failed
```

grep displays matching lines rather than only the matching word.

# 🗁 Searching Multiple Files

You can provide multiple filenames in one command.

```bash
grep "ERROR" application.log system.log database.log
```

When searching multiple files, grep normally prefixes matching lines with their filenames.

Example output:

```text
application.log:ERROR Database connection failed
system.log:ERROR Service unavailable
database.log:ERROR Query execution failed
```

Search all text files in the current directory:

```bash
grep "ERROR" *.txt
```

The shell expands `*.txt` into matching filenames before grep receives the arguments.

# 🗁 Searching Standard Input

grep can read data from standard input instead of a file.

The pipe operator (`|`) sends the output of one command to another command.

Example:

```bash
echo "Application error detected" | grep "error"
```

This produces no match because the default search is case-sensitive.

Use case-insensitive matching:

```bash
echo "Application error detected" | grep -i "error"
```

Output:

```text
Application error detected
```

Another example:

```bash
ps aux | grep "nginx"
```

This searches the process listing for lines containing `nginx`.

# 🗁 Case-Sensitive and Case-Insensitive Searches

By default, grep performs case-sensitive searches.

Example:

```bash
grep "error" application.log
```

This matches:

```text
error: connection failed
```

It does not match:

```text
ERROR: connection failed
Error: connection failed
```

Use `-i` to ignore case:

```bash
grep -i "error" application.log
```

Now all three capitalization variants can match.

# 🗁 Matching Words and Lines

By default, grep matches a pattern anywhere within a line.

Suppose a file contains:

```text
error
error_code
network_error
errors_found
```

A normal search:

```bash
grep "error" messages.txt
```

Matches all four lines.

Use `-w` to match a whole word:

```bash
grep -w "error" messages.txt
```

This matches the standalone word `error`, but not `error_code`, `network_error`, or `errors_found`.

Use `-x` to match an entire line:

```bash
grep -x "error" messages.txt
```

This matches only lines whose complete content is `error`.

# 🗁 Inverting Search Results

The `-v` option displays lines that do not match the specified pattern.

Example file:

```text
INFO Server started
ERROR Database unavailable
INFO Request received
WARNING High memory usage
ERROR Connection timeout
```

Command:

```bash
grep -v "ERROR" application.log
```

Output:

```text
INFO Server started
INFO Request received
WARNING High memory usage
```

This is useful for excluding irrelevant entries from logs and configuration files.

# 🗁 Counting Matching Lines

The `-c` option counts matching lines.

```bash
grep -c "ERROR" application.log
```

Example output:

```text
2
```

Important distinction:

* `grep -c` counts matching lines.
* `grep -o "ERROR" file | wc -l` counts individual matching occurrences.

For example, if one line contains `ERROR ERROR`, `grep -c` counts that as one matching line, while the second command counts two occurrences.

# 🗁 Displaying Line Numbers

Use `-n` to display the line number of each match.

```bash
grep -n "ERROR" application.log
```

Example output:

```text
2:ERROR Database unavailable
5:ERROR Connection timeout
```

This helps locate matching content in source code, configuration files, and logs.

# 🗁 Displaying Only Matching Text

The `-o` option prints only the portion of each line that matches the pattern.

Example:

```text
User 101 logged in
User 102 logged in
User 103 logged out
```

Command:

```bash
grep -o "User [0-9]*" users.log
```

Output:

```text
User 101
User 102
User 103
```

Each matching occurrence is printed separately.

# 🗁 Suppressing Output

The `-q` option suppresses normal output and is useful when only the search result matters.

```bash
grep -q "ERROR" application.log
```

Check the exit status:

```bash
if grep -q "ERROR" application.log; then
    echo "Error detected"
else
    echo "No errors found"
fi
```

This approach is useful in automation because it avoids processing or displaying unnecessary matching lines.

# 🗁 Understanding grep Exit Codes

grep returns one of three standard exit statuses:

| Exit Code | Meaning |
|---|---|
| `0` | At least one line matched |
| `1` | No lines matched |
| `2` | An error occurred |

Example:

```bash
grep "ERROR" application.log
echo $?
```

If a matching line exists, the exit code is `0`.

If no matching line exists, the exit code is `1`.

If grep encounters an error, such as an inaccessible file, it generally returns `2`.

These exit codes are particularly important when using grep in shell scripts and CI/CD pipelines.

# 🗁 Handling Patterns That Begin With a Hyphen

A pattern beginning with `-` can be interpreted as a command-line option.

Use `--` to indicate that subsequent arguments are not options.

Example:

```bash
grep -- "-debug" application.log
```

This searches for the literal text `-debug`.

For a variable containing an arbitrary pattern, use a separate pattern option where appropriate:

```bash
pattern="-debug"
grep -e "$pattern" application.log
```

# 🗁 Fixed Strings Versus Patterns

By default, grep interprets its pattern as a basic regular expression.

If you want to search for literal text without regular-expression interpretation, use `-F`.

Example:

```bash
grep -F "user.name@example.com" users.txt
```

This searches for the exact string, including the period characters.

Without `-F`, periods in basic regular expressions represent any single character.

Use fixed-string searches when searching for:

* Email addresses.
* URLs.
* File paths.
* Version strings.
* Special characters.
* Literal configuration values.

# 🗁 Searching Files With Special Names

Always quote filenames containing spaces:

```bash
grep "ERROR" "application logs.txt"
```

Use `--` when a filename begins with a hyphen:

```bash
grep "ERROR" -- "-application.log"
```

This prevents the filename from being interpreted as an option.

# 🗁 Practical Linux Examples

**Find SSH configuration entries:**

```bash
grep "Port" /etc/ssh/sshd_config
```

**Find the system hostname:**

```bash
grep "HOSTNAME" /etc/hostname
```

**Search application errors:**

```bash
grep -i "error" /var/log/syslog
```

**Find running Nginx processes:**

```bash
ps aux | grep "[n]ginx"
```

The bracket expression helps avoid matching the grep command itself when the command line contains the search text.

**Find installed Nginx packages on Debian-based systems:**

```bash
dpkg -l | grep nginx
```

**Find environment variables related to Java:**

```bash
env | grep -i java
```

**Search command history for Docker commands:**

```bash
history | grep docker
```

# 🗁 Common Mistakes

| Mistake | Explanation | Correct Approach |
|---|---|---|
| Forgetting case sensitivity | `error` does not match `ERROR` | Use `-i` |
| Searching a literal period as a normal pattern | `.` has special meaning in regex | Use `-F` |
| Expecting only the matching word | grep prints the entire matching line by default | Use `-o` |
| Confusing matching lines with occurrences | `-c` counts lines, not individual occurrences | Use `grep -o` with `wc -l` |
| Treating no match as an execution error | Exit code `1` means no match | Check the exit status |
| Forgetting filename quoting | Shells split filenames containing spaces | Quote filenames |
| Using a pattern beginning with `-` without protection | It may be interpreted as an option | Use `--` or `-e` |

# 🗁 Best Practices

* Quote search patterns to prevent unwanted shell expansion.
* Use `-F` for literal text searches.
* Use `-i` when capitalization should not affect results.
* Use `-n` when locating matches in files.
* Use `-w` when searching for complete words.
* Use `-x` when matching complete lines.
* Use `-q` for conditional checks in scripts.
* Check grep exit codes when automating searches.
* Use `--` to protect arguments beginning with hyphens.
* Avoid excessively broad patterns when searching large log files.
* Remember that grep normally evaluates each line independently.

# 🗁 Exercises

**Exercise 1: Basic search**

Create a file named `application.log`:

```text
INFO Server started
ERROR Database connection failed
WARNING Memory usage high
INFO User authenticated
ERROR Request timeout
```

Find all lines containing `ERROR`.

**Exercise 2: Case-insensitive search**

Find all occurrences of the word `error` regardless of capitalization.

**Exercise 3: Line numbers**

Display matching error lines with their line numbers.

**Exercise 4: Invert search**

Display every line that does not contain `INFO`.

**Exercise 5: Count matches**

Count how many lines contain `ERROR`.

**Exercise 6: Fixed-string search**

Search for the literal text:

```text
app.config
```

Use a command that does not interpret the period as a regular-expression metacharacter.

**Exercise 7: Shell scripting**

Write a shell conditional that prints `Errors detected` if `application.log` contains at least one `ERROR` entry.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
grep "ERROR" application.log
```

**Solution 2:**

```bash
grep -i "error" application.log
```

**Solution 3:**

```bash
grep -n "ERROR" application.log
```

**Solution 4:**

```bash
grep -v "INFO" application.log
```

**Solution 5:**

```bash
grep -c "ERROR" application.log
```

**Solution 6:**

```bash
grep -F "app.config" application.log
```

**Solution 7:**

```bash
if grep -q "ERROR" application.log; then
    echo "Errors detected"
else
    echo "No errors found"
fi
```

# 🗁 Summary

grep is an essential Linux text-search utility. Its fundamental behavior is based on matching input lines against a search pattern.

The most important concepts are:

* Basic search syntax and pattern matching.
* Searching files and standard input.
* Case-sensitive and case-insensitive searches.
* Whole-word and whole-line matching.
* Inverting and counting search results.
* Displaying line numbers and matching text.
* Using fixed-string searches.
* Understanding exit statuses.
* Integrating grep into shell scripts and command pipelines.

These fundamentals provide the basis for advanced pattern searching, regular expressions, recursive directory searches, and practical log analysis.
