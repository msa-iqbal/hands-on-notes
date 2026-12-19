# Vim Shortcuts

Vim is a modal text editor designed for efficient keyboard-based text editing. Unlike conventional editors, Vim uses different modes for navigation, insertion, selection, and command execution.

Vim shortcuts combine commands, motions, operators, counts, and text objects to perform complex editing operations with minimal keystrokes.

This reference covers essential Vim shortcuts, editing commands, navigation, search, registers, buffers, windows, tabs, macros, and configuration.

# 🗁 Understanding Vim Modes

Vim uses several editing modes. Understanding these modes is essential before learning individual shortcuts.

| Mode | Description | How to Enter |
|---|---|---|
| Normal Mode | Navigate and execute editing commands | `Esc` |
| Insert Mode | Insert and modify text | `i`, `a`, `o`, `I`, `A`, `O` |
| Visual Mode | Select text character by character | `v` |
| Visual Line Mode | Select complete lines | `V` |
| Visual Block Mode | Select rectangular text regions | `Ctrl + V` |
| Command-Line Mode | Execute Ex commands and search operations | `:` or `/` or `?` |
| Replace Mode | Replace existing characters while typing | `R` |
| Select Mode | Select text for replacement or editing | `gh` or `gH` |

**Mode transition diagram:**

```mermaid
flowchart TD
    A[Normal Mode] -->|i, a, o| B[Insert Mode]
    A -->|v| C[Visual Mode]
    A -->|V| D[Visual Line Mode]
    A -->|Ctrl + V| E[Visual Block Mode]
    A -->|:| F[Command-Line Mode]
    A -->|R| G[Replace Mode]

    B -->|Esc| A
    C -->|Esc| A
    D -->|Esc| A
    E -->|Esc| A
    F -->|Enter or Esc| A
    G -->|Esc| A
```

# 🗁 Basic Navigation

Normal Mode provides commands for moving through files without using a mouse.

| Shortcut | Description |
|---|---|
| `h` | Move one character left |
| `j` | Move one line down |
| `k` | Move one line up |
| `l` | Move one character right |
| `w` | Move to the beginning of the next word |
| `W` | Move to the beginning of the next WORD |
| `b` | Move to the beginning of the previous word |
| `B` | Move to the beginning of the previous WORD |
| `e` | Move to the end of the current or next word |
| `E` | Move to the end of the current or next WORD |
| `0` | Move to the first column |
| `^` | Move to the first non-blank character |
| `$` | Move to the end of the line |
| `g_` | Move to the last non-blank character |
| `gg` | Move to the first line of the file |
| `G` | Move to the last line of the file |
| `nG` | Move to line number `n` |
| `:n` | Move to line number `n` |
| `H` | Move to the top visible screen line |
| `M` | Move to the middle visible screen line |
| `L` | Move to the bottom visible screen line |
| `%` | Jump between matching brackets or delimiters |
| `Ctrl + G` | Display file information and cursor position |

**Example:**

```vim
# Move to the beginning of the file
gg

# Move to the last line
G

# Move to line 50
50G

# Move to the first non-blank character
^

# Move to the end of the current line
$
```

**Word versus WORD:**

Vim distinguishes between a word and a WORD.

* A `word` consists of letters, digits, and underscores, or a sequence of non-blank characters separated by punctuation.
* A `WORD` consists of non-blank characters separated only by whitespace.

For example:

```text
hello-world developer
```

Using `w` may stop at punctuation boundaries, while `W` treats `hello-world` as one WORD.

# 🗁 Screen Navigation

These shortcuts move the viewport without requiring individual line navigation.

| Shortcut | Description |
|---|---|
| `Ctrl + F` | Scroll forward one full screen |
| `Ctrl + B` | Scroll backward one full screen |
| `Ctrl + D` | Scroll forward half a screen |
| `Ctrl + U` | Scroll backward half a screen |
| `Ctrl + E` | Scroll the window down one line |
| `Ctrl + Y` | Scroll the window up one line |
| `zz` | Center the current line vertically |
| `zt` | Move the current line to the top of the screen |
| `zb` | Move the current line to the bottom of the screen |

# 🗁 Insert Mode Shortcuts

Insert Mode allows direct text entry.

