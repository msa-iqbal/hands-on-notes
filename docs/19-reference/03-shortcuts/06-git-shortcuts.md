# Git Shortcuts

Git provides commands and keyboard-based workflows for managing version control, tracking changes, creating commits, switching branches, resolving conflicts, and collaborating with remote repositories.

Although Git is primarily operated through terminal commands rather than a dedicated graphical interface, shell aliases, terminal shortcuts, and Git-aware editors can make common workflows faster.

This reference covers Git command shortcuts, useful command combinations, shell aliases, interactive workflows, and VS Code Git integration.

# 🗁 Git Command Basics

Git commands generally follow this structure:

```bash
git [global-options] command [command-options] [arguments]
```

Common Git commands:

| Command | Description |
|---|---|
| `git init` | Initialize a repository |
| `git clone` | Clone a remote repository |
| `git status` | Display repository status |
| `git add` | Stage changes |
| `git commit` | Create a commit |
| `git log` | Display commit history |
| `git diff` | Compare changes |
| `git branch` | Manage branches |
| `git switch` | Switch branches |
| `git merge` | Merge branches |
| `git rebase` | Reapply commits onto another base |
| `git fetch` | Download remote updates |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Upload local commits |
| `git stash` | Temporarily store working changes |
| `git restore` | Restore working-tree files |
| `git reset` | Reset repository state |
| `git cherry-pick` | Apply selected commits |
| `git tag` | Manage release tags |

# 🗁 Repository Initialization and Cloning

| Command | Description |
|---|---|
| `git init` | Initialize a repository in the current directory |
| `git init project` | Create a repository in a new directory |
| `git clone URL` | Clone a remote repository |
| `git clone URL project` | Clone into a directory named `project` |
| `git clone --depth 1 URL` | Clone only the latest commit history |
| `git clone --branch main URL` | Clone a specific branch |
| `git remote -v` | Display configured remotes |
| `git remote add origin URL` | Add a remote named `origin` |
| `git remote remove origin` | Remove a remote |

**Typical workflow:**

```bash
# Create a new repository
mkdir my-project
cd my-project
git init

# Or clone an existing repository
git clone https://github.com/user/project.git
cd project
```

# 🗁 Repository Status and Inspection

| Command | Description |
|---|---|
| `git status` | Show working-tree status |
| `git status -s` | Show compact status |
| `git status --short` | Show short status |
| `git status -sb` | Show short status with branch information |
| `git log --oneline` | Display compact commit history |
| `git log --oneline --graph --all` | Display graphical commit history |
| `git log -5` | Display the latest five commits |
| `git show` | Display the latest commit details |
| `git show HEAD` | Display the current commit |
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git remote -v` | Show remote repository URLs |

**Useful inspection commands:**

```bash
# Compact repository status
git status -sb

# Display recent commits
git log --oneline -10

# Display branch history graph
git log --oneline --graph --decorate --all

# Display the latest commit
git show --stat HEAD
```

# 🗁 Staging and Committing Shortcuts

| Command | Description |
|---|---|
| `git add .` | Stage changes under the current directory |
| `git add -A` | Stage additions, modifications, and deletions across the working tree |
| `git add -u` | Stage modifications and deletions of tracked files |
| `git add -p` | Interactively stage selected changes |
| `git add filename` | Stage a specific file |
| `git commit -m "message"` | Create a commit with a message |
| `git commit -am "message"` | Stage modifications and deletions of tracked files and commit |
| `git commit --amend` | Modify the latest commit |
| `git commit --amend --no-edit` | Add staged changes to the latest commit without changing its message |
| `git commit --amend -m "message"` | Replace the latest commit message |
| `git reset HEAD filename` | Unstage a file while preserving its working-tree changes |

**Common commit workflow:**

```bash
# Inspect changes
git status

# Stage all changes
git add -A

# Create a commit
git commit -m "feat: add authentication"

