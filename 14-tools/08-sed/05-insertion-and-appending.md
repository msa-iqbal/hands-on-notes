# Sed Insertion and Appending

The `sed` stream editor provides commands for inserting and appending text to the pattern space during text processing.

The two primary commands are:

* `i`: Insert text before the selected line.
* `a`: Append text after the selected line.

Another useful command is:

* `c`: Replace an entire selected line or range with new text.

These commands are useful for:

* Adding configuration entries.
* Inserting comments into files.
* Adding headers and footers.
* Adding log annotations.
* Updating structured text files.
* Automating repetitive file modifications.

# 🗁 Insertion and Appending Syntax

The basic syntax for inserting text is:

```bash
sed '/PATTERN/i\
TEXT' FILE
```

The basic syntax for appending text is:

```bash
sed '/PATTERN/a\
TEXT' FILE
```

Explanation:

| Command | Description |
|---|---|
| `i` | Insert text before the selected line |
| `a` | Append text after the selected line |
| `c` | Change or replace the selected line or range |

These commands normally write the modified output to standard output without changing the original file.

# 🗁 Creating a Practice File

Create a sample file:

```bash
cat > employees.txt <<'EOF'
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
EOF
```

Display the file:

```bash
cat employees.txt
```

Use this file for the following examples.

# 🗁 Insert Text Before a Specific Line

Use the `i` command with a line number.

**Insert text before line 2:**

```bash
sed '2i\
New Employee Record' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: IT
New Employee Record
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
```

The inserted text appears immediately before the selected line.

# 🗁 Insert Text Before a Matching Pattern

You can use a regular expression as the address.

**Insert a message before the line containing Hasan:**

```bash
sed '/Hasan/i\
Employee Information' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
Employee Information
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
```

# 🗁 Insert Text at the Beginning of a File

Use line number `1` with the `i` command.

```bash
sed '1i\
Employee Directory' employees.txt
```

Output:

```text
Employee Directory
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
```

This is useful for adding document titles, file descriptions, and headers.

# 🗁 Append Text After a Specific Line

Use the `a` command with a line number.

**Append text after line 2:**

```bash
sed '2a\
New Employee Record' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
New Employee Record
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
```

The appended text appears immediately after the selected line.

# 🗁 Append Text After a Matching Pattern

You can append text after a line that matches a pattern.

**Append a message after the line containing Karim:**

```bash
sed '/Karim/a\
Employee record verified' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
Employee record verified
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
```

# 🗁 Append Text at the End of a File

Use the special address `$`.

```bash
sed '$a\
End of Employee Records' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
End of Employee Records
```

This is useful for adding footers and final notes.

# 🗁 Insert Multiple Lines

You can insert multiple lines by placing a backslash at the end of each continued command line.

**Example:**

```bash
sed '1i\
Employee Directory\
Company: Example Ltd.\
Department: Human Resources\
---------------------------' employees.txt
```

Output:

```text
Employee Directory
Company: Example Ltd.
Department: Human Resources
---------------------------
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
```

Each continued line becomes a separate inserted line.

# 🗁 Append Multiple Lines

The same continuation technique works with the `a` command.

```bash
sed '$a\
Report Generated: 2026-12-04\
Status: Completed\
End of Report' employees.txt
```

This appends three lines after the final input line.

# 🗁 Insert Text Using GNU Sed's Compact Syntax

GNU `sed` supports a compact syntax for insertion and appending.

**Insert before line 2:**

```bash
sed '2i New Employee Record' employees.txt
```

**Append after line 2:**

```bash
sed '2a New Employee Record' employees.txt
```

This syntax is convenient for short, single-line text.

For portable scripts, the traditional backslash-and-newline form is generally safer.

# 🗁 Insert Text Before Every Matching Line

When an address matches multiple lines, the insertion command runs for each match.

**Example:**

```bash
printf 'INFO: Started\nERROR: Failed\nINFO: Retrying\nERROR: Timeout\n' |
sed '/ERROR/i\
Attention: Error detected'
```

Output:

```text
INFO: Started
Attention: Error detected
ERROR: Failed
INFO: Retrying
Attention: Error detected
ERROR: Timeout
```

# 🗁 Append Text After Every Matching Line

**Example:**

```bash
printf 'INFO: Started\nERROR: Failed\nINFO: Retrying\nERROR: Timeout\n' |
sed '/ERROR/a\
Action required'
```

Output:

```text
INFO: Started
ERROR: Failed
Action required
INFO: Retrying
ERROR: Timeout
Action required
```

# 🗁 Insert Text Within a Line Range

You can restrict insertion or appending to a specific range.

**Insert a note before lines 2 through 4:**

```bash
sed '2,4i\
Employee Section' employees.txt
```

The note is inserted before each selected line.

**Append a note after lines 2 through 4:**

```bash
sed '2,4a\
Record processed' employees.txt
```

The note is appended after each selected line.

