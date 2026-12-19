# Git Commands Reference

Git is a distributed version control system used to track changes in source code, collaborate on software projects, manage development workflows, and maintain project history.

This reference provides commonly used Git commands, their syntax, practical examples, and important options for everyday development.

# 🗁 Git Command Structure

Most Git commands follow this general structure:

```bash
git [global-options] <command> [command-options] [arguments]
```

Examples:

```bash
git status
git log --oneline
git commit -m "Add authentication"
git push origin main
```

# 🗁 Git Installation and Configuration

### 🖆 Check Git Version

```bash
git --version
```

### 🖆 Configure User Identity

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### 🖆 View Configuration

```bash
git config --list
```

```bash
git config --global --list
```

### 🖆 Get a Configuration Value

```bash
git config user.name
git config user.email
```

### 🖆 Change the Default Branch Name

```bash
git config --global init.defaultBranch main
```

### 🖆 Configure the Default Editor

```bash
git config --global core.editor "code --wait"
```

### 🖆 Configure Line Endings

Windows:

```bash
git config --global core.autocrlf true
```

Linux and macOS:

```bash
git config --global core.autocrlf input
```

### 🖆 Remove a Configuration Value

```bash
git config --global --unset user.name
```

### 🖆 Edit Configuration File

```bash
git config --global --edit
```

Git configuration levels:

| Level | Option | Scope |
|---|---|---|
| System | `--system` | All users on the system |
| Global | `--global` | Current operating-system user |
| Local | `--local` | Current repository |
| Worktree | `--worktree` | Current worktree |

Local configuration generally overrides global configuration, while global configuration overrides system configuration.

# 🗁 Repository Initialization and Cloning

### 🖆 Initialize a Repository

```bash
git init
```

### 🖆 Initialize with a Specific Branch

```bash
git init -b main
```

### 🖆 Clone a Repository

```bash
git clone https://github.com/user/repository.git
```

### 🖆 Clone into a Specific Directory

```bash
git clone https://github.com/user/repository.git my-project
```

### 🖆 Clone a Specific Branch

```bash
git clone --branch develop https://github.com/user/repository.git
```

### 🖆 Clone Only the Latest Commit

```bash
git clone --depth 1 https://github.com/user/repository.git
```

### 🖆 Clone Without Checking Out Files

```bash
git clone --no-checkout https://github.com/user/repository.git
```

### 🖆 Clone a Repository with Submodules

```bash
git clone --recurse-submodules https://github.com/user/repository.git
```

### 🖆 Initialize Submodules After Cloning

```bash
git submodule update --init --recursive
```

# 🗁 Repository Status and Information

### 🖆 Check Working Tree Status

```bash
git status
```

### 🖆 Show Short Status

```bash
git status --short
```

### 🖆 Show Current Branch

```bash
git branch --show-current
```

### 🖆 Show Repository Root

```bash
git rev-parse --show-toplevel
```

### 🖆 Show Git Directory

```bash
git rev-parse --git-dir
```

### 🖆 Show Repository Information

```bash
git remote -v
git branch -a
git log --oneline
```

### 🖆 Check Whether a Directory Is a Git Repository

```bash
git rev-parse --is-inside-work-tree
```

# 🗁 Staging and Unstaging Changes

### 🖆 Stage a Specific File

```bash
git add index.html
```

### 🖆 Stage Multiple Files

```bash
git add index.html style.css app.js
```

### 🖆 Stage All Changes in the Current Directory

```bash
git add .
```

### 🖆 Stage All Changes in the Repository

```bash
git add -A
```

### 🖆 Stage Modified and Deleted Files

```bash
git add -u
```

### 🖆 Stage All Files of a Specific Type

```bash
git add "*.js"
```

### 🖆 Interactively Stage Changes

```bash
git add -p
```

### 🖆 Unstage a File

```bash
git restore --staged index.html
```

### 🖆 Unstage All Files

```bash
git restore --staged .
```

### 🖆 Remove a File from the Index but Keep It Locally

