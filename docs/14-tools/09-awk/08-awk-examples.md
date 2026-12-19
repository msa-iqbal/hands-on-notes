# AWK Practical Examples

AWK is a powerful text-processing language used for extracting, filtering, transforming, validating, and analyzing structured text data.

This document brings together practical AWK examples that demonstrate how to solve common problems encountered in Linux administration, software development, log analysis, and data processing.

The examples cover:

* File and record processing.
* Field extraction and filtering.
* String manipulation.
* Numeric calculations.
* Conditional statements and loops.
* Associative arrays.
* Data validation.
* Report generation.
* Log analysis.
* CSV processing.
* System administration tasks.
* Reusable AWK scripts.

# 🗁 Preparing Sample Files

Create a working directory:

```bash
mkdir -p awk-practice
cd awk-practice
```

Create an employee data file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000 Dhaka
102 Jane HR 45000 Chittagong
103 Michael Finance 60000 Dhaka
104 Sarah IT 55000 Khulna
105 David Marketing 30000 Rajshahi
106 Robert IT 65000 Dhaka
107 Alice HR 52000 Sylhet
108 Daniel Finance 70000 Dhaka
EOF
```

Create a CSV file:

```bash
cat > employees.csv <<'EOF'
id,name,department,salary,city
101,John,IT,50000,Dhaka
102,Jane,HR,45000,Chittagong
103,Michael,Finance,60000,Dhaka
104,Sarah,IT,55000,Khulna
105,David,Marketing,30000,Rajshahi
106,Robert,IT,65000,Dhaka
107,Alice,HR,52000,Sylhet
108,Daniel,Finance,70000,Dhaka
EOF
```

Create a sample log file:

```bash
cat > application.log <<'EOF'
2026-12-01 08:10:15 INFO Application started
2026-12-01 08:15:20 WARNING High memory usage
2026-12-01 08:20:30 ERROR Database connection failed
2026-12-01 08:25:45 INFO User logged in
2026-12-01 08:30:10 ERROR Authentication failed
2026-12-01 08:35:50 WARNING Disk usage above threshold
2026-12-01 08:40:00 INFO Backup completed
EOF
```

These files will be used throughout the examples.

# 🗁 Basic File Processing

**Display an entire file:**

```bash
awk '{ print }' employees.txt
```

Equivalent:

```bash
awk '{ print $0 }' employees.txt
```

**Display the first field:**

```bash
awk '{ print $1 }' employees.txt
```

**Display multiple fields:**

```bash
awk '{ print $1, $2, $3 }' employees.txt
```

**Display the last field:**

```bash
awk '{ print $NF }' employees.txt
```

**Display selected fields with custom formatting:**

```bash
awk '{ printf "ID: %-5s Name: %-10s Department: %s\n", $1, $2, $3 }' employees.txt
```

# 🗁 Record Number Examples

**Display line numbers:**

```bash
awk '{ print NR, $0 }' employees.txt
```

**Display only the first five records:**

```bash
awk 'NR <= 5 { print }' employees.txt
```

**Display records between lines 3 and 6:**

```bash
awk 'NR >= 3 && NR <= 6 { print }' employees.txt
```

**Display the last record:**

```bash
awk 'END { print }' employees.txt
```

**Count total records:**

```bash
awk 'END { print "Total Records:", NR }' employees.txt
```

# 🗁 Field Extraction Examples

**Extract employee names and departments:**

```bash
awk '{ print $2, $3 }' employees.txt
```

**Extract employee IDs and salaries:**

```bash
awk '{ print $1, $4 }' employees.txt
```

**Print records containing exactly five fields:**

```bash
awk 'NF == 5 { print }' employees.txt
```

**Print records containing more than four fields:**

```bash
awk 'NF > 4 { print }' employees.txt
```

**Display the number of fields in each record:**

```bash
awk '{ print "Record:", NR, "Fields:", NF }' employees.txt
```

# 🗁 Filtering Examples

**Find employees in the IT department:**

```bash
awk '$3 == "IT" { print }' employees.txt
```

**Find employees earning more than 50000:**

```bash
awk '$4 > 50000 { print $2, $4 }' employees.txt
```

**Find employees earning at least 50000:**

```bash
awk '$4 >= 50000 { print $2, $4 }' employees.txt
```

**Find employees earning between 40000 and 60000:**

```bash
awk '$4 >= 40000 && $4 <= 60000 { print $2, $4 }' employees.txt
```

**Find employees from Dhaka:**

```bash
awk '$5 == "Dhaka" { print $2, $5 }' employees.txt
```

**Find employees belonging to IT or HR:**

```bash
awk '$3 == "IT" || $3 == "HR" { print $2, $3 }' employees.txt
```

**Exclude employees from IT:**

```bash
awk '$3 != "IT" { print }' employees.txt
```

# 🗁 Regular Expression Examples

**Find names beginning with J:**

```bash
awk '$2 ~ /^J/ { print }' employees.txt
```

**Find names ending with n:**

```bash
awk '$2 ~ /n$/ { print }' employees.txt
```

**Find names containing the letter a:**

```bash
awk '$2 ~ /a/ { print }' employees.txt
```

**Find names containing only alphabetic characters:**

```bash
awk '$2 ~ /^[[:alpha:]]+$/ { print }' employees.txt
```

**Find records containing a department name beginning with F:**

```bash
awk '$3 ~ /^F/ { print }' employees.txt
```

**Exclude records containing the word Finance:**

```bash
awk '$0 !~ /Finance/ { print }' employees.txt
```

# 🗁 String Manipulation Examples

**Convert employee names to uppercase:**

```bash
awk '{ print toupper($2) }' employees.txt
```

**Convert employee names to lowercase:**

```bash
awk '{ print tolower($2) }' employees.txt
```

**Display name lengths:**

```bash
awk '{ print $2, length($2) }' employees.txt
```

**Extract the first three characters of each name:**

```bash
awk '{ print substr($2, 1, 3) }' employees.txt
```

**Replace the first occurrence of IT with Technology:**

```bash
awk '{ sub(/IT/, "Technology"); print }' employees.txt
```

**Replace every occurrence of a space with an underscore:**

```bash
awk '{ gsub(/ /, "_"); print }' employees.txt
```

**Join first and last names:**

```bash
awk 'BEGIN {
    first = "Muhammad"
    last = "Iqbal"

    full_name = first " " last

    print full_name
}'
```

# 🗁 Numeric Calculation Examples

**Calculate total salary:**

```bash
awk '{ total += $4 } END { print "Total Salary:", total }' employees.txt
```

**Calculate average salary:**

```bash
awk '{
    total += $4
    count++
}
END {
    if (count > 0)
        printf "Average Salary: %.2f\n", total / count
}' employees.txt
```

**Find the highest salary:**

```bash
awk '
NR == 1 || $4 > maximum {
    maximum = $4
    employee = $2
}
END {
    print "Highest Salary:", maximum
    print "Employee:", employee
}
' employees.txt
```

**Find the lowest salary:**

```bash
awk '
NR == 1 || $4 < minimum {
    minimum = $4
    employee = $2
}
END {
    print "Lowest Salary:", minimum
    print "Employee:", employee
}
' employees.txt
```

**Count employees:**

```bash
awk 'END { print "Employees:", NR }' employees.txt
```

**Calculate total and average salary for IT employees:**

```bash
awk '$3 == "IT" {
    total += $4
    count++
}
END {
    if (count > 0) {
        print "IT Employees:", count
        print "Total Salary:", total
        printf "Average Salary: %.2f\n", total / count
    }
}' employees.txt
```

# 🗁 Conditional Examples

**Classify salaries:**

```bash
awk '{
    if ($4 >= 60000)
        category = "High"
    else if ($4 >= 40000)
        category = "Medium"
    else
        category = "Low"

    print $2, category
}' employees.txt
```

**Mark employees as eligible or ineligible:**

```bash
awk '{
    status = $4 >= 50000 ? "Eligible" : "Ineligible"

    print $2, status
}' employees.txt
```

**Check whether an employee belongs to IT and earns at least 50000:**

```bash
awk '$3 == "IT" && $4 >= 50000 {
    print $2, "Qualified"
}' employees.txt
```

# 🗁 Loop Examples

**Print numbers from 1 to 10:**

```bash
awk 'BEGIN {
    for (i = 1; i <= 10; i++)
        print i
}'
```

**Calculate the sum of numbers from 1 to 100:**

```bash
awk 'BEGIN {
    total = 0

    for (i = 1; i <= 100; i++)
        total += i

    print total
}'
```

**Print every field of every employee record:**

```bash
awk '{
    for (i = 1; i <= NF; i++)
        print "Field", i, ":", $i
}' employees.txt
```

**Print only odd numbers:**

```bash
awk 'BEGIN {
    for (i = 1; i <= 20; i++) {
        if (i % 2 == 0)
            continue

        print i
    }
}'
```

**Count employees by department:**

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

# 🗁 CSV Processing Examples

CSV files use commas to separate fields, so specify the appropriate input field separator.

**Read CSV fields:**

```bash
awk -F, '{ print $2, $3 }' employees.csv
```

**Skip the header:**

```bash
awk -F, 'NR > 1 { print $2, $4 }' employees.csv
```

**Filter IT employees:**

```bash
awk -F, 'NR > 1 && $3 == "IT" { print $2, $4 }' employees.csv
```

**Calculate total CSV salary:**

```bash
awk -F, '
NR > 1 {
    total += $4
    count++
}
END {
    printf "Total: %.2f\n", total
    printf "Average: %.2f\n", count ? total / count : 0
}
' employees.csv
```

**Generate pipe-separated output:**

```bash
awk -F, 'BEGIN { OFS = " | " }
NR == 1 || $3 == "IT" {
    print $2, $3, $4
}' employees.csv
```

**Important:** `-F,` is suitable for simple comma-separated data without quoted commas or embedded newlines. For full CSV compliance, use a dedicated CSV parser or a CSV-aware processing tool.

# 🗁 Log Analysis Examples

Use the previously created `application.log` file.

**Display ERROR messages:**

```bash
awk '/ERROR/ { print }' application.log
```

**Display WARNING messages:**

```bash
awk '/WARNING/ { print }' application.log
```

**Count ERROR messages:**

```bash
awk '/ERROR/ { count++ }
END { print "Errors:", count + 0 }' application.log
```

**Count WARNING messages:**

```bash
awk '/WARNING/ { count++ }
END { print "Warnings:", count + 0 }' application.log
```

**Count messages by severity:**

```bash
awk '{
    severity = $3
    count[severity]++
}
END {
    for (level in count)
        print level, count[level]
}' application.log
```

**Display only timestamps and error messages:**

```bash
awk '$3 == "ERROR" {
    print $1, $2, $4, $5, $6
}' application.log
```

**Find messages containing database errors:**

```bash
awk 'tolower($0) ~ /database/ { print }' application.log
```

# 🗁 Network and Access Log Examples

Consider a simple web access log:

```bash
cat > access.log <<'EOF'
192.168.1.10 - - [04/Dec/2026:08:10:00] "GET /index.html HTTP/1.1" 200 1200
192.168.1.11 - - [04/Dec/2026:08:11:00] "GET /login HTTP/1.1" 200 850
192.168.1.12 - - [04/Dec/2026:08:12:00] "POST /login HTTP/1.1" 401 300
192.168.1.10 - - [04/Dec/2026:08:13:00] "GET /dashboard HTTP/1.1" 200 2400
192.168.1.13 - - [04/Dec/2026:08:14:00] "GET /missing HTTP/1.1" 404 150
EOF
```

**Display IP addresses:**

```bash
awk '{ print $1 }' access.log
```

**Display HTTP status codes:**

```bash
awk '{ print $9 }' access.log
```

**Find failed requests:**

```bash
awk '$9 >= 400 { print $1, $9, $7 }' access.log
```

**Count HTTP status codes:**

```bash
awk '{
    status_count[$9]++
}
END {
    for (status in status_count)
        print status, status_count[status]
}' access.log
```

**Count requests per IP address:**

```bash
awk '{
    ip_count[$1]++
}
END {
    for (ip in ip_count)
        print ip, ip_count[ip]
}' access.log
```

**Calculate total transferred bytes:**

```bash
awk '{
    total_bytes += $10
}
END {
    print "Transferred Bytes:", total_bytes
}' access.log
```

These examples assume the shown common access-log format, where the status code is field 9 and response size is field 10.

### 🖆 Practical Example: Department Salary Report

Generate a department-level salary report.

```bash
awk '
BEGIN {
    print "Department Salary Report"
    print "--------------------------------"
}
{
    department = $3
    salary = $4

    department_total[department] += salary
    department_count[department]++

    if (!(department in department_max) || salary > department_max[department])
        department_max[department] = salary
}
END {
    for (department in department_total) {
        average = department_total[department] / department_count[department]

        printf "%-12s Total: %10.2f Average: %10.2f Maximum: %10.2f\n", \
            department, \
            department_total[department], \
            average, \
            department_max[department]
    }
}
' employees.txt
```

### 🖆 Practical Example: Employee Data Validation

Create a file containing valid and invalid records:

```bash
cat > employee-validation.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance invalid
104 Sarah IT -5000
105 David Marketing 30000
106 Robert
EOF
```

Validate field counts and salary values:

```bash
awk '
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

    print "Valid:", $0
}
' employee-validation.txt
```

### 🖆 Practical Example: Find Duplicate Values

Find duplicate employee IDs.

```bash
awk '
{
    if ($1 in seen) {
        print "Duplicate ID:", $1
    } else {
        seen[$1] = 1
    }
}
' employees.txt
```

Find duplicate employee names:

```bash
awk '
{
    name = tolower($2)

    if (name in seen)
        print "Duplicate Name:", $2
    else
        seen[name] = 1
}
' employees.txt
```

### 🖆 Practical Example: Sort and Rank Employees

AWK can prepare data for sorting with external utilities.

**Sort employees by salary in descending order:**

```bash
sort -k4,4nr employees.txt
```

**Display the top three salaries:**

```bash
sort -k4,4nr employees.txt | head -n 3
```

**Use AWK to format the sorted result:**

```bash
sort -k4,4nr employees.txt |
awk '{
    printf "%-5s %-12s %-12s %10.2f\n", $1, $2, $3, $4
}'
```

### 🖆 Practical Example: Process Multiple Files

Process several employee files together.

Create two files:

```bash
head -n 4 employees.txt > first.txt
tail -n 4 employees.txt > second.txt
```

Display filename and record number:

```bash
awk '{
    print FILENAME, FNR, NR, $0
}' first.txt second.txt
```

Here:

* `FILENAME` identifies the current input file.
* `FNR` counts records within the current file.
* `NR` counts records across all input files.

### 🖆 Practical Example: Pass Variables from the Shell

Use `-v` to pass values into AWK.

```bash
MINIMUM_SALARY=50000

