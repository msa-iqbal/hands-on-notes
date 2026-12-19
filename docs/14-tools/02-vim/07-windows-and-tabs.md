# Vim Windows and Tabs

Vim provides windows and tab pages for organizing multiple editing views within a single session.

Understanding the relationship between buffers, windows, and tab pages is essential for efficient multi-file development.

* **Buffers** store text content.
* **Windows** display buffers.
* **Tab pages** organize collections of windows into separate layouts.

Vim's window management system allows developers to work with multiple files simultaneously, compare source code, inspect configuration files, and maintain separate editing contexts.

# 🗁 Understanding Windows

A window is a viewport that displays a buffer.

A single Vim session can contain multiple windows, and each window can display a different buffer.

Important characteristics:

* A window does not own the underlying file content.
* Multiple windows can display the same buffer.
* Each window maintains its own cursor position and viewport.
* Windows can be arranged horizontally or vertically.
* Windows can be resized, moved, and closed independently.
* Closing a window does not necessarily delete its buffer.

# 🗁 Understanding Tab Pages

A tab page is a collection of windows arranged in a particular layout.

A tab page is not equivalent to a single file.

For example, a tab page might contain:

* A source file in the left window.
* A test file in the right window.
* A terminal window at the bottom.

Another tab page can contain a completely different window arrangement.

# 🗁 Buffer, Window, and Tab Relationship

```mermaid
flowchart TD
    A["Vim Session"] --> B["Tab Page 1"]
    A --> C["Tab Page 2"]
    B --> D["Window 1"]
    B --> E["Window 2"]
    C --> F["Window 3"]
    C --> G["Window 4"]
    D --> H["Buffer: main.js"]
    E --> I["Buffer: app.js"]
    F --> J["Buffer: test.js"]
    G --> K["Buffer: package.json"]
```

A useful mental model:

```text
Vim Session
│
├── Tab Page 1
│   ├── Window 1 → main.js buffer
│   └── Window 2 → app.js buffer
│
└── Tab Page 2
    ├── Window 3 → test.js buffer
    └── Window 4 → package.json buffer
```

# 🗁 Open a New Window

Vim supports horizontal and vertical window splits.

| Command | Action |
|---|---|
| `:split` | Split the current window horizontally |
| `:sp` | Short form of `:split` |
| `:vsplit` | Split the current window vertically |
| `:vs` | Short form of `:vsplit` |
| `Ctrl-w s` | Create a horizontal split |
| `Ctrl-w v` | Create a vertical split |
| `:new` | Create a new window with an empty buffer |
| `:vnew` | Create a new vertical window with an empty buffer |

Examples:

Horizontal split:

```vim
:split
```

Vertical split:

```vim
:vsplit
```

Open a specific file in a horizontal split:

```vim
:split app.js
```

Open a specific file in a vertical split:

```vim
:vsplit utils.js
```

# 🗁 Navigate Between Windows

Vim uses the `Ctrl-w` prefix for many window-management commands.

| Command | Action |
|---|---|
| `Ctrl-w h` | Move to the left window |
| `Ctrl-w j` | Move to the window below |
| `Ctrl-w k` | Move to the window above |
| `Ctrl-w l` | Move to the right window |
| `Ctrl-w w` | Move to the next window |
| `Ctrl-w W` | Move to the previous window |
| `Ctrl-w p` | Move to the previously active window |
| `Ctrl-w t` | Move to the top-left window |
| `Ctrl-w b` | Move to the bottom-right window |

Examples:

```vim
Ctrl-w h
```

Move to the left window.

```vim
Ctrl-w l
```

Move to the right window.

```vim
Ctrl-w w
```

Cycle through windows.

These commands are useful when comparing multiple files or working with source code and tests simultaneously.

# 🗁 Navigate Windows with Counts

Window commands support numeric counts.

Examples:

```vim
2Ctrl-w w
```

Move forward two windows.

```vim
3Ctrl-w h
```

Move three window positions to the left when the layout permits.

