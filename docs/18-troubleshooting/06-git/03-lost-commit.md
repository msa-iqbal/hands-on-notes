# Git Lost Commit

A lost commit is a Git commit that is no longer easily accessible through the current branch history or another visible reference.

A commit may appear to be lost after:

* Accidentally resetting a branch.
* Deleting a branch containing unmerged commits.
* Rebasing or rewriting commit history.
* Amending an existing commit.
* Force-pushing incorrect history.
* Checking out another branch after committing in detached HEAD state.
* Accidentally moving a branch reference.
* Removing a commit through an interactive rebase.

In many cases, the commit object still exists in the local Git object database. Git's reflog, dangling-object inspection, and commit recovery techniques can help locate and restore it.

A lost commit is not necessarily deleted immediately. Git generally retains unreachable objects until garbage collection prunes them.

# 🗁 Understand Git Commit References

Git stores commits as objects. Branches and tags are references that point to commits.

A simplified history:

```text
A --- B --- C --- D
              ^
              main
```

Suppose the branch is accidentally reset to commit `B`:

```text
A --- B
       ^
       main

C --- D
```

Commits `C` and `D` are no longer reachable from `main`.

However, they may still exist in the object database and be recoverable.

# 🗁 How a Commit Becomes Lost

```mermaid
flowchart TD
    A["Commit Created"] --> B["Commit Referenced by Branch"]
    B --> C{"Branch or Reference Changed?"}
    C -->|No| D["Commit Remains Reachable"]
    C -->|Yes| E["Commit May Become Unreachable"]
    E --> F["Inspect Reflog"]
    F --> G{"Commit Found?"}
    G -->|Yes| H["Create Recovery Branch"]
    G -->|No| I["Inspect Dangling Objects"]
    I --> J{"Commit Object Found?"}
    J -->|Yes| H
    J -->|No| K["Check Backups or Other Clones"]
    H --> L["Verify Recovered History"]
```

# 🗁 Identify a Lost Commit

Before attempting recovery, inspect the repository and determine what happened.

### 🖆 Check Repository Status

```bash
git status
```

### 🖆 Inspect Recent Commit History

```bash
git log --oneline --decorate --graph -20
```

### 🖆 Inspect All Branches

```bash
git branch -a
```

### 🖆 Inspect Recent Reference Changes

```bash
git reflog
```

### 🖆 Inspect HEAD History

```bash
git reflog show HEAD
```

These commands help identify branch movements, resets, checkouts, rebases, and commits that are no longer visible in the current branch history.

# 🗁 Recover a Lost Commit Using Reflog

The reflog is usually the first recovery mechanism to try.

It records recent changes to references, including:

* Commits.
* Branch checkouts.
* Resets.
* Rebases.
* Amendments.
* Other reference updates.

### 🖆 Step 1: Display Reflog Entries

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~2
f4e5d6a HEAD@{1}: commit: Add authentication middleware
b7c8d9e HEAD@{2}: commit: Add login validation
c3d4e5f HEAD@{3}: checkout: moving from feature/login to main
```

In this example, commits `f4e5d6a` and `b7c8d9e` may no longer appear in the current branch history.

### 🖆 Step 2: Identify the Required Commit

Inspect the commit:

```bash
git show --stat f4e5d6a
```

Review its full changes:

```bash
git show f4e5d6a
```

Verify that it is the commit you want to recover.

### 🖆 Step 3: Create a Recovery Branch

```bash
git branch recovery-branch f4e5d6a
```

This creates a branch pointing to the recovered commit.

### 🖆 Step 4: Switch to the Recovery Branch

```bash
git switch recovery-branch
```

### 🖆 Step 5: Verify Recovery

```bash
git log --oneline --decorate -5
git status
```

The recovered commit should now be reachable through `recovery-branch`.

# 🗁 Recover a Commit Using HEAD Reflog References

Git allows you to reference reflog entries directly.

For example:

```bash
git show HEAD@{1}
```

Create a branch from a reflog entry:

```bash
git branch recovery-branch HEAD@{1}
```

Switch to it:

```bash
git switch recovery-branch
```

Reflog positions change as new operations occur. Identify and verify the intended entry before using its relative position.

For more precise recovery, use the full commit hash shown in the reflog.

# 🗁 Recover a Lost Commit After Git Reset

A hard reset moves the current branch reference and updates the working tree and index.

Example:

```bash
git reset --hard HEAD~2
```

This moves the current branch two commits backward and discards tracked working-tree and index changes that are no longer present at the target commit.

If the previous commits are no longer visible, inspect the reflog:

```bash
git reflog
```

Find the commit that was the branch tip before the reset.

Example:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~2
f4e5d6a HEAD@{1}: commit: Add authentication middleware
```

