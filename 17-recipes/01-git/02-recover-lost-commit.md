# Recover Lost Git Commit

A Git commit can become difficult to find after operations such as `git reset`, branch deletion, rebasing, or accidental reference changes. In many cases, the commit has not been immediately removed from the repository. It may still be accessible through the reflog or as an unreachable Git object.

This recipe explains how to locate lost commits, inspect their contents, recover them safely, and restore their changes to an existing branch.

The primary recovery techniques are:

* Using the Git reflog to locate previous commit references.
* Creating a recovery branch from a known commit.
* Cherry-picking a recovered commit onto another branch.
* Searching for unreachable commits with `git fsck`.
* Recovering commits after reset, rebase, or accidental branch changes.

# 🗁 Objectives

After completing this recipe, you should be able to:

* Understand why commits become unreachable.
* Locate previous commit references using the reflog.
* Recover commits after `git reset`.
* Recover commits after accidental branch changes.
* Restore commits after an interrupted or incorrect rebase.
* Search for unreachable commits.
* Create recovery branches and restore individual commits.
* Verify recovered commit history and repository state.
* Understand Git object retention and recovery limitations.

# 🗁 Prerequisites

You should have:

* Git installed and configured.
* Access to the affected Git repository.
* Basic knowledge of commits, branches, and references.
* Familiarity with `git log`, `git reflog`, and `git status`.

Verify the repository:

```bash
git status
git log --oneline --graph --decorate --all
```

# 🗁 Understand How a Commit Becomes Lost

Git commits are objects connected through parent references. Branches and tags point to commits, while `HEAD` identifies the currently checked-out commit or branch.

A commit may become unreachable when no active reference points to it and no other reachable commit depends on it.

Common causes include:

| Operation | How a commit can become difficult to find |
|---|---|
| `git reset --hard` | Moves the current branch reference backward |
| Branch deletion | Removes the branch reference |
| Interactive rebase | Replaces existing commits with rewritten commits |
| `git commit --amend` | Replaces the previous commit reference |
| Incorrect branch switching | Causes work to be committed on an unexpected branch |
| Force push | Replaces the remote branch history |
| Reference modification | Moves or removes a branch or tag reference |

Consider this example:

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"]
    B --> C["Commit C"]
    C --> D["Commit D"]
    D --> E["Commit E"]
    E --> F["main"]

    D -. "Previous branch position" .-> G["Commit E becomes unreachable"]
```

If `main` is reset from Commit E to Commit D, Commit E may become unreachable from the current branch.

However, the commit object may remain available through the reflog or Git object database.

# 🗁 Understand Git Reflog

The reflog records updates to local references, including changes to `HEAD` and branch pointers.

It is one of the most useful tools for recovering commits after accidental operations.

Inspect the reflog:

```bash
git reflog
```

Example output:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
e4f5g6h HEAD@{1}: commit: Implement user authentication
i7j8k9l HEAD@{2}: commit: Add login validation
m1n2o3p HEAD@{3}: checkout: moving from main to feature-auth
```

In this example, `HEAD@{1}` identifies the commit that existed before the reset.

The commit hash is:

```text
e4f5g6h
```

Inspect the commit:

```bash
git show e4f5g6h
```

The reflog entry is a convenient reference to the commit, but the commit hash is preferable for creating a durable recovery reference.

# 🗁 Step 1: Inspect the Current Repository State

Before attempting recovery, inspect the current branch and working directory.

```bash
git status
git branch -avv
git log --oneline --graph --decorate --all
```

Record the current branch and identify whether the expected commit is missing from the visible history.

If the working directory contains uncommitted changes, preserve them before performing recovery operations.

For example, create a temporary stash:

```bash
git stash push -u -m "Backup before commit recovery"
```

The `-u` option includes untracked files.

Alternatively, copy important files outside the repository.

# 🗁 Step 2: Locate the Lost Commit Using Reflog

Inspect the `HEAD` reflog:

```bash
git reflog
```

To display more entries:

```bash
git reflog --all
```

Inspect the reflog of a particular branch:

```bash
git reflog show main
```

Search reflog entries for a specific operation:

```bash
git reflog --all --grep-reflog="reset"
```

Identify the commit that contains the missing work.

For additional context, inspect the commit:

```bash
git show --stat <commit-hash>
```

