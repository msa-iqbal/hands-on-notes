# AWK Functions

Functions are reusable blocks of code that perform specific operations.

They help organize AWK programs, reduce repeated code, and make complex data-processing tasks easier to maintain.

AWK supports several categories of functions:

* Built-in string functions.
* Built-in mathematical functions.
* Built-in input and output functions.
* User-defined functions.
* Recursive functions.
* Functions with local variables.

Functions can accept arguments, perform operations, and return values.

# 🗁 Function Syntax

The general syntax of an AWK function is:

```awk
function function_name(parameters) {
    statements
    return value
}
```

Components:

* `function`: Declares a function.
* `function_name`: Name of the function.
* `parameters`: Values passed to the function.
* `statements`: Operations performed by the function.
* `return`: Sends a result back to the caller.

# 🗁 Calling a Function

A function is executed when it is called.

Example:

```bash
awk '
function greet() {
    print "Hello from AWK"
}
BEGIN {
    greet()
}
'
```

Output:

```text
Hello from AWK
```

A function can be called from `BEGIN`, normal record-processing rules, `END`, or another function.

# 🗁 Functions with Parameters

Functions can receive values through parameters.

Example:

```bash
awk '
function greet(name) {
    print "Hello,", name
}
BEGIN {
    greet("John")
    greet("Jane")
}
'
```

Output:

```text
Hello, John
Hello, Jane
```

A function can accept multiple parameters.

```bash
awk '
function employee_info(id, name, department) {
    printf "ID: %s, Name: %s, Department: %s\n", id, name, department
}
BEGIN {
    employee_info(101, "John", "IT")
    employee_info(102, "Jane", "HR")
}
'
```

# 🗁 Returning Values

The `return` statement sends a value back to the calling expression.

Example:

```bash
awk '
function add(a, b) {
    return a + b
}
BEGIN {
    result = add(10, 20)
    print "Result:", result
}
'
```

Output:

```text
Result: 30
```

A returned value can be assigned to a variable, printed, or used in another expression.

# 🗁 Functions with Local Variables

AWK does not use a separate declaration keyword for local variables.

Instead, additional parameters in the function parameter list can be used as local variables.

Example:

```awk
function calculate_average(total, count, result) {
    result = total / count
    return result
}
```

In this example:

* `total` is a function argument.
* `count` is a function argument.
* `result` is a local variable when the function is called with only two arguments.

Call the function:

```bash
awk '
function calculate_average(total, count, result) {
    result = total / count
    return result
}
BEGIN {
    print calculate_average(500, 5)
}
'
```

Output:

```text
100
```

**Important:** Local variables are positional. They must appear after all intended function arguments in the parameter list.

# 🗁 Scalar Arguments and Arrays

AWK handles scalar arguments and array arguments differently.

* Scalar arguments are passed by value.
* Arrays are passed by reference.

Changing a scalar parameter does not modify the original scalar variable.

Example:

```bash
awk '
function change_value(value) {
    value = 100
}
BEGIN {
    number = 10

    change_value(number)

    print number
}
'
```

Output:

```text
10
```

An array argument refers to the original array.

Example:

```bash
awk '
function update_array(data) {
    data["status"] = "Active"
}
BEGIN {
    update_array(employee)

    print employee["status"]
}
'
```

Output:

```text
Active
```

This behavior is important when designing functions that modify arrays.

# 🗁 Built-in String Functions

AWK provides several built-in functions for manipulating strings.

| Function | Description |
|---|---|
| `length(string)` | Returns string length |
| `substr(string, start, length)` | Extracts part of a string |
| `index(string, substring)` | Returns the position of a substring |
| `tolower(string)` | Converts text to lowercase |
| `toupper(string)` | Converts text to uppercase |
| `split(string, array, separator)` | Splits a string into an array |
| `sub(regex, replacement, target)` | Replaces the first match |
| `gsub(regex, replacement, target)` | Replaces all matches |
| `match(string, regex)` | Searches for a regular expression |
| `sprintf(format, arguments...)` | Formats a string and returns it |

