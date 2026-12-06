# Git Wrong Branch

A wrong-branch problem occurs when Git operations are performed on a branch other than the intended one.

This can lead to:

* Commits being created on the wrong branch.
* Changes being pushed to an unintended remote branch.
* Features being mixed into the wrong development branch.
* Bug fixes being committed to an unrelated feature branch.
* Pull requests being created against the wrong target branch.
* Production changes being applied to a development branch or vice versa.

Common causes include:

* Forgetting to switch branches before starting work.
* Incorrect default branch configuration.
* Checking out an outdated branch.
* Using an incorrect upstream tracking branch.
* Running commands from an unexpected repository or worktree.
* Confusing local and remote branch names.
* Accidentally committing after switching to another branch.
* Incorrect branch selection in an IDE or CI/CD pipeline.

Git does not automatically know which branch the developer intended to use. It executes operations against the currently checked-out branch unless a command explicitly specifies another target.

# 🗁 Understand the Current Branch

The current branch determines where new commits are normally created.

Check the current branch:

```bash
git branch --show-current
```

Display all local branches:

```bash
git branch
```

Example:

```text
  main
  develop
* feature/user-authentication
  hotfix/login-error
```

The asterisk indicates the currently checked-out branch.

Display local and remote-tracking branches:

```bash
git branch -a
```

Inspect the current branch and working-tree status:

```bash
git status
```

# 🗁 Understand Branch Relationships

A local branch may track a remote branch.

For example:

```text
main
  tracks origin/main

feature/login
  tracks origin/feature/login
```

Inspect upstream tracking information:

```bash
git branch -vv
```

Example:

```text
* feature/login  a1b2c3d [origin/feature/login] Add login form
  main           d4e5f6g [origin/main] Update documentation
```

The current branch and its upstream branch are related but are not necessarily identical.

A local branch can track a remote branch with a different name.

# 🗁 Identify the Wrong-Branch Situation

Before making changes, identify what went wrong.

| Situation | Example |
|---|---|
| Started work on the wrong branch | Created a feature on `main` |
| Committed on the wrong branch | Added a bug fix to `develop` |
| Pushed to the wrong branch | Pushed feature commits to `main` |
| Checked out an outdated branch | Working from an old local copy |
| Wrong upstream configured | Local feature branch tracks `origin/main` |
| Wrong pull request target | Feature branch targets `main` instead of `develop` |
| Wrong CI/CD branch | Pipeline deploys an unintended branch |

The recovery method depends on whether changes are uncommitted, committed locally, or already pushed.

# 🗁 Check the Working Tree Before Recovery

Always inspect the working tree first:

```bash
git status
```

Inspect recent commits:

```bash
git log --oneline --decorate -10
```

Inspect the current branch:

```bash
git branch --show-current
```

Inspect branch relationships:

```bash
git branch -vv
```

Do not reset, rebase, or switch branches until you understand which changes need to be preserved.

# 🗁 Fix Uncommitted Changes on the Wrong Branch

If changes have not been committed, there are several recovery options.

# 🗁 Option 1: Switch Directly to the Correct Branch

If the target branch exists and Git can safely carry the working-tree changes:

```bash
git switch feature/correct-branch
```

Git preserves compatible uncommitted changes during the switch.

However, Git may refuse if switching would overwrite local changes or create conflicts.

Check the result:

```bash
git status
```

# 🗁 Option 2: Stash Changes Before Switching

Stashing is useful when you want to move changes safely between branches.

Save tracked and untracked changes:

```bash
git stash push -u -m "Move work to correct branch"
```

Switch to the intended branch:

```bash
git switch feature/correct-branch
```

Restore the changes:

```bash
git stash pop
```

If conflicts occur, resolve them and inspect the working tree.

Use `git stash apply` instead of `git stash pop` when you want to retain the stash entry until you have verified the restoration.

```bash
git stash apply
```

After verifying the restored changes, remove the stash if it is no longer needed:

```bash
git stash drop
```

