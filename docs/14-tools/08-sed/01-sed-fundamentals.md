# Sed Fundamentals

`sed` (Stream Editor) is a powerful Unix command-line utility designed for processing and transforming text streams.

It allows you to perform text operations without opening an interactive editor. You can search, replace, delete, insert, append, and selectively print text using compact commands.

`sed` is particularly useful for:

* Automating text modifications.
* Processing configuration files.
* Filtering application logs.
* Replacing strings in multiple files.
* Transforming command output.
* Building shell scripts and automation pipelines.

# 🗁 What Is a Stream Editor?

A stream editor processes input sequentially rather than requiring the entire document to be opened in an interactive editing interface.

By default, `sed` reads one line at a time, applies its editing instructions, and prints the resulting pattern space.

For example:

```bash
echo "Hello World" | sed 's/World/Linux/'
```

Output:

```text
Hello Linux
```

The original input remains unchanged. The modified text is written to standard output.

# 🗁 How Sed Works

The basic execution cycle consists of four stages:

1. Read the next input line.
2. Place the line into pattern space.
3. Execute the applicable editing commands.
4. Print the resulting pattern space unless automatic printing is disabled.

This process continues until the input is exhausted or a command terminates processing.

```mermaid
flowchart TD
    A["Start"] --> B["Read Next Input Line"]
    B --> C["Load into Pattern Space"]
    C --> D["Execute Sed Script"]
    D --> E{"Automatic Printing Enabled?"}
    E -->|Yes| F["Print Pattern Space"]
    E -->|No| G["Skip Automatic Printing"]
    F --> H{"More Input Available?"}
    G --> H
    H -->|Yes| B
    H -->|No| I["End"]
```

# 🗁 Sed Command Syntax

General syntax:

```bash
sed [OPTIONS] 'ADDRESS COMMAND' FILE
```

A more general form supports multiple editing instructions:

```bash
sed [OPTIONS] 'SCRIPT' FILE
```

Example:

```bash
sed 's/Linux/Ubuntu/' sample.txt
```

Explanation:

* `sed`: Stream editor.
* `s`: Substitution command.
* `Linux`: Search pattern.
* `Ubuntu`: Replacement text.
* `sample.txt`: Input file.

# 🗁 Installing Sed

Most Linux distributions include GNU `sed` by default.

Check the installed version:

```bash
sed --version
```

Find the executable:

```bash
command -v sed
```

