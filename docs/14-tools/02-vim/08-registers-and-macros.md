# Vim Registers and Macros

Vim registers provide a flexible mechanism for storing, retrieving, and manipulating text. They are used for copying, deleting, changing, and pasting content without relying exclusively on the system clipboard.

Macros extend this capability by recording a sequence of editing commands and replaying them automatically.

Together, registers and macros support efficient text manipulation, repetitive editing, structured transformations, and automation inside Vim.

# 🗁 Understanding Vim Registers

A register is a named storage location that holds text or recorded commands.

Vim provides several types of registers:

* Unnamed register
* Numbered registers
* Small-delete register
* Named registers
* Read-only registers
* Alternate-file register
* Expression register
* Search register
* Black-hole register
* Clipboard registers
* Last inserted text register
* Last command-line command register

Registers are accessed using the double-quote character (`"`).

For example:

```vim
"ayy
```

Yank the current line into register `a`.

```vim
"ap
```

Paste the contents of register `a` after the cursor.

# 🗁 Inspect Registers

Use the following command to display register contents:

```vim
:registers
```

Short form:

```vim
:reg
```

Inspect a specific register:

```vim
:registers a
```

Inspect multiple registers:

```vim
:registers abc
```

Typical output may look like:

```text
--- Registers ---
""   last yanked text
"0   most recent yank
"1   most recent delete
"a   named register a
"+   system clipboard
"*   primary selection
```

The exact contents depend on your editing history and environment.

# 🗁 Unnamed Register

The unnamed register is represented by:

```vim
"
```

It usually contains the most recently yanked or deleted text.

Example:

```vim
yy
```

Yank the current line.

```vim
p
```

Paste the contents of the unnamed register after the cursor.

Delete a word:

```vim
dw
```

The deleted text becomes available through the unnamed register.

Access it explicitly:

```vim
""p
```

This pastes the unnamed register.

# 🗁 Numbered Registers

Vim provides numbered registers from `0` through `9`.

| Register | Purpose |
|---|---|
| `"0` | Most recent text explicitly yanked |
| `"1` | Most recent delete or change of sufficient size |
| `"2` to `"9` | Older entries in the delete history |

The numbered delete registers maintain a history of deleted text.

Example:

```vim
dd
```

Delete the current line.

The deleted line is generally stored in register `1`.

Delete another line:

```vim
dd
```

The previous entry shifts to register `2`, while the new deletion becomes register `1`.

Paste the most recent delete:

```vim
"1p
```

Paste the previous delete:

```vim
"2p
```

The small-delete register and certain other operations follow different rules, so not every deletion enters the numbered history.

# 🗁 Yank Register Zero

Register `0` stores the most recent text explicitly yanked.

Example:

```vim
yy
```

Yank the current line.

Paste it explicitly:

```vim
"0p
```

Why this matters:

Suppose you copy a line, delete another line, and then want to paste the original copied line.

A normal `p` may paste the most recent deletion instead of the original yank.

Using:

```vim
"0p
```

retrieves the most recent explicit yank.

# 🗁 Named Registers

Vim provides named registers from `a` through `z`.

These registers allow you to store multiple pieces of text independently.

Yank the current line into register `a`:

```vim
"ayy
```

Paste register `a`:

```vim
"ap
```

Delete the current line into register `b`:

```vim
"bdd
```

Paste register `b`:

```vim
"bp
```

Named registers are useful when editing multiple unrelated sections.

# 🗁 Append to Named Registers

Uppercase register names append text instead of replacing the existing contents.

Example:

```vim
"ayy
"Ayy
```

The first command stores the current line in register `a`.

The second command appends another line to register `a`.

Paste the combined content:

```vim
"ap
```

This technique is useful for collecting multiple lines from different locations.

# 🗁 Small-Delete Register

The small-delete register is represented by:

```vim
"-
```

It stores text removed by certain small delete operations that do not qualify for the numbered delete registers.

Example:

```vim
dw
```

Delete a word.

Paste the small-delete register:

```vim
"-p
```

This is useful when you want to retrieve a small deleted section without disturbing the numbered delete history.

