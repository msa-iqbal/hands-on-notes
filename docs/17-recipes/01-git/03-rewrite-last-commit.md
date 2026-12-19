# Rewrite the Last Git Commit

Git allows you to modify the most recent commit using `git commit --amend`. This operation is useful when you need to correct a commit message, include forgotten changes, remove accidentally staged files, or update the contents of the latest commit.

Amending a commit replaces the existing commit with a new commit. The new commit generally has a different hash because its metadata, contents, or parent relationship may have changed.

This recipe explains how to safely rewrite the latest commit, handle common mistakes, verify the result, and update a remote branch when the original commit has already been pushed.

# 🗁 Objectives

After completing this recipe, you should be able to:

* Understand how Git commit amendment works.
* Change the latest commit message.
* Add forgotten files to the latest commit.
* Remove accidentally staged files before amending.
* Replace the latest commit's contents.
* Modify the commit author when necessary.
* Amend a commit without changing its message.
* Understand the consequences of rewriting published history.
* Update a remote branch safely after an amendment.
* Verify the rewritten commit and repository state.

# 🗁 Prerequisites

You should have:

* Git installed and configured.
* An existing Git repository.
* At least one commit in the current branch.
* Basic knowledge of staging, commits, and branches.
* Familiarity with `git status`, `git log`, and `git show`.

Inspect the repository:

```bash
git status
git branch --show-current
git log -1 --oneline
```

# 🗁 Understand Git Commit Amendment

A Git commit is an immutable object. Git does not modify an existing commit in place.

When you amend the latest commit, Git creates a replacement commit and moves the current branch reference to it.

Consider the original history:

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"]
    B --> C["Commit C"]
    C --> D["main"]
```

After amending Commit C:

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"]
    B --> C["Original Commit C"]
    B --> D["Amended Commit C"]
    D --> E["main"]
    C -. "No longer referenced by main" .-> F["Previous commit object"]
```

The amended commit normally has a different hash. The original commit may remain temporarily accessible through the reflog or other references.

# 🗁 Step 1: Inspect the Latest Commit

Before amending, inspect the latest commit:

```bash
git log -1 --oneline
```

Display the full commit information:

```bash
git show --stat HEAD
```

Inspect the complete changes:

```bash
git show HEAD
```

Check the working directory:

```bash
git status
```

Make sure you understand which files are already committed and which changes are pending.

# 🗁 Step 2: Change the Latest Commit Message

Use the following command to edit the latest commit message:

```bash
git commit --amend
```

Git opens the configured text editor with the existing commit message.

Replace it with the corrected message, save the file, and close the editor.

Alternatively, provide the new message directly:

```bash
git commit --amend -m "Fix authentication validation"
```

For a multiline commit message:

```bash
git commit --amend -m "Fix authentication validation" \
  -m "Handle missing credentials and invalid token responses."
```

Inspect the updated commit:

```bash
git log -1 --format=fuller
```

The commit message is now updated, and Git has created a replacement commit.

# 🗁 Step 3: Add Forgotten Changes to the Latest Commit

Suppose you committed a feature but forgot to include a related file.

First, inspect the repository:

```bash
git status
```

Stage the missing file:

```bash
git add src/auth/validator.js
```

Alternatively, stage multiple files:

```bash
git add src/auth/validator.js tests/auth.test.js
```

Amend the latest commit:

```bash
git commit --amend --no-edit
```

The `--no-edit` option retains the existing commit message.

Verify the amended commit:

```bash
git show --stat HEAD
```

The newly staged changes are now included in the replacement commit.

# 🗁 Step 4: Modify Files Before Amending

You can edit files before adding them to the latest commit.

For example:

```bash
nano src/auth/validator.js
```

After making the changes, stage the file:

```bash
git add src/auth/validator.js
```

Amend the commit:

```bash
git commit --amend --no-edit
```

Review the final changes:

```bash
git show HEAD
```

This approach is useful when you discover a small implementation mistake immediately after committing.

# 🗁 Step 5: Remove an Accidentally Staged File

Suppose you accidentally staged a file that should not be included in the latest commit.

Inspect the staging area:

```bash
git status
```

Remove the file from staging without deleting it from the working directory:

```bash
git restore --staged .env
```

If you accidentally staged a directory:

```bash
git restore --staged config/
```

Verify the staging area:

```bash
git status
```

If the intended changes are staged, amend the commit:

```bash
git commit --amend --no-edit
```

The unstaged file remains in the working directory and is not included in the amended commit.

For sensitive files such as `.env`, also ensure they are appropriately excluded from future commits through `.gitignore`. If sensitive information was already committed or pushed, removing it from the latest commit alone does not remove it from earlier repository history or copies.

# 🗁 Step 6: Replace the Entire Latest Commit Content