| Shortcut | Description |
|---|---|
| `i` | Insert before the cursor |
| `I` | Insert at the first non-blank character of the line |
| `a` | Append after the cursor |
| `A` | Append at the end of the line |
| `o` | Open a new line below and enter Insert Mode |
| `O` | Open a new line above and enter Insert Mode |
| `s` | Delete the character under the cursor and enter Insert Mode |
| `S` | Delete the current line and enter Insert Mode |
| `C` | Change from the cursor to the end of the line |
| `cc` | Change the entire line |
| `gi` | Return to the position of the previous Insert Mode session |
| `Ctrl + H` | Delete the character before the cursor |
| `Ctrl + W` | Delete the previous word |
| `Ctrl + U` | Delete text back to the beginning of the inserted line |
| `Ctrl + T` | Increase indentation in Insert Mode |
| `Ctrl + D` | Decrease indentation in Insert Mode |
| `Ctrl + N` | Insert the next keyword completion |
| `Ctrl + P` | Insert the previous keyword completion |
| `Ctrl + X`, then `Ctrl + F` | Complete a filename |
| `Ctrl + X`, then `Ctrl + L` | Complete a whole line |

**Example:**

```vim
# Enter Insert Mode before the cursor
i

# Append at the end of the current line
A

# Open a new line below
o

# Open a new line above
O

# Return to Normal Mode
Esc
```

# 🗁 Deleting Text

Vim uses deletion commands in Normal Mode.

| Shortcut | Description |
|---|---|
| `x` | Delete the character under the cursor |
| `X` | Delete the character before the cursor |
| `dw` | Delete from the cursor to the beginning of the next word |
| `de` | Delete through the end of the current word |
| `db` | Delete backward to the beginning of the previous word |
| `dW` | Delete to the beginning of the next WORD |
| `dd` | Delete the current line |
| `D` | Delete from the cursor to the end of the line |
| `d0` | Delete from the cursor to the first column |
| `d^` | Delete from the cursor to the first non-blank character |
| `d$` | Delete from the cursor to the end of the line |
| `dG` | Delete from the current line to the end of the file |
| `dgg` | Delete from the current line to the beginning of the file |
| `diw` | Delete the word under the cursor |
| `daw` | Delete the word under the cursor, including surrounding whitespace |
| `di"` | Delete text inside double quotes |
| `di(` | Delete text inside parentheses |
| `di{` | Delete text inside braces |

**Example:**

```vim
# Delete one character
x

# Delete the current line
dd

# Delete three lines
3dd

# Delete a word
dw

# Delete the word under the cursor
diw

# Delete everything from the cursor to the end of the line
D
```

# 🗁 Copying and Pasting

Vim uses the terms *yank* and *put* for copying and pasting text.

| Shortcut | Description |
|---|---|
| `yy` | Yank the current line |
| `Y` | Yank the current line |
| `yw` | Yank from the cursor to the beginning of the next word |
| `yiw` | Yank the word under the cursor |
| `y$` | Yank from the cursor to the end of the line |
| `y0` | Yank from the cursor to the beginning of the line |
| `yG` | Yank from the current line to the end of the file |
| `ygg` | Yank from the current line to the beginning of the file |
| `p` | Put yanked or deleted text after the cursor or below the current line |
| `P` | Put yanked or deleted text before the cursor or above the current line |
| `gp` | Put text after the cursor and leave the cursor after the inserted text |
| `gP` | Put text before the cursor and leave the cursor after the inserted text |

**Example:**

```vim
# Copy the current line
yy

# Paste below
p

# Paste above
P

# Copy three lines
3yy

# Copy the word under the cursor
yiw

# Paste the copied word
p
```

# 🗁 Changing and Replacing Text

Vim provides commands for modifying existing text.

| Shortcut | Description |
|---|---|
| `r` | Replace one character |
| `R` | Enter Replace Mode |
| `cw` | Change from the cursor to the beginning of the next word |
| `ce` | Change through the end of the current word |
| `ciw` | Change the word under the cursor |
| `caw` | Change the word under the cursor, including surrounding whitespace |
| `cc` | Change the entire line |
| `C` | Change from the cursor to the end of the line |
| `c$` | Change to the end of the line |
| `c0` | Change to the beginning of the line |
| `ci"` | Change text inside double quotes |
| `ci(` | Change text inside parentheses |
| `ci{` | Change text inside braces |
| `~` | Toggle the case of the character under the cursor |
| `guw` | Convert a word to lowercase |
| `gUw` | Convert a word to uppercase |
| `g~~` | Toggle the case of the current line |
| `gUU` | Convert the current line to uppercase |
| `guu` | Convert the current line to lowercase |

