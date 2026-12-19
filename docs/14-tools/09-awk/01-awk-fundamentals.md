# AWK Fundamentals

AWK is a pattern-scanning and text-processing language designed for working with structured text.

It reads input records, separates them into fields, evaluates patterns, and executes actions on matching records.

AWK is especially useful for:

* Extracting specific fields from text files.
* Filtering records based on conditions.
* Processing log files.
* Performing arithmetic calculations.
* Generating formatted reports.
* Analyzing command output.
* Automating repetitive text-processing tasks.

Unlike simple text-search utilities, AWK provides programming constructs such as variables, conditions, loops, arrays, and functions.

# 🗁 Basic AWK Command Syntax

The general syntax is:

```bash
awk 'pattern { action }' input-file
```

Where:

* `awk` invokes the AWK interpreter.
* `pattern` determines which records are selected.
* `{ action }` defines what AWK executes.
* `input-file` specifies the input source.

Example:

```bash
awk '{ print $1 }' employees.txt
```

This prints the first field from every input record.

**Without a pattern:**

```bash
awk '{ print }' employees.txt
```

The action executes for every input record.

**Without an action:**

```bash
awk '/IT/' employees.txt
```

When a pattern matches and no action is specified, AWK performs the default action: printing the entire matching record.

# 🗁 AWK Program Components

An AWK program consists of pattern-action rules and optional special blocks.

```awk
BEGIN {
    # Initialization
}

pattern {
    # Record processing
}

END {
    # Final processing
}
```

The main components are:

| Component | Purpose |
|---|---|
| `BEGIN` | Executes before input processing |
| Pattern | Determines whether a record matches |
| Action | Executes when the pattern matches |
| `END` | Executes after input processing |

A program can contain multiple pattern-action rules.

Example:

```bash
awk '
BEGIN {
    print "Employee List"
}

/IT/ {
    print "IT Employee:", $2
}

/HR/ {
    print "HR Employee:", $2
}

END {
    print "Processing completed"
}
' employees.txt
```

# 🗁 BEGIN Block

The `BEGIN` block executes once before AWK reads input records.

It is commonly used for:

* Printing report headings.
* Initializing variables.
* Setting field separators.
* Preparing output formatting.
* Defining initial configuration.

Example:

```bash
awk '
BEGIN {
    print "Employee Report"
    print "----------------"
}
{
    print $2, $3
}
' employees.txt
```

Output:

```text
Employee Report
----------------
John IT
Jane HR
Michael Finance
Sarah IT
David Marketing
```

**Initialize a variable:**

```bash
awk '
BEGIN {
    total = 0
}
{
    total += $4
}
END {
    print "Total Salary:", total
}
' employees.txt
```

# 🗁 Main Pattern-Action Block

The main pattern-action block processes input records.

AWK executes it once for each input record.

Example:

```bash
awk '{ print $0 }' employees.txt
```

Print the second field:

```bash
awk '{ print $2 }' employees.txt
```

Print employees from the IT department:

```bash
awk '$3 == "IT" { print $2 }' employees.txt
```

Print employees whose salary is greater than 50000:

```bash
awk '$4 > 50000 { print $2, $4 }' employees.txt
```

Multiple pattern-action rules can be used in one program:

```bash
awk '
$3 == "IT" {
    print "IT:", $2
}

$4 >= 50000 {
    print "High Salary:", $2
}
' employees.txt
```

A record can match more than one rule, so multiple actions may execute for the same record.

# 🗁 END Block

The `END` block executes once after all input records have been processed.

It is commonly used for:

* Printing totals.
* Calculating averages.
* Displaying record counts.
* Generating report summaries.
* Printing final messages.

Example:

```bash
awk '
{
    total += $4
    count++
}
END {
    print "Employees:", count
    print "Total Salary:", total
}
' employees.txt
```

Output:

```text
Employees: 5
Total Salary: 258000
```

**Calculate average salary:**

```bash
awk '
{
    total += $4
    count++
}
END {
    if (count > 0) {
        print "Average Salary:", total / count
    }
}
' employees.txt
```

