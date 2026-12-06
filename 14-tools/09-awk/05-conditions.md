# AWK Conditional Statements

Conditional statements allow AWK programs to make decisions based on input data or calculated values.

They control which operations execute depending on whether a condition evaluates to true or false.

AWK supports several conditional mechanisms:

* `if`
* `if...else`
* `if...else if...else`
* Nested `if` statements
* `switch` statements (GNU AWK extension)
* Ternary conditional operator `?:`
* Logical and comparison expressions

Conditional statements are essential for filtering records, validating data, classifying values, and generating reports.

# 🗁 Understanding Conditions

AWK evaluates expressions as either true or false.

A condition is false when its value is:

* Numeric zero.
* An empty string.
* A string that converts to numeric zero.

Other nonempty strings and nonzero numeric values are generally true.

Example:

```bash
awk 'BEGIN {
    value = 10

    if (value)
        print "Condition is true"
}'
```

Output:

```text
Condition is true
```

A condition can use comparison operators:

```awk
salary >= 50000
```

It can also combine multiple expressions:

```awk
age >= 18 && salary >= 30000
```

# 🗁 if Statement

The `if` statement executes a block when its condition is true.

Syntax:

```awk
if (condition) {
    statements
}
```

Example:

```bash
awk 'BEGIN {
    age = 25

    if (age >= 18) {
        print "Adult"
    }
}'
```

Output:

```text
Adult
```

**Single-statement form:**

```awk
if (age >= 18)
    print "Adult"
```

Using braces is recommended, particularly when a condition contains multiple statements.

# 🗁 if...else Statement

The `if...else` statement selects between two alternatives.

Syntax:

```awk
if (condition) {
    statements_if_true
} else {
    statements_if_false
}
```

Example:

```bash
awk 'BEGIN {
    age = 16

    if (age >= 18) {
        print "Adult"
    } else {
        print "Minor"
    }
}'
```

Output:

```text
Minor
```

**Check employee salary:**

```bash
awk '
{
    if ($4 >= 50000) {
        print $2, "High Salary"
    } else {
        print $2, "Standard Salary"
    }
}
' employees.txt
```

# 🗁 if...else if...else Statement

Use `else if` when multiple conditions must be evaluated in sequence.

Syntax:

```awk
if (condition1) {
    statements
} else if (condition2) {
    statements
} else if (condition3) {
    statements
} else {
    default_statements
}
```

AWK evaluates conditions from top to bottom. Once a condition matches, its block executes and the remaining branches are skipped.

Example:

```bash
awk 'BEGIN {
    marks = 85

    if (marks >= 90) {
        print "Grade: A+"
    } else if (marks >= 80) {
        print "Grade: A"
    } else if (marks >= 70) {
        print "Grade: B"
    } else if (marks >= 60) {
        print "Grade: C"
    } else if (marks >= 40) {
        print "Grade: D"
    } else {
        print "Grade: F"
    }
}'
```

Output:

```text
Grade: A
```

**Important:** Arrange range conditions carefully. Check higher thresholds first to prevent a broad condition from matching prematurely.

# 🗁 Nested if Statements

A nested `if` statement places one conditional statement inside another.

Example:

```bash
awk 'BEGIN {
    age = 25
    salary = 50000

    if (age >= 18) {
        if (salary >= 40000) {
            print "Eligible"
        } else {
            print "Insufficient Salary"
        }
    } else {
        print "Age Requirement Not Met"
    }
}'
```

Output:

```text
Eligible
```

Nested conditions are useful when one decision depends on another.

# 🗁 Logical Operators in Conditions

Logical operators combine multiple conditions.

| Operator | Meaning | Example |
|---|---|---|
| `&&` | AND | `age >= 18 && salary >= 30000` |
| `||` | OR | `department == "IT" || department == "HR"` |
| `!` | NOT | `!active` |

**Logical AND:**

Both conditions must be true.

```bash
awk '
$3 == "IT" && $4 >= 50000 {
    print $2, $4
}
' employees.txt
```

**Logical OR:**

At least one condition must be true.

```bash
awk '
$3 == "IT" || $3 == "HR" {
    print $2, $3
}
' employees.txt
```

**Logical NOT:**

Reverses the result of a condition.

```bash
awk '
!($4 >= 50000) {
    print $2, "Below Threshold"
}
' employees.txt
```

# 🗁 Comparison Operators

Comparison operators are commonly used inside conditional statements.

| Operator | Description | Example |
|---|---|---|
| `==` | Equal | `status == "Active"` |
| `!=` | Not equal | `status != "Active"` |
| `>` | Greater than | `salary > 50000` |
| `<` | Less than | `salary < 50000` |
| `>=` | Greater than or equal | `marks >= 80` |
| `<=` | Less than or equal | `age <= 60` |

Example:

```bash
awk '
{
    if ($4 >= 50000) {
        print $2, "Qualified"
    }
}
' employees.txt
```

# 🗁 String Comparisons