**Example:**

```vim
# Replace one character
r

# Change the current word
ciw

# Change the entire line
cc

# Convert the current line to uppercase
gUU

# Convert the current line to lowercase
guu

# Toggle the character case
~
```

# 🗁 Undo and Redo

Vim maintains an undo history for text modifications.

| Shortcut | Description |
|---|---|
| `u` | Undo the last change |
| `Ctrl + R` | Redo the undone change |
| `U` | Restore the current line to its state before the latest change to that line |
| `.` | Repeat the last change |
| `:earlier 5m` | Restore the buffer to a state from approximately five minutes earlier |
| `:later 5m` | Move forward in the undo history by approximately five minutes |

**Example:**

```vim
# Undo
u

# Redo
Ctrl + R

# Repeat the last change
.

# Go back approximately five minutes
:earlier 5m

# Move forward approximately five minutes
:later 5m
```

The `U` command is not the same as a general multi-step undo. For ordinary undo and redo operations, use `u` and `Ctrl + R`.

# 🗁 Visual Selection Shortcuts

Visual Mode allows you to select text before performing operations.

| Shortcut | Description |
|---|---|
| `v` | Enter character-wise Visual Mode |
| `V` | Enter line-wise Visual Mode |
| `Ctrl + V` | Enter block-wise Visual Mode |
| `gv` | Reselect the previous visual selection |
| `o` | Move the cursor to the opposite end of the selection |
| `O` | Move to the opposite corner of a block selection |
| `y` | Yank selected text |
| `d` | Delete selected text |
| `c` | Change selected text |
| `>` | Increase indentation |
| `<` | Decrease indentation |
| `~` | Toggle case |
| `u` | Convert selected text to lowercase |
| `U` | Convert selected text to uppercase |
| `J` | Join selected lines |

**Example:**

```vim
# Select characters
v

# Select complete lines
V

# Select a rectangular block
Ctrl + V

# Copy the selection
y

# Delete the selection
d

# Indent the selected lines
>

# Decrease indentation
<
```

# 🗁 Visual Block Editing

Visual Block Mode is particularly useful for editing multiple lines at once.

**Example: Add a comment marker to multiple lines**

```text
Before:

const name = "Alex";
const age = 25;
const role = "Developer";

After:

// const name = "Alex";
// const age = 25;
// const role = "Developer";
```

Procedure:

1. Move the cursor to the first character of the first line.
2. Press `Ctrl + V`.
3. Use `j` to select the same column across multiple lines.
4. Press `I` to insert at the beginning of the block.
5. Type `//`.
6. Press `Esc` to apply the insertion to all selected lines.

**Other useful block operations:**

| Shortcut | Description |
|---|---|
| `Ctrl + V` | Start Visual Block Mode |
| `I` | Insert text at the beginning of the selected block |
| `A` | Append text at the end of the selected block |
| `d` | Delete the selected block |
| `c` | Change the selected block |
| `r` | Replace selected characters with one character |
| `~` | Toggle case in the selected block |

# 🗁 Search and Navigation

Vim provides forward and backward search operations.

| Shortcut | Description |
|---|---|
| `/pattern` | Search forward for a pattern |
| `?pattern` | Search backward for a pattern |
| `n` | Move to the next search match |
| `N` | Move to the previous search match |
| `*` | Search forward for the word under the cursor |
| `#` | Search backward for the word under the cursor |
| `g*` | Search forward for a partial match of the word under the cursor |
| `g#` | Search backward for a partial match |
| `f<char>` | Find the next occurrence of a character on the current line |
| `F<char>` | Find the previous occurrence of a character on the current line |
| `t<char>` | Move until just before the next occurrence of a character |
| `T<char>` | Move until just after the previous occurrence of a character |
| `;` | Repeat the last character-search command in the same direction |
| `,` | Repeat the last character-search command in the opposite direction |

**Example:**

```vim
# Search forward for a word
/error

# Search backward
?error

# Find the next occurrence
n

# Find the previous occurrence
N

# Search for the word under the cursor
*

# Find the next occurrence of a character
fa

# Move until just before the next comma
t,
```

# 🗁 Search and Replace

