# Git Merge Conflict

A Git merge conflict occurs when Git cannot automatically combine changes from different branches or commits.

Git can automatically merge many changes when they affect separate files or non-overlapping sections. However, when competing changes affect the same lines or Git cannot determine the correct result, manual resolution is required.

Merge conflicts commonly occur during:

* `git merge`
* `git pull`
* `git rebase`
* `git cherry-pick`
* `git revert`
* Applying stashed changes
* Integrating changes from multiple developers

A merge conflict does not necessarily mean that the repository is damaged. It means Git needs a developer to decide how the competing changes should be combined.

# 🗁 Understand How Merge Conflicts Occur

Consider a project with two branches:

* `main`
* `feature/login`

Both branches modify the same function.

The original code is:

```javascript
function getMessage() {
    return "Hello";
}
```

The `main` branch changes it to:

```javascript
function getMessage() {
    return "Hello from main";
}
```

The `feature/login` branch changes it to:

```javascript
function getMessage() {
    return "Welcome to the application";
}
```

When Git attempts to combine these changes, it cannot automatically determine which implementation should be retained.

# 🗁 Git Merge Process

```mermaid
flowchart TD
    A["Common Ancestor Commit"] --> B["Branch main"]
    A --> C["Branch feature/login"]
    B --> D["Changes in main"]
    C --> E["Changes in feature/login"]
    D --> F["Git Merge"]
    E --> F
    F --> G{"Can Git Combine Changes Automatically?"}
    G -->|Yes| H["Merge Completed"]
    G -->|No| I["Merge Conflict"]
    I --> J["Manual Conflict Resolution"]
    J --> K["Create Merge Commit"]
```

# 🗁 Identify a Merge Conflict

When a merge conflict occurs, Git reports the affected files.

Example:

```bash
git merge feature/login
```

Possible output:

```text
Auto-merging src/app.js
CONFLICT (content): Merge conflict in src/app.js
Automatic merge failed; fix conflicts and then commit the result.
```

Check repository status:

```bash
git status
```

Possible output:

```text
On branch main
You have unmerged paths.

Unmerged paths:
  both modified:   src/app.js
```

The file `src/app.js` requires manual conflict resolution.

# 🗁 Understand Conflict Markers

Git inserts conflict markers into files when it cannot automatically merge competing changes.

Example:

```javascript
function getMessage() {
<<<<<<< HEAD
    return "Hello from main";
=======
    return "Welcome to the application";
>>>>>>> feature/login
}
```

These markers identify the conflicting sections.

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Beginning of the current branch's conflicting content |
| `=======` | Separator between competing changes |
| `>>>>>>> feature/login` | End of the incoming branch's conflicting content |

During a normal merge:

* `HEAD` represents the current branch version.
* The incoming branch represents the changes being merged.

The labels may differ during rebase, cherry-pick, or other integration operations.

# 🗁 Inspect the Conflicting Changes

Before editing a conflicting file, inspect both versions and understand the intended behavior.

### 🖆 Check Repository Status

```bash
git status
```

### 🖆 Inspect Unmerged Files

```bash
git diff --name-only --diff-filter=U
```

### 🖆 Inspect Conflict Details

```bash
git diff
```

### 🖆 Inspect the Three Versions

For a conflicted file, Git can expose three stages in the index:

* Stage 1: common ancestor.
* Stage 2: current-side version.
* Stage 3: incoming-side version.

Inspect them with:

```bash
git show :1:src/app.js
git show :2:src/app.js
git show :3:src/app.js
```

These stages may be unavailable for certain conflict types, such as add/add or delete/modify conflicts.

# 🗁 Resolve a Merge Conflict Manually

Manual resolution involves reviewing the conflicting changes and creating the correct final implementation.

### 🖆 Step 1: Open the Conflicting File

```bash
code src/app.js
```

You can use any text editor or IDE.

### 🖆 Step 2: Review Both Versions

Understand:

* What the current branch changed.
* What the incoming branch changed.
* Whether both changes are necessary.
* Whether one implementation replaces the other.
* Whether combining both changes is appropriate.

