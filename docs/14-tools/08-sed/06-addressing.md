# Sed Addressing

Addressing in `sed` determines which input lines receive a particular editing command.

An address can identify:

* A specific line number.
* The first or last line.
* A range of lines.
* Lines matching a regular expression.
* Lines that do not match a pattern.
* Lines selected by GNU-specific stepped addressing.

Addressing is essential because it allows you to apply commands such as `p`, `d`, `s`, `i`, `a`, and `c` selectively instead of processing every line.

# 🗁 Basic Address Syntax

The general syntax is:

```bash
sed 'ADDRESS COMMAND' FILE
```

Examples:

```bash
sed '2p' file.txt
sed '3d' file.txt
sed '1s/old/new/' file.txt
sed '/ERROR/p' file.txt
```

Explanation:

| Address | Description |
|---|---|
| `2` | Line 2 |
| `$` | Last line |
| `2,5` | Lines 2 through 5 |
| `/ERROR/` | Lines containing ERROR |
| `/ERROR/!` | Lines not containing ERROR |

# 🗁 Creating a Practice File

Create a sample file:

```bash
cat > employees.txt <<'EOF'
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
ID: 106, Name: Arif, Department: Finance
ID: 107, Name: Fatima, Department: HR
EOF
```

Display the file:

```bash
cat -n employees.txt
```

The line numbers are useful when practicing address selection.

# 🗁 Address a Specific Line

Use a numeric address to select one line.

**Print line 3:**

```bash
sed -n '3p' employees.txt
```

Output:

```text
ID: 103, Name: Hasan, Department: Finance
```

**Delete line 3 from the output:**

```bash
sed '3d' employees.txt
```

**Replace text only on line 2:**

```bash
sed '2s/Karim/Ahmed/' employees.txt
```

A numeric address restricts the command to the specified input line.

# 🗁 Address the First Line

Use `1` to select the first input line.

**Print the first line:**

```bash
sed -n '1p' employees.txt
```

**Delete the first line:**

```bash
sed '1d' employees.txt
```

**Insert a header before the first line:**

```bash
sed '1i\
Employee Directory' employees.txt
```

# 🗁 Address the Last Line

Use `$` to select the final input line.

**Print the last line:**

```bash
sed -n '$p' employees.txt
```

**Delete the last line:**

```bash
sed '$d' employees.txt
```

**Append a footer:**

```bash
sed '$a\
End of Employee Directory' employees.txt
```

The `$` address is evaluated relative to the input stream being processed.

# 🗁 Address a Range of Lines

Use two addresses separated by a comma.

Syntax:

```bash
sed 'START,END COMMAND' FILE
```

**Print lines 2 through 5:**

```bash
sed -n '2,5p' employees.txt
```

**Delete lines 3 through 5:**

```bash
sed '3,5d' employees.txt
```

**Replace IT with Engineering between lines 1 and 4:**

```bash
sed '1,4s/IT/Engineering/g' employees.txt
```

Both endpoints are included in the range.

# 🗁 Address a Range From a Line Number to the End

Use `$` as the ending address.

**Print line 4 through the end:**

```bash
sed -n '4,$p' employees.txt
```

**Delete line 5 through the end:**

```bash
sed '5,$d' employees.txt
```

**Replace a value from line 3 onward:**

```bash
sed '3,$s/Finance/Accounting/g' employees.txt
```

# 🗁 Address a Range From the Beginning

Use line number `1` as the starting address.

**Print the first four lines:**

```bash
sed -n '1,4p' employees.txt
```

**Delete everything through line 3:**

```bash
sed '1,3d' employees.txt
```

# 🗁 Address Lines Matching a Pattern

A regular expression enclosed in delimiters selects lines containing matching text.

**Print lines containing IT:**

```bash
sed -n '/IT/p' employees.txt
```

**Delete lines containing HR:**

```bash
sed '/HR/d' employees.txt
```

