# Text File Extensions

Text files store information as sequences of characters. They are among the most widely used file types in software development, system administration, data processing, documentation, and everyday computing.

Text files can contain plain text, structured data, source code, logs, configuration settings, or markup languages.

Common text file extensions include:

* `.txt`
* `.md`
* `.markdown`
* `.log`
* `.csv`
* `.tsv`
* `.xml`
* `.html`
* `.css`
* `.json`
* `.yaml`
* `.yml`
* `.toml`
* `.ini`
* `.conf`
* `.properties`
* `.env`

Not every file with a text-related extension contains plain, unstructured text. Some use specific syntax, encoding rules, or application conventions.

# 🗁 Plain Text Files

Plain text files contain readable characters without rich-text formatting such as font styles, colors, or embedded document layouts.

| Extension | Description | Common Usage |
|---|---|---|
| `.txt` | Plain text file | Notes, documentation, and general text |
| `.text` | Alternative plain text extension | Text documents |
| `.log` | Log file | Application and system logs |
| `.out` | Output file, often textual | Command and program output |
| `.err` | Error output file | Error messages and diagnostics |
| `.readme` | Informational text file | Project descriptions and instructions |
| `.nfo` | Information file, often plain text | Software and release information |

Example: `notes.txt`

```text
Project Notes

- Complete the API implementation.
- Review database indexes.
- Update the deployment documentation.
```

# 🗁 Markdown Files

Markdown is a lightweight markup language used to format text with a simple syntax.

| Extension | Description | Common Usage |
|---|---|---|
| `.md` | Markdown document | Documentation and README files |
| `.markdown` | Alternative Markdown extension | Markdown documents |
| `.mdown` | Markdown document | Documentation |
| `.mkd` | Markdown document | Markdown content |
| `.mdx` | Markdown with JSX support | Component-based documentation and web content |

Example: `README.md`

```markdown
# Project Name

A sample software project.

## Features

- User authentication
- REST API
- Database integration

## Installation

```bash
npm install
```

```

Markdown extensions are not always interchangeable. For example, MDX supports embedded JSX in environments configured for MDX, while ordinary Markdown processors may not support that syntax.

# 🗁 CSV and Tabular Text Files

These extensions represent text-based tabular data.

| Extension | Full Form | Description |
|---|---|---|
| `.csv` | Comma-Separated Values | Stores tabular data separated by delimiters, commonly commas |
| `.tsv` | Tab-Separated Values | Stores tabular data separated by tabs |
| `.psv` | Pipe-Separated Values | Uses pipe characters as field separators |
| `.ssv` | Space-Separated Values | Uses spaces as field separators |

Example: `employees.csv`

```csv
id,name,department,salary
101,John,IT,50000
102,Alice,HR,45000
103,David,Finance,55000
```

Example: `employees.tsv`

```text
id name department salary
101 John IT 50000
102 Alice HR 45000
103 David Finance 55000
```

CSV files do not have a universal delimiter, encoding, or quoting convention for every application. Some use semicolons or other delimiters, depending on regional settings and application requirements.

# 🗁 Structured Text Files

Structured text formats represent data using defined syntax and conventions.

| Extension | Format | Common Usage |
|---|---|---|
| `.json` | JavaScript Object Notation | APIs, application data, and configuration |
| `.jsonl` | JSON Lines | One JSON value per line |
| `.ndjson` | Newline Delimited JSON | Streaming and data processing |
| `.xml` | Extensible Markup Language | Structured documents and data exchange |
| `.yaml` | YAML Ain't Markup Language | Configuration and automation |
| `.yml` | YAML | Alternative YAML extension |
| `.toml` | Tom's Obvious Minimal Language | Application configuration |
| `.ini` | Initialization file | Application settings |
| `.properties` | Properties file | Java and application configuration |

Example: `config.json`

```json
{
  "application": "example",
  "environment": "development",
  "port": 3000,
  "debug": true
}
```

Example: `config.yaml`

```yaml
application: example
environment: development
port: 3000
debug: true
```

Example: `config.toml`

```toml
[application]
name = "example"
environment = "development"

[server]
port = 3000
debug = true
```

# 🗁 Web and Markup Text Files

These file extensions are commonly used in web development.

| Extension | Description | Common Usage |
|---|---|---|
| `.html` | HyperText Markup Language | Web page structure |
| `.htm` | Alternative HTML extension | Web documents |
| `.css` | Cascading Style Sheets | Web page styling |
| `.scss` | Sass syntax | CSS preprocessing |
| `.sass` | Indented Sass syntax | CSS preprocessing |
| `.less` | Less stylesheet language | CSS preprocessing |
| `.xml` | Extensible Markup Language | Structured markup |
| `.svg` | Scalable Vector Graphics | Vector images represented using XML-based markup |

Example: `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Example Website</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>Welcome to the website.</p>
</body>
</html>
```

