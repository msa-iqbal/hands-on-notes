# Git Non-Fast-Forward

A non-fast-forward error occurs when Git cannot update a branch reference because the proposed update would move the branch backward or replace history that is not included in the local branch.

It commonly occurs during:

* Pushing commits when the remote branch has newer commits.
* Updating a shared branch after another developer has pushed changes.
* Rewriting local history with rebase or reset.
* Force-pushing an outdated branch.
* Pulling changes into a branch with divergent history.
* Updating a branch whose remote reference has changed unexpectedly.

A non-fast-forward rejection protects existing remote history from being overwritten accidentally.

The correct solution is usually to fetch the latest remote changes, inspect the commit graph, integrate the histories, and retry the operation.

# 🗁 Understand Fast-Forward Updates

A fast-forward update is possible when the current branch tip is an ancestor of the commit being applied.

For example:

```text
Before:

A --- B
       ^
      main

After:

A --- B --- C --- D
                   ^
                  main
```

The branch pointer moves forward from `B` to `D` without creating a merge commit or removing existing history.

Git can perform this update safely because the new history contains the previous branch history.

# 🗁 Understand Non-Fast-Forward Updates

A non-fast-forward update occurs when the new commit does not descend from the current branch tip.

Example:

```text
Remote:

A --- B --- C
       ^
      main

Local:

A --- B --- D
            ^
           main
```

The remote contains commit `C`, while the local branch contains commit `D`.

Neither `C` nor `D` is an ancestor of the other.

Moving the remote branch directly to `D` would remove `C` from the branch's visible history.

Git rejects the update to prevent accidental loss of remote commits.

# 🗁 Visualize the Non-Fast-Forward Problem

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch remote
    commit id: "C"
    checkout main
    commit id: "D"
```

The local and remote branches have diverged after commit `B`.

Both branches contain changes that must be considered before updating the remote branch.

# 🗁 Common Non-Fast-Forward Error Messages

A non-fast-forward push may produce output similar to:

```text
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs to 'origin'
hint: Updates were rejected because the tip of your current branch
is behind its remote counterpart.
```

Another common message is:

```text
! [rejected] main -> main (fetch first)
error: failed to push some refs
```

The exact wording depends on the Git version and remote server.

These messages usually indicate that the remote branch contains commits that are not included in the local branch.

# 🗁 Diagnose the Current Branch

Start by checking the repository state.

# 🗁 Check Working Tree Status

```bash
git status
```

This identifies uncommitted changes and the current branch.

# 🗁 Identify the Current Branch

```bash
git branch --show-current
```

# 🗁 Inspect Remote Configuration

```bash
git remote -v
```

# 🗁 Inspect Branch Tracking Information

```bash
git branch -vv
```

This shows local branches, their upstream branches, and whether they are ahead or behind.

# 🗁 Fetch the Latest Remote Changes

```bash
git fetch origin
```

Fetching downloads remote objects and updates remote-tracking references without automatically merging changes into the current branch.

This is an important first step because it allows you to inspect the remote history before modifying your local branch.

# 🗁 Compare Local and Remote Histories

For the `main` branch:

```bash
git log --oneline --graph --decorate main origin/main
```

Display commits available on the remote but missing locally:

```bash
git log --oneline main..origin/main
```

Display local commits missing from the remote:

```bash
git log --oneline origin/main..main
```

Check whether the branches have diverged:

```bash
git rev-list --left-right --count main...origin/main
```

Example output:

```text
2       3
```

The first number represents commits reachable only from the local branch.

The second number represents commits reachable only from the remote-tracking branch.

# 🗁 Fix Non-Fast-Forward Using Merge

Merging integrates remote changes into the local branch while preserving both histories.

# 🗁 Step 1: Fetch Remote Changes

```bash
git fetch origin
```

# 🗁 Step 2: Merge the Remote Branch

```bash
git merge origin/main
```

Git attempts to combine the local and remote histories.

If the branches have diverged, Git may create a merge commit.

# 🗁 Step 3: Resolve Merge Conflicts

If conflicts occur, inspect the repository:

```bash
git status
```

Open the conflicted files and resolve the conflict markers.

Stage the resolved files:

```bash
git add <file>
```

Complete the merge:

```bash
git commit
```

If Git automatically completes the merge, a separate commit command may not be necessary.

# 🗁 Step 4: Push the Updated Branch

```bash
git push origin main
```

After merging the remote history, the local branch should contain the remote commits and can normally be pushed using a fast-forward update.

# 🗁 Fix Non-Fast-Forward Using Rebase

Rebase reapplies local commits on top of the latest remote branch.

This produces a linear history when the operation completes without requiring a merge commit.

# 🗁 Step 1: Fetch Remote Changes

```bash
git fetch origin
```

# 🗁 Step 2: Rebase onto the Remote Branch

```bash
git rebase origin/main
```

Git identifies local commits that are not part of the remote history and reapplies them on top of `origin/main`.

Before:

```text
A --- B --- C
       \
        D --- E