```bash
git rm --cached config.json
```

# 🗁 Commit Management

### 🖆 Create a Commit

```bash
git commit -m "Initial commit"
```

### 🖆 Commit All Tracked Changes

```bash
git commit -am "Update application"
```

This does not automatically include newly created untracked files.

### 🖆 Open the Commit Message Editor

```bash
git commit
```

### 🖆 Create an Empty Commit

```bash
git commit --allow-empty -m "Trigger deployment"
```

### 🖆 Amend the Previous Commit

```bash
git commit --amend
```

### 🖆 Amend the Previous Commit Message

```bash
git commit --amend -m "Correct commit message"
```

### 🖆 Add Staged Changes to the Previous Commit

```bash
git add updated-file.js
git commit --amend --no-edit
```

### 🖆 Create a Signed Commit

```bash
git commit -S -m "Signed commit"
```

### 🖆 Show the Last Commit

```bash
git show
```

### 🖆 Show a Specific Commit

```bash
git show <commit-hash>
```

# 🗁 Branch Management

### 🖆 List Local Branches

```bash
git branch
```

### 🖆 List All Branches

```bash
git branch -a
```

### 🖆 List Remote Branches

```bash
git branch -r
```

### 🖆 Create a Branch

```bash
git branch feature/authentication
```

### 🖆 Create and Switch to a Branch

```bash
git switch -c feature/authentication
```

### 🖆 Switch Branches

```bash
git switch main
```

### 🖆 Create a Branch from a Specific Commit

```bash
git branch feature/new-feature <commit-hash>
```

### 🖆 Rename the Current Branch

```bash
git branch -m new-branch-name
```

### 🖆 Rename a Specific Branch

```bash
git branch -m old-name new-name
```

### 🖆 Delete a Local Branch

```bash
git branch -d feature/authentication
```

### 🖆 Force Delete a Local Branch

```bash
git branch -D feature/authentication
```

### 🖆 Delete a Remote-Tracking Branch Reference

```bash
git branch -dr origin/feature/authentication
```

### 🖆 Set an Upstream Branch

```bash
git branch --set-upstream-to=origin/main main
```

### 🖆 Show Branch Tracking Information

```bash
git branch -vv
```

# 🗁 Remote Repository Management

### 🖆 List Remote Repositories

```bash
git remote
```

### 🖆 Show Remote URLs

```bash
git remote -v
```

### 🖆 Add a Remote Repository

```bash
git remote add origin https://github.com/user/repository.git
```

### 🖆 Rename a Remote

```bash
git remote rename origin upstream
```

### 🖆 Change a Remote URL

```bash
git remote set-url origin https://github.com/user/new-repository.git
```

### 🖆 Remove a Remote

```bash
git remote remove origin
```

### 🖆 Show Remote Details

```bash
git remote show origin
```

# 🗁 Fetching, Pulling, and Pushing

### 🖆 Fetch Changes from a Remote

```bash
git fetch
```

### 🖆 Fetch from a Specific Remote

```bash
git fetch origin
```

### 🖆 Fetch All Remotes

```bash
git fetch --all
```

### 🖆 Fetch and Prune Deleted Remote Branches

```bash
git fetch --prune
```

### 🖆 Pull Changes

```bash
git pull
```

### 🖆 Pull from a Specific Remote and Branch

```bash
git pull origin main
```

### 🖆 Pull with Rebase

```bash
git pull --rebase
```

### 🖆 Push the Current Branch

```bash
git push
```

### 🖆 Push to a Specific Remote and Branch

```bash
git push origin main
```

### 🖆 Push a New Branch and Set Upstream

```bash
git push -u origin feature/authentication
```

### 🖆 Push All Local Branches

```bash
git push --all origin
```

### 🖆 Push All Tags

```bash
git push --tags
```

### 🖆 Delete a Remote Branch

```bash
git push origin --delete feature/authentication
```

### 🖆 Force Push with Lease Protection

```bash
git push --force-with-lease
```

