# Sed Regular Expressions

Regular expressions (regex) are patterns used to search, match, and manipulate text.

In `sed`, regular expressions are primarily used to identify which parts of a line should be selected or modified.

They are useful for:

* Searching for specific words and patterns.
* Matching text at the beginning or end of lines.
* Finding numbers, letters, and special characters.
* Validating text formats.
* Extracting or transforming text.
* Replacing multiple patterns.
* Filtering application logs.
* Cleaning configuration files.

`sed` supports two main regular expression modes:

* Basic Regular Expressions (BRE).
* Extended Regular Expressions (ERE).

Understanding both modes is important because their syntax differs.

# 🗁 Basic Regular Expressions (BRE)

BRE is the default regular expression mode in `sed`.

Example:

```bash
echo "Linux Administration" | sed 's/Linux/Ubuntu/'
```

Output:

```text
Ubuntu Administration
```

The expression `Linux` matches the literal text.

In BRE, several characters have special meanings, while other operators require escaping to activate their special behavior.

# 🗁 Extended Regular Expressions (ERE)

Use the `-E` option to enable Extended Regular Expressions.

Example:

```bash
echo "Linux Administration" |
sed -E 's/(Linux|Ubuntu)/Operating System/'
```

Output:

```text
Operating System Administration
```

ERE provides a more readable syntax for:

* Grouping with `(...)`.
* Alternation with `|`.
* One-or-more repetition with `+`.
* Optional matching with `?`.
* Interval expressions with `{}`.

# 🗁 BRE and ERE Comparison

| Operation | BRE | ERE |
|---|---|---|
| Grouping | `\(...\)` | `(...)` |
| Alternation | `\|` (GNU extension) | `|` |
| One or more | `\+` (GNU extension) | `+` |
| Zero or one | `\?` (GNU extension) | `?` |
| Interval | `\{2,4\}` | `{2,4}` |
| Backreference | `\1` | `\1` |

POSIX BRE and ERE share many constructs, but the special treatment of these operators differs. GNU `sed` also provides additional BRE extensions.

# 🗁 Literal Characters

Most ordinary characters match themselves.

Example:

```bash
echo "Hello Linux" | sed -n '/Linux/p'
```

Output:

```text
Hello Linux
```

The pattern `Linux` matches the literal word.

To match a special regex character literally, escape it where necessary.

Example:

```bash
echo "example.com" |
sed 's/\./[DOT]/g'
```

Output:

```text
example[DOT]com
```

The escaped dot `\.` matches a literal period.

# 🗁 The Dot Wildcard

The dot `.` matches any single character except a newline in the normal line-oriented pattern space.

Example:

```bash
printf 'cat\ncot\ncut\n'
```

Match all three lines:

```bash
printf 'cat\ncot\ncut\n' |
sed -n '/c.t/p'
```

Output:

```text
cat
cot
cut
```

The pattern `c.t` matches:

* `cat`
* `cot`
* `cut`

It also matches other three-character sequences beginning with `c` and ending with `t`.

**Match a literal dot:**

```bash
echo "file.txt" |
sed -n '/file\.txt/p'
```

# 🗁 Character Classes

Character classes match one character from a specified set.

**Match lowercase vowels:**

```bash
echo "linux administration" |
sed -E 's/[aeiou]/X/g'
```

Output:

```text
lXnXx XdmXnXstrXtXXn
```

**Match uppercase letters:**

```bash
echo "Linux UBUNTU Debian" |
sed -E 's/[A-Z]/X/g'
```

Output:

```text
Xinux XXXXXX Debian
```

**Match digits:**

```bash
echo "Order12345" |
sed -E 's/[0-9]/X/g'
```

Output:

```text
OrderXXXXX
```

**Match lowercase and uppercase letters:**

```bash
echo "Linux Ubuntu" |
sed -E 's/[A-Za-z]/X/g'
```

Output:

```text
XXXXX XXXXXX
```

# 🗁 Negated Character Classes

A negated character class matches any character not included in the specified set.

Use `^` immediately after the opening bracket.

**Match characters other than digits:**

```bash
echo "User123" |
sed -E 's/[^0-9]/X/g'
```

Output:

```text
XXXXXXX
```

**Remove all characters except digits:**

```bash
echo "Phone: +880-1712-345678" |
sed 's/[^0-9]//g'
```

Output:

```text
8801712345678
```