# 🗁 Insert Text Only on the First Matching Line

Use a range beginning with the first matching line and ending at the end of the file, combined with a quit command when appropriate.

A straightforward GNU/POSIX-compatible approach is to use a flag in the script:

```bash
sed '/ERROR/{
    i\
First error detected
    q
}' application.log
```

This inserts a message before the first matching line and stops processing afterward.

If you need the entire file in the output, use a range ending at the first match:

```bash
sed '0,/ERROR/{
    /ERROR/i\
First error detected
}' application.log
```

The `0,/ERROR/` address form is a GNU `sed` extension. For portable scripts, use a different approach or explicitly track whether the first match has been handled.

# 🗁 Replace a Line Using the Change Command

The `c` command replaces selected lines with new text.

**Replace line 2:**

```bash
sed '2c\
Employee information updated' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: IT
Employee information updated
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
```

The original second line is replaced entirely.

# 🗁 Replace Lines Matching a Pattern

You can use a regular expression to select lines for replacement.

**Replace the line containing Karim:**

```bash
sed '/Karim/c\
Employee record unavailable' employees.txt
```

The entire matching line is replaced with the supplied text.

# 🗁 Replace a Range of Lines

Use two addresses separated by a comma.

**Replace lines 2 through 4:**

```bash
sed '2,4c\
Employee information hidden' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: IT
Employee information hidden
ID: 105, Name: Nabila, Department: Marketing
```

The selected range is replaced by one replacement text block.

# 🗁 Insert Comments Into Configuration Files

Suppose a configuration file contains:

```text
APP_NAME=MyApplication
APP_ENV=production
DB_HOST=localhost
DB_PORT=5432
```

Insert a comment before the database settings:

```bash
sed '/DB_HOST/i\
# Database configuration' config.env
```

Output:

```text
APP_NAME=MyApplication
APP_ENV=production
# Database configuration
DB_HOST=localhost
DB_PORT=5432
```

# 🗁 Add a Header and Footer

A header can be inserted before the first line, while a footer can be appended after the last line.

```bash
sed \
    -e '1i\
Application Configuration' \
    -e '$a\
End of Configuration' \
    config.env
```

This adds a title and an ending marker without modifying the original file.

# 🗁 Add a New Configuration Entry

Insert a setting before a known configuration entry.

```bash
sed '/DB_HOST/i\
DB_CONNECTION=mysql' config.env
```

Or append a setting to the end:

```bash
sed '$a\
APP_DEBUG=false' config.env
```

For production configuration files, check for duplicate keys and validate the resulting file.

# 🗁 Modify Files In-Place

By default, `sed` writes the transformed output to standard output.

Use `-i` with GNU `sed` to modify the original file.

**Insert a header:**

```bash
sed -i '1i\
Application Configuration' config.env
```

**Append a footer:**

```bash
sed -i '$a\
End of Configuration' config.env
```

**Replace a matching line:**

```bash
sed -i '/DB_HOST/c\
DB_HOST=127.0.0.1' config.env
```

# 🗁 Create a Backup Before Editing

Use `-i.bak` with GNU `sed`.

**Example:**

```bash
sed -i.bak '1i\
Application Configuration' config.env
```

This creates:

```text
config.env
config.env.bak
```

Restore the original file if necessary:

```bash
cp config.env.bak config.env
```

On macOS/BSD `sed`, in-place editing uses different syntax:

```bash
sed -i '' '1i\
Application Configuration
' config.env
```

With a backup extension:

```bash
sed -i '.bak' '1i\
Application Configuration
' config.env
```

# 🗁 Use a Sed Script File

For multiple insertion, appending, and replacement operations, create a reusable script.

Create `update.sed`:

```bash
cat > update.sed <<'EOF'
1i\
Application Configuration

/DB_HOST/i\
# Database Settings

$ a\
End of Configuration
EOF
```

Execute the script:

```bash
sed -f update.sed config.env
```

This keeps complex editing instructions separate from shell commands.

# 🗁 Insertion, Appending, and Change Comparison

| Command | Operation | Position |
|---|---|---|
| `i` | Insert text | Before selected line |
| `a` | Append text | After selected line |
| `c` | Replace selected line or range | At selected position |

Example input:

```text
First
Second
Third
```

Insert before line 2:

```bash
sed '2i\
New' file.txt
```

Result:

```text
First
New
Second
Third
```

Append after line 2:

```bash
sed '2a\
New' file.txt
```

Result:

```text
First
Second
New
Third
```

Change line 2:

```bash
sed '2c\
New' file.txt
```

Result:

```text
First
New
Third
```

# 🗁 Troubleshooting

**Inserted text appears in the wrong position**

Check whether you used `i` or `a`.

* `i` inserts before the selected line.
* `a` appends after the selected line.

**Only one line is inserted instead of multiple lines**

Check the continuation syntax. Each additional line in the traditional form must be correctly escaped with a backslash at the end of the preceding command line.

