# grep Regular Expressions

Regular expressions (regex) are patterns used to describe, locate, and match sequences of characters.

In `grep`, regular expressions allow you to search for more than fixed words or phrases. You can identify patterns such as:

* Lines beginning with a specific word.
* Numbers and alphanumeric identifiers.
* Email-like strings and URLs.
* Repeated characters.
* Optional characters and alternative words.
* Configuration assignments.
* Specific text structures in application logs.

For example:

```bash
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' application.log
```

This searches for lines beginning with a date-like structure such as `2026-12-04`.

# 🗁 What Is a Regular Expression?

A regular expression is a sequence of characters that defines a search pattern.

Consider this text:

```text
ERROR Database connection failed
INFO Application started
ERROR Authentication failed
WARNING Memory usage high
```

A simple search:

```bash
grep "ERROR" application.log
```

A regular-expression search:

```bash
grep -E "^(ERROR|WARNING)" application.log
```

The second command matches lines that begin with either `ERROR` or `WARNING`.

# 🗁 Types of Regular Expressions in grep

grep supports several regular-expression modes.

| Mode | Option | Description |
|---|---|---|
| Basic Regular Expressions | `-G` | Default grep pattern syntax |
| Extended Regular Expressions | `-E` | Provides convenient grouping and alternation |
| Fixed Strings | `-F` | Treats patterns as literal text |
| Perl-Compatible Regular Expressions | `-P` | Provides PCRE syntax in GNU grep builds that support it |

Examples:

```bash
grep "ERROR" application.log
grep -G "ERROR" application.log
grep -E "ERROR|WARNING" application.log
grep -F "app.config" application.log
grep -P "\d+" numbers.txt
```

`-P` is not available in every grep implementation or build. For portable scripts, prefer POSIX basic or extended regular expressions.

# 🗁 Basic Regular Expression Syntax

Basic Regular Expressions (BRE) are the default mode of grep.

Important BRE metacharacters include:

| Character | Meaning |
|---|---|
| `.` | Any single character except newline |
| `^` | Beginning of a line |
| `$` | End of a line |
| `*` | Zero or more occurrences of the preceding expression |
| `[abc]` | Any one character from the specified set |
| `[^abc]` | Any one character outside the specified set |
| `\{n\}` | Exactly n occurrences |
| `\{n,\}` | At least n occurrences |
| `\{n,m\}` | Between n and m occurrences |
| `\(...\)` | Grouping |
| `\|` | Alternation in GNU grep and some other implementations |

Example:

```bash
grep "^ERROR" application.log
```

This matches lines beginning with `ERROR`.

# 🗁 Extended Regular Expression Syntax

Extended Regular Expressions (ERE) are enabled with `-E`.

They provide more convenient syntax for grouping, alternation, and repetition.

| Character | Meaning |
|---|---|
| `.` | Any single character except newline |
| `^` | Beginning of a line |
| `$` | End of a line |
| `*` | Zero or more occurrences |
| `+` | One or more occurrences |
| `?` | Zero or one occurrence |
| `{n}` | Exactly n occurrences |
| `{n,}` | At least n occurrences |
| `{n,m}` | Between n and m occurrences |
| `(abc)` | Grouping |
| `a\|b` | Alternation, written as `a|b` in ERE |
| `[abc]` | Character class |
| `[^abc]` | Negated character class |

Example:

```bash
grep -E "ERROR|WARNING" application.log
```

This matches either `ERROR` or `WARNING`.

# 🗁 The Dot Metacharacter

The dot (`.`) matches any single character except a newline.

Example file:

```text
cat
cut
cot
coat
ct
```

Command:

```bash
grep -E "c.t" words.txt
```

Output:

```text
cat
cut
cot
```

Explanation:

* `c` matches the first character.
* `.` matches exactly one character.
* `t` matches the final character.

To search for a literal dot in BRE or ERE, escape it:

```bash
grep -E "example\.com" domains.txt
```

# 🗁 Beginning and Ending Anchors

Anchors specify the position of a pattern within a line.

**Beginning anchor (`^`):**

```bash
grep -E "^ERROR" application.log
```

Matches lines beginning with `ERROR`.

**Ending anchor (`$`):**

```bash
grep -E "FAILED$" application.log
```

Matches lines ending with `FAILED`.

**Both anchors:**

