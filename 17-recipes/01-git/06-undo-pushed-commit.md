# Undo a Pushed Git Commit

Undoing a pushed Git commit requires choosing the correct strategy based on whether the commit should remain in repository history, whether other developers have based work on it, and whether the changes should be preserved.

Git provides two primary approaches:

* **`git revert`** creates a new commit that reverses the changes introduced by an earlier commit. It preserves existing history and is generally the safest approach for shared branches.
* **`git reset`** moves a branch reference to an earlier commit. It rewrites the branch history and may require a force push to update the remote repository.

This recipe explains how to undo pushed commits safely, handle multiple commits and merge commits, recover from mistakes, and coordinate changes with collaborators.

# 🗁 Understand the Difference Between Revert and Reset

Suppose the repository history looks like this:

```text
A -- B -- C -- D
               ^
              HEAD
```

Commit `D` has already been pushed, but you want to undo its changes.

Using `git revert` creates a new commit:

```text
A -- B -- C -- D -- E
                    ^
                   HEAD

E reverses the changes introduced by D.
```

The original commit remains in history.

Using `git reset` moves the branch reference backward:

```text
A -- B -- C
          ^
         HEAD
```

The branch no longer points to `D`, although the commit object may remain recoverable through reflogs or other references until it becomes unreachable and is eventually pruned.

# 🗁 Choose the Appropriate Strategy

| Situation | Recommended approach |
|---|---|
| Undo a commit on a shared branch | `git revert` |
| Undo a pushed commit without rewriting history | `git revert` |
| Remove the latest local commit that has not been pushed | `git reset` |
| Remove a pushed commit from a branch where history rewriting is explicitly approved | `git reset` and coordinated force push |
| Undo several commits while preserving history | Revert a commit range |
| Undo a merge commit | `git revert -m` |
| Undo a commit but retain its changes for editing | Reset with an appropriate mode |

For shared branches such as `main` or `develop`, prefer `git revert` unless the team has explicitly agreed to rewrite history.

# 🗁 Inspect the Repository Before Undoing a Commit

Start by checking the working-tree state:

```bash
git status
```

Inspect recent commits:

```bash
git log --oneline --decorate -10
```

Display the commit graph:

```bash
git log --oneline --graph --decorate --all
```

Identify the current branch:

```bash
git branch --show-current
```

Inspect configured remotes:

```bash
git remote -v
```

Fetch the latest remote changes:

```bash
git fetch origin
```

Compare the current branch with its remote counterpart:

```bash
git log --oneline origin/main..HEAD
git log --oneline HEAD..origin/main
```

Replace `main` with the branch you are working on.

Before undoing a commit, identify:

* The commit hash to undo.
* The branch containing that commit.
* Whether the commit has been pushed.
* Whether other commits depend on it.
* Whether collaborators have pulled it.
* Whether the working directory contains uncommitted changes.

# 🗁 Method 1: Undo a Pushed Commit with git revert

`git revert` creates a new commit that applies the inverse of an earlier commit.

This is generally the safest method for undoing changes that have already been pushed to a shared repository.

Inspect the target commit:

```bash
git show <commit-hash>
```

Undo it:

```bash
git revert <commit-hash>
```

Git may open an editor to confirm the revert commit message.

The default message usually follows this pattern:

```text
Revert "Add user authentication"

This reverts commit <commit-hash>.
```

Save and close the editor.

Push the new commit:

```bash
git push origin main
```

The original commit remains in history, and the new revert commit reverses its changes.

# 🗁 Revert Without Opening an Editor

To use the default revert message automatically:

```bash
git revert --no-edit <commit-hash>
```

Then push:

```bash
git push origin main
```

# 🗁 Revert and Customize the Commit Message

Use `--edit` to open the editor:

```bash
git revert --edit <commit-hash>
```

Alternatively, create the revert commit without committing immediately:

```bash
git revert --no-commit <commit-hash>
```

Review the changes:

```bash
git diff --cached
```

Create a custom commit:

```bash
git commit -m "Revert authentication changes"
```

Push the result:

```bash
git push origin main
```