`--force-with-lease` checks whether the remote branch has changed unexpectedly before updating it. It is generally safer than an unconditional force push.

# 🗁 Merging and Rebasing

### 🖆 Merge a Branch into the Current Branch

```bash
git merge feature/authentication
```

### 🖆 Create a Merge Commit

```bash
git merge --no-ff feature/authentication
```

### 🖆 Fast-Forward Only Merge

```bash
git merge --ff-only feature/authentication
```

### 🖆 Abort a Merge

```bash
git merge --abort
```

### 🖆 Continue After Resolving Merge Conflicts

```bash
git add .
git merge --continue
```

### 🖆 Rebase the Current Branch onto Main

```bash
git rebase main
```

### 🖆 Interactive Rebase

```bash
git rebase -i HEAD~3
```

### 🖆 Continue a Rebase

```bash
git rebase --continue
```

### 🖆 Skip a Rebase Commit

```bash
git rebase --skip
```

### 🖆 Abort a Rebase

```bash
git rebase --abort
```

### 🖆 Rebase onto a Specific Base

```bash
git rebase --onto main old-base feature-branch
```

# 🗁 Inspecting Changes and Differences

### 🖆 Show Unstaged Changes

```bash
git diff
```

### 🖆 Show Staged Changes

```bash
git diff --staged
```

### 🖆 Compare Two Branches

```bash
git diff main..develop
```

### 🖆 Compare Two Commits

```bash
git diff <commit-1> <commit-2>
```

### 🖆 Compare a Specific File

```bash
git diff main develop -- app.js
```

### 🖆 Show Only Changed File Names

```bash
git diff --name-only
```

### 🖆 Show Change Statistics

```bash
git diff --stat
```

### 🖆 Show Word-Level Differences

```bash
git diff --word-diff
```

### 🖆 Ignore Whitespace Changes

```bash
git diff -w
```

### 🖆 Compare Working Tree with a Commit

```bash
git diff HEAD
```

# 🗁 Commit History and Logs

### 🖆 Show Commit History

```bash
git log
```

### 🖆 Compact Commit History

```bash
git log --oneline
```

### 🖆 Show Graphical Commit History

```bash
git log --oneline --graph --all
```

### 🖆 Show the Last Five Commits

```bash
git log -5
```

### 🖆 Show Commits by Author

```bash
git log --author="Your Name"
```

### 🖆 Show Commits Since a Date

```bash
git log --since="2026-01-01"
```

### 🖆 Show Commits Before a Date

```bash
git log --until="2026-12-31"
```

### 🖆 Show Commits Affecting a Specific File

```bash
git log -- app.js
```

### 🖆 Show Commit Statistics

```bash
git log --stat
```

### 🖆 Show Commit Summary

```bash
git log --shortstat
```

### 🖆 Search Commit Messages

```bash
git log --grep="authentication"
```

### 🖆 Search Code Changes in Commit History

```bash
git log -S "function authenticate" --all
```

### 🖆 Show a Commit's Details

```bash
git show <commit-hash>
```

### 🖆 Show the Previous Commit

```bash
git show HEAD~1
```

### 🖆 Show the Current Commit Hash

```bash
git rev-parse HEAD
```

# 🗁 Undoing and Reverting Changes

### 🖆 Discard Unstaged Changes in a File

```bash
git restore app.js
```

### 🖆 Restore a File from a Specific Commit

```bash
git restore --source=<commit-hash> app.js
```

### 🖆 Reset Staging for a File

```bash
git restore --staged app.js
```

### 🖆 Soft Reset

```bash
git reset --soft HEAD~1
```

Moves the current branch reference while keeping changes staged.

### 🖆 Mixed Reset

```bash
git reset --mixed HEAD~1
```

Moves the current branch reference and resets the index while keeping working-tree changes. This is the default reset mode.

### 🖆 Hard Reset

```bash
git reset --hard HEAD~1
```

Resets the branch, index, and working tree to the specified commit. Uncommitted changes can be permanently lost.