# 🗁 length() Function

`length()` returns the number of characters in a string.

Syntax:

```awk
length(string)
```

Example:

```bash
awk 'BEGIN {
    text = "Hello AWK"

    print length(text)
}'
```

Output:

```text
9
```

It can also be used to count the number of characters in a field.

```bash
awk '{
    print $2, length($2)
}' employees.txt
```

When called without an argument, `length()` returns the length of the current record in commonly used AWK implementations.

# 🗁 substr() Function

`substr()` extracts a portion of a string.

Syntax:

```awk
substr(string, start, length)
```

Parameters:

* `string`: Original string.
* `start`: Starting character position, beginning at 1.
* `length`: Optional number of characters to extract.

Example:

```bash
awk 'BEGIN {
    text = "Programming"

    print substr(text, 1, 7)
    print substr(text, 8)
}'
```

Output:

```text
Program
ming
```

# 🗁 index() Function

`index()` returns the starting position of a substring.

Syntax:

```awk
index(string, substring)
```

Example:

```bash
awk 'BEGIN {
    text = "Hello Programming"

    print index(text, "Programming")
    print index(text, "Python")
}'
```

Output:

```text
7
0
```

A result of zero means the substring was not found.

# 🗁 tolower() Function

`tolower()` converts uppercase characters to lowercase.

Example:

```bash
awk 'BEGIN {
    text = "HELLO WORLD"

    print tolower(text)
}'
```

Output:

```text
hello world
```

Useful for case-insensitive comparisons:

```bash
awk '
tolower($3) == "it" {
    print $2, $3
}
' employees.txt
```

# 🗁 toupper() Function

`toupper()` converts lowercase characters to uppercase.

Example:

```bash
awk 'BEGIN {
    text = "hello world"

    print toupper(text)
}'
```

Output:

```text
HELLO WORLD
```

# 🗁 split() Function

`split()` divides a string into an array using a separator.

Syntax:

```awk
split(string, array, separator)
```

The function returns the number of elements created.

Example:

```bash
awk 'BEGIN {
    text = "John,IT,50000"

    count = split(text, employee, ",")

    print "Fields:", count
    print employee[1]
    print employee[2]
    print employee[3]
}'
```

Output:

```text
Fields: 3
John
IT
50000
```

The separator is optional. When omitted, AWK uses the current field separator `FS`.

**Split using a regular expression:**

```bash
awk 'BEGIN {
    text = "John|IT,50000 HR"

    count = split(text, fields, /[|, ]+/)

    for (i = 1; i <= count; i++) {
        print fields[i]
    }
}'
```

# 🗁 sub() Function

`sub()` replaces the first occurrence of a regular expression match.

Syntax:

```awk
sub(regex, replacement, target)
```

Example:

```bash
awk 'BEGIN {
    text = "Linux is powerful. Linux is flexible."

    sub(/Linux/, "Ubuntu", text)

    print text
}'
```

Output:

```text
Ubuntu is powerful. Linux is flexible.
```

The function returns the number of substitutions performed: `1` when a replacement occurs and `0` otherwise.

If the target argument is omitted, the current record `$0` is used.

# 🗁 gsub() Function

`gsub()` replaces every occurrence of a regular expression match.

Example:

```bash
awk 'BEGIN {
    text = "Linux is powerful. Linux is flexible."

    gsub(/Linux/, "Ubuntu", text)

    print text
}'
```

Output:

```text
Ubuntu is powerful. Ubuntu is flexible.
```

The function returns the number of substitutions performed.

**Replace spaces with underscores:**

```bash
awk 'BEGIN {
    text = "Hello AWK Programming"

    gsub(/ /, "_", text)

    print text
}'
```

Output:

```text
Hello_AWK_Programming
```

# 🗁 match() Function

`match()` searches a string for a regular expression.

Syntax:

