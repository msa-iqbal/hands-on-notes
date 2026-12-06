# Sed Deletion

The `sed` deletion command removes selected lines or pattern-space content from the output stream.

The deletion command is represented by `d`.

It is commonly used for:

* Removing unwanted lines from text files.
* Deleting empty or blank lines.
* Removing lines containing specific patterns.
* Deleting line ranges.
* Cleaning log files.
* Filtering configuration files.
* Removing comments.
* Processing text streams in Linux automation.

The `d` command deletes the entire pattern space and starts processing the next input line.

# 🗁 Deletion Syntax

The basic syntax is:

```bash
sed 'ADDRESSd' FILE
```

Where:

* `sed`: Stream editor.
* `ADDRESS`: Line number, range, or pattern address.
* `d`: Delete command.
* `FILE`: Input file.

Example:

```bash
echo -e "Apple\nBanana\nOrange" |
sed '2d'
```

Output:

```text
Apple
Orange
```

The second line is removed from the output.

**Important:** By default, `sed` does not modify the original file. It writes the transformed result to standard output.

# 🗁 Creating a Practice File

Create a sample file:

```bash
cat > fruits.txt <<'EOF'
Apple
Banana
Orange
Mango
Grapes
Pineapple
EOF
```

Display the file:

```bash
cat fruits.txt
```

Output:

```text
Apple
Banana
Orange
Mango
Grapes
Pineapple
```

Use this file for the following examples.

# 🗁 Delete a Specific Line

Use a line number followed by `d`.

**Delete line 2:**

```bash
sed '2d' fruits.txt
```

Output:

```text
Apple
Orange
Mango
Grapes
Pineapple
```

**Delete line 4:**

```bash
sed '4d' fruits.txt
```

Output:

```text
Apple
Banana
Orange
Grapes
Pineapple
```

# 🗁 Delete Multiple Specific Lines

You can use multiple deletion commands in one expression.

**Delete lines 2 and 4:**

```bash
sed -e '2d' -e '4d' fruits.txt
```

Output:

```text
Apple
Orange
Grapes
Pineapple
```

The second command operates on the remaining stream after the first deletion. Therefore, the original fourth line is deleted by the second command.

To delete original lines 2 and 4 reliably in one address expression, use:

```bash
sed '2d;4d' fruits.txt
```

This also processes the commands sequentially, so the original line numbering remains based on the input stream's current line numbers.

# 🗁 Delete a Range of Lines

Use two line numbers separated by a comma.

**Delete lines 2 through 4:**

```bash
sed '2,4d' fruits.txt
```

Output:

```text
Apple
Grapes
Pineapple
```

**Delete lines 1 through 3:**

```bash
sed '1,3d' fruits.txt
```

Output:

```text
Mango
Grapes
Pineapple
```

**Delete the first five lines:**

```bash
sed '1,5d' fruits.txt
```

Output:

```text
Pineapple
```

# 🗁 Delete the First Line

Use the address `1`.

```bash
sed '1d' fruits.txt
```

This removes only the first line.

# 🗁 Delete the Last Line

Use the special address `$`.

```bash
sed '$d' fruits.txt
```

Output:

```text
Apple
Banana
Orange
Mango
Grapes
```

The `$` address represents the final input line.

# 🗁 Delete All Lines

Use an unrestricted deletion command:

```bash
sed 'd' fruits.txt
```

This produces no output.

Alternatively:

```bash
sed '1,$d' fruits.txt
```

Both commands delete every input line from the output stream.

# 🗁 Delete Lines Containing a Pattern

You can delete lines that match a regular expression.

**Delete lines containing Banana:**

```bash
sed '/Banana/d' fruits.txt
```

Output:

```text
Apple
Orange
Mango
Grapes
Pineapple
```

**Delete lines containing the word Apple:**

```bash
sed '/Apple/d' fruits.txt
```

This also matches `Pineapple` because the pattern `Apple` appears inside that word.

**Match Apple as a complete line:**

```bash
sed '/^Apple$/d' fruits.txt
```

Anchors:

* `^`: Beginning of a line.
* `$`: End of a line.

# 🗁 Case-Insensitive Deletion

GNU `sed` supports the `I` address modifier for case-insensitive matching.

**Example:**

```bash
printf 'Linux\nlinux\nLINUX\nWindows\n' |
sed '/linux/Id'
```

Output:

```text
Windows
```

The `I` modifier is a GNU extension and may not work with other `sed` implementations.

# 🗁 Delete Lines That Do Not Match a Pattern

Use the negation operator `!` to select lines that do not match an address.

**Delete all lines that do not contain Linux:**

