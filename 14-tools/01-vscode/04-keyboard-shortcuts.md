# VS Code Keyboard Shortcuts

Keyboard shortcuts allow developers to perform common operations quickly without navigating menus or repeatedly using the mouse.

Visual Studio Code provides built-in shortcuts for editing, navigation, searching, debugging, terminal management, source control, and workspace operations.

Learning frequently used shortcuts improves development speed and reduces repetitive interaction.

# 🗁 Understanding Keyboard Shortcuts

A keyboard shortcut is a combination of keys that executes a specific command.

For example:

| Operation | Windows / Linux | macOS |
|---|---|---|
| Save File | `Ctrl + S` | `Cmd + S` |
| Open File | `Ctrl + O` | `Cmd + O` |
| Find | `Ctrl + F` | `Cmd + F` |
| Replace | `Ctrl + H` | `Option + Cmd + F` |
| Undo | `Ctrl + Z` | `Cmd + Z` |
| Redo | `Ctrl + Y` | `Cmd + Shift + Z` |
| Copy | `Ctrl + C` | `Cmd + C` |
| Paste | `Ctrl + V` | `Cmd + V` |
| Cut | `Ctrl + X` | `Cmd + X` |

The exact shortcuts may vary by keyboard layout, operating system, and customized keybindings.

# 🗁 Command Palette Shortcuts

The Command Palette provides access to almost every available VS Code command.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Open Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Open Quick Open | `Ctrl + P` | `Cmd + P` |
| Open Settings | `Ctrl + ,` | `Cmd + ,` |
| Open Keyboard Shortcuts | `Ctrl + K`, then `Ctrl + S` | `Cmd + K`, then `Cmd + S` |
| Open User Settings JSON | Command Palette | Command Palette |

**Example**

To format a document:

1. Open a source file.
2. Open the Command Palette.
3. Search for `Format Document`.
4. Select the command.

This is useful when you know what operation you need but do not remember its shortcut.

# 🗁 File Management Shortcuts

These shortcuts help create, open, save, and manage files.

| Operation | Windows / Linux | macOS |
|---|---|---|
| New File | `Ctrl + N` | `Cmd + N` |
| Open File | `Ctrl + O` | `Cmd + O` |
| Open Folder | `Ctrl + K`, then `Ctrl + O` | `Cmd + K`, then `Cmd + O` |
| Save | `Ctrl + S` | `Cmd + S` |
| Save As | `Ctrl + Shift + S` | `Cmd + Shift + S` |
| Save All | `Ctrl + K`, then `S` | `Cmd + Option + S` |
| Close Editor | `Ctrl + W` | `Cmd + W` |
| Reopen Closed Editor | `Ctrl + Shift + T` | `Cmd + Shift + T` |
| Close All Editors | `Ctrl + K`, then `W` | `Cmd + K`, then `W` |

# 🗁 Editor Navigation Shortcuts

Navigation shortcuts help move between files, lines, symbols, and editor groups.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Quick Open | `Ctrl + P` | `Cmd + P` |
| Go to Line | `Ctrl + G` | `Ctrl + G` |
| Go to Definition | `F12` | `F12` |
| Peek Definition | `Alt + F12` | `Option + F12` |
| Go to References | `Shift + F12` | `Shift + F12` |
| Go to Symbol in File | `Ctrl + Shift + O` | `Cmd + Shift + O` |
| Go to Symbol in Workspace | `Ctrl + T` | `Cmd + T` |
| Navigate Back | `Alt + Left` | `Ctrl + -` |
| Navigate Forward | `Alt + Right` | `Ctrl + Shift + -` |
| Switch Between Editors | `Ctrl + Tab` | `Ctrl + Tab` |

Some navigation commands depend on the installed language extension or language server.

# 🗁 Text Editing Shortcuts

