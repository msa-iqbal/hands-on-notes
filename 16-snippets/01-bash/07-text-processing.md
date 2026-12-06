# Bash Text Processing

Text processing is a fundamental part of Bash scripting and Linux system administration. It involves searching, filtering, extracting, transforming, formatting, and analyzing textual data.

Bash provides built-in features for basic string manipulation, while external command-line utilities such as `grep`, `sed`, `awk`, `cut`, `tr`, `sort`, and `uniq` provide more advanced processing capabilities.

This document covers practical text-processing techniques for working with configuration files, application logs, CSV data, command output, and other text-based resources.

# 🗁 Understanding Standard Input and Output

Linux commands commonly interact through three standard streams.

| Stream | File Descriptor | Purpose |
|---|---:|---|
| Standard input (`stdin`) | `0` | Receives input |
| Standard output (`stdout`) | `1` | Produces normal output |
| Standard error (`stderr`) | `2` | Produces error messages |

By default, standard input comes from the terminal, while standard output and standard error are displayed in the terminal.

Example:

```bash
echo "Hello, Bash!"
```

Read input from the user:

```bash
read -r name
echo "Hello, $name"
```

Redirect standard output:

```bash
echo "Application started" > application.log
```

Redirect standard error:

```bash
command_that_does_not_exist 2> errors.log
```

Redirect both standard output and standard error:

```bash
some_command > output.log 2>&1
```

The Bash shorthand is:

```bash
some_command &> output.log
```

Append both output streams:

```bash
some_command >> output.log 2>&1
```

# 🗁 Understanding Pipes

A pipe (`|`) sends the standard output of one command to the standard input of another command.

```bash
command1 | command2
```

Example:

```bash
ls -lah | less
```

Count files in the current directory:

```bash
ls -1 | wc -l
```

Find error messages in a log:

```bash
cat application.log | grep "ERROR"
```

A more efficient approach avoids the unnecessary `cat` process:

```bash
grep "ERROR" application.log
```

Combine multiple commands:

```bash
grep "ERROR" application.log |
    sort |
    uniq -c |
    sort -nr
```

This pipeline:

1. Finds lines containing `ERROR`.
2. Sorts the matching lines.
3. Counts identical lines.
4. Sorts the counts in descending order.

# 🗁 Using grep

`grep` searches text using patterns and regular expressions.

Basic syntax:

```bash
grep [OPTIONS] PATTERN FILE
```

Search for a word:

```bash
grep "ERROR" application.log
```

Search without case sensitivity:

```bash
grep -i "error" application.log
```

Display matching line numbers:

```bash
grep -n "ERROR" application.log
```

Search recursively:

```bash
grep -r "database" ./config/
```

Search recursively while ignoring case:

```bash
grep -ri "database" ./config/
```

Display only matching filenames:

```bash
grep -rl "TODO" ./src/
```

Display the number of matching lines:

```bash
grep -c "ERROR" application.log
```

Display lines that do not match:

```bash
grep -v "DEBUG" application.log
```

Match complete words:

```bash
grep -w "failed" application.log
```

Match a pattern at the beginning of a line:

```bash
grep "^ERROR" application.log
```

Match a pattern at the end of a line:

```bash
grep "completed$" application.log
```

Display surrounding context:

```bash
grep -C 3 "ERROR" application.log
```

Display three lines before a match:

```bash
grep -B 3 "ERROR" application.log
```

Display three lines after a match:

```bash
grep -A 3 "ERROR" application.log
```

Use extended regular expressions:

```bash
grep -E "ERROR|WARNING" application.log
```

Search for multiple patterns:

```bash
grep -e "ERROR" -e "WARNING" application.log
```

Common options:

| Option | Description |
|---|---|
| `-i` | Ignore case |
| `-n` | Display line numbers |
| `-r` | Search recursively |
| `-R` | Search recursively, following symbolic links |
| `-v` | Invert matching |
| `-c` | Count matching lines |
| `-l` | Display matching filenames |
| `-L` | Display filenames without matches |
| `-w` | Match complete words |
| `-x` | Match complete lines |
| `-E` | Use extended regular expressions |
| `-F` | Treat patterns as fixed strings |
| `-o` | Display only matching portions |
| `-q` | Suppress normal output |
| `-A N` | Display N lines after a match |
| `-B N` | Display N lines before a match |
| `-C N` | Display N lines around a match |

