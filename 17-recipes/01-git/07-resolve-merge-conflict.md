# Resolve Git Merge Conflicts

A Git merge conflict occurs when Git cannot automatically combine changes from different branches. This commonly happens when two branches modify the same lines, edit overlapping sections, or change files in incompatible ways.

Merge conflicts are a normal part of collaborative development. Resolving them requires understanding the intended behavior of both changes, selecting or combining the correct code, and verifying that the resulting application works.

This recipe explains how to identify, resolve, verify, and prevent Git merge conflicts using command-line tools and practical workflows.

# 🗁 Understand How Merge Conflicts Occur

Suppose a repository has a `main` branch and a feature branch.

Both branches modify the same file:

* `main` changes a function's implementation.
* `feature` changes the same function to introduce a new behavior.
* Git cannot determine which implementation should be retained.

Git reports a conflict instead of automatically selecting one version.

A simplified branch structure:

```mermaid
gitGraph
    commit id: "Initial commit"
    branch feature
    checkout main
    commit id: "Update main"
    checkout feature
    commit id: "Update feature"
    checkout main
    merge feature id: "Merge conflict may occur"
```

The diagram represents divergent branch histories. A conflict occurs only if the changes cannot be merged automatically.

# 🗁 Common Causes of Merge Conflicts

| Cause | Example |
|---|---|
| Same-line modifications | Two branches change the same line differently |
| Overlapping modifications | Changes affect intersecting sections of a file |
| File deletion and modification | One branch deletes a file while another modifies it |
| File renaming | Different branches rename or move the same file |
| Conflicting binary changes | Both branches modify the same binary file |
| Concurrent dependency changes | Branches update incompatible dependency versions |
| Complex refactoring | One branch restructures code while another modifies the original structure |

Not every simultaneous modification causes a conflict. Git can automatically merge many independent changes, even when they occur in the same file.

# 🗁 Identify the Current Branch and Working Tree

Before starting a merge, inspect the repository:

```bash
git status
```

Display the current branch:

```bash
git branch --show-current
```

Review recent commits:

```bash
git log --oneline --graph --decorate -10
```

Check available branches:

```bash
git branch -a
```

A clean working tree is recommended before beginning a merge. Commit or safely preserve any unrelated work first.

# 🗁 Fetch the Latest Remote Changes

Update remote-tracking references:

```bash
git fetch origin
```

Inspect the remote branches:

```bash
git branch -r
```

Review incoming commits:

```bash
git log --oneline HEAD..origin/main
```

This displays commits available on `origin/main` that are not reachable from the current branch.

Replace `main` with the appropriate target branch.

# 🗁 Start a Merge

Switch to the branch that should receive the changes:

```bash
git switch main
```

Merge the feature branch:

```bash
git merge feature
```

If Git can combine the changes automatically, it completes the merge.

If conflicts occur, Git pauses the merge and reports the affected files.

Inspect the repository:

```bash
git status
```

Example output:

```text
On branch main
You have unmerged paths.

Unmerged paths:
  both modified:   src/app.js
  both modified:   src/config.js
```

The files listed under unmerged paths require resolution.

# 🗁 Understand Git Conflict Markers

When a text file contains a merge conflict, Git inserts conflict markers.

Example:

```javascript
function calculateTotal(price, tax) {
<<<<<<< HEAD
    return price + tax;
=======
    return price * (1 + tax);
>>>>>>> feature
}
```

The markers identify the conflicting sections:

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Beginning of the current branch's version |
| `=======` | Separator between conflicting versions |
| `>>>>>>> feature` | End of the incoming branch's version |

In this example:

* The current branch calculates a total by adding the values.
* The feature branch calculates a total using a tax multiplier.

Git cannot determine which calculation represents the correct business requirement.

You must understand the intended behavior before choosing the final implementation.

# 🗁 Understand the Three Versions of a Conflict

During a merge, Git may expose three relevant versions of a conflicted file:

* **Base:** The common ancestor before the branches diverged.
* **Ours:** The version from the branch currently checked out.
* **Theirs:** The version being merged into the current branch.

For the previous example:

```text
Base:
    return price;

Ours:
    return price + tax;

Theirs:
    return price * (1 + tax);
```

The base version helps explain how the conflicting changes evolved.

Git's index stores these versions in different stages:

| Stage | Meaning |
|---|---|
| Stage 1 | Common ancestor |
| Stage 2 | Ours |
| Stage 3 | Theirs |
| Stage 0 | Resolved version |

Inspect the index entries:

```bash
git ls-files -u
```

This command lists files that still have unresolved merge stages.

