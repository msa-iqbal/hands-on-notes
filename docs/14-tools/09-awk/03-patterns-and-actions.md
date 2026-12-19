# AWK Patterns and Actions

Patterns and actions are the core building blocks of AWK programs.

A pattern determines which input records should be selected, while an action defines what AWK should do with those records.

The general syntax is:

```awk
pattern {
    action
}
```

For example:

```bash
awk '$3 == "IT" { print $2 }' employees.txt
```

This command selects records where the third field is `IT` and prints the second field.

AWK supports several types of patterns, including:

* Regular expression patterns.
* Relational patterns.
* Logical patterns.
* Range patterns.
* Special patterns such as `BEGIN` and `END`.
* Pattern combinations.

Understanding these patterns makes it possible to build powerful text-processing and reporting programs.

# 🗁 Sample Input Data

Create an employee file for the examples:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
105 David Marketing 48000
106 Robert IT 65000
107 Emily HR 52000
EOF
```

Create a sample application log:

```bash
cat > application.log <<'EOF'
2026-12-04 INFO Application started
2026-12-04 WARNING High memory usage
2026-12-04 ERROR Database connection failed
2026-12-04 INFO Database connection restored
2026-12-04 ERROR Authentication failed
EOF
```

# 🗁 Default Pattern and Action

When no pattern is specified, AWK executes the action for every input record.

```bash
awk '{ print $0 }' employees.txt
```

When no action is specified, AWK prints every record matching the pattern.

```bash
awk '/IT/' employees.txt
```

When neither pattern nor action is specified, AWK has no useful processing rule:

```bash
awk '' employees.txt
```

# 🗁 Regular Expression Patterns

Regular expression patterns select records containing matching text.

The regular expression is enclosed in forward slashes.

**Find records containing IT:**

```bash
awk '/IT/ { print }' employees.txt
```

**Find records containing Finance:**

```bash
awk '/Finance/ { print }' employees.txt
```

**Find records containing ERROR:**

```bash
awk '/ERROR/ { print }' application.log
```

**Find records beginning with a number:**

```bash
awk '/^[0-9]/ { print }' employees.txt
```

**Find records ending with a numeric value:**

```bash
awk '/[0-9]+$/ { print }' employees.txt
```

**Find records containing either IT or HR:**

```bash
awk '/IT|HR/ { print }' employees.txt
```

AWK uses extended regular expression syntax for its regular expression patterns.

# 🗁 Field-Based Regular Expression Matching

You can apply a regular expression to a specific field using the `~` operator.

**Match IT in the third field:**

```bash
awk '$3 ~ /IT/ { print $2 }' employees.txt
```

**Match names beginning with J:**

```bash
awk '$2 ~ /^J/ { print $2 }' employees.txt
```

**Match names ending with n:**

```bash
awk '$2 ~ /n$/ { print $2 }' employees.txt
```

**Match departments beginning with F or M:**

```bash
awk '$3 ~ /^(F|M)/ { print $2, $3 }' employees.txt
```

# 🗁 Negated Regular Expression Matching

The `!~` operator selects records where a field does not match a regular expression.

**Exclude IT employees:**

```bash
awk '$3 !~ /IT/ { print $2, $3 }' employees.txt
```

**Exclude names beginning with J:**

```bash
awk '$2 !~ /^J/ { print $2 }' employees.txt
```

**Exclude records containing ERROR:**

```bash
awk '$0 !~ /ERROR/ { print }' application.log
```

# 🗁 Relational Patterns

Relational patterns compare values using comparison operators.

Common relational operators:

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

**Select IT employees:**

```bash
awk '$3 == "IT" { print $2 }' employees.txt
```

**Exclude IT employees:**

```bash
awk '$3 != "IT" { print $2 }' employees.txt
```

**Select salaries greater than 50000:**

```bash
awk '$4 > 50000 { print $2, $4 }' employees.txt
```

**Select salaries less than 50000:**

```bash
awk '$4 < 50000 { print $2, $4 }' employees.txt
```

**Select salaries greater than or equal to 50000:**

```bash
awk '$4 >= 50000 { print $2, $4 }' employees.txt
```

**Select employees with salaries between 45000 and 60000:**

```bash
awk '$4 >= 45000 && $4 <= 60000 { print $2, $4 }' employees.txt
```

# 🗁 String Comparisons

AWK can compare string values using relational operators.

**Find employees in the Finance department:**

```bash
awk '$3 == "Finance" { print $2 }' employees.txt
```

**Find names alphabetically before Michael:**

```bash
awk '$2 < "Michael" { print $2 }' employees.txt
```

String comparisons depend on the character values and the comparison rules of the AWK implementation and locale.

# 🗁 Logical Patterns

Logical operators combine multiple conditions.

| Operator | Meaning |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

**AND condition:**

```bash
awk '$3 == "IT" && $4 > 50000 { print $2, $4 }' employees.txt
```

Both conditions must be true.

**OR condition:**

```bash
awk '$3 == "IT" || $3 == "HR" { print $2, $3 }' employees.txt
```

At least one condition must be true.

**NOT condition:**

```bash
awk '!($3 == "IT") { print $2, $3 }' employees.txt
```

Select records that do not belong to IT.

**Combine several conditions:**

```bash
awk '($3 == "IT" || $3 == "HR") && $4 >= 50000 {
    print $2, $3, $4
}' employees.txt
```

Parentheses make complex conditions easier to understand.

# 🗁 Range Patterns

A range pattern selects records beginning with one matching pattern and continuing through another matching pattern.

Syntax:

```awk
start_pattern, end_pattern {
    action
}
```

Create a sample file:

```bash
cat > server.log <<'EOF'
Server started
Checking services
BEGIN DATABASE
Connecting to database
Database connection established
Database check completed
END DATABASE
Server ready
Request received
EOF
```

**Print records from BEGIN DATABASE through END DATABASE:**

```bash
awk '/BEGIN DATABASE/,/END DATABASE/ { print }' server.log
```

Output:

```text
BEGIN DATABASE
Connecting to database
Database connection established
Database check completed
END DATABASE
```

**Print records from line 2 through line 5:**

```bash
awk 'NR == 2, NR == 5 { print }' server.log
```

**Print records from a matching start pattern through a matching end pattern:**

```bash
awk '/Checking services/,/Server ready/ { print }' server.log
```

Range patterns include both the starting and ending records.

The end pattern is checked after the start pattern has matched, so a record matching both patterns can form a one-record range.

# 🗁 BEGIN Pattern

`BEGIN` is a special pattern that executes before normal input processing.

It is useful for initialization and report headings.

```bash
awk '
BEGIN {
    print "Employee Report"
    print "==============="
}
{
    print $2, $3
}
' employees.txt
```

**Initialize report variables:**

```bash
awk '
BEGIN {
    total = 0
    count = 0
}
{
    total += $4
    count++
}
END {
    print "Total:", total
    print "Count:", count
}
' employees.txt
```

# 🗁 END Pattern

`END` executes after all input records have been processed.

It is useful for calculations and summaries.

**Count employees:**

```bash
awk '
{
    count++
}
END {
    print "Total Employees:", count
}
' employees.txt
```

**Calculate total salary:**

```bash
awk '
{
    total += $4
}
END {
    print "Total Salary:", total
}
' employees.txt
```

**Calculate average salary:**

```bash
awk '
{
    total += $4
    count++
}
END {
    if (count > 0)
        print "Average Salary:", total / count
}
' employees.txt
```

# 🗁 Multiple Pattern-Action Rules

An AWK program can contain multiple rules.

Each rule is evaluated for every input record, in the order written.

```bash
awk '
$3 == "IT" {
    print "IT Employee:", $2
}

