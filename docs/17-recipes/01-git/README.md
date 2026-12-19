# Git Recipes

Git is a distributed version control system used to track changes, manage development history, collaborate with other developers, and maintain source code repositories.

This section of Hands-on-Notes provides practical Git recipes for handling common repository operations, recovering lost work, modifying commit history, resolving merge conflicts, managing tags, and migrating repositories.

Each recipe focuses on a specific task and provides an actionable procedure, relevant commands, verification steps, and practical considerations.

# 🗁 Objectives

After completing this section, you should be able to:

* Recover deleted local and remote branches.
* Locate and recover lost commits.
* Rewrite the most recent commit.
* Combine multiple commits into a single commit.
* Remove sensitive files from repository history.
* Undo commits that have already been pushed.
* Diagnose and resolve merge conflicts.
* Create and push Git tags.
* Migrate repositories while preserving their history and references.
* Understand the risks associated with rewriting shared Git history.

# 🗁 Folder Structure

```text
01-git/
├── README.md
├── 01-recover-deleted-branch.md
├── 02-recover-lost-commit.md
├── 03-rewrite-last-commit.md
├── 04-squash-commits.md
├── 05-remove-sensitive-file-from-history.md
├── 06-undo-pushed-commit.md
├── 07-resolve-merge-conflict.md
├── 08-create-and-push-tag.md
└── 09-migrate-repository.md
```

# 🗁 Recipe Roadmap

Follow the recipes in the exact order listed below.

|#|Topic|What You'll Learn|
|---|---|---|
|01|Recover Deleted Branch|Recover a deleted local or remote branch using Git reflog and commit references|
|02|Recover Lost Commit|Find and restore commits that are no longer reachable from a branch or tag|
|03|Rewrite Last Commit|Amend the latest commit message, content, author information, or staged changes|
|04|Squash Commits|Combine multiple commits into a single clean commit using interactive rebase|
|05|Remove Sensitive File From History|Remove accidentally committed secrets or sensitive files from Git history and clean affected references|
|06|Undo Pushed Commit|Safely undo commits that have already been pushed using revert or history rewriting when appropriate|
|07|Resolve Merge Conflict|Identify conflicting changes, resolve conflicts, stage resolutions, and complete the merge|
|08|Create and Push Tag|Create annotated or lightweight tags and push tags to a remote repository|
|09|Migrate Repository|Move a Git repository between remotes while preserving branches, tags, and repository history|

# 🗁 Recommended Workflow

The recipes progress from repository recovery to history modification, collaboration, release management, and repository migration.

```mermaid
flowchart TD
    A["Recover Deleted Branch"] --> B["Recover Lost Commit"]
    B --> C["Rewrite Last Commit"]
    C --> D["Squash Commits"]
    D --> E["Remove Sensitive File from History"]
    E --> F["Undo Pushed Commit"]
    F --> G["Resolve Merge Conflict"]
    G --> H["Create and Push Tag"]
    H --> I["Migrate Repository"]
```

The workflow provides a learning sequence rather than a requirement that every operation must be performed in this order in a real project.

# 🗁 Prerequisites

Before working through these recipes, understand the following Git fundamentals:

* Git repositories and working directories.
* The staging area and commit lifecycle.
* Branches and branch references.
* Local and remote repositories.
* Commit history and parent relationships.
* Merge and rebase operations.
* Remote tracking branches.
* Git remotes such as `origin`.
* Basic command-line navigation.

Useful commands to review include:

```bash
git init
git clone <repository-url>
git status
git add <file>
git commit -m "Commit message"
git log --oneline --graph --decorate --all
git branch
git switch <branch>
git fetch
git pull
git push
git remote -v
```

# 🗁 Important Git Concepts

**Working directory**

The working directory contains the files currently checked out from the repository. It may contain modified, untracked, or deleted files.

**Staging area**

The staging area records the changes selected for the next commit.

**Commit**

A commit is a snapshot of the repository state with metadata and references to its parent commit or commits.

**Branch**

A branch is a movable reference to a commit. Branches allow development work to progress independently.

**HEAD**

`HEAD` identifies the currently checked-out commit or, in an attached state, the current branch reference.

**Reflog**

The reflog records updates to local references such as `HEAD` and branch pointers. It can help locate commits after a branch deletion, reset, or other reference movement.

**Remote**

A remote is a named reference to another repository, commonly hosted on a service such as GitHub, GitLab, or Bitbucket.

# 🗁 Understanding Git History and References

Git stores repository history as a graph of commits. Branches and tags are references pointing to commits in that graph.

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"]
    B --> C["Commit C"]
    C --> D["Commit D"]
    C --> E["Commit E"]

    D --> F["main"]
    E --> G["feature"]
    B --> H["release tag"]
