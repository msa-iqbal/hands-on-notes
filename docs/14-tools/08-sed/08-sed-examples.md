# Sed Practical Examples

`sed` (Stream Editor) is a powerful command-line utility for processing and transforming text.

It is commonly used in:

* Linux system administration.
* Configuration file management.
* Log processing and analysis.
* Text cleanup and normalization.
* Shell scripting and automation.
* Batch file editing.
* Data extraction and transformation.
* Deployment and CI/CD workflows.

This document contains practical `sed` examples organized by common administrative and development tasks.

# 🗁 Sample Input Files

Create a sample text file for practicing the commands.

```bash
cat > employees.txt <<'EOF'
101,John Smith,IT,50000
102,Jane Doe,HR,45000
103,Michael Brown,Finance,60000
104,Sarah Wilson,IT,55000
105,David Miller,Marketing,48000
EOF
```

Create a sample application log:

```bash
cat > application.log <<'EOF'
2026-12-04 09:00:00 INFO Application started
2026-12-04 09:05:00 WARNING High memory usage
2026-12-04 09:10:00 ERROR Database connection failed
2026-12-04 09:15:00 INFO Database connection restored
2026-12-04 09:20:00 ERROR Authentication failed
EOF
```

Create a sample configuration file:

```bash
cat > app.conf <<'EOF'
# Application configuration
APP_NAME=MyApplication
APP_ENV=production
APP_PORT=8080
DEBUG=false
LOG_LEVEL=info
EOF
```

# 🗁 Basic Text Operations

**Display a file:**

```bash
sed -n 'p' employees.txt
```

**Print only the first line:**

```bash
sed -n '1p' employees.txt
```

**Print the first three lines:**

```bash
sed -n '1,3p' employees.txt
```

**Print the last line:**

```bash
sed -n '$p' employees.txt
```

**Print lines containing IT:**

```bash
sed -n '/IT/p' employees.txt
```

**Print lines containing either IT or HR:**

```bash
sed -n -E '/IT|HR/p' employees.txt
```

# 🗁 Search and Replace Examples

**Replace the first occurrence of a word on each line:**

```bash
echo "Linux is powerful Linux is flexible" |
sed 's/Linux/Ubuntu/'
```

Output:

```text
Ubuntu is powerful Linux is flexible
```

**Replace all occurrences:**

```bash
echo "Linux is powerful Linux is flexible" |
sed 's/Linux/Ubuntu/g'
```

Output:

```text
Ubuntu is powerful Ubuntu is flexible
```

**Case-insensitive replacement with GNU sed:**

```bash
printf 'Linux\nlinux\nLINUX\n' |
sed 's/linux/Ubuntu/Ig'
```

Output:

```text
Ubuntu
Ubuntu
Ubuntu
```

**Replace multiple words using ERE alternation:**

```bash
echo "Linux and Ubuntu are operating systems" |
sed -E 's/Linux|Ubuntu/Unix-like OS/g'
```

Output:

```text
Unix-like OS and Unix-like OS are operating systems
```

# 🗁 Text Cleanup Examples

**Remove leading spaces:**

```bash
echo "    Linux Administration" |
sed 's/^[[:space:]]*//'
```

Output:

```text
Linux Administration
```

**Remove trailing spaces:**

```bash
echo "Linux Administration    " |
sed 's/[[:space:]]*$//'
```

Output:

```text
Linux Administration
```

**Remove leading and trailing spaces:**

```bash
echo "    Linux Administration    " |
sed 's/^[[:space:]]*//; s/[[:space:]]*$//'
```

Output:

```text
Linux Administration
```

**Replace multiple spaces with one space:**

```bash
echo "Linux     System     Administration" |
sed -E 's/ +/ /g'
```

Output:

```text
Linux System Administration
```

**Remove empty lines:**

```bash
sed '/^$/d' file.txt
```

**Remove empty and whitespace-only lines:**

```bash
sed '/^[[:space:]]*$/d' file.txt
```

**Remove comment lines:**

```bash
sed '/^[[:space:]]*#/d' app.conf
```

**Remove inline comments beginning with whitespace followed by `#`:**

