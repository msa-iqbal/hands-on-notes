# Git Deleted Branch

A deleted Git branch is a branch reference that has been removed from a repository.

Branches are lightweight references to commits. Deleting a branch removes its reference, not necessarily the commits associated with it.

A branch may be deleted accidentally when:

* Running `git branch -d` or `git branch -D` on the wrong branch.
* Deleting a remote branch through the command line.
* Removing a branch through a Git hosting platform.
* Running an automated cleanup script.
* Merging and deleting a feature branch before verifying its changes.
* Deleting a branch that contains commits not merged into another branch.

In many cases, a deleted branch can be recovered using Git's reflog, commit history, or another local clone.

# 🗁 Understand Git Branch References

A branch is a movable reference pointing to a commit.

Consider this repository history:

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
```

The `feature/login` branch points to commit `D`, while `main` points to commit `E`.

Deleting `feature/login` removes its branch reference. Commits `C` and `D` may remain in the repository even though the branch name no longer exists.

# 🗁 Identify the Deleted Branch

Before attempting recovery, inspect the repository.

# 🗁 List Local Branches

```bash
git branch
```

This displays local branches that currently exist.

# 🗁 List Remote Branches

```bash
git branch -r
```

This displays remote-tracking branch references.

# 🗁 List All Branches

```bash
git branch -a
```

This displays local branches and remote-tracking references.

# 🗁 Inspect Recent Commit History

```bash
git log --oneline --decorate --graph --all
```

This helps identify commits that remain reachable through existing references.

# 🗁 Inspect the Reflog

```bash
git reflog
```

The reflog records recent changes to references, including branch checkouts, commits, resets, and other reference movements.

To inspect the HEAD reflog:

```bash
git reflog show HEAD
```

To inspect a specific branch's reflog, if its reference still exists:

```bash
git reflog show feature/login
```

A deleted branch's own reflog may no longer be available, so the HEAD reflog is often the most useful starting point.

# 🗁 Recover a Deleted Branch Using Reflog

This is one of the most reliable recovery methods when the branch was recently deleted.

# 🗁 Step 1: Inspect Reflog Entries

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: checkout: moving from feature/login to main
f4e5d6a HEAD@{1}: commit: Add login validation
b7c8d9e HEAD@{2}: commit: Add authentication middleware
c3d4e5f HEAD@{3}: checkout: moving from main to feature/login
```

The entries indicate that `feature/login` previously pointed to commit `f4e5d6a`.

# 🗁 Step 2: Identify the Last Commit

Inspect the suspected commit:

```bash
git show --stat f4e5d6a
```

Review its full changes:

```bash
git show f4e5d6a
```

Verify that the commit belongs to the deleted branch.

# 🗁 Step 3: Recreate the Branch

```bash
git branch feature/login f4e5d6a
```

This recreates the branch name and points it to the identified commit.

# 🗁 Step 4: Switch to the Recovered Branch

```bash
git switch feature/login
```

# 🗁 Step 5: Verify Recovery

```bash
git status
git branch -vv
git log --oneline --decorate -10
```

Confirm that the branch points to the expected commit and contains the required history.

# 🗁 Recover a Deleted Branch Using a Known Commit Hash

If you already know the commit hash, you can recreate the branch directly.

```bash
git branch feature/login <commit-hash>
```

Switch to it:

```bash
git switch feature/login
```

For example:

```bash
git branch feature/login f4e5d6a
git switch feature/login
```

This method is useful when the commit hash was recorded in a log, terminal history, issue, or another developer's notes.

# 🗁 Recover a Deleted Branch Using a Remote-Tracking Branch

A branch deleted locally may still exist on the remote repository.

Inspect remote branches:

```bash
git branch -r
```

If the remote branch exists:

```bash
git switch --track origin/feature/login
```

Alternatively, create the local branch explicitly:

```bash
git branch feature/login origin/feature/login
```

Then switch to it:

```bash
git switch feature/login
```

If the remote-tracking information is outdated, fetch from the remote first:

```bash
git fetch origin
```

Then inspect the available branches:

```bash
git branch -r
```

# 🗁 Recover a Deleted Remote Branch

Deleting a remote branch removes its reference from the remote repository. A local clone may still contain the branch's commits.

First, inspect local branches and history:

```bash
git branch -a
git log --all --oneline --decorate --graph
```

If the required commit is available, recreate a local branch:

```bash
git branch feature/login <commit-hash>
```

Push it to the remote:

```bash
git push -u origin feature/login
```

This creates the remote branch again and establishes upstream tracking.

If the commit is not available locally, check other developers' clones, repository backups, or hosting-provider recovery facilities.

# 🗁 Recover a Branch After Accidental Deletion with Git Branch -D

The `-D` option force-deletes a branch, including one that Git considers unmerged.

Example:

```bash
git branch -D feature/login
```

If this was accidental, inspect the reflog:

```bash
git reflog
```

Find the latest commit belonging to the deleted branch and recreate it:

```bash
git branch feature/login <commit-hash>
```

The force-delete operation does not immediately erase the underlying commit objects.

# 🗁 Recover a Branch After Merge and Deletion

Git workflows commonly delete feature branches after merging them.

For example:

```bash
git switch main
git merge feature/login
git branch -d feature/login
```

If the branch was deleted after a successful merge, its changes should already be part of the target branch.

To recreate the branch at the merged commit:

```bash
git branch feature/login <merged-commit-hash>
```

However, this does not necessarily restore the original branch's previous position or unmerged history.

If the original branch contained additional commits that were not merged, locate those commits through the reflog or another clone.

# 🗁 Recover a Branch After Remote Cleanup

Remote cleanup can remove stale remote-tracking references.

