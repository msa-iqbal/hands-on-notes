# sed Commands

`sed` (Stream Editor) is a command-line utility used to process and transform text streams and files.

It is commonly used for:

* Finding and replacing text.
* Editing configuration files.
* Removing or inserting lines.
* Filtering text using patterns.
* Extracting specific lines.
* Performing automated text transformations.
* Processing log files and command output.
* Automating repetitive text-editing tasks in shell scripts.

Unlike interactive text editors, `sed` processes input according to instructions and normally writes the transformed result to standard output.

# 🗁 Basic Syntax

```bash
sed [OPTIONS] 'SCRIPT' [FILE...]
```

The basic structure is:

```bash
sed 'address command' filename
```

| Component | Description |
|---|---|
| `OPTIONS` | Controls how sed processes input |
| `address` | Specifies which line or range to process |
| `command` | Defines the transformation |
| `filename` | Input file or files |

Example:

```bash
sed 's/old/new/' file.txt
```

This replaces the first occurrence of `old` with `new` on each line and prints the result.

# 🗁 Installation

`sed` is available by default on most Linux distributions and macOS systems.

Check the installed version:

```bash
sed --version
```

GNU sed is available on Debian and Ubuntu:

```bash
sudo apt update
sudo apt install sed
```

Fedora:

```bash
sudo dnf install sed
```

Arch Linux:

```bash
sudo pacman -S sed
```

macOS provides BSD sed by default. GNU sed can be installed through Homebrew:

```bash
brew install gnu-sed
```

The GNU version is generally available as `gsed` when installed through Homebrew.

GNU sed and BSD sed have some differences, particularly in options such as in-place editing.

# 🗁 Printing Text

Use `p` to print selected lines.

```bash
sed -n 'p' file.txt
```

The `-n` option suppresses automatic printing. Without it, the selected lines are printed in addition to the normal output.

Print the first line:

```bash
sed -n '1p' file.txt
```

Print the fifth line:

```bash
sed -n '5p' file.txt
```

Print lines 1 through 5:

```bash
sed -n '1,5p' file.txt
```

Print the last line:

```bash
sed -n '$p' file.txt
```

Print every second line:

```bash
sed -n '1~2p' file.txt
```

The `~` step address is supported by GNU sed and may not be available in BSD sed.

# 🗁 Substitution

The `s` command replaces matching text.

Syntax:

```bash
sed 's/PATTERN/REPLACEMENT/' file.txt
```

Example:

```bash
sed 's/old/new/' file.txt
```

Given:

```text
old configuration
old database
old server
```

Output:

```text
new configuration
new database
new server
```

By default, only the first matching occurrence on each line is replaced.

# 🗁 Global Replacement

Use the `g` flag to replace every occurrence on each line.

```bash
sed 's/old/new/g' file.txt
```

Input:

```text
old old old
old configuration
```

Output:

```text
new new new
new configuration
```

Case-insensitive replacement can be performed using the `I` flag in GNU sed:

```bash
sed 's/error/warning/Ig' file.txt
```

The `I` flag is a GNU sed extension and is not portable to all sed implementations.

# 🗁 Replacing Text with Special Characters

The default substitution delimiter is `/`, but another delimiter can be used.

This is particularly useful when working with URLs and filesystem paths.

Using a different delimiter:

```bash
sed 's|/old/path|/new/path|g' file.txt
```

Replace a URL:

```bash
sed 's|http://example.com|https://example.com|g' config.txt
```

Escape the delimiter when necessary:

```bash
sed 's/old\/path/new\/path/g' file.txt
```

# 🗁 In-Place Editing

Use `-i` to modify a file directly.

```bash
sed -i 's/old/new/g' file.txt
```

This changes the original file instead of only displaying the modified output.

Create a backup before editing:

```bash
sed -i.bak 's/old/new/g' file.txt
```

This creates:

```text
file.txt
file.txt.bak
```

On macOS with BSD sed, use:

```bash
sed -i '' 's/old/new/g' file.txt
```

Create a backup on macOS:

```bash
sed -i '.bak' 's/old/new/g' file.txt
```

The exact `-i` syntax differs between GNU sed and BSD sed. For portable scripts, consider writing transformed output to a temporary file and replacing the original only after successful processing.