**Replace everything except letters and spaces:**

```bash
echo "Linux@2026 Administration!" |
sed 's/[^A-Za-z ]//g'
```

Output:

```text
Linux Administration
```

# 🗁 POSIX Character Classes

POSIX character classes provide portable ways to match common character categories.

The general syntax is:

```text
[[:CLASS:]]
```

Common classes:

| Character Class | Description |
|---|---|
| `[[:alnum:]]` | Letters and digits |
| `[[:alpha:]]` | Alphabetic characters |
| `[[:blank:]]` | Space and tab |
| `[[:cntrl:]]` | Control characters |
| `[[:digit:]]` | Decimal digits |
| `[[:graph:]]` | Visible characters excluding spaces |
| `[[:lower:]]` | Lowercase letters |
| `[[:print:]]` | Printable characters including spaces |
| `[[:punct:]]` | Punctuation characters |
| `[[:space:]]` | Whitespace characters |
| `[[:upper:]]` | Uppercase letters |
| `[[:xdigit:]]` | Hexadecimal digits |

**Match digits:**

```bash
echo "Order123" |
sed 's/[[:digit:]]/X/g'
```

Output:

```text
OrderXXX
```

**Match whitespace:**

```bash
printf 'Linux   Ubuntu\nDebian\n'
```

Replace consecutive whitespace with one space:

```bash
printf 'Linux   Ubuntu\nDebian\n' |
sed -E 's/[[:space:]]+/ /g'
```

Output:

```text
Linux Ubuntu
Debian
```

# 🗁 Beginning-of-Line Anchor

The `^` character matches the beginning of a line.

**Match lines beginning with ERROR:**

```bash
printf 'ERROR: Failed\nINFO: Started\nERROR: Timeout\n' |
sed -n '/^ERROR/p'
```

Output:

```text
ERROR: Failed
ERROR: Timeout
```

**Remove leading whitespace:**

```bash
echo "    Linux Administration" |
sed 's/^[[:space:]]*//'
```

Output:

```text
Linux Administration
```

**Add a prefix to every line:**

```bash
sed 's/^/INFO: /' file.txt
```

# 🗁 End-of-Line Anchor

The `$` character matches the end of a line.

**Match lines ending with ERROR:**

```bash
printf 'INFO: Started\nApplication ERROR\nERROR: Failed\n' |
sed -n '/ERROR$/p'
```

Output:

```text
Application ERROR
```

**Remove trailing whitespace:**

```bash
echo "Linux Administration    " |
sed 's/[[:space:]]*$//'
```

**Append a suffix to every line:**

```bash
sed 's/$/ - Completed/' file.txt
```

# 🗁 Match an Entire Line

Combine `^` and `$` to match an entire line.

**Match exactly Linux:**

```bash
printf 'Linux\nLinux Server\nUbuntu\n' |
sed -n '/^Linux$/p'
```

Output:

```text
Linux
```

**Replace an entire line:**

```bash
echo "Linux" |
sed 's/^Linux$/Ubuntu/'
```

Output:

```text
Ubuntu
```

# 🗁 Repetition Operators

Repetition operators control how many times a pattern can occur.

| Operator | Meaning |
|---|---|
| `*` | Zero or more repetitions |
| `+` | One or more repetitions in ERE |
| `?` | Zero or one occurrence in ERE |
| `{n}` | Exactly n repetitions |
| `{n,}` | At least n repetitions |
| `{n,m}` | Between n and m repetitions |

**Zero or more digits:**

```bash
echo "Order123" |
sed 's/[0-9]*/X/'
```

Output:

```text
XOrder123
```

The expression `[0-9]*` can match zero digits at the beginning of the line, so the replacement occurs immediately.

To replace a nonempty digit sequence:

```bash
echo "Order123" |
sed -E 's/[0-9]+/X/'
```

Output:

```text
OrderX
```

**Match exactly three digits:**

```bash
echo "12345" |
sed -E 's/[0-9]{3}/X/'
```

Output:

```text
X45
```

**Match two to four digits:**

```bash
echo "12345" |
sed -E 's/[0-9]{2,4}/X/'
```

Output:

```text
X5
```

# 🗁 Grouping Expressions

Parentheses group multiple regex elements into one expression.

In BRE, use escaped parentheses:

```bash
echo "Linux Linux Linux" |
sed 's/\(Linux \)\{2\}/Ubuntu /'
```

