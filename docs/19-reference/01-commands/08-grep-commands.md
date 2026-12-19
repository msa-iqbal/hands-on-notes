# grep Commands

`grep` (Global Regular Expression Print) is a command-line utility used to search for text patterns in files and command output.

It is commonly used for:

* Finding specific words or phrases in files.
* Searching application logs.
* Filtering command output.
* Matching text with regular expressions.
* Searching recursively through directories.
* Identifying errors, warnings, and specific events.
* Extracting relevant information from large text files.

# 🗁 Basic Syntax

```bash
grep [OPTIONS] PATTERN [FILE...]
```

| Argument | Description |
|---|---|
| `PATTERN` | Text or regular expression to search for |
| `FILE` | One or more files to search |
| `OPTIONS` | Flags that modify search behavior |

Basic example:

```bash
grep "error" application.log
```

This searches for lines containing `error` in `application.log`.

# 🗁 Installation

`grep` is included by default in most Linux distributions and macOS environments.

Check the installed version:

```bash
grep --version
```

Install on Debian or Ubuntu:

```bash
sudo apt update
sudo apt install grep
```

Install on Fedora:

```bash
sudo dnf install grep
```

Install on Arch Linux:

```bash
sudo pacman -S grep
```

On macOS, GNU grep can be installed using Homebrew:

```bash
brew install grep
```

The macOS system also provides BSD grep by default. GNU grep installed through Homebrew may use the `ggrep` command.

# 🗁 Searching for Text

Search for a word:

```bash
grep "error" application.log
```

Search for a phrase:

```bash
grep "connection refused" application.log
```

Search in multiple files:

```bash
grep "error" app.log system.log
```

Search using a pattern:

```bash
grep "user[0-9]" users.txt
```

Search for a pattern beginning with a specific word:

```bash
grep "^ERROR" application.log
```

Search for a pattern ending with a specific word:

```bash
grep "completed$" application.log
```

# 🗁 Case-Insensitive Search

Use `-i` to ignore uppercase and lowercase differences.

```bash
grep -i "error" application.log
```

This matches:

```text
ERROR
Error
error
ErRoR
```

Case-insensitive search across multiple files:

```bash
grep -i "warning" *.log
```

# 🗁 Displaying Line Numbers

Use `-n` to display matching line numbers.

```bash
grep -n "error" application.log
```

Example output:

```text
12:Database connection error
35:Authentication error
78:Internal server error
```

Line numbers are particularly useful when locating errors in configuration files and source code.

# 🗁 Inverting Search Results

Use `-v` to display lines that do not match a pattern.

```bash
grep -v "DEBUG" application.log
```

Exclude comment lines:

```bash
grep -v "^#" configuration.conf
```

Exclude empty lines:

```bash
grep -v "^$" configuration.conf
```

Exclude multiple patterns using extended regular expressions:

```bash
grep -Ev "DEBUG|INFO" application.log
```

# 🗁 Matching Whole Words

Use `-w` to match complete words rather than partial matches.

```bash
grep -w "cat" animals.txt
```

This matches `cat` but not `category` or `concatenate`.

Use `-x` to match an entire line:

```bash
grep -x "production" environments.txt
```

# 🗁 Counting Matching Lines

Use `-c` to count matching lines in each file.

```bash
grep -c "error" application.log
```

Count matches across multiple files:

```bash
grep -c "failed" *.log
```

Note that `-c` counts matching lines, not the total number of occurrences within those lines.

Count individual occurrences using GNU grep with `-o`:

```bash
grep -o "error" application.log | wc -l
```

# 🗁 Displaying Only Matching Text

Use `-o` to print only the portion of each line that matches the pattern.

```bash
grep -o "error" application.log
```

Extract email addresses:

```bash
grep -Eo '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}' users.txt
```

Extract IPv4-looking strings:

```bash
grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' network.log
```

This expression extracts IPv4-shaped text but does not validate whether each octet is within the valid range.

# 🗁 Recursive Directory Search

Use `-r` to search recursively through directories.

```bash
grep -r "database" ./project
```

Use `-R` to recursively follow symbolic links encountered during directory traversal.

```bash
grep -R "database" ./project
```

Search recursively and ignore case:

```bash
grep -ri "error" ./logs
```

Search recursively while displaying line numbers:

```bash
grep -rn "TODO" ./src
```

Use `--include` to restrict the search to matching filenames:

```bash
grep -rn --include="*.js" "console.log" ./src
```

Search only Markdown files:

```bash
grep -rn --include="*.md" "Docker" ./docs
```

Exclude specific files:

```bash
grep -rn --exclude="*.min.js" "function" ./src
```

Exclude directories:

```bash
grep -rn --exclude-dir=node_modules "TODO" ./project
```

