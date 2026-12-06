# AWK

`awk` is a powerful text-processing and data-extraction language available on Unix-like operating systems.

It is especially useful for processing structured text files, analyzing logs, extracting fields, generating reports, and automating command-line tasks.

Unlike `sed`, which primarily performs stream editing, `awk` provides a programming language with:

* Variables and data types.
* Pattern matching and conditional execution.
* Field and record processing.
* Arithmetic operations.
* Loops and functions.
* Arrays and associative data structures.
* Formatted output.
* Input and output redirection.

AWK is particularly effective when working with files containing records separated into fields, such as CSV-like files, log files, system reports, and command output.

# 🗁 What Is AWK?

AWK is named after its original creators:

* Alfred Aho
* Peter Weinberger
* Brian Kernighan

It was designed as a practical programming language for extracting and processing data from text.

An AWK program generally follows this structure:

```awk
pattern {
    action
}
```

* **Pattern:** Determines which input records should be processed.
* **Action:** Specifies what AWK should do with matching records.

For example:

```bash
awk '/ERROR/ { print }' application.log
```

This command prints records containing `ERROR`.

# 🗁 How AWK Works

AWK normally reads input one record at a time.

For each record, it:

1. Reads an input record.
2. Splits the record into fields.
3. Evaluates the program's patterns.
4. Executes matching actions.
5. Moves to the next record.
6. Repeats until the input ends.

```mermaid
flowchart TD
    A["Start AWK"] --> B["Read input record"]
    B --> C["Split record into fields"]
    C --> D["Evaluate pattern"]
    D --> E{"Pattern matches?"}
    E -->|Yes| F["Execute action"]
    E -->|No| G["Skip action"]
    F --> H{"More records?"}
    G --> H
    H -->|Yes| B
    H -->|No| I["End AWK"]
```

# 🗁 AWK Implementations

Several AWK implementations are available.

| Implementation | Description |
|---|---|
| `awk` | Common command name on Unix-like systems |
| `gawk` | GNU AWK, with additional features |
| `mawk` | A fast and compact AWK implementation |
| `nawk` | New AWK implementation on some Unix systems |
| `busybox awk` | AWK implementation included with BusyBox |

GNU AWK is commonly used on Linux and provides additional features beyond traditional POSIX AWK.

# 🗁 Installation

**Ubuntu and Debian:**

```bash
sudo apt update
sudo apt install gawk
```

**Fedora:**

```bash
sudo dnf install gawk
```

**Arch Linux:**

```bash
sudo pacman -S gawk
```

**Alpine Linux:**

```bash
sudo apk add gawk
```

**macOS using Homebrew:**

```bash
brew install gawk
```

# 🗁 Verify Installation

Check the AWK version:

```bash
awk --version
```

This option is supported by GNU AWK but not every implementation.

For GNU AWK explicitly:

```bash
gawk --version
```

Check the executable location:

```bash
command -v awk
```

Check which implementation is installed:

```bash
awk -W version
```

The version option is implementation-dependent.

# 🗁 Basic AWK Syntax

The general command syntax is:

```bash
awk 'pattern { action }' input-file
```

Run an AWK program directly:

```bash
awk '{ print }' employees.txt
```

Print every input record:

```bash
awk '{ print $0 }' employees.txt
```

Print only records matching a pattern:

```bash
awk '/IT/ { print }' employees.txt
```

Print records containing a specific word:

```bash
awk '/ERROR/ { print }' application.log
```

# 🗁 First AWK Program

Create a sample file:

```bash
cat > employees.txt <<'EOF'
101 John IT 50000
102 Jane HR 45000
103 Michael Finance 60000
104 Sarah IT 55000
105 David Marketing 48000
EOF
```

Display the entire file:

```bash
awk '{ print }' employees.txt
```

Print employee names:

```bash
awk '{ print $2 }' employees.txt
```

Print names and departments:

```bash
awk '{ print $2, $3 }' employees.txt
```

