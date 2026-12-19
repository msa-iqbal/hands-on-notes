# VS Code Source Control

Source Control in Visual Studio Code provides an integrated interface for managing version control operations directly inside the editor.

VS Code includes built-in Git support, allowing developers to inspect repository changes, stage files, create commits, manage branches, resolve merge conflicts, and synchronize changes with remote repositories.

For software development teams, source control is essential for maintaining code history, collaborating safely, reviewing changes, and managing application releases.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Understand source control and version control concepts.
* Use Git through the VS Code interface.
* Initialize and clone repositories.
* Inspect file changes and differences.
* Stage and commit changes.
* Create, switch, and manage branches.
* Synchronize local and remote repositories.
* Resolve merge conflicts.
* Use Git history and change tracking.
* Configure Git integration.
* Work with multiple repositories and Git workflows.

# 🗁 Understanding Source Control

Source control, also known as version control, is the process of tracking changes to files over time.

It allows developers to maintain a history of modifications and collaborate without losing previous versions of their work.

### 🖆 Why Source Control Is Important

Source control helps developers:

* Track code changes.
* Restore previous versions.
* Collaborate with other developers.
* Manage feature development.
* Review modifications before committing.
* Resolve conflicting changes.
* Maintain release history.
* Coordinate development across teams.

### 🖆 Version Control Types

| Type | Description | Example |
|---|---|---|
| Local Version Control | Tracks versions on a single machine | Local revision systems |
| Centralized Version Control | Uses a central server for version history | SVN |
| Distributed Version Control | Each clone contains repository history | Git |

VS Code integrates primarily with Git, a distributed version control system.

### 🖆 Git Architecture

```mermaid
flowchart TD
    A[Working Directory] --> B[Staging Area]
    B --> C[Local Repository]
    C <-->|Fetch and Push| D[Remote Repository]
    D --> E[Other Developers]
    E --> D
```

### 🖆 Git Integration in VS Code

VS Code provides a graphical interface for common Git operations while allowing developers to use Git commands in the integrated terminal.

The Source Control interface communicates with the Git executable installed on the system.

# 🗁 Git Requirements

To use built-in Git integration, Git must be installed and available to VS Code.

### 🖆 Installing Git

Download Git from:

[Git Official Website](https://git-scm.com/)

Common installation options include:

* Git for Windows.
* Git packages for Linux distributions.
* Git for macOS.

### 🖆 Verify Git Installation

Open the integrated terminal and execute:

```bash
git --version
```

Example output:

```text
git version 2.x.x
```

The exact version depends on the installed Git release.

### 🖆 Configure Git Identity

Configure your commit author information:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Verify the configuration:

```bash
git config --global --list
```

These settings are used when creating commits.

### 🖆 VS Code Git Settings

Important Git-related settings include:

| Setting | Description |
|---|---|
| `git.enabled` | Enables or disables Git integration |
| `git.path` | Specifies the Git executable path |
| `git.autofetch` | Automatically fetches remote changes |
| `git.confirmSync` | Controls synchronization confirmation |
| `git.enableSmartCommit` | Enables smart commit behavior |
| `git.openRepositoryInParentFolders` | Controls repository discovery in parent folders |
| `git.showPushSuccessNotification` | Displays push success notifications |
| `git.decorations.enabled` | Controls Git file decorations |

Example:

```json
{
  "git.enabled": true,
  "git.autofetch": true,
  "git.confirmSync": true,
  "git.enableSmartCommit": false,
  "git.decorations.enabled": true,
  "git.showPushSuccessNotification": true
}
```

Available settings may change between VS Code releases.

# 🗁 Source Control Interface

The Source Control view is available through the Activity Bar.

### 🖆 Opening Source Control

Use:

* `Ctrl + Shift + G` on Windows and Linux.
* `Cmd + Shift + G` on macOS.

You can also select the Source Control icon in the Activity Bar.

### 🖆 Main Interface Components

| Component | Purpose |
|---|---|
| Source Control View | Displays repository changes |
| Changes | Lists modified and untracked files |
| Staged Changes | Lists files prepared for committing |
| Commit Message Input | Accepts commit messages |
| Commit Button | Creates a commit |
| Branch Selector | Displays and switches branches |
| More Actions Menu | Provides additional Git operations |
| Synchronize Changes | Synchronizes local and remote changes |

### 🖆 Source Control Interface Structure

```mermaid
flowchart TD
    A[Source Control View] --> B[Repository]
    B --> C[Changes]
    B --> D[Staged Changes]
    B --> E[Commit Message]
    B --> F[Branch Management]
    B --> G[Repository Actions]
    C --> H[Diff Editor]
    D --> I[Commit]
    E --> I
```

# 🗁 Initializing a Git Repository

You can initialize a Git repository directly from VS Code.

### 🖆 Initialize Repository Using the Interface

1. Open a project folder.
2. Open Source Control.
3. Select `Initialize Repository`.
4. VS Code creates a Git repository in the workspace.
5. The Source Control view begins tracking changes.

### 🖆 Initialize Repository Using Terminal

```bash
git init
```

Git creates a hidden `.git` directory containing repository metadata.

### 🖆 Example Project Structure

```text
my-project/
├── .git/
├── src/
├── public/
├── package.json
└── README.md
```

The `.git` directory contains repository history, configuration, references, and other internal Git data.

### 🖆 Verify Repository Status

```bash
git status
```

The command displays tracked, modified, staged, and untracked files.

# 🗁 Cloning a Git Repository

Cloning creates a local copy of an existing remote repository.

### 🖆 Clone Using VS Code

1. Open the Command Palette.
2. Search for `Git: Clone`.
3. Enter the repository URL.
4. Select the destination folder.
5. Wait for the clone operation to finish.
6. Open the cloned repository.

You can also select `Clone Repository` from the Source Control view when no repository is currently open.

### 🖆 Clone Using Terminal

```bash
git clone https://github.com/username/project.git
```

Clone into a custom directory:

```bash
git clone https://github.com/username/project.git my-project
```

### 🖆 Repository Cloning Workflow

```mermaid
flowchart TD
    A[Remote Repository] --> B[Git Clone]
    B --> C[Download Repository Data]
    C --> D[Create Local Repository]
    D --> E[Open in VS Code]
    E --> F[Start Development]
```

# 🗁 Understanding Git File Status

VS Code displays file status indicators in the Source Control view and Explorer.

These indicators help identify the current state of repository files.

### 🖆 Common Git Status Indicators

| Indicator | Meaning |
|---|---|
| `U` | Untracked file |
| `M` | Modified file |
| `A` | Added file |
| `D` | Deleted file |
| `R` | Renamed file |
| `C` | Copied file |
| `?` | Untracked status in some Git interfaces |
| `!` | Ignored file in some Git interfaces |

The exact decorations and labels can vary depending on the VS Code interface and Git operation.

### 🖆 Untracked Files

A new file that Git does not currently track is considered untracked.

Example:

```text
src/
└── new-feature.js
```

After creating the file:

```bash
git status
```

Git reports it as untracked.

### 🖆 Modified Files

A tracked file becomes modified when its content differs from the committed version.

VS Code displays the file under the Changes section.

### 🖆 Staged Files

A staged file has been added to the Git index and is prepared for the next commit.

Staging allows developers to choose exactly which changes belong in a commit.

# 🗁 Viewing File Changes

VS Code provides a built-in diff editor for inspecting modifications.

### 🖆 Opening a Diff

1. Open Source Control.
2. Locate a modified file.
3. Select the file.
4. VS Code opens a comparison view.

The diff editor displays differences between the selected file and its previous repository version.

### 🖆 Understanding Diff Colors

The diff editor commonly uses visual indicators for:

* Added lines.
* Removed lines.
* Modified sections.
* Unchanged context.

The exact colors depend on the active theme and diff settings.

### 🖆 Side-by-Side Diff

The side-by-side editor displays two versions of a file.

```text
Previous Version       Current Version
----------------       ----------------
const name = "John";   const name = "Alex";
const age = 25;        const age = 26;
```

### 🖆 Inline Diff

Inline diff displays changes within a single editor.

This can be useful when reviewing modifications in a narrow workspace.

### 🖆 Diff Navigation

Useful operations include:

* Navigate to the next change.
* Navigate to the previous change.
* Compare staged changes.
* Compare unstaged changes.
* Open a file in the regular editor.

# 🗁 Staging Changes

Staging prepares selected changes for the next commit.

VS Code provides staging operations through the Source Control interface.

### 🖆 Stage a Single File

1. Open Source Control.
2. Locate the file under Changes.
3. Select the Stage Changes action.
4. The file moves into Staged Changes.

### 🖆 Stage All Changes

Select the Stage All Changes action in the Changes section.

This stages all currently available changes.

### 🖆 Stage Using Terminal

Stage a specific file:

```bash
git add src/index.js
```

Stage all changes:

```bash
git add .
```

Stage tracked modifications and deletions:

```bash
git add -u
```

### 🖆 Unstage Changes

To remove a file from the staging area:

1. Locate the file under Staged Changes.
2. Select the Unstage Changes action.

Terminal equivalent:

```bash
git restore --staged src/index.js
```

### 🖆 Staging Workflow

```mermaid
flowchart TD
    A[Modify Files] --> B[Review Changes]
    B --> C{Ready to Stage?}
    C -->|No| D[Continue Editing]
    D --> B
    C -->|Yes| E[Stage Selected Files]
    E --> F[Review Staged Diff]
    F --> G[Create Commit]
```

# 🗁 Committing Changes

A commit records a snapshot of staged changes in the local repository.

A meaningful commit message explains what changed and why.

### 🖆 Creating a Commit Using VS Code

1. Open Source Control.
2. Stage the intended files.
3. Enter a commit message.
4. Select Commit.
5. VS Code creates a commit.

### 🖆 Commit Using Terminal

```bash
git commit -m "Add user authentication"
```

### 🖆 Example Commit Messages

```text
Add user registration endpoint
Fix authentication validation
Update database connection settings
Refactor payment service
Improve API error handling
```

### 🖆 Commit Message Best Practices

A good commit message should:

* Describe the change clearly.
* Use concise language.
* Explain the purpose of the modification.
* Avoid vague descriptions.
* Follow the team's commit convention.

### 🖆 Conventional Commits

Conventional Commits is a structured commit-message convention.

Common types include:

| Type | Purpose |
|---|---|
| `feat` | Introduces a feature |
| `fix` | Fixes a defect |
| `docs` | Documentation changes |
| `style` | Formatting or style changes |
| `refactor` | Code restructuring |
| `test` | Test-related changes |
| `build` | Build system changes |
| `ci` | Continuous integration changes |
| `chore` | Maintenance tasks |
| `perf` | Performance improvements |

Example:

```bash
git commit -m "feat: add user authentication"
```

Another example:

```bash
git commit -m "fix: handle expired access tokens"
```

# 🗁 Smart Commit

Smart Commit is a VS Code feature that can automatically stage eligible changes when committing without explicitly staging files.

It is controlled through Git settings.

### 🖆 Enabling Smart Commit

```json
{
  "git.enableSmartCommit": true
}
```

When enabled, committing without staged changes can automatically stage eligible changes according to the configured behavior.

### 🖆 Smart Commit Considerations

Smart Commit can be convenient for small changes, but explicit staging is generally preferable when:

* Multiple unrelated changes exist.
* Some files should not be committed.
* You need precise commit boundaries.
* You are working in a shared repository.

# 🗁 Branch Management

Branches allow developers to work on separate features or fixes without directly modifying another development line.

### 🖆 Viewing Branches

Open the branch selector in the VS Code status bar.

You can also inspect branches through the Command Palette.

### 🖆 Creating a Branch

Using VS Code:

1. Select the current branch name in the status bar.
2. Choose `Create new branch`.
3. Enter a branch name.
4. Select the source branch if prompted.

Using Git:

```bash
git branch feature/user-authentication
```

Create and switch:

```bash
git switch -c feature/user-authentication
```

### 🖆 Switching Branches

Using the VS Code branch selector:

1. Select the branch name.
2. Choose the target branch.

Using Git:

```bash
git switch main
```

### 🖆 Renaming a Branch

```bash
git branch -m feature/new-authentication
```

### 🖆 Deleting a Branch

```bash
git branch -d feature/old-feature
```

Force deletion:

```bash
git branch -D feature/old-feature
```

Force deletion should be used only when you intentionally want to remove an unmerged branch.

### 🖆 Branching Workflow

```mermaid
gitGraph
    commit id: "Initial"
    branch feature
    checkout feature
    commit id: "Feature work"
    commit id: "Feature tests"
    checkout main
    commit id: "Main update"
    merge feature id: "Feature merge"
    commit id: "Release preparation"
```

# 🗁 Merging Branches

Merging combines changes from one branch into another.

### 🖆 Merge Using VS Code

1. Switch to the destination branch.
2. Open the Command Palette.
3. Search for `Git: Merge Branch`.
4. Select the branch to merge.
5. Review the resulting changes.

### 🖆 Merge Using Terminal

```bash
git switch main
git merge feature/user-authentication
```

### 🖆 Merge Strategies

Git supports different merge strategies and options.

Common concepts include:

| Strategy | Description |
|---|---|
| Fast-forward | Moves the destination branch pointer forward |
| Three-way merge | Combines changes using a common ancestor |
| Squash merge | Combines changes into a single resulting commit |
| Rebase | Replays commits on top of another base |

The exact behavior depends on repository history and the selected operation.

# 🗁 Resolving Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

This commonly happens when multiple branches modify the same lines or overlapping sections of a file.

### 🖆 Example Conflict

```text
<<<<<<< HEAD
const message = "Hello from main";
=======
const message = "Hello from feature";
>>>>>>> feature
```

The conflict markers identify the competing changes.

### 🖆 VS Code Merge Conflict Interface

VS Code provides a merge conflict editor with actions such as:

* Accept Current.
* Accept Incoming.
* Accept Both.
* Compare Changes.

The exact interface depends on the editor and merge state.

### 🖆 Understanding Conflict Sections

| Section | Meaning |
|---|---|
| Current | Content from the currently checked-out branch |
| Incoming | Content being merged into the current branch |
| Base | Common ancestor content, when shown |

### 🖆 Resolving a Conflict

1. Open the conflicted file.
2. Inspect the conflicting sections.
3. Choose the appropriate changes.
4. Edit the final content if necessary.
5. Save the file.
6. Stage the resolved file.
7. Complete the merge commit if Git requires one.

### 🖆 Conflict Resolution Workflow

```mermaid
flowchart TD
    A[Merge Branches] --> B{Conflict Detected?}
    B -->|No| C[Merge Completed]
    B -->|Yes| D[Open Merge Editor]
    D --> E[Review Current and Incoming Changes]
    E --> F[Resolve Conflict]
    F --> G[Save File]
    G --> H[Stage Resolved File]
    H --> I[Complete Merge]
    I --> J[Verify Repository Status]
```

### 🖆 Merge Conflict Best Practices

* Understand both sides before choosing a version.
* Avoid accepting all incoming or current changes blindly.
* Review the final combined content.
* Run relevant tests after resolving conflicts.
* Coordinate with teammates when changes have architectural implications.

# 🗁 Working with Remote Repositories

Remote repositories allow developers to collaborate through hosted Git repositories.

Common hosting platforms include:

* GitHub.
* GitLab.
* Bitbucket.
* Azure Repos.

### 🖆 Viewing Remote Repositories

```bash
git remote -v
```

### 🖆 Adding a Remote

```bash
git remote add origin https://github.com/username/project.git
```

### 🖆 Changing a Remote URL

```bash
git remote set-url origin https://github.com/username/new-project.git
```

### 🖆 Removing a Remote

```bash
git remote remove origin
```

### 🖆 Fetching Changes

Fetching downloads remote repository information without automatically integrating those changes into the current branch.

```bash
git fetch origin
```

VS Code provides a Fetch operation through the Source Control menu.

### 🖆 Pulling Changes

Pull retrieves remote changes and integrates them into the current branch.

```bash
git pull origin main
```

Depending on Git configuration, pull may use merge or rebase behavior.

### 🖆 Pushing Changes

Push uploads local commits to a remote repository.

```bash
git push origin main
```

For a new branch:

```bash
git push -u origin feature/user-authentication
```

### 🖆 Synchronizing Changes

VS Code provides a Synchronize Changes action that coordinates outgoing and incoming changes.

Depending on the repository state and Git configuration, synchronization can involve pulling and pushing.

Review the changes before synchronizing, particularly when working on shared branches.

# 🗁 Git History and Timeline

Git history records the sequence of commits created in a repository.

VS Code allows developers to inspect file history and repository changes.

### 🖆 Viewing Commit History

You can inspect history through:

* Source Control history actions.
* Timeline view.
* Git commands in the integrated terminal.
* Git-related extensions.

Terminal commands:

```bash
git log
```

Compact history:

```bash
git log --oneline
```

Graphical history:

```bash
git log --oneline --graph --all
```

### 🖆 File History

File history helps answer questions such as:

* Who modified this file?
* When was a change introduced?
* What did the file look like before?
* Which commit introduced a defect?

Git command:

```bash
git log --follow -- src/index.js
```

### 🖆 Timeline View

The Timeline view displays historical information associated with the selected file.

Depending on available providers, it can include:

* Git commits.
* File changes.
* Other timeline events.

### 🖆 Comparing Commits

```bash
git diff HEAD~1 HEAD
```

Compare a file between two commits:

```bash
git diff HEAD~1 HEAD -- src/index.js
```

# 🗁 Discarding Changes

Discarding changes removes modifications from the working directory or staging area.

Use these operations carefully because discarded work may be difficult to recover.

### 🖆 Discarding Unstaged Changes

VS Code provides a Discard Changes action for individual files.

Terminal equivalent:

```bash
git restore src/index.js
```

### 🖆 Unstaging Files

```bash
git restore --staged src/index.js
```

This removes the file from the staging area without discarding its working-directory modifications.

### 🖆 Discarding All Unstaged Changes

```bash
git restore .
```

This restores tracked files in the current directory and its subdirectories.

### 🖆 Resetting Staged and Working Changes

```bash
git reset --hard HEAD
```

This resets the index and tracked working-tree files to the current commit.

It can permanently discard uncommitted work. Review the repository state before using it.

# 🗁 Stashing Changes

Git stash temporarily stores uncommitted changes so developers can switch tasks without creating a commit.

### 🖆 Creating a Stash

```bash
git stash push -m "Work in progress"
```

Include untracked files:

```bash
git stash push -u -m "Work in progress"
```

### 🖆 Listing Stashes

```bash
git stash list
```

### 🖆 Applying a Stash

```bash
git stash apply
```

Apply a specific stash:

```bash
git stash apply stash@{0}
```

### 🖆 Applying and Removing a Stash

```bash
git stash pop
```

### 🖆 Deleting a Stash

```bash
git stash drop stash@{0}
```

VS Code may expose stash operations through the Source Control repository menu and Command Palette.

# 🗁 Git Authentication

Remote repositories may require authentication before developers can fetch, pull, or push.

Common authentication methods include:

* HTTPS authentication.
* Personal access tokens.
* SSH keys.
* Credential managers.
* Platform-specific authentication integrations.

### 🖆 HTTPS Authentication

An HTTPS remote uses a URL such as:

```text
https://github.com/username/project.git
```

Git authentication may use a credential manager or a platform-supported authentication flow.

### 🖆 SSH Authentication

An SSH remote uses a URL such as:

```text
git@github.com:username/project.git
```

Generate an SSH key using the appropriate system tools and configure its public key with the Git hosting provider.

Test the connection where supported:

```bash
ssh -T git@github.com
```

### 🖆 Git Credential Manager

Git Credential Manager can securely manage authentication credentials for supported hosting providers.

Documentation:

[Git Credential Manager](https://gitcredentialmanager.org/)

### 🖆 Authentication Best Practices

* Prefer SSH keys or supported credential-manager workflows.
* Never commit private keys or access tokens.
* Avoid embedding credentials in remote URLs.
* Use tokens with appropriate permissions.
* Rotate credentials when necessary.
* Use organization-approved authentication methods.

# 🗁 Managing Multiple Git Repositories

VS Code can work with multiple Git repositories in a workspace.

This is useful for monorepos, multi-root workspaces, and projects containing nested repositories.

### 🖆 Multiple Repository Detection

When multiple repositories are detected, VS Code displays them in the Source Control view.

You can expand each repository to inspect its individual changes.

### 🖆 Multi-Root Workspace Example

```text
workspace/
├── frontend/
│   └── .git/
├── backend/
│   └── .git/
└── infrastructure/
    └── .git/
```

Each directory can contain an independent Git repository.

### 🖆 Repository-Specific Operations

For each repository, you can:

* Stage changes.
* Create commits.
* Switch branches.
* Fetch and pull.
* Push changes.
* Review history.

Always verify which repository is selected before committing or synchronizing changes.

# 🗁 Git Ignore Configuration

The `.gitignore` file defines intentionally untracked files and directories.

It helps prevent generated files, dependencies, local configuration, and temporary files from entering the repository.

### 🖆 Example .gitignore

```gitignore
node_modules/
dist/
build/
coverage/

.env
.env.*
!.env.example

*.log
.DS_Store

.vscode/*
!.vscode/extensions.json
!.vscode/settings.json
```

This example ignores most VS Code workspace settings while allowing selected shared configuration files.

Adapt the rules to the project.

### 🖆 Important Git Ignore Behavior

A `.gitignore` rule does not automatically stop tracking files that are already tracked.

To stop tracking an existing file while keeping it locally:

```bash
git rm --cached .env
```

Then commit the change.

### 🖆 Git Ignore Best Practices

* Ignore dependency directories.
* Ignore generated build artifacts.
* Exclude private environment files.
* Keep useful example configuration files.
* Avoid ignoring source files or required project assets.
* Use repository-level and global ignore rules appropriately.

# 🗁 Git Graph and Visual History

The built-in Git interface provides repository and commit information.

For more advanced history visualization, developers may use Git-related extensions.

### 🖆 Git Graph Extension

Git Graph is a commonly used extension for visualizing:

* Branch history.
* Commit relationships.
* Merge operations.
* Tags.
* Commit details.

Extension availability and functionality should be checked in the VS Code Marketplace.

[Git Graph Extension](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph)

### 🖆 GitLens Extension

GitLens adds advanced Git insights to VS Code.

Common capabilities include:

* Inline blame annotations.
* File history.
* Line history.
* Commit exploration.
* Repository insights.
* Branch comparison.

[GitLens Extension](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

These extensions supplement VS Code's built-in Git functionality.

# 🗁 Source Control Keyboard Shortcuts

| Action | Windows / Linux | macOS |
|---|---|---|
| Open Source Control | `Ctrl + Shift + G` | `Cmd + Shift + G` |
| Open Command Palette | `Ctrl + Shift + P` | `Cmd + Shift + P` |
| Show Changes | Source Control View | Source Control View |
| Stage Changes | Source Control action | Source Control action |
| Commit | Source Control action | Source Control action |
| Open Integrated Terminal | `Ctrl + `` | `Control + `` |
| Quick Open | `Ctrl + P` | `Cmd + P` |

Git commands can be searched through the Command Palette.

To inspect or customize shortcuts, open Keyboard Shortcuts and search for `Git`.

# 🗁 Source Control Best Practices

### 🖆 Commit Small Logical Changes

Each commit should represent a coherent unit of work.

Avoid combining unrelated feature development, formatting changes, and bug fixes in a single commit.

### 🖆 Review Before Committing

Inspect both staged and unstaged changes.

Check for:

* Debugging statements.
* Temporary files.
* Sensitive information.
* Unintended modifications.
* Incomplete implementations.

### 🖆 Use Descriptive Branch Names

Examples:

```text
feature/user-authentication
feature/payment-integration
fix/login-validation
hotfix/session-expiration
refactor/api-service
```

### 🖆 Follow a Consistent Branching Strategy

Choose a branching strategy that matches the team's release and collaboration requirements.

Common approaches include:

* Feature branching.
* GitHub Flow.
* GitLab Flow.
* Trunk-based development.
* Release branching.

### 🖆 Synchronize Regularly

Fetch remote changes frequently and integrate relevant updates to reduce large integration conflicts.

### 🖆 Protect Important Branches

Use repository hosting platform policies to protect important branches.

Common protections include:

* Pull request requirements.
* Required status checks.
* Code review approvals.
* Restricted direct pushes.
* Required signed commits where appropriate.

### 🖆 Keep Sensitive Files Out of Git

Do not commit:

* Private keys.
* Passwords.
* API secrets.
* Database credentials.
* Private certificates.
* Production environment files.

Use appropriate secrets-management systems.

# 🗁 Practical Exercises

### 🖆 Exercise: Initialize a Repository

1. Create a new project folder.
2. Open it in VS Code.
3. Initialize a Git repository.
4. Create a `README.md` file.
5. Inspect the Source Control view.
6. Stage the file.
7. Create an initial commit.

### 🖆 Exercise: Work with File Changes

1. Create a JavaScript file.
2. Commit the initial version.
3. Modify several lines.
4. Open the diff editor.
5. Inspect the modifications.
6. Stage selected changes.
7. Create another commit.

### 🖆 Exercise: Create and Merge a Branch

1. Create a branch named `feature/profile`.
2. Add a new feature file.
3. Commit the changes.
4. Switch to `main`.
5. Merge the feature branch.
6. Verify the resulting repository history.

### 🖆 Exercise: Resolve a Merge Conflict

1. Create a new branch.
2. Modify a specific line.
3. Commit the change.
4. Switch to the main branch.
5. Modify the same line differently.
6. Commit the change.
7. Merge the feature branch.
8. Open the merge conflict editor.
9. Resolve the conflict.
10. Complete the merge.

### 🖆 Exercise: Connect a Remote Repository

1. Create an empty repository on a Git hosting platform.
2. Add it as the local repository's remote.
3. Push the local branch.
4. Fetch remote changes.
5. Make another local commit.
6. Push the new commit.
7. Verify the remote repository history.

### 🖆 Exercise: Practice Stashing

1. Modify a tracked file.
2. Create a stash.
3. Switch to another branch.
4. Return to the original branch.
5. Apply the stash.
6. Inspect the restored changes.

# 🗁 Troubleshooting

### 🖆 Git Not Detected

Possible causes:

* Git is not installed.
* Git executable is missing from `PATH`.
* VS Code cannot locate the executable.
* An invalid `git.path` setting exists.

Verify installation:

```bash
git --version
```

If necessary, configure the Git executable path in VS Code settings.

### 🖆 Repository Not Detected

Possible causes:

* The wrong folder is open.
* The project is not a Git repository.
* Repository discovery is disabled.
* A nested repository is being detected instead.

Verify:

```bash
git rev-parse --show-toplevel
```

### 🖆 Commit Fails

Possible causes:

* Missing Git author configuration.
* No staged changes.
* Commit hooks fail.
* A signing configuration is invalid.

Check:

```bash
git config user.name
git config user.email
git status
```

### 🖆 Push Rejected

Possible causes:

* Remote branch contains commits not present locally.
* Insufficient repository permissions.
* Authentication failure.
* Branch protection rules.
* Incorrect upstream configuration.

Inspect:

```bash
git status
git branch -vv
git remote -v
```

Fetch remote updates and integrate them according to the team's workflow.

### 🖆 Merge Conflict Not Resolving

Possible causes:

* Conflict markers remain in the file.
* Resolved files have not been staged.
* Multiple conflicted files remain.
* A merge operation is still in progress.

Inspect:

```bash
git status
```

After resolving the conflicts, stage the affected files and complete the merge.

### 🖆 VS Code Does Not Show Updated Git Changes

Possible solutions:

1. Save modified files.
2. Check repository selection.
3. Refresh the Source Control view.
4. Verify Git status in the terminal.
5. Check whether files are ignored.
6. Review workspace Git settings.

# 🗁 Quick Reference

| Task | Git Command |
|---|---|
| Check Git version | `git --version` |
| Initialize repository | `git init` |
| Clone repository | `git clone URL` |
| Check status | `git status` |
| View differences | `git diff` |
| Stage file | `git add file` |
| Stage all changes | `git add .` |
| Unstage file | `git restore --staged file` |
| Commit changes | `git commit -m "message"` |
| View branches | `git branch` |
| Create branch | `git switch -c branch-name` |
| Switch branch | `git switch branch-name` |
| Merge branch | `git merge branch-name` |
| Fetch changes | `git fetch` |
| Pull changes | `git pull` |
| Push changes | `git push` |
| View history | `git log --oneline` |
| Create stash | `git stash push` |
| Apply stash | `git stash apply` |
| View remotes | `git remote -v` |
| Abort merge | `git merge --abort` |

# 🗁 Summary

VS Code Source Control provides an integrated Git workflow inside the editor.

Its major capabilities include:

* Repository initialization and cloning.
* File change tracking and diff inspection.
* Staging and committing.
* Branch creation and management.
* Merge and conflict resolution.
* Remote repository synchronization.
* Commit history and timeline inspection.
* Stashing and discarding changes.
* Git authentication integration.
* Multi-repository management.

Understanding Source Control is essential for maintaining reliable development workflows and collaborating effectively on software projects.

# 🗁 Further Learning

* [VS Code Source Control Documentation](https://code.visualstudio.com/docs/sourcecontrol/overview)
* [VS Code Git Documentation](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git)
* [Git Official Documentation](https://git-scm.com/doc)
* [Pro Git Book](https://git-scm.com/book/en/v2)
* [GitHub Documentation](https://docs.github.com/)
* [GitLab Documentation](https://docs.gitlab.com/)
