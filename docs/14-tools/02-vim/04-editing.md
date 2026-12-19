# Vim Editing

Vim editing is built around operators, motions, text objects, registers, and repeatable commands. Instead of relying on mouse-driven selection, Vim allows you to describe exactly what text should be changed and how the operation should be performed.

This document covers the essential editing operations used in everyday development, including inserting, deleting, replacing, changing, copying, pasting, indenting, joining, and repeating text modifications.

# 🗁 Editing Fundamentals

Most editing operations are performed in Normal mode.

Vim uses a composable command structure:

```text
[operator] [count] [motion or text object]
```

For example:

```vim
dw
```

Delete from the cursor to the beginning of the next word.

```vim
d3w
```

Delete three words.

```vim
ciw
```

Change the current inner word.

```vim
y$
```

Copy text from the cursor to the end of the line.

Common editing operators:

| Operator | Description |
|---|---|
| `d` | Delete text |
| `c` | Change text and enter Insert mode |
| `y` | Yank (copy) text |
| `p` | Put text after or below the cursor |
| `P` | Put text before or above the cursor |
| `r` | Replace one character |
| `R` | Enter Replace mode |
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `~` | Toggle character case |
| `g~` | Toggle case over a motion |
| `gu` | Convert text to lowercase over a motion |
| `gU` | Convert text to uppercase over a motion |
| `>` | Indent text |
| `<` | Dedent text |
| `=` | Auto-indent text |

# 🗁 Insert Text

Vim provides several commands for entering Insert mode at specific positions.

| Command | Action |
|---|---|
| `i` | Insert before the cursor |
| `I` | Insert at the first non-blank character of the line |
| `a` | Append after the cursor |
| `A` | Append at the end of the line |
| `o` | Open a new line below the current line |
| `O` | Open a new line above the current line |
| `gi` | Resume Insert mode at the last insertion position |
| `gI` | Insert text at column zero |

Example:

```vim
i
```

Insert text before the current character.

```vim
A
```

Append text at the end of the current line.

```vim
o
```

Create a new line below and enter Insert mode.

```vim
O
```

Create a new line above and enter Insert mode.

To return to Normal mode:

```vim
Esc
```

# 🗁 Insert Multiple Lines

Vim supports inserting text across multiple lines.

Example:

```vim
3o
```

Open three new lines below the current line through a counted command.

For inserting a block of text, use Insert mode normally:

```vim
i
```

Enter the text:

```javascript
const name = "Muhammad";
const role = "Software Engineer";
const language = "JavaScript";
```

Then press `Esc`.

For more advanced multi-line insertion, Vim also provides Visual Block mode and Insert-mode commands such as `Ctrl-v`, `Ctrl-o`, and `Ctrl-r`. Visual Block editing is especially useful for editing aligned columns.

# 🗁 Delete Characters

Character deletion is one of the most common Vim operations.

| Command | Action |
|---|---|
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `s` | Delete character under cursor and enter Insert mode |
| `S` | Change the entire current line |
| `r{char}` | Replace the character under cursor |
| `R` | Enter Replace mode |

Examples:

```vim
x
```

Delete the current character.

```vim
3x
```

Delete three characters beginning at the cursor.

```vim
X
```

Delete the character immediately before the cursor.

```vim
rA
```

Replace the character under the cursor with `A`.

# 🗁 Delete Text with Motions

The `d` operator can be combined with navigation motions.

| Command | Action |
|---|---|
| `dw` | Delete to the beginning of the next word |
| `de` | Delete through the end of the current word |
| `db` | Delete backward to the beginning of a word |
| `d$` | Delete to the end of the line |
| `d0` | Delete to the beginning of the line |
| `d^` | Delete to the first non-blank character |
| `dG` | Delete from cursor to end of file |
| `dgg` | Delete from cursor to beginning of file |
| `dj` | Delete current line and the line below |
| `dk` | Delete current line and the line above |

Example:

```vim
dw
```

Delete a word segment.

```vim
d$
```

Delete the remaining text on the current line.

```vim
dG
```

Delete everything from the cursor to the end of the file.

# 🗁 Delete Entire Lines

Vim uses doubled operators to operate on complete lines.

