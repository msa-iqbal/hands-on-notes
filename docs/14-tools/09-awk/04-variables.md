# AWK Variables

Variables are named storage locations used to hold values during program execution.

AWK uses variables to store and manipulate:

* Text values.
* Numeric values.
* Calculation results.
* Counters and totals.
* Field and record information.
* Configuration settings.
* Report data.
* Array references.

AWK automatically creates variables when they are first used. Unlike many programming languages, you generally do not need to declare a variable or specify its data type.

# 🗁 Variable Declaration and Assignment

Assign a value using the assignment operator `=`.

```bash
awk 'BEGIN {
    name = "John"
    age = 30
    salary = 50000

    print name
    print age
    print salary
}'
```

Output:

```text
John
30
50000
```

AWK supports different kinds of values:

```awk
name = "Muhammad"
age = 30
salary = 55000.50
active = 1
```

Variables can be assigned inside `BEGIN`, normal processing blocks, or `END`.

# 🗁 Variable Naming Rules

AWK variable names generally follow these rules:

* Names can contain letters, digits, and underscores.
* Names cannot begin with a digit.
* Names are case-sensitive.
* Built-in variable names should not be reused.
* Descriptive names improve readability.

Valid variable names:

```awk
name
employee_id
total_salary
count
department2
```

Invalid variable names:

```awk
2name
employee-id
total salary
```

These names are case-sensitive:

```awk
name = "John"
Name = "Jane"
NAME = "Michael"
```

Each represents a different variable.

# 🗁 String Variables

String variables store text.

Example:

```bash
awk 'BEGIN {
    first_name = "John"
    last_name = "Smith"

    print first_name
    print last_name
}'
```

**Concatenate strings:**

AWK uses adjacent expressions for string concatenation.

```bash
awk 'BEGIN {
    first_name = "John"
    last_name = "Smith"

    full_name = first_name " " last_name

    print full_name
}'
```

Output:

```text
John Smith
```

**Build a message:**

```bash
awk 'BEGIN {
    name = "John"
    department = "IT"

    message = "Employee: " name ", Department: " department

    print message
}'
```

# 🗁 Numeric Variables

AWK supports integer and floating-point numeric values.

Example:

```bash
awk 'BEGIN {
    first = 100
    second = 50

    print first + second
    print first - second
    print first * second
    print first / second
}'
```

Output:

```text
150
50
5000
2
```

**Floating-point calculations:**

```bash
awk 'BEGIN {
    price = 125.50
    quantity = 4

    total = price * quantity

    printf "Total: %.2f\n", total
}'
```

Output:

```text
Total: 502.00
```

# 🗁 Automatic Variable Creation

AWK automatically creates variables when they are first referenced.

Uninitialized variables behave as an empty string in string contexts and as numeric zero in numeric contexts.

Example:

```bash
awk 'BEGIN {
    print "Name:", name
    print "Count:", count

    count++
    print "Updated Count:", count
}'
```

Output:

```text
Name:
Count: 0
Updated Count: 1
```

This behavior makes simple AWK programs concise, but initializing variables explicitly improves readability.

# 🗁 Variable Initialization

Initialize variables in the `BEGIN` block when possible.

```bash
awk '
BEGIN {
    total = 0
    count = 0
    average = 0
}
{
    total += $4
    count++
}
END {
    if (count > 0) {
        average = total / count
        printf "Average Salary: %.2f\n", average
    }
}
' employees.txt
```

Initialization is particularly important when writing longer programs or processing multiple input files.

# 🗁 Arithmetic Operators

AWK supports standard arithmetic operators.

| Operator | Description | Example |
|---|---|---|
| `+` | Addition | `a + b` |
| `-` | Subtraction | `a - b` |
| `*` | Multiplication | `a * b` |
| `/` | Division | `a / b` |
| `%` | Modulus | `a % b` |
| `^` | Exponentiation | `a ^ b` |
| `++` | Increment | `a++` |
| `--` | Decrement | `a--` |

Example:

```bash
awk 'BEGIN {
    a = 20
    b = 6

    print "Addition:", a + b
    print "Subtraction:", a - b
    print "Multiplication:", a * b
    print "Division:", a / b
    print "Remainder:", a % b
    print "Power:", a ^ 2
}'
```

Output:

```text
Addition: 26
Subtraction: 14
Multiplication: 120
Division: 3.33333
Remainder: 2
Power: 400
```