**Replace Finance with Accounting only on matching lines:**

```bash
sed '/Finance/s/Finance/Accounting/' employees.txt
```

Pattern addresses are useful when the target line number is unknown or changes between files.

# 🗁 Match a Complete Line

Use `^` and `$` to match an entire line.

**Select a line containing exactly `Linux`:**

```bash
sed -n '/^Linux$/p' file.txt
```

**Delete lines containing exactly `DEBUG`:**

```bash
sed '/^DEBUG$/d' application.log
```

Without anchors, the pattern may match text inside a larger string.

# 🗁 Match the Beginning of a Line

Use `^` to match the beginning of a line.

**Print lines starting with ERROR:**

```bash
sed -n '/^ERROR/p' application.log
```

**Delete comment lines starting with `#`:**

```bash
sed '/^#/d' config.txt
```

**Select lines beginning with a digit:**

```bash
sed -n '/^[0-9]/p' file.txt
```

# 🗁 Match the End of a Line

Use `$` to match the end of a line.

**Print lines ending with ERROR:**

```bash
sed -n '/ERROR$/p' application.log
```

**Delete lines ending with `.tmp`:**

```bash
sed '/\.tmp$/d' files.txt
```

**Select lines ending with a semicolon:**

```bash
sed -n '/;$/p' source.txt
```

# 🗁 Match Multiple Patterns

You can use alternation with extended regular expressions.

**Select lines containing ERROR or WARNING:**

```bash
sed -n -E '/ERROR|WARNING/p' application.log
```

**Delete lines containing DEBUG or TRACE:**

```bash
sed -E '/DEBUG|TRACE/d' application.log
```

With basic regular expressions, GNU `sed` also supports `\|` for alternation:

```bash
sed -n '/ERROR\|WARNING/p' application.log
```

Using `-E` generally makes alternation easier to read.

# 🗁 Negated Addressing

Use `!` to select lines that do not match an address.

**Print lines that do not contain IT:**

```bash
sed -n '/IT/!p' employees.txt
```

**Delete lines that do not contain Finance:**

```bash
sed '/Finance/!d' employees.txt
```

**Replace text on every line except line 1:**

```bash
sed '1!s/IT/Engineering/g' employees.txt
```

Negation is useful for filtering content and excluding specific lines from transformations.

# 🗁 Negate a Range

You can negate a range to select lines outside it.

**Delete everything except lines 2 through 4:**

```bash
sed '2,4!d' employees.txt
```

Output:

```text
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
```

**Print everything outside lines 2 through 4:**

```bash
sed -n '2,4!p' employees.txt
```

# 🗁 Address a Range Using Patterns

You can use two regular expressions to define a range.

Syntax:

```bash
sed '/START_PATTERN/,/END_PATTERN/COMMAND' FILE
```

Example input:

```bash
cat > sections.txt <<'EOF'
Application Header
BEGIN DATABASE
DB_HOST=localhost
DB_PORT=5432
END DATABASE
Application Footer
EOF
```

**Print the database section:**

```bash
sed -n '/BEGIN DATABASE/,/END DATABASE/p' sections.txt
```

**Delete the database section:**

```bash
sed '/BEGIN DATABASE/,/END DATABASE/d' sections.txt
```

**Replace localhost only inside the database section:**

```bash
sed '/BEGIN DATABASE/,/END DATABASE/s/localhost/127.0.0.1/' sections.txt
```

The range includes both matching boundary lines.

# 🗁 Address a Range Using a Line Number and Pattern

A range can begin with a numeric address and end with a pattern.

**Print from line 2 until the first line containing Finance:**

```bash
sed -n '2,/Finance/p' employees.txt
```

**Delete from line 2 until the first line containing Finance:**

```bash
sed '2,/Finance/d' employees.txt
```

The ending pattern is searched for after the starting address has been reached.

# 🗁 Address a Range Using a Pattern and Line Number

A range can begin with a pattern and end at a numeric line.