Although HTML and SVG use markup syntax, they are text-based formats. Their extensions are associated with specific document and image formats.

# 🗁 Environment and Configuration Text Files

These files store settings used by operating systems, applications, development tools, and deployment environments.

| Extension | Description | Common Usage |
|---|---|---|
| `.env` | Environment variable file | Application environment settings |
| `.conf` | Configuration file | System and application configuration |
| `.config` | Configuration file | Application settings |
| `.cfg` | Configuration file | Software configuration |
| `.ini` | Initialization file | Section-based settings |
| `.properties` | Key-value properties file | Java applications |
| `.service` | Systemd unit file | Linux service configuration |
| `.desktop` | Desktop entry file | Linux application launchers |
| `.editorconfig` | Editor configuration | Consistent coding styles |
| `.gitignore` | Git ignore rules | Excluding files from version control |
| `.gitattributes` | Git attributes | File handling and repository settings |
| `.npmrc` | npm configuration | Node.js package manager settings |
| `.nvmrc` | Node.js version configuration | Project-specific Node.js version |
| `.prettierrc` | Prettier configuration | Code formatting settings |
| `.eslintrc` | ESLint configuration | JavaScript and TypeScript linting |

Some configuration filenames do not have an extension. Examples include:

* `Dockerfile`
* `Makefile`
* `Jenkinsfile`
* `Procfile`
* `.gitignore`
* `.editorconfig`

These are valid and commonly used configuration or automation files even though they do not follow the conventional filename-plus-extension pattern.

# 🗁 Programming and Script Text Files

Source code and scripts are also stored as text files, although they are covered in more detail in the source-code reference.

| Extension | Language or Format | Common Usage |
|---|---|---|
| `.sh` | Shell script | Linux and Unix automation |
| `.bash` | Bash script | Bash automation |
| `.zsh` | Zsh script | Zsh automation |
| `.ps1` | PowerShell script | Windows and cross-platform administration |
| `.bat` | Batch script | Windows command automation |
| `.cmd` | Windows command script | Windows automation |
| `.py` | Python | Application development and scripting |
| `.js` | JavaScript | Web and server-side development |
| `.ts` | TypeScript | Typed JavaScript development |
| `.sql` | SQL | Database queries and scripts |
| `.pl` | Perl | Scripting and text processing |
| `.rb` | Ruby | Application development |
| `.php` | PHP | Server-side web development |

# 🗁 Text File Encodings

Text files require a character encoding to represent characters as bytes.

Common encodings include:

| Encoding | Description |
|---|---|
| UTF-8 | Unicode encoding using one to four bytes per code point |
| UTF-16 | Unicode encoding using one or two 16-bit code units per code point |
| UTF-32 | Unicode encoding using 32-bit code units |
| ASCII | Character encoding representing basic English characters |
| ISO-8859-1 | Western European single-byte encoding |
| Windows-1252 | Windows code page commonly used for Western European text |

UTF-8 is widely recommended for modern text files because it supports Unicode and is compatible with ASCII for the basic ASCII character range.

Inspect a file's encoding using suitable tools:

```bash
file -bi example.txt
```

The output may include a MIME type and a charset indication, depending on the file and the detection tool.

Check whether a file contains valid UTF-8 using Python:

```python
from pathlib import Path

content = Path("example.txt").read_bytes()

try:
    content.decode("utf-8")
    print("Valid UTF-8")
except UnicodeDecodeError:
    print("Not valid UTF-8")
```

Encoding detection is not always definitive. Some byte sequences are valid under multiple encodings.

# 🗁 Line Endings

Text files may use different line-ending conventions.

| Operating System or Convention | Line Ending | Representation |
|---|---|---|
| Linux and Unix | Line Feed | LF (`\n`) |
| Windows | Carriage Return + Line Feed | CRLF (`\r\n`) |
| Classic Mac OS | Carriage Return | CR (`\r`) |

Inspect line endings:

```bash
file example.txt
```

Display line-ending characters:

```bash
cat -A example.txt
```

Convert Windows line endings to Unix format:

```bash
dos2unix example.txt
```

Convert Unix line endings to Windows format:

```bash
unix2dos example.txt
```

Line-ending differences can cause unexpected changes in version control and scripting environments.

# 🗁 Working with Text Files in Linux

Create a text file:

```bash
touch notes.txt
```

Write content:

```bash
echo "Hello World" > notes.txt
```

Append content:

```bash
echo "Second line" >> notes.txt
```

Display content:

```bash
cat notes.txt
```

Read content page by page:

```bash
less notes.txt
```

Display the first lines:

```bash
head -n 10 notes.txt
```

Display the last lines:

```bash
tail -n 10 notes.txt
```

Search for a word:

```bash
grep "error" application.log
```

Count lines, words, and bytes:

```bash
wc notes.txt
```