### 🖆 Step 3: Create the Correct Final Code

For example:

```javascript
function getMessage() {
    return "Welcome to the application";
}
```

If both changes are required, combine their behavior rather than blindly choosing one side.

### 🖆 Step 4: Remove All Conflict Markers

The final file must not contain:

```text
<<<<<<<
=======
>>>>>>>
```

unless those strings are intentionally part of the application's content.

### 🖆 Step 5: Stage the Resolved File

```bash
git add src/app.js
```

### 🖆 Step 6: Verify Resolution

```bash
git status
```

Inspect the staged changes:

```bash
git diff --staged
```

### 🖆 Step 7: Complete the Merge

```bash
git commit
```

Git normally provides a default merge commit message.

The merge is complete after the commit succeeds.

# 🗁 Resolve Conflicts Using Git Merge Commands

Git provides several commands to inspect and manage conflicts.

### 🖆 Inspect Unmerged Paths

```bash
git diff --name-only --diff-filter=U
```

### 🖆 Mark a File as Resolved

```bash
git add src/app.js
```

For a resolved deletion:

```bash
git rm src/old-file.js
```

### 🖆 Check Remaining Conflicts

```bash
git diff --name-only --diff-filter=U
```

If no paths are returned, the index has no remaining unmerged files.

### 🖆 Complete the Merge

```bash
git commit
```

# 🗁 Resolve Conflicts Using Git Checkout

Git can restore a particular side of a conflicted file.

For a normal merge:

### 🖆 Keep the Current Branch Version

```bash
git checkout --ours src/app.js
```

### 🖆 Keep the Incoming Branch Version

```bash
git checkout --theirs src/app.js
```

Stage the selected version:

```bash
git add src/app.js
```

These commands discard the competing version for that file. Review the result before staging.

The meaning of `ours` and `theirs` depends on the operation. During rebase, their practical interpretation is different from a normal merge.

Modern Git also supports:

```bash
git restore --ours src/app.js
git restore --theirs src/app.js
```

# 🗁 Abort a Merge

If the merge should not continue, Git can usually restore the pre-merge state.

```bash
git merge --abort
```

Verify the result:

```bash
git status
```

The command attempts to return the working tree to its state before the merge began.

If uncommitted changes existed before merging, recovery may require additional care. Always preserve important work before attempting an abort.

# 🗁 Resolve Merge Conflicts During Git Pull

A `git pull` normally performs a fetch followed by an integration operation, typically merge unless configured otherwise.

Example:

```bash
git pull origin main
```

If a conflict occurs:

1. Inspect repository status.
2. Identify conflicting files.
3. Review both versions.
4. Resolve the conflicting content.
5. Stage resolved files.
6. Complete the merge if required.

Commands:

```bash
git status
git diff
git add .
git commit
```

Prefer staging explicitly resolved files rather than blindly staging every repository change.

To avoid automatically starting an integration operation while investigating remote changes:

```bash
git fetch origin
git log --oneline --graph --decorate HEAD..origin/main
```

Then decide whether to merge or rebase.

# 🗁 Resolve Conflicts During Git Rebase

A rebase reapplies commits on top of another base commit.

When a conflict occurs, Git pauses the rebase.

Example:

```bash
git rebase main
```

Possible output:

```text
CONFLICT (content): Merge conflict in src/app.js
error: could not apply abc1234... Update application message
```

### 🖆 Step 1: Inspect the Current State

```bash
git status
```

### 🖆 Step 2: Resolve Conflicting Files

Edit the affected files and remove conflict markers.

### 🖆 Step 3: Stage Resolved Files

```bash
git add src/app.js
```

### 🖆 Step 4: Continue the Rebase

```bash
git rebase --continue
```

Repeat the process if another commit produces a conflict.

### 🖆 Abort the Rebase

If the operation should be canceled:

```bash
git rebase --abort
```

### 🖆 Skip a Commit

If the current commit is intentionally unnecessary:

```bash
git rebase --skip
```

Skipping a commit discards its changes from the rebased sequence. Review its purpose before using this command.

# 🗁 Resolve Conflicts During Cherry-Pick

