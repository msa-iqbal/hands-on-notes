# grep Pattern Searching

Pattern searching is the core functionality of `grep`. It allows you to locate text using literal strings, character sequences, word boundaries, character classes, and regular expressions.

Unlike simple text matching, pattern-based searching can identify multiple variations of a value without requiring every possible string to be specified individually.

For example, instead of searching separately for:

```text
error
ERROR
Error
```

You can use case-insensitive searching:

```bash
grep -i "error" application.log
```

This chapter covers practical pattern-searching techniques and introduces the regular-expression features supported by grep.

# 🗁 Basic Pattern Matching

A pattern is the text or expression that grep searches for.

Syntax:

```bash
grep "PATTERN" FILE
```

Example file:

```text
Linux is an operating system
Docker is a container platform
Kubernetes manages containers
Linux supports automation
```

Search for `Linux`:

```bash
grep "Linux" notes.txt
```

Output:

```text
Linux is an operating system
Linux supports automation
```

The pattern can appear anywhere in a line.

# 🗁 Literal String Matching

A literal string is searched exactly as written, without treating its characters as regular-expression operators.

Use `-F` for fixed-string matching:

```bash
grep -F "Docker Engine" notes.txt
```

Example:

```text
Docker Engine manages containers
Docker Compose defines applications
Docker Engine uses containerd
```

This matches lines containing the exact text `Docker Engine`.

You can search for special characters literally:

```bash
grep -F "price: $50" products.txt
grep -F "https://example.com" urls.txt
grep -F "app.config" files.txt
```

Fixed-string matching is especially useful when searching for URLs, paths, configuration values, and strings containing regular-expression metacharacters.

# 🗁 Case-Insensitive Pattern Matching

By default, grep distinguishes between uppercase and lowercase characters.

```bash
grep "linux" notes.txt
```

This does not match `Linux` or `LINUX`.

Use `-i` to ignore case:

```bash
grep -i "linux" notes.txt
```

Example:

```text
Linux is powerful
LINUX supports multiple distributions
linux is widely used on servers
```

All three lines match.

# 🗁 Matching Complete Words

The `-w` option matches a pattern as a complete word.

Example file:

```text
cat
catalog
concatenate
cat food
```

Search:

```bash
grep -w "cat" animals.txt
```

Output:

```text
cat
cat food
```

The option prevents matches inside larger words.

However, word boundaries are determined by grep's definition of word characters, generally letters, digits, and underscores. Punctuation and whitespace act as word separators.

# 🗁 Matching Complete Lines

The `-x` option requires the entire line to match the pattern.

Example file:

```text
production
production-server
development
staging
```

Command:

```bash
grep -x "production" environments.txt
```

Output:

```text
production
```

This is useful when checking exact configuration values, status labels, and individual entries.

# 🗁 Matching Any Character

