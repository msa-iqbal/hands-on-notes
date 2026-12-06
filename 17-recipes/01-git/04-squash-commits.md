# Squash Git Commits

Squashing Git commits combines multiple commits into a single commit. It is commonly used to clean up a feature branch before merging it into the main branch, remove temporary commits, and create a more meaningful project history.

Git provides several ways to squash commits, including interactive rebase, merge squash, and soft reset. Each method has different effects on branch history and should be selected according to the workflow.

# 🗁 What Is Commit Squashing?

Suppose a feature branch contains several small commits:

```text
a1b2c3d Add user model
b2c3d4e Fix validation
c3d4e5f Update error handling
d4e5f6a Fix typo
e5f6a7b Add tests
```

These commits may represent incremental development work. Before merging, you might prefer a single commit that describes the completed feature.

After squashing:

```text
f6a7b8c Add user registration feature
```

Squashing combines changes from multiple commits into one commit. The resulting commit has a new commit hash because Git commits are immutable objects.

# 🗁 Why Squash Commits?

Common reasons include:

* Keep the main branch history concise and readable.
* Combine temporary fixes into the original implementation.
* Remove unnecessary intermediate commits.
* Group related changes into a logical unit.
* Prepare a feature branch for a clean merge.
* Make code reviews and historical investigation easier.

Squashing is particularly useful when a feature branch contains many small commits that do not need to remain individually visible in the final project history.

# 🗁 Inspect the Commit History

Before squashing, inspect the current branch and its commit history.

Show recent commits:

```bash
git log --oneline
```

Show commits with a graph:

```bash
git log --oneline --graph --decorate --all
```

Show the current branch:

```bash
git branch --show-current
```

Inspect the difference between the current branch and `main`:

```bash
git log --oneline main..HEAD
```

Review the changes introduced by the branch:

```bash
git diff main...HEAD
```

Replace `main` with the appropriate base branch if your repository uses another branch name.

# 🗁 Method 1: Squash Commits with Interactive Rebase

Interactive rebase is the most flexible method for combining commits within the current branch.

It allows you to select which commits to retain, squash, reword, edit, or remove.

Start an interactive rebase for the last three commits:

```bash
git rebase -i HEAD~3
```

Git opens an editor with a list similar to:

```text
pick a1b2c3d Add user model
pick b2c3d4e Fix validation
pick c3d4e5f Update error handling
```

The first commit is the base commit to retain. Change the following `pick` commands to `squash` or `fixup`.

For example:

```text
pick a1b2c3d Add user model
squash b2c3d4e Fix validation
squash c3d4e5f Update error handling
```

Save and close the editor.

Git combines the selected commits and opens another editor for the resulting commit message.

Provide a meaningful message:

```text
Add user registration feature

- Introduce the user model
- Add input validation
- Improve error handling
```

Save and close the editor to complete the rebase.

Verify the result:

```bash
git log --oneline -5
```

The three original commits should now be represented by one new commit.

# 🗁 Understanding Rebase Commands

Interactive rebase supports several commands.

| Command | Purpose |
|---|---|
| `pick` | Keep the commit as a separate commit |
| `reword` | Keep the commit but edit its message |
| `edit` | Pause to modify the commit |
| `squash` | Combine the commit with the previous commit and edit the combined message |
| `fixup` | Combine the commit with the previous commit and discard its message |
| `drop` | Remove the commit from the rebased history |
| `exec` | Execute a shell command during rebase |
| `break` | Pause the rebase at that point |

The order of commits matters. A `squash` or `fixup` command combines a commit with the preceding commit in the rebase sequence.

# 🗁 Method 2: Squash All Feature Branch Commits

To combine all commits on a feature branch into one, first identify the common base commit.

For example, if the feature branch was created from `main`:

```bash
git merge-base main HEAD
```

The command prints the common ancestor commit hash.

Start an interactive rebase from that base:

```bash
git rebase -i <base-commit>
```

Change the rebase instructions so that the first commit is `pick` and all subsequent commits are `squash` or `fixup`.

Example:

```text
pick a1b2c3d Add user model
squash b2c3d4e Add validation
squash c3d4e5f Add API endpoint
squash d4e5f6a Add tests
```

Complete the rebase and verify the branch history:

```bash
git log --oneline main..HEAD
```

This approach is useful when preparing an entire feature branch for integration.

# 🗁 Method 3: Squash with Soft Reset

