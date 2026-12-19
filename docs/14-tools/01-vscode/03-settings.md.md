# VS Code Settings and Configuration

Visual Studio Code (VS Code) provides an extensive configuration system that allows developers to customize the editor, interface, terminal, extensions, formatting behavior, and development environment.

Settings can be configured through the graphical Settings interface or directly through JSON configuration files.

Understanding the settings system is essential for creating a consistent development environment across projects and machines.

### 🖆 Key Configuration Areas

* **Editor:** Fonts, indentation, formatting, cursor, scrolling, minimap, and code navigation.
* **Workbench:** Themes, sidebars, activity bar, status bar, tabs, and layout.
* **Files:** Auto-save, encoding, associations, exclusions, and file handling.
* **Terminal:** Shell configuration, cursor behavior, environment variables, and terminal appearance.
* **Extensions:** Extension-specific configuration and language tools.
* **Workspace:** Project-specific settings shared with a repository.
* **Profiles:** Separate configurations for different development workflows.
* **Settings Sync:** Synchronization across supported VS Code installations.

# 🗁 Opening VS Code Settings

There are several ways to access VS Code settings.

### 🖆 Settings Interface

Open the Settings interface using:

```text
Ctrl + ,
```

On macOS:

```text
Cmd + ,
```

Alternatively:

1. Open the Command Palette.
2. Search for `Preferences: Open Settings`.
3. Select the command.

### 🖆 Open settings.json

The graphical interface is convenient for discovering settings, but editing `settings.json` provides direct access to the configuration.

To open it:

1. Open the Command Palette.
2. Search for `Preferences: Open User Settings (JSON)`.
3. Select the command.

You can also use the JSON icon in the upper-right corner of the Settings interface to open the corresponding settings file.

### 🖆 Configuration Interface

The settings interface provides:

* Searchable configuration options.
* Descriptions of individual settings.
* Default values.
* Modified settings.
* Direct access to JSON configuration.

# 🗁 Settings Scopes

VS Code supports multiple settings scopes. Each scope controls a different level of configuration.

### 🖆 User Settings

User settings apply globally to the current VS Code user profile.

Typical location:

| Operating System | Location |
| --- | --- |
| Windows | `%APPDATA%\Code\User\settings.json` |
| Linux | `~/.config/Code/User/settings.json` |
| macOS | `~/Library/Application Support/Code/User/settings.json` |

Example:

```jsonc
{
    "editor.fontSize": 14,
    "editor.formatOnSave": true,
    "files.autoSave": "afterDelay"
}
```

Use user settings for preferences that should remain consistent across projects.

### 🖆 Workspace Settings

Workspace settings apply to a particular project or workspace.

For a single-folder project, VS Code typically stores them in:

```text
project/
└── .vscode/
    └── settings.json
```

Example:

```jsonc
{
    "editor.tabSize": 2,
    "editor.formatOnSave": true,
    "files.insertFinalNewline": true
}
```

Workspace settings are useful when a project requires specific formatting or editor behavior.

### 🖆 Folder Settings

A multi-root workspace can contain multiple folders. Folder-specific settings allow individual folders to have their own configuration.

For example:

```text
workspace/
├── frontend/
│   └── .vscode/
│       └── settings.json
├── backend/
│   └── .vscode/
│       └── settings.json
└── project.code-workspace
```

Not every setting supports folder-level configuration. The setting's scope determines where it can be applied.

### 🖆 Remote Settings

When using Remote SSH, WSL, or Dev Containers, VS Code can apply remote-specific settings.

These settings help configure behavior for the remote development environment independently of the local machine.

### 🖆 Settings Precedence

When a setting is available at multiple scopes, VS Code resolves the effective value according to its supported scope precedence.

A simplified conceptual hierarchy is:

```mermaid
flowchart TD
    A["VS Code Default Settings"] --> B["User Settings"]
    B --> C["Remote Settings"]
    C --> D["Workspace Settings"]
    D --> E["Folder Settings"]
    E --> F["Effective Setting"]
```

The exact precedence depends on the setting's scope. Not every setting participates in every scope.

# 🗁 settings.json Structure

The `settings.json` file uses JSON with comments (JSONC).

JSONC supports:

* Single-line comments.
* Multi-line comments.
* Trailing commas.
* Standard JSON values and objects.

Example:

```jsonc
{
    // Editor configuration
    "editor.fontSize": 14,
    "editor.fontFamily": "'JetBrains Mono', monospace",

    // Formatting
    "editor.formatOnSave": true,

    // File handling
    "files.autoSave": "afterDelay"
}
```

### 🖆 Common Value Types

| Type | Example |
| --- | --- |
| String | `"editor.fontSize": "14"` is a string, not a number |
| Number | `"editor.fontSize": 14` |
| Boolean | `"editor.formatOnSave": true` |
| Array | `"files.exclude": ["node_modules"]` |
| Object | `"files.associations": {"*.css": "tailwindcss"}` |
| Empty string | `"some.setting": ""` |
| Null | `"some.setting": null` |

An empty string is a valid string value. It is not interchangeable with `null`, `false`, or an omitted setting. Its meaning depends on the individual setting.

### 🖆 Language-Specific Settings

VS Code supports language-specific configuration using language identifiers.

Example:

```jsonc
{
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.tabSize": 2,
        "editor.formatOnSave": true
    },

    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.tabSize": 2,
        "editor.formatOnSave": true
    },

    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[markdown]": {
        "editor.formatOnSave": true,
        "editor.formatOnPaste": true
    }
}
```

Language-specific settings override corresponding general editor settings for the selected language, subject to the setting's scope.

# 🗁 Editor Settings

Editor settings control the appearance and behavior of the code editor.

### 🖆 Font Configuration

```jsonc
{
    "editor.fontFamily": "'JetBrains Mono', monospace",
    "editor.fontSize": 14,
    "editor.fontWeight": "normal",
    "editor.fontLigatures": true,
    "editor.lineHeight": 20
}
```

Important settings:

| Setting | Description |
| --- | --- |
| `editor.fontFamily` | Configures the editor font |
| `editor.fontSize` | Controls font size |
| `editor.fontWeight` | Controls font weight |
| `editor.fontLigatures` | Enables font ligatures |
| `editor.lineHeight` | Controls line height |

The selected font must be installed on the operating system. Otherwise, VS Code uses the next available font in the configured font family.

