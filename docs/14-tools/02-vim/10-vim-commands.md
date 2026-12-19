# Vim Commands

Vim provides a comprehensive command system for editing text, navigating files, managing buffers, controlling windows, searching content, and automating workflows.

Understanding Vim commands is essential for using the editor efficiently, especially when working with source code, configuration files, logs, and large text documents.

This reference organizes frequently used Vim commands by functionality.

# 🗁 Command Modes

Vim provides several modes, each serving a different purpose.

| Mode | Purpose | Entry Method |
|---|---|---|
| Normal | Navigation and editing commands | `Esc` |
| Insert | Insert and modify text | `i`, `a`, `o` |
| Visual | Select text | `v` |
| Visual Line | Select complete lines | `V` |
| Visual Block | Select rectangular text regions | `Ctrl-v` |
| Command-Line | Execute Ex commands | `:` |
| Replace | Replace existing characters | `R` |
| Select | Select text for external editing-style operations | `gh` |

Return to Normal mode:

```vim
<Esc>
```

# 🗁 File Operations

| Command | Description |
|---|---|
| `:edit file` | Open a file |
| `:e file` | Short form of edit |
| `:write` | Save current file |
| `:w` | Short form of write |
| `:write file` | Write content to another file |
| `:saveas file` | Save under another filename |
| `:update` | Save only when modified |
| `:wall` | Write all modified buffers |
| `:quit` | Quit current window |
| `:q` | Short form of quit |
| `:quit!` | Quit without saving changes |
| `:wq` | Save and quit |
| `:x` | Save if modified and quit |
| `ZZ` | Save and quit the current file when possible |
| `ZQ` | Quit without saving |

Examples:

```vim
:e main.js
:w
:w new-file.js
:saveas backup.js
:wq
```

# 🗁 Buffer Commands

Buffers represent files or editing content managed by Vim.

| Command | Description |
|---|---|
| `:buffers` | List buffers |
| `:ls` | List buffers |
| `:bnext` | Move to next buffer |
| `:bn` | Short form of next buffer |
| `:bprevious` | Move to previous buffer |
| `:bp` | Short form of previous buffer |
| `:buffer 2` | Switch to buffer number 2 |
| `:b filename` | Switch to a matching buffer |
| `:bfirst` | Move to first buffer |
| `:blast` | Move to last buffer |
| `:bdelete` | Delete a buffer |
| `:bunload` | Unload a buffer |
| `:bwipeout` | Completely remove a buffer |

Examples:

```vim
:ls
:bnext
:bprevious
:buffer 3
:bdelete
```

# 🗁 Window Commands

Windows are views into buffers.

| Command | Description |
|---|---|
| `:split` | Open horizontal split |
| `:sp` | Short form of split |
| `:vsplit` | Open vertical split |
| `:vs` | Short form of vertical split |
| `:new` | Create a new window and buffer |
| `:vnew` | Create a new vertical window and buffer |
| `:close` | Close current window |
| `:only` | Close other windows |
| `:resize 20` | Set window height |
| `:vertical resize 80` | Set window width |
| `Ctrl-w w` | Move to next window |
| `Ctrl-w h` | Move to left window |
| `Ctrl-w j` | Move to lower window |
| `Ctrl-w k` | Move to upper window |
| `Ctrl-w l` | Move to right window |
| `Ctrl-w =` | Equalize window sizes |
| `Ctrl-w r` | Rotate window positions |
| `Ctrl-w x` | Exchange current window with the next window |

Examples:

```vim
:split
:vsplit
Ctrl-w h
Ctrl-w =
:only
```

# 🗁 Tab Commands

Vim tabs are collections of windows.

| Command | Description |
|---|---|
| `:tabnew` | Open a new tab page |
| `:tabedit file` | Open a file in a new tab |
| `:tabnext` | Move to next tab |
| `:tabn` | Short form of next tab |
| `:tabprevious` | Move to previous tab |
| `:tabp` | Short form of previous tab |
| `:tabfirst` | Move to first tab |
| `:tablast` | Move to last tab |
| `:tabclose` | Close current tab |
| `:tabonly` | Close all other tabs |
| `:tabs` | List tab pages |
| `gt` | Move to next tab |
| `gT` | Move to previous tab |
| `2gt` | Move to tab number 2 |