# 🗁 Black-Hole Register

The black-hole register discards text instead of storing it.

Its identifier is:

```vim
"_
```

Example:

```vim
"_dd
```

Delete the current line without replacing the unnamed register or updating the normal delete history.

Delete a word without storing it:

```vim
"_dw
```

This is useful when deleting unwanted text while preserving previously copied content.

# 🗁 System Clipboard Registers

Vim can interact with the operating system clipboard through special registers.

| Register | Purpose |
|---|---|
| `"+` | System clipboard |
| `"*` | Primary selection on systems that support it |

Copy the current line to the system clipboard:

```vim
"+yy
```

Paste from the system clipboard:

```vim
"+p
```

Copy a selected visual range:

```vim
"+y
```

Paste from the primary selection:

```vim
"*p
```

Clipboard support depends on how Vim was compiled and the environment in which it runs.

Check clipboard support:

```vim
:version
```

Look for clipboard-related features such as `+clipboard` or `+xterm_clipboard`.

You can also inspect:

```vim
:echo has('clipboard')
```

A result of `1` indicates clipboard support is available.

A result of `0` indicates it is unavailable.

# 🗁 Read-Only Registers

Vim provides several special registers whose contents are maintained automatically.

| Register | Purpose |
|---|---|
| `"%` | Current file name |
| `"#` | Alternate file name |
| `".` | Last inserted text |
| `":` | Most recent command-line command |
| `"/` | Most recent search pattern |

Examples:

Insert the current file name:

```vim
"%p
```

Insert the alternate file name:

```vim
"#p
```

Paste the last inserted text:

```vim
".p
```

Inspect the last executed command-line command:

```vim
:echo @:
```

Inspect the most recent search pattern:

```vim
:echo @/
```

# 🗁 Expression Register

The expression register evaluates a Vim expression and inserts its result.

Its identifier is:

```vim
"=
```

Example:

```vim
"=2+3<Enter>p
```

The expression evaluates to `5`, which is then pasted.

You can use string expressions:

```vim
"=toupper('hello world')<Enter>p
```

Result:

```text
HELLO WORLD
```

You can also insert the current date:

```vim
"=strftime('%Y-%m-%d')<Enter>p
```

The expression register is useful for dynamic text generation and simple calculations.

# 🗁 Insert Register Contents in Insert Mode

Registers can also be inserted directly while editing text.

Press:

```text
Ctrl-r
```

Then enter the register name.

Examples:

```text
Ctrl-r a
```

Insert the contents of register `a`.

```text
Ctrl-r +
```

Insert system clipboard contents.

```text
Ctrl-r =
```

Evaluate an expression and insert its result.

For example:

1. Enter Insert mode.
2. Type `Today:`.
3. Press `Ctrl-r =`.
4. Enter `strftime('%Y-%m-%d')`.
5. Press Enter.

Vim inserts the formatted date.

# 🗁 Register Operations Summary

| Command | Description |
|---|---|
| `"ayy` | Yank current line into register `a` |
| `"ap` | Paste register `a` |
| `"Ayy` | Append current line to register `a` |
| `"bdd` | Delete current line into register `b` |
| `"0p` | Paste most recent explicit yank |
| `"1p` | Paste most recent numbered deletion |
| `"-p` | Paste small-delete register |
| `"_dd` | Delete without storing text |
| `"+yy` | Yank line to system clipboard |
| `"+p` | Paste system clipboard |
| `:registers` | List register contents |
| `Ctrl-r a` | Insert register `a` in Insert mode |
| `Ctrl-r +` | Insert clipboard contents in Insert mode |

# 🗁 Understanding Vim Macros

A macro is a recorded sequence of Vim commands that can be replayed.

Macros are stored in registers, using the same register system as text.

They are particularly useful for repetitive editing operations.

Examples of macro use cases:

* Formatting repeated lines.
* Adding prefixes or suffixes.
* Transforming structured text.
* Editing configuration files.
* Repeating complex navigation and editing operations.
* Applying consistent changes across multiple records.

# 🗁 Record a Macro

The `q` command starts and stops macro recording.

General syntax:

```vim
q{register}
```

Example:

```vim
qa
```

Start recording a macro into register `a`.

Perform the desired editing commands.

Stop recording:

```vim
q
```

The recorded sequence is now stored in register `a`.

# 🗁 Execute a Macro

Use `@` followed by the register name.

```vim
@a
```

Execute the macro stored in register `a`.

Repeat the last executed macro:

```vim
@@
```

Execute a macro from another register:

```vim
@b
```

# 🗁 Repeat a Macro Multiple Times

You can use a numeric count before the macro command.

Example:

```vim
10@a
```

Execute the macro in register `a` ten times.

This is useful when applying the same transformation to multiple lines.

The macro should be designed to leave the cursor in a predictable position for repeated execution.

# 🗁 Example: Add a Prefix to Multiple Lines

Suppose the file contains:

```text
apple
banana
orange
mango
```

Goal:

```text
fruit: apple
fruit: banana
fruit: orange
fruit: mango
```

Position the cursor on the first line.

Start recording:

```vim
qa
```

Perform the editing operations:

```vim
Ifruit: <Esc>j
```

Stop recording:

```vim
q
```

Replay the macro for the remaining lines:

```vim
3@a
```

The macro inserts the prefix and moves down one line each time.

# 🗁 Example: Add a Suffix to Multiple Lines

Suppose the file contains:

```text
alpha
beta
gamma
```

Goal:

```text
alpha;
beta;
gamma;
```

Position the cursor on the first line.

Start recording:

```vim
qa
```

Append the suffix and move down:

```vim
A;<Esc>j
```

Stop recording:

```vim
q
```

Execute the macro for the remaining lines:

```vim
2@a
```

# 🗁 Example: Transform Structured Data

Input:

```text
name: John
name: Sarah
name: David
```

Goal:

```text
user.name = "John";
user.name = "Sarah";
user.name = "David";
```

Record the transformation:

```vim
qa
```

Execute the following editing sequence:

```vim
0
f:
s/name:/user.name = "/
A";<Esc>
j
```

Stop recording:

```vim
q
```

Replay for the remaining lines:

```vim
2@a
```

This example demonstrates how macros can combine navigation, substitution, insertion, and cursor movement into a reusable operation.

# 🗁 Inspect Recorded Macros

Recorded macros are stored in registers.

Use:

```vim
:registers
```

Inspect a specific macro:

```vim
:registers a
```

The output displays the recorded sequence.

You can also inspect the register directly:

```vim
:echo @a
```

# 🗁 Execute a Macro from the Command Line

Vim provides the `:normal` command for executing Normal-mode commands.

Example:

```vim
:normal @a
```

Execute macro `a` from the current location.

Execute a macro on every line:

```vim
:%normal @a
```

This applies the macro to each line in the current buffer.

Be careful with macros that navigate between lines, because executing them separately on every line can produce unexpected results.

# 🗁 Execute Macros Across a Range

Use a line range with `:normal`.

Example:

```vim
:1,10normal @a
```

Execute macro `a` for lines 1 through 10.

Apply a macro to a selected visual range:

1. Select the required lines in Visual Line mode.
2. Enter command-line mode using `:`.
3. Vim inserts the selected range automatically.
4. Execute:

```vim
'<,'>normal @a
```

This applies the macro to the selected lines.

# 🗁 Execute Macros Across Matching Lines

Combine macros with global commands.

Example:

```vim
:g/TODO/normal @a
```

Execute macro `a` on lines containing `TODO`.

Another example:

```vim
:g/^ERROR/normal @a
```

Execute the macro on lines beginning with `ERROR`.

This is useful for applying transformations to selected records in logs or configuration files.

# 🗁 Edit a Macro Manually

Because macros are stored in registers, you can modify them using register assignment.

Example:

```vim
:let @a = 'Iprefix: '
```

This replaces register `a` with the specified Normal-mode command sequence.

Execute it:

```vim
@a
```

You can also append commands:

```vim
:let @a .= 'A;'
```

The `.=` operator appends to the existing register contents.

For complex macros, recording the sequence interactively is often easier than manually constructing the register value.

# 🗁 Recursive and Nested Macros