Install on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install sed
```

Install on Fedora:

```bash
sudo dnf install sed
```

Install on Arch Linux:

```bash
sudo pacman -S sed
```

# 🗁 Creating a Practice File

Create a sample text file:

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

Use this file throughout the examples in this document.

# 🗁 Pattern Space

Pattern space is the primary working buffer used by `sed`.

Whenever `sed` reads a line, it places that line into pattern space. Editing commands operate on this buffer.

Example:

```bash
sed 's/IT/Information Technology/' employees.txt
```

The replacement happens in pattern space. The original file remains unchanged.

# 🗁 Hold Space

Hold space is a secondary buffer that can store text temporarily.

It is useful when an operation requires information from multiple input lines.

The following commands interact with hold space:

| Command | Description |
|---|---|
| `h` | Copy pattern space into hold space |
| `H` | Append pattern space to hold space |
| `g` | Copy hold space into pattern space |
| `G` | Append hold space to pattern space |
| `x` | Exchange pattern space and hold space |

Example:

```bash
printf 'First\nSecond\n' |
sed -n '1h; 2{G; p}'
```

Output:

```text
Second
First
```

Explanation:

* `1h`: Store the first line in hold space.
* `2{G; p}`: On the second line, append the stored first line to pattern space and print it.

# 🗁 Addresses in Sed

An address determines which input lines receive a particular command.

Addresses can identify:

* A specific line number.
* A range of line numbers.
* Lines matching a regular expression.
* The last line of input.

**Single line address:**

```bash
sed -n '2p' employees.txt
```

Displays the second line.

**Line range:**

```bash
sed -n '2,4p' employees.txt
```

Displays lines 2 through 4.

**Pattern address:**

```bash
sed -n '/IT/p' employees.txt
```

Displays lines containing `IT`.

**Last line:**

```bash
sed -n '$p' employees.txt
```

Displays the last line.

Addresses are explored in greater detail in the dedicated addressing document.

# 🗁 Sed Editing Commands

`sed` provides commands for modifying text.

| Command | Purpose |
|---|---|
| `p` | Print pattern space |
| `d` | Delete pattern space and start the next cycle |
| `s` | Substitute text |
| `a` | Append text after the selected line |
| `i` | Insert text before the selected line |
| `c` | Replace selected lines |
| `q` | Quit processing |
| `=` | Print the current input line number |
| `y` | Translate characters |
| `h` | Copy pattern space to hold space |
| `H` | Append pattern space to hold space |
| `g` | Copy hold space to pattern space |
| `G` | Append hold space to pattern space |
| `x` | Exchange pattern and hold spaces |

# 🗁 Sed Automatic Printing

By default, `sed` automatically prints the pattern space after processing each input line.

Example:

```bash
sed 's/IT/Engineering/' employees.txt
```

Every processed line is printed, including lines where no substitution occurs.

The `-n` option disables automatic printing:

```bash
sed -n 's/IT/Engineering/p' employees.txt
```

In this example:

* `-n`: Suppresses automatic printing.
* `s/IT/Engineering/`: Performs substitution.
* `p`: Prints the modified pattern space.

Only lines where the substitution command executes are printed.

# 🗁 Multiple Sed Commands

You can execute multiple commands in one `sed` invocation.

Use `-e` to specify multiple editing expressions:

```bash
sed \
  -e 's/IT/Engineering/' \
  -e 's/HR/Human Resources/' \
  employees.txt