AWK can compare strings using comparison operators.

Example:

```bash
awk '
{
    if ($3 == "IT") {
        print $2, "Works in IT"
    }
}
' employees.txt
```

String comparisons are case-sensitive by default in standard AWK.

For example:

```awk
"IT" == "it"
```

This evaluates to false.

# 🗁 Regular Expressions in Conditions

Regular expressions can be used to test whether a string matches a pattern.

The `~` operator checks whether a value matches a regular expression.

The `!~` operator checks whether it does not match.

Example:

```bash
awk '
$2 ~ /^J/ {
    print $2
}
' employees.txt
```

This prints employee names beginning with `J`.

**Exclude names beginning with J:**

```bash
awk '
$2 !~ /^J/ {
    print $2
}
' employees.txt
```

**Match a department containing the text `IT`:**

```bash
awk '
$3 ~ /IT/ {
    print $2, $3
}
' employees.txt
```

# 🗁 Ternary Conditional Operator

The ternary operator provides a compact way to select one of two values.

Syntax:

```awk
condition ? value_if_true : value_if_false
```

Example:

```bash
awk 'BEGIN {
    age = 20

    result = age >= 18 ? "Adult" : "Minor"

    print result
}'
```

Output:

```text
Adult
```

**Classify employee salaries:**

```bash
awk '
{
    status = $4 >= 50000 ? "High Salary" : "Standard Salary"

    print $2, status
}
' employees.txt
```

**Use nested ternary expressions:**

```bash
awk 'BEGIN {
    marks = 85

    grade = marks >= 90 ? "A+" :
            marks >= 80 ? "A" :
            marks >= 70 ? "B" :
            marks >= 60 ? "C" : "F"

    print grade
}'
```

For complicated decision logic, prefer `if...else if...else` because it is easier to read and maintain.

# 🗁 switch Statement in GNU AWK

GNU AWK supports a `switch` statement for selecting among multiple alternatives.

It is a GNU AWK extension and is not part of POSIX AWK.

Syntax:

```awk
switch (expression) {
    case value1:
        statements
        break

    case value2:
        statements
        break

    default:
        statements
}
```

Example:

```bash
gawk 'BEGIN {
    department = "IT"

    switch (department) {
        case "IT":
            print "Information Technology"
            break

        case "HR":
            print "Human Resources"
            break

        case "Finance":
            print "Finance Department"
            break

        default:
            print "Unknown Department"
    }
}'
```

Output:

```text
Information Technology
```

Use `gawk` explicitly when relying on GNU-specific language features.

# 🗁 Conditions with BEGIN and END

Conditional statements can be used inside `BEGIN` and `END` blocks.

**BEGIN example:**

```bash
awk '
BEGIN {
    minimum_salary = 30000

    if (minimum_salary > 0) {
        print "Salary validation enabled"
    }
}
'
```

**END example:**

```bash
awk '
{
    total += $4
    count++
}
END {
    if (count > 0) {
        print "Average Salary:", total / count
    } else {
        print "No employee records found"
    }
}
' employees.txt
```

# 🗁 Conditions with Input Records

Conditional statements can evaluate individual input records.

Example:

```bash
awk '
{
    if ($4 >= 50000) {
        print $2, $4
    }
}
' employees.txt
```

The condition is evaluated for each record.

**Check the number of fields:**

```bash
awk '
{
    if (NF == 4) {
        print "Valid Record:", $0
    } else {
        print "Invalid Record:", $0
    }
}
' employees.txt
```

**Check empty records:**

```bash
awk '
NF == 0 {
    print "Empty record found at:", NR
}
' employees.txt
```

# 🗁 Practical Example: Employee Classification

