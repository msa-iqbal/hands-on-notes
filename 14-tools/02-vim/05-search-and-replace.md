# Vim Search and Replace

Vim provides powerful search and replacement capabilities for navigating, locating, and modifying text efficiently.

Its search system supports:

* Forward and backward searching.
* Case-sensitive and case-insensitive matching.
* Whole-word and partial-word matching.
* Regular expressions.
* Search highlighting.
* Search history.
* Range-based replacement.
* Global substitutions.
* Confirmation-based replacements.

Search and replace operations are especially useful when working with source code, configuration files, documentation, logs, and large text files.

# 🗁 Search Fundamentals

Vim provides two primary search commands:

| Command | Action |
|---|---|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Repeat the previous search in the same direction |
| `N` | Repeat the previous search in the opposite direction |

Example:

```vim
/username
```

Search forward for `username`.

```vim
?username
```

Search backward for `username`.

After performing a search:

```vim
n
```

Move to the next matching occurrence in the search direction.

```vim
N
```

Move to the previous matching occurrence relative to the original search direction.

# 🗁 Search Workflow

```mermaid
flowchart TD
    A["Start search"] --> B{"Search direction"}
    B -->|"Forward"| C["/pattern"]
    B -->|"Backward"| D["?pattern"]
    C --> E["Find matching text"]
    D --> E
    E --> F{"More matches?"}
    F -->|"Yes"| G["n or N"]
    G --> F
    F -->|"No"| H["Continue editing"]
```

# 🗁 Searching for Words

Vim supports exact-word searches using word-boundary patterns.

Search for a complete word:

```vim
/\<user\>
```

This matches `user` as a complete word rather than matching it inside longer words such as `username`.

Search for a partial word:

```vim
/user
```

This can match:

```text
user
username
user_id
superuser
```

The exact matches depend on the search pattern and word-boundary rules.

To search for the word under the cursor:

```vim
*
```

Search forward for the word under the cursor.

```vim
#
```

Search backward for the word under the cursor.

To search for a WORD under the cursor:

```vim
g*
g#
```

These commands perform searches without requiring you to type the search pattern manually.

# 🗁 Search Highlighting

Vim can highlight matching search results.

Enable search highlighting:

```vim
:set hlsearch
```

Disable search highlighting:

```vim
:set nohlsearch
```

Clear the current search highlighting temporarily:

```vim
:nohlsearch
```

A shorter command is:

```vim
:noh
```

Enable incremental search:

```vim
:set incsearch
```

With incremental search enabled, Vim updates the visible match while you type the search pattern.

Common search settings:

| Setting | Description |
|---|---|
| `hlsearch` | Highlight all matching results |
| `incsearch` | Show matches while typing |
| `ignorecase` | Ignore case during searching |
| `smartcase` | Use case-sensitive search when the pattern contains uppercase characters |
| `wrapscan` | Continue searching from the opposite end of the file |

A useful configuration:

```vim
set hlsearch
set incsearch
set ignorecase
set smartcase
set wrapscan
```

With `ignorecase` and `smartcase` enabled:

* Searching for `user` matches `user`, `User`, and `USER`.
* Searching for `User` becomes case-sensitive because the pattern contains uppercase characters.

# 🗁 Case-Sensitive Searching

Vim supports search-specific case controls.

Force case-sensitive matching:

```vim
/\Cusername
```

Force case-insensitive matching:

```vim
/\cusername
```

These modifiers override the default case behavior for the individual search pattern.

Examples:

```vim
/\CAdmin
```

Matches `Admin` with the specified capitalization.

```vim
/\cadmin
```

Matches `admin`, `Admin`, and other capitalization variants.

# 🗁 Search Whole Words

Use Vim's word-boundary atoms to match complete words.

| Pattern | Description |
|---|---|
| `\<word\>` | Match a complete word |
| `\<word` | Match at the beginning of a word |
| `word\>` | Match at the end of a word |
| `\bword\b` | Match word boundaries in Vim's regular-expression syntax |

Examples:

```vim
/\<function\>
```

Find the complete word `function`.

```vim
/\<user
```

Find occurrences beginning with `user`.

```vim
/name\>
```

Find occurrences ending with `name`.

# 🗁 Search Regular Expressions

Vim supports regular expressions for advanced pattern matching.

Common Vim regular-expression atoms:

| Pattern | Meaning |
|---|---|
| `.` | Match any character except newline |
| `*` | Match zero or more occurrences of the preceding atom |
| `\+` | Match one or more occurrences |
| `\?` | Match zero or one occurrence |
| `\=` | Match zero or one occurrence |
| `^` | Match the beginning of a line |
| `$` | Match the end of a line |
| `[...]` | Match one character from a character class |
| `[^...]` | Match one character not in a character class |
| `\{n,m}` | Match a repetition range |
| `\<` | Match the beginning of a word |
| `\>` | Match the end of a word |
| `\|` | Alternation |
| `\(` and `\)` | Grouping |

Examples:

Search for lines beginning with `const`:

```vim
/^const
```

Search for lines ending with a semicolon:

```vim
/;$
```

Search for one or more digits:

```vim
/\d\+
```

Search for either `error` or `warning`:

```vim
/error\|warning
```

Search for a three-digit number:

```vim
/\d\{3}
```

Vim uses its own regular-expression engine and syntax. Its default magic mode differs from common JavaScript, Python, and PCRE regular expressions.

# 🗁 Vim Magic Modes

Vim provides several regular-expression magic modes that control how special characters are interpreted.

| Prefix | Mode | Description |
|---|---|---|
| `\m` | Magic | Default Vim regular-expression behavior |
| `\M` | Nomagic | Most special characters must be escaped |
| `\v` | Very magic | Most regular-expression operators work without escaping |
| `\V` | Very nomagic | Almost all characters are treated literally |

Example using very magic mode:

```vim
/\v(user|admin|guest)
```

Search for `user`, `admin`, or `guest`.

Example using very nomagic mode:

```vim
/\Vfile.name
```

Search for the literal text `file.name`.

Very magic mode is particularly useful for developers familiar with regular expressions in other programming languages.

# 🗁 Search for Special Characters

Some characters have special meanings in regular expressions.

To search for them literally, escape them when necessary.

Examples:

```vim
/\.
```

Search for a literal period.

```vim
/\[
```

Search for a literal opening square bracket.

```vim
/\*
```

Search for a literal asterisk.

Using very nomagic mode can simplify literal searches:

```vim
/\Vconfig.json
```

This searches for the literal text `config.json`.

# 🗁 Search Within a Range

Vim allows search commands to operate within specific line ranges.

General substitution structure:

```text
:[range]s/pattern/replacement/[flags]
```

Common range expressions:

| Range | Description |
|---|---|
| `%` | Entire file |
| `.` | Current line |
| `$` | Last line |
| `1` | First line |
| `10,20` | Lines 10 through 20 |
| `.,$` | Current line through the end |
| `'<,'>` | Selected Visual range |

Examples:

```vim
:10,20s/old/new/g
```

Replace occurrences between lines 10 and 20.

```vim
:.,$s/old/new/g
```

Replace occurrences from the current line to the end of the file.

```vim
:%s/old/new/g
```

Replace occurrences throughout the entire file.

# 🗁 Basic Substitution

The substitution command follows this structure:

```text
:s/old/new/
```

It replaces the first matching occurrence on the current line.

Example:

Before:

```text
Welcome user
```

Command:

```vim
:s/user/admin/
```

After:

```text
Welcome admin
```

By default, substitution changes only the first match on the current line.

# 🗁 Substitute All Matches on a Line

Use the `g` flag to replace every matching occurrence on the current line.

```vim
:s/old/new/g
```

Before:

```text
user user user
```

After:

```text
admin admin admin
```

The `g` flag means global within the selected line range, not automatically global across the entire file.

# 🗁 Replace Throughout the Entire File

Use `%` to select every line in the current buffer.

```vim
:%s/old/new/g
```

Example:

Before:

```javascript
const user = "guest";
const userId = 10;
const userRole = "admin";
```

Command:

```vim
:%s/user/account/g
```

After:

```javascript
const account = "guest";
const accountId = 10;
const accountRole = "admin";
```

This replaces every matching substring in the file.

# 🗁 Replace Only the First Match on Each Line

Use `%s` without the `g` flag.

```vim
:%s/old/new/
```

This replaces only the first match on each line throughout the file.

Example:

Before:

```text
user user
user user
```

After:

```text
admin user
admin user
```

# 🗁 Case-Insensitive Replacement

Use the `i` flag to ignore case during substitution.

```vim
:%s/user/admin/gi
```

This replaces matching occurrences regardless of capitalization.

To force case-sensitive matching:

```vim
:%s/user/admin/gI
```

The uppercase `I` flag disables case-insensitive matching for that substitution.

# 🗁 Confirm Each Replacement

Use the `c` flag to confirm each replacement individually.

```vim
:%s/old/new/gc
```

Vim displays each match and asks whether to replace it.

Common confirmation choices:

| Key | Action |
|---|---|
| `y` | Replace this match |
| `n` | Skip this match |
| `a` | Replace all remaining matches |
| `q` | Quit substitution |
| `l` | Replace this match and stop |
| `Ctrl-e` | Scroll the window up |
| `Ctrl-y` | Scroll the window down |

This is useful when replacing identifiers, configuration values, or text that might have different meanings in different contexts.

# 🗁 Whole-Word Replacement

Use word-boundary atoms to avoid replacing parts of larger identifiers.

Example:

```vim
:%s/\<user\>/account/g
```

This replaces complete occurrences of `user` without changing `username` or `superuser`.

Before:

```javascript
const user = "guest";
const username = "admin";
const superuser = true;
```

After:

```javascript
const account = "guest";
const username = "admin";
const superuser = true;
```

# 🗁 Replace Using Regular Expressions

Regular expressions allow more flexible substitutions.

Replace one or more spaces with a single space:

```vim
:%s/ \+/ /g
```

Replace consecutive blank lines with a single blank line:

```vim
:%s/\n\{2,}/\r/g
```

In Vim's substitution replacement text, `\r` inserts a line break.

Replace every digit with `#`:

```vim
:%s/\d/#/g
```

Replace a three-digit number with `[NUMBER]`:

```vim
:%s/\d\{3}/[NUMBER]/g
```

These examples demonstrate Vim's regular-expression syntax and replacement-string behavior.

# 🗁 Capture Groups and Backreferences

Vim supports capturing groups and backreferences.

Use `\(` and `\)` to capture text in a search pattern.

Use `\1`, `\2`, and subsequent references to reuse captured groups in the replacement.

Example:

Before:

```text
firstName lastName
```

Command:

```vim
:%s/\(\w\+\) \(\w\+\)/\2, \1/g
```

After:

```text
lastName, firstName
```

The first group captures the first word, and the second group captures the second word.

Another example:

Convert a simple `key=value` line into `value=key`:

```vim
:%s/\(\w\+\)=\(\w\+\)/\2=\1/g
```

# 🗁 Replace with Special Characters

Replacement strings support special sequences.

| Sequence | Meaning |
|---|---|
| `\r` | Insert a line break |
| `\n` | Insert a null character in the replacement text |
| `\t` | Insert a tab |
| `\\` | Insert a literal backslash |
| `\1` | Insert captured group 1 |
| `\2` | Insert captured group 2 |
| `\U` | Convert subsequent replacement text to uppercase |
| `\L` | Convert subsequent replacement text to lowercase |
| `\E` | End case conversion |
| `\u` | Convert the next replacement character to uppercase |
| `\l` | Convert the next replacement character to lowercase |

Examples:

Convert replacement text to uppercase:

```vim
:%s/user/\U&/g
```

Here, `&` represents the entire matched text.

Convert replacement text to lowercase:

```vim
:%s/USER/\L&/g
```

Capitalize the first character of a match:

```vim
:%s/\<\w/\u&/g
```

# 🗁 Search and Replace in Visual Selection

You can limit substitution to a selected range.

1. Enter Visual mode with `v` or Visual Line mode with `V`.
2. Select the required text.
3. Press `:`.
4. Vim automatically inserts the selected range as `'<,'>`.
5. Complete the substitution command.

Example:

```vim
:'<,'>s/old/new/g
```

This replaces matching text only within the selected line range.

Note that a Visual selection is represented by its line range for this command. Substitution can therefore affect matching text elsewhere on the selected lines, even outside the exact character boundaries of a characterwise selection.

# 🗁 Search and Replace in Multiple Files

Vim provides argument lists and quickfix-based workflows for searching and replacing across multiple files.

A simple workflow using the argument list:

```vim
:args src/**/*.js
```

Load matching JavaScript files into the argument list.

Run a substitution across the argument list:

```vim
:argdo %s/old/new/ge | update
```

Explanation:

* `:argdo` executes a command for each file in the argument list.
* `%s/old/new/ge` performs substitution throughout each file.
* `e` suppresses errors when a file has no matching pattern.
* `update` writes files only when they have changed.

For projects with many files, review the selected file list and test the substitution on a smaller set before applying broad changes.

# 🗁 Search History

Vim stores previous search patterns.

Use:

```vim
/
```

Then press the Up and Down arrow keys to browse search history.

Display search history:

```vim
:history /
```

Display command history:

```vim
:history :
```

You can also use the command-line window to inspect and edit previous commands:

```vim
q/
```

Opens the search history window.

```vim
q:
```

Opens the command history window.

Press `Enter` on a history entry to execute it, or close the window with `:q`.

