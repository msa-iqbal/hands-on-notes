# Sed Substitution

Substitution is one of the most important features of `sed`. It allows you to search for text and replace matching content with new text.

The substitution command is represented by `s`.

It is commonly used for:

* Replacing words and phrases.
* Updating configuration values.
* Modifying file extensions and paths.
* Cleaning application logs.
* Replacing multiple occurrences.
* Performing automated source-code transformations.
* Updating text across multiple files.

# 🗁 Substitution Syntax

The general syntax is:

```bash
sed 's/SEARCH/REPLACEMENT/FLAGS' FILE
```

Explanation:

* `s`: Substitution command.
* `SEARCH`: Text or regular expression to find.
* `REPLACEMENT`: New text.
* `FLAGS`: Optional substitution behavior.
* `FILE`: Input file.

Basic example:

```bash
echo "Hello World" | sed 's/World/Linux/'
```

Output:

```text
Hello Linux
```

The substitution changes the output without modifying the original input.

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

Display the original file:

```bash
cat employees.txt
```

Use this file for the following examples.

# 🗁 Basic Text Replacement

Replace the first occurrence of a word on each line.

```bash
sed 's/IT/Engineering/' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: Engineering
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: Engineering
ID: 105, Name: Nabila, Department: Marketing
```

The substitution is performed independently on each input line.

# 🗁 Replace All Occurrences in a Line

By default, `sed` replaces only the first occurrence of the pattern on each line.

Use the `g` flag to replace all occurrences in each line.

**Example:**

```bash
echo "Linux is Linux and Linux is powerful" |
sed 's/Linux/Ubuntu/g'
```

Output:

```text
Ubuntu is Ubuntu and Ubuntu is powerful
```

Without `g`:

```bash
echo "Linux is Linux and Linux is powerful" |
sed 's/Linux/Ubuntu/'
```

Output:

```text
Ubuntu is Linux and Linux is powerful
```

# 🗁 Replace a Specific Occurrence

You can replace a particular occurrence using a numeric substitution flag.

**Replace the first occurrence:**

```bash
echo "apple apple apple" | sed 's/apple/orange/1'
```

Output:

```text
orange apple apple
```

**Replace the second occurrence:**

```bash
echo "apple apple apple" | sed 's/apple/orange/2'
```

Output:

```text
apple orange apple
```

**Replace the third occurrence:**

```bash
echo "apple apple apple" | sed 's/apple/orange/3'
```

Output:

```text
apple apple orange
```

# 🗁 Replace from a Specific Occurrence Onward

Use a numeric occurrence followed by `g` to replace that occurrence and every subsequent match on the same line.

**Example:**

```bash
echo "apple apple apple apple" |
sed 's/apple/orange/2g'
```

Output:

```text
apple orange orange orange
```

# 🗁 Case-Insensitive Substitution

GNU `sed` supports the `I` substitution flag for case-insensitive matching.

**Example:**

```bash
echo "Linux linux LINUX" |
sed 's/linux/Ubuntu/Ig'
```

Output:

```text
Ubuntu Ubuntu Ubuntu
```

The `I` flag is a GNU extension and is not supported by every `sed` implementation.

# 🗁 Print Only Modified Lines

Use the `p` flag to print a line only when a substitution succeeds.

**Example:**

```bash
sed -n 's/IT/Engineering/p' employees.txt
```

Output:

```text
ID: 101, Name: Rahim, Department: Engineering
ID: 104, Name: Sumaiya, Department: Engineering
```

Explanation:

* `-n`: Suppress automatic printing.
* `s/IT/Engineering/`: Perform substitution.
* `p`: Print the modified pattern space when substitution succeeds.

# 🗁 Substitute Using Regular Expressions

The search portion of a substitution can contain regular expressions.

**Replace digits with X:**

```bash
echo "User123" | sed 's/[0-9]/X/g'
```

Output:

```text
UserXXX
```

**Replace multiple consecutive digits:**

```bash
echo "Order12345" | sed 's/[0-9]\+/X/g'
```

Output:

```text
OrderX
```

The `\+` quantifier is a GNU/BRE extension. With extended regular expressions, use:

```bash
echo "Order12345" | sed -E 's/[0-9]+/X/g'
```

**Replace leading spaces:**

```bash
echo "    Linux" | sed 's/^[[:space:]]*//'
```

Output:

```text
Linux
```

**Replace trailing spaces:**

```bash
echo "Linux    " | sed 's/[[:space:]]*$//'
```

Output:

```text
Linux
```

**Replace repeated spaces with one space:**