# 🗁 Inspect the Conflicting Changes

Before editing a conflicted file, inspect the differences.

Show the unresolved conflict summary:

```bash
git diff --name-only --diff-filter=U
```

Display the conflict diff:

```bash
git diff
```

Show the common ancestor version:

```bash
git show :1:src/app.js
```

Show the current branch version:

```bash
git show :2:src/app.js
```

Show the incoming branch version:

```bash
git show :3:src/app.js
```

Replace the example path with the actual conflicted file.

These commands are especially useful when a conflict contains substantial changes or the editor's merge interface does not provide enough context.

# 🗁 Resolve a Conflict Manually

Open the conflicted file in your editor:

```bash
code src/app.js
```

Review both versions and determine the intended final implementation.

For example, if the feature branch contains the correct calculation, resolve the file as:

```javascript
function calculateTotal(price, tax) {
    return price * (1 + tax);
}
```

Remove all conflict markers:

```text
<<<<<<<
=======
>>>>>>>
```

Save the file.

The resolved version can also combine both changes when the requirements demand it. Never choose a version simply because it is newer or appears on a preferred branch.

# 🗁 Stage Resolved Files

After resolving a file, mark it as resolved by staging it:

```bash
git add src/app.js
```

If multiple files were resolved:

```bash
git add src/app.js src/config.js
```

Review the merge state:

```bash
git status
```

Git removes the file from the unmerged paths list once its conflict stages have been replaced by a normal staged version.

# 🗁 Verify the Resolution Before Completing the Merge

Review the staged changes:

```bash
git diff --cached
```

Check the summary:

```bash
git diff --cached --stat
```

Check whether any unresolved files remain:

```bash
git diff --name-only --diff-filter=U
```

If the final command produces no output, there are no remaining unmerged paths.

Search for conflict markers in the affected files:

```bash
grep -nE '^(<<<<<<<|=======|>>>>>>>)' src/app.js
```

A search result does not automatically mean that a file is conflicted; these strings could appear intentionally in test fixtures or documentation. Review the context.

Run relevant tests, formatters, linters, and build commands.

For a Node.js project:

```bash
npm test
npm run lint
npm run build
```

Use only the scripts defined in the project's `package.json`.

# 🗁 Complete the Merge

Once all conflicts are resolved and the changes are staged, complete the merge:

```bash
git merge --continue
```

Depending on the Git version and merge state, you can also complete the merge by creating the merge commit:

```bash
git commit
```

Git usually provides a default merge commit message.

After the merge:

```bash
git status
```

Inspect the resulting history:

```bash
git log --oneline --graph --decorate -10
```

The merge commit records the integration of the two branch histories.

Push the completed merge if appropriate:

```bash
git push origin main
```

# 🗁 Resolve Conflicts with Ours or Theirs

When you have reviewed the conflict and intentionally want to select one complete version, Git provides checkout options.

Select the current branch's version:

```bash
git checkout --ours src/app.js
```

Select the incoming branch's version:

```bash
git checkout --theirs src/app.js
```

Stage the selected version:

```bash
git add src/app.js
```

With newer Git versions, the equivalent commands are:

```bash
git restore --ours src/app.js
git restore --theirs src/app.js
```

Then stage the result.

**Important:** These commands replace the entire conflicted file with one side's version. They can discard valid changes from the other branch.

Also, `ours` and `theirs` are contextual:

* During a merge, `ours` refers to the current branch and `theirs` refers to the merged branch.
* During a rebase, the practical meaning of these labels can differ from what users expect because Git replays commits onto another base.

Inspect the operation and the resulting file before staging.

# 🗁 Resolve Conflicts with Git Merge Tools

Git can launch a graphical or terminal-based merge tool.

Check the configured tool:

```bash
git config --get merge.tool
```

List supported tools:

```bash
git mergetool --tool-help
```

Launch the configured merge tool:

```bash
git mergetool
```

Git may open a three-way comparison showing:

* Base version.
* Local version.
* Remote version.

Select or combine the changes and save the resolved file.

After using the tool, inspect the repository:

```bash
git status
```

Some merge tools create backup files. Review and remove unnecessary backup files before completing the merge.

To configure a merge tool, for example:

```bash
git config --global merge.tool vscode
```

Tool configuration depends on the editor's command-line integration and the installed Git environment. Verify that the selected tool is available before relying on it.

# 🗁 Configure Visual Studio Code for Merge Resolution

Visual Studio Code provides an integrated merge-conflict editor.

Open the repository:

```bash
code .
```

Open a conflicted file from the Source Control panel or Explorer.