In regular expressions, the dot (`.`) matches any single character except a newline.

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
grep "c.t" words.txt
```

Output:

```text
cat
cut
cot
```

The pattern means:

* `c`: Match the character `c`.
* `.`: Match any single character.
* `t`: Match the character `t`.

The line `coat` does not match because there are two characters between `c` and `t`.

To search for a literal period, escape it in a basic regular expression:

```bash
grep "example\.com" domains.txt
```

Alternatively, use fixed-string matching:

```bash
grep -F "example.com" domains.txt
```

# 🗁 Matching Character Classes

Character classes match one character from a specified set.

Syntax:

```text
[characters]
```

Example:

```bash
grep "[abc]at" words.txt
```

This matches:

```text
cat
bat
```

It also matches `aat`, if that sequence exists.

The pattern `[abc]` means that the character can be `a`, `b`, or `c`.

# 🗁 Matching Character Ranges

Character ranges allow you to match a sequence of characters.

Examples:

| Pattern | Meaning |
|---|---|
| `[a-z]` | Lowercase English letters |
| `[A-Z]` | Uppercase English letters |
| `[0-9]` | Digits |
| `[a-zA-Z]` | Uppercase and lowercase English letters |
| `[0-9a-f]` | Digits and lowercase hexadecimal letters |

Example:

```bash
grep "[0-9]" application.log
```

This matches lines containing at least one digit.

Search for lines containing lowercase letters:

```bash
grep "[a-z]" notes.txt
```

Search for lines containing hexadecimal characters:

```bash
grep "[0-9a-fA-F]" values.txt
```

# 🗁 Negated Character Classes

A character class can be inverted using `^` immediately after the opening bracket.

Syntax:

```text
[^characters]
```

Example:

```bash
grep "[^0-9]" values.txt
```

This matches lines containing at least one character that is not a digit.

Another example:

```bash
grep "[^aeiou]" words.txt
```

This matches lines containing at least one character other than the specified lowercase vowels.

Important: A negated character class matches a character, not an entire line. Therefore, a line containing digits and letters can still match `[^0-9]`.

# 🗁 Matching Repeated Characters

Basic regular expressions support repetition using `*`.

The `*` operator matches zero or more occurrences of the preceding character or expression.

Example:

```bash
grep "ab*c" patterns.txt
```

This matches:

```text
ac
abc
abbc
abbbc
```

Explanation:

* `a`: Required character.
* `b*`: Zero or more occurrences of `b`.
* `c`: Required final character.

The `*` operator does not mean one or more characters. It also permits zero occurrences.

# 🗁 Matching Beginning of a Line

The caret (`^`) anchors a pattern to the beginning of a line.

Example:

```bash
grep "^ERROR" application.log
```

This matches:

```text
ERROR Database unavailable
ERROR Connection timeout
```

It does not match:

```text
2026-12-04 ERROR Database unavailable
```

because `ERROR` does not appear at the beginning.

# 🗁 Matching End of a Line

The dollar sign (`$`) anchors a pattern to the end of a line.

Example:

```bash
grep "ERROR$" application.log
```

This matches lines ending with `ERROR`.

Example:

```text
Database connection ERROR
Request processing ERROR
ERROR Database unavailable
```

The first two lines match, while the third does not.

# 🗁 Matching Beginning and End Together

You can combine both anchors to match an entire line.

Example:

```bash
grep "^SUCCESS$" application.log
```

This matches only a line containing exactly:

```text
SUCCESS
```

This is useful for searching exact status values and configuration entries.

# 🗁 Matching Alternative Patterns

Use `-E` to enable extended regular expressions.

The pipe character (`|`) represents alternation in extended regular expressions.

Example:

```bash
grep -E "ERROR|WARNING" application.log
```

This matches lines containing either `ERROR` or `WARNING`.

Another example:

```bash
grep -E "docker|podman|containerd" tools.txt
```

This searches for any of the three alternatives.

For basic regular expressions, alternation requires escaped syntax:

```bash
grep "ERROR\|WARNING" application.log
```

The `-E` form is generally easier to read.

# 🗁 Matching Optional Characters and Repetitions

Extended regular expressions support additional repetition operators.

| Operator | Meaning |
|---|---|
| `?` | Zero or one occurrence |
| `*` | Zero or more occurrences |
| `+` | One or more occurrences |
| `{n}` | Exactly n occurrences |
| `{n,}` | At least n occurrences |
| `{n,m}` | Between n and m occurrences |

Example:

```bash
grep -E "colou?r" words.txt
```

Matches:

```text
color
colour
```

The `u?` portion means that `u` is optional.

Example using `+`:

```bash
grep -E "ab+c" patterns.txt
```

Matches:

```text
abc
abbc
abbbc
```

It does not match `ac` because at least one `b` is required.

Example using an exact repetition count:

```bash
grep -E "[0-9]{4}" values.txt
```

This matches lines containing four consecutive digits.

# 🗁 Matching Multiple Spaces

Whitespace can be handled with character classes or repetition operators.

Match one or more spaces:

```bash
grep -E "Hello +" messages.txt
```

Match one or more spaces or tabs:

```bash
grep -E "Hello[[:space:]]+" messages.txt
```

The POSIX character class `[[:space:]]` includes whitespace characters such as spaces and tabs.

# 🗁 POSIX Character Classes

POSIX character classes provide portable ways to describe common character groups.

They are written inside an outer bracket expression.

| Character Class | Meaning |
|---|---|
| `[[:alpha:]]` | Alphabetic characters |
| `[[:digit:]]` | Digits |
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

Search for lines containing digits:

```bash
grep "[[:digit:]]" application.log
```

Search for alphabetic characters:

```bash
grep "[[:alpha:]]" users.txt
```

Search for alphanumeric identifiers:

```bash
grep "[[:alnum:]]" identifiers.txt
```

Search for lines containing whitespace:

```bash
grep "[[:space:]]" data.txt
```

# 🗁 Searching for IP Address Patterns

A simple IPv4-shaped pattern can identify strings containing four groups of one to three digits separated by periods.

```bash
grep -E '[0-9]{1,3}(\.[0-9]{1,3}){3}' access.log
```

Example matching text:

```text
192.168.1.10
10.0.0.1
172.16.5.25
```

This pattern identifies an IPv4-like structure, but it does not validate whether each octet is within the valid range of 0–255.

For example, `999.999.999.999` can match the pattern even though it is not a valid IPv4 address.

Use a dedicated IP-address parser or validator when strict validation is required.

# 🗁 Searching for Email-Like Patterns

A basic email-shaped pattern can locate likely email addresses:

```bash
grep -E '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}' users.txt
```

Example:

```text
admin@example.com
support@company.org
developer.user@example.net
```

This is a practical search pattern, not a complete implementation of email-address validation.

Email address syntax includes additional rules that are not fully captured by this expression.

# 🗁 Grouping Expressions

Extended regular expressions support parentheses for grouping.

Example:

```bash
grep -E "(docker|podman)-compose" tools.txt
```

This matches:

```text
docker-compose
podman-compose
```

Grouping allows multiple expressions to be treated as a single unit.

Example:

```bash
grep -E "(ab)+c" patterns.txt
```

This matches:

```text
abc
ababc
abababc
```

The group `(ab)` is repeated one or more times before `c`.

# 🗁 Escaping Special Characters

Regular expressions contain special characters that have meaning beyond their literal values.

Common metacharacters include:

```text
. ^ $ * [ ] \ 
```

Extended regular expressions additionally assign special meanings to:

```text
? + { } ( ) |
```

To search for a literal special character, escape it when using the appropriate regular-expression syntax.

Example: Search for a dollar sign.

```bash
grep '\$50' prices.txt
```

Search for a literal opening parenthesis:

```bash
grep -F '(production)' configuration.txt
```

For complicated literal strings, `-F` is often simpler and safer than manually escaping every special character.

# 🗁 Basic and Extended Regular Expressions

grep supports two major regular-expression styles.

**Basic Regular Expressions (BRE):**

```bash
grep "ERROR\|WARNING" application.log
```

**Extended Regular Expressions (ERE):**

```bash
grep -E "ERROR|WARNING" application.log
```

Extended regular expressions provide more convenient syntax for alternation, grouping, and repetition.

| Feature | Basic Regex | Extended Regex |
|---|---|---|
| Alternation | `\|` | `|` |
| Grouping | `\(...\)` | `(...)` |
| One or more | `\+` in GNU grep | `+` |
| Optional | `\?` in GNU grep | `?` |
| Repetition count | `\{n\}` | `{n}` |
| Zero or more | `*` | `*` |

For portable scripts, remember that GNU grep's additional BRE operators are extensions beyond strict POSIX BRE behavior.

# 🗁 Practical Pattern Searching Examples

**Find lines starting with ERROR:**

```bash
grep '^ERROR' application.log
```

**Find lines ending with FAILED:**

```bash
grep 'FAILED$' application.log
```

**Find lines containing either ERROR or WARNING:**

```bash
grep -E 'ERROR|WARNING' application.log
```

**Find lines containing three or more consecutive digits:**

```bash
grep -E '[0-9]{3,}' data.txt
```

**Find lines containing a standalone Linux word:**

```bash
grep -w 'Linux' notes.txt
```

**Find lines containing hexadecimal values:**

```bash
grep -E '0x[0-9a-fA-F]+' application.log
```

**Find lines containing a URL beginning with HTTP or HTTPS:**

```bash
grep -E 'https?://' urls.txt
```

**Find lines containing a configuration assignment:**

```bash
grep -E '^DB_HOST[[:space:]]*=' .env
```

**Find lines containing an optional minus sign followed by digits:**

```bash
grep -E -- '-?[0-9]+' numbers.txt
```

# 🗁 Pattern Search Workflow

A practical pattern-searching workflow can be represented as follows:

```mermaid
flowchart TD
    A["Identify Search Requirement"] --> B{"Literal or Pattern?"}
    B -->|Literal| C["Use grep -F"]
    B -->|Pattern| D{"Need Advanced Regex?"}
    D -->|No| E["Use Basic grep"]
    D -->|Yes| F["Use grep -E"]
    C --> G["Execute Search"]
    E --> G
    F --> G
    G --> H{"Expected Matches?"}
    H -->|Yes| I["Review Matching Lines"]
    H -->|No| J["Check Pattern and Input"]
    J --> G