Vim supports powerful search-and-replace operations through Ex commands.

**Basic syntax:**

```vim
:[range]s/pattern/replacement/[flags]
```

| Command | Description |
|---|---|
| `:s/old/new/` | Replace the first occurrence in the current line |
| `:s/old/new/g` | Replace all occurrences in the current line |
| `:%s/old/new/g` | Replace all occurrences in the entire file |
| `:%s/old/new/gc` | Confirm every replacement |
| `:10,20s/old/new/g` | Replace all occurrences between lines 10 and 20 |
| `:.,$s/old/new/g` | Replace from the current line to the end of the file |
| `:1,.s/old/new/g` | Replace from the first line to the current line |
| `:%s/old/new/gi` | Replace all occurrences, ignoring case |
| `:%s/old/new/gI` | Replace all occurrences, matching case |

**Examples:**

```vim
# Replace the first occurrence on the current line
:s/old/new/

# Replace every occurrence on the current line
:s/old/new/g

# Replace throughout the file
:%s/old/new/g

# Confirm each replacement
:%s/old/new/gc

# Replace without case sensitivity
:%s/old/new/gi

# Replace within selected lines
:10,20s/old/new/g
```

# 🗁 Working with Multiple Files

Vim provides buffers for managing multiple open files.

| Command | Description |
|---|---|
| `:e filename` | Open a file |
| `:enew` | Create a new empty buffer |
| `:ls` | List open buffers |
| `:buffers` | Display buffer information |
| `:bnext` | Move to the next buffer |
| `:bprevious` | Move to the previous buffer |
| `:bfirst` | Move to the first buffer |
| `:blast` | Move to the last buffer |
| `:b number` | Switch to a buffer by number |
| `:b filename` | Switch to a buffer by filename |
| `:bd` | Delete the current buffer |
| `:bd!` | Delete the current buffer without saving changes |
| `:wall` | Write all modified buffers |
| `:qall` | Quit all windows |
| `:qall!` | Quit all windows without saving changes |
| `:wqa` | Save all modified buffers and quit |

**Example:**

```vim
# Open another file
:e app.js

# List buffers
:ls

# Move to the next buffer
:bnext

# Move to the previous buffer
:bprevious

# Save all modified buffers
:wall
```

A buffer is Vim's in-memory representation of a file or editing content. Multiple buffers can exist independently of the windows displaying them.

# 🗁 Window Management

Vim supports splitting the editor into multiple windows.

| Command | Description |
|---|---|
| `:split` | Split the current window horizontally |
| `:sp filename` | Open a file in a horizontal split |
| `:vsplit` | Split the current window vertically |
| `:vs filename` | Open a file in a vertical split |
| `Ctrl + W`, then `h` | Move to the left window |
| `Ctrl + W`, then `j` | Move to the window below |
| `Ctrl + W`, then `k` | Move to the window above |
| `Ctrl + W`, then `l` | Move to the right window |
| `Ctrl + W`, then `w` | Move to the next window |
| `Ctrl + W`, then `W` | Move to the previous window |
| `Ctrl + W`, then `q` | Close the current window |
| `Ctrl + W`, then `c` | Close the current window |
| `Ctrl + W`, then `o` | Close all other windows |
| `Ctrl + W`, then `=` | Make windows equal in size |
| `Ctrl + W`, then `+` | Increase current window height |
| `Ctrl + W`, then `-` | Decrease current window height |
| `Ctrl + W`, then `>` | Increase current window width |
| `Ctrl + W`, then `<` | Decrease current window width |

**Example:**

```vim
# Horizontal split
:split

# Vertical split
:vsplit

# Open a file in a vertical split
:vsplit app.js

# Move to the right window
Ctrl + W, then l

# Equalize window sizes
Ctrl + W, then =
```

# 🗁 Tab Management

Vim supports tab pages containing one or more windows.

| Command | Description |
|---|---|
| `:tabnew` | Open a new tab page |
| `:tabnew filename` | Open a file in a new tab page |
| `:tabnext` | Move to the next tab page |
| `:tabprevious` | Move to the previous tab page |
| `:tabfirst` | Move to the first tab page |
| `:tablast` | Move to the last tab page |
| `:tabclose` | Close the current tab page |
| `:tabonly` | Close all other tab pages |
| `gt` | Move to the next tab page |
| `gT` | Move to the previous tab page |
| `2gt` | Move to tab page number 2 |
| `:tabmove 0` | Move the current tab page to the first position |

