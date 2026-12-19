# awk Commands

`awk` is a powerful command-line text-processing language designed for working with structured text, records, and fields.

It is particularly useful for:

* Extracting columns from text files.
* Processing CSV-like data.
* Filtering records based on conditions.
* Performing calculations on numeric fields.
* Generating reports and summaries.
* Processing application and server logs.
* Transforming structured text.
* Automating data-processing tasks in shell scripts.

Unlike simple text-search tools, `awk` can interpret each input line as a record containing multiple fields.

# 🗁 Basic Syntax

```bash
awk [OPTIONS] 'PATTERN { ACTION }' FILE
```

General structure:

```awk
pattern {
    action
}
```

* `pattern`: Determines which records should be processed.
* `action`: Specifies what should happen to matching records.
* `FILE`: Input file or standard input.

Example:

```bash
awk '{ print $1 }' users.txt
```

This prints the first field from every line.

# 🗁 Installation

`awk` is available by default on most Linux distributions and macOS systems.

Check the installed version:

```bash
awk --version
```

Some implementations, particularly BSD awk, do not support `--version`.

On Debian or Ubuntu, install GNU awk:

```bash
sudo apt update
sudo apt install gawk
```

On Fedora:

```bash
sudo dnf install gawk
```

On Arch Linux:

```bash
sudo pacman -S gawk
```

On macOS, GNU awk can be installed using Homebrew:

```bash
brew install gawk
```

The system may provide BSD awk separately. GNU awk is generally available as `gawk`.

# 🗁 Understanding Records and Fields

By default, awk processes input line by line.

Each line is called a **record**.

Each record is divided into **fields**, separated by whitespace by default.

Example `users.txt`:

```text
101 Alice Developer
102 Bob Designer
103 Charlie Administrator
```

Field representation:

| Variable | Meaning |
|---|---|
| `$0` | Entire current record |
| `$1` | First field |
| `$2` | Second field |
| `$3` | Third field |
| `NF` | Number of fields in current record |
| `NR` | Total record number processed |
| `FNR` | Record number within the current file |

Print the entire record:

```bash
awk '{ print $0 }' users.txt
```

Print the first field:

```bash
awk '{ print $1 }' users.txt
```

Print the second field:

```bash
awk '{ print $2 }' users.txt
```

Print the first and third fields:

```bash
awk '{ print $1, $3 }' users.txt
```

# 🗁 Printing Fields

Use `print` to display selected fields.

Print a single field:

```bash
awk '{ print $1 }' users.txt
```

Print multiple fields:

```bash
awk '{ print $1, $2, $3 }' users.txt
```

Print the entire record:

```bash
awk '{ print $0 }' users.txt
```

Print a custom message:

```bash
awk '{ print "User:", $2 }' users.txt
```

Print fields with a custom separator:

```bash
awk '{ print $1 " - " $2 }' users.txt
```

Print the last field:

```bash
awk '{ print $NF }' users.txt
```

Print the first and last fields:

```bash
awk '{ print $1, $NF }' users.txt
```

# 🗁 Field Separators

By default, awk treats runs of whitespace as field separators.

Use `-F` to specify a custom input field separator.

Process a colon-separated file:

```bash
awk -F: '{ print $1, $3 }' /etc/passwd
```

Process a comma-separated file:

```bash
awk -F, '{ print $1, $2 }' users.csv
```

Process a pipe-separated file:

```bash
awk -F'|' '{ print $1, $3 }' data.txt
```

Use a regular expression as a field separator:

```bash
awk -F'[,;:]' '{ print $1, $2 }' data.txt
```

This splits fields using commas, semicolons, or colons.

# 🗁 Output Field Separators

Use `OFS` to control the separator between output fields.

```bash
awk 'BEGIN { OFS=" - " } { print $1, $2 }' users.txt
```

Output:

```text
101 - Alice
102 - Bob
103 - Charlie
```

Change the output separator to a comma:

```bash
awk 'BEGIN { OFS="," } { print $1, $2, $3 }' users.txt
```

Use `ORS` to control the output record separator.