These shortcuts help modify code efficiently.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Cut Line | `Ctrl + X` with no selection | `Cmd + X` with no selection |
| Copy Line | `Ctrl + C` with no selection | `Cmd + C` with no selection |
| Move Line Up | `Alt + Up` | `Option + Up` |
| Move Line Down | `Alt + Down` | `Option + Down` |
| Duplicate Line Up | `Shift + Alt + Up` | `Shift + Option + Up` |
| Duplicate Line Down | `Shift + Alt + Down` | `Shift + Option + Down` |
| Delete Line | `Ctrl + Shift + K` | `Cmd + Shift + K` |
| Insert Line Below | `Ctrl + Enter` | `Cmd + Enter` |
| Insert Line Above | `Ctrl + Shift + Enter` | `Cmd + Shift + Enter` |
| Indent Line | `Ctrl + ]` | `Cmd + ]` |
| Outdent Line | `Ctrl + [` | `Cmd + [` |
| Toggle Line Comment | `Ctrl + /` | `Cmd + /` |
| Toggle Block Comment | `Shift + Alt + A` | `Shift + Option + A` |
| Format Document | `Shift + Alt + F` | `Shift + Option + F` |

# 🗁 Multiple Cursor Shortcuts

Multiple cursors allow several editing locations to be modified simultaneously.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Insert Cursor Above | `Ctrl + Alt + Up` | `Option + Cmd + Up` |
| Insert Cursor Below | `Ctrl + Alt + Down` | `Option + Cmd + Down` |
| Add Selection to Next Match | `Ctrl + D` | `Cmd + D` |
| Select All Matching Occurrences | `Ctrl + Shift + L` | `Cmd + Shift + L` |
| Insert Cursor at Click Position | `Alt + Click` | `Option + Click` |
| Undo Last Cursor Operation | `Ctrl + U` | `Cmd + U` |

**Example: Rename Repeated Variables**

Original code:

```javascript
const price = 100;
const tax = price * 0.15;
const total = price + tax;

console.log(price, tax, total);
```

To rename every occurrence of `price`:

1. Place the cursor on `price`.
2. Press `Ctrl + D` repeatedly on Windows/Linux or `Cmd + D` on macOS to select matching occurrences.
3. Type the replacement name.

Alternatively, use Find and Replace when you need more control over the replacement scope.

# 🗁 Search and Replace Shortcuts

Search shortcuts are essential when working with large projects.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Find in File | `Ctrl + F` | `Cmd + F` |
| Replace in File | `Ctrl + H` | `Option + Cmd + F` |
| Find in Workspace | `Ctrl + Shift + F` | `Cmd + Shift + F` |
| Replace in Workspace | `Ctrl + Shift + H` | `Cmd + Shift + H` |
| Find Next Match | `Enter` | `Enter` |
| Find Previous Match | `Shift + Enter` | `Shift + Enter` |
| Toggle Search Case Sensitivity | `Alt + C` | `Option + Cmd + C` |
| Toggle Whole Word | `Alt + W` | `Option + Cmd + W` |
| Toggle Regular Expression | `Alt + R` | `Option + Cmd + R` |

Search options allow developers to locate text using:

* Case-sensitive matching.
* Whole-word matching.
* Regular expressions.
* File inclusion patterns.
* File exclusion patterns.

# 🗁 Code Folding Shortcuts

Code folding allows developers to collapse and expand source-code sections.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Fold Region | `Ctrl + Shift + [` | `Option + Cmd + [` |
| Unfold Region | `Ctrl + Shift + ]` | `Option + Cmd + ]` |
| Fold All | `Ctrl + K`, then `Ctrl + 0` | `Cmd + K`, then `Cmd + 0` |
| Unfold All | `Ctrl + K`, then `Ctrl + J` | `Cmd + K`, then `Cmd + J` |
| Fold Level 1 | `Ctrl + K`, then `Ctrl + 1` | `Cmd + K`, then `Cmd + 1` |
| Fold Level 2 | `Ctrl + K`, then `Ctrl + 2` | `Cmd + K`, then `Cmd + 2` |

These shortcuts are useful when navigating large classes, functions, configuration files, and nested structures.

# 🗁 Editor Group Shortcuts