```

You can also separate commands with semicolons:

```bash
sed 's/IT/Engineering/; s/HR/Human Resources/' employees.txt
```

Both approaches perform two substitutions.

For more complex transformations, use a separate script file.

# 🗁 Using a Sed Script File

A `sed` script file contains one or more editing commands.

Create a script:

```bash
cat > changes.sed <<'EOF'
s/IT/Engineering/
s/HR/Human Resources/
s/Finance/Accounting/
EOF
```

Execute the script:

```bash
sed -f changes.sed employees.txt
```

This approach makes complex text transformations easier to maintain and reuse.

# 🗁 Reading from Standard Input

`sed` can process data received through standard input.

Example:

```bash
echo "Linux Administration" | sed 's/Linux/Ubuntu/'
```

Output:

```text
Ubuntu Administration
```

Process command output:

```bash
printf 'apple\nbanana\norange\n' |
sed 's/a/A/g'
```

Output:

```text
Apple
bAnAnA
orAnge
```

# 🗁 Using Sed with Pipes

`sed` integrates naturally with other Linux utilities.

**Filter and transform output:**

```bash
ps aux |
grep "nginx" |
sed 's/root/administrator/'
```

**Process file content:**

```bash
cat employees.txt |
sed 's/IT/Engineering/'
```

The `cat` command is unnecessary in this simple example. A more direct approach is:

```bash
sed 's/IT/Engineering/' employees.txt
```

# 🗁 GNU Sed and BSD Sed

There are differences between GNU `sed` and BSD/macOS `sed`.

| Feature | GNU Sed | BSD/macOS Sed |
|---|---|---|
| Extended regex | `-E` supported | `-E` supported |
| In-place editing without backup | `-i` | `-i ''` |
| In-place editing with backup | `-i.bak` | `-i .bak` |
| Version option | `--version` | Not generally supported |
| GNU-specific extensions | Available | Not available |

For portable scripts, test commands on the target operating systems.

# 🗁 Common Sed Options

| Option | Description |
|---|---|
| `-n` | Suppress automatic printing |
| `-e SCRIPT` | Execute a specified editing script |
| `-f FILE` | Read editing commands from a script file |
| `-i` | Edit input files in place |
| `-E` | Use extended regular expressions |
| `-s` | Process input files separately |
| `-u` | Minimize buffering where supported |
| `--version` | Display GNU sed version |

# 🗁 Practical Examples

**Replace a department name:**

```bash
sed 's/IT/Engineering/' employees.txt
```

**Print only IT employees:**

```bash
sed -n '/Department: IT/p' employees.txt
```

**Display the first three employees:**

```bash
sed -n '1,3p' employees.txt
```

**Remove a specific line from output:**

```bash
sed '3d' employees.txt
```

**Print line numbers:**

```bash
sed '=' employees.txt
```

**Stop after the third line:**

```bash
sed '3q' employees.txt
```

# 🗁 Common Mistakes and Troubleshooting

**Using `-n` without a print command**

This suppresses automatic output, so the command may display nothing.

```bash
sed -n '2p' employees.txt
```

**Forgetting the global substitution flag**

By default, `s` replaces only the first occurrence on each line.

```bash
sed 's/IT/Engineering/g' employees.txt
```

**Modifying the original file unintentionally**

Avoid `-i` until you have reviewed the output.

```bash
sed 's/IT/Engineering/' employees.txt
```

**Using platform-specific syntax**

GNU and BSD `sed` have differences, especially for in-place editing. Check the target environment before writing portable scripts.

**Incorrect quotation**

Use single quotes for most `sed` scripts:

```bash
sed 's/old/new/g' file.txt
```

This prevents the shell from expanding many characters inside the script.

# 🗁 Best Practices

* Understand pattern space before learning advanced commands.
* Use `-n` when printing only selected lines.
* Use `-e` for multiple editing instructions.
* Use `-f` for reusable editing scripts.
* Test transformations before using in-place editing.
* Use `-E` for readable extended regular expressions.
* Prefer dedicated parsers for JSON, YAML, XML, and other structured formats.
* Keep complex transformations in version-controlled `.sed` files.
* Account for GNU and BSD differences when writing cross-platform scripts.

# 🗁 Practical Exercises

**Exercise 1:** Create `employees.txt` using the sample data in this document.

**Exercise 2:** Display the file using `sed`.

**Exercise 3:** Print only the second line.

**Exercise 4:** Display lines 2 through 4.

**Exercise 5:** Print only lines containing `IT`.

**Exercise 6:** Replace `Finance` with `Accounting` in command output.

**Exercise 7:** Use two editing commands to replace `IT` with `Engineering` and `HR` with `Human Resources`.

**Exercise 8:** Create a `.sed` script file and execute it against `employees.txt`.

**Exercise 9:** Display the last line of the file.

**Exercise 10:** Print line numbers alongside the original content.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
cat > employees.txt <<'EOF'
ID: 101, Name: Rahim, Department: IT
ID: 102, Name: Karim, Department: HR
ID: 103, Name: Hasan, Department: Finance
ID: 104, Name: Sumaiya, Department: IT
ID: 105, Name: Nabila, Department: Marketing
EOF
```

**Solution 2:**

```bash
sed '' employees.txt
```

**Solution 3:**

```bash
sed -n '2p' employees.txt
```

**Solution 4:**

```bash
sed -n '2,4p' employees.txt
```

**Solution 5:**

```bash
sed -n '/IT/p' employees.txt
```

**Solution 6:**

```bash
sed 's/Finance/Accounting/' employees.txt
```

**Solution 7:**

```bash
sed \
  -e 's/IT/Engineering/' \
  -e 's/HR/Human Resources/' \
  employees.txt
```

**Solution 8:**

```bash
cat > update.sed <<'EOF'
s/IT/Engineering/
s/Finance/Accounting/
EOF

sed -f update.sed employees.txt
```

**Solution 9:**

```bash
sed -n '$p' employees.txt
```

**Solution 10:**

```bash
sed '=' employees.txt
```

# 🗁 Summary

`sed` is a stream-oriented text-processing utility that applies editing commands to input data.

The most important concepts are:

* Stream processing and execution cycles.
* Pattern space and hold space.
* Addresses and editing commands.
* Automatic printing and the `-n` option.
* Multiple editing expressions.
* Script files and standard input.
* GNU and BSD implementation differences.

Understanding these fundamentals provides the foundation for advanced text processing with `sed`.