```bash
grep -E "^SUCCESS$" application.log
```

Matches only lines containing exactly `SUCCESS`.

# 🗁 Character Classes

Character classes match one character from a defined set.

Syntax:

```text
[characters]
```

Examples:

```bash
grep -E "[abc]" words.txt
grep -E "[aeiou]" words.txt
grep -E "[A-Z]" words.txt
```

The expressions match lines containing at least one character from the corresponding set.

# 🗁 Character Ranges

Ranges allow you to specify groups of consecutive characters.

| Expression | Description |
|---|---|
| `[a-z]` | Lowercase English letters |
| `[A-Z]` | Uppercase English letters |
| `[0-9]` | Decimal digits |
| `[a-zA-Z]` | English letters |
| `[0-9a-fA-F]` | Hexadecimal characters |

Examples:

Find lines containing digits:

```bash
grep -E "[0-9]" application.log
```

Find lines containing uppercase letters:

```bash
grep -E "[A-Z]" names.txt
```

Find lines containing hexadecimal characters:

```bash
grep -E "[0-9a-fA-F]" values.txt
```

# 🗁 Negated Character Classes

A negated character class matches a character that is not in the specified set.

Syntax:

```text
[^characters]
```

Example:

```bash
grep -E "[^0-9]" values.txt
```

This selects lines containing at least one non-digit character.

Find lines containing characters other than lowercase vowels:

```bash
grep -E "[^aeiou]" words.txt
```

Remember that this checks for at least one matching character. It does not require the entire line to contain only non-digits or non-vowels.

# 🗁 Repetition Operators

Repetition operators specify how many times an expression may occur.

| Operator | Meaning |
|---|---|
| `*` | Zero or more |
| `+` | One or more |
| `?` | Zero or one |
| `{n}` | Exactly n |
| `{n,}` | At least n |
| `{n,m}` | Between n and m |

These operators are available in ERE using `grep -E`.

Examples:

**Zero or more:**

```bash
grep -E "ab*c" patterns.txt
```

Matches `ac`, `abc`, `abbc`, and `abbbc`.

**One or more:**

```bash
grep -E "ab+c" patterns.txt
```

Matches `abc`, `abbc`, and `abbbc`, but not `ac`.

**Optional character:**

```bash
grep -E "colou?r" words.txt
```

Matches `color` and `colour`.

**Exactly four digits:**

```bash
grep -E "[0-9]{4}" numbers.txt
```

Matches lines containing four consecutive digits.

**Between two and five digits:**

```bash
grep -E "[0-9]{2,5}" numbers.txt
```

Matches lines containing a sequence of two to five consecutive digits. A longer sequence can still contain a matching substring of this length.

# 🗁 Grouping Expressions

Parentheses group multiple characters or expressions into a single unit.

Example:

```bash
grep -E "(ab)+" patterns.txt
```

Matches:

```text
ab
abab
ababab
```

Grouping is useful when applying repetition or alternation to multiple characters.

Another example:

```bash
grep -E "(docker|podman)-compose" tools.txt
```

Matches:

```text
docker-compose
podman-compose
```

# 🗁 Alternation

Alternation allows a pattern to match one expression or another.

In ERE, use `|`.

Example:

```bash
grep -E "ERROR|WARNING|CRITICAL" application.log
```

This matches lines containing any of the three words.

Alternation can also be grouped:

```bash
grep -E "^(INFO|DEBUG|TRACE):" application.log
```

This matches lines beginning with one of the specified log levels followed by a colon.

# 🗁 POSIX Character Classes

POSIX character classes provide portable ways to describe common character categories.

They use the following syntax:

```text
[[:class:]]
```

Common classes:

| Class | Description |
|---|---|
| `[[:alpha:]]` | Alphabetic characters |
| `[[:digit:]]` | Decimal digits |
| `[[:alnum:]]` | Letters and digits |
| `[[:lower:]]` | Lowercase letters |
| `[[:upper:]]` | Uppercase letters |
| `[[:space:]]` | Whitespace characters |
| `[[:blank:]]` | Spaces and tabs |
| `[[:punct:]]` | Punctuation characters |
| `[[:xdigit:]]` | Hexadecimal characters |
| `[[:cntrl:]]` | Control characters |
| `[[:print:]]` | Printable characters |
| `[[:graph:]]` | Printable non-space characters |

