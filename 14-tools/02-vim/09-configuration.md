# Vim Configuration

Vim configuration allows you to customize the editor's behavior, appearance, key mappings, editing preferences, and workflow.

Configuration is primarily managed through the `.vimrc` file on Unix-like systems and `_vimrc` or `vimrc` on Windows.

A well-structured configuration improves editing efficiency, consistency, and usability across projects.

# 🗁 Vim Configuration Files

Vim reads configuration settings from files during startup.

Common configuration locations include:

| Platform | Configuration File |
|---|---|
| Linux | `~/.vimrc` |
| macOS | `~/.vimrc` |
| Windows | `$HOME/_vimrc` |
| Windows alternative | `$VIM/_vimrc` |

Check the configuration file location:

```vim
:echo $MYVIMRC
```

Check Vim's runtime directory:

```vim
:echo $VIMRUNTIME
```

Open the current configuration file:

```vim
:edit $MYVIMRC
```

If the file does not exist, create it:

```vim
:edit ~/.vimrc
```

Save the configuration:

```vim
:write
```

# 🗁 Configuration Syntax

Vim configuration uses Ex commands.

A basic configuration consists of one command per line.

Example:

```vim
set number
set tabstop=4
set shiftwidth=4
set expandtab
syntax enable
```

Comments begin with a double quotation mark:

```vim
" Enable line numbers
set number

" Configure indentation
set tabstop=4
set shiftwidth=4
set expandtab
```

Commands can also be separated using a vertical bar:

```vim
set number | set cursorline
```

For maintainability, separate lines are generally preferable.

# 🗁 Reload Configuration

After changing `.vimrc`, reload it without restarting Vim:

```vim
:source $MYVIMRC
```

Short form:

```vim
:so $MYVIMRC
```

You can also source a configuration file explicitly:

```vim
:source ~/.vimrc
```

Reloading configuration applies the commands in the file again.

Some settings affect only future buffers or startup behavior, so restarting Vim may still be necessary for certain changes.

# 🗁 Basic Editor Settings

The `set` command enables or modifies Vim options.

Enable line numbers:

```vim
set number
```

Disable line numbers:

```vim
set nonumber
```

Enable relative line numbers:

```vim
set relativenumber
```

Disable relative line numbers:

```vim
set norelativenumber
```

Enable both absolute and relative numbering:

```vim
set number
set relativenumber
```

Show the current line and column:

```vim
set ruler
```

Highlight the current cursor line:

```vim
set cursorline
```

Highlight the current cursor column:

```vim
set cursorcolumn
```

Enable line wrapping:

```vim
set wrap
```

Disable line wrapping:

```vim
set nowrap
```

Show incomplete commands in the status area:

```vim
set showcmd
```

Display matching brackets:

```vim
set showmatch
```

# 🗁 Indentation Configuration

Indentation settings control how Vim handles tabs, spaces, and automatic indentation.

| Option | Purpose |
|---|---|
| `tabstop` | Number of screen columns occupied by a tab character |
| `shiftwidth` | Number of spaces used for indentation operations |
| `softtabstop` | Number of spaces inserted or removed when pressing Tab or Backspace |
| `expandtab` | Convert inserted tabs into spaces |
| `autoindent` | Copy the indentation of the previous line |
| `smartindent` | Apply additional indentation rules for programming languages |
| `cindent` | Use C-style indentation rules |

Example configuration:

```vim
set tabstop=4
set shiftwidth=4
set softtabstop=4
set expandtab
set autoindent
```

For C-like languages:

```vim
set cindent
```

A common four-space indentation profile is:

```vim
set tabstop=4
set shiftwidth=4
set softtabstop=4
set expandtab
```

Use project-specific conventions when working in repositories with established formatting rules.

# 🗁 Search Configuration

Search settings control matching behavior and highlighting.

Enable case-insensitive search:

```vim
set ignorecase
```

Prefer case-sensitive search when the pattern contains uppercase characters:

```vim
set smartcase
```

Highlight search matches:

```vim
set hlsearch
```

Enable incremental search highlighting:

```vim
set incsearch
```

Disable search highlighting:

```vim
set nohlsearch
```

Clear the current search highlighting:

```vim
:nohlsearch
```

A practical search configuration:

```vim
set ignorecase
set smartcase
set hlsearch
set incsearch
```

With `ignorecase` and `smartcase`, a lowercase pattern searches case-insensitively, while an uppercase character makes the search case-sensitive.

# 🗁 Completion Configuration

Vim supports several completion behaviors.

Enable command-line completion:

```vim
set wildmenu
```

Configure completion behavior:

```vim
set wildmode=longest:full,full
```

Display completion options:

```vim
set wildoptions=pum
```

The available options depend on the Vim version and build.

Configure a practical command-line completion profile:

```vim
set wildmenu
set wildmode=longest:full,full
```

# 🗁 Backup and Swap Configuration

Vim uses backup and swap files to help protect editing work.

Enable backup files:

```vim
set backup
```

Enable persistent undo:

```vim
set undofile
```

Set a dedicated backup directory:

```vim
set backupdir=~/.vim/backup//
```

Set a dedicated swap directory:

```vim
set directory=~/.vim/swap//
```

Set a persistent undo directory:

```vim
set undodir=~/.vim/undo//
```

Create the directories before enabling these settings:

```bash
mkdir -p ~/.vim/backup ~/.vim/swap ~/.vim/undo
```

A practical configuration:

```vim
set backup
set undofile
set backupdir=~/.vim/backup//
set directory=~/.vim/swap//
set undodir=~/.vim/undo//
```

The double trailing slash in these directory options helps Vim generate unique filenames that encode the original file path.

Backup, swap, and undo files serve different purposes:

| File Type | Purpose |
|---|---|
| Backup | Preserve an earlier version of a file |
| Swap | Support recovery after an interrupted editing session |
| Undo | Preserve undo history across editing sessions |

Persistent undo requires a writable undo directory.

# 🗁 Clipboard Configuration

Vim can integrate with the system clipboard when compiled with the necessary features.

Use the system clipboard as the default register:

```vim
set clipboard=unnamedplus
```

This makes normal yank, delete, and put operations use the `+` clipboard register.

Use the primary selection on supported systems:

```vim
set clipboard=unnamed
```

Inspect clipboard support:

```vim
:version
```

Check the feature programmatically:

```vim
:echo has('clipboard')
```

If clipboard integration is unavailable, use a Vim build with clipboard support or install an appropriate GUI or terminal integration.

# 🗁 Interface and Display Configuration

Configure the appearance of Vim.

Enable syntax highlighting:

```vim
syntax enable
```

Enable filetype detection:

```vim
filetype on
```

Enable filetype-specific plugins and indentation:

```vim
filetype plugin indent on
```

Set a color scheme:

```vim
colorscheme desert
```

Display line numbers:

```vim
set number
```

Highlight the current line:

```vim
set cursorline
```

Display the status line:

```vim
set laststatus=2
```

Show the current mode:

```vim
set showmode
```

Set the command-line height:

```vim
set cmdheight=1
```

The selected color scheme must be available in Vim's runtime or plugin directories.

# 🗁 Window and Split Configuration

Configure how Vim handles splits.

Open vertical splits to the right:

```vim
set splitright
```

Open horizontal splits below:

```vim
set splitbelow
```

Equalize split dimensions automatically:

```vim
set equalalways
```

Example:

```vim
set splitright
set splitbelow
set equalalways
```

These settings make multi-window editing more predictable.

# 🗁 Scrolling Configuration

Configure the number of context lines around the cursor.

```vim
set scrolloff=5
```

This attempts to keep at least five screen lines visible above and below the cursor when possible.

Set horizontal context:

```vim
set sidescrolloff=8
```

Configure horizontal scrolling:

```vim
set sidescroll=1
```

A practical configuration:

```vim
set scrolloff=5
set sidescrolloff=8
set sidescroll=1
```

# 🗁 File Encoding and Line Endings

Configure the character encoding:

```vim
set encoding=utf-8
```

Set the default file encoding:

```vim
set fileencoding=utf-8
```

Configure file format:

```vim
set fileformat=unix
```

Common file formats:

| Format | Line Ending |
|---|---|
| `unix` | LF |
| `dos` | CRLF |
| `mac` | CR in legacy files |

Inspect the current file format:

```vim
:set fileformat?
```

Inspect the file encoding:

```vim
:set fileencoding?
```

For modern development environments, UTF-8 and Unix line endings are common defaults. Follow the repository's `.editorconfig` or other project conventions when present.

# 🗁 Key Mapping Configuration

Mappings allow you to create custom keyboard shortcuts.

The main mapping commands include:

| Command | Purpose |
|---|---|
| `map` | Create mappings across multiple modes |
| `nmap` | Normal-mode mapping |
| `imap` | Insert-mode mapping |
| `vmap` | Visual-mode mapping |
| `cmap` | Command-line mapping |
| `nnoremap` | Non-recursive Normal-mode mapping |
| `inoremap` | Non-recursive Insert-mode mapping |
| `vnoremap` | Non-recursive Visual-mode mapping |
| `noremap` | Non-recursive mapping across multiple modes |
| `unmap` | Remove a mapping |
| `nunmap` | Remove a Normal-mode mapping |
| `iunmap` | Remove an Insert-mode mapping |

Prefer non-recursive mappings for most custom shortcuts.

Example:

```vim
nnoremap <Space> <Nop>
```