The practical behavior depends on the available window arrangement.

# 🗁 Resize Windows

Vim allows windows to be resized manually.

| Command | Action |
|---|---|
| `Ctrl-w +` | Increase window height |
| `Ctrl-w -` | Decrease window height |
| `Ctrl-w >` | Increase window width |
| `Ctrl-w <` | Decrease window width |
| `Ctrl-w =` | Equalize window dimensions |
| `:resize n` | Set current window height |
| `:vertical resize n` | Set current window width |

Examples:

Increase height:

```vim
Ctrl-w +
```

Decrease height:

```vim
Ctrl-w -
```

Increase width:

```vim
Ctrl-w >
```

Set height to 15 lines:

```vim
:resize 15
```

Set width to 80 columns:

```vim
:vertical resize 80
```

Equalize all windows:

```vim
Ctrl-w =
```

# 🗁 Maximize and Restore Windows

Vim can temporarily maximize the current window.

```vim
Ctrl-w _
```

Make the current window as tall as possible.

```vim
Ctrl-w |
```

Make the current window as wide as possible.

```vim
Ctrl-w =
```

Restore an equalized layout.

You can also use:

```vim
:only
```

Close all other windows in the current tab page, leaving only the current window.

# 🗁 Move Windows

Vim supports changing the arrangement of windows.

| Command | Action |
|---|---|
| `Ctrl-w H` | Move current window to the far left |
| `Ctrl-w J` | Move current window to the bottom |
| `Ctrl-w K` | Move current window to the top |
| `Ctrl-w L` | Move current window to the far right |
| `Ctrl-w r` | Rotate windows downward/rightward |
| `Ctrl-w R` | Rotate windows upward/leftward |
| `Ctrl-w x` | Exchange current window with the next window |

The uppercase direction commands move the window itself, not just the cursor.

# 🗁 Close Windows

Use the following commands to close windows.

| Command | Action |
|---|---|
| `:close` | Close the current window |
| `:clo` | Short form of `:close` |
| `Ctrl-w c` | Close the current window |
| `:only` | Close all other windows in the current tab page |
| `:q` | Quit the current window or Vim when appropriate |
| `:qa` | Quit all windows and the Vim session |

Example:

```vim
:close
```

Close the current window.

```vim
:only
```

Keep only the current window in the tab page.

Closing a window does not automatically remove its buffer from the buffer list.

If the window contains unsaved changes that cannot be hidden or otherwise preserved, Vim may prevent closing it.

# 🗁 Open a New Tab Page

Use `:tabnew` to create a new tab page.

```vim
:tabnew
```

Create a new tab page with an empty buffer.

Open a file in a new tab:

```vim
:tabnew main.js
```

Another form:

```vim
:tabedit app.js
```

Open `app.js` in a new tab page.

# 🗁 Navigate Between Tabs

Vim provides several tab navigation commands.

| Command | Action |
|---|---|
| `:tabnext` | Move to the next tab page |
| `:tabn` | Short form of `:tabnext` |
| `gt` | Move to the next tab page |
| `:tabprevious` | Move to the previous tab page |
| `:tabp` | Short form of `:tabprevious` |
| `gT` | Move to the previous tab page |
| `:tabfirst` | Move to the first tab page |
| `:tablast` | Move to the last tab page |
| `:tabn n` | Move to tab page number `n` |
| `n gt` | Move to tab page number `n` |

Examples:

```vim
gt
```

Move to the next tab page.

```vim
gT
```

Move to the previous tab page.

```vim
:tabnext 3
```

Move to the third tab page.

# 🗁 List Tab Pages

Use:

```vim
:tabs
```

Display all tab pages and their window contents.

Typical output:

```text
Tab page 1
    main.js
    app.js

Tab page 2
    test.js

Tab page 3
    package.json
```

The exact output depends on the current session.

# 🗁 Move Tab Pages

Vim allows you to rearrange tab pages.