Examples:

```bash
grep -E "[[:digit:]]" numbers.txt
grep -E "[[:alpha:]]" names.txt
grep -E "[[:space:]]" data.txt
grep -E "[[:upper:]]" application.log
```

POSIX character classes are useful for writing readable and portable regular expressions.

# 🗁 Word Boundaries

GNU grep provides the `-w` option for whole-word matching.

```bash
grep -w "server" services.txt
```

GNU grep also supports word-boundary operators in its regular-expression syntax:

```bash
grep -E '\<server\>' services.txt
```

These GNU-specific boundary operators are not portable POSIX ERE features.

For portable whole-word searches, use `-w` where supported or construct a pattern using explicit character boundaries appropriate to the expected text.

# 🗁 Backreferences

Backreferences match text previously captured by a grouping expression.

In GNU grep's basic and extended regular-expression modes, backreferences use `\1`, `\2`, and so on.

Example:

```bash
grep -E '([[:alpha:]]+) \1' words.txt
```

This searches for repeated identical alphabetic words separated by one space.

Example matching line:

```text
hello hello
```

The first group captures a word. `\1` requires the same captured text to appear again.

Backreferences are useful for finding repeated words and duplicated patterns.

# 🗁 Escaping Special Characters

Regular expressions use special characters to define matching behavior.

Common metacharacters include:

```text
. ^ $ * [ ] \
```

Extended regular expressions additionally use:

```text
? + { } ( ) |
```

To search for a special character literally, escape it where required.

Examples:

**Find a literal period:**

```bash
grep -E '\.' application.log
```

**Find a literal dollar sign:**

```bash
grep -E '\$50' prices.txt
```

**Find a literal opening parenthesis:**

```bash
grep -E '\(production\)' configuration.txt
```

For literal text searches containing many special characters, consider using `grep -F`.

# 🗁 Whitespace Patterns

Whitespace includes spaces, tabs, and other spacing characters.

Use `[[:space:]]` to match whitespace.

Find lines containing whitespace:

```bash
grep -E '[[:space:]]' data.txt
```

Find lines beginning with optional whitespace followed by `ERROR`:

```bash
grep -E '^[[:space:]]*ERROR' application.log
```

Find configuration assignments with optional whitespace around the equals sign:

```bash
grep -E '^DB_HOST[[:space:]]*=[[:space:]]*' .env
```

# 🗁 Matching Dates

A regular expression can identify date-shaped strings.

For a `YYYY-MM-DD` structure:

```bash
grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' application.log
```

To require the date at the beginning of a line:

```bash
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' application.log
```

This identifies the expected character structure but does not validate calendar correctness.

For example, `2026-19-45` can match the pattern even though it is not a valid calendar date.

# 🗁 Matching IPv4-Like Addresses

A basic IPv4-shaped pattern:

```bash
grep -E '[0-9]{1,3}(\.[0-9]{1,3}){3}' access.log
```

This matches strings containing four groups of one to three digits separated by periods.

Example:

```text
192.168.1.1
10.0.0.25
172.16.5.100
```

The expression checks the general shape, not the valid numeric range of each octet.

Strict validation should be handled by a dedicated IP-address parser or validator.

# 🗁 Matching Email-Like Addresses

A practical pattern for locating common email-address shapes:

```bash
grep -E '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}' users.txt
```

This can identify addresses such as:

```text
admin@example.com
support@company.org
developer.user@example.net
```

It is not a complete email-address validator because email syntax contains additional rules and edge cases.

# 🗁 Matching URLs

A simple expression for finding HTTP and HTTPS URL prefixes:

```bash
grep -E 'https?://' urls.txt
```

Explanation:

* `http` matches the required prefix.
* `s?` makes the `s` optional.
* `://` matches the literal separator.

A more specific search for a URL-like string:

```bash
grep -E 'https?://[^[:space:]]+' urls.txt
```

This matches an HTTP or HTTPS prefix followed by one or more non-whitespace characters.

It is a practical extraction pattern, not a complete URL parser.

# 🗁 Matching Log Levels

Application logs commonly contain severity levels such as:

* DEBUG
* INFO
* WARNING
* ERROR
* CRITICAL

Find all error-related entries:

```bash
grep -E '^(ERROR|CRITICAL):' application.log
```

Find all standard log levels:

```bash
grep -E '^(DEBUG|INFO|WARNING|ERROR|CRITICAL):' application.log
```

If timestamps appear before the log level:

```bash
grep -E ' (DEBUG|INFO|WARNING|ERROR|CRITICAL):' application.log
```

Adjust the pattern to match the actual logging format.

# 🗁 Greedy and Non-Greedy Matching

Traditional POSIX BRE and ERE do not provide Perl-style lazy quantifiers.

For example, `.*` matches as much text as possible while still allowing the overall expression to match.

Consider:

```text
<name>John</name> <name>David</name>
```

Command:

```bash
grep -E '<name>.*</name>' data.txt
```

The expression may match from the first `<name>` through the last `</name>` on the line.

GNU grep with PCRE support offers lazy matching:

```bash
grep -P '<name>.*?</name>' data.txt
```

The `.*?` expression matches as little text as possible while allowing the rest of the pattern to match.

PCRE support is implementation-dependent. For structured formats such as XML or HTML, use a proper parser rather than relying on regular expressions for general document processing.

# 🗁 Lookahead and Lookbehind

Lookaround assertions are advanced PCRE features and are not part of POSIX BRE or ERE.

GNU grep builds supporting `-P` can use them.

**Positive lookahead:**

```bash
grep -P 'ERROR(?=.*database)' application.log
```

This selects lines containing `ERROR` when `database` appears later on the same line.

**Negative lookahead:**

```bash
grep -P 'ERROR(?!.*timeout)' application.log
```

This selects lines containing `ERROR` when `timeout` does not appear after the matched position.

**Positive lookbehind:**

```bash
grep -P '(?<=HTTP/)[0-9.]+' access.log
```

This extracts version-like text immediately following `HTTP/`.

Lookaround features are useful for advanced searches but should be avoided in portable shell scripts unless the target environment is known to support PCRE.

# 🗁 Multiline Matching

Standard grep processes input line by line. Ordinary matching patterns do not span multiple lines.

GNU grep provides `-z`, which treats NUL characters as record separators instead of newlines. When the input contains no NUL characters, this can cause the entire input to be treated as one record.

Example:

```bash
grep -zP 'BEGIN.*?END' document.txt
```

This can match text spanning newline characters when PCRE mode and the pattern are supported by the installed GNU grep version.

However, this approach has limitations, including memory consumption for large files.

For general multiline text processing, use tools designed for structured or multiline data, such as `awk`, `perl`, or a dedicated parser.

# 🗁 Basic Regex Versus Extended Regex

The following table summarizes the main syntax differences.

| Feature | BRE | ERE |
|---|---|---|
| Alternation | `\|` | `|` |
| Grouping | `\(...\)` | `(...)` |
| One or more | `\+` in GNU grep | `+` |
| Optional | `\?` in GNU grep | `?` |
| Repetition count | `\{n\}` | `{n}` |
| Zero or more | `*` | `*` |
| Beginning anchor | `^` | `^` |
| Ending anchor | `$` | `$` |
| Character class | `[abc]` | `[abc]` |

Example using BRE:

```bash
grep 'ERROR\|WARNING' application.log
```

Example using ERE:

```bash
grep -E 'ERROR|WARNING' application.log
```

ERE is generally easier to read when patterns become more complex.

# 🗁 Practical Regular Expression Examples

**Find lines beginning with a timestamp:**

```bash
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' application.log
```

**Find lines containing hexadecimal identifiers:**

```bash
grep -Ei '0x[0-9a-f]+' application.log
```

**Find configuration entries beginning with `DB_`:**

```bash
grep -E '^DB_[A-Z_]+=' .env
```

**Find lines containing an HTTP status code:**

```bash
grep -E 'HTTP/[0-9.]+[[:space:]]+[1-5][0-9]{2}' access.log
```

**Find lines containing a standalone number:**

```bash
grep -E '(^|[^[:alnum:]_])[0-9]+([^[:alnum:]_]|$)' data.txt
```

**Find repeated consecutive characters:**

```bash
grep -E '(.)\1' words.txt
```

**Find lines ending with a file extension:**

```bash
grep -E '\.(txt|log|conf)$' files.txt
```

**Find lines containing an optional minus sign followed by digits:**

```bash
grep -E -- '-?[0-9]+' values.txt
```

# 🗁 Regular Expression Search Workflow