```bash
awk 'BEGIN { ORS="\n---\n" } { print $0 }' users.txt
```

This adds a separator after each printed record.

# 🗁 Built-in Variables

awk provides built-in variables for accessing information about records and fields.

| Variable | Description |
|---|---|
| `$0` | Entire current record |
| `$1`, `$2`, ... | Individual fields |
| `NF` | Number of fields in current record |
| `NR` | Total number of records processed |
| `FNR` | Record number in the current input file |
| `FS` | Input field separator |
| `OFS` | Output field separator |
| `RS` | Input record separator |
| `ORS` | Output record separator |
| `FILENAME` | Name of the current input file |
| `ARGC` | Number of command-line arguments |
| `ARGV` | Array containing command-line arguments |
| `SUBSEP` | Subscript separator for multidimensional array keys |

Display line numbers:

```bash
awk '{ print NR, $0 }' file.txt
```

Display filename and record number:

```bash
awk '{ print FILENAME, NR, $0 }' file.txt
```

Display the number of fields:

```bash
awk '{ print NF }' file.txt
```

Display the last field and its field count:

```bash
awk '{ print $NF, NF }' file.txt
```

# 🗁 BEGIN and END Blocks

`BEGIN` executes before awk processes input records.

`END` executes after all input records have been processed.

Basic structure:

```awk
BEGIN {
    # Initialization
}

{
    # Process each record
}

END {
    # Final processing
}
```

Example:

```bash
awk '
BEGIN {
    print "User List"
    print "----------"
}

{
    print $2
}

END {
    print "Processing completed"
}
' users.txt
```

Use `BEGIN` to configure field separators:

```bash
awk 'BEGIN { FS=":"; OFS=" | " } { print $1, $3 }' /etc/passwd
```

Use `END` to display a summary:

```bash
awk '
{
    count++
}

END {
    print "Total records:", count
}
' users.txt
```

# 🗁 Pattern Matching

awk can process only records matching a specified pattern.

Find lines containing `error`:

```bash
awk '/error/ { print }' application.log
```

Case-sensitive matching is the default.

Find lines containing `ERROR`:

```bash
awk '/ERROR/ { print }' application.log
```

Match lines containing either `ERROR` or `WARNING`:

```bash
awk '/ERROR|WARNING/ { print }' application.log
```

Use a case-insensitive regular expression with GNU awk:

```bash
gawk 'BEGIN { IGNORECASE=1 } /error/ { print }' application.log
```

Match records beginning with a specific word:

```bash
awk '/^ERROR/ { print }' application.log
```

Match records ending with a specific word:

```bash
awk '/success$/ { print }' application.log
```

# 🗁 Conditional Statements

Use conditions to select records based on field values.

General syntax:

```awk
awk 'condition { action }' file.txt
```

Select records where the first field equals `101`:

```bash
awk '$1 == 101 { print }' users.txt
```

Select records where the third field is `Administrator`:

```bash
awk '$3 == "Administrator" { print }' users.txt
```

Select records where the second field is not `Alice`:

```bash
awk '$2 != "Alice" { print }' users.txt
```

Select records where the first field is greater than `100`:

```bash
awk '$1 > 100 { print }' users.txt
```

Select records where the first field is between 100 and 200:

```bash
awk '$1 >= 100 && $1 <= 200 { print }' users.txt
```

Select records using logical OR:

```bash
awk '$3 == "Developer" || $3 == "Administrator" { print }' users.txt
```

# 🗁 Comparison Operators

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `!` | Logical NOT |
| `~` | Matches regular expression |
| `!~` | Does not match regular expression |

Examples:

```bash
awk '$2 >= 50 { print }' data.txt
awk '$2 != 0 { print }' data.txt
awk '$3 ~ /^Dev/ { print }' users.txt
awk '$3 !~ /Guest/ { print }' users.txt
```

# 🗁 Arithmetic Operations

awk supports common arithmetic operations.

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulus |
| `++` | Increment |
| `--` | Decrement |
| `^` | Exponentiation in awk |

Example `sales.txt`:

```text
Product-A 100 5
Product-B 200 3
Product-C 150 4
```

