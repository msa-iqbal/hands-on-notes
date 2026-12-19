# Git Rejected Push

A rejected Git push occurs when Git cannot update a remote repository with the commits from a local branch.

A push may be rejected for several reasons:

* The remote branch contains commits that are missing locally.
* The push is not a fast-forward update.
* The remote repository has branch protection rules.
* The user does not have permission to push.
* The remote branch has been configured to reject direct pushes.
* A pre-receive hook rejects the submitted changes.
* The push attempts to modify a protected or restricted reference.
* The remote repository enforces commit signing or other policies.

A rejected push does not necessarily mean that the local commits are lost. Usually, the correct solution is to identify the rejection reason, preserve local work, and resolve the remote repository condition.

# 🗁 Understand the Git Push Process

The `git push` command transfers local commits and updates references in a remote repository.

```bash
git push origin main
```

A simplified workflow:

```mermaid
flowchart TD
    A["Local Repository"] --> B["git push"]
    B --> C["Remote Repository"]
    C --> D{"Push Accepted?"}
    D -->|Yes| E["Remote Branch Updated"]
    D -->|No| F["Push Rejected"]
    F --> G["Inspect Error Message"]
    G --> H["Identify Rejection Cause"]
    H --> I["Resolve Remote or Local Condition"]
    I --> J["Retry Push"]
    J --> D
```

# 🗁 Understand Common Rejection Messages

Different rejection messages indicate different problems.

| Error message | Typical cause |
|---|---|
| `non-fast-forward` | Remote branch contains commits missing locally |
| `fetch first` | Remote branch has changes that must be integrated |
| `protected branch hook declined` | Branch protection prevents the push |
| `pre-receive hook declined` | Server-side validation rejected the update |
| `permission denied` | User lacks required repository permissions |
| `failed to push some refs` | General push failure; inspect preceding error details |
| `remote rejected` | Remote server rejected the requested update |

Always inspect the complete error output. The final `failed to push some refs` message is often only a summary, not the underlying cause.

# 🗁 Inspect Repository State

Before changing history or retrying a push, inspect the local repository.

# 🗁 Check Working Tree Status

```bash
git status
```

This identifies uncommitted changes and the current branch.

# 🗁 Check Current Branch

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

# 🗁 Inspect Recent Commit History

```bash
git log --oneline --decorate --graph --all -20
```

# 🗁 Inspect Local and Remote Commit Differences

Fetch the latest remote information:

```bash
git fetch origin
```

Compare the local branch with its upstream:

```bash
git log --oneline HEAD..@{upstream}
```

This displays commits available upstream but missing locally.

```bash
git log --oneline @{upstream}..HEAD
```

This displays local commits missing from the upstream branch.

These comparisons help determine whether the local and remote histories have diverged.

# 🗁 Fix Non-Fast-Forward Push Rejection

A non-fast-forward rejection occurs when the remote branch has commits that are not ancestors of the local branch tip.

Example:

```text
Remote:
A --- B --- C

Local:
A --- B --- D
```

The local branch cannot simply replace the remote branch because doing so would discard the remote commit `C` from the branch history.

Git rejects the push to prevent accidental history loss.

# 🗁 Step 1: Fetch Remote Changes

```bash
git fetch origin
```

# 🗁 Step 2: Inspect Divergent Commits

```bash
git log --oneline --graph --decorate HEAD origin/main
```

# 🗁 Step 3: Integrate Remote Changes Using Merge

```bash
git merge origin/main
```

If conflicts occur, resolve them and complete the merge.

# 🗁 Step 4: Push Again

```bash
git push origin main
```

The resulting history contains both the local and remote commits.

# 🗁 Fix Rejected Push Using Rebase

Rebase is another way to integrate remote changes.

```bash
git fetch origin
git rebase origin/main
```

This reapplies local commits on top of the updated remote branch.

Example:

```text
Before rebase:

Remote:
A --- B --- C

Local:
A --- B --- D
```

After rebase:

```text
A --- B --- C --- D'
```

The local commit `D` is rewritten as `D'` with a new commit hash.

Push the updated branch:

```bash
git push origin main
```

If the branch is shared with other developers, coordinate before rebasing commits that have already been published.

# 🗁 Resolve Rebase Conflicts

If a rebase encounters conflicts, Git pauses the operation.

Inspect the affected files:

```bash
git status
```

Resolve each conflict manually.

Stage resolved files:

```bash
git add <file>
```

Continue the rebase:

```bash
git rebase --continue
```

If the rebase should be canceled:

```bash
git rebase --abort
```

After the rebase completes, inspect the resulting history and run relevant tests before pushing.

# 🗁 Fix Push Rejected Because Remote Contains New Changes

A common error is:

```text
! [rejected] main -> main (fetch first)
error: failed to push some refs
```

This usually means that the remote branch has changes that are not present in the local branch.

Fetch and inspect:

```bash
git fetch origin
git log --oneline HEAD..origin/main
```

Integrate the remote changes:

```bash
git pull --rebase origin main
```

Then push:

```bash
git push origin main
```

If you prefer merge-based integration:

```bash
git pull --no-rebase origin main
git push origin main
```

Choose merge or rebase according to the repository's collaboration policy.

# 🗁 Fix Push Rejection Caused by Branch Protection

Many Git hosting platforms support protected branches.

A protected branch may prevent:

* Direct pushes.
* Force pushes.
* Branch deletion.
* Changes without pull-request approval.
* Changes that fail required status checks.
* Commits that do not meet signing requirements.

Example error:

```text
remote: error: GH006: Protected branch update failed
```

The exact error depends on the hosting platform and repository configuration.

# 🗁 Inspect Branch Protection Rules

Check the repository's hosting platform settings.

Review:

* Required pull requests.
* Required approvals.
* Required CI/CD status checks.
* Required signed commits.
* Allowed push permissions.
* Force-push restrictions.
* Branch deletion restrictions.

# 🗁 Use a Feature Branch

If direct pushes to `main` are prohibited, create a feature branch:

```bash
git switch -c feature/login-improvement
```

Push the branch:

```bash
git push -u origin feature/login-improvement
```

Then create a pull request or merge request through the hosting platform.

This allows the required review and validation process to run before the changes reach the protected branch.

# 🗁 Fix Pre-Receive Hook Rejection

A pre-receive hook is a server-side validation mechanism executed before the remote repository accepts pushed references.

A hook may reject a push because of:

* Invalid commit messages.
* Missing issue or ticket references.
* Restricted file types.
* Secret detection.
* Large files.
* Missing signed commits.
* Repository-specific policies.
* Required branch naming conventions.

Example:

```text
remote: Commit message does not follow the required format.
remote: pre-receive hook declined
! [remote rejected] feature/login -> feature/login
```

# 🗁 Inspect the Hook Message

Read the complete output returned by the remote server.

It may identify the exact commit or file that violates the policy.

# 🗁 Correct the Rejected Content

For an invalid latest commit message:

```bash
git commit --amend -m "feat: add login validation"
```

For a policy violation involving files, remove or correct the prohibited content and create a valid commit.

If the invalid commit is already part of a shared branch, coordinate with maintainers before rewriting history.

# 🗁 Retry the Push

```bash
git push origin feature/login
```

Do not attempt to bypass server-side validation without authorization.

# 🗁 Fix Permission-Related Push Rejection

A user may be able to clone and pull a repository but may not have permission to push.

Typical symptoms include:

```text
remote: Permission to repository denied
fatal: unable to access repository
```

# 🗁 Verify the Remote URL

```bash
git remote -v
```

Confirm that the repository URL points to the intended project.

# 🗁 Verify Repository Access

Check whether the authenticated account has the required permissions.

Depending on the hosting platform, the user may need:

* Write access.
* Developer or contributor permissions.
* Repository membership.
* Organization membership.
* An approved access token.
* SSH key registration.

# 🗁 Use the Correct Authentication Method

For HTTPS remotes:

```bash
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

For SSH remotes:

```bash
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```

The URL must match the actual repository and the authentication method configured for the account.

After correcting access or authentication, retry:

```bash
git push origin main
```

# 🗁 Fix Push Rejection Caused by Large Files

A remote repository may reject files that exceed its configured size limits.

For example:

```text
remote: error: File exceeds the maximum allowed size
```

Inspect the largest files in the repository:

```bash
git ls-tree -r -l HEAD
```

If the file should not be version-controlled, remove it from the Git index:

```bash
git rm --cached path/to/large-file.zip
```

Add an appropriate ignore rule:

```gitignore
*.zip
*.log
```

Commit the change:

```bash
git add .gitignore
git commit -m "chore: exclude generated archive files"
```

However, removing a large file from the latest commit does not remove it from earlier commits in the branch history.

If the remote rejects a large historical file, the affected history must be rewritten or the file must be managed using a supported large-file storage solution.

Git LFS can manage supported large assets:

```bash
git lfs install
git lfs track "*.psd"
git add .gitattributes
git add path/to/design.psd
git commit -m "chore: track design files with Git LFS"
```

If the oversized file already exists in earlier commits, migrate the relevant history using Git LFS migration tools and coordinate with other contributors before publishing the rewritten history.

# 🗁 Fix Push Rejection Caused by Secrets

Repositories may reject commits containing credentials or sensitive information.

Examples include:

* API keys.
* Database passwords.
* Private keys.
* Access tokens.
* Cloud credentials.

If a secret is detected, remove it from the relevant commit history and rotate or revoke the exposed credential.

Removing a secret from the latest version of a file does not remove it from previous commits.

A history rewrite may be required:

```bash
git filter-repo --path path/to/secret-file --invert-paths
```

This example removes the specified file from repository history. Use history-rewriting tools carefully and coordinate with collaborators.

After correcting the history, follow the repository's approved push procedure.

# 🗁 Understand When Force Push Is Appropriate

Force push can replace remote branch history.

```bash
git push --force origin feature/login
```

It may be necessary after intentionally rewriting a branch with rebase or history cleanup.

However, it can overwrite commits that other developers have already pushed.

Prefer the safer option:

```bash
git push --force-with-lease origin feature/login
```

`--force-with-lease` checks that the remote reference still matches the expected value before updating it.

It reduces the risk of overwriting unexpected remote changes, but it does not replace coordination or review.

Never use force push as the default solution for every rejected push.

# 🗁 Handle an Unrelated Local and Remote History

A push may be rejected when the local and remote repositories were initialized independently.

For example, a local repository may contain one root commit while the remote repository contains another.

Inspect both histories:

```bash
git log --oneline --graph --all
```

If the histories are genuinely unrelated and both must be preserved, an explicit merge may be required:

```bash
git fetch origin
git merge origin/main --allow-unrelated-histories
```

Resolve any conflicts, complete the merge, and push:

```bash
git push origin main
```

Use this approach only when the histories are intentionally being combined. Do not use it to conceal an incorrect remote URL or repository configuration.

# 🗁 Diagnose Push Rejection Systematically

Use the following workflow to identify the appropriate fix.

```mermaid
flowchart TD
    A["Push Rejected"] --> B["Read Complete Error Message"]
    B --> C{"Identify Cause"}
    C -->|Remote Has New Commits| D["Fetch and Merge or Rebase"]
    C -->|Protected Branch| E["Use Feature Branch and Pull Request"]
    C -->|Permission Error| F["Verify Account and Repository Access"]
    C -->|Pre-Receive Hook| G["Correct Policy Violation"]
    C -->|Large File| H["Remove or Migrate Large File"]
    C -->|Secret Detected| I["Rotate Secret and Clean History"]
    C -->|History Rewritten| J["Review Force Push Requirements"]
    D --> K["Verify Local History"]
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L["Retry Push"]
    L --> M{"Accepted?"}
    M -->|Yes| N["Verify Remote Branch"]
    M -->|No| B