Output:

```text
Ubuntu Linux
```

In ERE, use ordinary parentheses:

```bash
echo "Linux Linux Linux" |
sed -E 's/(Linux ){2}/Ubuntu /'
```

Output:

```text
Ubuntu Linux
```

Grouping is useful for repetition, alternation, and capturing text for later use.

# 🗁 Alternation

Alternation matches one expression or another.

In ERE, use `|`.

**Match Linux or Ubuntu:**

```bash
printf 'Linux\nUbuntu\nDebian\n' |
sed -n -E '/Linux|Ubuntu/p'
```

Output:

```text
Linux
Ubuntu
```

**Replace multiple operating system names:**

```bash
echo "Linux Ubuntu Debian" |
sed -E 's/Linux|Ubuntu/OperatingSystem/g'
```

Output:

```text
OperatingSystem OperatingSystem Debian
```

# 🗁 Optional Matching

The `?` operator in ERE makes the preceding expression optional.

**Match color and colour:**

```bash
printf 'color\ncolour\n' |
sed -n -E '/colou?r/p'
```

Output:

```text
color
colour
```

The `u?` expression allows the letter `u` to appear zero or one time.

# 🗁 Capturing Groups

Capturing groups store matched portions of a regular expression.

In ERE:

```bash
echo "John Smith" |
sed -E 's/(John) (Smith)/\2, \1/'
```

Output:

```text
Smith, John
```

The groups are numbered from left to right:

* `\1`: First captured group.
* `\2`: Second captured group.
* `\3`: Third captured group.

**Rearrange a date:**

```bash
echo "2026-12-04" |
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/'
```

Output:

```text
04/12/2026
```

# 🗁 Non-Capturing Groups

POSIX ERE does not define non-capturing groups such as `(?:...)`.

If you use `sed -E`, ordinary parentheses create capturing groups.

For simple grouping where the captured value is not reused, this is usually acceptable.

Example:

```bash
echo "Linux Linux" |
sed -E 's/(Linux ){2}/Ubuntu /'
```

Output:

```text
Ubuntu
```

# 🗁 Backreferences in Regular Expressions

Backreferences can match the same text captured earlier in the pattern.

**Find repeated words:**

```bash
echo "Linux Linux Ubuntu" |
sed -E 's/\b([[:alpha:]]+) \1\b/[REPEATED]/'
```

Output:

```text
[REPEATED] Ubuntu
```

GNU `sed` supports `\b` as a word-boundary extension.

For a more portable expression, use explicit boundaries:

```bash
echo "Linux Linux Ubuntu" |
sed -E 's/(^|[[:space:]])([[:alpha:]]+) \2($|[[:space:]])/\1[REPEATED]\3/'
```

Output:

```text
[REPEATED] Ubuntu
```

The second expression uses capture groups to preserve the surrounding spaces or line boundaries.

# 🗁 Word Boundaries

GNU `sed` provides special word-boundary expressions.

Common GNU extensions:

| Expression | Meaning |
|---|---|
| `\b` | Word boundary |
| `\<` | Beginning of a word |
| `\>` | End of a word |

**Match Linux as a complete word:**

```bash
echo "Linux LinuxServer ServerLinux" |
sed -n '/\bLinux\b/p'
```

Output:

```text
Linux LinuxServer ServerLinux
```

The expression above may still match the entire line because `sed` addresses select lines containing a match. To replace only the complete word:

```bash
echo "Linux LinuxServer ServerLinux" |
sed 's/\<Linux\>/Ubuntu/g'
```

Output:

```text
Ubuntu LinuxServer ServerLinux
```

These word-boundary expressions are GNU extensions, not portable POSIX syntax.

# 🗁 Escaping Special Characters

Some characters have special meanings in regular expressions.

To match them literally, escape them where necessary.

Examples:

**Literal dot:**

```bash
echo "example.com" |
sed 's/\./[DOT]/g'
```

**Literal asterisk:**

```bash
echo "a*b*c" |
sed 's/\*/X/g'
```

**Literal plus in ERE:**

```bash
echo "C++ Programming" |
sed -E 's/C\+\+/C Plus Plus/'
```

**Literal question mark in ERE:**

```bash
echo "Is this correct?" |
sed -E 's/\?/./'
```

**Literal brackets:**

```bash
echo "[Linux]" |
sed 's/\[Linux\]/Ubuntu/'
```