**Example:**

```vim
# Create a new tab
:tabnew

# Open a file in a new tab
:tabnew app.js

# Move to the next tab
gt

# Move to the previous tab
gT

# Close the current tab
:tabclose
```

# 🗁 Saving and Exiting

Vim uses Ex commands for saving files and closing the editor.

| Command | Description |
|---|---|
| `:w` | Save the current file |
| `:w filename` | Save the current buffer to another filename |
| `:wa` | Save all modified buffers |
| `:q` | Quit the current window |
| `:q!` | Quit without saving changes |
| `:wq` | Save and quit |
| `:x` | Save if modified and quit |
| `ZZ` | Save the current file if modified and quit |
| `ZQ` | Quit without saving |
| `:qa` | Quit all windows |
| `:qa!` | Quit all windows without saving |
| `:wqa` | Save all modified buffers and quit |

**Common workflow:**

```vim
# Save changes
:w

# Save and exit
:wq

# Exit without saving
:q!

# Save and exit if modified
:x

# Save all files and exit
:wqa
```

# 🗁 Working with Registers

Registers store text that can be copied, deleted, and pasted.

| Register | Description |
|---|---|
| `"` | Unnamed register |
| `0` | Last yanked text |
| `1` to `9` | Numbered delete registers |
| `a` to `z` | Named registers |
| `A` to `Z` | Append to named registers |
| `+` | System clipboard register when supported |
| `*` | Primary selection register on supported systems |
| `_` | Black-hole register |
| `:` | Most recent command-line command |
| `/` | Most recent search pattern |

**Examples:**

```vim
# Yank the current line into register a
"ayy

# Paste from register a
"ap

# Append the current line to register a
"Ayy

# Delete a line without overwriting normal registers
"_dd

# Paste from the system clipboard
"+p

# Yank the current line to the system clipboard
"+yy
```

**Inspect register contents:**

```vim
:registers
```

or:

```vim
:reg
```

Clipboard registers require Vim to be built with clipboard support and the appropriate clipboard integration.

# 🗁 Macros and Recording

Vim macros record a sequence of commands and allow the sequence to be replayed.

| Shortcut | Description |
|---|---|
| `q{register}` | Start recording a macro into a register |
| `q` | Stop recording |
| `@{register}` | Execute a macro |
| `@@` | Repeat the most recently executed macro |
| `10@a` | Execute macro `a` ten times |

**Example:**

```vim
# Start recording into register a
qa

# Perform editing operations
I// 
Esc
j

# Stop recording
q

# Execute the macro
@a

# Execute it ten times
10@a
```

Macros are especially useful for repetitive edits across multiple lines.

# 🗁 Folding Shortcuts

Folding allows sections of a file to be collapsed and expanded.

| Shortcut | Description |
|---|---|
| `za` | Toggle fold under the cursor |
| `zo` | Open the fold under the cursor |
| `zc` | Close the fold under the cursor |
| `zR` | Open all folds |
| `zM` | Close all folds |
| `zj` | Move to the next fold |
| `zk` | Move to the previous fold |
| `zd` | Delete the fold under the cursor |
| `zE` | Eliminate all folds |

**Example:**

```vim
# Toggle a fold
za

# Open all folds
zR

# Close all folds
zM
```

Folding behavior depends on the configured `foldmethod`.

# 🗁 Indentation and Formatting

Vim provides commands for managing indentation and formatting text.

| Shortcut | Description |
|---|---|
| `>>` | Indent the current line |
| `<<` | Decrease indentation of the current line |
| `4>>` | Indent four lines |
| `4<<` | Decrease indentation of four lines |
| `=` | Auto-indent selected text or motion range |
| `gg=G` | Auto-indent the entire file |
| `==` | Auto-indent the current line |
| `gq` | Format text according to text-width settings |
| `gqap` | Format the current paragraph |
| `J` | Join the current line with the next line |
| `gJ` | Join lines without inserting or removing spaces |

**Example:**

```vim
# Indent current line
>>

# Decrease indentation
<<

# Auto-indent current line
==

# Auto-indent entire file
gg=G

# Join current line with the next line
J
```

# 🗁 Text Objects

Text objects allow Vim commands to operate on structured sections of text.

They are commonly used with operators such as `d`, `c`, and `y`.

