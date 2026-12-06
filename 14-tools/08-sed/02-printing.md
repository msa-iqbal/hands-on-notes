# Sed Printing

Printing is one of the fundamental operations in `sed`. It allows you to display the entire input stream, selected lines, matching patterns, and transformed content.

The primary printing command is `p`.

By default, `sed` automatically prints every processed line. The `-n` option disables this behavior, allowing you to print only the lines explicitly selected by your commands.

Printing operations are useful for:

* Displaying specific lines from large files.
* Extracting matching records.
* Inspecting configuration files.
* Filtering application logs.
* Previewing text transformations.
* Building command-line pipelines.

# 🗁 Understanding Automatic Printing

By default, `sed` prints the pattern space after executing its commands for each input line.

Create a sample file:

```bash
cat > sample.txt <<'EOF'
Linux
Ubuntu
Debian
Fedora
Arch Linux
```

Display the file:

```bash
sed '' sample.txt
```

Output:

```text
Linux
Ubuntu
Debian
Fedora
Arch Linux
```

An empty editing script does not modify the input. Automatic printing displays every line.

# 🗁 The Print Command

The `p` command explicitly prints the current pattern space.

**Syntax:**

```bash
sed 'ADDRESS p' FILE
```

Example:

```bash
sed '2p' sample.txt
```

Output:

```text
Linux
Ubuntu
Ubuntu
Debian
Fedora
Arch Linux
```

The second line appears twice because:

1. The explicit `p` command prints the selected line.
2. Automatic printing prints the same line again.

This behavior is important when using `p`.

# 🗁 Suppressing Automatic Printing

Use `-n` to disable automatic printing.

**Syntax:**

```bash
sed -n 'ADDRESS p' FILE
```

Example:

```bash
sed -n '2p' sample.txt
```

Output:

```text
Ubuntu
```

Only the explicitly selected line is printed.

This is the standard approach for extracting specific lines using `sed`.

# 🗁 Printing a Specific Line

Use a numeric address to print a particular line.

**Print the first line:**

```bash
sed -n '1p' sample.txt
```

**Print the third line:**

```bash
sed -n '3p' sample.txt
```

**Print the fifth line:**

```bash
sed -n '5p' sample.txt
```

**Print the last line:**

```bash
sed -n '$p' sample.txt
```

The `$` address represents the last line of the input stream.

# 🗁 Printing a Range of Lines

Use two addresses separated by a comma to select a range.

**Syntax:**

```bash
sed -n 'START,ENDp' FILE
```

**Print lines 2 through 4:**

```bash
sed -n '2,4p' sample.txt
```

Output:

```text
Ubuntu
Debian
Fedora
```

**Print the first three lines:**

```bash
sed -n '1,3p' sample.txt
```

**Print the last two lines:**

```bash
sed -n '4,$p' sample.txt
```

# 🗁 Printing Lines Using Patterns

You can print lines that match a regular expression.

**Print lines containing Linux:**

```bash
sed -n '/Linux/p' sample.txt
```

**Print lines containing Ubuntu:**

```bash
sed -n '/Ubuntu/p' sample.txt
```

**Print lines containing either Ubuntu or Debian:**

```bash
sed -n '/Ubuntu\|Debian/p' sample.txt
```

The last example uses GNU/BRE alternation syntax. For a more readable extended regular expression, use:

```bash
sed -nE '/Ubuntu|Debian/p' sample.txt
```

# 🗁 Case-Insensitive Printing

Use the `I` pattern flag supported by GNU `sed` to match without case sensitivity.

Example:

```bash
sed -n '/linux/Ip' sample.txt
```

This matches `Linux`, `LINUX`, and `linux`.

The `I` flag is a GNU extension and is not portable to every `sed` implementation.

# 🗁 Printing Lines That Do Not Match

Use the `!` address modifier to execute a command on lines that do not match an address.

**Print lines that do not contain Linux:**

```bash
sed -n '/Linux/!p' sample.txt
```

**Print lines that do not contain Ubuntu:**

```bash
sed -n '/Ubuntu/!p' sample.txt
```

**Print all lines except the first line:**

```bash
sed -n '1!p' sample.txt
```

**Print all lines except the last line:**

```bash
sed -n '$!p' sample.txt
```

# 🗁 Printing Matching Lines with Line Numbers

The `=` command prints the current input line number.

Example:

```bash
sed -n '/Linux/=' sample.txt
```

Output:

```text
1
5
```

To print matching line numbers together with their content:

```bash
sed -n '/Linux/{=;p}' sample.txt
```

Output:

```text
1
Linux
5
Arch Linux
```

The commands inside `{}` execute when the pattern matches.

# 🗁 Printing Every Line with Its Line Number

Use `=` with automatic printing:

```bash
sed '=' sample.txt
```

Output:

```text
1
Linux
2
Ubuntu
3
Debian
4
Fedora
5
Arch Linux
```

To suppress automatic printing and explicitly print both the number and the content:

```bash
sed -n '{=;p}' sample.txt
```

This produces the same output structure.

# 🗁 Printing Transformed Content