Display its full details:

```bash
git show <commit-hash>
```

Do not select a commit based only on its position in the reflog. Verify its message, timestamp, parent relationship, and file changes.

# 🗁 Step 3: Create a Recovery Branch

The safest initial recovery approach is to create a new branch pointing to the lost commit.

```bash
git branch recovery/lost-commit <commit-hash>
```

Alternatively, create the branch and switch to it:

```bash
git switch -c recovery/lost-commit <commit-hash>
```

This creates a new reference to the recovered commit without modifying the original branch.

Inspect the recovered branch:

```bash
git log --oneline --graph --decorate -10
```

Inspect the latest commit:

```bash
git show --stat HEAD
```

Verify that the expected files and changes are present.

# 🗁 Step 4: Recover a Commit After `git reset --hard`

A hard reset moves the current branch reference and updates the working directory and staging area.

Example:

```bash
git reset --hard HEAD~2
```

This moves the current branch backward by two commits.

If the previous commits are no longer visible in the branch history, inspect the reflog:

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~2
e4f5g6h HEAD@{1}: commit: Add payment integration
i7j8k9l HEAD@{2}: commit: Add payment validation
```

Recover the previous branch position:

```bash
git branch recovery/before-reset e4f5g6h
```

Inspect the recovered history:

```bash
git log --oneline --graph recovery/before-reset
```

If the recovered branch contains all the expected commits, you can restore the original branch after reviewing the current state.

For example, switch to the original branch and reset it to the recovered commit:

```bash
git switch main
git reset --hard recovery/before-reset
```

Only perform this restoration after confirming that replacing the current branch history is intended and that important current changes have been preserved.

# 🗁 Step 5: Recover a Commit After Interactive Rebase

Interactive rebase can rewrite commit history by changing commit order, combining commits, editing commit messages, or removing commits.

For example:

```bash
git rebase -i HEAD~4
```

If a commit was accidentally removed or the resulting history is incorrect, inspect the reflog:

```bash
git reflog
```

Look for entries associated with the rebase operation.

Example:

```text
a1b2c3d HEAD@{0}: rebase (finish): returning to refs/heads/feature-auth
e4f5g6h HEAD@{1}: rebase (pick): Add authentication middleware
i7j8k9l HEAD@{2}: rebase (start): checkout HEAD~4
m1n2o3p HEAD@{3}: commit: Add authorization checks
```

Inspect candidate commits:

```bash
git show m1n2o3p
```

Create a recovery branch:

```bash
git switch -c recovery/before-rebase m1n2o3p
```

Compare the recovered history with the rewritten branch:

```bash
git log --oneline --graph --decorate --all
```

The old and rewritten commits may have different hashes even when their file changes are similar. This is expected because rewriting commit metadata or parent relationships produces new commit objects.

# 🗁 Step 6: Recover an Individual Commit Using Cherry-Pick

Sometimes you do not need to restore an entire branch. You may only need one lost commit.

First, create a recovery branch or otherwise preserve the commit with a reference:

```bash
git branch recovery/individual-commit <commit-hash>
```

Switch to the branch that should receive the changes:

```bash
git switch main
```

Apply the recovered commit:

```bash
git cherry-pick <commit-hash>
```

Git creates a new commit on the current branch containing the changes introduced by the selected commit.

Inspect the result:

```bash
git log --oneline -5
git show --stat HEAD
```

If the cherry-pick causes conflicts, resolve the affected files and stage them:

```bash
git add <resolved-file>
git cherry-pick --continue
```

To cancel the cherry-pick operation:

```bash
git cherry-pick --abort
```

Cherry-picking creates a new commit rather than restoring the original commit object as the current branch tip. The original commit remains available through the recovery reference.

# 🗁 Step 7: Search for Unreachable Commits with Git FSCK

If the reflog does not contain the required commit, Git's object database can be inspected for unreachable objects.

Run:

```bash
git fsck --full --no-reflogs --unreachable
```

Example output:

```text
unreachable commit e4f5g6h123456789...
unreachable commit i7j8k9l123456789...
```

Inspect a candidate:

```bash
git show e4f5g6h123456789
```

Display its summary:

```bash
git show --stat e4f5g6h123456789
```

If it contains the expected changes, create a recovery branch:

```bash
git branch recovery/fsck-commit e4f5g6h123456789
```

You can also ask Git to write dangling objects into the repository's lost-and-found directory:

```bash
git fsck --full --no-reflogs --lost-found
```

Git may create files under:

```text
.git/lost-found/
├── commit/
└── other/
```

Inspect candidate objects with `git show` before using them.

# 🗁 Step 8: Inspect Commit Relationships

When several unreachable commits are found, inspect their parent relationships to identify the correct sequence.

Display a commit and its metadata:

```bash
git cat-file -p <commit-hash>
```

Example output:

```text
tree 1234567890abcdef...
parent abcdef1234567890...
author Developer <developer@example.com> 1730000000 +0600
committer Developer <developer@example.com> 1730000000 +0600

