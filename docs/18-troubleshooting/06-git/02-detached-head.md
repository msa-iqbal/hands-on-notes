# Git Detached HEAD

A detached HEAD state occurs when Git's `HEAD` points directly to a commit instead of pointing to a branch reference.

In a normal Git workflow, `HEAD` points to the current branch, and the branch points to its latest commit.

In a detached HEAD state, Git checks out a specific commit without switching to a branch.

You can still:

* Inspect files and commit history.
* Run applications and tests.
* Modify files.
* Create new commits.
* Compare different versions of the project.

However, commits created in this state are not automatically associated with a branch. If no branch or tag references those commits, they can eventually become difficult to locate after switching away.

Detached HEAD is not repository corruption. It is a valid Git state that is useful for inspecting historical versions, testing specific commits, and debugging regressions.

# 🗁 Understand HEAD in Git

`HEAD` is a reference that identifies the current position in the repository's commit history.

In a normal branch checkout:

```text
HEAD -> main -> Commit C
```

In a detached HEAD state:

```text
HEAD -> Commit B
```

The first example means Git is currently working on the `main` branch.

The second example means Git is checking out a specific commit directly.

# 🗁 Normal HEAD vs Detached HEAD

```mermaid
flowchart TD
    subgraph Normal["Normal Branch State"]
        A["HEAD"] --> B["main"]
        B --> C["Latest Commit"]
    end

    subgraph Detached["Detached HEAD State"]
        D["HEAD"] --> E["Specific Commit"]
    end
```

# 🗁 Common Causes

Detached HEAD commonly occurs when:

* Checking out a commit hash directly.
* Checking out a historical commit.
* Checking out a tag.
* Using `git switch --detach`.
* Checking out a remote branch's commit without creating a local tracking branch.
* Using Git commands that intentionally inspect a specific revision.
* Running automated build or deployment processes against a specific commit.

Example:

```bash
git checkout a1b2c3d
```

Or:

```bash
git switch --detach a1b2c3d
```

Git moves `HEAD` directly to the specified commit.

# 🗁 Identify a Detached HEAD State

Git usually displays a message when entering detached HEAD.

Example:

```text
You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
```

Check the current repository status:

```bash
git status
```

Possible output:

```text
HEAD detached at a1b2c3d
nothing to commit, working tree clean
```

Inspect the current branch:

```bash
git branch --show-current
```

In detached HEAD state, this command normally returns no branch name.

Inspect the current commit:

```bash
git rev-parse HEAD
```

Check whether HEAD is attached to a branch:

```bash
git symbolic-ref -q HEAD
```

When HEAD is attached, this returns a reference such as:

```text
refs/heads/main
```

When HEAD is detached, the command exits without returning a symbolic branch reference.

# 🗁 Inspect the Current HEAD

Use the following commands to understand the current Git position.

### 🖆 Show the Current Commit

```bash
git log -1 --oneline
```

### 🖆 Show the Current Commit Hash

```bash
git rev-parse HEAD
```

### 🖆 Show Recent Commit History

```bash
git log --oneline --decorate -10
```

### 🖆 Show All Local and Remote Branches

```bash
git branch -a
```

### 🖆 Show Tags

```bash
git tag --list
```

These commands help determine whether the current commit belongs to an existing branch, tag, or another reference.

# 🗁 Recover from Detached HEAD

The correct recovery method depends on whether you made new commits while in detached HEAD state.

If you have not created any commits, switching back to a branch is usually sufficient.

If you have created commits, create a branch first to preserve them.

# 🗁 Method 1: Switch Back to an Existing Branch

If you only checked out a historical commit for inspection, return to your previous branch.

```bash
git switch main
```

Alternatively, use:

```bash
git checkout main
```

Check the repository status:

```bash
git status
```

The repository should now show the selected branch.

If you were previously working on another branch, replace `main` with its actual name.

# 🗁 Method 2: Return to the Previous Branch

Git maintains a previous checkout reference that can help return to the branch you were using.

```bash
git switch -
```

This switches to the previously checked-out branch or revision when available.

The equivalent older command is:

```bash
git checkout -
```

Verify the result:

```bash
git status
git branch --show-current
```

# 🗁 Method 3: Create a New Branch from Detached HEAD

