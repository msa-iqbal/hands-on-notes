# Git Troubleshooting

Git is a distributed version control system used to track source-code changes, manage development history, collaborate with other developers, and maintain multiple versions of a project.

Git troubleshooting involves identifying and resolving problems related to repository operations, branches, commits, remotes, authentication, merging, and repository integrity.

Common Git problems include:

* Merge conflicts.
* Detached HEAD state.
* Lost commits.
* Accidentally deleted branches.
* Rejected pushes.
* Non-fast-forward errors.
* Authentication failures.
* Remote repository not found.
* Working on the wrong branch.
* Accidental commits.
* Repository corruption.

This section provides practical procedures for diagnosing and resolving common Git problems while preserving repository history and avoiding unnecessary data loss.

# 🗁 Git Troubleshooting Scope

The following topics are covered in this section:

| File | Topic |
|---|---|
| `01-merge-conflict.md` | Resolving conflicts during merge and integration |
| `02-detached-head.md` | Recovering from detached HEAD state |
| `03-lost-commit.md` | Recovering commits that are no longer referenced by branches |
| `04-deleted-branch.md` | Recovering deleted local and remote branches |
| `05-rejected-push.md` | Resolving rejected push operations |
| `06-non-fast-forward.md` | Handling non-fast-forward push failures |
| `07-authentication-failure.md` | Troubleshooting Git authentication |
| `08-remote-not-found.md` | Resolving missing or inaccessible remote repositories |
| `09-wrong-branch.md` | Correcting work performed on the wrong branch |
| `10-accidental-commit.md` | Recovering from unintended commits |
| `11-repository-corruption.md` | Diagnosing and recovering damaged repositories |

# 🗁 Common Git Problem Categories

### 🖆 Repository and History Problems

These problems affect Git's commit history, references, and repository structure.

Examples:

* Detached HEAD.
* Lost commits.
* Deleted branches.
* Accidental commits.
* Repository corruption.

### 🖆 Branch and Integration Problems

These problems occur when multiple branches contain different changes or when developers integrate changes incorrectly.

Examples:

* Merge conflicts.
* Wrong branch.
* Non-fast-forward updates.
* Branch deletion.

### 🖆 Remote and Authentication Problems

These problems affect communication between local repositories and remote Git hosting services.

Examples:

* Rejected pushes.
* Authentication failures.
* Remote repository not found.
* Remote branch synchronization problems.

# 🗁 Understand Git Repository Architecture

A Git repository contains several important components:

* Working directory: files currently being edited.
* Staging area: changes prepared for the next commit.
* Local repository: committed project history.
* References: branch names, tags, and other references.
* Remote repository: another repository used for collaboration.

A simplified Git workflow is:

```mermaid
flowchart TD
    A["Working Directory"] --> B["git add"]
    B --> C["Staging Area"]
    C --> D["git commit"]
    D --> E["Local Repository"]
    E --> F["git push"]
    F --> G["Remote Repository"]
    G --> H["git fetch"]
    H --> I["Remote-Tracking References"]
    I --> J["git merge or git rebase"]
    J --> A
```

Understanding these components helps identify where an operation is failing.

# 🗁 Initial Diagnosis

Before modifying repository history, collect information about the current repository state.

### 🖆 Inspect Repository Status

```bash
git status
```

This command reports:

* Current branch.
* Changes in the working directory.
* Staged changes.
* Untracked files.
* Merge or rebase state.

### 🖆 Inspect Current Branch

```bash
git branch --show-current
```

### 🖆 Inspect Local Branches

```bash
git branch
```

### 🖆 Inspect All Branches

```bash
git branch -a
```

### 🖆 Inspect Commit History

```bash
git log --oneline --graph --decorate --all
```

### 🖆 Inspect Remote Configuration

```bash
git remote -v
```

### 🖆 Inspect Recent Repository Operations

```bash
git reflog
```

The reflog records recent changes to local references, including many operations that do not appear in the ordinary commit history.

# 🗁 Recommended Troubleshooting Methodology

Use a structured process instead of immediately resetting or deleting repository data.

```mermaid
flowchart TD
    A["Git Operation Fails"] --> B["Inspect git status"]
    B --> C["Identify Current Branch and Repository State"]
    C --> D["Inspect Recent Commits and References"]
    D --> E["Identify the Failure Category"]
    E --> F["Preserve Important Changes"]
    F --> G["Apply the Appropriate Recovery Procedure"]
    G --> H["Verify Repository Integrity"]
    H --> I["Test the Original Git Operation"]
```

# 🗁 Preserve Repository Data Before Recovery

Some Git recovery operations can permanently discard uncommitted changes or rewrite commit history.

Before performing potentially destructive operations:

### 🖆 Inspect Working Directory Changes

```bash
git status
git diff
git diff --staged
```

### 🖆 Create a Backup Copy