The `p` command can print content after another editing command modifies pattern space.

Example:

```bash
sed -n 's/Linux/Unix/p' sample.txt
```

Output:

```text
Unix
Arch Unix
```

Explanation:

* `-n`: Disable automatic printing.
* `s/Linux/Unix/`: Replace the matching text.
* `p`: Print only when the substitution succeeds.

This is useful for displaying only lines that were modified.

# 🗁 Printing Multiple Selected Lines

Multiple addresses can be used with separate editing expressions.

Example:

```bash
sed -n \
  -e '1p' \
  -e '3p' \
  -e '5p' \
  sample.txt
```

Output:

```text
Linux
Debian
Arch Linux
```

You can also use semicolons:

```bash
sed -n '1p;3p;5p' sample.txt
```

# 🗁 Printing Lines Between Two Patterns

`sed` supports pattern-based address ranges.

**Syntax:**

```bash
sed -n '/START_PATTERN/,/END_PATTERN/p' FILE
```

Create a sample file:

```bash
cat > services.txt <<'EOF'
Application Configuration
Database: PostgreSQL
Cache: Redis
Web Server: Nginx
End Configuration
Other Information
```

Print the configuration section:

```bash
sed -n '/Application Configuration/,/End Configuration/p' services.txt
```

Output:

```text
Application Configuration
Database: PostgreSQL
Cache: Redis
Web Server: Nginx
End Configuration
```

The range begins when the first pattern matches and ends when the second pattern matches.

# 🗁 Printing Lines After a Matching Pattern

Use a range beginning with a pattern and ending with `$` to print from a matching line through the end of the file.

Example:

```bash
sed -n '/Database:/,$p' services.txt
```

Output:

```text
Database: PostgreSQL
Cache: Redis
Web Server: Nginx
End Configuration
Other Information
```

# 🗁 Printing Lines Before a Matching Pattern

Use a range from the beginning of the file to a matching pattern.

Example:

```bash
sed -n '1,/Cache:/p' services.txt
```

Output:

```text
Application Configuration
Database: PostgreSQL
Cache: Redis
```

# 🗁 Printing Every Nth Line

You can use GNU `sed`'s first-address step syntax to select periodic lines.

**Print every second line, beginning with line 1:**

```bash
sed -n '1~2p' sample.txt
```

Output:

```text
Linux
Debian
Arch Linux
```

**Print every second line, beginning with line 2:**

```bash
sed -n '2~2p' sample.txt
```

Output:

```text
Ubuntu
Fedora
```

**Print every third line, beginning with line 1:**

```bash
sed -n '1~3p' sample.txt
```

Output:

```text
Linux
Fedora
```

The `first~step` address form is a GNU `sed` extension.

# 🗁 Printing Lines Using Extended Regular Expressions

Use `-E` to enable extended regular expressions.

**Print lines containing Ubuntu or Fedora:**

```bash
sed -nE '/Ubuntu|Fedora/p' sample.txt
```

**Print lines beginning with A or D:**

```bash
sed -nE '/^[AD]/p' sample.txt
```

**Print lines ending with Linux:**

```bash
sed -nE '/Linux$/p' sample.txt
```

**Print lines containing only alphabetic characters:**

```bash
sed -nE '/^[[:alpha:]]+$/p' sample.txt
```

# 🗁 Printing from Standard Input

`sed` can read text from standard input.

Example:

```bash
printf 'Apple\nBanana\nOrange\nMango\n' |
sed -n '2p'
```

Output:

```text
Banana
```

Print lines matching a pattern:

```bash
printf 'Apple\nBanana\nOrange\nMango\n' |
sed -n '/a/p'
```

Output:

```text
Banana
Orange
Mango
```

# 🗁 Printing Command Output

`sed` can filter output from other Linux commands.

**Print the first five processes:**

```bash
ps aux | sed -n '1,5p'
```

**Print the first ten directory entries:**

```bash
ls -la | sed -n '1,10p'
```

**Print lines containing a service name:**

```bash
systemctl list-units --type=service |
sed -n '/nginx/p'
```

**Print selected lines from a configuration file:**

```bash
sed -n '/server_name/p' /etc/nginx/nginx.conf
```

# 🗁 Printing with Multiple Files

When multiple files are supplied, `sed` normally processes them as one continuous input stream.

Create two files:

```bash
printf 'First File Line 1\nFirst File Line 2\n' > file1.txt
printf 'Second File Line 1\nSecond File Line 2\n' > file2.txt
```

Print the first three input lines:

```bash
sed -n '1,3p' file1.txt file2.txt
```

Output:

```text
First File Line 1
First File Line 2
Second File Line 1
```

Use `-s` to process each input file separately:

```bash
sed -s -n '1,2p' file1.txt file2.txt
```

This prints the first two lines of each file.

# 🗁 Printing with Conditional Commands

You can group commands inside braces to perform multiple operations on selected lines.

Example:

```bash
sed -n '/Ubuntu/{=;p}' sample.txt
```

This prints the line number followed by the matching line.

Another example:

```bash
sed -n '/Linux/{p;q;}' sample.txt
```

This prints the first matching line and quits processing.

The `q` command is useful when searching large files where processing the remaining input is unnecessary.

# 🗁 Printing and Performance

For large files, avoid unnecessary output.

**Print only matching lines:**

```bash
sed -n '/ERROR/p' large.log
```

**Stop after the first match:**

```bash
sed -n '/ERROR/{p;q;}' large.log
```

**Print only the first 100 lines:**

```bash
sed -n '1,100p' large.log
```

**Print a selected range:**

```bash
sed -n '1000,1100p' large.log
```

Selecting a range controls output, but `sed` may still need to read through earlier lines to reach the requested range.

# 🗁 Practical Examples

**Display the first five lines:**

```bash
sed -n '1,5p' application.log
```

**Display the last five lines:**

```bash
sed -n ':a;N;$!ba;s/.*\n//;p' application.log
```

This example uses a whole-file-oriented technique and may consume substantial memory on large files. For ordinary tailing, use:

```bash
tail -n 5 application.log
```

**Print error messages:**

```bash
sed -n '/ERROR/p' application.log
```

**Print errors with line numbers:**

```bash
sed -n '/ERROR/{=;p}' application.log
```

**Print warning and error messages:**

```bash
sed -nE '/WARNING|ERROR/p' application.log
```

**Print lines between application startup and shutdown markers:**

```bash
sed -n '/Application started/,/Application stopped/p' application.log
```

**Print lines that were modified by substitution:**

```bash
sed -n 's/localhost/127.0.0.1/p' config.txt
```

# 🗁 Troubleshooting

**The same line appears twice**

This usually happens because `p` explicitly prints the line while automatic printing is still enabled.

Use:

```bash
sed -n '2p' sample.txt
```

**No output appears**

Check whether `-n` is enabled and whether the script contains a print command.

```bash
sed -n '2p' sample.txt
```

**The selected line does not exist**

Check the total number of lines:

```bash
wc -l sample.txt
```

**Pattern matching is case-sensitive**

Use GNU `sed`'s `I` pattern flag:

```bash
sed -n '/ubuntu/Ip' sample.txt
```

**The range includes unexpected lines**

Pattern-based ranges include both the starting and ending matching lines. Check whether the start and end patterns are correct.

**Line numbers are separated from their content**

The `=` command prints the line number on a separate line. Use `nl` if you need conventional line-number formatting:

```bash
nl -ba sample.txt
```

# 🗁 Best Practices

* Use `-n` when selecting specific lines.
* Remember that `p` works alongside automatic printing.
* Use numeric addresses for precise line selection.
* Use pattern addresses for content-based filtering.
* Use `-E` for readable extended regular expressions.
* Use `q` to stop after a useful match when appropriate.
* Use `-s` when multiple files must be processed independently.
* Prefer `head` and `tail` for straightforward beginning and ending line extraction.
* Test GNU-specific address syntax before using it on BSD or macOS.
* Avoid whole-file buffering techniques for very large files.

# 🗁 Practical Exercises

**Exercise 1:** Create `sample.txt` with five Linux distribution names.

**Exercise 2:** Display only the first line using `sed`.

**Exercise 3:** Print lines 2 through 4.

**Exercise 4:** Display the last line.

**Exercise 5:** Print only lines containing the word `Linux`.

**Exercise 6:** Display all lines that do not contain `Ubuntu`.

**Exercise 7:** Print matching lines together with their line numbers.

**Exercise 8:** Print lines containing either `Ubuntu` or `Debian` using extended regular expressions.

**Exercise 9:** Print every second line beginning with line 1.

**Exercise 10:** Print the first matching `Linux` line and stop processing.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
cat > sample.txt <<'EOF'
Linux
Ubuntu
Debian
Fedora
Arch Linux
EOF
```

**Solution 2:**

```bash
sed -n '1p' sample.txt
```

**Solution 3:**

```bash
sed -n '2,4p' sample.txt
```

**Solution 4:**

```bash
sed -n '$p' sample.txt
```

**Solution 5:**

```bash
sed -n '/Linux/p' sample.txt
```

**Solution 6:**

```bash
sed -n '/Ubuntu/!p' sample.txt
```

**Solution 7:**

```bash
sed -n '/Linux/{=;p}' sample.txt
```

**Solution 8:**

```bash
sed -nE '/Ubuntu|Debian/p' sample.txt
```

**Solution 9:**

```bash
sed -n '1~2p' sample.txt
```

**Solution 10:**

```bash
sed -n '/Linux/{p;q;}' sample.txt
```

# 🗁 Summary

The `p` command is the foundation of text selection and output control in `sed`.

Important techniques include:

* Printing individual lines using numeric addresses.
* Printing ranges of lines.
* Selecting content using regular expressions.
* Suppressing automatic output with `-n`.
* Displaying line numbers with `=`.
* Printing transformed content.
* Selecting pattern-based ranges.
* Processing multiple files and standard input.

The combination of `-n` and `p` is especially important when extracting specific content from large text files.