```awk
match(string, regex)
```

It returns the starting position of the first match, or zero if no match is found.

It also sets two built-in variables:

* `RSTART`: Starting position of the match.
* `RLENGTH`: Length of the matched text.

Example:

```bash
awk 'BEGIN {
    text = "Learning AWK Programming"

    position = match(text, /AWK/)

    print "Position:", position
    print "Matched Text:", substr(text, RSTART, RLENGTH)
}'
```

Output:

```text
Position: 10
Matched Text: AWK
```

# 🗁 sprintf() Function

`sprintf()` formats values and returns the formatted string without printing it directly.

Syntax:

```awk
sprintf(format, arguments...)
```

Example:

```bash
awk 'BEGIN {
    name = "John"
    salary = 50000

    result = sprintf("Employee: %s, Salary: %.2f", name, salary)

    print result
}'
```

Output:

```text
Employee: John, Salary: 50000.00
```

Unlike `printf`, `sprintf()` returns the formatted result as a string.

# 🗁 Built-in Mathematical Functions

AWK includes mathematical functions for calculations.

| Function | Description |
|---|---|
| `int(x)` | Returns the integer part by truncating toward zero |
| `sqrt(x)` | Returns square root |
| `exp(x)` | Returns exponential value |
| `log(x)` | Returns natural logarithm |
| `sin(x)` | Returns sine |
| `cos(x)` | Returns cosine |
| `atan2(y, x)` | Returns the arctangent of `y/x`, accounting for the quadrant |
| `rand()` | Returns a pseudorandom number between 0 and 1 |
| `srand(seed)` | Seeds the pseudorandom number generator |

# 🗁 int() Function

`int()` truncates a number toward zero.

Example:

```bash
awk 'BEGIN {
    print int(10.75)
    print int(10.25)
    print int(-10.75)
}'
```

Output:

```text
10
10
-10
```

# 🗁 sqrt() Function

`sqrt()` calculates the square root of a number.

```bash
awk 'BEGIN {
    print sqrt(25)
    print sqrt(100)
}'
```

Output:

```text
5
10
```

# 🗁 exp() and log() Functions

`exp(x)` calculates \(e^x\).

`log(x)` calculates the natural logarithm.

Example:

```bash
awk 'BEGIN {
    print exp(1)
    print log(10)
}'
```

These functions require mathematically valid input. For example, `log()` requires a positive argument.

# 🗁 sin() and cos() Functions

AWK's trigonometric functions use radians.

Example:

```bash
awk 'BEGIN {
    pi = atan2(0, -1)

    print sin(pi / 2)
    print cos(0)
}'
```

Output:

```text
1
1
```

# 🗁 rand() and srand() Functions

`rand()` generates a pseudorandom value between zero (inclusive) and one (exclusive).

Example:

```bash
awk 'BEGIN {
    print rand()
}'
```

To generate a random integer from 1 to 100:

```bash
awk 'BEGIN {
    srand()
    number = int(rand() * 100) + 1

    print number
}'
```

`srand()` initializes the pseudorandom number generator. Calling `srand()` without an argument uses an implementation-dependent seed, commonly based on the current time.

For reproducible output, supply a fixed seed:

```bash
awk 'BEGIN {
    srand(42)

    for (i = 1; i <= 5; i++) {
        print int(rand() * 100) + 1
    }
}'
```

# 🗁 User-Defined Function: Calculate Average

Create a reusable function to calculate an average.

```bash
awk '
function average(total, count) {
    if (count == 0)
        return 0

    return total / count
}
BEGIN {
    total = 500
    count = 5

    print "Average:", average(total, count)
}
'
```

Output:

```text
Average: 100
```

# 🗁 User-Defined Function: Salary Classification

Create a function that classifies employee salaries.

```bash
awk '
function salary_category(salary) {
    if (salary >= 60000)
        return "High"

    if (salary >= 40000)
        return "Medium"

    return "Low"
}
{
    print $2, salary_category($4)
}
' employees.txt
```