VS Code identifies conflict regions and provides actions such as:

* Accept Current Change.
* Accept Incoming Change.
* Accept Both Changes.
* Compare Changes.

The exact labels and layout can vary by editor version and conflict-editor configuration.

Use these actions only after understanding the intended result.

For example, **Accept Both Changes** can produce incorrect ordering, duplicate declarations, or invalid syntax. Review the resulting code.

After resolving all conflicts, stage the files using Source Control or the terminal.

# 🗁 Resolve a Delete/Modify Conflict

A delete/modify conflict occurs when:

* One branch deletes a file.
* Another branch modifies that same file.

For example:

```text
main:
    Deletes src/legacy.js

feature:
    Modifies src/legacy.js
```

Git cannot determine whether the file should remain or be deleted.

Inspect the repository:

```bash
git status
```

If the modification should be retained:

```bash
git add src/legacy.js
```

If the deletion should be retained:

```bash
git rm src/legacy.js
```

Review the result:

```bash
git status
git diff --cached
```

Then complete the merge.

# 🗁 Resolve a Rename Conflict

A rename conflict may occur when different branches rename the same file to different paths or when a rename overlaps with another modification.

Inspect the affected files:

```bash
git status
git diff
```

Check tracked files:

```bash
git ls-files
```

Determine the intended final path and preserve any required content.

For example, if the final file should be `src/services/payment.js`:

```bash
mkdir -p src/services
```

Move or edit the appropriate file, then stage the intended result:

```bash
git add src/services/payment.js
```

Remove obsolete paths when necessary:

```bash
git rm src/legacy-payment.js
```

Review the staged changes before completing the merge.

# 🗁 Resolve Binary File Conflicts

Git generally cannot merge the internal contents of binary files in the same way it merges text files.

Examples include:

* Images.
* Compiled assets.
* Some office documents.
* Certain archive files.

If both branches modify the same binary file, choose the correct version or use an application capable of combining the changes.

For example, select the current branch's image:

```bash
git checkout --ours public/images/logo.png
git add public/images/logo.png
```

Or select the incoming branch's version:

```bash
git checkout --theirs public/images/logo.png
git add public/images/logo.png
```

If the file must be edited manually, create the correct final binary file and stage it.

# 🗁 Abort a Merge

If you cannot safely resolve the conflicts or decide not to continue, abort the merge:

```bash
git merge --abort
```

This attempts to restore the branch to its pre-merge state.

Check the repository afterward:

```bash
git status
```

**Important:** Do not assume aborting a merge will safely preserve every unrelated working-tree modification. A clean working tree before starting the merge makes recovery more predictable.

If Git cannot reconstruct the previous state, inspect the repository carefully before attempting further cleanup.

# 🗁 Understand Merge Versus Rebase Conflicts

Merge and rebase can both produce conflicts, but their workflows differ.

**Merge:**

```bash
git switch main
git merge feature
```

Git combines branch histories and may create a merge commit.

Resolve conflicts, stage the files, and complete the merge.

**Rebase:**

```bash
git switch feature
git rebase main
```

Git replays feature commits on top of the latest `main` history.

If a conflict occurs during rebase, inspect and resolve it:

```bash
git status
```

Stage the resolved files:

```bash
git add <file>
```

Continue:

```bash
git rebase --continue
```

To abandon the rebase:

```bash
git rebase --abort
```

To skip the current commit:

```bash
git rebase --skip
```

Use `--skip` only when you intentionally want to omit the commit being replayed. It can discard that commit's changes from the rebased branch.

After a successful rebase, the commit hashes may change because rebase creates new commits.

If the branch was already pushed, updating its remote counterpart may require a coordinated force push:

```bash
git push --force-with-lease origin feature
```

Avoid rewriting a branch that other developers are actively using without coordination.

# 🗁 Resolve Conflicts During Pull

A pull operation normally performs a fetch followed by a merge, unless configured to rebase or use another strategy.

To inspect the remote changes separately:

```bash
git fetch origin
```

Then merge explicitly:

```bash
git merge origin/main
```

Alternatively, pull using merge behavior:

```bash
git pull --no-rebase origin main
```

If a conflict occurs, follow the normal merge-resolution process.

For a rebase-based pull:

```bash
git pull --rebase origin main
```

Resolve conflicts and continue with:

```bash
git rebase --continue
```

Understanding the configured pull strategy helps avoid confusion when Git begins a merge or rebase unexpectedly.

Inspect relevant configuration:

```bash
git config --get pull.rebase
git config --get pull.ff
```