For a simple filesystem-level backup, copy the repository directory to a separate location.

Alternatively, create a bundle containing Git repository history:

```bash
git bundle create ../repository-backup.bundle --all
```

Inspect the resulting bundle:

```bash
git bundle verify ../repository-backup.bundle
```

A Git bundle preserves referenced commits and tags included in the selected references. It does not automatically include uncommitted working-directory changes or every unreachable object.

For important projects, use both a repository backup and a separate copy of uncommitted files.

### 🖆 Preserve Uncommitted Changes

If the working directory is in a suitable state, stash changes:

```bash
git stash push -u -m "Backup before troubleshooting"
```

Review available stashes:

```bash
git stash list
```

Restore a stash without immediately deleting it:

```bash
git stash apply
```

Use `git stash pop` only when you are ready to apply and remove the stash entry.

# 🗁 Essential Git Diagnostic Commands

| Command | Purpose |
|---|---|
| `git status` | Inspect repository state |
| `git diff` | Inspect unstaged changes |
| `git diff --staged` | Inspect staged changes |
| `git log --oneline` | Review commit history |
| `git log --graph --all` | Visualize branch history |
| `git branch -a` | List local and remote-tracking branches |
| `git remote -v` | Inspect remote URLs |
| `git fetch --all --prune` | Update remote references and remove stale remote-tracking references |
| `git reflog` | Inspect recent reference movements |
| `git show` | Inspect a commit or Git object |
| `git fsck --full` | Check repository object integrity |
| `git stash list` | List saved stashes |

# 🗁 Safe Troubleshooting Principles

Follow these principles when diagnosing Git problems:

* Inspect repository status before executing recovery commands.
* Identify the current branch before committing or merging.
* Preserve uncommitted changes.
* Back up important repositories before history rewriting.
* Understand the difference between local and remote branches.
* Prefer non-destructive inspection commands first.
* Avoid unnecessary `git reset --hard`.
* Avoid force-pushing shared branches without coordination.
* Verify commit history after recovery.
* Communicate history changes to other developers.
* Use `git reflog` when commits or branches appear to be lost.
* Keep remote repository URLs and authentication configuration accurate.

# 🗁 Troubleshooting Workflow by Problem

| Problem | First Diagnostic Command | General Recovery Direction |
|---|---|---|
| Merge conflict | `git status` | Resolve conflicting files and complete integration |
| Detached HEAD | `git status` | Create or switch to an appropriate branch |
| Lost commit | `git reflog` | Recover the commit using its hash |
| Deleted branch | `git reflog` | Recreate the branch from a recovered commit |
| Rejected push | `git status` | Inspect remote changes and push requirements |
| Non-fast-forward | `git fetch` | Integrate remote history before pushing |
| Authentication failure | `git remote -v` | Verify credentials and authentication method |
| Remote not found | `git remote -v` | Correct the remote URL or repository access |
| Wrong branch | `git branch --show-current` | Move work to the intended branch |
| Accidental commit | `git log -n 5` | Select an appropriate commit-recovery strategy |
| Repository corruption | `git fsck --full` | Inspect damaged objects and recover from backups |

# 🗁 Recovery Risk Classification

Git troubleshooting operations have different levels of risk.

| Risk Level | Examples | Recommended Approach |
|---|---|---|
| Low | `git status`, `git log`, `git diff` | Safe initial inspection |
| Low | `git fetch`, `git show`, `git reflog` | Inspect repository state |
| Moderate | `git stash`, `git cherry-pick` | Verify changes and conflicts |
| Moderate | `git revert`, `git reset --soft` | Understand commit-history effects |
| High | `git reset --hard` | Preserve important changes first |
| High | `git push --force` | Coordinate with repository collaborators |
| High | Manual `.git` directory modification | Use only with a verified recovery plan |

# 🗁 General Troubleshooting Checklist

Before considering a Git problem resolved, verify:

* [ ] Correct repository is open.
* [ ] Current branch is identified.
* [ ] Working-directory changes are understood.
* [ ] Staged changes are reviewed.
* [ ] Recent commits are inspected.
* [ ] Remote configuration is correct.
* [ ] Important changes are backed up.
* [ ] The recovery operation completed successfully.
* [ ] Commit history is consistent.
* [ ] Branch references point to the expected commits.
* [ ] The original Git operation works.
* [ ] Collaborators are informed if shared history was modified.

# 🗁 Summary

Git troubleshooting requires understanding repository state, commit history, branch references, staging, and remote synchronization.

A reliable troubleshooting process should:

1. Inspect repository status.
2. Identify the current branch.
3. Review commit history and references.
4. Determine the failure category.
5. Preserve important changes.
6. Apply the appropriate recovery procedure.
7. Verify repository integrity.
8. Test the original operation.

The key principle is to inspect before modifying. Many Git problems can be resolved safely using repository status, commit history, reflog, and remote inspection without discarding valuable work.