Implement authentication
```

The `parent` field identifies the previous commit in the history.

Inspect the commit graph where possible:

```bash
git log --all --reflog --oneline --graph --decorate
```

If the commit is unreachable from all current references, inspect individual commits with `git cat-file` and `git show`.

# 🗁 Step 9: Restore the Recovered Commit to the Intended Branch

After identifying and verifying the correct commit, choose the restoration method based on the desired result.

**Option A: Restore the branch to the recovered commit**

Use this when the recovered commit represents the intended complete branch state.

```bash
git switch main
git reset --hard <commit-hash>
```

This moves the current branch to the selected commit and updates the working directory.

**Option B: Apply only the recovered commit**

Use cherry-pick when the changes should be added to the current branch without replacing its history.

```bash
git switch main
git cherry-pick <commit-hash>
```

**Option C: Keep the recovered work on a separate branch**

Use this when you want to inspect, compare, or test the recovered work before integrating it.

```bash
git switch -c recovery/lost-work <commit-hash>
```

Choose the method that preserves the intended project history and avoids overwriting unrelated work.

# 🗁 Step 10: Verify the Recovery

Inspect the repository:

```bash
git status
```

Inspect all visible references:

```bash
git branch -avv
```

Inspect the commit graph:

```bash
git log --oneline --graph --decorate --all
```

Inspect the recovered commit:

```bash
git show --stat <commit-hash>
```

Compare the recovered branch with the intended target branch:

```bash
git log --oneline main..recovery/lost-commit
```

Review file differences:

```bash
git diff main..recovery/lost-commit
```

Confirm that:

* The expected commit is accessible.
* The recovered files contain the expected changes.
* The branch points to the intended commit.
* No unrelated commits were introduced.
* The working directory is in the expected state.

# 🗁 Advanced Recovery: Search All Reflog-Reachable History

Git can search commits referenced by all reflogs:

```bash
git log --all --reflog --oneline --decorate
```

To inspect the reflog for all references:

```bash
git reflog show --all
```

This can be particularly useful when the commit was associated with another local branch or a previous `HEAD` position.

Remember that reflogs are local to a repository. A commit may still be recoverable from another developer's clone even if it is no longer available in your local reflog.

# 🗁 Recover from Another Clone or Backup

If the required commit cannot be found locally, check other repository copies.

A developer who previously fetched or checked out the commit may still have it in their repository.

Inspect their branches and history:

```bash
git branch -avv
git log --all --oneline --graph --decorate
```

If they can identify the commit, they can provide its hash or create a recovery branch and push it to a shared remote.

A repository bundle can also preserve Git history and references:

```bash
git bundle create repository-backup.bundle --all
```

Verify the bundle:

```bash
git bundle verify repository-backup.bundle
```

Clone from the bundle:

```bash
git clone repository-backup.bundle recovered-repository
```

A bundle includes the references and objects selected for the bundle. It does not automatically preserve every unreachable object in the original repository.

# 🗁 Understand Reflog Expiration and Object Pruning

Reflog entries are not permanent. Git applies expiration policies to reflogs and performs object maintenance.

Inspect relevant configuration:

```bash
git config --show-origin --get gc.reflogExpire
git config --show-origin --get gc.reflogExpireUnreachable
git config --show-origin --get gc.pruneExpire
```

An unset value means Git uses its applicable defaults.

Inspect repository maintenance information:

```bash
git count-objects -v
```

Once an unreachable object is pruned, ordinary local recovery may no longer be possible.

For this reason, recover important commits as soon as possible and create a branch or another durable reference after locating them.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Commit is missing from `git log` | No active branch points to it | Inspect the reflog |
| Reflog does not contain the commit | Entry expired or another reference was involved | Inspect all reflogs and other clones |
| `git fsck` finds no candidate commit | Required object may have been pruned | Check remote repositories and backups |
| Recovered branch has unexpected history | Incorrect commit hash was selected | Inspect parent relationships and commit contents |
| Cherry-pick produces conflicts | Changes overlap with current branch | Resolve conflicts and continue or abort |
| Reset removes current changes | `--hard` replaced the working tree | Preserve uncommitted work before resetting |
| Recovered commit has a different hash | Commit was rewritten | Compare file changes and parent history |
| Remote does not contain the commit | Commit was never pushed or remote history changed | Recover from another clone or backup |

# 🗁 Best Practices

* Avoid using `git reset --hard` without understanding its effect.
* Inspect the reflog immediately after accidental history changes.
* Create a recovery branch as soon as a lost commit is identified.
* Verify commit contents before restoring them.
* Prefer cherry-pick when only selected commits need to be recovered.
* Preserve uncommitted work before running recovery commands.
* Keep important branches pushed to a remote repository.
* Create repository bundles for critical projects.
* Coordinate with collaborators before replacing shared branch history.
* Do not rely on reflog entries as permanent backups.
* Avoid unnecessary Git garbage collection while investigating lost objects.

# 🗁 Useful Commands Reference

| Command | Purpose |
|---|---|
| `git status` | Inspect working directory and staging state |
| `git reflog` | Inspect recent local reference movements |
| `git reflog show --all` | Inspect reflogs for all references |
| `git log --all --reflog --oneline` | Search commit history including reflog references |
| `git show <commit>` | Inspect a commit and its changes |
| `git branch <name> <commit>` | Create a recovery branch |
| `git switch -c <name> <commit>` | Create and switch to a recovery branch |
| `git cherry-pick <commit>` | Apply a commit to the current branch |
| `git fsck --full --no-reflogs --unreachable` | Find unreachable objects |
| `git cat-file -p <commit>` | Inspect a Git object |
| `git bundle create <file> --all` | Create a repository bundle |
| `git bundle verify <file>` | Verify a repository bundle |
| `git count-objects -v` | Inspect Git object storage information |

# 🗁 Recovery Workflow

The following workflow summarizes the recommended recovery process.

```mermaid
flowchart TD
    A["Lost Commit Detected"] --> B["Inspect Repository State"]
    B --> C["Search Git Reflog"]
    C --> D{"Commit Found?"}
    D -->|Yes| E["Inspect Commit Contents"]
    D -->|No| F["Search Unreachable Objects"]
    F --> G{"Commit Found?"}
    G -->|Yes| E
    G -->|No| H["Check Other Clones and Backups"]
    H --> I{"Commit Available?"}
    I -->|No| J["Recovery May Not Be Possible"]
    I -->|Yes| E
    E --> K["Create Recovery Branch"]
    K --> L{"Restore Strategy"}
    L -->|Entire Branch| M["Restore Branch Reference"]
    L -->|Selected Changes| N["Cherry-Pick Commit"]
    L -->|Separate Recovery| O["Keep Recovery Branch"]
    M --> P["Verify History and Files"]
    N --> P
    O --> P
    P --> Q["Recovery Complete"]
```

# 🗁 Completion Checklist

* [ ] Inspect the current repository state.
* [ ] Identify why the commit became unreachable.
* [ ] Inspect the reflog.
* [ ] Search all reflogs if necessary.
* [ ] Identify and inspect the correct commit.
* [ ] Create a recovery branch.
* [ ] Restore the commit using the appropriate method.
* [ ] Resolve any cherry-pick conflicts if necessary.
* [ ] Verify commit history and file contents.
* [ ] Preserve the recovered work with a durable reference.
* [ ] Check remote repositories and backups if local recovery fails.

# 🗁 Final Notes

A commit that disappears from the current branch history is not necessarily deleted from the Git repository.

The reflog is usually the first recovery mechanism to investigate. If the commit cannot be located there, `git fsck` can help identify unreachable objects. Other clones, repository bundles, and backups provide additional recovery possibilities.

The safest approach is to locate the commit, inspect its contents, create a recovery branch, and only then decide whether to restore the original branch or cherry-pick selected changes.