### 🖆 Inlay Hints

Inlay hints display additional information directly inside source code.

```jsonc
{
    "editor.inlayHints.enabled": "on",
    "editor.inlayHints.fontFamily": "'JetBrains Mono', monospace"
}
```

Inlay hints can display:

* Parameter names.
* Type information.
* Return types.
* Other language-service information.

The information available depends on the language extension and language server.

### 🖆 Formatting

```jsonc
{
    "editor.formatOnSave": true,
    "editor.formatOnPaste": true,
    "editor.formatOnType": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

| Setting | Description |
| --- | --- |
| `editor.formatOnSave` | Formats a document when saved |
| `editor.formatOnPaste` | Formats pasted content |
| `editor.formatOnType` | Formats content while typing when supported |
| `editor.defaultFormatter` | Selects the default formatting extension |

### 🖆 Indentation

```jsonc
{
    "editor.detectIndentation": false,
    "editor.tabSize": 4,
    "editor.indentSize": 4,
    "editor.insertSpaces": true
}
```

* `editor.detectIndentation`: Controls automatic indentation detection.
* `editor.tabSize`: Sets the visual width of a tab.
* `editor.indentSize`: Controls indentation size.
* `editor.insertSpaces`: Uses spaces instead of tab characters.

Disable automatic indentation detection when you want the configured indentation settings to remain consistent.

### 🖆 Cursor and Scrolling

```jsonc
{
    "editor.cursorBlinking": "expand",
    "editor.cursorStyle": "line",
    "editor.smoothScrolling": true,
    "editor.mouseWheelZoom": true,
    "editor.cursorSmoothCaretAnimation": "on"
}
```

### 🖆 Editor Behavior

```jsonc
{
    "editor.bracketPairColorization.enabled": true,
    "editor.linkedEditing": true,
    "editor.accessibilitySupport": "auto",
    "editor.links": false,
    "editor.minimap.enabled": true,
    "editor.minimap.renderCharacters": false,
    "editor.minimap.size": "fit",
    "editor.stickyScroll.enabled": false
}
```

Important settings:

* `editor.bracketPairColorization.enabled`: Highlights matching bracket pairs.
* `editor.linkedEditing`: Updates matching HTML or XML tags together when supported.
* `editor.accessibilitySupport`: Controls accessibility support.
* `editor.links`: Enables or disables clickable links in the editor.
* `editor.minimap.enabled`: Displays or hides the minimap.
* `editor.minimap.renderCharacters`: Controls character rendering in the minimap.
* `editor.minimap.size`: Controls minimap sizing.
* `editor.stickyScroll.enabled`: Controls sticky scroll.

### 🖆 Token Color Customization

TextMate token rules allow developers to customize syntax highlighting.

Example:

```jsonc
{
    "editor.tokenColorCustomizations": {
        "textMateRules": [
            {
                "scope": [
                    "keyword",
                    "keyword.control",
                    "keyword.operator",
                    "storage.type",
                    "entity.name.function",
                    "variable.language",
                    "support.function",
                    "meta.function-call",
                    "meta.class",
                    "meta.import",
                    "string.quoted",
                    "string.template",
                    "constant.language",
                    "markup.bold"
                ],
                "settings": {
                    "fontStyle": "italic"
                }
            }
        ]
    }
}
```

The `scope` values identify token categories. The `settings` object defines the visual styles to apply.

Possible font styles include:

* `italic`
* `bold`
* `underline`
* An empty string to remove the specified font style

The exact result depends on the active theme and the token scopes produced by the language grammar.

# 🗁 Workbench Settings

Workbench settings control the overall VS Code interface.

### 🖆 Theme and Appearance

```jsonc
{
    "workbench.colorTheme": "Dracula Theme",
    "workbench.iconTheme": "material-icon-theme",
    "workbench.tips.enabled": false,
    "workbench.startupEditor": "none"
}
```

Install the corresponding theme and icon extensions before selecting them.

### 🖆 Sidebar and Activity Bar

```jsonc
{
    "workbench.sideBar.location": "right",
    "workbench.activityBar.location": "default"
}
```

The sidebar can be positioned on the left or right. Activity bar options depend on the VS Code version and available layout settings.

### 🖆 Editor Tabs

```jsonc
{
    "workbench.editor.showTabs": "multiple",
    "workbench.editor.enablePreview": false,
    "breadcrumbs.enabled": false
}
```

* `workbench.editor.showTabs`: Controls editor tab visibility.
* `workbench.editor.enablePreview`: Controls preview editor behavior.
* `breadcrumbs.enabled`: Enables or disables editor breadcrumbs.

### 🖆 Explorer

```jsonc
{
    "explorer.confirmDelete": false,
    "explorer.expandSingleFolderWorkspaces": false,
    "explorer.compactFolders": false
}
```

* `explorer.confirmDelete`: Controls the deletion confirmation prompt.
* `explorer.expandSingleFolderWorkspaces`: Controls single-folder workspace expansion.
* `explorer.compactFolders`: Controls compact folder display.

### 🖆 Tree Appearance

```jsonc
{
    "workbench.tree.enableStickyScroll": false,
    "workbench.tree.renderIndentGuides": "none",
    "workbench.tree.indent": 8
}
```

These settings customize tree navigation and indentation.

### 🖆 Window Settings

```jsonc
{
    "window.menuBarVisibility": "compact",
    "window.titleBarStyle": "custom",
    "window.commandCenter": false,
    "chat.commandCenter.enabled": false
}
```

Some interface settings are platform-specific or may change between VS Code releases.

# 🗁 File Settings

File settings control saving, file associations, encoding, and file handling.

### 🖆 Auto Save

```jsonc
{
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 1000
}
```

Common auto-save values:

| Value | Behavior |
| --- | --- |
| `off` | Disables automatic saving |
| `afterDelay` | Saves after a configured delay |
| `onFocusChange` | Saves when the editor loses focus |
| `onWindowChange` | Saves when the window loses focus |

### 🖆 File Associations

File associations allow VS Code to recognize specific file extensions as particular languages.

```jsonc
{
    "files.associations": {
        "*.css": "tailwindcss",
        "*.config": "json",
        "*.env.example": "dotenv"
    }
}
```

The target language identifier must be supported by VS Code or an installed extension.

### 🖆 Other File Settings

```jsonc
{
    "files.encoding": "utf8",
    "files.eol": "\n",
    "files.insertFinalNewline": true,
    "files.trimTrailingWhitespace": true
}
```

These settings help maintain consistent file formatting across development environments.

# 🗁 Terminal Settings

Terminal settings control the integrated terminal inside VS Code.

```jsonc
{
    "terminal.integrated.cursorStyle": "line",
    "terminal.integrated.cursorStyleInactive": "line",
    "terminal.integrated.cursorBlinking": true,
    "terminal.integrated.accessibleViewPreserveCursorPosition": true
}
```

### 🖆 Common Terminal Settings

| Setting | Description |
| --- | --- |
| `terminal.integrated.cursorStyle` | Controls the active terminal cursor |
| `terminal.integrated.cursorStyleInactive` | Controls the inactive terminal cursor |
| `terminal.integrated.cursorBlinking` | Enables cursor blinking |
| `terminal.integrated.fontFamily` | Configures terminal font |
| `terminal.integrated.fontSize` | Configures terminal font size |
| `terminal.integrated.scrollback` | Controls retained terminal lines |

### 🖆 Shell Configuration

On Linux, the default shell can be configured through:

```jsonc
{
    "terminal.integrated.defaultProfile.linux": "bash"
}
```

The selected shell must be installed and available on the system.

# 🗁 Extension Settings

Extensions add functionality to VS Code and frequently introduce their own configuration options.

Extension settings are stored in the same settings files as built-in VS Code settings.

The following sections cover common development extensions.

# 🗁 Custom VS Code Settings Profiles

The following configurations are based on the supplied custom settings reference. They provide two starting points: a feature-rich profile and a minimal interface profile.

Install the referenced extensions and fonts before using settings that depend on them.

### 🖆 Setting 1: Feature-Rich Configuration

This configuration includes:

* Operator Mono and JetBrains Mono font fallbacks.
* Font ligatures and inlay hints.
* Automatic formatting.
* Syntax token customization.
* Dracula theme and Material Icon Theme.
* Right-side sidebar.
* Explorer and terminal customization.
* Prettier and ESLint integration.
* Tailwind CSS IntelliSense.
* MarkdownLint.
* CodeGeeX.
* Better Comments.

```json
{
    // --- Font Settings ---
    "editor.fontFamily": "'Operator Mono Lig Light', 'JetBrains Mono Light', monospace",
    "editor.fontLigatures": true,
    "editor.fontSize": 14,
    "editor.lineHeight": 16,
    "editor.inlayHints.enabled": "on",
    "editor.inlayHints.fontFamily": "'Operator Mono Lig Light', 'JetBrains Mono Light', monospace",

    // --- Formatting ---
    "editor.formatOnSave": true,
    "editor.formatOnPaste": true,
    "editor.formatOnType": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",

    // --- Cursor & Scrolling ---
    "editor.cursorBlinking": "expand",
    "editor.smoothScrolling": true,
    "editor.mouseWheelZoom": true,

    // --- Editor Behavior ---
    "editor.bracketPairColorization.enabled": true,
    "editor.linkedEditing": true,
    "editor.accessibilitySupport": "off",
    "editor.detectIndentation": false,
    "editor.indentSize": 4,
    "editor.links": false,
    "editor.minimap.enabled": true,
    "editor.minimap.renderCharacters": false,
    "editor.minimap.size": "fit",
    "editor.stickyScroll.enabled": false,

    // --- Token Style Overrides ---
    "editor.tokenColorCustomizations": {
        "textMateRules": [
            {
                "scope": [
                    "keyword",
                    "keyword.control",
                    "keyword.operator",
                    "storage.type",
                    "entity.name.function",
                    "variable.language",
                    "support.function",
                    "meta.function-call",
                    "meta.class",
                    "meta.import",
                    "string.quoted",
                    "string.template",
                    "constant.language",
                    "markup.bold"
                ],
                "settings": {
                    "fontStyle": "italic"
                }
            }
        ]
    },

    // --- Workbench UI ---
    "workbench.sideBar.location": "right",
    "workbench.tips.enabled": false,
    "workbench.startupEditor": "none",
    "workbench.colorTheme": "Dracula Theme",
    "workbench.iconTheme": "material-icon-theme",
    "workbench.layoutControl.enabled": false,
    "workbench.tree.enableStickyScroll": false,
    "workbench.tree.renderIndentGuides": "none",
    "workbench.tree.indent": 8,
    "workbench.editor.showTabs": "multiple",
    "workbench.editor.enablePreview": false,
    "breadcrumbs.enabled": false,

    // --- Explorer ---
    "explorer.confirmDelete": false,
    "explorer.expandSingleFolderWorkspaces": false,
    "explorer.compactFolders": false,

    // --- File Behavior ---
    "files.autoSave": "afterDelay",
    "files.associations": {
        "*.css": "tailwindcss"
    },

    // --- Terminal ---
    "terminal.integrated.cursorStyle": "line",
    "terminal.integrated.cursorStyleInactive": "line",
    "terminal.integrated.cursorBlinking": true,
    "terminal.integrated.accessibleViewPreserveCursorPosition": true,

    // --- Prettier ---
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    // --- ESLint ---
    "eslint.format.enable": true,
    "editor.codeActionsOnSave": {
        "source.fixAll": "explicit",
        "source.fixAll.eslint": "explicit",
        "source.fixAll.markdownlint": "explicit",
        "source.organizeImports": "explicit"
    },
    "eslint.validate": [
        "javascript",
        "javascriptreact",
        "typescript",
        "typescriptreact"
    ],

    // --- Tailwind IntelliSense ---
    "editor.quickSuggestions": {
        "strings": "on"
    },

    // --- MarkdownLint ---
    "[markdown]": {
        "editor.formatOnSave": true,
        "editor.formatOnPaste": true
    },

    // --- CodeGeeX ---
    "Codegeex.Privacy": false,
    "Codegeex.License": "",
    "Codegeex.Chat.LanguagePreference": "English",
    "Codegeex.Comment.LanguagePreference": "English",
    "Codegeex.SidebarUI.LanguagePreference": "English",
    "Codegeex.CommitMessage.LanguagePreference": "English",

    // --- Better Comments ---
    "better-comments.multilineComments": true,
    "better-comments.highlightPlainText": false,
    "better-comments.tags": [
        {
            "tag": "!",
            "color": "#1dd1a1"
        },
        {
            "tag": "?",
            "color": "#ff6b6b"
        },
        {
            "tag": "//",
            "color": "#474747",
            "strikethrough": true
        },
        {
            "tag": "---",
            "color": "#81ecec",
            "bold": true
        },
        {
            "tag": "todo",
            "color": "#222f3e",
            "backgroundColor": "#1dd1a1"
        },
        {
            "tag": "@",
            "color": "#222f3e",
            "backgroundColor": "#bced54"
        },
        {
            "tag": "fix",
            "color": "#222f3e",
            "backgroundColor": "#ff6b6b"
        },
        {
            "tag": "*",
            "color": "#98C379"
        }
    ],

    // --- Miscellaneous ---
    "extensions.ignoreRecommendations": true,
    "cSpell.userWords": [
        "Monokai"
    ],
    "window.menuBarVisibility": "compact",
    "window.titleBarStyle": "custom",
    "chat.commandCenter.enabled": false,
    "window.commandCenter": false,
    "glassit.alpha": 245,
    "markdown.preview.scrollPreviewWithEditor": true,
    "markdown.preview.scrollEditorWithPreview": true
}
```

### 🖆 Setting 2.1: Minimal Configuration

This configuration uses a more minimal interface, disables the minimap, hides selected interface elements, and includes the same general formatting and extension integrations.

```json
{
    // --- Font Settings ---
    "editor.fontFamily": "'Operator Mono Lig Light', 'JetBrains Mono Light', monospace",
    "editor.fontLigatures": true,
    "editor.fontSize": 14,
    "editor.lineHeight": 16,
    "editor.inlayHints.enabled": "on",
    "editor.inlayHints.fontFamily": "'Operator Mono Lig Light', 'JetBrains Mono Light', monospace",

    // --- Formatting ---
    "editor.formatOnPaste": true,
    "editor.formatOnType": true,
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "emmet.triggerExpansionOnTab": true,
    "editor.tabCompletion": "onlySnippets",

    // --- Cursor & Scrolling ---
    "editor.cursorBlinking": "expand",
    "editor.smoothScrolling": true,
    "editor.mouseWheelZoom": true,

    // --- Editor Behavior ---
    "editor.bracketPairColorization.enabled": true,
    "editor.linkedEditing": true,
    "editor.accessibilitySupport": "off",
    "editor.detectIndentation": false,
    "editor.indentSize": 4,
    "editor.links": false,
    "editor.minimap.enabled": false,
    "editor.minimap.renderCharacters": false,
    "editor.minimap.size": "fit",
    "editor.stickyScroll.enabled": false,

    // --- Token Style Overrides ---
    "editor.tokenColorCustomizations": {
        "textMateRules": [
            {
                "scope": [
                    "keyword",
                    "keyword.control",
                    "keyword.operator",
                    "storage.type",
                    "entity.name.function",
                    "variable.language",
                    "support.function",
                    "meta.function-call",
                    "meta.class",
                    "meta.import",
                    "string.quoted",
                    "string.template",
                    "constant.language",
                    "markup.bold"
                ],
                "settings": {
                    "fontStyle": "italic"
                }
            }
        ]
    },

    // --- Workbench UI ---
    "workbench.activityBar.location": "hidden",
    "workbench.statusBar.visible": false,
    "workbench.sideBar.location": "left",
    "workbench.tips.enabled": false,
    "workbench.startupEditor": "none",
    "workbench.colorTheme": "Dracula Theme",
    "workbench.iconTheme": "material-icon-theme",
    "workbench.layoutControl.enabled": false,
    "workbench.tree.enableStickyScroll": false,
    "workbench.tree.renderIndentGuides": "none",
    "workbench.tree.indent": 8,
    "workbench.editor.showTabs": "multiple",
    "breadcrumbs.enabled": false,

    // --- Explorer ---
    "explorer.confirmDelete": false,
    "explorer.expandSingleFolderWorkspaces": false,
    "explorer.compactFolders": false,

    // --- File Behavior ---
    "files.autoSave": "afterDelay",
    "files.associations": {
        "*.css": "tailwindcss"
    },

    // --- Terminal ---
    "terminal.integrated.cursorStyle": "line",
    "terminal.integrated.cursorStyleInactive": "line",
    "terminal.integrated.cursorBlinking": true,
    "terminal.integrated.accessibleViewPreserveCursorPosition": true,

    // --- Prettier ---
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    // --- ESLint ---
    "eslint.format.enable": true,
    "editor.codeActionsOnSave": {
        "source.fixAll": "explicit",
        "source.fixAll.eslint": "explicit",
        "source.fixAll.markdownlint": "explicit",
        "source.organizeImports": "explicit"
    },
    "eslint.validate": [
        "javascript",
        "javascriptreact",
        "typescript",
        "typescriptreact"
    ],

    // --- Tailwind IntelliSense ---
    "editor.quickSuggestions": {
        "strings": "on"
    },

    // --- MarkdownLint ---
    "[markdown]": {
        "editor.formatOnSave": true,
        "editor.formatOnPaste": true
    },

    // --- CodeGeeX ---
    "Codegeex.Privacy": false,
    "Codegeex.License": "",
    "Codegeex.Chat.LanguagePreference": "English",
    "Codegeex.Comment.LanguagePreference": "English",
    "Codegeex.SidebarUI.LanguagePreference": "English",
    "Codegeex.CommitMessage.LanguagePreference": "English",

    // --- Better Comments ---
    "better-comments.multilineComments": true,
    "better-comments.highlightPlainText": false,
    "better-comments.tags": [
        {
            "tag": "!",
            "color": "#1dd1a1"
        },
        {
            "tag": "?",
            "color": "#ff6b6b"
        },
        {
            "tag": "//",
            "color": "#474747",
            "strikethrough": true
        },
        {
            "tag": "---",
            "color": "#81ecec",
            "bold": true
        },
        {
            "tag": "todo",
            "color": "#222f3e",
            "backgroundColor": "#1dd1a1"
        },
        {
            "tag": "@",
            "color": "#222f3e",
            "backgroundColor": "#bced54"
        },
        {
            "tag": "fix",
            "color": "#222f3e",
            "backgroundColor": "#ff6b6b"
        },
        {
            "tag": "*",
            "color": "#98C379"
        },
        {
            "tag": "=====",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        },
        {
            "tag": "====",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        },
        {
            "tag": "===",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        },
        {
            "tag": "==",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        }
    ],

    // --- Miscellaneous ---
    "extensions.ignoreRecommendations": true,
    "cSpell.userWords": [
        "Monokai",
        "Noreturn",
        "strcmp",
        "Woorank"
    ],
    "window.menuBarVisibility": "compact",
    "window.titleBarStyle": "custom",
    "chat.commandCenter.enabled": false,
    "window.commandCenter": false,
    "glassit.alpha": 255,
    "git.openRepositoryInParentFolders": "never",
    "markdown.preview.scrollPreviewWithEditor": true,
    "markdown.preview.scrollEditorWithPreview": true
}
```

### 🖆 Setting 2.2: Minimal Configuration

```json
{
    // --- Font Settings ---
    "editor.fontFamily": "'Operator Mono Lig', 'JetBrains Mono Light', monospace",
    "editor.fontLigatures": true,
    "editor.fontSize": 14,
    "editor.lineHeight": 20,
    "editor.inlayHints.enabled": "on",
    "editor.inlayHints.fontFamily": "'Operator Mono Lig Light', 'JetBrains Mono Light', monospace",
    "editor.formatOnPaste": true,
    "editor.formatOnType": true,
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "emmet.triggerExpansionOnTab": true,
    "editor.tabCompletion": "onlySnippets",

    // --- Cursor & Scrolling ---
    "editor.cursorBlinking": "expand",
    "editor.smoothScrolling": true,
    "editor.mouseWheelZoom": true,

    // --- Editor Behavior ---
    "editor.bracketPairColorization.enabled": true,
    "editor.linkedEditing": true,
    "editor.accessibilitySupport": "off",
    "editor.detectIndentation": false,
    "editor.tabSize": 4,
    "editor.indentSize": 4,
    "editor.insertSpaces": true,
    "editor.links": false,
    "editor.minimap.enabled": false,
    "editor.stickyScroll.enabled": false,

    // --- Token Style Overrides ---
    "editor.tokenColorCustomizations": {
        "textMateRules": [
            {
                "scope": [
                    "keyword",
                    "keyword.control",
                    "keyword.operator",
                    "storage.type",
                    "entity.name.function",
                    "variable.language",
                    "support.function",
                    "meta.function-call",
                    "meta.class",
                    "meta.import",
                    "string.quoted",
                    "string.template",
                    "constant.language",
                    "markup.bold"
                ],
                "settings": {
                    "fontStyle": "italic"
                }
            }
        ]
    },

    // --- Workbench UI ---
    // "workbench.activityBar.location": "hidden",
    "workbench.statusBar.visible": false,
    "workbench.sideBar.location": "right",
    "workbench.tips.enabled": false,
    "workbench.colorTheme": "Monokai Pro (Filter Spectrum)",
    "workbench.iconTheme": "Night Owl Icons",
    "workbench.layoutControl.enabled": false,
    "workbench.tree.enableStickyScroll": false,
    "workbench.tree.renderIndentGuides": "none",
    "workbench.tree.indent": 8,
    "workbench.editor.showTabs": "multiple",
    "breadcrumbs.enabled": false,

    // --- Explorer ---
    "explorer.confirmDelete": false,
    "explorer.expandSingleFolderWorkspaces": false,
    "explorer.compactFolders": false,

    // --- File Behavior ---
    "files.autoSave": "afterDelay",
    "files.associations": {},

    // --- External Terminal: Ghostty ---
    "terminal.external.linuxExec": "ghostty",

    // --- Integrated Terminal: Default Shell ---
    "terminal.integrated.defaultProfile.linux": "zsh",

    // --- Integrated Terminal: Host Shells (Flatpak) ---
    "terminal.integrated.profiles.linux": {
        "bash": {
            "path": "/usr/bin/flatpak-spawn",
            "args": ["--host", "bash", "-l"],
            "icon": "terminal-bash"
        },
        "zsh": {
            "path": "/usr/bin/flatpak-spawn",
            "args": ["--host", "zsh", "-l"],
            "icon": "terminal"
        },
        "fish": {
            "path": "/usr/bin/flatpak-spawn",
            "args": ["--host", "fish", "-l"],
            "icon": "terminal"
        },
        "tmux": {
            "path": "/usr/bin/flatpak-spawn",
            "args": ["--host", "tmux"],
            "icon": "terminal"
        },
        "pwsh": {
            "path": "/usr/bin/flatpak-spawn",
            "args": ["--host", "pwsh", "-NoLogo"],
            "icon": "terminal-powershell"
        }
    },

    // --- Integrated Terminal: Appearance ---
    "terminal.integrated.fontFamily": "JetBrainsMono Nerd Font",
    "terminal.integrated.fontSize": 14,
    "terminal.integrated.fontWeight": "normal",
    "terminal.integrated.cursorStyle": "line",
    "terminal.integrated.cursorStyleInactive": "line",
    "terminal.integrated.cursorBlinking": true,
    "terminal.integrated.smoothScrolling": true,
    "terminal.integrated.accessibleViewPreserveCursorPosition": true,

    // --- Prettier ---
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[javascriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[typescriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
    "[markdown]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.formatOnSave": true,
        "editor.formatOnPaste": true
    },

    // --- ESLint ---
    "eslint.format.enable": true,
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit",
        "source.fixAll.markdownlint": "explicit",
        "source.organizeImports": "explicit"
    },
    "eslint.validate": [
        "javascript",
        "javascriptreact",
        "typescript",
        "typescriptreact"
    ],

    // --- Tailwind IntelliSense ---
    "editor.quickSuggestions": {
        "strings": "on"
    },

    // --- CodeGeeX ---
    "Codegeex.Privacy": false,
    "Codegeex.License": "",
    "Codegeex.Chat.LanguagePreference": "English",
    "Codegeex.Comment.LanguagePreference": "English",
    "Codegeex.SidebarUI.LanguagePreference": "English",
    "Codegeex.CommitMessage.LanguagePreference": "English",

    // --- Better Comments ---
    "better-comments.multilineComments": true,
    "better-comments.highlightPlainText": false,
    "better-comments.tags": [
        {
            "tag": "!",
            "color": "#1dd1a1"
        },
        {
            "tag": "?",
            "color": "#ff6b6b"
        },
        {
            "tag": "//",
            "color": "#474747",
            "strikethrough": true
        },
        {
            "tag": "---",
            "color": "#81ecec",
            "bold": true
        },
        {
            "tag": "todo",
            "color": "#222f3e",
            "backgroundColor": "#1dd1a1"
        },
        {
            "tag": "@",
            "color": "#222f3e",
            "backgroundColor": "#bced54"
        },
        {
            "tag": "fix",
            "color": "#222f3e",
            "backgroundColor": "#ff6b6b"
        },
        {
            "tag": "*",
            "color": "#98C379"
        },
        {
            "tag": "=====",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        },
        {
            "tag": "====",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        },
        {
            "tag": "===",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        },
        {
            "tag": "==",
            "color": "#F0F0F0",
            "backgroundColor": "#91009E"
        }
    ],

    // --- Misc ---
    "extensions.ignoreRecommendations": true,
    "cSpell.userWords": [
        "Monokai",
        "Noreturn",
        "strcmp",
        "Woorank"
    ],

    "window.titleBarStyle": "custom",
    "chat.commandCenter.enabled": false,
    "window.commandCenter": false,
    "glassit.alpha": 255,
    "git.openRepositoryInParentFolders": "never",

    // --- Markdown Preview ---
    "markdown.preview.scrollPreviewWithEditor": true,
    "markdown.preview.scrollEditorWithPreview": true,

    // --- ChatGPT ---
    "chatgpt.cliExecutable": "",
    "chat.titleBar.openInAgentsWindow.enabled": false,

    // --- Snippets ---
    "[snippets]": {
        "editor.defaultFormatter": "vscode.json-language-features"
    },

    // --- Workbench Browser ---
    "workbench.browser.showInTitleBar": true,

    // --- Extension Support ---
    "extensions.supportAgentsWindow": {
        "monokai.theme-monokai-pro-vscode": true
    },

    "workbench.startupEditor": "none",
    "chat.titleBar.signIn.enabled": false,
    "window.menuBarVisibility": "compact"
}
```

### 🖆 Choosing Between the Profiles

| Feature | Setting 1 | Setting 2 |
| --- | --- | --- |
| Sidebar | Right | Left |
| Activity bar | Default | Hidden |
| Status bar | Visible | Hidden |
| Minimap | Enabled | Disabled |
| Editor tabs | Multiple | Multiple |
| Preview editor | Disabled | Default |
| Font ligatures | Enabled | Enabled |
| Automatic formatting | Enabled | Enabled |
| Prettier | Configured | Configured |
| ESLint | Configured | Configured |
| Better Comments | Configured | Configured |

These are starting configurations, not universal defaults. Adjust them according to your display, accessibility requirements, extensions, and development workflow.

# 🗁 Installing Fonts on Ubuntu

VS Code can use any font installed on the operating system.

The following instructions install three fonts commonly used for programming and note-taking.

### 🖆 Fira Code

Fira Code is a monospaced programming font with programming ligatures.

Install it through Ubuntu's package manager:

```bash
sudo apt update
sudo apt install fonts-firacode -y
```

Refresh the font cache:

```bash
fc-cache -fv
```

Verify installation:

```bash
fc-list | grep -i "Fira Code"
```

Configure VS Code:

```jsonc
{
    "editor.fontFamily": "'Fira Code', monospace",
    "editor.fontLigatures": true
}
```

Restart VS Code if the font does not appear immediately.

### 🖆 JetBrains Mono

JetBrains Mono is designed for programming and provides a clear distinction between commonly confused characters.

Install it:

```bash
sudo apt update
sudo apt install fonts-jetbrains-mono -y
```

Refresh the font cache:

```bash
fc-cache -fv
```

Verify installation:

```bash
fc-list | grep -i "JetBrains Mono"
```

Configure VS Code:

```jsonc
{
    "editor.fontFamily": "'JetBrains Mono', monospace",
    "editor.fontLigatures": true
}
```

### 🖆 Patrick Hand

Patrick Hand is a handwriting-style font that can be useful for certain reading or note-taking workflows.

Create a local font directory:

```bash
mkdir -p ~/.local/share/fonts
```

Download the font:

```bash
wget -O ~/.local/share/fonts/PatrickHand-Regular.ttf \
    https://github.com/google/fonts/raw/main/ofl/patrickhand/PatrickHand-Regular.ttf