Recover it:

```bash
git branch recovery-branch f4e5d6a
```

Alternatively, if you intend to move the current branch back to that commit:

```bash
git reset --hard f4e5d6a
```

The second command changes the current branch and working tree. Use it only after confirming that the target is correct and that any current work is preserved.

# 🗁 Recover a Commit After Accidental Amend

An amended commit replaces the previous commit with a new commit object.

Example:

```bash
git commit --amend
```

If the original commit is needed, inspect the reflog:

```bash
git reflog
```

Find the previous commit before the amend operation.

Inspect it:

```bash
git show <old-commit-hash>
```

Create a recovery branch:

```bash
git branch recovery-amended-commit <old-commit-hash>
```

This preserves the original commit independently of the amended branch history.

# 🗁 Recover a Commit After Interactive Rebase

An interactive rebase can rewrite commit history.

Example:

```bash
git rebase -i HEAD~4
```

During the operation, commits may be reordered, squashed, edited, or dropped.

If a required commit disappears from the branch history, inspect the reflog:

```bash
git reflog
```

Look for entries associated with the rebase and identify the previous commit.

Inspect it:

```bash
git show <commit-hash>
```

Create a recovery branch:

```bash
git branch recovery-rebase <commit-hash>
```

If the rebase is still in progress and you want to cancel it, use:

```bash
git rebase --abort
```

This attempts to restore the pre-rebase state. It is different from recovering a commit after a completed rebase.

# 🗁 Recover a Commit Using Dangling Objects

If the reflog does not contain the required commit, inspect unreachable objects.

Git can report objects that are no longer reachable from current references.

### 🖆 Step 1: Run Git Object Inspection

```bash
git fsck --full
```

### 🖆 Step 2: Find Dangling Commits

```bash
git fsck --full --no-reflogs --unreachable
```

Possible output:

```text
unreachable commit 8a7b6c5d4e3f...
dangling commit 4f3e2d1c0b9a...
```

A dangling commit is not referenced by another object or reference in the relevant traversal.

An unreachable commit may still be referenced by another unreachable object.

### 🖆 Step 3: Inspect the Candidate Commit

```bash
git show --stat 4f3e2d1c0b9a
```

Inspect the complete commit:

```bash
git show 4f3e2d1c0b9a
```

Check its metadata:

```bash
git show -s --format=fuller 4f3e2d1c0b9a
```

### 🖆 Step 4: Create a Recovery Branch

```bash
git branch recovery-dangling 4f3e2d1c0b9a
```

### 🖆 Step 5: Verify the Recovered Commit

```bash
git log --oneline --decorate recovery-dangling
```

Do not assume every dangling commit is the missing commit. Git may report objects created by temporary operations, abandoned work, or previous maintenance.

# 🗁 Recover Multiple Lost Commits

If multiple consecutive commits were lost, identify the oldest required commit and inspect its descendants.

Example history:

```text
A --- B --- C --- D
              ^
              lost branch tip
```

If `D` is the latest required commit, creating a branch at `D` restores the entire reachable history leading to it.

```bash
git branch recovery-branch D
```

Inspect the recovered history:

```bash
git log --oneline --decorate recovery-branch
```

If commits are not connected in a single linear sequence, inspect their parent relationships before deciding how to restore them.

For a commit's parent information:

```bash
git show -s --format=%P <commit-hash>
```

# 🗁 Recover a Commit from Another Clone

A lost commit may still exist in another developer's local repository.

Ask the developer to inspect their repository:

```bash
git log --all --oneline --decorate
```

If the commit is available, they can create a branch:

```bash
git branch recovery-branch <commit-hash>
```

They can then push that branch:

```bash
git push origin recovery-branch
```

You can retrieve it:

```bash
git fetch origin
git switch --track origin/recovery-branch
```

This method is useful when the commit is no longer available in the local repository but another clone still contains it.

# 🗁 Recover a Commit from a Remote Repository

If the commit was previously pushed, inspect remote branches and tags.

```bash
git fetch --all --prune
git branch -a
git tag --list
```

Search the available commit history:

```bash
git log --all --oneline --decorate --graph
```

If the commit is available through a remote reference, create a local recovery branch:

```bash
git branch recovery-branch <commit-hash>
```

If the remote branch itself was deleted, another clone or repository backup may still contain the commit.

Fetching cannot retrieve a commit that no longer exists on the remote server or is not reachable through an advertised reference.

# 🗁 Understand Git Garbage Collection

Git periodically performs maintenance and garbage collection.

Unreachable objects may remain available for some time, but they can eventually be pruned.

Inspect repository maintenance:

```bash
git count-objects -v
```

Run object integrity checks:

```bash
git fsck --full
```

Git's maintenance and garbage-collection behavior depends on repository configuration, object age, and maintenance operations.

Avoid running aggressive pruning or cleanup commands while investigating a lost commit.

In particular, do not run the following during recovery without a clear reason:

```bash
git gc --prune=now
```

This can remove unreachable objects that might otherwise have been recoverable.

# 🗁 Recover a Commit After Force Push

A force push can replace the remote branch history.

Example:

```bash
git push --force origin main
```

If the previous remote commits are no longer referenced by the remote branch, recovery may still be possible from:

* Another developer's local clone.
* A local reflog.
* A remote backup.
* Repository hosting provider recovery facilities.
* A previously created branch or tag.

Inspect your local reflog:

```bash
git reflog
```

If the previous commit is available, preserve it locally:

```bash
git branch recovery-remote-history <commit-hash>
```

Before restoring remote history, coordinate with repository maintainers and other developers. Rewriting a shared branch can overwrite work that others have pushed.

# 🗁 Understand Commit Recovery Limitations

Not every missing commit can be recovered.

Recovery may fail when:

* The commit object has been pruned by garbage collection.
* No clone or backup contains the commit.
* The commit was never successfully created.
* The object database is damaged.
* The commit hash is incorrect.
* Required repository data is missing.

A Git commit is recoverable only if the necessary commit object and its required tree and blob objects remain available.

# 🗁 Common Mistakes

Avoid these mistakes when recovering lost commits:

* Running `git gc --prune=now` before recovery.
* Using `git reset --hard` without checking the target.
* Assuming a missing commit has been permanently deleted.
* Creating a recovery branch at the wrong commit.
* Confusing the reflog entry position with a permanent commit identifier.
* Assuming `git fsck` output contains only useful commits.
* Deleting recovery branches before verifying their contents.
* Force-pushing recovered history without coordination.
* Ignoring other local clones that may contain the missing commit.
* Repeatedly rewriting history before preserving recoverable references.
* Assuming reflog entries are permanent.
* Treating a successful branch creation as proof that the correct commit was recovered.

# 🗁 Best Practices

* Create meaningful commits regularly.
* Push important work to a remote repository.
* Use descriptive branch names.
* Avoid unnecessary history rewriting.
* Review the target before using `git reset`.
* Inspect reflog after accidental branch movement.
* Create recovery branches before experimenting with recovered commits.
* Preserve important commits with tags when appropriate.
* Coordinate before force-pushing shared branches.
* Maintain repository backups for critical projects.
* Avoid aggressive garbage collection during recovery.
* Verify recovered code and commit history before continuing development.

# 🗁 Verification Checklist

After recovering a lost commit, verify:

* [ ] The missing commit has been identified.
* [ ] Its commit message and metadata are correct.
* [ ] Its parent history is understood.
* [ ] The required files and changes are present.
* [ ] A recovery branch or another durable reference exists.
* [ ] The recovered commit is reachable.
* [ ] The commit history is correct.
* [ ] No unrelated changes were overwritten.
* [ ] Required tests pass.
* [ ] The recovery branch is pushed if remote preservation is required.
* [ ] Repository maintainers are informed if shared history was affected.

# 🗁 Summary

A lost commit is often a commit that has become unreachable from the current branch history rather than a commit that has already been permanently deleted.

A reliable recovery process is:

1. Inspect the current repository state.
2. Review the commit history.
3. Check the reflog.
4. Identify and inspect the missing commit.
5. Create a recovery branch.
6. Use `git fsck` if the reflog is insufficient.
7. Check other clones and backups when necessary.
8. Verify the recovered history and application changes.

The most important recovery principle is to preserve a commit with a branch or tag as soon as it is located. This gives the commit a durable reference and reduces the risk of losing access to it during subsequent Git operations.