awk -v minimum="$MINIMUM_SALARY" '
$4 >= minimum {
    print $2, $4
}
' employees.txt
```

Pass a department name:

```bash
DEPARTMENT=IT

awk -v department="$DEPARTMENT" '
$3 == department {
    print $2, $4
}
' employees.txt
```

Pass multiple variables:

```bash
DEPARTMENT=IT
MINIMUM_SALARY=50000

awk -v department="$DEPARTMENT" -v minimum="$MINIMUM_SALARY" '
$3 == department && $4 >= minimum {
    print $2, $4
}
' employees.txt
```

### 🖆 Practical Example: Generate a Formatted Report

Create a complete employee salary report.

```bash
awk '
BEGIN {
    print "================================================"
    print "              EMPLOYEE SALARY REPORT"
    print "================================================"
    printf "%-6s %-12s %-12s %12s\n", "ID", "NAME", "DEPARTMENT", "SALARY"
    print "------------------------------------------------"
}
{
    printf "%-6s %-12s %-12s %12.2f\n", $1, $2, $3, $4

    total_salary += $4
    employee_count++
}
END {
    print "------------------------------------------------"

    if (employee_count > 0) {
        printf "Total Employees: %d\n", employee_count
        printf "Total Salary: %.2f\n", total_salary
        printf "Average Salary: %.2f\n", total_salary / employee_count
    }

    print "================================================"
}
' employees.txt
```

### 🖆 Practical Example: Create a Reusable AWK Script

Create a script named `salary-analysis.awk`:

```awk
BEGIN {
    total = 0
    count = 0
    highest = 0
    lowest = 0
}