```bash
sed 's/[[:space:]]#.*$//' file.txt
```

This simple expression is suitable only when `#` has comment meaning in the input format and is not part of a quoted value.

# 🗁 Line Manipulation Examples

**Delete the first line:**

```bash
sed '1d' employees.txt
```

**Delete the last line:**

```bash
sed '$d' employees.txt
```

**Delete lines 2 through 4:**

```bash
sed '2,4d' employees.txt
```

**Delete multiple selected lines:**

```bash
sed '2d;4d' employees.txt
```

**Delete lines containing Finance:**

```bash
sed '/Finance/d' employees.txt
```

**Delete lines not containing IT:**

```bash
sed '/IT/!d' employees.txt
```

**Delete lines beginning with a comment marker:**

```bash
sed '/^[[:space:]]*#/d' app.conf
```

**Delete lines containing only digits:**

```bash
sed '/^[0-9][0-9]*$/d' file.txt
```

# 🗁 Insert and Append Examples

**Insert a line before the first line:**

```bash
sed '1i\Employee Database' employees.txt
```

**Insert a comment before every matching line:**

```bash
sed '/APP_ENV/i\
# Environment setting
' app.conf
```

**Append a line after the last line:**

```bash
sed '$a\End of employee records' employees.txt
```

**Append a message after lines containing ERROR:**

```bash
sed '/ERROR/a\
Please investigate this issue.
' application.log
```

**Insert a blank line before each matching section:**

```bash
sed '/^\[/{i\
}
' settings.ini
```

# 🗁 Configuration File Management

`sed` is useful for making simple changes to configuration files.

**Change application port:**

```bash
sed 's/^APP_PORT=.*/APP_PORT=9000/' app.conf
```

**Change environment:**

```bash
sed 's/^APP_ENV=.*/APP_ENV=development/' app.conf
```

**Enable debugging:**

```bash
sed 's/^DEBUG=.*/DEBUG=true/' app.conf
```

**Change log level:**

```bash
sed 's/^LOG_LEVEL=.*/LOG_LEVEL=debug/' app.conf
```

**Update multiple settings:**

```bash
sed -e 's/^APP_PORT=.*/APP_PORT=9000/' \
    -e 's/^DEBUG=.*/DEBUG=true/' \
    -e 's/^LOG_LEVEL=.*/LOG_LEVEL=debug/' \
    app.conf
```

These commands print the modified configuration to standard output. They do not modify the original file unless in-place editing is requested.

**Create a modified configuration file:**

```bash
sed 's/^APP_PORT=.*/APP_PORT=9000/' app.conf > app-new.conf
```

# 🗁 In-Place File Editing

The `-i` option modifies a file directly.

**GNU sed:**

```bash
sed -i 's/8080/9000/' app.conf
```

**Create a backup before editing:**

```bash
sed -i.bak 's/8080/9000/' app.conf
```

This creates `app.conf.bak`.

**macOS/BSD sed:**

```bash
sed -i '' 's/8080/9000/' app.conf
```

**Create a backup on macOS/BSD:**

```bash
sed -i '.bak' 's/8080/9000/' app.conf
```

Always check the output and preserve a backup before changing important configuration files.

# 🗁 Log File Processing

**Display only ERROR messages:**

```bash
sed -n '/ERROR/p' application.log
```

**Display WARNING and ERROR messages:**

```bash
sed -n -E '/WARNING|ERROR/p' application.log
```

**Remove timestamps:**

```bash
sed -E 's/^[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2} //' application.log
```

**Replace log levels with labels:**

```bash
sed -E 's/INFO/[INFORMATION]/g; s/WARNING/[WARN]/g; s/ERROR/[CRITICAL]/g' application.log
```

**Remove INFO messages:**

```bash
sed '/INFO/d' application.log
```

**Print an error and its following line:**

```bash
sed -n '/ERROR/{p;n;p;}' application.log
```

**Print an error and two lines of context after it:**

```bash
sed -n '/ERROR/{N;N;p;}' application.log
```

The last example assumes the matching line has two following lines available. `N` appends the next input line to the pattern space, separated by a newline.

# 🗁 CSV File Processing