```mermaid
flowchart TD
    A["Define Search Requirement"] --> B{"Literal or Pattern?"}
    B -->|Literal| C["Use Fixed String: grep -F"]
    B -->|Pattern| D{"Which Regex Syntax?"}
    D -->|Basic| E["Use grep -G"]
    D -->|Extended| F["Use grep -E"]
    D -->|Perl-Compatible| G["Use grep -P if supported"]
    C --> H["Test Against Sample Data"]
    E --> H
    F --> H
    G --> H
    H --> I{"Matches Expected Data?"}
    I -->|Yes| J["Use in Search Workflow"]
    I -->|No| K["Refine Expression"]
    K --> H
```

# 🗁 Common Mistakes

| Mistake | Explanation | Correct Approach |
|---|---|---|
| Forgetting `-E` | ERE operators may not behave as expected in BRE | Use `grep -E` |
| Treating `.` as a literal period | Dot matches any single character | Escape it or use `-F` |
| Forgetting anchors | Pattern may match anywhere in the line | Use `^` and `$` |
| Using `*` for one or more | `*` permits zero occurrences | Use `+` in ERE |
| Assuming a regex validates an IP address | A shape match does not enforce valid octet ranges | Use an IP parser |
| Assuming grep supports all PCRE features | PCRE support is implementation-dependent | Check `grep -P` availability |
| Expecting ordinary grep to match across lines | Normal grep processes records line by line | Use an appropriate multiline tool |
| Forgetting shell quoting | Shell expansion can change patterns | Quote patterns |

# 🗁 Best Practices

* Use `grep -E` for complex portable regular expressions.
* Use `grep -F` when regular-expression interpretation is unnecessary.
* Use anchors to restrict where matches occur.
* Prefer POSIX character classes for portable character matching.
* Escape special characters when searching for them literally.
* Group related expressions to improve readability.
* Test expressions against both matching and nonmatching examples.
* Avoid treating shape-matching expressions as complete validators.
* Use PCRE features only when the environment supports them.
* Use specialized parsers for structured data and complex multiline formats.

# 🗁 Exercises

**Exercise 1: Beginning anchor**

Find lines beginning with `ERROR`.

**Exercise 2: Ending anchor**

Find lines ending with `FAILED`.

**Exercise 3: Character ranges**

Find lines containing at least one digit.

**Exercise 4: Repetition**

Find lines containing at least four consecutive digits.

**Exercise 5: Alternation**

Find lines containing `ERROR`, `WARNING`, or `CRITICAL`.

**Exercise 6: Optional characters**

Find both `color` and `colour`.

**Exercise 7: Grouping**

Find occurrences of `docker-compose` and `podman-compose`.

**Exercise 8: POSIX character classes**

Find lines containing whitespace.

**Exercise 9: Date pattern**

Find lines beginning with a `YYYY-MM-DD` date-like structure.

**Exercise 10: Repeated words**

Find lines containing two identical consecutive alphabetic words separated by one space.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
grep -E '^ERROR' application.log
```

**Solution 2:**

```bash
grep -E 'FAILED$' application.log
```

**Solution 3:**

```bash
grep -E '[0-9]' data.txt
```

**Solution 4:**

```bash
grep -E '[0-9]{4,}' numbers.txt
```

**Solution 5:**

```bash
grep -E 'ERROR|WARNING|CRITICAL' application.log
```

**Solution 6:**

```bash
grep -E 'colou?r' words.txt
```

**Solution 7:**

```bash
grep -E '(docker|podman)-compose' tools.txt
```

**Solution 8:**

```bash
grep -E '[[:space:]]' data.txt
```

**Solution 9:**

```bash
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' application.log
```

**Solution 10:**

```bash
grep -E '([[:alpha:]]+) \1' words.txt
```

# 🗁 Summary

Regular expressions make grep a powerful pattern-searching tool.

Important concepts include:

* Basic and extended regular expressions.
* Character classes and ranges.
* Anchors and boundaries.
* Repetition operators.
* Grouping and alternation.
* POSIX character classes.
* Backreferences.
* Escaping special characters.
* Practical patterns for dates, IP-like addresses, emails, and URLs.
* Advanced PCRE features and their limitations.

A strong understanding of regular expressions makes searching application logs, source code, configuration files, and text datasets considerably more efficient.