# 🗁 Searching Multiple Patterns

Use `-e` to specify multiple patterns.

```bash
grep -e "error" -e "warning" application.log
```

Use extended regular expressions with `-E`:

```bash
grep -E "error|warning|critical" application.log
```

Match lines containing any of several HTTP status codes:

```bash
grep -E " 400 | 401 | 403 | 404 | 500 " access.log
```

Match multiple patterns from a file:

```bash
grep -f patterns.txt application.log
```

Example `patterns.txt`:

```text
error
warning
critical
```

# 🗁 Context Lines

Context options help inspect matching lines together with surrounding information.

Display lines before a match using `-B`:

```bash
grep -B 3 "error" application.log
```

Display lines after a match using `-A`:

```bash
grep -A 3 "error" application.log
```

Display lines before and after a match using `-C`:

```bash
grep -C 3 "error" application.log
```

These options are especially useful when investigating stack traces and application failures.

# 🗁 Searching Command Output

Use a pipe (`|`) to search the output of another command.

Search running processes:

```bash
ps aux | grep nginx
```

Search listening network ports:

```bash
ss -tulnp | grep 8080
```

Search installed packages:

```bash
dpkg -l | grep nginx
```

Search environment variables:

```bash
printenv | grep NODE
```

Search Docker containers:

```bash
docker ps -a | grep web
```

Search Kubernetes resources:

```bash
kubectl get pods -A | grep nginx
```

Note that commands such as `ps aux | grep nginx` may also match the `grep` process itself. Where supported, use `pgrep -a nginx` to search processes more directly.

# 🗁 Searching Compressed Logs

GNU grep provides `zgrep` for searching gzip-compressed files.

```bash
zgrep "error" application.log.gz
```

Case-insensitive search:

```bash
zgrep -i "warning" application.log.gz
```

Search multiple compressed files:

```bash
zgrep "failed" *.gz
```

Search regular and compressed logs using separate commands:

```bash
grep "error" application.log
zgrep "error" application.log.gz
```

For other compression formats, use their corresponding tools, such as `xzgrep` for XZ-compressed files.

# 🗁 Regular Expressions

`grep` supports basic and extended regular expressions.

Common regular expression symbols:

| Symbol | Meaning |
|---|---|
| `.` | Matches any single character |
| `^` | Matches the beginning of a line |
| `$` | Matches the end of a line |
| `*` | Matches zero or more repetitions of the preceding expression |
| `[]` | Matches one character from a character class |
| `[^]` | Matches a character not in a character class |
| `\` | Escapes a special character |
| `\{n\}` | Matches exactly `n` repetitions in basic regular expressions |
| `+` | Matches one or more repetitions in extended regular expressions |
| `?` | Matches zero or one repetition in extended regular expressions |
| `|` | Matches alternatives in extended regular expressions |
| `()` | Groups expressions in extended regular expressions |

Examples:

Match lines beginning with `ERROR`:

```bash
grep '^ERROR' application.log
```

Match lines ending with `success`:

```bash
grep 'success$' application.log
```

Match lines containing digits:

```bash
grep '[0-9]' data.txt
```

Match lines containing uppercase letters:

```bash
grep '[A-Z]' data.txt
```

Match three consecutive digits:

```bash
grep -E '[0-9]{3}' data.txt
```

Match either `success` or `failure`:

```bash
grep -E 'success|failure' application.log
```

Match one or more digits:

```bash
grep -E '[0-9]+' data.txt
```

# 🗁 Basic and Extended Regular Expressions

By default, `grep` uses Basic Regular Expressions (BRE).

```bash
grep 'error\|warning' application.log
```

Use `-E` for Extended Regular Expressions (ERE):

```bash
grep -E 'error|warning' application.log
```

Extended regular expressions make operators such as `+`, `?`, `|`, and parentheses easier to use.

Use `-F` when searching for literal text rather than regular expressions:

```bash
grep -F 'price=$100' products.txt
```

This is useful when searching for strings containing characters that otherwise have special regular-expression meanings.

# 🗁 Fixed-String Search

Use `-F` to interpret patterns as literal strings.

```bash
grep -F "https://example.com/api?id=10" application.log
```

Search multiple literal patterns:

```bash
grep -F -e "database connection" -e "connection timeout" application.log
```

Fixed-string searching is generally preferable when searching for exact text that contains regular-expression metacharacters.

# 🗁 Quiet Mode and Exit Status

Use `-q` to suppress normal output and return an exit status indicating whether a match was found.

```bash
grep -q "ERROR" application.log
```

Use it in a shell condition:

```bash
if grep -q "ERROR" application.log; then
    echo "Errors detected"
else
    echo "No errors found"