{
    salary = $4

    total += salary
    count++

    if (count == 1 || salary > highest) {
        highest = salary
        highest_employee = $2
    }

    if (count == 1 || salary < lowest) {
        lowest = salary
        lowest_employee = $2
    }
}

END {
    print "Salary Analysis"
    print "---------------"

    if (count > 0) {
        printf "Employees: %d\n", count
        printf "Total: %.2f\n", total
        printf "Average: %.2f\n", total / count
        printf "Highest: %.2f (%s)\n", highest, highest_employee
        printf "Lowest: %.2f (%s)\n", lowest, lowest_employee
    } else {
        print "No employee records found"
    }
}
```

Execute:

```bash
awk -f salary-analysis.awk employees.txt
```

Make the script executable if you add a suitable shebang:

```bash
chmod +x salary-analysis.awk
```

For example, add this as its first line:

```awk
#!/usr/bin/awk -f
```

Then execute:

```bash
./salary-analysis.awk employees.txt
```

### 🖆 Practical Example: Extract Data from Configuration Files

Consider a simple configuration file:

```bash
cat > application.conf <<'EOF'
APP_NAME=MyApplication
APP_ENV=production
APP_PORT=8080
APP_DEBUG=false
EOF
```

Display configuration keys:

```bash
awk -F= '{ print $1 }' application.conf
```

Display configuration values:

```bash
awk -F= '{ print $2 }' application.conf
```

Find the application port:

```bash
awk -F= '$1 == "APP_PORT" { print $2 }' application.conf
```

**Note:** These commands demonstrate simple `KEY=VALUE` parsing. They are not a complete parser for shell configuration syntax, quoted values, comments, or embedded equals signs.

### 🖆 Practical Example: Find Longest Employee Name

```bash
awk '
length($2) > maximum {
    maximum = length($2)
    longest_name = $2
}
END {
    print "Longest Name:", longest_name
    print "Characters:", maximum
}
' employees.txt
```

### 🖆 Practical Example: Count Unique Departments

```bash
awk '
{
    departments[$3] = 1
}
END {
    for (department in departments)
        count++

    print "Unique Departments:", count
}
' employees.txt
```

### 🖆 Practical Example: Calculate Percentage

Calculate each employee's percentage contribution to total salary.

```bash
awk '
{
    total += $4
}
END {
    if (total > 0) {
        for (i = 1; i <= count; i++) {
            percentage = salary[i] / total * 100

            printf "%-12s %8.2f%%\n", name[i], percentage
        }
    }
}
{
    count++
    name[count] = $2
    salary[count] = $4
}
' employees.txt
```

### 🖆 Practical Example: Process Disk Usage Output

Use AWK to analyze filesystem usage.

```bash
df -h | awk 'NR == 1 || $5 + 0 >= 80 {
    print
}'
```

This displays the header and filesystems with reported usage percentages of at least 80%.

Extract filesystem names and usage:

```bash
df -h | awk '
NR > 1 {
    print "Filesystem:", $1, "Usage:", $5
}
'
```

### 🖆 Practical Example: Analyze Memory Usage

Use AWK with `free` to extract memory statistics.

```bash
free -h | awk '
NR == 2 {
    print "Total Memory:", $2
    print "Used Memory:", $3
    print "Available Memory:", $7
}
'
```

The `free` output format can vary across systems, so field positions should be checked against the actual command output.

### 🖆 Practical Example: Extract Network Interface Information

Use `ip` and AWK to display network interface names.

```bash
ip -o link show | awk -F': ' '{
    print $2
}'
```

Display interface names and their state:

```bash
ip -o link show | awk -F': ' '{
    split($2, fields, " ")
    print "Interface:", fields[1]
}'
```

The output structure depends on the `ip` command format and system configuration.

### 🖆 Practical Example: Generate CSV Output

Generate a CSV report from the employee text file.

```bash
awk 'BEGIN {
    OFS = ","
    print "ID", "Name", "Department", "Salary", "City"
}
{
    print $1, $2, $3, $4, $5
}' employees.txt
```

Redirect the result into a file:

```bash
awk 'BEGIN {
    OFS = ","
    print "ID", "Name", "Department", "Salary", "City"
}
{
    print $1, $2, $3, $4, $5
}' employees.txt > report.csv
```

For arbitrary text values containing commas, quotes, or newlines, use proper CSV escaping rather than simple field joining.

### 🖆 Practical Example: Compare Two Files

Compare employee IDs from two files.

Create two sample files:

```bash
cat > old-employees.txt <<'EOF'
101 John
102 Jane
103 Michael
EOF

