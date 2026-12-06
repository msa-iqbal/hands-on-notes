# grep Options

`grep` provides a wide range of command-line options that control how patterns are interpreted, how files are searched, and how matching results are displayed.

Options make grep flexible enough for everyday text searches, source-code analysis, log monitoring, and shell-script automation.

Standard syntax:

```bash
grep [OPTIONS] PATTERN [FILE...]
```

Example:

```bash
grep -in "error" application.log
```

This searches for `error` without case sensitivity and displays matching line numbers.

# 🗁 Understanding grep Options

Options modify grep's default behavior.

They can control:

* Case sensitivity.
* Matching behavior.
* Output formatting.
* Search scope.
* Regular-expression interpretation.
* Error handling.
* File processing.

Options can generally be combined when their arguments permit it.

Example:

```bash
grep -in "error" application.log
```

Equivalent to:

```bash
grep -i -n "error" application.log
```

# 🗁 Case-Insensitive Search

The `-i` option ignores differences between uppercase and lowercase letters.

```bash
grep -i "error" application.log
```

It matches:

```text
ERROR Database unavailable
Error Connection failed
error Request timeout
```

Use this option when capitalization is inconsistent.

# 🗁 Display Line Numbers

The `-n` option displays the line number of each matching line.

```bash
grep -n "ERROR" application.log
```

Example output:

```text
2:ERROR Database unavailable
5:ERROR Connection timeout
```

This is particularly useful when locating matching content in configuration files and source code.

# 🗁 Count Matching Lines

The `-c` option displays the number of matching lines.

```bash
grep -c "ERROR" application.log
```

Example output:

```text
3
```

Remember that `-c` counts matching lines, not individual occurrences.

# 🗁 Invert Matching

The `-v` option displays lines that do not match the specified pattern.

```bash
grep -v "INFO" application.log
```

This is useful for excluding routine log entries.

# 🗁 Display Only Matching Text

The `-o` option prints only the matching portions of each line.

```bash
grep -o "[0-9]\+" numbers.txt
```

Example input:

```text
User 101 logged in
User 205 logged out
User 310 logged in
```

Example output:

```text
101
205
310
```

The example uses GNU grep's `\+` extension in basic regular expressions.

For portable extended regular expressions, use:

```bash
grep -Eo "[0-9]+" numbers.txt
```

# 🗁 Quiet Mode

The `-q` option suppresses normal output.

```bash
grep -q "ERROR" application.log
```

It is especially useful in conditional statements:

```bash
if grep -q "ERROR" application.log; then
    echo "Errors detected"
else
    echo "No errors found"
fi
```

The command's exit status indicates whether a match was found.

# 🗁 Fixed-String Matching

The `-F` option treats the search pattern as literal text rather than a regular expression.

```bash
grep -F "example.com" domains.txt
```

This is useful when searching for strings containing characters that have special meanings in regular expressions.

Multiple fixed-string patterns can be supplied using `-e`:

```bash
grep -F -e "example.com" -e "example.net" domains.txt
```

# 🗁 Extended Regular Expressions

The `-E` option enables extended regular expressions.

```bash
grep -E "ERROR|WARNING|CRITICAL" application.log
```

This matches lines containing any of the three alternatives.

It also supports convenient grouping and repetition:

```bash
grep -E "(docker|podman)-compose" tools.txt
```

# 🗁 Recursive Directory Search

The `-r` option searches files recursively within directories.

```bash
grep -r "database" ./project
```

Search recursively while displaying line numbers:

```bash
grep -rn "database" ./project
```

GNU grep also provides `-R`, which follows symbolic links encountered during recursive traversal. The behavior of `-r` and `-R` can differ across implementations, so consult the local manual when portability matters.

# 🗁 Search Without Displaying Filenames

The `-h` option suppresses filename prefixes when searching multiple files.

```bash
grep -h "ERROR" *.log
```

This is useful when the filenames are not important.

# 🗁 Display Filenames Only

The `-l` option prints only the names of files containing at least one match.

```bash
grep -l "ERROR" *.log
```

Example output:

```text
application.log
database.log
system.log
```

Use `-L` to display filenames that contain no matches:

```bash
grep -L "ERROR" *.log
```

# 🗁 Display Matching Filenames and Lines

The `-H` option forces grep to display filenames, even when searching a single file.

```bash
grep -H "ERROR" application.log
```

Example output:

```text
application.log:ERROR Database unavailable
```

This is useful in scripts where consistent filename prefixes are desirable.

# 🗁 Show Context Around Matches

Context options display surrounding lines.

| Option | Description |
|---|---|
| `-A N` | Display N lines after each match |
| `-B N` | Display N lines before each match |
| `-C N` | Display N lines before and after each match |