```

Deleting a branch normally removes its branch reference, not immediately the commits it pointed to. Those commits may remain recoverable while they are still available through other references, reflogs, or Git object storage.

# 🗁 Safety Guidelines

Git operations that modify history or remove references require careful handling.

* Inspect the current repository state before modifying it.
* Use `git status` before committing, resetting, rebasing, or merging.
* Create a backup branch before performing risky history operations.
* Understand the difference between `git revert` and `git reset`.
* Avoid rewriting shared branch history without coordination.
* Prefer `git revert` when undoing published changes in shared branches.
* Use `git push --force-with-lease` instead of an unrestricted force push when rewriting remote history is necessary.
* Fetch remote changes before making decisions based on remote branch state.
* Protect credentials and private keys.
* Rotate exposed credentials even after removing them from repository history.
* Verify repository state after every recovery or history modification.

A useful backup approach before a risky operation is:

```bash
git branch backup/before-operation
```

For an additional repository-level backup, create a bundle:

```bash
git bundle create ../repository-backup.bundle --all
```

# 🗁 Choosing the Correct Recovery Operation

Different Git problems require different recovery strategies.

| Situation | Common approach |
|---|---|
| Deleted local branch | Inspect reflog and recover the branch reference |
| Lost commit after reset | Locate the commit through reflog or object inspection |
| Incorrect latest commit message | Amend the latest commit |
| Multiple commits should become one | Interactive rebase or squash merge |
| Sensitive file exists in history | Rewrite affected history and rotate exposed secrets |
| Published commit must be undone | Use `git revert` when shared history must remain intact |
| Local changes conflict with another branch | Resolve the merge conflict |
| Release needs a version identifier | Create and push a Git tag |
| Repository must move to another host | Mirror or transfer repository references and objects |

# 🗁 Working with Reflog

The reflog is particularly important for recovering from accidental local reference changes.

Inspect recent reference movements:

```bash
git reflog
```

Inspect the reflog for a specific branch:

```bash
git reflog show main
```

Inspect a commit:

```bash
git show <commit-hash>
```

Create a recovery branch from a known commit:

```bash
git switch -c recovery-branch <commit-hash>
```

Reflog entries are local and expire according to repository configuration and maintenance behavior. They should not be treated as permanent backups.

# 🗁 Shared Repository Considerations

Some recipes modify commit history. This can affect other developers who have already fetched or based work on the previous history.

Before rewriting shared history:

* Identify all affected branches.
* Coordinate with collaborators.
* Preserve a backup reference where appropriate.
* Communicate which branches require synchronization.
* Explain whether collaborators should rebase, reset, or reclone.
* Avoid overwriting commits that other developers have published.

A normal push is preferable whenever the existing remote history can be preserved.

# 🗁 Verification Checklist

After completing a recipe, verify the repository state.

```bash
git status
git log --oneline --graph --decorate --all
git branch -avv
git remote -v
```

Depending on the operation, also verify:

* The expected branch exists.
* The recovered commit is accessible.
* The commit history has the intended structure.
* No unintended files are staged or committed.
* The remote branch contains the expected changes.
* Tags exist locally and remotely when required.
* Sensitive credentials have been rotated.
* The working tree is in the expected state.

# 🗁 Completion Checklist

* [ ] Recover a deleted branch.
* [ ] Recover a lost commit.
* [ ] Rewrite the latest commit.
* [ ] Squash multiple commits.
* [ ] Remove a sensitive file from repository history.
* [ ] Undo a pushed commit.
* [ ] Resolve a merge conflict.
* [ ] Create and push a Git tag.
* [ ] Migrate a repository.

# 🗁 Useful References

* [Git Documentation](https://git-scm.com/doc)
* [Git Reference](https://git-scm.com/docs)
* [Git Book](https://git-scm.com/book/en/v2)
* [Git Reflog Documentation](https://git-scm.com/docs/git-reflog)
* [Git Reset Documentation](https://git-scm.com/docs/git-reset)
* [Git Revert Documentation](https://git-scm.com/docs/git-revert)
* [Git Rebase Documentation](https://git-scm.com/docs/git-rebase)
* [GitHub Documentation](https://docs.github.com/)

# 🗁 Final Goal

By completing this section, you should be able to recover from common Git mistakes, maintain clean repository history, resolve collaboration problems, manage release tags, and transfer repositories safely.

The most important skill is understanding what each Git operation changes: the working directory, staging area, commit graph, local references, or remote repository. This knowledge helps you choose the correct procedure and avoid unnecessary data loss.