Disable the default Space behavior in Normal mode.

Create a shortcut to save the current file:

```vim
nnoremap <leader>w :write<CR>
```

Create a shortcut to quit:

```vim
nnoremap <leader>q :quit<CR>
```

Create a shortcut to save and quit:

```vim
nnoremap <leader>x :xit<CR>
```

Map `jj` to Escape in Insert mode:

```vim
inoremap jj <Esc>
```

The `<leader>` key is a configurable prefix for custom mappings.

Set the leader key before defining mappings:

```vim
let mapleader = " "
```

This example uses Space as the leader key.

# 🗁 Recursive and Non-Recursive Mappings

Recursive mappings allow the right-hand side of a mapping to trigger other mappings.

Non-recursive mappings prevent the right-hand side from being remapped.

Example:

```vim
nmap Q :quit<CR>
```

This creates a recursive Normal-mode mapping.

Non-recursive equivalent:

```vim
nnoremap Q :quit<CR>
```

Non-recursive mappings are generally easier to reason about because they avoid unexpected mapping chains.

Use recursive mappings only when remapping behavior is intentional.

# 🗁 Autocommands

Autocommands execute commands automatically when specific editor events occur.

The `autocmd` command associates an event with a pattern and an action.

General syntax:

```vim
autocmd {event} {pattern} {command}
```

Example:

```vim
autocmd BufWritePre *.js :%s/\s\+$//e
```

Remove trailing whitespace from JavaScript files before saving.

Automatically restore the last cursor position:

```vim
autocmd BufReadPost *
  \ if line("'\"") > 0 && line("'\"") <= line("$") |
  \   execute "normal! g`\"" |
  \ endif
```

Automatically set indentation for Python files:

```vim
autocmd FileType python
  \ setlocal tabstop=4 shiftwidth=4 softtabstop=4 expandtab
```

# 🗁 Autocommand Groups

Autocommand groups organize related automatic behavior.

Create a group:

```vim
augroup MyVimSettings
  autocmd!
  autocmd FileType python setlocal expandtab
  autocmd FileType javascript setlocal expandtab
augroup END
```

The `autocmd!` command clears existing autocommands in the current group before defining new ones.

This prevents duplicate autocommands when the configuration is sourced repeatedly.

Use named groups to keep configuration organized.

# 🗁 Filetype-Specific Settings

Use `FileType` autocommands to configure settings based on file type.

Example:

```vim
augroup FiletypeSettings
  autocmd!
  autocmd FileType javascript setlocal tabstop=2 shiftwidth=2 softtabstop=2 expandtab
  autocmd FileType typescript setlocal tabstop=2 shiftwidth=2 softtabstop=2 expandtab
  autocmd FileType json setlocal tabstop=2 shiftwidth=2 softtabstop=2 expandtab
  autocmd FileType python setlocal tabstop=4 shiftwidth=4 softtabstop=4 expandtab
  autocmd FileType go setlocal noexpandtab tabstop=4 shiftwidth=4
augroup END
```

Use `setlocal` to configure the current buffer or window rather than changing the global default.

# 🗁 Local and Global Options

Vim options can have different scopes.

| Scope | Command | Description |
|---|---|---|
| Global | `set` | Set an option globally or according to its option-specific behavior |
| Local | `setlocal` | Set an option for the current buffer or window |
| Global-local | `setglobal` | Set the global default for options supporting this scope |

Example:

```vim
set tabstop=4
setlocal shiftwidth=2
```

Inspect an option:

```vim
:set tabstop?
```

Inspect a local option:

```vim
:setlocal shiftwidth?
```

Inspect the global value:

```vim
:setglobal shiftwidth?
```

Not every option supports all three scopes. Vim's option help documents the scope of each setting.

# 🗁 Conditional Configuration

Vimscript supports conditional statements.

Example:

```vim
if has('syntax')
  syntax enable
endif
```

Check the operating system:

```vim
if has('unix')
  set shell=/bin/bash
endif
```

Configure clipboard behavior conditionally:

```vim
if has('clipboard')
  set clipboard=unnamedplus
endif
```

Check whether a feature is available before enabling it.

# 🗁 Environment Variables

Vim can access environment variables using `$VARIABLE`.

Example:

```vim
set backupdir=$HOME/.vim/backup//
```

Display an environment variable:

```vim
:echo $HOME
```

Set an environment variable from Vim:

```vim
:let $MY_VARIABLE = 'example'
```

Environment variables can help create portable configurations across systems.

# 🗁 Organizing a Vim Configuration

A maintainable `.vimrc` should group related settings.

A practical organization:

```text
.vimrc
├── General settings
├── Interface settings
├── Indentation settings
├── Search settings
├── Backup and undo settings
├── Clipboard settings
├── Window settings
├── Key mappings
├── Autocommands
└── Conditional settings
```

This structure makes configuration easier to maintain and troubleshoot.

# 🗁 Complete Practical Configuration

The following is a compact configuration suitable as a starting point for development work.

```vim
" Leader key
let mapleader = " "