`sed` can perform simple text transformations on CSV files.

However, it does not understand CSV quoting rules. Fields containing commas, escaped quotes, or embedded newlines require a CSV-aware tool.

**Replace department names:**

```bash
sed 's/,IT,/,Information Technology,/g' employees.txt
```

**Mask employee identifiers:**

```bash
sed -E 's/^[0-9]+/[ID]/' employees.txt
```

**Replace salary values:**

```bash
sed -E 's/,[0-9]+$/,[REDACTED]/' employees.txt
```

**Add a CSV header:**

```bash
sed '1i\ID,Name,Department,Salary' employees.txt
```

# 🗁 Extracting Text with Capturing Groups

**Extract employee names:**

```bash
sed -E 's/^[0-9]+,([^,]+),.*/\1/' employees.txt
```

Output:

```text
John Smith
Jane Doe
Michael Brown
Sarah Wilson
David Miller
```

**Extract department names:**

```bash
sed -E 's/^[^,]+,[^,]+,([^,]+),.*/\1/' employees.txt
```

Output:

```text
IT
HR
Finance
IT
Marketing
```

**Extract employee IDs:**

```bash
sed -E 's/^([0-9]+),.*/\1/' employees.txt
```

**Extract employee names and departments:**

```bash
sed -E 's/^[0-9]+,([^,]+),([^,]+),.*/Name: \1 | Department: \2/' employees.txt
```

# 🗁 Text Formatting

**Convert text to uppercase using GNU sed:**

```bash
echo "linux administration" |
sed 's/.*/\U&/'
```

**Convert text to lowercase using GNU sed:**

```bash
echo "LINUX ADMINISTRATION" |
sed 's/.*/\L&/'
```

**Capitalize the first character:**

```bash
echo "linux administration" |
sed 's/^./\u&/'
```

**Add line numbers:**

```bash
sed = file.txt |
sed 'N;s/\n/: /'
```

Example output:

```text
1: First line
2: Second line
3: Third line
```

The first `sed` command prints each line number on a separate line. The second joins each number with its corresponding input line.

# 🗁 File Path Processing

**Replace Windows path separators with Unix separators:**

```bash
echo 'C:\Users\Admin\Documents' |
sed 's|\\|/|g'
```

Output:

```text
C:/Users/Admin/Documents
```

**Extract a filename from a simple path:**

```bash
echo "/var/log/application.log" |
sed 's|.*/||'
```

Output:

```text
application.log
```

**Extract a directory path:**

```bash
echo "/var/log/application.log" |
sed 's|/[^/]*$||'
```

Output:

```text
/var/log
```

These examples assume a nonempty final filename component.

# 🗁 URL and HTML-Like Text Processing

**Replace an HTTP URL prefix:**

```bash
echo "http://example.com" |
sed 's|^http://|https://|'
```

Output:

```text
https://example.com
```

**Replace a domain:**

```bash
echo "https://example.com/page" |
sed 's|example\.com|example\.net|'
```

Output:

```text
https://example.net/page
```

**Remove simple HTML tags:**

```bash
echo '<h1>Linux Administration</h1>' |
sed 's/<[^>]*>//g'
```

Output:

```text
Linux Administration
```

This is suitable for simple examples, not reliable HTML parsing. HTML can contain nested structures, comments, scripts, quoted attributes, and other syntax that regular expressions do not fully parse.

# 🗁 Multiple Commands

Use semicolons or multiple `-e` options to execute multiple commands.

**Using semicolons:**

```bash
sed 's/Linux/Ubuntu/g; s/Server/Workstation/g' file.txt
```

**Using multiple expressions:**

```bash
sed -e 's/Linux/Ubuntu/g' \
    -e 's/Server/Workstation/g' \
    file.txt
```

**Use a script file:**

Create `cleanup.sed`:

```sed
s/Linux/Ubuntu/g
s/Server/Workstation/g
/^[[:space:]]*$/d
```

Run it:

```bash
sed -f cleanup.sed file.txt
```

A script file is useful when several transformations need to be reused.

# 🗁 Shell Script Automation

Create a script that cleans a text file.