| Command | Action |
|---|---|
| `:tabmove` | Move the current tab page |
| `:tabmove 0` | Move the current tab page to the beginning |
| `:tabmove 1` | Move the current tab page to position 1 |
| `:tabmove $` | Move the current tab page to the end |

Example:

```vim
:tabmove 0
```

Move the current tab page to the beginning.

```vim
:tabmove $
```

Move the current tab page to the end.

# 🗁 Close Tab Pages

Use the following commands:

| Command | Action |
|---|---|
| `:tabclose` | Close the current tab page |
| `:tabc` | Short form of `:tabclose` |
| `:tabonly` | Close all other tab pages |
| `:tabo` | Short form of `:tabonly` |

Examples:

```vim
:tabclose
```

Close the current tab page.

```vim
:tabonly
```

Keep only the current tab page.

Closing a tab page closes its windows, but buffers can remain available in the session.

# 🗁 Open Files in Different Windows

You can open files directly in different window layouts.

| Command | Action |
|---|---|
| `:split file` | Open file in a horizontal split |
| `:vsplit file` | Open file in a vertical split |
| `:sfind file` | Search configured paths and open in a horizontal split |
| `:vert sfind file` | Search configured paths and open in a vertical split |
| `:tabedit file` | Open file in a new tab page |

Example:

```vim
:split src/index.js
:vsplit src/app.js
:tabedit src/test.js
```

This creates a multi-file editing environment within one Vim session.

# 🗁 Window Layouts

Vim supports multiple window arrangements.

**Horizontal split**

```text
+----------------------+
|       main.js        |
+----------------------+
|       app.js         |
+----------------------+
```

Create it with:

```vim
:split
```

**Vertical split**

```text
+-----------+----------+
|           |          |
|  main.js  |  app.js  |
|           |          |
+-----------+----------+
```

Create it with:

```vim
:vsplit
```

**Combined layout**

```text
+-----------+----------+
|           |          |
|  main.js  |  app.js  |
|           |          |
+-----------+----------+
|       terminal       |
+----------------------+
```

Create layouts by combining horizontal and vertical splits.

# 🗁 Window and Tab Workflow

A practical multi-file development workflow:

```mermaid
flowchart TD
    A["Start Vim session"] --> B["Open project file"]
    B --> C{"Choose workspace layout"}
    C -->|"Side-by-side editing"| D["Create vertical split"]
    C -->|"Top and bottom editing"| E["Create horizontal split"]
    C -->|"Separate workspace"| F["Create tab page"]
    D --> G["Open related source files"]
    E --> G
    F --> H["Open files in tab"]
    G --> I["Navigate and edit"]
    H --> I
    I --> J["Resize or rearrange windows"]
    J --> K["Save modified buffers"]
    K --> L["Close windows or tab pages"]
```

# 🗁 Practical Development Example

Consider a JavaScript project:

```text
project/
├── src/
│   ├── index.js
│   ├── app.js
│   └── utils.js
├── tests/
│   └── app.test.js
└── package.json
```

Open the main file:

```bash
vim src/index.js
```

Create a vertical split:

```vim
:vsplit src/app.js
```

Create another horizontal split:

```vim
:split src/utils.js
```

Navigate between windows:

```vim
Ctrl-w h
Ctrl-w j
Ctrl-w k
Ctrl-w l
```

Open a new tab page for tests:

```vim
:tabedit tests/app.test.js
```

Open another tab for project configuration:

```vim
:tabedit package.json
```

Inspect tab pages:

```vim
:tabs
```

Save all modified buffers:

```vim
:wall
```

This workflow allows you to work with implementation, utilities, tests, and project configuration without leaving the Vim session.

# 🗁 Window and Tab Configuration

The following options help customize window behavior.

Enable split windows to appear below the current window:

```vim
set splitbelow
```

Enable vertical splits to appear to the right:

```vim
set splitright
```

Set a preferred minimum window height:

```vim
set winminheight=5
```

Set a preferred minimum window width:

```vim
set winminwidth=10
```