$4 >= 60000 {
    print "High Salary:", $2
}

$3 == "HR" {
    print "HR Employee:", $2
}
' employees.txt
```

A single record can match multiple rules.

For example, Robert belongs to IT and earns 65000, so both the IT and high-salary actions execute.

# 🗁 Pattern Without an Action

When an AWK rule contains only a pattern, its default action is to print the entire matching record.

**Print IT employees:**

```bash
awk '$3 == "IT"' employees.txt
```

Equivalent explicit form:

```bash
awk '$3 == "IT" { print $0 }' employees.txt
```

**Print salaries above 55000:**

```bash
awk '$4 > 55000' employees.txt
```

# 🗁 Action Without a Pattern

An action without a pattern executes for every input record.

```bash
awk '{ print $2 }' employees.txt
```

This prints every employee name.

**Calculate a running total:**

```bash
awk '{ total += $4; print $2, total }' employees.txt
```

The total is updated for each input record.

# 🗁 Empty Pattern and Empty Action

An empty pattern means the action applies to every record.

```bash
awk '{ print $0 }' employees.txt
```

An empty action is not a meaningful processing operation. In normal AWK usage, write an explicit action or omit it to use the default printing behavior.

# 🗁 Special Pattern: Field Count

`NF` represents the number of fields in the current record.

It can be used directly as a pattern.

**Select records containing four fields:**

```bash
awk 'NF == 4 { print }' employees.txt
```

**Select records containing more than three fields:**

```bash
awk 'NF > 3 { print }' employees.txt
```

**Select nonempty records:**

```bash
awk 'NF > 0 { print }' file.txt
```

# 🗁 Special Pattern: Record Number

`NR` represents the current input record number.

**Print the first record:**

```bash
awk 'NR == 1 { print }' employees.txt
```

**Print the first five records:**

```bash
awk 'NR <= 5 { print }' employees.txt
```

**Skip the first record:**

```bash
awk 'NR > 1 { print }' employees.txt
```

**Print records 2 through 4:**

```bash
awk 'NR >= 2 && NR <= 4 { print }' employees.txt
```

# 🗁 Special Pattern: File Record Number

`FNR` tracks the current record number within the current input file.

**Print the first record of each file:**

```bash
awk 'FNR == 1 { print FILENAME, $0 }' first.txt second.txt
```

**Skip the first record of every file:**

```bash
awk 'FNR > 1 { print }' first.txt second.txt
```

This is useful when processing multiple files with individual header rows.

# 🗁 Using the Match Function

The `match()` function searches a string for a regular expression.

It returns the starting position of the match or zero if no match is found.

Example:

```bash
awk '{
    if (match($0, /ERROR/))
        print $0
}' application.log
```

**Find records containing a numeric sequence:**

```bash
awk '{
    if (match($0, /[0-9]+/))
        print $0
}' employees.txt
```

**Display the matching position:**

```bash
awk '{
    position = match($0, /IT/)
    if (position > 0)
        print "Position:", position, "Record:", $0
}' employees.txt
```

In GNU AWK, `match()` can also populate an array with the matched text and capture groups. That is a GNU extension rather than a portable POSIX feature.

# 🗁 Combining Patterns and Actions in Reports

Create a report that categorizes employees by salary.

```bash
awk '
BEGIN {
    print "Employee Salary Classification"
    print "------------------------------"
}