```bash
printf 'Linux\nWindows\nUbuntu\nLinux Server\n' |
sed '/Linux/!d'
```

Output:

```text
Linux
Linux Server
```

**Keep only lines containing a specific pattern:**

```bash
sed -n '/Banana/p' fruits.txt
```

This uses printing rather than deletion, but produces a similar filtering result.

# 🗁 Delete Empty Lines

Use a regular expression that matches an empty line.

```bash
sed '/^$/d' file.txt
```

Explanation:

* `^`: Beginning of the line.
* `$`: End of the line.
* `^$`: A line containing no characters.

Example:

```bash
printf 'Linux\n\nUbuntu\n\nDebian\n' |
sed '/^$/d'
```

Output:

```text
Linux
Ubuntu
Debian
```

# 🗁 Delete Lines Containing Only Whitespace

An empty line and a line containing spaces or tabs are not identical.

Use a POSIX character class to match whitespace:

```bash
sed '/^[[:space:]]*$/d' file.txt
```

This removes:

* Completely empty lines.
* Lines containing only spaces.
* Lines containing only tabs.
* Lines containing other POSIX whitespace characters.

Example:

```bash
printf 'Linux\n   \nUbuntu\n\t\nDebian\n' |
sed '/^[[:space:]]*$/d'
```

Output:

```text
Linux
Ubuntu
Debian
```

# 🗁 Delete Lines Starting With a Pattern

Use the beginning-of-line anchor `^`.

**Delete comment lines starting with `#`:**

```bash
sed '/^#/d' config.txt
```

**Delete lines beginning with `//`:**

```bash
sed '|^//|d' config.txt
```

The second example is not valid `sed` address syntax because the delimiter is not part of a regular-expression address. Use:

```bash
sed '/^\/\//d' config.txt
```

Or use an extended regular expression:

```bash
sed -E '/^\/\//d' config.txt
```

# 🗁 Delete Lines Ending With a Pattern

Use the end-of-line anchor `$`.

**Delete lines ending with `.tmp`:**

```bash
sed '/\.tmp$/d' files.txt
```

**Delete lines ending with `ERROR`:**

```bash
sed '/ERROR$/d' application.log
```

The dot is escaped in `.tmp` because an unescaped dot matches any character.

# 🗁 Delete Lines Within a Range Using Patterns

You can use regular expressions to define the beginning and end of a range.

**Delete lines from BEGIN to END, including both markers:**

```bash
sed '/BEGIN/,/END/d' file.txt
```

Example:

```bash
cat > sections.txt <<'EOF'
Header
BEGIN
Private section 1
Private section 2
END
Footer
EOF
```

Execute:

```bash
sed '/BEGIN/,/END/d' sections.txt
```

Output:

```text
Header
Footer
```

The range starts at the first line matching `BEGIN` and ends at the first subsequent line matching `END`.

# 🗁 Delete Lines Between Two Patterns

Sometimes you want to preserve the beginning and ending marker lines while deleting their contents.

Use a range with negated addresses and a combination of commands:

```bash
sed '/BEGIN/,/END/ {
    /BEGIN/! {
        /END/!d
    }
}' sections.txt
```

Output:

```text
Header
BEGIN
END
Footer
```

Explanation:

* Select the range from `BEGIN` to `END`.
* Preserve the `BEGIN` line.
* Preserve the `END` line.
* Delete all other lines inside the range.

# 🗁 Delete Every Second Line

GNU `sed` supports the `first~step` address syntax.

**Delete every second line starting from line 2:**

```bash
sed '2~2d' fruits.txt
```

Output:

```text
Apple
Orange
Grapes
```

**Delete every third line starting from line 3:**

```bash
sed '3~3d' fruits.txt
```

Output:

```text
Apple
Banana
Mango
Grapes
```

The `first~step` syntax is a GNU extension.

# 🗁 Delete Lines Before a Matching Pattern

Use a line range beginning at line 1 and ending at the matching pattern.

**Delete everything before and including the first line containing Orange:**

```bash
sed '1,/Orange/d' fruits.txt
```

Output:

```text
Mango
Grapes
Pineapple
```

To preserve the matching line and remove only the preceding lines:

```bash
sed '1,/Orange/{ /Orange/!d; }' fruits.txt
```

Output:

```text
Orange
Mango
Grapes
Pineapple
```

# 🗁 Delete Lines After a Matching Pattern

Use a range from the matching pattern to the end of the file.

**Delete the matching line and everything after it:**

```bash
sed '/Orange/,$d' fruits.txt
```

Output:

```text
Apple
Banana
```

To preserve the matching line and delete everything after it:

```bash
sed '/Orange/,${
    /Orange/!d
}' fruits.txt
```