Example configuration:

```vim
set splitbelow
set splitright
set winminheight=5
set winminwidth=10
```

These options can be added to `~/.vimrc` or the appropriate Vim configuration file.

# 🗁 Common Window and Tab Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Confusing windows with buffers | Windows display buffers; buffers store text | Understand their separate roles |
| Treating each tab as a single file | A tab page can contain multiple windows | Think of tabs as workspace layouts |
| Closing a window to delete a file | Closing a window does not delete the filesystem file | Use filesystem operations when required |
| Using `gt` to switch windows | `gt` changes tab pages | Use `Ctrl-w` navigation for windows |
| Using `Ctrl-w w` to switch tabs | It cycles through windows | Use `gt` or `gT` for tab pages |
| Losing unsaved changes | Closing a window may require saving or hiding the buffer | Save important changes first |
| Creating too many splits | Small windows reduce editing space | Use a layout appropriate to the task |

# 🗁 Best Practices

* Use vertical splits when comparing related source files.
* Use horizontal splits when reviewing logs, terminal output, or stacked content.
* Use tab pages for distinct editing workspaces rather than treating them as individual files.
* Enable `splitright` and `splitbelow` for predictable split placement.
* Use `Ctrl-w h/j/k/l` to navigate between windows.
* Use `gt` and `gT` to navigate between tab pages.
* Use `Ctrl-w =` to balance window sizes.
* Use `:only` when you need to focus on one window.
* Use `:wall` to save all modified buffers.
* Avoid unnecessarily complex layouts that reduce the available editing space.

# 🗁 Window and Tab Command Reference

| Command | Description |
|---|---|
| `:split` | Horizontal split |
| `:vsplit` | Vertical split |
| `:new` | New horizontal window with empty buffer |
| `:vnew` | New vertical window with empty buffer |
| `Ctrl-w h` | Move left |
| `Ctrl-w j` | Move down |
| `Ctrl-w k` | Move up |
| `Ctrl-w l` | Move right |
| `Ctrl-w w` | Next window |
| `Ctrl-w p` | Previous active window |
| `Ctrl-w +` | Increase height |
| `Ctrl-w -` | Decrease height |
| `Ctrl-w >` | Increase width |
| `Ctrl-w <` | Decrease width |
| `Ctrl-w =` | Equalize windows |
| `Ctrl-w c` | Close current window |
| `Ctrl-w o` | Close other windows |
| `:tabnew` | Create tab page |
| `:tabedit file` | Open file in new tab |
| `gt` | Next tab page |
| `gT` | Previous tab page |
| `:tabnext n` | Go to tab page number |
| `:tabs` | List tab pages |
| `:tabmove n` | Move current tab page |
| `:tabclose` | Close current tab page |
| `:tabonly` | Close other tab pages |

# 🗁 Practice Exercises

1. Open two files in a horizontal split.
2. Open two files in a vertical split.
3. Navigate between windows using `Ctrl-w h/j/k/l`.
4. Resize windows using `Ctrl-w +`, `Ctrl-w -`, `Ctrl-w >`, and `Ctrl-w <`.
5. Equalize the window layout using `Ctrl-w =`.
6. Move a window to another position using `Ctrl-w H`, `Ctrl-w J`, `Ctrl-w K`, and `Ctrl-w L`.
7. Close a window without deleting its buffer.
8. Create three tab pages with different files.
9. Navigate between tab pages using `gt` and `gT`.
10. Move a tab page using `:tabmove`.
11. Inspect tab layouts using `:tabs`.
12. Build a workspace with implementation, tests, and configuration files.

# 🗁 Further Reading

* Vim help: `:help windows`
* Vim help: `:help window-move-cursor`
* Vim help: `:help window-resize`
* Vim help: `:help split`
* Vim help: `:help tabpage`
* Vim help: `:help :tabnew`
* Vim help: `:help :tabmove`
* Vim help: `:help 'splitright'`
* Vim help: `:help 'splitbelow'`