Calculate total price for each product:

```bash
awk '{ print $1, $2 * $3 }' sales.txt
```

Calculate a discounted price:

```bash
awk '{ print $1, $2 * 0.90 }' sales.txt
```

Calculate the sum of the second field:

```bash
awk '
{
    total += $2
}

END {
    print "Total:", total
}
' sales.txt
```

Calculate an average:

```bash
awk '
{
    total += $2
    count++
}

END {
    if (count > 0) {
        print "Average:", total / count
    }
}
' sales.txt
```

# 🗁 Formatting Output

Use `printf` to format output.

```bash
awk '{ printf "%-10s %10s\n", $1, $2 }' users.txt
```

Common format specifiers:

| Specifier | Meaning |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` | Floating-point number |
| `%.2f` | Floating-point number with two decimal places |
| `%10s` | String in a field width of 10 |
| `%-10s` | Left-aligned string in a field width of 10 |
| `%10d` | Integer in a field width of 10 |
| `\n` | Newline |
| `\t` | Tab |

Example:

```bash
awk '
BEGIN {
    printf "%-15s %-10s\n", "NAME", "SCORE"
    printf "%-15s %-10s\n", "---------------", "----------"
}

{
    printf "%-15s %-10.2f\n", $1, $2
}
' scores.txt
```

# 🗁 Counting Records

Count the total number of records:

```bash
awk 'END { print NR }' file.txt
```

Count records matching a pattern:

```bash
awk '/error/ { count++ } END { print count }' application.log
```

Count records with more than three fields:

```bash
awk 'NF > 3 { count++ } END { print count }' file.txt
```

Count records that are not empty:

```bash
awk 'NF > 0 { count++ } END { print count }' file.txt
```

# 🗁 Summation and Statistics

Calculate the total of a numeric column:

```bash
awk '{ total += $2 } END { print total }' sales.txt
```

Calculate the average:

```bash
awk '{ total += $2; count++ } END { if (count) print total/count }' sales.txt
```

Find the maximum value:

```bash
awk '
NR == 1 || $2 > max {
    max = $2
}

END {
    print "Maximum:", max
}
' scores.txt
```

Find the minimum value:

```bash
awk '
NR == 1 || $2 < min {
    min = $2
}

END {
    print "Minimum:", min
}
' scores.txt
```

Calculate the number of records with a score above 80:

```bash
awk '$2 > 80 { count++ } END { print count+0 }' scores.txt
```

# 🗁 Working with Arrays

awk supports associative arrays that use strings or numbers as keys.

Count occurrences of each value in the first field:

```bash
awk '
{
    count[$1]++
}

END {
    for (item in count) {
        print item, count[item]
    }
}
' users.txt
```

Calculate totals by category:

Example `sales.txt`:

```text
Electronics 100
Clothing 50
Electronics 200
Food 75
Clothing 125
```

Command:

```bash
awk '
{
    total[$1] += $2
}