# Verify the result
git log --oneline -1
```

# 🗁 Git Diff Shortcuts

Git diff commands help inspect modifications before staging or committing.

| Command | Description |
|---|---|
| `git diff` | Show unstaged changes |
| `git diff --cached` | Show staged changes |
| `git diff --staged` | Alias for `git diff --cached` |
| `git diff HEAD` | Show all changes compared with the current commit |
| `git diff --stat` | Show a change summary |
| `git diff --name-only` | Display changed filenames |
| `git diff --name-status` | Display changed filenames and statuses |
| `git diff --check` | Check for whitespace errors |
| `git diff HEAD~1 HEAD` | Compare the latest two commits |
| `git diff branch1..branch2` | Compare two branch tips |
| `git diff -- filename` | Compare changes in a specific file |

**Useful review workflow:**

```bash
# Review unstaged changes
git diff

# Review staged changes
git diff --staged

# Check whitespace problems
git diff --check

# Review changed filenames
git diff --name-status
```

# 🗁 Branch Management Shortcuts

Git branches allow developers to work on independent lines of development.

| Command | Description |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List all local and remote-tracking branches |
| `git branch -v` | Display branches with their latest commits |
| `git branch -vv` | Display branches with upstream tracking information |
| `git branch -r` | List remote-tracking branches |
| `git branch name` | Create a branch |
| `git switch name` | Switch to an existing branch |
| `git switch -c name` | Create and switch to a new branch |
| `git checkout name` | Switch branches using the older checkout command |
| `git checkout -b name` | Create and switch to a new branch |
| `git branch -m new-name` | Rename the current branch |
| `git branch -d name` | Delete a merged local branch |
| `git branch -D name` | Force-delete a local branch |
| `git switch -` | Switch to the previous branch |

**Example:**

```bash
# Create and switch to a feature branch
git switch -c feature/authentication

# Switch back to main
git switch main

# Switch to the previous branch
git switch -

# Rename the current branch
git branch -m feature/user-authentication

# Delete a merged branch
git branch -d feature/user-authentication
```

# 🗁 Merge and Rebase Shortcuts

| Command | Description |
|---|---|
| `git merge branch` | Merge a branch into the current branch |
| `git merge --no-ff branch` | Create a merge commit even when fast-forward is possible |
| `git merge --abort` | Abort an in-progress merge |
| `git rebase branch` | Reapply current branch commits onto another branch |
| `git rebase -i HEAD~3` | Interactively edit the latest three commits |
| `git rebase --continue` | Continue after resolving a rebase conflict |
| `git rebase --abort` | Abort an in-progress rebase |
| `git rebase --skip` | Skip the current commit during rebase |
| `git cherry-pick commit` | Apply a specific commit |
| `git cherry-pick --continue` | Continue after resolving a cherry-pick conflict |
| `git cherry-pick --abort` | Abort an in-progress cherry-pick |

**Example:**

```bash
# Switch to main
git switch main

# Merge feature branch
git merge feature/authentication

# Rebase feature branch onto main
git switch feature/authentication
git rebase main
```

# 🗁 Remote Repository Shortcuts

| Command | Description |
|---|---|
| `git remote -v` | Display remote URLs |
| `git remote show origin` | Display remote information |
| `git fetch` | Fetch updates from the default remote |
| `git fetch --all` | Fetch from all configured remotes |
| `git fetch --prune` | Fetch and remove stale remote-tracking references |
| `git pull` | Fetch and integrate updates |
| `git pull --rebase` | Fetch and rebase local commits onto upstream changes |
| `git push` | Push the current branch to its configured upstream |
| `git push -u origin branch` | Push and configure upstream tracking |
| `git push --all` | Push all local branches |
| `git push --tags` | Push all local tags |
| `git push origin --delete branch` | Delete a remote branch |

**Common synchronization workflow:**

```bash
# Fetch remote updates
git fetch origin

# Review remote branches
git branch -r

# Integrate updates using rebase
git pull --rebase origin main

# Push the current branch
git push
```

# 🗁 Stash Shortcuts

Git stash temporarily stores changes so you can work on another task without committing incomplete work.

| Command | Description |
|---|---|
| `git stash` | Stash tracked working-tree changes |
| `git stash push` | Create a stash |
| `git stash push -m "message"` | Create a named stash |
| `git stash -u` | Include untracked files |
| `git stash -a` | Include untracked and ignored files |
| `git stash list` | List saved stashes |
| `git stash show` | Display a stash summary |
| `git stash show -p` | Display the full stash diff |
| `git stash apply` | Apply the latest stash without removing it |
| `git stash apply stash@{1}` | Apply a specific stash |
| `git stash pop` | Apply and remove the latest stash |
| `git stash drop` | Delete the latest stash |
| `git stash drop stash@{1}` | Delete a specific stash |
| `git stash clear` | Remove all stashes |

**Example:**

```bash
# Save current changes
git stash push -m "unfinished authentication work"