# 🗁 Understanding Regular Expressions

Regular expressions describe patterns used to match text.

Common regular expression symbols:

| Symbol | Meaning |
|---|---|
| `.` | Any single character |
| `^` | Beginning of a line |
| `$` | End of a line |
| `*` | Zero or more repetitions |
| `+` | One or more repetitions in extended regex |
| `?` | Zero or one occurrence in extended regex |
| `[abc]` | Match any listed character |
| `[^abc]` | Match any character not listed |
| `[0-9]` | Match a digit |
| `[a-z]` | Match a lowercase letter |
| `[A-Z]` | Match an uppercase letter |
| `{n}` | Exactly n repetitions in extended regex |
| `{n,m}` | Between n and m repetitions in extended regex |
| `\|` | Alternation in basic regular expressions |
| `\` | Escape a special character |

Examples:

Match lines beginning with `ERROR`:

```bash
grep -E "^ERROR" application.log
```

Match lines ending with `success`:

```bash
grep -E "success$" application.log
```

Match lines containing a number:

```bash
grep -E "[0-9]+" application.log
```

Match IPv4-shaped sequences:

```bash
grep -E '([0-9]{1,3}\.){3}[0-9]{1,3}' application.log
```

This last expression checks the general textual shape of an IPv4 address. It does not validate that each octet is within the range 0–255.

Match email-like strings:

```bash
grep -E '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}' contacts.txt
```

This is a practical pattern, not a complete email-address validator.

# 🗁 Using sed

`sed` is a stream editor used to transform text.

Basic syntax:

```bash
sed [OPTIONS] 'EXPRESSION' FILE
```

Display file contents:

```bash
sed '' notes.txt
```

Replace the first occurrence on each line:

```bash
sed 's/old/new/' notes.txt
```

Replace all occurrences on each line:

```bash
sed 's/old/new/g' notes.txt
```

Ignore case during substitution:

```bash
sed 's/error/warning/gi' application.log
```

Display only matching lines:

```bash
sed -n '/ERROR/p' application.log
```

Delete lines containing a pattern:

```bash
sed '/DEBUG/d' application.log
```

Delete empty lines:

```bash
sed '/^$/d' notes.txt
```

Delete the first line:

```bash
sed '1d' notes.txt
```

Delete the last line:

```bash
sed '$d' notes.txt
```

Display a specific line:

```bash
sed -n '5p' notes.txt
```

Display a range of lines:

```bash
sed -n '5,10p' notes.txt
```

Replace text only on a specific line:

```bash
sed '3s/old/new/' notes.txt
```

Insert text before a line:

```bash
sed '2i\Inserted line' notes.txt
```

Append text after a line:

```bash
sed '2a\Appended line' notes.txt
```

Modify a file directly:

```bash
sed -i 's/localhost/127.0.0.1/g' configuration.conf
```

On macOS, in-place editing commonly requires an explicit backup-extension argument:

```bash
sed -i '' 's/localhost/127.0.0.1/g' configuration.conf
```

For important files, create a backup before performing in-place replacements.

GNU `sed` can create a backup automatically:

```bash
sed -i.bak 's/localhost/127.0.0.1/g' configuration.conf
```

Common operations:

| Expression | Description |
|---|---|
| `s/old/new/` | Replace first occurrence on each line |
| `s/old/new/g` | Replace all occurrences on each line |
| `s/old/new/gi` | Replace globally, ignoring case |
| `/pattern/p` | Print matching lines |
| `/pattern/d` | Delete matching lines |
| `1d` | Delete first line |
| `$d` | Delete last line |
| `5p` | Print line five |
| `5,10p` | Print lines five through ten |

# 🗁 Using awk

`awk` is a powerful text-processing language designed for working with structured, column-based data.

Basic syntax:

```bash
awk 'PATTERN { ACTION }' FILE
```

Display all lines:

```bash
awk '{ print }' employees.txt
```

Display the first column:

```bash
awk '{ print $1 }' employees.txt
```

Display the first and third columns:

```bash
awk '{ print $1, $3 }' employees.txt
```

Display the last column:

```bash
awk '{ print $NF }' employees.txt
```

Display line numbers:

```bash
awk '{ print NR, $0 }' employees.txt
```

Display lines containing a particular value:

```bash
awk '$3 == "Developer" { print $0 }' employees.txt
```

Display records where the second field is greater than 50000:

```bash
awk '$2 > 50000 { print $0 }' salaries.txt
```

Use a custom field separator:

```bash
awk -F, '{ print $1, $2 }' employees.csv
```

Display a header and selected columns:

```bash
awk -F, 'NR == 1 { print $1, $3 }' employees.csv
```

Display the second column for records after the header:

```bash
awk -F, 'NR > 1 { print $2 }' employees.csv
```

Calculate a total:

```bash
awk '{ total += $2 } END { print total }' salaries.txt
```

Calculate an average:

```bash
awk '{ total += $2; count++ }
END {
    if (count > 0) {
        print total / count
    }
}' salaries.txt
```

Use formatted output:

```bash
awk '{ printf "%-15s %10.2f\n", $1, $2 }' salaries.txt
```

Common built-in variables:

| Variable | Meaning |
|---|---|
| `$0` | Entire current record |
| `$1` | First field |
| `$2` | Second field |
| `$NF` | Last field |
| `NF` | Number of fields in current record |
| `NR` | Total record number |
| `FNR` | Record number in the current file |
| `FS` | Input field separator |
| `OFS` | Output field separator |
| `RS` | Input record separator |
| `ORS` | Output record separator |
| `FILENAME` | Current input filename |

Set the output separator:

```bash
awk 'BEGIN { OFS = " | " } { print $1, $2 }' employees.txt
```

# 🗁 Using cut

`cut` extracts selected characters, bytes, or fields from each line.

Extract the first field:

```bash
cut -d: -f1 /etc/passwd
```

Extract multiple fields:

```bash
cut -d: -f1,3 /etc/passwd
```

Extract a field range:

```bash
cut -d: -f1-3 /etc/passwd
```

Extract characters by position:

```bash
cut -c1-10 notes.txt
```

Extract characters from position five onward:

```bash
cut -c5- notes.txt
```

Extract a field from a CSV-like file:

```bash
cut -d, -f2 employees.csv
```

Common options:

| Option | Description |
|---|---|
| `-d` | Specify field delimiter |
| `-f` | Select fields |
| `-c` | Select character positions |
| `-b` | Select byte positions |
| `--complement` | Select everything except specified fields or positions |
| `--output-delimiter` | Specify output field delimiter |

Important: `cut` performs simple delimiter-based extraction. It does not correctly parse CSV files containing quoted fields with embedded commas or newlines.

# 🗁 Using tr

`tr` translates or deletes characters from standard input.

Convert lowercase letters to uppercase:

```bash
echo "hello bash" | tr 'a-z' 'A-Z'
```

Convert uppercase letters to lowercase:

```bash
echo "HELLO BASH" | tr 'A-Z' 'a-z'
```

Replace spaces with underscores:

```bash
echo "hello world" | tr ' ' '_'
```

Delete digits:

```bash
echo "User123" | tr -d '0-9'
```

Remove repeated spaces:

```bash
echo "hello     world" | tr -s ' '
```

Replace multiple whitespace characters with a single space:

```bash
echo "hello     world" | tr -s '[:space:]' ' '
```

Remove carriage return characters:

```bash
tr -d '\r' < windows-file.txt
```

Common options:

| Option | Description |
|---|---|
| `-d` | Delete specified characters |
| `-s` | Squeeze repeated characters |
| `-c` | Complement the character set |
| `-t` | Truncate the first character set to the length of the second |

# 🗁 Using sort

`sort` arranges lines in a particular order.

Sort alphabetically:

```bash
sort names.txt
```

Sort in reverse order:

```bash
sort -r names.txt
```

Sort numerically:

```bash
sort -n numbers.txt
```

Sort by human-readable numeric values:

```bash
sort -h file-sizes.txt
```

Sort by the second column:

```bash
sort -k2 employees.txt
```

Sort using a custom delimiter:

```bash
sort -t, -k2 employees.csv
```

Sort by modification time using another command:

```bash
find . -type f -printf '%T@ %p\n' | sort -n
```

Remove duplicate lines:

```bash
sort names.txt | uniq
```

Sort and remove duplicates:

```bash
sort -u names.txt
```

Common options:

| Option | Description |
|---|---|
| `-r` | Reverse sorting order |
| `-n` | Numeric sorting |
| `-h` | Human-readable numeric sorting |
| `-f` | Ignore case |
| `-u` | Remove duplicate lines |
| `-k` | Sort by a selected field |
| `-t` | Specify field delimiter |
| `-o` | Write output to a file |

# 🗁 Using uniq

`uniq` identifies or removes adjacent duplicate lines.

Display unique adjacent lines:

```bash
uniq names.txt
```

Count adjacent duplicate lines:

```bash
uniq -c names.txt
```

Display only duplicated lines:

```bash
uniq -d names.txt
```

Display only non-duplicated lines:

```bash
uniq -u names.txt
```

Ignore case:

```bash
uniq -i names.txt
```

Because `uniq` works on adjacent lines, sort the input first when duplicates may appear anywhere.

```bash
sort names.txt | uniq -c
```

Example input:

```text
apple
banana
apple
apple
orange
banana
```

Command:

```bash
sort names.txt | uniq -c
```

Example output:

```text
      3 apple
      2 banana
      1 orange