Examples:

```vim
:tabnew
:tabedit app.js
:tabs
gt
gT
```

# 🗁 Navigation Commands

| Command | Description |
|---|---|
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `w` | Move to next word |
| `b` | Move to previous word |
| `e` | Move to end of word |
| `W` | Move to next WORD |
| `B` | Move to previous WORD |
| `0` | Move to first column |
| `^` | Move to first nonblank character |
| `$` | Move to end of line |
| `gg` | Move to first line |
| `G` | Move to last line |
| `nG` | Move to line number `n` |
| `Ctrl-f` | Scroll forward one screen |
| `Ctrl-b` | Scroll backward one screen |
| `Ctrl-d` | Scroll down half a screen |
| `Ctrl-u` | Scroll up half a screen |
| `%` | Move between matching brackets |
| `H` | Move to top of screen |
| `M` | Move to middle of screen |
| `L` | Move to bottom of screen |

Examples:

```vim
gg
G
25G
0
$
w
b
%
```

# 🗁 Insert Commands

| Command | Description |
|---|---|
| `i` | Insert before cursor |
| `I` | Insert at first nonblank position |
| `a` | Append after cursor |
| `A` | Append at end of line |
| `o` | Open line below |
| `O` | Open line above |
| `s` | Substitute character and enter Insert mode |
| `S` | Substitute entire line |
| `gi` | Resume Insert mode at the previous insertion position |
| `Ctrl-o` | Execute one Normal-mode command from Insert mode |

Examples:

```vim
i
I
a
A
o
O
```

# 🗁 Delete Commands

| Command | Description |
|---|---|
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `dd` | Delete current line |
| `D` | Delete from cursor to end of line |
| `dw` | Delete to the beginning of the next word |
| `de` | Delete through the end of the current word |
| `d$` | Delete to end of line |
| `d0` | Delete to beginning of line |
| `dG` | Delete through the end of the file |
| `dgg` | Delete through the beginning of the file |
| `diw` | Delete inner word |
| `daw` | Delete a word including surrounding whitespace |
| `"_dd` | Delete line without storing it in normal registers |

Examples:

```vim
dd
3dd
dw
d$
diw
```

# 🗁 Change Commands

Change commands delete selected text and enter Insert mode.

| Command | Description |
|---|---|
| `cw` | Change from cursor to word boundary |
| `ciw` | Change inner word |
| `caw` | Change a word including surrounding whitespace |
| `cc` | Change entire line |
| `C` | Change from cursor to end of line |
| `c$` | Change to end of line |
| `c0` | Change to beginning of line |
| `ci"` | Change inside double quotes |
| `ci'` | Change inside single quotes |
| `ci(` | Change inside parentheses |
| `ci{` | Change inside braces |

Examples:

```vim
ciw
cc
C
ci"
```

# 🗁 Yank and Paste Commands

| Command | Description |
|---|---|
| `yy` | Yank current line |
| `Y` | Yank current line |
| `yw` | Yank to the beginning of the next word |
| `yiw` | Yank inner word |
| `y$` | Yank to end of line |
| `y0` | Yank to beginning of line |
| `p` | Paste after cursor |
| `P` | Paste before cursor |
| `gp` | Paste after cursor and move after pasted text |
| `gP` | Paste before cursor and move after pasted text |
| `"ayy` | Yank line into register `a` |
| `"ap` | Paste register `a` |

Examples:

```vim
yy
p
P
"ayy
"ap
```

# 🗁 Undo and Redo Commands

| Command | Description |
|---|---|
| `u` | Undo |
| `Ctrl-r` | Redo |
| `U` | Restore the current line to its original state before the latest change, subject to Vim's undo behavior |
| `:earlier 5m` | Move to a state from approximately five minutes earlier |
| `:later 5m` | Move to a state from approximately five minutes later |
| `:undolist` | Display undo history information |