# Switch to another branch
git switch main

# Return to the previous branch
git switch feature/authentication

# Restore the latest stash
git stash pop
```

# 🗁 Undo and Recovery Shortcuts

Git provides multiple ways to undo changes. The appropriate command depends on whether the changes are unstaged, staged, or committed.

| Command | Description |
|---|---|
| `git restore filename` | Discard unstaged changes in a file |
| `git restore .` | Discard unstaged changes in the current directory tree |
| `git restore --staged filename` | Unstage a file |
| `git reset HEAD filename` | Unstage a file |
| `git reset --soft HEAD~1` | Undo the latest commit while keeping changes staged |
| `git reset --mixed HEAD~1` | Undo the latest commit while keeping changes unstaged |
| `git reset --hard HEAD~1` | Reset to the previous commit and discard affected working-tree and index changes |
| `git revert commit` | Create a new commit that reverses an earlier commit |
| `git reflog` | Display recent reference movements |
| `git fsck --lost-found` | Inspect unreachable objects and repository integrity |

**Choose the appropriate operation:**

| Situation | Command |
|---|---|
| Discard unstaged changes | `git restore filename` |
| Unstage a file | `git restore --staged filename` |
| Undo a commit but keep staged changes | `git reset --soft HEAD~1` |
| Undo a commit but keep unstaged changes | `git reset --mixed HEAD~1` |
| Undo a local commit and discard its changes | `git reset --hard HEAD~1` |
| Reverse a published commit safely | `git revert commit` |
| Find a previous branch or commit reference | `git reflog` |

# 🗁 Git Log and History Shortcuts

| Command | Description |
|---|---|
| `git log --oneline` | Compact commit history |
| `git log --graph` | Display commit graph |
| `git log --all --oneline --graph --decorate` | Display all branch history |
| `git log -5` | Display five latest commits |
| `git log --stat` | Display file change statistics |
| `git log --name-only` | Display changed filenames |
| `git log --author="Name"` | Filter commits by author |
| `git log --since="7 days ago"` | Display commits from the last seven days |
| `git log --until="2026-01-01"` | Display commits before a date |
| `git log --grep="keyword"` | Search commit messages |
| `git log -- filename` | Display history for a file |
| `git show commit` | Display a commit |
| `git blame filename` | Show line-by-line commit attribution |
| `git shortlog -sn` | Summarize commits by author |

**Useful history command:**

```bash
git log --oneline --graph --decorate --all
```

# 🗁 Tag Management Shortcuts

Tags identify important repository versions, such as software releases.

| Command | Description |
|---|---|
| `git tag` | List tags |
| `git tag v1.0.0` | Create a lightweight tag |
| `git tag -a v1.0.0 -m "Release 1.0.0"` | Create an annotated tag |
| `git show v1.0.0` | Display tag information |
| `git tag -d v1.0.0` | Delete a local tag |
| `git push origin v1.0.0` | Push a specific tag |
| `git push origin --tags` | Push all tags |
| `git push origin --delete v1.0.0` | Delete a remote tag |

# 🗁 Git Configuration Shortcuts

Git configuration commands manage identity, editor preferences, aliases, and other settings.

| Command | Description |
|---|---|
| `git config --list` | Display all configuration |
| `git config --global --list` | Display global configuration |
| `git config --local --list` | Display repository-specific configuration |
| `git config --global user.name "Name"` | Set global username |
| `git config --global user.email "email"` | Set global email |
| `git config --global core.editor "code --wait"` | Configure VS Code as the Git editor |
| `git config --global init.defaultBranch main` | Set the default initial branch |
| `git config --global pull.rebase true` | Configure pull to use rebase |
| `git config --global --unset alias.st` | Remove a global alias |

**Set up a basic Git identity:**

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

git config --global init.defaultBranch main
git config --global core.editor "code --wait"
```