```

Refresh the font cache:

```bash
fc-cache -fv
```

Verify installation:

```bash
fc-list | grep -i "Patrick Hand"
```

Configure VS Code:

```jsonc
{
    "editor.fontFamily": "'Patrick Hand', monospace"
}
```

For programming, a monospaced font is generally preferable because it maintains consistent character widths.

### 🖆 Font Installation Troubleshooting

If a font does not appear:

1. Confirm that the font file exists.
2. Run `fc-cache -fv`.
3. Verify the exact font family using `fc-list`.
4. Check the spelling in `editor.fontFamily`.
5. Restart VS Code.

Example:

```bash
fc-match "JetBrains Mono"
```

This command shows which installed font will be used for the requested family.

# 🗁 Prettier Extension Configuration

Prettier is a code formatter that automatically formats supported source files.

It supports JavaScript, TypeScript, JSON, CSS, HTML, Markdown, and many other formats.

### 🖆 Step 1: Install the Prettier Extension

Install:

```text
Prettier - Code formatter
Publisher: Prettier
Extension ID: esbenp.prettier-vscode
```

### 🖆 Step 2: Install Prettier in the Project

Install Prettier as a development dependency.

Using npm:

```bash
npm install --save-dev --save-exact prettier
```

Using Yarn:

```bash
yarn add --dev --exact prettier
```

Using pnpm:

```bash
pnpm add -D prettier
```

Installing Prettier locally makes the project's formatter version explicit and reproducible.

### 🖆 Step 3: Create Prettier Configuration

Create a `.prettierrc.json` file in the project root.

```json
{
    "printWidth": 80,
    "tabWidth": 4,
    "useTabs": false,
    "semi": true,
    "singleQuote": true,
    "trailingComma": "es5",
    "bracketSpacing": true,
    "bracketSameLine": true,
    "arrowParens": "avoid"
}
```

Important options:

| Option | Description |
| --- | --- |
| `printWidth` | Preferred line width |
| `tabWidth` | Number of spaces per indentation level |
| `useTabs` | Uses tabs instead of spaces |
| `semi` | Adds semicolons |
| `singleQuote` | Uses single quotes where supported |
| `trailingComma` | Controls trailing commas |
| `bracketSpacing` | Controls spacing inside object braces |
| `bracketSameLine` | Controls closing bracket placement |
| `arrowParens` | Controls parentheses around arrow function parameters |

Prettier's behavior can vary by parser and file type.

### 🖆 Step 4: Configure Prettier in VS Code

Open User Settings or the project's `.vscode/settings.json`.

```jsonc
{
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true,
    "editor.formatOnPaste": true,
    "editor.formatOnType": true,

    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[javascriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[typescriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[json]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[css]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[markdown]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    }
}
```

### 🖆 Step 5: Run Prettier Manually

Format all supported files:

```bash
npx prettier --write .
```

Format individual files:

```bash
npx prettier --write src/index.js
```

Format JavaScript files:

```bash
npx prettier --write "**/*.js"
```

Format TypeScript files:

```bash
npx prettier --write "**/*.ts"
```

Using the local project installation through `npx` helps ensure the configured project version is used.

### 🖆 Step 6: Configure Prettier Ignore Rules

Create `.prettierignore`:

```text
node_modules/
dist/
build/
coverage/
.next/
```

Add generated files and directories that should not be formatted.

### 🖆 Step 7: Verify Prettier

1. Open a supported source file.
2. Introduce inconsistent formatting.
3. Save the file.
4. Confirm that the formatter updates the document.

If formatting does not work:

* Confirm the extension is installed and enabled.
* Verify the selected default formatter.
* Check whether workspace settings override user settings.
* Inspect the Prettier output channel.
* Confirm that the file type is supported.

# 🗁 ESLint Extension Configuration

ESLint is a static analysis tool for JavaScript and TypeScript projects. It identifies code-quality problems and can automatically fix certain issues.

### 🖆 Step 1: Install the ESLint Extension

Install:

```text
ESLint
Publisher: Microsoft
Extension ID: dbaeumer.vscode-eslint
```

### 🖆 Step 2: Install ESLint in the Project

Install ESLint:

```bash
npm install --save-dev eslint
```

For TypeScript projects, install the TypeScript ESLint packages:

```bash
npm install --save-dev typescript typescript-eslint
```

For React projects, install the relevant React plugins when needed:

```bash
npm install --save-dev eslint-plugin-react eslint-plugin-react-hooks
```

For Next.js projects:

```bash
npm install --save-dev eslint-config-next
```

Use the packages and configuration supported by the project's ESLint version.

### 🖆 Step 3: Create ESLint Configuration

Modern ESLint uses flat configuration by default.

Create `eslint.config.js`:

```javascript
const js = require('@eslint/js');

module.exports = [
    {
        ignores: [
            'node_modules/**',
            'dist/**',
            'build/**',
            'coverage/**',
        ],
    },
    js.configs.recommended,
    {
        files: ['**/*.{js,jsx}'],
        languageOptions: {
            ecmaVersion: 'latest',
            sourceType: 'module',
            globals: {
                console: 'readonly',
                window: 'readonly',
                document: 'readonly',
            },
        },
        rules: {
            'no-unused-vars': 'warn',
            'no-undef': 'error',
        },
    },
];
```

Install the JavaScript recommended configuration:

```bash
npm install --save-dev @eslint/js
```

This is a basic JavaScript example. TypeScript, React, and Next.js projects need their corresponding parser, plugin, and framework configurations.

### 🖆 Step 4: Configure ESLint for VS Code

Add the following to `.vscode/settings.json` or the appropriate user settings file:

```jsonc
{
    "eslint.format.enable": true,
    "eslint.validate": [
        "javascript",
        "javascriptreact",
        "typescript",
        "typescriptreact"
    ],

    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit"
    },

    "eslint.alwaysShowStatus": true
}
```

The `explicit` value runs the code action on an explicit save operation. Other supported values and behavior depend on the VS Code and ESLint extension versions.

### 🖆 Step 5: Add ESLint Scripts

Add scripts to `package.json`:

```json
{
    "scripts": {
        "lint": "eslint .",
        "lint:fix": "eslint . --fix"
    }
}
```

Run ESLint:

```bash
npm run lint
```

Automatically fix supported issues:

```bash
npm run lint:fix
```

### 🖆 Step 6: Verify ESLint

1. Open a JavaScript or TypeScript file.
2. Introduce an intentional linting issue.
3. Check whether ESLint reports the issue.
4. Save the file to test configured automatic fixes.
5. Run the lint script to verify the project configuration.

### 🖆 ESLint Troubleshooting

If ESLint does not work:

* Confirm that ESLint is installed in the project.
* Confirm that the extension is enabled.
* Verify that `eslint.config.js` is valid.
* Check the ESLint output channel.
* Confirm that the file extension is included in the extension's validation settings.
* Verify that the installed parser and plugins support the project's language version.

# 🗁 Prettier and ESLint Integration

Prettier and ESLint solve different problems.

| Tool | Primary Responsibility |
| --- | --- |
| Prettier | Code formatting |
| ESLint | Code-quality and linting rules |
| ESLint auto-fix | Automatically fixes supported linting problems |

Using both tools together provides consistent formatting and code-quality checks.

### 🖆 Recommended Responsibilities

* Let Prettier control formatting.
* Let ESLint control code-quality rules.
* Avoid maintaining conflicting formatting rules in ESLint.
* Use `eslint-config-prettier` to disable ESLint rules that conflict with Prettier when appropriate.

Install the compatibility configuration:

```bash
npm install --save-dev eslint-config-prettier
```

For flat configuration, add it after the configurations whose conflicting formatting rules should be disabled:

```javascript
const js = require('@eslint/js');
const prettier = require('eslint-config-prettier');