$4 >= 60000 {
    print $2, "High Salary"
}

$4 >= 50000 && $4 < 60000 {
    print $2, "Medium Salary"
}

$4 < 50000 {
    print $2, "Standard Salary"
}

END {
    print "------------------------------"
    print "Report completed"
}
' employees.txt
```

Each employee matches exactly one salary classification in this example.

# 🗁 Filtering Application Logs

**Print errors:**

```bash
awk '/ERROR/ { print }' application.log
```

**Print warnings:**

```bash
awk '/WARNING/ { print }' application.log
```

**Exclude informational messages:**

```bash
awk '$2 != "INFO" { print }' application.log
```

**Print ERROR records with their record numbers:**

```bash
awk '/ERROR/ { print NR, $0 }' application.log
```

**Count error records:**

```bash
awk '/ERROR/ { count++ } END { print "Errors:", count }' application.log
```

# 🗁 Pattern and Action Execution Flow

```mermaid
flowchart TD
    A["Start AWK Program"] --> B["Read Input Record"]
    B --> C["Evaluate First Rule"]
    C --> D{"Pattern Matches?"}
    D -->|Yes| E["Execute Action"]
    D -->|No| F["Evaluate Next Rule"]
    E --> F
    F --> G{"More Rules?"}
    G -->|Yes| C
    G -->|No| H{"More Records?"}
    H -->|Yes| B
    H -->|No| I["Execute END Block"]
    I --> J["Finish"]