END {
    for (category in total) {
        print category, total[category]
    }
}
' sales.txt
```

The iteration order of associative arrays is not guaranteed. Sort output when a predictable order is required.

# 🗁 Sorting awk Output

Use `sort` with awk to sort extracted data.

Sort names:

```bash
awk '{ print $2 }' users.txt | sort
```

Sort numeric values:

```bash
awk '{ print $2 }' scores.txt | sort -n
```

Sort numeric values in descending order:

```bash
awk '{ print $2 }' scores.txt | sort -nr
```

Sort aggregated category totals:

```bash
awk '{ total[$1] += $2 } END { for (item in total) print item, total[item] }' sales.txt | sort
```

# 🗁 Modifying Fields

awk allows field values to be changed before printing.

Replace the second field:

```bash
awk '{$2 = "Updated"; print}' users.txt
```

Convert the first field to uppercase:

```bash
awk '{ $1 = toupper($1); print }' users.txt
```

Convert the second field to lowercase:

```bash
awk '{ $2 = tolower($2); print }' users.txt
```

Remove the last field:

```bash
awk '{$NF = ""; print}' users.txt
```

Reconstruct a record using a new output separator:

```bash
awk 'BEGIN { OFS="," } { $2 = "Updated"; print $1, $2, $3 }' users.txt
```

When a field is assigned a new value, awk rebuilds the record when `$0` is subsequently evaluated.

# 🗁 String Functions

awk provides built-in string functions.

| Function | Description |
|---|---|
| `length(string)` | Returns string length |
| `tolower(string)` | Converts text to lowercase |
| `toupper(string)` | Converts text to uppercase |
| `substr(string, start, length)` | Extracts a substring |
| `index(string, search)` | Returns the position of a substring |
| `split(string, array, separator)` | Splits a string into an array |
| `sub(regex, replacement, target)` | Replaces the first matching occurrence |
| `gsub(regex, replacement, target)` | Replaces all matching occurrences |
| `sprintf(format, values...)` | Returns formatted text |

Examples:

Get string length:

```bash
awk '{ print length($0) }' file.txt
```

Convert text to uppercase:

```bash
awk '{ print toupper($0) }' file.txt
```

Convert text to lowercase:

```bash
awk '{ print tolower($0) }' file.txt
```

Extract the first five characters:

```bash
awk '{ print substr($0, 1, 5) }' file.txt
```

Find the position of a word:

```bash
awk '{ print index($0, "error") }' application.log
```

Replace text:

```bash
awk '{ gsub(/old/, "new"); print }' file.txt
```

# 🗁 Splitting Strings

Use `split()` to divide a string into an array.

```bash
awk '
{
    split($0, parts, ",")
    print parts[1], parts[2]
}
' data.txt
```

Example input:

```text
Alice,Developer,100
Bob,Designer,200
```

Output:

```text
Alice Developer
Bob Designer
```

The third argument defines the separator. It can be a regular expression.

# 🗁 Processing CSV Files

For simple CSV files without quoted fields or embedded commas:

```bash
awk -F, '{ print $1, $2 }' users.csv
```

Print selected columns:

```bash
awk -F, '{ print $1, $3, $5 }' users.csv
```

Skip the header:

```bash
awk -F, 'NR > 1 { print $1, $2 }' users.csv
```

Calculate a total from a numeric column:

```bash
awk -F, 'NR > 1 { total += $3 } END { print total }' sales.csv
```

Format CSV output:

```bash
awk -F, 'BEGIN { OFS=" | " } NR > 1 { print $1, $2, $3 }' users.csv
```

These examples assume simple comma-separated fields. Standard CSV supports quoted values, escaped quotes, and embedded newlines. For general CSV processing, use a CSV-aware parser rather than treating commas as simple field separators.

# 🗁 Working with Log Files

Extract error messages:

```bash
awk '/ERROR/ { print }' application.log
```

Print timestamps and error messages:

```bash
awk '/ERROR/ { print $1, $2, $0 }' application.log
```

Count error messages:

```bash
awk '/ERROR/ { count++ } END { print "Errors:", count+0 }' application.log
```

Count HTTP status codes in a simplified access log where the status code is field 9:

```bash
awk '{ count[$9]++ } END { for (code in count) print code, count[code] }' access.log
```

Extract requests returning HTTP 500:

```bash
awk '$9 == 500 { print }' access.log
```

Calculate total response size from a simplified access log where the response size is field 10:

```bash
awk '$10 ~ /^[0-9]+$/ { total += $10 } END { print total }' access.log
```

Actual access-log field positions depend on the log format. Quoted request fields can contain spaces, so field-based processing should be adapted to the actual format.

# 🗁 Processing Multiple Files

Process multiple files:

```bash
awk '{ print FILENAME, $0 }' file1.txt file2.txt
```

Display the record number within each file:

```bash
awk '{ print FNR, $0 }' file1.txt file2.txt
```

Display the global record number:

```bash
awk '{ print NR, $0 }' file1.txt file2.txt
```

Print a summary for each file:

```bash
awk '
FNR == 1 {
    print "Processing:", FILENAME
}

{
    count++
}

