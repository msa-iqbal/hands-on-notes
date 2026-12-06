# Sed

`sed` (Stream Editor) is a command-line text-processing utility used to search, filter, transform, insert, append, and delete text.

Unlike interactive text editors, `sed` processes input as a stream. It reads text line by line, applies specified editing instructions, and writes the resulting output.

It is commonly used for:

* Replacing text in files.
* Removing unwanted lines.
* Extracting specific lines.
* Modifying configuration files.
* Processing log files.
* Automating repetitive text-editing tasks.
* Integrating text transformations into shell scripts and pipelines.

# 🗁 What Is Sed?

`sed` is a non-interactive stream editor available on Linux, Unix-like systems, and other platforms.

A basic `sed` operation follows this process:

1. Read an input line.
2. Apply the specified editing commands.
3. Print the resulting line when automatic printing is enabled.
4. Continue until the input is exhausted.

The original input file remains unchanged unless you explicitly use in-place editing.

# 🗁 Sed Architecture

```mermaid
flowchart TD
    A["Input File or Standard Input"] --> B["Read a Line"]
    B --> C["Store Line in Pattern Space"]
    C --> D["Apply Sed Commands"]
    D --> E{"Automatic Printing Enabled?"}
    E -->|Yes| F["Print Pattern Space"]
    E -->|No| G["Skip Automatic Printing"]
    F --> H{"More Input?"}
    G --> H
    H -->|Yes| B
    H -->|No| I["Finish"]
```

# 🗁 Installation

Most Linux distributions include `sed` by default.

Check whether it is installed:

```bash
sed --version
```

Check its executable location:

```bash
command -v sed
```

**Ubuntu and Debian:**

```bash
sudo apt update
sudo apt install sed
```

**Fedora:**

```bash
sudo dnf install sed
```

**Arch Linux:**

```bash
sudo pacman -S sed
```

# 🗁 Sed Syntax

The general syntax is:

```bash
sed [OPTIONS] 'SCRIPT' INPUT_FILE
```

Multiple input files can also be supplied:

```bash
sed [OPTIONS] 'SCRIPT' FILE1 FILE2
```

You can process standard input through a pipe:

```bash
COMMAND | sed 'SCRIPT'
```

# 🗁 Important Sed Options

| Option | Description |
|---|---|
| `-n` | Disable automatic printing |
| `-e` | Specify a script containing editing commands |
| `-f` | Read editing commands from a script file |
| `-i` | Edit files in place |
| `-E` | Enable extended regular expressions |
| `-r` | Enable extended regular expressions in GNU sed |
| `-s` | Process input files separately |
| `-u` | Use unbuffered output where supported |
| `--version` | Display version information |

# 🗁 Pattern Space and Hold Space

Understanding the two main internal storage areas makes advanced `sed` operations easier.

**Pattern Space**

Pattern space is the primary working buffer. `sed` reads an input line into this space and applies editing commands to it.

**Hold Space**

Hold space is a secondary buffer used to temporarily store text across editing operations.

It is particularly useful for advanced operations involving multiple lines.

```mermaid
flowchart TD
    A["Read Input Line"] --> B["Pattern Space"]
    B --> C["Apply Editing Commands"]
    C <--> D["Hold Space"]
    C --> E["Output"]
```

# 🗁 Basic Sed Examples

Create a sample file:

```bash
cat > sample.txt <<'EOF'
Hello World
Linux is powerful
Sed is a stream editor
Text processing is useful
Hello Linux
EOF
```

Display the file:

```bash
cat sample.txt
```

Print the content using `sed`:

```bash
sed '' sample.txt
```

Suppress automatic printing:

```bash
sed -n '' sample.txt
```

Because no explicit print command is provided, the second command produces no output.

# 🗁 Basic Editing Commands

`sed` supports several editing commands.

| Command | Description |
|---|---|
| `p` | Print selected lines |
| `d` | Delete selected lines |
| `s` | Substitute text |
| `a` | Append text after a selected line |
| `i` | Insert text before a selected line |
| `c` | Replace selected lines |
| `q` | Quit processing |
| `=` | Print the current line number |
| `y` | Transform characters |
| `r` | Read content from a file |
| `w` | Write selected content to a file |

These commands can be applied to all lines or restricted using addresses and patterns.

# 🗁 Common Use Cases

**Replace text in command output:**

```bash
echo "Hello World" | sed 's/World/Linux/'
```

Output:

```text
Hello Linux
```

**Remove blank lines:**

```bash
sed '/^$/d' sample.txt
```

**Display only the first three lines:**

```bash
sed -n '1,3p' sample.txt
```

**Print matching lines:**

```bash
sed -n '/Linux/p' sample.txt
```

**Stop processing after the third line:**

```bash
sed '3q' sample.txt
```

# 🗁 Sed and Grep

Both `sed` and `grep` process text, but their primary purposes differ.

| Feature | grep | sed |
|---|---|---|
| Primary purpose | Search text | Edit and transform text |
| Filtering lines | Yes | Yes |
| Text replacement | No built-in substitution command | Yes |
| Delete selected lines | Filters output using inversion | Uses `d` |
| Insert text | No | Yes |
| Append text | No | Yes |
| Regular expressions | Yes | Yes |
| In-place file editing | No | Yes, with `-i` |

**Example using grep:**

```bash
grep "Linux" sample.txt
```

**Equivalent filtering with sed:**

```bash
sed -n '/Linux/p' sample.txt
```

**Example using sed for replacement:**

```bash
sed 's/Linux/Ubuntu/g' sample.txt
```

# 🗁 Practical Workflow

```mermaid
flowchart TD
    A["Receive Input Text"] --> B["Choose Editing Requirement"]
    B --> C{"What Operation Is Needed?"}
    C -->|Search and Print| D["Use p"]
    C -->|Remove Lines| E["Use d"]
    C -->|Replace Text| F["Use s"]
    C -->|Insert Text| G["Use i"]
    C -->|Append Text| H["Use a"]
    D --> I["Apply Address or Pattern"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["Review Output"]
    J --> K["Save or Pass to Another Command"]
```

# 🗁 Best Practices

* Test editing commands without `-i` before modifying important files.
* Use `-n` with `p` when you want only selected lines.
* Quote `sed` scripts to prevent unintended shell expansion.
* Use `-E` when extended regular expressions make patterns easier to read.
* Create backups when performing in-place modifications.
* Use explicit line addresses when editing specific sections.
* Test complex commands against sample data.
* Use `sed` for stream-oriented transformations and a dedicated parser for structured formats such as JSON and YAML.

# 🗁 Practical Exercises

**Exercise 1:** Display the contents of `sample.txt` using `sed`.

**Exercise 2:** Print only lines containing `Linux`.

**Exercise 3:** Display lines 2 through 4.

**Exercise 4:** Remove blank lines from a file.

**Exercise 5:** Replace `Hello` with `Welcome` in command output.

**Exercise 6:** Display only the first two lines without modifying the source file.

**Exercise 7:** Display the version of `sed` installed on your system.

# 🗁 Summary

`sed` is a versatile stream editor for automated text processing.

Its most important capabilities include:

* Reading and processing text line by line.
* Searching for patterns.
* Printing selected lines.
* Deleting unwanted content.
* Replacing text.
* Inserting and appending content.
* Editing files directly.

The next documents explore these capabilities individually, beginning with printing and selecting text using `sed`.