| Text Object | Description |
|---|---|
| `iw` | Inner word |
| `aw` | A word including surrounding whitespace |
| `iW` | Inner WORD |
| `aW` | A WORD including surrounding whitespace |
| `is` | Inner sentence |
| `as` | A sentence including surrounding whitespace |
| `ip` | Inner paragraph |
| `ap` | A paragraph including surrounding whitespace |
| `i"` | Text inside double quotes |
| `a"` | Double-quoted text including delimiters |
| `i'` | Text inside single quotes |
| `a'` | Single-quoted text including delimiters |
| `i(` | Text inside parentheses |
| `a(` | Parentheses and their contents |
| `i[` | Text inside square brackets |
| `a[` | Square brackets and their contents |
| `i{` | Text inside braces |
| `a{` | Braces and their contents |
| `it` | Text inside an HTML or XML tag |
| `at` | HTML or XML tag block including tags |

**Example:**

```vim
# Delete the word under the cursor
diw

# Change the word under the cursor
ciw

# Yank text inside double quotes
yi"

# Delete text inside parentheses
di(

# Change an entire paragraph
cap
```

# 🗁 Combining Operators, Motions, and Counts

Vim commands follow a composable structure.

**General syntax:**

```text
[count] operator [count] motion
```

| Component | Description | Examples |
|---|---|---|
| Count | Number of repetitions | `3`, `5`, `10` |
| Operator | Operation to perform | `d`, `c`, `y`, `gU`, `gu` |
| Motion | Movement or text range | `w`, `$`, `G`, `}` |

**Examples:**

| Command | Description |
|---|---|
| `dw` | Delete one word |
| `3dw` | Delete three words |
| `d$` | Delete to the end of the line |
| `d3w` | Delete three words |
| `3dd` | Delete three lines |
| `y5j` | Yank the current line and five lines below |
| `c$` | Change to the end of the line |
| `gUiw` | Convert the current word to uppercase |
| `guap` | Convert the current paragraph to lowercase |

**Command execution flow:**

```mermaid
flowchart TD
    A[Start in Normal Mode] --> B[Optional Count]
    B --> C[Operator]
    C --> D[Motion or Text Object]
    D --> E[Execute Operation]
    E --> F[Return to Normal Mode]
```

For example, `d3w` means delete three words, while `3dw` also repeats the delete-word operation three times.

# 🗁 Marks and Jump Navigation

Marks allow you to save positions and return to them later.

| Shortcut or Command | Description |
|---|---|
| `ma` | Set local mark `a` |
| `'a` | Jump to the beginning of the line containing mark `a` |
| `` `a `` | Jump to the exact position of mark `a` |
| `:marks` | List available marks |
| `''` | Jump to the previous position before the latest jump |
| `` `` `` | Jump to the exact position before the latest jump |
| `Ctrl + O` | Move backward through the jump list |
| `Ctrl + I` | Move forward through the jump list |
| `:jumps` | Display the jump list |
| `:delmarks a` | Delete mark `a` |

**Example:**

```vim
# Set mark a
ma

# Move somewhere else
G

# Return to the line containing mark a
'a

# Return to the exact marked position
`a

# Navigate backward through jump history
Ctrl + O

# Navigate forward through jump history
Ctrl + I
```

Lowercase marks are local to a file. Uppercase marks can identify positions across files.

# 🗁 File and Directory Navigation

Vim provides commands for opening and navigating files.

| Command | Description |
|---|---|
| `:e filename` | Open a file |
| `:find filename` | Search for and open a file using the configured path |
| `:pwd` | Display the current working directory |
| `:cd directory` | Change the current working directory |
| `:lcd directory` | Change the working directory for the current window |
| `:tcd directory` | Change the working directory for the current tab page |
| `:Explore` | Open the file explorer |
| `:Sexplore` | Open the file explorer in a horizontal split |
| `:Vexplore` | Open the file explorer in a vertical split |
| `:Rexplore` | Return to the previous file explorer view |

The file explorer commands are provided by Vim's built-in netrw plugin when available.

# 🗁 Completion and Command Assistance

Vim provides completion features in Insert Mode.