For example:

```bash
git fetch --prune
```

This removes local remote-tracking references for branches that no longer exist on the remote.

It does not automatically delete corresponding local branches.

If the branch reference was removed locally, inspect the reflog and commit history before attempting recovery.

Do not assume a missing remote-tracking reference means that the commit objects have been deleted.

# 🗁 Recover a Deleted Branch Using Git FSCK

If the reflog does not contain the required commit, inspect unreachable Git objects.

Run:

```bash
git fsck --full
```

To focus on unreachable objects without considering reflogs:

```bash
git fsck --full --no-reflogs --unreachable
```

Example output:

```text
unreachable commit 8a7b6c5d4e3f...
dangling commit 4f3e2d1c0b9a...
```

Inspect a candidate commit:

```bash
git show --stat 4f3e2d1c0b9a
```

Review its metadata:

```bash
git show -s --format=fuller 4f3e2d1c0b9a
```

If it belongs to the deleted branch, recreate the branch:

```bash
git branch feature/login 4f3e2d1c0b9a
```

Verify its history:

```bash
git log --oneline --decorate feature/login
```

A dangling commit is not necessarily the branch tip. Inspect its parent relationships and surrounding history before selecting it.

# 🗁 Recover a Deleted Branch from Another Developer's Clone

Another developer may still have the deleted branch or its commits in their local repository.

Ask them to inspect:

```bash
git branch -a
git log --all --oneline --decorate --graph
```

If the branch exists, they can push it again:

```bash
git push origin feature/login
```

If the branch reference is missing but its commit is available:

```bash
git branch feature/login <commit-hash>
git push -u origin feature/login
```

You can then retrieve it:

```bash
git fetch origin
git switch --track origin/feature/login
```

This approach is particularly useful when a remote branch was deleted but other developers have not yet pruned their references or still retain the underlying commit.

# 🗁 Understand Git Reflog Expiration

Reflog entries are not permanent.

Git applies expiration policies to reflog entries and unreachable objects. Once the relevant entries expire and unreachable objects are pruned, recovery may become impossible unless another clone or backup contains the data.

Inspect repository object statistics:

```bash
git count-objects -v
```

Inspect repository configuration:

```bash
git config --get gc.reflogExpire
git config --get gc.reflogExpireUnreachable
git config --get gc.pruneExpire
```

A configuration query may return no value when the setting is not explicitly configured. Git then uses its applicable defaults.

Avoid aggressive garbage collection during recovery:

```bash
git gc --prune=now
```

This can remove unreachable objects that might otherwise be recoverable.

# 🗁 Recover Multiple Commits from a Deleted Branch

A deleted branch may contain several commits that are not present in the target branch.

Suppose the history is:

```text
A --- B --- C --- D
              \
               E --- F
                    ^
                    deleted feature branch
```

If `F` is the latest commit on the deleted branch, recreating the branch at `F` restores the reachable history leading to it:

```bash
git branch feature/recovered F
```

If the branch contains a more complex history, inspect the parent relationships:

```bash
git show -s --format=%P <commit-hash>
```

Review the commit graph:

```bash
git log --oneline --graph --decorate --all
```

Make sure the selected commit represents the intended branch history.

# 🗁 Common Mistakes

Avoid these mistakes during deleted-branch recovery:

* Assuming deleting a branch permanently deletes its commits.
* Recreating the branch at the wrong commit.
* Using the latest HEAD reflog entry without checking its meaning.
* Confusing local branches with remote-tracking branches.
* Running aggressive garbage collection before recovery.
* Assuming `git fetch` can restore a branch that no longer exists on the remote.
* Deleting other references before preserving the recovered commit.
* Pushing an incorrect recovery branch to a shared repository.
* Assuming a merged branch must be recreated at the current target branch tip.
* Ignoring other developer clones and repository backups.
* Forgetting to verify the recovered branch's upstream configuration.

# 🗁 Best Practices

* Use descriptive branch names.
* Push important feature branches regularly.
* Avoid deleting branches until their changes have been verified.
* Confirm the branch name before running deletion commands.
* Prefer `git branch -d` over `git branch -D` when possible.
* Review the reflog immediately after accidental deletion.
* Create a recovery branch as soon as the correct commit is found.
* Keep important local and remote references synchronized.
* Coordinate remote branch deletion with the team.
* Maintain backups for critical repositories.
* Avoid aggressive pruning while investigating lost references.
* Verify the recovered branch before resuming development.

# 🗁 Verification Checklist

After recovering a deleted branch, verify:

* [ ] The deleted branch name is correct.
* [ ] The intended branch-tip commit has been identified.
* [ ] The commit metadata and changes have been inspected.
* [ ] The branch has been recreated successfully.
* [ ] The expected commit history is present.
* [ ] No required commits are missing.
* [ ] The working tree is in the expected state.
* [ ] The branch's upstream configuration is correct, if applicable.
* [ ] The branch is pushed to the remote when required.
* [ ] The recovered code passes relevant tests.
* [ ] Team members are informed if a shared remote branch was restored.

# 🗁 Summary

Deleting a Git branch removes its reference, not necessarily the commits it pointed to.

A practical recovery sequence is:

1. Inspect local and remote branches.
2. Review the Git reflog.
3. Identify the last commit of the deleted branch.
4. Inspect the commit and its history.
5. Recreate the branch using `git branch`.
6. Check remote branches and other clones if necessary.
7. Use `git fsck` when the reflog is insufficient.
8. Verify the recovered branch and preserve it with a remote push when appropriate.

The key recovery technique is to locate the branch's last known commit and create a new reference pointing to it. Acting before unreachable objects are pruned gives you the best chance of successful recovery.