fi
```

Important exit statuses:

| Exit Code | Meaning |
|---|---|
| `0` | At least one match was found |
| `1` | No matches were found |
| `2` | An error occurred |

These exit codes make `grep` useful in shell scripts and automated checks.

# 🗁 Suppressing Filenames

When searching multiple files, grep normally displays filenames.

Use `-h` to suppress filenames:

```bash
grep -h "error" *.log
```

Use `-H` to always display filenames:

```bash
grep -H "error" application.log
```

Use `-l` to display only filenames containing matches:

```bash
grep -rl "password" ./project
```

Use `-L` to display filenames that do not contain matches:

```bash
grep -rL "version" ./configuration
```

# 🗁 Binary File Handling

When searching files, grep may detect binary content.

Use `-a` to process binary files as text:

```bash
grep -a "error" binary-file
```

Use `-I` to skip binary files:

```bash
grep -I "error" *
```

Use `--binary-files=text` to explicitly treat binary files as text:

```bash
grep --binary-files=text "pattern" file
```

Use these options carefully because binary data may produce unreadable output.

# 🗁 Colorized Output

Use `--color=auto` to highlight matching text when output is displayed in a terminal.

```bash
grep --color=auto "error" application.log
```

Force colored output:

```bash
grep --color=always "error" application.log
```

Disable colored output:

```bash
grep --color=never "error" application.log
```

`--color=always` can introduce terminal color escape sequences into redirected output or pipelines. Prefer `auto` for normal interactive use.

# 🗁 Excluding Matching Patterns

Use `-v` to exclude lines matching a pattern.

Exclude debug messages:

```bash
grep -v "DEBUG" application.log
```

Exclude multiple message types:

```bash
grep -Ev "DEBUG|INFO|TRACE" application.log
```

Exclude lines containing a specific IP address:

```bash
grep -v "192.168.1.10" access.log
```

Exclude empty lines and comment lines:

```bash
grep -Ev '^[[:space:]]*(#|$)' configuration.conf
```

# 🗁 Searching Log Files

Find errors:

```bash
grep -i "error" /var/log/syslog
```

Find authentication failures:

```bash
grep -i "authentication failure" /var/log/auth.log
```

Find failed login messages:

```bash
grep -i "failed password" /var/log/auth.log
```

Find HTTP 500 responses:

```bash
grep ' 500 ' access.log
```

Find application exceptions:

```bash
grep -Ei "exception|traceback|fatal" application.log
```

Find recent error context:

```bash
grep -C 5 -i "error" application.log
```

For actively updated logs, combine `tail` and `grep`:

```bash
tail -f application.log | grep --line-buffered -i "error"
```

`--line-buffered` is supported by GNU grep and helps matching lines appear promptly in a pipeline.

# 🗁 Searching Source Code

Find TODO comments:

```bash
grep -rn "TODO" ./src
```

Find FIXME comments:

```bash
grep -rn "FIXME" ./src
```

Find JavaScript console statements:

```bash
grep -rn --include="*.js" "console.log" ./src
```

Find function declarations:

```bash
grep -rn --include="*.js" -E 'function[[:space:]]+[[:alnum:]_]+' ./src
```

Find Python imports:

```bash
grep -rn --include="*.py" '^import ' ./src
```

Find environment variable references:

```bash
grep -rn --include="*.js" 'process\.env' ./src
```

For complex source-code analysis, prefer language-aware tools such as `ripgrep`, AST parsers, or IDE search functionality.

# 🗁 Searching Configuration Files

Find a setting:

```bash
grep -n "port" nginx.conf
```

Ignore comments and empty lines:

```bash
grep -Ev '^[[:space:]]*(#|$)' nginx.conf
```

Find configuration entries beginning with `server_name`:

```bash
grep -nE '^[[:space:]]*server_name' nginx.conf
```

Find environment variables:

```bash
grep -n '^DATABASE_' .env
```

Configuration files can contain credentials and other sensitive values. Avoid displaying or sharing their contents unnecessarily.

# 🗁 Handling Filenames with Spaces

Quote filenames containing spaces:

```bash
grep "error" "application logs/server log.txt"
```

For filenames generated by another command, use null-delimited input with GNU grep:

```bash
find ./logs -type f -print0 | xargs -0 grep -n "error"
```

This safely handles filenames containing spaces and many special characters.

# 🗁 Searching Hidden Files

Use shell patterns or recursive directory searches to include hidden files.

Search recursively through a directory:

```bash
grep -rn "configuration" ./project
```

GNU grep's recursive search does not automatically traverse hidden directories such as `.git` in the same way as a search that explicitly includes them.

Search a specific hidden file:

```bash
grep "remote" .git/config
```

Search hidden files with `find`:

```bash
find . -type f -name '.*' -exec grep -nH "pattern" {} +
```

Avoid searching `.git` internals unless necessary, as this can produce substantial output.

# 🗁 Searching Standard Input

`grep` can read directly from standard input.

```bash
echo "Application error" | grep "error"
```

Search interactive input:

```bash
grep "linux"
```

After entering text, press `Ctrl+D` to finish standard input in a typical terminal.

Search a generated command result:

```bash
printf '%s\n' "development" "staging" "production" | grep "prod"
```

# 🗁 Performance Considerations

For large directories and log files:

* Restrict searches to relevant directories.
* Use `--include` and `--exclude` to filter filenames.
* Exclude dependency directories such as `node_modules`.
* Prefer `-F` for literal string searches.
* Avoid unnecessarily complex regular expressions.
* Use `-l` when only filenames are needed.
* Use `-q` when only match existence matters.
* Avoid recursively searching large binary directories.
* Consider `ripgrep` for fast source-code searches.

Example:

```bash
grep -rn \
    --include="*.log" \
    --exclude-dir=archive \
    --exclude-dir=node_modules \
    -i "database error" \
    ./logs