ENDFILE {
    print "Records:", count
    count = 0
}
' file1.txt file2.txt
```

`ENDFILE` is supported by GNU awk and is not part of every awk implementation.

# 🗁 Control Flow

awk supports conditional statements and loops.

Use `if` and `else`:

```bash
awk '
{
    if ($2 >= 80) {
        print $1, "PASS"
    } else {
        print $1, "FAIL"
    }
}
' scores.txt
```

Use `for`:

```bash
awk '
{
    for (i = 1; i <= NF; i++) {
        print $i
    }
}
' file.txt
```

Use `while`:

```bash
awk '
{
    i = 1

    while (i <= NF) {
        print $i
        i++
    }
}
' file.txt
```

Use `next` to skip the current record:

```bash
awk '
/^#/ {
    next
}

{
    print
}
' config.conf
```

Use `exit` to stop processing:

```bash
awk '
NR > 10 {
    exit
}

{
    print
}
' file.txt
```

# 🗁 Passing Variables to awk

Use `-v` to pass shell values into awk.

```bash
awk -v threshold=80 '$2 >= threshold { print $1, $2 }' scores.txt
```

Pass a variable containing a search term:

```bash
search="ERROR"

awk -v term="$search" 'index($0, term) { print }' application.log
```

Pass multiple variables:

```bash
awk -v min=50 -v max=100 '$2 >= min && $2 <= max { print }' scores.txt
```

Using `-v` is generally preferable to directly injecting shell variables into awk source code.

# 🗁 Using awk Scripts

For complex operations, place awk instructions in a separate file.

Create `report.awk`:

```awk
BEGIN {
    FS = ","
    OFS = " | "

    print "USER REPORT"
    print "-----------"
}

NR > 1 {
    print $1, $2, $3
    count++
}

END {
    print "-----------"
    print "Total users:", count
}
```

Execute the script:

```bash
awk -f report.awk users.csv
```

This approach improves readability and makes scripts easier to maintain.

# 🗁 Advanced GNU awk Features

GNU awk provides additional features beyond traditional awk.

Check the GNU awk version:

```bash
gawk --version
```

Use case-insensitive matching:

```bash
gawk 'BEGIN { IGNORECASE = 1 } /error/ { print }' application.log
```

Use strongly typed regular expressions:

```bash
gawk -v pattern='error|warning' '$0 ~ @pattern { print }' application.log
```

Use `asort()` to sort array values:

```bash
gawk '
{
    values[NR] = $1
}

END {
    asort(values)

    for (i = 1; i <= length(values); i++) {
        print values[i]
    }
}
' file.txt
```

Use `asorti()` to sort array indices:

```bash
gawk '
{
    count[$1]++
}

END {
    n = asorti(count, keys)

    for (i = 1; i <= n; i++) {
        print keys[i], count[keys[i]]
    }
}
' users.txt
```

Features such as `asort()`, `asorti()`, and strongly typed regular expressions are GNU awk extensions. Verify implementation compatibility before using them in portable scripts.

# 🗁 Practical Automation Examples

Generate a user report:

```bash
awk '
BEGIN {
    FS = ":"
    printf "%-20s %-10s\n", "USERNAME", "UID"
}

{
    printf "%-20s %-10s\n", $1, $3
}
' /etc/passwd
```

Find users with a UID greater than or equal to 1000:

```bash
awk -F: '$3 >= 1000 { print $1, $3 }' /etc/passwd
```

Count HTTP status codes:

```bash
awk '
{
    count[$9]++
}

END {
    for (status in count) {
        print status, count[status]
    }
}
' access.log | sort -n
```

Calculate total sales by product:

```bash
awk '
{
    total[$1] += $2
}

