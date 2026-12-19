# Vim Buffers

Buffers are one of Vim's fundamental concepts for managing files and editing sessions.

A buffer is an in-memory representation of a file or text content. When you open a file in Vim, Vim creates a buffer containing its contents. You can switch between buffers without closing the files, allowing you to work with multiple files efficiently.

Buffers are particularly useful when developing software, editing configuration files, comparing source files, and navigating large projects.

# 🗁 Understanding Buffers

A buffer represents text loaded into Vim's memory.

Important characteristics:

* A buffer can exist without being displayed in a window.
* Multiple buffers can remain open simultaneously.
* A window displays a buffer.
* Multiple windows can display the same buffer.
* Buffers can contain modified or unmodified content.
* A buffer can be listed, hidden, unloaded, or deleted depending on its state.

Example:

```vim
vim main.js
```

Vim opens `main.js` and creates a buffer for it.

Open another file:

```vim
:edit app.js
```

Vim loads `app.js` into another buffer and displays it in the current window.

The original `main.js` buffer can remain available even though it is no longer visible.

# 🗁 Buffer Lifecycle

A typical buffer lifecycle:

```mermaid
flowchart TD
    A["Open a file"] --> B["Create or load buffer"]
    B --> C["Display buffer in a window"]
    C --> D["Edit buffer"]
    D --> E{"Modified?"}
    E -->|"Yes"| F["Save changes"]
    E -->|"No"| G["Keep buffer"]
    F --> G
    G --> H{"Buffer action"}
    H -->|"Switch"| I["Display another buffer"]
    H -->|"Hide"| J["Keep buffer without displaying it"]
    H -->|"Unload"| K["Remove buffer contents from memory"]
    H -->|"Delete"| L["Remove buffer from buffer list"]
    H -->|"Continue editing"| D
```

# 🗁 List Buffers

Use the following commands to inspect buffers.

| Command | Action |
|---|---|
| `:buffers` | List all buffers |
| `:ls` | Display buffer list |
| `:files` | Display available buffers |
| `:buffers!` | Include unlisted buffers |

Example:

```vim
:buffers
```

Typical output:

```text
  1 %a   "main.js"       line 10
  2 #    "app.js"        line 25
  3      "config.json"   line 1
```

Common buffer indicators:

| Indicator | Meaning |
|---|---|
| `%` | Current buffer |
| `#` | Alternate buffer |
| `a` | Active buffer |
| `h` | Hidden buffer |
| `+` | Modified buffer |
| `-` | Not modifiable |
| `=` | Read-only buffer |
| `R` | Terminal buffer |
| `u` | Unlisted buffer |

Exact indicators and their presentation can vary with Vim version and buffer state.

# 🗁 Switch Between Buffers

Vim provides several commands for switching buffers.

| Command | Action |
|---|---|
| `:bnext` | Switch to the next buffer |
| `:bn` | Short form of `:bnext` |
| `:bprevious` | Switch to the previous buffer |
| `:bp` | Short form of `:bprevious` |
| `:bfirst` | Switch to the first listed buffer |
| `:blast` | Switch to the last listed buffer |
| `:buffer {number}` | Switch to a buffer by number |
| `:b {name}` | Switch using a buffer name |
| `Ctrl-^` | Switch to the alternate buffer |

Examples:

```vim
:bn
```

Move to the next buffer.

```vim
:bp
```

Move to the previous buffer.

```vim
:buffer 3
```

Switch to buffer number 3.

```vim
:buffer main.js
```

Switch to the buffer matching `main.js`.

To return to the alternate buffer:

```vim
Ctrl-^
```

This is useful when switching repeatedly between two source files.

# 🗁 Navigate Buffers with Counts

Buffer navigation commands support counts.

Examples:

```vim
:3bnext
```

Move forward three buffers.

```vim
:2bprevious
```

Move backward two buffers.

```vim
:buffer 5
```

Switch directly to buffer number 5.

# 🗁 Open Files in Buffers

Use `:edit` to open a file.

```vim
:edit main.js
```

Open `main.js` in the current window.

Other useful commands:

| Command | Action |
|---|---|
| `:edit file` | Open a file |
| `:e file` | Short form of `:edit` |
| `:find file` | Search configured paths for a file and edit it |
| `:next` | Edit the next file in the argument list |
| `:previous` | Edit the previous file in the argument list |
| `:first` | Edit the first file in the argument list |
| `:last` | Edit the last file in the argument list |

Example:

```vim
:edit src/index.js
```

Open a project file.

Open another file:

```vim
:edit src/utils.js
```

The previous buffer remains available unless explicitly unloaded or deleted.

# 🗁 Create an Empty Buffer

Use `:enew` to create a new empty buffer.

```vim
:enew
```