cat > new-employees.txt <<'EOF'
101 John
103 Michael
104 Sarah
EOF
```

Find IDs present in the first file but absent from the second:

```bash
awk '
NR == FNR {
    old[$1] = 1
    next
}
{
    new[$1] = 1
}
END {
    for (id in old) {
        if (!(id in new))
            print "Removed:", id
    }
}
' old-employees.txt new-employees.txt
```

**Important:** This common `NR == FNR` technique needs care when the first file is empty, because the condition can also match records from the second file. For robust multi-file processing, use `FILENAME` or another explicit file-identification method when empty input files are possible.

### 🖆 Practical Example: Generate a Word Frequency Report

Create a text file:

```bash
cat > words.txt <<'EOF'
Linux is powerful
Linux is flexible
AWK processes text
Linux supports scripting
EOF
```

Count word occurrences:

```bash
awk '
{
    for (i = 1; i <= NF; i++) {
        word = tolower($i)
        gsub(/[^[:alnum:]_]/, "", word)

        if (word != "")
            frequency[word]++
    }
}
END {
    for (word in frequency)
        print word, frequency[word]
}
' words.txt
```

The output order is not guaranteed because associative arrays do not preserve a sorted order.

### 🖆 Practical Example: Sort Word Frequencies

Combine AWK with `sort`:

```bash
awk '
{
    for (i = 1; i <= NF; i++) {
        word = tolower($i)
        gsub(/[^[:alnum:]_]/, "", word)

        if (word != "")
            frequency[word]++
    }
}
END {
    for (word in frequency)
        print frequency[word], word
}
' words.txt | sort -nr
```

This produces a frequency report ordered from highest count to lowest.

# 🗁 AWK Processing Workflow

The following diagram summarizes a typical AWK data-processing workflow.

```mermaid
flowchart TD
    A["Input Files"] --> B["Read Input Record"]
    B --> C["Split into Fields"]
    C --> D["Evaluate Patterns and Conditions"]
    D --> E{"Record Matches?"}
    E -->|Yes| F["Execute AWK Actions"]
    E -->|No| G["Skip Record Actions"]
    F --> H["Update Variables and Arrays"]
    G --> I{"More Records?"}
    H --> I
    I -->|Yes| B
    I -->|No| J["Execute END Rules"]
    J --> K["Generate Final Report"]