The condition prevents division by zero when the input contains no records.

# 🗁 AWK Input Sources

AWK can process input from different sources.

**Read from a file:**

```bash
awk '{ print $1 }' employees.txt
```

**Read from standard input:**

```bash
echo "101 John IT 50000" |
awk '{ print $2 }'
```

**Read from multiple files:**

```bash
awk '{ print FILENAME, $0 }' employees.txt departments.txt
```

**Read command output:**

```bash
df -h | awk 'NR > 1 { print $1, $5 }'
```

**Read input from a pipeline:**

```bash
cat application.log |
awk '/ERROR/ { print }'
```

AWK processes the input stream as records regardless of whether the source is a file or a pipeline.

# 🗁 Basic AWK Printing

The `print` statement displays output.

**Print the complete record:**

```bash
awk '{ print $0 }' employees.txt
```

**Print the first field:**

```bash
awk '{ print $1 }' employees.txt
```

**Print multiple fields:**

```bash
awk '{ print $1, $2, $3 }' employees.txt
```

**Print custom text:**

```bash
awk '{ print "Employee:", $2 }' employees.txt
```

**Print calculated values:**

```bash
awk '{ print $2, $4 * 12 }' employees.txt
```

AWK's `print` statement normally separates multiple output expressions using `OFS` and terminates the output with `ORS`.

# 🗁 AWK Printf Formatting

The `printf` statement provides more precise output formatting.

Example:

```bash
awk '{ printf "%-10s %-15s %10d\n", $2, $3, $4 }' employees.txt
```

Output:

```text
John       IT                   50000
Jane       HR                   45000
Michael    Finance              60000
Sarah      IT                   55000
David      Marketing            48000
```

Common format specifiers:

| Specifier | Description |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` | Floating-point number |
| `%.2f` | Floating-point number with two decimal places |
| `%c` | Character |
| `%x` | Hexadecimal integer |
| `%o` | Octal integer |
| `%%` | Literal percent sign |

Formatting options:

| Format | Description |
|---|---|
| `%10s` | Right-aligned string in a width of 10 |
| `%-10s` | Left-aligned string in a width of 10 |
| `%08d` | Integer padded with leading zeros |
| `%10.2f` | Width of 10 with two decimal places |

Example:

```bash
awk '
{
    printf "ID: %03d | Name: %-10s | Salary: %.2f\n", $1, $2, $4
}
' employees.txt
```

The `%03d` format is useful when the input ID is numeric.

# 🗁 AWK Comments

Comments make AWK programs easier to understand and maintain.

Use `#` to write a comment.

```awk
# Employee report

BEGIN {
    # Initialize total salary
    total = 0
}

{
    # Add current employee salary
    total += $4
}

END {
    # Display final result
    print "Total Salary:", total
}
```

Comments are ignored during program execution.

# 🗁 Running AWK Programs from Files

For longer programs, store AWK code in a separate file.

Create `report.awk`:

```awk
BEGIN {
    print "Employee Salary Report"
    print "-----------------------"
}

{
    total += $4
    count++
    printf "%-12s %10.2f\n", $2, $4
}

END {
    print "-----------------------"

    if (count > 0) {
        printf "Employees: %d\n", count
        printf "Total Salary: %.2f\n", total
        printf "Average Salary: %.2f\n", total / count
    }
}
```

Execute the program:

```bash
awk -f report.awk employees.txt
```

The `-f` option tells AWK to load its program from a file.

# 🗁 Passing Variables with AWK

Use `-v` to pass values from the shell into an AWK program.

Example:

```bash
awk -v department="IT" '
$3 == department {
    print $2, $4
}
' employees.txt
```

Pass a numeric threshold:

```bash
awk -v minimum=50000 '
$4 >= minimum {
    print $2, $4
}
' employees.txt
```

You can also use `-v` to provide report configuration:

```bash
awk -v title="Monthly Salary Report" '
BEGIN {
    print title
}
{
    total += $4
}
END {
    print "Total:", total
}
' employees.txt
```

# 🗁 AWK Options

Common command-line options include:

| Option | Description |
|---|---|
| `-F` | Set the input field separator |
| `-f` | Read the AWK program from a file |
| `-v` | Assign a variable before program execution |
| `-e` | Supply a program source string in implementations that support it |
| `--version` | Display version information in GNU AWK |
| `--help` | Display help information in GNU AWK |

Example using a comma as the field separator:

```bash
awk -F',' '{ print $2 }' employees.csv
```

Example using a program file:

```bash
awk -f report.awk employees.txt
```

# 🗁 AWK with Shell Pipelines

AWK is frequently combined with other command-line utilities.

**Count running processes:**

```bash
ps aux | awk 'NR > 1 { count++ } END { print count }'
```

**Display disk usage:**

```bash
df -h | awk 'NR > 1 { print $1, $5 }'
```

**Find large files:**

```bash
find . -type f -printf '%s %p\n' |
awk '$1 > 10485760 { print $2, $1 }'
```

The `-printf` option shown here is GNU `find` specific.

**Extract IP addresses from a log:**

```bash
awk '{ print $1 }' access.log
```

This assumes the first field contains the client IP address.

# 🗁 AWK Execution Workflow

```mermaid
flowchart TD
    A["AWK Command"] --> B["Load AWK Program"]
    B --> C["Execute BEGIN Block"]
    C --> D["Read Input Record"]
    D --> E["Split into Fields"]
    E --> F["Evaluate Patterns"]
    F --> G{"Pattern Matches?"}
    G -->|Yes| H["Execute Action"]
    G -->|No| I["Continue"]
    H --> I
    I --> J{"More Records?"}
    J -->|Yes| D
    J -->|No| K["Execute END Block"]
    K --> L["Finish"]
```

# 🗁 Common Mistakes

**Forgetting the action braces**

Incorrect:

```awk
$3 == "IT" print $2
```

Correct:

```awk
$3 == "IT" { print $2 }
```

**Using the wrong field number**

```bash
awk '{ print $3 }' employees.txt
```

This prints the third field, not the third character.

**Forgetting the field separator**

For comma-separated input, the default whitespace separator is inappropriate.

Use:

```bash
awk -F',' '{ print $2 }' employees.csv
```

**Confusing `$0` and `$1`**

* `$0` represents the entire current record.
* `$1` represents the first field.
* `$2` represents the second field.

**Using `print` when precise formatting is needed**

Use `printf` for aligned columns, fixed decimal places, and controlled output.

**Ignoring empty input**

When calculating averages, check whether the record count is greater than zero before dividing.

# 🗁 Best Practices

* Use `BEGIN` and `END` for initialization and final reporting.
* Use meaningful variable names in larger programs.
* Specify field separators explicitly when the input format requires them.
* Use `printf` for structured reports.
* Keep complex programs in separate `.awk` files.
* Use `-v` to pass shell values into AWK safely.
* Validate assumptions about input fields.
* Test programs against empty and malformed records.
* Prefer POSIX-compatible syntax when portability matters.
* Use a dedicated parser for complex CSV, JSON, or XML data.

# 🗁 Practical Exercises

Create the following input file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
105 David Marketing 48000
EOF
```

Complete these exercises:

1. Print every employee record.
2. Print only employee names.
3. Print employee names and departments.
4. Display employees from the IT department.
5. Display employees with salaries above 50000.
6. Calculate the total salary.
7. Calculate the average salary.
8. Count the number of employees.
9. Display a formatted employee report.
10. Create an AWK program file that prints a report heading, employee details, and a final salary summary.

# 🗁 Summary

AWK programs combine patterns and actions to process input records.

The most important foundational structures are:

| Structure | Purpose |
|---|---|
| `BEGIN {}` | Initialize a program |
| `{}` | Process every input record |
| `pattern {}` | Process matching records |
| `END {}` | Perform final processing |
| `print` | Display output |
| `printf` | Display formatted output |
| `-F` | Set the field separator |
| `-f` | Load an AWK program file |
| `-v` | Pass external variable values |

Understanding AWK syntax, program structure, and input processing provides the foundation for working with fields, records, patterns, variables, conditions, loops, and functions.