If you made changes or created commits while detached, create a branch before switching away.

This preserves the current commit and gives it a branch reference.

```bash
git switch -c recovery-branch
```

Alternatively:

```bash
git checkout -b recovery-branch
```

Verify the new branch:

```bash
git status
git branch --show-current
git log --oneline --decorate -5
```

The current commit is now associated with `recovery-branch`.

# 🗁 Method 4: Preserve a Detached Commit on an Existing Branch

If you already created a commit while detached and want to preserve it on an existing branch, create a temporary branch first.

```bash
git branch recovery-branch
```

Switch to the intended destination branch:

```bash
git switch main
```

Apply the preserved commit:

```bash
git cherry-pick recovery-branch
```

If multiple commits were created, identify the required commit range and apply the appropriate commits.

After verification, the temporary branch can be retained or deleted.

```bash
git branch -d recovery-branch
```

Only delete the temporary branch after confirming that all required commits are safely reachable from another branch.

# 🗁 Method 5: Recover Using Reflog

Git's reflog records updates to references such as `HEAD` and branch references.

It is especially useful when you have switched away from detached HEAD and cannot remember the commit hash.

Inspect the reflog:

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: checkout: moving from main to a1b2c3d
f4e5d6a HEAD@{1}: commit: Add authentication validation
b7c8d9e HEAD@{2}: checkout: moving from feature/login to main
```

Find the commit you want to recover.

Create a branch pointing to that commit:

```bash
git branch recovery-branch f4e5d6a
```

Switch to the recovery branch:

```bash
git switch recovery-branch
```

Verify:

```bash
git log --oneline --decorate -5
git status
```

The commit is now reachable through a branch reference.

Reflog entries are local and eventually expire according to repository configuration and maintenance. They are a recovery aid, not a replacement for regular backups and remote branches.

# 🗁 Recover a Commit Using ORIG_HEAD

Some Git operations save a previous HEAD position in `ORIG_HEAD`.

Inspect it:

```bash
git show --stat ORIG_HEAD
```

If it identifies the commit you need, create a recovery branch:

```bash
git branch recovery-branch ORIG_HEAD
```

Verify the recovered commit:

```bash
git log -1 --oneline recovery-branch
```

`ORIG_HEAD` is updated by certain operations and may not always refer to the detached commit you want. Verify its value before using it.

# 🗁 Understand the Difference Between Detached HEAD and an Uncommitted Change

Detached HEAD and uncommitted changes are different conditions.

| Condition | Meaning |
|---|---|
| Detached HEAD | HEAD points directly to a commit |
| Modified file | A tracked file has uncommitted changes |
| Untracked file | A file is not yet tracked by Git |
| Staged change | A change is in the index and ready to commit |
| Normal branch checkout | HEAD points to a branch reference |

You can have uncommitted changes while in detached HEAD state.

Before switching branches, Git may prevent the operation if changes would be overwritten.

Inspect the working tree:

```bash
git status
```

If the changes should be preserved, commit them or stash them before switching.

# 🗁 Preserve Uncommitted Changes Before Switching

If you are in detached HEAD and have uncommitted modifications, use one of the following approaches.

### 🖆 Option 1: Commit the Changes on a Recovery Branch

```bash
git switch -c recovery-branch
git add .
git commit -m "Preserve detached HEAD changes"
```

This creates a branch and records the changes.

### 🖆 Option 2: Stash the Changes

```bash
git stash push -m "Detached HEAD temporary changes"
```

Switch to the desired branch:

```bash
git switch main
```

Apply the stash:

```bash
git stash pop
```

Review the result carefully. Applying a stash may produce conflicts if the target branch contains overlapping changes.

Inspect remaining stashes:

```bash
git stash list
```

# 🗁 Detached HEAD and Remote Branches

Checking out a remote branch's commit directly can also produce detached HEAD.

Example:

```bash
git fetch origin
git checkout origin/feature/login
```

This checks out the remote-tracking reference's commit without creating a local branch.

To create a local branch that tracks the remote branch, use:

```bash
git switch --track origin/feature/login
```

If the local branch does not exist, Git creates it and configures its upstream tracking relationship.

Alternatively:

```bash
git checkout -b feature/login origin/feature/login
```

Verify the tracking configuration:

```bash
git branch -vv
```

# 🗁 Detached HEAD During CI/CD

CI/CD systems frequently check out a specific commit rather than a branch.

This ensures that a build or deployment uses an exact source revision.

For example:

```bash
git checkout "$COMMIT_SHA"
```

This may intentionally place the runner in detached HEAD state.

It is normally not a problem when the pipeline only needs to:

* Install dependencies.
* Build the application.
* Run tests.
* Perform static analysis.
* Package artifacts.
* Deploy the selected revision.

However, a pipeline that creates commits or pushes changes must explicitly create or select a branch.

Example:

```bash
git switch -c ci-generated-branch
```

Before pushing, verify that the branch name and remote permissions are correct.

# 🗁 Detached HEAD During Tag Checkout

Checking out a tag usually places Git in detached HEAD state.

Example:

```bash
git checkout v1.2.0
```

This is useful for inspecting a release or reproducing an older application version.

To create a branch from the tag:

```bash
git switch -c release-investigation v1.2.0
```

This creates a new branch starting at the tagged commit.

# 🗁 Understand Detached HEAD in Git Workflows

Detached HEAD is useful when you need to inspect a specific revision without moving an existing branch.

Example workflow:

```mermaid
flowchart TD
    A["Current Branch: main"] --> B["Checkout Historical Commit"]
    B --> C["Detached HEAD"]
    C --> D{"Need to Modify or Commit?"}
    D -->|No| E["Inspect and Test"]
    E --> F["Switch Back to Branch"]
    D -->|Yes| G["Create Recovery Branch"]
    G --> H["Modify and Commit"]
    H --> I["Merge or Cherry-Pick as Needed"]