# 🗁 Option 3: Create the Intended Branch from the Current State

If the changes belong to a new feature branch and the current branch contains the correct starting point:

```bash
git switch -c feature/new-feature
```

This creates and checks out a new branch at the current commit.

Uncommitted changes remain in the working tree.

Verify:

```bash
git branch --show-current
git status
```

Do not use this method if the current commit is not the correct base for the new branch.

# 🗁 Fix Commits Created on the Wrong Branch

If commits were created on the wrong branch, the goal is usually to preserve those commits on the intended branch and remove them from the incorrect branch when appropriate.

The safest approach depends on whether the commits have been shared.

# 🗁 Option 1: Move the Commits to the Correct Branch

Suppose the current branch is `main`, but the commits belong on `feature/login`.

First inspect the recent history:

```bash
git log --oneline --decorate -10
```

Create the intended branch at the current commit:

```bash
git switch -c feature/login
```

The new branch now contains the commits.

If the incorrect branch should no longer contain those commits and they have not been shared, switch back:

```bash
git switch main
```

Reset the incorrect branch to its intended state:

```bash
git reset --hard origin/main
```

Only use this reset when `origin/main` is confirmed as the correct destination and the local commits have been preserved on `feature/login`.

Verify both branches:

```bash
git log --oneline --decorate main
git log --oneline --decorate feature/login
```

This approach is appropriate when the commits were created locally and have not been shared.

# 🗁 Option 2: Move Selected Commits Using Cherry-Pick

If only some commits belong on another branch, use cherry-pick.

Inspect the commits:

```bash
git log --oneline
```

Switch to the intended branch:

```bash
git switch feature/correct-branch
```

Apply the required commit:

```bash
git cherry-pick <commit-hash>
```

For multiple independent commits:

```bash
git cherry-pick <commit-hash-1> <commit-hash-2>
```

For a continuous commit range:

```bash
git cherry-pick <oldest-commit>^..<newest-commit>
```

Resolve conflicts if necessary:

```bash
git status
```

After resolving the conflicts:

```bash
git add <resolved-files>
git cherry-pick --continue
```

To abandon the cherry-pick operation:

```bash
git cherry-pick --abort
```

Cherry-pick creates new commits on the destination branch. The original commits remain on their original branch until that branch is changed separately.

# 🗁 Option 3: Reset the Incorrect Branch

If commits were created on the wrong branch and have not been pushed, the incorrect branch may be reset after preserving the work elsewhere.

Inspect the commit history:

```bash
git log --oneline --decorate -10
```

Identify the last correct commit:

```bash
git show <correct-commit-hash>
```

Switch to the incorrect branch:

```bash
git switch main
```

Reset it:

```bash
git reset --hard <correct-commit-hash>
```

This moves the branch pointer and discards tracked working-tree changes that are not part of the selected commit.

Use this only after confirming that all required commits and working-tree changes are preserved.

# 🗁 Recover Commits After an Accidental Reset

If a reset has already removed commits from the current branch, inspect the reflog:

```bash
git reflog
```

Find the previous branch position and recover it by creating a new branch:

```bash
git branch recovery/wrong-branch <commit-hash>
```

Then inspect:

```bash
git log --oneline recovery/wrong-branch
```

The reflog is particularly useful when a branch pointer has moved unexpectedly.

# 🗁 Fix Changes Pushed to the Wrong Branch

Pushing commits to the wrong remote branch requires additional care because other developers may already have fetched or based work on those commits.

First inspect the remote branch:

```bash
git fetch origin
git log --oneline --decorate origin/main
```

Identify the commits that were pushed accidentally.

If the commits belong on another branch, create or update the intended branch:

```bash
git switch -c feature/correct-branch
```

Push it:

```bash
git push -u origin feature/correct-branch
```

If the branch already exists:

```bash
git switch feature/correct-branch
git cherry-pick <commit-hash>
git push origin feature/correct-branch
```

Once the correct branch contains the required commits, decide how to correct the original remote branch.