# 🗁 Git Aliases

Git aliases create shorter names for frequently used commands.

**Configure aliases:**

```bash
# Short status
git config --global alias.st "status -sb"

# Short commit history
git config --global alias.lg "log --oneline --graph --decorate --all"

# Show staged changes
git config --global alias.ds "diff --staged"

# Show unstaged changes
git config --global alias.d "diff"

# List branches
git config --global alias.br "branch -vv"

# Switch branch
git config --global alias.sw "switch"

# Create and switch to a branch
git config --global alias.sc "switch -c"

# Last commit
git config --global alias.last "log -1 HEAD"

# Show all aliases
git config --global --get-regexp '^alias\.'
```

**Using aliases:**

```bash
git st
git lg
git ds
git d
git br
git sw main
git sc feature/login
git last
```

# 🗁 Recommended Git Alias Collection

| Alias | Command | Purpose |
|---|---|---|
| `st` | `status -sb` | Compact status |
| `lg` | `log --oneline --graph --decorate --all` | Graphical history |
| `co` | `checkout` | Checkout |
| `sw` | `switch` | Switch branches |
| `br` | `branch -vv` | Branch overview |
| `ci` | `commit` | Commit |
| `cm` | `commit -m` | Commit with message |
| `ca` | `commit --amend` | Amend latest commit |
| `d` | `diff` | Show unstaged changes |
| `ds` | `diff --staged` | Show staged changes |
| `last` | `log -1 HEAD` | Show latest commit |

Some aliases accept additional arguments. For example, `git cm "message"` works because the alias expands to `git commit -m "message"`.

# 🗁 Bash and Zsh Git Aliases

Shell aliases are useful when you want shorter commands without configuring Git aliases.

Add the following to `~/.bashrc` or `~/.zshrc`:

```bash
# Git shortcuts
alias g='git'
alias gs='git status -sb'
alias ga='git add'
alias gaa='git add -A'
alias gc='git commit'
alias gcm='git commit -m'
alias gp='git push'
alias gpl='git pull'
alias gf='git fetch'
alias gd='git diff'
alias gds='git diff --staged'
alias gl='git log --oneline'
alias glg='git log --oneline --graph --decorate --all'
alias gb='git branch'
alias gba='git branch -a'
alias gsw='git switch'
alias gsc='git switch -c'
alias gm='git merge'
alias gr='git rebase'
alias gst='git stash'
alias gstp='git stash pop'
```

Reload the configuration:

```bash
# Bash
source ~/.bashrc

# Zsh
source ~/.zshrc
```

**Usage:**

```bash
gs
gaa
gcm "feat: add user authentication"
gp
glg
gsw main
```

# 🗁 Git Workflow Shortcuts

A typical feature development workflow combines several Git commands.

**Feature branch workflow:**

```bash
# Update main branch
git switch main
git pull --rebase origin main

# Create a feature branch
git switch -c feature/user-authentication

# Make changes and inspect them
git status
git diff

# Stage and commit changes
git add -A
git commit -m "feat: implement user authentication"

# Push the feature branch
git push -u origin feature/user-authentication
```

**Workflow diagram:**

```mermaid
flowchart TD
    A[Update Main Branch] --> B[Create Feature Branch]
    B --> C[Implement Changes]
    C --> D[Review Changes]
    D --> E[Stage Changes]
    E --> F[Commit Changes]
    F --> G[Push Feature Branch]
    G --> H[Create Pull Request]
    H --> I[Review and Merge]
```

# 🗁 Interactive Git Commands

Interactive commands allow developers to choose specific changes or commits.

| Command | Description |
|---|---|
| `git add -p` | Interactively stage changes |
| `git reset -p` | Interactively unstage changes |
| `git checkout -p` | Interactively restore selected changes using the older checkout interface |
| `git restore -p` | Interactively restore selected changes |
| `git stash -p` | Interactively stash selected changes |
| `git rebase -i HEAD~5` | Interactively edit the last five commits |
| `git add -i` | Open the interactive staging interface |
| `git clean -i` | Interactively select untracked files for removal |

# 🗁 Useful Git Shortcuts for Conflict Resolution

Merge and rebase operations may produce conflicts that require manual resolution.