# 🗁 Match Special Characters Inside Character Classes

Inside a bracket expression, many characters that are special outside the class are treated literally.

Example:

```bash
echo "file[1].txt file(2).txt file3.txt" |
sed -E 's/[][()]//g'
```

Output:

```text
file1.txt file2.txt file3.txt
```

Character classes have their own syntax rules. The closing bracket and hyphen can require special positioning or escaping depending on the intended match.

# 🗁 Match Hexadecimal Values

Use `[[:xdigit:]]` to match hexadecimal digits.

Example:

```bash
echo "Color: #FFAA00" |
sed -E 's/#[[:xdigit:]]{6}/[HEX_COLOR]/'
```

Output:

```text
Color: [HEX_COLOR]
```

# 🗁 Match Email-Like Text

A basic email-like pattern can identify common address structures.

Example:

```bash
echo "Contact: user@example.com" |
sed -E 's/[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]+/[EMAIL]/'
```

Output:

```text
Contact: [EMAIL]
```

This is a practical text-matching pattern, not a complete email-address validator.

# 🗁 Match IPv4-Like Text

A simple pattern can identify four groups of digits separated by periods.

```bash
echo "Server IP: 192.168.1.100" |
sed -E 's/[0-9]{1,3}(\.[0-9]{1,3}){3}/[IP_ADDRESS]/'
```

Output:

```text
Server IP: [IP_ADDRESS]
```

This pattern does not validate the numeric range of each octet. For example, it can also match invalid values such as `999.999.999.999`.

# 🗁 Match Dates

Match a date using the `YYYY-MM-DD` structure:

```bash
echo "Date: 2026-12-04" |
sed -E 's/[0-9]{4}-[0-9]{2}-[0-9]{2}/[DATE]/'
```

Output:

```text
Date: [DATE]
```

This matches the format, not whether the date is valid.

# 🗁 Match Consecutive Spaces

Use `+` with ERE to match one or more spaces.

```bash
echo "Linux     Administration" |
sed -E 's/ +/ /g'
```

Output:

```text
Linux Administration
```

For all POSIX whitespace characters:

```bash
echo "Linux    Administration" |
sed -E 's/[[:space:]]+/ /g'
```

# 🗁 Match Empty and Whitespace-Only Lines

**Match completely empty lines:**

```bash
sed -n '/^$/p' file.txt
```

**Match lines containing only whitespace:**

```bash
sed -n '/^[[:space:]]*$/p' file.txt
```

**Delete both empty and whitespace-only lines:**

```bash
sed '/^[[:space:]]*$/d' file.txt
```

# 🗁 Greedy Matching

Traditional `sed` regular expressions use greedy matching for repetition operators.

A greedy operator attempts to match as much text as possible while still allowing the entire expression to succeed.

Example:

```bash
echo "<b>Linux</b><b>Ubuntu</b>" |
sed 's/<.*>/[TAG]/'
```

Output:

```text
[TAG]
```

The `.*` expression matches from the first `<` through the last `>`.

To match a smaller portion, use a character class that excludes the closing delimiter:

```bash
echo "<b>Linux</b><b>Ubuntu</b>" |
sed 's/<[^>]*>/[TAG]/g'
```

Output:

```text
[TAG]Linux[TAG][TAG]Ubuntu[TAG]
```

The expression `<[^>]*>` matches each opening and closing tag separately.

# 🗁 GNU Sed Case-Insensitive Matching

GNU `sed` supports the `I` modifier for case-insensitive matching.

Example:

```bash
printf 'Linux\nlinux\nLINUX\n' |
sed -n '/linux/Ip'
```

Output:

```text
Linux
linux
LINUX
```

For substitution:

```bash
printf 'Linux\nlinux\nLINUX\n' |
sed 's/linux/Ubuntu/Ig'
```

Output:

```text
Ubuntu
Ubuntu
Ubuntu
```

This modifier is a GNU extension.

# 🗁 GNU Sed Case Conversion

GNU `sed` supports special replacement sequences for changing character case.

| Sequence | Description |
|---|---|
| `\L` | Convert following text to lowercase |
| `\U` | Convert following text to uppercase |
| `\l` | Convert the next character to lowercase |
| `\u` | Convert the next character to uppercase |
| `\E` | End case conversion |

**Convert text to uppercase:**

```bash
echo "linux administration" |
sed 's/.*/\U&/'
```