# 🗁 Understand Fast-Forward and Non-Fast-Forward Merges

A fast-forward merge is possible when the current branch has no unique commits that would prevent simply moving its reference forward.

Example:

```text
A -- B -- C
          ^
       main
```

If the feature branch contains commits `D` and `E` after `C`, Git can move `main` forward:

```text
A -- B -- C -- D -- E
                    ^
                  main
```

A non-fast-forward merge is needed when branches have diverged:

```text
       D -- E
      /      \
A -- B -- C -- M
               ^
              main
```

A non-fast-forward merge can create a merge commit even when Git resolves every file automatically.

The presence of a merge commit does not mean a conflict occurred. Conflicts happen only when Git cannot automatically reconcile changes.

# 🗁 Useful Conflict Inspection Commands

| Command | Description |
|---|---|
| `git status` | Show current operation and conflicted files |
| `git diff` | Display unresolved working-tree differences |
| `git diff --cached` | Display staged changes |
| `git diff --name-only --diff-filter=U` | List unresolved files |
| `git ls-files -u` | Show unmerged index entries |
| `git show :1:<file>` | Display the common ancestor version |
| `git show :2:<file>` | Display the current branch version |
| `git show :3:<file>` | Display the incoming branch version |
| `git log --merge --oneline` | Show commits involved in the merge |
| `git merge-base HEAD feature` | Find the common ancestor of two branches |
| `git mergetool` | Open the configured merge tool |
| `git merge --abort` | Abort the current merge |
| `git merge --continue` | Continue a merge after resolving conflicts |

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Conflict markers remain in a file | The file was not fully resolved | Remove markers and verify the final content |
| Git still reports unmerged paths | A conflicted file was not staged | Resolve and run `git add` or `git rm` |
| Merge produces unexpected behavior | Incorrect version was selected | Review the base, ours, and theirs versions |
| Merge tool does not open | No usable merge tool is configured | Configure and verify an available tool |
| `git merge --abort` fails | Working-tree changes prevent restoration | Inspect repository state and recover carefully |
| Rebase repeatedly reports conflicts | Multiple commits modify overlapping code | Resolve each commit's conflict and continue |
| Tests fail after a successful merge | Combined code is logically inconsistent | Review the merged implementation and run tests |
| Binary file cannot be merged | Git cannot combine its internal contents | Select or manually create the intended binary file |
| File appears deleted unexpectedly | Delete/modify conflict was resolved incorrectly | Restore the intended file and stage the result |
| Duplicate code appears after resolution | Both versions were accepted without reviewing overlap | Edit the file to produce one correct implementation |

# 🗁 Best Practices

* Start merges with a clean working tree.
* Fetch remote changes before integrating them.
* Understand both sides of every conflict before editing.
* Inspect the common ancestor when the intended changes are unclear.
* Prefer manual resolution when both branches contain valid changes.
* Use merge tools for complex files, but review their output.
* Do not blindly accept ours, theirs, or both.
* Run tests, linters, and build commands after resolution.
* Coordinate before rebasing or rewriting shared branch history.
* Commit only after verifying all resolved files.
* Keep commits focused so future conflicts are easier to understand.
* Use clear branch names and communicate overlapping changes with collaborators.

# 🗁 Practical Checklist

Before resolving conflicts:

* [ ] Check the current branch.
* [ ] Verify that unrelated work is committed or safely preserved.
* [ ] Fetch the latest remote changes.
* [ ] Identify the branches being integrated.
* [ ] Inspect the merge operation and affected files.

During resolution:

* [ ] Understand the base, ours, and theirs versions.
* [ ] Review each conflict carefully.
* [ ] Preserve required changes from both branches.
* [ ] Remove conflict markers.
* [ ] Stage every resolved file.
* [ ] Confirm no unmerged paths remain.

After resolution:

* [ ] Review the complete staged diff.
* [ ] Run relevant tests.
* [ ] Run linting and build checks.
* [ ] Complete the merge or rebase.
* [ ] Inspect the resulting commit history.
* [ ] Push the integrated branch when appropriate.

# 🗁 Summary

Git merge conflicts occur when Git cannot automatically combine changes from different branches.

A reliable resolution process is:

1. Identify the conflicting files.
2. Inspect the base, current, and incoming versions.
3. Determine the intended final implementation.
4. Resolve the conflicts manually or with a merge tool.
5. Stage the resolved files.
6. Review the final changes and run tests.
7. Complete the merge or rebase.

The objective is not simply to make Git stop reporting conflicts. It is to produce a correct, consistent implementation that preserves the intended behavior of the integrated branches.