```

# 🗁 Common Mistakes

**Forgetting to quote patterns**

Incorrect:

```bash
grep database connection application.log
```

Correct:

```bash
grep "database connection" application.log
```

**Using basic regular expressions as extended expressions**

Incorrect:

```bash
grep 'error|warning' application.log
```

Correct:

```bash
grep -E 'error|warning' application.log
```

**Searching for literal special characters without fixed-string mode**

Use:

```bash
grep -F '$HOME' configuration.txt
```

**Assuming `-c` counts every occurrence**

`-c` counts matching lines. Use `grep -o` with `wc -l` to count individual non-overlapping matches.

**Using `grep` when a dedicated tool is more appropriate**

For structured JSON, use `jq`. For complex CSV processing, use a CSV-aware utility. For source-code structure, use language-aware tools.

**Ignoring exit codes**

A search with no matches returns exit code `1`, which is different from a command execution error.

# 🗁 Frequently Used Options

| Option | Description |
|---|---|
| `-i` | Ignore case |
| `-n` | Display line numbers |
| `-v` | Invert match |
| `-r` | Search recursively |
| `-R` | Search recursively and follow symbolic links |
| `-w` | Match whole words |
| `-x` | Match entire lines |
| `-c` | Count matching lines |
| `-o` | Print only matching portions |
| `-l` | Print filenames containing matches |
| `-L` | Print filenames without matches |
| `-h` | Suppress filenames |
| `-H` | Always display filenames |
| `-A N` | Display N lines after a match |
| `-B N` | Display N lines before a match |
| `-C N` | Display N lines around a match |
| `-E` | Use extended regular expressions |
| `-F` | Use fixed strings |
| `-e` | Specify a pattern |
| `-f` | Read patterns from a file |
| `-q` | Suppress normal output |
| `-s` | Suppress error messages about nonexistent or unreadable files |
| `-a` | Treat binary files as text |
| `-I` | Skip binary files |

# 🗁 Practical Command Cheat Sheet

```bash
# Search for a word
grep "error" file.txt

# Ignore case
grep -i "error" file.txt

# Show line numbers
grep -n "error" file.txt

# Search recursively
grep -rn "TODO" ./src

# Match whole words
grep -w "cat" file.txt

# Invert matching
grep -v "DEBUG" file.txt

# Count matching lines
grep -c "error" file.txt

# Print only matching text
grep -o "error" file.txt

# Search multiple patterns
grep -E "error|warning" file.txt

# Search using fixed strings
grep -F "price=$100" file.txt

# Display three lines after a match
grep -A 3 "error" file.txt

# Display three lines before a match
grep -B 3 "error" file.txt

# Display three lines around a match
grep -C 3 "error" file.txt

# Search only JavaScript files
grep -rn --include="*.js" "console.log" ./src

# Exclude node_modules
grep -rn --exclude-dir=node_modules "TODO" ./project

# List files containing a pattern
grep -rl "database" ./project

# Search a compressed log
zgrep "error" application.log.gz

# Follow a log and display matching lines
tail -f application.log | grep --line-buffered "ERROR"

# Test whether a pattern exists
grep -q "ERROR" application.log
```

# 🗁 Official Documentation

* GNU grep manual: <https://www.gnu.org/software/grep/manual/grep.html>
* GNU grep project: <https://www.gnu.org/software/grep/>
* Linux manual page: <https://man7.org/linux/man-pages/man1/grep.1.html>
* POSIX grep specification: <https://pubs.opengroup.org/onlinepubs/9799919799/utilities/grep.html>