```bash
#!/usr/bin/env bash

set -euo pipefail

INPUT_FILE="${1:?Usage: cleanup.sh input-file}"
OUTPUT_FILE="${2:-cleaned.txt}"

if [[ ! -f "$INPUT_FILE" ]]; then
    printf 'Error: File not found: %s\n' "$INPUT_FILE" >&2
    exit 1
fi

sed \
    -e 's/^[[:space:]]*//' \
    -e 's/[[:space:]]*$//' \
    -e '/^$/d' \
    "$INPUT_FILE" > "$OUTPUT_FILE"

printf 'Cleaned file saved to: %s\n' "$OUTPUT_FILE"
```

Save as `cleanup.sh`.

Make it executable:

```bash
chmod +x cleanup.sh
```

Run:

```bash
./cleanup.sh input.txt output.txt
```

# 🗁 Batch Processing Multiple Files

**Process several files and display results:**

```bash
for file in *.txt; do
    [[ -f "$file" ]] || continue
    echo "Processing: $file"
    sed 's/Linux/Ubuntu/g' "$file"
done
```

**Create modified copies:**

```bash
for file in *.txt; do
    [[ -f "$file" ]] || continue
    sed 's/Linux/Ubuntu/g' "$file" > "${file%.txt}.updated.txt"
done
```

**Modify multiple files in place with GNU sed:**

```bash
sed -i.bak 's/Linux/Ubuntu/g' *.txt
```

This creates a `.bak` backup for each modified file.

# 🗁 Deployment and CI/CD Examples

**Update an application version:**

```bash
sed -i.bak 's/^APP_VERSION=.*/APP_VERSION=2.0.0/' .env
```

**Change a deployment environment:**

```bash
sed 's/^APP_ENV=.*/APP_ENV=production/' .env > .env.production
```

**Update a service port in a simple configuration file:**

```bash
sed 's/^PORT=.*/PORT=8081/' service.conf
```

**Replace a placeholder in a deployment template:**

```bash
sed 's/{{APP_NAME}}/inventory-api/g' deployment.template.yml
```

**Replace a container image tag:**

```bash
sed 's|image: myapp:latest|image: myapp:2.0.0|' deployment.yml
```

These examples assume simple, predictable text formats. For complex YAML, JSON, or environment-specific deployment configuration, use format-aware tools or templating systems.

# 🗁 Using an Alternative Delimiter

The substitution command normally uses `/` as its delimiter.

Use another delimiter when working with paths or URLs.

**Using `|`:**

```bash
echo "/var/www/html" |
sed 's|/var/www|/srv/www|'
```

Output:

```text
/srv/www/html
```

**Using `#`:**

```bash
echo "https://example.com" |
sed 's#example.com#example.net#'
```

Output:

```text
https://example.net
```

**Using `@`:**

```bash
echo "APP_PATH=/opt/app" |
sed 's@/opt/app@/srv/application@'
```

Output:

```text
APP_PATH=/srv/application
```

# 🗁 Multiline Processing

By default, `sed` processes input one line at a time.

The `N` command appends the next input line to the pattern space, separated by a newline.

**Join two lines:**

```bash
printf 'Linux\nAdministration\n' |
sed 'N;s/\n/ /'
```

Output:

```text
Linux Administration
```

**Join all lines into one line using GNU sed:**

```bash
printf 'Linux\nUbuntu\nDebian\n' |
sed ':a;N;$!ba;s/\n/ /g'
```

Output:

```text
Linux Ubuntu Debian
```

This GNU-style loop accumulates the input in pattern space. It can consume substantial memory for large files.

**Replace a phrase spanning two lines:**

```bash
printf 'Linux System\nAdministration\n' |
sed ':a;N;$!ba;s/System\nAdministration/System Administration/'
```

Output:

```text
Linux System Administration
```

# 🗁 Debugging and Verification

**Display line numbers:**

```bash
sed -n '=' file.txt
```

**Display line numbers with content:**

```bash
sed -n '1,5{=;p;}' file.txt
```

**Show only lines that match a pattern:**

```bash
sed -n '/ERROR/p' application.log
```

**Preview a substitution without changing the file:**

```bash
sed 's/8080/9000/' app.conf
```