| Command | Action |
|---|---|
| `dd` | Delete current line |
| `2dd` | Delete two lines |
| `5dd` | Delete five lines |
| `D` | Delete from cursor to end of line |
| `d_` | Delete from cursor to the first non-blank character of the line below |

Examples:

```vim
dd
```

Delete the current line.

```vim
5dd
```

Delete five lines beginning with the current line.

```vim
D
```

Delete the remainder of the current line.

# 🗁 Change Text

The `c` operator deletes the selected text and enters Insert mode.

| Command | Action |
|---|---|
| `cw` | Change from cursor to the beginning of the next word |
| `ce` | Change through the end of the current word |
| `ciw` | Change the inner word |
| `caw` | Change a word including surrounding whitespace where applicable |
| `cc` | Change the entire line |
| `C` | Change from cursor to end of line |
| `c$` | Change from cursor to end of line |
| `c0` | Change from cursor to beginning of line |
| `ci"` | Change text inside double quotes |
| `ci(` | Change text inside parentheses |
| `ci{` | Change text inside braces |

Example:

```javascript
const username = "guest";
```

Place the cursor inside `guest` and execute:

```vim
ci"
```

Type:

```text
admin
```

Press `Esc`.

Result:

```javascript
const username = "admin";
```

Text objects such as `iw`, `aw`, `i"`, and `i{` provide precise editing boundaries without manually calculating cursor positions.

# 🗁 Yank and Copy Text

Yanking stores text in a register.

| Command | Action |
|---|---|
| `yy` | Yank current line |
| `Y` | Yank current line |
| `2yy` | Yank two lines |
| `yw` | Yank to the beginning of the next word |
| `yiw` | Yank inner word |
| `yaw` | Yank a word including surrounding whitespace where applicable |
| `y$` | Yank to end of line |
| `y0` | Yank to beginning of line |
| `yG` | Yank from cursor to end of file |

Examples:

```vim
yy
```

Copy the current line.

```vim
3yy
```

Copy three lines.

```vim
yiw
```

Copy the current word without surrounding whitespace.

Yanking does not remove the original text.

# 🗁 Paste Text

Use `p` and `P` to put text from a register.

| Command | Action |
|---|---|
| `p` | Put after cursor or below current line |
| `P` | Put before cursor or above current line |
| `3p` | Put the contents three times |
| `gp` | Put text and move cursor after the inserted text |
| `gP` | Put text before the cursor and position after the inserted text |

Examples:

```vim
yy
p
```

Yank the current line and put it below.

```vim
dd
P
```

Delete the current line and put it back above the current position.

Vim distinguishes between characterwise, linewise, and blockwise register contents. The placement behavior of `p` and `P` depends on the type of text being put.

# 🗁 Replace Characters and Text

Vim provides multiple replacement operations.

| Command | Action |
|---|---|
| `r{char}` | Replace one character |
| `R` | Enter Replace mode |
| `gr{char}` | Replace a character without affecting layout in the same way as `r` |
| `gR` | Enter Virtual Replace mode |
| `~` | Toggle case of character under cursor |

Example:

```vim
rX
```

Replace the character under the cursor with `X`.

Replace mode:

```vim
R
```

Type replacement text. Existing characters are overwritten as you type. Press `Esc` to return to Normal mode.

# 🗁 Case Conversion

Vim can change the case of text.

| Command | Action |
|---|---|
| `~` | Toggle case of current character |
| `g~w` | Toggle case over a word motion |
| `guw` | Convert a word motion to lowercase |
| `gUw` | Convert a word motion to uppercase |
| `gUU` | Convert the current line to uppercase |
| `guu` | Convert the current line to lowercase |
| `g~~` | Toggle case of the current line |

Examples:

```vim
guw
```

Convert the relevant word range to lowercase.

```vim
gUw
```

Convert the relevant word range to uppercase.

```vim
gUU
```

Convert the entire current line to uppercase.

# 🗁 Indentation

Vim provides operators for changing indentation.

| Command | Action |
|---|---|
| `>>` | Indent current line |
| `<<` | Dedent current line |
| `3>>` | Indent three lines |
| `3<<` | Dedent three lines |
| `>G` | Indent from current line to end of file |
| `<G` | Dedent from current line to end of file |
| `==` | Auto-indent current line |
| `=G` | Auto-indent from current line to end of file |
| `gg=G` | Auto-indent entire file |