```

# 🗁 Common Mistakes

Avoid these mistakes when working with detached HEAD:

* Assuming detached HEAD means the repository is corrupted.
* Creating commits without creating a branch to preserve them.
* Switching branches before preserving important commits.
* Using `git reset --hard` without understanding its effect.
* Deleting recovery branches before verifying commit reachability.
* Confusing a remote-tracking branch with a local branch.
* Assuming `git branch --show-current` always returns a branch name.
* Treating CI/CD detached HEAD as an automatic failure.
* Assuming `ORIG_HEAD` always points to the desired commit.
* Relying on reflog as a permanent backup.
* Using `git checkout` without understanding whether it changes branches or checks out a specific revision.

# 🗁 Best Practices

* Use `git switch` for branch navigation.
* Use `git switch --detach` when intentionally inspecting a commit.
* Create a branch before making long-term changes from a detached commit.
* Inspect `git status` before switching branches.
* Use `git reflog` when a commit becomes difficult to locate.
* Preserve important commits with branch references.
* Avoid unnecessary destructive reset operations.
* Use descriptive recovery branch names.
* Verify remote tracking configuration when working with remote branches.
* Understand detached HEAD behavior in CI/CD pipelines.
* Keep important work committed and pushed to appropriate remote branches.

# 🗁 Verification Checklist

After recovering from detached HEAD, verify:

* [ ] The current HEAD position is understood.
* [ ] The intended branch or commit has been identified.
* [ ] Important uncommitted changes are preserved.
* [ ] New commits created while detached are preserved.
* [ ] A recovery branch exists if required.
* [ ] The intended branch is checked out.
* [ ] The current branch name is correct.
* [ ] Commit history contains the expected commits.
* [ ] Remote tracking configuration is correct where applicable.
* [ ] Application tests pass.
* [ ] No required changes were lost.
* [ ] The working tree is in the expected state.

# 🗁 Summary

Detached HEAD occurs when Git points directly to a commit rather than a branch reference.

It is a normal Git state used for inspecting historical commits, checking out tags, testing specific revisions, and running automated CI/CD workflows.

To recover safely:

1. Inspect the current state using `git status`.
2. Identify the current commit using `git rev-parse HEAD`.
3. If no work needs preserving, switch back to the intended branch.
4. If commits were created, create a branch before switching away.
5. Use `git reflog` when the required commit is no longer obvious.
6. Verify the branch, commit history, and working tree.

The key principle is to preserve commits before leaving detached HEAD. Creating a branch gives important work a stable reference and prevents it from becoming difficult to recover.