**Compare original and transformed output:**

```bash
diff -u app.conf <(sed 's/8080/9000/' app.conf)
```

Process substitution using `<(...)` is supported by Bash and some other shells, but not by POSIX `sh`.

# 🗁 Common Mistakes

**Forgetting the global flag**

```bash
sed 's/Linux/Ubuntu/' file.txt
```

Only the first occurrence on each line is replaced.

Use:

```bash
sed 's/Linux/Ubuntu/g' file.txt
```

**Using ERE syntax without `-E`**

Incorrect for default BRE:

```bash
sed 's/[0-9]+/X/g' file.txt
```

Correct:

```bash
sed -E 's/[0-9]+/X/g' file.txt
```

**Using the wrong delimiter**

When a pattern contains many slashes, an alternative delimiter can improve readability.

```bash
sed 's|/old/path|/new/path|g' file.txt
```

**Confusing standard output with in-place editing**

This command prints modified content:

```bash
sed 's/old/new/' file.txt
```

This command modifies the file using GNU sed:

```bash
sed -i 's/old/new/' file.txt
```

**Assuming sed understands structured formats**

`sed` processes text. It is not a full parser for JSON, XML, YAML, HTML, or CSV.

**Ignoring shell quoting**

Use single quotes around most `sed` expressions:

```bash
sed 's/old/new/g' file.txt
```

This prevents the shell from interpreting many characters before `sed` receives the expression.

# 🗁 Best Practices

* Preview transformations before editing files in place.
* Create backups for important configuration changes.
* Use single quotes around expressions unless shell expansion is intentionally required.
* Prefer `-E` for complex regular expressions.
* Use an alternative delimiter for paths and URLs.
* Use `-n` with `p` when selecting specific lines.
* Keep reusable transformations in `.sed` script files.
* Avoid parsing complex structured data with regular expressions.
* Test commands against representative input, including empty lines and unusual characters.
* Use explicit file checks and error handling in shell scripts.
* Be careful with multiline operations on large files.
* Use version control to review changes to application and system configuration files.

# 🗁 Practical Exercises

Create the following sample files and practice the commands.

**Exercise 1:** Replace every occurrence of `Linux` with `Ubuntu`.

**Exercise 2:** Remove all blank and whitespace-only lines.

**Exercise 3:** Remove leading and trailing whitespace from every line.

**Exercise 4:** Delete all lines beginning with `#`.

**Exercise 5:** Print only lines containing `ERROR` or `WARNING`.

**Exercise 6:** Extract employee names from `employees.txt`.

**Exercise 7:** Extract employee IDs from `employees.txt`.

**Exercise 8:** Replace all employee salary values with `[REDACTED]`.

**Exercise 9:** Change `APP_PORT=8080` to `APP_PORT=9000` in `app.conf`.

**Exercise 10:** Add a header to `employees.txt`.

**Exercise 11:** Remove timestamps from `application.log`.

**Exercise 12:** Replace an HTTP URL prefix with HTTPS.

**Exercise 13:** Convert all lowercase text to uppercase using GNU sed.

**Exercise 14:** Join consecutive lines into a single line.

**Exercise 15:** Create a reusable `.sed` script that removes blank lines, trims whitespace, and replaces `Linux` with `Ubuntu`.

# 🗁 Summary

`sed` is a versatile stream editor for automating text processing tasks.

The most frequently used operations include:

| Task | Command |
|---|---|
| Replace text | `sed 's/old/new/' file` |
| Replace globally | `sed 's/old/new/g' file` |
| Delete a line | `sed '2d' file` |
| Delete matching lines | `sed '/pattern/d' file` |
| Print matching lines | `sed -n '/pattern/p' file` |
| Print a line range | `sed -n '2,5p' file` |
| Insert text | `sed '2i\Text' file` |
| Append text | `sed '2a\Text' file` |
| Edit in place (GNU) | `sed -i 's/old/new/' file` |
| Use extended regex | `sed -E 's/regex/replacement/' file` |
| Run a script file | `sed -f script.sed file` |

With regular practice, `sed` becomes an essential tool for Linux administration, software development, log processing, and automation.