# 🗁 Search and Replace Workflow

A safe replacement workflow is:

```mermaid
flowchart TD
    A["Identify target text"] --> B["Search for pattern"]
    B --> C["Inspect matching results"]
    C --> D{"Replacement scope"}
    D -->|"Current line"| E[":s"]
    D -->|"Selected lines"| F["Visual range substitution"]
    D -->|"Entire file"| G[":%s"]
    D -->|"Multiple files"| H[":argdo"]
    E --> I["Use confirmation if necessary"]
    F --> I
    G --> I
    H --> I
    I --> J["Review changes"]
    J --> K["Save modified files"]
```

# 🗁 Practical Search and Replace Examples

**Example: Rename a variable throughout a file**

```vim
:%s/oldName/newName/g
```

**Example: Replace only complete words**

```vim
:%s/\<user\>/account/g
```

**Example: Replace case-insensitively**

```vim
:%s/error/warning/gi
```

**Example: Replace with confirmation**

```vim
:%s/localhost/127.0.0.1/gc
```

**Example: Replace within a line range**

```vim
:20,50s/debug/info/g
```

**Example: Remove trailing whitespace**

```vim
:%s/\s\+$//e
```

**Example: Remove blank lines**

```vim
:g/^$/d
```

**Example: Add a comment prefix to every line**

```vim
:%s/^/\/\/ /
```

**Example: Remove a comment prefix**

```vim
:%s/^\/\/ //
```

# 🗁 Search and Replace Best Practices

* Use `*` and `#` for quick searches based on the word under the cursor.
* Enable `hlsearch` and `incsearch` for better search visibility.
* Use `\<` and `\>` when replacing complete words.
* Prefer confirmation mode for potentially risky replacements.
* Use `%` only when the entire file is the intended scope.
* Review regular-expression patterns before executing large substitutions.
* Use capture groups when transforming structured text.
* Use `:argdo` for controlled multi-file operations.
* Review changes before saving files.
* Keep Vim's regular-expression syntax in mind when copying patterns from other languages.

# 🗁 Common Search and Replace Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Using `/` instead of `?` | Searches in the wrong direction | Choose the intended direction |
| Forgetting `g` | Only the first match per line is replaced | Add `g` when all matches are required |
| Using `%s` unnecessarily | Replaces text throughout the file | Specify a smaller range |
| Replacing partial identifiers | Can modify unintended variable names | Use word boundaries |
| Confusing Vim regex with JavaScript regex | Syntax and escaping rules differ | Adapt the pattern to Vim |
| Forgetting replacement confirmation | May modify unintended occurrences | Use the `c` flag |
| Confusing `\n` and `\r` | They have different meanings in replacement text | Use `\r` to insert a line break |

# 🗁 Search and Replace Reference

| Command | Description |
|---|---|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next search result |
| `N` | Previous search result |
| `*` | Search forward for word under cursor |
| `#` | Search backward for word under cursor |
| `:noh` | Clear search highlighting |
| `:set hlsearch` | Enable search highlighting |
| `:set incsearch` | Enable incremental search |
| `:s/old/new/` | Replace first match on current line |
| `:s/old/new/g` | Replace all matches on current line |
| `:%s/old/new/g` | Replace all matches in file |
| `:%s/old/new/gc` | Confirm every replacement |
| `:%s/old/new/gi` | Case-insensitive replacement |
| `:10,20s/old/new/g` | Replace within a line range |
| `:g/pattern/d` | Delete lines matching a pattern |
| `:v/pattern/d` | Delete lines not matching a pattern |
| `:history /` | Display search history |

# 🗁 Practice Exercises

1. Search forward and backward for a variable name.
2. Navigate through matching results using `n` and `N`.
3. Search for the word under the cursor using `*` and `#`.
4. Enable and disable search highlighting.
5. Search for a complete word using `\<` and `\>`.
6. Replace a word on the current line.
7. Replace every occurrence of a word throughout a file.
8. Replace text between lines 10 and 30.
9. Perform a case-insensitive replacement.
10. Use confirmation mode to review each replacement.
11. Use capture groups to reverse two words.
12. Remove trailing whitespace from a file.
13. Search for lines containing a specific pattern.
14. Replace text across multiple files using `:argdo`.

# 🗁 Further Reading

* Vim help: `:help pattern`
* Vim help: `:help search`
* Vim help: `:help substitute`
* Vim help: `:help regexp`
* Vim help: `:help magic`
* Vim help: `:help cmdline-history`
* Vim help: `:help :global`
* Vim help: `:help :argdo`
