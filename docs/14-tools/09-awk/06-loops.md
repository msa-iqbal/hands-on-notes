# AWK Loops

Loops allow AWK programs to execute a block of statements repeatedly.

They are useful for:

* Processing arrays and collections of values.
* Repeating calculations.
* Counting records and fields.
* Searching for specific values.
* Generating reports.
* Performing data transformations.
* Iterating over associative arrays.

AWK supports several looping structures:

* `while`
* `do...while`
* `for`
* `for...in`
* `break`
* `continue`
* `next` and `exit` for controlling input processing.

# 🗁 while Loop

The `while` loop repeatedly executes statements while a condition remains true.

Syntax:

```awk
while (condition) {
    statements
}
```

Example:

```bash
awk 'BEGIN {
    count = 1

    while (count <= 5) {
        print count
        count++
    }
}'
```

Output:

```text
1
2
3
4
5
```

The condition is checked before each iteration. If it is initially false, the loop body does not execute.

# 🗁 while Loop with Multiple Statements

A loop can contain multiple statements.

```bash
awk 'BEGIN {
    count = 1
    total = 0

    while (count <= 5) {
        total += count
        printf "Count: %d, Total: %d\n", count, total
        count++
    }
}'
```

Output:

```text
Count: 1, Total: 1
Count: 2, Total: 3
Count: 3, Total: 6
Count: 4, Total: 10
Count: 5, Total: 15
```

# 🗁 do...while Loop

The `do...while` loop executes its body at least once before checking the condition.

Syntax:

```awk
do {
    statements
} while (condition)
```

Example:

```bash
awk 'BEGIN {
    count = 1

    do {
        print count
        count++
    } while (count <= 5)
}'
```

Output:

```text
1
2
3
4
5
```

Even if the condition is initially false, the body executes once.

```bash
awk 'BEGIN {
    count = 10

    do {
        print count
    } while (count < 5)
}'
```

Output:

```text
10
```

# 🗁 for Loop

The `for` loop is useful when the number of iterations is known or controlled by a counter.

Syntax:

```awk
for (initialization; condition; increment) {
    statements
}
```

The loop has three components:

* Initialization: executes once before the loop starts.
* Condition: checked before each iteration.
* Increment: executes after each iteration.

Example:

```bash
awk 'BEGIN {
    for (i = 1; i <= 5; i++) {
        print i
    }
}'
```

Output:

```text
1
2
3
4
5
```

# 🗁 for Loop with Decrement

A counter can decrease instead of increase.

```bash
awk 'BEGIN {
    for (i = 5; i >= 1; i--) {
        print i
    }
}'
```

Output:

```text
5
4
3
2
1
```

# 🗁 for Loop with a Step Value

A loop can increment by more than one.

```bash
awk 'BEGIN {
    for (i = 0; i <= 20; i += 5) {
        print i
    }
}'
```

Output:

```text
0
5
10
15
20
```

# 🗁 Nested for Loops

A nested loop places one loop inside another.

Example:

```bash
awk 'BEGIN {
    for (i = 1; i <= 3; i++) {
        for (j = 1; j <= 3; j++) {
            printf "%d x %d = %d\n", i, j, i * j
        }
    }
}'
```

Output:

```text
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
```

The outer loop executes three times. For every outer iteration, the inner loop executes three times.

# 🗁 for...in Loop

AWK supports associative arrays, which store values using keys.

The `for...in` loop iterates over the keys of an array.

Syntax:

```awk
for (key in array) {
    statements
}
```

Example:

```bash
awk 'BEGIN {
    employee["101"] = "John"
    employee["102"] = "Jane"
    employee["103"] = "Michael"

    for (id in employee) {
        print id, employee[id]
    }
}'
```

Possible output:

```text
101 John
102 Jane
103 Michael
```

**Important:** The iteration order of an associative array is not guaranteed. Do not assume that keys are processed in insertion order or sorted order.

# 🗁 Iterating Over Array Values

The loop variable contains an array key, not its corresponding value.

Access the value using the array and key.

```bash
awk 'BEGIN {
    salary["John"] = 50000
    salary["Jane"] = 45000
    salary["Michael"] = 60000

    for (name in salary) {
        printf "%-10s %.2f\n", name, salary[name]
    }
}'
```