**Print from the first line containing Hasan through line 6:**

```bash
sed -n '/Hasan/,6p' employees.txt
```

**Delete the same range:**

```bash
sed '/Hasan/,6d' employees.txt
```

If the starting pattern is first encountered after the specified ending line, the range continues through the end of the input because the ending line has already passed.

# 🗁 Address a Range With Different Patterns

A range can use different regular expressions for its beginning and ending.

Example input:

```text
START CONFIG
APP_NAME=Example
DB_HOST=localhost
END CONFIG
OTHER SETTINGS
```

Select the configuration section:

```bash
sed -n '/START CONFIG/,/END CONFIG/p' config.txt
```

Remove the section:

```bash
sed '/START CONFIG/,/END CONFIG/d' config.txt
```

This technique is useful for processing delimited sections in text files.

# 🗁 GNU Sed's Zero Address

GNU `sed` supports the special address `0`.

It is useful when a range should include a pattern that appears on the first input line.

**Example:**

```bash
sed -n '0,/ERROR/p' application.log
```

This prints from the beginning of the input through the first line containing ERROR, even if that pattern occurs on line 1.

Compare:

```bash
sed -n '1,/ERROR/p' application.log
```

When the first line itself matches `ERROR`, the `1,/ERROR/` range does not end on that same line because the ending expression is evaluated after the range begins. It ends at the next matching line.

The `0` address is a GNU extension and is not portable to all `sed` implementations.

# 🗁 GNU Sed's Stepped Addressing

GNU `sed` supports the `first~step` address format.

Syntax:

```bash
sed 'FIRST~STEP COMMAND' FILE
```

Examples:

**Select every second line starting from line 1:**

```bash
sed -n '1~2p' employees.txt
```

**Select every second line starting from line 2:**

```bash
sed -n '2~2p' employees.txt
```

**Delete every third line starting from line 3:**

```bash
sed '3~3d' employees.txt
```

This is useful for regularly spaced line selection.

# 🗁 Address Every Line

A command without an explicit address normally applies to every input line.

For example:

```bash
sed 's/IT/Engineering/g' employees.txt
```

This substitution is applied to every line.

The equivalent explicit range is:

```bash
sed '1,$s/IT/Engineering/g' employees.txt
```

The difference is that the explicit range selects all input lines using addresses.

# 🗁 Apply Multiple Commands to an Address

Use braces `{}` to group commands under one address.

Syntax:

```bash
sed '/PATTERN/{
    COMMAND1
    COMMAND2
}' FILE
```

**Print matching lines and then replace a value:**

```bash
sed -n '/Finance/{
    s/Finance/Accounting/
    p
}' employees.txt
```

Output:

```text
ID: 103, Name: Hasan, Department: Accounting
ID: 106, Name: Arif, Department: Accounting
```

**Delete matching lines only within a selected range:**

```bash
sed '2,6{
    /IT/d
}' employees.txt
```

This deletes lines containing IT only when their input line numbers are between 2 and 6.

# 🗁 Apply Multiple Addresses to One Command

You can use multiple addresses separated by semicolons.

**Delete lines 2 and 5:**

```bash
sed '2d;5d' employees.txt
```

**Print lines 1, 3, and 5:**

```bash
sed -n '1p;3p;5p' employees.txt
```

Each address selects its own input line.

# 🗁 Address-Based Insertion and Appending

Addresses also work with insertion and appending commands.

**Insert a header before line 1:**

```bash
sed '1i\
Employee Directory' employees.txt
```

**Append a note after line 3:**

```bash
sed '3a\
Finance Department Records' employees.txt
```

**Insert a comment before lines containing DB_HOST:**

```bash
sed '/DB_HOST/i\
# Database Configuration' config.env
```

# 🗁 Address-Based Substitution

You can combine numeric and pattern addresses with substitution.

**Replace a value only on line 3:**

```bash
sed '3s/Finance/Accounting/' employees.txt
```