This approach is useful when the default revert message does not sufficiently explain why the change is being undone.

# 🗁 Method 2: Undo the Latest Pushed Commit

If the latest commit has already been pushed and you want to reverse it without rewriting history:

```bash
git revert HEAD
```

Push the revert commit:

```bash
git push origin main
```

The resulting history will contain both the original commit and its reversal.

This is the recommended approach when the branch is shared.

# 🗁 Method 3: Undo Multiple Pushed Commits

You can revert several commits while preserving the existing history.

First, inspect the commits:

```bash
git log --oneline
```

Suppose the latest three commits need to be undone.

Use:

```bash
git revert HEAD~3..HEAD
```

Git processes the selected commits in reverse chronological order so that the changes can be reversed in the appropriate sequence.

If conflicts occur, resolve them before continuing.

Alternatively, use a no-commit sequence:

```bash
git revert --no-commit HEAD~3..HEAD
```

Review the combined changes:

```bash
git diff --cached
```

Create one revert commit:

```bash
git commit -m "Revert recent feature changes"
```

Push the result:

```bash
git push origin main
```

This creates one commit that reverses the selected changes.

# 🗁 Understand Commit Range Selection

Git commit ranges can be confusing.

For example:

```bash
git log --oneline HEAD~3..HEAD
```

Displays commits reachable from `HEAD` but not from `HEAD~3`.

This normally selects the latest three commits, excluding the base commit `HEAD~3`.

To reverse those commits:

```bash
git revert HEAD~3..HEAD
```

Always inspect the range before executing the command:

```bash
git log --oneline HEAD~3..HEAD
```

This prevents accidentally reverting the wrong commits.

# 🗁 Method 4: Undo a Pushed Commit with git reset

`git reset` moves the current branch reference to another commit.

Unlike `git revert`, it does not create a new commit that reverses the changes.

This method rewrites the branch history and should only be used when rewriting the remote branch is acceptable.

Inspect the latest history:

```bash
git log --oneline -5
```

Move the branch back by one commit:

```bash
git reset --hard HEAD~1
```

Verify the new branch state:

```bash
git log --oneline -5
git status
```

The branch now points to the previous commit.

If the original commit was already pushed, update the remote branch using:

```bash
git push --force-with-lease origin main
```

**Important:** `git reset --hard` also discards tracked working-tree and index changes that differ from the selected commit. Preserve important work before using it.

# 🗁 Understand Git Reset Modes

Git provides three common reset modes.

| Mode | Branch reference | Staging area | Working directory |
|---|---|---|---|
| `--soft` | Updated | Preserved | Preserved |
| `--mixed` | Updated | Reset to target | Preserved where possible |
| `--hard` | Updated | Reset to target | Reset to target |

**Soft reset:**

```bash
git reset --soft HEAD~1
```

Moves the branch backward while keeping the undone commit's changes staged.

**Mixed reset:**

```bash
git reset --mixed HEAD~1
```

Moves the branch backward and unstages the changes while keeping them in the working directory.

**Hard reset:**

```bash
git reset --hard HEAD~1
```

Moves the branch backward and resets both the index and tracked working directory to the target commit.

Use reset modes according to whether you want to preserve the changes for further editing.

# 🗁 Method 5: Undo a Specific Commit Without Rewriting History

If the commit to undo is not the latest commit, use its hash with `git revert`.

For example:

```text
A -- B -- C -- D -- E
```

If commit `C` introduced a problem, run:

```bash
git revert <commit-C-hash>
```

Git creates a new commit after `E` that reverses the changes introduced by `C`.

The later commits remain in the history.

This is usually safer than resetting the branch to `B`, which would remove `C`, `D`, and `E` from the branch's visible history.

Be aware that later commits may depend on the changes introduced by `C`. Review the resulting diff and resolve any conflicts carefully.

# 🗁 Method 6: Revert a Merge Commit

A merge commit has multiple parents.

To revert a merge commit, Git needs to know which parent represents the mainline that should be retained.

Inspect the merge commit:

```bash
git show --summary <merge-commit-hash>
```

Display its parents:

```bash
git rev-list --parents -n 1 <merge-commit-hash>
```

For a typical merge into `main`, the first parent is the previous `main` history.

Revert the merge while keeping the first parent as the mainline:

```bash
git revert -m 1 <merge-commit-hash>
```

Push the resulting commit:

```bash
git push origin main
```

The `-m 1` option tells Git to treat the first parent as the mainline.

Do not assume the first parent is always correct. Inspect the merge commit and select the parent that represents the branch history you intend to retain.

# 🗁 Understand the Effect of Reverting a Merge

Reverting a merge commit does not simply erase the merge from history.

It creates a new commit that reverses the changes introduced by the merge relative to the selected mainline.

This has an important consequence: if you later merge the same branch again, Git may consider the original merge changes already integrated.

To reintroduce the changes, you may need to revert the revert commit or create a new merge strategy.

For example:

```bash
git revert <revert-commit-hash>
```

Afterward, review the changes before pushing.

# 🗁 Resolve Conflicts During Revert

A revert may produce conflicts when later commits modify the same files or depend on the changes being reversed.

Git reports the conflicting files.

Inspect the repository:

```bash
git status
```

Open each conflicting file and resolve the conflict markers.

A typical conflict looks like:

```text
<<<<<<< HEAD
Current branch content
=======
Content being applied by the revert
>>>>>>> parent of <commit-hash>
```

Edit the file to produce the intended final content and remove the conflict markers.

Stage the resolved files:

```bash
git add <file>
```

Continue the revert:

```bash
git revert --continue
```

If you decide not to complete the operation:

```bash
git revert --abort
```

Verify the final changes:

```bash
git diff HEAD~1 HEAD
git status
```

Run relevant tests before pushing.

# 🗁 Recover After an Incorrect Reset

If you reset the branch to the wrong commit, Git's reflog can help locate the previous branch state.