# 🗁 Iterating Over Fields

The `NF` built-in variable stores the number of fields in the current record.

A `for` loop can process every field.

Example:

```bash
echo "John IT 50000 Dhaka" | awk '{
    for (i = 1; i <= NF; i++) {
        print "Field", i, ":", $i
    }
}'
```

Output:

```text
Field 1 : John
Field 2 : IT
Field 3 : 50000
Field 4 : Dhaka
```

# 🗁 Iterating Over Input Records

AWK automatically processes input records one at a time. You normally do not need a loop to iterate over records.

Example:

```bash
awk '{
    print NR, $0
}' employees.txt
```

Each execution of the action block handles one input record.

Use explicit loops when you need to process multiple fields, array elements, or repeated operations within a record.

# 🗁 break Statement

The `break` statement immediately terminates the innermost loop.

Example:

```bash
awk 'BEGIN {
    for (i = 1; i <= 10; i++) {
        if (i == 6) {
            break
        }

        print i
    }
}'
```

Output:

```text
1
2
3
4
5
```

**Search for a value:**

```bash
awk 'BEGIN {
    target = 7

    for (i = 1; i <= 10; i++) {
        if (i == target) {
            print "Found:", i
            break
        }
    }
}'
```

# 🗁 continue Statement

The `continue` statement skips the remaining statements in the current iteration and proceeds to the next iteration.

Example:

```bash
awk 'BEGIN {
    for (i = 1; i <= 10; i++) {
        if (i % 2 == 0) {
            continue
        }

        print i
    }
}'
```

Output:

```text
1
3
5
7
9
```

This example prints only odd numbers.

# 🗁 next Statement

The `next` statement stops processing the current input record and immediately moves to the next record.

It is not a loop statement, but it is an important input-processing control statement.

Example:

```bash
awk '
$4 < 50000 {
    next
}
{
    print $2, $4
}
' employees.txt
```

Only employees earning at least 50000 are printed.

# 🗁 exit Statement

The `exit` statement terminates AWK program execution.

It can be used to stop processing when a specific condition is met.

Example:

```bash
awk '
{
    if ($4 >= 60000) {
        print "Target salary found:", $2
        exit
    }
}
END {
    print "Processing finished"
}
' employees.txt
```

The `END` block still executes when AWK terminates through `exit`, provided the program has an `END` rule.

# 🗁 Infinite Loops

An infinite loop occurs when the loop condition never becomes false.

Example:

```awk
while (1) {
    print "Running"
}
```

This loop continues indefinitely until interrupted or terminated.

A controlled loop should update its counter or otherwise change the condition.

Correct:

```awk
while (count <= 5) {
    print count
    count++
}
```

# 🗁 Practical Example: Sum of Numbers

Calculate the sum of numbers from 1 to 100.

```bash
awk 'BEGIN {
    total = 0

    for (i = 1; i <= 100; i++) {
        total += i
    }

    print "Total:", total
}'
```

Output:

```text
Total: 5050
```

# 🗁 Practical Example: Multiplication Table

Generate the multiplication table for a given number.

```bash
awk -v number=5 'BEGIN {
    for (i = 1; i <= 10; i++) {
        printf "%d x %d = %d\n", number, i, number * i
    }
}'
```

Output:

```text
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

# 🗁 Practical Example: Process Every Field

Create a sample file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
EOF
```

Print each field separately:

```bash
awk '{
    for (i = 1; i <= NF; i++) {
        printf "Record %d, Field %d: %s\n", NR, i, $i
    }
}' employees.txt
```

# 🗁 Practical Example: Find the Highest Value

Use a loop to find the highest value among the fields in a record.

```bash
echo "10 25 15 40 30" | awk '{
    maximum = $1

    for (i = 2; i <= NF; i++) {
        if ($i > maximum) {
            maximum = $i
        }
    }

    print "Maximum:", maximum
}'
```

Output:

```text
Maximum: 40
```

# 🗁 Practical Example: Count Departments

Use an associative array and a loop to count employees by department.

```bash
awk '
{
    department_count[$3]++
}
END {
    for (department in department_count) {
        print department, department_count[department]
    }
}
' employees.txt
```

Possible output:

```text
IT 2
HR 1
Finance 1
```