```

After rebase:

```text
A --- B --- C --- D' --- E'
```

The original commits `D` and `E` are replaced with rewritten commits `D'` and `E'`.

Their content may be equivalent, but their commit hashes are different.

# 🗁 Step 3: Resolve Rebase Conflicts

If Git reports conflicts:

```bash
git status
```

Resolve the affected files and stage them:

```bash
git add <file>
```

Continue the rebase:

```bash
git rebase --continue
```

Repeat the process until the rebase completes.

To cancel the rebase:

```bash
git rebase --abort
```

This restores the branch to its pre-rebase state.

# 🗁 Step 4: Push the Rebased Branch

```bash
git push origin main
```

A normal push should work when the local branch now contains the remote history.

Rebase is generally appropriate for local, unpublished commits. Rewriting commits already shared with other developers requires coordination.

# 🗁 Fix Non-Fast-Forward Using Git Pull

`git pull` combines fetching and integration.

By default, the integration behavior depends on the repository's configuration and Git version.

To explicitly use merge:

```bash
git pull --no-rebase origin main
```

To explicitly use rebase:

```bash
git pull --rebase origin main
```

After resolving any conflicts, push the updated branch:

```bash
git push origin main
```

For predictable troubleshooting, explicitly choose merge or rebase rather than relying on an unknown pull configuration.

# 🗁 Configure the Default Pull Strategy

Git allows you to configure how `git pull` integrates remote changes.

Use merge as the default:

```bash
git config --global pull.rebase false
```

Use rebase as the default:

```bash
git config --global pull.rebase true
```

Use fast-forward-only behavior:

```bash
git config --global pull.ff only
```

These settings affect the default pull behavior across repositories for the current user.

For a repository-specific setting, omit `--global`:

```bash
git config pull.rebase true
```

A fast-forward-only pull refuses to integrate histories that require a merge commit or rebase.

# 🗁 Understand Fast-Forward-Only Restrictions

Git can enforce fast-forward-only updates.

For example:

```bash
git config --global pull.ff only
```

If the local and remote branches have diverged, a pull may fail with:

```text
fatal: Not possible to fast-forward, aborting.
```

This is expected behavior.

The configuration prevents Git from automatically creating a merge commit or rewriting local commits.

Inspect the history:

```bash
git fetch origin
git log --oneline --graph --decorate HEAD origin/main
```

Then choose an explicit integration strategy:

```bash
git merge origin/main
```

or:

```bash
git rebase origin/main
```

# 🗁 Fix Non-Fast-Forward After Local Reset

A local reset can move the branch pointer backward.

Example:

```bash
git reset --hard HEAD~2
```

If the remote branch still contains the newer commits, pushing the reset branch will normally be rejected as non-fast-forward.

Inspect the local and remote histories:

```bash
git fetch origin
git log --oneline --graph --decorate HEAD origin/main
```

If the reset was accidental, restore the intended local branch state using the reflog or an appropriate commit reference.

If the reset was intentional, understand that updating the remote would require rewriting its history.

Do not force-push until the impact on other contributors and remote commits has been reviewed.

# 🗁 Fix Non-Fast-Forward After Rebase

A rebase changes commit identities.

If the rebased branch has already been pushed, a normal push may be rejected because the remote still points to the original commit history.

Inspect the branch:

```bash
git fetch origin
git log --oneline --graph --decorate HEAD origin/main
```

If the history rewrite was intentional and the branch is not shared, an authorized force update may be required:

```bash
git push --force-with-lease origin feature/login
```

Prefer `--force-with-lease` over `--force`.

It checks that the remote reference has not changed unexpectedly since the expected remote state was recorded.

However, it does not replace collaboration or review. Coordinate with anyone who may have pushed changes to the branch.

# 🗁 Fix Non-Fast-Forward on a Feature Branch

A feature branch may be behind its remote counterpart because another developer pushed new commits.

Update the remote information:

```bash
git fetch origin
```

Rebase the feature branch:

```bash
git rebase origin/feature/login
```

Alternatively, merge the remote branch:

```bash
git merge origin/feature/login
```

Push the updated feature branch:

```bash
git push origin feature/login
```

If the feature branch is shared, merge-based integration may be preferable because it avoids rewriting commits other developers already use.

# 🗁 Fix Non-Fast-Forward When Local and Remote Histories Are Unrelated

Sometimes a local repository and a remote repository are initialized independently.

For example:

* A local project has an existing commit history.
* A remote repository was separately initialized with a README.
* The local project is connected to that remote afterward.

Inspect the histories:

```bash
git fetch origin
git log --oneline --graph --all
```

If both histories must be preserved, an explicit merge may be required:

```bash
git merge origin/main --allow-unrelated-histories
```

Resolve conflicts and complete the merge.

Then push:

```bash
git push origin main
```

Use `--allow-unrelated-histories` only when combining independently initialized repositories is intentional.

# 🗁 Understand When Force Push Is Appropriate

Force push replaces the remote branch reference even when the update is not a fast-forward.

```bash
git push --force origin main
```

This can make remote commits unreachable from the branch.

It may be appropriate when:

* An authorized history rewrite is intentional.
* The branch is private to the developer.
* The remote history has been reviewed.
* The team has agreed to replace the existing branch history.

For safer behavior, prefer:

```bash
git push --force-with-lease origin main
```

Before using either option:

1. Fetch the latest remote state.
2. Inspect remote-only commits.
3. Confirm the intended history rewrite.
4. Coordinate with affected contributors.
5. Preserve important commits if necessary.

Never use force push as a routine fix for a non-fast-forward rejection.

# 🗁 Fix Non-Fast-Forward in CI/CD Pipelines

CI/CD systems may push generated files, version updates, deployment metadata, or release commits.

A pipeline can fail when another workflow or developer updates the remote branch before the pipeline pushes its changes.

Example:

```text
! [rejected] main -> main (non-fast-forward)
error: failed to push some refs
```

A safer pipeline workflow is:

```bash
git fetch origin
git rebase origin/main
git push origin main
```

If rebase conflicts occur, the pipeline should fail with a clear diagnostic rather than automatically choosing one side without understanding the content.

For generated files:

* Avoid multiple workflows writing to the same branch simultaneously.
* Use dedicated automation branches where appropriate.
* Serialize operations that modify shared references.
* Keep generated changes deterministic.
* Avoid force-pushing shared branches from automation.
* Use pull requests for changes requiring validation.

# 🗁 Diagnose Non-Fast-Forward Step by Step

```mermaid
flowchart TD
    A["Non-Fast-Forward Error"] --> B["Check Current Branch"]
    B --> C["Fetch Remote Changes"]
    C --> D["Compare Commit Histories"]
    D --> E{"Remote Has New Commits?"}
    E -->|Yes| F["Inspect Remote-Only Commits"]
    E -->|No| G["Inspect Local History Rewrite"]
    F --> H{"Choose Integration Strategy"}
    H -->|Merge| I["Merge Remote Branch"]
    H -->|Rebase| J["Rebase Local Commits"]
    G --> K["Verify Intended History Rewrite"]
    K --> L["Preserve Required Commits"]
    I --> M["Resolve Conflicts and Test"]
    J --> M
    L --> N["Use Authorized Force Update if Required"]
    M --> O["Push Updated Branch"]
    N --> O
    O --> P["Verify Remote History"]