Inspect recent reference movements:

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
b2c3d4e HEAD@{1}: commit: Add payment endpoint
c3d4e5f HEAD@{2}: commit: Add payment validation
```

The previous branch position may be available as `HEAD@{1}`.

Create a recovery branch:

```bash
git branch recovery/before-reset HEAD@{1}
```

Inspect the recovered commit:

```bash
git log --oneline recovery/before-reset
```

If you have confirmed that it is the correct state and want to restore the current branch:

```bash
git reset --hard recovery/before-reset
```

The recovery branch provides a reference to the saved commit while you investigate.

# 🗁 Recover a Commit After a Force Push

If an incorrect force push removed a commit from the remote branch, first inspect local reflogs and other available references.

```bash
git reflog
```

Inspect the commit:

```bash
git show <recovered-commit-hash>
```

Create a recovery branch:

```bash
git branch recovery/lost-commit <recovered-commit-hash>
```

If the commit contains changes that should be applied to the current branch, you can cherry-pick it:

```bash
git switch main
git cherry-pick <recovered-commit-hash>
```

Push the recovered result:

```bash
git push origin main
```

Coordinate with collaborators before restoring commits to a shared branch.

If the commit is no longer available in your local repository, another collaborator's clone or a remote hosting reference may contain it.

# 🗁 Undo a Commit While Keeping Its Changes

Sometimes you want to undo a commit from branch history but keep its changes for further modification.

Use a soft reset:

```bash
git reset --soft HEAD~1
```

The changes remain staged.

If you want to keep the changes but unstage them:

```bash
git reset --mixed HEAD~1
```

This is useful when:

* A commit was created too early.
* The commit message is incorrect.
* Changes should be split into multiple commits.
* You want to modify the implementation before recommitting.

For a commit that has already been pushed, rewriting the remote branch still requires an agreed history update.

# 🗁 Safely Update the Remote Branch

After rewriting pushed history with reset, the local and remote branches may diverge.

A normal push may fail with a non-fast-forward error.

For an individual branch, use:

```bash
git push --force-with-lease origin main
```

`--force-with-lease` checks that the remote reference has not changed unexpectedly since your last known state.

Before force-pushing:

1. Fetch the latest remote state.
2. Inspect remote commits.
3. Confirm that no collaborator's work will be overwritten.
4. Coordinate with the team.
5. Confirm that branch protection rules allow the operation.

Avoid using plain `git push --force` when a safer alternative is available.

For shared branches, prefer reverting instead of rewriting history.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| `git revert` reports conflicts | Later changes overlap with the reverted changes | Resolve conflicts and run `git revert --continue` |
| Revert commit has an unexpected result | Later commits depend on the original change | Review the final diff and adjust the result |
| Push is rejected after reset | Remote branch still points to the original history | Coordinate and use `--force-with-lease` if rewriting is approved |
| Reverting a merge produces unexpected behavior | Incorrect mainline parent selected | Inspect merge parents and choose the correct `-m` value |
| A reverted feature appears again | The original branch was merged again or the revert was reversed | Review merge history and revert the appropriate commit |
| Changes disappear after hard reset | The working directory was reset to an earlier commit | Recover through reflog if the objects remain available |
| Revert operation is stuck | Conflicts have not been resolved | Inspect `git status`, resolve files, and continue or abort |
| Collaborator work disappears after force push | Shared history was overwritten | Recover commits from reflogs or other clones and coordinate restoration |

# 🗁 Best Practices

* Prefer `git revert` for commits already pushed to shared branches.
* Use `git reset` when rewriting local or explicitly controlled branch history.
* Inspect the target commit before undoing it.
* Fetch remote changes before updating shared branches.
* Preserve uncommitted work before using reset.
* Review commit ranges carefully before reverting multiple commits.
* Select the correct mainline parent when reverting a merge.
* Resolve conflicts deliberately and run tests afterward.
* Use `--force-with-lease` instead of plain `--force` when a force update is necessary.
* Communicate history changes to collaborators.
* Use reflog and recovery branches when an operation produces an unexpected result.

# 🗁 Useful Commands Reference

| Command | Description |
|---|---|
| `git log --oneline` | Display compact commit history |
| `git show <commit>` | Inspect a commit |
| `git fetch origin` | Fetch remote references |
| `git revert <commit>` | Create a commit that reverses another commit |
| `git revert HEAD` | Undo the latest commit without rewriting history |
| `git revert --no-edit <commit>` | Revert without opening an editor |
| `git revert --no-commit <commit>` | Apply a revert without committing |
| `git revert HEAD~3..HEAD` | Revert a range of commits |
| `git revert -m 1 <merge>` | Revert a merge using its first parent as mainline |
| `git revert --continue` | Continue a conflicted revert |
| `git revert --abort` | Abort a revert operation |
| `git reset --soft HEAD~1` | Undo the latest commit while keeping changes staged |
| `git reset --mixed HEAD~1` | Undo the latest commit while keeping changes unstaged |
| `git reset --hard HEAD~1` | Reset branch, index, and tracked working tree |
| `git reflog` | Inspect recent reference movements |
| `git cherry-pick <commit>` | Apply an existing commit to the current branch |
| `git push --force-with-lease origin main` | Update a rewritten remote branch with a lease check |

# 🗁 Practical Checklist

Before undoing a pushed commit:

* [ ] Confirm the current branch.
* [ ] Inspect the commit history.
* [ ] Identify the exact commit to undo.
* [ ] Check whether collaborators depend on the commit.
* [ ] Inspect uncommitted changes.
* [ ] Choose between revert and reset.

After undoing the commit:

* [ ] Review the resulting changes.
* [ ] Resolve any conflicts.
* [ ] Run relevant tests.
* [ ] Verify the resulting commit history.
* [ ] Push the update to the remote repository.
* [ ] Notify collaborators if branch history was rewritten.

# 🗁 Summary

Undoing a pushed commit requires choosing between preserving history and rewriting it.

Use `git revert` to reverse a pushed commit by creating a new commit. This is generally the safest approach for shared branches.

Use `git reset` when you intentionally want to move a branch reference backward and are prepared to coordinate a remote history rewrite.

The key distinction is that **revert preserves the original commit and adds a reversal, while reset changes where the branch points and may require a force push to update the remote repository.**