module.exports = [
    js.configs.recommended,
    prettier,
];
```

### 🖆 Recommended VS Code Settings

```jsonc
{
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode",

    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[javascriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[typescriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit"
    }
}
```

This configuration uses Prettier for document formatting and ESLint for supported source-code fixes.

# 🗁 Settings Profiles

VS Code profiles allow developers to maintain independent configurations for different workflows.

For example:

* Frontend development.
* Backend development.
* Full-stack development.
* Documentation.
* Python development.
* Minimal editing.

### 🖆 Creating a Profile

1. Open the Manage menu.
2. Select Profiles.
3. Choose Create Profile.
4. Enter a profile name.
5. Select the configuration components to copy or customize.

Each profile can maintain its own:

* Settings.
* Extensions.
* Keyboard shortcuts.
* Snippets.
* User interface preferences.

### 🖆 Switching Profiles

Open the Profiles menu and select the profile you want to activate.

Profiles help prevent unrelated extension and configuration requirements from affecting every development environment.

# 🗁 Settings Sync

Settings Sync allows supported VS Code installations to synchronize configuration through a signed-in account.

### 🖆 Synchronizable Data

Depending on the selected synchronization options, VS Code can synchronize:

* Settings.
* Keyboard shortcuts.
* Extensions.
* User snippets.
* User tasks.
* UI state.
* Profiles.

### 🖆 Enable Settings Sync

1. Open the Accounts menu.
2. Select Backup and Sync Settings.
3. Sign in using a supported account provider.
4. Choose which configuration categories to synchronize.

### 🖆 Settings Sync Considerations

* Workspace settings are generally stored with the project, not treated as global user settings.
* Machine-specific settings may need different values.
* Extensions may behave differently across operating systems.
* Sensitive credentials should not be stored in ordinary settings files.
* Conflicting configurations should be reviewed before synchronization.

# 🗁 Workspace Configuration Example

A project can store shared VS Code settings inside its `.vscode` directory.

Example structure:

```text
my-project/
├── .vscode/
│   ├── settings.json
│   ├── extensions.json
│   └── tasks.json
├── src/
├── package.json
├── eslint.config.js
└── .prettierrc.json
```

### 🖆 `.vscode/settings.json`

```jsonc
{
    "editor.formatOnSave": true,
    "editor.insertSpaces": true,
    "editor.tabSize": 2,
    "files.insertFinalNewline": true,
    "files.trimTrailingWhitespace": true,

    "editor.defaultFormatter": "esbenp.prettier-vscode",

    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit"
    },

    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },

    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    }
}
```

### 🖆 `.vscode/extensions.json`

Recommend useful extensions to contributors:

```json
{
    "recommendations": [
        "esbenp.prettier-vscode",
        "dbaeumer.vscode-eslint"
    ]
}
```

This allows VS Code to suggest project-relevant extensions when a developer opens the workspace.

### 🖆 Why Workspace Configuration Matters

Workspace configuration helps teams maintain consistent editor behavior without requiring every developer to manually reproduce the same settings.

Keep machine-specific preferences in user settings and project conventions in workspace settings.

# 🗁 Configuration Loading and Troubleshooting

### 🖆 Configuration Workflow

```mermaid
flowchart TD
    A["Start VS Code"] --> B["Load User Profile"]
    B --> C["Load User Settings"]
    C --> D["Open Workspace"]
    D --> E["Load Workspace Settings"]
    E --> F["Load Folder or Remote Settings When Applicable"]
    F --> G["Load Installed Extension Contributions"]
    G --> H["Resolve Effective Settings"]
    H --> I["Apply Editor and Workbench Configuration"]