```bash
echo "Linux     Administration" |
sed -E 's/ +/ /g'
```

Output:

```text
Linux Administration
```

# 🗁 Anchored Substitution

Anchors allow you to match text based on its position in a line.

**Replace text only at the beginning:**

```bash
echo "Linux Linux Linux" |
sed 's/^Linux/Ubuntu/'
```

Output:

```text
Ubuntu Linux Linux
```

**Replace text only at the end:**

```bash
echo "Linux Linux Linux" |
sed 's/Linux$/Ubuntu/'
```

Output:

```text
Linux Linux Ubuntu
```

**Replace an entire matching line:**

```bash
echo "Linux" | sed 's/^Linux$/Ubuntu/'
```

Output:

```text
Ubuntu
```

# 🗁 Replace Text Using Capturing Groups

Capturing groups allow you to reuse matched portions of text in the replacement.

In basic regular expressions, use escaped parentheses `\(` and `\)`.

**Example:**

```bash
echo "John Smith" |
sed 's/\(John\) \(Smith\)/\2, \1/'
```

Output:

```text
Smith, John
```

Explanation:

* `\(John\)` captures the first name.
* `\(Smith\)` captures the last name.
* `\1` references the first captured group.
* `\2` references the second captured group.

With extended regular expressions:

```bash
echo "John Smith" |
sed -E 's/(John) (Smith)/\2, \1/'
```

# 🗁 Reformat Dates

Substitution can rearrange date components.

Example:

```bash
echo "2026-12-04" |
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/'
```

Output:

```text
04/12/2026
```

This changes the display format from `YYYY-MM-DD` to `DD/MM/YYYY`.

# 🗁 Change File Extensions

Replace a filename extension.

```bash
echo "report.txt" |
sed 's/\.txt$/.md/'
```

Output:

```text
report.md
```

The escaped dot `\.` matches a literal period.

Process a list of filenames:

```bash
printf 'file1.txt\nfile2.txt\nfile3.txt\n' |
sed 's/\.txt$/.md/'
```

Output:

```text
file1.md
file2.md
file3.md
```

# 🗁 Change URL Protocols

Replace an HTTP protocol with HTTPS.

```bash
echo "http://example.com" |
sed 's|^http://|https://|'
```

Output:

```text
https://example.com
```

The vertical bar is used as a delimiter instead of `/`.

This avoids escaping the slashes in the URL.

# 🗁 Using Alternative Delimiters

The substitution command does not require `/` as its delimiter.

You can use another character when it makes the pattern easier to read.

**Using `|`:**

```bash
echo "/var/www/html" |
sed 's|/var/www|/srv/www|'
```

Output:

```text
/srv/www/html
```

**Using `#`:**

```bash
echo "192.168.1.10" |
sed 's#192.168.1.10#10.0.0.10#'
```

Output:

```text
10.0.0.10
```

Alternative delimiters are particularly useful when working with file paths, URLs, and directory structures.

# 🗁 Substitute Only on Matching Lines

You can combine an address with a substitution command.

**Replace IT only on lines containing Rahim:**

```bash
sed '/Rahim/s/IT/Engineering/' employees.txt
```

**Replace Finance only on lines containing Hasan:**

```bash
sed '/Hasan/s/Finance/Accounting/' employees.txt
```

**Replace a value only on the first line:**

```bash
sed '1s/IT/Engineering/' employees.txt
```

**Replace values only between two line numbers:**

```bash
sed '2,4s/Department/Team/' employees.txt
```

# 🗁 Replace Multiple Patterns

You can perform multiple substitutions in one command.

**Example:**

```bash
sed \
  -e 's/IT/Engineering/g' \
  -e 's/HR/Human Resources/g' \
  -e 's/Finance/Accounting/g' \
  employees.txt
```

You can also separate commands using semicolons:

```bash
sed 's/IT/Engineering/g; s/HR/Human Resources/g' employees.txt
```

Each substitution operates on the pattern space after the preceding command.

# 🗁 Substitute Using a Script File

For repeated transformations, store commands in a `.sed` file.

Create a script:

```bash
cat > replace.sed <<'EOF'
s/IT/Engineering/g
s/HR/Human Resources/g
s/Finance/Accounting/g
EOF
```

Execute it:

```bash
sed -f replace.sed employees.txt
```

This makes complex transformations easier to maintain and reuse.

# 🗁 In-Place Substitution

By default, `sed` writes modified content to standard output.

Use `-i` to modify the original file directly with GNU `sed`.

**Example:**

```bash
sed -i 's/IT/Engineering/g' employees.txt
```

The original file is modified.

**Create a backup before editing:**