| Shortcut | Description |
|---|---|
| `Ctrl + N` | Complete using the next matching keyword |
| `Ctrl + P` | Complete using the previous matching keyword |
| `Ctrl + X`, then `Ctrl + F` | Complete filenames |
| `Ctrl + X`, then `Ctrl + L` | Complete whole lines |
| `Ctrl + X`, then `Ctrl + O` | Complete using omnifunc |
| `Ctrl + X`, then `Ctrl + D` | Complete macro definitions |
| `Ctrl + X`, then `Ctrl + I` | Complete included files |
| `Ctrl + X`, then `Ctrl + K` | Complete using a dictionary |
| `Ctrl + X`, then `Ctrl + U` | Complete using a user-defined function |
| `Ctrl + X`, then `Ctrl + V` | Complete Vim command-line commands |

Completion availability depends on filetype settings, dictionaries, plugins, and configured completion functions.

# 🗁 Useful Vim Command-Line Commands

| Command | Description |
|---|---|
| `:set number` | Display line numbers |
| `:set nonumber` | Hide line numbers |
| `:set relativenumber` | Display relative line numbers |
| `:set norelativenumber` | Disable relative line numbers |
| `:set cursorline` | Highlight the current line |
| `:set hlsearch` | Highlight search matches |
| `:set nohlsearch` | Disable search highlighting |
| `:set ignorecase` | Ignore case in searches |
| `:set smartcase` | Use case-sensitive search when the pattern contains uppercase letters |
| `:set wrap` | Enable line wrapping |
| `:set nowrap` | Disable line wrapping |
| `:set expandtab` | Use spaces instead of tab characters |
| `:set tabstop=4` | Set the displayed width of a tab character |
| `:set shiftwidth=4` | Set indentation width |
| `:set softtabstop=4` | Set the number of spaces inserted or deleted by Tab and Backspace |
| `:set paste` | Enable paste mode |
| `:set nopaste` | Disable paste mode |
| `:set list` | Display invisible characters |
| `:set nolist` | Hide invisible characters |
| `:syntax on` | Enable syntax highlighting |
| `:filetype plugin indent on` | Enable filetype detection, plugins, and indentation |
| `:help` | Open Vim help |
| `:help command` | Open help for a specific command |

# 🗁 Vim Configuration

Vim uses a configuration file named `.vimrc` in the user's home directory.

**Common locations:**

| Operating System | Configuration File |
|---|---|
| Linux | `~/.vimrc` |
| macOS | `~/.vimrc` |
| Windows | `$HOME/_vimrc` or `$HOME/.vimrc`, depending on the installation |

**Example `.vimrc`:**

```vim
" Enable syntax highlighting
syntax on

" Enable filetype detection and plugins
filetype plugin indent on

" Show line numbers
set number

" Show relative line numbers
set relativenumber

" Highlight the current line
set cursorline

" Enable search highlighting
set hlsearch

" Ignore case in searches
set ignorecase

" Automatically enable case sensitivity when uppercase is used
set smartcase

" Enable incremental search
set incsearch

" Enable line wrapping
set wrap

" Use spaces instead of tabs
set expandtab

" Set indentation width
set tabstop=4
set shiftwidth=4
set softtabstop=4

" Enable automatic indentation
set autoindent

" Enable smart indentation
set smartindent

" Display matching brackets
set showmatch

" Use system clipboard when supported
set clipboard=unnamedplus

" Improve command-line completion
set wildmenu
set wildmode=longest:full,full

" Enable persistent undo
set undofile

" Set a reasonable undo directory
set undodir=~/.vim/undo//
```

Create the undo directory before enabling persistent undo:

```bash
mkdir -p ~/.vim/undo
```

Reload Vim configuration:

```vim
:source ~/.vimrc
```

# 🗁 Useful Vim Settings for Developers

| Setting | Purpose |
|---|---|
| `number` | Display line numbers |
| `relativenumber` | Display relative line numbers |
| `cursorline` | Highlight the current line |
| `expandtab` | Convert Tab input into spaces |
| `tabstop=4` | Set tab display width |
| `shiftwidth=4` | Set indentation width |
| `softtabstop=4` | Control Tab and Backspace behavior |
| `autoindent` | Preserve indentation from the previous line |
| `smartindent` | Apply basic language-aware indentation behavior |
| `hlsearch` | Highlight search matches |
| `incsearch` | Display matches while typing a search pattern |
| `ignorecase` | Ignore case during search |
| `smartcase` | Apply smart case-sensitive search |
| `wrap` | Wrap long lines |
| `colorcolumn=80` | Display a column guide at position 80 |
| `undofile` | Preserve undo history between sessions |
| `splitbelow` | Open horizontal splits below the current window |
| `splitright` | Open vertical splits to the right |