# 🗁 User-Defined Function: String Cleaning

Create a function that removes leading and trailing whitespace.

```bash
awk '
function trim(text) {
    sub(/^[[:space:]]+/, "", text)
    sub(/[[:space:]]+$/, "", text)

    return text
}
BEGIN {
    text = "   Hello AWK   "

    print "[" trim(text) "]"
}
'
```

Output:

```text
[Hello AWK]
```

# 🗁 Recursive Functions

A recursive function calls itself to solve a problem.

Example: Calculate factorial.

```bash
awk '
function factorial(n) {
    if (n <= 1)
        return 1

    return n * factorial(n - 1)
}
BEGIN {
    print factorial(5)
}'
```

Output:

```text
120
```

The calculation follows this sequence:

```text
5! = 5 × 4 × 3 × 2 × 1
   = 120
```

Recursive functions should have a termination condition to prevent infinite recursion.

# 🗁 Function Prototypes and Definition Placement

AWK programs can define functions before or after the rules that call them.

For larger programs, placing function definitions near the end can improve organization.

Example:

```awk
BEGIN {
    print calculate(10, 20)
}

function calculate(a, b) {
    return a + b
}
```

The function definition is available to the program regardless of its textual position.

# 🗁 Built-in Input and Output Functions

AWK also provides functions for reading and writing data.

| Function | Description |
|---|---|
| `getline` | Reads the next input record or reads from a specified source |
| `close(file)` | Closes a file or pipe opened by AWK |
| `system(command)` | Executes a system command |

**Using system():**

```bash
awk 'BEGIN {
    system("date")
}'
```

This executes the system's `date` command.

**Using close():**

When reading from or writing to external files and pipes, `close()` can release the associated resource.

```awk
BEGIN {
    command = "date"
    command | getline current_date
    close(command)

    print current_date
}
```

Use external command execution carefully, especially when commands contain data originating from untrusted input.

# 🗁 Practical Example: Employee Report with Functions

Create a sample file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
105 David Marketing 30000
EOF
```

Create `employee-report.awk`:

```awk
function salary_category(salary) {
    if (salary >= 60000)
        return "High"

    if (salary >= 40000)
        return "Medium"

    return "Low"
}

function format_salary(salary) {
    return sprintf("%.2f", salary)
}

BEGIN {
    total_salary = 0
    employee_count = 0

    print "Employee Report"
    print "--------------------------------"
}

{
    name = $2
    department = $3
    salary = $4

    total_salary += salary
    employee_count++

    printf "%-12s %-12s %10s %s\n", \
        name, department, \
        format_salary(salary), \
        salary_category(salary)
}

END {
    print "--------------------------------"

    if (employee_count > 0) {
        average = total_salary / employee_count

        printf "Employees: %d\n", employee_count
        printf "Total Salary: %.2f\n", total_salary
        printf "Average Salary: %.2f\n", average
    }
}
```

Execute:

```bash
awk -f employee-report.awk employees.txt
```

# 🗁 Practical Example: Validate Email-Like Values

Use a function to perform a basic email-format check.

```bash
awk '
function valid_email(email) {
    return email ~ /^[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]+$/
}
BEGIN {
    emails[1] = "john@example.com"
    emails[2] = "invalid-email"
    emails[3] = "jane@company.org"

    for (i = 1; i <= 3; i++) {
        if (valid_email(emails[i]))
            print emails[i], "Valid format"
        else
            print emails[i], "Invalid format"
    }
}
'
```

This is a basic syntax check, not a complete validation of every address permitted by email standards.

# 🗁 Practical Example: Count Words in a String

Use `split()` and `length()` to count words and characters.

```bash
awk '
function word_count(text, words) {
    if (text ~ /^[[:space:]]*$/)
        return 0

    return split(text, words, /[[:space:]]+/)
}
BEGIN {
    text = "Learning AWK makes text processing easier"

    print "Characters:", length(text)
    print "Words:", word_count(text)
}
'
```

# 🗁 Function Execution Flow

The following diagram illustrates how a function receives arguments, performs operations, and returns a value.

```mermaid
flowchart TD
    A["Start"] --> B["Call function"]
    B --> C["Pass arguments"]
    C --> D["Execute function body"]
    D --> E{"Return statement?"}
    E -->|Yes| F["Return value"]
    E -->|No| G["Return without explicit value"]
    F --> H["Continue caller"]
    G --> H
    H --> I["End"]
