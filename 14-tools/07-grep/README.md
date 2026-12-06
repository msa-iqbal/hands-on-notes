# grep

`grep` is a powerful command-line utility used to search text files and input streams for lines matching a specified pattern.

The name `grep` comes from the Unix command:

```text
g/re/p
```

It originally represented a global regular-expression search and print operation.

`grep` is widely used in Linux administration, software development, log analysis, debugging, shell scripting, and DevOps automation.

Common use cases include:

* Searching for specific words or phrases.
* Finding patterns using regular expressions.
* Searching multiple files.
* Searching directories recursively.
* Filtering command output.
* Analyzing application and system logs.
* Finding configuration values.
* Identifying errors and warnings.
* Extracting relevant lines from large text files.

# 🗁 What Is grep?

`grep` reads input line by line, checks each line against a search pattern, and prints matching lines.

Basic syntax:

```bash
grep [OPTIONS] PATTERN [FILE...]
```

| Component | Description |
|---|---|
| `grep` | Search utility |
| `OPTIONS` | Optional search behavior |
| `PATTERN` | Text or regular expression |
| `FILE` | One or more input files |

Example:

```bash
grep "error" application.log
```

This command displays every line containing the word `error`.

# 🗁 Installing grep

Most Linux distributions include grep by default.

Check the installed version:

```bash
grep --version
```

Install on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install grep
```

Install on Fedora:

```bash
sudo dnf install grep
```

Install on Arch Linux:

```bash
sudo pacman -S grep
```

# 🗁 grep Implementations

Several grep implementations are available.

| Implementation | Description |
|---|---|
| `grep` | Standard GNU grep on many Linux systems |
| `egrep` | Historical name for `grep -E` |
| `fgrep` | Historical name for `grep -F` |
| `GNU grep` | Feature-rich implementation commonly used on Linux |
| `BSD grep` | Implementation commonly found on BSD-based systems and macOS |

Modern usage generally prefers:

* `grep -E` instead of `egrep`.
* `grep -F` instead of `fgrep`.

# 🗁 Basic grep Examples

**Search for a word:**

```bash
grep "error" application.log
```

**Search for a phrase:**

```bash
grep "connection failed" application.log
```

**Search in multiple files:**

```bash
grep "error" app.log system.log
```

**Search using a wildcard:**

```bash
grep "error" *.log
```

**Search from standard input:**

```bash
echo "System error detected" | grep "error"
```

**Search command output:**

```bash
ps aux | grep "nginx"
```

**Search a configuration file:**

```bash
grep "Port" /etc/ssh/sshd_config
```

# 🗁 How grep Works

The basic search process can be represented as follows:

```mermaid
flowchart TD
    A["Input File or Stream"] --> B["Read a Line"]
    B --> C["Compare with Search Pattern"]
    C --> D{"Match Found?"}
    D -->|Yes| E["Print Matching Line"]
    D -->|No| F["Skip Line"]
    E --> G{"More Input?"}
    F --> G
    G -->|Yes| B
    G -->|No| H["Finish"]
```

# 🗁 Common grep Options

| Option | Description |
|---|---|
| `-i` | Ignore case |
| `-v` | Display non-matching lines |
| `-n` | Display line numbers |
| `-c` | Count matching lines |
| `-l` | Display filenames containing matches |
| `-L` | Display filenames without matches |
| `-w` | Match whole words |
| `-x` | Match entire lines |
| `-r` | Search directories recursively |
| `-R` | Recursively follow symbolic links |
| `-E` | Use extended regular expressions |
| `-F` | Treat patterns as fixed strings |
| `-P` | Use Perl-compatible regular expressions when supported |
| `-o` | Print only matching portions |
| `-q` | Suppress normal output |
| `-h` | Suppress filenames in output |
| `-H` | Always display filenames |
| `-A` | Display lines after a match |
| `-B` | Display lines before a match |
| `-C` | Display surrounding context |
| `--color` | Highlight matching text |
| `-m` | Stop after a specified number of matches per file |

# 🗁 Exit Status

grep uses exit codes to indicate the search result.

| Exit Code | Meaning |
|---|---|
| `0` | At least one match was found |
| `1` | No match was found |
| `2` | An error occurred |

Example:

```bash
grep "error" application.log
echo $?
```

Use the exit status in shell scripts:

```bash
if grep -q "ERROR" application.log; then
  echo "Errors detected"
else
  echo "No errors found"
fi
```

An exit code of `1` does not necessarily indicate a command failure; it means the search completed without finding a match.

# 🗁 Practical Examples

**Find error messages:**

```bash
grep "ERROR" application.log
```

**Find warnings:**

```bash
grep "WARNING" application.log
```

**Search multiple keywords:**

```bash
grep -E "ERROR|WARNING|CRITICAL" application.log
```

**Search without case sensitivity:**

```bash
grep -i "error" application.log
```

**Display line numbers:**

```bash
grep -n "error" application.log
```

**Count matching lines:**

```bash
grep -c "error" application.log
```

**Display only matching text:**

```bash
grep -o "error" application.log
```

**Find lines that do not match:**

```bash
grep -v "success" application.log
```

# 🗁 grep and Other Linux Commands

grep works particularly well with other command-line utilities.

**Search running processes:**

```bash
ps aux | grep nginx
```

**Search system services:**

```bash
systemctl list-units | grep ssh
```

**Search network interfaces:**

```bash
ip address | grep inet
```

**Search command history:**

```bash
history | grep docker
```

**Search installed packages:**

```bash
dpkg -l | grep nginx
```

**Search environment variables:**

```bash
env | grep PATH
```

**Search recent system logs:**

```bash
journalctl -n 100 | grep -i error
```

# 🗁 Configuration File Examples

**Find SSH port configuration:**

```bash
grep -n "^Port" /etc/ssh/sshd_config
```

**Find enabled configuration directives:**

```bash
grep -nE "^[[:space:]]*[^#[:space:]]" /etc/ssh/sshd_config
```

**Find commented lines:**

```bash
grep -n "^[[:space:]]*#" /etc/ssh/sshd_config
```

**Find empty lines:**

```bash
grep -n '^$' configuration.conf
```

**Find lines containing an IP address-like pattern:**

```bash
grep -E '[0-9]{1,3}(\.[0-9]{1,3}){3}' configuration.conf
```

This pattern identifies IPv4-shaped text, but does not validate that every octet is within the valid range.

# 🗁 Best Practices

* Use `-i` when search case should not matter.
* Use `-n` when line locations are important.
* Use `-r` for directory searches.
* Use `-F` for literal strings containing regular-expression metacharacters.
* Use `-E` for more expressive regular expressions.
* Use `-q` when only the search result status is needed.
* Quote patterns to prevent shell expansion.
* Prefer specific search patterns over overly broad expressions.
* Use `--` before a pattern when it could be interpreted as an option.
* Test regular expressions against representative input before using them in automation.
* Remember that grep searches lines, not complete multi-line structures.

# 🗁 Quick Reference

```bash
grep "text" file.txt
grep -i "text" file.txt
grep -n "text" file.txt
grep -v "text" file.txt
grep -c "text" file.txt
grep -w "word" file.txt
grep -r "text" directory/
grep -E "error|warning" file.txt
grep -F "a.b" file.txt
grep -o "pattern" file.txt
grep -A 3 "error" file.txt
grep -B 3 "error" file.txt
grep -C 3 "error" file.txt
```