```

# 🗁 Best Practices

* Prefer `-F` for literal text searches.
* Use `-E` when patterns require alternation, grouping, or convenient repetition.
* Anchor patterns with `^` and `$` when searching specific line positions.
* Use `[[:digit:]]` and other POSIX character classes for readable patterns.
* Quote regular expressions to prevent shell expansion.
* Escape metacharacters when they must be interpreted literally.
* Test complex patterns against representative input.
* Avoid assuming that a matching pattern validates an entire data format.
* Use dedicated parsers for strict validation of IP addresses, email addresses, and structured data.
* Keep patterns readable by using grouping and clear character classes.

# 🗁 Exercises

**Exercise 1: Basic pattern**

Search for `Linux` in `notes.txt`.

**Exercise 2: Case-insensitive search**

Find all capitalization variations of `docker` in `tools.txt`.

**Exercise 3: Whole-word search**

Find the standalone word `server` without matching `serverless`.

**Exercise 4: Character classes**

Find all lines containing at least one digit.

**Exercise 5: Line anchors**

Find lines that begin with `ERROR`.

**Exercise 6: Alternation**

Find lines containing either `ERROR`, `WARNING`, or `CRITICAL`.

**Exercise 7: Repetition**

Find lines containing at least five consecutive digits.

**Exercise 8: Optional characters**

Find both `color` and `colour`.

**Exercise 9: POSIX character classes**

Find lines containing whitespace characters.

**Exercise 10: URL pattern**

Find lines containing URLs that begin with either `http://` or `https://`.