### 🖆 Revert a Commit

```bash
git revert <commit-hash>
```

Creates a new commit that reverses the changes introduced by an earlier commit.

### 🖆 Revert Without Automatically Committing

```bash
git revert --no-commit <commit-hash>
```

### 🖆 Abort a Revert

```bash
git revert --abort
```

### 🖆 Continue a Revert

```bash
git revert --continue
```

# 🗁 Stashing Changes

### 🖆 Save Current Changes

```bash
git stash
```

### 🖆 Save Changes with a Description

```bash
git stash push -m "Work in progress"
```

### 🖆 Include Untracked Files

```bash
git stash -u
```

### 🖆 Include All Files, Including Ignored Files

```bash
git stash -a
```

### 🖆 List Stashes

```bash
git stash list
```

### 🖆 Show Stash Contents

```bash
git stash show
```

### 🖆 Show Full Stash Diff

```bash
git stash show -p
```

### 🖆 Apply the Latest Stash

```bash
git stash apply
```

### 🖆 Apply a Specific Stash

```bash
git stash apply stash@{1}
```

### 🖆 Apply and Remove the Latest Stash

```bash
git stash pop
```

### 🖆 Delete a Specific Stash

```bash
git stash drop stash@{0}
```

### 🖆 Delete All Stashes

```bash
git stash clear
```

# 🗁 Tag Management

### 🖆 List Tags

```bash
git tag
```

### 🖆 Create a Lightweight Tag

```bash
git tag v1.0.0
```

### 🖆 Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

### 🖆 Create a Tag for a Specific Commit

```bash
git tag -a v1.0.0 <commit-hash> -m "Release version 1.0.0"
```

### 🖆 Show Tag Details

```bash
git show v1.0.0
```

### 🖆 Delete a Local Tag

```bash
git tag -d v1.0.0
```

### 🖆 Push a Specific Tag

```bash
git push origin v1.0.0
```

### 🖆 Delete a Remote Tag

```bash
git push origin --delete v1.0.0
```

### 🖆 Fetch Tags

```bash
git fetch --tags
```

# 🗁 File and Directory Management

### 🖆 Remove a File from Git and the Working Directory

```bash
git rm app.js
```

### 🖆 Remove a File Only from Git Tracking

```bash
git rm --cached config.json
```

### 🖆 Remove a Directory Recursively

```bash
git rm -r old-directory/
```

### 🖆 Move or Rename a Tracked File

```bash
git mv old-name.js new-name.js
```

### 🖆 List Tracked Files

```bash
git ls-files
```

### 🖆 List Files in the Git Index

```bash
git ls-files --stage
```

### 🖆 List Ignored Files

```bash
git status --ignored
```

### 🖆 Check Whether a File Is Ignored

```bash
git check-ignore -v node_modules/
```

# 🗁 Searching and Blame

### 🖆 Search Tracked Files for Text

```bash
git grep "TODO"
```

### 🖆 Search a Specific Branch

```bash
git grep "TODO" main
```

### 🖆 Search with Line Numbers

```bash
git grep -n "authenticate"
```

### 🖆 Show Line-by-Line File History

```bash
git blame app.js
```

### 🖆 Show Blame for a Specific Line Range

```bash
git blame -L 10,30 app.js
```

### 🖆 Ignore Whitespace Changes in Blame

```bash
git blame -w app.js
```

### 🖆 Show File History with Renames

```bash
git log --follow -- app.js
```

# 🗁 Cherry-Picking

### 🖆 Apply a Specific Commit

```bash
git cherry-pick <commit-hash>
```

### 🖆 Apply Without Creating a Commit

```bash
git cherry-pick --no-commit <commit-hash>
```

### 🖆 Apply Multiple Commits

```bash
git cherry-pick <commit-1> <commit-2>
```

### 🖆 Apply a Commit Range

```bash
git cherry-pick <start-commit>..<end-commit>
```

The range excludes the starting commit and includes the ending commit.