```

# 🗁 Verify the Push After Recovery

After resolving the rejection, verify that the remote branch contains the expected commits.

Fetch remote information:

```bash
git fetch origin
```

Inspect recent remote history:

```bash
git log --oneline --decorate origin/main -10
```

Compare local and remote branches:

```bash
git log --oneline HEAD..origin/main
git log --oneline origin/main..HEAD
```

If the branches are synchronized, both commands should return no commits.

Check upstream configuration:

```bash
git branch -vv
```

Check the working tree:

```bash
git status
```

# 🗁 Common Mistakes

Avoid these mistakes when handling rejected pushes:

* Running `git push --force` without understanding the rejection.
* Assuming every rejected push is a non-fast-forward problem.
* Ignoring the complete server error message.
* Rebasing shared commits without coordination.
* Pushing directly to a protected branch.
* Trying to bypass branch protection rules.
* Assuming local commit history automatically exists remotely.
* Removing a large file only from the latest commit when it remains in earlier history.
* Removing a detected secret without rotating the credential.
* Using an incorrect remote URL.
* Repeatedly retrying a push without resolving the underlying issue.
* Force-pushing a shared branch without reviewing remote changes.

# 🗁 Best Practices

* Fetch remote changes regularly.
* Understand the difference between merge and rebase.
* Follow repository branch protection policies.
* Use feature branches and pull requests for shared projects.
* Review complete push error messages.
* Keep local and remote branch histories synchronized.
* Avoid unnecessary force pushes.
* Prefer `--force-with-lease` when an authorized history rewrite is required.
* Store large assets using an appropriate storage solution.
* Never commit secrets or credentials.
* Maintain clear commit messages.
* Coordinate history rewrites with collaborators.
* Verify remote history after every recovery operation.

# 🗁 Verification Checklist

After resolving a rejected push, verify:

* [ ] The complete rejection message has been reviewed.
* [ ] The underlying cause has been identified.
* [ ] The correct remote repository and branch are configured.
* [ ] Local changes and commits are preserved.
* [ ] Required remote commits have been integrated.
* [ ] Merge or rebase conflicts have been resolved.
* [ ] Branch protection requirements have been followed.
* [ ] Repository permissions are correct.
* [ ] Large files or prohibited content have been handled.
* [ ] Exposed credentials have been revoked or rotated.
* [ ] The push completes successfully.
* [ ] The remote branch contains the expected commits.
* [ ] The working tree and branch tracking state are correct.

# 🗁 Summary

A rejected Git push means the remote repository refused to update a reference with the submitted local history or changes.

The correct troubleshooting process is:

1. Inspect the complete error message.
2. Check the current branch and remote configuration.
3. Fetch the latest remote changes.
4. Compare local and remote commit histories.
5. Identify whether the problem is history divergence, permissions, branch protection, server-side validation, large files, or sensitive content.
6. Apply the appropriate fix.
7. Retry the push.
8. Verify the remote branch.

The key principle is to understand why the remote rejected the push before changing repository history. A deliberate merge, rebase, permission correction, or policy-compliant workflow is safer than blindly forcing an update.