A macro can execute another macro.

For example, register `a` can contain a command that invokes register `b`.

Conceptually:

```text
Macro A
  ├── Perform navigation
  ├── Execute Macro B
  └── Continue editing
```

This allows reusable macro components.

However, recursive macro execution can cause infinite loops if a macro invokes itself without a terminating condition.

Use nested macros only when the execution flow is predictable.

# 🗁 Macro Recording Workflow

```mermaid
flowchart TD
    A["Position cursor"] --> B["Start recording: qa"]
    B --> C["Perform editing commands"]
    C --> D["Stop recording: q"]
    D --> E["Inspect register"]
    E --> F{"Macro correct?"}
    F -->|"No"| G["Record or modify macro"]
    G --> E
    F -->|"Yes"| H["Execute: @a"]
    H --> I{"More repetitions?"}
    I -->|"Yes"| J["Execute count or @@"]
    J --> I
    I -->|"No"| K["Review and save changes"]
```

# 🗁 Useful Macro Techniques

**Repeat the previous macro**

```vim
@@
```

**Execute a macro 20 times**

```vim
20@a
```

**Execute a macro on the current line**

```vim
:.normal @a
```

**Execute a macro on the entire file**

```vim
:%normal @a
```

**Execute a macro on a line range**

```vim
:5,20normal @a
```

**Execute a macro on matching lines**

```vim
:g/ERROR/normal @a
```

**Inspect the macro**

```vim
:registers a
```

# 🗁 Common Register and Macro Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Pasting the wrong text | The unnamed register may contain a recent deletion | Use `"0p` for the most recent explicit yank |
| Overwriting a named register | Lowercase register recording replaces its contents | Use uppercase register names to append |
| Losing copied text | A normal delete may update the unnamed register | Use the black-hole register when appropriate |
| Macro stops unexpectedly | The recorded sequence may depend on cursor position or file contents | Test the macro before large-scale execution |
| Macro edits incorrect lines | Navigation assumptions do not match the file structure | Use predictable cursor movement |
| Repeating the wrong macro | The last executed macro may differ from the expected one | Use the explicit `@register` command |
| Clipboard does not work | Vim may lack clipboard support | Check `:version` and `has('clipboard')` |
| Macro creates repeated errors | The macro may not be safe to replay from its resulting cursor position | Record and test a complete repeatable unit |

# 🗁 Best Practices

* Use named registers to preserve multiple pieces of text.
* Use register `0` when you need the most recent explicitly yanked text.
* Use the black-hole register to delete text without replacing useful register contents.
* Use clipboard registers when transferring text between Vim and other applications.
* Inspect register contents before using unfamiliar macros.
* Record macros from a predictable starting position.
* Test macros on a small sample before applying them to an entire file.
* Use numeric counts for controlled repetition.
* Prefer explicit register references when the unnamed register may change.
* Keep macro operations simple and deterministic.
* Save important work before executing complex bulk transformations.

# 🗁 Practice Exercises

1. Yank a line into register `a` and paste it elsewhere.
2. Store two different lines in registers `a` and `b`.
3. Append a line to register `a` using uppercase `A`.
4. Inspect all registers using `:registers`.
5. Delete a line into register `b` and retrieve it.
6. Compare the behavior of `p` and `"0p`.
7. Delete text using the black-hole register.
8. Copy and paste text using the system clipboard.
9. Insert the current filename using `"%p`.
10. Insert the current date using the expression register.
11. Record a macro that adds a prefix to multiple lines.
12. Record a macro that appends a semicolon to every line.
13. Execute a macro ten times.
14. Apply a macro to a selected line range.
15. Apply a macro to lines matching a search pattern.
16. Inspect and modify a recorded macro.

# 🗁 Further Reading

* Vim help: `:help registers`
* Vim help: `:help quote`
* Vim help: `:help quote0`
* Vim help: `:help quote_`
* Vim help: `:help clipboard`
* Vim help: `:help expression-register`
* Vim help: `:help recording`
* Vim help: `:help complex-repeat`
* Vim help: `:help @`
* Vim help: `:help :normal`
* Vim help: `:help :global`