# 🗁 Option 1: Revert the Accidental Commits

For a shared branch, reverting is generally safer than rewriting its history.

Identify the accidental commit:

```bash
git log --oneline origin/main
```

Switch to the affected branch:

```bash
git switch main
git pull --ff-only origin main
```

Revert the unwanted commit:

```bash
git revert <commit-hash>
```

Push the new revert commit:

```bash
git push origin main
```

The original commit remains in history, but its changes are reversed by a new commit.

For multiple commits, determine the correct order and whether they depend on one another before reverting them.

# 🗁 Option 2: Restore the Branch to a Previous State

If the accidental push is recent and no one else has based work on it, history rewriting may be appropriate with team approval.

Fetch the latest remote state:

```bash
git fetch origin
```

Inspect the target branch:

```bash
git log --oneline --decorate origin/main
```

Identify the intended commit:

```bash
git show <correct-commit-hash>
```

After confirming that the branch can safely be rewritten, reset the local branch:

```bash
git switch main
git reset --hard <correct-commit-hash>
```

Update the remote using a lease:

```bash
git push --force-with-lease origin main
```

`--force-with-lease` provides protection against overwriting remote updates that are not present in the local tracking information.

It does not make rewriting a shared branch automatically safe. Coordinate with collaborators before using it.

# 🗁 Fix an Incorrect Upstream Tracking Branch

A local branch may track the wrong remote branch.

Inspect tracking information:

```bash
git branch -vv
```

Example:

```text
* feature/login  a1b2c3d [origin/main] Add login form
```

This indicates that the local `feature/login` branch tracks `origin/main`.

If the intended upstream is `origin/feature/login`, configure it:

```bash
git branch --set-upstream-to=origin/feature/login
```

Alternatively, while on the intended local branch:

```bash
git push -u origin feature/login
```

The `-u` option establishes upstream tracking for the branch.

Verify:

```bash
git branch -vv
```

# 🗁 Fix an Incorrect Default Branch

A repository may use `main`, `master`, or `develop` as its primary branch.

Check the local branches:

```bash
git branch
```

Inspect the remote default branch:

```bash
git remote show origin
```

Example:

```text
HEAD branch: main
```

If the local repository has an outdated remote-tracking reference, update it:

```bash
git fetch origin
```

Switch to the intended branch:

```bash
git switch main
```

If it does not exist locally but exists remotely:

```bash
git switch --track origin/main
```

The default branch on the hosting platform is configured separately from the local Git configuration.

# 🗁 Fix an Incorrect Pull Request Target Branch

A feature branch may be correct while its pull request targets the wrong base branch.

For example:

```text
Source: feature/payment
Target: main
```

But the intended target is:

```text
Source: feature/payment
Target: develop
```

Update the pull request's base branch through the hosting platform's interface or supported API.

Before changing the target, verify:

* The intended source branch.
* The intended base branch.
* Whether the branches share the expected history.
* Whether the changed base introduces unexpected commits.
* Whether the pull request must be retested.

Changing a pull request's base branch does not necessarily change the local branch.

# 🗁 Fix Wrong Branch in an IDE

An IDE may display the current branch in its status bar or source-control panel.

If the wrong branch is selected:

1. Open the source-control interface.
2. Inspect the currently checked-out branch.
3. Select the intended branch.
4. Confirm that the checkout completed.
5. Inspect the working tree.
6. Verify the branch using the terminal.

For Visual Studio Code:

```bash
git branch --show-current
```

Do not rely only on the branch label displayed by the editor. Verify the actual repository state before committing or pushing.

# 🗁 Fix Wrong Branch in Git Worktrees

Git worktrees allow multiple branches to be checked out in separate working directories.

Inspect existing worktrees:

```bash
git worktree list
```

Example:

```text
/path/project       a1b2c3d [main]
/path/project-dev   d4e5f6g [develop]
```

Make sure commands are being executed from the intended worktree.

Check:

```bash
pwd
git rev-parse --show-toplevel
git branch --show-current
```

