# Recover Deleted Git Branch

Deleting a Git branch removes its reference from the repository. However, the commits previously referenced by that branch are not necessarily deleted immediately.

Git maintains a reference log called the reflog, which records updates to local references such as `HEAD` and branch pointers. By inspecting the reflog or locating an existing commit, you can often recover a deleted branch without losing its work.

This recipe explains how to recover deleted local branches, investigate remote branch deletion, and verify the restored branch.

# 🗁 Objectives

* Understand what happens when a Git branch is deleted.
* Recover a deleted branch using the reflog.
* Identify the last commit associated with a deleted branch.
* Restore a branch using a known commit hash.
* Recover work when the branch has already been deleted remotely.
* Verify the recovered branch and its commit history.
* Understand recovery limitations and prevention strategies.

# 🗁 Prerequisites

You should have:

* Git installed and configured.
* Access to the repository where the branch was deleted.
* Basic knowledge of branches and commits.
* A terminal opened inside the Git repository.

Verify the repository:

```bash
git status
git branch -avv
```

# 🗁 Understand What Happens When a Branch Is Deleted

A Git branch is a movable reference pointing to a commit.

For example:

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"]
    B --> C["Commit C"]
    C --> D["Commit D"]
    C --> E["Commit E"]
    D --> F["main"]
    E --> G["feature-login"]
```

Suppose the `feature-login` branch points to Commit E. When you delete that branch, Git removes the branch reference.

```mermaid
flowchart TD
    A["Commit A"] --> B["Commit B"]
    B --> C["Commit C"]
    C --> D["Commit D"]
    C --> E["Commit E"]
    D --> F["main"]
    E -. "No branch reference" .-> G["Potentially unreachable commit"]