Sometimes you need to replace the latest commit's changes rather than simply append additional staged changes.

The general procedure is:

1. Preserve the existing commit if recovery may be needed.
2. Prepare the correct file contents.
3. Stage the intended changes.
4. Amend the latest commit.
5. Verify the resulting snapshot.

Create a backup branch:

```bash
git branch backup/before-amend
```

Prepare and stage the corrected files:

```bash
git add src/
```

Amend the commit:

```bash
git commit --amend --no-edit
```

Inspect the resulting snapshot:

```bash
git show --stat HEAD
git diff HEAD^ HEAD
```

The amended commit represents the complete snapshot of the repository at that point, including the intended changes.

# 🗁 Step 7: Amend Without Changing the Commit Message

When you only need to update the commit contents, use:

```bash
git add <file>
git commit --amend --no-edit
```

This is especially useful for:

* Adding forgotten tests.
* Correcting a small implementation error.
* Including a missing configuration file.
* Updating documentation associated with the commit.
* Removing an incorrectly staged file before amendment.

The existing commit message is retained.

# 🗁 Step 8: Change the Commit Author

Git stores author and committer information in each commit.

To replace the author information of the latest commit, use:

```bash
git commit --amend --author="Developer Name <developer@example.com>"
```

To change the author while also editing the commit message:

```bash
git commit --amend --author="Developer Name <developer@example.com>" -m "Update authentication module"
```

To inspect the resulting metadata:

```bash
git log -1 --format=fuller
```

The `--author` option changes the author identity. The committer identity is determined separately by the configured Git identity and environment.

To inspect the configured identity:

```bash
git config user.name
git config user.email
```

To configure the identity for the current repository:

```bash
git config user.name "Developer Name"
git config user.email "developer@example.com"
```

# 🗁 Step 9: Change the Commit Date

Git stores both author and committer timestamps.

You can update the committer date through an amendment:

```bash
git commit --amend --no-edit --date="2026-12-05T10:30:00+06:00"
```

This changes the author date supplied to the amended commit. The committer date is generated separately.

To inspect both timestamps:

```bash
git log -1 --format=fuller
```

Changing commit dates should be done only when there is a legitimate reason, such as correcting inaccurate metadata.

# 🗁 Step 10: Understand the Difference Between Amend and a New Commit

Consider two approaches.

**Create a separate commit:**

```bash
git add src/auth/validator.js
git commit -m "Add missing authentication validation"
```

This adds a new commit to the history.

**Amend the latest commit:**

```bash
git add src/auth/validator.js
git commit --amend --no-edit
```

This creates a replacement for the latest commit.

| Aspect | New commit | Amend |
|---|---|---|
| Commit count | Increases | Usually remains unchanged |
| Previous commit | Preserved | Replaced in current branch history |
| Commit hash | New commit receives a hash | Amended commit receives a new hash |
| Commit message | New message | Existing message retained with `--no-edit` |
| Typical use | New logical change | Correcting the latest commit |

Use a separate commit when the additional changes represent a distinct logical unit of work. Use amend when they belong to the existing latest commit.

# 🗁 Step 11: Amend a Commit That Has Already Been Pushed

Amending a pushed commit rewrites the local branch history.

The remote branch still points to the original commit until the rewritten history is pushed.

Inspect the current branch and remote:

```bash
git branch --show-current
git remote -v
```

Inspect the latest commit:

```bash
git log -1 --oneline
```

After amending the commit, compare the local and remote history:

```bash
git fetch origin
git log --oneline --left-right origin/main...HEAD
```

If the branch is yours to rewrite and no conflicting remote changes exist, update it with:

```bash
git push --force-with-lease origin main
```

Replace `main` with the actual branch name.

`--force-with-lease` checks that the remote reference still points to the value expected by your local repository. It helps prevent accidentally overwriting a remote update you have not incorporated.

It does not replace collaboration or review. Coordinate with other developers before rewriting a shared branch.

# 🗁 Step 12: Recover the Original Commit After an Incorrect Amendment

If an amendment produces an unexpected result, the original commit may still be accessible through the reflog.