Example:

```vim
>>
```

Indent the current line.

```vim
3>>
```

Indent three lines beginning at the current line.

```vim
gg=G
```

Reindent the entire file using the configured indentation rules and available indenting support.

For JavaScript, TypeScript, JSON, and other programming languages, indentation behavior depends on Vim's filetype detection, indent configuration, and installed language support.

# 🗁 Join Lines

Use `J` to join the current line with the next line.

| Command | Action |
|---|---|
| `J` | Join current line with next line |
| `3J` | Join three lines |
| `gJ` | Join lines without inserting or removing spaces |

Example:

Before:

```text
Vim is a powerful
text editor.
```

Command:

```vim
J
```

After:

```text
Vim is a powerful text editor.
```

Use `gJ` when preserving the exact spacing between joined lines is important.

# 🗁 Undo and Redo

Vim provides undo and redo operations.

| Command | Action |
|---|---|
| `u` | Undo the latest change |
| `Ctrl-r` | Redo the undone change |
| `U` | Restore the current line to its previous state in the current undo sequence |
| `:earlier 5m` | Go to an earlier text state from five minutes ago |
| `:later 5m` | Go to a later text state from five minutes ago |
| `:undolist` | Display available undo branches and sequence information |

Examples:

```vim
u
```

Undo the last change.

```vim
Ctrl-r
```

Redo the last undone change.

```vim
:earlier 1m
```

Move to a text state from approximately one minute earlier.

Vim's undo history can preserve multiple editing states. The exact behavior of time-based undo depends on the available undo history and configuration.

# 🗁 Repeat the Last Change

The dot command repeats the most recent change.

```vim
.
```

This is one of Vim's most useful productivity features.

Example:

Suppose you want to delete a word:

```vim
dw
```

Move to another word and execute:

```vim
.
```

Vim repeats the previous deletion operation.

The dot command is particularly useful for applying the same modification to multiple locations.

# 🗁 Repeat Inserted Text

Vim can repeat inserted text using Insert-mode repetition.

Example:

```vim
3iHello
```

This inserts `Hello` three times when you return to Normal mode with `Esc`.

Result:

```text
HelloHelloHello
```

Another useful command:

```vim
3o
```

Creates three new lines below the current line and enters Insert mode according to the counted open-line command.

# 🗁 Text Objects for Editing

Text objects describe structured portions of text.

They are commonly combined with operators.

| Text Object | Description |
|---|---|
| `iw` | Inner word |
| `aw` | A word, including surrounding whitespace where applicable |
| `iW` | Inner WORD |
| `aW` | A WORD, including surrounding whitespace where applicable |
| `is` | Inner sentence |
| `as` | A sentence |
| `ip` | Inner paragraph |
| `ap` | A paragraph |
| `i"` | Text inside double quotes |
| `a"` | Double-quoted text including delimiters |
| `i'` | Text inside single quotes |
| `a'` | Single-quoted text including delimiters |
| `i(` | Text inside parentheses |
| `a(` | Parentheses and their contents |
| `i{` | Text inside braces |
| `a{` | Braces and their contents |
| `i[` | Text inside square brackets |
| `a[` | Square brackets and their contents |
| `it` | Inner XML/HTML tag block |
| `at` | XML/HTML tag block including tags |

Examples:

```vim
ciw
```

Change the inner word.

```vim
di"
```

Delete the contents inside double quotes.

```vim
ya{
```

Yank a brace-delimited block, including the braces.

```vim
ci(
```

Change the contents inside parentheses.

Text objects are especially valuable when editing nested expressions, function arguments, configuration objects, and markup.

# 🗁 Editing Workflow

A typical Vim editing operation follows this sequence:

```mermaid
flowchart TD
    A["Enter Normal mode"] --> B["Identify text to modify"]
    B --> C{"Choose operation"}
    C -->|"Insert"| D["i, a, o, or O"]
    C -->|"Delete"| E["d + motion or text object"]
    C -->|"Change"| F["c + motion or text object"]
    C -->|"Copy"| G["y + motion or text object"]
    C -->|"Indent"| H[">, <, or ="]
    D --> I["Modify text"]
    E --> J["Review result"]
    F --> I
    G --> K["Put with p or P"]
    H --> J
    I --> J
    K --> J
    J --> L["Continue editing"]
```