| Command | Description |
|---|---|
| `git status` | Identify conflicted files |
| `git diff` | Inspect unresolved changes |
| `git diff --ours` | Inspect the current branch version |
| `git diff --theirs` | Inspect the incoming version |
| `git checkout --ours filename` | Use the current branch version during a conflict |
| `git checkout --theirs filename` | Use the incoming version during a conflict |
| `git add filename` | Mark a resolved file as resolved |
| `git merge --continue` | Continue an in-progress merge |
| `git merge --abort` | Abort the merge |
| `git rebase --continue` | Continue an in-progress rebase |
| `git rebase --abort` | Abort the rebase |

**Conflict resolution workflow:**

```bash
# Inspect conflict status
git status

# Open and resolve conflicted files manually

# Stage resolved files
git add filename

# Continue the operation
git merge --continue

# Or, when rebasing
git rebase --continue
```

# 🗁 Git Shortcuts in VS Code

VS Code includes built-in Git integration.

| Action | Windows / Linux | macOS |
|---|---|---|
| Open Source Control | `Ctrl + Shift + G` | `Ctrl + Shift + G` |
| Open Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Open Quick Open | `Ctrl + P` | `Cmd + P` |
| Open Terminal | `Ctrl + `` | `Ctrl + `` |
| Toggle Sidebar | `Ctrl + B` | `Cmd + B` |
| Compare Changes | Select a changed file in Source Control | Same |
| Stage Changes | Select the plus icon beside a file | Same |
| Unstage Changes | Select the minus icon beside a staged file | Same |
| Commit Changes | Use the Source Control commit action | Same |
| View Git Output | Run `Git: Show Git Output` from Command Palette | Same |

# 🗁 Git Command-Line Productivity Tips

* Use `git status -sb` to check repository state quickly.
* Use `git log --oneline --graph --all` to understand branch history.
* Review `git diff` before staging changes.
* Prefer `git add -p` when you need to create focused commits.
* Use descriptive commit messages that explain the purpose of a change.
* Use `git switch` for branch navigation.
* Use `git restore` for working-tree restoration and `git revert` for safely reversing published commits.
* Use `git stash push -m` to identify temporarily stored work.
* Configure aliases for frequently repeated commands.
* Use `git fetch` before reviewing remote changes.
* Use `git reflog` when recovering from unexpected local reference changes.
* Avoid force-pushing shared branches unless the team explicitly agrees.
* Prefer `git push --force-with-lease` over `git push --force` when rewriting remote history is necessary and permitted.

# 🗁 Quick Reference

| Shortcut | Description |
|---|---|
| `git st` | Compact status using the recommended alias |
| `git add -A` | Stage all working-tree changes |
| `git add -p` | Interactively stage changes |
| `git commit -m "message"` | Create a commit |
| `git commit --amend` | Amend the latest commit |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git log --oneline` | Compact commit history |
| `git log --oneline --graph --all` | Graphical branch history |
| `git switch main` | Switch to main |
| `git switch -c feature/name` | Create and switch to a branch |
| `git switch -` | Switch to the previous branch |
| `git merge branch` | Merge a branch |
| `git rebase main` | Rebase onto main |
| `git fetch --all` | Fetch all remotes |
| `git pull --rebase` | Pull using rebase |
| `git push -u origin branch` | Push and set upstream |
| `git stash push -m "message"` | Save changes with a description |
| `git stash pop` | Restore and remove the latest stash |
| `git restore filename` | Discard unstaged file changes |
| `git restore --staged filename` | Unstage a file |
| `git revert commit` | Reverse a commit |
| `git reflog` | Inspect reference history |
| `git cherry-pick commit` | Apply a selected commit |
| `git tag -a v1.0.0 -m "Release"` | Create an annotated tag |

# 🗁 Related Topics

* [Terminal Shortcuts](01-terminal-shortcuts.md)
* [Bash Shortcuts](02-bash-shortcuts.md)
* [Zsh Shortcuts](03-zsh-shortcuts.md)
* [Vim Shortcuts](04-vim-shortcuts.md)
* [VS Code Shortcuts](05-vscode-shortcuts.md)
* [Git Commands](../01-commands/02-git-commands.md)