Create an input file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
105 David Marketing 30000
106 Robert IT 65000
EOF
```

Classify employees based on salary:

```bash
awk '
{
    if ($4 >= 60000) {
        category = "Senior Salary"
    } else if ($4 >= 45000) {
        category = "Medium Salary"
    } else {
        category = "Entry Salary"
    }

    printf "%-10s %-12s %10.2f %s\n", $2, $3, $4, category
}
' employees.txt
```

# 🗁 Practical Example: Pass and Fail Report

Create a marks file:

```bash
cat > students.txt <<'EOF'
101 John 85
102 Jane 72
103 Michael 35
104 Sarah 90
105 David 48
EOF
```

Generate a result report:

```bash
awk '
BEGIN {
    pass_count = 0
    fail_count = 0
}
{
    name = $2
    marks = $3

    if (marks >= 40) {
        result = "PASS"
        pass_count++
    } else {
        result = "FAIL"
        fail_count++
    }

    printf "%-12s %5d %s\n", name, marks, result
}
END {
    print "--------------------------"
    print "Passed:", pass_count
    print "Failed:", fail_count
    print "Total:", pass_count + fail_count
}
' students.txt
```

# 🗁 Practical Example: Validate Employee Records

A record should contain exactly four fields, and its salary should be numeric and nonnegative.

```bash
cat > employees.csv <<'EOF'
101,John,IT,50000
102,Jane,HR,45000
103,Michael,Finance,invalid
104,Sarah,IT,55000
105,David,Marketing,-1000
106,Robert
EOF
```

Validation program:

```bash
awk -F, '
{
    if (NF != 4) {
        print "Invalid field count:", $0
        next
    }

    if ($4 !~ /^[0-9]+([.][0-9]+)?$/) {
        print "Invalid salary:", $0
        next
    }

    if ($4 < 0) {
        print "Negative salary:", $0
        next
    }

    print "Valid record:", $0
}
' employees.csv
```

This example uses `next` to skip the remaining processing for an invalid record.

The regular expression validates a nonnegative decimal number with at least one digit before the optional decimal point.

# 🗁 Practical Example: Department-Based Report

```bash
awk '
BEGIN {
    print "Department Report"
}
{
    if ($3 == "IT") {
        print $2, "Information Technology"
    } else if ($3 == "HR") {
        print $2, "Human Resources"
    } else if ($3 == "Finance") {
        print $2, "Finance"
    } else {
        print $2, "Other Department"
    }
}
' employees.txt
```

# 🗁 Conditional Execution Flow

The following diagram illustrates how an `if...else if...else` statement evaluates conditions.

```mermaid
flowchart TD
    A["Start"] --> B["Evaluate condition 1"]
    B --> C{"Condition 1 true?"}
    C -->|Yes| D["Execute block 1"]
    C -->|No| E["Evaluate condition 2"]
    E --> F{"Condition 2 true?"}
    F -->|Yes| G["Execute block 2"]
    F -->|No| H["Execute else block"]
    D --> I["Continue program"]
    G --> I
    H --> I
```

# 🗁 Common Mistakes

**Using assignment instead of comparison**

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

**Incorrect condition ordering**

Incorrect:

```awk
if (marks >= 40)
    grade = "Pass"
else if (marks >= 80)
    grade = "Excellent"
```

The second condition is unreachable for marks of 80 or higher because the first condition already matches.

Correct:

```awk
if (marks >= 80)
    grade = "Excellent"
else if (marks >= 40)
    grade = "Pass"
else
    grade = "Fail"
```

**Confusing AND and OR**

Incorrect for requiring both conditions:

```awk
if (age >= 18 || salary >= 30000)
    print "Eligible"
```

Correct:

```awk
if (age >= 18 && salary >= 30000)
    print "Eligible"
```

**Ignoring string case**

`"IT"` and `"it"` are different strings in ordinary case-sensitive comparisons.

**Using overly complicated ternary expressions**

Use ordinary conditional blocks when the decision requires multiple operations or several branches.

**Forgetting braces**

Braces make multi-statement conditional blocks clearer and prevent accidental changes in program behavior when adding statements.

# 🗁 Best Practices

* Use braces for conditional blocks.
* Order range conditions from highest to lowest when appropriate.
* Use `&&` when every condition must be satisfied.
* Use `||` when at least one condition must be satisfied.
* Use regular expressions for pattern-based validation.
* Prefer readable `if...else` blocks over deeply nested ternary expressions.
* Use `next` to skip invalid or unwanted records.
* Validate external data before performing calculations.
* Avoid GNU-specific `switch` when portability to POSIX AWK is required.
* Use descriptive variable names for classification results.

# 🗁 Practical Exercises

Use the following sample file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
105 David Marketing 30000
106 Robert IT 65000
EOF
```

Complete these exercises:

1. Display employees whose salary is greater than 50000.
2. Classify employees as high salary or standard salary.
3. Classify salaries into three categories: high, medium, and low.
4. Display employees belonging to IT or HR.
5. Display employees who do not belong to IT.
6. Find employees whose names begin with `J`.
7. Use a nested `if` statement to check department and salary.
8. Use a ternary operator to classify salary eligibility.
9. Generate a pass/fail report from student marks.
10. Validate that each employee record contains exactly four fields.
11. Reject records with invalid or negative salary values.
12. Generate a department-specific report.
13. Use GNU AWK's `switch` statement to classify departments.
14. Count employees who satisfy multiple conditions.
15. Generate a summary showing the number of high-, medium-, and low-salary employees.

# 🗁 Summary

Conditional statements control the execution flow of AWK programs.

| Construct | Purpose |
|---|---|
| `if` | Execute statements when a condition is true |
| `if...else` | Choose between two alternatives |
| `else if` | Evaluate multiple alternatives |
| Nested `if` | Evaluate dependent conditions |
| `&&` | Require multiple conditions |
| `||` | Accept at least one condition |
| `!` | Reverse a condition |
| `~` | Match a regular expression |
| `!~` | Reject a regular expression match |
| `?:` | Select between two expressions |
| `switch` | Select among multiple alternatives in GNU AWK |

Conditional statements make AWK useful for filtering, validation, classification, and data-driven reporting.