**The command produces an unterminated command error**

Check the newline and backslash structure. A missing continuation backslash can cause the command to be parsed incorrectly.

**The original file is unchanged**

Without `-i`, the output is sent to standard output.

Use:

```bash
sed -i.bak '1i\
Header' file.txt
```

**The change command removes more content than expected**

Check whether the address selects a range. The `c` command replaces the entire selected range, not just matching text within each line.

**The command works on Linux but fails on macOS**

Check the implementation-specific syntax for:

* In-place editing with `-i`.
* Insertion and appending command formatting.
* GNU-specific address expressions.

**Inserted text contains special characters**

Shell quoting and `sed` command parsing both affect special characters. Test complex text with a temporary file before modifying important data.

# 🗁 Best Practices

* Use `i` for inserting before a line.
* Use `a` for appending after a line.
* Use `c` when replacing an entire selected line or range.
* Use line numbers when the target position is predictable.
* Use patterns when the target line is identified by its content.
* Use script files for reusable editing workflows.
* Test commands without `-i` before modifying files.
* Create backups before editing important configuration files.
* Validate configuration files after making changes.
* Avoid inserting duplicate configuration keys.
* Prefer a dedicated parser when editing complex structured formats such as JSON or YAML.

# 🗁 Practical Exercises

**Exercise 1:** Insert a header before the first line of a text file.

**Exercise 2:** Insert a message before line 3.

**Exercise 3:** Append a message after line 2.

**Exercise 4:** Append a footer to the end of a file.

**Exercise 5:** Insert a comment before every line containing `DB_HOST`.

**Exercise 6:** Append a note after every line containing `ERROR`.

**Exercise 7:** Insert three lines at the beginning of a file.

**Exercise 8:** Replace line 4 with `Configuration updated`.

**Exercise 9:** Replace every line containing `DEBUG` with `Debug logging disabled`.

**Exercise 10:** Replace lines 2 through 5 with a single message.

**Exercise 11:** Add a header and footer to a configuration file.

**Exercise 12:** Modify a file in-place while creating a backup.

**Exercise 13:** Create a `.sed` script that inserts a database comment and appends a footer.

**Exercise 14:** Explain the difference between `i`, `a`, and `c`.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
sed '1i\
Application Report' file.txt
```

**Solution 2:**

```bash
sed '3i\
New Entry' file.txt
```

**Solution 3:**

```bash
sed '2a\
New Entry' file.txt
```

**Solution 4:**

```bash
sed '$a\
End of File' file.txt
```

**Solution 5:**

```bash
sed '/DB_HOST/i\
# Database Configuration' config.env
```

**Solution 6:**

```bash
sed '/ERROR/a\
Action Required' application.log
```

**Solution 7:**

```bash
sed '1i\
Application Report\
Company: Example Ltd.\
Status: Active' file.txt
```

**Solution 8:**

```bash
sed '4c\
Configuration updated' file.txt
```

**Solution 9:**

```bash
sed '/DEBUG/c\
Debug logging disabled' application.log
```

**Solution 10:**

```bash
sed '2,5c\
Configuration section replaced' file.txt
```

**Solution 11:**

```bash
sed \
    -e '1i\
Application Configuration' \
    -e '$a\
End of Configuration' \
    config.env
```

**Solution 12:**

```bash
sed -i.bak '1i\
Application Report' file.txt
```

**Solution 13:**

Create the script:

```bash
cat > update.sed <<'EOF'
/DB_HOST/i\
# Database Configuration

$ a\
End of Configuration
EOF
```

Execute it:

```bash
sed -f update.sed config.env
```

**Solution 14:**

* `i`: Inserts text before the selected line.
* `a`: Appends text after the selected line.
* `c`: Replaces the selected line or range with new text.

# 🗁 Insertion and Appending Workflow

```mermaid
flowchart TD
    A["Read Input File"] --> B["Identify Target Position"]
    B --> C{"Required Operation"}
    C -->|Insert Before| D["Use i Command"]
    C -->|Append After| E["Use a Command"]
    C -->|Replace Line| F["Use c Command"]
    D --> G["Generate Modified Output"]
    E --> G
    F --> G
    G --> H{"Modify Original File?"}
    H -->|No| I["Write to Standard Output"]
    H -->|Yes| J["Create Backup and Use -i"]
    I --> K["Validate Output"]
    J --> K
    K --> L["Finish"]
```

# 🗁 Summary

The `sed` insertion and appending commands allow you to add or replace text while processing input streams.

Important commands:

```bash
sed '1i\
Header' file.txt
```

```bash
sed '$a\
Footer' file.txt
```

```bash
sed '2c\
Updated Line' file.txt
```

Remember:

* `i` inserts before a selected line.
* `a` appends after a selected line.
* `c` replaces selected lines.

These commands are useful for configuration management, log processing, document manipulation, and Linux shell automation.