Examples:

```vim
u
Ctrl-r
:undolist
:earlier 1m
:later 30s
```

# 🗁 Search Commands

| Command | Description |
|---|---|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Repeat search in the same direction |
| `N` | Repeat search in the opposite direction |
| `*` | Search forward for the word under cursor |
| `#` | Search backward for the word under cursor |
| `:%s/old/new/g` | Replace all occurrences in the file |
| `:%s/old/new/gc` | Replace all occurrences with confirmation |
| `:noh` | Clear search highlighting |

Examples:

```vim
/error
?warning
*
#
:%s/old/new/g
```

# 🗁 Substitute Commands

| Command | Description |
|---|---|
| `:s/old/new/` | Replace first match on current line |
| `:s/old/new/g` | Replace all matches on current line |
| `:%s/old/new/g` | Replace all matches in the file |
| `:%s/old/new/gc` | Confirm each replacement |
| `:10,20s/old/new/g` | Replace within lines 10–20 |
| `:'<,'>s/old/new/g` | Replace within a Visual selection |
| `:g/pattern/s/old/new/g` | Replace on lines matching a pattern |

Examples:

```vim
:s/foo/bar/
:%s/foo/bar/g
:%s/foo/bar/gc
:10,20s/foo/bar/g
```

# 🗁 Visual Selection Commands

| Command | Description |
|---|---|
| `v` | Start character-wise selection |
| `V` | Start line-wise selection |
| `Ctrl-v` | Start block-wise selection |
| `o` | Move to the opposite selection endpoint |
| `d` | Delete selected text |
| `y` | Yank selected text |
| `c` | Change selected text |
| `>` | Indent selected text |
| `<` | Dedent selected text |
| `=` | Reindent selected text |
| `~` | Toggle case |
| `U` | Convert selected text to uppercase |
| `u` | Convert selected text to lowercase |

Examples:

```vim
V
Ctrl-v
y
d
>
=
```

# 🗁 Indentation Commands

| Command | Description |
|---|---|
| `>>` | Indent current line |
| `<<` | Dedent current line |
| `==` | Reindent current line |
| `>` | Indent a motion or selection |
| `<` | Dedent a motion or selection |
| `=G` | Reindent from current line to end of file |
| `gg=G` | Reindent the entire file |
| `:set shiftwidth=4` | Set indentation width |

Examples:

```vim
>>
3>>
<<
gg=G
```

# 🗁 Case Conversion Commands

| Command | Description |
|---|---|
| `~` | Toggle case of character |
| `g~iw` | Toggle case of inner word |
| `guw` | Convert word to lowercase |
| `gUw` | Convert word to uppercase |
| `gUiw` | Convert inner word to uppercase |
| `guiw` | Convert inner word to lowercase |
| `gUU` | Convert current line to uppercase |
| `guu` | Convert current line to lowercase |

Examples:

```vim
~
gUiw
guiw
gUU
guu
```

# 🗁 Macro Commands

| Command | Description |
|---|---|
| `qa` | Record macro into register `a` |
| `q` | Stop recording |
| `@a` | Execute macro `a` |
| `@@` | Repeat last executed macro |
| `10@a` | Execute macro ten times |
| `:registers` | Inspect registers and macros |
| `:normal @a` | Execute macro at current location through Normal-mode command |
| `:%normal @a` | Execute macro for every line |

Examples:

```vim
qa
q
@a
10@a
@@
```

# 🗁 Register Commands

| Command | Description |
|---|---|
| `:registers` | List register contents |
| `:reg` | Short form of registers |
| `"ayy` | Yank line into register `a` |
| `"ap` | Paste register `a` |
| `"Ayy` | Append line to register `a` |
| `"0p` | Paste most recent explicit yank |
| `"1p` | Paste most recent numbered deletion |
| `"+y` | Yank into system clipboard |
| `"+p` | Paste system clipboard |
| `"_dd` | Delete without storing text |
| `:let @a = 'text'` | Assign text to register `a` |

# 🗁 Marks and Jump Commands