### 🖆 Continue After Resolving Conflicts

```bash
git cherry-pick --continue
```

### 🖆 Abort Cherry-Picking

```bash
git cherry-pick --abort
```

# 🗁 Reflog and Recovery

### 🖆 Show Reference Logs

```bash
git reflog
```

### 🖆 Show Reflog for a Specific Branch

```bash
git reflog show main
```

### 🖆 Show Recent HEAD Movements

```bash
git reflog show HEAD
```

### 🖆 Recover a Previous Commit

```bash
git reset --hard HEAD@{1}
```

Use the correct reflog entry and verify its commit before resetting.

### 🖆 Create a Recovery Branch

```bash
git branch recovery-branch <commit-hash>
```

The reflog is particularly useful for locating commits after resets, rebases, amended commits, and branch changes.

# 🗁 Cleaning Untracked Files

### 🖆 Preview Files That Would Be Removed

```bash
git clean -n
```

### 🖆 Remove Untracked Files

```bash
git clean -f
```

### 🖆 Preview Untracked Directories

```bash
git clean -nd
```

### 🖆 Remove Untracked Files and Directories

```bash
git clean -fd
```

### 🖆 Remove Ignored Files Too

```bash
git clean -fdx
```

### 🖆 Remove Only Ignored Files

```bash
git clean -fdX
```

Always preview cleanup operations before executing them. Git clean permanently removes matching untracked files from the working directory.

# 🗁 Submodule Commands

### 🖆 Add a Submodule

```bash
git submodule add https://github.com/user/library.git libs/library
```

### 🖆 Initialize Submodules

```bash
git submodule init
```

### 🖆 Update Submodules

```bash
git submodule update
```

### 🖆 Initialize and Update Recursively

```bash
git submodule update --init --recursive
```

### 🖆 Update Submodules to Their Latest Configured Remote Commits

```bash
git submodule update --remote
```

### 🖆 List Submodules

```bash
git submodule status
```

### 🖆 Remove a Submodule

Removing a submodule requires removing its working directory and cleaning up its configuration and Git metadata. Do not treat deleting its directory alone as a complete removal.

# 🗁 Worktree Commands

Worktrees allow multiple working directories to share one Git repository, making it possible to work on separate branches simultaneously.

### 🖆 List Worktrees

```bash
git worktree list
```

### 🖆 Add a Worktree

```bash
git worktree add ../feature-worktree feature/authentication
```

### 🖆 Create a Branch and Worktree

```bash
git worktree add -b feature/payment ../payment-worktree
```

### 🖆 Remove a Worktree

```bash
git worktree remove ../feature-worktree
```

### 🖆 Clean Up Worktree References

```bash
git worktree prune
```

# 🗁 Advanced Repository Commands

### 🖆 Show Object Information

```bash
git cat-file -p <object-hash>
```

### 🖆 Show Object Type

```bash
git cat-file -t <object-hash>
```

### 🖆 Show Object Size

```bash
git cat-file -s <object-hash>
```

### 🖆 Check Repository Object Integrity

```bash
git fsck
```

### 🖆 Optimize Repository Storage

```bash
git gc
```

### 🖆 Aggressively Optimize Repository Storage

```bash
git gc --aggressive
```

### 🖆 Show Repository Statistics

```bash
git count-objects -v
```

### 🖆 Create a Bundle

```bash
git bundle create backup.bundle --all
```

### 🖆 Verify a Bundle

```bash
git bundle verify backup.bundle
```

### 🖆 Clone from a Bundle

```bash
git clone backup.bundle cloned-project
```

# 🗁 Git Aliases

Aliases simplify frequently used commands.

### 🖆 Create a Status Alias

```bash
git config --global alias.st status
```

### 🖆 Create a Short Log Alias

```bash
git config --global alias.lg "log --oneline --graph --all"
```

### 🖆 Create a Checkout Alias

```bash
git config --global alias.co checkout
```

### 🖆 Create a Branch Alias

```bash
git config --global alias.br branch
```