# 🗁 Troubleshooting Vim Shortcuts

| Problem | Possible Cause | Solution |
|---|---|---|
| Typing replaces existing text | Vim is in Replace Mode | Press `Esc` and enter Insert Mode using `i` |
| Arrow keys insert characters | Terminal or Vim compatibility issue | Press `Esc` and use `h`, `j`, `k`, and `l` |
| `Ctrl + V` does not enter Visual Block Mode | Terminal paste handling or key mapping | Use `Ctrl + Q` in compatible terminal configurations or inspect key mappings |
| `Ctrl + R` does not redo | Vim is in Insert Mode or a different context | Return to Normal Mode and press `Ctrl + R` |
| Clipboard commands do not work | Vim lacks clipboard support | Check `:version` for clipboard features |
| Search matches remain highlighted | Search highlighting is enabled | Run `:nohlsearch` |
| Custom settings do not load | Configuration file is missing or has errors | Run `:source ~/.vimrc` and inspect messages |
| Indentation behaves unexpectedly | Conflicting indentation settings or filetype plugins | Inspect `:set expandtab? shiftwidth? tabstop?` |
| A command is unfamiliar | Missing command knowledge | Use `:help command` |

**Check Vim build features:**

```vim
:version
```

Look for clipboard-related features such as `+clipboard` and `+xterm_clipboard`.

**Inspect active settings:**

```vim
:set number?
:set relativenumber?
:set expandtab?
:set tabstop?
:set shiftwidth?
:set clipboard?
```

# 🗁 Best Practices

* Learn Normal Mode navigation before memorizing advanced commands.
* Use `h`, `j`, `k`, and `l` for precise movement when working in Normal Mode.
* Prefer motions and text objects over repetitive character-by-character editing.
* Combine operators, counts, and motions to perform complex edits efficiently.
* Use Visual Block Mode for editing aligned or repeated text across multiple lines.
* Use registers to manage multiple copied or deleted text fragments.
* Use macros for repetitive editing tasks.
* Learn buffer, window, and tab management for multi-file development.
* Configure indentation and filetype support consistently across projects.
* Use `:help` to understand unfamiliar commands and options.
* Review destructive operations before executing them.
* Keep `.vimrc` organized and avoid conflicting mappings.

# 🗁 Quick Reference

| Shortcut | Action |
|---|---|
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `w` | Next word |
| `b` | Previous word |
| `e` | End of word |
| `0` | Beginning of line |
| `^` | First non-blank character |
| `$` | End of line |
| `gg` | First line |
| `G` | Last line |
| `i` | Insert before cursor |
| `a` | Insert after cursor |
| `o` | New line below |
| `O` | New line above |
| `Esc` | Return to Normal Mode |
| `x` | Delete character |
| `dd` | Delete line |
| `dw` | Delete word |
| `yy` | Yank line |
| `p` | Put after |
| `P` | Put before |
| `cw` | Change word |
| `ciw` | Change inner word |
| `u` | Undo |
| `Ctrl + R` | Redo |
| `.` | Repeat last change |
| `v` | Visual Mode |
| `V` | Visual Line Mode |
| `Ctrl + V` | Visual Block Mode |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next search match |
| `N` | Previous search match |
| `*` | Search word under cursor |
| `:%s/old/new/g` | Replace throughout file |
| `:w` | Save file |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:q!` | Quit without saving |
| `:split` | Horizontal split |
| `:vsplit` | Vertical split |
| `gt` | Next tab page |
| `gT` | Previous tab page |
| `Ctrl + W`, then `h` | Move to left window |
| `Ctrl + W`, then `l` | Move to right window |
| `qa` | Start recording macro in register a |
| `@a` | Execute macro in register a |
| `:help` | Open Vim documentation |

# 🗁 Related Topics

* [Terminal Shortcuts](01-terminal-shortcuts.md)
* [Bash Shortcuts](02-bash-shortcuts.md)
* [Zsh Shortcuts](03-zsh-shortcuts.md)
* [VS Code Shortcuts](05-vscode-shortcuts.md)
* [Linux Commands](../01-commands/01-linux-commands.md)