A soft reset moves the current branch reference backward while keeping changes staged in the index.

It can combine several commits into a single new commit.

First, inspect the branch history:

```bash
git log --oneline
```

Suppose you want to combine the last three commits.

Run:

```bash
git reset --soft HEAD~3
```

The changes introduced by those commits remain staged.

Create a new commit:

```bash
git commit -m "Add user registration feature"
```

Verify the result:

```bash
git status
git log --oneline -5
```

The previous three commits are replaced in the current branch history by one new commit.

**Important:** `git reset --soft` changes the current branch history. It does not preserve the individual commits on that branch reference. Use it carefully, especially when commits have already been pushed or shared.

# 🗁 Method 4: Squash Commits During Merge

Git supports squash merging, which combines all changes from a source branch into one commit on the target branch.

First, switch to the target branch:

```bash
git switch main
```

Update it:

```bash
git pull origin main
```

Merge the feature branch using squash:

```bash
git merge --squash feature/user-registration
```

Git stages the combined changes without creating a merge commit.

Review the staged changes:

```bash
git status
git diff --cached
```

Create the resulting commit:

```bash
git commit -m "Add user registration feature"
```

Push the target branch:

```bash
git push origin main
```

A squash merge creates one new commit on the target branch. It does not rewrite the source branch's commit history.

This is a useful approach when a team wants a clean main-branch history while preserving the original feature branch history for review or reference.

# 🗁 Method 5: Squash Using GitHub Pull Requests

GitHub provides a squash-and-merge option for pull requests.

Typical workflow:

1. Push the feature branch to GitHub.
2. Create a pull request targeting `main`.
3. Review and approve the changes.
4. Select **Squash and merge**.
5. Edit the resulting commit message if necessary.
6. Confirm the merge.

GitHub combines the pull request's commits into one commit on the base branch.

The original feature branch commits remain in that branch until it is deleted or otherwise modified.

# 🗁 Understanding the Different Methods

| Method | Rewrites source branch history | Creates one commit on target branch | Typical use |
|---|---|---|---|
| Interactive rebase | Yes | No, unless subsequently merged | Clean up feature branch |
| Soft reset | Yes | No, unless subsequently merged | Replace recent commits |
| Squash merge | No | Yes | Integrate a feature branch |
| GitHub squash merge | No | Yes | Pull request integration |

Choose the method based on whether you want to rewrite the source branch or simply create a single commit on the target branch.

# 🗁 Squashing Only Selected Commits

You do not have to squash every commit in a branch.

For example:

```text
pick a1b2c3d Add authentication service
squash b2c3d4e Fix authentication validation
pick c3d4e5f Add authorization middleware
squash d4e5f6a Fix middleware error handling
```

This produces two logical commits:

```text
Add authentication service
Add authorization middleware
```

Use this approach when separate features or logical changes should remain distinct.

# 🗁 Change the Combined Commit Message

During an interactive rebase, Git normally opens an editor when using `squash`.

You can replace the combined commit message with a clear description.

Example:

```text
Add authentication and authorization

- Implement authentication service
- Validate authentication credentials
- Add authorization middleware
- Handle authorization errors
```

If you use `fixup`, Git discards the message of the fixup commit and retains the message of the preceding commit.

For a message-only update after squashing:

```bash
git commit --amend
```

# 🗁 Squashing Already-Pushed Commits

Interactive rebase and soft reset rewrite commit history. If the original commits have already been pushed, the remote branch may no longer match the rewritten local branch.

After confirming that rewriting the shared branch is acceptable, update the remote branch using:

```bash
git push --force-with-lease origin feature/user-registration
```

`--force-with-lease` checks that the remote branch has not changed unexpectedly since your last known remote state. It is generally safer than plain `--force`.

Before rewriting a shared branch:

* Coordinate with collaborators.
* Check whether someone has based work on the existing commits.
* Fetch the latest remote changes.
* Preserve any important work before rewriting.
* Communicate that the branch history has changed.

Avoid force-pushing to protected branches or shared branches without an agreed team workflow.

# 🗁 Recover from an Incorrect Squash

If a rebase or reset produces an unexpected result, Git's reflog can help locate the previous branch state.

Inspect the reflog:

```bash
git reflog
```

Example:

```text
f6a7b8c HEAD@{0}: rebase (finish): returning to refs/heads/feature
e5f6a7b HEAD@{1}: rebase (start): checkout HEAD~3
d4e5f6a HEAD@{2}: commit: Add tests
c3d4e5f HEAD@{3}: commit: Fix validation
b2c3d4e HEAD@{4}: commit: Add user model
```

Identify the commit or previous branch state you want to recover.

Create a recovery branch before changing anything:

```bash
git branch recovery/pre-squash <commit-hash>
```

If you have verified the correct previous state and want to restore the current branch:

```bash
git reset --hard <commit-hash>
```

**Important:** `git reset --hard` discards tracked working-tree and index changes that differ from the selected commit. Preserve uncommitted work before using it.

# 🗁 Squash Workflow Diagram

```mermaid
flowchart TD
    A["Start: Feature branch has multiple commits"] --> B["Inspect branch history"]
    B --> C{"Choose squash strategy"}
    C --> D["Interactive rebase"]
    C --> E["Soft reset"]
    C --> F["Squash merge"]
    C --> G["GitHub squash and merge"]
    D --> H["Review combined changes"]
    E --> H
    F --> I["Review staged changes"]
    G --> J["Review pull request result"]
    H --> K["Create or confirm commit"]
    I --> K
    J --> L["Verify target branch history"]
    K --> L
    L --> M["Complete"]
```

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Rebase reports conflicts | Changes overlap between commits | Resolve conflicts and continue the rebase |
| Squash editor contains an unexpected message | Git combines existing commit messages | Edit the final message before saving |
| `squash` cannot be used for the first commit | There is no preceding commit in the rebase sequence | Keep the first commit as `pick` |
| Remote push is rejected | Local history differs from remote history | Fetch and inspect changes; coordinate before using `--force-with-lease` |
| Changes disappear after reset | Incorrect reset target or reset mode | Inspect `git reflog` and recover the previous state |
| Squash merge creates no commit automatically | `git merge --squash` stages changes but does not commit | Review the index and run `git commit` |
| Unexpected commits appear in the rebase list | Incorrect rebase base or commit range | Verify the common ancestor and rebase range |

# 🗁 Best Practices

* Inspect the commit history before squashing.
* Use interactive rebase when you need precise control over individual commits.
* Use squash merge when you want one commit on the target branch without rewriting the feature branch.
* Write meaningful commit messages that describe the complete logical change.
* Keep unrelated changes in separate commits.
* Run tests after completing a rebase or squash operation.
* Review the final diff before pushing.
* Coordinate before rewriting commits that others may depend on.
* Prefer `--force-with-lease` over plain `--force` when an agreed history rewrite is necessary.
* Create a recovery reference when performing risky history changes.

# 🗁 Useful Commands Reference

| Command | Description |
|---|---|
| `git log --oneline` | Show compact commit history |
| `git log --graph --oneline --all` | Display commit history as a graph |
| `git log main..HEAD` | Show commits on the current branch not in `main` |
| `git merge-base main HEAD` | Find the common ancestor |
| `git rebase -i HEAD~3` | Interactively rebase the last three commits |
| `git reset --soft HEAD~3` | Move branch reference backward while retaining staged changes |
| `git merge --squash feature` | Stage combined changes from a feature branch |
| `git diff --cached` | Review staged changes |
| `git commit --amend` | Modify the latest commit |
| `git reflog` | Inspect recent reference movements |
| `git push --force-with-lease` | Safely update a rewritten remote branch, subject to lease checks |

# 🗁 Practical Checklist

Before squashing:

* [ ] Confirm the current branch.
* [ ] Inspect the commit history.
* [ ] Identify the correct base commit.
* [ ] Review the changes that will be combined.
* [ ] Select the appropriate squash method.
* [ ] Preserve any important work before rewriting history.

After squashing:

* [ ] Verify the resulting commit history.
* [ ] Review the final commit message.
* [ ] Inspect the final diff.
* [ ] Run relevant tests.
* [ ] Push the updated branch if required.
* [ ] Coordinate with collaborators if shared history was rewritten.

# 🗁 Summary

Commit squashing combines multiple commits into a single logical commit.

Use interactive rebase for fine-grained control over feature branch history, soft reset for consolidating recent local commits, and squash merge when integrating a feature branch into a target branch as one commit.

The most important distinction is that **interactive rebase and soft reset rewrite the source branch history, while squash merge creates one commit on the target branch without rewriting the source branch's commits.**