### 🖆 Use an Alias

```bash
git st
git lg
git co main
git br
```

### 🖆 Remove an Alias

```bash
git config --global --unset alias.st
```

# 🗁 Frequently Used Git Workflows

### 🖆 Basic Local Development Workflow

```bash
git status
git add .
git commit -m "Implement user authentication"
git log --oneline -5
```

### 🖆 Feature Branch Workflow

```bash
git switch main
git pull origin main
git switch -c feature/user-profile

# Make changes
git add .
git commit -m "Add user profile"

git push -u origin feature/user-profile
```

### 🖆 Update a Feature Branch with Main

```bash
git fetch origin
git switch feature/user-profile
git rebase origin/main
```

### 🖆 Resolve a Merge Conflict

```bash
git status

# Edit conflicted files and resolve conflicts
git add conflicted-file.js

# Continue the operation
git merge --continue
```

For a rebase conflict, use:

```bash
git rebase --continue
```

### 🖆 Undo the Latest Commit but Keep Changes

```bash
git reset --soft HEAD~1
```

### 🖆 Undo a Published Commit Safely

```bash
git revert <commit-hash>
git push origin main
```

### 🖆 Create a Release Tag

```bash
git switch main
git pull origin main
git tag -a v1.2.0 -m "Release version 1.2.0"
git push origin v1.2.0
```

# 🗁 Git Command Quick Reference

| Task | Command |
|---|---|
| Check version | `git --version` |
| Initialize repository | `git init` |
| Clone repository | `git clone <url>` |
| Check status | `git status` |
| Stage file | `git add <file>` |
| Stage everything | `git add -A` |
| Commit changes | `git commit -m "message"` |
| Show history | `git log` |
| Compact history | `git log --oneline` |
| List branches | `git branch` |
| Create branch | `git branch <name>` |
| Switch branch | `git switch <name>` |
| Create and switch | `git switch -c <name>` |
| Merge branch | `git merge <branch>` |
| Rebase branch | `git rebase <branch>` |
| Fetch changes | `git fetch` |
| Pull changes | `git pull` |
| Push changes | `git push` |
| Add remote | `git remote add <name> <url>` |
| Show remotes | `git remote -v` |
| Compare changes | `git diff` |
| Show staged changes | `git diff --staged` |
| Stash changes | `git stash` |
| Apply stash | `git stash apply` |
| Revert commit | `git revert <commit>` |
| Reset commit | `git reset <mode> <commit>` |
| Create tag | `git tag <name>` |
| Show tags | `git tag` |
| Remove local branch | `git branch -d <name>` |
| Delete remote branch | `git push origin --delete <name>` |
| Show reflog | `git reflog` |
| Search tracked files | `git grep <text>` |
| Show file history | `git log --follow -- <file>` |
| Show file authorship | `git blame <file>` |
| Clean untracked files | `git clean -n` |

# 🗁 Important Git Safety Practices

* Review `git status` before staging, committing, merging, or resetting.
* Inspect staged changes with `git diff --staged` before committing.
* Avoid `git reset --hard` unless you are certain that losing uncommitted changes is acceptable.
* Prefer `git revert` when undoing commits already shared with other developers.
* Avoid force-pushing shared branches.
* Prefer `git push --force-with-lease` when rewriting a remote branch is necessary and coordinated.
* Never commit passwords, API keys, private keys, access tokens, or other secrets.
* Use `.gitignore` to exclude generated files, dependencies, build artifacts, and local configuration.
* Keep commits focused and use descriptive commit messages.
* Fetch remote changes regularly to stay synchronized.
* Create recovery branches before performing complicated history rewrites.
* Verify the target branch and commit before destructive operations.

# 🗁 Additional Resources

* Git official documentation: <https://git-scm.com/doc>
* Git reference manual: <https://git-scm.com/docs>
* Git book: <https://git-scm.com/book/en/v2>
* GitHub documentation: <https://docs.github.com/>
* GitLab documentation: <https://docs.gitlab.com/>