" General behavior
set nocompatible
set hidden
set confirm
set mouse=a
set history=1000

" Interface
set number
set relativenumber
set cursorline
set showmatch
set ruler
set showcmd
set laststatus=2
set wildmenu
set wildmode=longest:full,full

" Indentation
set tabstop=4
set shiftwidth=4
set softtabstop=4
set expandtab
set autoindent

" Search
set ignorecase
set smartcase
set hlsearch
set incsearch

" Scrolling
set scrolloff=5
set sidescrolloff=8

" Splits
set splitright
set splitbelow

" Encoding
set encoding=utf-8
set fileencoding=utf-8
set fileformat=unix

" Clipboard
if has('clipboard')
  set clipboard=unnamedplus
endif

" Persistent undo
if has('persistent_undo')
  let s:undo_dir = expand('~/.vim/undo')
  if !isdirectory(s:undo_dir)
    call mkdir(s:undo_dir, 'p', 0700)
  endif
  let &undodir = s:undo_dir
  set undofile
endif

" Key mappings
nnoremap <leader>w :write<CR>
nnoremap <leader>q :quit<CR>
nnoremap <leader>x :xit<CR>

" Filetype configuration
filetype plugin indent on
syntax enable

" Filetype-specific indentation
augroup FiletypeSettings
  autocmd!
  autocmd FileType javascript,typescript,json setlocal tabstop=2 shiftwidth=2 softtabstop=2 expandtab
  autocmd FileType python setlocal tabstop=4 shiftwidth=4 softtabstop=4 expandtab
  autocmd FileType go setlocal noexpandtab tabstop=4 shiftwidth=4
augroup END
```

Before using the configuration, create the undo directory if necessary. The configuration also assumes that the selected options and features are supported by the installed Vim version.

# 🗁 Troubleshooting Configuration

| Problem | Possible Cause | Solution |
|---|---|---|
| Configuration changes do not apply | Configuration was not reloaded | Run `:source $MYVIMRC` |
| Vim ignores an option | Unsupported option or incorrect syntax | Inspect `:help option-name` |
| Mapping does not work | Another mapping overrides it | Inspect with `:verbose map` |
| Clipboard integration fails | Vim lacks clipboard support | Check `:version` |
| Persistent undo fails | Undo directory does not exist or is not writable | Create and verify the directory |
| File indentation is inconsistent | Filetype-specific settings override global values | Inspect `:setlocal` |
| Autocommands execute multiple times | Duplicate definitions exist | Use `augroup` and `autocmd!` |
| Color scheme cannot be found | Scheme is not installed or available in runtime paths | Check `:colorscheme` completion and runtime paths |

Useful diagnostic commands:

```vim
:scriptnames
:verbose set number?
:verbose map <leader>w
:verbose autocmd
:messages
```

# 🗁 Configuration Best Practices

* Keep configuration organized into logical sections.
* Use non-recursive mappings for predictable behavior.
* Set the leader key before defining custom mappings.
* Prefer `setlocal` for filetype-specific options.
* Group related autocommands using `augroup`.
* Use `autocmd!` to prevent duplicate group definitions.
* Check feature availability before enabling optional functionality.
* Keep backups and persistent undo in dedicated directories.
* Avoid copying large configurations without understanding their behavior.
* Test configuration changes incrementally.
* Keep project-specific formatting consistent with repository conventions.
* Use Vim's built-in help to verify option behavior and compatibility.

# 🗁 Practice Exercises

1. Locate and open your `.vimrc` file.
2. Enable line numbers and relative line numbers.
3. Configure four-space indentation.
4. Enable case-insensitive search with smart case.
5. Configure persistent undo.
6. Enable system clipboard integration if supported.
7. Set Space as the leader key.
8. Create a shortcut to save the current file.
9. Create an Insert-mode mapping for `jj`.
10. Configure vertical splits to open on the right.
11. Create a filetype-specific indentation rule for Python.
12. Create an autocommand group.
13. Add a conditional configuration using `has()`.
14. Reload the configuration without restarting Vim.
15. Diagnose an overridden mapping using `:verbose map`.

# 🗁 Further Reading

* Vim help: `:help vimrc`
* Vim help: `:help startup`
* Vim help: `:help options`
* Vim help: `:help set`
* Vim help: `:help map`
* Vim help: `:help autocmd`
* Vim help: `:help augroup`
* Vim help: `:help filetype`
* Vim help: `:help persistent-undo`
* Vim help: `:help clipboard`
* Vim help: `:help has()`