VS Code supports multiple editor groups, allowing several files to be viewed simultaneously.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Split Editor | `Ctrl + \` | `Cmd + \` |
| Focus First Group | `Ctrl + 1` | `Cmd + 1` |
| Focus Second Group | `Ctrl + 2` | `Cmd + 2` |
| Focus Third Group | `Ctrl + 3` | `Cmd + 3` |
| Move Editor to Next Group | `Ctrl + K`, then `Ctrl + Right` | `Cmd + K`, then `Cmd + Right` |
| Move Editor to Previous Group | `Ctrl + K`, then `Ctrl + Left` | `Cmd + K`, then `Cmd + Left` |

Example workflow:

1. Open a JavaScript source file.
2. Split the editor.
3. Open a related test file in the second group.
4. Compare implementation and test code side by side.

# 🗁 Explorer and Sidebar Shortcuts

These shortcuts help control the VS Code interface.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Show or Hide Sidebar | `Ctrl + B` | `Cmd + B` |
| Focus Explorer | `Ctrl + Shift + E` | `Cmd + Shift + E` |
| Focus Search | `Ctrl + Shift + F` | `Cmd + Shift + F` |
| Focus Source Control | `Ctrl + Shift + G` | `Ctrl + Shift + G` |
| Focus Run and Debug | `Ctrl + Shift + D` | `Cmd + Shift + D` |
| Focus Extensions | `Ctrl + Shift + X` | `Cmd + Shift + X` |
| Show or Hide Panel | `Ctrl + J` | `Cmd + J` |

# 🗁 Terminal Shortcuts

Terminal shortcuts help execute commands without leaving the editor.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Toggle Integrated Terminal | `` Ctrl + ` `` | `` Cmd + ` `` |
| Create New Terminal | `Ctrl + Shift +` ` | `Cmd + Shift +` ` |
| Focus Terminal | `Ctrl +` ` | `Cmd +` ` |
| Split Terminal | `Ctrl + Shift + 5` | `Cmd + Shift + 5` |
| Clear Terminal | Command Palette | Command Palette |
| Close Terminal | `Ctrl + Shift + W` when terminal is focused | `Cmd + Shift + W` when terminal is focused |

Terminal shortcuts can vary depending on the operating system, terminal focus, and keybinding configuration.

# 🗁 Debugging Shortcuts

Debugging shortcuts help control program execution.

| Operation | Shortcut |
|---|---|
| Start Debugging | `F5` |
| Run Without Debugging | `Ctrl + F5` / `Ctrl + F5` |
| Stop Debugging | `Shift + F5` |
| Restart Debugging | `Ctrl + Shift + F5` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift + F11` |
| Toggle Breakpoint | `F9` |

On macOS, some function keys may require the `Fn` key depending on keyboard and system settings.

# 🗁 Source Control Shortcuts

VS Code provides keyboard shortcuts for common Git-related operations.

| Operation | Windows / Linux | macOS |
|---|---|---|
| Open Source Control | `Ctrl + Shift + G` | `Ctrl + Shift + G` |
| Commit Changes | `Ctrl + Enter` when the commit input is focused | `Cmd + Enter` when the commit input is focused |
| View Changes | Use Source Control view | Use Source Control view |
| Open Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |

Many source-control commands are available through the Command Palette and context menus. Exact shortcuts depend on the active view and installed extensions.

# 🗁 Window and Interface Shortcuts

| Operation | Windows / Linux | macOS |
|---|---|---|
| New Window | `Ctrl + Shift + N` | `Cmd + Shift + N` |
| Close Window | `Alt + F4` | `Cmd + Shift + W` |
| Toggle Full Screen | `F11` | `Ctrl + Cmd + F` |
| Zoom In | `Ctrl + =` | `Cmd + =` |
| Zoom Out | `Ctrl + -` | `Cmd + -` |
| Reset Zoom | `Ctrl + Numpad 0` | `Cmd + Numpad 0` |

# 🗁 Keyboard Shortcut Sequences

Some VS Code shortcuts use key sequences, also called chord shortcuts.

For example:

```text id="ny9yaz"
Ctrl + K
Ctrl + S
```

This opens Keyboard Shortcuts on Windows/Linux.

The first key combination starts the chord, and the second completes it.

A chord is different from pressing all keys simultaneously.

# 🗁 Keyboard Shortcuts Reference

VS Code provides official shortcut reference sheets for supported platforms.

* [Windows Keyboard Shortcuts](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)
* [macOS Keyboard Shortcuts](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-macos.pdf)
* [Linux Keyboard Shortcuts](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-linux.pdf)