# 🗁 Practical Editing Examples

**Example: Change a variable name**

Before:

```javascript
const username = "guest";
```

Place the cursor on `username`:

```vim
ciw
```

Type:

```text
accountName
```

Result:

```javascript
const accountName = "guest";
```

**Example: Remove a complete line**

```vim
dd
```

**Example: Duplicate a line**

```vim
yy
p
```

**Example: Change text inside parentheses**

Before:

```javascript
calculateTotal(100, 20);
```

Place the cursor inside the parentheses:

```vim
ci(
```

Type:

```text
200, 50
```

Result:

```javascript
calculateTotal(200, 50);
```

**Example: Convert a line to uppercase**

```vim
gUU
```

**Example: Indent an entire file**

```vim
gg=G
```

**Example: Repeat an operation**

```vim
dw
.
.
```

Delete a word and repeat the same modification twice.

# 🗁 Common Editing Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Using `x` to delete long text | `x` only deletes characters | Use `d` with motions or text objects |
| Confusing `d` and `c` | `d` deletes; `c` deletes and enters Insert mode | Choose based on whether replacement is needed |
| Using `p` instead of `P` | The insertion position differs | Check whether text should go before or after |
| Forgetting `Esc` | Insert or Replace mode remains active | Return to Normal mode after editing |
| Using `dd` when only part of a line is needed | `dd` removes the entire line | Use `dw`, `d$`, or a text object |
| Repeating an unintended modification with `.` | Dot repeats the previous change | Review the last operation before repeating |
| Expecting `=` to format every language perfectly | Indentation depends on filetype support | Configure the appropriate indent or formatter |

# 🗁 Editing Best Practices

* Learn operator-motion combinations instead of memorizing isolated commands.
* Prefer text objects for structured code modifications.
* Use `ciw`, `ci"`, and `ci(` for precise changes.
* Use `yy` and `p` for quick line duplication.
* Use `u` and `Ctrl-r` to manage mistakes.
* Use `.` to repeat small, predictable modifications.
* Use `gg=G` when Vim's indentation support is correctly configured.
* Save important work regularly.
* Understand register behavior before performing complex copy-and-paste operations.
* Use dedicated formatters for language-specific formatting rather than relying exclusively on Vim's built-in indentation.

# 🗁 Editing Reference

| Category | Commands |
|---|---|
| Insert | `i`, `I`, `a`, `A`, `o`, `O` |
| Delete | `x`, `X`, `dd`, `dw`, `d$` |
| Change | `c`, `cc`, `cw`, `ciw`, `C` |
| Yank | `yy`, `yw`, `yiw`, `y$` |
| Paste | `p`, `P`, `gp`, `gP` |
| Replace | `r`, `R`, `gr`, `gR` |
| Case | `~`, `gu`, `gU`, `g~` |
| Indent | `>>`, `<<`, `==`, `gg=G` |
| Join | `J`, `gJ` |
| Undo/Redo | `u`, `Ctrl-r`, `:earlier`, `:later` |
| Repeat | `.` |
| Text objects | `iw`, `aw`, `i"`, `i(`, `i{`, `ip` |

# 🗁 Practice Exercises

1. Insert text before and after a character using `i` and `a`.
2. Add a new line above and below the current line using `O` and `o`.
3. Delete a character, word, and complete line.
4. Change a variable name using `ciw`.
5. Replace the contents of a string using `ci"`.
6. Copy three lines and paste them elsewhere.
7. Convert a line to uppercase and lowercase.
8. Indent and dedent multiple lines.
9. Join two adjacent lines using `J` and `gJ`.
10. Undo and redo several editing operations.
11. Repeat a modification using the dot command.
12. Use text objects to edit nested JavaScript expressions.

# 🗁 Further Reading

* Vim help: `:help editing`
* Vim help: `:help operator`
* Vim help: `:help text-objects`
* Vim help: `:help registers`
* Vim help: `:help undo`
* Vim help: `:help change`
* Vim help: `:help repeat`