This creates a new unnamed buffer in the current window.

If the current buffer contains unsaved changes, Vim may prevent the operation unless the changes are handled or an appropriate force option is used.

Create a new named file:

```vim
:edit notes.md
```

If the file does not exist, Vim creates a new buffer associated with that filename. The file is written to disk when saved.

# 🗁 Hidden Buffers

A hidden buffer remains loaded in memory without being displayed in any window.

This allows you to switch between files without losing unsaved changes.

Check the current hidden-buffer setting:

```vim
:set hidden?
```

Enable hidden buffers:

```vim
:set hidden
```

Disable hidden buffers:

```vim
:set nohidden
```

Example workflow:

```vim
:edit main.js
```

Modify the file without saving.

Open another file:

```vim
:edit app.js
```

With `hidden` enabled, the modified `main.js` buffer can remain loaded while `app.js` is displayed.

This is particularly useful when working with several related source files.

# 🗁 Buffer States

Vim buffers can exist in different states.

| State | Description |
|---|---|
| Active | Currently displayed in at least one window |
| Hidden | Loaded but not displayed |
| Inactive | Listed but not currently loaded into memory |
| Unlisted | Not included in the normal buffer list |
| Modified | Contains unsaved changes |
| Read-only | Protected from ordinary modifications |

These states describe different aspects of buffer management. For example, a buffer can be both hidden and modified.

# 🗁 Delete a Buffer

Use `:bdelete` to remove a buffer from the buffer list.

```vim
:bdelete
```

Delete the current buffer.

Delete a buffer by number:

```vim
:bdelete 3
```

Delete a buffer by name:

```vim
:bdelete main.js
```

Short form:

```vim
:bd
```

Force deletion when the buffer has unsaved changes:

```vim
:bdelete!
```

Deleting a buffer does not delete the corresponding file from the filesystem.

# 🗁 Unload a Buffer

Use `:bunload` to remove the buffer's contents from memory while retaining its buffer-list entry.

```vim
:bunload
```

Unload the current buffer.

Unload a specific buffer:

```vim
:bunload 3
```

Force unloading when necessary:

```vim
:bunload!
```

The distinction is important:

* `:bdelete` removes the buffer from the buffer list.
* `:bunload` removes its contents from memory but keeps the buffer entry.

# 🗁 Wipe a Buffer

Use `:bwipeout` to completely remove a buffer.

```vim
:bwipeout
```

Remove the current buffer completely.

Other forms:

```vim
:bw
```

Short form.

```vim
:bwipeout 3
```

Remove buffer number 3.

```vim
:bwipeout!
```

Force removal when the buffer has unsaved changes.

The main buffer-removal commands differ:

| Command | Behavior |
|---|---|
| `:hide` | Hide the current buffer |
| `:bunload` | Unload buffer contents |
| `:bdelete` | Remove buffer from the buffer list |
| `:bwipeout` | Completely remove buffer state |

# 🗁 Save Buffers

Vim provides several commands for saving changes.

| Command | Action |
|---|---|
| `:write` | Save the current buffer |
| `:w` | Short form of `:write` |
| `:update` | Save only when the buffer has changed |
| `:wall` | Save all modified buffers |
| `:write file` | Save the current buffer to another file |
| `:saveas file` | Save under another filename |

Examples:

```vim
:w
```

Save the current buffer.

```vim
:update
```

Write the buffer only if it has changed.

```vim
:wall
```

Write all modified buffers.

```vim
:saveas backup.js
```

Save the current buffer under another filename.

# 🗁 Close a Buffer Safely

Before switching away from a modified buffer or removing it, decide whether to save or discard changes.

Save and close the current buffer:

```vim
:w | :bdelete
```

Discard changes and close the current buffer:

```vim
:bdelete!
```

Save all modified buffers:

```vim
:wall
```

Then switch or close buffers as required.

Avoid using force commands unless discarding changes is intentional.

# 🗁 Buffer Navigation Workflow

A typical multi-file editing workflow:

```mermaid
flowchart TD
    A["Open main.js"] --> B["Edit main.js"]
    B --> C["Open app.js"]
    C --> D["Edit app.js"]
    D --> E["Switch to main.js"]
    E --> F["Review changes"]
    F --> G{"Save changes?"}
    G -->|"Yes"| H[":wall or :write"]
    G -->|"No"| I["Keep or discard changes"]
    H --> J["Continue editing"]
    I --> J
```

# 🗁 Buffer Configuration

Vim provides several settings that affect buffer behavior.

Enable hidden buffers:

```vim
set hidden
```

Enable automatic writing when switching buffers where applicable:

```vim
set autowrite
```

Enable automatic writing before commands that may require it:

```vim
set autowriteall
```

Enable filetype detection:

```vim
filetype on
```

Enable filetype-specific plugins and indentation:

```vim
filetype plugin indent on
```

These settings are useful when managing multiple source files and switching between different programming languages.

# 🗁 Practical Multi-File Example

Suppose a project contains:

```text
project/
├── src/
│   ├── index.js
│   ├── app.js
│   └── utils.js
└── package.json
```

Open the main file:

```bash
vim src/index.js
```

Open another file:

```vim
:edit src/app.js
```

Open a utility file:

```vim
:edit src/utils.js
```

List buffers:

```vim
:ls
```

Switch between them:

```vim
:bnext
```

```vim
:bprevious
```

Switch directly to the main file:

```vim
:buffer index.js
```

Save all modified buffers:

```vim
:wall
```

This workflow keeps multiple files available without opening separate Vim instances.

# 🗁 Buffers and Windows

Buffers and windows serve different purposes.

| Concept | Description |
|---|---|
| Buffer | In-memory text content |
| Window | A viewport displaying a buffer |
| Tab page | A collection of window layouts |

A buffer can be displayed in multiple windows simultaneously.

For example:

```mermaid
flowchart TD
    A["Vim Session"] --> B["Buffer List"]
    A --> C["Window Layout"]
    B --> D["main.js"]
    B --> E["app.js"]
    B --> F["utils.js"]
    C --> G["Window 1"]
    C --> H["Window 2"]
    G --> D
    H --> E
```

This distinction is important when working with multiple files side by side.

# 🗁 Common Buffer Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Confusing buffers with windows | A buffer stores text; a window displays it | Understand their separate roles |
| Assuming hidden buffers are closed | Hidden buffers remain loaded | Use `:ls` to inspect them |
| Using `:bdelete` to remove a disk file | Buffer deletion does not remove filesystem files | Use filesystem commands when necessary |
| Losing unsaved changes | Force commands can discard modifications | Save before deleting or unloading |
| Opening duplicate editing sessions | The same file may be loaded more than once under different circumstances | Check existing buffers before opening files |
| Confusing `:bdelete` and `:bwipeout` | They have different cleanup behavior | Use the command matching the desired lifecycle |

# 🗁 Buffer Best Practices

* Enable `hidden` for multi-file development workflows.
* Use `:ls` to inspect active and hidden buffers.
* Use `:bn` and `:bp` for quick buffer navigation.
* Use `Ctrl-^` to switch between the current and alternate buffers.
* Use `:wall` to save all modified buffers.
* Use `:update` when you want to save only changed files.
* Use `:bdelete` when removing a buffer from the buffer list.
* Use `:bwipeout` when complete buffer cleanup is required.
* Avoid force deletion unless discarding unsaved changes is intentional.
* Remember that buffers, windows, and tab pages are separate concepts.

# 🗁 Buffer Command Reference

| Command | Description |
|---|---|
| `:ls` | List buffers |
| `:buffers` | Display buffer list |
| `:edit file` | Open a file |
| `:enew` | Create an empty buffer |
| `:bn` | Next buffer |
| `:bp` | Previous buffer |
| `:bfirst` | First buffer |
| `:blast` | Last buffer |
| `:buffer n` | Switch to buffer number |
| `Ctrl-^` | Switch to alternate buffer |
| `:hide` | Hide current buffer |
| `:bdelete` | Delete buffer from buffer list |
| `:bunload` | Unload buffer contents |
| `:bwipeout` | Completely remove buffer |
| `:w` | Save current buffer |
| `:update` | Save if modified |
| `:wall` | Save all modified buffers |
| `:saveas file` | Save under another filename |
| `:set hidden` | Enable hidden buffers |

# 🗁 Practice Exercises

1. Open three files in Vim and inspect them using `:ls`.
2. Switch between buffers using `:bn` and `:bp`.
3. Switch between the current and alternate buffers using `Ctrl-^`.
4. Enable `hidden` and switch away from a modified buffer.
5. Create an unnamed buffer using `:enew`.
6. Save a buffer under a different filename using `:saveas`.
7. Save all modified buffers using `:wall`.
8. Delete a buffer using `:bdelete`.
9. Unload a buffer using `:bunload`.
10. Completely remove a buffer using `:bwipeout`.
11. Compare the behavior of `:bdelete`, `:bunload`, and `:bwipeout`.
12. Build a small multi-file editing workflow using buffers.

# 🗁 Further Reading

* Vim help: `:help buffers`
* Vim help: `:help buffer-list`
* Vim help: `:help :buffer`
* Vim help: `:help :bnext`
* Vim help: `:help :bdelete`
* Vim help: `:help :bunload`
* Vim help: `:help :bwipeout`
* Vim help: `:help 'hidden'`
* Vim help: `:help windows`