# 🗁 Assignment Operators

Assignment operators update variables.

| Operator | Equivalent Expression |
|---|---|
| `=` | `a = value` |
| `+=` | `a = a + value` |
| `-=` | `a = a - value` |
| `*=` | `a = a * value` |
| `/=` | `a = a / value` |
| `%=` | `a = a % value` |
| `^=` | `a = a ^ value` |

Example:

```bash
awk 'BEGIN {
    total = 100

    total += 50
    print total

    total -= 20
    print total

    total *= 2
    print total

    total /= 4
    print total
}'
```

Output:

```text
150
130
260
65
```

# 🗁 Increment and Decrement

The increment operator increases a variable by one.

```bash
awk 'BEGIN {
    count = 5

    count++
    print count

    ++count
    print count
}'
```

Output:

```text
6
7
```

The decrement operator decreases a variable by one.

```bash
awk 'BEGIN {
    count = 5

    count--
    print count

    --count
    print count
}'
```

Output:

```text
4
3
```

**Post-increment and pre-increment:**

* `count++` returns the original value before incrementing.
* `++count` increments first and returns the updated value.

Example:

```bash
awk 'BEGIN {
    count = 5

    print count++
    print count

    print ++count
    print count
}'
```

Output:

```text
5
6
7
7
```

# 🗁 Comparison Operators

Comparison operators compare values and return a true or false result.

| Operator | Description |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

Example:

```bash
awk 'BEGIN {
    a = 20
    b = 10

    print a == b
    print a != b
    print a > b
    print a < b
}'
```

AWK represents true as a nonzero value and false as zero in numeric contexts.

# 🗁 Logical Operators

Logical operators combine conditions.

| Operator | Description |
|---|---|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

Example:

```bash
awk 'BEGIN {
    age = 30
    salary = 50000

    if (age >= 18 && salary >= 30000)
        print "Eligible"
}'
```

# 🗁 Built-in Variables

AWK provides built-in variables that store information about input records, fields, files, and output formatting.

| Variable | Description |
|---|---|
| `ARGC` | Number of command-line arguments |
| `ARGV` | Array containing command-line arguments |
| `CONVFMT` | Numeric conversion format for general value-to-string conversions |
| `ENVIRON` | Array containing environment variables |
| `FILENAME` | Name of the current input file |
| `FNR` | Record number in the current input file |
| `FS` | Input field separator |
| `NF` | Number of fields in the current record |
| `NR` | Total number of input records read |
| `OFMT` | Default numeric output format for `print` |
| `OFS` | Output field separator |
| `ORS` | Output record separator |
| `RS` | Input record separator |
| `SUBSEP` | Subscript separator used for multidimensional array indexing |

Some implementation-specific variables are also available, particularly in GNU AWK.

# 🗁 NR Variable

`NR` tracks the total number of records read across all input files.

**Display record numbers:**

```bash
awk '{ print NR, $0 }' employees.txt
```

**Count total records:**

```bash
awk 'END { print "Total Records:", NR }' employees.txt
```

# 🗁 FNR Variable

`FNR` tracks the current record number within the current input file.

```bash
awk '{ print FILENAME, FNR, $0 }' first.txt second.txt
```

Unlike `NR`, `FNR` resets when AWK starts processing another input file.

# 🗁 NF Variable

`NF` stores the number of fields in the current record.

**Display field counts:**

```bash
awk '{ print "Fields:", NF }' employees.txt
```

**Print the last field:**

```bash
awk '{ print $NF }' employees.txt
```

**Select records containing four fields:**

```bash
awk 'NF == 4 { print }' employees.txt
```

# 🗁 FS and OFS Variables

`FS` controls input field separation.

`OFS` controls output field separation.

Example:

```bash
awk '
BEGIN {
    FS = ","
    OFS = " | "
}
{
    print $1, $2, $3
}
' employees.csv
```

Input:

```text
101,John,IT
102,Jane,HR
```

Output:

```text
101 | John | IT
102 | Jane | HR
```

# 🗁 RS and ORS Variables

`RS` controls input record separation.

`ORS` controls output record separation.

Example:

```bash
awk '
BEGIN {
    RS = ","
    ORS = "\n"
}
{
    print $0
}
' names.txt
```

Input:

```text
John,Jane,Michael,Sarah
```

Output:

```text
John
Jane
Michael
Sarah
```

# 🗁 FILENAME Variable

`FILENAME` contains the name of the current input file.

```bash
awk '{ print "File:", FILENAME, "Record:", $0 }' employees.txt
```

**Display the filename once for each file:**

```bash
awk '
FNR == 1 {
    print "Processing:", FILENAME
}
' first.txt second.txt
```

# 🗁 ENVIRON Variable

`ENVIRON` is an associative array containing the environment variables available to AWK.

**Display the PATH variable:**

```bash
awk 'BEGIN {
    print ENVIRON["PATH"]
}'
```

**Display the HOME directory:**

```bash
awk 'BEGIN {
    print ENVIRON["HOME"]
}'
```

**Read a custom environment variable:**

```bash
export APP_ENV=production

awk 'BEGIN {
    print ENVIRON["APP_ENV"]
}'
```

Unlike `-v`, which explicitly passes an AWK variable, `ENVIRON` reads the process environment.

# 🗁 ARGC and ARGV Variables

`ARGC` and `ARGV` provide access to command-line arguments.

Example:

```bash
awk '
BEGIN {
    print "Argument Count:", ARGC

    for (i = 0; i < ARGC; i++)
        print "ARGV[" i "]:", ARGV[i]
}
' employees.txt
```

`ARGV` contains the command-line arguments passed to AWK. AWK also interprets eligible argument entries as input filenames or variable assignments during normal processing.

# 🗁 Passing Variables with -v

The `-v` option assigns a variable before AWK executes its `BEGIN` block.

**Pass a name:**

```bash
awk -v employee="John" '
BEGIN {
    print "Employee:", employee
}
'
```

**Pass a numeric threshold:**

```bash
awk -v minimum=50000 '
$4 >= minimum {
    print $2, $4
}
' employees.txt
```

**Pass multiple variables:**

```bash
awk -v department="IT" -v minimum=50000 '
$3 == department && $4 >= minimum {
    print $2, $4
}
' employees.txt
```

This is generally preferable to interpolating shell variables directly into AWK source code.

# 🗁 Formatting Variables

AWK provides variables for controlling output formatting.

**OFS:**

```bash
awk 'BEGIN {
    OFS = " | "
    print "ID", "Name", "Department"
}'
```

**ORS:**

```bash
awk 'BEGIN {
    ORS = " "
    print "Linux"
    print "Ubuntu"
    print "Debian"
}'
```

**OFMT:**

`OFMT` controls the default numeric format used by `print`.

```bash
awk 'BEGIN {
    OFMT = "%.2f"
    print 10 / 3
}'
```

Output:

```text
3.33
```

**CONVFMT:**

`CONVFMT` controls the default format used when converting a number to a string in general string-conversion contexts.

```bash
awk 'BEGIN {
    CONVFMT = "%.2f"
    value = 10 / 3
    text = value ""
    print text
}'
```

For predictable report formatting, prefer `printf`.

# 🗁 User-Defined Variables in Reports

Create an employee salary report using variables.

```bash
awk '
BEGIN {
    total_salary = 0
    employee_count = 0

    print "Employee Salary Report"
    print "----------------------"
}
{
    name = $2
    department = $3
    salary = $4

    total_salary += salary
    employee_count++

    printf "%-12s %-12s %10.2f\n", name, department, salary
}
END {
    print "----------------------"

    if (employee_count > 0) {
        average_salary = total_salary / employee_count

        printf "Employees: %d\n", employee_count
        printf "Total Salary: %.2f\n", total_salary
        printf "Average Salary: %.2f\n", average_salary
    }
}
' employees.txt
```

This example demonstrates how variables store individual field values and accumulate report statistics.

# 🗁 Variable Scope

AWK variables are generally global within a program unless they are function parameters or local variables declared through a function's parameter list.

For example:

```awk
function calculate_total(value) {
    total += value
}

{
    calculate_total($4)
}

END {
    print total
}
```

Here, `total` is a global variable.

AWK supports local function variables by declaring additional parameters after the named function parameters.

Example:

```awk
function calculate_average(total, count, result) {
    result = total / count
    return result
}
```

In this example, `result` is local to the function. The first two parameters are actual function arguments.

Local-variable conventions become especially important in larger AWK programs.

# 🗁 Arrays and Variables

AWK supports associative arrays that store values using string keys.

Example:

```bash
awk '
{
    department_count[$3]++
}
END {
    for (department in department_count)
        print department, department_count[department]
}
' employees.txt
```

This counts employees by department.

Associative arrays are covered in more detail when studying AWK functions and data structures.

# 🗁 Common Variable Operations

| Operation | Example |
|---|---|
| Assign | `count = 10` |
| Increment | `count++` |
| Decrement | `count--` |
| Add | `total += $4` |
| Subtract | `balance -= amount` |
| Multiply | `price *= quantity` |
| Divide | `total /= count` |
| Concatenate | `full_name = first " " last` |
| Compare | `salary >= minimum` |
| Read environment | `ENVIRON["HOME"]` |
| Read field count | `NF` |
| Read record number | `NR` |

# 🗁 Practical Example: Employee Salary Analysis

Create a sample input file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
105 David Marketing 48000
106 Robert IT 65000
EOF
```

Create `salary-report.awk`:

```awk
BEGIN {
    total_salary = 0
    highest_salary = 0
    employee_count = 0
}

{
    name = $2
    salary = $4

    total_salary += salary
    employee_count++

    if (salary > highest_salary) {
        highest_salary = salary
        highest_employee = name
    }
}

END {
    print "Employee Salary Analysis"
    print "------------------------"
    print "Employee Count:", employee_count
    print "Total Salary:", total_salary

    if (employee_count > 0) {
        printf "Average Salary: %.2f\n", total_salary / employee_count
        print "Highest Salary:", highest_salary
        print "Highest Paid Employee:", highest_employee
    }
}
```

Execute:

```bash
awk -f salary-report.awk employees.txt
```

# 🗁 Common Mistakes

**Confusing assignment and comparison**

Incorrect:

```awk
if (salary = 50000)
    print "Matched"
```

Correct:

```awk
if (salary == 50000)
    print "Matched"
```

**Using an uninitialized variable accidentally**

Initialize important counters and totals explicitly.

```awk
BEGIN {
    total = 0
    count = 0
}
```

**Confusing `NF` and `$NF`**

* `NF` is the number of fields.
* `$NF` is the value of the last field.

**Using shell variables without passing them correctly**

Prefer:

```bash
awk -v name="$USER_NAME" 'BEGIN { print name }'
```

This avoids inserting shell-provided text directly into AWK source code.

**Assuming all numeric-looking fields are valid numbers**

Validate input when calculations depend on external data.

**Reusing built-in variable names**

Avoid assigning application-specific meanings to variables such as `NR`, `NF`, `FS`, or `OFS`.

# 🗁 Best Practices

* Use descriptive variable names.
* Initialize counters and totals in `BEGIN`.
* Use `-v` for shell-to-AWK variable passing.
* Use built-in variables instead of manually tracking information already available.
* Use `printf` for predictable numeric formatting.
* Check record counts before calculating averages.
* Avoid reusing built-in variable names.
* Keep global variables limited in larger programs.
* Use local function variables when writing reusable functions.
* Validate external input before performing calculations.

# 🗁 Practical Exercises

Use the following sample file:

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

1. Create a variable named `name` and assign it an employee name.
2. Create two numeric variables and perform arithmetic operations.
3. Calculate the total employee salary using a variable.
4. Calculate the average salary.
5. Count the number of employees.
6. Display `NR` and `FNR` for multiple input files.
7. Print the current filename using `FILENAME`.
8. Display the system `HOME` environment variable.
9. Pass a minimum salary using `-v`.
10. Pass a department name using `-v`.
11. Count employees by department using an associative array.
12. Find the employee with the highest salary.
13. Generate a formatted salary report using variables.
14. Use `OFS` to generate pipe-separated output.
15. Use `printf` to display salary values with two decimal places.

# 🗁 Summary

AWK variables provide the foundation for calculations, data processing, and report generation.

| Variable Category | Examples |
|---|---|
| User-defined | `total`, `count`, `salary` |
| Record and field | `NR`, `FNR`, `NF`, `FILENAME` |
| Input formatting | `FS`, `RS` |
| Output formatting | `OFS`, `ORS`, `OFMT` |
| Environment | `ENVIRON` |
| Arguments | `ARGC`, `ARGV` |
| Conversion | `CONVFMT` |

Understanding variables makes it possible to build more advanced AWK programs involving conditional statements, loops, functions, and data aggregation.