Cherry-pick applies an existing commit onto the current branch.

Example:

```bash
git cherry-pick abc1234
```

If a conflict occurs:

```bash
git status
```

Resolve the files and stage them:

```bash
git add src/app.js
```

Continue:

```bash
git cherry-pick --continue
```

Abort:

```bash
git cherry-pick --abort
```

# 🗁 Resolve Delete/Modify Conflicts

A delete/modify conflict occurs when one branch deletes a file while another branch modifies it.

Example:

* Branch A deletes `src/config.js`.
* Branch B modifies `src/config.js`.

Git cannot automatically decide whether the file should remain.

### 🖆 Keep the File

Review the modified version and stage it:

```bash
git add src/config.js
```

### 🖆 Delete the File

```bash
git rm src/config.js
```

Verify the result:

```bash
git status
```

# 🗁 Resolve Add/Add Conflicts

An add/add conflict occurs when two branches independently create a file at the same path.

Example:

* Branch A creates `src/settings.js`.
* Branch B also creates `src/settings.js`.

Git cannot automatically combine the two independent file contents.

Resolution procedure:

1. Open the conflicted file.
2. Review both versions.
3. Combine the required content.
4. Remove conflict markers.
5. Validate the resulting implementation.
6. Stage the file.

```bash
git add src/settings.js
```

# 🗁 Resolve Rename Conflicts

Rename conflicts occur when branches rename the same file differently or when a file is renamed in one branch and modified in another.

Inspect repository status:

```bash
git status
```

Review the affected paths and determine:

* Which filename should remain.
* Whether both changes are required.
* Whether the renamed file contains important modifications.
* Whether references to the old filename must be updated.

After resolving the filesystem changes, stage the intended result:

```bash
git add -A
```

Inspect the staged changes:

```bash
git diff --staged
```

# 🗁 Resolve Conflicts Using Visual Tools

Visual merge tools make complex conflicts easier to understand.

Common tools include:

* Visual Studio Code.
* Git's configured merge tools.
* IntelliJ IDEA.
* WebStorm.
* Beyond Compare.
* Meld.

### 🖆 Configure Visual Studio Code

Set VS Code as the merge tool:

```bash
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait --merge "$REMOTE" "$LOCAL" "$BASE" "$MERGED"'
```

Launch the configured merge tool:

```bash
git mergetool
```

The tool can display the base, local, incoming, and resulting versions.

After resolving conflicts:

```bash
git status
```

Review the final files before staging and completing the operation.

# 🗁 Understand Three-Way Merging

Git commonly uses three versions when performing a three-way merge:

* Base: common ancestor.
* Ours: current-side version.
* Theirs: incoming-side version.

The merge result is calculated by comparing changes against the common ancestor.

```mermaid
flowchart TD
    A["Common Ancestor"] --> B["Current Branch Changes"]
    A --> C["Incoming Branch Changes"]
    B --> D["Three-Way Merge"]
    C --> D
    D --> E{"Changes Compatible?"}
    E -->|Yes| F["Automatic Merge"]
    E -->|No| G["Manual Conflict Resolution"]
    G --> H["Final Merged Content"]
```

This process explains why Git can merge different changes automatically but may require intervention when changes overlap.

# 🗁 Configure Conflict Resolution Preferences

Git supports configuration options that influence how conflicts are handled.

### 🖆 Enable Conflict Style Diff3

The `diff3` conflict style includes the common ancestor in conflict markers.

```bash
git config --global merge.conflictStyle diff3
```

Example:

```text
<<<<<<< HEAD
Current branch content
||||||| base
Original common ancestor content
=======
Incoming branch content
>>>>>>> feature/login
```

This helps developers understand exactly how both branches differ from the original content.

Newer Git versions also support the `zdiff3` conflict style:

```bash
git config --global merge.conflictStyle zdiff3
```

### 🖆 Configure a Default Merge Tool

```bash
git config --global merge.tool vscode
```

Review the configuration:

```bash
git config --global --get merge.tool
```

# 🗁 Test After Conflict Resolution

Resolving textual conflicts does not guarantee that the application behaves correctly.