```

# 🗁 Using wc

`wc` counts lines, words, bytes, and characters.

Count lines:

```bash
wc -l notes.txt
```

Count words:

```bash
wc -w notes.txt
```

Count bytes:

```bash
wc -c notes.txt
```

Count characters:

```bash
wc -m notes.txt
```

Display all counts:

```bash
wc notes.txt
```

Count lines from command output:

```bash
grep "ERROR" application.log | wc -l
```

Count files in a directory safely:

```bash
find . -maxdepth 1 -type f -printf '.' | wc -c
```

Common options:

| Option | Description |
|---|---|
| `-l` | Count lines |
| `-w` | Count words |
| `-c` | Count bytes |
| `-m` | Count characters |
| `-L` | Display maximum line length |

# 🗁 Using paste

`paste` combines lines from multiple files.

Combine files side by side:

```bash
paste names.txt departments.txt
```

Use a comma delimiter:

```bash
paste -d, names.txt departments.txt
```

Combine lines into a single line:

```bash
paste -s names.txt
```

Use a custom delimiter:

```bash
paste -d '|' names.txt departments.txt
```

# 🗁 Using join

`join` combines lines from two sorted files based on a common field.

Example `employees.txt`:

```text
101 Iqbal
102 Rahim
103 Karim
```

Example `departments.txt`:

```text
101 Engineering
102 Support
103 Finance
```

Join the files:

```bash
join employees.txt departments.txt
```

Output:

```text
101 Iqbal Engineering
102 Rahim Support
103 Karim Finance
```

Specify a field separator:

```bash
join -t, employees.csv departments.csv
```

Important: Both input files must be sorted according to the join field unless the appropriate sorting behavior is explicitly configured.

# 🗁 Using rev

`rev` reverses the characters in each line.

```bash
echo "Bash Scripting" | rev
```

Output:

```text
gnitpircS hsaB
```

Reverse every line in a file:

```bash
rev names.txt
```

# 🗁 Using column

`column` formats text into aligned columns.

Display a delimiter-separated file as a table:

```bash
column -t -s, employees.csv
```

Use a custom delimiter:

```bash
column -t -s '|' data.txt
```

Example input:

```text
Name,Department,Salary
Iqbal,Engineering,50000
Rahim,Support,42000
Karim,Finance,47000
```

Example output:

```text
Name   Department  Salary
Iqbal  Engineering 50000
Rahim  Support     42000
Karim  Finance     47000
```

`column` formats delimited text; it is not a full CSV parser.

# 🗁 Using tee

`tee` reads standard input and writes it to both standard output and one or more files.

Save command output while displaying it:

```bash
ls -lah | tee directory-list.txt
```

Append instead of replacing:

```bash
date | tee -a activity.log
```

Save output from a pipeline:

```bash
grep "ERROR" application.log |
    tee errors.txt |
    wc -l