```

This is a simplified conceptual workflow. Actual settings resolution depends on configuration scope, workspace type, remote environment, and extension contributions.

### 🖆 Find a Setting

If you do not know the name of a setting:

1. Open Settings.
2. Search using a keyword.
3. Inspect the setting description.
4. Change the value.
5. Open `settings.json` to inspect the resulting configuration.

### 🖆 Reset a Setting

To reset a setting:

1. Open Settings.
2. Search for the setting.
3. Select the gear menu.
4. Choose Reset Setting.

Alternatively, remove the corresponding property from the appropriate JSON settings file.

### 🖆 Identify Conflicting Settings

If a setting does not behave as expected:

1. Check User Settings.
2. Check Workspace Settings.
3. Check Folder Settings if using a multi-root workspace.
4. Check Remote Settings if using a remote environment.
5. Inspect language-specific overrides.
6. Check whether an extension contributes or modifies the behavior.

### 🖆 Inspect Extension Output

For extension-related problems:

1. Open the Output panel.
2. Select the relevant extension from the output-channel dropdown.
3. Inspect errors and diagnostic messages.
4. Verify the extension version and project dependencies.

### 🖆 Common Problems

| Problem | Possible Cause | Solution |
| --- | --- | --- |
| Font not applied | Font not installed | Install and verify the font |
| Formatting does not run | Wrong default formatter | Select the correct formatter |
| Save does not format | Formatting disabled or overridden | Inspect effective settings |
| ESLint does not report issues | Invalid configuration or missing dependency | Check ESLint configuration and output |
| Settings do not synchronize | Sync disabled or account issue | Review Settings Sync |
| Workspace settings ignored | Unsupported setting scope | Check the setting's scope |
| Theme not applied | Theme extension missing | Install and activate the theme |
| File opened with wrong language | Incorrect file association | Review `files.associations` |

# 🗁 Best Practices

### 🖆 Separate User and Workspace Settings

Use user settings for personal preferences and workspace settings for project conventions.

### 🖆 Keep Project Configuration Reproducible

Store shared formatter and linting configuration in the repository.

### 🖆 Avoid Excessive Extensions

Install extensions that provide meaningful value to the development workflow. Too many extensions can increase resource consumption and introduce conflicts.

### 🖆 Use Consistent Formatting

Use one primary formatter per language and avoid competing format-on-save configurations.

### 🖆 Review Settings Before Sharing

Before committing `.vscode/settings.json`, remove personal or machine-specific settings that should not affect other contributors.

### 🖆 Keep Sensitive Information Outside Settings

Do not store passwords, API secrets, access tokens, or private credentials in settings files or version-controlled project configuration.

### 🖆 Document Non-Obvious Configuration

When a project requires unusual settings, document the reason so contributors understand why they exist.

# 🗁 Learning Outcomes

After completing this topic, you should be able to:

* Open and edit VS Code settings.
* Understand User, Workspace, Folder, and Remote settings.
* Configure editor fonts, indentation, formatting, and cursor behavior.
* Customize Workbench, Explorer, and terminal appearance.
* Install and configure programming fonts on Ubuntu.
* Create feature-rich and minimal VS Code profiles.
* Configure Prettier for automatic formatting.
* Configure ESLint for code-quality checks.
* Integrate Prettier and ESLint without unnecessary conflicts.
* Create project-level `.vscode` configuration.
* Configure Settings Sync and profiles.
* Troubleshoot settings conflicts and extension problems.