```

# 🗁 Common Mistakes

**Forgetting the return statement**

A function without an explicit return value does not provide the intended calculated result.

Incorrect:

```awk
function add(a, b) {
    result = a + b
}
```

Correct:

```awk
function add(a, b) {
    return a + b
}
```

**Using local variables incorrectly**

AWK uses additional function parameters for local variables.

Correct:

```awk
function calculate(a, b, result) {
    result = a + b
    return result
}
```

**Confusing scalar and array arguments**

Scalar arguments are passed by value, while arrays are passed by reference.

**Forgetting that substr() positions begin at 1**

AWK string positions are one-based, not zero-based.

**Confusing sub() and gsub()**

* `sub()` replaces the first match.
* `gsub()` replaces all matches.

**Assuming index() returns zero-based positions**

`index()` returns a one-based position. It returns zero when no match exists.

**Using recursive functions without a base case**

Always include a termination condition.

**Assuming all AWK implementations support the same extensions**

Use portable built-in functions when scripts must work across different AWK implementations.

# 🗁 Best Practices

* Give functions descriptive names.
* Keep each function focused on one responsibility.
* Use parameters instead of relying excessively on global variables.
* Return calculated values explicitly.
* Use additional function parameters for local variables.
* Document complex function behavior.
* Validate arguments before performing calculations.
* Use `sprintf()` when a formatted string must be returned.
* Use `gsub()` for global replacement and `sub()` for first-match replacement.
* Include termination conditions in recursive functions.
* Avoid unnecessary recursion for simple repetitive operations.
* Prefer portable AWK features when cross-platform compatibility matters.

# 🗁 Practical Exercises

Complete these exercises:

1. Create a function that adds two numbers.
2. Create a function that calculates an employee's annual salary from monthly salary.
3. Create a function that calculates the average of three numbers.
4. Create a function that returns the highest of two numbers.
5. Create a function that converts text to uppercase.
6. Create a function that removes leading and trailing whitespace.
7. Use `length()` to count characters in employee names.
8. Use `substr()` to extract the first three characters of a department name.
9. Use `split()` to divide comma-separated records.
10. Use `sub()` to replace the first occurrence of a word.
11. Use `gsub()` to replace all spaces with underscores.
12. Use `match()` to locate a numeric pattern.
13. Use `sprintf()` to generate formatted salary strings.
14. Create a recursive function to calculate factorial.
15. Create a function that classifies employees by salary.
16. Create a function that validates whether a salary is a nonnegative integer or decimal.
17. Create a reusable function that counts words in a string.
18. Generate an employee report using multiple user-defined functions.

# 🗁 Summary

AWK functions provide reusable operations for string processing, mathematical calculations, input/output, and custom program logic.

| Function Category | Examples |
|---|---|
| String | `length()`, `substr()`, `index()` |
| String conversion | `tolower()`, `toupper()` |
| String splitting | `split()` |
| String replacement | `sub()`, `gsub()` |
| Pattern matching | `match()` |
| String formatting | `sprintf()` |
| Mathematics | `int()`, `sqrt()`, `exp()`, `log()` |
| Trigonometry | `sin()`, `cos()`, `atan2()` |
| Random numbers | `rand()`, `srand()` |
| Input/output | `getline`, `close()`, `system()` |
| User-defined | Custom functions declared with `function` |

Understanding AWK functions makes it possible to build modular, reusable, and maintainable text-processing programs.
