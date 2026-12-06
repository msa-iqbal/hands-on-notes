# Vim Modes

Vim is a modal text editor. Its behavior changes depending on the active editing mode.

Unlike conventional editors, where keyboard input primarily inserts text, Vim uses different modes for navigation, editing, selection, and command execution.

Understanding modes is essential because nearly every Vim operation depends on the current mode.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* How Vim's modal editing system works.
* The purpose of each major Vim mode.
* How to switch between modes.
* How to use Normal mode for navigation and editing.
* How to insert and modify text.
* How to select text using Visual mode.
* How to execute Ex commands.
* How to use Replace mode.
* How to identify the active mode.
* How to combine modes with practical editing workflows.

# 🗁 Understanding Modal Editing

Vim separates editing operations into different modes.

Each mode assigns a different meaning to keyboard input.

For example, pressing `d` behaves differently depending on the active mode:

* In Normal mode, `d` begins a delete operation.
* In Insert mode, `d` inserts the character `d`.
* In Visual mode, `d` deletes the selected text.

This separation allows Vim to provide powerful editing operations without requiring numerous modifier-key combinations.

### 🖆 Major Vim Modes

| Mode | Purpose |
|---|---|
| Normal mode | Navigation and editing operations |
| Insert mode | Inserting text |
| Visual mode | Selecting text |
| Select mode | Selection using character input |
| Command-line mode | Executing Ex commands and searches |
| Replace mode | Replacing existing characters |

### 🖆 Mode Transition Overview

```mermaid id="m4j8qs"
flowchart TD
    A[Start Vim] --> B[Normal Mode]
    B -->|i, a, o| C[Insert Mode]
    B -->|v, V, Ctrl+v| D[Visual Mode]
    B -->|R| E[Replace Mode]
    B -->|:| F[Command-line Mode]
    C -->|Esc| B
    D -->|Esc| B
    E -->|Esc| B
    F -->|Enter then Esc| B
    D -->|Ctrl+g| G[Select Mode]
    G -->|Esc| B
```

# 🗁 Normal Mode

Normal mode is Vim's primary operating mode.

It is used for:

* Moving the cursor.
* Deleting text.
* Copying and pasting.
* Changing text.
* Repeating operations.
* Executing editing commands.
* Switching to other modes.

When Vim starts, it normally opens in Normal mode.

### 🖆 Enter Normal Mode

Press:

```text
Esc
```

You can press `Esc` whenever you need to return to Normal mode from another mode.

### 🖆 Navigation Commands

| Key | Action |
|---|---|
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `w` | Move to the beginning of the next word |
| `b` | Move to the beginning of the previous word |
| `e` | Move to the end of the current or next word |
| `0` | Move to the first column |
| `^` | Move to the first non-blank character |
| `$` | Move to the end of the line |
| `gg` | Move to the first line |
| `G` | Move to the last line |

### 🖆 Editing Commands

| Command | Action |
|---|---|
| `x` | Delete character under cursor |
| `dd` | Delete current line |
| `yy` | Copy current line |
| `p` | Paste after cursor |
| `P` | Paste before cursor |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `.` | Repeat the previous change |

### 🖆 Combining Commands

Vim supports combining operators, counts, and motions.

General structure:

```text
[count] operator [count] motion
```

Examples:

```vim
dw
```

Delete from the cursor to the beginning of the next word.

```vim
d3w
```

Delete three words.

```vim
3dd
```

Delete three lines.

```vim
y2w
```

Copy two words.

```vim
c$
```

Change text from the cursor to the end of the line.

The combination of operators and motions is one of Vim's most important concepts.

# 🗁 Insert Mode

Insert mode allows you to enter and modify text directly.

When Insert mode is active, most ordinary keyboard characters are inserted into the current buffer.

### 🖆 Enter Insert Mode

Press:

```text
i
```

The cursor remains at its current position, and new text is inserted before it.

### 🖆 Insert Mode Commands

| Command | Action |
|---|---|
| `i` | Insert before cursor |
| `I` | Insert at beginning of line |
| `a` | Append after cursor |
| `A` | Append at end of line |
| `o` | Open a new line below |
| `O` | Open a new line above |
| `s` | Delete character and enter Insert mode |
| `S` | Delete current line and enter Insert mode |
| `gi` | Return to the previous insertion position and enter Insert mode |

### 🖆 Insert Before Cursor

Suppose the line contains:

```text
Hello World
```

Place the cursor on `W` and press:

```vim
i
```

Type:

```text
Beautiful 
```

The result becomes:

```text
Hello Beautiful World
```

### 🖆 Append After Cursor

Place the cursor on `Hello` and press:

```vim
a
```

New text will be inserted immediately after the cursor character.

### 🖆 Insert at Line Beginning

Press:

```vim
I
```

Vim moves to the first non-blank character and enters Insert mode.

### 🖆 Append at Line End

Press:

```vim
A
```

Vim moves to the end of the line and enters Insert mode.

### 🖆 Open a New Line

Create a new line below:

```vim
o
```

Create a new line above:

```vim
O
```

Both commands enter Insert mode automatically.

### 🖆 Return to Normal Mode

Press:

```text
Esc
```

This ends text insertion and returns to Normal mode.

# 🗁 Visual Mode

Visual mode allows you to select text before performing operations.

It is useful for:

* Deleting selected text.
* Copying selected text.
* Replacing selected text.
* Indenting blocks.
* Applying operations to multiple lines.
* Manipulating rectangular text regions.

### 🖆 Visual Mode Types

| Command | Mode | Selection |
|---|---|---|
| `v` | Character-wise Visual | Individual characters |
| `V` | Line-wise Visual | Complete lines |
| `Ctrl+v` | Block-wise Visual | Rectangular text regions |

### 🖆 Character-wise Visual Mode

Press:

```vim
v
```

Move the cursor to expand or reduce the selection.

Example:

```text
const message = "Hello World";
      ^^^^^^^^^
```

The selected characters can be copied or deleted.

Common operations:

| Command | Action |
|---|---|
| `y` | Copy selection |
| `d` | Delete selection |
| `c` | Change selection |
| `>` | Indent selection |
| `<` | Remove indentation |
| `~` | Toggle character case |

### 🖆 Line-wise Visual Mode

Press:

```vim
V
```

This selects the current line.

Move up or down to select additional lines.

Example:

```text
const user = {
  name: "Alex",
  role: "Developer"
};
```

If the cursor is on the first line and you press `V`, the complete line becomes selected.

Press `j` to include the next line.

### 🖆 Block-wise Visual Mode

Press:

```vim
Ctrl + v
```

This selects a rectangular region.

Example:

```text
name     email
Alex     alex@example.com
John     john@example.com
Sarah    sarah@example.com
```

A block selection can select a vertical column of text across multiple lines.

This is useful for:

* Editing aligned configuration values.
* Removing repeated prefixes.
* Inserting text at multiple line positions.
* Modifying tabular text.

### 🖆 Visual Mode Operations

| Command | Action |
|---|---|
| `y` | Yank selected text |
| `d` | Delete selected text |
| `c` | Change selected text |
| `p` | Replace selection with register contents |
| `>` | Indent selected lines |
| `<` | Unindent selected lines |
| `=` | Apply indentation formatting |
| `u` | Convert selection to lowercase |
| `U` | Convert selection to uppercase |
| `Esc` | Return to Normal mode |

# 🗁 Select Mode

Select mode is related to Visual mode, but its behavior is different.

In Visual mode, pressing ordinary characters generally executes Normal-mode editing commands.

In Select mode, typing printable characters replaces the selected text.

### 🖆 Enter Select Mode

Visual mode can be converted into Select mode using:

```vim
Ctrl + g
```

Another way to enter Select mode is through the Select-mode commands:

| Command | Action |
|---|---|
| `gh` | Select the character under the cursor |
| `gH` | Select the current line |
| `g<C-h>` | Select a block |

### 🖆 Select Mode Example

Suppose the text is:

```text
Hello World
```

Select `World`, then enter Select mode.

Type:

```text
Vim
```

The selected text is replaced:

```text
Hello Vim
```

Press `Esc` to return to Normal mode.

Select mode is less commonly used than Visual mode, but it is useful when you want selection followed by direct replacement.

# 🗁 Command-line Mode

Command-line mode allows you to execute Ex commands and search operations.

It is used for:

* Saving files.
* Opening files.
* Quitting Vim.
* Searching and replacing.
* Configuring editor options.
* Executing external commands.
* Managing buffers and windows.

### 🖆 Enter Command-line Mode

Press:

```text
:
```

The command prompt appears at the bottom of the editor.

Example:

```vim
:w
```

This saves the current file.

### 🖆 Common Ex Commands

| Command | Purpose |
|---|---|
| `:w` | Save current file |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `:e file.txt` | Open a file |
| `:set number` | Enable line numbers |
| `:set nonumber` | Disable line numbers |
| `:pwd` | Show current working directory |
| `:help` | Open documentation |
| `:!command` | Execute an external command |

### 🖆 Execute a Search

Press:

```text
/
```

Enter a search pattern and press `Enter`.

Example:

```vim
/function
```