Print employees with salaries greater than 50000:

```bash
awk '$4 > 50000 { print $2, $4 }' employees.txt
```

# 🗁 AWK Program Structure

An AWK program can contain three major sections:

```awk
BEGIN {
    # Initialization
}

pattern {
    # Process input records
}

END {
    # Final processing
}
```

**BEGIN block**

Runs before AWK starts processing input records.

**Main pattern-action block**

Runs for each input record when its pattern matches.

**END block**

Runs after all input records have been processed.

Example:

```bash
awk '
BEGIN {
    print "Employee Report"
}
{
    print $2, $3, $4
}
END {
    print "Report completed"
}
' employees.txt
```

Output:

```text
Employee Report
John IT 50000
Jane HR 45000
Michael Finance 60000
Sarah IT 55000
David Marketing 48000
Report completed
```

# 🗁 AWK as a Programming Language

AWK supports common programming concepts.

| Feature | Purpose |
|---|---|
| Variables | Store values |
| Fields | Access individual parts of a record |
| Records | Represent input lines or other record units |
| Conditions | Make decisions |
| Loops | Repeat operations |
| Functions | Reuse logic |
| Arrays | Store collections of values |
| Regular expressions | Match text patterns |
| Operators | Perform calculations and comparisons |

# 🗁 Common AWK Use Cases

**Extracting fields:**

```bash
awk '{ print $1, $3 }' employees.txt
```

**Filtering records:**

```bash
awk '$4 >= 50000' employees.txt
```

**Calculating totals:**

```bash
awk '{ total += $4 } END { print total }' employees.txt
```

**Counting records:**

```bash
awk 'END { print NR }' employees.txt
```

**Generating formatted reports:**

```bash
awk '{ printf "%-10s %-15s %10d\n", $2, $3, $4 }' employees.txt
```

**Analyzing application logs:**

```bash
awk '$3 == "ERROR" { print }' application.log
```

# 🗁 AWK Compared with Other Text Tools

| Tool | Primary Purpose |
|---|---|
| `grep` | Search for matching text |
| `sed` | Edit and transform text streams |
| `awk` | Process fields, records, and structured text |
| `cut` | Extract delimited fields or character positions |
| `sort` | Sort lines of text |
| `uniq` | Identify or count adjacent duplicate lines |
| `jq` | Process JSON data |

These tools complement each other and are frequently combined in shell pipelines.

# 🗁 Learning Roadmap

The AWK section covers the following topics:

| File | Topic |
|---|---|
| `01-awk-fundamentals.md` | AWK fundamentals and syntax |
| `02-fields-and-records.md` | Fields, records, and separators |
| `03-patterns-and-actions.md` | Patterns and actions |
| `04-variables.md` | Built-in and user-defined variables |
| `05-conditions.md` | Conditional statements |
| `06-loops.md` | Looping structures |
| `07-functions.md` | Built-in and user-defined functions |
| `08-awk-examples.md` | Practical AWK examples |

# 🗁 Best Practices

* Understand the input record and field structure before writing an AWK program.
* Use `BEGIN` for initialization and `END` for final calculations.
* Use `-F` to define field separators explicitly when necessary.
* Prefer `printf` when output formatting matters.
* Use descriptive variable names in longer programs.
* Quote AWK programs with single quotes when shell expansion is unnecessary.
* Use GNU-specific features only when the target environment supports GNU AWK.
* Prefer a dedicated parser for complex structured formats such as JSON and XML.
* Test programs with empty files, missing fields, and unexpected input.

# 🗁 Summary

AWK is a practical text-processing and reporting language for Unix-like systems.

Its primary strengths include field extraction, record filtering, calculations, report generation, and automation.

The following command is a useful starting point:

```bash
awk '{ print $1, $2 }' file.txt
```

It prints the first and second fields from every input record.

As you progress through this section, you will learn how to build increasingly powerful AWK programs using fields, records, patterns, variables, conditions, loops, and functions.