Find text files:

```bash
find . -type f -name "*.txt"
```

# 🗁 Working with Text Files in Windows PowerShell

Create a text file:

```powershell
New-Item -Path "notes.txt" -ItemType File
```

Write content:

```powershell
"Hello World" | Set-Content "notes.txt"
```

Append content:

```powershell
"Second line" | Add-Content "notes.txt"
```

Read content:

```powershell
Get-Content "notes.txt"
```

Search for text:

```powershell
Select-String -Path "application.log" -Pattern "error"
```

Find text files recursively:

```powershell
Get-ChildItem -Path . -Filter "*.txt" -Recurse -File
```

# 🗁 Working with Text Files in Python

Read a text file:

```python
from pathlib import Path

content = Path("notes.txt").read_text(encoding="utf-8")

print(content)
```

Write a text file:

```python
from pathlib import Path

Path("notes.txt").write_text(
    "Hello World\n",
    encoding="utf-8"
)
```

Append content:

```python
from pathlib import Path

with Path("notes.txt").open("a", encoding="utf-8") as file:
    file.write("Second line\n")
```

Read a file line by line:

```python
from pathlib import Path

with Path("notes.txt").open(encoding="utf-8") as file:
    for line in file:
        print(line.rstrip())
```

# 🗁 Text Files in Web Development

Text files are essential to modern web development.

Common examples:

| File | Purpose |
|---|---|
| `index.html` | Web page structure |
| `style.css` | Page styling |
| `app.js` | JavaScript application logic |
| `tsconfig.json` | TypeScript compiler configuration |
| `package.json` | Node.js project metadata and dependencies |
| `package-lock.json` | npm dependency lockfile |
| `pnpm-lock.yaml` | pnpm dependency lockfile |
| `.env` | Environment-specific settings |
| `.gitignore` | Git exclusion rules |
| `README.md` | Project documentation |

Text-based files are particularly useful because they can be:

* Edited with ordinary text editors.
* Compared using version-control systems.
* Reviewed in code repositories.
* Processed by command-line tools.
* Generated automatically by scripts.
* Transferred between different operating systems.

# 🗁 Security Considerations

Text files are not automatically safe simply because their contents are readable.

Important practices:

* Never commit passwords, API keys, or private tokens to version control.
* Protect sensitive environment files such as `.env`.
* Validate untrusted text before using it in SQL queries, shell commands, or HTML output.
* Avoid executing scripts from untrusted sources.
* Check file encodings before processing external data.
* Apply appropriate permissions to configuration and log files.
* Avoid storing sensitive personal information in ordinary logs.
* Use secure parsing libraries for structured formats such as XML and JSON.
* Treat configuration files as potentially sensitive when they contain credentials or infrastructure details.

# 🗁 Choosing the Appropriate Text Extension

| Requirement | Recommended Extension |
|---|---|
| General notes | `.txt` |
| Technical documentation | `.md` |
| Application logs | `.log` |
| Spreadsheet-compatible data exchange | `.csv` |
| Tab-separated data | `.tsv` |
| Structured application data | `.json` |
| Streaming JSON records | `.jsonl` or `.ndjson` |
| XML-based data exchange | `.xml` |
| Human-readable configuration | `.yaml` or `.yml` |
| Application configuration | `.toml`, `.ini`, or `.conf` |
| Environment variables | `.env` |
| Web page structure | `.html` |
| Web page styling | `.css` |

Choose extensions according to the file format and the software that will consume the content.

# 🗁 Best Practices

* Prefer UTF-8 for general-purpose text files.
* Use consistent line endings within a project.
* Choose meaningful filenames.
* Follow the conventions of the target application.
* Use `.md` for Markdown documentation.
* Use `.json`, `.yaml`, or `.toml` for structured configuration when appropriate.
* Avoid mixing unrelated data formats in one file.
* Keep secrets out of source-controlled text files.
* Validate structured text before processing it.
* Use version control for source code and important configuration files.
* Document custom file formats and naming conventions.

# 🗁 Related References

* `02-SOURCE-CODE.md` — Programming language source-code extensions.
* `03-CONFIGURATION-FILES.md` — Configuration and environment file extensions.
* `04-DOCUMENTS.md` — Document and publication formats.
* `06-MIME-TYPES/` — MIME types associated with text formats.
* `19-REFERENCE/01-COMMANDS/` — Useful command-line references.

# 🗁 Official References

* [Unicode – UTF-8 FAQ](https://www.unicode.org/faq/utf_bom.html)
* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 4180 – Common Format and MIME Type for CSV Files](https://www.rfc-editor.org/rfc/rfc4180)
* [RFC 8259 – The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
* [YAML Specification](https://yaml.org/spec/)
* [TOML Specification](https://toml.io/en/)
* [Python – pathlib Documentation](https://docs.python.org/3/library/pathlib.html)
* [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