These references are useful for reviewing default keybindings.

# 🗁 Custom Keyboard Shortcuts

VS Code allows developers to customize existing shortcuts and create new ones.

Open Keyboard Shortcuts:

```text id="9q9jge"
Ctrl + K
Ctrl + S
```

On macOS:

```text id="n2d8fw"
Cmd + K
Cmd + S
```

The graphical interface provides:

* Search by command.
* Search by existing key combination.
* Change keybinding.
* Remove keybinding.
* Add custom keybinding.

# 🗁 keybindings.json

Custom shortcuts are stored in `keybindings.json`.

Open it using the Command Palette:

```text id="0a1bx8"
Preferences: Open Keyboard Shortcuts (JSON)
```

Example:

```json id="j6w99m"
[
    {
        "key": "ctrl+alt+f",
        "command": "editor.action.formatDocument",
        "when": "editorTextFocus"
    },
    {
        "key": "ctrl+alt+t",
        "command": "workbench.action.terminal.toggleTerminal"
    },
    {
        "key": "ctrl+alt+n",
        "command": "workbench.action.files.newUntitledFile"
    }
]
```

Each keybinding defines:

| Property | Purpose |
|---|---|
| `key` | Keyboard combination |
| `command` | Command identifier to execute |
| `when` | Optional context condition |
| `args` | Optional arguments passed to the command |

**Context Conditions**

The `when` clause controls when a shortcut is active.

Example:

```json id="r7f2am"
[
    {
        "key": "ctrl+alt+r",
        "command": "editor.action.rename",
        "when": "editorTextFocus"
    }
]
```

The shortcut is available when the editor has focus.

# 🗁 Removing Shortcut Conflicts

A shortcut conflict occurs when multiple commands use the same keyboard combination under overlapping conditions.

To investigate:

1. Open Keyboard Shortcuts.
2. Search for the conflicting key combination.
3. Inspect the commands using that combination.
4. Review their `when` conditions.
5. Modify or remove the conflicting keybinding.

Use the command:

```text id="g6kx5y"
Developer: Toggle Keyboard Shortcuts Troubleshooting
```

This helps identify which keybindings are activated when keys are pressed.

# 🗁 Keyboard Shortcut Best Practices

* Learn frequently used shortcuts before memorizing the entire reference.
* Prioritize editing, navigation, search, and terminal operations.
* Use the Command Palette when a shortcut is unfamiliar.
* Avoid creating unnecessary custom keybindings.
* Check for conflicts before assigning a new shortcut.
* Keep custom keybindings consistent across development machines when appropriate.
* Use platform-specific shortcuts when documenting team workflows.
* Practice shortcuts during normal development rather than memorizing them in isolation.

# 🗁 Practical Exercises

**Exercise: Editing Efficiency**

1. Create a JavaScript file.
2. Write several functions.
3. Duplicate a line using a keyboard shortcut.
4. Move a line up and down.
5. Create multiple cursors.
6. Toggle comments.
7. Format the document.

**Exercise: Navigation**

1. Create multiple source files.
2. Open files using Quick Open.
3. Search across the workspace.
4. Navigate to a function definition.
5. Return to the previous cursor location.
6. Split the editor into two groups.

**Exercise: Custom Shortcuts**

1. Open `keybindings.json`.
2. Add a custom shortcut for formatting a document.
3. Add a custom shortcut for opening the terminal.
4. Test both shortcuts.
5. Inspect and resolve any conflicts.

# 🗁 Expected Learning Outcomes

After completing this topic, you should be able to:

* Understand the VS Code keyboard shortcut system.
* Use shortcuts for file management and editing.
* Navigate files, symbols, and code efficiently.
* Work with multiple cursors and editor groups.
* Search and replace text across projects.
* Control the integrated terminal and debugger.
* Manage source-control operations through the editor.
* Customize keyboard shortcuts using `keybindings.json`.
* Diagnose and resolve shortcut conflicts.

Keyboard shortcuts become most valuable when they are integrated into everyday development workflows. Focus on frequently repeated operations first, then gradually expand your shortcut knowledge.