After completing the merge:

### 🖆 Inspect the Final Changes

```bash
git diff HEAD^ HEAD
```

### 🖆 Run Tests

For a Node.js project:

```bash
npm test
```

For a PHP project using PHPUnit:

```bash
./vendor/bin/phpunit
```

For a Python project using pytest:

```bash
pytest
```

Use the test commands appropriate to the project.

### 🖆 Run Static Analysis and Build Checks

Examples:

```bash
npm run lint
npm run build
```

### 🖆 Verify Repository Status

```bash
git status
```

The working tree should be clean unless intentional uncommitted changes remain.

# 🗁 Common Merge Conflict Causes

| Cause | Explanation |
|---|---|
| Same-line modifications | Both branches change the same lines |
| Concurrent file edits | Developers modify overlapping sections |
| File deletion and modification | One branch deletes a file while another edits it |
| Independent file creation | Both branches create a file at the same path |
| Rename conflicts | Branches rename the same file differently |
| Long-lived branches | Branches accumulate divergent changes |
| Generated files | Generated output differs between branches |
| Dependency changes | Multiple branches modify dependency definitions |
| Formatting changes | Automated formatting produces overlapping modifications |

# 🗁 Prevention and Best Practices

To reduce merge conflicts:

* Keep feature branches reasonably short-lived.
* Pull or fetch changes regularly.
* Coordinate modifications to shared files.
* Use small, focused commits.
* Avoid unnecessary formatting changes in large files.
* Keep generated files under appropriate version-control policies.
* Use automated tests.
* Review incoming changes before merging.
* Communicate changes to shared application components.
* Integrate changes frequently.
* Use consistent coding and formatting standards.
* Avoid committing temporary or unrelated modifications.

# 🗁 Common Mistakes

Avoid these mistakes when resolving merge conflicts:

* Deleting conflict markers without understanding the code.
* Automatically choosing `ours` or `theirs` for every file.
* Forgetting to stage resolved files.
* Committing while unmerged paths remain.
* Using `git reset --hard` without preserving changes.
* Confusing merge and rebase conflict behavior.
* Skipping commits without reviewing their contents.
* Ignoring application tests after resolution.
* Staging unrelated changes with `git add .`.
* Assuming a successful merge guarantees correct application behavior.
* Editing files without checking the common ancestor.
* Force-pushing shared branches unnecessarily.

# 🗁 Verification Checklist

After resolving a merge conflict, verify:

* [ ] Correct repository and branch are selected.
* [ ] All conflicting files are identified.
* [ ] Current-side changes are understood.
* [ ] Incoming changes are understood.
* [ ] Common ancestor changes are considered where relevant.
* [ ] All conflict markers are removed.
* [ ] Required changes from both branches are preserved.
* [ ] Resolved files are staged.
* [ ] No unmerged paths remain.
* [ ] Merge or rebase completes successfully.
* [ ] Commit history is correct.
* [ ] Application tests pass.
* [ ] Build and lint checks pass where applicable.
* [ ] Working directory is in the expected state.

# 🗁 Escalation

If a merge conflict cannot be safely resolved, involve the appropriate developer or repository maintainer.

Provide:

* Repository name.
* Current branch.
* Incoming branch or commit.
* Git operation being performed.
* Conflicting file paths.
* Relevant commit hashes.
* Conflict output.
* Relevant code changes.
* Steps already attempted.

For complex conflicts involving shared application architecture, coordinate with the developers responsible for the affected components before selecting a final implementation.

# 🗁 Summary

A Git merge conflict occurs when Git cannot automatically combine competing changes.

A reliable resolution process should:

1. Inspect repository status.
2. Identify conflicting files.
3. Understand the current, incoming, and common-ancestor versions.
4. Resolve conflicting content manually or with a merge tool.
5. Remove all conflict markers.
6. Stage resolved files.
7. Complete the merge, rebase, or cherry-pick.
8. Run tests and verify repository history.

The most important principle is to preserve the intended behavior of both branches. A conflict is not resolved correctly merely because Git accepts the final file; the resulting implementation must also be logically correct and tested.