This searches forward for `function`.

Search backward using:

```text
?
```

Example:

```vim
?function
```

### 🖆 Return to Normal Mode

Press:

```text
Esc
```

# 🗁 Replace Mode

Replace mode overwrites existing characters instead of inserting new characters.

It is useful when correcting fixed-width text or replacing existing content character by character.

### 🖆 Enter Replace Mode

Press:

```vim
R
```

Type new characters to overwrite existing text.

Example:

Original:

```text
Hello World
```

Place the cursor at `World`, enter Replace mode, and type:

```text
Vim
```

The result becomes:

```text
Hello Vimd
```

The remaining original character is preserved because only three characters were overwritten.

### 🖆 Replace a Single Character

Press:

```vim
r
```

Then type one replacement character.

Example:

```text
cat
```

Place the cursor on `c` and press:

```vim
r
```

Then type:

```text
b
```

Result:

```text
bat
```

### 🖆 Replace Mode Commands

| Command | Action |
|---|---|
| `r` | Replace one character |
| `R` | Enter Replace mode |
| `Esc` | Return to Normal mode |

# 🗁 Insert and Replace Mode Differences

Insert mode and Replace mode both accept keyboard input, but their behavior differs.

| Feature | Insert Mode | Replace Mode |
|---|---|---|
| Enter command | `i` | `R` |
| Existing text | Preserved and shifted | Overwritten |
| New characters | Inserted | Replace existing characters |
| Backspace | Removes inserted text | Reverts replaced text where supported by the current editing state |
| Exit | `Esc` | `Esc` |

### 🖆 Example Comparison

Original text:

```text
Developer
```

Insert mode:

```text
```

Place the cursor before `Developer`, press `i`, and type `Senior`.

Result:

```text
Senior Developer
```

Replace mode:

Place the cursor at the beginning, press `R`, and type `Engineer`.

Result:

```text
Engineerer
```

The remaining original characters are not automatically deleted.

# 🗁 Identifying the Current Mode

Knowing the active mode prevents accidental editing.

### 🖆 Show Mode in the Status Line

Run:

```vim
:set showmode
```

Vim displays mode information when applicable.

Typical indicators include:

| Indicator | Mode |
|---|---|
| `-- INSERT --` | Insert mode |
| `-- REPLACE --` | Replace mode |
| `-- VISUAL --` | Character-wise Visual mode |
| `-- VISUAL LINE --` | Line-wise Visual mode |
| `-- VISUAL BLOCK --` | Block-wise Visual mode |
| `-- SELECT --` | Select mode |

The exact display depends on the Vim version, configuration, and interface.

### 🖆 Display Mode Programmatically

Vim exposes the current mode through the `mode()` function.

Example:

```vim
:echo mode()
```

Common results:

| Result | Meaning |
|---|---|
| `n` | Normal mode |
| `i` | Insert mode |
| `v` | Character-wise Visual mode |
| `V` | Line-wise Visual mode |
| `^V` | Block-wise Visual mode |
| `R` | Replace mode |
| `c` | Command-line mode |
| `s` | Select mode |

The function returns a short mode identifier, which is useful in Vimscript and custom status-line configurations.

# 🗁 Practical Mode Switching Workflows

Understanding individual modes is only the beginning. Effective Vim usage involves switching between modes naturally.

### 🖆 Edit an Existing Line

Start with:

```text
const message = "Hello";
```

Workflow:

1. Start in Normal mode.
2. Move to the end of the line using `$`.
3. Press `a`.
4. Insert a semicolon or additional text as needed.
5. Press `Esc`.
6. Save with `:w`.

### 🖆 Replace a Selected Word

Start with:

```text
const username = "guest";
```

Workflow:

1. Place the cursor on `username`.
2. Press `viw` to select the word.
3. Press `c` to change it.
4. Type `userName`.
5. Press `Esc`.

Result:

```text
const userName = "guest";
```

### 🖆 Edit Multiple Lines

Start with:

```text
const first = 1;
const second = 2;
const third = 3;
```

Workflow:

1. Move to the first line.
2. Press `V`.
3. Move down twice using `j`.
4. Press `>` to indent all selected lines.
5. Press `Esc`.

### 🖆 Mode Switching Sequence

```mermaid id="r9u0cx"
sequenceDiagram
    participant U as Developer
    participant V as Vim

    U->>V: Open file
    V-->>U: Normal Mode
    U->>V: Press i
    V-->>U: Insert Mode
    U->>V: Type text
    U->>V: Press Esc
    V-->>U: Normal Mode
    U->>V: Press v
    V-->>U: Visual Mode
    U->>V: Select text and press y
    V-->>U: Normal Mode
    U->>V: Press :
    V-->>U: Command-line Mode
    U->>V: Enter w and press Enter
    V-->>U: File Saved
```