**Replace a value only between lines 2 and 5:**

```bash
sed '2,5s/IT/Engineering/g' employees.txt
```

**Replace a value only on lines containing Hasan:**

```bash
sed '/Hasan/s/Finance/Accounting/' employees.txt
```

**Replace a value everywhere except lines containing HR:**

```bash
sed '/HR/!s/IT/Engineering/g' employees.txt
```

# 🗁 Address-Based Printing

The `p` command prints selected pattern spaces.

Use `-n` to suppress automatic printing.

**Print line 4:**

```bash
sed -n '4p' employees.txt
```

**Print the first and last lines:**

```bash
sed -n '1p;$p' employees.txt
```

**Print lines containing IT:**

```bash
sed -n '/IT/p' employees.txt
```

**Print lines outside a range:**

```bash
sed -n '2,5!p' employees.txt
```

# 🗁 Address-Based Deletion

The `d` command removes selected pattern spaces from the output.

**Delete the first and last lines:**

```bash
sed '1d;$d' employees.txt
```

**Delete lines containing HR:**

```bash
sed '/HR/d' employees.txt
```

**Delete lines outside a selected range:**

```bash
sed '2,5!d' employees.txt
```

# 🗁 Addressing Across Multiple Files

When multiple files are supplied, GNU `sed` normally maintains a cumulative line counter across the input stream.

Example:

```bash
sed -n '3p' file1.txt file2.txt
```

This selects the third line of the combined input stream, not necessarily the third line of each file.

To reset line numbering for each file, use GNU `sed`'s `-s` option:

```bash
sed -s -n '3p' file1.txt file2.txt
```

This prints line 3 from each file.

The `-s` option is a GNU extension.

# 🗁 Addressing With Standard Input

Addresses also work with piped input.

**Print the third line:**

```bash
cat employees.txt | sed -n '3p'
```

**Delete the first line:**

```bash
cat employees.txt | sed '1d'
```

**Print lines containing Finance:**

```bash
cat employees.txt | sed -n '/Finance/p'
```

When possible, passing the filename directly is simpler:

```bash
sed -n '3p' employees.txt
```

# 🗁 Addressing Reference

| Address | Meaning |
|---|---|
| `1` | First line |
| `5` | Fifth line |
| `$` | Last line |
| `1,5` | Lines 1 through 5 |
| `5,$` | Line 5 through the end |
| `/ERROR/` | Lines matching ERROR |
| `/ERROR/!` | Lines not matching ERROR |
| `1,/END/` | From line 1 through the first subsequent END match |
| `/START/,/END/` | From START through END |
| `2~2` | Every second line starting from line 2 (GNU) |
| `0,/ERROR/` | Beginning through first ERROR match (GNU) |

# 🗁 Troubleshooting

**The wrong line is selected when processing multiple files**

Check whether `sed` is using a cumulative line counter. GNU `sed -s` resets the line counter for each file.

**A range does not end on the expected line**

Remember that the ending address is searched for after the range has started. If the first line already matches both the starting and ending expressions, the range may continue until a later matching line.

**The pattern matches part of a word**

Use word boundaries or anchors where appropriate.

For example, to match a complete line:

```bash
sed -n '/^ERROR$/p' file.txt
```

GNU word-boundary example:

```bash
sed -n '/\<ERROR\>/p' file.txt
```

**The negated address selects unexpected lines**

Check the position of `!`.

Correct:

```bash
sed '/ERROR/!d' file.txt
```

This deletes lines that do not contain ERROR.

**A GNU-specific address fails on another system**

Check whether the expression uses:

* `0,/PATTERN/`
* `FIRST~STEP`
* GNU-specific command-line options.

**A command affects all lines instead of a selected range**

Check that the address is correctly positioned before the command.

Correct:

```bash
sed '2,5d' file.txt
```

# 🗁 Best Practices