| Command | Description |
|---|---|
| `ma` | Set mark `a` |
| `` `a `` | Jump to exact position of mark `a` |
| `'a` | Jump to the line containing mark `a` |
| `` `` `` | Jump to previous position |
| `''` | Jump to previous line position |
| `Ctrl-o` | Move backward through jump list |
| `Ctrl-i` | Move forward through jump list |
| `:marks` | List marks |
| `:jumps` | Display jump list |
| `:changes` | Display change list |

Examples:

```vim
ma
`a
'a
Ctrl-o
Ctrl-i
```

# 🗁 Folding Commands

| Command | Description |
|---|---|
| `zf` | Create a fold over a motion or selection |
| `zd` | Delete fold at cursor |
| `zD` | Delete folds recursively at cursor |
| `zo` | Open fold |
| `zO` | Open folds recursively |
| `zc` | Close fold |
| `zC` | Close folds recursively |
| `za` | Toggle fold |
| `zR` | Open all folds |
| `zM` | Close all folds |
| `:set foldmethod=indent` | Configure indentation-based folding |
| `:set foldmethod=syntax` | Configure syntax-based folding |

Examples:

```vim
:set foldmethod=indent
zM
zR
za
```

# 🗁 Completion Commands

| Command | Description |
|---|---|
| `Ctrl-n` | Find next keyword completion |
| `Ctrl-p` | Find previous keyword completion |
| `Ctrl-x Ctrl-f` | Complete filenames |
| `Ctrl-x Ctrl-l` | Complete whole lines |
| `Ctrl-x Ctrl-o` | Invoke omni completion |
| `Ctrl-x Ctrl-i` | Complete from included files |
| `Ctrl-x Ctrl-k` | Complete using a dictionary |

Completion availability depends on the current buffer and configuration.

# 🗁 Command-Line History

| Command | Description |
|---|---|
| `q:` | Open command-line history window |
| `q/` | Open search history window |
| `q?` | Open backward-search history window |
| `:history` | Display command history |
| `:history /` | Display search history |
| `:history :` | Display Ex command history |
| `Ctrl-p` | Previous command-line history entry |
| `Ctrl-n` | Next command-line history entry |

# 🗁 Terminal Commands

Vim can open an interactive terminal when compiled with terminal support.

Open a terminal in a horizontal split:

```vim
:terminal
```

Open a terminal in a new tab:

```vim
:tab terminal
```

Open a terminal with a specified shell:

```vim
:terminal bash
```

Send terminal input:

```text
Normal terminal input
```

Return to Normal mode from Terminal mode:

```text
Ctrl-\ Ctrl-n
```

Close the terminal window:

```vim
:q
```

Check terminal support:

```vim
:echo has('terminal')
```

# 🗁 Help and Information Commands

| Command | Description |
|---|---|
| `:help` | Open Vim help |
| `:help topic` | Search help for a topic |
| `:helpgrep pattern` | Search help documentation |
| `:version` | Display Vim version and features |
| `:echo $MYVIMRC` | Display configuration file path |
| `:scriptnames` | List sourced scripts |
| `:messages` | Display message history |
| `:checkhealth` | Run health checks when supported by the installed Vim distribution |
| `:options` | Browse available options |

Examples:

```vim
:help registers
:help autocmd
:version
:scriptnames
:messages
```

# 🗁 Useful Ex Commands

| Command | Description |
|---|---|
| `:set number` | Enable line numbers |
| `:set nonumber` | Disable line numbers |
| `:set relativenumber` | Enable relative line numbers |
| `:set paste` | Enable paste mode |
| `:set nopaste` | Disable paste mode |
| `:set list` | Show whitespace characters |
| `:set nolist` | Hide whitespace characters |
| `:set listchars` | Configure whitespace display |
| `:pwd` | Display current working directory |
| `:cd path` | Change working directory |
| `:lcd path` | Change current window's local directory |
| `:!command` | Execute an external shell command |
| `:r file` | Read file contents into the current buffer |
| `:r !command` | Insert command output into the buffer |
| `:w !command` | Send buffer contents to a command |
| `:sort` | Sort selected lines |
| `:retab` | Replace tab characters according to indentation settings |

Examples:

```vim
:pwd
:cd ~/projects
:!ls
:r README.md
:sort
```

# 🗁 External Command Integration

Vim can execute shell commands and exchange data with external programs.

Run a command without leaving Vim:

```vim
:!git status
```

Insert command output:

```vim
:r !date
```

Send the current buffer to a command:

```vim
:%!sort
```

Filter selected lines through an external command:

```vim
:'<,'>!sort
```

This is useful for integrating Vim with shell utilities such as `grep`, `sort`, `jq`, and `awk`.

# 🗁 Command Execution Workflow

```mermaid
flowchart TD
    A["Open Vim"] --> B["Enter Normal mode"]
    B --> C{"Required operation?"}
    C -->|"Edit text"| D["Use editing commands"]
    C -->|"Navigate"| E["Use movement commands"]
    C -->|"Search"| F["Use search commands"]
    C -->|"Manage files"| G["Use Ex file commands"]
    C -->|"Automate"| H["Use macros or scripts"]
    D --> I["Review changes"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["Save file"]
```

# 🗁 Important Command-Line Shortcuts

| Shortcut | Description |
|---|---|
| `Ctrl-a` | Insert previously entered command-line text |
| `Ctrl-f` | Open command-line window from command-line mode |
| `Ctrl-w` | Delete the previous word in command-line mode |
| `Ctrl-u` | Delete command-line text before the cursor |
| `Ctrl-r {register}` | Insert register contents |
| `Ctrl-r Ctrl-w` | Insert word under cursor into command-line |
| `Ctrl-r Ctrl-a` | Insert WORD under cursor into command-line |
| `Ctrl-d` | Display command-line completion matches in applicable contexts |
| `Tab` | Complete command-line input |

# 🗁 Troubleshooting Commands

Use these commands to inspect Vim behavior.

```vim
:verbose set option?
```

Show where an option was last set.

```vim
:verbose map
```

Display mappings and their origins.

```vim
:scriptnames
```

List scripts loaded during startup.

```vim
:messages
```

Review recent messages and errors.

```vim
:version
```

Inspect version, compilation features, and build information.

```vim
:checkhealth
```

Run available health checks in versions or distributions that provide this command.

# 🗁 Daily Vim Command Workflow

A practical editing workflow:

```vim
:e main.js
```

Open the source file.

```vim
gg
```

Move to the beginning.

```vim
/searchTerm
```

Find relevant code.

```vim
ciw
```

Change the word under the cursor.

```vim
:w
```

Save changes.

```vim
:split README.md
```

Open documentation in another window.

```vim
Ctrl-w w
```

Switch between windows.

```vim
:buffers
```

Inspect open buffers.

```vim
:wall
```

Save all modified buffers.

```vim
:quit
```

Close the current window.

# 🗁 Practice Exercises

1. Open a file and save it under a different filename.
2. Open three files and navigate between their buffers.
3. Create horizontal and vertical splits.
4. Open multiple tab pages and switch between them.
5. Navigate through a file using word and line motions.
6. Search for a function name and replace selected occurrences.
7. Use Visual Block mode to edit multiple lines.
8. Create and execute a macro.
9. Store and retrieve text using named registers.
10. Create and manage marks.
11. Configure and operate folds.
12. Insert shell command output into a buffer.
13. Use `:verbose` to inspect an option's configuration source.
14. Use Vim help to investigate an unfamiliar command.
15. Complete a source-code editing task using only Normal and Command-Line mode.

# 🗁 Further Reading

* Vim help: `:help index`
* Vim help: `:help quickref`
* Vim help: `:help ex-cmd-index`
* Vim help: `:help normal-index`
* Vim help: `:help insert-index`
* Vim help: `:help visual-index`
* Vim help: `:help cmdline-index`
* Vim help: `:help windows`
* Vim help: `:help buffers`
* Vim help: `:help usr_02`
* Vim help: `:help usr_03`
* Vim help: `:help usr_04`