END {
    for (product in total) {
        printf "%-20s %.2f\n", product, total[product]
    }
}
' sales.txt
```

Extract unique values from the first field:

```bash
awk '!seen[$1]++ { print $1 }' users.txt
```

# 🗁 Common Mistakes

**Confusing `$0` and `$1`**

* `$0` represents the entire record.
* `$1` represents the first field.

**Using the wrong field separator**

If a file uses commas, specify `-F,` rather than relying on the default whitespace separator.

**Treating every CSV file as simple comma-separated text**

Quoted commas and embedded newlines require a proper CSV parser.

**Forgetting numeric conversion**

awk generally converts values according to context, but malformed numeric fields can produce unexpected results. Validate data before performing calculations.

**Assuming associative array iteration is sorted**

The order of array iteration is not guaranteed. Pipe output through `sort` when ordering matters.

**Using GNU awk extensions in portable scripts**

Features such as `ENDFILE`, `asort()`, and `IGNORECASE` may not work in other awk implementations.

**Forgetting the header row**

When processing CSV data with a header, use `NR > 1` to skip it when appropriate.

# 🗁 Frequently Used Options

| Option | Description |
|---|---|
| `-F` | Specify the input field separator |
| `-v` | Assign an awk variable |
| `-f` | Read awk commands from a script file |
| `-e` | Specify a program fragment in GNU awk |
| `-W version` | Display version information in GNU awk |
| `--version` | Display GNU awk version information |
| `--help` | Display help information |

# 🗁 Practical Command Cheat Sheet

```bash
# Print every record
awk '{ print }' file.txt

# Print the first field
awk '{ print $1 }' file.txt

# Print the second and third fields
awk '{ print $2, $3 }' file.txt

# Print the last field
awk '{ print $NF }' file.txt

# Display line numbers
awk '{ print NR, $0 }' file.txt

# Display the number of fields
awk '{ print NF }' file.txt

# Use a colon as the field separator
awk -F: '{ print $1, $3 }' /etc/passwd

# Use a comma as the field separator
awk -F, '{ print $1, $2 }' users.csv

# Skip the header row
awk 'NR > 1 { print }' file.csv

# Find matching records
awk '/error/ { print }' application.log

# Select records by field value
awk '$3 == "Developer" { print }' users.txt

# Select numeric values greater than 100
awk '$2 > 100 { print }' data.txt

# Count records
awk 'END { print NR }' file.txt

# Count matching records
awk '/ERROR/ { count++ } END { print count+0 }' application.log

# Calculate a sum
awk '{ total += $2 } END { print total }' sales.txt

# Calculate an average
awk '{ total += $2; count++ } END { if (count) print total/count }' scores.txt

# Find the maximum value
awk 'NR == 1 || $2 > max { max = $2 } END { print max }' scores.txt

# Convert text to uppercase
awk '{ print toupper($0) }' file.txt

# Convert text to lowercase
awk '{ print tolower($0) }' file.txt

# Replace text
awk '{ gsub(/old/, "new"); print }' file.txt

# Print formatted output
awk '{ printf "%-15s %10.2f\n", $1, $2 }' data.txt

# Print records with more than three fields
awk 'NF > 3 { print }' file.txt

# Remove comment lines
awk '!/^[[:space:]]*#/ { print }' config.conf

# Extract unique values
awk '!seen[$1]++ { print $1 }' users.txt

# Execute an awk script
awk -f report.awk users.csv

# Pass a variable
awk -v threshold=80 '$2 >= threshold { print }' scores.txt
```

# 🗁 awk vs grep vs sed

| Tool | Primary Purpose | Typical Use |
|---|---|---|
| `grep` | Pattern searching | Find matching lines |
| `sed` | Stream editing | Replace or delete text |
| `awk` | Structured text processing | Extract fields, calculate values, generate reports |

Example workflow:

```bash
grep "ERROR" application.log \
    | sed 's/ERROR/CRITICAL/' \
    | awk '{ print $1, $2, $3 }'
```

Each tool performs a different transformation:

* `grep` selects matching records.
* `sed` modifies matching text.
* `awk` extracts selected fields.

# 🗁 Official Documentation

* GNU awk manual: <https://www.gnu.org/software/gawk/manual/gawk.html>
* GNU awk project: <https://www.gnu.org/software/gawk/>
* Linux manual page: <https://man7.org/linux/man-pages/man1/awk.1p.html>
* POSIX awk specification: <https://pubs.opengroup.org/onlinepubs/9799919799/utilities/awk.html>