Output:

```text
LINUX ADMINISTRATION
```

**Convert text to lowercase:**

```bash
echo "LINUX ADMINISTRATION" |
sed 's/.*/\L&/'
```

Output:

```text
linux administration
```

**Capitalize the first character:**

```bash
echo "linux administration" |
sed 's/^./\u&/'
```

Output:

```text
Linux administration
```

These replacement sequences are GNU extensions.

# 🗁 Regular Expressions in Substitution

Regular expressions are commonly used with the substitution command.

**Replace all digits:**

```bash
echo "User12345" |
sed -E 's/[0-9]/X/g'
```

**Replace consecutive digits:**

```bash
echo "User12345" |
sed -E 's/[0-9]+/[NUMBER]/g'
```

**Remove punctuation:**

```bash
echo "Hello, Linux! Welcome." |
sed 's/[[:punct:]]//g'
```

Output:

```text
Hello Linux Welcome
```

**Normalize whitespace:**

```bash
echo "Linux     Administration" |
sed -E 's/[[:space:]]+/ /g'
```

Output:

```text
Linux Administration
```

# 🗁 Regular Expressions in Addressing

Regular expressions can also select entire lines.

**Print lines containing a number:**

```bash
sed -n '/[0-9]/p' file.txt
```

**Delete lines beginning with comments:**

```bash
sed '/^[[:space:]]*#/d' config.txt
```

**Print lines containing an email-like pattern:**

```bash
sed -n -E '/[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]+/p' contacts.txt
```

**Print lines containing ERROR or WARNING:**

```bash
sed -n -E '/ERROR|WARNING/p' application.log
```

# 🗁 Regular Expression Examples for System Administration

**Remove timestamps from log lines:**

```bash
echo "2026-12-04 10:30:00 Application started" |
sed -E 's/^[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2} //'
```

Output:

```text
Application started
```

**Mask IPv4-like addresses:**

```bash
echo "Client connected from 192.168.1.100" |
sed -E 's/[0-9]{1,3}(\.[0-9]{1,3}){3}/[MASKED_IP]/'
```

Output:

```text
Client connected from [MASKED_IP]
```

**Remove leading line numbers:**

```bash
echo "001: Linux\n002: Ubuntu" |
sed -E 's/^[0-9]+:[[:space:]]*//'
```

Output:

```text
Linux
Ubuntu
```

**Extract the username from a simple `username:password` line:**

```bash
echo "admin:secret" |
sed -E 's/^([^:]+):.*/\1/'
```

Output:

```text
admin
```

Do not use this example to expose or log real credentials.

# 🗁 Troubleshooting

**The plus sign does not behave as expected**

In default BRE mode, `+` is generally literal. Use `-E` for ERE:

```bash
sed -E 's/[0-9]+/X/g' file.txt
```

**Parentheses are not grouping**

In BRE, escape parentheses:

```bash
sed 's/\(Linux\)/[\1]/' file.txt
```

In ERE, use ordinary parentheses:

```bash
sed -E 's/(Linux)/[\1]/' file.txt
```

**The dot matches more than expected**

Escape it to match a literal period:

```bash
sed 's/example\.com/example\.net/' file.txt
```

**The expression matches too much text**

Remember that repetition operators are greedy. Replace `.*` with a more specific character class when possible.

Example:

```bash
sed 's/<[^>]*>/[TAG]/g' file.txt
```

**A word-boundary expression fails on macOS**

GNU-specific expressions such as `\b`, `\<`, and `\>` may not be supported identically by other implementations.

**A pattern matches a substring rather than a complete word**

Use suitable boundaries or anchors:

```bash
sed -E 's/(^|[^[:alnum:]_])Linux($|[^[:alnum:]_])/\1Ubuntu\2/g' file.txt
```

**A regular expression matches invalid dates or IP addresses**

Remember that a regex checks text structure, not necessarily semantic validity. Use dedicated validation tools when correctness requires checking actual date or network-address ranges.

# 🗁 Best Practices

* Learn BRE syntax before moving to ERE.
* Use `-E` for readable complex patterns.
* Escape literal regex metacharacters.
* Use POSIX character classes for portable character matching.
* Use `^` and `$` for precise line matching.
* Use capturing groups when matched text needs to be reused.
* Avoid unnecessarily complicated regular expressions.
* Test patterns with representative input.
* Distinguish GNU extensions from portable POSIX syntax.
* Do not assume that a regex validates complex data formats.
* Use specialized parsers for JSON, XML, YAML, and other structured formats.