The output order may vary because associative arrays are unordered.

# 🗁 Practical Example: Generate a Salary Summary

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

Generate a salary summary:

```bash
awk '
{
    department = $3
    salary = $4

    department_total[department] += salary
    department_count[department]++
}
END {
    print "Department Salary Summary"
    print "-------------------------"

    for (department in department_total) {
        average = department_total[department] / department_count[department]

        printf "%-12s Total: %10.2f Average: %10.2f Employees: %d\n", \
            department, \
            department_total[department], \
            average, \
            department_count[department]
    }
}
' employees.txt
```

# 🗁 Loop Execution Flow

The following diagram illustrates the execution of a typical `for` loop.

```mermaid
flowchart TD
    A["Start"] --> B["Initialize counter"]
    B --> C{"Check condition"}
    C -->|True| D["Execute loop body"]
    D --> E["Update counter"]
    E --> C
    C -->|False| F["Continue program"]
    F --> G["End"]
```

# 🗁 Loop Control Flow

This diagram illustrates how `break` and `continue` affect a loop.

```mermaid
flowchart TD
    A["Start iteration"] --> B{"Check condition"}
    B -->|False| C["Exit loop"]
    B -->|True| D["Execute statements"]
    D --> E{"Control statement"}
    E -->|break| C
    E -->|continue| F["Next iteration"]
    E -->|Normal execution| G["Remaining statements"]
    G --> F
    F --> B
```

# 🗁 Common Mistakes

**Forgetting to increment the counter**

Incorrect:

```awk
i = 1

while (i <= 5) {
    print i
}
```

The counter never changes, so the loop does not terminate naturally.

Correct:

```awk
i = 1

while (i <= 5) {
    print i
    i++
}
```

**Using an incorrect loop boundary**

```awk
for (i = 1; i < 5; i++)
```

This executes four times, not five.

Use `i <= 5` when five iterations are required.

**Confusing break and continue**

* `break` terminates the innermost loop.
* `continue` skips the remainder of the current iteration.

**Assuming associative array iteration is ordered**

The `for...in` loop does not guarantee sorted or insertion-order traversal.

**Using a loop when AWK record processing is sufficient**

AWK already processes records automatically. Avoid unnecessary loops around normal record-processing rules.

**Modifying a loop counter unexpectedly**

Changing the counter inside the loop body can cause skipped iterations or unexpected termination.

# 🗁 Best Practices

* Use `for` when iteration has a clear counter or range.
* Use `while` when repetition depends on a condition.
* Use `do...while` when the body must execute at least once.
* Use `for...in` for associative arrays.
* Use `break` when a search or operation should stop early.
* Use `continue` to skip unwanted iterations.
* Use `next` to skip the current input record.
* Use `exit` when the entire AWK program must terminate.
* Avoid infinite loops unless they are intentional.
* Initialize loop counters explicitly.
* Keep nested loops readable.
* Do not assume associative array iteration order.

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

1. Print numbers from 1 to 20 using a `while` loop.
2. Print numbers from 20 down to 1 using a `for` loop.
3. Calculate the sum of numbers from 1 to 100.
4. Generate a multiplication table using a loop.
5. Print every field of every employee record.
6. Find the highest salary using a loop.
7. Find the lowest salary using a loop.
8. Use `break` to stop searching when a target salary is found.
9. Use `continue` to skip employees earning less than 45000.
10. Use `next` to skip records with invalid field counts.
11. Count employees by department using an associative array.
12. Calculate average salary for each department.
13. Use nested loops to generate a multiplication grid.
14. Use `do...while` to print numbers at least once.
15. Generate a department salary summary using `for...in`.

# 🗁 Summary

AWK loops provide mechanisms for repeating operations and processing collections of values.

| Loop or Statement | Purpose |
|---|---|
| `while` | Repeat while a condition is true |
| `do...while` | Execute at least once, then check the condition |
| `for` | Repeat using initialization, condition, and increment |
| `for...in` | Iterate over associative array keys |
| `break` | Terminate the innermost loop |
| `continue` | Skip the current loop iteration |
| `next` | Skip the current input record |
| `exit` | Terminate AWK execution |

Understanding loops makes it easier to process fields, manipulate arrays, perform calculations, and generate advanced reports.