Example:

```bash
grep -A 3 "ERROR" application.log
```

Display three lines after each matching line.

Display two lines before:

```bash
grep -B 2 "ERROR" application.log
```

Display two lines before and after:

```bash
grep -C 2 "ERROR" application.log
```

# 🗁 Match Whole Words

The `-w` option matches complete words.

```bash
grep -w "server" services.txt
```

This avoids matching `server` inside larger words such as `serverless`.

# 🗁 Match Whole Lines

The `-x` option requires the complete line to match the pattern.

```bash
grep -x "SUCCESS" status.txt
```

Only lines containing exactly `SUCCESS` are selected.

# 🗁 Suppress Error Messages

The `-s` option suppresses error messages about nonexistent or unreadable files.

```bash
grep -s "ERROR" *.log
```

This can be useful when searching collections of files where some files may be unavailable.

However, suppressing errors can hide important diagnostic information. Use it only when that behavior is intentional.

# 🗁 Select a Number of Matching Lines

The `-m NUM` option stops reading a file after NUM matching lines have been selected.

```bash
grep -m 5 "ERROR" application.log
```

This selects up to five matching lines.

It is useful when searching large log files and only a limited number of matches are required.

# 🗁 Match Multiple Patterns

The `-e` option specifies a search pattern. You can use it multiple times.

```bash
grep -e "ERROR" -e "WARNING" application.log
```

This selects lines matching either pattern.

It is particularly useful when patterns begin with a hyphen or when building searches with multiple expressions.

Example:

```bash
grep -e "-debug" application.log
```

# 🗁 Load Patterns From a File

The `-f FILE` option reads search patterns from a file.

Create `patterns.txt`:

```text
ERROR
WARNING
CRITICAL
```

Run:

```bash
grep -f patterns.txt application.log
```

Each nonempty line in the pattern file is treated as a separate pattern.

This approach is useful for maintaining reusable search lists.

For literal patterns, use fixed-string mode:

```bash
grep -F -f patterns.txt application.log
```

# 🗁 Colorized Output

The `--color` option highlights matching text.

```bash
grep --color=always "ERROR" application.log
```

Common values:

| Value | Behavior |
|---|---|
| `never` | Never use color |
| `always` | Always use color |
| `auto` | Use color when appropriate for the output terminal |

Example:

```bash
grep --color=auto -i "error" application.log
```

Some grep implementations also support the `--color` option differently. Check the installed version's manual for portability.

# 🗁 Show Only Whether a Match Exists

The `-q` option is useful for checking the existence of a pattern without printing matching content.

Another option is `-l`, which reports matching filenames.

For example:

```bash
grep -q "database" application.log
```

Use the exit status to determine the result:

```bash
if grep -q "database" application.log; then
    echo "Database entry found"
fi
```

# 🗁 Ignore Binary Files

The `-I` option is available in GNU grep and treats binary files as if they contain no matching data.

```bash
grep -I "ERROR" *
```

This is useful when searching mixed directories containing text and binary files.

Another GNU grep option is `-a`, which processes binary files as text:

```bash
grep -a "ERROR" unknown-file
```

Use `-a` only when interpreting binary content as text is intentional.

# 🗁 Search for Inverted Filename Results

The `-L` option prints filenames that do not contain a match.

```bash
grep -L "production" *.conf
```

This identifies configuration files that do not contain the specified text.

Compare:

* `-l`: Files containing a match.
* `-L`: Files without a match.

# 🗁 Combine Multiple Options

Options can be combined to build more useful searches.

**Case-insensitive search with line numbers:**

```bash
grep -in "error" application.log
```

**Recursive search with line numbers:**

```bash
grep -rn "TODO" ./src
```

**Recursive search with filenames suppressed:**

```bash
grep -rh "database" ./logs
```

**Count matching lines:**

```bash
grep -c "ERROR" application.log
```

**Search multiple patterns with line numbers:**

```bash
grep -En "ERROR|WARNING|CRITICAL" application.log
```

**Show matching text only:**

```bash
grep -Eo "[0-9]{4}" records.txt
```

# 🗁 Commonly Used grep Options

| Option | Description |
|---|---|
| `-i` | Ignore case |
| `-n` | Show line numbers |
| `-c` | Count matching lines |
| `-v` | Invert matching |
| `-o` | Print only matching text |
| `-q` | Suppress normal output |
| `-F` | Use fixed-string matching |
| `-E` | Use extended regular expressions |
| `-G` | Use basic regular expressions |
| `-P` | Use Perl-compatible regular expressions where supported |
| `-r` | Search directories recursively |
| `-R` | Search recursively and follow symbolic links in GNU grep |
| `-l` | Print filenames containing matches |
| `-L` | Print filenames without matches |
| `-h` | Suppress filename prefixes |
| `-H` | Always display filenames |
| `-w` | Match whole words |
| `-x` | Match whole lines |
| `-A N` | Print N lines after matches |
| `-B N` | Print N lines before matches |
| `-C N` | Print N lines around matches |
| `-m N` | Stop after N matching lines per file |
| `-e` | Specify a search pattern |
| `-f` | Read patterns from a file |
| `-s` | Suppress error messages |
| `-I` | Ignore binary files in GNU grep |
| `-a` | Process binary files as text in GNU grep |