```

The commit may remain available in the repository even though the branch name no longer exists.

Git's reflog can help identify the previous commit reference.

# 🗁 Step 1: Check Whether the Branch Still Exists

List local branches:

```bash
git branch
```

List local and remote-tracking branches:

```bash
git branch -a
```

Check a specific branch:

```bash
git branch --list feature-login
```

If the branch still exists locally, switch to it:

```bash
git switch feature-login
```

If it is absent, continue with the recovery procedure.

# 🗁 Step 2: Inspect the Reflog

Display the recent reference history:

```bash
git reflog
```

Example output:

```text
a1b2c3d HEAD@{0}: checkout: moving from main to feature-login
e4f5g6h HEAD@{1}: commit: Add login validation
i7j8k9l HEAD@{2}: commit: Create login form
m1n2o3p HEAD@{3}: checkout: moving from feature-login to main
```

The commit associated with the deleted branch may appear in the reflog.

You can also inspect the reflog for a particular branch:

```bash
git reflog show feature-login
```

If the branch reference no longer exists, this command may not return the history you need. In that case, inspect the general `HEAD` reflog.

# 🗁 Step 3: Identify the Last Commit

Look for the commit that represented the latest state of the deleted branch.

Inspect a candidate commit:

```bash
git show e4f5g6h
```

Display its summary:

```bash
git show --stat e4f5g6h
```

Inspect the commit graph:

```bash
git log --oneline --graph --decorate --all
```

If you need to search beyond the currently referenced branches, inspect all reflog entries:

```bash
git log --all --reflog --oneline --decorate
```

Confirm that the candidate commit contains the expected changes before restoring the branch.

# 🗁 Step 4: Recreate the Deleted Branch

Once you identify the correct commit, create a new branch pointing to it:

```bash
git branch feature-login e4f5g6h
```

Alternatively, create the branch and switch to it:

```bash
git switch -c feature-login e4f5g6h
```

The new branch now points to the recovered commit.

# 🗁 Step 5: Verify the Recovered Branch

Confirm that the branch exists:

```bash
git branch
```

Switch to it if necessary:

```bash
git switch feature-login
```

Inspect the latest commit:

```bash
git log -1 --oneline
```

Inspect the branch history:

```bash
git log --oneline --graph --decorate feature-login
```

Check the working directory:

```bash
git status
```

Compare the recovered branch with the main branch:

```bash
git log --oneline main..feature-login
```

This displays commits reachable from `feature-login` that are not reachable from `main`.

# 🗁 Alternative: Recover Using a Known Commit Hash

If you already know the commit hash, you do not need to inspect the reflog.

Create a branch directly:

```bash
git branch feature-login <commit-hash>
```

Or create and switch to it:

```bash
git switch -c feature-login <commit-hash>
```

This is useful when the commit hash was recorded in a ticket, terminal history, build log, or another developer's notes.

# 🗁 Recover a Deleted Remote Branch

A remote branch and a local branch are separate references.

If a branch was deleted from the remote repository, a local clone may still contain:

* A local branch with the same name.
* A remote-tracking reference that has not yet been pruned.
* Commits that were previously fetched.
* Relevant reflog entries.

Inspect remote-tracking branches:

```bash
git branch -r
```

Inspect all branches:

```bash
git branch -avv
```

If the remote-tracking reference still exists and points to the correct commit, create a local recovery branch:

```bash
git switch -c feature-login origin/feature-login
```

If the remote-tracking reference is gone but you have identified the commit locally, recreate the branch from that commit:

```bash
git switch -c feature-login <commit-hash>
```

# 🗁 Push the Recovered Branch to the Remote

If the remote branch was deleted and you want to restore it, push the recovered local branch:

```bash
git push -u origin feature-login
```

This creates the remote branch and configures the local branch to track it.

Verify the remote branch:

```bash
git fetch origin
git branch -avv
```

You can also inspect the remote reference:

```bash
git ls-remote --heads origin feature-login
```

Only restore a remote branch after confirming that its previous deletion was accidental or that restoring it is appropriate for the project.

# 🗁 Recover a Branch After an Accidental Force Update

A branch may appear to have lost commits after an accidental reset or force push.

If the previous commit is still available in the local reflog, inspect it:

```bash
git reflog show main
```

Identify the commit that represented the previous branch state:

```bash
git show <previous-commit-hash>
```

Create a recovery branch before changing the existing branch:

```bash
git switch -c recovery-main <previous-commit-hash>
```

After verifying the recovered history, decide how to restore the intended branch state.

Do not immediately force-push the recovery branch over the remote branch. First inspect the current remote history and coordinate with collaborators.

# 🗁 Advanced Recovery: Search Unreachable Commits

If the reflog does not contain the required commit, Git may still have the commit object available.

Inspect unreachable objects:

```bash
git fsck --full --no-reflogs --unreachable
```

Look for output similar to:

```text
unreachable commit e4f5g6h...
```

Inspect a candidate:

```bash
git show e4f5g6h
```

If it contains the expected work, recreate the branch:

```bash
git switch -c feature-login e4f5g6h
```

You can also use:

```bash
git fsck --full --no-reflogs --lost-found
```

This can write dangling objects into `.git/lost-found/`, allowing further inspection.

Unreachable-object recovery is a fallback technique. It may not work if Git has already pruned the required objects.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Branch is missing from `git branch` | Local branch was deleted | Inspect the reflog |
| Reflog does not show the branch name | Branch-specific reflog is unavailable | Inspect `git reflog` and `git log --all --reflog` |
| Commit hash cannot be found | Commit is no longer available locally | Check another clone, remote, or backup |
| Remote branch is missing | Branch was deleted on the server | Recover locally and push if appropriate |
| Recovered branch contains unexpected changes | Incorrect commit was selected | Inspect commit details and recreate the branch from the correct commit |
| `git fsck` finds no useful commits | Objects may have been pruned | Check other clones, backups, and repository hosting history |
| Push is rejected | Remote history has changed or branch protection applies | Fetch, inspect, and coordinate before pushing |

# 🗁 Best Practices

* Avoid deleting branches until their work has been merged or backed up.
* Inspect the branch name carefully before running a delete command.
* Use `git branch -d` for branches that have been merged.
* Use `git branch -D` only when intentionally forcing deletion.
* Keep important work pushed to a remote repository.
* Create backup branches before destructive operations.
* Use descriptive branch names.
* Avoid relying exclusively on reflog for long-term recovery.
* Keep independent repository backups for important projects.
* Coordinate with collaborators before restoring deleted shared branches.

# 🗁 Useful Commands Reference

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git reflog` | Inspect local reference history |
| `git reflog show <branch>` | Inspect a branch's reflog |
| `git log --all --reflog --oneline` | Search commit history including reflog references |
| `git show <commit>` | Inspect a commit |
| `git branch <name> <commit>` | Create a branch at a specific commit |
| `git switch -c <name> <commit>` | Create and switch to a recovery branch |
| `git fsck --full --no-reflogs --unreachable` | Find unreachable Git objects |
| `git push -u origin <branch>` | Publish the recovered branch |
| `git ls-remote --heads origin <branch>` | Check whether a remote branch exists |

# 🗁 Completion Checklist

* [ ] Confirm that the branch is actually deleted.
* [ ] Inspect the general reflog.
* [ ] Identify the correct last commit.
* [ ] Inspect the candidate commit.
* [ ] Recreate the branch from the commit.
* [ ] Verify the branch history.
* [ ] Confirm the working directory state.
* [ ] Restore the remote branch if required.
* [ ] Verify the remote reference.

# 🗁 Final Notes

A deleted Git branch does not automatically mean its work has been permanently lost. The branch reference may be gone while the commits remain accessible through the reflog, other references, or Git object storage.

The most reliable recovery procedure is to identify the correct commit, inspect it, and create a new branch pointing to that commit.

For important repositories, maintain remote backups and coordinate recovery operations carefully to avoid overwriting other developers' work.