# 🗁 Practical Exercises

**Exercise 1:** Match all lines containing the word `Linux`.

**Exercise 2:** Match lines beginning with `ERROR`.

**Exercise 3:** Match lines ending with `.log`.

**Exercise 4:** Replace all digits with `X`.

**Exercise 5:** Replace consecutive digits with `[NUMBER]`.

**Exercise 6:** Remove all punctuation characters.

**Exercise 7:** Remove leading and trailing whitespace.

**Exercise 8:** Replace multiple consecutive spaces with one space.

**Exercise 9:** Convert `John Smith` into `Smith, John` using capturing groups.

**Exercise 10:** Convert `YYYY-MM-DD` into `DD/MM/YYYY`.

**Exercise 11:** Match either `ERROR` or `WARNING` using alternation.

**Exercise 12:** Match both `color` and `colour`.

**Exercise 13:** Replace only complete occurrences of `Linux` with `Ubuntu` using GNU word boundaries.

**Exercise 14:** Replace a simple IPv4-like address with `[IP_ADDRESS]`.

**Exercise 15:** Remove all lines containing only whitespace.

**Exercise 16:** Use GNU `sed` to convert an entire line to uppercase.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
sed -n '/Linux/p' file.txt
```

**Solution 2:**

```bash
sed -n '/^ERROR/p' application.log
```

**Solution 3:**

```bash
sed -n '/\.log$/p' files.txt
```

**Solution 4:**

```bash
sed -E 's/[0-9]/X/g' file.txt
```

**Solution 5:**

```bash
sed -E 's/[0-9]+/[NUMBER]/g' file.txt
```

**Solution 6:**

```bash
sed 's/[[:punct:]]//g' file.txt
```

**Solution 7:**

```bash
sed 's/^[[:space:]]*//; s/[[:space:]]*$//' file.txt
```

**Solution 8:**

```bash
sed -E 's/ +/ /g' file.txt
```

**Solution 9:**

```bash
sed -E 's/(John) (Smith)/\2, \1/' names.txt
```

**Solution 10:**

```bash
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/' dates.txt
```

**Solution 11:**

```bash
sed -n -E '/ERROR|WARNING/p' application.log
```

**Solution 12:**

```bash
sed -n -E '/colou?r/p' file.txt
```

**Solution 13:**

```bash
sed 's/\<Linux\>/Ubuntu/g' file.txt
```

**Solution 14:**

```bash
sed -E 's/[0-9]{1,3}(\.[0-9]{1,3}){3}/[IP_ADDRESS]/g' file.txt
```

**Solution 15:**

```bash
sed '/^[[:space:]]*$/d' file.txt
```

**Solution 16:**

```bash
sed 's/.*/\U&/' file.txt
```

# 🗁 Regular Expression Processing Workflow

```mermaid
flowchart TD
    A["Read Input Text"] --> B["Define Matching Requirement"]
    B --> C{"Choose Regex Mode"}
    C -->|Default| D["Basic Regular Expressions"]
    C -->|Extended| E["Extended Regular Expressions"]
    D --> F["Build Pattern"]
    E --> F
    F --> G["Test Pattern Against Input"]
    G --> H{"Expected Match?"}
    H -->|No| I["Adjust Pattern and Escaping"]
    I --> G
    H -->|Yes| J{"Required Operation"}
    J -->|Select Lines| K["Use Regex Address"]
    J -->|Modify Text| L["Use Substitution"]
    K --> M["Review Output"]
    L --> M
    M --> N["Finish"]
```

# 🗁 Summary

Regular expressions provide powerful pattern-matching capabilities in `sed`.

Important concepts include:

* Basic and extended regular expressions.
* Literal characters and wildcard matching.
* Character classes and POSIX character classes.
* Beginning and ending anchors.
* Repetition operators.
* Grouping and alternation.
* Capturing groups and backreferences.
* Word boundaries.
* Escaping special characters.
* Greedy matching.
* GNU-specific regex extensions.

The two most important commands to remember are:

```bash
sed 's/REGEX/REPLACEMENT/g' file.txt
```

```bash
sed -n '/REGEX/p' file.txt
```

Regular expressions make `sed` particularly useful for advanced text processing, log analysis, configuration management, and shell automation.