* Use numeric addresses for predictable line positions.
* Use pattern addresses when line numbers can change.
* Use anchors to match complete lines.
* Use ranges to process related sections.
* Use `!` when selecting lines outside a pattern or range.
* Use braces to group related operations.
* Use `-n` with `p` when only selected lines should appear.
* Remember that line numbers are based on input, not the output after earlier deletions.
* Distinguish POSIX functionality from GNU-specific extensions.
* Test complex address ranges against representative input before using them on important files.

# 🗁 Practical Exercises

**Exercise 1:** Print line 3 from a file.

**Exercise 2:** Delete the first line.

**Exercise 3:** Print the last line.

**Exercise 4:** Delete lines 3 through 6.

**Exercise 5:** Print all lines containing ERROR.

**Exercise 6:** Delete lines that do not contain WARNING.

**Exercise 7:** Print only lines beginning with `2026`.

**Exercise 8:** Delete lines ending with `.tmp`.

**Exercise 9:** Print the section between `BEGIN` and `END`.

**Exercise 10:** Delete the section between `START` and `STOP`, including both markers.

**Exercise 11:** Replace `localhost` with `127.0.0.1` only between lines 5 and 10.

**Exercise 12:** Print every second line using GNU `sed`.

**Exercise 13:** Apply two commands only to lines containing DEBUG.

**Exercise 14:** Print line 3 from each of two files using GNU `sed`.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
sed -n '3p' file.txt
```

**Solution 2:**

```bash
sed '1d' file.txt
```

**Solution 3:**

```bash
sed -n '$p' file.txt
```

**Solution 4:**

```bash
sed '3,6d' file.txt
```

**Solution 5:**

```bash
sed -n '/ERROR/p' file.txt
```

**Solution 6:**

```bash
sed '/WARNING/!d' file.txt
```

**Solution 7:**

```bash
sed -n '/^2026/p' file.txt
```

**Solution 8:**

```bash
sed '/\.tmp$/d' file.txt
```

**Solution 9:**

```bash
sed -n '/BEGIN/,/END/p' file.txt
```

**Solution 10:**

```bash
sed '/START/,/STOP/d' file.txt
```

**Solution 11:**

```bash
sed '5,10s/localhost/127.0.0.1/g' config.txt
```

**Solution 12:**

```bash
sed -n '1~2p' file.txt
```

**Solution 13:**

```bash
sed '/DEBUG/{
    s/DEBUG/INFO/
    p
}' file.txt
```

To suppress automatic printing and show only matching lines:

```bash
sed -n '/DEBUG/{
    s/DEBUG/INFO/
    p
}' file.txt
```

**Solution 14:**

```bash
sed -s -n '3p' file1.txt file2.txt
```

# 🗁 Addressing Workflow

```mermaid
flowchart TD
    A["Read Input Stream"] --> B["Choose Address"]
    B --> C{"Address Type"}
    C -->|Line Number| D["Select Specific Line"]
    C -->|Range| E["Select Line Range"]
    C -->|Pattern| F["Match Regular Expression"]
    C -->|Negation| G["Select Non-Matching Lines"]
    C -->|Stepped Address| H["Select Repeating Line Positions"]
    D --> I["Apply Sed Command"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J{"More Commands?"}
    J -->|Yes| K["Process Next Command"]
    K --> I
    J -->|No| L["Write Output"]
```

# 🗁 Summary

Addressing determines which lines receive `sed` commands.

Important addressing techniques include:

* Selecting specific line numbers.
* Selecting the first and last lines.
* Selecting numeric ranges.
* Matching regular expressions.
* Using negated addresses.
* Selecting ranges between patterns.
* Combining numeric and pattern addresses.
* Grouping commands with braces.
* Using GNU stepped addressing.
* Processing multiple files with separate line counters.

The general syntax is:

```bash
sed 'ADDRESS COMMAND' FILE
```

Understanding addressing is essential for writing precise, efficient, and maintainable `sed` scripts.