# 🗁 Common Mode-Related Mistakes

### 🖆 Typing Commands as Text

**Problem:** Pressing `dd` inserts unexpected text or does not delete a line.

**Cause:** Vim is currently in Insert mode.

**Solution:** Press `Esc` to return to Normal mode, then execute `dd`.

### 🖆 Cannot Enter Text

**Problem:** Typing letters moves the cursor or executes commands.

**Cause:** Vim is in Normal mode.

**Solution:** Press `i`, `a`, or another insertion command.

### 🖆 Selected Text Disappears

**Problem:** A selection disappears unexpectedly.

**Cause:** An operation was executed or Visual mode was canceled.

**Solution:** Use `u` to undo an unintended change, then recreate the selection.

### 🖆 Commands Do Not Execute

**Problem:** Typing `:w` inserts characters into the file.

**Cause:** Command-line mode was not entered.

**Solution:** Press `Esc`, then `:` and enter the command.

### 🖆 Unexpected Text Replacement

**Problem:** Existing characters are overwritten.

**Cause:** Vim is in Replace mode.

**Solution:** Press `Esc` and use Insert mode when text should be inserted without overwriting existing characters.

# 🗁 Best Practices

* Learn Normal mode before memorizing advanced commands.
* Return to Normal mode frequently.
* Use Visual mode for explicit text selection.
* Prefer operators and motions for precise editing.
* Use Insert mode only when you need to enter text.
* Learn the difference between `i`, `a`, `o`, and `O`.
* Use `Esc` whenever the current mode is uncertain.
* Enable `showmode` while learning.
* Practice mode switching with real source files.
* Avoid depending entirely on arrow keys and mouse navigation.

# 🗁 Practical Exercises

### 🖆 Exercise: Practice Normal and Insert Modes

Create a file containing:

```text
Hello
World
Vim
```

Requirements:

1. Insert a new line above `Hello`.
2. Append text after `World`.
3. Insert a new line below `Vim`.
4. Return to Normal mode.
5. Save the file.

### 🖆 Exercise: Practice Visual Modes

Create:

```text
JavaScript
TypeScript
Python
Go
Rust
```

Requirements:

1. Select `JavaScript` using character-wise Visual mode.
2. Copy the selection.
3. Select the `TypeScript` line using line-wise Visual mode.
4. Delete the selected line.
5. Use block-wise Visual mode to select a vertical region.

### 🖆 Exercise: Practice Replace Mode

Create:

```text
Developer
Engineer
Administrator
```

Requirements:

1. Replace a single character using `r`.
2. Replace multiple characters using `R`.
3. Compare the result with Insert mode.
4. Undo the changes.
5. Save the file.

### 🖆 Exercise: Practice Command-line Mode

Requirements:

1. Open a file.
2. Enable line numbers.
3. Display the current working directory.
4. Save the file under a different filename.
5. Open the new file.
6. Exit Vim.

### 🖆 Exercise: Mode Recognition

For each command, identify the mode required before execution:

| Command | Expected Mode |
|---|---|
| `dd` | Normal |
| `i` | Normal |
| `:w` | Command-line |
| `v` | Normal |
| `R` | Normal |
| `Ctrl+v` | Normal |
| `yy` | Normal |
| `Esc` | Any mode that supports returning to Normal mode |

# 🗁 Summary

Vim's modal editing system separates navigation, insertion, selection, replacement, and command execution.

The major modes are:

* **Normal mode:** Navigation and editing operations.
* **Insert mode:** Direct text insertion.
* **Visual mode:** Character, line, and block selection.
* **Select mode:** Selection with direct text replacement.
* **Command-line mode:** Ex commands and search operations.
* **Replace mode:** Overwriting existing characters.

Mastering mode transitions is fundamental to efficient Vim usage. Once these modes become familiar, advanced navigation, editing operators, registers, macros, and automation become significantly easier to learn.

# 🗁 Further Learning

* [Vim User Manual - Modes](https://vimhelp.org/usr_04.txt.html)
* [Vim Reference - Normal Mode](https://vimhelp.org/intro.txt.html)
* [Vim Reference - Insert Mode](https://vimhelp.org/insert.txt.html)
* [Vim Reference - Visual Mode](https://vimhelp.org/visual.txt.html)
* [Vim Reference - Command-line Mode](https://vimhelp.org/cmdline.txt.html)
* [Vim Built-in Tutorial](https://vimhelp.org/usr_01.txt.html)