```

# 🗁 Common AWK Command Patterns

| Requirement | Command |
|---|---|
| Print all records | `awk '{ print }' file` |
| Print first field | `awk '{ print $1 }' file` |
| Print last field | `awk '{ print $NF }' file` |
| Count records | `awk 'END { print NR }' file` |
| Filter by value | `awk '$3 == "IT"' file` |
| Filter by number | `awk '$4 > 50000' file` |
| Match a pattern | `awk '$2 ~ /^J/' file` |
| Sum a column | `awk '{ sum += $4 } END { print sum }' file` |
| Calculate average | `awk '{ s += $4; n++ } END { if (n) print s/n }' file` |
| Remove first match | `awk '{ sub(/old/, "new"); print }' file` |
| Replace all matches | `awk '{ gsub(/old/, "new"); print }' file` |
| Process CSV | `awk -F, '{ print $2 }' file.csv` |
| Pass a variable | `awk -v min=50000 '$4 >= min' file` |

# 🗁 Troubleshooting

**Problem: AWK prints unexpected fields**

Check the field separator and input structure.

```bash
awk '{ print "Fields:", NF, "Record:", $0 }' file.txt
```

**Problem: Numeric calculations return unexpected results**

Check whether the input field contains valid numeric data.

```bash
awk '$4 !~ /^[0-9]+([.][0-9]+)?$/ {
    print "Invalid numeric value:", $4
}' employees.txt
```

**Problem: CSV fields are not extracted correctly**

Use the correct separator for simple CSV files:

```bash
awk -F, '{ print $2 }' file.csv
```

For quoted CSV values containing embedded commas or newlines, use a CSV-aware parser.

**Problem: String matching is case-sensitive**

Normalize the value:

```bash
awk 'tolower($3) == "it" { print }' employees.txt
```

**Problem: Associative array output appears unordered**

Sort the output externally:

```bash
awk '{ count[$3]++ }
END {
    for (department in count)
        print department, count[department]
}' employees.txt | sort
```

**Problem: Script execution fails**

Check syntax without processing a real file by using a small test input or run the script with GNU AWK's lint option:

```bash
gawk --lint -f script.awk employees.txt
```

# 🗁 Best Practices

* Use `-F` or `FS` to define the correct input field separator.
* Use `-v` to pass shell variables into AWK.
* Use `printf` for consistent report formatting.
* Initialize counters and totals explicitly.
* Validate input before performing calculations.
* Use associative arrays for grouping and counting.
* Use `next` to skip unwanted records.
* Use `END` for final calculations and summaries.
* Break large programs into reusable functions.
* Prefer portable AWK syntax when scripts must run across different implementations.
* Use `gawk --lint` when GNU AWK is available to identify potential portability or programming issues.
* Use specialized parsers for complex formats such as fully compliant CSV or JSON.
* Combine AWK with standard Linux utilities when that produces a simpler solution.

# 🗁 Practical Exercises

Use the sample files created at the beginning of this document.

Complete these exercises:

1. Print employee names and departments.
2. Find employees earning more than 55000.
3. Find employees working in Dhaka.
4. Calculate the total salary of all employees.
5. Calculate the average salary of IT employees.
6. Find the highest- and lowest-paid employees.
7. Count employees by department.
8. Generate a department-wise salary report.
9. Find duplicate employee IDs.
10. Convert all employee names to uppercase.
11. Extract the first three characters of every employee name.
12. Validate employee records containing exactly five fields.
13. Generate a CSV report from `employees.txt`.
14. Count ERROR and WARNING messages in `application.log`.
15. Identify the most frequently occurring HTTP status code in `access.log`.
16. Count requests made by each IP address.
17. Calculate the total response bytes in `access.log`.
18. Find employees whose salary is above the department average.
19. Generate a formatted report with employee ranking.
20. Write a reusable AWK script that accepts a minimum salary and department as command-line variables.

# 🗁 Summary

AWK combines pattern matching, field processing, variables, conditions, loops, arrays, and functions into a practical text-processing language.

| Area | Practical Use |
|---|---|
| File processing | Read and extract structured text |
| Filtering | Select records using conditions |
| String manipulation | Search, replace, and transform text |
| Calculations | Calculate totals, averages, and statistics |
| Arrays | Group and count records |
| Validation | Check fields and input values |
| Log analysis | Identify errors and summarize activity |
| CSV processing | Process simple delimiter-separated data |
| Reporting | Generate formatted summaries |
| System administration | Analyze command output and configuration data |

These examples provide a practical foundation for using AWK in everyday Linux administration, automation, and software development workflows.