A common mistake is modifying one worktree while believing another is active.

# 🗁 Prevent Accidental Commits on the Wrong Branch

Before committing, inspect:

```bash
git status
git branch --show-current
git diff --cached
```

Review the staged changes:

```bash
git diff --cached --stat
```

Confirm the branch name and staged files.

Then commit:

```bash
git commit -m "Implement login validation"
```

Before pushing:

```bash
git status -sb
git branch -vv
```

This helps verify the current branch and its upstream relationship.

# 🗁 Diagnose Wrong-Branch Problems

```mermaid
flowchart TD
    A["Wrong Branch Detected"] --> B["Inspect Current Branch and Status"]
    B --> C{"Changes Committed?"}
    C -->|No| D["Switch or Stash Changes"]
    C -->|Yes| E{"Commits Already Pushed?"}
    D --> F["Move Changes to Intended Branch"]
    E -->|No| G["Create Correct Branch or Cherry-Pick"]
    E -->|Yes| H["Coordinate Remote Recovery"]
    G --> I["Verify Original and Target Branches"]
    H --> J{"Shared Branch?"}
    J -->|Yes| K["Prefer Revert"]
    J -->|No| L["Consider Approved History Rewrite"]
    K --> M["Verify Remote History"]
    L --> M
    F --> I
    I --> N["Continue Work on Correct Branch"]
    M --> N
```

# 🗁 Common Mistakes

Avoid these mistakes:

* Committing without checking the current branch.
* Assuming the default branch is always `main`.
* Switching branches with uncommitted changes without checking for conflicts.
* Using `reset --hard` before preserving required work.
* Cherry-picking commits without understanding their dependencies.
* Force-pushing a shared branch without coordination.
* Confusing a local branch with its remote-tracking branch.
* Assuming the upstream branch is correct.
* Changing a pull request's base without reviewing the resulting diff.
* Running commands from the wrong worktree.
* Deleting the incorrect branch before verifying the recovery branch.
* Reverting commits without considering dependent changes.

# 🗁 Best Practices

* Check the current branch before starting work.
* Use descriptive feature and hotfix branch names.
* Keep local branches aligned with their intended upstream branches.
* Inspect staged changes before committing.
* Verify the target branch before pushing.
* Use `git switch` for branch navigation.
* Use `git stash` when temporarily moving uncommitted work.
* Use `git cherry-pick` for transferring selected commits.
* Prefer `git revert` for correcting mistakes on shared branches.
* Preserve commits before resetting a branch.
* Coordinate history rewriting with collaborators.
* Review pull request source and target branches.
* Verify the active worktree before running destructive commands.
* Consider branch protection rules for important branches.

# 🗁 Verification Checklist

After correcting a wrong-branch problem, verify:

* [ ] The intended local branch is checked out.
* [ ] All required uncommitted changes are preserved.
* [ ] Required commits exist on the correct branch.
* [ ] Unwanted commits have been removed or reverted appropriately.
* [ ] The original branch has the intended history.
* [ ] The remote branch contains the expected commits.
* [ ] The upstream tracking branch is correct.
* [ ] Fetch and push URLs point to the intended repository.
* [ ] Pull request source and target branches are correct.
* [ ] No unexpected changes remain in the working tree.
* [ ] The correct worktree is being used.
* [ ] The application or feature has been tested.

# 🗁 Summary

A wrong-branch problem occurs when changes or Git operations are performed on an unintended branch.

The recovery approach depends on the state of the changes:

* **Uncommitted changes:** switch branches, stash, or create the intended branch.
* **Unpushed commits:** create the correct branch, cherry-pick, or safely reset the incorrect branch.
* **Already-pushed commits:** preserve the correct work and coordinate remote recovery, usually with revert for shared branches.
* **Incorrect upstream:** configure the intended tracking branch.
* **Incorrect pull request target:** update the base branch after reviewing the changes.

The most effective prevention is simple: verify the current branch before editing, committing, and pushing.