# 🗁 Deleting Lines

Use `d` to delete selected lines from the output.

Delete the first line:

```bash
sed '1d' file.txt
```

Delete the last line:

```bash
sed '$d' file.txt
```

Delete lines 2 through 5:

```bash
sed '2,5d' file.txt
```

Delete every line containing `error`:

```bash
sed '/error/d' file.txt
```

Delete empty lines:

```bash
sed '/^$/d' file.txt
```

Delete lines containing only whitespace:

```bash
sed '/^[[:space:]]*$/d' file.txt
```

Delete comment lines:

```bash
sed '/^[[:space:]]*#/d' config.conf
```

# 🗁 Inserting Lines

Use `i` to insert text before a selected line.

Insert before the first line:

```bash
sed '1i\
New heading' file.txt
```

Insert before lines containing a pattern:

```bash
sed '/database/i\
# Database configuration' config.conf
```

GNU sed also supports the following form:

```bash
sed '1i New heading' file.txt
```

For scripts intended to work across different sed implementations, use the portable multiline syntax.

# 🗁 Appending Lines

Use `a` to append text after a selected line.

Append after the first line:

```bash
sed '1a\
Additional information' file.txt
```

Append after a matching line:

```bash
sed '/server_name/a\
    listen 443 ssl;' nginx.conf
```

GNU sed supports a shorter form:

```bash
sed '1a Additional information' file.txt
```

# 🗁 Changing Lines

Use `c` to replace an entire selected line.

Replace the first line:

```bash
sed '1c\
New first line' file.txt
```

Replace lines containing `old_value`:

```bash
sed '/old_value/c\
new_value' file.txt
```

Change a range of lines:

```bash
sed '2,4c\
Replacement content' file.txt
```

The `c` command replaces selected lines rather than replacing only the matching text.

# 🗁 Selecting Lines with Addresses

An address determines which lines a command applies to.

Select a specific line:

```bash
sed -n '3p' file.txt
```

Select a range:

```bash
sed -n '3,8p' file.txt
```

Select from a line to the end:

```bash
sed -n '5,$p' file.txt
```

Select lines matching a pattern:

```bash
sed -n '/error/p' application.log
```

Select lines between two patterns:

```bash
sed -n '/BEGIN/,/END/p' file.txt
```

Select lines matching either of two patterns:

```bash
sed -n -e '/error/p' -e '/warning/p' application.log
```

# 🗁 Regular Expressions

`sed` uses Basic Regular Expressions by default.

Common regular expression symbols:

| Symbol | Meaning |
|---|---|
| `.` | Matches any single character |
| `^` | Matches the beginning of a line |
| `$` | Matches the end of a line |
| `*` | Matches zero or more repetitions |
| `[]` | Matches one character from a character class |
| `[^]` | Matches a character outside a character class |
| `\` | Escapes a special character |
| `\+` | Matches one or more repetitions in GNU BRE |
| `\?` | Matches zero or one repetition in GNU BRE |
| `\|` | Alternation in GNU BRE |
| `\(...\)` | Groups expressions in BRE |

Examples:

Remove leading whitespace:

```bash
sed 's/^[[:space:]]*//' file.txt
```

Remove trailing whitespace:

```bash
sed 's/[[:space:]]*$//' file.txt
```

Remove both leading and trailing whitespace:

```bash
sed 's/^[[:space:]]*//; s/[[:space:]]*$//' file.txt
```

Replace consecutive spaces with one space:

```bash
sed 's/  */ /g' file.txt
```

# 🗁 Extended Regular Expressions

Use `-E` to enable Extended Regular Expressions (ERE).

```bash
sed -E 's/(error|warning)/MESSAGE/g' application.log
```

Match one or more digits:

```bash
sed -E 's/[0-9]+/NUMBER/g' file.txt
```

Replace multiple spaces:

```bash
sed -E 's/[[:space:]]+/ /g' file.txt
```

Extended regular expressions make grouping, alternation, `+`, and `?` easier to write.

# 🗁 Multiple sed Commands

Use `-e` to specify multiple commands.

```bash
sed -e 's/old/new/g' -e '/DEBUG/d' file.txt
```

This replaces `old` with `new` and removes lines containing `DEBUG`.

Use semicolons to separate commands:

```bash
sed 's/old/new/g; /DEBUG/d' file.txt
```

Use a separate script file for more complex transformations:

```bash
sed -f transformations.sed file.txt
```

Example `transformations.sed`:

```sed
s/localhost/127.0.0.1/g
s/http:/https:/g
/DEBUG/d
```

# 🗁 Using sed with Pipes

`sed` can process output from other commands.

Convert text to uppercase:

```bash
echo "hello world" | sed 's/.*/\U&/'
```

The `\U` replacement escape is a GNU sed extension.

Remove unwanted lines:

```bash
ps aux | sed '/grep/d'
```

Extract the first column:

```bash
printf '%s\n' "Alice Admin" "Bob Developer" | sed 's/ .*//'
```

Replace text in command output:

```bash
cat application.log | sed 's/ERROR/CRITICAL/g'
```

For simple file processing, passing the filename directly is generally more efficient than using `cat` unnecessarily:

```bash
sed 's/ERROR/CRITICAL/g' application.log
```

# 🗁 Extracting Text Between Patterns

Print content between `BEGIN` and `END`:

```bash
sed -n '/BEGIN/,/END/p' file.txt
```

Print content between two markers without printing the markers:

```bash
sed -n '/BEGIN/,/END/{/BEGIN/d; /END/d; p}' file.txt
```

Extract a configuration section:

```bash
sed -n '/\[database\]/,/^\[/p' application.ini
```

This example includes the next section header if one exists. More precise extraction may require additional address logic.

# 🗁 Removing the First or Last Character

Remove the first character of every line:

```bash
sed 's/^.//' file.txt
```

Remove the last character of every line:

```bash
sed 's/.$//' file.txt
```

Remove quotation marks:

```bash
sed 's/"//g' file.txt
```

Remove commas:

```bash
sed 's/,//g' file.txt
```

# 🗁 Working with Delimited Data

Extract the first comma-separated field:

```bash
sed 's/,.*//' data.csv
```

Extract everything after the first comma:

```bash
sed 's/^[^,]*,//' data.csv
```

Replace commas with tabs:

```bash
sed 's/,/\t/g' data.csv
```

These examples work for simple delimiter-separated text. They do not correctly parse general CSV files containing quoted fields or embedded commas. Use a CSV-aware tool for structured CSV processing.

# 🗁 Line Number Operations

Print line numbers:

```bash
sed -n '=' file.txt
```

Print line numbers alongside content:

```bash
sed -n '1,$ { =; p; }' file.txt
```

Print only the first 10 lines:

```bash
sed -n '1,10p' file.txt
```

Print lines 10 through 20:

```bash
sed -n '10,20p' file.txt
```

# 🗁 Reading and Writing Files

Use `r` to read the contents of another file after a selected line.

```bash
sed '1r additional.txt' main.txt
```

Use `w` to write selected lines to another file.

```bash
sed -n '/ERROR/w errors.txt' application.log
```

This writes matching lines to `errors.txt`.

GNU sed also supports writing matching output to a file using the `w` command within a script:

```bash
sed -n -e '/ERROR/w errors.txt' -e '/WARNING/w warnings.txt' application.log
```

# 🗁 Working with Environment Configuration

Replace a configuration value:

```bash
sed 's/^PORT=.*/PORT=8080/' .env
```

Update a database host:

```bash
sed 's/^DB_HOST=.*/DB_HOST=127.0.0.1/' .env
```

Remove comments:

```bash
sed '/^[[:space:]]*#/d' config.conf
```

Remove blank lines:

```bash
sed '/^[[:space:]]*$/d' config.conf
```

Update a configuration file in place with GNU sed:

```bash
sed -i 's/^PORT=.*/PORT=8080/' .env
```

Configuration files may contain credentials, tokens, and secrets. Avoid printing or committing sensitive values.

# 🗁 Shell Scripting with sed

Use sed in shell scripts to automate text transformations.

Example:

```bash
#!/usr/bin/env bash

INPUT="application.conf"
OUTPUT="application.cleaned.conf"

sed \
    -e '/^[[:space:]]*#/d' \
    -e '/^[[:space:]]*$/d' \
    "$INPUT" > "$OUTPUT"