```

# 🗁 Common Mistakes

**Using assignment instead of comparison**

Incorrect:

```bash
awk '$3 = "IT" { print $2 }' employees.txt
```

This assigns `IT` to the third field rather than comparing it.

Correct:

```bash
awk '$3 == "IT" { print $2 }' employees.txt
```

**Forgetting regular expression delimiters**

Correct:

```bash
awk '$2 ~ /^J/ { print $2 }' employees.txt
```

**Using a regular expression where a string comparison is clearer**

For exact field matching, use:

```bash
awk '$3 == "IT" { print $2 }' employees.txt
```

**Assuming multiple rules are mutually exclusive**

AWK evaluates every applicable rule. A record can match several rules.

**Forgetting range pattern boundaries**

A range pattern includes both the starting and ending records.

**Ignoring operator precedence**

Use parentheses when combining multiple logical expressions to make the intended evaluation explicit.

# 🗁 Best Practices

* Use exact comparisons for exact field values.
* Use regular expressions for pattern-based matching.
* Use `~` and `!~` for field-level regular expression matching.
* Combine conditions with `&&`, `||`, and `!`.
* Use parentheses in complex logical expressions.
* Use range patterns when extracting sections of text.
* Keep multiple rules organized and readable.
* Remember that every rule is evaluated independently for each record.
* Use `BEGIN` and `END` for initialization and final reporting.
* Test patterns against realistic input, including records that match multiple rules.

# 🗁 Practical Exercises

Use the sample `employees.txt` and `application.log` files.

1. Print all employees belonging to IT.
2. Print employees whose salary is greater than 50000.
3. Print employees whose names begin with J.
4. Exclude employees from the HR department.
5. Print employees belonging to IT or Finance.
6. Print IT employees earning at least 55000.
7. Select employees with salaries between 45000 and 60000.
8. Print the first three records.
9. Print the last record using `NR`.
10. Print records containing exactly four fields.
11. Extract a range of records between two matching text markers.
12. Count ERROR records in the application log.
13. Print warnings and errors with their record numbers.
14. Create multiple rules to classify employees by salary.
15. Generate a report using `BEGIN`, multiple pattern-action rules, and `END`.

# 🗁 Summary

AWK patterns determine which input records are selected, and actions define what happens to those records.

| Pattern Type | Example | Purpose |
|---|---|---|
| Regular expression | `/ERROR/` | Match text |
| Field regex | `$2 ~ /^J/` | Match a field |
| Negated regex | `$3 !~ /IT/` | Exclude matching fields |
| Relational | `$4 > 50000` | Compare values |
| Logical | `$3 == "IT" && $4 > 50000` | Combine conditions |
| Range | `/START/,/END/` | Select a record range |
| BEGIN | `BEGIN {}` | Initialize program |
| END | `END {}` | Final processing |
| Record number | `NR == 1` | Select by record position |
| Field count | `NF == 4` | Select by number of fields |

Mastering patterns and actions allows you to build flexible AWK programs for filtering, analyzing, and reporting structured text.