```

Write to a file requiring elevated privileges:

```bash
echo "Configuration entry" | sudo tee -a /etc/example.conf
```

This works because `sudo` applies to `tee`, which performs the file write.

# 🗁 Using xargs for Text Processing

`xargs` converts input into command-line arguments.

Search multiple files:

```bash
find ./logs -type f -name "*.log" -print0 |
    xargs -0 -r grep -n "ERROR"
```

Count lines in multiple files:

```bash
find ./logs -type f -name "*.log" -print0 |
    xargs -0 -r wc -l
```

Process files one at a time:

```bash
find . -type f -name "*.txt" -print0 |
    xargs -0 -r -n 1 basename
```

The `-0` option is important when filenames may contain spaces, quotes, or newlines.

# 🗁 Bash String Manipulation

Bash supports string operations through parameter expansion.

Define a string:

```bash
text="Hands-on Bash Scripting"
```

Get its length:

```bash
echo "${#text}"
```

Extract a substring:

```bash
echo "${text:0:8}"
```

Extract from a specific position:

```bash
echo "${text:10}"
```

Replace the first occurrence:

```bash
echo "${text/Bash/Shell}"
```

Replace all occurrences:

```bash
text="apple banana apple"

echo "${text//apple/orange}"
```

Remove a prefix pattern:

```bash
filename="report.txt"