Output:

```text
Apple
Banana
Orange
```

# 🗁 Delete Lines Based on Line Number and Pattern

You can combine a line-number address and a regular-expression address.

**Delete lines containing ERROR only after line 10:**

```bash
sed '11,${/ERROR/d}' application.log
```

**Delete lines containing DEBUG between lines 5 and 20:**

```bash
sed '5,20{/DEBUG/d}' application.log
```

This is useful when a pattern should only be removed within a particular section of a file.

# 🗁 Delete Multiple Patterns

Use semicolons or multiple `-e` options.

**Delete empty lines and comment lines:**

```bash
sed -e '/^[[:space:]]*$/d' -e '/^[[:space:]]*#/d' config.txt
```

**Delete multiple unwanted patterns:**

```bash
sed \
    -e '/DEBUG/d' \
    -e '/TRACE/d' \
    -e '/HEARTBEAT/d' \
    application.log
```

Each command is executed sequentially for every input line.

# 🗁 Delete Text From Pattern Space

The `d` command deletes the entire pattern space and starts the next input cycle.

The `D` command behaves differently when pattern space contains multiple lines.

* `d`: Delete the entire pattern space.
* `D`: Delete only up to the first embedded newline and restart the script without reading another input line.

Example using `N` to combine two lines:

```bash
printf 'First\nSecond\nThird\n' |
sed 'N;D'
```

Output:

```text
Third
```

This is an advanced technique for processing multi-line pattern spaces.

# 🗁 Delete Lines In-Place

By default, deletion only affects the output.

To modify the original file, use the `-i` option with GNU `sed`.

**Delete line 2:**

```bash
sed -i '2d' fruits.txt
```

**Delete empty lines:**

```bash
sed -i '/^$/d' fruits.txt
```

**Delete lines containing DEBUG:**

```bash
sed -i '/DEBUG/d' application.log
```

# 🗁 Create a Backup Before Deletion

Use `-i.bak` to create a backup before modifying the original file.

**Example:**

```bash
sed -i.bak '/DEBUG/d' application.log
```

This creates:

```text
application.log
application.log.bak
```

The backup retains the original content.

Restore the original file if needed:

```bash
cp application.log.bak application.log
```

For macOS/BSD `sed`, in-place editing uses different syntax:

```bash
sed -i '' '/DEBUG/d' application.log
```

With a backup extension:

```bash
sed -i '.bak' '/DEBUG/d' application.log
```

# 🗁 Delete Lines From Multiple Files

You can process multiple files with one command.

**Display output without modifying files:**

```bash
sed '/DEBUG/d' app1.log app2.log app3.log
```

**Modify files in place with GNU `sed`:**

```bash
sed -i.bak '/DEBUG/d' app1.log app2.log app3.log
```

**Process matching files recursively:**

```bash
find ./logs -type f -name "*.log" -print0 |
xargs -0 -r sed -i.bak '/DEBUG/d'
```

The `-print0` and `-0` options safely handle filenames containing spaces and other special characters.

# 🗁 Practical Log Cleaning

Suppose an application log contains:

```text
2026-12-04 08:00:00 INFO Application started
2026-12-04 08:01:00 DEBUG Initializing cache
2026-12-04 08:02:00 ERROR Database connection failed
2026-12-04 08:03:00 DEBUG Retrying connection
2026-12-04 08:04:00 INFO Connection restored
2026-12-04 08:05:00 DEBUG Cache initialized
```

Delete DEBUG lines:

```bash
sed '/DEBUG/d' application.log
```

Keep only ERROR and WARNING messages using an inverse match:

```bash
sed -n '/ERROR\|WARNING/p' application.log
```

With extended regular expressions:

```bash
sed -n -E '/ERROR|WARNING/p' application.log
```

Remove lines containing a specific IP address:

```bash
sed '/192\.168\.1\.100/d' application.log
```

# 🗁 Practical Configuration Cleanup

Suppose a configuration file contains:

```text
# Application configuration

APP_NAME=MyApplication

# Database settings
DB_HOST=localhost
DB_PORT=5432

# Debug settings
DEBUG=true
```

Remove comment lines:

```bash
sed '/^[[:space:]]*#/d' config.env
```

Remove blank and whitespace-only lines:

```bash
sed '/^[[:space:]]*$/d' config.env
```

Remove both comments and blank lines:

```bash
sed -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' config.env
```

# 🗁 Troubleshooting

**The command deletes more lines than expected**

Check whether your pattern matches substrings rather than complete lines.

Use anchors when appropriate:

```bash
sed '/^ERROR$/d' file.txt
```

**The last line is not deleted**