echo "Configuration processed: $OUTPUT"
```

Replace a version number:

```bash
#!/usr/bin/env bash

VERSION="2.5.0"

sed "s/^APP_VERSION=.*/APP_VERSION=$VERSION/" .env
```

When inserting shell variables into sed expressions, ensure that special characters in the variable cannot unexpectedly alter the regular expression or replacement expression. For arbitrary user-provided values, use a safer scripting approach that escapes the required characters.

# 🗁 Common sed Options

| Option | Description |
|---|---|
| `-n` | Suppress automatic printing |
| `-e` | Add a sed command |
| `-f` | Read commands from a script file |
| `-i` | Edit files in place |
| `-i.bak` | Edit in place and create a backup on GNU sed |
| `-E` | Use extended regular expressions |
| `-r` | Use extended regular expressions in GNU sed; `-E` is preferred |
| `-s` | Treat input files separately in GNU sed |
| `-z` | Use NUL characters as line separators in GNU sed |
| `--debug` | Display debugging information in GNU sed |
| `--version` | Display version information in GNU sed |

Some options are GNU-specific and may not be available on BSD sed.

# 🗁 Common Mistakes

**Forgetting `-n` when printing selected lines**

Without `-n`, sed prints every line automatically. A `p` command may therefore print matching lines twice.

Use:

```bash
sed -n '/error/p' application.log
```

**Replacing only the first occurrence**

Default behavior:

```bash
sed 's/old/new/' file.txt
```

Replace all occurrences:

```bash
sed 's/old/new/g' file.txt
```

**Using the wrong in-place editing syntax**

GNU sed:

```bash
sed -i 's/old/new/g' file.txt
```

BSD sed:

```bash
sed -i '' 's/old/new/g' file.txt
```

**Forgetting to escape special characters**

When using `/` as a delimiter, paths containing `/` need escaping or an alternative delimiter.

**Assuming sed parses structured formats**

`sed` is a text-stream editor, not a full JSON, XML, or CSV parser. Use dedicated tools when structural correctness matters.

**Editing files without backups**

For important configuration files, create a backup or write transformed output to a separate file before replacing the original.

# 🗁 Practical Command Cheat Sheet

```bash
# Replace first occurrence on each line
sed 's/old/new/' file.txt

# Replace all occurrences
sed 's/old/new/g' file.txt

# Case-insensitive replacement (GNU sed)
sed 's/error/warning/Ig' file.txt

# Edit a file in place (GNU sed)
sed -i 's/old/new/g' file.txt

# Edit and create a backup (GNU sed)
sed -i.bak 's/old/new/g' file.txt

# Print the first line
sed -n '1p' file.txt

# Print lines 1 through 10
sed -n '1,10p' file.txt

# Print the last line
sed -n '$p' file.txt

# Delete the first line
sed '1d' file.txt

# Delete the last line
sed '$d' file.txt

# Delete empty lines
sed '/^$/d' file.txt

# Delete comment lines
sed '/^[[:space:]]*#/d' file.txt

# Insert text before the first line
sed '1i\
New heading' file.txt

# Append text after the first line
sed '1a\
Additional information' file.txt

# Replace an entire matching line
sed '/old_value/c\
new_value' file.txt

# Remove leading whitespace
sed 's/^[[:space:]]*//' file.txt

# Remove trailing whitespace
sed 's/[[:space:]]*$//' file.txt

# Print lines between two patterns
sed -n '/BEGIN/,/END/p' file.txt

# Replace a URL using an alternative delimiter
sed 's|http://example.com|https://example.com|g' file.txt

# Use extended regular expressions
sed -E 's/(error|warning)/MESSAGE/g' file.txt

# Read commands from a script
sed -f transformations.sed file.txt

# Write matching lines to another file
sed -n '/ERROR/w errors.txt' application.log
```

# 🗁 Official Documentation

* GNU sed manual: <https://www.gnu.org/software/sed/manual/sed.html>
* GNU sed project: <https://www.gnu.org/software/sed/>
* Linux manual page: <https://man7.org/linux/man-pages/man1/sed.1.html>
* POSIX sed specification: <https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html>