echo "${filename#*.}"
```

Remove a suffix pattern:

```bash
filename="report.txt"

echo "${filename%.*}"
```

Convert a string to lowercase:

```bash
name="MUHAMMAD IQBAL"

echo "${name,,}"
```

Convert a string to uppercase:

```bash
name="muhammad iqbal"

echo "${name^^}"
```

Capitalize the first character:

```bash
name="muhammad iqbal"

echo "${name^}"
```

These case-conversion operators are available in Bash 4 and later.

# 🗁 String Trimming

Bash parameter expansion can remove leading or trailing characters matching a pattern.

Remove leading whitespace using `sed`:

```bash
text="   Hello Bash   "

trimmed=$(printf '%s\n' "$text" | sed 's/^[[:space:]]*//')
```

Remove trailing whitespace:

```bash
trimmed=$(printf '%s\n' "$text" | sed 's/[[:space:]]*$//')
```

Remove both leading and trailing whitespace:

```bash
trimmed=$(printf '%s\n' "$text" |
    sed 's/^[[:space:]]*//; s/[[:space:]]*$//')
```

Reusable trimming function:

```bash
trim() {
    local value="$1"

    value="${value#"${value%%[![:space:]]*}"}"
    value="${value%"${value##*[![:space:]]}"}"

    printf '%s' "$value"
}

result=$(trim "   Hello Bash   ")

echo "$result"
```

This function handles leading and trailing whitespace using Bash parameter expansion.

# 🗁 Using printf for Formatted Text

`printf` provides controlled formatting for strings and numeric values.

Basic example:

```bash
printf 'Hello, %s!\n' "Iqbal"
```

Format multiple values:

```bash
printf 'Name: %s\nAge: %d\nSalary: %.2f\n' \
    "Iqbal" 30 50000.50
```

Align columns:

```bash
printf '%-15s %10s\n' "Name" "Salary"
printf '%-15s %10.2f\n' "Iqbal" 50000
printf '%-15s %10.2f\n' "Rahim" 42000
```

Common format specifiers:

| Specifier | Description |
|---|---|
| `%s` | String |
| `%d` | Decimal integer |
| `%f` | Floating-point number |
| `%.2f` | Floating-point number with two decimal places |
| `%x` | Hexadecimal integer |
| `%o` | Octal integer |
| `%c` | Character |
| `%%` | Literal percent sign |
| `\n` | Newline |
| `\t` | Tab |

# 🗁 Processing CSV Data

For simple CSV files without quoted fields containing embedded delimiters, tools such as `cut` and `awk` are useful.

Example `employees.csv`:

```text
id,name,department,salary
101,Iqbal,Engineering,50000
102,Rahim,Support,42000
103,Karim,Finance,47000
```

Extract employee names:

```bash
cut -d, -f2 employees.csv
```

Extract employee names and salaries:

```bash
awk -F, 'NR > 1 { print $2, $4 }' employees.csv
```

Display employees with salaries greater than 45000:

```bash
awk -F, 'NR > 1 && $4 > 45000 { print $2, $4 }' employees.csv
```

Calculate the total salary:

```bash
awk -F, 'NR > 1 { total += $4 }
END { print "Total salary:", total }' employees.csv
```

Sort employees by salary numerically:

```bash
(head -n 1 employees.csv && tail -n +2 employees.csv | sort -t, -k4,4n)
```

For complex CSV files containing quoted commas, escaped quotes, or multiline fields, use a dedicated CSV parser such as Python's `csv` module rather than `cut` or simple `awk` expressions.

# 🗁 Processing JSON Data

Bash does not provide a native JSON parser.

Use `jq` to process JSON reliably.

Example `users.json`:

```json
{
  "users": [
    {
      "name": "Iqbal",
      "role": "Developer",
      "active": true
    },
    {
      "name": "Rahim",
      "role": "Administrator",
      "active": false
    }
  ]
}
```

Display the complete JSON:

```bash
jq '.' users.json
```

Extract user names:

```bash
jq -r '.users[].name' users.json
```

Extract active users:

```bash
jq -r '.users[] | select(.active == true) | .name' users.json
```

Extract names and roles:

```bash
jq -r '.users[] | "\(.name) - \(.role)"' users.json
```

Count users:

```bash
jq '.users | length' users.json
```

Validate JSON syntax:

```bash
jq empty users.json
```

# 🗁 Processing Log Files

Log processing is a common Bash automation task.

Example `application.log`:

```text
2026-12-01 09:00:00 INFO Application started
2026-12-01 09:05:00 WARNING Disk usage is high
2026-12-01 09:10:00 ERROR Database connection failed
2026-12-01 09:15:00 INFO Database connection restored
2026-12-01 09:20:00 ERROR Request timeout
```

Find all errors:

```bash
grep "ERROR" application.log
```

Count errors:

```bash
grep -c "ERROR" application.log
```

Extract error messages:

```bash
grep "ERROR" application.log | sed 's/.*ERROR //'
```

Count log entries by severity:

```bash
awk '{ count[$3]++ }
END {
    for (level in count) {
        printf "%-10s %d\n", level, count[level]
    }
}' application.log
```

Display errors and warnings:

```bash
grep -E "ERROR|WARNING" application.log
```

Follow logs in real time:

```bash
tail -f application.log
```

# 🗁 Practical Example: Log Summary Script

The following script summarizes the number of log entries by severity.

```bash
#!/usr/bin/env bash

set -euo pipefail

log_file="${1:-application.log}"

if [[ ! -f "$log_file" ]]; then
    echo "Error: Log file not found: $log_file" >&2
    exit 1
fi

echo "Log Summary"
echo "File: $log_file"
echo

awk '
{
    level = $3
    count[level]++
    total++
}
END {
    printf "Total entries: %d\n\n", total

    for (level in count) {
        printf "%-12s %d\n", level, count[level]
    }
}
' "$log_file"
```

Usage:

```bash
./log-summary.sh application.log
```

The script assumes the third whitespace-separated field contains the log severity.

# 🗁 Practical Example: Search and Extract Error Messages

This script extracts error entries into a separate file.

```bash
#!/usr/bin/env bash

set -euo pipefail

input_file="${1:-}"
output_file="${2:-errors.txt}"

if [[ -z "$input_file" || ! -f "$input_file" ]]; then
    echo "Usage: $0 <input-log> [output-file]" >&2
    exit 1
fi

grep -i "ERROR" "$input_file" > "$output_file" || {
    status=$?

    if [[ "$status" -eq 1 ]]; then
        : > "$output_file"
        echo "No errors found."
        exit 0
    fi

    echo "Error while searching the log file." >&2
    exit "$status"
}

echo "Error entries saved to: $output_file"
```

The script distinguishes between no matching lines and an actual `grep` execution failure.

# 🗁 Practical Example: Replace Configuration Values

This script updates a configuration value in a file.

```bash
#!/usr/bin/env bash

set -euo pipefail

config_file="${1:-}"
old_value="${2:-}"
new_value="${3:-}"

if [[ -z "$config_file" || -z "$old_value" ]]; then
    echo "Usage: $0 <config-file> <old-value> <new-value>" >&2
    exit 1
fi

if [[ ! -f "$config_file" ]]; then
    echo "Error: Configuration file not found." >&2
    exit 1
fi

if [[ -z "$new_value" ]]; then
    echo "Error: New value cannot be empty." >&2
    exit 1
fi

if [[ "$old_value" == "$new_value" ]]; then
    echo "Old and new values are identical."
    exit 0
fi

if grep -Fq -- "$old_value" "$config_file"; then
    sed -i.bak "s|$old_value|$new_value|g" "$config_file"
    echo "Configuration updated."
else
    echo "The old value was not found."
fi
```

This example uses a simple substitution pattern. Values containing regular-expression metacharacters or the selected delimiter require proper escaping. For structured configuration formats, use a format-aware parser when possible.

# 🗁 Practical Example: Extract Unique IP Addresses

The following script extracts IPv4-shaped addresses from a log file and displays unique values.

```bash
#!/usr/bin/env bash

set -euo pipefail

log_file="${1:-}"

if [[ -z "$log_file" || ! -f "$log_file" ]]; then
    echo "Usage: $0 <log-file>" >&2
    exit 1
fi

grep -Eo '([0-9]{1,3}\.){3}[0-9]{1,3}' "$log_file" |
    sort -u
```

This extracts address-shaped strings, but does not verify whether each address is a valid IPv4 address.

# 🗁 Practical Example: Generate a CSV Report

Use `printf` and `awk` to generate a simple report.

```bash
#!/usr/bin/env bash

set -euo pipefail

input_file="${1:-employees.txt}"
output_file="${2:-report.csv}"

if [[ ! -f "$input_file" ]]; then
    echo "Error: Input file not found." >&2
    exit 1
fi

{
    printf 'Name,Department,Salary\n'

    awk '{
        printf "%s,%s,%s\n", $1, $2, $3
    }' "$input_file"
} > "$output_file"