# 🗁 Practical Examples

**Find errors without case sensitivity:**

```bash
grep -in "error" /var/log/syslog
```

**Search all PHP files recursively:**

```bash
grep -rn --include="*.php" "function " ./project
```

**Exclude Markdown files:**

```bash
grep -rn --exclude="*.md" "TODO" ./project
```

**Search multiple log files and show filenames:**

```bash
grep -Hn "CRITICAL" /var/log/*.log
```

**Find files containing database configuration:**

```bash
grep -rl "DB_HOST" ./project
```

**Count lines containing failed authentication:**

```bash
grep -ic "authentication failed" auth.log
```

**Find lines that are not comments:**

```bash
grep -v '^[[:space:]]*#' configuration.conf
```

This excludes lines whose first non-whitespace character is `#`. Empty lines are not excluded.

**Find nonempty lines that are not comments:**

```bash
grep -vE '^[[:space:]]*(#|$)' configuration.conf
```

**Display three lines around each exception:**

```bash
grep -C 3 "Exception" application.log
```

# 🗁 Best Practices

* Combine short options when doing so improves readability.
* Use `-F` for literal searches and `-E` for extended regular expressions.
* Use `-n` when investigating source code or configuration files.
* Use `-q` for conditional checks in shell scripts.
* Use `-l` when only matching filenames are needed.
* Use `-m` to limit matching lines when appropriate.
* Use `--include` and `--exclude` to control recursive searches.
* Avoid suppressing errors unless missing files are expected.
* Check GNU-specific options before writing portable scripts.
* Use `grep --help` and `man grep` to inspect available options.

# 🗁 Exercises

**Exercise 1: Case-insensitive search**

Find all lines containing `error` in `application.log`, ignoring capitalization.

**Exercise 2: Line numbers**

Display matching `WARNING` lines with their line numbers.

**Exercise 3: Count matches**

Count the lines containing `FAILED` in `authentication.log`.

**Exercise 4: Invert matching**

Display every line that does not contain `DEBUG`.

**Exercise 5: Recursive search**

Search all files under `./project` for `TODO`, displaying line numbers.

**Exercise 6: Matching filenames**

List all `.log` files containing `CRITICAL`.

**Exercise 7: Context search**

Display four lines after each occurrence of `Exception`.

**Exercise 8: Multiple patterns**

Find lines containing `ERROR`, `WARNING`, or `CRITICAL`.

**Exercise 9: Pattern file**

Create a pattern file containing `ERROR` and `FAILED`, then search `application.log` using that file.

**Exercise 10: Exclude files**

Search for `database` recursively, excluding all `.md` files.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
grep -i "error" application.log
```

**Solution 2:**

```bash
grep -n "WARNING" application.log
```

**Solution 3:**

```bash
grep -c "FAILED" authentication.log
```

**Solution 4:**

```bash
grep -v "DEBUG" application.log
```

**Solution 5:**

```bash
grep -rn "TODO" ./project
```

**Solution 6:**

```bash
grep -l "CRITICAL" *.log
```

**Solution 7:**

```bash
grep -A 4 "Exception" application.log
```

**Solution 8:**

```bash
grep -E "ERROR|WARNING|CRITICAL" application.log
```

**Solution 9:**

Create the pattern file:

```bash
printf '%s\n' "ERROR" "FAILED" > patterns.txt
```

Search using the pattern file:

```bash
grep -f patterns.txt application.log
```

**Solution 10:**

```bash
grep -rn --exclude="*.md" "database" ./project
```

# 🗁 Summary

grep options provide control over search behavior and output.

Important options include:

* `-i`, `-n`, and `-c` for controlling search output.
* `-v`, `-w`, and `-x` for controlling matching behavior.
* `-F`, `-E`, and `-G` for choosing pattern interpretation.
* `-r` and `-R` for recursive directory searches.
* `-l` and `-L` for identifying matching and nonmatching files.
* `-A`, `-B`, and `-C` for displaying context.
* `-e` and `-f` for supplying multiple search patterns.
* `-q` for quiet conditional searches.

Mastering these options makes grep more effective for Linux administration, application debugging, software development, and automated text processing.