```bash
sed -i.bak 's/IT/Engineering/g' employees.txt
```

This creates:

```text
employees.txt
employees.txt.bak
```

The backup contains the original file.

**Inspect the modified file:**

```bash
cat employees.txt
```

**Restore the original file if necessary:**

```bash
cp employees.txt.bak employees.txt
```

On macOS/BSD `sed`, in-place editing uses different syntax:

```bash
sed -i '' 's/IT/Engineering/g' employees.txt
```

With a backup extension:

```bash
sed -i '.bak' 's/IT/Engineering/g' employees.txt
```

# 🗁 Substitute Text in Multiple Files

You can process multiple files in a single invocation.

**Display transformed output:**

```bash
sed 's/localhost/127.0.0.1/g' config1.txt config2.txt
```

**Modify multiple files in place with GNU sed:**

```bash
sed -i.bak 's/localhost/127.0.0.1/g' config1.txt config2.txt
```

This creates a `.bak` backup for each modified file.

For recursive editing, use `find` to select the files.

**Example:**

```bash
find ./config -type f -name "*.conf" -print0 |
xargs -0 -r sed -i.bak 's/localhost/127.0.0.1/g'
```

This processes matching configuration files while safely handling filenames containing spaces or newlines.

# 🗁 Replace Special Characters

Some characters have special meanings in regular expressions or replacement strings.

**Replace a literal dot:**

```bash
echo "example.com" |
sed 's/\./[DOT]/g'
```

Output:

```text
example[DOT]com
```

**Replace a literal asterisk:**

```bash
echo "a*b*c" |
sed 's/\*/X/g'
```

Output:

```text
aXbXc
```

**Replace backslashes:**

```bash
echo 'C:\Users\Admin' |
sed 's|\\|/|g'
```

Output:

```text
C:/Users/Admin
```

The escaping rules differ between the search expression, replacement string, and shell. Test complex expressions on sample input first.

# 🗁 Replacement Backreferences

Backreferences allow captured text to be reused in replacement strings.

**Example:**

```bash
echo "Name: Rahim" |
sed -E 's/Name: (.*)/Employee: \1/'
```

Output:

```text
Employee: Rahim
```

**Swap two comma-separated values:**

```bash
echo "Rahim,Karim" |
sed -E 's/([^,]+),([^,]+)/\2,\1/'
```

Output:

```text
Karim,Rahim
```

**Wrap a word in brackets:**

```bash
echo "Linux" |
sed -E 's/([[:alpha:]]+)/[\1]/'
```

Output:

```text
[Linux]
```

# 🗁 Practical Configuration File Examples

**Change a port number:**

```bash
sed 's/^PORT=3000$/PORT=8080/' .env
```

**Change a database host:**

```bash
sed 's/^DB_HOST=localhost$/DB_HOST=127.0.0.1/' .env
```

**Update an Nginx server name:**

```bash
sed 's/server_name example.com;/server_name app.example.com;/' nginx.conf
```

**Replace a Docker image tag:**

```bash
sed 's|image: nginx:latest|image: nginx:stable|g' deployment.yaml
```

These examples perform literal text transformations. They do not validate the configuration syntax or guarantee that the resulting configuration is operational.

# 🗁 Substitution Flags Reference

| Flag | Description |
|---|---|
| `g` | Replace all matching occurrences on each line |
| `NUMBER` | Replace a specific occurrence |
| `p` | Print the line if substitution succeeds |
| `I` | Perform case-insensitive matching in GNU sed |
| `i` | Alternative case-insensitive flag in some GNU sed contexts |
| `w FILE` | Write successfully substituted lines to a file |

**Example using `w`:**

```bash
echo -e "Linux\nWindows\nLinux" |
sed 's/Linux/Ubuntu/w changed.txt'
```

The modified lines are printed to standard output and written to `changed.txt`.

# 🗁 Troubleshooting

**Only the first occurrence is replaced**

Add the `g` flag:

```bash
sed 's/old/new/g' file.txt
```

**The dot matches unexpected characters**

Escape the dot when you want a literal period:

```bash
sed 's/example\.com/example\.net/' file.txt
```

**The replacement affects unintended lines**

Use an address to restrict the substitution:

```bash
sed '/Database/s/localhost/127.0.0.1/' config.txt
```

**The original file is not modified**

Use `-i` when direct file editing is intended:

```bash
sed -i.bak 's/old/new/g' file.txt
```

**The command fails with an unterminated substitution expression**

Check that the delimiter is correctly paired and escaped when necessary.

Correct:

```bash
sed 's/old/new/g' file.txt
```