echo "Report generated: $output_file"
```

This example assumes input fields contain no embedded commas or other CSV-special characters. Use a proper CSV library for general-purpose CSV generation.

# 🗁 Common Text Processing Mistakes

**Using cat unnecessarily in pipelines**

Avoid:

```bash
cat application.log | grep "ERROR"
```

Prefer:

```bash
grep "ERROR" application.log
```

**Forgetting that grep returns a status code**

`grep` returns:

| Exit code | Meaning |
|---|---|
| `0` | At least one match was found |
| `1` | No match was found |
| `2` | An error occurred |

Example:

```bash
if grep -q "ERROR" application.log; then
    echo "Errors found"
else
    echo "No errors found or grep failed"
fi
```

When distinguishing no matches from actual errors is important:

```bash
if grep -q "ERROR" application.log; then
    echo "Errors found"
else
    status=$?

    if [[ "$status" -eq 1 ]]; then
        echo "No errors found"
    else
        echo "Search failed" >&2
        exit "$status"
    fi
fi
```

**Assuming cut can parse every CSV file**

`cut -d,` cannot correctly handle quoted commas or multiline CSV fields. Use a CSV-aware parser for complex data.

**Forgetting that uniq only processes adjacent duplicates**

Incorrect for unsorted input:

```bash
uniq names.txt
```

Correct when global duplicate detection is needed:

```bash
sort names.txt | uniq
```

**Using sed expressions without understanding regular expressions**

The characters `.`, `*`, `[`, and `^` have special meanings in regular expressions. Escape them when literal matching is required.

**Ignoring filenames containing spaces**

Use quoted variables and null-delimited input.

```bash
find . -type f -print0 |
    while IFS= read -r -d '' file; do
        printf '%s\n' "$file"
    done
```

**Ignoring standard error**

A pipeline normally passes standard output, not standard error. Redirect error streams explicitly when they must be captured or processed.

**Assuming command output is always successful**

Check exit codes when processing important files or generating reports. A pipeline's exit status normally reflects its final command; use `set -o pipefail` when failures in earlier pipeline commands must also be detected.

# 🗁 Best Practices

* Use `grep` for searching and filtering text.
* Use `sed` for stream editing and straightforward substitutions.
* Use `awk` for field-based processing, calculations, and structured reports.
* Use `cut` for simple delimiter-based field extraction.
* Use `tr` for character translation, deletion, and squeezing.
* Use `sort` and `uniq` together for reliable duplicate counting.
* Use `wc` for line, word, byte, and character counts.
* Use `printf` instead of relying on inconsistent `echo` behavior when formatting matters.
* Quote variables containing text or file paths.
* Use null-delimited processing for arbitrary filenames.
* Use `jq` for JSON rather than attempting to parse it with regular expressions.
* Use a dedicated CSV parser for complex CSV data.
* Redirect standard error separately when necessary.
* Check exit codes when command failures matter.
* Enable `set -o pipefail` in scripts that depend on successful pipelines.
* Avoid unnecessary processes in pipelines.
* Test text transformations on sample data before modifying production files.
* Preserve backups when performing in-place modifications to important files.

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Search text | `grep "pattern" file.txt` |
| Case-insensitive search | `grep -i "pattern" file.txt` |
| Search recursively | `grep -r "pattern" directory/` |
| Show matching line numbers | `grep -n "pattern" file.txt` |
| Count matching lines | `grep -c "pattern" file.txt` |
| Replace text | `sed 's/old/new/g' file.txt` |
| Delete matching lines | `sed '/pattern/d' file.txt` |
| Print selected lines | `sed -n '5,10p' file.txt` |
| Print first column | `awk '{print $1}' file.txt` |
| Use custom delimiter | `awk -F, '{print $1}' file.csv` |
| Extract fields | `cut -d, -f1,2 file.csv` |
| Convert lowercase to uppercase | `tr 'a-z' 'A-Z'` |
| Delete characters | `tr -d '0-9'` |
| Sort lines | `sort file.txt` |
| Sort numerically | `sort -n numbers.txt` |
| Remove duplicates | `sort -u file.txt` |
| Count duplicates | `sort file.txt \| uniq -c` |
| Count lines | `wc -l file.txt` |
| Combine files side by side | `paste file1.txt file2.txt` |
| Join sorted files | `join file1.txt file2.txt` |
| Reverse lines | `rev file.txt` |
| Format columns | `column -t file.txt` |
| Display and save output | `command \| tee output.txt` |
| Parse JSON | `jq '.' file.json` |
| Extract filename | `basename /path/file.txt` |
| Extract directory | `dirname /path/file.txt` |
| Format output | `printf '%s\n' "text"` |

# 🗁 Related Topics

* [Bash Variables](./01-variables.md)
* [Bash Conditions](./02-conditions.md)
* [Bash Loops](./03-loops.md)
* [Bash Functions](./04-functions.md)
* [Bash Arrays](./05-arrays.md)
* [Bash Files and Directories](./06-files-and-directories.md)
* [Bash Processes](./08-processes.md)