# 🗁 Exercise Solutions

**Solution 1:**

```bash
grep "Linux" notes.txt
```

**Solution 2:**

```bash
grep -i "docker" tools.txt
```

**Solution 3:**

```bash
grep -w "server" services.txt
```

**Solution 4:**

```bash
grep "[[:digit:]]" data.txt
```

**Solution 5:**

```bash
grep "^ERROR" application.log
```

**Solution 6:**

```bash
grep -E "ERROR|WARNING|CRITICAL" application.log
```

**Solution 7:**

```bash
grep -E "[0-9]{5,}" numbers.txt
```

**Solution 8:**

```bash
grep -E "colou?r" words.txt
```

**Solution 9:**

```bash
grep "[[:space:]]" data.txt
```

**Solution 10:**

```bash
grep -E "https?://" urls.txt
```

# 🗁 Summary

Pattern searching makes grep much more powerful than ordinary text matching.

Important concepts include:

* Literal strings and fixed-string searches.
* Case-insensitive matching.
* Whole-word and whole-line matching.
* Character classes and character ranges.
* Negated character classes.
* Beginning and end anchors.
* Repetition and optional characters.
* Alternation and grouping.
* POSIX character classes.
* Basic and extended regular expressions.
* Escaping special characters.

These techniques make it possible to search application logs, source code, configuration files, and structured text efficiently.