**A replacement containing slashes is difficult to read**

Choose an alternative delimiter:

```bash
sed 's|/old/path|/new/path|g' file.txt
```

**The command works on Linux but fails on macOS**

Check whether the command relies on GNU-specific options or syntax, particularly `-i`, `I`, and GNU regular-expression extensions.

# 🗁 Best Practices

* Test substitutions without `-i` before modifying important files.
* Use `-i.bak` when a backup is appropriate.
* Use `g` when every occurrence on a line must be replaced.
* Use numeric flags for specific occurrences.
* Use `-E` for readable capturing groups and extended expressions.
* Use alternative delimiters for URLs and file paths.
* Restrict substitutions with addresses when possible.
* Use script files for reusable transformations.
* Avoid applying regular-expression substitutions blindly to structured configuration formats.
* Validate modified configuration files with their native validation tools.
* Protect sensitive files and credentials when performing automated replacements.

# 🗁 Practical Exercises

**Exercise 1:** Replace `Linux` with `Ubuntu` in a text string.

**Exercise 2:** Replace all occurrences of `apple` with `orange`.

**Exercise 3:** Replace only the second occurrence of `test`.

**Exercise 4:** Replace `localhost` with `127.0.0.1` in a configuration file.

**Exercise 5:** Replace text without considering letter case using GNU `sed`.

**Exercise 6:** Convert `John Smith` into `Smith, John` using capturing groups.

**Exercise 7:** Convert a date from `YYYY-MM-DD` to `DD/MM/YYYY`.

**Exercise 8:** Replace text only on lines containing `Database`.

**Exercise 9:** Replace `http://` with `https://` using an alternative delimiter.

**Exercise 10:** Perform a substitution in place while creating a backup.

**Exercise 11:** Replace all occurrences of `ERROR` with `CRITICAL` in multiple log files.

**Exercise 12:** Create a reusable `.sed` script containing three substitutions.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
echo "Linux is powerful" |
sed 's/Linux/Ubuntu/'
```

**Solution 2:**

```bash
echo "apple apple apple" |
sed 's/apple/orange/g'
```

**Solution 3:**

```bash
echo "test test test" |
sed 's/test/changed/2'
```

**Solution 4:**

```bash
sed 's/localhost/127.0.0.1/g' config.txt
```

**Solution 5:**

```bash
echo "Linux linux LINUX" |
sed 's/linux/Ubuntu/Ig'
```

**Solution 6:**

```bash
echo "John Smith" |
sed -E 's/(John) (Smith)/\2, \1/'
```

**Solution 7:**

```bash
echo "2026-12-04" |
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/'
```

**Solution 8:**

```bash
sed '/Database/s/localhost/127.0.0.1/' config.txt
```

**Solution 9:**

```bash
echo "http://example.com" |
sed 's|http://|https://|'
```

**Solution 10:**

```bash
sed -i.bak 's/old/new/g' config.txt
```

**Solution 11:**

```bash
sed -i.bak 's/ERROR/CRITICAL/g' *.log
```

**Solution 12:**

```bash
cat > update.sed <<'EOF'
s/Linux/Ubuntu/g
s/localhost/127.0.0.1/g
s/ERROR/CRITICAL/g
EOF

sed -f update.sed application.txt
```

# 🗁 Substitution Workflow

```mermaid
flowchart TD
    A["Read Input Text"] --> B["Define Search Pattern"]
    B --> C["Define Replacement Text"]
    C --> D["Choose Delimiter"]
    D --> E["Select Substitution Flags"]
    E --> F["Apply Substitution"]
    F --> G{"Substitution Successful?"}
    G -->|Yes| H["Review Modified Output"]
    G -->|No| I["Keep Original Line"]
    I --> J["Continue Processing"]
    H --> K{"Modify Original File?"}
    K -->|Yes| L["Use In-Place Editing"]
    K -->|No| M["Write to Standard Output"]
    L --> J
    M --> J
    J --> N["Finish"]
```

# 🗁 Summary

The `s` command is the primary text-replacement mechanism in `sed`.

Important substitution techniques include:

* Basic text replacement.
* Global replacement using `g`.
* Replacing specific occurrences.
* Case-insensitive matching.
* Capturing groups and backreferences.
* Regular-expression-based replacement.
* Alternative delimiters.
* Address-restricted substitution.
* Multiple substitutions in one script.
* In-place editing with backups.
* Processing multiple files.

The general pattern to remember is:

```bash
sed 's/SEARCH/REPLACEMENT/g' FILE
```

Substitution is one of the most frequently used `sed` operations in Linux administration, software development, and automation.