Use the `$` address:

```bash
sed '$d' file.txt
```

**Whitespace-only lines remain**

Use a whitespace-aware expression:

```bash
sed '/^[[:space:]]*$/d' file.txt
```

**Only the matching line is deleted, not the entire section**

Use a range:

```bash
sed '/BEGIN/,/END/d' file.txt
```

**The original file remains unchanged**

Without `-i`, `sed` writes the transformed output to standard output.

Use:

```bash
sed -i.bak '/DEBUG/d' file.txt
```

**The command behaves differently on macOS and Linux**

Check for GNU-specific features such as `first~step` addressing and the in-place editing syntax.

**The deletion command produces no output**

Check whether the address matches every input line. An unrestricted command such as `sed 'd' file.txt` intentionally removes all lines from the output.

# 🗁 Best Practices

* Test deletion commands without `-i` first.
* Create backups before modifying important files.
* Use `^` and `$` to match complete lines.
* Use `[[:space:]]` to handle whitespace consistently.
* Use ranges for deleting sections.
* Use explicit addresses to avoid unintended deletions.
* Use `-print0` and `xargs -0` when processing arbitrary filenames.
* Avoid deleting log or configuration data without confirming the selection.
* Keep the original files when performing destructive operations.
* Validate configuration files after cleanup.

# 🗁 Practical Exercises

**Exercise 1:** Delete the second line from a text file.

**Exercise 2:** Delete the first line.

**Exercise 3:** Delete the last line.

**Exercise 4:** Delete lines 3 through 6.

**Exercise 5:** Delete all empty lines.

**Exercise 6:** Delete lines containing the word `DEBUG`.

**Exercise 7:** Delete lines that do not contain `ERROR`.

**Exercise 8:** Delete lines starting with `#`.

**Exercise 9:** Delete lines ending with `.tmp`.

**Exercise 10:** Delete a section beginning with `BEGIN` and ending with `END`, including both markers.

**Exercise 11:** Remove blank lines and comment lines from a configuration file.

**Exercise 12:** Delete DEBUG lines in place while creating a backup.

**Exercise 13:** Preserve the `START` and `END` markers but delete the content between them.

**Exercise 14:** Delete every second line using GNU `sed`.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
sed '2d' file.txt
```

**Solution 2:**

```bash
sed '1d' file.txt
```

**Solution 3:**

```bash
sed '$d' file.txt
```

**Solution 4:**

```bash
sed '3,6d' file.txt
```

**Solution 5:**

```bash
sed '/^$/d' file.txt
```

**Solution 6:**

```bash
sed '/DEBUG/d' file.txt
```

**Solution 7:**

```bash
sed '/ERROR/!d' file.txt
```

**Solution 8:**

```bash
sed '/^#/d' file.txt
```

**Solution 9:**

```bash
sed '/\.tmp$/d' file.txt
```

**Solution 10:**

```bash
sed '/BEGIN/,/END/d' file.txt
```

**Solution 11:**

```bash
sed -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' config.txt
```

**Solution 12:**

```bash
sed -i.bak '/DEBUG/d' application.log
```

**Solution 13:**

```bash
sed '/START/,/END/{
    /START/!{
        /END/!d
    }
}' file.txt
```

**Solution 14:**

```bash
sed '2~2d' file.txt
```

# 🗁 Deletion Workflow

```mermaid
flowchart TD
    A["Read Input File"] --> B["Identify Unwanted Content"]
    B --> C["Choose Address"]
    C --> D{"Selection Type"}
    D -->|Line Number| E["Select Specific Line"]
    D -->|Range| F["Select Line Range"]
    D -->|Pattern| G["Select Matching Lines"]
    D -->|Negated Pattern| H["Select Non-Matching Lines"]
    E --> I["Apply d Command"]
    F --> I
    G --> I
    H --> I
    I --> J["Review Output"]
    J --> K{"Modify Original File?"}
    K -->|No| L["Keep Output on Standard Output"]
    K -->|Yes| M["Create Backup and Use -i"]
    L --> N["Finish"]
    M --> N
```

# 🗁 Summary

The `d` command removes selected lines from the output stream.

Important deletion techniques include:

* Deleting specific lines.
* Deleting line ranges.
* Deleting the first or last line.
* Deleting lines matching patterns.
* Removing empty and whitespace-only lines.
* Deleting comments and unwanted log entries.
* Deleting sections between markers.
* Using negated addresses.
* Deleting lines in-place with backups.
* Processing multiple files.

The general syntax to remember is:

```bash
sed 'ADDRESSd' FILE
```

The `d` command is essential for filtering and cleaning text streams in Linux administration, scripting, and automation.