```

# 🗁 Common Mistakes

Avoid these mistakes when troubleshooting non-fast-forward errors:

* Force-pushing without inspecting remote commits.
* Assuming every non-fast-forward error requires a force push.
* Running `git pull` without understanding its configured strategy.
* Rebasing commits that are actively shared by other developers.
* Ignoring merge conflicts.
* Using `git reset --hard` before preserving local work.
* Assuming `git fetch` automatically integrates remote changes.
* Confusing local branch history with remote-tracking history.
* Using `--force-with-lease` without fetching and reviewing the remote state.
* Treating a successful push as proof that the correct branch was updated.
* Ignoring concurrent changes from developers or automation.

# 🗁 Best Practices

* Fetch remote changes regularly.
* Inspect divergent commits before integrating them.
* Use merge or rebase according to the team's workflow.
* Keep shared branch history stable.
* Avoid unnecessary history rewriting.
* Prefer `--force-with-lease` when an authorized force update is required.
* Preserve local work before destructive operations.
* Use descriptive commit messages.
* Coordinate changes to shared branches.
* Configure a consistent pull strategy across the team.
* Use feature branches and pull requests for collaborative development.
* Verify the remote branch after pushing.

# 🗁 Verification Checklist

After resolving a non-fast-forward error, verify:

* [ ] The current branch is correct.
* [ ] The configured remote URL is correct.
* [ ] The latest remote information has been fetched.
* [ ] Local-only and remote-only commits have been inspected.
* [ ] The integration strategy is appropriate.
* [ ] Required remote commits are preserved.
* [ ] Merge or rebase conflicts are resolved.
* [ ] Relevant tests pass.
* [ ] No unintended history rewrite occurred.
* [ ] The push completes successfully.
* [ ] The remote branch contains the expected commits.
* [ ] The local and remote branch relationship is correct.

# 🗁 Summary

A non-fast-forward error occurs when Git cannot safely move a branch reference forward because the proposed update does not contain the current branch history.

The standard troubleshooting process is:

1. Inspect the current branch and repository state.
2. Fetch the latest remote changes.
3. Compare local and remote commit histories.
4. Identify remote-only and local-only commits.
5. Integrate the histories using merge or rebase.
6. Resolve conflicts and verify the resulting history.
7. Push the updated branch.
8. Use an authorized force update only when an intentional history rewrite requires it.

The most important principle is to preserve existing history. A non-fast-forward rejection is Git protecting repository integrity, not an obstacle that should automatically be bypassed with force push.