Inspect recent reference movements:

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: commit (amend): Fix authentication validation
e4f5g6h HEAD@{1}: commit: Add authentication middleware
i7j8k9l HEAD@{2}: checkout: moving from feature-auth to main
```

The previous commit can be inspected:

```bash
git show e4f5g6h
```

Create a recovery branch:

```bash
git branch recovery/before-amend e4f5g6h
```

If the original state should be restored, inspect the current branch and then reset it deliberately:

```bash
git switch main
git reset --hard recovery/before-amend
```

Use this only after preserving any changes that should remain. The recovery branch provides a reference to the original commit.

# 🗁 Step 13: Verify the Amended Commit

Inspect the latest commit:

```bash
git log -1 --oneline
```

Inspect commit metadata:

```bash
git log -1 --format=fuller
```

Inspect changed files:

```bash
git show --stat HEAD
```

Inspect the full commit diff:

```bash
git show HEAD
```

Compare the previous and amended commits when the previous commit is available:

```bash
git diff HEAD^ HEAD
```

Check repository status:

```bash
git status
```

Confirm that:

* The commit message is correct.
* The expected files are included.
* Unrelated files are not included.
* The author information is correct.
* The working directory is in the expected state.
* The remote branch is updated if necessary.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Amend opens the wrong editor | Git editor configuration | Configure `core.editor` |
| New changes are missing | Files were not staged | Stage the required files before amending |
| Existing message was replaced unexpectedly | `-m` was supplied | Use `--no-edit` to retain the message |
| Unwanted file is included | File was staged accidentally | Use `git restore --staged <file>` before amending |
| Remote push is rejected | Remote history has changed | Fetch and inspect before updating |
| Force push overwrites another update | Remote branch was changed concurrently | Use `--force-with-lease` and coordinate |
| Original commit is no longer visible | Amendment replaced the branch reference | Inspect the reflog |
| Commit hash changed | Amendment created a replacement commit | This is normal Git behavior |

# 🗁 Configure the Git Editor

If `git commit --amend` opens an editor you do not prefer, configure another editor.

For Visual Studio Code:

```bash
git config --global core.editor "code --wait"
```

For Vim:

```bash
git config --global core.editor "vim"
```

For Nano:

```bash
git config --global core.editor "nano"
```

The `--wait` option allows Git to wait until the editor window is closed before continuing.

# 🗁 Best Practices

* Amend only the latest commit unless using a deliberate history-rewriting workflow.
* Inspect staged changes before amending.
* Use `--no-edit` when retaining the existing message.
* Create a backup branch before risky amendments.
* Use clear, descriptive commit messages.
* Avoid amending commits that other developers have already based work on.
* Coordinate before rewriting shared branch history.
* Prefer `--force-with-lease` over unrestricted force pushes when updating rewritten remote history.
* Verify the resulting commit with `git show` and `git log`.
* Never assume that removing a sensitive file from an amended commit removes it from all previous history.
* Rotate credentials if they were exposed.

# 🗁 Useful Commands Reference

| Command | Purpose |
|---|---|
| `git commit --amend` | Edit the latest commit |
| `git commit --amend -m "message"` | Replace the latest commit message |
| `git commit --amend --no-edit` | Amend without changing the message |
| `git add <file>` | Stage a file before amending |
| `git restore --staged <file>` | Remove a file from staging |
| `git commit --amend --author="Name <email>"` | Change the latest commit author |
| `git commit --amend --date="date"` | Change the author date |
| `git show HEAD` | Inspect the latest commit |
| `git show --stat HEAD` | Inspect changed files |
| `git log -1 --format=fuller` | Inspect commit metadata |
| `git reflog` | Locate the previous commit reference |
| `git branch backup/before-amend` | Preserve the current commit reference |
| `git push --force-with-lease origin <branch>` | Update a remote branch after rewriting history |

# 🗁 Amendment Workflow

```mermaid
flowchart TD
    A["Inspect Latest Commit"] --> B["Identify Required Correction"]
    B --> C{"What Needs Changing?"}
    C -->|Message| D["Edit Commit Message"]
    C -->|Forgotten Changes| E["Stage Missing Files"]
    C -->|Unwanted Staged Files| F["Unstage Unwanted Files"]
    C -->|Author Metadata| G["Update Author Information"]
    D --> H["Run git commit --amend"]
    E --> I["Run git commit --amend --no-edit"]
    F --> I
    G --> H
    H --> J["Verify Amended Commit"]
    I --> J
    J --> K{"Already Pushed?"}
    K -->|No| L["Finish"]
    K -->|Yes| M["Coordinate and Inspect Remote"]
    M --> N["Push with --force-with-lease if Appropriate"]
    N --> L
```

# 🗁 Completion Checklist

* [ ] Inspect the latest commit.
* [ ] Identify the required correction.
* [ ] Stage the intended file changes.
* [ ] Remove unwanted files from staging.
* [ ] Amend the latest commit.
* [ ] Verify the commit message and metadata.
* [ ] Verify the commit contents.
* [ ] Confirm the working directory state.
* [ ] Recover the original commit if necessary.
* [ ] Update the remote branch safely if the commit was already pushed.

# 🗁 Final Notes

`git commit --amend` is an effective way to correct the latest commit without adding another logical step to the visible branch history.

Remember that amendment creates a replacement commit rather than modifying an existing commit object. This changes the commit hash and can affect remote branches and other developers' work.

Use amendment freely for unpublished local commits when appropriate, but coordinate carefully before rewriting shared history.
